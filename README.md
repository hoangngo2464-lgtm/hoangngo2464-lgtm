<!-- ===================================================== -->
<!-- PROFILE README - NGO BINH HOANG                       -->
<!-- ===================================================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C2541,100:3A506B&height=200&section=header&text=NGO%20BINH%20HOANG&fontSize=40&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Embedded%20Firmware%20%7C%20IoT%20Systems%20%7C%20Edge%20AI&descAlignY=62&descSize=16" width="100%" alt="Ngô Bỉnh Hoàng"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Embedded+Firmware+Engineer+(STM32+%7C+ESP32);End-to-End+IoT+Systems+%26+Real-Time+Monitoring;Edge+AI+%26+TinyML+on+Microcontrollers;Open+to+Fresher+%2F+Intern+Opportunities" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/hoangngo2464-lgtm">
    <img src="https://img.shields.io/badge/GitHub-hoangngo2464--lgtm-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <img src="https://img.shields.io/badge/Status-Open%20to%20Work-22C55E?style=for-the-badge" alt="Open to Work"/>
  <img src="https://img.shields.io/badge/Location-Ho%20Chi%20Minh%20City-0EA5E9?style=for-the-badge" alt="Location"/>
</p>

<p align="center">
  <a href="#-about-me">About</a> •
  <a href="#-featured-projects">Projects</a> •
  <a href="#-technical-skills">Skills</a> •
  <a href="#-github-analytics">Analytics</a> •
  <a href="#-contact">Contact</a>
</p>

---

## 🧑‍💻 About Me

Final-year student in **Electronics & Industrial Informatics** at **University of Transport and Communications – Campus in Ho Chi Minh City (UTC2)**, focused on building reliable **Embedded Firmware**, **end-to-end IoT architectures**, and **Edge AI / TinyML** solutions.

- 🔧 **Embedded Firmware:** Bare-metal & RTOS development on **STM32** and **ESP32** (`C/C++`, `I2C`, `SPI`, `I2S`, `UART`, `USB CDC`, Timer/Encoder).
- 🌐 **End-to-End IoT:** Full-stack IoT integration from MCU sensors to **Node.js / WebSocket SSL** backends, **SQLite**, **Web Dashboards**, **Flutter** apps, and **OTA** updates.
- 🧠 **Edge AI & Signal Processing:** Deploying **Isolation Forest** and **CNN / MFCC (TFLite Micro)** models for real-time anomaly detection and offline voice control.
- 🎯 **Career Goal:** Seeking **Embedded Firmware / IoT / Edge AI** (Intern or Fresher) roles to contribute to real-world hardware-software products.

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚙️ 01. DriveGuard-AI (STM32)</h3>
      <p><b>Real-Time Motor Monitoring & Anomaly Detection</b></p>
      <p>Embedded monitoring system combining STM32F103 telemetry with unsupervised ML (Isolation Forest) to detect hidden motor faults beyond static threshold relays.</p>
      <ul>
        <li><b>10 Hz</b> multi-variate acquisition: voltage, current, power via <b>INA219 (I2C)</b> & RPM via <b>Timer x4 Quadrature Encoder</b>.</li>
        <li>High-speed telemetry streaming over <b>USB CDC</b> to Python pipeline.</li>
        <li>Causal sliding filter + Isolation Forest anomaly scoring.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/F1--Score-99.8%25-22C55E?style=flat-square" alt="F1 Score"/>
        <img src="https://img.shields.io/badge/Inference-6.7%20ms-0EA5E9?style=flat-square" alt="Inference"/>
        <img src="https://img.shields.io/badge/Sampling-10%20Hz-6366F1?style=flat-square" alt="Sampling"/>
      </p>
      <p>
        <code>STM32F103</code> <code>Embedded C</code> <code>Python</code> <code>I2C</code> <code>USB CDC</code> <code>Isolation Forest</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/Electric-Motor-Anomaly-Detection-on-STM32">
        <img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="View DriveGuard-AI"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>🐠 02. BECA v5.0 (Smart Aquarium IoT)</h3>
      <p><b>Full-Stack IoT System with OTA & Mobile App</b></p>
      <p>Self-hosted smart aquarium platform connecting ESP32 sensor/actuator nodes with a secure WebSocket server, web console, and Flutter app.</p>
      <ul>
        <li>Real-time <b>TDS & Turbidity</b> monitoring + automated pump/light relay control + <b>LCD 16x2 (I2C)</b>.</li>
        <li>Bidirectional <b>WSS (TLS)</b> communication authenticated via <code>DEVICE_KEY</code>.</li>
        <li><b>Node.js + Express + SQLite (WAL)</b> backend, Web Dashboard, <b>Flutter</b> app & <b>GitHub OTA</b>.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Architecture-Full--Stack%20IoT-00A98F?style=flat-square" alt="Full-Stack IoT"/>
        <img src="https://img.shields.io/badge/Firmware-OTA%20Ready-F59E0B?style=flat-square" alt="OTA Ready"/>
      </p>
      <p>
        <code>ESP32</code> <code>C++</code> <code>Node.js</code> <code>WebSocket</code> <code>SQLite</code> <code>Flutter</code> <code>OTA</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/IOT--Smart-Aquarium-IoT-System">
        <img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="View BECA"/>
      </a>
      <a href="https://hoangngo2464-lgtm.github.io/IOT--Smart-Aquarium-IoT-System/">
        <img src="https://img.shields.io/badge/Live%20Demo-Website-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ 03. Vietnamese Voice Control (TinyML)</h3>
      <p><b>Offline Keyword Spotting on ESP32</b></p>
      <p>On-device Vietnamese voice command recognition controlling hardware actuators with zero internet dependency during inference.</p>
      <ul>
        <li>Digital audio capture via <b>INMP441 MEMS Mic (I2S)</b>.</li>
        <li>Audio preprocessing + <b>MFCC</b> feature extraction & <b>CNN</b> training on Edge Impulse.</li>
        <li>4-class classification (<code>ON_LIGHT</code>, <code>OFF_LIGHT</code>, <code>UNKNOWN</code>, <code>NOISE</code>) via <b>TFLite Micro</b>.</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Accuracy-87.2%25-0EA5E9?style=flat-square" alt="Accuracy"/>
        <img src="https://img.shields.io/badge/Weighted%20F1-0.92-22C55E?style=flat-square" alt="Weighted F1"/>
        <img src="https://img.shields.io/badge/Inference-110%20ms-F97316?style=flat-square" alt="Inference"/>
      </p>
      <p>
        <code>ESP32</code> <code>I2S</code> <code>MFCC</code> <code>CNN</code> <code>Edge Impulse</code> <code>TFLite Micro</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/tinyml-vietnamese-voice-recognition">
        <img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="View TinyML"/>
      </a>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 04. Autonomous Line-Following Robot</h3>
      <p><b>PID Motion Control & Obstacle Avoidance</b></p>
      <p>Mobile robot platform capable of high-speed line tracking combined with real-time obstacle detection and sensor filtering.</p>
      <p align="center">
        <a href="https://github.com/hoangngo2464-lgtm/dolineweb">
          <img src="https://raw.githubusercontent.com/hoangngo2464-lgtm/dolineweb/main/ANH.jpg" width="47%" alt="Robot Top View"/>
          <img src="https://raw.githubusercontent.com/hoangngo2464-lgtm/dolineweb/main/ANH1.jpg" width="47%" alt="Robot Side View"/>
        </a>
      </p>
      <ul>
        <li>Closed-loop <b>PID controller</b> for smooth trajectory tracking.</li>
        <li><b>Kalman filter</b> for sensor noise reduction & obstacle avoidance logic.</li>
      </ul>
      <p>
        <code>Embedded C++</code> <code>PID Control</code> <code>Kalman Filter</code> <code>Robotics</code>
      </p>
      <a href="https://github.com/hoangngo2464-lgtm/dolineweb">
        <img src="https://img.shields.io/badge/Source%20Code-GitHub-181717?style=for-the-badge&logo=github" alt="View Robot"/>
      </a>
    </td>
  </tr>
</table>

### 📚 Additional Embedded Practice
- **[ROTS (FreeRTOS Practice)](https://github.com/hoangngo2464-lgtm/ROTS):** Multi-tasking, Task Scheduling, and Mutex synchronization on Arduino with Proteus circuit simulation.
- **[LZW Dictionary Compression (`mahoaLZW`)](https://github.com/hoangngo2464-lgtm/mahoaLZW):** Python implementation of LZW lossless data compression algorithm.

---

## 🧰 Technical Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,dart,nodejs,express,sqlite,flutter,arduino,vscode,git,github&theme=dark" alt="Tech Stack Icons"/>
</p>

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | `C` `Embedded C` `C++` `Python` `Dart` `JavaScript` |
| **MCUs & Hardware** | `STM32 (F103)` `ESP32` `Arduino` `Proteus` `Altium Designer` |
| **Protocols & Bus** | `UART` `I2C` `SPI` `I2S` `USB CDC` `WebSocket (WSS)` `MQTT` |
| **RTOS & Firmware** | `FreeRTOS` `Timers / PWM / Encoder` `OTA Updates` `Hardware Debugging` |
| **Edge AI & IoT** | `TensorFlow Lite Micro` `Edge Impulse` `Isolation Forest` `CNN / MFCC` `Node.js` `SQLite` `Flutter` |
| **Tools** | `STM32CubeIDE` `Arduino IDE` `VS Code` `Git` `GitHub` |

---

## 📊 GitHub Analytics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=hoangngo2464-lgtm&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="GitHub Statistics"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hoangngo2464-lgtm&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=hoangngo2464-lgtm&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</p>

---

## 📫 Contact

<p align="center">
  <a href="mailto:YOUR_EMAIL@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://linkedin.com/in/YOUR_LINKEDIN">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/hoangngo2464-lgtm">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

<p align="center">
  <i>Thanks for visiting! Always building, debugging, and learning. 🚀</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B132B,50:1C2541,100:3A506B&height=100&section=footer" width="100%" alt="Footer"/>
</p>
