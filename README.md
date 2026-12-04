# People Analytics | Power BI portfolio project

## Business objective
Explore workforce composition, observed attrition status, compensation and employee experience in a fictional European company. All 1,500 records are synthetic, generated with seed 42. No real employer or employee data. Attrition share is a cross-sectional proportion, not annual turnover; no dates are provided. Salary is annualized in EUR, not actual payroll expense. Associations are built into the simulation and are not causal evidence.

## Setup
1. Open Power BI Desktop on Windows. Get Data > Text/CSV > Employees.csv. Select Transform Data.
2. Name the query Employees. Set EmployeeID, Age, TenureYears, Satisfaction, AnnualSalaryEUR, PerformanceRating, TrainingHours to whole number; other columns to text. Check no missing IDs and no duplicates. Close & Apply.
3. Modeling > New measure: paste each of the ten measures in DAX_measures.txt separately. Add Tenure Band using New column (not New measure). Format Attrition Share as percentage, salary and payroll as EUR, averages to 1 decimal.
4. View > Themes > Browse for themes > Theme.json. Use 16:9 canvas. Create three pages below. Add Department and Location slicers to each page; optionally sync them. Avoid filtering by Attrition on the overview as it makes the share trivial.

## Page 1 — Workforce overview
Top row: Total Employees, Active Employees, Employees Left, Attrition Share. Middle: clustered bar Department / Total Employees; stacked column Location / Active Employees and Employees Left. Bottom: column Tenure Band / Total Employees; bar Department / Average Satisfaction.
## Page 2 — Retention diagnostics
Top: Attrition Share, Average Satisfaction, Average Tenure. Middle: bar Department / Attrition Share; column Satisfaction / Attrition Share. Bottom: clustered column Overtime / Attrition Share; matrix Department by Tenure Band with Total Employees and Attrition Share. Show headcount in chart tooltips. Do not infer causation.
## Page 3 — Compensation and development
Top: Active Annual Payroll, Average Active Salary, Average Training Hours. Middle: bar Department / Average Active Salary; column Location / Active Annual Payroll. Bottom: scatter Average Training Hours vs Average Performance with Department as detail/category; matrix Department / Average Training Hours, Average Performance, Active Employees.

## Validation — unfiltered expected results
- Total Employees: 1,500
- Active Employees: 1,281
- Employees Left: 219
- Attrition Share: 14.60%
- Active Annual Payroll: EUR 72,605,900
- Average Active Salary: EUR 56,679.08

## Data dictionary
EmployeeID: unique fictional worker; Department and Location: organizational categories; Age and TenureYears: whole years; Satisfaction and PerformanceRating: ordinal 1–5; Overtime: Yes/No; AnnualSalaryEUR: annualized salary; TrainingHours: simulated hours with unspecified period; Attrition: observed status Yes (left) or No (active). One row per employee.

## Portfolio description
Designed a three-page HR analytics report using Power Query, DAX, and interactive slicers to explore employee retention, compensation and development on synthetic workforce data. Validated measures against independently calculated totals.

## Delivery limitation
This is a build kit, not a native PBIX report. Visuals and DAX must be assembled in Power BI Desktop; they have not been executed in Power BI. On macOS use a Windows VM or remote Windows computer for Desktop.
