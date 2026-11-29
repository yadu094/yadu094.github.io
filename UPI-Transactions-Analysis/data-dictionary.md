# Data Dictionary — UPI Transactions

The source workbook includes transaction, customer, merchant, payment and risk-related fields. The following describes the field groups visible in the workbook structure.

| Field / field group | Analytical use |
|---|---|
| Transaction ID | Transaction-level reference and duplicate checks |
| Date and time | Trend analysis, daily/monthly patterns and time-of-day analysis |
| UPI app | App-wise transaction count and amount comparisons |
| Customer ID | Customer-level activity analysis |
| Age / gender | Demographic segmentation, where appropriate |
| State / city | Geographic comparisons |
| Merchant category | Merchant-category transaction analysis |
| Transaction type | P2P, P2M and other payment-type comparisons |
| Payment mode | Payment method mix |
| Bank | Bank-wise comparisons |
| Amount | Transaction value and average amount |
| Cashback / fees | Cost and incentive analysis |
| Status | Successful, failed and pending outcome analysis |
| Failure reason | Categorization of failed transactions |
| Device operating system | Device/platform segmentation |
| Risk score | Risk-oriented exploratory analysis |
| Suspected-fraud flag | Records requiring further review; not proof of fraud |

Use only the fields actually present in the workbook and validate their data types and completeness before analysis. Do not publish customer-level or transaction-identifying information.
