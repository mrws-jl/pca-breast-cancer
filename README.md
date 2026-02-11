# PCA from Scratch — Breast Cancer Dataset

## Overview

This project implements **Principal Component Analysis (PCA)** from scratch using NumPy on the Breast Cancer Wisconsin (Diagnostic) dataset.

The goal is to:
- Standardize features
- Compute the covariance matrix
- Perform eigen-decomposition
- Reduce dimensionality
- Analyze explained variance
- Validate results with sklearn

---

## Dataset

- 569 samples  
- 30 numerical features  
- Target: Malignant (M) / Benign (B)

All features were standardized before PCA.

---

## Mathematical Steps

**Standardization**
X_scaled = (X - μ) / σ

**Covariance Matrix**
Σ = (1 / (n - 1)) XᵀX

**Eigen-Decomposition**
Σv = λv

**Explained Variance Ratio**
λᵢ / Σλ

**Projection**
Z = X_scaled · V_k

---

## Results

- Sum of eigenvalues ≈ 30  
- 10 principal components retain ~95% of variance  
- Clear separation between tumor classes in PC1–PC2 space  
- Results match sklearn.PCA

---

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn (for validation)

---

## Conclusion

This project demonstrates a full mathematical implementation of PCA from scratch, validates theoretical properties, and confirms results using sklearn.
