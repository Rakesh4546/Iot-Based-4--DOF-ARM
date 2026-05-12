#  IoT Based 4-DOF Robotic Arm

An IoT-based 4 Degrees of Freedom (4-DOF) robotic arm developed using ESP32 and Arduino IDE. The robotic arm is controlled wirelessly through a web interface hosted directly on the ESP32 module. Users can connect to the ESP32 Wi-Fi hotspot and control the robotic arm using sliders from any mobile phone or laptop browser.

---

## 📌 Project Overview

This project implements a wireless robotic arm control system using an ESP32 microcontroller and servo motors. The ESP32 creates its own Wi-Fi Access Point and hosts a web server for real-time robot arm control.

The system supports:

* Individual servo control
* Real-time web-based interface
* Motion recording and playback
* Wireless operation without internet
* Portable and low-cost implementation

---

## 🚀 Features

* 📡 ESP32 Hosted Web Server
* 🤖 4-DOF Robotic Arm Control
* 🎮 Slider-Based Real-Time Control
* 💾 Record and Playback Function
* 📱 Mobile Friendly Interface
* 🔌 Wireless Wi-Fi Communication
* ⚡ Low Power Consumption

---

## 🛠 Hardware Components Used

| Component                    | Quantity |
| ---------------------------- | -------- |
| ESP32 Development Board      | 1        |
| Servo Motors (SG90/MG90S)    | 4        |
| Arduino Board (Power Supply) | 1        |
| Robotic Arm Chassis          | 1        |
| Jumper Wires                 | Required |
| External Power Supply        | 5V       |

---

## 💻 Software Requirements

* Arduino IDE
* ESP32 Board Package
* Required Libraries:

  * WiFi.h
  * AsyncTCP.h
  * ESPAsyncWebServer.h
  * ESP32Servo.h

---

## ⚙️ Working Principle

1. The ESP32 initializes as a Wi-Fi Access Point.
2. Users connect their mobile or PC to the ESP32 Wi-Fi network.
3. A web page hosted on the ESP32 opens in the browser.
4. Slider controls are used to move the robotic arm servos.
5. WebSocket communication enables real-time low-latency control.
6. Motion sequences can be recorded and replayed automatically.

---

## 🌐 Wi-Fi Details

```text id="c2h7qv"
SSID     : RobotArm
Password : 12345678
```

---

## 📷 Project Images

Add your hardware images inside the `images/` folder.

Example:

```text id="4fpk2i"
images/
 ├── robotic_arm.jpg
 ├── hardware_setup.jpg
 ├── web_interface.png
```

---

## 🎥 Demo Video

Upload the project demo video to:

* YouTube
* Google Drive

Then paste the link here.

```text id="n0qx0x"
Demo Video:
https://your-video-link
```

---

## 📂 Project Structure

```text id="4d0g1k"
ESP32-4DOF-Robot-Arm/
│
├── code/
│   └── robot_arm.ino
│
├── images/
│
├── videos/
│
├── circuit_diagram/
│
└── README.md
```

---

## 🔌 Circuit Connections

| Servo Motor    | ESP32 GPIO Pin |
| -------------- | -------------- |
| Base Servo     | GPIO 27        |
| Shoulder Servo | GPIO 26        |
| Elbow Servo    | GPIO 25        |
| Gripper Servo  | GPIO 33        |

---

## ▶️ How to Run

### Step 1

Install Arduino IDE.

### Step 2

Install ESP32 board support and required libraries.

### Step 3

Upload the code to ESP32.

### Step 4

Power the robotic arm system.

### Step 5

Connect mobile/PC to:

```text id="6bjw7l"
RobotArm Wi-Fi
```

### Step 6

Open browser and enter:

```text id="d41cy3"
192.168.4.1
```

### Step 7

Control the robotic arm using the web interface.

---

## 📈 Applications

* Industrial Pick and Place
* Wireless Robotic Control
* Educational Robotics
* IoT Automation
* Research and Prototype Development

---

## 🔮 Future Improvements

* Camera Integration
* AI Object Detection
* Voice Control
* Mobile App Integration
* Cloud Monitoring
* Gesture-Based Control

---

## 👨‍💻 Developed By

* Raja K
* Electronics and Communication Engineering (ECE)

---

## 📜 License

This project is developed for educational and research purposes.
