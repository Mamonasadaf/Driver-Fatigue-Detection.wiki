## 🧩 Required Components

- **NVIDIA Jetson Nano Developer Kit (4GB)**  
  Primary computing unit for AI inference.

- **Raspberry Pi Camera Module v2**  
  Used for live video capturing.

- **MicroSD Card (32GB minimum)**  
  For OS storage and project files.

- **Power Supply (5V 4A)**  
  DC barrel jack adapter for stable power.

- **Jumper Cap**  
  To enable the DC power jack via J48 pins.

- **USB Drive**  
  To flash the OS image and boot the system.

- **GPIO Buzzer**  
  For audible drowsiness alerts.

---

## ⚙️ Setup Steps

1. **Flash OS**  
   Use a USB/SD card reader to flash the JetPack SDK to the microSD card.

2. **Configure Boot**  
   Set up the Jetson Nano to boot from the flashed image.

3. **Connect Camera**  
   Plug the Raspberry Pi v2 camera into the MIPI CSI port.

4. **Power Configuration**  
   Place the jumper cap on the J48 pins to enable DC power.

5. **Connect Buzzer**  
   Attach the buzzer leads to the appropriate GPIO pins.
