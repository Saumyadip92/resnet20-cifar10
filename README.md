# ResNet-20 — Paper Reproduction

Reproduction of **"Deep Residual Learning for Image Recognition"**
He et al., 2016 — https://arxiv.org/abs/1512.03385

## Result

| | Test Accuracy |
|---|---|
| Paper (He et al., 2016) | 92.50% |
| This reproduction | **92.55%** |

Achieved 100.1% of the paper's reported result.

## What this project covers
- Built ResNet-20 from scratch in PyTorch (no pretrained weights)
- Matched all paper hyperparameters: SGD, lr=0.1, weight decay=1e-4
- Learning rate schedule: divide by 10 at epochs 100 and 150
- Data augmentation: random horizontal flip + random crop
- Trained for 200 epochs on a Tesla T4 GPU

## Training curves
![Training curves](training_curves.png)

## How to run

```bash
# All code is in resnet20_cifar10.ipynb
# Requires: torch, torchvision, matplotlib
```

## Key concept: Residual connections
The core idea of ResNet is the skip connection:

```python
output = F(x) + x
```

Instead of learning the full mapping, each block only learns
the residual (the difference). This solves the vanishing
gradient problem and allows training very deep networks.
