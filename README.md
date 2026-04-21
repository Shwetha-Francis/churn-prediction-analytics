# Customer Churn & Revenue Analytics Dashboard

## Project Overview
An end-to-end analytics project analyzing customer churn and revenue patterns 
using Python and Power BI. Built using the Telco Customer Churn dataset.

## Tools Used
- Python (pandas, matplotlib, seaborn, scikit-learn)
- Power BI Desktop
- Jupyter Notebook
- VS Code

## Project Structure
```
churn-analystics/
├── data/
│   ├── raw/                          # Original dataset
│   └── processed/                    # Cleaned dataset
├── notebooks/
│   └── churn_analysis.ipynb          # EDA + ML notebook
├── powerbi/
│   └── churn_dashboard.pbix          # Power BI dashboard
├── images/                           # Screenshots
└── README.md
```
## Key Steps
1. Data Cleaning - handled missing values, encoded categoricals
2. EDA - analyzed churn patterns across contract, tenure, charges
3. Feature Engineering - created tenure groups, total spend, num services
4. ML Model - Random Forest with 79.91% accuracy
5. Power BI Dashboard - 3 page interactive dashboard

## Key Insights
- Overall churn rate is 26.5%
- Month-to-month customers churn at 3x higher rate than two year contracts
- Higher monthly charges strongly correlate with churn
- New customers (0-12 months) have highest churn rate
- Fiber optic internet service customers churn more than DSL customers

## ML Model Results
- Model: Random Forest (100 trees)
- Accuracy: 79.91%
- Top churn predictors:
  - TotalCharges
  - AvgMonthlySpend
  - MonthlyCharges

## Dashboard Pages
1. Executive Overview - KPI cards, churn distribution, revenue
2. Customer Analysis - churn by contract, payment, internet, tenure
3. High Value Customers - top customers, revenue segmentation

## Screenshots
### Executive Overview
![Executive Overview](images/executive_overview.png)

### Customer Analysis
![Customer Analysis](images/customer_analysis.png)

### High Value Customers
![High Value Customers](images/high_value_customers.png)
