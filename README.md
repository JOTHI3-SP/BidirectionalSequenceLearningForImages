# Bidirectional Sequence Learning For Images

# Bidirectional RNN on CIFAR-100 Dataset

## Overview
This notebook implements a **Bidirectional Recurrent Neural Network (BRNN)** model applied to the **CIFAR-100 image classification dataset**. The project explores the use of recurrent neural networks on image data by reshaping images into sequential representations and learning patterns across sequences.

## Objective
To apply a **Bidirectional RNN architecture** for multi-class image classification on the CIFAR-100 dataset and evaluate its performance.

## Dataset
- Dataset: **CIFAR-100**
- Image size: 32×32 RGB images
- Number of classes: 100
- Data split: Training and testing sets provided by the dataset

## Data Processing
- CIFAR-100 dataset is loaded using deep learning libraries
- Image data is normalized
- Images are reshaped into sequences suitable for RNN input
- Labels are processed for multi-class classification

## Model Architecture
- Model Type: **Bidirectional Recurrent Neural Network**
- Recurrent Layer: Bidirectional RNN
- Output Layer: Dense layer for 100-class classification
- Learning Type: **Supervised Learning**

## Training Process
- Model compiled with appropriate loss function and optimizer
- Trained on the CIFAR-100 training dataset
- Evaluated using test dataset accuracy

## Results
- The notebook reports classification accuracy on the CIFAR-100 test dataset
- Demonstrates the feasibility of applying RNN-based models to image data through sequence modeling

## Tools & Libraries
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run
1. Clone the repository
2. Install dependencies:
   pip install tensorflow numpy matplotlib
3. Open the notebook
4. Run all cells sequentially

