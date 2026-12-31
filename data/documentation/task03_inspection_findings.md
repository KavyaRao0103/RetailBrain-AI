
# RetailBrain AI - L0 Task 03 Inspection Findings

## 1. Duplicate Transaction
Transaction ID T_SIM001 appears twice with identical details.
The repeated record contributes an extra Rs. 80 to sales.
Only the duplicate copy should be removed.

## 2. Genuine Similar Purchases
T_SIM001 and T_SIM002 belong to different customers
and different orders. Both are genuine purchases
and must be retained.

## 3. Discount Verification
T_DISCOUNT:
Gross sales = Rs. 80
Discount = Rs. 8
Net sales = Rs. 72

## 4. Large Event Order
Order EVENT001 contains two product transactions.
Gross sales = Rs. 3,500
Total discount = Rs. 200
Net sales = Rs. 3,300

## 5. Missing and Zero-Sales Reports
S002 on 6 November 2026:
Confirmed zero sales (Rs. 0).

S001 on 10 November 2026:
Daily report is missing. Official reported sales
remain unknown. Transaction records show Rs. 180.

## 6. Sales Discrepancy
S002 on 5 November 2026:
Transaction total including duplicate = Rs. 600.
Transaction total after deduplication = Rs. 520.
Reported sales = Rs. 520.
Difference = Rs. 80, explained by the duplicate.

Note: The dataset is synthetic. The daily report
values were generated using deduplicated transactions,
so this is a simulated reconciliation rather than
independent real-world register evidence.

## Conclusion
The inspection identified the data-quality issues
and established evidence-based handling rules.
Raw transaction records remain unchanged.
