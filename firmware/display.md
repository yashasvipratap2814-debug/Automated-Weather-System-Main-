# Display Guide — Automated Weather System

Is file mein **Automated Weather System** ke **0.96" OLED display** (`SSD1306`) ke layout, show hone wale weather metrics, aur refresh behavior ka documentation diya gaya hai. Iska maqsad bina serial monitor ya PC ke live weather status ko aasani se padhne layak banana hai.

---

## Display Layout & Information

| Screen Section | Data Displayed | Format / Example |
| :--- | :--- | :--- |
| **Top Line (Header)** | Date & Time (DS3231 RTC) | `2026-12-01 19:58` |
| **Middle Section** | Temperature, Humidity & Pressure | `T: 28.4C  H: 62%` / `P: 1011.2 hPa` |
| **Bottom Section** | Ambient Light & System Status | `Light: 540  SD: OK` |

---

## Display Behavior & Notes

1. **Non-Blocking Refresh:** OLED screen ko har few seconds par `millis()` ke hisaab se update karein taaki display clean rahe aur sensor reading ya SD logging mein rukawat na aaye.
2. **Error & Status Indicators:** Agar RTC time set nahi hai, kisi sensor ki reading fail ho rahi hai, ya MicroSD card mount nahi ho pa raha hai, toh status area mein clear warning/status (`NO SD`, `RTC?`, `ERR`) dikhayein.
3. **Screen Burn-In Prevention:** Agar display lambe waqt tak on rehta hai, toh text ko thoda shift karna ya periodic refresh rakhna accha rehta hai—aur zaroorat padne par display sleep/toggle feature bhi add kiya ja sakta hai.
