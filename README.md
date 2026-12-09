<div align="center">

# 🖨️ Uprint Kiosk for Windows

### Turn any Windows PC and printer into a 24/7 self-service printing kiosk.

The kiosk app behind **[Uprint](https://uprintbd.com)**, a network of self-service printing kiosks across university campuses in Chattogram, Bangladesh. Students print with an OTP or a QR scan; the kiosk handles the download, the printer and everything that can go wrong in between.

[![Platform](https://img.shields.io/badge/▶_Platform-uprintbd.com-FF6B00?style=for-the-badge)](https://uprintbd.com)
[![Status](https://img.shields.io/badge/status-in_testing-F5A623?style=for-the-badge)](https://uprintbd.com)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows_10%2F11-0078D4?style=flat-square&logo=windows&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PyInstaller](https://img.shields.io/badge/PyInstaller-1F6FEB?style=flat-square&logo=python&logoColor=white)

<img src="screenshots/02-home-otp-qr.png" alt="Uprint Kiosk home screen with QR code and OTP entry" width="780">

</div>

---

## ⚡ What it solves

> The first Uprint kiosks run on custom Raspberry Pi hardware. Every new location needed that hardware built, wired and shipped.

**Uprint Kiosk for Windows** brings the same kiosk to any Windows PC with a USB or network printer. It talks to the same Uprint server, so a new location only needs a PC, a printer and one app.

```mermaid
flowchart LR
    A["🔑 Enter OTP or scan QR"] --> B["✅ Server checks balance and price"]
    B --> C["📄 Printing details"]
    C --> D["⬇️ Download"]
    D --> E["🖨️ Print with all options"]
    E --> F["📊 Printed sheets reported"]
    style A fill:#FFF4EB,stroke:#FF6B00
    style F fill:#FF6B00,color:#fff,stroke:#FF6B00
```

---

## ✨ Features

| | Feature | What it does |
|:-:|---|---|
| 🔑 | **OTP + QR printing** | Home screen shows the kiosk QR beside six OTP boxes; works with keyboard, numpad and touch |
| 📡 | **Direct Print** | Jobs sent from uprintbd.com arrive over MQTT and print instantly, queued while the kiosk is busy |
| 🧾 | **Every print option** | Page ranges, odd/even, copies, two-sided, colour or B&W, paper size, 2–16 pages per sheet, fit to page, landscape |
| 🟢 | **Live printer health** | Ready, Paper Empty, Paper Jam, Door Open, Toner Low/Empty, Offline, each with its own screen |
| 🔌 | **Plug-and-print setup** | New printers are found, saved, reported to the server and print an instruction page |
| 🌐 | **Network watchdog** | No Internet, Server Not Reachable and No Wi-Fi/LAN screens that clear themselves |
| 🔒 | **Remote lock** | A kiosk locked from the dashboard shows "Kiosk Currently Unavailable" and reopens when unlocked |
| 🛠️ | **Technician Menu** | PIN-protected tools: select printer, test page, Wi-Fi setup, health check, logs, restart |
| 🩺 | **Kiosk Health** | One screen of green and red checks, each saying what to fix |
| ⬆️ | **Safe updates** | Daily version check, one-tap download page, automatic rollback if a new version fails |
| 🖥️ | **Any screen** | Modern dark UI that fits any resolution, landscape or portrait, windowed or fullscreen |
| ♻️ | **Runs unattended** | Auto-start, self-restart, keep-awake, cleanup after power cuts, timestamped logs |

---

## 📸 Screens

| Welcome | Touch keypad |
|:-:|:-:|
| <img src="screenshots/01-welcome.png" width="400"> | <img src="screenshots/03-touch-keypad.png" width="400"> |
| **Printing details** | **Downloading** |
| <img src="screenshots/04-printing-details.png" width="400"> | <img src="screenshots/05-downloading.png" width="400"> |
| **Printing** | **Paper empty** |
| <img src="screenshots/06-printing.png" width="400"> | <img src="screenshots/07-paper-empty.png" width="400"> |
| **Wrong OTP** | **Locked from the dashboard** |
| <img src="screenshots/08-wrong-otp.png" width="400"> | <img src="screenshots/09-kiosk-locked.png" width="400"> |
| **Technician Menu** | **Kiosk Health** |
| <img src="screenshots/10-technician-menu.png" width="400"> | <img src="screenshots/11-kiosk-health.png" width="400"> |
| **Update available** | **Portrait touchscreen** |
| <img src="screenshots/12-update-available.png" width="400"> | <img src="screenshots/13-portrait-touch.png" width="140"> |

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph Kiosk["🖥️ Uprint Kiosk app"]
        W["Watchdog<br/>starts and restarts every part"]
        D["Kiosk screen<br/>OTP, printing, Direct Print"]
        P["Printer monitor<br/>finds and sets up printers"]
        U["Update checker<br/>daily version check"]
        W --> D
        W --> P
        W --> U
        P -. "screens" .-> D
        U -. "update info" .-> D
    end
    D <-->|"HTTPS"| S["Uprint server (Django)"]
    D <-->|"MQTT: Direct Print + live status"| S
    P -->|"printer details"| S
    U -->|"version check"| S
    D --> PR["🖨️ USB or network printer"]
    S --> DB["Kiosk Management dashboard"]
```

Each part runs as its own process, so a problem in one never takes down the kiosk screen. The watchdog restarts any part that stops within 3 seconds.

---

## 🔄 From Raspberry Pi to Windows

| | Raspberry Pi kiosk | Windows kiosk |
|---|---|---|
| Hardware | Custom PCB, TFT screen, keypad | Any PC, monitor, keyboard or touchscreen |
| Screen | 240×320 TFT | Any resolution, landscape or portrait |
| Printers | USB | USB and network |
| Server | Uprint API + MQTT | Same API and MQTT, no server changes needed |
| Updates | Remote file update | Daily check, download page, rollback |
| Device ID | `UP…` | `UPW…` |

---

## 👨‍💻 My role

- Ported the Uprint Raspberry Pi kiosk firmware to a Windows desktop app, keeping the same server API and MQTT messages
- Designed the new kiosk UI: about 60 screens that scale to any display, with keyboard, numpad and touch input
- Built the printing pipeline: page selection, pages per sheet, print options, job tracking and printed-sheet reporting
- Built the reliability layer: watchdog processes, printer and network monitoring, remote lock, safe updates with rollback
- Added a build pipeline that produces a single versioned app with its icon and version info

---

<div align="center">

**Part of the Uprint platform:**
[📄 Uprint Lab Sheet Builder](https://github.com/MSSohan/Uprint-Lab-Sheet-Builder) ·
[📍 Find Nearest Uprint Kiosk](https://github.com/MSSohan/Find-Nearest-Uprint-Kiosk) ·
[🛠️ Uprint Kiosk Management](https://github.com/MSSohan/Uprint-Kiosk-Management) ·
[🖨️ Uprint Kiosk for Windows](https://github.com/MSSohan/Uprint-Kiosk-Windows)

<sub>The production source code is private. This repository is a showcase of the app.</sub>

</div>
