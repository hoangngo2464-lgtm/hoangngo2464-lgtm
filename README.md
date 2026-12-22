<!-- ================= HEADER ================= -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=190&section=header&text=NGO%20BINH%20HOANG&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Embedded%20Firmware%20%7C%20IoT%20%7C%20Edge%20AI&descAlignY=59&descSize=17" width="100%" alt="Hoang - Embedded Firmware, IoT and Edge AI"/>
</p>

<p align="center">
  <a href="https://github.com/hoangngo2464-lgtm">
    <img src="https://img.shields.io/badge/GitHub-hoangngo2464--lgtm-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
  <img src="https://img.shields.io/badge/Focus-Embedded%20Systems-007ACC?style=for-the-badge" alt="Embedded Systems"/>
  <img src="https://img.shields.io/badge/Interest-IoT%20%26%20Edge%20AI-00A98F?style=for-the-badge" alt="IoT and Edge AI"/>
</p>

<h2 align="center">👋 Xin chào! Mình là Hoàng</h2>

<p align="center">
  Sinh viên ngành <b>Điện tử – Tin học Công nghiệp</b><br/>
  Trường Đại học Giao thông Vận tải – Phân hiệu tại TP. Hồ Chí Minh
</p>

<p align="center">
  Mình yêu thích phát triển hệ thống nhúng, lập trình vi điều khiển và các ứng dụng IoT.<br/>
  Đặc biệt quan tâm đến việc triển khai Machine Learning trực tiếp trên thiết bị nhúng (Edge AI).
</p>

<p align="center">
  🎯 <b>Đang tìm kiếm cơ hội thực tập:</b><br/>
  Embedded Firmware | Embedded Systems | IoT
</p>

---

## 🧭 About Me

- 🔧 Phát triển Firmware trên STM32, ESP32 và Arduino.
- 🔌 Làm việc với các giao thức UART, I2C, SPI, I2S và USB CDC.
- 🌐 Xây dựng hệ thống IoT, giao tiếp thiết bị và Backend.
- 🧠 Tìm hiểu Machine Learning, TinyML và triển khai mô hình trên MCU.
- 🛠️ Yêu thích thiết kế mạch, debug phần cứng và tối ưu hệ thống.

---

## 🚀 Featured Projects

<p align="center">
  <b>Một số dự án tiêu biểu mình đã thực hiện</b>
</p>

### ⚙️ 01. DriveGuard-AI
**Smart Motor Monitoring & Anomaly Detection**

<a href="https://github.com/hoangngo2464-lgtm/Electric-Motor-Anomaly-Detection-on-STM32">
  <img src="https://img.shields.io/badge/VIEW%20PROJECT-GitHub-181717?style=for-the-badge&logo=github" alt="View DriveGuard-AI"/>
</a>

Hệ thống giám sát động cơ và phát hiện bất thường bằng Machine Learning, kết hợp STM32 và Python.

**Các chức năng chính:**
- Thu thập điện áp, dòng điện, công suất và tốc độ động cơ.
- Đọc cảm biến INA219 qua giao tiếp I2C.
- Đo RPM bằng Timer và Encoder.
- Truyền dữ liệu lên máy tính qua USB CDC.
- Phát hiện bất thường bằng thuật toán Isolation Forest.
- Xử lý trạng thái và cảnh báo bằng Finite State Machine (FSM).

<p align="center">
  <img src="https://img.shields.io/badge/F1--Score-99.8%25-success?style=flat-square" alt="F1 Score"/>
  <img src="https://img.shields.io/badge/Inference-6.7%20ms-blue?style=flat-square" alt="Inference time"/>
</p>

**Tech Stack**

`STM32` `Embedded C` `STM32 HAL` `INA219` `I2C` `USB CDC` `Python` `Isolation Forest`

---

### 🐠 02. BECA – Smart Aquarium IoT System

**Hệ thống giám sát và quản lý hồ cá thông minh**

<a href="https://github.com/hoangngo2464-lgtm/IOT--Smart-Aquarium-IoT-System">
  <img src="https://img.shields.io/badge/VIEW%20PROJECT-GitHub-181717?style=for-the-badge&logo=github" alt="View BECA"/>
</a>
<a href="https://hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System/">
  <img src="https://img.shields.io/badge/LIVE%20DEMO-Website-2E8B57?style=for-the-badge&logo=googlechrome" alt="Live Demo"/>
</a>

Dự án IoT sử dụng ESP32 để giám sát chất lượng nước và điều khiển thiết bị. Hệ thống được phát triển theo mô hình kết nối giữa Firmware, Backend, Web Dashboard và Mobile App.

**Các chức năng chính:**
- Giám sát chỉ số TDS và độ đục của nước.
- Điều khiển máy bơm, đèn và các thiết bị ngoại vi.
- Giao tiếp ESP32 – Server bằng WebSocket.
- Xây dựng Backend bằng Node.js và Express.
- Lưu trữ dữ liệu với SQLite.
- Phát triển giao diện Web và ứng dụng Flutter.
- Hỗ trợ cập nhật Firmware OTA.

**Tech Stack**

`ESP32` `C++` `Node.js` `Express` `WebSocket` `SQLite` `Flutter` `OTA`

---

### 🎙️ 03. Vietnamese Voice Recognition – TinyML

**Điều khiển thiết bị bằng giọng nói tiếng Việt ngoại tuyến**

<a href="https://github.com/hoangngo2464-lgtm/tinyml-vietnamese-voice-recognition">
  <img src="https://img.shields.io/badge/VIEW%20PROJECT-GitHub-181717?style=for-the-badge&logo=github" alt="View TinyML project"/>
</a>

Hệ thống nhận dạng câu lệnh tiếng Việt để điều khiển LED trực tiếp trên ESP32, không cần Internet trong quá trình nhận dạng.

**Các chức năng chính:**
- Thu âm bằng microphone INMP441 qua I2S.
- Tiền xử lý tín hiệu âm thanh và trích xuất MFCC.
- Huấn luyện mô hình CNN trên Edge Impulse.
- Phân loại 4 nhóm: `ON_LIGHT`, `OFF_LIGHT`, `UNKNOWN`, `NOISE`.
- Triển khai mô hình bằng TensorFlow Lite Micro.

<p align="center">
  <img src="https://img.shields.io/badge/Test%20Accuracy-87.2%25-blue?style=flat-square" alt="Test Accuracy"/>
  <img src="https://img.shields.io/badge/Weighted%20F1--Score-0.92-success?style=flat-square" alt="Weighted F1 Score"/>
  <img src="https://img.shields.io/badge/Inference-110%20ms-orange?style=flat-square" alt="Inference"/>
</p>

**Tech Stack**

`ESP32` `INMP441` `I2S` `MFCC` `CNN` `Edge Impulse` `TensorFlow Lite Micro`

---

## 🧰 Technical Skills

### 💻 Programming Languages
<p>
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
</p>

### 🔌 Embedded & Microcontrollers
<p>
  <img src="https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white"/>
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white"/>
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white"/>
</p>

### 📡 Communication Protocols

`UART` `I2C` `SPI` `I2S` `USB CDC` `MQTT` `WebSocket`

### 🧠 AI & Machine Learning

`CNN` `MFCC` `Isolation Forest` `Edge Impulse` `TensorFlow Lite Micro`

### 🌐 IoT & Backend

`Node.js` `Express` `SQLite` `Flutter` `OTA`

### 🛠️ Development Tools

`STM32CubeIDE` `Arduino IDE` `Proteus` `Altium Designer` `Git` `GitHub`

---

## 📚 Other Projects

| Dự án | Nội dung |
|---|---|
| 🧵 [RTOS Practice](https://github.com/hoangngo2464-lgtm/ROTS) | Thực hành FreeRTOS, Task Scheduling và Mutex |
| 🤖 [Line Following Robot](https://github.com/hoangngo2464-lgtm/dolineweb) | Robot dò line, tránh vật cản, PID và Kalman Filter |

---

## 📊 GitHub Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=hoangngo2464-lgtm&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub statistics"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hoangngo2464-lgtm&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=hoangngo2464-lgtm&theme=tokyonight&hide_border=true" alt="GitHub streak statistics"/>
</p>

---

## 🎯 Career Interests

Mình mong muốn phát triển chuyên sâu trong các lĩnh vực:

- Embedded Firmware Development
- STM32 / ESP32 Microcontroller Programming
- IoT Hardware & Firmware Integration
- Edge AI & TinyML on Microcontrollers
- Embedded System Testing & Debugging

---

## 📫 Connect With Me

<p align="center">
  <a href="https://github.com/hoangngo2464-lgtm">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

<p align="center">
  <i>Cảm ơn bạn đã ghé thăm GitHub của mình! 🚀</i><br/>
  <i>Always learning, building and improving.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=100&section=footer" width="100%" alt="Footer"/>
</p>
