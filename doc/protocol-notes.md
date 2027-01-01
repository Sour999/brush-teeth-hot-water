# 协议破解笔记 / Protocol Notes

> 本文记录 usmile Q30 电动牙刷 BLE 协议的完整破解过程、实测数据和踩坑。
> 换其他品牌牙刷时，按「抓协议步骤」一节照做即可。
>
> This document records the full reverse-engineering of the usmile Q30
> toothbrush's BLE protocol: measured data, dead ends, and the step-by-step
> procedure for adapting to another brand.

---

## TL;DR

| 问题 / Question | 答案 / Answer |
|---|---|
| 广播能区分刷牙和底座唤醒吗？Can advertisements tell brushing from dock wake? | **不能**。payload 逐字节相同 / payload is byte-identical |
| 那靠什么区分？/ What works then? | **GATT 连接态**。私有通知特征会推状态帧 / private notify characteristic pushes state frames |
| 刷牙的铁证是什么？/ The authoritative "brushing" flag? | 状态帧里的 `10 01`（protobuf field2 = 1）/ state code 01 in the frame |
| 帧长能当判据吗？/ Is frame length a usable signal? | **不能**。待机快照帧也是 36B / an idle snapshot frame is also 36 B |

---

## 1. 广播层（BLE advertisements）— 此路不通 / dead end

### 实测数据 / Measured data

用 PC 端 BLE 嗅探器（bleak）连续抓包 48 小时，配合 HA 历史比对：

| 场景 / Scenario | 广播频率 / Interval | 广播持续时间 / Duration | Payload |
|---|---|---|---|
| 真刷牙 / brushing | 每 2~5 秒 1 条 / 1 per 2-5 s | 69~309 秒 / s | `0x5525: 1ef6e872da90 0001` |
| 底座唤醒 / dock wake | 每 2 小时 1 次（:35 分附近）/ every 2 h | 30~36 秒 / s | `0x5525: 1ef6e872da90 0001` |

**结论：payload 完全相同。** 真刷牙 225 秒抓了 90+ 条广播，与底座唤醒的 32 秒广播逐字节一致。

- `0x5525` = usmile 厂商 ID（21801）
- `1ef6e872da90` = 设备标识（牙刷 BLE MAC 的逆序，`AA:BB:CC:DD:EE:FF` → payload 里是 `FFEEDDCCBBAA` 这样的字节序）
- `0001` = 静态状态字，刷牙时不变化

### 结论 / Conclusion

广播层只有两个可用的弱信号，都不理想：

1. **广播持续时长**：底座 30~36 s vs 刷牙 69~309 s，用 45 s 阈值卡（⚠️ 本项目曾用作兜底，2027-01-01 移除——GATT 连接循环会拉长广播窗口击穿该阈值，详见 README「为什么只有 GATT 一个触发器」）
2. **广播密度**：不可靠，受距离/遮挡影响太大

⚠️ 顺带一个 ESPHome 层的坑：`bluetooth_proxy` 的 `active: true` 模式会因短扫描窗口把稀疏广播（刷牙时 2~5 秒 1 条）**整段漏掉**，反而只有密集的底座唤醒能进来——症状恰好和直觉相反。本项目因此把 active 关掉了。

---

## 2. GATT 连接态 — 真相在这里 / the truth lives here

### 服务与特征 / Services & characteristics

PC 端 bleak 连接牙刷后枚举到的完整 GATT 表（标准服务略）：

| 服务 / Service | 特征 / Characteristic | 属性 / Props |
|---|---|---|
| `a6ed0301-d344-460a-8075-b9e8ec90d71b` | `a6ed0302` | write, write-without-response, **notify** ← 状态帧 |
| 同上 | `a6ed0101` 服务 | `0102` write / `0103` write+notify |
| 同上 | `a6ed0201` 服务 | `0202` notify / `0203` write / `0204` write+notify |

实测中只有 `a6ed0302` 会推状态帧，其余通道在刷牙时保持静默。

### 状态帧结构 / State frame structure

35 字节真刷牙帧逐字段拆解：

```
00 08 33 9a 03 | 1c | 08 01 10 01 | 18 12 20 0b 40 | ff…ff | 01 aa 06 06 02 00 00 00 00 | 02 40
└─ 5B 帧头 ──┘  │    └─ 状态段 ─┘  └─ 参数段 ──┘   └─占位─┘   └─ 计数/统计段 ──────────────┘  └─尾─┘
                └─ 1B 长度 (0x1c=28B payload / 0x1a=26B)
```

三种实测状态帧对比：

| 时段 / Phase | 帧长 / Len | 状态段 / State | 频率 / Rate |
|---|---|---|---|
| **刷牙中 / brushing** | 35 B | `08 01 10 01` | 每秒 2 条 / 2 per s |
| 刚停 / just stopped | 33 B | `10 02` | 稀疏 / sparse |
| 待机 / idle/standby | 33 B 或 36 B | `10 05` | 稀疏 / sparse |
| 底座唤醒 / dock wake | （无推送） | — | **完全静默 / silent** |

状态码语义（field2 varint，`10` 是 protobuf field key）：

| 码 / Code | 含义 / Meaning |
|---|---|
| `01` | **刷牙中 / running** ← 唯一判据 |
| `02` | 刚停下 / just stopped（停刷后仍推 1~2 条，16 秒后转 05） |
| `05` | 深度待机 / deep standby |

### ⚠️ 最大的坑：帧长不是判据 / frame length is NOT a signal

项目中途曾用「帧长 ≥30B = 刷牙」做判据，结果抓到一条 **36 字节的待机快照帧**：

```
L36: 0008339a031d10051817200328810140ffffffffffffffffff01aa0606646461645e4982
                              ^^^^ = 10 05 (待机) 但帧比刷牙帧还长
```

刷牙帧 35B、待机帧 33B/36B —— **长度区间互相重叠**。最终固件判定只认字节序列 `10 01`：

```cpp
bool state_brushing = false;
for (size_t i = 0; i + 1 < x.size(); i++) {
  if (x[i] == 0x10 && x[i + 1] == 0x01) { state_brushing = true; break; }
}
```

---

## 3. 连接行为 / Connection behavior

实测（PC 端 bleak + ESP32 端 ESPHome 双向验证）：

- **无配对要求**：裸连接即可枚举+订阅，无需 bonding/pairing
- **连接时停止广播**：连上后牙刷不再发广播（BLE 常规行为），`ble_presence` 会掉线
- **断开后自动重播**：断开几秒内恢复广播
- **待机时连上也静默**：底座唤醒期间连上去，0302 一条都不推——这正好是天然的「没在刷牙」证据
- **MTU**：连接协商到 247，状态帧 35B 远小于上限

---

## 4. ESPHome 实现的坑 / ESPHome implementation pitfalls

全部实测踩过，写在这里省得重踩：

1. **`ble_client` 没有 `on_notify` 触发器**。订阅通知要用 `sensor: platform: ble_client` + `notify: true`，在 sensor 的 lambda 里拿原始字节（`x` 是 `std::vector<uint8_t>`）。
2. **`notify: true` 时不要配 `update_interval`**（用 `never`）。定时轮询会主动 read 这个特征，实测返回 GATT error 14（Unlikely Error）。
3. **`binary_sensor: platform: template` 不支持 `update_interval`**——它在 `loop()` 里每 ~16ms 自动求值。配了会警告 `publish_initial_state has been replaced`。
4. **`ble_client.disconnect` 是 `maybe_simple_id`**，可以简写 `ble_client.disconnect: toothbrush_client`。
5. **连接期间 `esp32_ble_tracker` 扫描暂停**（单 radio），断开后自动恢复。若连接卡死，网关会永久停止扫描 → 必须加硬上限强制断开（本项目 5min）。
6. **冷却期内被跳过的连接，断开时不要延长冷却**——否则「connect → skip → disconnect → 延长冷却 → connect」会形成死循环。用一个 bool 标志区分两种断开。
7. **观察窗要 20s 而不是 10s**：用户从拿起牙刷到按下开关可能耗时 10~15 秒，期间牙刷在广播但还没推状态帧，窗口太短会误判为空闲。

---

## 5. 换品牌抓协议步骤 / Adapting to another brand

usmile 的 UUID 是私有的，别的品牌（飞利浦/Oclean/素士等）UUID 和帧格式都不同。三步抓法：

**① 枚举 GATT 表**（PC 端，`pip install bleak`）：

```python
import asyncio
from bleak import BleakScanner, BleakClient

async def main():
    dev = await BleakScanner.find_device_by_name("YOUR_BRUSH_NAME")  # 或按 MAC
    async with BleakClient(dev) as client:
        for svc in client.services:
            for ch in svc.characteristics:
                print(svc.uuid, ch.uuid, ch.properties)

asyncio.run(main())
```

**② 订阅所有 notify 特征，刷一次牙**：

```python
def handler(_, data: bytearray):
    import time; print(time.strftime("%H:%M:%S"), data.hex(" "), f"({len(data)}B)")

# 对每个 notify 特征：
await client.start_notify("xxxx", handler)
await asyncio.sleep(120)   # 期间刷牙
```

**③ 对比三组数据找判据**：

- 刷牙中的帧（预期高频）
- 停刷后的帧（预期低频）
- **唤醒但不刷的帧**（关键对照组！底座唤醒 = 唤醒+不刷）

找一个「只在刷牙中的帧里出现」的字段（状态码最好，频率差异次之）。**不要用帧长**——见上面第 2 节的坑。

固件侧还有个现成工具：`ble-proxy.yaml` 部署后，HA 里的 `Toothbrush GATT Frame` 实体会实时显示原始 hex（限频 3s），不用写 PC 脚本也能看帧。

---

## 6. 完整时间线参考 / Reference timeline

本项目从「广播检测」到「GATT 检测」的演进，供同类项目参考：

1. v1：`ble_presence` + 15s 阈值 → 底座每 2h 唤醒造成误触发
2. v2：48h 数据分析 → 发现底座唤醒规律（30~36s）→ 45s 阈值
3. v3：试图从广播 payload 破解 → 90+ 包对比确认逐字节相同 → **此路不通**
4. v4：PC 端 bleak 连接态抓帧 → 发现 `10 01` 状态码 → 协议破解完成
5. v5：GATT 方案上线 → 45s 广播兜底被 GATT 自己的连接循环击穿（1 天 3 次误触发）→ **移除兜底，GATT 成为唯一判据**
5. v5（当前）：ESPHome `ble_client` 固件实现 + 双触发器自动化 → 实战验证通过

每一步的失败原因和判据演进都值得记——**「唤醒但不刷」这个对照组是整个破解的关键**，没有它就无法证明任何判据的可靠性。
