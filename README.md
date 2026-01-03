# Customer Behavior Analysis Dashboard

## Project Overview
This project analyzes customer behavior using e-commerce sales data.
The main goal is to understand customer loyalty, customer value, and customer inactivity,
and to present the insights in a clear Power BI dashboard.

---

## Dataset
The dataset contains e-commerce order information, including:
- Customer ID
- Order date
- Product prices and quantity
- Total revenue

The raw data was not clean and required preprocessing before analysis.

---

## Data Cleaning & Preprocessing
I used Python (pandas and NumPy) to prepare the data:

- Standardized column names
- Fixed data types (especially dates)
- Handled missing values using logical rules
- Validated price calculations (unit_price × quantity)
- Detected extreme order values using percentiles
- Created customer-level features from order-level data

---

## Feature Engineering
I transformed the data from order-level data to customer-level data and created:
- Total orders per customer
- Total revenue per customer
- Average order value
- Days since last purchase

Behavior flags created:
- Repeat customer
- High-value customer
- Inactive customer
- Customer with outlier order

---

## Dashboard Insights
The Power BI dashboard shows:

- Most customers are repeat customers, indicating strong customer loyalty
- Regular customers generate more total revenue due to volume
- High-value customers generate higher revenue per customer
- A group of customers has been inactive for a long time, showing re-engagement opportunities

---

## Tools Used
- Python (pandas, NumPy)
- Power BI
- GitHub

---

## Conclusion
This project demonstrates how customer behavior analysis can help businesses
understand loyalty, revenue distribution, and inactivity.
The insights can support better decisions in retention, marketing, and customer targeting.
