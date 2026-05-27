# Credit Risk Prediction & Financial Risk Analytics

## Project Overview

This project focuses on analyzing and predicting customer credit risk using the German Credit dataset. The goal is to identify patterns associated with risky borrowers and support financial decision-making through data analysis, machine learning, and business intelligence visualizations.

The project combines:
- Exploratory Data Analysis (EDA)
- Predictive Modeling
- Financial Risk Analysis
- Interactive Power BI Dashboarding

This project was developed as part of a personal data analytics and machine learning portfolio.

---

# Business Problem

Financial institutions need to assess whether a customer is likely to repay a loan or default. Incorrect risk assessment can lead to financial losses and poor lending decisions.

The objective of this project is to:
- Analyze customer financial profiles
- Identify factors associated with credit risk
- Build predictive models for credit risk classification
- Create an interactive dashboard for business stakeholders

---

# Dataset

The project uses the German Credit dataset containing information about:
- Loan duration
- Credit amount
- Savings accounts
- Checking account status
- Employment duration
- Age
- Existing credits
- Housing
- Credit history
- Several other financial attributes

## Dataset Characteristics

- 1000 customer records
- 21 variables
- Binary target variable:
  - `0` → Bad Credit Risk
  - `1` → Good Credit Risk

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis & machine learning |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Jupyter Notebook | Analysis environment |
| Power BI | Interactive dashboard |

---

# Project Workflow

## 1. Exploratory Data Analysis (EDA)

Performed:
- Univariate analysis
- Bivariate analysis
- Distribution analysis
- Risk segmentation
- Categorical feature analysis

Key variables analyzed:
- Credit amount
- Loan duration
- Savings accounts
- Checking account status
- Employment duration
- Age

---

## 2. Feature Engineering

Created additional analytical features such as:
- Credit amount segmentation (`Low`, `Medium`, `High`)

---

## 3. Data Preprocessing

Applied:
- Feature scaling
- One-hot encoding
- Train-test split

---

## 4. Machine Learning Models

Implemented and evaluated:
- Logistic Regression
- Random Forest Classifier

---

# Model Evaluation

## Logistic Regression

| Metric | Score |
|---|---|
| Accuracy | 81% |
| AUC Score | 0.83 |
| Recall (Bad Credit) | 57% |

### Confusion Matrix

| Actual / Predicted | Bad Credit | Good Credit |
|---|---|---|
| Bad Credit | 34 | 26 |
| Good Credit | 13 | 127 |

---

## Random Forest

| Metric | Score |
|---|---|
| Accuracy | 78% |
| AUC Score | 0.81 |
| Recall (Bad Credit) | 42% |

---

# Cross Validation

Performed 5-fold cross-validation to evaluate model robustness.

## Cross Validation Scores

```text
[0.68125, 0.7625, 0.775, 0.66875, 0.79375]
```

## Average Cross Validation Accuracy

```text
0.736
```

---

# Key Insights

- Customers requesting larger loans tend to present higher financial risk.
- Longer loan durations are associated with increased uncertainty and default probability.
- Customers with stronger checking and savings account profiles generally show lower credit risk.
- Logistic Regression achieved the best balance between predictive performance, interpretability, and risky customer detection capability.

---

# Power BI Dashboard

An interactive Power BI dashboard was developed to support business-oriented credit risk analysis and decision-making.

## Dashboard Pages

### Credit Risk Analytics
Provides:
- Credit risk distribution
- Average loan metrics
- Customer overview
- Risk segmentation

### Customer Risk Analysis
Analyzes:
- Savings account behavior
- Checking account status
- Employment duration
- Credit amount segmentation

The dashboard enables stakeholders to:
- Monitor credit risk distribution
- Analyze customer financial profiles
- Identify high-risk segments
- Explore key risk indicators interactively

---

# Future Improvements

Possible future extensions of the project include:
- Hyperparameter tuning
- XGBoost implementation
- Class imbalance handling using SMOTE
- Deployment as a web application
- Real-time credit risk scoring system

---

# Project Structure

```text
LOAN DEFAULT RISK ANALYTICS & DECISION SUPPORT SYSTEM/
│
├── dashboard/
│   └── credit_risk_dashboard.pbix
│
├── data/
│   ├── processed/
│   │   └── cleaned_data.csv
│   │
│   └── raw/
│       └── german_credit_data.csv
│
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_modeling.ipynb
│
├── Visuals/
│   ├── Confusion Matrix_Random Forest.png
│   ├── Confusion Matrix_logistic Regression.png
│   ├── Credit Risk Dashboard_page1.png
│   ├── Credit Risk Dashboard_Page2.png
│   ├── Data Distribution.png
│   ├── Feature Correlation Matrix.png
│   ├── ROC Curve Comparison.png
│   └── Top 10 important Features.png
│
├── .gitignore
│
├── requirements.txt
│
└── README.md
```

---

# Author

## Doriane Mefeuya Koudjou

Aspiring Data Analyst | Business Intelligence | Data Science Enthusiast |Machine Learning Enthusiast
