# AI-600 Programming Assignment 3

**Course:** AI-600 Deep Learning  
**Student:** Azam Ali  
**Roll Number:** 25280057

This repository contains my implementation and report for **PA3**, covering:
- Task 1: Custom CNNs and shortcut learning
- Task 2: Transfer learning and GradCAM-based interpretability

## What I Implemented

### Task 1: Custom CNNs and Shortcut Learning
- Built a compact custom CNN for standard MNIST under assignment constraints.
- Trained and evaluated the same architecture on Colored-MNIST.
- Compared performance between biased and unbiased environments to analyze shortcut learning.

### Task 2: Transfer Learning and Interpretability
- Fine-tuned a pretrained ResNet-18 head on STL-10.
- Generated GradCAM visualizations for correct and incorrect predictions.
- Used qualitative attention maps to explain model behavior.

## Repository Layout

```text
.
├── 25280057_pa3.ipynb          # Main implementation notebook
├── 25280057_report.tex         # LaTeX report source
├── 25280057_report.pdf         # Final report
├── AI_600_PA3.pdf              # Assignment handout
├── figures/                    # Training curves, filters, GradCAM, handwritten analytical pages
├── train_biased.pt             # Local dataset file (ignored in git)
├── test_biased.pt              # Local dataset file (ignored in git)
└── test_unbiased.pt            # Local dataset file (ignored in git)
```

## Visual Results

### MNIST Training Curves
![MNIST Curves](figures/fig_01.png)

### First Convolution Filters
![First Conv Filters](figures/fig_02.png)

### Colored-MNIST Curves
![C-MNIST Curves](figures/fig_03.png)

### ResNet-18 Fine-Tuning Curves
![ResNet Fine-Tuning](figures/fig_04.png)

### GradCAM Examples
![GradCAM](figures/fig_05.png)

## Report

- Final PDF: [25280057_report.pdf](25280057_report.pdf)
- LaTeX source: [25280057_report.tex](25280057_report.tex)

The report is minimal, structured according to assignment tasks, and includes both generated visualizations and handwritten analytical attachments.

## Running the Notebook

1. Create/activate a Python environment.
2. Install dependencies used in the notebook (`torch`, `torchvision`, `matplotlib`, `numpy`, `grad-cam`).
3. Open [25280057_pa3.ipynb](25280057_pa3.ipynb) and run cells in order.

## Data Note

Large dataset artifacts are intentionally ignored for repository hygiene.

Ignored patterns include:
- `data/`
- `*.pt`

If you want to run the notebook end-to-end, place the required `.pt` files locally in the project directory before execution.
