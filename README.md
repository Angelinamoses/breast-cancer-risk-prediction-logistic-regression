# Breast Cancer Risk Prediction using Logistic Regression

# Overview

This project implements a binary classification model to predict whether a breast tumor is malignant or benign using clinical diagnostic features.

The model is built using Logistic Regression and follows a structured machine learning workflow, including data preprocessing, stratified train-test splitting, feature scaling, model training, and evaluation.

The goal is to demonstrate a clear, interpretable, and reproducible clinical risk prediction pipeline.

# Objectives

Formulate breast cancer diagnosis as a supervised binary classification problem.

Apply stratified train-test splitting to preserve class distribution.

Standardize clinical features to ensure stable model training.

Train a Logistic Regression model to estimate the probability of malignancy.

Evaluate performance using confusion matrix and classification metrics.

Interpret results with attention to clinical implications (false negatives).
# 📊 Dataset

This project uses the Breast Cancer Wisconsin Dataset, which contains:

569 patient samples

30 numerical diagnostic features

Binary target variable:

1 → Malignant

0 → Benign

The dataset contains slightly imbalanced classes.

# ⚙️ Methodology

Data exploration and understanding

Stratified 80–20 train-test split

Feature scaling using StandardScaler

Logistic Regression model training

Performance evaluation using:

# Confusion Matrix
📈 Results

Confusion Matrix:

[[41, 1],
 [1, 71]]


# Key observations:

High classification accuracy (~98%)

Strong recall for malignant cases

Only one false negative (missed malignant case)

Only one false positive (false alarm)

The model demonstrates strong class separation on this dataset.

# 🧠 Clinical Interpretation

Since the model predicts the probability of malignancy, it can be used as a risk-support tool rather than a definitive diagnostic system.
In clinical settings, minimizing false negatives is critical, as missing malignant cases can delay treatment.
