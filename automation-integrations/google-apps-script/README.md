# Google Apps Script — Custom Functions, Scheduled Triggers & Automated Reports

**Google Apps Script | Custom Spreadsheet Functions | Scheduled Triggers | Email Report Automation | Stripe API Script**

---

## Overview

**Google Apps Script** custom functions and automation triggers for the financial dashboard — including scheduled Stripe data pulls, custom financial calculation functions, automated email report generation, data cleanup routines, and dashboard refresh triggers. Apps Script provides free, native automation directly within Google Sheets without external services.

Built by **Tanveer Hussain** — Google Apps Script developer building custom spreadsheet automation for financial systems.

**Hire Me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

## Apps Script Functions Overview

| Function | Trigger | Purpose |
|---|---|---|
| `syncStripePayments()` | Time-driven (hourly) | Pull latest Stripe charges and append to Revenue sheet |
| `generateWeeklyReport()` | Time-driven (Monday 8 AM) | Calculate weekly totals and send email summary |
| `generateMonthlyPL()` | Time-driven (1st of month) | Generate full P&L and email to stakeholders |
| `validateDataEntry()` | onEdit trigger | Validate manual entries in real-time |
| `categorizeTransaction()` | Custom function | Auto-categorize transactions based on description keywords |
| `refreshDashboard()` | Time-driven (every 6 hours) | Force-refresh all dashboard formulas and charts |
| `cleanupDuplicates()` | Time-driven (daily) | Remove duplicate entries from synced data |
| `archiveOldData()` | Time-driven (monthly) | Move data older than 13 months to archive sheet |

---

## Scheduled Trigger Configuration

```
+-------------------------------------------------------------------+
|              GOOGLE APPS SCRIPT TRIGGERS                          |
+-------------------------------------------------------------------+
|                                                                   |
|  HOURLY:                                                          |
|  +-- syncStripePayments()  (every 1 hour)                        |
|                                                                   |
|  DAILY:                                                           |
|  +-- cleanupDuplicates()   (2:00 AM daily)                       |
|  +-- refreshDashboard()    (6:00 AM, 12:00 PM, 6:00 PM)         |
|                                                                   |
|  WEEKLY:                                                          |
|  +-- generateWeeklyReport() (Monday 8:00 AM)                    |
|                                                                   |
|  MONTHLY:                                                         |
|  +-- generateMonthlyPL()    (1st of month, 9:00 AM)             |
|  +-- archiveOldData()       (1st of month, 3:00 AM)             |
|                                                                   |
|  ON EDIT:                                                         |
|  +-- validateDataEntry()    (on any manual edit to input sheets) |
|                                                                   |
+-------------------------------------------------------------------+
```

---

## Email Report Template

```
Subject: "Weekly Financial Summary — Week of March 3, 2026"

+--------------------------------------------------+
| WEEKLY FINANCIAL SUMMARY                         |
| March 3 - March 9, 2026                          |
+--------------------------------------------------+
|                                                  |
| Revenue:        $12,450    (+8% vs last week)   |
| COGS:           $4,980     (+3% vs last week)   |
| Gross Profit:   $7,470     (60.0% margin)       |
| Operating Exp:  $2,100     (flat)               |
| Net Profit:     $5,370     (43.1% margin)       |
|                                                  |
| Top Revenue Sources:                             |
|   1. Client A — $4,200                          |
|   2. Client B — $3,500                          |
|   3. Subscriptions — $2,100                     |
|                                                  |
| Alerts:                                          |
|   - 2 failed payments ($650 total)              |
|   - COGS ratio increased 2% vs last week        |
|                                                  |
+--------------------------------------------------+
```

---

## Apps Script Advantages

| Advantage | Detail |
|---|---|
| **Free** | No external service costs (Zapier/Make.com not needed for basic sync) |
| **Native** | Runs directly in Google Sheets, no external dependencies |
| **Flexible** | Full JavaScript — any custom logic possible |
| **Triggers** | Time-driven, edit-based, and form-submission triggers |
| **Email** | Built-in `GmailApp.sendEmail()` for automated reports |
| **API Access** | `UrlFetchApp` can call any REST API (Stripe, etc.) |
| **Version Control** | Built-in version history in Apps Script editor |

---

## Let's Connect

Need **Google Apps Script automation** for your financial spreadsheet? I build custom scripts for data sync, reports, and dashboard automation.

**Hire me on Upwork:** [https://www.upwork.com/freelancers/~01a14d825a9bd8689d](https://www.upwork.com/freelancers/~01a14d825a9bd8689d)

**Connect on LinkedIn:** [https://www.linkedin.com/in/tanveer-hussain-277119196/](https://www.linkedin.com/in/tanveer-hussain-277119196/)

---

### Keywords
`Google Apps Script Automation` `Custom Spreadsheet Functions` `Scheduled Trigger Scripts` `Email Report Automation` `Stripe API Apps Script` `Google Sheets Scripting` `Apps Script Developer` `Time-Driven Trigger` `OnEdit Trigger Script` `Automated Email Report` `UrlFetchApp API Call` `Custom Financial Functions` `Dashboard Refresh Script` `Data Validation Script` `Google Sheets Developer`
