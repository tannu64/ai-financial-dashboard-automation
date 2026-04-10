# COGS Tracking Module — Cost of Goods Sold Across Vendors, Contractors & Platforms

**COGS Tracking | Cost of Goods Sold | Vendor Cost Management | Contractor Payment Tracking | Project Cost Allocation**

---

## Overview

**Cost of Goods Sold (COGS) tracking module** for service-based and product-based businesses. This sheet tracks all direct costs tied to revenue generation — including vendor platform fees, contractor/freelancer payments, editor costs, production expenses, and per-project cost allocation. COGS data feeds directly into the P&L dashboard for accurate gross profit calculations.

Built by **Tanveer Hussain** — financial systems builder tracking COGS for media companies, agencies, and service businesses.

**Hire Me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

## COGS Sheet Structure

| Column | Field | Type | Source |
|---|---|---|---|
| A | **Date** | Date | Payment/invoice date |
| B | **Vendor / Contractor** | Text | Who was paid |
| C | **Description** | Text | What the cost was for |
| D | **Amount** | Currency | Cost amount |
| E | **Category** | Dropdown | Vendor Platform, Contractor, Editor, Production, Materials |
| F | **Project / Client** | Dropdown | Which project or client (optional) |
| G | **Payment Method** | Dropdown | Bank transfer, PayPal, Stripe, Cash, Card |
| H | **Invoice #** | Text | Reference number (optional) |
| I | **Status** | Dropdown | Paid, Pending, Overdue |
| J | **Month** | Formula | `=TEXT(A,"YYYY-MM")` |
| K | **Notes** | Text | Additional notes |

---

## COGS Categories

| Category | Description | Examples |
|---|---|---|
| **Vendor Platform Fees** | Fees from platforms used for service delivery | HDPhotoHub, stock photo licenses, hosting |
| **Contractor Payments** | Freelancer/contractor payments for project work | Editors, writers, designers, developers |
| **Editor Costs** | Dedicated editing staff or per-project editing fees | Video editors, photo editors, audio editors |
| **Production Costs** | Direct production expenses | Equipment rental, studio time, travel to shoots |
| **Materials & Supplies** | Physical materials consumed in service delivery | Printing, packaging, props, supplies |
| **Software (Direct)** | Software used directly in service delivery | Adobe suite, editing tools, rendering |
| **Shipping / Delivery** | Delivery costs for physical products | Courier, postage, packaging materials |

---

## COGS vs. Operating Expenses

```
+-------------------------------------------------------------------+
|  IMPORTANT: Understanding COGS vs. OpEx                           |
+-------------------------------------------------------------------+
|                                                                   |
|  COGS (Cost of Goods Sold):                                      |
|  Costs DIRECTLY tied to producing/delivering your product/service |
|  - Editor who edits a client's video                             |
|  - HDPhotoHub fees for a specific shoot                          |
|  - Contractor hired for a specific project                       |
|  → These costs exist BECAUSE of a specific sale                  |
|                                                                   |
|  Operating Expenses (OpEx):                                       |
|  Costs to RUN your business regardless of sales                  |
|  - Office rent                                                    |
|  - Accounting software subscription                               |
|  - Internet bill                                                  |
|  → These costs exist WHETHER OR NOT you make a sale              |
|                                                                   |
|  Revenue - COGS = GROSS PROFIT                                   |
|  Gross Profit - OpEx = NET PROFIT                                |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## Project Cost Allocation

| Feature | Implementation |
|---|---|
| **Per-Project Tracking** | Optional "Project/Client" column links COGS to specific projects |
| **Project Profitability** | SUMIFS formula calculates total COGS per project vs. project revenue |
| **Unallocated Costs** | Costs without project assignment are distributed as general COGS |
| **Contractor Rollup** | See total spend per contractor across all projects |
| **Vendor Rollup** | See total spend per vendor/platform across all months |

---

## Key COGS Formulas

| Formula | Purpose |
|---|---|
| `=SUMIFS(COGS!D:D, COGS!J:J, "2026-03")` | Total COGS for March 2026 |
| `=SUMIFS(COGS!D:D, COGS!E:E, "Contractor")` | Total contractor payments |
| `=SUMIFS(COGS!D:D, COGS!F:F, "Project Alpha")` | Total COGS for specific project |
| `=QUERY(COGS!A:K, "SELECT B, SUM(D) GROUP BY B ORDER BY SUM(D) DESC")` | COGS by vendor |
| `=QUERY(COGS!A:K, "SELECT E, SUM(D) GROUP BY E LABEL SUM(D) 'Total'")` | COGS by category |

---

## Let's Connect

Need **COGS tracking** in Google Sheets? I build cost tracking systems that feed directly into P&L dashboards.

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`COGS Tracking Spreadsheet` `Cost of Goods Sold Google Sheets` `Vendor Cost Management` `Contractor Payment Tracking` `Project Cost Allocation` `COGS Calculator` `Gross Profit Tracking` `Service Business COGS` `Media Company COGS` `Editor Cost Tracking` `Production Cost Management` `COGS vs OpEx` `Project Profitability Calculator` `Vendor Spend Analysis` `Cost Tracking Dashboard`
