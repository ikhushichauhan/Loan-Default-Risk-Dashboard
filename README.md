# Loan Default Risk Analysis

## Project Overview

Loan Default Risk Analysis is a data analytics project focused on understanding historical loan repayment patterns and identifying borrower segments associated with higher default rates.

The project uses the LendingClub loan dataset to analyze loan performance, borrower characteristics, credit grades, debt-to-income ratios, interest rates, and other risk-related factors.

The objective is to help banking and credit risk teams understand portfolio performance, identify historically higher-risk segments, and prioritize loans for further manual review.

**Dashboard Brand:** NOVA BANK  
**Project Type:** Data Analytics | SQL | Python | Power BI

---

## Business Problem

Financial institutions need to understand which borrower and loan characteristics are associated with higher loan default rates.

This project addresses the following business questions:

- What is the overall historical loan default rate?
- How does default rate vary across borrower income groups?
- Which loan purposes have higher historical default rates?
- How do credit grades and FICO scores relate to loan defaults?
- Does a higher debt-to-income ratio correspond to higher default rates?
- How do loan terms and interest rates affect repayment outcomes?
- Which borrower segments should be prioritized for manual risk review?

---

## Dataset

**Source:** [LendingClub Loan Data – Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club)

The dataset contains historical LendingClub loan records covering 2007–2018.

The original dataset contains a large number of loan attributes, including:

- Loan amount and loan term
- Interest rate
- Annual income
- Employment length
- Debt-to-income ratio
- FICO score
- Loan grade and sub-grade
- Loan purpose
- State
- Loan status

The original dataset is not included in this repository because of its large file size.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Data cleaning and preprocessing |
| Pandas | Data manipulation |
| Jupyter Notebook | Exploratory data analysis |
| SQL (DuckDB) | Business analysis and aggregations |
| Power BI | Interactive dashboard development |
| Git and GitHub | Version control |

---

## Project Workflow

### 1. Data Understanding and Cleaning

- Explored the original LendingClub dataset.
- Identified relevant columns for credit risk analysis.
- Handled missing and invalid values.
- Standardized loan status categories.
- Created a binary default indicator:
  - Fully Paid = 0
  - Charged Off / Default = 1
- Kept unresolved loan outcomes separate from resolved records.

### 2. Feature Engineering

Created additional analytical features:

- FICO score using the average of available FICO range values.
- Income brackets.
- DTI categories.
- Employment groups.
- Loan issue year.
- Payment-to-income percentage.
- Data quality indicators.

### 3. SQL Business Analysis

Used DuckDB SQL to analyze:

- Portfolio performance
- Income-wise default rates
- Employment-wise default rates
- Loan purpose analysis
- DTI-based risk analysis
- FICO score analysis
- Loan grade analysis
- Interest rate analysis
- Loan term analysis
- State-wise default rates
- Year-wise default trends
- Risk indicator analysis
- Manual review screening criteria

### 4. Power BI Dashboard

Developed a three-page interactive dashboard under the fictional banking brand NOVA BANK.

---

## Dashboard Pages

### Page 1: Portfolio Overview

Provides a high-level view of loan portfolio performance.

Key KPIs:
- Total Resolved Loans
- Total Loan Amount
- Average Loan Amount
- Fully Paid Loans
- Defaulted Loans
- Historical Default Rate

Visualizations:
- Default Rate by Income Bracket
- Default Rate by Employment Length
- Default Rate by Loan Purpose
- Default Rate by FICO Score
- Default Rate by Loan Grade

### Page 2: Borrower Risk Analysis

Explores how borrower and loan characteristics relate to historical default rates.

Visualizations:
- Default Rate by DTI Category
- Default Rate by Loan Term
- State-wise Default Rate
- Default Rate by Interest Rate
- Default Rate by Number of Risk Indicators
- Loan Grade and risk comparisons

### Page 3: Credit Risk Scoring & Review

Focuses on historical risk indicators and manual review prioritization.

Key KPIs:
- Flagged Resolved Loans
- Manual Review Rate
- High-Risk Grade Loans
- Low FICO Score Loans

Visualizations:
- Default Rate by Number of Risk Indicators
- Loan Distribution by Number of Risk Indicators
- Defaulted Loans by Loan Grade

---

## Key Findings

The analysis of resolved loan records produced the following findings:

| Metric | Result |
|---|---:|
| Total Resolved Loans | 1,348,099 |
| Fully Paid Loans | 1,078,739 |
| Defaulted Loans | 269,360 |
| Historical Default Rate | 19.98% |
| Total Loan Amount | $19,424.76 Million |
| Average Loan Amount | $14,409 |
| Flagged Resolved Loans | 473,709 |
| Manual Review Rate | 35.14% |

### Important Risk Insights

**1. Credit Grade**

Historical default rates increased across lower credit grades:

- Grade A: 6.04%
- Grade B: 13.40%
- Grade C: 22.44%
- Grade D: 30.38%
- Grade E: 38.43%
- Grade F: 45.15%
- Grade G: 49.67%

**2. Debt-to-Income Ratio**

Borrowers with higher DTI values showed higher historical default rates.

- DTI 0–10: 14.92%
- DTI 10–20: 17.87%
- DTI 20–30: 23.06%
- DTI 30–40: 29.10%
- DTI above 40: 30.59%

**3. FICO Score**

- FICO 580–669: 26.30%
- FICO 670–739: 19.97%
- FICO 740–799: 10.04%
- FICO 800+: 6.42%

**4. Interest Rate**

Higher interest rate categories were associated with higher historical default rates.

- Below 10%: 8.17%
- 10–15%: 18.61%
- 15–20%: 29.51%
- 20% and above: 40.64%

**5. Loan Term**

- 36-month loans: 16.02%
- 60-month loans: 32.45%

**6. Risk Indicators**

Historical default rates increased as the number of risk indicators increased:

| Risk Indicators | Historical Default Rate |
|---|---:|
| 0 | 15.49% |
| 1 | 25.56% |
| 2 | 37.73% |
| 3 | 47.67% |
| 4 | 56.69% |

The four-indicator group has a relatively small sample size and should be interpreted cautiously.

---

## Manual Review Criteria

The project uses the following screening criteria to identify loans for further manual review:

- Credit Grade E, F, or G
- DTI of 30 or above
- FICO score below 670
- Unknown employment length

The combined screening criteria flagged 473,709 resolved loan records, representing 35.14% of resolved loans.

These criteria are intended for analytical screening and prioritization, not automatic loan rejection.

The individual criteria overlap, so their counts should not be added together to calculate unique flagged loans.

---

## Repository Structure

```text
Loan-Default-Risk-Dashboard/
│
├── dashboard/
│   ├── NOVA_BANK_Loan_Default_Risk_Analytics.pbix
│   └── screenshots/
│       ├── portfolio_overview.png
│       ├── borrower_risk_analysis.png
│       └── credit_risk_review.png
│
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   └── 02_sql_business_analysis.ipynb
│
├── reports/
│   └── sql/
│
├── .gitignore
├── requirements.txt
└── README.md
```

The raw and processed datasets are excluded from the repository because of their size. They can be obtained from the original Kaggle source.

---

## Important Methodology and Limitations

- Historical default rates are calculated using resolved loans only.
- Fully Paid loans are classified as non-defaults.
- Charged Off and Default loans are classified as defaults.
- Unresolved loan outcomes are excluded from historical default-rate calculations.
- Historical associations do not establish causation.
- This project is an analytical dashboard, not a validated predictive credit scoring model.
- Recent loan years may have less mature repayment outcomes because unresolved loans are excluded.
- Manual review criteria are analytical screening indicators and should not be interpreted as automatic lending decisions.

---

## How to Explore the Project

1. Clone the repository.
2. Install the required Python dependencies.
3. Open the Jupyter notebooks to explore the data cleaning and SQL analysis.
4. Open the Power BI file using Power BI Desktop.
5. Explore the three dashboard pages.

```bash
git clone https://github.com/ikhushichauhan/Loan-Default-Risk-Dashboard.git

cd Loan-Default-Risk-Dashboard

pip install -r requirements.txt
```

---

## Author

**Khushi Chauhan**

Data Analytics | Python | SQL | Power BI

GitHub: [ikhushichauhan](https://github.com/ikhushichauhan)

---

## Project Objective

To transform historical loan data into meaningful business insights, understand borrower risk patterns, and support data-driven credit risk review and portfolio monitoring.
