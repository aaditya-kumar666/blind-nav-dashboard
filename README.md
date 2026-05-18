# blind-nav-dashboard
# 🧑‍🦯 BlindNav IoT: Full-Stack Navigation System

**BlindNav** is a full-stack Internet of Things (IoT) navigation system designed to assist the visually impaired. It acts as a 3-zone spatial radar, using ultrasonic sensors to detect obstacles and providing immediate haptic/audio feedback to the user, while simultaneously streaming live telemetry data to a React-based web dashboard via Google Firebase.

## ✨ Key Features

* **📡 3-Zone Spatial Radar:** Monitors the Front, Left, and Right zones simultaneously using HC-SR04 ultrasonic sensors.
* **🔊 Smart Audio Feedback:** Functions like a car's reverse parking sensor. The system calculates the absolute closest threat and dynamically scales the active buzzer's beep frequency (from a slow warning at 50cm to a rapid panic beep at 5cm).
* **🚨 Emergency Override:** A physical hardware switch allows the user to trigger a continuous emergency alarm that instantly syncs to the web dashboard.
* **🌐 Live React Dashboard:** A responsive web application that displays real-time connection status, obstacle warnings, live coordinate mapping, and an alert history log.
* **⚡ State-Sync Technology:** Smart Firebase integration ensures data is only transmitted when physical states change, saving battery and database quotas.

---

## 🛠️ Tech Stack

**Hardware:**

* ESP32 Microcontroller
* 3x HC-SR04 Ultrasonic Sensors
* 1x Active Buzzer
* 3x LED Indicators (Directional Warnings)
* 1x Toggle Switch / Push Button

**Software & Cloud:**

* **Firmware:** C++ (Arduino IDE)
* **Frontend:** React.js (Vite, JSX)
* **Backend/Database:** Firebase Realtime Database

---

## 🔌 Hardware Wiring Guide

| Component | ESP32 Pin | Notes |
| --- | --- | --- |
| **Front Sensor** | Trig: `D5`, Echo: `D18` |  |
| **Left Sensor** | Trig: `D19`, Echo: `D21` |  |
| **Right Sensor** | Trig: `D22`, Echo: `D23` |  |
| **Active Buzzer** | `D33` | Positive leg to D33, Negative to GND |
| **Front LED** | `D26` | Use 220Ω - 330Ω Resistor |
| **Left LED** | `D25` | Use 220Ω - 330Ω Resistor |
| **Right LED** | `D27` | Use 220Ω - 330Ω Resistor |
| **Emergency Switch** | `D4` | Wired to GND (Uses `INPUT_PULLUP`) |

---

## 🚀 Getting Started

### 1. Database Setup (Firebase)

1. Create a Firebase project and set up a **Realtime Database**.
2. Set your database rules to `true` for testing, or set up proper authentication.
3. Copy your database URL and API Key.

### 2. Hardware Setup (ESP32)

1. Open `ESP32_FIRMWARE.ino` in the Arduino IDE.
2. Install the `Firebase ESP32 Client` library by Mobizt.
3. Update the credentials block with your specific details:
```cpp
#define WIFI_SSID     "YOUR_WIFI_NAME"
#define WIFI_PASSWORD "YOUR_WIFI_PASSWORD"
#define API_KEY       "YOUR_FIREBASE_API_KEY"
#define DATABASE_URL  "YOUR_FIREBASE_DATABASE_URL"

```


4. Flash the code to your ESP32 board.

### 3. Frontend Setup (React Dashboard)

1. Navigate to the dashboard directory:
```bash
cd blind-nav-dashboard-v2

```


2. Install dependencies:
```bash
npm install

```


3. Create a `.env` file in the root folder and add your Firebase API key:
```env
VITE_FIREBASE_API_KEY=your_api_key_here

```


4. Start the local development server:
```bash
npm run dev

```



---

## 🔮 Future Roadmap

* **Computer Vision Integration:** Utilize the device camera and TensorFlow.js in the web app for real-time object recognition and Text-to-Speech (TTS) callouts.
* **Haptic Feedback:** Replace the active buzzer with vibration motors for discreet, touch-based navigation cues.
* **Custom PCB & Enclosure:** Design a 3D-printed wearable harness and a custom printed circuit board to shrink the hardware footprint.

---

### How to use this:

Just create a new file in your project folder called `README.md`, paste this exact text into it, and push it to GitHub. GitHub will automatically format it with the bold text, tables, code blocks, and badges!
