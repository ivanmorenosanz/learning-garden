---
tags: [nutanix, ahv, networking, ovs, vlan, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 2 "Configuring Cluster Networking"
---

# Chapter 02 — Cluster Networking

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|01 — Platform & Prism]] · Next: [[Nutanix/ECA/03_Managing_Images|03 — Managing Images]]

**In this chapter** we follow a network packet through an AHV host. Chapter 1 left us with a cluster whose CVMs talk to each other and whose hypervisor runs your VMs — all of that traffic has to flow through *something*, and in AHV that something is **Open vSwitch**. We'll build the vocabulary layer by layer (switches → bridges → ports → bonds → VLANs), then move to the practical work: creating **subnets** and **virtual switches** in Prism Central, wiring up the physical switches so Prism can *see* the network, **segmenting** traffic for security, and stretching a subnet between two sites. By the end, the "networking" tabs in Prism will feel like home.

---

## 2.1 Open vSwitch: one big software switch

Imagine a physical switch with cables, and now imagine it drawn entirely in software inside every AHV host. That is **Open vSwitch (OVS)** — an open-source software switch designed for multiserver virtualization. Each AHV server runs its own OVS instance, but Prism manages all of them **as one single logical switch** across the cluster.

By default, OVS behaves like a **layer-2 learning switch**: it maintains a MAC address table and forwards frames to the right port. On top of that it supports VLAN tagging, **LACP** (link aggregation), port mirroring and QoS. Three things connect to its virtual ports: the hypervisor host itself, the CVM, and your user VMs.

Now let's name the pieces, because the AHV vocabulary maps directly onto concepts you may already know from VMware or Hyper-V:

| Term | What it is |
|---|---|
| **Virtual Switch (VS)** | The *cluster-wide* object: an aggregation of **the same OVS bridge on all compute nodes**. The default is **vs0** — all the `br0` bridges and their `br0-up` uplinks across every node, seen as one switch in Prism |
| **Bridge** | The per-node virtual switch managing traffic between physical and virtual NICs. Defaults: **`br0`** (OVS bridge — carries storage, host and VM traffic) and **`virbr0`** (plain Linux bridge — carries **CVM ↔ AHV management & storage communication**, nothing else) |
| **Internal port** | The AHV host's own management interface, usually named after its bridge (`br0`) |
| **Tap port** | Where a VM's vNIC plugs into the bridge |
| **VXLAN port** | Exists only for **IPAM** (more on that in 2.3) |
| **Bond** | NIC teaming for fault tolerance + load balancing. The default bond **`br0-up`** sits in bridge `br0` and, after node imaging, contains **all physical interfaces** |

> [!info] If you come from VMware or Hyper-V
> | AHV | VMware | Hyper-V/SCVMM |
> |---|---|---|
> | Bridge | vSwitch / DVS | Virtual/logical switch |
> | Bond | NIC team | Team / uplink port profile |
> | Network | Port group | VLAN tag / logical network |
> | Internal port | VMkernel port | Virtual NIC |
> | Active-backup | Active-standby | Active-standby |
> | Balance-slb | Source MAC hash + NIC load | Switch independent / dynamic |
> | LACP balance-tcp | LACP + IP hash | Switch dependent / address hash |
>
> Same concepts, different words — useful both for reading docs and for the exam.

### Bond modes: how the uplinks share traffic

The bond is where most real-world networking decisions happen, so let's walk through the modes in the order you'd consider them:

1. **Active-Backup** *(the default, and recommended)* — one interface (chosen randomly at boot) carries all traffic; the rest wait as hot standby. Why is this the default? Because it works when your uplinks go to **different physical switches without any switch configuration at all**. Simple, robust, boring — in a good way.
2. **Active-Active (Balance-SLB)** — all links forward traffic. OVS measures the load per interface and, every **bond-rebalance interval**, moves VM traffic from hot links to quiet ones (combined with a per-source-MAC hash). The catch: because a VM's MAC can now appear on multiple switch ports, **the upstream switches must know about it**.
3. **LACP (Balance-TCP)** — the classic protocol: links are *dynamically negotiated* into one logical bundle with the physical switch, so even a single VM's flows can spread across all links. Nutanix recommends **dynamic LACP over static aggregation** for better failure detection.

> [!warning] Switching a bond to Active-Active? The ToR switch needs work first.
> Traffic is balanced by **source and destination IP and TCP/UDP ports**, and with LACP the uplinks look like one layer-2 link — so a VM's MAC may appear on multiple links. If the top-of-rack switch isn't configured for it, **it may drop that traffic**. The safe procedure per node: set the VS bond to Active-Active → **Save** → put the node in **maintenance mode** → enable **LAG/LACP on the ToR switch** for that node → exit maintenance mode → repeat for every node, one at a time.

### Bridge chaining (the invisible part)

In newer AOS versions, all AHV hosts run a **bridge chain** — several OVS bridges connected in a line. Physical NICs connect to bridge `brX`, VMs connect to `brX.local`, and traffic flows through the whole chain, where functions like **microsegmentation** (Flow, chapter 7) are applied. You never configure this chain: it's automated plumbing, and user configuration of it is not supported. It's mentioned here so that when you see `br0` *and* `br0.local` on a host, you know why.

## 2.2 VLANs and virtual networks

VMs rarely live on the same flat network as everything else — you carve it up with VLANs. In AHV:

- VLANs are supported for the **CVM, the AHV host and user VMs**.
- You create and manage vNIC networks via the **Prism GUI, the Acropolis CLI (aCLI) or REST** — no extra host configuration needed.
- **Each virtual network maps to exactly one VLAN and one bridge**, and every VLAN you use must also exist on the physical top-of-rack switches.

So the division of labor is: AHV handles the *virtual* side; your network team must trunk the *physical* side.

## 2.3 IPAM: who hands out IP addresses?

When a VM boots, something has to answer its DHCP request. Traditionally that's a DHCP server somewhere in the network — but AHV can do the job itself. That capability is **IP Address Management (IPAM)**, and it has an elegant implementation: the VM broadcasts a DHCP request, and before it ever leaves the host, **AOS intercepts it using VXLAN and OpenFlow rules inside OVS** and answers from the IP pool you configured on the virtual network. The VM never knows the difference.

> [!important] Managed vs unmanaged networks
> A network with IPAM enabled = **managed** — Prism knows every free and used address and can assign them to VMs. Without IPAM = **unmanaged** — address management happens *outside* the cluster and Prism shows no IP pool information.
>
> **Direction of travel matters**: you can turn an unmanaged network *into* a managed one later, but **a managed network can never become unmanaged**. Once Prism owns the addresses, it keeps owning them.

IPAM also unlocks a DR superpower we'll return to in chapter 6: with NGT installed, a VM can **keep its static IP after a failover** when it recovers onto an IPAM-enabled network at the remote site.

## 2.4 Hands-on: subnets and virtual switches in Prism Central

Enough theory — where do you click? The **Subnets dashboard** lives in the **Infrastructure application → Entities → Network & Security**. Its table shows each network's name, external connectivity, **VLAN ID**, associated **VPCs**, virtual switches, **IP prefix**, cluster and hypervisor. Clicking a network opens its details page — note that the **IP address pool appears only if IPAM is configured** (unmanaged networks show nothing there, which is often your first hint that a network is unmanaged).

**Creating a subnet** is a short wizard: name it → choose the type (**VLAN or Overlay**) → pick the cluster → enter **VLAN ID and virtual switch** → check **IPAM** (or don't) → configure DHCP settings → define IP pools. That's a *managed network* in five clicks.

**Updating** a subnet is where the exam traps live:

> [!warning] What you cannot change later
> - **IPAM cannot be disabled** once enabled (managed → unmanaged is impossible).
> - Via the **Update Subnets** window, the **VLAN ID and IPAM cannot be changed** — but the name, virtual switch, and DHCP settings can.
> - When you *can* enable IPAM on an unmanaged network, the network transitions to managed permanently.

The **Network Configuration dialog** (from the Subnets dashboard's **Network Config** button) has three tabs worth knowing: **Subnets** (edit/delete networks, free/used IP counts), **Internal Interfaces** (the `eth0`/`eth1` interfaces), and **Virtual Switch** (all VSs, their bridges, **MTU in bytes**, and bond type).

### Virtual switches

**vs0** already exists on every cluster — the system creates it during install or upgrade, mapping every node's default `br0`. Three things the exam wants you to know about it: it **cannot be deleted** (it holds default management connectivity), it is **never empty** (every node's br0 is a member), and its *parameters* (Name, Description, MTU, Bond Type) **can** be changed.

Creating a new VS happens in the Virtual Switch tab → **Create VS**, with two pages: **General** (name, description, MTU) and **Uplink Configuration** (bond type, hosts, uplink ports and speeds).

> [!warning] Standard vs Quick configuration
> From **AOS 6.8**, the **Quick** option is **no longer available when creating** a VS — only **Standard** (which minimizes workload disruption). When *updating* a VS you may still see both, but Quick updates **can interrupt workloads** — not recommended in production.

## 2.5 Making the physical switches visible to Prism

Prism can *record* your first-hop switches and even show you a live topology — but only if you tell it about them. This is the bridge between the virtual world above and the physical world of your network team.

**Configuring switch information** (Prism Element: **Settings → Network Switch**): you add each switch's management IP, the host IPs it serves, and an **SNMP profile**. When editing, only the **Switch Management IP is locked** (and on SNMP profiles, only the profile name). Discovery of switch *ports* requires switches that are **RFC 2674 compliant** — statistics come from the **Q-BRIDGE-MIB** — and even then, discovery is **best-effort**.

**The network visualizer** (PE: **Network** from the main menu) then draws the whole picture: VMs, hosts and first-hop switches, their connections, and real-time usage graphs. To make it accurate you need:

1. Switch information configured (above),
2. **LLDP or CDP enabled on the switches** — that's how the visualizer learns which switch port connects to which host interface (fall back is best-effort SNMP),
3. A **functional internal DNS** — the visualizer resolves switch hostnames from LLDP responses, and broken DNS shows wrong or missing switches,
4. *(Optional)* **SNMP v2c/v3** for switch and port statistics.

The left pane lists the cluster's virtual switches — you can show **up to five at once** — plus an **"Other"** checkbox for VMs attached to no VS (typically the CVMs). Click any VM, host or switch for its details: MAC, port, MTU, IPs, per-interface graphs.

## 2.6 Extending a subnet across sites

Everything so far assumed networks stay in one place. But what if you want to move a VM from site A to site B **without changing its IP, MAC, or default gateway**? That's **subnet extension**: the same broadcast domain is stretched across two Availability Zones (AZs — distinct locations within a region, each with one or more datacenters; a region holds one or more AZs). There is already layer-3 connectivity between sites; subnet extension adds the layer-2 bridge on top, so migrations keep their network identity and nothing needs re-architecting.

Two methods, and the choice is pure exam material:

| Method | Extends between |
|---|---|
| **VPN** | **Two Nutanix AZs** — that's all it can do |
| **VTEP** | Two Nutanix AZs **and** Nutanix AZ ↔ **non-Nutanix datacenters** (including point-to-multipoint, and between clusters under the same Prism Central) |

Supported combinations: managed & unmanaged subnets, VLAN & VPC subnets, **IPv4 unicast + ARP** traffic, on **AHV and ESXi**. Prerequisites: PC versions that support L2 extension, **paired Prism Centrals** at the two AZs, and a **default static route `0.0.0.0/0` via the External Network next hop** on the VPC (that's how the Network Gateway appliance gets NTP and DNS).

> [!tip] Best practices from the course
> - With **Nutanix IPAM** on both sides, make sure the paired subnets use **unique address ranges** — overlapping pools across an extended subnet means IP conflicts.
> - If your inter-site link is **already encrypted**, choose **VTEP-only** extension to avoid encrypting twice.

## 2.7 Segmenting the cluster's own traffic

One last, security-flavored topic. By default (an **unsegmented** cluster), the CVM has just two interfaces: **eth0** (external — *all* traffic, management *and* backplane) and **eth1** (internal CVM↔hypervisor on `virbr0`). In AHV, remember, **VM live-migration traffic is also backplane traffic**. That works fine, but it means storage replication and admin traffic share a wire.

**Segmentation** splits them:

![[02_Segmented Network.png]]

| Interface | Carries |
|---|---|
| **eth0** | Management: Prism, SSH, SNMP, remote logging |
| **eth2** | **Backplane**: RF replication, host management, HA — created automatically during segmentation |
| **ntnx0, ntnx1, …** | One vNIC per *service* you isolate (e.g. a dedicated iSCSI network for Volumes) |
| **rdma0** | Stargate-to-Stargate **RDMA** — only if the node has RDMA-capable NICs |

You can isolate the backplane **logically** (a separate VLAN on the existing default virtual switch — costs **two IPs per node**, one for the CVM's eth2 and one for the hypervisor, and makes CVMs multihomed) or **physically** (a dedicated virtual network with its own physical NICs — you must pre-configure that network on the hosts yourself). Service-specific isolation follows the same recipe: one virtual network per service; for **Volumes**, you also have to **migrate the iSCSI client connections** to the new network — and you can even run *two* Volumes networks (say, production and non-production iSCSI) on the same cluster.

> [!info] RDMA detail worth knowing
> If a node has two RDMA-enabled NICs, **Foundation passes them through to the CVMs**, but the CVM uses **only the first one** for Stargate-to-Stargate traffic. And Foundation does *not* configure the RDMA LAN — after cluster creation you enable RDMA by creating the LAN from the Prism web console.

## 2.8 When something breaks: investigating networks

Four places to look, in the order the course suggests:

1. **VM NICs tab** (select a VM): vNIC ID, adaptor type, MAC, IPv4 — is the VM even attached to the network you think it is?
2. **Switch tab** (Hardware dashboard): the physical switches actually carrying vNIC traffic.
3. **The network visualizer** + **Settings → Network Switch** for topology and switch config validation.
4. **Health dashboard checks** and **Analysis dashboard charts** (chapters 9–10 give you the full toolkit).

Reference KBs: **KB-2090** (AHV host networking) and **KB-4085** (troubleshooting network visualization).

## Key takeaways

- OVS instances on all nodes form **one logical switch**; **bridges** are per-node, **virtual switches** are their cluster-wide aggregation (`vs0` default, undeletable).
- Bonds: **Active-Backup** default (no switch config needed) → Balance-SLB → **LACP balance-tcp** (needs switch LAG/LACP, configured node-by-node in maintenance mode).
- **IPAM**: AOS answers DHCP itself via VXLAN/OpenFlow interception; **managed → unmanaged is impossible**.
- Subnet extension: **VPN** = two Nutanix AZs only; **VTEP** = also Nutanix ↔ non-Nutanix datacenters.
- Default CVM interfaces: eth0 (management+backplane), eth1 (internal). Segmentation adds **eth2** (backplane), **ntnx** NICs (per service), **rdma0**.
- Switch visibility needs **RFC 2674** switches, **LLDP/CDP**, SNMP, and healthy DNS.

## Test yourself (course knowledge checks)

1. **Exhibit with all links forwarding per-flow — which bond mode?** → ✅ **Balance-TCP** (LACP).
2. **Which component connects the CVM, hypervisor and VMs to each other and the physical network on each node?** → ✅ **Open vSwitch**.
3. **Definition matching — "collection of AHV nodes and uplink ports; the same OVS bridge on all compute nodes"?** → ✅ **Virtual Switch**.
4. **Admin wants to convert a managed network to unmanaged — what happens?** → ✅ **It's impossible.**
5. **Extend a subnet between a Nutanix AZ and *multiple non-Nutanix datacenters* — which technology?** → ✅ **VTEP**.
6. **Exhibit showing eth0/eth2/ntnx interfaces — what type of network?** → ✅ **Segmented network**.
7. **Definition matching — "intra-cluster traffic necessary for the cluster to function"?** → ✅ **Backplane traffic**.

---

**Next chapter:** the network is in place, so a VM can talk — but what does it *boot from*? In [[Nutanix/ECA/03_Managing_Images|Chapter 03 — Managing Images]] we look at the Image Service, ISOs and disk images, and how categories plus placement policies put the right images on the right clusters automatically.
