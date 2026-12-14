# Hospital Lab Results: Excel Data Cleaning

Cleaning a messy 1,500-row lab results dataset from three hospitals, using Excel. Every change is documented in a cleaning log inside the workbook.

## The problem

The raw data came from three hospitals and recorded the same tests in different ways, which made results impossible to compare or average. Main issues:

- **9 spellings for 3 tests** (e.g. "Serum Cholesterol", "Total Chol", "Cholesterol")
- **Mixed units:** glucose and cholesterol in both mg/dL and mmol/L
- **Missing results in 4 different forms:** blank cells, `-999`, `not collected`, and `N/A`
- **7 impossible glucose values** (six readings of exactly 500 and one of 1860, all labeled mmol/L)
- **Reference ranges in 9 text formats**, many written for a different unit than the row's unit

## What I did

| Step | Fix | Rows |
|---|---|---|
| 1 | Mapped 9 test names to 3 using a lookup table | 1,500 |
| 2 | Replaced `-999` placeholders with blanks | 36 |
| 3 | Replaced `not collected` with blanks | 26 |
| 4 | Replaced `N/A` with blanks | 16 |
| 5 | Converted mg/dL to mmol/L (glucose ÷ 18.016, cholesterol ÷ 38.67) | 483 |
| 6 | Blanked and flagged impossible glucose values | 7 |
| 7 | Converted 9 reference range formats to numeric low/high limits | 1,500 |
| 8 | Checked patient IDs, dates, spaces, and duplicates (no problems found) | 1,500 |

After cleaning, 108 of 1,500 test values (7.2%) are blank: 23 were blank in the source, plus the 85 created by the steps above.

## Key decisions

- **Missing values became blanks, not guesses.** Filling in averages would invent data that was never measured.
- **Impossible values were blanked, not corrected.** The 1860 may be a typo for 186 mg/dL, but that can't be verified.
- **Original columns were kept.** Cleaned values sit in new columns (green headers) beside the originals (gray headers).
- **Verification:** every fix was checked with a count (for example, `COUNTIF` and `COUNTBLANK`) before moving on.

## Things to know

- Glucose and fasting glucose were treated as comparable for this project.
- HbA1c has three different upper limits in the source (5.6, 5.7, 6.0). I kept them as recorded.
- 343 of 760 patient IDs appear at more than one hospital, so unique patients should be counted using hospital + patient ID together.

## Workbook contents

`cleaned_lab_results.xlsx` has four sheets:

- **Cleaned Data:** the dataset with original and cleaned columns
- **Cleaning Log:** every problem, fix, row count, and reason
- **Mapping:** test name lookup table
- **RangeMap:** reference range lookup table

## Data source

[Multi-Hospital Lab Results (Messy Data)](https://www.kaggle.com/datasets/nudratabbas/multi-hospital-lab-results-messy-data) by Nudrat Abbas on Kaggle, described there as "a realistic messy dataset for lab data standardization and cleaning." It is a practice dataset, and I have not verified that it contains real patient records. I haven't verified its license, so the original file is not included here. Please download it from Kaggle.

## Tools

Excel: filters, Find and Replace, XLOOKUP, INDEX/MATCH, COUNTIF, and COUNTBLANK.

By [ajayiayonimofe](https://github.com/ajayiayonimofe)
