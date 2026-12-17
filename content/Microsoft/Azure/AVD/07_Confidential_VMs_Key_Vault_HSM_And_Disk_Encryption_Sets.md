---
tags: [azure, avd, security, confidential-vm, key-vault, hsm, cmk, des, learning]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-overview
  - https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption
  - https://learn.microsoft.com/en-us/azure/key-vault/general/overview
  - https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide
---

# 07 — Confidential VMs, Key Vault HSM & Disk Encryption Sets

> Up: [[AVD|Azure Virtual Desktop index]] · Prev: [[06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM|06 — Storage: FSLogix, Azure Files, Entra Kerberos & OneDrive KFM]]

Now that you understand AVD networking and storage, there is one final pillar common in high-security enterprise VDI: **hardware-enforced confidentiality and Customer-Managed Keys (CMK)**. Even when storage at rest is encrypted, standard VMs expose plaintext guest memory to the underlying cloud hypervisor. Regulated workloads increasingly deploy AVD on **Azure Confidential VMs** wrapped with **HSM-backed keys** stored in **Azure Key Vault Premium**.

![[Microsoft/Azure/AVD/images/avd-confidential-vm-hsm-cmk-stack.jpg]]

---

## 7.1 Azure Key Vault: Standard vs. Premium (HSM) & RBAC vs. Access Policies

**Azure Key Vault** is Azure's centralized secret, certificate, and cryptographic key store. Understanding two pairs of choices prevents subtle Terraform/RBAC failures:

| Choice | Option A | Option B (High-Security / CMK Norm) |
|---|---|---|
| **SKU Tier** | **Standard:** Software-protected RSA/EC keys | **Premium:** **HSM-backed keys (`RSA-HSM`)** protected by FIPS 140-2/3 validated physical Hardware Security Modules (private key material never leaves the HSM) |
| **Permission Model** | **Vault Access Policies** (legacy, vault-wide per object type) | **Azure RBAC (`enable_rbac_authorization`)** (granular per-vault or per-key/secret role assignments via standard IAM) |

Critical safety settings and RBAC roles to memorize:

- **Soft Delete (default on) + Purge Protection (`purge_protection_enabled = true`):** Mandatory before Azure allows a Disk Encryption Set or Storage Account to bind a Customer-Managed Key — it guarantees nobody (not even a malicious admin) can permanently destroy the master key while disks still rely on it.
- **`Key Vault Crypto Service Encryption User`:** Granted to a standard **Disk Encryption Set's Managed Identity** so it can wrap/unwrap disk encryption keys (`KEK`).
- **`Key Vault Crypto Service Release User`:** Specifically required by the **Confidential VM Orchestrator** service principal (covered in §7.3) so hardware key attestation can release the disk key!
- **`Key Vault Secrets User` / `Certificates User`:** Granted to CI/CD runners, Function Apps, or build pipelines to read runtime secrets or `@Microsoft.KeyVault(...)` references without owning the vault.

> [!warning] Terraform provider version trap (`azurerm` RBAC attribute)
> Older `azurerm` provider versions (`~> 4.15.0` and `3.x`) spell the Key Vault RBAC argument **`enable_rbac_authorization = true`**, whereas `azurerm >= 4.42.0` introduced **`rbac_authorization_enabled = true`**. Copying docs from a newer provider guide into a `4.15.0` codebase throws `Unsupported argument`!

---

## 7.2 Confidential VMs: AMD SEV-SNP, vTPM & Secure Boot

On a standard cloud VM, disk encryption protects data *at rest*, yet the OS memory pages live unencrypted in host DRAM — theoretically readable via hypervisor dumps or host-level attacks.

**Azure Confidential VMs** (such as `Standard_DCas_v5`, `Standard_DCadsv5`, `Standard_ECas_v5` series) eliminate hypervisor memory visibility at the silicon level:

1. **Hardware-Encrypted Memory (`AMD SEV-SNP`):** The AMD EPYC processor generates an ephemeral hardware memory encryption key per VM directly inside the CPU memory controller. Neither Microsoft operators, the Azure host OS, nor peer tenants can read the VM's RAM pages.
2. **vTPM (Virtual Trusted Platform Module):** Hardware-rooted virtual TPM bound to the encrypted VM boundary (`vtpm_enabled = true`), holding attestation quotes and sealing disk encryption keys against the VM's measured boot state.
3. **UEFI Secure Boot (`secure_boot_enabled = true`):** Ensures only Microsoft/UEFI-signed bootloaders and kernel drivers can execute during startup — preventing rootkits before the OS loads.

> [!info] Check the SKU naming letter `C`
> In Azure VM sizing (`DC2as_v5`, `EC4as_v5`), **`D` / `E`** denotes memory-to-vCPU ratio (`1:4` general vs `1:8` memory-intensive), **`C`** marks **Confidential Compute (AMD SEV-SNP)**, **`a`** marks AMD CPU, **`s`** marks Premium SSD support, and **`v5`** is the hardware generation.

---

## 7.3 Disk Encryption Sets (DES) & Confidential VM Orchestrator

By default, Azure encrypts Managed Disks at rest using **Microsoft-Managed Keys (MMK)**. When enterprise compliance requires controlling key rotation and revocation inside your own Key Vault, you attach a **Disk Encryption Set (DES)** to the VM OS/data disks (and enable Encryption at Host where supported).

Confidential VMs add one extra twist compared to standard CMK disks: **Disk Encryption at boot uses the Confidential OS Disk Encryption (`ConfidentialVM_CustomerManagedKey`) mode**, where the key is sealed to the **vTPM + hardware attestation policy** rather than released blindly to the hypervisor compute node!

Setting this up requires **four exact pieces** wired together (as shown in the diagram at the top):

1. **Key Vault Premium** with **`RSA-HSM 2048`+ key**, Soft Delete, **Purge Protection enabled**, and `enable_rbac_authorization = true`.
2. **Confidential VM Orchestrator** Azure service principal (`bf7b6499-ff71-4aa2-97a4-f372087be7f0`, Microsoft's global Confidential VM platform identity in your tenant) assigned **`Key Vault Crypto Service Release User`** + **`Key Vault Reader`** on that Key Vault/key.
3. **Disk Encryption Set (`DES`)** configured with **`encryption_type = "EncryptionAtRestWithCustomerKey"`** and **`use_for_confidential_vm` (Confidential VM flag)** enabled.
4. **DES Managed Identity** ALSO assigned **`Key Vault Crypto Service Encryption User`** (plus `Release User` where applicable) on the Key Vault before creating Confidential VMs — wait for RBAC propagation (`time_sleep` in Terraform!) before attaching disks.

### The Packer Golden-Image Constraint for Confidential VMs
Standard non-confidential Azure VMs can capture a Packer temporary build VM directly into an **Azure Compute Gallery Image Version**. **Confidential VMs have a stricter requirement when baking/deploying Confidential Disk Encrypted images:** Packer builds often must first produce an intermediate **Managed Image** (`managed_image_name`), and then publish/replicate into the Azure Compute Gallery with matching **Trusted Launch / Confidential SecurityType** (`SecurityType = ConfidentialVM`) metadata — otherwise image creation or VM provisioning rejects the security profile mismatch.

---

## Key takeaways

- Use **Key Vault Premium (`RSA-HSM`) + Purge Protection + Azure RBAC** whenever backing Customer-Managed Keys and Disk Encryption Sets.
- **Confidential VMs (`DCas_v5`/`ECas_v5`)** combine **AMD SEV-SNP** CPU memory encryption, **vTPM**, and **Secure Boot** so guest memory stays invisible even to the host hypervisor.
- Confidential CMK disks require a **Disk Encryption Set** (`ConfidentialVM` enabled) AND explicit **`Key Vault Crypto Service Release User`** RBAC for the **Confidential VM Orchestrator** principal — without that role, Confidential VM boot fails key release!

## Test yourself

1. You create a Key Vault Premium key and a Disk Encryption Set with `use_for_confidential_vm = true`, grant the DES Managed Identity access, and deploy a `DC2as_v5` VM — yet Confidential OS Disk provisioning fails key release. Which Microsoft platform identity and RBAC role are missing? ✅ **The `Confidential VM Orchestrator` enterprise application needs **`Key Vault Crypto Service Release User`** (and `Key Vault Reader`) on the Key Vault key.**
2. Why does Azure refuse to bind a Key Vault key to a Disk Encryption Set if `purge_protection_enabled` is `false`? ✅ **Because permanently purging a key while live disks remain encrypted with it causes immediate, irreversible data loss across every attached VM.**
3. What does AMD SEV-SNP protect that standard Server-Side Encryption (SSE) with CMK does not? ✅ **SSE + CMK encrypts data *at rest* on storage, whereas AMD SEV-SNP encrypts live guest **RAM in hardware** so the underlying cloud hypervisor cannot inspect memory pages.**

That completes the **Azure Virtual Desktop (01–07)** foundational track! Next, explore how these AVD layers are automated with [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering|Terraform Layered Landing Zones]] and [[DevOps/DevOps|CI/CD DevOps (GitHub Actions, Packer & Ansible)]].
