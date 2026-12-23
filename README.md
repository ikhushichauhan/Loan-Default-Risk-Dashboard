# NOVA BANK | Loan Default Risk Analytics

**A Data Analytics & Machine Learning Project for Historical Credit Risk Assessment**

An end-to-end loan default risk analytics project combining SQL-based business analysis, statistical exploration, logistic regression, model evaluation and capacity-aware manual review prioritisation.

---

## Project Overview

Lending institutions need to understand borrower risk, identify high-risk portfolio segments and allocate manual review resources efficiently.

This project analyses historical LendingClub loan data to:

- Understand portfolio-level default patterns.
- Identify borrower and loan characteristics associated with default.
- Compare logistic regression models using a time-based evaluation strategy.
- Evaluate model performance under a limited manual review capacity.
- Prepare analytical datasets for interactive Power BI reporting.

**Project positioning:** This is a historical risk analytics and review-prioritisation project, not a production lending or automated loan approval system.

---

## Business Questions

1. How does default risk vary across loan grades?
2. Which loan purposes and terms show higher historical default rates?
3. How do FICO score, DTI and interest rates relate to default?
4. Can a logistic regression model rank loans by historical default risk?
5. How many observed defaults can be captured within a 35% manual review capacity?
6. How stable is the model population across different time periods?

---

## Dataset

**Source:** LendingClub historical accepted loans dataset, available through Kaggle.

- Dataset: LendingClub Accepted Loans (2007–2018 Q4)
- Original source: `wordsforthewise/lending-club`
- Analytical population: 1,348,099 resolved loans
- Defaults: 269,360
- Overall historical default rate: 19.98%

Unresolved loans were excluded from the resolved-loan business analysis.

The original and processed datasets are not included in this repository because of their size and data management considerations.

---

## Technology Stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| SQL Analysis | DuckDB / SQL |
| Visualisation | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model Persistence | Joblib |
| Notebook Environment | Jupyter Notebook |
| Business Intelligence | Microsoft Power BI |
| Version Control | Git, GitHub |

---

## Project Workflow

1. Data preparation and quality checks.
2. Exploratory analysis of borrower and loan characteristics.
3. SQL-based portfolio and segment analysis.
4. Feature engineering and preprocessing.
5. Logistic regression model development.
6. Temporal validation and out-of-time testing.
7. Probability calibration and population stability assessment.
8. Manual review capacity evaluation.
9. Preparation of Power BI analytical exports.

---

## Machine Learning Methodology

Two Logistic Regression models were evaluated.

**Model A — Baseline**

- FICO score
- Debt-to-income ratio
- Annual income
- Employment length
- Loan purpose
- Loan term

**Model B — Extended**

Includes all Model A features, with additional:

- Loan grade
- Interest rate

### Temporal Dataset Split

| Dataset | Period | Records |
|---|---|---:|
| Training | 2009–2015 | 826,359 |
| Validation | 2016 | 293,105 |
| Out-of-time Test | 2017 | 169,321 |

The chronological split was used to evaluate the model on a later period rather than relying on a random train-test split.

### Model B — Test Performance

| Metric | Result |
|---|---:|
| ROC-AUC | 0.6893 |
| Gini | 0.3786 |
| KS Statistic | 0.2752 |
| PR-AUC | 0.3828 |
| Raw Brier Score | 0.1665 |
| Calibrated Brier Score | 0.1641 |

### Probability Calibration

Isotonic calibration was fitted on the 2016 validation set and evaluated on the 2017 test set.

- Raw average predicted probability: 18.36%
- Calibrated average predicted probability: 23.83%
- Actual test default rate: 23.13%

The calibrated Brier score improved from 0.1665 to 0.1641.

### Manual Review Capacity

At a 35% review capacity:

| Metric | Result |
|---|---:|
| Test loans | 169,321 |
| Selected for review | 59,263 |
| Model A default capture | 51.33% |
| Model B default capture | 54.84% |

Model B captured a larger share of observed defaults within the same review capacity.

---

## Key Business Insights

### Loan Grade

Historical default rates increased across lower loan grades:

- Grade A: 6.04%
- Grade C: 22.44%
- Grade E: 38.43%
- Grade F: 45.15%

### Loan Term

- 36-month loans: 16.02% default rate.
- 60-month loans: 32.45% default rate.

### Interest Rate

- Below 10%: 8.17%
- 10–14.99%: 18.61%
- 15–19.99%: 29.51%
- 20%+: 40.64%

### Borrower Risk

Higher DTI categories showed higher historical default rates, while higher FICO categories generally showed lower default rates.

These are descriptive historical associations, not causal conclusions.

---

## Population Stability

Population Stability Index (PSI):

| Comparison | PSI |
|---|---:|
| Train vs Validation | 0.0062 |
| Train vs Test | 0.0066 |

Both values indicate low population distribution shift under the selected PSI methodology.

Low PSI does not independently guarantee predictive performance.

---

## Power BI Data Preparation

Two analytical exports were prepared for dashboard development:

**`risk_fact.csv`**

Loan-level analytical dataset containing loan, borrower, risk-category and default information.

**`segment_ranking.csv`**

Aggregated risk metrics across selected dimensions such as grade, loan purpose, term, interest rate, FICO and DTI.

The planned Power BI experience consists of two pages:

1. **Risk Overview** — portfolio KPIs, trends, borrower segmentation and geographical risk.
2. **Review Queue & Model** — model performance, default capture and prioritised review records.

---

## Repository Structure

```text
Loan-Default-Risk-Analysis/
│
├── dashboard/
│
├── data/
│   ├── raw/                 # Local source data
│   └── processed/           # Local analytical exports
│
├── notebooks/
│   ├── 02_sql_business_analysis.ipynb
│   ├── 03_logistic_regression_model.ipynb
│   └── models/
│       └── loan_default_model_B.joblib
│
├── reports/
│   ├── model_evaluation_summary.md
│   ├── data_quality_summary.md
│   └── business_risk_insights.md
│
├── .gitignore
└── README.md
```

Large datasets, processed CSV exports and the Python virtual environment are excluded from version control.

---

## Limitations

- Historical LendingClub data may not reflect current lending conditions.
- Logistic regression has limitations in capturing complex non-linear relationships.
- Model calibration and performance can change over time.
- Historical segment differences do not establish causality.
- Defaulted principal is an exposure proxy, not actual realised financial loss.
- Additional fairness, stability and external validation would be required before any production application.

---

## Future Scope

- Complete the interactive Power BI dashboard.
- Add automated model monitoring and drift alerts.
- Evaluate additional classification algorithms.
- Add explainability using SHAP.
- Perform fairness and subgroup performance assessments.
- Explore a human-in-the-loop credit risk review application.

---

## Author

**Khushi Chauhan**

Data Analytics | SQL | Python | Machine Learning | Power BI

GitHub: [ikhushichauhan](https://github.com/ikhushichauhan)

---

*This project is developed for educational and analytical purposes using historical loan data.*