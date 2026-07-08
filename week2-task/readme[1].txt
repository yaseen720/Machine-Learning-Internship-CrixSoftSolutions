# Image Classification using Deep Learning (Cats vs Dogs)

## Overview

This project focuses on classifying images of cats and dogs using Deep Learning. A Convolutional Neural Network (CNN) with Transfer Learning (MobileNetV2) was used to accurately classify images into two categories. The project demonstrates the complete deep learning workflow including data preprocessing, image augmentation, model training, evaluation, and prediction.

## Project Objectives

* Build an image classification model using TensorFlow and Keras.
* Classify images into Cat and Dog categories.
* Improve model performance using Transfer Learning.
* Visualize training performance with graphs.
* Save the trained model for future predictions.

## Dataset

The project uses the Microsoft Cats vs Dogs dataset containing thousands of labeled cat and dog images.

Dataset Structure:

```
PetImages/
├── Cat/
└── Dog/
```

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Workflow

1. Import Libraries
2. Load Dataset
3. Remove Corrupted Images
4. Data Augmentation
5. Visualize Sample Images
6. Class Distribution Analysis
7. Build CNN using MobileNetV2
8. Train the Model
9. Evaluate Model Performance
10. Predict New Images
11. Save the Trained Model

## Model Architecture

* MobileNetV2 (Transfer Learning)
* Global Average Pooling Layer
* Dense Layer (ReLU)
* Dropout Layer
* Output Layer (Sigmoid)

## Visualizations

The project includes the following visualizations:

* Class Distribution
* Sample Images
* Training Accuracy
* Validation Accuracy
* Training Loss
* Validation Loss
* Sample Prediction

## Results

The model successfully learned to classify cats and dogs using Transfer Learning. Training and validation graphs demonstrate the learning progress, while sample predictions show the model's ability to classify unseen images.

## Project Structure

```
Image_Classification_Project/
│
├── Image_Classification.ipynb
├── cats_dogs_classifier.keras
├── README.md
├── PetImages/
└── images/
    ├── class_distribution.png
    ├── sample_images.png
    ├── training_accuracy.png
    ├── training_loss.png
    └── sample_prediction.png
```

## Future Improvements

* Train for more epochs.
* Fine-tune MobileNetV2.
* Add support for multiple animal classes.
* Deploy the model as a web application using Streamlit or Flask.

## Author

**Muhammad Yaseen**

Machine Learning Internship Project

Crixsoft Solution

