# MessyWire

An ESP32-S3 file viewer and media hub featuring an on-device ST7789 TFT display, capacitive touch controls, RFID access gating, and a browser-based dashboard for managing and viewing SD card files (videos, audio, pictures, and text documents) alongside live screen sharing and voice recording.

---

## Hardware Requirements

| Component | Specification / Notes |
|---|---|
| **Microcontroller** | ESP32-S3 dev board (PSRAM enabled recommended) |
| **TFT Display** | ST7789 240×320 SPI display |
| **OLED Display** | SSD1306 128×64 I2C display (`0x3C`) |
| **RFID Reader** | MFRC522 + RC522-compatible RFID card/tag |
| **Storage** | microSD card module + FAT32 microSD card (Class 10+) |
| **Audio Output** | I2S amplifier (e.g., MAX98357A) + 4–8 Ω speaker |
| **Audio Input** | I2S microphone (e.g., INMP441) |
| **Controls** | 6× capacitive touch pads |
| **Power Supply** | Dedicated 5 V / 2 A+ external power supply |

---

## Pinout

### Shared SPI Bus — TFT & RFID (`SPI`)
| Signal | GPIO |
|---|---|
| `SCLK` | 12 |
| `MISO` | 13 |
| `MOSI` | 11 |
| `TFT_CS` | 10 |
| `TFT_DC` | 9 |
| `TFT_RST` | 14 |
| `TFT_BL` | 15 |
| `RFID_CS` | 8 |
| `RFID_RST` | 21 |

### Independent SPI Bus — microSD (`HSPI`)
| Signal | GPIO |
|---|---|
| `SD_CS` | 38 |
| `SD_SCLK` | 39 |
| `SD_MISO` | 42 |
| `SD_MOSI` | 47 |

### I2C — OLED
| Signal | GPIO |
|---|---|
| `SDA` | 40 |
| `SCL` | 41 |

### I2S — Speaker (TX) & Microphone (RX)
| Signal | GPIO |
|---|---|
| `WS / LRC` | 16 |
| `BCLK / SCK` | 17 |
| `SPK_DIN` | 18 |
| `MIC_SD` | 45 |

### Capacitive Touch Pads
| Pad | GPIO |
|---|---|
| `UP` | 7 |
| `DOWN` | 1 |
| `OPEN` | 5 |
| `STOP` | 6 |
| `LOGS` | 4 |
| `SETTINGS` | 2 |

---

## Setup Instructions

### 1. Required Arduino Libraries
Install the **ESP32** board package in Arduino IDE (with **PSRAM enabled** for your ESP32-S3 board), then install the following libraries via Library Manager:
* `Adafruit GFX Library`
* `Adafruit ST7789`
* `Adafruit SSD1306`
* `MFRC522`
* `TJpg_Decoder`
* `PNGdec`

### 2. Configure Credentials & RFID UID
Open `MessyWire.ino` and update the default definitions at the top of the file before flashing:

```cpp
#define DEF_WIFI_SSID  "YOUR_WIFI_SSID"
#define DEF_WIFI_PASS  "YOUR_WIFI_PASSWORD"
#define DEF_AP_SSID    "MessyWire-Setup"
#define DEF_AP_PASS    "12345678"
#define DEF_AUTH_UID   "YOUR_CARD_UID"
#define DEF_TZ_OFFSET  19800
