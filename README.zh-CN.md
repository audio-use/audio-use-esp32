# audio-use-esp32

ESP32-S3（已在 M5Stack StickS3 实机验证）免驱 USB-C UAC 2.0 + HID Telephony 独立耳麦固件。

[English README](README.md) · [刷机、配网与验证指南](docs/SETUP-USB-ENDPOINT.md) · [通信协议](docs/PROTOCOL.md)

## 定位

本仓库仅包含独立的 ESP-IDF v5.4 硬件固件，可将 ESP32-S3 模拟为免驱 USB-C 耳麦（`AudioUse Headset`，同步 UAC 2.0 16 kHz / 48 kHz + HID Telephony），通过局域网 Wi-Fi（TCP `:8765/ws/device` 控制通道 + UDP `:8766` 20 ms PCM16 音频通道）对接本地语音网关。

离线自测固件变体（`tone440`、`loopback`、`loopback48k`）无需网关即可独立运行验证。

## 实机演示：iPhone 微信语音通话（91 秒）

<div align="center">

<a href="https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo.mp4">
  <img src="docs/assets/demo-iphone-wechat-cover.jpg" width="320" alt="M5Stack StickS3 USB-C UAC 2.0 实机 iPhone 微信语音通话演示">
</a>

<br>

**▶ [观看完整演示（720p · 91 秒 · 有声）](https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo.mp4)** · [精简版（8.3 MB）](https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo-web.mp4)

<sub>未剪辑真机微信语音通话：原装 USB-C iPhone + M5Stack StickS3（<code>bridge48k</code>）+ 局域网语音网关。全双工实时对话与随时打断，头像和昵称已打码。</sub>

</div>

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
