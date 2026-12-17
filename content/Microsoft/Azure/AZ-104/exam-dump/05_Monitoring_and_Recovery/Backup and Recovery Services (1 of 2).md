---
tags: [az-104, exam-dump]
domain: "05_Monitoring_and_Recovery"
topic: "Backup and Recovery Services"
questions: 26
entries: 23
qnums: [14, 23, 25, 36, 38, 49, 66, 69, 91, 94, 106, 119, 129, 131, 138, 162, 181, 194, 210, 216, 228, 232, 241]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Backup and Recovery Services (1 of 2)

**23 questions** · Dump Q14–Q241 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q210

---

## Q014 - CMK key type bit length

You have an Azure subscription.
You plan to deploy a new storage account.
You need to configure encryption for the account. The solution must meet the following requirements:
- Use a customer-managed key stored in a key vault.
- Use the maximum supported bit length.
Which type of key and which bit length should you use? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[4_0dbe1f71-a16f-4f29-9185-3ba5ad0b895f.png]]

**Key: RSA.** **Bit length: 4096.**
**Why:** Azure Storage encryption with customer-managed keys uses a Key Vault key that wraps the storage account's root data encryption key (KEK). The key must be an **RSA (or RSA-HSM) key** — Azure Storage encryption supports RSA keys of sizes **2048, 3072, and 4096**; AES and 3DES key vault keys are not used for storage account encryption. The largest supported bit length is therefore **4096** (8192-bit RSA keys are not supported by Key Vault for storage encryption).

- https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview
- https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys

---

## Q023 - resource guard multi-user authorization

You have an Azure subscription that contains a Recovery Services vault named Vault1.
You need to enable multi-user authorization (MAU) for Vault1.
Which resource should you create first?

- **A.** an administrative unit
- **B.** a managed identity
- **C.** a resource guard
- **D.** a custom Azure role

**C.** a resource guard
**Why:** Multi-user authorization (MAU) in Azure Backup adds a second critical-operation approver. It is enforced with **Resource Guard**: you create a **Resource Guard** resource first, associate the Recovery Services vault with it, and then enable MAU. The resource guard (optionally in a different subscription/tenant, owned by a "critical operations officer") sits in front of critical vault operations such as enabling MAU, disabling soft delete, or deleting backup data — those operations then require the guard owner to approve.

- **A.** An administrative unit is a Microsoft Entra object that scopes role assignment to a subset of users/groups — unrelated to Azure Backup.
- **B.** A managed identity lets resources authenticate to services; MAU is not gated by a managed identity.
- **D.** A custom role controls who can perform operations, but MAU's two-person rule is enforced via Resource Guard, not by role design.

- https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization
- https://learn.microsoft.com/en-us/azure/backup/backup-overview

---

## Q025 - DSC start VM first

You create an Azure VM named VM1 that runs Windows Server 2019.
VM1 is configured as shown in the exhibit.

![[12_75d79a67-6599-4d2a-81d6-9d9a10619ad3.png]]

Exhibit summary (VM1 overview): Status **Stopped (deallocated)**, Location East US (Zone 1), size Standard DS1 v2, public IP 20.115.52.215, VNET1/default, DNS name **Not configured**.

You need to enable Desired State Configuration for VM1.
What should you do first?

- **A.** Connect to VM1.
- **B.** Start VM1.
- **C.** Capture a snapshot of VM1.
- **D.** Configure a DNS name for VM1.

**B.** Start VM1.
**Why:** The exhibit shows VM1 is **Stopped (deallocated)**. The PowerShell DSC extension (used to onboard the VM for Desired State Configuration) is installed by provisioning the VM — you cannot install an extension or apply DSC configurations to a deallocated VM. The first required action is to **start VM1**; after it is running you can enable DSC (e.g., via the DSC extension or Azure Automation DSC).

- **A.** You cannot connect (RDP) to a deallocated VM at all, and connecting is not a prerequisite for enabling DSC anyway.
- **C.** A snapshot is for backup/imaging; it plays no part in enabling DSC.
- **D.** A DNS name label is irrelevant to DSC — DSC management flows through the VM's resource ID and public IP, which already exist.

> [!info]- Also appears as **Q312** (identical wording). Same answer.

- https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/dsc-windows
- https://learn.microsoft.com/en-us/azure/automation/automation-dsc-overview

---

## Q036 - key vault disk encryption KEK

You have an Azure virtual machine named VM1 and an Azure key vault named Vault1.
On VM1, you plan to configure Azure Disk Encryption to use a key encryption key (KEK).
You need to prepare Vault1 for Azure Disk Encryption.
Which two actions should you perform on Vault1? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** Select Azure Virtual machines for deployment.
- **B.** Create a new key.
- **C.** Create a new secret.
- **D.** Configure a key rotation policy.
- **E.** Select Azure Disk Encryption for volume encryption.

**B, E.**
- **B. Create a new key** — Azure Disk Encryption with a KEK requires an **RSA key** in the key vault; the KEK wraps the secrets that BitLocker generates, so you must create the key first.
- **E. Select Azure Disk Encryption for volume encryption** — in the vault's **Access configuration** (advanced access policies) you must enable **"Azure Disk Encryption for volume encryption"**, which grants Microsoft the compute RP permission to retrieve keys and unwrap secrets on the VM's behalf.

**Why:** ADE with a KEK uses a key-wrapping hierarchy (BitLocker key wrapped by the KEK). The vault therefore needs (1) an actual key to act as the KEK and (2) the vault-level access policy that allows Azure Disk Encryption to read keys and unwrap secrets. Both are per-vault preparation steps.

- **A.** "Azure Virtual Machines for deployment" grants vault access for *deploying VMs from the vault* (template deployment), which is not required for disk encryption — the required policy is the volume-encryption one (E).
- **C.** ADE with a KEK stores the wrapped (encrypted) BitLocker secrets in the vault automatically; creating a secret is not a preparation step you perform.
- **D.** Key rotation policy is a Key Vault feature unrelated to preparing the vault for ADE.

- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-key-vault
- https://learn.microsoft.com/en-us/azure/key-vault/general/overview

---

## Q038 - backup vault vs recovery services

You have an Azure subscription that contains the vaults shown in the following table.

![[416_91654ace-97bf-46ff-9514-008a8b37bdd1.png]]

| Name | Type |
| --- | --- |
| Backup1 | Backup vault |
| Recovery1 | Recovery Services vault |

You create a storage account that contains the resources shown in the following table.

![[415_0cddfb8f-7ace-430a-a7e7-342db61b9f9e.png]]

| Name | Type |
| --- | --- |
| cont1 | Blob container |
| share1 | File share |

To which vault can you back up cont1 and share1? To answer, select the appropriate options in the answer area.
NOTE: Each correct answer is worth one point.

![[398_5b2714ce-b0db-4ba8-8990-55f272b6c2dd.png]]

**cont1: Backup1 only.** Blob backup (both operational backup and vaulted/tiered backup) is configured through a **Backup vault** — Recovery Services vaults don't support Azure Blob backup.
**share1: Recovery1 only.** Azure file share (SMB) backup uses a **Recovery Services vault** — the Backup vault does not support file share backups.

- https://learn.microsoft.com/en-us/azure/backup/blob-backup-configure-manage
- https://learn.microsoft.com/en-us/azure/backup/backup-afs
- https://learn.microsoft.com/en-us/azure/backup/backup-overview

---

## Q049 - vm disk encryption method

You have an Azure subscription that contains a virtual machine named VM1 and an Azure key vault named KV1.
You need to configure encryption for VM1. The solution must meet the following requirements:
- Store and use the encryption key in KV1.
- Maintain encryption if VM1 is downloaded from Azure.
- Encrypt both the operating system disk and the data disks.
Which encryption method should you use?

- **A.** customer-managed keys
- **B.** Confidential disk encryption
- **C.** Azure Disk Encryption
- **D.** encryption at host

**C.** Azure Disk Encryption
**Why:** **Azure Disk Encryption (ADE)** performs encryption **inside the guest OS** — BitLocker on Windows, DM-Crypt on Linux — protecting **both the OS disk and data disks** with full-volume encryption. The keys and secrets are stored in **Azure Key Vault**, and because the encryption travels with the VM's disks, **the encryption is maintained if the VM/VHD is downloaded from Azure**.

- **A.** Customer-managed keys (disk encryption set) encrypt at the storage layer; if you download the VHD, the encryption does not travel with it and it isn't the method that guarantees persisted guest encryption.
- **B.** Confidential disk encryption applies to confidential VM SKUs with CMK at the disk level — it doesn't meet the "encryption travels with the downloaded VM" requirement.
- **D.** Encryption at host encrypts at the VM host layer with keys in Key Vault, but the encryption is not carried by the disk if it is downloaded from Azure.

- https://learn.microsoft.com/en-us/azure/security/fundamentals/encryption-overview
- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-overview

---

## Q066 - backup policy retention points

You create a Recovery Services vault backup policy named Policy1 as shown in the following exhibit:

![[23_1db2c52a-11b4-4381-9ce2-f62670a7fc81.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[411_b125b659-48bb-49bc-8e46-9d3e967558fc.png]]

Exhibit facts (Policy1): Frequency **Daily**, Time **11:00 PM**, Timezone UTC. Instant Restore — retain snapshots for **2 days**. Retention: daily backup point **30 days**; weekly backup point **Sunday** for **10 weeks**; monthly backup point — **Day Based**, on **day 1**, for **36 months**; yearly backup point — **Day Based**, in **March**, on **day 1**, for **10 years**.

Answer area — two statements with four-option drop-downs (image is 833×366; the dump's regions mark the option rows — statement 1's options at y≈108/129/150/171, statement 2's options at y≈233/254/275/296):

| Option (each drop-down) | Sunday, March 1 | Sunday, November 1 |
|---|---|---|
| 30 days | ❌ (y≈108) | ❌ (y≈233) |
| 10 weeks | ❌ (y≈129) | ❌ (y≈254) |
| **36 months** | ❌ (y≈150) | ✅ (y≈275) |
| **10 years** | ✅ (y≈171) | ❌ (y≈296) |

**Sunday, March 1 → 10 years. Sunday, November 1 → 36 months.**
**Why:** A recovery point is retained until the **longest applicable** retention expires. March 1 is a **Sunday** (weekly, 10 weeks), is **day 1 of the month** (monthly, 36 months), and falls in **March** as day 1 (yearly, 10 years) → longest = **10 years**. November 1 is a Sunday (10 weeks) and day 1 (36 months) but is not in March, so no yearly retention applies → longest = **36 months**.

- **30 days / 10 weeks** — these are real applicable schedules for both dates, but Azure Backup honors the *longest* matching retention, and both dates match a longer tier (36 months / 10 years).
- **March 1 → 36 months** — ignores the yearly policy that catches March 1 (day 1 of March) for 10 years.
- **November 1 → 10 years** — the yearly retention only triggers for backups taken in March.

- https://learn.microsoft.com/en-us/azure/backup/backup-create-recovery-services-vault
- https://learn.microsoft.com/en-us/azure/backup/quick-backup-vm-portal

---

## Q069 - backup vault policy compatibility

You have an Azure subscription that contains the vaults shown in the following table.

![[442_ce80f3f4-cf2b-477d-a7ea-941a6c1df352.png]]

You deploy the virtual machines shown in the following table.

![[441_589119cd-2e76-4b6a-884e-133f86d7fb73.png]]

You have the backup policies shown in the following table.

![[440_800f8dc3-6c8c-4a14-9f91-6d21ff222fa9.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[413_dc5eec63-073e-442f-a578-84db38b88bc6.png]]

Exhibit facts: Vault **Recovery1** — Recovery Services vault; **Backup1** — Azure Backup vault. VM1 — Windows Server, security configuration **Azure Disk Encryption**; VM2 — Linux, security configuration **Trusted launch**. Policies: Policy1 — Standard, in Recovery1; Policy2 — Enhanced, in Recovery2; Policy3 — Not applicable, in Backup1.

Answer area — three statements with Yes/No radio cells (image is 801×348; rows at y≈168/221/274, columns Yes at x≈637, No at x≈731):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| VM1 can be backed up by using Policy1. | (637,168) | (731,168) | ✅ **Yes** (637,168) |
| VM2 can be backed up by using Policy3. | (637,221) | (731,221) | ❌ **No** (731,221) |
| VM2 can be backed up by using Policy2. | (637,274) | (731,274) | ❌ **No** (731,274) |

**Yes. No. No.**
**Why:** VM1 is a standard Azure VM protected by a **Recovery Services vault** (Recovery1) using the VM workload **Standard policy** (Policy1) — Azure Disk Encryption-enabled VMs are supported for VM backup (**Yes**). Statement 2 is **No**: an **Azure Backup vault** (Backup1) protects Azure Disks, Blobs, PostgreSQL and Kubernetes — **not virtual machines**, so a VM can never use Policy3. Statement 3 is **No** as the exhibits present it: Policy2 is assigned to vault **Recovery2**, which does **not exist** in the subscription (the vaults table lists only Recovery1 and Backup1). *(Note: Policy2 is an Enhanced policy — exactly what Trusted Launch VMs require — so if a dump version shows a Recovery Services vault named Recovery2 in the vault list, statement 3 becomes Yes.)*

- **Statement 1 — "No":** Azure Disk Encryption (BitLocker/DM-Crypt in the guest) does not block Azure Backup; encrypted VMs are supported (with vault access to the Key Vault for KEK scenarios).
- **Statement 2 — "Yes":** Azure Backup vaults cannot back up VMs at all; Policy3's "Not applicable" type confirms it isn't a VM workload policy.
- **Statement 3 — "Yes" (as exhibited):** the vault Recovery2 referenced by Policy2 isn't among the subscription's vaults, so no VM can be protected with Policy2 as shown.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-enhanced-policy
- https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview
- https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix-iaas

---

## Q091 - lifecycle-versions-snapshots

You have an Azure Storage account named storage1 that contains two containers named container1 and container2. Blob versioning is enabled for both containers.
You periodically take blob snapshots of critical blobs.
You create the following lifecycle management policy.

![[38_8f6e1bb6-0b4d-4912-ad05-3a1e5ef01cdb.png]]

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "rule1",
      "type": "Lifecycle",
      "definition": {
        "actions": {
          "version": {
            "tierToCool": { "daysAfterCreationGreaterThan": 15 },
            "tierToArchive": {
              "daysAfterLastTierChangeGreaterThan": 7,
              "daysAfterCreationGreaterThan": 30
            }
          }
        },
        "filters": {
          "blobTypes": [ "blockBlob" ],
          "prefixMatch": [ "container1/" ]
        }
      }
    }
  ]
}
```

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = No, Row 2 = No, Row 3 = No.**
**Why:**
- **Snapshots: No.** The rule's actions target the `version` object level and the policy contains no `includeSnapshots: true` filter entry, so **snapshots are excluded** from lifecycle management — they are never auto-tiered to Cool after 15 days.
- **Version in container2: No.** The filter's `prefixMatch` is `container1/` only; blobs and versions in **container2** never match the rule, so no Archive move occurs.
- **Rehydrated version: No.** The `tierToArchive` action carries `daysAfterLastTierChangeGreaterThan: 7`; a version that was archived and then rehydrated is moved back to Archive **7 days after the rehydration (last tier change)**, not 30 days after. The 30-day value applies to `daysAfterCreationGreaterThan`, which is not what governs a rehydrated version's return to Archive.

- [Lifecycle management overview (conditions, includeSnapshots/includeBlobVersions, daysAfterLastTierChangeGreaterThan)](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Configure lifecycle management policy rules](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-policy-configure)

---

## Q094 - vmware-migration-next-step

You have an Azure subscription.
You plan to migrate 50 virtual machines from VMware vSphere to the subscription.
You create a Recovery Services vault.
What should you do next?

- **A.** Configure an extended network.
- **B.** Create a recovery plan.
- **C.** Deploy an Open Virtualization Application (OVA) template to vSphere.
- **D.** Configure a virtual network.

**D.** Configure a virtual network.
**Why:** The question follows the **Azure Site Recovery preparation flow** documented for VMware→Azure workloads: after you create the Recovery Services vault, the documented next preparation step on the Azure side is to **set up the target Azure network** (a VNet to which the migrated VMs will connect). Deploying the OVA (configuration server/appliance) is the subsequent *source-side* preparation step, and extended networks are configured later for failback. Note: this question is widely discussed — if the scenario instead followed the modern **Azure Migrate** flow (where no vault is manually created), the OVA appliance deployment would be the first step; the explicit Recovery Services-vault framing points to the ASR prepare-Azure sequence, making D the intended answer.

- **A.** An extended network (stretched L2 for failback scenarios) is an optional later configuration, not the next step after vault creation.
- **B.** Recovery plans orchestrate failover ordering for disaster recovery and are created near the end, after replication is configured.
- **C.** The OVA configuration server/appliance deployment belongs to source-environment preparation, which follows the Azure-side target preparation (VNet) in the ASR flow.

- [Prepare Azure resources for disaster recovery of on-premises machines (vault → network)](https://learn.microsoft.com/azure/site-recovery/tutorial-prepare-azure)
- [Migrate VMware VMs to Azure (agentless, Azure Migrate)](https://learn.microsoft.com/azure/migrate/tutorial-migrate-vmware)

---

## Q106 - backup-vault-region

You have an Azure subscription named Subscription1 that contains the resources shown in the following table.

![[52_e2609a9e-7c6a-4188-8c4e-7041be67bc9a.png]]

| Name | Type | Region | Resource group |
|---|---|---|---|
| RG1 | Resource group | West Europe | *Not applicable* |
| RG2 | Resource group | North Europe | *Not applicable* |
| Vault1 | Recovery Services vault | West Europe | RG1 |

You create virtual machines in Subscription1 as shown in the following table.

![[53_d757c6e8-4d22-45ad-b412-045fe3862686.png]]

| Name | Resource group | Region | Operating system |
|---|---|---|---|
| VM1 | RG1 | West Europe | Windows Server 2022 |
| VM2 | RG1 | North Europe | Windows Server 2022 |
| VM3 | RG2 | West Europe | Windows Server 2022 |
| VMA | RG1 | West Europe | Ubuntu Server 20.04 |
| VMB | RG1 | North Europe | Ubuntu Server 20.04 |
| VMC | RG2 | West Europe | Ubuntu Server 20.04 |

You plan to use Vault1 for the backup of as many virtual machines as possible.
Which virtual machines can be backed up to Vault1?

- **A.** VM1 only
- **B.** VM3 and VMC only
- **C.** VM1, VM2, VM3, VMA, VMB, and VMC
- **D.** VM1, VM3, VMA, and VMC only
- **E.** VM1 and VM3 only

**D.** VM1, VM3, VMA, and VMC only
**Why:** An Azure VM backup target vault must be in the **same region as the virtual machines**. Vault1 is in **West Europe**, so every VM in West Europe can be registered regardless of its resource group: VM1, VM3, VMA, and VMC (VM2 and VMB are in North Europe and can't use Vault1). Both Windows Server 2022 and Ubuntu Server 20.04 are supported Azure Backup OSes, so the OS doesn't further restrict the set.

- **A.** Omits VM3, VMA, and VMC — all in West Europe and all valid.
- **B.** Vault1 can back up Windows VMs too; VM1 is valid, and region (not resource group) is the constraint.
- **C.** Includes VM2 and VMB (North Europe) — a vault cannot back up VMs in a different region.
- **E.** Omits the two supported Ubuntu VMs in West Europe; Linux VMs are fully supported by Azure VM backup.

> [!info]- Also appears as **Q285** (identical wording). Same answer.

- [About Azure VM backup (region requirements, supported OS)](https://learn.microsoft.com/azure/backup/backup-azure-vms-introduction)
- [Azure Backup support matrix for VM backup](https://learn.microsoft.com/azure/backup/backup-support-matrix)

---

## Q119 - keyvault-managed-identity

You have an Azure subscription that contains the resources shown in the following table.

![[66_93b56a26-798b-40f4-ad14-d3c5f6d61dc6.png]]

| Name | Resource group | Type | Location |
|---|---|---|---|
| app1 | RG1 | Container app | East US |
| Vault1 | RG1 | Azure Key Vault | East US |
| Vault2 | RG1 | Azure Key Vault | West US |
| Vault3 | RG2 | Azure Key Vault | East US |

You plan to use an Azure key vault to provide a secret to app1.
What should you create for app1 to access the key vault, and from which key vault can the secret be used?
To answer, select the appropriate options in the answer area. NOTE: Each correct selection is worth one point.

**Create a: Managed identity; Use the secret from: Vault1, Vault2, or Vault3.**
**Why:** The recommended way for app1 (a container app) to authenticate to Key Vault is a **managed identity** — no stored credentials, with the identity granted `Get` permission on secrets (Key Vault Secrets User / access policy). Key Vault imposes **no region or resource-group restriction** on callers: an app in East US can retrieve secrets from a vault in West US (Vault2) or a different resource group (Vault3) as long as the managed identity is authorized on that vault. So all three vaults can serve the secret.

- [Use Key Vault references in Azure Container Apps (managed identity)](https://learn.microsoft.com/azure/container-apps/manage-secrets)
- [Managed identities for Azure resources overview](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)

---

## Q129 - key-vault-storage-key-rotation

You have an Azure subscription that contains a storage account named storage1.
You need to ensure that the access keys for storage1 rotate automatically.
What should you configure?

- **A.** a backup vault
- **B.** redundancy for storage1
- **C.** lifecycle management for storage1
- **D.** an Azure key vault
- **E.** a Recovery Services vault

**D.** an Azure key vault
**Why:** Azure Key Vault's **managed storage account keys** feature lets Key Vault take over the account's keys: it lists them, generates SAS tokens, and **automatically regenerates (rotates) the keys based on a regeneration period** you configure (e.g., every 30/60/90 days). This is the built-in mechanism for scheduled, automatic rotation of storage access keys.

- **A. / E.** Backup and Recovery Services vaults protect data (backups), they never touch access keys.
- **B.** Redundancy (LRS/ZRS/GRS...) replicates data, not keys.
- **C.** Lifecycle management rules move/delete blob data based on age — unrelated to key rotation.

- [Manage storage account keys with Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/secrets/overview-storage-keys)
- [Manage storage account access keys](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)

---

## Q131 - blob-roles-supporting-conditions

You have an Azure subscription that contains a storage account named storage1. The storage1 account contains blob data.
You need to assign a role to a user named User1 to ensure that the user can access the blob data in storage1. The role assignment must support conditions.
Which two roles can you assign to User1? Each correct answer presents a complete solution.
NOTE: Each correct selection is worth one point.

- **A.** Owner
- **B.** Storage Account Contributor
- **C.** Storage Account Backup Contributor
- **D.** Storage Blob Data Contributor
- **E.** Storage Blob Data Owner
- **F.** Storage Blob Delegator

**D.** Storage Blob Data Contributor and **E.** Storage Blob Data Owner
**Why:** Azure role assignment conditions (Azure ABAC) are supported only for specific built-in roles that include the supported data actions — for blob storage these are **Storage Blob Data Reader, Storage Blob Data Contributor, and Storage Blob Data Owner**. Both D and E grant read/write access to the blob data *and* can have conditions added to the assignment (e.g., filter on blob index tags, prefix, or custom security attributes).

- **A.** Owner is a management-plane role; it cannot access blob data and does not support conditions.
- **B.** Storage Account Contributor manages the storage account configuration — not the blob data — and does not support conditions.
- **C.** Storage Account Backup Contributor grants the permissions Azure Backup needs (listkeys, etc.) — not blob data access, no condition support.
- **F.** Storage Blob Delegator only grants the ability to create a **user delegation key** for SAS signing; it grants no access to blob data and supports no conditions.

- [Conditions for Azure role assignments (Azure ABAC)](https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview)
- [Azure built-in roles — Storage Blob Data Owner / Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#storage-blob-data-owner)

---

## Q138 - backup-vault-vs-recovery-services-vault

You have an Azure subscription that contains an Azure Backup vault named Backup1, a Recovery Services vault named Recovery1, and the resources shown in the following table.

![[90_6f6e0a82-2a90-4fd4-828f-ff435bbc7806.png]]

| Name | Type |
|---|---|
| VM1 | Virtual machine |
| Disk1 | Disk |
| App1 | Azure App Service web app |
| DB1 | Azure SQL Database |

You plan to back up the resources.
Which resource can be backed up to Backup1, and which resource can be backed up to Recovery1?
To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Two dropdowns, each listing the four resources (App1, DB1, Disk1, VM1). The dump's `correct_regions` rects map to rows:

| Dropdown | Options (rows) | Correct value |
|---|---|:---:|
| Backup1 | App1, DB1, Disk1, VM1 | ✅ **Disk1** (row 3) |
| Recovery1 | App1, DB1, Disk1, VM1 | ✅ **VM1** (row 4) |

![[91_80021371-6eed-4f15-a7b1-f88730043f83.png]]

**Backup1: Disk1 — Recovery1: VM1.**
**Why:** A **Backup vault** (new vault type, DataProtection) protects **Azure Blobs and Azure Disks** (managed disks) — so Disk1. A **Recovery Services vault** protects classic workloads: **Azure VMs**, Azure File shares, SQL Server/SAP HANA running *inside Azure VMs* — so VM1. App Service apps and standalone Azure SQL Database (PaaS) are not backup targets for either vault type.

- **App1 (App Service web app):** App Service data is protected by the platform's own backup feature, not by Backup/Recovery Services vaults.
- **DB1 (Azure SQL Database PaaS):** SQL Database has built-in automated backups and PITR — Azure Backup vaults do not protect it (only SQL Server *on Azure VMs* is backed up via a Recovery Services vault).
- Putting a disk in Recovery1 or a VM in Backup1 reverses the two vaults' supported datasource types.

- [Azure Backup overview — supported datasources per vault](https://learn.microsoft.com/en-us/azure/backup/backup-overview)
- [Backup vaults in Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview)
- [About Azure VM backup in a Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction)

---

## Q162 - azcopy-recursive-copy

You have an on-premises server that contains a folder named `D:\Folder1`.

You need to copy the contents of `D:\Folder1` to the **public** container in an Azure Storage account named `contosodata`.

Which command should you run?

- **A.** https://contosodata.blob.core.windows.net/public *(not a command)*
- **B.** `azcopy sync D:\folder1 https://contosodata.blob.core.windows.net/public --snapshot`
- **C.** `azcopy copy D:\folder1 https://contosodata.blob.core.windows.net/public --recursive`
- **D.** `az storage blob copy start-batch D:\Folder1 https://contosodata.blob.core.windows.net/public`

**C.** `azcopy copy D:\folder1 https://contosodata.blob.core.windows.net/public --recursive`
**Why:** `azcopy copy` transfers files to a blob container, and the `--recursive` flag makes it copy the folder's contents (and subfolders) instead of only files in the top level. AzCopy v10 is the supported tool for bulk, scriptable uploads of a local directory to a blob container.

- **A.** A bare container URL is not a command — it does nothing by itself.
- **B.** `azcopy sync` is designed to mirror a source and destination (and can remove files that no longer exist at the source); `--snapshot` is not a valid flag for this purpose. It is the wrong command for an initial bulk copy.
- **D.** `az storage blob copy start-batch` is an Azure CLI/PowerShell command whose syntax requires different parameters (e.g., `--source-container`, `--destination-container`) and operates **between storage accounts/containers**, not from a local Windows path as written.

> [!info]- Also appears as **Q559** with reordered options — its marked answer **C** = same option.

- [Get started with AzCopy v10](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [azcopy copy command reference](https://learn.microsoft.com/en-us/azure/storage/common/storage-ref-azcopy-copy)

---

## Q181 - recovery-services-vault-first

You need to implement a backup solution for **App1** after the application is moved.

What should you create **first**?

- **A.** a recovery plan
- **B.** an Azure Backup Server
- **C.** a backup policy
- **D.** a Recovery Services vault

**D.** a Recovery Services vault
**Why:** Every Azure Backup solution starts with a **Recovery Services vault** — it is the storage/management entity that holds backups, retains them, and contains the backup policies. Once the vault exists you create the backup policy inside it and then register/protect the VMs running App1. (After the move, App1 runs on Azure VMs, which are protected directly by Azure Backup against a vault.)

- **A.** A recovery plan belongs to **Azure Site Recovery** disaster-recovery (orchestrating failover order of VM groups) — not Azure Backup.
- **B.** Azure Backup Server is an on-premises backup product (System Center-based) — unnecessary and not the first step for backing up Azure VMs.
- **C.** A backup policy is created **inside** a Recovery Services vault; without the vault there is nowhere to create it.

- [Back up Azure VMs — create a Recovery Services vault first](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-first-look-arm)
- [Azure Backup overview](https://learn.microsoft.com/en-us/azure/backup/backup-introduction-to-azure-backup)

---

## Q194 - cross-subscription-move

You have an Azure subscription named AZPT1 that contains the resources shown in the following table:

![[100_e06f133f-bfda-4486-ba66-0324ff8bfcfc.png]]

| Name | Type |
| --- | --- |
| storage1 | Azure Storage account |
| VNET1 | Virtual network |
| VM1 | Azure virtual machine |
| VM1Managed | Managed disk for VM1 |
| RVAULT1 | Recovery Services vault for the site recovery of VM1 |

You create a new Azure subscription named AZPT2.

You need to identify **which resources can be moved to AZPT2**.

Which resources should you identify?

- **A.** VM1, storage1, VNET1, and VM1Managed only
- **B.** VM1 and VM1Managed only
- **C.** VM1, storage1, VNET1, VM1Managed, and RVAULT1
- **D.** RVAULT1 only

**C.** VM1, storage1, VNET1, VM1Managed, and RVAULT1
**Why:** All of these resource types support moving **across subscriptions**: virtual machines (a VM and its managed disks must move **together**, which is satisfied — VM1 and VM1Managed both move), managed disks, storage accounts, virtual networks, and Recovery Services vaults (moving a vault across subscriptions is supported with its caveats, e.g., registered backup/ASR items need reconfiguration).

- **A.** Excludes RVAULT1 — Recovery Services vaults can be moved across subscriptions, so the "only" is too restrictive.
- **B.** Excludes storage1, VNET1 and RVAULT1 — all three support cross-subscription moves.
- **D.** RVAULT1 alone is far too restrictive — the VM (with its disk), storage account, and VNet are all movable.

- [Move resources to a new subscription or resource group](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [Move support by resource type — Recovery Services vaults](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-support-resources)

---

## Q210 - backup-reports-diagnostics-destinations

You have an Azure subscription named Subscription1 that contains the resources shown in the following table:

![[108_5073af16-90b7-4b52-a716-03e0b660fba7.png]]

| Name | Type | Location | Resource group |
|---|---|---|---|
| RG1 | Resource group | East US | *Not applicable* |
| RG2 | Resource group | West US | *Not applicable* |
| Vault1 | Recovery Services vault | West Europe | RG1 |
| storage1 | Storage account | East US | RG2 |
| storage2 | Storage account | West US | RG1 |
| storage3 | Storage account | West Europe | RG2 |
| Analytics1 | Log Analytics workspace | East US | RG1 |
| Analytics2 | Log Analytics workspace | West US | RG2 |
| Analytics3 | Log Analytics workspace | West Europe | RG1 |

You plan to configure Azure Backup reports for Vault1.

You are configuring the Diagnostics settings for the AzureBackupReports log.

Which storage accounts and which Log Analytics workspaces can you use for the Azure Backup reports of Vault1?

To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: storage3 only.** Diagnostic settings can only archive logs to a storage account in the **same region** as the regional resource. Vault1 is in West Europe, so only storage3 (West Europe) can receive the AzureBackupReports log.

**Box 2: Analytics1, Analytics2, and Analytics3.** The location and subscription of the Log Analytics workspace is **independent** of the vault's location — the workspace may be in the same or a different region, so all three workspaces are usable.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-diagnostic-events
- https://learn.microsoft.com/en-us/azure/backup/configure-reports
- https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings

---

## Q216 - vm-backup-restore-targets

You have an Azure subscription named Subscription1 that contains two Azure virtual machines VM1 and VM2. VM1 and VM2 run Windows Server 2016.

VM1 is backed up daily by Azure Backup without using the Azure Backup agent.

VM1 is affected by ransomware that encrypts data.

You need to restore the latest backup of VM1.

To which location can you restore the backup? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: Any Windows computer that has Internet connectivity.** File recovery (item-level restore) works by downloading a script/executable that mounts the recovery point as an iSCSI volume. It can run on **any machine with a compatible OS and connectivity to the Azure recovery-point endpoints** (port 443/3260) — including an on-premises computer; it is not limited to VMs in the subscription. For a Windows Server 2016 backup, the target must be a Windows machine of the same/compatible version (e.g., WS2016 or a compatible client OS).

**Box 2: VM1 or a new Azure virtual machine only.** Full VM restore offers: **replace the existing VM** (VM1) or **create a new Azure VM** from the recovery point (or restore disks). You cannot restore a VM backup to an existing different VM (VM2) or to an arbitrary computer.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm
- https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms

---

## Q228 - key-vault-template-password

You download an Azure Resource Manager template based on an existing virtual machine. The template will be used to deploy 100 virtual machines.

You need to modify the template to reference an administrative password. You must prevent the password from being stored in plain text.

What should you create to store the password?

- **A.** an Azure Key Vault and an access policy
- **B.** an Azure Storage account and an access policy
- **C.** a Recovery Services vault and a backup policy
- **D.** Azure Active Directory (AD) Identity Protection and an Azure policy

**A.** An Azure Key Vault and an access policy

**Why:** ARM templates support `secureString` parameters whose value is retrieved from **Azure Key Vault** with a reference like `[resourceId('Microsoft.KeyVault/vaults', ...)]` + secret reference. You create a Key Vault, store the password as a secret, and use an access policy granting the deploying user/service principal permission to *Get* the secret. The password is then never in plain text in the template or parameter file.

- **B.** Storage account and access policy — storage accounts store blobs/files; they are not a secrets store and offer no templated secret reference for ARM parameters.
- **C.** Recovery Services vault and backup policy — used for Azure Backup/restore, not for storing deployment secrets.
- **D.** Azure AD Identity Protection and an Azure policy — Identity Protection detects risky sign-ins; Azure Policy enforces governance rules; neither stores a password for template deployments.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/key-vault-parameter
- https://learn.microsoft.com/en-us/azure/key-vault/general/overview

---

## Q232 - storage-firewall-connectivity

You have several Azure virtual machines on a virtual network named VNet1.

You configure an Azure Storage account as shown in the following exhibit.

![[124_5aa81735-3eb6-4946-bf18-aecfe8eeaadb.png]]

The exhibit shows the storage account's *Firewalls and virtual networks* blade: **Allow access from: Selected networks**; VNet1 is added with subnet **Prod (10.2.0.0/24, Enabled)**; the firewall address range is empty; the **exceptions** — *Allow trusted Microsoft services to access this storage account*, *Allow read access to storage logging…*, and *Allow read access to storage metrics…* — are all **unchecked**.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

NOTE: Each correct selection is worth one point.

**Box 1: never.** The account allows access only from **Selected networks**, and the only whitelisted subnet is **Prod (10.2.0.0/24)**. The VMs sit on **10.2.9.0/24**, which is not whitelisted, so service-endpoint/firewall rules never admit their traffic to the file shares.

**Box 2: never.** With VNet/firewall restrictions in place, diagnostic and backup services cannot reach the account unless **"Allow trusted Microsoft services to access this storage account"** is enabled as an exception. The exhibit shows that exception **unchecked**, so the Azure Backup service is not a trusted exception and can never access the storage account to back up the unmanaged disks.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security
- https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings

---

## Q241 - recovery-vault-backup-resources

You have an Azure subscription named Subscription1 that contains the resources shown in the following table.

![[134_9f90e705-62c2-4f90-bf75-b84871fd3caf.png]]

In storage1, you create a blob container named blob1 and a file share named share1.
Which resources can be backed up to Vault1 and Vault2? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Resources from the exhibit:

| Name | Type | Location | Resource group |
| --- | --- | --- | --- |
| RG1 / RG2 | Resource groups | West US | — |
| Vault1 | Recovery Services vault | Central US | RG1 |
| Vault2 | Recovery Services vault | West US | RG2 |
| VM1 | Virtual machine | Central US | RG2 |
| storage1 | Storage account | West US | RG1 |
| SQL1 | Azure SQL database | East US | RG2 |

Answer area — two drop-downs:

![[135_9fc21e94-ff29-45cd-acf9-bfb8b300ab1d.png]]

**Can use Vault1 for backups:**

| Option | Correct |
| --- | --- |
| **VM1 only** | ✅ |
| VM1 and share1 only | ❌ |
| VM1 and SQL1 only | ❌ |
| VM1, storage1, and SQL1 only | ❌ |
| VM1, blob1, share1, and SQL1 | ❌ |

**Can use Vault2 for backups:**

| Option | Correct |
| --- | --- |
| storage1 only | ❌ |
| **share1 only** | ✅ |
| VM1 and share1 only | ❌ |
| blob1 and share1 only | ❌ |
| storage1 and SQL1 only | ❌ |

**Vault1: VM1 only. Vault2: share1 only.**
**Why:** A Recovery Services vault can only protect workloads located in the **same Azure region** as the vault. Vault1 is in Central US, and VM1 is the only backupable resource in Central US — storage1 (West US) and SQL1 (East US) are out of region. Azure Backup for file shares and Azure SQL database backups also require regional proximity, and **blob containers cannot be backed up to Recovery Services vaults** at all. Vault2 is in West US, the same region as storage1, so its **file share share1** can be backed up to Vault2 (file share backup discovers supported storage accounts present in the same region as the vault). VM1 (Central US) and SQL1 (East US) are out of Vault2's region.

- **Vault1 – "VM1 and share1 only" / "VM1 and SQL1 only" / "VM1, storage1, and SQL1 only" / "VM1, blob1, share1, and SQL1":** share1 and storage1 are in West US and SQL1 is in East US — none is in Vault1's region (Central US). Additionally, Azure Backup does not protect blob containers (blob1) or Azure SQL *databases* through Recovery Services vaults, so no combination including them can be correct.
- **Vault2 – "storage1 only":** the protected object is the file **share1**, not the storage account as a whole; also this option omits nothing that is actually backupable besides share1 itself.
- **Vault2 – "VM1 and share1 only":** VM1 is in Central US, not in Vault2's region (West US).
- **Vault2 – "blob1 and share1 only":** blob containers cannot be backed up to Recovery Services vaults.
- **Vault2 – "storage1 and SQL1 only":** SQL1 is in East US and is not vault-backed; only share1 qualifies.

- https://learn.microsoft.com/en-us/azure/backup/backup-overview
- https://learn.microsoft.com/en-us/azure/backup/backup-afs

---
