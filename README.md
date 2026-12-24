# Face Detection with OpenCV and MediaPipe

A computer vision project for detecting faces in video streams using **MediaPipe Face Detection** and **OpenCV**. The project includes a basic detection example and a reusable face detection module with visual bounding-box annotations.

## Features

- Face detection powered by MediaPipe.
- Bounding boxes around detected faces.
- Detection confidence scores displayed on the video.
- Custom corner-style bounding-box annotations.
- Real-time FPS display.
- Reusable `FaceDetector` Python class.
- Video-based demonstration examples.

## Technologies

- Python
- OpenCV
- MediaPipe

## Project Structure

```text
Real-Time-Face-Detection/
├── FaceDetectionBasics.py
├── FaceDetectionModule.py
└── Videos/
    ├── 1.mp4
    ├── 2.mp4
    ├── ...
    └── 9.mp4
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Real-Time-Face-Detection.git
   cd Real-Time-Face-Detection
   ```

2. Install the dependencies:

   ```bash
   pip install opencv-python mediapipe
   ```

## Usage

### Basic Face Detection

Run the basic detection example:

```bash
python FaceDetectionBasics.py
```

This example processes a video and displays detected faces with bounding boxes, confidence scores, and FPS.

### Face Detection Module

Run the module demonstration:

```bash
python FaceDetectionModule.py
```

The module provides a reusable `FaceDetector` class.

## Using the FaceDetector Class

Import the detector into another Python script:

```python
import cv2
from FaceDetectionModule import FaceDetector

detector = FaceDetector()

cap = cv2.VideoCapture(0)

while True:
    success, frame = cap.read()

    if not success:
        break

    frame, faces = detector.findFaces(frame)

    cv2.imshow("Face Detection", frame)

    if cv2.waitKey(1) & 0xFF == ord("q"):
        break

cap.release()
cv2.destroyAllWindows()
```

The `findFaces()` method returns:
- The image with face annotations.
- A list containing each detected face's bounding box and confidence score.

## Demo Videos

The `Videos/` directory contains the video samples used by the project examples.

## Author

**Zidan Selawi**

GitHub: [@Zidanselawi](https://github.com/Zidanselawi)
