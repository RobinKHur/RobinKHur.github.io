---
layout: post
title: Radar (in progress)
category: Embedded Systems
description: >-
  An instant-boot, pocketable handheld multi-tool built around an ESP32-S3 and a 5-inch capacitive touchscreen inside a custom 3D-printed PETG enclosure. Scoped down from an earlier Raspberry Pi concept to keep the device compact, fast to boot, and under a $200 bill of materials, it combines 24 GHz through-wall radar tracking and 9-axis IMU stabilization with a Flipper-inspired wireless suite covering Sub-GHz RF, NFC, RFID, and infrared. Over USB-C (with a BLE 5.0 fallback), it doubles as a desktop macro pad and media controller with live configuration updates. The firmware is built with an AI-assisted workflow on top of a modular FreeRTOS architecture that separates real-time sensor I/O from touchscreen rendering.
skills:
  - ESP32-S3
  - FreeRTOS
  - LVGL
  - TinyUSB / BLE 5.0 HID
  - RF & Wireless (Sub-GHz, NFC, RFID, IR)
  - 24 GHz Radar & IMU Fusion
  - 3D printing (PETG)
main-image: ""
---

## Architecture Overview

- **Form Factor & Enclosure** — 138 × 84 × 28 mm PETG unibody shell featuring ferrite-backed rear coil isolation and a 1.5 mm radar window.
- **Core Hardware** — ESP32-S3-DevKitC-1-N16R8 (16 MB Flash, 8 MB Octal PSRAM) driving a 5-inch capacitive touchscreen.
- **UI** — Minimalist LVGL dark-mode interface.

## Sensing & Wireless Suite

- **24 GHz Radar** — HLK-LD2450 through-wall 3-target tracking behind a clean 1.5 mm radar window.
- **9-Axis IMU Fusion** — BNO085 for yaw-stabilized tracking.
- **Sub-GHz ISM** — CC1101 capture and replay.
- **NFC (13.56 MHz)** — PN532 transceiver.
- **RFID (125 kHz)** — Read-only RDM6300 with a 5V → 3.3V voltage divider.
- **Infrared** — 38 kHz RMT infrared TX/RX.

## Desktop & Firmware Design

- **USB-C OTG & Wireless Fallback** — Native TinyUSB composite interface providing an HID macro grid, animated turntable media controls, and CDC serial JSON hot-reload into LittleFS, with BLE 5.0 HID fallback.
- **Asymmetric FreeRTOS Pinning** — Core 0 handles real-time I/O and mutex-guarded shared SPI; Core 1 runs PSRAM double-buffered LVGL rendering.
- **Code Layout** — Compact, domain-grouped module structure kept maintainable and AI-friendly.
