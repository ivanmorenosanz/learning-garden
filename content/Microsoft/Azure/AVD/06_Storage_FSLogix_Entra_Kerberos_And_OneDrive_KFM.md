---
tags: [azure, avd, fslogix, azure-files, entra-kerberos, onedrive, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/store-fslogix-profile
  - https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-azure-active-directory-enable
  - https://learn.microsoft.com/en-us/fslogix/how-to-configure-profile-container-azure-files-entra-id
  - https://learn.microsoft.com/en-us/sharepoint/use-group-policy
---

# 06 — Storage: FSLogix, Azure Files, Entra Kerberos & OneDrive KFM

> Up: [[AVD|Azure Virtual Desktop index]] · Prev: [[05_Scaling_Plans_Session_Host_Lifecycle_And_Teams_VDI|05 — Scaling plans, host lifecycle & Teams VDI]] · Next: [[07_Confidential_VMs_Key_Vault_HSM_And_Disk_Encryption_Sets|07 — Confidential VMs, Key Vault HSM & Disk Encryption Sets]]

In [[05_Scaling_Plans_Session_Host_Lifecycle_And_Teams_VDI|Chapter 05]] you learned why pooled session hosts are treated as disposable cattle: they can be drained, deleted, and recreated cleanly from a golden image. That raises an obvious question: **where do the user's Windows profile, Outlook OST, Edge favorites, and documents live if the VM itself disappears every week?**

In cloud-native AVD, storage is split into **three clean layers**, authenticated without on-premises domain controllers via **Microsoft Entra Kerberos**, and sized using **Azure Files Provisioned v2** or **Azure NetApp Files**.

---

## 6.1 Three storage layers (never mix OS, Profile, and User Data)

```mermaid
flowchart TB
    OS["1. OS & Apps Disk<br/>(Azure Managed Disk on VM)<br/>Ephemeral / Disposable"] --> VM["AVD Session Host<br/>(Multi-Session Win 11)"]
    PROF["2. User Profile Container<br/>(FSLogix Profile_*.vhdx on Azure Files)<br/>AppData, Registry, Edge, Teams"] <-->|"SMB 3.1.1 Mount<br/>at Sign-In"| VM
    DATA["3. Persistent User Data<br/>M365 Users: OneDrive KFM (Files On-Demand)<br/>Non-M365 Users: Dedicated SMB User-Data Share"] <-->|"HTTPS Sync or<br/>SMB Redirection"| VM
```

Why enterprises refuse to store Desktop/Documents inside the FSLogix profile VHDX:

1. **VHDX bloat & IOPS spikes:** FSLogix mounts a `.vhdx` file over SMB. Storing gigabytes of user downloads or PDFs inside the VHDX bloats file-share capacity, slows logon/logoff compaction, and burns Azure Files IOPS unnecessarily.
2. **Licensing split:** Licensed M365 employees already have 1+ TB of personal SharePoint/OneDrive storage with version history and Teams integration — using **OneDrive Known Folder Move (KFM)** with **Files On-Demand** keeps files off the VHDX completely!
3. **Contractors / External non-M365 accounts:** Accounts without an M365/OneDrive license cannot use KFM, so architects pair their FSLogix profile share with a **separate dedicated SMB user-data share** (or folder redirection policy).

> [!important] Full FSLogix architecture & container mechanics
> The foundational driver mechanics (`frxsvc.exe`, `frxdrv.sys`, `Redirections.xml`, VHDX concurrency modes, and troubleshooting locked profiles) live in [[Microsoft/FsLogix/FsLogix|FSLogix Track (Notes 01–04)]]. This chapter focuses specifically on hosting those containers in **Azure AVD** and **Entra-joined** networks.

---

## 6.2 Azure Files Provisioned v2 vs. Azure NetApp Files (ANF)

FSLogix is extremely sensitive to **random 4K–64K SMB IOPS** during Windows morning login storms (`08:30–09:15`). Choosing the right Azure file storage tier determines whether login takes **12 seconds** or **3 minutes**:

| Storage Option | Provisioning Model | Performance & Resilience | Best Fit |
|---|---|---|---|
| **Azure Files Provisioned v2 (SSD)** | **Decoupled provisioning:** pick GiB capacity, target IOPS, and MiB/s throughput **independently**! | Sub-2ms latency, **SMB 3.1.1 Multichannel**, supports **ZRS** (Zone-Redundant across 3 AZs), CMK + Infrastructure Double Encryption | **Modern default for medium-large AVD** — you no longer have to overbuy 10 TiB of expensive SSD just to get IOPS! |
| **Azure Files Provisioned v2 (HDD)** | Same independent GiB / IOPS / throughput knobs on spinning media | Higher latency than SSD, cheaper `/GiB` | Cold archives or non-M365 file shares (**avoid HDD for concurrent FSLogix VHDX profiles**) |
| **Azure Files Legacy Premium (v1)** | Coupled to capacity (`base IOPS + IOPS/GiB`) | Fast, SMB Multichannel, LRS/ZRS | Older deployments being superseded by Provisioned v2 |
| **Azure NetApp Files (ANF)** | Dedicated NVMe Capacity Pools (`Flexible`, `Standard`, `Premium`, `Ultra`), min 1–4 TiB pools | Lowest SMB latency (<1 ms), instant snapshots, SMB Continuous Availability (`CA`) | **Huge AVD estates (1,000+ hosts)** requiring extreme throughput or cross-region replication |

> [!tip] Why Provisioned v2 solved the classic Azure Files sizing trap
> On legacy Provisioned v1 SSD, a team needing 8,000 IOPS for 250 small 4 GB profiles (1 TB of actual user data) had to buy ~6–7 TB of storage just to unlock enough IOPS! On **Provisioned v2**, you provision `1,500 GiB` + `8,000 IOPS` independently and pay accurately for each dimension.

---

## 6.3 Microsoft Entra Kerberos: FSLogix without Domain Controllers

Historically, mounting an SMB file share required on-premises Active Directory Kerberos tickets issued by a Domain Controller. If you deployed pure **Entra-joined** AVD hosts with zero DCs in the VNet, how could FSLogix authenticate to Azure Files?

**Microsoft Entra Kerberos** gives Microsoft Entra ID a native cloud Kerberos KDC for Azure Storage:

1. **Enable Cloud Kerberos on Storage Account:** Azure registers a dedicated **Entra ID Enterprise Application / Service Principal** representing your storage account (for example `[Storage Account] <name>.file.core.windows.net`).
2. **Client Policy (`CloudKerberosTicketRetrievalEnabled = 1`):** Configured via Intune/CSP (`HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters`) on every Entra-joined VM so Windows asks Entra ID for a **Cloud Kerberos TGT** when signing in.
3. **RBAC + NTFS Permissions:**
   - **Azure RBAC (Share-level gate):** Assign **`Storage File Data SMB Share Contributor`** (or `Elevated Contributor` for initial NTFS ACL setup) on the storage account/share to the user security group.
   - **Windows NTFS ACLs (Folder-level isolation):** Ensure `CREATOR OWNER` gets Full Control on Subfolders & Files only, while `Users` / group gets *Read/Execute/Create Folder* at root (`This folder only`), so User B can never open User A's `.vhdx`!
4. **Encrypt In-Transit & Lock Perimeter:** Enforce **SMB 3.1.1 with `AES-256-GCM`** channel encryption (`smb` settings on storage account), **`AES-256` Kerberos** (`SHA256`), disable public network access, and attach a **Private Endpoint (`privatelink.file.core.windows.net`)**.

> [!warning] Two critical Entra Kerberos traps!
> 1. **Conditional Access MFA Exclusion Loop:** If your Conditional Access policy enforces MFA on *"All cloud apps"*, requesting a Cloud Kerberos ticket for Azure Storage triggers a silent non-interactive failure or unexpected MFA challenge during non-interactive SMB mounts! Microsoft recommends excluding the **Azure Storage / `[Storage Account] ...` Enterprise App** (or configuring Cloud Kerberos exemption per Microsoft Docs) so SMB mounts succeed cleanly after initial Windows sign-in MFA.
> 2. **B2B Guest / Contractor identity nuance:** Native Entra Kerberos works for cloud-only Entra ID users and synced hybrid users. For **external B2B guests** or accounts lacking standard Kerberos propagation, architects must test carefully or fall back to **Azure Storage RBAC / identity mapping** — always validate guest SMB access in a pilot pool before Rollout!

### Required FSLogix registry keys on Entra-joined hosts
Alongside standard FSLogix keys (`Enabled = 1`, `VHDLocations`, `DeleteLocalProfileWhenVHDShouldApply = 1`, `FlipFlopProfileDirectoryName = 1`), Microsoft explicitly documents two keys for **Entra-joined** hosts:

- **`RoamIdentity = 0`** *(in `HKLM\SOFTWARE\FSLogix\Profiles`)* — prevents FSLogix from attempting to roam legacy DPAPI / AD identity blobs across VMs in a way that conflicts with Entra Primary Refresh Token (PRT) state.
- **`LoadCredKeyFromProfile = 1`** — ensures the user's cloud credential keys load cleanly with the mounted profile container.

---

## 6.4 OneDrive KFM & Files On-Demand in Non-Persistent VDI

On pooled multi-session VMs with M365 licenses, configure OneDrive via machine-wide deployment (`OneDriveSetup.exe /allusers`) and Intune/GPO settings:

- **`FilesOnDemandEnabled = 1`:** Shows users all their SharePoint/OneDrive files in File Explorer while keeping only actively opened files downloaded on disk — protecting FSLogix VHDX size.
- **`KFMSilentOptIn = <TenantID>`:** Silently redirects `Desktop`, `Documents`, and `Pictures` into OneDrive without user clicks.
- **`User` vs `Device` policy scope (`HKLM` vs `HKCU`):** On shared multi-session pools serving *both* employees (with M365) and contractors (without M365), deploying machine-wide **`HKLM`** OneDrive KFM policies breaks/errors for unlicensed contractors! In mixed/dual environments, isolate populations into separate Host Pools (machine `HKLM` for employee pool, `HKCU` user-targeted folder redirection for contractor pool) so neither policy breaks the other.

---

## Key takeaways

- Keep **OS disk** (ephemeral), **FSLogix Profile VHDX** (Azure Files Provisioned v2 SSD ZRS), and **User Data** (**OneDrive KFM** with Files On-Demand or a separate SMB share) cleanly separated.
- **Azure Files Provisioned v2 SSD** decouples capacity (GiB) from IOPS and throughput, solving the old over-provisioning cost trap while supporting ZRS, Private Endpoints, and SMB 3.1.1 `AES-256-GCM`.
- **Entra Kerberos** enables SMB profile mounts on **DC-less Entra-joined VMs** via `CloudKerberosTicketRetrievalEnabled = 1`, Azure RBAC share roles, strict `CREATOR OWNER` NTFS ACLs, and `RoamIdentity = 0`.
- Remember the **Conditional Access trap**: interactive MFA prompts on the Storage Enterprise App will break background Kerberos SMB ticket retrieval!

## Test yourself

1. A 200-user AVD pool only stores 800 GiB of actual FSLogix VHDX data, yet users wait 2 minutes at 09:00 because IOPS throttle. Why is Azure Files **Provisioned v2 SSD** a better fit than legacy Premium v1 here? ✅ **Provisioned v2 decouples IOPS and throughput from GiB capacity, so you can buy high IOPS for morning logon bursts without over-paying for 5+ TiB of unused SSD capacity.**
2. Users sign into an Entra-joined AVD desktop with Windows Hello / MFA, yet FSLogix fails immediately with an access/authentication error attaching `Profile_<user>.vhdx`. Name two Entra Kerberos configuration items to check first. ✅ **(1) `CloudKerberosTicketRetrievalEnabled = 1` on the host + Entra Kerberos enabled on the Storage Account; (2) Conditional Access policies aren't blocking non-interactive ticket retrieval on the Storage Enterprise App; (3) the user holds `Storage File Data SMB Share Contributor` RBAC AND proper `CREATOR OWNER` NTFS permissions.**
3. Why should Desktop/Documents live in OneDrive KFM (Files On-Demand) rather than inside the FSLogix VHDX container? ✅ **To keep `.vhdx` files small and fast to mount/compact over SMB while giving users cloud backup, versioning, and multi-device access.**

Next chapter: we go one level deeper into Azure compute and key management security — **Confidential VMs, Key Vault HSMs, and Disk Encryption Sets** — in [[07_Confidential_VMs_Key_Vault_HSM_And_Disk_Encryption_Sets|07 — Confidential VMs, Key Vault HSM & Disk Encryption Sets]].
