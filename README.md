# HR Analytics: Employee Attrition Dashboard

## Problem
Why do employees leave, and which groups are most at risk?

## Data
IBM HR Analytics Employee Attrition dataset (Kaggle), 1,470 employees, 35 columns.

## Approach
1. Cleaned data in Python (pandas): removed constant/ID columns, created attrition flag.
2. EDA: attrition rate by overtime, department, job role, age group, income band.
3. Built an interactive Tableau Public dashboard.

## Key Findings
- Overtime: 30.5% attrition vs 10.4% without overtime.
- Age 18-25: 35.8% attrition vs 16.1% overall.
- Lowest income band: 29.3% vs 10.3% in the highest band.
- Sales Representatives: highest rate (39.8%); Laboratory Technicians: most leavers (62).

## Dashboard
[Live link](https://public.tableau.com/app/profile/archie.na2120/viz/HRAttritionDashboard_17957915064930/Dashboard1?publish=yes)

![Dashboard](dashboard.png)

## Tools
Python (pandas, seaborn, matplotlib), Jupyter, Tableau Public
