# Fintech Revenue Analytics | SQL Server & Power BI

An end-to-end data analytics project focused on understanding fintech transaction performance, platform revenue, customer behavior, merchant performance, and fraud exposure using SQL Server and Power BI.

## 📌 Project Overview

Financial technology platforms process large volumes of transactions across multiple countries, merchants, and payment methods. Understanding transaction patterns, revenue drivers, and operational risks is essential for making informed business decisions.

This project analyzes fintech transaction data to uncover business insights and monitor key performance indicators (KPIs).

## 🎯 Business Objectives

- Analyze overall transaction volume and revenue performance.
- Identify the highest-performing countries and merchants.
- Evaluate customer lifetime value across customer segments.
- Monitor failed transactions and fraud rates.
- Analyze monthly revenue trends and growth.
- Identify merchant revenue concentration and business risks.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL Server | Data querying and analysis |
| T-SQL | Data aggregation and business analysis |
| Power BI | Interactive dashboard development |
| Excel / CSV | Dataset storage and input |

## 📂 Repository Structure

```text
Fintech-Analysis/
│
├── Dataset/
│   ├── Customers (1).csv
│   ├── Dates.csv
│   ├── Locations.csv
│   ├── Merchants.csv
│   └── Payment Types.csv
│
├── SQL/
│   └── Fintech_Analysis.sql
│
├── Power BI/
│   ├── Fintech Analysis.pbix
│   └── DashboardScreenshot.png
│
└── README.md
```

## 📊 SQL Analysis

The SQL analysis covers three levels of business questions.

### 1. Basic Analysis
- Total transaction volume
- Gross revenue and platform fee revenue
- Transaction status distribution
- Overall fraud rate
- Device-wise transaction distribution

### 2. Intermediate Analysis
- Revenue performance by country
- Payment method performance
- Merchant category analysis
- Customer tier performance
- Failed transaction rate by payment method
- Monthly revenue trends

### 3. Advanced Analysis
- Top 10 merchants by revenue
- Fraud exposure by country and payment method
- Customer Lifetime Value (CLV)
- Merchant revenue concentration analysis
- Month-over-month revenue growth

### SQL Concepts Used

- Joins
- Common Table Expressions (CTEs)
- CASE WHEN
- Aggregate Functions
- Subqueries
- Window Functions
- RANK()
- LAG()
- Running Totals
- Revenue and Fraud Analysis

## 📈 Key Business Metrics

The SQL analysis reports the following metrics:

| KPI | Reported Value |
|---|---:|
| Total Transactions | 500,000 |
| Gross Revenue | R2.66 Billion |
| Platform Fee Revenue | R66.40 Million |
| Failed Transaction Rate | 7.94% |
| Fraud Rate | 2.02% |
| Average Transaction Value | R5.31K |

*Values are based on the SQL script's documented results and should be validated against the complete transaction dataset.*

## 📊 Power BI Dashboard

The Power BI dashboard presents financial and operational performance through interactive visualizations.

![Fintech Analysis Dashboard](Power%20BI/DashboardScreenshot.png)

Dashboard focus areas:
- Revenue performance
- Transaction analysis
- Customer segmentation
- Merchant performance
- Fraud and transaction monitoring

## 💡 Business Insights

The analysis highlights several business observations:

1. **Transaction Failures:** The reported failed transaction rate of 7.94% indicates an opportunity to improve payment reliability.
2. **Fraud Monitoring:** The reported fraud rate of 2.02% highlights the importance of transaction risk monitoring.
3. **Customer Segmentation:** Comparing customer tiers helps identify high-value customer segments.
4. **Merchant Concentration:** Revenue concentration analysis helps identify dependency on major merchants.
5. **Revenue Growth:** Monthly and month-over-month analysis helps track financial performance over time.

## ⚙️ How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/parasssbansal/Fintech-Analysis.git
   ```

2. Open SQL Server Management Studio (SSMS).

3. Create the required database and import the dimension datasets.

4. Load the corresponding transaction fact table. The SQL scripts require `dbo.fact_transactions` alongside the dimension tables.

5. Open `SQL/Fintech_Analysis.sql` and execute the queries.

6. Open `Power BI/Fintech Analysis.pbix` using Power BI Desktop.

7. Explore the dashboard and its business insights.

## 🚀 Future Improvements

- Add automated data cleaning and validation.
- Build advanced fraud detection metrics.
- Introduce customer retention and cohort analysis.
- Develop automated Power BI refresh workflows.
- Add forecasting for transaction and revenue trends.

## 👨‍💻 Author

**Paras Bansal**

- GitHub: [@parasssbansal](https://github.com/parasssbansal)

---

If you find this project useful, feel free to explore the repository and share your feedback.
