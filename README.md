<div align="center">

# 🔥 LPG Gas Leakage Detector 🚨

### *Detect it. Alert it. Ventilate it.*

An Arduino-powered safety prototype that senses LPG leaks, sounds the alarm, starts an exhaust fan and moves a servo, all in real time.

<br>

![Arduino](https://img.shields.io/badge/Arduino-Uno_R3-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-MQ_Series-E74C3C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Working-2ECC71?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F1C40F?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🧰 Components](#-components)
- [🔄 How It Works](#-how-it-works)
- [🔌 Circuit Connections](#-circuit-connections)
- [🚀 Getting Started](#-getting-started)
- [🎛️ Calibration](#️-calibration)
- [⚙️ Configuration](#️-configuration)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [📂 Project Structure](#-project-structure)
- [🔮 Future Improvements](#-future-improvements)
- [📜 License](#-license)

---

## ✨ Features

| | Feature | Description |
|:-:|---|---|
| 📟 | **Live Display** | Gas level and status shown on a 16x2 LCD and the Serial Monitor |
| ⏳ | **Warm-up Countdown** | Gives the MQ sensor time to heat up before measuring |
| 📊 | **Smoothed Readings** | Averages 10 samples to reduce sensor noise |
| 🎚️ | **Smart Thresholds** | Separate ON/OFF levels (hysteresis) stop the alarm from flickering |
| 🔴 | **Visual Alert** | Red LED blinks during a leak, green LEDs glow when safe |
| 🔔 | **Audible Alert** | Buzzer beeps in sync with the red LED |
| 🌀 | **Auto Ventilation** | Exhaust fan switched on through a 5V relay |
| 🦾 | **Servo Action** | SG90 moves to a leak position (close a valve or open a vent) |
| 🎛️ | **Adjustable Contrast** | Potentiometer sets the LCD contrast |

---

## 🧰 Components

| No. | Component | Qty |
|:-:|---|:-:|
| 1 | Arduino Uno R3 | 1 |
| 2 | 16x2 LCD Display | 1 |
| 3 | DC Cooling Fan | 1 |
| 4 | SG90 Servo Motor | 1 |
| 5 | LPG Gas Sensor (MQ-series) | 1 |
| 6 | 5V Single Channel Relay Module | 1 |
| 7 | Buzzer (active) | 1 |
| 8 | Potentiometer Module | 1 |
| 9 | Perfboard | 1 |
| 10 | Green LED | 2 |
| 11 | Red LED | 1 |

> 💡 **Also needed:** 220 Ω resistors (LEDs and LCD backlight), jumper wires, and a fan power supply that matches the fan's voltage.

---

## 🔄 How It Works

```mermaid
flowchart TD
    A([⚡ Power On]) --> B[⏳ Sensor Warm-up]
    B --> C[📊 Read Gas Level]
    C --> D{Level ≥ ON limit?}
    D -- No --> E[✅ SAFE<br/>Green LEDs ON]
    D -- Yes --> F[🚨 LEAK<br/>Red LED + Buzzer<br/>Fan ON + Servo moves]
    E --> C
    F --> G{Level < OFF limit?}
    G -- No --> F
    G -- Yes --> E
```

### System States

| State | 🟢 Green LEDs | 🔴 Red LED | 🔔 Buzzer | 🌀 Fan | 🦾 Servo | 📟 LCD |
|---|:-:|:-:|:-:|:-:|:-:|---|
| **Safe** | ON | OFF | OFF | OFF | 0° | `Status: SAFE` |
| **Leak** | OFF | Blinking | Beeping | ON | 90° | `!! GAS LEAK !!` |

The alarm starts when the reading reaches `GAS_ON_LEVEL` and clears only after it drops below `GAS_OFF_LEVEL`.

---

## 🔌 Circuit Connections

### Pin Map

| Component | Pin | Arduino / Connection |
|---|---|---|
| 🧪 MQ Gas Sensor | AO | **A0** |
| 🧪 MQ Gas Sensor | VCC / GND | 5V / GND |
| 📟 LCD | RS | **D12** |
| 📟 LCD | E | **D11** |
| 📟 LCD | D4, D5, D6, D7 | **D5, D4, D3, D2** |
| 📟 LCD | VSS, RW, K | GND |
| 📟 LCD | VDD | 5V |
| 📟 LCD | A (backlight) | 5V through 220 Ω |
| 📟 LCD | V0 (contrast) | Potentiometer output |
| 🎛️ Potentiometer | VCC / GND | 5V / GND |
| 🟢 Green LED 1 | + leg | **D6** through 220 Ω |
| 🟢 Green LED 2 | + leg | **D10** through 220
---
![Alt text description](https://github.com/dharunpk-25/gas-sensor-system/blob/7b531c991e7b4a5e6abf1a0db9907b1b52786b06/WhatsApp%20Image%202026-12-09%20at%206.44.26%20PM.jpeg)
