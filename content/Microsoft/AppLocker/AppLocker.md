---
tags: [windows, applocker, application-control, security, learning]
created: 2026-10-14
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability
  - https://learn.microsoft.com/en-us/windows-server/identity/software-restriction-policies/software-restriction-policies
---

# AppLocker

> Up: [[Microsoft/Microsoft|Microsoft & Cloud index]]

AppLocker is Windows' **Group Policy-based application control** feature. It answers one question: *may this file execute on this device, for this user?* The answer comes from rules based on the file's publisher signature, its path, or its hash — and any file the rules do not allow is blocked (when the collection is enforced).

It restricts execution **inside a Windows session**. It is not a packaging technology, not a publishing technology, and not an imaging technology: it decides nothing about *what is installed*, only about *what is allowed to run*.

## What problem it solves

- **Unwanted / unlicensed software.** Block anything not explicitly allowed, or restrict licensed tools to an authorised group.
- **Attack surface.** Malware and offensive tooling are executables too; if only approved binaries may run, the blast radius of a foothold shrinks.
- **Standardisation.** Keep managed fleets on the approved versions and block the retired ones.
- **Visibility first.** AppLocker can run in **audit-only** mode, logging what *would* be blocked, so you can build the allow list from real usage instead of guesswork.

## Where it sits — three generations of the same idea

| | Software Restriction Policies (SRP) | **AppLocker** | App Control for Business (WDAC) |
|---|---|---|---|
| Introduced | Windows XP / Server 2003 era | Windows 7 / Server 2008 R2 | Windows 10 / Server 2016 |
| Managed by | GPO / Local Security Policy | GPO, Local Security Policy, PowerShell | Intune, ConfigMgr, GPO, script |
| Rule basis | certificate, path, hash, **zone** (Internet/Intranet) | **publisher, path, file hash** | code-signing + file attributes (+ optional path) |
| Scope | per user/group | per user/group | **device-wide** (no per-user rules) |
| Kernel/driver control | no | no | **yes** |
| Status | **deprecated** (see [[03_AppLocker_vs_SRP\|note 03]]) | actively security-maintained, but no new features | the recommended, evolving technology |

Microsoft's own guidance is that organisations able to use App Control for Business should, and use AppLocker where it fits (mixed OS versions, or different rules for different users on shared computers). AppLocker is described as a **defence-in-depth** feature and explicitly *not* a defensible Windows security feature.

## Where it is enforced

- AppLocker rules are authored in a GPO (for a group of computers) or in Local Security Policy (for one computer). Configuration and enforcement happen on **supported Windows editions/versions** only.
- Since **KB 5024351**, Windows 10 version 2004+ and Windows 11 no longer require a specific edition to *enforce* AppLocker. Older builds — including Windows Server 2019 — needed Enterprise/Server editions for GPO-delivered policies; MDM-delivered policies were always edition-independent.
- The enforcement engine relies on the **Application Identity** service (`AppIDSvc`). It is not supported on Server Core.

The five **rule collections** (executable, Windows Installer, script, packaged app, DLL), the **rule conditions** and the **enforcement modes** are in [[01_Overview_Rules_Collections_Enforcement|note 01]]; authoring, auditing and the event IDs are in [[02_Authoring_Audit_and_Deployment|note 02]].

## Notes in this folder

- [[01_Overview_Rules_Collections_Enforcement|01 — Overview, rule collections & enforcement]] — the five collections, default rules, publisher/path/hash conditions, enforce vs audit, how a launch is evaluated.
- [[02_Authoring_Audit_and_Deployment|02 — Authoring, audit & deployment]] — the GPO wizard, audit-then-enforce, the event logs and IDs, the PowerShell cmdlets, effective-policy checks, and AppLocker vs App Control guidance.
- [[03_AppLocker_vs_SRP|03 — AppLocker vs SRP]] — the direct comparison, including the precise, dated support facts for Software Restriction Policies on modern Windows Server.

## Mental model

```text
        author rules (GPO)                      enforce (session host)
  publisher / path / hash conditions  ──►  AppIDSvc evaluates each launch
  grouped in 5 rule collections            allow  ──► runs
  mode: Audit only  or  Enforce            deny   ──► blocked (+ event log)
```

AppLocker is an **allow-list with a recording mode**. If a collection has no rules, everything of that type runs; the moment one rule exists, everything not matched by an allow rule stops running. That asymmetry is the whole risk model.

