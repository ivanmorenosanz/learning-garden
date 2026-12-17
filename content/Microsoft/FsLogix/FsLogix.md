---
tags: [windows, fslogix, vdi, profile-containers, application-masking, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/fslogix/overview-what-is-fslogix
  - https://learn.microsoft.com/en-us/fslogix/concepts-fslogix-terminology
  - https://learn.microsoft.com/en-us/fslogix/concepts-container-types
---

# FSLogix — Profile Containers & Application Masking

> Up: [[Microsoft/Microsoft|Microsoft & Cloud Hub]] · Related: [[Citrix/Citrix|Citrix & VDI Hub]] · [[Microsoft/AppLocker/AppLocker|AppLocker]] · [[Microsoft/Azure/AVD/06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM|AVD Storage, Entra Kerberos & OneDrive KFM]]

Microsoft's kernel-level **profile containerization** and **application masking** agent for non-persistent Windows sessions (Citrix DaaS/PVS, RDSH, Azure Virtual Desktop).

- Gives users a **fast, local-feeling Windows profile** on any non-persistent session host by **mounting a virtual disk (`.vhdx`) over the network** at `C:\Users\<username>` instead of copying thousands of files at sign-in/sign-out.
- Controls **which installed applications a user can see and run** on a shared golden image via **Application Masking (`.fxr` / `.fxa` Rule Sets)** — eliminating per-department golden image sprawl.
- **Included entitlement:** Bundled at no extra cost with Microsoft 365 E3/E5/F3, Windows 10/11 Enterprise E3/E5, Windows VDA, or RDS CALs.

---

## The 60-Second Architecture Model

```mermaid
flowchart LR
    SMB[("SMB File Share / Azure Files<br/>Profile_<user>.vhdx<br/>ODFC_<user>.vhdx")] <-->|"Block-level VHDX mount<br/>at User Sign-In"| FRX["frxsvc.exe<br/>(FSLogix Apps Service)"]

    RULES["C:\\Program Files\\FSLogix\\Apps\\Rules<br/>*.fxr (Hiding/Redirect Rules)<br/>*.fxa (AD User/Group Assignments)"] --> FRX

    FRX --> DRV1["frxdrv.sys<br/>(File-System Filter Driver)<br/>Redirects C:\\Users\\<user> -> VHDX<br/>& Hides Masked App Folders/Files"]
    FRX --> DRV2["frxdrvvt.sys<br/>(Registry Filter Driver)<br/>Mounts HKCU Hive from VHDX<br/>& Hides Masked App Registry Keys"]

    DRV1 & DRV2 --> SESS["User Session<br/>Sees persistent local profile<br/>& ONLY permitted applications!"]
```

---

## Learning Path in This Folder

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[Microsoft/FsLogix/01_Overview_Architecture\|01 — Overview & architecture]] | 15 min | Explain `frxsvc`, `frxdrv.sys`, `frxdrvvt.sys`, Profile vs. ODFC Containers, what stays in `local_<user>`, and Cloud Cache (`CCDLocations`) |
| 2 | [[Microsoft/FsLogix/02_Application_Masking_Concepts\|02 — Application Masking concepts]] | 15 min | Explain how `.fxr` (rules) and `.fxa` (assignments) hide apps, fonts, printers, files, and registry keys at sign-in without uninstalling anything |
| 3 | [[Microsoft/FsLogix/03_Rule_Sets_Authoring_and_Deployment\|03 — Rule sets: authoring & deployment]] | 15 min | Author rules in `RuleEditor.exe`, distribute `.fxr`/`.fxa` files to `C:\Program Files\FSLogix\Apps\Rules`, and audit masking vs. [[Microsoft/AppLocker/AppLocker\|AppLocker]] |
| 4 | [[Microsoft/FsLogix/04_Profile_Containers_SignIn_Flow_and_Troubleshooting\|04 — Profile Containers: sign-in flow, Redirections.xml, concurrency & troubleshooting]] | 20 min | Trace the 6-step VHDX sign-in mount flow, configure `ProfileType` concurrency modes, write `Redirections.xml` cache exclusions, set SMB/NTFS ACLs, and troubleshoot locked VHDX or temporary profiles |

For cloud-native Entra-joined Azure Files hosting (`Provisioned v2 SSD`, `Entra Kerberos`, `RoamIdentity=0`, and OneDrive KFM), continue to [[06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM|AVD Chapter 06 — Storage, FSLogix & Entra Kerberos]].
