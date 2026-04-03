# Behavioral Scoring Model for Default Prediction

## Overview

This project develops a binary classification model for behavioral scoring to predict whether a client will experience a 90+ day payment delinquency within the next 12 months. The model helps financial institutions assess default risk based on historical customer data.

## Business Requirements

- **Approval Rate**: ≥ 65%
- **Default Rate**: ≤ 2%
- **Missed Defaults Rate**: ≤ 4%

## Data Sources

The model integrates 8 tables:

| Table | Description |
|-------|-------------|
| Delinquencies | Client delinquency history (duration, start date) |
| Transactions | Monthly spending by MCC categories |
| Application Data | Client information at registration (age, marital status, dependents) |
| Credit | Loan details (income, loan amount) |
| Mortgage | Mortgage presence and opening date |
| Credit Rating | External credit rating over time |
| Macroeconomics | Russian macroeconomic indicators (rate, unemployment, inflation) |
| Scoring Dates | Prediction dates for each client |

## Data Summary

- **Time Period**: Early 2013 - End 2019
- **Unique Clients**: 13,500
- **Clients with Delinquency**: 5,500
- **No missing or duplicate values**
- **Target variable imbalance**: ~11.6% positive class

## Methodology

### Feature Engineering

**Numerical features**: All MCC categories, age, income, loan amount, credit rating, interest rate, unemployment rate, inflation, mortgage presence, months with mortgage, months in bank

**Categorical features**: Marital status (encoded)

### Models Evaluated

- Logistic Regression (baseline)
- Random Forest (final solution with hyperparameter tuning)

### Key Steps

1. **Exploratory Data Analysis** across all tables
2. **Feature engineering** (rolling averages for spending, loan-to-income ratio, etc.)
3. **Data preprocessing**: handling missing values, outliers, duplicates; scaling for logistic regression
4. **Class balancing**: Undersampling + `class_weight='balanced'`
5. **Time-aware splitting**: Train/calibration/test sets preserving temporal structure
6. **Hyperparameter optimization**: Optuna with GroupTimeSeriesSplit cross-validation
7. **Probability calibration**: Platt Scaling (sigmoid)
8. **Threshold optimization** for business requirements

## Results

### Best Model: Random Forest with Class Balancing

**Hyperparameters** (tuned via Optuna):
- `n_estimators`: Optimized
- `max_depth`: Optimized
- `min_samples_split`: Optimized
- `min_samples_leaf`: Optimized
- `max_features`: Optimized
- `class_weight`: 'balanced_subsample'

**Calibration**: Platt Scaling (method='sigmoid')
**Classification Threshold**: 0.05

### Test Set Performance

| Metric | Result | Target | Status |
|--------|--------|--------|--------|
| Approval Rate | 81.8% | >65% | ✓ |
| Default Rate | 0.0% | <2% | ✓ |
| Missed Defaults Rate | 0.0% | <4% | ✓ |

### Calibration Improvement

- Brier Score improved from 0.1026 to 0.0712 (30.6% improvement)
- Mean predicted probability (0.1108) exactly matches actual default rate

## Feature Importance

| Feature | Importance |
|---------|------------|
| Months in bank | 52.7% |
| Months with mortgage | 16.4% |
| MCC transactions (combined) | ~19% |
| Age | 4.2% |
| Income | 2.9% |

**Key insight**: Behavioral scoring should prioritize relationship history with the bank (tenure, mortgage history) over static demographic characteristics.
