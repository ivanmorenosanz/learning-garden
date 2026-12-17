---
tags: [applocker, srp, software-restriction-policies, comparison, learning]
created: 2026-10-14
source:
  - https://learn.microsoft.com/en-us/windows-server/identity/software-restriction-policies/software-restriction-policies
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/requirements-to-use-applocker
  - https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ee449491(v=ws.11)
  - https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/ee791851(v=ws.11)
---

# 03 — AppLocker vs SRP

> Up: [[AppLocker|AppLocker index]]

Both technologies restrict which programs may run, and both are Group Policy-based. AppLocker is the successor; SRP is the older mechanism. This note is the precise, dated source for the statement *"SRP is no longer the supported path on modern Windows Server"*, and it is deliberately careful about what Microsoft does and does not say.

## The comparison

| | Software Restriction Policies (SRP) | AppLocker |
|---|---|---|
| **Managed via** | GPO / Local Security Policy (`secpol.msc`) | GPO, Local Security Policy, **PowerShell** (no SRP cmdlets) |
| **Rule conditions** | Certificate (publisher), Path, **Hash**, **Internet zone** (Internet/Intranet/Trusted/Untrusted) | **Publisher**, **Path**, **File hash** (no zone rules) |
| **Granularity** | Per user/group; "designated file types" list | Per user/group; **five distinct rule collections** |
| **Scripts** | Covered by designated file types | Dedicated **Script** collection with its own enforcement mode |
| **DLLs** | Possible via designated file types; no separate, independently-audited collection | Dedicated **DLL** collection — **opt-in**, with a documented performance caveat |
| **Packaged apps (.appx/.msix)** | Not covered (no SRP concept for them) | Dedicated **Packaged app** collection |
| **Publisher rules** | Certificate condition | Publisher condition (signature, product, file name, version), EXE/DLL |
| **Enforcement / audit** | Security levels (Disallowed/Unrestricted/Basic User) + "enforcement" settings; auditing is coarser | Explicit **Enforce** / **Audit only** per collection, with detailed events |
| **Config UI clue** | `Security Settings → Software Restriction Policies` | `Security Settings → Application Control Policies → AppLocker` |
| **Recommended by Microsoft** | **No** — "use WDAC or AppLocker" | Yes (or App Control for Business) |

## Support facts, dated and quoted

The single authoritative sentence, from Microsoft's **Software Restriction Policies** page (Windows Server docs, page updated 2025-09-23):

> "Software Restriction Policies were deprecated beginning with **Windows 10 build 1803** and also applies to **Windows Server 2019 and above**. You should use Windows Defender Application Control (WDAC) or AppLocker to control what software runs."

Important companion statement on the same page:

> "**There is no removed or deprecated functionality for Software Restriction Policies.**" (in the *New and changed functionality* section) — i.e. SRP still *exists and functions*; it is **deprecated**, not deleted.

So the precise position for **Windows Server 2022** is:

- SRP is **deprecated** on Windows Server 2019 *and above*, which includes **Windows Server 2022** and 2025.
- SRP functionality is **not removed** — the GPO node and classic behaviour remain, and a policy already in place will still apply.
- Microsoft's **supported and recommended** mechanism for restricting software on those systems is **AppLocker** or **WDAC/App Control**.

> [!warning] "SRP is not supported on WS2022" is a shorthand — quote it carefully
> Microsoft's wording is **deprecated** (a lifecycle/designation statement), plus a clear recommendation to move to AppLocker/WDAC. Microsoft has *not* published a statement that the SRP binaries were removed or stop working on Windows Server 2022. If an internal note or an audit says "SRP is no longer supported on Windows Server 2022", treat it as "deprecated and no longer the supported/recommended control", and cite the deprecation sentence above. Being loose here is a real risk: it claims more than the vendor says.

### Availability by OS edition/version

| OS | SRP | AppLocker |
|---|---|---|
| Windows XP / Server 2003 | Yes (the original scope) | No |
| Windows 7 / Server 2008 R2 onward | Yes, still present | Yes |
| Windows 10 build 1803+ | Present, but **deprecated** | Yes |
| Windows Server 2019 / 2022 / 2025 | Present, but **deprecated** | Yes |
| Windows 10 2004+ / Windows 11 | Present, but **deprecated** | Yes — no edition restriction for enforcement since **KB 5024351** |
| Windows Server 2019 (GPO-delivered AppLocker) | — | GPO-delivered policies limited to Enterprise/Server editions; MDM-delivered on all editions |
| Server Core | — | **AppLocker not supported on Server Core** |

## What happens when both are configured

When SRP policies and AppLocker policies exist in the same domain and are applied through GPO:

- On operating systems **that support AppLocker** (Windows 7/Server 2008 R2 and later), **AppLocker takes precedence**: the AppLocker policy in the GPO is applied, and it supersedes policies generated by SRP — including SRP applied by another GPO and local policies.
- On operating systems **that do not support AppLocker**, the SRP policy still applies (AppLocker is simply ignored).

Consequence for a mixed estate: an AppLocker migration can be rolled out **alongside** the existing SRP without a flag day — AppLocker wins where it is present, SRP continues to cover anything older. The catch is that the two rule sets then coexist, so "which policy blocked this?" needs the event logs (AppLocker has its own; SRP does not produce equivalent events).

> [!warning] Group Policy inheritance still applies
> AppLocker overriding SRP is about the two *engines*, not about GPO precedence. Inheritance and enforcement settings of the GPOs themselves are unchanged — a blocked-by-inheritance GPO is still blocked. Test the effective policy on the target, not the intended one.

## Migration pointers

| SRP today | AppLocker equivalent |
|---|---|
| Certificate (publisher) rule | **Publisher** rule (EXE/DLL) — usually stricter and update-proof |
| Path rule | **Path** rule — but check the location is not user-writable (AppLocker does no runtime writeability check) |
| Hash rule | **File hash** rule — carries the same maintenance burden |
| Internet/Intranet **zone** rule | **No direct equivalent.** Zone rules are an SRP-only capability; re-express intent with publisher or path rules, or keep the specific SRP GPO for the legacy OS only |
| Designated file types | Choose the **collections** you care about (Executable / Script / MSI / Packaged / DLL) |
| Basic User / Unrestricted security levels | **Enforce rules** / **Audit only** per collection |

Migration sequence:

1. Inventory the existing SRP rules; classify each as path / certificate / hash / zone.
2. Re-express the first three as AppLocker rules (prefer publisher where the software is signed).
3. Deploy the AppLocker GPO in **Audit only** on the modern OSes, leaving SRP in place for anything older.
4. Mine the AppLocker audit events ([[02_Authoring_Audit_and_Deployment|note 02]]) to add what you missed.
5. Switch to **Enforce**, collection by collection.
6. Retire the SRP GPO only when no in-scope OS still depends on it.

Because AppLocker supersedes SRP on the OSes it supports, steps 3–5 can be done without disturbing the SRP-covered estate.
