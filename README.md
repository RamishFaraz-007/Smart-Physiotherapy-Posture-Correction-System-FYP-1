# Smart Physiotherapy and Posture Correction System (FYP-I)

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Raspberry%20Pi%205%20(8GB)-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi 5" />
  <img src="https://img.shields.io/badge/Pose%20Estimation-MediaPipe%20BlazePose-0097A7?style=flat-square" alt="MediaPipe BlazePose" />
  <img src="https://img.shields.io/badge/ML-TFLite%20LSTM-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow Lite" />
  <img src="https://img.shields.io/badge/GUI-PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt5" />
  <img src="https://img.shields.io/badge/Database-SQLite3%20(Offline)-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite3" />
</p>

An offline, standalone embedded **edge-AI physiotherapy and posture correction assistant** built around a **Raspberry Pi 5** and 7-inch touchscreen LCD. This Final Year Project (FYP-I) combines real-time computer vision, machine learning, and physiological monitoring to deliver personalized exercise guidance and corrective feedback with **complete local privacy and zero cloud dependency**.

---

## Key Features

- **Personalized Onboarding & BMI Recommendations** — Computes user BMI from height and weight upon registration and recommends tailored exercise routines.
- **Real-Time Pose Estimation** — Uses **MediaPipe BlazePose** (33 full-body keypoints) to calculate joint angles and validate posture against reference thresholds.
- **Multi-Modal Corrective Feedback** — Triggers instant visual alerts, reference demonstration videos, and offline voice notifications (`pyttsx3`) when form slips.
- **Automated Rep Counting & Calorie Tracking** — On-device **TensorFlow Lite LSTM** model classifies and counts repetitions while tracking estimated calories in real time.
- **Safety Monitoring** — **MAX30102** PPG sensor monitors heart rate (BPM) and SpO2, issuing rest alerts when BPM exceeds 85% of estimated max heart rate (`220 - age`).
- **Supplementary Motion Sensing** — Optional **MPU6050** 6-axis IMU assists during exercises where camera visibility is partially occluded.
- **Privacy-First Local Storage** — All user profiles, BMI records, and session history are stored locally in **SQLite3**.

---

## System Architecture

The architecture is structured across four layers:

1. **Input Layer** — Logitech C270 USB HD webcam (live video), MAX30102 heart-rate/SpO2 sensor (I2C), MPU6050 6-axis IMU (I2C, supplementary), and 7-inch touchscreen LCD.
2. **Processing Core (Raspberry Pi 5 — 8 GB)** — Concurrent Python modules for PyQt5 GUI, BlazePose pose estimation, TFLite LSTM rep classification, BMI/calorie/heart-rate logic, and SQLite3 database management.
3. **Output Layer** — Touchscreen GUI & live feed, posture alert pop-ups, demo video playback, real-time rep/calorie stats, and USB speaker voice alerts.
4. **Storage & Power** — 64 GB Class 10 microSD card (OS, models, demo videos, database) powered via 5V/5A USB-C supply.

---

## Hardware & Software Stack

### Hardware Components
- Raspberry Pi 5 (8 GB RAM)
- 7-Inch Official Raspberry Pi Touchscreen LCD
- Logitech C270 HD USB Webcam
- MAX30102 Heart Rate & SpO2 Sensor Module (I2C)
- MPU6050 6-Axis IMU Module (I2C, supplementary)
- USB Mini Speaker (ALSA audio output)
- 64 GB SanDisk Class 10 / UHS-I microSD Card

### Software Stack

| Purpose | Tool / Library | Role |
| :--- | :--- | :--- |
| GUI Framework | `PyQt5` | Touchscreen interface: login, BMI, split-screen session view |
| Pose Estimation | `MediaPipe BlazePose` | Real-time 33-keypoint skeleton extraction |
| Computer Vision | `OpenCV (cv2)` | Frame capture, BGR→RGB conversion, rendering |
| ML / Rep Counting | `TensorFlow Lite (LSTM)` | On-device repetition classification & counting |
| Database | `SQLite3` | Offline user profiles, BMI records, session history |
| Heart Rate Sensor | `smbus2` | Reads raw PPG waveform from MAX30102 over I2C |
| IMU Sensor | `mpu6050` | Reads accelerometer/gyroscope data over I2C |
| Voice Feedback | `pyttsx3` | Offline text-to-speech posture and rest alerts |
| Numerical Compute | `NumPy` | Joint angle trigonometry & signal processing |
| Operating System | `Raspberry Pi OS` | Debian-based Linux managing hardware interfaces |

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Project_Report.pdf` | Full FYP-I report (Introduction, Literature Review, Methodology, System Architecture) |
| `FYP-1_Project_ID_C2312_ .pptx` | FYP-I presentation deck (Project ID: C2312) |

---

## Project Team

**BS Computer Engineering (Session 2023–2027)**  
Department of Electrical Engineering, Faculty of Engineering — **Air University, Islamabad**

- **Saim Ali Riaz** (230652)
- **M. Ramish Faraz** (230660)
- **M. Ahmad Nadeem** (230676)

**Supervisors**
- **Supervisor:** Dr. Ayesha Salman (HOD – Computer Engineering)
- **Co-supervisor:** Engr. Ayesha Sadiq (Lecturer)
