---
tags: [microsoft, windows, active-directory, azure, fslogix, applocker, app-v, power-bi, vdi, learning]
created: 2026-10-29
updated: 2026-12-15
---

# Microsoft Windows Server, VDI & Azure Hub

> Up: [[index|Learning Hub]] · Companion hub: [[Citrix/Citrix|Citrix & VDI Hub]] · [[DevOps/DevOps|DevOps & IaC Hub]]

This hub connects all Microsoft learning tracks in `Learning/Microsoft/` — showing how **Active Directory & Group Policy**, **FSLogix**, **AppLocker**, **App-V**, **Windows VDI Internals**, **[[Microsoft/Azure/Azure|Microsoft Azure]]** (**AZ-104**), **Azure Virtual Desktop (AVD)**, and **Power BI** fit together across enterprise infrastructure, cloud desktops, and reporting.

---

## How the On-Host Stack Fits Together During a User Logon

When a user logs on to a non-persistent Windows Server / multi-session VDI host, four Microsoft subsystems execute in a strict sequence:

```mermaid
flowchart LR
    A["1. Active Directory & Kerberos<br/>Authenticate user & machine<br/>Resolve Site, DC & Group SIDs"] --> B["2. Group Policy (GPO / RSOP)<br/>Apply Computer + User GPOs<br/>(LSDOU + Loopback Replace/Merge)"]
    B --> C["3. FSLogix (frxsvc + Filter Drivers)<br/>Mount Profile/ODFC VHDX to C:\\Users\\<br/>Apply App Masking (.fxr/.fxa) rules"]
    C --> D["4. AppLocker & App-V<br/>AppLocker enforces Exe/Script/DLL rules<br/>App-V mounts virtual app packages"]
```

1. **[[Microsoft/AD/AD|Active Directory (AD DS)]]:** Verifies the user's Kerberos ticket (or [[Citrix/FAS|FAS]] smart-card cert), builds the user's security access token (containing all group SIDs), locates the closest site DC via DNS SRV + LDAP Ping, and delivers Group Policy (`GPC` + `SYSVOL` `GPT`).
2. **[[Microsoft/FsLogix/FsLogix|FSLogix]]:** Before the user shell (`explorer.exe` or `wfshell.exe`) loads, `frxsvc` mounts the user's roaming **Profile Container (`.vhdx`)** over SMB so `C:\Users\<user>` behaves like a fast local disk, and activates kernel filter drivers (`frxdrv.sys`, `frxdrvvt.sys`) to hide unlicensed software via **Application Masking (`.fxr`/`.fxa`)**.
3. **[[Microsoft/AppLocker/AppLocker|AppLocker]]:** Kernel enforcement (`appid.sys` + `AppIDSvc`) checks every executable, PowerShell script, MSI installer, and DLL against Group Policy allow/deny rules based on digital publisher signature, path, or file hash.
4. **[[Microsoft/App-V/App-V|Microsoft App-V 5]]:** Streams and isolates packaged applications inside a virtual filesystem (`VFS`) and virtual registry (`VREG`) so conflicting app versions run side-by-side on the same golden image without polluting the base OS.

---

## Learning Tracks in `Learning/Microsoft/`

| Track | Scope | Notes |
|---|---|---|
| **[[Microsoft/AD/AD\|1. Active Directory (AD DS)]]** | Directory architecture (`NTDS.dit`, partitions, GC), Forests/Trees/Domains/Trusts, AGDLP groups & gMSAs, Kerberos & DNS DC Locator, KCC replication & FSMO roles, Group Policy, CLI/PS tools, Entra ID Hybrid, and fast `GC://` / range queries / `S4U` Scheduled Task auth | `AD.md` + Notes `01`–`08` |
| **[[Microsoft/FsLogix/FsLogix\|2. FSLogix Containers & App Masking]]** | Filter driver architecture, Profile vs. ODFC Containers, Cloud Cache (`CCDLocations`), Application Masking concepts & Rule Editor workflow, plus VHDX sign-in flow, `Redirections.xml`, concurrency modes & troubleshooting | `FsLogix.md` + Notes `01`–`04` |
| **[[Microsoft/AppLocker/AppLocker\|3. AppLocker Application Control]]** | 5 rule collections, Publisher/Path/Hash conditions, default rules requirement, AuditOnly vs. EnforceMode authoring via Event IDs `8001–8004`, and AppLocker vs. SRP vs. WDAC | `AppLocker.md` + Notes `01`–`03` |
| **[[Microsoft/App-V/App-V\|4. Microsoft App-V 5]]** | Sequencing & package files (`.appv`, `.osd`), VFS/VREG isolation, Publishing Server vs. standalone PowerShell deployment, Connection Groups, and Server 2025 support lifecycle | `App-V.md` + Notes `01`–`03` |
| **[[Microsoft/Windows_VDI_Internals/Windows_VDI_Internals\|5. Windows VDI Internals & Sealing]]** | MDE sensor cloning (`senseGuid`) & 2-stage golden-image sealing, `DISM` provisioned AppX, UEFI Secure Boot `CA 2023` rollover, vTPM/Credential Guard firmware parity, WinRM `5985`/`5986`, and PS7 `ForEach-Object -Parallel` | `Windows_VDI_Internals.md` + Notes `01`–`02` |
| **[[Microsoft/Azure/AZ-104/AZ-104\|6. Microsoft Azure Administrator (AZ-104)]]** | Complete Azure certification track: Foundations, Entra ID & RBAC/Policy, Storage, Compute (VMs, VMSS, App Service, ACR/ACI/Container Apps), Networking (VNets, NSGs, DNS, Peering, Private Link, Load Balancing), Monitor/KQL/Backup/ASR, Labs, Cheat Sheet, Practice & Exam Dump | `AZ-104.md` + 25 Topic Notes + `08_Exam_Objective_Map` + `exam-dump/` |
| **[[AVD\|7. Azure Virtual Desktop (AVD)]]** | Control plane vs. data plane, host pools, RBAC `useApplications`, `WVDConnections` + DCE/DCR, KPI sweep-line maths, Reverse Connect & Shortpath & Private Link, Pooled/Personal Scaling Plans, Provisioned v2 SSD + Entra Kerberos + OneDrive KFM, and Confidential VMs (AMD SEV-SNP + HSM CMK) | `AVD.md` + Notes `01`–`07` |
| **[[Microsoft/PowerBI/PowerBI\|8. Power BI Modeling, DAX & Dynamic RLS]]** | Star Schema (`1:*`), grain discipline, DAX filter vs. row context (`CALCULATE`), Power Query M, row-matched Dynamic RLS (`Viewer` role rule, avoiding cross-product leaks), and PBIP (`TMDL` + `PBIR`) source control | `PowerBI.md` + Notes `01`–`02` |

## History

- **24/11/2026:** Linked the new AZ-104 official-objective map and refreshed the Azure track scope to reflect current ACR/ACI/Container Apps coverage.
- **10/12/2026:** Expanded AD (`Note 08` on `GC://`, range paging & Task Scheduler `S4U`) and AVD (`Notes 04–07` covering Networking, Scaling Plans, Entra Kerberos/OneDrive KFM, and Confidential VMs + HSM CMK), and added two new Microsoft tracks: **Windows VDI Internals** and **Power BI**.
