# Hi, I'm Hoang 👋

### Embedded Firmware | IoT | Edge AI

I am an Electronics and Industrial Informatics student at the University of Transport and Communications – Ho Chi Minh City Campus.

My main interests are **Embedded Firmware, Microcontrollers, IoT Systems, and Edge AI**. I enjoy developing embedded solutions that combine hardware, firmware, sensor interfaces, and intelligent data processing.

I focus on building practical projects, testing them on real hardware, and documenting the implementation clearly.

🔎 **Currently seeking:** Embedded Firmware / Embedded Systems / IoT Internship opportunities.

---

## 🚀 Featured Projects

### 1. DriveGuard-AI – Smart Motor Monitoring & Anomaly Detection

[View Repository](https://github.com/hoangngo2464-lgtm/Electric-Motor-Anomaly-Detection-on-STM32)

An embedded system for real-time motor monitoring and anomaly detection using STM32 and Machine Learning.

- Developed STM32 firmware to collect voltage, current, power, and RPM data.
- Integrated INA219 current/voltage sensing through I2C.
- Used a hardware timer with quadrature encoder mode for RPM measurement.
- Implemented USB CDC communication for data transfer to a PC.
- Built a Python-based anomaly detection pipeline using Isolation Forest.
- Applied sliding-window filtering and a state machine to reduce false alarms.

**Reported evaluation results:**
- F1-score: 99.8%
- Model inference time: approximately 6.7 ms per sample.

**Technologies:** STM32, Embedded C, STM32 HAL, INA219, I2C, USB CDC, Python, Isolation Forest.

### 2. BECA – Smart Aquarium IoT System (v5.0)

[View Repository](https://github.com/hoangngo2464-lgtm/IOT--Smart-Aquarium-IoT-System) · [Live Demo](https://hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System/)

An IoT-based aquarium monitoring and control system built around ESP32, with a self-hosted backend and web/mobile interfaces.

- Developed ESP32 firmware for water-quality monitoring and device control.
- Integrated TDS and turbidity sensors, water pump, lighting, and I2C LCD.
- Implemented two-way communication between ESP32 and the server using WebSocket.
- Built a Node.js and Express backend with SQLite database storage.
- Developed a web dashboard and Flutter mobile application.
- Implemented firmware OTA updates through GitHub.

**Technologies:** ESP32, Arduino/C++, Node.js, Express, WebSocket, SQLite, Flutter, OTA.

### 3. Vietnamese Voice Command Recognition – TinyML on ESP32

[View Repository](https://github.com/hoangngo2464-lgtm/tinyml-vietnamese-voice-recognition)

An offline Vietnamese voice-command recognition system that controls an LED using an ESP32 microcontroller.

- Captured audio using the INMP441 digital microphone through I2S.
- Processed audio signals and extracted MFCC features.
- Developed a CNN-based classification model using Edge Impulse.
- Implemented four classes: `ON_LIGHT`, `OFF_LIGHT`, `UNKNOWN`, and `NOISE`.
- Deployed the model for on-device inference using TensorFlow Lite for Microcontrollers.

**Reported model evaluation:**
- Validation accuracy: 91.2%
- Model testing accuracy: 87.2%
- Weighted F1-score: 0.92
- Inference time: approximately 110 ms
- Peak RAM: 20.8 KB | Flash: 38 KB

**Technologies:** ESP32, INMP441, I2S, MFCC, CNN, Edge Impulse, TensorFlow Lite Micro.

---

## 🧰 Technical Skills

| Category | Technologies |
|---|---|
| Programming | C, C++, Python |
| Microcontrollers | STM32, ESP32, Arduino |
| Communication | UART, I2C, SPI, I2S, USB CDC |
| Embedded Systems | Sensor interfacing, timers, PWM, firmware development |
| Edge AI / TinyML | CNN, MFCC, Isolation Forest, Edge Impulse, TensorFlow Lite Micro |
| IoT & Backend | MQTT, WebSocket, Node.js, Express, SQLite, OTA |
| Tools | STM32CubeIDE, Arduino IDE, Proteus, Git, GitHub |

---

## 📚 Additional Projects

**RTOS Practice – Arduino & Proteus**

- Practiced multitasking with FreeRTOS.
- Explored task scheduling and Mutex-based synchronization.
- Simulated embedded applications using Proteus.

[View Repository](https://github.com/hoangngo2464-lgtm/ROTS)

**Line Following & Obstacle Avoidance Robot**

- Developed an Arduino-based robot for line following and obstacle avoidance.
- Explored PID control and Kalman filtering.

[View Repository](https://github.com/hoangngo2464-lgtm/dolineweb)

---

## 🎯 Career Interests

- Embedded Firmware Development
- Microcontroller-Based Systems
- IoT Hardware and Firmware Integration
- Edge AI and TinyML on Microcontrollers
- Embedded System Testing and Debugging

---

## 📫 Contact

- **GitHub:** [@hoangngo2464-lgtm](https://github.com/hoangngo2464-lgtm)

I am always interested in learning, improving my engineering skills, and contributing to practical embedded and IoT projects.
