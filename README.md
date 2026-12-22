# What Drives Mortgage Approval in New York? (HMDA 2016-2017)

An end-to-end analysis of ~446,000 New York State mortgage applications from the CFPB's Home Mortgage Disclosure Act (HMDA) 2017 data, replicated on the 2016 data. It covers data cleaning, exploratory analysis, visualization, regression and gradient-boosting models, confidence intervals, and a look at lender- and group-level differences in approval.

**Notebook:** [hmda_ny_2017_mortgage_analysis.ipynb](hmda_ny_2017_mortgage_analysis.ipynb) (all outputs included, so it reads without running anything)

**Tools:** Python, pandas, seaborn / matplotlib, scikit-learn, SciPy

![Approval rate by income group](images/q1_approval_by_income.png)

## Key findings

- **Income matters, mostly at the low end.** Approval rises from **67.7%** (lowest income quartile) to **82.8%** (highest), and flattens above about $87k.
- **Neighborhood matters modestly.** Approval is **73.4%** in low-owner-occupancy tracts vs. **81.3%** in high-owner-occupancy tracts.
- **Debt-to-income is the top denial reason**, cited in 26.2% of denials (22.9% as the first reason), then credit history (22.8%) and collateral (16.0%). 24.5% of denials have no reason recorded. Low-income denials lean on debt-to-income (33.9%); high-income denials more often cite collateral or incomplete files.
- **The lender matters most.** Approval rates range from **5% to 99%** across 115 lenders with 500+ decisions. In a gradient-boosting model, adding the lender raises test AUC from **0.73 to 0.79**, and lender is the strongest single predictor, ahead of income.
- **Loan purpose matters more than loan type.** Home purchase **86.2%** approved, refinance **70.0%**, home improvement **61.2%**. Conventional, FHA and VA loans are within about one point of each other.
- **Approval gaps by race and ethnicity persist after adjustment.** Comparing applicants at the same lender, in the same county, with similar income, loan size and loan type, Black applicants have about **0.58x** the odds of approval of White applicants (95% CI 0.54 to 0.63), and Hispanic applicants about **0.73x** those of non-Hispanic applicants (0.69 to 0.78). The sex difference disappears once income and loan characteristics are controlled for. These are statistical gaps, not proof of cause: credit score is not in the public data.
- **The findings replicate in 2016.** The same analysis on the 2016 file gives the same patterns, including nearly identical within-lender gaps (Black applicants 0.57, Hispanic 0.70), with overlapping confidence intervals.

![Odds of approval vs. reference group, 2016 vs. 2017](images/gaps_2016_vs_2017.png)

![Odds of approval vs. reference group as controls are added](images/gaps_within_lender.png)

| Denial reasons | Predictive power |
|---|---|
| ![Denial reasons](images/denial_reasons_all.png) | ![Feature importance](images/feature_importance.png) |

## Approach
1. **Load and explore:** shape, types, nulls, duplicates, outcome mix
2. **Clean:** drop exact duplicates, keep only needed columns, keep decided applications (originated vs. denied), handle nulls per question, remove income outliers (1.5 x IQR)
3. **Engineer features:** income quartiles, owner-occupancy ratio and tiers
4. **Answer three questions** (income, neighborhood owner-occupancy, denial reasons) with charts and a sensitivity check
5. **Model:** logistic regression for each factor holding the others constant
6. **Extend:** all three denial reasons; approval by lender, loan type and applicant group; logistic regression with controls; gradient boosting with permutation importance; staged controls for geography and lender fixed effects with lender-clustered 95% confidence intervals; and a look at the lenders at the extremes
7. **Replicate:** repeat the key analyses on the 2016 file with identical definitions

## Run it yourself
1. Download and unzip both files into a `data/` folder next to the notebook (the CSVs are too large for GitHub and are git-ignored):
   - [hmda_2017_ny_all-records_labels.zip](https://files.consumerfinance.gov/hmda-historic-loan-data/hmda_2017_ny_all-records_labels.zip) (main analysis)
   - [hmda_2016_ny_all-records_labels.zip](https://files.consumerfinance.gov/hmda-historic-loan-data/hmda_2016_ny_all-records_labels.zip) (replication in section 9)
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebook: `jupyter lab hmda_ny_2017_mortgage_analysis.ipynb`

To read the CSVs from somewhere else, set the `HMDA_CSV` (2017) and `HMDA_CSV_2016` environment variables to their paths. The full notebook takes several minutes to run, and it re-creates the charts in `images/`.

## Project structure
```
hmda-ny-2017/
├── hmda_ny_2017_mortgage_analysis.ipynb   # the analysis
├── images/                                # charts exported from the notebook
├── requirements.txt
├── README.md
└── data/                                  # not committed; see "Run it yourself"
```

## Limitations
- Association, not causation. The public HMDA file has no credit score, debt or assets.
- One state and two years. The HMDA reporting format changed in 2018, so later years would need column remapping.
- Confidence intervals use lender-clustered standard errors, which is an approximation; small groups should still be read cautiously.

See the notebook's summary for the full list of assumptions and limitations.

## Data source
Consumer Financial Protection Bureau, [Home Mortgage Disclosure Act data](https://www.consumerfinance.gov/data-research/hmda/) ([code sheet](https://files.consumerfinance.gov/hmda-historic-data-dictionaries/lar_record_codes.pdf)).
