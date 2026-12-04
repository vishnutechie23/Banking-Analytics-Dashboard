# Banking Analytics Dashboard – Tableau & Power BI

## Project Overview

An interactive Banking Analytics Dashboard project developed using **Tableau and Power BI** to analyse banking transactions, customer behaviour, payment trends, loan exposure, and fraudulent activities.

The project uses a common cleaned dataset across both BI tools to provide consistent business insights and demonstrate dashboard development skills.

## Business Objectives

- Monitor overall banking transaction performance.
- Understand customer behaviour and account preferences.
- Analyse payment methods and banking channels.
- Evaluate customer credit scores and loan exposure.
- Identify fraudulent transactions and potential risk patterns.

## Dataset Information

- **Dataset:** Indian Banking Transactions 2019–2024
- **Source:** [Kaggle – Indian Banking Transactions](https://www.kaggle.com/datasets/belbino/indian-banking-transactions-20192024)
- **Original Records:** 550,000
- **Final Records:** 549,705
- **Columns:** 20
- **Original Date Range:** 2019–2024
- **Analysis Period:** 2019–2023
- **Format:** CSV

The dataset contains banking transaction information covering customer activity, payment methods, account details, loans, and fraud indicators.

The dataset was profiled and cleaned using Python and Pandas before being imported into Tableau and Power BI.

Note: This dataset is used for banking analytics and educational portfolio purposes.

## Project Workflow

1. Downloaded the banking transactions dataset.
2. Performed data profiling using Python and Pandas.
3. Identified missing values, checked duplicates, and validated data.
4. Removed 295 records dated 1 January 2024 to maintain the selected analysis period.
5. Saved the cleaned dataset in CSV format.
6. Imported the same cleaned dataset into Tableau and Power BI.
7. Developed three interactive dashboard pages in both tools.

## Dashboard Pages

### Page 1 – Banking Transaction Overview

**Objective:** Monitor overall banking transaction performance.

- Total transaction volume and amount
- Average transaction amount
- Customer activity
- Transaction trends over time
- Transaction type, status, and channel distribution

### Page 2 – Customer & Payment Behaviour

**Objective:** Understand customer activity and payment preferences.

- Active customers
- Average transactions per customer
- Account type distribution
- Payment method analysis
- Merchant category analysis
- State-wise customer distribution
- Credit score distribution
- Loan customer percentage

### Page 3 – Transaction Risk & Fraud Analysis

**Objective:** Analyse fraudulent transactions and customer risk patterns.

- Fraud transaction count and fraud rate
- Monthly fraud trends
- Fraud by transaction type and payment channel
- Fraud rate by credit score band
- Customer distribution by loan type
- Credit score vs loan exposure

## Dashboard Screenshots

### Power BI

**Page 1 – Banking Transaction Overview**

![Power BI Page 1](Documentation/Screenshots/PowerBI/PowerBI_Pg_1_Banking_Transaction_Overview.png)

**Page 2 – Customer & Payment Behaviour**

![Power BI Page 2](Documentation/Screenshots/PowerBI/PowerBI_Pg_2_Customer_Payment_Behaviour.png)

**Page 3 – Transaction Risk & Fraud Analysis**

![Power BI Page 3](Documentation/Screenshots/PowerBI/PowerBI_Pg_3_Transaction_Risk_Fraud_Analysis.png)

### Tableau

**Page 1 – Banking Transaction Overview**

![Tableau Page 1](Documentation/Screenshots/Tableau/Tableau_Pg_1_Banking_Transaction_Overview.png)

**Page 2 – Customer & Payment Behaviour**

![Tableau Page 2](Documentation/Screenshots/Tableau/Tableau_Pg_2_Customer_Payment_Behaviour.png)

**Page 3 – Transaction Risk & Fraud Analysis**

![Tableau Page 3](Documentation/Screenshots/Tableau/Tableau_Pg_3_Transaction_Risk_Fraud_Analysis.png)

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data profiling and cleaning |
| Pandas | Data manipulation and validation |
| Jupyter Notebook | Data profiling workflow |
| Tableau | Interactive dashboard development |
| Power BI | Dashboard development and DAX measures |
| Git & GitHub | Version control and project management |

## Key Features

- Three-page interactive dashboards in both Tableau and Power BI.
- Common cleaned dataset for consistent analysis.
- Four filters: Transaction Date, State, Account Type, and Transaction Type.
- Power BI Sync Slicers across all three pages.
- Tableau calculated fields and Power BI DAX measures.
- Interactive visualizations, tooltips, and dashboard formatting.

## Repository Structure

```text
banking-analytics-dashboard-project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── Documentation/
│   ├── Screenshots/
│   │   ├── PowerBI/
│   │   └── Tableau/
│   ├── Data_Cleaning.md
│   └── Dashboard_Documentation.md
│
├── PowerBI/
│   └── PowerBI_Dashboard.pbix
│
├── Tableau/
│   └── Tableau_Dashboard.twbx
│
└── README.md
```

## Project Outcome

Successfully developed a three-page Banking Analytics Dashboard in both Tableau and Power BI using the same cleaned dataset.

The project demonstrates practical skills in data profiling, data cleaning, business analysis, interactive visualization, and dashboard development.

