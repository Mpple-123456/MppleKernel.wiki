# 常见问题解答

## 1. 构建与安装

### Q: 如何编译内核？
A: 进入 `build/` 目录，运行 `./build.sh --grub -a` 即可编译内核并生成软盘镜像和 GRUB ISO。如果不需要 GRUB 支持，可去掉 `--grub`。

### Q: 编译时提示找不到 `kernel.cpp` 或 `linker.ld`？
A: 请确保在 `build/` 目录下运行脚本，且 `kernel/` 文件夹与 `build/` 同级。可以通过 `ls ../kernel/` 确认文件是否存在。

### Q: 如何制作 UEFI 启动镜像？
A: 在 `build.sh` 中添加 `--uefi` 选项（需安装 `grub-efi` 和 `mtools`）。例如：
```bash
./build.sh --grub --uefi -a
此命令会生成同时支持 BIOS 和 UEFI 的混合 ISO。

Q: 安装依赖时提示找不到包？
A: 请检查您的 Linux 发行版是否在支持列表中。脚本支持 Debian/Ubuntu、Fedora、Arch、openSUSE、Alpine。如果您的发行版不在列表中，请手动安装以下软件：

g++, ld, objcopy (binutils)

nasm

qemu-system-i386

python3, python3-tk

grub-common, grub-pc-bin, xorriso（用于 ISO）

grub-efi, mtools, ovmf（用于 UEFI）

Q: 如何将内核安装到 USB 设备？
A: 运行根目录下的 install.sh 脚本（需要 root 权限）：

bash
sudo ./install.sh
按照提示选择目标设备（如 /dev/sdb），输入 YES 确认后写入。警告：该操作会销毁设备上的所有数据！

2. 运行与使用
Q: QEMU 启动后黑屏或无响应？
A: 尝试使用 ISO 镜像启动（./build.sh -r 默认优先 ISO）。如果仍然黑屏，可在 kernel_main 开头添加调试输出，例如：

cpp
volatile uint16_t* debug = (uint16_t*)0xB8000;
debug[0] = (0x0F << 8) | 'K';
重新编译运行，观察左上角是否出现 K。如果没有，说明引导程序未正确跳转；如果有，问题在后续代码中。

Q: 如何退出桌面环境？
A: 在桌面中按数字键 1（EXIT）即可返回命令行。

Q: 为什么 Caps Lock 灯不亮，但输入是大写？
A: Mpple Kernel 不控制键盘指示灯，但屏幕右上角会显示 CAPS 提示。再次按 Caps Lock 可切换状态。

Q: reboot 或 poweroff 命令在真实硬件上无效？
A: 这些命令使用键盘控制器复位或 QEMU 专用端口，在真实硬件上可能无法正常工作。如需重启，可手动按机箱重启键。

3. 功能与定制
Q: 如何添加自己的命令？
A: 在 kernel.cpp 中 kernel_main 的命令循环里添加新的 if 分支即可。详细步骤请参考 Wiki 的“添加新命令”页面。

Q: 如何修改启动 Logo？
A: 修改 draw_logo 函数中的 logo 数组即可。注意保持每行长度不超过屏幕宽度（80 字符）。

Q: 内核支持文件系统吗？
A: 当前版本未启用文件系统，但代码中预留了内存文件系统的结构，开发者可自行实现。

Q: 如何添加 Lua 脚本支持？
A: 需要将 Lua 源码集成到内核中，并修改编译脚本。具体可参考 Wiki 中的“Lua 集成”指南（需自行创建）。

4. 故障排除
Q: 内核崩溃，显示红色“KERNEL PANIC”信息后重启？
A: 这是 panic 机制被触发，通常由于断言失败（如空指针、数组越界）。请根据屏幕上的错误信息定位代码。例如，如果提示 strequal: NULL argument，检查调用 strequal 的地方是否传入了空指针。

Q: GRUB 引导时报错 “no multiboot header found”？
A: 请确保编译时使用了 --grub 选项（定义 -DGRUB），并且 kernel.elf 中包含 .multiboot 段。可通过以下命令验证：

bash
objdump -h kernel.elf | grep multiboot
如果缺失，可在 kernel.cpp 中为 Multiboot 结构体添加 __attribute__((used)) 强制保留。

Q: 制作 ISO 时提示 “mformat: command not found”？
A: 需要安装 mtools 包：

bash
sudo apt install mtools   # Debian/Ubuntu
sudo dnf install mtools   # Fedora
sudo pacman -S mtools     # Arch
Q: 在 WSL 中制作 ISO 失败，提示权限错误？
A: 脚本会自动检测当前目录是否在 /mnt/ 下，并使用临时目录 /tmp 生成 ISO，最后复制回原目录。如果仍然失败，请手动将项目复制到 WSL 原生文件系统（如 /home/用户名/）再运行。

Q: 如何报告问题？
A: 请访问 GitHub 仓库的 Issues 页面，提供以下信息：

问题描述和重现步骤

内核版本和构建环境

相关日志或截图