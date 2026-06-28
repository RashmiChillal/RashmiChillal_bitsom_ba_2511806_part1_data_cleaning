# Data Cleaning Log

## Business Rules Applied

### 1. Missing Region

* Records with missing region values were updated to `Unknown`.
* The number of affected records was captured in the data quality report.

### 2. Missing Ship Mode

* Records with missing ship_mode values were updated to `Unknown`.
* The number of affected records was captured in the data quality report.

### 3. Missing Discount

* Missing discount values were replaced with `0` only when all other sales-related fields (such as quantity and unit price) were present and valid.
* Records with insufficient sales information were flagged for review.

### 4. Negative Discount

* Discount values below `0` were considered invalid.
* These records were flagged as `Invalid` in the data_quality_flag column.

### 5. Discount Above Allowed Range

* Discount values above the accepted range were considered invalid.
* These records were flagged as `Invalid` in the data_quality_flag column.

### 6. Cancelled Orders

* Cancelled orders were retained in the cleaned dataset for audit purposes.
* They were excluded from completed sales summaries and performance reporting.

### 7. Failed Payments

* Orders with failed payment status were retained in the dataset.
* They were excluded from completed sales summaries and performance reporting.

### 8. Refunded Orders

* Refunded orders were retained in the dataset.
* A separate pivot summary was created to analyze refunded orders by region.

### 9. Ship Date Before Order Date

* Records where ship_date occurred before order_date were identified as invalid shipping records.
* These records were flagged as `Invalid` in the data_quality_flag column.

### 10. Duplicate Records

* Exact duplicate rows were removed from the cleaned dataset.
* Duplicate Order IDs were identified and flagged for review.

## Additional Transformations

* Standardized date fields to YYYY-MM-DD format.
* Removed leading and trailing spaces from customer names.
* Created the following calculated fields:

  * cleaned_discount
  * calculated_sales
  * calculated_profit
  * profit_margin
  * shipping_delay_days
  * order_month
  * order_year
  * data_quality_flag

## Assumptions

* Missing discount values were treated as 0 only when related sales fields were complete and valid.
* Discount values outside the valid range were not corrected automatically and were instead flagged.
* Cancelled, Failed, and Refunded orders were excluded from completed sales summaries but retained for analysis and reporting.
