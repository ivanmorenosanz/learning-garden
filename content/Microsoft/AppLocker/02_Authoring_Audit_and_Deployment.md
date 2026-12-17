---
tags: [applocker, audit, event-log, powershell, deployment, learning]
created: 2026-10-14
source:
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/using-event-viewer-with-applocker
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/plan-for-applocker-policy-management
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/operations/event-id-explanations
  - https://learn.microsoft.com/en-us/powershell/module/applocker/
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/feature-availability
  - https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/requirements-to-use-applocker
---

# 02 — Authoring, audit & deployment

> Up: [[AppLocker|AppLocker index]]

The safe AppLocker rollout is always the same shape: **author → audit only → read the logs → enforce**, per collection. This note covers that workflow, the event IDs that make it possible, the PowerShell that supports it, and how AppLocker relates to App Control for Business.

## Where the rules live

AppLocker policy is configured in:

- **Group Policy** (for a group of computers): *Computer Configuration → Windows Settings → Security Settings → Application Control Policies → AppLocker*.
- **Local Security Policy** (`secpol.msc`) for one computer.
- **PowerShell** (the `AppLocker` module) for scripting and reporting.

Each collection has its own **Enforcement** tab (Enforce / Audit only / Not configured) and its own rule list.

## Authoring workflow

1. **Plan the collections.** Decide which of the five you will use. Most estates start with Executable (+ Windows Installer + Script) and leave DLL off.
2. **Generate default rules** (right-click the collection → **Create Default Rules**) as a starter, then review and tighten.
3. **Create rules** with one of two wizards:
   - **Create Rules Wizard** — one rule at a time, with full control over condition.
   - **Automatically Generate Rules** — point it at a reference device/folder and it proposes rules for everything it finds. Fast, but produces broad rules; treat as a first draft.
4. **Deploy in Audit only** and collect the AppLocker event logs.
5. **Build the allow list** from real, observed usage.
6. **Switch to Enforce**, collection by collection, watching for a spike in block events.

> [!warning] Audit the correct audience
> Audit-only mode records only what actually attempts to run on the machines under the GPO. If you audit on the master image but enforce on production, any application that only exists on the production hosts — or is only used by a subset of users — will be silently missed and blocked when you enforce. Audit on (or at least with) the machines and users you will enforce on.

## Event logs and the IDs that matter

The AppLocker log lives under **Event Viewer → Applications and Services Logs → Microsoft → Windows → AppLocker**, split into channels:

| Channel | Covers |
|---|---|
| `Microsoft-Windows-AppLocker/EXE and DLL` | Executable and DLL collections (`.exe`, `.com`, `.dll`, `.ocx`) |
| `Microsoft-Windows-AppLocker/MSI and Script` | Windows Installer and Script collections (`.msi`, `.msp`, `.ps1`, `.bat`, `.cmd`, `.vbs`, `.js`) |
| `Microsoft-Windows-AppLocker/Packaged app-Execution` | Packaged apps at launch (`.appx`) |
| `Microsoft-Windows-AppLocker/Packaged app-Deployment` | Packaged app install/deploy |

The core event IDs (Microsoft-documented):

| ID | Level | Meaning |
|---|---|---|
| **8000** | Error | Policy conversion failed — the policy did not apply correctly. First thing to check if rules "aren't working". |
| **8002** | Information | A file was **allowed** to run (exe/DLL). Also used for events tagged `PolicyName = MANAGEDINSTALLER` — see the managed-installer note below. |
| **8003** | Warning | **Audit-only**: the file was allowed but *would have been blocked* if enforced. This is the event you mine to build the allow list. |
| **8004** | Error | The file was **blocked** (enforced). |
| **8005** | Information | A script or MSI was **allowed** to run. |
| **8006** | Warning | **Audit-only**: a script or MSI *would have been blocked*. |
| **8007** | Error | A script or MSI was **blocked** (enforced). |

Useful detail in an event: the matching rule's **GUID** (an all-zero GUID means *no* rule matched — an implicit deny), the file path in AppLocker variable form (`%OSDRIVE%\…`, `%PROGRAMFILES%\…`), the full path, and the user's SID.

> [!warning] Verify the packaged-app IDs before you rely on them
> The 8000-series IDs above are documented on Microsoft's *Using Event Viewer with AppLocker* page. The packaged-app channels use their own ID range (commonly cited as **8020–8025**: launched/allowed/blocked and deployed/allowed/blocked). Those higher IDs are not shown in a single authoritative AppLocker table, and the newer *Understanding Application Control events* page reuses
> parts of this log for App Control — confirm the exact IDs on your own build's event manifest before writing detection rules against them.

> [!warning] The EXE/DLL log is extremely chatty
> With default rules in place, every allowed launch is logged, so the EXE/DLL channel can dwarf everything else. If you forward it to a SIEM, consider collecting only Error level (8004/8007) or filtering, rather than shipping every 8002/8003.

## PowerShell support

The `AppLocker` module works with **Group Policy policy only** — it has no knowledge of the AppLocker CSP (MDM) configuration.

| Cmdlet | Purpose |
|---|---|
| `Get-AppLockerFileInformation` | Reads file metadata (publisher/hash/path) — or an **event log** — and returns the objects needed to build rules. This is the bridge from audit events to rules. |
| `New-AppLockerPolicy` | Creates a policy object from those file-information objects (choosing condition and action). |
| `Set-AppLockerPolicy` | Writes a policy object into a GPO. |
| `Get-AppLockerPolicy` | Retrieves the local, **effective**, or a domain policy. |
| `Test-AppLockerPolicy` | Simulates "would this file be allowed to run for user X under policy Y?" — the impact check without deploying. |

Typical build-from-audit flow:

```powershell
# 1. Turn audit events into file-information objects
$files = Get-AppLockerFileInformation -EventLog -EventType Audited -LogPath "$env:SystemRoot\System32\Winevt\Logs\Microsoft-Windows-AppLocker%4EXE and DLL.evtx"

# 2. Build a policy from them (publisher rules where possible)
$policy = New-AppLockerPolicy -FileInformation $files -RuleType Publisher, Path -User Everyone

# 3. Test the change before enforcing
Get-ChildItem 'C:\Program Files\MyApp' -Recurse -Filter *.exe |
  Test-AppLockerPolicy -PolicyObject $policy -User "EVERYONE" -Path $_.FullName

# 4. Check what is in force right now (GPO + local merged)
Get-AppLockerPolicy -Effective -Xml | Out-File effective-applocker.xml
```

The **effective-policy check** is the single most useful troubleshooting step: if a rule is not in `Get-AppLockerPolicy -Effective`, GPO inheritance or a higher-priority policy is overriding what you think you deployed.

## Managed installer

**Managed installer** means "trust anything that the software-distribution or endpoint-management agent installed" (ConfigMgr/Intune), so the agent does not need an AppLocker rule per delivered binary.

It is an **App Control for Business (WDAC)** capability — the feature-availability table lists "Managed Installer (MI)" as available for App Control and **not available for AppLocker**. AppLocker therefore has **no managed-installer rule collection of its own**.

Two consequences worth knowing:

- If you need managed-installer authorisation with AppLocker-only infrastructure, the usual proxy is a **path rule** over the software-distribution client's cache. That is much weaker than a real managed installer and is a classic bypass, because the cache location is a file the user's machine controls.
- You may see AppLocker-channel events tagged `PolicyName = MANAGEDINSTALLER`. These come from App Control using the shared AppLocker EXE/DLL log, not from an AppLocker rule.

## AppLocker vs App Control for Business (WDAC) — when to pick which

Microsoft's default position: **use App Control if you can**; it is the technology under active development and it is what gets the management-platform integration.

AppLocker remains the better fit when:

- You have a **mixed OS estate** (including versions App Control does not cover) and need one mechanism.
- You need **different rules for different users or groups on shared computers** — App Control's policies are device-wide and have no per-user rules; AppLocker does.

They are not mutually exclusive: the recommended pattern is to **enforce App Control at the most restrictive sensible level, then use AppLocker to fine-tune per-user or per-group allowances** on shared devices. Be aware that AppLocker (user-mode) and App Control (kernel-mode) policies are separate engines, so "which one blocked this?" matters during troubleshooting.

> [!warning] AppLocker is not a "defensible" security feature
> Microsoft classifies AppLocker as **defence-in-depth, not a defensible Windows security feature**, and points at App Control for Business when the goal is robust protection with no by-design bypasses. Plan AppLocker as a control that raises cost for an attacker, not as a boundary you can certify.

## Edition and OS prerequisites (quick check)

From Microsoft's requirements page: the rules can be configured on any supported OS (a domain controller is allowed); enforcement needs a **supported** OS. Since KB 5024351 the edition restriction is lifted on Windows 10 2004+ / Windows 11; before that (including Windows Server 2019) GPO-delivered policies were limited to Enterprise/Server editions. AppLocker is **not supported on Server Core**.

> [!warning] Two docs disagree on the server list
> The AppLocker *overview* and the *What is AppLocker* page state AppLocker applies to **Windows Server 2016, 2019, 2022 and 2025**, and the feature-availability page says AppLocker is available on "Windows 8 or later". The *Requirements to use AppLocker* table, however, stops at **Windows Server 2019** and does not list 2022/2025. Treat this as an out-of-date table rather than a support statement — 2022/2025 are supported per the product pages — but confirm against the version-specific page if you must cite an edition.
