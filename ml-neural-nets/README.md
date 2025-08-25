# Neural Networks: Multi-Layer Feedforward and Radial Basis Function

This project implements and compares two different neural network architectures: Multi-Layer Feedforward Neural Networks (MFNN) and Radial Basis Function Neural Networks (RBFNN) for both classification and regression tasks.

## Overview

The project explores the effectiveness of different neural network architectures using comprehensive experimental design. It includes implementations of both MFNN trained with backpropagation and RBFNN with various center selection algorithms, evaluated using cross-validation on multiple datasets.

## Neural Network Types

### Multi-Layer Feedforward Neural Network (MFNN)
- **Backpropagation training** with momentum
- **Variable architecture**: 0, 1, and 2 hidden layers
- **Configurable parameters**: learning rate, momentum, convergence criteria
- **Sigmoid activation functions**

### Radial Basis Function Neural Network (RBFNN)  
- **Gaussian radial basis functions** in hidden layer
- **Multiple center selection algorithms**:
  - K-Means clustering
  - PAM (Partition Around Medoids)
  - Edited KNN
- **Linear output layer** with gradient descent training
- **Pre-computed center data** stored in `rbf-data/` directory

## Features

- Supports both **classification** and **regression** tasks
- **10-fold cross-validation** for robust evaluation
- **Multiple datasets**: Abalone, Car, Segmentation, Forest Fires, Machine, Wine Quality
- **Performance metrics**: Accuracy (classification), MSE (regression)
- **Automated hyperparameter selection**
- **Training/validation split** (80/20) within each fold

## Entry Point

Run the complete neural network experiments using:
```bash
python src/driver.py
```

The driver runs both MFNN and RBFNN experiments across all datasets with different configurations and center selection algorithms.

## Project Structure

- `src/driver.py` - Main entry point with experimental design
- `src/networks/`
  - `mfnn.py` - Multi-Layer Feedforward Neural Network implementation
  - `rbfnn.py` - Radial Basis Function Neural Network implementation
- `src/centers/` - Center selection algorithms for RBFNN
  - `k_means.py` - K-Means clustering
  - `pam_nn.py` - PAM-based center selection
  - `edited_knn.py` - Edited KNN for center selection
- `src/data/data_set.py` - Dataset loading and preprocessing utilities
- `src/activation_functions.py` - Neural network activation functions
- `rbf-data/` - Pre-computed training/test/center splits for RBFNN experiments
- `data/` - Original datasets

## Experimental Design

The project runs comprehensive experiments including:

1. **MFNN with different architectures** (0, 1, 2 hidden layers)
2. **RBFNN with three center selection methods** (K-Means, PAM, Edited KNN)
3. **Both classification and regression** tasks
4. **Cross-validation** on 6 different datasets
5. **Performance comparison** between network types

## Output

Results include:
- Fold-by-fold accuracy/error metrics
- Average performance across all cross-validation folds  
- Architecture comparison (for MFNN)
- Center selection algorithm comparison (for RBFNN)

**Note**: The `rbf-data/` directory contains pre-computed data splits with centers calculated using √n clusters, where n is the dataset size, to avoid recomputing centers for each experiment.