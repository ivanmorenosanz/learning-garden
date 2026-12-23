---
tags:
  - nutanix
  - hci
  - prism
  - ahv
  - aos
  - learning
created: 2026-11-17
updated: 2026-12-17
source:
  - Nutanix University — ECA 6.10, Module 1 "Getting Started with a Nutanix Cluster"
---

# Chapter 01 — The Nutanix Platform & Prism

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Next: [[Nutanix/ECA/02_Cluster_Networking|02 — Cluster Networking]]

**In this chapter** we build the foundation everything else stands on: what problem hyperconverged infrastructure solves, how Nutanix packages its platform, what the pieces of a cluster are, which software services run inside it, and — most importantly for your daily work — the two management consoles (**Prism Element** and **Prism Central**) and when to use which. If you have worked with the Nutanix vDisk-creation chain, you have already touched several of these pieces; this chapter gives you the map that connects them.

---

## 1.1 Why HCI exists: the story before the story

To understand why Nutanix is built the way it is, you first need to feel the pain it was designed to eliminate.

For decades, a datacenter application needed **three separate silos**: servers to compute, a **storage array** (SAN/NAS) to hold the data, and a **storage network** (often Fibre Channel) to connect them. Each silo had its own team, its own purchasing cycle, its own upgrade schedule, and — crucially — its own vendor lock-in. Want to launch a new application? Every step needs approval from multiple teams. Need more capacity? You must predict your IT needs **three to five years in advance** and buy big, because the next buying window is far away. Licenses and lock-in costs stretch budgets to breaking point.

Meanwhile, the big public clouds (**AWS, Azure, GCP**) were delivering infrastructure with a speed that traditional IT couldn't match. How? The engineers behind those clouds had hit the same walls long before everyone else — and solved them by building **distributed systems**: software that spreads work across thousands of commodity servers instead of relying on expensive specialized hardware. When engineers from those companies realized this technology worked for ordinary enterprise IT too, **Hyperconverged Infrastructure (HCI)** was born.

> [!info] The one-sentence definition
> **HCI = servers (compute + storage) + a hypervisor**, where each server — called a **node** — joins a cluster that pools all its storage, and a distributed software layer spreads every operating function across the cluster.

## 1.2 What HCI actually changes in practice

It's tempting to read that definition and think "so it's just servers with storage inside". The real difference is in what you *never have to do again*:

- **No more forklift upgrades.** In the SAN world, every 3–5 years you bought a new array and migrated everything onto it — a risky, months-long project. In HCI you do the opposite: you **add** a new node, let it integrate into the cluster, then tell the cluster the old node is leaving. The cluster software itself evacuates the data off the old node and severs its connection. No manual migration, no downtime, no maintenance window drama.
- **Scaling becomes linear.** Need more capacity or compute? Add another node. Storage performance grows *with* capacity, because every node brings both.
- **One management plane.** Servers, storage, storage networks and virtualization are managed from one console instead of four.
- **Fractional consumption.** You buy what you need now and grow incrementally — no massive capital outlay every few years. Nutanix even sells **subscription-based licensing**, which moves the cost from CapEx to **OpEx** — one of the exam's favorite "benefits of HCI" answers.

> [!tip] Node variety
> Nodes scale by resources (CPU, RAM, storage) and can be ordered **with or without GPUs**. All nodes include flash (SSD); **all-flash nodes** exist for maximum I/O throughput with minimum latency.

### The three benefit categories (exam-worthy)

| Category | What it means |
|---|---|
| **Agile operations** | Integrated full-stack installer; deploy many geographically distributed sites simultaneously; firmware-to-hypervisor upgrades **without downtime**; single UI across a global platform |
| **Sustained innovation** | Teams shift from maintenance to innovation; easy hybrid cloud |
| **Optimized economics** | Dynamic scaling; subscription licensing → **OpEx**; no vendor lock-in |

Read that table once more — the exam loves asking "*which of these is NOT a benefit of HCI?*" and the wrong answers are always variations of **decentralized management** (HCI is the opposite: one platform, one console).

## 1.3 The Nutanix Cloud Platform and its five packages

Now that you know what HCI is, let's place Nutanix's actual product portfolio on top of it. The **Nutanix Cloud Platform** unifies compute, virtualization, storage, networking, security and containers into one platform that runs on industry-standard hardware — Dell, Lenovo, Cisco UCS, HPE and more — starting with a single node and scaling one node at a time. It stretches from your datacenter into the public cloud.

To keep the portfolio digestible, Nutanix groups its products into **five "cloud solution packages"**. You will see these acronyms everywhere — in licensing, in Prism menus, in the exam — so learn them as a set:

![[01_An-Introduction-to-Nutanix-.png]]

| Package | What it's for | Products inside |
|---|---|---|
| **NCI** — Nutanix Cloud Infrastructure | The foundation: virtual compute, storage and networking for VMs and containers, on-prem or in public cloud | **AOS Storage**, **AHV**, Nutanix Kubernetes Engine (NKE), Nutanix Disaster Recovery, **Flow Network Security**, Flow Virtual Networking, Nutanix Cloud Clusters (NC2) |
| **NCM** — Nutanix Cloud Manager | The brain: intelligent operations, cost governance, security operations | Intelligent Operations (ex-Prism Pro/Ultimate), Self Service (ex-Calm), Cost Governance (ex-Beam), Security Central |
| **NUS** — Nutanix Unified Storage | Software-defined storage for **volumes, files and objects** anywhere | Files Storage, Volumes Block Storage, Objects Storage, Mine Integrated Backup |
| **NDB** — Nutanix Database Service | Database automation (provisioning, patching, cloning) for PostgreSQL, MySQL, SQL Server, Oracle | NDB |
| **EUC** — End-User Computing | Virtual apps and desktops from any cloud; per-user licensing | EUC / DaaS platform on NCI |

> [!important] The three core products
> **AOS Storage, AHV and Prism** ship in **every license tier of NCI**. AOS is the distributed storage fabric that eliminates the SAN/NAS; **AHV** is the hypervisor that comes at **no additional licensing cost**; **Prism** is the management layer with RBAC, REST APIs and 1-click operations.

A quick mental hook for the packages: *NCI runs it, NCM manages it, NUS stores it, NDB databases it, EUC delivers it to users.* If you remember that sentence, the matching questions in the exam become free points.

## 1.4 Nodes, blocks, clusters — the physical vocabulary

Before we go into software, let's fix the physical vocabulary, because every Nutanix conversation uses these three words constantly:

- A **node** is one x86 server with compute and storage. It comes in three flavors:
  - **HCI node** (most common) — CPU, memory and storage in one chassis.
  - **Storage-only (SO) node** — bare-minimum CPU with lots of storage. **AHV only.**
  - **Compute-only (CO) node** — bare-minimum storage with lots of CPU/memory. **AHV + ESXi.**
- A **block** is the chassis holding **one to four nodes**, plus the shared power, cooling and backplane.
- A **cluster** is a logical grouping of nodes that pool everything. A cluster can span one or more blocks — and, because it's *logical*, **nodes inside a single block can even belong to different clusters**. When nodes join, all their SSDs and HDDs merge into **a single storage pool**.

> [!example] Choosing a node type (classic exam question)
> *"My cluster has more than 50 % unused storage, but CPU and memory are running low — what should I add?"* → **Compute-only nodes.** They add brains without adding disks you don't need.

## 1.5 Inside the cluster: the AOS services

Here's where we lift the hood. Every node runs a **Controller VM (CVM)**, and inside those CVMs run the AOS services that make the cluster *a cluster*. You don't configure these services — but understanding who does what is essential background for troubleshooting (chapter 10 and 12 will assume you know this) and for several exam questions.

![[01_Nutanix_cluster_components.png]]

The trick to remembering them is to follow a write from a VM down to disk:

1. **Genesis** — the janitor on each node. It starts and stops services and handles initial configuration. It runs independently of the cluster: as long as **Zookeeper** is alive, Genesis can work.
2. **Zookeeper** — the cluster's *registry*. It stores the **cluster configuration**: every hardware and software component, their IP addresses, capacities, and the data replication rules. It's active on **3 or 5 nodes** (always an odd number, so elections always have a tie-breaker) and elects one leader. It has no dependencies — it can start even if everything else is down.
3. **Zeus** — the *librarian interface* to Zookeeper. Every other service that needs cluster configuration reads it through Zeus.
4. **Cassandra** (Nutanix's modified Apache Cassandra) — the *metadata database*. It stores **all metadata about guest VM data** — which blocks belong to which vDisk, where replicas live. It runs on **all nodes** and keeps itself current by having nodes **gossip once per second**.
5. **Medusa** — the abstraction layer sitting in front of Cassandra, presenting the metadata as a ring across nodes.
6. **Stargate** — the *data workhorse*. Every read and write from the hypervisor is sent over an internal vSwitch to the Stargate on that node. From the hypervisor's point of view, **Stargate is the Nutanix cluster**.
7. **Curator** — the *optimizer*. A Curator leader periodically scans the metadata, decides what cleanup or rebalancing is needed (fixing replica counts after failures, reclaiming space) and **instructs Stargate to do the work**.

> [!important] Service responsibility one-liners (exam flashcards)
> **Genesis** = start/stop services + initial config · **Zookeeper** = cluster configuration store · **Cassandra** = VM data metadata (all nodes, gossip 1/sec) · **Stargate** = all reads/writes · **Curator** = cleanup & optimization tasks · **Acropolis leader** = task scheduling and VM placement.

## 1.6 Prism Element vs Prism Central — the management split

This is the single most practical section of the chapter: **which console do you open?**

**Prism Element (PE)** is built into every cluster and manages **exactly one cluster** — the one it lives in. If you have ten clusters, you have ten Prism Elements. You reach it at `http://<cluster-VIP or any CVM IP>`, which redirects to encrypted **port 9440**.

**Prism Central (PC)** is the opposite philosophy: one place to manage **all** clusters across all locations. But it's not preinstalled — **PC is a VM you deploy first**. Once running, it doesn't just aggregate the clusters; it unlocks features PE simply doesn't have: advanced reporting, customizable dashboards, playbook automation (X-Play), Self-Service, Kubernetes (NKE), Files, Objects, Cost Governance.

![[01_When to Use Prism-Central-vs-Prism-Element.png]]

So when do you use which? The course's rule of thumb:

> [!important] Use Prism Central for everything, except…
> PE is only needed for tasks tied to *that one cluster's plumbing*: configuring the **cluster virtual IP** and the **iSCSI data services IP**, running NCC checks from the web console, doing per-node maintenance, or reading the **network visualizer**. For monitoring, VMs, images, protection policies, reports — always PC, even with a single cluster.

### What each console can do (the comparison that matters)

| Category | Prism Central | Prism Element |
|---|---|---|
| Hardware | **Four dashboards**: Clusters, Hosts, Disks, GPUs (launch PE, upgrades, categories, playbooks, metrics…) | Repair host boot device; maintenance mode; host/disk/switch metrics |
| Storage | Containers, volume groups **and storage policies** on separate dashboards | Create/update containers & VGs; update storage pool; recycle bin |
| Network | **Subnets, VPCs, Floating IPs, Connectivity** dashboards | Network visualizer; create subnets/virtual switches |
| VMs | Everything PE does **plus** templates, protection, categories, affinity policies, playbooks, **bulk operations** | Create/update/clone/migrate/snapshot VMs, NGT |

The pattern to notice: PE's list is a subset of PC's, plus a few cluster-intimate extras. That's why the recommendation is *PC first*.

## 1.7 Finding your way around Prism Element

When you log into PE you land on the **Home dashboard** — a health overview of the cluster. Worth recognizing, because chapter 10 returns to them:

- **Cluster details widgets**: hypervisor + version, connection status to Prism Central, cluster storage (physical/logical, free/used), VMs grouped by state, hardware (hosts, blocks).
- **Performance widgets**: CPU and memory charts. Hover over one and an **Analyze** button appears — clicking it drops a temporary custom chart onto the **Analysis dashboard** (chapter 9 covers that in depth).
- **Health widgets**: green/yellow/red hearts for the cluster and every entity type. Next to it, the **Data Resiliency Status** widget shows *how many failures the cluster can currently withstand* — before any maintenance you do (chapter 11), you check this widget.
- **Alerts widgets**: the most recent **unresolved** critical, warning and informational alerts. (Exam keyword: **unresolved**.)

One more PE location to remember: click the **cluster name** in the main menu bar and you get the **Cluster Details window** — the *only* place where the **cluster virtual IP** and **iSCSI data services IP** can be configured. PC deliberately cannot change these.

### First login and Pulse

The very first login walks you through a fixed sequence: change the default admin password → accept the EULA → decide on **Pulse**. Pulse sends diagnostic system data to Nutanix Support for proactive support: a daily summary email via **ports 80/8440/443** (or your own mail server), containing only system-level info — alerts, software versions, processes, hypervisor info (full details in KB 2332). After upgrades you may be asked again about **enhanced cluster health monitoring**, which gives Support *more detail* on top of Pulse. Recommended, unless company policy forbids it.

## 1.8 Setting up a brand-new cluster

On a fresh cluster (often Foundation has already done parts of this), a handful of settings are considered **cluster setup** tasks — the exam asks you to classify them:

- **Data services IP** — the iSCSI access point to cluster storage, used mainly by **Nutanix Volumes** as the target discovery portal.
- **Name servers** (DNS) — resolving hostnames, including the switches in the network visualizer (chapter 2!).
- **NTP servers** — *far more important than it looks*. CVMs and PC default to **UTC**, and from **AOS 5.18 / PC pc.2020.8** onwards, log timestamps are UTC regardless of the cluster timezone. Wrong time skews Prism graphs, breaks hypervisor–CVM time sync for Veeam/CommVault backups, and can expire DR snapshots too early or too late.
- **SMTP server** — for alert emails and communication with Nutanix Support.
- **Authentication** — AD, OpenLDAP, SAML, local users (chapter 7).

> [!warning] Classic exam trap
> *"After an outage, Prism graphs are skewed and don't line up with historical events — why?"* → **A misconfigured NTP server.** Not DNS, not the SMTP server.

Everything else — VMs, load balancers, Kubernetes, Files — is **not** cluster setup; those are workloads and features you layer on later.

## Key takeaways

- HCI replaces three-tier silos with a cluster of nodes pooling storage under a distributed software layer — no forklift upgrades, linear scaling, OpEx-friendly subscriptions.
- Five packages: **NCI / NCM / NUS / NDB / EUC**; the three products in every NCI tier are **AOS, AHV, Prism**.
- AOS services: **Zookeeper** (config), **Cassandra** (VM metadata, gossip 1/sec), **Stargate** (all I/O), **Curator** (optimization), **Genesis** (service start/stop).
- **PE = one cluster, port 9440, plumbing tasks. PC = all clusters + advanced services, deployed as a VM.** Use PC for everything except cluster VIP, iSCSI data services IP, and per-node work.
- Before maintenance: alerts resolved, Data Resiliency OK, NTP correct.

## Test yourself (course knowledge checks)

1. **True or False: HCI comprises both hardware and software.** → ✅ True — the hardware is interchangeable and is managed by a distributed software layer that spreads operating functions across the cluster.
2. **Which is NOT a benefit of HCI?** → ✅ Decentralized management across multiple platforms.
3. **Which products make up the NCM package?** → ✅ Intelligent Operations, Self Service, Cost Governance, Security Central.
4. **Which product eliminates the need for traditional NAS and includes performance acceleration, data reduction, and data protection?** → ✅ AOS Storage.
5. **Which statement describes AHV?** → ✅ Comprehensive virtualization offered as part of the platform at no additional licensing cost.
6. **Which product manages everything from a single console with forecasts and automation?** → ✅ Prism.
7. **Which cluster service handles start/stop and initial configuration?** → ✅ Genesis.
8. **Cluster has >50 % free storage but low CPU/memory — what do you add?** → ✅ Compute-only nodes.
9. **VMs across AHV have slow network performance — which PC dashboard?** → ✅ The Subnets dashboard.
10. **Which feature sends diagnostic data to Nutanix for proactive support?** → ✅ Pulse.
11. **PE alerts widgets show the most recent ________ alerts.** → ✅ Unresolved.
12. **What is the data services IP for?** → ✅ Providing iSCSI access to cluster storage.
13. **Skewed Prism graphs after an outage?** → ✅ Misconfigured NTP server.

---

**Next chapter:** the cluster is powered on and talking — but how do VMs, hosts and CVMs actually reach the physical network? In [[Nutanix/ECA/02_Cluster_Networking|Chapter 02 — Cluster Networking]] we open the Open vSwitch, untangle bridges and bonds, and learn how to segment and extend networks.
