# 构建指南

## 环境要求

- Linux 环境（推荐 Ubuntu/Debian）或 WSL
- 工具链：`g++`, `ld`, `objcopy`, `nasm`
- 模拟器：`qemu-system-i386`
- Python 3 + Tkinter（可选，用于图形化工具）

一键安装所有依赖：
```bash
sudo ./installbash.sh
目录结构
项目根目录下应包含以下文件夹：

boot/：引导相关文件

kernel/：内核源码

build/：构建脚本（所有命令在此运行）

构建步骤
进入 build/ 目录：

bash
cd build
编译内核（使用命令行脚本）：

bash
./build.sh --grub -a
或使用图形化工具：

bash
python3 make.py
运行 QEMU：

bash
./build.sh -r
生成的文件
MppleKernel.img：软盘镜像（传统引导）

MppleKernel.iso：GRUB ISO 镜像

中间文件（.o, .elf, .bin）位于 build/ 目录内

清理
bash
./build.sh -C