## 🚴 Adventure Works Cycles — Power BI Dashboard
A business intelligence dashboard built in Microsoft Power BI for Adventure Works Cycles, a small American bicycle company. The report provides executive-level insights into revenue, profit, orders, and product performance.

<img width="1314" height="733" alt="image" src="https://github.com/user-attachments/assets/cee6c139-4088-4766-8210-4a35f32298dd" />

## 📊 Project Overview
This Power BI project analyzes sales and operational data for Adventure Works Cycles. It enables business stakeholders to monitor KPIs, track trends over time, and explore product and regional performance — all in a single interactive report.

## ✨ Key Features
KPI Cards — At-a-glance metrics for Total Revenue ($24.91M), Total Profit ($10.46M), Total Orders (25K), and Return Rate (2.17%)
Revenue & Profit Trend Line Chart — Total Revenue, Total Profit, and Total Cost tracked by Year, Quarter, Month, and Day with a dynamic date slider
Orders by Category (Treemap) — Breakdown of orders across Accessories, Bikes, and Clothing, segmented by gender (M/F)
Orders by Continent (Donut Chart) — Geographic distribution across North America (46%), Europe (30.09%), and Pacific (23.91%)
Top 10 Products Table — Ranked by Total Orders with conditional-formatted Return Rate highlighting
Monthly KPI Trackers — Monthly Revenue, Orders, and Returns with goal comparisons and % variance (e.g., Revenue +44.22% vs. goal)
Interactive Slicers — Filter by Month, Year, and Continent for dynamic cross-report filtering
Map Visual — Geographic order distribution (separate page)

## 🗂️ Data Sources
## Source                    Format                   Description
Sales Data                  .xlsx / .csv              Transaction-level order records
Product Data                .xlsx                     Product catalog and pricing
Customer Data               .csv                      Customer demographics
Calendar Table              Calculated (DAX)          Date dimension for time intelligence
Database Tables             SQL (via connector)       Additional relational data pulled directly via SQL queries

## 🛠️ Tools & Technologies
Microsoft Power BI Desktop — Report authoring and publishing
Microsoft Excel — Source data preparation and exploration
CSV Files — Flat file data ingestion
SQL / Database Connector — Direct query and import from relational database
DAX (Data Analysis Expressions) — Calculated columns, measures, and KPIs
Power Query (M Language) — Data transformation and cleaning

## 📐 Data Model
The report is built on a star schema with a central fact table surrounded by dimension tables:
Fact_Sales
   ├── Dim_Product
   ├── Dim_Customer
   ├── Dim_Territory (Region / Continent)
   └── Dim_Calendar
Relationships are managed in Power BI's Model View with appropriate cardinality (many-to-one) and cross-filter directions.

## 📈 DAX Measures (Examples)
Total Revenue = SUMX(Sales, Sales[OrderQuantity] * RELATED(Products[ProductPrice]))

Total Profit = [Total Revenue] - [Total Cost]

Return Rate = DIVIDE([Total Returns], [Total Orders], 0)

Monthly Revenue = 
CALCULATE([Total Revenue], DATESMTD('Calendar'[Date]))

## 🚀 Getting Started
Clone or download this repository
Open AdventureWorks.pbix in Power BI Desktop
If prompted, update data source paths to match your local file locations:

Go to Home → Transform Data → Data Source Settings

Refresh the data model (Home → Refresh)
Interact with slicers and visuals to explore the report

Note: SQL-connected tables may require valid database credentials. Update the connection string under Data Source Settings if needed.

## 📌 Insights Highlighted
December 2016 was a strong month — Revenue hit $1.64M, beating the $1.13M goal by +44.22%
Water Bottle - 30 oz. is the top-selling product with 1,696 orders
North America leads in orders at 46% of total volume
The Sport-100 Helmet (Blue) has the highest return rate among top products at 3.56%
Accessories drive the highest order volume across both male and female segments

## 📄 License
This project uses the publicly available Adventure Works sample dataset provided by DigiSkills for educational and demonstration purposes.
