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
1.  *Driver Drowsiness Detection System*, [Author Name], 2024.
2.  *Real-time Eye Blink Detection using Facial Landmarks*, Soukupová and Čech, 2016.
3.  [Include other references from your bibliography here]

---
*For a detailed breakdown of the mathematical models and citation list, please refer to the [Full PDF Document](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/blob/main/Drowsiness-Detection-System/doc/Project_Reports/Literature_review.pdf).*