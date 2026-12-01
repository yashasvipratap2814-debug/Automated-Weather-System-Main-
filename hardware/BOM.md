# Bill of Materials (BOM) — Automated Weather System

Is document mein **Automated Weather System** banane ke liye zaroori sabhi hardware components, modules, aur accessories ki list di gayi hai. Yeh system temperature, humidity, barometric pressure, ambient light aur time stamp collect karke **0.96" OLED** par live dikhata hai aur **MicroSD card** par log karta hai.

---

## Components List

| # | Component | Qty | Interface / Spec | Purpose |
| :---: | :--- | :---: | :--- | :--- |
| 1 | Arduino Uno | 1 | 5V Logic, I2C / SPI / Analog | Main microcontroller |
| 2 | AHT20 + BMP280 Sensor Module | 1 | I2C | Temperature, humidity & barometric pressure sensing |
| 3 | 0.96" OLED Display | 1 | I2C / SPI | Live local weather & status display |
| 4 | DS3231 RTC Module | 1 | I2C + CR2032 battery backup | Accurate date & time stamping |
| 5 | CJMCU TEMT6000 Light Sensor | 1 | Analog (`A0`) | Ambient light intensity measurement |
| 6 | SmartElex Logic Level Converter | 1 | 5V ↔ 3.3V Bi-directional | Safe voltage level shifting between 5V & 3.3V |
| 7 | MicroSD Card Reader Module | 1 | SPI (`D10`–`D13`) | Data logging to SD card |
| 8 | MicroSD Card | 1 | FAT32 formatted | Weather data storage |
| 9 | Jumper Wires & Breadboard / Enclosure | 1 set | M-M, M-F, F-F / Weatherproof box | Connections & outdoor/desk setup |

---

## Buying & Sourcing Notes

1. **Module Voltage Variants:** Alag-alag manufacturers ke **AHT20+BMP280**, **OLED**, aur **MicroSD** modules mein onboard voltage regulator ya pull-up resistors alag ho sakte hain—kharidne ya connect karne se pehle pin labels (`VCC` vs `3.3V`/`5V`) zaroor check karein.
2. **RTC Backup Battery:** **DS3231** module ke saath `CR2032` coin cell lene se power off hone par bhi time accurate rehta hai.
3. **Outdoor Use ke Liye:** Agar aap is weather system ko bahar (outdoor) lagane wale hain, toh sensors ko direct barish aur tezz dhoop se bachane ke liye vented/weatherproof enclosure aur solar/regulated power supply ka plan rakhein.
