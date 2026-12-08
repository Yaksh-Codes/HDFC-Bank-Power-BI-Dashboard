# 📚 Data Dictionary

The dataset is a star schema with **3 fact tables** and **4 dimension tables**. All files are in the [`data/`](../data) folder. The period covered is **1 Jan 2023 to 31 Dec 2025**.

> This is a sample banking dataset created for a practical assignment. It is not real HDFC Bank data.

## Fact tables

### `FactTransactions.csv` (500,000 rows)
| Column | Type | Description |
|---|---|---|
| TransactionID | Text | Unique transaction ID (e.g. `TXN00000086`) |
| DateKey | Whole number | Date as `YYYYMMDD`, links to `DimDate` |
| AccountID | Text | Account that made the transaction, links to `DimAccount` |
| BranchID | Text | Branch, links to `DimBranch` |
| ProductCode | Text | Product, links to `DimProduct` |
| TransactionType | Text | `Deposit`, `Withdrawal`, `UPI`, `NEFT`, `RTGS`, `ATM` or `EMI` |
| Amount | Whole number | Transaction amount in ₹ |

### `FactLoanRepayments.csv` (150,000 rows)
| Column | Type | Description |
|---|---|---|
| RepaymentID | Text | Unique repayment ID |
| DateKey | Whole number | Repayment date as `YYYYMMDD`, links to `DimDate` |
| AccountID | Text | Loan account, links to `DimAccount` |
| BranchID | Text | Branch, links to `DimBranch` |
| ProductCode | Text | Loan product: `HL001`, `PL001`, `VL001`, `EL001` or `BL001` |
| EMIAmount | Whole number | EMI paid in ₹ |
| OutstandingBalance | Whole number | Balance remaining on the loan in ₹ |

### `BranchDepositTargets.csv` (18,000 rows)
One row per branch per month (500 branches × 36 months).

| Column | Type | Description |
|---|---|---|
| BranchID | Text | Branch, links to `DimBranch` |
| Year | Whole number | Target year (2023 to 2025) |
| Month | Whole number | Target month (1 to 12) |
| DepositTarget | Whole number | Deposit target in ₹ |

> In the Power BI model a calculated `TargetDate` column is added to this table (used by the Quarter and Month slicers). It is not in the CSV.

## Dimension tables

### `DimBranch.csv` (500 rows)
| Column | Type | Description |
|---|---|---|
| BranchID | Text | Unique branch ID (`BR0001` to `BR0500`) |
| BranchName | Text | Branch name (e.g. `HDFC Branch 3`) |
| City | Text | One of 8 cities: Ahmedabad, Bengaluru, Chennai, Delhi, Hyderabad, Mumbai, Pune, Surat |
| Zone | Text | North, South, East, West or Central |
| Region | Text | North, South, East, West or Central |

### `DimProduct.csv` (10 rows)
| ProductCode | ProductName |
|---|---|
| SAV001 | Savings |
| CUR001 | Current |
| SAL001 | Salary |
| FD001 | Fixed Deposit |
| HL001 | Home Loan |
| PL001 | Personal Loan |
| VL001 | Vehicle Loan |
| EL001 | Education Loan |
| BL001 | Business Loan |
| CC001 | Credit Card |

### `DimAccount.csv` (100,000 rows)
| Column | Type | Description |
|---|---|---|
| AccountID | Text | Unique account ID (e.g. `ACC0000008`) |
| BranchID | Text | Home branch, links to `DimBranch` |
| ProductCode | Text | Product held, links to `DimProduct` |
| CustomerName | Text | Customer name |

### `DimDate.csv` (1,096 rows)
| Column | Type | Description |
|---|---|---|
| DateKey | Whole number | `YYYYMMDD` |
| Date | Date | Calendar date |
| Year | Whole number | Calendar year |
| Quarter | Text | `Q1` to `Q4` (calendar quarter) |
| Month | Whole number | Month number |
| MonthName | Text | Month name |

> The Power BI model also adds a calculated **Financial Year** column (e.g. `2024-25`), where the year starts in April.

## Relationships

| From (many) | To (one) | Status |
|---|---|---|
| FactTransactions[DateKey] | DimDate[DateKey] | Active |
| FactLoanRepayments[DateKey] | DimDate[DateKey] | Active |
| FactTransactions / FactLoanRepayments / DimAccount / BranchDepositTargets [BranchID] | DimBranch[BranchID] | Active |
| FactTransactions / FactLoanRepayments / DimAccount [ProductCode] | DimProduct[ProductCode] | Active |
| FactTransactions[AccountID] | DimAccount[AccountID] | Inactive |
| FactLoanRepayments[AccountID] | DimAccount[AccountID] | Inactive |

## Data quality checks

| Check | Result |
|---|---|
| Missing values | None in the fact tables |
| Duplicate TransactionID / RepaymentID | None |
| Branch IDs in facts not found in `DimBranch` | None |
| Account IDs in facts not found in `DimAccount` | None |
