
# Real-Time Object Detection Using YOLOv8

## Project Description
This project implements real-time object detection using YOLOv8, achieving [80-87]% mAP on custom dataset.

## Features
- Pre-trained COCO model (80 classes)
- Custom dataset training
- Video and image detection
- Real-time webcam inference
- Multiple export formats (ONNX, TFLite)

## Tech Stack
- YOLOv8 (Ultralytics)
- Python 3.x
- PyTorch
- OpenCV
- Google Colab

## Installation
pip install ultralytics opencv-python

Usage
---
from ultralytics import YOLO

model = YOLO('yolov8n.pt')

results = model('image.jpg')


Results
---
mAP50: [X]%

mAP50-95: [X]%

Inference Speed: [X] FPS

Future Improvements
---
Multi-object tracking

Edge deployment (Raspberry Pi)

Mobile app integration

License
---
MIT License

## PROJECT METRICS & PERFORMANCE

### Expected Performance:
- YOLOv8n: ~45 FPS on T4 GPU
- YOLOv8s: ~35 FPS on T4 GPU
- YOLOv8m: ~25 FPS on T4 GPU

### Dataset Requirements:
- Minimum: 100 images per class
- Recommended: 500+ images per class
- Train/Val/Test split: 70/20/10
---


## Resources
- Ultralytics Docs: https://docs.ultralytics.com
- Roboflow Universe: https://universe.roboflow.com
- GitHub Repo: [https://github.com/ShivSingh-17/object-detection-using-YOLOv8/tree/main]
