---
tags: [az-104, exam-dump]
domain: "02_Storage"
topic: "Storage accounts and redundancy"
questions: 29
entries: 29
qnums: [19, 22, 65, 67, 82, 83, 84, 95, 101, 117, 120, 134, 218, 234, 306, 307, 330, 361, 364, 373, 392, 473, 482, 519, 535, 555, 556, 570, 585]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Storage accounts and redundancy

**29 questions** · Dump Q19–Q585 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q019 - move VM across subscriptions

You have two Azure subscriptions named Sub1 and Sub2.
Sub1 contains a virtual machine named VM1 and a storage account named storage1.
VM1 is associated to the resources shown in the following table.

![[10_9a8dc7da-d450-4383-a448-7017465e73fa.png]]

| Name | Type |
| --- | --- |
| Disk1 | Operating system disk |
| NetInt1 | Network interface |
| VNet1 | Virtual network |

You need to move VM1 to Sub2.
Which resources should you move to Sub2?

- **A.** VM1, Disk1, and NetInt1 only
- **B.** VM1, Disk1, and VNet1 only
- **C.** VM1, Disk1, and storage1 only
- **D.** VM1, Disk1, NetInt1, and VNet1

**D.** VM1, Disk1, NetInt1, and VNet1
**Why:** Moving a VM to a new subscription is only possible if the VM and all its dependent resources move together — the VM itself, its **managed disks (Disk1)**, its **network interface (NetInt1)**, and the **virtual network (VNet1)** it is attached to. A VM cannot reference a NIC/VNet that lives in another subscription, so the whole dependency chain must be included in the same move. storage1 is unrelated to VM1 (not associated to it) and can stay in Sub1.

- **A.** Leaves VNet1 behind — the VM/NIC can't be attached to a VNet in a different subscription; the move validation fails.
- **B.** Leaves NetInt1 behind — the NIC is a hard dependency of the VM and must move with it.
- **C.** Omits NetInt1 and VNet1, and drags in storage1, which has no association with VM1.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription
- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/move-resources-preflight-checklist
- https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/move-vm-resources-faq

---

## Q022 - storage routing tier encryption type

You have an Azure subscription that has offices in the East US and West US Azure regions.
You plan to create the storage account shown in the following exhibit.

![[11_950dcbdc-ff61-4d7f-8288-83fff213bc41.png]]

Exhibit summary (Create a storage account): Location **eastus**, Storage account name **adatum22**, Performance **Premium**, Premium account type **File shares**, Replication **ZRS**; Networking: Network connectivity **Public endpoint (all networks)**, Default routing tier **Microsoft network routing**, Endpoint type **Standard**; Encryption: Encryption type **Microsoft-managed keys (MMK)**, Enable support for customer-managed keys **Blobs and files only**, Enable infrastructure encryption **Disabled**.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[391_fe230f48-fe17-4017-8fb8-33c85d12fcd4.png]]

**Statement 1: Default routing tier.** The routing preference decides whether client traffic to the account's public endpoint travels over the Microsoft global network or is handed off to the transit ISP. Switching **Microsoft network routing → Internet routing** is the cost-optimized option — egress data transfer is priced differently per routing choice, and ISP routing is cheaper. Changing Location can only help one office at a time (and the location of the two offices can't be fixed by one region choice), while Endpoint type/Network connectivity/Performance relate to endpoint type and storage performance, not access cost.
**Statement 2: Encryption type.** After creation you can open the account's **Encryption** blade and change the encryption type from Microsoft-managed keys (MMK) to customer-managed keys (CMK). The other encryption options are **creation-only**: infrastructure encryption cannot be enabled on an existing account, the "support for customer-managed keys" scope (blobs+files vs all service types) cannot be changed after creation, and the premium account type (kind) is fixed.

- https://learn.microsoft.com/en-us/azure/storage/common/network-routing-preference
- https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-existing-account
- https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable

---

## Q065 - custom role definition actions

You have an Azure subscription.
You plan to create a role definition to meet the following requirements:
- Users must be able to view the configuration data of a storage account.
- Users must be able to perform all actions on a virtual network.
The solution must use the principle of least privilege.
What should you include in the role definition for each requirement? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[410_afbb34a9-8c53-4a3d-a0fb-0c3a4c3f3a91.png]]

Answer area — two drop-downs (image is 920×371; the dump's regions mark the option rows — first drop-down options at y≈122/145/168, second drop-down options at y≈239/262/285):

| Perform all actions on a virtual network | Correct? |
|---|---|
| **"Microsoft.Network/virtualNetworks/\*"** | ✅ (y≈122) |
| "Microsoft.Network/virtualNetworks/delete" | ❌ (y≈145) |
| "Microsoft.Network/virtualNetworks/write" | ❌ (y≈168) |

| View the configuration data of a storage account | Correct? |
|---|---|
| "Microsoft.Storage/StorageAccounts/\*" | ❌ (y≈239) |
| **"Microsoft.Storage/StorageAccounts/read"** | ✅ (y≈262) |
| "Microsoft.Storage/StorageAccounts/blobServices/containers/blob/read" | ❌ (y≈285) |

**"Microsoft.Network/virtualNetworks/\*"** and **"Microsoft.Storage/StorageAccounts/read"**.
**Why:** The wildcard `Microsoft.Network/virtualNetworks/*` covers **every management action** on VNets (read, write, delete, join, etc.) while staying scoped to that resource type — the least privilege that still satisfies "all actions on a virtual network". For "view the configuration data", the single action `Microsoft.Storage/storageAccounts/read` returns the storage account's properties/configuration without any write or data access — the narrowest possible grant.

- **virtualNetworks/delete / write** — each covers only a single action, not "all actions" on the VNet.
- **Microsoft.Storage/StorageAccounts/\*** — grants every management action on storage accounts (create, delete, regenerate keys, etc.), violating least privilege for a read-only requirement.
- **blobServices/containers/blob/read** — a data-plane blob read action; it reads blob content, not the account's configuration data.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions

---

## Q067 - service endpoint policy subnets

You have an Azure subscription that contains the virtual networks shown in the following table.

![[439_1258894b-ddab-44c0-9d41-572bb7b355cc.png]]

The subscription contains the subnets shown in the following table.

![[438_6ba927ac-3137-4e04-a058-35bc17676655.png]]

The subscription contains the storage accounts shown in the following table.

![[437_b39b0a9b-c10b-4c8c-a6fe-06ce6dac3fd8.png]]

You create a service endpoint policy named Policy1 in the South Central US Azure region to allow connectivity to all the storage accounts in the subscription.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[412_66725224-b818-46da-a38a-9fb24db534ca.png]]

Exhibit facts: VNet1 (West Europe), VNet2 (Southeast Asia), VNet3 (South Central US). Subnet1 — VNet1, no endpoint; Subnet2 — VNet2, Microsoft.Storage endpoint; Subnet3 — VNet3, Microsoft.Storage endpoint; Subnet4 — VNet4, no endpoint. Storage: storage1 — West Europe, StorageV2; storage2 — South Central US, BlobStorage; storage3 — Southeast Asia, StorageV2.

Answer area — three statements with Yes/No radio cells (image is 692×259; rows at y≈105/149/191, columns Yes at x≈558, No at x≈634):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| Policy1 can be applied to Subnet3. | (558,105) | (634,105) | ✅ **Yes** (558,105) |
| Only storage1 and storage2 can be accessed from VNet2. | (558,149) | (634,149) | ❌ **No** (634,149) |
| Only storage2 can be accessed from VNet3. | (558,191) | (634,191) | ❌ **No** (634,191) |

**Yes. No. No.**
**Why:** A service endpoint policy can only be applied to subnets whose virtual network is in the **same region as the policy** — Subnet3 (VNet3, South Central US) qualifies and already has the Microsoft.Storage endpoint, so **Yes**. Subnet2 (VNet2, Southeast Asia) can't have Policy1 applied; with **no policy** attached, a subnet's storage endpoint grants access to **all** storage accounts in the service, so the "only storage1 and storage2" claim is false (**No**). When Policy1 is applied to Subnet3, it allowlists **all storage accounts in the subscription** (storage1, storage2, storage3) — and applying a policy upgrades the endpoint scope from regional to global — so more than storage2 is reachable (**No**). *(Some dump sources mark statement 3 as Yes by assuming the old region-only endpoint model; the docs' regional→global upgrade rule makes it No.)*

- **Statement 1 — "No":** nothing blocks the policy; both region and endpoint requirements are satisfied for Subnet3.
- **Statement 2 — "Yes":** without the policy, the subnet isn't restricted to any allowlist — all three storage accounts (not just storage1/storage2) are accessible from VNet2.
- **Statement 3 — "Yes":** the policy explicitly allows all subscription storage accounts, so access from VNet3 is not limited to storage2.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoint-policies-overview
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview

---

## Q082 - storage-endpoint-policy-access

You have an Azure subscription that contains two storage accounts named contoso101 and contoso102.
The subscription contains the virtual machines shown in the following table.

![[27_db59f016-40bf-4c47-9414-a322c3fc2c51.png]]

VNet1 has service endpoints configured as shown in the Service endpoints exhibit. (Click the Service endpoints tab.)

![[444_ecc5af9d-8325-4e1d-9305-65ee048e27b4.png]]

The Microsoft.Storage service endpoint has the service endpoint policy shown in the Microsoft.Storage exhibit. (Click the Microsoft.Storage tab.)

![[443_ca34d8fb-f162-48de-8e51-b0a3da2a6092.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = No, Row 2 = Yes, Row 3 = Yes.**
**Why:**
- **VM1 can access contoso102: No.** VM1 sits in Subnet1, which has a Microsoft.Storage service endpoint protected by service endpoint policy Policy1. Policy1's resource list allows **only contoso101**; with the policy applied, access through the endpoint to any other storage account (contoso102) is denied.
- **VM2 can access contoso101: Yes.** Subnet2 has no Microsoft.Storage service endpoint and no service endpoint policy, so VM2 reaches contoso101's public endpoint (the default firewall setting allows all networks) and succeeds.
- **VM2 uses a private IP address to access Azure AD: Yes.** Subnet2 has a Microsoft.AzureActiveDirectory service endpoint. Service endpoints route traffic to the service over the Azure backbone and use the VM's **private** IP address as the source — no public IP is needed.

- [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/azure/storage/common/storage-network-security)
- [Service endpoint policies for Azure Storage](https://learn.microsoft.com/azure/virtual-network/service-endpoint-policies-overview)
- [Virtual network service endpoints overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-service-endpoints-overview)

---

## Q083 - storage-explorer-platforms

You have an Azure subscription that contains the devices shown in the following table.

![[28_c1205c20-d8b9-494d-84fb-e0361bf255ec.png]]

| Name | Platform |
|---|---|
| Device1 | Windows |
| Device2 | Ubuntu Linux |
| Device3 | macOS |
| Device4 | Android |

On which devices can you install Azure Storage Explorer?

- **A.** Device1 only
- **B.** Device1 and Device2 only
- **C.** Device1 and Device3 only
- **D.** Device1, Device2, and Device3 only
- **E.** Device1, Device3, and Device4 only

**D.** Device1, Device2, and Device3 only
**Why:** Azure Storage Explorer is a desktop client available for **Windows**, **macOS**, and **Linux** (including Ubuntu). Devices 1–3 cover all three supported platforms. There is no Storage Explorer client for Android or any other mobile platform — mobile management of storage is done through the portal or apps such as Azure Storage mobile apps, not Storage Explorer.

- **A.** Device1 only — wrongly excludes the supported Linux and macOS clients.
- **B.** Device1 and Device2 only — wrongly excludes macOS, which is a first-class supported platform.
- **C.** Device1 and Device3 only — wrongly excludes Ubuntu Linux.
- **E.** Device1, Device3, and Device4 only — includes Device4 (Android), which is not a supported platform, and omits the Linux device.

- [Get started with Azure Storage Explorer (supported platforms)](https://learn.microsoft.com/azure/vs-azure-tools-storage-manage-with-storage-explorer)
- [Azure Storage Explorer download](https://learn.microsoft.com/azure/vs-azure-tools-storage-explorer-download)

---

## Q084 - zrs-conversion-storage2

You have an Azure subscription that contains the storage accounts shown in the following table.

![[29_89618914-00e4-4997-abd3-491332d629de.png]]

| Name | Kind | Performance | Replication | Access tier |
|---|---|---|---|---|
| storage1 | Storage (general purpose v1) | Premium | Locally-redundant storage (LRS) | *Not applicable* |
| storage2 | StorageV2 (general purpose v2) | Standard | Locally-redundant storage (LRS) | Cool |
| storage3 | StorageV2 (general purpose v2) | Standard | Read-access geo-redundant storage (RA-GRS) | Hot |
| storage4 | BlobStorage | Premium | Locally-redundant storage (LRS) | Hot |

Which storage account can be converted to zone-redundant storage (ZRS) replication?

- **A.** storage1
- **B.** storage2
- **C.** storage3
- **D.** storage4

**B.** storage2
**Why:** Direct conversion to ZRS is supported only for **standard-tier LRS accounts** (general purpose v2, v1, or BlobStorage kinds). storage2 is a Standard LRS GPv2 account, so it can be converted to ZRS in the portal with no downtime. Accounts replicated with GRS/RA-GRS must first be switched to LRS before they can go to ZRS, and **premium** performance accounts (storage1 and storage4) cannot be converted to ZRS at all — premium storage supports only LRS or, at creation, ZRS in select regions.

- **A. storage1** — premium performance LRS account; replication changes to ZRS are not supported for premium accounts via conversion.
- **C. storage3** — RA-GRS; you must first change replication to LRS and then convert to ZRS — it cannot be converted directly as asked.
- **D. storage4** — premium BlobStorage account with LRS; premium replication cannot be converted to ZRS.

- [Azure Storage redundancy — changing replication settings](https://learn.microsoft.com/azure/storage/common/storage-redundancy)
- [Zone-redundant storage (ZRS) for durable storage](https://learn.microsoft.com/azure/storage/common/storage-redundancy-zone-redundant)

---

## Q095 - bicep-storage-scope

You have an Azure subscription that contains a resource group named RG1.
You plan to create a storage account named storage1.
You have a Bicep file named File1.
You need to modify File1 so that it can be used to automate the deployment of storage1 to RG1.
Which property should you modify?

- **A.** kind
- **B.** scope
- **C.** sku
- **D.** location

**B.** scope
**Why:** The **scope** property (in Bicep: the resource-level `scope:` or the file-level `targetScope`) determines **where** a resource is deployed. A Bicep file written for another deployment scope (e.g., subscription or management group) must have its scope changed so the storage account resource is deployed at **resource-group** scope targeting RG1 (e.g., `module`/`scope: resourceGroup(...)` or removing `targetScope = 'subscription'`). The other properties describe the storage account itself, not its deployment target.

- **A.** `kind` selects the storage account kind (StorageV2, BlobStorage, …) — it does not affect which resource group receives the deployment.
- **C.** `sku` sets the performance tier (Standard/Premium) — unrelated to the deployment scope.
- **D.** `location` sets the region of the storage account (which may differ from the resource group's region) — it does not make the file deploy into RG1.

- [Deployment scopes in Bicep (scope property / targetScope)](https://learn.microsoft.com/azure/azure-resource-manager/bicep/scope-bicep)
- [Bicep file structure and syntax](https://learn.microsoft.com/azure/azure-resource-manager/bicep/file)

---

## Q101 - storage-key-access-disabled

You have an Azure Storage account named contoso2024 that contains the resources shown in the following table.

![[45_902adbd4-a763-467d-be25-e76167ff5528.png]]

| Name | Type | Contents |
|---|---|---|
| container1 | Blob container | File1 |
| share1 | Azure Files share | File2 |

You have users that have permissions for contoso2024 as shown in the following table.

![[46_26dc4480-28b5-430e-8c0e-32e7c4a75615.png]]

| Name | Permission |
|---|---|
| User1 | Reader role |
| User2 | Storage Account Contributor role |
| User3 | Has an access key for contoso2024 |

The contoso2024 account is configured as shown in the following exhibit.

![[452_d80d6e92-8335-4bcf-b384-019eaa7bbf22.png]]

Key configuration: Secure transfer required = Enabled; Allow Blob public access = Enabled; **Allow storage account key access = Disabled**; Minimum TLS version = 1.2; Blob access tier = Hot.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = No, Row 2 = No, Row 3 = No.**
**Why:**
- **User1 (Reader) — No.** The Reader role is a management-plane role; it grants no data-plane actions (no `Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read` data action), so User1 cannot read File1's blob content.
- **User2 (Storage Account Contributor) — No.** Storage Account Contributor grants full **management** of the storage account (settings, network rules, encryption) but **no data-plane access** to blobs or file shares, so User2 cannot read File2 from share1.
- **User3 (access key) — No.** The account's **Allow storage account key access** setting is **Disabled**, so Shared Key (account-key) authorization is rejected — User3's key no longer works for any data operation (File1 or File2).

- [Azure built-in roles — Storage Account Contributor](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)
- [Authorize access to Azure Storage data (Shared Key, RBAC, SAS)](https://learn.microsoft.com/azure/storage/common/authorize-data-access)
- [Prevent Shared Key authorization for a storage account](https://learn.microsoft.com/azure/storage/common/shared-key-authorization-prevent)

---

## Q117 - storage-endpoint-public-ip

You have an Azure subscription that contains the virtual machines shown in the following table.

![[64_2a460db9-43b0-4945-b9c6-a3cfe266f3a6.png]]

| Name | Public IP address | Connected to |
|---|---|---|
| VM1 | 131.107.10.10 | VNet1/Subnet1 |
| VM2 | 150.120.10.10 | VNet1/Subnet2 |
| VM3 | 170.20.10.10 | VNet1/Subnet1 |

The subscription contains a storage account named contoso2024 as shown in the following exhibit.

![[455_19c70633-0068-443a-ad5d-a51181e0b3f0.png]]

Key configuration: Public network access = **Enabled from selected virtual networks and IP addresses**; Virtual networks: VNet1/Subnet1 with endpoint status **✓ Enabled**; Firewall address ranges: 131.107.10.10, 150.120.10.10, 170.20.10.10.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

**Row 1 = No, Row 2 = Yes, Row 3 = Yes.**
**Why:**
- **VM1 "by using 131.107.10.10": No.** Subnet1 has a **Microsoft.Storage service endpoint** enabled, so VM1's traffic to contoso2024 is routed over the service endpoint and arrives at the storage account with the VM's **private** IP as the source — the public IP 131.107.10.10 is not used, and IP-based firewall rules don't apply to endpoint traffic (subnet-based rules authorize it).
- **VM2 "by using 150.120.10.10": Yes.** Subnet2 has no storage service endpoint, so VM2's outbound connection goes through its public IP (150.120.10.10), which **is** listed in the storage firewall's IP address ranges — the connection succeeds.
- **VM3 "must use its private IP": Yes.** VM3 sits in Subnet1 like VM1; the service-endpoint route on that subnet takes precedence, so storage-bound traffic can only flow via the endpoint using VM3's private IP — it cannot choose its public-IP path.

- [Virtual network service endpoints overview (private IPs, backbone routing)](https://learn.microsoft.com/azure/virtual-network/virtual-network-service-endpoints-overview)
- [Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/azure/storage/common/storage-network-security)

---

## Q120 - storage-selected-networks

You have an Azure subscription that contains a storage account named storage1.
You need to allow access to storage1 from selected networks and your home office. The solution must minimize administrative effort.
What should you do first for storage1?

- **A.** Add a private endpoint.
- **B.** Modify the Public network access settings.
- **C.** Select Internet routing.
- **D.** Modify the Access Control (IAM) settings.

**B.** Modify the Public network access settings.
**Why:** To allow access from selected networks plus the home office (a specific public IP), you switch the storage account's **Public network access** from "Enabled from all networks" to **"Enabled from selected virtual networks and IP addresses"** — done in one step in the Networking blade. Afterwards you add the allowed VNets and your home-office IP in the same screen. This is the built-in storage firewall feature and requires the least administrative effort; IAM (D) controls *who*, not *where from*.

- **A.** A private endpoint secures a specific path to storage but doesn't provide a firewall model for "selected networks + home office IP" and requires DNS/VNet plumbing — more effort, different purpose.
- **C.** Internet routing selection (Microsoft vs Internet routing for the public endpoint) is about the egress preference for outbound traffic, not about allowing inbound networks.
- **D.** Access Control (IAM) manages Azure RBAC role assignments — it does not restrict network origination of requests.

- [Configure Azure Storage firewalls and virtual networks (Public network access settings)](https://learn.microsoft.com/azure/storage/common/storage-network-security)
- [Grant access to Azure Storage data (auth overview)](https://learn.microsoft.com/azure/storage/common/authorize-data-access)

---

## Q134 - zrs-conversion-storage-accounts

You have an Azure subscription that contains the storage accounts shown in the following table.

![[86_5e93a2b6-bde6-460a-a119-07eca7118543.png]]

| Name | Kind | Performance | Replication | Access tier |
|---|---|---|---|---|
| storage1 | Storage (general purpose v2) | Standard | Locally redundant storage (LRS) | Cool |
| storage2 | StorageV2 (general purpose v2) | Standard | Read-access geo-redundant storage (RA-GRS) | Hot |
| storage3 | BlobStorage | Premium | Locally redundant storage (LRS) | Hot |

Which storage account can be converted to zone-redundant storage (ZRS) replication?

- **A.** storage1 only
- **B.** storage2 only
- **C.** storage3 only
- **D.** storage2 and storage3
- **E.** storage1, storage2, and storage3

**A.** storage1 only
**Why:** ZRS conversion (adding zone-redundancy) is supported directly for **standard general-purpose v2** accounts that use **LRS** — storage1 matches, and the conversion can be customer-initiated from the Azure portal/CLI/PowerShell with no downtime. storage2 runs **RA-GRS**; a direct GRS/RA-GRS→ZRS conversion isn't supported (the account must first drop geo-redundancy, i.e., it is not a direct conversion). storage3 is a **premium block blob** account: ZRS is a supported redundancy option for premium block blob storage, but **conversion is not supported** for premium block blob accounts — you must perform a manual data copy to a new account.

- **B. / D.** storage2's RA-GRS configuration cannot be converted straight to ZRS.
- **C. / D. / E.** storage3 (premium block blob) cannot be converted to ZRS — only manual migration is supported.

- [Change how a storage account is replicated — limitations and conversion support table](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)

---

## Q218 - view-deployment-template-rg

You have an Azure subscription named Subscription1 that is used by several departments at your company. Subscription1 contains the resources in the following table:

![[113_75971284-25ee-444d-817b-8aa39446274c.png]]

| Name | Type |
|---|---|
| storage1 | Storage account |
| RG1 | Resource group |
| container1 | Blob container |
| share1 | File share |

Another administrator deploys a virtual machine named VM1 and an Azure Storage account named storage2 by using a single Azure Resource Manager template.

You need to view the template used for the deployment.

From which blade can you view the template that was used for the deployment?

- **A.** VM1
- **B.** RG1
- **C.** storage2
- **D.** container1

**B.** RG1

**Why:** Deployment history is tracked at **resource group** scope — every template deployment is recorded in the resource group's **Deployments** blade, where you can open the deployment and view the exact template (and parameters) that was used. Since VM1 and storage2 were deployed into RG1 by a single template, that deployment's template is visible from RG1.

- **A.** VM1 — a resource blade exposes the resource's own settings, not the deployment history/template.
- **C.** storage2 — same as above; a resource blade has no deployment history.
- **D.** container1 — a blob container blade has nothing to do with deployments; it is a child object of a storage account.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-template-portal
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/deployment-history

---

## Q234 - zrs-storage-account

You plan to create an Azure Storage account in the Azure region of East US 2.

You need to create a storage account that meets the following requirements:
- Replicates synchronously.
- Remains available if a single data center in the region fails.

How should you configure the storage account? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: Zone-redundant storage (ZRS).** ZRS replicates data **synchronously** across three Azure availability zones in a single region. If one datacenter (zone) fails, the account remains available — exactly the two requirements. LRS is synchronous but confined to a single datacenter (a zone/DC failure takes it offline); GRS and RA-GRS add cross-region protection but replicate **asynchronously**.

**Box 2: StorageV2 (general purpose v2).** ZRS is supported for General Purpose v2 accounts; the classic Blob storage and GPv1 account kinds do not support ZRS.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview

---

## Q306 - azcopy-make-container

You have an Azure subscription that contains an Azure Storage account.
You plan to copy an on-premises virtual machine image to a container named vmimages.
You need to create the container for the planned image.
Which command should you run?

- **azcopy make** — the `azcopy make` command creates a resource: with a Blob service URL it **creates the blob container** `vmimages`. (`sync` and `copy` only work with existing destinations.)
- **blob** — the Blob endpoint of the storage account (`https://<account>.blob.core.windows.net/<container>`) is where blob containers live. The VM image will be uploaded as a page/append blob into that container. `dfs` is the Data Lake Storage Gen2 endpoint, `queue`/`table`/`file` are other services, and `images` is not an endpoint.

- **azcopy sync / copy** — these require an existing destination container; neither can create the `vmimages` container.
- **dfs** — used for hierarchical-namespace (ADLS Gen2) operations, not a plain blob container create.
- **queue / table / file** — different storage services; a blob (VM image) container must be on the Blob endpoint. **images** is not a valid endpoint segment.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10
- https://learn.microsoft.com/en-us/azure/storage/common/storage-ref-azcopy-make

---

## Q307 - zrs-live-migration

You have an Azure subscription that contains the storage accounts shown in the following table.

![[221_083f7024-198c-4f30-8bd9-eaa61d24458c.png]]

| Name | Kind | Performance | Replication | Access tier |
|---|---|---|---|---|
| storage1 | Storage (general purpose v1) | Premium | Geo-redundant storage (GRS) | None |
| storage2 | StorageV2 (general purpose v2) | Standard | Locally-redundant storage (LRS) | Cool |
| storage3 | StorageV2 (general purpose v2) | Premium | Read-access geo-redundant storage (RA-GRS) | Hot |
| storage4 | BlobStorage | Standard | Locally-redundant storage (LRS) | Hot |

You need to identify which storage account can be converted to zone-redundant storage (ZRS) replication by requesting a live migration from Azure support.
What should you identify?

- **A.** storage1
- **B.** storage2
- **C.** storage3
- **D.** storage4

**B. storage2**
**Why:** Azure's **live migration to ZRS** (requested through a support ticket, with no downtime and no data loss) is available only for **standard general-purpose v2** accounts — either **LRS → ZRS or GRS → ZRS**. storage2 is a standard StorageV2 account on LRS, which is exactly the supported source. Premium performance accounts, general-purpose v1 accounts, and legacy BlobStorage (blob-only v1) accounts cannot be live-migrated to ZRS.

- **A. storage1** — general purpose **v1** and **Premium** performance; both disqualify it (premium ZRS conversion isn't supported, and v1 accounts must be upgraded to v2 first).
- **C. storage3** — **Premium** performance StorageV2; premium accounts are not supported for ZRS live migration.
- **D. storage4** — the legacy **BlobStorage** (v1 blob-only) kind; live migration to ZRS requires a general-purpose v2 account (upgrade storage4 to v2 first).

- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview

---

## Q330 - premium-file-share-archive-tier

You have an Azure subscription that contains the storage accounts shown in the following exhibit.
*(Exhibit — contoso101: General purpose v2 (Standard); contoso102: Block blob storage (Premium); contoso103: Blob storage (Standard); contoso104: File storage / FileStorage (Premium) — not included in this export)*
Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[243_9e16cf0a-adea-43ea-8d9c-6110caaf448f.png]]
*(Answer area exhibit — two dropdowns)*

**Box 1 — You can create a premium file share in**
| Dropdown choice | Correct |
|---|---|
| contoso101 only | |
| **contoso104 only** | ✅ |
| contoso101 or contoso104 only | |
| contoso101, contoso102, or contoso104 only | |
| contoso101, contoso102, contoso103, or contoso104 | |

**Box 2 — You can use the Archive access tier in**
| Dropdown choice | Correct |
|---|---|
| contoso101 only | |
| **contoso101 or contoso103 only** | ✅ |
| contoso101 or contoso102, and contoso103 only | |
| contoso101, contoso102, and contoso104 only | |
| contoso101, contoso102, contoso103, and contoso104 | |

**Box 1 = contoso104 only. Box 2 = contoso101 or contoso103 only.**
**Why:**
- **Box 1:** Premium file shares are only supported in a **FileStorage** account (the premium file-shares account kind). Of the four accounts, only **contoso104** is that kind — you cannot create a premium file share in GPv2, legacy BlobStorage, or BlockBlobStorage accounts.
- **Box 2:** The **Archive** access tier applies to block-blob data in accounts that support tiering: **General purpose v2** and standard **BlobStorage** accounts — i.e., contoso101 and contoso103. Premium accounts (BlockBlobStorage contoso102 and FileStorage contoso104) do not support the Archive tier, and legacy General purpose v1 accounts don't support tiering.

- [Storage account overview (account kinds and premium tiers)](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [Azure Blob Storage access tiers (hot, cool, archive)](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Azure Files planning (premium vs standard file shares)](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-planning)

---

## Q361 - identify-unattached-disks-advisor

You have an Azure subscription that contains 100 virtual machines.
You regularly create and delete virtual machines.
You need to identify unattached disks that can be deleted.
What should you do?

- **A.** From Azure Cost Management, view Cost Analysis
- **B.** From Azure Advisor, modify the Advisor configuration
- **C.** From Microsoft Azure Storage Explorer, view the Account Management properties
- **D.** From Azure Cost Management, view Advisor Recommendations

**D.** From Azure Cost Management, view Advisor Recommendations

**Why:** Azure Advisor analyzes your resource usage and produces cost recommendations, including identifying idle and unattached/unassociated resources (such as unattached managed disks and unassociated public IP addresses) that can be deleted to save money. Advisor recommendations are surfaced in the Azure portal and are accessible through the Cost Management experience. Among the four options, this is the only mechanism that actually identifies unattached disks suitable for deletion.

- **A.** Cost Analysis only shows spending and cost trends for the subscription; it does not tell you *which* disks are unattached.
- **B.** Modifying the Advisor configuration only changes which subscriptions/categories Advisor evaluates — it does not surface the recommendation data itself.
- **C.** Storage Explorer's Account Management manages connections to storage accounts (blobs, files, queues, tables); managed disks are not visible there.

- https://learn.microsoft.com/en-us/azure/advisor/advisor-overview
- https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/quick-acm-cost-analysis

---

## Q364 - gpv1-upgrade-to-gpv2-before-zrs

You have a general-purpose v1 Azure Storage account named storage1 that uses locally-redundant storage (LRS).
You need to ensure that the data in the storage account is protected if a zone fails. The solution must minimize costs and administrative effort.
What should you do first?

- **A.** Create a new storage account.
- **B.** Configure object replication rules.
- **C.** Upgrade the account to general-purpose v2.
- **D.** Modify the Replication setting of storage1.

**C.** Upgrade the account to general-purpose v2.

**Why:** Zone-redundant storage (ZRS) — the replication option that keeps data available when a zone fails, at the lowest cost and with no admin effort — is only offered on general-purpose v2 accounts (plus premium file shares). A general-purpose v1 account supports only LRS, GRS, and RA-GRS, so you cannot simply change the replication setting to ZRS. The first step is therefore to upgrade storage1 from general-purpose v1 to general-purpose v2; afterwards you can change replication to ZRS in place.

- **A.** Creating a new (v2) account would require migrating all data — more cost and administrative effort than upgrading in place, and it isn't the *first* action.
- **B.** Object replication copies blobs between storage accounts; it doesn't protect data from a zone failure in the primary region, and it additionally requires v2 accounts and explicit rules.
- **D.** The Replication setting of a general-purpose v1 account cannot be set to ZRS — ZRS is unavailable for v1 accounts, so this step fails until the account is upgraded.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-upgrade
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview

---

## Q373 - ra-grs-readable-secondary

Your company has a Microsoft Azure subscription.
The company has datacenters in Los Angeles and New York.
You are configuring the two datacenters as geo-clustered sites for site resiliency.
You need to recommend an Azure storage redundancy option.
You have the following data storage requirements:
- Data must be stored on multiple nodes.
- Data must be stored on nodes in separate geographic locations.
- Data can be read from the secondary location as well as from the primary location.
Which of the following Azure storage redundancy options should you recommend?

- **A.** Geo-redundant storage
- **B.** Read-only geo-redundant storage
- **C.** Zone-redundant storage
- **D.** Locally redundant storage

**B.** Read-only geo-redundant storage (RA-GRS)

**Why:** RA-GRS satisfies all three requirements: data is replicated on multiple nodes via LRS within the primary region, is asynchronously copied to a secondary region (separate geographic location), and — unlike plain GRS — the secondary endpoint is **readable at all times** (read-only) via the `*-secondary` account endpoint. This makes it the right choice when the secondary location must serve read traffic for site resiliency.

- **A. (GRS)** Stores data in multiple nodes across geographies, but the secondary region is *not* readable (only accessible during a Microsoft-managed failover) — fails the third requirement.
- **C. (ZRS)** Replicates across availability zones in a **single** region — no separate geographic location and no secondary to read from.
- **D. (LRS)** Replicates within a single storage cluster/zone in one region — fails both the multi-geography and readable-secondary requirements.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy

---

## Q392 - gc-replication-no-entra-sync

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure Active Directory (Azure AD) tenant named weyland.com that is configured for hybrid coexistence with the on-premises Active Directory domain.
You have a server named DirSync1 that is configured as a DirSync server.
You create a new user account in the on-premise Active Directory. You now need to replicate the user information to Azure AD immediately.
**Solution:** You use Active Directory Sites and Services to force replication of the Global Catalog on a domain controller.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** Active Directory Sites and Services replication only moves data **between on-premises domain controllers** (including the Global Catalog). The pipeline from on-premises AD to Azure AD runs on DirSync1 via the directory synchronization engine, which exports changes to Azure AD on its schedule. Forcing AD replication between DCs never touches the sync connector, so the new user is not pushed to Azure AD. To sync immediately, run a sync cycle on DirSync1 (e.g., `Start-ADSyncSyncCycle -PolicyType Delta` with Azure AD Connect).

- **A. (Yes)** Incorrect — Global Catalog replication is intra-AD traffic; Azure AD is populated only by the directory synchronization service.

- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-feature-scheduler
- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect

---

## Q473 - storage-template-statements

You have an Azure subscription that contains an Azure Storage account named storageaccount1.
You export storageaccount1 as an Azure Resource Manager template. The template contains the following sections (key excerpts):

- `"sku": { "name": "Standard_LRS", "tier": "Standard" }`
- `"kind": "StorageV2"`
- `"properties": { "networkAcls": { "bypass": "AzureServices", "virtualNetworkRules": [], "ipRules": [], "defaultAction": "Allow" }, "supportsHttpsTrafficOnly": true, "encryption": { "services": { "file": { "keyType": "Account", "enabled": true }, "blob": { "keyType": "Account", "enabled": true } }, "keySource": "Microsoft.Storage" }, "accessTier": "Hot" }`

![[549_cd77d8b9-3804-4342-b70c-070b06bbdac8.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[538_79148a25-ff9b-4c76-babb-ab2008ccdd28.png]]

The answer area shows three statements with Yes/No radio buttons (the exhibit's regions mark the Yes and No cells for each row):

| # | Statement | Yes | No |
|---|-----------|-----|----|
| 1 | A server that has a public IP address of 131.107.103.10 can access storageaccount1 | ✅ | |
| 2 | Individual blobs in storageaccount1 can be set to use the archive tier | ✅ | |
| 3 | Global administrators in Azure Active Directory (Azure AD) can access a file share hosted in storageaccount1 by using their Azure AD credentials | | ✅ |

**Statement 1: Yes. Statement 2: Yes. Statement 3: No.**
**Why:**
- **Box 1: Yes** — `networkAcls.defaultAction` is **"Allow"** (no ipRules/virtualNetworkRules restrictions), so the account accepts requests from any public IP, including 131.107.103.10.
- **Box 2: Yes** — the account `kind` is **StorageV2** (and `accessTier: Hot`), and GPv2 supports per-blob access-tier changes, so individual blobs can be moved to the **Archive** tier.
- **Box 3: No** — the template configures no identity-based authentication for Azure Files (no `azureFilesIdentityBasedAuthentication` section; `keySource` is `Microsoft.Storage`). Using Azure AD identities on file shares requires enabling Azure Files **Azure AD Domain Services** / on-premises AD DS / Entra Kerberos authentication and assigning share-level RBAC roles — a global administrator directory role alone grants no data-plane access.

- **Box 1: No** — would only be correct if `defaultAction` were `Deny` with restrictive rules; the template allows everything.
- **Box 2: No** — only StorageV1 accounts restrict tier setting at blob level; this is a StorageV2 account.
- **Box 3: Yes** — would require the identity-based authentication setting for Azure Files, which the template does not contain; global admin rights in the directory don't authenticate to the storage data plane.

- [Microsoft.Storage/storageAccounts template reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts?pivots=deployment-language-arm-template)
- [Configure storage firewalls and virtual networks (defaultAction)](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security)
- [Enable Azure AD DS authentication for Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-ad-ds-overview)

---

## Q482 - policy-append-tags-inheritance

You have an Azure subscription named Subscription1 that contains the following resource group:

| Name | Region | Tag |
|---|---|---|
| RG1 | West US | `tag1`: `value1` |

You assign an Azure policy named Policy1 to Subscription1 by using the following configurations:

- Exclusions: None
- Policy definition: **Append a tag and its value to resources**
- Assignment name: Policy1
- Parameters: Tag name `tag2`, Tag value `value2`

After Policy1 is assigned, you create a storage account that has the following configuration:

| Name | Location | Resource group | Tags |
|---|---|---|---|
| storage1 | West US | RG1 | `tag3`: `value3` |

You need to identify which tags are assigned to each resource. What should you identify? To answer, select the appropriate options in the answer area.

![[523_0439187b-2a18-459f-8d90-4a54ee374e3b.png]]

Two drop-down menus (answer area):

**Tags assigned to RG1:**
- "tag1": "value1" only ✅
- "tag2": "value2" only
- "tag1": "value1" and "tag2": "value2"

**Tags assigned to storage1:**
- "tag3": "value3" only
- "tag1": "value1" and "tag3": "value3" only
- "tag2": "value2" and "tag3": "value3" only ✅
- "tag1": "value1", "tag2": "value2", and "tag3": "value3"

**RG1: "tag1": "value1" only — storage1: "tag2": "value2" and "tag3": "value3" only.**

**Why:** The `append` effect of the policy runs during create/update requests for resources missing the tag, so the newly created storage1 receives `tag2: value2` in addition to the explicitly assigned `tag3: value3`. RG1 existed before the assignment and append policies are not retroactively applied to existing resources (nor to resource groups in Indexed mode), so RG1 keeps only `tag1: value1`. Tags applied to a resource group are **not inherited** by the resources inside it, which rules out any R-group tag propagation.

- **RG1 = "tag2": "value2" only / "tag1"+"tag2":** Append does not modify resources that existed before the policy assignment, and the policy's tag is only stamped onto new/updated resources — RG1 is unchanged.
- **storage1 = "tag3": "value3" only:** ignores that the append effect stamps `tag2: value2` on resources created after the assignment.
- **storage1 = "tag1": "value1" and "tag3": "value3" only:** assumes tags on the resource group (tag1) are inherited by resources — they are not.
- **storage1 = all three tags:** again assumes tag1 inheritance from RG1, which never happens in Azure Resource Manager.

- [Assign policy definitions for tag compliance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-policies)
- [Use tags to organize your Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

---

## Q519 - new-azdeployment-template

You develop the following Azure Resource Manager (ARM) template to create a resource group and deploy an Azure Storage account to the resource group:

![[333_f457a8c6-a0fb-4673-b520-efc69ea5b757.png]]

Template summary (cleaned): top-level `resources` contains a `Microsoft.Resources/resourceGroups` resource (RG1, eastus) and a nested `Microsoft.Resources/deployments` (storageDeployment) with `resourceGroup: RG1`, `dependsOn` the RG, whose inner template deploys a `Microsoft.Storage/storageAccounts` (Standard_LRS, StorageV2).

Which cmdlet should you run to deploy the template?

- **A.** New-AzResource
- **B.** New-AzResourceGroupDeployment
- **C.** New-AzTenantDeployment
- **D.** New-AzDeployment ✅

**D.** New-AzDeployment

**Why:** Because the template itself contains a **`Microsoft.Resources/resourceGroups`** resource, it must be deployed at **subscription scope** — you cannot create resource groups from a resource-group-scoped deployment. `New-AzDeployment` is the cmdlet for subscription-level ARM deployments. The storage account is then placed into the newly created RG via the nested deployment's `resourceGroup` property.

- **A.** `New-AzResource` creates/modifies a single resource in an existing resource group — it isn't a template deployment and can't create the resource group.
- **B.** `New-AzResourceGroupDeployment` deploys into an *existing* resource group; it fails here because the template needs to create RG1 first.
- **C.** `New-AzTenantDeployment` targets tenant scope (management-group-level scenarios); the template's schema and resources don't call for it and subscription scope is the correct, cost-minimal target.

- [Deploy ARM templates with Azure PowerShell](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-powershell)
- [Create resource groups in ARM templates (subscription-level deployments)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-to-resource-group)

---

## Q535 - flow-log-storage-account

You need to identify which storage account to use for the flow logging of IP traffic from VM5. The solution must meet the retention requirements.

Which storage account should you identify?

- **A.** storage1
- **B.** storage2
- **C.** storage3
- **D.** storage4

**B.** storage2

**Why:** NSG flow logs are delivered to a storage account with two hard constraints: the account must be in the **same region as the network security group** (the one protecting VM5), and flow-log **retention policies are available only with general-purpose v2 (GPv2)** storage accounts. In the scenario's table, storage2 is the GPv2 account located in the same region as the NSG, so it is the only account that satisfies both the regional and retention requirements.

- **A.** storage1 — not in the same region as the NSG (region constraint fails).
- **C.** storage3 — wrong region and/or an account kind (e.g., premium/legacy) that doesn't support flow-log retention.
- **D.** storage4 — fails the region or retention (account kind) requirement for NSG flow logs.

- [NSG Flow Logs overview (storage account requirements & retention)](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-nsg-flow-logging-overview)
- [Network Watcher overview](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-introduction)

---

## Q555 - rbac-role-assignment

You have an Azure subscription named Sub1 that contains two users named User1 and User2.

You need to assign role-based access control (RBAC) roles to User1 and User2. The users must be able to perform the following tasks in Sub1:

- User1 must view the data in any storage account.
- User2 must assign users the Contributor role for storage accounts.

The solution must use the principle of least privilege.

Which RBAC role should you assign to each user? To answer, drag the appropriate roles to the correct users. Each role may be used once, more than once, or not at all.

NOTE: Each correct selection is worth one point.

**User1: Reader and Data Access. User2: Owner.**

**Why:** The dump's recorded drag geometry places *Reader and Data Access* on User1's slot and *Owner* on User2's slot.
- **User1 — Reader and Data Access:** this built-in role combines read of storage account management with the ability to read storage **data** (and uses account keys to access the data) across the entire subscription — the minimal role in the list that lets User1 "view the data in any storage account".
- **User2 — Owner:** assigning RBAC roles requires `Microsoft.Authorization/roleAssignments/write`, which among the available roles only **Owner** grants (Contributor explicitly cannot manage role assignments). User2 needs Owner to assign the Contributor role to other users.

- **User1 = Contributor / Storage Account Contributor:** both are management-plane roles; they don't grant read access to the storage *data* itself, so they don't satisfy "view the data".
- **User2 = Contributor / Storage Account Contributor:** these roles cannot assign RBAC roles to other users — they lack `Microsoft.Authorization/roleAssignments/write`.
- **User2 = Reader and Data Access:** read-only; cannot assign roles.

- [Azure built-in roles for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Assign an Azure role for access to blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)

---

## Q556 - arm-storage-template

You have an Azure subscription.

You plan to deploy a storage account named storage1 by using the following Azure Resource Manager (ARM) template.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Row 1: No. Row 2: No. Row 3: Yes.**

**Why:**
- **Box 1: No** — Point-in-time restore of blob data is governed by the restore policy, which the template sets to **6 days**. A change made more than 6 days ago cannot be rolled back, so "after seven days" is outside the supported restore window.
- **Box 2: No** — The storage firewall's `defaultAction` is **Allow** (no deny rules/ipRules restricting access), so any client anywhere can connect to storage1 (subject to authentication); region does not restrict connectivity.
- **Box 3: Yes** — `Standard_LRS` (locally redundant storage) maintains **three copies** of the data in a single datacenter **within the primary region** — East US.

- [Understand the structure and syntax of ARM templates](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-syntax)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Point-in-time restore for block blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/point-in-time-restore-overview)

---

## Q570 - storage-explorer-tasks

You have an Azure subscription that contains the resources shown in the following table.

![[360_274bbc50-9d33-4085-88d4-262cb8ad201e.png]]

| Name | Type |
|---|---|
| storage1 | Storage account |
| container1 | Blob container |
| table1 | Storage table |

You need to perform the tasks shown in the following table.

![[361_aa52324b-6093-4bf7-80bf-b7dd9b75ea93.png]]

| Name | Type |
|---|---|
| Task1 | Create a new storage account. |
| Task2 | Upload an append blob to container1. |
| Task3 | Create a file share in storage1. |
| Task4 | Add data to table1. |

Which tasks can you perform by using Azure Storage Explorer?

- **A.** Task1 and Task3 only
- **B.** Task1, Task2, and Task3 only
- **C.** Task1, Task3, and Task4 only
- **D.** Task2, Task3, and Task4 only
- **E.** Task1, Task2, Task3, and Task4

**D. Task2, Task3, and Task4 only**
**Why:** Storage Explorer is a **data-plane** client for storage services. It supports uploading blobs (with an explicit **blob type** choice of Block, Append, or Page), creating **file shares** on a storage account, and creating/managing tables and adding entities (data) to them. Creating a **storage account** is a control-plane (management) operation that Storage Explorer does not perform — accounts are created with the portal, CLI, PowerShell, or ARM/Bicep and then connected in Storage Explorer.

- **A / B / C** — all include Task1, which cannot be done in Storage Explorer (no storage-account creation capability).
- **E** — also wrongly includes Task1; Tasks 2–4 alone are correct.

- https://learn.microsoft.com/en-us/azure/vs-azure-tools-storage-manage-with-storage-explorer
- https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction

---

## Q585 - stored-access-policy-limits

You have an Azure subscription that contains the storage account shown in the following exhibit.

![[371_3efd373f-fec3-4c5a-ad26-5583ff8cff26.png]]

Exhibit facts (container1 | Access policy): **Stored access policies: Policy1 (permissions rcw), Policy2 (permissions c)** — 2 existing. **Immutable blob storage: Time-based retention, Scope Container, Retention interval 14 days, State Unlocked** — 1 existing.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

Answer area (two drop-downs):

![[372_3300decd-cf8e-4884-bed8-eb0f9798a7cf.png]]

**Statement 1** — *The maximum number of additional stored access policies that you can create for container1 is [answer choice].*

| Option | Correct |
|---|---|
| 0 | |
| 1 | |
| **3** | ✅ |
| 5 | |
| 6 | |

**Statement 2** — *The maximum number of additional immutable blob storage policies that you can create for container1 is [answer choice].*

| Option | Correct |
|---|---|
| **0** | ✅ |
| 1 | |
| 2 | |
| 4 | |
| 5 | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Statement 1: 3.** A blob container supports a **maximum of 5 stored access policies**. Container1 already has Policy1 and Policy2, so at most **5 − 2 = 3** additional policies can be created.
**Statement 2: 0.** Immutable (time-based retention) policies allow **only one time-based retention policy per container**. Container1 already has a Time-based retention policy (Container scope, 14 days, Unlocked), so **zero** additional immutable blob storage policies can be created.

Statement 1:
- **0 / 1** — undercounts: only 2 of the 5 slots are used.
- **5 / 6** — 5 is the total limit (not the remaining count); 6 would exceed it.

Statement 2:
- **1 / 2 / 4 / 5** — any positive number ignores the one-per-container limit for time-based retention policies; the existing (even unlocked) policy occupies the single slot.

- https://learn.microsoft.com/en-us/rest/api/storageservices/define-stored-access-policy
- https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-blob-storage

---
