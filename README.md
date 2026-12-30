# AdventureWorks Sales & Profitability Analysis

## Project Overview

This project presents an interactive Microsoft Power BI report designed to analyze AdventureWorks sales and profitability from January 2021 to June 2023.

The report transforms transaction-level data into actionable business insights through data preparation, relational data modeling, DAX calculations, and interactive visualizations.

The analysis focuses on overall sales performance, product profitability, revenue trends, and geographic performance to support data-driven business decision-making.

## Business Objectives

- Monitor key sales and profitability indicators.
- Analyze weekly and monthly revenue trends.
- Evaluate month-over-month business performance.
- Identify top-performing products and product categories.
- Compare product revenue, sales volume, and profitability.
- Assess country and regional sales performance.
- Identify opportunities for revenue growth and improved profitability.

## Dashboard Preview

### 1. Executive Overview

![Executive Overview](01_executive_overview.png)

Provides a consolidated view of business performance through KPI cards, weekly revenue trends, monthly revenue comparisons, and product category revenue distribution.

### 2. Product Performance

![Product Performance](02_product_performance.png)

Analyzes top-performing products by revenue and units sold, profitable product subcategories, and detailed product-level performance through an expandable matrix.

### 3. Geographic Performance

![Geographic Performance](03_geographic_performance.png)

Evaluates revenue and gross profit across countries and regions, with a hierarchical geographic performance breakdown.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Power Query M Language
- Data Analysis Expressions (DAX)
- CSV datasets
- GitHub

## Dataset Overview

The project uses an AdventureWorks sample dataset supplied for analytical training.

The dataset covers sales transactions from January 1, 2021, to June 30, 2023.

The sales data was consolidated from three annual CSV files and connected to six supporting dimension tables.

| Table | Description |
|---|---|
| Sales | Transaction-level sales records |
| Calendar | Date dimension for time-based analysis |
| Customers | Customer information |
| Products | Product details, prices, and costs |
| ProductCategories | Product category classifications |
| ProductSubcategories | Product subcategory classifications |
| Territories | Geographic sales territories |

## Data Preparation

The following data preparation tasks were performed using Power Query:

- Combined multiple annual sales CSV files.
- Promoted and standardized column headers.
- Assigned appropriate data types.
- Validated date values using the correct regional format.
- Profiled data quality and identified potential errors.
- Standardized customer information.
- Removed unnecessary email address information.
- Resolved cyclic query references.
- Established refreshable data transformation queries.

## Data Modeling

![Data Model](data_model.png)

A snowflake schema was implemented with the Sales table serving as the central fact table.

Dimension tables were connected through one-to-many relationships with single-direction filtering.

The Calendar table was configured as a dedicated date table to support time intelligence calculations.

Calculated date columns include:

- Year
- Month
- Month Number
- Month Year
- Year Month Sort
- Week Start

## DAX Measures

A total of 15 DAX measures were developed for sales analysis, profitability assessment, time intelligence, and data validation.

### Core Business Measures

| Measure | Description |
|---|---|
| Total Revenue | Modeled revenue generated from product sales |
| Total Cost | Estimated cost of products sold |
| Gross Profit | Revenue less product cost |
| Gross Profit Margin | Gross profit as a percentage of revenue |
| Total Orders | Distinct number of sales orders |
| Total Units Sold | Total quantity of products sold |
| Average Selling Price | Average revenue per unit sold |

### Time Intelligence Measures

- Previous Month Revenue
- Previous Month Units Sold
- Previous Month Gross Profit
- Revenue MoM Growth
- Units Sold MoM Growth
- Gross Profit MoM Growth

### Validation Measures

- First Sales Date
- Last Sales Date

### Sample DAX Calculations

**Total Revenue**

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[OrderQuantity] * RELATED(Products[ProductPrice])
)
```

**Gross Profit**

```dax
Gross Profit =
[Total Revenue] - [Total Cost]
```

**Gross Profit Margin**

```dax
Gross Profit Margin =
DIVIDE([Gross Profit], [Total Revenue], 0)
```

**Previous Month Revenue**

```dax
Previous Month Revenue =
CALCULATE(
    [Total Revenue],
    PREVIOUSMONTH('Calendar'[Date])
)
```

**Revenue Month-over-Month Growth**

```dax
Revenue MoM Growth =
DIVIDE(
    [Total Revenue] - [Previous Month Revenue],
    [Previous Month Revenue]
)
```

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | 24,914,586.82 |
| Total Cost | 14,456,871.39 |
| Gross Profit | 10,457,715.43 |
| Gross Profit Margin | 41.97% |
| Total Orders | 25,164 |
| Total Units Sold | 84,174 |
| Average Selling Price | 295.99 |
| Reporting Period | January 2021 – June 2023 |

Results are presented without a currency symbol because the currency denomination of the supplied dataset has not been independently confirmed.

## Key Business Insights

### Revenue Performance

- The business generated approximately 24.91 million in modeled revenue and 10.46 million in gross profit.
- Revenue trends show substantial growth during the second half of 2022 and the first half of 2023.
- The overall gross profit margin was approximately 41.97%.

### Product Performance

- Bikes generated approximately 23.64 million in revenue, representing around 94.89% of total revenue.
- Accessories achieved the highest product category gross profit margin at approximately 62.84%.
- Mountain-200 bicycle variants dominated the top revenue-generating product rankings.
- Water Bottle - 30 oz. was the highest-volume product, with approximately 7,967 units sold.
- Road Bikes generated the highest gross profit among product subcategories.

### Geographic Performance

- The United States was the largest individual market by revenue and gross profit.
- Australia generated approximately 7.42 million in revenue, accounting for around 29.77% of total revenue.
- North America contributed approximately 9.71 million in revenue, making it the highest-revenue continent.
- North America also recorded the highest continental gross profit margin at approximately 42.46%.

## Business Recommendations

- Prioritize inventory availability for high-revenue bicycle models.
- Explore accessory bundling and cross-selling opportunities to capitalize on their higher profit margins.
- Monitor dependence on bicycle sales and evaluate opportunities to diversify revenue across other categories.
- Maintain strong sales coverage in the United States and Australia.
- Investigate lower-performing regions to determine potential market development opportunities.
- Regularly monitor month-over-month performance alongside revenue, sales volume, and profitability indicators.

## Interactive Report Features

- Dynamic KPI cards
- Weekly revenue trend analysis
- Month-over-month revenue comparisons
- Top N product rankings
- Category-level revenue distribution
- Hierarchical product and geographic matrices
- Conditional formatting for profitability
- Interactive year, country, and product category slicers
- Cross-filtering between visuals
- Detailed analytical tooltips

## Data Validation

A dedicated validation page was created to verify:

- Revenue, cost, and profit calculations
- Distinct order counts
- Total units sold
- Profit margin and average selling price
- Chronological month sorting
- Previous-month calculations
- Month-over-month growth
- Dataset reporting period

## Analytical Limitations

- Revenue and cost are calculated using product reference prices and costs rather than actual transaction-level selling prices.
- Gross profit does not account for all operating expenses or other adjustments.
- The 2023 dataset contains only January through June, so full-year comparisons require caution.
- Partial weeks may affect weekly revenue comparisons.
- The dataset is intended for educational and portfolio analysis.

## Skills Demonstrated

- Data cleaning and transformation
- Power Query and M language
- Fact and dimension table modeling
- Snowflake schema design
- DAX measure development
- Time intelligence calculations
- Interactive Power BI report design
- Data visualization
- Data validation
- Business intelligence and analytical storytelling

## Author

**Hanna Julia Javier**

BS Information Technology – Information Management

Aspiring Data Analyst

[GitHub Profile](https://github.com/hannajulia)

## Acknowledgment

This project was developed as an independent portfolio exercise using an AdventureWorks sample dataset provided for analytical training.
