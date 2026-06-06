# Driver Drowsiness Detection System

## Overview

This project detects driver drowsiness using OpenCV and MediaPipe.

When the driver's eyes remain closed for a certain duration, the system triggers an alert.

## Technologies Used

* Python
* OpenCV
* MediaPipe
* Computer Vision

## Features

* Real-time face detection
* Eye landmark tracking
* Drowsiness detection
* Alarm alert system

## How to Run

Install dependencies:

pip install opencv-python mediapipe

Run the project:

python main.py

## Author

Vaishnavi Ganesh
## Normal Detection

![Normal Detection](images/normal_detection.png)

Driver is alert and awake. Eye Aspect Ratio (EAR) remains above the threshold.

## Drowsiness Detection

![Drowsiness Detection](images/drowsy_detection.png)

Driver's eyes remain closed for a certain duration. EAR falls below the threshold and the system generates a warning along with an alarm.
