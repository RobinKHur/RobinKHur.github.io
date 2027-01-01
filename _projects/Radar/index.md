---
layout: post
title: Radar (in progress)
category: Embedded Systems
description: >-
  This project centers on an instant-boot, pocketable handheld multi-tool "brick" (138 × 84 × 28 mm) housed in a PETG unibody enclosure, built around an ESP32-S3-DevKitC-1-N16R8 (16 MB Flash, 8 MB Octal PSRAM) and a 5-inch capacitive touchscreen running a minimalist LVGL dark-mode UI (#0A0A0C / #1C1C22). After deliberately cutting the thermal camera, 100 m rangefinder, and Raspberry Pi 5 host to protect Z-height, power-on speed, and a sub-$200 BOM, the build pairs 24 GHz through-wall 3-target tracking (HLK-LD2450) with yaw-stabilized 9-axis IMU fusion (BNO085) and a Flipper-inspired wireless suite—Sub-GHz ISM capture/replay (CC1101), 13.56 MHz NFC (PN532), read-only 125 kHz RFID (RDM6300 with a 5V → 3.3V divider), and 38 kHz RMT infrared TX/RX—alongside ferrite-backed rear coil isolation and a clean 1.5 mm radar window. On the desktop side, native USB-C OTG runs a TinyUSB composite interface (HID macro grid and animated turntable media controls plus CDC serial JSON hot-reload into LittleFS, with a BLE 5.0 HID fallback), while firmware stays maintainable and AI-friendly through asymmetric FreeRTOS core pinning (Core 0 real-time I/O and mutex-guarded shared SPI; Core 1 PSRAM double-buffered LVGL rendering) organized into a compact domain-grouped file layout.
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
- **UI** — Minimalist LVGL dark-mode interface (`#0A0A0C` / `#1C1C22`).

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
