
# F1 Vehicle Detection & Tracking Pipeline 🏎️

This project implements a Computer Vision pipeline to detect and track Formula 1 cars from race footage using the state-of-the-art **YOLOv8** (You Only Look Once) architecture.

## 🎯 Objective
To process high-speed racing footage and accurately identify F1 cars while filtering out false positives (e.g., classifying debris or trackside objects as non-vehicles).

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Model:** YOLOv8 Nano (Pre-trained on COCO dataset)
* **Library:** `Ultralytics`
* **Input:** MP4 Video Footage (Race Highlights)

## ⚙️ Key Features
* **Real-time Object Detection:** Identifies multiple vehicles in a single frame.
* **Class Filtering:** Implements logic to specifically track vehicle classes (`Car`, `Truck`, `Motorcycle`) and ignore irrelevant objects like `Suitcase`, `Book`, or `Person`, which are common false positives in low-resolution F1 footage.
* **Automated Annotation:** Generates a processed video file with bounding boxes and confidence scores.

## 🚀 Installation & Usage

### 1. Prerequisites
Install the required dependencies:
```bash
pip install ultralytics
