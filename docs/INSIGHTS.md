# 📊 Detailed Insights

Analysis of the **HDFC Bank Banking Performance Dashboard**, using data from **Jan 2023 to Dec 2025**. All amounts are in ₹ crore (Cr) unless stated.

---

## 1. Headline numbers

| Metric | Value |
|---|---|
| Total Deposits | ₹1,777.43 Cr |
| Deposit Target (3 years) | ₹49,321.03 Cr |
| Variance | -₹47,543.60 Cr |
| Achievement | 3.6% |
| Total Loan Book | ₹37,566.79 Cr |
| EMI Collection | ₹382.67 Cr |
| Active Loans (distinct accounts) | 77,775 |
| Total Transactions | 500,000 |
| Branches | 500 |
| Avg Transaction Value per Branch | ₹25.02 Cr |

---

## 2. Deposits vs Targets

### Trend
| Year | Deposits (Cr) | YoY | Target (Cr) |
|---|---|---|---|
| 2023 | 587.06 | n/a | 16,463.77 |
| 2024 | 599.06 | +2.0% | 16,462.03 |
| 2025 | 591.32 | -1.3% | 16,395.23 |

- Deposits are **essentially flat** across three years, and every quarter sits in a narrow band of **₹143.7 Cr to ₹152.2 Cr**.
- The peak quarter was **Q1 2024 (₹152.17 Cr)** and the lowest was **Q1 2025 (₹143.74 Cr)**.
- Targets stay at about ₹16,400 Cr a year, so the gap does not close.

### Achievement
- Achievement is **3.6%** overall and almost identical in every region (3.54% to 3.63%) and zone.
- **No branch reaches 100%.** The best branches are **Branch 429 (5.6%)**, **Branch 163 (5.3%)** and **Branch 420 (5.2%)**. The lowest are **Branch 364 (2.5%)**, **Branch 197 (2.6%)** and **Branch 448 (2.6%)**.
- Because the gap is so large and so uniform, the problem looks like a **target-setting or definition issue**, not a branch-level performance issue.

### Where deposits come from
| Region | Deposits (Cr) | Share |
|---|---|---|
| North | 414.85 | 23.3% |
| South | 370.20 | 20.8% |
| West | 341.71 | 19.2% |
| Central | 340.46 | 19.2% |
| East | 310.21 | 17.5% |

| City | Deposits (Cr) | Branches |
|---|---|---|
| Hyderabad | 241.00 | 68 |
| Pune | 240.15 | 65 |
| Delhi | 236.66 | 68 |
| Bengaluru | 233.87 | 65 |
| Ahmedabad | 218.17 | 62 |
| Chennai | 216.15 | 61 |
| Surat | 211.91 | 60 |
| Mumbai | 179.51 | 51 |

- **Mumbai** is the weakest city mainly because it has the **fewest branches (51)**.
- **By product,** deposits are almost evenly split across all 10 products (₹173 Cr to ₹183 Cr each). Personal Loan, Current and Fixed Deposit lead narrowly.

---

## 3. Loan Portfolio

| Loan product | Loan Book (Cr) | EMI Collected (Cr) |
|---|---|---|
| Business Loan | 7,557.01 | 76.98 |
| Vehicle Loan | 7,538.14 | 76.82 |
| Education Loan | 7,499.02 | 76.19 |
| Home Loan | 7,498.74 | 76.64 |
| Personal Loan | 7,473.88 | 76.03 |

- The book is **evenly balanced** across the five loan types (about 20% each), so there is no concentration risk by product.
- By region, **North** has the largest loan book (₹8,754 Cr) and **East** the smallest (₹6,546 Cr). This mirrors the deposit ranking.
- By city, **Hyderabad (₹5,128 Cr)** and **Delhi (₹5,080 Cr)** lead, and **Mumbai (₹3,798 Cr)** is lowest.
- Yearly EMI collection is stable at about ₹127.5 Cr, and active loans grow very slightly (39,289 in 2023 to 39,391 in 2025).

---

## 4. Branch Performance and Transactions

- Transactions are split **evenly across all 7 types** (about 71,000 each): EMI, ATM, RTGS, NEFT, Withdrawal, UPI and Deposit. There is no dominant digital channel in this dataset.
- Top branches by deposits are **Branch 429 (₹4.99 Cr)**, **Branch 460 (₹4.83 Cr)** and **Branch 171 (₹4.79 Cr)**.
- Branch 429 is also the top branch by achievement, so it is a good benchmark branch.

---

## 5. Data and model notes

These are points worth knowing when reading the dashboard. They do not break the report, but they affect how some numbers should be read.

1. **Targets are not linked to the date table.** `BranchDepositTargets` connects only to `DimBranch`, so the **Financial Year** slicer (from `DimDate`) filters deposits but not targets. The Quarter and Month slicers use the target table's own `TargetDate`. Using both can give mismatched Achievement % values.
2. **Loan Book sums balances across repayments.** `OutstandingBalance` is added across all 150,000 repayment rows (about 1.9 repayments per loan), so a loan with several repayments is counted several times. A latest-balance-per-loan measure would give the true outstanding book.
3. **Avg EMI per Loan is a total, not a monthly EMI.** It divides all EMI collected over three years by the number of loans.
4. **Zone and Region are not nested.** Each branch has both a Zone and a Region, but they are independent (for example, Surat branches appear in several regions), so they should be treated as two separate filters.
5. **"Deposit" transactions are tagged to every product,** including loan products and credit cards, which is why deposits split evenly across all 10 products.
6. The distributions are very uniform (near-equal product, region and transaction-type splits), which is typical of simulated data, so patterns should be read as a **demonstration of the dashboard**, not as real banking conclusions.

---

## 6. Recommendations

1. **Review how deposit targets are set.** A 3.6% achievement across every branch points to a scale or definition mismatch, and it should be resolved before targets are used for performance reviews.
2. **Test deposit campaigns in East and Central,** the lowest-deposit regions.
3. **Use Branch 429, 163 and 420 as benchmarks,** and support Branch 364, 197 and 448.
4. **Expand or review the Mumbai network,** where branch count is lowest.
5. **Fix the model notes above** (link targets to `DimDate`, use latest balance per loan) to make the next version of the report more accurate.
