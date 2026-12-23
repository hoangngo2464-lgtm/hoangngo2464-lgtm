<!-- ===================================================== -->
<!-- PROFILE README - NGO BINH HOANG                       -->
<!-- ===================================================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C2541,100:3A506B&height=200&section=header&text=NGO%20BINH%20HOANG&fontSize=40&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Embedded%20Firmware%20%7C%20IoT%20Systems%20%7C%20Power%20Electronics%20%7C%20Edge%20AI&descAlignY=62&descSize=15" width="100%" alt="Ngô Bỉnh Hoàng"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=38BDF8&center=true&vCenter=true&width=680&lines=Embedded+Firmware+Engineer+(STM32+%7C+ESP32);Power+Electronics+%26+PCB+Design+(Altium+%7C+Proteus);X%C3%A2y+d%E1%BB%B1ng+h%E1%BB%87+th%E1%BB%91ng+IoT+t%E1%BB%AB+Firmware+%C4%91%E1%BA%BFn+App;S%E1%BA%B5n+s%C3%A0ng+cho+v%E1%BB%8B+tr%C3%AD+Intern+%2F+Fresher" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/hoangngo2464-lgtm">
    <img src="https://img.shields.io/badge/GitHub-hoangngo2464--lgtm-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <img src="https://img.shields.io/badge/Tr%E1%BA%A1ng%20th%C3%A1i-S%E1%BA%B5n%20s%C3%A0ng%20nh%E1%BA%ADn%20vi%E1%BB%87c-22C55E?style=for-the-badge" alt="Open to Work"/>
  <img src="https://img.shields.io/badge/Khu%20v%E1%BB%B1c-TP.%20H%E1%BB%93%20Ch%C3%AD%20Minh-0EA5E9?style=for-the-badge" alt="Location"/>
</p>

<p align="center">
  <a href="#-giới-thiệu">Giới thiệu</a> •
  <a href="#-dự-án-tiêu-biểu">Dự án</a> •
  <a href="#-kỹ-năng-chuyên-môn">Kỹ năng</a> •
  <a href="#-thống-kê-github">Thống kê</a> •
  <a href="#-liên-hệ">Liên hệ</a>
</p>

---

## 🧑‍💻 Giới thiệu

Mình là **Ngô Bỉnh Hoàng**, sinh viên năm cuối ngành **Điện tử – Tin học Công nghiệp** tại **Trường Đại học Giao thông Vận tải – Phân hiệu tại TP. Hồ Chí Minh (UTC2)**, định hướng phát triển chuyên sâu về **Embedded Firmware**, **Điện tử công suất & Phần cứng** và **Hệ thống IoT**.

- 🔧 **Lập trình nhúng (Embedded Firmware):** Phát triển firmware trên **STM32** và **ESP32** (`C/C++`, `I2C`, `SPI`, `I2S`, `UART`, `USB CDC`, Timer/Encoder).
- ⚡ **Điện tử công suất & Phần cứng:** Tính toán, mô phỏng (**Proteus**), thiết kế Schematic/PCB (**Altium Designer**), thi công và đo kiểm mạch nguồn DC-DC (`VOM`, `Oscilloscope`).
- 🌐 **Hệ thống IoT hoàn chỉnh:** Kết nối phần cứng với Backend **Node.js / WebSocket SSL**, **SQLite**, **Web Dashboard**, ứng dụng **Flutter** và cập nhật **OTA**.
- 🧠 **Edge AI & Xử lý tín hiệu:** Triển khai **Isolation Forest** và **CNN / MFCC (TFLite Micro)** cho bài toán phát hiện bất thường và nhận dạng giọng nói offline.
- 🎯 **Mục tiêu nghề nghiệp:** Tìm kiếm vị trí **Embedded Firmware / Kỹ thuật điện – Phần cứng / IoT (Intern hoặc Fresher)** để tham gia phát triển các sản phẩm thực tế.

---

## 🚀 Dự án tiêu biểu

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚙️ 01. DriveGuard-AI (STM32)</h3>
      <p><b>Giám sát động cơ &amp; Phát hiện bất thường thời gian thực</b></p>
      <p>Hệ thống nhúng kết hợp STM32F103 và học máy không giám sát (Isolation Forest) giúp phát hiện sớm các lỗi ẩn của động cơ, khắc phục điểm mù của rơ-le ngưỡng tĩnh.</p>
      <ul>
        <li>Thu thập dữ liệu <b>10 Hz</b>: điện áp, dòng điện, công suất qua <b>INA219 (I2C)</b> và RPM từ <b>Encoder (Timer x4)</b>.</li>
        <li>Truyền telemetry tốc độ cao qua <b>USB CDC</b> sang Python.</li>
        <li>Bộ lọc trượt nhân quả kết hợp thuật toán Isolation Forest.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/F1--Score-99.8%25-22C55E?style=flat-square" alt="F1 Score"/>
        <img src="https://img.shields.io/badge/Suy%20lu%E1%BA%ADn-6.7%20ms-0EA5E9?style=flat-square" alt="Inference"/>
        <img src="https://img.shields.io/badge/L%E1%BA%A5y%20m%E1%BA%ABu-10%20Hz-6366F1?style=flat-square" alt="Sampling"/>
      </p>
      <p>
        <code>STM32F103</code> <code>Embedded C</code> <code>Python</code> <code>I2C</code> <code>USB CDC</code> <code>Isolation Forest</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/Electric-Motor-Anomaly-Detection-on-STM32">
        <img src="https://img.shields.io/badge/Xem%20M%C3%A3%20Ngu%E1%BB%93n-GitHub-181717?style=for-the-badge&logo=github" alt="View DriveGuard-AI"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>🐠 02. BECA v5.0 (Smart Aquarium IoT)</h3>
      <p><b>Hệ thống Hồ cá Thông minh (Full-Stack IoT &amp; OTA)</b></p>
      <p>Nền tảng IoT tự vận hành kết nối nút cảm biến/chấp hành ESP32 với máy chủ tự lưu trữ, Web Console và ứng dụng di động Flutter.</p>
      <ul>
        <li>Giám sát <b>TDS &amp; độ đục nước</b>, điều khiển relay bơm/đèn và hiển thị <b>LCD 16x2 (I2C)</b>.</li>
        <li>Giao tiếp 2 chiều <b>WebSocket SSL (WSS)</b> xác thực qua <code>DEVICE_KEY</code>.</li>
        <li>Backend <b>Node.js + Express + SQLite (WAL)</b>, Web Dashboard, App <b>Flutter</b> &amp; <b>GitHub OTA</b>.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Ki%E1%BA%BFn%20tr%C3%BAc-Full--Stack%20IoT-00A98F?style=flat-square" alt="Full-Stack IoT"/>
        <img src="https://img.shields.io/badge/Firmware-H%E1%BB%97%20tr%E1%BB%A3%20OTA-F59E0B?style=flat-square" alt="OTA Ready"/>
      </p>
      <p>
        <code>ESP32</code> <code>C++</code> <code>Node.js</code> <code>WebSocket</code> <code>SQLite</code> <code>Flutter</code> <code>OTA</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/IOT--Smart-Aquarium-IoT-System">
        <img src="https://img.shields.io/badge/Xem%20M%C3%A3%20Ngu%E1%BB%93n-GitHub-181717?style=for-the-badge&logo=github" alt="View BECA"/>
      </a>
      <a href="https://hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System/">
        <img src="https://img.shields.io/badge/Live%20Demo-Website-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ 03. Bộ nguồn xung SEPIC DC-DC (UC3843N)</h3>
      <p><b>Nguồn Buck-Boost Không Đảo Cực Tính (CV / CC)</b></p>
      <p>Thiết kế, mô phỏng và thi công PCB bộ chuyển đổi DC-DC cấu trúc SEPIC điều khiển dòng điện bằng UC3843N kết hợp mạch bảo vệ quá dòng 2 mức dùng LM358.</p>
      <ul>
        <li>Tần số đóng cắt <b>102.2 kHz</b>, mạch bù dốc <b>2N3904</b> chống dao động dưới hài.</li>
        <li>Dải áp không tải <b>4.65 V – 23.6 V</b> (nguồn 12 V DC), tách mass <b>Star Ground</b>.</li>
        <li>Tải <b>10 Ω</b> kẹp ổn dòng 2 mức: <b>0.99 A (9.9 V)</b> &amp; <b>2.04 A (20.4 V)</b> (sai số ~1% so với lý thuyết).</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Vout-4.65V%20~%2023.6V-EF4444?style=flat-square" alt="Vout"/>
        <img src="https://img.shields.io/badge/Freq-102.2%20kHz-8B5CF6?style=flat-square" alt="Freq"/>
        <img src="https://img.shields.io/badge/CC%20Limit-1A%20%2F%202A-F59E0B?style=flat-square" alt="CC Limit"/>
      </p>
      <p>
        <code>UC3843N</code> <code>LM358</code> <code>SEPIC</code> <code>Altium Designer</code> <code>Proteus</code> <code>Oscilloscope</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/SEPIC-DC-DC-Converter-UC3843">
        <img src="https://img.shields.io/badge/Xem%20D%E1%BB%B1%20%C3%81n-GitHub-181717?style=for-the-badge&logo=github" alt="View SEPIC"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>🎙️ 04. Nhận dạng giọng nói tiếng Việt (TinyML)</h3>
      <p><b>Điều khiển thiết bị Offline trên ESP32</b></p>
      <p>Hệ thống nhận dạng câu lệnh giọng nói tiếng Việt trực tiếp trên ESP32-WROOM-32E, không cần kết nối Internet khi suy luận.</p>
      <ul>
        <li>Thu âm số bằng microphone <b>INMP441</b> qua giao tiếp <b>I2S</b>.</li>
        <li>Trích xuất đặc trưng <b>MFCC</b> và huấn luyện mô hình <b>CNN</b> trên Edge Impulse.</li>
        <li>Phân loại 4 lớp (<code>ON_LIGHT</code>, <code>OFF_LIGHT</code>, <code>UNKNOWN</code>, <code>NOISE</code>) bằng <b>TFLite Micro</b>.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/%C4%90%E1%BB%99%20ch%C3%ADnh%20x%C3%A1c-87.2%25-0EA5E9?style=flat-square" alt="Accuracy"/>
        <img src="https://img.shields.io/badge/Weighted%20F1-0.92-22C55E?style=flat-square" alt="Weighted F1"/>
        <img src="https://img.shields.io/badge/Suy%20lu%E1%BA%ADn-110%20ms-F97316?style=flat-square" alt="Inference"/>
      </p>
      <p>
        <code>ESP32</code> <code>I2S</code> <code>MFCC</code> <code>CNN</code> <code>Edge Impulse</code> <code>TFLite Micro</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/tinyml-vietnamese-voice-recognition">
        <img src="https://img.shields.io/badge/Xem%20M%C3%A3%20Ngu%E1%BB%93n-GitHub-181717?style=for-the-badge&logo=github" alt="View TinyML"/>
      </a>
    </td>
  </tr>
</table>

### 📚 Dự án & Thực hành khác
- **[Robot dò line & né vật cản (`dolineweb`)](https://github.com/hoangngo2464-lgtm/dolineweb):** Điều khiển vòng kín **PID** kết hợp **bộ lọc Kalman** xử lý nhiễu cảm biến và né vật cản thời gian thực.
- **[ROTS — Thực hành FreeRTOS](https://github.com/hoangngo2464-lgtm/ROTS):** Thực hành đa nhiệm, lập lịch tác vụ (Task Scheduling) và đồng bộ Mutex với FreeRTOS trên Arduino, mô phỏng trên Proteus.
- **[mahoaLZW — Mã hóa từ điển LZW](https://github.com/hoangngo2464-lgtm/mahoaLZW):** Cài đặt thuật toán nén dữ liệu không mất mát LZW bằng Python.

---

## 🧰 Kỹ năng chuyên môn

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,dart,nodejs,express,sqlite,flutter,arduino,vscode,git,github&theme=dark" alt="Tech Stack Icons"/>
</p>

| Nhóm kỹ năng | Công nghệ & Công cụ |
| :--- | :--- |
| **Ngôn ngữ lập trình** | `C` `Embedded C` `C++` `Python` `Dart` `JavaScript` |
| **Vi điều khiển & Phần cứng** | `STM32 (F103)` `ESP32` `Arduino` `Altium Designer` `Proteus` `VOM / Oscilloscope` |
| **Điện tử công suất** | `SMPS (SEPIC / Buck-Boost)` `UC3843N` `LM358` `PCB Layout (Star Ground)` `BOM` |
| **Giao thức & Ngoại vi** | `UART` `I2C` `SPI` `I2S` `USB CDC` `WebSocket (WSS)` `MQTT` `Timer / PWM / Encoder` |
| **RTOS & Firmware** | `FreeRTOS` `Task Scheduling` `Mutex` `OTA Updates` `Hardware Debugging` |
| **IoT & Edge AI** | `Node.js` `Express` `SQLite` `Flutter` `TensorFlow Lite Micro` `Edge Impulse` `Isolation Forest` |
| **Công cụ phát triển** | `STM32CubeIDE` `Arduino IDE` `VS Code` `Git` `GitHub` |

---

## 📊 Thống kê GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=hoangngo2464-lgtm&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub Statistics"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hoangngo2464-lgtm&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=hoangngo2464-lgtm&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</p>

---

## 📫 Liên hệ

<p align="center">
  <a href="mailto:hoangngo2464@gmail.com">
    <img src="https://img.shields.io/badge/Email-hoangngo2464%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/hoangngo2464-lgtm">
    <img src="https://img.shields.io/badge/GitHub-hoangngo2464--lgtm-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

<p align="center">
  <i>Cảm ơn bạn đã ghé thăm GitHub của mình! 🚀</i><br/>
  <i>Luôn học hỏi, xây dựng và hoàn thiện từng ngày.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C2541,100:3A506B&height=100&section=footer" width="100%" alt="Footer"/>
</p>
