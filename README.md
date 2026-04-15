# ML Leakage and Pipeline Evaluation

## Overview
This project demonstrates the impact of data leakage in machine learning workflows and how to correct it using pipelines and cross-validation.

## Tasks Covered

### Task 1 — Data Leakage Demonstration
- Scaled the dataset before train-test split (incorrect approach)
- Observed inflated model performance

### Task 2 — Pipeline Fix
- Used sklearn Pipeline to prevent leakage
- Applied 5-fold cross-validation
- Reported mean accuracy and standard deviation

### Task 3 — Decision Tree Experiment
- Compared models with max_depth = 1, 5, 20
- Evaluated train vs test accuracy
- Identified optimal depth for generalization

## Key Learnings
- Data leakage leads to misleading results
- Pipelines ensure proper preprocessing
- Cross-validation provides robust evaluation
- Model complexity must be balanced to avoid overfitting
