---
tags: [applocker, application-control, rules, enforcement, learning]
created: 2026-10-14
source:
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/working-with-applocker-rules
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/understanding-applocker-rule-collections
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/understanding-applocker-default-rules
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/select-types-of-rules-to-create
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability
---

# 01 — Overview, rule collections & enforcement

> Up: [[AppLocker|AppLocker index]]

AppLocker groups rules by **what kind of file** they control (the *rule collection*) and evaluates launch attempts against those rules. Three ideas must be separated: the **collection** (which file type), the **condition** (what the rule matches on) and the **enforcement mode** (whether the rule is audited or enforced).

## The five rule collections

| Collection | File formats | Enabled by default | Notes |
|---|---|---|---|
| **Executable** | `.exe`, `.com` — in practice **all PE files**, whatever the extension | yes | The main collection. |
| **Windows Installer** | `.msi`, `.mst`, `.msp` | yes | Controls installation packages. |
| **Script** | `.ps1`, `.bat`, `.cmd`, `.vbs`, `.js` | yes | Script hosts (PowerShell, WSH, cmd) enforce this; enforced script rules also put PowerShell into Constrained Language Mode for scripts that are not allowed. |
| **Packaged app / packaged app installer** | `.appx`, `.msix` | yes | Required if *any* executable rules are enforced: with EXE rules enforced but no packaged-app rules, all packaged apps are blocked. |
| **DLL** | `.dll`, `.ocx` | **no — opt-in** | An allow rule is needed for **every** DLL any allowed app loads. Mega performance caveat (below). |

The "executable" collection is deliberately extension-agnostic: an attacker renaming `evil.exe` to `evil.txt` does not evade it, because the engine looks at the PE header, not the name.

## Default rules

The GPO wizard can generate a starter set per collection, purely so Windows itself keeps working. Names begin with `(Default Rule)`.

| Collection | Default allow rules |
|---|---|
| Executable | Administrators run all apps; Everyone runs apps under `%windir%`; Everyone runs apps under `%ProgramFiles%` |
| Script | Administrators run all scripts; Everyone runs scripts under `%ProgramFiles%`; Everyone runs scripts under `%windir%` |
| Windows Installer | Administrators run all MSIs; Everyone runs all **digitally signed** MSIs; Everyone runs MSIs under `%windir%\Installer` |
| DLL | Administrators run all DLLs; Everyone runs DLLs under `%ProgramFiles%`; Everyone runs DLLs under `%windir%` |
| Packaged apps | Everyone installs and runs all **signed** packaged apps and packaged app installers |

> [!warning] Default rules are a starter, not a baseline
> Microsoft states these rules are "only meant to function as a starter policy when you are first testing AppLocker rules". The classic example: the `%windir%` allow rule also permits anything a standard user can drop into `%windir%\Temp`, because the Users group has write access there — so the allow rule can be abused as a launch pad. Review and tighten before enforcing.

## Rule conditions — publisher, path, file hash

A rule uses exactly **one** condition. Choosing correctly is most of the design work.

| Condition | Matches on | Strength | Weakness |
|---|---|---|---|
| **Publisher** | Digital signature: publisher, product name, file name, file version | Survives updates (if the publisher stays the same); hard to spoof; can be scoped to "and above this version" | Only works for **signed** files — for the Windows Installer and Script collections the file itself must be signed to use it (the default rule "Everyone runs all digitally signed MSIs" is a publisher rule). Packaged-app rules are publisher-based by nature. |
| **Path** | File-system location (files and their sub-folders) | Simple; author once; works for unsigned/script files; supports exceptions | Fragile: it trusts a location, so any user-writable folder in the rule is a bypass. Microsoft recommends avoiding path rules for user-writable locations. |
| **File hash** | Authenticode hash of one exact file | Pins one binary precisely; immune to publisher changes | Every patch/upgrade changes the hash → constant maintenance; impractical for anything that updates |

Practical pattern: **publisher rules where the software is signed** (most commercial apps), **path rules for the OS and for unsigned or script content**, and **hash rules rarely** — for a handful of critical single-version binaries.

> [!warning] Path rules do not check who can write to the path
> Unlike App Control (WDAC), AppLocker's path condition performs **no runtime writeability check**. A path rule over a location a standard user can write to is effectively "allow anything placed here". Keep path rules to administrator-owned locations.

## Allow, deny, and the wedge case

- Rules are **allow** or **deny**. Within a collection, if any rules exist, only files matching at least one **allow** rule (and no **deny** rule) may run.
- **Deny always wins**: a file matching a deny rule cannot be re-allowed by any other rule.
- Best practice is therefore **allow with exceptions**, not deny lists. "Allow everyone to run Windows, except `regedit.exe`" is expressed as an allow for `%windir%` plus an *exception* on the allow rule — not as a deny on `regedit.exe` (which would also lock out the help desk). If a user group needs the exception, give it its own additional allow rule, not a deny for everyone.

## Enforcement modes

Each collection carries an enforcement mode:

| Mode | Effect |
|---|---|
| **Enforce rules** | The rules are applied. A file that no allow rule matches is **blocked**, and the event is logged. |
| **Audit only** | Nothing is blocked; every launch that *would* have been blocked is logged (events 8003 / 8006). Use this to build the allow list. |
| **Not configured** | **Despite the name, rules still apply.** If a collection contains rules but its mode is "Not configured", the rules are enforced. Microsoft advises never leaving a collection in this state — choose Enforce or Audit explicitly. |

## How a launch attempt is evaluated

```text
user (or process) starts a file
      │
      ▼
AppIDSvc / AppLocker driver  ──►  determines the rule collection from the file (PE, .msi, script, appx, DLL)
      │
      ▼
for that collection:  does any ALLOW rule match?   ──► no  ──► blocked (8004 / 8007) [if enforced]
      │                     │                                   allowed + logged (8003/8006) [if audit]
      │                    yes
      ▼
does any DENY rule also match?  ──► yes ──► blocked (deny wins)
      │ no
      ▼
allowed  ──► runs (8002 / 8005)
```

The engine runs in the kernel/driver path with the **Application Identity** service (`AppIDSvc`, running as `LocalServiceAndNoImpersonation`). **By default, AppLocker only applies to code launched in a user's context**; since Windows 10 / Server 2016 you can extend it to non-user processes including SYSTEM via the AppLocker **rule collection extensions** ("services enforcement"). If services enforcement is not enabled, a service (e.g. `svchost.exe` hosting an unwanted component) is *not* subject to the rules — a common blind spot.

## The DLL collection and its performance caveat

The DLL collection is **off by default**, and there is a reason:

- Every DLL that **any** allowed process loads must have a matching allow rule, including Windows and application DLLs. Miss one and the app breaks in a way that is hard to diagnose.
- AppLocker then intercepts **every DLL load**, which costs measurable time. Microsoft's wording: "users may experience a reduction in performance if DLL rules are used", usually imperceptible unless the device is already resource-constrained.
- Enabling it on a shared/dense session host is a real risk. Enable deliberately, scope tightly, and test.

## Decision summary

| If you want to … | Use |
|---|---|
| Allow a signed, regularly-updated application | **Publisher** rule (EXE/DLL) |
| Allow Windows, Program Files and signed installers | **Default rules**, then review |
| Allow a fixed, admin-owned toolchain folder | **Path** rule (not user-writable) |
| Pin one specific binary version | **Hash** rule (rare) |
| Block one app for one audience | **Exception** on an allow rule, or a targeted allow for the group that needs it |
| Control DLL loading | **DLL collection** — enable consciously, accept the cost |
