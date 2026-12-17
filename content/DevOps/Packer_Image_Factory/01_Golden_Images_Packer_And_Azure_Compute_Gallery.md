---
tags: [devops, packer, azure, compute-gallery, sysprep, golden-image, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://developer.hashicorp.com/packer/plugins/builders/azure/arm
  - https://learn.microsoft.com/en-us/azure/virtual-machines/azure-compute-gallery
  - https://learn.microsoft.com/en-us/azure/virtual-machines/linux/image-builder-troubleshoot
---

# 01 — Golden Images, Packer HCL2 & Azure Compute Gallery

> Up: [[Packer_Image_Factory|Packer Image Factory index]] · Related: [[DevOps/Ansible_Windows/01_Ansible_Architecture_WinRM_And_Windows_Modules|Ansible for Windows]] · [[Microsoft/Azure/AVD/07_Confidential_VMs_Key_Vault_HSM_And_Disk_Encryption_Sets|Confidential VMs & CMK]]

In traditional server administration, engineers treat VMs like pets: maintain them forever and patch them in place. In **Azure Virtual Desktop (AVD)** pooled fleets, treating session hosts like pets causes configuration drift, leftover caches, and slow scaling. **Packer + Azure Compute Gallery** turns golden images into repeatable, version-controlled software releases (**"cattle"**).

![[DevOps/Packer_Image_Factory/images/packer-ansible-compute-gallery-pipeline.jpg]]

---

## 1.1 The 6-Stage Image Factory Pipeline

Every automated Packer run executes the exact same disposable assembly line:

1. **Start from Marketplace Base OS:** Packer reads a clean base SKU from Azure Marketplace (for example Windows 11 Enterprise Multi-Session `win11-24h2-avd`).
2. **Spin Up Temporary Build VM:** In a dedicated private **Image Factory subnet** (`build_resource_group_name`), Packer allocates a temporary NIC, OS disk, and VM (with **no public IP** when driven by a private VNet self-hosted runner!).
3. **Bootstrap WinRM & Run Provisioners:** Over **WinRM HTTPS (`5986`)**, Packer transfers files and launches provisioners — typically **PowerShell scripts** (debloat / baseline) and **[[DevOps/Ansible_Windows/01_Ansible_Architecture_WinRM_And_Windows_Modules|Ansible]]** playbooks (FSLogix, language packs, Teams, Defender exclusions, hardening).
4. **Deprovision & Sysprep Seal (`Sysprep /generalize /oobe /mode:vm`):** Strips machine-specific SIDs, temporary logs, and registration keys so the image is completely clone-safe.
5. **Capture Image (Managed Image -> Gallery):** Packer captures the sealed OS disk cleanly and tears down the temporary build VM, NIC, and build disk automatically.
6. **Publish to Azure Compute Gallery:** The finished build lands as an immutable version (`2026.12.10` / semantic `YYYY.MM.DD`) replicated across target Azure regions so Terraform/Layer 50 session-host deployments can consume `latest` or pin a tested build.

---

## 1.2 Anatomy of a Packer HCL2 Template (`*.pkr.hcl`)

Modern Packer uses **HCL2** (same syntax family as Terraform):

- **`packer { required_plugins { azure = ... } }`** — Declares the `hashicorp/azure` plugin (downloaded via `packer init`).
- **`source "azure-arm" "win11" { ... }`** — Defines *how* to build the temporary Azure VM: `use_azure_cli_auth = true` (reuses the runner's **OIDC** session!), `os_type = "Windows"`, `communicator = "winrm"`, `winrm_port = 5986`, `winrm_use_ssl = true`, `virtual_network_subnet_name`, `private_virtual_network_with_public_ip = false`, plus `shared_image_gallery_destination` or `managed_image_name`.
- **`build { sources = [...]; provisioner "ansible" { ... } }`** — Ties one or more sources to sequential **provisioners** (`powershell`, `file`, `ansible`, `windows-restart`).

> [!important] Keep Sysprep inside the FINAL Packer step — NOT inside Ansible!
> Packer needs the build VM alive over WinRM until **every** provisioner finishes and Packer reads completion codes. Running `Sysprep /shutdown` early inside an Ansible role kills WinRM mid-flight and hangs the Packer build until timeout! Always run Sysprep via Packer's final built-in script / Azure Image Deprovisioning sequence cleanly.

---

## 1.3 Why `Sysprep /mode:vm` & Confidential VM Intermediate Managed Images Matter

Two Azure-specific details trip up nearly every team building their first Packer AVD factory:

1. **Why `/mode:vm`:** Traditional `/oobe /generalize` runs hardware device discovery across physical PnP buses on first boot, adding **5–10 minutes** to Sysprep generalize/specialize! Adding **`/mode:vm`** tells Windows Setup the image stays on the exact same cloud hypervisor family, drastically cutting build and first-boot specialization time.
2. **Confidential VM (`CVM`) Capture Constraint:** Standard VMs capture straight from Packer into an Azure Compute Gallery (`direct_to_shared_image_gallery`). However, when targeting **Confidential VMs (`DCas_v5` / `ConfidentialVM` security type)** or certain Trusted Launch encryption combinations, Packer builds must capture to an intermediate **Managed Image** (`managed_image_name`) first (or ensure `security_type` matches cleanly), then publish that image version into the Compute Gallery before destroying the build artifact.

> [!tip] Never leave `win_auto_logon` enabled in production golden images!
> Packer/Ansible WinRM or MSI installers sometimes temporarily enable Windows Auto-Logon in the registry during build provisioning. Make sure your final cleanup playbook/step **disables Auto-Logon (`AutoAdminLogon = 0`) and clears plaintext build credentials** before Sysprep runs!

---

## 1.4 Azure Compute Gallery (Shared Image Gallery / ACG) Hierarchy

Once built, **Azure Compute Gallery** organizes golden images in a clean **3-level tree** and handles region replication automatically:

1. **Gallery (`azurerm_shared_image_gallery`):** Top-level catalog in your Management / Image Factory resource group.
2. **Image Definition (`azurerm_shared_image`):** Logical family metadata — pins OS type (`Windows`), Hyper-V generation (`V2`), security capabilities (`SecurityType = TrustedLaunch` / `ConfidentialVM`), and Publisher/Offer/SKU names. **Note:** A `TrustedLaunch` or `ConfidentialVM` image definition cannot be provisioned onto incompatible VM SKUs!
3. **Image Version (`azurerm_shared_image_version`):** Immutable snapshot (`1.0.20261210`) holding regional replicas (`West Europe`, `East US`) — because local regional replicas exist before `terraform apply`, Azure deploys 50 new session hosts simultaneously in minutes without cross-continent storage throttling!

---

## Key takeaways

- **Packer** automates temporary VM build → WinRM provisioning → `Sysprep /generalize /oobe /mode:vm` → capture → teardown cleanly on every commit or scheduled patch build.
- Authenticate Packer with **`use_azure_cli_auth = true`** so it rides the runner's **OIDC** login with zero extra secrets.
- Always check **SecurityType compatibility** (`TrustedLaunch` / `ConfidentialVM`) and intermediate **Managed Image** constraints when targeting Confidential AVD fleets.
- **Azure Compute Gallery (Gallery → Definition → Version)** pre-replicates immutable versions across Azure regions so Layer 50 deploys scale rapidly.

## Test yourself

1. Why does an enterprise AVD factory deploy session hosts from an **Azure Compute Gallery Image Version** rather than a single raw Managed Image in one region? ✅ **Compute Gallery pre-replicates versioned images asynchronously across multiple target regions, enables clean version rollbacks (`YYYY.MM.DD`), and supports concurrent multi-VM deployment without cross-region Managed Image bottlenecks.**
2. Your Packer build succeeds in running Ansible over WinRM, then hangs for 30 minutes at the final provisioner step without returning an exit code. What is the most common mistake? ✅ **An inner script/Ansible task invoked `Sysprep /shutdown` or rebooted without Packer's `windows-restart` provisioner, cutting the WinRM connection before returning completion status.**
3. Why must `TrustedLaunch` or `ConfidentialVM` features be declared at the **Image Definition** level in Azure Compute Gallery? ✅ **Because Azure enforces hardware/firmware capability parity (`vTPM`, `Secure Boot`, `AMD SEV-SNP`) between the Image Definition and the target Session Host VM SKU at deployment time.**

Next chapter: step inside Stage 3 of that assembly line to see how **Ansible configures Windows servers over WinRM** cleanly in [[DevOps/Ansible_Windows/Ansible_Windows|Ansible for Windows]].
