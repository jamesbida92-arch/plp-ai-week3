# PLP AI Week 2 Assignment: Sales Data Cleaning and Analysis

## Project Overview

This project analyses one week of sales data from Mama Wanjiku's small shop (duka). The original sales data contained missing values, inconsistent product names, and prices stored as text.

The goal was to clean the data, analyse sales performance, create visualisations, and provide useful business insights.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GitHub

## Project Files

- `week2_sales.ipynb` – Jupyter notebook containing data cleaning, analysis, visualisations, and business insights.
- `clean_sales.csv` – Cleaned sales dataset.

## Data Cleaning

The following activities were completed:

1. Inspected the dataset using `shape`, `info()` and missing-value counts.
2. Removed extra spaces and corrected product name capitalisation.
3. Removed rows with missing product names.
4. Removed KES from prices and converted prices to integers.
5. Filled missing quantities using the median.
6. Checked for and removed duplicate rows.
7. Converted dates into datetime format.
8. Created `total` and `day` columns.

## Sales Analysis

The analysis answered four questions:

1. What was the total revenue for the week?
2. Which product generated the most revenue?
3. Which product sold the most units?
4. How much revenue came from M-Pesa versus Cash?

## Visualisations

Three charts were created:

- Revenue by Product
- Revenue by Payment Method
- Daily Revenue Over Time

## Business Insights

1. Unga generated the highest revenue, at KES 1,890.
2. Milk sold the most units, at 28 units.
3. M-Pesa generated KES 4,025, compared with KES 2,070 from Cash.

## Conclusion

The project demonstrates how Python can be used to clean, analyse, and visualise sales data. The findings help Mama Wanjiku understand her business performance and make better decisions about stock management and payment methods.

## Author

PLP AI Week 2 Assignment