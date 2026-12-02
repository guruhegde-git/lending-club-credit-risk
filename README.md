# Lending Club Credit Decision System

A credit risk project on US peer-to-peer loans: default probability (PD), loss given default (LGD), exposure at default (EAD), expected loss, and a cost-based approve or decline rule, back-tested on 2015 loans.

> **Read this first**
> - **US peer-to-peer data, not Indian bank data.** Results describe Lending Club loans only.
> - **Only approved loans are visible.** No reject inference is attempted.
> - **Findings are associations, not causes.**
> - **The 4% cost of funds in the cutoff stage is an assumption**, shown with 0% and 8% alternatives.

## What it does

| Stage | What | Tool |
|---|---|---|
| 1 | Load data, test which loans are old enough to have an outcome, define default, build leak-free features | DuckDB SQL (CTEs, window functions) |
| 2 | Risk driver analysis: default rate by grade, income, debt-to-income, loan-to-income, purpose, state | SQL |
| 3 | Vintage curves: cumulative default by issue year | SQL window functions |
| 4 | PD model: logistic regression plus a tree model, out-of-time split, AUC, Gini, KS, calibration, recalibration | Python, scikit-learn |
| 5-6 | LGD, EAD and expected loss (PD x LGD x EAD) | SQL, Python |
| 7 | Cost-based cutoff, compared with fixed-PD and rank-based rules, back-tested on 2015 | SQL, Python |
| 8 | Monitoring: population stability index on the score and inputs | Python |

## Main results

- Default rose from 12.3% (2013) to 14.9% (2015) inside every grade, while the grade mix got safer.
- Final PD model (logistic regression without Lending Club's own grade or rate): test AUC 0.683, a moderate ranking power. Lending Club's own fields add about 0.015 AUC. A tree model adds about 0.002.
- Every model under-predicts the 2015 default level (13.4% predicted against 14.9% actual); recalibration closes about 40% of that gap.
- LGD is about 89% and flat across grades. Exposure at default rises from 50% to 72% of the funded amount from grade A to G.
- Recommended rule: approve when the predicted default probability is below a ceiling set by the loan's price tier. At a 4% cost it approves 92.6% of 2015 applicants and earns $125.6 million against $125.4 million for approving all. At an 8% cost approving all loses $19.6 million and the rule earns $6.1 million.
- A stability check (PSI) stayed low while default drifted, so monitoring must also track predicted against actual default.

## Reports

Written in `reports/`:
- `executive_summary.docx` (one page)
- `credit_policy_memo.docx` (five pages)
- `methodology_note.docx` (eleven pages)

## Data

The data is not included. Download `accepted_2007_to_2018Q4.csv.gz` from the Kaggle dataset **wordsforthewise/lending-club** and place it in `data/raw/`.

## Folder structure

```
lending-club-credit-risk/
├── data/            raw file and the DuckDB database (not committed)
├── notebooks/       numbered notebooks, run in order
├── sql/             saved queries
├── outputs/
│   ├── tables/      numbered result tables (CSV)
│   └── figures/     charts
└── reports/         the three Word reports
```

## How to run

1. Install: Python 3, `duckdb`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`.
2. Put the data file in `data/raw/`.
3. Run the notebooks in order: `01_load_default_features`, `02_risk_drivers`, `03_vintage_curves`, `04_pd_model`, then the loss and cutoff cells. *(Edit these names to match your notebooks.)*
4. Only one notebook can open `data/lc.duckdb` at a time. Restart a notebook's kernel before opening the database in another.

## Limitations

Three loan vintages (2013 to 2015) in a benign period; moderate ranking power; credit-bureau field timing not confirmed against the data dictionary; simplified, undiscounted LGD; illustrative cost assumption; no stress test yet. Details are in the methodology note.

## Author

Guruganesh, MSc Business Analytics.
