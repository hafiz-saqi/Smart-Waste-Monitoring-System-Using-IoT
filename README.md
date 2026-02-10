# Smart Waste Monitoring System Using IoT

## 📘 Overview
This project presents a **Smart Waste Monitoring System** developed as an IoT prototype to address inefficiencies in traditional urban waste collection. Instead of fixed schedules, the system provides real-time waste bin fill-level monitoring, enabling optimized collection routes and improved urban hygiene.

The solution leverages sensors, MQTT communication, and a Flask-based dashboard to visualize data and support data-driven decision-making aligned with sustainability goals.

---

## 🎯 Objectives
- Monitor waste bin fill levels in real time
- Reduce fuel consumption and labor costs
- Prevent overflowing bins
- Support sustainable and smart city initiatives
- Enable data-driven waste collection planning

---

## 🌍 Alignment with UN Sustainable Development Goals (SDGs)
- **Goal 11:** Sustainable Cities and Communities  
- **Goal 12:** Responsible Consumption and Production  
- **Goal 13:** Climate Action  

Source: https://sdgs.un.org/goals

---

## 🛠 Technologies & Tools
| Component | Technology |
|---------|------------|
| Sensor | Ultrasonic Sensor (Simulated) |
| Communication | MQTT (HiveMQ) |
| Backend | Flask (Python) |
| Data Storage | CSV |
| Frontend | HTML, Bootstrap |
| Development | Visual Studio Code |

---

## 🧩 System Architecture
The system follows a modular architecture:
- **Sensing Layer:** Ultrasonic sensor measures waste level
- **Communication Layer:** MQTT protocol transmits data
- **Processing Layer:** Flask server processes incoming data
- **Presentation Layer:** Web dashboard displays live and historical data

---

## 🖥 Dashboard Features
- Live waste bin fill percentage
- Timestamped historical data table
- Simple and user-friendly interface

---

## 📂 Project Structure
