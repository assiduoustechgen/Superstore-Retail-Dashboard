# 📊 Retail Sales Intelligence Dashboard

![Dashboard Preview](dashboard_screenshot.png)

## 🚀 Project Overview
This project is an end-to-end Business Intelligence solution designed to analyze 4 years of retail sales data. The goal was to transform raw transaction records into actionable insights regarding **Year-Over-Year (YoY) growth**, **seasonality trends**, and **product performance**.

## 💼 Business Problem
The stakeholders required a consolidated view to answer critical questions:
1.  **Growth:** Is the business growing sustainably compared to the previous year?
2.  **Seasonality:** Which months drive the highest revenue spikes?
3.  **Product Strategy:** Which sub-categories are the primary revenue drivers?

## 🛠️ Technical Implementation
This dashboard was built using **Power BI** with a focus on data modeling and DAX engineering.

### 1. Data Transformation (ETL)
* Used **Power Query** to normalize a flat CSV file into a **Star Schema**.
* Created specific Dimension tables (`Dim_Customer`, `Dim_Product`) and a Fact table (`Fact_Sales`) to optimize query performance and reduce redundancy.

### 2. Data Modeling
* Established **One-to-Many relationships** between Dimension and Fact tables.
* Developed a dedicated **Date Table** using DAX to handle Time Intelligence functions and fix calendar gaps.

### 3. DAX Engineering
Implemented complex measures to calculate dynamic KPIs:
* **Time Intelligence:** `Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Dim_Date'[Date]))`
* **Growth Metrics:** `Sales YoY % = DIVIDE([Total Sales] - [Sales PY], [Sales PY])`

## 💡 Key Findings
* **Strong Growth:** The business is showing a positive YoY growth trend of **20%+** in the latest quarter.
* **Seasonality:** Sales consistently peak in **Q4 (Nov-Dec)**, indicating a high dependency on holiday shopping trends.
* **Top Performers:** 'Phones' and 'Chairs' are the highest revenue-generating sub-categories.

## 📂 Files Included
* `Retail_Sales_Analysis.pbix`: The complete Power BI file with data model and measures.
* `dashboard_screenshot.png`: Static preview of the final dashboard.
