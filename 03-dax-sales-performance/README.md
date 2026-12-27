# 03 — DAX & Sales Performance

Time intelligence, filter context and calculated columns on the same retail model, plus a one-page sales dashboard.

## Task 1: Time intelligence
**Sales:** Sales YTD · Sales QTD · Sales PY (SPLY) · YoY Growth % · Sales Previous Month · MoM Growth % · Sales YTD PY
**Sales plan:** Total Sales Plan · Previous Sales Plan · YTD Sales Plan · Sales Plan SPLY · YoY Growth % in Sales Plan

## Task 2: CALCULATE, ALL, RANKX
| Measure | Idea |
|---|---|
| Devices Revenue | `CALCULATE` with Category = "Devices", so the value is the same on every category row |
| Internet Revenue | `CALCULATE` with Channel = "Internet" |
| Internet Revenue 2019 | `CALCULATE` with two filters |
| % of Total Revenue | `CALCULATE` + `ALL(Category)`: all categories add up to 100% |
| % of Category in Year | `ALL` on one column: each year adds up to 100% |
| % of Customers | share of customers by Age Group |
| Category Rank | `RANKX(ALL(Category), [Total Revenue])` |

## Task 3: Calculated columns
- **Customer_data:** Age, Age Group (Under 35, 35–44, 45–54, 55–64, 65+)
- **Product_data:** Unit Margin % = (List Price − Standard Cost) / List Price, Margin Level (Low < 40%, Medium 40–50%, High ≥ 50%)

## "Think" questions, short answers
- **Is it fair to compare full-year 2019 with 2020?** No. Sales data ends on 15 June 2020, so the year-level YoY (−43%) is misleading. Comparing *Sales YTD* with *Sales YTD PY* covers the same days of the year: June 2020 YTD 11.76bn vs June 2019 YTD 7.44bn, about +58%.
- **SalesPlan is monthly, but Calendar is daily.** SalesPlan[Month] stores the first day of each month and is related to Calendar[Date]. Time intelligence works because Calendar is a continuous, marked date table.
- **Why is Age Group a column and % of Customers a measure?** Age Group is a fixed attribute of each customer and is used on axes and slicers. % of Customers must be recalculated for every filter context.

## Screenshots

**Sales dashboard**
![Sales dashboard](screenshots/sales_dashboard.png)

**Time intelligence check (sales and plan)**
![Time intelligence](screenshots/measures_check_time_intelligence.png)

**CALCULATE / ALL / RANKX check**
![CALCULATE and RANKX](screenshots/measures_check_calculate_rankx.png)

**Answers page**
![Think answers](screenshots/think_answers.png)

**Data model**
![Model view](screenshots/model_view.png)

## Files
- `Assignment3_DAX_Sales_Performance.pbix` (the source data is in [`01`](../01-data-model-extension/data) and [`02`](../02-data-modeling-measures/data))
