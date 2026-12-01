## Overview

This project reproduces and extends the algorithms introduced in [A Neural Networks Committee for the Contextual Bandit Problem](https://arxiv.org/abs/1409.8191) by Allesiardo, Féraud, and Bouneffouf (2014).

The objective is to investigate how neural contextual bandits can recover more quickly following concept drift.

The project consists of three main components:

- Reproduction of NeuralBandit1, NeuralBandit2, NeuralBandit3, and Banditron.
- Investigation of adaptive exploration, full network resets, and output layer resets in NeuralBandit1.
- Development and evaluation of Adaptive NeuralBandit2.

## Proposed Method

NeuralBandit2 uses EXP3 to select among 15 neural network configurations. Over time, EXP3 can become heavily reliant on a single configuration, making it difficult to reconsider alternatives following a change in the environment.

Adaptive NeuralBandit2 resets the EXP3 weights when concept drift is detected while preserving the weights and biases of all trained neural networks.

This allows the committee to reconsider alternative configurations without discarding what the neural networks have already learned.

## Dataset

The experiments use the [Forest Cover Type dataset](https://archive.ics.uci.edu/dataset/31/covertype) from the UCI Machine Learning Repository.

## Experimental Evaluation

The algorithms are evaluated in stationary and nonstationary environments using:

- Accuracy
- Cumulative regret
- Accuracy following concept drift
- Detection delay
- Adaptation time

## Results

Average accuracy across three independent runs following the initial concept drift:

| Evaluation period | Original NB2 | Adaptive NB2 |
|---|---:|---:|
| First 50,000 rounds | 49.21% | **51.84%** |
| First 100,000 rounds | 55.24% | **57.18%** |
| Final 20,000 rounds | 61.33% | **62.44%** |

Adaptive NeuralBandit2 recovered within 100,000 rounds in two of the three runs, compared to one for original NeuralBandit2.

The continuous adaptation experiment also highlighted the limitations of the drift detector, demonstrating the importance of determining when to reset the EXP3 weights.

## Repository Contents

| File | Description |
|---|---|
| `HyperparameterSelection.ipynb` | Hyperparameter evaluation and selection for NeuralBandit1. |
| `AdaptiveNeuralBandit.ipynb` | Algorithm implementations, experiments, and results. |
| `Improving_Adaptation_to_Concept_Drift.pdf` | Final research paper. |

## Environment

| Dependency | Version |
|---|---|
| Python | 3.13.18 |
| PyTorch | 2.14.1+cpu |
| NumPy | 2.4.6 |
| pandas | 2.2.3 |
| scikit-learn | 1.6.1 |
| Matplotlib | 3.10.0 |

## Setup and Reproduction

- Open `AdaptiveNeuralBandit.ipynb` in Google Colab and run all cells.
- Optional: Run `HyperparameterSelection.ipynb` first to reproduce
  the hyperparameter selection experiments. Otherwise, the main notebook
  uses the previously selected NB1 configuration (5 hidden neurons,
  learning rate of 0.01).

The dataset is downloaded and preprocessed automatically.
Checkpoints are saved to Google Drive, allowing training to resume
from where it left off.
