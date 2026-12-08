# 🧮 DAX Measures

All measures are stored in two measure tables, `_Measures` and `_Measures 2`. Amounts are shown in **₹ crore (Cr)**, where 1 Cr = 10,000,000.

## Deposits and targets (`_Measures`)

| Measure | DAX |
|---|---|
| Total Deposits (Cr) | `DIVIDE(CALCULATE(SUM(FactTransactions[Amount]), FactTransactions[TransactionType] = "Deposit"), 10^7)` |
| Deposit Target (Cr) | `DIVIDE(SUM(BranchDepositTargets[DepositTarget]), 10^7)` |
| Achievement % | `DIVIDE([Total Deposits (Cr)], [Deposit Target (Cr)])` |
| Variance (Cr) | `[Total Deposits (Cr)] - [Deposit Target (Cr)]` |
| PY Deposits (Cr) | `CALCULATE([Total Deposits (Cr)], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| YoY Growth % | `DIVIDE([Total Deposits (Cr)] - [PY Deposits (Cr)], [PY Deposits (Cr)])` |

## Loans (`_Measures` and `_Measures 2`)

| Measure | DAX |
|---|---|
| Total Loan Book (Cr) | `DIVIDE(SUM(FactLoanRepayments[OutstandingBalance]), 10^7)` |
| EMI Collection (Cr) | `DIVIDE(SUM(FactLoanRepayments[EMIAmount]), 10^7)` |
| Active Loans | `DISTINCTCOUNT(FactLoanRepayments[AccountID])` |
| Avg EMI per Loan | `DIVIDE ( [EMI Collection (Cr)], [Active Loans] )` |
| PY Loan Book | `CALCULATE ( [Total Loan Book (Cr)], SAMEPERIODLASTYEAR ( DimDate[Date] ) )` |
| Loan Book Growth % | `DIVIDE ( [Total Loan Book (Cr)] - [PY Loan Book], [PY Loan Book] )` |
| PY EMI Collection | `CALCULATE ( [EMI Collection (Cr)], SAMEPERIODLASTYEAR ( DimDate[Date] ) )` |
| EMI Growth % | `DIVIDE ( [EMI Collection (Cr)] - [PY EMI Collection], [PY EMI Collection] )` |
| PY Active Loans | `CALCULATE ( [Active Loans], SAMEPERIODLASTYEAR ( DimDate[Date] ) )` |
| Active Loans Growth % | `DIVIDE ( [Active Loans] - [PY Active Loans], [PY Active Loans] )` |

## Branches and transactions (`_Measures`)

| Measure | DAX |
|---|---|
| Total Branches | `DISTINCTCOUNT(DimBranch[BranchID])` |
| Total Transactions | `COUNTROWS(FactTransactions)` |
| Avg Txn per Branch | `DIVIDE(SUM(FactTransactions[Amount]), [Total Branches])` |
| Branch Rank | `RANKX(ALL(DimBranch[BranchName]), [Achievement %])` |

## Techniques used
- **Time intelligence:** `SAMEPERIODLASTYEAR` for year-over-year comparisons
- **Safe division:** `DIVIDE` instead of `/` to avoid divide-by-zero errors
- **Filter context:** `CALCULATE` with a filter on `TransactionType`
- **Ranking:** `RANKX` over `ALL(DimBranch[BranchName])`
