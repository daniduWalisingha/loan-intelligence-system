# Loan Intelligence

Production-style ML project for **credit-risk assessment** and a future **loan-affordability recommendation** layer.

## Current status

- Raw dataset frozen under `data/raw/`.
- Data audit implemented in `notebooks/01_data_audit.ipynb`.
- Reproducible risk-data cleaning implemented in `notebooks/02_data_cleaning.ipynb` and shared code under `src/data/`.
- Classification target semantics are **not yet treated as loan approval**. Current evidence indicates it may represent default/credit risk.
- `max_allowed_loan` is **blocked as a regression target** until its origin/formula is verified. It contains invalid negative values and is structurally tied to the classification target.

## Data flow

```text
data/raw/loan_approval_data.csv
        |
        v
01_data_audit.ipynb
        |
        v
02_data_cleaning.ipynb
        |
        +--> data/interim/loan_data_cleaned.csv
        +--> data/interim/data_quality_flags.csv
        |
        v
03_eda.ipynb (next)
```

## Important ML engineering rules

1. Never edit the raw dataset manually.
2. Never fit encoders/scalers/resamplers before the train/validation/test split.
3. Resampling such as SMOTE may only be fitted to training data.
4. `loan_interest_rate` remains a leakage/timeline candidate until its availability at application time is confirmed.
5. `max_allowed_loan` must not be used as a production regression target until provenance is established.
6. Model probability is not automatically a calibrated real-world probability; calibration will be evaluated before displaying it to users.

## Run the first stages

From the project root:

```bash
jupyter notebook
```

Open `notebooks/01_data_audit.ipynb`, then `02_data_cleaning.ipynb`.
