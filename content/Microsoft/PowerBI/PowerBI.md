---
tags: [microsoft, power-bi, dax, star-schema, rls, pbip, learning]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/power-bi/guidance/star-schema
  - https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls
  - https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview
---

# Power BI Modeling, DAX & Dynamic RLS

> Up: [[Microsoft/Microsoft|Microsoft & Cloud Hub]] · Related: [[Microsoft/Azure/AVD/03_Counting_Users_Concurrency_And_Entitlement|AVD User KPIs]]

**Microsoft Power BI** turns raw operational SQL tables and CSV exports into interactive executive reports. Most Power BI reporting bugs — inflated totals when summing metrics, broken slicer filters, impossible relationship errors, and Row-Level Security leaks — trace back to two architectural fundamentals: **Star Schema data modeling** and **DAX filter context**.

## Chapters in This Track

| # | Note | Question Answered |
|---|---|---|
| 01 | [[01_Star_Schema_DAX_And_Power_Query\|01 — Star Schema, Grain Discipline, DAX & Power Query]] | *Why do flat KPI tables break totals, how do `1:*` dimensions fix them, and how does `CALCULATE` change filter context?* |
| 02 | [[02_Row_Level_Security_And_PBIP\|02 — Dynamic Row-Level Security (RLS) & PBIP Projects]] | *How do you enforce row-level security without cross-product leaks, why is the Viewer role mandatory, and why replace `.pbix` with PBIP?* |

## Architecture Diagram

![[powerbi-star-schema-dynamic-rls.svg]] — Star Schema and row-matched Dynamic RLS, compared against a flat table with static roles.
