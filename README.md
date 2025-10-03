# DA5401 Assignment 5: Visualizing Data Veracity Challenges in Multi-Label Classification

**Name:** Ayush Kumar  
**Roll Number:** DA24S019  

---

## Overview

This repository contains the code and data for **DA5401 Assignment 5**, which focuses on visualizing data veracity challenges in the **Yeast dataset** for multi-label classification.

The assignment objectives are:

1. Preprocess gene expression data.
2. Apply **t-SNE** to reduce dimensionality and visualize:
   - Noisy / ambiguous labels
   - Outliers
   - Hard-to-learn samples
3. Apply **Isomap** to study the global manifold structure.
4. Compare t-SNE and Isomap embeddings to understand local vs. global structure and classification difficulty.

---

## Files

- **`yeast.arff`**: The Yeast dataset (features and labels) in ARFF format.  
- **`Code.ipynb`**: Jupyter Notebook containing:
  - Data preprocessing and scaling
  - Color labeling for visualization
  - t-SNE experiments with multiple perplexities
  - Outlier detection
  - Isomap embedding
  - Side-by-side comparison of t-SNE vs. Isomap
  - Plots and markdown analysis

---

## Instructions

1. Clone/download this repository.  
2. Ensure Python 3.x is installed with required libraries:
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn
