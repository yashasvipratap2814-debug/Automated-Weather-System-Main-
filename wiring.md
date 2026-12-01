Neeche aapke **Automated Weather System** ke poore wiring connections aur hardware details ko clean **table format** mein diya gaya hai. Aap isse apne `wiring.md` ya `README.md` mein directly copy-paste kar sakte hain.

### 1. Complete Wiring Table (Component-wise)

| Sr. No. | Component / Module | Module Pin | Arduino Uno / Converter Pin | Connection Type | Notes |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **AHT20 + BMP280** | `VCC` / `VIN` | `5V` or `3.3V` | Power | Module voltage rating check karein |
| **2** | **AHT20 + BMP280** | `GND` | `GND` | Ground | Common ground |
| **3** | **AHT20 + BMP280** | `SDA` | `A4` (ya Level Converter `LV1`→`HV1`) | I2C Data | 3.3V-only board ho toh level shifter use karein |
| **4** | **AHT20 + BMP280** | `SCL` | `A5` (ya Level Converter `LV2`→`HV2`) | I2C Clock | 3.3V-only board ho toh level shifter use karein |
| **5** | **DS3231 RTC** | `VCC` | `5V` (ya module spec ke hisaab se) | Power | CR2032 battery backup ke saath |
| **6** | **DS3231 RTC** | `GND` | `GND` | Ground | Common ground |
| **7** | **DS3231 RTC** | `SDA` | `A4` (Shared I2C SDA) | I2C Data | AHT20/BMP280/OLED ke saath parallel |
| **8** | **DS3231 RTC** | `SCL` | `A5` (Shared I2C SCL) | I2C Clock | AHT20/BMP280/OLED ke saath parallel |
| **9** | **0.96" OLED (I2C)** | `VCC` / `VDD` | `5V` or `3.3V` | Power | Module spec ke hisaab se |
| **10** | **0.96" OLED (I2C)** | `GND` | `GND` | Ground | Common ground |
| **11** | **0.96" OLED (I2C)** | `SDA` | `A4` (Shared I2C SDA) | I2C Data | Typical address: `0x3C` ya `0x3D` |
| **12** | **0.96" OLED (I2C)** | `SCL` | `A5` (Shared I2C SCL) | I2C Clock | Shared I2C clock line |
| **13** | **CJMCU TEMT6000** | `VCC` | `5V` or `3.3V` | Power | Light sensor supply |
| **14** | **CJMCU TEMT6000** | `GND` | `GND` | Ground | Common ground |
| **15** | **CJMCU TEMT6000** | `SIG` / `OUT` | `A0` | Analog | Ambient light analog reading |
| **16** | **MicroSD Module** | `VCC` | `5V` (regulated) ya `3.3V` | Power | Module markings check karein |
| **17** | **MicroSD Module** | `GND` | `GND` | Ground | Common ground |
| **18** | **MicroSD Module** | `CS` | `D10` | SPI Chip Select | SD card select pin |
| **19** | **MicroSD Module** | `SCK` | `D13` | SPI Clock | Hardware SPI clock |
| **20** | **MicroSD Module** | `MOSI` | `D11` | SPI Data Out | Arduino se SD card ko data |
| **21** | **MicroSD Module** | `MISO` | `D12` | SPI Data In | SD card se Arduino ko data |

---

### 2. SmartElex Bi-Directional Logic Level Converter Table

| Converter Pin | Connected To | Purpose |
| :--- | :--- | :--- |
| **HV** | Arduino Uno `5V` | 5V high-voltage reference side |
| **LV** | Arduino Uno `3.3V` | 3.3V low-voltage reference side |
| **GND (HV side)** | Arduino Uno `GND` | Common ground |
| **GND (LV side)** | Arduino Uno `GND` | Common ground |
| **HV1 ↔ LV1** | `5V` Signal ↔ `3.3V` Signal (Ch 1) | Bi-directional voltage shifting (e.g. `SDA` / signal) |
| **HV2 ↔ LV2** | `5V` Signal ↔ `3.3V` Signal (Ch 2) | Bi-directional voltage shifting (e.g. `SCL` / signal) |

---

### 3. Arduino Uno Pin-wise Quick Reference Table

| Arduino Uno Pin | Assigned Role | Connected Devices |
| :--- | :--- | :--- |
| **5V** | 5V Power Supply | Level Converter `HV`, compatible modules |
| **3.3V** | 3.3V Reference | Level Converter `LV`, 3.3V devices |
| **GND** | Common Ground | All modules & Level Converter |
| **A0** | Analog Input | CJMCU TEMT6000 (`SIG`) |
| **A4 (SDA)** | I2C Data Bus | AHT20 + BMP280, DS3231, 0.96" OLED |
| **A5 (SCL)** | I2C Clock Bus | AHT20 + BMP280, DS3231, 0.96" OLED |
| **D10 (SS)** | SPI Chip Select | MicroSD Card Reader (`CS`) |
| **D11 (MOSI)** | SPI MOSI | MicroSD Card Reader (`MOSI`) |
| **D12 (MISO)** | SPI MISO | MicroSD Card Reader (`MISO`) |
| **D13 (SCK)** | SPI SCK | MicroSD Card Reader (`SCK`) |
