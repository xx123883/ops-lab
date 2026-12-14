# Day 1 · 环境搭建与基础命令

日期：2026-12-__

## 一、环境信息

| 项 | 值 |
|---|---|
| 系统版本 | Rocky Linux 9.x |
| 主机名 | |
| IP 地址 | |
| 网卡名 | |
| CPU / 内存 / 磁盘 | |

命令：`hostnamectl`　`ip a`　`free -h`　`df -h`　`uname -r`

## 二、今天学的命令

| 命令 | 作用 | 例子 |
|---|---|---|
| `ls` | 列目录 | `ls -lh /etc` |
| `cp` | 复制 | `cp -r /etc/nginx /tmp/` |
| `mv` | 移动 / 改名 | `mv a.txt b.txt` |
| `rm` | 删除 | `rm -rf /tmp/test` |
| `find` | 按条件查找 | `find /etc -name "*.conf"` |
| `grep` | 过滤文本 | `grep -i error /var/log/messages` |
| `>` `>>` `2>` | 重定向 | `ls > /tmp/list.txt` |
| `\|` | 管道 | `ps aux \| grep nginx` |
| `vim` | 编辑器 | `vim /etc/hosts` |

## 三、练习

- [ ] 建目录 `/tmp/lab/{a,b,c}`（用一条命令）
- [ ] 把 `/etc` 下 3 天内修改过的 `.conf` 文件找出来，存到 `/tmp/conf.list`
- [ ] 用 `grep` + 重定向，把 `/var/log/messages` 里含 `error` 的行存到 `/tmp/err.txt`

## 四、踩的坑

> 每条写：现象 → 我以为是 → 实际原因 → 怎么解决

1.

## 五、明天第一件事

-
