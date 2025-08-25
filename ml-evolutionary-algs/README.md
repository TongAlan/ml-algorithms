# Neural Network Training with Evolutionary Algorithms

This project implements neural network training using three different evolutionary algorithms: Particle Swarm Optimization (PSO), Genetic Algorithm (GA), and Differential Evolution.

## Overview

The project explores the effectiveness of evolutionary algorithms for training feedforward neural networks on various classification and regression datasets. Instead of traditional backpropagation, these algorithms optimize the network weights through evolutionary processes.

## Algorithms Implemented

- **Particle Swarm Optimization (PSO)** - Uses swarm intelligence to find optimal network weights
- **Genetic Algorithm (GA)** - Applies evolutionary principles like crossover, mutation, and selection
- **Differential Evolution** - Uses population-based optimization with mutation and recombination

## Features

- Supports both classification and regression tasks
- 10-fold cross-validation for robust evaluation
- Multiple network architectures (0, 1, and 2 hidden layers)
- Configurable hyperparameters for each algorithm
- Support for multiple datasets (Abalone, Car, Segmentation, Forest Fires, Machine, Wine Quality)

## Entry Point

Run the main experiment using:
```bash
python src/driver.py
```

The driver file contains the main experimental setup that runs all three algorithms on various datasets with predefined hyperparameters.

## Project Structure

- `src/driver.py` - Main entry point with experimental design
- `src/network.py` - Neural network implementation
- `src/training/` - Training algorithms (PSO, GA, Differential Evolution)
- `src/util/` - Utility functions including activation functions
- `src/video/` - Visualization scripts for algorithm behavior
- `data/` - Training datasets