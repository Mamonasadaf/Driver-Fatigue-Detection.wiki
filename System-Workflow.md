# ⚙️ System Workflow

The project operates on a sequential processing pipeline designed to minimize latency on the Jetson Nano.

## 1. Flow Diagram
![Flow Diagram](https://github.com/Mamonasadaf/Driver-Fatigue-Detection/blob/main/Drowsiness-Detection-System/doc/Ongoing_Documentation/Flow_diagram.png?raw=true)

## 2. Process Steps

### Step A: Landmark Detection (MediaPipe)
We extract **468 facial landmarks** in real-time. This mesh provides:
* Eye contours for cropping.
* Lip coordinates for yawning detection.
* Head pose estimation (Pitch, Yaw, Roll).

### Step B: Feature Extraction
* **EAR (Eye Aspect Ratio):** Calculated geometrically to detect rapid blinks.
* **MAR (Mouth Aspect Ratio):** Calculated to detect yawning duration.
* **ROI Cropping:** The eye regions are cropped and resized to `32x32` pixels for the CNN.

### Step C: Hybrid Classification
We use a **Voting Mechanism** to determine the final state:
1.  **Geometry Check:** Is EAR < 0.25?
2.  **CNN Check:** Does the model predict "Closed" with >80% confidence?
3.  **Temporal Filter:** Has this state persisted for > `EYE_WAIT_TIME` (e.g., 2.0 seconds)?

If all conditions are met, the **Drowsiness Alarm** is triggered.