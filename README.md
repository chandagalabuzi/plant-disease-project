# EfficientNet-Based Deep Learning for Plant Disease Detection

## 📌 Overview
This project implements a deep learning model for plant disease classification using EfficientNetB0. The model is trained on the New Plant Diseases Dataset and achieves high accuracy in identifying 38 classes of plant health conditions.

## 📄 Research Context
This work is based on a published study focusing on improving agricultural productivity through AI-driven plant disease detection. It explores transfer learning using EfficientNet to enhance classification accuracy and efficiency.

## 🌱 Problem Statement
Plant diseases significantly reduce crop yield and threaten food security. Early and accurate detection is essential for sustainable agriculture.

## 🧠 Model Architecture
- EfficientNetB0 (Transfer Learning)
- Global Average Pooling Layer
- Dense Layer with SoftMax activation
- Fine-tuning of last 20 layers

## 📊 Dataset
- New Plant Diseases Dataset (87,000+ images)
- 38 classes of plant diseases and healthy leaves
- Kaggle source: https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset

## ⚙️ Training Details
- Optimizer: Adam
- Loss: Categorical Cross-Entropy
- Batch Size: 32
- Epochs: 15
- Input Size: 224x224

## 📈 Results
- Training Accuracy: 99.65%
- Strong generalization after fine-tuning
- Outperforms baseline ResNet model

## 📉 Key Insight
EfficientNet compound scaling significantly improves performance while maintaining computational efficiency.

## 🚀 Future Work
- Deployment on edge devices for real-time detection
- Testing under varying environmental conditions
- Comparison with newer transformer-based architectures

## 👤 Author
Chanda Galabuzi  
