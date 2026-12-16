# HR Attrition Executive Dashboard (Tableau)

The CHRO of **Apex Manufacturing** says turnover is "too high" but has no visibility into it.
They want a **one-page dashboard** answering: How many people are leaving? Which departments and groups are most affected?
What factors are associated with leaving?

You'll build it in **Tableau Public** (free). After each step, answer the check questions using what your
Tableau views show — this site checks them instantly against the data.

**Data dictionary**

| Column | Description |
|---|---|
| employee_id | Unique employee ID |
| department / job_role | Where the employee works |
| age / age_band | Age and age bracket |
| years_at_company / hire_date | Tenure |
| monthly_income | Monthly salary ($) |
| overtime | Regularly works overtime (Yes/No) |
| job_satisfaction / work_life_balance | Survey scores, 1 (low) – 4 (high) |
| business_travel | Travel frequency |
| state | Office location (US state) |
| attrition | Yes if the employee left in the past year |

## Step 1: Install Tableau Public and connect to the data

- Download **Tableau Public** (free desktop app) from [public.tableau.com](https://public.tableau.com/app/discover) → *Create* → *Download Tableau Public*. Create a free profile — that's where your portfolio will live.

- Download the dataset: [hr_employees.csv](data/hr_employees.csv).

- Open Tableau Public → **Connect → To a File → Text file** → choose `hr_employees.csv`.

- On the Data Source page, check data types: click the **#** icon above `employee_id` and change it to **String** (IDs aren't numbers you add up). Make sure `hire_date` shows a calendar icon (Date).

- Click **Sheet 1** at the bottom to start building.

- How many employees (rows) are in the dataset?
  **My answer:** 1500
- How many employees left (attrition = Yes)? Tip: drag **Attrition** to Rows and **hr_employees.csv (Count)** to Text.
  **My answer:** 209

## Step 2: Create calculated fields and a KPI card

Calculated fields are core Tableau skills (and a common interview question). Go to
**Analysis → Create Calculated Field** and create:

```
Attrition Flag
IF [Attrition] = "Yes" THEN 1 ELSE 0 END
```

```
Attrition Rate
SUM([Attrition Flag]) / COUNT([Employee Id])
```

Right-click **Attrition Rate → Default Properties → Number Format → Percentage** (1 decimal).

Build a KPI card ("BAN" = big-ass number, really what they're called): new sheet → drag **Attrition Rate** to **Text**
on the Marks card → increase font size → name the sheet *KPI – Attrition Rate*. Make two more KPI sheets:
total employees and employees who left.

- What is the overall attrition rate (%)? (1 decimal)
  **My answer:** 13.9

## Step 3: Attrition by department

- New sheet. Drag **Department** to Rows and **Attrition Rate** to Columns.

- Sort descending (toolbar sort button).

- Drag **Attrition Rate** to **Color** and **Label**.

- Drag **Employee Id** to Tooltip and change it to **Count Distinct** so the tooltip shows headcount.

- Title: "Attrition rate by department".

- Which department has the highest attrition rate?
  **My answer:** Sales
- What is that department's attrition rate (%)?
  **My answer:** 19.3

## Step 4: Overtime vs. attrition

Build a side-by-side bar chart: **Overtime** on Columns, **Attrition Rate** on Rows, labels on.
This is often the single most striking chart in HR dashboards.

- Attrition rate for employees who work overtime (%)
  **My answer:** 26.6
- Attrition rate for employees who don't (%)
  **My answer:** 9.1

## Step 5: Heat map: age band × job satisfaction

- New sheet. **Age Band** to Rows, **Job Satisfaction** to Columns (right-click it → **Convert to Dimension** first).

- Change the mark type to **Square**. Drag **Attrition Rate** to Color and Label.

- Sort age bands in logical order: right-click Age Band → Sort → Manual.

- Pick a sequential color palette (Edit Colors → Orange or Red).

- Which age band has the highest overall attrition rate? (Tip: remove Job Satisfaction or turn on Grand Totals)
  **My answer:** Under 25
- Attrition rate for employees with job satisfaction = 1 (%)
  **My answer:** 21.3

## Step 6: Pay: leavers vs. stayers

Compare **AVG(Monthly Income)** by **Attrition**. Bonus: build a box plot — put **Employee Id**
on Detail, Monthly Income on Rows, Attrition on Columns, mark type Circle, then
**Analytics pane → Box Plot**.

- Average monthly income of employees who LEFT ($, nearest dollar)
  **My answer:** 6779
- Average monthly income of employees who STAYED ($)
  **My answer:** 7870

## Step 7: Map of leavers by state

- Right-click **State → Geographic Role → State/Province**.

- Double-click State to create a map. Drag **Attrition Flag** (SUM) to Size or Color and **Attrition Rate** to Tooltip.

- Title: "Where are people leaving?"

- Which state has the most employees who left (count, not rate)?
  **My answer:** California

## Step 8: Assemble the dashboard

- Click **New Dashboard**. Set Size → Fixed, 1200 × 800 (or Automatic).

- Drag a **Horizontal** container to the top and place your three KPI sheets in it.

- Arrange the department, overtime, heat map, income and map sheets below.

- Add filters for **Department** and **Gender**: on any sheet's filter → **Apply to Worksheets → All Using This Data Source**.

- Add an action: **Dashboard → Actions → Add Action → Filter**, source = department chart, run on Select. Clicking a bar now filters everything.

- Add a title text box and a short "Key insights" text box (2–3 sentences).

## Step 9: Publish to Tableau Public

- **File → Save to Tableau Public As…**, name it "HR Attrition Dashboard".

- On your Tableau Public profile, open the viz, click the gear/settings and add a description: the business question, data, and key insights.

- Paste the link below — it will show up on your [Portfolio page](portfolio.html).

- Your Tableau Public link
  **My answer:** https://public.tableau.com/views/HRAttritionExecutiveDashboardPractice/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Conclusions

_Write 3–5 bullet points: what you found, what you recommend, and what you'd do next with more time or data._
