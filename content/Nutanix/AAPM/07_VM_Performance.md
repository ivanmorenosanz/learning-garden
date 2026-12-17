---
tags: [nutanix, learning, performance, capacity-planning, gpu]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 8 "Optimizing VM Performance"
---

# Chapter 07 — Optimizing VM Performance

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/06_Flow_Network_Security|06 — Flow Network Security]] · Next: [[Nutanix/AAPM/08_BC_and_DR|08 — BC and DR]]

**In this chapter** we turn from guarding traffic to making workloads fast. [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]] built VMs with the wizard; here you size them properly — CVM and Prism Central resources, vNUMA, GPU passthrough vs vGPU, load-balanced volume groups, multi-queued vNICs. It deepens two tools from [[Nutanix/ECA/09_Performance_Monitoring|ECA 09 — Performance Monitoring]] (capacity planning, VM efficiency profiles), adds the automation that fixes what machine learning finds (**X-Play**), and closes with scriptable provisioning (REST, aCLI, nCLI, PowerShell).

---

## 7.1 Sizing the Controller VM

The **Controller VM (CVM)** runs the Nutanix software and serves every I/O to the hypervisor and all VMs on its host — an undersized CVM throttles everything above it. **Foundation** provisions default vCPUs/memory per platform model; afterwards raise memory with the **1-click Controller VM Memory Upgrade** (Prism Element **Settings → Configure CVM → Target CVM Memory Allocation → Apply**). Minimum CVM configurations by platform:

| Platform category | Minimum CVM configuration |
|---|---|
| VDI | 8 vCPUs, 20 GiB memory |
| Dense storage (min 2 NUMA nodes, HDD ≥ 32 TB or SSD ≥ 48 TB) | 14 vCPUs, 40 GiB memory |
| High performance (RDMA / iSER enabled) | 8–12 vCPUs; 32 GiB (2-socket RDMA), 48 GiB (4-socket RDMA), 64 GiB (iSER) |
| ROBO / Edge virtualization | 6 vCPUs, 20 GiB memory |

> [!important] CVM memory ceiling
> The **web console allocates at most 64 GB** — beyond that, contact **Nutanix Support**. Size the cluster with failover headroom for node failure or maintenance; the course flags **MS SQL Server / MS Exchange** as the workloads where this matters most.

Since **AOS 5.11**, AHV clusters can include **compute-only (CO) nodes** for cases like large-scale Oracle, but they carry strict initial requirements and scaling constraints (engage your Nutanix partner), **cannot benefit from data locality** (standard HCI nodes serve storage from the distributed fabric), and are **not supported for MS Exchange Server — ever**.

## 7.2 Sizing and scaling out Prism Central

A **single Prism Central instance supports up to 12500 VMs**; **scale-out** expands a single-VM deployment to **three VMs** — capacity and resiliency at the cost of maintaining two extra VMs. Preconditions: **gateway reachable, no duplicate IPs, deployment container mounted on the hypervisor hosts**. The procedure (**Infrastructure → Entities → Prism Central Settings → Prism Central Management → Scale out**) shows network, subnet mask and gateway **read-only** — you add a **virtual IP** and the **new PC VM IPs**, then **Expand**.

Each PC VM is **small, large, or x-large**; small has **one vDisk**, large/x-large add **three thin vDisks** that share **Cassandra** metadata (load/throughput only, not real space) — footprint **2.5 TB per PC VM**. That's **six configurations**; the tables carry the exam numbers, including which sizes pre-allocate for the **Atlas Network Controller (ANC)** service:

| VM size | 1-VM instance | Max guest VMs | vDisks/guest VM | Clusters | Nodes | Max vDisks |
|---|---|---|---|---|---|---|
| X-Large (incl. pre-allocated ANC resources) | 14 vCPUs, 62 GB, 2500 GiB | Up to 12500 | 3 | 25 | 500 | 37500 |
| Large | 10 vCPUs, 46 GB, 2500 GiB | Up to 12500 | 3 | 25 | 500 | 37500 |
| Small | 6 vCPUs, 28 GB, 500 GiB | Up to 2500 | 3 | 10 | 200 | 7500 |
| X-Small | 4 vCPUs, 18 GB, 100 GiB | 500 | 3 | 3 | 50 | 1500 |

| VM size | 3-VM instance | Max guest VMs | vDisks/guest VM | Clusters | Nodes | Max vDisks |
|---|---|---|---|---|---|---|
| X-Large (incl. pre-allocated ANC resources) | 42 vCPUs, 186 GB, 7500 GiB | 25000 | 3 | 300 | 1000 | 75000 |
| Large | 30 vCPUs, 138 GB, 7500 GiB | 25000 | 3 | 300 | 1000 | 75000 |
| Small | 18 vCPUs, 84 GB, 1500 GiB | 5000 | 3 | 20 | 400 | 15000 |

> [!info] Scale-out fine print
> **X-Small cannot scale out**; from **pc.2024.1** the cluster maximum is **300**. No scaling out a PC **not registered with its hosting Prism Element** if portfolio products (Nutanix DR, Self-Service, …) are enabled. Minimum AOS: **6.6 (STS) / 6.5.3.1 (LTS)**; **non-AOS (ESXi, Hyper-V) unsupported** for pc.2022.9+. Per instance: **25 categories, max 50 values each**. **Large/X-Large unsupported** when PC doesn't manage the AOS cluster it's installed on, or for **manual installs on any hypervisor**.

## 7.3 NUMA architecture and enabling vNUMA

In a **NUMA** topology, memory access time depends on where memory sits relative to the processor — memory local to a processor is reached faster than nonlocal memory, so optimal utilization draws **CPU and memory from the same physical NUMA node**. The rule: **match the VM's virtual hardware topology to the physical hardware topology**.

![[08_numa-new.png]]

**vNUMA** (AHV-supported, enabled at VM create/modify) optimizes memory performance for VMs needing **more vCPUs or memory than a single physical NUMA node holds**: create multiple **vNUMA nodes**, each with its own vCPUs and virtual RAM, mapped onto physical NUMA nodes — the vCPUs then **intelligently determine memory latency (high or low)**, and low latency within the vNUMA node stays low within the physical node. From a CVM, check each AHV host with `hostssh "numactl --hardware"`, then create with `acli vm.create <name> num_vcpus=x num_cores_per_vcpu=x memory=xG num_vnuma_nodes=x` or modify with `acli vm.update <vm_name> num_vnuma_nodes=x`.

> [!example] `acli vm.create test_vm num_vcpus=20 memory=150G num_vnuma_nodes=2` → **2 vNUMA nodes, 10 vCPUs + 75 GB each** — each landing on one physical NUMA node.

## 7.4 GPUs on AHV — passthrough, vGPU, live migration

AHV fully supports NVIDIA's virtual GPU software editions. Features: **multiple vGPU instances per VM**; **live migration of GPU-accelerated VMs** within the cluster **without downtime** (killing the planning/testing/scheduling normally needed before lifecycle maintenance); ray-tracing **RTX 6000 / RTX 8000**; **AHV-compatible NVIDIA host drivers** on the Nutanix support site, matched per AOS version. On NVIDIA GPUs, AHV supports **OpenGL, WebGL and DirectX**.

**GPU passthrough** gives one VM the card **1:1** — one VM per GPU at a time, though nodes can hold several cards:

> [!important] Passthrough limits
> AHV assigns **up to 16 GPUs to a single VM** — competing hypervisors permit **only 1**. Default is **graphics mode** (no label); **compute mode** appends `compute` to the model name. Passthrough also serves **compute offloading** — GPUs assigned for processing, not pixels.

**vGPU** is the density answer for VDI-scale fleets: **NVIDIA vGPU software splits one card among multiple users**, each VM taking a **vGPU profile** that caps displays and resolution — knowing your cards and profiles gives the **maximum density per host**. Rare demanding workloads can take **multiple vGPU profiles on one VM** (NVIDIA Grid cards are the supported family).

> [!important] Live-migration rules
> Supported from **AOS 5.18.1 with NVIDIA Virtual GPU software 10.1 (440.53)**; during migration **the GPU keeps running while the VM moves in the background**; works for **single or multiple vGPUs — never passthrough**. Cross-cluster moves: **Migrate Across Clusters** from the PC VMs dashboard **Actions** menu.

**Adding multiple vGPUs**: PC VMs dashboard (**Infrastructure → Entities → Compute & Storage**) → **Actions → Update → Resources → Add GPU** → pick **vGPU or Passthrough** → **Add**. The **GPU license is greyed out**, the **vGPU instance and profile are auto-selected**, and additional vGPUs must be **the same type**.

## 7.5 Scaling VM storage — VGLB and vDisk sharding

High-I/O applications such as databases exploit **AHV turbo mode** and **Volume Group load balancing (VGLB)**: AHV provides **I/O streams through multiple CVMs**, beating any single node's throughput. Enable with `acli vg.create vg_name load_balance_vm_attachments=true` (or `vg.update` afterwards).

> [!warning] Detach before you rebalance
> Modifying an **existing** VG requires **detaching all attached VMs first**. Verify with `acli vg.get vg_name`: `load_balance_vm_attachments` reads `True` when enabled and **doesn't appear at all** when disabled.

![[08_load-balancing-of-vdisks-in-a-vg.png]]

A load-balanced VG lets the **guest VM communicate directly with each CVM hosting a vDisk**, and **each vDisk is served by a single CVM** — so create **more than one vDisk per file system and stripe at the OS level** to actually spread the workload and prevent bottlenecks.

> [!important] VGLB defaults and limits
> **Disabled by default** for VGs **directly attached** to VMs; **enabled by default** for VGs attached **via a data services IP**. A web-console **clone does not inherit load balancing** — set `load_balance_vm_attachments=true` again via aCLI/REST. **Max 10 load-balanced VGs per guest VM**; Linux guests need **SCSI device timeout 60 seconds**.

Single-vDisk giants used to suffer because Stargate's **vDisk controller** processed I/O **single-threaded**. **AOS 6.1 vDisk sharding** fixed that: a primary controller now distributes requests across **multiple shard vDisk controllers** — single-vDisk access spread across multiple threads, consistent high performance for traditional applications.

![[08_vdisk-sharding-1.jpg]]

## 7.6 Nutanix Volumes and the iSCSI data services IP

**Nutanix Volumes** serves workloads that can't virtualize (locally installed peripheral adaptors, high socket-count compute, licensing constraints) but want HA, scalable storage: **block-level iSCSI for physical servers**, exporting cluster storage to **Oracle (incl. RAC), MS SQL Server and IBM Db2 outside the cluster**, with dynamic load balancing, LUN resizing and simplified cloning. Storage is carved into **volume groups (VGs)** — one or more disks in a container — and **any hypervisor** can consume Volumes over iSCSI.

The **iSCSI data services IP (DSIP)** makes external iSCSI sane: it is the **target discovery portal and initial connection point** — clients log into one address instead of knowing CVM IPs, and the platform performs an **iSCSI logon redirect to a healthy Stargate**. The DSIP is owned by **one CVM at a time (the iSCSI leader)**; if that owner fails (an AOS upgrade, say), the **address moves to another healthy CVM** — always reachable. After login, the session **hands off directly to the CVM owning the VG**, and **heuristics** balance client connectivity evenly by target ownership — **all CVMs eligible, including new ones from cluster expansion** (practical, not necessarily optimal, as the course admits). The preferred method **does not use MPIO**: the DSIP load-balances storage requests, **optimizes paths to prevent bottlenecks**, and **eliminates multipathing services such as Microsoft MPIO**.

> [!tip] DSIP placement
> Set **once per cluster**, changeable via Prism Element **Settings → Cluster Details** (with cluster name, FQDN, Virtual IP, optional **Retain Deleted VMs**; the page also shows cluster UUID, cluster ID, incarnation ID, subnet, encryption state). Must be **in the same subnet as the CVM `eth0` IPs**; also used cluster-wide by **Nutanix Files**; **never** point clients at individual CVM IPs.

**Volume Group virtual targets** redirect **per target**: a single VG can **export multiple iSCSI targets redirected to different CVMs** — after logon the client hits a different CVM per virtual target (**shared LUNs: all clients redirect to the same CVM** per target). Names concatenate VG name + target letter — **VG1 VTB** = Volume Group 1, virtual target (vDisk) B; a target is a VG or a subset.

> [!important] 32
> A VG can have **up to 32 virtual targets** — how high-performance VMs read/write multiple vDisks simultaneously across **the combined bandwidth of all CVMs**. With **32+ vDisks the client still sees 32 targets**. Acropolis block services uses **ADS** to balance sessions of the externally visible iSCSI targets.

## 7.7 Configuring iSCSI clients — Windows and Linux

**Windows**: (1) **iSCSI Initiator Properties → Discovery → Discover Portal**, add the **DSIP**, connect the Volumes target on the **Targets** tab; (2) **CHAP** — **one-way** (target authenticates the client) or **mutual** (both), Volumes supports both: select target → **Properties**, leave **Enable CHAP log on unchecked**, keep the default initiator name, enter the **Target Secret**, tick **Perform mutual authentication**; (3) optionally take the **IQN** from **Configuration → Initiator Name** to use instead of an IP.

> [!tip] CHAP secrets and digests
> Set the secret on the Nutanix side **first** (Prism's **Updating Volume Group** dialog), then the client. Digests: default **MD5**; **CentOS 8+** clients also support **SHA1 and SHA256** (introduced **AOS 6.1**) — recommended, and important for **FIPS** compliance.

**Linux**: ensure the iSCSI service runs (`sudo /etc/init.d/iscsi status` RHEL 6.0; `sudo service iscsid status` RHEL 6.7), then discover on the default port:

`sudo /sbin/iscsiadm --mode discovery --type sendtargets --portal data_services_IP_address:3260`

Output reads `external_data_services_IP_address:3260, 1 iqn_name` — that IQN is the Volumes target. With **> 32 vDisks** the initiator connects to all via virtual targets (`lsscsi` lists every vDisk). For **mutual CHAP**, read the initiator (`sudo cat /etc/iscsi/initiatorname.iscsi`), then fill the **CHAP SETTINGS** section of the `.conf` file with the initiator IQN + password and the target IQN username/password from Prism Element.

> [!warning] Every initiator IQN must be unique — duplicates misbehave; after changing one, restart the service (`sudo /etc/init.d/iscsi restart`).

## 7.8 VirtIO-net multi-queue — VM network tuning

The one big network dial is **vNIC queue count**. **VirtIO-net multi-queue** lets **Receive Side Scaling (RSS)** distribute an app's many distinct streams across **multiple vNIC DMA rings** — RX buffer space grows by the queue count (N), and most guest OSes **pin each ring to a vCPU**, achieving **N-way parallelism in RX processing**. Biggest beneficiaries: VMs with **large packets**, **many concurrent connections**, traffic **VM↔VM (same host or across), VM↔host, VM→external**, and **high vNIC RX drop rates** when CPU contention is *not* the cause.

> [!warning] Queues **beyond the vCPU count buy no extra parallelism**, and the VM must be **shut down** for the update.

From the CVM: (1) `acli vm.list` for the exact name; (2) `acli vm.nic_get VM-name` for the MAC and current queues; (3) `acli vm.get VM-name | grep num_vcpus` — your ceiling; (4) `acli vm.shutdown VM-name`; (5) `acli vm.nic_update VM-name vNIC-MAC-address queues=N`; (6) `acli vm.on VM-name`; (7) check the guest OS docs for extra multi-queue steps; (8) monitor that the gain arrives **without vCPU usage spiking** — otherwise contact Nutanix Support.

## 7.9 Resource planning — scenarios and the capacity runway

PC's license-based analytics include a **90-day trial of all NCM Intelligent Operations features**. Forecasting watches **three resources — storage, CPU, memory** — and renders history plus the **capacity runway**: days before resources are fully consumed, computed by the **X-FIT algorithms**. NCM **starts with 90 days of Prism Element history**, keeps collecting, and **retains datapoints longer than Prism Element**. When reclamation isn't enough, planning makes **node-based recommendations** — ask for a 180-day runway and NCM calculates the number, type and configuration of nodes to deliver it. Find it at **Intelligent Operations → Entities → Planning** (Scenarios + Capacity Runway tabs) — the dashboard [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] introduced, now with operational depth.

**Scenarios** are what-if models — *how many new VMs fit? can a new database server land in a month? what if I remove VMs or nodes?* — answered by applying **industry-standard consumption patterns** over current consumption. **New Scenario**: the left pane picks a **new/existing cluster**, **target runway 1–12 months**, **vendor type**, and optionally **reserves capacity** before analysis (default: **all** capacity used). **Add/Adjust** adds workloads — **SQL server, VMs, VDI, Splunk, Xen App, Change in Demand**, multiples allowed. The **Overall Runway** chart reads **red** (insufficient) or **blue** (sufficient; a new cluster starts red). Fix red with **Recommend**, which auto-analyzes and adds node models — **active only when at least one resource is red** — or add resources manually, then **Save Scenario**. New versus ECA: multi-cluster environments can **switch one scenario across clusters** to compare impact, with **intelligent guidance on the best cluster** for the workload.

**Capacity Runway** lists registered **Nutanix and non-Nutanix** clusters — name, runway days, CPU/memory/storage runway. Clicking a cluster opens its **Capacity** tab (current + historical usage, plus **Optimize Resource** recommendations).

> [!tip] Ignore Time Window
> **Set Ignore Time Window** excises **one-time intentional activity** from the CPU/memory/storage time series so it doesn't distort the runway — takes **a couple of hours** to apply; **multiple windows per cluster** allowed. **Plan Resources → Get Started** jumps into the scenario editor.

**Capacity Configurations** (**Entities → Operations Settings**): reserve capacity for failure with **Auto Detect** (accounts for a node failure in runway estimates) or **None**, plus **reserve-capacity percentages per resource** — `10` for CPU subtracts 10% of available CPU before analysis.

> [!important] Runway data requirements (same numbers as ECA 09)
> **Minimum 21 days of data** for baseline estimates (~**1 day after registration** before data appears); **90-day** seasonality check with **up to 365 days** of history if a pattern is found; **rebuild capacity reservation** supported; non-Nutanix clusters show the **vCenter datastores dashboard only with ≥ 1 vCenter registered**.

## 7.10 Rightsizing — machine learning finds the waste

Prism Central's ML analyzes usage over time through four tools: **VM rightsizing**, **anomaly detection** (usage outside the learned VM baseline), **smart alerts** (fire on recorded anomalies), and **efficiency reports**. The **VM Efficiency widget** on the Intelligent Operations dashboard counts inefficient VMs by category — the course example: **two inactive, two overprovisioned** — and links to the **VMs dashboard List tab** (efficiency status **and reason**, project, owner, cluster). [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] showed these profiles as report views and [[Nutanix/ECA/12_Performance_Troubleshooting|ECA 12 — Performance Troubleshooting]] used them for diagnosis; the full thresholds:

| Profile | Trigger conditions | Remedy |
|---|---|---|
| **Bully** | For **over an hour**: CPU ready time > 5%; memory swap rate > 0 Kbps; host I/O Stargate CPU usage > 85% | Consumes too many resources, starves other VMs — analyze whether misbehaving or needing more resources |
| **Constrained** | Baseline over **past 21 days**: CPU usage > 90% (moderate) / 95% (severe); CPU ready > 5% / 10%; memory usage > 90% / 95%; memory swap rate > 0 Kbps (no moderate value) | Not enough resources for demand — **resize (increase)** |
| **Over-provisioned** | Over **past 21 days**: CPU usage < 50% (moderate) / < 20% (severe) with CPU ready < 5%; memory usage < 50% / < 20% with swap rate = 0 Kbps | Oversized, wasting resources — **resize (decrease)** |
| **Inactive** | **Dead**: powered off ≥ 21 days; **Zombie**: very few read/write IOs and minimal network traffic every day for the past 21 days | **Delete** dead and zombie VMs |

## 7.11 X-Play — automating the fix

**X-Play** ("CrossPlay") is Prism's built-in **low-code/no-code automation** — IFTTT for Nutanix: set a **trigger**, define one or more **actions**, save and enable. Trigger types: **Alert** (any out-of-the-box or custom alert policy, including X-FIT-generated), **Alerts Matching Criteria**, **Event**, **Manual** (entity type VM/cluster/host, fired from the **Explore** view — also the safe way to test a playbook), **Time**, **Webhook** (POST to the URL). Actions each carry one logical operation, chainable in sequences (power off a VM, then email someone): **VM, alert, report, communication** types, plus **PowerShell/SSH** for existing scripts, **REST** for your APIs, and a **wait** step for maintenance windows or manual approval.

> [!example] The constrained-memory playbook
> X-FIT flags memory-constrained VMs. Manually: snapshot each, add ~1 GB, notify the owner — every time it recurs. Instead, trigger on the out-of-the-box **"VM Memory Constrained"** alert policy and let the playbook **snapshot the VM, add memory, resolve the alert, send the email** — automatic remediation, zero code.

## 7.12 Application discovery and monitoring

**Application discovery** (**disabled by default**) identifies apps across chosen clusters, **which VM each runs in and which ports it uses**, publishing to an internal database reachable via **external API call** — works in **Nutanix, vCenter-managed, or mixed** environments. Know what leaves the building: VM traffic stats go to a **SaaS-like cloud service** — **network flow data (source IP, destination IP, destination port, protocol, packet count, byte count)** plus **VM data (cluster UUID, source VM name, UUID, VLAN ID, IP addresses)**.

Enabling is a wizard at **Entities → Discovery**: the **Welcome** page makes you tick **"I have increased the PC VM's memory and vCPUs"** before **Enable App Discovery** (§7.2 sizing, made mandatory); **Cloud Connection** takes an **API key + key authentication values**; **Select Clusters → Discover Apps**; results land on the dashboard or prompt a **24-hour** retry. The dashboard tabs: **Summary** (widgets: total app instances, monitored clusters, discovery policies, active/inactive status; top apps and ports by instances); **Discovered Apps** (default list); **Published Apps** — *published* = **made available to the API** (data copied to the internal DB), *identified* = **VM known and ports mapped**; **Policies** (define app types; **New Policy**; **Actions → Enable/Disable/Delete**); **App Relationships** (**top 20** apps by communicating entities); **Monitored Clusters**; **Alerts** (filtered).

**Application monitoring** gives the single pane of glass over **app + infrastructure data** via **Nutanix and third-party collectors**, correlating app instances with virtual infrastructure — for exactly two apps: **MS SQL Server** and **VMware vCenter Server**. At **Entities → Monitoring Configurations**, first visit shows a Welcome page — **Get Started** enables it (blank until configured). **Configure New Instance**: name + entity type; first time an **Enable** button **provisions instance monitoring**; then host IP, port, admin credentials — **vCenter only**: the **historical data collection interval, which must be the smallest interval enabled in vCenter** — **Test Connection**, **Save**; collection takes a few minutes, ending in a **SQL Server / vCenter Configuration Successful** screen (optional link: enable app discovery for those clusters). The summary view lists instance name, type, **data provider**, health status, with **Update/Delete** under Actions. Details pages differ:

- **SQL Server**: **Summary** (four widgets — cluster, capacity/performance metrics, alerts, anomalies); **Alerts** / **Events** (filtered); **Databases** (per-DB details, four rolling-interval graphs); **Queries** (statements with **Execution Count, Last Execution Duration, Query text**); **Metrics**.
- **vCenter**: **Summary** (Properties widget — VMs, clusters, nodes managed + alerts); **Alerts** (filtered); **Clusters Monitored**.

## 7.13 Provisioning VMs without the wizard

[[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04]] used the Prism wizard; the advanced admin scripts it. **The REST API exposes every capability and data point of the Prism UI** — HTTP requests query and reconfigure the cluster, responses return as **JSON**. Three public versions, and *which console each speaks to* is exam bait:

| API version | Endpoint |
|---|---|
| v1.0 | **Prism Element only** |
| v2.0 | **Prism Element only** |
| v3.0 | **Prism Central only** |

Creating a VM is a **POST to the Prism Central IP** whose `body` carries the spec — required parameters **`num_vcpus_per_socket`**, **`memory_size_mib`**, **`name`**, **`cluster_reference`**. In Postman: prepare a JSON spec (**image UUIDs, network UUID, target cluster**), POST to `http://<PC IP>:9440/api/nutanix/v3/vms`, paste the `fresh_vm.json` body, **Send**, verify the returned spec and metadata — the VM appears on the PC VMs dashboard.

**aCLI** manages hosts, networks, snapshots and VMs (SSH to a CVM, type `acli`). Its showcase is **UEFI boot** — the BIOS successor (larger drives, faster boot, more security): UEFI VMs **boot faster, avoid legacy option ROM address constraints, include robust reliability and fault management, use UEFI drivers**, and need an **empty vDisk** first:

- `acli vm.create vm-name uefi_boot=true`
- `acli vm.create vm-name uefi_boot=true nvram_container=NutanixManagementShare` — UEFI firmware and variables live in an **NVRAM container**; pick its location here. Nutanix recommends a container with **at least RF2** so the VM survives node failure; when moving it, **clear the UEFI configuration** and update `nvram_container`.

**nCLI** manages almost all cluster operations from **your local machine (preferred)** or any CVM — e.g. `ncli> virtualmachine {} [="name"] [="id"] [="host_id"]` for VM stats. **PowerShell cmdlets (POSH)** mirror the entire platform — anything the GUI can do, REST and POSH can do: alerts, authentication, backup/DR, clusters, containers, disks, VMs and hosts, remote sites, multi-cluster, storage pools, SNMP. **Cmdlets 2.0** adds detailed **Prism Central** cmdlets, downloadable from the Prism UI:

`PS C:\> New-VM -Name testvm1 -ClusterName mycluster -NumVcpus 1 -MemoryMb 500 | Wait-Task`

## Key takeaways

- **Sizing**: CVM platform minimums (VDI 8 vCPU/20 GiB, dense storage 14/40, RDMA 8–12 with 32–64 GiB, ROBO 6/20), upgrade **caps at 64 GB**, CO nodes never run Exchange; PC single instance up to **12500 VMs** expandable to **three**, X-Small (4 vCPU/18 GB/500 VMs) up to 3-VM X-Large (42 vCPU/186 GB, **25000 VMs/300 clusters/1000 nodes**), **X-Small can't scale out**.
- **vNUMA** for VMs bigger than one physical NUMA node: `num_vnuma_nodes=x` after `hostssh "numactl --hardware"`.
- **GPU**: passthrough 1:1 but **16 GPUs/VM** (others: 1); **live migration = AOS 5.18.1 + NVIDIA vGPU 10.1 (440.53), vGPU only — never passthrough**.
- **Storage**: VGLB (`load_balance_vm_attachments=true`, **detach VMs first**, off by default direct / on via DSIP, **max 10 VGs/VM**, SCSI timeout **60 s**); **vDisk sharding (AOS 6.1)**; **32 virtual targets** max behind the **DSIP** (leader-owned, floats on failure, no MPIO).
- **Network**: multi-queue VirtIO-net = RSS **N-way parallelism capped at vCPU count**, via `vm.nic_update ... queues=N` on a shut-down VM.
- **Planning**: scenarios (runway **1–12 months**, six workload types, **Recommend only when red**); runway needs **21 days** baseline, **90-day** seasonality, **365 days** max history; **Auto Detect** reserves for node failure.
- **Rightsizing**: bully = ready > 5%, swap > 0, Stargate CPU > 85% **for over an hour**; constrained/overprovisioned over **21 days** (90/95% and 50/20%); inactive = dead or zombie.
- **X-Play** = trigger + actions, no code; six trigger types; actions include PowerShell/SSH/REST and **wait**.
- **Apps**: discovery ships flow + VM data to a cloud service (off by default); monitoring = **SQL Server and vCenter** only, vCenter interval = its **smallest enabled**.
- **Scripting**: REST **v3.0 = PC only** (`POST :9440/api/nutanix/v3/vms`); UEFI via aCLI + RF2 NVRAM container; POSH mirrors the GUI.

## Test yourself (course knowledge checks)

1. **What is the maximum amount of memory that you can allocate when expanding the size of a CVM?**
   - ☐ Only Nutanix Support can allocate memory to a CVM, this operation cannot be performed via the web console or CLI.
   - ☐ Up to 128 GiB via Prism; to allocate more than 64 GiB, contact Nutanix Support.
   - ✅ Up to 64 GiB via Prism; to allocate more than 64 GiB, contact Nutanix Support.
   - ☐ CVM memory is allocated at the time of cluster deployment and cannot be changed.

   *Prism's 1-click CVM Memory Upgrade tops out at **64 GB** — the operation is doable from the web console; only beyond 64 GB is it a Nutanix Support job.*

2. **What does a Prism Central instance consist of?**
   - ☐ Only a single VM, which can be small, large, or x-large.
   - ✅ One to three VMs, each of which can be small, large, or x-large.
   - ☐ Two VMs, one which hosts Prism services with the second acting as a backup.
   - ☐ One to five VMs, each of which can be small, large, or x-large.

   *Scale-out expands a single-VM PC to **three VMs** — one is the floor, three the ceiling, each small/large/x-large (X-Small is single-VM only).*

3. **Refer to the exhibit** *(the NUMA architecture diagram from §7.3 — a processor block on the left with its attached memory)*. **What node type does the highlighted block on the left represent?**
   - ☐ A compute-only node
   - ☐ A storage-only node
   - ☐ A RAID node
   - ✅ A NUMA node

   *A NUMA node = a processor with its local memory — fast to reach, unlike another node's memory; vNUMA maps oversized VMs onto multiple such blocks.*

4. **An administrator has a GPU-enabled VM that they want to migrate from one cluster to another. What tools/features are available for them to do this?**
   - ☐ In Prism Central, on the VMs dashboard, run a Playbook from the Actions menu to reallocate the VM from one cluster to another.
   - ✅ In Prism Central, on the VMs dashboard, use the Migrate Across Clusters option from the Actions menu.
   - ☐ In Prism Central, install NGT on the VM and use Guest Tools to perform a cross-cluster live migration.
   - ☐ In Prism Central, assign a category to the VM and then use the category to manage VM cluster assignment.

   *Cross-cluster live migration is a VMs dashboard **Actions**-menu feature — it works with vGPU VMs, since live migration supports single or multiple vGPUs (never passthrough).*

5. **An administrator must assess whether a cluster can support new, resource-intensive workloads — is existing capacity sufficient, or must the cluster be expanded? Which feature in Prism Central supports this?**
   - ☐ Analysis and Charts
   - ☐ Reports
   - ✅ Capacity Runway
   - ☐ Scenario

   *Capacity Runway = days remaining per cluster resource — what the **existing** cluster can still absorb; scenarios model hypothetical futures instead.*

6. **The VM Efficiency widget in Prism Central displays 2 VMs as bully VMs. What does this mean?**
   - ✅ VMs have consumed too many resources and has caused other VMs to starve. Helps analyze if the VMs are misbehaving or need additional resources.
   - ☐ VMs do not have enough resources for the demand and can lead to performance bottlenecks.
   - ☐ VMs are wasting resources which are not needed.
   - ☐ VMs have very few read/write Ios and minimal network traffic for the past 21 days.

   *A bully = ready > 5%, swap > 0 Kbps, or Stargate CPU > 85% **for over an hour** — a resource hog starving neighbors. "Not enough resources" is constrained, "wasting" is overprovisioned, "few IOs" is a zombie.*

7. **What is Nutanix X-Play?**
   - ☐ Streamlines applications across infrastructure for both the private and public clouds.
   - ✅ Automates routine tasks by defining triggers and actions.
   - ☐ Unifies cloud security operations for workloads and data on any cloud type while automating incident response with intelligent analysis and regulatory compliance.
   - ☐ Identifies security gaps and gains actionable insights to elevate data security posture.

   *X-Play = the low-code/no-code automation engine — a trigger (alert, criteria, event, manual, time, webhook) plus a chain of actions, no code required, as the constrained-memory playbook shows.*

---

Next chapter: [[Nutanix/AAPM/08_BC_and_DR|08 — BC and DR]], where performance gives way to survival.
