# 04 - Report Design

Turning the store data model and measures into a clean, interactive **4-page management report**.

## Design rules applied
- One theme: a dark blue main colour with a yellow accent, and one font.
- The same layout on every page: **title → slicers → KPI cards → main visuals**.
- Currency in ₸ with K / M / bn notation, percentages with one decimal place.
- Six to eight visuals per page, each with a clear title.

## Pages
| Page | Content |
|---|---|
| **Sales** | KPIs (Total Revenue, Gross Profit, Profit Margin %, Orders, AOV, Sales YTD) · Monthly Revenue vs Last Year · Revenue by Category · Revenue by Territory |
| **Sales vs Sales Plan** | Plan vs Revenue by month · Sales Plan YTD · YoY Growth % in Sales Plan · Sales Plan by Territory |
| **Customer** | Revenue and % of Customers by Age Group · Revenue per Customer by Occupation · Revenue by Loyalty Tier · Customers by Country |
| **Product** | Top 10 Products · Revenue and Margin % by Subcategory · Revenue by Margin Level · ASP by Category |

## Interactivity
- **Slicers:** Year, Category, Channel and Territory, in two styles (tile buttons and a dropdown). Year and Category are **synced across all four pages**.
- **Edit interactions** are set where a visual should not respond to a slicer.
- **Tooltips:** extra fields added to the default tooltips, plus a hidden **custom report-page tooltip** (Revenue, Gross Profit, Margin %, revenue trend) used on the Product page.
- **Navigation:** a page navigator on every page, so users don't need the page tabs.

## Screenshots

**Sales**
![Sales](screenshots/01_sales.png)

**Sales vs Sales Plan**
![Sales vs Plan](screenshots/02_sales_vs_plan.png)

**Customer**
![Customer](screenshots/03_customer.png)

**Product**
![Product](screenshots/04_product.png)

**Custom tooltip on hover**
![Tooltip](screenshots/05_product_tooltip_in_action.png)

## Files
- `Assignment4_Report_Design.pbix` (the source data is in [`01`](../01-data-model-extension/data) and [`02`](../02-data-modeling-measures/data))
