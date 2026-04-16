# Customer Churn Analysis & Prediction

A data analysis project exploring the key drivers of customer churn using the Telco Customer Churn dataset. Includes exploratory data analysis, statistical insights, and a logistic regression model to predict churn probability.

---

## Project Overview

Customer churn — when a customer stops using a service — is one of the most costly problems for subscription-based businesses. This project analyses a telecom dataset of ~7,000 customers to:

- Identify which customer segments are most likely to churn
- Quantify the impact of contract type, tenure, and pricing on churn
- Build a predictive model to flag at-risk customers

---

## Key Findings

- **Contract type is the strongest predictor of churn.** Month-to-month customers churn at nearly 7x the rate of customers on two-year contracts.
- **Churned customers leave early.** The average tenure of a churned customer is ~18 months, versus ~37 months for retained customers.
- **Higher monthly charges correlate with churn.** Customers paying above $65/month show significantly higher churn rates.
- **Fibre optic internet users churn more** than DSL or non-internet customers, suggesting a gap between price expectations and perceived value.
- **Electronic check payment users** have the highest churn rate among payment methods.

---

## Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | ~81% |
| Precision (Churn) | ~67% |
| Recall (Churn) | ~56% |
| Algorithm | Logistic Regression |

---

## Visualisations

The project produces three output charts:

- **eda_charts.png** — 6-panel EDA dashboard covering churn distribution, contract type, tenure, monthly charges, internet service, and payment method
- **confusion_matrix.png** — Model prediction results
- **feature_importance.png** — Top 10 factors driving churn based on model coefficients

---

## Dataset

**Telco Customer Churn** — IBM Sample Dataset  
Source: [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)  
Size: 7,043 rows × 21 columns

---

## Tech Stack

- **Python 3.x**
- **Pandas** — data cleaning and manipulation
- **NumPy** — numerical operations
- **Matplotlib / Seaborn** — data visualisation
- **Scikit-learn** — machine learning (Logistic Regression, StandardScaler, metrics)

---

## How to Run

**Option 1: Google Colab (recommended, no setup needed)**
1. Upload `customer_churn_analysis.py` to a new Colab notebook
2. Download the dataset from Kaggle and upload it to Colab
3. Run all cells

**Option 2: Local**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
python customer_churn_analysis.py
```

---

## Project Structure

```
customer-churn-analysis/
│
├── customer_churn_analysis.py   # Main analysis script
├── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Dataset (download from Kaggle)
├── eda_charts.png               # EDA visualisations (generated)
├── confusion_matrix.png         # Model evaluation (generated)
├── feature_importance.png       # Feature coefficients (generated)
└── README.md
```

---

## Author

**Aditi Dhadigam**  
B.Tech – Electrical & Electronics Engineering, Manipal Institute of Technology (2025)  
[LinkedIn](https://www.linkedin.com/in/d-aditi) | [GitHub](https://github.com/Adeetayyy)
