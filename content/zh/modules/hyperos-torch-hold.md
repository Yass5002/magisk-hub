---
id: "hyperos-torch-hold"
title: "HyperOS Torch Hold：小米澎湃 OS 长按电源键开关手电筒"
sidebarTitle: "电源键手电筒"
description: "无需 LSPosed 的轻量 Magisk Shell 守护模块，通过 getevent 监听 KEY_POWER 并发送 miui.intent.action.TOGGLE_TORCH 广播切换系统原生手电筒。"
category: "customization-ui"
tier: 1
searchQueries:
  - "HyperOS 长按电源键手电筒"
  - "小米澎湃 OS 开关闪光灯 Magisk"
  - "TOGGLE_TORCH 模块"
  - "HyperOS Torch Hold 中文"
prerequisites:
  - "Magisk（无需 LSPosed）"
  - "运行 HyperOS 的小米 / Redmi 机型（作者实测 Redmi Note 14 Pro 4G，Global OS4.0.2.0.XOFMIXM）"
  - "若同时唤起语音助手，请在系统设置中关闭长按电源键唤醒助手快捷方式"
conflicts:
  - "其他在同一输入设备上监听或劫持 KEY_POWER 长按事件的重映射模块"
configPaths:
  - "/data/adb/torch_hold/config.conf"
  - "/data/adb/torch_hold/torch.log"
  - "/data/adb/torch_hold/.gen"
  - "/data/adb/modules/torch_hold/service.sh"
  - "/data/adb/modules/torch_hold/action.sh"
features:
  - "通过 getevent -l 监听 mtk-pmic-keys（回退 /dev/input/event0）上的实体 KEY_POWER 事件"
  - "通过 am broadcast -a miui.intent.action.TOGGLE_TORCH 切换系统原生手电筒开关"
  - "支持热更新配置 /data/adb/torch_hold/config.conf（ENABLED=1/0，HOLD_MS 范围 300–3000 ms，默认 600 ms）"
  - "支持 Magisk 模块 Action 按钮手动开关手电筒并输出最近运行日志"
faq:
  - question: "长按电源键时同时弹出语音助手怎么办？"
    answer: "本模块通过 getevent 被动监听按键事件，不会拦截原生事件传递。请在 HyperOS 系统设置中关闭“长按电源键唤醒小爱/语音助手”以避免冲突。"
  - question: "如何修改触发时长或彻底卸载？"
    answer: "直接修改 `/data/adb/torch_hold/config.conf` 中的 `HOLD_MS`（300–3000）或 `ENABLED`（0/1），保存后立即生效无需重启。在 Magisk 中禁用或卸载模块会执行 `uninstall.sh` 删除 `/data/adb/torch_hold`，重启即可恢复。"
---

## 概述

**HyperOS Torch Hold**（`mchipta/HyperOS-Torch-Hold`，`module.prop` id `torch_hold`，v1.2）是一款极简 Magisk 工具模块，在小米 HyperOS 上长按实体电源键即可开关系统原生手电筒，无需安装 LSPosed。

作者 README 标注的实测参考机型为 **Redmi Note 14 Pro 4G**（HyperOS Global `OS4.0.2.0.XOFMIXM`）。

---

## 技术架构与工作原理

模块仅由 Shell 脚本组成（`customize.sh`、`service.sh`、`action.sh`、`uninstall.sh`），不含 APK、覆盖层或 Zygisk Hook。

### 1. 按键设备发现与事件监听
等待 `sys.boot_completed=1` 并延迟 15 秒后，`service.sh` 通过 `getevent -p` 搜索 `mtk-pmic-keys` 输入设备（未命中时回退至 `/dev/input/event0`，也可用环境变量 `TORCH_DEV` 覆盖）。使用 `getevent -l "$DEV"` 监听 `EV_KEY` / `KEY_POWER` 的 `DOWN` 与 `UP` 事件，并借助 `/data/adb/torch_hold/.gen` 计数确保提前松开电源键时自动取消定时触发。

### 2. 系统手电筒广播切换
按住时间达到 `HOLD_MS`（默认 `600` ms，限制在 `300..3000`）后，`fire()` 会：
- 通过 `settings get global mi_flashlight_is_torch_on` 读取当前状态；
- 发送 `am broadcast -a miui.intent.action.TOGGLE_TORCH --ez miui.intent.extra.IS_ENABLE <true|false>`；
- 将切换前后状态写入 `/data/adb/torch_hold/torch.log`（超过 100 KB 自动轮转为 `torch.log.old`）。

### 3. 在线配置与 Action 按钮
- 首次启动会自动创建 `/data/adb/torch_hold/config.conf`（`ENABLED=1`、`HOLD_MS=600`）。
- 在 Magisk 中点击 **Action** 会运行 `action.sh` 手动切换一次手电筒并打印最近 10 行日志。

---

## 验证与常用命令

```bash
# 查看当前配置
su -c 'cat /data/adb/torch_hold/config.conf'

# 将长按阈值调整为 800 ms（无需重启）
su -c 'sed -i "s/^HOLD_MS=.*/HOLD_MS=800/" /data/adb/torch_hold/config.conf'

# 查看最近触发日志
su -c 'tail -n 20 /data/adb/torch_hold/torch.log'
```
