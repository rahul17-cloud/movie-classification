# IMDb Movies India Analysis

## Overview
This project analyzes IMDb movies data from India to predict movie ratings using machine learning techniques. It includes comprehensive data preprocessing, feature engineering, and predictive modeling.

## Dataset
- **File**: `IMDb Movies India.csv`
- **Size**: 15,511 movies
- **Features**: Name, Year, Duration, Genre, Rating, Votes, Director, and three Actor columns

## Project Structure
```
├── IMDb Movies India.csv          # Dataset with Indian movie information
├── IMDb_India_Movies.ipynb        # Main analysis notebook
└── README.md                       # This file
```

## Key Features

### Data Preprocessing
- Handle missing values using median imputation for numerical features
- Use most frequent value imputation for categorical features
- Clean and convert numerical columns

### Categorical Encoding
- **Label Encoding** for Director and Actor names
- **One-Hot Encoding** for Genre to create binary features

### Feature Engineering
- Calculate director-wise average rating and movie count
- Calculate genre-wise average rating
- Create derived features for improved model performance

### Machine Learning
- **Model**: Random Forest Regressor
- **Target**: Movie Rating prediction
- **Train-Test Split**: 80% training, 20% testing
- **Evaluation Metrics**: Mean Squared Error (MSE), R² Score

## Libraries Used
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical operations
- **scikit-learn** - Machine learning and preprocessing
  - Random Forest Regressor
  - Train-test split
  - GridSearchCV for hyperparameter tuning
  - Label & One-Hot Encoders
  - StandardScaler for feature scaling

## Workflow
1. Load and explore the dataset
2. Preprocess and handle missing values
3. Encode categorical variables
4. Engineer new features from existing data
5. Prepare feature set for modeling
6. Split data into training and testing sets
7. Scale numeric features
8. Train Random Forest model
9. Evaluate model performance

## How to Run
1. Open `IMDb_India_Movies.ipynb` in Jupyter Notebook or JupyterLab
2. Execute cells sequentially to run the analysis
3. View results and model performance metrics

## Author
Rahul

## Status
Minor project - Data analysis and machine learning on Indian cinema dataset
