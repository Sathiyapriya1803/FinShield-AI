# FinShield AI – Financial Fraud Detection Using Machine Learning

## Project Overview
FinShield AI is a machine learning project that detects potentially fraudulent financial transactions using classification techniques.

## Objectives
- Detect fraudulent financial transactions.
- Analyze financial and risk-related features.
- Handle highly imbalanced datasets.
- Evaluate model performance using classification metrics.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle Notebook

## Dataset
Kaggle Dataset: [Fraudulent Financial Transaction Prediction](https://www.kaggle.com/datasets/younusmohamed/fraudulent-financial-transaction-prediction)

## Machine Learning Model
Random Forest Classifier with class balancing.

## Model Performance

The model was evaluated using a selected prediction threshold of 0.2.

| Metric | Score |
|---|---:|
| Precision | 0.924 |
| Recall | 0.772 |
| F1 Score | 0.841 |
| ROC-AUC | 0.9399 |
| PR-AUC | 0.8157 |

## Confusion Matrix

The following results were obtained at the default prediction threshold of 0.5.

| | Predicted Clean | Predicted Fraud |
|---|---:|---:|
| Actual Clean | 45,488 | 2 |
| Actual Fraud | 22 | 57 |

### Fraud Classification Results (Threshold 0.5)
- Precision: 0.97
- Recall: 0.72
- F1 Score: 0.83

## Key Features
- Data preprocessing and cleaning
- Auxiliary score aggregation
- Feature engineering
- Fraud classification
- Feature importance analysis
- Threshold comparison

## Project Status
Completed – Initial machine learning implementation.

## Author
Sathiyapriya
