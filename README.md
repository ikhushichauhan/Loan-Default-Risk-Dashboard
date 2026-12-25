# NOVA BANK | Loan Default Risk Analytics

**A data analytics and machine learning project for historical credit risk assessment**

An end-to-end loan default risk project combining DuckDB SQL business analysis, logistic regression modelling, out-of-time evaluation, Platt probability calibration, and capacity-aware manual review prioritisation.

> **Headline result:** At the same 35% manual review workload on 2017 loans (59,263 of 169,321 loans), Model B captured **54.84%** of observed defaults versus **48.35%** for the 4-flag rule (**+6.48 percentage points / 2,540 more defaults**).

---

## Project Overview

Lending teams need to understand borrower risk, identify high-risk segments, and allocate limited manual review capacity effectively.

This project analyses historical LendingClub loan data to:

- Understand portfolio-level default patterns across borrower and loan segments.
- Quantify risk across loan grade, purpose, term, FICO, DTI, income, employment, interest rate, and geography using DuckDB SQL.
- Train and compare two logistic regression models using a strict time-based split.
- Calibrate predicted default probabilities using Platt scaling fitted on the validation year.
- Compare PD-ranked review against a simple 4-flag manual review rule at a fixed 35% capacity.
- Prepare clean analytical datasets and summary reports for Power BI.

This is a historical risk analytics and review-prioritisation project, not a production lending or automated approval system.

---

## Business Question

Which historical loan applications carry the highest default risk, and how many observed defaults can the credit team capture within a fixed **35% manual review capacity** by ranking loans with a logistic regression PD score instead of a 4-flag manual rule?

---

## Data and Method

**Source:** [LendingClub loan dataset on Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club) (accepted loans, 2007–2018 Q4)

| Measure | Value |
|---|---:|
| Total records | 2,260,668 |
| Resolved loans analysed | 1,348,099 |
| Fully paid loans | 1,078,739 |
| Defaults | 269,360 |
| Historical default rate | 19.98% |
| Total loan amount (resolved) | $19.42B ($19,424.76M) |

- Unresolved loans (e.g. `Current`, `Late`, `In Grace Period`) are excluded from default-rate calculations and modelling.
- Special statuses `"Does not meet the credit policy. Status:Fully Paid"` (1,988) and `"Does not meet the credit policy. Status:Charged Off"` (761) are normalized into `Fully Paid` and `Charged Off` in `loan_status_clean`, producing 1,348,099 resolved loans.
- **2018 exclusion:** 2018 loans (495,242 total; 56,318 resolved; 438,924 unresolved; 15.76% observed default rate) are excluded from the trend and modelling pipeline because their outcomes are immature.
- Raw and processed datasets are kept locally in `data/` and are not committed to Git.

### Temporal Split

| Dataset | Period | Loans | Defaults |
|---|---|---:|---:|
| Training | 2009–2015 | 826,359 | 152,411 |
| Validation | 2016 | 293,105 | 68,252 |
| Out-of-time test | 2017 | 169,321 | 39,169 |

### Key Segment Default Rates (Resolved Loans)

| Dimension | Lowest default rate | Highest default rate |
|---|---|---|
| Loan grade | A: 6.04% | G: 49.67% |
| FICO score | 800+: 6.42% | 580–669: 26.30% |
| DTI | 0–10: 14.92% | Above 40: 30.59% |
| Interest rate | Below 10%: 8.17% | 20%+: 40.64% |
| Loan term | 36 months: 16.02% | 60 months: 32.45% |
| Income bracket | High Income: 16.20% | Low Income: 23.29% |
| Employment | 10+ Years: 18.80% | Unknown: 26.93% |
| Loan purpose | wedding: 12.43% | small_business: 29.86% |

### Manual Review Rule Baseline

A loan is flagged if it meets **any** of four conditions: grade E/F/G, DTI above 30 (`dti > 30`, i.e. `High (30-40)` or `Very High (Above 40)`; `30.0` falls in `Elevated (20-30)` and `999` is treated as `Suspicious`/missing), FICO score below 670, or unknown employment length. Across all 1,348,099 resolved loans, 473,709 loans (35.14%) are flagged, capturing 49.71% of defaults (28.27% default rate vs 15.49% unflagged; lift 1.415x).

### Modelling Features

- **Model A (Borrower Only):** `fico_score`, `dti_capped`, `log_annual_inc`, `emp_length`, `purpose`, `term`.
- **Model B (Extended):** Model A features plus `grade` and `int_rate`.
- Extreme DTI and income values are capped using training-period (2009–2015) 1st and 99th percentiles, and income is log-transformed (`log1p`).

---

## Dashboard

Two-page Power BI layout backed by `data/processed/risk_fact_powerbi.csv`, `data/processed/segment_ranking.csv`, and `data/processed/review_queue_2017.csv`:

1. **Risk Overview:** portfolio KPIs, default trends, segment ranking, and geography.
2. **Review Queue & Model:** model performance, default capture, calibration summary, and prioritised 2017 review queue.

*(Dashboard screenshots will be added here.)*

---

## Model Results

### Model A vs Model B (Validation 2016 and Test 2017)

| Metric | Model A (Validation) | Model B (Validation) | Model A (2017 Test) | Model B (2017 Test) |
|---|---:|---:|---:|---:|
| ROC-AUC | 0.6680 | 0.7000 | 0.6584 | 0.6893 |
| Gini | 0.3360 | 0.3999 | 0.3169 | 0.3786 |
| KS | 0.2368 | 0.2876 | 0.2281 | 0.2752 |
| PR-AUC | 0.3772 | 0.4063 | 0.3556 | 0.3828 |
| Brier Score | 0.1700 | 0.1657 | 0.1711 | 0.1665 |

### Rule vs Model Comparison at 35% Review Capacity (2017 Test)

59,263 of 169,321 resolved 2017 loans are selected for review. Total test defaults: 39,169 (23.13%).

| Strategy | Defaults captured | Capture | Precision | Lift |
|---|---:|---:|---:|---:|
| Manual Rule (indicator ranking) | 18,939 | 48.35% | 31.96% | 1.381x |
| Model A (Borrower Only) | 20,104 | 51.33% | 33.92% | 1.466x |
| Model B (Borrower + Grade + Interest) | 21,479 | 54.84% | 36.24% | 1.567x |

### Calibration (Platt Scaling — Model B)

Platt scaling (`LogisticRegression(C=1e6)` on the clipped logit of raw scores) was fitted on the 2016 validation set and evaluated on the 2017 test set. Loan rankings continue to use `Raw_PD`.

| Measure | Raw | Platt-Calibrated |
|---|---:|---:|
| Average predicted PD | 18.36% | 23.85% |
| Maximum predicted PD | 0.7483 | 0.7969 |
| Brier score | 0.1665 | 0.1642 |

Actual 2017 test default rate: **23.13%**.

### Population Stability (Model B Score PSI)

| Comparison | PSI |
|---|---:|
| Train (2009–2015) vs Validation (2016) | 0.0062 |
| Train (2009–2015) vs Test (2017) | 0.0066 |

Both values indicate low score-distribution shift. Low PSI does not guarantee predictive performance.

---

## Recommendations

1. **Replace the 4-flag manual rule with Model B PD-ranked review.** At the same 35% review capacity on 2017 loans, Model B captures **54.84%** of defaults versus **48.35%** for the manual rule (**+6.48 percentage points**, or **2,540 additional defaults**). Compared with Model A (51.33%), Model B captures **+3.51 percentage points** (**1,375 additional defaults**).
2. **Prioritise high-risk segments for deeper checks**, particularly 60-month loans (32.45%), low grades (E–G: 38.43%–49.67%), and small-business loans (29.86%).
3. **Treat unknown employment length as a verification gap** rather than benign missing data (26.93% default rate).
4. **Recalibrate and monitor regularly** as new resolved outcomes arrive, since raw probabilities shift under changing portfolio default rates.

---

## Limitations

1. **Historical Outcome and Censoring:** The analysis uses resolved loans only. Current and other unresolved loans are excluded from model training and evaluation. This can introduce outcome-selection bias, particularly for recent loan vintages. The 2017 test results represent resolved loans from that year, not the complete 2017 loan portfolio.
2. **Historical Data:** The model is trained on LendingClub data from 2009–2015, validated on 2016, and tested on 2017. Its performance may not generalize to current lending markets or future economic conditions.
3. **Model Performance:** Model B achieved a 2017 out-of-time test ROC-AUC of 0.6893 and captured 54.84% of defaults at a 35% review capacity. This is a moderate ranking result, not evidence of production-ready credit scoring.
4. **Probability Calibration:** Raw probabilities underestimate the 2017 default rate (18.36% predicted vs 23.13% actual). Platt scaling fitted on the 2016 validation set brings the calibrated average predicted PD to 23.85% (vs 23.13% actual), caps the maximum calibrated PD at 0.7969, and improves the Brier score from 0.1665 to 0.1642. Rankings continue to use `Raw_PD`, and calibrated values still need further validation before use as individual risk estimates.
5. **Lender-Assigned Features:** Model B includes loan grade and interest rate, which come from the lender's underwriting process and may encode previous decisions. Model A provides a borrower-features-only comparison.
6. **Fairness and Geographic Considerations:** Geographic variables were excluded from the models. Other borrower characteristics may still act as proxies for sensitive attributes, so a separate fairness assessment would be required.
7. **Intended Use:** This is an educational project. Predictions should not be the sole basis for approving, rejecting, pricing, or limiting credit.

---

## How to Run

1. Download the LendingClub accepted loans dataset from Kaggle and place `accepted_2007_to_2018Q4.csv.gz` in `data/raw/`.
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   pip install -r requirements.txt jupyter
   ```
3. Run the notebooks in order:
   - `notebooks/01_dataset_understanding.ipynb`
   - `notebooks/02_sql_business_analysis.ipynb`
   - `notebooks/03_logistic_regression_model.ipynb`

---

## Repo Structure

```text
├── dashboard/
│   ├── NOVA_BANK_Loan_Default_Risk_Analytics.pbix
│   ├── PORTFOLIO_OVERVIEW.png
│   ├── BORROWER _RISK_ANALYSIS.png
│   └── CREDIT_RISK_&_REVIEW.png
├── data/                                    # Local only (gitignored)
├── models/                                  # Tracked serialized Model B artifact (5.5 KB)
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   ├── 02_sql_business_analysis.ipynb
│   └── 03_logistic_regression_model.ipynb
├── reports/
│   ├── business_risk_insights.md
│   ├── calibration_summary.csv
│   ├── data_quality_summary.md
│   ├── decile_table_2017.csv
│   ├── decile_table_test_model_B.csv
│   ├── model_comparison.csv
│   ├── model_evaluation_summary.md
│   ├── review_capacity_comparison.csv
│   ├── review_comparison_2017.csv
│   └── review_queue_top5000_sample.csv
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Author

**Khushi Chauhan** — [GitHub: ikhushichauhan](https://github.com/ikhushichauhan)

*Developed for educational and analytical purposes using historical loan data.*
