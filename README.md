# Diabetic Retinopathy Severity Classification

### Deep Learning-Based Retinal Image Classification

## Project Overview

Diabetic Retinopathy (DR) is an eye disease caused by diabetes that affects the blood vessels in the retina. Early detection and accurate classification can help identify the severity of the disease and support timely medical attention.

This project explores deep learning-based techniques to classify Diabetic Retinopathy severity using retinal fundus images. Multiple pre-trained Convolutional Neural Network (CNN) architectures are explored, along with a hybrid feature extraction approach.

## Problem Statement

Manual examination of retinal fundus images requires specialized medical expertise and can be time-consuming. This project explores automated image classification techniques to identify different stages of Diabetic Retinopathy using deep learning.

## Objectives

- Develop a deep learning-based retinal image classification approach.
- Explore multiple pre-trained CNN architectures.
- Extract meaningful features from retinal fundus images.
- Experiment with hybrid feature extraction techniques.
- Classify images into five Diabetic Retinopathy severity levels.
- Evaluate model performance using classification metrics.

## Dataset

**Dataset:** APTOS 2019 Blindness Detection

The project uses retinal fundus images from the APTOS 2019 dataset.

The classification task contains five severity levels:

| Class | Severity Level |
|---|---|
| 0 | No Diabetic Retinopathy |
| 1 | Mild |
| 2 | Moderate |
| 3 | Severe |
| 4 | Proliferative Diabetic Retinopathy |

Dataset source: [APTOS 2019 Blindness Detection – Kaggle](https://www.kaggle.com/competitions/aptos2019-blindness-detection)

## Technologies Used

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Image Processing:** OpenCV, Pillow
- **Data Processing:** NumPy, Pandas
- **Machine Learning:** Scikit-learn
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Google Colab
- **Storage:** Google Drive

## Models and Approaches

The project explores several pre-trained CNN architectures for feature extraction and image classification:

- VGG19
- ResNet50
- MobileNetV2
- Xception
- InceptionResNetV2
- NASNetLarge
- EfficientNetV2S

### Hybrid Feature Extraction

A hybrid approach is explored by extracting image features using Xception and InceptionResNetV2.

The extracted features are combined using feature concatenation and passed to a dense neural network classifier for five-class classification.

### Model Optimization

The experiments also explore techniques to improve training:

- Batch Normalization
- Dropout
- Adam Optimizer
- Early Stopping
- Reduce Learning Rate on Plateau
- Model Checkpointing

## Project Workflow

1. Load the retinal fundus image dataset.
2. Preprocess images and resize them to 224 × 224 pixels.
3. Prepare image labels for five severity classes.
4. Load pre-trained CNN architectures.
5. Extract deep features from retinal images.
6. Experiment with individual and hybrid model architectures.
7. Train the classification model.
8. Evaluate model performance using classification metrics.

## Evaluation Metrics

The project uses classification evaluation techniques, including:

- Accuracy
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

Actual performance values should be added after verifying the final model evaluation results.

## Project Structure

```text
Detection_of_Diabetic_Retinopathy/
│
├── idp_project.py
│
└── README.md
```

## How to Run the Project

This project was developed using Google Colab.

1. Download or clone this repository.
2. Download the APTOS 2019 dataset from Kaggle.
3. Upload the dataset to your Google Drive.
4. Open `idp_project.py` in Google Colab or transfer the notebook code into a Colab notebook.
5. Update the dataset paths in the code according to your Google Drive folder structure.
6. Run the code cells to execute the preprocessing, feature extraction, model training and evaluation experiments.

**Note:** The current Python script contains Google Colab-specific code and Google Drive paths. Dataset paths and environment-specific commands may need adjustment before running it in another environment.

## Future Enhancements

- Improve classification performance through further model optimization.
- Experiment with additional deep learning architectures.
- Develop a user-friendly web application for image-based prediction.
- Explore explainable AI techniques to understand model predictions.
- Evaluate the model on additional retinal image datasets.

## Author

**Gaddam Teja Sri**

- GitHub: [Tejasri0528](https://github.com/Tejasri0528)
- LinkedIn: [Gaddam Teja Sri](https://www.linkedin.com/in/teja-sri-gaddam-20a03b273/)

---

*This project is developed for academic and learning purposes. It is not intended to replace professional medical diagnosis.*
