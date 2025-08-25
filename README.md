# Machine Learning Algorithms Portfolio

A comprehensive collection of machine learning implementations demonstrating expertise in classical ML algorithms, neural networks, optimization techniques, and rigorous experimental methodology.

## 🚀 Overview

This repository showcases practical implementation skills across core machine learning domains, featuring from-scratch implementations of fundamental algorithms with rigorous evaluation methodologies. All projects include comprehensive experimental design with cross-validation, multiple datasets, and performance analysis.

## 📂 Project Structure

### 🧬 [Evolutionary Neural Networks](./ml-evolutionary-algs/)
**Alternative optimization approaches to traditional backpropagation**

- **Particle Swarm Optimization (PSO)** - Swarm intelligence for neural network weight optimization
- **Genetic Algorithms (GA)** - Evolutionary computation with crossover, mutation, and selection
- **Differential Evolution** - Population-based optimization with advanced mutation strategies
- **Features**: Multi-architecture support (0-2 hidden layers), 10-fold cross-validation, visualization tools
- **Datasets**: 6 real-world datasets (Abalone, Car, Forest Fires, Machine, Segmentation, Wine Quality)

### 🧠 [Neural Networks](./ml-neural-nets/)
**Comprehensive neural network architectures with rigorous evaluation**

- **Multi-Layer Feedforward Networks (MFNN)** - Backpropagation training with momentum
- **Radial Basis Function Networks (RBFNN)** - Gaussian RBF with multiple center selection algorithms
- **Center Selection Methods**: K-Means, PAM (Partition Around Medoids), Edited KNN
- **Features**: Variable architectures, automated hyperparameter selection, extensive pre-computed data splits
- **Advanced Techniques**: Gradient descent optimization, convergence monitoring, validation splitting

### 🎯 [Naive Bayes Classifier](./ml-naive-bayes/)
**Probabilistic classification with comprehensive validation**

- **Full Naive Bayes Implementation** - Probabilistic classification based on Bayes' theorem
- **Multiple Loss Functions**: Accuracy, Mean Square Error, Cross Entropy
- **Validation Approaches**: 10-fold CV, train/test splits, feature shuffling experiments
- **Features**: Laplace smoothing, multiple evaluation metrics, robustness testing
- **Datasets**: 5 classification datasets (Breast Cancer, Glass, House Votes, Iris, Soybean)

### 🔍 [Nearest Neighbor & Clustering](./ml-nearest-neighbor/)
**Instance-based learning with advanced optimization techniques**

- **KNN Variants**: Standard KNN, Edited KNN (noise reduction), Condensed KNN (set reduction)
- **Clustering Methods**: K-Means, PAM-NN (Partition Around Medoids)
- **Dual Functionality**: Both classification and regression support
- **Advanced Features**: Training set reduction analysis, multiple loss functions, performance visualization
- **Loss Functions**: Classification (Accuracy, Hinge), Regression (RMSE, Huber)

## 💡 Technical Skills Demonstrated

### **Machine Learning Expertise**
- **Classical Algorithms**: Naive Bayes, K-Nearest Neighbors, K-Means Clustering
- **Neural Networks**: Feedforward networks, RBF networks, backpropagation
- **Optimization**: PSO, Genetic Algorithms, Differential Evolution, Gradient Descent
- **Advanced Techniques**: Cross-validation, hyperparameter tuning, ensemble methods

### **Python & Scientific Computing**
- **Core Libraries**: NumPy (vectorized computations), Matplotlib (visualization)
- **Object-Oriented Design**: Clean, modular architecture with separation of concerns
- **Algorithm Implementation**: From-scratch implementations demonstrating deep understanding
- **Code Quality**: Well-documented, maintainable code with clear interfaces

### **Experimental Design & Validation**
- **Cross-Validation**: 10-fold CV across all projects for robust evaluation
- **Statistical Rigor**: Multiple loss functions, convergence criteria, performance metrics
- **Data Handling**: Multi-dataset evaluation, preprocessing pipelines, data splitting
- **Comparative Analysis**: Algorithm comparison, hyperparameter sensitivity analysis

### **Mathematical Foundations**
- **Probability Theory**: Bayes' theorem, conditional probability, statistical inference
- **Linear Algebra**: Matrix operations, vector computations, optimization
- **Calculus**: Gradient computation, backpropagation, convergence analysis
- **Statistics**: Cross-validation, significance testing, performance metrics

### **Research & Development**
- **Experimental Methodology**: Controlled experiments, statistical validation, reproducible results
- **Performance Analysis**: Multiple evaluation metrics, comparative studies, visualization
- **Documentation**: Comprehensive README files, clear project structure, usage instructions
- **Innovation**: Alternative training methods (evolutionary algorithms for neural networks)

## 🎯 Key Achievements

- **15+ Algorithm Implementations** - From scratch implementations demonstrating deep understanding
- **Rigorous Evaluation** - All projects include 10-fold cross-validation and multiple metrics
- **Multi-Domain Expertise** - Classification, regression, clustering, and optimization
- **Real-World Applications** - Tested on diverse datasets from UCI ML Repository
- **Advanced Techniques** - Evolutionary optimization, RBF networks, instance selection
- **Clean Architecture** - Well-structured, maintainable code following best practices

## 📊 Datasets & Applications

**Real-world datasets across multiple domains:**
- **Biological**: Abalone age prediction, Breast cancer diagnosis
- **Automotive**: Car evaluation classification
- **Environmental**: Forest fire prediction
- **Consumer**: Wine quality assessment
- **Image Processing**: Segmentation classification
- **Political**: Congressional voting patterns
- **Manufacturing**: Machine performance prediction

## 🔧 Quick Start

Each project includes a main driver script for easy execution:

```bash
# Neural Networks with Evolutionary Training
cd ml-evolutionary-algs && python src/driver.py

# Traditional Neural Networks (MFNN & RBF)
cd ml-neural-nets && python src/driver.py

# Naive Bayes Classification
cd ml-naive-bayes && python run.py

# Nearest Neighbor & Clustering
cd ml-nearest-neighbor && python src/driver.py
```

## 📈 Impact & Learning Outcomes

This portfolio demonstrates:
- **Theoretical Understanding**: Deep knowledge of ML fundamentals and mathematical foundations
- **Practical Implementation**: Ability to translate algorithms from theory to working code
- **Experimental Rigor**: Scientific approach to algorithm evaluation and comparison
- **Code Quality**: Professional-level Python development with clean, maintainable architecture
- **Problem Solving**: Innovative approaches like evolutionary neural network training
- **Research Skills**: Comprehensive evaluation methodologies and statistical analysis

---

*This portfolio represents a comprehensive exploration of machine learning fundamentals with emphasis on implementation depth, experimental rigor, and code quality. Each project demonstrates both theoretical understanding and practical programming skills essential for ML engineering roles.*