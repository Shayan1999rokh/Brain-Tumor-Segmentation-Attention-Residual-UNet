
---

```markdown
# 🧠 Brain Tumor Segmentation from MRI Images using Attention Residual U-Net

A deep learning framework for automatic brain tumor segmentation from MRI images using an enhanced U-Net architecture integrating **Residual Learning, CBAM Attention, Attention Gates, Deep Supervision, and Grad-CAM Explainability**.

This project focuses on improving tumor localization accuracy by combining advanced attention mechanisms with encoder-decoder segmentation networks to better capture small pathological regions while suppressing irrelevant background information.

---

## 📌 Overview

Accurate brain tumor segmentation from MRI scans is a challenging task due to:

- Complex tumor appearance and shape variations
- Low contrast between tumor and surrounding tissues
- Severe class imbalance between tumor and background pixels
- Limited availability of annotated medical images

To address these challenges, this project proposes an enhanced U-Net-based segmentation pipeline with multiple improvements:

- Residual convolutional blocks for improved feature learning
- CBAM attention modules for adaptive feature refinement
- Attention gates for selective skip connections
- Deep supervision for improved optimization
- Grad-CAM visualization for model interpretability

---

# 🏗️ Proposed Architecture

The proposed model is an enhanced Attention Residual U-Net:

```

MRI Image
|
↓
Residual Encoder
|
↓
CBAM Attention Refinement
|
↓
Bottleneck Feature Extraction
|
↓
Attention-Guided Decoder
|
↓
Deep Supervision Outputs
|
↓
Tumor Segmentation Mask

```

---

# 🔬 Model Components

## 1. Residual Blocks

Instead of conventional convolution blocks, residual connections are used:

- Improve gradient propagation
- Enable deeper feature extraction
- Reduce training difficulties in deep networks

Each residual block contains:

- Two 3×3 convolutions
- Batch normalization
- ReLU activation
- Shortcut connection


---

## 2. CBAM Attention Module

Convolutional Block Attention Module (CBAM) is applied to encoder feature maps before skip connections.

CBAM consists of:

### Channel Attention

Learns which feature channels contain important information.

### Spatial Attention

Learns where important regions exist in the image.

CBAM helps the model focus on meaningful anatomical and pathological features.

---

## 3. Attention Gates

Attention gates are integrated into skip connections.

Unlike standard U-Net where all encoder features are directly transferred, attention gates selectively filter encoder information based on decoder context.

Benefits:

- Suppresses irrelevant background regions
- Enhances tumor-related features
- Improves segmentation precision

---

## 4. Deep Supervision

The model generates multiple segmentation outputs from different decoder levels.

Advantages:

- Provides additional training signals
- Improves convergence
- Encourages better intermediate feature learning

---

# 📂 Dataset Processing Pipeline

The pipeline includes:

## Data Preparation

- MRI image-mask pairing
- Automated dataset indexing
- Mask validation

## Quality Control

Samples are categorized based on tumor pixel distribution:

- Empty masks (no tumor)
- Tiny tumor regions
- Informative tumor masks

To reduce class imbalance:

- All informative tumor masks are retained
- Only a limited number of empty masks are included


---

# 🧪 Data Augmentation

To improve model robustness, the following transformations are applied:

- Horizontal flipping
- Vertical flipping
- Rotation
- Random resized cropping
- Brightness and contrast adjustment
- Gaussian blur

All augmentations preserve image-mask consistency.

---

# ⚙️ Training Strategy

## Optimization

Optimizer:

- AdamW

Learning rate strategy:

- Warm-up scheduling
- Reduce learning rate on plateau

## Validation

The model is evaluated using:

- 5-Fold Cross Validation

This provides a more reliable estimation of generalization performance compared with a single train-test split.

---

# 📊 Performance

The model achieved:

| Metric | Value |
|---|---:|
| Mean Dice Score | 0.8714 |
| Dice Standard Deviation | 0.0173 |

Fold-wise Dice Scores:

| Fold | Dice |
|---|---:|
| Fold 1 | 0.8831 |
| Fold 2 | 0.8876 |
| Fold 3 | 0.8399 |
| Fold 4 | 0.8806 |
| Fold 5 | 0.8659 |

---

# 🔍 Explainability with Grad-CAM

To improve model transparency, Grad-CAM is applied to visualize the regions influencing segmentation decisions.

The generated heatmaps help answer:

> "Which regions of the MRI scan are driving the model prediction?"

This provides additional interpretability for clinical AI applications.

---

# 🛠️ Technologies

## Deep Learning

- PyTorch
- Torchvision

## Image Processing

- OpenCV
- Albumentations

## Data Science

- NumPy
- Pandas
- Scikit-learn

## Visualization

- Matplotlib

---

# 📁 Project Structure

```

Brain-Tumor-Segmentation/
│
├── BrainTumorSegmentation.ipynb
│
├── README.md
│
├── requirements.txt
│
└── results/
├── predictions/
├── segmentation_masks/
└── gradcam_visualizations/

````

---

# 🚀 How to Run

## Install dependencies

```bash
pip install -r requirements.txt
````

## Run notebook

```bash
jupyter notebook BrainTumorSegmentation.ipynb
```

---

# 🎯 Key Contributions

This project demonstrates:

✅ Attention-enhanced medical image segmentation
✅ Residual learning for robust feature extraction
✅ Attention-guided skip connections
✅ Explainable AI for medical imaging
✅ Robust evaluation using cross-validation

---

# 📚 Future Improvements

Potential extensions:

* Vision Transformer based segmentation
* Self-supervised pretraining on MRI datasets
* Multi-modal MRI fusion (T1, T2, FLAIR)
* External clinical validation
* Deployment as a clinical decision support system

---

# 👤 Author

**Shayan Rokhva**

Research Interests:

* Medical AI
* Deep Learning
* Computer Vision
* Biomedical Image Analysis
* Explainable AI

GitHub: [Your GitHub Link]

Google Scholar: [Your Scholar Link]

```



این سه تصویر ارزش README را چند برابر می‌کند.
```
