---
tags: [nutanix, learning, hci, prism, cluster-architecture]
created: 2026-11-18
updated: 2026-11-24
source:
  - Nutanix University — NHCF learning path, Course 1 "Fundamental Nutanix Concepts" (NHCF-SPO-750-001)
---

# Chapter 01 — Fundamental Nutanix Concepts

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Next: [[Nutanix/NHCF/02_Storage_Fundamentals|02 — Storage Fundamentals]]

**In this chapter** we start at zero: what Nutanix is, what it replaced (the three-tier datacenter), and why hyperconvergence changed the economics of IT. Then we walk the whole management surface — Prism Element and Prism Central, the cluster's identity card, the Pulse telemetry link to Nutanix Support, and the Support & Insights Portal at the far end. This is the entry ramp to the vault's deeper ECA track — wherever a topic feels brief here, [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01 — The Nutanix Platform & Prism]] covers the same ground in more depth.

---

## 1.1 What is Nutanix?

**Nutanix** is a software company with a **unified platform to run applications and manage data across on-premises datacenters, public clouds, and edge locations**. It converges **compute, storage, and virtualization** — multiple hypervisors — into one platform: public-cloud simplicity with private-infrastructure performance and security, centralizing management, operations, and business continuity. It runs on **industry-standard servers** (**Intel x86 or IBM Power**, **flash SSDs and HDDs**) and is **hardware-agnostic** (Dell, Lenovo, Cisco UCS, HPE ProLiant, …): start small, **scale one node at a time**, up to the size of the hypervisor cluster, with hardware platforms to fit varying compute and storage needs.

## 1.2 From three-tier architecture to hyperconverged infrastructure

The "before" picture explains the "after." **Traditional three-tier (legacy) infrastructure** — separate servers, storage, and storage networks — creates **silos**: every initiative needs **approval from multiple teams**, IT needs are predicted **three to five years in advance**, and lock-in and licensing costs break budgets. IT wants public-cloud speed on-premises (**AWS, Azure, GCP**); the web giants that hit these limits first built **distributed systems**, and engineers from those companies realized the idea sold beyond the web — **Hyperconverged Infrastructure (HCI)** was born. (The shared foundation is **virtualization**: a **hypervisor** carves one physical server into many **VMs**, each with its own OS.)

**HCI is essentially a conglomeration of servers (for compute and storage) and a hypervisor.** Each **node** joins a cluster providing capacity and resiliency, with all software-based storage constructs — including data protection — distributed across the cluster. Hardware is interchangeable if it supports the workloads; nodes scale by CPU/RAM/storage, optionally with **GPUs**; **all nodes include flash**, with **all-flash nodes** for maximum I/O throughput and minimum latency; and one **management plane** replaces the separate consoles for servers, storage, storage networks, and virtualization.

> [!important] No more forklift upgrades
> HCI kills the **forklift upgrade every three to five years**. To retire a node: **add the new node and let it integrate**, then tell the admin console the old one is leaving — the cluster **evacuates it and severs its connection**, and you pull it from the rack. **No manual migration, no downtime.** Growth is the same in reverse — just add nodes: a **fractional consumption model**, buy what you need now, add a node when needs grow.

## 1.3 The benefits of HCI — three families

The course groups HCI's benefits into three families:

| Family | What it means |
|---|---|
| **Agile operations** | **Integrated full-stack installer**; **automated deployment at multiple geographically distributed sites simultaneously**; **linear, predictable scaling** (data **redistributes as nodes are added**); **full-stack upgrades — firmware through HCI and hypervisor — from anywhere, without downtime**; one single-UI platform managed as a unified cloud |
| **Sustained innovation** | Team focus shifts **from maintenance and manual processes to innovation**; traditionally manual processes automate easily; **hybrid cloud easy to implement** without compromising either side |
| **Optimized economics** | Dynamic scaling with business needs; integration with public clouds; **cloud economics for your private cloud**; **subscription-based licensing** on **OpEx** budget — no vendor lock-in |

## 1.4 The product portfolio — and the core three

Nutanix ships **five solution packages** bundling its management, operations, security, and business continuity technologies:

- **Nutanix Cloud Infrastructure (NCI)** — AOS Storage, AHV Virtualization, Nutanix Disaster Recovery, Flow Network Security, Nutanix Cloud Clusters (**NC2**).
- **Nutanix Cloud Manager (NCM)** — Intelligent Operations (formerly Prism Pro/Ultimate), Self Service (formerly Calm), Cost Governance (formerly Beam), Nutanix Security Central.
- **Nutanix Unified Storage (NUS)** — Files Storage, Volumes Block Storage, Objects Storage, Nutanix Data Lens.
- **Nutanix Database Service (NDB)** — formerly Era: database provisioning, patching, cloning, lifecycle automation.
- **Nutanix End User Computing (EUC)** — the category for running VDI/DaaS workloads on Nutanix.

Three products form the core, part of **every NCI license tier**. **AOS Storage** — scalable, resilient, high-performance **distributed storage** for all workloads, eliminating separate **SAN and NAS**: local access to **NVMe and Optane** keeps bandwidth high and latency low; distributed algorithms protect data from **bit rot and hardware failure to physical theft and total site failure**. **AHV** — included **with no additional licensing cost**, hardened for enterprise security, with **intelligent VM placement, live migration, hypervisor conversion, and cross-hypervisor HA**; one-console ease, **native security** (factory-applied best practices, network microsegmentation, built-in configuration audit and remediation), **low operational costs** (better TCO). **Prism** — the whole environment from a **single console**, application-centric, with **RBAC** and **REST APIs**: **1-click simplicity**, zero-code automated operations, and cost/resource optimization — it learns real-time VM performance behavior, detects anomalies, and shows all infrastructure costs in one place.

## 1.5 Prism: one pane of glass, two faces

**Prism** is part of every Nutanix deployment — central administrator access to configure, monitor, and manage virtual environments from one solution, using machine learning to turn system data into actionable insights. It has **two core components**, and knowing which answers which question is this track's first exam skill.

![[01m01_Getting Started with.png]]
*Nutanix Prism and its components.*

| | **Prism Element (PE)** | **Prism Central (PC)** |
|---|---|---|
| **Scope** | Fully configures, manages, monitors **the one cluster it is part of** — each cluster has its own PE instance | Manages **multiple clusters on one screen**, in one or many physical locations |
| **Hypervisors** | Manages clusters running **any hypervisor** (AHV, vSphere, Hyper-V, …) | Same breadth, plus an **organizational view** of the distributed environment |
| **Role** | Day-to-day, cluster-level administration | **Consolidates multiple PE instances**; enables services such as Prism Self Service, Kubernetes, Files |

> [!tip] The exam phrasing
> "A unified, centralized view for managing **multiple clusters**" → **Prism Central**. "The console for **one specific cluster**" → **Prism Element**. ECA 01 covers the Prism family in more depth.

## 1.6 A tour of Prism Element

**Prism Element** is the **cluster-level management console** — the web interface for **a single cluster**. After login you land on the **home dashboard**; the **main menu bar** sits atop every screen, with shortcuts like **health icon → Health dashboard** and **tasks icon → Tasks dashboard**. The **Nutanix logo** returns home; the **cluster name** (top left) opens Cluster Details (§1.7); the **user menu** holds profile, password, and utility downloads (**Prism Central, NCLI**); **About Nutanix** confirms the software version and license tier.

The home dashboard's widget families: **cluster details** (hypervisor, **Prism Central connection status**, storage, VMs, hardware — most clickable); **performance** (metric charts — hover for a point in time, add one to the **Analysis dashboard**); **health** (overall and per-entity health across **hosts, services, disks**); **data resiliency status** (how many **failures the cluster can withstand**); **alerts and events** (**critical / warning / info** alert counts plus **events**).

> [!important] The three health states (an exam favorite)
> Health in Prism Element has exactly three states: **Good (green), Warning (yellow), Critical (red)** — not online/offline (power states), not connected/disconnected (connection statuses).

The **home drop-down menu** exposes the dashboards:

- **Health** — entity tabs per type (**VMs, hosts, disks, storage pools, storage containers, cluster services**) with expanded details; the right pane (**Summary/Checks/Actions**) is where you **run and manage NCC health checks**.
- **VM** — overview (hypervisor, VMs and power states, CPU/memory provisioned and used, **IOPS/latency**); table view with per-VM host, IPs, capacity and utilization; **create VMs and configure VM networking** here.
- **Storage** — overview / diagram / table: the diagram gives a color-coded topology of pools, containers, and volume groups.
- **Network visualizer** — **unique to PE**: lists the cluster's vSwitches; the topology shows their VMs, the hosts, the **first-hop switches**, each host's vSwitches. **Up to five vSwitches at a time**.
- **Hardware** — the **diagram** view lets you select hosts or disks for **LED control, entering maintenance mode, managing disks or boot disks**; the table lists all hosts, disks, and switches.
- **File server** — file servers table, summary (totals, **licensable used capacity**), alerts, events audit trail, **file analytics**.
- **Data protection** — **protection domains and remote sites** summary (replication health, bandwidth); async DR table.
- **Analysis** — **no charts by default** — create any number of custom charts; the **timeline bar** correlates alerts and events with performance data.
- **Alerts** — **Alerts / System Alert Policies / Events** sections; **email configuration** button; default filter = **critical, unresolved alerts**.
- **Tasks** — background and user-initiated operations, **real-time status**.
- **LCM** — inventory, **software/firmware updates**, web servers for **dark-site upgrades**.
- **Settings** — **General → Upgrade Software** (file server, hypervisor); **Licensing** — view/manage/validate, **grouped by product**.

## 1.7 Cluster details — the cluster's identity card

Clicking the **cluster name at the top-left of the PE menu**, or **Settings → General → General Cluster Details**, opens the Cluster Details window — the cluster's identifiers, names, and addresses:

- **Cluster UUID** — globally unique, **auto-generated at cluster creation**, **cannot be changed**; identifies the cluster across systems, logs, APIs, and support tools.
- **Cluster ID** — internal identifier for Nutanix services; **constant for the cluster's lifetime, even across upgrades**.
- **Cluster Incarnation ID** — **changes each time the cluster is re-initialized or recreated**; distinguishes incarnations of the same Cluster ID.
- **Cluster Subnet** (IP / prefix length) — the subnet used by **CVMs**: defines the CVM IP range and the cluster's communication boundaries.
- **Cluster Name** — user-defined; appears throughout PE, PC, alerts, logs, reports.
- **FQDN** — DNS-resolvable cluster name, for name-based access by admins and external systems.
- **Virtual IP** — logical IP that **always points to the current leader CVM**: a stable Prism Element endpoint through leader failover. **Virtual IPv6** is the IPv6 equivalent.
- **Data Services IP** — cluster-wide IP for **Volumes, Files, Objects, Self Service, Disaster Recovery, and Nutanix Kubernetes Engine**; **moves automatically between CVMs** — clients target it, not individual CVM IPs.
- **Retain Deleted VMs (Recycle Bin)** — when enabled, deleted VMs are retained **24 hours** before the space is permanently reclaimed.
- **Cluster Encryption State** — **Not encrypted** or **Encrypted**, per supported key management.

> [!warning] Virtual IP vs Data Services IP
> Both float between CVMs, but they serve different clients: the **Virtual IP fronts Prism Element** (management access); the **Data Services IP fronts data services** — what application clients should target.

## 1.8 Nutanix Pulse — the telemetry heartbeat

If Prism is the console you watch, **Nutanix Pulse** is the channel your cluster uses to talk to Nutanix: it provides **diagnostic system data to the Nutanix Insights service** for proactive, context-aware support — collected **unobtrusively in the background with little to no performance impact**, so issues are detected automatically and troubleshooting is easier. At **first login or after an upgrade**, Prism checks whether Pulse is enabled and prompts you if not — **recommended, unless sharing cluster information with Nutanix Support violates your security policies**.

> [!important] Pulse facts and numbers
> - Sends a **summary email of the cluster configuration daily by default** to a Nutanix Support server.
> - Transport: **HTTPS port `443`, TLS 1.2**, to **`insights.nutanix.com`** and designated email addresses; all communication is encrypted.
> - Shares only **system-level data** — system alerts, tasks, logs, configuration details, performance metrics, current Nutanix software versions, Nutanix processes and CVM information, hypervisor type and version — **never customer workloads or applications**.

The benefits: proactive, context-aware support; insights and alerts **on the Nutanix Portal** with actionable guidance; and on **fatal or critical alerts**, support can **proactively create a case and kickstart resolution — often before IT has noticed the issue**. Enable at the first-login prompt, or later via **Settings → Setup → Pulse → Enable Pulse** (the *Enable Insights powered by Pulse* window); disable via **Settings → Pulse → Disable Pulse**, then confirm.

## 1.9 Prism Central — one screen for many clusters

**Prism Central** is the centralized management platform: one unified interface to monitor, manage, and control **multiple clusters across an environment** — real-time health, performance, and capacity dashboards, plus VMs, storage, networking, security, and data protection in one place. After login you land on the **main dashboard of the infrastructure application** (registered clusters: health, performance, alerts, key metrics). The **main menu bar** (alerts, tasks, search, settings) is on every screen, and the **application switcher** jumps between modules without separate logins: **platform services** (**admin center**, **marketplace** for deploying new services) and **cloud infrastructure** (VMs, hosts, clusters, Kubernetes clusters, **Foundation Central**).

Selecting a cluster in the **cluster storage widget** opens its **cluster summary page**: properties and metrics, **cluster resiliency**, **VM efficiency**, **storage overprovisioning**, **storage summary**, alerts by severity, **tier-wise usage** (across tiers such as SSD), and **anomalies** (unusual CPU, memory, network, disk behavior). Because PC consolidates PE instances, you can **launch Prism Element** from here for cluster-specific tools like the **network visualizer**, then switch back. The left navigation groups dashboards by function — **compute** (VMs, images, OVAs), **storage** (containers, volume groups, storage policies), **network and security** (VPCs, subnets, connectivity, security policies), **data protection** (protection policies, recovery plans, recovery points) — and one pattern applies everywhere: **selecting any entity opens a details page** with entity-specific metrics, alerts, and events, with **filters and a search bar** in most dashboards.

## 1.10 Nodes, blocks, and clusters

Now the anatomy. A **node** is an **x86 server with compute and storage resources**; the **maximum number of nodes per cluster varies with the hypervisor** (AHV, ESXi, or Hyper-V — see the **Configuration Maximums** on the Support & Insights Portal). Three node types exist, with different hypervisor support:

| Node type | Profile | Hypervisor support |
|---|---|---|
| **HCI node** | The most common — CPU, memory, and storage in one physical chassis | Any supported: **AHV, VMware ESXi, Hyper-V** |
| **Storage-only (SO)** | Bare-minimum CPU, significant onboard storage | **AHV only** |
| **Compute-only (CO)** | Bare-minimum onboard storage, significant CPU and memory | **AHV and ESXi** |

A **block** is a **chassis holding one to four nodes**, with power, cooling, and the backplane. A **cluster** is a logical and physical grouping of one, two, three, four, or more nodes across one or more blocks — and because it is logical, **nodes in a single block can belong to different clusters**. Joining nodes pools resources: **all storage hardware in the cluster (all SSDs and HDDs) is presented as a single storage pool**.

> [!info] Small-site variants
> The **traditional standard cluster is three nodes or more** — full node-failure resiliency. **Single-node clusters** suit very small remote offices: they withstand the **failure of a single hard drive**, but not a node failure. **Two-node clusters** sit in between (higher availability, higher cost). **Five nodes** is the minimum for **Replication Factor 3 (RF3)**.

## 1.11 Inside the cluster: the CVM and the AOS services

The **Controller VM (CVM)** is the fundamental building block that enables a cluster to exist — it runs on the supported hypervisor of **each physical host** (AHV, ESXi, or Hyper-V), **simultaneously across all hosts**.

![[01m06_Understanding the nuta.svg]]
*The Nutanix CVM.*

Three things define it. **Architecture**: a VM running **Rocky OS Linux** as its base OS, whose layered services and processes comprise the Nutanix **AOS** solution — the **storage processor for the Nutanix storage array**. **Responsibilities**: **handles all I/O operations for the hypervisor and guest VMs** — storage I/O and transforms (**compression, deduplication, erasure coding**), management (**UI, API, system upgrades**), and core platform logic and distributed services. **Distributed design**: all services run across **every CVM** → high availability and **linear performance as the cluster scales**. Inside every CVM run the **AOS services** — the cluster's distributed control plane: each runs on multiple nodes, depends on peer connectivity, and mostly on the other services for information.

![[01m06_Nutanix_cluster_components.png]]
*Nutanix cluster components and the relationships between them.*

- **Acropolis** — follower on **every CVM** plus an elected **Acropolis leader**: the follower does stats and **VNC proxy**; the leader adds **task scheduling/execution, VM placement/scheduling, network controller**.
- **Genesis** — per-node **service start/stop and initial configuration**; runs **independently of the cluster** — needs only **Zookeeper up**.
- **Zookeeper** — the **cluster configuration** store: all hardware and software components, IP addresses, capacities, **data replication rules**. Active on **three or five nodes depending on cluster fault tolerance (CFT)** — an odd count breaks ties; one node is the elected **leader**, **auto re-elected** if it stops responding. **No dependencies** — starts even if nothing else is running.
- **Zeus** — the library **every other component uses to read Zookeeper's configuration** (hosts, disks, containers).
- **Medusa** — abstraction layer over the metadata database, **ring-distributed** across nodes for resiliency (modified Apache Cassandra).
- **Cassandra** — **modified Apache Cassandra** for high performance and **automatic, on-demand scaling**; stores **all metadata about guest VM data**; runs on **all nodes**, **gossiping once a second**; depends on **Zeus**.
- **Stargate** — **all reads/writes**, arriving via an **internal vSwitch**; the hypervisor's **main point of contact** with the cluster; depends on **Medusa** and **Zeus**.
- **Curator** — the **Curator leader periodically scans the metadata**, turning what it finds into **cleanup/optimization tasks for Stargate**; depends on **Zeus** and **Medusa**.

Division of labor: **Zookeeper/Zeus = configuration, Cassandra/Medusa = metadata, Stargate = data path, Curator = optimization, Genesis = service lifecycle, Acropolis = VM scheduling.** ECA 01 walks this component map with more background.

## 1.12 The Hardware dashboard — PC's multi-cluster view

Back in Prism Central, the **Hardware dashboard** is a centralized **multi-cluster view** of physical infrastructure across all registered clusters — clusters, hosts, GPUs, and NICs from one interface. Two ways in: a cluster in the main dashboard's **cluster storage widget** (that cluster's details page), or the left navigation — **Hardware → Clusters**.

- **Clusters** — the **Summary** tab (default): cluster health, resource usage, resiliency status, hardware-related alerts, with drill-down. The **List** tab: inventory of all registered clusters — **create or register clusters, launch Prism Element, initiate software upgrades**. **Alerts / Events** tabs: filtered, cluster-specific. The **Profiles** tab: define and apply a **standardized configuration set** — **NTP servers, name servers, SNMP, SMTP servers, file system allow lists, and Pulse** — after which PC **continuously monitors for configuration drift**, letting you review and remediate deviations.
- **Metrics dropdown** — analyze clusters by **CPU usage, memory usage, IO latency, or IO bandwidth**, with charts and trends.
- **Hosts** — all physical nodes across clusters in one table: **host name, host IP and CVM IP, hypervisor type, host type, memory capacity, cluster**; actions include **maintenance mode and host removal**; a host's details page allows **renaming, assigning/unassigning categories, running playbooks, entering/exiting maintenance mode**.
- **Disks** — per host: **serial number, host association, disk tier, operational status, disk usage percentage, cluster**; **filter and export a report** for offline viewing; a disk's details page shows its metrics, alerts, events, and **anomalies**.

## 1.13 The Support & Insights Portal — the far end of the Pulse link

Pulse ships data to Nutanix; it lands in the **Support & Insights Portal**, accessed with a **my.nutanix account**. The home dashboard divides into three panes plus a case area: the **Main Menu Pane** — the **entities menu** (expands into the dashboards), a **search field** (KB articles, documents, advisories), a **group filter**, bookmark, updates, help resources, and the user drop-down; the **Widgets Pane** — **Cases, Discoveries, Diagnostics, Pulse Status**; the **Quick Access Pane** — quick links to **Documentation, Downloads, Announcements, Licenses**; and **Create Case** for support cases. The portal's **documentation menu** is the library — **product software documents, hardware replacement documents, KB articles, solutions documents, field advisories**, and more.

**Insights** is the portal's **predictive health and support automation platform**: it dynamically analyzes how well your clusters follow **best practices** for long-term reliability, availability, and performance, and provides **predictive trends and analytics, guidance for optimal configurations, application best practices, and seamless automation support**.

> [!info] How the Pulse → Insights pipeline works
> **Pulse collects cluster data and sends it to Nutanix customer support** → the **Insights engine** (a SaaS-like cloud service) performs deep analytical processing of the telemetry, using analytics built on **historical data and best practices** to identify configuration gaps affecting reliability, availability, or performance → each issue is reported as a **discovery with recommended actions** → if a discovery is **severe or complex**, the **smart support** feature **automatically creates a customer support case**.

## Key takeaways

- **Nutanix** converges compute, storage, and virtualization on industry-standard hardware, replacing three-tier silos and **forklift upgrades** with a distributed platform scaling **one node at a time**.
- Portfolio = **five packages** (NCI, NCM, NUS, NDB, EUC); the core three in **every NCI license tier**: **AOS Storage, AHV** (no additional licensing cost), **Prism**.
- **PE manages one cluster; PC consolidates many**; health is always **Good / Warning / Critical** (green/yellow/red); the **Network visualizer is unique to PE** (up to five vSwitches at a time).
- Cluster identity: immutable **Cluster UUID**, lifetime **Cluster ID**, incarnation changes on re-create; **Virtual IP** fronts Prism (follows the leader CVM) vs **Data Services IP** fronts data services; deleted VMs retained **24 hours**.
- **Pulse** sends system-level data only — **daily by default**, **HTTPS `443` / TLS 1.2** to `insights.nutanix.com` — feeding the **Insights engine**, whose severe discoveries **auto-create support cases**.
- Anatomy: **node** (HCI / SO = AHV only / CO = AHV + ESXi), **block** (chassis, 1–4 nodes), **cluster** (all SSDs/HDDs → one storage pool); the **CVM** (Rocky OS Linux) handles **all I/O** as the cluster's storage processor.
- AOS services: **Zookeeper/Zeus** = configuration (3–5 nodes), **Cassandra/Medusa** = metadata (gossip 1/sec), **Stargate** = I/O contact point, **Curator** = cleanup, **Genesis** = service lifecycle (needs only Zookeeper), **Acropolis** = VM scheduling.

## Test yourself

*The course quiz — seven questions, passing score: 3.*

1. **Which Nutanix software component runs on every node and is responsible for handling all I/O operations for the hypervisor and virtual machines?**
   - ☐ Nutanix Kubernetes Platform
   - ✅ **Controller Virtual Machine (CVM)**
   - ☐ Prism Central Management VM
   - ☐ Flow Virtual Networking Service

   *Why:* the CVM runs on every node to serve I/O; NKP manages containers, PC is a separate management instance, Flow provides multi-tenant isolation/VPC services.

2. **What is the recommended minimum number of nodes required for a traditional, standard Nutanix cluster configuration?**
   - ☐ One physical server node
   - ☐ Two physical server nodes
   - ✅ **Three physical server nodes**
   - ☐ Five physical server nodes

   *Why:* three nodes give standard protection and resilience; single/two-node configs offer limited fault tolerance, and **five nodes** is the minimum for RF3.

3. **Which Nutanix management interface is specifically designed to provide a unified, centralized view for managing multiple clusters across an environment?**
   - ☐ Prism Element
   - ☐ Nutanix Cloud Manager
   - ✅ **Prism Central**
   - ☐ Foundation Central Service

   *Why:* PC monitors and controls multiple clusters; PE is the single-cluster console, NCM delivers operations/cost governance, Foundation Central is for initial cluster deployment.

4. **What are the three possible health states for cluster entities as displayed in the Prism Element Health widgets?**
   - ✅ **Good, Warning, and Critical**
   - ☐ Online, Offline, and Maintenance
   - ☐ Connected, Disconnected, and Unknown
   - ☐ Healthy, High-Severity, and Informational

   *Why:* health uses Good/Warning/Critical in green/yellow/red; the other sets describe power states or connection statuses.

5. **An administrator needs a high-level review of storage capacity and performance across three geographically separate Nutanix clusters — one screen summarizing alerts and performance metrics for the entire environment. Which interface should they use?**
   - ☐ Launch the Prism Element console
   - ✅ **Launch the Prism Central platform**
   - ☐ Access the Nutanix Foundation console
   - ☐ Use the Cluster Details window

   *Why:* only PC gives one unified view across multiple clusters; PE is per-cluster, Foundation is for imaging/creation, and Cluster Details describes one cluster.

6. **A very small remote office with limited space and budget needs a Nutanix solution that can withstand the failure of a single hard drive but does not require resiliency against a full node failure. Which cluster configuration should they deploy?**
   - ✅ **Single-node Nutanix cluster**
   - ☐ Two-node Nutanix cluster
   - ☐ Three-node Nutanix cluster
   - ☐ Four-node Nutanix cluster

   *Why:* single-node clusters are built for small sites and survive a **drive** failure; two-node adds availability at higher cost, three-node is the standard minimum with full **node**-failure resiliency.

7. **An administrator troubleshooting VM-to-physical-network connectivity wants a visual map showing the relationships between VMs, their virtual switches, and the hosts where they reside. Which feature should they access?**
   - ☐ Prism Central Storage dashboard
   - ✅ **Prism Element Network visualizer**
   - ☐ Prism Central Analysis dashboard
   - ☐ Prism Element Hardware dashboard

   *Why:* the Network visualizer is **unique to Prism Element** and graphs VMs, hosts, and virtual switches; the other dashboards show capacity, charts, or physical layouts.

---

Next chapter: [[Nutanix/NHCF/02_Storage_Fundamentals|02 — Storage Fundamentals]], where the pooled disks behind the cluster get their turn.
