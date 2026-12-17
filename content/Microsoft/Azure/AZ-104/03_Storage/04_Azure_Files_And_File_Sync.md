---
tags: [azure, az-104, storage, files, file-sync, azcopy]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 16.01, 16.04–16.05, 17.02–17.03
  - https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction
  - https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-introduction
  - https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10
---

# 04 — Azure Files, File Sync and data transfer

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 3 — Storage|Storage]]

**In one sentence:** Azure Files is a managed SMB/NFS file share in the cloud; Azure File Sync extends it to on-prem Windows Servers with cloud tiering, and AzCopy/Storage Explorer/Data Box move the data.

## 1. Azure Files vs Blob

| | Azure Files | Azure Blob |
|---|---|---|
| Access | SMB 3.1.1, NFS 4.1, REST | REST, SDK, Data Lake |
| Structure | True directories and files | Flat namespace with prefixes |
| Protocol | File system semantics, locking, ACLs | Object semantics |
| Best for | Lift-and-shift file shares, home drives, shared config | Unstructured objects, backups, media, data lake |
| Mount | Drive letter / mount point | Not mounted (except NFS/blobfuse) |
| Identity | AD DS / Entra DS / Entra Kerberos | Entra ID / SAS / key |

## 2. Protocols and tiers

| Protocol | Requires | Notes |
|---|---|---|
| **SMB 3.1.1** | Standard or premium file shares | Windows, Linux, macOS; port **445** |
| **NFS 4.1** | **Premium** file shares | Linux; no Windows; VNet-restricted |
| **REST** | Any | SDK/API access |
| **SMB over QUIC** | Premium + Windows Server 2022/11 | SMB over 443, useful when 445 is blocked |

**SMB Multichannel** lets a supported SMB 3.1.1 client open multiple TCP connections to a share for higher throughput. In Azure Files it is supported on **SSD (premium) file shares only**, with supported Windows clients; it does not make port 445 traverse the internet (dump Q003).

| Tier | Media | Billing | Use |
|---|---|---|---|
| **Premium** | SSD | Provisioned capacity + IOPS | Databases, VDI, latency-sensitive |
| **Transaction optimized** | HDD | Pay-as-you-go | Legacy; high transaction, low capacity |
| **Hot** | HDD | Pay-as-you-go | General-purpose shares |
| **Cool** | HDD | Pay-as-you-go | Archive/backup shares |

> [!warning] Port 445
> Many ISPs and corporate networks block outbound SMB (445). Azure Files will then fail to mount from outside Azure. Options: VPN/ExpressRoute, Azure File Sync (agent uses 443), SMB over QUIC, or a point-to-site tunnel.

## 3. Create and mount a share

```bash
# Premium file share requires a FileStorage account
az storage account create \
  --name stshopfiles001 \
  --resource-group rg-shop-prod \
  --location westeurope \
  --sku Premium_LRS \
  --kind FileStorage

az storage share-rm create \
  --storage-account stshopfiles001 \
  --resource-group rg-shop-prod \
  --name team-share \
  --quota 100
```

Windows (key-based, for a quick test only):

```powershell
$key = (az storage account keys list -n stshopfiles001 -g rg-shop-prod --query "[0].value" -o tsv)
net use Z: \\stshopfiles001.file.core.windows.net\team-share /u:AZURE\stshopfiles001 $key
```

Linux:

```bash
sudo mkdir -p /mnt/team-share
sudo mount -t cifs //stshopfiles001.file.core.windows.net/team-share /mnt/team-share \
  -o vers=3.1.1,username=stshopfiles001,password=<key>,dir_mode=0777,file_mode=0777,serverino
```

Production: use **identity-based access** (AD DS / Entra DS / Entra Kerberos), not the account key.

The UNC path is `\\<storage-account>.file.core.windows.net\<share>` (or the private-link FQDN when using private endpoints). The storage account name and share name are separate path segments; a common dump trap is putting the share name into the account hostname (Q280).

## 4. Snapshots, soft delete and backup

| Feature | What it protects |
|---|---|
| **Share snapshot** | Read-only point-in-time copy of the whole share |
| **Soft delete** | Recover deleted shares/files within retention |
| **Azure Backup for Azure Files** | Policy-driven backup to a Recovery Services vault |
| **File Sync** | On-prem copy + cloud tiering (not a backup by itself) |

```bash
az storage share snapshot \
  --account-name stshopfiles001 \
  --name team-share
```

Snapshots are accessible via `?snapshot=<timestamp>` and are commonly used for "previous versions" on Windows.

### Restore walkthrough

1. Identify whether the loss is a **deleted share**, **deleted file** or **overwritten file**.
2. For a deleted share/file within retention, use **soft delete** to restore it.
3. For an older point in time, list share snapshots and mount the chosen snapshot read-only, or use **Azure Backup for Azure Files** to select a recovery point and restore to the original or an alternate share.
4. Validate content and permissions, then document the recovery point and cause.

Soft delete protects against deletion; snapshots protect point-in-time content; Azure Backup adds policy-driven retention and central recovery. File Sync is not a substitute for any of them.

## 5. Azure File Sync

Azure File Sync turns a Windows Server into a **cache** of an Azure file share.

### Components

| Component | Role |
|---|---|
| **Storage Sync Service** | Top-level Azure resource; the management boundary |
| **Sync group** | Defines the replication topology (one cloud endpoint + one or more server endpoints) |
| **Registered server** | Windows Server running the File Sync agent, registered to the service |
| **Cloud endpoint** | The Azure file share in the sync group |
| **Server endpoint** | A folder on a registered server that syncs with the cloud endpoint |
| **File Sync agent** | Installed on each Windows Server; handles sync and tiering |

```mermaid
flowchart LR
  S1["Windows Server<br/>C:/Shares/Team"] -->|server endpoint| SG["Sync group"]
  S2["Branch server<br/>D:/Team"] -->|server endpoint| SG
  SG -->|cloud endpoint| AF["Azure file share<br/>team-share"]
  S1 -.->|cloud tiering| AF
```

### What it gives you

- **Multi-site sync** — several servers share one cloud namespace.
- **Cloud tiering** — frequently used files stay local; cold files are dehydrated to Azure, leaving a reparse point.
- **Fast disaster recovery** — restore a server by re-registering and downloading.
- **Central backup** — Azure Backup can protect the cloud endpoint.

### Prerequisites

- Windows Server 2012 R2 or later (2019/2022 recommended).
- **NTFS** volume (ReFS not supported); server endpoint cannot be the **system volume**.
- Outbound **TCP 443** to the Azure File Sync service; **TCP 445** for direct Azure Files access where used.
- Azure File Sync agent installed; server registered with an account that has the required permissions.
- Enough local free space for the tiering cache (minimum recommended ~20% or a fixed size).
- The server should not be a domain controller (supported but not recommended).

### Deployment outline

1. Create a **Storage Sync Service** in the region closest to the servers.
2. Create an **Azure file share** (cloud endpoint target).
3. Create a **sync group**.
4. Install the agent on each Windows Server and register it.
5. Add a **server endpoint** (local path) to the sync group.
6. Enable **cloud tiering** and set the cache size/date policy.
7. Validate sync and monitor **Server Endpoint Health**.

```bash
# Create the service and sync group
az storagesync create \
  --name ss-shop-prod \
  --resource-group rg-shop-prod \
  --location westeurope

az storagesync sync-group create \
  --name sg-team \
  --resource-group rg-shop-prod \
  --storage-sync-service ss-shop-prod
```

Agent installation is interactive/GUI or scripted with `ServerInstall.exe`; registration uses a key from the portal.

### Cloud tiering behaviour

- Files not accessed within the policy window are **dehydrated**: the data moves to Azure, the local file becomes a sparse file/reparse point.
- Accessing a dehydrated file **recalls** it (latency depends on bandwidth).
- Free-space policies can force tiering when the volume fills.
- **Always keep** a margin: if the cache is too small, recall storms hurt performance.

### Conflict resolution

If the same file changes in two places, File Sync picks a winner based on **last write time** and renames the loser with a `-<server>` suffix. It does not merge content.

## 6. Data transfer tools

| Tool | Best for | Protocol | Auth |
|---|---|---|---|
| **AzCopy** | Scripted, high-throughput copy | HTTPS | Entra ID, SAS |
| **Storage Explorer** | GUI browsing, ad-hoc upload/download | HTTPS | Entra ID, SAS, key |
| **Azure Import/Export** | Offline, ship disks | Physical | SAS + shipping |
| **Azure Data Box** | Very large offline transfers (TB–PB) | Physical appliance | Portal |
| **Azure File Sync** | Ongoing hybrid sync | HTTPS | Agent |
| **rsync / robocopy** | Local/VM copies | SMB/NFS | OS |

### AzCopy

```bash
# Authenticate with Entra ID (no key)
azcopy login

# Copy a local folder to a container
azcopy copy "C:\data" "https://stshopprod001.blob.core.windows.net/import?<SAS>" --recursive

# Copy between accounts
azcopy copy \
  "https://source.blob.core.windows.net/container?<SAS>" \
  "https://dest.blob.core.windows.net/container?<SAS>" \
  --recursive

# Sync (only changed files; deletes with --delete-destination)
azcopy sync "C:\data" "https://stshopprod001.blob.core.windows.net/import?<SAS>" --recursive

# Azure Files with SMB permissions
azcopy copy "D:\share" "https://stshopfiles001.file.core.windows.net/team-share?<SAS>" \
  --recursive --preserve-smb-permissions=true
```

Useful flags: `--recursive`, `--overwrite`, `--blob-type BlockBlob`, `--block-size-mb`, `--cap-mbps`, `--log-level`, `--dry-run`.

### Azure Storage Explorer

Free cross-platform GUI. Connect with Entra ID, SAS, connection string or emulator. Good for:

- Browsing containers/shares and editing metadata.
- Uploading/downloading small batches.
- Generating SAS.
- Managing snapshots and access policies.
- Azurite emulator for local development.

### Azure Import/Export and WAImportExport

For datasets too large or too slow to upload:

1. Create an **Import/Export job** in the portal (import or export).
2. Prepare disks with **WAImportExport** (BitLocker encryption, journal file, dataset CSV).
3. Ship disks to the Azure datacentre.
4. Azure copies data to/from the storage account.
5. Disks are returned (or securely erased for export).

`WAImportExport` versions:

- **V1** — classic blob import/export.
- **V2** — Azure Files scenarios and newer drive preparation.

The tool validates drives, encrypts with BitLocker, and writes a journal that Azure uses to map files to blobs.

> [!tip] Expert corner — choose the right transfer method
> < 1 TB and decent bandwidth → **AzCopy**. Ongoing hybrid file server → **File Sync**. 10 TB+ with limited bandwidth → **Data Box**. Regulatory chain-of-custody → **Import/Export/Data Box** with encryption. Never use the portal for large datasets.

## Exam traps

| Trap | Reality |
|---|---|
| "Azure Files is just SMB." | It also supports NFS 4.1 (premium) and REST. |
| "NFS works on standard file shares." | NFS requires **premium** FileStorage and a VNet. |
| "File Sync is a backup." | It is replication/caching; use Azure Backup for versioned recovery. |
| "Cloud tiering deletes local files." | It dehydrates them; the namespace remains and files recall on access. |
| "Any Windows volume can be a server endpoint." | NTFS only; not the system volume; ReFS unsupported. |
| "AzCopy needs an account key." | It supports Entra ID (`azcopy login`) and SAS. |
| "Import/Export is for ongoing sync." | It is a one-time offline transfer. |
| "Port 445 is always open." | Many networks block it; plan VPN/ExpressRoute/SMB over QUIC. |

## Exercises

### Exercise 1 — Branch office file server
A company has 12 branch offices with 2 TB file shares each and limited WAN. They want central backup and a single namespace. Design it.

> [!success]- Solution
> Deploy **Azure File Sync** on each branch server, one **Storage Sync Service**, one **sync group** per share, one **cloud endpoint** (Azure file share) and one **server endpoint** per branch. Enable **cloud tiering** with a cache sized for working sets (e.g. 20–30% of data). Back up the cloud endpoint with **Azure Backup for Azure Files**. Keep 443 open; avoid direct SMB 445 dependence. Monitor server endpoint health and recall latency.

### Exercise 2 — Bulk migration
A media company has 80 TB of video on-prem and a 100 Mbps link. They need it in Blob Storage within two weeks. What do you use?

> [!success]- Solution
> **Azure Data Box** (or multiple Data Box devices) for the bulk copy; 80 TB over 100 Mbps would take ~74 days, so the network is not viable. Encrypt at rest, use a SAS for the destination, validate with AzCopy after ingest, then switch to incremental AzCopy/rsync for changes. For a smaller dataset, Azure Import/Export with self-owned disks is an alternative.

### Exercise 3 — Mount failure
A Linux VM in Azure cannot mount an Azure file share over SMB. The share exists and the key is correct. What do you check?

> [!success]- Solution
> Check outbound **TCP 445** from the VM/subnet (NSG, firewall, ISP), SMB version (`vers=3.1.1`), the storage account firewall (is the VM's subnet allowed?), whether the account requires secure transfer, and DNS resolution. If the VM is in a different VNet, add a service endpoint/private endpoint or peer the VNets. For NFS, confirm the share is premium and the VNet is allowed.

### Exercise 4 — AzCopy auth
A script must copy blobs nightly without storing an account key. How do you authenticate?

> [!success]- Solution
> Use a **managed identity** for the automation (runbook/VM/container) with `Storage Blob Data Contributor` on the account, and run `azcopy login --identity` (or `azcopy login --identity --identity-resource-id <id>` for user-assigned). Alternatively, use a short-lived **user delegation SAS** generated by the script. Never embed the account key.

## References

- [Azure Files overview](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction)
- [Azure Files planning](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-planning)
- [Identity-based access](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable)
- [Azure File Sync](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-introduction)
- [Cloud tiering](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview)
- [AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [Storage Explorer](https://learn.microsoft.com/en-us/azure/vs-azure-tools-storage-manage-with-storage-explorer)
- [Azure Import/Export](https://learn.microsoft.com/en-us/azure/import-export/storage-import-export-service)
- [Data Box](https://learn.microsoft.com/en-us/azure/databox/data-box-overview)
- [SMB performance](https://learn.microsoft.com/en-us/azure/storage/files/smb-performance)
- [Azure Files backup](https://learn.microsoft.com/en-us/azure/backup/backup-afs)
- [Azure Files soft delete](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-soft-delete-overview)
