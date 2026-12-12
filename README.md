# Swin Transformer for Image Classification and Reconstruction

**87.63% test accuracy · 100 classification epochs · 20 reconstruction epochs**

## Project Overview

This project implements a hierarchical Swin Transformer trained from scratch on the CIFAR-10 dataset for image classification and image reconstruction.

The trained Swin encoder is extended with a lightweight convolutional decoder to reconstruct images. Attention visualization is also performed to investigate learned spatial relationships across different hierarchical stages.

## Key Features

- Window-based and shifted-window self-attention
- Hierarchical feature extraction
- Image classification using Swin Transformer
- RandAugment and Random Erasing
- Mixed-precision GPU training
- Swin-based autoencoder
- Attention maps and failure case analysis

## Dataset

CIFAR-10 contains 60,000 RGB images distributed across 10 classes.

| Dataset Split | Images |
|---|---:|
| Training | 45,000 |
| Validation | 5,000 |
| Testing | 10,000 |

## Model Configuration

| Parameter | Value |
|---|---|
| Image Size | 32 × 32 |
| Patch Size | 2 × 2 |
| Number of Patches | 256 |
| Window Size | 4 × 4 |
| Embedding Dimension | 64 |
| Stage Depths | (2, 2, 4) |
| Attention Heads | (4, 8, 16) |
| Optimizer | AdamW |
| Learning Rate | 0.0007 |
| Batch Size | 64 |
| Classification Epochs | 100 |
| Reconstruction Epochs | 20 |
| Trainable Classifier Parameters | 3,829,282 |

## Experimental Results

### Classification Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 87.63% |
| Validation Accuracy | 88.08% |
| Macro Precision | 87.63% |
| Macro Recall | 87.63% |
| Macro F1-Score | 87.62% |

### Reconstruction Performance

| Metric | Result |
|---|---:|
| MSE | 0.007408 |
| SSIM | 0.7009 |
| PSNR | 21.30 dB |
| Validation MSE Reduction | 88.53% |

## Comparative Analysis

The improved Swin Transformer increased classification accuracy from 77.45% to 87.63%, achieving an improvement of 10.18 percentage points.

The experiment also highlights the trade-off between classification accuracy and pixel-level reconstruction quality.

## Technologies Used

- Python
- PyTorch
- Torchvision
- TIMM
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TorchMetrics
- Kaggle GPU

## Repository Contents

- [Implementation Notebook](swin-transformer.ipynb)
- [Complete Project Report](NamraNoor-231980046-report.pdf)

## How to Run

1. Download the Jupyter notebook.
2. Import the notebook into Kaggle.
3. Enable GPU acceleration and internet access.
4. Execute the notebook cells sequentially.

The notebook includes all preprocessing, training, evaluation, reconstruction and attention visualization steps.

## References

- [Swin Transformer Research Paper](https://arxiv.org/abs/2103.14030)
- [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html)
- [PyTorch Image Models](https://github.com/huggingface/pytorch-image-models)

## Author

**Namra Noor**

Data Science | Machine Learning | Deep Learning | Generative AI

[GitHub Profile](https://github.com/NamraNoor)
