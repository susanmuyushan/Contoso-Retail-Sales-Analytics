# Contoso Retail Sales Analytics

## Project Overview

This project is an interactive Power BI dashboard built using the Contoso sample retail dataset.

The objective is to analyze sales performance, profitability, product performance, customer demographics, and geographic sales distribution to support data-driven business decisions.

## Tools & Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Visualization
- Business Intelligence

## Dataset & Data Model

This project uses the Contoso 100K sample dataset.

The data model consists of six tables:

| Table | Description |
|---|---|
| Sale(Fact) | Sales transactions, quantities, prices, and costs |
| Customer | Customer demographics and geographic information |
| Product | Product details and categories |
| Date | Calendar attributes for time-based analysis |
| Store | Store information and geographic locations |
| Currency Exchange | Currency exchange rate information |

## Dashboard Pages

### 1. Executive Sales Overview

Provides a high-level overview of retail sales and financial performance.

- Total cost
- Gross profit
- Profit margin percentage
- Total orders
- Total customers
- Year-over-year sales growth
- Monthly sales trends
- Sales by product category
- Year and geographic filters

### 2. Product Analysis

Evaluates product and category performance.

- Total quantity sold
- Gross profit by product category
- Top 10 products by sales
- Interactive category filtering

### 3. Customer Analysis

Analyzes customer demographics and purchasing behavior.

- Total customers
- Sales per customer
- Sales by age group
- Sales distribution by gender
- Geographic filtering

### 4. Geography Analysis

Evaluates sales performance across countries and store locations.

- Top-performing country
- Top country sales
- Top-performing store
- Top store sales
- Geographic sales distribution
- Top 10 store locations by sales
- Interactive year filtering

## DAX Measures

Key DAX measures developed in this project include:

### Sales & Profitability
- Total Sale
- Total Cost
- Gross Profit
- Profit Margin %
- Total Quantity

### Customer & Order Metrics
- Total Customers
- Total Orders
- Sales per Customer

### Time Intelligence
- Sales LY
- Sales YoY Growth %
- Sales YoY Display

### Geographic Performance
- Top Country
- Top Country Sales
- Top Store
- Top Store Sales

## Technical Skills Demonstrated

- Fact and dimension data modeling
- DAX measure development
- KPI calculation
- Time intelligence and YoY analysis
- Top N performance analysis
- Customer demographic analysis
- Geographic data visualization
- Interactive slicers and filters

## Project Files

| File | Description |
|---|---|
| Contoso 100k.pbix | Power BI report and data model |

## How to Use

1. Download the PBIX file.
2. Open it in Microsoft Power BI Desktop.
3. Navigate through the four report pages.
4. Use the interactive filters to explore sales performance.

Data refresh may require access to the original data source.
