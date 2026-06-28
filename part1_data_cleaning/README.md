Part1-Order Data Cleaning and Analysis Project

1.Problem Summary

The objective of this project was to clean, validate, and analyze an order dataset. The dataset contained missing values, duplicate records, invalid discounts, and order status issues. Data quality checks were performed, business rules were applied, and summary reports were generated to support business decision-making.

2.Dataset Description

The dataset contains order-level transactional data, including:

Order ID
Order Date
Ship Date
Customer Name
Region
Category
Sub-Category
Customer Segment
Ship Mode
Quantity
Unit Price
Discount
Sales
Cost
Order Status

The dataset was provided as an Excel workbook and required cleaning before analysis.

3.Tools Used
Microsoft Excel
Pivot Tables
Excel Formulas
GitHub
Visual Studio Code.

4.Cleaning Steps Performed
Standardized date formats to YYYY-MM-DD.
Removed leading and trailing spaces from customer names.
Identified and handled missing values.
Filled missing regions with "Unknown".
Filled missing ship modes with "Unknown".
Treated eligible missing discounts as 0.
Identified invalid discount values.
Identified duplicate records.
Flagged duplicate order IDs for review.
Flagged records where ship date occurred before order date.
Created calculated fields:
cleaned_discount
calculated_sales
calculated_profit
profit_margin
shipping_delay_days
order_month
order_year
data_quality_flag.

5.Business Rules Applied
Missing region values were replaced with "Unknown".
Missing ship mode values were replaced with "Unknown".
Missing discount values were treated as 0 only when related sales fields were valid.
Negative discounts were flagged as invalid.
Discounts outside the allowed range were flagged as invalid.
Cancelled orders were excluded from completed sales summaries.
Failed payment orders were excluded from completed sales summaries.
Refunded orders were retained and separately summarized.
Records with ship dates earlier than order dates were flagged as invalid.
Exact duplicate records were removed.
Conflicting duplicate order IDs were retained and flagged for review.

6.Summary of Data Quality Issues Found

The following issues were identified and reviewed:

Missing region values
Missing ship mode values
Missing discount values
Invalid discount values
Duplicate records
Duplicate order IDs
Ship date before order date records
Cancelled orders
Failed payment orders
Refunded orders

Detailed counts are available in data_quality_report.xlsx.

7.Summary of Final Pivot Reports

The following pivot summaries were created:

Sales and Profit by Region
Sales and Profit by Category and Sub-Category
Order Count by Ship Mode
Profit Margin by Customer Segment
Refunded/Cancelled/Failed Orders by Region
Monthly Sales Trend

Sorting and filtering were applied where appropriate.

8.Key Business Insights
Certain regions contributed a larger share of total sales and profit.
Profitability varied across categories and sub-categories.
Customer segments showed different average profit margins.
Some ship modes were used more frequently than others.
Refunded, cancelled, and failed orders impacted overall order performance.
Monthly sales trends revealed fluctuations in sales activity over time.

9.Assumptions and Limitations
Assumptions
Missing discount values were treated as 0 only when supporting sales information was valid.
Invalid discounts were flagged instead of automatically corrected.
Cancelled, failed, and refunded orders remained in the dataset for audit purposes.
Limitations
Analysis depends on the quality of the source dataset.
Business rules were applied based on assignment requirements.
Some flagged records may require manual business review.

10.Screenshots Included

The repository contains the following screenshots:

raw_data_preview.png
cleaned_data_preview.png
pivot_summary_1.png
pivot_summary_2.png

These screenshots provide evidence of the data cleaning and reporting process.