---
tags: [nutanix, learning, prism-central, vm-management, ahv]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 6 "VM Management Fundamentals" (NHCF-SPO-750-006)
---

# Chapter 06 — VM Management Fundamentals

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/05_Prism_Categories|05 — Prism Central Categories]] · Next: [[Nutanix/NHCF/07_Performance_Fundamentals|07 — Performance Fundamentals]]

**In this chapter** the platform gets its workloads. Chapters 01–05 built the cluster, storage, networks, images and category tags; now we create and manage the **virtual machines** that consume them. Five demos walk the VM lifecycle in Prism Central: creating a VM, hot-adding resources to a running VM, cloning (up to **250** at once), capturing a **recovery point**, and exporting a VM as a portable **OVA/QCOW2** file. The full-depth treatment of projects, templates, NGT and affinity lives in [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]].

---

## 6.1 The VMs dashboard — one list, every action

A **virtual machine** is a software computer — it runs an OS and applications like a physical one but borrows its CPU, memory and storage from a host server, letting multiple independent systems (Windows and Linux side by side) share one piece of hardware and making crash recovery far easier.

Once a VM exists, you manage it from the **List tab of the VMs dashboard in Prism Central** — the **global operations command for your virtual estate**: where Prism Element shows the local view of one cluster, PC aggregates every VM across the infrastructure — on premises, at the edge, or in the public cloud — with a **broader set of management capabilities than Prism Element**. The click pattern never changes: **select the VM's checkbox, click the horizontal ellipsis (three-dot icon), choose the action from the dropdown**; some actions apply to one VM at a time, others run on **multiple VMs simultaneously**.

![[06m01_Actions menu.svg]]
*The VM Actions menu in Prism Central — every operation in this chapter starts here.*

From the List tab you can update a VM's configuration, **clone or delete** it, **start it up or shut it down**, **manage categories** (the tags from [[Nutanix/NHCF/05_Prism_Categories|05 — Prism Central Categories]]), **run playbooks**, and **enable or disable efficiency measurement** — plus the data-protection and export actions later in this chapter.

> [!info] Going deeper
> The full set is documented in the *Managing a VM through Prism Central (AHV)* section of the **Prism Central Infrastructure Guide** on the Support & Insights Portal.

## 6.2 Creating a VM — the five-page walkthrough

Creation is straightforward only when the pieces already exist: **networks, disk images and categories must be configured in advance**, and the cluster should be **healthy** — all hosts online, no serious alerts, enough **free storage** and available networks. With **AHV** as the hypervisor, VMs are created directly from PC: **Compute → VMs → Create VM**, then five pages.

**Configuration.** Name the VM (description optional), then assign a **project** — the *governance bucket* that implements **resource quotas**, defines who owns and manages the VM, restricts it to specific **VLANs or VPCs**, and enables **self-service**. A super admin can skip it, but a project is the move from simple virtualization to a true private cloud; with no custom projects configured the field is grayed out and the VM lands in the **default internal project**. The **Cluster** field decides where the VM physically lives and **filters the rest of the wizard** — only that cluster's networks appear in the subnet dropdown, and only its locally present disk images are offered. Set **CPUs, cores per CPU and memory** (the demo keeps defaults) and select Next.

**Resources.** Attach **disks and networks**: a **boot volume** holds the OS, **secondary disks** serve databases, logs or user files, and an empty **CD-ROM** can **mount ISO images while the VM is still running**. The demo adds a CD-ROM and a boot disk, then attaches a pre-configured **unmanaged network**. Two NIC settings matter. **Network Connection State** is the virtual plug — **Connected** gives network access at power-on, **Disconnected** leaves the OS reporting *network cable unplugged*. **Attachment Type** handles **VLAN tags**: **Access — the default** — assigns one specific subnet; **Trunked** carries **multiple VLANs simultaneously** over a single connection. The demo confirms **Connected + Access** and saves.

**Boot Configuration.** Choose the firmware deliberately — the one setting you can't revisit:

| Firmware | Partition scheme | Character |
|---|---|---|
| **Legacy BIOS** | **MBR** | The traditional interface, standard for decades |
| **UEFI** | **GPT** (GUID partition table) | Modern successor — faster, more secure, advanced hardware features |

UEFI optionally enables **secure boot**: only an OS bootloader **signed with a digital signature the firmware trusts** will boot.

> [!warning] Pick firmware *before* the OS install
> A VM **cannot switch from Legacy BIOS to UEFI after the OS is installed** — BIOS requires MBR disks, UEFI requires GPT, so flipping it later fails with **"No bootable device found"**. The demo picks BIOS.

**Boot Priority** sets which device is checked first for an OS: **CD-ROM first** for the initial build (booting a Windows/Linux installation ISO), **Disk first** for everyday boot into the installed OS, **Network boot** for large-scale environments that image VMs over the network. The demo keeps the default order.

**Management.** Assign one or more **categories** and the VM inherits **backup, security or DR policies**, micro-segmentation traffic rules, protection plans, or cluster placement with no further manual customization. The **time zone** sets the VM's real-time clock so its log timestamps match Prism alerts and events (databases and scheduled tasks depend on the system clock). The **Agent VM** option marks infrastructure VMs — a Nutanix Files controller, a security appliance, a virtual firewall or caching engine — that are **first to power on when a host starts and last to power off** when it shuts down. **Guest customization** replaces manual first-login setup with scripts — **cloud-init for Linux, Sysprep for Windows** — setting a hostname, joining an AD domain, creating user accounts, or injecting SSH keys. The demo leaves the defaults.

**Review.** Check the configuration, select **Create VM**, watch the **Tasks dashboard** — the new VM appears listed **powered off** and ready for use.

## 6.3 Updating VM resources — hot-add without downtime

The second demo answers the classic 2 PM question: a production VM is slow and users are on it. Nutanix lets you update a VM's **CPU and memory while it is powered on** — a **hot-add**. The philosophy is right-sizing: start small and grow only when **telemetry** shows it's necessary — size for the *average daily load* and temporarily boost for the exceptions (end-of-month financial processing, data migrations, heavy indexing), with users never the wiser.

> [!important] Hot-add rules (exam favorites)
> - You can **hot-add** CPU and memory on a powered-on VM, but you **cannot hot-remove** them.
> - **Only one resource can be updated per hot-add operation** — two simultaneous hot-adds are rejected.

> [!example] The demo's failed double update
> After **Actions → Power Operations → Power On**, the demo opens **Update → General Configuration**, changes *both* CPU and memory, and hits Save — the task **fails**. Sequential works: change only the **CPU**, Save; hot-add **memory**, Save. The Details page confirms both new vCPU and memory values.

> [!tip] Multiple changes? Power off first
> For a VM **not in use**, skip the one-at-a-time dance: power it off and batch multiple updates in a **single operation** — the demo restores the original CPU and memory in one save, without issue.

## 6.4 Cloning a VM — same configuration, many copies

A **clone** has the **same configuration as the original VM** — the time-saver whenever several similar machines are needed quickly. Open it from the VMs dashboard via the **Actions menu** or a **right-click** on the VM (both expose the same options) → **Clone**, collecting:

- **Name** — the **Index** field is grayed out for single clones; an index is **automatically appended when multiple clones are created**.
- **Project and Cluster** — clones **inherit the source VM's project and category associations** (the project can be verified or changed); the Cluster field picks the deployment target. Both are grayed out in the demo: no custom projects exist, and only **one cluster is registered** with this PC instance.
- **Number of Clones** — 1 in the demo.

> [!important] The 250-clone limit
> Production supports **up to 250 clones in a single cloning operation** — a number the quiz tests directly.

- **Guest Customization** — OS-level customization during cloning. The demo warns that **Windows guest customization is disabled because NGT is not set up**; with NGT, clones can set a hostname, join an AD domain, input a Windows product key, add SSH keys, or configure sudo access on Linux.
- **Advanced Configuration** — the same fields as the Create VM pages, pre-filled with settings **inherited from the source**, should you need to adjust the clone.

**Clone VM** submits a task to the Tasks dashboard; the copy appears **powered off** and ready. For reusable golden images, the deeper pattern — **templates** — is covered in [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]].

## 6.5 Recovery points — a restorable moment in time

A **recovery point** is a point-in-time snapshot of a VM capturing **two things simultaneously**: the **data** (a **pointer-based snapshot of the virtual disks**) and the **metadata** (CPU, memory, network settings) — because on recovery you want the VM to **power on with its NICs and memory exactly as they were**.

> [!important] "Snapshot" vs "recovery point"
> The terms are used interchangeably, but precisely: **snapshot** usually means the **local pointer-based state on a single cluster, managed via Prism Element**; **recovery point** is the **Prism Central** term — the restorable entity, including **VM configuration, disk pointers and replication status**.

Right-click the VM (or use the Actions menu) → **Data Protection → Create Recovery Point**. The **Name** defaults to *when* the point was taken and is editable. The other options each carry a subtlety:

- **Expiry date** — the **time to live** for the recovery point's metadata and unique data blocks; an automated *delete-after* tag that triggers backend cleanup.

> [!warning] Expiry is not instant free space
> At expiry the **pointers are removed immediately**, but physical blocks are **cleaned up asynchronously** — on a cluster at **95% utilization**, reclaiming free space can take **minutes to hours**, depending on system I/O load.

- **Consistency level** — the default is **crash consistent**; the upgrade is where databases live:

| Level | How it captures | Right for |
|---|---|---|
| **Crash consistent** (default) | Data on disk at the exact **microsecond** of capture — fast | Most **web servers and stateless apps** |
| **Application consistent** | **NGT** talks to the guest OS — **VSS for Windows, scripts for Linux** — flushing **in-flight RAM data to disk** *before* the snapshot | **Databases like SQL or Oracle** |

- **Replicate to another cluster** — sends the recovery point to a **physically separate failure domain**, decoupling it from the source cluster's availability.

The demo keeps defaults, selects **Create**, watches the task on the PC **Tasks** page, and finds the result on the VM's **Details → Recovery Points tab**, which lists points created **both manually and automatically**.

## 6.6 Exporting a VM as an OVA (QCOW2) — the portable shipping container

The last demo takes a VM out of the cluster entirely. Exporting as an **OVA (Open Virtualization Archive)** packages the **hardware configuration, metadata and virtual disks into a single standardized file** — a portable shipping container whose purpose is **interoperability**: built on the **OVF specification**, a VM created on **AHV** can be understood and deployed on **VMware ESXi, OpenStack, or even a local VirtualBox instance**.

> [!example] Why export?
> **Sharing a golden setup** — a Linux server hardened over weeks with security patches and custom software goes to a branch office or customer as an OVA; they import it into their own Nutanix cluster and it's running in minutes. **Migration bridging** — legacy VMs moving **from ESXi to an AHV cluster**, with the OVA as the bridge.

Prism Central smooths that second case by letting you **choose the export disk format: `VMDK` for VMware, `QCOW2` for Nutanix** — hence the demo's title, "Exporting a VM as a QCOW2 File." The path: VMs dashboard → **Actions menu → Other Actions → Export as OVA** → name the file, choose the format, **Export**. Track it on the **Tasks dashboard** (a few minutes); when the task succeeds, the **OVAs dashboard** lists the export, and from there you can **download an OVA, deploy it as a VM, or import an OVA for deployment**.

Deploying reverses the trip: select the OVA → **Deploy as VM** opens configuration options **similar to the Create VM process**. You can customize, but since an OVA exists to deploy a standard *templatized* VM, the demo keeps all defaults — and the new VM appears with a name indicating it was deployed from an OVA file.

---

## Key takeaways

- All VM management starts the same way: PC **VMs dashboard → List tab**, select the VM's checkbox, click the **horizontal ellipsis** — some actions run on **multiple VMs simultaneously**, and PC is **broader than Prism Element**.
- The Create VM wizard walks **Configuration → Resources → Boot Configuration → Management → Review**; the **Cluster** field filters subnets and disk images to that cluster, and **BIOS vs UEFI** must be chosen *before* the OS install (MBR vs GPT — switching later gives *"No bootable device found"*).
- **Hot-add** CPU/memory on a powered-on VM — **one resource per operation**, never hot-remove; power off to batch multiple changes.
- **Cloning** copies configuration (up to **250 clones in one operation**) and inherits the source's **project and category associations**; Windows guest customization needs **NGT**.
- A **recovery point** captures **data (vDisk pointers) + metadata (CPU/RAM/network) simultaneously** — the Prism Central restorable entity; default is **crash consistent**, while **application consistent** uses **NGT** (VSS/scripts) to flush in-flight RAM for databases.
- **Expiry** removes pointers immediately but reclaims physical blocks **asynchronously** — free space can lag minutes to hours on a busy cluster.
- **Export as OVA** = hardware config + metadata + disks in one portable file, as **`VMDK` (VMware) or `QCOW2` (Nutanix)**; the OVAs dashboard can **download, deploy or import**.

## Test yourself

The course quiz — **7 questions, passing score 3**. The first five come straight from the demos; the last two reach into **affinity policy** territory, covered in depth in [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]].

**Question:** Which specific component is required to capture in-flight RAM data when creating an application-consistent recovery point?

- ☐ Nutanix Flow Microsegmentation
- ✅ Nutanix Guest Tools (NGT)
- ☐ Nutanix Cloud Clusters (NC2)
- ☐ Nutanix Move Migration Tool

*NGT lets Nutanix software talk to the guest OS to flush buffers to disk; Flow is security policy, NC2 is hybrid cloud, Move is migration.*

**Question:** What are the two primary elements captured simultaneously during the creation of a VM recovery point?

- ✅ Disk data and VM metadata
- ☐ Task logs and alert history
- ☐ Hypervisor logs and BIOS settings
- ☐ Project quotas and vNIC tags

*A recovery point captures vDisk pointers plus the VM's CPU/RAM/networking configuration; logs and quotas are management entities, not the point-in-time state.*

**Question:** What is the maximum number of virtual machine clones that can be created in a single operation?

- ☐ 50
- ☐ 100
- ✅ 250
- ☐ 500

*Nutanix supports up to 250 clones in a single production cloning operation.*

**Question:** An administrator needs to move a hardened Linux server from an on-premises Nutanix AHV cluster to a customer's remote Nutanix environment. The customer requires the exact hardware configuration and virtual disks to be delivered in a single portable file. Which action should the administrator perform in Prism Central to meet this requirement?

- ☐ Create a local VM snapshot
- ☐ Clone the VM across clusters
- ☐ Create a new VM recovery point
- ✅ Export the VM as an OVA

*OVA packages hardware config, metadata and disks into one portable, interoperable file; snapshots and recovery points are for restoration/protection, and cloning creates an instance, not a file.*

**Question:** A database administrator reports that a production SQL server is experiencing a sudden CPU performance bottleneck during a busy Tuesday afternoon. To avoid downtime, the infrastructure team must increase the vCPU count immediately while the VM remains operational. Which resource management feature should the team utilize to resolve the performance issue?

- ✅ Hot add resource operation
- ☐ VM-Host affinity policy
- ☐ Recovery point replication
- ☐ Memory overcommit feature

*Hot add increases CPU/memory on a powered-on VM without user interruption; affinity controls placement, replication is DR, overcommit manages existing resources rather than adding more.*

**Question:** A company is setting up a new environment and wants to ensure that several web server VMs are always physically separated across different hardware nodes. This configuration is intended to prevent a single host failure from taking down all web servers at the same time. Which specific policy should be configured to ensure these VMs never run on the same node?

- ☐ VM-Host affinity policy
- ✅ VM-VM anti-affinity policy
- ☐ Protection policy with NGT
- ☐ Category based access policy

*VM-VM anti-affinity keeps the specified VMs apart so no two share a node; VM-Host affinity pins VMs to hosts, and protection/access policies handle backup and security.*

**Question:** An administrator is configuring an affinity policy in Prism Central for a group of specialized application VMs. During the setup, the administrator only selects one physical host in the host category for these VMs to run on. What is the most significant risk associated with this specific configuration if that host experiences a hardware failure?

- ☐ The VMs will automatically migrate
- ☐ The VM disk metadata expires
- ✅ The VMs will not power on
- ☐ The VM network state disconnects

*With a single host in the policy, a failed host leaves the VMs nowhere to run — the strict policy prevents automatic migration or power-on elsewhere.*

---

Next chapter: [[Nutanix/NHCF/07_Performance_Fundamentals|07 — Performance Fundamentals]], where you learn to read the cluster's pulse.
