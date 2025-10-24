# 📊 Sales Dashboard - Power BI

This repository contains an interactive Power BI dashboard designed to visualize and analyze sales performance across multiple dimensions including country, category, sub-category, and shipping mode.

## 🔍 Features

- **KPIs**: Total Sales, Orders, Customers, Profit, and Profit Margin
- **Charts**:
  - Pie & Donut Charts: Sales and Profit by Country & Category
  - Bar Chart: Total Sales by Category
  - Line Chart: Sales & Profit Trend Over Time
  
  - Pie Chart: Sales and Profit by Ship Mode
- **Filters**: Country, Category, Order Date, Region, Segment, and more
   DAC Formulas:
- Total Sales = SUM('Superstore'[Sales])
- Total Orders = DISTINCTCOUNT('Superstore'[Order ID])
- Total Quantity = SUM('Superstore'[Quantity])
- Avg Order Value = DIVIDE([Total Sales], [Total Orders])
- Profit Margin % = DIVIDE([Profit], [Total Sales])
- Total Customers = DISTINCTCOUNT('Superstore'[Customer ID])
- Total Discount = SUM('Superstore'[Discount])

## 📁 Files Included

- `sales_dashboard.pbix`: Main Power BI dashboard file
- `README.md`: Project documentation
- `screenshots/`: Visual previews of the dashboard 
- `data/`: Sample datasets used for demo 

## 🚀 How to Use

1. Download the `.pbix` file
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/)
3. Explore the dashboard and apply filters to interact with the data

## 📌 Purpose

This dashboard was built to demonstrate effective data visualization techniques for sales analytics. It can be adapted for retail, e-commerce, or B2B sales teams to monitor performance and make data-driven decisions.


