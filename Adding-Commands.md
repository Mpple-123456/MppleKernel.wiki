# 添加新命令

为 MppleKernel 添加自定义命令非常简单，只需在 `kernel_main` 的命令循环中增加一个分支即可。以下以添加一个 `hello` 命令为例，该命令输出 “Hello, Mpple Kernel!”。

## Tips：可能无法启动内核

## 步骤

1. **打开 `kernel.cpp`**，找到 `kernel_main` 函数中的主循环（`while (1) { ... }`）。
2. **在命令分支列表中添加新分支**，例如放在 `if (strequal(cmd_buf, "desktop"))` 之前或之后：

   ```cpp
   if (strequal(cmd_buf, "hello")) {
       OUT("Hello, MppleOS!");
       continue;
   }
3.（可选）更新帮助信息，在 help 命令的输出中添加一行：

```cpp
if (strequal(cmd_buf, "help")) {
    OUT("help     - Show this help");
    OUT("clear    - Clear screen");
    OUT("echo     - Echo a message");
    OUT("hello    - Say hello");  // 新增
    // ... 其他命令
}
//重新编译内核，使用 make.py 执行编译、链接、生成镜像。

//测试：启动系统，输入 hello 应看到输出 “Hello, MppleKernel!”。

//命令带参数
//如需解析参数（如 echo Hello），可直接操作 cmd_buf 字符串。例如：

```cpp
if (cmd_buf[0] == 'e' && cmd_buf[1] == 'c' && cmd_buf[2] == 'h' && cmd_buf[3] == 'o' && cmd_buf[4] == ' ') {
    OUT(cmd_buf + 5);  // 输出空格后的内容
    continue;
}
/*
注意事项
所有命令均区分大小写，确保比较时使用小写。

添加新命令后，建议同时在 help 中列出，方便用户知晓。

如果命令需要较复杂的功能，可以将逻辑封装为单独的函数，在分支中调用。
*/