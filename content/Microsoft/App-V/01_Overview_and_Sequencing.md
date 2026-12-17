---
tags: [app-v, sequencing, virtual-file-system, pvad, learning]
created: 2026-10-14
updated: 2026-11-24
source:
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-deploying-the-appv-sequencer-and-client
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-application-publishing-and-client-interaction
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-dynamic-configuration
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-creating-and-managing-virtualized-applications
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/appv-v5/about-app-v-50-sp3
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-managing-connection-groups
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-connection-group-virtual-environment
---

# 01 — Overview & sequencing

> Up: [[App-V|App-V index]]

Sequencing turns a normal install into a package. The package is then *mounted* by the client into a **virtual environment** — the layer of file-system and registry redirection that makes an uninstalled application look installed to one process (or to one connection group of processes) while leaving the real OS untouched.

## What sequencing actually does

The sequencer watches a single installation and records the delta it produces. The workflow (App-V 5 `Sequencer.exe`, on a clean machine — a VM snapshot is the usual hygiene step):

1. Name the package and, optionally, set the **Primary Virtual Application Directory** (PVAD) — the install root (see below).
2. **Begin monitoring**, run the application's own installer into that root.
3. **Launch each application once** after install to capture first-run state (licences, per-machine config), then stop monitoring.
4. Review and prune the capture: the **Files**, **Virtual Registry** and **Virtual File System** tabs show what was recorded; the **Applications** tab holds shortcuts and file-type associations.
5. Save → the package file (`.appv`), optionally with a `.msi` deployment wrapper.

Because the capture is a delta on a machine that already had a base OS, the golden rule is *sequence on the same OS baseline as the target, on a machine dedicated to sequencing* — anything else lands in the package as noise.

## What the package contains

| Artefact | What it is |
|---|---|
| `.appv` | The package container (built on the AppX/Open Packaging Conventions layout). Holds the application files — largely as **sparse files**, so the real size is paid only when a file is actually read — plus the manifest and the captured registry hive. |
| `.msi` | Optional wrapper so the `.appv` can be deployed through GPO, ConfigMgr or any ESD tool. |
| `Manifest.xml` | The default publishing policy: which applications exist, and which extensions (shortcuts, FTAs, COM, services, …) they expose. |
| `DeploymentConfig.xml` | Machine-wide and user-configurable overrides; global extensions; machine registry; product source URL; machine-context scripts. |
| `UserConfig.xml` | Per-user overrides; user scripts; enabling/disabling individual extensions for a chosen audience. |
| Connection-group XML | Defines which packages share one virtual environment (see [[02_Publishing_Connection_Groups_and_Client\|note 02]]). |

The `.appv` format is an OPC container: it is inspected with standard package tooling, and the `AppxManifest.xml` / `StreamMap.xml` inside it drive the client's streaming of the "publishing block" (icons, PE headers, scripts) before the bulk of the content is fetched.

## The virtual environment ("bubble")

The App-V client creates one virtual environment per package — or per connection group. Community documentation calls it the **bubble**; Microsoft's own term is *virtual environment*. Two redirection surfaces are involved:

### Files

The package's content is expanded into the **package store** — by default `%ProgramData%\App-V` on the client, configurable with `Set-AppVClientConfiguration -PackageInstallationRoot` (registry: `HKLM\SOFTWARE\Microsoft\AppV\Client\Streaming`). Content falls into two distinct areas:

| Area | Where it came from | How the client treats it |
|---|---|---|
| **PVAD** | Files written *under the install root you chose at sequencing time* | Stored under the package root; presented to the application at its original path, but **hidden** from a normal directory listing. Isolated — no overlay on the real OS. |
| **VFS** | Files written *anywhere else* on the system volume | Stored under the package's `VFS\<folder>` subtree and **overlaid** by the App-V filter driver on top of the corresponding real path (`{ProgramFilesX86}`, `{SystemX86}`, `{Windows}`, `{AppData}`, …). |

### Registry

The package's `Registry.dat` is copied out of the package to `%ProgramData%\Microsoft\AppV\Client\VReg\<VersionGUID>.dat` on add, and staged when first launched into `HKLM\SOFTWARE\Microsoft\AppV\Client\Packages\<PkgGUID>\...\REGISTRY` (machine data) and `HKCU\SOFTWARE\Microsoft\AppV\Client\Packages\<PkgGUID>\Registry\User` (per-user data). The **virtual registry (VREG)** presents a single merged view in the order **COW → package → native** — a value shadowed in the copy-on-write layer hides the package and native copies.

### Copy-on-write

Writes from the virtual process do not touch the pristine package. They go to a per-user copy-on-write area, roamed (`%AppData%\Microsoft\AppV\Client\VFS`) or local (`%LocalAppData%\Microsoft\AppV\Client\VFS`). That is what lets a package be published to many users from one immutable store.

### Tokens

Paths captured at sequencing time are stored as tokens — `{AppVPackageRoot}`, `{ProgramFilesX64}`, `{AppData}` and similar — and expanded per machine at publish/launch. The token the sequencer chose depends on whether the file landed in the PVAD or the VFS.

## PVAD vs VFS

This is the one sequencing decision that most often decides whether a package behaves.

| | PVAD (primary virtual application directory) | VFS |
|---|---|---|
| Rule of thumb | The directory you tell the sequencer you are "installing to" | Anything the installer writes outside that directory |
| On-disk location | Package root (`{AppVPackageRoot}`) | `VFS\<mapped folder>` inside the package |
| Client handling | Simple redirection; fully isolated; keeps paths short | Overlaid on the real OS path by the file-system driver; up to three lookups (**COW → package → native**) |
| Registry token | `{AppVPackageRoot}` | e.g. `{ProgramFilesX64}` |
| Runtime cost | Cheaper — no overlay, shorter paths | More expensive; worse for large VFS payloads |
| Swap-ability | An application can often be moved between PVAD and VFS by editing the package's registry tokens rather than re-sequencing | — |

> [!warning] The PVAD is hidden by default since App-V 5.0 SP3
> The sequencer UI no longer offers the PVAD picker. It can be re-enabled with `Sequencer.exe -EnablePVADControl`, or by creating `HKLM\SOFTWARE\Microsoft\AppV\Sequencer\Compatibility\EnablePVADControl = 1` (DWORD). Without it the sequencer picks the package root itself, which is what most modern packages expect. Some legacy applications only behave when sequenced to their real install path — that is a troubleshooting lever, not a default.

## Isolated vs connected packages

- **Isolated (the default).** Each package gets its own virtual environment. Two packages cannot see each other's files, registry or environment — which is exactly why sequencing removes DLL-hell and COM/registry conflicts. It also means an app that depends on another *sequenced* app sees nothing.
- **Connected.** Packages listed together in a **connection group** are merged at runtime into a single virtual environment, so they *can* see each other: Office + an Excel plug-in, an application + a shared middleware runtime, two applications that must talk to each other. Package **order in the group decides precedence**: the first package in the connection-group XML wins collisions on registry values and file lookups, and identical folder paths are merged into one virtual directory. Details and operations in [[02_Publishing_Connection_Groups_and_Client|note 02]].

## Per-user vs per-machine (global) publishing

Where the *publishing policy* is written decides who sees the app's shortcuts and file associations:

| Scope | Catalog used | Visible to | Typical use |
|---|---|---|---|
| **Per-user** | *User catalog* — `%AppData%\Microsoft\AppV\Client\Catalog` | Only the published user | Standalone clients, individually-entitled apps |
| **Per-machine / global** | *Machine catalog* — `%ProgramData%\Microsoft\AppV\Client\Catalog` | Everyone who logs on to the host | Shared session hosts, where every user should see the same apps |

The two catalogs coexist; a package can be *added* (staged in the store) but only published for some scope, in which case there are no shortcuts for the other users. A user catalog needs to roam with the user (or be recreated at logon) for per-user entitlement to follow them between hosts.

## Dynamic configuration files

Post-sequencing overrides mean you rarely re-sequence to change behaviour. Two XML files are produced by the sequencer as a starting point:

| File | Scope | Can change |
|---|---|---|
| `UserConfig.xml` | One user / group | Enable or disable any extension the manifest defines; add shortcuts, FTAs, URL protocols, AppPaths, COM; user-context scripts; user sub-systems (app objects, environment variables, registry, services, fonts). |
| `DeploymentConfig.xml` | Whole machine (+ user defaults) | Everything above at machine scope; global extensions; machine registry; **product source URL**; machine-context scripts; child-process termination. |

Precedence when both are applied: **`UserConfig` > `DeploymentConfig` > `Manifest`**. Publish with `Publish-AppvClientPackage -DynamicUserConfigurationPath <file>`.

## What a "bubble" is on disk — end to end

```text
sequencing machine                          client / session host
─────────────────────                       ─────────────────────────────────────
C:\Program Files\MyApp      (PVAD)  ─┐
C:\Windows\System32\extra.dll (VFS) ─┤      %ProgramData%\App-V\<PkgGUID>\<VerGUID>\   ← package store (sparse)
HKLM\Software\MyApp          ───────┼─►    %ProgramData%\Microsoft\AppV\Client\Catalog\ ← machine catalog
HKCU\...\MyApp                       │      %AppData%\Microsoft\AppV\Client\Catalog\   ← user catalog
                                     │      %AppData%\Microsoft\AppV\Client\VFS\        ← COW (roaming)
      saved as .appv ────────────────┘      %LocalAppData%\Microsoft\AppV\Client\VFS\  ← COW (local)
                                             HKLM/HKCU \Software\Microsoft\AppV\...    ← staged VREG
```

When the application process asks for `C:\Program Files\MyApp\app.exe`, the driver answers from the package root; when it asks for a VFS path, the driver lays the package's copy over the real one. The process sees one consistent machine; the OS is unchanged.

> [!warning] "Bubble" is community slang
> Microsoft documentation consistently says *virtual environment*; "bubble" appears mainly in admin blogs and tooling. Use whichever your audience reads, but do not expect to find "bubble" in the product docs.
