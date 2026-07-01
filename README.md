# Real-Time Pulmonary Nodule Detection Using YOLOv8

Computer-vision project for detecting pulmonary nodules in lung CT imagery using YOLOv8. The repository demonstrates an object-detection workflow for medical imaging, including dataset preparation, model training, inference, and result visualization.

## Project Overview

Early detection of pulmonary nodules can support lung-cancer screening workflows. This project applies YOLOv8 to detect candidate nodules from CT-derived images and provides a practical baseline for real-time or near-real-time medical-image detection experiments.

## Key Work

- Prepared CT-derived nodule images and labels for YOLO training.
- Trained YOLOv8 detection models for pulmonary nodule localization.
- Evaluated detection behavior using visual outputs and experiment artifacts.
- Produced research-ready notebooks and documentation files.
- Organized model weights and YAML configuration for repeatable inference.

## Technical Focus

- Medical object detection
- YOLOv8
- CT image analysis
- Computer vision
- Model inference and visualization

## Typical Workflow

Install the core dependencies:

```bash
pip install ultralytics opencv-python matplotlib pandas numpy
```

Train a YOLOv8 model:

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.train(data="lung_nodules.yaml", epochs=50, imgsz=640)
```

Run inference:

```python
model = YOLO("best.pt")
results = model.predict(source="path/to/images", save=True)
```

## Dataset Note

Raw CT images and private/generated datasets may not be included because of size, licensing, and privacy constraints. Use the notebook/configuration files as the reproducible workflow and connect your local dataset paths before running.

## Clinical Disclaimer

This repository is for research and educational demonstrations only. It is not a validated clinical diagnostic system.
