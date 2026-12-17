---
tags: [microsoft, power-bi, rls, security, pbip, tmdl, git, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls
  - https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview
---

# 02 — Dynamic Row-Level Security (RLS) & PBIP Projects

> Up: [[PowerBI|Power BI index]] · Prev: [[01_Star_Schema_DAX_And_Power_Query|01 — Star Schema, Grain Discipline, DAX & Power Query]]

In [[01_Star_Schema_DAX_And_Power_Query|Chapter 01]] you shaped a Star Schema cleanly. Two enterprise questions follow immediately: **how do you let different variant owners open the SAME dashboard while seeing ONLY their own rows**, and **how do you version-control Power BI code cleanly instead of managing opaque binary `.pbix` blobs**?

```mermaid
flowchart LR
    U["Signed-in User<br/>USERPRINCIPALNAME()"] -->|"Filters"| OWN["Owners Security Table<br/>Email | Variant | Scope"]
    OWN -->|"Row-Matched FILTER DAX<br/>or DimVariant 1:* Bridge"| FACT["FactKPI Table<br/>Variant | Scope | Value"]
    FACT -->|"Requires Workspace Role"| VIEW["Workspace Role = Viewer<br/>(Admin/Member/Contributor BYPASS RLS!)"]
```

---

## 2.1 Static RLS vs. Dynamic RLS

| Approach | How It Works | Operational Cost |
|---|---|---|
| **Static RLS** | Hardcodes literal DAX filters inside separate roles (`[Region] = "EMEA"`, `[Region] = "Americas"`), then assigns users/groups per role in Power BI Service | Scales poorly — every new team, scope, or combination requires editing the `.pbix` data model and republishing |
| **Dynamic RLS** | Maintains **ONE single role** comparing rows in an **`Owners` permission table** against **`USERPRINCIPALNAME()`** (the logged-in UPN/email in Power BI Service) | Scales cleanly via SQL/SharePoint/CSV table updates — zero model changes needed when people join or change teams! |

> [!warning] The #1 Power BI RLS Production Trap: Workspace Roles Bypass RLS!
> Row-Level Security ONLY applies to users assigned the **`Viewer`** role in the Power BI Workspace (or App audience). Anyone holding **`Admin`**, **`Member`**, or **`Contributor`** workspace rights **completely bypasses every RLS rule** and sees 100% of rows! Always test with **Test as role** in Desktop/Service and assign consumers strictly as `Viewer`.

---

## 2.2 Avoiding the Cross-Product Scope Security Leak

Look closely at how beginners often write multi-column Dynamic RLS — and why it accidentally leaks unauthorized data:

```dax
// ❌ VULNERABLE ANTI-PATTERN — DO NOT USE!
VAR u = USERPRINCIPALNAME()
VAR myVariants = CALCULATETABLE(VALUES(Owners[Variant]), Owners[Email] = u)
VAR myScopes   = CALCULATETABLE(VALUES(Owners[Scope]),   Owners[Email] = u)
RETURN
FactKPI[Variant] IN myVariants
  && (FactKPI[Scope] IN myScopes || "ALL-SCOPES" IN myScopes)
```

Suppose Alice is allowed `(Variant = "GroupA", Scope = "ALL-SCOPES")` **and** `(Variant = "GroupB", Scope = "EMEA")`:
- `myVariants` = `{"GroupA", "GroupB"}`
- `myScopes` contains `"ALL-SCOPES"`!
- The independent `IN` check grants `"ALL-SCOPES"` to **BOTH** `GroupA` AND `GroupB` — exposing every confidential scope of `GroupB` to Alice!

**The Secure Fix — Row-Matched Correlation (`NOT ISEMPTY(FILTER(...))`):**
Evaluate the tuple `(Variant, Scope)` together on the *same* row of `Owners`:

```dax
// ✅ SECURE ROW-MATCHED DYNAMIC RLS
VAR u = USERPRINCIPALNAME()
RETURN
NOT ISEMPTY(
    FILTER(
        Owners,
        Owners[Email] = u
        && Owners[Variant] = FactKPI[Variant]
        && (Owners[Scope] = FactKPI[Scope] || Owners[Scope] = "ALL-SCOPES")
    )
)
```

Alternatively, if `Owners` filters a clean **`DimVariant` bridge** (`1:*` with *"Apply security filter in both directions"* checked ONLY where exact variant isolation applies), ensure row-level scope pairs never decouple across tables.

---

## 2.3 PBIX vs. PBIP (`PBIR` + `TMDL`) for Source Control & Recovery

Historically, Power BI saved everything inside a single `.pbix` ZIP binary archive. Binary blobs break Git workflows: `git diff` shows nothing readable, two developers cannot merge edits, and one corrupted save breaks the file.

**Power BI Project (`.pbip`)** unpacks the report cleanly into plain-text Git-friendly folders:

- **Semantic Model Folder (`.SemanticModel/` using `TMDL`):** Stores every table, column, relationship, Power Query M script, DAX measure, and RLS role as readable text files (**Tabular Model Definition Language**).
- **Report Folder (`.Report/` using `PBIR`):** Stores every page, visual coordinate, slicer state, and bookmark as clean JSON manifests.

Why PBIP transforms team operations:
1. **Line-by-line Git code review:** Pull Requests show exact diffs when a colleague changes a DAX `CALCULATE` filter or deletes a page!
2. **Disaster recovery:** If the live `.pbix` in Power BI Service is lost or overwritten, you can reconstruct or redeploy straight from Git text files without retyping measures from screenshots.

---

## Key takeaways

- Prefer **Dynamic RLS** (`USERPRINCIPALNAME()` against an `Owners` table) over multiplying static roles, and assign all report consumers the **`Viewer`** role (`Admin`/`Member`/`Contributor` bypass RLS!).
- Never evaluate two permission columns independently (`Variant IN ... && Scope IN ...`): always correlate `(Variant, Scope)` **on the same row** via `NOT ISEMPTY(FILTER(Owners, ...))` to eliminate cross-product leaks.
- Adopt **`.pbip` (`TMDL` + `PBIR`)** over monolithic `.pbix` blobs whenever version control, diff review, and model recovery matter.

## Test yourself

1. You configure perfect Dynamic RLS DAX and verify it works with "Test as Role", yet a department lead still sees every team's confidential figures when opening the workspace link. What is the immediate cause? ✅ **They hold `Admin`, `Member`, or `Contributor` permission on the Power BI workspace — RLS applies ONLY to `Viewer` roles (or Power BI App audiences).**
2. Alice has two rows in `Owners`: `(Alpha, ALL-SCOPES)` and `(Beta, North)`. Explain what goes wrong if the RLS rule checks `Variant IN myVariants && (Scope IN myScopes || "ALL-SCOPES" IN myScopes)`. ✅ **Because `myVariants` includes `Beta` and `myScopes` includes `ALL-SCOPES`, the cross-product lets Alice read *all* scopes of `Beta`, not just `North`. Row-by-row `FILTER` avoids this completely.**
3. What two plain-text formats inside a `.pbip` folder let Git diff DAX measures and report pages cleanly? ✅ **`TMDL` (Tabular Model Definition Language) for the semantic model/DAX/Power Query and `PBIR` (JSON) for report visuals and pages.**
