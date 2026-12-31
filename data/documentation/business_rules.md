
# RetailBrain AI - Business Rules

## Business Name
FreshLoaf Bakery

## Business Scope
Two bakery stores:
1. S001 - FreshLoaf College Store
2. S002 - FreshLoaf Family Store

## Products
1. P001 - White Bread - Rs. 40
2. P002 - Whole Wheat Bread - Rs. 50

## Sales Channels
1. Counter
2. Online

## Reporting Period
2 November 2026 to 15 November 2026.

## Reporting Rules
- Each store submits one daily report.
- Reporting deadline is 10 AM the following day.
- Currency is Indian Rupees.
- Discounts are deducted from gross sales.
- Genuine similar purchases are retained.
- Large college orders are identified separately.
- Duplicate uploads are preserved in raw records.
- Zero sales and missing reports are treated differently.
- Missing sales information is represented as unknown.

## Reporting Scenarios
- Discounted transactions included.
- Genuine similar purchases included.
- College event bulk order included.
- Confirmed zero-sales report included.
- Missing daily report included.
- Duplicate uploaded transaction included.

## Data Sources
- stores.csv
- products.csv
- transactions_raw.csv
- daily_reports.csv

## Data Authenticity
All records are synthetically generated for educational
and demonstration purposes.

## Limitations
The dataset is fictional. Daily report totals are simulated
using the transaction records, with the known duplicate
excluded. Independent source reconciliation has not yet
been performed.
