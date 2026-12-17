---
tags: [windows, active-directory, group-policy, gpo, loopback, vdi, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/loopback-processing-of-group-policy
---

# 05 — Group Policy: GPC/GPT Architecture, LSDOU & VDI Loopback

> Up: [[Microsoft/AD/AD|Active Directory index]] · Previous: [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos|04 — Replication, sites, FSMO & Kerberos]] · Next: [[Microsoft/AD/06_Management_Tools|06 — Management & diagnostic tools]]
> Related: [[Citrix/Seamless/01_Seamless_Launch_Timeouts_RSOP|Citrix Seamless Launch & RSOP Timeouts]] · [[Microsoft/FsLogix/FsLogix|FSLogix]] · [[Microsoft/AppLocker/AppLocker|AppLocker]]

**Group Policy** enforces centralized configuration, security baselines, registry settings, scripts, FSLogix settings, and AppLocker rules across thousands of users and computers without touching individual machines.

![[gpo-benefits.webp]]

---

## 1. Internal Architecture of a GPO: GPC (AD) + GPT (`SYSVOL`)

A Group Policy Object (GPO) is **not** stored as a single file. Every GPO is split into two halves identified by the same `{GUID}` that replicate over two completely different mechanisms:

```mermaid
flowchart LR
    subgraph GPO["One Group Policy Object ({31B2F340-...})"]
        GPC["1. Group Policy Container (GPC)<br/>Lives in: AD Database (ntds.dit)<br/>CN={GUID},CN=Policies,CN=System,DC=...<br/>Holds: Display name, Status, Version number,<br/>CSE GUIDs, Security ACLs<br/>Replicated via: AD KCC Replication (RPC)"]
        GPT["2. Group Policy Template (GPT)<br/>Lives on disk: \\\\<domain>\\SYSVOL\\<domain>\\Policies\\{GUID}<br/>Holds: Registry.pol, GPT.INI (version),<br/>Logon scripts, AppLocker XML, Preferences<br/>Replicated via: DFSR (Distributed File System Replication)"]
    end
    GPC & GPT -->|"Both MUST match version<br/>for Client to apply GPO"| CLI["Client / VDA (gpsvc)"]
```

> [!warning] Classic GPO Failure: GPC / GPT Version Mismatch (DFSR Backlog)
> When you edit a GPO in `gpmc.msc`, both the `versionNumber` attribute on the **GPC** (in AD) and `Version=` inside **`GPT.INI`** (in `SYSVOL`) increment together.
> If AD replication succeeds in 15 seconds while **`DFSR` (`SYSVOL` file replication) is stuck or backlogged** on a Domain Controller, a client reading from that DC detects a version mismatch (or missing `Registry.pol`) and **fails Group Policy processing** (`Event ID 1058 / 1030`). Always verify `SYSVOL` health with **`dfsrdiag ReplicationState`**.

---

## 2. Processing Order: **L → S → D → OU** (and How Precedence Works)

Every GPO has two halves: **Computer Configuration** (applied at boot + every 90 min ± 30 min random offset) and **User Configuration** (applied at user logon + every 90 min).

Windows evaluates policies in strict **LSDOU** order (**last applied wins** when two policies configure the same setting):

```text
1. [L] Local Group Policy (gpedit.msc on the machine)   <-- Lowest precedence (applied first)
2. [S] Site-linked GPOs
3. [D] Domain-linked GPOs
4. [OU] Parent OU -> Child OU -> Grandchild OU          <-- Highest precedence (applied last, overwrites earlier!)
```

*(If multiple GPOs are linked to the **same OU**, they are processed from **highest Link Order number down to Link Order 1** — so **Link Order 1 wins!**)*

### Overrides to Default LSDOU Precedence
1. **Enforced (formerly "No Override"):** Set on a GPO *link* (e.g. at the Domain root). Prevents any child OU GPO from overwriting its settings, and bypasses *Block Inheritance*.
2. **Block Inheritance:** Set on an OU. Ignores all non-enforced GPOs inherited from parent OUs, the Domain, or the Site. *(Enforced links still punch through!)*

---

## 3. User Group Policy Loopback Processing (Critical for VDI / Citrix / RDS)

Normally:
- **Computer Configuration** depends on **which OU the computer object lives in**.
- **User Configuration** depends on **which OU the user object lives in** (no matter what computer they log into!).

### Why That Breaks on Citrix VDAs / RDS Session Hosts
Suppose Jim (`OU=Corporate_Users`) logs into his office laptop — he gets standard desktop settings. Five minutes later, Jim launches a Citrix session on a locked-down VDI worker (`OU=Citrix_VDAs_Prod`). You want Jim to get **VDI-specific User settings** (locked-down Start Menu, no local drive redirection, VDI timeouts) **only when he logs into the Citrix VDA**, without changing his office laptop!

**Solution — Configure User Group Policy Loopback Processing Mode** (a Computer Configuration policy under `Administrative Templates > System > Group Policy`, enabled on the **VDA Computer OU**):

| Loopback Mode | How It Evaluates User Policies on the VDA | When to Use It |
|---|---|---|
| **1. `Replace` Mode** | **Completely ignores the User's own OU**; applies **only** the User Configuration settings from GPOs linked to the **VDA Computer's OU**. | **Recommended for dedicated Kiosks and strict Citrix/VDI session hosts** — guarantees fast, deterministic logon times (no cross-domain/cross-OU user GPO evaluation!). |
| **2. `Merge` Mode** | Evaluates the User's normal OU GPOs **first**, and then evaluates the User Configuration of GPOs linked to the **VDA Computer's OU second** (so the VDA Computer OU wins on any conflict). | When VDI sessions still need user-OU drive mappings/printers, overridden by VDI lock-downs. *(Takes longer at logon because both GPO lists are evaluated!)* |

---

## 4. Security Filtering & the `MS16-072` (`Domain Computers`) Rule

By default, a new GPO grants `Read` + `Apply group policy` to **`Authenticated Users`** (which includes both all domain users *and* all domain computer accounts).

> [!danger] The #1 User GPO Filtering Mistake (Since MS16-072)
> Suppose you create a User GPO, remove **`Authenticated Users`** from the *Scope > Security Filtering* tab, and add only a user group (`G_VDI_Users`). **The GPO will silently fail to apply!**
> **Why:** Since security update MS16-072, Windows downloads User GPOs using the **Computer's machine account security context** (to prevent man-in-the-middle tampering). If the Computer account doesn't have **`Read`** permission on the GPO, it cannot read the GPO at logon!
> **Correct way to scope a GPO to a specific User Group:**
> 1. Remove `Authenticated Users` from the *Security Filtering* tab and add `G_VDI_Users`, **AND**
> 2. Go to the **Delegation** tab → click **Add** → add **`Domain Computers`** (or `Authenticated Users`) with **`Read`** permission (without *Apply group policy*).

---

## 5. Troubleshooting & Optimizing GPO Logon Speed

Slow GPO/RSOP processing is a leading cause of Citrix seamless launch timeouts (see [[Citrix/Seamless/01_Seamless_Launch_Timeouts_RSOP|Seamless Launch Timeouts & RSOP]]):
- **Inspect applied policies:** `gpresult /r` (quick CLI summary) or `gpresult /h C:\temp\gpo.html` (full HTML report showing winning GPOs, denied GPOs, WMI filter times, and CSE durations).
- **Avoid heavy WMI Filters (`SELECT * FROM Win32_Product`):** WMI queries evaluate synchronously on every GPO refresh; prefer security group filtering or Item-Level Targeting where possible.
- **Disable unused half of GPOs:** If a GPO only contains *Computer Configuration* settings, set its GPO Status to **User configuration settings disabled** so user logons skip reading it entirely.

Next: [[Microsoft/AD/06_Management_Tools|06 — Management & diagnostic tools]]
