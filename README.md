# Petty Cash & Fleet Manager

I built this Python desktop app around the petty cash workflow I handle as a Procurement Administrator. It brings invoice tracking, staff advances, and vehicle maintenance costs together so I can reconcile balances and prepare Excel reports.

I packaged the app as a Windows executable and tested it locally.

![Petty cash dashboard with balances and the invoice ledger](screenshots/02_dashboard.png)

## Petty Cash Workflow

The dashboard shows the fund limit, cash on hand, bank balance, approved invoices, and pending advances. It flags balance differences and displays amounts in KWD to three decimal places.

### Pending Advances and Settlements

Track staff advances, missing invoices, and credit payables. Record partial settlements and cash refunds as they come in.

![Pending advances and payables](screenshots/04_pending.png)

### Reconciliation and Excel Reporting

Review balance differences, then organize invoices by category in multi-sheet Excel reports and update the cumulative expense ledger.

![Petty cash reconciliation screen](screenshots/05_reconciliation.png)

## Fleet Maintenance and Spending

Track maintenance history, mileage, workshops, and driver assignments by vehicle. Repair costs are posted to the petty cash ledger.

![Vehicle maintenance records](screenshots/03_fleet.png)

View spending by vehicle and expense category.

![Charts for vehicle and category spending](screenshots/07_analytics.png)

## Additional Screens

| Screen | What it shows |
| --- | --- |
| [Search records](screenshots/06_search_page.png) | Search across records and look up materials. |
| [Login](screenshots/01_login.png) | Role-based sign-in. The app also includes a read-only audit log. |

## Tech Stack

Python, CustomTkinter, Tkinter, openpyxl, JSON, and Matplotlib.

## Demo

This repository contains screenshots and documentation. The source code and Windows executable are kept private.

If you'd like a short walkthrough of the app, [message me on LinkedIn](https://www.linkedin.com/in/mohamed-abdeldayem-b80174a5/).

## About Me

**Mohamed Nabel** · Procurement Administrator

[LinkedIn](https://www.linkedin.com/in/mohamed-abdeldayem-b80174a5/) · [GitHub](https://github.com/MidoNabil91)
