---
tags: [nutanix, ahv, vm, ngt, projects, x-play, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 4 "Creating and Managing VMs"
---

# Chapter 04 — Creating & Managing VMs

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/03_Managing_Images|03 — Managing Images]] · Next: [[Nutanix/ECA/05_Cluster_Storage|05 — Cluster Storage]]

**In this chapter** we do the core administrative job: **virtual machines**. We'll build one through the Prism Central wizard (and understand every tab), turn it into a **template** for mass deployment, install **Nutanix Guest Tools** so the platform can see inside the guest, organize users and resources into **projects** with quotas, keep VMs where they belong with **affinity policies**, and finally automate the boring parts with **X-Play playbooks**. This is the longest chapter of the course — but it's also where most day-to-day work happens, so take it slowly and keep Prism open next to it if you can.

---

## 4.1 PE vs PC for VMs — a one-sided fight

The comparison from chapter 1 gets sharper here. Prism Element can create, update, clone, migrate, power and snapshot VMs one at a time. Prism Central does *all of that* plus the features this chapter is about — and critically, it does them **on many VMs at once**:

| Aspect | Prism Element | Prism Central |
|---|---|---|
| Scope | One cluster | All clusters, **bulk operations** |
| VM ops | Create, update, clone, migrate, power, console, snapshot, NGT | All PE ops **plus**: affinity policies, NGT policies, VM **templates**, efficiency & anomaly toggles, playbooks, categories, catalogs, ownership |

> [!tip] Recommendation (course's, and mine)
> **Use Prism Central even for small single-cluster deployments.** The VM details page in PC alone is worth it — including **23 metrics charts**, plus console, recovery points, alerts, events, NICs, disks, categories and app relationships.

## 4.2 Before you click "Create VM" — the prerequisites

A VM is a spec sheet: compute, memory, disks, network, and a way to customize the guest OS. Let's inventory what you need lined up:

**Network.** Every vNIC binds to a virtual network, and each virtual network binds to a **single VLAN** (chapter 2). Whether that network is *managed* (IPAM) or *unmanaged* determines whether Prism can auto-assign addresses.

**Images.** The ISO or disk image to boot or attach (chapter 3), attached as disk or CD-ROM.

**VirtIO drivers (Windows guests).** Nutanix's paravirtualized drivers (ethernet, RNG, SCSI controllers, serial) for stability and performance. Two formats matter: the **VirtIO ISO** for fresh installs (attach it *plus* the Windows ISO — two CD-ROMs), and the **MSI installer** for updating an existing VM. Windows Server 2008 R2+ / Windows 7+ are supported; older guests need **KB3033929** for SHA-2 signatures; **Secure Boot requires VirtIO ≥ 1.1.6**. (You'll find them on the Support & Insights Portal.)

**UEFI or BIOS.** AHV supports both boot modes, plus **Secure Boot** and **vTPM** under UEFI. The mental model: BIOS blindly boots whatever it finds; **UEFI checks the boot loader against firmware policies and certificates**, so only signed components run. One sharp edge:

> [!warning] Boot mode is a one-way door
> You **cannot convert** a VM using IDE disks or legacy BIOS to Secure Boot. Choose UEFI at creation if you'll need it. (The BIOS↔UEFI choice itself is fixed after creation; Secure Boot can be toggled later.)

**Guest customization — Sysprep vs Cloud-Init.** To clone VMs at scale, the guest OS must be *anonymized* first:
- **Sysprep** (Windows) strips machine-specific **SIDs** and hardware info, optionally consuming an **answer file** (XML) for unattended setup.
- **Cloud-Init** (Linux) applies a config at first boot: locale, hostname, SSH keys, users, packages, files. It must be pre-installed in the image you're cloning.

**Categories.** Optional at creation, but assign them from day one — protection policies (ch. 06) and affinity (this chapter) will consume them.

## 4.3 The Create VM wizard — four tabs, no surprises

From the VMs dashboard, **Create VM** opens a wizard with four tabs. Walking it once carefully is the best preparation for both real work and the exam:

1. **Configuration** — name, description, cluster, and **number of VMs** (yes: one spec, many VMs, with automatic sequential numeric suffixes). vCPUs, cores per vCPU, memory. Under *Advanced Settings*: **memory overcommit**, and **advanced processor compatibility** — which enables safe live migration between different CPU generations of the same vendor (a lifesaver on mixed-generation clusters).
2. **Resources** — disks and network. Disks come in two flavors: **CD-ROM** (empty or with an image — this is where the Windows ISO + VirtIO ISO go) and **Disk** (pick the **storage container** and capacity in GB). Then boot mode: **BIOS** (with priority order) or **UEFI** — with the reminder that disk image formats differ between them. UEFI unlocks the **Shield settings**: **Secure Boot** (with Windows Defender Credential Guard if the image supports it) and **vTPM**.
3. **Management** — categories, optional **Default-Storage policy**, timezone, agent VM flag, and your sysprep/cloud-init scripts.
4. **Review** — everything editable before you commit.

> [!info] Number of VMs
> The "number of VMs" field creates identical siblings with numeric suffixes (`web-000`, `web-001`, …) **on the same cluster**. For true multi-cluster deployment from one source, use templates + Advanced Deploy or an OVA from URL (below).

## 4.4 Templates and OVAs: scaling VM creation

Creating VMs one by one doesn't scale. Nutanix gives you two mechanisms to stamp them out:

**VM templates** capture a VM's configuration *and contents* (guest OS + installed apps) as a versioned master copy. Make one via **Actions → Create VM Template** on an existing VM; the template's **Versions** page manages which version is active. Deploying is **Deploy VMs** — name, cluster, count, starting index — with an **Advanced Deploy** option to modify properties and networks first.

> [!example] "Allows users to override at VM deployment"
> If you check this on a template, users deploying from it can change the **script type and configuration method** (i.e. pick their own customization script instead of the baked-in one). Exam question — don't confuse it with changing hardware.

**OVAs** are the portable interchange format. **Export as OVA** packages a VM (choose **VMDK or QCOW2** disk format) for download or sharing; the OVAs dashboard can then deploy, download, rename or delete them. The asymmetry to remember when *uploading*:

> [!important] OVA upload source rules
> **Local file source → one target cluster only. URL source → multiple clusters.** So "deploy a VM across multiple clusters from one artifact" = **upload the OVA from a URL**.

## 4.5 Nutanix Guest Tools (NGT) — the platform's eyes inside the guest

By default, Nutanix manages your VMs from the outside. **NGT** is the in-guest agent framework that lets the platform act *inside* — and it's **bundled with AOS**, so there's nothing extra to license. The package contains five pieces: the **installer**, the **Nutanix Guest Agent (NGA)** service (CVM ↔ guest communication), the **VirtIO package**, the **VSS package** for application-consistent snapshots, and a dedicated **Python** runtime so NGA never fights the guest's own Python.

What NGT unlocks — this list is why you care:

- **Self-Service Restore (SSR)** — file-level recovery from VM snapshots by *users*, without admins.
- **VM mobility** — ESXi ↔ AHV migration, in-place hypervisor conversion, cross-hypervisor DR.
- **VSS requestor** — application-consistent snapshots on Windows (script-based quiescing on Linux).
- **Static IP preservation after DR failover** — the chapter 6 superpower, requires an IPAM network at the recovery site.
- **In-guest script execution** on recovery — automating the "start the app in the right order" dance.

**Installation differs between the consoles** (a favorite exam topic):

| | Prism Central | Prism Element |
|---|---|---|
| Scope | **One or many powered-on VMs at once** | **One VM at a time** |
| Flow | Actions → **Install NGT** → choose features (SSR, VSS) and restart behavior → **Confirm & Enter Password**. Fully automated — no guest login, no manual steps | **Manage Guest Tools** dialog: NGT must be **enabled first**, then installed inside the guest (or silently on Windows); the NGT ISO mounts in an empty CD-ROM |

Note the small print: **NGT cannot be enabled on powered-off or disabled VMs**, and after installation a **restart is required** — schedule it (the dialog lets you defer it to a date and time, which is the recommended path outside maintenance windows).

## 4.6 Projects & Prism Self Service: delegating safely

Sooner or later a team asks for VMs "just like cloud". Nutanix's answer is **Prism Self Service (PSS)** — **AHV clusters only** — where users create their own VMs from catalogs, bounded by **projects**. A **project** bundles: a set of users (from AD/IdPs), the resources they may use (clusters, VLANs, VPCs, quotas), and the entities they can consume (templates, images in the catalog).

Two roles define the delegation model, and both come with fine print:

| Role | Powers | The fine print |
|---|---|---|
| **Self-Service Administrator** | Create projects, add users, publish templates/images, set quotas | Has access to **ALL VMs on the cluster**, including non-project ones — and once assigned, **PC admin cannot limit that access**. Best practice: a dedicated AD group just for these admins |
| **Project User** | Consume what the project allows | Custom GUI: sees only their own VMs; **no alerts, events or metrics** |

Setting up PSS as an admin: configure AD first, then **Admin Center → IAM → Roles → Self-Service Admin → Add Authorization Policy** (Choose Role → Define Scope → Assign Users). Publish content with **Actions → Add to Catalog** on a VM or image — remember from chapter 3 that a catalog item is a **copy**, independent of its source.

> [!info] Who can add VMs to the catalog?
> The built-in roles that can: **Prism Central Admin** and **Prism Self Service Admin**. (Exam "choose two".)

Projects themselves are managed in **Admin Center → Projects** — create, name, pick ADs/IDPs (project admins can only add users from *those* directories), assign a project admin. The **Infrastructure** tab wires up the resources: the local Nutanix account, then clusters + VLANs (choosing a cluster is **mandatory**), optional VPCs/subnets, and finally **resource quota limits** — **vCPU, memory, storage**. Chapter 9 shows where those quotas surface for reporting.

## 4.7 Managing running VMs: update, clone, migrate

**Updating a VM** reopens the same wizard. What you *can* change: name, CPUs, memory, disks (only **capacity and bus type** — not allocation or container), NICs, categories, timezone, GPUs (passthrough ↔ vGPU, multiple vGPUs), flash mode, Secure Boot toggle. What you *cannot*: the **cluster** (cross-cluster moves need **Nutanix Move**, chapter 08; within the cluster use **Migrate**), and the **boot mode** (BIOS↔UEFI is permanent).

> [!warning] Hot-plug rules (classic exam trap)
> CPU and memory **can** be hot-plugged on a powered-on VM, but:
> - **only one hot-plug operation at a time** (change CPUs → save → then memory),
> - **cores per CPU cannot be changed while powered on**.
> And to **remove** resources (right-size an over-provisioned VM), the VM **must be powered off** — only *adding* is hot.

**Cloning** supports up to **250 VMs** per operation, can change names/count/compute/NICs in Advanced Configuration — but **cannot add or remove disks**, and Secure Boot can't be introduced unless the source had it. Customization during clone works like at creation: sysprep/cloud-init, where AOS builds a **temporary ISO** containing the script (files for Windows go into that ISO; Linux gets files copied into the VM).

**Migration** within the cluster is live (**Actions → Migrate**); since **AOS 6.8** it uses *micro stunning* — briefly freezing VMs whose memory writes outpace replication to move them faster. **Migrate Across Clusters** appears in the Actions menu but is greyed out when **PC has only one registered cluster**. And the **Acropolis Dynamic Scheduler (ADS)** automates anti-hotspot migration: it runs **every 15 minutes**, and if a node stayed **above 85 % utilization for those 15 minutes**, it moves VMs off. CPU hotspots look at the last **10 minutes**; storage at the last **40 minutes** (smoothed). **ADS never watches memory or network.** During maintenance mode, evacuations are automatic — with exceptions the exam loves:

> [!important] What does NOT auto-migrate during maintenance mode
> Agent VMs, **GPU-enabled VMs** (live migration possible but **manual only**), CPU/PCI passthrough VMs, affinity-pinned VMs, and RF1 VMs. These get powered off (or stay), not moved.

## 4.8 Affinity policies: controlling placement

Sometimes *you* care where a VM runs. Two needs, two policy types:

- **VM-Host affinity** — "this VM may only run on these hosts". In **PC** it's **category-based**: pick a **VM category** and a **host category**; the policy enforces on every power-on and migration, with a compliance report and re-enforce button. In **PE** it's manual pinning, one VM at a time.
- **VM-VM anti-affinity** — "these VMs must never share a host" (so one node failure can't kill both nodes of a cluster-in-a-VM). **PC doesn't support it**; in **PE it's CLI-only** (create a group, add VMs, apply anti-affinity to the group).

> [!warning] The single-host category trap
> If your policy's host category contains only **one host** and that host dies, the VM has nowhere to restart — PC literally warns you before allowing creation. Always include **multiple hosts** (or multiple categories covering multiple hosts).

And a subtle interaction with HA: VM HA **respects affinity rules**. A VM pinned to hosts A+B will **not** be restarted on C or D if both A and B fail — "VMs will not be restarted" is the exam answer. HA itself has two modes: **Default** (best effort) and **Guarantee** (PE: Settings → Data Resiliency → *Enable HA Reservation* — reserves capacity so every VM is guaranteed a restart seat).

## 4.9 Storage policies: per-VM storage control

Chapter 5 will configure compression, dedup and encryption at the **storage container** level, inherited by everything inside. **Storage policies** override that *per VM* — via categories, of course (the chapter 3 pattern again). Rules worth memorizing:

- **AHV-only** — on an ESXi cluster you simply **cannot create** a storage policy.
- Unique name; must differ from container defaults in at least one setting; **categories are mandatory** (policy → category → VMs, never policy → VM directly).
- **Multiple categories can share one policy; one category cannot belong to multiple policies.**
- **Encryption, once enabled, can never be disabled** — and deleting the policy leaves already-written data encrypted while new writes are plain.
- QoS is set as **IOPS** (value must be **> 99 or = −1**) or throughput.

## 4.10 X-Play playbooks: automation with a trigger

Finally, the payoff of everything above: **playbooks** — *trigger + ordered actions* — automate exactly the repetitive fixes you'd otherwise do by hand at 3 AM. Find them in **Intelligent Operations → Playbooks**.

The course's worked example is a masterpiece of the genre — *auto-remediate a memory-constrained VM*:

1. **Trigger**: the alert "VM memory constrained" (filter by severity; scope by category or specific VMs).
2. **Acknowledge the alert** (so humans know a machine is on it).
3. **Slack message** — token + channel; the **Parameters** link injects alert fields (trigger, time, description, entity).
4. **VM Recovery Point** — snapshot before touching anything (with a TTL, e.g. 15 days).
5. **VM Add Memory** — hot-add 1 GB (works because memory hot-plug exists; note **ESXi VMs can't grow past 3 GB** this way due to vSphere limits).
6. Second **Slack message** with the result.
7. **Resolve Alert**.
8. Save — and configure **autopilot** (how many automatic retries before escalating to a human).

**User impersonation** lets the playbook run *as another user's permissions* — create a custom role with the **user impersonation + playbook permissions** (Admin Center → IAM), then an authorization policy assigning your executor account. Small print: a local user must have **logged in at least once** to be selectable.

## Key takeaways

- **PC over PE for VMs** — bulk ops, templates, affinity, playbooks. UEFI/Secure Boot is chosen at creation and **can't be converted** later.
- **NGT** = agent inside the guest enabling SSR, app-consistent snapshots, VM mobility, **static IP preservation on DR failover** (IPAM). PC installs it en masse; PE one VM at a time and enable-first.
- **Hot-add** anything, **one operation at a time, never cores; removal needs power-off.** Clones: max **250**, no disk changes.
- **ADS** moves VMs off nodes > 85 % for 15 min; **GPU/pinned/passthrough/RF1/agent VMs never auto-migrate**.
- **Affinity**: PC = category-based VM-Host; **VM-VM anti-affinity = PE CLI only**. HA respects affinity — pinned VMs may not restart elsewhere.
- **Storage policies are AHV-only**, category-mandatory, and **encryption via policy is irreversible**.
- **Playbooks** = trigger + actions; run-as via user impersonation; autopilot retries before escalating.

## Test yourself (course knowledge checks)

1. **Removes SIDs and hardware-specific info for cloning?** → ✅ **Sysprep**.
2. **Template with "Allows users to override at VM deployment" checked — what can users change?** → ✅ The **script type and configuration method** when deploying from the template.
3. **Two roles to configure in a Project?** → ✅ **Project User** + **Self-Service Administrator**.
4. **Built-in roles that can add VMs to the PC catalog (choose two)?** → ✅ **Prism Central Admin** + **Prism Self Service Admin**.
5. **NGT differences PC vs PE (choose two)?** → ✅ In PE, NGT must be **enabled on the guest first** and installs **one VM at a time**; PC installs directly from the console (password entry, no guest login).
6. **Purpose of Projects (choose two)?** → ✅ Group/manage VMs & resources by business unit; ✅ allocate & track **resource quotas**.
7. **Can't assign categories or add disks when cloning 10 VMs?** → ✅ **VM clones don't support category assignment or adding disks.**
8. **True/False: hot-plug memory AND CPU cores in one operation?** → ✅ False — one hot-plug at a time; **cores can't be hot-plugged at all**.
9. **Deploy a VM across multiple clusters?** → ✅ **Upload OVA from URL**.
10. **GPU VMs didn't auto-migrate during maintenance mode — why?** → ✅ **GPU VMs require manual live migration.**
11. **Migrate Across Clusters greyed out?** → ✅ **PC has only one registered cluster.**
12. **VMs pinned to CDEV6-1 & CDEV6-4; both hosts fail — what happens to the VMs?** → ✅ **They will not be restarted** (HA respects affinity).
13. **Keep two VMs off the same node?** → ✅ **PE CLI VM-VM anti-affinity policy.**
14. **Storage policy (encryption/compression) for five VMs on ESXi?** → ✅ **Impossible — storage policies are AHV-only.**
15. **Automatically add RAM to memory-constrained VMs with no manual intervention?** → ✅ **Create a playbook triggered by the memory-constrained alert.**

---

**Next chapter:** VMs are running — but every disk they use sits on the shared storage pool. In [[Nutanix/ECA/05_Cluster_Storage|Chapter 05 — Cluster Storage]] we descend into the Distributed Storage Fabric: replication factor, containers, volume groups, and the efficiency features (dedup, compression, erasure coding) that decide how much of that pool you actually get to use.
