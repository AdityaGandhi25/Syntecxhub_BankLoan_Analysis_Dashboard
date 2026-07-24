# 🏦 Bank Loan Analysis Dashboard

[![Author](https://img.shields.io/badge/Author-Aditya_Gandhi-blue?style=for-the-badge)](https://github.com/AdityaGandhi25)
[![Program](https://img.shields.io/badge/Program-Syntecxhub_Internship-purple?style=for-the-badge)](#)
[![Track](https://img.shields.io/badge/Track-Data_Analysis-orange?style=for-the-badge)](#)
[![SQL Server](https://img.shields.io/badge/Tool-SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](#)
[![Power BI](https://img.shields.io/badge/Tool-Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](#)

---

## 📝 Project Overview

This repository contains the deliverables for a **Syntecxhub Data Analysis Internship** project in the **Finance / Lending domain**, built using **SQL Server** and **Power BI**.

The project analyzes a bank's loan portfolio to help stakeholders track lending performance, assess risk (good vs. bad loans), and monitor key lending KPIs on a month-over-month basis.

## 🎯 Objectives

- **🗄️ Data Preparation:** Create and populate the loan database in SQL Server, and clean the data for analysis.
- **🧮 KPI Development:** Write SQL queries to calculate core lending KPIs — Total Applications, Total Funded Amount, Total Amount Received, Average Interest Rate, and Average DTI.
- **⚖️ Risk Segmentation:** Classify loans into **Good Loan** vs. **Bad Loan** buckets to quantify portfolio risk.
- **📈 Trend Analysis:** Track monthly trends, regional (state-level) performance, loan term, purpose, and home-ownership breakdowns.
- **📊 Visualization:** Build a multi-page, interactive Power BI dashboard with MTD/MoM comparisons for stakeholders.

## 🛠️ Tools Used

- **SQL Server:** Database creation, data import, and KPI query development.
- **Power BI (Power Query):** Data cleaning, transformation, and date table creation.
- **Power BI (DAX):** Measures for MTD/MoM calculations and good vs. bad loan classification.
- **Power BI Desktop:** Data modeling and interactive dashboard design.

---

## 🗄️ SQL Layer

- Created and populated the loan database in SQL Server.
- Wrote queries to calculate core KPIs: Total Loan Applications, Total Funded Amount, Total Amount Received, Average Interest Rate, Average DTI.
- Built queries for Good Loan vs. Bad Loan segmentation, Loan Status summary, Monthly Trends, Regional (State) Analysis, Loan Term, Loan Purpose, and Home Ownership breakdowns.

## 📊 Dashboard Pages

| Page | What It Covers |
|---|---|
| **📋 Summary** | KPI cards (Applications, Funded Amount, Amount Received, Interest Rate, DTI) with MTD/MoM comparisons, Good Loan vs. Bad Loan donut charts, and a Loan Status grid |
| **🗺️ Overview** | Monthly trend analysis, state-wise funded amount (map), loan term split, employee length, loan purpose, and home ownership breakdowns — with a field parameter to switch measures dynamically |
| **🔍 Details** | Row-level loan data grid with dynamic slicers for State, Grade, and Good vs. Bad Loan |

---

## 💡 Key Insights & Findings

| Metric | Value |
|---|---|
| **📄 Total Loan Applications** | 38.6K |
| **💰 Total Funded Amount** | $435.8M |
| **💵 Total Amount Received** | $473.1M |
| **✅ Good Loans vs. ⚠️ Bad Loans** | 86.2% vs. 13.8% |
| **📉 Average Interest Rate** | 12.0% |
| **⚖️ Average DTI** | 13.3% |

## 🧠 Good Loan vs. Bad Loan Classification

Classifying each loan as **Good** (fully paid / current) or **Bad** (charged off / defaulted) is central to how this dashboard measures portfolio health.

> [NOTE] **Why it matters:** Total funded amount alone doesn't tell you how risky a portfolio is. Splitting the book into Good vs. Bad loans — and tracking that split by state, term, and purpose — shows *where* risk is concentrated, not just how much was lent.

### The Analysis Flow

1. 🗄️ **Raw loan data** loaded into SQL Server.
2. 🧮 **KPI queries** calculate applications, funded amount, amount received, interest rate, and DTI.
3. ⚖️ **Loans classified** as Good or Bad based on loan status.
4. 📊 **Power BI dashboard** visualizes the results with MTD/MoM trend comparisons.

---

## 📁 Repository Structure

```
📂 Syntecxhub_BankLoan_Analysis_Dashboard/
├── 📊 Bank Loan Analysis.pbix   # Power BI Dashboard (Source File)
├── 📄 Bank Loan Analysis.pdf    # Exported PDF version for quick viewing
└── 📖 README.md                 # Project documentation (You are here!)
```

## 🚀 How to View the Dashboard

1. Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed on your machine.
2. Clone this repository or download the `.pbix` file.
3. Open `Bank Loan Analysis.pbix` in Power BI Desktop to interact with the dashboard, view the data model, and explore the visualizations.
4. Alternatively, view the static report by opening the `.pdf` file.

---

**🌟 Completed as part of the Syntecxhub Data Analysis Internship Program 🌟**
