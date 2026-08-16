# STM32duino Bootloader 实现原理

本文档根据当前仓库源码整理，目标是解释 STM32F103 Blue Pill 所使用的
`generic-pc13` bootloader 如何启动、枚举 USB、处理 DFU 下载、写入 Flash，
以及最终把控制权交给用户程序。

相关实现主要位于：

- `main.c`：启动流程、等待窗口和用户程序选择。
- `hardware.c`：时钟、GPIO、Flash、备份寄存器和用户程序跳转。
- `usb.c`：USB 硬件初始化、标准请求、DFU 请求分发和 USB 中断。
- `dfu.c`：DFU 状态机、下载缓存、Flash 写入和上传读取。
- `usb_descriptor.c`：USB 设备、配置、字符串和 DFU 功能描述符。
- `config.h`：板卡引脚、用户程序地址、USB VID/PID 和启动参数。
- `stm32_lib/c_only_startup.s`：向量表、复位入口和默认中断处理函数。
- `stm32_lib/c_only_md_high_density.ld`：bootloader 的 Flash/RAM 链接布局。

## 一、整体职责

bootloader 上电后先运行在 Flash 起始地址，完成最小硬件初始化，然后根据
启动条件选择以下路径之一：

```text
复位
  |
  v
向量表 -> Reset_Handler -> main()
                         |
                         +-- 时钟、GPIO、USB、Flash 初始化
                         |
                         +-- 检查备份寄存器和用户程序向量表
                         |
                         +-- 进入 DFU 等待窗口
                         |       |
                         |       +-- USB 中断接收 DFU 请求
                         |       +-- 写入或读取用户 Flash
                         |
                         +-- 用户程序有效 -> 关闭 bootloader 外设并跳转
                         |
                         +-- 用户程序无效 -> 保持 DFU 等待
```

USB 协议主要在中断上下文中执行。`main()` 的等待循环负责闪烁 LED，并通过
`dfuUploadStarted()` 判断当前是否已经进入下载流程；真正的 USB 控制传输、
DFU 状态迁移和数据搬运由 USB 中断回调完成。

## 二、Flash、RAM 与地址布局

### 2.1 Bootloader 和用户程序

当前工程把 bootloader 链接到 `0x08000000`，链接脚本为
`stm32_lib/c_only_md_high_density.ld`：

| 区域 | 地址 | 用途 |
| --- | --- | --- |
| Bootloader | `0x08000000` | 向量表、启动代码和 bootloader 本体 |
| 新用户程序入口 | `0x08002000` | 当前推荐的用户程序地址，偏移 `0x2000` |
| 旧用户程序入口 | `0x08005000` | 为兼容旧 Maple 工具保留的地址 |
| Flash 末端 | 动态读取 | 由 `0x1FFFF7E0` 的容量寄存器计算 |

链接脚本为 bootloader 的 `FLASH` 区域保留 8 KiB。源码中保留
`0x08005000` 是因为旧版本 bootloader 较大，历史上用户程序从该地址开始；
当前 bootloader 较小，因此 `0x08002000` 可以容纳更多用户 Flash。

合并镜像工具 `sketch_combiner/bin_merge_tool/main.c` 使用固定的 `0x2000`
偏移，把用户程序写到 bootloader 镜像之后。因此：

- 仅 bootloader 的 `.bin` 应从 `0x08000000` 开始烧录。
- 单独用户程序应从 `0x08002000` 开始烧录。
- bootloader + 用户程序合并镜像应从 `0x08000000` 开始烧录，不能再次从
  `0x08002000` 开始。

### 2.2 RAM

`config.h` 将 STM32F103C8 常见的 SRAM 末端定义为 `0x20005000`，即 20 KiB
范围：

```text
SRAM 起点: 0x20000000
SRAM 末端: 0x20005000
```

链接脚本为 bootloader 静态数据保留 4 KiB RAM 区域，并把初始栈顶设置为
`0x20002800`。用户程序的向量表第一个字是初始 MSP，当前校验允许它在
`0x20000000` 到 `RAM_END` 之间，并要求 4 字节对齐。

旧的 RAM 下载入口 `USER_CODE_RAM = 0x20000C00` 仍保留在定义和 DFU 描述符中，
但 `dfu.c` 已经移除实际的 RAM 写入路径。向 Alt 0 下载会进入错误流程，当前
有效下载目标是 Alt 1 和 Alt 2 对应的 Flash 区域。

## 三、复位与启动代码

### 3.1 向量表

`stm32_lib/c_only_startup.s` 将 `g_pfnVectors` 放入 `.isr_vector` 段。前两个
向量是：

```text
地址 + 0x00: _estack       初始 Main Stack Pointer
地址 + 0x04: Reset_Handler 复位入口
```

后面是 Cortex-M3 异常和 STM32F1 外设中断向量。除 USB 中断外，大多数中断
使用 `Default_Handler` 弱别名，默认进入死循环；`USB_LP_CAN1_RX0_IRQHandler`
在 `usb.c` 中提供了实际实现。

### 3.2 `Reset_Handler`

复位入口执行三件事：

1. 从 Flash 中的 `_sidata` 把 `.data` 初值复制到 RAM 的 `_sdata.._edata`。
2. 把 RAM 中的 `.bss` 区域清零。
3. 调用 `main()`。

bootloader 没有使用完整 C 运行库启动文件，而是通过自带的汇编入口和
`-nostdlib` 链接方式减小镜像体积。

## 四、`main()` 启动流程

`main.c` 的初始化顺序很重要：

```text
systemReset()
  -> setupCLK()
  -> setupLEDAndButton()
  -> setupUSB()
  -> setupFLASH()
  -> checkAndClearBootloaderFlag()
  -> 检查用户程序并等待或跳转
```

### 4.1 外设复位和时钟

`systemReset()` 只复位 RCC 时钟配置和 RCC 中断，不复位 Cortex-M3 核心寄存器。
`setupCLK()` 默认假设外部晶振为 8 MHz，配置 PLL 到 72 MHz；针对 12 MHz 或
16 MHz 晶振，`config.h` 可通过 `XTAL12M` 或 `XTAL16M` 选择其他配置。

同时，`setupCLK()` 打开 GPIO 和 USB 外设时钟。Blue Pill 现场调试时已经看到
HSE/PLL 锁定，因此当前工程的默认 8 MHz 配置与该板匹配。

### 4.2 LED 和按钮

板卡差异由 `config.h` 的目标宏决定。`generic-pc13` 使用：

```text
LED:    GPIOC Pin 13，低电平点亮
按钮:   GPIOB Pin 2，也就是 BOOT1/PB2
```

`setupLEDAndButton()` 配置 LED 输出，并将按钮配置为输入。PB2 的配置使用
`CR_INPUT`，避免 Blue Pill 上 BOOT1 跳线的弱上拉影响判断。

`strobePin()` 使用忙等待延时闪烁 LED。它本身会占用主循环，但 USB 中断仍可
异步执行，因此 LED 闪烁期间仍可以接收 USB DFU 请求。

### 4.3 启动标志和等待策略

bootloader 使用备份域寄存器 `BKP->DR10` 保存跨复位信息：

| 值 | 常量 | 含义 |
| --- | --- | --- |
| `0x424C` | `RTC_BOOTLOADER_FLAG` | 强制停留在 bootloader |
| `0x424D` | `RTC_BOOTLOADER_JUST_UPLOADED` | DFU 刚完成下载，复位后立即检查并启动用户程序 |

`checkAndClearBootloaderFlag()` 读取后会清零标志，避免同一个请求永久影响
后续启动。

没有特殊标志时，`main()` 会先快速闪烁 `STARTUP_BLINKS` 次，然后检查两个
用户程序入口：

1. `0x08005000` 和 `0x08002000` 都无效：设置 `no_user_jump`，无限等待 DFU。
2. 用户按下按钮：设置 `no_user_jump`，强制等待 DFU。
3. 有效用户程序且没有按键：等待 `BOOTLOADER_WAIT` 次慢速闪烁，让主机有
   时间枚举 bootloader，之后启动用户程序。
4. `FASTBOOT` 目标会跳过默认等待。

由于条件是：

```c
while ((delay_count++ < BOOTLOADER_WAIT) || no_user_jump)
```

没有有效用户程序或明确要求 bootloader 时，等待条件不会结束，设备会继续
保持 DFU 服务，而不是直接跳转。

## 五、USB 初始化和 DFU 设备

### 5.1 Blue Pill 的 USB 连接方式

STM32F103 的 USB Full-Speed 数据线固定为：

```text
PA11 = USB D-
PA12 = USB D+
```

Maple 板有专用 USB 断开引脚；普通 Blue Pill 没有，因此 `setupUSB()` 临时把
PA12 配置成普通推挽输出并拉低，延时后再恢复为浮空输入。板上的约 1.5 kOhm
D+ 上拉电阻随后让主机看到设备重新连接。这是 generic 目标的软件断开/重连
机制。

如果通过 USB Hub 无法枚举、而电脑直连可以枚举，通常是 Hub 的供电、信号或
设备兼容性问题，不代表 USB DFU 状态机没有初始化。

### 5.2 描述符

`usb_descriptor.c` 提供标准 USB 描述符和 DFU 功能描述符：

```text
VID: 0x1EAF
PID: 0x0003
厂商字符串: LeafLabs
产品字符串: Maple 003
控制端点最大包: 64 字节
接口数: 1
```

配置描述符包含三个 Alternate Setting：

| Alt | 源码描述 | 实际用途 |
| --- | --- | --- |
| 0 | RAM upload error | 兼容旧工具的占位项，当前不支持写 RAM |
| 1 | Upload to Flash `0x08005000` | 旧地址兼容模式 |
| 2 | Upload to Flash `0x08002000` | 当前推荐模式 |

`setupUSB()` 读取芯片 Flash 容量，调用 `getFlashPageSize()` 得到页大小，
再把该大小写入配置描述符和 DFU 功能描述符。对于不超过 128 KiB 的 Flash，
当前实现使用 1 KiB 页；更大容量使用 2 KiB 页。

### 5.3 USB 核心和中断

`usbAppInit()` 调用旧版 STM32 USB 库的 `USB_Init()`，随后：

1. `usbInit()` 初始化 DFU 状态为 `dfuIDLE`。
2. 打开 USB 外设电源和 USB 中断掩码。
3. 开启 Cortex-M3 的 USB low-priority 中断。
4. 等待主机发出 USB Reset。
5. `usbReset()` 配置端点 0、PMA 缓冲表和接收状态。

`USB_LP_CAN1_RX0_IRQHandler()` 根据 ISTR 处理 USB Reset、传输完成、挂起、
唤醒、SOF 和 ESOF 事件。控制传输完成后，USB 核心调用 `usbDataSetup()` 或
`usbNoDataSetup()`，再由它们把 DFU 类请求转给 `dfuUpdateByRequest()`。

## 六、DFU 下载和 Flash 写入

### 6.1 请求与状态机

`dfu.c` 实现 USB DFU 状态机，支持的主要请求包括：

```text
DFU_DNLOAD    主机向设备发送固件数据
DFU_UPLOAD    从设备读取 Flash 内容
DFU_GETSTATUS 查询状态和忙等待时间
DFU_GETSTATE  查询当前状态
DFU_ABORT     取消当前操作
DFU_CLRSTATUS 清除错误状态
```

收到非空 `DFU_DNLOAD` 后，状态依次进入：

```text
dfuIDLE -> dfuDNLOAD_SYNC -> dfuDNLOAD_IDLE
```

主机发送零长度 `DFU_DNLOAD` 表示数据结束，状态进入 manifest 流程。USB
复位或后续状态处理会触发 `dfuUpdateByReset()`；如果下载没有完成或发生错误，
它会重新初始化状态并执行系统复位。

### 6.2 下载目标选择

首次收到非空 `DFU_DNLOAD` 时，代码根据当前 Alternate Setting 选择目标：

- Alt 1：`userAppAddr = 0x08005000`，擦除 `0x08002000` 的第一页，并写入
  `RTC_BOOTLOADER_JUST_UPLOADED`。
- Alt 2：`userAppAddr = 0x08002000`，写入
  `RTC_BOOTLOADER_JUST_UPLOADED`。
- Alt 0 或其他值：进入 `dfuERROR`，返回写入错误。

选择 Flash 目标后，代码调用 `setupFLASH()` 确保 HSI 可用，再调用
`flashUnlock()` 解锁 STM32F1 Flash 控制器。

### 6.3 缓冲和写入

接收到的数据先进入按 4 字节对齐的 `recvBuffer`。控制传输的 Data stage
完成后，`dfuCopyBufferToExec()`：

1. 根据目标地址和已经写入的 `userFirmwareLen` 计算本块地址。
2. 擦除当前 Flash 页。
3. 每次写入一个 32 位字；底层实际按两个 16 位半字写入。
4. 等待 Flash 非忙。
5. 读回 32 位数据，与待写入数据比较验证。
6. 累加 `userFirmwareLen`，等待下一块。

下载期间 `dfuBusy` 保持为真，主循环进入 `dfuFinishUpload()` 的等待循环，
USB 中断仍然可以继续处理主机请求。下载完成后，主机触发 USB/系统复位，
bootloader 通过备份寄存器标志跳过普通等待并检查新写入的向量表。

### 6.4 上传读取

DFU Upload 根据 Alt 1 或 Alt 2 选择起始地址，以请求块号和块大小计算读取
偏移，再通过 `dfuCopyUPLOAD()` 从 Flash 返回数据。`userAppEnd` 使用动态
Flash 末地址，避免上传越过芯片实际容量。

## 七、用户程序有效性检查

### 7.1 Cortex-M 向量表要求

用户程序入口必须是一个有效的 Cortex-M 向量表：

```text
usrAddr + 0x00: 初始 MSP，必须是 SRAM 内 4 字节对齐地址
usrAddr + 0x04: Reset_Handler，必须是 Flash 内的 Thumb 地址
```

当前 `hardware.c:181` 的 `checkUserCode()` 会依次检查：

1. MSP 的低两位为零。
2. MSP 位于 `0x20000000..RAM_END`。
3. Reset_Handler 的最低位为 1，表示 Thumb 状态。
4. 去掉 Thumb 标志后的入口地址位于 `[usrAddr, flashEnd)`。

这比只检查 MSP 更可靠。此前 `0x08005000` 的残留数据
`0x2000bdfe 0x41f0e92d` 会因为第一个字看起来像 RAM 地址而被误判；现在它
会因为 MSP 未对齐并且 Reset_Handler 不在 Flash 范围内而被拒绝。

当前校验没有做 CRC、签名、镜像长度或代码完整性验证。它只确认向量表的两个
入口字段合理，不能证明整个用户程序可运行。

### 7.2 跳转过程

`jumpToUser()` 在跳转前执行：

1. 锁定 Flash。
2. 禁用 USB 中断。
3. 禁用 NVIC 中断并清除挂起状态。
4. 对 generic 板关闭 USB 外设。
5. 复位 RCC 外设时钟配置。

随后 `setMspAndJump()`：

1. 读取用户向量表的初始 MSP 和 Reset_Handler。
2. 将 `SCB->VTOR` 设置为用户程序地址。
3. 用 `msr msp` 设置用户程序栈。
4. 以 Thumb 函数指针调用 Reset_Handler。

bootloader 不会重新加载用户程序的 `.data` 或清零用户程序的 `.bss`；这些工作
由用户程序自己的启动文件完成。用户程序也必须自行初始化使用的外设和时钟。

## 八、构建与烧录

### 8.1 生成 bootloader

Blue Pill PC13 目标使用：

```bash
make -B build_generic-pc13
```

目标会定义 `TARGET_GENERIC_F103_PC13`，使用 8 KiB bootloader 链接脚本，生成：

```text
build/maple_boot.elf   ELF 和调试符号
build/maple_boot.bin   从 0x08000000 开始的原始 Flash 镜像
build/maple_boot.lss   反汇编和源码列表
build/maple_boot.map   链接映射
build/maple_boot.sym   符号表
```

`make generic-pc13` 还会把生成的二进制复制到
`bootloader_only_binaries/generic_boot20_pc13.bin`。如果该文件有本地修改，
应使用 `build_generic-pc13`，避免目标的复制步骤覆盖它。

### 8.2 烧录地址

只烧录 bootloader：

```bash
st-flash write build/maple_boot.bin 0x08000000
```

单独烧录用户程序时，用户程序必须已经按照 bootloader 约定链接到
`0x08002000`，然后写入：

```text
用户程序 -> 0x08002000
```

如果使用合并镜像，则整个镜像从 `0x08000000` 写入；不要把合并镜像再偏移
到 `0x08002000`。

## 九、调试方法

### 9.1 先区分三条链路

ST-Link 的 USB 连接和 Blue Pill 的原生 USB 连接是两条不同链路：

```text
电脑 -- USB --> ST-Link -- SWD --> STM32F103
电脑 -- USB --> Blue Pill PA11/PA12
```

ST-Link 能被 `lsusb` 看到，只能说明调试器连接正常；它不代表 Blue Pill 的
USB DFU 已经枚举。

### 9.2 ST-Link 和 GDB

探测芯片：

```bash
LD_LIBRARY_PATH=/usr/lib st-info --probe
```

启动 GDB server：

```bash
LD_LIBRARY_PATH=/usr/lib st-util
```

另一个终端连接 ELF：

```bash
gdb build/maple_boot.elf
```

推荐检查：

```gdb
set architecture arm
target extended-remote :4242
monitor halt
info registers pc sp
x/2wx 0x08002000
x/2wx 0x08005000
x/wx 0xe000ed08
```

解释方式：

- `PC` 在 `0x08000000` 附近，说明仍在 bootloader。
- `PC` 在 `strobePin()`，通常说明正在等待 DFU 或显示 LED 状态。
- `0x08002000` 的两个字应分别是合法 SRAM MSP 和带最低位的 Flash 入口。
- `VTOR` 在 bootloader 阶段通常为 `0`；成功跳转后应等于用户程序地址。

### 9.3 USB 不枚举时

可在主机上执行：

```bash
dmesg -w
lsusb
```

如果 ST-Link 能连接、MCU 的 PC 仍在 bootloader，但 Blue Pill USB 没有出现，
优先检查 USB 数据线、USB 口、PA11/PA12、D+ 上拉电阻、供电和 USB Hub。直接
连接电脑主板 USB 口通常比无源 Hub 更可靠；当前 Blue Pill 实测也出现过
直连正常、Hub 不枚举的情况。

## 十、当前实现的边界和注意事项

1. **USB 库较旧。** 工程使用 STM32F1 USB 外设的旧版库和 Maple DFU 描述符，
   对部分 USB Hub 的兼容性可能弱于直连主机。
2. **generic USB 重连是硬件相关的。** 它依赖 PA12 上的约 1.5 kOhm 上拉，
   并不是所有 STM32F103 派生板都能可靠工作。
3. **没有完整镜像验证。** 向量表检查不等价于 CRC 或签名验证。
4. **下载数据按 4 字节写入。** DFU 主机和用户程序镜像应满足对齐及块大小
   约束，不能把任意格式的文件直接当作可启动镜像。
5. **用户程序必须匹配地址。** 如果应用仍链接到 `0x08000000`，即使被写入
   `0x08002000`，向量表和代码地址也会不匹配，无法正常启动。
6. **工具链版本有历史约束。** README 推荐 GCC 4.8；当前环境使用较新的
   `arm-none-eabi-gcc` 也可以完成构建，但仍有旧代码产生的 volatile/对齐警告，
   需要在目标板上验证运行稳定性。

## 十一、针对本次 Blue Pill 问题的结论

本次现场最终确认了三件事：

1. ST-Link 可以识别 STM32F103，Flash 和 SRAM 容量正常。
2. 修复后的 bootloader 已经写入 `0x08000000`，并且会拒绝原先的无效用户
   向量表，避免跳到非法地址。
3. Blue Pill 原生 USB 直连电脑可以枚举，而通过某些 USB Hub 不行；因此该
   现象属于 USB Hub/供电/兼容性问题，不是 bootloader 的用户程序跳转故障。

