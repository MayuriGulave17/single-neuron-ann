# Single Neuron Implementation Using PyTorch

## Overview
This project demonstrates how a single artificial neuron works using PyTorch. It covers the core building blocks of deep learning: linear transformation, activation functions, forward propagation, backward propagation, gradient descent updates, and decision boundary visualization.

## Dataset
Manually created 4-sample OR gate dataset:
x1 x2 -> y
0  0  -> 0
0  1  -> 1
1  0  -> 1
1  1  -> 1

## Model Architecture
A single neuron:
Linear(2 → 1) + Sigmoid

## Training Details
Loss: BCELoss
Optimizer: SGD (lr=0.1)
Epochs: 2000

## Results
Example predictions:
0.10, 0.95, 0.95, 0.99

Accuracy: 1.0

## Decision Boundary
Add your generated decision_boundary.png here.

## Structure
single-neuron/
  README.md
  single_neuron.ipynb
  decision_boundary.png

## Learning Outcomes
- How a neuron computes weighted sums
- How activation functions work
- How gradients update parameters
- Understanding linear separability
