# Employee Attrition Dashboard

An interactive dashboard built in **Google Looker Studio**, visualizing key drivers of employee attrition across 1,470 employee records from the IBM HR Analytics dataset.

🔗 **[View the live interactive dashboard here](🔗 **[https://datastudio.google.com/reporting/922619b3-1300-4245-a8fc-ba3ff0b92318)**

This is a companion piece to my written findings report: [hr-attrition-analysis](https://github.com/shamei123/hr-attrition-analysis)

## What's in the dashboard

- **Overall attrition rate** — headline metric (16.12%)
- **Attrition by Department** — Sales, R&D, and HR compared
- **Attrition by Overtime status** — the strongest single driver identified in this dataset
- **Attrition by Job Satisfaction** — attrition falls as satisfaction rises

## Tools used

- Google Looker Studio (formerly Data Studio) — data connection, calculated fields, interactive charts
- Data source: IBM HR Analytics Employee Attrition Dataset (Kaggle)

## Preview

![Dashboard preview](dashboard-preview.png)

## Key insight

Employees working overtime leave at roughly **3x the rate** of those who don't (31% vs 10%) — the single strongest predictor of attrition identified in this analysis.
