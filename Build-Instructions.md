页面 1：构建指南（Build-Instructions）
# 构建 MppleOS

## 📋 环境要求

- Linux 环境（推荐 Ubuntu/Debian）或 WSL
- 基础工具链：g++, nasm, ld, objcopy
- QEMU 模拟器（用于测试）
- Python 3 + Tkinter（用于构建工具）

可以使用项目提供的 `installbash.sh` 脚本一键安装所有依赖：

```bash
sudo ./installbash.sh
🔨 使用 make.py 构建
MppleOS 提供了图形化的构建工具 make.py：

bash
python3 make.py
构建步骤
选择工作目录：点击“浏览”选择项目根目录

编译内核：点击“1. 编译内核”

链接内核：点击“2. 链接内核”

生成二进制：点击“3. 生成二进制”

制作镜像：点击“4. 制作镜像”

构建完成后，会在当前目录生成 MppleKernel.img 文件。

一键构建
点击 “全部执行 (1-4)” 按钮，可自动完成所有构建步骤。

🐞 在 QEMU 中测试
点击 “5. 运行 QEMU” 按钮，或手动执行：

qemu-system-i386 -drive format=raw,file=MppleKernel.img -fda MppleKernel.img -snapshot
💾 安装到 USB 设备
使用项目提供的 install.sh 脚本：

sudo ./install.sh
按照提示选择目标设备（如 /dev/sdb），输入 YES 确认后，即可将系统写入 USB 设备。

⚠️ 注意事项
确保有足够的磁盘空间（至少 10MB）

写入 USB 设备会销毁设备上的所有数据，请提前备份

如果编译失败，请检查工具链是否正确安装
