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
├── app.py
├── data.csv
├── templates/
│ └── index.html
├── static/
│ ├── css/
│ └── js/


---

## 🧪 Prototype Evaluation
### Performance Metrics
- **Accuracy:** Dashboard readings matched simulated values
- **Latency:** Real-time updates (<1 second)
- **Stability:** System performed reliably across multiple test cycles

---

## 🔐 Security, Privacy & Trust
### Identified Risks
- Unencrypted MQTT communication
- No dashboard authentication
- Lack of input validation

### Mitigation Strategies
- Use MQTT over TLS
- Implement dashboard authentication
- Validate incoming sensor data

---

## 🚀 Future Enhancements
- Deploy real ultrasonic sensors using ESP32
- Add charts and data visualizations
- Enable SMS/Email alerts for high fill levels
- Integrate AI-based waste prediction models
- Use encrypted databases instead of CSV

---

## ⚠️ Disclaimer
This project is developed strictly for **educational and research purposes**. All simulations were conducted in a controlled environment. Unauthorized deployment or misuse of IoT systems is discouraged and may be illegal.

---

## 📚 References
- *The Principles of Computer Security: CompTIA Security+ and Beyond*
- https://sdgs.un.org/goals
- https://www.hivemq.com/
