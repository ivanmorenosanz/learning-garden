---
tags: [citrix, pvs, write-cache, vhd, versioning, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - "`Provisioning Services product overview` (7-15)"
  - "CTX125740, CTX119469, CTX227725"
---

# 02 — vDisk Modes, Write Cache, and Versioning

> Up: [[Citrix/PVS/PVS|Citrix Provisioning index]] · Previous: [[Citrix/PVS/01_Overview_Streaming_Architecture|01 — Streaming architecture]] · Next: [[Citrix/PVS/03_Target_Boot_PXE_BDM|03 — Target boot: PXE vs. BDM]]

## 1. Files That Make Up a vDisk

A PVS vDisk in a Store folder consists of two or three file types that **must always be copied/replicated together**:
1. **`<name>.vhdx`** — The base virtual disk image file containing the captured master OS.
2. **`<name>.pvp`** — Small XML/binary properties file storing the vDisk's mode (Private vs. Standard), write-cache type, RAM cache size, licensing mode, and AD password management settings.
3. **`<name>.1.avhdx`, `<name>.2.avhdx`, ...** *(when using PVS Versioning)* — Differencing disks chained on top of `.vhdx`, plus a **`<name>.lok`** manifest tracking the version chain.

---

## 2. Private Image Mode vs. Standard Image Mode

| Property | **Private Image Mode** | **Standard Image Mode** |
|---|---|---|
| **Access mode** | **Read / Write** directly into the `.vhdx` file on the PVS store | **Read-Only** base `.vhdx` + per-target **Write Cache** |
| **How many targets can boot it at once?** | **Strictly 1 target device** | **Hundreds / thousands of target devices simultaneously** |
| **Persistence across reboots** | **Persistent** — every file/registry write stays in the vDisk permanently | **Non-persistent** — write cache is wiped clean on every reboot |
| **Supports HA failover across PVS servers?** | **No** (single server holds exclusive write lock) | **Yes** (any PVS server in the site with a replicated copy can serve blocks) |
| **When it is used** | Initial capture result from the Imaging Wizard ([[Citrix/PVS/04_Imaging_Wizard_Concepts\|04]]), or monolithic non-versioned image updates | **Production worker fleets** (Citrix VDAs) |

---

## 3. The 5 Write Cache Modes (Standard Mode)

Because a Standard-mode vDisk is read-only, the PVS target driver (`cfsdep2.sys`) intercepts every write I/O inside the worker VM and redirects it to the configured **Write Cache destination**:

```mermaid
flowchart LR
    OS["Windows OS & Apps on Worker VM"] -->|"Read Block"| CHK{"Was block modified<br/>in this session?"}
    CHK -->|"Yes"| WC["Read from Local Write Cache"]
    CHK -->|"No"| NET["Pull from PVS Server over UDP<br/>(Served from PVS Server RAM Cache)"]

    OS -->|"Write Block"| RAM["1. Target Non-Paged Pool RAM Buffer<br/>(e.g. 4096 MB — Fastest!)"]
    RAM -->|"When RAM buffer fills:<br/>Spill Least-Recently-Used blocks"| DISK["2. Target Local Disk Overflow<br/>(D:\\vdiskdif.vhdx)"]
```

| Write Cache Mode | Where Writes Go | Performance & Risk Profile | When to Use |
|---|---|---|---|
| **1. Cache in Device RAM with Overflow to Hard Disk (Citrix Standard Best Practice)** | Writes hit a bounded **Non-Paged Pool RAM buffer** on the worker VM first (ultra-low latency, zero disk IOPS); as the buffer fills, the oldest/least-used blocks spill automatically to `vdiskdif.vhdx` on the worker's attached local cache disk (`D:\`). | **Fastest session performance** + protects the VM from crashing if a runaway log/Windows update fills the RAM buffer (spills safely to disk instead of BSOD!). | **Default for almost all production VDI / Server OS worker fleets.** |
| **2. Cache on Device Hard Drive** | All writes go directly to a hidden file on the target's local virtual disk (NTFS formatted). | Good capacity (limited only by local disk size), but every temp write generates hypervisor storage IOPS. | Legacy setups or RAM-constrained VMs. |
| **3. Cache in Device RAM** | All writes stay strictly in target RAM (no disk overflow). | Very fast, **but dangerous**: if the RAM cache reaches 100%, the target VM **blue-screens (BSOD)** immediately! | Avoid in production; always use *RAM with Overflow to Hard Disk* instead. |
| **4. Cache on Server** | All target writes travel back over the network to the PVS server's disk. | Heavy network traffic + heavy write IOPS on the PVS server; wipes on reboot. | Emergency/lab fallback when workers have no local cache disk attached. |
| **5. Cache on Server, Persistent** | Writes go to per-device files on the PVS server and survive reboots. | Experimental/legacy; breaks the clean non-persistent golden image model. | Almost never recommended. |

### Sizing Rules for *Cache in Device RAM with Overflow to Hard Disk*
- **RAM Buffer Size (in `.pvp`):** Typically **`2048 MB` to `4096 MB`** for single-session desktop OS, or **`4096 MB` to `8192 MB`+** for multi-session Windows Server RDSH hosts (ensure the VM has enough total RAM so the non-paged pool buffer doesn't starve user applications).
- **Local Overflow Disk (`D:\`):** Format as **NTFS with `4 KB` allocation unit size** (matching PVS block tracking) and place the **Windows Pagefile (`pagefile.sys`)** on this local disk alongside `vdiskdif.vhdx` (typically 20–40 GB total disk).

---

## 4. Updating a Production vDisk: PVS Versioning Lifecycle

In production, you never switch a live Standard vDisk back to Private mode (which would require shutting down every worker). Instead, you use **PVS Versioning** (differencing disks `.avhdx`) or a full automated clone pipeline:

```mermaid
flowchart LR
    V0["Base .vhdx<br/>(Production — Read-Only)<br/>Workers streaming"] -->|"Create New Version"| V1M["Version 1 (.1.avhdx)<br/>State: Maintenance (R/W)<br/>Boot 1 Maint VM -> Patch & Seal -> Shutdown"]
    V1M -->|"Promote to Test"| V1T["Version 1 (.1.avhdx)<br/>State: Test (Read-Only)<br/>Boot Test Devices to validate"]
    V1T -->|"Promote to Production"| V1P["Version 1 (.1.avhdx)<br/>State: Production (Read-Only)<br/>Reboot Prod Workers onto v1;<br/>Base v0 stays as instant rollback!"]
```

1. **Create Version (`Maintenance` state, Read/Write):** Creates `<name>.N.avhdx`. Only a target device marked as `Type = Maintenance` (or `Maintenance` + `Boot from vDisk`) sees and boots this R/W version; all production workers continue streaming the existing Production version undisturbed.
2. **Patch & Seal on the Maintenance VM:** Boot the Maintenance VM, install patches/apps, run optimization/sealing scripts (e.g. `Optimize-Volume C`, clear Splunk GUID, MDE prep), and **shut down the Maintenance VM cleanly** (a version cannot be promoted while a Maintenance device still has it mounted!).
3. **Promote to `Test` (Read-Only):** Target devices marked `Type = Test` boot the new version to verify VDA registration and app launches.
4. **Promote to `Production` (Read-Only):** Either immediately or at a scheduled timestamp. Production workers pick up the new version on their next reboot. If a bug is discovered, simply **Revert** the promotion and reboot workers back onto the previous version!
5. **Merging Versions (Keeping Chains Short):** Every `.avhdx` in a chain adds a block-lookup hop. Once a chain reaches **5–8 versions**, perform a **Merge** (*Merged Base* creates a fresh consolidated `.vhdx` + `.1.avhdx`) so read latency stays minimal.

---

## 5. High Availability (HA) & vDisk Replication Across a Site

How PVS achieves zero-downtime streaming when a PVS server goes offline:
1. **Store Replication:** Every `.vhdx`, `.avhdx`, and `.pvp` in a Production version must be replicated with identical timestamps/versions across the local Store folders of all PVS servers in the Site (check *Replication Status* in the PVS Console — a missing or out-of-sync `.avhdx` removes that server from the failover pool for that vDisk!).
2. **Load Balancing:** In vDisk *Load Balancing* settings, enable *Use the load balancing algorithm* (**Best Effort** / **Least Busy** across servers in the site, optionally with subnet affinity).
3. **Transparent Mid-Session Failover:** If `PVS01` reboots or `StreamProcess.exe` stops while 50 workers are streaming from it, the target's `bnistack` driver detects the UDP timeout, transparently switches its streaming session to `PVS02` in the same site, and continues reading blocks from the identical read-only `.vhdx` without crashing the user's Windows session!

---

Next: [[Citrix/PVS/03_Target_Boot_PXE_BDM|03 — Target boot: PXE vs. BDM]]
