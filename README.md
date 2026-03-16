# 🛡️ GUARD — General Unified Autonomous Real-time Detection System

> An end-to-end industrial worker safety platform combining a custom ESP32-S3 wearable device with an AI-powered desktop monitoring application — featuring BLE-based RTLS tracking, fall detection, fatigue monitoring, and Groq LLM-driven intelligence.

<div align="center">

![Platform](https://img.shields.io/badge/Hardware-ESP32--S3-blue?logo=espressif)
![Language](https://img.shields.io/badge/Firmware-Arduino%20%2F%20C%2B%2B-orange)
![Python](https://img.shields.io/badge/Software-Python%203.11-3776AB?logo=python)
![UI](https://img.shields.io/badge/UI-CustomTkinter-green)
![AI](https://img.shields.io/badge/AI-Groq%20LLaMA--3.3-blueviolet)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

</div>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [System Architecture](#-system-architecture)
- [Features](#-features)
- [Repository Structure](#-repository-structure)
- [Hardware](#-hardware)
  - [Components](#hardware-components)
  - [Setup & Flashing](#hardware-setup--flashing)
- [Software](#-software)
  - [Requirements](#software-requirements)
  - [Installation](#installation)
  - [Running the App](#running-the-app)
- [Configuration](#-configuration)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📖 Project Overview

**GUARD** is a real-time safety monitoring system built for industrial and hazardous work environments such as factories, construction sites, and warehouses. It consists of two tightly integrated components:

- **Wearable Device** — A custom firmware running on a **Waveshare ESP32-S3 Touch 2.8** smartwatch-style device. It advertises as a BLE iBeacon, exposes a REST API over WiFi, tracks worker health (steps, fall detection, battery), and displays live status on a touchscreen powered by LVGL.

- **Desktop Application** — A Python application with a CustomTkinter GUI that polls wearable devices and BLE scanner nodes over the local network, performs real-time RSSI-based location tracking, detects anomalies, runs a local risk-scoring engine, and optionally queries the Groq LLM (LLaMA-3.3-70B) for AI safety briefings and analysis.

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          GUARD System Overview                           │
│                                                                          │
│  ┌──────────────────────────────┐                                        │
│  │  Wearable Device             │   BLE iBeacon advertisement            │
│  │  (ESP32-S3 + LVGL UI)        │──────────────────────────────────────▶ │
│  │                              │                                        │
│  │  • QMI8658 IMU (Accel/Gyro)  │   HTTP REST API (WiFi LAN)             │
│  │  • ST7789 Touch Display      │──────────────────────────────────────▶ │
│  │  • PCM5101 Audio             │                                        │
│  │  • PCF85063 RTC              │                                        │
│  │  • BLE + WiFi (dual-mode)    │                                        │
│  └──────────────────────────────┘                                        │
│                                                │                         │
│                        ┌───────────────────────▼──────────────────────┐  │
│  BLE Scanner Nodes ──▶ │     Desktop Application  (Python + CTk)      │  │
│  (RSSI data via HTTP)  │                                               │  │
│                        │  ┌──────────┐  ┌───────────┐  ┌──────────┐  │  │
│                        │  │Dashboard │  │ RTLS View │  │ AI Panel │  │  │
│                        │  └──────────┘  └───────────┘  └──────────┘  │  │
│                        │  ┌──────────┐  ┌───────────┐                 │  │
│                        │  │DeviceMgr │  │AudioCast  │                 │  │
│                        │  └──────────┘  └───────────┘                 │  │
│                        │                                               │  │
│                        │  Core: api_client | data_mgr | ai_engine      │  │
│                        │         audio_mgr | config                    │  │
│                        └─────────────────────┬─────────────────────── ┘  │
│                                              │                           │
│                                     ┌────────▼────────┐                 │
│                                     │   Groq Cloud API│                 │
│                                     │  (LLaMA-3.3-70B)│                 │
│                                     └─────────────────┘                 │
└──────────────────────────────────────────────────────────────────────────┘
```

**Data Flow:**
1. The **wearable** continuously advertises as a BLE iBeacon (Major: 1217, Minor: 23) and serves live health data over a WiFi HTTP endpoint
2. **BLE Scanner Nodes** (separate ESP32 devices) scan for iBeacon advertisements and report RSSI values to the desktop app via HTTP
3. The **desktop app's `api_client`** polls all nodes with per-IP circuit breakers for fault-tolerant networking
4. **`data_mgr`** stores worker positions, wearable states, and events in memory with CSV persistence
5. **`ai_engine`** runs a local rule/risk scoring engine continuously, and queries Groq on demand for LLM-powered insights
6. The **CustomTkinter UI** renders everything live across multiple dashboard panels

---

## ✨ Features

### 📡 Wearable Device (Hardware)
- **BLE iBeacon advertising** — Broadcasts worker identity for RTLS positioning
- **WiFi REST API** — Serves live JSON status (steps, fall state, battery, worker name, notifications)
- **Fall Detection** — QMI8658 IMU-based free-fall detection at 50 ms cadence
- **Step Counter** — Pedometer with configurable fatigue thresholds
- **Touchscreen UI** — LVGL-powered interface (320×240 ST7789) with home screen, tasks, notifications, and settings
- **Haptic Feedback** — Vibration motor alerts on incoming notifications and touch
- **Battery Monitoring** — Live voltage reading with visual indicator
- **RTC Clock** — PCF85063 real-time clock displayed on the home screen
- **Audio Output** — PCM5101 DAC for alert tones and audio playback
- **SD Card** — Storage for audio assets and logs

### 🖥️ Desktop Application (Software)
- **Real-Time Location Tracking (RTLS)** — RSSI triangulation with z-score anomaly detection and distance-jump alerts
- **Wearable Health Dashboard** — Live step count, fatigue classification (OK / WARN / HIGH / CRITICAL), fall detection cross-reference
- **AI Engine** — Local rule engine (always-on) + Groq LLM integration (LLaMA-3.3-70B) for security briefings, event summarisation, and freeform Q&A
- **Automation Engine** — CSV-configured rule-based alerts and actions
- **Audio Broadcast (PA)** — Send voice/audio announcements to site speakers
- **Circuit Breaker Networking** — Per-IP failure isolation prevents one bad device from stalling all polling threads
- **Event Logging** — CSV-based incident log for post-event review

---

## 📂 Repository Structure

```
GUARD/
│
├── hardware/                        # ESP32-S3 wearable device firmware (Arduino)
│   ├── GUARD.ino                    # Main sketch — setup(), loop(), DriverTask
│   ├── UI_Main.cpp / .h             # LVGL touchscreen UI + WiFi HTTP server + BLE advertising
│   ├── Gyro_QMI8658.cpp / .h        # IMU driver (accelerometer + gyroscope)
│   ├── Display_ST7789.cpp / .h      # TFT display driver
│   ├── Audio_PCM5101.cpp / .h       # I2S audio DAC driver
│   ├── RTC_PCF85063.cpp / .h        # Real-time clock driver
│   ├── Touch_CST328.cpp / .h        # Capacitive touchscreen driver
│   ├── LVGL_Driver.cpp / .h         # LVGL initialisation and loop
│   ├── I2C_Driver.cpp / .h          # Shared I2C bus utilities
│   ├── BAT_Driver.cpp / .h          # Battery voltage monitor
│   ├── PWR_Key.cpp / .h             # Power button + haptic motor
│   ├── SD_Card.cpp / .h             # SD card filesystem
│   ├── Wireless.cpp / .h            # WiFi + BLE scan utilities
│   └── README.md                    # Hardware setup, wiring, and flashing guide
│
├── software/                        # Python desktop monitoring application
│   ├── main.py                      # Entry point — launches CustomTkinter GUI
│   ├── requirements.txt             # Python dependencies
│   ├── core/
│   │   ├── ai_engine.py             # Groq LLM + local risk/rule engine
│   │   ├── api_client.py            # HTTP client with per-IP circuit breaker
│   │   ├── audio_mgr.py             # Audio broadcast manager
│   │   ├── config.py                # Config loader/saver (JSON)
│   │   ├── data_mgr.py              # In-memory data store + CSV persistence
│   │   └── __init__.py
│   ├── ui/
│   │   ├── main_window.py           # Root application window
│   │   ├── styles.py                # Shared colour tokens and style constants
│   │   ├── views/
│   │   │   ├── dashboard.py         # Live worker stat cards and overview
│   │   │   ├── rtls_nodes.py        # Scanner node management and RSSI map
│   │   │   ├── device_mgr.py        # Wearable device registration and status
│   │   │   ├── ai_panel.py          # AI briefings and LLM chat interface
│   │   │   └── audio_cast.py        # PA / broadcast panel
│   │   └── __init__.py
│   └── data/                        # Runtime config and template CSVs
│       ├── automation_rules.csv     # Rule definitions (safe to commit)
│       ├── beacon_links.csv         # Beacon-to-worker mapping template
│       ├── scanner_nodes.csv        # Scanner node IP registry template
│       ├── wearable_devices.csv     # Wearable device registry template
│       ├── workers_registry.csv     # Worker profile template
│       └── system_config.json.example  # Config template — NO real secrets
│
├── docs/                            # Diagrams and documentation assets
│   └── architecture.png
│
├── .gitignore
├── LICENSE
├── CONTRIBUTING.md
└── README.md
```

---

## 🔧 Hardware

### Hardware Components

| Component | Part | Purpose |
|---|---|---|
| **Microcontroller** | Waveshare ESP32-S3 Touch 2.8 | Main MCU — WiFi, BLE, processing |
| **IMU** | QMI8658 (Accel + Gyro) | Fall detection, step counting |
| **Display** | ST7789 320×240 TFT | LVGL touchscreen UI |
| **Touch** | CST328 capacitive controller | Touch input |
| **Audio DAC** | PCM5101 (I2S) | Alert tones and audio playback |
| **RTC** | PCF85063 | Real-time clock |
| **Battery** | LiPo + voltage divider | Wearable power source |
| **Haptic** | Vibration motor via PWR_Key | Touch and alert feedback |
| **Storage** | Micro SD card | Asset and log storage |

### Hardware Setup & Flashing

> 📄 See [`hardware/README.md`](hardware/README.md) for detailed wiring diagrams and flashing steps.

**Quick start:**

1. Install [Arduino IDE](https://www.arduino.cc/en/software) (2.x recommended)
2. Add the ESP32 board package:
   - In Arduino IDE: File → Preferences → Additional Board URLs:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Install required libraries via Arduino Library Manager:
   - `lvgl` (v8.x)
   - `ArduinoJson`
4. Open `hardware/GUARD.ino` in Arduino IDE
5. **Before flashing** — edit `UI_Main.cpp` and update:
   ```cpp
   #define WIFI_SSID  "YourNetworkName"
   #define WIFI_PASS  "YourPassword"
   ```
6. Select board: **ESP32S3 Dev Module** and flash

---

## 💻 Software

### Software Requirements

| Requirement | Version |
|---|---|
| Python | 3.11+ |
| customtkinter | ≥ 5.2.0 |
| requests | ≥ 2.31.0 |
| sounddevice | ≥ 0.4.6 |
| numpy | ≥ 1.26.0 |
| lameenc | ≥ 1.7.0 |

**External API:**
- [Groq API Key](https://console.groq.com/) — Free tier available. Required for LLM features only; the local rule engine works without it.

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/GUARD.git
cd GUARD

# 2. Create and activate a virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

# 3. Install dependencies
cd software
pip install -r requirements.txt

# 4. Set up config
cp data/system_config.json.example data/system_config.json
# Edit data/system_config.json and add your Groq API key
```

### Running the App

```bash
cd software
python main.py
```

The GUARD desktop application will launch in dark mode. On first run, navigate to **Settings** to register your scanner node IPs and configure your Groq API key.

---

## ⚙️ Configuration

Edit `software/data/system_config.json` (never commit this file — it's in `.gitignore`):

```json
{
  "groq_api_key": "YOUR_GROQ_API_KEY_HERE",
  "rtls_major_filter": "1217",
  "rtls_minor_filter": "23",
  "poll_interval_rtls": 0.5,
  "poll_interval_wearables": 2.0,
  "detection_timeout": 120,
  "api_timeout": 4.0,
  "fatigue_thresholds": {
    "warn": 8000,
    "high": 12000,
    "crit": 16000,
    "cooldown": 1800
  }
}
```

| Key | Default | Description |
|---|---|---|
| `groq_api_key` | `""` | Groq Cloud API key for LLM features |
| `rtls_major_filter` | `"1217"` | BLE iBeacon major ID to track |
| `rtls_minor_filter` | `"23"` | BLE iBeacon minor ID to track |
| `poll_interval_rtls` | `0.5` | RTLS scanner polling interval (seconds) |
| `poll_interval_wearables` | `2.0` | Wearable polling interval (seconds) |
| `detection_timeout` | `120` | Seconds before worker marked absent |
| `api_timeout` | `4.0` | HTTP request timeout (seconds) |

---

## 🚀 Future Improvements

- [ ] **Web dashboard** — Browser-accessible UI over the LAN
- [ ] **MQTT transport** — Replace HTTP polling with MQTT for lower latency
- [ ] **OTA firmware updates** — Push firmware updates to wearables wirelessly
- [ ] **Multi-site support** — Monitor several facilities from one application
- [ ] **SQLite/PostgreSQL backend** — Replace CSV storage for larger deployments
- [ ] **Mobile supervisor app** — Push alerts to a smartphone
- [ ] **Geofence zones** — Define restricted areas with automatic alerts
- [ ] **PDF incident reports** — Auto-generated shift summaries
- [ ] **CCTV integration** — Link RTLS zones to camera feeds

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

Built as a final-year engineering project.
Give it a ⭐ if you found it useful!
