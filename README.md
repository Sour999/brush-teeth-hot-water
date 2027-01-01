# 刷牙就得到热水 / Brush Your Teeth, Get Hot Water

> 电动牙刷一开机，热水循环泵自动启动 —— 刷完牙直接用热水，不用干等。

**English**: A smart home automation that detects your electric toothbrush starting via BLE (Bluetooth Low Energy), then automatically turns on the hot water circulation pump. By the time you finish brushing, hot water is ready at the tap.

---

## 工作原理 / How It Works

```
电动牙刷开始刷牙
      ↓
ESP32-C3 网关连上牙刷，订阅 usmile 私有通知特征 a6ed0302
      ↓
牙刷自己每秒推 2 条状态帧，含状态码 10 01 =「运行中」
      ↓
binary_sensor.toothbrush_gatt_brushing = ON
      ↓
Home Assistant 自动化触发 → script.hwc_smart_start
      ↓
热水循环泵启动（温升达标或超时后自动停止，看门狗守护）
```

**English**: The ESP32-C3 connects to the toothbrush over BLE, subscribes to the brush's private notify characteristic (`a6ed0302`), and reads the brush's own state frames. State code `10 01` means "running". That flips `binary_sensor.toothbrush_gatt_brushing`, and a Home Assistant automation starts the hot water circulation pump via the built-in "smart circulation" script, which auto-stops when the target temperature rise is reached or on timeout. A watchdog automation guarantees the pump always stops.

### 为什么不是「听广播」？/ Why not just listen to advertisements?

这是本项目最有价值的一条实测结论，踩过的坑值得记下来：

**广播层面无法区分「真刷牙」和「底座唤醒」。** 用 PC 端 BLE 嗅探器连续抓了 90+ 条广播包，结论是：充电底座每 2 小时唤醒牙刷一次，唤醒时的广播 payload 和真刷牙时**逐字节完全相同**：

```
0x5525: 1ef6e872da90 0001      ← 刷牙 225 秒，90+ 条全是这个
0x5525: 1ef6e872da90 0001      ← 底座唤醒 32 秒，也是这个
```

（`0x5525` = usmile 厂商 ID，中间 6 字节 = 设备标识对应 MAC，末尾 = 静态状态字）

所以**只能靠"广播持续多久"来猜**（底座唤醒 30~36 秒 vs 真刷牙 69~309 秒，用 45 秒阈值卡）。这个方案能用，但本质是猜，边界模糊、容易被异常时长击穿。

**连接态才有真相。** 牙刷的 GATT 服务里有个私有通知特征，会主动推状态帧：

| 帧内容 | 长度 | 频率 | 含义 |
|---|---|---|---|
| `… 08 01 10 01 …` | 35 B | 每秒 2 条 | **正在刷牙** |
| `… 10 02 …` | 33 B | 稀疏 | 刚停下 |
| `… 10 05 …` | 33 B / 36 B | 稀疏 | 待机 / 深度待机 |
| （静默，无推送） | — | — | 底座唤醒、没在刷 |

**判据就是状态码 `10 01`**——牙刷自己上报的"我在转"，确定性信号，不是猜。

⚠️ 注意帧长**不能**作为判据：待机快照帧也有 36 字节，和刷牙帧一样长。这个坑我实测踩过，一度误判。

**English**: The advertisement payload is byte-for-byte identical between a real brushing session and the charging dock's 2-hourly wake-up (verified over 90+ captured packets). Advertisement-level detection can therefore only guess via ON-duration thresholds. The GATT connection exposes the brush's own state frames, where state code `10 01` is an authoritative "running" flag. Note that frame *length* is not a usable signal — an idle snapshot frame is also 36 bytes.

### 为什么只有 GATT 一个触发器？/ Why GATT is the ONLY trigger

初版设计是「GATT 主 + 广播时长兜底」，但 2027-01-01 实战数据让兜底被移除：

| 判据 | 触发条件 | 响应速度 | 2027-01-01 实测 |
|---|---|---|---|
| GATT 状态帧 | 状态码 `10 01` 持续 5 秒 | ~1 秒 | 6 次底座唤醒全静默 ✅ 2 次真刷牙全触发 ✅ |
| ~~广播时长~~ | ~~`ble_presence` ON 满 45 秒~~ | ~~45 秒~~ | ❌ 已移除：当天 3 次误触发全来自它 |

兜底失效的原因很反直觉：GATT 的「连接 → 观察 20s → 断开 → 30s 冷却」循环会让牙刷暂停广播，等断开恢复广播时，底座唤醒窗口被拉长到 ~67 秒，其中一段连续 ON 恰好超过 45 秒阈值——**兜底被主判据自己的连接行为击穿了**。教训：两套启发式混用时，兜底可能被主判据的副作用污染。`ble_presence` 实体保留作诊断，不再参与触发。

**English**: The original design had a 45 s ble_presence fallback trigger. Real-world data on 2027-01-01 killed it: the GATT connect → observe → disconnect → cooldown cycle pauses advertising and stretches the dock-wake window to ~67 s, so a stretch of continuous presence ON exceeded 45 s and caused 3 false pump starts — while the GATT trigger itself was 8-for-8 (6 wakes silent, 2 brushings fired). Lesson: don't stack two heuristics where the primary's side effects poison the fallback. `ble_presence` is kept for diagnostics only.

---

## 硬件 / Hardware

| 硬件 / Hardware | 型号 / Model | 作用 / Role |
|---|---|---|
| 蓝牙网关 / BLE gateway | ESP32-C3-DevKitM-1（4MB Flash，ESP32-C3 SoC，BLE 5.0） | 扫描牙刷广播 + 作为 HA 蓝牙代理 |
| 热水循环泵 / Circulation pump | 涂鸦 (Tuya) Wi-Fi 智能循环泵 | 由 HA 通过局域网直连控制 |
| 智能中枢 / Hub | Home Assistant（Core 安装，任意主机均可） | 自动化与设备管理 |

### 指示灯 / Status LED

板载 WS2812 RGB LED（GPIO8），由固件接管。采用**状态驱动**设计：所有事件只更新一个状态变量，颜色由唯一出口决定，不会出现多种颜色打架。

On-board WS2812 RGB LED (GPIO8), firmware-controlled. **State-driven** design: every event only updates one state variable, and a single render path decides the color — conflicting lights are impossible.

| 状态 / State | 灯效 / Effect | 含义 / Meaning |
|---|---|---|
| `booting` | ⚫ 熄灭 / Off | 开机瞬间 / Booting |
| `connecting` | 🔵 蓝灯闪烁 / Blue blinking | WiFi 通但 HA API 未连 / WiFi up, API not ready |
| `ready` | ⚫ 熄灭 / Off | 一切正常 / Connected, all good |
| `error` | 🔴 红灯常亮 / Solid red | 仅 WiFi 真掉线 / Only a real WiFi drop |

平时不亮灯，只在真正故障时亮红灯，不扰人。API 客户端断开（HA 重启、OTA、临时看日志）**不会**误判为错误，会回到蓝闪等自愈重连。
The LED stays off during normal operation — it only lights up red for a real fault. An API client dropping (HA restart, OTA, log viewing) does **not** count as an error; it returns to blue blinking and self-heals.

**灯态可查询**：HA 里有两个诊断实体 `Status LED`（booting/connecting/ready/error）和 `Status Reason`（具体原因，如 `api_connected`、`wifi_disconnected`）。不用盯着板子看颜色，直接查实体即可。
**Queryable state**: two diagnostic entities in HA — `Status LED` (booting/connecting/ready/error) and `Status Reason` (the exact cause, e.g. `api_connected`, `wifi_disconnected`). No eyeballing required.

> 注意：ESP32-C3-DevKitM-1 上还有一个 **5V 电源指示灯**，硬件直连 USB 5V，通电即亮，**软件无法关闭**（不经过 GPIO）。这是正常的电源指示，与上面的 WS2812 状态灯是两回事。
> Note: the ESP32-C3-DevKitM-1 also has a **5V power-on LED** wired directly to USB 5V. It lights up whenever power is applied and **cannot be controlled by software** (not connected to any GPIO). This is normal and separate from the WS2812 status LED above.

---

## 文件说明 / Files

| 文件 / File | 说明 / Description |
|---|---|
| [`ble-proxy.yaml`](ble-proxy.yaml) | ESP32-C3 固件配置（ESPHome，纯配置无代码）：BLE 代理 + GATT 状态帧检测 + 状态灯 |
| [`automations.yaml`](automations.yaml) | Home Assistant 自动化：刷牙触发智能热水循环（GATT 唯一触发器）+ 泵看门狗 |
| [`doc/hardware-notes.md`](doc/hardware-notes.md) | 线路板/接线与刷机踩坑记录 / Hardware notes & flashing pitfalls |
| [`doc/protocol-notes.md`](doc/protocol-notes.md) | 牙刷 BLE 协议破解全程：实测数据、状态帧结构、换品牌抓协议三步法 / Full BLE protocol reverse-engineering: measured data, state frames, and the 3-step procedure for adapting to another brand |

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

### 2.5 适配其他品牌 / Adapting to another brand

本项目实测的是 **usmile 笑容加 Q30**，它的私有协议特征 UUID 是：

| 用途 | UUID |
|---|---|
| 服务 / service | `a6ed0301-d344-460a-8075-b9e8ec90d71b` |
| 通知特征 / notify characteristic | `a6ed0302-d344-460a-8075-b9e8ec90d71b` |

**换品牌必须重新抓协议**，步骤：

1. 用 PC 端 Python + `bleak` 连上牙刷，枚举 GATT 服务与特征
2. 订阅所有 `notify` 特征，刷牙一次，把收到的帧存下来
3. 对比「刷牙中」和「待机/底座唤醒」的帧，找出唯一变化的字段

`ble-proxy.yaml` 里的 `Toothbrush GATT Frame` 实体（原始 hex）就是为这个准备的工具——先让固件跑起来，刷牙时在 HA 里看它推什么，比重新写 PC 脚本快。

```python
# PC 端快速枚举参考（pip install bleak）
from bleak import BleakScanner, BleakClient
# 扫描 → 连接 → for s in client.services: for c in s.characteristics: 打印 UUID 与属性
```

The UUIDs above are usmile-specific. For another brand, enumerate its GATT services with `bleak`, subscribe to every notify characteristic, and diff the frames between "brushing" and "idle". The firmware's `Toothbrush GATT Frame` entity exposes the raw hex so you can inspect frames from HA directly.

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
