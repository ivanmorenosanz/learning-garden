---
tags: [nutanix, learning, networking, flow-virtual-networking, vpc, sdn]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 5 "Optimizing Overlay Networks"
---

# Chapter 04 — Optimizing Overlay Networks (Flow Virtual Networking)

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/03_Network_Optimization|03 — Network Optimization]] · Next: [[Nutanix/AAPM/05_Cluster_Security|05 — Cluster Security]]

**In this chapter** we build a second network *on top of* the one you already own. Chapter 03 tuned the physical underlay — switches, bonds, leaf-spine — and ECA chapter 02 ([[Nutanix/ECA/02_Cluster_Networking|ECA 02 — Cluster Networking]]) taught you VLAN-backed subnets that live *in* that underlay. **Flow Virtual Networking (FVN)** lives one abstraction higher: a software-defined overlay giving you **Virtual Private Clouds (VPCs)**, subnets tunneled between hosts in **GENEVE**, NAT-based egress, VPN gateways, and router-level policies — all provisioned from Prism Central without touching a top-of-rack switch. Two exam magnets run through it all: the **NAT vs NoNAT external network** distinction, and the **policy priority scale (10–1000)** with its statelessness trap.

---

## 4.1 What Flow Virtual Networking is — and why it exists

**Flow Virtual Networking** is a software-defined virtualization solution providing **overlay capabilities for on-prem AHV clusters**. It integrates the tools to deploy networking features like **Virtual Private Cloud (VPC)** and **Virtual Private Network (VPN)** in support of flexible, **app-driven networking** — networking that focuses on *VMs and applications* instead of *virtual LANs and network addresses*. That reframing is the whole philosophy: instead of "which VLAN does this VM sit on?", you ask "which isolated network does this *application* need?" — and the infrastructure builds it in software.

What it delivers:

- A **simplified Prism Central-based workflow** for deploying application-driven network virtualization.
- **Secure multi-tenancy** — per-tenant isolation via VPC-based segmentation and namespace isolation.
- **Secure VPN-based multi-site connectivity**, with automated VPN bundle upgrades.
- **NAT-based secure egress** to external networks, with IP address retention and policy-based routing.
- **Self-service networking** via REST APIs.
- **Enhanced networking for more effective disaster recovery** (cashed in by chapter 09).

Why does it need to exist? The course frames three environments where traditional networking hurts:

- **Single site.** You deploy into an environment you often don't entirely control — every subnet and VLAN is a ticket to the networking team. Meanwhile apps need connectivity to each other and the Internet *and* total isolation from each other. The complexity makes automation goals seem impossible to reach.
- **Multi-site.** You need seamless inter-site connectivity and must weigh cost/complexity between physical infrastructure and application design. Whether an app needs **layer 2 or layer 3 connectivity** between sites is a huge decision point; DR may depend on complete **network portability**, and every site needs a consistent security posture.
- **Hybrid multi-cloud.** You need seamless multi-cloud connectivity and consistent deployment wherever apps land. Portability matters even more — instead of failing over to another site, you may fail over to *an entirely different cloud*, which your app must understand or you must rewrite.

Flow Virtual Networking answers all three by **abstracting the network from the underlying physical hardware** and extending it seamlessly to wherever your applications reside — using the network itself to provide the isolation your applications need.

## 4.2 Use cases — and who this is really for

Four use cases, each a different lens on the same abstraction:

1. **Software lifecycle management and automation.** Deployment blueprints include an app's networking requirements and orchestrate the creation of those virtual networks — **instant connectivity instead of waiting for VLANs to be provisioned**. This cuts deployment/upgrade time and removes virtualization-vs-networking-team tension via a clear physical/virtual delineation.
2. **Self-service for developers and application owners.** The public cloud's ease has trained business units to demand the same on-prem; tools like **NCM Self-Service** let IT offer self-service including orchestration of the required networking components — proper isolation without burdening operators.
3. **Automated DR failover and testing.** Sophisticated cyberattacks make frequently-tested BCDR plans a priority. Modern apps interact with multiple data sources and services over the network, so recovery objectives require **automated testing and recovery runbooks**.
4. **Multi-tenant networking.** Service providers isolate tenants while keeping the economies of scale of shared cloud resources; large enterprises behave the same way — onboarding acquired companies demands isolation precisely because of **overlapping network space**.

> [!important] Who should deploy this — and who shouldn't
> The target customer is large enough to benefit from these features **while absorbing the added cost of three extra-large Prism Central VMs**. Customers who likely *won't* benefit: **SMBs** (can't deploy three XL Prism Central VMs) and **remotely connected sites (ROBO)**.

> [!info] "Flow" is two products — don't cross the streams
> The course line "Nutanix Flow delivers advanced network security… visibility into the virtual network, application-centric protection from network threats, malware and ransomware" describes **Flow Network Security** — the microsegmentation product of [[Nutanix/AAPM/06_Flow_Network_Security|chapter 06]] (basics in ECA 07). **This** chapter is **Flow *Virtual* Networking**: VPCs, overlays, external networks, gateways. Same brand, different job.

## 4.3 The three-plane architecture

Flow Virtual Networking uses a classic SDN **three-plane approach** — knowing which component plays which plane is the fastest way to reason about any Flow question:

![[05_flow-network-arch-pc-v1.png]]

- **Prism Central** = the **management plane** — where you enable the feature and define VPCs, subnets, policies and gateways.
- The **network controller** = the **control plane** — the SDN brain programming the overlay.
- The **AHV nodes** = the **data plane** — where encapsulated overlay traffic actually flows.

Deployment scale (VPCs per cluster, subnets per VPC, etc.) follows the **Nutanix Configuration Maximums** page for Flow Virtual Networking (**version 3.0.0** at course time) on the Support & Insights Portal — consult it when designing at scale.

Now that you know what FVN *is*, let's build its constructs from the basic unit upward.

## 4.4 The VPC — the basic unit — and its overlay subnets

The **VPC is the basic unit of Flow Virtual Networking**: an **isolated network namespace with a virtual router instance** connecting all the subnets inside it. Because the namespace is isolated, **IP addresses inside one VPC can overlap with any other VPC — and even with the physical network**. That's the property the multi-tenancy and acquisition-isolation use cases depend on:

![[05_fvn-vpc-v1.png]]

A VPC *can* expand to include **any cluster managed by the same Prism Central**, but the guidance is stricter than the capability: a VPC should generally exist **only within a single AHV cluster, or within clusters in the same availability zone**.

Each VPC holds **one or more overlay subnets**, all connected to the same VPC virtual router. Behind the scenes, the VPC leverages **GENEVE encapsulation** to tunnel traffic between AHV hosts as needed — so **the subnets inside a VPC need not be created on, or even be present on, the top-of-rack switches** for VMs on different hosts to communicate.

> [!example] A packet's journey through the overlay
> Two VMs in the same VPC sit on two different hosts. Their traffic is **encapsulated in GENEVE on the first host**, crosses the physical underlay, and is **decapsulated on the other host** for delivery. The underlay carries an opaque tunnel; it never learns the overlay's subnets.

When you select a NIC for a VM, you place it into an **overlay subnet** or a traditional **VLAN-backed subnet** — choosing overlay means a **VPC is chosen** with it. One rule governs everything:

> [!important] One VM, one VPC — no mixing
> Each VM can be placed inside **only a single VPC**. You **cannot** connect a VM to both a VPC and a VLAN at the same time, **nor to two different VPCs**. If a VM must talk to both worlds, that's what external networks, gateways, and policies are for.

ECA 02 ([[Nutanix/ECA/02_Cluster_Networking|ECA 02]]) introduced VLAN-backed subnets and IPAM; overlay subnets live one abstraction higher — a comparison made precise in section 4.10. First, though: something has to route between the subnets.

## 4.5 Routes — three ways the VPC router finds a path

Every VPC contains a **single virtual router**, and its routes sort into three types:

| Route type | What it does | Details worth remembering |
|---|---|---|
| **External network** | The VPC's way out | Should be the default destination for **`0.0.0.0/0`** (alternate prefix possible per external network); a completely isolated VPC may have **no default route at all** |
| **Direct connection** | Created **for each subnet** inside the VPC | FVN assigns the **first IP address of each subnet as that subnet's default gateway**; gateway and prefix come from the subnet configuration and **cannot be altered directly** |
| **Remote connection** | Reaches prefixes outside the VPC | **VPN connections and external networks** can be set as the next-hop destination for a network prefix |

Two behaviors complete the picture: **traffic between two VMs on the same host and same VPC but different subnets is routed locally in that host** — it never leaves the machine — and the routing table has one law:

> [!warning] One prefix, one next hop
> Each network prefix inside a VPC routing table must be **unique**. Never program two different next-hop destinations with the same destination prefix.

Routes and policies both hang off the same virtual router — the policy engine is where most exam questions about VPC internals live.

## 4.6 Policies — the virtual router as a (stateless) firewall

The virtual router is the **control point for traffic inside a VPC**. You can apply simple **stateless policies** there, and **any traffic that flows through the router is evaluated by them**. The corollary is just as exam-worthy: **traffic from one VM to another inside the same subnet never goes through a policy**.

Policies are evaluated **in priority order from highest (`1,000`) to lowest (`10`)**. You can match on:

- **Source or destination IPv4 address**
- **Protocol**
- **Source or destination port number**

Once matched, a policy takes one of three actions: **Permit**, **Deny**, or **Reroute**.

**Reroute** is the interesting one: route **all inbound traffic through a load balancer or firewall VM running inside another subnet in the VPC**. Because the reroute happens at the VPC's single router, you need only **one Network Function VM (NFVM) for all traffic inside the VPC**, rather than a traditional service chain with an **NFVM per AHV host** — a whole category of hardware eliminated by one routing trick.

> [!warning] Stateless means you write the return traffic too
> These policies are **stateless**: a Permit rule overriding a Drop rule needs **separate rules in both the forward and reverse direction** — otherwise return traffic is denied by the Drop rule. Use **similar priorities** to group the matching forward and reverse entries.

Policies police *east-west* traffic *inside* a VPC. The next construct polices the border — how traffic gets in and out at all.

## 4.7 External networks — NAT vs Routed (NoNAT)

An **External Network** is **the primary way traffic enters and exits a VPC**. Created in Prism Central, it exists on **only a single Prism Element cluster** and defines the **VLAN, default gateway, IP address pool, and NAT type** for all the VPCs using it — and **one External Network can serve many VPCs**. It comes in exactly two flavors, the module's most exam-critical decision:

| | **NAT External Network** | **Routed (NoNAT) External Network** |
|---|---|---|
| Core idea | **Hides** VPC IP addresses behind pool addresses | **Shares** the physical network's IP space with the VPC via routing |
| Picked randomly from the pool | A **VPC SNAT (Source NAT) IP address** per VPC | The **VPC router IP** |
| Egress | Rewritten with the **VPC SNAT IP** — or with a **Floating IP** if one is assigned | Keeps its addresses; the physical network routes to them |
| Ingress | **Floating IPs** assigned to VMs | Directly routable — no translation |
| Cooperation needed | None — the physical network never learns VPC prefixes | **Share the VPC router IP with the network team** so they set it as next hop for the VPC's subnets |

**Floating IPs** are also selected from the External Network IP pool and **assigned to VMs to allow ingress traffic**. When one is assigned, the VM's **egress is rewritten with the Floating IP instead of the VPC SNAT IP** — exactly how you advertise a public service outside the VPC **without revealing the VM's private IP**.

![[05_fvn-ext-net-NAT-v1.png]]

> [!example] NoNAT, worked end to end
> A VPC uses a Routed External Network of **10.5.0.0/24** and draws a virtual router IP of **10.5.0.200** from the pool. Its internal subnets are in **10.10.0.0/16**. Hand **10.5.0.200** to the physical network team, who create a route to **10.10.0.0/16 via 10.5.0.200** — making **10.10.0.0/16 the externally routable prefix for the VPC**.

This NAT/NoNAT split reappears in 4.12 as a checkbox. But first — gateways, which connect *subnets to subnets*, even across sites.

## 4.8 Network gateways — L3 VPN, L2 VXLAN VTEP, and BGP

The **Network Gateway** is a **connector between subnets**, and ECA 02 already showed you its two famous tricks: [[Nutanix/ECA/02_Cluster_Networking|ECA 02 — Cluster Networking]] introduced **VPN** and **VTEP** as *subnet extension* methods between availability zones. FVN promotes those into first-class **gateway connection types** and adds two more:

| Connection method | Endpoints it can join | Prefix relationship | Encryption |
|---|---|---|---|
| **Layer 3 VPN** | Gateway ↔ Gateway, or Gateway ↔ physical firewall/VPN appliance | **Different** prefixes (e.g. `10.10.1.0/24` ↔ `10.10.2.0/24`) | **IPsec** |
| **Layer 2 VXLAN VTEP** | Gateway ↔ Gateway, or Gateway ↔ physical router/switch **VTEP** | **Same** prefix both sides (e.g. `10.10.1.0/24` ↔ `10.10.1.0/24`) | **None** |
| **Layer 2 VXLAN VTEP over VPN** | Gateway ↔ Gateway only | Same prefix | VXLAN inside a VPN |
| **BGP** | Dynamic advertisement to a remote BGP neighbor | — | — |

**Layer 3 VPN** joins two subnets with **two separate network prefixes** (e.g. local `10.10.1.0/24` to remote `10.10.2.0/24`). With two Network Gateways, each gets an **external IP from the DHCP pool** and they must be able to communicate over those addresses; alternatively the local gateway terminates on a **remote physical firewall or VPN appliance**. Traffic flows over the VPN via IP routing inside the VPC — routes **static or shared between gateways using BGP** — encrypted with **IPsec**.

**Layer 2 VXLAN VTEP** stretches two subnets that **share the same network prefix** (`10.10.1.0/24` on both sides). Each gateway gets an external IP, or the local gateway terminates on a **remote physical VXLAN VTEP device** — any standard VXLAN gear from **Cisco, Arista, Juniper**; just enter the remote device IP. Each gateway keeps a **source MAC address table** and forwards **unicast or flooded packets**; the traffic is L2 switching in **unencrypted VXLAN**.

**Layer 2 VXLAN VTEP over VPN** wraps that stretch in encryption: the VXLAN connection is **tunneled through an existing VPN**, and the gateway VM provides **both** the VXLAN and the VPN — so **a gateway VM is required in both local and remote subnets**.

**BGP** is the dynamic member: **dynamic VPC subnet advertisement to a remote BGP neighbor**.

> [!warning] Match the encryption to the link (stated twice by the course)
> - Use **VPN with IPsec encryption when traffic goes over a public link** such as the Internet.
> - Use **VXLAN VTEP only on private or secured links** — the traffic is **not encrypted**. L2 semantics over a public link means **VXLAN-over-VPN**.

## 4.9 The dedicated gateways — NAT Gateway and VPN Gateway

### NAT Gateway

**Network Address Translation** modifies source or destination addresses in IP packet headers in transit — sender and receiver applications are unaware. A **NAT Gateway** uses it to give internal entities **Internet connectivity without exposing the internal network or its entities**. Its shape matters for design questions; the service:

- Is **deployed as a node or an AHV host** — NAT gateways require operations like **load balancing and routing, which Flow Virtual Networking performs automatically**.
- Is **connected to the internal network with an internal-subnet IP address** and to the external network with an **externally-routable IP address** — which may be a **private/RFC1918** address used as the NAT gateway. That IP can be **static or DHCP-assigned**.

> [!info] NAT Gateways are for NAT subnets only
> NAT Gateways are used **only when you use NAT for an external subnet** — a Routed (NoNAT) network has no use for one.

### VPN Gateway

The Nutanix VPN solution connects **on-prem clusters in distinct routing domains not directly connected** — **VPCs within the same cluster, remote clusters, or remote sites**. You create a **VPN endpoint in each site**: a **local VPN gateway**, a **remote VPN gateway**, and the **VPN connection** between them.

The **local gateway** can be instantiated **in a VPC context or a legacy VLAN context** — launching it *inside* a VPC allows **stretching the VPC** across sites (the course figure stretches a Blue VPC between two sites over a VPN). The **remote gateway** is not a VM — it's a **pointer, a database entry** describing the peer endpoint, whose key information is the **source IP of the remote VPN endpoint**.

> [!important] Two endpoints, Nutanix-only, IKEv2-pinned
> - A VPN connection connects **only one endpoint to another** — **two VPCs in the same cluster**, or **VPCs in different clusters in the same site**; never three-way.
> - The FVN VPN service connects **only endpoints using the Nutanix VPN-based gateway service** — third-party peers attach through the gateway *type* below, not as peer endpoints.
> - The **local VPN gateway accepts IKEv2 packets only from the remote gateway's configured source IP**.

The local gateway VM runs **IKEv2, IPsec, and routing (BGP and OSPF)**. Gateway configurations come in two types: **on-premises Nutanix VPN Gateway** (using the Nutanix VPN solution) or **on-premises Third-Party Gateway** (your own third-party-vendor VPN solution). The **VPN connection** is the **IPsec tunnel between local and remote gateways** — created by selecting the two gateways it joins.

## 4.10 Overlay vs VLAN — one abstraction above ECA

Now that every construct is on the table, the course puts the two models side by side — ECA 02's VLAN world meets the overlay world head-on. A **VLAN** supports an IP subnet that **must be supported by the underlying switches and routers** — the same VLAN and subnet you create in the hypervisor must also exist in the network infrastructure. That's the dependency overlays break. A VLAN is **layer-2** segmentation: it separates broadcast domains virtually/logically, behaving as if segmented by a physical L2 switch without L3 IP-based subnets; its traffic usually can't traverse outside the VLAN. Its advantage is economy: **VLAN networks require only L2 connectivity and none of the L3 FVN features**.

An **overlay subnet in a VPC is independent of the underlying network infrastructure** — usable in the cluster **as soon as it's created**, with no matching subnet required anywhere physical. A VPC creates an **overlay network** — a virtual network built on top of the **underlay** — and it's **self-sufficient**: create subnets, let VMs communicate across subnets transparently to the underlay, reach the outside via a **NAT gateway**, cross sites via a **network gateway**.

| | **VLAN** | **Overlay (VPC subnet)** |
|---|---|---|
| Where it must exist | Hypervisor **and** physical switches/routers | Prism Central only — **nowhere else** |
| Address space | Coupled to the physical network | **Decoupled** — may overlap other VPCs and the physical network |
| Changes require | Physical network configuration | Create/update/delete **without physical reconfig or powering systems down** |
| Reach | Single L2 domain; traffic usually can't leave it | Can **span multiple clusters**; exits via NAT/VPN gateways |
| Prerequisite | L2 connectivity only | **VLAN networks are still necessary for bootstrapping FVN** |

That last row is the honest constraint: overlays float *on top of* something, and the something is still VLANs and physical networking.

> [!tip] The VLAN details that keep overlays honest
> - Nutanix recommends **`VLAN0`** as the default untagged (native) VLAN for a CVM and AHV host; create VLANs for user VMs from the **Network Configuration** page and virtual switches via its **Create Virtual Switch** dialog.
> - **Control-plane split**: VLAN-backed subnets for *external connectivity* are managed by the **Flow Networking control plane**; traditional AHV VLAN **IPAM** networks are managed by **Acropolis**.

> [!warning] Never register the same VLAN twice
> Do not configure the same VLAN as **both** a Flow Networking external network **and** an AHV IPAM network — you get **IP address conflicts**.

## 4.11 Enabling (and disabling) the Network Controller

Everything above requires the **Network Controller** — enabling it unlocks **VPCs, overlay subnets, floating IPs, and policy-based routing**. The procedure doubles as a readiness audit of Prism Central:

1. Open the **Network Controller (formerly Advanced Networking)** page: **Entities → Prism Central Settings → Network** in the **Infrastructure** application.
2. Confirm **Prism Central has access to `download.nutanix.com`** and that **Microservice Infrastructure is configured**. The **Microservice Infrastructure** link opens the **Manage Prism Central** page, showing the PC-on-microservices deployment details — the deployment shape behind the "three extra-large Prism Central VMs" cost from 4.2.
3. Click **Enable**; Prism Central displays the deployment progress.
4. When complete, the page shows **service status, health status, and the compatible clusters** in your environment, plus a place to **check for updates**.

While there, note **Network Controller for VLAN Management**: enables **centralized VLAN management** and access to the **latest security and networking features**, can be **set as the default** for easy subnet creation, and changed per-subnet during creation.

Disabling is the reverse with one hard gate:

> [!warning] You can't disable your way out of a live deployment
> **Flow Networking cannot be disabled while any external subnets and VPCs are in use.** Delete the external subnets and VPCs first, then **Disable Network Controller → Confirm**.

The rest of the chapter is the build order: external subnet → VPC → overlay subnet → routes → VMs → policies.

## 4.12 Implementing VPCs — the build order

AHV provides the framework for on-prem VPCs: **advanced networking subnets and DHCP management**, **multiple uplink and bridge management via the virtual switch (VS)**, and **VPN gateways and connections**. A VPC itself is a *virtualized network of resources isolated from the rest of the resource pool*, using namespace techniques (IP-based subnets or VLAN-based networking). You assemble one in a fixed order, because each layer consumes the one below it.

**Step 1 — external subnet (VLAN, with external connectivity).** From the **Subnets** dashboard (**Entities → Network & Security**) or a VPC details view, **Create Subnet**, name it, pick the type — **VLAN** or **Overlay**. (Overlay comes later — overlay subnets only exist *after* a VPC.) For a VLAN subnet provide the **VLAN ID**, the **cluster**, and a **virtual switch** configured for that VLAN.

> [!info] That "VLAN ID" field has an NC2 alter ego
> The same VLAN ID parameter is used for **Transit VPC networking in Nutanix Cloud Clusters on Azure** — the transit VPC contains the subnets used for network access to IP addresses *outside an NC2 instance*.

The **External Connectivity for VPCs** toggle then decides the subnet's role:

- **Toggle ON**: optionally check **NAT** (the NAT-vs-NoNAT fork from 4.7), enter the **network IP prefix and gateway IP address**, and optionally **Add IP Pool** for automatic assignment to virtual NICs.
- **Toggle OFF**: optionally select **IP Address Management** (network prefix + gateway), **Add IP Pool**, and optionally **Override DHCP Server** to enter the **DHCP Server IP address** — the reserved IP for the **Acropolis DHCP server**, *visible only to VMs on this network* and *responding only to DHCP requests*; unchecked, it's generated automatically.

In **Advanced Configuration**, the subnet defaults to **VLAN Basic** — change it to use **Network Controllers**, then **Save**.

**Step 2 — the VPC.** On the **Virtual Private Clouds** dashboard, **Create VPC**: a name; optionally the **Transit VPC** toggle (external connectivity *for other VPCs*); then external connectivity — **External Subnets** (a VLAN subnet with external connectivity **is required**; without one the section is greyed out), optional **Externally Routable IP Addresses** (**used when the external subnet is without NAT** — IPs within the VPC that communicate externally without NAT), and **DNS** server IP. Click **Create**.

> [!important] Enable first, build second — and route the default
> - You **must enable Advanced Networking before you can create VPCs**.
> - For **north-south connectivity**, configure the **default route `0.0.0.0/0` to the external subnet as next hop** — nothing leaves the cluster without it.

**Step 3 — overlay subnet.** From the Subnets dashboard or the VPC details view's **Subnets** tab, **Create Subnet** with type **Overlay**: select the **VPC**, enter the **network IP prefix and gateway IP address**, optionally **Add IP Pool**, and in **Domain Settings** optionally set **Domain Name Servers, Domain Search, Domain Name, TFTP Server Name and Boot File Name**. **Create** — and the subnet is live, with nothing to configure downstream.

**Step 4 — static routes.** VPC details → **Routes** tab → **Manage Static Routes** → **Add Static Route**: destination IP address + next hop from the dropdown; **+ Add Static Route** stacks multiples in one pass; **Save**.

Everything you built stays editable: **subnets** via the Subnets list (**Actions → Update**) or the VPC details **Subnets** tab (**Update** link); the **VPC** via the list view (**Actions → Update** — name and external connectivity parameters); **static routes** through the same **Manage Static Routes** dialog.

> [!important] The subnet's Type is permanent
> You **cannot edit or update the subnet Type field** — a **VLAN** subnet can never become **Overlay**. Choose the model at creation; a model change means a new subnet.

## 4.13 Attaching subnets to VMs and managing their IP addresses

**Attach**: VMs dashboard (**Entities → Compute & Storage**) → select VM → **Actions → Update** → **Resources** tab → **Attach to Subnet** under **Networks**. The dialog adapts to subnet type: an unmanaged network offers **Network Connection State** and **NIC Configuration**; an **Overlay Network** adds **Private IP Assignment** (with **Assignment Type**, **IP Address**, **Secondary IP Addresses**) and **Floating IP Assignment**. **Save**.

Once a VM sits on an overlay, its addresses come in two types: a **primary address** — assigned during initialization, either **static (you assign)** or **dynamic (DHCP server assigns from the pool)** — and a **secondary IP address**, which is **overlay networks only**. A secondary IP can be **permanently associated with a specific NIC or moved to another NIC**, and that **NIC ownership matters for security routing policies**. Five reasons to configure one:

- **Multiple floating IPs on one VM** without creating multiple NICs — or a 1:1 floating-IP-to-secondary-IP mapping on a single NIC.
- **Appliances — load balancers** prominent among them — needing **multiple IP addresses on each interface**.
- **High Availability**: IP ownership **moves from active to standby** when the active entity goes down.
- **Clustered applications**: IP ownership **follows the leader**.
- **Nutanix Files hosted in a VPC** — the canonical clustered-application case.

> [!warning] Ownership moves are the application's problem
> If an application uses secondary IPs as virtual IPs and NIC ownership changes dynamically **without the application incorporating those changes, the VPCs configured for such applications fail**.

**Viewing what a VM holds**: VM details → **NICs** tab → **See More** in the **IP Address** column opens the **IP Address Information** dialog — and **See More appears only when the VM has secondary IPs configured**, a useful negative signal when auditing.

**Creating secondary IPs**: VMs → **Actions → Update** → **Resources** → **Networks** → the **Edit** icon → in the **Update NIC** dialog enter **Secondary IP Addresses** → **Save**.

> [!important] Secondary IP constraints
> - Secondary IPs can be configured **only for VMs in an Overlay network**.
> - They must be **within the same subnet as the NIC's primary IP** (shown in the **Private IP Assignment** section of the dialog).
> - They must **not be the same as the Private IP Assignment IP** on the NIC.

**Binding them inside the guest**: VM details → **Console** tab → log in as **root** and run:

```bash
ifconfig <interface> <secondary ip address> <network mask>
```

| Parameter | Meaning |
|---|---|
| `<interface>` | The VM's interface, e.g. `eth0` — or a **subinterface** like `eth0:1`, `eth0:2` |
| `<secondary ip address>` | The secondary IP you created and want to associate with the interface |
| `<network mask>` | The expansion of the secondary IP's network prefix — `10.0.0.0/24` → `255.255.255.0` |

Repeat for every secondary IP, then exit the console.

**Assigning secondary IPs to Floating IPs** makes them externally reachable: on the **Floating IPs** page (**Entities → Network & Security**), either assign at request time (in the **Assign Floating IPs** section of the **Request Floating IP** dialog — secondary IPs must already be configured and ready) or afterwards (select the floating IP → **Actions → Update**).

**Requesting floating IPs**: **Floating IPs** page → **Request Floating IP** → select the **external subnet** and enter the number of floating IPs — **up to a maximum of 50**. Optionally tick **Assign Floating IPs** to attach them immediately; the system then offers one row per requested IP where you pick the **VPC and IP address**. **Save**. Multiple floating IPs can map to the multiple secondary IPs you created on one NIC — one VM, many public faces.

> [!important] Floating IPs and VPN gateways
> A floating IP is **Internet-accessible and associated with the private IP of a VM's virtual NIC** — that association makes the VM reachable from the Internet. And **each VPN gateway requires a floating IP**: provide one at VPN gateway creation, or FVN **automatically allocates one**.

## 4.14 Securing your subnets — policies in practice

**Policies** secure your subnets — and in turn the VMs on them — by creating rules to **allow, deny, or reroute** traffic: among subnets inside the VPC, to and from the Internet, and (the reroute case) steering traffic from the Internet through, say, a firewall before it reaches anything.

> [!important] The default policy is untouchable
> **You cannot update or delete the default policy.** It comes with the VPC and stays; everything you add layers on top of it by priority.

**Creating a policy**: **Virtual Private Clouds** dashboard → VPC details → **Network Policies** tab → **Create Policy**, walking the full match/action model from 4.6:

1. **Priority** — a number **between 10 and 1000**; the higher the number, the higher the priority (ACLs at **100 and 70**: the 100 takes precedence). The **Understand Priorities** link explains the ordering right in the dialog.
2. **Source and destination** — **Any** (any IP address); **External** (an IP address *outside the subnets configured for the VPC*); or **Custom** (a specific **Source/Destination Subnet IP with prefix** — required only when Custom is selected).
3. **Protocol** — **Any**, a **protocol number** (an integer naming the protocol to prioritize), or **TCP, UDP or ICMP** with the appropriate fields.
4. **Action** — **permit, deny, or reroute**.
5. Optionally set the policy **in reverse direction** for bidirectional communication — with stateless policies, this is how a permitted flow gets its return traffic through.

Click **Create**. **Updating**: same path — VPC details → **Network Policies** tab → select policy → **Actions → Update** — for every policy except the default.

## Key takeaways

- **FVN** = the SDN overlay for on-prem AHV: app-driven networking (VPCs, VPNs, NAT, policies) from Prism Central; **three planes** — PC management / network controller control / AHV data; for customers that can absorb **three extra-large Prism Central VMs** (not SMB/ROBO).
- The **VPC** is the basic unit: an isolated **network namespace with one virtual router**; its IPs may **overlap other VPCs and the physical network**; keep a VPC in one cluster/AZ; **one VM belongs to exactly one VPC** — never VPC+VLAN or VPC+VPC.
- **Overlay subnets** ride **GENEVE** tunnels between AHV hosts — **nothing needed on the ToR switches**; the **first IP of each subnet is its default gateway** (unalterable); routing-table prefixes must be **unique**.
- **Policies**: **stateless**, evaluated **1000 → 10**, match **src/dst IPv4, protocol, src/dst port**, actions **Permit/Deny/Reroute**; reroute = one **NFVM per VPC** (vs one per host); same-subnet traffic bypasses policies; permitting over a drop needs **forward AND reverse rules**.
- **External Networks** (one PE cluster; VLAN + gateway + IP pool + NAT type; shared by many VPCs): **NAT** — per-VPC **SNAT IP**, floating IPs for ingress, floating IP overrides SNAT on egress; **Routed/NoNAT** — random **VPC router IP**, network team routes the VPC prefix to it.
- **Gateways**: **L3 VPN** (different prefixes, IPsec, static/BGP), **L2 VXLAN VTEP** (same prefix, unencrypted, Cisco/Arista/Juniper VTEPs, private links only), **L2 VTEP over VPN** (gateway VM both sides), **BGP** (dynamic advertisement). VPNs connect **exactly two Nutanix VPN endpoints**; the local gateway (**IKEv2/IPsec + BGP/OSPF**) accepts IKEv2 **only from the remote gateway's source IP**; **every VPN gateway needs a floating IP** (auto-allocated if missing).
- Enable via the **Network Controller** (needs **Microservice Infrastructure** + `download.nutanix.com` access); **cannot disable while external subnets/VPCs exist**; north-south needs the **default route `0.0.0.0/0` to the external subnet**; subnet **Type is immutable**.
- **IP management**: primary (static/DHCP) + **secondary IPs — overlay only**, same subnet as primary, ≠ the private-assignment IP, bound in-guest via `ifconfig`; they enable multi-floating-IP VMs, load-balancer appliances, HA/cluster ownership moves, Nutanix Files in a VPC — apps must handle dynamic ownership or **the VPC fails**; request floating IPs **up to 50** at a time.
- **Policies in the UI**: VPC → **Network Policies → Create Policy** — priority 10–1000 (higher wins), src/dst **Any/External/Custom**, protocol **Any/number/TCP-UDP-ICMP**, action **permit/deny/reroute**, optional reverse direction; the **default policy can never be updated or deleted**.

## Test yourself (course knowledge checks)

The course's feedback boxes for this module are empty, so each explanation is drawn from the module's own text.

1. **What is Flow Virtual Networking?**

   - ☐ Unifies cloud security and infrastructure operations for workloads and data on any cloud type with cloud security managed services while automating incident response with intelligent analysis through regulatory compliance.
   - ✅ **Integrates tools to deploy networking features like Virtual Private Cloud (VPC) and Virtual Private Network (VPN) to support flexible app-driven networking that focuses on VMs and applications instead of virtual LANs and network addresses.**
   - ☐ Streamlines deployment and scaling of applications across hybrid clouds with self-service, automation, and centralized role-based governance.
   - ☐ Bridges the physical and virtual infrastructure, combining them into one unified platform with the simplicity that enterprises have grown to rely on.

   *Why:* the module's verbatim definition — the distractors describe other Nutanix offerings (cloud security services, NCM-style governance, generic HCI), none of which mention VPC/VPN overlays or app-driven networking.

2. **What is a Virtual Private Cloud?**

   - ✅ **A logically isolated network that provides the complete IP address space for hosting user-configured VPNs.**
   - ☐ An application-centric microsegmentation solution that provides protection of east-west traffic to your Nutanix environments based on stateful, distributed firewall policies.
   - ☐ Nutanix Software that creates software-based firewalls for your critical apps and data without the management overhead.
   - ☐ The virtual network from which guest VMs migrate during a failover or failback.

   *Why:* a VPC is an **isolated network namespace with its own virtual router**, free to use any IP space — including for VPNs you configure — without collision with other VPCs or the physical network. The second option describes **Flow Network Security** (chapter 06).

3. **Which networking feature must be enabled before creating a Virtual Private Cloud (VPC)?**

   - ☐ Network Segmentation
   - ☐ Network Security
   - ✅ **Network Controller**
   - ☐ Managed Networks

   *Why:* the Create VPC wizard is a dead end until the **Network Controller (formerly Advanced Networking)** is enabled from **Entities → Prism Central Settings → Network** — and it cannot be disabled again while external subnets and VPCs are in use.

4. **When creating policies to secure the subnets, what rules can be created in Prism Central?**

   - ✅ **Prism Central allows you to create rules to allow, deny, or reroute traffic.**
   - ☐ Prism Central only allows you to allow or deny traffic.
   - ☐ Prism Central only allows you to reroute traffic.
   - ☐ Prism Central does not support this functionality.

   *Why:* VPC policies take exactly three actions — **Permit, Deny, Reroute** — and reroute is what lets a single NFVM (load balancer or firewall VM) serve the entire VPC. An "allow/deny only" answer forgets the action that separates FVN policies from plain ACLs.

---

Next chapter: [[Nutanix/AAPM/05_Cluster_Security|05 — Cluster Security]], where the network gives way to the adversary.
