# Mars Terrain Semantic Segmentation

Homework 2 for the **Artificial Neural Networks and Deep Learning (AN2DL)** course at Politecnico di Milano (A.Y. 2024-2025).

## Task

Semantic segmentation of grayscale Mars terrain images (64x128 px) into 5 classes, using U-Net-based architectures. Predictions are evaluated with Mean IoU (ignoring the background class) and submitted to a Kaggle competition.

## Repository structure

- [`Notebook_to_submit/`](Notebook_to_submit/) — final notebooks submitted for grading, covering the different architectures explored:
  - FC-CNN (plain, and with Squeeze-and-Excitation)
  - U-Net (with dropout regularization, residual bottleneck, data augmentation)
  - Double U-Net
  - U-Net++ (plain, and with attention gates)
  - U-MaskNet
  - Loss function study and "alien pixel" artifact removal
- [`daniele/`](daniele/), [`mattia/`](mattia/), [`silvia/`](silvia/), [`tommaso/`](tommaso/) — individual team members' working notebooks and experiments
- [`report`](report) — link to the project report

## Team

Daniele, Mattia Peruzzi, Silvia Pasini, Tommaso Crippa

## Tech stack

TensorFlow / Keras, run on Google Colab.
