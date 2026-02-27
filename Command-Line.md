# 命令行界面

MppleOS 启动后默认进入命令行界面，提示符为 `>`。您可以通过键盘输入命令与系统交互。

## 基本操作

- **输入命令**：直接键入命令，按回车执行。
- **退格键**：删除光标前的字符。
- **Caps Lock**：切换字母大小写，屏幕右上角会显示 `CAPS` 提示。
- **Shift**：临时切换大小写或输入符号（如 `!@#$`）。

## 支持的命令

当前版本支持以下命令：

| 命令 | 说明 | 示例 |
|------|------|------|
| `help` | 显示帮助信息 | `help` |
| `clear` | 清空屏幕 | `clear` |
| `echo <text>` | 回显文本 | `echo Hello` |
| `ver` | 显示内核版本 | `ver` |
| `poweroff` | 关闭系统 | `poweroff` |
| `shutdown` | 同 `poweroff` | `shutdown` |
| `reboot` | 重启系统 | `reboot` |
| `RESETKB` | 重置键盘状态 | `RESETKB` |
| `run <progname>` | 运行外部程序（预留） | `run anyname` |
| `desktop` | 进入桌面环境 | `desktop` |

## 退出 Shell

Shell 是系统的主界面，无法直接“退出”。输入 `poweroff` 或 `shutdown` 可关闭系统，输入 `reboot` 重启。输入 `desktop` 可切换到桌面环境，在桌面中按 `1` 可返回命令行。