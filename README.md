# NOVA BANK | Loan Default Risk Analytics

**A data analytics and machine learning project for historical credit risk assessment**

An end-to-end loan default risk project combining SQL-based business analysis, logistic regression, out-of-time evaluation and capacity-aware manual review prioritisation.

> **Headline result:** At the same 35% manual review workload on 2017 loans, the logistic regression model captured **54.84%** of observed defaults versus **48.23%** for the rule-based screen (**2,588 more defaults**).

---

## Project Overview

Lending teams need to understand borrower risk, identify high-risk segments and use limited manual review capacity well.

This project analyses historical LendingClub loan data to:

- Understand portfolio-level default patterns.
- Identify borrower and loan characteristics associated with default.
- Compare logistic regression models using a time-based evaluation.
- Compare model ranking against a simple manual review rule.
- Prepare analytical datasets for Power BI reporting.

This is a historical risk analytics and review-prioritisation project, not a production lending or automated approval system.

---

## Business Questions

1. Which customer segments have the highest historical default rates?
2. How do loan grade, purpose, term, FICO, DTI and interest rate relate to default?
3. Which applications should the credit team review manually?
4. How many observed defaults can be captured within a 35% review capacity?
5. How stable is the model population over time?

---

## Dataset

**Source:** [LendingClub loan dataset on Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club) (accepted loans, 2007 to 2018 Q4)

| Measure | Value |
|---|---:|
| Total records | 2,260,668 |
| Resolved loans analysed | 1,348,099 |
| Defaults | 269,360 |
| Historical default rate | 19.98% |
| Total loan amount (resolved) | $19.42B |

Unresolved loans (for example, current loans) are excluded. Raw and processed datasets are not stored in this repository because of their size.

---

## Technology Stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data analysis | Pandas, NumPy |
| SQL analysis | DuckDB |
| Visualisation | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Model persistence | Joblib |
| Notebooks | Jupyter |
| Business intelligence | Microsoft Power BI |
| Version control | Git, GitHub |

---

## Project Workflow

1. Data cleaning and quality checks
2. Feature engineering and exploratory analysis
3. SQL-based portfolio and segment analysis
4. Logistic regression development
5. Temporal validation and out-of-time testing
6. Probability calibration and stability checks
7. Review capacity evaluation
8. Power BI data exports

---

## Key Business Insights

| Dimension | Lowest default rate | Highest default rate |
|---|---|---|
| Loan grade | A: 6.04% | G: 49.67% |
| FICO score | 800+: 6.42% | 580–669: 26.30% |
| DTI | 0–10: 14.92% | Above 40: 30.59% |
| Interest rate | Below 10%: 8.17% | 20%+: 40.64% |
| Loan term | 36 months: 16.02% | 60 months: 32.45% |
| Income bracket | High: 16.20% | Low: 23.29% |
| Employment | 10+ years: 18.80% | Unknown: 26.93% |
| Loan purpose | Wedding: 12.43% | Small business: 29.86% |

These are descriptive historical associations, not causal conclusions.

---

## Manual Review Rule

A loan is flagged if it meets **any** of these four conditions:

- Grade E, F or G
- DTI above 30
- FICO score below 670
- Employment length unknown

Across all 1,348,099 resolved loans:

| Metric | Result |
|---|---:|
| Loans flagged | 473,709 (35.14%) |
| Default rate, flagged | 28.27% |
| Default rate, not flagged | 15.49% |
| Defaults captured | 49.71% |
| Lift | 1.415x |

---

## Machine Learning Methodology

| Model | Features |
|---|---|
| A: Borrower only | FICO, DTI, annual income, employment length, purpose, term |
| B: Extended | Model A features plus loan grade and interest rate |

Extreme DTI and income values are capped using training-period percentiles, and income is log-transformed.

### Temporal Split

| Dataset | Period | Loans |
|---|---|---:|
| Training | 2009–2015 | 826,359 |
| Validation | 2016 | 293,105 |
| Out-of-time test | 2017 | 169,321 |

### Test Performance (2017)

| Model | ROC-AUC | Gini | KS | PR-AUC | Brier |
|---|---:|---:|---:|---:|---:|
| A | 0.6584 | 0.3169 | 0.2281 | 0.3556 | 0.1711 |
| B | 0.6893 | 0.3786 | 0.2752 | 0.3828 | 0.1665 |

### Probability Calibration (Model B)

Platt scaling was fitted on the 2016 validation set and evaluated on the 2017 test set.

| Measure | Raw | Calibrated |
|---|---:|---:|
| Average predicted PD | 18.36% | 23.85% |
| Brier score | 0.1665 | 0.1642 |

The actual 2017 default rate was 23.13%. Loans are ranked for review using the raw model score.

### Review Capacity Comparison (2017, 35% review)

59,263 of 169,321 test loans are selected for review.

| Strategy | Defaults captured | Capture | Precision | Lift |
|---|---:|---:|---:|---:|
| Manual rule (ranked by number of flags) | 18,891 | 48.23% | 31.88% | 1.378x |
| Model A | 20,104 | 51.33% | 33.92% | 1.466x |
| Model B | 21,479 | 54.84% | 36.24% | 1.567x |

---

## Population Stability

Model B score PSI:

| Comparison | PSI |
|---|---:|
| Train vs validation | 0.0062 |
| Train vs test | 0.0066 |

Both values indicate low shift in the score distribution. Low PSI does not guarantee predictive performance.

---

## Recommendations

1. Rank applications for manual review by model score instead of counting rule flags.
2. Give extra attention to 60-month, low-grade and small-business loans.
3. Treat missing employment length as a data gap to verify during review.
4. Monitor score stability and calibration as new loan outcomes arrive.

---

## Power BI Dashboard

Data exports prepared for the dashboard:

- `risk_fact.csv`: loan-level dataset with borrower, risk category and default fields.
- `segment_ranking.csv`: default rates by grade, purpose, term, interest rate, FICO and DTI.

Planned two-page layout:

1. **Risk Overview:** portfolio KPIs, trends, segmentation and geography.
2. **Review Queue & Model:** model performance, default capture and prioritised loans.

---

## Repository Structure

```text
├── dashboard/
├── data/                  # Local only, not committed
├── models/
│   └── loan_default_model_B.joblib
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   ├── 02_sql_business_analysis.ipynb
│   └── 03_logistic_regression_model.ipynb
├── reports/
│   ├── decile_table_2017.csv
│   └── review_comparison_2017.csv
├── .gitignore
└── README.md
```

---

## How to Run

1. Download the dataset from Kaggle and place the accepted loans file in `data/raw/`.
2. Install the libraries: `pip install pandas numpy duckdb scikit-learn matplotlib seaborn joblib jupyter`
3. Run the notebooks in order: `01`, `02`, `03`.

---

## Limitations

- Only resolved loans are used, which can bias results, especially for recent years.
- Historical LendingClub data may not reflect current lending conditions.
- Model performance is moderate and not sufficient for production credit decisions.
- Grade and interest rate come from the lender's own underwriting.
- In the 35% comparison, the rule has many tied loans, broken by row order.
- Expected defaulted principal is an exposure proxy, not realised financial loss.
- State is not a model feature, but other features may still act as proxies for sensitive attributes. A fairness assessment would be required.

---

## Future Scope

- Complete the Power BI dashboard.
- Add SHAP-based explanations.
- Benchmark tree-based models.
- Perform fairness and subgroup performance checks.
- Add automated drift monitoring.

---

## Author

**Khushi Chauhan**
Data Analytics | SQL | Python | Machine Learning | Power BI
GitHub: [ikhushichauhan](https://github.com/ikhushichauhan)

---

*Developed for educational and analytical purposes using historical loan data.*