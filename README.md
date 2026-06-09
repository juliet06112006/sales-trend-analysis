# Task 6 - Sales Trend Analysis Using Aggregations

## Objective
Analyze monthly revenue and order volume using SQL aggregations 
to identify sales trends over time.

---

## Tools Used
- Python 3
- VS Code + Jupyter Notebook
- pandas
- sqlite3
- matplotlib
- seaborn

---

## Dataset
- **Name:** OnlineSales.csv
- **Source:** Kaggle (Nikita Mathur)
- **Columns:** InvoiceNo, InvoiceDate, InvoiceTime, 
  StockCode, Product, Quantity, UnitPrice, 
  Totalsale, CustomerID, Country

---

## What I Did

### a) EXTRACT Month
Used STRFTIME('%m', InvoiceDate) to extract 
month from order date.

### b) GROUP BY Year/Month
Grouped data by year and month to analyze 
monthly trends.

### c) SUM() for Revenue
Used SUM(Totalsale) to calculate 
total monthly revenue.

### d) COUNT(DISTINCT) for Volume
Used COUNT(DISTINCT InvoiceNo) to count 
unique orders per month.

### e) ORDER BY Sorting
Sorted results by total_revenue DESC to find 
highest revenue months.

### f) LIMIT for Time Periods
Used LIMIT 3 to get top 3 months and 
WHERE clause to filter specific years.

---

## SQL Queries Used

### Monthly Revenue and Volume
SELECT 
    STRFTIME('%Y', InvoiceDate) AS year,
    STRFTIME('%m', InvoiceDate) AS month,
    SUM(Totalsale) AS total_revenue,
    COUNT(DISTINCT InvoiceNo) AS order_volume
FROM orders
GROUP BY year, month
ORDER BY year, month;

### Top 3 Months
SELECT 
    STRFTIME('%Y', InvoiceDate) AS year,
    STRFTIME('%m', InvoiceDate) AS month,
    SUM(Totalsale) AS total_revenue
FROM orders
GROUP BY year, month
ORDER BY total_revenue DESC
LIMIT 3;

---

## Results

| Year | Month | Total Revenue | Order Volume |
|------|-------|--------------|--------------|
| 2010 | 1     | XXXXX        | XXX          |
| 2010 | 2     | XXXXX        | XXX          |
| 2010 | 12    | XXXXX        | XXX          |

---

## Key Findings
1. Revenue peaks in November and December
2. Holiday season drives highest order volume
3. Q4 contributes maximum annual revenue
4. Strong positive trend toward year end
5. Top 3 months are all in Q4

---

## Visualizations
- monthly_revenue.png - Bar chart of monthly revenue
- order_volume.png - Line chart of order volume
- sales_analysis.png - Combined analysis charts

---

## Files in This Repo
- sales_analysis.ipynb - Main Jupyter Notebook
- OnlineSales.csv - Dataset
- monthly_analysis.csv - Query results
- sales_analysis.png - Charts
- README.md - This file
