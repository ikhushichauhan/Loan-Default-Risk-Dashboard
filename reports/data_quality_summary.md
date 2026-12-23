# Data Quality Summary
## NOVA BANK — Loan Default Risk Analytics

### 1. Dataset Overview

The analytical dataset contains resolved historical loan records used for business analysis and model development.

| Metric | Result |
|---|---:|
| Total resolved loans | 1,348,099 |
| Total defaults | 269,360 |
| Overall default rate | 19.98% |
| Unique loan IDs | 1,348,099 |
| Null target values | 0 |

### 2. Validation Checks

The following checks were performed during SQL-based data preparation:

- Verified unique loan IDs.
- Checked target variable completeness.
- Excluded unresolved loan statuses from resolved-loan analysis.
- Created derived FICO and interest-rate categories.
- Standardised borrower and loan-risk segments.
- Prepared aggregated segment-level data for Power BI.

### 3. Derived Categories

**FICO categories**
- Below 580
- 580–669
- 670–739
- 740–799
- 800+

**Interest rate categories**
- Below 10%
- 10–14.99%
- 15–19.99%
- 20%+

### 4. Data Quality Considerations

- Missing and invalid borrower attributes require careful treatment.
- Missing values should not automatically be interpreted as low risk.
- Historical default rates vary across issue years and borrower segments.
- Resolved-loan analysis and 2017 model test metrics represent different populations and should not be mixed.

### 5. Analytical Outputs

Two Power BI data exports were prepared:

- `risk_fact.csv` — loan-level analytical fact table.
- `segment_ranking.csv` — aggregated risk statistics across selected loan and borrower segments.

### 6. Conclusion

The SQL validation confirmed 1,348,099 unique resolved loan records with no null target values. The prepared analytical tables support portfolio-level and segment-level risk exploration.