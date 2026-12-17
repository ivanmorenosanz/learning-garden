---
tags: [nutanix, learning, lcm, upgrades, maintenance]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 9 "Life Cycle Manager (LCM) Fundamentals" (NHCF-SPO-750-009)
---

# Chapter 09 — Life Cycle Manager (LCM) Fundamentals

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/08_Health_Fundamentals|08 — Health Fundamentals]]

**In this chapter** we meet the tool that keeps everything else in this book current: **Life Cycle Manager (LCM)**, Nutanix's framework for inventory and updates. We cover what it is and what it manages, how its one-node-at-a-time rolling upgrade works, the **inventory** step that unlocks all upgrades, and the two dashboards — Prism Element and Prism Central — where you run it.

---

## 9.1 What LCM is — and why it exists

Traditional infrastructure upgrades are complex and error-prone: multiple vendors, diverse products, high maintenance costs, manual tracking of firmware/BIOS/software versions, and out-of-business-hours execution to protect mission-critical applications. **LCM** exists to collapse all of it into centrally managed workflows — **one-click upgrades** and **guided three-step upgrade processes**.

At its core, LCM is a **framework for inventory and updates**: it determines software and firmware dependencies, intelligently prioritizes updates, and automates the upgrade process across all clustered hosts **without impact to applications or data availability**. It's accessible from both **Prism Central** and **Prism Element**, with the framework handling all communication with its **update modules**. Two architectural facts do a lot of work here:

- **The modules run independently of AOS**, each shipping its own **libraries, images, metadata, and checksums** — so Nutanix can push support for new hardware or firmware without an OS upgrade, and LCM itself can be updated on its own.
- **LCM doubles as a secure download manager**: it doesn't just fetch update content, it **validates and retrieves** it — which is what makes one-click upgrades trustworthy.

The scope is broad: LCM **tracks software and firmware versions across all cluster components** and centrally manages **AOS, Prism, Files, Objects, BIOS, storage and network devices**, plus the hypervisors **AHV, ESXi, and Hyper-V**. Software updates cover **all Nutanix platforms**; firmware updates cover certified hardware from Nutanix and select partners — **Dell, Lenovo, HPE, Fujitsu, Intel, and Cisco** — and whatever the brand (Dell, HPE, or Nutanix NX), LCM **normalizes the update process** into one unified experience. Everything it does falls into **two key functions**: **taking inventory** of the cluster, and **executing updates**.

> [!warning] LCM updates are not reversible
> There is no rollback — once applied, the only way back is a fresh upgrade forward. **Proper planning remains essential** even though the process is automated.

## 9.2 How LCM updates — one node at a time, dependencies batched

The zero-downtime promise rests on the **rolling upgrade**: LCM migrates the VMs off a host, takes the node offline, applies updates (including firmware and reboots), brings the node back into the cluster, and only then moves on. During an LCM update there is **never more than one node down at the same time**.

> [!important] Failure behavior (an exam favorite)
> If a problem occurs mid-update — say the second node of a four-node cluster fails to reboot — LCM **waits until you resolve it** before touching the next node. It will not continue automatically, and it cannot roll back, because updates are not reversible.

Before anything runs, LCM performs a series of **pre-checks** — dozens of health checks confirming the cluster is in a **healthy state**, has **enough capacity to handle host evacuations**, and has **no pending failures that could lead to data loss**. Available updates are then executed **in batches based on dependencies**, which keeps downtime minimal: for a batch, the **pre-update and post-update actions run only once**, not once per component.

> [!example] The BMC-before-BIOS dependency
> On Nutanix platforms **BIOS updates depend on BMC updates**. LCM batches the two together so that on each node the **BMC is always updated first, before the BIOS** — the dependency is honored automatically.

Per node, the rhythm is fixed: LCM chooses a node, performs any required **pre-update actions**, applies the update (specifics vary by component), carries out the **post-update steps**, brings the node back online — then waits until **cluster data resiliency returns to a normal state** before the next node. One more behavior completes the picture: **before any updates begin, LCM automatically updates its own framework if required** — at an internet-connected site it refreshes itself from the Nutanix portal first, then checks for other updates. The full maintenance-window ritual built on these rules gets the deep treatment in [[Nutanix/ECA/11_Maintenance_and_Upgrades|ECA 11 — Maintenance & Upgrades]].

## 9.3 The inventory — discovery that unlocks upgrades

An **LCM inventory** is a **discovery process that scans the physical and logical components of the cluster**: LCM communicates with each node to verify hardware components — **drives, host bus adapters, and CPUs** — the firmware and software versions running on them, and the updates available. In modern versions of both Prism Element and Prism Central an inventory **usually runs automatically every 24 hours**; administrators still trigger one manually before a maintenance window to guarantee the most recent update options. The course gives three reasons to run one:

1. **A real-time snapshot of health and versioning** — spot nodes that have drifted out of compliance or carry outdated firmware.
2. **It unlocks upgrades.** You cannot perform an upgrade without first running an inventory: it's the step that **unlocks the Upgrade button** by showing which components are actually eligible.
3. **It finds new releases.** If Nutanix publishes a critical security patch or a new AOS version, an inventory forces the cluster to **phone home** (or check the local repository) and discover the new software.

> [!important] No inventory, no upgrade
> A stale inventory doesn't just mean stale data — the upgrade interface stays **locked** until a fresh inventory identifies what's eligible. And mind the sequence: pre-checks run *after* the inventory and *before* the update; they don't replace it.

## 9.4 Running an inventory from Prism Element

The Prism Element route is the quick one: from the **Dashboard** menu select **LCM**. The **Best Practices tab is displayed by default**, offering support through **five widgets** — general prerequisites, software and firmware updates, quick access to the LCM guide, common questions from support cases, and troubleshooting resources for frequent issues. The **Inventory tab** runs the inventory and shows the software and firmware versions currently installed (what's displayed is from **the last time an inventory was run**); the **Upgrades tab** is the payoff — the upgrades available for the cluster based on that inventory.

Running one is deliberately simple: on the **Inventory tab**, select **Perform Inventory** and review the message — if you haven't previously enabled **auto inventory**, this is where you can switch it on (the demo leaves it disabled and selects **Proceed**). A progress page details the inventory steps; allow a **few minutes** for pre-checks and inventory to complete, then select **Return to Inventory**. The page now displays **all installed software and firmware on the cluster** — version information updates here if upgrades happened since the previous inventory — and you switch to the **Upgrades tab** to update software or firmware as necessary.

## 9.5 Running an inventory from Prism Central

Prism Central scales the same operation to every connected cluster, through a different door: **application switcher → Admin Center**, which opens the **Nutanix Marketplace** (browse and deploy apps such as database service, Files, Objects, Move, and Power Monitor, each with a short description and install button), then **LCM** in the left navigation pane.

> [!info] The PC LCM dashboard was reorganized
> If you know older LCM interfaces in Prism Central, things have moved: the dashboard is now organized into **Prism Element Clusters**, **Prism Central**, and **Operations History** tabs.

The **Prism Element Clusters tab** manages updates for individual Nutanix clusters directly from Prism Central, listing each connected cluster with its **connectivity status, upgrade source, LCM framework version, and last inventory run**. The **Prism Central tab** manages updates for Prism Central itself (same details, plus the **last successful operation**), and the **Operations History tab** records all past LCM actions like inventories and upgrades.

**Inventorying a Prism Element cluster:** select the cluster, then **Perform Inventory** — the **Operations column** displays *Performing Inventory* with a percentage. When it completes, select the **Inventory Successful** message for a summary pane with the cluster's details, its **installed software and firmware**, and a shortcut to **launch Prism Element** to proceed with upgrades. Or skip the detour: **Actions → Create Upgrade Plan** lists **all available upgrades** and lets you proceed **directly in Prism Central**.

**Inventorying Prism Central itself:** on the **Prism Central tab**, select the instance, then **Perform Inventory**. Two behaviors are unique here. First, at a site **with internet access**, LCM checks the Nutanix portal for a **newer LCM framework** and **updates itself first**, then checks for other available software updates. Second, you can follow along in the **Tasks panel** — **View all Tasks in Infrastructure** opens the Tasks page, and the **Task Details panel** shows the status of every inventory sub-task, so you can confirm they succeeded.

> [!tip] Budget ten to fifteen minutes
> A Prism Central inventory may take **10–15 minutes** to complete — wait for it to finish before making upgrade decisions on stale data.

One asymmetry afterwards: for Prism Central, **Inventory Successful does not display a summary pane** (unlike PE clusters). Instead, use the **Actions** button to **run upgrade pre-checks** or **Create Upgrade Plan**, which lists all available upgrades for Prism Central for you to choose from.

The two surfaces do the same job at different scopes — exactly the difference the exam probes:

| | Prism Element | Prism Central |
|---|---|---|
| **Click path** | **Dashboard menu → LCM** | **App switcher → Admin Center → LCM** (left nav) |
| **Tabs** | Best Practices (default), Inventory, Upgrades | Prism Element Clusters, Prism Central, Operations History |
| **Scope** | The local cluster | All connected PE clusters **and** PC itself |
| **After inventory** | Upgrades tab lists available upgrades | Summary pane (PE clusters) or **Actions → Create Upgrade Plan**; no summary pane for PC itself |

## 9.6 What gets upgraded, and in what order

Earlier versions of AOS split the work — some upgrades were performed in Prism Central while others required Prism Element. That divide has closed: **Prism Element cluster upgrades can now also be managed directly from the Prism Central interface**. What LCM upgrades depends on what it's pointed at:

- **Prism Central**: the **LCM framework, Prism Central itself, and the services installed in Prism Central** — Prism Self Service, Files, Nutanix Kubernetes Engine, Objects, and other Nutanix software.
- **Prism Element clusters** (upgraded through Prism Central): the **LCM framework, Foundation, Cluster Maintenance Utilities, AOS, and the hypervisor**, plus firmware updates for **BIOS, BMC, the host boot drive, and other critical hardware components**.

Notice what's held until the end: the add-on services. That's the recommended sequence at work.

> [!important] The upgrade order (memorize)
> As a best practice, **first upgrade the Prism Element and Prism Central cluster software and firmware, then proceed with add-on services** such as Prism Self Service, Files, Nutanix Kubernetes Engine, Objects, and other Nutanix solutions. The platform gets current before anything that sits on top of it.

Nutanix recommends using LCM for most upgrade activities; if you upgrade individual components manually, follow the same recommended sequence to avoid issues. The maintenance-window walkthrough that puts these rules to work is [[Nutanix/ECA/11_Maintenance_and_Upgrades|ECA 11 — Maintenance & Upgrades]].

## Key takeaways

- **LCM = framework for inventory and updates**, accessible from both Prism Element and Prism Central; a **secure download manager** whose modules (**libraries, images, metadata, checksums**) run **independently of AOS**.
- **One node at a time, never two down together**; on failure LCM **waits for you to resolve it**. Updates are **not reversible** — there is no rollback.
- Updates are **batched by dependencies** (pre/post actions run once per batch; **BMC always before BIOS**); LCM waits for **data resiliency to return to normal** between nodes and **updates its own framework first** when a newer one is available.
- **Inventory is the gatekeeper**: a discovery scan (drives, HBAs, CPUs) that runs automatically every **24 hours** in modern versions, snapshots compliance, finds new releases, and **unlocks the Upgrade button**.
- **PE route**: **Dashboard menu → LCM** → Best Practices tab (default, **five widgets**) → **Inventory tab → Perform Inventory** → **Upgrades tab**.
- **PC route**: **App switcher → Admin Center → LCM** → tabs **Prism Element Clusters / Prism Central / Operations History**; a PC inventory takes **10–15 minutes** and shows **no summary pane** — use **Actions → Create Upgrade Plan**.
- **Order matters**: cluster software and firmware (AOS/Prism, hypervisor, BIOS/BMC/boot drive) **before add-on services** (Files, Objects, NKE, Self Service).

## Test yourself (course quiz)

*Passing score: 3 questions.*

1. **What is the discovery process that scans cluster components and unlocks the ability to perform upgrades?**
   - ☐ Cluster Maintenance Utility
   - ☐ Automatic Pre-check Scan
   - ✅ **LCM Inventory process**
   - ☐ Metadata Refresh Service

   *The inventory unlocks the Upgrade button; CMUs are software components, pre-checks run after the inventory, and metadata refresh is only a secondary result.*

2. **Which best practice should be followed regarding the sequence of upgrades when using Life Cycle Manager?**
   - ☐ Update add-on services before upgrading cluster software.
   - ☐ Update firmware before upgrading the hypervisor.
   - ✅ **Update cluster software and firmware before add-on services.**
   - ☐ Update the hypervisor before updating the LCM framework.

   *AOS/Prism and firmware first, then add-on services like Files or Objects.*

3. **How many nodes does LCM take offline at a time to ensure application availability during updates?**
   - ✅ **Only one node at a time.**
   - ☐ Up to two nodes at a time.
   - ☐ All nodes in a single block.
   - ☐ Half of the nodes in a cluster.

   *Never more than one node is down simultaneously.*

4. **What happens if LCM is initiated at a site with internet access and a newer LCM framework is available?**
   - ☐ LCM skips its own update to perform the AOS upgrade.
   - ✅ **LCM automatically updates itself before checking for updates.**
   - ☐ LCM prompts the admin to manually download the binary.
   - ☐ LCM disables the inventory until AOS is manually updated.

   *LCM updates its own framework automatically, independently of AOS.*

5. **Before a maintenance window, the "Create Upgrade Plan" button on the LCM dashboard in Prism Central is unavailable. What should the administrator do?**
   - ✅ **Perform an LCM inventory.**
   - ☐ Upgrade the AOS version through the Prism Element UI.
   - ☐ Enable the Nutanix Pulse service to refresh the metadata.
   - ☐ Download the upgrade libraries from the Admin Center.

   *Only the inventory shows which components are eligible and unlocks the upgrade interface.*

6. **On a 4-node cluster, LCM updates the first node successfully, but a problem prevents the second node from rebooting. What happens?**
   - ☐ LCM continues the update on the third node automatically.
   - ✅ **LCM waits for the admin to resolve the problem.**
   - ☐ LCM initiates a cluster-wide rollback to the last version.
   - ☐ LCM migrates all VMs to Node 1 and restarts the update.

   *LCM stops so multiple nodes are never down at once; there is no rollback, because updates are not reversible.*

---

With that, the NHCF path is complete — it ends here with only a feedback survey (there is no final assignment), so this quiz is your last checkpoint. The natural next step in this vault is the deep track, [[Nutanix/ECA/ECA|Nutanix ECA]], which expands this chapter into the full maintenance workflow of [[Nutanix/ECA/11_Maintenance_and_Upgrades|ECA 11 — Maintenance & Upgrades]] and takes you well past what the **NCA certification** (the exam this path prepares you for) demands. When you're ready to revise, the full chapter list lives at [[Nutanix/NHCF/NHCF|the NHCF index]].
