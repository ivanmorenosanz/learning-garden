---
tags: [az-104, exam-dump]
domain: "05_Monitoring_and_Recovery"
topic: "Backup and Recovery Services"
questions: 22
entries: 22
qnums: [284, 287, 304, 316, 328, 354, 357, 371, 372, 374, 386, 400, 412, 418, 447, 474, 487, 537, 539, 542, 577, 597]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Backup and Recovery Services (2 of 2)

**22 questions** · Dump Q284–Q597 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q284 - policy1-recovery-points

You have an Azure virtual machine named VM1 and a Recovery Services vault named Vault1.
You create a backup policy named Policy1 as shown in the exhibit.

![[187_7c827d04-6d36-4510-886a-d78388cb0d32.png]]

Policy1: Daily backup at **2:00 AM** (UTC); daily retention **5 day(s)**; weekly retention **Sunday**, 2:00 AM, **20 week(s)**; monthly retention **day 2**, 2:00 AM, **24 month(s)**; yearly retention **January, day 9**, 2:00 AM, **5 year(s)**.

You configure the backup of VM1 to use Policy1 on **Thursday, January 1** at 1:00 AM.
You need to identify the number of available recovery points for VM1.
How many recovery points are available on **January 8** and **January 15**?

**January 8 = 6; January 15 = 8.**
- Backups run daily at 2:00 AM, so by January 8 at 2:00 PM there have been backups on Jan 1–8. With **5-day daily retention**, the Jan 1–3 points have expired, leaving **Jan 4, 5, 6, 7, 8** (5 points). Jan 4 (Sunday) is the same recovery point carrying the weekly tag, and the **monthly point taken on January 2** (retained 24 months) is still alive despite its daily tag expiring — total **6**.
- By January 15 at 2:00 PM: daily retention keeps **Jan 11, 12, 13, 14, 15** (5 points, Jan 11 being the Sunday that also carries the weekly tag); the **weekly point from Jan 4** (20 weeks) is still retained; the **monthly point from Jan 2** is retained; and the **yearly point taken January 9** (retained 5 years) now exists as well — total **8** (each Sunday backup is a single recovery point with multiple retention tags).

- **January 8 = 5** ignores the monthly retention point from Jan 2 that survives its expired daily tag.
- **January 8 = 8/9** double-counts Sunday backups or counts the not-yet-taken Jan 9 yearly point.
- **January 15 = 5** ignores long-term (weekly/monthly/yearly) retention points.
- **January 15 = 17/19** would only make sense with many more retained weeklies (e.g., counting every day's backup for 20 weeks).

- https://learn.microsoft.com/en-us/azure/backup/manage-recovery-points
- https://learn.microsoft.com/en-us/azure/backup/backup-instant-restore-capability
- https://learn.microsoft.com/en-us/azure/backup/guidance-best-practices

---

## Q287 - delete-vault-stop-backup

You have a Recovery Service vault that you use to test backups. The test backups contain two protected virtual machines.
You need to delete the Recovery Services vault.
What should you do first?

- **A.** From the Recovery Service vault, delete the backup data.
- **B.** Modify the disaster recovery properties of each virtual machine.
- **C.** Modify the locks of each virtual machine.
- **D.** From the Recovery Service vault, stop the backup of each backup item.

**D. From the Recovery Service vault, stop the backup of each backup item.**
**Why:** A Recovery Services vault that still contains protected items (backup instances) cannot be deleted — you get the "Deletion failed" error while backup data exists. The documented sequence is: **first stop the backup for each backup item** (choosing whether to retain or delete the backup data), then delete the retained backup data / remove the items, and only then delete the vault. While the items are still actively protected, the backup data cannot be removed and the vault deletion is blocked.

- **A.** You cannot delete backup data while the item is still protected by an active backup schedule — stopping the backup must come first.
- **B.** Site recovery/DR properties of the VMs are unrelated to vault deletion.
- **C.** Resource locks on the VMs do not block vault deletion; the vault itself holds the protected items.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-delete-vault
- https://learn.microsoft.com/en-us/azure/backup/backup-azure-vm-backup-faq

---

## Q304 - azure-backup-supported-vms

You have an Azure subscription that has a Recovery Services vault named Vault1. The subscription contains the virtual machines shown in the following table:

![[216_87e80268-38b7-48a2-89a7-e955442bdbb3.png]]

| Name | Operating system | Auto-shutdown |
|---|---|---|
| VM1 | Windows Server 2012 R2 | Off |
| VM2 | Windows Server 2016 | 19:00 |
| VM3 | Ubuntu Server 18.04 LTS | Off |
| VM4 | Windows 10 | 19:00 |

You plan to schedule backups to occur every night at 23:00.
Which virtual machines can you back up by using Azure Backup?

- **A.** VM1 and VM3 only
- **B.** VM1, VM2, VM3 and VM4
- **C.** VM1 and VM2 only
- **D.** VM1 only

**B. VM1, VM2, VM3 and VM4**
**Why:** All four operating systems are supported by Azure VM backup — Windows Server 2012 R2, Windows Server 2016, Ubuntu Server 18.04 LTS, and even Windows 10 client SKUs (Windows client VMs are supported as long as they're Azure VMs). The auto-shutdown setting is not a blocker either: Azure Backup does not require the VM to be running at the scheduled time — for a shut-down/deallocated VM the backup completes as a crash-consistent recovery point. So all four VMs can be protected with a nightly 23:00 schedule in Vault1.

- **A.** Wrongly drops the Windows Server 2016 and Windows 10 VMs, presumably due to their auto-shutdown — backups of stopped VMs still work.
- **C.** Wrongly drops the Ubuntu VM (Linux is supported) and the Windows 10 VM.
- **D.** Only VM1 would be "cleanly running," but running is not a backup requirement and the other OSes are all supported.

- https://learn.microsoft.com/en-us/azure/backup/backup-support-policy
- https://learn.microsoft.com/en-us/azure/backup/backup-azure-vm-backup-faq

---

## Q316 - new-vault-north-europe

You have the Azure virtual machines shown in the following table:

![[229_33989a45-479e-4c52-97ae-afaeaf10c66b.png]]

| Name | Azure region |
|---|---|
| VM1 | West Europe |
| VM2 | West Europe |
| VM3 | North Europe |
| VM4 | North Europe |

You have a Recovery Services vault that protects VM1 and VM2 (the vault is in West Europe).
You need to protect VM3 and VM4 by using Recovery Services.
What should you do first?

- **A.** Create a new Recovery Services vault
- **B.** Create a storage account
- **C.** Configure the extensions for VM3 and VM4
- **D.** Create a new backup policy

**A. Create a new Recovery Services vault**
**Why:** An Azure VM can only be protected by a Recovery Services vault **in the same region** as the VM. The existing vault (West Europe) protects VM1/VM2 but can never protect VM3/VM4, which run in **North Europe**. The first step is therefore to create a **new Recovery Services vault in North Europe**, then register VM3/VM4 to it (the extensions install automatically once protection is configured, and the existing/default backup policy can be reused).

- **B.** Azure VM backup stores backup data in vault-backed storage managed by the service — you don't create a storage account for it.
- **C.** The VM snapshot extension is deployed automatically by Azure Backup when the VM is registered; extensions are not the first step.
- **D.** A new backup policy isn't required first — policies live in the vault and can be created after the new vault exists.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-vms-prepare
- https://learn.microsoft.com/en-us/azure/backup/backup-support-policy
- https://learn.microsoft.com/en-us/azure/backup/backup-azure-vm-backup-faq

---

## Q328 - delete-testrg-lock-vault

You have an Azure subscription that contains a resource group named TestRG.
You use TestRG to validate an Azure deployment.
TestRG contains the following resources:
*(Exhibit — VM1 (virtual machine), VNET1 (virtual network, carrying a resource lock), Vault1 (Recovery Services vault holding backup data for VM1) — not included in this export)*
You need to delete TestRG.
What should you do first?

- **A.** Modify the backup configurations of VM1 and modify the resource lock type of VNET1
- **B.** Remove the resource lock from VNET1 and delete all data in Vault1
- **C.** Turn off VM1 and remove the resource lock from VNET1
- **D.** Turn off VM1 and delete all data in Vault1

**B.** Remove the resource lock from VNET1 and delete all data in Vault1
**Why:** Deleting a resource group deletes every resource in it, and a **resource lock** on VNET1 blocks that delete — the lock must be removed first. A **Recovery Services vault cannot be deleted while it still contains backup data** (backup items/protected instances), so the backup data (and the protected backups) must be deleted before the vault — and therefore the resource group — can be deleted. VM1's power state is irrelevant to deletion.

- **A.** Changing the lock *type* leaves a lock in place — the delete is still blocked; modifying backup configuration does not remove the backup data from Vault1.
- **C.** Turning off (deallocated) VM1 does not remove the vault's backup data, so Vault1 still can't be deleted.
- **D.** VM1's power state is irrelevant, and VNET1 still carries the resource lock blocking deletion.

- [Lock your resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Delete a Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-delete-vault)

---

## Q354 - backup-vault-policy

You purchase a new Azure subscription named Subscription1.
You create a virtual machine named VM1 in Subscription1. VM1 is not protected by Azure Backup.
You need to protect VM1 by using Azure Backup. Backups must be created at 01:00 and stored for 30 days.
What should you do? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[273_2d9cfda6-eff6-4e6c-a088-9a39e97fac53.png]]
*(Answer area exhibit — two dropdowns)*

**Box 1 — Location in which to store the backups:**
| Choices | Correct |
|---|---|
| A blob container | |
| A file share | |
| **A Recovery Services vault** | ✅ |
| A storage account | |

**Box 2 — Object to use to configure the protection for VM1:**
| Choices | Correct |
|---|---|
| **A backup policy** | ✅ |
| A batch job | |
| A batch schedule | |
| A recovery plan | |

**Box 1 = A Recovery Services vault. Box 2 = A backup policy.**
**Why:**
- **Box 1:** Azure VM backups are stored in a **Recovery Services vault** — a dedicated backup container that manages the backup data and retention. An Azure Backup vault does **not** support Azure VM backup; VM backups are not stored in blob containers, file shares, or plain storage accounts.
- **Box 2:** The schedule (01:00 daily) and retention (30 days) are defined in a **backup policy** — you create/choose the policy when configuring protection for VM1, and the default policy already backs up once a day with 30-day retention.

- [Back up a virtual machine to a Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction)
- [Configure backup for multiple Azure VMs (vault + backup policy)](https://learn.microsoft.com/en-us/azure/backup/tutorial-backup-vm-at-scale)

---

## Q357 - restore-files-file-recovery

You have an Azure Linux virtual machine that is protected by Azure Backup.
One week ago, two files were deleted from the virtual machine.
You need to restore the deleted files to an on-premises Windows Server 2016 computer as quickly as possible.
Which four actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**Sequence:**
1. **From the Azure portal, click File Recovery from the vault** — open the VM's Backup dashboard → File Recovery.
2. **Select a restore point that contains the deleted files** — pick the recovery point from one week ago.
3. **Download and run the script to mount a drive on the local computer** — a Python script for the Linux VM; run it on the on-premises Windows Server to iSCSI-mount the recovery-point volumes.
4. **Copy the files by using File Explorer** — browse the mounted volumes and copy the two files.

**Why:** Instant **file-level recovery** mounts the VM's disks from the chosen recovery point to the *local* machine over iSCSI without restoring a whole VM — the fastest path to a couple of files. Restoring a full VM (Restore VM from the vault) is slow and unnecessary; you cannot mount an Azure backup as a VHD locally; and AZCopy is irrelevant because the recovery-point volume is presented as a mounted drive, which File Explorer handles natively.

- [Recover files from an Azure VM backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm)
- [Restore Azure VMs with Azure Backup (options)](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)

---

## Q371 - ransomware-file-recovery-any-vm

Your company's Azure subscription includes Azure virtual machines (VMs) that run Windows Server 2016.
One of the VMs is backed up every day using Azure Backup Instant Restore.
When the VM becomes infected with data encrypting ransomware, you decide to recover the VM's files.
Which of the following is TRUE in this scenario?

- **A.** You can only recover the files to the infected VM.
- **B.** You can recover the files to any VM within the company's subscription.
- **C.** You can only recover the files to a new VM.
- **D.** You will not be able to recover the files.

**B.** You can recover the files to any VM within the company's subscription.

**Why:** File-level recovery from an Azure VM backup works by downloading and running an executable/script that mounts the selected recovery point as a drive on the target machine. You can run that script on the same VM **or on a different VM in the same subscription**, as long as the target runs a compatible OS (the same OS or a compatible one per the file-recovery OS table). Because the backup used Instant Restore, snapshot-based recovery points from the last several days are available immediately — the ransomware infection does not prevent restoring files from an earlier point.

- **A.** The recovery-point mounting script can be run on a different VM — you are not limited to the infected machine.
- **C.** File recovery is not limited to newly created VMs; any compatible VM (including the original) can mount the recovery point.
- **D.** Backups exist (daily, with Instant Restore snapshots), so file recovery is absolutely possible.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm
- https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix-iaas

---

## Q372 - ransomware-restore-to-new-vm

Your company's Azure subscription includes Azure virtual machines (VMs) that run Windows Server 2016.
One of the VMs is backed up every day using Azure Backup Instant Restore.
When the VM becomes infected with data encrypting ransomware, you are required to restore the VM.
Which of the following actions should you take?

- **A.** You should restore the VM after deleting the infected VM.
- **B.** You should restore the VM to any VM within the company's subscription.
- **C.** You should restore the VM to a new Azure VM.
- **D.** You should restore the VM to an on-premise Windows device.

**C.** You should restore the VM to a new Azure VM.

**Why:** When a VM is compromised by ransomware, the recommended action is a full restore to a **new VM** from a recovery point that predates the infection. The "Create a new VM" restore option deploys a clean machine from the recovery point in the same region, leaving the infected VM intact for investigation instead of overwriting it. This is the safest, best-practice recovery path for a compromised machine.

- **A.** Deleting the infected VM first is unnecessary — the "Create a new VM" restore option does not require the source VM to be deleted, and you lose the compromised machine's data/evidence.
- **B.** Full *VM* restores are not done "to any VM" — that phrasing applies to file-level recovery (running a script on another machine). A full restore creates a VM or replaces disks.
- **D.** Restoring an Azure VM backup to an on-premises device is not a supported scenario for the Azure VM backup extension.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms
- https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix-iaas

---

## Q374 - stop-backup-before-delete-rg

You have an Azure subscription that contains a resource group named RG26.
RG26 is set to the West Europe location and is used to create temporary resources for a project. RG26 contains the resources shown in the following table.

![[489_39908f92-a9fa-4c7a-a5ab-0eca47aefa99.png]]

| Name | Type | Location |
|---|---|---|
| VM1 | Virtual machine | North Europe |
| RGV1 | Recovery Services vault | North Europe |
| SQLDB01 | SQL server in Azure VM | North Europe |
| sa001 | Storage account | West Europe |

SQLDB01 is backed up to RGV1.
When the project is complete, you attempt to delete RG26 from the Azure portal. The deletion fails.
You need to delete RG26.
What should you do first?

- **A.** Delete VM1
- **B.** Stop VM1
- **C.** Stop the backup of SQLDB01
- **D.** Delete sa001

**C.** Stop the backup of SQLDB01

**Why:** SQLDB01 is protected by Azure Backup into the Recovery Services vault RGV1. Azure prevents deletion of a resource that is protected by a Recovery Services vault — and a vault that still contains backup data — which is why deleting RG26 fails. The first step is to **stop the backup of SQLDB01** (choosing to delete the backup data) so the vault is empty and the protected resource is released; only then can the resource group be deleted.

- **A.** VM1 is not backed up to RGV1 — it is not the blocker; deleting it doesn't resolve the failure.
- **B.** Stopping VM1 has no effect on the Recovery Services vault's protection state.
- **D.** Deleting sa001 removes an ordinary storage account; the deletion failure is caused by the backup data/protection state of SQLDB01 in RGV1.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group
- https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction

---

## Q386 - mfa-provider-usage-model-fixed

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company's Azure solution makes use of Multi-Factor Authentication for when users are not in the office. The Per Authentication option has been configured as the usage model.
After the acquisition of a smaller business and the addition of the new employees to Azure Active Directory (Azure AD), you are informed that these employees should also make use of Multi-Factor Authentication.
To achieve this, the Per Enabled User setting must be set for the usage model.
**Solution:** You create a new Multi-Factor Authentication provider with a backup from the existing Multi-Factor Authentication provider data.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** The usage model of an Azure MFA Auth Provider is fixed **when the provider is created** — it cannot be changed afterward, and there is no mechanism to create a new provider "with a backup from the existing provider data" (provider data cannot be backed up or copied between providers). To move to a Per Enabled User billing model, the supported approach is to create a **new** provider with the Per Enabled User usage model (and because a tenant can only have one MFA provider associated with it, the known series' workable solution involves a new tenant). This proposed solution does not meet the goal.

- **A. (Yes)** Incorrect — "backup from existing provider data" is not a real capability, and the usage model is immutable; this solution changes nothing for the new employees.

- https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-mfa-authprovider
- https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mfa-howitworks

---

## Q400 - backup-supported-vm-types

Your company has an Azure subscription that includes a Recovery Services vault.
You want to use Azure Backup to schedule a backup of your company's virtual machines (VMs) to the Recovery Services vault.
Which of the following VMs can you back up? Choose all that apply.

- **A.** VMs that run Windows 10.
- **B.** VMs that run Windows Server 2012 or higher.
- **C.** VMs that have NOT been shut down.
- **D.** VMs that run Debian 8.2+.
- **E.** VMs that have been shut down.

**ABCDE** — all of the above.

**Why:** Azure VM backup (via the Recovery Services vault) supports Windows 10/11 client OS (64-bit) and Windows Server 2012 and later via the Azure VM agent/extension, and it supports the Linux distributions endorsed by Azure (Debian 8.2+ is in the supported Linux matrix). The backup service also backs up VMs regardless of power state — the support matrix explicitly states "Back up a VM that's shut down or offline: Supported" (crash-consistent), while running VMs get application/file-system-consistent backups. Therefore every listed category can be backed up.

- N/A — no option is excluded. The distractors are the words "NOT been shut down" / "been shut down" (both are backable) and the OS entries (both families are supported). Things Azure VM backup actually *cannot* back up would be e.g. VMs with unsupported distros, 32-bit OSes, or VMs under 2 CPU cores/1 GB RAM.

- https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix-iaas
- https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction

---

## Q412 - restore-mars-backup-vm2

You have an Azure subscription that contains the resources shown in the following table.

| Name | Type | Resource group | Location |
|---|---|---|---|
| Vault1 | Recovery services vault | RG1 | East US |
| VM1 | Virtual machine | RG1 | East US |
| VM2 | Virtual machine | RG1 | West US |

All virtual machines run Windows Server 2016.
On VM1, you back up a folder named Folder1 as shown in the following exhibit.

![[286_93fe5af0-6e46-404a-9b7a-c5900e351fd9.png]]

You plan to restore the backup to a different virtual machine.
You need to restore the backup to VM2.
What should you do first?

- **A.** From VM1, install the Windows Server Backup feature.
- **B.** From VM2, install the Microsoft Azure Recovery Services Agent.
- **C.** From VM1, install the Microsoft Azure Recovery Services Agent.
- **D.** From VM2, install the Windows Server Backup feature.

**B.** From VM2, install the Microsoft Azure Recovery Services Agent.
**Why:** The exhibit (Schedule Backup Wizard — "Files and Folders") shows the backup was taken by the **Microsoft Azure Recovery Services (MARS) agent** on VM1 into Vault1. To recover a file-level backup on a *different* machine, you install the **MARS agent on the target machine (VM2)**, register it to the same Recovery Services vault, then use the **"Recover data to an alternate machine"** workflow (requires the vault credentials file and the security passphrase recorded when VM1 was registered). Installing anything on VM1 first is pointless because the recovery happens on VM2.

- **A.** Installing Windows Server Backup on VM1 does nothing for the restore; the backup data lives in Vault1 and the restore target is VM2.
- **C.** The MARS agent is presumably already installed on VM1 (it performed the backup); the agent is needed on the *destination* VM2, not again on VM1.
- **D.** Windows Server Backup is a Windows Server feature that backs up to local media/shares — it cannot read MARS backups stored in a Recovery Services vault.

- https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-windows-server
- https://learn.microsoft.com/en-us/azure/backup/backup-windows-with-mars-agent

---

## Q418 - arm-template-key-vault-password

You have downloaded an Azure Resource Manager (ARM) template to deploy numerous virtual machines (VMs). The ARM template is based on a current VM, but must be adapted to reference an administrative password.
You need to make sure that the password cannot be stored in plain text.
You are preparing to create the necessary components to achieve your goal.
Which of the following should you create to achieve your goal? Answer by dragging the correct option from the list to the answer area.

![[287_b76e2526-9e06-4b06-ba13-e1cfb23c7b88.png]]

**An Azure Key Vault → An access policy**
**Why:** Store the administrative password as a **Key Vault secret** and have the ARM template retrieve it via a Key Vault reference (`[reference(<vaultId>).secretValue]` or a template link) so the value never appears in plain text in the template or parameter file. The vault's **access policy** must be configured to grant the deployment the required secret permissions (e.g., the "Enable access to Azure Resource Manager for template deployment" permission / Get on secrets). This matches the documented pattern for deploying a simple Windows VM whose password is pulled from a Key Vault.

- **An Azure Storage account** — stores files/blobs; it offers no secret-management or template-reference mechanism for credentials.
- **Azure AD Identity Protection** — detects risky sign-ins and user risk; unrelated to template credential handling.
- **An Azure policy** — governs/audits resource configuration compliance; it cannot retrieve or inject secrets into deployments.
- **A backup policy** — defines backup schedules for Recovery Services vaults; irrelevant to credentials.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/key-vault-reference
- https://learn.microsoft.com/en-us/azure/key-vault/general/overview

---

## Q447 - backup-precheck-warning

You plan to back up an Azure virtual machine named VM1.
You discover that the Backup Pre-Check status displays a status of Warning.
What is a possible cause of the Warning status?

- **A.** VM1 is stopped.
- **B.** VM1 does not have the latest version of the Azure VM Agent (WaAppAgent.exe) installed.
- **C.** VM1 has an unmanaged disk.
- **D.** A Recovery Services vault is unavailable.

**B.** VM1 does not have the latest version of the Azure VM Agent (WaAppAgent.exe) installed.
**Why:** Azure Backup's pre-check reports a **Warning** when it detects conditions that do not block backup but may cause backup job failures later. A typical cause is an **outdated Azure VM Agent** (WaAppAgent.exe) — the agent and its snapshot extension must be current for the VSS snapshot workflow to work reliably. Warnings are non-blocking: the backup will still be attempted.

- **A.** A stopped (deallocated) VM can still be backed up normally by Azure Backup, and it is not the classic pre-check warning condition.
- **C.** Unmanaged disks are fully supported by Azure VM Backup; unmanaged disks alone do not trigger the warning.
- **D.** If the Recovery Services vault were genuinely unavailable, the result is a backup failure/error condition, not a pre-check Warning about the VM's readiness.

- [About Azure VM backup — pre-checks and prerequisites](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction)
- [Azure Backup support matrix for Azure VM backup](https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix-iaas)

---

## Q474 - replace-existing-restore

You have an Azure virtual machine named VM1.
You use Azure Backup to create a backup of VM1 named Backup1.
After creating Backup1, you perform the following changes to VM1:
- Modify the size of VM1.
- Copy a file named Budget.xls to a folder named Data.
- Reset the password for the built-in administrator account.
- Add a data disk to VM1.

An administrator uses the Replace existing option to restore VM1 from Backup1.
You need to ensure that all the changes to VM1 are restored.
Which change should you perform again?

- **A.** Modify the size of VM1.
- **B.** Reset the password for the built-in administrator account.
- **C.** Add a data disk.
- **D.** Copy Budget.xls to Data.

**D.** Copy Budget.xls to Data.
**Why:** The **Replace existing** restore detaches the VM's current disks and attaches the disks from the backup restore point. Any data written to the disks *after* the backup is overwritten — the Budget.xls file no longer exists on the restored OS/data disk, so that change must be performed again. Changes that live in the VM's configuration, such as the **size change**, are kept by the restore (Azure Backup does not revert VM size), and community lab tests confirm the reset local admin password also remains valid. The added data disk still exists as a disk resource after restore (it is merely detached) — you re-attach it rather than "add" a new one.

- **A.** The VM's current size is part of VM configuration and is not reverted by a Replace existing disk restore.
- **B.** The password change survives the restore (tested; the password lives in the retained VM/agent state, not in the replaced disks as far as the exam expects).
- **C.** The added data disk is not deleted — it becomes detached; you don't need to add (create) a new data disk.

> Note: this question is ambiguously worded — some argue the detached data disk also needs re-attaching. The accepted exam answer (D) is based on the file being definitively lost on the restored disks.

- [Azure Backup restore options — Replace existing / restore disks](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)
- [Azure VM backup introduction](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction)

---

## Q487 - backup-vm-different-vault

You have two Azure virtual machines named VM1 and VM2. You have two Recovery Services vaults named RSV1 and RSV2.

VM2 is backed up to RSV1.

You need to back up VM2 to RSV2.

What should you do first?

- **A.** From the RSV1 blade, click Backup items and stop the VM2 backup
- **B.** From the RSV2 blade, click Backup. From the Backup blade, select the backup for the virtual machine, and then click Backup
- **C.** From the VM2 blade, click Disaster recovery, click Replication settings, and then select RSV2 as the Recovery Services vault
- **D.** From the RSV1 blade, click Backup Jobs and export the VM2 job

**A.** From the RSV1 blade, click **Backup items** and stop the VM2 backup

**Why:** An Azure VM can be protected by only **one Recovery Services vault at a time**. While VM2 is still registered with RSV1, any attempt to configure protection in RSV2 fails with a registration/protection conflict. The first step is therefore to stop the backup in the current vault (RSV1) — deleting the backup data so VM2 can be re-registered and backed up to RSV2.

- **B.** You cannot simply start a backup in RSV2 for a VM that is still protected by RSV1; the vault-level "Backup" wizard will fail because the item is already protected elsewhere.
- **C.** "Disaster recovery / Replication settings" belongs to **Azure Site Recovery** (disaster-recovery replication), not Azure Backup, and it does not move backups between Recovery Services vaults.
- **D.** Exporting a backup job only produces a job report/log; it changes nothing about which vault protects VM2.

- [Manage Azure VM backups with Recovery Services vaults](https://learn.microsoft.com/en-us/azure/backup/backup-azure-manage-vms)
- [Back up Azure VMs to a Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-first-look-arm)

---

## Q537 - backup-disk-sequence

You have an Azure subscription that contains a virtual machine named VM1.

VM1 has an operating system disk named Disk1 and a data disk named Disk2.

You need to back up Disk2 by using Azure Backup.

Which three actions should you perform in sequence?

To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**1. Create an Azure Backup vault → 2. Create a backup policy and configure the backup → 3. Configure a managed identity.**

**Why:** Azure managed disk backup is protected by a dedicated **Azure Backup vault** (a Backup vault — *not* a Recovery Services vault, which is for VMs/file shares). The dump's recorded drag geometry places the vault in slot 1, the policy/backup configuration in slot 2, and the managed identity in slot 3, matching the widely accepted answer key. The Backup vault uses a managed identity to reach other Azure resources — it must be configured (with permissions delegated, e.g., Disk Backup Reader on the disk/snapshot resource group) so the configured backup of Disk2 succeeds. Disk-level backup takes snapshots of the data disk independently of the VM.

- **Create a Recovery Services vault.** Disk backup uses the newer *Backup vault* (Microsoft.DataProtection); a Recovery Services vault is the wrong resource type for managed-disk backup.
- **Delegate permissions for the vault.** Permission delegation is part of the managed-identity configuration step; as a standalone first-class step in this item pool it duplicates slot 3's action rather than forming the exam's chosen three-step key.

- [Back up Azure managed disks](https://learn.microsoft.com/en-us/azure/backup/backup-managed-disks)
- [Azure Backup vault overview](https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview)

---

## Q539 - vm-restore-downtime

You have a Recovery Services vault named RSV1. RSV1 has a backup policy that retains instant snapshots for five days and daily backup for 14 days.

RSV1 performs daily backups of VM1. VM1 hosts a static website that was updated eight days ago.

You need to recover VM1 to a point eight days ago. The solution must minimize downtime.

What should you do first?

- **A.** Deallocate VM1.
- **B.** Restore VM1 by using the Replace existing restore configuration option.
- **C.** Delete VM1.
- **D.** Restore VM1 by using the Create new restore configuration option.

**D.** Restore VM1 by using the Create new restore configuration option.

**Why:** The 8-day-old recovery point is beyond the 5-day instant-snapshot window, so it comes from the vault's 14-day daily backups. To restore **with minimum downtime**, choose **Create new**: Azure Backup provisions a *new* VM from the 8-day-old recovery point while the original VM1 keeps running; you verify the restored VM and then switch traffic over. This avoids taking the production VM offline, which the other approaches require.

- **A.** Deallocating VM1 stops the VM — instant downtime, the opposite of the goal (deallocate is only a prerequisite step for in-place *disk* restore).
- **B.** *Replace existing* restores disks onto the live VM, which requires the VM to be shut down during the restore — maximum downtime.
- **C.** Deleting VM1 destroys the running website before the recovery is complete — uncontrolled, maximal downtime.

- [Restore Azure VM backups (Create new vs Replace existing)](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)

---

## Q542 - backup-vaults-policies

You need to configure Azure Backup to back up the file shares and virtual machines.

What is the minimum number of Recovery Services vaults and backup policies you should create?

To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Recovery Services vaults: 3. Backup policies: 6.**

**Why:**
- **Vaults = 3:** If the data sources (file shares and VMs) are spread over multiple regions, you need **one Recovery Services vault per region** — the vault must be in the same region as the resources it protects. The resources span three regions (West US, East US, Central US), so 3 vaults is the minimum.
- **Policies = 6:** A backup policy is scoped to a vault, and Azure Files shares and Azure VMs are protected by **different policy types**. Each of the 3 vaults therefore needs one policy for the file shares and one policy for the VMs: 3 × 2 = **6** policies.

- [Create and configure a Recovery Services vault](https://learn.microsoft.com/en-us/azure/backup/backup-create-rs-vault)
- [Back up Azure file shares with Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-afs-overview)

---

## Q577 - asr-test-failover-subnet

You have an Azure subscription that contains the resources shown in the following table.

![[364_d831101c-efa7-4077-820b-de1cd8ff4b9f.png]]

| Name | Type | Description |
|---|---|---|
| VNET1 | Virtual network | Azure region: US East · Subnets: Subnet1 (172.16.1.0/24), Subnet2 (172.16.2.0/24), Subnet3 (172.16.3.0/24) |
| VNET2 | Virtual network | Azure region: West US · Subnets: DemoSubnet1 (172.16.1.0/24), RecoverySubnetA (172.16.5.0/24), RecoverySubnetB (172.16.3.0/24), TestSubnet1 (172.16.2.0/24) |
| VM1 | Virtual machine | Connected to Subnet2 |

You configure Azure Site Recovery to replicate VM1 between the US East and West US regions.
You perform a test failover of VM1 and specify VNET2 as the target virtual network.
When the test version of VM1 is created, to which subnet will the virtual machine be connected?

- **A.** TestSubnet1
- **B.** DemoSubnet1
- **C.** RecoverySubnetA
- **D.** RecoverySubnetB

**B. DemoSubnet1**
**Why:** For a test failover to a specific network, Azure Site Recovery first tries to attach the VM to the target-network subnet that has the **same name as the source subnet**. VM1's source subnet is **Subnet2**, and VNET2 contains no subnet named Subnet2. When no name match exists, ASR connects the VM to the **first subnet in the target network** (alphabetically). Of DemoSubnet1, RecoverySubnetA, RecoverySubnetB, and TestSubnet1, **DemoSubnet1** is alphabetically first.

- **A. TestSubnet1** — tempting because of the "test failover" wording, but subnet selection doesn't depend on the test: no same-name match exists, so alphabetical order applies and TestSubnet1 comes last.
- **C. RecoverySubnetA** — second alphabetically; not chosen when a name match is absent and DemoSubnet1 exists.
- **D. RecoverySubnetB** — third alphabetically; same rule applies.

- https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-test-failover-to-azure
- https://learn.microsoft.com/en-us/azure/site-recovery/concepts-on-prem-to-azure-networking

---

## Q597 - object-replication-secondary-region

You have an Azure subscription that contains a storage account named storage1 in the North Europe Azure region.
You need to ensure that when blob data is added to storage1, a secondary copy is created in the East US region. The solution must minimize administrative effort.
What should you configure?

- **A.** operational backup
- **B.** object replication
- **C.** geo-redundant storage (GRS)
- **D.** a lifecycle management rule

**B. object replication**
**Why:** **Object replication** asynchronously copies blobs from a source storage account to a destination account that **you choose** — so storage1 (North Europe) can replicate to a storage account in **East US**. It's configured once with a policy (source/destination + optional filters), and new blobs are copied automatically with minimal administrative effort.

- **A.** Operational (snapshot/continuous) backup protects data within the account/region for restore purposes; it doesn't create a copy in a chosen region.
- **C. GRS** — the geo-secondary is always the **paired region** of the primary (North Europe pairs with **West Europe**, not East US), so GRS cannot place the secondary in East US; it also changes the account's redundancy SKU rather than targeting a chosen region.
- **D.** A lifecycle management rule only tiers or deletes blobs; it can't copy data to another account.

- https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-overview
- https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy

---
