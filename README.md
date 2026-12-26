# Multi-Mode Smart Lock System (ESP32 + Arduino UNO)

A dual-microcontroller smart door lock prototype supporting **Biometric Fingerprint**, **4×4 Keypad PIN**, and **Bluetooth Mobile Control**, enhanced with a **1.3" OLED Status Display** and **Custom I2S MP3 Audio Alerts**.

## Prototype Preview
![Smart Lock Hardware Prototype](images/prototype.jpg)

## Key Features
- **3 Unlock Modes:** R307 Optical Fingerprint Sensor, 4×4 Matrix Keypad (4-digit PIN), and Classic Bluetooth (`Dhruba_SmartLock`)
- **Dual-Controller Architecture:** ESP32 handles keypad input, Bluetooth commands, and non-blocking MP3 audio playback, triggering the Arduino UNO via a 500ms HIGH pulse (`GPIO 14` → `D8`)
- **Real-Time OLED Feedback:** Displays `System Ready!`, `System Locked`, `Scanning...`, `Welcome Dhruba!`, and `Access Denied!` on a 1.3" SH1106 I2C OLED
- **Custom Audio & Security Alerts:** Plays custom MP3 unlock audio and danger warning alarms via an I2S amplifier & speaker, alongside Red/Green LEDs and a buzzer
- **Automated Locking:** Drives a 12V solenoid lock via a 5V Active-LOW relay module (auto-locks after 3 seconds)

## Hardware Components
- **Microcontrollers:** Arduino UNO + ESP32 DevKit
- **Input Modules:** R307 Optical Fingerprint Sensor, 4×4 Membrane Keypad
- **Display & Indicators:** 1.3" I2C OLED Display (SH1106), Green LED, Red LED, Active Buzzer
- **Audio Output:** I2S Audio Amplifier (MAX98357A) + Speaker
- **Lock Mechanism:** 12V Solenoid Lock + 1-Channel 5V Relay Module (Active LOW)
- **Power & Prototyping:** 12V DC Adapter, Breadboards, Jumper Wires

## Pin Connections

### 1. Arduino UNO (Biometric, OLED & Lock Control)
| Component | Pin | Arduino UNO Pin |
| :--- | :--- | :--- |
| R307 Fingerprint Sensor | TX / RX | `D2` / `D3` (SoftwareSerial) |
| 1-Channel Relay (Active LOW) | IN | `D4` |
| Green LED (Access Granted) | Anode (+) | `D5` |
| Red LED (Access Denied) | Anode (+) | `D6` |
| Buzzer | (+) | `D7` |
| ESP32 Unlock Signal | `GPIO 14` | `D8` *(share common GND)* |
| 1.3" OLED Display (SH1106) | SDA / SCL | `A4` / `A5` (I2C `0x3C`) |

### 2. ESP32 (Keypad, Bluetooth & I2S Audio)
| Component | Pin | ESP32 GPIO |
| :--- | :--- | :--- |
| Trigger Output to Uno `D8` | Signal | `GPIO 14` |
| I2S Audio Amp (MAX98357A) | LRC / BCLK / DIN | `GPIO 25` / `GPIO 26` / `GPIO 27` |
| 4×4 Keypad Rows (R1–R4) | Row Pins | `GPIO 32, 33, 19, 18` |
| 4×4 Keypad Columns (C1–C4) | Col Pins | `GPIO 23, 22, 21, 4` |

> **Note:** Connect a **common GND** between the ESP32 and Arduino UNO for reliable signal triggering.

## Controls & Commands
- **Keypad:** Enter the 4-digit PIN (default: `2007` — change `CORRECT_PASS` in code before deployment). Press `*` to clear input or stop audio playback.
- **Bluetooth:** Pair with **`Dhruba_SmartLock`** using any Serial Bluetooth Terminal app and send:
  - `2007` or `UNLOCK` — Unlocks the door & plays access audio
  - `STOP` — Stops currently playing MP3 audio

## Required Libraries
### For Arduino UNO (`arduino_uno/uno_biometric_lock.ino`)
- `Adafruit GFX Library`
- `Adafruit SH110X`
- `Adafruit Fingerprint Sensor Library`
- `Wire` & `SoftwareSerial` *(built-in)*

### For ESP32 (`esp32/esp32_keypad_bt_audio.ino`)
- `Keypad` by Mark Stanley & Alexander Brevig
- `ESP8266Audio` by Earle F. Philhower (`AudioFileSourcePROGMEM`, `AudioGeneratorMP3`, `AudioOutputI2S`)
- `BluetoothSerial` *(built-in with ESP32 Board Package)*

## How to Upload
1. **Arduino UNO:** Enroll your fingerprint using the Adafruit Fingerprint `enroll` example, then open `arduino_uno/uno_biometric_lock.ino`, select **Arduino Uno**, and upload.
2. **ESP32:** Keep `esp32_keypad_bt_audio.ino`, `unlock.h`, and `warning.h` inside the **same folder** (`esp32`), select **ESP32 Dev Module** (use **Huge APP** partition scheme if the MP3 arrays are large), and upload.

## Author
**Dhruba Mondal** — B.Tech ECE Student
