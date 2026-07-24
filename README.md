# Brain Tumor Segmentation using Attention Residual U-Net with CBAM & GradCAM

## Overview

This project implements an advanced deep learning framework for **brain tumor segmentation from MRI images** using an enhanced U-Net architecture. The proposed model integrates **Residual Learning, Attention Mechanisms, CBAM modules, and Deep Supervision** to improve feature extraction, localization accuracy, and segmentation performance.

The main objective is to automatically identify tumor regions from brain MRI scans by learning pixel-level representations and generating accurate binary segmentation masks.

---

## Dataset

The model is trained on the **LGG Brain MRI Segmentation Dataset**.

Dataset characteristics:

* **Modality:** Brain MRI images
* **Task:** Binary semantic segmentation
* **Input:** MRI images (`.tif`)
* **Output:** Tumor segmentation masks (`.tif`)
* **Image resolution:** Resized to 256×256 during preprocessing

The dataset preparation pipeline:

* Automatically searches image-mask pairs.
* Removes invalid samples.
* Filters low-information masks.
* Keeps informative tumor samples while preserving a limited number of healthy MRI slices to reduce class imbalance.

---

# Data Preprocessing and Augmentation

A custom PyTorch Dataset class is developed for loading MRI images and masks.

Training augmentation includes:

* Horizontal flipping
* Vertical flipping
* Rotation
* Random resized cropping
* Brightness and contrast variation
* Additional intensity transformations

These augmentations improve model robustness and reduce overfitting by increasing training data diversity.

---

# Proposed Model Architecture

The proposed architecture is an enhanced version of U-Net called:

## Attention Residual U-Net

The network consists of four main components:

---

## 1. Residual Blocks

Instead of conventional convolution blocks, residual blocks are used in encoder and decoder stages.

Each residual block contains:

* Two 3×3 convolution layers
* Batch normalization
* ReLU activation
* Shortcut connection

Residual connections improve:

* Gradient propagation
* Training stability
* Feature preservation
* Deep network optimization

---

## 2. CBAM Attention Module

The **Convolutional Block Attention Module (CBAM)** is applied to encoder feature maps before skip connections.

CBAM contains two sequential attention mechanisms:

### Channel Attention

Learns which feature channels contain the most important information.

It uses:

* Adaptive average pooling
* Adaptive max pooling
* Fully connected layers

### Spatial Attention

Learns important spatial locations by analyzing feature map regions.

The combination enables the network to focus on:

* Tumor-related features
* Important anatomical regions
* Relevant MRI structures

---

## 3. Attention Gate

Attention gates are incorporated into skip connections.

The attention mechanism combines:

* Encoder feature maps
* Decoder gating signals

The generated attention coefficients suppress irrelevant background information and selectively transfer important tumor-related features to the decoder.

This improves:

* Tumor localization
* Boundary detection
* Segmentation precision

---

## 4. Deep Supervision

The model produces additional intermediate segmentation outputs during decoding.

Deep supervision helps:

* Improve gradient flow
* Stabilize training
* Encourage meaningful feature learning at different scales

---

# Training Strategy

The model is trained using:

## Optimizer

AdamW optimizer

Parameters:

* Learning rate: 3e-5
* Weight decay: 1e-4

## Learning Rate Scheduling

A two-stage scheduling strategy is applied:

1. Warm-up phase:

   * First 5 epochs
   * Gradually increases learning rate

2. ReduceLROnPlateau:

   * Monitors validation Dice score
   * Reduces learning rate when improvement stops

## Regularization

Early stopping is used to prevent overfitting.

---

# Cross Validation

A **5-Fold Cross Validation** strategy is implemented.

For each fold:

* Training data and validation data are separated.
* The model is trained independently.
* Performance is evaluated on unseen validation samples.

This provides a more reliable estimation of model generalization.

---

# Loss Functions and Evaluation Metrics

The training objective combines multiple segmentation losses:

## Dice Loss

Optimizes overlap between predicted and ground truth tumor regions.

## Focal Loss

Handles class imbalance by focusing on difficult pixels.

## Combined Loss

The final loss combines Dice and Focal loss to improve segmentation performance, especially for small tumor regions.

---

Evaluation metrics:

* Dice Score
* Intersection over Union (IoU)
* Sensitivity (Recall)
* Specificity
* Validation loss

---

# Experimental Results

Five-fold cross-validation results:

| Fold   | Dice Score |
| ------ | ---------- |
| Fold 1 | 0.8831     |
| Fold 2 | 0.8876     |
| Fold 3 | 0.8399     |
| Fold 4 | 0.8806     |
| Fold 5 | 0.8659     |

Overall performance:

* Mean Dice Score: **0.8714**
* Standard Deviation: **0.0173**

The results demonstrate stable segmentation performance across different validation splits.

---

# Explainability using Grad-CAM

To improve model interpretability, Grad-CAM is implemented.

Grad-CAM generates visual explanations by:

* Extracting intermediate feature activations.
* Computing gradients with respect to the target layer.
* Producing heatmaps showing influential image regions.

This allows visualization of areas that contribute most to the segmentation decision and improves transparency in medical AI applications.

---

# Technologies and Libraries

Main frameworks and libraries:

* Python
* PyTorch
* Torchvision
* OpenCV
* Albumentations
* NumPy
* Scikit-learn
* Matplotlib

---

# Summary

This project presents a robust deep learning framework for brain tumor segmentation using MRI images.

The proposed Attention Residual U-Net combines:

* Residual learning for improved optimization
* CBAM for adaptive feature attention
* Attention Gates for focused skip connections
* Deep supervision for enhanced learning
* Grad-CAM for model interpretability

The framework achieves strong segmentation accuracy while providing explainable predictions, making it suitable for medical image analysis applications.
---
ReadMe is generated usign GPT. Check the important info
