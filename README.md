# Cleaning & Analyzing E-Commerce Sales

Turn a messy 2-year order export into clean data and a revenue story leadership can act on.

## Business question
You've just joined **Northwind Office Co.**, an online seller of office equipment, as a junior data analyst.
The Head of Sales wants to know how revenue has trended over the last two years, which regions and products drive it,
and whether the business grew in 2024. The only data available is a raw export from the order system — and the
data engineering team warned you it's messy.

## Data
- Source: synthetic dataset (retail_sales.csv) modeled on real-world industry data
- Key fields: order_id, order_date, customer_id, region, category, product

## Tools
Python (pandas, matplotlib)

## Approach
1. **Prepare** – Load and inspect the data
2. **Process** – Remove duplicate rows
3. **Process** – Convert unit_price from text to numbers
4. **Process** – Standardize region names
5. **Process** – Handle missing quantities
6. **Process** – Fix dates and calculate revenue
7. **Analyze** – Monthly revenue trend
8. **Analyze** – Revenue by region and category
9. **Analyze** – Top 5 products
10. **Analyze** – Year-over-year growth
11. **Share / Act** – Share your findings

## Key findings
- _Finding 1 (with a number)_
- _Finding 2 (with a number)_
- _Finding 3 (with a number)_

## Recommendations
- _What should the business do?_

## Next steps
- Add a customer analysis: repeat-purchase rate and RFM (recency, frequency, monetary) segments.
- Calculate average discount by category and test whether discounts actually increase quantity.
- Write the cleaning steps as a reusable function and add simple data-quality assertions.
