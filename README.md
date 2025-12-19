# Plant Disease Detection using ResNet9 🌿

[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-0080FF?style=for-the-badge&logo=Kaggle&logoColor=white)](https://www.kaggle.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

An end-to-end Deep Learning project to identify **38 different classes** of plant diseases using leaf images. This project leverages the **ResNet9** architecture and high-performance training techniques in **PyTorch**.

## 📌 Project Overview
Plant diseases are a major threat to global food security. This project aims to provide an automated diagnostic tool using Computer Vision. By analyzing leaf patterns, textures, and color anomalies, the model can accurately classify whether a plant is healthy or infected with a specific disease.

## 🏗️ Architecture & Features
- **Model:** ResNet9 (Residual Networks) designed for fast and stable training.
- **Learning Rate Strategy:** `OneCycleLR` policy for efficient convergence.
- **Optimization:** Adam Optimizer with Weight Decay and Gradient Clipping.
- **Hardware Acceleration:** Full GPU (CUDA) support for training and inference.
- **Data Augmentation:** Resizing and normalization via `torchvision.transforms`.



## 📊 Dataset
The model is trained on the [New Plant Diseases Dataset](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset), which contains approximately 87,000 images covering:
- **38 Classes** (including healthy and diseased)
- Multiple plant species (Tomato, Potato, Apple, Grape, etc.)

## 🚀 Key Results
| Metric | Value |
| :--- | :--- |
| **Input Shape** | 3 x 256 x 256 |
| **Batch Size** | 32 |
| **Max Learning Rate** | 0.01 |
| **Training Time** | Highly optimized via GPU |

## 🛠️ Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/kozmoss/plant-disease-resnet9.git](https://github.com/kozmoss/plant-disease-resnet9.git)
   