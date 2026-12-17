---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "NSGs and security rules"
questions: 20
entries: 20
qnums: [351, 352, 385, 388, 432, 439, 451, 468, 517, 533, 540, 553, 566, 576, 578, 591, 598, 601, 602, 603]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# NSGs and security rules (2 of 2)

**20 questions** · Dump Q351–Q603 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q603

---

## Q351 - network-watcher-ipflow-connection

You plan to use Azure Network Watcher to perform the following tasks:
- **Task1:** Identify a security rule that prevents a network packet from reaching an Azure virtual machine.
- **Task2:** Validate outbound connectivity from an Azure virtual machine to an external host.

Which feature should you use for each task? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[271_e24de7b7-a3bb-4b99-bcb6-da7141e040a6.png]]
*(Answer area exhibit — two dropdowns)*

**Task1:**
| Choices | Correct |
|---|---|
| **IP flow verify** | ✅ |
| Next hop | |
| Packet capture | |
| Security group view | |
| Traffic Analytics | |

**Task2:**
| Choices | Correct |
|---|---|
| **Connection troubleshoot** | ✅ |
| IP flow verify | |
| Next hop | |
| NSG flow logs | |
| Traffic Analytics | |

**Task1 = IP flow verify. Task2 = Connection troubleshoot.**
**Why:**
- **Task1:** **IP flow verify** tests a flow (source/destination IP, port, protocol, direction) through the NSGs on the VM's NIC and subnet and returns whether the packet is allowed or **denied — and by which security rule**. This directly identifies the rule preventing the packet from reaching the VM.
- **Task2:** **Connection troubleshoot** tests an on-demand connection between a VM and another VM, an FQDN, a URI, or an IPv4 address — validating outbound connectivity to an external host at a point in time and reporting the failure cause.

- [Network Watcher monitoring overview (IP flow verify, connection troubleshoot)](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview)
- [Troubleshoot connectivity problems with Azure Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview)

---

## Q352 - rule5-allow-priority-401

You have an Azure virtual machine named VM1.
The network interface for VM1 is configured as shown in the exhibit. *(Click the Exhibit tab.)*
*(Exhibit — NIC security rules: custom rules include an allow rule (Rule1) for another port, and rules blocking TCP 443: a deny rule (Rule4) at priority 500 and **Rule5** (priority 2000) blocking TCP 443; default DenyAllInBound applies last — not included in this export)*
You deploy a web server on VM1, and then create a secure website that is accessible by using the HTTPS protocol. VM1 is used as a web server only.
You need to ensure that users can connect to the website from the Internet.
What should you do?

- **A.** Modify the protocol of Rule4
- **B.** Delete Rule1
- **C.** For Rule5, change the Action to Allow and change the priority to 401
- **D.** Create a new inbound rule that allows TCP protocol 443 and configure the rule to have a priority of 501.

**C.** For Rule5, change the Action to Allow and change the priority to 401
**Why:** NSG rules are evaluated in **priority order** (lowest number first), and processing stops at the first match. The exhibit shows a deny rule at priority **500** that blocks inbound TCP 443 before any later rule can allow it, and Rule5 itself (priority 2000) blocks 443. Changing Rule5 to an **Allow** for TCP 443 with priority **401** places it *before* the priority-500 deny, so HTTPS from the Internet is allowed at 401 and the goal is met while VM1 remains blocked for everything else (it is a web server only).

- **A.** Changing Rule4's *protocol* doesn't change its Deny action — the block remains.
- **B.** Rule1 allows unrelated traffic (not TCP 443); deleting it neither allows HTTPS nor removes the blocking deny.
- **D.** A new allow rule at priority **501** is evaluated **after** the priority-500 deny rule, so the HTTPS traffic is still denied — 501 must be lower than 500 to work.

- [Network security groups — how rules are processed (priority order)](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Filter network traffic with a network security group](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-filter-network-traffic)

---

## Q385 - one-nsg-for-five-vms

Your company has an Azure subscription.
You need to deploy five virtual machines (VMs) to your company's virtual network subnet.
The VMs will each have both a public and private IP address. Inbound and outbound security rules for all of these virtual machines must be identical.
Which of the following is the least amount of security groups needed for this configuration?

- **A.** 4
- **B.** 3
- **C.** 2
- **D.** 1

**D.** 1

**Why:** An NSG can be associated to a **subnet** or to an individual network interface, and a single NSG contains **both** its inbound and outbound security rules. Applying one NSG to the shared subnet enforces identical inbound and outbound rules on all five VMs simultaneously — so the minimum is **1** network security group. (Each VM still has its own NIC with a public and private IP configuration; the NSG at subnet level covers them all.)

- **A. (4) / B. (3)** Arbitrary over-provisioning; there is no requirement that forces per-VM NSGs.
- **C. (2)** A split into "inbound NSG" and "outbound NSG" is a misconception — one NSG defines both inbound and outbound rule sets, so two are never required.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview

---

## Q388 - one-nic-per-vm

Your company has an Azure Active Directory (Azure AD) subscription.
You need to deploy five virtual machines (VMs) to your company's virtual network subnet.
The VMs will each have both a public and private IP address. Inbound and outbound security rules for all of these virtual machines must be identical.
Which of the following is the least amount of network interfaces needed for this configuration?

- **A.** 5
- **B.** 10
- **C.** 20
- **D.** 40

**A.** 5

**Why:** Every VM needs at least one network interface, and a single NIC can carry **multiple IP configurations** — including a private IP address and an associated public IP address. So one NIC per VM is sufficient: **5 NICs** in total. The identical NSG rules requirement is met separately by applying one NSG to the subnet (see the companion question), and does not force additional NICs.

- **B. (10)** Would imply one NIC for the private IP and one for the public IP per VM — unnecessary, since one NIC holds both IP configurations.
- **C. (20) / D. (40)** Purely arbitrary multiples with no supporting requirement; a NIC supports several IP configurations, not one per interface.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview

---

## Q432 - nsg-rule-ping-least-privilege

You have a network security group (NSG) named NSG1 that has the rules defined in the exhibit. (Click the Exhibit tab.)

![[297_b01d4003-1b33-4175-9857-afed0a35fddc.png]]

Exhibit summary: NSG1 has **ALLOW_HTTPS** (TCP, destination port 443, Allow, priority **100**, Inbound) and **DENY_PING** (ICMP, source address prefix `{VirtualNetwork}`, Deny, priority **111**, Outbound).

NSG1 is associated to a subnet named Subnet1. Subnet1 contains the virtual machines shown in the following table.

| Name | IP address |
|---|---|
| VM1 | 10.1.0.10 |
| VM2 | 10.1.0.11 |

![[511_a8adffb2-c274-46cd-8c1b-cb316bc72e4f.png]]

You need to add a rule to NSG1 to ensure that VM1 can ping VM2. The solution must use the principle of least privilege.
How should you configure the rule? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[496_282a0957-3bc9-4772-a4b1-97a5ba4b62a1.png]]

**Direction: Outbound  |  Source: 10.1.0.10  |  Destination: 10.1.0.11  |  Priority: 110**
**Why:** An ICMP ping from VM1 to VM2 begins with an **outbound** echo *request* from VM1. NSG1 already contains **DENY_PING** (outbound ICMP, priority 111) that blocks it, so the new rule must be an **outbound allow** rule — protocol ICMP — scoped to exactly VM1 (source **10.1.0.10**) → VM2 (destination **10.1.0.11**) for least privilege, and with **priority 110**, a lower number than 111 so it is evaluated first and takes precedence over DENY_PING.

- **Direction: Inbound** — the ping request leaves VM1 (outbound); an inbound rule on the subnet wouldn't authorize the request from VM1.
- **Source: 10.1.0.11** — that's VM2, the receiver, not the sender. **10.1.0.0/28** and "Any" are broader than least privilege.
- **Destination: 10.1.0.10** — that's the source machine; the echo request targets 10.1.0.11 (VM2).
- **Priority: 111** — ties with DENY_PING (duplicate priorities are rejected/ambiguous); **112** is evaluated *after* the existing deny, so the allow never takes effect.

- https://learn.microsoft.com/en-us/azure/virtual-network/security-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-traffic-filter-problem

---

## Q439 - effective-rules-web-dns

You have an Azure subscription named Subscription1. Subscription1 contains a virtual machine named VM1.
You install and configure a web server and a DNS server on VM1.
VM1 has the effective network security rules shown in the following exhibit:

![[301_aa88167b-0e9c-4a1a-87c7-a9322203f0d1.png]]

Exhibit summary (NIC vm1441, VM1-nsg attached to the NIC; inbound port rules):

| Priority | Name | Port | Protocol | Source | Destination | Action |
|---|---|---|---|---|---|---|
| 100 | Rule2 | 50-60 | Any | Any | Any | Deny |
| 300 | RDP | 3389 | TCP | Any | Any | Allow |
| 400 | Rule1 | 50-500 | Any | Any | Any | Allow |
| 65000 | AllowVnetInBound | Any | Any | VirtualNetwork | VirtualNetwork | Allow |
| 65001 | AllowAzureLoadBalancerInBound | Any | Any | AzureLoadBalancer | Any | Allow |
| 65500 | DenyAllInBound | Any | Any | Any | Any | Deny |

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[498_7c905559-2a43-4266-a5ce-4b01675fb364.png]]

**Box 1: can connect to only the web server on VM1  |  Box 2: can connect to the web server and the DNS server on VM1**
**Why:** NSG rules are processed in priority order (lowest number first), and processing stops at the first match. The web server listens on **port 80**, the DNS server on **port 53**.
- **Box 1:** For the web server (80): Rule2 (100, deny ports 50–60) doesn't match; Rule1 (400, allow ports 50–500) matches → **allowed**. For DNS (53): Rule2 (100, deny ports 50–60) matches first → **denied**. So internet users reach only the web server.
- **Box 2:** If Rule2 is deleted, port 53 falls through to Rule1 (400, allow 50–500) → the DNS server becomes reachable too, alongside the web server.

- **"Only the DNS server"** — port 53 is blocked by Rule2 in Box 1; both servers are reachable in Box 2.
- **"Web server and DNS server"** (Box 1) — ignores Rule2's deny of port 53.
- **"Cannot connect to either"** — Rule1's allow for 50–500 admits both once Rule2 is gone.

- https://learn.microsoft.com/en-us/azure/virtual-network/security-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-traffic-filter-problem

---

## Q451 - file-share-port-445

You create an Azure Storage account named contosostorage.
You plan to create a file share named data.
Users need to map a drive to the data file share from home computers that run Windows 10.
Which outbound port should you open between the home computers and the data file share?

- **A.** 80
- **B.** 443
- **C.** 445
- **D.** 3389

**C.** 445
**Why:** Mapping a drive to an Azure file share uses the **SMB protocol over TCP port 445**. Because many ISPs and corporate firewalls block outbound 445, users on home networks must ensure the port is open to connect to `\\contosostorage.file.core.windows.net\data`; where 445 is blocked, connection must go through a VPN/ExpressRoute tunnel. SMB 3.x in Azure Files encrypts traffic in transit.

- **A.** Port 80 is HTTP — not used for SMB drive mapping.
- **B.** Port 443 is HTTPS — not used by this Windows SMB drive-mapping scenario. Azure Files **SMB over QUIC** can use 443 on supported premium shares/clients, but that is a different configuration.
- **D.** Port 3389 is RDP for remote desktop, not file share access.

- [Azure Files FAQ — connecting over SMB (port 445)](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-faq)
- [Planning for an Azure Files deployment](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-planning)

---

## Q468 - nsg-flow-logs-prerequisites

You have an Azure subscription named Subscription1 that has the following providers registered:
Authorization, Automation, Resources, Compute, KeyVault, Network, Storage, Billing, Web

Subscription1 contains an Azure virtual machine named VM1 that has the following configurations:
- Private IP address: 10.0.0.4 (dynamic)
- Network security group (NSG): NSG1
- Public IP address: None
- Availability set: AVSet
- Subnet: 10.0.0.0/24
- Managed disks: No
- Location: East US

You need to record all the successful and failed connection attempts to VM1.
Which three actions should you perform? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** Enable Azure Network Watcher in the East US Azure region.
- **B.** Add an Azure Network Watcher connection monitor.
- **C.** Register the MicrosoftLogAnalytics provider.
- **D.** Create an Azure Storage account.
- **E.** Register the Microsoft.Insights resource provider.
- **F.** Enable Azure Network Watcher flow logs.

**D, E, and F.**
**Why:** Recording all successful/failed connection attempts to VM1 means enabling **NSG flow logs** on NSG1 (F). Flow logs require a destination — a **storage account** (D) in the same region — and the **Microsoft.Insights** resource provider must be registered in the subscription (E) as a documented prerequisite. Network Watcher is already enabled automatically in East US because a virtual network exists there, so no separate enablement (A) is needed; Microsoft.Network is already registered.

- **A.** Network Watcher is auto-enabled in regions where you create resources (VNet exists in East US), so this step is unnecessary.
- **B.** Connection Monitor performs on-demand connectivity checks from a source to a destination — it does not produce a log of all connection attempts.
- **C.** There is no provider named "MicrosoftLogAnalytics"; the workspace provider is Microsoft.OperationalInsights, and flow logs require Microsoft.Insights (already covered by E).

- [NSG flow logs overview](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-overview)
- [Create a Network Watcher instance](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-create)
- [Traffic Analytics / flow logs prerequisites](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics)

---

## Q517 - nsg-service-tag-azureportal

You have a subnet named Subnet1 that contains Azure virtual machines. A network security group (NSG) named NSG1 is associated to Subnet1. NSG1 only contains the default rules.

You need to create a rule in NSG1 to prevent the hosts on Subnet1 from connecting to the Azure portal. The hosts must be able to connect to other internet hosts.

To what should you set **Destination** in the rule?

- **A.** Application security group
- **B.** IP Addresses
- **C.** Service Tag ✅
- **D.** Any

**C.** Service Tag

**Why:** The Azure portal's public endpoints are represented by the dedicated **AzurePortal service tag**. Creating an outbound **deny** rule with Destination = Service Tag **AzurePortal** blocks traffic to the portal's address ranges without touching anything else — hosts on Subnet1 still reach the rest of the internet. Service tags automatically track Azure's published IP changes, so the rule stays correct without maintenance.

- **A.** Application security groups only group the NSG-attached VM NICs in your own virtual network — they can't reference Azure's portal endpoints.
- **B.** IP Addresses would require enumerating the portal's IP ranges manually, and those ranges change; brittle and high-maintenance.
- **D.** Destination = Any in a deny rule would block ALL outbound internet access, violating the requirement that other internet hosts stay reachable.

- [Virtual network service tags](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Tutorial: Filter network traffic with an NSG](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-filter-network-traffic)

---

## Q533 - nsg1-nsg2-connectivity

You implement the planned changes for NSG1 and NSG2.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Row 1: Yes. Row 2: Yes. Row 3: No.**

**Why:**
- **Box 1: Yes** — VM1 carries no outbound restriction, and VM2 carries no inbound restriction, so an RDP session initiated **from** VM1 to VM2 (TCP 3389) passes both NSG evaluations. NSG rules are evaluated per direction on each interface/subnet they're associated with.
- **Box 2: Yes** — the planned rule set permits ping (ICMP) from VM2's subnet toward VM3; with the VNets connected (peered) over the Microsoft backbone and no matching deny, the ping succeeds.
- **Box 3: No** — VM2 has an **outbound** security rule that blocks RDP (TCP 3389). Because the connection is initiated from VM2, the outbound rule is evaluated first and the session is denied — even though VM3 accepts inbound.

- [How network security groups filter network traffic](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
- [Network security groups (NSGs) overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

## Q540 - nsg1-rule-statements

You have an Azure subscription that contains the resources shown in the following table.

NSG1 is configured as shown in the following exhibit.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Row 1: Yes. Row 2: Yes. Row 3: No.**

**Why:**
- **Box 1: Yes** — outbound from vm1, rule 145 `Storage_Access` (443/TCP, VirtualNetwork → Storage, Allow) matches traffic to storage1 before `Block_Internet` (150) or any deny can apply, so HTTPS access to the storage account succeeds.
- **Box 2: Yes** — the inbound deny rule 110 (`HTTPS_VM1_Deny`) matches only source **Internet**; vm2's source IP (10.4.0.16) is VirtualNetwork, so traffic falls through to the default `AllowVnetInBound` (65000) — VM2 → VM1 over HTTPS is allowed.
- **Box 3: No** — the exhibit shows NSG1 associated with **1 subnet** (subnet1) and 0 network interfaces. Subnet2's VMs are unaffected, so NSG1's rules do not apply to "any virtual machine on VNET1".

- [How network security groups filter network traffic](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
- [Network security groups (NSGs) overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

## Q553 - outbound-rule-destination

You have an Azure subscription that contains 10 virtual machines, a key vault named Vault1, and a network security group (NSG) named NSG1. All the resources are deployed to the East US Azure region.

The virtual machines are protected by using NSG1. NSG1 is configured to block all outbound traffic to the internet.

You need to ensure that the virtual machines can access Vault1. The solution must use the principle of least privilege and minimize administrative effort.

What should you configure as the destination of the outbound security rule for NSG1?

- **A.** an application security group
- **B.** a service tag
- **C.** an IP address range

**B.** a service tag

**Why:** Service tags represent groups of IP prefixes Microsoft manages and updates automatically. Configuring the outbound rule destination as the **AzureKeyVault** service tag allows the VMs to reach Vault1's public endpoint (and nothing else), with zero ongoing IP maintenance — least privilege and minimal administrative effort. As Key Vault addresses change, Microsoft keeps the tag current.

- **A.** An application security group groups *sources* (VM NICs) for inbound/outbound rules — it is not a destination that represents the Key Vault service.
- **C.** A static IP address range of Key Vault endpoints breaks as the service's IPs change (administrative effort) and is broader than needed (least-privilege violation).

- [Virtual network service tags](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- [Azure Key Vault networking](https://learn.microsoft.com/en-us/azure/key-vault/general/network-security)

---

## Q566 - bastion-inbound-port-nsg

You have an Azure subscription that contains 20 virtual machines, a network security group (NSG) named NSG1, and two virtual networks named VNET1 and VNET2 that are peered.
You plan to deploy an Azure Bastion Basic SKU host named Bastion1 to VNET1.
You need to configure NSG1 to allow inbound access to the virtual machines via Bastion1.
Which port should you configure for the inbound security rule?

- **A.** 22
- **B.** 443
- **C.** 389
- **D.** 8080

**B. 443**
**Why:** Azure Bastion is deployed into an **AzureBastionSubnet** in VNET1, and that subnet's NSG must allow **inbound HTTPS on TCP 443** from the internet/public — this is the entry point through which users reach the VMs via Bastion. Bastion itself then connects onward to the VMs over 3389/22 as egress, so you never open 3389/22 as *inbound* rules for this purpose. Per the Bastion NSG requirements, inbound 443 is the port that enables connectivity through the host.

- **A. 22** — SSH is the Bastion→Linux-VM *egress* port from the AzureBastionSubnet; it is not the inbound port Bastion requires.
- **C. 389** — LDAP directory traffic; not used by Azure Bastion.
- **D. 8080** — not part of the Bastion connectivity model for inbound access (443 is the required HTTPS port).

- https://learn.microsoft.com/en-us/azure/bastion/bastion-nsg-faq
- https://learn.microsoft.com/en-us/azure/bastion/bastion-overview

---

## Q576 - nsg-flow-logs-first

You have an Azure subscription that contains 10 network security groups (NSGs), 10 virtual machines, and a Log Analytics workspace named Workspace1.
Each NSG is connected to a virtual machine.
You need to configure an Azure Monitor Network Insights alert that will be triggered when suspicious network traffic is detected.
What should you do first?

- **A.** Deploy Connection Monitor.
- **B.** Configure data collection endpoints.
- **C.** Configure a private link.
- **D.** Configure NSG flow logs.

**D. Configure NSG flow logs.**
**Why:** "Suspicious network traffic" detection in Azure relies on **Traffic Analytics**, which is built on **NSG flow logs**: the NSGs must first produce flow logs, which are then sent to the Log Analytics workspace (Workspace1) and analyzed to flag suspicious traffic patterns (malicious IPs, unusual ports/flows). Without flow logs there is no traffic data to alert on, so enabling them is the first step.

- **A. Connection Monitor** — actively probes connectivity/latency between endpoints; it doesn't record which traffic flows exist or detect suspicious traffic.
- **B. Data collection endpoints** — ingestion endpoints for Azure Monitor agents collecting logs/metrics from VMs; not the source of network-flow evidence for traffic analysis.
- **C. Private link** — secures connectivity to Azure PaaS privately; unrelated to network-traffic analytics.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-nsg-flow-logging-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics
- https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-overview

---

## Q578 - nsg-deny-3389-vm1

You have two Azure virtual machines named VM1 and VM2 that run Windows Server. The virtual machines are in a subnet named Subnet1.
Subnet1 is in a virtual network named VNet1.
You need to prevent VM1 from accessing VM2 on port 3389.
What should you do?

- **A.** Create a network security group (NSG) that has an outbound security rule to deny destination port 3389 and apply the NSG to the network interface of VM1.
- **B.** Configure Azure Bastion in VNet1.
- **C.** Create a network security group (NSG) that has an outbound security rule to deny source port 3389 and apply the NSG to Subnet1.
- **D.** Create a network security group (NSG) that has an inbound security rule to deny source port 3389 and apply the NSG to Subnet1.

**A.**
**Why:** Traffic from VM1 to VM2 on RDP (3389) originates at VM1's NIC. The correct filter is an **outbound rule on VM1's NIC** that denies traffic where the **destination port is 3389** — it stops VM1 from *initiating* connections to any RDP listener, including VM2's, without affecting VM2's own RDP access from other sources.

- **B.** Azure Bastion is a secure browser-based RDP/SSH entry point; it doesn't block VM1→VM2 traffic.
- **C.** Denying **source** port 3389 blocks only connections where the *client* uses 3389 as its ephemeral source port — RDP clients use random high ports, so this rule has no effect (and a subnet-level rule also affects VM2).
- **D.** An **inbound** rule on Subnet1 filters traffic arriving at VM2 from outside sources; VM1→VM2 traffic within the same subnet is not evaluated as inbound from another subnet — and a source-port-based inbound deny wouldn't stop destination-port-3389 sessions.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

---

## Q591 - diagnose-port-33000-connection

You deploy Azure virtual machines to three Azure regions.
Each region contains a virtual network. Each virtual network contains multiple subnets peered in a full mesh topology.
Each subnet contains a network security group (NSG) that has defined rules.
A user reports that he cannot use port 33000 to connect from a virtual machine in one region to a virtual machine in another region.
Which two options can you use to diagnose the issue? Each correct answer presents a complete solution.
NOTE: Each correct selection is worth one point.

- **A.** Azure Virtual Network Manager
- **B.** IP flow verify
- **C.** Azure Monitor Network Insights
- **D.** Connection troubleshoot
- **E.** elective security rules *(OCR: **effective security rules**)*

**B, D.**
**Why:**
- **B. IP flow verify** — Network Watcher tests whether a packet from a specific VM (source, direction, protocol, local/remote IP and port 33000) is **allowed or denied**, and names the **security rule and NSG** that blocks it — a complete, per-flow verdict.
- **D. Connection troubleshoot** — Network Watcher runs a live end-to-end connectivity check from the source VM to the destination VM:port and reports the cause of failure (including NSG denial and missing route) — also a complete solution on its own.

- **A. Azure Virtual Network Manager** — deploys and manages connectivity/security *configurations* (hub-and-spoke, admin rules); it's a management plane, not a diagnostic tool.
- **C. Azure Monitor Network Insights** — presents metrics/topology dashboards; it doesn't test or evaluate a specific port-33000 flow.
- **E. Effective security rules** — lists the aggregated rules applied to a NIC, but you must manually interpret them against the flow (and it ignores routing), so it is not a complete diagnostic by itself.

- https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-traffic-filtering-problem
- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview

---

## Q598 - alert-action-group-function

You have an Azure subscription that contains a virtual machine named VM1 and an Azure function named App1.
You need to create an alert rule that will run App1 if VM1 stops.
What should you create for the alert rule?

- **A.** an application security group
- **B.** a security group that has dynamic device membership
- **C.** an action group
- **D.** an application group

**C. an action group**
**Why:** An Azure Monitor **alert rule** detects the condition (VM1 stopped — e.g., the platform metric `VM availability`/heartbeats), and its **action group** defines what happens when it fires. Action groups support an **Azure Function action** that invokes App1 via its HTTP endpoint — so the alert triggers the function automatically.

- **A.** An application security group groups VM NICs for NSG rules — nothing to do with alerts or functions.
- **B.** Dynamic-membership security groups are Entra ID objects for assigning access — not alert components.
- **D.** An application group belongs to Azure Virtual Desktop (host pools); unrelated to Azure Monitor alerts.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview

---

## Q601 - upgrade-bastion-standard-host-scaling

You have an Azure subscription that contains 10 virtual machines and the resources shown in the following table.

![[381_1a907ff4-cd69-4042-a4da-d4c2ce2a9258.png]]

| Name | Type | Description |
|---|---|---|
| VNET1 | Virtual network | *none* |
| Bastion1 | Basic SKU Azure Bastion host | Subnet size /26 |

You need to ensure that Bastion1 can support 100 concurrent SSH users. The solution must minimize administrative effort.

What should you do first?

- **A.** Resize the subnet of Bastion1
- **B.** Configure host scaling.
- **C.** Create a network security group (NSG)
- **D.** Upgrade Bastion1 to the Standard SKU

**D.** Upgrade Bastion1 to the Standard SKU
**Why:** The Basic SKU is a fixed-capacity deployment (2 instances, no scaling) with a maximum of 40 RDP / 80 SSH concurrent sessions — it cannot support 100 concurrent SSH users. **Host scaling** (2–50 instances, up to 2,000 concurrent SSH sessions at max scale) is only available on the **Standard SKU or higher**, so the SKU upgrade must be the first step. Upgrading is a single portal operation, which minimizes administrative effort. The existing /26 AzureBastionSubnet already satisfies the subnet requirement (/26 or larger), so nothing else blocks enabling host scaling afterward.

- **A.** Resizing the subnet adds no bastion capacity; a /26 already meets the AzureBastionSubnet requirement for host scaling.
- **B.** Host scaling cannot be configured on the Basic SKU — it requires Standard or higher, so this fails until the SKU is upgraded first.
- **C.** An NSG only filters network traffic; it has no effect on Bastion's concurrent connection capacity.

- https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison
- https://learn.microsoft.com/en-us/azure/bastion/configure-host-scaling
- https://learn.microsoft.com/en-us/azure/bastion/upgrade-sku

---

## Q602 - activity-log-alert-resource-lock

You have an Azure subscription.
You need to receive an email alert when a resource lock is removed from any resource in the subscription.
What should you use to create an activity log alert in Azure Monitor?

- **A.** a resource, a condition, and an action group
- **B.** a resource, a condition, and a Microsoft 365 group
- **C.** a Log Analytics workspace, a resource, and an action group
- **D.** a data collection endpoint, an application security group, and a resource group

**A.** a resource, a condition, and an action group
**Why:** An activity log alert rule consists of a **scope** (the resource, resource group, or subscription whose activity log is monitored — set it to the subscription so lock removals on *any* resource are captured), a **condition** (the activity log event to match, e.g. the administrative operation `Microsoft.Authorization/locks/delete`), and an **action group**, which sends the email notification. Activity log alerts are evaluated directly from the subscription's activity log by Azure Monitor, so no workspace or ingestion infrastructure is needed.

- **B.** A Microsoft 365 group is a collaboration object; notifications are delivered by an action group, and M365 groups are not a supported action-group notification target.
- **C.** A Log Analytics workspace is for storing/querying logs (KQL log alerts); activity log alerts don't require one.
- **D.** A data collection endpoint (Azure Monitor Agent ingestion) and an application security group (an NSG-associated object) play no role in activity log alerting.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/activity-log-alerts
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources

---

## Q603 - nsg1-role-assignment-statements

You have an Azure subscription that contains a user named User1 and the resources shown in the following table.

![[382_a5b79d1a-b75c-4ee1-be28-aa6a2852ebbb.png]]

| Name | Type |
|---|---|
| RG1 | Resource group |
| networkinterface1 | Virtual network interface |
| NSG1 | Network security group (NSG) |

NSG1 is associated to networkinterface1.

User1 has role assignments for NSG1 as shown in the following table.

![[383_de286a9e-65f9-4a66-9d2c-a73fe2e128cb.png]]

| Role | Scope |
|---|---|
| Contributor | This resource (NSG1) |
| Reader | Subscription (inherited) |
| Storage Account Contributor | Resource group (inherited) |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Verified: Yes / No / Yes.**
**Why:**
- **Statement 1: Yes.** User1 has **Storage Account Contributor** at the resource group (RG1) scope. This role grants `Microsoft.Storage/storageAccounts/write` and the create action, so User1 can create storage accounts in RG1.
- **Statement 2: No.** DNS settings are a property of the **network interface**, not the NSG. Modifying them requires `Microsoft.Network/networkInterfaces/write` (e.g., Contributor on the NIC). User1 has Contributor only on NSG1, and the subscription-scoped **Reader** role cannot modify anything.
- **Statement 3: Yes.** User1 is **Contributor on NSG1** ("this resource"), which includes `Microsoft.Network/networkSecurityGroups/securityRules/write`. Since NSG1 is associated to networkinterface1, User1 can create an inbound security rule that filters traffic to the NIC.

- **Statement 1 = "No"** ignores the Storage Account Contributor assignment at RG1 scope — creating storage accounts is exactly what this role permits.
- **Statement 2 = "Yes"** would require permissions on the network interface itself (Contributor/Network Contributor on networkinterface1); none of User1's assignments cover the NIC, and Reader is read-only.
- **Statement 3 = "No"** ignores that Contributor on NSG1 grants full management of NSG security rules, including inbound rules on the attached NIC.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-account-contributor
- https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group

---
