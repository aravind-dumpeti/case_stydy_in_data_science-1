# Data Science Case Study – Individual Task 1

## Overview

This repository contains the Python-based analysis for COSC2669/COSC2816 – Data Science Case Study Individual Task 1.

The project investigates how data science can help organisations understand workplace factors associated with employee job satisfaction and employee wellbeing among technology professionals.

## Datasets

### 1. Stack Overflow Developer Survey 2025

The Stack Overflow Developer Survey provides information about developers' professional backgrounds, employment characteristics, work experience, working arrangements and job satisfaction.

Dataset:
https://github.com/StackExchange/Survey/tree/main/packages/archive/2025

### 2. OSMI Mental Health in Tech Survey

The Open Sourcing Mental Illness (OSMI) Mental Health in Tech Survey contains information about workplace mental health, employee experiences and organisational support.

Dataset:
https://www.kaggle.com/datasets/osmi/mental-health-in-tech-survey

## Analysis

The analysis uses two machine learning approaches:

- Decision Tree
- Neural Network

The Stack Overflow dataset is analysed as a regression problem using job satisfaction as the target variable.

The OSMI dataset is analysed as a classification problem using work interference as the target variable.

## Evaluation

The models are evaluated using metrics appropriate to each problem.

For the Stack Overflow regression task:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

For the OSMI classification task:

- Accuracy
- Macro F1-score
- Confusion matrices
- Classification reports

Five-fold cross-validation and simple baseline models are also used to provide additional comparison.

## Repository Contents

```text
case_study_in_data_science-1/
│
├── README.md
└── COSC2669_Individual_Task_1.ipynb
