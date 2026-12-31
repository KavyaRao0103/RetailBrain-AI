# RetailBrain AI - L0 Evidence Report

## Project
FreshLoaf Bakery - RetailBrain AI

## Dataset Period
2 November 2026 to 15 November 2026

## Completed Tasks

### Task 01 - Dataset Preparation
Created synthetic store, product, transaction and daily report datasets.

### Task 02 - Data Integration
Combined transaction, store and product records.
Generated preliminary daily sales summary and identified discrepancies.

### Task 03 - Data Inspection
Investigated duplicate transactions, genuine similar purchases, discounts, event orders, missing reports and zero-sales reports.

### Task 04 - Data Cleaning
Removed one confirmed duplicate transaction.
Retained genuine purchases and validated the cleaned dataset.

### Task 05 - Final Sales Summary and Verification
Generated final daily sales summary and independently recalculated totals from the cleaned transaction dataset.

### Task 06 - Business Analysis
Analyzed product, store and sales-channel performance.
Evaluated hypothetical price and quantity increase scenarios.

## Verified Business Totals

- Gross Sales: Rs. 11,210
- Total Discount: Rs. 208
- Net Sales: Rs. 11,002
- Total Quantity: 252

## Important Data Quality Findings

- One exact duplicate transaction removed.
- One missing daily report retained as unknown.
- One confirmed zero-sales report retained as zero.
- Genuine similar purchases retained.
- Event order transactions retained separately.

## Evidence Files

- cleaned_transactions.csv
- final_daily_sales_summary.csv
- verified_sales_totals.csv
- preliminary_daily_summary.csv
- combined_transactions.csv
- task02_findings.md
- task03_inspection_findings.md
- task04_final_results.md
- task06_business_analysis.md
- business_rules.md

## Data Integrity

Original raw data was preserved.
All data is synthetic and intended for educational demonstration.
