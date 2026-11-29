# UPI Transactions Analysis

**Project by Yadu Sharma | MBA – Business Analytics**

A Microsoft Excel dashboard project exploring UPI transaction activity, transaction outcomes, app-wise performance, payment categories and state-level patterns.

> This project folder is maintained inside the portfolio repository because the connected GitHub integration currently supports file and commit operations but does not expose a create-new-repository action. It is organized so it can be moved into a standalone public repository named `UPI-Transactions-Analysis` later without restructuring.

## Project overview

The dashboard was created to make transaction activity easier to explore through summary KPIs, PivotTables, PivotCharts and interactive filters.

### Questions explored

- How are transactions distributed across successful, failed and pending outcomes?
- Which UPI apps account for the largest transaction value?
- How does transaction amount vary by transaction type?
- How do state-level transaction totals compare?
- How many records carry a suspected-fraud indicator?

## Tools and techniques

- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- KPI reporting and dashboard visualization
- Interactive filters

## Dashboard scope

The workbook's source table contains transaction-level fields for date/time, UPI app, customer and demographic attributes, state/city, merchant category, transaction type, payment mode, bank, transaction amount, cashback, fees, transaction status, failure reason, device operating system, risk score and suspected-fraud flag.

## Important data validation note

The workbook review identified a mismatch between the source data table (502,887 rows) and the record count represented in the existing pivot cache (237,239). The case-study figures currently published in the portfolio describe the existing pivot outputs. Refreshing all PivotTables against the complete source table and reconciling the row counts is necessary before treating those summary figures as full-dataset results.

A suspected-fraud flag is an indicator for investigation; it should not be interpreted as proof of fraud.

## Files

- `analysis-notes.md` — interpretation and next validation steps.
- `data-dictionary.md` — key fields and their analytical use.

The original Excel workbook is not included in this folder at present. Add it only after confirming that it contains no personal, confidential or sensitive transaction information.

## Portfolio case study

https://yadu094.github.io/projects/upi-performance.html

## Author

Yadu Sharma  
MBA – Business Analytics, Lovely Professional University  
GitHub: https://github.com/yadu094  
LinkedIn: https://www.linkedin.com/in/yadu09/  
Email: yadusharma333@gmail.com
