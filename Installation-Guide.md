# 💻 Installation Guide

## 📦 Software Requirements

- **JetPack SDK**  
  Base operating system and NVIDIA hardware drivers.

- **OpenCV (with GStreamer support)**  
  Required for the camera pipeline used in the application.

- **MediaPipe**  
  Used for face mesh and facial landmark detection.

- **PyTorch & Torchvision**  
  NVIDIA-optimized versions for CNN inference on Jetson Nano.

- **Python Dependencies**  
  `numpy`, `math`, and other required Python libraries.

---

## 🧪 Installation Steps

1. **Initialize System**  
   Complete the Ubuntu first-boot setup and update system packages.

2. **Install Libraries**  
   Install MediaPipe and the Jetson-compatible versions of PyTorch and Torchvision.

3. **Configure Permissions**  
   Add the current user to the `video` group to enable camera access.

4. **Model Deployment**  
   Place the `eye_cnn_nano.pth` model file in the project directory.

5. **Set Power Mode**  
   Configure the Jetson Nano to **10W performance mode** for maximum inference speed.
