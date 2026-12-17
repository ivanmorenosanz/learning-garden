---
tags: [azure, az-104, storage, blob, lifecycle]
created: 2026-10-21
source:
  - AZ-104 course modules 14.01, 14.07
  - https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview
  - https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview
  - https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview
---

# 02 — Azure Blob Storage

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 3 — Storage|Storage]]

**In one sentence:** Blob Storage is Azure's object store for massive amounts of unstructured data — files, images, video, backups, logs, and data-lake content — organised into **containers** inside a storage account.

## 1. Blob types

| Type | Built for | Example |
|---|---|---|
| **Block blob** | Text/binary objects, chunked uploads | Photos, documents, backups |
| **Append blob** | Append-only writes | Application logs, audit trails |
| **Page blob** | Random read/write 512-byte pages | VHDs, databases |

Most workloads use **block blobs**. Page blobs back unmanaged disks; append blobs are for log-style writes.

## 2. Containers and the namespace

Blob storage has a **flat namespace**: containers hold blobs, and "folders" are just `/` characters in the blob name.

```
container: images
  products/shoes/red.png
  products/shoes/blue.png
  logo.svg
```

There is no real directory object — listing by prefix simulates folders. This is why renaming a "folder" is actually copying every blob.

Container names: 3–63 characters, lowercase letters, numbers and hyphens, must start with a letter or number.

## 3. Upload, download and manage

```bash
# Authenticate with Entra ID instead of account keys
az storage container create --name images --account-name stshopprod001 --auth-mode login

az storage blob upload \
  --account-name stshopprod001 \
  --container-name images \
  --name products/shoes/red.png \
  --file .\red.png \
  --auth-mode login

az storage blob list \
  --account-name stshopprod001 \
  --container-name images \
  --auth-mode login \
  --output table

az storage blob download \
  --account-name stshopprod001 \
  --container-name images \
  --name products/shoes/red.png \
  --file .\downloaded.png \
  --auth-mode login

az storage blob delete \
  --account-name stshopprod001 \
  --container-name images \
  --name products/shoes/red.png \
  --auth-mode login
```

`--auth-mode login` uses your Entra identity and requires a data-plane role such as **Storage Blob Data Contributor**. `--auth-mode key` uses the account key (full access, no identity audit).

## 4. Snapshots, versioning and soft delete

These are three different protections — a classic exam topic.

| Feature | What it does | Scope | Retention |
|---|---|---|---|
| **Snapshot** | Manual, read-only copy of a blob at a point in time | One blob | Until deleted |
| **Versioning** | Automatic previous version on every overwrite/delete | Account | Configurable/indefinite |
| **Soft delete** | Keeps deleted blobs/containers recoverable | Blob and container | 1–365 days (blob), 7–365 (container) |
| **Immutable storage** | WORM — blocks modification/deletion | Container/blob | Legal hold or fixed period |

- **Versioning** and **soft delete** can be combined; both are recommended.
- A **snapshot** has its own blob ID with a `?snapshot=<datetime>` suffix.
- **Container soft delete** protects against deleting the whole container; it is separate from blob soft delete.
- **Immutable policies** cannot be shortened or removed before expiry (time-based retention). Legal hold has no expiry until cleared.

```bash
# Enable versioning and soft delete
az storage account blob-service-properties update \
  --account-name stshopprod001 \
  --resource-group rg-shop-prod \
  --enable-versioning true \
  --enable-delete-retention true \
  --delete-retention-days 30 \
  --enable-container-delete-retention true \
  --container-delete-retention-days 30

# Take a snapshot
az storage blob snapshot \
  --account-name stshopprod001 \
  --container-name images \
  --name logo.svg \
  --auth-mode login
```

## 5. Lifecycle management

Lifecycle rules move or delete blobs based on age, last access, prefix or index tags.

`policy.json`:

```json
{
  "rules": [
    {
      "name": "logs-tier-and-expire",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": ["blockBlob"],
          "prefixMatch": ["logs/"]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": { "daysAfterModificationGreaterThan": 30 },
            "tierToCold": { "daysAfterModificationGreaterThan": 90 },
            "tierToArchive": { "daysAfterModificationGreaterThan": 180 },
            "delete": { "daysAfterModificationGreaterThan": 365 }
          },
          "snapshot": {
            "delete": { "daysAfterCreationGreaterThan": 90 }
          },
          "version": {
            "delete": { "daysAfterCreationGreaterThan": 180 }
          }
        }
      }
    }
  ]
}
```

```bash
az storage account management-policy create \
  --account-name stshopprod001 \
  --resource-group rg-shop-prod \
  --policy @policy.json
```

Filters you can use:

| Filter | Meaning |
|---|---|
| `prefixMatch` | Blob name prefix (folder-like) |
| `blobTypes` | `blockBlob`, `appendBlob`, `pageBlob` |
| `blobIndexMatch` | Key/value index tags |
| `daysAfterModificationGreaterThan` | Age since last write |
| `daysAfterLastAccessTimeGreaterThan` | Age since last read (requires last-access tracking) |
| `daysAfterCreationGreaterThan` | Age since creation (snapshots/versions) |

> [!tip] Expert corner — rule precedence
> Multiple rules can match a blob. Azure evaluates them and the **lowest tier / earliest delete** generally wins according to policy semantics. Test with a short-lived prefix before applying organisation-wide. Lifecycle runs asynchronously — expect up to 24–48 hours for a large account.

## 6. Blob index tags and metadata

| Feature | Purpose | Queryable |
|---|---|---|
| **Metadata** | Arbitrary key/value on a blob | No (read per blob) |
| **Index tags** | Up to 10 key/value tags | Yes, with `@container='...' AND "tag"='value'` |
| **Properties** | Built-in (content type, size, ETag, tier) | Yes |

Use index tags to find blobs by business attributes (`customer=acme`, `status=raw`) without scanning every object.

## 7. Immutable storage

| Mode | Behaviour |
|---|---|
| **Time-based retention** | Blobs cannot be modified/deleted until the retention period expires |
| **Legal hold** | Blobs cannot be modified/deleted until the hold is cleared |

Use for regulatory records, financial data, legal evidence. Configure at container level; individual blob versions can be protected.

> [!warning] Immutability is not reversible
> Once a time-based policy is locked, you cannot shorten or remove it. Design retention periods with legal/compliance, and test on a non-production container.

## 8. Static website hosting

Blob Storage can serve a static site directly:

- Enable **Static website** on the account.
- Files live in the reserved `$web` container.
- Set `index.html` and `error.html`.
- Endpoint: `https://<account>.z<XX>.web.core.windows.net/`.

```bash
az storage blob service-properties update \
  --account-name stshopprod001 \
  --static-website \
  --index-document index.html \
  --404-document error.html
```

For custom domains, CDN/Front Door, HTTPS and global latency, put **Azure Front Door** or a CDN in front.

## 9. Public access

| Level | Who can read |
|---|---|
| **Private** | Only authenticated/authorised requests |
| **Blob** | Anyone who knows the blob URL |
| **Container** | Anyone can list the container and read blobs |

Account-level `AllowBlobPublicAccess` can be **disabled**, which overrides container-level public access. Microsoft recommends disabling it unless you deliberately host public content.

## 10. Pricing

Blob cost has four moving parts:

1. **Capacity** per GB/month, by tier and redundancy.
2. **Operations** — write/read/list per 10,000.
3. **Data retrieval** — Cool/Cold/Archive reads.
4. **Egress** — data leaving Azure.
5. **Early deletion** — if you delete before the tier minimum.

```text
Example (illustrative):
100 GB Hot block blob     100 × $0.018      = $1.80
1M write operations       100 × $0.05       = $5.00
1M read operations        100 × $0.004      = $0.40
Egress 10 GB              10 × $0.087      = $0.87
--------------------------------------------------
Approx. monthly                               $8.07
```

Use the [pricing calculator](https://azure.microsoft.com/pricing/calculator/) and monitor with **Cost Management → Cost analysis** filtered by the storage account.

## Exam traps

| Trap | Reality |
|---|---|
| "Blob folders are real directories." | Flat namespace; folders are name prefixes. |
| "Soft delete and versioning are the same." | Soft delete recovers deletes; versioning keeps every overwrite. |
| "Deleting a container can always be undone." | Only if container soft delete is enabled and within retention. |
| "Archive blobs are readable immediately." | Rehydration is required (hours). |
| "Lifecycle rules apply instantly." | Asynchronous; can take up to 24–48 h. |
| "Public access at container level always works." | Account-level public access can disable it. |
| "Immutable policy can be removed by an Owner." | Locked time-based retention cannot be shortened/removed. |
| "Blob index tags are the same as metadata." | Index tags are queryable; metadata is not. |

## Exercises

### Exercise 1 — Protect against ransomware
A finance team stores invoices in a container. They need protection against accidental and malicious deletion, with 7-year retention. Design the controls.

> [!success]- Solution
> Enable **blob versioning**, **blob soft delete** (30+ days), **container soft delete**, and a **time-based immutability policy** of 7 years on the container (lock it after testing). Disable public access, require Entra ID data-plane roles, restrict network access with a private endpoint, enable **Defender for Storage** and diagnostic logs. Add **Azure Backup for blobs** if you need a separate recovery copy. Note: immutability prevents deletion even by Owners.

### Exercise 2 — Cost optimization
A logging account writes 50 GB/day and reads only during incidents (rare). Current tier is Hot and data is kept forever. Propose a lifecycle policy.

> [!success]- Solution
> Keep 7 days Hot (active troubleshooting), move to Cool at 30 days, Cold at 90 days, Archive at 180 days, delete at 365 days (or retain 7 years in Archive if required). Add a separate rule for snapshots/versions. Watch the 180-day Archive minimum and retrieval costs during incidents. Use `prefixMatch: ["logs/"]` so other data is unaffected.

### Exercise 3 — Access pattern
Users must be able to download a file via a direct URL for 2 hours without an Azure account, but the container must not be listable. Which option?

> [!success]- Solution
> Generate a **service SAS** scoped to the individual blob with `read` permission and a 2-hour expiry (or a **user delegation SAS**, which is more secure because it is backed by Entra ID). Keep the container private. Do not use container-level anonymous access. Prefer a **stored access policy** if you need to revoke many SAS tokens at once.

## References

- [Blob Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview)
- [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
- [Blob versioning](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview)
- [Soft delete](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview)
- [Immutable storage](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview)
- [Static website hosting](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website)
- [Blob pricing](https://azure.microsoft.com/pricing/details/storage/blobs/)
