---
tags: [nutanix, dr, backup, snapshots, metro-availability, nearsync, learning]
created: 2026-11-17
updated: 2026-11-24
source:
  - Nutanix University — ECA 6.10, Module 6 "Backup and Disaster Recovery"
  - https://portal.nutanix.com/docs/Disaster-Recovery-DRaaS-Guide-vpc_7_6:ecd-ecdr-ahv-metro-introduction-c.html
---

# Chapter 06 — Data Protection & DR

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/05_Cluster_Storage|05 — Cluster Storage]] · Next: [[Nutanix/ECA/07_Security|07 — Security]]

**In this chapter** we zoom out from "the cluster survives a drive failure" to "the **business** survives a site failure". Nutanix data protection spans three levels — the VM, the volume group and the file — and offers a technology for every recovery-time budget, from **RPO 0** (synchronous, Metro Availability) down to relaxed hourly replication (Async DR). We'll build the vocabulary (RPO/RTO, protection domains, recovery points), configure replication in **Prism Element**, then switch to **Prism Central's** modern category-based **Nutanix DR** with protection policies and recovery plans, and finish by protecting Prism Central itself (PCBR). If you remember one thing from this chapter, make it the *RPO selection table* in section 6.2 — it's the most-asked question type of the whole module.

---

## 6.1 First, the vocabulary of disaster recovery

Every DR conversation starts with two numbers. **RPO — Recovery Point Objective** — how much data you can *afford to lose*, measured backwards in time: RPO of one hour means you always have a recovery point at most one hour old. **RTO — Recovery Time Objective** — how long the service may be *down* while you recover. RPO is about replication frequency; RTO is about automation speed. Everything else in this chapter is machinery to hit those two numbers.

The machinery, in one table:

| Term | Meaning |
|---|---|
| **Snapshot** | A **read-only**, point-in-time copy of a VM's or VG's state and data. Nutanix snapshots are cheap: only the *differences* from the current disk state are captured — nothing is copied wholesale. (In PC they're called **recovery points**.) |
| **Protection Domain (PD)** | The group of entities (VMs, VGs, containers) protected together with one schedule. In the **PE protection-domain Metro baseline**, a Metro PD is instead a pair: an *active* container linked to a *standby* container on the remote site. |
| **Consistency group** | Entities inside a PD snapshotted **simultaneously** — giving **crash-consistent** copies (write-order preserved, like the state after a power cut). Default for VM snapshots. Fine for file/print/DHCP servers; databases need *application*-consistent (NGT's VSS, chapter 04). |
| **Primary site** | Where the protected workloads live. **Remote site** — the target; can even be another cluster in the same room. |
| **Time Stream** | The set of snapshots stored *on the same cluster* as the source (local protection). |
| **Recovery plan** | The orchestration policy that brings VMs up at the recovery site — networks, order, delays. |

### The four replication topologies

How sites relate to each other is a design choice the exam quizzes as picture-matching:

- **One-to-many** — one central site replicates to several remotes (you can even tier bandwidth per target).
- **Many-to-one** (*hub and spoke*) — many sites back up into one central site. The classic **ROBO** (remote office/branch office) shape.
- **Many-to-many** — every site is a replication target for the others; maximum flexibility.
- **Two-way mirroring** — two sites actively back each other up; no idle standby resources.

## 6.2 Choosing a technology: the RPO ladder

Here it is — the single most exam-relevant table in the chapter. Nutanix offers three replication technologies, selected purely by the RPO you need:

| Target RPO | Technology | How it works |
|---|---|---|
| **0** (zero data loss) | **Metro Availability** (synchronous) | **PE/PD baseline:** a stretched container, with every write synchronously replicated to the remote site before ack. **Current PC:** a synchronous protection policy can protect AHV VMs and, in current versions, volume groups. |
| **1–15 minutes** | **NearSync** (async) | **Lightweight snapshots (LWS)** replicate at the *metadata level* continuously — near-live without the bandwidth cost of sync. |
| **≥ 60 minutes** | **Async DR** (async) | Classic scheduled full-snapshot replication. |

> [!warning] The gap nobody offers
> **There is NO supported method for RPO between 15 and 59 minutes.** If someone asks for snapshots "every 30 minutes" — the answer is that this interval doesn't exist: you go NearSync (≤15 min) or Async (≥60 min). This is a direct exam question.

Snapshots themselves are cheap and local: in **PE**, select a VM → **Take Snapshot**; under the VM Snapshots tab you can **clone to a new VM, restore, or delete** them. In **PC** (Entities → Data Protection → VM Recovery Points), **Actions → Create Recovery Point** on a VM or VG adds options: default **never expires** (or set an expiry), **application-consistent** toggle, and replicate-now to another cluster. From either view you can clone-from, revert-to, or replicate a recovery point.

## 6.3 Protection Domains and remote sites (Prism Element)

The PE-style (also called "PD-based") DR is configured on the **Data Protection dashboard** (Home dropdown). Its Table view lists Async DR / Metro Availability PDs plus **Remote Sites**, and selecting a PD shows its configuration, replication status, protected entities, snapshots and metrics.

**Creating an Async DR PD** is three tabs:

1. **Name** — only **dots, dashes and underscores** allowed as special characters.
2. **Entities** — lists **unprotected** entities only (anything already in a PD is hidden). **Auto-protect related entities** is on by default (protecting a VM pulls in its linked VGs — the course example protects 1 VM + 2 VGs = 3 entities in one consistency group).
3. **Schedule** — none exist out of the box: **New Schedule** sets frequency (minutes = NearSync, hours+ = Async, days/weeks/months), retention count, and target (local site or a configured remote site).

**Configuring the remote site** (+ Remote Site → Physical Cluster) has the fine print the exam loves:

- Name: **max 75 characters**, letters/digits + dots, hyphens, underscores.
- **Proxy option** — the source cluster talks to **one remote IP** (the remote VIP or a CVM) which forwards internally: replication becomes many-to-one, so your **firewall rules stay simple**.
- **Site designation**: **Backup** — the remote cluster is only a target; you can retrieve snapshots for local restore but **no failover VMs run there**. **Disaster Recovery** — it *can* host failover VMs.
- **Settings**: bandwidth throttling (e.g. "< 10 MBps weekdays 9–5") or a default cap; **Compress On Wire** (saves bandwidth, costs CPU); and the two mappings that make failover seamless — **network mapping** (source VLAN ↔ destination VLAN) and **vStore mapping** (source container ↔ destination container).

### NearSync's onboarding — and its temper

When you first set a NearSync schedule, the cluster can't just start shipping minute-level snapshots over the WAN. It **seeds** first: hourly snapshots replicate while **lightweight snapshots (metadata-only) stream continuously**; once seeded, the cluster **automatically transitions into NearSync**. But bandwidth and change-rate are physical laws — so the cluster may **drift in and out of NearSync** (high LWS usage, change rate beyond the link, or system overload). The reassuring part: **the retention policy is honored throughout** — a "keep 5 days" ladder still keeps 15-minute-old minute-snapshots, 6-hour-old hourlies, 5-day-old dailies.

### Metro Availability — synchronous, stretched, demanding

> [!important] Keep the versions separate
> The **ECA 6.10 / Prism Central 2024.1 course baseline** below describes **Prism Element protection-domain Metro**: VMs on **ESXi or Hyper-V**, not volume groups and not AHV. **Current Prism Central 7.6** also provides **AHV Metro Availability**, including **volume groups protected through synchronous protection policies**. The current capability does not invalidate the baseline exam answer; it means the answer must name the product version and workflow.

In that PE/PD baseline, Metro Availability is the RPO-0 option, and its design constraints explain its reputation:

- It's applied **per storage container** — pair an **active** container on cluster A with a **standby** on cluster B. The same cluster can be active for one container and standby for another (a nice active-passive twist).
- **VMs yes, volume groups no** in this protection-domain workflow. VGs are excluded from Metro PDs.
- **ESXi or Hyper-V only** in this baseline — *not* AHV. (ESXi works with storage-only nodes; Hyper-V doesn't.)
- The **Witness VM** is a small VM in a **third failure domain** whose whole job is to tell the difference between "site B died" and "the link between A and B died" — preventing **split brain** (both sites thinking they're active). **Nutanix recommends always using a Witness.**

Best practices worth remembering: compress synchronous writes; **≥ 2 network circuits** between sites; a **layer-2 stretch** between sites so failed-over VMs keep their IPs (VMware HA restarts them seamlessly); balanced hardware; size each site to run **all** VMs alone; run VMs on their active container's site; upgrade metro clusters **one at a time**.

### Cloud Connect — DR to AWS

For remote targets without a second datacenter: configure **AWS as a remote site** and Nutanix spins up a **single-node cluster with a CVM** in your chosen region with a **30 TB disk attached (20 TB usable)**. Data layout: **S3 holds the extents, EBS holds the metadata**; you pay only for **used capacity**; and the S3 bucket follows the naming pattern `ntnx-<cluster_id>-<incarnation_id>-<disk_id>`.

## 6.4 Nutanix DR in Prism Central — policies and plans

The PC-native (modern) flavor replaces PE's PDs with two objects, glued together by — of course — **categories** (chapter 3's pattern one more time):

- **Protection policy** = *what* gets protected, *where*, and *how often* (the schedule).
- **Recovery plan** = *how* a failover unfolds: network mappings, VM start order in stages, scripts.

In PC, an **Availability Zone (AZ) is one Prism Central instance**; a primary AZ replicates to **up to two recovery AZs** (on-prem clusters or Nutanix Cloud), and after a failback everything **replicates back to primary** automatically. Variants include **DRaaS** (on-prem ↔ Nutanix Cloud) and NC2↔NC2.

> [!warning] Enabling Nutanix DR — read before clicking
> - It must be enabled **on both sites** (once per site if a single PC manages same-site clusters).
> - **Prechecks**: hosting PE registered with PC; **iSCSI data services IP configured and reachable on port 3260**; Self Service enablement not in progress.
> - Enabling **adds memory to each Prism Central VM** and **cannot be disabled**. Configure-first-Enable-later is possible, but **failover/failback won't run until it's enabled on both ends**.

**Creating a protection policy**: Create Protection Policy → **Primary Location** (Local AZ default; pick clusters) → **Recovery Location** (avoid the **Auto** option — it may replicate to clusters you didn't intend) → **Schedule**: choose **Asynchronous or Synchronous**, snapshot frequency in minutes (NearSync), hours, days or weeks, and a retention type:

| Retention | Behavior |
|---|---|
| **Linear** | Keep the last N recovery points — simple count. |
| **Rollup** | A rolling ladder: 1 week → **24 hourly + 7 daily + 1 weekly**; 2 years → **24 h + 7 d + 4 w + 12 m + 2 y**. |

plus **reverse retention** (keeps each location's counts stable across failover/failback) and a start time. Finally **Add Entities** — select categories and their VMs join the policy.

**Creating a recovery plan** (needs policies first): General (name, locations) → **Recovery Sequence** (VM power-on in **stages**, optional VGs, script management) → **Network Settings** (network mappings; advanced per-VM **static IP mapping**). And the feature that makes testing humane: **recovery can be validated and tested without touching production**.

## 6.5 PCBR — backing up Prism Central itself

Last problem: PC holds all those policies and plans — who protects the protector? **Prism Central Backup & Restore (PCBR)** offers **1-click recovery** of the entire PC deployment (including scale-out) and its service configurations (DR, Flow, Networking, Intelligent Operations, VM/cluster management…).

| Option | What it does |
|---|---|
| **Continuous backup** | Near-real-time PC backup to **up to 3 AHV/ESXi clusters** registered to the *same on-prem* PC — minimal loss, fast recovery |
| **Point-in-time backup** | Scheduled backups to **one S3 bucket on AWS** — restore to specific moments; ransomware/datacenter insurance |
| **Hybrid** | Both together: up to 3 clusters **plus** one S3 bucket |

## Key takeaways

- **RPO decides the technology**: 0 → Metro (sync); 1–15 min → NearSync (LWS); ≥ 60 min → Async DR. **Nothing exists for 15–59 minutes.** In the **ECA 6.10 PE/PD baseline**, Metro means a stretched container for ESXi/Hyper-V VMs with a Witness VM; **current PC 7.6** also supports AHV Metro, including VGs through protection policies.
- Snapshots are **read-only, delta-only** copies; PE calls them snapshots, PC calls them **recovery points**; default expiry **never**.
- PDs: entities tab shows only **unprotected** items; auto-protect pulls linked VGs; consistency groups = crash-consistent. Remote site names: ≤ 75 chars; **Backup vs DR** designation; network + vStore mappings make failover seamless.
- NearSync **seeds hourly then auto-transitions**; may drift in/out of NearSync but retention is always honored.
- **Metro baseline**: PE/PD = per-container, VMs-not-VGs, ESXi/Hyper-V, Witness prevents split brain, L2 stretch + 2 circuits recommended. **Current PC 7.6**: AHV Metro and VG protection use synchronous protection policies and recovery plans.
- **Nutanix DR (PC)**: policy (schedule + categories) + recovery plan (sequence + networks); enable **on both sites**; **port 3260** precheck; irreversible; extra PC memory.
- **PCBR**: continuous → up to 3 clusters; point-in-time → 1 S3 bucket.

## Test yourself (course knowledge checks)

1. **Exhibit: hub receiving from multiple sites — which topology?** → ✅ **Many-to-one**.
2. **Definition matching — "cluster hosting the entities whose snapshots must be replicated"?** → ✅ **Primary site**.
3. **PD schedule exhibit — snapshot frequency?** → ✅ **Weekly on Tuesday at 3 PM**.
4. **Application-consistent snapshots every 80 minutes — which technology?** → ✅ **Async** (interval ≥ 60 min; the 15–59 gap doesn't exist).
5. **Policy between two AZs under different Prism Centrals; DR enabled on one site only — first step?** → ✅ **Enable Nutanix DR on both sites.**
6. **Two PCBR backup options (choose two)?** → ✅ **Point-in-time backup** + **continuous backup**.

---

**Next chapter:** data is protected — now let's lock the doors. In [[Nutanix/ECA/07_Security|Chapter 07 — Security]] we cover authentication (AD, SAML, smart cards), the 37-role RBAC system, cluster lockdown, Flow microsegmentation, and data-at-rest encryption with its DEK/KEK/MEK key hierarchy.
