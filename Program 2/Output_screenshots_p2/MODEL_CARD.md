---
datasets:
- uoft-cs/cifar10
language: en
library_name: keras
license: mit
metrics:
- accuracy
model_name: basic-cifar10-cnn
tags:
- image-classification
- cifar10
- cnn
- lab-program
---

# Basic CIFAR-10 CNN (Deep Learning Lab – Program 2)

## Model description
A small convolutional network (4 conv layers, 2 max-pool layers, 1 hidden dense layer, 1,116,970 parameters)
trained from scratch on 32x32 RGB images.

## Intended uses & limitations
Educational demo of a basic CNN. Not suitable for real-world deployment: low resolution, 10 fixed classes,
accuracy well below state of the art, untested on images outside CIFAR-10's distribution.

## Training data
`uoft-cs/cifar10` from the Hugging Face Hub: 45000 training and 5000 validation images.

## Training procedure
Adam (lr 1e-3, halved on plateau), batch size 128, up to 25 epochs with early stopping, dropout 0.25/0.5.

## Evaluation results
| split | accuracy | loss |
|---|---|---|
| test (10,000 images) | 0.7917 | 0.6570 |

## Bias, risks and limitations
CIFAR-10 has small, low-resolution images collected from the web; errors concentrate on visually similar classes
(cat/dog, automobile/truck). Predictions should not be trusted for decisions.
