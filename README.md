# Desk_pomodoro
:star2: A fully customizable built-in Pomodoro timer, built using an ESP32, a TFT display, a NeoPixel LED ring, and using LVGL v9

> [!NOTE]
> This project is currently underway. This README explains what I would like to create. 
>> To see its progress, here is the [Roadmap/To-Do List](#️-roadmap--todo)

## What is the Pomodoro Technique ?
:hourglass: The Pomodoro Technique is a time-management method designed to improve focus and productivity. It involves:
- Four cycles of 25–30 minutes of focused work
- Separated by 5–10 minute short breaks
- Followed by a final 20–30 minute break after completing the four work sessions

## 💭 My Vision of the Method
I like the idea of splitting my work time into manageable segments.  However, I prefer flexibility:
- _Customizable work and break durations:_ Since some tasks take less than 25 to 30 minutes, I didn’t want to start a new task only to be interrupted by the timer. 
- _Adaptability:_ The ability to choose my work and break durations based on my needs.

## 💡 Why I built this ?
I discovered the Pomodoro Technique a while back. When I decided to try it, I was looking for a tool that was practical, customizable, and visually appealing.

- Mobile apps were distracting.
- Online timers were too rigid.
- The setups on YouTube were cute, but not customizable.

So I decided to create my own Pomodoro timer for my desktop computer, adapted to my work pace. This project also allowed me to explore LVGL for embedded user interfaces, animated designs, and customization, while putting my electronics and programming skills into practice.

## ✨ Features
|Feature  | Description|
|:--|:---|
|⏱ Adjustable work timer|Choose between 20, 25, or 30 minutes depending on your task|
|☕ Adjustable break timer|Short break: 5 or 10 min — Long break (after 4 sessions): 20 or 25 min|
|🎨 LED ring color themes|Customize colors for work, break, and sleep modes|
|🌙 Sleep mode|Long press on the action button to dim everything; press again to wake|
|❌ Cancel anytime|Dedicated action button to stop the current session and return to config|
|👆 UI|Built with LVGL — smooth, responsive, and visually appealing|
|🔌 USB powered|No battery needed — plug it in and it's ready|

## 🦊 Animated Visuals
At the start of a session, choose your visual companion. Each universe has its own idle, work, and break animations.
|#|Theme| Mood|
|:--|:--|:--|
|1|🌿 The Plant|Calm and grounded|
|2|🐱 The Cat|Cozy and focused|
|3|🦊 The Fox|Energetic and playful|

## 🔄 State machine diagram
![state_machine_image](./img/state_machine.png)


State machine diagram <!--in progress -->

### Button Logic
|Button|Short Press|Long Press|
|:--:|:--|:--|
|+|Add 5 minutes (config mode)||
|-|Remove 5 minutes (config mode)||
|Action| |Sleep/Wake (config mode) / Go to config mode|



## 🔧 Hardware
### Component List
| Component         | Ref               | Price |
|:----------        |:----              |:----- |
| Microcontroller   | ESP32-WROOM-32    |       |
|Screen             |Adafruit ILI9341   |       |
|LED ring           |Adafruit NeoPixel  |       |
|+ button           |push button        |       |
|- button           |push button        |       |
|Action button      |push button        |       |

### Wiring — ESP32 Pinout table
| Signal        | GPIO ESP32    | Component|
|:----------    |:-----------   |:---------|
|TFT_MOSI       |GPIO 13        | SPI MOSI|
|TFT_MISO       |GPIO 12        | SPI MISO|
|TFT_CLK        |GPIO 14        | SPI CLK|
|TFT_CS         |GPIO 15        | ILI9341 CS|
|TFT_DC         |GPIO 4         | ILI9341 DC|
|TFT_RST        |GPIO EN        | ILI9341 RST|
|LED ring DI    |GPIO 26        | Adafruit NeoPixel|
|+ button       |GPIO 32        | Pull-up 1kΩ|
|- button       |GPIO 33        | Pull-up 1kΩ|
|Action button  |GPIO 34        | Pull-up 1kΩ|

> [!IMPORTANT] 
> **TFT_eSPI Configuration**: 
>> Edit `Arduino/libraries/TFT_eSPI/User_Setup.h`, to match these pin assignments for ESP32 (around line 210). Save the file before uploading your sketch.

## 🧠 Software
<!--### Architecture -->

### Libraries used

|Library|Version|Purpose|
|:--|:--|:--|
|LVGL|v9.x|Embedded GUI|
|TFT_eSPI|Latest|ILI9341 driver|
|Adafruit NeoPixel|Latest|WS2812B ring|

## 🚀 Getting started
### Prerequisites
- Arduino IDE 2.x
- ESP32 board core installed via **Board Manager**
- All libraries listed above installed via **Library Manager**

<!--

### Install & Flash
### Convert your own image for LVGL
Use the LVGL online image converter
- Format: C array
- Color format: RGB565 (to verify)
- Output: Copy the `.c` file into `images/` and declare it as `extern const lv_img_dsc_t img_yourname;` (not sure yet)

-->

## 🗺️ Roadmap / Todo
- [X] State machine design
- [x] Config TFT display + driver integration
- [X] LVGL driver integration
- [x] Displaying Text with LVGL
- [ ] Display my own image
- [ ] Config buttons
- [X] NeoPixel ring animations per state
- [ ] Animated visuals (plant, cat, fox)
- [ ] Select the animation
- [ ] Led color picker in config mode
- [ ] Integration of all elements
- [ ] Perform functional tests
- [ ] PCB custom design
- [ ] 3D model
- [ ] 3D printed enclosure

