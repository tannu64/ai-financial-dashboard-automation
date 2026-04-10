# Conditional Formatting & Visual Logic — Color-Coded Financial Indicators

**Conditional Formatting | Visual Indicators | Color-Coded Dashboard | Status Formatting | Google Sheets Visualization**

---

## Overview

**Conditional formatting rules and visual logic** applied across the financial dashboard to provide instant visual feedback — green for healthy metrics, yellow for warnings, red for critical issues. Includes status indicators, trend arrows, progress bars, and data bars for at-a-glance financial health assessment.

Built by **Tanveer Hussain** — Google Sheets visualization specialist designing color-coded financial dashboards.

**Hire Me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

## Formatting Rules

| Rule | Condition | Format | Sheet |
|---|---|---|---|
| **Positive Revenue** | Amount > 0 | Green text | Revenue |
| **Refund Entry** | Amount < 0 | Red text, red background | Revenue |
| **Overdue Payment** | Status = "Overdue" | Red background | COGS |
| **Large Expense** | Amount > $500 | Bold, orange background | COGS/OpEx |
| **Healthy Margin** | Margin > 50% | Green fill | Dashboard |
| **Warning Margin** | Margin 30-50% | Yellow fill | Dashboard |
| **Critical Margin** | Margin < 30% | Red fill | Dashboard |
| **Positive Growth** | MoM change > 0% | Green arrow (up) | Dashboard |
| **Negative Growth** | MoM change < 0% | Red arrow (down) | Dashboard |
| **Missing Data** | Cell is blank (required) | Light red background | Input sheets |

---

## Trend Arrow Indicators

```
USING CUSTOM FORMULAS FOR VISUAL ARROWS:

=IF(Growth > 0.05, "▲ "&TEXT(Growth,"0.0%"),
 IF(Growth > 0, "▵ "&TEXT(Growth,"0.0%"),
 IF(Growth = 0, "► "&TEXT(Growth,"0.0%"),
 IF(Growth > -0.05, "▿ "&TEXT(Growth,"0.0%"),
 "▼ "&TEXT(Growth,"0.0%")))))

Results:
  ▲ +12.0%   (Strong growth — green)
  ▵ +2.0%    (Mild growth — light green)
  ► 0.0%     (Flat — gray)
  ▿ -2.0%    (Mild decline — light red)
  ▼ -12.0%   (Strong decline — red)
```

---

## Sparkline Mini-Charts

| Sparkline | Formula | Purpose |
|---|---|---|
| **Revenue Trend** | `=SPARKLINE(B2:M2, {"charttype","line";"color","green"})` | 12-month revenue trend in a single cell |
| **Expense Trend** | `=SPARKLINE(B2:M2, {"charttype","line";"color","red"})` | 12-month expense trend |
| **Margin Bar** | `=SPARKLINE(B2, {"charttype","bar";"max",1;"color1","green";"color2","lightgray"})` | Margin percentage as progress bar |

---

## Let's Connect

Need **visual formatting** for your financial dashboard? I design color-coded, instantly-readable spreadsheet systems.

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`Conditional Formatting Google Sheets` `Visual Dashboard Indicators` `Color-Coded Spreadsheet` `Status Formatting` `Google Sheets Visualization` `Sparkline Charts` `Trend Arrow Indicators` `Financial Dashboard Formatting` `Data Bars Google Sheets` `Progress Bar Spreadsheet` `Red Yellow Green Formatting` `KPI Visual Indicators` `Formatted Financial Report` `Google Sheets Design` `Dashboard Visual Logic`
