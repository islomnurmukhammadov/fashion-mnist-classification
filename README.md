# Fashion-MNIST Classification

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Accuracy](https://img.shields.io/badge/Test%20Accuracy-91.10%25-success?style=flat-square)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-18181B?style=flat-square)

## Overview

A deep learning project for classifying clothing and fashion items using a Convolutional Neural Network (CNN) implemented with PyTorch.

The model is trained and evaluated on the Fashion-MNIST dataset, achieving **91.10% test accuracy after 10 training epochs**.

This project demonstrates the implementation of convolutional neural networks, image preprocessing, feature extraction, model optimization, and performance evaluation.

## Dataset

Fashion-MNIST is a dataset of grayscale fashion images containing 10 different clothing and accessory categories.

| Property | Value |
|---|---:|
| Training samples | 60,000 |
| Testing samples | 10,000 |
| Total samples | 70,000 |
| Image dimensions | 28 × 28 |
| Input channels | 1 |
| Number of classes | 10 |

### Classes

| Label | Category |
|---:|---|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

## Data Preprocessing

- Image-to-tensor conversion.
- Normalization using mean and standard deviation of 0.5.
- Mini-batch loading with a batch size of 64.
- Random shuffling of training samples.

## Model Architecture

The model consists of two convolutional blocks followed by fully connected layers for classification.

| Layer | Output Shape |
|---|---|
| Input | 1 × 28 × 28 |
| Conv2D + ReLU | 16 × 28 × 28 |
| MaxPooling | 16 × 14 × 14 |
| Conv2D + ReLU | 32 × 14 × 14 |
| MaxPooling | 32 × 7 × 7 |
| Flatten | 1,568 |
| Linear + ReLU | 128 |
| Output | 10 |

**Total trainable parameters: 206,922**

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Architecture | CNN |
| Optimizer | Adam |
| Loss function | CrossEntropyLoss |
| Learning rate | 0.001 |
| Batch size | 64 |
| Epochs | 10 |
| Device support | CUDA, Apple MPS, CPU |

The notebook automatically selects an available computing device, prioritizing CUDA, followed by Apple Metal Performance Shaders (MPS) and CPU.

## Training Results

| Epoch | Training Loss |
|---:|---:|
| 1 | 0.469552 |
| 2 | 0.307381 |
| 3 | 0.263595 |
| 4 | 0.233452 |
| 5 | 0.211097 |
| 6 | 0.190137 |
| 7 | 0.171466 |
| 8 | 0.154527 |
| 9 | 0.141212 |
| 10 | 0.125468 |

## Model Evaluation

| Metric | Result |
|---|---:|
| Test accuracy | **91.10%** |
| Correct predictions | 9,110 |
| Incorrect predictions | 890 |
| Initial training loss | 0.4696 |
| Final training loss | 0.1255 |
| Training loss reduction | 73.28% |

The model demonstrates effective feature extraction and classification capabilities, correctly classifying 9,110 out of 10,000 unseen test images.

## Technologies

- Python
- PyTorch
- Torchvision
- Jupyter Notebook
- Convolutional Neural Networks
- Computer Vision

## Project Structure

    fashion-mnist-classification/
    ├── notebook.ipynb
    └── README.md

The dataset is automatically downloaded into the `data/` directory when the notebook is executed.

## Installation

Install the required dependencies:

```bash
pip install torch torchvision notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `notebook.ipynb` and execute all cells sequentially.

## Future Improvements

- Implement batch normalization and dropout.
- Experiment with data augmentation.
- Visualize training and validation performance.
- Generate a confusion matrix.
- Evaluate precision, recall, and F1-score.
- Save and deploy the trained model.
- Experiment with deeper CNN architectures.

## Author

**Islomjon Nurmuhammadov**

AI Engineering Student

---

An educational deep learning project exploring convolutional neural networks and computer vision through practical implementation.
