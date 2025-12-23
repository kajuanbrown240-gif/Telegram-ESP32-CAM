# Telegram-ESP32-CAM

## kajuanbrown240-gif : NOTES FOR CSN150

**Purpose:** 
The purpose of this project is to create a remote-controlled camera system using the ESP32-CAM module that can be controlled via Telegram messaging. This allows users to request photos from the ESP32-CAM remotely using simple Telegram bot commands from anywhere in the world, as long as both the ESP32-CAM and the user's device have internet connectivity. The system implements three main functions: taking photos on command, toggling the flash LED, and providing a user-friendly interface through Telegram commands.

**Equipment Used:**
- ESP32-CAM module (AI-Thinker model with OV2640 camera sensor)
- WiFi router/access point for internet connectivity
- USB-to-Serial adapter or FTDI programmer (for uploading code to ESP32-CAM)
- Computer (Windows/Mac/Linux) for code development and uploading
- Micro USB cable or appropriate programming cable
- Optional: External power supply (5V) if using standalone operation

**Tools used:**
- Arduino IDE (latest version with ESP32 board support package installed)
- Universal Telegram Bot Library by Brian Lough (version compatible with ESP32)
- ArduinoJson library (for parsing Telegram API responses)
- ESP32 Camera library (included with ESP32 board package)
- GitHub (for version control and code management)
- GPT/AI coding assistant (for code development, troubleshooting, and documentation)
- Telegram mobile app or desktop app (for interacting with the bot)

**Steps I Followed:**
1. **Arduino IDE Setup:**
   - Opened Arduino IDE and installed ESP32 board support package through Board Manager
   - Added ESP32 board manager URL: https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   - Selected "AI-Thinker ESP32-CAM" board from Tools > Board menu
   - Enabled PSRAM in Tools menu for better image quality support

2. **Library Installation:**
   - Installed "Universal Telegram Bot" library by Brian Lough from Library Manager
   - Installed "ArduinoJson" library (version 6.x) from Library Manager
   - Verified ESP32 Camera library was included with board package

3. **Telegram Bot Creation:**
   - Installed Telegram app on smartphone or desktop
   - Searched for "@BotFather" in Telegram and started a conversation
   - Used `/newbot` command to create a new bot
   - Followed prompts to name the bot and set username
   - Saved the bot token provided by BotFather (format: numbers:letters)
   - Used "@myidbot" to obtain my personal Telegram chat ID

4. **Code Configuration:**
   - Opened the Arduino sketch based on the Random Nerd Tutorials example
   - Configured WiFi credentials: SSID "A3C55C" and corresponding password
   - Added the Telegram bot token to the BOTtoken variable
   - Added my Telegram chat ID (8464461593) to the CHAT_ID variable
   - Verified camera pin definitions matched AI-Thinker ESP32-CAM board
   - Confirmed flash LED pin (GPIO 4) was correctly defined

5. **Hardware Connection:**
   - Connected ESP32-CAM module to computer using FTDI programmer or USB-to-Serial adapter
   - Verified proper wiring: GND, 5V, RX, TX connections
   - Placed ESP32-CAM in programming mode (held BOOT button during reset if needed)

6. **Code Upload:**
   - Selected correct COM port in Arduino IDE
   - Verified board settings (AI-Thinker ESP32-CAM, correct COM port)
   - Compiled code to check for errors
   - Uploaded code to ESP32-CAM module
   - Monitored Serial Monitor at 115200 baud to verify upload success

7. **Testing and Verification:**
   - Opened Serial Monitor to view ESP32-CAM boot sequence and WiFi connection status
   - Verified WiFi connection was established and IP address was displayed
   - Started conversation with Telegram bot by sending `/start` command
   - Tested `/photo` command to request and receive photos
   - Tested `/flash` command to toggle LED flash on and off
   - Verified unauthorized user protection (tested with different Telegram account)

**Problems / Solutions:**
- **Problem:** Camera initialization failing with error codes during startup
  - **Solution:** Added brown-out detector disable code `WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0)` in setup() to prevent voltage drops from causing resets during camera initialization

- **Problem:** Poor quality images being sent to Telegram
  - **Solution:** Implemented frame disposal strategy - discard first captured frame (often low quality) and use second frame for sending. Also configured JPEG quality to 10 (high quality) when PSRAM is available, and frame size to UXGA for best resolution

- **Problem:** HTTPS connection to Telegram API failing
  - **Solution:** Added root certificate for api.telegram.org using `clientTCP.setCACert(TELEGRAM_CERTIFICATE_ROOT)` to enable secure SSL/TLS connections required by Telegram API

- **Problem:** Memory allocation errors and crashes
  - **Solution:** Configured different frame sizes based on PSRAM availability - UXGA (1600x1200) with PSRAM, SVGA (800x600) without PSRAM. Reduced JPEG quality slightly when PSRAM not available to manage memory constraints

- **Problem:** ESP32-CAM resetting unexpectedly during operation
  - **Solution:** Disabled brown-out detector completely and ensured stable power supply. Also reduced bot request delay to 1 second to prevent message queue overflow

- **Problem:** Telegram bot not responding to commands
  - **Solution:** Verified chat ID was correct using @myidbot, ensured bot was started with /start command first, and checked that bot token was entered correctly without extra spaces

**Final Report:**
This project successfully implements a Telegram-controlled ESP32-CAM system that allows remote photo capture via Telegram messaging. The implementation was completed following the Random Nerd Tutorials guide, with modifications to handle common ESP32-CAM issues such as camera initialization, memory management, and secure HTTPS communication.

The system successfully responds to three Telegram commands:
- `/start` - Displays welcome message with available commands and user's name
- `/photo` - Captures a new photo using the OV2640 camera and sends it via Telegram
- `/flash` - Toggles the LED flash on GPIO 4 on/off for lighting control

Key features implemented include:
- Secure user authentication using Telegram chat ID verification
- High-quality image capture with automatic frame quality optimization
- WiFi connectivity for remote access from anywhere
- Real-time command processing with 1-second polling interval
- Proper camera initialization with AI-Thinker ESP32-CAM pin configuration
- Memory-efficient operation with PSRAM detection and appropriate frame sizing

The project demonstrates practical IoT application development, integrating hardware (ESP32-CAM), wireless communication (WiFi), and cloud messaging services (Telegram API) to create a functional remote monitoring solution. The code includes proper error handling, security features, and follows ESP32-CAM best practices for camera and network operations.

**Reference:**
Tutorial followed: https://randomnerdtutorials.com/telegram-esp32-cam-photo-arduino/