---
tags: [windows, app-v, application-virtualization, learning, vdi]
created: 2026-10-14
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-for-windows
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-support-policy
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-supported-configurations
  - https://learn.microsoft.com/en-us/lifecycle/announcements/mdop-extended
---

# App-V

> Up: [[Microsoft/Microsoft|Microsoft & Cloud index]]

Microsoft Application Virtualization (**App-V**) is Microsoft's application-virtualisation layer. An application is captured once — *sequenced* — into a self-contained package, and the App-V client then presents that package to a Windows session as a running, installed-looking application. Nothing about the application is installed into the image in the usual way, so two versions of the same product (or two products with clashing DLLs/registry) can coexist.

App-V is **one layer inside a session**. It is not an imaging, profile or brokering technology.

| Layer | Usually handled by | App-V's role |
|---|---|---|
| OS / image | golden image, PVS vDisk, MCS | none — App-V packages are not baked into the image |
| Profile / user data | FSLogix containers, UPD/UPM | none |
| **Application delivery** | **App-V packages** | **this is App-V** |
| Brokering / publishing | Citrix StoreFront + Delivery Controller, AVD, RDS | none — App-V only supplies the binaries |

The useful one-liner: *imaging answers "what OS?", profiles answer "whose settings?", App-V answers "which app binary does this user run?"* — and App-V answers it per package, not per image.

## The three delivery forms

| Form | Components | Where the entitlement lives | Typical use |
|---|---|---|---|
| **Standalone** | Sequencer + in-box client only | GPO / ConfigMgr / script delivers the `.appv` (or its `.msi` wrapper) | Small estates, or any estate already using ConfigMgr/Intune |
| **On a session host** (RDS / Citrix / AVD) | Sequencer + client on the multi-session host | published per-machine ("global") or per-user on the host | Non-persistent VDI/session hosts — the common case |
| **Full infrastructure** | Management + Publishing (+ optional Streaming) server + SQL DB | AD groups on the server; automatic publishing refresh | Large, centrally-managed estates; **server components are the part Microsoft is retiring** (see [[03_Lifecycle_and_Support_Policy\|note 03]]) |

Only the third form needs the App-V *servers*; the first two need only the client and a way to place the package on the machine. This is why App-V remains usable in a session-host environment even where the server components are being wound down.

## Packaging = sequencing

"Packaging" an App-V app means **sequencing** it: a clean machine runs a monitoring session while the normal installer runs, and the sequencer records the files, registry keys, services, COM registration and shortcuts that the installer produced. The output is the package (`.appv`). See [[01_Overview_and_Sequencing|note 01]].

- The **Sequencer** ships in the Windows Assessment and Deployment Kit (Windows ADK).
- The recording is an *install snapshot*, not a sandbox — a dirty sequencer machine leaks unrelated state into the package.
- Once packaged, behaviour is tuned after the fact with **dynamic configuration** XML files instead of re-sequencing.

## Where the client lives

| Component | Comes from | Notes |
|---|---|---|
| **App-V desktop client** | In-box since Windows 10 version 1607, on **Enterprise and Education** editions (and Windows 11 Enterprise/Education) | Must be *enabled* (GPO **System/App-V → Enable App-V Client**, or `Enable-Appv`). No longer part of MDOP. |
| **App-V RDS client** | In-box on **Windows Server 2016 Standard/Datacenter** and later | Multi-session hosts |
| **Sequencer** | Windows ADK | Authoring machine only |
| **Management / Publishing / Reporting (+ Streaming) server** | MDOP / App-V server installer | The deprecated/departing part |

## Lifecycle status (dated — this moved during 2026)

- The **client and sequencer are no longer deprecated**: Microsoft's current support-policy page (updated **2026-10-05**) says they "follow the lifecycle of their corresponding Windows version".
- The **App-V server** "remains in fixed extended support through **October 9, 2029**" on the same page. This supersedes the older FAQ answer ("server components still deprecated, support ends April 2026").
- **MDOP as a suite** (which bundled App-V 5.0/5.1) ends extended support on **April 14, 2026**.
- Microsoft's answer to *"Should I migrate away from App-V?"* is now **Yes** — migrate toward MSIX/Intune, or App-V app attach / MSIX app attach on Azure Virtual Desktop.

> [!warning] Support wording is version-dependent and moved within 2026
> Support statements changed during 2026. For the current, precise wording — and the difference between *MDOP*, *App-V server* and the *in-box client* — see [[03_Lifecycle_and_Support_Policy|note 03]], which records both readings with dates.

## Notes in this folder

- [[01_Overview_and_Sequencing|01 — Overview & sequencing]] — what sequencing produces, the package contents, the virtual environment ("bubble"), VFS vs PVAD, isolated vs connected packages, dynamic configuration.
- [[02_Publishing_Connection_Groups_and_Client|02 — Publishing, connection groups & client]] — how packages reach a user, connection groups, per-machine vs per-user publishing, the client service and cache.
- [[03_Lifecycle_and_Support_Policy|03 — Lifecycle & support policy]] — what ships where, fixed extended support, the end-of-support dates, and why organisations migrate away.

## Mental model

```text
Sequencer (build once)                    Client / session host (run many)
  monitor an install  ──►  .appv  ─────►  mount into a virtual environment
  (files + registry)                      (virtual files + virtual registry + COW)
        │                                          │
        └── connection group ─────────────────────► merge several packages
            (optional)                              into one environment
```

Two questions, two answers: **what is in the package?** (sequencing) and **how does it reach the user?** (publishing).
