---
tags: [az-104, exam-dump]
domain: "02_Storage"
topic: "AzCopy, SAS and storage security"
questions: 17
entries: 17
qnums: [29, 39, 77, 88, 107, 109, 110, 125, 182, 238, 380, 391, 399, 414, 450, 520, 522]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# AzCopy, SAS and storage security

**17 questions** · Dump Q29–Q522 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q029 - blob index role condition

You have an Azure Storage account that contains 5,000 blobs accessed by multiple users.
You need to ensure that the users can view only specific blobs based on blob index tags.
What should you include in the solution?

- **A.** a role assignment condition
- **B.** a stored access policy
- **C.** just-in-time (JIT) VM access
- **D.** a shared access signature (SAS)

**A.** a role assignment condition
**Why:** Attribute-based access control (ABAC) **role assignment conditions** on Blob storage let you restrict an RBAC role so that data actions (e.g., read) are allowed only where blob **index tags** match an expression, e.g. `@Resource[Blob storage index tags] Or != 'Project=Secret'` style conditions. This makes users with a broad role (like Storage Blob Data Reader) able to see only the blobs whose index tags match — exactly the scenario. Stored access policies and SAS tokens grant static permission scopes and cannot filter by tag values at the data layer.

- **B.** A stored access policy controls SAS validity/permissions at container level; it cannot filter which blobs a user sees.
- **C.** JIT VM access is a Defender for Cloud feature for opening VM ports on demand — unrelated to blob visibility.
- **D.** A SAS grants time-boxed access to a container/blob but cannot express "only blobs whose index tag = X" per user.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-format
- https://learn.microsoft.com/en-us/azure/storage/blobs/storage-manage-find-blobs

---

## Q039 - SAS object read only

You have an Azure subscription that contains a storage account named storage1.
You need to configure a shared access signature (SAS) to ensure that users can only download blobs securely by name.
Which two settings should you configure? To answer, select the appropriate settings in the answer area.
NOTE: Each correct answer is worth one point.

![[399_c10737c9-a4ec-4033-9e07-df0afc46f60b.png]]

The answer area is the storage account's **Generate SAS** form, with these setting groups (all unchecked except Allowed services = Blob, the default):
- **Allowed services:** Blob ☑, File, Queue, Table
- **Allowed resource types:** Service, Container, Object
- **Allowed permissions:** Read, Write, Delete, List, Add, Create, Update, Process, Immutable storage, Permanent delete
- **Blob versioning permissions:** Enables deletion of versions
- **Allowed blob index permissions:** Read/Write, Filter
- **Start and expiry date/time**

**Allowed resource types → Object; Allowed permissions → Read (without List).**
**Why:** "Download blobs by name only" means a holder must be able to GET a specific blob but must **not** be able to enumerate the container. Setting the SAS to the **Object** resource type scopes it to individual blobs, and granting **Read** without **List** means a client can fetch a blob whose name it already knows but cannot call List Blobs to discover others. (Allowed services is already Blob by default; index/versioning permissions and other permissions are unnecessary for read-only downloads.)

- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview#sas-token

---

## Q077 - container read access sas

You have an Azure subscription that contains a storage account named storage1. The storage1 account contains a container named container1.
You need to configure access to container1. The solution must meet the following requirements:
- Only allow read access.
- Allow both HTTP and HTTPS protocols.
- Apply access permissions to all the content in the container.
What should you use?

- **A.** an access policy
- **B.** a shared access signature (SAS)
- **C.** Azure Content Delivery Network (CDN)
- **D.** access keys

**B.** a shared access signature (SAS)
**Why:** A **container-level service SAS** can grant **read-only** permission, work over **HTTP or HTTPS** (the `HttpsOrHttp` protocol setting), and applies to **every blob in the container** — precisely the three requirements. The SAS is generated at container scope, so its permissions cover all content within it.

- **A.** A stored access policy only defines the parameters (permissions, expiry) of SAS tokens — by itself it grants nothing and isn't the access mechanism.
- **C.** A CDN caches and serves content for performance; it isn't an access-control mechanism for the container's content.
- **D.** Account access keys grant **full** control of the whole storage account (all permissions, both protocols) — they violate "only allow read access" and the container scope.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview

---

## Q088 - sas-container-least-privilege

You have an Azure subscription that contains a storage account named storage1. The storage1 account contains blobs in a container named container1.
You plan to share access to storage1.
You need to generate a shared access signature (SAS). The solution must meet the following requirements:
- Ensure that the SAS can only be used to enumerate and download blobs stored in container1.
- Use the principle of least privilege.
Which three settings should you enable? To answer, select the appropriate settings in the answer area.

**Container (resource type) + Read (permission) + List (permission)** — with the **Blob** allowed service already enabled in the exhibit.
**Why:** The **Blob** service must be the (only) signed service. Selecting the **Container** resource type scopes the SAS to container-level APIs for container1. The **List** permission authorizes the List Blobs operation (enumeration), and the **Read** permission authorizes reading blob content, properties and metadata (download) of any blob in that container. This is the minimum set that delivers both "enumerate" and "download" without granting any write/delete capability — least privilege.

- [Shared access signatures (SAS) overview](https://learn.microsoft.com/azure/storage/common/storage-sas-overview)
- [Create an account SAS — Blob service permissions](https://learn.microsoft.com/rest/api/storageservices/create-account-sas)
- [Create a user delegation SAS — signed resource and permissions](https://learn.microsoft.com/rest/api/storageservices/create-user-delegation-sas)

---

## Q107 - storage-private-endpoint

You have an Azure subscription that contains the resources shown in the following table.

![[54_8c189edb-7938-42ee-8807-3e253fa8e805.png]]

| Name | Type | Location |
|---|---|---|
| VM1 | Virtual machine | East US |
| storage1 | Storage account | West US |

You need to ensure that data transfers between storage1 and VM1 do NOT traverse the internet.
What should you configure for storage1?

- **A.** data protection
- **B.** a private endpoint
- **C.** Public network access in the Firewalls and virtual networks settings
- **D.** a shared access signature (SAS)

**B.** a private endpoint
**Why:** A **private endpoint** for storage1 creates a private IP for the storage account inside a subnet (typically in a VNet connected to VM1's VNet). Data transfers then flow over the Microsoft backbone via Private Link — never over the public internet — even though VM1 (East US) and storage1 (West US) are in different regions. SAS (D) is an authorization mechanism and public network access settings (C) only restrict who may use the public endpoint — traffic to the public endpoint still traverses the internet path.

- **A.** Data protection settings (immutability policies, soft delete) protect data integrity, not the network path.
- **C.** Restricting public network access to selected VNet/IPs changes authorization for the public endpoint; the traffic still goes over public internet routes (unless a service endpoint is used), so this doesn't meet the requirement.
- **D.** A SAS grants time-limited access; it does not change the network path between VM1 and storage1.

- [Azure Private Link / private endpoints overview](https://learn.microsoft.com/azure/private-link/private-endpoint-overview)
- [Connect privately to a storage account using Azure Private Endpoint](https://learn.microsoft.com/azure/storage/common/storage-private-endpoint)

---

## Q109 - key-operator-role

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure Storage account named storage1.
You need to enable a user named User1 to list and regenerate storage account keys for storage1.
Solution: You assign the Reader and Data Access role to User1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The **Reader and Data Access** role grants read access to the storage account's management plane plus **read** data-plane actions (e.g., Storage Blob/File/Queue/Table Data Reader). It does **not** include the key operations `Microsoft.Storage/storageAccounts/listkeys/action` or `regeneratekey/action`, so User1 could neither list nor regenerate the storage account keys. The correct role for that task is **Storage Account Key Operator Service Role** (or a custom role with those actions).

- **A.** "Yes" is wrong because the role's permission set contains no `listkeys`/`regeneratekey` actions — the goal of key management is not met.

- [Azure built-in roles — Reader and Data Access, Storage Account Key Operator](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)
- [Storage account key operations role](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles#storage-account-key-operator-service-role)

---

## Q110 - encryption-scope-contributor

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure Storage account named storage1.
You need to enable a user named User1 to list and regenerate storage account keys for storage1.
Solution: You assign the Storage Account Encryption Scope Contributor Role to User1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The **Storage Account Encryption Scope Contributor** role manages **encryption scopes** (creating, reading, updating encryption-scoped configuration for the storage account). It includes neither `listkeys/action` nor `regeneratekey/action`, so User1 cannot list or regenerate storage account keys. The purpose-built role is **Storage Account Key Operator Service Role**.

- **A.** "Yes" is wrong — encryption-scope management is unrelated to key operations, so the stated goal is not achieved.

- [Azure built-in roles — Storage Account Encryption Scope Contributor](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)
- [Storage Account Key Operator Service Role (correct role for key list/regenerate)](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles#storage-account-key-operator-service-role)

---

## Q125 - storage-key-operator-role-regenerate

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure Storage account named storage1.
You need to enable a user named User1 to list and regenerate storage account keys for storage1.
Solution: You assign the Storage Account Key Operator Service Role to User1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** The **Storage Account Key Operator Service Role** built-in role grants exactly `Microsoft.Storage/storageAccounts/listkeys/action` (list/regenerate keys) and `Microsoft.Storage/storageAccounts/regeneratekey/action`, but no read of the account's full properties. Assigning it to User1 at the storage1 scope satisfies both requirements (list and regenerate keys) while remaining least-privilege.

- **B.** Answering "No" is wrong — this role's action set is precisely designed for key listing/regeneration.

- [Storage Account Key Operator Service Role — Azure built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#storage-account-key-operator-service-role)
- [Manage storage account access keys](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)

---

## Q182 - storage-explorer-blueprints

You need to move the **blueprint files** to Azure.

What should you do?

- **A.** Generate an access key. Map a drive, and then copy the files by using File Explorer.
- **B.** Use Azure Storage Explorer to copy the files.
- **C.** Use the Azure Import/Export service.
- **D.** Generate a shared access signature (SAS). Map a drive, and then copy the files by using File Explorer.

**B.** Use Azure Storage Explorer to copy the files.
**Why:** Storage Explorer is a GUI client that connects directly to the storage account (blobs/file shares) and does simple **drag-and-drop uploads** — ideal for moving a modest set of files like blueprint drawings, with no scripting and no shipping hardware.

- **A.** Mapping a drive with an access key only works against an **Azure Files** share (SMB), not blob containers — and it's an unnecessary manual approach.
- **C.** Azure Import/Export physically ships disks to a datacenter. It's meant for **terabytes-scale** offline transfers; for blueprint files it is slow, expensive, and pointless.
- **D.** You can't map a drive using a blob SAS token from File Explorer (drive mapping requires an SMB-based Azure Files share and account keys); a SAS also expires and isn't the right tool here.

- [Manage Azure Blob Storage resources with Storage Explorer](https://learn.microsoft.com/en-us/azure/storage/storage-explorer/vs-azure-tools-storage-explorer-blobs)
- [Azure Import/Export — use to import data to Blob Storage](https://learn.microsoft.com/en-us/azure/import-export/storage-import-export-data-to-blobs)

---

## Q238 - conditional-access-mfa-portal

You have an Azure Active Directory (Azure AD) tenant.

You need to create a conditional access policy that requires all users to use multi-factor authentication when they access the Azure portal.

Which three settings should you configure? To answer, select the appropriate settings in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: Users and groups** — assign the policy to **all users**.
**Box 2: Cloud apps** — scope the policy to the **Azure portal** cloud app (Microsoft Azure Management).
**Box 3: Grant** — enforce the access control **Require multi-factor authentication**.

A Conditional Access policy needs both an assignment (who + what) and an access control (how): these three sections complete the policy "all users must use MFA when accessing the Azure portal."

- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-cloud-apps
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant

---

## Q380 - ca-policy-grant-controls

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure Active Directory (Azure AD) subscription.
You want to implement an Azure AD conditional access policy.
The policy must be configured to require members of the Global Administrators group to use Multi-Factor Authentication and an Azure AD-joined device when they connect to Azure AD from untrusted locations.
**Solution:** You access the Azure portal to alter the grant control of the Azure AD conditional access policy.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

**Why:** Conditional Access **grant controls** are where the two access requirements are configured: *Require multi-factor authentication* and *Require device to be domain joined / Microsoft Entra joined* (the Azure AD-joined device requirement). The "untrusted locations" part is handled by the policy's location condition, and the Global Administrators group is handled by the user assignment — but the MFA + device requirements themselves are enforced through the grant controls. Altering the grant control therefore satisfies the stated requirement.

- **B. (No)** Incorrect — the grant controls section of the policy is exactly where "Require MFA" and "Require Azure AD-joined device" are selected (the series' other solutions — per-user MFA settings and session controls — are the ones that fail).

- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview

---

## Q391 - mfa-page-cannot-configure-ca

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure Active Directory (Azure AD) subscription.
You want to implement an Azure AD conditional access policy.
The policy must be configured to require members of the Global Administrators group to use Multi-Factor Authentication and an Azure AD-joined device when they connect to Azure AD from untrusted locations.
**Solution:** You access the multi-factor authentication page to alter the user settings.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** The per-user Multi-Factor Authentication page (MFA user settings — enabling/disabling MFA per user) cannot express Conditional Access requirements: it cannot target a group such as Global Administrators, cannot require an Azure AD-joined device, and cannot be scoped to untrusted locations. These requirements are configured in a **Conditional Access policy** (users = Global Admins group; condition = untrusted locations; grant = require MFA + require Azure AD-joined device). The proposed solution does not meet the goal.

- **A. (Yes)** Incorrect — per-user MFA settings only switch MFA on or off for individual accounts; they provide no device-state or location conditions.

- https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-userstates
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant

---

## Q399 - session-controls-not-the-goal

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure Active Directory (Azure AD) subscription.
You want to implement an Azure AD conditional access policy.
The policy must be configured to require members of the Global Administrators group to use Multi-Factor Authentication and an Azure AD-joined device when they connect to Azure AD from untrusted locations.
**Solution:** You access the Azure portal to alter the session control of the Azure AD conditional access policy.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** Conditional Access **session controls** manage the behavior *of an already-granted session* — app-enforced restrictions, conditional access app control, sign-in frequency, and persistent browser session. They cannot require Multi-Factor Authentication or a device state. Those two requirements live in the **grant controls** (Require MFA, Require device to be Azure AD-joined), which is the companion solution in this series. Altering session controls does not meet the goal.

- **A. (Yes)** Incorrect — session controls never enforce MFA or Azure AD-joined device state; that is the grant controls' role.

- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-session
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant

---

## Q414 - container-immutable-access-policy

You have an Azure Storage account named storage1 that contains a blob container named container1.
You need to prevent new content added to container1 from being modified for one year.
What should you configure?

- **A.** the access tier
- **B.** an access policy
- **C.** the Access control (IAM) settings
- **D.** the access level

**B.** an access policy
**Why:** WORM protection that keeps new blobs from being modified for a fixed period is delivered by **immutable Blob storage with a time-based retention policy**, and in the Azure portal this is configured through the container's **Access policy** blade (Add policy → Time-based retention, interval = 1 year). Once locked, the retention policy prevents any blob modification or deletion until the interval expires.

- **A. the access tier** — Hot/Cool/Archive control cost and retrieval latency only; they do not prevent modification.
- **C. the Access control (IAM) settings** — RBAC governs *who* can perform operations; it cannot make data immutable for a time interval (identities with the right RBAC could still overwrite blobs).
- **D. the access level** — public access level (private / blob / container) controls anonymous read access, not write protection.

- https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-blob-storage
- https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview

---

## Q450 - azcopy-storage-services

You have an Azure Storage account named storage1.
You plan to use AzCopy to copy data to storage1.
You need to identify the storage services in storage1 to which you can copy the data.
Which storage services should you identify?

- **A.** blob, file, table, and queue
- **B.** blob and file only
- **C.** file and table only
- **D.** file only
- **E.** blob, table, and queue only

**B.** blob and file only
**Why:** AzCopy v10 supports transferring data to/from **Azure Blob Storage** and **Azure Files** only. It does not support Azure Table storage or Azure Queue storage (tables/queues require tools like Storage Explorer or azcopy's predecessor tooling). So the services you can copy data into are blob and file.

- **A.** Includes table and queue — not supported by AzCopy v10.
- **C.** Omits blob (AzCopy's primary target) and includes unsupported table.
- **D.** Omits blob.
- **E.** Includes table and queue, omits file — both services are actually supported.

- [Get started with AzCopy v10](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [AzCopy supported features / services](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10#what-services-does-azcopy-support)

---

## Q520 - azcopy-supported-platforms

You have an Azure subscription that contains a storage account named storage1.

You have the devices shown in the following table.

![[552_c344882d-989a-44b1-8751-b728e467ce24.png]]

| Name | Platform |
|---|---|
| Device1 | Windows 10 |
| Device2 | Linux |
| Device3 | macOS |

From which devices can you use AzCopy to copy data to storage1?

- **A.** Device 1 only
- **B.** Device1, Device2 and Device3 ✅
- **C.** Device1 and Device2 only
- **D.** Device1 and Device3 only

**B.** Device1, Device2 and Device3

**Why:** AzCopy v10 is a standalone, cross-platform command-line utility with downloadable binaries for **Windows, Linux (tar.gz), and macOS** — all three device platforms listed. Since copying data with AzCopy only requires the utility and connectivity/authorization to storage1, every device qualifies.

- **A.** Windows-only is the legacy AzCopy (v7.x, .NET Framework) view — AzCopy v10 ships for all three platforms.
- **C. / D.** Both arbitrarily drop a supported platform; nothing in Azure's requirements excludes Linux or macOS.

- [Get started with AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [Upload blobs with AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-blobs-upload)

---

## Q522 - container-encryption-scope

You create an Azure Storage account.

You plan to add 10 blob containers to the storage account.

For one of the containers, you need to use a different key to encrypt data at rest.

What should you do before you create the container?

- **A.** Generate a shared access signature (SAS).
- **B.** Modify the minimum TLS version.
- **C.** Rotate the access keys.
- **D.** Create an encryption scope.

**D.** Create an encryption scope.

**Why:** *Encryption scopes* provide per-container encryption key management on a storage account. You create an encryption scope first (with its own Microsoft-managed or customer-managed key in Key Vault/Managed HSM), and then when you create the container you assign that scope to it. The other nine containers continue using the account's default encryption, while the special container is encrypted with a different key — exactly the scenario's requirement.

- **A.** A shared access signature delegates *access* to data for a time period; it does not change which key encrypts data at rest.
- **B.** The minimum TLS version controls transport-layer security for client connections, not data-at-rest encryption.
- **C.** Rotating the access keys changes the credentials used to access the account; it neither changes the encryption key nor provides per-container keys.

- [Encryption scopes for Blob Storage](https://learn.microsoft.com/en-us/azure/storage/common/encryption-scope-overview)
- [Customer-managed keys for Azure Storage encryption](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)

---
