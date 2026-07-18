# 📟 Token Display System for Counselling Cell

![Arduino](https://img.shields.io/badge/Arduino-Mega_2560-blue)
![Language](https://img.shields.io/badge/Language-C++-orange)
![Platform](https://img.shields.io/badge/Platform-Arduino_IDE-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

A real-time multi-user Token Display System developed using **Arduino Mega 2560**, **4×4 Matrix Keypads**, **I2C LCD Displays**, and a **P10 LED Matrix**.

The system enables multiple receptionists to generate and manage queue tokens simultaneously while displaying them on a centralized LED display for visitors.

---

# Features

- Multi-user Token Entry
- Four Independent Reception Units
- Real-time LCD Feedback
- Centralized P10 LED Display
- Modular Design
- Easy to Expand
- Low Cost
- Open Source

---

# Hardware Used

| Component | Quantity |
|------------|----------|
| Arduino Mega 2560 | 1 |
| 4×4 Matrix Keypad | 4 |
| 16×2 I2C LCD | 4 |
| P10 LED Matrix | 3 |
| 5V 10A Power Supply | 1 |
| Jumper Wires | Multiple |

---

# Software Used

- Arduino IDE
- Keypad Library
- LiquidCrystal_I2C
- Wire Library
- SPI Library
- MD_MAX72XX
- MD_Parola

---

# Project Architecture

![Architecture](Images/system-block-diagram.png)

---

# Complete Circuit Diagram

![Circuit](Images/complete-circuit-diagram.png)

---

# LCD Connections

![LCD](Images/i2c-lcd-connections.png)

---

# P10 Wiring

![P10](Images/p10-led-wiring.png)

---

# Final Hardware

![Hardware](Images/hardware-setup.png)

---

# Working

1. Receptionist enters Token
2. LCD displays Token
3. Token is confirmed
4. Arduino stores Token
5. P10 LED displays all active Tokens

---

# Folder Structure

```text
Arduino_Code/
Documentation/
Images/
README.md
LICENSE
```

---

# Contributors

- Stuti Pandey
- Tanushka Mishra


---

# Future Improvements

- WiFi-based Token System
- ESP32 Integration
- Mobile Application
- Voice Announcement
- Cloud Database
- Token History
- Web Dashboard
- QR-based Queue Management

---

# License

MIT License
