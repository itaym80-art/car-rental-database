# Car Rental Database & BI Dashboards

Database design, analytics SQL and Power BI reporting for a car rental booking site, modelled on Enterprise Rent-A-Car. A team project (three students) for the Databases course at Ben-Gurion University, 2026.

All data in this repository is synthetic. It is not affiliated with Enterprise.

## Dashboards
![Performance overview: KPIs, reservations over time, revenue by country and forecast](images/dashboard_overview.png)
![Business report: customer revenue, extras, search-to-booking conversion and corporate accounts](images/dashboard_business.png)

## Data model
![Entity relationship diagram](images/erd.png)

## SQL highlights
All in [`sql/car_rental.sql`](sql/car_rental.sql) (SQL Server / T-SQL):
- Schema with keys and constraints, plus data population
- Business queries: conversion rate per car category, branch ranking within each country (window functions), customer segmentation with `NTILE`, fleet usage analysis with CTEs
- Views for Power BI, user-defined functions, a trigger and a stored procedure for car upgrades

## Files
| Path | Content |
|---|---|
| `docs/project_report.docx` | Final project report (Hebrew) |
| `sql/car_rental.sql` | Schema, data and analytics |
| `powerbi/car_rental.pbix` | Power BI report |
| `data/car_rental_data.xlsx` | Source data |
