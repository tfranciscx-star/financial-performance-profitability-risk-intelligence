# Financial Performance & Profitability Risk Intelligence

## Overview

This project evaluates financial performance, profitability, and business risk using Excel, SQL, Power BI, and DAX.

Using a dataset containing over 700 financial records and $118.7M in sales, I analyzed revenue, costs, discounts, profit margins, products, customer segments, and geographic performance to identify profitability risks, uncover opportunities for improvement, and support strategic decision-making.

## Dashboard Preview

### 1. Executive Overview

![Executive Overview](PowerBI/Screenshots/01_Executive_Overview.png)

### 2. Product Performance

![Product Performance](PowerBI/Screenshots/02_Product_Performance.png)

### 3. Market Performance

![Market Performance](PowerBI/Screenshots/03_Market_Performance.png)

## Business Questions

- Which products generate the highest profitability?
- Which business segments are underperforming, and what factors may be contributing to their performance?
- Are discounts contributing to declining profit margins?
- Which countries generate the strongest financial performance?
- Does higher revenue necessarily translate into higher profitability?
- What trends exist in profitability over time?
- Where are the greatest profitability risks concentrated?

## Dataset

This project utilizes Microsoft’s Financial Sample dataset in Excel format, which contains financial records across multiple products, customer segments, countries, and reporting periods.

The dataset includes:

- Sales and gross sales
- Cost of goods sold (COGS)
- Profit
- Discounts
- Units sold
- Product
- Customer segment
- Country
- Date

[View Excel Dataset](Excel/)

[Original Dataset Source](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download)

## Tools & Technologies

- SQL — Data querying, aggregation, and financial analysis
- Power BI — Interactive dashboards and financial reporting
- DAX — Calculated measures, financial KPIs, and performance indicators
- Microsoft Excel — Source dataset

## Key Findings

- The business generated $118.7M in sales and $16.9M in profit, representing an overall profit margin of 14.23%.
- Enterprise was the only segment operating at a loss, indicating that revenue generation across all segments did not necessarily translate into profitability.
- The Enterprise-Velo combination recorded a loss of $84.8K, with a COGS-to-sales ratio of 102.37%, indicating that the cost of goods sold exceeded the revenue generated.
- Higher discounts were generally associated with weaker profitability. However, discounts were not the sole contributor to losses, highlighting the importance of examining pricing and product costs.
- Month-over-month analysis revealed significant fluctuations in profitability, highlighting the need to better understand the factors influencing financial performance over time.

## Strategic Recommendations

### 1. Prioritize Profitable Growth Over Revenue Growth

Although the business generated $118.7M in sales, not all customer segments contributed positively to overall profitability. Enterprise was the only segment operating at a loss, suggesting that increasing sales within this segment without addressing its existing profitability issues could result in further losses.

I recommend that management evaluate segment performance based on profit contribution rather than revenue alone. Resources should be allocated with greater consideration for products and segments that generate sustainable margins, while establishing profitability targets for underperforming segments.

### 2. Address the Enterprise-Velo Cost Structure

The Enterprise-Velo combination presents a significant profitability concern, with a COGS-to-sales ratio of 102.37% and a loss of $84.8K. For every $100 generated in sales, approximately $102.37 is spent on the cost of goods sold, before accounting for additional operating expenses.

Assuming COGS remains unchanged, revenue would need to increase by approximately 2.37% just to achieve gross break-even. To achieve a 10% gross profit margin, revenue would need to increase by approximately 13.74%, or COGS would need to decrease by approximately 12.08% if revenue remains unchanged.

Management should evaluate whether pricing adjustments, cost reductions, or changes in discount practices could realistically achieve these targets. If sustainable profitability cannot be achieved, management should consider reducing its exposure to this product within the Enterprise segment, considering customer relationships and the costs associated with discontinuing the offering.

### 3. Establish Profitability-Based Discount Policies

While higher discounts were associated with weaker profitability, the analysis suggests that discounts alone do not explain the losses experienced by the business.

Rather than applying a general discount strategy across all products and customer segments, I recommend establishing discount thresholds based on existing product margins and cost structures.

Management should also assess how much additional sales volume would be required to compensate for the profit lost through discounting. An increase in sales does not necessarily justify a discount if the business ultimately generates less profit.

### 4. Evaluate Market Performance Beyond Revenue

A market generating high sales revenue is not necessarily the most financially attractive market. Differences in product mix, customer segments, pricing, and discounts may result in some markets generating substantial revenue but contributing less to overall profit.

I recommend comparing each country’s share of total revenue with its share of total profit to identify markets where profitability is disproportionate to sales performance.

This would allow management to make more informed decisions regarding market expansion, pricing strategies, and resource allocation, rather than prioritizing markets based solely on revenue generation.

### 5. Strengthen Financial Performance Monitoring

The fluctuations in monthly profitability highlight the importance of understanding why financial performance changes over time, rather than simply monitoring whether profit increases or decreases.

I recommend conducting monthly variance analysis to assess how changes in sales volume, pricing, discounts, product mix, and costs influence profitability.

Establishing performance thresholds for profit margins, COGS-to-sales ratios, and discount levels would also help management identify emerging profitability risks and take corrective action before they develop into sustained financial losses.

## Dashboard Features

The Power BI report consists of three interconnected analytical pages designed to evaluate financial performance from an executive, product, and market perspective.

### 1. Executive Overview

- Financial KPI scorecards for sales, profit, and profitability
- Overall financial performance monitoring
- Customer segment performance and profitability analysis
- Revenue and profit trend analysis
- Month-over-month financial performance assessment
- Identification of underperforming business segments
- Interactive filtering across financial dimensions

### 2. Product Performance

- Product-level revenue and profit analysis
- Product profitability and margin comparisons
- Cost of goods sold analysis
- Discount and profitability assessment
- Identification of loss-generating product and segment combinations
- Comparison of product performance across customer segments
- Identification of product-level profitability risks

### 3. Market Performance

- Geographic financial performance analysis
- Country-level revenue, profit, and margin comparisons
- Geographic visualization of market performance
- Identification of the lowest-margin market
- Comparison of market profitability and revenue contribution
- Financial performance benchmarking across countries
- Identification of geographic profitability risks

### Interactive & Analytical Capabilities

- Dynamic financial KPIs using DAX
- Interactive filters and slicers
- Cross-dimensional financial analysis
- Comparative performance analysis
- Visual identification of underperforming areas
- Executive-level financial reporting and decision support

## Skills Demonstrated

### Finance & Strategy

- Financial Performance Analysis
- Profitability and Margin Analysis
- Financial Risk Assessment
- Break-Even Analysis
- Financial Sensitivity Analysis
- Cost Structure Analysis
- Strategic Financial Decision Support
- Business Performance Evaluation

### Data & Business Analytics

- SQL Querying and Data Analysis
- Business Intelligence
- DAX and KPI Development
- Power BI Dashboard Development
- Financial Data Visualization
- Trend Analysis
- Analytical Problem-Solving
- Data Storytelling

## Repository Structure

- [Excel](Excel/) — Original financial dataset
- [SQL](SQL/) — SQL queries and financial analysis
- [PowerBI](PowerBI/) — Interactive Power BI report and dashboard screenshots

## Limitations

The analysis is based on a sample financial dataset and does not include detailed operating expenses, customer acquisition costs, cash flow information, or external market conditions.

The profitability measures primarily reflect gross profitability rather than net income. Relationships identified between discounts, costs, and profitability indicate associations and do not necessarily establish causation.

The break-even and margin improvement calculations are illustrative scenarios based on constant revenue or cost assumptions and do not account for changes in demand or production volume.

## Author

**Tori-Ann Francis**

MBA Candidate | Business Management | Business Analytics & Information Technology
