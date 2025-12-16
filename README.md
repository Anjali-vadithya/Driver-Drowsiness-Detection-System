# Driver Drowsiness Detection System 🚗😴

This project is a **real-time Driver Drowsiness Detection System** built using **Python and Computer Vision**.  
It detects driver fatigue by monitoring eye closure and alerts the driver using an alarm sound.

---

## Features
- Real-time face and eye detection
- Eye Aspect Ratio (EAR) based drowsiness detection
- Alarm alert when drowsiness is detected
- Works with live webcam input

---

## Technologies Used
- Python
- OpenCV
- Dlib
- SciPy
- Pygame
- Imutils

---

## Files Included
- `modify.py` – Main Python script
- `music.wav` – Alarm sound file

> ⚠️ The facial landmark model file is **not included** due to GitHub file size limits (explained below).

---

## Important Note (Required File)

This project requires the file:

**`shape_predictor_68_face_landmarks.dat`**

This file is **not included in the repository** because it exceeds GitHub’s file size limit.

### How to Download and Setup
1. Download the file from the official Dlib source:  
   http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

2. Extract the `.bz2` file to get:  
   `shape_predictor_68_face_landmarks.dat`

3. Place the extracted file in the **same folder as `modify.py`**.

⚠️ Without this file, the program will not run.

---

## How to Run
1. Install required libraries:
   ```bash
   pip install opencv-python dlib imutils scipy pygame
Run the program:

python modify.py

Use Case

Helps in preventing road accidents by alerting drivers when signs of drowsiness are detected, improving road safety in real-time.
