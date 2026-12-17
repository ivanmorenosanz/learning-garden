---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "Routing, Firewall and App Gateway"
questions: 13
entries: 12
qnums: [99, 113, 177, 309, 393, 443, 457, 483, 554, 572, 573, 604]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Routing, Firewall and App Gateway

**12 questions** · Dump Q99–Q604 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Retired service: Q309
> Network Performance Monitor is closed to new tests; the current tool is Connection Monitor, which is not among this old item's options.

---

## Q099 - vnet-peering-backbone

You have an Azure subscription that contains the virtual networks shown in the following table.

![[43_2c94e0b1-fdbd-438a-ac2d-6da6ce5bc486.png]]

| Name | Location |
|---|---|
| VNet1 | West US |
| VNet2 | Central Europe |

You need to ensure that all the traffic between VNet1 and VNet2 traverses the Microsoft backbone network.
What should you configure?

- **A.** a private endpoint
- **B.** peering
- **C.** Express Route
- **D.** a route table

**B.** peering
**Why:** **VNet peering** (here: global peering, since the VNets are in different regions) connects VNet1 and VNet2 privately; traffic between them is routed **entirely over the Microsoft backbone network** — never across the public internet. It's the direct answer for "traffic between two Azure VNets must stay on the Microsoft backbone". ExpressRoute is for connecting *on-premises* networks to Azure, and private endpoints are for accessing a specific service (e.g., storage) privately.

- **A.** A private endpoint exposes a single service (storage account, Key Vault, …) inside the VNet — it doesn't provide VNet-to-VNet connectivity.
- **C.** ExpressRoute provides private connectivity from an on-premises network to Microsoft cloud services over a private circuit — not inter-VNet traffic inside Azure.
- **D.** A route table (UDR) controls the next hop within a VNet but cannot by itself create private connectivity between two VNets.

- [Virtual network peering overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Global VNet peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview#global-peering)

---

## Q113 - route-table-subnet

You have an Azure subscription that contains the resources shown in the following table.

![[60_b7458b46-6331-4c49-b3d8-a16288442fd9.png]]

| Name | Location | Description |
|---|---|---|
| VNet1 | East US | Virtual network |
| Subnet1 | East US | Subnet on VNet1 |
| NIC1 | East US | Network interface |

You create a route table named RT1 in the East US Azure region.
To which resources can you associate RT1?

- **A.** VNet1 only
- **B.** Subnet1 only
- **C.** VNet1 and NIC1 only
- **D.** Subnet1 and NIC1 only
- **E.** VNet1, Subnet1, and NIC1

**B.** Subnet1 only
**Why:** Route tables (user-defined routes) can be associated **only with subnets** — never with a whole VNet or with an individual network interface. Since RT1 was created in East US and Subnet1 is in East US (same region), the association is valid. The subnet's effective routes then apply to every VM/NIC in that subnet.

- **A./C./E.** A route table cannot be associated at VNet scope; routing applies at the subnet level.
- **C./D./E.** A route table cannot be associated to a NIC directly (NICs inherit the subnet's route table).

- [Virtual network traffic routing — route tables and UDRs](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
- [Create, change, or delete a route table (associate to subnets)](https://learn.microsoft.com/azure/virtual-network/manage-route-table)

---

## Q177 - virtual-wan-three-hubs

Your company has three offices. The offices are located in Miami, Los Angeles, and New York. Each office contains a datacenter.

You have an Azure subscription that contains resources in the East US and West US Azure regions. Each region contains a virtual network. The virtual networks are peered.

You need to connect the datacenters to the subscription. The solution must **minimize network latency between the datacenters**.

What should you create?

- **A.** three Azure Application Gateways and one On-premises data gateway
- **B.** three virtual hubs and one virtual WAN
- **C.** three virtual WANs and one virtual hub
- **D.** three On-premises data gateways and one Azure Application Gateway

**B.** three virtual hubs and one virtual WAN
**Why:** Azure Virtual WAN provides **global transitive any-to-any connectivity**. Each datacenter connects (ExpressRoute/VPN) to its regional **virtual hub**, and hubs inside the **same** Virtual WAN are automatically interconnected, so traffic between the datacenters rides the Microsoft global backbone — the lowest-latency path. One Virtual WAN hosts all three hubs; splitting them across multiple Virtual WANs (C) would break inter-hub connectivity.

- **A.** Application Gateways are layer-7 HTTP(S) load balancers, and the "On-premises data gateway" is a Power BI/data-source gateway product — neither connects datacenters.
- **C.** Virtual hubs belonging to **different** Virtual WANs are not automatically interconnected; one hub cannot serve offices in three geographies with low latency.
- **D.** Same wrong products as A — these services do not provide site-to-site network connectivity for datacenters.

- [About Azure Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about)
- [Virtual WAN global transit network architecture](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-global-transit-network-architecture)

---

## Q309 - npm-latency-monitor

You have an existing Azure subscription that contains 10 virtual machines.
You need to monitor the latency between your on-premises network and the virtual machines.
What should you use?

- **A.** Service Map
- **B.** Connection troubleshoot
- **C.** Network Performance Monitor
- **D.** Effective routes

**C. Network Performance Monitor** *(dump-era key)*

> [!warning] Retired service — do not use for new designs
> Network Performance Monitor is no longer available for new tests. The current service is **Network Watcher Connection Monitor**, which continuously measures latency/packet loss from Azure and Arc-enabled on-prem sources. **Connection Monitor is not among the offered options**, so this item cannot be answered uniquely against current services. If an updated variant offers Connection Monitor, choose it; otherwise treat this as a legacy question.

**Why (dump-era):** NPM was the Log Analytics solution for continuous hybrid latency/topology monitoring. It required legacy monitoring agents and has since been replaced by Connection Monitor.

- **A.** Service Map discovers application components and dependencies between machines — it maps *what* communicates with *what*, not network latency.
- **B.** Connection troubleshoot (Network Watcher) runs a **single diagnostic test** on demand; it doesn't continuously monitor latency from on-premises to many VMs.
- **D.** Effective routes shows the route table applied to a VM's NIC — routing information, not latency measurements.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview

---

## Q393 - ip-flow-verify-nsg

You discover that VM3 does NOT meet the technical requirements.
You need to verify whether the issue relates to the NSGs.
What should you use?

- **A.** Diagram in VNet1
- **B.** Diagnostic settings in Azure Monitor
- **C.** Diagnose and solve problems in Traffic Manager profiles
- **D.** The security recommendations in Azure Advisor
- **E.** IP flow verify in Azure Network Watcher

**E.** IP flow verify in Azure Network Watcher

**Why:** IP flow verify (in Network Watcher) tests whether a specific packet flow — source IP/port, destination IP/port, protocol, direction — to or from a VM is **allowed or denied**, and when denied it reports exactly **which security rule** (NSG rule, NIC- or subnet-level) blocked the traffic. That makes it the precise tool for verifying whether VM3's issue is caused by an NSG configuration.

- **A.** The topology diagram in the virtual network only shows the resource topology — it doesn't evaluate security rules against traffic.
- **B.** Diagnostic settings in Azure Monitor configure log/metric export, not per-flow NSG evaluation.
- **C.** Traffic Manager's "Diagnose and solve problems" relates to DNS-based traffic routing profiles, not NSGs.
- **D.** Azure Advisor security recommendations are best-practice suggestions (e.g., enable NSG flow logs), not a verdict on whether a specific flow is blocked by a rule.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-ip-flow-verify-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

---

## Q443 - vm1-vm4-communication-peering

You need to ensure that VM1 can communicate with VM4. The solution must minimize the administrative effort.
What should you do?

(VM1 is in VNET1 and VM4 is in VNET3 — two separate virtual networks.)

- **A.** Create an NSG and associate the NSG to VM1 and VM4.
- **B.** Establish peering between VNET1 and VNET3.
- **C.** Assign VM4 an IP address of 10.0.1.5/24.
- **D.** Create a user-defined route from VNET1 to VNET3.

**B.** Establish peering between VNET1 and VNET3.
**Why:** VM1 and VM4 sit in two different virtual networks, so there is no default path between them. **VNet peering** connects the two VNets over the Microsoft backbone with a single operation per VNet (non-transitive but direct), which is the minimal-effort solution. Traffic between peered VNets is private and can use either private or public IP space, and no gateway or appliance is required.

- **A.** Network security groups only filter traffic that already has a path — they never create connectivity between isolated VNets.
- **C.** Assigning VM4 an IP address in a different subnet/space does not fix routing between separate VNets (and can break VM4's connectivity).
- **D.** A user-defined route needs a valid next hop (appliance, gateway, or peered target); without peering or a gateway there is no next hop to VNET3, so a UDR alone creates no connectivity.

> [!info]- Also appears as **Q581** with reordered options — its marked answer **D** = same option.

- [Virtual network peering overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [User-defined routes overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

## Q457 - traffic-analytics-role

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You need to ensure that an Azure Active Directory (Azure AD) user named Admin1 is assigned the required role to enable Traffic Analytics for an Azure subscription.

Solution: You assign the Traffic Manager Contributor role at the subscription level to Admin1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** **Traffic Analytics** is a Network Watcher feature that analyses NSG flow logs; enabling it requires permissions over Network Watcher and NSG flow-log resources — e.g., the **Network Watcher Contributor** role (Microsoft.Network/networkWatchers/*) plus read access — not the Traffic Manager Contributor role. **Traffic Manager Contributor** only grants rights to Microsoft.Network/trafficManagerProfiles, which has nothing to do with Traffic Analytics, so the goal is not met.

- **A.** The Traffic Manager Contributor role contains no permissions on networkWatchers, flow logs, Log Analytics workspaces, or storage — it cannot enable or configure Traffic Analytics.

- [Traffic Analytics overview](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics)
- [Azure built-in roles (Network Watcher Contributor, Traffic Manager Contributor)](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)

---

## Q483 - ip-forwarding-user-defined-routes

You have an Azure subscription named Subscription1.

Subscription1 contains the virtual machines:

![[550_755ddb9f-a773-48d2-aa86-b505a83f2040.png]]

| Name | IP address |
|---|---|
| VM1 | 10.0.1.4 |
| VM2 | 10.0.2.4 |
| VM3 | 10.0.3.4 |

Subscription1 contains a virtual network named VNet1 with the subnets:

![[533_da0848d6-e12c-4cb9-8e1b-4d29c2ee8926.png]]

| Name | Address space | Connected virtual machine |
|---|---|---|
| Subnet1 | 10.0.1.0/24 | VM1 |
| Subnet2 | 10.0.2.0/24 | VM2 |
| Subnet3 | 10.0.3.0/24 | VM3 |

VM3 has multiple network adapters, including a network adapter named NIC3. IP forwarding is enabled on NIC3. Routing is enabled on VM3.

You create a route table named RT1 with the routes:

![[316_17419580-28e7-4e35-b605-d6155f2bf01f.png]]

| Address prefix | Next hop type | Next hop address |
|---|---|---|
| 10.0.1.0/24 | Virtual appliance | 10.0.3.4 |
| 10.0.2.0/24 | Virtual appliance | 10.0.3.4 |

You apply RT1 to Subnet1 and Subnet2.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[524_0ad018b0-5a70-441f-b154-20486c4138a1.png]]

Hot area — three statements with Yes/No radio cells:

| Statement | Yes | No |
|---|---|---|
| VM3 can establish a network connection to VM1. | ✅ | ☐ |
| If VM3 is turned off, VM2 can establish a network connection to VM1. | ☐ | ✅ |
| VM1 can establish a network connection to VM2. | ✅ | ☐ |

**Yes / No / Yes.**

**Why:**
- **Box 1: Yes.** VM3 sits in Subnet3, which has no route table, so VM3 reaches VM1 via the default intra-VNet system route. Return traffic from Subnet1 to VM3 (10.0.3.0/24) matches no UDR in RT1, so the default VNet route still applies — the connection works.
- **Box 2: No.** Subnet2 has RT1, which forces all traffic destined to 10.0.1.0/24 to the next-hop virtual appliance 10.0.3.4 (VM3). If VM3 is off, that traffic is dropped, so VM2 cannot reach VM1.
- **Box 3: Yes.** Subnet1's RT1 routes traffic to 10.0.2.0/24 through VM3. With IP forwarding enabled on NIC3 and routing enabled in the VM3 OS, VM3 forwards VM1's packets to VM2, and the mirrored route in Subnet2 returns the reply through VM3.

- **Box 1 = No:** would assume the UDRs block direct VM3→VM1 traffic. They don't — RT1 is not applied to Subnet3, and the UDR prefixes don't cover the 10.0.3.0/24 subnet.
- **Box 2 = Yes:** ignores that the next hop for 10.0.1.0/24 from Subnet2 is a now-dead virtual appliance; the UDR does not silently fall back to direct routing.
- **Box 3 = No:** would assume a VM can't route between other VMs. A VM forwards traffic between interfaces as long as IP forwarding is enabled on the Azure NIC(s) and the guest OS routes packets — exactly VM3's configuration.

- [Virtual network traffic routing (user-defined routes)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Create, change, or delete a network interface](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)

---

## Q554 - outbound-firewall-route

You have an Azure subscription that contains the resources shown in the following table.

You need to manage outbound traffic from VNET1 by using Firewall1.

What should you do first?

- **A.** Configure the Hybrid Connection Manager.
- **B.** Upgrade ASP1 to the Premium SKU.
- **C.** Create a route table.
- **D.** Create an Azure Network Watcher.

**C.** Create a route table.

**Why:** To force outbound traffic (including the App Service–integrated App1's traffic) through Firewall1, you need a **user-defined route table** attached to VNET1's subnets, with a route (e.g., 0.0.0.0/0) whose next hop is Firewall1's private IP. Creating that route table is the first actionable step; once it exists, you bind it to the subnet and (for App Service integration) enable "Route all". ASP1 is already Standard, so no upgrade is required for VNet integration.

- **A.** Hybrid Connection Manager is for point-to-site connections to on-premises resources from an app — unrelated to routing VNET1 egress via the firewall.
- **B.** ASP1 is already Standard, which fully supports regional VNet integration; Premium isn't needed to route outbound traffic.
- **D.** Network Watcher is a diagnostic/monitoring service; it doesn't influence routing decisions.

- [Tutorial: Create a route table (UDR)](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-create-route-table-portal)
- [App Service virtual network integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)

---

## Q572 - azure-firewall-vnet-region-rg

You have an Azure subscription that contains the virtual networks shown in the following table.

![[363_17ac0891-3354-4d35-a1bb-ae6df0062774.png]]

| Name | Azure region | Resource group |
|---|---|---|
| VNET1 | West US | RG1 |
| VNET2 | Central US | RG1 |
| VNET3 | Central US | RG2 |
| VNET4 | West US | RG2 |

You need to deploy an Azure firewall named AF1 to RG1 in the West US Azure region.
To which virtual networks can you deploy AF1?

- **A.** VNET1, VNET2, VNET3, and VNET4
- **B.** VNET1 and VNET2 only
- **C.** VNET1 only
- **D.** VNET1, VNET2, and VNET4 only
- **E.** VNET1 and VNET4 only

**C. VNET1 only**
**Why:** Per the Azure Firewall FAQ, there **are resource group restrictions**: "The **Azure Firewall and virtual network must be in the same resource group**," and all resources (firewall, VNet, public IP) must be in the same subscription. AF1 must be deployed to **RG1**, so only VNets in RG1 qualify — that rules out VNET3 and VNET4 (both in RG2). Additionally, the firewall must live in a VNet of the same region it is deployed in (West US), which also rules out VNET2 (Central US). Only **VNET1** (RG1, West US) satisfies both constraints.

- **A.** VNET2/VNET3 are Central US (wrong region) and VNET3/VNET4 are in RG2 (wrong resource group).
- **B.** VNET2 is in Central US, not the firewall's region.
- **D.** VNET2 is the wrong region and VNET4 is in the wrong resource group (RG2).
- **E.** VNET4 is West US but resides in **RG2**; the firewall and its virtual network must be in the same resource group.

- https://learn.microsoft.com/en-us/azure/firewall/firewall-faq
- https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal

---

## Q573 - routing-preference-pop

You have an Azure subscription that contains a storage account. The account stores website data.
You need to ensure that inbound user traffic uses the Microsoft point-of-presence (POP) closest to the user's location.
What should you configure?

- **A.** private endpoints
- **B.** Azure Firewall rules
- **C.** Routing preference
- **D.** load balancing

**C. Routing preference**
**Why:** Routing preference on a storage account (public endpoint) controls *how internet traffic reaches* the account. With the **Microsoft network routing** option, inbound traffic from users enters Azure through the Microsoft global network at the **POP closest to the user** and travels the Microsoft backbone to the storage account — exactly the stated requirement. The alternative ("Internet routing") routes traffic over the user's ISP to the POP nearest the storage account.

- **A. Private endpoints** — give the storage account a private IP inside a VNet for internal access; they don't shape how public/internet inbound traffic enters Azure.
- **B. Azure Firewall rules** — filter traffic; they don't select the network path or POP for inbound users.
- **D. Load balancing** — distributes traffic across endpoints/backends; the POP-entry behavior for the storage account's public endpoint is governed by routing preference, not a load balancer.

- https://learn.microsoft.com/en-us/azure/storage/common/routing-preference-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-networking-best-practices

---

## Q604 - azure-firewall-premium-public-ips

You have an Azure subscription that has the public IP addresses shown in the following table.

![[385_a262b5ea-b581-4b54-8769-e964b37622bc.png]]

| Name | IP version | SKU | Tier | IP address assignment |
|---|---|---|---|---|
| IP1 | IPv4 | Standard | Regional | Static |
| IP2 | IPv4 | Standard | Global | Static |
| IP3 | IPv4 | Basic | Regional | Dynamic |
| IP4 | IPv4 | Basic | Regional | Static |
| IP5 | IPv6 | Standard | Regional | Static |

You plan to deploy an instance of Azure Firewall Premium named FW1.

Which IP addresses can you use?

- **A.** IP2 only
- **B.** IP1 and IP2 only
- **C.** IP1, IP2, and IP5 only
- **D.** IP1, IP2, IP4, and IP5 only

**B.** IP1 and IP2 only
**Why:** Azure Firewall requires public IP addresses of the **Standard SKU with static assignment**, and it supports **IPv4 only** — the official public IP support table ("at a glance") lists Azure Firewall as supporting static IPv4, but not IPv6 and not dynamic allocation. IP1 (Standard / Regional / Static IPv4) and IP2 (Standard / Global / Static IPv4) both meet these requirements; the Regional/Global tier is not a documented restriction for Azure Firewall. IP5 is excluded because IPv6 is not supported (the firewall subnet must be IPv4-only), and IP3/IP4 are excluded because the Basic SKU is not supported.

- **A.** IP2 only — too restrictive: IP1 (Standard, static, IPv4) is equally valid for the firewall.
- **C.** IP1, IP2, and IP5 — IP5 is IPv6, and Azure Firewall doesn't currently support IPv6 public IP addresses.
- **D.** IP1, IP2, IP4, and IP5 — adds IP4, a **Basic** SKU public IP (unsupported by Azure Firewall), plus the unsupported IPv6 IP5.

- https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses#at-a-glance
- https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/configure-public-ip-firewall
- https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/ipv6-overview

---
