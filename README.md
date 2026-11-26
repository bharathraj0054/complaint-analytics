# Financial Complaint Analytics (Excel + SQL + Power BI)

Customer-experience analytics project on **5,000 fictional** financial-services complaint records: clean the data, analyse it with SQL, report it in Power BI, and recommend actions.

## Headline results
| KPI | Value |
|---|---|
| Total complaints (unique) | **4,975** (5,000 raw minus 25 duplicates) |
| Open / Closed | **310 / 4,665** |
| Timely response rate (closed only) | **90.1%** |
| Average response time (closed only) | **8.76 days** (15-day deadline on every record) |

Key findings: credit card is the top product (23.9%); unexpected fees is the top issue (11.0%); monthly volume is flat (no significant trend); Atlas Consumer Finance and Cedar Finance (about 82%) and mortgage (81%) lag on timeliness; all 310 open complaints are already past due. Full write-up: `analysis/Complaint_Analysis_Report.pdf`.

## Repository map
| Path | What it is |
|---|---|
| `data/raw/complaints_raw.csv` | Original CSV, untouched |
| `data/cleaned/complaints_cleaned_workbook.xlsx` | Cleaned workbook: Cleaned_Data, Cleaning_Log, Duplicates_Removed, KPI_Check (live formulas), Product_Standardisation |
| `data/cleaned/complaints_cleaned.csv` | Cleaned data for SQL and Power BI |
| `sql/complaint_analysis.sql` | 12 explained queries (15 statements) |
| `powerbi/` | `measures.dax`, `theme.json`, `BUILD_GUIDE.md` and (once built) `complaints_report.pbix` |
| `screenshots/` | `dashboard_layout_preview.png` (layout mock-up); add your real Power BI screenshot as `dashboard_screenshot.png` |
| `analysis/Complaint_Analysis_Report.pdf` | 5 findings, 3 recommendations, limitations |
| `scripts/` | Reproducible pipeline (`01_clean.py` ... `04_build_pdf.py`) |
| `AI_USAGE.md` | AI assistance and verification record |

## Reproduce
```bash
pip install -r requirements.txt
python scripts/01_clean.py        # cleaning + log
python scripts/02_run_sql.py      # loads SQLite and runs sql/complaint_analysis.sql
python scripts/03_build_excel.py  # workbook
python scripts/04_build_pdf.py    # report
```
Run from the repository root.

## Cleaning summary (details in the Cleaning_Log sheet)
- **Duplicates:** 25 exact duplicate rows (same complaint_id) removed, first kept.
- **Product categories:** 26 labels with stray spaces/case standardised to 6 categories; 17 channel labels also trimmed.
- **Missing location:** 49 blank states set to `Unknown` (not guessed), flagged, kept in non-geographic analysis.
- **Dates:** all valid; none in the future; none responded before received; every due date is received + 15 days.
- **Response consistency:** 0 conflicts between status, response text, response date and timely flag. 310 blank response dates and timely flags are valid because those complaints are Open.
- **Partial month:** October 2026 stops at 15 Oct and is flagged.

## Metric definitions
- Response time = `date_company_responded` - `date_received` (calendar days).
- Timely = responded on or before `response_due_date`.
- **Open complaints are excluded from both response metrics.**

## Interpretation cautions
Complaint counts are not rates: company sizes differ and are unknown, so more complaints does not mean worse performance. A timely response does not mean the customer was satisfied. All organisations and records are fictional.

## Power BI
Power BI Desktop is needed to create the `.pbix`. Follow `powerbi/BUILD_GUIDE.md`, paste `powerbi/measures.dax`, and validate against the numbers above before saving.
