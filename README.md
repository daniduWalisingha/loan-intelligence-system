# Loan Intelligence

Production-style ML project for **credit-risk assessment** and a future **loan-affordability recommendation** layer.

## Current status

- Raw dataset frozen under `data/raw/`.
- Data audit implemented in `notebooks/01_data_audit.ipynb`.
- Reproducible risk-data cleaning implemented in `notebooks/02_data_cleaning.ipynb` and shared code under `src/data/`.
- Classification target semantics are **not yet treated as loan approval**. Current evidence indicates it may represent default/credit risk.
- `max_allowed_loan` is **blocked as a regression target** until its origin/formula is verified. It contains invalid negative values and is structurally tied to the classification target.

## Data flow

01 DATA AUDIT
│
│ reads
▼
raw/loan_approval_data.csv
│
▼
Find problems
│
▼
02 DATA CLEANING
│
│ reads RAW
│
▼
Clean + validate
│
▼
interim/loan_data_cleaned.csv
│
├─────────────────────┐
▼                     ▼
03 EDA            04 FEATURE ANALYSIS
│                     │
│                     ▼
│              Define safe features
│                     │
└──────────┬──────────┘
           ▼
     DATA SPLITTING
           │
    ┌──────┼──────┐
    ▼      ▼      ▼
 Train    Val    Test
    │
    ▼
05 RISK MODELLING
    │
    ▼
06 RISK EVALUATION