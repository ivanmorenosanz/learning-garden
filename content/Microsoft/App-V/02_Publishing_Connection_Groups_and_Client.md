---
tags: [app-v, publishing, connection-groups, appvclient, learning]
created: 2026-10-14
source:
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-application-publishing-and-client-interaction
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-configure-the-client-to-receive-updates-from-the-publishing-server
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-managing-connection-groups
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-enable-the-app-v-desktop-client
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-connection-group-file
  - https://learn.microsoft.com/en-us/powershell/module/appvclient/publish-appvclientpackage
  - https://learn.microsoft.com/en-us/powershell/module/appvclient/sync-appvpublishingserver
---

# 02 — Publishing, connection groups & client

> Up: [[App-V|App-V index]]

A package on disk is inert until it is **published** to a user or a machine. This note covers the three ways a package reaches a session, the client service that does the work, and how connection groups change the picture.

## How packages reach a user

| Source | Mechanism | Publishing refresh | Where it fits |
|---|---|---|---|
| **File / GPO / ESD** (standalone) | The `.appv` (or its `.msi`) is placed on the machine; a logon script or software-distribution agent runs `Add-AppvClientPackage` + `Publish-AppvClientPackage` | No server contact | Small estates; estates with ConfigMgr/Intune already |
| **Publishing server** (full infrastructure) | The client contacts the server; the server returns the entitled package list | Yes — automatic, scheduled | Centralised estates |
| **Third-party server / app attach** | A non-Microsoft server, or Citrix/AVD app attach, serves the same `.appv` packages | Depends on product | Migrating away from the App-V servers without re-packaging |

The key point: the package format is stable, so *the delivery mechanism can change without re-sequencing*. That is why an estate can keep its App-V packages while the Microsoft server components are retired.

## The publishing server and publishing refresh

With the management/publishing servers installed, the client is pointed at a publishing server and then refreshes on a schedule:

```powershell
Add-AppvPublishingServer  -Name "MyPubSrv" -URL https://MyPubSrv/AppvPublishing
Sync-AppvPublishingServer -ServerId 1        # refresh now
Set-AppvPublishingServer  -ServerId 1 -GlobalRefreshOnLogon $true -UserRefreshOnLogon $true
```

The refresh exists in two scopes, configured separately per server:

| Scope | Applies to | Client configuration values |
|---|---|---|
| **Global** | packages published to the *computer* (all users) | `GlobalRefreshEnabled`, `GlobalRefreshOnLogon`, `GlobalRefreshInterval` |
| **User** | packages published to the *signed-in user* | `UserRefreshEnabled`, `UserRefreshOnLogon`, `UserRefreshInterval` |

Refresh is triggered at logon, at machine startup, or on an interval (scheduled tasks created when the publishing server is configured, plus a manual `Sync-AppvPublishingServer`). Because App-V is not a scheduler itself, the refresh ride on Windows Task Scheduler.

### What a refresh does

```text
client ──HTTP──► publishing server   "which packages am I entitled to?" (user or machine identity)
                 ◄── XML list of packages ──┐
client opens the .appv ◄───────────────────┘
  → download AppxManifest.xml + StreamMap.xml to the package store
  → stream the publishing block (icons, PE headers, scripts)
  → stage sparse files for the listed directories
  → write machine catalog entries (Manifest.xml, DeploymentConfiguration.xml)
  → copy Registry.dat to %ProgramData%\Microsoft\AppV\Client\VReg\<VersionGUID>.dat
  → register the package with the App-V kernel driver
  → publish for the target (user or global): write the user/machine catalog, create
    shortcuts and FTAs, back up the previous integration points
```

Entitlement is decided *server-side*, per user or per machine, and normally maps to AD groups. Removing entitlement unpublishes the integration points for that target; it does not delete the package files from the store.

## Connection groups

A **connection group** runs several packages in one virtual environment so they can interact, while each package is still managed (sequenced, updated, versioned) on its own. (In App-V 4.x the same idea was called Dynamic Suite Composition.)

- Defined by a **connection-group XML** file, applied to the client with `Add-AppvClientConnectionGroup` and switched on with `Enable-AppvClientConnectionGroup`.
- Each member package is identified by `PackageId` + `VersionId`; `VersionId="*"` means "the latest available version".
- **Order is precedence.** The first package in the group has the highest precedence: it wins conflicting registry values, and file-name lookups search the packages in order. If the same package is in two groups, the group **`Priority`** field decides which environment it runs in when launched from a native process (e.g. Explorer).
- Identical folder paths across member packages are **merged** into one virtual directory, which is what lets a plug-in package see the host application's files.
- `IsOptional="true"` makes a member package non-mandatory for the group.

Typical groups: an application + its add-in; an application + a middleware runtime; Office + a regional extension. Required for anything that must share state across two packages — an isolated package cannot reach another package's files at all.

## Per-context installation: standalone client vs shared session host

The same client behaves differently depending on how many users share the machine.

| Concern | Single-user device (standalone) | Shared session host (RDS / Citrix / AVD) |
|---|---|---|
| Publishing scope | per-user is natural | publish **globally** (per-machine) so all users see the app |
| Package store | full local copy is fine | use **Shared Content Store** mode (`Set-AppVClientConfiguration -SharedContentStoreMode 1`) so the store is a read-only cache streamed from the source, not a per-user full copy |
| User catalog | roams with the user | per-user catalog is recreated/roamed per session; global publishing avoids relying on it |
| Version management | one owner | keep multiple package versions side by side; disable the old one and re-point the group |
| Conflict surface | low | higher — the reason for connection groups and careful precedence |

> [!warning] Shared Content Store implies a reachable source
> `SharedContentStoreMode` reduces local disk and staging cost on dense hosts, but content is pulled on demand from the configured source. If the source is unreachable at launch, the application cannot start. Treat it as a streaming optimisation, not a way to run without the package source.

## The client, the service and the cache

| Item | Detail |
|---|---|
| **Client service** | The App-V client runs as a Windows service. It is what mounts the virtual environment and enforces the package scope. If it is not running, no virtual application launches. |
| **Enabling** | GPO **Computer Configuration → Administrative Templates → System → App-V → Enables App-V Client = Enabled**, or PowerShell `Enable-Appv`; verify with `Get-AppvStatus`. Restart required. |
| **Package store** | `%ProgramData%\App-V` by default; set with `Set-AppVClientConfiguration -PackageInstallationRoot`. Must be a **local** path. |
| **Machine catalog** | `%ProgramData%\Microsoft\AppV\Client\Catalog` — per-machine publishing policy (Manifest, DeploymentConfiguration, global UserManifest). |
| **User catalog** | `%AppData%\Microsoft\AppV\Client\Catalog` — per-user entitlement. Roam it together with `HKCU\Software\Microsoft\AppV\Client\Packages`, or neither. |
| **COW** | `%AppData%` (roaming) and `%LocalAppData%` `\Microsoft\AppV\Client\VFS` — per-user writes. |

### Everyday client cmdlets

| Cmdlet | Purpose |
|---|---|
| `Get-AppvStatus` | Is the client enabled? |
| `Enable-Appv` | Enable the client |
| `Add-AppvClientPackage` | Stage a package from a file |
| `Publish-AppvClientPackage` | Publish (per-user, or `-Global`), optionally with a dynamic user config |
| `Get-AppvClientPackage` | List staged packages |
| `Add-AppvClientConnectionGroup` / `Enable-AppvClientConnectionGroup` | Install / activate a connection group |
| `Add-AppvPublishingServer` / `Set-AppvPublishingServer` / `Sync-AppvPublishingServer` | Configure and trigger publishing refresh |
| `Set-AppvClientConfiguration` | Client-wide settings (store root, streaming, shared content store, …) |
| `Mount-AppvClientPackage` | Pre-load package content into the local cache |

## Mental model

```text
         ┌── file/GPO ──┐
package ─┼── publishing ─┼──► client service ──► publish for user or globally
(.appv)  └── 3rd party ──┘        │
                                  ├─ user catalog  (%AppData%)   → this user only
                                  └─ machine catalog (%ProgramData%) → everyone on the host

several packages + connection-group XML ──► one merged virtual environment
```
