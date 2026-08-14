# CAPTCHA Solver via Unsupervised Clustering

Solves simple CAPTCHA images using unsupervised K-means clustering — no labelled training data required. Characters are segmented from CAPTCHA images and grouped into clusters representing each letter/digit.

## Overview

Traditional CAPTCHA solvers rely on supervised learning and large labelled datasets. This project explores whether unsupervised clustering alone can learn character identities from raw pixel data, demonstrating that meaningful structure can be extracted without any manual annotation.

## Tech Stack

- **Language:** Python 3
- **Libraries:** NumPy, OpenCV (`cv2`), Matplotlib
- **Algorithm:** K-Means clustering, implemented from scratch (no `scikit-learn`)
- **Environment:** Jupyter Notebook

## Key Concepts

- Image preprocessing and character segmentation
- Feature extraction from raw pixel values
- K-Means clustering for unsupervised character recognition
- Cluster evaluation and accuracy analysis

## Project Structure

```
ai-captcha-solver-clustering/
├── captcha_solver.ipynb       # Main notebook
├── captcha_solver.ipynb.bak   # Notebook backup
├── captcha_imgs/              # Sample CAPTCHA images
│   ├── cap1.png
│   └── cap2.png
└── README.md
```

## How to Run

Requires Python 3.9+.

```bash
# Install dependencies
pip install numpy opencv-python matplotlib jupyter

# Launch notebook
jupyter notebook captcha_solver.ipynb
```

There is no `requirements.txt` in this repo — install the packages above directly.

## Approach

1. Load and preprocess CAPTCHA images (grayscale, threshold)
2. Segment individual characters from each image
3. Flatten character patches into feature vectors
4. Apply K-Means to cluster similar characters together
5. Map clusters to character labels and evaluate accuracy
