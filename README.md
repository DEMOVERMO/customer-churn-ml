# Customer Churn Prediction

## Problem Statement
Customer churn refers to customers discontinuing a service.  
The objective of this project is to predict whether a customer is likely to churn based on demographic, service usage, and contract-related features.  
Accurate churn prediction helps businesses take early retention actions and reduce revenue loss.

## Dataset
The Telco Customer Churn dataset obtained from Kaggle.  
It contains customer information such as tenure, contract type, payment method, and service usage.

## Approach
- Performed exploratory data analysis (EDA) to understand churn patterns
- Preprocessed data using encoding and feature scaling
- Built baseline and ensemble models:
  - Logistic Regression
  - Random Forest
- Evaluated models using Accuracy, ROC-AUC, and Confusion Matrix

## Results
Random Forest achieved a higher ROC-AUC compared to Logistic Regression, indicating better performance in distinguishing churned and non-churned customers.

## Key Insights
- Customers on month-to-month contracts have higher churn rates
- Shorter customer tenure is strongly associated with churn
- Contract type and tenure are important predictors of churn

## Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## Conclusion
The analysis shows that customer contract structure and tenure play a significant role in churn behavior.  
Machine learning models like Random Forest can effectively identify high-risk customers, enabling targeted retention strategies.
