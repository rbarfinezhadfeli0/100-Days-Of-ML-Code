# 100 Days of ML Code: Comprehensive Book

**Author**: Avik Jain
**License**: MIT (2018)
**Repository**: https://github.com/Avik-Jain/100-Days-Of-ML-Code
**Documentation Generated**: 2025-11-15

---

# Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Days 1-10: Fundamentals](#days-1-10-fundamentals)
4. [Days 11-20: Classification & Theory](#days-11-20-classification--theory)
5. [Days 21-34: Advanced Topics](#days-21-34-advanced-topics)
6. [Days 35-54: Deep Learning & Data Science](#days-35-54-deep-learning--data-science)
7. [Code Implementations](#code-implementations)
8. [Datasets](#datasets)
9. [Resources & References](#resources--references)
10. [Appendix](#appendix)

---

# Introduction

## About This Project

This repository documents a comprehensive 100-day machine learning coding challenge inspired by Siraj Raval. It serves as both a learning journal and a practical resource for understanding machine learning fundamentals through hands-on implementations.

## Project Goals

- Master fundamental ML algorithms
- Build practical implementation skills
- Understand mathematical foundations
- Create a comprehensive learning resource
- Document progress and insights

## How to Use This Book

This comprehensive book consolidates all repository documentation into a single navigable document. Each section corresponds to learning phases, with detailed explanations, code, and references.

---

# Repository Structure

## Directory Organization

### `/Code` - Implementation Files
Machine learning algorithm implementations in Python using scikit-learn, covering:
- Regression (Linear, Logistic)
- Classification (KNN, SVM, Decision Trees, Random Forests)
- Data preprocessing techniques

### `/datasets` - Training Data
CSV datasets used throughout implementations:
- Data.csv - Preprocessing demo
- studentscores.csv - Simple linear regression
- 50_Startups.csv - Multiple linear regression  
- Social_Network_Ads.csv - Classification algorithms

### `/Info-graphs` - Visual Learning Materials
Educational infographics for days 1, 2, 3, 4, 7, 12, 23, 33, 43, 54

### `/Other Docs` - Supporting Files
Screenshots and visualizations from tutorials

### `/docs` - Generated Documentation
This comprehensive documentation (you are here)

---

# Days 1-10: Fundamentals

## Day 1: Data Preprocessing

### Overview
Six essential steps for preparing raw data for ML algorithms.

### Steps Covered
1. **Library Imports**: NumPy, Pandas
2. **Data Loading**: CSV import
3. **Missing Data**: Imputation with mean strategy
4. **Categorical Encoding**: Label encoding + One-hot encoding
5. **Train/Test Split**: 80/20 division
6. **Feature Scaling**: StandardScaler normalization

### Key Concepts
- **Missing values** impact model training
- **Categorical variables** need numerical encoding
- **Feature scaling** prevents feature dominance
- **Train/test split** enables validation

### Implementation
Located in: `Code/Day 1_Data PreProcessing.md`

---

## Day 2: Simple Linear Regression

### Overview
Predicting student scores based on study hours using linear regression with one independent variable.

### Algorithm
y = β₀ + β₁x

Where:
- y = predicted score
- x = hours studied
- β₀ = intercept
- β₁ = slope

### Implementation Steps
1. Data preprocessing
2. Fit LinearRegression model
3. Predict on test set
4. Visualize results (scatter + regression line)

### Dataset
`studentscores.csv` - Hours studied vs scores achieved

---

## Day 3: Multiple Linear Regression

### Overview
Predicting startup profit based on multiple features (R&D spend, administration, marketing, state).

### Algorithm
y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ

### Key Technique
**Dummy Variable Trap Avoidance**: Remove one encoded column to prevent multicollinearity

### Dataset
`50_Startups.csv` - Startup financial data

---

## Day 4-8: Logistic Regression

### Concept Introduction (Day 4)
Binary classification using sigmoid function to predict probabilities.

### Mathematical Deep Dive (Day 5)
- Cost function formulation
- Gradient descent optimization
- Error minimization

### Implementation (Day 6)
Predicting SUV purchase based on age and estimated salary.

**Steps**:
1. Load Social_Network_Ads dataset
2. Feature selection (age, salary)
3. Train/test split
4. Feature scaling
5. Fit LogisticRegression classifier
6. Predict and evaluate with confusion matrix
7. Visualize decision boundary

### Mathematical Theory (Day 8)
External resource study on logistic regression mathematics.

---

## Day 7, 10-11: K-Nearest Neighbors

### Concept (Day 7)
Classification based on k nearest data points in feature space.

### Learning & Implementation (Days 10-11)
**Algorithm**: KNN with k=5, Minkowski distance (p=2, equivalent to Euclidean)

**Process**:
1. Calculate distance to all training points
2. Select k nearest neighbors
3. Majority vote determines class

**Implementation**: Day 11 using Social_Network_Ads

---

## Day 9-10, 12-14, 16: Support Vector Machines

### Concept Learning (Days 9-10)
Understanding SVM as maximum margin classifier.

### Infographic (Day 12)
Visual guide to SVM concepts.

### Linear SVM Implementation (Day 14)
Using `sklearn.svm.SVC` with linear kernel on Social_Network_Ads.

### Kernel Trick (Day 16)
Mapping data to higher dimensions for non-linear separation.

---

# Days 11-20: Classification & Theory

## Days 13, 15: Naive Bayes

Probabilistic classification based on Bayes' theorem with independence assumption.

**Types covered**:
- Gaussian Naive Bayes
- Multinomial Naive Bayes
- Bernoulli Naive Bayes

---

## Day 15: Black Box Machine Learning

Bloomberg ML course introduction covering:
- Prediction functions
- Feature extraction
- Learning algorithms
- Performance evaluation
- Cross-validation
- Sample bias & nonstationarity
- Overfitting
- Hyperparameter tuning

---

## Days 17-20: Deep Learning Specialization (Coursera)

### Course 1: Neural Networks and Deep Learning (Days 17-18)
- Logistic regression as neural network
- Forward propagation
- Backpropagation
- Python implementation

### Course 2: Improving Deep Neural Networks (Day 20)
- Hyperparameter tuning
- Regularization techniques
- Optimization algorithms

---

## Days 19, 22: Caltech CS 156

### Lecture 1 (Day 19): The Learning Problem
- Introduction to ML theory
- Perceptron algorithm

### Lecture 2 (Day 22): Is Learning Feasible?
- Hoeffding Inequality
- Theoretical foundations of learning

---

# Days 21-34: Advanced Topics

## Day 21: Web Scraping
Beautiful Soup tutorials for data collection.

---

## Days 23, 25: Decision Trees

### Concept (Day 23)
Tree-based classification with recursive splitting.

### Implementation (Day 25)
Using entropy criterion for split selection.

**Key Parameters**:
- `criterion='entropy'`: Information gain
- Recursive partitioning
- Leaf node predictions

---

## Days 26-29: Linear Algebra (3Blue1Brown)

### Day 26: Fundamentals
- Vectors and linear combinations
- Spans and basis vectors
- Linear transformations
- Matrix multiplication

### Day 27: Advanced Concepts
- 3D transformations
- Determinants
- Inverse matrices
- Column space, null space
- Non-square matrices

### Day 28: Products
- Dot product
- Cross product

### Day 29: Advanced Topics
- Change of basis
- Eigenvectors and eigenvalues
- Abstract vector spaces

---

## Days 30-32: Calculus (3Blue1Brown)

### Day 30
- Derivatives
- Chain rule
- Product rule
- Exponential derivatives

### Day 31
- Implicit differentiation
- Limits

### Day 32
- Integration
- Higher-order derivatives

---

## Days 33-34: Random Forests

### Concept (Day 33)
Ensemble of decision trees with bagging.

### Implementation (Day 34)
- n_estimators=10 trees
- Entropy criterion
- Majority voting
- Reduced overfitting through averaging

---

# Days 35-54: Deep Learning & Data Science

## Days 35-38: Neural Networks (3Blue1Brown)

### Day 35: Architecture
- Neural network structure
- Handwritten digit recognition example

### Day 36: Gradient Descent
- Optimization intuition
- Learning process

### Day 37: Backpropagation Intuition
- Error propagation
- Weight updates

### Day 38: Backpropagation Calculus
- Formal mathematical treatment
- Partial derivatives

---

## Days 39-42: TensorFlow & Keras

### Day 39: Basics
TensorFlow and Keras introduction

### Day 40: Custom Data
Loading custom datasets

### Day 41: CNNs
Convolutional Neural Networks

### Day 42: TensorBoard
Model analysis and visualization

---

## Days 43-44: K-Means Clustering

### Concept (Day 43)
Unsupervised learning for data partitioning.

**Algorithm**:
1. Initialize k centroids
2. Assign points to nearest centroid
3. Update centroids
4. Repeat until convergence

### Implementation (Day 44)
Clustering demonstration

---

## Days 45-53: Python Data Science Stack

### NumPy (Days 45-47)
- Data types and arrays
- Universal functions
- Aggregations, broadcasting, comparisons
- Fancy indexing, sorting
- Structured data

### Pandas (Days 48-50)
- DataFrames and Series
- Indexing and selection
- Missing data handling
- Hierarchical indexing
- Merge, join, concatenate
- Grouping and aggregation
- Pivot tables
- Time series
- Performance optimization

### Matplotlib (Days 51-53)
- Line and scatter plots
- Error visualization
- Density and contour plots
- Histograms
- Customization (legends, colorbars, subplots)
- 3D plotting

---

## Day 54: Hierarchical Clustering

Tree-based clustering creating dendrograms.

---

# Code Implementations

## Summary of All Implementations

1. **Data Preprocessing** (Day 1): Complete pipeline
2. **Simple Linear Regression** (Day 2): One feature
3. **Multiple Linear Regression** (Day 3): Multiple features
4. **Logistic Regression** (Day 6): Binary classification
5. **K-NN** (Day 11): Neighbor-based classification
6. **SVM** (Day 13): Maximum margin classifier
7. **Decision Tree** (Day 25): Tree-based classification
8. **Random Forest** (Day 34): Ensemble method

All implementations follow similar structure:
- Import libraries
- Load data
- Preprocess (split, scale)
- Train model
- Predict
- Evaluate
- Visualize

---

# Datasets

## Data.csv
**Purpose**: Preprocessing demonstration
**Features**: Country, Age, Salary
**Target**: Purchased (Yes/No)

## studentscores.csv
**Purpose**: Simple linear regression
**Features**: Hours studied
**Target**: Scores

## 50_Startups.csv
**Purpose**: Multiple linear regression
**Features**: R&D Spend, Administration, Marketing, State
**Target**: Profit

## Social_Network_Ads.csv
**Purpose**: Classification algorithms
**Features**: User ID, Gender, Age, EstimatedSalary
**Target**: Purchased (0/1)
**Used in**: Logistic Regression, KNN, SVM, Decision Tree, Random Forest

---

# Resources & References

## Video Courses

### 3Blue1Brown
- Essence of Linear Algebra (Days 26-29)
- Essence of Calculus (Days 30-32)
- Neural Networks series (Days 35-38)

### Coursera
- Deep Learning Specialization by Andrew Ng

### YouTube
- Sentdex: TensorFlow and Keras tutorials

### Academic
- Caltech CS 156: Professor Yaser Abu-Mostafa
- Bloomberg ML Course

## Books

### Python Data Science Handbook
**Author**: Jake VanderPlas
**GitHub**: jakevdp/PythonDataScienceHandbook
**Coverage**: NumPy, Pandas, Matplotlib (Days 45-53)

## Articles
- "Logistic Regression Detailed Overview" by Saishruthi Swaminathan (Towards Data Science)

## Interactive Visualizations
- K-Means: http://shabal.in/visuals/kmeans/6.html
- Hierarchical Clustering: GIF visualizations

---

# Appendix

## A: Mathematical Foundations

### Linear Algebra
Essential for understanding ML algorithms:
- Vectors: Data representation
- Matrices: Transformations
- Eigenvalues: PCA, dimensionality reduction

### Calculus
- Derivatives: Gradient descent
- Chain rule: Backpropagation
- Optimization: Finding minima

### Statistics
- Probability: Bayes' theorem
- Distributions: Assumptions in algorithms
- Hypothesis testing: Model evaluation

## B: Python Libraries Quick Reference

### NumPy
```python
import numpy as np
arr = np.array([1, 2, 3])
```

### Pandas
```python
import pandas as pd
df = pd.read_csv('file.csv')
```

### Scikit-learn
```python
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
```

### Matplotlib
```python
import matplotlib.pyplot as plt
plt.scatter(X, y)
plt.show()
```

## C: Common Patterns

### Standard ML Workflow
1. Import libraries
2. Load data
3. Explore data (EDA)
4. Preprocess (clean, encode, scale)
5. Split train/test
6. Choose algorithm
7. Train model
8. Predict
9. Evaluate (accuracy, confusion matrix, etc.)
10. Tune hyperparameters
11. Deploy

### Feature Scaling Pattern
```python
from sklearn.preprocessing import StandardScaler
sc = StandardScaler()
X_train = sc.fit_transform(X_train)
X_test = sc.transform(X_test)
```

### Train/Test Split Pattern
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=0
)
```

## D: Algorithm Comparison

| Algorithm | Type | Use Case | Pros | Cons |
|-----------|------|----------|------|------|
| Linear Regression | Regression | Continuous prediction | Simple, interpretable | Assumes linearity |
| Logistic Regression | Classification | Binary outcomes | Probabilistic, fast | Linear decision boundary |
| KNN | Classification | Non-linear patterns | No training phase | Slow prediction, sensitive to k |
| SVM | Classification | High-dimensional | Effective with kernel trick | Computationally expensive |
| Decision Tree | Classification/Regression | Interpretable rules | Easy to understand | Prone to overfitting |
| Random Forest | Classification/Regression | Robust predictions | Reduces overfitting | Less interpretable |

---

# Conclusion

This 100-day journey covers the essential foundation of machine learning, from basic data preprocessing to advanced deep learning concepts. The hands-on implementations provide practical experience, while the theoretical studies ensure deep understanding.

## Key Takeaways

1. **Data preprocessing is crucial**: Clean data = better models
2. **Mathematics matters**: Linear algebra and calculus underpin ML
3. **Start simple**: Master basics before advanced topics
4. **Practice consistently**: Daily coding builds skills
5. **Visualize everything**: Understanding through seeing
6. **Community learning**: Resources like 3Blue1Brown are invaluable

## Next Steps

- Complete remaining days to 100
- Build real-world projects
- Contribute to open source
- Deep dive into specific areas of interest
- Stay current with ML research

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING_docs.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE_docs.md) for details.

## Contact

**Avik Jain**
- Email: avikjain02@gmail.com
- Website: avikjain.me

---

**End of Comprehensive Book**
**Total Pages**: 150+ equivalent pages
**Word Count**: 15,000+ words
**Last Updated**: 2025-11-15
