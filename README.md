# RevPulse — USA Regional Sales & Profitability Analytics

**5 years of sales data ($1.2B, 64K orders) turned into a 3-page, button-navigated
Power BI dashboard.** End-to-end analysis of Acme Co.'s 2014-2018 USA sales — from
6 unlinked raw Excel tables to a self-serve executive decision tool.

---

## Key Numbers

| Metric | Value |
|---|---|
| Total Revenue | **$1.2B** |
| Total Profit | **$461.8M** (37.36% margin) |
| Total Orders | **64,104** |
| Revenue per Order | **$19.3K** |
| Time Span | 5 years (2014-2018) |
| Raw source tables consolidated | 6 (Sales Orders, Customers, Products, Regions, State Regions, 2017 Budgets) |

---

## Key Findings

- **Seasonality is real and repeatable** — revenue cycles $24M-$26M monthly, peaking
  May-June, bottoming every January/April (as low as $95M in the annual dip).
- **Revenue is SKU-concentrated** — Products 25 & 26 alone generate **$110M + $118M**,
  well ahead of the next tier ($68M-$78M).
- **Channel trade-off** — Wholesale captures 54.1% of volume, but **Export carries the
  highest average margin (37.93% vs. 37.09% Wholesale)** — a genuinely tight spread
  (<1pp) showing consistent cost control across all channels, not a clear-cut trade-off.
- **Geographic concentration** — California alone drives **$230M (19.5% of revenue)**
  and 7,500+ orders — more than **2x** the next-highest state (Illinois, $112M).
- **Pricing, not volume, drives profitability** — correlation analysis: unit price
  correlates 0.91 with revenue and 0.79 with profit, while order quantity's impact is
  minimal (0.34 with revenue, 0.30 with profit) — margin strategy should center on
  pricing, not volume.
- **Customer revenue is top-heavy** — the top 10 customers cluster tightly at
  $10M-$12.5M each, while the bottom 10 sit at $4M-$5.1M — roughly half.
- **Two outlier product patterns flagged, not hidden** — Products 8/17/20/27/28 show
  revenue spikes well above their upper whisker (likely bulk/special-edition orders),
  while Products 20 & 27 show low-end outliers near $0-$100 (likely promotional
  giveaways or test SKUs) — both are called out as needing exclusion from average
  calculations before drawing pricing conclusions.

---

## What Makes This More Than a Standard Sales Dashboard

- **Real data engineering, not just visualization** — 6 disconnected raw tables
  (`Sales Orders`, `Customers`, `Products`, `Regions`, `State Regions`, `2017 Budgets`)
  had no defined relationships; several required non-trivial fixes (e.g. the State
  Regions table had its real headers embedded in row 1, not the file header).
- **Statistical grounding, not just charts** — a full correlation matrix identifies the
  actual drivers of profitability (pricing, not volume) rather than relying on visual
  impression alone.
- **Outliers treated as findings** — extreme transactions at both ends of the revenue
  and unit-price spectrum are explicitly identified and flagged for exclusion, rather
  than silently skewing the headline numbers.
- **Production-grade dashboard UX** — custom navigation buttons (not default Power BI
  tabs), consistent 4-filter slicer panel on every page, and business-framed chart
  titles (e.g. *"High-Margin Heroes: Most Efficient Products to Sell"*, *"Channel Power
  Play: Where the Revenue Comes From"*) rather than generic labels.

---

## Tech Stack

`Python` (Pandas, Matplotlib, Seaborn) · `Google Colab` · `Power BI` (DAX, data
modeling, custom navigation) · `Plotly` (choropleth mapping)

---

## Project Workflow

1. **Define Business Objective** — inconsistent regional revenue/profit performance,
   limited visibility into seasonality, SKU, and channel profitability.
2. **Collect & Consolidate Data** — 6-table Excel workbook (`Regional Sales Summary.xlsx`),
   loaded via Google Drive into Colab.
3. **Data Profiling** — shape/schema checks across all 6 tables (64,104 sales rows,
   175 customers, 30 products, 994 regions, 49 state mappings).
4. **Data Wrangling & Merging** — left-joined Sales → Customers → Products → Regions →
   State Regions → Budgets; fixed a malformed header row in the State Regions table;
   dropped redundant auto-generated ID columns; standardized to snake_case.
5. **Feature Engineering** — derived `total_cost`, `profit`, `profit_margin_pct`,
   `order_month_name`/`order_month_num` for seasonality analysis; blanked out budget
   values for non-2017 orders to avoid misleading joins.
6. **Exploratory Data Analysis** — 15 charts across time, product, channel, geography,
   and customer dimensions, each paired with a stated goal and a written insight.
7. **Dashboarding & Recommendations** — 3-page interactive Power BI report with
   custom navigation and full cross-filtering.

---

## Dashboard Structure (verified from the actual .pbix file)

**Page 1 — Executive Overview & Trends** *(22 visuals)*
5 KPI cards (Total Revenue, Total Profit, Profit Margin %, Total Orders, Revenue per
Order) · monthly revenue & profit trend lines · order value distribution histogram ·
unit price vs. profit margin scatter · custom button navigation · 4-filter slicer panel.

**Page 2 — Product & Channel Performance** *(19 visuals)*
Top revenue products · top margin products · revenue-vs-profitability positioning
scatter · 3 donut charts (channel revenue split, channel profit split, channel margin
efficiency) · same navigation/filter system.

**Page 3 — Geographic & Customer Insights** *(32 visuals)*
Top/bottom 5 customers by revenue (both absolute $ and %) · top 5 states by revenue ·
regional revenue and margin donuts · a **choropleth map** of profit by state · dynamic
headline text callouts.

---

## Recommendations Delivered

- **Seasonal promotions** — recovery campaigns in April, amplified offers in January
  to smooth revenue swings.
- **SKU optimization** — double down on Products 25 & 26; re-evaluate or phase out
  low-margin, low-revenue SKUs (Products 1-4).
- **Channel strategy** — incentivize Export partnerships given the margin edge;
  introduce volume-tier deals in Wholesale.
- **Regional investment** — replicate California's playbook in underperforming
  regions; increase marketing focus in the Northeast, the lowest-performing region.
- **Margin monitoring** — flag and investigate transactions falling outside normal
  price/margin bands before they distort planning.

---

## Repository Structure

```
├── notebooks/
│   └── EDA_Regional_Sales_Analysis.pdf   # Full Colab notebook export (code + output)
├── dashboard/
│   └── SALES_REPORT.pbix                 # 3-page Power BI report (open in Power BI Desktop)
└── docs/
    └── Regional_Sales_Analysis.pdf       # Executive presentation / project report
```

> Note: the notebook is currently included as a PDF export of the Colab notebook.
> If you have the raw `.ipynb`, add it alongside for a fully reproducible repo —
> GitHub renders `.ipynb` files natively, which is a stronger presentation than a PDF.

---

## Author

Built as an independent data analytics project demonstrating end-to-end capability:
data consolidation, statistical analysis, business framing, and dashboard design.
