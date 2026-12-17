---
tags: [az-104, exam-dump]
domain: "02_Storage"
topic: "Azure Files and File Sync"
questions: 34
entries: 27
qnums: [3, 6, 7, 8, 9, 28, 56, 108, 136, 209, 240, 259, 273, 280, 291, 308, 337, 339, 396, 403, 404, 422, 508, 511, 518, 534, 584]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Azure Files and File Sync

**27 questions** · Dump Q3–Q584 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q259

---

## Q003 - SMB multichannel premium LRS

You plan to create an Azure Storage account named storage1 that will contain a file share named share1.
You need to ensure that share1 can support SMB Multichannel. The solution must minimize costs.
How should you configure storage?

- **A.** Premium performance with locally-redundant storage (LRS)
- **B.** Standard performance with zone-redundant storage (ZRS)
- **C.** Premium performance with geo-redundant storage (GRS)
- **D.** Standard performance with locally-redundant storage (LRS)

**A.** Premium performance with locally-redundant storage (LRS)
**Why:** SMB Multichannel is only supported on **premium (SSD) file shares** (FileStorage account kind) — it is not available for standard (HDD) shares. Premium file shares support LRS and ZRS replication, and **LRS is the cheapest** option, so Premium + LRS satisfies both the SMB Multichannel requirement and the cost-minimization requirement.

- **B.** Standard performance file shares do **not** support SMB Multichannel.
- **C.** Premium + GRS is invalid/expensive: premium (FileStorage) accounts don't offer GRS, and geo-redundant replication is the most costly option anyway.
- **D.** Standard + LRS is the cheapest overall, but standard file shares cannot use SMB Multichannel.

- https://learn.microsoft.com/en-us/azure/storage/files/smb-performance
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview

---

## Q006 - file share identity-based access

You have an Azure subscription that contains the resources shown in the following table.

![[2_1b7f2578-d4e5-4843-8b99-ae6415d7bd50.png]]

You need to assign User1 the Storage File Data SMB Share Contributor role for share1.
What should you do first?

- **A.** Enable identity-based data access for the file shares in storage1.
- **B.** Modify the security profile for the file shares in storage1.
- **C.** Select Default to Azure Active Directory authorization in the Azure portal for storage1.
- **D.** Configure Access control (IAM) for share1.

**A.** Enable identity-based data access for the file shares in storage1.
**Why:** Data-plane RBAC roles for Azure Files such as **Storage File Data SMB Share Contributor** are only honored when **identity-based (Microsoft Entra) authentication for Azure Files** is enabled on the storage account. The first step is to enable identity-based access (Settings → File shares → Enable identity-based access, choosing AD DS / Entra Kerberos / AD join). Only after that does assigning the share-level role to User1 take effect.

- **B.** There is no "security profile" setting for file shares; this is not a real configuration step.
- **C.** "Default to Microsoft Entra authorization in the Azure portal" applies to **blob** data (how the portal authorizes blob operations), not SMB file shares.
- **D.** You will eventually configure Access control (IAM) on share1, but without identity-based access enabled at the account level the share-level role assignment has no effect — so it cannot be the *first* step.

- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-assign-share-level-permissions
- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-authorization-overview

---

## Q007 - Import Export blob destination

You have an Azure subscription named Subscription1.
You have 5 TB of data that you need to transfer to Subscription1.
You plan to use an Azure Import/Export job.
What can you use as the destination of the imported data?

- **A.** an Azure Cosmos DB database
- **B.** Azure Blob Storage
- **C.** Azure SQL Database
- **D.** the Azure File Sync Storage Sync Service

**B.** Azure Blob Storage
**Why:** The Azure Import/Export service ships physical disks to a Microsoft datacenter and copies the data onto an import destination. The supported import destinations are exactly two: **Azure Blob Storage** (block blobs and page blobs) and **Azure Files**. A 5 TB offline bulk import therefore targets a blob storage account (or, in the other variant of this question, Azure Files).

- **A.** Cosmos DB has no Import/Export disk import path; it is populated with migration tools, not shipped drives.
- **C.** Azure SQL Database is a relational PaaS database; Import/Export cannot write directly to it.
- **D.** A Storage Sync Service / Storage Sync Group is the Azure-side resource for Azure File Sync, not an Import/Export import target.

> [!info]- Also appears as **Q488** with reordered options — its marked answer **B** = "Azure Blob storage".

> [!info]- Also appears as **Q586** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q600** with reordered options — its marked answer **C** = "Azure Blob storage".

- https://learn.microsoft.com/en-us/azure/import-export/storage-import-export-service

---

## Q008 - Import Export files destination

You have an Azure subscription named Subscription1.
You have 5 TB of data that you need to transfer to Subscription1.
You plan to use an Azure Import/Export job.
What can you use as the destination of the imported data?

- **A.** Azure Data Lake Store
- **B.** Azure File Storage
- **C.** Azure SQL Database
- **D.** the Azure File Sync Storage Sync Service

**B.** Azure File Storage
**Why:** The two supported import destinations for Azure Import/Export are **Azure Blob Storage** and **Azure Files (Azure File Storage)**. With Azure Files as the destination, the drives' data is imported as files into file shares. This is the "file" flavor of the same question (the companion variant asks for the blob destination).

- **A.** Azure Data Lake Store is not an Import/Export destination (Data Lake Storage Gen2 lives in blob accounts, but "Data Lake Store" as an answer is not a supported import target).
- **C.** Azure SQL Database cannot be an import destination for shipped disks.
- **D.** The Storage Sync Service belongs to Azure File Sync (cloud tiering/migration), not to Import/Export.

> [!info]- Also appears as **Q52** with reordered options — its marked answer **C** = same option.

> [!info]- Also appears as **Q242** with reordered options — its marked answer **C** = same option.

> [!info]- Also appears as **Q461** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q548** with reordered options — its marked answer **B** = same option.

- https://learn.microsoft.com/en-us/azure/import-export/storage-import-export-service

---

## Q009 - RBAC conditions blob queue

You have an Azure subscription that contains a storage account named storage1.
You plan to use conditions when assigning role-based access control (RBAC) roles to storage1.
Which storage1 services support conditions when assigning roles?

- **A.** containers only
- **B.** file shares only
- **C.** tables only
- **D.** queues only
- **E.** containers and queues only
- **F.** file shares and tables only

**E.** containers and queues only
**Why:** Azure RBAC role assignment conditions (attribute-based access control, ABAC) are supported only for **Azure Blob Storage** (containers/blobs) and **Azure Queue Storage**. You can, for example, restrict a role assignment so a user can only write blobs whose blob index tag matches a value, or only manage specific queue message paths. Tables and file shares do not support role assignment conditions.

- **A.** Incomplete — queues are supported too.
- **B.** File shares (Azure Files) do not support ABAC conditions on role assignments.
- **C.** Table storage does not support conditions.
- **D.** Incomplete — blob containers are supported too.
- **F.** Neither file shares nor tables support conditions.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview
- https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-format

---

## Q028 - encryption scope containers only

You have an Azure Storage account named storage1.
For storage1, you create an encryption scope named Scope1.
Which storage types can you encrypt by using Scope?

- **A.** file shares only
- **B.** containers only
- **C.** file shares and containers only
- **D.** containers and tables only
- **E.** file shares, containers, and tables only
- **F.** file shares, containers, tables, and queues

**B.** containers only
**Why:** Encryption scopes let you manage encryption at the granularity of a **container or an individual blob** — you apply the scope as a default scope on a container or explicitly to a blob. The feature is documented for Blob storage; file shares, tables, and queues cannot be encrypted with an encryption scope. (Table/queue data is protected by the account-level key, which is why the account-encryption-key scope option even exists — but encryption *scopes* apply to blobs only.)

- **A.** Azure Files data is encrypted with the account-level key; it cannot be assigned an encryption scope.
- **C.** Includes file shares, which don't support scopes.
- **D.** Tables don't support encryption scopes.
- **E./F.** Tables and queues cannot use encryption scopes.

- https://learn.microsoft.com/en-us/azure/storage/blobs/encryption-scope-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/encryption-scope-manage

---

## Q056 - azcopy blob file authentication

You have an Azure Storage account named storage1 that uses Azure Blob storage and Azure File storage.
You need to use AzCopy to copy data to the blob storage and file storage in storage1.
Which authentication method should you use for each type of storage? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[406_4942b700-e39e-4625-8e85-d2110565faf0.png]]

Answer area — two drop-downs, each with three options (image is 516×283; the dump's regions mark the six option rows — Blob storage options at y≈90/106/128, File storage options at y≈199/222/244):

| Option (each drop-down) | Blob storage | File storage |
|---|---|---|
| Azure AD only | ❌ (y≈90) | ❌ (y≈199) |
| Shared access signatures (SAS) only | ❌ (y≈106) | ✅ (y≈222) |
| **Azure AD and shared access signatures (SAS)** | ✅ (y≈128) | ❌ (y≈244) |

**Blob storage: Azure AD and shared access signatures (SAS). File storage: Shared access signatures (SAS) only.**
**Why:** AzCopy v10 authorizes Blob storage with **Microsoft Entra ID (Azure AD OAuth)** — `azcopy login` — or with a **SAS token**; both are supported for blobs. For **Azure Files**, AzCopy supports only **SAS** (or account-key-derived) authorization; OAuth/Microsoft Entra credentials aren't supported for file-share data-plane operations in AzCopy.

- **Blob storage — "Azure AD only":** SAS tokens are also fully supported (and often required for anonymous or scripted access scenarios).
- **Blob storage — "SAS only":** AzCopy explicitly supports Entra ID login for blob operations.
- **File storage — "Azure AD only" / "Azure AD and SAS":** AzCopy cannot authenticate Azure Files operations with Microsoft Entra ID; a SAS token (or account key) must be supplied.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10

---

## Q108 - azure-files-ad-ds

Your network contains an on-premises Active Directory Domain Services (AD DS) domain.
The domain contains the identities shown in the following table.

![[55_b1473551-d969-430a-8034-cb9c1129e9a4.png]]

| Name | Description | In organizational unit (OU) |
|---|---|---|
| User1 | User | OU2 |
| User2 | User | OU1 |
| Group1 | Global group that contains User1 | OU1 |

You have an Azure subscription that contains a storage account named storage1. The file shares in storage1 have an identity source of AD DS and Default share-level permissions set to Enable permissions for all authenticated users and groups.
You create an Azure Files share named share1 that has the roles shown in the following table.

![[56_92fad5ef-f830-4f4c-82f5-205ea5fc74b3.png]]

| Identity | Role |
|---|---|
| User2 | Storage File Data SMB Share Reader |
| Group1 | Storage File Data SMB Share Contributor |

You have a Microsoft Entra tenant that contains a cloud-only user named User3.
You use Microsoft Entra Connect to sync OU1 from the AD DS domain to the Microsoft Entra tenant.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = Yes, Row 2 = Yes, Row 3 = No.**
**Why:**
- **User1: Yes.** With **AD DS** as the identity source, SMB clients authenticate with Kerberos against AD DS — the user only needs to exist in AD DS (Entra sync is not required). Because default share-level permissions are set to "Enable permissions for all authenticated users and groups", User1 (authenticated via AD DS, and also a member of Group1 which holds Storage File Data SMB Share Contributor) is granted share-level access.
- **User2: Yes.** User2 is in OU1 (synced to Entra) and has the explicit **Storage File Data SMB Share Reader** share-level role on share1; as an authenticated identity User2 can read content in the share.
- **User3: No.** User3 is a **cloud-only** Microsoft Entra user. The identity source is AD DS, so Kerberos authentication against AD DS is required — a cloud-only identity has no AD DS account (and syncing OU1 doesn't help, as User3 isn't in AD DS), so User3 cannot access the share.

- [Enable AD DS authentication for Azure Files (default share-level permissions)](https://learn.microsoft.com/azure/storage/files/storage-files-identity-auth-active-directory-enable)
- [Assign share-level permissions (Storage File Data SMB Share roles)](https://learn.microsoft.com/azure/storage/files/storage-files-identity-ad-ds-assign-permissions)

---

## Q136 - azure-files-identity-access-statements

You have an Azure subscription linked to a hybrid Microsoft Entra tenant. The tenant contains the users shown in the following table.

![[87_be12dcba-38ba-4e31-8da8-3cf8cdf97c80.png]]

| Name | On-premises sync enabled |
|---|---|
| User1 | No |
| User2 | Yes |

You create the Azure Files shares shown in the following table.

![[88_a648edda-22b0-4007-9136-95f8c85da230.png]]

| Name | Storage account |
|---|---|
| share1 | contoso2024 |
| share2 | contoso2024 |
| share3 | contoso2025 |

You configure identity-based access for contoso2024 as shown in the following exhibit.

![[456_b03fbc87-9a92-4b67-89e0-c0ae8ae62993.png]]

(Exhibit: Step 1 Active Directory source = **Active Directory — Enabled** (on-prem AD DS); the portal notes *"Azure Active Directory (Azure AD) is not a domain controller... User accounts solely based in Azure AD are currently not supported."* Step 2 default share-level permission = **Enable permissions for all authenticated users and groups** with role **Storage File Data SMB Share Contributor**.)

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

3 statements × 2 radio cells (Yes/No). The dump's `correct_regions` rects map to columns (x≈545 = Yes, x≈643 = No) and rows (y≈106, 152, 196):

| Statement | Yes | No |
|---|:---:|:---:|
| User1 can access the content in share1. | | ✅ |
| User2 can access the content in share2. | ✅ | |
| User2 can access the content in share3. | | ✅ |

**No, Yes, No.**
**Why:**
- **Statement 1 (No):** contoso2024 is configured for **on-premises Active Directory (AD DS)** authentication. With AD DS auth, the user account must exist in the on-premises AD (synced/hybrid identity). User1 is cloud-only (sync disabled) — AD-only Azure users aren't supported for this access method, so User1 gets no access.
- **Statement 2 (Yes):** User2 is synced from the on-premises AD, so its AD identity can Kerberos-authenticate against contoso2024. The default share-level permission ("Enable permissions for all authenticated users and groups" = Storage File Data SMB Share Contributor) grants share2 access to every authenticated identity, so User2 can access it (NTFS/ACLs permitting).
- **Statement 3 (No):** share3 lives in **contoso2025**, for which no identity-based authentication was configured — it stays in default key-based mode, so there is no identity-based path for User2.

- Marking statement 1 "Yes" ignores the portal's explicit note that solely Azure AD-based users are not supported with AD DS authentication.
- Marking statement 2 "No" ignores that the default share-level permission is enabled for all authenticated (AD) identities.
- Marking statement 3 "Yes" ignores that only contoso2024 has identity-based access enabled, not contoso2025.

- [Enable Active Directory Domain Services authentication on Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-active-directory-enable)
- [Overview of identity-based authentication options for Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth)
- [Assign share-level permissions for Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-active-directory-enable#assign-share-level-permissions-to-groups-or-users)

---

## Q209 - azcopy-auth-blob-files

You have an Azure Storage account named storage1 that uses Azure Blob storage and Azure File storage.

You need to use AzCopy to copy data to the blob storage and file storage in storage1.

Which authentication method should you use for each type of storage? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: Azure Active Directory (Azure AD) and shared access signatures (SAS) only.** AzCopy v10 can authorize Blob storage transfers with either Microsoft Entra ID (OAuth tokens via `azcopy login`) or a SAS token appended to the blob endpoint.

**Box 2: Shared access signatures (SAS) only.** For Azure Files, AzCopy supports **only SAS token** authorization — there is no OAuth/Entra-ID path for file share commands (SAS can be generated with the account key, e.g. `azcopy login` is not used for file shares).

- https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10
- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview

---

## Q240 - azure-file-sync-sequence

You have an on-premises file server named Server1 that runs Windows Server 2016.

You have an Azure subscription that contains an Azure file share.

You deploy an Azure File Sync Storage Sync Service, and you create a sync group.

You need to synchronize files from Server1 to Azure.

Which three actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.



- https://learn.microsoft.com/en-us/azure/storage/files/storage-sync-files-deployment-guide
- https://learn.microsoft.com/en-us/azure/storage/files/

---

## Q259 - file-sync-endpoint-availability

You have an Azure File sync group that has the endpoints shown in the following table.

| Name | Type |
| --- | --- |
| Endpoint1 | Cloud endpoint |
| Endpoint2 | Server endpoint |
| Endpoint3 | Server endpoint |

![[162_cc4e0d55-5f00-44aa-a57b-7a22fe3a7083.png]]

Cloud tiering is enabled for Endpoint3.
You add a file named File1 to Endpoint1 and a file named File2 to Endpoint2.
On which endpoints will File1 and File2 be available within 24 hours of adding the files? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[163_89af4556-f0d7-4f75-bbf8-01c751cf9f68.png]]

**File1 (added to Endpoint1 — the cloud endpoint):**

| Option | Correct |
| --- | --- |
| Endpoint1 only | ❌ |
| Endpoint3 only | ❌ |
| **Endpoint2 and Endpoint3 only** | ✅ |
| Endpoint1, Endpoint2, and Endpoint3 | ❌* |

**File2 (added to Endpoint2 — a server endpoint):**

| Option | Correct |
| --- | --- |
| Endpoint2 only | ❌ |
| Endpoint3 only | ❌ |
| Endpoint2 and Endpoint3 only | ❌ |
| **Endpoint1, Endpoint2, and Endpoint3** | ✅ |

\* The file added to the cloud endpoint is trivially present on Endpoint1; the answer marks the endpoints it reaches **via sync**.

**File1: Endpoint2 and Endpoint3 only. File2: Endpoint1, Endpoint2, and Endpoint3.**
**Why:** All endpoints in a sync group stay in sync with each other (multi-master). Files added **directly to the Azure file share (cloud endpoint, Endpoint1)** are not detected immediately — a **change detection job runs only once every 24 hours** — after which File1 is synced **down to both server endpoints, Endpoint2 and Endpoint3**. Cloud tiering on Endpoint3 does not prevent availability: newly synced/tiered files remain accessible (the agent recalls content on access; for new/tiered files the namespace still syncs). File2 is added on a **server endpoint**, where changes are detected **nearly immediately** and synced to the cloud endpoint (Endpoint1) and the other server endpoint (Endpoint3) — so File2 ends up available on **all three endpoints** well within 24 hours.

- **File1 – "Endpoint3 only":** nothing causes a cloud-side change to sync to Endpoint3 but skip Endpoint2; both are server endpoints of the same sync group.
- **File1 – "Endpoint1 only":** ignores the 24-hour change detection job, which does pick up direct cloud changes and sync them down.
- **File1 – "Endpoint1, Endpoint2, and Endpoint3":** the file is present on Endpoint1 by construction; the exam's key is the set of endpoints it is *replicated to* within 24 hours.
- **File2 – "Endpoint2 only" / "Endpoint3 only" / "Endpoint2 and Endpoint3 only":** server-side changes sync almost immediately to the cloud endpoint as well, so File2 is available on Endpoint1 too — any subset omitting an endpoint is incomplete.

- https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-deployment-guide
- https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-planning
- https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview

---

## Q273 - file-sync-conflict-replication

You have a sync group named Sync1 that has a cloud endpoint. The cloud endpoint includes a file named File1.txt.
Your on-premises network contains servers that run Windows Server 2016. The servers are configured as shown in the following table.

| Name | Share | Share contents |
| --- | --- | --- |
| Server1 | Share1 | File1.txt, File2.txt |
| Server2 | Share2 | File2.txt, File3.txt |

![[177_7aaa815f-fadc-43cf-a553-d055a4f815bd.png]]

You add Share1 as an endpoint for Sync1. One hour later, you add Share2 as an endpoint for Sync1.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[467_ded22bc6-2474-4cfd-b121-8613bc6be3b8.png]]

| Statement | Yes | No |
| --- | --- | --- |
| On the cloud endpoint, File1.txt is overwritten by File1.txt from Share1. | ✅ | ❌ |
| On Server1, File1.txt is overwritten by File1.txt from the cloud endpoint. | ❌ | ✅ |
| File1.txt from Share1 replicates to Share2. | ✅ | ❌ |

**1. Yes. 2. No. 3. Yes.**
**Why:**
- **Statement 1 (Yes):** Adding a server endpoint whose share already contains files **merges** the server's namespace with the cloud endpoint. Share1's File1.txt is synced **up** to the cloud endpoint, replacing the previously stored cloud copy of File1.txt (where versions differ, File Sync keeps both — the newest write keeps the original name, and the older version is preserved as a conflict file such as `File1-Server1.txt`).
- **Statement 2 (No):** The reverse does not happen — during initial sync the cloud endpoint does **not** push its older File1.txt over Server1's copy and overwrite it; the losing version is preserved as a conflict file rather than being force-overwritten.
- **Statement 3 (Yes):** Share2 is added an hour later, by which time Share1's content (including File1.txt) has synced to the cloud endpoint. When Share2 joins the sync group, the cloud's File1.txt — originating from Share1 — syncs **down** to Share2. Share2 never contained File1.txt, so there is no conflict: the file replicates.

- **Statement 1 – "No":** ignores the namespace merge when adding a server endpoint whose files overlap existing cloud content — the Share1 version does end up as File1.txt in the cloud.
- **Statement 2 – "Yes":** assumes a bidirectional overwrite during initial sync; in reality Azure File Sync preserves both versions (conflict files) instead of the cloud overwriting the server's winning copy.
- **Statement 3 – "No":** misses that endpoints added later receive the synced namespace — File1.txt (from Share1, via the cloud hub) lands on Share2.

- https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-planning
- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-faq

---

## Q280 - file-share-unc-path

You have an Azure subscription named Subscription1.
You create an Azure Storage account named contosostorage, and then you create a file share named data.
Which UNC path should you include in a script that references files from the data file share? To answer, drag the appropriate values to the correct targets.
Each value may be used once, more than once or not at all. You may need to drag the split bar between panes or scroll to view content.
NOTE: Each correct selection is worth one point.

Values available to drag:

![[468_f9217bdd-ab87-4136-beee-c1762dd0cdd9.png]]

`blob` · `contosostorage` · `file` · `portal.azure.com` · `blob.core.windows.net` · `data` · `file.core.windows.net` · `subscription1`

Answer area template: `\\[Box1].[Box2]\[Box3]`

**Correct placement:**

| Target | Value |
| --- | --- |
| Box 1 | **contosostorage** |
| Box 2 | **file.core.windows.net** |
| Box 3 | **data** |

Resulting path: `\\contosostorage.file.core.windows.net\data`

**Box 1: contosostorage. Box 2: file.core.windows.net. Box 3: data.**
**Why:** Azure file shares are accessed over SMB via the storage account's fully qualified domain: `\\<storageaccount>.file.core.windows.net\<sharename>`. The account name is **contosostorage**, the **file** service endpoint suffix is `file.core.windows.net`, and the share created is named **data** — producing `\\contosostorage.file.core.windows.net\data`. This matches the standard connection command Azure shows for a share, e.g. `net use Z: \\myazurefileaccount.file.core.windows.net\myazurefiles /u:AZURE\myazurefileaccount <key>`.

- **blob / blob.core.windows.net:** the Blob service endpoint (`*.blob.core.windows.net`) is for containers/blobs accessed via REST — not for SMB file shares.
- **file:** only the suffix host token `file.core.windows.net` is valid in the UNC path; the bare word `file` is not a target value.
- **portal.azure.com:** the management portal endpoint has nothing to do with SMB data-plane access.
- **subscription1:** subscriptions are billing/management scopes, never part of a storage endpoint.

- https://learn.microsoft.com/en-us/azure/storage/files/storage-how-to-use-files-windows
- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction

---

## Q291 - file-sync-endpoints-group1

You have an Azure subscription that includes the following Azure file shares:

![[193_4af37734-d7e5-44b2-a61b-6be6e97c7bf4.png]]

| Name | In storage account | Location |
|---|---|---|
| share1 | storage1 | West US |
| share2 | storage1 | West US |

You have the following on-premises servers:

![[194_7a80789d-acf3-451a-9987-9b44596a2a5f.png]]

| Name | Folders |
|---|---|
| Server1 | D:\Folder1, E:\Folder2 |
| Server2 | D:\Data |

You create a Storage Sync Service named Sync1 and an Azure File Sync group named Group1. Group1 uses **share1** as a cloud endpoint.
You register Server1 and Server2 in Sync1. You add **D:\Folder1 on Server1** as a server endpoint of Group1.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

- **Statement 1: No.** A sync group can have **exactly one cloud endpoint**, and an Azure file share can belong to only one sync group. share1 is already Group1's cloud endpoint, so share2 cannot join Group1 (it would need its own sync group).
- **Statement 2: No.** Azure File Sync allows **only one server endpoint per registered server within a sync group** — a sync group can contain multiple server endpoints, but they must be on **different registered servers**. Server1 already contributes D:\Folder1 to Group1, so E:\Folder2 on Server1 cannot be added to the same sync group (it would require a second sync group).
- **Statement 3: Yes.** Server2 is registered to Sync1 and has no server endpoint in Group1 yet. Its D:\Data path is a valid non-overlapping folder, so it can be added as a server endpoint of Group1 — giving Group1 the one cloud endpoint plus server endpoints on different servers.

- https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-planning
- https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-deployment-guide
- https://learn.microsoft.com/en-us/answers/questions/1005526/regarding-azure-file-sync-and-sync-group

---

## Q308 - sas-file-access

You have an Azure subscription named Subscription1.
In Subscription1, you create an Azure file share named share1.
You create a shared access signature (SAS) named SAS1 as shown in the following exhibit:

![[222_eb0b9d6e-39a3-4348-bafb-7e08c6440da3.png]]

SAS1 (account SAS, generated for the account): Allowed services: **File only**; Allowed resource types: Service, Container, Object (all); Allowed permissions: **Read, Write, List** (no Delete/Add/Create); Start **2018-09-01 14:00**, End **2018-09-14 14:00** (UTC+02:00); Allowed IP addresses: **193.77.134.10–193.77.134.50**; Allowed protocols: **HTTPS only**; Signing key: key1.

To answer, select the appropriate options in the answer area.

- **Box 1: will have no access.** The date (Sept 2) is inside the validity window, and Storage Explorer talks over HTTPS (allowed) — but the client's IP **193.77.134.1 is outside the allowed range** (193.77.134.**10**–50). The SAS is rejected, so access is denied.
- **Box 2: will have no access.** The IP (193.77.134.50) is in range and the date (Sept 10) is valid — but `net use` connects to an Azure file share over **SMB (port 445)**, while SAS1 restricts traffic to **HTTPS only**. An SMB connection cannot use this SAS, so the connection is denied despite the Read/Write/List permissions.

- **will be prompted for credentials** — SAS failures surface as authorization errors (403), not authentication prompts.
- **will have read, write, and list access** — permissions are right for the File service, but the IP restriction (Box 1) and the HTTPS-only restriction against SMB (Box 2) each invalidate the SAS before any permission check passes.
- **will have read-only access** — SAS permissions are all-or-nothing per signature; a rejected SAS grants nothing.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview
- https://learn.microsoft.com/en-us/rest/api/storageservices/delegating-access-with-a-shared-access-signature

---

## Q337 - file-sync-subscription-prep

You have an Azure subscription that contains an Azure file share.
You have an on-premises server named Server1 that runs Windows Server 2016.
You plan to set up Azure File Sync between Server1 and the Azure file share.
You need to prepare the subscription for the planned Azure File Sync.
Which two actions should you perform in the Azure subscription? To answer, drag the appropriate actions to the correct targets.
Each action may be used once, more than once, or not at all. You may need to drag the split bar between panes or scroll to view content.
NOTE: Each correct selection is worth one point.

**First action: Create a Storage Sync Service → Second action: Create a sync group.**
**Why:** Deploying Azure File Sync requires first deploying the **Storage Sync Service** resource into the subscription (it is the top-level resource; you can't create sync groups without it), and then creating a **sync group**, which is the logical container that ties the **cloud endpoint** (the Azure file share) to one or more **server endpoints**. Installing the agent and running Server Registration are performed **on Server1** (the Windows Server), not in the Azure subscription, so they are not the two subscription actions.

- [Deploy Azure File Sync (Storage Sync Service and sync group)](https://learn.microsoft.com/en-us/azure/storage/files/storage-sync-files-deployment-guide)
- [Planning for an Azure File Sync deployment](https://learn.microsoft.com/en-us/azure/storage/files/storage-sync-files-planning)

---

## Q339 - sync-group-endpoints

You have an Azure subscription that contains the file shares shown in the following table.
*(Exhibit — share1, share2, share3 on Azure file shares — not included in this export)*
You have the on-premises file shares shown in the following table.
*(Exhibit — data1 on Server1, data2 on Server2, data3 on Server3 — not included in this export)*
You create an Azure file sync group named Sync1 and perform the following actions:
- Add share1 as the cloud endpoint for Sync1.
- Add data1 as a server endpoint for Sync1.
- Register Server1 and Server2 to Sync1.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[255_7e8a2036-eef6-484e-a7dd-6c196bdfb3c6.png]]
*(Answer area exhibit — three statements with Yes/No radio buttons)*

| Statements | Yes | No |
|---|---|---|
| You can add share3 as an additional cloud endpoint for Sync1. | | ✅ |
| You can add data2 as an additional server endpoint for Sync1. | ✅ | |
| You can add data3 as an additional server endpoint for Sync1. | | ✅ |

**Statement 1: No. Statement 2: Yes. Statement 3: No.**
**Why:**
- **Statement 1 (No):** A sync group contains **exactly one cloud endpoint** (the Azure file share). share1 is already the cloud endpoint of Sync1, so share3 cannot be added as a second cloud endpoint — you would need a separate sync group.
- **Statement 2 (Yes):** data2 is on Server2, which **is registered** to the sync group. A registered server can host multiple server endpoints in a sync group, so data2 can be added.
- **Statement 3 (No):** data3 is on Server3, which was **not registered** to Sync1; a server endpoint requires the server to be registered with the same Storage Sync Service first.

- [Deploy Azure File Sync (create a sync group and cloud endpoint)](https://learn.microsoft.com/en-us/azure/storage/files/storage-sync-files-deployment-guide)
- [Planning for an Azure File Sync deployment](https://learn.microsoft.com/en-us/azure/storage/files/storage-sync-files-planning)

---

## Q396 - view-arm-template-rg-blade

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure subscription that includes a storage account, a resource group, a blob container and a file share.
A colleague named Jon Ross makes use of a solitary Azure Resource Manager (ARM) template to deploy a virtual machine and an additional Azure Storage account.
You want to review the ARM template that was used by Jon Ross.
**Solution:** You access the Resource Group blade.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

**Why:** Every template deployment is recorded in the deployment history of the resource group it deployed to. From the **Resource Group blade → Deployments**, you can open the deployment Jon Ross made and view (or export) the exact ARM template and parameters that were used. The Resource Group blade therefore gives you access to the deployed template, so the solution meets the goal.

- **B. (No)** Incorrect — the deployment history (and its template) is reachable from within the resource group, so accessing the Resource Group blade is sufficient to review the template.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-templates
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/quickstart-create-templates-use-the-portal

---

## Q403 - arm-template-vm-blade

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure subscription that includes a storage account, a resource group, a blob container and a file share.
A colleague named Jon Ross makes use of a single Azure Resource Manager (ARM) template to deploy a virtual machine and an additional Azure Storage account.
You want to review the ARM template that was used by Jon Ross.
**Solution:** You access the Virtual machine blade.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The ARM template used for a deployment is not surfaced from the Virtual machine blade. The deployment template is reviewed by going to the **resource group → Deployments → (the deployment) → Template**, or by using **Resource group → Export template** / **Resource group → Automation script**. The VM blade only exposes the VM's current resource configuration (and Export template there regenerates a template from current state, not the one Jon Ross actually ran, which also deployed an additional storage account).

- **A. Yes** — the Virtual machine blade does not present the original deployment's template; the correct entry point is the resource group's *Deployments* section (or resource-group level Export template).

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-templates
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-history

---

## Q404 - arm-template-container-blade

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure subscription that includes a storage account, a resource group, a blob container and a file share.
A colleague named Jon Ross makes use of a single Azure Resource Manager (ARM) template to deploy a virtual machine and an additional Azure Storage account.
You want to review the ARM template that was used by Jon Ross.
**Solution:** You access the Container blade.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** A blob container's blade (Storage account → Containers → container) manages the container's blobs, access level, and settings — it contains no information about the ARM template used to deploy resources. To review the original deployment template, use the **resource group blade → Deployments → select the deployment → Template**, or **Export template** at the resource-group (or subscription) level.

- **A. Yes** — the Container blade has no link to deployment templates; the template lives in the resource group's deployment history.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-history
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-templates

---

## Q422 - file-share-smb-roles

You have an Azure subscription that contains a storage account named storage1. The subscription is linked to an Azure Active Directory (Azure AD) tenant named contoso.com that syncs to an on-premises Active Directory domain.
The domain contains the security principals shown in the following table.

| Name | Type |
|---|---|
| User1 | User |
| Computer1 | Computer |

In Azure AD, you create a user named User2.
The storage1 account contains a file share named share1 and has the following configurations.

![[290_a8fd3dc5-8f9f-402d-8531-9ce1b5406755.png]]

```json
"kind": "StorageV2",
"properties": {
  "azureFilesIdentityBasedAuthentication": {
    "directoryServiceOptions": "AD",
    "activeDirectoryProperties": {
      "domainName": "Contoso.com",
      "netBiosDomainName": "Contoso.com",
      "forestName": "Contoso.com",
    }
  }
}
```

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[493_191ea8f6-76c8-451f-8856-ef36736c02d3.png]]

| Statements | Yes | No |
|---|---|---|
| You can assign the Storage File Data SMB Share Contributor role to User1 for share1. | ☑ | ☐ |
| You can assign the Storage File Data SMB Share Reader role to Computer1 for share1. | ☐ | ☑ |
| You can assign the Storage File Data SMB Share Elevated Contributor role to User2 for share1. | ☐ | ☑ |

> Note: the dump's hot-area regions enumerate every cell of the answer area, so the correct cells above are derived from the exhibits and official docs, not from the dump's marking.

**Yes; No; No**
**Why:**
- **User1 — Yes.** The share uses **on-premises AD DS authentication** (`directoryServiceOptions: "AD"`), and share-level permissions are granted by assigning the *Storage File Data SMB Share Contributor* role to an Azure AD identity that represents the same hybrid identity. User1 exists in the on-premises AD domain and is synced to the contoso.com tenant, so the assignment is valid.
- **Computer1 — No.** On-premises AD DS (and Microsoft Entra Kerberos) authentication **does not support authentication against computer accounts**, and computer objects have no usable Azure AD security principal for RBAC — you cannot assign these file-share roles to a computer (computer accounts can only fall back to the *default share-level permission*).
- **User2 — No.** User2 was created directly in Azure AD. Microsoft Entra sync is one-way (AD → Azure AD), so User2 is a **cloud-only identity** with no object in the on-premises AD DS. Microsoft documents that identities used for AD DS-authenticated Azure file shares "must be a hybrid identity that exists in both on-premises AD DS and Azure AD" — a cloud-only identity cannot be used. (Cloud-only identities would require switching the account to Microsoft Entra Kerberos authentication.)

- **User1 = No** — hybrid users are precisely the identities supported for share-level RBAC with AD DS auth.
- **Computer1 = Yes** — computer accounts are excluded from RBAC for Azure Files.
- **User2 = Yes** — although the portal will technically accept the assignment, per Microsoft docs the identity must be hybrid (present in both AD DS and Azure AD); User2 is not, so the answer key is No. *(Community discussions split on this cell; the docs-grounded answer is No.)*

- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-ad-ds-assign-permissions
- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview

---

## Q508 - storage-roles-blob-data

You have an Azure Subscription that contains a storage account named storageacct1234 and two users named User1 and User2.

You assign User1 the roles shown in the following exhibit.

![[329_3eb6d2b1-0610-4435-8818-77a205ecc1f0.png]]

Role assignments for User1 on storageacct1234:
- **Reader** — scope: Resource group (inherited)
- **Storage Blob Data Contributor** — scope: This resource

Which two actions can User1 perform? Each correct answer presents a complete solution.

- **A.** Assign roles to User2 for storageacct1234.
- **B.** Upload blob data to storageacct1234. ✅
- **C.** Modify the firewall of storageacct1234.
- **D.** View blob data in storageacct1234. ✅
- **E.** View file shares in storageacct1234.

**B and D.** Upload blob data — and — view blob data

**Why:** **Storage Blob Data Contributor** grants the data actions to read, write, and delete blob containers and blob data, so User1 can both upload and view blob data in storageacct1234. The inherited **Reader** role only supplies management-plane read access (`*/read`) so User1 can navigate to the storage account in the portal, but it provides **no data actions** — neither Azure Files data nor any write/management capability.

- **A.** Assigning roles requires `Microsoft.Authorization/roleAssignments/write` (Owner or User Access Administrator). Reader + Storage Blob Data Contributor grant no authorization-management actions.
- **C.** Changing the storage account firewall is a management-plane write operation, which Reader cannot perform.
- **E.** Accessing file share data requires a Storage File Data role (e.g., Storage File Data SMB Share Reader/Contributor). Reader only exposes file-share metadata, not the file shares' contents, and the exam intends "view file shares" as accessing the shares' data.

- [Azure built-in roles — storage](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage)
- [Authorize access to blob data with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)

---

## Q511 - ad-ds-auth-file-shares

You have an Azure subscription named Subscription1 that contains a storage account named storage1. The storage1 account contains a file share named share1.

The subscription is linked to a hybrid Azure Active Directory (Azure AD) tenant that contains a security group named Group1.

You need to grant Group1 the Storage File Data SMB Share Elevated Contributor role for share1.

What should you do first?

- **A.** Enable Active Directory Domain Service (AD DS) authentication for storage1.
- **B.** Grant share-level permissions by using File Explorer.
- **C.** Mount share1 by using File Explorer.
- **D.** Create a private endpoint.

**A.** Enable Active Directory Domain Service (AD DS) authentication for storage1

**Why:** The Storage File Data SMB Share Elevated Contributor role is a **share-level Azure RBAC role that only works with identity-based authentication** — specifically on-premises AD DS (the scenario's hybrid tenant is synced with AD DS). Until AD DS authentication is enabled and the storage account is domain-joined, SMB-based identity access and share-level RBAC roles have no effect. Enabling AD DS authentication on storage1 is therefore the first step; only afterwards do you assign the role and tune NTFS/share permissions.

- **B.** File Explorer share/NTFS permissions are configured *after* identity-based auth is enabled and the share is mounted — they are a later step, not the first.
- **C.** Mounting share1 requires working authentication first; without AD DS authentication there is no identity context to mount with.
- **D.** A private endpoint changes network reachability, not authentication; it doesn't unlock identity-based share-level roles.

- [Enable AD DS authentication for Azure file shares](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-ad-ds-enable)
- [Identity-based authentication for Azure Files (overview)](https://learn.microsoft.com/en-us/azure/storage/files/identity-based-authentication-overview)

---

## Q518 - azcopy-auth-blob-file

You have an Azure subscription that contains the storage accounts shown in the following table.

![[551_0c9381c7-b283-4d56-8c95-77b0f79fffa5.png]]

| Name | Azure Active Directory (Azure AD) authentication | Contents |
|---|---|---|
| storage1 | Enabled | A blob container named container1 that has a public access level of No public access |
| storage2 | Enabled | A file share named share1 |

You plan to use AzCopy to copy a blob from container1 directly to share1.

You need to identify which authentication method to use when you use AzCopy.

What should you identify for each account? To answer, drag the appropriate authentication methods to the correct accounts.

Drag items: **OAuth**, **Anonymous**, **A storage account access key**, **A shared access signature (SAS) token**

Correct placement:

| Account | Authentication method |
|---|---|
| storage1 (source blob) | **A shared access signature (SAS) token** ✅ |
| storage2 (destination file share) | **A shared access signature (SAS) token** ✅ |

**storage1: A shared access signature (SAS) token — storage2: A shared access signature (SAS) token.**

**Why:** Per the AzCopy authorization table, **Blob storage supports Azure AD and SAS, but File storage supports SAS only** — AzCopy v10 does not support Azure AD (OAuth) authentication for Azure Files, so the destination share must be reached with a SAS token. For this cross-storage-account direct copy, the exam key (and the AzCopy docs note that source URLs in account-to-account copies must carry a SAS token) expects the source blob URL to also be authorized with a SAS token, yielding SAS on both accounts.

> ⚠️ Note: for a plain blob read, AzCopy could alternatively authenticate with Azure AD (`azcopy login` + OAuth); the circulated dump key nonetheless places a SAS token on both accounts because of the file-share destination and the cross-account copy requirement.

- **OAuth:** valid for Blob storage but **not** for Azure Files with AzCopy — fails for storage2.
- **Anonymous:** container1 has "No public access", so unauthenticated access is impossible.
- **A storage account access key:** AzCopy v10 doesn't take bare account keys as a URL authorization method for this operation (the URL must carry a SAS token); it's not the supported path for either endpoint here.

- [Get started with AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [azcopy copy reference](https://learn.microsoft.com/en-us/azure/storage/common/storage-ref-azcopy-copy)

---

## Q534 - file-share-identity-access

You need to ensure that you can grant Group4 Azure RBAC read only permissions to all the Azure file shares.

What should you do?

*(Scenario: file shares are hosted on storage1, storage2, and storage4; the file shares on storage2 do not currently use identity-based authentication.)*

- **A.** On storage2, enable identity-based access for the file shares.
- **B.** Recreate storage2 and set Hierarchical namespace to Enabled.
- **C.** On storage1 and storage4, change the Account kind type to StorageV2 (general purpose v2).
- **D.** Create a shared access signature (SAS) for storage1, storage2, and storage4.

**A.** On storage2, enable identity-based access for the file shares.

**Why:** Azure RBAC roles for file share data (e.g., *Storage File Data SMB Share Reader*) can only be assigned and honored on Azure file shares when **identity-based authentication** is enabled for those shares. Enabling identity-based access on storage2 brings all of its shares into the identity-based model so a single Azure RBAC assignment to Group4 covers them; storage1 and storage4 already support identity-based access, so no change is needed there.

- **B.** Hierarchical namespace (ADLS Gen2) is a Blob-only feature; it neither applies to Azure Files nor is required for RBAC on file shares, and it forces a full account recreation.
- **C.** The account *kind* is irrelevant for file-share RBAC — what gates it is identity-based access on the share; storage1/storage4 changes accomplish nothing.
- **D.** SAS tokens are key-derived, time-limited access credentials — not Azure RBAC, not group-based, and they violate the least-privilege/central-access goal.

- [Identity-based authentication options for Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview)
- [Azure built-in roles for Storage](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage)

---

## Q584 - sas-key1-storage-access

You have an Azure subscription that contains a user named User1 and a storage account named storage1. The storage1 account contains the resources shown in the following table.

![[368_d86a5dad-9a13-4973-a214-bc375bf672a0.png]]

| Name | Type |
|---|---|
| container1 | Container |
| folder1 | File share |
| Table1 | Table |

User1 is assigned the following roles for storage1:
- Storage Blob Data Reader
- Storage Table Data Contributor
- Storage File Data SMB Share Contributor

For storage1, you create a shared access signature (SAS) named SAS1 that has the settings shown in the following exhibit.

![[369_8c7f5994-6967-432b-af24-6a023ee3b4cb.png]]

SAS1 facts: **Allowed services: Table only** (Blob/File/Queue unchecked) · resource types Service/Container/Object · permissions Read, Write, Delete, List, Add, Create, Update · signing key **key1**.

To which resources can User1 write by using SAS1 and key1? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (two drop-downs, identical choices):

![[370_7df8eb5a-ba80-4e1c-b5e4-e5080c950e3d.png]]

| Option | Box key1 | Box SAS1 |
|---|---|---|
| Table1 only | | ✅ |
| Table1 and container1 only | | |
| folder1 and Table1 only | | |
| folder1 and container1 only | | |
| **Table1, folder1, and container1** | ✅ | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**key1 → Table1, folder1, and container1.** The **storage account key** is the master credential: it grants full control over every service in the account (blobs, files, tables, queues) and bypasses RBAC and SAS restrictions entirely. With key1, User1 can write to the blob container, the file share, and the table.
**SAS1 → Table1 only.** SAS1 is an account-level SAS signed with key1, but its **Allowed services** list contains **only Table**. RBAC roles (Blob Data Reader, etc.) are irrelevant when authenticating with a SAS — the SAS's own permissions govern. The SAS includes Write/Add/Create/Update, so writes succeed — but only against the Table service (Table1).

- **Table1 only (key1 box)** — key1 is not constrained by SAS services or RBAC roles; it reaches all three resources.
- **Table1 and container1 only / folder1 and container1 only** — SAS1 doesn't allow the Blob or File service at all, so container1/folder1 writes fail with the SAS.
- **folder1 and Table1 only (SAS1 box)** — adds the file share, which the SAS cannot authorize (File service unchecked).
- **Table1, folder1, and container1 (SAS1 box)** — would require Blob and File in Allowed services; also, User1's Blob role is *Reader* (no write), but that's moot since the SAS itself excludes Blob.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage

---
