# Wafer-Defect-Classification-CBAM-CNN
Explainable wafer map defect classification using a lightweight CNN with multi-scale CBAM attention and autoencoder-based augmentation on the WM811K dataset.


# 🧠 Explainable Wafer Map Defect Classification Using Lightweight CBAM-CNN

[Published] [License]

## 📄 Publication

Title: CBAM-enhanced lightweight CNN for wafer map defectclassification

Journal: Frontiers in Electronics

Authors: Mst Rokeya Khatun et al.

---

## 📘 Overview

This repository contains the implementation of a lightweight deep learning framework for wafer map defect classification using the WM811K dataset.

The proposed method combines:

• Lightweight Convolutional Neural Network  
• Modified Convolutional Block Attention Module (CBAM)  
• Multi-scale spatial attention  
• Autoencoder-based data augmentation  
• Explainable AI (XAI)

The model is designed for **low-resolution wafer maps (26×26)** and achieves high accuracy with extremely low computational cost.

---

## 🚀 Key Contributions

### Lightweight CNN Architecture
A compact CNN architecture with only **0.15M parameters**, suitable for real-time industrial deployment.

### Multi-Scale CBAM Attention
Modified CBAM module including:

• Shared-MLP channel attention  
• Multi-scale spatial filters (3×3, 5×5, 7×7)

This design captures different defect morphologies such as:

• Ring patterns  
• Edge-localized defects  
• Scratch defects  
• Random clusters

---

### Autoencoder-Based Data Augmentation

A training-only convolutional autoencoder generates synthetic samples for minority classes using latent-space perturbation.

This approach improves robustness under:

• Class imbalance  
• Limited training data

---

### Explainable AI (XAI)

The model includes several explainability techniques:

• Grad-CAM  
• Integrated Gradients  
• Occlusion Sensitivity  

These methods highlight defect-relevant regions and validate that predictions align with physical wafer patterns.

---

## 📊 Performance

Dataset: WM811K

Number of classes: 9

Model Performance:

Accuracy: **99.88% ± 0.037**

Macro-F1: **99.83%**

Parameters: **0.15M**

GFLOPs: **~0.02**

The model significantly outperforms several lightweight and transformer baselines while maintaining minimal computational cost.

---

## 📁 Dataset

The WM811K wafer map dataset is publicly available:

https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map

Due to licensing restrictions, the dataset is not included in this repository.

---

## 🧪 Experiments

Experiments included in this repository:

• Baseline comparison  
• Component ablation study  
• Robustness analysis (noise and data scarcity)  
• Explainability visualization

---

## 📈 Robustness Evaluation

The model was tested under:

• Reduced training data (25% and 10%)  
• Gaussian noise (σ = 0.05)

Results demonstrate graceful performance degradation while maintaining high Macro-F1.

---

## ⚙️ Installation

Clone the repository:

