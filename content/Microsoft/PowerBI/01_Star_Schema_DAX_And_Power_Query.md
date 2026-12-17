---
tags: [microsoft, power-bi, star-schema, dax, power-query, modeling, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/power-bi/guidance/star-schema
  - https://learn.microsoft.com/en-us/dax/calculate-function-dax
---

# 01 — Star Schema, Grain Discipline, DAX & Power Query

> Up: [[PowerBI|Power BI index]] · Next: [[02_Row_Level_Security_And_PBIP|02 — Dynamic Row-Level Security (RLS) & PBIP Projects]]

Beginners opening Power BI for the first time often import one wide SQL query or CSV table directly and drag columns onto charts. That works for a single flat list — and collapses as soon as you combine multiple KPIs, multiple date grains, or overlapping scopes.

---

## 1.1 Star Schema: Fact Tables vs. Dimension Tables

In a **Star Schema**, your semantic model separates **numbers you measure (Facts)** from **attributes you slice by (Dimensions)**:

- **Fact Table (center of the star):** Narrow, tall table holding foreign keys (`DateKey`, `VariantKey`, `ScopeKey`, `KPIKey`) and numeric values (`Value`). Holds minimal descriptive text.
- **Dimension Tables (points of the star):** Lookup tables (`DimDate`, `DimVariant`, `DimScope`, `DimKPI`) containing one **unique key row per entity** plus friendly labels, sort order columns (`VariantSort`), and hierarchies.
- **Filter direction (`1:*` single-direction):** Each Dimension has a **`1` (unique) to `*` (many)** relationship flowing strictly **downward** into the Fact table.

> [!warning] Beware Many-to-Many (`*:*`) and Bidirectional (`<->`) shortcuts
> Turning on bidirectional cross-filtering or joining two non-unique tables (`*:*`) creates **ambiguous filter paths**, unpredictable DAX totals, and slow query performance. Whenever two tables both repeat a value (like `Owners[Variant]` and `KPIs[Variant]`), insert a small **`1:*` Bridge Dimension (`DimVariant`)** in between!

---

## 1.2 Grain Discipline (Why Overlapping Scopes Break `SUM()`)

**Grain** defines exactly what *one row* in a Fact table represents (for example: *one Variant + one KPI + one Scope + one Month*). Ignoring grain produces silent executive reporting errors:

1. **Mixing Daily & Monthly grains in one column:** Never `SUM` daily snapshots of *NamedUsers* or *UniqueUsers* over 30 days — a user logging in 20 days becomes `20` instead of `1`! Store monthly rollups separately (or filter strictly by `Grain = 'Monthly'`).
2. **Overlapping scopes ("All" vs Regions):** If a reporting table stores `Scope = 'All'` alongside regional scopes (`EMEA`, `CN`, `APAC`, `MTP`) where users can roam across regions, calling plain `SUM(Fact[Value])` across all rows **double-counts `All` plus every region**! Use explicit filters (`KEEPFILTERS`, `SELECTEDVALUE`, or default slicer forcing a single scope).

---

## 1.3 DAX Evaluation Context (`Row Context` vs. `Filter Context`)

Understanding DAX requires separating two mental modes:

| Context Type | Where It Exists | How It Works |
|---|---|---|
| **Filter Context** | Report visuals, slicers, rows/columns of a matrix, `CALCULATE` | The active set of table filters narrowing which rows are visible *before* `SUM`/`MAX`/`AVERAGE` executes |
| **Row Context** | Calculated columns & iterator functions (`SUMX`, `FILTER`, `ADDCOLUMNS`) | Iterates **row by row**, allowing `Table[Column]` references to see only the current row — it does NOT automatically filter related tables! |

### Essential DAX Patterns
- **`CALCULATE(Expression, Filter1, Filter2)`:** The single most important DAX function — it creates/modifies the **Filter Context** before evaluating the expression!
- **`KEEPFILTERS()`:** Preserves existing slicer filters instead of overwriting them inside `CALCULATE`.
- **`DIVIDE(num, den, 0)`:** Safe division avoiding `Infinity` / `NaN` on zero denominators (use instead of `/`).
- **`SELECTEDVALUE(Col, "Default")`:** Safely reads the single selected slicer value (returning `"Default"` if 0 or >1 values are selected).
- **`ISINSCOPE(Col)`:** Checks whether a matrix visual is currently drilled down to a specific hierarchy level so subtotals behave differently from detail rows.
- **`DimDate` + `CALENDAR()` vs Auto Date/Time:** Disable Power BI's hidden *Auto Date/Time* option (which builds bloated hidden date tables for every timestamp column) and link visuals to one clean explicit **`DimDate`** table!

---

## 1.4 Power Query M & Storage Modes (`Import` vs `DirectQuery`)

Before DAX sees a single row, **Power Query M** (`Table.SelectRows`, `Table.TransformColumns`, `Value.NativeQuery`) extracts, cleans, normalizes case/types, and shapes the raw data:

- **Query Folding:** Keep filters and joins as native M steps *before* custom functions so Power Query pushes SQL `WHERE` clauses down to SQL Server rather than streaming millions of raw rows across the network.
- **Import Mode (Default for KPI/Inventory dashboards):** Compresses tables into Power BI's in-memory VertiPaq engine for sub-second slicers; refreshed on schedule via an **On-Premises Data Gateway** when reading internal SQL servers or UNC file shares.
- **DirectQuery:** Leaves data in SQL and runs live SQL queries on every slicer click — slower, restricts some DAX functions, used only when real-time data or petabyte scale prevents Import.

---

## Key takeaways

- Model metrics using a **Star Schema** (`1:*` single-direction filters from `Dim*` tables into numeric `Fact*` tables) and insert bridge dimensions instead of `*:*` shortcuts.
- Protect **Grain Discipline**: never mix daily and monthly rows or blindly `SUM` overlapping `All` + regional scopes.
- Master **Filter vs. Row Context** (`CALCULATE` modifies filter context; iterators like `FILTER`/`SUMX` step row-by-row), disable Auto Date/Time in favor of **`DimDate`**, and use **Power Query M** with query folding + On-Premises Data Gateway for internal SQL/UNC refreshes.

## Test yourself

1. A report page sums `Value` across all scopes for a month and reports `68,000` Unique Users when the real union total (`Scope = 'All'`) is `17,200`. What modeling rule was broken? ✅ **Grain / scope overlap — `All` and regional scopes overlap in the same column, so an unfiltered `SUM` counts `All` *plus* every region again (and sums multi-region users multiple times).**
2. Why does joining `Owners[Variant]` directly to `FactKPI[Variant]` fail in Power BI with a One-to-Many relationship? ✅ **Because neither table has unique values of `Variant` — it is a Many-to-Many (`*:*`) relationship requiring a `1:*` **`DimVariant`** bridge table or row-matched DAX.**
3. Why should you prefer `DIVIDE(A, B, 0)` over `A / B` inside DAX measures? ✅ **Zero denominators return clean `0` (or alternate value) instead of breaking visuals with `Infinity` / `NaN`.**

Next chapter: see how to lock down rows dynamically per signed-in user without security leaks and version-control models cleanly in Git using PBIP in [[02_Row_Level_Security_And_PBIP|02 — Dynamic Row-Level Security (RLS) & PBIP Projects]].
