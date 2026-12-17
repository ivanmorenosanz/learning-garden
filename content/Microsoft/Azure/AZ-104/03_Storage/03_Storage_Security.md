---
tags: [azure, az-104, storage, security, sas, encryption, private-endpoint]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 15.01–15.06, 18.03
  - https://learn.microsoft.com/en-us/azure/storage/common/storage-security-guide
  - https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview
  - https://learn.microsoft.com/en-us/azure/storage/common/storage-service-encryption
---

# 03 — Storage security: identity, SAS, encryption and network

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 3 — Storage|Storage]]

**In one sentence:** Secure storage in layers — **who** (Entra ID/RBAC vs keys vs SAS), **how** (TLS, SMB encryption, encryption at rest), **where** (firewall, service endpoint, private endpoint), and **what happens after** (soft delete, immutability, logging).

## 1. Authentication options

| Method | Identity | Scope | Best for |
|---|---|---|---|
| **Microsoft Entra ID** | User, group, service principal, managed identity | Blob, Queue, Table; Files via identity | Default for apps and users |
| **Shared key** | Account key | Entire account | Legacy tools, emergency admin |
| **Shared access signature (SAS)** | Signed token | Delegated, time-bound | External partners, temporary access |
| **Anonymous** | None | Container/blob if enabled | Public content only |

> [!warning] Shared key = root access
> Anyone with the account key can do anything in the account, and actions are logged as "account owner" without a meaningful identity. Microsoft recommends **disabling shared key access** (`--allow-shared-key-access false`) and using Entra ID + SAS.

### Identity-based access for Blob/Queue/Table

Assign a **data-plane** role:

```bash
az role assignment create \
  --assignee-object-id <managed-identity-object-id> \
  --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Contributor" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-shop-prod/providers/Microsoft.Storage/storageAccounts/stshopprod001
```

| Role | Access |
|---|---|
| `Storage Blob Data Reader` | Read/list blobs |
| `Storage Blob Data Contributor` | Read/write/delete blobs |
| `Storage Blob Data Owner` | Full data access + POSIX ACLs (Data Lake) |
| `Storage Queue Data Contributor` | Send/receive/delete messages |
| `Storage Table Data Contributor` | Table data |

### Account keys and key-operator access

Shared keys are account-wide credentials, so access to them is itself a privileged operation. **Reader** and **Storage Account Contributor** cannot list keys; listing keys is a `POST` action. For automation that only rotates keys, use the built-in **Storage Account Key Operator Service Role** at the narrowest storage-account scope rather than granting Owner or a data-plane role. Rotating a key invalidates SAS tokens signed with that key, so coordinate rotation with clients or move them to Entra ID/user-delegation SAS.

> [!info] Attribute-based access control (ABAC)
> Blob data-role assignments can add conditions on fields such as blob path or blob index tags, for example allowing read only when `blob/indexTags['department'] == 'finance'`. This narrows an existing data-plane role; it does not replace the role assignment. Dump Q043/Q131 test the difference between role conditions and control-plane roles.

## 2. Shared Access Signatures (SAS)

A SAS is a **signed URL** that grants limited access for a limited time.

### Three types

| Type | Signed with | Scope | Max lifetime |
|---|---|---|---|
| **User delegation SAS** | Entra ID credentials | One blob/container (Blob only) | 7 days |
| **Service SAS** | Account key (or stored access policy) | One service (blob, queue, table, file) | Policy-defined |
| **Account SAS** | Account key | Multiple services, service-level operations | Policy-defined |

**Prefer user delegation SAS** for blob access: it is backed by Entra ID, can be revoked by revoking the delegator's permissions, and does not expose the account key.

### Anatomy of a blob SAS URL

```
https://stshopprod001.blob.core.windows.net/images/logo.svg
  ?sv=2022-11-02          storage service version
  &st=2026-10-21T08:00Z   start time
  &se=2026-10-21T10:00Z   expiry
  &sr=b                   resource: b=blob, c=container, d=directory, s=share
  &sp=r                   permissions: r=read, w=write, d=delete, l=list, a=add, c=create
  &spr=https              protocol
  &sig=...                signature
```

Common parameters:

| Param | Meaning |
|---|---|
| `sv` | Storage service version |
| `ss` | Services (account SAS): `b`, `q`, `t`, `f` |
| `srt` | Resource types (account SAS): `s`, `c`, `o` |
| `sp` | Permissions (least privilege!) |
| `st` / `se` | Start / expiry (UTC, ISO 8601) |
| `spr` | Protocol (`https` only recommended) |
| `sip` | Allowed IP range |
| `si` | Stored access policy identifier |
| `sr` | Resource (`b`, `c`, `d`, `s`) |
| `sig` | HMAC signature |

> [!warning] SAS is a bearer token
> Anyone who has the URL has the access. Treat it like a password: short expiry, HTTPS only, least permissions, avoid logging it, and never commit it to Git.

### Generate a SAS

```bash
# User delegation SAS for one blob, read-only, 2 hours
az storage blob generate-sas \
  --account-name stshopprod001 \
  --container-name images \
  --name logo.svg \
  --permissions r \
  --expiry 2026-10-21T10:00Z \
  --auth-mode login \
  --as-user \
  --full-uri

# Service SAS for a container, read/list, 24 hours
az storage container generate-sas \
  --account-name stshopprod001 \
  --name images \
  --permissions rl \
  --expiry 2026-10-22T10:00Z \
  --auth-mode key \
  --https-only
```

## 3. Stored access policies

A stored access policy is a **named, server-side policy** on a container, queue, table or file share. A service SAS references it with `si=<policy-name>`.

Why use one:

- Change or revoke permissions/expiry **without reissuing** every SAS.
- Delete the policy to invalidate all SAS tokens that reference it.
- Centralise the rules for many clients.

Limits: up to **5 stored access policies** per container/queue/table/share.

```bash
# Create a policy: read-only, valid for 30 days
az storage container policy create \
  --account-name stshopprod001 \
  --container-name images \
  --name "vendor-read-30d" \
  --permissions r \
  --start 2026-10-21T00:00Z \
  --expiry 2026-11-20T00:00Z

# Generate a SAS that references the policy
az storage blob generate-sas \
  --account-name stshopprod001 \
  --container-name images \
  --name logo.svg \
  --policy-name "vendor-read-30d" \
  --auth-mode key \
  --full-uri
```

> [!tip] Expert corner — revocation
> Rotating the account key invalidates **all** SAS tokens signed with that key, which is a blunt instrument. A stored access policy lets you revoke a subset by deleting/changing the policy. User delegation SAS can be revoked by revoking the user's `Microsoft.Storage/storageAccounts/blobServices/generateUserDelegationKey/action` permission or by removing their data role.

## 4. Encryption

### At rest

| Layer | Default | Options |
|---|---|---|
| **Storage service encryption (SSE)** | Always on, AES-256 | Microsoft-managed keys (PMK) or customer-managed keys (CMK) |
| **Infrastructure encryption** | Off | Enable **at account creation** for double encryption |
| **Encryption scopes** | Account-level | Container-level CMK for Blob |
| **Client-side encryption** | Off | Encrypt before upload (SDK) |

**CMK setup:**

1. Create a Key Vault with soft delete + purge protection.
2. Create an RSA key (2048/3072/4096).
3. Grant the storage account's **system-assigned managed identity** `Key Vault Crypto Service Encryption User`.
4. Configure the account: `--encryption-key-source Microsoft.KeyVault --encryption-key-vault <uri> --encryption-key-name <key>`.

```bash
az storage account update \
  --name stshopprod001 \
  --resource-group rg-shop-prod \
  --encryption-key-source Microsoft.KeyVault \
  --encryption-key-vault https://kv-shop-prod.vault.azure.net/ \
  --encryption-key-name storage-cmk
```

### In transit

- **HTTPS only** (`--https-only true`).
- **Minimum TLS 1.2** (1.3 where supported).
- **SMB 3.1.1** with encryption for Azure Files.
- **NFS 4.1** encrypts in transit for premium file shares.
- Disable SMB 1.0 on clients.

## 5. Network security

| Layer | Control |
|---|---|
| **Public endpoint** | Account reachable from internet (subject to firewall) |
| **Firewall: selected networks** | Allow specific VNets/subnets (service endpoint) and public IPs |
| **Private endpoint** | Private IP in your VNet; disable public access |
| **Trusted Azure services** | Allow Backup, Defender, etc. to bypass the firewall |
| **Network routing** | Prefer Microsoft backbone for Azure-to-Azure traffic |

```bash
# Deny by default, allow a VNet subnet via service endpoint
az storage account update \
  --name stshopprod001 \
  --resource-group rg-shop-prod \
  --default-action Deny \
  --bypass AzureServices

az storage account network-rule add \
  --account-name stshopprod001 \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --subnet app
```

For a private endpoint, the storage account gets a NIC in your subnet and a privatelink FQDN. You must also configure **Private DNS** so `stshopprod001.blob.core.windows.net` resolves to the private IP inside the VNet.

## 6. Identity-based access for Azure Files

Azure Files supports SMB identity-based access:

| Identity source | Clients | Notes |
|---|---|---|
| **On-prem AD DS** | Domain-joined Windows | Requires line of sight to DC, Kerberos |
| **Microsoft Entra Domain Services** | Domain-joined to the managed domain | Managed DCs in Azure |
| **Entra Kerberos** | Entra-joined/hybrid Windows | Cloud-only identity, no domain controller |

Share-level permissions use Azure RBAC roles:

- `Storage File Data SMB Share Reader`
- `Storage File Data SMB Share Contributor`
- `Storage File Data SMB Share Elevated Contributor` (can change ACLs)

Directory/file-level permissions use NTFS ACLs (Windows) or POSIX (NFS). Both layers are evaluated.

The share's **default share-level permission** is **None** at initialization. It can be changed to Reader, Contributor or Elevated Contributor for authenticated identities, but a broad default grants access before per-file NTFS ACLs are considered. Prefer explicit share-level RBAC assignments and least-privilege NTFS ACLs. Only one identity source (AD DS, Entra Domain Services or Entra Kerberos) can be enabled on a storage account at a time (dump Q108/Q136).

## 7. Best-practice checklist

- [ ] Disable shared key access; use Entra ID + managed identities.
- [ ] Prefer **user delegation SAS**; short expiry; HTTPS only; least permissions.
- [ ] Use stored access policies for revocable partner access.
- [ ] Rotate keys on a schedule; store them in Key Vault, never in code.
- [ ] Disable public blob access unless hosting public content.
- [ ] Require TLS 1.2+ and HTTPS.
- [ ] Use private endpoints for production data; deny public network by default.
- [ ] Enable soft delete, versioning and immutability where required.
- [ ] Enable Defender for Storage and diagnostic logs to Log Analytics.
- [ ] Separate storage accounts by data classification and workload.
- [ ] Use CMK only when you have a Key Vault operating model.
- [ ] Back up blobs/files where the data is not reproducible.

## Exam traps

| Trap | Reality |
|---|---|
| "SAS gives access to the whole account." | Only the resource and permissions encoded in the token. |
| "Rotating a key revokes only one SAS." | It revokes **all** SAS tokens signed with that key. |
| "Stored access policies work with account SAS." | They apply to **service SAS** (and are referenced by `si`). |
| "User delegation SAS works for Files and Queues." | It is **Blob only**. |
| "CMK can be enabled after creation with no identity." | The storage account needs a managed identity with Key Vault permissions. |
| "Infrastructure encryption can be turned on later." | It must be enabled at account creation. |
| "Disabling public access blocks private endpoints." | Private endpoints remain available; you disable the public path. |
| "Azure Files identity-based access works for Linux NFS." | NFS uses POSIX permissions and a different model. |

## Exercises

### Exercise 1 — Vendor upload
A vendor must upload files to one container for 30 days, and you must be able to revoke access immediately without rotating keys. Design it.

> [!success]- Solution
> Create a **stored access policy** on the container with `write`/`create` (and `read` if needed), start now, expiry 30 days. Issue a **service SAS** referencing the policy (`si=vendor-upload`). To revoke, delete or shorten the policy — all SAS tokens referencing it stop working. Keep the container private, require HTTPS, and scope the SAS to the container (not the account). If the vendor supports Entra ID, prefer a guest identity + `Storage Blob Data Contributor` scoped to the container instead.

### Exercise 2 — Private app access
An App Service must read blobs from a storage account with **no public network access**. What do you configure?

> [!success]- Solution
> Create a **private endpoint** for the storage account's `blob` sub-resource in the App Service's VNet integration subnet. Disable public network access on the account. Configure **Private DNS** (`privatelink.blob.core.windows.net`) linked to the VNet so the SDK resolves the private IP. Grant the App Service's **managed identity** `Storage Blob Data Reader` on the account. No keys or SAS are needed.

### Exercise 3 — CMK
Security requires that Microsoft cannot manage the storage encryption key. Outline the steps and the failure mode if Key Vault is unavailable.

> [!success]- Solution
> Key Vault with soft delete/purge protection → RSA key → grant the storage account's system-assigned identity `Key Vault Crypto Service Encryption User` → set `keySource=Microsoft.KeyVault` with vault URI and key name. If the vault/key becomes unavailable, the storage account cannot decrypt data and requests fail; keep the vault highly available, enable purge protection, and monitor key expiry. Use a key rotation policy.

### Exercise 4 — Why does the SAS fail?
A colleague generated a SAS with `--auth-mode key`, then rotated the account key. The SAS returns 403. Why? What if it had used a stored access policy?

> [!success]- Solution
> The SAS signature was computed with the old key; rotating the key invalidates the signature. A stored access policy controls permissions/expiry but the SAS is still signed with a key, so key rotation still invalidates it. To avoid this, use **user delegation SAS** (Entra-backed) or reissue SAS tokens after rotation.

## References

- [Azure Storage security guide](https://learn.microsoft.com/en-us/azure/storage/common/storage-security-guide)
- [SAS overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Grant limited access with SAS](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview#how-a-shared-access-signature-works)
- [Stored access policies](https://learn.microsoft.com/en-us/azure/storage/common/storage-stored-access-policy)
- [Storage encryption](https://learn.microsoft.com/en-us/azure/storage/common/storage-service-encryption)
- [Customer-managed keys](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)
- [Azure Files identity-based access](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable)
- [Defender for Storage](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction)
