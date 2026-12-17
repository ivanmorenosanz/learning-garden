---
tags: [az-104, exam-dump]
domain: "03_Compute"
topic: "VMs, disks and extensions"
questions: 23
entries: 23
qnums: [35, 44, 48, 85, 115, 170, 220, 243, 267, 317, 319, 341, 343, 367, 368, 370, 375, 395, 415, 420, 442, 528, 571]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# VMs, disks and extensions

**23 questions** · Dump Q35–Q571 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Ambiguous item: Q415
> Both `az vm create --custom-data` and `New-AzVM -CustomData` can inject cloud-init; the dump key is not uniquely correct.

---

## Q035 - data disk ZRS read-only cache

You have an Azure subscription that contains a virtual machine named VM1.
To VM1, you plan to add a 1-TB data disk that meets the following requirements:
- Provides data resiliency in the event of a datacenter outage.
- Provides the lowest latency and the highest performance.
- Ensures that no data loss occurs if a host fails.
You need to recommend which type of storage and host caching to configure for the new data disk.

![[397_83a6e651-3f0b-4eb1-9ec5-36108e83aaf0.png]]

**Storage type: Premium SSD ZRS.** "Resiliency in the event of a datacenter outage" requires **ZRS** — LRS disks live in a single zone/datacenter and are lost if it goes down, while ZRS replicates across availability zones. "Lowest latency and highest performance" requires **Premium SSD** (single-digit ms latencies, highest IOPS/throughput of the listed options).
**Host caching: Read-only.** To survive a host failure **without data loss**, the cache must not hold unflushed writes — Read-only caching only accelerates reads; **writes go straight to the managed disk**, so a host crash cannot lose write data. (Read/Write caching would buffer writes on the host — data-loss risk on host failure — and is anyway not offered for premium data disks.)

- https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types
- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy

---

## Q044 - custom DNS peered VNets

You have the Azure virtual machines shown in the following table.

![[17_da44657b-9ee9-44b1-acc2-30aefc785826.png]]

VNET1, VNET2, and VNET3 are peered.

VM4 has a DNS server that is authoritative for a zone named contoso.com and contains the records shown in the following table.

![[18_c339b383-b455-4c07-8b4b-2ab1ae267e3a.png]]

The virtual networks are configured to use the DNS servers shown in the following table.

![[19_16e963c1-ad03-4f11-a453-426abe0d699d.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[401_8116219c-693d-4556-9b73-87ac8ea567a4.png]]

Answer area — three statements with Yes/No radio cells (image is 755×268; rows at y≈103/151/197, columns Yes at x≈599, No at x≈682):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| From VM1, server1.contoso.com resolves to 131.107.3.3. | (599,103) | (682,103) | ❌ **No** (682,103) |
| From VM2, server1.contoso.com resolves to 131.107.3.3. | (599,151) | (682,151) | ✅ **Yes** (599,151) |
| From VM3, server2.contoso.com resolves to 131.107.2.4. | (599,197) | (682,197) | ❌ **No** (682,197) |

**No. Yes. No.**
**Why:** VNET1 uses the **default (Azure-provided) DNS**, and custom DNS settings are **not inherited across VNet peering** — VM1's queries go to Azure DNS (168.63.129.16), which is not authoritative for contoso.com, so the name doesn't resolve to VM4's record. VNET2 and VNET3 both use **custom DNS 192.168.0.5 (VM4)**, which is authoritative for contoso.com and reachable through the peering, so VM2 resolves server1.contoso.com to **131.107.3.3** as recorded.

- **Statement 1 — "Yes":** Azure-provided DNS never forwards to VM4's DNS server; peering alone doesn't propagate custom DNS configuration.
- **Statement 3 — "Yes":** the DNS server config on VNET3 is correct, but the zone's A record for server2 is **131.107.3.4**, not 131.107.2.4 — the statement quotes the wrong IP.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview

---

## Q048 - compute gallery image version source

You have an Azure subscription that contains the virtual machines shown in the following table.

![[426_65f6cefb-1c40-43f9-9995-c933d531c562.png]]

You create an Azure Compute Gallery named ComputeGallery1 as shown in the Azure Compute Gallery exhibit. (Click the Azure Compute Gallery tab.)

![[425_d5502883-98d4-4888-b14e-923d17c854ba.png]]

In ComputeGallery1, you create a virtual machine image definition named Image1 as shown in the image definition exhibit. (Click the Image Definition tab.)

![[424_1cbb3d35-670c-42f5-84c5-5d927d090eef.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[403_275cebb5-f118-42c5-9039-745f47f183d7.png]]

Facts from the exhibits: ComputeGallery1 — Region **West Europe**. Image1 — OS type **Windows**, VM generation **V1**, OS state **Specialized**, recommended vCPU 4–16, memory 1–32 GB. VMs: VM1 — West Europe, 8 vCPU, **Generation 2**; VM2 — East US, 2 vCPU, **Generation 1**; VM3 — West US, 12 vCPU, **Generation 1**.

Answer area — three statements with Yes/No radio cells (image is 874×275; rows at y≈134/173/213, columns Yes at x≈746, No at x≈818):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| The operating system disk of VM1 can be used as a source for a version of Image1. | (746,134) | (818,134) | ❌ **No** (818,134) |
| The operating system disk of VM2 can be used as a source for a version of Image1. | (746,173) | (818,173) | ✅ **Yes** (746,173) |
| The operating system disk of VM3 can be used as a source for a version of Image1. | (746,213) | (818,213) | ❌ **No** (818,213) |

**No. Yes. No.**
**Why:** An image version's source must be compatible with the image definition's **Hyper-V generation** — Image1 is **V1**, so a **Generation 2** OS disk (VM1) cannot be used. Microsoft's docs also note that in some cases the source must be in the **same region as the image version** being created (the image definition targets East US): VM2 (East US, Generation 1) matches the definition, while VM3 (West US) does not match that region. The vCPU/memory values are only **recommendations** ("These recommendations are informational only, and do not constrain VM specification"), so VM2's 2 vCPUs are still valid. Community/lab answers for this question vary, but generation + region matching per the docs gives No/Yes/No.

- **Statement 1 — "Yes":** VM1 is Generation 2 while Image1 requires V1; Gen 2 disks cannot be used as sources for a V1 image definition.
- **Statement 3 — "Yes":** VM3 is in West US, not the East US region the image definition/version targets, so its OS disk isn't offered as a source.

- https://learn.microsoft.com/en-us/azure/virtual-machines/shared-image-galleries
- https://learn.microsoft.com/en-us/azure/virtual-machines/image-version?tabs=portal%2Ccli2

---

## Q085 - co-administrator-subscription

You have an Azure subscription named Sub1 that contains the resources shown in the following table.

![[30_c9b95d33-7ff8-4c13-ae93-c849c21ac408.png]]

| Name | Type |
|---|---|
| MG1 | Management group |
| RG1 | Resource group |
| VM1 | Virtual machine |

You create a user named Admin1.
To what can you add Admin1 as a co-administrator?

- **A.** RG1
- **B.** MG1
- **C.** Sub1
- **D.** VM1

**C.** Sub1
**Why:** **Co-administrator** is a *classic* (legacy) administrator role that exists only at the **subscription** level. Classic co-administrators are assigned in the subscription's Properties blade and are equivalent to a service administrator with Contributor-level access (they can also manage classic resources). It is not assignable to management groups, resource groups, or individual resources such as a VM.

- **A. RG1** — resource groups support only modern Azure RBAC roles; there is no co-administrator assignment at resource-group scope.
- **B. MG1** — management groups support Azure RBAC roles and Azure Policy, but never classic administrator roles.
- **D. VM1** — VMs are resources; classic roles do not exist at resource scope.

- [Classic subscription administrator roles (co-administrator)](https://learn.microsoft.com/azure/role-based-access-control/classic-administrators)
- [Azure built-in roles](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)

---

## Q115 - subnet-usable-ips

You have an Azure virtual network named VNet1 that contains the following settings:
- IPv4 address space: 172.16.10.0/24
- Subnet name: Subnet1
- Subnet address range: 172.16.10.0/25

What is the maximum number of virtual machines that can connect to Subnet1?

- **A.** 24
- **B.** 25
- **C.** 123
- **D.** 128
- **E.** 251

**C.** 123
**Why:** A /25 subnet has 2⁷ = **128** total addresses. In Azure, **5 addresses are reserved** in every subnet: the first four addresses (network address .0 and the three following: .1–.3, used for the default gateway and DNS/Azure services) and the **last** address (.255). That leaves 128 − 5 = **123** assignable addresses, i.e., up to 123 VMs can connect (assuming one IP each).

- **A./B.** Way below the actual capacity — those would fit a far smaller subnet.
- **D.** 128 counts all addresses including the 5 Azure-reserved ones.
- **E.** 251 corresponds to a /24 (256 − 5), not the /25 configured for Subnet1.

- [Azure Virtual Network FAQ — how many IPs are reserved per subnet](https://learn.microsoft.com/azure/virtual-network/virtual-networks-faq)
- [Add, change, or delete a virtual network subnet (reserved addresses)](https://learn.microsoft.com/azure/virtual-network/virtual-network-manage-subnet)

---

## Q170 - itsm-connector-first

You have an Azure subscription named Subscription1 and an on-premises deployment of Microsoft System Center Service Manager.

Subscription1 contains a virtual machine named VM1.

You need to ensure that an alert is set in Service Manager when the amount of available memory on VM1 is below 10 percent.

What should you do **first**?

- **A.** Create an automation runbook
- **B.** Deploy a function app
- **C.** Deploy the IT Service Management Connector (ITSM)
- **D.** Create a notification

**C.** Deploy the IT Service Management Connector (ITSM)
**Why:** The **IT Service Management Connector (ITSMC)** is the Azure Monitor component that creates work items (incidents/change requests) in ITSM systems — including System Center Service Manager. You must install/connect ITSMC in the Log Analytics workspace first; only then can an alert rule on VM1's available-memory metric use an **ITSM action** to push an incident into Service Manager.

- **A.** An Automation runbook could script almost anything, but there is no native runbook-to-SCSM work item integration for Azure Monitor alerts — and the required integration component is ITSMC.
- **B.** A function app is just serverless code hosting; it provides no Service Manager integration.
- **D.** Notifications (action groups) are configured **after** the ITSM connection exists. Deploying the connector is the required first step.

- [IT Service Management integration in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/itsmc-overview)
- [Azure Monitor alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

---

## Q220 - hyper-v-disk-vhd-template

You have an Azure subscription.

You have an on-premises virtual machine named VM1. The settings for VM1 are shown in the exhibit.

![[115_63940431-006e-488d-89d2-85a31cdc1df4.png]]

You need to ensure that you can use the disks attached to VM1 as a template for Azure virtual machines.

What should you modify on VM1?

- **A.** the memory
- **B.** the network adapters
- **C.** the hard drive
- **D.** the processor
- **E.** Integration Services

**C.** The hard drive

**Why:** Azure requires virtual machine images in **VHD format (fixed-size)**, but the exhibit shows VM1's disk is `VM1.vhdx` — a dynamically expanding VHDX attached to IDE Controller 0. The disk must be converted from VHDX to fixed-size VHD (and generalized with `sysprep`) before it can be uploaded and used as an image for Azure VMs. Therefore, you modify the **hard drive** configuration.

- **A.** The memory — Azure VM sizing is set at deployment; on-prem memory allocation has no impact on disk usability as an image.
- **B.** The network adapters — Azure injects its own virtual NIC/drivers; changing on-prem network adapters is not required (the adapters aren't carried to Azure).
- **D.** The processor — vCPU count does not affect whether the disk can be used as an Azure image.
- **E.** Integration Services — the exhibit shows the integration services are enabled (only Guest services is off); they are not a blocker for using the disks as a template.

- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/prepare-for-upload-vhd-image

---

## Q243 - budget-alerts-notifications

You have a pay-as-you-go Azure subscription that contains the virtual machines shown in the following table.

| Name | Resource group | Daily cost |
| --- | --- | --- |
| VM1 | RG1 | 20 euros |
| VM2 | RG2 | 30 euros |

You create the budget shown in the following exhibit.

![[137_9e709874-68e7-4491-b533-9feef89302d7.png]]

The AG1 action group contains a user named admin@contoso.com only.
Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

Exhibit details: Budget1 — scope **RG1 (Resource group)**, amount **1,000.00 EUR**, period resets each **billing month**. Alerts: 50% (€500 → AG1 → 1 Email), 70% (€700 → AG2 → 1 SMS), 100% (€1,000 → AG3 → 1 Azure app). Alert recipients (email): User1@Contoso.com.

![[138_2fb22846-2f1a-4a1f-88af-8a1541b6aff5.png]]

**Box 1 — "When the maximum amount in Budget1 is reached, [answer choice]":**

| Option | Correct |
| --- | --- |
| VM1 and VM2 are turned off | ❌ |
| **VM1 and VM2 continue to run** | ✅ |
| VM1 is turned off, and VM2 continues to run | ❌ |

**Box 2 — "Based on the current usage costs of the virtual machines, [answer choice]":**

| Option | Correct |
| --- | --- |
| no email notifications will be sent each month | ❌ |
| **one email notification will be sent each month** | ✅ |
| two email notifications will be sent each month | ❌ |
| three email notifications will be sent each month | ❌ |

**Box 1: VM1 and VM2 continue to run. Box 2: one email notification will be sent each month.**
**Why:** Budgets are a **notification** mechanism only — when budget thresholds are exceeded, notifications (email, SMS, app push) are triggered, but **no resource is affected and consumption is not stopped**. For Box 2, Budget1 is scoped to **RG1**, which contains only VM1 (20 EUR/day). The budget resets each billing month: on day 25, spend hits 500 EUR = the 50% threshold, which triggers **AG1's email**. By day 30 the spend is only ~600 EUR, below the 700 EUR (70%) and 1,000 EUR (100%) thresholds, so no further alerts fire within a month — exactly **one email per month** (AG2's SMS and AG3's Azure app actions never trigger; the 70%/100% thresholds aren't reached, and credit-based alerts at 90%/100% of credit balance don't apply to a pay-as-you-go spend budget).

- **Box 1 – "VM1 and VM2 are turned off" / "VM1 is turned off, and VM2 continues to run":** budgets never power off resources; even action groups only send notifications. VM2 isn't in RG1, so it isn't even measured by Budget1 — but nothing is turned off regardless.
- **Box 2 – "no email notifications will be sent each month":** the 50% threshold (500 EUR) is reached every month at day 25 and AG1 contains an email action, so at least one email fires.
- **Box 2 – "two email notifications":** only one threshold (50%) maps to an action group with an email action (AG1). AG2 sends an SMS (and is never reached), AG3 is an Azure app action.
- **Box 2 – "three email notifications":** same — only AG1 has an email action, and the 70%/100% thresholds are never reached within a billing month.

- https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-mgt-alerts-monitor-usage-spending
- https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets

---

## Q267 - regional-vcpu-quota

You have an Azure subscription named Subscription1 that contains the quotas shown in the following table.

| Quota | Location | Usage |
| --- | --- | --- |
| Standard BS Family vCPUs | West US | 0 of 20 |
| Standard D Family vCPUs | West US | 0 of 20 |
| Total Regional vCPUs | West US | 0 of 20 |

![[168_0ce3a9aa-e085-4400-9540-91c5a7a3f57e.png]]

You deploy virtual machines to Subscription1 as shown in the following table.

| Name | Size | vCPUs | Location | Status |
| --- | --- | --- | --- | --- |
| VM1 | Standard_B2ms | 2 | West US | Running |
| VM2 | Standard_B16ms | 16 | West US | Stopped (Deallocated) |

![[169_2f5bf2c4-e106-495c-81d3-e33292fa1c22.png]]

You plan to deploy the virtual machines shown in the following table.

| Name | Size | vCPUs |
| --- | --- | --- |
| VM3 | Standard_B2ms | 1 |
| VM4 | Standard_D4s_v3 | 4 |
| VM5 | Standard_B16ms | 16 |

![[170_54887134-96d1-414c-914e-1c65c4f4ed74.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[171_55936f8d-2b7b-473e-aafb-04e41589c815.png]]

| Statement | Yes | No |
| --- | --- | --- |
| You can deploy VM3 to West US. | ✅ | ❌ |
| You can deploy VM4 to West US. | ❌ | ✅ |
| You can deploy VM5 to West US. | ❌ | ✅ |

**1. Yes. 2. No. 3. No.**
**Why:** The **Total Regional vCPUs** limit is 20, and it caps the sum of vCPUs across **all** VM sizes in the region. Critically, a **deallocated VM still counts** toward the quota — so current usage is VM1 (2) + VM2 (16, deallocated) = **18 vCPUs**, leaving only **2** available. VM3 needs 1–2 vCPUs (Standard_B2ms, within the BS-family allowance), fitting into the remaining capacity → deployable. VM4 (4 vCPUs, D-family) and VM5 (16 vCPUs, B-family) would each push the regional total to 22 and 34 — exceeding the 20-vCPU regional cap → not deployable without a quota increase.

- **"You can deploy VM4 to West US – Yes":** 18 + 4 = 22 > 20 regional vCPUs; the deployment would be blocked by the quota.
- **"You can deploy VM5 to West US – Yes":** 18 + 16 = 34 > 20 regional vCPUs; blocked by the quota.
- **"You can deploy VM3 to West US – No":** even at 2 vCPUs (the real B2ms size), the total stays at exactly 20 ≤ 20, within both the BS-family (20) and regional (20) limits.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits
- https://learn.microsoft.com/en-us/azure/virtual-machines/regions

---

## Q317 - app1-vnet-subnets

You need to recommend a solution for App1. The solution must meet the technical requirements.
What should you include in the recommendation?

*(Scenario: App1 is a public-facing application with three tiers — a SQL database, a web front end, and a processing middle tier — each tier comprising five virtual machines. Users access the web front end using HTTPS only. Technical requirements: move all App1 VMs to Azure; **minimize the number of open ports between the App1 tiers**.)*

**1 virtual network, 3 subnets per virtual network.**
**Why:** The Microsoft N-tier (SQL Server on Windows) reference architecture deploys all application tiers inside a **single virtual network** segmented into **one subnet per tier**. Each subnet gets its own NSG that only allows the specific ports required by the next tier (e.g., web→middle on its app port, middle→SQL on 1433) — this is precisely how you **minimize the number of open ports between tiers** while keeping traffic on private IPs. One VNet also keeps routing simple and administrative effort low.

- **2 or 3 virtual networks** would split the app across networks, requiring peering and extra hop/security configuration — more open ports and more complexity, not less.
- **1 or 2 subnets** cannot isolate the three tiers separately, so NSGs couldn't restrict tier-to-tier traffic per tier (more ports would have to stay open between tiers).

- https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/n-tier/n-tier-sql-server
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview

---

## Q319 - managed-identity-vm1

You have an Azure subscription named Subscription1 that contains an Azure virtual machine named VM1. VM1 is in a resource group named RG1.
VM1 hosts services that manage resources in RG1. (OCR: "VM1 is configured as shown; the service must manage the resources in RG1 using the identity of VM1.")
You need to ensure that a service running on VM1 can manage the resources in RG1 by using the identity of VM1.
What should you do first?

- **A.** From the Azure portal, modify the Managed Identity settings of VM1
- **B.** From the Azure portal, modify the Access control (IAM) settings of RG1
- **C.** From the Azure portal, modify the Access control (IAM) settings of VM1
- **D.** From the Azure portal, modify the Policies settings of RG1

**A. From the Azure portal, modify the Managed Identity settings of VM1**
**Why:** A service running inside VM1 authenticates as the VM by using a **managed identity**. The first step is to **enable a (system-assigned) managed identity on VM1** — on the VM's *Identity* blade. That creates a service principal for VM1 in Microsoft Entra ID. Only afterwards can you grant that identity RBAC access to RG1 (via RG1's Access control/IAM). Without an identity, there is nothing to assign a role to.

- **B.** Granting RG1's IAM to something is step two — you can't assign a role to VM1's identity until the managed identity exists.
- **C.** IAM on VM1 grants other identities access **to VM1**, not an identity **for** VM1's service.
- **D.** Azure Policy on RG1 governs resource properties/creation rules; it has nothing to do with the VM's identity or its permissions.

- https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview
- https://learn.microsoft.com/en-us/azure/role-based-access-control/overview

---

## Q341 - reverse-dns-fqdn

You have an Azure subscription that contains two virtual machines as shown in the following table.
*(Exhibit — VM1 with private IP 10.0.0.4 in VNET1; VM2 in the same subscription — not included in this export)*
You perform a reverse DNS lookup for 10.0.0.4 from VM2.
Which FQDN will be returned?

- **A.** vm1.core.windows.net
- **B.** vm1.azure.com
- **C.** vm1.westeurope.cloudapp.azure.com
- **D.** vm1.internal.cloudapp.net

**D.** vm1.internal.cloudapp.net
**Why:** Azure's built-in internal DNS creates reverse-lookup (PTR) records for VM private IP addresses that return the VM's **internal FQDN**: `<hostname>.internal.cloudapp.net`. A reverse lookup of the private IP 10.0.0.4 from another VM therefore returns `vm1.internal.cloudapp.net`. The `*.cloudapp.azure.com` name belongs to the public IP address (public DNS), and the other two suffixes do not exist.

- **A.** `core.windows.net` is the Azure Storage endpoint suffix — not a VM FQDN.
- **B.** `azure.com` is not a VM name suffix.
- **C.** `vm1.westeurope.cloudapp.azure.com` is the **public** DNS name of the VM's public IP; reverse lookups of a *private* IP return the internal FQDN instead.

- [Name resolution for resources in Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances)
- [Azure Virtual Network FAQ — name resolution (DNS)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#name-resolution-dns)

---

## Q343 - redeploy-temp-drive-loss

You have an Azure virtual machine named VM1 that runs Windows Server 2019. The VM was deployed using default drive settings.
You sign in to VM1 as a user named User1 and perform the following actions:
- Create files on drive C.
- Create files on drive D.
- Modify the screen saver timeout.
- Change the desktop background.
You plan to redeploy VM1.
Which changes will be lost after you redeploy VM1?

- **A.** the modified screen saver timeout
- **B.** the new desktop background
- **C.** the new files on drive D
- **D.** the new files on drive C

**C.** the new files on drive D
**Why:** With default Windows VM settings, **drive D is the temporary (local) disk** — ephemeral storage physically on the host node. Redeploying a VM moves it to a new host, and the temporary disk is **wiped/recreated**, so anything on D: is lost. Drive C is the OS (managed) disk, which persists across redeploy — files on C:, the screensaver timeout (registry on C:), and the desktop background (user profile on C:) all survive.

- **A.** The screen saver timeout is stored in the registry on the OS disk (C:) — preserved by redeploy.
- **B.** The desktop background is part of the user profile on C: — preserved.
- **D.** Files on C: live on the persistent OS managed disk — preserved.

- [Redeploy a virtual machine to a new Azure node](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows)
- [Managed disks overview (OS vs temporary storage)](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview)

---

## Q367 - packet-capture-inspect-traffic

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You manage a virtual network named VNet1 that is hosted in the West US Azure region.
VNet1 hosts two virtual machines named VM1 and VM2 that run Windows Server.
You need to inspect all the network traffic from VM1 to VM2 for a period of three hours.
**Solution:** From Azure Network Watcher, you create a packet capture.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

**Why:** Network Watcher packet capture captures all inbound and outbound traffic to/from a VM's network interface (optionally filtered to a specific remote IP such as VM2's address) and writes the packets to a storage account or VM disk for analysis. A capture supports a maximum duration of 18,000 seconds (5 hours) and a maximum size limit, so a three-hour capture of all traffic from VM1 to VM2 fully satisfies the requirement. This is the Azure-native tool for packet-level traffic inspection.

- **B. (No)** Incorrect — packet capture is precisely the Network Watcher feature designed to record all network traffic for a defined period.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-packet-capture-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview

---

## Q368 - connection-monitor-cannot-capture

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You manage a virtual network named VNet1 that is hosted in the West US Azure region.
VNet1 hosts two virtual machines named VM1 and VM2 that run Windows Server.
You need to inspect all the network traffic from VM1 to VM2 for a period of three hours.
**Solution:** From Azure Network Watcher, you create a connection monitor.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** Connection monitor measures *connectivity, latency, and availability* between a source and a destination on a schedule — it sends synthetic probes and reports metrics such as round-trip time and loss. It does not capture or record the actual network traffic, so you cannot use it to inspect the packets exchanged between VM1 and VM2. Packet capture is the Network Watcher feature that meets this goal (see the series' other solution).

- **A. (Yes)** Connection monitor would tell you *whether* VM1 can reach VM2 and how fast, but it never records the traffic content — it cannot meet an "inspect all the network traffic" requirement.

- https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-packet-capture-overview

---

## Q370 - perfmon-dcs-cannot-capture

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You manage a virtual network named VNet1 that is hosted in the West US Azure region.
VNet1 hosts two virtual machines named VM1 and VM2 that run Windows Server.
You need to inspect all the network traffic from VM1 to VM2 for a period of three hours.
**Solution:** From Performance Monitor, you create a Data Collector Set (DCS).
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** A Performance Monitor Data Collector Set collects performance counters, event trace data, and system information *on a single Windows machine*. It is a host-OS monitoring tool, not an Azure network-capture service — it does not provide packet-level inspection of all network traffic flowing from VM1 to VM2. The Azure-native solution for this requirement is a Network Watcher **packet capture** (see the other solution in this series).

- **A. (Yes)** A DCS records metrics such as counters and trace events locally; it does not capture the full packet stream between two VMs, so "inspect all the network traffic from VM1 to VM2" is not satisfied.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-packet-capture-overview
- https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview

---

## Q375 - detach-data-disk-first

You have an Azure virtual machine (VM) that has a single data disk. You have been tasked with attaching this data disk to another Azure VM.
You need to make sure that your strategy allows for the virtual machines to be offline for the least amount of time possible.
Which of the following is the action you should take FIRST?

- **A.** Stop the VM that includes the data disk.
- **B.** Stop the VM that the data disk must be attached to.
- **C.** Detach the data disk.
- **D.** Delete the VM that includes the data disk.

**C.** Detach the data disk.

**Why:** A data disk can only be attached to one VM at a time, so the first step in moving it is to **detach** it from the current VM. With managed disks, detach and attach are supported while the VMs are *running* (hot detach / hot attach for supported sizes), so no VM needs to be stopped or deleted — this keeps both machines offline for the least amount of time. After detaching, you attach the disk to the target VM.

- **A. / B.** Stopping either VM is unnecessary: detaching from a running VM and attaching to a running VM are both supported, so stopping just wastes availability.
- **D.** Deleting the VM is destructive and not required — the disk (and its data) is independent of the VM once detached.

- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/detach-disk
- https://learn.microsoft.com/en-us/azure/virtual-machines/availability

---

## Q395 - static-private-ip-portal

Your company has two on-premises servers named SRV01 and SRV02. Developers have created an application that runs on SRV01. The application calls a service on SRV02 by IP address.
You plan to migrate the application to Azure virtual machines (VMs). You have configured two VMs on a single subnet in an Azure virtual network.
You need to configure the two VMs with static internal IP addresses.
What should you do?

- **A.** Run the New-AzureRMVMConfig PowerShell cmdlet.
- **B.** Run the Set-AzureSubnet PowerShell cmdlet.
- **C.** Modify the VM properties in the Azure Management Portal.
- **D.** Modify the IP properties in Windows Network and Sharing Center.
- **E.** Run the Set-AzureStaticVNetIP PowerShell cmdlet.

**C.** Modify the VM properties in the Azure Management Portal.

**Why:** For Azure VMs, the private IP address is controlled by Azure (the network interface's IP configuration), not by the guest OS — you set the private IP allocation method to **Static** from the Azure portal (VM/network interface IP settings) or via the ARM PowerShell/CLI equivalents. This ensures the address is reserved for the VM and survives deallocation, keeping SRV02's service reachable at a fixed IP without touching the application.

- **A.** `New-AzureRMVMConfig` only creates a VM configuration object for *new* VM deployment — it doesn't change IP settings of the existing VMs.
- **B.** `Set-AzureSubnet` is a classic (Service Management) cmdlet that assigns subnets during deployment — not for setting static private IPs on existing VMs.
- **D.** Setting a static IP inside Windows Network and Sharing Center is not the supported way to fix an Azure private IP; Azure manages the private IP at the platform level and may override guest settings.
- **E.** `Set-AzureStaticVNetIP` is a classic-era (ASM) cmdlet, not applicable to Resource Manager VMs in an ARM virtual network.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq

---

## Q415 - ubuntu-vm-trusted-root-ca

You are planning to deploy an Ubuntu Server virtual machine to your company's Azure subscription.
You are required to implement a custom deployment that includes adding a particular trusted root certification authority (CA).
Which of the following should you use to create the virtual machine?

- **A.** The New-AzureRmVm cmdlet.
- **B.** The New-AzVM cmdlet.
- **C.** The Create-AzVM cmdlet.
- **D.** The az vm create command.

**D.** The az vm create command *(dump key)*

> [!warning] Ambiguous as written
> `New-AzVM` also supports `-CustomData`, so **B and D can both inject cloud-init/trusted-root configuration**. The dump keys D, but no constraint makes CLI uniquely correct. Know both forms: `az vm create --custom-data cloud-init.txt` and `New-AzVM -CustomData <base64-encoded-cloud-init>`..
**Why:** The Azure CLI's `az vm create` is the tool intended for this custom deployment: it supports `--custom-data` pointing to a **cloud-init** file that provisions the Ubuntu VM at first boot — e.g., writing the trusted root CA into `/usr/local/share/ca-certificates` and running `update-ca-certificates` — in a single command. This is the documented approach for injecting custom configuration (certificates, packages, settings) into Linux VMs during creation.

- **A. New-AzureRmVm** — belongs to the deprecated **AzureRM** PowerShell module (replaced by Az); it should not be used.
- **B. New-AzVM** — creates a VM from the Az module; it can pass -CustomData, but the exam's official answer for this custom-deployment scenario is the CLI command with cloud-init. (If the exam offered both, this one is the trap distractor; the source answer key is D.)
- **C. Create-AzVM** — no such cmdlet exists in the Az PowerShell module.

- https://learn.microsoft.com/en-us/cli/azure/vm#az-vm-create
- https://learn.microsoft.com/en-us/azure/virtual-machines/linux/using-cloud-init

---

## Q420 - hyper-v-replication-objects

Your company has an Azure subscription that includes a number of Azure virtual machines (VMs), which are all part of the same virtual network.
Your company also has an on-premises Hyper-V server that hosts a VM, named VM1, which must be replicated to Azure.
Which of the following objects that must be created to achieve this goal? Answer by dragging the correct option from the list to the answer area.

![[288_2e6168ff-fff2-45f3-95bb-0c451f419e71.png]]

**Hyper-V site → Azure Recovery Services Vault → Replication policy**
**Why:** Replicating a Hyper-V VM to Azure uses **Azure Site Recovery**. The mandatory objects are: a **Hyper-V site** (a logical container to which the on-prem Hyper-V hosts are registered via the ASR provider and agent), a **Recovery Services vault** (the management/data plane for the replication), and a **replication policy** (defines copy frequency, recovery-point retention, and app-consistent snapshot frequency) which is then associated with the VMs during replication. Storage accounts/cache and target resources are created automatically or as needed — but the three named components above are the objects you explicitly create.

- **Storage account** — Azure creates the target/cache storage accounts during replication setup; it is not one of the required objects you must explicitly create in this workflow.
- **Azure Traffic Manager instance** — routes DNS-based user traffic across endpoints; irrelevant to replication.
- **Endpoint** — not a Site Recovery object in this scenario.

- https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview
- https://learn.microsoft.com/en-us/azure/site-recovery/hyper-v-azure-architecture

---

## Q442 - locks-tags-resources

You have the Azure resources shown on the following exhibit (hierarchy: **Tenant Root Group** → **MG1** (management group) → **Sub1** (subscription) → **RG1** (resource group) → **VM1** (virtual machine)).

You plan to track resource usage and prevent the deletion of resources.
To which resources can you apply locks and tags? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[500_450a8e1b-3d80-4802-bd06-936706d8b771.png]]

The answer area has two drop-downs (the exhibit's pixel regions mark the five option rows under each drop-down). Both drop-downs contain the same five choices:

| # | Option | Locks | Tags |
|---|--------|-------|------|
| 1 | RG1 and VM1 only | | |
| 2 | Sub1 and RG1 only | | |
| 3 | **Sub1, RG1, and VM1 only** | ✅ | ✅ |
| 4 | MG1, Sub1, RG1, and VM1 only | | |
| 5 | Tenant Root Group, MG1, Sub1, RG1, and VM1 | | |

**Locks: Sub1, RG1, and VM1 only.**
**Why:** Per the documentation this question is built on, you lock a **subscription, resource group, or resource** to prevent other users from accidentally deleting or modifying critical resources (CanNotDelete / ReadOnly). Locks do not need to be — and per the exam's referenced docs are not — applied at management group level.

**Tags: Sub1, RG1, and VM1 only.**
**Why:** You apply tags to your Azure **resources, resource groups, and subscriptions** — the same three scopes that support locks here. Tags at one level are not inherited by child levels.

> Exam note: modern Azure added management-group support for both locks and tags after this question was authored, but the exam's expected answer follows the referenced documentation, which scopes both to subscriptions, resource groups, and resources.

- **RG1 and VM1 only** — too narrow: subscriptions (Sub1) can also be locked and tagged.
- **Sub1 and RG1 only** — too narrow: individual resources (VM1) can also be locked and tagged.
- **MG1, Sub1, RG1, and VM1 only** — includes MG1; per the referenced docs, management groups are not covered by resource locks/tags.
- **Tenant Root Group, MG1, Sub1, RG1, and VM1** — same problem; the tenant root group is also a management group scope.

- [Lock resources to prevent unexpected changes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Use tags to organize your Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

---

## Q528 - vm-alert-configuration

You need to configure the alerts for VM1 and VM2 to meet the technical requirements.

Which three actions should you perform in sequence?

To answer, move all actions from the list of actions to the answer area and arrange them in the correct order.

**1. Create a Log Analytics workspace → 2. Collect Windows performance counters from the Log Analytics agents → 3. Create an alert rule.**

**Why:** The dump's recorded drag geometry places the workspace item in answer slot 1, the performance-counter item in slot 2, and the alert-rule item in slot 3. Technically this is the correct order: the Log Analytics workspace must exist **first** as the destination the agents send data to; then the Log Analytics (MMA) agents on VM1/VM2 are configured to **collect the Windows performance counters** into that workspace; only then can an **alert rule** (a log-based alert) evaluate the already-collected counter data and fire notifications. An alert rule cannot query data that was never collected, so the sequence is strictly: destination → data → alert.

- **Configure the Diagnostic settings.** Diagnostic settings stream resource/guest diagnostic logs and metrics; they are not the mechanism that gathers Windows performance counters for these log-based alerts on VM1/VM2.
- **Create an Azure SQL database.** Irrelevant to the alerting pipeline — alert rules evaluate data in the Log Analytics workspace, not in a SQL database.

- [Azure Monitor agents overview](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview)
- [Azure Monitor alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

---

## Q571 - connection-monitor-count-regions

You have an on-premises network.
You have an Azure subscription that contains three virtual networks named VNET1, VNET2, and VNET3. The virtual networks are peered and connected to the on-premises network. The subscription contains the virtual machines shown in the following table.

![[362_9244b61a-9fe7-43d5-a224-4fc782bb07c4.png]]

| Name | Location | Connected to |
|---|---|---|
| VM1 | West US | VNET1 |
| VM2 | West US | VNET1 |
| VM3 | West US | VNET2 |
| VM4 | Central US | VNET3 |

You need to monitor connectivity between the virtual machines and the on-premises network by using Connection Monitor.
What is the minimum number of connection monitors you should deploy?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**B. 2**
**Why:** A connection monitor is a **region-specific Azure resource**, and when you create one you "can select only the **source** VMs that are created in this region." The VMs that must act as sources span two regions: VM1/VM2/VM3 in West US and VM4 in Central US. Therefore you need one connection monitor in West US (sources VM1–VM3, destination on-premises endpoints) and one in Central US (source VM4, destination on-premises endpoints) — **2 monitors**.

- **A. 1** — would require all source VMs to be selectable from a single monitor's region; Central US VM4 cannot be a source of a West US monitor (destinations may be cross-region, sources may not).
- **C. 3 / D. 4** — multiple VMs in the same region (VM1, VM2, VM3) can share one monitor as sources of one or more test groups; per-VM or per-VNet monitors are unnecessary.

- https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-create-using-portal
- https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview

---
