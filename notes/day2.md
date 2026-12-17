# Day 2 · 熟悉系统 + 文件与目录

日期：2026-12-15（W1 周二）

## 今天做了什么

- 熟悉系统信息命令：`hostnamectl`、`ip a`、`free -h`、`df -h`、`uname -r`
- 用 `whoami`、`pwd`、`date` 确认当前身份和位置
- 练习目录与文件操作：`mkdir -p`、`cd`、`ls -l`、`touch`、`echo >`、`cat`
- 练习复制、移动、删除：`cp -r`、`mv`、`rm`、`rm -rf`
- 练习软链接：`ln -s`

## 学到的命令

| 命令 | 作用 | 例子 |
|---|---|---|
| `hostnamectl` | 看系统信息、主机名 | `hostnamectl` |
| `ip a` | 看网卡和 IP | `ip a` |
| `free -h` | 看内存 | `free -h` |
| `df -h` | 看磁盘使用 | `df -h` |
| `uname -r` | 看内核版本 | `uname -r` |
| `mkdir -p` | 一次建多级目录 | `mkdir -p ~/lab/{dir1,dir2}` |
| `ls -lh` | 列目录（详细、可读大小） | `ls -lh /etc` |
| `touch` | 建空文件 | `touch a.txt` |
| `echo >` | 写入文件（覆盖） | `echo "hi" > a.txt` |
| `cp -r` | 递归复制目录 | `cp -r dir1 dir3/` |
| `mv` | 移动 / 改名 | `mv a.txt b.txt` |
| `rm -rf` | 递归强制删除 | `rm -rf dir3/` |
| `ln -s` | 建软链接 | `ln -s ~/lab/a.txt ~/lab/slink` |
| `cat` | 看文件内容 | `cat a.txt` |

## 踩的坑 / 注意事项

1. **`rm -rf` 没有回收站** —— 删之前先 `ls` 确认路径，尤其别在 `~` 或 `/` 下顺手敲
2. **`ln -s` 相对路径容易失效** —— 建软链接用绝对路径更稳
3. **`mkdir` 只能建一级** —— 要建多级目录必须加 `-p`
4. **输入密码不回显** —— Linux 的正常行为，输完直接回车

## 明天第一件事

`find` 与 `grep`：按名字、类型、时间、大小找文件，按关键字过滤文本
