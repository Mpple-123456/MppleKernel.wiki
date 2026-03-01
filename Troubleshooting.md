# 故障排除

本文档列出 Mpple Kernel 启动和运行过程中的常见问题及解决方法。

## 启动阶段问题

### 1. QEMU 启动后卡在“Booting from Hard Disk...”无响应
- **可能原因**：引导程序未正确写入磁盘镜像，或 `boot.bin` 损坏。
- **解决方法**：重新执行“制作软盘镜像”步骤。也可手动检查镜像：
  ```bash
  dd if=MppleKernel.img bs=512 count=1 | xxd
应看到以 0x55 0xAA 结尾的引导代码。

2. 屏幕显示“Kernel loaded successfully!”后无反应
可能原因：内核未被正确执行，可能由于内核入口地址错误或内核代码崩溃。

解决方法：在 kernel_main 开头添加调试输出：

cpp
volatile uint16_t* debug = (uint16_t*)0xB8000;
debug[0] = (0x0F << 8) | 'K';
重新编译运行，观察左上角是否出现 K。如果没有，则问题出在引导跳转；如果有，则问题在后续代码中。

3. 屏幕显示“KERNEL PANIC: ...”后重启
可能原因：内核中的 ASSERT 失败，通常由于空指针、数组越界等。

解决方法：根据屏幕上的错误信息定位代码。例如，如果提示 strequal: NULL argument，说明某处调用了 strequal 并传入了空指针，需检查调用处。

4. GRUB 引导时报错 “no multiboot header found”
可能原因：编译时未定义 -DGRUB，或 .multiboot 段未被正确包含。

解决方法：

确保使用 --grub 选项编译（如 ./build.sh --grub -a）。

检查 kernel.elf 是否包含 .multiboot 段：

bash
objdump -h kernel.elf | grep multiboot
如果缺失，可在 kernel.cpp 中为结构体添加 __attribute__((used)) 强制保留。

运行阶段问题
5. 输入命令后无响应或显示乱码
可能原因：键盘输入未被正确处理，或缓冲区溢出。

解决方法：检查 getchar 函数是否正确读取扫描码。在 QEMU 中可尝试按下不同按键观察反应。如果乱码，可能是字符映射表错误，检查 base_map 和 shift_map。

6. Caps Lock 指示灯不亮
说明：Mpple Kernel 不控制键盘指示灯，仅通过软件状态跟踪。屏幕右上角会显示 CAPS 提示。

7. 桌面中按数字键无反应
可能原因：getchar 未正确返回数字键的 ASCII 码。

解决方法：在 Desktop 函数中添加调试输出，显示接收到的字符值，确认数字键是否被正确识别。

真实硬件问题
8. 从 USB 启动时显示“Failed to load kernel”
可能原因：

USB 不被 BIOS 识别，尝试换一个 USB 接口（建议用机箱后置）。

引导扇区数不足，内核体积超过加载范围。

BIOS 设置问题，需启用 Legacy USB Support，并选择正确的启动模式（如 USB-HDD）。

解决方法：

增大 boot.asm 中的 mov al, 值（如 120）。

使用 lsblk 确认 U 盘设备名，重新执行 install.sh。

9. 真实硬件上键盘无响应
可能原因：USB 键盘在实模式下未被 BIOS 正确初始化。

解决方法：进入 BIOS，启用 Legacy USB Support 或 USB Keyboard Support。如果仍不行，尝试使用 PS/2 键盘。

其他问题
10. make.py 无法启动或报错
可能原因：Python 未安装，或缺少 Tkinter 模块。

解决方法：安装 Python 3 和 Tkinter：

Debian/Ubuntu：sudo apt install python3 python3-tk

Fedora：sudo dnf install python3 python3-tkinter

Arch：sudo pacman -S python python-tk

11. 如何报告问题？
请访问 GitHub 仓库的 Issues 页面，提供详细的错误描述、日志和重现步骤。