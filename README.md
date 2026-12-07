# Retail Data Cleaning & Structural Validation

## Project overview

This project profiles UCI's Online Retail transactions, applies conservative and reproducible cleaning rules, preserves the source CSV, logs each transformation, and validates the cleaned output. The executed notebook generates every cleaned dataset and report in this repository.

## Dataset and attribution

The requested assignment file was not available locally. With user approval, this project uses the public **Online Retail** dataset (UCI Machine Learning Repository, dataset 352), created by Daqing Chen.

- Dataset page: <https://archive.ics.uci.edu/dataset/352/online+retail>
- Direct CSV source: <https://archive.ics.uci.edu/static/public/352/data.csv>
- DOI: <https://doi.org/10.24432/C5BW33>
- License listed by UCI: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Download date recorded for this source copy: 2026-12-07
- Local raw CSV: `data/raw/retail_orders_raw.csv` (45,038,760 bytes)
- Measured source dimensions: 541,909 rows × 8 columns

Citation: Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33.

The raw CSV is retained unchanged for comparison and reproducibility. UCI's attribution and license information should be retained when redistributing the data.

## Tools

- Python
- pandas
- NumPy
- Jupyter Notebook

The analysis uses tabular profiling rather than plots because transaction identifiers and categorical fields are high-cardinality.

## Repository structure

```text
data/
  raw/
    retail_orders_raw.csv
  cleaned/
    retail_orders_clean.csv
notebooks/
  data_cleaning_validation.ipynb
reports/
  initial_data_profile.csv
  cleaning_log.csv
  validation_report.csv
  before_after_summary.csv
.gitignore
README.md
requirements.txt
```

## Cleaning methodology

1. **Exact duplicates:** Remove duplicate rows only when every source field matches; retain the first record. No fuzzy matching is used.
2. **Column names and types:** Map the eight documented source columns to `snake_case`; store identifiers and text as nullable strings, `CustomerID` as nullable `Int64`, `Quantity` as an integer, `UnitPrice` as numeric pound sterling per item (the UCI variable description), and `InvoiceDate` as a parsed datetime.
3. **Dates:** Parse strictly using the observed `%m/%d/%Y %H:%M` source format. Invalid dates raise an error instead of being silently coerced.
4. **Text:** Strip leading and trailing whitespace from `Description` only. Preserve internal spaces, spelling, and capitalization because no canonical product mapping is supplied.
5. **Categories and unusual numeric values:** Preserve country labels, including `Unspecified`. Keep negative quantities, zero prices, and statistical outliers; they may be valid returns, cancellations, adjustments, free items, or large transactions. No unsupported business ranges or category equivalences are invented.
6. **Missing values:** Preserve missing `Description` and `CustomerID`; do not impute or drop transactions because of missingness. Forty-three missing `CustomerID` cells occurred on duplicate copies and disappear only when those exact duplicate rows are removed.
7. **Negative prices:** Preserve two negative `UnitPrice` records. Their source description is `Adjust bad debt`, but the dataset does not establish a price-specific business rule; these records are explicitly marked `REVIEW` in the validation report.

The cleaning log distinguishes rows affected, content values changed, type conversions, column-label changes, rows removed, and missing cells removed with duplicate rows. Counts for separate rules can overlap.

## Actual run results

| Measure | Result |
|---|---:|
| Source rows / columns | 541,909 / 8 |
| Clean rows / columns | 536,641 / 8 |
| Exact duplicate rows detected and removed | 5,268 |
| Missing cells before cleaning | 136,534 |
| Missing cells in cleaned data | 136,491 |
| Missing cells removed with duplicate copies | 43 |
| Missing values imputed | 0 |
| Description values trimmed | 112,371 |
| Non-missing values converted to the documented storage types | 3,083,355 |
| Column labels normalized | 8 |
| Validation status | 13 passed, 0 failed, 1 review |

The 14th validation item is a review flag for the two negative unit prices; it is not reported as passed. Remaining missing values are expected and documented. See the generated reports and executed notebook for per-column detail.

## Validation and reports

- `reports/initial_data_profile.csv` records source metadata, dimensions, data types, missing counts and percentages, cardinality, numerical descriptive statistics, complete nominal-field frequencies, IQR screening, and suspicious-value counts.
- `reports/cleaning_log.csv` records the rule, rationale, measured counts, before/after conditions, and status for every applied transformation or documented preservation decision.
- `reports/validation_report.csv` gives each check's expected condition, measured result, status, and explanation. Statuses are `PASS`, `FAIL`, or `REVIEW`; the notebook fails on failed checks and keeps unresolved business interpretation visible.
- `reports/before_after_summary.csv` reconciles row counts, missingness, types, cardinality, numerical ranges, and transformation counts.

The notebook verifies no exact duplicates remain, expected schema and dtypes, valid dates, finite numeric values with source-observed ranges preserved, documented missingness, exact row-count reconciliation, cleaning-log counts, CSV round-trip values, profile frequency totals, and unchanged raw-file SHA-256.

## Reproduce

Use Python 3.10 or newer from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/data_cleaning_validation.ipynb
```

Alternatively, open the notebook in Jupyter and run all cells. The notebook reads the raw CSV and regenerates the cleaned CSV and four reports. It does not write to the raw data file.

## Deliverables

- `data/raw/retail_orders_raw.csv` — preserved UCI source.
- `data/cleaned/retail_orders_clean.csv` — cleaned transactions.
- `notebooks/data_cleaning_validation.ipynb` — executed profiling, decisions, cleaning, comparisons, and validation.
- `reports/initial_data_profile.csv`
- `reports/cleaning_log.csv`
- `reports/validation_report.csv`
- `reports/before_after_summary.csv`
