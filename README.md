# Retail Data Cleaning & Structural Validation

## Project overview

This project performs reproducible initial profiling, evidence-backed data cleaning, transformation logging, and programmatic structural validation on retail order transactions using Python and pandas. All cleaned datasets and audit reports are generated directly by executing [notebooks/data_cleaning_validation.ipynb](notebooks/data_cleaning_validation.ipynb) without modifying the preserved raw source file.

## Dataset source

The raw dataset is stored locally at `data/raw/retail_orders_raw.csv`, sourced from the public **Online Retail** dataset in the UCI Machine Learning Repository (Dataset ID 352), created by Daqing Chen:

- **Dataset name:** Online Retail (UCI Dataset ID 352)
- **Original source:** Daqing Chen, UCI Machine Learning Repository — <https://archive.ics.uci.edu/dataset/352/online+retail>
- **Direct CSV URL:** <https://archive.ics.uci.edu/static/public/352/data.csv>
- **DOI:** <https://doi.org/10.24432/C5BW33>
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Download date:** `2026-12-07`
- **Local raw file size:** `45,038,760` bytes
- **Raw SHA-256 checksum:** `a2f79bbdd4463df6db8a3f5a50b9c980ae8f645a370bf5e2c0d6097f9e817b05`
- **Measured raw dimensions:** `541,909` rows × `8` columns

Citation: Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5BW33>.

> Note: `data/raw/retail_orders_raw.csv` is ~45.0 MB (under GitHub's 100 MB limit) and is preserved unchanged in the repository. Should a fresh download ever be needed, fetch the UCI CSV from the direct source URL above and save it to `data/raw/retail_orders_raw.csv`.

## Tools used

- Python `3.13.5`
- pandas `3.1.2`
- NumPy `2.5.5`
- Jupyter (`nbconvert` / `ipykernel`)

## Repository structure

```text
data-cleaning-structural-validation/
├── data/
│   ├── raw/
│   │   └── retail_orders_raw.csv
│   └── cleaned/
│       └── retail_orders_clean.csv
├── notebooks/
│   └── data_cleaning_validation.ipynb
├── reports/
│   ├── initial_data_profile.csv
│   ├── cleaning_log.csv
│   ├── validation_report.csv
│   └── before_after_summary.csv
├── .gitignore
├── README.md
└── requirements.txt
```

## Cleaning methodology

### Duplicate handling

- Exact duplicates across all 8 raw columns are detected (`5,268` duplicate copies spanning `4,879` duplicate groups and `10,147` participating rows) and removed with `keep="first"`, leaving `536,641` rows.
- Legitimate repeated patterns—such as multiple line items within an invoice (`20,053` multi-line invoices) and repeat customer-SKU purchases (`66,082` pairs)—are preserved.

### Missing-value decisions

- **`Description` (`1,454` raw / `1,454` retained missing):** **Preserved** (`<NA>`). Every missing-description row has `UnitPrice = 0` and missing `CustomerID`; `174` associated `StockCode`s map to multiple distinct descriptions elsewhere and `112` never appear with text, so imputation would fabricate product labels and deletion would drop inventory records.
- **`CustomerID` (`135,080` raw / `135,037` retained missing):** **Preserved** (`<NA>`). Zero invoices contain mixed `CustomerID` presence for intra-invoice backfill, and deleting `24.93%` of transactions would severely distort order counts. The `43` missing `CustomerID` reduction occurred strictly because those `43` missing cells were part of exact duplicate rows removed by `DUP-001`.

### Format standardization

- **Column headers (`SCHEMA-001`):** Normalized the `8` mixed-case headers (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`) to `snake_case`.
- **Whitespace (`TEXT-001`, `TEXT-002`):** Stripped leading/trailing whitespace on `description` (`112,371` retained rows changed) and collapsed consecutive internal spaces (`\s+` -> `' '`, `19,800` retained post-strip rows changed; `5,019` overlap -> `127,152` net unique `description` cells changed), eliminating `20` whitespace-only duplicate product strings (`4,224` -> `4,204` distinct values including `<NA>`) with `0` new duplicate-row collisions.
- **Identifier capitalization (`CASE-001`):** Verified all `112` mixed-case `StockCode` pairs (e.g., `85123a` -> `85123A`, `m` -> `M`) refer to identical products and standardized those `1,943` rows to uppercase (`4,070` -> `3,958` distinct codes). Preserved the `5` consistently lowercase `gift_0001_*` voucher codes (`34` rows) because they have no uppercase counterpart.
- **Dates (`TYPE-002`):** Verified 100% match against `M/D/YYYY H:MM` (`month` in `1..12`, `day` in `1..31`), parsed strictly with `%m/%d/%Y %H:%M`, stored as `datetime64[us]`, and serialized unambiguously as `YYYY-MM-DD HH:MM:SS`.
- **Numeric formats & storage types (`TYPE-001`, `TYPE-003`):** Cast `invoice_no`, `stock_code`, `description`, and `country` to pandas nullable `string`; verified non-null `customer_id` values are exact integers and cast to nullable `Int64` (removing `.0` decimal formatting); kept `quantity` as `int64` and `unit_price` as `float64`.
- **Units, currency, and preserved domain anomalies:** Documented `UnitPrice` in **Pound Sterling (£)** per item and `Quantity` as item count per line; preserved `description` mixed casing (avoiding corruption of units like `125g`, `40x40cm`), all `38` `country` labels (including `Unspecified`, `EIRE`, `RSA`, `USA`, `European Community`, `Channel Islands`), `C`-prefixed cancellations, `A`-prefixed bad-debt adjustments (`A563185`..`A563187`), negative quantities (`10,587` retained), zero/sub-penny prices (`2,510` / `4` retained), and `?`/`??`/`???` zero-price warehouse placeholders (`55` retained).

## Validation

Programmatic checks in [notebooks/data_cleaning_validation.ipynb](notebooks/data_cleaning_validation.ipynb) verify all structural, schema, type, date, numeric-finiteness, text/SKU standardization, missingness, empty-string/placeholder accounting, row reconciliation, CSV round-trip (`data/cleaned/retail_orders_clean.csv` reloaded and compared cell-by-cell), cleaning-log reconciliation, profile completeness, and raw SHA-256 integrity constraints.

Two negative `UnitPrice` rows (`A563186`, `A563187`, `Adjust bad debt`, `-11062.06` GBP) remain visibly flagged as **`REVIEW`** in `reports/validation_report.csv` and `reports/cleaning_log.csv` rather than being marked `PASS` or altered without an accounting policy.

## Actual results

| Measure | Result |
|---|---:|
| Raw rows / columns | `541,909` / `8` |
| Cleaned rows / columns | `536,641` / `8` |
| Exact duplicate rows detected & removed | `5,268` (across `4,879` groups) |
| Missing cells before / after cleaning | `136,534` / `136,491` (`43` removed only via duplicate deletion) |
| Missing values imputed | `0` |
| Column labels normalized | `8` |
| `description` boundary trims (`TEXT-001`) | `112,371` |
| `description` internal-space collapses (`TEXT-002`) | `19,800` (`127,152` net unique `description` cells changed) |
| Confirmed `stock_code` case standardizations (`CASE-001`) | `1,943` (across `112` SKU pairs) |
| Total net distinct content cells changed | `129,095` |
| Non-missing cells converted to target dtypes | `3,083,355` |
| Validation checks | `14 PASSED`, `1 REVIEW`, `0 FAILED` |
| Cleaning log entries | `16` |
| Initial profile records | `38,724` |

## How to reproduce the project

Using Python `3.10+` from the repository root (on Windows PowerShell, use `py` if `python` is not mapped on `PATH`):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute --inplace notebooks/data_cleaning_validation.ipynb
```

Executing the notebook regenerates `data/cleaned/retail_orders_clean.csv` and all four CSV reports in `reports/` while leaving `data/raw/retail_orders_raw.csv` untouched.
