# Blue Pill 调试记录

更新时间：2026-08-16

## 当前结论

bootloader 本身已经在板上运行。当前问题集中在用户程序区域的向量表：
用户程序没有以有效的 Cortex-M 向量表开始，旧版 bootloader 却将其中一块残留
数据误判为有效程序并尝试跳转。

没有有效用户程序时，这个 bootloader 会等待一段时间，然后复位；因此只烧录
bootloader、没有烧录正确的用户程序时，看到 LED 闪烁并反复启动是预期行为。

## ST-Link 现场信息

使用：

```bash
LD_LIBRARY_PATH=/usr/lib st-info --probe
```

得到：

```text
Found 1 stlink programmers
version:    V2J28S18
flash:      131072 (pagesize: 1024)
sram:       20480
chipid:     0x410
dev-type:   STM32F1xx_MD
```

这与 Blue Pill 常见的 STM32F103C8 配置一致。ST-Link 日志还显示 `NRST is not
connected`，当前复位使用软件方式；调试时建议额外连接 ST-Link 的 NRST。

暂停 bootloader 时：

```text
PC  = 0x080006b8  (strobePin，启动 LED 闪烁)
SP  = 0x200027d0
RCC_CR   = 0x03038e83
RCC_CFGR = 0x001d040a
GPIOB IDR = 0x00000010  (PB2 为低)
```

HSE 和 PLL 已经锁定，PB2/BOOT1 没有被拉高，所以当前现场不是时钟启动失败，
也不是 BOOT1 按键一直处于按下状态。

## 用户程序向量表

从 Flash 读取到的内容：

```text
0x08002000: 0xf891050f 0xf00cc003 ...
0x08005000: 0x2000bdfe 0x41f0e92d ...
```

合法的 Cortex-M 用户程序通常应满足：

```text
地址 + 0x00: 栈顶地址，通常为 0x2000xxxx
地址 + 0x04: Reset_Handler，必须是 0x0800xxxx 且最低位为 1
```

`0x08002000` 的首字不是有效 RAM 地址；`0x08005000` 的首字虽然被当前检查
逻辑接受，但第二字 `0x41f0e92d` 不在 Flash 地址范围内。

相关代码与修复：

- `hardware.c:181` 的 `checkUserCode()` 现在同时检查栈指针和复位向量：MSP
  必须对齐并位于 SRAM 范围内，Reset_Handler 必须是 Thumb 地址并位于当前用户
  程序的 Flash 范围内。
- `main.c:99` 优先尝试跳转到 `0x08002000`，随后在 `main.c:105` 尝试
  `0x08005000`。
- `hardware.c:191` 的 `setMspAndJump()` 会直接读取第二个向量并跳转。

旧版 bootloader 会把 `0x08005000` 的残留内容误判为有效程序，并跳到非法复位
地址，随后表现为异常、复位或重新开始 LED 启动闪烁。修复后，类似的无效用户
区域会被拒绝，bootloader 将留在 DFU 等待流程，不再执行非法跳转。

## 烧录地址约定

不同文件的烧录地址不能混用：

| 文件 | 用途 | 烧录地址 |
| --- | --- | --- |
| `bootloader_only_binaries/generic_boot20_pc13.bin` | 仅 bootloader | `0x08000000` |
| `sketch_combiner/congratulations_sketch/congratulations_sketch.ino.generic_stm32f103c.bin` | 用户程序 | `0x08002000` |
| `binaries/generic_boot20_pc13.bin` | bootloader + 用户程序合并镜像 | `0x08000000` |

合并工具 `sketch_combiner/bin_merge_tool/main.c` 使用 `0x2000` 作为用户程序偏移。
合并镜像不能再以 `0x08002000` 作为起始地址烧录。

## GDB 调试步骤

先启动 ST-Link GDB server：

```bash
LD_LIBRARY_PATH=/usr/lib st-util
```

另一个终端连接：

```bash
gdb build/maple_boot.elf
```

在 GDB 中执行：

```gdb
set architecture arm
target extended-remote :4242
monitor halt
info registers pc sp
x/2wx 0x08002000
x/2wx 0x08005000
x/wx 0xe000ed08
break jumpToUser
continue
```

如果需要检查时钟初始化：

```gdb
break setupCLK
continue
info registers pc
x/2wx 0x40021000
```

## 后续处理顺序

1. 确认实际烧录的文件名和命令。
2. 确认 bootloader 写入 `0x08000000`，用户程序写入 `0x08002000`。
3. 烧录用户程序后检查 `x/2wx 0x08002000`，首字和第二字必须分别是有效的
   RAM 栈地址和 Flash Thumb 入口。
4. 若向量表正确但 USB 仍不枚举，再检查 Blue Pill 的 PA12/D+、D-、1.5 kΩ
   上拉电阻和 USB 线。
5. `hardware.c:125` 默认按 8 MHz 外部晶振配置 PLL；如果板上晶振是 12 MHz，
   需要定义 `XTAL12M`。当前现场 RCC 已显示 HSE/PLL 正常，因此这不是本次
   现场的首要问题。

## 构建验证

当前 `generic-pc13` 目标使用：

```bash
make -B build_generic-pc13
```

构建成功。修复后的 `build/maple_boot.bin` 需要重新烧录到板子的 `0x08000000`，
然后再观察启动行为。当前工作区已有的源码修改未被覆盖，板子尚未重新烧录，
本次也没有执行擦除或写入操作。

仓库 README 要求 GCC 4.8；当前环境使用 GCC 16.2。现有修改已经解决旧式 `bool`
定义导致的编译错误，但如果向量表修正后 USB 仍不稳定，应优先使用 GCC 4.8，或
使用较低优化级别重新验证。
