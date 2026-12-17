---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "VNets, peering and Bastion"
questions: 28
entries: 28
qnums: [18, 50, 54, 59, 87, 100, 111, 112, 173, 230, 249, 251, 254, 260, 261, 262, 275, 297, 348, 350, 366, 427, 437, 460, 497, 498, 541, 594]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# VNets, peering and Bastion

**28 questions** · Dump Q18–Q594 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q018 - Bastion public IP standard

You have an Azure subscription that has the public IP addresses shown in the following table.

![[9_7497bab7-c925-4906-9e40-92de1b90713d.png]]

| Name | IP version | SKU | Tier | Assignment |
| --- | --- | --- | --- | --- |
| IP1 | IPv4 | Standard | Regional | Static |
| IP2 | IPv4 | Standard | Global | Static |
| IP3 | IPv4 | Basic | Regional | Dynamic |
| IP4 | IPv4 | Basic | Regional | Static |
| IP5 | IPv6 | Basic | Regional | Dynamic |

You plan to deploy an Azure Bastion Basic SKU host named Bastion1.
Which IP addresses can you use?

- **A.** IP1 only
- **B.** IP1 and IP2 only
- **C.** IP3, IP4, and IP5 only
- **D.** IP1, IP2, IP4, and IP5 only
- **E.** IP1, IP2, IP3, IP4, and IP5

**A.** IP1 only
**Why:** An Azure Bastion host's public IP must be **Standard SKU, static, regional, IPv4**. Only **IP1** meets all four conditions. IP2 is Standard but **Global tier** — global-tier IPs exist only for cross-region load balancer frontends and can't front a Bastion host. IP3–IP5 are **Basic SKU** (and IP3/IP5 are dynamic, IPv6); Basic public IPs are not supported for Bastion.

- **B.** IP2 fails on the **Global** tier requirement.
- **C.** IP3/IP4/IP5 are all **Basic SKU**, which Bastion cannot use (plus IP3/IP5 are dynamic and IP5 is IPv6).
- **D.** Includes the invalid IP2 (Global) and the Basic-SKU IPs IP4/IP5.
- **E.** Includes every invalid IP (Basic SKUs, dynamic assignment, IPv6, Global tier).

- https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses
- https://learn.microsoft.com/en-us/azure/bastion/bastion-overview

---

## Q050 - bastion hosts minimum peered

You have an Azure subscription named Subscription1 that contains the virtual networks shown in the following table.

![[427_9c692d08-bf48-4850-bed1-8dcd95b5285e.png]]

All the virtual networks are peered. Each virtual network contains nine virtual machines.
You need to configure secure RDP connections to the virtual machines by using Azure Bastion.
What is the minimum number of Bastion hosts required?

- **A.** 1
- **B.** 3
- **C.** 9
- **D.** 10

**A.** 1
**Why:** A single Azure Bastion host can connect to VMs **in its own VNet and in peered VNets** (via their private IPs). Since all 10 VNets are peered, one Bastion host deployed into any one of them (in a dedicated AzureBastionSubnet) can provide secure RDP to all 90 VMs — no per-region or per-VNet hosts are needed.

- **B. 3** — one host per region is unnecessary; Bastion reaches VMs across peered VNets regardless of the peered VNet's region (the Bastion resource is regional, but connectivity to peered VNets works globally).
- **C. 9** — the number of VMs (9 per VNet) is irrelevant; Bastion connects to VMs, it is not sized per VM group.
- **D. 10** — one host per VNet is the maximum-safety answer, but peering makes a single host sufficient; more hosts don't hurt but are not the minimum.

- https://learn.microsoft.com/en-us/azure/bastion/vnet-peering
- https://learn.microsoft.com/en-us/azure/bastion/bastion-faq

---

## Q054 - bastion tier native client

You have an Azure subscription that contains the virtual networks shown in the following table.

![[430_cf67bf23-a4dd-4001-afb9-1358ebf9b1aa.png]]

The subscription contains the virtual machines shown in the following table.

![[429_31fb61de-391b-4bfc-88c2-09488048a4c4.png]]

Each virtual machine contains only a private IP address.
You create an Azure Bastion for VNet1 as shown in the following exhibit.

![[21_f2735d12-9ae4-454a-86ff-f10aed887985.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[405_255f196b-2103-4684-aad2-2adb23bfd016.png]]

Exhibit facts: VNet1 (East US) ↔ VNet2 (East US); VNet2 ↔ VNet3 (West US); **VNet1 is not peered with VNet3**. VM1 (Windows, VNet1), VM2 (Linux, VNet2), VM3 (Windows, VNet3). Bastion1 — Tier **Basic**, Region East US, VNet1/AzureBastionSubnet.

Answer area — three statements with Yes/No radio cells (image is 912×275; rows at y≈107/150/192, columns Yes at x≈782, No at x≈859):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| The Remote Desktop Connection client (mstsc.exe) can be used to connect to VM1 through Bastion1. | (782,107) | (859,107) | ❌ **No** (859,107) |
| The Azure portal can use SSH to connect to VM2 through Bastion1. | (782,150) | (859,150) | ✅ **Yes** (782,150) |
| The Azure portal can be used to connect to VM3 through Bastion1. | (782,192) | (859,192) | ❌ **No** (859,192) |

**No. Yes. No.**
**Why:** Native client support (connecting with **mstsc.exe** via a downloaded RDP file) is a **Standard/Premium tier** feature; Bastion1 is the **Basic** tier, so it supports only portal-based RDP/SSH. The Azure portal SSH session to VM2 works: the Basic tier supports SSH and VNet2 is **directly peered** with VNet1, so Bastion1 reaches VM2's private IP. VM3 sits in VNet3, which is peered only with VNet2 — **peering is not transitive**, so Bastion1 (VNet1) cannot reach VM3.

- **Statement 1 — "Yes":** the Basic tier doesn't offer native client (mstsc.exe) connections; that requires the Standard (or Premium) tier.
- **Statement 3 — "Yes":** there is no direct peering between VNet1 and VNet3; traffic cannot flow VNet1→VNet2→VNet3 through the peered connections for Bastion sessions.

- https://learn.microsoft.com/en-us/azure/bastion/connect-native-client
- https://learn.microsoft.com/en-us/azure/bastion/vnet-peering
- https://learn.microsoft.com/en-us/azure/bastion/bastion-overview

---

## Q059 - bastion peered vnet scope

You have an Azure subscription that contains the virtual networks shown in the following table.

![[436_036e415c-f407-4614-9d62-229409d7eedc.png]]

The subscription contains the virtual machines shown in the following table.

![[435_e2e97538-39d8-47f3-bbf6-1188ee96812b.png]]

All the virtual machines have only private IP addresses.
You deploy an Azure Bastion host named Bastion1 to VNet1.
To which virtual machines can you connect through Bastion1?

- **A.** VM1 only
- **B.** VM1 and VM2 only
- **C.** VM1 and VM3 only
- **D.** VM1, VM2, and VM3

**B.** VM1 and VM2 only
**Why:** An Azure Bastion host connects to VMs in its **own VNet and in directly peered VNets**. VNet1 is peered with VNet2, so Bastion1 can reach VM1 (VNet1) and VM2 (VNet2) over their private IPs. VNet3 is peered only with VNet2, and **peering is not transitive** — VNet1 has no direct peering with VNet3, so VM3 is unreachable through Bastion1.

- **A. VM1 only** — ignores Bastion's support for VMs in peered VNets.
- **C. VM1 and VM3 only** — VM3 is in a non-peered VNet; there is no VNet1↔VNet3 peering.
- **D. all three** — assumes transit through VNet2's peering, which Azure VNet peering does not allow.

- https://learn.microsoft.com/en-us/azure/bastion/vnet-peering
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview

---

## Q087 - bastion-sku-subnet

You have an Azure subscription that contains the virtual networks shown in the following table.

![[34_5ca68010-2af4-4fbd-a6c9-f8790512f09b.png]]

| Name | Location | Peered with |
|---|---|---|
| VNet1 | East US | VNet2 |
| VNet2 | East US | VNet1 |

Each virtual network has 50 connected virtual machines.
You need to implement Azure Bastion. The solution must meet the following requirements:
- Support host scaling.
- Support uploading and downloading files.
- Support the virtual machines on both VNet1 and VNet2.
- Minimize the number of addresses on the Azure Bastion subnet.
How should you configure Azure Bastion? To answer, select the options in the answer area.
NOTE: Each correct answer is worth one point.

**Subnet size: /26; Public IP: Standard SKU with a static allocation.**
**Why:** Host scaling and native-client file upload/download are **Standard SKU** Azure Bastion features (Basic does not support either), and the Standard SKU requires a **Standard static public IP**. A single Bastion deployment in VNet1 can reach VMs in peered VNet2, satisfying the both-VNets requirement. AzureBastionSubnet must be at least **/27**; among the offered sizes the smallest that satisfies this is **/26** (/28 and /29 are too small), which also fulfills "minimize the number of addresses".

- **/24:** valid but far larger than needed — 256 addresses on the subnet, violating the minimize-addresses requirement.
- **/28 and /29:** smaller than the mandatory /27 minimum, so Azure Bastion cannot be deployed into them.
- **Basic SKU with a dynamic allocation:** dynamic allocation is not acceptable for Bastion (static required), and the Basic SKU cannot support host scaling or file transfer.
- **Basic SKU with a static allocation:** supports neither host scaling nor file upload/download; those require the Standard SKU.

- [Azure Bastion overview and SKU comparison](https://learn.microsoft.com/azure/bastion/bastion-overview)
- [Azure Bastion configuration settings (SKUs, host scaling, file transfer)](https://learn.microsoft.com/azure/bastion/configuration-settings)
- [Create an Azure Bastion host (AzureBastionSubnet requirements)](https://learn.microsoft.com/azure/bastion/tutorial-create-host-portal)

---

## Q100 - vnet-peering-overlap

You have the Azure virtual networks shown in the following table.

![[44_e72603fe-00d9-470e-a397-301265ca52da.png]]

| Name | Address space | Subnet | Resource group Azure region |
|---|---|---|---|
| VNet1 | 10.11.0.0/16 | 10.11.0.0/17 | West US |
| VNet2 | 10.11.0.0/17 | 10.11.0.0/25 | West US |
| VNet3 | 10.10.0.0/22 | 10.10.1.0/24 | East US |
| VNet4 | 192.168.16.0/22 | 192.168.16.0/24 | North Europe |

Which virtual networks can you peer with VNet1?

- **A.** VNet2, VNet3, and VNet4
- **B.** VNet2 only
- **C.** VNet3 and VNet4 only
- **D.** VNet2 and VNet3 only

**C.** VNet3 and VNet4 only
**Why:** Peering requires **non-overlapping address spaces**. VNet1 is 10.11.0.0/16; VNet2 (10.11.0.0/17) falls entirely inside VNet1's range, so peering VNet1↔VNet2 fails validation. VNet3 (10.10.0.0/22) and VNet4 (192.168.16.0/22) don't overlap 10.11.0.0/16 and can be peered — global (cross-region) peering supports VNet3 in East US and VNet4 in North Europe with VNet1 in West US.

- **A.** Includes VNet2, whose 10.11.0.0/17 space overlaps with VNet1's 10.11.0.0/16 — peering validation fails.
- **B.** Wrongly omits VNet3 and VNet4, which are valid peering targets (no overlap; global peering allows any regions).
- **D.** Includes the overlapping VNet2 and drops valid VNet4.

- [Virtual network peering overview (requirements: non-overlapping address spaces)](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Create, change, or delete a VNet peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-manage-peering)

---

## Q111 - cross-cloud-peering

You have an Azure subscription that contains the virtual networks shown in the following table.

![[58_bf42a947-f0d7-4ed0-9b01-475e72234f49.png]]

| Name | Location | Cloud type |
|---|---|---|
| VNet1 | East US | Azure Government |
| VNet2 | West US 2 | Public |
| VNet3 | China East | Azure China |

You have the peering options shown in the following exhibit.

![[454_2a8c2871-4e79-434b-8dde-91e890159274.png]]

(Peering diagram: "Perring 1-2" between VNet1 and VNet2; "Perring 1-3" between VNet1 and VNet3; "Perring 3-2" between VNet3 and VNet2.)

You need to design a communication strategy for the resources on the virtual networks.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = No, Row 2 = No, Row 3 = No.**
**Why:** VNet peering can only connect virtual networks **within the same cloud environment**. Azure Government (VNet1), the Azure public cloud (VNet2), and Azure China (VNet3) are entirely separate, isolated cloud platforms with independent control planes — peering between clouds is not supported, whether regional or global. Cross-cloud connectivity would require non-Azure means (e.g., internet-facing endpoints or VPN over the internet), not VNet peering.

- [Virtual network peering overview (same cloud environment requirement)](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Azure Government networking guidance](https://learn.microsoft.com/azure/azure-government/documentation-government-services-networking)

---

## Q112 - cross-tenant-peering

You have two Azure subscriptions named Sub1 and Sub2 that are linked to separate Microsoft Entra tenants.

![[59_f76bc24e-9006-45b0-ab03-b0ed975861a0.png]]

You have the virtual networks shown in the following table.

| Name | Location | Subscription |
|---|---|---|
| VNet1 | East US | Sub1 |
| VNet2 | East US | Sub1 |
| VNet3 | West US | Sub1 |
| VNet4 | East US | Sub2 |
| VNet5 | Central US | Sub2 |

Which virtual networks can you peer with VNet1?

- **A.** VNet2 only
- **B.** VNet2 and VNet3 only
- **C.** VNet2 and VNet4 only
- **D.** VNet2, VNet3, and VNet4 only
- **E.** VNet2, VNet3, VNet4, and VNet5

**E.** VNet2, VNet3, VNet4, and VNet5
**Why:** VNet peering works **across regions** (global peering), **across subscriptions**, and even **across Microsoft Entra tenants** (cross-tenant peering is supported since 2019 — you just need appropriate authorization between the accounts). Nothing prevents peering VNet1 with VNet2 (same VNet), VNet3 (different region, same subscription), VNet4 (different subscription AND different tenant), or VNet5 (cross-tenant, cross-region). No address-space overlap is indicated in the scenario.

- **A./B./C./D.** Each wrongly excludes one or more valid targets. Location doesn't restrict peering (global peering covers any regions), and neither the subscription nor the Entra tenant of VNet4/VNet5 blocks peering, so limiting the set is incorrect.

- [Virtual network peering overview (global peering, cross-subscription and cross-tenant)](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Create, change, or delete a virtual network peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-manage-peering)

---

## Q173 - resize-causes-downtime

You have an Azure subscription that contains a virtual machine named VM1. VM1 hosts a line-of-business application that is available 24 hours a day. VM1 has one network interface and one managed disk. VM1 uses the D4s v3 size.

You plan to make the following changes to VM1:
- Change the size to D8s v3.
- Add a 500-GB managed disk.
- Add the Puppet Agent extension.
- Enable Desired State Configuration Management.

**Which change will cause downtime for VM1?**

- **A.** Enable Desired State Configuration Management
- **B.** Add a 500-GB managed disk
- **C.** Change the size to D8s v3
- **D.** Add the Puppet Agent extension

**C.** Change the size to D8s v3
**Why:** Changing a VM size requires the VM to be **deallocated (stopped) and restarted** on new hardware — that is genuine downtime for a 24×7 application. The other operations are all online: data disks can be hot-attached, and VM extensions (Puppet Agent, DSC) install on the running OS without a restart.

- **A.** Enabling Desired State Configuration (the DSC extension) configures the OS at runtime; it does not require a restart of the VM resource.
- **B.** Attaching a managed data disk to a running VM is an online operation — no reboot or downtime is required.
- **D.** Installing the Puppet Agent as a VM extension deploys software on the running guest OS; the VM stays up.

- [Resize a virtual machine](https://learn.microsoft.com/en-us/azure/virtual-machines/resize-vm)
- [DSC extension for Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/dsc-windows)

---

## Q230 - resource-move-statements

You have an Azure subscription that contains the resource groups shown in the following table.

![[121_8a0eff48-f5fe-4dec-9c71-826f98c00075.png]]

| Name | Location |
|---|---|
| RG1 | West US |
| RG2 | East US |

RG1 contains the resources shown in the following table.

![[122_28ebb46a-f724-469a-9051-c84736350b8c.png]]

| Name | Type | Location |
|---|---|---|
| storage1 | Storage account | West US |
| VNet1 | Virtual network | West US |
| NIC1 | (Network interface) | West US |
| Disk1 | (Managed disk) | West US |
| VM1 | Virtual machine | West US |

VM1 is running and connects to NIC1 and Disk1. NIC1 connects to VNet1.

RG2 contains a public IP address named IP2 that is in the East US location. IP2 is not assigned to a virtual machine.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Statement 1: Yes.** Storage accounts can be moved between resource groups within the same subscription. The resource group's location is irrelevant — the storage account simply keeps its own location (West US).

**Statement 2: No.** NIC1 is attached to the running VM1. A network interface that is attached to a virtual machine cannot be moved on its own; you would need to move the VM together with its dependent resources (or detach it first).

**Statement 3: No.** Moving a resource between resource groups (or subscriptions) never changes its **location** — IP2 would remain in East US even after moving to RG1.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources

---

## Q249 - vnet-peering-address-overlap

You have the Azure virtual networks shown in the following table.

| Name | Address space | Subnet | Region |
| --- | --- | --- | --- |
| VNet1 | 10.11.0.0/16 | 10.11.0.0/17 | West US |
| VNet2 | 10.11.0.0/17 | 10.11.0.0/25 | West US |
| VNet3 | 10.10.0.0/22 | 10.10.1.0/24 | East US |
| VNet4 | 192.168.16.0/22 | 192.168.16.0/24 | North Europe |

![[147_3c8e84b2-ad89-45f7-91f2-6e392fa76947.png]]

To which virtual networks can you establish a peering connection from VNet1?

- **A.** VNet2 and VNet3 only
- **B.** VNet2 only
- **C.** VNet3 and VNet4 only
- **D.** VNet2, VNet3, and VNet4

**C. VNet3 and VNet4 only**
**Why:** VNet peering requires that the connected VNets have **non-overlapping address spaces**. VNet2's space (10.11.0.0/17) falls entirely inside VNet1's 10.11.0.0/16, so the peering from VNet1 to VNet2 is rejected. VNet3 (10.10.0.0/22 → 10.10.0.0–10.10.3.255) does not overlap 10.11.0.0/16, and VNet4 (192.168.16.0/22) does not overlap either — both can be peered with VNet1. Different regions are **not** a blocker: global VNet peering works across regions (and even across subscriptions/tenants).

- **A.** VNet2 cannot be peered because its address space overlaps VNet1's.
- **B.** VNet2 is excluded for the same overlap reason, and this option wrongly omits VNet3 and VNet4, which are valid.
- **D.** Includes VNet2, which fails the non-overlapping address space requirement.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq

---

## Q251 - vnet-address-space-subnet

You have a virtual network named VNet1 that has the configuration shown in the following exhibit.

VNet1 (from exhibit): Location westus; **AddressSpace → AddressPrefixes: 10.2.0.0/16**; Subnets → one subnet named **default** with **AddressPrefix 10.2.0.0/24**.

![[148_139981bf-9b93-4f74-9b1d-594a632a4e8a.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[149_f0876adb-9bc9-4fd8-a82a-a19d1300db7a.png]]

**Box 1 — "Before a virtual machine on VNet1 can receive an IP address from 192.168.1.0/24, you must first [answer choice]":**

| Option | Correct |
| --- | --- |
| add a network interface | ❌ |
| add a subnet | ❌ |
| **add an address space** | ✅ |
| delete a subnet | ❌ |
| delete an address space | ❌ |

**Box 2 — "Before a virtual machine on VNet1 can receive an IP address from 10.2.1.0/24, you must first [answer choice]":**

| Option | Correct |
| --- | --- |
| add a network interface | ❌ |
| **add a subnet** | ✅ |
| add an address space | ❌ |
| delete a subnet | ❌ |
| delete an address space | ❌ |

**Box 1: add an address space. Box 2: add a subnet.**
**Why:** VMs receive private IPs from the address space of the subnet they are attached to. **192.168.1.0/24 is not within VNet1's address space (10.2.0.0/16)**, so you must first **add 192.168.1.0/24 as an address space** on VNet1 before you can create a subnet from it. **10.2.1.0/24, however, is inside 10.2.0.0/16** — no address-space change is needed; you only need to **add a subnet** with the 10.2.1.0/24 prefix (the only existing subnet is default/10.2.0.0/24). A new network interface alone would not give the VNet the required range.

- **Box 1 – "add a network interface":** NICs draw IPs from existing subnet ranges; they cannot extend the VNet's routable space.
- **Box 1 – "add a subnet":** a subnet prefix must fall inside the VNet's address space — 192.168.1.0/24 is outside it, so the address space must change first.
- **Box 1 – "delete a subnet"/"delete an address space":** deleting resources cannot make an unassigned range usable.
- **Box 2 – "add a network interface":** a NIC must still be attached to a subnet with the 10.2.1.0/24 prefix, which does not exist yet.
- **Box 2 – "add an address space":** 10.2.1.0/24 already lies within the existing 10.2.0.0/16 address space; adding it again is unnecessary.
- **Box 2 – "delete a subnet"/"delete an address space":** deletion is irrelevant — the range needs to be assigned to a new subnet.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-networks

---

## Q254 - disconnected-peering-status

You have peering configured as shown in the following exhibit.

Exhibit (VNet6 – Peerings): **peering1** → peer **vNET1**, peering status **Disconnected**, gateway transit **Enabled**. **peering2** → peer **vNET2**, peering status **Disconnected**, gateway transit **Disabled**.

![[151_72225939-c00a-46ad-bae7-0c9aff367016.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[152_a1886d75-30d5-4485-9819-ff0d8862b5ec.png]]

**Box 1 — "Hosts on vNET6 can communicate with hosts on [answer choice]":**

| Option | Correct |
| --- | --- |
| **vNET6 only** | ✅ |
| vNET6 and vNET1 only | ❌ |
| vNET6, vNET1, and vNET2 only | ❌ |
| all the virtual networks in the subscription | ❌ |

**Box 2 — "To change the status of the peering connection to vNET1 to Connected, you must first [answer choice]":**

| Option | Correct |
| --- | --- |
| add a service endpoint | ❌ |
| add a subnet | ❌ |
| **delete peering1** | ✅ |
| modify the address space | ❌ |

**Box 1: vNET6 only. Box 2: delete peering1.**
**Why:** Both peerings on VNet6 show **Disconnected**, which means traffic between vNET6 and vNET1/vNET2 does not flow — hosts on vNET6 can communicate only with **vNET6 itself**. A peering is fully connected only when both sides are in a valid state; when a peering falls into Disconnected (e.g., after address-space changes on either side), the peering must be **deleted and re-created** (or the remote peering updated back to Initiated) before traffic resumes — neither service endpoints, subnets, nor address-space tweaks restore a broken peering.

- **Box 1 – "vNET6 and vNET1 only" / "vNET6, vNET1, and vNET2 only" / "all the virtual networks in the subscription":** all ignore that both peerings are Disconnected — no traffic flows to vNET1 or vNET2, so only vNET6 works.
- **Box 2 – "add a service endpoint":** service endpoints are for Azure PaaS, not VNet-to-VNet peering repair.
- **Box 2 – "add a subnet":** adding subnets doesn't affect peering status.
- **Box 2 – "modify the address space":** although address-space changes commonly *cause* a Disconnected state, modifying the space again does not repair the existing peering; the peering object must be deleted and recreated.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-network/vnet-peering-troubleshoot

---

## Q260 - add-nic-vnet2

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure subscription that contains the resources shown in the following table.

| Name | Type | Region |
| --- | --- | --- |
| RG1 | Resource group | West US |
| RG2 | Resource group | East Asia |
| storage1 | Storage account | West US |
| storage2 | Storage account | East Asia |
| VM1 | Virtual machine | West US |
| VNET1 | Virtual network | West US |
| VNET2 | Virtual network | East Asia |

![[471_f7c153a4-d397-42c5-ad3f-38d039f7225e.png]]

VM1 connects to VNET1.
You need to connect VM1 to VNET2.
Solution: You turn off VM1, and then you add a new network interface to VM1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** All network interfaces attached to a VM must belong to the **same virtual network as the VM's existing NICs**, and a NIC must be created in the **same region** as the VM. VNET2 is in **East Asia** while VM1 is in **West US**, so a new NIC attached to VM1 cannot join VNET2 — and even a second NIC in VNET1 would leave VM1 disconnected from VNET2. To connect a VM to another VNet you must re-create the VM (or its NIC) in the target VNet, or use VNet connectivity (peering/VPN).

- **A.** Stopping the VM is only the mechanical prerequisite for NIC changes; it does not remove the same-VNet/same-region constraint, so the solution cannot connect VM1 to VNET2.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview

---

## Q261 - recreate-vm-new-nic

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure subscription that contains the resources shown in the following table.

| Name | Type | Region |
| --- | --- | --- |
| RG1 | Resource group | West US |
| RG2 | Resource group | East Asia |
| storage1 | Storage account | West US |
| storage2 | Storage account | East Asia |
| VM1 | Virtual machine | West US |
| VNET1 | Virtual network | West US |
| VNET2 | Virtual network | East Asia |

![[471_f7c153a4-d397-42c5-ad3f-38d039f7225e.png]]

VM1 connects to VNET1.
You need to connect VM1 to VNET2.
Solution: You delete VM1. You recreate VM1, and then you create a new network interface for VM1 and connect it to VNET2.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**
**Why:** Deleting and **re-creating the VM** removes the constraint that all of a VM's NICs live in the same VNet: a freshly created VM can be provisioned with a NIC in **VNET2** (East Asia), which connects it to VNET2. This is the accepted solution in this question series — unlike merely adding a NIC to an existing VM, recreation lets you choose the target VNet (the new VM will live in the same region as VNET2).

- **B.** The solution explicitly recreates the VM and attaches its NIC to VNET2, which achieves the connectivity goal; there is no remaining constraint (the original VNet attachment is gone with the deleted VM).

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview

---

## Q262 - move-rg-new-nic

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure subscription that contains the resources shown in the following table.

| Name | Type | Region |
| --- | --- | --- |
| RG1 | Resource group | West US |
| RG2 | Resource group | East Asia |
| storage1 | Storage account | West US |
| storage2 | Storage account | East Asia |
| VM1 | Virtual machine | West US |
| VNET1 | Virtual network | West US |
| VNET2 | Virtual network | East Asia |

![[164_c8a4bcb1-915c-414d-afe0-649723f0d8f3.png]]

VM1 connects to VNET1.
You need to connect VM1 to VNET2.
Solution: You move VM1 to RG2, and then you add a new network interface to VM1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Moving a resource between **resource groups** only changes its management scope — the resource's **region and network attachment are unchanged** (VM1 stays in West US and VNET1). A new network interface added to VM1 must be in the **same VNet and region** as the VM's existing NICs, so it can never join VNET2 (East Asia). The solution fails to connect VM1 to VNET2.

- **A.** There is no path by which a group move plus a NIC add connects a VM to a VNet in a different region — the same-VNet constraint on a VM's NICs makes it impossible.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface

---

## Q275 - new-nic-vnet-region

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure subscription that contains the resources shown in the following table.

| Name | Type | Region |
| --- | --- | --- |
| RG1 | Resource group | West US |
| RG2 | Resource group | East Asia |
| storage1 | Storage account | West US |
| storage2 | Storage account | East Asia |
| VM1 | Virtual machine | West US |
| VNET1 | Virtual network | West US |
| VNET2 | Virtual network | East Asia |

![[164_c8a4bcb1-915c-414d-afe0-649723f0d8f3.png]]

VM1 connects to VNET1.
You need to connect VM1 to VNET2.
Solution: You create a new network interface, and then you add the network interface to VM1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Every network interface attached to a VM must be in the **same virtual network (and region) as the VM** — you cannot attach a NIC created in VNET2 (East Asia) to a VM whose NICs are in VNET1 (West US). And even a newly added NIC in VNET1 does not connect VM1 to VNET2, since NIC membership of one VNet provides no connectivity to another VNet. Attaching VM1 to VNET2 requires recreating the VM/NIC in VNET2 or establishing VNet-to-VNet connectivity.

- **A.** Neither the region mismatch nor the same-VNet constraint can be bypassed by creating and attaching a NIC, so the goal is unreachable this way.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview

---

## Q297 - add-address-space-peering

You have an Azure subscription that contains two virtual networks named VNet1 and VNet2. Virtual machines connect to the virtual networks.
The virtual networks have the address spaces and the subnets configured as shown in the following table.

![[207_cee0d82d-aaa9-4042-99a5-35820704b8a4.png]]

| Virtual network | Address space | Subnet | Peering |
|---|---|---|---|
| VNet1 | 10.1.0.0/16 | 10.1.0.0/24, 10.1.1.0/26 | VNet2 |
| VNet2 | 10.2.0.0/16 | 10.2.0.0/24 | VNet1 |

You need to add the address space of **10.33.0.0/16** to VNet1. The solution must ensure that the hosts on VNet1 and VNet2 can communicate.
Which three actions should you perform in sequence?

![[208_7f758668-708a-46ca-b388-e5203040904e.png]]

Available actions (as shown in the answer-area exhibit):
1. Remove VNet1. *(distractor)*
2. **Add the 10.33.0.0/16 address space to VNet1.** ✔
3. Create a new virtual network named VNet1. *(distractor)*
4. On the peering connection in VNet2, allow gateway transit. *(distractor)*
5. **Recreate peering between VNet1 and VNet2.** ✔
6. On the peering connection in VNet1, allow gateway transit. *(distractor)*
7. **Remove peering between VNet1 and VNet2.** ✔

**Correct order:**
1. **Remove peering between VNet1 and VNet2**
2. **Add the 10.33.0.0/16 address space to VNet1**
3. **Recreate peering between VNet1 and VNet2**

**Why:** You **cannot add or remove address ranges** from a virtual network that is **peered** with another virtual network — the operation fails while peering exists. The documented procedure is to delete the peering, modify the address space, and then re-create the peering so VNet1/VNet2 hosts communicate again. (Note: the dump's explanation text mistakenly writes "10.44.0.0/16"; the action item — and the question — correctly say **10.33.0.0/16**.)

- **Remove VNet1 / Create a new virtual network named VNet1** — deleting and recreating VNet1 would drop the subnets/VM attachments and still require re-peering; it doesn't add a range to the existing VNet and is not minimal.
- **On the peering connection in VNet1/VNet2, allow gateway transit** — gateway transit only shares a gateway with the peered network; it has nothing to do with changing the address space.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-address

---

## Q348 - nic-location-vnet-region

You have an Azure subscription that contains the resources shown in the following table.
*(Exhibit — virtual networks spanning East US, West Europe, and North Europe (e.g., VNET1 in East US) — not included in this export)*
You need to create a network interface named NIC1.
In which location can you create NIC1?

- **A.** East US and North Europe only
- **B.** East US only
- **C.** East US, West Europe, and North Europe
- **D.** East US and West Europe only

**B.** East US only
**Why:** Creating a NIC requires an IP configuration attached to a **subnet of a virtual network**, and a NIC can only be assigned to a VNet that exists in the **same location (region)** as the NIC. The VNet that NIC1 connects to (VNET1) is in **East US**, so the NIC must also be created in East US — regardless of where other resources (or the resource group) live.

- **A.** North Europe hosts no VNet that NIC1 can attach to — a NIC there would have no valid subnet in region.
- **C.** NICs cannot attach to VNets in a different region; West Europe and North Europe are out.
- **D.** Same region-mismatch problem for West Europe.

- [Create, change, or delete a network interface (locations and VNet constraints)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Configure IP addresses for an Azure network interface](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/virtual-network-network-interface-addresses)

---

## Q350 - dns-servers-vnet-nic

You have an Azure subscription that contains the Azure virtual machines shown in the following table.
*(Exhibit — VM1, VM2, VM3 in VNET1 — not included in this export)*
You configure the network interfaces of the virtual machines to use the settings shown in the following table.
*(Exhibit — NIC DNS servers: VM1 = none (inherits VNet), VM2 = 192.168.10.15 (NIC-level override), VM3 = none (inherits VNet) — not included in this export)*
From the settings of VNET1 you configure the DNS servers shown in the following exhibit.
*(Exhibit — VNET1 custom DNS servers: 192.168.10.15 and 193.77.134.10 — not included in this export)*
The virtual machines can successfully connect to the DNS server that has an IP address of 192.168.10.15 and the DNS server that has an IP address of 193.77.134.10.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[270_900b5db2-2a2e-422d-9719-2971d19a24df.png]]
*(Answer area exhibit — three statements with Yes/No radio buttons)*

| Statements | Yes | No |
|---|---|---|
| VM1 connects to 193.77.134.10 for DNS queries. | ✅ | |
| VM2 connects to 193.77.134.10 for DNS queries. | | ✅ |
| VM3 connects to 192.168.10.15 for DNS queries. | ✅ | |

**Statement 1: Yes. Statement 2: No. Statement 3: Yes.**
**Why:**
- **Statement 1 (Yes):** VM1's NIC has no DNS override, so it inherits the VNet-level DNS servers (192.168.10.15, 193.77.134.10) and queries both — including 193.77.134.10.
- **Statement 2 (No):** VM2's NIC is configured with its **own** DNS server (192.168.10.15). NIC-level DNS settings **override** the VNet defaults, so VM2 never uses 193.77.134.10.
- **Statement 3 (Yes):** VM3 has no NIC override and therefore uses the VNet DNS list, whose first (primary) server is 192.168.10.15.

- [Azure Virtual Network FAQ — name resolution (DNS)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#name-resolution-dns)
- [Configure IP addresses for an Azure network interface (DNS servers)](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/virtual-network-network-interface-addresses)

---

## Q366 - arm-template-bastion-subnet

You have an Azure subscription.
You plan to use an Azure Resource Manager template to deploy a virtual network named VNET1 that will use Azure Bastion.
How should you complete the template? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[279_4aa7d5ea-f1cf-43dc-8e69-23ef3a35f6d4.png]]

**name: AzureBastionSubnet; addressPrefix: 10.10.10.0/27**

**Why:** Azure Bastion requires a dedicated subnet in the VNet that is named exactly **AzureBastionSubnet** — no other subnet name is recognized by the Bastion service. The subnet must also meet a minimum size: at the time this question was authored the minimum was **/27** (Microsoft has since raised the minimum to /26), so of the offered prefixes only 10.10.10.0/27 is large enough. It also does not overlap LAN02 (10.10.10.128/25).

- **AzureFirewallSubnet:** reserved for Azure Firewall deployments, not Bastion.
- **LAN01 / RemoteAccessSubnet:** arbitrary names that Bastion does not recognize; the host would not deploy.
- **10.10.10.0/29:** only 8 usable addresses — far below the Bastion minimum.
- **10.10.10.0/30:** only 4 usable addresses — below the Bastion minimum.

- https://learn.microsoft.com/en-us/azure/bastion/bastion-overview
- https://learn.microsoft.com/en-us/azure/bastion/bastion-faq

---

## Q427 - zone-template-statements

You have an Azure subscription that contains a virtual network named VNET1 in the East US 2 region. A network interface named VM1-NI is connected to VNET1. You successfully deploy the following Azure Resource Manager template.

![[292_05127646-8444-4eb3-a3db-12f62a68320e.png]]

Template summary: two `Microsoft.Compute/virtualMachines` resources — **VM1** (`"zones": "1"`) and **VM2** (`"zones": "2"`), both `"location": "EastUS2"`, each `dependsOn` its NIC (`VM1-NI` / `VM2-NI`).

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[293_fdbccdc0-a760-41ea-bffe-5a1bcde76c1c.png]]

| Statements | Yes | No |
|---|---|---|
| VM1 and VM2 can connect to VNET1 | ☑ | ☐ |
| If an Azure datacenter becomes unavailable, VM1 or VM2 will be available. | ☑ | ☐ |
| If the East US 2 region becomes unavailable, VM1 or VM2 will be available. | ☐ | ☑ |

> Note: the dump's hot-area regions enumerate every cell of the answer area; the correct cells above follow the template exhibit and the dump's own explanation (Box 1: Yes, Box 2: Yes, Box 3: No).

**Yes; Yes; No**
**Why:**
- **VM1 and VM2 can connect to VNET1 — Yes.** Both VMs are attached to network interfaces (VM1-NI / VM2-NI) in VNET1, and the deployment succeeded, so both VMs are networked to VNET1.
- **Datacenter outage — Yes.** Availability zones map to physically separate datacenters within a region. VM1 is in **Zone 1** and VM2 is in **Zone 2**, so a single datacenter failure leaves the VM in the other zone running.
- **Region outage — No.** Both VMs are located in **East US 2**. Availability zones only protect against failures *inside* a region; if the whole region fails, both VMs are unavailable.

- **Box 1 = No** — contradicts the successful deployment and the NIC bindings to VNET1.
- **Box 2 = No** — zones are distinct datacenters, precisely designed to survive one datacenter going down.
- **Box 3 = Yes** — there is no cross-region redundancy in the template; both resources share the East US 2 location.

- https://learn.microsoft.com/en-us/azure/virtual-machines/availability
- https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview

---

## Q437 - peering-overlapping-address-space

You have a virtual network named VNet1 as shown in the exhibit. (Click the Exhibit tab.)

![[299_5f01e831-187b-44c7-8c9d-2ce38923b39f.png]]

Exhibit summary: VNet1 — Address space **10.2.0.0/16**, Location West US, Azure-provided DNS, **Connected devices: No results** (no subnets/devices).

No devices are connected to VNet1.
You plan to peer VNet1 to another virtual network named VNet2. VNet2 has an address space of 10.2.0.0/16.
You need to create the peering.
What should you do first?

- **A.** Modify the address space of VNet1.
- **B.** Add a gateway subnet to VNet1.
- **C.** Create a subnet on VNet1 and VNet2.
- **D.** Configure a service endpoint on VNet2.

**A.** Modify the address space of VNet1.
**Why:** VNet peering requires the two VNets' **address spaces to be non-overlapping**. VNet1's address space (10.2.0.0/16) is identical to VNet2's (10.2.0.0/16), so the peering would be rejected. Since VNet1 has no connected devices (no subnets in use), its address space can be changed safely — this must happen **first**, before the peering can be created.

- **B. Add a gateway subnet to VNet1** — a gateway subnet is only needed for VPN/ExpressRoute gateways; it is not a peering prerequisite.
- **C. Create a subnet on VNet1 and VNet2** — subnets are optional and, with an overlap, creating subnets wouldn't resolve the core conflict anyway.
- **D. Configure a service endpoint on VNet2** — service endpoints secure access to Azure services (e.g., storage) over the backbone; they have nothing to do with peering requirements.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/manage-virtual-network

---

## Q460 - storage-network-restriction-upload

You have an Azure subscription that contains a storage account named account1.
You plan to upload the disk files of a virtual machine to account1 from your on-premises network. The on-premises network uses a public IP address space of 131.107.1.0/24.
You plan to use the disk files to provision an Azure virtual machine named VM1. VM1 will be attached to a virtual network named VNet1. VNet1 uses an IP address space of 192.168.0.0/24.
You need to configure account1 to meet the following requirements:
- Ensure that you can upload the disk files to account1.
- Ensure that you can attach the disks to VM1.
- Prevent all other access to account1.
Which two actions should you perform? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** From the Networking blade of account1, select Selected networks.
- **B.** From the Networking blade of account1, select Allow trusted Microsoft services to access this storage account.
- **C.** From the Networking blade of account1, add the 131.107.1.0/24 IP address range.
- **D.** From the Networking blade of account1, add VNet1.
- **E.** From the Service endpoints blade of VNet1, add a service endpoint.

**A and C.**
**Why:** By default a storage account allows requests from **all networks**; you must switch the firewall to **Selected networks** (A) and then add the on-premises public range **131.107.1.0/24** (C) so the upload is possible. Attaching the disks to VM1 does **not** require network access from VNet1 to the storage account: the uploaded VHDs are used to create **managed disks**, and managed disks live outside the storage account and are attached directly to the VM. Selecting only these two options blocks every other access path, satisfying the "prevent all other access" requirement.

- **B.** The trusted-Microsoft-services exception is unnecessary for these requirements (no Azure service needs to read the account) and only adds extra access capability.
- **D.** Adding VNet1 grants VNet access to the storage account — unneeded for attaching managed disks, and adding the network rule alone doesn't even work without a service endpoint.
- **E.** A service endpoint is only relevant in combination with a VNet rule (D+E); it is not required because VM1 never reads from account1 at runtime.

- [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security)
- [Azure managed disks overview](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview)
- [Virtual network service endpoints overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)

---

## Q497 - nic-region-rg1-westus

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1 that contains the resources shown in the following table:

![[534_08324e11-7270-4985-9b23-9ec8b9052a30.png]]

| Name | Type | Location | Resource group |
|---|---|---|---|
| RG1 | Resource group | East US | Not applicable |
| RG2 | Resource group | West Europe | Not applicable |
| RG3 | Resource group | North Europe | Not applicable |
| VNET1 | Virtual network | Central US | RG1 |
| VM1 | Virtual machine | West US | RG2 |

Subscription1 also includes a virtual network named VNET2. VM1 connects to VNET2 by using a network interface named NIC1.

You need to create a new network interface named NIC2 for VM1.

**Solution: You create NIC2 in RG1 and West US.**

Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**

**Why:** A network interface must be created in the **same region as the virtual machine it will be attached to**. VM1 is in West US, and the solution creates NIC2 in West US, so NIC2 can be attached to VM1. The resource group is region-free — a NIC can live in any resource group (RG1, East US) regardless of the VM's location, so RG1 is perfectly valid.

- **B. No:** would assume the NIC must share the resource group's region or the VM's resource group. Resource group membership has no bearing on attachability — only the region matters.

- [Create, change, or delete a network interface](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Add network interfaces to or remove from Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface-vm)

---

## Q498 - nic-region-rg2-centralus

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1 that contains the resources shown in the following table:

![[534_08324e11-7270-4985-9b23-9ec8b9052a30.png]]

| Name | Type | Location | Resource group |
|---|---|---|---|
| RG1 | Resource group | East US | Not applicable |
| RG2 | Resource group | West Europe | Not applicable |
| RG3 | Resource group | North Europe | Not applicable |
| VNET1 | Virtual network | Central US | RG1 |
| VM1 | Virtual machine | West US | RG2 |

Subscription1 also includes a virtual network named VNET2. VM1 connects to VNET2 by using a network interface named NIC1.

You need to create a new network interface named NIC2 for VM1.

**Solution: You create NIC2 in RG2 and Central US.**

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**

**Why:** A network interface can only be attached to a virtual machine in the **same Azure region**. VM1 runs in West US, but the solution creates NIC2 in Central US — a region mismatch — so NIC2 cannot be attached to VM1 and the goal is not met. This is the classic trap: VNET1 happens to be in Central US, but the constraint that matters is VM1's region, not the resource group or VNet1's location.

- **A. Yes:** would assume creating the NIC in the same region as VNET1 (Central US), or in the VM's resource group RG2, makes it usable. The NIC must be created in West US (the VM's region); RG2's own region (West Europe) is irrelevant since resource groups don't fix location.

- [Create, change, or delete a network interface](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Add network interfaces to or remove from Azure virtual machines](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface-vm)

---

## Q541 - create-nic2-vm1

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1 that contains the resources shown in the following table.

Subscription1 also includes a virtual network named VNET2. VM1 connects to a virtual network named VNET2 by using a network interface named NIC1.

You need to create a new network interface named NIC2 for VM1.

Solution: You create NIC2 in RG2 and West US.

Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**

**Why:** To attach a second network interface to VM1, NIC2 must be created in the **same region as VM1** — West US (the region of VNET2 and of the VM). The **resource group a NIC is created in does not matter**: a resource group's location is only where its metadata lives, and resources inside a resource group can be in any region. So creating NIC2 in RG2 (which happens to be VM1's resource group) and West US satisfies all requirements — the NIC can then be attached to VNET2 and VM1.

- **B.** "No" would only be correct if the NIC's region differed from VM1/VNET2's region, or if the resource group location constrained the resource — neither is true here.

- [Create, change, or delete a network interface](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Add network interfaces to virtual machines](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface-vm)

---

## Q594 - bastion-protects-vm-only

You have an Azure subscription that contains the resources shown in the following table.

![[378_23458231-db9f-4d0b-bee5-351aacd3afd1.png]]

| Name | Type |
|---|---|
| VM1 | Virtual machine |
| App1 | Web app |
| contoso.com | Azure Active Directory Domain Services (Azure AD DS) domain |

All the resources connect to a virtual network named VNet1.
You plan to deploy an Azure Bastion host named Bastion1 to VNet1.
Which resources can be protected by using Bastion1?

- **A.** VM1 only
- **B.** contoso.com only
- **C.** App1 and contoso.com only
- **D.** VM1 and contoso.com only
- **E.** VM1, App1, and contoso.com

**A. VM1 only**
**Why:** Azure Bastion provides secure **RDP/SSH connectivity to Azure virtual machines** through the browser without exposing public IPs. It works only with VMs/VM scale sets — a **web app** (App Service) and an **Azure AD DS managed domain** are not reachable: App Service isn't an RDP/SSH target, and the AD DS domain controllers are Microsoft-managed instances you cannot connect to via Bastion.

- **B. contoso.com only** — the managed domain's controllers can't be accessed with Bastion at all.
- **C. App1 and contoso.com only** — neither type is Bastion-connectable, and it wrongly excludes VM1.
- **D. VM1 and contoso.com only** — includes the AD DS domain, which cannot be reached.
- **E.** — includes both non-connectable resources.

- https://learn.microsoft.com/en-us/azure/bastion/bastion-overview
- https://learn.microsoft.com/en-us/azure/bastion/workspaces
- https://learn.microsoft.com/en-us/azure/active-directory-domain-services/overview

---
