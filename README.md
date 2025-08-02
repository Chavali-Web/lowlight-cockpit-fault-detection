# lowlight-cockpit-fault-detection
Code and simulation-ready resources for deep learning-based fault detection in low-light cockpit videos.
# Low-Light Cockpit Fault Detection

This repository provides the complete simulation framework, dataset structure, and benchmarking pipeline for evaluating deep learning-based fault detection models in low-light cockpit video feeds.

🔗 **Project Repository**: [https://github.com/Chavali-Web/lowlight-cockpit-fault-detection](https://github.com/Chavali-Web/lowlight-cockpit-fault-detection)

---

## 🔍 Purpose

The goal of this project is to design and evaluate object detection models capable of identifying visual fault indicators—such as warning lights, text alerts, and control buttons—in cockpit panels under degraded lighting conditions. Due to the sensitivity of real cockpit data, this repository provides a reproducible, simulation-informed approach using synthetically degraded and manually annotated images.

---

## 🗂️ Dataset Structure

A custom dataset of 10,000 annotated cockpit panel images was used. Sample YOLO-format images are provided for demonstration.

```
annotated_samples/
├── sample1.jpg
├── sample1.txt   # YOLO annotation: class x_center y_center width height
├── sample2.jpg
├── sample2.txt
...
```

Each `.txt` file follows the YOLOv5 annotation format:
```
<class_id> <x_center> <y_center> <width> <height>
```

All coordinates are normalized between 0 and 1.

---

## 📁 Folder Structure

```
lowlight-cockpit-fault-detection/
│
├── annotated_samples/          # Sample labeled images (YOLO format)
├── configs/                    # Config templates for each model
│   ├── yolov5_config.yaml
│   ├── yolov7_config.yaml
│   ├── ssd_config.json
│   ├── efficientdet_d0_config.yaml
│   └── faster_rcnn_config.yaml
│
├── scripts/                    # Python scripts for processing and benchmarking
│   ├── preprocessing.py
│   ├── augmentation.py
│   └── evaluation.py
│
├── benchmarking_simulation.py  # Main script for performance simulation
├── diagrams/                   # Flowcharts and architecture illustrations
└── README.md
```

---

## 🖼️ Example Outputs

Annotated sample images show bounding boxes for:
- Red/Amber/White warning lights
- Control symbols
- Push buttons and alerts

Preprocessed and augmented variants are also provided under:
- `preprocessed_images/`
- `augmented_images/`

---

## ⚙️ How to Run Simulation Scripts

### 🔧 Prerequisites
Ensure the following Python libraries are installed:
```bash
pip install matplotlib seaborn opencv-python numpy
```

### ▶️ Run Preprocessing
```bash
python scripts/preprocessing.py
```
- Input: `input_images/`
- Output: `preprocessed_images/`

### ▶️ Run Augmentation
```bash
python scripts/augmentation.py
```
- Input: `preprocessed_images/`
- Output: `augmented_images/`

### ▶️ Simulate Evaluation Metrics
```bash
python scripts/evaluation.py
```
Outputs simulated mAP, precision, FPS, and latency for all models.

### ▶️ Generate Charts
```bash
python benchmarking_simulation.py
```
- Generates:
  - `map_comparison.png`
  - `fps_comparison.png`
  - `latency_comparison.png`
  - `radar_chart.png`
  - `confusion_matrix.png`

---

## 📌 Notes

- This repository currently contains simulation-ready resources. Full training pipelines will be added once GPU access is available.
- The dataset used in this study is partially synthetic, following ethical and operational guidelines of aviation data use.

---

## 📧 Contact

Joseph Chakravarthi Chavali  
Research Scholar, Karunya Institute of Technology and Sciences  
📧 chavalijoseph@karunya.edu.in
