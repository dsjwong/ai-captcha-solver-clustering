# CAPTCHA Solver via Unsupervised Clustering

Solves simple CAPTCHA images using unsupervised K-means clustering — no labelled training data required. Characters are segmented from CAPTCHA images and grouped into clusters representing each letter/digit.

## Overview

Traditional CAPTCHA solvers rely on supervised learning and large labelled datasets. This project explores whether unsupervised clustering alone can learn character identities from raw pixel data, demonstrating that meaningful structure can be extracted without any manual annotation.

## Tech Stack

- **Language:** Python 3
- **Libraries:** NumPy, scikit-learn, matplotlib, PIL/OpenCV
- **Algorithm:** K-Means Clustering
- **Environment:** Jupyter Notebook

## Key Concepts

- Image preprocessing and character segmentation
- Feature extraction from raw pixel values
- K-Means clustering for unsupervised character recognition
- Cluster evaluation and accuracy analysis

## Project Structure

```
ai-captcha-solver-clustering/
├── captcha_solver.ipynb   # Main notebook
└── captcha_imgs/                                  # CAPTCHA image dataset
```

## How to Run

```bash
# Install dependencies
pip install numpy scikit-learn matplotlib pillow jupyter

# Launch notebook
jupyter notebook captcha_solver.ipynb
```

## Approach

1. Load and preprocess CAPTCHA images (grayscale, threshold)
2. Segment individual characters from each image
3. Flatten character patches into feature vectors
4. Apply K-Means to cluster similar characters together
5. Map clusters to character labels and evaluate accuracy

## Environment

Developed and tested with:

- Python 3.9+
- Jupyter Notebook / JupyterLab

Install dependencies:

```bash
pip install -r requirements.txt      # if provided
# or manually: pip install numpy pandas matplotlib scikit-learn torch torchvision
```

Open notebooks in order — each notebook builds on outputs from the previous one.
