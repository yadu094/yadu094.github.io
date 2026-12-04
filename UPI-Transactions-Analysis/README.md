# UPI Transaction Performance Analysis

**Excel dashboard project | Yadu Sharma | MBA — Business Analytics**

This project explores UPI transaction activity through summary KPIs, PivotTables, PivotCharts and interactive dashboard views. The analysis considers transaction outcomes, app-wise activity, transaction categories and geographic patterns.

<p>
  <a href="https://yadu094.github.io/projects/upi-performance.html"><img src="https://img.shields.io/badge/Portfolio-Case%20Study-0B6E8A?style=for-the-badge" alt="Portfolio case study"></a>
  <a href="https://github.com/yadu094/yadu094.github.io/tree/main/UPI-Transactions-Analysis"><img src="https://img.shields.io/badge/GitHub-Project%20Files-181717?style=for-the-badge&logo=github" alt="Project files"></a>
</p>

## Dashboard preview

![UPI Transaction Performance Dashboard](../assets/upi-dashboard.png)

## Business questions explored

- How are transactions distributed across successful, failed and pending outcomes?
- Which UPI apps account for the largest transaction value in the current summary?
- How does transaction amount vary by transaction type?
- How do state-level transaction totals compare?
- Which records carry a suspected-fraud indicator requiring further review?

## Tools and techniques

- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- KPI reporting
- Dashboard visualization and interactive filters

## Dataset scope

The source table contains **502,887 rows** and includes transaction date/time, UPI app, customer and demographic attributes, state/city, merchant category, transaction type, payment mode, bank, transaction amount, cashback, fees, transaction status, failure reason, device operating system, risk score and suspected-fraud flag.

## Data validation and interpretation

The workbook review identified a mismatch between the source data table (**502,887 rows**) and the record count represented in the existing pivot cache (**237,239 records**).

The summary figures currently discussed in the portfolio reflect the existing pivot outputs. They should not be treated as reconciled full-dataset results until all PivotTables are refreshed against the complete source table and the totals are checked.

A suspected-fraud flag is a screening indicator for further review, not proof of fraud.

## Project documentation

- [Analysis notes](analysis-notes.md) — existing pivot summary and validation checklist.
- [Data dictionary](data-dictionary.md) — field groups and their analytical use.
- [Portfolio case study](https://yadu094.github.io/projects/upi-performance.html) — project context and interpretation.

The original Excel workbook is not included in this folder at present. It should only be added after confirming it contains no personal, confidential or sensitive transaction information.

## What this project demonstrates

Excel-based data exploration, dashboard design, KPI reporting, documentation of data limitations and responsible interpretation of risk-related indicators.

## Author

**Yadu Sharma**  
MBA — Business Analytics, Lovely Professional University

- [Portfolio](https://yadu094.github.io/)
- [LinkedIn](https://www.linkedin.com/in/yadu09/)
- [GitHub](https://github.com/yadu094)
