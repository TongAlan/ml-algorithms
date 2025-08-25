# K-Nearest Neighbors and Clustering Algorithms

This project implements various nearest neighbor and clustering algorithms for both classification and regression tasks, with comprehensive evaluation and visualization capabilities.

## Overview

The project explores different approaches to instance-based learning, including traditional k-nearest neighbors (KNN) and its variants, as well as clustering-based nearest neighbor algorithms. All algorithms are evaluated using 10-fold cross-validation on multiple datasets.

## Algorithms Implemented

### K-Nearest Neighbors Variants
- **Standard KNN** - Traditional k-nearest neighbors algorithm
- **Edited KNN** - Removes noisy training examples to improve accuracy
- **Condensed KNN** - Reduces training set size while maintaining performance

### Clustering-Based Methods
- **K-Means Clustering** - Used for prototype selection in nearest neighbor classification
- **PAM-NN (Partition Around Medoids)** - Alternative clustering approach for prototype selection

## Features

- Supports both **classification** and **regression** tasks
- **10-fold cross-validation** for robust performance evaluation
- **Multiple loss functions**:
  - Classification: Accuracy, Hinge Loss
  - Regression: RMSE, Huber Loss
- **Data visualization** using matplotlib for performance comparison
- **Training set reduction** tracking (especially useful for edited/condensed variants)
- **Multiple datasets**: Abalone, Car, Image Segmentation, Forest Fires, Machine, Wine Quality

## Entry Point

Run the complete experimental suite using:
```bash
python src/driver.py
```

The driver file conducts extensive experiments across all algorithms and datasets with multiple k-values (5, 25, 50), displaying results and generating performance charts.

## Project Structure

- `src/driver.py` - Main entry point with complete experimental design
- `src/algorithms/` - Algorithm implementations
  - `knn.py` - Standard K-Nearest Neighbors
  - `edited_knn.py` - Edited KNN variant
  - `condensed_knn.py` - Condensed KNN variant
  - `k_means.py` - K-Means clustering
  - `pam_nn.py` - PAM-based nearest neighbor
- `src/datasets/data_set.py` - Dataset loading and preprocessing
- `src/loss.py` - Loss function implementations
- `src/util.py` - Utility functions
- `data/` - Training datasets and test data

## Output

The program provides:
- Detailed accuracy/error metrics for each fold
- Average performance across all folds
- Training set size reduction statistics
- Matplotlib charts comparing algorithm performance
- K-value sensitivity analysis

**Note**: Running the complete experimental suite takes several hours due to cross-validation across all algorithm and dataset combinations.