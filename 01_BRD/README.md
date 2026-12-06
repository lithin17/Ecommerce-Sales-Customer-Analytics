# Business Requirements Document (BRD)
## E-Commerce Sales & Customer Analytics

### 1. Overview

This folder contains the Business Requirements Document (BRD) for the E-Commerce Sales & Customer Analytics project.

The document defines the business problem, project objectives, scope, data requirements, key performance indicators (KPIs), analytical requirements, and expected deliverables.

It serves as the foundation for the SQL analysis and Power BI dashboard development.

### 2. Document Details

| Attribute | Description |
|---|---|
| Document Name | E-Commerce Sales & Customer Analytics |
| Document Type | Business Requirements Document |
| Project Type | End-to-End Data Analytics |
| Version | 1.0 |
| Project Category | Data Analytics Portfolio |

### 3. Document Contents

The BRD covers the following sections:

1. Project Overview
2. Business Problem
3. Project Objectives
4. Stakeholders
5. Data Sources
6. Project Scope
7. Data Dictionary
8. Data Quality Assessment
9. Key Performance Indicators (KPIs)
10. Business Requirements
11. SQL / Database Requirements
12. Power BI / Dashboard Requirements
13. Project Assumptions
14. Expected Deliverables
15. Success Criteria
16. Future Enhancements
17. Project Architecture
18. Project Outcome

### 4. Business Objectives

The primary objectives defined in the document include:

- Analyze sales and profitability.
- Understand customer purchasing behavior.
- Evaluate order fulfillment and delivery performance.
- Identify return and cancellation patterns.
- Analyze marketing channel performance.
- Evaluate customer loyalty and repeat purchases.
- Develop meaningful business KPIs.
- Build interactive business intelligence dashboards.

### 5. Data Sources

The original BRD specifies three datasets:

| Dataset | Records |
|---|---:|
| Customers | 25,000 |
| Products | 1,175 |
| Orders | 138,116 |

The document also defines the attributes and descriptions of each dataset.

### 6. Key Performance Indicators

The document identifies important KPIs, including:

- Total Gross Revenue
- Total Net Revenue
- Total Profit
- Average Profit Margin
- Total Orders
- Average Order Value (AOV)
- Return Rate
- Cancellation Rate
- On-Time Delivery Rate
- Repeat Purchase Rate
- Average Customer Lifetime Value
- Customer Acquisition Cost
- Loyalty Points Earned and Redeemed

### 7. Project Architecture

The proposed analytical workflow is:

Raw Datasets → Database Loading → Data Profiling → Data Cleaning → SQL Analysis → KPI Development → Power BI Dashboard → Business Insights

### 8. Project Limitations

The BRD identifies an important limitation: the orders dataset does not contain a product ID or order-line-item relationship connecting transactions to individual products.

Therefore, product-level revenue attribution is outside the scope of the current project.

### 9. Future Enhancements

Potential improvements identified in the BRD include:

- Customer RFM segmentation.
- Sales forecasting.
- Customer churn prediction.
- Cohort analysis.
- Marketing attribution analysis.
- Automated data refresh.

### 10. Document Reference

**File:** `Business_Requirements_Document.pdf`

This document provides the business and technical requirements guiding the development of the E-Commerce Sales & Customer Analytics project.
