# Power BI Dashboard – E-Commerce Sales & Customer Analytics

## 1. Overview

This folder contains the Power BI report developed for the E-Commerce Sales & Customer Analytics project.

The objective of this dashboard is to transform raw e-commerce transactional data into meaningful visual insights that help understand business performance, customer purchasing behavior, sales trends, profitability, order fulfillment, marketing effectiveness, and customer loyalty.

Power BI is used to present important business KPIs through interactive visualizations and reports.

## 2. Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development |
| Power Query | Data transformation |
| DAX | Calculated measures and KPIs |
| SQL Server | Data analysis |
| CSV | Source datasets |

## 3. Data Sources

The Power BI report uses two datasets:

### Customers Table

Contains customer-related information:

- Customer ID
- Customer Name
- Customer Age
- Gender
- Customer Segment
- City
- State
- Country
- Region
- Postal Code
- Customer Acquisition Cost

### Order Details Table

Contains transactional and business-related information:

- Order ID
- Order Date
- Order Status
- Sales Channel
- Customer ID
- Customer Type
- Payment Method
- Payment Status
- Shipping Method
- Delivery Status
- Return Information
- Customer Ratings
- Marketing Channel
- Loyalty Points
- Gross Sales
- Discount Amount
- Net Sales
- Product Cost
- Profit
- Profit Margin Percentage
- Customer Lifetime Value

## 4. Dashboard Features

The Power BI report contains nine report pages.

The report is designed to provide visual analysis of different aspects of e-commerce business performance.

The analytical areas covered by the project include:

### Sales & Revenue Analysis
- Total revenue
- Net revenue
- Profit performance
- Revenue trends
- Sales contribution

### Customer Analysis
- Total customers
- Customer segmentation
- New and returning customers
- Repeat purchasing behavior
- Customer lifetime value

### Order Analysis
- Order status distribution
- Completed orders
- Cancelled orders
- Returned orders
- Pending orders

### Profitability Analysis
- Profit margin
- Discount analysis
- Profitability trends
- Loss-making orders

### Delivery & Operations
- Delivery performance
- On-time deliveries
- Delayed deliveries
- Shipping method analysis
- Warehouse performance

### Marketing & Loyalty
- Marketing channel performance
- Campaign analysis
- Coupon usage
- Loyalty points earned and redeemed

## 5. Key Performance Indicators (KPIs)

The dashboard focuses on important business performance indicators:

| KPI | Description |
|---|---|
| Total Revenue | Overall sales revenue |
| Net Revenue | Revenue after applicable deductions |
| Total Profit | Overall business profit |
| Total Orders | Number of distinct orders |
| Average Order Value | Average revenue per order |
| Profit Margin | Profitability percentage |
| Return Rate | Percentage of returned orders |
| Cancellation Rate | Percentage of cancelled orders |
| On-Time Delivery Rate | Percentage of orders delivered on time |
| Repeat Customer Rate | Percentage of repeat customers |

## 6. Business Insights

The Power BI dashboard helps identify important business patterns, including:

- Overall sales and profitability performance.
- Revenue contribution across different geographical regions.
- Customer segment performance.
- Order completion and cancellation patterns.
- Impact of discounts on profitability.
- Delivery efficiency and shipping performance.
- Marketing channel contribution.
- Customer loyalty and repeat purchasing behavior.

## 7. Data Model

The Power BI report includes two tables:

- Customers
- Order Details

These tables contain customer-level and transaction-level information used for business analysis.

The customer identifier is the common business key between the datasets.

## 8. Project File

| File Name | Description |
|---|---|
| E_commerce_analysis.pbix | Complete Power BI report containing dashboard pages, visualizations, and data model. |

## 9. How to Open the Report

1. Download the `.pbix` file from this repository.
2. Install Power BI Desktop.
3. Open the downloaded PBIX file.
4. Review the report pages and visualizations.
5. If prompted, update the source file paths to the local CSV dataset locations.

## 10. Limitations

- The report uses the available customer and order datasets.
- Product-level revenue attribution is not available because the orders dataset does not contain a product ID linking transactions to individual products.
- Currency values are treated as pre-normalized according to the project's documented assumption.

## 11. Conclusion

The Power BI dashboard converts e-commerce transactional data into meaningful business information through interactive visualizations and KPI analysis.

It helps evaluate sales performance, profitability, customer behavior, marketing effectiveness, and operational efficiency.

This dashboard represents the business intelligence and visualization stage of the E-Commerce Sales & Customer Analytics project.

---

**Tool:** Microsoft Power BI

**Project:** E-Commerce Sales & Customer Analytics

**Project Type:** Data Analytics & Business Intelligence
