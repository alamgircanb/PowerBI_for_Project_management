# DAX measures

[Back to the project](../README.md)

All measures live in a `_Measures` table. Values are for the whole portfolio, with no filters, as of 30 November 2026.

## Date table

```DAX
DimDate =
ADDCOLUMNS(
    CALENDAR(DATE(2024,4,1), DATE(2027,3,31)),
    "Year", YEAR([Date]),
    "MonthNo", MONTH([Date]),
    "YearMonth", FORMAT([Date], "YYYY-MM"),
    "FiscalYear", "FY" & YEAR(EDATE([Date], -3)) & "-" & RIGHT(YEAR(EDATE([Date], -3)) + 1, 2),
    "FiscalQuarter", "Q" & ROUNDUP(MONTH(EDATE([Date], -3)) / 3, 0)
)
```

## Cost and earned value

| Measure | Value |
| --- | --- |
| TotalBudget | $22,119,980 |
| TotalActual | $21,126,140 |
| PlannedValue | $21,612,930 |
| EarnedValue | $19,577,161 |
| CPI | 0.93 |
| SPI | 0.91 |
| CostVariance | -$1,548,979 |
| ScheduleVariance | -$2,035,769 |
| EAC | $23,870,151 |

```DAX
TotalBudget = SUM(FactBudget[BudgetAmount])
TotalActual = SUM(FactActualCost[Amount])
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
CostVariance = [EarnedValue] - [TotalActual]
ScheduleVariance = [EarnedValue] - [PlannedValue]
EAC = DIVIDE([TotalBudget], [CPI])

PctSpent = DIVIDE([TotalActual], [TotalBudget])        -- 95.5%
PctComplete = DIVIDE([EarnedValue], [TotalBudget])     -- 88.5%
```

EAC at the total row uses the portfolio CPI, so it does not equal the sum of the program rows. That is expected for ratio-based measures.

## S-curve

```DAX
CumBudget =
CALCULATE([TotalBudget], FILTER(ALL(DimDate), DimDate[Date] <= MAX(DimDate[Date])))

CumActual =
IF(
    MIN(DimDate[Date]) > DATE(2026,11,30), BLANK(),
    CALCULATE([TotalActual], FILTER(ALL(DimDate), DimDate[Date] <= MAX(DimDate[Date])))
)
```

## Schedule, risk and counts

| Measure | Value |
| --- | --- |
| MilestonesCompleted | 142 |
| LateMilestones | 102 |
| OnTimePct | 28.2% |
| AvgDaysLate | 44.3 |
| OpenRisks | 12 |
| OpenExposure | $516,000 |
| ProjectCount | 28 |

```DAX
MilestonesCompleted = COUNT(FactMilestone[Actual Date])

LateMilestones =
COUNTROWS(
    FILTER(
        FactMilestone,
        NOT ISBLANK(FactMilestone[Actual Date])
            && FactMilestone[Actual Date] > FactMilestone[Planned Date]
    )
)

OnTimePct = DIVIDE([MilestonesCompleted] - [LateMilestones], [MilestonesCompleted])

AvgDaysLate =
AVERAGEX(
    FILTER(FactMilestone, NOT ISBLANK(FactMilestone[Actual Date])),
    INT(FactMilestone[Actual Date] - FactMilestone[Planned Date])
)

OpenRisks = COUNTROWS(FILTER(FactRisk, ISBLANK(FactRisk[Closed Date])))
OpenExposure = CALCULATE(SUM(FactRisk[ExposureAmount]), ISBLANK(FactRisk[Closed Date]))
ProjectCount = DISTINCTCOUNT(DimProject[ProjectID])
```

## Insight cards

These return text, and change with every slicer.

| Measure | Value |
| --- | --- |
| WorstProgram | Digital Modernization |
| BiggestOverrun | Contractors (-$684,543) |
| BiggestSaving | Training (+$177,621) |
| TopVendor | Maple Ridge Contracting |

```DAX
WorstProgram =
FIRSTNONBLANK(TOPN(1, VALUES(DimProgram[ProgramName]), [CPI], ASC), 1)

WorstCategory =
FIRSTNONBLANK(TOPN(1, VALUES(DimCostCategory[CostCategory]), [CostVariance], ASC), 1)

BiggestOverrun =
VAR worst = [WorstCategory]
VAR amt = MINX(VALUES(DimCostCategory[CostCategory]), [CostVariance])
RETURN worst & " (" & FORMAT(amt, "$#,##0") & ")"

BiggestSaving =
VAR best =
    FIRSTNONBLANK(TOPN(1, VALUES(DimCostCategory[CostCategory]), [CostVariance], DESC), 1)
VAR amt = MAXX(VALUES(DimCostCategory[CostCategory]), [CostVariance])
RETURN best & " (+" & FORMAT(amt, "$#,##0") & ")"

TopVendor =
FIRSTNONBLANK(
    TOPN(
        1,
        FILTER(VALUES(DimVendor[VendorName]), DimVendor[VendorName] <> "No Vendor"),
        [TotalActual],
        DESC
    ),
    1
)
```

## Conditional formatting

```DAX
CPIColor =
SWITCH(
    TRUE(),
    ISBLANK([CPI]), BLANK(),
    ROUND([CPI], 2) < 0.9, "#F8C9C4",
    ROUND([CPI], 2) < 1, "#FCE4B0",
    "#C8E6C9"
)
```

SPIColor is the same with `[SPI]`. Red is below 0.90, amber 0.90 to 0.99, green 1.00 and above. These limits are a choice for this report, not a standard.

## Calculated column

```DAX
Location = DimRegion[City] & ", " & DimRegion[Province] & ", " & DimRegion[Country]
```

Data category: Place.
