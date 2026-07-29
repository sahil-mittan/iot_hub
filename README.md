# 🚧 NexTrack – Smart Mine Safety & Worker Tracking System

<div align="center">

![Platform](https://img.shields.io/badge/Platform-ESP32-blue)
![Communication](https://img.shields.io/badge/Communication-LoRa-green)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

**An IoT and LoRa based Smart Mine Safety System for Real-Time Monitoring, Worker Tracking, and Emergency Response**

</div>

---

# 📌 Overview

NexTrack is an intelligent mine safety system designed to improve worker safety in underground mining environments where traditional communication networks fail.

The system uses **LoRa communication**, **IoT sensors**, **GPS**, **RFID**, and a **Raspberry Pi based control station** to continuously monitor hazardous gases, environmental conditions, worker locations, and emergency situations.

Unlike Wi-Fi or cellular networks, LoRa enables reliable long-range communication in remote and underground environments with very low power consumption.

---

# ✨ Features

- 📡 Long Range LoRa Communication
- 👷 Real-Time Worker Tracking
- 🆔 RFID Based Worker Identification
- 📍 GPS Location Monitoring
- 🌡 Temperature & Humidity Monitoring
- ☠️ Hazardous Gas Detection
- 🚨 Emergency SOS Button
- 🔊 Buzzer Alert System
- 💡 RGB Status Indicators
- 📺 OLED Display Interface
- 🖥 Raspberry Pi Control Panel
- 📊 Live Data Monitoring
- 🔋 Low Power Operation
- 📁 Event Logging
- 🔔 Instant Emergency Notifications

---

# 🏗 System Architecture

```
                +-----------------------+
                | Raspberry Pi Gateway  |
                | Control Dashboard     |
                +----------+------------+
                           |
                     LoRa Communication
                           |
     ---------------------------------------------------
      |                     |                     |
+------------+      +------------+      +------------+
|  Pole 1    |      |  Pole 2    |      |  Pole 3    |
| ESP32       |      | ESP32      |      | ESP32      |
| Gas Sensors |      | Gas Sensors|      | Gas Sensors|
| RFID        |      | RFID       |      | RFID       |
| GPS         |      | GPS        |      | GPS        |
+------------+      +------------+      +------------+
        |
   Worker Smart Watches
        |
Emergency SOS + GPS Tracking
```

---

# 🛠 Hardware Components

## Control Station

- Raspberry Pi 4
- LoRa SX1278 Module
- OLED Display
- RGB LED
- Buzzer
- Speaker
- Power Supply

---

## Monitoring Pole

- ESP32
- LoRa SX1278
- MQ4 Gas Sensor
- MQ9 Gas Sensor
- MQ135 Air Quality Sensor
- DHT22 Temperature Sensor
- GPS Module
- RFID Reader
- OLED Display
- Push Button
- Buzzer

---

## Smart Worker Watch

- Arduino Nano
- LoRa Module
- GPS Module
- Emergency Button
- Rechargeable Battery

---

# 📡 Communication Flow

1. Sensors collect environmental data.
2. ESP32 processes the sensor readings.
3. Data is transmitted through LoRa.
4. Raspberry Pi receives all packets.
5. Dashboard updates in real time.
6. Alerts are generated if dangerous conditions are detected.
7. Emergency messages are immediately broadcast to all nodes.

---

# 📊 Monitored Parameters

- Methane (MQ4)
- Carbon Monoxide (MQ9)
- Air Quality (MQ135)
- Temperature
- Humidity
- Worker Identity
- GPS Coordinates
- Emergency Status
- Node Health
- Battery Status

---

# 🚨 Emergency Detection

The system automatically detects:

- High Methane Concentration
- Carbon Monoxide Leakage
- Poor Air Quality
- Worker SOS Alert
- Communication Failure
- Sensor Failure
- Node Offline
- Worker Location Loss

---

# 📂 Project Structure

```
NexTrack/
│
├── RaspberryPi/
│   ├── gateway.py
│   ├── dashboard.py
│   ├── lora_receiver.py
│   └── voice_alert.py
│
├── ESP32_Node/
│   ├── node.ino
│   ├── sensors.h
│   ├── gps.h
│   └── lora.h
│
├── SmartWatch/
│   ├── watch.ino
│   └── gps_tracker.ino
│
├── Images/
│
├── Documents/
│
├── README.md
│
└── LICENSE
```

---

# 🔄 Working Principle

### Step 1

The monitoring nodes continuously collect environmental data.

### Step 2

Sensor readings are analyzed by the ESP32.

### Step 3

Data packets are transmitted via LoRa.

### Step 4

The Raspberry Pi receives and processes the incoming data.

### Step 5

The dashboard displays live information.

### Step 6

If hazardous conditions are detected, alarms and notifications are triggered immediately.

---

# 💻 Technologies Used

- ESP32
- Arduino IDE
- Raspberry Pi
- Python
- C++
- LoRa (SX1278)
- RFID
- GPS
- IoT Sensors
- Linux

---

# 🎯 Applications

- Underground Mining
- Coal Mines
- Metal Mines
- Tunnel Construction
- Oil & Gas Industry
- Smart Industrial Safety
- Remote Hazard Monitoring

---

# 📈 Future Improvements

- AI-Based Gas Prediction
- Machine Learning Risk Analysis
- Cloud Dashboard
- Mobile Application
- Voice Communication
- Mesh Networking
- Camera Integration
- Thermal Monitoring
- Predictive Maintenance

---

# 📷 Project Images

> Add your project images here.

```
images/
├── system_architecture.png
├── hardware_setup.jpg
├── dashboard.png
├── prototype.jpg
```

---

# 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/NexTrack.git
```

### Raspberry Pi

```bash
cd RaspberryPi
pip install -r requirements.txt
python gateway.py
```

### ESP32

1. Open Arduino IDE
2. Install ESP32 Board Package
3. Install required libraries
4. Upload the code

---

# 📚 Required Libraries

### ESP32

- LoRa
- TinyGPS++
- DHT Sensor Library
- MFRC522
- Wire
- SPI
- Adafruit GFX
- Adafruit SSD1306

### Raspberry Pi

```
pyserial
spidev
RPi.GPIO
paho-mqtt
Flask
pygame
```

---

# 🤝 Contributors

- **Sahil Jaat**
- **Neo-Gen Innovators Team**

---

# 📜 License

This project is licensed under the MIT License.

---

# ❤️ Acknowledgements

- Open Source Community
- Arduino
- Raspberry Pi Foundation
- Espressif Systems
- LoRa Alliance

---

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub!

---

<div align="center">

**Building Safer Mines with IoT, LoRa, and Real-Time Intelligence.**

</div>
