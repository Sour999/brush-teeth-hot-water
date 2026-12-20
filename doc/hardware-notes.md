# 硬件与踩坑记录 / Hardware Notes & Pitfalls

## 线路板介绍 / Board Overview

主控板：**ESP32-C3-DevKitM-1**（注意不是 S3！）

| 项目 / Item | 参数 / Spec |
|---|---|
| SoC | ESP32-C3（单核 RISC-V @160MHz） |
| 无线 / Radio | WiFi 2.4GHz + BLE 5.0（同一天线，分时复用 / shared antenna, time-multiplexed） |
| Flash | 4MB 内置（SPI） |
| 板载 RGB 灯 / On-board LED | WS2812（NeoPixel），数据脚 **GPIO8**，GRB 顺序 |
| USB | 板上有两个口：`USB`（原生 CDC，即插即用免驱动）和 `UART`（USB 转串口芯片） |

> 💡 **买板提示**：这类"ESP32-S3 N16R8"标题的淘宝链接实际发货经常是 C3。
> 收货后第一件事用 `esptool chip_id` 确认真实型号，配置里 `esp32.board` 必须和实际芯片一致，否则固件刷不进去或跑不起来。
>
> ⚠️ **Buying tip**: listings titled "ESP32-S3" often ship a C3. Always verify with `esptool chip_id` first — the `esp32.board` setting must match the real chip.

## 踩坑记录 / Pitfalls (all actually encountered)

### 1. 板子不是 S3 而是 C3 / Wrong chip: S3 listed, C3 shipped

- 症状 / Symptom: 红灯常亮、刷机失败或反复重启
- 诊断 / Fix: `esptool --port COMx chip_id` 看真实芯片 → 改 `esp32.board: esp32-c3-devkitm-1` 重新编译

### 2. USB 转串口驱动缺失 / Missing USB-UART driver

- 症状 / Symptom: 设备管理器里串口设备带黄色感叹号，`Present: False`
- 诊断 / Fix: 板载 CH340K（`VID_1A86&PID_7522`）不在老版 CH340 驱动（仅认 7523）的支持列表里 → 装 WCH 官方 v4.0+ 驱动
- 绕过 / Workaround: 换插 `USB` 口（原生 CDC，Windows 内置驱动免安装）

### 3. Windows 下编译 ESP-IDF / Building ESP-IDF on Windows

- Git Bash (MSYS) 环境会被 ESP-IDF 工具链直接拒绝：`MSys/Mingw is not supported` → 用 PowerShell/CMD
- 默认 IDF 缓存路径太深会超 Windows MAX_PATH → 设置 `ESPHOME_ESP_IDF_PREFIX=C:\ESPHome\idf`（短路径）
- 编译器压缩包（xtensa/riscv 工具链，合计 >1GB）从 GitHub 下载极慢 → 用多线程分段下载（curl 分 Range 并发）后手动解压，注意校验 SHA256（tools.json 里有官方值）
- 中断过的解压会留下损坏的 `.exe`（"文件或目录损坏且无法读取"）→ 删除/隔离后重新完整解压

### 4. ESPHome 实体 ID 坑 / Entity ID gotcha

- `name: "牙刷使用中"`（纯中文）会生成 `binary_sensor._____`（全是下划线）→ 实体名用英文，显示名在 HA 里改中文
- `ble_presence` **不支持** `object_id` 选项，别试

### 5. 找牙刷 MAC / Discovering the toothbrush MAC

- `esp32_ble_tracker` 的设备发现日志是 VERBOSE 级别，默认 logger 看不到
- 推荐做法：在 `esp32_ble_tracker` 下临时加 `on_ble_advertise` lambda 打印 `x.address_str()` / `x.get_name()` / `x.get_rssi()`，logger 开 INFO 就够（用 ESP_LOGI）
- 牙刷必须在**刷牙/工作状态**才持续广播（每 0.3~0.5 秒一次），待机不广播

### 6. 涂鸦设备 IP 漂移 / Tuya device IP drift

- 涂鸦 Wi-Fi 设备（DHCP 无绑定）会随路由器租约漂移 IP，HA 里写的固定 IP 迟早失效（报错 `901 Network Error`）
- 根治：在路由器上给设备的 **DHCP 交互 MAC**（注意不是设备标签上的 MAC，涂鸦设备常用随机化 MAC 发包）做 IP-MAC 静态绑定
- 本项目在 iKuai 路由器上绑定后问题彻底消失

### 7. 状态灯 / Status LED

- esp-idf 框架下 WS2812 只能用 `esp32_rmt_led_strip` 平台（`neopixelbus` 不支持 esp-idf）
- `esphome:` / `wifi:` / `api:` 三个根键**不能重复声明**——带钩子的完整配置放一处，原来的简写段要删掉，否则 YAML 重复键报错
- `rgb_order` 已弃用（2027.3 移除）→ 改用 `channel_colors: GRB`

### 8. 熄灭 WS2812：必须用 turn_off，不能用 brightness: 0%

- **症状**：状态机报 `ready`（应该熄灭），灯却一直亮红
- **根因**：`light.turn_on: brightness: 0%` 只是把内部状态标为"不亮"，**不会发送新的数据帧**。WS2812 是锁存器件，收不到新帧就保持上一帧颜色——于是永远冻在最后一次写入的红色上
- **正解**：`light.turn_off` 会真正发一帧全黑数据
- 诊断技巧：临时把 light 的 `internal` 改成 `false`，用 aioesphomeapi 的 `light_command` 主动设纯绿/纯红，肉眼确认 WS2812 是否受控，从而区分"代码 bug"和"板载电源灯"

### 9. 状态灯设计：事件驱动 vs 状态驱动

- **踩过的坑**：三个事件（WiFi 断开 / API 断开 / 开机）各自直接写灯 → 蓝闪用 `while true` 死循环且没人停它，红灯又因"任何 API 客户端断开"误触发 → 红蓝齐亮
- **正解**：只维护一个 `led_state` 变量（0 booting / 1 connecting / 2 ready / 3 error），所有事件只改这个变量；颜色由唯一入口 `set_led_state` 渲染；蓝闪交给 `interval: 500ms` 按状态渲染，不用死循环
- **错误分级**：只有 `wifi.on_disconnect` 才是真错误；API 客户端断开（HA 重启、OTA、看日志）只是 `connecting`，会自愈重连
- **可观测性**：把灯态用两个 `text_sensor` 报给 HA（`Status LED` / `Status Reason`），用状态变化触发 publish，不用 `update_interval`（否则每秒刷 2 条日志）

### 10. 板载两颗灯，别搞混 / Two LEDs on the board

- **5V 电源指示灯**：硬件直连 USB 5V，通电就亮，**软件无法关闭**（不经过 GPIO）——这是正常的
- **RGB LED (WS2812)**：GPIO8 驱动，完全软件可控——这才是状态灯
- 官方硬件文档：https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32c3/esp32-c3-devkitm-1/user_guide.html

## 刷机命令 / Flashing

```bash
pip install esphome
esphome run ble-proxy.yaml --device COM5    # first flash via USB (UART or native USB port)
esphome run ble-proxy.yaml --device 10.0.0.x # subsequent OTA updates
```
