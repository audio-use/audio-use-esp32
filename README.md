# audio-use-esp32

Driverless USB-C UAC 2.0 + HID Telephony headset firmware for ESP32-S3 (tested on M5Stack StickS3), split out from [`audio-use/audio-use`](https://github.com/audio-use/audio-use) (baseline commit `300e9be`).

[中文说明](README.zh-CN.md) · [USB Endpoint Setup & Flashing Guide](docs/SETUP-USB-ENDPOINT.md) · [Wire Protocol](docs/PROTOCOL.md)

## Overview

This repository contains the standalone ESP-IDF v5.4 firmware that turns an ESP32-S3 board into a driverless USB-C headset (`AudioUse Headset`, UAC 2.0 Synchronous 16 kHz / 48 kHz + HID Telephony) bridging iOS / Android / desktop USB call audio to an [`audio-use`](https://github.com/audio-use/audio-use) gateway over Wi-Fi (WebSocket control on `:8765/ws/device` + UDP 20 ms PCM16 audio on `:8766`).

Desktop-native capture and the Agent Control Plane live in [`audio-use/audio-use`](https://github.com/audio-use/audio-use).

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
