# Array Formulas & QUERY Functions — Data Aggregation for Financial Dashboards

**QUERY Function | ARRAYFORMULA | SUMIFS Patterns | Data Aggregation | Google Sheets Power Formulas**

---

## Overview

**Advanced QUERY, ARRAYFORMULA, and SUMIFS patterns** used throughout the financial dashboard for data aggregation, monthly summaries, category breakdowns, and cross-sheet calculations. These formulas auto-update as new data enters the system, ensuring the dashboard always reflects current financials.

Built by **Tanveer Hussain** — Google Sheets formula expert building powerful financial calculation engines.

**Hire Me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

## QUERY Function Patterns

| Pattern | Formula | Result |
|---|---|---|
| **Monthly Revenue Summary** | `=QUERY(Revenue!A:L, "SELECT K, SUM(E) WHERE J='Paid' GROUP BY K ORDER BY K")` | Revenue by month |
| **Top Clients** | `=QUERY(Revenue!A:L, "SELECT C, SUM(E) GROUP BY C ORDER BY SUM(E) DESC LIMIT 10")` | Top 10 clients by revenue |
| **COGS by Category** | `=QUERY(COGS!A:K, "SELECT E, SUM(D) GROUP BY E ORDER BY SUM(D) DESC")` | COGS broken down by category |
| **Revenue by Type** | `=QUERY(Revenue!A:L, "SELECT H, SUM(E) WHERE K='"&$B$1&"' GROUP BY H")` | Revenue by category for selected month |
| **Expense Trend** | `=QUERY(OpEx!A:L, "SELECT J, SUM(D) GROUP BY J ORDER BY J LABEL SUM(D) 'Total'")` | Monthly expense totals |

---

## ARRAYFORMULA Patterns

| Pattern | Formula | Purpose |
|---|---|---|
| **Auto Month Column** | `=ARRAYFORMULA(IF(A2:A<>"", TEXT(A2:A, "YYYY-MM"), ""))` | Auto-calculate month from date |
| **Auto Net Amount** | `=ARRAYFORMULA(IF(E2:E<>"", E2:E-F2:F, ""))` | Revenue minus fees for all rows |
| **Running Total** | `=ARRAYFORMULA(IF(E2:E<>"", SUMIF(ROW(E2:E), "<="&ROW(E2:E), E2:E), ""))` | Cumulative total |
| **Auto Category** | `=ARRAYFORMULA(IF(D2:D<>"", VLOOKUP(B2:B, Categories!A:B, 2, FALSE), ""))` | Auto-assign category from lookup |

---

## SUMIFS Patterns

| Pattern | Formula | Purpose |
|---|---|---|
| **Revenue for Month** | `=SUMIFS(Revenue!E:E, Revenue!K:K, "2026-03", Revenue!J:J, "Paid")` | Total paid revenue for specific month |
| **COGS for Category + Month** | `=SUMIFS(COGS!D:D, COGS!J:J, "2026-03", COGS!E:E, "Contractor")` | Contractor costs for specific month |
| **Revenue for Client** | `=SUMIFS(Revenue!E:E, Revenue!C:C, "Client Alpha", Revenue!K:K, "2026-03")` | Client-specific revenue |
| **YTD Revenue** | `=SUMIFS(Revenue!E:E, Revenue!K:K, ">="&"2026-01", Revenue!K:K, "<="&"2026-03")` | Year-to-date revenue |

---

## Performance Tips

| Tip | Benefit |
|---|---|
| Use QUERY instead of multiple SUMIFS | Single formula replaces many, cleaner and faster |
| Limit ARRAYFORMULA ranges | Use `A2:A1000` instead of `A2:A` to reduce calculation load |
| Use helper columns | Pre-calculate month/year in helper columns for faster SUMIFS |
| Avoid volatile functions | Minimize NOW(), TODAY(), RAND() as they trigger constant recalculation |
| Use named ranges | Improve readability: `SUMIFS(Revenue_Amount, Revenue_Month, "2026-03")` |

---

## Let's Connect

Need **advanced formulas** for your Google Sheets dashboard? I build QUERY and ARRAYFORMULA-powered financial systems.

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`QUERY Function Google Sheets` `ARRAYFORMULA Patterns` `SUMIFS Financial Dashboard` `Data Aggregation Formulas` `Google Sheets Power Formulas` `Monthly Revenue QUERY` `Auto-Expanding Formula` `SUMIFS Multiple Criteria` `Google Sheets VLOOKUP` `Financial Calculation Engine` `Named Ranges Spreadsheet` `Running Total Formula` `YTD Revenue Formula` `Category Breakdown QUERY` `Advanced SUMIFS Patterns`
