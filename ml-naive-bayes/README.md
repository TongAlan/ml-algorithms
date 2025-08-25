# Naive Bayes Classifier

This project implements a Naive Bayes classifier with comprehensive evaluation using multiple validation techniques and loss functions.

## Overview

The project provides a complete implementation of the Naive Bayes classification algorithm with extensive testing on multiple datasets. It includes three different evaluation approaches: cross-fold validation, train/test splits, and feature shuffling experiments.

## Features

- **Naive Bayes Classification** - Probabilistic classifier based on Bayes' theorem
- **Multiple Validation Methods**:
  - 10-fold cross-validation
  - 80/20 train/test split (25 iterations)
  - 80/20 split with 10% feature shuffling
- **Loss Function Analysis**:
  - Accuracy calculation
  - Mean Square Error (MSE)
  - Cross Entropy Error
- **Multiple Datasets**: Breast Cancer, Glass, House Votes, Iris, Soybean

## Entry Point

Run the complete evaluation suite using:
```bash
python run.py
```

The main script runs all three types of evaluations (cross-validation, train/test split, and feature shuffling) on all datasets with n=25 iterations where applicable.

## Project Structure

- `run.py` - Main entry point with experimental design and evaluation
- `classify.py` - Core Naive Bayes classification implementation
- `naive_bayes.py` - Naive Bayes algorithm logic
- `preprocessor.py` - Data preprocessing utilities
- `validation.py` - Cross-validation and data splitting functions
- `loss_function.py` - Loss function implementations (MSE, Cross Entropy)
- `data/` - Training and test datasets

## Output

The program outputs detailed results including:
- Average accuracy across all folds/iterations
- Mean Square Error Loss
- Cross Entropy Error Loss

Results are displayed for each dataset under different testing conditions.
