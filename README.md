# Coffee Shop Dashboard
![Coffe_Shop_Projects_2](https://github.com/user-attachments/assets/260fc692-aaca-458c-9866-d64268dc97ab)
## Project Background
This project focuses on analyzing a coffee shop’s sales data from a fictitious café in New York City. The goal is to transform raw transaction data into actionable insights using Excel PivotTables and PivotCharts. By visualizing revenue trends and product performance, this dashboard helps managers make informed decisions to improve operations and increase sales.
## Data Structure
The dataset contains transaction-level records, including: <a href = "https://github.com/mizanur-analytics/coffee-shop-dashboard-excel/blob/main/Coffee%20Shop%20Sales.xlsx">coffee-shop-sales</a>
- **Transaction Date & Time** – date and hour of the purchase
- **Product Name & Category** – details of items sold
- **Quantity & Price** – number of items purchased and their unit price
- **Location** – store location
Additional calculated fields were added:
- **Revenue** = `Price * Quantity`
- **Month** and **Day of Week** (text labels)
- **Hour** extracted from transaction time
## Key Questions
- What are the overall sales trends by month, day of week, and hour of day?
- Which products and product categories generate the most revenue and transactions?
- How do sales vary across different store locations?
- Are there patterns that can help optimize inventory or marketing strategies?
## Process

**Step 1: Data Preparation**
- Conducted data QA and profiling to identify missing or inconsistent values
- Created calculated columns for revenue, month, day, and hour

**Step 2: Data Exploration with PivotTables**
- Revenue by month
- Transactions by day of week and hour
- Transactions by product category
- Top 15 products by transactions and revenue

**Step 3: Dashboard Construction**
- PivotCharts for visual analysis
- Interactive dashboard layout combining multiple charts
- Slicer for store location filtering
- Final formatting for clarity and professionalism
## Dashboard
The dashboard includes:
- **Line Chart:** Revenue trends by month
- **Column Charts:** Transactions by day of week and hour
- **Bar Chart:** Transactions by product category
- **Top Products Table:** Top 15 products by transactions and revenue
- **Slicer:** Filter by store location for dynamic analysis
![Coffe_Shop_Projects_1](https://github.com/user-attachments/assets/e426602c-843b-43e4-9f80-b019f479d69e)
![Coffe_Shop_Projects_2](https://github.com/user-attachments/assets/f57eddcd-1605-4c67-8fc4-c6b7504ac8c4)
![Coffe_Shop_Projects_3](https://github.com/user-attachments/assets/9bea5716-cdae-460c-b7c0-a9f62c4ce2b5)
## Executive Summary

**Overview of Findings:**
- Monthly revenue peaks in November and December
- Afternoon hours (1 PM – 4 PM) see the highest transactions
- Coffee and pastries are top-selling categories

**Sales Trends:**
- Morning rush shows high volume but lower revenue per transaction
- Weekends show higher sales in pastry items compared to weekdays

**Product Performance:**
- Top 15 products account for ~60% of total transactions
- Specialty drinks have the highest revenue per item
## Project Insights
- **Quantified Value:** Identified high-value products and peak sales times for targeted promotions
- **Business Metric Impact:** Optimized staffing, inventory planning, and marketing campaigns
- **Trend Story:** Sales patterns follow seasonal trends, day-of-week cycles, and hourly peaks
## Final Conclusion / Recommendations
- Focus marketing efforts on peak hours and high-margin products
- Stock top-performing items more heavily during weekends and afternoon peaks
- Introduce promotions on slow-moving items during off-peak hours
- Use the dashboard regularly to monitor sales trends and adjust operations proactively
