E-Commerce Sales & Customer Intelligence Dashboard
Power BI | Power Query | DAX | Business Intelligence | Customer Analytics
📊 Project Overview

This project presents an interactive Power BI business intelligence report developed using the Online Retail II dataset from the UCI Machine Learning Repository.

The analysis covers historical e-commerce transactions from December 2009 to December 2011.

The objective is to analyze sales performance, customer purchasing behavior, product demand, geographic revenue distribution, and customer value through RFM segmentation.

🎯 Business Objectives
Analyze revenue and order trends over time.
Evaluate customer purchasing patterns.
Identify high-value customer segments.
Understand geographic revenue concentration.
Identify top-performing products.
Support data-driven business recommendations.
🛠️ Tools & Technologies
Power BI Desktop: Interactive dashboard development
Power Query: Data cleaning and transformation
DAX: KPI calculations and customer segmentation
Microsoft Excel: Source dataset format
GitHub: Project documentation and portfolio presentation
📂 Dataset

Dataset: Online Retail II
Source: UCI Machine Learning Repository
Period: December 2009–December 2011
Original records: 1,067,371 transaction lines

The dataset includes invoice identifiers, product codes, descriptions, quantities, transaction dates, prices, customer identifiers, and countries.

Dataset reference: https://archive.ics.uci.edu/dataset/502/online+retail+ii

🧹 Data Preparation

Data preparation was performed using Power Query.

Key activities included:

Imported and appended the two yearly datasets.
Standardized column data types.
Examined missing customer identifiers and product descriptions.
Identified cancellation transactions.
Classified zero-priced and negative-priced records.
Created transaction-level revenue calculations.
Separated qualifying sales from cancellations and review records.
Prepared a customer-analysis dataset containing identifiable customers.
Created preliminary merchandise classifications for product analysis.

Methodology note: Revenue calculations represent qualifying positive sales before deducting cancellations or returns. Customer-level analysis excludes records without identifiable customer IDs.

📈 Key Performance Indicators
KPI	Result
Qualifying Sales Revenue	£20.97M
Total Orders	40,077
Unique Customers	5,878
Average Order Value	£523.31
Repeat Purchase Rate	72.39%
📊 Dashboard Pages
1. Executive Sales Overview

Includes:

Revenue and order KPIs
Monthly revenue and order-volume trends
Customer purchase behavior
Geographic revenue distribution
Interactive Year and Country filters
2. Customer Segmentation & Behavior Analysis

Includes:

RFM customer segmentation
Customer distribution by segment
Revenue contribution by customer segment
Purchase frequency versus customer spending
3. Product & Market Intelligence

Includes:

Top 10 merchandise-candidate products by revenue
Product demand versus revenue analysis
Top 10 countries by revenue
👥 RFM Customer Segmentation

## Dashboard Preview

### 1. Executive Dashboard

![Executive Dashboard](01_Executive_Dashboard.png)

### 2. Customer Segmentation & Behavior Analysis

![Customer Segmentation](02_Customer_Segmentation.png)

### 3. Product & Market Intelligence

![Product and Market Intelligence](03_Product_Market_Intelligence.png)

Customers were evaluated using:

Recency: Days since their most recent qualifying purchase
Frequency: Number of distinct qualifying invoices
Monetary: Total qualifying purchase revenue

Custom RFM scoring rules were used to classify customers.

Customer Segment	Customers
Champions	1,348
Loyal Customers	845
Potential Loyalists	763
At-Risk High-Value	266
Other Customers	2,656
Total	5,878

RFM segmentation represents a historical snapshot of the complete reporting period rather than dynamically recalculated segments.

💡 Key Business Findings

1. Customer revenue concentration

Champions represent approximately 22.9% of identifiable customers but contribute approximately £12.22M in qualifying revenue.

2. Geographic concentration

The United Kingdom contributes approximately 85% of qualifying sales revenue.

3. Repeat purchasing

Approximately 72.39% of identifiable customers placed purchases on more than one distinct qualifying invoice during the reporting period.

4. Product performance

Product revenue and units sold vary substantially, highlighting differences in sales volume and average selling prices.

💼 Business Recommendations
Investigate opportunities to retain high-value customers.
Examine purchasing patterns among occasional customers.
Evaluate potential opportunities in international markets.
Investigate product-level differences in revenue and sales volume.
Monitor customer purchasing patterns over time.

These recommendations are exploratory and do not represent measured outcomes of business interventions.

⚠️ Project Limitations
The dataset represents historical transactions, not current business performance.
Customer analysis excludes transactions with missing customer identifiers.
Revenue metrics represent qualifying positive sales, not net revenue after returns.
Product classification uses preliminary rules and may require further validation.
The dataset does not contain product costs, so profit margins cannot be calculated reliably.
RFM segments are calculated using the complete historical dataset.
📌 Project Purpose

This project was developed as a practical business intelligence portfolio project to demonstrate skills in data preparation, DAX, data modeling, customer analytics, and interactive dashboard development.
