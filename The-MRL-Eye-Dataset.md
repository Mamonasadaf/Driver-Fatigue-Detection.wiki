# 👁️ The MRL Eye Dataset

## Overview
We utilize the **MRL Eye Dataset**, a large-scale dataset of human eye images, specifically designed for in-the-wild drowsiness detection scenarios. This dataset is critical for training our CNN to handle diverse lighting conditions, including the Infrared (IR) spectrum used in automotive cabins.

## Dataset Structure
The dataset is located in the repository under:
`Drowsiness-Detection-System/data/MRI_Eye_dataset/`

### 1. Data Composition
* **Total Images:** ~84,000+ images.
* **Subjects:** 37 distinct individuals.
* **Conditions:**
    * **Glasses:** None, Thin, Thick.
    * **Lighting:** Normal, High reflection, Low lighting (IR environment simulation).
    * **State:** Open (1) vs. Closed (0).

### 2. File Naming Convention
The raw data uses a specific naming schema describing the image properties:
`SubjectID_ImageID_Gender_Glasses_EyeState_Reflections_Lighting.png`

| Index | Attribute | Description |
| :--- | :--- | :--- |
| **SubjectID** | `s0001` - `s0037` | Unique identifier for the person. |
| **Gender** | `0` or `1` | Male/Female. |
| **Glasses** | `0` or `1` | 0 = No glasses, 1 = Glasses present. |
| **EyeState** | `0` or `1` | **0 = Closed (Drowsy)**, **1 = Open (Alert)**. |
| **Lighting** | `0` or `1` | 0 = Bad/IR lighting, 1 = Good lighting. |

## 3. Preprocessing for Model Training
Before feeding this data into our `Eye_Classification_CNN.ipynb`, we perform the following steps:
1.  **Splitting:** Data is split into Training (80%) and Validation (20%) using `split_data.py`.
2.  **Augmentation:** We apply random rotations and intensity shifts to simulate driving vibrations and shadows.
3.  **Normalization:** Pixel values are scaled to the [0, 1] range for the PyTorch CNN.

> **Note:** The dataset uploaded to this repo may be a subset or processed version of the original [MRL Eye Dataset](http://mrl.cs.vsb.cz/eyedataset) to optimize for repository size limits.