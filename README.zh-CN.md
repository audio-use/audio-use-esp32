# audio-use-esp32

ESP32-S3（已在 M5Stack StickS3 实机验证）免驱 USB-C UAC 2.0 + HID Telephony 独立耳麦固件。

[English README](README.md) · [刷机、配网与验证指南](docs/SETUP-USB-ENDPOINT.md) · [通信协议](docs/PROTOCOL.md)

## 定位

本仓库仅包含独立的 ESP-IDF v5.4 硬件固件，可将 ESP32-S3 模拟为免驱 USB-C 耳麦（`AudioUse Headset`，同步 UAC 2.0 16 kHz / 48 kHz + HID Telephony），通过局域网 Wi-Fi（TCP `:8765/ws/device` 控制通道 + UDP `:8766` 20 ms PCM16 音频通道）对接本地语音网关。

离线自测固件变体（`tone440`、`loopback`、`loopback48k`）无需网关即可独立运行验证。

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

## 实机演示：iPhone 微信语音通话（91 秒）

<a href="https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo.mp4">
  <img src="docs/assets/demo-iphone-wechat-cover.jpg" width="180" alt="M5Stack StickS3 USB-C UAC 2.0 实机 iPhone 微信语音通话演示">
</a>

▶ [观看完整演示（720p · 91 秒 · 有声）](https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo.mp4) · [精简版（8.3 MB）](https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo-web.mp4)

<sub>未剪辑真机微信语音通话：原装 USB-C iPhone + M5Stack StickS3（<code>bridge48k</code>）+ 局域网语音网关。全双工实时对话与随时打断，头像和昵称已打码。</sub>

---

## 开源协议与商业授权

本项目基于 **[GNU AGPL-3.0-or-later](LICENSE)** 开源，并**单独提供商业授权**：

- **开源使用（`AGPL-3.0-or-later`）**：个人学习、私下修改自用以及兼容 AGPL-3.0 的开源项目可免费使用。若向他人分发修改后的固件，或依据 AGPL 第 13 条通过网络向用户提供修改版服务，须遵守相应的完整源码提供义务。仅通过标准 USB UAC/HID 或公开的局域网协议与其他应用交互不会自动使外部程序成为 AGPL 衍生作品。
- **商业授权**：如需将本代码或固件集成至**闭源固件、商业硬件产品或专有 SDK/服务**中而不受 AGPL-3.0 开源义务约束，请联系作者（`@chenshaorong0118`）另行获取商业授权。
