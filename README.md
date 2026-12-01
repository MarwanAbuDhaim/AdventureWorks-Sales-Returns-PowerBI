# 🚲 Adventure Works Cycles — Sales, Returns & Profitability Analytics (Power BI)

## 📌 Project Overview
An interactive Power BI reporting solution for **Adventure Works Cycles** designed to track sales performance, product return rates, regional trends, and dynamic profit sensitivity across products and time.

## 📊 Dashboard & Model Highlights
* **Executive Summary:** Monitors monthly revenue, orders, returns, and return rate alongside category/sub-category breakdowns, monthly performance tables, and geographic distribution across continents.
* **Product Details & What-If Analysis:** Tracks product-level orders and revenue against targets, weekly returns, weekly profit trends with forecasting, and a dynamic **Price Adjustment (%)** parameter comparing total profit vs. adjusted profit.
* **Data Modeling & DAX Measures:** Built on a structured star/snowflake-style schema (`Sales`, `Returns`, `Calendar_Lookup`, `Customers_Lookup`, `Territories_Lookup`, `Product_Lookup`, `Product_Subcategory_Lookup`, `Product_Category_Lookup`) paired with a dedicated measures table (`A Measure Table`) including rolling metrics (`10-day Rolling Revenue`, `90-day Rolling Profit`) and share/return indicators.

## 🖼️ Visual Preview

### Executive Summary
![Executive Summary](images/executive-summary.jpg)

### Product Details & Price Sensitivity
![Product Details](images/product-details.png)

### Data Model
![Data Model](images/data-model.png)

## 🛠️ Tools & Techniques
* **Power BI Desktop**
* **DAX** (What-If Parameters, Rolling Calculations, Share/Return Measures, KPI Comparisons)
* **Data Modeling** (Fact & Lookup Tables, Dedicated Measure Table)
