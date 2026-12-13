# Superstore Sales & Profitability Dashboard (Power BI)

An interactive Power BI dashboard analyzing sales, profit, and discounting patterns for a retail superstore, built on the classic Superstore dataset (Sales, Orders, Customers, Products, 2014–2017).

## Business Problem

The business wanted to understand where it was making money and where it was leaking profit. Revenue looked healthy, but leadership had no clear view of:
- Which categories/sub-categories were actually profitable vs. just high-revenue
- Whether discounting was hurting margins
- Which regions and customer segments drove the most profit
- How sales and profit trended over time (seasonality, growth)

## Tools Used

- Excel — data cleaning, structuring, and pre-processing
- Power BI — data modeling, DAX measures, and dashboard/report building
- Dataset — Superstore Sales dataset (public/Kaggle-Tableau sample)

## Approach

1. Cleaned and prepared raw data in Excel (removing nulls, standardizing categories, formatting dates)
2. Loaded data into Power BI and built a data model
3. Created key measures: Total Sales, Total Profit, Profit Margin, Order Count, Customer Count
4. Built visuals to break down performance by Category, Sub-Category, Region, Segment, and Time (Year/Quarter)
5. Added a Discount vs. Profit Margin scatter plot to investigate the impact of discounting

## Dashboard Contents

- KPI Cards: Total Sales (2.30M), Total Profit (286.40K), Profit Margin (12.47%), Total Orders (5K), Total Customers (793)
- Profit by Category — horizontal bar chart
- Profit by Sub-Category — horizontal bar chart
- Discount vs. Profit Margin by Category/Sub-Category — scatter plot
- Profit by Region — donut chart
- Profit by Segment — donut chart
- Sales & Profit by Year and Quarter — combo chart (trend over time)

## Key Insights

- Technology is the strongest category by profit; Furniture consistently underperforms relative to its sales volume
- Copiers and Phones are the top profit-generating sub-categories
- Higher discount levels are clearly associated with lower (and sometimes negative) profit margins — discounting is a key margin risk
- The Consumer segment contributes the largest share of profit; Home Office the smallest
- Central and West regions together account for the largest share of profit
- Sales and profit show a general upward trend from 2014 to 2017, with visible seasonal spikes

## Files in this Repo

- SUPERSTORE SALES DASHBOARD.pbix — Power BI file
- superstorecleaned.xlsx — cleaned dataset used for the dashboard
- SUPERSTORE SALES DASHBOARD.pdf — exported dashboard (PDF)
- Superstore Insights Report.docx — written summary report

---
Author: Safana Mariyam | Connect on LinkedIn :https://www.linkedin.com/in/safana-mariyam-158565397
