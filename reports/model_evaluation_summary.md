# Model Evaluation Summary
## NOVA BANK — Loan Default Risk Analytics

### 1. Objective
Evaluate logistic regression models for identifying historical loan default risk using a time-based validation strategy. The objective is to assess risk-ranking performance and support a capacity-constrained manual review workflow.

### 2. Dataset Split

| Dataset | Period | Records |
|---|---|---:|
| Training | 2009–2015 | 826,359 |
| Validation | 2016 | 293,105 |
| Out-of-time Test | 2017 | 169,321 |

Test-set defaults: 39,169 (23.13%).

### 3. Model Comparison

Two Logistic Regression models were evaluated:

- **Model A:** FICO score, DTI, annual income, employment length, loan purpose and loan term.
- **Model B:** Model A features with loan grade and interest rate.

Model B was selected based on stronger validation and test-set risk-ranking performance.

| Metric | Model B |
|---|---:|
| Test ROC-AUC | 0.6893 |
| Gini | 0.3786 |
| KS Statistic | 0.2752 |
| PR-AUC | 0.3828 |
| Raw Brier Score | 0.1665 |
| Calibrated Brier Score | 0.1641 |

### 4. Calibration

Isotonic calibration was fitted using the 2016 validation dataset and evaluated on the 2017 test dataset.

- Raw average predicted probability: 18.36%.
- Calibrated average predicted probability: 23.83%.
- Actual test default rate: 23.13%.
- Brier score improved from 0.1665 to 0.1641.

Calibration improved probability accuracy, although it does not guarantee perfect calibration across every borrower segment.

### 5. Review Capacity Performance

At a 35% manual review capacity:

| Metric | Result |
|---|---:|
| Test loans | 169,321 |
| Selected for review | 59,263 |
| Model B default capture | 54.84% |
| Model A default capture | 51.33% |

The model prioritises a subset of loans for review rather than automatically approving or rejecting applications.

### 6. Population Stability

Population Stability Index (PSI):

| Comparison | PSI |
|---|---:|
| Train vs Validation | 0.0062 |
| Train vs Test | 0.0066 |

Both values indicate low population distribution shift under the chosen PSI methodology. This does not independently establish predictive accuracy or eliminate other forms of model risk.

### 7. Important Risk Associations

Selected Model B coefficient observations:

- Grade G: odds ratio 1.5031.
- Small-business purpose: odds ratio 1.4676.
- Grade F: odds ratio 1.3505.
- FICO score: odds ratio 0.8430 per standard deviation.
- 36-month term: odds ratio 0.4996 relative to the 60-month reference category.

These are model associations, not causal effects. Categorical odds ratios are relative to omitted reference categories.

### 8. Limitations

- Historical data may not represent current lending conditions.
- Logistic regression captures only relationships represented by its features and functional form.
- Calibration and performance may change over time.
- Defaulted principal is an exposure proxy, not realised financial loss.
- Model outputs are intended for analytical review prioritisation, not production underwriting decisions.

### 9. Conclusion

Model B demonstrated better risk-ranking performance than Model A and captured 54.84% of observed defaults within a 35% review capacity on the 2017 out-of-time test set.

The results support further investigation of a human-in-the-loop loan risk review workflow, subject to additional validation, fairness assessment and monitoring.