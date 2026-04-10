# Profit & Loss Dashboard — Real-Time P&L with Charts, Trends & Comparisons

**P&L Dashboard | Profit Loss Statement | Revenue vs Expenses | Financial Charts | Google Sheets Dashboard**

---

## Overview

**Real-time Profit & Loss dashboard** built entirely in Google Sheets — showing revenue, COGS, gross profit, operating expenses, and net profit with visual charts, month-over-month comparisons, and trend analysis. All values are formula-driven and update automatically as new data enters the system.

Built by **Tanveer Hussain** — P&L dashboard designer building financial visibility for business owners.

**Hire Me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

## Dashboard Components

| Component | Type | Data Source | Update Frequency |
|---|---|---|---|
| **Revenue Summary** | KPI Card | SUMIFS from Revenue sheet | Real-time |
| **COGS Summary** | KPI Card | SUMIFS from COGS sheet | Real-time |
| **Gross Profit** | KPI Card | Revenue - COGS | Real-time |
| **OpEx Summary** | KPI Card | SUMIFS from OpEx sheet | Real-time |
| **Net Profit** | KPI Card | Gross Profit - OpEx | Real-time |
| **Revenue Trend** | Line Chart | 12-month revenue by month | Real-time |
| **Expense Breakdown** | Pie Chart | COGS + OpEx by category | Real-time |
| **Margin Trend** | Line Chart | Gross % and Net % over 12 months | Real-time |
| **Month Comparison** | Table | Current vs previous month | Real-time |
| **Revenue by Category** | Bar Chart | Revenue grouped by type | Real-time |

---

## Core P&L Formulas

| Metric | Formula |
|---|---|
| **Total Revenue** | `=SUMIFS(Revenue!E:E, Revenue!K:K, selected_month, Revenue!J:J, "Paid")` |
| **Total COGS** | `=SUMIFS(COGS!D:D, COGS!J:J, selected_month)` |
| **Gross Profit** | `=Total_Revenue - Total_COGS` |
| **Gross Margin %** | `=Gross_Profit / Total_Revenue` |
| **Total OpEx** | `=SUMIFS(OpEx!D:D, OpEx!J:J, selected_month)` |
| **Net Profit** | `=Gross_Profit - Total_OpEx` |
| **Net Margin %** | `=Net_Profit / Total_Revenue` |
| **MoM Revenue Change** | `=(This_Month_Revenue - Last_Month_Revenue) / Last_Month_Revenue` |

---

## Month Selector

```
+-------------------------------------------+
| Select Month: [March 2026 ▼]             |
+-------------------------------------------+
|                                           |
| Revenue:     $46,050   (+12% vs Feb)     |
| COGS:        $18,000   (+8% vs Feb)      |
| Gross Profit: $28,050  (60.9% margin)    |
| OpEx:        $7,700    (+2% vs Feb)      |
| Net Profit:  $20,350   (44.2% margin)    |
|                                           |
+-------------------------------------------+

Formula: Data validation dropdown of available months
All KPIs dynamically recalculate based on selection
```

---

## Chart Configurations

| Chart | Type | Data Range | Purpose |
|---|---|---|---|
| **Revenue Trend** | Line | 12 months of monthly revenue | Show revenue growth trajectory |
| **Expense Pie** | Pie | Current month COGS + OpEx by category | Show expense distribution |
| **Profit Margin** | Combo (line + bar) | Revenue bars + margin % line | Show margin health |
| **Revenue by Source** | Stacked Bar | Revenue by category per month | Show revenue mix |
| **Cash Flow** | Waterfall | Revenue → COGS → OpEx → Net | Show P&L flow visually |

---

## Let's Connect

Need a **P&L dashboard** in Google Sheets? I build real-time financial dashboards with charts and trend analysis.

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`P&L Dashboard Google Sheets` `Profit Loss Statement` `Financial Dashboard Design` `Revenue vs Expenses Chart` `Google Sheets Charts` `Monthly P&L Report` `Gross Profit Dashboard` `Net Profit Calculator` `SUMIFS P&L Formula` `Financial Trend Analysis` `Month-over-Month Comparison` `KPI Dashboard Spreadsheet` `Revenue Trend Chart` `Expense Breakdown Pie Chart` `Margin Analysis Dashboard`
