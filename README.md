# Diabetic Retinopathy Severity Classification

A deep learning-based project that explores the classification of Diabetic Retinopathy severity using retinal fundus images.

## About the Project

Diabetic Retinopathy is a diabetes-related eye disease that can cause vision impairment. Early detection is important to help prevent serious complications.

This project explores deep learning techniques to classify retinal fundus images into five stages of Diabetic Retinopathy.

## Dataset

**APTOS 2019 Blindness Detection Dataset**

Five severity classes:

| Label | Severity |
|---|---|
| 0 | No DR |
| 1 | Mild |
| 2 | Moderate |
| 3 | Severe |
| 4 | Proliferative DR |

[Dataset – Kaggle](https://www.kaggle.com/competitions/aptos2019-blindness-detection)

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy and Pandas
- OpenCV and Pillow
- Scikit-learn
- Matplotlib and Seaborn
- Google Colab

## Models Explored

- VGG19
- ResNet50
- MobileNetV2
- Xception
- InceptionResNetV2
- NASNetLarge
- EfficientNetV2S

**Hybrid Approach:** Feature extraction using Xception and InceptionResNetV2, followed by feature concatenation and dense neural network classification.

## Project Workflow

1. Load and preprocess retinal fundus images.
2. Resize images to 224 × 224 pixels.
3. Extract features using pre-trained CNN models.
4. Experiment with individual and hybrid architectures.
5. Train the classification models.
6. Evaluate model performance.

## Evaluation

The project includes evaluation using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## How to Run

1. Download the APTOS 2019 dataset from Kaggle.
2. Upload the dataset to Google Drive.
3. Open the Python project in Google Colab.
4. Update the dataset paths.
5. Run the code to perform preprocessing, feature extraction, training and evaluation.

## Future Improvements

- Improve model performance through further optimization.
- Develop a web application for retinal image classification.
- Explore explainable AI for model interpretation.

## Author

**Gaddam Teja Sri**

- [GitHub](https://github.com/Tejasri0528)
- [LinkedIn](https://www.linkedin.com/in/teja-sri-gaddam-20a03b273/)

---

*Academic project for learning and research purposes. Not intended to replace professional medical diagnosis.*
