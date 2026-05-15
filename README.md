#  Customer Churn Prediction

##  Objective
Predict which telecom customers are likely to churn using Machine Learning.

##  Dataset
Telco Customer Churn — Kaggle (7043 customers, 21 features)

## Tools & Libraries
Python, Pandas, Scikit-learn, XGBoost, Matplotlib, Seaborn

## Models Used
- Logistic Regression  (Best Model)
- Random Forest
- XGBoost

##  Results
| Model | Accuracy | Recall | ROC-AUC |
|-------|----------|--------|---------|
| Logistic Regression | 80.7% | 56.7% | 84.2% |
| Random Forest | 78.6% | 49.2% | 82.5% |
| XGBoost | 78.5% | 53.5% | 82.1% |

##  Key Findings
- Month-to-month contract customers churn the most
- Higher monthly charges correlate with higher churn
- Longer tenure customers are less likely to churn

##  How to Run
pip install -r requirements.txt
jupyter notebook notebooks/churn_analysis.ipynb
