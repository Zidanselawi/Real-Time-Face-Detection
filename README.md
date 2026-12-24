# Real-Time Face Detection with MediaPipe & OpenCV

A computer vision project that detects faces in video streams using **MediaPipe Face Detection** and **OpenCV**. It includes a basic detection script and a reusable `FaceDetector` class for integrating face detection into other Python applications.

## Features

- Face detection using MediaPipe.
- Bounding-box annotations around detected faces.
- Detection confidence scores.
- Custom corner-style bounding-box visualization.
- Real-time FPS display.
- Reusable `FaceDetector` class.
- Video-based examples and webcam integration through OpenCV.

## Technology Stack

- Python
- OpenCV
- MediaPipe

## Project Structure

```text
Real-Time-Face-Detection/
├── FaceDetectionBasics.py
├── FaceDetectionModule.py
├── requirements.txt
├── .gitignore
└── Videos/
    ├── 1.mp4
    ├── 2.mp4
    ├── 3.mp4
    ├── 4.mp4
    ├── 5.mp4
    ├── 6.mp4
    ├── 7.mp4
    ├── 8.mp4
    └── 9.mp4
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/Real-Time-Face-Detection.git
   cd Real-Time-Face-Detection
   ```

2. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the basic face detection example:

```bash
python FaceDetectionBasics.py
```

This script processes `Videos/9.mp4` and displays detected faces with bounding boxes, confidence scores, and FPS.

Run the reusable module demonstration:

```bash
python FaceDetectionModule.py
```

The module demonstration processes `Videos/8.mp4` using the `FaceDetector` class.

## Using the FaceDetector Class

The `FaceDetector` class can also be imported into another Python script. For example, the following snippet uses a webcam as the video source:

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

- The frame with face annotations (when drawing is enabled).
- A list of detected faces, each containing its bounding-box coordinates and confidence score.

## How It Works

1. Capture a frame from a video source using OpenCV.
2. Convert the frame from BGR to RGB.
3. Process the frame with MediaPipe Face Detection.
4. Extract the detected face bounding boxes and confidence scores.
5. Draw the annotations and display the processed frame.

## Author

**Zidan Selawi**

GitHub: [@Zidanselawi](https://github.com/Zidanselawi)
