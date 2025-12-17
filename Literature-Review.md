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

== References ==
* {{cite journal | last1=Fu | first1=B. | last2=Boutros | first2=F. | last3=Lin | first3=C.-T. | last4=Damer | first4=N. | title=A survey on drowsiness detection– modern applications and methods | year=2024 | url=https://arxiv.org/abs/2408.12990 | access-date=}}
* {{cite journal | last1=Florez | first1=R. | last2=Palomino-Quispe | first2=F. | last3=Alvarez | first3=A. B. | last4=Coaquira-Castillo | first4=R. J. | last5=Herrera-Levano | first5=J. C. | title=A real-time embedded system for driver drowsiness detection based on visual analysis of the eyes and mouth using convolutional neural network and mouth aspect ratio | journal=[[Sensors (journal)|Sensors]] | volume=24 | issue=19 | year=2024 | url=https://www.mdpi.com/1424-8220/24/19/6261 | doi=10.3390/s24196261 }}
* {{cite journal | last1=Florian | first1=N. | last2=Popescu | first2=D. | last3=Hossu | first3=A. | title=Real-time tiredness detection system using nvidia jetson nano and opencv | journal=Procedia Computer Science | volume=242 | pages=536–543 | year=2024 | url=https://www.sciencedirect.com/science/article/pii/S1877050924018209 | note=11th International Conference on Information Technology and Quantitative Management (ITQM 2024) }}
* {{cite conference | last1=Nithiyanandam | first1=P. | last2=Sreemathy | first2=J. | last3=Pandi | first3=V. | title=Driver drowsiness detection using machine learning algorithm | date=March 2022 | pages=01–05 }}
* {{cite conference | last1=Rathod | first1=S. | last2=Mali | first2=T. | last3=Jogani | first3=Y. | last4=Faldu | first4=N. | last5=Odedra | first5=V. | last6=Barik | first6=P. K. | title=Reald3: A real-time driver drowsiness detection scheme using machine learning | book-title=2023 IEEE Wireless Antenna and Microwave Symposium (WAMS) | year=2023 | pages=1–5 }}
* {{cite journal | last1=Fouad | first1=I. A. | title=A robust and efficient eeg-based drowsiness detection system using different machine learning algorithms | journal=Ain Shams Engineering Journal | volume=14 | issue=3 | pages=101895 | year=2023 | url=https://www.sciencedirect.com/science/article/pii/S209044792200206 }}

---
*For a detailed breakdown of the mathematical models and citation list, please refer to the [Full PDF Document](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/blob/main/doc/Project_Reports/Literature_review.pdf).*