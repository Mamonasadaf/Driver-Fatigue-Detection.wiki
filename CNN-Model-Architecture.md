# 🧠 CNN Model Architecture (High-Level)

This document describes the **high-level architecture** of the Convolutional Neural Network (CNN) used for **eye state classification** (Open vs Closed) in the driver drowsiness detection system.

The model is intentionally **lightweight** to ensure **real-time inference** on embedded hardware (Jetson Nano).

---

## 1. Model Objective

**Input**
- Cropped grayscale or RGB image of a single eye  
- Typical size: `24×24` or `32×32` pixels

**Output**
- Probability of eye state:
  - `Open`
  - `Closed`

---

## 2. Design Principles

- ⚡ Low latency (real-time performance)
- 🧠 Sufficient depth for visual discrimination
- 📉 Small parameter count (embedded-friendly)
- 🔁 Robust against lighting and pose variations

---

## 3. High-Level Architecture Overview

Input Eye Image
↓
Convolution Block 1
↓
Convolution Block 2
↓
Convolution Block 3
↓
Fully Connected Layers
↓
Softmax / Sigmoid Output

yaml
Copy code

---

## 4. Layer-by-Layer Breakdown

### 🔹 Input Layer
- Shape: `H × W × C`
- Example: `24 × 24 × 1` (grayscale)
- Pixel values normalized to `[0, 1]`

---

### 🔹 Convolution Block 1
- Convolution (small kernel, e.g. 3×3)
- Activation: **ReLU**
- Purpose:
  - Detect basic features
  - Edges, contours, eyelid boundaries

---

### 🔹 Convolution Block 2
- Convolution (increased filter count)
- Activation: **ReLU**
- Optional: **Batch Normalization**
- Purpose:
  - Learn mid-level features
  - Eye curvature, iris shape

---

### 🔹 Convolution Block 3
- Deeper convolutional filters
- Activation: **ReLU**
- Optional: **Max Pooling**
- Purpose:
  - Capture high-level patterns
  - Distinguish open vs closed eye structure

---

### 🔹 Flatten Layer
- Converts 2D feature maps into 1D vector
- Prepares features for classification

---

### 🔹 Fully Connected Layers
- Dense layer(s)
- Activation: **ReLU**
- Optional: **Dropout**
- Purpose:
  - Combine learned visual features
  - Improve generalization

---

### 🔹 Output Layer
- Dense layer with:
  - **2 neurons + Softmax**  
    *or*
  - **1 neuron + Sigmoid**
- Output:
  - Confidence score for `Closed` eye

---

## 5. Decision Interpretation

**Example Output**
Closed: 0.92
Open: 0.08

yaml
Copy code

**System Rule**
- If `P(Closed) ≥ Threshold`  
→ Eye classified as **Closed**

---

## 6. Why This Architecture Works

| Feature | Benefit |
|------|--------|
| Small input size | Fast inference |
| Shallow CNN | Low memory usage |
| ReLU activation | Efficient training |
| Softmax/Sigmoid | Clear probability output |

---

## 7. Deployment Context

- Frameworks:
  - TensorFlow Lite
  - PyTorch (TorchScript)
- Hardware:
  - NVIDIA Jetson Nano
- Inference Speed:
  - Optimized for real-time video streams

---

## 8. Summary

> This CNN is a **compact visual classifier** designed specifically for **eye state detection**, balancing accuracy and speed for embedded driver monitoring systems.

---
