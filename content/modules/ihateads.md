---
id: "ihateads"
title: "IHateAds: Zero-Reboot Rust DNS & HTTPS Ad Blocker with WebUI"
sidebarTitle: "IHateAds"
description: "Lightweight Rust daemon delivering encrypted DNS filtering, selective HTTPS cosmetic/scriptlet blocking, hotspot ad blocking, per-app firewall, and kernel WireGuard while keeping the Android VPN slot free."
category: "networking-proxies"
tier: 1
searchQueries:
  - "ihateads magisk module"
  - "rust dns https ad blocker android root"
  - "hotspot ad blocking kernelsu apatch"
  - "root adblock webui android 10-17"
  - "wireguard free vpn slot root module"
prerequisites:
  - "Android 10+ (API 29+) rooted with Magisk, KernelSU, or APatch"
  - "Universal ZIP supports arm64-v8a, armeabi-v7a, x86_64, and x86"
  - "KsuWebUI or MMRL recommended to open the WebUI on Magisk (native button on KernelSU/APatch)"
conflicts:
  - "Other root-level DNS/iptables hijackers or AdGuard/hosts daemons competing for the same traffic redirection rules"
configPaths:
  - "/data/adb/ihateads/config.json"
  - "/data/adb/ihateads/ihateadsd.pid"
  - "/dev/.ihateads_daemon.pid"
  - "/data/adb/modules/ihateads/bin/ihateadsd"
  - "/data/adb/modules/ihateads/scripts/iptables.sh"
features:
  - "Installs and activates in ~2 seconds with zero reboot required (no system/ overlay)"
  - "Encrypted DNS engine (DoH/DoT/IPv6) with LRU cache, rebinding protection, SafeSearch, and curated HaGeZi/OISD/AdGuard lists"
  - "Selective HTTPS filtering powered by adblock-rust with cosmetic rules and scriptlets for chosen browsers, excluding banking/payment apps"
  - "Network-level hotspot ad blocking, per-app firewall, live DNS log, trusted Wi-Fi auto-pause, and kernel WireGuard without occupying Android's VPN slot"
faq:
  - question: "How do I open the WebUI on Magisk versus KernelSU or APatch?"
    answer: "KernelSU and APatch expose the built-in WebUI button directly next to the module. On Magisk, tap the module's Action button (which opens the WebUI in your browser with the access token) or use KsuWebUI / MMRL."
  - question: "What happens if the daemon crashes or the module is uninstalled?"
    answer: "IHateAds is designed to fail open so firewall and redirection rules clear if the daemon stops. On uninstall, scripts/backup.sh writes a 0600-permission backup archive under /data/adb/ihateads-backup-<time>.tar.gz (preserving settings, custom rules, Root CA, and WireGuard keys) before deleting /data/adb/ihateads, automatically pruned after 30 days."
---

## Overview

**IHateAds** (`ash-iir/ihateads`, MIT-licensed) is a zero-reboot, universal-architecture Rust ad-blocking and privacy daemon for rooted Android 10–17+ devices running Magisk, KernelSU, or APatch.

Unlike pure hosts-file modules, IHateAds ships a native Rust binary (`ihateadsd`) alongside modular shell controllers (`iptables.sh`, `cacert.sh`, `wireguard.sh`, `supervise.sh`, `backup.sh`) and a localized offline WebUI (`webroot/`) in 16 languages.

---

## Technical Architecture & How It Works

### 1. Universal Zero-Reboot Deployment
The universal package (`ihateads-v1.0.171-universal.zip`) bundles prebuilt `ihateadsd` binaries for `arm64-v8a`, `armeabi-v7a`, `x86_64`, and `x86` plus `bin/ihateads-icons.jar`. Because it relies on runtime `iptables` redirection and daemon supervision rather than mounting overlays into `/system`, `customize.sh` starts protection immediately in ~2 seconds with no reboot.

### 2. Traffic Filtering & Control API
- **DNS Engine**: DoH/DoT pooling with `Null IP (0.0.0.0)`, `NXDOMAIN`, `NODATA`, and `REFUSED` block modes, DNS leak testing, and per-app live query logging.
- **Selective HTTPS Filtering**: Uses `adblock-rust` with CA management (`scripts/cacert.sh`) scoped to selected browsers (Chrome, DuckDuckGo, Brave auto-configured; Firefox/Gecko excluded by default).
- **Local Control Plane**: Listens on top-level `api_port` from `/data/adb/ihateads/config.json` (default `15380`) to serve the WebUI and `action.sh` list refreshes.
- **Hotspot & WireGuard**: Extends filtering to tethered clients and runs kernel WireGuard (`scripts/wireguard.sh`) without taking Android's single `VpnService` slot.

### 3. Safe Backup & Uninstall Semantics
`uninstall.sh` stops the supervisor first and runs `scripts/backup.sh backup` before removing `/data/adb/ihateads`, keeping the newest 0600 backup archive for up to 30 days so reinstalls do not silently break trusted Root CA certificates or WireGuard configs.

---

## Verification & Operational Commands

```bash
# Check daemon status
su -c 'pidof ihateadsd && cat /dev/.ihateads_daemon.pid 2>/dev/null'

# Inspect active config port
su -c 'head -n 40 /data/adb/ihateads/config.json'

# Verify release archive integrity (SHA256 + Ed25519 signature)
sha256sum -c SHA256SUMS.txt
```
