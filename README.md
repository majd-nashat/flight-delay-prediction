# ✈️ Flight Delay Prediction

## Overview
Predicting whether a US flight will be delayed by 15+ minutes using Machine Learning.

## Dataset
US Domestic Flight Data - January 2024 (560,955 flights)

## Steps
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Class Imbalance Handling (SMOTE)
- Model Training & Comparison

## Models
| Model | Accuracy | Recall (Delayed) |
|---|---|---|
| Logistic Regression | 57% | 0.57 |
| Random Forest | 74% | 0.45 |
| XGBoost | 73% | 0.52 |

## Winner: XGBoost ✅
Best balance between accuracy and recall for detecting real delays.

## Libraries
pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, imbalanced-learn
