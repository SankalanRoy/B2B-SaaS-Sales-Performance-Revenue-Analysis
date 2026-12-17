# B2B-SaaS-Sales-Performance-Revenue-Analysis

## Project Overview

This project focuses on analysing B2B SaaS sales performance using SQL to uncover insights into recurring revenue generation, customer purchasing behaviour, sales effectiveness, subscription pricing and geographical performance.

Using a synthetic dataset containing 1,250 sales transactions across multiple industries, regions, subscription tiers and sales channels, the analysis investigates the commercial factors influencing business revenue and growth.

The objective is to transform raw transactional data into actionable business insights that can support strategic decisions around revenue optimisation, customer retention, pricing strategies and sales performance.

## Business Problem

How can a B2B SaaS company improve recurring revenue growth, optimise its pricing strategy, strengthen customer retention and identify its most effective sales channels and customer segments?

To address this question, the analysis explores:

- Which geographical markets contribute the highest ARR?
- Which subscription tiers generate the greatest revenue?
- Which sales channels demonstrate stronger win rates and lower churn?
- How do discounting strategies influence deal size and revenue contribution?
- Which account executives outperform the company revenue benchmark?
- How do customer renewals, expansions and repeat purchases contribute to recurring revenue?
- What trends can be identified in monthly and annual revenue performance?

## Project Objectives

1. Evaluate recurring revenue performance across regions, industries and subscription tiers.
2. Identify high-value customers and accounts generating repeat orders.
3. Measure sales-channel effectiveness using win rates and churn rates.
4. Investigate the relationship between discounts, deal size and ARR.
5. Benchmark account executive performance against the company average.
6. Analyse customer purchasing behaviour, billing cycles and contract durations.
7. Identify monthly and annual revenue trends to understand business growth patterns.

## Dataset Overview

The project uses a synthetic B2B SaaS sales dataset containing 1,250 records and 17 columns.

**Key dataset attributes:**

- Order ID and Order Date
- Company Name and Industry
- Company Size and Geographical Region
- Subscription Plan Tier
- Billing Cycle and Contract Duration
- Number of Seats
- Monthly List Price
- Discount Percentage
- Net Contract Value
- Annual Recurring Revenue (ARR)
- Sales Channel
- Account Executive
- Deal Status

**Analysis period:** January 2024 – November 2026.

**Deal statuses:** Closed Won, Renewal, Expansion, Pending and Churned.

## Key Business Insights

### 1. Revenue and Regional Performance
North America generated approximately $17.42 million in ARR, making it the leading geographical market in the regional sales analysis.

Enterprise subscriptions represented the largest share of regional plan revenue across most geographical markets.

### 2. Sales Channel Effectiveness
Outbound Sales recorded the highest win rate of 47.58% and the lowest observed deal churn rate of 4.84%.

Inbound generated the highest overall deal volume, with 452 transactions.

This highlights an opportunity to investigate the balance between acquisition volume and sales conversion quality.

### 3. Subscription Plan Performance
Enterprise subscriptions generated the highest average ARR per Closed Won deal, approximately $92,430.

This suggests that enterprise customers represent an important revenue segment.

### 4. Discounting and Pricing Strategy
Discounted transactions contributed approximately $22.40 million in ARR, compared with $14.89 million from full-price transactions.

The analysis segments discounts into:
- Full Price
- Standard Discount (up to 15%)
- Heavy Discount (above 15%)

This allows comparisons of deal size, seat volume and revenue contribution across pricing strategies.

### 5. Account Executive Performance
Hannah Bennett generated approximately $5.26 million in ARR, exceeding the average account executive ARR benchmark by approximately $996,607.

Account executives were also segmented into performance quartiles using SQL window functions.

### 6. Customer Purchasing Behaviour
Enterprise customers accounted for 114,591 seats sold, followed by mid-market customers with 92,084 seats.

The analysis also identifies companies generating multiple orders, helping highlight repeat purchasing and account expansion opportunities.

### 7. Contract and Billing Analysis
Annual billing accounted for 56.96% of non-pending ARR, while monthly billing contributed 30.50%.

This provides insight into the revenue distribution across different billing commitments.

## Key Performance Indicators (KPIs)

The project investigates the following business KPIs:

**Revenue Performance**
- Total ARR
- Net Contract Value
- Average Deal Size
- Monthly ARR Growth
- Year-over-Year ARR Growth
- Regional ARR Contribution

**Sales Performance**
- Total Deals
- Sales Win Rate
- Average ARR per Deal
- Account Executive ARR
- Sales Performance Benchmark

**Customer Retention**
- Repeat Customer Accounts
- Renewal ARR
- Expansion ARR
- Churned Deals
- Deal Churn Rate

**Pricing and Subscription**
- Average Discount Percentage
- Discounted vs Full-Price ARR
- ARR by Subscription Tier
- Average Seats per Order
- Annual Contract Revenue Share

**Market Segmentation**
- Revenue by Industry
- Revenue by Company Size
- Revenue by Sales Channel
- Revenue by Region

## Technical Skills & SQL Concepts

The analysis uses SQL to perform data aggregation, segmentation, ranking and time-series analysis.

Key SQL concepts implemented:

- Common Table Expressions (CTEs)
- Aggregate Functions (SUM, AVG, COUNT)
- CASE WHEN Statements
- Window Functions
- RANK() and DENSE_RANK()
- NTILE()
- LAG()
- PARTITION BY
- Running Totals
- Rolling Revenue Calculations
- Month-over-Month Growth
- Year-over-Year Comparisons
- Conditional Aggregations
- Revenue Segmentation

## Tools & Technologies

- Databricks SQL
- CSV Dataset
- Jupyter Notebook

## Business Value

The analysis provides a structured approach to understanding SaaS commercial performance.

The findings can help business stakeholders:

- Identify high-performing geographical markets.
- Allocate sales resources towards effective acquisition channels.
- Evaluate pricing and discounting strategies.
- Identify high-value customers and expansion opportunities.
- Benchmark sales team productivity.
- Monitor recurring revenue trends.
- Support evidence-based commercial planning.

## Project Limitations

The dataset is synthetic and intended for analytical and portfolio demonstration purposes.

The analysis focuses on transaction-level indicators rather than a complete subscription lifecycle. Deal churn rate should therefore not be interpreted as customer churn rate or revenue churn.

Additionally, 2026 covers only part of the calendar year, so annual comparisons should be interpreted with this limitation in mind.

---

**Project Focus:** B2B SaaS | Sales Analytics | Revenue Analysis | Customer Segmentation | SQL | Business Intelligence
