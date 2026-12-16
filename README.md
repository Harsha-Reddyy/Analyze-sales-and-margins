PURPOSE
Net sales and gross profit by month and category, with region, margin and return rate. Data is synthetic.
TOOLS
Python 3 (pandas, openpyxl); Excel or LibreOffice for formulas.
STEPS
Raw_Data (unchanged input) > cleaning rules in scripts/clean.py > Clean_Data and Exclusions > SUMIFS summaries > Reconciliation > Findings.
CLEANING RULES
Trim spaces and title-case region and category. Remove exact duplicates (keep first). Exclude invalid dates, unknown region/category, non-positive or fractional quantity, missing or non-positive price, missing or negative cost, returned not 0/1, and conflicting order_ids.
ASSUMPTIONS
The Task 01 cleaned file was not supplied, so the rules above stand in for it. returned=1 rows are excluded from sales and cost but counted in the return rate. No currency, tax or discounts are given.
LIMITATIONS
Rows with a bad date or missing price are excluded, not imputed, even where only month totals need the date. Totals may understate activity. Data ends 30 May 2026.
