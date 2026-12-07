# audio-use-esp32

ESP32-S3（已在 M5Stack StickS3 实机验证）免驱 USB-C UAC 2.0 + HID Telephony 耳麦固件，独立拆分自 [`audio-use/audio-use`](https://github.com/audio-use/audio-use)（基线提交 `300e9be`）。

[English README](README.md) · [刷机、配网与验证指南](docs/SETUP-USB-ENDPOINT.md) · [通信协议](docs/PROTOCOL.md)

## 定位

本仓库仅包含独立的 ESP-IDF v5.4 硬件固件，可将 ESP32-S3 模拟为免驱 USB-C 耳麦（`AudioUse Headset`，同步 UAC 2.0 16 kHz / 48 kHz + HID Telephony），通过局域网 Wi-Fi（TCP `:8765/ws/device` 控制通道 + UDP `:8766` 20 ms PCM16 音频通道）对接 [`audio-use`](https://github.com/audio-use/audio-use) 网关。

桌面原生抓音、虚拟麦克风驱动与 Agent 控制面仍在主库 [`audio-use/audio-use`](https://github.com/audio-use/audio-use) 维护。

## CI 固件变体

| 变体 | USB 采样率 | 用途 |
| :--- | :--- | :--- |
| `bridge` | 16 kHz | Wi-Fi 网关直连（原生 16 kHz） |
| **`bridge48k`** | **48 kHz** | **iOS 蜂窝电话 / 微信推荐**（相位连续 3:1 DSP ↔ 16 kHz Wi-Fi PCM） |
| `loopback` | 16 kHz | 离线 400 ms 数字回环验证 |
| `loopback48k` | 48 kHz | 离线 48↔16 kHz DSP 回环验证 |
| `tone440` | 16 kHz | 离线 440 Hz 间歇测试音与下行电平监控 |

## 本地编译（ESP-IDF v5.4）

```bash
idf.py set-target esp32s3
idf.py build
```

CI 预编译固件下载、首次合并刷写（`0x0`）、保留配网升级（`0x10000`）及 SoftAP 网页配网（`AudioUse-Setup` → `http://192.168.4.1`）请查阅 [docs/SETUP-USB-ENDPOINT.md](docs/SETUP-USB-ENDPOINT.md)。
