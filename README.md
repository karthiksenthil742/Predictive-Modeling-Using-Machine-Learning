# Customer Churn Prediction Using Machine Learning

## Project Overview

This project focuses on predicting customer churn in the telecommunications industry using supervised machine learning algorithms.

The objective is to identify customers who are likely to discontinue a service based on their demographic information, service subscriptions, contract details and billing patterns.

## Dataset

**Dataset:** Telco Customer Churn

- Total Records: 7,043
- Original Features: 20 + Customer ID
- Target Variable: `Churn`
- Prediction Type: Binary Classification

The target variable contains two categories:
- Yes – Customer churned.
- No – Customer retained.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Data Collection and Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Missing Value Handling
5. Feature Preparation and Encoding
6. Train-Test Split (80:20)
7. Machine Learning Model Training
8. Model Evaluation
9. Feature Importance Analysis
10. Performance Comparison

## Machine Learning Algorithms

Three supervised classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Model Performance

The models were evaluated using Accuracy, Precision, Recall, F1-Score and ROC-AUC.

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | **80.21%** | 65.99% | 52.15% | 58.26% | **0.8403** |
| Decision Tree | 79.43% | 62.03% | **57.53%** | **59.69%** | 0.8296 |
| Random Forest | 79.57% | 65.34% | 48.66% | 55.78% | 0.8323 |

### Best Performing Model

Logistic Regression achieved the highest accuracy of **80.21%** and ROC-AUC of **0.8403**.

It was selected as the primary model based on these two metrics. Decision Tree achieved better Recall and F1-Score, making it another useful candidate when identifying churn customers is the main priority.

## Feature Importance Analysis

Random Forest feature importance analysis identified the following important predictive features:

1. Tenure
2. Total Charges
3. Monthly Charges
4. Month-to-Month Contract
5. Fiber Optic Internet Service

These features contributed significantly to the model's predictions.

## Project Structure

```text
Customer-Churn-Prediction-ML/
│
├── Customer_Churn_Prediction.ipynb
│
├── README.md
│
├── reports/
│   ├── model_performance_report.csv
│   ├── feature_importance_report.csv
│   └── cleaned_customer_churn.csv
│
├── visualizations/
│   ├── churn_distribution.png
│   ├── tenure_distribution.png
│   ├── monthly_charges_distribution.png
│   ├── contract_churn_analysis.png
│   ├── confusion_matrix_logistic.png
│   ├── confusion_matrix_decision_tree.png
│   ├── confusion_matrix_random_forest.png
│   ├── roc_curve_comparison.png
│   ├── model_accuracy_comparison.png
│   ├── model_roc_auc_comparison.png
│   └── feature_importance.png
│
└── requirements.txt
```

## Key Learnings

- Understanding supervised machine learning.
- Performing exploratory data analysis.
- Handling missing values and categorical variables.
- Implementing classification algorithms.
- Evaluating models using multiple performance metrics.
- Visualizing model performance using confusion matrices and ROC curves.
- Understanding feature importance.

## Conclusion

This project demonstrates the application of supervised machine learning techniques to customer churn prediction.

By implementing and comparing three classification algorithms, Logistic Regression emerged as the strongest overall model based on accuracy and ROC-AUC.

The project provided practical experience in data preprocessing, machine learning model development, evaluation and data visualization.

## Author

**Karthikeyan S**

GitHub: [karthiksenthil742](https://github.com/karthiksenthil742)

---

*Developed as part of a Data Science Internship task.*
