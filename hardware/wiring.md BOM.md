# Wiring Guide — Automated Weather System

| Component | Module Pin | Arduino Uno / Converter Pin | Notes |
| :--- | :--- | :--- | :--- |
| **AHT20 + BMP280** | `VCC` / `VIN` | `5V` or `3.3V` | Check module voltage rating |
| **AHT20 + BMP280** | `GND` | `GND` | Common ground |
| **AHT20 + BMP280** | `SDA` | `A4` (or Level Shifter) | Shared I2C data line |
| **AHT20 + BMP280** | `SCL` | `A5` (or Level Shifter) | Shared I2C clock line |
| **DS3231 RTC** | `VCC` / `GND` / `SDA` / `SCL` | `5V` / `GND` / `A4` / `A5` | Shared I2C bus + CR2032 backup |
| **0.96" OLED** | `VCC` / `GND` / `SDA` / `SCL` | `5V` or `3.3V` / `GND` / `A4` / `A5` | Shared I2C bus |
| **CJMCU TEMT6000** | `VCC` / `GND` / `SIG` | `5V` or `3.3V` / `GND` / `A0` | Analog light sensor output |
| **MicroSD Module** | `VCC` / `GND` | `5V` (regulated) or `3.3V` / `GND` | Check module markings |
| **MicroSD Module** | `CS` / `SCK` / `MOSI` / `MISO` | `D10` / `D13` / `D11` / `D12` | Hardware SPI pins |
| **Logic Level Converter** | `HV` / `LV` / `GND` | `5V` / `3.3V` / `GND` | 5V ↔ 3.3V bi-directional shifting |

# Bill of Materials (BOM) — Automated Weather System

| # | Component | Qty | Interface / Spec | Purpose |
| :---: | :--- | :---: | :--- | :--- |
| 1 | Arduino Uno | 1 | 5V Logic, I2C / SPI / Analog | Main microcontroller |
| 2 | AHT20 + BMP280 Module | 1 | I2C | Temperature, humidity & pressure sensing |
| 3 | 0.96" OLED Display | 1 | I2C / SPI | Live local weather display |
| 4 | DS3231 RTC Module | 1 | I2C + CR2032 battery | Date & time stamping |
| 5 | CJMCU TEMT6000 Sensor | 1 | Analog | Ambient light intensity measurement |
| 6 | SmartElex Logic Level Converter | 1 | 5V ↔ 3.3V Bi-directional | Safe voltage level shifting |
| 7 | MicroSD Card Reader Module | 1 | SPI | Data logging to SD card |
| 8 | MicroSD Card & Jumper Wires | 1 set | FAT32 / M-M, M-F, F-F | Storage & wiring connections |
