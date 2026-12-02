# NOVA BANK – Loan Default Risk Analytics

An end-to-end credit risk analytics project combining Python, SQL, DuckDB, Logistic Regression and Power BI to analyze historical loan defaults, identify borrower risk patterns, and evaluate risk-based loan review strategies.

---

## Project Overview

Loan default risk is an important challenge for financial institutions. Identifying borrowers who are more likely to default can help lenders prioritize manual reviews and make better-informed lending decisions.

This project analyzes historical LendingClub loan data to:

- Understand loan portfolio performance.
- Identify borrower and loan characteristics associated with defaults.
- Analyze historical default patterns across income, FICO score, DTI, employment, loan purpose and loan grade.
- Build a rule-based risk screening strategy.
- Develop and compare two Logistic Regression models.
- Evaluate model performance using temporal validation and out-of-time testing.
- Compare model-based screening against a manual rule at the same review capacity.
- Present business insights through an interactive Power BI dashboard.

**Project:** NOVA BANK Loan Default Risk Analytics  
**Domain:** Banking, Credit Risk, Financial Analytics  
**Project Type:** End-to-End Data Analytics + Machine Learning

---

## Business Problem

Financial institutions need effective ways to identify potentially risky loans without manually reviewing every application.

The project addresses the following business questions:

1. What is the overall historical loan default rate?
2. Which borrower characteristics are associated with higher default rates?
3. How do FICO score, DTI, income, employment length, loan grade and interest rate relate to default risk?
4. Can a rule-based screening approach identify a meaningful proportion of defaults?
5. Can Logistic Regression improve default identification at a fixed manual review capacity?
6. How consistently does the model perform on a later loan vintage?

---

## Dataset

**Source:** LendingClub Loan Data

[Kaggle – LendingClub Dataset](https://www.kaggle.com/datasets/wordsforthewise/lending-club)

The dataset contains historical LendingClub loan records from 2007 to 2018.

### Dataset Overview

| Metric | Value |
|---|---:|
| Original records | 2,260,668 |
| Original columns | 151 |
| Resolved loans | 1,348,099 |
| Fully paid loans | 1,078,739 |
| Defaulted loans | 269,360 |
| Unresolved loans | 912,569 |
| Historical default rate | 19.98% |

The historical default rate is calculated using resolved loans only.

### Target Variable

`default_flag`

- Fully Paid = 0
- Charged Off / Default = 1
- Unresolved loan outcomes are excluded from supervised model training and evaluation.

The project uses historical outcomes for analysis. Historical default rates represent observed associations and should not be interpreted as individual predicted probabilities.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing, analysis and machine learning |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| DuckDB | Efficient analytical SQL queries |
| SQL | Business analysis and aggregations |
| Scikit-learn | Logistic Regression and model evaluation |
| Matplotlib | Visualizations and calibration plots |
| Jupyter Notebook | Analysis and experimentation |
| Power BI | Interactive dashboards |
| Git & GitHub | Version control and project hosting |

---

## Project Workflow

### 1. Data Understanding and Cleaning

- Explored the original LendingClub dataset.
- Examined dataset schema, column types and missing values.
- Audited loan status distribution.
- Defined the default target variable.
- Separated resolved and unresolved loan records.
- Created a cleaned analytical dataset.
- Performed feature engineering.

### 2. Feature Engineering

The project uses the following analytical features:

- FICO score
- DTI
- Annual income
- Income bracket
- Employment length and employment group
- Loan purpose
- Loan term
- Loan grade
- Interest rate
- Issue year
- Data quality indicators

Additional checks were performed for missing, invalid and suspicious DTI and income values.

### 3. SQL Business Analysis

Used DuckDB and SQL to analyze:

- Default rate by income bracket
- Default rate by employment length
- Default rate by loan purpose
- Default rate by DTI category
- Default rate by FICO score
- Default rate by loan grade
- Default rate by interest rate
- Default rate by loan term
- State-wise default rates
- Year-wise default trends
- Risk indicator distribution

### 4. Power BI Dashboard

The Power BI dashboard contains three pages.

**Page 1 – Portfolio Overview**

- Total loan amount
- Total resolved loans
- Average loan amount
- Fully paid loans
- Defaulted loans
- Historical default rate
- Default rate by income bracket
- Default rate by employment length
- Default rate by loan purpose
- Default rate by FICO score
- Default rate by loan grade

**Page 2 – Borrower Risk Analysis**

- Default rate by DTI category
- Default rate by interest rate
- Default rate by loan term
- Defaulted loans by loan grade
- State-wise default rate
- Default rate by number of risk indicators

**Page 3 – Credit Risk Scoring & Review**

- Flagged resolved loans
- Manual review rate
- High-risk grade loans
- Low FICO score loans
- Precision rate
- Capture rate
- Lift
- Default rate by number of risk indicators
- Loan distribution by number of risk indicators
- Defaulted loans by loan grade
- Flagged vs unflagged default rate comparison

---

## Rule-Based Risk Screening

A manual screening strategy was created using four risk indicators:

1. FICO score below 670
2. DTI category of 30 or above
3. Loan grade E, F or G
4. Unknown employment length

A loan is flagged if at least one of these conditions is met.

### Historical Screening Results

| Metric | Result |
|---|---:|
| Total resolved loans | 1,348,099 |
| Flagged loans | 473,709 |
| Review rate | 35.14% |
| Defaults captured | 133,902 |
| Capture rate | 49.71% |
| Precision | 28.27% |
| Lift | 1.415x |

The screening strategy identifies a higher-default-rate group, but it is a historical rule-based approach rather than a validated future prediction model.

---

## Logistic Regression Modeling

Two Logistic Regression models were developed to compare borrower-level information with additional lender-assigned underwriting information.

### Model A – Borrower Only

Uses borrower and loan application characteristics:

- FICO score
- DTI
- Annual income
- Employment length
- Loan purpose
- Loan term

### Model B – Borrower + Grade + Interest Rate

Uses the Model A features with two additional lender-assigned variables:

- Loan grade
- Interest rate

This comparison evaluates whether lender-assigned underwriting features add predictive information.

### Temporal Validation Strategy

A time-based split was used instead of a random train-test split.

| Dataset | Issue Years | Purpose |
|---|---|---|
| Training | 2009–2015 | Model training |
| Validation | 2016 | Model comparison and selection |
| Test | 2017 | Out-of-time evaluation |

Only resolved loans were included in supervised model training and evaluation.

### Model Performance – Validation (2016)

| Metric | Model A | Model B |
|---|---:|---:|
| ROC-AUC | 0.6666 | 0.6997 |
| Gini | 0.3332 | 0.3993 |
| KS | 0.2356 | 0.2877 |
| PR-AUC | 0.3743 | 0.4042 |
| Brier Score | 0.1702 | 0.1657 |

### Model Performance – Out-of-Time Test (2017)

| Metric | Model A | Model B |
|---|---:|---:|
| ROC-AUC | 0.6576 | **0.6889** |
| Gini | 0.3151 | **0.3778** |
| KS | 0.2280 | **0.2764** |
| PR-AUC | 0.3504 | **0.3779** |
| Brier Score | 0.1718 | **0.1669** |

Model B performed better than Model A across the reported test metrics.

The test ROC-AUC improvement was 3.13 percentage points.

---

## Business Impact – Review Capacity Comparison

Both models and the rule-based strategy were evaluated at the same 35% manual review capacity on the 2017 test set.

| Strategy | Reviewed Loans | Defaults Captured | Capture Rate | Precision | Lift |
|---|---:|---:|---:|---:|---:|
| Model A | 59,263 | 20,126 | 51.38% | 33.96% | 1.468x |
| Model B | 59,263 | 21,488 | **54.86%** | **36.26%** | **1.567x** |
| Manual Rule | 59,263 | 18,888 | 48.22% | 31.87% | 1.378x |

### Key Business Finding

At the same 35% review capacity:

- Model B captured 54.86% of defaults.
- The manual rule captured 48.22% of defaults.
- Model B captured 2,600 additional defaults compared with the manual rule.
- Model B achieved a higher precision and lift.

This demonstrates that model-based ranking improved historical default identification compared with the existing indicator-ranking approach on the 2017 resolved-loan test sample.

---

## Additional Model Validation

### 1. Decile Analysis

Loans were ranked by predicted default probability and divided into ten groups.

Model B captured:

| Risk Segment | Cumulative Defaults Captured |
|---|---:|
| Top 10% | 21.06% |
| Top 20% | 36.71% |
| Top 30% | 50.12% |

This helps assess how effectively the model prioritizes higher-risk loans.

### 2. Calibration Analysis

Calibration curves and Brier Scores were used to compare predicted probabilities with observed default rates.

Model B achieved a lower Brier Score than Model A on both validation and test data.

However, predicted default probabilities tended to underestimate the observed default rate. Further probability calibration would be required before interpreting them as reliable individual risk estimates.

### 3. Population Stability Index (PSI)

Feature distributions were compared between the training period (2009–2015) and the test period (2017).

| Feature | PSI |
|---|---:|
| Interest Rate | 0.0856 |
| Purpose | 0.0468 |
| Employment Length | 0.0248 |
| Grade | 0.0208 |
| FICO Score | 0.0204 |
| Annual Income | 0.0099 |
| DTI | 0.0046 |
| Loan Term | 0.0007 |

All analyzed features had PSI values below 0.10, indicating low distribution drift under commonly used PSI screening guidelines.

Low PSI does not independently establish model accuracy or long-term stability.

### 4. Model Risk Drivers

Logistic Regression coefficients and odds ratios were extracted to understand the direction of association between model features and default odds.

Examples of observed associations included:

- Higher FICO scores were associated with lower default odds.
- Higher DTI was associated with higher default odds.
- Loan grades E, F and G showed positive default-risk associations relative to their reference categories.
- Grade A and shorter loan terms showed lower default odds relative to their reference categories.

These are model associations, not causal relationships.

---

## Key Business Insights

1. Historical default rates increased across weaker loan grades, with Grade G showing the highest observed default rate.
2. Borrowers with lower FICO scores had higher historical default rates.
3. Higher DTI categories were associated with higher default rates.
4. Loans with a 60-month term had a higher historical default rate than loans with a 36-month term.
5. Small Business loans showed a relatively high historical default rate, although sample sizes vary across purposes.
6. Unknown employment information was associated with a higher historical default rate.
7. Model B improved default capture compared with the manual rule at the same 35% review capacity in the 2017 test sample.

---

## Repository Structure

```text
Loan-Default-Risk-Analysis/
│
├── data/
│   ├── raw/
│   │   └── accepted_2007_to_2018Q4.csv.gz
│   │
│   └── processed/
│       ├── loan_risk_analytics.csv.gz
│       └── dashboard/
│           ├── income_risk.csv
│           ├── employment_risk.csv
│           ├── purpose_risk.csv
│           ├── dti_risk.csv
│           ├── fico_risk.csv
│           ├── grade_risk.csv
│           ├── interest_risk.csv
│           ├── term_risk.csv
│           ├── state_risk.csv
│           ├── yearly_trend.csv
│           ├── risk_indicator_analysis.csv
│           └── portfolio_summary.csv
│
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   ├── 02_sql_business_analysis.ipynb
│   └── 03_logistic_regression_model.ipynb
│
├── dashboard/
│   ├── NOVA_BANK_Loan_Default_Risk_Analytics.pbix
│   └── screenshots/
│       ├── portfolio_overview.png
│       ├── borrower_risk_analysis.png
│       └── credit_risk_review.png
│
├── .gitignore
└── README.md
```

Large raw and processed datasets are excluded from GitHub through `.gitignore`.

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/ikhushichauhan/Loan-Default-Risk-Dashboard.git

cd Loan-Default-Risk-Dashboard
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install pandas numpy duckdb scikit-learn matplotlib jupyter
```

### 4. Download the Dataset

Download the LendingClub dataset from Kaggle:

https://www.kaggle.com/datasets/wordsforthewise/lending-club

Place the original compressed dataset in:

```text
data/raw/
```

### 5. Run the Notebooks

Open the project in VS Code or Jupyter Notebook and execute the notebooks in order:

1. `01_dataset_understanding.ipynb`
2. `02_sql_business_analysis.ipynb`
3. `03_logistic_regression_model.ipynb`

The processed dataset and dashboard exports are generated through the analysis workflow.

### 6. Open the Power BI Dashboard

Open the `.pbix` file from the `dashboard/` folder in Power BI Desktop.

The dashboard uses the processed analytical data. If the source files are not available locally, update the data-source paths before refreshing the report.

---

## Limitations and Responsible Use

### Historical Outcome and Censoring

The analysis uses resolved loans only. Current and other unresolved loans are excluded from model training and evaluation. This can introduce outcome-selection bias, particularly for recent loan vintages. The 2017 test results represent resolved loans from that year, not the complete 2017 loan portfolio.

### Historical Data

The model is trained on historical LendingClub data from 2009–2015, validated on 2016, and tested on 2017. Its performance may not generalize to current lending markets or future economic conditions.

### Model Performance

Model B achieved a test ROC-AUC of 0.6889 and captured 54.86% of defaults at a 35% review capacity. This is a moderate ranking result, not evidence of production-ready credit scoring.

### Probability Calibration

The model's predicted default probabilities tend to underestimate the observed default rate. Further calibration and validation would be required before interpreting predicted probabilities as reliable individual risk estimates.

### Lender-Assigned Features

Model B includes loan grade and interest rate, which are assigned through the lender's historical underwriting process. These features improve predictive performance but may encode previous underwriting decisions. Model A provides a borrower-feature-only comparison.

### Fairness and Geographic Considerations

Geographic variables were excluded from the current models. Other borrower characteristics may still act as proxies for sensitive attributes. A separate fairness assessment would be required before any real lending use.

### Intended Use

This project is an educational and analytical demonstration. Predictions should not be used as the sole basis for approving, rejecting, pricing, or limiting credit. Human review, current data, regulatory compliance, fairness testing, and independent validation would be necessary for real-world deployment.

---

## Author

**Khushi Chauhan**

GitHub: [@ikhushichauhan](https://github.com/ikhushichauhan)

Project Repository: [Loan-Default-Risk-Dashboard](https://github.com/ikhushichauhan/Loan-Default-Risk-Dashboard)
