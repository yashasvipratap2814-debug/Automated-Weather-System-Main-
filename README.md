# Automated-Weather-System-Main-
# Automated Weather System & Environmental Data Logger

A complete, standalone **Automated Weather System** built around the **Arduino Uno**. This system continuously monitors key environmental parameters—temperature, relative humidity, barometric pressure, and ambient light intensity—displays real-time telemetry on a local **0.96" OLED screen**, applies accurate timestamps using a **DS3231 Real-Time Clock (RTC)**, and logs structured datasets onto a **MicroSD card** for long-term offline analysis.

---

## Project Overview

Designed for reliability and continuous standalone operation, this weather monitoring station combines precision digital sensors with safe voltage-level translation. Because several modern sensors and storage modules operate at 3.3V logic while the Arduino Uno runs at 5V logic, the system integrates a **SmartElex Bi-Directional Logic Level Converter** to protect sensitive components and ensure stable I2C/SPI communication.

Whether deployed indoors, in a greenhouse, or inside a weatherproof outdoor enclosure, the system acts as a self-contained micro-climate data logger without requiring a constant Wi-Fi or PC connection.

---

## Key Features

* **Multi-Parameter Sensing:** Simultaneously tracks ambient temperature, relative humidity, atmospheric pressure, and light intensity.
* **Live Local Telemetry:** Renders clean, real-time sensor readings and system status directly on a compact 0.96" OLED display.
* **Precision Timestamping:** Uses a battery-backed DS3231 RTC module to maintain accurate date and time logs even across power cycles.
* **Automated SD Card Logging:** Saves sensor readings in a structured format (e.g., CSV) onto a MicroSD card for easy export to Excel, Python, or MATLAB.
* **Hardware-Safe Voltage Shifting:** Protects 3.3V peripherals from 5V Arduino logic signals using a bi-directional logic level converter.
* **Modular Architecture:** Built with off-the-shelf modules for easy assembly, debugging, and future sensor expansion.

---

## Hardware Components

| Component | Role in System | Interface / Signal Type |
| :--- | :--- | :--- |
| **Arduino Uno** | Main microcontroller handling sensor polling, display rendering, and SD logging | 5V Logic (I2C, SPI, Analog) |
| **AHT20 + BMP280 Module** | Dual-sensor board measuring temperature, humidity (AHT20), and barometric pressure (BMP280) | I2C |
| **CJMCU TEMT6000** | Ambient light sensor outputting voltage proportional to visible light intensity | Analog |
| **DS3231 RTC Module** | High-precision Real-Time Clock for accurate timestamps | I2C |
| **0.96" OLED Display** | Low-power screen for real-time on-device data visualization | I2C / SPI |
| **MicroSD Card Reader Module** | Non-volatile storage interface for logging historical weather records | SPI |
| **SmartElex Bi-Directional Logic Level Converter** | Safely steps signals between 5V (Arduino Uno) and 3.3V (sensors/peripherals) | 5V ↔ 3.3V Bi-directional |

---

## How It Works

1. **Initialization:** On startup, the Arduino Uno initializes the I2C and SPI buses, verifies communication with the AHT20, BMP280, DS3231, OLED display, and MicroSD card, and creates/opens the log file.
2. **Data Acquisition:** At regular intervals, the microcontroller polls:
   * **AHT20** for ambient temperature (°C) and relative humidity (%).
   * **BMP280** for atmospheric pressure (hPa / Pa) and secondary temperature reference.
   * **TEMT6000** via an analog input pin for ambient light levels (lux / raw analog value).
   * **DS3231** for the exact current date and time (`YYYY-MM-DD HH:MM:SS`).
3. **Level Translation:** Signals passing between the 5V Arduino Uno and 3.3V devices pass through the SmartElex Bi-Directional Logic Level Converter to prevent over-voltage damage and ensure clean data waveforms.
4. **Display & Storage:** The formatted values are refreshed on the 0.96" OLED screen and appended as a new row in the MicroSD card log file.

---

## Sample Logged Data Format (`weather_log.csv`)

```csv
Date,Time,Temp_C,Humidity_Pct,Pressure_hPa,Ambient_Light
2026-12-01,14:30:00,28.4,54.2,1012.8,645
2026-12-01,14:35:00,28.5,54.0,1012.7,650
2026-12-01,14:40:00,28.3,54.5,1012.6,610
