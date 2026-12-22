# 🎂 ESP32 Happy Birthday Song with 5 LEDs, Buzzer & OLED Display

Make birthdays more special with this DIY ESP32 electronics project! This project plays the famous Happy Birthday melody using a buzzer, displays a personalized birthday message on an OLED display, and controls five LEDs to create a colorful celebration effect.

Built using an ESP32 development board, this project is perfect for electronics enthusiasts, students, and beginners who want to learn ESP32 programming, OLED interfacing, buzzer control, and LED animations.

## 📸 Project Prototype / Project Setup

Here is the complete ESP32 Happy Birthday project setup:

![ESP32 Happy Birthday Project Setup](Project-Setup.png)

### 🎬 Project Video Demo

**[▶️ Watch the Project Video on Instagram](https://www.instagram.com/reel/DevFtENO0_J/?utm_source=ig_web_button_share_sheet&fqnt=MzRlODBiNWFlZA==)**

---
## ✨ Features

- 🎵 Plays the Happy Birthday melody using a passive buzzer.
- 📟 Displays a birthday greeting on a 0.96-inch OLED display.
- ❤️ Shows a customizable birthday name.
- 💡 Controls five LEDs with animated lighting effects.
- 🎉 Creates a celebration flash effect after the melody.
- 🔁 Automatically repeats the Happy Birthday song.
- ⚡ Easy to customize and beginner-friendly.

## 🧰 Components Required

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| 0.96-inch I2C OLED Display (128×64) | 1 |
| Passive Buzzer | 1 |
| Red LED | 3 |
| Green LED | 1 |
| Blue LED | 1 |
| 220Ω Resistors | 5 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |

## 🔌 Circuit Diagram & Connections

Connect all components to the ESP32 according to the following pin configuration.

## Wiring Diagram

Follow the wiring diagram below to connect the ESP32, 5 LEDs, buzzer and OLED display:

![ESP32 Happy Birthday Wiring Diagram](wiring_diagram%20(2).png)

### ESP32 GPIO Connections

| Component | Connection | ESP32 GPIO |
|---|---|---|
| LED 1 (Red) | Anode (+) through resistor | GPIO 13 |
| LED 2 (Green) | Anode (+) through resistor | GPIO 14 |
| LED 3 (Red) | Anode (+) through resistor | GPIO 25 |
| LED 4 (Blue) | Anode (+) through resistor | GPIO 26 |
| LED 5 (Red) | Anode (+) through resistor | GPIO 27 |
| Buzzer | Positive (+) | GPIO 18 |
| Buzzer | Negative (-) | GND |
| OLED | SDA | GPIO 21 |
| OLED | SCL | GPIO 22 |
| OLED | VCC | 3.3V |
| OLED | GND | GND |

### LED Wiring

Each LED must have its own current-limiting resistor.

- Connect ESP32 GPIO to a 220Ω resistor.
- Connect the resistor to the LED anode (long leg).
- Connect the LED cathode (short leg) to GND.

### Buzzer Wiring

- Buzzer positive (+) → GPIO 18
- Buzzer negative (-) → GND

Use a passive buzzer to generate different musical notes. For a higher-current buzzer module, use a suitable transistor driver instead of connecting it directly to the GPIO.

### OLED Wiring

- VCC → 3.3V
- GND → GND
- SDA → GPIO 21
- SCL → GPIO 22

**Note:** The provided program uses an SSD1306 OLED driver and I2C address `0x3C`. Confirm your OLED controller and address before uploading. If your display uses SH1106, the display library and initialization must be changed.

## 📷 Wiring Diagram

Upload your circuit wiring diagram to the Images folder using this filename:

`wiring-diagram.png`

Then display it here:

![ESP32 Happy Birthday Wiring Diagram](Images/wiring-diagram.png)

## 💻 Software Requirements

To program the ESP32, you will need:

1. Arduino IDE
2. ESP32 Board Package
3. Adafruit GFX Library
4. Adafruit SSD1306 Library

### Required Libraries

Install these libraries from Arduino IDE Library Manager:

- `Adafruit GFX Library`
- `Adafruit SSD1306`

The following libraries are included with the ESP32 Arduino platform:

- `Wire.h`
- `tone()` and `noTone()` support from the ESP32 Arduino core.

The project also uses a custom `pitches.h` file for musical note definitions.

## 🚀 How to Upload the Code

Follow these steps to run the project:

1. Download or clone this GitHub repository.
2. Extract the downloaded ZIP file.
3. Open the `Code` folder.
4. Open `birthday_esp32.ino` in Arduino IDE.
5. Install the required libraries.
6. Make sure `pitches.h` is available in the same Arduino sketch folder.
7. Connect your ESP32 to your computer using a USB cable.
8. Select **ESP32 Dev Module** from Tools → Board.
9. Select the correct COM port.
10. Click Upload.
11. Once uploading is complete, the OLED will display the birthday greeting and the buzzer will start playing the melody.

## 🎵 How the Project Works

The ESP32 controls the buzzer, OLED display, and five LEDs through its GPIO pins.

### Working Process

1. **Initialization:** ESP32 initializes the OLED display and configures all five LED pins and the buzzer pin.
2. **Birthday Message:** The OLED displays "HAPPY BIRTHDAY!" along with the customized name.
3. **Music Playback:** The ESP32 reads musical notes from the `NOTE_SEQ` array.
4. **Buzzer Control:** The `tone()` function generates the corresponding musical frequencies.
5. **LED Animation:** Five LEDs light up in a rotating pattern while the melody plays.
6. **Celebration Effect:** After the song finishes, all five LEDs flash three times.
7. **Repeat:** The program waits for two seconds and plays the birthday melody again.

## ⚙️ Customize Your Project

You can easily personalize this project by modifying a few variables in the Arduino code.

### 1. Change the Birthday Name

Find this line:

```cpp
const char* birthdayName = "ABHISHEK";
```

Replace `ABHISHEK` with your desired birthday name.

For example:

```cpp
const char* birthdayName = "ARIF";
```

### 2. Change the Song Speed

Find:

```cpp
int TEMPO = 65;
```

Modify the value to experiment with the melody speed.

### 3. Change LED Pins

The LED GPIO pins are defined here:

```cpp
const int ledPins[] = {
  13, 14, 25, 26, 27
};
```

Change these pins only if you also update the physical wiring.

### 4. Change the Buzzer Pin

```cpp
const int buzzerPin = 18;
```

Make sure the buzzer is connected to the same GPIO selected in the code.

## 📂 Project Structure

```text
ESP32-Happy-Birthday-Project/
│
├── README.md
│
├── Code/
│   ├── birthday_esp32.ino
│   └── pitches.h
│
└── Images/
    ├── prototype.jpg
    └── wiring-diagram.png
```

## 🛠️ Troubleshooting

| Problem | Possible Solution |
|---|---|
| OLED not displaying | Check SDA, SCL, VCC, GND and I2C address |
| Buzzer not playing | Check GPIO 18 and use a passive buzzer |
| LEDs not blinking | Check GPIO connections and LED polarity |
| ESP32 upload error | Check board selection and COM port |
| OLED initialization failed | Verify SSD1306 compatibility and address |
| Incorrect birthday name | Check the `birthdayName` variable |

## 🎯 Applications

- DIY birthday surprise gifts.
- School and college electronics exhibitions.
- ESP32 programming practice.
- Beginner electronics learning.
- Creative Arduino and IoT projects.

## 👨‍💻 Developed By

**TechCurious**

Turning Tech into Curiosity! 🚀

🌐 Website: https://techcurious.in

📺 YouTube: TechCurious

⭐ If you like this project, don't forget to star this repository and share it with your friends.

**Keep Building. Keep Experimenting. Keep Exploring!**
