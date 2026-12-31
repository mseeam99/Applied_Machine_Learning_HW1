# Applied Machine Learning – Homework 1

This project was completed as part of CS 441: Applied Machine Learning at the University of Illinois Urbana-Champaign (UIUC).

## Project Overview

This project explores nearest neighbor search, clustering, image classification, and temperature prediction. It also uses FAISS to improve the performance of nearest neighbor search.

## Implementations

### 1. Image Retrieval and Clustering
- Euclidean distance (L2 distance)
- Nearest neighbor search from scratch
- K-Means clustering from scratch
- Cluster centroid visualization
- 1-Nearest Neighbor classification

### 2. Performance Optimization
- Exact nearest neighbor search using FAISS
- Approximate search using Locality Sensitive Hashing (LSH)
- Optimized K-Means clustering
- Execution time and accuracy comparison
- Confusion matrix visualization

### 3. Temperature Prediction
- K-Nearest Neighbors (KNN) regression
- Feature normalization
- Root Mean Squared Error (RMSE) evaluation
- Original vs. normalized feature comparison

### 4. Hyperparameter Tuning
- KNN classification with K = 1, 3, 5, 11, and 25
- KNN regression with different K values
- Validation-based model selection

## Datasets

- MNIST: 60,000 training images and 10,000 test images.
- Temperature Dataset: Historical temperature data from multiple cities used to predict Cleveland's temperature.

## Results

### MNIST Classification

| Metric | Result |
|---|---:|
| Best K | 3 |
| Validation Accuracy | 97.15% |
| Test Accuracy | 97.17% |
| Test Error | 2.83% |

### Temperature Prediction

| Method | Test RMSE |
|---|---:|
| Original Features (K=3) | 3.3136 |
| Original Features (K=5) | 3.1846 |
| Normalized Features (K=3) | 3.1002 |
| Normalized Features (K=5) | 2.9000 |
| Normalized Features (K=25) | 2.7714 |

## Technologies Used

- Python
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- Keras
- FAISS
- Google Colab

## How to Run

1. Open the Jupyter notebook in Google Colab.
2. Run the dependency installation cells.
3. Run all cells sequentially to reproduce the results.

## Author

Mohammad Iqbal Rasul Seeam

Master of Computer Science (MCS)

University of Illinois Urbana-Champaign
