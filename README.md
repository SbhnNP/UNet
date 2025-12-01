# U-Net Image Segmentation

This repository contains a complete and well-documented implementation of the U-Net architecture for image segmentation, fully written in Python using PyTorch. The notebook walks through dataset acquisition, preprocessing, model construction, training, evaluation, and visualization in a clear and reproducible workflow.

## Overview

This project demonstrates:

- How to build a U-Net model from scratch in PyTorch  
- How to download, extract, and prepare a segmentation dataset  
- Data loading, preprocessing, and augmentation  
- GPU-accelerated training and validation loops  
- Loss, accuracy, and convergence tracking  
- Visualization of predictions vs. ground truth  
- A clean, readable, step-by-step notebook structure for educational clarity

## Notebook Contents

1. **Environment Setup**  
   Imports libraries, sets device, and configures all project hyperparameters.

2. **Dataset Downloading and Preparation**  
   Automatically downloads the dataset with gdown and unzips it for use.

3. **Custom Dataset Class**  
   Implements a PyTorch Dataset for loading, transforming, and pairing images with masks.

4. **U-Net Architecture Implementation**  
   Fully coded U-Net model with encoder–decoder blocks and skip connections.

5. **Training Pipeline**  
   - Loss function  
   - Optimizer  
   - Batch training loop with GPU acceleration  
   - Performance logging

6. **Validation and Evaluation**  
   Computes accuracy metrics and evaluates model output quality.

7. **Prediction Visualization**  
   Presents input images, ground-truth masks, and predicted masks side-by-side.

## Requirements

Install dependencies:

```bash
pip install torch torchvision gdown matplotlib numpy
```

GPU support is automatically enabled when CUDA is available.

## How to Use

1. Clone the repository  
2. Open the notebook in Jupyter or Google Colab  
3. Run all cells in sequence  
4. Train the model and visualize segmentation results

You can also run the notebook directly in Google Colab.

## Dataset

The dataset is automatically downloaded via gdown inside the notebook.  
You may swap in a different segmentation dataset by adjusting the dataset directory paths accordingly.

## License

This project is released under the MIT License.
