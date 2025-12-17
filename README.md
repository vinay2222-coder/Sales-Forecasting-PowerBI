# 📊 Sales Performance & Forecasting Dashboard

## 📋 Project Overview
This comprehensive Power BI project transforms raw sales data into actionable business intelligence. The dashboard provides a high-level overview of sales performance across different dimensions (Category, State, Ship Mode) and utilizes advanced analytics for revenue forecasting.

## 🚀 Key Features

### 1. Executive Sales Overview
* **KPI Tracking:** Real-time visibility into **Total Sales ($2.3M)**, **Total Profit ($286K)**, **Total Quantity (38K)**, and **Average Delivery Time (4 Days)**.
* **Performance Trends:** Area charts illustrating **Year-over-Year (YoY)** growth for both sales and profitability to identify seasonal patterns.
* **Regional Analysis:** An interactive Map visual showcasing geographical distribution of sales and profit by State.

### 2. Product & Operational Deep-Dive
* **Sales by Category:** A Funnel chart identifying top-performing product segments (Technology, Furniture, Office Supplies).
* **Inventory Insights:** A Treemap for Sub-Category analysis to identify high-volume items.
* **Logistics Check:** Column charts analyzing sales by **Ship Mode** to evaluate supply chain preferences.

### 3. Predictive Analytics (Forecasting)
* **15-Day Sales Forecast:** A dedicated forecasting page using Time-Series models to predict future revenue.
* **Confidence Intervals:** Visualized upper and lower bounds to assist in risk management and inventory planning.
* **State-Wise Comparison:** Line and Stacked Column combo charts comparing regional performance metrics.

## 🛠️ Technical Implementation
* **Data Modeling:** Established a Star Schema with a centralized fact table and optimized dimension relationships.
* **DAX (Data Analysis Expressions):** Developed custom measures for time intelligence, including:
    * `Average Delivery Day = AVERAGE(DATEDIFF(OrderDate, ShipDate, DAY))`
    * `YoY Sales Growth = DIVIDE([Total Sales] - [Sales LY], [Sales LY])`
* **Power Query (M):** Performed ETL processes to clean data, handle null values, and format date hierarchies.
* **Forecasting:** Applied Exponential Smoothing models via the Power BI Analytics pane.

## 📁 Project Structure
* `Sales Forcasting Dashboard.pbix`: The primary Power BI file.
* `/Data`: Contains the `Sales_Forecast_Data.csv` used for the analysis.
* `/Screenshots`: High-resolution images of the Dashboard and Forecasting pages.

## 📈 Key Insights from the Data
1.  **Top Region:** California and New York represent the highest revenue drivers, with Technology being the leading category.
2.  **Seasonality:** Sales consistently peak in Q4 (November-December), suggesting a need for increased inventory during these months.
3.  **Efficiency:** Standard Class is the most used shipping method, but Second Class shows higher profitability per unit.

## 💻 How to Use
1.  Download the `.pbix` file.
2.  Ensure you have **Power BI Desktop** installed.
3.  Open the file to interact with the slicers and filters (Category, State, and Date).
