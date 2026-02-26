Here is a simple README content for your SQL project 👇
📊 Retail Sales Trend Analysis (SQL Project)
📌 Project Overview
This project demonstrates how to create a retail sales database, insert sample data, and perform monthly sales trend analysis using SQL.
The analysis calculates:
Monthly total revenue
Monthly total number of orders
🛠 Tools Used
SQL (SQLite syntax)
Programiz Online SQL Editor
🗂 Database Structure
Table: retail_sales_data
Column Name
Data Type
Description
order_id
INTEGER
Unique order ID
order_date
TEXT
Date of order (YYYY-MM-DD)
amount
INTEGER
Order amount
product_id
INTEGER
Product identifier
📥 Steps Performed
1️⃣ Create Table
Created a table to store retail sales information.
2️⃣ Insert Data
Inserted sample sales records for January, February, and March 2025.
3️⃣ View Data
Used:
SQL
Copy code
SELECT * FROM retail_sales_data;
4️⃣ Monthly Sales Trend Analysis
Used strftime() function to extract year and month from the order date.
Query calculates:
SUM(amount) → Total Revenue
COUNT(DISTINCT order_id) → Total Orders
📈 Output Summary
Year
Month
Total Revenue
Total Orders
2025
01
1200
2
2025
02
1200
2
2025
03
1000
2
🔎 Analysis:
January Revenue: 1200
February Revenue: 1200
March Revenue: 1000
Each month has 2 orders
Revenue slightly decreased in March
🎯 Conclusion
This project shows how SQL can be used to:
Store structured sales data
Perform aggregation using GROUP BY
Analyze monthly sales performance
It is useful for business performance tracking and trend analysis.
If you want, I can also give a short version (for assignment submission) 😊
