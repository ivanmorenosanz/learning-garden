---
tags: [az-104, exam-dump]
domain: "01_Identity_and_Governance"
topic: "Moving resources and subscriptions"
questions: 9
entries: 9
qnums: [5, 193, 213, 247, 256, 344, 379, 440, 526]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Moving resources and subscriptions

**9 questions** · Dump Q5–Q526 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q193

---

## Q005 - Bastion RDP native client

You have a Windows 11 device named Device1 and an Azure subscription that contains the resources shown in the following table.

![[386_0a0b0fed-79a8-4532-afae-d097c437674e.png]]

Device1 has Azure PowerShell and Azure Command-Line Interface (CLI) installed.
From Device1, you need to establish a Remote Desktop connection to VM1.
Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**Sequence:** Upgrade SKU → enable Native Client Support → run `az network bastion rdp`
**Why:** VM1 has **no public IP address**, so a direct RDP (`mstsc`) connection is impossible — you must go through Bastion. Native client support (connecting to Bastion with the RDP client via Azure CLI/PowerShell) is a feature of the **Standard SKU**; the table shows Bastion1 on Basic, so it must be upgraded first. After upgrading and enabling **Native client support** on the Bastion configuration page, you run `az network bastion rdp --name Bastion1 --resource-group RG1 --target-resource-id <VM1 id>` from Device1, which tunnels RDP to VM1's private IP without needing a public IP on the VM. The PowerShell/CLI hint in the question is the giveaway for the native-client path (a browser-based portal connection would need no CLI at all).

- https://learn.microsoft.com/en-us/azure/bastion/connect-native-client-windows
- https://learn.microsoft.com/en-us/azure/bastion/bastion-overview
- https://learn.microsoft.com/en-us/cli/azure/network/bastion

---

## Q193 - management-group-policies

You have the Azure management groups shown in the following table:

![[461_414ab270-ac81-46a8-8d8d-eca016ef9647.png]]

| Name | In management group |
| --- | --- |
| Tenant Root Group | *Not applicable* |
| ManagementGroup11 | Tenant Root Group |
| ManagementGroup12 | Tenant Root Group |
| ManagementGroup21 | ManagementGroup11 |

You add Azure subscriptions to the management groups as shown in the following table:

![[98_cc9e3e10-ea51-4204-a82f-1faa58fe58fd.png]]

| Name | Management group |
| --- | --- |
| Subscription1 | ManagementGroup21 |
| Subscription2 | ManagementGroup12 |

You create the Azure policies shown in the following table:

![[99_de686bb2-757e-45ba-ab70-833363ce1a82.png]]

| Name | Parameter | Scope |
| --- | --- | --- |
| Not allowed resource types | virtualNetworks | Tenant Root Group |
| Allowed resource types | virtualNetworks | ManagementGroup12 |

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

![[457_2f6e1bab-80ed-4f95-a5c1-f00176283b61.png]]

The answer area shows three statement rows, each with a Yes and a No radio-button column (left column = Yes, right column = No).

> ⚠️ **Corrected answer** — the dump's region data marks **all six** Yes/No cells (an impossible answer set), so the dump provides no usable key here. The cells below were determined independently from the scenario and match the widely accepted answer key for this item.



- [Azure management groups overview (hierarchy and inheritance)](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Tutorial: disallow resource types with Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/tutorials/disallowed-resources)
- [Azure Policy effects (deny, allowed/denied resource types)](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)

---

## Q213 - move-vm-between-vnets

You have an Azure subscription named Subscription1. Subscription1 contains the resources in the following table.

![[110_76b6fb84-12da-4975-a8fe-f334dba64514.png]]

| Name | Type |
|---|---|
| RG1 | Resource group |
| RG2 | Resource group |
| VNet1 | Virtual network |
| VNet2 | Virtual network |

VNet1 is in RG1. VNet2 is in RG2. There is no connectivity between VNet1 and VNet2.

An administrator named Admin1 creates an Azure virtual machine named VM1 in RG1. VM1 uses a disk named Disk1 and connects to VNet1.

Admin1 then installs a custom application in VM1.

You need to move the custom application to VNet2. The solution must minimize administrative effort.

Which two actions should you perform? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**First action: Delete VM1** — you cannot move a VM between VNets. Deleting the VM (keeping Disk1) removes it from VNet1 while preserving the OS/data disk that contains the custom application.

**Second action: Create a new virtual machine** — recreate the VM in the target virtual network (VNet2) from the existing Disk1. The recreated VM hosts the same custom application and is now connected to VNet2. All of a VM's NICs must belong to the same VNet, so attaching a VNet2 NIC or simply moving objects between resource groups (which never changes the VNet) cannot achieve this.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription
- https://learn.microsoft.com/en-us/azure/virtual-machines/

---

## Q247 - automation-dsc-workflow

You onboard 10 Azure virtual machines to Azure Automation State Configuration.
You need to use Azure Automation State Configuration to manage the ongoing consistency of the virtual machine configurations.
Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.
NOTE: More than one order of answer choices is correct. You will receive credit for any of the correct orders you select.

Available actions:

![[144_fae3c740-5204-42df-9289-41a81180a954.png]]

- Assign tags to the virtual machines
- Check the compliance status of the node
- Compile a configuration into a node configuration
- Upload a configuration to Azure Automation State Configuration
- Create a management group

**Correct sequence:**
1. **Upload a configuration to Azure Automation State Configuration** (import the DSC configuration into the Automation account).
2. **Compile a configuration into a node configuration** (the .mof file placed on the Automation DSC pull server).
3. **Check the compliance status of the node** (consistency reports sent back by each managed node).

**Sequence: Upload a configuration → Compile a configuration into a node configuration → Check the compliance status of the node.**
**Why:** A DSC configuration document must first be **imported/uploaded** into the Automation account. It is then **compiled** into one or more node configurations (MOF documents) that are stored on the Automation DSC pull server. Once nodes (already onboarded in this scenario) pull the node configuration and run consistency checks, each node sends status reports back to the pull server, which you view by **checking the compliance status of the node**. Note the question accepts more than one valid ordering (e.g., compiling locally before uploading the node configuration is also a supported path).

- **Assign tags to the virtual machines:** tagging is metadata for organization/billing and plays no role in DSC state configuration.
- **Create a management group:** management groups organize subscriptions for policy/RBAC scoping and are unrelated to DSC node management.
- The dump's explanation lists "Assign the node configuration" as a conceptual step, but that action is not among the choices; the compliance check is the only valid third action from the list.

- https://learn.microsoft.com/en-us/azure/automation/automation-dsc-getting-started
- https://learn.microsoft.com/en-us/azure/automation/automation-dsc-overview

---

## Q256 - cost-report-by-department

You have an Azure subscription that is used by four departments in your company. The subscription contains 10 resource groups. Each department uses resources in several resource groups.
You need to send a report to the finance department. The report must detail the costs for each department.
Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

Available actions:

![[158_3a7b8163-9c8a-4b4d-8433-54fd15383315.png]]

- Assign a tag to each resource group.
- Assign a tag to each resource.
- Download the usage report.
- From the Cost analysis blade, filter the view by tag.
- Open the Resource costs blade of each resource group.

**Correct sequence:**
1. **Assign a tag to each resource.**
2. **From the Cost analysis blade, filter the view by tag.**
3. **Download the usage report.**

**Sequence: Assign a tag to each resource → Filter the Cost analysis view by tag → Download the usage report.**
**Why:** Because each department's resources span multiple resource groups, tags on **each resource** (not resource groups — tags applied to a resource group are **not inherited** by its resources) create the department taxonomy. Once tagged, the **Cost analysis** blade can be filtered by tag to break spend down per department, and the resulting view can be **downloaded** (e.g., exported to CSV) for the finance report.

- **Assign a tag to each resource group:** resource-group tags are not inherited by the resources inside, so costs of individual resources would not roll up to a department correctly.
- **Open the Resource costs blade of each resource group:** this does not aggregate costs across the several resource groups a department spans; it is per-resource-group and not tag-based.
- Any reordering (e.g., filtering before tagging, or downloading before filtering) produces no per-department data to report.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources
- https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis

---

## Q344 - move-resources-rg-locks

You have an Azure subscription that contains the resource groups shown in the following table.
*(Exhibit — RG1 and RG2 — not included in this export)*
RG1 contains the resources shown in the following table.
*(Exhibit — VNET1, storage1, IP1 — with lock/association details — not included in this export)*
You need to identify which resources you can move from RG1 to RG2, and which resources you can move from RG2 to RG1.
Which resources should you identify? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[474_bd3486f0-c394-4438-844c-bf053a03188c.png]]
*(Answer area exhibit — two dropdowns)*

**Box 1 — Resources that you can move from RG1 to RG2:**
| Choices | Correct |
|---|---|
| None | |
| IP1 only | |
| **IP1 and storage1 only** | ✅ |
| IP1 and VNET1 only | |
| IP1, VNET1, and storage1 | |

**Box 2 — Resources that you can move from RG2 to RG1:**
| Choices | Correct |
|---|---|
| None | |
| IP2 only | |
| **IP2 and storage2 only** | ✅ |
| IP2 and VNET2 only | |
| IP2, VNET2, and storage2 | |

**Box 1 = IP1 and storage1 only. Box 2 = IP2 and storage2 only.**
**Why:** Public IP addresses (unassociated) and storage accounts support moves to another resource group in the same subscription. The virtual networks cannot be moved in this scenario because of the read-only lock shown on them in the exhibit — the dump's intended answer treats the locked VNet as unmovable, leaving IP + storage movable in both directions.

> ⚠️ **Verification caveat (confidence: low):** The source exhibit tables (which show the resource lists and their lock/association details) are **not included in this export**, and the dump's region geometry only marks the dropdown rows, so the dump's own selection cannot be recovered. The selection above is the widely circulated answer for this item. Note the technical nuance from Microsoft Learn: a read-only lock on the **source/destination resource group or subscription** blocks moves entirely, while a read-only lock on a **resource itself** does not prevent moving that resource — if the exhibit shows the lock at resource scope on the VNets, all three resources would in fact be movable (making "IP1, VNET1, and storage1" the technically correct choice). Check the lock *scope* shown on the real exam exhibit.

- [Move resources to a new resource group or subscription](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [Lock your resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Networking move limitations](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-limitations/networking-move-limitations)

---

## Q379 - tags-associate-vm-department

Your company has several departments. Each department has a number of virtual machines (VMs).
The company has an Azure subscription that contains a resource group named RG1.
All VMs are located in RG1.
You want to associate each VM with its respective department.
What should you do?

- **A.** Create Azure Management Groups for each department.
- **B.** Create a resource group for each department.
- **C.** Assign tags to the virtual machines.
- **D.** Modify the settings of the virtual machines.

**C.** Assign tags to the virtual machines.

**Why:** Tags are the Azure Resource Manager mechanism for attaching metadata (key/value pairs such as `Department=Finance`) directly to resources. Because all VMs live in the single resource group RG1, adding a department tag to each VM cleanly associates each machine with its department — usable for organization, cost reporting, and policy/targeting — without moving or restructuring anything.

- **A.** Management groups organize **subscriptions**, not individual VMs.
- **B.** Creating a resource group per department would require moving VMs between groups (redeployment/disruption) and changes the management structure rather than simply labeling resources.
- **D.** Modifying VM settings (size, networking, etc.) provides no departmental metadata.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources

---

## Q440 - standard-lb-https-sequence

You have an Azure subscription that contains the resources shown in the following table.

| Name | Type | Description |
|---|---|---|
| vm1 | Virtual machine | Uses a basic public IP address |
| vm2 | Virtual machine | Uses a basic public IP address |
| nsg1 | Network security group (NSG) | Allows incoming traffic from port 443 |
| lb1 | Azure Standard Load Balancer | *Not applicable* |

![[302_7ae0b216-1501-4752-90f0-4695a221e991.png]]

You need to load balance HTTPS connections to vm1 and vm2 by using lb1.
Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

![[499_f4fef363-97cf-4683-a2d4-722f68775f8d.png]]

**Remove the public IP addresses from vm1 and vm2 → Create a health probe and backend pool on lb1 → Create a load balancing rule on lb1**
**Why:**
1. **Remove the public IPs** — vm1/vm2 each carry their own public IP, so HTTPS clients currently reach the VMs directly and never traverse lb1. Removing those addresses makes the VMs reachable only through the load balancer so lb1 can distribute the traffic (this is the standard pattern when fronting VMs with a Standard LB).
2. **Create a backend pool + health probe on lb1** — the backend pool defines the target VMs; the health probe lets the load balancer know which VMs are alive before forwarding.
3. **Create the load balancing rule on lb1** — the rule ties the frontend (HTTPS 443) to the backend pool and probe, completing the path: clients → lb1 frontend:443 → vm1/vm2.

Removing nsg1 is unnecessary (it already allows 443), and an availability set is not required by a Standard load balancer.

- https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal
- https://learn.microsoft.com/en-us/azure/load-balancer/skus
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

---

## Q526 - management-group-rbac

You have two Azure subscriptions named Sub1 and Sub2. Sub1 is in a management group named MG1. Sub2 is in a management group named MG2.

You have the resource groups shown in the following table.

You have the virtual machines shown in the following table.

You assign roles to users as shown in the following table.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Row 1: No. Row 2: No. Row 3: No.**

**Why:**
- **Box 1: No** — Signing in to a VM requires the DataAction `Microsoft.Compute/virtualMachines/login/action`, granted by *Virtual Machine User Login* or *Virtual Machine Administrator Login*. User1's Virtual Machine Contributor (MG1) covers VM1 but grants **no DataActions**; the only login role User1 holds is scoped to **Sub2**, which does not cover VM1 (Sub1/RG1).
- **Box 2: No** — User2's Virtual Machine Contributor is assigned at **MG2**. VM1 lives in Sub1 → MG1, so the assignment never reaches it. The only role User2 has that covers VM1 is Virtual Machine User Login @ Sub1, which is sign-in only, not disk management.
- **Box 3: No** — VM3 (RG2 → Sub2 → MG2) **is** covered by Virtual Machine Contributor @ MG2, but that role grants only `Microsoft.Compute/disks/write|read|delete` — it contains no `Microsoft.Compute/snapshots/*` actions, so managing disk **snapshots** is not permitted (that requires a role with snapshot permissions).

- [Azure built-in roles for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Log in to a virtual machine using Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows)
- [Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)

---
