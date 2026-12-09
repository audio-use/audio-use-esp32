# audio-use-esp32

Driverless USB-C UAC 2.0 + HID Telephony headset firmware for ESP32-S3 (tested on M5Stack StickS3).

[中文说明](README.zh-CN.md) · [USB Endpoint Setup & Flashing Guide](docs/SETUP-USB-ENDPOINT.md) · [Wire Protocol](docs/PROTOCOL.md)

## Overview

This repository contains the standalone ESP-IDF v5.4 firmware that turns an ESP32-S3 board into a driverless USB-C headset (`AudioUse Headset`, UAC 2.0 Synchronous 16 kHz / 48 kHz + HID Telephony) bridging iOS / Android / desktop USB call audio to a local LAN gateway over Wi-Fi (WebSocket control on `:8765/ws/device` + UDP 20 ms PCM16 audio on `:8766`).

Offline self-test variants (`tone440`, `loopback`, `loopback48k`) run standalone with no gateway required.

## Firmware Variants (Built via GitHub Actions)

| Variant | USB Rate | Purpose |
| :--- | :--- | :--- |
| `bridge` | 16 kHz | Wi-Fi gateway bridge (native 16 kHz) |
| **`bridge48k`** | **48 kHz** | **Recommended for iOS cellular / WeChat calls** (phase-continuous 3:1 DSP ↔ 16 kHz Wi-Fi PCM) |
| `loopback` | 16 kHz | Offline 400 ms digital loopback verification |
| `loopback48k` | 48 kHz | Offline loopback exercising 48↔16 kHz DSP |
| `tone440` | 16 kHz | Offline 440 Hz intermittent test tone + speaker level monitor |

## Quick Build (ESP-IDF v5.4)

```bash
idf.py set-target esp32s3
idf.py build
```

For prebuilt CI artifacts, flashing (`0x0` merged image / `0x10000` app-only upgrade), and SoftAP provisioning (`AudioUse-Setup` → `http://192.168.4.1`), see [docs/SETUP-USB-ENDPOINT.md](docs/SETUP-USB-ENDPOINT.md).

## Demo: Real iPhone WeChat Call (91s)

<a href="https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo.mp4">
  <img src="docs/assets/demo-iphone-wechat-cover.jpg" width="180" alt="Real iPhone WeChat voice call via M5Stack StickS3 USB-C UAC 2.0">
</a>

▶ [Watch Full Demo (720p · 91s · with audio)](https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo.mp4) · [Compact Version (8.3 MB)](https://github.com/audio-use/audio-use-esp32/releases/download/v1.0.0/audio-use-iphone-wechat-demo-web.mp4)

<sub>Unedited real-world WeChat voice call on a stock USB-C iPhone + M5Stack StickS3 (<code>bridge48k</code>) + LAN voice gateway. Real-time full-duplex speech &amp; instant barge-in; avatars/names masked.</sub>

---

## License & Commercial Use

This project is licensed under **[GNU AGPL-3.0-or-later](LICENSE)**, with **commercial licensing available separately**:

- **Open Source (`AGPL-3.0-or-later`)**: Free for personal study, local private modification, and AGPL-3.0-compatible open-source projects. Distributing modified firmware or operating a modified version over a network for users (AGPL Section 13) triggers corresponding source-code obligations under AGPL-3.0. Merely communicating with other applications over standard USB UAC/HID or the documented LAN wire protocol does not by itself make them AGPL derivative works.
- **Commercial Licensing**: If you wish to incorporate this firmware/code into closed-source hardware, proprietary firmware, or commercial products without AGPL-3.0 obligations, please contact the author (`@chenshaorong0118`) for a separate commercial license.
