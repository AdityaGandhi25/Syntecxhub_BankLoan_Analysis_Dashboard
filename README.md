# Bank Loan Analysis Dashboard

An end-to-end data analytics project in the **Finance/Lending domain**, built using **SQL Server** and **Power BI**.

## 📌 Project Overview
This project analyzes a bank's loan portfolio to help stakeholders track lending performance, 
assess risk (good vs. bad loans), and monitor key lending KPIs on a month-over-month basis.

## 🛠️ Tech Stack
- **SQL Server** – Database creation, data import, and KPI query development
- **Power BI (Power Query)** – Data cleaning, transformation, and date table creation
- **Power BI (DAX)** – Measures for MTD/MoM calculations, good vs. bad loan classification
- **Power BI Desktop** – Data modeling and interactive dashboard design

## 🗄️ SQL Layer
- Created and populated the loan database in SQL Server
- Wrote queries to calculate core KPIs: Total Loan Applications, Total Funded Amount, 
  Total Amount Received, Average Interest Rate, Average DTI
- Built queries for Good Loan vs. Bad Loan segmentation, Loan Status summary, 
  Monthly Trends, Regional (State) Analysis, Loan Term, Loan Purpose, and Home Ownership breakdowns

## 📊 Dashboard Pages
1. **Summary** – KPI cards (Applications, Funded Amount, Amount Received, Interest Rate, DTI) 
   with MTD/MoM comparisons, Good Loan vs. Bad Loan donut charts, and a Loan Status grid
2. **Overview** – Trend analysis by month, state-wise funded amount (map), loan term split, 
   employee length, loan purpose, and home ownership breakdowns, with a field parameter to 
   switch measures dynamically
3. **Details** – Row-level loan data grid with dynamic slicers for State, Grade, and Good vs. Bad Loan

## 🔑 Key Metrics
- 38.6K total loan applications | $435.8M total funded | $473.1M total received
- 86.2% Good Loans vs. 13.8% Bad Loans
- 12.0% average interest rate | 13.3% average DTI

## 📁 Files
- `Bank_Loan_Analysis.pbix` – Power BI dashboard file
- SQL scripts for KPI queries (data prep layer)
