FAQ - 常见问题解答
1. 构建与安装
Q: 如何编译 MppleOS？
A: 使用项目提供的 make.py 脚本（需 Python 3 + Tkinter）。运行 python3 make.py，点击“1. 编译内核”、“2. 链接内核”、“3. 生成二进制”、“4. 制作镜像”即可生成 MppleKernel.img。也可以一键点击“全部执行 (1-4)”。

Q: 编译时提示找不到头文件或命令？
A: 请确保已安装必要的开发工具：g++、nasm、ld、objcopy、qemu-system-i386。可以使用项目提供的 installbash.sh 脚本自动安装依赖（支持多种 Linux 发行版）。

Q: 如何将系统安装到 USB 启动盘？
A: 运行 sudo ./install.sh，按照提示选择目标设备（如 /dev/sdb），输入 YES 确认后即可写入。注意：该操作会销毁设备上的所有数据！

Q: 可以在 Windows 上构建吗？
A: 推荐使用 WSL（Windows Subsystem for Linux）安装 Ubuntu，然后在 WSL 中运行构建脚本。也可以在 Windows 上安装 MinGW 和 QEMU 手动编译，但 make.py 的图形界面可能无法正常运行。

2. 运行与使用
Q: 启动后屏幕显示“Kernel loaded successfully!”但黑屏？
A: 这通常是内核未正确执行。可能原因：

引导扇区读取的扇区数不足（boot.asm 中 mov al, 100 应足够，但如果内核超过 50KB 需调整）。

内核入口地址错误（链接脚本 linker.ld 应设置为 0x10000）。

内核代码本身存在 bug。建议先在 kernel_main 开头添加直接写显存的调试字符（如显示 'K'）来确认内核是否被调用。

Q: 输入命令后无响应或显示乱码？
A: 检查键盘是否被正确识别。MppleOS 使用 PS/2 键盘轮询，在真实硬件上需确保 BIOS 中启用 Legacy USB Support。在 QEMU 中默认支持。

Q: run 命令总是提示“Program not found”？
A: run 命令为预留功能，当前内核未包含任何外部程序。如果你想添加自己的程序，需要修改内核，将程序二进制合并到内核映像，并在 programs 数组中添加对应条目。

Q: 如何退出桌面环境？
A: 在桌面中按数字键 1（EXIT）即可返回命令行。

Q: 为什么我的键盘 Caps Lock 灯不亮，但输入是大写？
A: MppleOS 通过软件维护 Caps Lock 状态，不会更新键盘指示灯。屏幕右上角会显示 CAPS 提示，表示大写锁定已开启。再按一次 Caps Lock 即可关闭。

Q: 如何重启或关机？
A: 输入 reboot 重启，输入 poweroff 或 shutdown 关机（QEMU 中会退出模拟器，真实硬件上可能无效，需使用键盘控制器复位）。

3. 功能与定制
Q: MppleOS 支持文件系统吗？
A: 当前版本未启用文件系统，但代码中预留了内存文件系统结构。开发者可以自行启用并添加 ls, touch 等命令。

Q: 支持运行 Lua 脚本吗？
A: 当前版本未集成 Lua。如需 Lua 支持，请参考 Wiki 中的 Lua 集成指南自行添加。

Q: 如何添加自己的命令？
A: 在 kernel_main 的命令循环中添加新的 if 分支即可。例如：

c
if (strequal(cmd_buf, "mycmd")) {
    OUT("My command executed!");
    continue;
}
Q: 如何修改启动 Logo？
A: 修改 draw_logo 函数中的 logo 数组即可。

4. 故障排除
Q: 内核崩溃，显示红色“KERNEL PANIC”信息然后重启？
A: 这是内核的 panic 机制被触发，通常是由于代码中某个断言失败（如空指针访问）。请根据屏幕上的错误信息定位问题。常见原因：

未初始化的指针

数组越界

调用了未定义的函数

Q: QEMU 启动后卡在“Booting from Hard Disk...”？
A: 可能是引导程序未正确写入或磁盘映像损坏。请重新执行 make.py 的“制作镜像”步骤，或手动检查 boot.bin 和 kernel.bin 是否存在。

Q: 在真实硬件上启动时显示“Failed to load kernel”？
A: 引导程序读取扇区失败。可能原因：

U 盘不被识别，尝试更换 USB 接口或使用 USB-HDD 模式。

引导扇区数不足，尝试在 boot.asm 中增大 mov al, 的值（例如 120 扇区）。

磁盘几何参数不匹配，尝试使用 LBA 读取（代码中已支持，但可能需要修改）。

5. 其他
Q: MppleOS 的版本号含义？
A: 版本号遵循 主版本.次版本.修订号 格式。当前最新稳定版为 v1.0.3。

Q: 如何报告问题或贡献代码？
A: 请访问 GitHub 仓库的 Issues 页面提交问题，或通过 Pull Request 贡献代码。欢迎任何形式的反馈！