# Task 02 – Analyze Sales and Margins
**SWYNEX Data Analyst Internship · Curriculum V2**
All data is **synthetic / fictional practice data** supplied with the task. No credentials or personal data are included.

## Objective
Compute **net sales and gross profit by month and category** (also by region) from the cleaned Task 01 transactions, with margin % and return rate, reconcile totals to Task 01, and explain the results.

## Original → output workflow
```
input/retail-sales-raw.csv (525 rows, unchanged)
   │  Task 01 cleaning (25 exact duplicates removed, 17 rows quarantined)
   ▼
input/clean_transactions.csv (483 rows)  +  input/analysis-template.xlsx
   │  analyze_sales.py   (validates input → builds formula-driven workbook + independent pandas summaries)
   ▼
output/sales_margin_analysis.xlsx   output/*_summary.csv   output/findings.md
   │  make_report.py
   ▼
output/findings_report.pdf
```

## Results
| Measure | Value |
|---|---|
| Valid transactions (Task 01 clean rows) | 483 (444 sold, 39 returned) |
| **Net sales** | **699,180.00** |
| Cost of goods | 454,517.12 |
| **Gross profit** | **244,662.88** |
| Gross margin % | 35.0% |
| Return rate (39 / 483 transactions) | 8.1% |
| Reconciliation: 525 raw − 25 duplicates − 17 quarantined = 483 | PASS |
| Net sales and gross profit equal on every view (month×category, month×region×category, month / category / region roll-ups) | PASS |

### Findings (all numbers computed by the script – see `output/findings.md` and the PDF)
1. **Category:** Home had the highest net sales (190,450.00, 27.2% of total) and best margin (36.0%); Office had the weakest margin (33.9%).
2. **Month:** March had the highest net sales (150,400.00) but the lowest margin (33.1%); February had the best margin (37.1%) on lower sales (138,590.00).
3. **Returns:** the monthly return rate ranged from 4.0% (May) to 11.7% (February); Electronics had the highest category return rate (10.1%), Office the lowest (6.0%).
4. **Biggest swing:** Home went from a 41.4% margin in February to 29.2% in March (12.2 percentage points).
5. **Regions:** South had the lowest net sales (142,400.00), lowest margin (33.6%) and highest return rate (9.7%).
(Full text with all six findings: `output/findings.md`.)

## Files
| File | Purpose |
|---|---|
| `output/sales_margin_analysis.xlsx` | **Analysis workbook** (built on the SWYNEX template). Sheets: Summary (KPIs + reconciliation checks), Findings, Month_Category (**required view**), Analysis (template layout: month × region × category), Rollups, Clean_Data, Notes. All figures are Excel formulas on `Clean_Data` |
| `output/findings_report.pdf` | **Findings report** (4 pages: KPIs, findings, method, reconciliation, charts, tables, validation, limitations) |
| `output/findings.md` | Findings as text |
| `output/*_summary.csv` | Same measures calculated independently in pandas (used to validate the workbook) |
| `output/charts/` | Chart images used in the PDF |
| `validation_results.csv` | Validation cases (expected / observed / pass_fail / evidence) in the `validation-template.csv` columns |
| `tests/` | Test runner, synthetic inputs (`SYNTHETIC_*.csv`), logs and the recalculated workbook used as evidence |
| `analyze_sales.py`, `make_report.py` | Pipeline scripts |
| `input/` | Original inputs: raw data, Task 01 clean data and quality log, data dictionary, template |

## How to reproduce
Requirements: Python 3.9+, `pandas`, `openpyxl`, `matplotlib`, `reportlab`; LibreOffice (only for recalculating the workbook and for tests).
```
python analyze_sales.py input/clean_transactions.csv output --task1-log input/task01_quality_log.csv
# formulas calculate automatically when opened in Excel. To store calculated values in the file, recalculate with LibreOffice
# (e.g. soffice --headless --convert-to xlsx --outdir tmp output/sales_margin_analysis.xlsx, then copy back)
python tests/run_tests.py       # regenerates validation_results.csv and tests/logs/*
python make_report.py           # regenerates output/findings_report.pdf
```

## Definitions and assumptions (from `kpi-definitions.pdf` and the learning guide)
1. Input = **Task 01 clean rows only** (483). Quarantined and duplicate rows are excluded and reconciled (525 − 25 − 17 = 483).
2. **Returned rows (`returned=1`) are excluded from net sales and cost**; they still count in return-rate transaction counts.
3. Net sales = Σ quantity × unit_price; cost = Σ quantity × unit_cost; gross profit = net sales − cost.
4. Margin % = gross profit / net sales, shown as **N/A** when net sales is zero (no #DIV/0!). Return rate = returned valid transactions / all valid transactions, N/A with no transactions.
5. Month = calendar month of the order date (YYYY-MM).
6. The script **rejects** input that breaks documented constraints (invalid date, quantity not a positive whole number, price ≤ 0, returned not 0/1, repeated order_id) instead of analysing it.
7. Workbook colour code: blue font = input, black = formula.

## Validation summary (see `validation_results.csv`)
| ID | Case | Result |
|---|---|---|
| T01 | Normal input: workbook formulas vs independent csv-module calculation, all reconciliation checks, 0 formula errors | PASS |
| T02 | Missing / empty input (0-byte, header-only, nonexistent) | PASS |
| T03 | Constraint violations (synthetic) rejected with clear message | PASS |
| T04 | Hand-calculated 4-row dataset (net sales 450, gross profit 130, margin 28.89%, return rate 33.33%) | PASS |
| T05 | Zero denominator → margin shows N/A | PASS |
| T06 | Required column missing | PASS |
| T07 | Input files unchanged (SHA-256) | PASS |

Results are computed by `tests/run_tests.py` from actual outputs; nothing is marked PASS by hand.

## Limitations
- Five months of synthetic data (Jan–May 2026); no discount, tax or shipping fields, so margin is product-level gross margin only.
- Groups are small (about 17–29 transactions per month and category), so single-cell differences are noisy; findings describe what happened and do not prove causes.
- The text on the Findings sheet is a snapshot; the numeric sheets recalculate if data changes, the text does not.
- Rows quarantined in Task 01 (invalid dates, missing prices) are not included; the analysis could change if they were repaired.
