# 添加新命令

为 MppleKernel 添加自定义命令非常简单，只需在 `kernel_main` 的命令循环中增加一个分支即可。以下以添加一个 `hello` 命令为例，该命令输出 “Hello, Mpple Kernel!”。

## 步骤

1. **打开 `kernel.cpp`**，找到 `kernel_main` 函数中的主循环（`while (1) { ... }`）。
2. **在命令分支列表中添加新分支**，例如放在 `if (strequal(cmd_buf, "desktop"))` 之前或之后：

   ```cpp
   if (strequal(cmd_buf, "hello")) {
       OUT("Hello, MppleOS!");
       continue;
   }

## Tips：可能无法启动内核