# Real-Time Face Detection Using OpenCV

## Overview
This project implements real-time face detection using Python and OpenCV. It captures video through a webcam and detects human faces using the Haar Cascade Classifier.

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifier

## Features
- Captures live video using the system webcam.
- Converts video frames into grayscale for face detection.
- Detects faces using the Haar Cascade Classifier.
- Draws rectangular bounding boxes around detected faces.
- Displays the detected faces in real time.

## Working
1. Loads the Haar Cascade frontal face detection XML file.
2. Initializes the webcam using OpenCV.
3. Captures video frames continuously.
4. Converts each frame into grayscale.
5. Applies the Haar Cascade Classifier to detect faces.
6. Draws rectangles around detected faces.
7. Press the ESC key to exit the application.

## Installation

Install OpenCV using pip:

```bash
pip install opencv-python
```

## How to Run

```bash
python "day 3 face capture.py"
```

Make sure your webcam is connected and the Haar Cascade XML file is available in the working directory.

## Author
Sreelakshmi Pyarikesh
