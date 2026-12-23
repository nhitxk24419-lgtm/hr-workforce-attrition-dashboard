# HR Workforce Planning & Attrition Analytics

A three-page Power BI report that compares headcount with plan, breaks down why employees leave, and looks at the factors linked to retention. The data covers January 2023 to December 2025. The report interface is in Vietnamese.

## Report pages

| Page | What it answers |
| --- | --- |
| Workforce and planning | How do headcount, FTE, and salary cost compare with plan and budget? How many open positions were filled or cancelled? |
| Attrition analysis | How many people left, for what reasons, and in which departments, roles, and locations? How do voluntary exits differ from restructuring? |
| Retention factors | How does voluntary attrition vary with engagement score, performance, tenure, and salary? Which employees may need attention? |

Slicers for department, location, job level, and year filter the report.

## Screenshots

**Workforce and planning (2025)**

![Workforce and planning page](images/01_workforce_planning.png)

**Attrition analysis (2025)**

![Attrition analysis page](images/02_attrition_analysis.png)

**Retention factors (2023–2025)**

![Retention factors page](images/03_retention_factors.png)

## Findings

- **Headcount.** Headcount grew from 622 to 999 over three years and ended 80 people (7.4%) below plan.
- **Restructuring.** In 2025, 95 of 144 exits came from a single restructuring in June.
- **Engagement.** Employees with engagement scores of 1–2 left voluntarily at 11.4% a year, against 0.9% for scores of 4–5. Performance rating and salary showed much smaller differences.

## Dataset at a glance

| Item | Value |
| --- | ---: |
| Employee records | 1,200 |
| Exits recorded | 206 |
| Voluntary exits | 81 |
| Involuntary exits | 125 |
| Exits attributed to company restructuring | 95 |

The workbook has nine related data tables (employees, monthly snapshots, events, compensation, performance, engagement, absence, recruitment, and workforce targets) and three lookup tables for department, location, and date.

## Open the project

1. Open [the Power BI report](dashboard/HR_Workforce_Dashboard.pbix) in Power BI Desktop for Windows.
2. To refresh the data, point **Transform data → Data source settings** to your copy of [the workbook](data/HR_Workforce_Planning_Attrition_Dataset.xlsx).

**Tools:** Power BI, DAX, Excel
