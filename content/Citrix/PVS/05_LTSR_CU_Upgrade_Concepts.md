---
tags:
  - citrix
  - pvs
  - learning
created: 2026-10-13
updated: 2026-12-17
source:
  - CVAD 2203 CU7 / 2402 CU4 Upgrade Paths
  - CVAD 2507 Upgrade a deployment, What's New, System Requirements
  - PVS 2402 LTSR Upgrade + System Requirements
  - https://docs.citrix.com/en-us/provisioning/2402-ltsr/whats-new/cumulative-update-2.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/2511/install-configure/install-core-components/install-web-studio.html
  - https://docs.citrix.com/en-us/provisioning/2402-ltsr/upgrade.html
  - "PVS 2507.1 LTSR `Upgrade servers in farm: Servers`"
---

# 05 — LTSR/CU upgrade concepts

> Up: [[Citrix/PVS/PVS|Citrix Provisioning index]]

## LTSR, CU, and why upgrade

- **LTSR (Long Term Service Release):** Citrix branch with multi-year lifecycle and cumulative updates only — the stable target for production farms.
- **CU (Cumulative Update):** fix rollup on an LTSR (e.g. CU7 = 7th rollup since 2203). Upgrades here are CU-to-LTSR jumps, not fresh installs: binaries and DB schema are upgraded **in place**.
- **Why jump LTSRs:** an LTSR at end of active support gets critical fixes only; EOL events (e.g. file-based licensing EOL 15 Apr 2026) can force a migration anyway; a new LTSR extends the support horizon and adds platform support (e.g. Server 2025) and security features (Secure HDX, TLS 1.3).

## Comparison: 2203 CU7 vs 2402 CU4 vs 2507 CU1

Origin 2203 LTSR CU7 (28 Aug 2025). Middle option 2402 LTSR CU4 (08 May 2026). Target 2507 LTSR CU1 (Dec 2025).

| Category                         | 2203 LTSR CU7 (origin)                      | 2402 LTSR CU4                                | 2507 LTSR CU1 (target)                              |
| -------------------------------- | ------------------------------------------- | -------------------------------------------- | --------------------------------------------------- |
| Support cycle                    | End of active support – critical fixes only | Active LTSR, support to ~2029                | Active LTSR, support to ~2030                       |
| Licensing (LAS)                  | Compatible since CU7                        | ✅ Native                                     | ✅ Native                                            |
| File-based licensing             | ⚠️ EOL since 15 Apr 2026                    | ❌ Not supported – LAS required               | ❌ Not supported – LAS required                      |
| Delivery Controller OS           | Server 2019/2022                            | Server 2019/2022                             | Server 2019/2022/2025                               |
| VDA Windows OS                   | Win 10/11, Server 2016/2019/2022            | Win 10/11, Server 2016/2019/2022             | Win 10/11, Server 2016/2019/2022/2025               |
| VDA Linux                        | RHEL 8.x, Ubuntu 20.04/22.04                | RHEL 8.x/9.x, Ubuntu 20.04/22.04             | RHEL 9.6, Rocky 9.6, Ubuntu 24.04, Debian 12        |
| HDX video codecs                 | H.264, H.265 (basic)                        | H.264, H.265, AV1 (full)                     | H.264, H.265, AV1 with improved auto-fallback       |
| HDX Direct timeout               | Not configurable (60 s limit)               | ✅ Configurable for multi-session hosts (CU4) | ✅ Configurable                                      |
| HDX server performance           | Baseline                                    | Incremental improvement                      | 7% less CPU, 17% less memory vs 2203                |
| Microsoft Teams                  | Teams 1.0 (classic optimization)            | Teams 1.0 + partial Teams 2.0 compat         | ✅ Full Teams 2.0 with improved media offloading     |
| UberAgent                        | ❌ Not included (external install)           | ❌ Not included                               | ✅ Built into the VDA by default                     |
| Device Trust / Zero Trust        | ❌ N/A                                       | ❌ N/A                                        | ✅ Native device-level access control                |
| Secure HDX (E2EE)                | ❌ N/A                                       | ✅ Available (app-level E2EE)                 | ✅ Available                                         |
| TLS 1.3                          | ❌ Not supported                             | ✅ Supported                                  | ✅ Supported                                         |
| FIDO2 / passwordless             | ❌ N/A                                       | Basic support                                | ✅ Improved FIDO2 auth support                       |
| Web Studio (on-prem)             | Limited functionality                       | ✅ Near-full MMC parity                       | ✅ Full classic-Studio parity                        |
| Citrix Studio (MMC)              | ✅ Available and supported                   | ✅ Available and supported                    | ✅ Available and supported (removed starting with 2511) |
| Autoscale on-prem                | ❌ N/A                                       | ✅ Available                                  | ✅ Available                                         |
| Session Recording                | Basic                                       | Improved: content search support             | Improved: advanced session-content search           |
| Director                         | Basic metrics                               | Extended metrics                             | New density metrics + integrated UberAgent          |
| MCS – Server 2025                | ❌ Not supported                             | ❌ Not supported                              | ✅ Supported                                         |
| MCS – Azure Trusted Launch       | ❌ Not supported                             | ✅ Supported                                  | ✅ Supported                                         |
| MCS – VMware Machine Profiles    | ❌ Not supported                             | ✅ Supported                                  | ✅ Supported                                         |
| MCS – Azure SQL Managed Instance | ❌ Not supported                             | ✅ Supported                                  | ✅ Supported                                         |
| StoreFront version               | 2203 CU7 (requires .NET 8)                  | 2402 CU4                                     | 2507 CU1                                            |
| Profile Management               | Compatible 2203 version                     | 2402 CU4                                     | 2507 CU1, improved cloud sync                       |
| WEM                              | Compatible 2203 version                     | Compatible up to WEM 2507.1.110.1            | Latest compatible version                           |
| Telemetry                        | Optional                                    | Extended – mandatory licenses                | Extended – reports whether farm joined Citrix Cloud |
| Compatible PVS                   | PVS 2203 LTSR CU7.1                         | PVS 2402 LTSR CU4                            | PVS 2507.1 LTSR CU1                                 |
| PVS – Linux target               | ❌ N/A                                       | ❌ N/A                                        | ✅ RHEL 9.6 and Rocky 9.6                            |
| PVS – SCVMM 2025                 | ❌ Not supported                             | ✅ Supported (since PVS 2402)                 | ✅ Supported                                         |
| PVS – Server 2025 / Server Core 2025 | ❌ Not supported                             | ✅ Supported from 2402 LTSR CU2+ (PVS server, target device, console) | ✅ Supported                                         |
| PVS – Azure / GCP                | Basic support                               | ✅ Extended (native Azure + GCP)              | ✅ Extended                                          |
| In-place upgrade path            | — (origin)                                  | ✅ Direct from 2203 CU7                       | ✅ Direct from 2203 CU7 or 2402 CUx                  |
| Fixes in latest CU               | CU7: cumulative fixes since 2022            | CU4: 30+ fixes since initial release         | CU1: 5+ fixes since initial release                 |

## Critical constraints

- **Licensing migration may be mandatory first:** with file-based licensing EOL, move to License Administration Server (LAS) on-prem or Citrix Cloud Licensing before any upgrade.
- **Component order is environment-specific:** the sequence below is a planning example for this combined CVAD/PVS refresh, not a universal Citrix mandate. Confirm the current upgrade guide for every source/target version, licensing, database schema, PVS/VDA compatibility, and HA design before changing the order.
- **MMC Studio is removed starting with 2511, not 2507:** Citrix Studio (MMC) remains available in 2507 LTSR; plan the move to Web Studio for 2511 and later.
- **PVS console/server compatibility must be checked for the exact versions:** do not assume a new console can manage an old farm mid-upgrade; follow the compatibility and upgrade guidance for the versions in play.
- **Server 2025 support depends on component and CU:** PVS 2402 LTSR CU2 and later support Windows Server 2025 and Server Core 2025 for the PVS server, target device, and console. This does not mean every CVAD component on 2402 supports Server 2025; verify each component's system requirements.
- **The recorded stepping-stone is empirical evidence, not a general rule:** in one real migration, upgrading from 2203 **CU2** straight to 2507 CU1 failed (DB schema not updated, version variance too high), while staging via 2203 **CU7** first, then 2507 CU1, worked. Citrix does document specific mandatory stepping-stones (for example, PVS 1912 CU5 → CU6 before a later version), so check the exact source-version guidance rather than treating “always latest CU first” as universal.

## Lifecycle placement

The diagram records **one example order**, not a product-wide rule:

```text
LAS migration → Controller/SF/Director/VDA upgrades → PVS farm upgrade
  → master vDisk target-device upgrade → promote/replicate → workers reboot onto new stack
```

In this example plan PVS goes last among the infrastructure components, and the master vDisk's Target Device software is upgraded after the PVS servers. Citrix's PVS 2402 LTSR upgrade guide describes the farm-level order as **console → first PVS server (which upgrades the database) → remaining PVS servers → vDisks**; within a CVAD vDisk upgrade, it says to upgrade the **master target-device software before the VDA**. Other environments can require a different interleaving, so validate dependencies and rollback points before executing the sequence.

## Licensing: file-based vs License Server (LAS)

> Deep dive (components, wire messages, user-to-desktop flow, configuration): [[Citrix/LAS|Citrix License Server (LAS)]].

Citrix components (PVS included) must hold a valid Citrix license to serve targets. There are two models:

- **File-based (legacy, EOL 15 Apr 2026):** a `.lic` file copied onto each product server. No checkout traffic — but dead end: new LTSRs refuse it, so every farm must migrate.
- **License Server / LAS (current):** a server running the **Citrix Licensing** role. Products point at it (`hostname:port`) and **check out** a license per target/use. One license server can serve the whole farm (PVS, Delivery Controllers, etc.).

Pieces on the license server:

| Piece | Port | Role |
|---|---|---|
| License Server Manager | `27000/TCP` | Entry point products connect to |
| `CITRIX` vendor daemon | `7279/TCP` | Actually grants/denies checkouts |
| Licensing Manager (web UI) | `8082/TCP` | Dashboard: installed licenses, active checkouts, usage history |
| Telemetry / cloud upload | `443/TCP` | License telemetry (mandatory in newer LTSRs) |

How PVS consumes it: the farm stores **license server hostname + port** (Console → Farm Properties → Licensing tab, set by the Config Wizard). Every target boot asks the farm for a vDisk **and** triggers a license checkout; if the license server is unreachable or out of licenses, targets fail to boot once grace is exhausted. Note this is separate from the **Windows activation** choice (KMS/MAK/AD) in the Imaging Wizard — that activates the guest OS, not the Citrix streaming rights. See [[Citrix/PVS/04_Imaging_Wizard_Concepts|04]].

Generic checks:

1. Farm Properties → Licensing tab shows the license server hostname + port — empty/wrong = not applied.
2. From a PVS server: license-server port reachable (`27000/TCP`).
3. `https://<license-server>:8082` dashboard shows checkouts for PVS targets.
4. On the license server: `lmstat -a` shows the `CITRIX` daemon up and issued licenses.
5. On the PVS server: Event Viewer → Citrix Provisioning logs report checkout failures explicitly.
