# Parole Violation Risk Modeling

## Problem Statement
Parole boards must decide whether an individual can be safely released
into society. This project builds a logistic regression model to estimate
the probability that a parolee will violate the terms of parole, supporting
risk-aware decision-making in a high-stakes policy context.

## Dataset
- Public parole release data from 2004
- 675 parolees with demographic, sentencing, and offense-related features
- Binary outcome: parole violation vs successful completion

## Approach
- Exploratory analysis of outcome distribution
- Logistic regression for interpretability
- Evaluation using confusion matrix, false positive/negative rates, and AUC
- Comparison against a naive baseline model
- Threshold tuning to reflect asymmetric decision costs

## Key Insights
- Multiple prior offenses and state of residence are strong predictors
- Accuracy alone is misleading due to class imbalance
- False negatives are substantially more costly than false positives
- Lowering the classification threshold improves sensitivity but increases false alarms

## Ethical & Policy Considerations
This project highlights the importance of understanding data limitations,
selection bias, and ethical implications when deploying predictive models
in criminal justice and public policy settings.

## How to Run

### Option 1: Google Colab (Recommended)
1. Open `notebooks/parole_violation_risk_modeling.ipynb` in Google Colab
2. Upload the CSV file from the `data/` folder when prompted
3. Run all cells top to bottom

### Option 2: Run Locally
```bash
pip install pandas numpy statsmodels scikit-learn matplotlib
jupyter notebook
```
## Case Attribution

This project is based on the case “Predicting Parole Violators”
from Analytics Explorations and Dives, Section 22.2.

The analysis and modeling work in this repository represents my own
implementation and interpretation, adapted for educational and
portfolio purposes.