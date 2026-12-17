---
tags: [nutanix, learning, dr, business-continuity, backup, replication]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 9 "Understanding BC and DR"
---

# Chapter 08 — Understanding BC and DR

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/07_VM_Performance|07 — VM Performance]] · Next: [[Nutanix/AAPM/09_Implementing_DR|09 — Implementing DR]]

**In this chapter** we stop tuning single workloads and ask what happens when a whole site — or the company's data — is suddenly gone. [[Nutanix/ECA/06_Data_Protection_and_DR|ECA 06 — Data Protection & DR]] built the vocabulary: RPO/RTO, protection domains, the replication ladder. This module goes underneath and around it — the business-continuity portfolio, multi-datacenter design and networking, snapshot/clone mechanics, web-scale replication, self-service restore, third-party backup integration — and closes with a best-practice consolidation that is practically an exam objective on its own.

---

## 8.1 Disasters and the four numbers that govern recovery

**Disaster Recovery (DR)** is a first-line insurance strategy against a natural or man-made catastrophe; a **disaster recovery plan (DRP)** ensures the business quickly resumes operations — or maintains mission-critical functions during and after a disaster — through planning, testing, and typically a **separate physical site**. A disaster is *anything that puts operations at risk*: cyberattack, data breach, equipment failure, natural disaster, even rats chewing cables; also data loss, human error, malware, network blips, hardware/software failure, weather, flooding, vandalism. The backdrop: businesses modernized IT but under-invested in protection — a **widening gap** between protection delivered and needed (2018 U.S. climate disasters ≈ **$91B**; outages from failure, cybercrime, human error rising). The goal of any DR plan: the business knows, customers never notice.

[[Nutanix/ECA/06_Data_Protection_and_DR|ECA 06]] built the vocabulary around RPO/RTO; the advanced course completes it to four numbers:

| Term | What it measures |
|---|---|
| **RPO** (Recovery Point Objective) | Maximum acceptable **data loss**, measured in time |
| **RTO** (Recovery Time Objective) | Maximum tolerable time to bring a critical system **back online** |
| **WRT** (Work Recovery Time) | Maximum tolerable time to **verify system and/or data integrity** |
| **MTD** (Maximum Tolerable Downtime) | Total time a business process can be **disrupted** without unacceptable consequences |

> [!important] RPO looks backward, RTO looks forward
> **RPO** = data loss; **RTO** = time back online. **WRT** = the verification window after recovery; **MTD** = the business ceiling RTO + WRT must fit under.

## 8.2 Why protection got harder — and where it's heading

Four challenges squeeze RPO/RTO: **data growth and spread** (SAN, NAS, object, multiple clouds; NoSQL — MongoDB, Cassandra — and Hadoop too); **higher protection demand** (rising SLAs); **faster backups** (the window has effectively **shrunk to zero**); **hybrid cloud adoption** (cloud as backup/DR target; **BaaS**/**DRaaS**). Compounding: **complexity** (per-workload solutions, appliances, media), **cost**, **proliferating copies** (backup, archive, DR, analytics, dev/test), **compliance** (GDPR, governance). Three trends respond: **application-centric protection** (adds silos), **automation** (less overhead, faster recovery, no operator error), **copy data management**.

## 8.3 The Nutanix business continuity portfolio

Nutanix software = **Acropolis** (distributed data plane: storage + virtualization services; apps move across hypervisors/clouds) + **Prism** (distributed management plane replacing separate management for servers, storage, virtualization, protection, DR). Data services replace dedicated hardware: **Files** (scale-out SMB/NFS, replaces NAS), **Volumes** (native block, replaces SAN), **Objects** (S3, **WORM** immutability, TB→PB, backup/archive target).

Protection is distributed across the cluster — **no dedicated appliances** — and the platform provides: self-healing resiliency; integrated **cross-hypervisor replication** with centralized policies; **one-click protection** + **Nutanix Mine** secondary storage; a third-party ecosystem via APIs; **NearSync (RPO ≤ 1 minute)**, **Metro Availability (RPO 0, metropolitan distances)**; DRaaS via **Nutanix Disaster Recovery**. Converged protection is **application-centric** (group app VMs, protect as a set), **multi-/cross-hypervisor** (ESXi, Hyper-V, AHV included with purchase; AHV↔ESXi replication optimizes costs), **Prism-managed**, **policy-based**, **fully REST-scriptable** (every UI action), **copy-efficient** (data reduction; instant clones for dev/test). IDC: unplanned downtime **−85%**, management overhead **−58%**. Two recurring plays: **single-stream backup + DR** — one remote stream provides both (recover *to* primary, or fail over *to* remote) — and **flexible cloning** — writable clones in seconds, incremental space, a full environment per developer/tester.

## 8.4 Customizing a DR program — the four essentials

1. **Start with the big picture** — prioritize apps (HR ranks below e-commerce); ask what it costs if systems and data vanish irrecoverably; DR belongs in the business plan — HCI's cheap dev/test/backup environments enable DR tiers by priority.
2. **Create tiers of DR** — one platform, not five DR apps; per-app failover (real-time vs minutes/hours/days); targets: public cloud, an owned DC in another geography, or **DRaaS** (third party runs all BCDR aspects).
3. **Get granular at the policy level** — protection policies group VM categories (app + backend DB in one policy); max spend only on business-critical apps — one customer: **24-to-1 RPO improvement**, **2-to-1 RTO boost**, optimized TCO.
4. **Be ready for anything** — cyberattacks and human error included: ransomware ≈ **$20B worldwide in 2021**; **Gartner**: downtime averages **$300,000/hour**.

> [!example] Penn National Insurance — 3-tier to hybrid cloud
> Pre-2019: VDI on a costly-to-scale 3-tier system. By 2021: hybrid cloud delivering virtual desktops to **850 employees + 100 international developers**, using **Nutanix Cloud Clusters (NC2)** to move apps/data from private cloud to **AWS** — VDI simplified, BCDR re-architected.

## 8.5 Multi-datacenter design — patterns and topologies

Choosing the BC/DR solution is a make-or-break architect decision; the filter is simple:

> [!important] Which protection do I use?
> 1. If the application has **native protection** — Exchange DAG, MS SQL AlwaysOn, Oracle RAC — **leverage it**.
> 2. If not, use **Nutanix built-in protection mechanisms**.

![[09_Nutanix_Hybrid_Cloud_Reference_Architecture_image59.png]]
*The DR decision tree: start from native app protection, then let requirements pick the technology.*

Two patterns dominate multi-location resiliency. **Active-Active**: two or more datacenters actively serve; the app must stay fully capable with one AZ down (component split and fault/partition tolerance belong to the app architecture); constraint **≤ 5 ms RTT**; one AZ lost → throughput drops *proportional to the resources lost* — degraded, not down.

![[09_Nutanix_Hybrid_Cloud_Reference_Architecture_image57.png]]
*Active-Active: both AZs serve; losing one degrades capacity proportionally.*

**Active-Passive**: one datacenter serves, a second stands by — **warm standby** (resources configured and ready, not serving) vs true passive (data replicated, compute not waiting); **hybrid models** mix them per business unit. Either pattern can add **multi-site DR**: an **N+1 site** providing DR capacity — geo-far within the region or in another region entirely (isolation from hurricanes, floods, tier-1 ISP issues) at the price of latency.

[[Nutanix/ECA/06_Data_Protection_and_DR|ECA 06]] sketched the four replication topologies; the advanced point is the rule behind them — **AZ placement (same region vs cross-region) defines the achievable RPO**. **1-to-1**: two AZs; same region → **RPO 0** (requirement **≤ 5 ms RTT**). **1-to-Many**: one source → multiple targets, multiple protection levels; placement sets the *minimum* RPO. **Many-to-1**: multiple **ROBO** sites → one **DR hub** in a regional/GEO datacenter, each ROBO its own AZ. **Many-to-Many**: apps concurrent in several locations, **zero data loss, zero-to-minimal downtime**, sync + async + NearSync schedules per workload.

## 8.6 DR networking — the backbone that decides your real RPO

The network carries all replicated data; every component from source to destination physical layer matters, especially the **site-to-site links**. **Bandwidth**: enough to move everything changed during the RPO window *within* the interval, plus workload and app-level replication; latency-sensitive apps may need WAN QoS or dedicated links. Latency usually picks the technology:

| Replication | Latency requirement |
|---|---|
| **Asynchronous** | **No minimum** (bandwidth must be met) — great for long distances, e.g. between regions |
| **NearSync** | **No fixed minimum** either; bandwidth must be met |
| **Metro Availability** | Sites **< 5 ms RTT** (**2.5 ms one-way**), close together but separate AZs; each site within **≤ 200 ms** of the optional **witness** for reliable message exchange during failures |

> [!warning] Metro latency is a tax, not just a gate
> Every bit of latency between MA sites also **affects storage write latency for running workloads** — pick sites as close together as physical resilience allows.

**Separating DR traffic**: *not recommended* (complexity); if required — **CVM network segmentation** (extra vNIC on CVM + hypervisor; user/replication/DR traffic on separate VLANs/interfaces) or **manual/policy-based routing** (addresses, even TCP ports); e.g. a low-latency app link + a cheaper high-bandwidth replication link, or a whole WAN link dedicated to MA storage traffic. **Redundancy**, hop by hop: hosts on **≥ 2 ToR switches**; **≥ 2 spines**, all leafs on all spines; **≥ 2 border leafs** on all spines + **≥ 2 routers**; HA DC routing tiers; redundant WAN routers. **Witness**: **separate site** from either protected site (independent view; useless if it dies during a site failure), via a **path separate from the inter-site path** (each site ≥ 2 routing paths), at **≤ 200 ms**. **Workload networking**: keep existing IPs (network extends them) or re-IP at the backup site — consider stretched networking, load balancing, NAT.

## 8.7 The replication ladder — the engineering under each rung

[[Nutanix/ECA/06_Data_Protection_and_DR|ECA 06]]'s ladder picks the technology (0 → Metro/sync; 1–15 min → NearSync; ≥ 60 min → Async; nothing between 15 and 59); this module explains how each rung is built. **Local snapshots are the first protection level** — vDisk or entire VM, **redirect-on-write** (pointers update only as data changes): near-zero overhead, no capacity cost until data changes, instantiated in **seconds** (short RTO); **application-consistent** (guest quiescence) or **crash-consistent**. Retain the **minimum snapshot count that meets the RPO** — each costs metadata; deep chains load CVM background maintenance. Snapshots replicate to **one or more remote clusters, each with its own retention** (e.g. 3 daily on all-flash, 14 on remote hybrid); **full snapshots** serve **async** (RPO **≥ 60 min**), **lightweight snapshots (LWS)** serve **NearSync** (**15 min – 1 min**; markers cut metadata overhead and chain I/O).

> [!example] Schedule math — make the RPO real
> The interval must be **shorter than the RPO — ideally ≥ 2× as fast, transmission included**. Course example: RPO 4 h; snapshots every 4 h from 12 AM with remote retention; changes replicate in ~30 min. An outage at **4:20 AM** survives — barely.

**Synchronous transfer** = **RPO 0**, also via protection domains: **same-named container** on source and destination; clusters within **5 ms RTT**; **automatic periodic snapshots by default** (references cut resync recovery time after e.g. a WAN outage). Under **Metro Availability** (ECA 06 covered the stretched container and witness), the additions: **each PD maps to one container** (multiple PDs, **bidirectional** included); containers play **active/standby** roles. Need RPO 0 without Metro's **spanned L2 across datacenters**? Plain **synchronous replication** — AHV (using **Leap and AOS 5.17**) or VMware vSphere.

**PCBR** — ECA 06 introduced **1-click recovery** of the PC deployment (scale-out included) and its service configurations (Nutanix DR, Flow Network Security, Networking, Flow Virtual Networking, Intelligent Operations, VM management, Cluster management); the delta here is the target math: **Continuous** → near real-time to **up to three AHV/ESXi clusters** registered to the same on-prem PC; **Point-in-Time** → **one S3 bucket on AWS** (ransomware and datacenter-failure protection; a bucket can back up **multiple PC deployments**); combinable — **3 clusters + 1 S3 = four locations**.

## 8.8 ROBO patterns and control planes

ROBO clusters with **3+ nodes** operate like datacenters (constrained by bandwidth, latency, facilities); **1-node (no HA)** / **2-node (basic HA)** models serve small sites running **5–10 VMs**, auto-failover on 2-node via a **remotely hosted witness VM** — at the cost of **no expansion past two nodes without re-foundation**, limited VM sizing, **RPO ≥ 6 hours**. **Fan-in/out**: ROBO sites replicate to one central site sized for all their replication and retention — the hub either also provides **compute** in DR or is **capacity only**. **DR pairing**: sites replicate to partners within a region/AZ (often better links, e.g. metro ethernet), far enough apart for recoverability — the pattern when **data privacy laws make replication to the main datacenter impossible** (different country/legal entity).

**Control planes**: **Prism Central** — **≥ 1 PC per AZ** (sized by VM count); **separate PCs at source and target are a requirement for DR runbook automation**; more than one PC per AZ only past single-PC scale limits; one PC managing other AZs' clusters only for **ROBO** (one central PC) or **non-replicating AZs**. **vCenter** — keep vCenter + its clusters **in the same AZ** (ROBO excepted); cross-AZ protection needs **≥ 1 vCenter managing workloads at both sites** so Nutanix DR playbooks or **VMware SRM** automate failover.

## 8.9 Ground-up HA and web-scale protection

Failures happen at every level — components, nodes (mostly human error), corrupted data, racks, whole sites — and HA/data protection are built **ground-up**, assuming hardware *will* fail: redundant PSUs/memory/CPU; disk failure → automatic rebuild, no app impact; **no hardware RAID** — a "crowdsourced" design: **the other nodes work together** to bring up the VM and repopulate data, faster with more nodes; touch-free CVM/hypervisor upgrades. **Tunable Redundancy**: data synchronously across nodes (**minimum of 2**) plus metadata, protection per SLA via **VM-level policies**. **Availability Domains**: node/block/rack-aware placement — lose a full block (**1, 2 or 4 nodes**), copies remain, no admin action. **Silent data-integrity checks** fix corruption before apps notice.

VM backup: **local, remote, or public cloud (Cloud Connect)** — WAN-optimized by default, **deduplicated and compressed before transfer**, differential; recovery initiated in seconds, complete in minutes; **VSS** for app-consistent Microsoft SQL/Exchange — many customers drop the dedicated backup product (third-party integration remains). Enterprise DR is built in across sites: **1:Many / Many:1 / Many:Many**, deduped over the wire, automated via REST/CLI/Prism. **Web-scale** = no bottlenecks: no dual-controller limits, NVRAM or ASICs; every node owns a metadata subset, serves it in software, **every node replicates** — no hotspots.

> [!important] Web-scale replication throughput (memorize)
> - **Async**: each node replicates **four files at a time, up to 100 MBps aggregate** — **4-node cluster = 400 MBps (3.2 Gbps)**, distributed by the virtual storage controllers as you grow. Covers **VMs and volume groups**; the mode for **native cross-hypervisor DR** (vSphere → AHV targets). Many-to-one: the hub uses *all* its resources to absorb branch load.
> - **NearSync**: **unbound throughput**, but all writes hit SSD — **AOS auto-allocates 7% of the performance tier**. Covers VMs and VGs; **bidirectional between two clusters**.

## 8.10 Backup types

"Backup" has its own taxonomy — a knowledge check matches types to descriptions:

| Type | What it is |
|---|---|
| **Full backup** | **All data** backed up to a different location (on-premise or cloud) |
| **Differential backup** | Sunday full; Monday changes since Sunday; Tuesday **all changes since Sunday** — better than full, not as good as incremental |
| **Incremental backup** | Only data **changed or added since the last backup** |
| **Mirror backup** | **1:1 copy of the hard drive** — apps, hidden files, preferences, settings, OS |
| **Local backup** | On-prem (tape, disk), stays **on site or near the source** |
| **Cloud backup** | Remote/cloud location, public or private — Nutanix offers **DR on NC2** (public, AWS) and **Nutanix DRaaS** (private) |
| **Hybrid backup** | Combination of local and remote locations |

> [!tip] The restore-chain nuance
> The course's restore example walks **Sunday's full + Monday's incremental + Tuesday's incremental…** — that chain describes *incremental* restores. With **differentials**: last full **+ latest differential** only — bigger daily backups, far shorter restore path.

## 8.11 Snapshots in depth

**Fine-grained, VM-centric snapshots are the foundation** — vDisk granularity plus **volume groups** (in-guest iSCSI). ECA 06 gave you the concept (read-only point-in-time copy, only differences captured); here's the engineering. A snapshot copies the **metadata or index**, never the data — near-instant, minimal impact, little space — so snapshot more often, improve RPO. What matters:

**ROW beats COW**: **redirect-on-write** sends updates to a new location, nothing copied or moved; **copy-on-write** copies the metadata itself — creation latency + **metadata bloat** eating the performance tier. Nutanix's ROW = **vDisk-based snapshots**. **LWS** use **markers**, not full snapshots, for NearSync — and you never choose: **AOS transitions automatically between vDisk snapshots and LWS by RPO + available bandwidth** (WAN can't sustain NearSync → vDisk snapshots; recovers → LWS). Oversubscribed networks get near-sync protection *without* workload latency. **Granularity** drives space overhead: a small change to a large snapshotted block writes a full new block of mostly duplicates — **smaller blocks share more, waste less**. **Unit of protection**: LUN-level snapshots blindly catch dozens–hundreds of VMs and force VM-to-LUN mapping; Nutanix's **vDisk/VM level** schedules, retains and restores per component.

> [!info] What actually happens on snapshot
> A **read-only, zero-space clone of the metadata** (an index to the data); underlying VM data becomes immutable — nothing copied or moved. Creation takes **seconds** (no backup windows); new writes redirect as the app runs; unchanged data is **shared across snapshots and the active VM**; transparent to app and hypervisor. **Byte-level resolution** captures only changes; everything on AOS — snapshots included — can be compressed and deduplicated.

**Consistency**: VM-granular snapshots are **crash- or application-consistent; volume group snapshots must be crash-consistent**. App-consistent = VSS: the native Nutanix VSS software provider calls the **NGT** agent (ECA 04) to quiesce the OS and supported apps (Exchange, SQL Server) — **shorter quiescence than hypervisor-based tools**, steadier performance, less I/O when collapsing a hypervisor snapshot. Scheduling **hourly/daily/weekly/monthly**; **protection domains** group VMs + VGs as one entity with **one RPO**. vs the SAN approach (VMs consolidated onto a LUN): **VM portability** — VMs and VGs move between PDs **without moving or copying data**, no BC redesign (a SAN SLA change means LUN migration). Shared-nothing metadata scales limits with cluster size; snapshots spread cluster-wide — no separate backup/archive systems.

## 8.12 Clones

Clones serve **deployment and recovery**: **VAAI/VCAI** for vSphere, the same functionality native on AHV, quick clone plug-in for Hyper-V; **volume groups** clone as pre-upgrade rollback. From a snapshot: **replace the active VM** with the copy, or **create a separate clone** preserving it; recovered VMs inherit the snapshot's consistency; restored VGs are crash-consistent and reattach easily (app-specific settings kept). Clone a snapshot to test a software package or update; **file-level recovery** straight in the VM — no LUN-recover/mount dance.

> [!example] Clone mechanics, vDisk by vDisk (TN-2064)
> - **Start**: VM1 runs with `vDisk_id 10` in read/write mode.
> - **Clone**: VM2 is created with `vDisk_id 28`, **internally referencing parent `vDisk_id 10`** — VM2 reads through its parent for everything it doesn't own.
> - **VM2's first write** puts data `Z` in `vDisk_id 28`.
> - **VM1 writes data `D`**: `vDisk_id 10` turns anonymous read-only (**snapshot-on-write**); VM1's new data lands in new `vDisk_id 22`.
> - **Both overwrite data `A`**: VM1's `A`+`D` in `vDisk_id 22`, VM2's `A`+`Z` in `vDisk_id 28` — each VM pays only for its own changes.

## 8.13 Self-service restore

**Self-service restore (SSR)** — aka **file-level restore** — lets *guest VM admins* recover files from Nutanix snapshots with minimal admin intervention, after the Nutanix admin **deploys NGT on the VM before enabling the feature** (per-VM, web interface or `nCLI`; in-guest actions via NGT). The guest admin logs into the VM, attaches the disk, recovers files in the guest OS; forgotten detach → **auto-detach after 24 hours**.

> [!important] SSR requirements
> **Pro or Ultimate license**; **NGT deployed** first; ESXi VMs need `disk.enableUUID=true` in the `.vmx`; the VM must be in a **protection domain** — **VM-table-view snapshots do not support SSR**.

> [!warning] SSR considerations and hard exclusions
> SSR runs on **hourly snapshots** regardless of mode — **Async DR** (≥ 1-hour schedules) supports SSR directly; **NearSync** (down to 15 minutes) uses the **last hourly full snapshot** (NearSync generates hourly recovery points to limit deltas). **Not supported**: vStore PDs; **synchronous** replication; **volume groups**; snapshots created before **AOS 4.5**; **PCI or delta disks** (IDE/SCSI/SATA only); VMs running **VMware snapshots or delta disks**.

## 8.14 Restoring protected entities — and surviving cluster loss

Restoration at the recovery site has two shapes — whether the old entities survive:

![[09_Types of Restoration.png]]

**In-place restore** creates VMs + attached VGs on the recovery site and **overwrites** the existing ones; **out-of-place restore** creates them alongside, originals untouched. In **both**, the restored VM–VG attachment is retained **only if NGT was installed on the protected VM**. Afterwards, per hypervisor:

| Scenario | Result | Follow-up |
|---|---|---|
| **ESXi / Hyper-V** — overwrite VMs | VGs **not detached** from restored VMs; other attached VMs unaffected | Sign in to restored VMs, configure **in-guest iSCSI** |
| **ESXi / Hyper-V** — overwrite a VG | VG **detached from all VMs** | Log on to each attached VM, configure in-guest iSCSI |
| **AHV** — overwrite VMs | VGs **detached from restored VMs** (others unaffected) | Reattach via web console or in-guest iSCSI |
| **AHV** — overwrite a VG | VG **detached from all VMs** | Reattach via web console or in-guest iSCSI |

**Primary cluster gone?** Recover from the remote site: **connect the primary cluster to the recovery cluster** — **single-node replication target**: log on, configure the new cluster as a remote site; **Cloud Connect (AWS)**: configure the existing CVM on AWS as the remote site. Then **create a PD on the recovery cluster with the same name as the primary's**, open the **Remote Snapshots** tab, retrieve and restore. (Or create a PD on the single-node target and send snapshots onward.) On AHV, cloud-recovered VMs come up **without any network attached**.

**vGPU-enabled VMs** — **AHV** (AOS ≥ **6.1 / 6.0.2.4 / 5.20**): recoverable under **PDs** or **Nutanix DR protection policies** with async, NearSync or sync replication (sync = Nutanix DR only). Same GPU boards + same assignable vGPU profiles at both sites → seamless; with PDs no extra steps, **vGPU console settings persist after recovery** — with **Leap DR they do not**. Different boards/profiles → **remove the vGPU profile manually before power-on** at site B. **ESXi** (AOS ≥ **6.1 / 5.20.4 / 5.15.5**, **SRA 3.0+**, **SRM 8.3+** licenses): **vSphere-based replication**; PD-based and Leap DR **not supported**. **Cross-hypervisor DR**: vGPU guest VMs **fail to recover**.

| Recovery using | AHV — persistent vGPU console settings? | ESXi — persistent vGPU console settings? |
|---|---|---|
| Protection domain based DR | **Yes** | **No** |
| VMware SRM with Nutanix SRA | Not applicable | **Yes** |

## 8.15 Third-party backup integration

When a third-party product must own the copies: Nutanix exposes a **hypervisor-agnostic changed-region tracking API** (REST); clusters integrate with any vendor supporting **VADP** (vStorage APIs for Data Protection) on ESXi; a **VSS provider** serves Hyper-V vendors; **AHV backup support: Cohesity, Commvault, HYCU, Rubrik** — strategic partners **Veeam, HYCU, Commvault** integrate directly with AOS at the application layer.

**On AHV, backup software uses scoped production domains** (backup snapshots): a snapshot request for a VM in no user-created PD → temporarily protect in a scoped PD → snapshot → remove. Backup snapshots also back up VMs *and* support DR orchestration — but while the scoped-PD snapshot runs, **user-initiated VM protection may fail in the regular production domain**: plan backup windows around it.

| Integration path | Mechanism |
|---|---|
| **AHV** | Specific API calls; **NTNX snapshots remain on the cluster**; temporary VGs created during backup, deleted after; an **internal system PD** |
| **ESXi via Prism VIP** | Internal system PD; temporary VGs; NTNX snapshots; API calls |
| **ESXi via vCenter IP** | All tasks via vCenter; **temporary VMware snapshots** (created during backup, deleted on completion) |
| **Hyper-V** | All tasks via Hyper-V; **temporary checkpoints**; proxies optional per vendor |

The **workflow**: backup server + configuration database (in the backup server or appliance, vendor-dependent), a **proxy in the NTNX cluster**, a repository, and the cluster — with five CVM services doing the work: **Apache Web Service** (API calls to/from the backup software), **Prism** (tracks API v1/v2 calls), **Aplos + Aplos Engine** (tracks API v3; `aplos_engine` creates the aplos snapshot — Snap UUID, kind UUID), **Ergon** (manages all tasks), **Cerebro** (snapshot creation). (KB 8880.)

**Authentication** done wrong → **backups stop running automatically** (authorization errors on the backup software's API calls). A **local account** with the `user admin` or `cluster admin` role works across **both v2 and v3 APIs with no extra configuration**; a **directory-service account** needs a new **Directory under Authentication** + **role mapping** to **`CLUSTER_ADMIN` or `USER_ADMIN`** for v2/v3 access. **`BACKUP_ADMIN_ROLE` is not for backup service accounts** — restricted to the **Nutanix Mine cluster**, no config/admin privileges.

> [!tip] The UPN suffix dance (KB 5497)
> With **UPN suffixes** configured in AD, disable the suffix for the backup account: **v2 APIs require the FQDN and don't understand UPN suffixes** (v3 conversely won't accept the FQDN when suffixes are configured). One AD account for both v2 and v3 → **UPN suffix must match the FQDN**. Slow AD recursive searches → **use a local account** to avoid timeouts.

## 8.16 The best-practices consolidation

The module closes by consolidating practices from across the material — effectively the exam's gotcha list:

- **General** — hybrid cloud; **conduct DR testing**; **defense-in-depth** vs ransomware; VM files on Nutanix storage (else **same file path** on source and destination); **remove external devices** (ISOs, floppies).
- **AZs** — during connectivity issues **never update one entity at both AZs**: update at one, then **force sync from there** after reconnect (else sync failures); new entities at either/both AZs OK if **names differ** — force sync from the creating AZ; after an AZ/service outage, force sync from the pair.
- **Seeding** — **seed locally** on limited WAN; **high initial retention** on the first seeded replication.
- **Consistency groups** — group dependent VMs (web + DB); **< 10 VMs per group** (tested to **50**, smaller is more efficient); **app-consistent groups: one VM each**; VDI under **View Composer/MCS** → **each VM including the gold image** its own CG, inside a single PD.
- **CHDR** — configure the **CVM external IP**; get the **mobility driver from NGT**; never migrate VMs with **delta disks** or **SATA disks**; protected VMs need an **empty IDE CD-ROM**; complete network mapping. ESXi protection policies: **no UEFI boot**, **HA/DRS not preserved**, no hypervisor snapshots, VMware VSS or linked clones.
- **VSS** — guests reach the external cluster IP on **port `2074`**; empty IDE CD-ROM for NGT; **ESXi/AHV only**; **SCSI bus**; VSS running with writers; schedule **off-peak** (peak-time VSS → large delta disks). VMware: NGT quiesces faster than VMware Tools, but app-consistent still outlasts crash-consistent; **WSFC** — missed-heartbeat tolerance **5 → 10** (**20 across subnets**); Windows Server 2012 → **`RouteHistoryLength` = 2 × `CrossSubnetThreshold`**. Hyper-V: VSS **backup-only**; VSS VMs in own containers, **≤ 50 VMs each**; separate container for crash-consistent VMs.
- **Cloud Connect** — **one VM per PD**; **RPO ≥ 4 hours**; **dedup off**; change rate **< 0.5%**; deprecated for **Azure**, AWS may follow.
- **DNS** — **forward (A) + reverse (PTR)** records for every ESXi management host on the cluster's DNS servers.
- **DR orchestration** — on-prem: **two Prism Centrals, or one at a separate site**; **ROBO: one PC at the main site**; same-PC replication → **minimum RPO 1 hour**, **no CHDR**; PC on a **non-failing subnet**; CVM/hypervisor IPs **different from VM subnets**; test network = **nonroutable VLAN**.
- **Failover (migrate vs activate)** — activate PDs with **intelligent placement** (Hyper-V) / **DRS** (ESXi); AOS boots VMs uniformly; **NGT on VG machines**; **data services cluster IP on the remote cluster**.
- **File-level restore** — guests **Windows 2008 / Windows 7+**; VMware Tools; **JRE 1.8+**; cluster external IP; VM in a PD; `disk.EnableUUID = true`; CD-ROM present; detach the disk after restore.
- **Network mapping** — **administrative distances on VLANs** for fully failing subnets (else the source VLAN shuts down post-failover while the VPN persists); pre-build new subnets to test routing; **prefix lengths match** at both ends; update the map when mapped networks change; no Nutanix IPAM → **NGT** for static IPs; Linux → **`nmcli` 0.9.10.0+** under **NetworkManager** (`NM_CONTROLLED = yes`).
- **NearSync** — remote drives **equal or larger capacity** than primary (**LWS reserve space**); **no dedup on the source container**.
- **Protection domains** — names **unique across sites**; **SRM and Metro Availability PDs limited to 3,200 files**; **≤ 10 VMs per PD with LWS**; **linked-clone VMs** (nonpersistent View desktops) **unsupported with NearSync**; remove unused PDs; *activated* rather than migrated → **deactivate the old primary PD when the site returns**; group similar-RPO VMs — **NearSync: one schedule per PD**, so NearSync VMs get their own PD.
- **Protection policies** — a VM is in **a PD or a policy, never both**; no AHV IPAM + static IPs → **NGT**; apply via **categories**; never-replicated VMs → **same-named container on both sides** (PD veterans keep their container); **NearSync policies < 200 VMs**; on-prem Nutanix DR with mismatched containers → data lands in **`SelfServiceContainer`** by default.
- **Remote site** — address = **external cluster IP**; **DR proxy** to limit firewall rules; **max bandwidth** to cap replication; one vCenter managing both sites → **no same-named containers**; **SSH tunnel** = proxy + **port `22`** between external cluster IPs, **testing only** — production uses **VPN or an AWS VPC**.
- **Remote container** — **new remote container** as the VStore-mapping target; many sources with similar advanced settings → **one destination container**; **MapReduce compression** if licensed; aggregate incoming bandwidth **< 500 Mbps → skip the performance tier** (flash + SSD endurance).
- **Recovery plans** — **nonroutable network** for on-prem test failovers; run **Validate** after changes; after **Test**, run **Clean-Up** — never manual VM deletion; **sync VMs in separate plans from async/NearSync** — sync plans **don't support planned failover** today.
- **Scheduling** — **stagger PDs by half the most common RPO** (Metro/SRM-protected containers excluded); NearSync → **no source dedup**; retain the **lowest snapshot count** meeting policy; remote snapshots **expire implicitly** (5 dailies kept → day 6 deletes the first, unrecoverable); in a **prolonged outage Nutanix always retains the last snapshot**, and per-PD `nCLI` **`min-snap-retention-count`** guarantees a floor past expiry.
- **Single-node backup target** — all PDs combined **< 30 VMs**; retention **7 daily / 4 weekly / 3 monthly**; **NX-1155/NX-1175 → one physical cluster only**; schedule **≥ 6 hours**; **dedup off**.
- **Sizing** — size local and remote snapshot usage by the **application's change rate**; hybrid clusters: **size the performance tier** for incoming data or **bypass it** and write to disk. Third-party products: **avoid hypervisor-based snapshots; keep them out of the backup window**.

## Key takeaways

- **RPO/RTO/WRT/MTD**: data loss, time back online, integrity verification, total tolerable disruption. A disaster is *anything* that puts operations at risk; a DRP = planning + testing + a separate site.
- The **RPO ladder**: Metro/sync = **0** (sites **< 5 ms RTT**, witness **≤ 200 ms**, same-named containers; sync-without-L2 = Leap + AOS 5.17); **NearSync** = 1–15 min (LWS markers, **7%** performance-tier reserve, ≤ 10 VMs per LWS PD); **Async** = ≥ **60 min** (full snapshots; **4 files / 100 MBps per node** → **400 MBps / 3.2 Gbps** on four nodes).
- **Design**: Active-Active (≤ 5 ms RTT, proportional degradation) vs Active-Passive (warm standby vs true passive), optional N+1 multi-site DR; topologies 1-to-1 / 1-to-Many / Many-to-1 (ROBO hub) / Many-to-Many — **AZ placement defines the RPO**.
- **Snapshots** = redirect-on-write metadata clones (vDisk-based, byte-level, zero-space, seconds to create); **AOS auto-switches** vDisk snapshots ↔ LWS by RPO + bandwidth; schedule **≥ 2× faster than the RPO**, transmission included.
- **SSR**: Pro/Ultimate license, NGT first, PD snapshots only (never the VM-table view), hourly granularity, 24-hour auto-detach; no VGs, no sync replication, no vStore PDs.
- **PCBR**: continuous → **≤ 3 on-prem AHV/ESXi clusters**, point-in-time → **1 S3 bucket on AWS**, hybrid → **four locations**.
- **ROBO**: 1/2-node clusters can't expand without re-foundation, RPO ≥ **6 hours**, auto-failover needs a **witness VM**; fan-in/out to a hub or DR pairing — also the data-privacy-law pattern.
- **Third-party backup**: changed-region tracking API; VADP for ESXi, VSS provider for Hyper-V; **AHV: Cohesity, Commvault, HYCU, Rubrik**; auth via local `user admin`/`cluster admin` or AD role-mapping to `CLUSTER_ADMIN`/`USER_ADMIN` — **never `BACKUP_ADMIN_ROLE`** (Mine only); UPN suffix must match the FQDN for one-account v2+v3.

## Test yourself (course knowledge checks)

1. **Match the DR concepts with their descriptions.**
   - ✅ RPO (Recovery Point Objective)
   - ☐ RTO (Recovery Time Objective)
   - ☐ WRT (Work Recovery Time)
   - ☐ MTD (Maximum Tolerable Downtime)

   *The marked pairing is **RPO** — maximum acceptable data loss, measured in time. The rest: RTO brings a critical system back online; WRT verifies system/data integrity afterwards; MTD is the total tolerable disruption of the business process.*

2. **Refer to the exhibit. Which datacenter resiliency pattern is pictured in the image?**
   - ☐ Active-Passive
   - ☐ Multi-Site DR
   - ✅ Active-Active
   - ☐ One-to-Many

   *Both AZs serve the workload — **Active-Active**: fully capable with one AZ down, at the cost of a **≤ 5 ms RTT** constraint and throughput degrading proportionally to resources lost. Active-Passive has one serving site; Multi-Site DR and One-to-Many are DR-capacity and replication-mapping designs.*

3. **Match the Nutanix data protection feature with the RPO that it supports.**
   - ✅ Synchronous Replication
   - ☐ NearSync replication
   - ☐ Asynchronous replication

   ***Synchronous Replication — RPO of zero**: simultaneous updates at multiple sites, clusters within **5 ms RTT**, same-named containers. **NearSync** reaches **1 minute** (recovery points 1–15 min, LWS); **Asynchronous** supports **1 hour or more** (recovery points ~60 min, full snapshots).*

4. **Match the types of backup with their descriptions.**
   - ✅ Full backup
   - ☐ Incremental backup
   - ☐ Cloud backup
   - ☐ Hybrid backup

   ***Full backup** — all data backed up to a different location (on-premise or cloud). Incremental copies only changes since the last backup; cloud targets a remote/cloud location (public or private — Nutanix DR on NC2 / Nutanix DRaaS); hybrid combines local and remote.*

---

Next chapter: [[Nutanix/AAPM/09_Implementing_DR|09 — Implementing DR]], where the theory becomes runbooks.
