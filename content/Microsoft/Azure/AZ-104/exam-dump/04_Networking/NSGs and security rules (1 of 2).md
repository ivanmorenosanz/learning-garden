---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "NSGs and security rules"
questions: 20
entries: 20
qnums: [72, 75, 163, 174, 176, 179, 227, 250, 252, 255, 263, 269, 281, 288, 293, 298, 299, 303, 311, 322]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# NSGs and security rules (1 of 2)

**20 questions** · Dump Q72–Q322 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q255

---

## Q072 - traffic analytics nsg flow logs

You have an Azure subscription that has Traffic Analytics configured.
You deploy a new virtual machine named VM1 that has the following settings:
- Region: East US
- Virtual network: VNet1
- NIC network security group: NSG1
You need to monitor VM1 traffic by using Traffic Analytics.
Which settings should you configure?

- **A.** Diagnostic settings for VM1
- **B.** NSG flow logs for NSG1
- **C.** Diagnostic settings for NSG1
- **D.** Insights for VM1

**B.** NSG flow logs for NSG1
**Why:** Traffic Analytics is built on **NSG flow logs**: it analyzes flow logs recorded by the network security group attached to the VM's NIC and writes processed traffic insights into a Log Analytics workspace. To monitor VM1, you enable **NSG flow logs on NSG1** and turn on the Traffic Analytics setting (with a Log Analytics workspace destination).

- **A.** Diagnostic settings for VM1 collect platform metrics/host logs — they don't produce the per-flow data Traffic Analytics consumes.
- **C.** Diagnostic settings for NSG1 export NSG operational logs/metrics, not flow records.
- **D.** VM insights is a monitoring solution for VM health/performance; it doesn't feed Traffic Analytics.

- https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics
- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-nsg-flow-logging-overview

---

## Q075 - arm template vm dependsOn

You have an Azure subscription.
You plan to deploy the resources shown in the following table.

![[26_cd476d6b-cede-4d38-9a73-9bab20f5d45f.png]]

You need to create a single Azure Resource Manager (ARM) template that will be used to deploy the resources.
Which resource should be added to the dependsOn section for VM1?

- **A.** VNET1
- **B.** NIC1
- **C.** IP1
- **D.** NSG1

**B.** NIC1
**Why:** A virtual machine resource has a direct hard dependency on its **network interface** — the NIC must exist before the VM is created (the VM's `dependsOn` lists the NIC resource ID). Resources like the VNet, public IP, and NSG are dependencies of the **NIC**, which satisfies their ordering automatically through the NIC's own `dependsOn` chain.

- **A.** VNET1 is an indirect dependency (via the NIC); it doesn't need to appear in the VM's dependsOn.
- **C.** IP1 (public IP) is referenced by the NIC, not directly by the VM.
- **D.** NSG1 is attached at the NIC or subnet level — again an indirect dependency of the NIC.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/best-practices
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-syntax

---

## Q163 - builtin-policy-block-port

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains 10 virtual networks. The virtual networks are hosted in separate resource groups.

Another administrator plans to create several network security groups (NSGs) in the subscription.

You need to ensure that when an NSG is created, it automatically blocks TCP port 8080 between the virtual networks.

**Solution:** You assign a **built-in** policy definition to the subscription.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** No built-in Azure Policy definition blocks a specific TCP port inside NSGs. Built-in definitions restrict/audit things like resource types, SKUs, and allowed locations — none of them injects or enforces security rules for port 8080. Blocking a specific port requires actual NSG security rules (e.g., a deny rule on TCP 8080) deployed with each NSG, which a built-in policy assignment does not provide. (The series' passing solution is to build a custom governance approach, e.g., a custom policy/deployment configuration that includes the deny rule.)

- **A.** *Yes* would require a built-in policy that denies or rewrites NSG security rules for a specific port — no such built-in definition exists.

- [Azure Policy definition structure (built-in vs custom definitions)](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure)
- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

## Q174 - classic-network-provider

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains 10 virtual networks. The virtual networks are hosted in separate resource groups.

Another administrator plans to create several network security groups (NSGs) in the subscription.

You need to ensure that when an NSG is created, it automatically blocks TCP port 8080 between the virtual networks.

**Solution:** From the Resource providers blade, you unregister the **Microsoft.ClassicNetwork** provider.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Microsoft.ClassicNetwork is the resource provider for the legacy **classic (v1)** deployment model. New NSGs are created via **Microsoft.Network** in the ARM model, so unregistering ClassicNetwork changes nothing about how NSGs are created or what rules they contain. Also, a provider can't even be unregistered while classic resources exist, and it would only break classic-mode operations, not enforce port rules.

- **A.** *Yes* is wrong: provider registration governs which resource types you can deploy — it does not inject or enforce security rules such as blocking TCP 8080.

- [Azure resource providers and types](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types)
- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

## Q176 - resource-lock-no

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains 10 virtual networks. The virtual networks are hosted in separate resource groups.

Another administrator plans to create several network security groups (NSGs) in the subscription.

You need to ensure that when an NSG is created, it automatically blocks TCP port 8080 between the virtual networks.

**Solution:** You create a resource lock, and then you assign the lock to the subscription.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Resource locks (**ReadOnly** / **CanNotDelete**) only prevent modification or deletion of resources. They don't influence the *content* of newly created NSGs — a lock cannot inject a "deny TCP 8080" security rule. (A ReadOnly lock at subscription scope would actually prevent creating NSGs at all, which still doesn't meet the goal.)

- **A.** *Yes* is wrong: locks govern what operations are permitted on resources, not the configuration (rules) of resources that are created.

- [Lock resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)

---

## Q179 - connection-monitor-rtt

You have two Azure virtual networks named VNet1 and VNet2. VNet1 contains an Azure virtual machine named VM1. VNet2 contains an Azure virtual machine named VM2.

VM1 hosts a frontend application that connects to VM2 to retrieve data.

Users report that the frontend application is slower than usual.

You need to view the **average round-trip time (RTT)** of the packets from VM1 to VM2.

Which Azure Network Watcher feature should you use?

- **A.** IP flow verify
- **B.** Connection troubleshoot
- **C.** Connection monitor
- **D.** NSG flow logs

**C.** Connection monitor
**Why:** **Connection monitor** performs continuous, recurring tests between VM1 and VM2 and reports ongoing metrics — including **average round-trip time (RTT)**, probes failed/sent, and latency trends over time — which is exactly what's needed to correlate the reported slowness.

- **A.** IP flow verify answers a single yes/no question (would a specific 5-tuple packet be allowed?) — no RTT measurement at all.
- **B.** Connection troubleshoot runs a **one-time, on-demand** check (latency for that single check, hop-by-hop) — useful for immediate diagnosis, but it doesn't give you an ongoing *average* RTT view.
- **D.** NSG flow logs record allowed/denied traffic metadata for analysis; they don't measure latency or RTT.

- [Network Watcher connection monitor](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor)

---

## Q227 - nic-nsg-minimum

You plan to deploy five virtual machines to a virtual network subnet.

Each virtual machine will have a public IP address and a private IP address.

Each virtual machine requires the same inbound and outbound security rules.

What is the minimum number of network interfaces and network security groups that you require?

To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: 5.** Each VM needs one primary network interface, and a single NIC can be assigned **both a public and a private IP address** (public IP on the NIC's IP configuration). Five VMs → minimum five NICs; no second NIC is required to hold the public IP.

**Box 2: 1.** The same network security group can be associated with as many NICs/subnets as you choose. Since every VM requires identical rules, one NSG (associated to the subnet or to all five NICs) satisfies the requirement.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-overview

---

## Q250 - nsg-rdp-tcp3389

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure subscription that contains the following resources:
- A virtual network that has a subnet named Subnet1
- Two network security groups (NSGs) named NSG-VM1 and NSG-Subnet1
- A virtual machine named VM1 that has the required Windows Server configurations to allow Remote Desktop connections

NSG-Subnet1 has the default inbound security rules only.
NSG-VM1 has the default inbound security rules and the following custom inbound security rule:
- Priority: 100
- Source: Any
- Source port range: *
- Destination: *
- Destination port range: 3389
- Protocol: **UDP**
- Action: Allow

VM1 has a public IP address and is connected to Subnet1. NSG-VM1 is associated to the network interface of VM1. NSG-Subnet1 is associated to Subnet1.
You need to be able to establish Remote Desktop connections from the internet to VM1.
Solution: You add an inbound security rule to NSG-Subnet1 that allows connections from the Any source to the * destination for port range 3389 and uses the **TCP** protocol. You remove NSG-VM1 from the network interface of VM1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**
**Why:** Remote Desktop uses **TCP 3389** (the original NSG-VM1 rule was useless because it allowed only **UDP** 3389). After adding an inbound **TCP 3389 Allow** rule to NSG-Subnet1 and **removing NSG-VM1** from the NIC, the only NSG evaluated on the path is NSG-Subnet1, whose custom rule allows internet RDP traffic. Inbound traffic is evaluated against the subnet-level NSG and the NIC-level NSG (when present) — with the NIC NSG gone, the subnet allow rule is sufficient to establish RDP from the internet.

- **B.** There is no remaining blocker: TCP 3389 is allowed at the only NSG in the path, VM1 already has a public IP and RDP configured, and Windows Server firewall on VM1 permits RDP per the scenario. The solution achieves the goal.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q252 - minimum-nsg-count

You have an Azure subscription that contains a virtual network named VNET1. VNET1 contains the subnets shown in the following table.

| Name | Connected virtual machines |
| --- | --- |
| Subnet1 | VM1, VM2 |
| Subnet2 | VM3, VM4 |
| Subnet3 | VM5, VM6 |

![[150_4a56c094-809b-4787-98f4-2408e8af037c.png]]

Each virtual machine uses a static IP address.
You need to create network security groups (NSGs) to meet the following requirements:
- Allow web requests from the internet to VM3, VM4, VM5, and VM6.
- Allow all connections between VM1 and VM2.
- Allow Remote Desktop connections to VM1.
- Prevent all other network traffic to VNET1.
What is the minimum number of NSGs you should create?

- **A.** 1
- **B.** 3
- **C.** 4
- **D.** 12

**A. 1**
**Why:** A single NSG can be **associated with multiple subnets** (Subnet1, Subnet2, and Subnet3) and its rules can reference **individual static IP addresses** of the VMs as sources/destinations. One NSG with rules such as "Allow Internet → VM3/VM4/VM5/VM6 on 80/443", "Allow Internet → VM1 on 3389", "Allow VM1 ↔ VM2 on any port", plus explicit Deny rules for everything else inbound satisfies all four requirements — the default inbound rules already deny unmatched internet traffic. No additional NSGs are required at NIC level.

- **B. (3)** Three NSGs (one per subnet) would work but is not the *minimum* — one NSG can be attached to all three subnets at once.
- **C. (4)** No scenario in the requirements requires four NSGs; per-VM or per-purpose NSGs are unnecessary because rules support per-IP destinations.
- **D. (12)** One NSG per VM is maximal, not minimal — a single NSG is sufficient.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q255 - nsg-subnet-nic-evaluation

You have a virtual network named VNET1 that contains the subnets shown in the following table:

| Name | Subnet | Network security group (NSG) |
| --- | --- | --- |
| Subnet1 | 10.10.1.0/24 | NSG1 |
| Subnet2 | 10.10.2.0/24 | None |

![[153_2c27e994-58a0-4795-9155-90c31162e9d6.png]]

You have Azure virtual machines that have the network configurations shown in the following table:

| Name | Subnet | IP address | NSG |
| --- | --- | --- | --- |
| VM1 | Subnet1 | 10.10.1.5 | NSG2 |
| VM2 | Subnet2 | 10.10.2.5 | None |
| VM3 | Subnet2 | 10.10.2.6 | None |

![[154_774561bf-f981-4f38-b23f-66b518651cc5.png]]

For NSG1, you create the inbound security rule shown in the following table:

| Priority | Source | Destination | Destination port | Action |
| --- | --- | --- | --- | --- |
| 101 | 10.10.2.0/24 | 10.10.1.0/24 | TCP/1433 | Allow |

![[155_ee57707e-f2e0-45b7-bf99-90d6541677b6.png]]

For NSG2, you create the inbound security rule shown in the following table:

| Priority | Source | Destination | Destination port | Action |
| --- | --- | --- | --- | --- |
| 125 | 10.10.2.5 | 10.10.1.5 | TCP/1433 | Block |

![[156_993cc695-dff3-480d-aa4f-fc22fc20070e.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[157_ef9d2047-2d52-4936-8ae1-cbae68b600f4.png]]

| Statement | Yes | No |
| --- | --- | --- |
| VM2 can connect to the TCP port 1433 services on VM1. | ❌ | ✅ |
| VM1 can connect to the TCP port 1433 services on VM2. | ✅ | ❌ |
| VM2 can connect to the TCP port 1433 services on VM3. | ✅ | ❌ |

**1. No. 2. Yes. 3. Yes.**
**Why:**
- **Statement 1 (No):** Inbound traffic is evaluated against the **subnet-level NSG first, then the NIC-level NSG**, and traffic is blocked if **either** NSG denies it. VM2→VM1:1433 is allowed by NSG1 (priority 101, subnet) but then **denied by NSG2** (priority 125 on VM1's NIC — source 10.10.2.5 → destination 10.10.1.5, TCP/1433, Block). Both must allow; the Deny at the NIC level wins, so VM2 cannot connect.
- **Statement 2 (Yes):** Outbound from VM1: NSG2's custom rule is **inbound**-only, and NSG2's outbound rules are the defaults (AllowVnetOutBound allows intra-VNet traffic). Inbound to VM2: Subnet2 has no NSG and VM2 has no NIC NSG, so the default AllowVnetInBound applies. Connection succeeds.
- **Statement 3 (Yes):** VM2 and VM3 are both in Subnet2 with **no NSG anywhere** on that path, so the default rules (AllowVnetInBound) allow the TCP 1433 connection between them.

- **Statement 1 – "Yes":** compares priorities across two *different* NSGs (subnet vs NIC). Priorities only order rules within the same NSG; since the two NSGs sit at different evaluation layers, **both** must permit the flow. The NIC-level Block (125) makes the connection impossible.
- **Statement 2 – "No":** would ignore that NSG2's Block rule is scoped to the *inbound* direction on VM1's NIC and only affects destination 10.10.1.5 (VM1); it does not filter VM1's outbound traffic.
- **Statement 3 – "No":** there is no NSG (only defaults) between VM2 and VM3 in Subnet2 — nothing blocks the traffic.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q263 - asg-nic-association

You have an Azure subscription that contains the resources in the following table.

| Name | Type |
| --- | --- |
| ASG1 | Application security group |
| NSG1 | Network security group (NSG) |
| Subnet1 | Subnet |
| VNet1 | Virtual network |
| NIC1 | Network interface |
| VM1 | Virtual machine |

![[165_bb1803ea-09e3-473f-961c-224358481a27.png]]

Subnet1 is associated to VNet1. NIC1 attaches VM1 to Subnet1.
You need to apply ASG1 to VM1.
What should you do?

- **A.** Associate NIC1 to ASG1
- **B.** Modify the properties of ASG1
- **C.** Modify the properties of NSG1

**A. Associate NIC1 to ASG1**
**Why:** Application security groups cannot be assigned to a VM directly — you **associate the network interface** with the ASG. A NIC can be a member of multiple ASGs (within the same VNet), and NSG rules can then use ASG1 as source/destination instead of IP addresses. Editing ASG1's or NSG1's properties doesn't create the membership that makes VM1 part of the application group.

- **B.** Modifying ASG1's properties (e.g., its tags/group settings) does not associate any NIC or VM with the group.
- **C.** NSG1's properties define security rules; to *use* ASG1 in rules you must first make NIC1 a member of ASG1 — the rule change alone doesn't apply ASG1 to VM1.

- https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

---

## Q269 - nsg-rdp-connectivity

You have an Azure subscription that contains the virtual machines shown in the following table:

| Name | Operating system | Connects to |
| --- | --- | --- |
| VM1 | Windows Server 2019 | Subnet1 |
| VM2 | Windows Server 2019 | Subnet2 |

![[173_a67792a0-794a-48c0-9640-de71978db2bf.png]]

VM1 and VM2 use public IP addresses. From Windows Server 2019 on VM1 and VM2, you allow inbound Remote Desktop connections.
Subnet1 and Subnet2 are in a virtual network named VNET1.
The subscription contains two network security groups (NSGs) named NSG1 and NSG2. NSG1 uses only the default rules.
NSG2 uses the default rules and the following custom incoming rule:

| Priority | Name | Port | Protocol | Source | Destination | Action |
| --- | --- | --- | --- | --- | --- | --- |
| 100 | Rule1 | 3389 | TCP | Any | Any | Allow |

NSG1 is associated to Subnet1. NSG2 is associated to the network interface of VM2.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[174_4fda5cc9-8d5d-40ac-a0f9-8a09c060e542.png]]

| Statement | Yes | No |
| --- | --- | --- |
| From the Internet, you can connect to VM1 by using Remote Desktop. | ❌ | ✅ |
| From the Internet, you can connect to VM2 by using Remote Desktop. | ✅ | ❌ |
| From VM1, you can connect to VM2 by using Remote Desktop. | ✅ | ❌ |

**1. No. 2. Yes. 3. Yes.**
**Why:**
- **Statement 1 (No):** Internet traffic to VM1 is filtered by **NSG1** (subnet-level, default rules only). The default inbound rules allow only VNet-internal and Azure load balancer traffic — there is no rule allowing TCP 3389 from the internet, and the default DenyAllInBound blocks it.
- **Statement 2 (Yes):** Internet traffic to VM2 hits Subnet2 (no NSG) and then **NSG2 on VM2's NIC**, whose custom Rule1 (priority 100) allows TCP 3389 from Any — RDP from the internet succeeds.
- **Statement 3 (Yes):** VM1→VM2 is intra-VNet traffic: VM1's outbound is governed by NSG1's default outbound rules (AllowVnetOutBound allows VNet-internal traffic). Inbound to VM2, NSG2's default AllowVnetInBound (and Rule1) permit TCP 3389 from within the VNet — the connection succeeds.

- **Statement 1 – "Yes":** default NSG rules never allow inbound internet RDP; a custom 3389/TCP allow rule (like NSG2's) would be required.
- **Statement 2 – "No":** overlooks NSG2's custom priority-100 rule, which explicitly opens TCP 3389 to Any at the NIC level.
- **Statement 3 – "No":** intra-VNet traffic is allowed by default rules on both ends — NSG1's default outbound rules and NSG2's default inbound rules both permit VNet-to-VNet traffic on all ports.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q281 - rdp-fails-start-vm1

You have an Azure subscription named Subscription1. Subscription1 contains a virtual machine named VM1.
You have a computer named Computer1 that runs Windows 10. Computer1 is connected to the Internet.
You add a network interface named vm1173 to VM1 as shown in the exhibit.

![[183_6bc020dc-34fc-400e-80a1-5c8721c30a51.png]]

From Computer1, you attempt to connect to VM1 by using Remote Desktop, but the connection fails.
You need to establish a Remote Desktop connection to VM1.
What should you do first?

- **A.** Change the priority of the RDP rule
- **B.** Attach a network interface
- **C.** Delete the DenyAllInBound rule
- **D.** Start VM1

**D. Start VM1**
**Why:** The network path is already open: the `vm1173` NIC has NSG `VM1-nsg` attached and its inbound rules contain an explicit **RDP allow rule (TCP 3389, priority 300)**. NSG rules are processed in priority order (lowest number first) and evaluation **stops at the first match**, so the RDP rule at 300 wins long before the default `DenyAllInBound` (65500) is even considered. The NIC is already attached to VM1 and has a public IP (`VM1-ip`) for Internet access. With rules, attachment, and IP all correct, the first fix is the VM power state — Remote Desktop cannot connect to a stopped (deallocated) VM, so **start VM1 first**.

- **A.** The RDP rule already has the lowest (best) priority number in the list; raising/lowering its priority changes nothing because it already matches first.
- **B.** The network interface `vm1173` is already added to (attached to) VM1, as shown in the exhibit (`VM1-nsg` attached to network interface: vm1173).
- **C.** `DenyAllInBound` (65500) is only evaluated **after** the RDP allow rule (300) has already permitted the traffic; deleting it has no effect on the failed connection.

- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-connection
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q288 - nsg-policy-block-8080

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains 10 virtual networks. The virtual networks are hosted in separate resource groups.
Another administrator plans to create several network security groups (NSGs) in the subscription.
You need to ensure that when an NSG is created, it automatically blocks TCP port 8080 between the virtual networks.

**Solution:** You configure a custom policy definition, and then you assign the policy to the subscription.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**
**Why:** Azure Policy supports custom policy definitions with `deny` and `deployIfNotExists` effects that can evaluate NSG security rules. A custom definition can require every NSG (or every NSG created in the subscription) to include a rule that denies TCP port 8080 — non-compliant NSG creations are blocked (deny), or the rule is added automatically (deployIfNotExists). Assigning that definition at subscription scope covers all 10 resource groups, so every NSG the administrator creates enforces the port 8080 block.

- **B.** Would be correct only if Azure Policy could not target NSG rule configuration — but custom definitions can inspect and enforce security-rule content on `Microsoft.Network/networkSecurityGroups`, so the goal is achievable.

- https://learn.microsoft.com/en-us/azure/governance/policy/overview
- https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

---

## Q293 - nsg1-network-watcher

You have an Azure subscription that contains the Azure virtual machines shown in the following table.

![[196_863a9ccf-1726-40c8-a4bf-5c99a52d7312.png]]

| Name | Connected to subnet |
|---|---|
| VM1 | 172.16.1.0/24 |
| VM2 | 172.16.2.0/24 |

You add inbound security rules to a network security group (NSG) named NSG1 as shown in the following table.

![[197_a6c3fdc5-494a-4420-b576-7b779edfb59c.png]]

| Priority | Source | Destination | Protocol | Port | Action |
|---|---|---|---|---|---|
| 100 | 172.16.1.0/24 | 172.16.2.0/24 | TCP | Any | Allow |
| 101 | Any | 172.16.2.0/24 | TCP | Any | Deny |

You run Azure Network Watcher (connection troubleshoot) as shown in the following exhibit.

![[198_43b30fb4-9d35-4463-9291-ae21afe899cd.png]]

(VM1 → VM2, probe: **TCP**, destination port **8080** → Status: **Unreachable**)

You run Network Watcher again as shown in the following exhibit.

![[199_b1eeb0bc-5fe5-41fd-b91b-5edf66269eef.png]]

(VM1 → VM2, probe: **ICMP** → Status: **Reachable**; hops: VM1 172.16.1.4 → VM2 172.16.2.4)

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

- **Statement 1: No.** NSG1's rules are written with **destination 172.16.2.0/24** — they filter flows destined **to VM2's network**. VM1's address space appears only as a *source* in the allow rule, so NSG1 does not restrict traffic to or from VM1 itself.
- **Statement 2: Yes.** The TCP 8080 flow from VM1 to VM2 was denied (Unreachable) while ICMP succeeded — proving the TCP-only security rules are evaluated on the inbound path of VM2 (172.16.2.0/24 is the rule destination). That is only possible if NSG1 applies to VM2 (its subnet/network interface).
- **Statement 3: No.** VM1 and VM2 sit on two different address spaces (172.16.1.0/24 vs 172.16.2.0/24) belonging to **separate virtual networks**; their connectivity works because the networks are connected (e.g., peered), not because both VMs share one virtual network.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-manage

---

## Q298 - nsg-udp-3389-subnet

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains the following resources:
- A virtual network that has a subnet named Subnet1
- Two network security groups (NSGs) named NSG-VM1 and NSG-Subnet1
- A virtual machine named VM1 that has the required Windows Server configurations to allow Remote Desktop connections

NSG-Subnet1 has the default inbound security rules only.
NSG-VM1 has the default inbound security rules and the following custom inbound security rule:

| Priority | Source | Source port range | Destination | Destination port range | Protocol | Action |
|---|---|---|---|---|---|---|
| 100 | Any | * | * | 3389 | UDP | Allow |

VM1 has a public IP address and is connected to Subnet1. NSG-VM1 is associated to the network interface of VM1. NSG-Subnet1 is associated to Subnet1.
You need to be able to establish Remote Desktop connections from the Internet to VM1.

**Solution:** You add an inbound security rule to NSG-Subnet1 that allows connections from the Internet source to the VirtualNetwork destination for port range 3389 and uses the **UDP** protocol.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Remote Desktop connections from the Internet require **TCP 3389**. The only custom allow rule (on NSG-VM1) permits **UDP** 3389, and the proposed subnet-level rule is also **UDP** — no rule anywhere allows TCP 3389. Since both the subnet NSG and the NIC NSG must allow the flow (both are evaluated for inbound traffic), adding yet another UDP rule leaves TCP traffic denied by `DenyAllInBound`, so RDP from the Internet still fails.

- **A.** UDP cannot carry the RDP session (RDP needs TCP 3389; UDP is only an optional transport enhancement for RDP 8+ inside an established session). With no TCP 3389 allow on either NSG, the connection is blocked.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-connection

---

## Q299 - nsg-tcp-3389-both

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

*(Same scenario as Q298: VM1 on Subnet1 with a public IP; NSG-VM1 on the NIC allows only UDP 3389 inbound (priority 100); NSG-Subnet1 on the subnet has default rules only.)*

You need to be able to establish Remote Desktop connections from the Internet to VM1.
**Solution:** You add an inbound security rule to **NSG-Subnet1 and NSG-VM1** that allows connections from the Internet source to the VirtualNetwork destination for port range 3389 and uses the **TCP** protocol.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**
**Why:** Inbound Internet traffic to VM1 is evaluated first by the **subnet NSG** (NSG-Subnet1) and then by the **NIC NSG** (NSG-VM1) — both must permit the flow. Adding a TCP 3389 allow rule (Internet source → VirtualNetwork destination) to **both** NSGs satisfies that chain: the subnet rule lets the packet in, and the NIC rule (priority 100, ahead of `DenyAllInBound`) lets it reach the VM. TCP is the protocol RDP requires, so Remote Desktop from the Internet now works.

- **B.** Would apply only if one of the two NSGs still blocked TCP 3389 — but the solution explicitly adds the allow rule to both the subnet-level and NIC-level NSGs, so the goal is met.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/troubleshoot-rdp-connection

---

## Q303 - associate-nsg-subnet1

You have an Azure subscription that contains the resources in the following table.

![[214_1883613b-1b2b-41f3-8b88-e971206fb814.png]]

| Name | Type | Details |
|---|---|---|
| VNet1 | Virtual network | Not applicable |
| Subnet1 | Subnet | Hosted on VNet1 |
| VM1 | Virtual machine | On Subnet1 |
| VM2 | Virtual machine | On Subnet1 |

VM1 and VM2 are deployed from the same template and host line-of-business applications.
You configure the network security group (NSG) shown in the exhibit.

![[215_1efc9477-d37e-41e2-a3c5-1cbee0c9eaac.png]]

(NSG1: Location East US; **Associated with: 0 subnets, 0 network interfaces**; Inbound: 100 `Port_80` Deny TCP 80 Internet→Any; Outbound: 100 `DenyWebSites` Deny TCP 80 Any→Internet.)

You need to prevent users of VM1 and VM2 from accessing websites on the Internet over TCP port 80.
What should you do?

- **A.** Disassociate the NSG from a network interface
- **B.** Change the Port_80 inbound security rule.
- **C.** Associate the NSG to Subnet1.
- **D.** Change the DenyWebSites outbound security rule.

**C. Associate the NSG to Subnet1.**
**Why:** The NSG already contains the correct rule — the outbound `DenyWebSites` rule denies TCP port 80 from Any to the Internet — but the exhibit shows it is **associated with 0 subnets and 0 network interfaces**, so it is currently enforced nowhere. Both VMs sit on **Subnet1**, so associating the NSG to Subnet1 applies the deny rule to VM1 and VM2 in one operation, blocking their outbound HTTP (TCP 80) traffic to the Internet.

- **A.** There is nothing to disassociate — the NSG is not associated with any network interface.
- **B.** The inbound `Port_80` rule filters traffic *coming in* to the VMs; the goal concerns **outbound** web access, so changing it is irrelevant.
- **D.** The `DenyWebSites` outbound rule (priority 100, deny 80/TCP, Any→Internet) is already correctly defined; changing it doesn't help — the problem is that the NSG isn't attached to anything.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works

---

## Q311 - nsg-region-subnets

You have an Azure subscription that contains the resources in the following table.

![[226_7b78810c-f608-4211-b759-2a27590b23a8.png]]

| Name | Type | Azure region | Resource group |
|---|---|---|---|
| VNet1 | Virtual network | West US | RG2 |
| VNet2 | Virtual network | West US | RG1 |
| VNet3 | Virtual network | East US | RG1 |
| NSG1 | Network security group (NSG) | East US | RG2 |

To which subnets can you apply NSG1?

- **A.** the subnets on VNet1 only
- **B.** the subnets on VNet2 and VNet3 only
- **C.** the subnets on VNet2 only
- **D.** the subnets on VNet3 only
- **E.** the subnets on VNet1, VNet2, and VNet3

**D. the subnets on VNet3 only**
**Why:** A network security group can only be associated with subnets (or NICs) that are in the **same Azure region as the NSG itself**. NSG1 exists in **East US**; only **VNet3** is in East US. Resource groups are irrelevant — NSGs can be associated across resource groups — but region is a hard constraint, so VNet1 and VNet2 (West US) are out.

- **A.** VNet1 is in West US, different from NSG1's East US region.
- **B.** VNet2 is West US (wrong region); this also wrongly excludes… VNet3 inclusion logic is fine, but VNet2 disqualifies the option.
- **C.** VNet2 is in West US — NSG1 can't be applied there.
- **E.** Includes the two West US VNets, violating the same-region requirement.

- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview#associations

---

## Q322 - nsg-inbound-443-web-servers

You are planning the move of App1 to Azure.
You create a network security group (NSG).
You need to recommend a solution to provide users with access to App1.
What should you recommend?

- **A.** Create an incoming security rule for port 443 from the Internet. Associate the NSG to the subnet that contains the web servers.
- **B.** Create an outgoing security rule for port 443 from the Internet. Associate the NSG to the subnet that contains the web servers.
- **C.** Create an incoming security rule for port 443 from the Internet. Associate the NSG to all the subnets.
- **D.** Create an outgoing security rule for port 443 from the Internet. Associate the NSG to all the subnets.

**A.** Create an incoming security rule for port 443 from the Internet. Associate the NSG to the subnet that contains the web servers.
**Why:** Client access to a web app is **inbound** HTTPS (TCP 443) traffic from the Internet to the web servers, so the NSG needs an inbound **Allow** rule for TCP 443 with the **Internet** (any) source. Associating the NSG at the **subnet** level applies the rule to every NIC in the web-server subnet — the correct blast radius. NSGs are stateful, so the return traffic is allowed automatically; no outbound rule is needed.

- **B.** An **outbound** rule controls traffic leaving the VM, not client requests arriving from the Internet.
- **C.** Associating the NSG to **all** subnets applies the Internet-443 allow rule to the other tiers (business logic, data) as well — unnecessary exposure and not scoped to the web servers.
- **D.** Wrong direction (outbound) and over-broad association to all subnets.

- [Network security groups — overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Filter network traffic with a network security group](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-filter-network-traffic)

---
