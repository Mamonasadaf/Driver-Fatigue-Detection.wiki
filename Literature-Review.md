# 📚 Literature Review

> **Full Document:** [Download Complete Literature Review (PDF)](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/blob/main/Drowsiness-Detection-System/doc/Project_Reports/Literature_review.pdf)

## 1. Executive Summary
This project builds upon recent advancements in computer vision and edge computing to address the critical issue of driver drowsiness. Our research focused on identifying lightweight yet accurate methods suitable for embedded devices like the **NVIDIA Jetson Nano**. We analyzed three primary categories of detection: **Physiological** (EEG/ECG), **Vehicle-based** (Steering patterns), and **Behavioral** (Camera-based).

**Conclusion:** We selected a **Behavioral Hybrid Approach** combining geometric features (MediaPipe) and Deep Learning (CNN) as the most viable solution for real-time, non-intrusive monitoring.

## 2. Key Research Papers Analyzed

### A. The State-of-the-Art
* **Paper:** *AReal-Time Embedded System for Driver Drowsiness Detection
Based on Visual Analysis of the Eyes and Mouth Using
Convolutional Neural Network and Mouth Aspect Ratio*
* **Focus:** Review of modern deep learning techniques for fatigue detection.
* **Key Insight:** While end-to-end CNNs offer high accuracy, they often suffer from latency on edge devices. Hybrid models that use lightweight feature extractors (like landmarks) before classification offer a better speed/accuracy trade-off.

### B. Primary Reference Paper
* **Paper:** *Real-time Tiredness Detection System using Nvidia Jetson Nano 
and OpenCV*
* **Methodology:** Implementation of Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR).
* **Relevance:** This paper provided the mathematical foundation for our geometric calculations. It demonstrated that `EAR < 0.25` is a robust threshold for detecting microsleeps.

### C. Survey of Methodologies
* **Paper:** *A Survey on Drowsiness Detection– Modern
Applications and Methods*
* **Comparison:** Compared SVM, Random Forest, and CNN classifiers.
* **Finding:** CNNs vastly outperform traditional ML classifiers in varying lighting conditions (e.g., night driving with IR illumination), which justified our decision to train a custom CNN for the project.

## 3. Technology Gap Analysis

| Feature | Existing Commercial Systems | Our Proposed Solution |
| :--- | :--- | :--- |
| **Cost** | High (Requires specialized hardware/sensors) | **Low** (Uses off-the-shelf Webcam + Jetson Nano) |
| **Privacy** | Often cloud-based | **Edge-based** (All processing happens locally) |
| **Adaptability** | Fixed algorithms | **Trainable** (Custom CNN can be updated) |
| **Latency** | Low | **Real-time** (~15-20 FPS optimized) |

## 4. References
[1] B. Fu, F. Boutros, C.-T. Lin, and N. Damer, “A survey on drowsiness
detection– modern applications and methods,” 2024. [Online]. Available:
https://arxiv.org/abs/2408.12990
[2] R. Florez, F. Palomino-Quispe, A. B. Alvarez, R. J. Coaquira-Castillo,
and J. C. Herrera-Levano, “A real-time embedded system for driver
drowsiness detection based on visual analysis of the eyes and mouth
using convolutional neural network and mouth aspect ratio,” Sensors,
vol. 24, no. 19, 2024. [Online]. Available: https://www.mdpi.com/1424
8220/24/19/6261
[3] N. Florian, D. Popescu, and A. Hossu, “Real-time tiredness
detection
system using nvidia jetson nano and opencv,”
Procedia Computer Science, vol. 242, pp. 536–543, 2024,
11th International Conference on Information Technology and
Quantitative
Management (ITQM 2024). [Online]. Available:
https://www.sciencedirect.com/science/article/pii/S1877050924018209
[4] P. Nithiyanandam, J. Sreemathy, and V. Pandi, “Driver drowsiness detec
tion using machine learning algorithm,” 03 2022, pp. 01–05.
[5] S. Rathod, T. Mali, Y. Jogani, N. Faldu, V. Odedra, and P. K. Barik,
“Reald3: A real-time driver drowsiness detection scheme using machine
learning,” in 2023 IEEE Wireless Antenna and Microwave Symposium
(WAMS), 2023, pp. 1–5.
[6] I. A. Fouad, “A robust and efficient eeg-based drowsiness detection
system using different machine learning algorithms,” Ain Shams
Engineering Journal, vol. 14, no. 3, p. 101895, 2023. [Online]. Available:
https://www.sciencedirect.com/science/article/pii/S209044792200206

---
*For a detailed breakdown of the mathematical models and citation list, please refer to the [Full PDF Document](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/blob/main/doc/Project_Reports/Literature_review.pdf).*