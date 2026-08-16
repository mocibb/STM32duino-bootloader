# Arduino + STM32duino Bootloader DFU 手动烧录

本文记录使用 Arduino 编译用户程序，并通过本仓库的 Maple DFU bootloader
手动烧录 `.bin` 文件的流程。命令以 Linux 为例。

## 1. 烧录地址和设备

本仓库的 DFU 设备通常枚举为 `1eaf:0003`。DFU Alternate Setting 与 Flash
地址的对应关系如下：

| Alt | 地址 | 用途 |
| --- | --- | --- |
| 0 | - | RAM 下载占位项，当前不支持 |
| 1 | `0x08005000` | 旧版 Maple 用户程序地址 |
| 2 | `0x08002000` | 当前推荐的用户程序地址 |

当前 Arduino 上传日志中如果出现 `Setting Alternate Setting #2`，就应使用
Alt 2，也就是 `0x08002000`。

DFU 只能写用户程序区域，不能覆盖 bootloader 本身。bootloader 位于
`0x08000000`，首次安装或升级 bootloader 时应使用 ST-Link、OpenOCD 或串口
烧录工具；相关地址约定见 [BLUE_PILL_DEBUG.md](BLUE_PILL_DEBUG.md)。

另外，`.bin` 是不带地址信息的原始二进制文件，烧录地址由 `-a` 指定的 DFU
Alternate Setting 决定，不能把 Alt 1 和 Alt 2 混用。

## 2. 使用 Arduino 编译 `.bin`

### Arduino IDE

1. 打开 Arduino 用户程序工程。
2. 选择与实际 bootloader、芯片和引脚定义匹配的 STM32F103 板卡、Variant。
3. 如果 Arduino IDE 提供上传方式选项，选择 `STM32duino bootloader` 或
   `Maple DFU`。这个选择通常也会使用 Alt 2 对应的链接地址。
4. 执行 `Sketch -> Export Compiled Binary`。
5. 在 sketch 目录中找到类似 `SketchName.ino.bin` 的文件。

手动 DFU 应使用只包含用户程序的 `.bin`。如果同时生成了带 bootloader 的
`*.with_bootloader.bin`，不要把它直接作为 Alt 2 用户程序烧录。

“支持串口”或“等待串口”选项不影响 `.bin` 的编译，只影响自动上传完成后
Arduino 是否继续等待运行时串口。如果用户程序没有启用 USB CDC Serial，或
运行时设备显示为 `/dev/ttyACM0` 而不是配置的 `/dev/ttyUSB0`，可以关闭该选项。

### Arduino CLI

使用与 Arduino IDE 完全相同的板卡 FQBN：

```bash
arduino-cli compile --fqbn <与Arduino IDE相同的FQBN> --export-binaries /path/to/Sketch
```

编译结果通常为：

```text
/path/to/Sketch/Sketch.ino.bin
```

如果要确认程序链接到了哪个地址，可以检查 ELF 文件的 section：

```bash
arm-none-eabi-objdump -h /path/to/Sketch/Sketch.ino.elf | grep -E '\.isr_vector|\.text'
```

当前推荐结果应显示从 `0x08002000` 开始。如果程序链接在 `0x08005000`，应
使用 Alt 1；更重要的是，Arduino 的 board、Variant 和 bootloader 配置必须
保持一致，不能只靠改变 DFU 命令来修正错误的链接地址。

## 3. 让开发板进入 DFU 模式

连接原生 USB 数据线，然后按下开发板 Reset，或重新插拔 USB。bootloader 的
等待窗口内执行：

```bash
lsusb -d 1eaf:0003
dfu-util -l
```

应能看到 `1eaf:0003` 设备。设备只在 bootloader 等待窗口内出现是正常的；
程序启动后，它可能切换为运行时串口设备或直接消失。

如果没有设备，先确认 USB 线支持数据传输，再重新按 Reset。普通 generic
板还需要确认 PA11/PA12 的 USB 连接、D+ 上拉和本仓库所选的板卡目标匹配。

## 4. 手动烧录 Arduino 用户程序

使用当前推荐的 Alt 2：

```bash
dfu-util -d 1eaf:0003 -a 2 -D /absolute/path/to/Sketch.ino.bin
```

如果当前用户程序明确按旧地址 `0x08005000` 链接，则使用 Alt 1：

```bash
dfu-util -d 1eaf:0003 -a 1 -D /absolute/path/to/Sketch.ino.bin
```

如果遇到权限错误，可以临时使用 `sudo`：

```bash
sudo dfu-util -d 1eaf:0003 -a 2 -D /absolute/path/to/Sketch.ino.bin
```

不要使用 `-a 0`。Alt 0 是保留的 RAM 下载项，本 bootloader 已经移除了 RAM
写入功能；也不要把普通 STM32 DfuSe 工具的地址参数直接套到这里，Maple DFU
通过 Alternate Setting 选择用户 Flash 地址。

成功时应看到类似结果：

```text
Download ... 100%
Download done.
state(8) = dfuMANIFEST-WAIT-RESET, status(0) = No error condition is present
Done!
Resetting USB to switch back to runtime mode
```

其中 `status(0)` 和 `Done!` 表示 DFU 下载已经完成。之后如果 Arduino 继续
显示：

```text
Waiting for /dev/ttyUSB0 serial... Timed out.
Failed uploading: uploading error: exit status 1
```

这表示自动上传器没有等到配置的运行时串口，不等于 DFU 写入失败。手动烧录
时可以通过观察程序运行、LED 或重新枚举的串口来验证结果。

## 5. 烧录后检查

```bash
dfu-util -l
lsusb
ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

常见情况：

- DFU 设备消失，程序正常运行：烧录成功，运行时不再是 DFU 模式。
- 出现 `/dev/ttyACM0`：这是常见的 USB CDC 串口，应在 Arduino 中选择该端口。
- 只看到原来的 `/dev/ttyUSB0`：它可能是独立的 USB 转串口设备，不一定是
  STM32 的运行时 USB 串口。
- 没有运行时串口但程序功能正常：用户程序可能没有启用 USB CDC Serial，
  这不影响 DFU 烧录结果。

## 6. 常见问题

### 找不到 `1eaf:0003`

开发板不在 DFU 等待窗口、Reset 时机不对、USB 线无数据功能或设备权限不足。
重新按 Reset 并立即运行 `dfu-util -l`；必要时使用 `sudo` 验证是否为权限问题。

### 下载完成但程序不运行

首先确认 Arduino 选择的 Variant 与硬件一致，再确认 ELF 的向量表地址和
DFU Alt 一致：当前推荐组合是 `0x08002000` + `-a 2`。错误地把 Alt 1、Alt 2
或带 bootloader 的镜像混用，会导致 bootloader 找不到有效用户程序。

### Arduino 报上传失败，但 DFU 已显示 `Done!`

检查 Arduino 的“支持串口/等待串口”设置，或选择实际重新枚举的运行时串口。
如果不需要 USB 串口，可以关闭该等待功能；它与 DFU 数据是否成功写入是两个
独立阶段。

