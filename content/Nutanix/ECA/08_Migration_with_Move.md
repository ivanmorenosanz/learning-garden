---
tags: [nutanix, migration, move, vadp, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 8 "Migrating Workloads with Nutanix Move"
---

# Chapter 08 — Migrating Workloads with Nutanix Move

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/07_Security|07 — Security]] · Next: [[Nutanix/ECA/09_Performance_Monitoring|09 — Performance Monitoring]]

**In this chapter** we handle the question every Nutanix deployment eventually faces: *"how do the existing workloads get here?"* Whether it's a VMware estate, Hyper-V hosts, or VMs already living in AWS or Azure, **Nutanix Move** is the purpose-built vehicle — a free, enterprise-grade, cross-hypervisor migration tool that moves VMs (and files, for file servers) with **minimal downtime**. The chapter is short but hands-on: what Move is, how its three components cooperate, how to deploy and drive it, and exactly what happens during seeding and cutover. The mental model to keep: **Move copies data while the source keeps running, then does a very short final switch** — everything in its design serves that idea.

---

## 8.1 What Move is (and what it costs)

**Nutanix Move** is a **free product** deployed **as a VM in an AHV environment** and managed through an HTML5 web UI. Its job: transfer VMs from foreign lands — **ESXi, Hyper-V, AWS EC2, Azure** — onto Nutanix, with downtime measured in seconds per disk rather than nights of maintenance windows. It also handles **file migrations** (external file servers → Nutanix Files).

The source→target matrix is worth a slow read, because "can Move do it?" questions are literal exam items:

| From | To |
|---|---|
| **VMware ESXi** (legacy infra *or* Nutanix-hosted) | AHV · ESXi-on-Nutanix · NC2 on AWS · NC2 on Azure |
| **Microsoft Hyper-V** | AHV · ESXi-on-Nutanix · NC2 on AWS |
| **AWS EC2** | AHV · ESXi-on-Nutanix · NC2 on AWS |
| **Microsoft Azure** | AHV · ESXi-on-Nutanix · NC2 on Azure |
| **Nutanix AHV** | AHV · AWS EC2 · Azure · NC2 |
| **NC2 (AWS/Azure)** | AHV · NC2 |

Read a few of those backwards and you'll notice Move is *not* a one-way street — AHV workloads can leave for the cloud too. What it doesn't do is connect arbitrary non-AHV pairs to each other (e.g. **ESXi → Hyper-V** or **AWS → Azure** are *not* supported pairs — a classic wrong-answer option).

> [!tip] Course rule of thumb
> For migrations with a **third-party ESXi environment or AWS as the source, Move is the preferred method** into AHV.

## 8.2 The three components — who does what

Move's architecture is a small machine with clear division of labor. When you understand the three components, the migration workflow below stops being a checklist and becomes obvious:

| Component | Role |
|---|---|
| **Management server** | The brain living in the Move VM: holds source/target cluster info, migration plans and status; serves the UI and APIs |
| **Source & target agents** | The scouts: the **source agent** is platform-specific (ESXi/Hyper-V/cloud), collects inventory of the source cluster and its VMs — that's how the UI can list what you can migrate. The **target agent** keeps target-cluster inventory, **mounts the destination container** so data can be written, and at cutover **converts disk formats to AHV-native** |
| **Disk readers & writers** | The muscle: platform-API-based processes that copy data. They **checkpoint** their progress, so a failed copy can be **resumed** rather than restarted |

## 8.3 Deploying Move

Download from the **Support & Insights Portal → Downloads → Essential Tools → Move**, in one of four shapes: a **zip**, a **QCOW2** (for AHV), an **OVA** (for ESXi), or an **offline upgrade package**.

Installing on AHV is a three-step recipe:

1. Upload the QCOW2 to the **Image Service** (chapter 03).
2. Create a VM from it, sized **≥ 2 cores with 2 vCPUs per core and 8 GB of memory**, attached to a network that reaches **both the source vCenter and the target AHV cluster** — Move is the bridge, so it must stand on both riverbanks.
3. Power on, browse to the Move UI, and you're operational.

> [!important] Sizing (exam number)
> **2 cores × 2 vCPUs + 8 GB RAM** — if a question asks what's wrong with a Move VM built with one core or 4 GB, this is the answer.

## 8.4 The Move dashboard — your five buttons

Everything you'll ever click in Move, in one table (the exam asks "where would you…?"):

| Option | Purpose |
|---|---|
| **Environment** | The source and target clusters you've registered |
| **Create a Migration Plan** | The wizard that selects VMs and drives the migration |
| **Upgrade Software** | Online (internet available) or offline (upload the offline package) upgrades |
| **View Metrics** | Move appliance health |
| **Bandwidth Throttling** | Cap how much bandwidth data transfer may consume **per source provider** — because an unthrottled migration is a self-inflicted outage for everything else on that link |
| **Download Support Bundle** | **Move logs + agent logs (Hyper-V) + ping statistics for ESXi/AHV hosts**, packaged as a `.gz` — what Nutanix Support asks for |
| **Realtime Logs** | Live log view, filterable by component — your first stop when a migration misbehaves |
| **Appliance Settings** | e.g. snapshot intervals |
| **Events** | The event log of what Move itself did |

## 8.5 The migration workflow — step by step

The full journey of a VM from ESXi to AHV, in the order Move runs it:

1. **Log in to Move** and **add environments** (register the vCenter and the AHV cluster — credentials, done).
2. **Create a migration plan**: select VMs. Here Move earns its trust immediately with **pre-checks**: it verifies the **target has enough compute and storage** for what you selected, and it **sorts VMs into migratable vs not** with reasons — no VMware Tools installed, virtual hardware version too low, and so on. Guest OS support equals whatever **AHV supports** (nothing exotic).
3. **Prepare VMs** — manually or automatically. For ESXi sources this includes optional **direct guest connection** (credentials per VM or all-at-once) so Move can **install VirtIO drivers** (chapter 04's drivers — the VM will need them on AHV) and **capture network settings** to re-apply on the target. You also define **network mappings** (source network → target network) and optionally a **data-seeding schedule** — start the bulk copy inside a chosen window.
4. **Seed the data**. Move uses **VADP** (VMware's vSphere Storage APIs: Data Protection) — which means **no agents inside the VMs and none on the ESXi hosts**. It takes ESXi snapshots of each VM and replicates the virtual disks into the chosen AHV container, staging them in a temporary folder. From then on, **changed-block tracking (CBT)** plus periodic snapshots keep the staged disks nearly current. Migrations can be **paused or aborted** at any point here.
5. **Cutover**. When you pull the trigger: source VMs are **powered off and their vNICs disconnected**; the final delta syncs; then Move runs the magic trick — it converts the staged **VMDK files into AHV-native RAW format using the image service**, and because the disk formats are compatible, **each disk converts in seconds**. Move gives you an **estimated cutover time in advance** so you can schedule the window; VMs in a plan can cut over **together or separately**.
6. **Finish**: Move powers the VMs on at the target and cleans up all temporary files. The source VMs are left behind — **powered off and network-disconnected** — as your fallback until you're confident enough to delete them.

> [!tip] Why cutover is fast
> The expensive part (copying gigabytes) happened *during normal operations* while the source kept running. The cutover only moves the last delta and flips formats — that's the whole design: **separate the data movement from the downtime**.

## Key takeaways

- Move = **free VM on AHV**, HTML5 UI; moves VMs (ESXi/Hyper-V/AWS/Azure → Nutanix targets, AHV → cloud) and files.
- Components: **management server** (plans/status), **source & target agents** (inventory, container mount, disk conversion), **disk readers/writers** (API-based copy, **checkpointed resumable**).
- Sizing: **≥ 2 cores × 2 vCPUs + 8 GB RAM**; network must reach **both** sides.
- ESXi path uses **VADP — zero agents**; optional guest login installs **VirtIO** and captures network config; **CBT** keeps staged disks current.
- Cutover = power off source, delta sync, **VMDK→RAW in seconds per disk**, power on at target; sources remain as powered-off fallback.

## Test yourself (course knowledge checks)

1. **How is Move deployed?** → ✅ **As a VM in an AHV environment.**
2. **Which source/target pair is supported?** → ✅ **Nutanix AHV to AWS EC2.** (Not: EC2→Azure, ESXi→Hyper-V, NC2-on-Azure→AHV.)
3. **What initial checks does Move run?** → ✅ Verifies the **target environment has adequate compute and storage resources**.
4. **A migration misbehaves — first investigation step?** → ✅ **View the real-time logs** (filterable by component).

---

**Next chapter:** workloads migrated and running — now prove they run *well*. In [[Nutanix/ECA/09_Performance_Monitoring|Chapter 09 — Performance Monitoring]] we build charts on the Analysis dashboard, group them into sessions, generate scheduled reports, customize dashboards, and model future capacity with scenarios.
