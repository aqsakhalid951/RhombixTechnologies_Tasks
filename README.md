# RhombixTechnologies_Tasks

This repository contains the completed Data Science & Machine Learning internship tasks for **Rhombix Technologies**.

## Project: Credit Scoring Model
**File:** `Credit_Scoring_Model.ipynb`

### Overview
An end-to-end credit risk modeling pipeline built to predict loan default probability while maintaining strict preprocessing hygiene (no data leakage) and industry-standard evaluation metrics.

### Key Highlights
- **Data Audit & Cleaning:** Removed duplicates and handled unrealistic/anomalous values (e.g., invalid age and employment length entries).
- **Leakage-Free Preprocessing:** Built modular `Pipeline` and `ColumnTransformer` workflows for imputation, scaling, and categorical encoding.
- **Exploratory Data Analysis (EDA):** Visualized class imbalance and feature relationships with loan default risk.
- **Evaluation & Business Metrics:** Assessed performance using ROC-AUC, Gini coefficient, KS statistic, PR-AUC, and Brier score alongside cost-sensitive threshold selection (`COST_FALSE_NEGATIVE = 5.0`).
- **Credit Scorecard Scaling:** Translated model probabilities into a standard 300–850 credit score scale using the "points to double the odds" method.
- **Reproducibility:** Centralized configuration parameters with a fixed random seed (`RANDOM_STATE = 42`).

## Tech Stack
- **Language:** Python
- **Environment:** Jupyter Notebook / Google Colab
- **Core Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib / Seaborn

## Author
**Aqsa Khalid**  
BS Artificial Intelligence Student | COMSATS University Islamabad
