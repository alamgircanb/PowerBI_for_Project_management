# Data cleaning

[Back to the project](../README.md)

All cleaning was done in Power Query. The source is [PMO_Messy_Dataset_PL300.xlsx](../data/PMO_Messy_Dataset_PL300.xlsx): 14 raw sheets, plus a step-by-step `Cleaning_Guide` and a `Check_Answers` tab.

## Setup

- **Type detection off** (Options > Current File > Data Load), so no step guesses a type before the data is clean.
- **Column quality and column distribution** turned on, with profiling over the entire data set.
- Each query renamed from `Raw_` to `Dim` or `Fact` once clean.

## Dimension tables

| Table | Problem | Fix |
| --- | --- | --- |
| DimProgram | Portfolio filled only on the first row of each group | Fill down |
| DimProject | Three title rows above the header | Remove top rows, use first row as headers |
| | Program, department and region IDs in one column | Split by `\|` |
| | Mixed case, hidden spaces, five spellings of status | Trim, capitalize each word, replace values with match entire cell contents |
| | Duplicate projects, dates as text | Remove duplicates, change type using locale |
| DimDepartment | Blank rows, leading and trailing spaces | Remove blank rows, trim |
| DimRegion | Cities in capitals | Capitalize each word |
| DimEmployee | Names as "Last, First" | Split by comma, trim, merge first then last |
| | Rates as text, such as `$62.50/hr` | Remove `$` and `/hr`, convert to decimal |
| | Mixed role case, three date formats, duplicates | Trim, capitalize, change type using locale, remove duplicates |
| DimVendor | Mixed case, missing provinces, duplicates | Trim, capitalize, replace null with Unknown, remove duplicates |
| | Internal labour has no vendor | Appended a VEN-00 "No Vendor" row |
| DimPhase | Weight stored as text, such as `10%` | Convert to percentage |
| DimRiskCategory | Mixed case and spaces | Trim, capitalize |
| DimCostCategory | Already clean | Types set only |

## Fact tables

| Table | Problem | Fix |
| --- | --- | --- |
| FactBudget | Grand Total row and Total column would double the budget | Filter out the row, remove the column |
| | 36 month columns | Unpivot other columns |
| | Months as text, such as `Apr 2024` | Add prefix `1 `, change type using locale |
| FactActualCost | Project IDs written four ways | Trim, uppercase, remove `-`, replace `PRJ` with `PRJ-` |
| | Five test rows for PRJ-999 | Filtered out |
| | Amounts with `$`, `CAD`, commas and `(brackets)` | Removed symbols, `(` to `-`, so credits stay negative |
| | Blank and `N/A` vendors | Replaced with VEN-00 |
| | Three date formats, 35 duplicate transactions | Change type using locale, remove duplicates |
| FactTimesheet | Monthly subtotal rows | Filtered out rows with no TimesheetID |
| | Hours as text, such as `7.5 hrs` | Removed ` hrs`, converted |
| | 40 entries lost a decimal point (375 for 37.5) | `if [Hours] > 60 then [Hours] / 10 else [Hours]` |
| FactMilestone | `TBD` and `-` in Actual Date | Replaced with null first, then changed type |
| FactRisk | `Open` in Closed Date | Replaced with null first, then changed type |
| | `High`, `H`, `high` | LikelihoodScore and ImpactScore custom columns (1 to 3) |
| | Exposure as `45K` and `45000` | ExposureAmount custom column |
| | Owner IDs lost their dash | Replaced `EMP` with `EMP-` to match DimEmployee |

## Lessons from the cleaning

- **Trim first.** A distinct count one higher than expected was a hidden trailing space.
- **Clean placeholder text before changing the type.** Converting first turns `TBD` into errors, and Replace Errors can then hide real problems.
- **Keep meaningful blanks.** Unfinished milestones and open risks stay null; removing them would drop 26 milestones and all 12 open risks.
- **Check keys on both sides of a relationship.** A mismatch such as `EMP010` against `EMP-010` gives no error, only a (Blank) row in the visuals.
- **Count before and after.** Every table was checked against the row counts and totals in `Check_Answers`.

## Check totals

| Check | Value |
| --- | --- |
| Total budget | $22,119,980 |
| Total actual | $21,126,140.07 |
| Total hours | 90,092 |
| Completed milestones | 142 |
| Open risks and issues | 12 |
| Open exposure | $516,000 |
