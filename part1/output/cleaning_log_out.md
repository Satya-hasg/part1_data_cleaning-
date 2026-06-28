# Data Cleaning Log

## 1. List of Issues Found

-   Leading/trailing spaces and inconsistent casing
-   Missing values
-   Invalid dates and ship dates before order dates
-   Exact duplicates and conflicting duplicate Order IDs
-   Invalid discounts
-   Cancelled, refunded and failed-payment records

## 2. Cleaning Actions Performed

-   Standardized text fields
-   Standardized dates
-   Added calculated columns
-   Removed exact duplicates
-   Flagged conflicting duplicates
-   Applied business rules
-   Generated quality reports

## 3. Business Rules Applied

-   Missing Region/Ship Mode -\> Unknown
-   Missing Discount -\> 0 when valid
-   Negative/over-range Discount -\> Invalid
-   Cancelled/Failed -\> Excluded from completed sales
-   Refunded -\> Separate summary
-   Ship Date before Order Date -\> Invalid

## 4. Assumptions Made

-   Percentage discounts converted to decimal.
-   Conflicting duplicate Order IDs retained for review.

## 5. Records Removed

-   Exact duplicate records only.

## 6. Records Flagged

-   Conflicting duplicates
-   Invalid discounts
-   Invalid dates
-   Cancelled, refunded and failed-payment records

## 7. Limitations

-   Some flagged records require manual review.
-   Native Excel PivotTables were not created programmatically.
