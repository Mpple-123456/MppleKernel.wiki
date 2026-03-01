# 项目结构

Mpple Kernel 项目采用清晰的目录组织，方便维护和扩展。以下是各文件夹和文件的说明。
.
├── boot/ # 引导相关文件
│ ├── boot.asm # 传统引导程序（实模式→保护模式）
│ └── grub.cfg # GRUB 配置文件（用于制作 ISO）
├── kernel/ # 内核源码
│ ├── kernel.cpp # 主内核代码（所有功能实现）
│ └── linker.ld # 链接脚本（定义内核内存布局）
├── build/ # 构建脚本（所有构建命令在此运行）
│ ├── build.sh # 命令行构建脚本
│ └── make.py # 图形化构建工具（Python + Tkinter）
├── install.sh # 将内核镜像写入 USB 设备的脚本（传统引导）
├── installbash.sh # 自动安装依赖的脚本（支持多发行版）
└── README.md # 项目简介

## 核心文件详解

### `boot/boot.asm`
- 16 位实模式引导代码，由 BIOS 加载到 `0x7C00`。
- 初始化段寄存器、栈，加载内核到 `0x10000`，开启 A20 线，进入保护模式并跳转到内核入口。

### `boot/grub.cfg`
- GRUB 配置文件，用于制作 ISO 镜像时指定内核路径和启动选项。

### `kernel/kernel.cpp`
- 内核主文件，包含：
  - VGA 文本模式输出（`PUTCHAR`, `OUT` 等宏）
  - PS/2 键盘驱动（`getchar`, `read_line`）
  - 错误处理（`panic` 和 `ASSERT`）
  - 命令行解析（支持 `help`, `clear`, `echo`, `ver`, `poweroff`, `reboot`, `RESETKB`, `desktop`）
  - 桌面环境（`Desktop` 函数）
  - Multiboot 头部（条件编译，用于 GRUB 引导）

### `kernel/linker.ld`
- 链接脚本，将内核代码放置在 `0x10000`，并正确排列 `.multiboot`、`.text`、`.rodata`、`.data`、`.bss` 段。

### `build/build.sh`
- 命令行构建脚本，支持编译、链接、制作软盘镜像、制作 ISO、运行 QEMU 等功能。
- 必须在 `build/` 目录下运行，通过选项控制行为。

### `build/make.py`
- 图形化构建工具，提供按钮式操作，适合新手或快速迭代。
- 自动检测项目根目录，支持 GRUB 版本编译。

### `install.sh`
- 将 `MppleKernel.img`（传统软盘镜像）写入 USB 设备，用于物理机启动。
- **警告：会覆盖设备上的所有数据！**

### `installbash.sh`
- 自动安装所有开发依赖，支持 Debian/Ubuntu、Fedora、Arch、openSUSE、Alpine 等发行版。