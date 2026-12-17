---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "Load balancers"
questions: 42
entries: 29
qnums: [1, 20, 24, 180, 196, 295, 300, 336, 342, 345, 347, 349, 355, 356, 358, 360, 363, 378, 398, 408, 411, 433, 435, 438, 472, 476, 477, 490, 536]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Load balancers

**29 questions** · Dump Q1–Q536 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q336

---

## Q001 - LB1 session persistence

You have five Azure virtual machines that run Windows Server 2016. The virtual machines are configured as web servers.
You have an Azure load balancer named LB1 that provides load balancing services for the virtual machines.
You need to ensure that visitors are serviced by the same web server for each request.
What should you configure?

- **A.** a health probe
- **B.** Floating IP (direct server return) to Enabled
- **C.** Session persistence to Client IP and protocol
- **D.** Protocol to UDP

**C.** Session persistence to Client IP and protocol
**Why:** Session persistence (the load-balancing *distribution mode*) controls which backend instance subsequent requests from the same client go to. With **Client IP and protocol** (3‑tuple affinity), all traffic from the same source IP (and protocol) is sent to the same backend VM, so a visitor keeps hitting the same web server. Without it, the default 5‑tuple hash (which includes the source port) sends requests from the same visitor to different backends whenever the browser opens new connections.

- **A.** A health probe only tells the load balancer which backends are healthy; it does not influence which backend serves a given client.
- **B.** Floating IP (direct server return) is a NAT mode that remaps the frontend IP to the backend loopback for HA port / SQL Always On style scenarios; it has nothing to do with client affinity.
- **D.** Setting the protocol to UDP is wrong twice: web traffic is TCP, and protocol choice does not provide session affinity.

> [!info]- Also appears as **Q2** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q11** with reordered options — its marked answer **B** = same option.

> [!info]- Also appears as **Q21** with reordered options — its marked answer **D** = same option.

> [!info]- Also appears as **Q32** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q33** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q34** with reordered options — its marked answer **D** = same option.

> [!info]- Also appears as **Q282** with reordered options — its marked answer **D** = "Session persistence to Client IP and Protocol".

> [!info]- Also appears as **Q376** with reordered options — its marked answer **D** = same option.

> [!info]- Also appears as **Q471** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q574** with reordered options — its marked answer **B** = same option.

> [!info]- Also appears as **Q575** with reordered options — its marked answer **D** = same option.

> [!info]- Also appears as **Q579** with reordered options — its marked answer **C** = same option.

> [!info]- Also appears as **Q592** with reordered options — its marked answer **C** = same option.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-distribution-mode
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

---

## Q020 - LB1 session persistence

You have five Azure virtual machines that run Windows Server 2016. The virtual machines are configured as web servers.
You have an Azure load balancer named LB1 that provides load balancing services for the virtual machines.
You need to ensure that visitors are serviced by the same web server for each request.
What should you configure?

- **A.** Floating IP (direct server return) to Disabled
- **B.** Floating IP (direct server return) to Enabled
- **C.** a health probe
- **D.** Session persistence to Client IP

**D.** Session persistence to Client IP
**Why:** Client affinity on Azure Load Balancer comes from setting the rule's **session persistence** to **Client IP** (2‑tuple) — every request from a visitor's IP then lands on the same backend web server. In this option set it is the only affinity-related choice (note: the dump labels this "multiple choice," but only one option is actually correct).

- **A./B.** Floating IP (direct server return) disabled or enabled is a backend NAT remapping option — it never provides per-client affinity.
- **C.** A health probe controls backend availability only; it doesn't influence which healthy backend serves a client.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-distribution-mode
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

---

## Q024 - NSG AzureLoadBalancer health probes

You have an app named App1 that is installed on two Azure virtual machines named VM1 and VM2. Connections to App1 are managed by using an Azure Load Balancer.
The effective network security configurations for VM2 are shown in the following exhibit.

![[396_beb3e61f-cc34-4f92-a8a3-d4fb9bfda381.png]]

Exhibit summary (VM2 - Networking, effective inbound rules): NSG2 attached to Subnet11 with:
- 100 Allow_131.107.100.50 — TCP 443, source 131.107.100.50, destination VirtualNetwork → Allow
- 200 BlockAllOther443 — port 443, any protocol/source/destination → Deny
- 65000 AllowVnetInBound → Allow, 65001 AllowAzureLoadBalancerInBound → Allow, 65500 DenyAllInBound → Deny

You discover that connections to App1 from 131.107.100.50 over TCP port 443 fail.
You verify that the Load Balancer rules are configured correctly.
You need to ensure that connections to App1 can be established successfully from 131.107.100.50 over TCP port 443.
**Solution: You create an inbound security rule that allows any traffic from the AzureLoadBalancer source and has a priority of 150.**
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** With the load balancer in front of App1, VM2 must accept the load balancer's **health probes**, which arrive with the **AzureLoadBalancer** service tag on the probe port (443). Rule 200 (*BlockAllOther443*) denies port 443 from every source — including the load balancer — at priority 200, long before the built-in `AllowAzureLoadBalancerInBound` (65001) can apply. The LB therefore marks VM2 as unhealthy and connections through the LB fail. A new **Allow rule from AzureLoadBalancer with priority 150** (below 200) lets the probes in again; VM2 turns healthy, and client traffic from 131.107.100.50 on 443 is already permitted by rule 100. So the goal is met.

- **B.** This misses the actual blocker: the LB was failing its health probes because they were denied by the higher-priority (lower number) Deny rule. Allowing the AzureLoadBalancer source *before* priority 200 is precisely what restores traffic through the load balancer.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview

---

## Q180 - nva-standard-lb-floating-ip

You have an Azure subscription that contains a virtual network named VNet1. VNet1 contains four subnets named Gateway, Perimeter, NVA, and Production.

The NVA subnet contains two network virtual appliances (NVAs) that will perform network traffic inspection between the Perimeter subnet and the Production subnet.

You need to implement an Azure load balancer for the NVAs. The solution must meet the following requirements:
- The NVAs must run in an **active-active** configuration that uses **automatic failover**.
- The load balancer must load balance traffic to **two services** on the Production subnet. The services have **different IP addresses**.

Which three actions should you perform? Each correct answer presents part of the solution.

- **A.** Deploy a basic load balancer
- **B.** Deploy a standard load balancer
- **C.** Add two load balancing rules that have HA Ports and Floating IP enabled
- **D.** Add two load balancing rules that have HA Ports enabled and Floating IP disabled
- **E.** Add a frontend IP configuration, a backend pool, and a health probe
- **F.** Add a frontend IP configuration, two backend pools, and a health probe

**B, C and F.**
**Why:**
- **B — Standard load balancer:** only the Standard SKU supports the features required here — HA ports, floating IP, zone redundancy/availability-zone awareness, and better SLA. Basic LB cannot meet the requirements.
- **C — Two rules with HA Ports + Floating IP enabled:** HA ports (frontend port 0) forwards **all ports** so the NVAs can inspect any protocol/port, and **floating IP** is required in NVA scenarios where backend ports are reused / the backend must preserve the original destination IP (the two services have different IPs). Two rules are needed — one per service.
- **F — Frontend IP configuration, two backend pools, a health probe:** the health probes drive the **automatic failover** (a failed NVA/service stops receiving traffic), and the two services with different IPs are separated into **two backend pools** so each rule can target its own service.

> Note: Microsoft's HA-ports architecture doc illustrates the pure NVA pattern with a single backend pool; this exam item's accepted answer separates the two services into two pools, which is why F is correct here.

- **A.** The Basic load balancer lacks HA ports support, floating IP capabilities, and SLA-backed availability — it cannot meet the requirements.
- **D.** Disabling floating IP breaks the NVA pattern: with floating IP disabled, the appliance cannot properly handle traffic destined to the service IPs and rules cannot reuse backend ports as required.
- **E.** A single backend pool cannot distinguish the two services (different IP addresses) that each need their own rule and probe-targeting; the two-pool design (F) is required.

- [Azure Standard Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-standard-overview)
- [High availability ports overview (HA ports with NVAs)](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-ha-ports-overview)

---

## Q196 - internal-lb-app-gateway

You have an Azure subscription.

Users access the resources in the subscription from either home or from customer sites. From home, users must establish a **point-to-site VPN** to access the Azure resources. The users on the customer sites access the Azure resources by using **site-to-site VPNs**.

You have a line-of-business app named App1 that runs on several Azure virtual machines. The virtual machines run Windows Server 2016.

You need to ensure that the **connections to App1 are spread across all the virtual machines**.

What are **two possible** Azure services that you can use? Each correct answer presents a **complete** solution.

- **A.** an internal load balancer
- **B.** a public load balancer
- **C.** an Azure Content Delivery Network (CDN)
- **D.** Traffic Manager
- **E.** an Azure Application Gateway

**A and E.** an internal load balancer / an Azure Application Gateway
**Why:** All user traffic reaches Azure **over VPN tunnels** (P2S/S2S), i.e., over private connectivity. Both an **internal load balancer** (private frontend IP) and an **Application Gateway** (which can be deployed with a private frontend IP inside the VNet) distribute connections across all the backend VMs while keeping App1 reachable on the private path — each alone fully satisfies the requirement.

- **B.** A public load balancer fronts the VMs with a **public** IP; users reaching App1 across the VPN tunnels use private connectivity, and a public frontend does not fit that access model.
- **C.** A CDN caches static content at edge locations — it does not distribute client connections across backend virtual machines for a line-of-business app.
- **D.** Traffic Manager is **DNS-based** traffic distribution and requires publicly resolvable endpoints; with VPN-only private access it cannot be the load-distribution point for these connections.

- [Azure Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)
- [Azure Application Gateway overview](https://learn.microsoft.com/en-us/azure/application-gateway/overview)

---

## Q295 - nsg-flow-logs-log-analytics

You have an Azure virtual network named VNet1 that connects to your on-premises network by using a site-to-site VPN. VNet1 contains one subnet named Subnet1 (OCR: "Sunet1").
Subnet1 is associated to a network security group (NSG) named NSG1. Subnet1 contains a basic internal load balancer named ILB1. ILB1 has three Azure virtual machines in the backend pool.
You need to collect data about the IP addresses that connect to ILB1. You must be able to run interactive queries from the Azure portal against the collected data.
What should you do?

- **Resource to create = An Azure Log Analytics workspace.** The requirement is not just to capture the data but to **run interactive queries from the Azure portal** — that's Log Analytics (KQL) over ingested records. NSG flow logs written to a Log Analytics workspace can be queried directly in the portal.
- **Resource on which to enable diagnostics = NSG1.** Flow logging for load-balanced traffic through ILB1 is captured as **NSG flow logs on NSG1** (the NSG associated to Subnet1, where ILB1's backend sits). Flow logs record the 5-tuple (source/destination IP, ports, protocol) of every flow allowed/denied through the NSG — including traffic hitting the internal load balancer's frontend. Flow logs are configured on the NSG, not on the load balancer or the VMs.

- **An Azure Event Grid** — an event routing service; it does not store or enable querying of per-flow network data.
- **An Azure Storage account** — NSG flow logs *can* target blob storage, but you cannot run interactive portal queries against raw blobs (you'd need Log Analytics/Traffic Analytics).
- **ILB1** — a Basic load balancer's diagnostics don't record per-client IP flow data suitable for querying; the flow visibility comes from the NSG.
- **The Azure virtual machines** — flow logging isn't enabled on VMs; it's an NSG setting.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-nsg-flow-logs-overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview

---

## Q300 - basic-lb-backend-pool

You have an Azure subscription named Subscription1 that contains the virtual networks in the following table.

![[209_28b233fc-7ee0-4762-8dd7-fa64dda8170f.png]]

| Name | Subnets |
|---|---|
| VNet1 | Subnet11, Subnet12 |
| VNet2 | Subnet13 |

Subscription1 contains the virtual machines in the following table.

![[210_097c3f5c-157b-4c30-8c11-2d77165f5b54.png]]

| Name | Subnet | Availability set |
|---|---|---|
| VM1 | Subnet11 | AS1 |
| VM2 | Subnet11 | AS1 |
| VM3 | Subnet11 | Not applicable |
| VM4 | Subnet11 | Not applicable |
| VM5 | Subnet12 | Not applicable |
| VM6 | Subnet12 | Not applicable |

In Subscription1, you create a load balancer that has the following configurations:
- Name: LB1
- SKU: **Basic**
- Type: **Internal**
- Subnet: Subnet12
- Virtual network: VNET1

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

- **Statement 1: Yes.** VM1 and VM2 both belong to the **same availability set (AS1)**. A **Basic** load balancer's backend pool supports **virtual machines in a single availability set (or a virtual machine scale set)** — being in Subnet11 (a different subnet of the same VNet than the LB frontend in Subnet12) is fine for an internal Basic LB.
- **Statement 2: No.** VM3 and VM4 are **standalone VMs — not in an availability set and not VMSS instances**. The Basic SKU does not allow such VMs in its backend pool (NIC-based, single availability set/VMSS only), so LB1 cannot balance traffic between them.
- **Statement 3: No.** Same reason: VM5 and VM6 are in no availability set. Being on the same subnet as the LB frontend (Subnet12) doesn't matter — Basic still requires a single availability set/VMSS for backend membership.

- https://learn.microsoft.com/en-us/azure/load-balancer/skus
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
- https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management

---

## Q336 - delete-blockallother443-probes

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an app named App1 that is installed on two Azure virtual machines named VM1 and VM2. Connections to App1 are managed by using an Azure Load Balancer.
The effective network security configurations for VM2 are shown in the following exhibit.
*(Exhibit — inbound security rules: **Allow_131.107.100.50** (priority 100, Allow TCP 443 from 131.107.100.50), **BlockAllOther443** (priority 200, Deny TCP 443 from Any), plus defaults AllowVnetInBound (65000), AllowAzureLoadBalancerInBound (65001), DenyAllInBound (65500) — not included in this export)*
You discover that connections to App1 from 131.107.100.50 over TCP port 443 fail.
You verify that the Load Balancer rules are configured correctly.
You need to ensure that connections to App1 can be established successfully from 131.107.100.50 over TCP port 443.
Solution: You delete the BlockAllOther443 inbound security rule.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** The failure is caused by the custom **BlockAllOther443** deny rule (priority 200), which blocks **Azure Load Balancer health probes** on TCP 443 (probe source = the `AzureLoadBalancer` service tag / 168.63.129.16). Because the probe traffic does not match the Allow_131.107.100.50 rule at priority 100, it hits the deny at 200 before the default **AllowAzureLoadBalancerInBound** rule (65001) can apply — the load balancer marks both backend VMs unhealthy and never forwards any client traffic. Deleting BlockAllOther443 lets the default rule allow the probes again, and client flows from 131.107.100.50 on TCP 443 match the existing Allow rule at priority 100 — the goal is met.

- **B.** Answering No ignores that the deny at priority 200 is evaluated before the default allow at 65001; once removed, probes succeed and normal load-balanced traffic resumes.

- [Network security groups — how rules are processed](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Azure Load Balancer health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)
- [Azure Load Balancer — secure by default (Standard SKU)](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)

> ⚠️ **Corrected answer:** The dump marks **B (No)**; the technically correct answer is **A (Yes)** — deleting the deny rule restores the default AllowAzureLoadBalancerInBound behavior, fixes LB health probes, and allows the connections. (Community-vetted on the original question discussions.)

---

## Q342 - backend-pool-standard-public-ips

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure subscription that contains the virtual machines shown in the following table.
*(Exhibit — VM1 and VM2 in VNET1; per the original exhibit, the VMs' network interfaces carry Basic SKU public IP addresses (at least VM2 does), and VM1 is deallocated — not included in this export)*
You deploy a load balancer that has the following configurations:
- Name: LB1
- Type: Internal
- SKU: Standard
- Virtual network: VNET1

You need to ensure that you can add VM1 and VM2 to the backend pool of LB1.
Solution: You create two Standard SKU public IP addresses and associate a Standard SKU public IP address to the network interface of each virtual machine.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** For resources attached to a **Standard SKU** load balancer, any public IP address on the backend virtual machines must also be a **Standard SKU** public IP — the SKUs must match (Basic SKU public IPs are not supported with Standard LBs). Replacing the Basic SKU public IPs with **Standard SKU** public IPs on both VMs' NICs removes the SKU mismatch, so both VMs can be added to LB1's backend pool. (An internal Standard LB doesn't *require* the VMs to have public IPs, but the mismatched Basic SKU IPs are what currently block them.)

- **B.** Applying matching-Standard SKU public IPs to each VM resolves the only blocker (Basic/Standard SKU mismatch), so the goal is met.

- [Backend pool management — Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management)
- [Public IP addresses — SKU matching with load balancers](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)
- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)

> ℹ️ **Verification note:** The exhibit is not included in this export. This solution is the community-vetted answer ("Yes") on the original question discussions (the alternatives in the series — Basic SKU IP / stop VM2 / disassociate VM2 only — receive Yes/No/No per the same logic).

---

## Q345 - disassociate-public-ip-vm2

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure subscription that contains the virtual machines shown in the following table.
*(Exhibit — VM1 and VM2 in VNET1; VM2's NIC has a Basic SKU public IP address attached (the blocker), VM1 has none — not included in this export)*
You deploy a load balancer that has the following configurations:
- Name: LB1
- Type: Internal
- SKU: Standard
- Virtual network: VNET1

You need to ensure that you can add VM1 and VM2 to the backend pool of LB1.
Solution: You disassociate the public IP address from the network interface of VM2.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** Backend VMs of a **Standard SKU** load balancer may not carry a mismatched **Basic SKU** public IP address (Basic and Standard SKUs cannot be mixed in a Standard load balancer deployment). VM2's NIC carries the Basic SKU public IP shown in the exhibit; **disassociating it** removes the SKU conflict, and VM1 has no conflicting public IP — so both VMs can then be added to LB1's backend pool.

- **B.** Removing the offending Basic SKU public IP is exactly what unblocks VM2, and VM1 has no public IP to conflict — the goal is met.

- [Backend pool management — Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management)
- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Public IP addresses — SKU matching with load balancers](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)

> ℹ️ **Verification note:** The exhibit is not included in this export; this solution is the community-vetted answer ("Yes") for this item of the series.

---

## Q347 - slb1-backend-nsg-changes

You have an Azure virtual machine named VM1 that connects to a virtual network named VNet1. VM1 has the following configurations:
- Subnet: 10.0.0.0/24
- Availability set: AVSet
- Network security group (NSG): None
- Private IP address: 10.0.0.4 (dynamic)
- Public IP address: 40.90.219.6 (dynamic)

You deploy a standard, Internet-facing load balancer named slb1.
You need to configure slb1 to allow connectivity to VM1.
Which changes should you apply to VM1 as you configure slb1? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[263_5784298e-a669-43ac-86bd-29026120b6e7.png]]
*(Answer area exhibit — two dropdowns, three choices each)*

**Box 1 — Before you create a backend pool on slb1, you must:**
| Choices | Correct |
|---|---|
| Create and assign an NSG to VM1 | |
| **Remove the public IP address from VM1** | ✅ |
| Change the private IP address of VM1 to static | |

**Box 2 — Before you can connect to VM1 from slb1, you must:**
| Choices | Correct |
|---|---|
| **Create and configure an NSG** | ✅ |
| Remove the public IP address from VM1 | |
| Change the private IP address of VM1 to static | |

**Box 1 = Remove the public IP address from VM1. Box 2 = Create and configure an NSG.**
**Why:**
- **Box 1:** Backend VMs of a public **Standard** load balancer must have either **no public IP** or a **Standard SKU** public IP (SKUs must match; Basic isn't supported). VM1's public IP is **dynamic** assigned — a Basic SKU trait — so it must be removed before VM1 can join the backend pool.
- **Box 2:** A Standard load balancer is **secure by default**: inbound flows are dropped unless a **network security group** on the subnet or NIC explicitly allows the traffic. With "NSG: None" on VM1, traffic forwarded by slb1 can't reach it until an NSG allowing the flow is created and configured.

- [Azure Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)
- [Backend pool management](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management)
- [Public IP addresses (SKU matching)](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)

---

## Q349 - lb1-availability-set-probe

You have an Azure subscription that contains the resources in the following table.
*(Exhibit — VM1 and VM2 in the same availability set AVSET1; VNET1 — not included in this export)*
You install the Web Server server role (IIS) on VM1 and VM2, and then add VM1 and VM2 to LB1.
LB1 is configured as shown in the LB1 exhibit. *(LB1 — Basic SKU, backend pool with VM1 and VM2 — not included in this export)*
Rule1 is configured as shown in the Rule1 exhibit. *(Rule1 — TCP, port 80, health probe Probe1.htm — not included in this export)*
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[266_e1af0025-6094-4a60-add1-fc657a526cf0.png]]
*(Answer area exhibit — three statements with Yes/No radio buttons)*

| Statements | Yes | No |
|---|---|---|
| VM1 is in the same availability set as VM2. | ✅ | |
| If Probe1.htm is present on VM1 and VM2, LB1 will balance TCP port 80 between VM1 and VM2. | ✅ | |
| If you delete Rule1, LB1 will balance all the requests between VM1 and VM2 for all the ports. | | ✅ |

**Statement 1: Yes. Statement 2: Yes. Statement 3: No.**
**Why:**
- **Statement 1 (Yes):** A **Basic** load balancer supports backend VMs only within a **single availability set** (or a VM scale set) — the exhibit shows VM1 and VM2 in the same availability set.
- **Statement 2 (Yes):** Rule1 balances TCP **80** and uses a health probe (Probe1.htm). With Probe1.htm present on both VMs, the probes succeed, both instances stay in rotation, and LB1 load balances TCP 80 across them.
- **Statement 3 (No):** Deleting Rule1 removes the only load-balancing rule; rules do not generalize — without Rule1 there is no definition of which frontend port maps to the backend, so LB1 balances nothing (each rule defines its own frontend/backend port mapping).

- [Azure Load Balancer SKUs (Basic behavior and availability sets)](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Load Balancer health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)
- [Load Balancer components (frontend, rule, backend pool)](https://learn.microsoft.com/en-us/azure/load-balancer/components)

---

## Q355 - azureloadbalancer-cost-trick

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an app named App1 that is installed on two Azure virtual machines named VM1 and VM2. Connections to App1 are managed by using an Azure Load Balancer.
The effective network security configurations for VM2 are shown in the following exhibit.
*(Exhibit — inbound rules: Allow_131.107.100.50 (priority 100, Allow TCP 443), BlockAllOther443 (priority 200, Deny TCP 443 from Any), defaults AllowAzureLoadBalancerInBound (65001) and DenyAllInBound (65500) — not included in this export)*
You discover that connections to App1 from 131.107.100.50 over TCP port 443 fail.
You verify that the Load Balancer rules are configured correctly.
You need to ensure that connections to App1 can be established successfully from 131.107.100.50 over TCP port 443.
Solution: You create an inbound security rule that allows any traffic from the AzureLoadBalancer source and has a cost of 150.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Network security rules have **no "cost" property** — rules are ordered by **priority** (a number between 100 and 4096), not by cost. As stated, the solution is invalid ("cost" cannot be configured), so the goal cannot be met by this rule. (Note: had the wording been *priority* of 150, an allow rule for the `AzureLoadBalancer` service tag placed before the BlockAllOther443 deny at 200 would unblock the LB health probes and meet the goal — the "cost" wording is the trap.)

- **A.** Would only be defensible if the property were *priority*; with "cost" the rule cannot exist, and in any case "cost" is not an NSG concept.

- [Network security groups — priority and rule evaluation](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Azure Load Balancer health probes (source IP / AzureLoadBalancer tag)](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)

---

## Q356 - basic-public-ip-backend-pool

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure subscription that contains the virtual machines shown in the following table.
*(Exhibit — VM1 and VM2 in VNET1; VM1 is deallocated; VM2's NIC carries a Basic SKU public IP address — not included in this export)*
You deploy a load balancer that has the following configurations:
- Name: LB1
- Type: Internal
- SKU: Standard
- Virtual network: VNET1

You need to ensure that you can add VM1 and VM2 to the backend pool of LB1.
Solution: You create a Basic SKU public IP address, associate the address to the network interface of VM1, and then start VM1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** With a **Standard SKU** load balancer, any public IP on a backend VM must also be a **Standard SKU** public IP — Basic and Standard SKUs cannot be mixed. Attaching a **Basic SKU** public IP to VM1 creates exactly the SKU mismatch that blocks VMs from joining a Standard LB backend pool, and it does nothing about the existing Basic SKU public IP on VM2's NIC. Starting VM1 doesn't change either condition — the goal is not met.

- **A.** The Basic SKU public IP is the wrong SKU for a Standard load balancer deployment, and VM2's Basic public IP remains — both VMs still can't be added.

- [Backend pool management — Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management)
- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Public IP addresses — SKU matching with load balancers](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)

---

## Q358 - deny-rule-64999-no

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an app named App1 that is installed on two Azure virtual machines named VM1 and VM2. Connections to App1 are managed by using an Azure Load Balancer.
The effective network security configurations for VM2 are shown in the following exhibit.
*(Exhibit — inbound rules: Allow_131.107.100.50 (priority 100, Allow TCP 443), BlockAllOther443 (priority 200, Deny TCP 443 from Any), defaults AllowAzureLoadBalancerInBound (65001) and DenyAllInBound (65500) — not included in this export)*
You discover that connections to App1 from 131.107.100.50 over TCP port 443 fail.
You verify that the Load Balancer rules are configured correctly.
You need to ensure that connections to App1 can be established successfully from 131.107.100.50 over TCP port 443.
Solution: You create an inbound security rule that denies all traffic from the 131.107.100.50 source and has a cost of 64999.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The connections fail because the **BlockAllOther443** deny rule (priority 200) blocks the **Load Balancer health probes** on TCP 443, so the load balancer considers the backend VMs unhealthy and forwards no traffic. Adding another **deny** rule — for the very client IP you are trying to connect from — cannot fix anything: it doesn't restore probe traffic, and a deny at priority 64999 (below 65001's default allow) only makes access worse. Nothing about a deny rule opens the path to App1.

- **A.** Deny rules never create connectivity; the probe block at priority 200 remains the actual problem, and denying the client's source IP can only block more traffic.

- [Network security groups — rule evaluation order](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Azure Load Balancer health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)

---

## Q360 - backend-pool-stop-vm2

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure subscription that contains the virtual machines shown in the following table.
*(Exhibit — VM1 and VM2 in VNET1; VM1 has no public IP (deallocated); VM2's NIC carries a Basic SKU public IP address — not included in this export)*
You deploy a load balancer that has the following configurations:
- Name: LB1
- Type: Internal
- SKU: Standard
- Virtual network: VNET1

You need to ensure that you can add VM1 and VM2 to the backend pool of LB1.
Solution: You create a Standard SKU public IP address, associate the address to the network interface of VM1, and then stop VM2.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Both VMs must be added to the backend pool, and VM2 is the one carrying the **Basic SKU public IP** that conflicts with a **Standard SKU** load balancer (SKUs must match). Giving VM1 a Standard public IP and **stopping** VM2 removes neither problem — stopping a VM does not disassociate its public IP, so VM2 still carries the mismatched Basic SKU public IP and cannot be added to the backend pool. The goal is not met.

- **A.** VM2 remains blocked (its Basic SKU public IP is untouched), so the requirement to add **both** VMs fails regardless of VM1's new IP.

- [Backend pool management — Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management)
- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Public IP addresses — SKU matching with load balancers](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)

---

## Q363 - nsg-rule-priority-not-the-fix

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an app named App1 that is installed on two Azure virtual machines named VM1 and VM2. Connections to App1 are managed by using an Azure Load Balancer.
The effective network security configurations for VM2 are shown in the following exhibit.

![[249_c5a95bf5-85b8-4adb-a399-1de6cc87d56f.png]]

You discover that connections to App1 from 131.107.100.50 over TCP port 443 fail.
You verify that the Load Balancer rules are configured correctly.
You need to ensure that connections to App1 can be established successfully from 131.107.100.50 over TCP port 443.
**Solution:** You modify the priority of the Allow_131.107.100.50 inbound security rule.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** NSG rules are evaluated in priority order (lowest number first) and the first match is applied. The Allow_131.107.100.50 rule is already at priority **100** — evaluated *before* the BlockAllOther443 deny rule at priority 200. Since the allow rule already precedes the deny rule, changing its priority cannot alter which rule matches the traffic from 131.107.100.50, and the connection failure must have a different cause (the rule's parameters don't match the traffic as it reaches VM2). The solution does not meet the goal.

- **A. (Yes)** Reordering priorities would only matter if the allow rule were currently being evaluated *after* a higher-priority deny rule — the exhibit shows it is already first (100), so no priority change can make a difference.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q378 - inbound-nat-rules-frontend-ip

You have an Azure subscription that contains the resources shown in the following table.

![[280_5478b625-92c2-447e-9de8-b2a523777144.png]]

| Name | Type |
|---|---|
| LB1 | Load balancer |
| VM1 | Virtual machine |
| VM2 | Virtual machine |

LB1 is configured as shown in the following table.

![[281_aab79435-2fc6-4610-97fd-2a470cf6846c.png]]

| Name | Type | Value |
|---|---|---|
| bepool1 | Backend pool | VM1, VM2 |
| LoadBalancerFrontEnd | Frontend IP configuration | Public IP address |
| hprobe1 | Health probe | Protocol: TCP, Port: 80, Interval: 5 seconds, Unhealthy threshold: 2 |
| rule1 | Load balancing rule | IPv4 · Frontend: LoadBalancerFrontEnd · Port 80 · Backend Port 80 · Backend pool: bepool1 · Health probe: hprobe1 |

You plan to create new inbound NAT rules that meet the following requirements:
- Provide Remote Desktop access to VM1 from the internet by using port 3389.
- Provide Remote Desktop access to VM2 from the internet by using port 3389.
What should you create on LB1 before you can create the new inbound NAT rules?

- **A.** a frontend IP address
- **B.** a load balancing rule
- **C.** a health probe
- **D.** a backend pool

**A.** a frontend IP address

**Why:** Each inbound NAT rule is a unique combination of **frontend IP address + frontend port**. Both new rules must expose port 3389 (frontend port) but forward to different VMs (VM1 and VM2), so they cannot share the same frontend IP — LB1 currently has only one frontend IP configuration (LoadBalancerFrontEnd). You must therefore create an **additional frontend IP address** on LB1 first, then create one NAT rule per frontend IP/port 3389 targeting each VM.

- **B.** A load balancing rule (rule1) already exists, and NAT rules don't depend on a load balancing rule.
- **C.** The health probe (hprobe1) already exists; inbound NAT rules do not use health probes.
- **D.** The backend pool (bepool1) already contains VM1 and VM2, so nothing must be created for it before defining NAT rules.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
- https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal

---

## Q398 - floating-ip-ag-listener

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has a Microsoft SQL Server Always On availability group configured on their Azure virtual machines (VMs).
You need to configure an Azure internal load balancer as a listener for the availability group.
**Solution:** You enable Floating IP.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

**Why:** The SQL Server Always On availability group listener requires the internal load balancer to use **Floating IP (direct server return, DSR)**. With floating IP enabled, the load balancer presents the listener's IP as the destination while responses return directly from the backend SQL VM to the client — preserving the original client MAC/destination semantics that the AG listener depends on. Microsoft's Always On on Azure VMs guidance explicitly instructs enabling floating IP (direct server return) on the load balancing rule that fronts the listener.

- **B. (No)** Incorrect — floating IP is precisely the load balancer setting required to make an internal load balancer function as the availability group listener.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-multivip-overview
- https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-listener-powershell-configure

---

## Q408 - ag-listener-http-probe-1433

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has a Microsoft SQL Server Always On availability group configured on their Azure virtual machines (VMs).
You need to configure an Azure internal load balancer as a listener for the availability group.
**Solution:** You create an HTTP health probe on port 1433.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** For a SQL Server Always On availability group listener on an Azure internal load balancer, the health probe must be a **TCP probe on an unused port — conventionally 59999** — and the load balancing rule for port 1433 must have **floating IP (Direct Server Return) enabled**. An HTTP probe on 1433 fails twice over: SQL Server does not speak HTTP, so an HTTP probe would never return a 200 OK; and port 1433 is the SQL service port used by the load balancing rule, not a dedicated probe port.

- **A. Yes** — an HTTP probe against SQL Server's 1433 port never succeeds (no HTTP endpoint there) and leaves out the required floating IP/DSR configuration on the rule, so the listener would be marked down or traffic would not reach the primary replica.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview
- https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-overview
- https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-manually-configure-prerequisites-tutorial

---

## Q411 - ag-listener-session-persistence

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has a Microsoft SQL Server Always On availability group configured on their Azure virtual machines (VMs).
You need to configure an Azure internal load balancer as a listener for the availability group.
**Solution:** You set Session persistence to Client IP.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** A load balancer used as a SQL Server Always On availability group listener must have the load balancing rule configured with **floating IP (Direct Server Return / DSR) enabled**, plus a TCP health probe on an unused port (typically 59999). Setting *Session persistence (Client IP / source IP affinity)* only pins subsequent connections from a client to the same backend — it does not implement Direct Server Return, which the listener requires so that the SQL client's TCP connection persists with the secondary-address VIP semantics of the AG listener.

- **A. Yes** — source IP affinity is not a substitute for floating IP/DSR; without it the AG listener configuration (frontend IP mapped on top of the replica VMs' NICs) does not function correctly.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview
- https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-overview

---

## Q433 - rdp-direct-nat-rule

You have a public load balancer that balances ports 80 and 443 across three virtual machines named VM1, VM2, and VM3.
You need to direct all the Remote Desktop Protocol (RDP) connections to VM3 only.
What should you configure?

- **A.** an inbound NAT rule
- **B.** a new public load balancer for VM3
- **C.** a frontend IP configuration
- **D.** a load balancing rule

**A.** an inbound NAT rule
**Why:** An **inbound NAT rule** on an Azure Load Balancer forwards traffic arriving on a specific frontend port to a **single, specific backend VM's port** (e.g., frontend port 3389 → VM3's 3389). It is the purpose-built mechanism for publishing RDP/SSH to just one machine behind a load balancer, bypassing the backend pool distribution.

- **B. a new public load balancer for VM3** — overkill; you can add an inbound NAT rule to the existing load balancer without deploying another one.
- **C. a frontend IP configuration** — only defines the IP (and public IP) the load balancer listens on; by itself it forwards nothing.
- **D. a load balancing rule** — distributes traffic across the backend pool (VM1, VM2, VM3); it cannot pin all RDP connections to one VM.

- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
- https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal

---

## Q435 - lb-connection-deny-rule

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an app named App1 that is installed on two Azure virtual machines named VM1 and VM2. Connections to App1 are managed by using an Azure Load Balancer.
The effective network security configurations for VM2 are shown in the following exhibit.

![[298_101f9ec0-1a9f-48ba-ba44-75606aed151b.png]]

Exhibit summary (VM2 → Networking, inbound port rules): priority **100** `Allow_131.107.100.50` (443, TCP, source 131.107.100.50 → destination VirtualNetwork, Allow); priority **200** `BlockAllOther443` (443, Any → Any, Deny); defaults 65000–65500.

You discover that connections to App1 from 131.107.100.50 over TCP port 443 fail.
You verify that the Load Balancer rules are configured correctly.
You need to ensure that connections to App1 can be established successfully from 131.107.100.50 over TCP port 443.
**Solution:** You create an inbound security rule that denies all traffic from the 131.107.100.50 source and has a priority of 64999.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Connectivity fails, so the fix must **allow** traffic — adding another **deny** rule (priority 64999) only blocks more traffic and can never restore connectivity. A deny rule with a high priority number is also evaluated last, after the rules that already govern this flow; to meet the goal you need an inbound **allow** rule for source 131.107.100.50, TCP 443, with a priority number low enough to be evaluated before any deny rule that blocks the traffic.

- **A. Yes** — a deny rule cannot enable connections; it worsens or leaves the situation unchanged, so the goal (successful connections) is not met.

- https://learn.microsoft.com/en-us/azure/virtual-network/security-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-traffic-filter-problem

---

## Q438 - basic-standard-lb-backends

You have an Azure subscription that contains the public load balancers shown in the following table.

| Name | SKU |
|---|---|
| LB1 | Basic |
| LB2 | Standard |

![[300_b527c37c-3386-401a-a71f-f75ee530522c.png]]

You plan to create six virtual machines and to load balance requests to the virtual machines. Each load balancer will load balance three virtual machines.
You need to create the virtual machines for the planned solution.
How should you create the virtual machines? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[497_41d7de22-860c-4357-8ba0-3c522ef82fc4.png]]

**LB1: be created in the same availability set or virtual machine scale set  |  LB2: be connected to the same virtual network**
**Why:**
- **LB1 (Basic SKU):** the Basic load balancer is restrictive — its backend pool is limited to virtual machines in a **single availability set, a single virtual machine scale set, or a single VM**. The three VMs behind LB1 must therefore be created in one availability set or one scale set.
- **LB2 (Standard SKU):** the Standard load balancer supports backends spanning **any VMs in a single virtual network** — including blends of scale sets, availability sets, and standalone VMs — so its three VMs just need to be in the same VNet.

- **"Same resource group"** — resource-group membership is irrelevant to both SKUs' backend constraints.
- **"Run the same operating system"** — the load balancer distributes network traffic regardless of OS.
- **"Same virtual network" for LB1** — Basic requires the availability-set/VMSS grouping, which is stricter than (and not satisfied by) VNet membership alone.
- **"Same availability set or VM scale set" for LB2** — Standard does not require this; it deliberately removes that restriction.

- https://learn.microsoft.com/en-us/azure/load-balancer/skus
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

---

## Q472 - standard-lb-public-ips

You have an Azure subscription that uses the public IP addresses shown in the following table:

| Name | IP version | SKU | IP address assignment | Availability zone |
|------|-----------|-----|-----------------------|-------------------|
| IP1 | IPv6 | Basic | Static | Not applicable |
| IP2 | IPv6 | Basic | Dynamic | Not applicable |
| IP3 | IPv6 | Standard | Static | Zone-redundant |

![[314_8aa02bd0-30f0-4853-944b-69e310abf8ba.png]]

You need to create a public Azure Standard Load Balancer.
Which public IP addresses can you use?

- **A.** IP1, IP2, and IP3
- **B.** IP2 only
- **C.** IP3 only
- **D.** IP1 and IP3 only

**C.** IP3 only
**Why:** A **Standard Load Balancer must use Standard SKU public IP addresses** — Basic and Standard SKUs cannot be mixed. IP1 and IP2 are **Basic** SKU, so they cannot be attached to the Standard LB. IP3 (Standard, Static, zone-redundant, IPv6) is the only compatible address, and Standard LBs fully support IPv6 frontends with dual-stack configurations.

- **A.** IP1/IP2 are Basic SKU — incompatible with Standard Load Balancer.
- **B.** IP2 is Basic and Dynamic; Basic IPs also can't pair with a Standard LB (and Basic IPv6 doesn't support dynamic assignment... regardless, the SKU mismatch alone excludes it).
- **D.** IP1 is Basic SKU, so even though it is static, it cannot be used.

- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [IPv6 for Azure Virtual Network (dual stack with Standard LB)](https://learn.microsoft.com/en-us/azure/virtual-network/ipv6-overview)

---

## Q476 - user-access-admin-lb

You have an Azure Load Balancer named LB1.
You assign a user named User1 the roles shown in the following exhibit — "User1 assignments – LB1":

| Role | Scope |
|------|-------|
| User Access Administrator | This resource (LB1) |
| Virtual Machine Contributor | Resource group (inherited) |

![[530_9d372b5b-bed1-4577-acb4-e9e464324b9a.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[520_d9b2fffe-3905-43ed-8267-d3c126d83f5b.png]]

The answer area contains two drop-downs (the exhibit's regions mark the option rows under each drop-down):

**Box 1 — "User1 can [answer choice] LB1."**

| # | Option | Correct? |
|---|--------|----------|
| 1 | delete | |
| 2 | create a NAT rule for | |
| 3 | **assign access to other users for** | ✅ |

**Box 2 — "User1 can [answer choice] the resource group."**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **delete a virtual machine from** | ✅ |
| 2 | modify the load balancing rules in | |
| 3 | deploy an Azure Kubernetes Service (AKS) cluster to | |

**Box 1: assign access to other users for LB1. Box 2: delete a virtual machine from the resource group.**
**Why:**
- **Box 1: assign access to other users for** — The **User Access Administrator** role at the LB1 scope grants `Microsoft.Authorization/*/Delete` and `Microsoft.Authorization/*/Write` *at that scope*, i.e., managing role assignments for LB1. The Virtual Machine Contributor role does not apply to load balancer resources, and User Access Administrator grants no ability to delete the LB or create NAT rules.
- **Box 2: delete a virtual machine from** — The **Virtual Machine Contributor** role at the resource group scope includes `Microsoft.Compute/virtualMachines/*` (create, delete, attach disks, start/stop VMs). It excludes modifying load balancing rules (that's Network Contributor territory) and deploying AKS clusters (`Microsoft.ContainerService/managedClusters/*` is not in the role).

- **Box 1: delete** — User Access Administrator cannot delete resources; Virtual Machine Contributor doesn't cover load balancers.
- **Box 1: create a NAT rule for** — NAT rules are load balancer configuration, outside both assigned roles.
- **Box 2: modify the load balancing rules in** — needs Network Contributor (Microsoft.Network/loadBalancers/*), which Virtual Machine Contributor does not include.
- **Box 2: deploy an Azure Kubernetes Service (AKS) cluster to** — needs Microsoft.ContainerService write permissions; Virtual Machine Contributor lacks them.

- [Azure built-in roles — User Access Administrator, Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Azure RBAC and Azure AD directory admin roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)

---

## Q477 - lb-load-balancing-rule

You have an Azure subscription that contains two virtual machines named VM1 and VM2.
You create an Azure load balancer.
You plan to create a load balancing rule that will load balance HTTPS traffic between VM1 and VM2.
Which two additional load balancer resources should you create before you can create the load balancing rule? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** a frontend IP address
- **B.** an inbound NAT rule
- **C.** a virtual network
- **D.** a backend pool
- **E.** a health probe

**D and E.**
**Why:** A load balancing rule binds a **frontend IP configuration** to a **backend pool** using a **health probe**. The frontend IP is already created as part of the load balancer itself, so the two *additional* resources you need are the **backend pool** (the VMs/NICs that receive the HTTPS traffic) and the **health probe** (required to identify healthy backend instances for the rule).

- **A.** The frontend IP configuration is created together with the load balancer — it is not an *additional* resource here.
- **B.** Inbound NAT rules forward specific ports to individual VMs (per-VM DNAT) and are not part of a load balancing rule.
- **C.** A virtual network is not required to create the rule (a public LB frontend is public-facing; internal LBs reference an already-existing subnet).

- [Azure Load Balancer overview — rules, backend pool, probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)
- [Load balancer health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)

---

## Q490 - network-contributor-load-balancers

You have an Azure subscription named Subscription1 that contains a resource group named RG1.

In RG1, you create an internal load balancer named LB1 and a public load balancer named LB2.

You need to ensure that an administrator named Admin1 can manage LB1 and LB2. The solution must follow the principle of least privilege.

Which role should you assign to Admin1 for each task? To answer, select the appropriate options in the answer area.

![[318_1db636db-8b0e-43c4-8b0c-fe47274d168a.png]]

Two drop-down menus (answer area):

**To add a backend pool to LB1:**
- Contributor on LB1
- Network Contributor on LB1 ✅
- Network Contributor on RG1
- Owner on LB1

**To add a health probe to LB2:**
- Contributor on LB2
- Network Contributor on LB2 ✅
- Network Contributor on RG1
- Owner on LB2

**Box 1: Network Contributor on LB1 — Box 2: Network Contributor on LB2.**

**Why:** The **Network Contributor** role lets you manage network resources — including load balancers, their backend pools, health probes, and frontend configurations — but not grant access to them, which is exactly the "manage but not administer access" requirement. Scoping the assignment to the individual load balancer (rather than RG1) honors least privilege: Admin1 can change only LB1's backend pool and LB2's health probes, not other network resources in the resource group.

- **Contributor on LB1 / LB2:** grants full management of *all* resource types at that scope — more permissions than needed; Network Contributor covers every load balancer management action.
- **Network Contributor on RG1:** would also let Admin1 manage every other network resource in RG1 (NICs, NSGs, VNets, public IPs) — broader than the task requires.
- **Owner on LB1 / LB2:** includes permission to assign roles to others (Microsoft.Authorization/*), which "manage the load balancer" does not require.

- [Azure built-in roles — Network Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/networking#network-contributor)
- [Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)

---

## Q536 - lb-backend-pool-first

You need to add VM1 and VM2 to the backend pool of LB1.

What should you do first?

*(Scenario: VM1 and VM2 are currently not in the same availability set — one is standalone / they sit in different availability sets.)*

- **A.** Connect VM2 to VNET1/Subnet1.
- **B.** Redeploy VM1 and VM2 to the same availability zone.
- **C.** Redeploy VM1 and VM2 to the same availability set.
- **D.** Create a new NSG and associate the NSG to VNET1/Subnet1.

**C.** Redeploy VM1 and VM2 to the same availability set.

**Why:** A Basic Load Balancer backend pool cannot mix **standalone VMs with VMs that belong to an availability set** — backend instances must be all standalone or all members of a single availability set (scale sets satisfy the rule too). Because VM1 and VM2 are currently in that invalid mixed state, redeploying them into the **same availability set** is the first required fix before they can be added to LB1's backend pool. Membership in the same VNet/subnet alone does not resolve the availability constraint.

- **A.** Connecting VM2 to VNET1/Subnet1 addresses network reachability, not the availability-set mixing rule that blocks the backend-pool membership.
- **B.** Same availability zone is not the constraint for load-balanced backends — availability sets (or scale sets), not zones, are the supported grouping here.
- **D.** A new NSG on the subnet does not affect backend-pool eligibility; NSGs filter traffic after membership is possible.

- [Azure Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)
- [Backend pool management](https://learn.microsoft.com/en-us/azure/load-balancer/backend-pool-management)

---
