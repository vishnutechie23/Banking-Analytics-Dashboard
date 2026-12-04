# Banking Analytics Dashboard – Documentation

## 1. Dataset & Project Workflow

### Dataset Overview
- **Dataset:** Indian Banking Transactions
- **Original Records:** 550,000
- **Final Records:** 549,705
- **Columns:** 20
- **Analysis Period:** January 2019 – December 2023
- **Format:** CSV

### Project Workflow

1. **Dataset Download:** Downloaded the Indian Banking Transactions dataset.
2. **Python Profiling:** Used Python and Pandas to inspect data structure, data types, missing values, duplicates, and data distributions.
3. **Data Cleaning:** Removed 295 records dated 1 January 2024 and performed data validation.
4. **Cleaned Dataset:** Saved the processed dataset as `indian_banking_transactions_cleaned.csv`.
5. **BI Integration:** Imported the same cleaned dataset into Tableau and Power BI.
6. **Dashboard Development:** Created three interactive dashboard pages in both tools.

**Tools Used:** Python, Pandas, Jupyter Notebook, Tableau, Power BI.

---

## 2. Power BI Dashboard

Developed three interactive dashboard pages using Power BI. Used DAX measures/Filters as required for KPI calculations and analysis.

### Page 1 – Banking Transaction Overview

**Objective:** Monitor overall banking transaction performance.

**KPIs:**
- Total Transactions
- Total Transaction Amount
- Average Transaction Amount
- Total Customers
- Successful Transactions
- Failed Transactions
- Pending Transactions
- Fraud Transactions

**Visualizations:**
- Monthly Transaction Trend
- Transaction Type Distribution
- Transaction Status Distribution
- Transaction Channel Distribution

### Page 2 – Customer & Payment Behaviour

**Objective:** Understand customer activity, account preferences, and payment behaviour.

**KPIs:**
- Active Customers
- Average Transactions per Customer
- Average Account Balance
- Loan Customers %

**Visualizations:**
- Account Type Distribution
- Customer Adoption by Payment Method
- Merchant Category Analysis
- State-wise Customer Distribution
- Customer Credit Score Distribution

### Page 3 – Transaction Risk & Fraud Analysis

**Objective:** Analyse fraudulent transactions and identify potential risk patterns.

**KPIs:**
- Fraud Transactions
- Fraud Rate
- Average Credit Score
- Average EMI Amount

**Visualizations:**
- Monthly Fraud Trend
- Fraud by Transaction Type
- Fraud by Payment Channel
- Fraud Rate by Credit Score Band
- Customer Distribution by Loan Type
- Credit Score vs Loan Exposure

### Filters & Interactivity

Used four common slicers across all three dashboard pages:

1. **Transaction Date** – Filter transactions by date range.
2. **State** – Analyse data for selected states.
3. **Account Type** – Filter by customer account category.
4. **Transaction Type** – Analyse specific transaction types.

**Slicer Synchronization:**
- Synchronized all four slicers across the three Power BI pages using Sync Slicers.
- Selections remain consistent while navigating between pages.
- Enables interactive, cross-page analysis.

---

## 3. Tableau Dashboard

Recreated the same three dashboard pages in Tableau using the same cleaned dataset to provide equivalent analysis across both BI tools.

### Page 1 – Banking Transaction Overview
- Total transaction performance and customer activity
- Monthly transaction trends
- Transaction type and status distribution
- Banking channel analysis

### Page 2 – Customer & Payment Behaviour
- Customer activity and account type analysis
- Payment method preferences
- Merchant category analysis
- State-wise customer distribution
- Credit score distribution

### Page 3 – Transaction Risk & Fraud Analysis
- Fraud transaction trends
- Fraud analysis by transaction type and channel
- Fraud rate by credit score band
- Loan type distribution
- Credit score and loan exposure analysis

### Filters & Interactivity

Used four common filters across all three dashboard pages:

1. **Transaction Date** – Filter transactions by date range.
2. **State** – Analyse selected states.
3. **Account Type** – Filter customer account categories.
4. **Transaction Type** – Analyse specific transaction types.

**Filter Synchronization:**
- Applied common filters across all three dashboard pages.
- Used Tableau filter actions/settings to maintain consistent filtering across views.
- Enabled interactive analysis across different dashboard pages.


**Tableau Features Used:**
- Calculated Fields
- Filters and Interactive Slicers
- Dashboard Actions
- Tooltips
- Formatting and Visual Customization

## Project Outcome

Developed three-page interactive banking analytics dashboards in both Power BI and Tableau using a common cleaned dataset. The dashboards provide insights into transaction performance, customer behaviour, payment preferences, loan exposure, and fraud risk.    