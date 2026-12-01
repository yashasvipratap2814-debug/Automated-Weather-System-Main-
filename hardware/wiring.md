# Wiring Guide — Automated Weather System

Is guide mein **Automated Weather System** ke sabhi sensors, display, RTC module aur SD card reader ko **Arduino Uno** ke saath connect karne ka complete pinout diya gaya hai. System mein **I2C**, **SPI**, aur **Analog** interfaces ka use kiya gaya hai, aur 3.3V modules ko safe rakhne ke liye **Bi-Directional Logic Level Converter** lagaya gaya hai.

---

## Complete Pinout Table

| Component | Module Pin | Arduino Uno / Converter Pin | Interface / Notes |
| :--- | :--- | :--- | :--- |
| **AHT20 + BMP280** | `VCC` / `VIN` | `5V` or `3.3V` | Check module onboard regulator rating |
| **AHT20 + BMP280** | `GND` | `GND` | Common ground |
| **AHT20 + BMP280** | `SDA` | `A4` (via Level Shifter `LV1`) | Shared I2C data line |
| **AHT20 + BMP280** | `SCL` | `A5` (via Level Shifter `LV2`) | Shared I2C clock line |
| **DS3231 RTC** | `VCC` / `GND` | `5V` / `GND` | Insert CR2032 cell for time backup |
| **DS3231 RTC** | `SDA` / `SCL` | `A4` / `A5` | Shared I2C bus |
| **0.96" OLED Display** | `VCC` / `GND` | `5V` or `3.3V` / `GND` | Check module voltage label |
| **0.96" OLED Display** | `SDA` / `SCL` | `A4` / `A5` | Shared I2C bus |
| **CJMCU TEMT6000** | `VCC` / `GND` | `5V` or `3.3V` / `GND` | Ambient light sensor power |
| **CJMCU TEMT6000** | `SIG` / `OUT` | `A0` | Analog light intensity input |
| **MicroSD Card Module** | `VCC` / `GND` | `5V` / `GND` | Use `3.3V` if module has no regulator |
| **MicroSD Card Module** | `CS` | `D10` (via Level Shifter `LV3`) | SPI Chip Select |
| **MicroSD Card Module** | `MOSI` | `D11` (via Level Shifter `LV4`) | SPI Master Out Slave In |
| **MicroSD Card Module** | `MISO` | `D12` (direct or Level Shifter) | SPI Master In Slave Out |
| **MicroSD Card Module** | `SCK` | `D13` (via Level Shifter) | SPI Serial Clock |
| **SmartElex Level Converter** | `HV` / `GND` | `5V` / `GND` | High-voltage side (Arduino Uno) |
| **SmartElex Level Converter** | `LV` / `GND` | `3.3V` / `GND` | Low-voltage side (3.3V sensors/SD) |

---

## I2C Device Addresses (Reference)

Kyunki **AHT20**, **BMP280**, **DS3231**, aur **OLED** ek hi I2C bus (`A4` aur `A5`) share karte hain, har device ka address alag hona zaroori hai:

* **AHT20 (Temp & Humidity):** `0x38`
* **BMP280 (Pressure):** `0x76` ya `0x77`
* **DS3231 (RTC):** `0x68`
* **0.96" OLED (SSD1306):** `0x3C` ya `0x3D`

---

## Important Wiring Precautions

1. **Common Ground:** Arduino Uno, Logic Level Converter, aur sabhi modules ka `GND` ek saath connected hona chahiye, warna I2C aur SPI data corrupt ho sakta hai.
2. **Voltage Check:** Agar aapka MicroSD module ya AHT20+BMP280 pure `3.3V` logic par kaam karta hai, toh `SDA`, `SCL`, `CS`, `MOSI`, aur `SCK` ko bina Logic Level Converter ke seedha `5V` Arduino pins par na lagayein.
3. **Pull-up Resistors:** Zyadatar I2C modules mein inbuilt pull-up resistors hote hain. Agar 4 I2C devices ek saath lagane par signal weak ho, toh `SDA` aur `SCL` par `4.7kΩ` external pull-up resistors add karein.
4. **SD Card Formatting:** Logging shuru karne se pehle MicroSD card ko **FAT32** format mein format zaroor karein.
