# Ngô Bỉnh Hoàng

**Sinh viên năm cuối ngành Điện tử – Tin học Công nghiệp**  
Trường Đại học Giao thông Vận tải – Phân hiệu tại TP. Hồ Chí Minh (UTC2)  
**Định hướng nghề nghiệp:** Embedded Firmware Engineer · IoT Developer · Edge AI (Intern / Fresher)  
**Khu vực:** TP. Hồ Chí Minh | **GitHub:** [github.com/hoangngo2464-lgtm](https://github.com/hoangngo2464-lgtm)

[Giới thiệu](#-giới-thiệu) • [Dự án tiêu biểu](#-dự-án-tiêu-biểu) • [Kỹ năng chuyên môn](#-kỹ-năng-chuyên-môn) • [Dự án khác](#-dự-án-khác) • [Liên hệ](#-liên-hệ)

---

## 👋 Giới thiệu

Mình là sinh viên ngành **Điện tử – Tin học Công nghiệp**, tập trung vào lập trình **Firmware cho vi điều khiển**, xây dựng **hệ thống IoT hoàn chỉnh (End-to-End)** và triển khai **AI trên thiết bị biên (Edge AI / TinyML)**.

- **Lập trình nhúng (Embedded Firmware):** Phát triển firmware trên **STM32** và **ESP32** bằng `C/C++`, làm việc trực tiếp với ngoại vi và chuẩn giao tiếp `I2C`, `SPI`, `I2S`, `UART`, `USB CDC`, Timer/Encoder.
- **Hệ thống IoT:** Kết nối phần cứng với Backend (`Node.js`, `Express`, `WebSocket SSL`, `SQLite`), giao diện Web Dashboard, ứng dụng di động `Flutter` và cập nhật firmware từ xa (`OTA`).
- **Edge AI & Xử lý tín hiệu:** Ứng dụng `Isolation Forest`, `MFCC + CNN` và `TensorFlow Lite Micro` cho bài toán phát hiện bất thường và nhận dạng giọng nói offline trên vi điều khiển.
- **Mục tiêu:** Tìm kiếm cơ hội **Thực tập sinh / Fresher Embedded hoặc IoT** để tham gia phát triển sản phẩm thực tế và nâng cao năng lực kỹ thuật.

---

## 🚀 Dự án tiêu biểu

### 1. DriveGuard-AI — Giám sát động cơ & Phát hiện bất thường (STM32)
> **Kho lưu trữ:** [Electric-Motor-Anomaly-Detection-on-STM32](https://github.com/hoangngo2464-lgtm/Electric-Motor-Anomaly-Detection-on-STM32)

Hệ thống nhúng thời gian thực giám sát trạng thái vận hành động cơ điện và phát hiện sớm các lỗi ẩn bằng mô hình học máy không giám sát (**Isolation Forest**), khắc phục hạn chế của phương pháp ngắt ngưỡng tĩnh truyền thống.

- **Thu thập dữ liệu 10 Hz:** Đo điện áp, dòng điện, công suất qua cảm biến **INA219** (giao tiếp `I2C`) và tốc độ quay (RPM) từ **Quadrature Encoder** qua `Timer` phần cứng chế độ x4.
- **Truyền dữ liệu & Suy luận:** Truyền telemetry qua `USB CDC` từ **STM32F103** sang **Python**, kết hợp bộ lọc trượt nhân quả và mô hình Isolation Forest.
- **Kết quả đạt được:** `F1-Score 99.8%` | Thời gian suy luận `6.7 ms` | Tần số lấy mẫu `10 Hz`.
- **Công nghệ:** `STM32F103` `Embedded C` `Python` `I2C` `USB CDC` `Timer/Encoder` `Isolation Forest`

---

### 2. BECA v5.0 — Hệ thống Hồ cá Thông minh (Full-Stack IoT)
> **Kho lưu trữ:** [IOT--Smart-Aquarium-IoT-System](https://github.com/hoangngo2464-lgtm/IOT--Smart-Aquarium-IoT-System) | **Live Demo:** [hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System](https://hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System/)

Hệ thống IoT tự vận hành kết nối nút phần cứng **ESP32** với máy chủ tự lưu trữ (Self-Hosted Server), giao diện quản trị Web, ứng dụng di động và cơ chế cập nhật firmware qua mạng.

- **Phần cứng & Firmware (ESP32):** Đọc cảm biến **TDS** và **độ đục nước**, điều khiển relay máy bơm/đèn và hiển thị trạng thái lên **LCD 16x2 (I2C)**.
- **Truyền thông & Backend:** Giao tiếp 2 chiều **WebSocket SSL (WSS)** xác thực bằng `DEVICE_KEY`; Backend xây dựng trên **Node.js + Express + SQLite (WAL Mode)**.
- **Ứng dụng & Bảo trì:** Tích hợp **Web Dashboard**, ứng dụng **Flutter** và cơ chế **OTA** tải firmware `.bin` trực tiếp từ GitHub.
- **Công nghệ:** `ESP32` `C++` `Node.js` `Express` `WebSocket (WSS)` `SQLite` `Flutter` `OTA`

---

### 3. Nhận dạng giọng nói tiếng Việt Offline bằng TinyML (ESP32)
> **Kho lưu trữ:** [tinyml-vietnamese-voice-recognition](https://github.com/hoangngo2464-lgtm/tinyml-vietnamese-voice-recognition)

Hệ thống nhận dạng câu lệnh giọng nói tiếng Việt và điều khiển thiết bị trực tiếp trên **ESP32-WROOM-32E**, hoạt động hoàn toàn offline không cần kết nối Internet khi suy luận.

- **Thu âm & Tiền xử lý:** Thu âm thanh số từ microphone **INMP441** qua giao tiếp `I2S`, trích xuất đặc trưng **MFCC**.
- **Mô hình & Triển khai:** Huấn luyện mạng **CNN** trên **Edge Impulse** và triển khai lên ESP32 bằng **TensorFlow Lite Micro** để phân loại 4 lớp (`ON_LIGHT`, `OFF_LIGHT`, `UNKNOWN`, `NOISE`).
- **Kết quả đạt được:** Độ chính xác tập test `87.2%` | `Weighted F1-Score 0.92` | Thời gian suy luận `110 ms`.
- **Công nghệ:** `ESP32` `I2S` `INMP441` `MFCC` `CNN` `Edge Impulse` `TensorFlow Lite Micro`

---

### 4. Robot dò line & né vật cản (PID + Bộ lọc Kalman)
> **Kho lưu trữ:** [dolineweb](https://github.com/hoangngo2464-lgtm/dolineweb)

Mô hình robot di động tự hành bám theo vạch dẫn đường kết hợp phát hiện và tránh vật cản theo thời gian thực.

- **Điều khiển chuyển động:** Áp dụng bộ điều khiển vòng kín **PID** giúp robot bám line ổn định và mượt ở tốc độ cao.
- **Xử lý tín hiệu:** Ứng dụng **bộ lọc Kalman** để giảm nhiễu cảm biến và kết hợp logic né vật cản.
- **Công nghệ:** `Embedded C++` `PID Control` `Kalman Filter` `Robotics`

---

## 🧰 Kỹ năng chuyên môn

| Nhóm kỹ năng | Công nghệ & Công cụ |
| :--- | :--- |
| **Ngôn ngữ lập trình** | `C` `Embedded C` `C++` `Python` `Dart` `JavaScript` |
| **Vi điều khiển & Phần cứng** | `STM32 (F103)` `ESP32` `Arduino` `Proteus` `Altium Designer` |
| **Giao thức & Ngoại vi** | `UART` `I2C` `SPI` `I2S` `USB CDC` `WebSocket (WSS)` `MQTT` `Timer / PWM / Encoder` |
| **RTOS & Hệ thống nhúng** | `FreeRTOS` `Task Scheduling` `Mutex` `OTA Updates` `Hardware Debugging` |
| **IoT & Edge AI** | `Node.js` `Express` `SQLite` `Flutter` `TensorFlow Lite Micro` `Edge Impulse` `Isolation Forest` |
| **Công cụ phát triển** | `STM32CubeIDE` `Arduino IDE` `VS Code` `Git` `GitHub` |

---

## 📚 Dự án khác

- **[ROTS — Thực hành FreeRTOS](https://github.com/hoangngo2464-lgtm/ROTS):** Thực hành đa nhiệm, lập lịch tác vụ (Task Scheduling) và đồng bộ dữ liệu bằng Mutex với FreeRTOS trên Arduino, mô phỏng trên Proteus.
- **[mahoaLZW — Mã hóa từ điển LZW](https://github.com/hoangngo2464-lgtm/mahoaLZW):** Cài đặt thuật toán nén dữ liệu không mất mát LZW bằng Python.

---

## 📫 Liên hệ

- **GitHub:** [https://github.com/hoangngo2464-lgtm](https://github.com/hoangngo2464-lgtm)
- **Email:** `YOUR_EMAIL@gmail.com` *(cập nhật email của bạn tại đây)*
- **LinkedIn:** `YOUR_LINKEDIN_URL` *(cập nhật hoặc xóa dòng này nếu chưa dùng)*

*Cảm ơn bạn đã ghé thăm hồ sơ GitHub của mình!*
