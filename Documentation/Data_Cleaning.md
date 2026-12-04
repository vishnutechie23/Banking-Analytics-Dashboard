# Data Cleaning & Preparation

## 1. Project Overview

This document describes the data profiling, cleaning, and validation process performed on the Indian Banking Transactions dataset before using it in Tableau and Power BI.

**Objective:** Prepare a reliable and consistent dataset for banking transaction analysis, customer behaviour analysis, and fraud detection.

## 2. Dataset Source

- **Dataset:** Indian Banking Transactions
- **Original File:** `indian_banking_transactions.csv`
- **Original Location:** `data/raw/`
- **Original Records:** 550,000
- **Total Columns:** 20
- **File Format:** CSV

## 3. Data Profiling

Initial data profiling was performed using Python and Pandas to understand the dataset structure and identify potential data quality issues.

The following checks were performed:

- Dataset dimensions and column names
- Data types of columns
- Missing values
- Duplicate records
- Unique transaction IDs
- Date range validation
- Numeric value distributions
- Categorical value distributions
- Fraud record distribution

### Key Profiling Findings

| Check | Result |
|---|---|
| Original Records | 550,000 |
| Total Columns | 20 |
| Duplicate Rows | 0 |
| Unique Transaction IDs | 550,000 |
| Original Date Range | 2019-01-01 to 2024-01-01 |
| Missing Values | Mainly in `loan_type` |

## 4. Data Cleaning Steps

### 4.1 Date Validation

- Reviewed the transaction date column.
- Identified 295 records dated `2024-01-01`.
- Removed these records to maintain a consistent analysis period ending on 31 December 2023.
- Validated the date range after cleaning.

### 4.2 Missing Value Analysis

- Identified missing values in the `loan_type` column.
- Most missing values were associated with customers who did not have loans.
- Retained these missing values rather than assigning misleading loan categories.
- Preserved the original business meaning of the data.

### 4.3 Duplicate Validation

- Checked for duplicate records across the dataset.
- No duplicate rows were identified.
- Verified that `transaction_id` was unique across all original records.

### 4.4 Numeric Data Validation

Reviewed important numerical columns, including:

- `transaction_amount`
- `account_balance`
- `credit_score`
- `emi_amount`
- `transaction_hour`

Checked minimum and maximum values and reviewed the distributions for potential anomalies.

### 4.5 Categorical Data Validation

Reviewed categorical fields to understand their available values and maintain consistency.

Important fields included:

- `account_type`
- `transaction_type`
- `transaction_direction`
- `merchant_category`
- `state`
- `transaction_status`
- `channel`
- `kyc_status`
- `has_loan`
- `is_fraud`

## 5. Final Validation

After cleaning, the dataset was validated again to confirm the final record count, date range, and data structure.

| Validation | Final Result |
|---|---:|
| Total Records | 549,705 |
| Total Columns | 20 |
| Duplicate Rows | 0 |
| Unique Transaction IDs | 549,705 |
| Minimum Transaction Date | 2019-01-01 |
| Maximum Transaction Date | 2023-12-31 |

## 6. Final Dataset

The cleaned dataset was saved in CSV format for use in both Tableau and Power BI.

**Output File:** `indian_banking_transactions_cleaned.csv`

**Output Location:** `data/processed/`

**Final Dimensions:** 549,705 rows × 20 columns

## 7. Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- CSV

## 8. Outcome

The data cleaning process produced a validated dataset with a consistent analysis period, no duplicate records, and reviewed missing values.

The same cleaned dataset was used for developing the Banking Analytics dashboards in Tableau and Power BI.