# Loan Approval Prediction

A machine learning project that predicts whether a loan will be approved or rejected.

## Dataset
Loan Status Prediction dataset from Kaggle (381 rows, 13 columns).

## Steps
- EDA and data cleaning
- Feature engineering (TotalIncome, LoanToIncome, log transform)
- Trained 5 models: Logistic Regression, KNN, Decision Tree, Random Forest, SVC
- Tuned the best model with GridSearchCV

## Results
- Best model: Logistic Regression (C = 0.1)
- Test Macro F1: 0.89
- Test Accuracy: 0.92
- Most important feature: Credit_History

Confusion Matrix (Validation set)


<img width="664" height="544" alt="image" src="https://github.com/user-attachments/assets/b3fa1cce-bfa1-4f1f-b6b2-129a0d1a9584" />


Top 10 Important Features


<img width="780" height="461" alt="image" src="https://github.com/user-attachments/assets/0aa12b85-ae6f-4c60-a40e-61fb27273d7c" />
