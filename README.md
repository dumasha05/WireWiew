<div align="center">

# ⚡ WireView
### ESP32-S3 File Viewer, Media Deck & Hardware Hub

Browse and view SD card files (videos, audio, pictures, and `.txt` documents), mirror your screen, and record voice notes—secured by an RFID physical key and controlled via capacitive touch or a web dashboard.

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-Arduino-00979D?style=flat-square)
![License](https://img.shields.io/badge/License-Copyright%20Reserved-lightgrey?style=flat-square)

</div>

---

## 🛠️ Hardware Requirements

| Component | Details |
| :--- | :--- |
| 🟦 **Microcontroller** | ESP32-S3 dev board (**PSRAM enabled**) |
| 🖥️ **TFT Display** | ST7789 240×320 SPI color display |
| 📟 **OLED Display** | SSD1306 128×64 I2C status display (`0x3C`) |
| 🪪 **RFID Reader** | MFRC522 + RC522-compatible card or tag |
| 💾 **Storage** | microSD card module + FAT32 microSD card (Class 10+) |
| 🔊 **Audio Output** | I2S amplifier (e.g., MAX98357A) + 4–8 Ω speaker |
| 🎙️ **Audio Input** | I2S microphone (e.g., INMP441) |
| 👆 **Controls** | 6× conductives |
| 🔌 **Power Supply** | Dedicated 5 V / 2 A+ external supply |

---

## 📌 GPIO Pinout

### 🔵 Shared SPI Bus — TFT & RFID (SPI)
| Signal | GPIO | Signal | GPIO |
| :--- | :---: | :--- | :---: |
| `SCLK` | `12` | `TFT_RST` | `14` |
| `MISO` | `13` | `TFT_BL` | `15` |
| `MOSI` | `11` | `RFID_CS` | `8` |
| `TFT_CS` | `10` | `RFID_RST` | `21` |
| `TFT_DC` | `9` | — | — |

### 🟢 Independent SPI Bus — microSD (HSPI)
| `SD_CS` | `SD_SCLK` | `SD_MISO` | `SD_MOSI` |
| :---: | :---: | :---: | :---: |
| `38` | `39` | `42` | `47` |

### 🟡 I2C (OLED) & I2S (Speaker / Mic)
| Bus | Signal | GPIO |
| :--- | :--- | :---: |
| **I2C** | `OLED_SDA` / `OLED_SCL` | `40` / `41` |
| **I2S** | `WS (LRC)` / `BCLK (SCK)` | `16` / `17` |
| **I2S** | `SPK_DIN (TX)` / `MIC_SD (RX)` | `18` / `45` |

### 🟣 Capacitive Touch Pads
| `UP` | `DOWN` | `OPEN` | `STOP` | `LOGS` | `SETTINGS` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `7` | `1` | `5` | `6` | `4` | `2` |

---

## 📂 Project Structure

```text
MessyWire/
├── MessyWire.ino           # Main sketch entry point & configuration
├── Audio_Engine.ino        # I2S audio playback & INMP441 WAV recording
├── Buffers_Log_Health.ino  # Memory buffers, system health & logging
├── Display_Video.ino       # ST7789 TFT & SSD1306 OLED UI/video rendering
├── Input_RFID_Touch.ino    # MFRC522 authentication & capacitive touch handlers
├── Network_Web.ino         # Wi-Fi, SoftAP & HTTP server endpoints
├── Storage_Files.ino       # HSPI microSD file management
└── Web_Dashboard.ino       # Embedded web interface & screen-share streaming
```

---

## 🚀 Setup Instructions

### 1️⃣ Install Required Libraries
Select your **ESP32-S3** board in Arduino IDE with **PSRAM enabled**, then install the following libraries via the Library Manager:
* `Adafruit GFX Library`
* `Adafruit ST7789`
* `Adafruit SSD1306`
* `MFRC522`
* `TJpg_Decoder`
* `PNGdec`

### 2️⃣ Configure Credentials & RFID UID
Open `MessyWire.ino` and configure your network defaults and card UID before flashing:

```cpp
#define DEF_WIFI_SSID  "YOUR_WIFI_SSID"
#define DEF_WIFI_PASS  "YOUR_WIFI_PASSWORD"
#define DEF_AP_SSID    "MessyWire-Setup"
#define DEF_AP_PASS    "12345678"
#define DEF_AUTH_UID   "YOUR_CARD_UID"
#define DEF_TZ_OFFSET  19800
```

> **Finding Your Card UID:**
> 1. Flash the firmware to your ESP32-S3.
> 2. Open the **Serial Monitor** at `115200` baud.
> 3. Tap your RFID card on the reader and copy the logged hex UID (e.g., `B2CFD600`).
> 4. Paste the UID into `DEF_AUTH_UID` and re-flash.

### 3️⃣ Add System Sounds to SD Card Root
1. Format your microSD card as **FAT32**.
2. Open the `SYS_Sound` folder bundled in this repository.
3. Copy all Windows 7 `.wav` files directly into the root directory (`/`) of your SD card.

### 4️⃣ Flash & First Startup
1. Keep all `.ino` files together in the same sketch folder and upload to your ESP32-S3.
2. Power the device using a dedicated **5 V / 2 A+** supply with a common ground across all modules.
3. Read the IP address shown on the OLED display (or connect to `MessyWire-Setup` at `192.168.4.1`) and open it in your browser.
4. Tap your authorized RFID card on the reader to unlock the dashboard *(each browser tab requires a card tap)*.

---

## 📱 Using the Dashboard & Controls

### 📁 File Management
* **Upload:** Open **Video**, **Audio**, or **Pictures**, select a file, and click the convert & upload button to save it to the SD card.
* **View & Play:** Browse **Video**, **Audio**, **Pictures**, and **Text Files**, then click **Open / View** to play media or preview `.txt` documents.
* **Rename:** Click **Rename** on any file row and enter a new name *(the original extension is preserved automatically if omitted)*.
* **Delete:** Click **Delete** on a file row and confirm removal *(protected system files cannot be deleted)*.

### 🎙️ Voice Recording & 🖥️ Screen Share
* **Voice Recording:** Open **Voice Rec**, click **Start Recording** to capture audio from the INMP441 mic, and click **Stop & Save** (or touch `STOP`) to save the `.wav` file.
* **Screen Share:** Open **Screen Share**, click **Start Screen Share**, choose a screen, window, or browser tab to stream to the TFT, and click **Stop** when finished.

### 🎨 System Settings & Device Controls
* **Change Theme:** Open **System Settings**, pick a **TFT Theme**, and click **Save Settings** *(or cycle themes directly on the device using the `SETTINGS` touch pad)*.
* **Change RFID Card (UI):** Navigate to **System Settings → Edit Login Card**, click **Start Card Change**, scan the original card followed by the new card on the reader, and click **Save New Card**.
* **Maintenance:** In **System Settings**, click **Clear Log** to wipe activity logs, **Clear SD Card (Needs Card)** and tap your card to remove user files, or click **Reboot** to restart the ESP32-S3.

---

<div align="center">

*Copyright reserved. Not liable for damages; no penalty to the author.*  
Made by **Dmasha05** ([dumasha05.page.gd](https://dumasha05.page.gd))

</div>
