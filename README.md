# 📉 Telecom Customer Churn Prediction & Retention Analysis

> **Identifying $1.3M+ in at-risk revenue through end-to-end churn analytics — Python ML + Power BI**

---

## 🧩 Business Problem

A telecom company is losing **26.5% of its customers annually** to churn. Without knowing *who* is about to leave and *why*, the business cannot act in time. Retaining an existing customer costs **5x less** than acquiring a new one — making churn prediction a direct revenue lever.

**This project answers three key business questions:**
1. Which customers are most likely to churn in the next billing cycle?
2. What are the strongest drivers of churn?
3. What retention actions should the business take — and for which segments?

---

## 💡 Key Business Recommendations

| Finding | Recommendation | Estimated Impact |
|--------|----------------|-----------------|
| Month-to-month customers churn 3x more than 2-year contracts | Offer discounted 6-month contract upgrade to at-risk monthly users | Reduce churn by ~8–12% |
| New customers (0–12 months) have the highest churn rate | Trigger a proactive onboarding support call at month 3 | Improve early retention by ~15% |
| Fiber optic users churn more than DSL users | Investigate service quality issues in fiber segment | Reduce segment churn by ~10% |
| High monthly charges (>$65) strongly predict churn | Flag high-charge customers for loyalty reward outreach | Protect top 20% revenue base |

---

## 📊 Key Insights

- **Overall churn rate:** 26.5% — affecting approximately **1,869 customers**
- **Month-to-month contracts** churn at **42%** vs only **11%** for two-year contracts
- **Top 3 churn predictors** (by ML feature importance):
  - `TotalCharges` — longer tenure = lower churn risk
  - `MonthlyCharges` — higher bills = higher churn probability
  - `AvgMonthlySpend` — spending pattern signals loyalty level
- **Fiber optic** customers churn at nearly **2x the rate** of DSL customers
- **New customers (0–12 months)** represent the highest churn risk window

---

## 🤖 ML Model Results

| Metric | Score |
|--------|-------|
| Model | Random Forest (100 trees) |
| Accuracy | 79.91% |
| Precision (Churn) | 0.67 |
| Recall (Churn) | 0.76 |
| F1 Score (Churn) | 0.71 |

> **Why Random Forest?** Chosen over Logistic Regression and Decision Tree due to better handling of class imbalance and higher recall on the churn class — minimizing missed at-risk customers.

---

## 📐 Project Workflow

```
Raw Data → Data Cleaning → EDA → Feature Engineering → ML Modeling → Power BI Dashboard → Business Recommendations
```

### Step-by-step:
1. **Data Cleaning** — handled missing values in `TotalCharges`, encoded 16 categorical variables, removed duplicates
2. **EDA** — analyzed churn patterns across contract type, tenure bands, payment method, and service type
3. **Feature Engineering** — created `tenure_group` (0–12, 13–24, 25–48, 49+ months), `total_spend`, `num_services`
4. **ML Model** — Random Forest with hyperparameter tuning, evaluated on precision, recall, F1
5. **Power BI Dashboard** — 3-page interactive dashboard for business stakeholders

---

## 📋 Dashboard Pages

| Page | What It Shows |
|------|--------------|
| Executive Overview | KPI cards (churn rate, revenue at risk, total customers), churn distribution |
| Customer Analysis | Churn breakdown by contract type, payment method, internet service, tenure |
| High Value Customers | Top customers by revenue, churn risk among high-value segment |

### Screenshots

#### Executive Overview
![Executive Overview](images/executive_overview.png)

#### Customer Analysis
![Customer Analysis](images/customer_analysis.png)

#### High Value Customers
![High Value Customers](images/high_value_customers.png)

---

## 🗂️ Project Structure

```
Telecom-Churn-Analysis/
├── data/
│   ├── raw/                    # Original Telco dataset
│   └── processed/              # Cleaned & feature-engineered dataset
├── notebooks/
│   └── churn_analysis.ipynb    # Full EDA + ML pipeline
├── powerbi/
│   └── churn_dashboard.pbix    # Interactive Power BI dashboard
├── images/                     # Dashboard screenshots
└── README.md
```

---

## 🛠️ Tools & Technologies

| Category | Tools |
|----------|-------|
| Data Analysis | Python, Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn (Random Forest, Logistic Regression) |
| Dashboard | Power BI Desktop |
| Environment | Jupyter Notebook, VS Code |

---

## 📁 Dataset

- **Source:** [Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Size:** 7,043 customers × 21 features
- **Target variable:** `Churn` (Yes/No)

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Shwetha-Francis/Telecom-Customer-Data-Churn-Prediction-Retention-Analysis.git

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# 3. Open the notebook
jupyter notebook notebooks/churn_analysis.ipynb

# 4. For the dashboard — open powerbi/churn_dashboard.pbix in Power BI Desktop
```

---

## 👩‍💻 About

**Shwetha Francis** | BTech in AI & Data Science
Aspiring Data Analyst with hands-on experience in Python, Power BI, and machine learning.
Passionate about turning messy data into clear business decisions.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/your-profile)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black)](https://github.com/Shwetha-Francis)
