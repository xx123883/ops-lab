# Day 1 · 环境搭建 + GitHub 仓库

日期：2026-12-14

## 环境信息

| 项 | 值 |
|---|---|
| 系统 | Rocky Linux 9.9 (Blue Onyx) |
| 内核 | 5.14.0-741.22.1.el9_9.x86_64 |
| 主机名 | rocky-csa |
| IP | 192.168.109.130（ens160，NAT / DHCP） |
| CPU / 内存 / 磁盘 | 4 vCPU / 4 GB / 40 GB（VMware） |
| 用户 | caoxiang（管理员，有 sudo） |
| 快照 | `base-clean`（装完系统、未做任何实验） |

## 今天做了什么

- VMware Workstation 新建虚机，装 Rocky 9.9（Minimal Install），自动分区
- 创建用户 `caoxiang` 并勾选 administrator，验证 `sudo whoami` → root
- 验证 root 密码、`su -` 切换正常
- 主机名从 localhost 改为 `rocky-csa`
- 从 Windows 用 SSH 连入：`ssh caoxiang@192.168.109.130`
- 打快照 `base-clean`
- 建 GitHub 仓库 `ops-lab`，推送 README + 本文件

## 学到的命令

```bash
hostnamectl              # 系统信息
ip a                     # 看网卡和 IP
sudo -i                  # 切到 root（普通用户提权）
su -                     # 切到 root（需 root 密码）
sudo hostnamectl set-hostname rocky-csa
```

## 踩的坑

1. **虚机打不开，报 `DevicePowerOn failed`**
   - 原因：VMCI 驱动服务缺失，`.vmx` 里 `vmci0.present = "TRUE"` 去连一个不存在的服务
   - 解决：把 `.vmx` 改成 `vmci0.present = "FALSE"`（原文件备份为 `Rocky9.vmx.bak`）
2. **`sudo` 输密码时屏幕没反应**
   - Linux 输密码不回显，正常现象；输完直接回车
3. **`git push` 报 `Repository not found`**
   - 原因：命令里写了占位符 `你的用户名`
   - 解决：`git remote set-url origin https://github.com/xx123883/ops-lab.git`
4. **`ping` 报 usage error**
   - 忘了带目标：`ping -c 3 www.baidu.com`

## 明天第一件事

RHCSA 第 1 天：文件与目录操作 + `find`/`grep` + 管道重定向 + vim
