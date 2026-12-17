---
tags: [azure, az-104, storage, redundancy, sku]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 13.01–13.04
  - https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview
  - https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy
  - https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview
---

# 01 — Storage accounts and redundancy

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 3 — Storage|Storage]]

**In one sentence:** A storage account is a globally unique namespace that exposes Azure's four storage services — **Blob, Files, Queue, Table** — with a chosen performance tier and replication strategy.

```
https://<account>.blob.core.windows.net/<container>/<blob>
https://<account>.file.core.windows.net/<share>/<path>
https://<account>.queue.core.windows.net/<queue>
https://<account>.table.core.windows.net/<table>
```

## 1. Account types

| Type | Services | Performance | Typical use |
|---|---|---|---|
| **Standard general-purpose v2 (GPv2)** | Blob, Files, Queue, Table | Standard | Default for almost everything |
| **Premium block blobs** | Blob (block/append) | Premium | Low-latency, high-transaction blobs |
| **Premium file shares** | Azure Files only | Premium | SMB/NFS shares needing high IOPS |
| **Premium page blobs** | Page blobs only | Premium | VHDs for unmanaged disks / custom VMs |

Older kinds (`Storage`, `BlobStorage`, `General-purpose v1`) still exist but new work should use **GPv2** unless you need premium performance.

> [!info] New to Azure?
> "Kind" = which services and API shape. "SKU" = performance + redundancy (e.g. `Standard_ZRS`, `Premium_LRS`). "Tier" = hot/cool/cold/archive cost profile for blobs.

### Naming rules

- 3–24 characters.
- Lowercase letters and numbers only.
- **Globally unique** across all Azure customers.
- No hyphens, no uppercase.

A name like `stshopprod001` is valid; `st-shop-prod` is not.

## 2. Replication strategies

| Strategy | Copies | Where | Durability | Read from secondary | Use |
|---|---|---|---|---|---|
| **LRS** | 3 | One datacentre | 11 nines | No | Cheapest; non-critical |
| **ZRS** | 3 | Three zones in one region | 12 nines | No | Zone failure resilience |
| **GRS** | 6 | LRS primary + LRS in paired region | 16 nines | No | Regional disaster recovery |
| **GZRS** | 6 | ZRS primary + LRS secondary | 16 nines | No | Best durability + zone resilience |
| **RA-GRS** | 6 | GRS + read endpoint | 16 nines | **Yes** | Read-heavy DR |
| **RA-GZRS** | 6 | GZRS + read endpoint | 16 nines | **Yes** | Maximum resilience |

Key facts:

- **RPO** for GRS/GZRS is typically **under 15 minutes** — the time to replicate the last writes. A failover can lose data written since the last replication.
- A **customer-initiated failover** promotes the secondary to primary. After failover the account is **LRS** in the former secondary region; re-enable geo-replication afterwards.
- **RA-GRS/RA-GZRS** give a secondary endpoint: `<account>-secondary.blob.core.windows.net`.
- ZRS is not available in every region, and not every account type supports every combination.

```mermaid
flowchart LR
  subgraph Primary["Primary region: West Europe"]
    L["LRS: 3 copies in one DC"]
    Z["ZRS: 3 copies across zones"]
  end
  subgraph Secondary["Paired region: North Europe"]
    S["LRS: 3 copies"]
  end
  L -->|GRS| S
  Z -->|GZRS| S
```

### Choosing redundancy

| Requirement | Choice |
|---|---|
| Cheapest, dev/test, easily recreated | LRS |
| Survive a zone outage, single region | ZRS |
| Survive a region outage | GRS or GZRS |
| Read from secondary during DR | RA-GRS or RA-GZRS |
| Compliance requires 16-nines durability | GRS/GZRS |

## 3. Blob access tiers

| Tier | Storage cost | Access cost | Minimum duration | Typical use |
|---|---|---|---|---|
| **Hot** | Highest | Lowest | None | Active data |
| **Cool** | Lower | Higher | **30 days** | Infrequent access, 30+ days |
| **Cold** | Lower still | Higher | **90 days** | Rarely accessed, backup |
| **Archive** | Lowest | Highest + rehydration | **180 days** | Long-term retention |

- Early deletion before the minimum duration incurs a **prorated penalty**.
- **Archive is offline**: you must **rehydrate** to Hot or Cool before reading. Standard rehydration can take hours; high-priority is faster and more expensive.
- **Smart tier** (where available) moves blobs automatically based on access patterns.
- Tier can be set at the account default and overridden per blob.

## 4. Creating and changing accounts

Portal: **Storage accounts → Create** → subscription, RG, name, region, performance, redundancy, access tier, networking, encryption, tags.

CLI:

```bash
# Standard GPv2, ZRS, Hot
az storage account create \
  --name stshopprod001 \
  --resource-group rg-shop-prod \
  --location westeurope \
  --sku Standard_ZRS \
  --kind StorageV2 \
  --access-tier Hot \
  --min-tls-version TLS1_2 \
  --allow-blob-public-access false \
  --https-only true

# Show endpoints and keys
az storage account show -n stshopprod001 -g rg-shop-prod --query primaryEndpoints
az storage account keys list -n stshopprod001 -g rg-shop-prod -o table

# Change redundancy (only supported combinations; conversion can be asynchronous)
az storage account update -n stshopprod001 -g rg-shop-prod --sku Standard_GZRS
```

> [!warning] Redundancy conversion is not a universal in-place switch
> Supported conversions depend on account kind, region and current SKU. Some conversions run as a live migration; unsupported paths require a new account and a data-copy/migration plan. Check the current redundancy documentation before promising a no-downtime conversion (dump Q084/Q134/Q307).

> [!warning] `az storage account keys list` is a POST action
> A **Reader** or a **ReadOnly lock** will block it. Prefer Entra ID data-plane roles or a SAS for applications; use keys only for emergency/admin tasks.

## 5. Object replication

Replicates **block blobs** asynchronously from a source account to a destination (different region/subscription/tenant).

Requirements:

- Both accounts must be **Standard GPv2 or Premium block blob** accounts; object replication copies **block blobs only**.
- **Blob versioning** enabled on both source and destination.
- **Change feed** enabled on the source.
- Destination container must exist and is read-only for writes while the replication rule is active.
- Source and destination can use different replication strategies and can be in different regions, subscriptions or tenants (cross-tenant replication is disabled by default for newer accounts unless explicitly allowed).
- Rules can filter by prefix or minimum creation time. **Existing blobs are not copied by default**; opt in to copy them or set a custom copy scope.

Important limits:

- It does **not** replicate snapshots, append blobs or page blobs.
- It is not supported when the account has a **hierarchical namespace** (ADLS Gen2), and it does not copy blobs uploaded through Data Lake APIs.
- Archived blobs cannot be replicated; rehydration alone does not trigger replication.
- A source can replicate to at most **two** destination accounts, and an account can be the destination of at most **two** policies.

Use cases: lower read latency, regional DR, distribute content, consolidate logs.

> Object replication is **not** a backup. It replicates deletions and changes (depending on rule), and it is asynchronous. Use Azure Backup/immutable storage for protection.

## 6. Encryption and transport

- **Encryption at rest is always on** — AES-256, Microsoft-managed keys by default.
- **Customer-managed keys (CMK)** via Key Vault for stricter control (see [[03_Storage_Security|Storage security]]).
- **Infrastructure encryption** adds a second layer of encryption at the hardware level.
- **Secure transfer required** enforces HTTPS.
- **Minimum TLS version** should be 1.2 (or higher).
- **SMB encryption** is available for Azure Files.

## 7. Networking

| Option | How it works |
|---|---|
| **Public endpoint** | Accessible from the internet, optionally restricted by firewall/IP rules |
| **Selected networks** | Allow specific VNets/subnets via **service endpoints** or specific public IPs |
| **Private endpoint** | A private IP in your VNet via **Azure Private Link**; public access can be disabled |
| **Trusted Microsoft services** | Allow Azure services (e.g. Backup) to bypass the firewall |

See [[05_Routing_Endpoints_PrivateLink|Routing, endpoints and Private Link]].

## 8. Pricing model

Storage cost = **capacity** + **transactions** + **data transfer** + **early deletion** + **replication**.

Example (illustrative, not a quote):

```
100 GB Hot block blob           100 × $0.018        = $1.80
100 GB write transactions       (per 10k operations) = $0.05
Data egress to internet         0 GB                 = $0.00
-----------------------------------------------------------
Approx. monthly                  $1.85
```

Real prices vary by region, redundancy, tier and currency. Always use the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) and the [storage pricing page](https://azure.microsoft.com/pricing/details/storage/blobs/).

## 9. Limits worth remembering

| Limit | Value |
|---|---|
| Account name | 3–24 lowercase alphanumeric, globally unique |
| Max tags per resource | 50 |
| Blob container name | 3–63 chars, lowercase letters/numbers/hyphens |
| Block blob max size | See scalability targets (very large; chunked upload) |
| Default max storage accounts per region per subscription | 250 (quota increase available) |
| Reserved IPs per subnet | 5 (not storage, but often confused in networking questions) |

## Exam traps

| Trap | Reality |
|---|---|
| "GRS gives read access to the secondary by default." | Only **RA-GRS/RA-GZRS** do. |
| "Failover keeps all data." | Data since the last replication may be lost (RPO up to ~15 min). |
| "Archive blobs can be read immediately." | They must be rehydrated. |
| "Cool tier has no minimum duration." | 30 days (Cold 90, Archive 180). |
| "Premium file shares support all storage services." | Premium FileStorage is Azure Files only. |
| "Storage account name can contain hyphens." | No. |
| "Changing redundancy is always possible." | Only supported combinations/regions; some changes require a new account or migration. |
| "Object replication is a backup." | No; it is asynchronous replication and can propagate deletes. |

## Exercises

### Exercise 1 — Choose redundancy
A healthcare app stores X-rays in West Europe. It must survive a zone failure and a region failure, and radiologists in North Europe need read access to the replica during a regional outage. Which SKU?

> [!success]- Solution
> **RA-GZRS** (`Standard_RAGZRS`): ZRS in the primary for zone resilience, geo-replication to the paired region for regional DR, and read access to the secondary endpoint. If cost is a concern, RA-GRS trades zone resilience for lower cost.

### Exercise 2 — Tier selection
Logs are written continuously but read only during audits, typically 8 months later. Which tier and what is the risk?

> [!success]- Solution
> **Archive** after a short Hot period (use lifecycle rules). Risk: 180-day minimum duration, so deleting/rewriting early incurs penalties; reads require rehydration (hours). Keep the last 30–90 days in Hot/Cool for operational troubleshooting.

### Exercise 3 — Name and endpoint
Is `st-shop-prod` a valid storage account name? What would the blob endpoint be for `stshopprod001`?

> [!success]- Solution
> `st-shop-prod` is invalid (hyphens, length is okay but characters are not). For `stshopprod001`, the blob endpoint is `https://stshopprod001.blob.core.windows.net/`.

### Exercise 4 — Failover
A GRS account in West Europe fails over to North Europe. What is the replication state after failover, and what should you do next?

> [!success]- Solution
> After failover, the account is **LRS** in North Europe (the former secondary). Re-enable geo-replication to a new paired region (or back to West Europe when available) to restore geo-durability. Expect some data loss for writes after the last replication.

## References

- [Storage account overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Object replication](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-overview)
- [Storage scalability targets](https://learn.microsoft.com/en-us/azure/storage/common/scalability-targets-standard-account)
- [Storage pricing](https://azure.microsoft.com/pricing/details/storage/blobs/)
- [Pricing calculator](https://azure.microsoft.com/pricing/calculator/)
