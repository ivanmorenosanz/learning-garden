---
tags: [nutanix, learning, storage, data-efficiency, performance]
created: 2026-11-18
updated: 2026-11-24
source:
  - Nutanix University — AAPM 6.10, Module 3 "Exploring Nutanix Storage Features"
  - https://portal.nutanix.com/docs/Web-Console-Guide-Prism-v7_6:wc-configure-replication-factor-r.html
  - https://portal.nutanix.com/kb/8400
---

# Chapter 02 — Exploring Nutanix Storage Features

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/01_Analyzing_Problems|01 — Analyzing Problems]] · Next: [[Nutanix/AAPM/03_Network_Optimization|03 — Network Optimization]]

**In this chapter** we open the black box that [[Nutanix/ECA/05_Cluster_Storage|ECA 05 — Cluster Storage]] let you administer from the outside. ECA taught you the *what* — pools, containers, replication factor; AAPM goes after the *how*: we follow a single write through the **I/O path** (hypervisor → Stargate → OpLog → extent store), build the resiliency layer on top of it (redundancy vs replication factor, availability domains, Smart Rebuild, rebuild capacity reservation), and finish with the efficiency and performance machinery — thin provisioning, cloning, compression, deduplication, erasure coding, ILM, data locality, Flash Mode, vDisk sharding, and BlockStore/SPDK. Chapter 01 gave you the diagnostic mindset; this module supplies the storage internals you'll reason about with it. It's a dense module, so every exam-critical number is flagged in a callout.

---

## 2.1 The stage: HCI, nodes, blocks, and the CVM

AOS Storage *presents itself* to hypervisors like any centralized storage array, but it handles all I/O locally — the scale-out trick that makes HCI possible. No SAN constructs are needed: no LUNs, no RAID groups, no storage switches. Storage management is **VM-centric**, I/O is optimized at the **VM virtual disk** level, and the fabric automatically tiers data so the hottest blocks live in memory or flash local to the VM. The physical cast matters later (resiliency sizes everything by it), so in brief: a **node** is an x86 server with compute + storage (max nodes per cluster varies by hypervisor); a **block** is a chassis holding **one to four nodes** with shared power, cooling, and backplane; a **cluster** is a logical grouping — nodes in one block can even belong to different clusters, and all cluster disks pool into a single storage pool. AHV offers three node types: the common **HCI node** (CPU + memory + storage, runs any supported hypervisor), the **storage-only (SO)** node (minimal CPU, lots of disks), and the **compute-only (CO)** node (minimal storage, lots of CPU/RAM) — SO and CO support **AHV only**. This design also kills the forklift upgrade: retiring a node means adding the new one and letting the cluster evacuate the old — no migration project, no downtime.

The **Controller VM (CVM)** is the building block that makes the cluster possible: a VM running **Rocky Linux** on every node, serving *all* I/O for the hypervisor and its VMs, plus core platform logic — storage transforms (compression, dedup, EC), UI/API, upgrades. Everything is distributed across all CVMs for high availability and linear scale. Because the CVM runs in **user space**, it's decoupled from the hypervisor and hardware: during an upgrade the CVM can be rebooted without touching the host's workloads, and if a CVM dies, its node keeps running because the other CVMs take over the storage I/O.

## 2.2 The AOS service fabric

Each node runs a set of **AOS services**; most run on multiple nodes and depend on their peers. The course maps nine of them — this table is the who's-who, and the three that matter most for storage (Stargate, Cassandra, Curator) follow in prose.

| Service | Role |
|---|---|
| **Cassandra** | Distributed metadata store; ring design, Paxos strict consistency; runs on every node; accessed via **Medusa** |
| **Medusa** | Abstraction/interface layer in front of the metadata database |
| **Cerebro** | Replication/DR manager — snapshot scheduling, remote-site replication, site migration/failover; every node participates |
| **Curator** | MapReduce cluster management and cleanup; elected Curator master delegates tasks |
| **Chronos** | Job/task scheduler — takes Curator's output and schedules/throttles it; its master runs on the same node as the Curator master |
| **Pithos** | vDisk (DSF file) configuration manager, built on Cassandra |
| **Stargate** | Data I/O manager; the hypervisor's main point of contact (NFS, iSCSI, SMB); every node |
| **Zookeeper** | Cluster configuration store (hosts, IPs, state); runs on **three** nodes with an elected leader; accessed via **Zeus** |
| **Genesis** | Per-node component/service manager (start/stop, initial config); independent of the cluster, needs only Zookeeper; provides `cluster_init`/`cluster_status` output |

**Stargate** is the data I/O manager. All read/write requests travel across the Linux bridge (AHV) or `vSwitchNutanix` (ESXi) to the local Stargate, which handles UVM I/O and replication I/O to/from other CVMs.

> [!important] Stargate failover
> If a Stargate is unavailable for **more than 30 seconds**, control transfers to another CVM's Stargate. Stargate depends on **Medusa** for metadata and **Zeus** for cluster configuration.

**Cassandra** stores all metadata about guest VM data in the datastore — including, for NFS datastores, small files themselves. It runs on all nodes, which **gossip once per second** to keep the database state current. Writes hit a sequential **commit log** (durability), are indexed into an in-memory **memtable** (write-back cache), and flush to on-disk **SSTables**; periodic **compaction** discards obsolete data marked with **tombstones**.

> [!important] The 512 KB rule
> When a file in an NFS datastore reaches **512 KB**, the cluster creates a **vDisk** to hold it. Anything ≤ 512 KB stays in Cassandra.

**Curator** is the janitor and optimizer: a Curator leader periodically scans the metadata database (analysis shared across Curator nodes via **MapReduce**) and tells Stargate what to clean up. Scans come in two flavors plus triggers:

> [!important] Curator scan schedule
> - **Partial scans — every hour**: ILM, snapshot chain severing, deleting data marked for removal but not deduplicated, correcting block awareness, fixing over/under-replicated data.
> - **Full scans — every 6 hours (21600 seconds)** *after the last full scan completes* (the timer waits if another scan is running). Full scans add **on-disk deduplication** — the *only* scan type that does it, so fully deleting deduped data can take **multiple full scans**.
> - **Triggered scans**: ILM (hot tier full → drain to cold), disk failure (replicate under-replicated data), node failure, and user-triggered (full or partial). Triggered scans are partial scans unless the user picks full, and they reset the clock on the next scheduled scan.

## 2.3 Storage constructs: from pool to extent group

Now that you know which services run the show, here's the data they're managing. AOS organizes storage hierarchically, and every level of this stack reappears later in the I/O path — so these definitions are load-bearing.

- **Storage pool** — the group of physical devices (PCIe SSD, SSD, HDD), spanning multiple nodes and growing as the cluster scales. Nutanix recommends **a single pool per cluster** so capacity and performance can be optimized dynamically; isolated pools invite imbalance. A default pool containing all disks on all hosts is created with the cluster, and new nodes' disks join the existing pool.
- **Storage container** — the logical segmentation of the pool holding a group of vDisks. Some options (e.g. RF) are *configured* at the container level but *applied* per VM/file. Containers map ~1:1 to datastores (NFS/SMB). Storage is **thinly provisioned by default**; efficiency features (compression, dedup, EC) are enabled here; you can **reserve** space (minimum guaranteed capacity) and set **advertised capacity** (a logical upper bound presented for the container, not a physical reservation).
- **vDisk** — any file over **512 KB** on AOS storage (`.vmdk`, VM hard disks). Logically composed of **vBlocks** forming the *block map*; presented to a VM as a SCSI device.
- **vBlock** — a **1 MB chunk of virtual address space** in a vDisk (a 100 MB vDisk = 100 × 1 MB vBlocks). vBlocks map to **extents**, stored on disk as **extent groups**.
- **Extent** — a **1 MB piece of logically contiguous data** made of *n* contiguous blocks (varies with guest OS block size), written/read/modified as sub-extent **slices**; a slice may be trimmed when entering the cache.
- **Extent group** — a **1 MB or 4 MB piece of physically contiguous** stored data, a file owned by the CVM. Extents are dynamically distributed among extent groups, striping data across nodes/disks for performance.

Two runtime structures complete the picture. The **OpLog** is a filesystem-journal-like staging area that absorbs **bursts of random writes**, coalesces them, and sequentially drains them to the extent store. A write is **synchronously replicated to the OpLogs of n other CVMs before it is acknowledged**; all CVM OpLogs participate and are chosen dynamically by load. The OpLog lives on the SSD tier — every SSD device handles a portion — and is **bypassed entirely by sequential workloads**, which go straight to the extent store. Reads for data still sitting in the OpLog are served from the OpLog until it drains. The **Unified Cache** is the read cache in CVM memory (data, metadata, and dedup): a read miss pulls data from the extent store into the **single-touch pool** (LRU eviction); the second read "moves" it — metadata only, no data moves — to the **multi-touch pool**, where each hit refreshes the LRU counter.

> [!important] Unified Cache sizing (do the math)
> `((CVM memory − 12 GB) × 0.45)` — a **32 GB** CVM keeps `((32 − 12) × 0.45) = 9 GB` of read cache.

The **Autonomous Extent Store (AES)**, introduced in **AOS 5.10**, changed how the extent store is written: metadata is now split **primarily local + global**, so nodes don't chase remote metadata lookups. **Sustained random writes bypass the OpLog** and land directly in the extent store via AES; bursty random writes still take the OpLog path and drain via AES. Reads are served from OpLog or extent store and cached in the unified cache. AES is enabled by default for new containers on all-flash clusters (and, in later AOS, on hybrid clusters when requirements are met).

> [!info] AES metadata milestones
> - **AOS 6.8**: a new extent-based metadata mechanism cuts CPU consumption on sustained random writes.
> - **AES-optimized metadata is automatically enabled** on newly installed **all-NVMe** clusters (any capacity) and all-SSD clusters with **≥ 200 TB per node** — a favourite exam detail.

## 2.4 The I/O path: how a write actually travels

The hyperconverged I/O path has three layers: **guest OS → virtual disk** (via `virtio-scsi` on AHV, `pv-scsi` on ESXi; vmdk/vhd formats), **hypervisor → AOS** (iSCSI, NFS, or SMBv3 over the local interface to the CVM — mostly local, remote only if the local CVM is down), and the **Nutanix I/O path itself**, transparent to hypervisor and UVM.

![[03_aos-i-o-path.png]]
*The AOS I/O path — the write characterizer decides where each write lands.*

Inside the CVM, **Stargate** owns everything: a **write characterizer** decides whether a write is persisted to the **OpLog** (bursty random) or straight to the **extent store** (sustained random and sequential), and reads are satisfied from wherever the data currently resides. The tiering picture it works with:

- **All-flash** (all-NVMe, all-SATA/SAS SSD, or NVMe + SATA/SAS SSD): a single flash tier exists, so **no ILM tiering occurs**.
- **Optane + NVMe/SATA SSD**: highest-performance media is Tier 0, the rest Tier 1.
- **Hybrid**: flash is Tier 0, HDD is Tier 1. The **OpLog is always on SSD** in hybrid clusters, and on both Optane and NVMe in Optane+NVMe clusters.
- **ILM** moves data between tiers based on access patterns.

**Data classification** is the characterizer's decision table, and its thresholds are exam material:

> [!important] Write classification
> - **Bursty random** → local OpLog, simultaneously replicated to one or two other CVMs' OpLogs; the guest is acknowledged only when data persists on **at least two nodes**; then it coalesces and drains to the extent store.
> - **Sequential** → **more than 1.5 MB of outstanding I/O to a vDisk** classifies the write as sequential: it **skips the OpLog** and goes directly to the extent store (fewer metadata updates, high throughput). Large writes with *low* outstanding I/O still go to the OpLog.
> - **Sustained random** → handled by **AES** directly in the extent store, bypassing the OpLog.

Three plumbing details make the path fast. **Disk I/O passthrough**: storage controllers are passed through to the CVM, so all storage I/O bypasses the hypervisor. **Nutanix BlockStore** builds an extensible filesystem + block management layer **entirely in user space** (no filesystem kernel drivers on the devices), available on all hypervisors; combined with **SPDK** — user-space libraries for NVMe that eliminate system calls and context switches — all Stargate device interaction happens in user space. **RDMA** does the same for the replication network: NICs are passed through to the CVM, the kernel driver is used only for the control path, and replication data I/O runs in user space. And on AHV specifically, **AHV Turbo** bypasses QEMU with a **multi-queue** design — queues scale automatically with the VM's vCPUs, lowering CPU usage and raising I/O capacity. It's **enabled by default** on AHV VMs, and shines when the guest has multi-queue enabled (default in current Linux distros; Windows needs the latest Nutanix VirtIO package), more than one vCPU, and multi-threaded workloads.

## 2.5 Cluster fault tolerance (CFT) vs replication factor (RF)

This is where the module builds the resilience layer, and it starts with two numbers that [[Nutanix/ECA/05_Cluster_Storage|ECA 05]] introduced separately — here they interact. **Replication factor (RF)** is the *data-copy* setting applied through a container or a Prism Central storage policy (RF2 = 1 original + 1 copy; RF3 = 1 original + 2 copies). Cluster metadata replication follows **CFT**, not the per-container data RF. **Cluster fault tolerance (CFT)** is the *cluster* property: the number of simultaneous **node or disk failures the cluster tolerates within its fault domain**. Older course material calls CFT **“redundancy factor”** and labels its two levels RF2/RF3; do not confuse those labels with the container's data RF. CFT 1N/1D tolerates one failure, while CFT 2N/2D tolerates two and requires at least five nodes. Which failures a *guest VM* survives depends on its effective data RF as well as the cluster CFT.

![[03_using-replication-factor-to-protect-against-data-loss.png]]
*Write protection: an acknowledgment comes only after data and metadata replicate.*

The mechanism is the OpLog story from 2.3, now with guarantees: a write synchronously replicates to one or two other nodes' OpLogs, and the host is acknowledged **only after both data and metadata replicate** — so data exists in at least two independent locations, with **no battery dependence**; data is safe even through a complete datacenter outage. After a node/CVM loss, data is **re-replicated** among the remaining nodes to restore the RF (re-protection).

CFT, meanwhile, is enforced through Zookeeper and metadata copies, and the counts are strict:

> [!important] The CFT/data-RF ledger (memorize the columns)
> - **CFT 1N/1D** (course label **RF2**): 3 Zookeeper instances, 3 metadata copies, **minimum 3 nodes**; supports containers with **RF1 and RF2**.
> - **CFT 2N/2D** (course label **RF3**): 5 Zookeeper instances, 5 metadata copies, **minimum 5 nodes**; supports **RF1, RF2, and RF3**.
> - **Data RF3 on a container requires the cluster to be at CFT 2N/2D.**

The Zookeeper logic is majority-based: with three instances, one can fail and the configuration still has a quorum; with five, two can fail.

## 2.6 Replication Factor 1: one copy, on purpose

**RF1** keeps only the original data — no copies — so it **does not guarantee availability** if a node or disk fails. Why does it exist then? Nutanix recommends RF1 only for applications that **provide their own data protection or HA**, and for write-intensive workloads on **ephemeral data**: AI/ML and big data are the canonical examples. The payoff is better write I/O performance because the replication overhead disappears.

Enabling it is a deliberate two-step dance in Prism Element:

1. **Settings → Data Resiliency → Redundancy State** → tick **"Allow selection of Replication Factor 1 on Storage Containers"** → read and confirm the warning dialog.
2. Create the container: **Storage dashboard → + Storage Container** → name it and pick a pool → **Advanced Settings → Replication Factor dropdown → 1**.

> [!warning] RF1 recommendations and limits
> - Create **one RF1 container per node** (it can hold multiple RF1 vDisks).
> - On **ESXi**, mount the RF1 container on a **single host only** — multi-host mounting is unsupported.
> - Don't enable RF1 containers where the **SSD tier is less than 6% of total cluster capacity**.
> - Rebuild Capacity Reservation and RF1 are mutually exclusive (see 2.9).

## 2.7 Availability domains: block and rack fault tolerance

Data redundancy is half the story; *placement* is the other half. **Availability domains** ensure the redundant copies don't share a fate with the original. Disk and node awareness are **always on**; **block awareness** is best-effort and needs **at least three blocks**; **rack awareness** needs **at least three racks**, and the administrator must define which racks blocks sit in.

**Block fault tolerance (BFT)** comes in two modes: **opt-in** (guaranteed resiliency when the required conditions are met) and **best-effort** (copies stay on the same block when there's insufficient space elsewhere). Metadata block awareness supports RF2 and RF3, with these minimums: **RF2 → 3 blocks with 1 node per block; RF3 → 5 blocks with 1 node per block**. Stargate places the data; Curator issues placement requests to maintain tolerance. A *new* cluster can be block-fault-tolerant immediately if configured for it; an *existing* cluster must be reconfigured, after which Curator moves data over **several scans and potentially hours**.

> [!warning] Best effort means best effort
> BFT data placement is **not guaranteed** — high disk-usage imbalance between blocks can prevent copies from landing on other blocks. Guest VM data copies do go to other blocks (each write keeps two copies in the OpLog), and Cassandra peers are distributed so no two peers share a block (≥ 3 metadata copies, at least half must be available, so a block failure still leaves ≥ 2). Zeus/Zookeeper roles are spread across blocks too.

**Rack fault tolerance** is the same idea one level up: redundant copies land on nodes in **different racks**, so the cluster survives one rack failure at RF2 or two at RF3. It's supported on AHV, ESXi, and Hyper-V. The full resiliency matrix (the asterisk marks the dimension that defines the domain):

| Fault domain | RF | Min nodes | Min blocks | Min racks | Survives simultaneously |
|---|---|---|---|---|---|
| Node | 2 | 3* | 1 | 1 | 1 node or 1 disk |
| Node | 3 | 5* | 2 | 1 | 2 nodes or 2 disks |
| Block | 2 | 3 | 3* | 1 | 1 node, 1 block, or 1 disk |
| Block | 3 | 5 | 5* | 1 | 2 nodes, 2 blocks, or 2 disks |
| Rack | 2 | 3 | 3 | 3* | 1 node, 1 block, 1 rack, or 1 disk |
| Rack | 3 | 5 | 5 | 5* | 2 nodes, 2 blocks, 2 racks, or 2 disks |

Erasure coding works on rack-aware clusters if the minimums above are met — but enabling rack awareness on a cluster with EC-enabled containers forces EC strips to **unpack and re-pack**, temporarily losing (and permanently reducing, depending on initial and final strip sizes) some space savings.

## 2.8 Self-healing: metadata integrity, autopathing, and Smart Rebuild

What happens *when* something fails? Three mechanisms, layered.

**Metadata protection.** Metadata lives in two databases: **global** metadata in Cassandra (strictly consistent, distributed NoSQL) and **local** metadata in **AES DB, based on RocksDB**. Cassandra replicates metadata **to two other nodes by default, up to five copies**. Only after metadata is safely updated does the related extent get written — and each extent synchronously replicates to other nodes' extent stores (a path separate from the OpLog). Every write gets a **checksum stored in its metadata record**; on read, the system recomputes and compares. On mismatch, the extent is marked corrupt, a replica is fetched from a remote node for subsequent requests, and the fabric re-replicates back to the desired RF. With three metadata copies, they map to three consecutive ring nodes; even two node failures leave metadata available (and even two *consecutive* failures just activate the remaining copy).

**Data path redundancy.** AOS components follow a **fail-fast** principle — stop and restart rather than linger half-broken. The showcase is **autopathing**: if a CVM hits an unrecoverable error, its host's storage requests are automatically rerouted to a healthy CVM on another node. Since the cluster has a global namespace and access to all replicas, service continues immediately; if the local CVM stays down for a prolonged period, the data re-replicates to maintain RF.

**Cluster resiliency preference.** During an *upgrade*, a node's CVM going down is planned, not a failure — and rebuilding everything anyway would bloat the cluster with unnecessary copies. **Smart** tells the difference: it restricts unnecessary rebuilds during planned maintenance, rebuilds immediately on genuine failure, and falls back to an immediate rebuild if an upgrade overruns its expected window. **Immediate** never waits.

> [!example] Smart vs Immediate during an upgrade
> With **Smart**, the planned outage is identified as maintenance and unnecessary component rebuilds are restricted, preventing space bloat; if a failure occurs mid-upgrade, rebuilding starts immediately. With **Immediate**, the rebuild starts almost immediately — approximately **60 seconds** after the Stargate of the node being upgraded goes down.

> [!important] Smart Rebuild facts
> - The **Delayed** preference was **deprecated in AOS 6.7** (configurations are converted to Smart).
> - Since **AOS 6.8**, the default is **Smart Rebuild**, configurable from **nCLI and Prism Central**.
> - Prism Central path: **Entities → Hardware → Clusters → cluster → More → Maintenance Resiliency**; unchecking **Smart Rebuild** switches to Immediate.
> - nCLI: `nutanix@cvm$ ncli cluster set-resiliency-preference desired-resiliency-preference=<Smart|Immediate>`

## 2.9 Rebuild Capacity Reservation

Smart Rebuild decides *when* to rebuild; **Rebuild Capacity Reservation** makes sure there's *room* to rebuild. Prism Element lets you reserve storage within the cluster for rebuilding a failed node, block, or rack (whatever your failure domain is). AOS calculates and reserves that space — the **Rebuild Capacity** — and what remains usable is the **Resilient Capacity**: the capacity available after accounting for what a failure-domain rebuild would consume. It depends on the cluster's fault tolerance level and configured failure domain, so RF3/rack-aware clusters reserve more than RF2/node-aware ones.

> [!warning] Requirements and limitations
> - Supported on clusters with **three or more nodes** — **not** on one- and two-node clusters.
> - Check that no **manual container reservation** was previously configured for this purpose before enabling it.
> - The cluster must have a **single (default) storage pool** — don't create additional pools.
> - Total used/consumed capacity must be **less than the Resilient Capacity**; any capacity change ripples through Resilient, Rebuild, Used, and Free capacities.
> - **RF1 and rebuild capacity reservation are mutually exclusive** — in both directions.
> - Don't disable EC, deduplication, or compression after enabling the reservation.
> - The rebuild completes only while fault tolerance is not exceeded, and **cannot complete if replicas are unavailable** (link or disk failures).

## 2.10 Data efficiency: avoid the data, then shrink it

Nutanix's efficiency story is entirely **software** — no ASICs or FPGAs — so improvements arrive as AOS updates. The strategy is ordered: first *avoid creating* unnecessary data (biggest win, fewest resources), then *reduce* what exists. Nutanix enables the avoidance features automatically.

**Thin provisioning** is on by default in **all** containers (and NFS datastores are natively thin). The surprise for storage veterans:

> [!tip] Thin beats thick on Nutanix
> Thin provisioning **outperforms** thick and is recommended for **all workloads** — the opposite of array lore. Exceptions that *require* thick: **Oracle RAC** and **vSphere Fault Tolerance**. AOS supports eager/lazy-zeroed thick VMDKs via the **VAAI NAS reserve-space primitive**; an eager-zeroed thick disk reserves space but writes no data — AOS just acknowledges I/Os and updates metadata. The **storage overprovisioning widget** shows provisioned vs raw (thin savings count toward overall efficiency), and thick-provisioned capacity is visible on the Prism Central **Storage Container Details** page.

**Intelligent cloning** builds on Nutanix snapshots using a **redirect-on-write** algorithm — the most space-efficient disk-sharing technique. Cloning marks the base vDisk read-only, creates the clone read/write, and both share the **same block map**: the operation is **metadata only, zero I/O**, so clones cost almost nothing at creation. Clones of clones work the same way, and there is **no maximum number of clones**. Provisioning can be offloaded via **VAAI, VCAI, and ODX**, or driven by nCLI/REST/Prism.

For everything already written, the **Capacity Optimization Engine (COE)** transforms data — inline as it's written, or post-process as MapReduce jobs — configured at the container with per-VM or per-vDisk granularity.

**Compression** comes in the two flavors the course contrasts:

| | Inline (default) | Post-process |
|---|---|---|
| Trigger | Sequential streams or large I/O (**> 64 KB**) as written, **delay = 0** | Data written uncompressed; eligible after the configured **compression delay** |
| Mechanism | Compresses all incoming write I/O **over 4 KB in the OpLog** | Curator MapReduce framework, cluster-wide, with automatic resource balancing so user I/O isn't starved |

Inline is the recommended setting: it only touches large/sequential writes (no random-write impact), effectively enlarges the SSD tier, lets replication send compressed data (less traffic on the wire), and pairs perfectly with erasure coding. Post-process earns its keep only in specific corners — SQL Server guidance below uses a 60-minute delay. Skip compression for **encrypted or already-compressed data** (images, audio, video).

**Deduplication** is the **Elastic Deduplication Engine**, spanning the extent store and the unified cache — i.e. both the capacity (HDD) and performance (SSD + memory) tiers. Two independent versions: **cache dedup** (in memory, optimizes the read cache) and **capacity dedup** (on HDD).

> [!warning] Dedup prerequisites and mechanics
> - **Capacity dedup is not enabled by default and requires cache dedup to be enabled first.**
> - Fingerprinting: **SHA-1 hash at 8 KB granularity**, computed at **ingest for I/O ≥ 64 KB** (initial writes or OpLog drains) with Intel acceleration; smaller I/O is fingerprinted as a background process. Fingerprints persist in the block's metadata.
> - Curator's MapReduce pass removes duplicates and low-reference-count fingerprints (minimizing metadata overhead); extent-store dedup prefers **full extents** to limit fragmentation.
> - Recommended for: **base images** (fingerprint manually with `vdisk_manipulator`), **Hyper-V P2V/V2V** (ODX does a full copy), and cross-container clones (though single containers are preferred). For everything else, **compression usually yields the highest savings — prefer it.**

**Erasure coding (EC-X)** trades a little availability math for a lot of capacity. Instead of full copies, EC-X performs a **parity calculation** and later uses that parity to rebuild lost data — conceptually RAID 4/5/6 across nodes. The workflow the course walks through, starting from an RF2 layout:

1. Curator's **full scan** finds **write-cold extent groups** — data not written or overwritten for **seven days**.
2. **Chronos** distributes and throttles the encoding tasks. Strips are built from extent groups of **different vDisks on different nodes** plus parity — a **3:1 strip** is the worked example.
3. Once strips and parity exist, the **replica extent groups are deleted** — that's the space savings, on top of compression and dedup.

EC-X suits **write-once-read-many** data: Nutanix Objects, backups, archives, file servers, log servers, and (usage-dependent) email; it's *not* for overwrite-intensive workloads or VDI. There's also **inline erasure coding** (nCLI-enabled), which encodes without waiting for write-cold data: strips come from the **same vDisk by default**, or — since **AOS 6.6** — across different vDisks when you need data locality. Use it only for workloads that rarely overwrite; **EC must be enabled on the container before inline EC**, and Nutanix asks you to contact support first.

## 2.11 Storage performance features: ILM, locality, Flash Mode, sharding

With efficiency handled, the module turns to the performance machinery — most of it automatic, but all of it configurable in some way.

**Intelligent Lifecycle Management (ILM)** watches I/O patterns and migrates data between tiers: frequently accessed data **up-migrates** (Stargate's job on access increases), rarely accessed data **down-migrates** (Curator's job on access decay) — and the hottest data is always brought local regardless of tier. The up-migration rule is quoted verbatim in the course:

> [!important] The ILM touch rule
> Up-migration happens at **3 touches for random** or **10 touches for sequential** access within a **10-minute window**, where multiple reads inside a **10-second sampling** interval count as a single touch.

ILM classifies drives into three categories — **DAS-SATA** (HDDs), **SSD-SATA** (SATA SSDs), and **SSD-PCIe** (NVMe, e.g. Intel P4510) — and prefers them in that reverse order: **SSD-PCIe > SSD-SATA > DAS-SATA**.

**Optane tiering** is the cautionary tale. On a flat all-NVMe tier, I/O round-robins across drives, so an Optane SSD receiving only ~¼ of writes and reads gets its latency benefit masked. Tiering Optane *above* other NVMe should fix that — but Nutanix's innovation lab found a regression: **remote Optane reads had higher latency than local non-Optane SSD reads**. The fix was **strict data locality in tiering: UVM data only ever migrates between tiers on the same host node** — never across the network for tier reasons.

**Data locality** is the general principle behind that fix. In traditional shared storage, data sits centrally and the network is always in the path. AOS instead always writes **one copy local** to the VM's node, keeping copies elsewhere; reads of new data never leave the host. When a VM migrates, the destination CVM takes ownership of its vDisks, new writes go local, and old-block reads are forwarded to the source CVM only until **Curator re-localizes the remote data in the background**. Two mechanisms make this concrete: **dynamic data movement** pulls remote data into the local Stargate's unified cache at **4 KB granularity** (subsequent reads served from cache), and **staged data locality** migrates the vDisk's **extent groups into the local extent store** once I/O thresholds are met — deliberately not automatic, so the network isn't wasted on cold data. AES-enabled egroups follow the same horizontal migration.

**Flash Mode** is the manual override: pin a VM's or volume group's data to the **SSD tier** so latency-sensitive workloads can't be hurt by down-migration. Enable it for **VM disks during the VM update workflow** in Prism Element (for VGs, at VG creation); every attached vDisk — and every disk added later — lands on SSD, though you can remove Flash Mode per disk. It is *not* enabled by default for database deployments, and for good reason:

> [!warning] Flash Mode rules of engagement
> - Default cap: **up to 25% of the cluster-wide SSD tier** for Flash Mode VMs/VGs. Exceed it and the system *may* down-migrate, but it first preserves the excess on SSD for a grace period so you can react — by disabling Flash Mode on some VMs/VGs or adding SSDs.
> - Flash Mode can **lower the performance of VMs that don't have it**. Mitigation: enable on the app's **data disks**, disable on **log disks**.
> - Policies only *control down-migration*; they don't cap hot-tier usage — free space can hold more.
> - Not inherited by: cloned VMs/VGs, DR-snapshot restores, remote sites (Metro Availability/Async DR), and disks created by storage vMotion — all need manual re-enabling.
> - Don't combine with **capacity-tier deduplication** (performance-tier dedup is unaffected). **EC parity stays on the HDD tier.**
> - Requires a **single storage pool**; deleting+creating a pool leaves a brief two-pool window where Flash Mode can't be configured. Upgrades **from pre-5.0 AOS with SSD pinning enabled are blocked** — disable pinning first.
> - On all-NVMe clusters, `vUpdate failed: NfsConfigVDisk RPC returned kInvalidValue: 'SSD-SATA' supplied for tier params has no associated disk` is **safe to ignore** — Flash Mode is a no-op where no SSD/HDD tiers exist.

**Single vDisk sharding** solves the opposite problem: one *huge* vDisk (a migrated three-tier monolith) whose I/O can't use a whole cluster's resources. The classic fix would be more threads on one controller; AOS instead runs **multiple controllers with one thread each**, keeping a single-thread guarantee on almost all controller state (shared state behind a custom read/write lock). I/O ranges are distributed across shard controllers **by offset** — and, unusually, ranges are **not tied to their shard**, so the shard count is fully dynamic:

![[03_vdisk-sharding-1.jpg]]
*Without sharding, one controller object serializes a vDisk's I/O; with sharding, a primary fans it out.*

External components still talk to a single **primary controller**, which distributes I/O to the **n shard controllers** that do the work. Shards can be added or removed during the vDisk's lifetime with **no data migrations and no metadata updates** — ranges remap automatically — and because each range is unique, locking stays minimal so performance **scales linearly with controller count**.

Finally, the generational plumbing under it all. **BlockStore + SPDK** (integrated in AOS 5.18) replaced kernel-filesystem I/O with a **user-space filesystem and block management layer** plus SPDK's **lockless, polled-mode, asynchronous user-space NVMe driver** — zero-copy, parallel, no context switches — delivering ultra-low latency, higher performance, and greater host CPU efficiency. Together with AES (up to **2× higher sustained performance**) and NVMe's move from interrupt-based handling to **user-space polling models**, this is what lets HCI absorb SAN workloads and consolidate more databases/VDI per node. The deployment facts:

> [!important] BlockStore/SPDK requirements
> - Install on **AOS 6.1 or later**; BlockStore covers **SAS/SATA SSD and NVMe** devices, **SPDK covers NVMe and Optane** (subject to conditions) and is **auto-enabled when BlockStore is active with NVMe/Optane** and other requirements are met.
> - BlockStore is enabled **only on non-boot flash devices** (anything not in the CVM's RAID boot partition). An all-flash node with only **two flash devices gets no BlockStore**; add one more non-boot flash device to any node and BlockStore enables on it.
> - **SPDK requires the CVM to have at least 48 GB of memory** — a BlockStore-without-SPDK deployment ignores this requirement.

## 2.12 Storage best practices for application workloads

The module closes by translating all of this into per-workload guidance — the table below is the course's own recap for databases, and the notes after it are the exam-flavored details per platform. First, the baseline a database deployment should target:

| Nutanix setting | Value | Rationale |
|---|---|---|
| Number of Nutanix nodes | 3 | Required for replication factor 2 |
| Nutanix storage pool | 1 | Standard AHV practice |
| Container | 1 | Standard for both VM and database data |
| Compression | Enable | Standard practice for space savings |
| Erasure coding | Disable | Not recommended for databases (capacity-constrained exceptions exist) |
| Deduplication | Disable | Not recommended for databases |

**General database practices:** NFS and iSCSI both perform acceptably — use **in-guest iSCSI where Windows Failover Clustering** is involved. Multiple pools/containers add no performance (management reasons only), so use **thin disks** (no advantage to eager-zeroed thick) and inline compression `delay=0`; the web-scale design gives built-in **noisy-neighbor prevention**; use **Nutanix snapshots** for crash-consistent copies that avoid hypervisor stun. Sizing rules: keep the working set in SSD and the database within node capacity; pick a model that fits the **entire database on a single node** (if impossible, ensure ample inter-node bandwidth); use higher-memory models for I/O-heavy loads and a node with **twice the memory of the largest single VM**; keep CVMs in the **vSphere Cluster Root** (not a child resource pool); consider all-flash nodes if the tiering model doesn't fit.

- **SAP**: same baselines — single pool/container, thin disks, inline compression — plus **disable deduplication and erasure coding**.
- **Oracle**: use **all-flash storage**; offload backups/archives to **Nutanix Objects or Files on a separate hybrid cluster** for cost efficiency.
- **SQL Server**: evaluate SQL's own row/page compression (mind licensing); inline compression `delay=0`; **if CVM CPU sits consistently above 80% or the environment is latency-sensitive, switch to a 60-minute compression delay**; no container-level dedup; EC-X only after examining the workload (it suits data rarely written/rewritten); use the fewest containers; size for growth.
- **VDI**: single container and datastore; grow **CVM memory per the sizing tables**. The efficiency mix depends on the delivery method — this table is the course's Citrix guidance:

| Delivery method | Compression | Elastic Dedup Engine | Erasure coding |
|---|---|---|---|
| Full clones | Enable | Enable | Not recommended |
| Citrix MCS | Enable | Not recommended | Not recommended |
| Citrix Provisioning | Enable | Not recommended | Not recommended |

  For **VMware Horizon**: RDSH VMs share a single container/datastore, with a **separate container for App Volumes AppStacks**; dedup only for **full clones and writeable AppStacks**; EC isn't suitable for desktop virtualization; **shadow clones speed logons and prevent boot storms**; one container per use case — provisioning **both full and linked clones? Use two containers**.
- **Containers (Red Hat OpenShift)**: every component stores on **locally attached disks**; the control plane's **etcd expects very low latency writes**; compute-node local disks serve images, ephemeral storage, and build-heavy writes — so pick **write-intensive SSDs or NVMe** (hybrid is fine if the performance layer is write-intensive SSD). Persistent storage comes from **Nutanix CSI → Volumes and/or Files**, or **Objects** for S3-consumers; metrics and logging services also consume persistent storage, so size for them.

## Key takeaways

- **The I/O path is the spine**: Stargate's write characterizer sends bursty random writes to the **OpLog** (sync-replicated, acked on ≥ 2 nodes), sequential writes (**> 1.5 MB outstanding**) and sustained random writes (via **AES**) straight to the extent store; reads come from OpLog, extent store, or unified cache (`(CVM mem − 12 GB) × 0.45`).
- **AOS services**: Stargate = data I/O (fails over after **30 s**), Cassandra = metadata (gossip 1/s; files ≥ **512 KB** become vDisks), Curator = cleanup (**partial hourly, full every 6 h** — only full scans do on-disk dedup), Chronos = scheduling, Zookeeper = config (3 nodes, via Zeus).
- **Resiliency ledger**: CFT 1N/1D (course RF2) → tolerate 1 node, 3 Zookeepers/3 metadata copies/3 nodes minimum, containers RF1–RF2; CFT 2N/2D (course RF3) → 2 simultaneous failures, 5/5/5, containers RF1–RF3.
- **RF1** = original copy only, for self-protecting/ephemeral workloads (AI/ML/big data); enable in **Settings → Data Resiliency**, one container per node, ESXi single-host mount, SSD tier ≥ **6%** of cluster capacity.
- **Availability domains**: disk/node always on; block needs **3 blocks** (RF2) / **5 blocks** (RF3), best-effort; rack needs **3 racks**, admin-defined.
- **Smart Rebuild** (default since AOS 6.8; Delayed deprecated 6.7) distinguishes failure from planned outage; **Immediate** rebuilds after ~**60 s**. **Rebuild Capacity Reservation** (3+ nodes, single pool, no RF1) guarantees space to self-heal.
- **Efficiency order**: avoid (thin, cloning — metadata-only) then reduce (inline compression of **> 4 KB** writes, dedup **SHA-1 @ 8 KB**, EC-X for **7-day write-cold** data) — with workload-specific best practices (EC-X off for DB/VDI, dedup off for databases, 60-min compression delay when CVM CPU > 80%).
- **Performance machinery**: ILM touches (**3 random/10 sequential in 10 min**), strict same-host tiering, data locality (4 KB cache pulls), **Flash Mode** (≤ **25%** of SSD tier, no capacity dedup, single pool), vDisk sharding (dynamic, linear scaling), **BlockStore+SPDK** (user space, non-boot flash only, **48 GB** CVM for SPDK).

## Test yourself

**1. Match the Nutanix AOS services with their descriptions.** *Which service "stores all metadata about the guest VM data stored in a Nutanix datastore, runs on all nodes of the cluster, and has its nodes communicate once a second to keep the database current"?*
- ✅ Cassandra
- ☐ Cerebro
- ☐ Curator
- ☐ Zookeeper

*Cassandra is the distributed metadata store, accessed through Medusa. Cerebro handles replication/DR, Curator runs the MapReduce cleanup scans, and Zookeeper stores cluster configuration (via Zeus).*

**2. What does the Stargate service do?**
- ☐ Stores all metadata about the guest VM data stored in a Nutanix datastore. This service runs on all nodes of the cluster. These nodes communicate with each other once a second and ensure that the state of the database is current on all nodes.
- ✅ Handles all data management and I/O operations and this service runs on every node on the cluster to serve localized I/O.
- ☐ Scans the metadata database and identifies clean-up and optimization tasks that other services and components should perform.
- ☐ Takes the jobs and tasks resulting from a Curator scan and scheduling/throttling tasks among nodes.

*Stargate is the data I/O manager and the hypervisor's main interface (NFS, iSCSI, SMB). The other descriptions belong to Cassandra, Curator, and Chronos, respectively.*

**3. Drag and drop the AOS Services and Storage Components into the respective categories.** *Items: Cassandra, Medusa, Cerebro, Curator, Zookeeper, Extent, Extent Group, OpLog, Unified Cache, Autonomous Extent Store.*
- ✅ **AOS services:** Cassandra, Medusa, Cerebro, Curator, Zookeeper
- ✅ **Storage components:** Extent, Extent Group, OpLog, Unified Cache, Autonomous Extent Store

*The services are the software components running on (some of) the nodes; the storage components are the data constructs of the AOS storage fabric itself.*

**4. Which feature allows a cluster to tolerate the simultaneous failure of two nodes?**
- ☐ Redundancy Factor 2
- ✅ Redundancy Factor 3
- ☐ Redundancy Factor 1
- ☐ Redundancy Factor 4

*The course answer “Redundancy Factor 3” means **CFT 2N/2D** in current terminology: it tolerates two simultaneous node failures and requires at least 5 nodes, 5 Zookeeper instances, and 5 metadata copies. CFT 1N/1D (course “Redundancy Factor 2”) tolerates a single node failure. This cluster setting is distinct from a container's data RF.*

**5. What does the Nutanix platform do when you reserve rebuild capacity?**
- ☐ Reserves CPU resources in order to restart workloads on other nodes in the event of a failure.
- ☐ Replicates VM disks in order to preserve data integrity in the event of a failure.
- ✅ Reserves storage resources in order to rebuild data in the event of a failure.
- ☐ Enables self-healing of VM configuration parameters in the event of a failure.

*Rebuild Capacity Reservation sets aside storage — sized by failure domain and fault tolerance — so a failed node/block/rack can be rebuilt onto the remaining nodes; the capacity left after that allowance is the Resilient Capacity.*

**6. Which feature in Prism Element enables AOS to differentiate between a failure and a planned outage during an upgrade? For planned maintenance, it restricts unnecessary component rebuilds; if a failure occurs, the system immediately starts the rebuild process.**
- ✅ Smart Rebuild
- ☐ Reserve Rebuild Capacity
- ☐ Resilient Capacity
- ☐ System Resiliency

*Smart (the cluster resiliency preference, default since AOS 6.8) suppresses rebuild churn during planned outages but reacts immediately to real failures — unlike Immediate, which rebuilds ~60 seconds after the upgraded node's Stargate goes down.*

**7. Which feature performs a parity calculation for data and then uses this parity to rebuild data in the event of data loss?**
- ☐ Compression
- ☐ Deduplication
- ✅ Erasure Coding
- ☐ Thin Provisioning

*EC-X calculates parity over strips of extent groups spread across nodes (RAID 4/5/6-style); after encoding, the replica extent groups are removed — parity alone can reconstruct any missing block.*

Next chapter: [[Nutanix/AAPM/03_Network_Optimization|03 — Network Optimization]], where the focus shifts from disks to wires.
