<div align="center">

# 🏦 HDFC Bank Banking Performance Dashboard

### An interactive Power BI report that turns 500,000+ banking transactions and 150,000 loan repayments into clear insights on deposits, loans and branch performance.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-7C09DA?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-2E86C1?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**[🎥 Watch the Video Walkthrough](#-video-walkthrough)** · **[📊 View Insights](docs/INSIGHTS.md)** · **[📚 Data Dictionary](docs/DATA_DICTIONARY.md)** · **[🧮 DAX Measures](docs/DAX_MEASURES.md)**

⭐ *If you find this project useful, please give it a star. It really helps!*

</div>

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dashboard Preview](#️-dashboard-preview)
- [Video Walkthrough](#-video-walkthrough)
- [Business Questions Answered](#-business-questions-answered)
- [Key Insights](#-key-insights)
- [Dataset](#-dataset)
- [Data Model](#-data-model)
- [Dashboard Features](#-dashboard-features)
- [Tools & Skills](#️-tools--skills)
- [Repository Structure](#️-repository-structure)
- [How to Run](#-how-to-run)
- [Recommendations](#-recommendations)
- [Author](#-author)

---

## 🎯 Project Overview

This project analyses a bank with **500 branches across 8 cities, 5 zones and 5 regions**, offering **10 products** (3 deposit accounts, a fixed deposit, 5 loan types and a credit card).

It delivers a **3-page interactive Power BI dashboard** that lets bank managers:

- compare **deposits against monthly branch targets**,
- monitor the **loan portfolio** (loan book, EMI collections, active loans), and
- rank **branches** by transactions, deposits and target achievement.

Every page can be filtered by **Financial Year, Quarter, Month, Zone, Region, Branch and Product**.

## 🖼️ Dashboard Preview

> 📸 Add your dashboard screenshots to the `images/` folder and they will appear below.

| Deposits vs Targets | Loan Portfolio | Branch Performance |
|---|---|---|
| ![Deposits vs Targets](images/deposits_vs_targets.png) | ![Loan Portfolio](images/loan_portfolio.png) | ![Branch Performance](images/branch_performance.png) |

## 🎥 Video Walkthrough

> 🎬 Replace `PASTE_YOUR_VIDEO_LINK_HERE` with your Google Drive or YouTube link.

**▶️ [Click here to watch the full project walkthrough](https://drive.google.com/file/d/1IwgV-JB-g_EDCYa-atc1JxhQSftFkILD/view?usp=drive_link)**

## ❓ Business Questions Answered

1. How do **total deposits** compare with **branch deposit targets**, and how does that change year over year?
2. Which **products, cities and regions** attract the most deposits?
3. How large is the **loan book**, how much **EMI** is being collected, and which loan products and regions drive it?
4. Which **branches** perform best on target achievement, transactions and deposits?
5. How are **transactions** spread across channels (UPI, NEFT, RTGS, ATM, EMI, Deposit, Withdrawal)?

## 💡 Key Insights

| Metric | Value |
|---|---|
| 💰 Total Deposits | **₹1,777.43 Cr** |
| 🎯 Deposit Target | **₹49,321.03 Cr** |
| 📊 Target Achievement | **3.6%** |
| 🏦 Total Loan Book | **₹37,566.79 Cr** |
| 💳 EMI Collected | **₹382.67 Cr** |
| 📄 Active Loans | **77,775** |
| 🧾 Transactions | **500,000** |
| 🏢 Branches | **500** |

- **Deposits are flat:** yearly deposits moved from **₹587.1 Cr (2023)** to **₹599.1 Cr (2024)** (+2.0%) and then **₹591.3 Cr (2025)** (-1.3%).
- **Targets are far above actual deposits:** the 3-year target is about **28x** actual deposits, so no branch reaches 100% (the best, Branch 429, reaches 5.6%). This needs a review of how targets are set.
- **Top deposit cities:** Hyderabad (₹241.0 Cr), Pune (₹240.2 Cr) and Delhi (₹236.7 Cr). **Mumbai** is lowest (₹179.5 Cr) but also has the fewest branches (51).
- **Top region:** North leads on both deposits (₹414.9 Cr) and loan book (₹8,754 Cr). East is lowest on both.
- **Loan book is evenly spread:** Business, Vehicle, Education, Home and Personal loans each hold roughly **20%** of the book.
- **Transactions are evenly split** across all 7 transaction types, about 14% each.

👉 Full analysis in [docs/INSIGHTS.md](docs/INSIGHTS.md)

## 📂 Dataset

- **Folder:** [`data/`](data/) (7 CSV files, star schema)
- **Period:** January 2023 to December 2025
- **Size:** 500,000 transactions · 150,000 loan repayments · 100,000 accounts · 500 branches · 18,000 monthly branch targets
- **Note:** this is a sample banking dataset created for a practical assignment, not real HDFC Bank data.

| File | Type | Rows |
|---|---|---|
| `FactTransactions.csv` | Fact | 500,000 |
| `FactLoanRepayments.csv` | Fact | 150,000 |
| `BranchDepositTargets.csv` | Fact (targets) | 18,000 |
| `DimAccount.csv` | Dimension | 100,000 |
| `DimBranch.csv` | Dimension | 500 |
| `DimProduct.csv` | Dimension | 10 |
| `DimDate.csv` | Dimension | 1,096 |

See the full [Data Dictionary](docs/DATA_DICTIONARY.md).

## 🧩 Data Model

A **star schema** with three fact tables sharing the `DimBranch`, `DimProduct` and `DimDate` dimensions.

```
                    DimDate
                       │ DateKey
        ┌──────────────┴──────────────┐
FactTransactions               FactLoanRepayments
        │                              │
        ├──── BranchID ──► DimBranch ◄─┤──── BranchID ◄── BranchDepositTargets
        │                       ▲
        └─ ProductCode ─► DimProduct ◄─ DimAccount (BranchID, ProductCode)
```

20 DAX measures live in two measure tables, `_Measures` and `_Measures 2`. See [DAX Measures](docs/DAX_MEASURES.md).

## ✨ Dashboard Features

**Page 1: Deposits vs Targets**
- **KPI cards:** Total Deposits, Deposit Target, Achievement %, YoY Growth %
- **Deposits vs Target by month:** clustered column chart
- **Deposit trend:** line chart by year and quarter
- **Deposits by product:** donut chart
- **Deposits by city:** map
- **Branch table:** achievement %, target, deposits, variance, YoY growth

**Page 2: Loan Portfolio**
- **KPI cards:** Total Loan Book, EMI Collection, Active Loans, Avg EMI per Loan
- **Loan book by product:** bar chart and treemap
- **Loan book by region:** donut chart
- **EMI collection trend:** line chart
- **Loan book by city:** map
- **Branch table:** active loans, EMI collection, loan book

**Page 3: Branch Performance**
- **KPI cards:** Total Branches, Total Transactions, Avg Transaction per Branch, Top Branch by Achievement %
- **Transactions by type:** donut chart
- **Daily transaction trend:** line chart
- **Deposits vs Loan Book by branch:** clustered column chart
- **Deposits by branch:** bar chart and map
- **Ranking table:** branch rank, achievement %, deposits, loan book, transactions

**Across all pages**
- **Slicers:** Financial Year, Quarter, Month, Zone, Region, Branch, Product
- **Left navigation bar** with icon buttons to switch pages
- **Custom theme** with icons (1920 × 1080, fit-to-page)

## 🛠️ Tools & Skills

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modelling, visuals, interactivity |
| **DAX** | Measures: YoY growth, achievement %, ranking |
| **Power Query** | Loading and typing the CSV sources |
| **CSV** | Source data |

**Skills demonstrated:** data modelling (star schema) · time intelligence · KPI design · dashboard storytelling · banking analytics

## 🗂️ Repository Structure

```
hdfc-bank-power-bi-dashboard/
├── dashboard/
│   └── HDFC_Bank_Banking_Dashboard.pbix
├── data/
│   ├── BranchDepositTargets.csv
│   ├── DimAccount.csv
│   ├── DimBranch.csv
│   ├── DimDate.csv
│   ├── DimProduct.csv
│   ├── FactLoanRepayments.csv
│   └── FactTransactions.csv
├── docs/
│   ├── DATA_DICTIONARY.md
│   ├── DAX_MEASURES.md
│   └── INSIGHTS.md
├── images/
│   └── deposits_vs_targets.png
│   └── loan_portfolio.png
│   └── branch_performance.png
├── LICENSE
├── .gitignore
└── README.md
```

## 🚀 How to Run

1. **Download** or clone this repository
   ```bash
   git clone https://github.com/Yaksh-Codes/hdfc-bank-power-bi-dashboard.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows)
3. Open `dashboard/HDFC_Bank_Banking_Dashboard.pbix`
4. The report was built with files on a local drive, so Power BI may ask for the data. Go to **Home → Transform data → Data source settings**, click **Change Source…** for each of the 7 files, and point it to the matching file in the `data/` folder
5. Click **Refresh** and start exploring!

> 💡 The report already contains the imported data, so you can explore it without any refresh. Step 4 is only needed if you want to refresh.

## ✅ Recommendations

1. **Re-check the deposit targets.** Achievement is only 3.6% and no branch passes 6%, so either the targets are set far too high or the deposit definition does not match how targets were built.
2. **Look into the flat growth.** Deposits grew 2.0% in 2024 and fell 1.3% in 2025, so deposit-mobilisation campaigns for the weaker regions (East, Central) are worth testing.
3. **Learn from top branches** such as Branch 429, 163 and 420, and support the lowest ones (Branch 364, 197, 448).
4. **Grow the Mumbai network.** Mumbai has the fewest branches (51) and the lowest deposits and loan book.
5. **Diversify the loan book carefully.** It is split evenly across five loan products, so monitor repayment quality in each before shifting focus.

## 👤 Author

**Yaksh Patel**
🔗 [LinkedIn](https://www.linkedin.com/in/Yaksh19) 
💻 [GitHub](https://github.com/Yaksh-Codes) 
📧 patelyaksh190@gmail.com

---

<div align="center">

### ⭐ Found this helpful? Give it a star and share it! ⭐

</div>
