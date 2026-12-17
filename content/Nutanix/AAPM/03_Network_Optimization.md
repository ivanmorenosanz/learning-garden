---
tags: [nutanix, learning, networking, ahv, network-design, bonds]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 4 "Optimizing Physical and Virtual Networks"
---

# Chapter 03 — Optimizing Physical & Virtual Networks

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/02_Storage_Features|02 — Storage Features]] · Next: [[Nutanix/AAPM/04_Overlay_Networks|04 — Overlay Networks]]

**In this chapter** we tune the pipe every other optimization rides on: chapter 02 squeezed the storage domain, but every replicated write it produces still crosses a switch — a cluster is only as fast as its slowest fabric. ECA chapter 02 ([[Nutanix/ECA/02_Cluster_Networking|ECA 02]]) built this network and left it at sane defaults; here we go beneath it — choosing the physical silicon, the topologies Nutanix blesses, and how the virtual side (bonds, bridges, OVS) behaves when tuned. Three exam magnets: the **bond-mode throughput table**, **IGMP snooping mechanics**, and the **CVM MTU rule**.

---

## 3.1 Choosing a physical switch — datacenter silicon, not campus gear

Use switches designed for large volumes of server and storage traffic at low latency — never campus access switches, which may carry the same 10 Gbps ports but aren't built for sustained bidirectional storage replication. The datasheets make it concrete:

> [!example] Buffer sizes in the wild
> A datacenter switch shows a per-port buffer around **1 MB**; access-layer or fabric-extension devices offer ~**150 KB**. Under high traffic or a speed mismatch (**40 Gbps uplinks feeding 10 Gbps edge ports**), the small buffer drops frames — and dropped frames surface as **storage latency**. (Low-latency-with-tiny-buffer designs exist but are specialized and expensive — high-frequency trading, not your datacenter.)

A datacenter switch earns the name with: **line rate** (all ports hit advertised throughput simultaneously); **low latency** (port-to-port in **microseconds or nanoseconds**); **large per-port buffers** (absorb uplink speed mismatches without drops); **nonblocking, low or no oversubscription**; and **10 Gbps+ links for CVM traffic** — 1 Gbps only for extra user VM traffic or ROBO deployments.

> [!important] The two node-count rules
> Clusters growing **beyond eight nodes** (or hosting storage-intensive apps) need **large per-port buffers**; under eight nodes without write-intensive apps (small clusters, ROBO) the rules relax — but clusters on **1 Gbps links** are capped at **eight nodes**.

## 3.2 Network design requirements — the checklist every fabric must pass

A good switch in a bad design is still a bad network. Every requirement below serves one property: **replication traffic must see low, predictable latency between any two nodes**.

- **Max three switch hops** — nodes replicate any-to-any over the ToR network: never more than three switches between two nodes of one cluster.
- **Same switch fabric** — one leaf-spine topology, or all switches on one aggregation layer; every node shares one L2 broadcast domain and one IP subnet. Never split a cluster across fabrics.
- **WAN links** — nodes separated by a WAN or metro link never share a cluster.
- **Protect CVM and hypervisor traffic** — a dedicated VLAN, never shared with VMs, preferably the **native (untagged) VLAN** on the switch ports: new nodes send and receive untagged **by default**, so native means painless node addition. A tagged CVM/hypervisor VLAN must be configured during node provisioning, *before* the node joins.
- **Node discovery** — nodes find each other via **IPv6 neighbor discovery and IPv6 UDP broadcasts**; disable flood optimizations that block unsolicited discovery, or add nodes manually by CLI.
- **Tagged VLANs for guests** — tag all guest traffic; add guest VLANs to every connected switch port, keep each on the smallest footprint, delete unused ones. AHV network automation handles host-side provisioning.
- **Stretched L2** — the only acceptable stretch is **two racks in the same datacenter** on the same fabric. Anything wider means **one cluster per site**, joined by **async DR, NearSync, or Metro Availability** — even for closely located, well-connected sites; the cluster boundary may be a building, a firewall, or just different racks.
- **Flow subnet extension** — a **VPC** extends a user-VM subnet across an L3 boundary onto multiple clusters in different L3 subnets; **never the CVM subnet**.
- **Rack/block awareness** — places services, metadata, and VM data to survive a rack or block loss; it doesn't relax latency/throughput needs and is **not** a license to stretch a cluster between sites.
- **Oversubscription** — four 10 Gbps hosts per switch bridged by one 10 Gbps link is **4:1**. Keep the ratio as small as budget allows: uplinks should be **multiple links faster than the host interfaces** (10 Gbps nodes → multiple 10 or 40 Gbps interswitch links).
- **Host connections** — redundant ToR, active-active where the hypervisor allows. vSphere: **route based on originating virtual port** (vSS) / **physical NIC load** (vDS); AHV: default **active-backup** or **LACP + balance-tcp**. Nutanix-facing ports = spanning-tree **edge ports**.
- **QoS** — with a nonblocking fabric, none is required: no top-of-rack QoS for storage traffic, no custom markings on CVM/hypervisor-sourced traffic; guest **L2 CoS / L3 DSCP** markers pass through untouched, and AHV offers no QoS enforcement configuration at all.
- **Spanning tree** — a Nutanix server acts like an **end host, not a switch**: disable spanning tree on Nutanix-facing ports or set them **type edge / portfast** to forward immediately.

> [!tip] QoS in one line
> Don't. Build a nonblocking, low-latency fabric — contention you never create needs no prioritization scheme.

## 3.3 Nutanix-recommended topologies — leaf-spine, three-tier, and the multi-site answer

Requirements constrain; topology delivers. Nutanix blesses two in-fabric designs, and each trades something:

| Design | Pros | Cons |
|---|---|---|
| **Leaf-spine** | Easy to scale; high performance, low latency; resilience | More inter-switch connections; may require a new network design |
| **Core-aggregation-access** | Standard configuration; modular | Scaling east-west can bottleneck |

**Leaf-spine** needs **at least two spines and two leaves**; every leaf uplinks to every spine, and conventionally there are **no spine-to-spine or leaf-to-leaf links**. Use uplinks faster than edge ports; grow by adding spines or uplink ports. Scaling is mechanical: per rack, **add two leaf switches and a management switch**; spines as needed. With ≤ 3 hops everywhere, a cluster spans racks on one fabric as long as the L2 broadcast domain reaches every switch hosting cluster nodes. Two conditions force a new spine: **port density** (every leaf must connect to every spine — a full spine, or leaves without spare ports, stops growth) and **oversubscription** (leaf-to-spine bandwidth, say 40 Gbps, can't absorb leaf-to-leaf traffic).

![[04_Leaf-Spine Network.png]]
*Every leaf connects to every spine; nothing else connects to anything.*

Two facts make leaf-spine sing for Nutanix: **data locality** keeps reads local and east-west traffic off the spines, and confining a cluster **within two leaf switches** keeps storage traffic inside one rack's failure domain. On vSphere, use **route based on originating virtual port ID** (vSS) and **route based on physical NIC load** (vDS) — no LACP, EtherChannel, or HP teaming required. Out-of-band management (IPMI, iLO, iDRAC) has no latency or throughput demands, so an access-layer switch is fine — though Nutanix recommends a **separate OOB management network** for HA.

**Core-aggregation-access** optimizes **north-south** flows: L2 segments stay in the access layer and switch upstream at the core for L3 routing and services. Standard and modular, but performance leans on core bandwidth and scaling east-west can bottleneck. Adding another aggregation+access layer to the core puts **more than three hops** between access layers — so put the nodes of separate aggregation/access layers into **separate clusters**.

**Multi-site**: two or more physical sites or availability zones means **never one cluster** — one per site, joined by **async DR, NearSync, or Metro Availability**, eliminating the **split-brain** risk when sites lose connectivity.

**MLAG/vPC** modernizes the aggregation block: aggregation switches form an MLAG presenting a **virtual PortChannel (vPC)** to the access switches, and the access switches MLAG back — uplinks become **active/active**, and the access MLAG can support **balance-tcp** in AHV (§3.6).

## 3.4 Core AHV networking concepts — the anatomy under every VM packet

Crossing the NIC: ECA 02 left AHV at its defaults — an HA network for user VMs and the CVM, IPAM, VLAN segmentation — customizable later for host networking, HA, and load balancing beyond default active-backup. The advanced course expects each construct by name:

- **Bonds** aggregate the physical interfaces for **fault tolerance and load balancing**. The default bond **`br0-up`** in bridge `br0` holds **all physical interfaces** (older `manage_ovs`-based examples may show it as `bond0`; keep `br0-up` — it names bridge `br0`'s uplink and keeps multiple bridges' uplinks distinguishable). Modes: **active-backup, balance-slb, balance-tcp**, plus optional LACP; at install, `bond_mode` **defaults to active-backup**, recommended for ease of use. Bond only 10 GbE+ NICs; disconnect unused 1 GbE.
- **Bridges** are virtual switches between physical and virtual interfaces. Defaults: OVS **`br0`** plus native Linux **`virbr0`** — and the split matters: **`virbr0` carries management and storage between CVM and AHV host; everything else flows through `br0`**.
- **Bridge chaining** (AOS **5.5+**) — every host runs a *chain* of OVS bridges backing features like microsegmentation: physical NICs on **`brX`**, VMs on **`brX.local`**, with **`br.microseg`** (microsegmentation) and **`br.nf`** (traffic to network-function VMs) between them; **`br.mx`/`br.dmx`** let multiple uplink bonds (`br0-up`, `br1-up`) use these features. VM traffic enters at `brX.local`, flows the chain to `brX`, which forwards to the physical network or returns it through the chain to another VM; physical traffic takes the opposite path.

![[04_Bridge_chaining.png]]
*All VM traffic traverses the chain — microsegmentation and network functions applied in line.*

> [!info] Hands off the chain
> Bridge-chain management is **fully automated** — no user configuration is required or supported — which is why the chain is omitted from the course's other diagrams.

- **IPAM** assigns VM IPs via **DHCP** — per-network subnet, domain settings, address pools (reserve ranges with the network team first to avoid overlap). A **managed VM NIC** takes an address at creation and releases it on NIC/VM deletion; AHV intercepts VM DHCP requests and **bypasses network-based DHCP servers**. The managed network's DHCP server is the **last IP of the network**, unless you select **Override DHCP server**.
- **Open vSwitch (OVS)** connects the CVM, hypervisor, and VMs to each other and the physical network; the **CVM manages it**. It behaves like an **L2 learning switch** with a MAC table. Prism exposes VLAN tagging, load balancing, and LACP; each server runs its own instance, managed as **a single logical switch** through Prism.
- **Ports** are logical constructs in a bridge: an **internal port** named after the bridge (`br0`) is the AHV host management interface; **tap ports** connect VM vNICs; **VXLAN ports** exist only for IPAM; **bonded ports** provide NIC teaming.
- **Virtual switch** (AOS **5.19+**) — a defined collection of AHV nodes and their uplink ports, aggregating similar OVS bridges across the cluster; default **`vs0`** = every node's `br0` + `br0-up`.
- **VLANs** serve the CVM, AHV host, and VMs via Prism GUI, the **Acropolis CLI (aCLI)**, or REST — no extra host configuration. Each virtual network maps to **one VLAN and one bridge** and must also exist on the physical ToR switches, though AHV–switch integration can automate that. Course example: network **Production**, **VLAN ID 27** on `br0` → Prism pushes tag 27 onto `br0` on every host. VM vNICs default to **access mode** on `br0` (one VLAN per virtual network); **trunked mode via aCLI** carries multiple VLANs for network-aware VMs.

## 3.5 Viewing network configuration in Prism

The two Prisms answer different questions. **Prism Central** — "what's configured everywhere?": the **Subnets dashboard** (**Infrastructure → Entities → Network & Security**) lists **all configured VLANs on all registered clusters**; its **Network Config** button opens the **Network Configuration** dialog (subnets, internal interfaces, virtual switches — create/edit there too). Per VM: the **VMs dashboard** (Entities → Compute & Storage) → VM details → **NICs tab**. **Prism Element** — "how does it connect?": the **Network Visualizer** (dashboard drop-down → **Network**) draws the network's components and connections, built for troubleshooting and verification.

## 3.6 Load balancing in bond interfaces — the three modes and their throughput

Each bond member cables to a separate physical switch for fault tolerance; the **bond mode** decides how traffic spreads. The exam's favorite table (**2× 10 GbE adapters, simplex speed**):

| Bond mode | Use case | Max VM NIC throughput | Max host throughput |
|---|---|---|---|
| **active-backup** | Recommended default — all traffic on one active adapter | 10 Gbps | 10 Gbps |
| **balance-slb** | Multicast caveats; host bandwidth beyond one adapter; each VM NIC on one adapter at a time; no LACP | 10 Gbps | 20 Gbps |
| **LACP + balance-tcp** | LACP/link aggregation required; balances VM TCP/UDP sessions across adapters; for switches requiring LACP negotiation | 20 Gbps | 20 Gbps |

**Active-backup** picks one member **randomly at boot**; the rest idle until the active link fails. Simplest mode, and it reaches **multiple upstream switches with zero switch configuration** — but dual 10 GbE caps every VM on the node at a single 10 Gbps link.

![[04_active_backup.png]]
*One link active, one standing by — the default and recommended bond mode.*

**Balance-slb** uses **all links**: at each configurable **bond-rebalance interval**, OVS spreads traffic by measured per-interface load and per-source-MAC hash, moving some MAC hashes to quieter links (perfect balance isn't guaranteed — it depends on hash count and stream sizes). Each VM NIC still sits on **one member at a time**; the hash spreads *different* VMs across members. Two 10 GbE → **20 Gbps host**, single VM capped at **10 Gbps**.

> [!warning] Why Nutanix doesn't recommend balance-slb
> - It forwards **inbound multicast on a single active adapter and discards it from the others**; switches running **IGMP snooping** may then deliver multicast only to *backup* adapters — unpredictable behavior. **Disable IGMP snooping** on physical switches facing balance-slb hosts, and use the mode only after verifying the multicast limitations aren't present in your network.
> - Don't combine it with LACP — to combine link bandwidth, use **LACP with balance-tcp**.

**LACP with balance-tcp** — full use of multiple links requires **dynamic** link aggregation via **LACP**: **never static aggregation such as EtherChannel with AHV**. Enable LACP on the host **with fallback to active-backup**, then configure the upstream switches (vendors call it port channel or LAG; **MLAG or vPC** across multiple switches), and set the switches to fall back too (*fallback* / *no suspend-individual*) — node imaging and initial configuration then work before LACP is even available on the host. Once negotiated, links to separate switches **appear as a single L2 link**, so hashing ignores switch MAC tables. **balance-tcp** hashes each stream by **source IP, destination IP, source port, and destination port** — every TCP/UDP session from a VM can ride a different uplink, so a single VM with multiple streams reaches **20 Gbps** on dual 10 GbE.

> [!tip] The exam pattern
> "Can a single VM exceed 10 Gbps?" — only with **LACP + balance-tcp**. The other modes pin a VM NIC to one adapter at a time.

## 3.7 IGMP snooping — multicast without the flood

Multicast punishes the default: an AHV host **floods multicast to every VM on the VLAN**, wasteful when many aren't listeners. **IGMP snooping** lets the host track which VMs need the traffic and deliver only to those. The mechanism is query-and-join: a querier asks the VMs; a VM's **join response** adds it to the receiver list for that source, and non-responders are never added.

> [!example] Fifty VMs, twenty-five listeners
> VLAN 100 on virtual switch `vs1` hosts 50 VMs; only 25 are receivers. IGMP snooping tracks the 25 and delivers multicast only to them instead of flooding all 50.

The multicast source may be another VM in the cluster or another cluster entirely — either way, the **host in the target cluster acts as the multicast router**. To run snooping, enable it **on the virtual switch hosting the VLAN** plus a querier: the **native Acropolis IGMP querier** (sends **IGMP v2** query packets) or a third-party querier on the host. The rhythm comes from the **IGMP snooping timeout** set at enable time:

> [!important] Timeout 30 → query 15
> Configure the IGMP snooping timeout as **30 seconds** and the querier sends a query **every 15 seconds**.

With the native querier you must also configure the **IGMP VLAN list** — comma-separated VLAN IDs the queries go to; leave it empty and queries go to **all VLANs** on the switch. On the VM, the multicast application must **listen for and respond to** the query for its wanted source; the virtual switch logs the response and delivers that source's traffic instead of flooding. One constant: a multicast source always sends to a **multicast group IP address**.

## 3.8 Jumbo frames — where MTU may and may not grow

The last knob is the packet itself. The CVM uses the standard Ethernet **MTU of 1,500 bytes** on all its interfaces — excellent performance and stability, and not negotiable:

> [!warning] The CVM MTU is fixed
> **Nutanix does not support configuring the MTU on a CVM's network interfaces to higher values.** 1,500 is a design constant, not a tuning opportunity.

Jumbo frames (**MTU 9,000 bytes**) *can* go on the **physical interfaces of AHV, ESXi, or Hyper-V hosts and on user VMs** when applications require them — enabled **end to end** across the desired network, counting both the physical and virtual infrastructure touched.

## 3.9 AHV networking best practices — keep it simple

Everything above condenses to one instruction: **keep it simple** — **two 10 Gbps-or-faster adapters using active-backup**, HA and performance with minimal configuration. CVMs and AHV hosts talk on the **untagged** VLAN, guests are tagged; deviate only for a compelling business requirement. The rest of the list:

- **Redundant ToR switches in a leaf-spine architecture** — the flat design suits a distributed, shared-nothing platform.
- **Low-latency switching**: predictable, consistent latency regardless of packet size, traffic pattern, or enabled features — **port-to-port latency no higher than two microseconds**.
- **Avoid highly oversubscribed port-buffer architectures** (many ports sharing one small buffer) to prevent packet loss.
- **Active-backup** unless a specific need — such as increased throughput — demands LACP with balance-tcp.
- **Jumbo frames on the AHV host for Flow Virtual Networking** — CVMs keep their 1,500-byte MTU.

The theme throughout: ≤ 3 hops, data locality off the spine, trivial switch config, fixed CVM MTU — optimize by not creating problems.

## Key takeaways

- **Switches**: datacenter-class only (line rate, µs latency, ~1 MB per-port buffers, nonblocking); **1 Gbps = ROBO only, ≤ 8 nodes**; beyond eight nodes or storage-intensive apps → large buffers mandatory.
- **Design checklist**: ≤ **3 switch hops**; one fabric/L2 domain/subnet; CVM + hypervisor in their own **native (untagged)** VLAN; guests tagged; IPv6 discovery unblocked; no same-cluster WAN; **no storage QoS**; Nutanix-facing ports = spanning-tree **edge** ports.
- **Topologies**: leaf-spine (**2 spines + 2 leaves** min; add spines on port density/oversubscription); core-agg-access (east-west bottlenecks → **separate clusters per access layer**); multi-site (**one cluster per site** + async DR / NearSync / Metro Availability); MLAG/vPC (active/active uplinks, enables **balance-tcp**).
- **AHV anatomy**: `br0` (OVS — everything) vs `virbr0` (Linux — CVM↔host mgmt/storage); bond `br0-up` holds all NICs, default **active-backup**; bridge chain (AOS 5.5+): `brX.local` → `br.microseg`/`br.nf` → `brX`, automated; **`vs0`** (AOS 5.19+) aggregates `br0`/`br0-up`; IPAM's DHCP server = **last IP of the subnet** unless overridden.
- **Bond modes** (2× 10 GbE, simplex): active-backup **10/10**; balance-slb **10/20** (multicast caveats — not recommended; disable IGMP snooping on those switches); LACP + balance-tcp **20/20** (**dynamic LACP only — never EtherChannel**; fallback to active-backup).
- **IGMP snooping**: host = multicast router; native querier sends **IGMPv2**; timeout **30 s → query every 15 s**; **IGMP VLAN list** (comma-separated) scopes queries — empty = all VLANs.
- **MTU**: CVM fixed at **1,500** (unsupported to change); **9,000** jumbo on host NICs/VMs, end to end; recommended on the AHV host for **Flow Virtual Networking**.
- **Best practices**: 2× 10 Gbps+ active-backup, **port-to-port latency ≤ 2 µs**, no oversubscribed shared buffers — keep it simple.

## Test yourself

**1. An administrator is designing a network for an enterprise datacenter. One of the choices to be made is which physical switch to use. The requirement: transmit a large amount of server and storage traffic at a low latency. Which switch is the correct choice?**

- ☐ Campus access switch
- ✅ **Datacenter switch**
- ☐ Both datacenter and campus switch
- ☐ Enterprise virtual switch

*Datacenter switches are built for exactly this; campus switches may have the same 10 Gbps ports but aren't made for sustained bidirectional storage replication (§3.1).*

**2. Refer to the exhibit — the topology diagram in §3.3. Which network topology is pictured?**

- ☐ Core-Aggregation-Access Network
- ✅ **Leaf-Spine Network**
- ☐ Multi-Site Network Designs
- ☐ Multi-Switch Link Aggregation Group (MLAG)/vPC Domain

*Every leaf connects to every spine with no leaf-to-leaf or spine-to-spine links — the leaf-spine signature. A three-tier exhibit would show a hierarchical access → aggregation → core path instead.*

**3. Match the networking concepts with their descriptions.**

- ✅ **Bonds** → aggregate the physical interfaces for fault tolerance and load balancing — default bond `br0-up` in bridge `br0`.
- ✅ **Bridge** → a virtual switch between physical and virtual interfaces — `br0` (OVS) for storage/host/VM traffic, `virbr0` (Linux) for CVM↔host management and storage.
- ✅ **IPAM** → assigns VM IPs automatically via DHCP (per-network subnet, domain settings, pools); AHV intercepts VM DHCP requests, bypassing network DHCP servers.
- ✅ **Virtual Switch** → a collection of AHV nodes and uplink ports aggregating similar OVS bridges across the cluster — `vs0` = every node's `br0` + `br0-up` (AOS 5.19+).

*All four definitions come straight from §3.4: the bond is the team of NICs, the bridge the per-host virtual switch, the virtual switch the cluster-wide aggregation, IPAM the address service riding on them.*

**4. Refer to the exhibit — the bond diagram in §3.6. Which bond mode is pictured?**

- ☐ Balance-slb
- ✅ **Active-Backup**
- ☐ LACP with Balance-tcp
- ☐ LACP and line aggregation

*One link carries everything while the second idles until failure — active-backup, the default and recommended mode, needing no switch-side configuration.*

**5. Match the bond modes with their descriptions.**

- ✅ **Active-backup** → all traffic on a single active adapter chosen at boot; simplest mode, multiple upstream switches with no switch config; 10/10 Gbps on dual 10 GbE.
- ✅ **Balance-slb** → measured load + per-source-MAC hashing spread VM NICs across all links each bond-rebalance interval; each VM NIC on one adapter at a time — 20 Gbps host, 10 Gbps per VM NIC; multicast caveats, not recommended.
- ✅ **LACP and Balance-tcp** → dynamic link aggregation negotiated with the switch; per-session hashing (source/destination IP and port) puts each TCP/UDP stream on a different uplink — a single VM can reach 20 Gbps.

*The §3.6 table is the anchor: 10/10, 10/20, 20/20 — only LACP + balance-tcp lifts a single VM's NIC above one adapter's speed.*

**6. Which networking feature allows the host to track which VMs on the VLAN need the multicast traffic and send the multicast traffic to only those VMs?**

- ☐ Jumbo Frame
- ☐ Flow Virtual Network
- ✅ **IGMP Snooping**
- ☐ Network Segmentation

*That is IGMP snooping's definition: query the VMs, log join responses, deliver only to the receiver list instead of flooding the VLAN (§3.7). Jumbo frames change packet size; Flow overlays L2 across L3 — neither touches multicast delivery.*

---

Next chapter: [[Nutanix/AAPM/04_Overlay_Networks|04 — Overlay Networks]], where we virtualize the network itself with Flow.
