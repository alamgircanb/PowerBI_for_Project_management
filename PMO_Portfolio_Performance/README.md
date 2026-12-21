# Power BI for Project Management: PMO Portfolio Performance

A three-page Power BI dashboard that a PMO analyst would use to report on a portfolio of projects, built from deliberately messy source data by **Md Alamgir Hossain**, PMP, CSM, ITIL.

**[Case study at pmport.ca](https://pmport.ca/portfolio/pmo-portfolio-performance-power-bi)** · [All projects in this repo](../README.md) · [Full portfolio](https://pmport.ca/portfolio) · [LinkedIn](https://www.linkedin.com/in/alamgircanb)

![PMO Portfolio Performance dashboard](images/page-1-portfolio-performance.png)

> **Fictional data.** Every agency, project, person and vendor in this dataset is invented for practice. Figures are as of 30 November 2026, in Canadian dollars, with an April to March fiscal year.

## The question

A provincial agency runs 28 projects in six programs. Spending looks close to budget, so is the portfolio on track? The dashboard answers that with earned value, not just budget minus actual.

## What the dashboard shows

| Measure | Value | What it means |
| --- | --- | --- |
| Budget | $22.12M | Full approved budget |
| Actual cost | $21.13M | Spent to date |
| CPI | 0.93 | Each dollar spent delivered 93 cents of planned work |
| SPI | 0.91 | Work is behind the plan |
| Forecast at completion (EAC) | $23.87M | About $1.75M over budget if costs continue at this rate |
| Milestones on time | 28% | 40 of 142 completed milestones finished on or before their planned date |

### Key findings

- **The portfolio only looks under budget.** About $1M of budget is left, but $2.5M of planned work is still to do. Earned value shows a $1.55M cost overrun on the work delivered so far.
- **Bought-in work drives the overrun.** Contractors (-$685K), construction and materials (-$570K), software (-$329K) and hardware (-$291K) are over. Internal labour is on target, and training and travel came in under.
- **Two hotspots explain over half of it:** contractors in Digital Modernization (-$441K) and construction in Community Infrastructure (-$434K).
- **One paused project skews a whole program.** Facilities Renewal looks behind (SPI 0.83), but with the on-hold Warehouse Consolidation project excluded it is on track (CPI 1.06, SPI 1.00).
- **Delays start early and are local.** Design has the most late milestones, and Moose Jaw projects are furthest behind schedule (SPI 0.72).

## Report pages

| Page | Purpose | Visuals |
| --- | --- | --- |
| [PMO Portfolio Performance](images/page-1-portfolio-performance.png) | Overall health | KPI cards, program table with CPI/SPI colour rules, CPI vs SPI quadrant, projects by status, cumulative budget vs actual (S-curve), budget vs actual by fiscal quarter |
| [Cost Analysis](images/page-2-cost-analysis.png) | Why costs are over | Insight cards, waterfall of cost variance by category, category table, spent vs complete gauge, CPI gauge, program × category matrix, spend by vendor |
| [Schedule and Regions](images/page-3-schedule-and-regions.png) | Where and when delays happen | Schedule cards, map of project cities, project schedule table, late milestones by phase, SPI and CPI by city |

## Data model

A star schema with 5 fact tables and 10 dimensions (one of them, DimDate, created in DAX).

| Fact table | Grain | Rows |
| --- | --- | --- |
| FactBudget | Project × cost category × month | 1,922 |
| FactActualCost | One transaction | 2,128 |
| FactTimesheet | Employee × project × week | 10,976 |
| FactMilestone | Project × phase | 168 |
| FactRisk | One risk or issue | 154 |

Dimensions: DimProject, DimProgram, DimDepartment, DimRegion, DimEmployee, DimVendor, DimCostCategory, DimPhase, DimRiskCategory and DimDate. All relationships are one-to-many and single direction. FactMilestone has an active relationship to DimDate on Planned Date and an inactive one on Actual Date.

More detail: [data model](docs/data-model.md).

## Data cleaning

The source workbook has 14 raw sheets with the kinds of problems found in real exports. All cleaning was done in Power Query, with automatic type detection turned off.

| Problem | Fix |
| --- | --- |
| Title rows above the header, a packed `Program\|Department\|Region` column | Remove top rows, split by delimiter |
| Project IDs written four ways (`PRJ-001`, `prj-001`, `PRJ001`, ` PRJ-001 `) | Trim, uppercase, rebuild the dash |
| Amounts as text: `$`, `CAD`, commas and `(brackets)` for credits | Replace values, then convert, keeping credits negative |
| Dates in three formats | Change type using locale (English, United States) |
| Budget months as 36 columns, with a total row and total column | Remove totals, unpivot other columns |
| Timesheet subtotal rows, `7.5 hrs` text, a lost decimal point (375 for 37.5) | Filter, replace, conditional custom column |
| `TBD`, `-` and `Open` in date columns | Replace with null first, then change type |
| `High`, `H`, `high`; `45K` and `45000` | Custom columns for 1–3 scores and numeric exposure |
| Duplicates, hidden spaces, mixed case, blank rows, missing vendors | Remove duplicates, trim, capitalize, add a "No Vendor" row |

Every table was checked against expected row counts and totals before modelling. Full steps: [data cleaning](docs/data-cleaning.md). The workbook's own `Cleaning_Guide` and `Check_Answers` tabs let you repeat the exercise.

## DAX measures

The main measures, with the full list in [DAX measures](docs/dax-measures.md):

```DAX
PlannedValue = CALCULATE([TotalBudget], DimDate[Date] <= DATE(2026,11,30))

EarnedValue =
SUMX(
    VALUES(DimProject[ProjectID]),
    CALCULATE([TotalBudget], REMOVEFILTERS(DimDate))
    * CALCULATE(
        SUMX(
            FILTER(FactMilestone, NOT ISBLANK(FactMilestone[Actual Date])),
            RELATED(DimPhase[WeightPct])
        ),
        REMOVEFILTERS(DimDate)
    )
)

CPI = DIVIDE([EarnedValue], [TotalActual])
SPI = DIVIDE([EarnedValue], [PlannedValue])
EAC = DIVIDE([TotalBudget], [CPI])
```

Earned value uses milestone weights: a phase earns its share of the project budget (Initiation 10%, Planning 10%, Design 20%, Build 35%, Testing 15%, Closeout 10%) only when its milestone is complete. This is deliberately conservative.

## Folder contents

| Path | Contents |
| --- | --- |
| [data/PMO_Messy_Dataset_PL300.xlsx](data/PMO_Messy_Dataset_PL300.xlsx) | Raw messy dataset, cleaning guide, model notes and answer key |
| [report/PMO_Performance.pbix](report/PMO_Performance.pbix) | Power BI Desktop report |
| [report/PMO_Performance.pdf](report/PMO_Performance.pdf) | All three pages as a PDF, for viewing without Power BI |
| [images](images) | Page screenshots and the report background |
| [docs](docs) | Data model, cleaning steps, DAX measures |

## How to open it

To look without installing anything, open the [PDF](report/PMO_Performance.pdf). To explore the interactive report:

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
2. Download `report/PMO_Performance.pbix` and `data/PMO_Messy_Dataset_PL300.xlsx`.
3. Open the report. If it can't find the workbook, go to **Transform data > Data source settings > Change source** and select the downloaded file, then **Refresh**.

To practise the cleaning yourself, start a new report from the workbook and follow its `Cleaning_Guide` tab.

## Skills shown

Power Query data cleaning · star schema design · DAX (CALCULATE, SUMX, FILTER, REMOVEFILTERS, TOPN, SWITCH) · earned value management · conditional formatting by measure · date table and time intelligence · map visuals · report design and storytelling for PMO stakeholders

## Author

**Md Alamgir Hossain**, PMP, CSM, ITIL · 12+ years in program and project management · [pmport.ca](https://pmport.ca) · [LinkedIn](https://www.linkedin.com/in/alamgircanb)
