---
tags: [nutanix, lcm, maintenance, upgrades, learning]
created: 2026-11-17
updated: 2026-11-24
source:
  - Nutanix University — ECA 6.10, Module 11 "Maintaining and Upgrading a Cluster"
  - https://portal.nutanix.com/docs/Life-Cycle-Manager-Guide-v3_4:top-firmware-software-updates-management-c.html
---

# Chapter 11 — Maintenance & Upgrades

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/10_Health_Monitoring|10 — Health Monitoring]] · Next: [[Nutanix/ECA/12_Performance_Troubleshooting|12 — Performance Troubleshooting]]

**In this chapter** we do the work that keeps a cluster alive for years: maintenance and upgrades. The safety-first mindset is the theme — every procedure here starts with *verify health first* (chapter 10's tools) and follows the rule **one node at a time**. We'll cover the pre-maintenance checklist, **maintenance mode** (including exactly which VMs refuse to migrate — a question that appeared twice in the course), how to shut down and start individual nodes and whole clusters, hardware replacement (DIMMs, drives, NICs — and the special cases: encrypted and boot drives), expanding and shrinking the cluster, and finally **Life Cycle Manager (LCM)** — Nutanix's orchestrator for every software and firmware upgrade, including how it works, its recommended order, and how dark sites (no internet) do it. This is the most procedure-heavy chapter; the exam rewards knowing not just *what* to do but *in what order*.

---

## 11.1 The pre-maintenance ritual

Before you restart a CVM, restart an AHV host, or enter maintenance mode — run the ritual. It exists because maintenance is when latent problems become real ones:

1. **Resolve critical alerts** on the Alerts dashboard. One class can't wait:
   > [!danger] Encryption alerts are stop signs
   > **Expired encryption certificates or an unreachable key manager must be resolved BEFORE shutting anything down — otherwise cluster data loss might occur.** (DARE from chapter 07: no KMS, no keys; no keys, no data.)
2. **Data Resiliency Status must be OK** on the Home dashboard. Anything else means the cluster is already running on reduced redundancy — adding your maintenance on top risks data loss.
3. Or do it from the CLI — verify fault tolerance for every node:

```bash
nutanix@cvm$ ncli cluster get-domain-fault-tolerance-status type=node
```
The **Current Fault Tolerance must be ≥ 1 for all nodes** — if any node reads 0, the cluster cannot currently survive the maintenance you're about to perform.

One more standing recommendation: most administration belongs in the Prism web console or REST API — Nutanix recommends **disabling password SSH to CVMs** (chapter 07's cluster lockdown) and treating direct SSH as a cautious exception.

## 11.2 Maintenance mode — the workhorse

**Maintenance mode (MM)** is how you safely work on one node: it evacuates the VMs, marks the host **unschedulable** (no new VMs land there), and takes the local CVM down gracefully. The inviolable rules:

- **Only one node at a time** per cluster.
- When the host enters MM, **the CVM is placed in maintenance as part of the operation**, and **RF1 VMs are powered off**.
- If evacuation fails, the host stays stuck in **"entering maintenance mode"** — already unschedulable, waiting for you to fix whatever blocked the evacuation. (This is why "Exit Maintenance Mode is greyed out" → *the node is still entering* — is the exam answer.)

### Who migrates and who doesn't

The internal order when entering MM: *AHV host initiates MM → HA VMs live-migrate → pinned and RF1 VMs power off → host completes MM → CVM enters MM → CVM shuts down.*

**Live-migrated automatically**: ordinary HA VMs. **NOT migrated** (powered off instead, or untouched): **agent VMs**, **GPU-enabled VMs** (they *can* be live-migrated, but **only manually by an administrator**), **CPU/PCI passthrough VMs**, **affinity-pinned VMs**, and **RF1 VMs**. The MM dialog's **"View these VMs"** link lists them before you commit.

Exiting is the mirror image: CVM powers on → leaves MM → host leaves MM → RF1 VMs power on → migrated VMs **return to their original host** (restoring chapter 5's data locality). Procedure lives in the **Hardware dashboard** (Table view → Host → Enter/Exit Maintenance Mode, with the "Power off VMs that can not migrate" checkbox), progress in **Tasks**.

## 11.3 Starting and stopping nodes and clusters

**Shutting down one node** — preconditions: the cluster tolerates a node failure (11.1's ritual), the node is in **maintenance mode**, and you've waited **1–2 minutes** after entering MM (let replication settle). Then:

```bash
nutanix@cvm$ cvm_shutdown -P now      # on the target node's CVM
root@ahv# shutdown -h now             # then on the AHV host
```

**Starting a node**: power on the hardware; **the CVM starts automatically** with the node. Remove MM if needed, then — from **another** CVM — verify:

```bash
nutanix@cvm$ cluster status
```

> [!warning] The RF2 one-node rule
> **With RF2 you may shut down only ONE node per cluster.** If more than one node must go down, **shut down the entire cluster** — running an RF2 cluster with two nodes down risks data availability.

**Shutting down the whole cluster** (in order!): 1) upgrade NCC to latest, 2) `ncc health_checks run_all` and fix findings, 3) stop AOS-adjacent services (e.g. **FSVMs** — file server VMs), 4) shut down guest VMs (PE, or aCLI for bulk), 5) **stop the cluster and all CVMs**, 6) shut down each node. **Starting it back up**: `cluster start`, verify with `cluster status`, then FSVMs/services, then guest VMs.

## 11.4 Hardware replacement essentials

The general recipe never changes: **NCC before → replace → NCC after**. What varies is the per-component fine print:

- **Memory (DIMMs)** — non-disruptive, one node at a time, on Nutanix-qualified hardware (third-party memory: see the Third Party Hardware and Software Policy, **KB 1623**). The course details per-platform steps (remove air shrouds/risers on the NX-8150 class, etc.) — the takeaway is the pattern, not the screwdriver work.
- **HDDs and SSDs** — run NCC pre-checks, identify slots, and one non-negotiable: **verify the KMS is connected before replacing an ENCRYPTED drive** (same chapter 07 logic — the replacement must be able to fetch keys).
- **Boot/metadata drive** (single-SSD platforms) — a failed boot SSD takes the **CVM down with it** until repaired. Collect replacement info first:
  ```bash
  nutanix@cvm$ ~/serviceability/bin/breakfix.py --boot --ip=cvm_ip_addr
  ```
  Then: replace → **repair the drive** → replace the **CSR** if encrypted → add the drive back (if multiple storage pools).
- **NVMe** — Prism prompts **Remove Drive** before the physical swap; afterwards: a clean drive is added automatically, a drive with data goes through **Hardware Diagram → Repartition and Add**.
- **NICs** — the symptoms are a distinctive trio: guest VM performance drops, **Prism and nCLI become unreachable**, and **VM migration errors** appear. On NX-8150-class platforms, **NIC 1/4 are replaced via the Ultra riser, NIC 2/3 via the WIO riser**; re-enumerate if the host lost connectivity.

## 11.5 Growing and shrinking the cluster

**Adding a node** (any time; new node must share the cluster's subnet): prerequisites are docs, health checks green, no expand operation in progress, correct metadata state. The wizard (Hardware dashboard → **Expand Cluster**): discover hosts (automatically or **+Discover Hosts Manually** by hypervisor IP) → choose **node type (HCI or Storage-only)** → host networking → configure host (hypervisor imaging where needed) → readiness → expand. During expansion, **AOS versions reconcile automatically** (existing vs new nodes compared, upgrades applied as needed), and nodes are processed **in parallel** — imaging takes **a half hour or more** per node.

**Removing a node** (Hardware dashboard → node → **Remove Host**): remember to **reclaim the license**; expect it to take time (**data must migrate off first**); the Remove Host link **doesn't appear for a 3-node cluster**; Hyper-V nodes must leave their failover-cluster role first; ESXi nodes need VMs migrated and the node disconnected from vCenter first. An unreachable node offers a **force option**.

## 11.6 Life Cycle Manager (LCM) — upgrades without tears

**LCM** exists because "upgrade a Nutanix cluster" used to mean: check compatibility matrices for AOS, hypervisor, firmware, NCC, Files…, download a dozen binaries, and hope. LCM replaces all of it: it **tracks the software and firmware versions of every entity**, knows the **dependency graph**, and automates the entire sequence **without impact to running workloads**.

Its anatomy: a **framework** (the orchestrator — every communication between cluster and modules flows through it, and it acts as the **download manager** validating content) plus **modules** (independent of AOS, carrying libraries, images, metadata and **signed checksums**). **All updates are NOT reversible.**

What LCM updates: **software** (AOS, AHV, Prism, Files, Objects, PSS, NKE, NCC, Foundation), **firmware** batched per host (BIOS, BMC, boot drives, HDD, SSD, NIC, HBA, expander), and hypervisors (AHV, ESXi, Hyper-V). Firmware support is vendor-limited: **NX, Dell XC/XC Core, Lenovo HX/HX Ready, HPE DX, Fujitsu XF, Intel DCB, HPE DL G10, Inspur InMerge, Cisco UCS M6/M7**.

### The workflow — one node at a time, always

1. **The framework updates itself first** (that's why "what does LCM do first?" = **check for framework updates**).
2. Pre-checks run.
3. Updates are **batched by dependency** — the canonical example: **on NX platforms the BMC is always updated before the BIOS**.
4. For each node: pre-update actions → update → post-update actions → bring the node up.
5. **LCM waits until data resiliency is restored before moving to the next node.** Never more than one node down. On error, it **waits for you to resolve it** — it does not plough on.

The **LCM dashboard** (PC: Admin Center → LCM; PE similar) has five tabs in the ECA 6.10 baseline: **Best Practices** (default landing), **Inventory**, **Updates**, **Direct Uploads**, and **Settings** (source: Nutanix portal or local web server; auto-inventory; auto-update NCC). The console split is **version-dependent**:

- **ECA 6.10 / LCM 3.0 baseline:** PC manages PC-local services and shows software updates; PE handles software and firmware and can run an NCC check from its Updates tab.
- **Current LCM (3.4 documentation):** firmware and software updates can be performed **from Prism Central for both Prism Central clusters and registered Prism Element clusters**, subject to the current hardware/software support matrix. Do not carry the baseline “PC = software only” restriction into current versions.

Inventory is persistent **while a node stays in its chassis** — remove it and its inventory is gone.

### The recommended order (dark-site list — exam gold)

> [!important] Upgrade order
> **On Prism Central**: LCM framework → NCC → **Prism Central**.
> **On Prism Element**: LCM framework → NCC → **Foundation** → **Cluster Maintenance Utilities (CMU)** → **AOS** → **firmware** → **hypervisor** → inventory again → NCC again.
> Then the services (PSS, Files, NKE, Objects). And before upgrading PE, **Prism Central must already be at a compatible version**.

### Connected vs dark sites

**With internet**, the flow is: inventory (recommend enabling **LCM Auto Inventory** and **Auto Update for NCC**) → review Updates tab (release notes per version) → **run NCC** (CLI from PC!) → **View Upgrade Plan** → note the impact warning → **Apply Updates** → NCC again after.

**Dark sites** have two methods:

- **Local web server** — requirements read like a checklist of gotchas: Windows **IIS only** (HFS unsupported); certificates from a **trusted CA** (no custom CAs); a virtual directory literally named **`release`** with the manifest reachable at `http://<server>/release/master_manifest.tgz.sign`; **directory browsing enabled**; **MIME types** created (`.sign` → `text/plain`; `.BD/.bin/.csv` → `application/x-iso9660-image`); proxy allow-listing; and — the sneakiest — **all filenames lowercase** (Windows is case-insensitive but **the LCM framework ignores uppercase files**). Extract bundles with **WinZip ≥ 22 or `tar -xvf` — never 7zip**.
- **Direct Upload** (LCM 3.0+; PC needs ≥ **pc.2024.1**) — upload bundles through the **Direct Uploads** tab. Supported: the vendor **firmware bundles** (NX/Dell/Fujitsu/HPE/Inspur/Intel/Lenovo) and software (AOS, AHV, CMU, Files family, File Analytics, Foundation, Foundation Platforms, LCM framework, NCC). Filename decoder: **`lcm_<component>_<version>.tar.gz` = direct upload OR web server; `lcm_darksite_…tar.gz` = web server only.** Note: **Upload Bundle is not available when PE is launched from PC — log into PE directly**, and PC updates can't run during a Scale-out operation.

## Key takeaways

- **Pre-maintenance ritual**: resolve critical alerts (**encryption/KMS alerts FIRST**), Data Resiliency OK, `ncli cluster get-domain-fault-tolerance-status type=node` ≥ 1 for all nodes.
- **MM**: one node at a time; **RF1/pinned/passthrough/GPU/agent VMs don't auto-migrate** (GPU = manual live migration); exit restores host locality. Stuck "Exit MM greyed out" = still entering.
- **Node shutdown**: MM → wait 1–2 min → `cvm_shutdown -P now` → `shutdown -h now`. **RF2: one node max, else whole-cluster shutdown.** Cluster: NCC → FSVMs → VMs → cluster → nodes.
- **Drives**: KMS must be connected before encrypted-drive replacement; boot drive = CVM down until repaired (`breakfix.py --boot`).
- **LCM**: framework-first, dependency batches (**BMC before BIOS**), one node down at a time, waits for resiliency, **not reversible**. **ECA 6.10 baseline:** PE does firmware + NCC-from-UI, PC does software only. **Current LCM 3.4:** PC can perform firmware and software updates for PC and registered PE clusters where supported. Order: **framework → NCC → (PC | Foundation → CMU → AOS → firmware → hypervisor) → NCC**; dark sites = web server (IIS, `release` dir, lowercase names) or Direct Upload (`lcm_darksite_*` = web-server-only).

## Test yourself (course knowledge checks)

1. **Exit Maintenance Mode greyed out?** → ✅ **The node is still in the process of entering maintenance mode** (failed evacuation left it stuck).
2. **Entering MM with HA, pinned and scheduled VMs — which two happen automatically?** → ✅ **HA VMs live-migrate** + **pinned VMs power off**.
3. **Prism + nCLI unreachable, VM migration errors, suspected hardware fault?** → ✅ **A faulty NIC.**
4. **First step of an LCM inventory?** → ✅ **Check for framework updates.**
5. **In the Prism Element upgrade order, which component updates first after the LCM framework and NCC?** → ✅ **Foundation** (framework → NCC → Foundation → CMU → AOS → …).

---

**Next chapter:** maintenance done, upgrades green — the last skill is knowing *why it's slow*. In [[Nutanix/ECA/12_Performance_Troubleshooting|Chapter 12 — Performance Troubleshooting]] we build alert policies, decode behavioral anomalies, profile the four inefficient-VM types, and frame a performance case like Nutanix Support would.
