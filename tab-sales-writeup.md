# Sales Performance Dashboard with LODs (Tableau)

Northwind's leadership loved your Python analysis and now wants a **self-serve dashboard** they can
check every Monday. It should show headline KPIs, the monthly trend vs. last year, where revenue comes from,
the top products, and how loyal customers are.

Use the clean file from the Python project (or download it below — it's identical).

**Data dictionary**

| Column | Description |
|---|---|
| order_id | Order number (an order can have several lines) |
| order_date | Order date |
| customer_id | Customer identifier |
| region / category / product | Where and what |
| quantity / unit_price / discount | Line details |
| revenue | quantity × unit_price × (1 − discount) |
| month | Year-month text (you'll mostly use order_date instead) |

## Step 1: Connect and build headline KPIs

- Download [retail_sales_clean.csv](data/retail_sales_clean.csv) and connect to it in Tableau Public.

- Set `order_id` and `customer_id` to String if Tableau made them numbers.

- KPI sheets: **SUM(Revenue)** and **COUNTD(Order Id)** (right-click → Measure → Count (Distinct)).
**Why COUNTD?** One order can have several lines, so counting rows overstates orders.

- Total revenue ($, 2 decimals)
  **My answer:** 1056401
- Number of distinct orders
  **My answer:** 3250

## Step 2: Average order value

Create a calculated field:

```
AOV
SUM([Revenue]) / COUNTD([Order Id])
```

Format it as currency and add it as a third KPI.

- Average order value ($, 2 decimals)
  **My answer:** 325.05

## Step 3: Monthly trend and YoY growth

- Drag **Order Date** to Columns, click its dropdown and choose the second **Month** (continuous, green).

- **Revenue** to Rows → line chart. Add markers.

- For a YoY comparison: new sheet, **YEAR(Order Date)** to Color, **MONTH(Order Date)** (discrete) to Columns, Revenue to Rows.

- YoY growth: put **YEAR(Order Date)** on Columns, Revenue on Text, then right-click Revenue → **Quick Table Calculation → Year Over Year Growth**.

- Revenue in November 2024 ($)
  **My answer:** 63229
- 2024 YoY revenue growth (%, 1 decimal)
  **My answer:** 11.8

## Step 4: Region × category highlight table

- **Region** to Rows, **Category** to Columns, **Revenue** to Text.

- Mark type → **Square**, drag Revenue to Color too. That's a highlight table.

- Bonus: duplicate the sheet, then on Revenue → Quick Table Calculation → **Percent of Total**.

- Which region / category combination has the most revenue?
  **My answer:** West / Electronics
- West region's share of total revenue (%, 1 decimal)
  **My answer:** 34.9

## Step 5: Top N products with a parameter

- Create a parameter: right-click in the Data pane → **Create Parameter**: name *Top N*, Integer, current value 10, range 3–20.

- Right-click the parameter → **Show Parameter**.

- Bar chart: **Product** on Rows, **Revenue** on Columns, sorted descending.

- Drag Product to Filters → **Top** tab → By field: Top *Top N* by Sum of Revenue.

- Change the parameter and watch the chart update.

- What is the 3rd highest-revenue product?
  **My answer:** 27-inch Monitor

## Step 6: Customer loyalty with an LOD expression

**Level of Detail (LOD)** expressions compute a value at a different grain than the view — a favorite interview topic.

```
Orders per Customer
{ FIXED [Customer Id] : COUNTD([Order Id]) }
```

- Right-click the new field → **Convert to Dimension**.

- Put it on Columns and **COUNTD(Customer Id)** on Rows → a histogram of how many customers placed 1, 2, 3… orders.

- How many distinct customers are there?
  **My answer:** 704
- How many customers placed 5 or more orders?
  **My answer:** 164

## Step 7: Assemble and polish the dashboard

- New dashboard: KPI row on top, monthly trend in the middle, highlight table + Top N + loyalty histogram below.

- Add a **Region** filter applied to all sheets and a date range filter on Order Date.

- Use a **Highlight action** on the highlight table so selecting a region highlights it elsewhere.

- Write tooltips in plain English, e.g. "*West – Electronics: $X revenue (Y% of total)*".

## Step 8: Publish and describe

Save to Tableau Public as "Sales Performance Dashboard". In the description, link to your Python
cleaning notebook on GitHub — showing the end-to-end pipeline (raw data → Python cleaning → Tableau) is a strong portfolio signal.

- Your Tableau Public link
  **My answer:** https://public.tableau.com/views/DataSciencePractice_17972900338100/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Conclusions

_Write 3–5 bullet points: what you found, what you recommend, and what you'd do next with more time or data._
