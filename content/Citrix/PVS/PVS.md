---
tags: [citrix, pvs, provisioning, vdi, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - Citrix Tech Brief `Citrix Provisioning` (Tech Zone)
  - "`Provisioning Services product overview` (7-15)"
  - CTX227725
---

# Citrix Provisioning (PVS)

> Up: [[Citrix/Citrix|Citrix & VDI Hub]] · Companion path: [[Citrix/CCC/CCC|Citrix Cloud Connector (CCC)]]

Vendor-neutral theory for **Citrix Provisioning Services (PVS)**: streaming a **single shared virtual disk (vDisk)** over the network to hundreds of diskless target VMs in real time instead of cloning full virtual disks per VM.

---

## The 60-Second Mental Model

- **Build and patch one master VM** → capture its disk into **one vDisk (`.vhdx` + `.pvp`)** → switch the vDisk to **Standard (read-only) mode** → boot **hundreds of diskless worker VMs** from it simultaneously.
- A worker VM is an **empty shell** (CPU + RAM + NIC + a tiny **BDM** boot partition + a local write-cache disk). The OS, drivers, applications, and Windows patches all stream on demand over **UDP (`6910–6930`)** from the PVS server.
- Because the base `.vhdx` is strictly read-only in Standard mode, every write inside a worker session is redirected to a per-VM **Write Cache** (typically **RAM with Overflow to Local Hard Disk**). Rebooting a worker wipes its write cache and returns it to a 100% clean golden state in seconds.

```mermaid
flowchart LR
    subgraph PVS_Tier["PVS Server Tier (Site)"]
        STORE[("vDisk Store<br/>Base .vhdx + .avhdx versions<br/>+ .pvp properties")]
        STREAM["StreamProcess.exe<br/>UDP 6910–6930<br/>+ Server RAM Read Cache"]
        SOAP["SoapServer.exe<br/>TCP 54321–54323"]
        STORE --> STREAM
    end

    SQL[("PVS Farm SQL DB<br/>Sites · Stores · Collections<br/>Device MACs · vDisk Locators")] <--> SOAP

    subgraph Target_VM["Diskless Target Worker VM"]
        BDM["1. BDM Partition<br/>(Hardcoded Login Server + Drivers)"]
        NIC["2. PVS NIC Filter Driver (bnistack)<br/>+ Virtual SCSI Miniport (cvhdmp)"]
        WC["3. Local Write Cache<br/>(RAM Buffer -> Spills to vdiskdif.vhdx)"]
    end

    BDM -->|"Boot & Login (UDP 6910)"| STREAM
    STREAM -->|"Stream Read Blocks on Demand"| NIC
    NIC -->|"Redirect All OS/App Writes"| WC
```

Product constants (services, ports, cache modes, boot flows) live in this folder; keep environment-specific values (hostnames, IPs, stores, collections, port matrix) in your own implementation notes.

---

## Learning Path in This Folder

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[Citrix/PVS/01_Overview_Streaming_Architecture\|01 — Streaming architecture]] | 15 min | Explain streaming vs. full-disk cloning, `SoapServer` vs. `StreamProcess`, the Farm/Site/Store/Collection/Device hierarchy, server-side RAM caching, and the target driver stack |
| 2 | [[Citrix/PVS/02_vDisk_Modes_WriteCache_Versioning\|02 — vDisk modes, write cache & versioning]] | 20 min | Compare Private vs. Standard mode, pick the right Write Cache mode (and size RAM-with-Disk-Overflow properly), manage `.vhdx` → `.avhdx` version chains, and understand intra-site HA failover |
| 3 | [[Citrix/PVS/03_Target_Boot_PXE_BDM\|03 — Target boot: PXE vs. BDM]] | 20 min | Trace the 5-step target boot sequence, compare PXE vs. BDM ISO vs. BDM HD partition, and know when a BDM partition must be reburned |
| 4 | [[Citrix/PVS/04_Imaging_Wizard_Concepts\|04 — Imaging Wizard concepts]] | 15 min | Trace the 3-phase VSS block capture flow, handle UEFI partition rules, `diskpart automount`, FQDN Kerberos requirements, and avoid common capture failures |
| 5 | [[Citrix/PVS/05_LTSR_CU_Upgrade_Concepts\|05 — LTSR / CU upgrade concepts]] | 20 min | Compare 2203 CU7 vs. 2402 CU4 vs. 2507 CU1, plan PVS farm/target upgrade order, and handle file-licensing EOL → [[Citrix/LAS\|LAS]] |

## Related Learning Paths

- [[Citrix/CCC/CCC|CCC — Cloud Connector communications and PVS context]]
- [[Citrix/LAS|LAS — Citrix License Server checkouts at PVS target boot]]
