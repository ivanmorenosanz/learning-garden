---
tags: [nutanix, storage, rf, dedup, compression, erasure-coding, learning]
created: 2026-11-17
updated: 2026-11-24
source:
  - Nutanix University — ECA 6.10, Module 5 "Configuring and Managing Cluster Storage"
  - https://portal.nutanix.com/docs/Web-Console-Guide-Prism-v7_6:wc-increasing-rf-cli-t.html
  - https://portal.nutanix.com/docs/Prism-Central-Guide-vpc_7_6:mul-container-modify-pc-t.html
  - https://portal.nutanix.com/kb/8400
---

# Chapter 05 — Cluster Storage

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/04_Creating_and_Managing_VMs|04 — Creating & Managing VMs]] · Next: [[Nutanix/ECA/06_Data_Protection_and_DR|06 — Data Protection & DR]]

**In this chapter** we go under the VMs to the thing that makes Nutanix *Nutanix*: the **Distributed Storage Fabric (DSF)**. Chapter 4 created VMs whose disks live "somewhere in the cluster" — now we find out where exactly, how data survives failures (**replication factor**), what the storage objects are called (pools, containers, vDisks, volume groups — and the exotic ones: extents, OpLog, Unified Cache), and how to squeeze more usable capacity out of the same disks with **deduplication, compression and erasure coding**. There's also a very practical side: capacity reservations on containers and the aCLI command that moves a vDisk between containers live. Fair warning: this chapter has the most "learn the vocabulary" density of the course — but it's exactly the vocabulary the exam probes hardest.

---

## 5.1 What AOS storage actually is

One paragraph of orientation before the vocabulary avalanche. **AOS** takes all the flash and HDD storage of every node in the cluster, **pools it**, and exports it to the hypervisor as ordinary **iSCSI, NFS and SMB** — which is why AHV, ESXi and Hyper-V all work with it without special drivers, and why the SAN/NAS disappears from the architecture. On top of that pool it delivers cluster-wide services no traditional array can match per-VM: instant snapshots, clones, HA, DR, dedup, compression, erasure coding.

Four capabilities define its behavior — read these slowly, because troubleshooting chapters lean on them:

| Capability | How it works — and why it matters |
|---|---|
| **Intelligent tiering** | Hot, random I/O lands on SSD; cold, sequential I/O migrates to HDD. Automatically, based on access patterns. No admin tuning. |
| **Data locality** | A VM's data is kept **on the node where the VM runs**, so reads never cross the network. After a live migration or HA event, data follows in the background — driven by **read patterns**, so a VM that never reads old blocks doesn't drag them along. |
| **Automatic disk balancing** | Keeps utilization even across nodes (including mixed node types). Note the constraint: it moves data **within the same tier only** — SSD ↔ SSD, HDD ↔ HDD, never between tiers. |
| **Data path redundancy** | If a CVM dies (failure or upgrade), I/O is **rerouted to a healthy CVM on another node** — transparent to the hypervisor and the VMs. If the outage persists, data re-replicates elsewhere to restore full redundancy. |

## 5.2 The DSF object model: from storage pool to extent group

Now the plumbing. The trick to not drowning here is to follow one VM's disk down through the layers:

![[05_Understanding-aos-storage.png]]

- **Storage pool** — the physical devices (PCIe SSD, SSD, HDD) of the whole cluster, treated as one blob. It grows as you add nodes. **Most configurations use a single storage pool** — resist the urge to create more.
- **Storage container** — the *logical* slice of the pool that VMs and files live in. Settings like **replication factor** are configured here but **applied per entity inside**. Roughly 1:1 with what a hypervisor calls a datastore. Created when the cluster is set up: three defaults exist — `NutanixManagementShare` (Files/SSP/upgrades — **not for vDisks**), `SelfServiceContainer` (the **Image Service** lives here — exam answer!), and `Default-container` (general use).
- **vDisk** — any file **over 512 KB** stored on DSF, including VMDKs. vDisks can even be **migrated between containers while attached to a running VM** (the aCLI trick at the end of this chapter).
- **Volume group (VG)** — a collection of virtual disks shared by one or more *iSCSI initiators* (VMs or external hosts), managed as a unit: UUID, iSCSI target name, per-disk LUN numbers. In the **ECA 6.10 / Prism Central 2024.1 protection-domain baseline**, VGs can join **Async DR protection domains** but not Metro Availability protection domains. **Current Prism Central 7.6** also supports **AHV Metro Availability for volume groups through protection policies** — a different, newer workflow; do not read the baseline limitation as a current-platform prohibition.
- **vBlock / Extent / Extent group** — the write path: a vDisk is cut into **1 MB vBlocks**; logically contiguous data forms **1 MB extents** (written/read as finer *slices*); extents are stored physically as **extent groups** — 1 MB or 4 MB files on a device owned by a CVM, striped across nodes and disks.
- **OpLog** — the *journal*. Bursts of random writes land here first, are **coalesced**, then drained sequentially to the extent store. **Sequential workloads skip it entirely.** (Replication happens at the OpLog — see 5.3.)
- **Unified Cache** — the read cache in **CVM memory**, split into a *single-touch* (LRU) pool and a *multi-touch* pool for repeatedly-read data.
- **Autonomous Extent Store (AES)** — a smarter write path where **sustained random writes bypass the OpLog** and go straight to the extent store using metadata locality. Default for new containers on **all-flash** since AOS 5.20, on **hybrid** since 6.1 — you'll see it, you won't configure it.

> [!info] Size thresholds worth remembering
> Any file **> 512 KB** on DSF is a vDisk. vBlocks and extents are **1 MB**; extent groups are **1 or 4 MB**. These numbers show up in exam definitional questions.

## 5.3 Replication factor: how data survives failures

This is the single most important reliability concept in the course. **Replication factor (RF)** is the number of **data copies** a container or storage policy requests. Cluster metadata replication is governed separately by **cluster fault tolerance (CFT)**:

| | Data copies | Metadata copies |
|---|---|---|
| **RF2** | 2 | 3 |
| **RF3** | 3 | 5 |

The write path explains the safety: when data is written to the local OpLog, it is **synchronously replicated to the OpLogs of one (RF2) or two (RF3) other nodes *before the write is acknowledged***. No ack until the copies exist — this is why a sudden node failure loses (almost) nothing.

- **RF is set per storage container**, and newer Prism Central **storage policies** can select RF per VM/vDisk. In the **ECA 6.10 baseline**, changing an existing container's RF uses **aCLI/nCLI**; current Prism Central versions also expose RF changes in container settings where CFT permits. Verify the effective RF in **Prism Element or Prism Central**.
- **RF1 exists** (one copy, no redundancy) — *not recommended* unless the application provides its own protection; think throwaway analytics data.
- **Cluster fault tolerance (CFT)** — called **redundancy factor** in older course material — is the sibling concept: how many **node or disk failures the cluster tolerates** overall. The default **1N/1D** level tolerates one failure (minimum 3 nodes); **2N/2D** needs **≥ 5 nodes** and tolerates two simultaneous failures. In the course baseline it is set and changed **in Prism Element only** (Settings → Data Resiliency), and **can never be reduced** from 2N/2D to 1N/1D.
- Dependency rule: **CFT 1N/1D supports RF2 containers (and RF1 when explicitly enabled); CFT 2N/2D supports RF2 and RF3 (and RF1 when enabled).** The RF3 option is unavailable until cluster CFT supports it.

> [!warning] Failure-domain sizing (exam arithmetic)
> Copies are spread across failure domains. To tolerate a **block** failure you need RF2 → **≥ 3 blocks** (with free space in ≥ 2), RF3 → **3 blocks with free space**; if **erasure coding is enabled anywhere**: **≥ 4 blocks (RF2) or 6 (RF3)**. To tolerate a **rack** failure: RF2 → **3 racks** (4 with EC), RF3 → **5 racks** (6 with EC). Configure block/rack awareness in PE: **Settings → Setup → Rack Configuration**.

### What actually happens when things fail

- **Metadata drive**: Cassandra uses **up to 4 SSDs** per node. If it fails and Cassandra can't restart, Stargate crashes → I/O auto-redirects to other CVMs (VMs pause briefly, then continue at slightly lower performance). If Cassandra stays down **> 30 minutes**, surviving nodes **detach and re-replicate** its metadata (**~30–40 minutes of healing**); if it comes back and stays up 5 minutes, the detach is cancelled.
- **Data drive**: the cluster immediately starts building a **second replica** of anything that lived on the failed drive. Replace failed drives promptly — in RF2, losing a second drive *in another domain* before healing completes can lose data.
- **Node/host**: CVM failure → transparent rerouting, then self-healing and **re-replication** to restore RF. Host failure → HA restarts protected VMs; **non-HA VMs must be restarted manually** (exam answer!).

## 5.4 Managing containers and volume groups in Prism

Day-to-day storage work happens on two dashboards in PC (Entities → Compute & Storage): **Storage Containers** and **Volume Groups** — each with Summary / List / Alerts / Events / Metrics tabs, and details pages per object.

**Creating a container**: name + cluster + Advanced Settings (RF, reserved & advertised capacity, compression, dedup, EC — the efficiency section below). **Updating** has sharp edges:

> [!warning] Container update restrictions
> - A container **cannot be renamed** (and never while it holds vDisks).
> - **RF changes are version-dependent.** The ECA 6.10 baseline uses **CLI** for an existing container; current Prism Central can also apply RF through **storage policies or container settings** where CFT allows it. View the result in PE or PC.
> - Switching compression on/off applies as a **background process at the next data scan**, not instantly.

**Creating a volume group** is a four-tab wizard: **Configuration** (name, cluster, **iSCSI target name prefix**, virtual disks, **flash mode** toggle), **Connections** — here you choose the client type: **Virtual Machines** (direct attach, optional **load balancing** across CVMs) or **External Clients** (optional **CHAP** authentication) — then **Management** (storage policy) and **Review**. Updating can't change the **cluster** or **iSCSI target name**; to change client type you must remove all clients, save, and reopen.

### Reserved vs advertised capacity: keeping containers polite

By default, a container may eat **all** free pool space — one hungry container can starve its neighbors. The fix is a reservation pair: **reserved capacity** = a guaranteed physical minimum protected from other containers; **advertised capacity** = the container's **logical upper bound**, presented to the hypervisor and used for capacity accounting, but **not a physical reservation**. Advertised capacity is normally larger than reserved capacity. Best practices from the course: only reserve when multiple containers share a pool; keep total reservations **≤ 90 % of the pool**; give advertised capacity **~10 % headroom** for data that hasn't been garbage-collected yet.

### The live vDisk move

The one command from this chapter you'll actually type some day — moving a VM's vDisks to another container **without downtime**:

```bash
nutanix@cvm$ acli vm.update_container vm-name container=target-container wait=false
```

`wait=false` runs it asynchronously; watch progress in Tasks.

## 5.5 Capacity optimization: dedup, compression, erasure coding

Raw capacity is expensive; these three features make the same disks hold more. The exam (and reality) is mostly about knowing **when each one helps and hurts**.

### Compression (inline by default on new containers)

- **Inline**: data is compressed **in memory before hitting disk** — for large/sequential writes. Random writes go to the OpLog uncompressed, get compressed when drained.
- **Post-process**: data lands on disk uncompressed and a **MapReduce framework** compresses it cluster-wide later. Default delay: **60 minutes** (recommended); inline = **0**.
- Enable **once, in one place**: container level *or* in the application — not both.
- Best for almost everything; **worst for already-compressed data** (images, video) and pre-encrypted datasets — you just burn CPU for nothing.

### Deduplication (off by default)

Consolidates duplicate blocks. Two tiers: **cache dedup** (dedup in CVM *memory* — read-cache efficiency) and **capacity dedup** (dedup on **HDD storage**; requires cache dedup **and a Pro-or-higher license**). The number everyone asks for:

> [!important] CVM memory requirements for dedup
> **24 GB per CVM** for cache deduplication; **32 GB per CVM** for capacity deduplication. (The exam's "minimum memory for dedup" answer is **32 GB**.)

Where it *helps*: **full clones**, **P2V migrations**, persistent VDI desktops. Where it *doesn't*: linked clones / VAAI clones (DSF already handles duplicate blocks natively) and generic server workloads (little redundancy to harvest — compression does more there).

### Erasure Coding (EC-X)

The clever one. Instead of keeping *whole copies*, EC-X **stripes data blocks plus parity blocks across nodes** (each block of a strip on a *separate node*, so every node participates in rebuilds — faster rebuilds, less rebalance traffic). The math on a 6-node RF2 example: when data goes cold, the EC engine computes parity **P by XOR** over blocks a–d and drops the second replica. Storage drops from `2 × (a+b+c+d)` to `(a+b+c+d+P)` — roughly **25–50 % capacity reclaimed**. On **RF3 clusters, two parity blocks** are kept, so erasure-coded data survives **two node failures**, exactly like replication.

The price: reconstruction. If a block is lost, it must be **recalculated** from the survivors — cheap for cold data, brutal for hot data. Hence:

> [!tip] EC-X workload fit
> **Great** for cold/WORM data: backups, archives, file servers, log servers, email. **Bad** for write- or overwrite-intensive workloads and VDI. Overwrite-heavy workloads need a **longer delay** than the 1-hour post-process default. And the hard gates: **minimum 4 nodes (RF2) or 6 nodes (RF3)** — below that, EC simply cannot be enabled.

### The one table to memorize

| Feature | Use it for | Avoid it for |
|---|---|---|
| **Compression** | Almost everything | Already-compressed or pre-encrypted data |
| **Erasure coding** | Backups, archives, WORM, file/log servers, email | Write-intensive workloads, VDI |
| **Dedup** | Full clones, P2V, persistent desktops | Linked/VAAI clones, server workloads |

## Key takeaways

- AOS pools all node storage and exports **iSCSI/NFS/SMB**; **data locality** keeps reads local; **data path redundancy** survives CVM loss transparently.
- Object ladder: **pool → container → vDisk/VG**, with vBlocks/extents at **1 MB** and extent groups at **1/4 MB**; **OpLog** = write journal (sequential writes bypass), **Unified Cache** = CVM read cache.
- **RF2 = 2 data copies; RF3 = 3.** Cluster metadata stays at 3 or 5 copies according to **CFT**. Writes ack only after synchronous OpLog replication. RF is per-container/per-policy; **CFT gates the available RF values**.
- Failure math: RF2 tolerates one node/block/rack; RF3 two. **EC raises the minimum block/rack count** (4/6 blocks, 4/6 racks at RF2/3).
- Defaults: `SelfServiceContainer` = Image Service; inline compression on; dedup off (**24/32 GB** CVM RAM); EC needs **4/6 nodes** and cold data.
- Containers: reserved ≤ 90 % pool total; **advertised = logical upper bound, not a reservation**; existing-container RF changes use **CLI in the ECA 6.10 baseline**, with current PC storage-policy/container controls where supported. Live container moves: `acli vm.update_container`.

## Test yourself (course knowledge checks)

1. **Definition matching — "group of physical storage devices spanning nodes"?** → ✅ **Storage pool**.
2. **RF3 keeps how many copies of data and metadata?** → ✅ **Three data + five metadata**.
3. **Non-HA VMs after a host failure?** → ✅ **Manually restart them** on an available host.
4. **Which container does the Image Service use?** → ✅ **SelfServiceContainer**.
5. **How do you limit how much a container can consume?** → ✅ **Set an advertised capacity**.
6. **Minimum CVM memory to enable (capacity) deduplication?** → ✅ **32 GB**.

---

**Next chapter:** storage keeps data safe *inside* the cluster — but what if the whole site disappears? In [[Nutanix/ECA/06_Data_Protection_and_DR|Chapter 06 — Data Protection & DR]] we cover snapshots, protection domains, and the full menu of DR technologies: Metro Availability (RPO 0), NearSync (minutes) and Async DR (hours) — plus Nutanix DR in Prism Central and how to back up Prism Central itself.
