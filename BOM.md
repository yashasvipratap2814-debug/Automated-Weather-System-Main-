# Bill of Materials (BOM) — Automated Weather System

This Bill of Materials lists all primary hardware modules and supporting components required to build, wire, and operate the **Automated Weather System** on an **Arduino Uno**.

---

## Core Hardware Modules

| # | Component Name | Qty | Interface / Voltage | Role in System |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **Arduino Uno** | 1 | ATmega328P (5V Logic) | Main microcontroller for sensor polling, display updates, and SD logging |
| 2 | **AHT20 + BMP280 Sensor Module** | 1 | I2C (`SDA`, `SCL`) | Measures ambient temperature, relative humidity, and barometric pressure |
| 3 | **0.96" OLED Display** | 1 | I2C / SPI | Shows real-time weather readings and logger status locally |
| 4 | **DS3231 RTC Module** | 1 | I2C (`SDA`, `SCL`) | Provides accurate real-time date and time stamps |
| 5 | **CJMCU TEMT6000 Ambient Light Sensor** | 1 | Analog (`SIG` / `OUT`) | Measures ambient light intensity |
| 6 | **SmartElex Bi-Directional Logic Level Converter** | 1 | 5V ↔ 3.3V Channels | Safely shifts logic signals between 5V and 3.3V devices |
| 7 | **MicroSD Card Reader Module** | 1 | SPI (`CS`, `SCK`, `MOSI`, `MISO`) | Writes logged weather records to a MicroSD card |

---

## Supporting Accessories & Consumables

| # | Item Name | Qty | Specification | Purpose |
| :---: | :--- | :---: | :--- | :--- |
| 8 | **MicroSD Card** | 1 | FAT32 formatted (4GB–32GB recommended) | Stores historical CSV/log data files |
| 9 | **CR2032 Coin Cell Battery** | 1 | 3V Lithium coin cell | Maintains DS3231 RTC time during main power loss |
| 10 | **Jumper Wires** | 1 set | Male-to-Male, Male-to-Female, Female-to-Female | Connects modules, level converter, and Arduino Uno |
| 11 | **Breadboard / Perfboard or PCB** | 1 | Solderless breadboard or custom/perf board | Holds circuit connections cleanly during prototyping or assembly |
| 12 | **Power Supply / USB Cable** | 1 | 5V DC supply or USB Type-B cable | Powers the Arduino Uno and connected peripherals |

---

## Assembly Notes

* **Check Module Voltage Ratings:** Verify whether your AHT20 + BMP280 breakout, 0.96" OLED, and MicroSD module support 5V directly or require 3.3V power and logic shifting via the **SmartElex Bi-Directional Logic Level Converter**.
* **SD Card Formatting:** Format the MicroSD card to **FAT32** before inserting it into the MicroSD card reader module.
* **RTC Backup Cell:** Install a fresh **CR2032** battery in the DS3231 holder so timestamps stay accurate across power outages.
