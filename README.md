# Traffic Sign Detection and Classification Using Convolutional Neural Networks

## Overview

Driver-assistance systems (ADAS) and autonomous vehicles rely on accurately detecting and classifying traffic signs under varying distances, angles, and lighting conditions. This project implements and compares three deep learning pipelines for **detecting, localizing, and classifying traffic signs**:

1. **YOLOv8 (only)** - a single model performs detection, localization, and classification.
2. **YOLOv8 + ResNet18** - YOLOv8 detects and localizes the sign; the cropped region is classified by a ResNet18 model fine-tuned via transfer learning.
3. **YOLOv8 + EfficientNet-B0** - same pipeline as above, using EfficientNet-B0 as the classifier.

All three approaches were integrated and evaluated on a real dashcam video to assess real-world applicability.

## Datasets

- **[GTSDB](https://www.kaggle.com/datasets/icebearogo/german-traffic-sign-detection-gtsdb-dataset)** - 900 annotated road scene images, used to train YOLOv8 for detection/localization.
- **[GTSRB](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)** - ~50,000 cropped sign images across 43 classes, used to train/evaluate the ResNet18 and EfficientNet-B0 classifiers.
- A custom dashcam video clip for final real-world testing.

## Evaluation

- Detection: mAP, Precision, Recall
- Classification: Accuracy, Precision/Recall/F1-score, Confusion matrix
- Comparative analysis of all three pipelines on the dashcam footage

## Tech stack

Python · PyTorch · Torchvision · Ultralytics YOLOv8 · OpenCV · NumPy · Matplotlib / Seaborn · Kaggle Notebooks

## Notebooks

| Notebook | Description |
|---|---|
| [1. YOLO-only approach](https://www.kaggle.com/code/milotrii/detekcija-i-klasifikasija-saobra-ajnih-znakova-1) | Training and evaluating YOLOv8 for standalone detection + classification |
| [2. ResNet18 & EfficientNet-B0 classifiers](https://www.kaggle.com/code/milotrii/detekcija-i-klasifikasija-saobra-ajnih-znakova-2) | Transfer learning on GTSRB dataset|
| [3. Integration & evaluation](https://www.kaggle.com/code/milotrii/detekcija-i-klasifikasija-saobra-ajnih-znakova-3) | Combining detection + classification, pipeline comparison, dashcam testing |

## 👤 Author

| Name and Surname | Index Number | Department | Module |
| :--- | :--- | :--- | :--- |
| **Miloš Trišić** | RA 39/2023 | Computing and Control | Applied Computer Science and Informatics |

## 📄 License

This project was developed as part of the Computational Intelligence Fundamentals course at the Faculty of Technical Sciences in Novi Sad.
