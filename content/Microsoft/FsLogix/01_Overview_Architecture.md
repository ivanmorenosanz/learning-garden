---
tags: [windows, fslogix, architecture, vdi, learning]
created: 2026-10-13
updated: 2026-11-24
source:
  - https://learn.microsoft.com/en-us/fslogix/overview-what-is-fslogix
  - https://learn.microsoft.com/en-us/fslogix/concepts-fslogix-terminology
  - https://learn.microsoft.com/en-us/fslogix/concepts-container-types
  - https://learn.microsoft.com/en-us/fslogix/concepts-fslogix-cloud-cache
  - https://learn.microsoft.com/en-us/fslogix/overview-prerequisites
---

# 01 — Overview & architecture

> Up: [[FsLogix|FSLogix index]]

FSLogix solves three problems of non-persistent Windows sessions at once: slow sign-ins, profiles that don't follow the user, and per-audience image sprawl.

| Problem | FSLogix answer |
|---|---|
| Profile roams as a copy → slow logon/logoff | Profile Container: a VHD is *mounted* as `C:\Users\<user>`, not copied |
| Office data (Outlook/Teams/OneDrive) needs to be roamed too | ODFC Container with the same redirection model |
| Different users need different apps | Application Masking (Rule Sets) — see [[02_Application_Masking_Concepts\|note 02]] |
| Storage/region outage loses the profile | Cloud Cache with multiple `CCDLocations` |

## Components on the session host

| Component | Role |
|---|---|
| `frxsvc` — FSLogix Apps Services | The orchestrator: reads configuration and Rule Sets, matches them to the signing user, mounts containers, hands rule sets to the drivers. The first thing to check when "FSLogix is broken". |
| `frxdrv.sys` | File-system filter driver: virtualizes and redirects paths (profile, and hiding rules for files/folders). |
| `frxdrvvt.sys` | Registry filter driver ("view"): per-user registry view, used by hiding and specify-value rules. |
| `frxccds.exe` + `frxccd.sys` | Cloud Cache driver/service (only when Cloud Cache is used). |
| **Rule Editor** (`RuleEditor.exe`) | Standalone authoring tool for Rule Sets. Installed on an admin machine, **not** needed on session hosts. |

Because redirection and hiding happen *below* the application (kernel filter drivers), applications believe the profile is local and the hidden items simply don't exist. That is the whole trick: no app has to be modified or uninstalled.

## Containers

A **container** is a VHD/VHDX file holding data for one container type, mounted into the session.

| Type | Contents | Typical use |
|---|---|---|
| **Profile Container** | The whole profile (registry hive under `AppData`, files, settings) | Full profile roaming; the normal choice |
| **ODFC Container** | Only Microsoft 365 data: Outlook, Teams, OneDrive, SharePoint, OneNote | Used when another profile product (e.g. Citrix UPM) already roams the profile |

Container location is configured on the hosts:

- `VHDLocations` — plain SMB/Azure provider(s), one container per user.
- `CCDLocations` — Cloud Cache variant; **never set both**.

### What FSLogix deliberately keeps local

Not everything belongs in the container. FSLogix automatically redirects sensitive/identity data to a local profile (`C:\Users\local_<user>`), for example:

- `AppData\Roaming\Microsoft\Protect` and `Credentials`, Office file cache.
- Identity/token caches: `TokenBroker`, `OneAuth`, `IdentityCache`, `IdentityCRL`, AAD/WorkplaceJoin state.

This is why hybrid/Entra-joined sign-in behaves differently inside a container, and why "just copy the whole profile" is not equivalent to FSLogix.

## Cloud Cache (CCD)

Cloud Cache operates the profile from a **local cache** during the session and syncs to one or more **remote storage providers** listed in `CCDLocations`.

- Remote providers keep full copies of the cache; a proxy file (`Profile_<user>.vhd`) presents the container to Windows and buffers I/O.
- Providers are classified **healthy / unhealthy**. If all become unhealthy mid-session, the local cache keeps working and grows until one returns.
- Common recommendations: `ClearCacheOnLogoff = 1`, and providers of *different kinds* (e.g. SMB + Azure Files/ANF) so one platform outage can't take out both copies.
- It is not a container type — it is a configuration layered on Profile/ODFC containers.

## Configuration surface

- Registry: `HKLM\SOFTWARE\FSLogix\...` (Profiles, Apps), with the policy shadow `HKLM\SOFTWARE\Policies\FSLogix\...`.
- Delivered as **Group Policy ADMX templates or Intune settings**; FSLogix itself is configured on the session hosts, not on the storage.
- Storage requirements: SMB/Azure file share with enough IOPS/latency, permissions, and **antivirus exclusions** — excluding the FSLogix binaries, `C:\ProgramData\FSLogix`, and container files/extensions (`.VHD`/`.VHDX`, `.lock`, `.meta`) is standard, because AV scanning mounted VHDX is a leading cause of profile corruption.

## Recent behaviour changes worth knowing

- **Kerberos hardening (April 2026 Windows Server update):** default encryption moves RC4 → AES-SHA1. File shares hosting FSLogix containers must be AES-SHA1-capable or they may fail; upgrade before the update lands.
- Deprecated/retired since Aug 2023–Feb 2025: Java Rule Editor, App Container (VHD) rules, Profiles Configuration Tool, `FRXTray`/profile status, 32-bit support, Server 2012 R2. See [[02_Application_Masking_Concepts|note 02]] for what this means for masking.
