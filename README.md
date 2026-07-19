Overview

This repository contains an Excel-based interactive dashboard built using PivotTables, PivotCharts, and slicers. It consolidates transactional sales data into a single view, enabling stakeholders to monitor revenue and profit performance, identify high-value customers, and track order fulfillment status across regions, categories, and time.

Key Metrics Tracked


Sum of Revenue – Total revenue generated across all transactions
Sum of Profit – Total profit earned across all transactions
Revenue by Region – Regional breakdown of revenue across East, North, South, and West
Profit by Category – Profit distribution across product categories A, B, C, and D
Category by Revenue Share – Percentage contribution of each category to total revenue
Revenue Trend Over Time – Monthly revenue trend across the reporting year
Top 10 Customers – Highest revenue-generating customers ranked in descending order
Order Status Analysis – Distribution of orders across Cancelled, Completed, and Pending statuses


Dashboard Features


Interactive slicers for Status, Sub-Category, Category, and Region to filter the entire report
Transaction date slicer for month-level filtering
Timeline control for filtering data by monthly periods within the year
State-level slicer for geographic filtering across all U.S. states in the dataset
Bar charts for revenue and profit breakdown by region and category
Donut chart for category-wise revenue share
Line chart for revenue trend across months
Bar chart ranking top 10 customers by revenue
Pie chart summarizing order status distribution


Data Fields Used

FieldDescriptionCustomer NameName of the customer associated with the transactionRegionSales region (East, North, South, West)StateU.S. state where the transaction occurredCategoryProduct category classification (A, B, C, D)Sub-CategoryProduct sub-category classification (Type1, Type2, Type3)Transaction DateDate on which the transaction occurredRevenueTotal revenue generated from the transactionProfitProfit earned from the transactionStatusOrder status (Cancelled, Completed, Pending)

Tools Used


Microsoft Excel – Dashboard design and layout
PivotTables – Data aggregation and summarization
PivotCharts – Visual representation of aggregated data
Slicers and Timeline – Interactive filtering controls


How to Use


Clone or download this repository.
Open the .xlsx file in Microsoft Excel.
Enable editing and refresh the PivotTables if connected to an updated data source.
Use the slicers (Status, Sub-Category, Category, Region, State) and the Transaction Date timeline to filter the dashboard.
Hover over chart elements for detailed data point values.


Potential Future Enhancements


Add year-over-year revenue and profit comparison
Include customer segmentation based on purchase frequency
Incorporate discount and margin analysis
Add forecasting for upcoming revenue trends


License

This project is intended for educational and portfolio demonstration purposes.

Author

Prepared as part of a data analytics portfolio project focused on Excel-based business intelligence reporting.
