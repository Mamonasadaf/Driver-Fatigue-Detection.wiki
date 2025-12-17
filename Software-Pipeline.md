⚙️ Software Pipeline
This page explains the step-by-step logic of our driver safety system. The software is designed to "watch" the driver and make intelligent decisions based on what it sees.

1. The Big Picture
The system works in a continuous loop: See → Analyze → Decide.

See: The camera captures a video frame.

Analyze: The computer finds the eyes and checks them using two different methods (Math & AI).

Decide: If the eyes stay closed for too long, it triggers the alarm.

2. Step-by-Step Workflow
Step 1: Getting the Video
What happens: The system turns on the Jetson Nano's camera.

The Code: It uses a special tool called "GStreamer" to grab images very quickly without slowing down the main processor.

Step 2: Finding the Face
What happens: Before it can check for drowsiness, the system needs to know where the driver is. It scans the entire image to find a face.

The Details: Once it finds a face, it places "dots" (landmarks) on key features like the eyes, nose, and mouth. This lets us know exactly where the eyelids are.

Step 3: The "Double-Check" Analysis
To prevent false alarms, we use two methods to check the eyes at the same time:

Method A: The Geometry Check (Math)

The system measures the physical distance between the top and bottom eyelids.

If the distance is very small, it assumes the eye is closed (this is called the EAR score).

Method B: The Visual Check (AI)

The system takes a tiny picture of just the eye region.

It sends this picture to our CNN (Artificial Intelligence).

The AI looks at the picture and predicts: "I am 90% sure this eye is Closed".

Step 4: Making the Decision
The Logic: The system combines the results from Method A and Method B.

The Rule: If EITHER the Math Check says "Closed" OR the AI Check says "Closed", the system starts a timer.

The Alarm: If the "Closed" state lasts longer than 0.5 seconds, the system decides the driver is drowsy and triggers the alert text/sound.