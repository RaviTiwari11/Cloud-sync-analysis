# CloudSync Customer Churn Analysis

## Overview
This project analyzes customer churn for a telecommunications company using the CloudSync Analytics Platform dataset. The analysis is divided into three main tasks:

1. **Data Quality Assessment & Exploration (Task 1)**
   - SQL and Python scripts assess data completeness, consistency, and business logic.
2. **SQL Analysis & Business Insights (Task 2)**
   - SQL and Python scripts extract business insights, segment customers, and identify churn drivers.
3. **Predictive Modeling & Visualization (Task 3)**
   - Python notebooks and scripts build a churn prediction model and generate business recommendations.

## Analytical Approach
- **Data Quality Checks:** Identify missing values, validate calculations, and check for duplicates or outliers.
- **Exploratory Analysis:** Use SQL and Python to explore churn patterns by demographics, contract type, payment method, and service adoption.
- **Feature Engineering:** Create new features (e.g., tenure groups, service bundles) based on business logic.
- **Predictive Modeling:** Train a Random Forest classifier to predict churn and evaluate model performance.
- **Business Recommendations:** Synthesize findings into actionable recommendations and an implementation roadmap.

## Key Assumptions
- Missing `TotalCharges` for new customers (tenure = 0) is valid and set to 0.
- All categorical values are as expected unless flagged in validation steps.
- The provided CSV file (`WA_Fn-UseC_-Telco-Customer-Churn.csv`) is the authoritative data source.
- Churn is defined as customers with `Churn = 'Yes'`.
- Financial impact calculations use average monthly charges for churned customers.

## Instructions for Running the Code

### Prerequisites
- Python 3.7+
- Required Python packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `reportlab` (for PDF generation)
- SQLite (for running SQL queries, if needed)

### Directory Structure
```
CloudSync_Analysis/
  data/                  # Input data files
  outputs/               # Output reports and results
  python-analysis-task-1.py
  python-analysis-task-2.py
  python-analysis-task-3.py
  python-analysis-task-3.ipynb
  sql_analysis.sql
  sql-analysis-task-1.sql
  sql-analysis-task-2.sql
  README.md
```

### Running the Analyses

#### 1. Data Quality & SQL Analysis (Tasks 1 & 2)
- **Python:**
  - Run `python python-analysis-task-1.py` for data quality assessment.
  - Run `python python-analysis-task-2.py` for business insights and SQL analysis.
  - Outputs will be saved in the `outputs/` directory.
- **SQL:**
  - Open `sql_analysis.sql` in your preferred SQL client (e.g., DB Browser for SQLite).
  - Connect to the database in `data/telco_churn.db` or use the CSV as a table.
  - Run queries by task as organized in the file.

#### 2. Predictive Modeling & Visualization (Task 3)
- **Jupyter Notebook:**
  - Open `python-analysis-task-3.ipynb` in Jupyter and run all cells for step-by-step analysis and visualizations.
- **Python Script:**
  - Run `python python-analysis-task-3.py` for a script-based version (outputs to console and files).

#### 3. Executive Summary PDF
- Run `python outputs/executive_summary.py` to generate `outputs/executive_summary.pdf` (requires `reportlab`).

## Challenges Encountered & Solutions
- **Environment Issues:**
  - Challenge: Python package conflicts and missing modules (e.g., `reportlab`).
  - Solution: Used `pip install` to ensure all dependencies are available in the active environment.
- **Data Quality:**
  - Challenge: Inconsistent or missing `TotalCharges` for new customers.
  - Solution: Treated missing values as 0 for tenure = 0, validated with business logic.
- **SQL vs Python Consistency:**
  - Challenge: Ensuring results match between SQL and Python analyses.
  - Solution: Used the same data cleaning and logic in both approaches, cross-validated outputs.
- **Model Interpretability:**
  - Challenge: Explaining model results to business users.
  - Solution: Included feature importance plots and clear business recommendations in the summary.
