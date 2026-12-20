# Swynex Data Analyst Internship — Task 1: Clean Transaction Records

> **Data Notice:** All inputs and outputs in this project are **synthetic practice data** created for the Swynex simulated retail profitability project. No real customer records, credentials, or API keys are included.

## Tools & Setup
- **Language & Libraries:** Python 3, `pandas`, `numpy`
- **Inputs:** `retail-sales-raw.csv` (525 raw rows, 8 fields), `data-dictionary.xlsx`, `validation-template.csv`
- **Reproduce Workflow:**
  ```bash
  python clean_transactions.py
  ```

## Cleaning & Validation Steps
1. **Preserve raw input:** Loaded `retail-sales-raw.csv` as strings with whitespace trimming; never modified the raw file.
2. **Exact deduplication:** Removed 25 exact duplicate rows while keeping the first occurrence; distinct transactions with matching amounts were retained.
3. **Label normalization:** Standardized `region` and `category` casing (e.g., `home` -> `Home`, `electronics` -> `Electronics`, `office` -> `Office`, `accessories` -> `Accessories`).
4. **Strict date & price checks:** Parsed `date` using `%Y-%m-%d` and flagged missing/non-positive `unit_price`, `quantity`, or `unit_cost`.
5. **Quarantine & reconciliation:** Moved duplicate and invalid rows to `retail_sales_quarantined.csv` with `quarantine_reason`.
6. **Revenue calculation:** Calculated `gross_revenue = quantity * unit_price` and `net_revenue = quantity * unit_price` for non-returned valid records (`returned == 0`), else `0.0`.

## Reconciliation Summary
- **Raw input rows:** 525
- **Exact duplicates removed (kept first):** 25
- **Quarantined due to data quality issues:** 17
  - Invalid date only: 9
  - Missing/invalid `unit_price` only: 7
  - Both invalid date and missing `unit_price`: 1 (`ORD-0086`, raw row 256)
- **Clean accepted rows:** 483 (Non-returned: 444, Returned: 39)
- **Gross revenue (all clean):** `$754,970.00`
- **Net revenue (non-returned):** `$699,180.00`
- **Total cost (all clean):** `$489,739.93`

## Deliverables Included
- `clean_transactions.py` — Reproducible cleaning and validation script.
- `retail_sales_clean.csv` — Cleaned dataset with `gross_revenue` and `net_revenue`.
- `retail_sales_quarantined.csv` — Audit log of removed exact duplicates and quarantined invalid rows.
- `validation_log.csv` — Completed validation test cases (`T01`–`T03`) with expected results, observed results, and evidence.
- `README.md` — Tools, workflow, assumptions, limitations, and reconciliation report...

## Assumptions & Limitations
- Distinct orders sharing the same `order_id` were not all present as non-exact duplicates in this sample; exact row deduplication (`keep='first'`) was used per the Learning Guide.
- Quarantined rows are excluded from revenue totals rather than imputed.
- `validation_log.csv` currently fills `expected`, `observed`, `pass_fail`, and `evidence` directly from script output; if you attach screenshots, reference their filenames in the `evidence` column.
