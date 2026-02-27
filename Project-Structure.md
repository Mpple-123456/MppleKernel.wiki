# 项目结构

MppleOS 项目的主要文件及其功能说明如下：
.
├── boot.asm # 引导程序（实模式 → 保护模式）
├── kernel.cpp # 内核主代码（所有功能实现）
├── linker.ld # 链接脚本（定义内核内存布局）
├── make.py # 图形化构建工具（Python + Tkinter）
├── install.sh # 将系统写入 USB 设备的脚本
├── installbash.sh # 自动安装依赖的脚本（支持多发行版）
└── README.md # 项目简介（需自行创建）

## 核心文件详解

- **boot.asm**：16 位实模式引导代码，负责加载内核、开启 A20 线、进入保护模式并跳转到 `kernel_main`。
- **kernel.cpp**：包含所有内核功能：
  - VGA 文本模式输出（`PUTCHAR`, `OUT` 等宏）
  - PS/2 键盘驱动（`getchar`）
  - 命令行解析（`run_command`）
  - 错误处理（`panic` 和 `ASSERT`）
  - 桌面环境（`Desktop` 函数）
- **linker.ld**：将内核代码链接到物理地址 `0x10000`，并正确放置各个段（`.text`, `.rodata`, `.data`, `.bss`）。
- **make.py**：提供图形界面，一键完成编译、链接、生成二进制和制作镜像。
- **install.sh**：用于将 `MppleKernel.img` 写入 USB 设备，供真实硬件启动。

## 依赖文件

- `g++`, `ld`, `objcopy`, `nasm`, `qemu-system-i386`：构建和运行必需。
- Python 3 + Tkinter：运行 `make.py` 所需。