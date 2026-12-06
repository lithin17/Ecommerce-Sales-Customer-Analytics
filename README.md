# E-Commerce Sales & Customer Analytics

## Project Overview

This project focuses on analyzing e-commerce sales performance, customer behavior, order fulfillment, profitability, marketing effectiveness, and customer loyalty using SQL and Power BI.

The objective is to transform raw transactional data into meaningful business insights that can help understand company performance, identify business opportunities, and support data-driven decision-making.

The project follows an end-to-end data analytics approach, involving business requirement understanding, data exploration, SQL analysis, KPI development, and interactive dashboard visualization.

## Business Problem

An e-commerce business generates large amounts of transactional and customer data. However, raw data alone cannot provide meaningful information about business performance.

The business needs to understand:

- How are revenue and profit performing over time?
- Which countries and customer segments generate the highest revenue?
- What percentage of orders are completed, cancelled, or returned?
- Are discounts affecting profitability?
- Which payment methods and sales channels are most popular?
- How efficient is the delivery process?
- Which marketing channels generate the most orders?
- Who are the most valuable and loyal customers?
- What percentage of customers make repeat purchases?

This project addresses these questions through SQL-based analysis and Power BI visualization.

## Project Objectives

- Explore and understand e-commerce transactional data.
- Analyze sales performance and profitability.
- Identify customer purchasing patterns.
- Evaluate order fulfillment and delivery performance.
- Analyze discounts and their relationship with profit margins.
- Understand marketing channel performance.
- Identify high-value and repeat customers.
- Develop meaningful KPIs and business insights.
- Present findings through an interactive Power BI dashboard.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL Server | Data exploration and analysis |
| SQL | Querying, aggregation, joins, CTEs and window functions |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and measures |
| CSV | Data storage and source files |
| GitHub | Project documentation and version control |

## Dataset Information

The project uses two datasets:

### 1. Customers Dataset

- Total Records: 25,000
- Total Columns: 11

Contains customer information such as:

- Customer ID
- Customer Name
- Age
- Gender
- Customer Segment
- City
- State
- Country
- Region
- Postal Code
- Customer Acquisition Cost

### 2. Orders Dataset

- Total Records: 96,681
- Total Columns: 37

Contains transactional information such as:

- Order ID and Order Date
- Order Status
- Sales Channel
- Customer ID
- Customer Type
- Payment Method
- Payment Status
- Shipping Method
- Delivery Status
- Return Information
- Customer Ratings and Reviews
- Marketing Channel
- Campaign Information
- Loyalty Points
- Gross Sales
- Discount Amount
- Net Sales
- Product Cost
- Profit
- Profit Margin Percentage
- Customer Lifetime Value
- Repeat Customer Information

## Project Workflow

The project follows these major stages:

1. Business Requirement Analysis
2. Dataset Exploration
3. SQL-Based Data Analysis
4. Business Question Identification
5. KPI Calculation
6. Power BI Dashboard Development
7. Business Insights and Interpretation

## SQL Analysis

SQL is used to explore the datasets and answer important business questions.

The analysis covers the following areas:

### 1. Sales & Profitability Analysis
- Total revenue and profit.
- Yearly revenue and profit trends.
- Revenue contribution by country.
- Revenue contribution by region.
- Revenue by customer segment.

### 2. Order Status Analysis
- Completed, cancelled, pending and returned orders.
- Order status contribution.
- Return reasons.
- Cancellation analysis.

### 3. Discount & Profitability Analysis
- Orders categorized by discount ranges.
- Average profit margin across discount categories.
- Discount performance across customer segments.

### 4. Payment & Sales Channel Analysis
- Most frequently used payment methods.
- Sales channel contribution.
- Shipping method distribution.

### 5. Delivery Performance Analysis
- On-time delivery rate.
- Delayed and early deliveries.
- Average delivery days.

### 6. Marketing Analysis
- Orders by marketing channel.
- Campaign performance.
- Orders without campaign attribution.

### 7. Customer Satisfaction Analysis
- Review sentiment distribution.
- Customer sentiment by sales channel.
- Customer sentiment by region.

### 8. Customer Value & Loyalty Analysis
- Highest revenue-generating customers.
- Most loyal customers.
- Repeat customer identification.
- Repeat purchase percentage.

## SQL Concepts Used

The SQL analysis demonstrates:

- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate Functions
- CASE Statements
- INNER JOIN and LEFT JOIN
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- LAG()
- ROW_NUMBER()
- Aggregate Window Functions
- HAVING
- COALESCE()

## Power BI Dashboard

Power BI is used to transform analytical results into interactive visual reports.

The dashboard provides an overview of business performance through KPIs, charts, and interactive filtering.

The report is available in the PowerBI folder.

## Key Business Insights

The SQL analysis identified several important findings:

- The business generated approximately 124 million in net revenue.
- Total profit was approximately 53.3 million.
- Approximately 82% of orders were completed.
- The USA contributed the highest revenue among countries.
- The South region generated the highest regional revenue.
- Consumer customers contributed the highest revenue among customer segments.
- Mobile App was the leading sales channel among completed orders.
- Standard Shipping was the most frequently used shipping method among completed orders.
- Organic Search generated the highest order volume among marketing channels.
- Discount analysis indicated that higher discounts were associated with lower average profit margins.
- Repeat customers represented approximately 82% of customers with completed orders.

*Note: These findings are based on the SQL analysis and its documented calculation logic.*

## Project Files

| Folder/File | Description |
|---|---|
| BRD | Business Requirements Document |
| Dataset | Customers and Orders datasets |
| SQL | SQL exploration and analytical queries |
| PowerBI | Interactive Power BI report |
| README.md | Project documentation |

## Project Limitations

- The available project files contain customer and order datasets.
- The BRD also describes a product dataset, but it is not included in the current uploaded project files.
- The orders dataset does not contain a product ID connecting individual transactions to the product catalog.
- Therefore, actual product-level revenue attribution cannot be performed using the available data.
- Currency values are treated as pre-normalized, following the assumption documented in the BRD.

## Future Improvements

- Expand customer segmentation using RFM analysis.
- Perform customer cohort analysis.
- Develop sales forecasting.
- Analyze customer retention and churn.
- Improve marketing campaign effectiveness analysis.
- Expand the dashboard with additional business insights.

## Conclusion

This project demonstrates the application of SQL and Power BI in solving practical business problems using e-commerce transactional data.

By combining SQL-based analytical techniques with interactive visualization, the project converts raw data into meaningful insights related to sales, profitability, customer behavior, marketing, and order fulfillment.

The project also demonstrates the importance of understanding business requirements, defining relevant KPIs, and interpreting analytical results to support informed business decisions.

---

**Tools:** SQL Server | SQL | Power BI | DAX

**Project Type:** End-to-End Data Analytics Portfolio Project
