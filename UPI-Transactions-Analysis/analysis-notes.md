# Analysis Notes — UPI Transactions

## Existing dashboard summary

The current workbook pivot outputs represent 237,239 records and report a total transaction amount of approximately 203.28 million (currency units as represented in the workbook).

### Transaction status

| Status | Records |
|---|---:|
| Successful | 215,900 |
| Failed | 16,614 |
| Pending | 4,725 |

The successful share is approximately 91.0% of the records represented in this pivot summary.

### Amount by UPI app

| UPI app | Transaction amount |
|---|---:|
| PhonePe | 97.33 million |
| Google Pay | 44.69 million |
| Paytm | 30.09 million |

PhonePe contributes the largest app-wise amount in the current pivot output.

### Amount by transaction type

| Transaction type | Transaction amount |
|---|---:|
| P2M | 85.71 million |
| P2P | 40.63 million |
| Bill Payment | 28.46 million |

P2M is the largest transaction-type grouping by amount in this summary.

### Highest state totals

| State | Transaction amount |
|---|---:|
| Tamil Nadu | 20.73 million |
| Uttar Pradesh | 20.56 million |
| Gujarat | 20.49 million |

The leading state totals are close to one another in the existing pivot output.

## Validation required before final conclusions

1. Confirm the source table is an Excel Table and includes all 502,887 source rows.
2. Refresh all PivotTables and PivotCharts.
3. Check that each pivot uses the intended source table, not a partial fixed range.
4. Reconcile the refreshed record count with the source table row count.
5. Recalculate success, failure and pending rates using the refreshed pivot totals.
6. Re-check app, transaction-type and state rankings.
7. Check missing values, duplicate transaction identifiers and date coverage.
8. Treat suspected-fraud as a review flag, not a confirmed fraud outcome.

## Interpretation boundary

The tables above summarize the existing pivot outputs only. They should not be described as reconciled results for the full source dataset until the pivot-cache mismatch has been resolved.
