---
tags: [devops, packer, azure, compute-gallery, golden-image, learning]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://developer.hashicorp.com/packer/plugins/builders/azure/arm
  - https://learn.microsoft.com/en-us/azure/virtual-machines/azure-compute-gallery
---

# Packer Image Factory & Azure Compute Gallery

> Up: [[DevOps/DevOps|DevOps Hub]] · Related: [[DevOps/Ansible_Windows/Ansible_Windows|Ansible for Windows]] · [[Microsoft/Azure/AVD/07_Confidential_VMs_Key_Vault_HSM_And_Disk_Encryption_Sets|AVD Confidential VMs]]

**HashiCorp Packer** turns golden-image creation into code. Instead of an administrator logging onto a master VM manually every month to click through installers, run Windows Updates, and invoke Sysprep by hand, Packer stands up a **disposable temporary VM**, runs automated configuration tools (**Ansible**, PowerShell) inside it, seals it cleanly, publishes a versioned artifact to **Azure Compute Gallery (ACG)**, and destroys all temporary build resources.

![[DevOps/Packer_Image_Factory/images/packer-ansible-compute-gallery-pipeline.jpg]]

## Chapters in This Track

| # | Note | Question Answered |
|---|---|---|
| 01 | [[01_Golden_Images_Packer_And_Azure_Compute_Gallery\|01 — Golden Images, Packer HCL2 & Azure Compute Gallery]] | *How does Packer orchestrate temporary VMs, `Sysprep /mode:vm`, Managed Images (Confidential VMs), and ACG version replication?* |

Start here: [[01_Golden_Images_Packer_And_Azure_Compute_Gallery|01 — Golden Images, Packer HCL2 & Azure Compute Gallery]].
