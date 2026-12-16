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

# HR Attrition Executive Dashboard (Tableau)

Build an interactive dashboard that shows leadership who is leaving, where, and why.

## Business question
The CHRO of **Apex Manufacturing** says turnover is "too high" but has no visibility into it.
They want a **one-page dashboard** answering: How many people are leaving? Which departments and groups are most affected?
What factors are associated with leaving?

## Data
- Source: synthetic dataset (hr_employees.csv) modeled on real-world business data
- Key fields: employee_id, department / job_role, age / age_band, years_at_company / hire_date, monthly_income, overtime

## Tools
Tableau Public

**Live dashboard:** https://public.tableau.com/views/HRAttritionExecutiveDashboardPractice/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Approach
1. **Prepare** – Install Tableau Public and connect to the data
2. **Analyze** – Create calculated fields and a KPI card
3. **Analyze** – Attrition by department
4. **Analyze** – Overtime vs. attrition
5. **Analyze** – Heat map: age band × job satisfaction
6. **Analyze** – Pay: leavers vs. stayers
7. **Analyze** – Map of leavers by state
8. **Share** – Assemble the dashboard
9. **Share** – Publish to Tableau Public

## Key findings
- _Finding 1 (with a number)_
- _Finding 2 (with a number)_
- _Finding 3 (with a number)_

## Recommendations
- _What should the business do?_

## Next steps
- Add a parameter that lets users switch the heat map's column between job satisfaction, work-life balance and travel.
- Create a tenure cohort chart using hire_date.
- Add a 'what-if' parameter estimating savings if overtime attrition dropped to the company average.
# Sales Performance Dashboard with LODs (Tableau)

Use your cleaned retail data to build a KPI dashboard with trends, a Top-N parameter and LOD expressions.

## Business question
Northwind's leadership loved your Python analysis and now wants a **self-serve dashboard** they can
check every Monday. It should show headline KPIs, the monthly trend vs. last year, where revenue comes from,
the top products, and how loyal customers are.

## Data
- Source: synthetic dataset (retail_sales_clean.csv) modeled on real-world business data
- Key fields: order_id, order_date, customer_id, region / category / product, quantity / unit_price / discount, revenue

## Tools
Tableau Public

**Live dashboard:** https://public.tableau.com/views/DataSciencePractice_17972900338100/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Approach
1. **Prepare** – Connect and build headline KPIs
2. **Analyze** – Average order value
3. **Analyze** – Monthly trend and YoY growth
4. **Analyze** – Region × category highlight table
5. **Analyze** – Top N products with a parameter
6. **Analyze** – Customer loyalty with an LOD expression
7. **Share** – Assemble and polish the dashboard
8. **Share** – Publish and describe

## Key findings
- _Finding 1 (with a number)_
- _Finding 2 (with a number)_
- _Finding 3 (with a number)_

## Recommendations
- _What should the business do?_

## Next steps
- Add a profit column (assume margins per category) and a profit-ratio KPI.
- Build a cohort retention heat map by first-purchase month using an LOD.
- Add dynamic period-over-period KPIs with up/down arrows.

