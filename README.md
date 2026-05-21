# ResNet-20 CIFAR-10 Paper Reproduction

## Overview

This project reproduces ResNet-20 on the CIFAR-10 dataset using PyTorch. The goal of this project was to understand residual learning by implementing the architecture, training process, and evaluation pipeline from scratch.

The model achieved **92.55% test accuracy** on CIFAR-10, closely matching the reported performance of ResNet-20 in the original paper.

## Paper

**Deep Residual Learning for Image Recognition**  
Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun

## Result

| Model | Dataset | Test Accuracy |
|---|---|---:|
| ResNet-20 | CIFAR-10 | 92.55% |

## Training Curve

![Training Curve](training_curves.png)

## What I Implemented

- ResNet-20 architecture
- Residual blocks
- Skip connections
- Batch normalization
- CIFAR-10 data loading
- Data augmentation
- Training loop in PyTorch
- Evaluation loop
- Learning-rate scheduling
- Accuracy tracking and visualization

## Tech Stack

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

Install the required packages:

```bash
pip install -r requirements.txt
```

Then open the notebook and run all cells:

```text
resnet20_cifar10.ipynb
```

## Project Structure

```text
resnet20-cifar10/
├── README.md
├── requirements.txt
├── resnet20_cifar10.ipynb
├── results.txt
├── training_curves.png
└── training_history.json
```

## What I Learned

- How residual connections help train deeper neural networks
- How ResNet blocks are implemented in PyTorch
- How batch normalization improves training stability
- How data augmentation improves generalization
- How learning-rate scheduling affects model performance
- How to compare reproduced results with a research paper

## Conclusion

This project helped me understand the practical implementation of residual learning and how deep convolutional networks are trained and evaluated on image classification tasks.
