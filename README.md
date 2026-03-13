# Deepfake Image Detection using Hybrid CNN and Vision Transformer

This project implements a hybrid deep learning architecture combining Convolutional Neural Networks (CNN) and Vision Transformers (ViT) for detecting deepfake images.

The model was trained on more than 28,000 images and achieved strong performance in detecting manipulated facial images.

## Results

Accuracy: 92.33%  
F1 Score: 92.6

## Model Architecture

CNN layers extract spatial features from images, while the Vision Transformer captures global dependencies using attention mechanisms.

Pipeline:

Image Input  
→ CNN Feature Extraction  
→ Vision Transformer Encoder  
→ Fully Connected Classification Layer

## Tech Stack

Python  
PyTorch  
OpenCV  
NumPy  
Scikit-learn

## Dataset

Deepfake image dataset consisting of real and manipulated faces used for training and evaluation.

## Research Contribution

This work contributed to a research publication presented at the ICIDS 2025 International Conference.
