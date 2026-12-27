---
id: "hyperos-torch-hold"
title: "HyperOS Torch Hold: Hold Power Button to Toggle Stock Flashlight"
sidebarTitle: "Torch Hold"
description: "Lightweight Magisk shell daemon (no LSPosed required) that monitors KEY_POWER input events via getevent and broadcasts miui.intent.action.TOGGLE_TORCH on Xiaomi HyperOS."
category: "customization-ui"
tier: 1
searchQueries:
  - "hyperos torch hold magisk"
  - "power button flashlight hyperos"
  - "xiaomi long press power torch"
  - "miui TOGGLE_TORCH magisk module"
prerequisites:
  - "Magisk (no LSPosed required)"
  - "Xiaomi / Redmi device running HyperOS (tested on Redmi Note 14 Pro 4G, Global OS4.0.2.0.XOFMIXM)"
  - "Disable long-press power assistant shortcut in system settings if it triggers simultaneously"
conflicts:
  - "Other key-remapping daemons intercepting KEY_POWER long-press on the same input device"
configPaths:
  - "/data/adb/torch_hold/config.conf"
  - "/data/adb/torch_hold/torch.log"
  - "/data/adb/torch_hold/.gen"
  - "/data/adb/modules/torch_hold/service.sh"
  - "/data/adb/modules/torch_hold/action.sh"
features:
  - "Monitors physical KEY_POWER EV_KEY events on mtk-pmic-keys (falling back to /dev/input/event0) using getevent -l"
  - "Toggles Xiaomi's stock flashlight via am broadcast -a miui.intent.action.TOGGLE_TORCH --ez miui.intent.extra.IS_ENABLE <true|false>"
  - "Hot-reloadable config at /data/adb/torch_hold/config.conf (ENABLED=1/0, HOLD_MS clamped to 300–3000 ms, default 600 ms)"
  - "Magisk Action button (action.sh) manually toggles the flashlight and prints recent torch.log lines"
faq:
  - question: "What if holding the power button launches the voice assistant too?"
    answer: "HyperOS Torch Hold reads raw input events passively via getevent and does not swallow the key event. Disable the system long-press power shortcut for the assistant in HyperOS settings to avoid dual triggers."
  - question: "How do I change the hold duration or uninstall cleanly?"
    answer: "Edit HOLD_MS (300–3000 ms) or ENABLED (0/1) in /data/adb/torch_hold/config.conf — changes are picked up immediately without rebooting. Disabling or removing the module runs uninstall.sh, which deletes /data/adb/torch_hold, then reboot."
---

## Overview

**HyperOS Torch Hold** (`mchipta/HyperOS-Torch-Hold`, `module.prop` id `torch_hold`, v1.2) is a minimal Magisk utility that lets you hold the physical power button to toggle Xiaomi's native flashlight on HyperOS without installing LSPosed.

The README lists **Redmi Note 14 Pro 4G** (HyperOS Global `OS4.0.2.0.XOFMIXM`) as the tested reference device.

---

## Technical Architecture & How It Works

The module consists purely of shell scripts (`customize.sh`, `service.sh`, `action.sh`, `uninstall.sh`) — zero APKs, zero overlays, and zero Zygisk hooks.

### 1. Input Device Discovery & Event Loop
After `sys.boot_completed=1` (plus a 15-second settle delay), `service.sh` locates the power-key input node via `getevent -p` looking for `mtk-pmic-keys` (falling back to `/dev/input/event0`, overridable via `TORCH_DEV`). It listens with `getevent -l "$DEV"` for `EV_KEY` / `KEY_POWER` `DOWN` and `UP` transitions, tracking press generation counters in `/data/adb/torch_hold/.gen` so releasing early cancels the scheduled hold timer cleanly.

### 2. Stock Flashlight Broadcast
When the hold reaches `HOLD_MS` (default `600` ms, clamped to `300..3000`), `fire()`:
- Reads the current state via `settings get global mi_flashlight_is_torch_on`.
- Sends `am broadcast -a miui.intent.action.TOGGLE_TORCH --ez miui.intent.extra.IS_ENABLE <true|false>`.
- Logs the before/after state to `/data/adb/torch_hold/torch.log` (automatically rotated to `torch.log.old` above 100 KB).

### 3. Live Configuration & Action Button
- `/data/adb/torch_hold/config.conf` is auto-generated on first launch with `ENABLED=1` and `HOLD_MS=600`.
- Tapping **Action** in Magisk runs `action.sh` to toggle the flashlight immediately and inspect the last 10 lines of `torch.log`.

---

## Verification & Operational Commands

```bash
# Inspect live config
su -c 'cat /data/adb/torch_hold/config.conf'

# Adjust hold threshold to 800 ms (no reboot needed)
su -c 'sed -i "s/^HOLD_MS=.*/HOLD_MS=800/" /data/adb/torch_hold/config.conf'

# View recent toggle events
su -c 'tail -n 20 /data/adb/torch_hold/torch.log'
```
