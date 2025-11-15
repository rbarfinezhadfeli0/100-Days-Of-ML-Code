# Documentation: Day 1_Data PreProcessing.md

## File Metadata
- **File Path**: `/Code/Day 1_Data PreProcessing.md`
- **File Type**: Python Code Tutorial (Markdown)
- **Day**: 1
- **Topic**: Data Preprocessing
- **Dataset**: Data.csv
- **Primary Libraries**: NumPy, Pandas, Scikit-learn

## High-Level Overview

Complete data preprocessing pipeline covering 6 essential steps for preparing raw data for machine learning algorithms.

## Implementation Steps

1. **Import Libraries**: numpy, pandas
2. **Import Dataset**: Load CSV data  
3. **Handle Missing Data**: Use Imputer with mean strategy
4. **Encode Categorical Data**: LabelEncoder and OneHotEncoder
5. **Train/Test Split**: 80/20 split
6. **Feature Scaling**: StandardScaler normalization

## Code Structure

### Libraries Used
- **numpy**: Numerical computing
- **pandas**: Data manipulation
- **sklearn.preprocessing.Imputer**: Handle missing values
- **sklearn.preprocessing.LabelEncoder**: Encode labels
- **sklearn.preprocessing.OneHotEncoder**: Create dummy variables
- **sklearn.cross_validation.train_test_split**: Split data
- **sklearn.preprocessing.StandardScaler**: Feature scaling

### Key Components
- Missing value imputation using mean strategy
- Categorical variable encoding
- Feature scaling for normalization
- Train/test data splitting

## Dataset
- **File**: `Data.csv`
- **Location**: `../datasets/Data.csv`
- **Purpose**: Demonstration of preprocessing steps

## Related Files
- [README.md](../README_docs.md) - Day 1 entry
- [Info-graphs/Day 1.jpg](../Info-graphs/) - Visual guide
- [datasets/Data.csv](../datasets/Data.csv_docs.md) - Dataset documentation

## Keywords
Data Preprocessing, Missing Data, Categorical Encoding, Feature Scaling, Train Test Split, Imputation, StandardScaler, LabelEncoder, OneHotEncoder

## Usage
Execute code blocks sequentially in Python environment with scikit-learn, numpy, pandas, and matplotlib installed.

## Output
Preprocessed training and test sets ready for ML model fitting
