# ⚙️ Software Pipeline

This document explains the **step-by-step logic** of the driver safety system.  
The software continuously *watches the driver* and makes intelligent decisions based on visual input.

---

## 1. The Big Picture

The system operates in a continuous loop:

See → Analyze → Decide

yaml
Copy code

### See
- The camera captures a video frame.

### Analyze
- The system locates the driver’s eyes.
- Eye status is evaluated using **two parallel methods**:
  - Mathematical geometry
  - Artificial Intelligence (CNN)

### Decide
- If the eyes remain closed beyond a defined time threshold, an alarm is triggered.

---

## 2. Step-by-Step Workflow

### Step 1: Getting the Video

**What Happens**
- The system initializes the Jetson Nano camera.
- Video frames are continuously captured.

**Implementation Detail**
- Uses **GStreamer** for high-speed frame acquisition.
- Minimizes CPU load to maintain real-time performance.

---

### Step 2: Finding the Face

**What Happens**
- The system scans each frame to detect a human face.

**How It Works**
- Once a face is detected:
  - Facial **landmarks** are placed on key features:
    - Eyes
    - Nose
    - Mouth
- These landmarks precisely define eyelid positions for analysis.

---

### Step 3: The "Double-Check" Analysis

To reduce false alarms, **two independent methods** evaluate eye status simultaneously.

---

#### Method A: Geometry Check (Math-Based)

**Process**
- Measures the vertical distance between the upper and lower eyelids.

**Metric Used**
- **EAR (Eye Aspect Ratio)**

**Decision Rule**
- If the eyelid distance is below a threshold:
  - Eye is classified as **Closed**

---

#### Method B: Visual Check (AI-Based)

**Process**
- Extracts a cropped image of the eye region.
- Sends it to a trained **CNN model**.

**AI Output**
- Produces a probability score, for example:
Closed: 90%
Open: 10%

yaml
Copy code

**Decision Rule**
- If the probability of "Closed" exceeds the confidence threshold:
- Eye is classified as **Closed**

---

### Step 4: Making the Decision

**Decision Logic**
- Results from **both methods** are combined.

**Trigger Condition**
- If **EITHER**:
- Geometry Check = Closed  
**OR**
- AI Check = Closed  

→ Start a **closure timer**

---

### Alarm Activation

**Threshold**
- Eye remains in "Closed" state for **> 0.5 seconds**

**System Action**
- Driver is classified as **Drowsy**
- Triggers:
- Alert text
- Audible warning

---

## 3. Summary Flow

Camera Frame
↓
Face Detection
↓
Eye Landmark Localization
↓
+---------------------------+
| Geometry Check (EAR) |
| AI Check (CNN Prediction) |
+---------------------------+
↓
Decision Logic
↓
Timer (> 0.5s)
↓
🚨 Drowsiness Alert

yaml
Copy code

---

**Design Goal:**  
✔ Real-time  
✔ Redundant verification  
✔ Low false-positive rate  
✔ Reliable driver safety monitoring  