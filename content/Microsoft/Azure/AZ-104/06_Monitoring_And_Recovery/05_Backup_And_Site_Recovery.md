---
tags: [azure, az-104, recovery, backup, site-recovery, dr]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 38.01–38.05, 39.01, 39.06–39.09
  - https://learn.microsoft.com/en-us/azure/backup/backup-overview
  - https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview
  - https://learn.microsoft.com/en-us/azure/backup/backup-azure-security-feature
---

# 05 — Azure Backup and Site Recovery

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 6 — Monitoring and recovery|Monitoring & recovery]]

**In one sentence:** Azure Backup gives you **point-in-time copies** with long retention; Azure Site Recovery gives you **replication and orchestrated failover** to a second region with a low RTO.

## 1. Backup vs HA vs DR

| | High availability | Backup | Disaster recovery |
|---|---|---|---|
| Goal | Avoid downtime | Recover data | Recover service |
| Mechanism | Redundancy (zones, LB) | Snapshots/copies | Replication + failover |
| RTO | Seconds/minutes | Hours | Minutes/hours |
| RPO | ~0 | Backup frequency | Minutes |
| Example | Zone-redundant VMSS | Recovery Services vault | Azure Site Recovery |

You need all three for a production workload. HA does not protect against deletion or ransomware; backup does not keep the service running; DR does not give you 7-year retention.

## 2. Vaults

| Vault | Protects |
|---|---|
| **Recovery Services vault** | Azure VMs, SQL/SAP HANA in VMs, Azure Files, on-prem servers (MARS/MABS), Azure Backup Server |
| **Backup vault** | Azure Blobs, managed disks, PostgreSQL, AKS and other newer workloads — **not Azure VMs or Azure Files** |

> [!warning] Vault choice is workload-specific
> A Backup vault is not a newer name for a Recovery Services vault. **Azure VM backup and Azure Files backup use a Recovery Services vault.** Blob and managed-disk backup use a Backup vault. Dump Q038/Q138/Q354/Q542 repeatedly test this split.

A Backup vault uses its **system-assigned or user-assigned managed identity** to access source resources. The person creating/updating a backup instance needs **Reader** (or equivalent) on the source resource, separately from permissions granted to the vault identity. Assign the vault identity only the workload-specific roles it needs, and use Backup vault RBAC to separate backup administration from restore operations.

Vault properties:

- **Storage redundancy**: LRS, GRS, ZRS (depending on vault/workload).
- **Soft delete**: 14 days by default, extendable; protects against accidental/malicious deletion.
- **Immutable vault**: locks the vault configuration so backups cannot be deleted before retention (ransomware protection).
- **Encryption**: Microsoft-managed or customer-managed keys; MARS uses a passphrase.
- **Cross-region restore**: requires GRS.
- **Diagnostic settings**: send backup reports/jobs to Log Analytics.
- **Backup reports**: the `AzureBackupReports` diagnostic log can archive to a storage account in the **same region** as the vault, while the Log Analytics workspace destination can be in another region (dump Q210).

A recovery point that matches daily, weekly, monthly and yearly retention is kept until the **longest applicable retention** expires. For example, a Sunday that is also day 1 of March can qualify for weekly, monthly and yearly rules; the yearly rule wins (dump Q066/Q284).

```bash
az backup vault create \
  --resource-group rg-shop-prod \
  --name rsv-shop-prod \
  --location westeurope

az backup vault backup-properties set \
  --resource-group rg-shop-prod \
  --name rsv-shop-prod \
  --soft-delete-feature-state Enable
```

## 3. Backup policy

A policy defines:

| Setting | Example |
|---|---|
| **Schedule** | Daily 02:00, weekly, hourly (enhanced) |
| **Retention** | Daily 30 days, weekly 12 weeks, monthly 12 months, yearly 7 years |
| **Instant restore** | Keep 2–5 days of snapshots for fast restore |
| **Consistency** | App-consistent vs crash-consistent |
| **Backup window** | When the job may run |

### Standard versus Enhanced VM policy

Azure VM backup in a Recovery Services vault has two policy subtypes:

| Policy | Use |
|---|---|
| **Standard** | Existing/general VM workloads; daily/weekly schedule with instant-restore snapshots |
| **Enhanced** | Trusted Launch VMs, Premium SSD v2/Ultra Disk support, multiple backups per day (as often as every 4 hours), and snapshot retention up to 30 days depending on frequency |

Trusted Launch VMs require the **Enhanced** policy for portal-based protection. Enhanced-to-Standard downgrade is not allowed; Standard-to-Enhanced migration is supported through the documented migration path. Instant-restore retention cannot exceed vault retention. The last backup of the day is transferred to the vault in an Enhanced policy (dump Q069).

```bash
az backup policy create \
  --resource-group rg-shop-prod \
  --vault-name rsv-shop-prod \
  --name policy-vm-daily \
  --policy '{
    "schedulePolicy": {"schedulePolicyType": "SimpleSchedulePolicy", "scheduleRunFrequency": "Daily", "scheduleRunTimes": ["2026-10-21T02:00:00Z"]},
    "retentionPolicy": {"retentionPolicyType": "LongTermRetentionPolicy", "dailySchedule": {"retentionTimes": ["2026-10-21T02:00:00Z"], "retentionDuration": {"count": 30, "durationType": "Days"}}}
  }'
```

Enable protection for a VM:

```bash
az backup protection enable-for-vm \
  --resource-group rg-shop-prod \
  --vault-name rsv-shop-prod \
  --vm vm-app \
  --policy-name policy-vm-daily
```

## 4. Workloads and agents

| Workload | Agent / method |
|---|---|
| **Azure VM** | VM extension; snapshot + vault |
| **SQL Server in VM** | VM extension + SQL backup |
| **SAP HANA in VM** | Backint/extension |
| **Azure Files** | Snapshot-based backup |
| **Azure Blobs** | Backup vault (operational/archive) |
| **On-prem Windows files/folders** | **MARS agent** |
| **On-prem Hyper-V/VMware/SQL/SharePoint** | **MABS / DPM** |

### MARS agent

- Installs on Windows Server/client.
- Backs up **files, folders and system state**.
- Up to **3 backups per day**.
- Data encrypted with a passphrase before upload.
- Managed per machine; no central console.
- No Linux support (use MABS for Linux workloads).

### MABS / DPM

- **Azure Backup Server (MABS)** is built on **System Center DPM**.
- Central server protects on-prem Hyper-V/VMware VMs, SQL, SharePoint, Exchange, and Linux.
- More scalable than MARS; licensed.
- Can also protect Azure VMs (but native VM backup is simpler).

| | MARS | MABS |
|---|---|---|
| Scope | One Windows machine | Many machines/workloads |
| Management | Per machine | Central |
| Linux | No | Yes |
| Cost | Free agent | Licensed |
| Best for | Small file servers | Enterprise on-prem estate |

## 5. Restore

| Option | Use |
|---|---|
| **Full VM restore** | Recreate the VM (new or existing) |
| **Disks restore** | Restore disks and attach to a VM |
| **File-level restore** | Mount the recovery point and copy files |
| **Alternate location** | Restore to another RG/region |
| **Cross-region restore** | Restore to a paired region (GRS vault) |
| **Replace existing** | Overwrite the current VM |

**File-level restore** mounts the selected recovery point as an iSCSI volume on a compatible computer using the downloaded script. It can target a different machine, including on-prem, provided OS compatibility and outbound connectivity (443/3260) are satisfied. **Full VM restore** replaces the existing VM or creates a new Azure VM; it does not restore over an arbitrary different VM. For ransomware, prefer a **new VM** from a pre-infection recovery point and preserve the infected machine for investigation (dump Q216/Q371/Q372).

> [!warning] Stop protection before deleting protected resources
> Azure blocks deletion of a protected resource or a vault that still contains backup data. Stop backup and explicitly decide whether to delete the retained recovery points before deleting the resource group (dump Q287/Q374).

```bash
az backup restore restore-disks \
  --resource-group rg-shop-prod \
  --vault-name rsv-shop-prod \
  --container-name iaasvmcontainerv2;rg-shop-prod;vm-app \
  --item-name vm-app \
  --rp-name <recovery-point> \
  --storage-account strestore001
```

> [!tip] Expert corner — test restores
> A backup you have never restored is a hope, not a backup. Schedule quarterly restore tests (file-level and full VM) and record RTO/RPO. Use **Backup Center** to see job health, protected items and compliance.

## 6. Soft delete, immutable vault and security

- **Soft delete** keeps deleted backup data for 14 days (extendable), even if someone deletes the vault item.
- **Immutable vault** prevents disabling soft delete or deleting recovery points before retention.
- **Multi-user authorization (MUA)** adds an approval step for destructive operations (where supported).
- **Encryption**: CMK for the vault; MARS passphrase escrow.
- **RBAC**: separate Backup Contributor (manage) from Backup Operator (run jobs/restore).
- **Defender for Cloud**: alerts on suspicious backup activity.

## 7. Azure Site Recovery (ASR)

ASR replicates VMs to a secondary region (or on-prem to Azure) and orchestrates failover.

| Concept | Meaning |
|---|---|
| **Source** | Primary region/VM |
| **Target** | Secondary region, resource group, VNet |
| **Replication policy** | RPO, snapshot frequency, retention |
| **Cache storage account** | Staging account in the target region |
| **Recovery plan** | Ordered groups of VMs/scripts for failover |
| **Test failover** | Isolated drill; no impact on production |
| **Failover** | Actual switch to the target |
| **Reprotect** | Reverse replication after failover |

```mermaid
flowchart LR
  P["Primary region<br/>VM + disk"] -->|continuous replication| C["Cache storage account"]
  C --> T["Target region<br/>replica disks"]
  T --> F["Failover<br/>VM in target VNet"]
  F --> R["Reprotect<br/>replicate back"]
```

### Supported scenarios

- Azure VM → Azure region.
- VMware/physical → Azure.
- Hyper-V → Azure.
- Azure → Azure (zone-to-zone is not ASR; use zone-redundant designs).

### Recovery plan

- Groups VMs in order (e.g. AD → app → web).
- Adds manual actions, scripts, Azure Automation runbooks.
- Supports **test failover** into an isolated VNet.
- Test failover first tries a target subnet with the **same name and IP address** as the source. If no same-name subnet exists, it uses the **first subnet alphabetically**; if the IP is occupied, it assigns another available IP.
- Can be used for planned migrations (planned failover).

```bash
# ASR CLI is available via the site-recovery extension
az extension add --name site-recovery
az site-recovery vault create \
  --resource-group rg-shop-prod \
  --name asr-shop-prod \
  --location westeurope
```

### Azure-to-Azure failover lifecycle

1. **Enable replication:** create a Recovery Services vault outside the source region, select source VMs, target region/RG/VNet, cache storage, replication policy and target sizing. The Mobility service extension is installed and disk writes flow through the source-region cache to the target.
2. **Monitor:** check replication health, recovery points and RPO before declaring the DR design ready.
3. **Test failover:** run into an isolated VNet, validate boot/application/dependencies, then clean up. Replication continues.
4. **Planned failover:** use when the source is healthy and you need an orderly cutover with no data loss. Azure shuts down the source VMs and synchronises the latest data before failing over.
5. **Unplanned failover:** use during an outage; choose a recovery point (latest processed, latest app-consistent, etc.) and accept the resulting RPO.
6. **Validate and commit:** after the target VMs are healthy, commit the failover so the target becomes the protected source state. An uncommitted failover is not a completed DR transition.
7. **Reprotect and fail back:** enable reverse replication from the target region, then perform a planned failover when returning. Record actual RTO/RPO after every drill.

The current dump has only one direct ASR item (Q577, test-failover subnet selection), so the official objective is broader than the question bank. Do not equate "know test failover" with "know ASR".


### RPO and RTO

- ASR replication is continuous; **RPO** depends on the policy (often ~15 minutes or better).
- **RTO** depends on boot time, DNS, recovery plan and dependency order.
- Test failover is essential; untested DR usually fails.

## 8. Backup vs ASR

| | Azure Backup | Azure Site Recovery |
|---|---|---|
| Purpose | Data recovery, retention | Service continuity/failover |
| RPO | Backup frequency (hours) | Minutes |
| RTO | Hours | Minutes |
| Retention | Up to years | Replication retention (limited) |
| Protects against | Deletion, corruption, ransomware | Region outage |
| Cost | Storage + jobs | Replication storage + compute at failover |

Use **both**: ASR for regional outage, Backup for accidental deletion/ransomware/long-term retention.

## Exam traps

| Trap | Reality |
|---|---|
| "Backup protects against a region outage with zero RTO." | No; ASR is the DR tool. |
| "Soft delete is off by default." | It is on by default (14 days). |
| "Cross-region restore works with LRS." | Requires GRS. |
| "MARS backs up Linux." | No; MABS handles Linux. |
| "MARS can run every hour." | Up to 3 backups/day. |
| "ASR test failover affects production." | It runs in an isolated network; no impact. |
| "Failover is the last step." | You must **reprotect** to restore protection. |
| "Backup vault and Recovery Services vault are interchangeable." | Different workloads/features; VMs and Azure Files use Recovery Services vaults. |
| "Every VM can use the Standard backup policy." | Trusted Launch and newer disk types require the Enhanced policy. |
| "File restore and full VM restore have the same target rules." | File restore mounts to a compatible computer; full VM restore replaces or creates an Azure VM. |

## Exercises

### Exercise 1 — Backup design
A finance app runs on 20 VMs and a SQL Server. Requirements: daily backups, 7-year retention, restore to a secondary region, protection against ransomware. Design it.

> [!success]- Solution
> **Recovery Services vault** with **GRS** storage, **immutable vault** + soft delete extended, a daily policy with yearly retention (7 years), and **enhanced policy** for SQL (frequent log backups). Enable **Azure Backup for SQL in VM**, **cross-region restore**, and **Backup Center** reports/alerts. Separate Backup Operator from Contributor. Test file-level and full restores quarterly. Add **ASR** if the RTO must be minutes.

### Exercise 2 — On-prem file server
A branch office Windows Server needs file/folder backups to Azure, 3 times a day. Which agent and what do you configure?

> [!success]- Solution
> **MARS agent** on the server, registered to a Recovery Services vault. Configure a policy with 3 backups/day, retention, and a passphrase (stored securely). Open outbound 443 to Azure Backup. Monitor jobs in the portal. If they later need Linux/SQL/SharePoint, move to **MABS**.

### Exercise 3 — DR drill
How do you prove ASR works without impacting users?

> [!success]- Solution
> Run a **test failover** of the recovery plan into an **isolated VNet** (no production traffic), validate boot, app health and dependencies, then clean up the test VMs. Record actual RTO/RPO. Do this quarterly and after major changes. A test failover does not stop replication or affect the primary.

### Exercise 4 — Ransomware
An attacker deletes backups after encrypting VMs. What controls prevent this?

> [!success]- Solution
> **Immutable vault** (cannot delete recovery points before retention), **soft delete** extended, **MUA** for destructive operations, **Backup Operator** least privilege, **resource locks** on the vault, **Defender for Cloud** alerts, and offline/immutable copies (archive tier or separate subscription). Test that the attacker's account cannot disable soft delete.

## References

- [Azure Backup overview](https://learn.microsoft.com/en-us/azure/backup/backup-overview)
- [Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-recovery-services-vault-overview)
- [Backup vault](https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview)
- [MARS agent](https://learn.microsoft.com/en-us/azure/backup/backup-azure-manage-mars)
- [MABS](https://learn.microsoft.com/en-us/azure/backup/backup-azure-microsoft-azure-backup)
- [Soft delete](https://learn.microsoft.com/en-us/azure/backup/backup-azure-security-feature-cloud)
- [Immutable vault](https://learn.microsoft.com/en-us/azure/backup/backup-immutable-vault)
- [Site Recovery overview](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview)
- [Enhanced VM backup policy](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-enhanced-policy)
- [Backup reports](https://learn.microsoft.com/en-us/azure/backup/configure-reports)
- [File recovery](https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm)
- [Recovery plans](https://learn.microsoft.com/en-us/azure/site-recovery/recovery-plan-overview)
- [ASR Azure-to-Azure](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-enable-replication)
