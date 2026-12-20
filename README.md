# 刷牙就得到热水 / Brush Your Teeth, Get Hot Water

> 电动牙刷一开机，热水循环泵自动启动 —— 刷完牙直接用热水，不用干等。

**English**: A smart home automation that detects your electric toothbrush starting via BLE (Bluetooth Low Energy), then automatically turns on the hot water circulation pump. By the time you finish brushing, hot water is ready at the tap.

---

## 工作原理 / How It Works

```
电动牙刷启动 → BLE 广播 (每 0.3~0.5 秒一次)
      ↓
ESP32-C3 蓝牙网关捕获广播 (ble_presence 检测牙刷 MAC)
      ↓
binary_sensor.toothbrush_running = ON
      ↓
Home Assistant 自动化触发 → script.hwc_smart_start
      ↓
热水循环泵启动（温升达标或超时后自动停止，看门狗守护）
```

**English**: The ESP32-C3 BLE proxy scans for your toothbrush's BLE advertisement (fixed MAC, broadcasts every 0.3–0.5s while running). When detected, a Home Assistant automation starts the hot water circulation pump via the built-in "smart circulation" script, which auto-stops when the target temperature rise is reached or on timeout. A watchdog automation guarantees the pump always stops.

### 为什么用 BLE 广播检测？/ Why BLE advertisement detection?

- 牙刷刷牙时会持续发送 BLE 广播，MAC 固定，检测极其可靠
- 无需改造牙刷、无需root/拆机，纯"旁听"广播
- The toothbrush broadcasts constantly while running with a fixed MAC — no need to modify the toothbrush at all. Pure passive listening.

---

## 硬件 / Hardware

| 硬件 / Hardware | 型号 / Model | 作用 / Role |
|---|---|---|
| 蓝牙网关 / BLE gateway | ESP32-C3-DevKitM-1（4MB Flash，ESP32-C3 SoC，BLE 5.0） | 扫描牙刷广播 + 作为 HA 蓝牙代理 |
| 热水循环泵 / Circulation pump | 涂鸦 (Tuya) Wi-Fi 智能循环泵 | 由 HA 通过局域网直连控制 |
| 智能中枢 / Hub | Home Assistant（Core 安装，任意主机均可） | 自动化与设备管理 |

### 指示灯 / Status LED

板载 WS2812 RGB LED（GPIO8），由固件接管：

| 灯效 / Effect | 含义 / Meaning |
|---|---|
| 🔵 蓝灯闪烁 / Blue blinking | 连接中（WiFi 或 HA API 未就绪）/ Connecting |
| ⚫ 熄灭 / Off | 已连接，一切正常 / Connected, all good |
| 🔴 红灯常亮 / Solid red | 错误（WiFi 掉线 / API 断连）/ Error (WiFi or API lost) |

平时不亮灯，只在出错时亮红灯，不扰人。
The LED stays off during normal operation, so it never bothers you — it only lights up red when something goes wrong.

---

## 文件说明 / Files

| 文件 / File | 说明 / Description |
|---|---|
| [`ble-proxy.yaml`](ble-proxy.yaml) | ESP32-C3 固件配置（ESPHome，纯配置无代码）：BLE 代理 + 牙刷检测 + 状态灯 |
| [`automations.yaml`](automations.yaml) | Home Assistant 自动化：刷牙触发智能热水循环 + 泵看门狗 |
| [`doc/hardware-notes.md`](doc/hardware-notes.md) | 线路板/接线与刷机踩坑记录 / Hardware notes & flashing pitfalls |

## 快速开始 / Quick Start

### 1. 刷写固件 / Flash the firmware

```bash
pip install esphome
# 修改 ble-proxy.yaml 中的 WiFi 凭据和牙刷 MAC 后：
esphome run ble-proxy.yaml --device COM3   # USB 首次烧录 / first flash via USB
# 之后可 OTA / then OTA:
esphome run ble-proxy.yaml --device <device-ip>
```

### 2. 查找你牙刷的 MAC / Find your toothbrush's MAC

用手机 App（如 nRF Connect）或临时把日志级别调高扫描 BLE 广播。多数智能牙刷（Oclean/usmile/飞利浦）刷牙时 MAC 固定。
Use an app like nRF Connect to sniff BLE advertisements while the toothbrush runs. Most smart toothbrushes use a fixed MAC.

### 3. 接入 Home Assistant / Add to Home Assistant

- HA 会自动发现 ESPHome 设备，输入 `ble-proxy.yaml` 中 `api.encryption.key` 完成配对
- 把 `automations.yaml` 中的实体 ID 替换为你自己的（牙刷 binary_sensor 和泵 switch）
- Home Assistant auto-discovers the ESPHome device; paste the API encryption key to pair. Replace the example entity IDs in `automations.yaml` with your own.

### 4. 配置热水循环脚本 / Hot water circulation script

`automations.yaml` 中的动作调用 `script.hwc_smart_start`（本项目对应的脚本逻辑：读当前水温 → 开泵 → 每 5 秒读温 → 温升达标或超时自动停泵 → 后台看门狗守护）。你可以用任何自己已有的开泵方式替代这个 script 调用，例如直接 `switch.turn_on` + 延时关泵。
The sample automation calls a `script.hwc_smart_start` (read water temp → start pump → poll every 5s → stop on target rise or timeout → watchdog). Feel free to replace it with a simple `switch.turn_on` + delay if you don't need temperature-based stopping.

---

## 安全提示 / Security Notes

仓库中所有密钥、密码、MAC 地址均已替换为占位符。**使用前请替换：**
All credentials have been stripped from this repository. **Replace before use:**

- `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` — WiFi 凭据
- `YOUR_API_ENCRYPTION_KEY` — 生成：`python -c "import base64,os; print(base64.urlsafe_b64encode(os.urandom(32)).decode())"`
- `YOUR_OTA_PASSWORD` — OTA 刷机密码
- `AA:BB:CC:DD:EE:FF` — 你的牙刷 BLE MAC

---

## 致谢 / Credits

> 本项目由 **WorkBuddy**（AI 智能助手）全程代刷、代写与代调：
> 固件配置编写、Windows 编译环境踩坑、牙刷 MAC 抓取、
> HA 集成接入、自动化编写部署、路由器 IP-MAC 绑定修复、状态灯定制 —— 全部由 AI 完成，人类只负责刷牙。
>
> This project was fully built by **WorkBuddy**, an AI assistant:
> firmware authoring, Windows build-environment debugging, toothbrush MAC discovery,
> HA integration, automation deployment, router IP-MAC binding fix, and status LED customization —
> all done by AI. The human's only job was brushing their teeth. 🪥🚿

## License

MIT
