# 编译系统

MppleKernel 提供了图形化构建工具 `make.py`，可自动完成编译、链接、生成二进制和制作镜像的全过程。

## 环境准备

- 安装依赖（可使用 `installbash.sh` 自动安装）：
  sudo ./installbash.sh
确保当前目录包含 kernel.cpp, boot.asm, linker.ld 等源文件。

启动构建工具
在终端中执行：
    python3 make.py
将打开一个图形窗口。

构建步骤
选择工作目录：点击“浏览”选择项目根目录（通常就是当前目录）。

编译内核：点击“1. 编译内核”，将 kernel.cpp 编译为 kernel.o。

链接内核：点击“2. 链接内核”，生成 ELF 文件 kernel.elf。

生成二进制：点击“3. 生成二进制”，转换为纯二进制 kernel.bin。

制作镜像：点击“4. 制作镜像”，将 boot.bin 和 kernel.bin 合并为 MppleKernel.img。

一键构建
点击 “全部执行 (1-4)” 按钮，可自动完成以上所有步骤。

运行与清理
运行 QEMU：点击“5. 运行 QEMU”启动模拟器。

停止 QEMU：点击“停止 QEMU”或关闭 QEMU 窗口。

清理文件：点击“6. 清理文件”删除所有生成的目标文件、二进制和镜像。

手动构建（备选）
如果无法使用图形界面，也可手动执行命令：

    g++ -m32 -ffreestanding -nostdlib -fno-builtin -fno-exceptions -fno-rtti -O2 -c kernel.cpp -o kernel.o - std=c++11
    ld -m elf_i386 -T linker.ld -o kernel.elf kernel.o
    objcopy -O binary kernel.elf kernel.bin
    nasm -f bin boot.asm -o boot.bin
    dd if=/dev/zero of=MppleKernel.img bs=512 count=2880
    dd if=boot.bin of=MppleKernel.img conv=notrunc
    dd if=kernel.bin of=MppleKernel.img seek=1 conv=notrunc
    qemu-system-i386 -drive format=raw,file=MppleKernel.img -fda MppleKernel.img -snapshot