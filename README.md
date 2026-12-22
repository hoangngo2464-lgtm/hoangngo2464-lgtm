# Xin chào! Mình là Hoàng 👋

### Embedded Firmware | IoT | Edge AI

Mình là sinh viên ngành **Điện tử – Tin học Công nghiệp**, Trường Đại học Giao thông Vận tải – Phân hiệu tại TP. Hồ Chí Minh.

Mình quan tâm đến lĩnh vực **Embedded Systems, Firmware Development, IoT và Edge AI**. Mình yêu thích việc kết hợp phần cứng, lập trình vi điều khiển, cảm biến và các thuật toán xử lý dữ liệu để xây dựng những hệ thống có tính ứng dụng thực tế.

Hiện tại, mình đang tìm kiếm cơ hội **Thực tập sinh Embedded Firmware / Embedded Systems / IoT** để học hỏi và phát triển kỹ năng chuyên môn trong môi trường kỹ thuật thực tế.

---

## 🚀 Dự án nổi bật | Featured Projects

### 1. DriveGuard-AI – Giám sát và phát hiện bất thường động cơ

[📂 Xem mã nguồn trên GitHub](https://github.com/hoangngo2464-lgtm/Electric-Motor-Anomaly-Detection-on-STM32)

Hệ thống giám sát hoạt động động cơ và phát hiện bất thường bằng Machine Learning, sử dụng vi điều khiển STM32 kết hợp với Python.

- Phát triển firmware STM32 để thu thập dữ liệu điện áp, dòng điện, công suất và tốc độ động cơ (RPM).
- Giao tiếp với cảm biến INA219 qua giao thức I2C.
- Sử dụng Timer và Encoder để đo tốc độ động cơ.
- Truyền dữ liệu từ STM32 lên máy tính thông qua USB CDC.
- Xây dựng pipeline xử lý dữ liệu và phát hiện bất thường bằng thuật toán Isolation Forest.
- Kết hợp Sliding Window và Finite State Machine (FSM) để xử lý trạng thái hệ thống.

**Kết quả đánh giá được báo cáo:**
- F1-score: 99,8%.
- Thời gian suy luận mô hình: khoảng 6,7 ms/mẫu.

**Công nghệ:** STM32, Embedded C, STM32 HAL, INA219, I2C, USB CDC, Python, Isolation Forest.

### 2. BECA – Hệ thống giám sát hồ cá thông minh (IoT)

[📂 GitHub Repository](https://github.com/hoangngo2464-lgtm/IOT--Smart-Aquarium-IoT-System) | [🌐 Live Demo](https://hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System/)

Hệ thống IoT sử dụng ESP32 để giám sát chất lượng nước và điều khiển các thiết bị trong hồ cá. Dự án phát triển theo hướng hệ thống hoàn chỉnh, bao gồm Firmware, Backend, Web Dashboard và Mobile App.

- Lập trình ESP32 để đọc dữ liệu cảm biến TDS, độ đục và điều khiển thiết bị.
- Hiển thị thông tin thông qua màn hình LCD giao tiếp I2C.
- Xây dựng giao tiếp hai chiều giữa ESP32 và Server bằng WebSocket.
- Phát triển Backend sử dụng Node.js, Express và cơ sở dữ liệu SQLite.
- Xây dựng giao diện Web Dashboard và ứng dụng Flutter.
- Tích hợp chức năng cập nhật Firmware OTA qua GitHub.

**Công nghệ:** ESP32, Arduino/C++, Node.js, Express, WebSocket, SQLite, Flutter, OTA.

### 3. Vietnamese Voice Recognition – Điều khiển thiết bị bằng giọng nói với TinyML

[📂 Xem mã nguồn trên GitHub](https://github.com/hoangngo2464-lgtm/tinyml-vietnamese-voice-recognition)

Dự án nhận dạng một số câu lệnh tiếng Việt ngoại tuyến (Offline Voice Command Recognition) và điều khiển LED trực tiếp trên ESP32, không cần kết nối Internet để nhận dạng.

- Thu âm bằng microphone INMP441 thông qua giao tiếp I2S.
- Tiền xử lý tín hiệu âm thanh và trích xuất đặc trưng MFCC.
- Huấn luyện mô hình CNN bằng Edge Impulse.
- Phân loại 4 nhóm: `ON_LIGHT`, `OFF_LIGHT`, `UNKNOWN`, `NOISE`.
- Triển khai mô hình trên ESP32 bằng TensorFlow Lite for Microcontrollers.

**Kết quả đánh giá được báo cáo:**
- Validation accuracy: 91,2%.
- Test accuracy: 87,2%.
- Weighted F1-score: 0,92.
- Thời gian suy luận: khoảng 110 ms.
- Peak RAM: 20,8 KB | Flash: 38 KB.

**Công nghệ:** ESP32, INMP441, I2S, MFCC, CNN, Edge Impulse, TensorFlow Lite Micro.

---

## 🧰 Kỹ năng kỹ thuật | Technical Skills

| Nhóm kỹ năng | Công nghệ / Kiến thức |
|---|---|
| Ngôn ngữ lập trình | C, C++, Python |
| Vi điều khiển | STM32, ESP32, Arduino |
| Giao tiếp ngoại vi | UART, I2C, SPI, I2S, USB CDC |
| Embedded Systems | GPIO, ADC, PWM, Timer, Sensor Interfacing |
| Edge AI / TinyML | CNN, MFCC, Isolation Forest, Edge Impulse, TensorFlow Lite Micro |
| IoT & Backend | MQTT, WebSocket, Node.js, Express, SQLite, OTA |
| Công cụ phát triển | STM32CubeIDE, Arduino IDE, Proteus, Altium Designer, Git, GitHub |

---

## 📚 Các dự án và nghiên cứu khác | Other Projects

**RTOS Practice – Thực hành hệ điều hành thời gian thực**

- Tìm hiểu và thực hành lập trình đa nhiệm với FreeRTOS.
- Thực hành Task Scheduling và đồng bộ tài nguyên bằng Mutex.
- Mô phỏng các ứng dụng nhúng bằng Proteus.

[GitHub Repository](https://github.com/hoangngo2464-lgtm/ROTS)

**Line Following & Obstacle Avoidance Robot**

- Phát triển robot dò line và tránh vật cản sử dụng Arduino.
- Tìm hiểu ứng dụng PID Control và Kalman Filter trong điều khiển robot.

[GitHub Repository](https://github.com/hoangngo2464-lgtm/dolineweb)

---

## 🎯 Định hướng nghề nghiệp | Career Interests

Mình mong muốn phát triển chuyên sâu trong các lĩnh vực:

- Embedded Firmware Development.
- STM32 / ESP32 Microcontroller Programming.
- IoT Hardware & Firmware Integration.
- Edge AI và TinyML trên vi điều khiển.
- Embedded System Testing & Debugging.

---

## 📫 Liên hệ | Contact

- **GitHub:** [hoangngo2464-lgtm](https://github.com/hoangngo2464-lgtm)

*Cảm ơn bạn đã ghé thăm GitHub của mình! Mình luôn sẵn sàng học hỏi, chia sẻ kiến thức và tham gia phát triển các dự án kỹ thuật thực tế.*
