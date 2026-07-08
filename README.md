# Deep Learning-Based Vehicle Counting and Traffic Flow Analysis

## Overview

This project presents a comprehensive deep learning pipeline for vehicle detection, counting, tracking, and traffic flow analysis. The work explores multiple state-of-the-art object detection architectures along with custom enhancements to improve detection accuracy under challenging conditions such as occlusions and dense traffic.

Beyond vehicle counting, the project performs real-time traffic analytics including vehicle tracking, velocity estimation, congestion detection, trajectory visualization, clustering-based traffic analysis, and monocular depth estimation.

The project was developed as part of the AIMS Summer Project.

---

## Features

- Fine-tuned YOLOv8 for vehicle detection
- Hyperparameter optimization for improved performance
- Custom Soft Non-Maximum Suppression (Soft-NMS)
- Custom mAP evaluation pipeline
- Instance Segmentation using Mask R-CNN
- Custom TridentNet + FPN + Faster R-CNN architecture
- Custom TridentNet + PANet + Faster R-CNN architecture
- Real-time vehicle tracking using Deep SORT
- Automatic vehicle counting
- Live traffic flow estimation
- Vehicle speed estimation
- Vehicle trajectory visualization
- Congestion detection using DBSCAN clustering
- Monocular depth estimation using MiDaS

---

## Project Pipeline

```
Video/Image
      │
      ▼
Vehicle Detection
(YOLOv8 / Mask R-CNN /
Trident Architectures)
      │
      ▼
Soft-NMS Post Processing
      │
      ▼
Deep SORT Tracking
      │
      ▼
Vehicle Counting
      │
      ├────────► Speed Estimation
      ├────────► Trajectory Plotting
      ├────────► Traffic Flow Analysis
      ├────────► Congestion Detection
      └────────► Depth Estimation
```

---

## Detection Approaches

### 1. Fine-Tuned YOLOv8

The baseline detector was built by fine-tuning pretrained YOLOv8 weights on a custom vehicle dataset. Extensive hyperparameter tuning and data augmentation were performed to maximize detection accuracy.

Key improvements include:

- AdamW optimizer
- Cosine learning rate scheduling
- Mosaic augmentation
- CutMix augmentation
- Automatic Mixed Precision (AMP)
- Dropout regularization

---

### 2. Soft Non-Maximum Suppression

Traditional NMS often removes valid detections when vehicles overlap.

To improve recall in crowded traffic scenes:

- Standard NMS was disabled
- Custom Gaussian Soft-NMS was implemented
- Raw detections were re-ranked instead of discarded
- Custom evaluation metrics were introduced for more realistic performance assessment

This significantly improved handling of:

- Occluded vehicles
- Dense traffic
- Small objects

---

### 3. Instance Segmentation

A Mask R-CNN model with a ResNet-50 + FPN backbone was trained to generate instance masks for each vehicle.

Advantages include:

- Better separation of overlapping vehicles
- Reduced missed detections during occlusions
- Improved localization compared to bounding-box-only methods

---

### 4. TridentNet + FPN + Faster R-CNN

A custom architecture combining:

- TridentNet
- Feature Pyramid Network (FPN)
- Faster R-CNN

This design enables:

- Multi-scale receptive fields
- Better small-object detection
- Improved feature fusion
- Higher robustness across varying vehicle sizes

---

### 5. TridentNet + PANet + Faster R-CNN

An extension of the previous architecture where PANet replaces FPN.

Benefits include:

- Bottom-up feature aggregation
- Richer spatial information
- Improved localization
- Stronger multi-scale feature representation

---

## Traffic Flow Analysis

After vehicle detection, the project performs several real-time traffic analytics tasks.

### Vehicle Tracking

Deep SORT is used to maintain consistent vehicle identities across video frames using:

- Kalman Filtering
- Appearance embeddings
- Motion prediction

---

### Vehicle Counting

Vehicles are counted using a virtual counting line.

Each vehicle is counted exactly once when crossing the predefined region, preventing duplicate counts.

---

### Speed Estimation

Vehicle velocity is estimated from Deep SORT's Kalman Filter outputs.

Vehicles are categorized into:

- Slow
- Medium
- Fast

---

### Trajectory Visualization

Vehicle motion paths are drawn across frames to visualize:

- Driving direction
- Movement patterns
- Lane changes
- Vehicle behavior

---

### Traffic Flow Estimation

Traffic flow is computed as vehicles passing per second.

The system continuously monitors:

- Flow rate
- Vehicle density
- Potential traffic slowdowns

---

### Congestion Detection

DBSCAN clustering is applied on vehicle positions to identify:

- Congested traffic regions
- Vehicle platoons
- Outlier vehicles

---

### Depth Estimation

MiDaS monocular depth estimation is integrated to estimate relative vehicle distances from a single RGB frame.

This provides additional spatial awareness without requiring stereo cameras or LiDAR.

---

## Results

| Model | Performance |
|--------|-------------|
| Fine-Tuned YOLOv8 | mAP@0.5 = **0.9698** |
| YOLOv8 + Data Augmentation | mAP@0.5 = **0.9647** |
| YOLOv8 + Soft-NMS | MAE = **5.763%** |
| Trident + FPN + Faster R-CNN | mAP@0.5 = **0.7396** |
| Trident + PANet + Faster R-CNN | mAP@0.5 = **0.8253** |

---

## Technologies Used

### Deep Learning

- PyTorch
- Ultralytics YOLOv8
- Faster R-CNN
- Mask R-CNN
- TridentNet
- PANet
- Feature Pyramid Network (FPN)

### Computer Vision

- OpenCV
- Deep SORT
- Soft-NMS
- DBSCAN
- MiDaS

### Python Libraries

- NumPy
- OpenCV
- Torch
- torchvision
- scikit-learn
- Matplotlib

---

## Repository Structure

```
.
├── dataset/
├── models/
├── training/
├── inference/
├── tracking/
├── traffic_analysis/
├── utils/
├── results/
├── notebooks/
├── requirements.txt
└── README.md
```

---

## Future Improvements

- Multi-camera vehicle tracking
- Lane detection integration
- Traffic signal analysis
- Vehicle classification
- License plate recognition
- Edge deployment optimization
- Real-time dashboard for city-scale monitoring

---

## Applications

- Smart Cities
- Intelligent Transportation Systems
- Autonomous Driving
- Urban Traffic Monitoring
- Highway Surveillance
- Traffic Congestion Analysis
- Road Safety Analytics

---

## References

Key techniques implemented in this project are based on:

- YOLOv8 (Ultralytics)
- Faster R-CNN
- Mask R-CNN
- TridentNet
- PANet
- Deep SORT
- MiDaS
- Soft Non-Maximum Suppression

For detailed citations, refer to the project report.

---

## License

This project is intended for academic and research purposes.
