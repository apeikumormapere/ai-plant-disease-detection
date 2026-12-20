# AI-Based Plant Disease Detection System

An artificial intelligence and machine learning project focused on detecting plant diseases in four important crops: cassava, maize, rice, and yam.

## Project Overview

This project explores the use of machine learning and computer vision to help identify plant diseases from leaf images. The aim is to support farmers and agricultural stakeholders with accessible technology for early disease identification.

## Crops Covered

- Cassava
- Maize
- Rice
- Yam

## Technologies Used

- Python
- TensorFlow
- Keras
- YOLOv8
- OpenCV
- Google Colab
- Machine Learning
- Computer Vision

## Model Development

MobileNetV2 was used for image classification experiments involving cassava, maize, and rice.

YOLOv8 was selected for the yam disease detection work.

The project includes dataset preparation, image preprocessing, model training, validation, and performance evaluation.

## Current Results

| Crop | Model | Recorded Result |
|---|---|---|
| Cassava | MobileNetV2 (fine-tuned) | 69.91% test accuracy |
| Maize | MobileNetV2 | 89.51% test accuracy |
| Rice | MobileNetV2 | Evaluation in progress |
| Yam | YOLOv8 | Training in progress |

## Project Objectives

1. Explore AI applications in agriculture.
2. Develop models for identifying crop diseases.
3. Evaluate model performance using appropriate metrics.
4. Explore how AI can support agricultural productivity.

## Project Status

The project is under active development, with model training, evaluation, and documentation progressing.

## Author

**Apeikumor Mapereotukebena**

Computer Science Student  
University of Africa, Toru-Orua, Nigeria

GitHub: https://github.com/apeikumormapere


## Model Performance

The project includes trained models for cassava, maize and rice, with ongoing work on yam disease detection.

### Evaluation Highlights

| Crop | Model | Test Accuracy |
|---|---|---:|
| Cassava | MobileNetV2 (Fine-tuned) | 69.91% |
| Maize | MobileNetV2 | 89.51% |

The cassava model improved from 66.54% to 69.91% after fine-tuning.


### Evaluation Visualisations

#### Cassava Confusion Matrix
![Cassava Confusion Matrix](results/cassava_confusion_matrix.png)

#### Fine-Tuned Cassava Confusion Matrix
![Fine-Tuned Cassava Confusion Matrix](results/cassava_finetuned_confusion_matrix.png)

#### Cassava Original vs Fine-Tuned Recall
![Cassava Recall Comparison](results/cassava_original_vs_finetuned_recall.png)

#### Maize Confusion Matrix
![Maize Confusion Matrix](results/maize_confusion_matrix.png)

#### Rice Confusion Matrix
![Rice Confusion Matrix](results/rice_confusion_matrix.png)


### Repository Structure

```text
ai-plant-disease-detection/
│
├── reports/
│   ├── cassava_model_metadata.json
│   └── yam_validation_report.json
│
├── results/
│   ├── cassava_confusion_matrix.png
│   ├── cassava_finetuned_confusion_matrix.png
│   ├── cassava_original_vs_finetuned_recall.png
│   ├── maize_confusion_matrix.png
│   └── rice_confusion_matrix.png
│
├── README.md
└── .gitignore
```

### Project Status

This is an ongoing practical machine learning project. Development includes dataset preparation, model training, evaluation and improvement across four crops.

### Author

**Apeikumor Mapereotukebena**

Computer Science Student  
University of Africa, Toru-Orua, Nigeria

GitHub: https://github.com/apeikumormapere
