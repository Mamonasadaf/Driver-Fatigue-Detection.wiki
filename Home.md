# 🚗 Driver Fatigue Detection System Dashboard

> **Status:** 🟢 Active Development | **Phase:** Deployment & Optimization | **Platform:** NVIDIA Jetson Nano

## 🎯 Project Overview
This project implements a real-time **Driver Drowsiness Detection System** using Deep Learning and Computer Vision. Designed for embedded edge devices, it utilizes **MediaPipe FaceMesh** for landmark detection and a custom **lightweight CNN** for eye-state classification.

| Quick Stats | Value |
| :--- | :--- |
| **Target Hardware** | NVIDIA Jetson Nano (4GB) |
| **Input** | IR / RGB Camera |
| **Key Algorithms** | CNN, EAR (Eye Aspect Ratio), MAR (Mouth Aspect Ratio) |
| **Current Accuracy** | ~96% (Validation) |

## 📂 Repository Shortcuts
* **Source Code:** [View `src_code/`](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/tree/main/Drowsiness-Detection-System/src_code)
* **Documentation:** [View `doc/`](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/tree/main/Drowsiness-Detection-System/doc)
* **Datasets:** [View `data/`](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/tree/main/Drowsiness-Detection-System/data)

## 🏗 Architecture Snapshot
The system follows a multi-stage pipeline:
1.  **Frame Acquisition** (CSI/USB Cam)
2.  **Face Detection** (MediaPipe)
3.  **ROI Extraction** (Left/Right Eye)
4.  **State Classification** (CNN + Geometric Ratios)
5.  **Alert Triggering** (Audio/Visual)


*(Refer to `doc/Ongoing_Documentation/Flow_diagram.png` for the full schematic)*