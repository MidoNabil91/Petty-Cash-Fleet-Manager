# Integrated Operations Workspace – Desktop Edition

## Petty Cash & Fleet Management System | V4.1.1

I developed this Python desktop application around the day-to-day procurement and petty cash workflows I handle as a Procurement Administrator.

The application brings invoice tracking, staff advances, supplier payables, fleet maintenance, financial reconciliation, and operational reporting into one workspace.

Version 4.1.1 runs on a new Qt-based interface with a compiled Windows build, and a free demo version is now available to download and try.

![Integrated Operations Workspace Dashboard](screenshots/02_dashboard.png)

## Download the Demo

**[Download IOW-Demo-4.1.1-Setup.exe](https://github.com/mohamednabel91/integrated-operations-workspace-desktop/releases/tag/v4.1.1)** from the Releases page.

- Windows 10 or 11, 64-bit.
- Installs for the current user only, no administrator rights needed.
- If the Microsoft Visual C++ Runtime is missing, setup downloads it from Microsoft and asks for permission to install it.
- Comes with sample data only. It is meant for evaluation, not for live financial records.

The SHA-256 checksum of the installer is listed on the release page.

## Core Features

### Petty Cash & Invoice Management

- Track daily procurement and operational expenses.
- Organize invoices by project, department, and expense category.
- Monitor bank balances, cash on hand, and approved invoices.
- Maintain a cumulative expense ledger.
- Track financial amounts in KWD with three decimal places.

### Pending Advances & Payables

- Track staff advances, missing invoices, and supplier payables.
- Record partial settlements and cash refunds.
- Monitor outstanding financial obligations.

![Pending Advances and Payables](screenshots/04_pending.png)

### Financial Reconciliation & Excel Reporting

- Monitor petty cash balances and reconciliation differences.
- Track bank and cash transactions.
- Organize invoices into multi-sheet Excel reports.
- Prepare expense documentation for financial review and reimbursement.

![Financial Reconciliation](screenshots/05_reconciliation.png)

### Fleet & Maintenance Management

- Maintain vehicle records and driver assignments.
- Track maintenance history, mileage, workshops, and repair costs.
- Connect vehicle maintenance expenses to the petty cash workflow.
- Monitor fleet-related operational spending.

![Fleet Maintenance Management](screenshots/03_fleet.png)

### Analytics & Operational Reporting

- Review expenses by category and vehicle.
- Visualize operational spending.
- Search historical transactions and material records.

![Analytics and Charts](screenshots/07_analytics.png)

## What's New in V4.1.1

- New desktop interface built with Qt (PySide6).
- Compiled Windows build with a standard installer.
- Excel exports with Save As and an option to open the file or folder after saving.
- Total Expenses report covering active and posted invoices, maintenance details and per-vehicle totals.
- Free demo download.

## V4.0.0

- Migration from JSON-based storage to SQLite.
- Updated application identity.
- Backup and restore functionality.
- Account management.
- Dedicated demonstration environment.
- Consistent visual identity with the Web Edition.

## Demo Environment

The application includes a demonstration environment designed to showcase its operational workflows without exposing confidential business information.

The demo dashboard features a petty cash pool of **5,000.000 KWD**, with sample invoices, outstanding advances, and financial balances.

The demonstrated reconciliation difference is **0.000 KWD**.

## Additional Screens

| Screen | Description |
| --- | --- |
| [Login](screenshots/01_login.png) | Application authentication. |
| [Search & Track](screenshots/06_search_page.png) | Historical records and material tracking. |
| [Backup & Restore](screenshots/08_backup_restore.png) | Local database backup and recovery. |
| [About](screenshots/09_about.png) | Application overview and version information. |

The application also includes account management, audit logging, and database backup and restore controls.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Application logic |
| PySide6 (Qt 6) | Desktop user interface |
| SQLite | Local database |
| openpyxl | Excel reporting and automation |
| Nuitka | Compiled Windows build |
| Inno Setup | Windows installer |

## Project Evolution

The project started as a desktop tool to simplify petty cash reconciliation and gradually expanded to cover procurement expenses, fleet maintenance, and operational reporting.

The transition to SQLite in V4.0.0 and the move to a Qt interface in V4.1 mark the main steps in its development.

## Related Project

[Integrated Operations Workspace – Web Edition](https://github.com/mohamednabel91/operations-financial-erp-showcase)

The Web Edition is a separate project focused on broader procurement, financial, and operational workflows through a web-based interface.

## Repository Scope

This repository serves as a public project showcase containing documentation, application screenshots and the free demo installer under Releases.

The application source code and operational databases are kept private.

## Third-Party Software

The application uses Qt and Qt for Python (PySide6) under the GNU LGPL v3, together with other open-source components listed in the third-party notices installed with the app. The source code of the LGPL libraries is available on the release page.

For a walkthrough or further information, feel free to contact me on LinkedIn.

## Contact

For a demo, custom workflow automation or commercial inquiries:

- **Author:** Mohamed Nabel - Procurement, Operations & Python Application Development
- **LinkedIn:** [Mohamed Abdeldayem](https://www.linkedin.com/in/mohamed-abdeldayem-b80174a5)
- **GitHub:** [mohamednabel91](https://github.com/mohamednabel91)
- **Location:** Kuwait (GCC & remote inquiries welcome)

© 2026 Mohamed Nabel. All rights reserved.
