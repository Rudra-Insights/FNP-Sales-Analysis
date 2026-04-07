# 🌸 Ferns & Petals Sales Analysis

An end-to-end sales analysis project built on a real-world gifting company dataset using **Microsoft Excel**, **Power Query**, and **Power Pivot** — covering the full data analysis pipeline from raw data to an interactive business dashboard.

![Dashboard Preview](F___P_Sales_Analysis_Dashboard.png)

---

## 📋 Problem Statement

Ferns and Petals (FNP) specialises in delivering gifts for occasions including Diwali, Raksha Bandhan, Holi, Valentine's Day, Birthdays, and Anniversaries. The goal was to analyse their order, product, and customer data to surface actionable insights on sales trends, customer behaviour, and product performance.

**10 business questions answered:**
1. What is the total revenue?
2. What is the average order-to-delivery time?
3. How do monthly sales fluctuate across 2023?
4. Which products are the top revenue generators?
5. How much are customers spending on average?
6. What is the sales performance of the top 5 products?
7. Which are the top 10 cities by number of orders?
8. Does order quantity affect delivery time?
9. How does revenue compare across occasions?
10. Which products are most popular during specific occasions?

---

## ⚙️ Process & Methodology

The project followed a structured 6-step data analysis pipeline:

| Step | Description |
|---|---|
| 1. Data Extraction | Loaded raw CSV files (Orders, Products, Customers) into Excel via Power Query |
| 2. Data Cleaning | Removed nulls, corrected date formats, standardised category values |
| 3. Data Transformation | Derived calculated columns: delivery days, order hour, month labels |
| 4. Data Modelling | Built relationships between Orders, Products, and Customers tables using Power Pivot |
| 5. Data Analysis | Created DAX measures and PivotTables to answer all 10 business questions |
| 6. Dashboard | Built an interactive dashboard with slicers and timeline filters |

---

## 📊 Key Findings

| Metric | Value |
|---|---|
| **Total Revenue** | ₹35,20,984 |
| **Total Orders** | 1,000 |
| **Average Delivery Time** | 5.53 days |
| **Average Customer Spend** | ₹3,520.98 |
| **Top Revenue Occasion** | Anniversary |
| **Top Revenue Category** | Colours |
| **Peak Revenue Month** | August 2023 |
| **Top City by Orders** | Bhubaneswar |
| **Order Qty vs Delivery Correlation** | r = 0.003 (no meaningful relationship) |

### Correlation: Order Quantity vs Delivery Time
A correlation of **r = 0.003478** between order quantity and delivery days indicates virtually zero linear relationship — meaning higher order volumes do **not** increase delivery time. This is a useful operational insight for logistics planning.

---

## 🗂️ Project Structure

```
📁 Data/
│   ├── orders.csv          ← Raw order transactions
│   ├── products.csv        ← Product catalogue
│   └── customers.csv       ← Customer records
📄 Ferns_And_Petals_Sales_Analysis_Project.xlsx   ← Main file (Power Query + Power Pivot + Dashboard)
📄 Ferns_and_Petals_Sales_Analysis_Problem_Statement.pdf
📄 README.md
🖼️ F___P_Sales_Analysis_Dashboard.png
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dashboard design, PivotTables, charts |
| Power Query | Data extraction, cleaning, transformation |
| Power Pivot | Data modelling, table relationships, DAX measures |

---

## 📌 How to Use

1. Download the `.xlsx` file
2. Open in Microsoft Excel (2016 or later recommended)
3. If prompted, click **Enable Content** to allow Power Query and Power Pivot
4. Use the slicers (Occasion, Order Date, Delivery Date) on the dashboard to filter data
5. To refresh with updated data: replace the CSVs in `Data/` and click **Data → Refresh All**

---

## 👤 Author

**Rudra Shukla**
📧 rudrashukla.work@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/rudra-shukla-45464a374)
🔗 [MIS Automated Reporting Dashboard](https://github.com/Rudra-Insights/MIS-Automated-Reporting-Dashboard)
