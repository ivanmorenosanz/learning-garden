---
tags: [az-104, exam-dump]
domain: "02_Storage"
topic: "Blob storage, lifecycle and tiers"
questions: 24
entries: 23
qnums: [43, 76, 86, 92, 231, 271, 278, 315, 369, 413, 416, 446, 449, 454, 479, 521, 547, 558, 562, 564, 588, 589, 599]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Blob storage, lifecycle and tiers

**23 questions** · Dump Q43–Q599 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q043 - blob access RBAC conditions

You have an Azure subscription named Sub1 that contains the blob containers shown in the following table.

![[421_55f837f8-7a45-4d03-93ed-7c14db9ee921.png]]

Sub1 contains two users named User1 and User2. Both users are assigned the Reader role at the Sub1 scope.

You have a condition named Condition1 as shown in the following exhibit.

![[420_caa4553d-6d7d-4e8b-a5bc-168d8bc4fd01.png]]

You have a condition named Condition2 as shown in the following exhibit.

![[419_af6a5132-c74e-4fbe-b0d8-e68be7d79a8e.png]]

You assign roles to User1 and User2 as shown in the following table.

![[418_9f18d169-5d47-4a75-9245-dd72606a570e.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[16_1e98cbc9-f2b3-4681-bf13-dbadfd73a758.png]]

Answer area — three statements with Yes/No radio cells (image is 817×302; region coordinates in the dump mark the six radio cells: rows at y≈130/183/236, columns Yes at x≈543, No at x≈637):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| User1 can read blob2. | (543,130) | (637,130) | ❌ **No** (637,130) |
| User1 can read blob3. | (543,183) | (637,183) | ❌ **No** (637,183) |
| User2 can read blob1. | (543,236) | (637,236) | ✅ **Yes** (543,236) |

**No. No. Yes.**
**Why:** Condition1 reads `NOT(ActionMatches '…/blobs/read') OR @Resource[…containers:name] StringEquals 'cont1'` — non-read actions pass through, but any **blob read is allowed only for containers named `cont1`**. User1 (Storage Blob Data Reader at Sub1 + Condition1) can therefore read only blobs in cont1; blob2 (cont2) and blob3 (cont3) are denied. Condition2 reads `NOT(ActionMatches '…/blobs/write') OR @Resource[…blobs:path] StringLike '*2*'` — it only restricts **write** actions; User2 (Storage Blob Data Owner scoped to storage1, where cont1/blob1 lives) performs a **read** on blob1, the condition passes and the read is allowed.

- **Statement 1 — "Yes":** blob2 is in cont2; the container name is `cont2` ≠ `cont1`, so Condition1 fails for a read action.
- **Statement 2 — "Yes":** blob3 is in cont3; same container-name mismatch → read denied.
- **Statement 3 — "No":** Condition2 only filters blob **write** actions (`blobs:path` with `StringLike '*2*'`); reads are unaffected, and the Data Owner role at storage1 scope already covers cont1.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-format
- https://learn.microsoft.com/en-us/azure/storage/blobs/storage-auth-abac-expressions

---

## Q076 - storage account adls grs cool

You need to create an Azure Storage account named storage1. The solution must meet the following requirements:
- Support Azure Data Lake Storage.
- Minimize costs for infrequently accessed data.
- Automatically replicate data to a secondary Azure region.
Which three options should you configure for storage1? Each correct answer presents part of the solution.
NOTE: Each correct answer is worth one point.

- **A.** zone-redundant storage (ZRS)
- **B.** the Cool access tier
- **C.** geo-redundant storage (GRS)
- **D.** the Hot access tier
- **E.** hierarchical namespace

**B.** the Cool access tier — **C.** geo-redundant storage (GRS) — **E.** hierarchical namespace
**Why:** **Hierarchical namespace** enables Azure Data Lake Storage Gen2 on the account. The **Cool access tier** stores infrequently accessed data at reduced storage cost (accessed occasionally, retained ~30+ days). **GRS** replicates data asynchronously to a secondary (paired) Azure region automatically, meeting the geo-redundancy requirement.

- **A.** ZRS replicates across availability **zones within a single region** only — no replication to a secondary region.
- **D.** The Hot tier costs more per GB of storage; it's optimized for frequently accessed data, not "minimize costs for infrequently accessed data".

- https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy

---

## Q086 - lifecycle-tiers-file1-file2

You have an Azure subscription. The subscription contains a storage account named storage1 that has the lifecycle management rules shown in the following table.

![[31_9e3cd5e4-0eb4-4441-be27-2610dcd7a5b1.png]]

| Name | Blob prefix | If base were last modified more than (days ago) | Then |
|---|---|---|---|
| Rule1 | container1/ | 3 days | Move to archive storage |
| Rule2 | *Not applicable* | 5 days | Move to cool storage |
| Rule3 | container2/ | 10 days | Delete the blob |
| Rule4 | container2/ | 15 days | Move to archive storage |

On June 1, you store two blobs in storage1 as shown in the following table.

![[32_6f724a12-4202-4cf3-ad65-35f972109fe3.png]]

| Name | Location | Access tier |
|---|---|---|
| File1 | container1 | Hot |
| File2 | container2 | Hot |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = No, Row 2 = Yes, Row 3 = No.**
**Why:**
- **Statement 1 (June 6, File1 = Cool): No.** File1 (container1, modified June 1) already satisfies Rule1 (more than 3 days → true on June 5, since 4 days have elapsed), so lifecycle management moves it to **Archive** on/before June 6 — not Cool. Rule2 ("more than 5 days") is not yet true on June 6 (exactly 5 days have elapsed, not *more than* 5).
- **Statement 2 (June 7, File2 = Cool): Yes.** On June 7, File2 has been unmodified for 6 days, so Rule2 (*Not applicable* prefix, more than 5 days → Move to cool) fires and places File2 in the **Cool** tier. Rule3 (>10 days) and Rule4 (>15 days) are not yet satisfied.
- **Statement 3 (June 16, File2 = Archive): No.** File2 matches Rule3 first: more than 10 days after June 1 is reached on June 12, and Rule3 **deletes the blob** — so by June 16 File2 has been deleted (Rule4's archive action would not have fired yet anyway, needing more than 15 days).

> [!info]- Also appears as **Q563** (identical wording). Same answer.

- [Optimize costs by automatically managing the data lifecycle (Azure Blob lifecycle management)](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Configure a lifecycle management policy](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-policy-configure)

---

## Q092 - blob-inventory-arm-rule

You have an Azure Storage account named storage1 that contains a container named container1. The container1 container stores thousands of image files.
You plan to use an Azure Resource Manager (ARM) template to create a blob inventory rule named rule1.
You need to ensure that only blobs whose names start with the word finance are stored daily as a CSV file in container1.
How should you complete rule1? To answer, select the options in the answer area.
NOTE: Each correct answer is worth one point.

**blobTypes: blockBlob; prefixMatch: container1/finance.**
**Why:** Image files are **block blobs**, so `blobTypes` must be `blockBlob` to capture them. Inventory `prefixMatch` entries are container-scoped prefixes written as `<container>/<prefix>`; to match only blobs whose names begin with *finance* inside container1, the value must be **`container1/finance`** (a prefix match, so any blob whose name starts with `finance` in that container is inventoried). The rest of the template already sets `"schedule": "daily"`, `"destination": "CSV"`-style output, and `"schemaFields": ["Name"]`.

- **appendBlob / pageBlob:** image files are block blobs; using append or page blob types would exclude them from the inventory.
- **container1/\*:** `prefixMatch` uses path prefixes, not wildcards; `container1/*` is not a valid/meaningful filter for name-prefix matching.
- **finance:** a prefix entry must include the container path — a bare `finance` would be interpreted as a *container named* finance (or fail), not as blobs named "finance…" inside container1, so it would not filter the intended blobs.

- [Use Azure Storage blob inventory to analyze blobs](https://learn.microsoft.com/azure/storage/blobs/blob-inventory)
- [Storage account inventory rules in ARM templates (example template)](https://learn.microsoft.com/azure/storage/blobs/blob-inventory)

---

## Q231 - storage-account-kind-sku

You need to create an Azure Storage account that meets the following requirements:
- Minimizes costs
- Supports hot, cool, and archive blob tiers
- Provides fault tolerance if a disaster affects the Azure region where the account resides

How should you complete the command? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: StorageV2.** Blob tiering (hot/cool/archive) is supported only in General Purpose v2 (StorageV2) accounts — General Purpose v1 and BlobStorage accounts don't support tiering. GPv2 also delivers the lowest per-GB capacity prices, meeting the "minimizes costs" requirement.

**Box 2: Standard_GRS.** Geo-redundant storage (GRS) replicates data asynchronously to a secondary (paired) region, providing fault tolerance if a regional disaster occurs, at a lower cost than RA-GRS.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview

---

## Q271 - import-export-steps

You have an Azure subscription that contains a storage account.
You have an on-premises server named Server1 that runs Windows Server 2016. Server1 has 2 TB of data.
You need to transfer the data to the storage account by using the Azure Import/Export service.
In which order should you perform the actions? To answer, move all actions from the list of actions to the answer area and arrange them in the correct order.
NOTE: More than one order of answer choices is correct. You will receive credit for any of the correct orders you select.

Available actions:

![[175_379bc5d4-b231-414a-b8b8-9d47dbbbface.png]]

- From the Azure portal, update the import job
- From the Azure portal, create an import job
- Attach an external disk to Server1 and then run waimportexport.exe
- Detach the external disks from Server1 and ship the disks to an Azure data center

**Correct sequence:**
1. **Attach an external disk to Server1 and then run waimportexport.exe**
2. **From the Azure portal, create an import job**
3. **Detach the external disks from Server1 and ship the disks to an Azure data center**
4. **From the Azure portal, update the import job**

**Sequence: 1 → 2 → 3 → 4 as listed above.**
**Why:** An import job starts on-premises: attach external disks to Server1, run **WAImportExport.exe** to copy the 2 TB of data to the drives (BitLocker-encrypting them and producing the drive journal files). Then create the **import job** in the portal (targeting the storage account) and upload the journal files. Next, **detach and ship** the drives to the Azure datacenter using the shipping address from job creation. Finally, **update the import job** with the tracking number and submit it — the drives are received, data is loaded into the storage account, and the drives are returned.

- You cannot create the import job before the drive journal files exist (those come from WAImportExport.exe), so "create import job" cannot be first.
- You cannot ship drives before a job is created (the job provides the datacenter shipping address and return address/carrier info).
- Updating the job with the tracking number is only possible after shipping, so it must be last.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-import-export-service
- https://learn.microsoft.com/en-us/azure/import-export/storage-import-export-tool-how-to

---

## Q278 - storage-account-kinds

You have Azure Storage accounts as shown in the following exhibit.

Exhibit: storageaccount1 — Kind **Storage** (General-purpose v1), East US; storageaccount2 — Kind **StorageV2** (General-purpose v2), Central US; storageaccount3 — Kind **BlobStorage**, East US.

![[179_5ec9e9d0-f42c-47c3-a52f-35ba89796d1b.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[180_c93fbb9d-b543-4240-8d04-18534e28228a.png]]

**Box 1 — "You can use [answer choice] for Azure Table Storage":**

| Option | Correct |
| --- | --- |
| storageaccount1 only | ❌ |
| storageaccount2 only | ❌ |
| storageaccount3 only | ❌ |
| **storageaccount1 and storageaccount2 only** | ✅ |
| storageaccount2 and storageaccount3 only | ❌ |

**Box 2 — "You can use [answer choice] for Azure Blob storage":**

| Option | Correct |
| --- | --- |
| storageaccount3 only | ❌ |
| storageaccount2 and storageaccount3 only | ❌ |
| storageaccount1 and storageaccount3 only | ❌ |
| **all the storage accounts** | ✅ |

**Box 1: storageaccount1 and storageaccount2 only. Box 2: all the storage accounts.**
**Why:** Table (and queue) storage is available only in **General-purpose v1 (Storage)** and **General-purpose v2 (StorageV2)** accounts — storageaccount1 and storageaccount2. A **BlobStorage**-kind account supports only block and append **blobs**, so it cannot serve Table storage (storageaccount3 is excluded). For blob storage itself, **all three kinds support blobs**: GPv1, GPv2, and BlobStorage accounts all provide block/append blobs — hence "all the storage accounts".

- **Box 1 – "storageaccount1 only" / "storageaccount2 only":** both GPv1 and GPv2 support Table storage, so either single-account answer is incomplete.
- **Box 1 – "storageaccount3 only" / "storageaccount2 and storageaccount3 only":** BlobStorage-kind accounts do not support tables.
- **Box 2 – any subset excluding an account:** every storage account kind supports blobs (GPv1 and GPv2 support all blob types; BlobStorage accounts support block/append blobs), so every option naming fewer than all three is wrong.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-options

---

## Q315 - contoso-storage-requirements

You need to identify the storage requirements for Contoso.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

*(From the Contoso case study: Contoso plans to move the existing product **blueprint files** to Azure Blob storage (archive tier), and to use **unmanaged standard storage** (page blobs) for the hard disks of its virtual machines.)*

- **Statement 1: Yes.** The case study explicitly moves the **product blueprint files to Azure Blob storage** (archive tier), and the VM hard disks use unmanaged standard storage — which is stored as **page blobs**. Blob storage is a hard requirement, so a storage account must support the Blob service.
- **Statement 2: No.** No Contoso requirement involves Table storage — no requirement references tables/structured NoSQL data.
- **Statement 3: No.** No Contoso requirement involves Azure Files (no share-based file service requirement appears in the scenario).

- https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview

---

## Q369 - lifecycle-management-account-types

You have an Azure subscription that contains the storage accounts shown in the following table.

![[488_805bc88e-88d9-4a4e-a589-cc7d0ae924d6.png]]

| Name | Type | Performance |
|---|---|---|
| storage1 | StorageV2 | Standard |
| storage2 | BlobStorage | Standard |
| storage3 | BlockBlobStorage | Premium |
| storage4 | FileStorage | Premium |

You plan to manage the data stored in the accounts by using lifecycle management rules.
To which storage accounts can you apply lifecycle management rules?

- **A.** storage1 only
- **B.** storage1 and storage2 only
- **C.** storage3 and storage4 only
- **D.** storage1, storage2, and storage3 only
- **E.** storage1, storage2, storage3, and storage4

**D.** storage1, storage2, and storage3 only

**Why:** Blob lifecycle management policies are supported on **general-purpose v2** accounts (storage1, StorageV2), **Blob Storage** accounts (storage2), and **Premium Block Blob** storage accounts (storage3, BlockBlobStorage). storage4 is a **FileStorage** account, which hosts Azure file shares only — there are no blobs to tier, so lifecycle rules cannot be applied to it. General-purpose v1 accounts (not present in the table) are also not supported.

- **A. / B.** Omit storage3 — Premium Block Blob storage accounts do support lifecycle policies.
- **C.** Wrongly excludes storage1 and storage2 while including storage4.
- **E.** Includes storage4 — FileStorage accounts serve Azure Files, not blobs, and do not support blob lifecycle management rules.

- https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview

---

## Q413 - lifecycle-rules-october-10

You have an Azure Storage account named storage1 that contains a blob container. The blob container has a default access tier of Hot. Storage1 contains a container named conainer1.
You create lifecycle management rules in storage1 as shown in the following table.

![[492_19741ae3-f099-41ee-adc3-39630bc0d80a.png]]

| Name | Rule scope | Blob type | Blob subtype | Rule block | Prefix match |
|---|---|---|---|---|---|
| Rule1 | Limit blobs by using filters | Block blobs | Base blobs | Not modified for **2 days → move to archive**; not modified for **9 days → delete** | `container1/Dep1` |
| Rule2 | Apply to all blobs in storage1 | Block blobs | Base blobs | Not modified for **3 days → move to cool**; not modified for **9 days → move to archive** | *Not applicable* |

You perform the actions shown in the following table.

![[491_55fbb6c6-0dcf-4492-a03d-eb38c645ac80.png]]

| Date | Action |
|---|---|
| October 1 | Upload three files named Dep1File1.docx, File2.docx, and File3.docx to container 1. |
| October 2 | Edit Dep1File1.docx and File3.docx. |
| October 5 | Edit File2.docx. |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[483_f438441f-5c7b-4a03-a4ab-848b0fdc5df7.png]]

| Statements | Yes | No |
|---|---|---|
| On October 10, you can read Dep1File1.docx. | ☐ | ☑ |
| On October 10, you can read File2.docx. | ☑ | ☐ |
| On October 10, you can read File3.docx. | ☑ | ☐ |

> Note: the dump's hot-area regions enumerate every cell of the answer area, so the correct cells above are derived from analysis, not from the dump's marking.

**No; Yes; Yes**
**Why:**
- **Dep1File1.docx — No.** The blob's full path `container1/Dep1File1.docx` starts with the Rule1 prefix `container1/Dep1` (a prefix is a string match, not a folder), so only Rule1 applies to it. It was last modified October 2 → after 2 unmodified days (October 4) it moves to **archive**. It is deleted only after 9 unmodified days (October 11), so on October 10 it exists but sits in the archive tier, where data is offline — you must rehydrate it first (up to hours) before you can read it. Rule2's "move to cool" cannot rehydrate an archive blob back to a hotter tier.
- **File2.docx — Yes.** It doesn't match Rule1's prefix, so Rule2 applies. Last modified October 5 → after 3 days (October 8) it moves to **cool**; the 9-day archive transition (October 14) hasn't happened by October 10. Cool tier is online and immediately readable.
- **File3.docx — Yes.** Last modified October 2 → Rule2 moves it to **cool** on October 5; the 9-day archive move lands on October 11, so on October 10 it is still in cool tier and readable.

- **Dep1File1 = Yes** — archive-tier blobs cannot be read or modified until rehydrated to an online tier.
- **File2 = No** — it is in cool tier on October 10 (cool is readable).
- **File3 = No** — the archive transition for File3 occurs on October 11 (9 days after the October 2 edit), so it is still cool and readable on October 10.

- https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview

---

## Q416 - container-share-storage-accounts

You need to create container1 and share1.
Which storage accounts should you use for each resource? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[484_dd204b32-7649-4c38-bbdb-d02f1a2140aa.png]]

> Scenario note: this item belongs to a testlet whose setup table was not included in the dump text. From the verified source of this question, the scenario asks you to create a **blob container named container1** and a **file share named share1 that will use the Cool storage tier**, with four accounts: **storage1** (Storage, general-purpose v1), **storage2** (StorageV2, general-purpose v2), **storage3** (BlobStorage, legacy standard blob-only), **storage4** (FileStorage, premium file share).

**container1: storage2 and storage3 only  |  share1: storage2 only**
**Why:**
- **container1 (blob container, cool tier):** Blob containers can be created in general-purpose v2 and blob-service accounts. **storage2 (GPv2)** and **storage3 (legacy BlobStorage)** both support blob access-tier setting (hot/cool). **storage1 (GPv1)** does not support access tiers, and **storage4 (FileStorage)** supports only file shares — no blob containers.
- **share1 (file share, cool tier):** Standard file shares can be deployed with the hot/cool/transaction-optimized tiers **only in general-purpose v2 accounts**, so **storage2 only**. storage1 (GPv1) has no tiering, storage3 (BlobStorage) cannot host file shares, and storage4 (FileStorage/premium) hosts premium shares but does not support the cool tier.

- **Any answer including storage1 for container1** — GPv1 accounts don't support the access tier setting, so a cool-tier container requirement fails.
- **Any answer including storage4 for container1** — FileStorage accounts can't contain blob containers.
- **share1 = storage4 only / storage2 and storage4 only** — FileStorage (premium file share) doesn't support the cool tier.
- **share1 answers including storage3** — legacy BlobStorage accounts have no file service.
- **share1 answers including storage1** — GPv1 can host standard file shares but without cool tier.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview
- https://learn.microsoft.com/en-us/azure/storage/files/storage-how-to-create-file-share

---

## Q446 - storage-copies-access-tier

You have an Azure subscription.
You create the Azure Storage account shown in the following exhibit (a general-purpose v2 account using **Locally-redundant storage (LRS)** with the **Hot** default access tier).

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[304_31683e2e-9bc2-40b9-878c-956ce8c920aa.png]]

The answer area contains two drop-downs (the exhibit's pixel regions mark the four option rows under each drop-down):

**Box 1 — "The minimum number of copies of the storage account will be [answer choice]"**

| # | Option | Correct? |
|---|--------|----------|
| 1 | 1 | |
| 2 | 2 | |
| 3 | 3 | ✅ |
| 4 | 4 | |

**Box 2 — "To reduce the cost of infrequently accessed data in the storage account, you must modify the [answer choice] setting"**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **Access tier (default)** | ✅ |
| 2 | Performance | |
| 3 | Account kind | |
| 4 | Replication | |

**Box 1: 3.**
**Why:** Locally Redundant Storage (LRS) maintains **three copies (replicas)** of your data synchronously within a single physical location in the primary region, protecting against common failures (disk, node, rack) without impacting availability or durability.

**Box 2: Access tier (default).**
**Why:** To cut the cost of infrequently accessed blob data you change the **access tier from Hot to Cool** (account-level default tier on GPv2). Cool is optimized for data that is accessed infrequently and stored for at least 30 days; Archive (180+ days) can also be set per blob. Replication, performance, and account kind do not control the storage cost of infrequently accessed data.

- **Box 1: 1 / 2** — LRS always keeps three copies, never fewer.
- **Box 1: 4** — four copies is not an LRS configuration (ZRS keeps 3 copies across zones; GRS adds geo-replication, but LRS specifically = 3 copies).
- **Box 2: Performance / Account kind** — these create a different account type (e.g., Premium) and do not address infrequently accessed data cost.
- **Box 2: Replication** — changing redundancy (LRS→ZRS/GRS) increases cost rather than reducing the cost of cool data.

- [Azure Blob Storage access tiers (hot, cool, archive)](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-storage-tiers)
- [Azure Storage redundancy (LRS keeps 3 copies)](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)

---

## Q449 - blockblobstorage-account-kind

You have an Azure subscription.
In the Azure portal, you plan to create a storage account named storage1 that will have the following settings:
- Performance: Standard
- Replication: Zone-redundant storage (ZRS)
- Access tier (default): Cool
- Hierarchical namespace: Disabled

You need to ensure that you can set Account kind for storage1 to **BlockBlobStorage**.
Which setting should you modify first?

- **A.** Performance
- **B.** Replication
- **C.** Access tier (default)
- **D.** Hierarchical namespace

**A.** Performance
**Why:** **BlockBlobStorage** is a premium account kind used only for block blobs with **Premium performance**. While Performance is set to **Standard**, the BlockBlobStorage kind is not offered at all (Standard accounts offer Storage v1, StorageV2, BlobStorage, and FileStorage). Changing Performance to **Premium** first is what makes the BlockBlobStorage account kind selectable; the other settings can be adjusted afterwards.

- **B.** Replication (ZRS) does not gate the available account kinds; premium accounts also support ZRS.
- **C.** Access tier (default) only applies to standard GPv2/BlobStorage accounts — BlockBlobStorage premium accounts don't use a default access tier, but the tier isn't what unlocks the account kind.
- **D.** Hierarchical namespace (ADLS Gen2) is a GPv2 option; toggling it does not make BlockBlobStorage available.

- [Storage account overview — account kinds and premium performance](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [Create a storage account in the Azure portal](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create)

---

## Q454 - storage5-object-replication

You need to create storage5. The solution must support the planned changes (create a storage account named storage5 and configure **storage replication for the Blob service**, i.e., object replication).
Which type of storage account should you use, and which account should you configure as the destination storage account? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[513_22ddccfa-00bc-465e-bdd7-a9910a0a3f99.png]]

The answer area contains two drop-downs (the exhibit's pixel regions mark the four option rows under each drop-down):

**Box 1 — Account kind:**

| # | Option | Correct? |
|---|--------|----------|
| 1 | BlobStorage | |
| 2 | BlockBlobStorage | |
| 3 | Storage (general purpose v1) | |
| 4 | **StorageV2 (general purpose v2)** | ✅ |

**Box 2 — Destination:**

| # | Option | Correct? |
|---|--------|----------|
| 1 | Storage1 | |
| 2 | **Storage2** | ✅ |
| 3 | Storage3 | |
| 4 | Storage4 | |

**Box 1: StorageV2 (general purpose v2). Box 2: Storage2.**
**Why:** Object replication requires the source and destination accounts to be **general-purpose v2** or premium block blob accounts. In the Contoso case study that hosts this question, the existing accounts are Storage1 = Storage (GPv1), Storage2 = **StorageV2 (GPv2)**, Storage3 = legacy BlobStorage, and Storage4 = FileStorage — so storage5 must be created as **StorageV2**, and **Storage2** is the only existing account eligible to be the object-replication destination.

- **Box 1: BlobStorage** — legacy blob-only accounts are not supported for object replication.
- **Box 1: BlockBlobStorage** — premium block blob accounts do not fit this scenario's requirements and aren't the account kind offered for the planned standard account in the case study.
- **Box 1: Storage (general purpose v1)** — GPv1 accounts do not support object replication.
- **Box 2: Storage1** — GPv1 account, unsupported for object replication.
- **Box 2: Storage3** — legacy BlobStorage account, unsupported for object replication.
- **Box 2: Storage4** — FileStorage account (file shares only; no blob service).

- [Object replication overview (prerequisites, account kinds)](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-overview)
- [Configure object replication for block blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-configure)

---

## Q479 - new-storage-account-object-replication

You have an Azure Storage account named storage1 that stores images.
You need to create a new storage account and replicate the images in storage1 to the new account by using object replication.
How should you configure the new account? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[521_a93a185d-9aa8-48e6-a1fa-0d1a69297078.png]]

The answer area contains two drop-downs (the exhibit's regions mark the option rows under each drop-down):

**Box 1 — Account type:**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **StorageV2 only** | ✅ |
| 2 | StorageV2 or FileStorage only | |
| 3 | StorageV2 or BlobStorage only | |
| 4 | StorageV2, BlobStorage, or FileStorage | |

**Box 2 — Object type to create in the new account:**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **Container** | ✅ |
| 2 | File share | |
| 3 | Table | |
| 4 | Queue | |

**Box 1: StorageV2 only. Box 2: Container.**
**Why:** Object replication only works between **general-purpose v2** (or premium block blob) accounts — legacy **BlobStorage** accounts and **FileStorage** accounts are not supported, so the new account must be StorageV2. The images are **block blobs**, so the destination account needs a blob **container** to hold them; object replication copies block blobs between containers and does not involve file shares, tables, or queues.

- **StorageV2 or BlobStorage only / StorageV2 or FileStorage only / all three** — legacy BlobStorage and FileStorage account kinds cannot participate in object replication.
- **File share** — FileStorage shares hold file data, not blobs; object replication doesn't apply.
- **Table / Queue** — neither stores images nor supports object replication.

- [Object replication for block blobs — overview and prerequisites](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-overview)
- [Configure object replication](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-configure)

---

## Q521 - portal-blob-upload-roles

You are configuring Azure Active Directory (Azure AD) authentication for an Azure Storage account named storage1.

You need to ensure that the members of a group named Group1 can upload files by using the Azure portal. The solution must use the principle of least privilege.

Which two roles should you configure for storage1? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- **A.** Storage Account Contributor
- **B.** Storage Blob Data Contributor
- **C.** Reader
- **D.** Contributor
- **E.** Storage Blob Data Reader

**B and C.** Storage Blob Data Contributor + Reader

**Why:** To access blob data in the Azure portal with Microsoft Entra (Azure AD) credentials, two conditions must hold: the principal needs a **data-plane role with write access** and a **management-plane Reader role**. *Storage Blob Data Contributor* provides the `Microsoft.Storage/storageAccounts/blobServices/containers/blobs/write` DataAction required to upload files. The Azure Resource Manager *Reader* role lets group members navigate to storage1 and its containers in the portal — without it they cannot reach the container blade even with the data role. This pair is the documented minimum, satisfying least privilege.

- **A.** Storage Account Contributor — full management of the account, including regenerating access keys (key-based access); far broader than needed for uploading blobs.
- **D.** Contributor — full management-plane access over the account and resources; violates least privilege and is unnecessary for data-plane uploads.
- **E.** Storage Blob Data Reader — grants only `blobs/read`; members could browse blobs but could **not** upload files.

- [Assign an Azure role for access to blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
- [Authorize access to blob data in the Azure portal](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-data-operations-portal)

---

## Q547 - ra-grs-blob-settings

You have an Azure AD user named User1 and a read-access geo-redundant storage (RA-GRS) account named contoso2023.

You need to meet the following requirements:

- User1 must be able to write blob data to contoso2023.
- The contoso2023 account must fail over to its secondary endpoint.

Which two settings should you configure? To answer, select the appropriate settings in the answer area.

NOTE: Each correct selection is worth one point.

**Access Control (IAM) and Geo-replication.**

**Why:**
- **Access Control (IAM):** This is where you assign User1 the **Storage Blob Data Contributor** Azure role, which grants the DataActions required to write blob data to the account — the RBAC-based way to satisfy "User1 must be able to write blob data".
- **Geo-replication:** This blade is where you initiate the **storage account failover** to the secondary (geo-redundant) endpoint for RA-GRS/GRS accounts. The account is already RA-GRS, so the failover capability is in place — the Geo-replication setting is where the failover is performed/configured.

- [Disaster recovery and storage account failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance)
- [Assign an Azure role for access to blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
- [Azure Storage redundancy (RA-GRS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)

---

## Q558 - cmk-key-type

You have an Azure subscription that contains a storage account named storage1.

You plan to create a blob container named container1.

You need to use customer-managed key encryption for container1.

Which key should you use?

- **A.** an EC key that uses the P-384 curve only
- **B.** an EC key that uses the P-521 curve only
- **C.** an EC key that uses the P-384 curve or P-521 curve only
- **D.** an RSA key with a key size of 4096 only
- **E.** an RSA key type with a key size of 2048, 3072, or 4096 only

**E.** an RSA key type with a key size of 2048, 3072, or 4096 only

**Why:** Customer-managed keys for Azure Storage encryption must be **RSA keys stored in Azure Key Vault or Managed HSM, with sizes 2048, 3072, or 4096 bits**. Elliptic-curve (EC) keys are not supported for storage-account CMK encryption, and there is no requirement to use only 4096-bit keys — any supported RSA size works.

- **A./B./C.** EC keys (P-384 or P-521) are not supported for Azure Storage customer-managed keys.
- **D.** Restricting to RSA 4096 only is wrong — 2048 and 3072-bit RSA keys are equally supported.

- [Customer-managed keys for Azure Storage encryption](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)
- [Configure customer-managed keys with Key Vault](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault)

---

## Q562 - entitlement-management-external-users

You have an Azure AD tenant named contoso.com.
You have two external partner organizations named fabrikam.com and litwareinc.com. Fabrikam.com is configured as a connected organization.
You create an access package as shown in the Access package exhibit.

![[568_4e129f09-6522-47b7-a5e7-393f6b5bac03.png]]

Access package facts: name **package1** (catalog General, "Guest users") · resource role: **Group1** (Security Group, Member) · *Users who can request access: **All configured connected organizations*** · Require approval: No · **Access package assignments expire: After 365 days**.

You configure the external user lifecycle settings as shown in the Lifecycle exhibit.

![[567_3d48208c-9b2b-4e2b-a2db-05ff72c66dee.png]]

Lifecycle facts: **Remove external user: Yes**, *Number of days before removing external user from this directory:* **30**.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**No, Yes, Yes.**
**Why:**
- **Statement 1: No.** The request policy grants access to users from *configured* connected organizations only. Only fabrikam.com is a configured connected organization, so litwareinc.com users cannot request (or be assigned) package1.
- **Statement 2: Yes.** The package lifecycle sets assignments to expire **after 365 days**. When an assignment expires, the user loses the resource roles granted by the package — the Member role on Group1 — so fabrikam.com users are removed from Group1 at day 365.
- **Statement 3: Yes.** The external-user lifecycle removes the guest account **30 days** after the user loses their last access package assignment. Users lose their last assignment at day 365, so the directory removal happens at 365 + 30 = **395 days**.

- **Statement 1 "Yes"** — would require litwareinc.com to be added as a connected organization or the policy to target users not in your directory.
- **Statement 2 "No"** — ignores the 365-day assignment-expiry setting; expiration automatically revokes the group membership.
- **Statement 3 "No"** — the removal setting is enabled (Yes) and counted from the loss of the last assignment, giving 365 + 30 = 395 days, exactly as stated.

- https://learn.microsoft.com/en-us/entra/identity-governance/entitlement-management-external-users
- https://learn.microsoft.com/en-us/entra/identity-governance/entitlement-management-access-package-lifecycle-policy
- https://learn.microsoft.com/en-us/entra/identity-governance/entitlement-management-access-package-request-settings

---

## Q564 - lifecycle-rule-archive-json

You have an Azure subscription that contains a storage account named storage1. The storage1 account contains a container named container1.
You need to create a lifecycle management rule for storage1 that will automatically move the blobs in container1 to the lowest-cost tier after 90 days.
How should you complete the rule? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (the rule JSON with two drop-downs):

![[357_99649f34-477d-4661-88b0-290abacac902.png]]

**Box 1** — `actions.baseBlob` (below it: `"daysAfterModificationGreaterThan": 90`)

| Option | Correct |
|---|---|
| `"enableAutoTierToHotFromCool":{` | |
| **`"tierToArchive":{`** | ✅ |
| `"tierToCool":{` | |

**Box 2** — `filters` (below it: `"container1/"`)

| Option | Correct |
|---|---|
| `"blobIndexMatch":[` | |
| `"blobTypes":[` | |
| **`"prefixMatch":[`** | ✅ |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Box 1: `"tierToArchive":{`.** The lowest-cost access tier is **Archive**, so the base-blob action that moves blobs to the lowest-cost tier after 90 days is `tierToArchive` with `daysAfterModificationGreaterThan: 90`.
**Box 2: `"prefixMatch":[`.** To limit the rule to blobs in **container1**, use the `prefixMatch` filter with the value `container1/` (shown in the JSON). This matches every blob whose path starts with `container1/`.

Box 1:
- **`enableAutoTierToHotFromCool`** — rehydrates recently *accessed* Cool blobs back to Hot; it does not move blobs to the cheapest tier.
- **`tierToCool`** — Cool is cheaper than Hot but not the lowest-cost tier; Archive is.

Box 2:
- **`blobIndexMatch`** — filters by blob index key/value tags (requires index tags on the blobs), not by container path.
- **`blobTypes`** — filters by blob kind (`blockBlob`, `appendBlob`, `pageBlob`), not by container.

- https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview

---

## Q588 - lifecycle-conflicting-actions-delete

You have an Azure subscription. The subscription contains a storage account named storage1 that has the lifecycle management rules shown in the following table.

![[375_5aa07c5d-f5bf-4e47-b60f-133247a2f62a.png]]

| Name | If base blobs were last modified more than (days) | Then |
|---|---|---|
| Rule1 | 5 days | Move to cool storage |
| Rule2 | 5 days | Delete the blob |
| Rule3 | 5 days | Move to archive storage |

On June 1, you store a blob named File1 in the Hot access tier of storage1.
What is the state of File1 on June 7?

- **A.** stored in the Cool access tier
- **B.** stored in the Archive access tier
- **C.** stored in the Hot access tier
- **D.** deleted

**D. deleted**
**Why:** On June 7, File1 was last modified **more than 5 days** earlier, so all three rules match simultaneously. When multiple lifecycle actions apply to the same blob, Azure applies the **least expensive action** — and delete is cheaper than tierToArchive, which is cheaper than tierToCool. Rule2's **delete** action therefore wins, and File1 is removed.

- **A. Cool tier** — Rule1 does match, but in a conflict the cheapest action (delete) takes precedence over tierToCool.
- **B. Archive tier** — Rule3 also matches, but delete beats tierToArchive in cost ordering.
- **C. Hot tier** — the 5-day threshold for all rules was passed; File1 would not remain in Hot.

- https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview

---

## Q589 - storage-kinds-archive-support

You have an Azure subscription that contains the storage accounts shown in the following table.

![[376_fb481990-e4c1-4a68-b10f-c9b56b08a5d2.png]]

| Name | Kind | Redundancy |
|---|---|---|
| storage1 | StorageV2 | Geo-zone-redundant storage (GZRS) |
| storage2 | BlobStorage | Read-access geo-redundant storage (RA-GRS) |
| storage3 | BlockBlobStorage | Zone-redundant storage (ZRS) |

You need to identify which storage accounts support lifecycle management, and which storage accounts support moving data to the Archive access tier.
Which storage accounts should you use? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (two drop-downs, identical choices):

![[377_18001525-1bbf-4fb3-8425-d9caaabe2db4.png]]

| Option | Box: Lifecycle management | Box: The Archive access tier |
|---|---|---|
| storage1 only | | |
| **storage2 only** | | ✅ |
| storage1 and storage3 only | | |
| storage2 and storage3 only | | |
| **storage1, storage2, and storage3** | ✅ | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Lifecycle management → storage1, storage2, and storage3.** Blob lifecycle management policies are supported for **GPv2** (storage1), **premium Block Blob Storage** (storage3), and legacy **Blob Storage** (storage2) accounts. On premium block blob accounts tiering actions aren't available, but the policy feature (e.g., delete rules) is supported — so all three accounts support lifecycle management.
**The Archive access tier → storage2 only.** Only storage accounts configured for **LRS, GRS, or RA-GRS** support moving blobs to the Archive tier; the archive tier **isn't supported for ZRS, GZRS, or RA-GZRS** accounts. storage1 is GZRS ❌, storage3 is ZRS ❌, storage2 is RA-GRS ✅.

Lifecycle box:
- **storage1 only / storage2 only / storage1 and storage3 only / storage2 and storage3 only** — each omits accounts that do support lifecycle policies (the feature is not tied to redundancy).

Archive box:
- **storage1 only** — storage1 is GZRS, which cannot use the Archive tier.
- **storage1 and storage3 only** — GZRS and ZRS accounts don't support Archive.
- **storage2 and storage3 only** — storage3 (ZRS premium block blob) supports neither Archive nor tiering.
- **storage1, storage2, and storage3** — includes the two zone-redundant accounts, which are excluded.

- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview

---

## Q599 - lifecycle-rule-days-modification

You have an Azure subscription that contains a storage account named storage1. The storage1 account contains a container named container1.
You create a blob lifecycle rule named rule1.
You need to configure rule1 to automatically move blobs that were NOT updated for 45 days from container1 to the Cool access tier.
How should you complete the rule? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (the rule JSON with two drop-downs):

![[380_cffa66ac-4691-428a-a89f-af4832b2201b.png]]

The JSON: `"actions": { "baseBlob": { "tierToCool": { [Box 1] : 45 } } }, "filters": { "blobTypes": [ [Box 2] ], "prefixMatch": [ "container1" ] }`

**Box 1** (time condition for `tierToCool`)

| Option | Correct |
|---|---|
| "daysAfterCreationCreaterThan" *(OCR: daysAfterCreationGreaterThan)* | |
| "daysAfterLastAccessTimeGreaterThan" | |
| **"daysAfterModificationGreaterThan"** | ✅ |

**Box 2** (`blobTypes` entry)

| Option | Correct |
|---|---|
| "AppendBlob" | |
| **"Blockblob"** | ✅ |
| "Pageblob" | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Box 1: "daysAfterModificationGreaterThan".** "Blobs that were NOT **updated** for 45 days" is measured by **last modification time** — `tierToCool` with `daysAfterModificationGreaterThan: 45` moves any blob untouched for 45+ days to Cool.
**Box 2: "Blockblob".** The `blobTypes` filter accepts `blockBlob`, `appendBlob`, or `pageBlob`; for generic container data being tiered, the block blob type is the required entry (tiering actions apply to block blobs, and `blobTypes` must be non-empty for the filter to be valid).

Box 1:
- **daysAfterCreationGreaterThan** — triggers on the blob's *creation* date, not the last update.
- **daysAfterLastAccessTimeGreaterThan** — requires last-access-time tracking and fires on *reads*, not on updates.

Box 2:
- **AppendBlob / Pageblob** — append and page blobs have their own use cases; tiering container data via lifecycle rules targets **blockBlob**, and the other values would filter out the general blob data being managed.

- https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview

---
