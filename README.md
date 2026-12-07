# Telecom Customer Churn Prediction

[النسخة العربية](README.ar.md)

## Project Overview

An academic machine learning project focused on analyzing telecommunications customer data to identify patterns associated with customer churn and predict the likelihood of customer attrition.

The project explores the application of data analytics and machine learning techniques to support customer retention strategies and data-driven business decision-making within the telecommunications industry.

## Project Objectives

- Process and prepare customer data for analysis.
- Perform exploratory data analysis (EDA).
- Identify patterns associated with customer churn.
- Address class imbalance in predictive modeling.
- Develop and evaluate machine learning classification models.
- Compare model performance using multiple evaluation metrics.
- Support data-driven customer retention strategies.

## Dataset Description

The project utilized a publicly available telecommunications customer churn dataset sourced from Kaggle.

The dataset includes:

- 3,333 customer records.
- 10 predictor variables.
- A binary customer churn target.
- 483 churned customers, representing approximately 14.49% of the dataset.

The original dataset is not redistributed within this repository.

## Technologies and Tools

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Plotly
- Streamlit
- Joblib

## Project Methodology

1. Data collection and understanding.
2. Data cleaning and preprocessing.
3. Exploratory data analysis.
4. Feature preparation.
5. Class imbalance management.
6. Machine learning model development.
7. Model evaluation and performance comparison.
8. Interpretation of analytical results.
9. Development of an interactive application interface.

## Machine Learning Models

Four classification models were developed and evaluated:

- Support Vector Machine (SVM)
- Random Forest
- XGBoost
- Stacking Ensemble

## Model Performance

The following results summarize the performance of the models evaluated during the original academic project.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Stacking Ensemble | 0.92 | 0.87 | 0.58 | 0.70 |
| Random Forest | 0.91 | 0.71 | 0.65 | 0.68 |
| XGBoost | 0.91 | 0.93 | 0.42 | 0.58 |
| SVM | 0.82 | 0.44 | 0.78 | 0.56 |

The Stacking Ensemble achieved the highest overall accuracy and F1-score among the evaluated models.

XGBoost demonstrated the highest precision, while SVM achieved the highest recall, highlighting the importance of evaluating predictive models beyond accuracy alone.

## Business Relevance

Customer churn prediction can support telecommunications companies in understanding customer behavior and improving customer retention strategies.

Potential business applications include:

- Identifying customers at risk of leaving.
- Supporting targeted retention initiatives.
- Improving customer relationship management.
- Supporting customer segmentation.
- Informing data-driven business decisions.

These applications represent potential use cases rather than measured business outcomes.

## Technical Skills Demonstrated

- Data Analytics
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Imbalanced Data Handling
- Machine Learning
- Ensemble Learning
- Predictive Analytics
- Model Evaluation
- Data Visualization
- Interactive Application Development
- Analytical Thinking and Problem-Solving
- Academic Research



## Publication Scope

This repository is presented as a professional portfolio demonstration of the technical and analytical skills developed throughout the original academic project.

The publicly available materials represent selected and simplified components of the project and do not constitute its complete original implementation.

The original training code, detailed feature engineering procedures, model optimization configurations, trained model artifacts, and proprietary implementation details are intentionally excluded.

The published application demonstration does not perform live predictions.

The repository is not intended to reproduce the complete original research workflow or its reported results.

## Contributions and Intellectual Property

The original project was developed as part of an academic team-based assignment.

This repository does not claim exclusive individual ownership of the complete project or disregard the contributions of other team members.

External datasets, libraries, and third-party resources remain subject to their respective ownership rights and licensing terms.

## Usage Rights

All rights are reserved by their respective owners.

This repository is intended for professional portfolio and project demonstration purposes.

It is not an open-source project.

For further information, please refer to the [LICENSE](LICENSE) file.
