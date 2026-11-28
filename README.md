# 💰 Finance Analytics Dashboard

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi)
![DAX](https://img.shields.io/badge/DAX-000000?style=for-the-badge&logo=powerbi)

---

## Business Question

A finance team keeps its data in five separate Excel files: payables, receivables, budget, expense claims and the general ledger.
I wanted to answer three questions in one place:

- **Is the company's cash position healthy?**
- **Does it collect money faster than it pays?**
- **Is spending in line with the budget?**

I built a layered data warehouse in SQL Server (staging → silver → star schema) and a Power BI dashboard on top of it.

---

## Key Findings

| Finding | Numbers |
|---|---|
| Cash position is positive | Receivables $2.28M vs payables $1.35M → net **$931K** |
| The company collects slower than it pays | DSO **45 days** vs DPO **30 days** → about a 15-day cash gap |
| All receivables come from one customer | 900 invoices, **1 customer** → high concentration risk |
| Spending is close to budget | Budget variance **1.46%** for the full period |
| No single expense category dominates | Each of the 5 categories is between 19% and 21% of expenses |
| The general ledger does not balance | Credit is higher than debit in every month (see Data Quality below) |

---

## Recommendations

1. **Shorten collection time.** Moving DSO from 45 to 30 days would close the cash gap.
2. **Reduce customer risk.** If the only customer pays late or leaves, the $2.28M in receivables is at risk.
3. **Check the ledger before closing the books.** Debit and credit should be equal in a double-entry system.

---

## Dashboard

![Finance Analytics Dashboard](images/financeanalytics.png)

Filtered by fiscal year, quarter and department:

![Dashboard filtered 1](images/financefilter1.png)
![Dashboard filtered 2](images/financefilter2.png)

---

## Data

Source: [excelx.com – Finance & Accounting practice data](https://excelx.com/practice-data/finance-accounting/)

| File | Rows |
|---|---|
| Accounts Payable | 800 |
| Accounts Receivable | 900 |
| Expense Claims | 1,000 |
| General Ledger | 2,000 |
| Budget & Forecast | 48 |

The data is synthetic (practice data). It is not from a real company.

---

## Data Quality

Before building anything, I profiled all five tables:
row counts, NULLs, duplicates, date ranges and outliers (mean ± 3 standard deviations).
Everything was clean except one problem.

**General Ledger imbalance:** total debit and total credit are not equal.
I did not change the source data to hide this. I logged it in a table called `silver.DataQualityLog`
and showed it in the "Monthly Debit vs Credit" chart.

I also checked one thing that *looked* like an error but was not:
some budget lines have a negative variance. Variance is Actual − Budget, so a negative value just means
the department spent less than planned. I did not log it as a problem.

---

## Design Decisions

Some choices I made during the project, and why:

- **Currency conversion.** The files use 5 currencies (USD, EUR, GBP, CAD, AUD).
  I converted everything to USD with a fixed rate table. I also kept the original amount and the rate used,
  so every number can be checked. In a real company I would use daily exchange rates.
- **Budget is quarterly, the calendar is daily.** Budget rows only have a year and a quarter.
  I linked each row to the first day of its quarter, for example Q2 2024 → 1 April 2024.
- **One status table for three processes.** AP, AR and expense claims all have a "status" column,
  and some values are the same (for example "Paid"). So `DimPaymentStatus` uses *process + status* as the key.
- **No data lost between layers.** After each step I compared row counts between staging and silver.
  They match in all five tables (`sql/06_validation_queries.sql`).

---

## How It Works

```
5 Excel files
      │
      ▼
Staging (stg)          raw data, no changes
      │
      ▼
Silver                 clean types, USD conversion, data quality log
      │
      ▼
Data Warehouse (dw)    star schema: 10 dimensions + 5 fact tables
      │
      ▼
Power BI Dashboard     10 DAX measures, filters by year, quarter, department
```

**Fact tables:** FactAccountsPayable, FactAccountsReceivable, FactExpenseClaims, FactBudgetForecast, FactGeneralLedger

**Dimensions:** DimDate, DimCurrency, DimVendor, DimCustomer, DimEmployee, DimDepartment, DimAccount, DimExpenseCategory, DimCostCenter, DimPaymentStatus

DimDate is used for several dates (invoice date, due date, paid date).
In Power BI only one relationship is active, and I use `USERELATIONSHIP` in DAX for the others.

**KPIs:** Net Cash Position, Total AR Balance, Total AP Balance, DSO (Days Sales Outstanding), DPO (Days Payable Outstanding), Budget Variance %, YTD Actual vs Budget, Average Approval Time, Expenses by Category, Total Debit vs Credit

---

## How to Run

**You need:** SQL Server, SSMS, Power BI Desktop

1. Download the five Excel files from the data source link above.
2. Run `sql/01_create_staging_tables.sql`, then load the Excel files into the staging tables (SSMS Import Wizard).
3. Run the other SQL scripts in order:

```
02_data_quality_checks.sql
03_create_silver_tables.sql
04_create_dimensions.sql
05_create_fact_tables.sql
06_validation_queries.sql
```

4. Open `powerbi/FinanceAnalytics.pbix`, change the SQL Server connection to your server and refresh.

---

## Folder Structure

```text
finance-analytics-dashboard/
├── images/     dashboard screenshots
├── powerbi/    FinanceAnalytics.pbix
├── sql/        6 SQL scripts, run in number order
└── README.md
```

---

## Author

**Maxim Fidanov Irinov**
