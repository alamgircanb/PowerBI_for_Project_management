# Data model

[Back to the project](../README.md)

A star schema with 5 fact tables and 10 dimension tables. Program, department and region form a small snowflake through DimProject.

## Fact tables

| Table | Grain | Rows | Key columns | Measures built on it |
| --- | --- | --- | --- | --- |
| FactBudget | Project × cost category × month | 1,922 | ProjectID, CostCategoryID, Month | Budget, planned value, cumulative budget |
| FactActualCost | One transaction | 2,128 | TransactionID, ProjectID, CostCategoryID, VendorID, Transaction Date | Actual cost, cumulative actual |
| FactTimesheet | Employee × project × week | 10,976 | TimesheetID, EmployeeID, ProjectID, WeekEnding | Hours |
| FactMilestone | Project × phase | 168 | MilestoneID, ProjectID, PhaseID, Planned Date, Actual Date | Earned value, late milestones |
| FactRisk | One risk or issue | 154 | RiskID, ProjectID, RiskCategoryID, OwnerEmployeeID, Opened Date, Closed Date | Open risks, exposure |

## Dimension tables

| Table | Rows | Main columns |
| --- | --- | --- |
| DimProject | 28 | ProjectID, Project Name, ProgramID, DepartmentID, RegionID, Project Manager, Priority, Status, Start Month |
| DimProgram | 6 | ProgramID, ProgramName, Portfolio |
| DimDepartment | 8 | DepartmentID, DepartmentName |
| DimRegion | 6 | RegionID, City, Zone, Province, Country, Location |
| DimEmployee | 40 | EmployeeID, EmployeeName, Role, Home Department, Hourly Rate, Hire Date |
| DimVendor | 13 | VendorID, VendorName, VendorType, Province (includes VEN-00, No Vendor) |
| DimCostCategory | 7 | CostCategoryID, CostCategory, CostGroup |
| DimPhase | 6 | PhaseID, PhaseName, PhaseOrder, WeightPct |
| DimRiskCategory | 8 | RiskCategoryID, RiskCategory |
| DimDate | 1,095 | Date, Year, MonthNo, YearMonth, FiscalYear, FiscalQuarter |

## Relationships

All are one-to-many, single direction, from the dimension to the fact.

| From | To |
| --- | --- |
| DimProgram[ProgramID] | DimProject[ProgramID] |
| DimDepartment[DepartmentID] | DimProject[DepartmentID] |
| DimRegion[RegionID] | DimProject[RegionID] |
| DimProject[ProjectID] | ProjectID in all 5 fact tables |
| DimCostCategory[CostCategoryID] | FactBudget, FactActualCost |
| DimVendor[VendorID] | FactActualCost |
| DimEmployee[EmployeeID] | FactTimesheet[EmployeeID], FactRisk[OwnerEmployeeID] |
| DimPhase[PhaseID] | FactMilestone |
| DimRiskCategory[RiskCategoryID] | FactRisk |
| DimDate[Date] | FactBudget[Month], FactActualCost[Transaction Date], FactTimesheet[WeekEnding], FactRisk[Opened Date], FactMilestone[Planned Date] |
| DimDate[Date] | FactMilestone[Actual Date] (inactive, for USERELATIONSHIP) |

That is 21 relationships: 20 active and 1 inactive.

## Design choices

- **Earned value is milestone-based.** A phase earns its weight of the project budget only once its milestone has an actual date. Partly finished phases earn nothing, so CPI and SPI are slightly conservative.
- **Earned value ignores date filters** (REMOVEFILTERS on DimDate). Read CPI and SPI without a date slicer.
- **Budget is not set by vendor.** Vendor visuals show actual spend only, never variance or CPI.
- **A "No Vendor" row (VEN-00)** holds internal labour, so it doesn't show up as a blank.
- **Unfinished milestones and open risks keep blank dates.** Blank means "not yet", and the measures depend on it.
- **DimDate** runs from 1 April 2024 to 31 March 2027 and is marked as the date table. The fiscal year runs April to March.
- **Location** in DimRegion combines City, Province and Country, with the Place data category, so the map finds the right cities.
