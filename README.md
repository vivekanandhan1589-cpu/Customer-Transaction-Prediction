# Customer-Transaction-Prediction
Machine Learning project to predict customer transactions using classification models.

## Project Overview
This project aims to predict whether a customer will make a transaction in the future.

## Domain
Banking

## Problem Statement
Identify customers who are likely to make a transaction irrespective of the amount.

## Dataset Information
- 200,000 rows
- 200 anonymized features
- Target variable (0 = No Transaction, 1 = Transaction)

## Steps Performed
- Data Cleaning
- Handling Imbalanced Dataset using SMOTE
- Feature Scaling
- Model Building
    - Logistic Regression
    - Random Forest
    - Gradient Boosting
- Model Comparison using ROC-AUC
- Final Model Selection

## Evaluation Metric
- ROC-AUC Score
- Precision
- Recall
- F1 Score

## Final Model
Gradient Boosting (Best ROC-AUC)

## Challenges Faced
- Imbalanced dataset (90:10 ratio)
- Anonymous features (no feature engineering possible)
- Accuracy not suitable metric

## Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn
