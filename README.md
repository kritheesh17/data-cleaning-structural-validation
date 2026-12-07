# Retail Orders Data Cleaning & Structural Validation

## Objective

This project profiles, cleans, and validates a retail transaction dataset while preserving the downloaded source unchanged. Cleaning choices are conservative: exact duplicate rows are removed, structural types and date representation are made explicit, and product-description boundary whitespace is trimmed. Business values that could be legitimate (including returns, adjustments, zero prices, and statistical outliers) are retained rather than guessed at or silently corrected.

## Dataset source

The original requested file was not present in the workspace. With approval, this project uses the public **Online Retail** dataset from the UCI Machine Learning Repository:

- Dataset page: <https://archive.ics.uci.edu/dataset/352/online+retail>
- Downloaded CSV: <https://archive.ics.uci.edu/static/public/352/data.csv>
- Citation: Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33.
- Local source file: `data/raw/retail_orders_raw.csv`

The UCI repository describes the source as retail transactions from 1 December 2010 through 9 December 2011. The notebook reads and records the actual local file dimensions, profile, and SHA-256 digest; its execution results are the source of truth for reported counts.

## Technologies

- Python
- pandas
- NumPy
- Jupyter Notebook

Matplotlib/Seaborn are not used because tabular summaries and explicit anomaly counts are more useful for this dataset's high-cardinality transaction fields.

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
  cleaning_log.csv
.gitignore
README.md
requirements.txt
```

## Cleaning operations

The notebook profiles the source before applying any changes. Its documented decisions are:

1. Remove exact duplicate records, retaining the first identical row. No fuzzy or near-duplicate matching is used.
2. Rename the eight source columns to explicit `snake_case` names.
3. Parse `InvoiceDate` using its observed month/day/year and hour/minute format; write standardized ISO-like date strings to the cleaned CSV.
4. Treat invoice and stock codes as text, and represent `CustomerID` as a nullable integer identifier rather than a continuous measure.
5. Trim leading/trailing whitespace in `Description` only. Internal spaces, case, and spelling are not changed without evidence.
6. Preserve missing `Description` and `CustomerID` values; no row is removed and no value is imputed because of missingness. The 43 missing `CustomerID` cells found on exact-duplicate copies are removed only as part of removing those duplicate rows.
7. Preserve negative quantities, negative/zero prices, cancellation/adjustment records, and statistically unusual numeric values. They are profiled and validated but not “corrected” without business rules.
8. Preserve country/category labels as supplied; no assumed equivalences or spelling substitutions are applied.

`reports/cleaning_log.csv` records the rule, rationale, before/after conditions, and validation status for each applied transformation. `Rows_Affected`, `Values_Changed`, `Values_Converted`, `Schema_Labels_Changed`, `Rows_Removed`, and `Missing_Cells_Removed` are separate measures; type conversions are not misreported as content edits.

## Validation

The notebook asserts that:

- exact duplicate records are eliminated;
- all required columns remain and have the expected cleaned types;
- dates parse and remain within the source date range;
- numeric values are finite and preserve the source-observed ranges, including legitimate negative values and outliers;
- text fields meet the documented whitespace rule;
- all remaining missing values are the explicitly preserved source missing values;
- the cleaned row count reconciles exactly to source rows minus exact duplicate removals, with no other deletions; and
- the raw file's SHA-256 digest is unchanged after processing.

## Reproduce the analysis

From the repository root, using Python 3.10 or newer:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute notebooks/data_cleaning_validation.ipynb --inplace
```

Alternatively, open `notebooks/data_cleaning_validation.ipynb` in Jupyter and run all cells with the repository root as the working directory. Running the notebook regenerates the cleaned CSV and cleaning log. The raw CSV is an input and is never written by the notebook.

## Outputs

- `data/cleaned/retail_orders_clean.csv` — cleaned transaction data.
- `reports/cleaning_log.csv` — auditable transformation log and validation status.
- `notebooks/data_cleaning_validation.ipynb` — profiling, decisions, implementation, comparisons, log summary, and executed validation results.

The raw dataset is included as `data/raw/retail_orders_raw.csv` for reproducibility and attribution. This workspace has not been published to GitHub; publishing must be initiated by the repository owner.
