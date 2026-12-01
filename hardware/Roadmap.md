# Roadmap — Automated Weather System

Is roadmap mein **Automated Weather System** ko ek basic prototype se ek reliable, long-term weather monitoring setup mein badalne ka step-by-step plan diya gaya hai. Har phase ko tabhi agle step par le jaana chahiye jab pichla hardware/software part cleanly kaam kar raha ho.

---

## Project Phases

| Phase | Focus Area | Key Milestones | Status |
| :--- | :--- | :--- | :---: |
| **Phase 1** | **Documentation & Wiring Prep** | Complete `README.md`, `wiring.md`, and `BOM.md`; verify 3.3V/5V logic level shifting plan | In Progress |
| **Phase 2** | **Bus & Sensor Bring-Up** | Scan I2C addresses (`0x38`, `0x76`/`0x77`, `0x68`, `0x3C`/`0x3D`); test AHT20+BMP280, DS3231, and TEMT6000 individually | Planned |
| **Phase 3** | **OLED Display & SD Logging** | Show live readings & timestamp on 0.96" OLED; log structured CSV data to FAT32 MicroSD card | Planned |
| **Phase 4** | **Complete `.ino` Firmware** | Combine all modules into non-blocking loop code with error handling and serial debugging | Planned |
| **Phase 5** | **Enclosure & Calibration** | Calibrate light/pressure readings; house electronics in a vented, weather-safe enclosure | Planned |
| **Phase 6** | **Future Upgrades** | Add wireless telemetry (Wi-Fi/LoRa), solar power management, or data visualization dashboard | Future |

---

## Detailed Execution Plan

* **Phase 1 — Foundation:** Sare pin connections aur voltage requirements confirm karein taaki kisi sensor ya SD module ko `5V` se nuksan na pahunche.
* **Phase 2 — Individual Testing:** Ek baar mein saare sensors jodne ke bajaye pehle har module ko alag test karein, phir shared I2C (`A4`/`A5`) aur SPI (`D10`–`D13`) lines par integrate karein.
* **Phase 3 — Data Pipeline:** DS3231 se real time lekar har reading ke saath timestamp save karein aur OLED par clear format mein display karein.
* **Phase 4 — Stability & Logging:** SD card write errors ko handle karein (jaise card missing ya write fail hone par warning) aur regular intervals par data append karein.

---

## Future Ideas & Notes

1. **CSV Format Logging:** SD card par `.csv` file (`timestamp,temp_c,humidity,pressure_hpa,light_raw`) mein data save karne se baad mein Excel ya Python mein graph banana aasan rehta hai.
2. **Power & Weather Safety:** Outdoor deployment ke liye cables ko moisture aur direct sunlight se bachayein, aur power supply ko steady rakhein taaki SD write ke waqt voltage drop na ho.
3. **Modular Code Structure:** Firmware ko alag-alag functions (sensors, RTC, OLED, SD logger) mein banayein taaki future mein naye sensors jodne mein aasani ho.
