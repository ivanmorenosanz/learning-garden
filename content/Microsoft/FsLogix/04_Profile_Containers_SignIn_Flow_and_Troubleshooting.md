---
tags: [windows, fslogix, profile-containers, troubleshooting, vdi, learning]
created: 2026-10-29
updated: 2026-10-29
source:
  - https://learn.microsoft.com/en-us/fslogix/concepts-Norm-sign-in-out
  - https://learn.microsoft.com/en-us/fslogix/concepts-multi-concurrent-connections
  - https://learn.microsoft.com/en-us/fslogix/tutorial-redirections-xml
  - https://learn.microsoft.com/en-us/fslogix/troubleshooting-known-issues
---

# 04 — Profile Containers: Sign-In Flow, `Redirections.xml`, Concurrency & Troubleshooting

> Up: [[Microsoft/FsLogix/FsLogix|FSLogix index]] · Previous: [[Microsoft/FsLogix/03_Rule_Sets_Authoring_and_Deployment|03 — Rule sets: authoring & deployment]]

While Notes `02` and `03` focus on Application Masking, this note covers the operational mechanics of **FSLogix Profile & ODFC Containers**: what happens during sign-in/sign-out, how concurrent sessions are handled, how to prevent VHDX bloat with `Redirections.xml`, required SMB/NTFS permissions, and how to diagnose the classic "locked VHDX / temporary profile" failures.

---

## 1. The 6-Step Sign-In & Sign-Out Flow

```mermaid
sequenceDiagram
    participant WL as Winlogon / LSASS
    participant FRX as frxsvc.exe (FSLogix Service)
    participant SMB as Storage Share (VHDLocations)
    participant VHD as Virtual Disk Service (vhdmp.sys)
    participant DRV as frxdrv.sys + frxdrvvt.sys

    WL->>FRX: 1. Notify User Sign-In (User SID & Access Token)
    FRX->>FRX: 2. Check Include/Exclude Groups:<br/>Is user in 'FSLogix Profile Include List' and NOT in 'Exclude List'?
    FRX->>SMB: 3. Locate or Create Folder (<SID>_<Username> or <Username>_<SID>)<br/>and open Profile_<user>.vhdx over SMB
    SMB-->>VHD: 4. Attach VHDX as hidden local volume (\\?\Volume{GUID}\)
    FRX->>DRV: 5. Create C:\Users\local_<user> (for excluded/cache folders)<br/>Redirect C:\Users\<user> -> Mounted VHDX<br/>Load NTUSER.DAT into HKCU
    FRX-->>WL: 6. Profile Ready -> Proceed to Shell (explorer.exe / wfshell.exe)
```

### What Happens at Sign-Out (and Why Orphaned Locks Happen)
1. User logs off → Windows unloads `HKCU` (`NTUSER.DAT`) and closes open file handles in `C:\Users\<user>`.
2. `frxsvc` merges/deletes `C:\Users\local_<user>`, detaches the `.vhdx` from `vhdmp.sys`, and closes the SMB handle on the file server.
3. **Why a VHDX gets "stuck locked":** If a session host crashes (`BSOD` / hard hypervisor reset), loses network connectivity to the SMB share mid-logoff, or a background process (antivirus agent, hung `teams.exe` / `searchprotocolhost.exe`) holds an open handle to `NTUSER.DAT`, the SMB server still thinks the `.vhdx` is open exclusively by the first host when the user reconnects to a second VDA!

---

## 2. Single-Session vs. Multi-Session Concurrency (`ProfileType`)

By default, a single `.vhdx` file over SMB can only be opened in **Read/Write** mode by **one VM at a time**. If users launch published applications spread across multiple Citrix VDAs simultaneously, you must configure **`ProfileType`** (`HKLM\SOFTWARE\FSLogix\Profiles\ProfileType`):

| `ProfileType` Value | Mode Name | How It Handles a Second Concurrent Session | When to Use |
|---|---|---|---|
| **`0` (Default)** | **Normal (Single R/W connection)** | Second session **fails to attach** the VHDX (falls back to a temporary/local profile or blocks sign-in if `PreventLoginWithTempProfile = 1`). | Single-session VDI desktops where 1 user = 1 VM. |
| **`1`** | **Read-Write Differencing Disk** | Creates a writable differencing disk (`RW.vhdx`), merges changes back to the base VHDX on sign-out **only if no other session is open**; if a second session opens concurrently, falls back to Read-Only. | Single-session environments needing safe rollback testing. |
| **`2`** | **Read-Only Disk** | Always attaches a read-only differencing disk (`RO.vhdx`); all session changes are discarded at sign-out. | Mandatory/kiosk profiles. |
| **`3` (Citrix Multi-Host Standard)** | **Try for Read-Write and Fall Back to Read-Only** | Session #1 gets **Read/Write** access (`RW.vhdx`). If the user launches a second session on a different VDA simultaneously (or reconnects while VDA #1 is still logging off!), Session #2 seamlessly attaches a **Read-Only** differencing disk (`RO_<n>.vhdx`) instead of failing! | **Recommended whenever users can land on multiple session hosts or reconnect rapidly after a disconnect.** |

---

## 3. Controlling VHDX Bloat with `Redirections.xml`

Without exclusions, modern browsers and collaboration apps (`Teams`, `Chrome`, `Edge` `Cache` / `Code Cache` / `Service Worker`) quickly inflate every user's `.vhdx` to 15–30 GB and slow down sign-in.

FSLogix reads an XML configuration file (**`Redirections.xml`**) from a central share (`RedirXMLSourceFolder`):
- Any folder listed under `<Exclude Copy="0">` is redirected to the ephemeral local disk (`C:\Users\local_<username>\...`) and **automatically deleted at sign-out**, never touching the network VHDX!

```xml
<?xml version="1.0" encoding="UTF-8"?>
<FrxProfileFolderRedirection ExcludeCommonFolders="0">
  <Excludes>
    <!-- Exclude browser & Teams transient caches from roaming in the VHDX -->
    <Exclude Copy="0">AppData\Local\Google\Chrome\User Data\Default\Cache</Exclude>
    <Exclude Copy="0">AppData\Local\Google\Chrome\User Data\Default\Code Cache</Exclude>
    <Exclude Copy="0">AppData\Local\Microsoft\Edge\User Data\Default\Cache</Exclude>
    <Exclude Copy="0">AppData\Local\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams\Logs</Exclude>
    <Exclude Copy="0">AppData\Local\Temp</Exclude>
  </Excludes>
  <Includes>
    <!-- Explicitly keep tiny critical files inside an excluded parent tree if needed -->
  </Includes>
</FrxProfileFolderRedirection>
```

> [!note] Shrinking VHDX Files (Compaction)
> Deleting files inside a dynamic `.vhdx` frees blocks *inside* the NTFS volume, **but does not shrink the `.vhdx` file size on the SMB share automatically**. FSLogix v2210+ includes native **VHD Disk Compaction** at sign-out (`CompactDisk = 1`, enabled by default) which automatically runs `Optimize-VHD` during logoff when reclaimable free space exceeds 20%.

---

## 4. Mandatory Storage Permissions & Antivirus Exclusions

### 4.1 Required NTFS Permissions on the Profile Share Root
Misconfigured NTFS permissions on the SMB share are the #1 cause of `"Access Denied"` during initial profile creation:

| Principal | Permissions | Applies To (Scope) | Why |
|---|---|---|---|
| **`CREATOR OWNER`** | **Full Control** (or Modify) | **Subfolders and files only** | Allows the user to read/write inside *only their own* `<SID>_<Username>` folder after creating it |
| **`Authenticated Users`** (or `FSLogix_Users` group) | **Modify** (or Read/Execute + Create Folders) | **This folder only** (`Non-inherited!`) | Allows a new user to create their top-level `<SID>_<Username>` directory without being able to open anyone else's folder! |
| **`SYSTEM` & `Administrators`** | **Full Control** | **This folder, subfolders and files** | Administrative & maintenance access |

### 4.2 Mandatory Antivirus / Defender (MDE) Exclusions on Session Hosts
If Microsoft Defender or third-party AV scans `.vhdx` files while `vhdmp.sys` is mounting or writing to them, it causes severe I/O stalls and locked-profile corruption:
- **Exclude files/extensions:** `*.vhd`, `*.vhdx`, `*.rw.vhd`, `*.rw.vhdx`, `*.ro.vhd`, `*.ro.vhdx`, `*.lock`, `*.meta`
- **Exclude folders:** `C:\ProgramData\FSLogix\Cache\*`, `C:\ProgramData\FSLogix\Proxy\*`, `C:\Windows\Temp\*.vhd*`
- **Exclude processes:** `C:\Program Files\FSLogix\Apps\frxsvc.exe`, `frxccds.exe`, `frxdrv.sys`, `frxdrvvt.sys`

---

## 5. Troubleshooting Triage Table (`frxsvc` Logs & Event IDs)

Where to look on the VDA:
1. **Text Logs (most detailed):** `C:\ProgramData\FSLogix\Logs\Profile\Profile_<YYYYMMDD>.log`
2. **Windows Event Log:** `Applications and Services Logs > Microsoft > FSLogix-Apps > Operational`

| Symptom | Log Signature / Reason Code | Root Cause | Concrete Fix |
|---|---|---|---|
| **User logs in with a blank Temporary Profile (`C:\Users\TEMP`)** | `Reason=5 (REASON_LOCAL_PROFILE_EXISTS)` | A leftover `C:\Users\<username>` folder or stale registry key under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\<SID>` already existed on the VDA before FSLogix tried to mount the VHDX. | Enable **`DeleteLocalProfileWhenVHDShouldApply = 1`** in GPO (`HKLM\SOFTWARE\FSLogix\Profiles`) so FSLogix automatically purges stale local profile folders before mounting! |
| **Sign-in hangs at *"Waiting for FSLogix Apps Services"* then fails** | `ErrorCode=32 (ERROR_SHARING_VIOLATION)` | The user's `.vhdx` is still locked by an orphaned SMB session from a previous disconnected/crashed VDA. | Close the open `.vhdx` handle in `Computer Management > Shared Folders > Open Files` on the file server (`Close-SmbOpenFile`), and set `ProfileType = 3` (R/W with R/O fallback) + `LockedRetryCount = 12`, `LockedRetryInterval = 5`. |
| **First-time user fails to create profile container** | `ErrorCode=5 (ERROR_ACCESS_DENIED)` on `CreateDirectory` | Missing `Create Folders` (`This folder only`) permission for the user's group on the SMB share root, or SMB share-level permission set to `Read` instead of `Change`/`Full Control`. | Fix SMB Share permissions (`Change` for `Authenticated Users`) + NTFS root permissions table in §4.1 above. |
| **Sign-in fails after April 2026 Windows Server update** | `ErrorCode=1326` / Kerberos ticket failure to SMB share | Storage appliance / NetApp / Samba share only supported legacy `RC4-HMAC` Kerberos encryption, disabled by April 2026 AD Kerberos hardening. | Enable **AES128-SHA1 / AES256-SHA1** on the storage computer object in AD (`msDS-SupportedEncryptionTypes`). |
| **Office Outlook / Teams search index is broken or rebuilding on every logon** | Windows Search (`WSearch`) index out of sync | Windows 10/11 / Server 2019+ already roams the per-user search catalog inside the Profile Container natively; turning on legacy FSLogix `RoamSearch` conflicts with the OS! | Set `RoamSearch = 0` (disabled) on Windows Server 2019 / 2022 / 2025 and let the native Windows per-user search index live inside the Profile Container. |

## Sources

- [Microsoft Learn — FSLogix Sign-In and Sign-Out Flow](https://learn.microsoft.com/en-us/fslogix/concepts-Norm-sign-in-out)
- [Microsoft Learn — Concurrent or Multiple Connections (`ProfileType`)](https://learn.microsoft.com/en-us/fslogix/concepts-multi-concurrent-connections)
- [Microsoft Learn — Create and Use `Redirections.xml`](https://learn.microsoft.com/en-us/fslogix/tutorial-redirections-xml)
- [Microsoft Learn — FSLogix Troubleshooting & Known Issues](https://learn.microsoft.com/en-us/fslogix/troubleshooting-known-issues)
