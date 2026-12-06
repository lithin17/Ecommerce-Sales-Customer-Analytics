# SQL Analysis – E-Commerce Sales & Customer Analytics

## 1. Overview

This folder contains the SQL script developed for the E-Commerce Sales & Customer Analytics project.

The primary objective of this analysis is to explore e-commerce transactional data and answer important business questions related to sales performance, profitability, customer behavior, order fulfillment, marketing effectiveness, and customer loyalty.

SQL Server is used to perform data exploration, aggregation, filtering, joining, and analytical calculations to extract meaningful business insights.

## 2. Database Tables

The analysis uses two tables:

| Table Name | Description |
|---|---|
| Customers | Contains customer demographic, segmentation, and geographic information. |
| Order_details | Contains order transactions, sales, profitability, delivery, marketing, and customer-related information. |

## 3. SQL Analysis

The SQL script covers the following nine business questions.

### 1. Sales & Profitability Analysis

- What is the total net revenue and profit?
- How are revenue and profit trending over the years?
- How does current-year performance compare with previous years?

### 2. Geographic & Customer Segment Analysis

- Which countries generate the highest revenue?
- Which regions contribute the most revenue?
- Which customer segments generate the highest revenue?

### 3. Order Status Analysis

- What percentage of orders are completed, cancelled, pending, and returned?
- What are the major reasons for product returns?
- What patterns can be identified in cancelled orders?

### 4. Discount & Profitability Analysis

- How do different discount ranges affect average profit margins?
- Which discount categories generate more orders?
- How does discount performance vary across customer segments?

### 5. Payment, Sales Channel & Shipping Analysis

- Which payment methods are most frequently used?
- Which sales channels generate the most completed orders?
- Which shipping methods are most commonly preferred?

### 6. Delivery Performance Analysis

- What percentage of orders are delivered on time?
- What percentage of orders are delayed or delivered early?
- What is the average delivery time for completed orders?

### 7. Marketing Performance Analysis

- Which marketing channels generate the highest order volume?
- Which campaigns contribute to the most orders?
- What percentage of orders are generated without campaign attribution?

### 8. Customer Satisfaction Analysis

- What is the distribution of customer review sentiment?
- How does customer sentiment vary across sales channels?
- Which regions receive the highest positive sentiment?

### 9. Customer Value & Loyalty Analysis

- Who are the highest-revenue-generating customers?
- Who are the most loyal customers?
- How many customers make repeat purchases?
- What percentage of customers are repeat customers?

## 4. SQL Concepts Used

The analysis demonstrates the following SQL concepts:

- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate Functions (SUM, AVG, COUNT)
- CASE Statements
- INNER JOIN and LEFT JOIN
- Common Table Expressions (CTEs)
- Subqueries
- Window Functions
- LAG()
- ROW_NUMBER()
- Aggregate Window Functions
- HAVING
- COALESCE()
- DISTINCT
- TOP

## 5. Key Business Findings

The analysis identified the following findings:

- Total net revenue generated was approximately 124.03 million.
- Total profit was approximately 53.31 million.
- Revenue and profit showed a declining trend compared with previous years.
- The USA generated the highest revenue among countries.
- The South region contributed the highest regional revenue.
- Consumer customers generated the highest revenue among customer segments.
- Approximately 82% of orders were completed.
- Higher discounts were associated with lower average profit margins.
- Credit cards were the most frequently used payment method among completed orders.
- Mobile App was the leading sales channel among completed orders.
- Standard Shipping was the most frequently used shipping method.
- Organic Search generated the highest order volume among marketing channels.
- Approximately 82% of customers with completed orders made repeat purchases.

*Note: Findings are based on the calculations and comments documented in the SQL script.*

## 6. Files Included

| File | Description |
|---|---|
| E_commerce_analysis.sql | SQL script containing data exploration and business analysis queries. |

## 7. Conclusion

This SQL analysis demonstrates how relational database queries can be used to investigate business problems and extract meaningful insights from e-commerce data.

By applying SQL analytical techniques, the project evaluates sales performance, profitability, customer purchasing patterns, marketing channels, and operational efficiency.

The results provide a foundation for KPI development and interactive visualization in the Power BI dashboard.

---

**Technology:** SQL Server

**Project:** E-Commerce Sales & Customer Analytics

**Analysis Type:** Exploratory Data Analysis & Business Analysis
