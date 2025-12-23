# Telegram-ESP32-CAM

## kajuanbrown240-gif : NOTES FOR CSN150

**Purpose:**
This project implements a Telegram bot interface for the ESP32-CAM module, allowing remote photo capture and flash control via Telegram messaging. The ESP32-CAM can be controlled from anywhere using a Telegram bot, making it useful for remote monitoring, IoT projects, and home automation applications.

**Equipment Used:**
- ESP32-CAM module (AI-Thinker with OV2640 camera)
- WiFi network connection
- Computer/Development machine
- USB cable for programming (FTDI programmer or ESP32-CAM-MB programmer)
- LED Flash module (integrated on ESP32-CAM board)

**Tools used:**
- Arduino IDE (with ESP32 board support)
- Universal Telegram Bot Library (by Brian Lough)
- ArduinoJson library
- ESP32 Camera libraries
- GitHub (for version control)
- GPT/AI assistance for code development and troubleshooting

**Steps I Followed:**
1. **Set up Arduino IDE:**
   - Installed ESP32 board support in Arduino IDE
   - Installed required libraries: Universal Telegram Bot Library and ArduinoJson

2. **Created Telegram Bot:**
   - Downloaded and installed Telegram app
   - Searched for "BotFather" and created a new bot using `/newbot` command
   - Saved the bot token for use in the code

3. **Obtained Telegram User ID:**
   - Used IDBot (`/getid`) to retrieve personal Telegram chat ID
   - This ensures only authorized users can control the ESP32-CAM

4. **Configured ESP32-CAM Hardware:**
   - Connected ESP32-CAM to computer via USB/FTDI programmer
   - Configured camera pins for AI-Thinker ESP32-CAM module
   - Set up flash LED on GPIO 4

5. **Programmed the ESP32-CAM:**
   - Entered WiFi credentials (SSID and password)
   - Added Telegram bot token and chat ID to the code
   - Configured camera settings with appropriate resolution and quality
   - Uploaded code to ESP32-CAM module

6. **Tested Functionality:**
   - Verified WiFi connection
   - Tested `/start` command to receive welcome message
   - Tested `/photo` command to capture and receive photos
   - Tested `/flash` command to toggle LED flash

**Problems / Solutions:**
- **Camera initialization errors:** Initial camera probe failures were resolved by ensuring proper connections and using ESP32 board version 2.0.10 or earlier (compatibility issue with version 3.0+)
- **PSRAM configuration:** Enabled PSRAM in Arduino IDE (Tools > PSRAM) to allow higher quality image capture
- **Brown-out detection:** Disabled brown-out detector using `WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0)` to prevent unexpected resets during camera operations
- **Telegram certificate:** Added root certificate for api.telegram.org using `clientTCP.setCACert(TELEGRAM_CERTIFICATE_ROOT)` to ensure secure HTTPS connections
- **Image quality:** Implemented frame disposal strategy - first captured frame is discarded due to poor quality, second frame is used for sending to Telegram
- **Memory management:** Used appropriate frame sizes (UXGA for PSRAM, SVGA without PSRAM) and JPEG quality settings to manage memory constraints

**Final Report:**
The Telegram-ESP32-CAM project was successfully implemented, allowing remote control of the ESP32-CAM module through Telegram messaging. The system responds to three main commands:
- `/start` - Displays welcome message with available commands
- `/photo` - Captures a new photo and sends it via Telegram
- `/flash` - Toggles the LED flash on/off

The project demonstrates practical IoT implementation, combining hardware (ESP32-CAM), wireless communication (WiFi), and messaging platforms (Telegram) to create a functional remote monitoring system. The code includes security features to restrict control to authorized users via chat ID verification. The implementation follows best practices for ESP32-CAM development, including proper camera initialization, memory management, and secure network communication.

**Reference:**
Tutorial followed: https://randomnerdtutorials.com/telegram-esp32-cam-photo-arduino/