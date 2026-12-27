---
id: "ihateads"
title: "IHateAds：免重启 Rust DNS 与 HTTPS 去广告防火墙（含 WebUI）"
sidebarTitle: "IHateAds"
description: "基于原生 Rust 守护进程的零重启去广告与隐私套件，支持加密 DNS、选择性 HTTPS 过滤、热点全局拦截、应用防火墙与免占 VPN 槽位的 WireGuard。"
category: "networking-proxies"
tier: 1
searchQueries:
  - "IHateAds Magisk 模块"
  - "Android Rust DNS HTTPS 去广告"
  - "KernelSU APatch 热点去广告"
  - "免 VPN 槽位 WireGuard 模块"
  - "Root WebUI 去广告防火墙"
prerequisites:
  - "Android 10+（API 29+），已通过 Magisk、KernelSU 或 APatch 获取 Root 权限"
  - "通用安装包内置 arm64-v8a、armeabi-v7a、x86_64 与 x86 四架构二进制文件"
  - "Magisk 环境推荐通过 Action 按钮跳转或使用 KsuWebUI / MMRL 打开控制面板"
conflicts:
  - "其他同时接管 iptables / DNS 重定向的 Root 去广告或代理守护模块"
configPaths:
  - "/data/adb/ihateads/config.json"
  - "/data/adb/ihateads/ihateadsd.pid"
  - "/dev/.ihateads_daemon.pid"
  - "/data/adb/modules/ihateads/bin/ihateadsd"
  - "/data/adb/modules/ihateads/scripts/iptables.sh"
features:
  - "无需挂载 /system 覆盖层，刷入后约 2 秒即刻生效且无需重启设备"
  - "支持 DoH/DoT/IPv6 加密 DNS 引擎、LRU 缓存、防 DNS 重绑定、SafeSearch 与 HaGeZi/OISD/AdGuard 规则"
  - "基于 adblock-rust 的选择性 HTTPS 过滤，支持元素隐藏与脚本注入并自动绕过银行支付类应用"
  - "覆盖手机热点设备去广告、分应用防火墙、实时 DNS 日志、受信任 Wi-Fi 自动暂停与内核态 WireGuard"
faq:
  - question: "在 Magisk 上如何打开 IHateAds 的 WebUI？"
    answer: "KernelSU 与 APatch 可直接点击模块旁的 WebUI 按钮；在 Magisk 上点击模块的 Action 按钮会自动携带访问令牌在浏览器中打开 WebUI，也可搭配 KsuWebUI 或 MMRL 使用。"
  - question: "守护进程异常或卸载模块时会不会断网或丢失配置？"
    answer: "模块采用 fail-open（故障放行）机制，进程停止后自动清理重定向规则。卸载时 `scripts/backup.sh` 会先将配置、规则、Root CA 与 WireGuard 密钥写入 0600 权限的 `/data/adb/ihateads-backup-<time>.tar.gz` 备份包（保留 30 天），确认备份成功后再清理数据目录。"
---

## 概述

**IHateAds**（`ash-iir/ihateads`，MIT 协议）是一款面向已 Root 的 Android 10–17+ 设备的零重启、全架构 Rust 去广告与隐私防护模块，兼容 Magisk、KernelSU 与 APatch。

与仅挂载 hosts 文件的方案不同，IHateAds 内置原生 Rust 守护进程 `ihateadsd`、模块化控制脚本（`iptables.sh`、`cacert.sh`、`wireguard.sh`、`supervise.sh`、`backup.sh`）以及支持 16 种语言的离线 WebUI（`webroot/`）。

---

## 技术架构与工作原理

### 1. 全架构零重启部署
通用安装包 `ihateads-v1.0.171-universal.zip` 内置 `arm64-v8a`、`armeabi-v7a`、`x86_64` 与 `x86` 四种架构的 `ihateadsd` 以及 `bin/ihateads-icons.jar`。由于不修改 `/system` 分区，刷入后由 `customize.sh` 直接拉起守护进程，约 2 秒生效且无需重启。

### 2. 过滤引擎与控制接口
- **加密 DNS 引擎**：支持 DoH/DoT 连接池、`0.0.0.0` / `NXDOMAIN` / `NODATA` / `REFUSED` 四种拦截模式、DNS 泄露检测与分应用实时日志。
- **选择性 HTTPS 过滤**：借助 `adblock-rust` 与 `scripts/cacert.sh` 仅对选定浏览器生效（默认自动配置 Chrome、DuckDuckGo、Brave，默认排除 Firefox/Gecko）。
- **本地控制端口**：读取 `/data/adb/ihateads/config.json` 顶层 `api_port`（默认 `15380`），供 WebUI 与 `action.sh` 触发规则刷新。
- **热点与 WireGuard**：可将拦截规则覆盖至热点下联设备，并通过 `scripts/wireguard.sh` 启用内核态 WireGuard 而不占用 Android 系统唯一的 `VpnService` 槽位。

### 3. 安全备份与卸载机制
`uninstall.sh` 会先停止看门狗进程，再执行 `scripts/backup.sh backup` 备份用户设置、规则、Root CA 证书与 WireGuard 密钥，仅在备份成功后删除 `/data/adb/ihateads`，且只保留最新一份并在 30 天后自动清理。

---

## 验证与常用命令

```bash
# 查看守护进程与 PID
su -c 'pidof ihateadsd && cat /dev/.ihateads_daemon.pid 2>/dev/null'

# 查看本地配置文件
su -c 'head -n 40 /data/adb/ihateads/config.json'

# 校验发布包 SHA-256
sha256sum -c SHA256SUMS.txt
```
