# 🦯 Safety Signs Edge AI — Visual Recognition System for Visually Impaired People

[![iCAN 2026 Gold Medal](https://img.shields.io/badge/iCAN_2026-Gold_Medal_%F0%9F%A5%87-FFD700?style=for-the-badge)](https://www.upn.edu.pe/investigacion/proyectos/sistema-de-deteccion-y-reconocimiento-visual-de-senales-de-seguridad-para-personas)
[![KIWIE 2026 Silver Medal](https://img.shields.io/badge/KIWIE_2026-Silver_Medal_%F0%9F%A5%88-C0C0C0?style=for-the-badge)](https://www.upn.edu.pe/investigacion/proyectos/sistema-de-deteccion-y-reconocimiento-visual-de-senales-de-seguridad-para-personas)
[![Edge AI](https://img.shields.io/badge/Edge_AI-YOLOv11_+_IMX500-00B4D8?style=for-the-badge)]()

> **EN:** Offline Edge AI computer vision models for real-time detection and recognition of safety signs (Peruvian Technical Standard **NTP 399.010-1:2016**), designed for wearable smart glasses running on **Raspberry Pi + IMX500 AI Camera** to assist people with visual disabilities.
>
> **ES:** Modelos de visión por computadora *Edge AI* completamente *offline* para la detección y reconocimiento en tiempo real de señales de seguridad (**NTP 399.010-1:2016**), diseñados para lentes inteligentes portátiles con **Raspberry Pi + Cámara de IA IMX500** orientados a personas con discapacidad visual.

🔗 **Official Research Record (UPN):** [Sistema de detección y reconocimiento visual de señales de seguridad para personas con discapacidad visual](https://www.upn.edu.pe/investigacion/proyectos/sistema-de-deteccion-y-reconocimiento-visual-de-senales-de-seguridad-para-personas)

---

## 🏆 International Recognition / Reconocimientos Internacionales

- 🥇 **Gold Medal — iCAN 2026** (11th International Invention Innovation Competition in Canada, TISIAS · Entry `PE-78`)
- 🥈 **Silver Medal — KIWIE 2026** (19th Korea International Women's Invention Exposition, Seoul · Indecopi Peruvian Delegation)

---

## 🧠 Overview & Architecture / Descripción General

- **Real-time offline inference:** Runs directly on the edge without requiring cloud connectivity, ensuring low latency and privacy.
- **Safety sign classification (NTP 399.010-1:2016):** Recognizes critical safety signage (safe zones, emergency exits, electrical hazards, restricted access, fire extinguishers, stairs, flammable materials).
- **Audio & Mobile integration:** Translates visual detections into immediate Text-to-Speech (TTS) audio alerts and communicates with embedded hardware / companion mobile apps via **BLE / Socket / MQTT / HTTP**.

### Related Ecosystem Repositories / Ecosistema Relacionado
- 📡 Embedded Firmware: [`esp32cam-iot-firmware`](https://github.com/Reebotbrei/esp32cam-iot-firmware)
- 📱 BLE Companion App: [`safety-signs-ble-companion`](https://github.com/Reebotbrei/safety-signs-ble-companion)

---

## 📦 Repository Contents / Contenido del Repositorio

| Artifact | Description |
| :--- | :--- |
| `best_imx_model/` | Exported quantized model artifacts optimized for **Raspberry Pi AI Camera (Sony IMX500)** |
| `best_imx.zip` / `best_imx_model.zip` / `best_imx_modelSmollUlt.zip` | Packaged IMX500 edge deployment model checkpoints |
| `modeloV8Nano.zip` | Lightweight **YOLOv8 Nano** trained weights for edge benchmarking |

---

## 🛠️ Tech Stack / Tecnologías Utilizadas

| Layer | Technologies |
| :--- | :--- |
| **AI / Computer Vision** | Python, Ultralytics YOLOv11 / YOLOv8 Nano, OpenCV, Google Colab |
| **Edge Hardware** | Raspberry Pi, Raspberry Pi AI Camera (IMX500), Ultrasonic Sensor, ESP32-CAM |
| **Audio & Accessibility** | `pyttsx3`, `gTTS`, Flutter TTS & Haptic Alerts |
| **Communication** | BLE, Socket, MQTT, HTTP |

---

## 👤 Author / Autor

**Breider David Catashunga Peña** — Co-inventor & Edge AI / IoT Developer (Universidad Privada del Norte - UPN)  
[GitHub](https://github.com/Reebotbrei) · [LinkedIn](https://www.linkedin.com/in/breider-catashunga-ab2a8b375)
