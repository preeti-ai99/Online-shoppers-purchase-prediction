# Predicting Online Shoppers' Purchasing Intentions Using Machine Learning

## Project Overview

This project investigates the use of machine learning classification models to predict whether an online shopping session will result in a purchase.

The research compares two classification algorithms:

- Logistic Regression
- Decision Tree

The study uses the publicly available UCI Online Shoppers Purchasing Intention Dataset and examines the predictive performance and interpretability of both models.

## Research Objectives

The main objectives are:

1. To investigate whether online shopping session characteristics can predict purchase outcomes.
2. To compare the predictive performance of Logistic Regression and Decision Tree models.
3. To examine model interpretation through Logistic Regression coefficients and Decision Tree feature importance.

## Dataset

This project uses the Online Shoppers Purchasing Intention Dataset obtained from the UCI Machine Learning Repository.

Dataset source: UCI Machine Learning Repository – Online Shoppers Purchasing Intention Dataset

The dataset contains 12,330 online shopping sessions and 18 attributes, including the target variable Revenue.

Dataset characteristics:

- Total observations: 12,330 online shopping sessions
- Total features: 18 columns
- Target variable: Revenue
- Purchase sessions: 1,908
- Non-purchase sessions: 10,422

The target variable indicates whether a shopping session resulted in a purchase.

Dataset source: UCI Machine Learning Repository.

Sakar, C. & Kastro, Y. (2018). Online Shoppers Purchasing Intention Dataset [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q.

The dataset is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

## Methodology

The research follows a quantitative comparative approach.

The main stages include:

1. Data loading and exploratory data analysis.
2. Data inspection and preprocessing.
3. Stratified 80:20 train-test split.
4. Categorical feature encoding.
5. Numerical feature standardisation for Logistic Regression.
6. Training Logistic Regression and Decision Tree classifiers.
7. Model evaluation using a held-out test set.
8. Interpretation of model outputs.

Both models use the same training and testing partitions.

## Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

## Main Results

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 0.8812 | 0.8573 |
| Precision | 0.7432 | 0.5391 |
| Recall | 0.3560 | 0.5419 |
| F1-score | 0.4814 | 0.5405 |
| ROC-AUC | 0.8876 | 0.7285 |

Logistic Regression achieved higher accuracy, precision and ROC-AUC, while the Decision Tree achieved higher recall and F1-score.

PageValues was identified as an influential predictor in both models.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Repository Structure

- `notebooks/`: Jupyter Notebook containing the analysis and model implementation.
- `data/`: Dataset information and source details.
- `requirements.txt`: Python dependencies.
- `README.md`: Project documentation.

## Reproducibility

The analysis uses a stratified 80:20 train-test split with `random_state=42`.

Both classification models are trained and evaluated using the same data partition.

## Research Context

This repository supports the dissertation research on online shopping purchase prediction and the comparative evaluation of Logistic Regression and Decision Tree classifiers.

## Dataset Acknowledgement

The dataset is publicly available through the UCI Machine Learning Repository.

Original dataset research:

Sakar, C.O. et al. (2019), Online Shoppers Purchasing Intention Dataset.

The dataset should be cited according to its original publication and repository documentation.# Predicting Online Shoppers' Purchasing Intentions Using Machine Learning

## Project Overview

This project investigates the use of machine learning classification models to predict whether an online shopping session will result in a purchase.

The research compares two classification algorithms:

- Logistic Regression
- Decision Tree

The study uses the publicly available UCI Online Shoppers Purchasing Intention Dataset and examines the predictive performance and interpretability of both models.

## Research Objectives

The main objectives are:

1. To investigate whether online shopping session characteristics can predict purchase outcomes.
2. To compare the predictive performance of Logistic Regression and Decision Tree models.
3. To examine model interpretation through Logistic Regression coefficients and Decision Tree feature importance.

## Dataset

The project uses the UCI Online Shoppers Purchasing Intention Dataset.

Dataset characteristics:

- Total observations: 12,330 online shopping sessions
- Total features: 18 columns
- Target variable: Revenue
- Purchase sessions: 1,908
- Non-purchase sessions: 10,422

The target variable indicates whether a shopping session resulted in a purchase.

Dataset source: UCI Machine Learning Repository.

## Methodology

The research follows a quantitative comparative approach.

The main stages include:

1. Data loading and exploratory data analysis.
2. Data inspection and preprocessing.
3. Stratified 80:20 train-test split.
4. Categorical feature encoding.
5. Numerical feature standardisation for Logistic Regression.
6. Training Logistic Regression and Decision Tree classifiers.
7. Model evaluation using a held-out test set.
8. Interpretation of model outputs.

Both models use the same training and testing partitions.

## Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

## Main Results

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 0.8812 | 0.8573 |
| Precision | 0.7432 | 0.5391 |
| Recall | 0.3560 | 0.5419 |
| F1-score | 0.4814 | 0.5405 |
| ROC-AUC | 0.8876 | 0.7285 |

Logistic Regression achieved higher accuracy, precision and ROC-AUC, while the Decision Tree achieved higher recall and F1-score.

PageValues was identified as an influential predictor in both models.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Repository Structure

- `notebooks/`: Jupyter Notebook containing the analysis and model implementation.
- `data/`: Dataset information and source details.
- `requirements.txt`: Python dependencies.
- `README.md`: Project documentation.

## Reproducibility

The analysis uses a stratified 80:20 train-test split with `random_state=42`.

Both classification models are trained and evaluated using the same data partition.

## Research Context

This repository supports the dissertation research on online shopping purchase prediction and the comparative evaluation of Logistic Regression and Decision Tree classifiers.

## Dataset Acknowledgement

The dataset is publicly available through the UCI Machine Learning Repository.

Original dataset research:

Sakar, C.O. et al. (2019), Online Shoppers Purchasing Intention Dataset.

The dataset should be cited according to its original publication and repository documentation.
