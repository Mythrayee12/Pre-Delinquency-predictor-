# Pre-Delinquency Predictor

A machine learning project that predicts loan pre-delinquency using RandomForest and XGBoost models. This project uses a dataset from Kaggle and demonstrates data preprocessing, model training, evaluation, and prediction.

## Dataset

The dataset used for this project is publicly available on Kaggle:

[Loan Default Dataset by Nikhil1e9](https://www.kaggle.com/datasets/nikhil1e9/loan-default)

## Project Overview

- Problem Statement: Predict whether a loan applicant is likely to become delinquent.
- Features: Includes financial and demographic data related to loan applicants.
- Target Variable: Loan delinquency (binary classification).

## Models Used

1. RandomForest Classifier
   - Ensemble learning method based on decision trees
   - Handles overfitting well and works for structured tabular data

2. XGBoost Classifier
   - Gradient boosting algorithm
   - High performance for tabular datasets with categorical and numerical features

## Project Workflow

1. Data Loading and Exploration
   - Load dataset from CSV
   - Explore missing values, distribution of features, and correlations

2. Data Preprocessing
   - Handle missing values
   - Encode categorical variables
   - Feature scaling if required

3. Model Training and Evaluation
   - Split dataset into training and test sets
   - Train RandomForest and XGBoost models
   - Evaluate using accuracy, confusion matrix, and ROC-AUC

4. Prediction
   - Predict loan delinquency for new applicants
   - Compare model performance

## Requirements

Create a requirements.txt file with the following packages:

pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
jupyter

## Notes

This project is intended for educational purposes and demonstrates a basic machine learning workflow.

You can extend the analysis with feature engineering, hyperparameter tuning, and model comparisons.

## Author

Mythrayee
GitHub: Mythrayee12
