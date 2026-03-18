*Cars Type Classification using VGG16 (Transfer Learning)

This project implements an image classification system to identify the body type of cars using deep learning. The model is built using VGG16 (Transfer Learning) and
classifies images into:

Hatchback
SUV
Sedan

The system uses convolutional neural networks to extract visual features and predict the correct car category.

*Model Details

Base Model: VGG16 (pretrained on ImageNet)
Technique: Transfer Learning + Fine-Tuning
Framework: TensorFlow / Keras
Input Size: 224 × 224 × 3

*Dataset:
Vehicle Type Image Dataset (VTID2)

Download from: https://www.kaggle.com/datasets/sujaykapadnis/vehicle-type-image-dataset

Dataset Structure (delete others and pickup folders for better precision):

dataset/
   ├── Sedan/
   ├── SUV/
   ├── Hatchback/

*Features

Image classification using deep learning
Transfer learning with VGG16
Data augmentation for improved generalization
Multi-class classification (3 classes)
Prediction with confidence score

   
