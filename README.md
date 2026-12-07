# Telecom Customer Churn Prediction

A machine learning project designed to predict customer churn in the telecommunications sector using predictive analytics, ensemble learning, and an interactive Streamlit application.

> **Note:** This public repository contains a masked demonstration version of the project. Detailed preprocessing logic, model configurations, trained model artifacts, and original application implementation are intentionally withheld to protect intellectual property.

## Project Overview

Customer churn represents a significant financial challenge for telecommunications providers. This project explores how machine learning can identify customers at risk of leaving and support proactive customer retention strategies.

## Methodology

The project follows the CRISP-DM framework:

- Business Understanding
- Data Understanding
- Data Preparation
- Modeling
- Evaluation
- Deployment

## Dataset

The project uses a publicly available telecommunications dataset sourced from Kaggle.

| Metric | Value |
|---|---:|
| Customer Records | 3,333 |
| Total Variables | 11 |
| Input Features | 10 |
| Non-Churn Customers | 2,850 |
| Churn Customers | 483 |
| Churn Rate | 14.49% |

## Machine Learning Models

- Support Vector Machine (SVM)
- Random Forest
- XGBoost
- Stacking Classifier

The models were evaluated using classification metrics, class-weight balancing, and hyperparameter optimization through GridSearchCV.

## Model Performance

Reported test results after hyperparameter tuning:

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Stacking Classifier | 92% | 0.87 | 0.58 | 0.70 |
| Random Forest | 91% | 0.71 | 0.65 | 0.68 |
| XGBoost | 91% | 0.93 | 0.42 | 0.58 |
| SVM | 82% | 0.44 | 0.78 | 0.56 |

The tuned Stacking Classifier achieved the highest reported F1-score among the tuned models.

## Application Features

- Interactive customer churn dashboard
- Customer behavior analysis
- Customer attribute input interface
- Machine learning-based churn classification
- Business-oriented customer retention insights

## Responsible AI

The project considered responsible AI principles inspired by the SDAIA AI Ethics Framework, including fairness, privacy, transparency, and accountability.

## Built With

`Python` · `Pandas` · `NumPy` · `Scikit-learn` · `XGBoost` · `Streamlit` · `Plotly` · `Matplotlib` · `Seaborn` · `Joblib`

## Public Version Limitations

This repository is intended for portfolio and demonstration purposes. The public version does not include the original training pipeline, trained models, or operational prediction engine.

## Intellectual Property

This project was developed as part of an academic machine learning project. Original contributions remain subject to their respective ownership rights.

All rights reserved by the respective rights holders.
