# Power BI Superstore Sales Dashboard

This project is an interactive Power BI dashboard created using the **Superstore Sales Dataset (Kaggle)**.  
It visualizes sales, profit, and order trends across categories, regions, and time.

---

## 📊 Dashboard Pages

### 🟣 Page 1: Executive Overview
- **KPI Cards:** Sales, Profit, Orders, Average Order Value, Profit Margin  
- **Line Chart:** Sales trend by Month-Year  
- **Area Chart:** Profit trend by Month-Year  
- **Treemap:** Sales by Category and Sub-Category  
- **Map:** Regional Sales and Profit distribution  

### 🟠 Page 2: Product & Customer Insights
- **Bar Chart:** Top 10 products by sales  
- **Pie/Donut Chart:** Sales share by region or category  
- **Column Chart:** Profit by segment or shipping mode  
- **Cards:** Total Customers, Total Quantity, etc.  

---

## 🧮 DAX Measures Used
```DAX
Total Sales = SUM(Sales)
Total Orders = DISTINCTCOUNT(Order ID)
Avg Order Value = DIVIDE([Total Sales], [Total Orders])
Profit Margin = DIVIDE(SUM(Profit), [Total Sales])
