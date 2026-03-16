# GUARD Hardware — Wearable Device Firmware

This directory contains the Arduino firmware for the **GUARD wearable device**, running on a **Waveshare ESP32-S3 Touch 2.8** development board.

---

## 📋 Hardware Specifications

| Component | Part Number | Interface |
|---|---|---|
| MCU | ESP32-S3 (dual-core 240 MHz, 8 MB Flash) | — |
| Display | ST7789 320×240 TFT | SPI |
| Touch | CST328 capacitive controller | I2C |
| IMU | QMI8658 (Accel + Gyro 6-axis) | I2C |
| Audio DAC | PCM5101 | I2S |
| RTC | PCF85063A | I2C |
| Haptic | Vibration motor | GPIO |
| Power | LiPo battery + charging IC | ADC (voltage) |
| Storage | Micro SD card | SPI |

---

## 📁 Firmware Files

| File | Description |
|---|---|
| `GUARD.ino` | Main sketch — initialises all drivers, starts LVGL loop and DriverTask |
| `UI_Main.cpp/h` | LVGL touchscreen UI, WiFi HTTP server, BLE iBeacon advertising, fall detection loop |
| `Gyro_QMI8658.cpp/h` | IMU driver — accelerometer/gyroscope readings, step counting |
| `Display_ST7789.cpp/h` | TFT display SPI driver and backlight control |
| `Audio_PCM5101.cpp/h` | I2S audio DAC driver |
| `RTC_PCF85063.cpp/h` | Real-time clock driver |
| `Touch_CST328.cpp/h` | Capacitive touch controller driver |
| `LVGL_Driver.cpp/h` | LVGL v8 initialisation, display/touch callbacks, main loop |
| `LVGL_Example.cpp/h` | LVGL test/example screens |
| `LVGL_Music.cpp/h` | Music player UI component |
| `I2C_Driver.cpp/h` | Shared I2C bus initialisation and utilities |
| `BAT_Driver.cpp/h` | Battery voltage ADC reader |
| `PWR_Key.cpp/h` | Power button handler and haptic motor control |
| `SD_Card.cpp/h` | SD card (FAT) mount and file access |
| `Wireless.cpp/h` | WiFi and BLE scan utilities (used for testing) |

---

## 🔧 Setup & Flashing Guide

### Prerequisites

1. **Arduino IDE 2.x** — Download from [arduino.cc](https://www.arduino.cc/en/software)

2. **ESP32 Board Package** — Add this URL in Arduino IDE Preferences → Additional Board Manager URLs:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
   Then go to Tools → Board Manager → search **esp32** → Install by Espressif Systems

3. **Required Libraries** (install via Tools → Manage Libraries):
   - `lvgl` — version 8.x
   - `ArduinoJson` — version 6.x

### Configuration Before Flashing

Open `UI_Main.cpp` and update the WiFi credentials at the top of the file:

```cpp
#define WIFI_SSID  "YourNetworkName"
#define WIFI_PASS  "YourWiFiPassword"
```

> ⚠️ Never commit real credentials. After editing, keep `UI_Main.cpp` in your local working copy but be careful not to push credentials. Consider using a `secrets.h` file (add it to `.gitignore`) for credentials.

### Board Settings in Arduino IDE

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| USB CDC On Boot | Enabled |
| Flash Size | 8MB (64Mb) |
| Partition Scheme | 8M with spiffs (3MB APP/1.5MB SPIFFS) |
| PSRAM | OPI PSRAM |
| Upload Speed | 921600 |

### Flash

1. Connect the board via USB
2. Open `GUARD.ino` in Arduino IDE
3. Select the correct COM port (Tools → Port)
4. Click **Upload** (→ button)

---

## 🌐 HTTP API Endpoints

Once connected to WiFi, the wearable exposes the following endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/status` | GET | Returns JSON with steps, fall state, battery, worker name, notifications |
| `/notify` | POST | Push a notification to the wearable display |
| `/task` | POST | Add a task to the wearable task list |
| `/config` | POST | Update worker name, volume, brightness |

**Example `/status` response:**
```json
{
  "worker_name": "Worker",
  "steps": 4231,
  "fall_detected": false,
  "battery_mv": 3820,
  "wifi_ip": "192.168.1.42",
  "unread_notifs": 2
}
```

---

## 📡 BLE iBeacon

The device advertises as an iBeacon with:
- **UUID:** `E2C56DB5-DFFB-48D2-B060-D0F5A71096E0`
- **Major:** `1217`
- **Minor:** `23`

These values match the filters configured in the desktop software's `system_config.json`.
