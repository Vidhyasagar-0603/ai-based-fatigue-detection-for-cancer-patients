# Driver Fatigue Detection System

## Overview

The Driver Fatigue Detection System is an AI-powered computer vision application that monitors a driver's facial features in real time to detect signs of drowsiness and fatigue. Using a webcam and deep learning techniques, the system analyzes eye closure, blinking patterns, and yawning frequency. When fatigue is detected, an alert is generated to help prevent road accidents.

This project aims to improve road safety by providing an intelligent driver monitoring solution that can be integrated into smart vehicles and transportation systems.

---

## Objectives

The primary objective of this project is to detect driver fatigue in real time and provide timely alerts to reduce the risk of accidents caused by drowsy driving.

---

## Features

- Real-time driver monitoring
- Eye blink detection
- Eye Aspect Ratio (EAR) analysis
- Yawn detection
- Drowsiness alert system
- Live webcam support
- High detection accuracy
- Low-latency processing

---

## Technologies Used

- Python
- OpenCV
- MediaPipe / Dlib
- NumPy
- TensorFlow or PyTorch (if applicable)
- Pygame (for alarm sound)

---

## Project Structure

```
Driver-Fatigue-Detection/
│
├── main.py
├── detector.py
├── alarm.py
├── requirements.txt
├── README.md
├── models/
├── images/
│   ├── architecture.png
│   ├── dashboard.png
│   └── detection.png
└── assets/
```

---

## System Architecture

```
          Webcam
             │
             ▼
      Video Capture
             │
             ▼
     Face Detection
             │
             ▼
 Facial Landmark Detection
             │
             ▼
 Eye and Mouth Analysis
             │
             ▼
 Fatigue Detection Algorithm
             │
      ┌──────┴──────┐
      ▼             ▼
 Display Status   Alarm Alert
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/Vidhyasagar-0603/Driver-Fatigue-Detection.git
```

### Navigate to the Project Directory

```bash
cd Driver-Fatigue-Detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

```bash
python main.py
```

---

## Required Python Packages

```
opencv-python
mediapipe
numpy
pygame
scipy
```

Install manually if required:

```bash
pip install opencv-python mediapipe numpy pygame scipy
```

---

## Screenshots

### Driver Monitoring

(Add screenshot here)

### Fatigue Detection

(Add screenshot here)

### Alert System

(Add screenshot here)

---

## Applications

- Driver safety systems
- Smart vehicles
- Fleet management
- Public transportation
- Commercial vehicle monitoring
- Automotive safety research

---

## Future Enhancements

- Mobile application integration
- Cloud-based monitoring dashboard
- GPS location tracking
- SMS and email notifications
- Driver attendance and analytics
- Raspberry Pi implementation
- Night vision support

---

## Results

- Real-time fatigue detection
- Accurate eye closure and yawn analysis
- Instant audio alerts
- Improved driver safety

---

## Author

Vidhya Sagar sundar

B.E. Electronics and Communication Engineering

K. Ramakrishnan College of Technology

---

## License

This project is licensed under the MIT License.
