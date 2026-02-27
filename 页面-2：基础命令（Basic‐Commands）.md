
#### **页面 2：基础命令（Basic-Commands）**

# 基础命令参考

MppleOS 启动后进入命令行界面，提示符为 `>`。以下是支持的所有命令：

## 📟 系统命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `help` | 显示帮助信息 | `help` |
| `clear` | 清屏 | `clear` |
| `ver` | 显示内核版本 | `ver` |
| `poweroff` | 关闭系统 | `poweroff` |
| `shutdown` | 同 poweroff | `shutdown` |
| `reboot` | 重启系统 | `reboot` |
| `RESETKB` | 重置键盘状态（Caps/Shift） | `RESETKB` |

## 📝 文件系统命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `ls` | 列出所有文件 | `ls` |
| `touch <name>` | 创建空文件 | `touch test.txt` |
| `rm <name>` | 删除文件 | `rm test.txt` |
| `write <name> <content>` | 写入文件内容 | `write test.txt Hello` |
| `cat <name>` | 显示文件内容 | `cat test.txt` |

## 🧮 应用程序命令

| 命令 | 说明 | 示例 |
|------|------|------|
| `calc` | 启动计算器 | `calc` |
| `desktop` | 进入桌面环境 | `desktop` |
| `run <progname>` | 运行外部程序 | `run calc` |
| `lua <code>` | 执行 Lua 代码 | `lua print('Hello')` |

## 🔤 使用技巧

- **退格键**：删除前一个字符
- **方向键**：暂不支持历史命令
- **Caps Lock**：切换字母大小写，右上角有状态提示
- **Shift**：临时切换大小写或输入符号