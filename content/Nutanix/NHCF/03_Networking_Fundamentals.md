---
tags: [nutanix, learning, networking, ahv, prism-central]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 3 "Nutanix Networking Fundamentals" (NHCF-SPO-750-003)
---

# Chapter 03 — Nutanix Networking Fundamentals

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/02_Storage_Fundamentals|02 — Storage Fundamentals]] · Next: [[Nutanix/NHCF/04_Image_Management|04 — Image Management]]

**In this chapter** we follow the wires. Every AHV node is secretly a software switch: the model hangs off **Open vSwitch** and a few constructs layered on top — **bridges**, **ports**, **bonds**, and the cluster-wide **virtual switch**. We build that vocabulary, then use it in the two places you'll actually touch it: Prism Element's **Network Visualizer**, which traces VM traffic to the physical top-of-rack switch port, and Prism Central's **Subnets dashboard**, where we create an **unmanaged network** step by step. The **bond-mode default** and the **managed-vs-unmanaged** split are the exam magnets.

---

## 3.1 The AHV networking model — one switch per node, one logical switch per cluster

A VM's virtual NIC must reach a physical cable, and everything in between is software. AHV's answer is **Open vSwitch (OVS)** — an open-source software switch designed for multiserver virtualization. The OVS service **starts automatically on every AHV node**; it runs on the host but is **managed by the CVM**. Each server maintains its own OVS instance, and managed through Prism those instances form a **single logical switch across the cluster**. By default OVS behaves like a **layer-2 learning switch** with a MAC address table, interconnecting the CVM, the hypervisor, and user VMs with the physical network — and supporting the features you'd expect from a physical switch: **VLAN tagging, LACP, port mirroring, and quality of service (QoS)**.

AHV manages the instances with **bridges** — each acting as a virtual switch for traffic between physical and virtual network interfaces. The default configuration ships with exactly two:

> [!important] The two default bridges (exam favorite)
> - **`virbr0`** — a *native Linux* bridge carrying **management and storage communication between the CVM and the AHV host**.
> - **`br0`** — the **OVS bridge** through which **all other traffic** flows: host, storage, and VM network traffic.

The AHV host, VMs, and physical interfaces reach a bridge through **ports** — logical constructs representing connectivity to the virtual switch. Four types matter: **internal ports** (the AHV host's management interface, usually named like the default bridge, `br0`), **tap ports** (connect VM **vNICs** to the bridge), **VXLAN ports** (*only* used by AHV's IP address management, IPAM), and **bonded ports** (NIC teaming for the host's physical interfaces).

### Virtual switches and bridge chains

Configuring identical bridges node by node doesn't scale — the **Virtual Switch (VS)** exists to fix that. A VS defines a collection of AHV nodes and the uplink ports on each node: an **aggregation of the same OVS bridge on all compute nodes in a cluster**. The default, **`vs0`**, aggregates every node's `br0` bridge and `br0-up` uplinks into one logical entity, giving **centralization and standardization** — the same bonds, bridges, and MTU settings applied across one cluster or many at once, with consistency guaranteed because **every node has the exact same uplink configuration**. All initial traffic — CVM management and host communication included — flows through `vs0`; at first imaging of a Nutanix block it is **automatically provisioned from the available 10 Gb-or-faster interfaces**. **Multicluster virtual switches are created and managed only in Prism Central**.

In newer AOS versions every host also runs a **bridge chain** — multiple OVS bridges connected in a line — as the backend for features like **microsegmentation**: **physical interfaces connect to `brX`, VMs to `brX.local`**, each bridge performing its own specific function. The chain is **fully automated — no manual configuration is required or supported**.

## 3.2 Bonds — teaming the physical uplinks

A **bond** aggregates the physical interfaces on an AHV host for **fault tolerance and load balancing**. By default the system creates a bond named **`br0-up`** in bridge `br0` containing **all physical interfaces**; administrators can also activate **LACP** on a bond to negotiate link aggregation with the physical switch. During installation, `bond_mode` **defaults to active-backup** — the configuration Nutanix recommends for ease of use (a quiz favorite together with its reason: no additional switch configuration). The three OVS load-balancing modes:

- **Active-backup (default and recommended).** One interface is **randomly selected at boot** to carry traffic; the others are used **only when the active link fails**. The simplest mode — it allows connections to **multiple upstream switches without additional switch configuration** — but all VM traffic rides the **single active link**.
- **Active-active with MAC pinning (balance-slb).** Uses *all* links: OVS uses **measured traffic load** to rebalance VM traffic from highly used to less-used interfaces, and each configurable **bond-rebalance interval** combines the **measured load per interface with each source MAC hash** to spread traffic evenly. Balance-slb should never be combined with LACP.
- **LACP with balance-tcp.** Taking full bandwidth from multiple links **from a single VM** requires dynamically negotiated link aggregation — **LACP** — with **balance-tcp** load balancing. Nutanix recommends **dynamic** LACP *instead of* static link aggregation, for improved failure detection and recovery: enable LACP on the host **with fallback to active-backup**, then configure the upstream switches.

> [!important] LACP timing numbers (memorize)
> The default LACP speed on most physical switches is **slow** (or *normal*), **30 seconds** — how often the switch wants the host to send LACP data units. Set **`lacp-time` to `fast`** on the physical switch and link-failure detection drops from **90 seconds to 3 seconds**.

![[03m01_bond_modes.png]]

Bond sizing and design depth continue in [[Nutanix/ECA/02_Cluster_Networking|ECA 02 — Cluster Networking]] and [[Nutanix/AAPM/03_Network_Optimization|AAPM 03 — Network Optimization]].

## 3.3 VLANs and IPAM — managed vs unmanaged networks

Two logical layers sit on the plumbing. **VLANs**: AHV supports VLANs for the **CVM, the AHV host, and user VMs**, and you create and manage a vNIC's networks through the **Prism GUI, the Acropolis CLI (aCLI), or REST** with no additional host configuration. Two rules: **each virtual network maps to a single VLAN and bridge**, and every VLAN and virtual network created in AHV must **also exist on the physical top-of-rack switches** — though AHV–switch integration can automate that provisioning.

**IP address management (IPAM)** lets AHV assign IPs automatically to VMs via **DHCP**: you give each virtual network and its VLAN an **IP subnet**, associated **domain settings**, and a group of **IP address pools**, and AOS uses **VXLAN and OpenFlow rules in OVS to intercept DHCP requests** from user VMs so your pools and settings are the ones used.

> [!important] Managed vs unmanaged — the definition
> A **managed network** is an AHV network in which **IPAM has been enabled**; an **unmanaged network** is one in which **IPAM has not been enabled**. Section 3.7 shows what that means in practice.

## 3.4 Coming from ESXi or Hyper-V — the vocabulary translation

If you're arriving from VMware or Hyper-V, half these terms already exist under other names — and a few (bond, network, uplink) map less obviously than you'd guess. The course's translation table anchors the AHV model fast:

| AHV Term | VMware Term | Microsoft Hyper-V / SCVMM Term |
|---|---|---|
| Bridge | vSwitch, Distributed Virtual Switch | Virtual switch, logical switch |
| Bond | NIC team | Team or uplink port profile |
| Port or tap | Port | N/A |
| Network | Port group | VLAN tag or logical network |
| Uplink | pNIC or vmnic | Physical NIC or pNIC |
| VM NIC | vNIC | VM NIC |
| Internal Port | VMkernel port | Virtual NIC |
| Active-backup | Active-standby | Active-standby |
| Balance-slb | Route based on source MAC hash combined with route based on physical NIC load | Switch independent / dynamic |
| LACP with balance-tcp | LACP and route based on IP hash | Switch dependent (LACP) / address hash |

## 3.5 The Network Visualizer — end-to-end visibility in Prism Element

Prism Element can create, monitor, and manage subnets much like Prism Central — but it owns one tool PC doesn't have: the **Network Visualizer**, a specialized graphical tool that **maps the entire path of network traffic from a VM all the way to the physical switch port**. Its primary goal is **end-to-end visibility**, fixing the classic virtualization blind spot: you know the VM is connected to a production virtual network, but not **which physical cable on which host plugs into which top-of-rack switch port**. It automates that topology discovery — showing exactly **which host NIC and switch port** a VM's traffic traverses, **real-time throughput and performance metrics** for both virtual and physical interfaces, and whether the **VLANs configured on your Nutanix hosts match** the physical switch.

Open it via **Prism Element → Dashboard menu → Network**. The **Virtual Networks pane** on the left lists the cluster's virtual switches; the **topology view** has three columns: the **VMs** on the switches selected in the pane, the **hosts** in the cluster, and the **first-hop switches** with the virtual switches configured on each. The demo cluster shows **ten VMs on the managed network — seven powered on, three powered off** — and then works the controls: **clearing the `vs0` checkbox** drops that switch's VMs from the view; **Search** for `CVM` filters down to the **four VMs with "CVM" in the name**; **Group By** rearranges the topology by **power state, host, or type of VM**; and **selecting a VM** reveals its NIC, **MAC address and port name**, and **transmission metrics**.

> [!tip] Which tool answers which question
> "Which physical cable and switch port is this VM using?" → **Prism Element Network Visualizer**. "What VLAN/IP prefix does this network have, and who's consuming its IPs?" → **Prism Central Subnets dashboard**. Two quiz questions hinge on exactly that split.

## 3.6 Viewing the network configuration in Prism Central

Prism Central exposes network monitoring through dedicated dashboards under the **Network & Security** category of the **Entities** menu: view configured networks, LAN interfaces, and virtual switches; view **Virtual Private Clouds (VPCs)** — an **independent and isolated IP address space** functioning as a logically isolated virtual network, with **one or more subnets connected through a logical (virtual) router**; view **floating IPs** — an IP **from the external subnet prefix** assigned to a VM **via the VPC that manages the network of that VM**; and view network gateways, VPN connections, and subnet extensions.

Several of those capabilities are advanced (other Nutanix training), and access **depends on your Nutanix Cloud Infrastructure license tier** and on whether **Flow Network Security** is configured on the clusters. Irrespective of license level, the fundamentals are always accessible: the **Virtual Switches** view and the **Subnets dashboard**. The demo's division of labor is worth memorizing: **Virtual Switches handles the physical plumbing** (NICs, bonds, MTU); **Subnets handles the IP and VLAN layer where your VMs actually live**.

The **Virtual Switches** tab lists all available virtual switches with their **MTU in bytes** and the **bond type** associated with each.

![[03m04_Virtual Switches.svg]]

The **Subnets dashboard** displays **all virtual networks configured on the clusters managed by Prism Central**, with columns for **name, external connectivity status, type, VLAN ID, associated VPCs, associated virtual switches, IP prefix, the cluster the networks reside on, and the hypervisor** — plus a **Create Subnet** button, and a details page behind each network name. Its main functions: **VLAN assignment, IP address management, centralized provisioning, and visibility**.

![[03m04_Subnets Dashboard.svg]]

### The drill-downs: subnet details and the VM NICs tab

The **subnet details page** is the drill-down that moves you from infrastructure monitoring to workload management — the **contextual correlation** between a network's logical settings and the VMs consuming them, a bridge between the networking team's configuration and the server team's resource usage. The worked example is one you'll meet at 2 a.m.: a developer can't power on a new VM (or a deployment script fails) with **"no IP addresses available."** Open the subnet's details page and check **IP pool usage**: at **100 %** you can immediately see **which VMs are squatting on the IPs** — or expand the pool on the spot by clicking **Update**.

The per-VM counterpart: expand **Compute**, select a VM, open the **NICs tab** on its Details page — the management and diagnostic hub for that one VM's connectivity. Where Subnets shows the network as a whole, the NICs tab inventories the VM's vNICs, identifies its network identity, monitors real-time traffic, and modifies its connectivity.

Neighboring dashboards come later in the curriculum: **Floating IPs** (external connectivity for VMs and VPCs), **Network Policies** (microsegmentation rules), and **Gateways** (cross-site connectivity troubleshooting). The *Network and Security Entities* and *Multicluster Virtual Switches* sections of the Prism Central Infrastructure guide document these views; the full administration depth is [[Nutanix/ECA/02_Cluster_Networking|ECA 02 — Cluster Networking]].

## 3.7 Creating an unmanaged network — the walkthrough

The chapter's last demo builds an **unmanaged network**. By definition it's a virtual network in which **Nutanix does not provide IP address management** — it behaves like a **traditional layer-2 bridge**: AHV passes frames between VMs and the physical network but **remains unaware of the IP addresses used until the guest OS reports them back**. Creating one is essentially **defining a VLAN ID and associating it with a virtual switch (bridge)**; addressing comes from outside — **static IPs assigned within the guest OS**, or an **external DHCP server** (a Windows DHCP server or a physical router on that VLAN). Unlike managed networks, **DHCP requests from VMs are not intercepted by Nutanix** — they flow directly out to the physical network switch.

> [!warning] NGT required for IP visibility
> For Prism to display the IP address of a VM on an unmanaged network, **Nutanix Guest Tools (NGT)** must be installed and running inside the VM to report the IP back to the hypervisor.

Why choose unmanaged? It sounds like the lesser option but is often the *preferred* fit: established data centers already run robust IPAM or dedicated DHCP infrastructure, and unmanaged plugs Nutanix in without changing how IPs are assigned or managed globally. Managed networks are great for standard subnets but can be restrictive — unmanaged is better for **multiple subnets on one VLAN**, heavy **IPv6** or other non-standard protocols Nutanix IPAM might not fully support, or **specific DHCP options** like PXE boot instructions pointing at TFTP servers on a dedicated enterprise DHCP server. Setup is faster — **only a name and a VLAN ID**, no network boundaries, gateway addresses, or IP pools — and it preserves **separation of duties**: the server team runs Nutanix while the network team keeps full control of DHCP scopes and IP reservations on their own equipment.

### The click path, field by field

In Prism Central: **Network & Security → Subnets** — the centralized hub (a **federated view across multiple clusters**, where Prism Element handles one cluster) → **Create Subnet**:

1. **Name** the subnet.
2. **Type — VLAN or overlay.** This determines how traffic is physically handled. A **VLAN subnet** maps directly to a VLAN ID on the physical top-of-rack switches — best for **high-performance workloads requiring direct hardware access**. An **overlay subnet**, part of **Nutanix Flow virtual networking**, sits on top of the physical network using **encapsulation** — best for **multi-tenancy**, departments reusing the same IP ranges without conflict. The demo picks VLAN.
3. **Virtual switch and VLAN ID.** The virtual switch is the **physical exit ramp**: a node may carry several NIC pairs — say **two 10 GbE ports for production and two 1 GbE for management** — each VSwitch tied to a specific set of physical ports; it also **dictates the bond mode**, so the VM inherits those load-balancing and failover rules. The **VLAN ID is the tag on the data**: the hypervisor tags each packet on egress, and the physical switch routes by the tag — HR, finance, Wi-Fi, and servers may share the same cables, kept separate by that label alone. **`0` or blank = untagged**, deferring to the physical port's **native VLAN**.
4. **IP address management service** — since this is unmanaged, select **External IPAM**.
5. **Advanced Configuration → VLAN Basic Networking.** This toggle decides between the **classic networking stack** and the **Flow virtual networking stack**; keeping it checked asks for a **standard, lightweight layer-2 network without the extra SDN features**.
6. **Create.** Subnet creation is very quick — the **Tasks dashboard** already shows the create task **succeeded**, and the new network is listed on the **Subnets dashboard**, ready for use.

> [!example] Why so few fields?
> A managed network would also demand the IP prefix, gateway, domain settings, and IP pools — with Nutanix intercepting every DHCP request via VXLAN and OpenFlow. Here the two fields that matter — virtual switch and VLAN ID — are exactly what the *hypervisor* controls: which exit ramp the frames take, and what label they carry out. Everything above layer 2 stays the network team's business.

## Key takeaways

- **OVS** starts automatically on every node and is **managed by the CVM**; per-node instances form one **logical switch** per cluster. Bridges: **`virbr0`** = CVM↔host management/storage, **`br0`** = everything else. Ports: internal (host mgmt), tap (VM vNICs), VXLAN (IPAM only), bonded (NIC teaming).
- **Virtual Switch** `vs0` = every node's `br0` + `br0-up` aggregated into one logical entity; every node gets the same uplink config; **multicluster VS only in PC**. **Bridge chains** (`brX` / `brX.local`) back microsegmentation — fully automated.
- **Bonds**: **active-backup is the default and recommended mode** (single active link, no switch config needed); balance-slb = all links via measured load + source-MAC hash, never with LACP; LACP balance-tcp = full single-VM bandwidth, dynamic only, fallback active-backup, **`lacp-time fast`: 90 s → 3 s** (default slow/normal = 30 s).
- **IPAM** = AHV assigning IPs via DHCP by intercepting requests with **VXLAN + OpenFlow**. **Managed = IPAM enabled; unmanaged = not** — and Prism sees unmanaged IPs only when **NGT** reports them.
- **Network Visualizer** (Prism Element only, **Dashboard → Network**): VM → host NIC → top-of-rack switch port, real-time metrics, VLAN mismatch check; three columns; filter by switch checkbox, Search, Group By.
- **PC dashboards**: Virtual Switches = physical plumbing (**MTU in bytes**, bond type); **Subnets = the logical hub** (VLAN ID, IP prefix, VPCs, cluster, hypervisor); the **subnet details page → IP pool usage** answers "no IP addresses available"; the VM **NICs tab** is the per-VM view.
- **Unmanaged recipe**: Create Subnet → name, type (**VLAN** direct-mapped vs **overlay** encapsulated), VSwitch + VLAN ID (`0`/blank = untagged), **External IPAM**, **VLAN Basic Networking** (classic stack) → Create.

## Test yourself (course quiz — passing score: 3 questions)

1. **Which OVS bond mode is the Nutanix-recommended default for its simplicity and ease of deployment?**
   - ☐ Active-Active with MAC pinning
   - ✅ **Active-Backup**
   - ☐ Balance-TCP with LACP
   - ☐ Balance-SLB with LACP

   *Needs no additional switch configuration and is simplest to deploy; balance-slb specifically must not be used with LACP.*

2. **What must be installed inside a VM for Prism to display its IP address when connected to an unmanaged network?**
   - ☐ Flow Virtual Networking
   - ✅ **Nutanix Guest Tools**
   - ☐ Nutanix IP Assignment Service
   - ☐ Nutanix VirtIO Drivers

   *NGT reports the guest's IP back to the hypervisor; VirtIO is basic I/O with no IP reporting.*

3. **Which bridge handles management and storage communication between the CVM and the host?**
   - ☐ `br0`
   - ☐ `brN`
   - ✅ **`virbr0`**
   - ☐ `vs0`

   *The native Linux bridge dedicated to the internal CVM↔host path; `br0` carries all other traffic.*

4. **Which Prism Central dashboard is the centralized hub for managing and monitoring logical virtual networks across a multi-cluster environment?**
   - ☐ Virtual Switches
   - ☐ Network Visualizer
   - ✅ **Subnets**
   - ☐ Gateways

   *Subnets is the logical control hub; Virtual Switches is physical plumbing, the Visualizer is PE-only, Gateways is cross-site connectivity.*

5. **Which AHV networking construct is a logical grouping of physical uplinks and bridges across all nodes in a cluster?**
   - ✅ **Virtual Switch**
   - ☐ Bond
   - ☐ Internal Port
   - ☐ Bridge Chain

   *A virtual switch (like `vs0`) groups bridges and uplinks cluster-wide; a bond aggregates one host's NICs.*

6. **A developer can't power on new VMs in a development subnet — "no IP addresses available," though many VMs were recently deleted. Where should the administrator verify current IP address consumption for that network?**
   - ☐ The NICs tab on the VM Details page
   - ✅ **The Summary tab on the Subnet Details page**
   - ☐ The Virtual Switches dashboard in Prism Central
   - ☐ The Tasks dashboard in the Prism Central menu

   *The drill-down shows IP pool usage and whether the pool is at 100 %; the NICs tab is per-VM, Virtual Switches is physical, Tasks shows actions not utilization.*

7. **A network engineer troubleshooting a VM that cannot reach its gateway needs the entire traffic path — the specific physical host NIC and the exact top-of-rack switch port. Which tool finds this?**
   - ☐ Prism Central Subnets dashboard
   - ✅ **Prism Element Network Visualizer**
   - ☐ Prism Central Virtual Switches list
   - ☐ Prism Element Subnets configuration

   *Only the Visualizer automates end-to-end topology discovery to the physical port; the others give VLAN/prefix or bond data.*

---

Next chapter: [[Nutanix/NHCF/04_Image_Management|04 — Image Management]], where VMs get their operating systems.
