---
tags: [terraform, azure, security, secrets, key-vault, ephemeral, write-only, oidc, learning]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 6"
  - "Kief Morris, Infrastructure as Code, Ch. 8"
  - "Mark Tinderholt, Mastering Terraform, Ch. 2, 10, 11, 12"
  - "Robert Hafner, Terraform in Depth, Ch. 6, 8"
  - "Robert Glenn, Terraform at Scale, Ch. 2, 3"
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 6, 10"
  - "https://developer.hashicorp.com/terraform/language/values/variables#ephemeral-values"
  - "https://developer.hashicorp.com/terraform/language/resources/ephemeral/write-only"
  - "https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault"
  - "A. Rahman, C. Parnin, and L. Williams (2019). The Seven Sins: Security Smells in Infrastructure as Code Scripts. IEEE/ACM ICSE 2019. https://doi.org/10.1109/ICSE.2019.00033"
  - "A. Rahman and L. Williams (2021). Different Kind of Smells: Security Smells in Infrastructure as Code Scripts. IEEE Security & Privacy. https://doi.org/10.1109/MSEC.2021.3065190"
  - "F. L. S. Vargas et al. (2026). Security-First Evaluation of Text-to-Terraform: Benchmarking LLMs and SLMs for Secure IaC Generation. SBSeg / arXiv:2608.02672. https://doi.org/10.48550/arXiv.2608.02672"
  - "R. Ward and B. Beyer (2014). BeyondCorp: A New Approach to Enterprise Security. ;login: The USENIX Magazine, 39(6), 6–11. https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf"
---

# 21. Secrets, Key Vault, and ephemeral Terraform

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Security, testing, and CI/CD]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|Azure serverless, App Service, and zero downtime]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest|Static analysis, native tests, and Terratest]]

> [!abstract] Abstract
> Terraform serializes every resolved input, data-source read, and computed attribute into state and plan artifacts, so credential hygiene is an architectural property rather than a display setting. Empirical studies of production infrastructure code identify hard-coded secrets as one of the Seven Sins of IaC security smells, a defect class whose blast radius propagates from a single repository into every environment that consumes its state [1], [2]. This chapter formalizes the secret exposure surface of Terraform runs and orders defenses from credential elimination through runtime injection to Terraform 1.10 ephemeral values and 1.11 write-only arguments. The central thesis is that identity-centric federation and non-persistent secret channels reduce the exposure surface to zero, whereas `sensitive = true` masks only terminal output [3], [4].

**In one sentence:** Classic Terraform writes every input, data source read, and resource attribute into state and plan files in plaintext, so real secret safety means eliminating long-lived keys with OIDC, injecting runtime secrets outside Terraform, or using Terraform 1.10 ephemeral values and 1.11 write-only arguments.

If you remember only one thing: `sensitive = true` only hides values in your terminal output, whereas state files, saved `.tfplan` files, and `terraform show -json` still store and print them unless you use ephemeral or write-only constructs.

> [!info] New to Terraform secrets?
> Think of `terraform.tfstate` as a sealed shipping manifest rather than a locked safe. If you pack a spare house key inside a box and write the key's tooth pattern on the manifest, covering the box in black marker (`sensitive = true`) still leaves the pattern printed in plain sight for anyone who reads the manifest.

```mermaid
flowchart LR
    S["Secret requirement<br/>(DB password, API token, TLS key)"] --> T1["Tier 1: Eliminate<br/>(OIDC federation + Managed Identity)"]
    T1 --> T2["Tier 2: Runtime injection<br/>(AKS CSI + App Service references)"]
    T2 --> T3["Tier 3: Non-persistent Terraform<br/>(ephemeral values + write-only *_wo)"]
    T3 --> T4["Tier 4: Encrypted fallback<br/>(Key Vault data source, SOPS, env vars)"]
    T4 --> A["Persisted artifacts<br/>(terraform.tfstate, .tfplan, logs)"]
```

*Figure 1: Four-tier secret defense hierarchy ordered from credential elimination to encrypted fallback; only the upper tiers keep secret material out of persisted Terraform artifacts.*

## 1. Brikman's three classes of secrets

Before selecting a storage mechanism, every secret in an infrastructure estate must be classified by its owner and reversibility requirement. Brikman Ch. 6 divides secrets into three distinct classes, and assigning a secret to the wrong class produces either operational leakage or application-layer damage. Empirical analyses of real infrastructure scripts show that hard-coded credentials recur across repositories and are frequently amplified by insecure defaults in shared modules [1], [2].

*Table 1: Three secret classes, their protection requirements, and the corresponding Azure and Terraform mechanisms.*

| Secret class | Examples | Required protection | Azure and Terraform fit |
|---|---|---|---|
| **Infrastructure secrets** | Database passwords, API tokens, TLS private keys, storage keys | Reversible encryption at rest and in transit, plus audit logs and rotation | Azure Key Vault, OIDC federation, Managed Identity, SOPS (Secrets OPerationS) with Key Vault keys |
| **Customer secrets** | End-user passwords, personally identifiable information (PII), protected health data | One-way salted cryptographic hashing (bcrypt or Argon2) in application databases | Handled by application code or Microsoft Entra External ID, never stored in Terraform |
| **Personal secrets** | Developer SSH keys, GPG signing keys, personal access tokens (PATs) | Encrypted personal password or secret manager on the operator workstation | Injected via environment variables or Azure CLI sessions during sandbox work |

Never hardcode any of these three classes inside `.tf` or committed `.tfvars` files. Every process on a developer laptop, build agent, or Git mirror can read plaintext files in a repository, and removing a secret from Git history requires rewriting commits and rotating every leaked credential. Static gates such as Checkov and Trivy are commonly used to catch these smells before merge, because a secret committed once remains exposed in every clone even after deletion [3].

> [!question]- Think first: A customer-facing app stores hashed user passwords in Azure SQL, while your Terraform module manages the SQL administrator password. Which secret classes are these, and where does each belong?
> **Solution:** Hashed end-user passwords are customer secrets, owned by application code or Entra External ID and never stored in Terraform. The SQL administrator password is an infrastructure secret kept in Key Vault or injected through ephemeral and write-only values.

## 2. The plaintext state and plan threat model

Understanding why secrets leak requires separating terminal display from artifact persistence. Whenever Terraform creates a managed resource or reads a `data` source, the engine serializes the resulting JSON attributes into `terraform.tfstate` and into any saved plan file created by `terraform plan -out=tfplan`.

That behavior catches almost every newcomer. You can pass a database password through `TF_VAR_db_password`, fetch a certificate through `data "azurerm_key_vault_secret"`, or generate a string with `random_password`, and the resulting value still lands in plaintext inside state JSON and `tfplan`. Static analyses of Terraform repositories document that missing encryption and hard-coded credentials are two of the most persistent security smells precisely because pen-and-paper review cannot see into the state graph [2].

Figure 2 compares legacy secret persistence paths with the ephemeral write-only path.

```mermaid
flowchart LR
    A["Secret input<br/>(TF_VAR, data source, random_password)"] --> B["Legacy resource argument<br/>(value = var.secret)"]
    B --> C["Saved .tfplan binary<br/>(plaintext JSON inside)"]
    B --> D["terraform.tfstate<br/>(plaintext JSON in Blob)"]
    E["ephemeral resource or variable<br/>(TF 1.10+)"] --> F["Write-only argument<br/>(value_wo + value_wo_version, TF 1.11+)"]
    F --> G["Azure Key Vault API<br/>(secret stored remotely)"]
    F -.->|"omitted from state and plan"| H["State shows value_wo = null"]
```

*Figure 2: Persistence paths for legacy secret arguments compared with the non-persistent path of ephemeral resources feeding write-only arguments.*

Formally, the exposure surface of a secret $s$ across a Terraform run is the count of persisted artifacts that retain its plaintext value:

$$
\mathcal{E}(s) = \mathbf{1}_{\text{state}}(s) + \mathbf{1}_{\text{plan}}(s) + \mathbf{1}_{\text{log}}(s)
$$

where $\mathcal{E}(s) \in \{0,1,2,3\}$ is the artifact exposure count, $\mathbf{1}_{\text{state}}$, $\mathbf{1}_{\text{plan}}$, and $\mathbf{1}_{\text{log}}$ are indicators for plaintext presence in `terraform.tfstate`, saved `.tfplan` binaries, and CLI or CI logs. Non-persistence requires $\mathcal{E}(s) = 0$, and `sensitive = true` alters only the display behavior of logs, leaving $\mathbf{1}_{\text{state}}$ and $\mathbf{1}_{\text{plan}}$ unchanged.

Marking a variable or output with `sensitive = true` does not encrypt or omit the value. Terraform sets a display flag so CLI plan and apply logs print `(sensitive value)` instead of the raw string, and the `sensitive()` and `nonsensitive()` functions simply toggle that flag while propagating sensitivity through derived expressions.

> [!question]- Think first: A variable marked `sensitive = true` feeds a resource argument, and CI runs `terraform output -json`. What still exposes the plaintext, and what does the flag actually change?
> **Solution:** The flag only masks CLI plan, apply, and output display. The raw value still lives in `terraform.tfstate`, saved `.tfplan` files, and `terraform show -json` or `terraform state pull` output, so treat every one of those artifacts as a secret store.

**Bad:** You read a Key Vault secret with a `data` block, mark the output `sensitive = true`, and assume the secret never leaves Azure.

**Good:** You recognize that any `data` block or standard `resource` attribute persists in state, so you either keep Terraform out of the data path or use `ephemeral` and write-only arguments.

> [!warning] Exam and production trap
> `sensitive = true` only masks console output during `plan`, `apply`, and `output`. Running `terraform output -json`, `terraform show -json tfplan`, or `terraform state pull` prints every sensitive value in plaintext, and child modules that return sensitive values require the root output to declare `sensitive = true` as well.

## 3. The four-tier secrets hierarchy

To keep secrets out of Git, pipelines, and state files, organize the Azure Terraform architecture around four tiers ranked from strongest to fallback (see Figure 1). Each secret requirement should be solved at the highest tier the platform supports, because moving down the hierarchy increases the number of persisted artifacts that can retain plaintext.

Figure 3 shows the four-tier secrets hierarchy and its shrinking persistence surface.

```mermaid
flowchart TD
    T1["Tier 1: Eliminate secrets<br/>OIDC Workload Identity Federation + Managed Identity"]
    T2["Tier 2: Platform runtime injection<br/>AKS Key Vault CSI + App Service Key Vault references"]
    T3["Tier 3: Ephemeral and write-only Terraform<br/>TF 1.10 ephemeral blocks + TF 1.11 *_wo arguments"]
    T4["Tier 4: Encrypted stores and files<br/>Key Vault data sources, SOPS + key management (KMS), env vars"]
    T1 --> T2 --> T3 --> T4
```

*Figure 3: The four-tier secrets hierarchy, where each tier reduces the number of persisted artifacts carrying plaintext secret material.*

### Tier 1: Eliminate secrets with OIDC and Managed Identity

The best secret is a secret that never exists. Instead of storing long-lived `ARM_CLIENT_SECRET` strings inside GitHub Actions or Azure DevOps, federate your CI runner with Microsoft Entra ID using **OpenID Connect (OIDC)** as covered in [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth|Theme 1, Azure authentication]]. This pattern mirrors the BeyondCorp shift from implicit perimeter trust to identity- and context-verified access, applied here to machine workloads rather than human users [4].

During a pipeline run, the CI provider mints a short-lived signed JSON Web Token (JWT), and Entra ID exchanges it for an Azure access token only if the token's `sub` claim matches your repository, branch, or protected environment condition. Never configure an unconstrained federated trust without subject conditions, because authentication without scoped authorization lets any workflow on the identity provider assume your deployment role.

Inside Azure, deployed workloads follow the same zero-secret rule through `azurerm_user_assigned_identity`. VMs, VM Scale Sets, AKS pods via `azurerm_federated_identity_credential`, and Function Apps authenticate to Key Vault, Storage, and Azure SQL using Entra tokens rather than embedded passwords or connection strings.

### Tier 2: Inject secrets at runtime outside Terraform

Morris Ch. 8 and Hafner Ch. 8 converge on a crucial architectural rule: Terraform should provision the Key Vault and the role-based access control (RBAC) role assignment, while the compute platform fetches secret values directly at boot or runtime. When workloads pull secrets themselves, Terraform never reads or stores the secret payload.

- **Azure Kubernetes Service (AKS) workloads:** Enable `key_vault_secrets_provider` on the cluster and deploy a `SecretProviderClass` for the Secrets Store Container Storage Interface (CSI) driver with Workload Identity, as built in [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Theme 5, AKS with Terraform]].
- **App Service and Function Apps:** Pass `@Microsoft.KeyVault(VaultName=...;SecretName=...)` in `app_settings` and assign `Key Vault Secrets User` to the app's user-assigned managed identity, as built in [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|Theme 5, Serverless and App Service]].

Because Terraform only passes the vault and secret names as plain strings, state contains zero secret material. Keep in mind that `@Microsoft.KeyVault(...)` syntax without the matching `azurerm_role_assignment` silently fails to resolve at runtime.

### Tier 3: Ephemeral values (TF 1.10) and write-only arguments (TF 1.11)

Sometimes Terraform must generate, seed, or pass a secret during provisioning—for example, setting an initial database administrator password or seeding a Key Vault secret without leaving a copy in `terraform.tfstate`. Modern Terraform solves this two-part problem with **ephemeral values** (1.10) and **write-only arguments** (1.11).

Terraform 1.10 adds three ephemeral constructs that exist solely in memory during a run and never touch disk:

- **`ephemeral "<type>" "<name>"` blocks:** A third resource mode alongside `resource` and `data` that opens temporary credentials, generates passwords, or leases tokens during plan and apply, then closes them when the step finishes.
- **`variable "<name>" { ephemeral = true }`:** Accepts temporary values such as short-lived tokens without writing them to plan or state files.
- **`output "<name>" { ephemeral = true }`:** Passes temporary values from a child module up to a parent module, and is forbidden on root modules because root outputs persist in state.

Terraform enforces one strict boundary called the **Golden Rule of Ephemerality**: an ephemeral value can never flow into a persisted state attribute. You may reference ephemeral values only in other ephemeral resources, `locals`, `provider` blocks, `provisioner` and `connection` blocks, child ephemeral variables or outputs, and write-only arguments (plus `ephemeralasnull()` when stripping an ephemeral value safely).

Terraform 1.11 supplies the missing half: **write-only arguments**, named with a `_wo` suffix alongside a companion `_wo_version` integer. When you pass an ephemeral value into `value_wo` on `azurerm_key_vault_secret`, Terraform transmits the secret to the Azure API during `apply` and immediately discards it, recording `value_wo = null` in state and plan files. Together, these constructs force $\mathcal{E}(s) = 0$ for the seeded secret because neither $\mathbf{1}_{\text{state}}$ nor $\mathbf{1}_{\text{plan}}$ can become one.

Because Terraform never saves the old `value_wo` string in state, it cannot diff the secret value directly to detect rotation. Instead, you trigger an intentional secret update by incrementing `value_wo_version` from `1` to `2` whenever you want Terraform to write a fresh secret to Azure.

> [!question]- Think first: You seed a Key Vault secret through `value_wo` plus `value_wo_version = 1`, then change the generated ephemeral password in code. Why does the plan show no change, and how do you force the rotation?
> **Solution:** Terraform records `value_wo = null` in state, so it cannot compare the new ephemeral value with the old secret. Increment `value_wo_version` to `2` (or higher) to signal an intentional write, then inspect the plan before applying.

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 4.23.0"
    }
    random = {
      source  = "hashicorp/random"
      version = ">= 3.7.0"
    }
  }
}

provider "azurerm" {
  subscription_id = var.subscription_id

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Target Azure subscription ID for the workload."
}

variable "secret_version" {
  type        = number
  description = "Increment this integer to rotate the write-only Key Vault secret."
  default     = 1
}

ephemeral "random_password" "db_admin" {
  length           = 32
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

data "azurerm_key_vault" "core" {
  name                = "kv-app-prod-euwe-01"
  resource_group_name = "rg-app-prod-euwe"
}

resource "azurerm_key_vault_secret" "db_admin" {
  name             = "sql-admin-password"
  key_vault_id     = data.azurerm_key_vault.core.id
  value_wo         = ephemeral.random_password.db_admin.result
  value_wo_version = var.secret_version
}
```

> [!tip] Expert corner
> Notice the contrast with legacy `random_password`: a standard `resource "random_password"` persists `result` and `bcrypt_hash` in state forever, whereas `ephemeral "random_password"` generates a fresh value when paired with `value_wo` and leaves `value_wo = null` in `terraform.tfstate`. When you intentionally rotate, bump `secret_version` and inspect the plan before applying.

When passing temporary tokens or generated secrets across child modules, declare `ephemeral = true` on both the child input variable and child output, and use `ephemeralasnull()` whenever an optional expression needs to strip an ephemeral value safely before entering a non-ephemeral structure:

```hcl
variable "bootstrap_token" {
  type        = string
  description = "Short-lived token passed from an ephemeral resource in the caller."
  ephemeral   = true
  sensitive   = true
}

output "derived_header" {
  value       = "Bearer ${var.bootstrap_token}"
  description = "Ephemeral child-module output that never persists to state."
  ephemeral   = true
  sensitive   = true
}
```

### Tier 4: Secret managers, SOPS, and environment variables

When older modules or third-party providers lack `_wo` support, fall back deliberately to Brikman Ch. 6's storage comparison. Each mechanism trades auditability and rotation ease against workflow simplicity, and each retains its own artifact exposure profile shown in Table 2.

*Table 2: Fallback secret storage mechanisms compared by Git hygiene, versioning, auditability, and state leak risk.*

| Mechanism | Plaintext out of Git | Versioned with code | Per-secret audit and rotation | State leak risk |
|---|---|---|---|---|
| **Environment variables (`TF_VAR_*`)** | Yes | No | No central audit or rotation | Yes, if assigned to persisted resource args |
| **Encrypted files (SOPS + Key Vault key)** | Yes | Yes | Key-level audit only; rotation requires re-encrypting files | Yes, if decrypted into persisted resource args |
| **Central store (Azure Key Vault)** | Yes | No (values live outside Git) | Full per-secret RBAC, versioning, and Log Analytics audit | Yes if read via `data`, zero if injected at runtime or `_wo` |
| **Orchestrator variables (CI secrets)** | Yes | No | Platform-scoped audit; painful rotation across hundreds of repos | Yes, if assigned to persisted resource args |

For SOPS in Azure, encrypt a YAML or JSON secrets file using an Azure Key Vault cryptographic key (`--azure-kv`), commit the ciphertext file to Git, and decrypt it only inside CI or a sandbox via short-lived Entra ID credentials. Avoid storing long-lived provider keys in orchestrator secret variables across dozens of projects, because mass rotation during an incident becomes slow and error-prone.

## 4. Production RBAC Key Vault in `azurerm ~> 4.0`

Teaching books frequently disable safety controls in lab chapters, and Mastering Ch. 10 warns that lab-grade Key Vault settings must be tightened before production. In `azurerm ~> 4.0`, a production Key Vault requires **Azure RBAC authorization**, **purge protection**, **soft delete**, **private networking**, and explicit **role assignments**.

```hcl
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "prod" {
  name                          = "kv-app-prod-euwe-01"
  location                      = var.location
  resource_group_name           = var.resource_group_name
  tenant_id                     = data.azurerm_client_config.current.tenant_id
  sku_name                      = "standard"
  soft_delete_retention_days    = 90
  purge_protection_enabled      = true
  rbac_authorization_enabled    = true
  public_network_access_enabled = false

  network_acls {
    default_action = "Deny"
    bypass         = "AzureServices"
  }

  tags = var.tags
}

resource "azurerm_role_assignment" "app_secrets_user" {
  scope                = azurerm_key_vault.prod.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}

resource "azurerm_private_endpoint" "key_vault" {
  name                = "pe-kv-app-prod-euwe-01"
  location            = var.location
  resource_group_name = var.resource_group_name
  subnet_id           = var.private_endpoints_subnet_id

  private_service_connection {
    name                           = "psc-kv-app-prod-euwe-01"
    private_connection_resource_id = azurerm_key_vault.prod.id
    subresource_names              = ["vault"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "pdzg-key-vault"
    private_dns_zone_ids = [var.key_vault_private_dns_zone_id]
  }
}
```

Four rules govern this configuration in production:

1. **Use `rbac_authorization_enabled = true` in `azurerm ~> 4.0`.** Provider 3.x named this argument `enable_rbac_authorization`, which 4.0 replaced. Never mix `azurerm_key_vault_access_policy` blocks on an RBAC-enabled vault.
2. **Remember the Key Vault data-plane race.** A newly created Key Vault grants its creator zero data-plane permissions to read or write secrets. If Terraform itself seeds a secret into a brand-new vault, add `depends_on = [azurerm_role_assignment.<name>]` on the secret resource itself (referencing the assignment that grants the pipeline principal `Key Vault Secrets Officer`), because Terraform sees no attribute reference between a role assignment and a secret resource.
3. **Keep `purge_protection_enabled = true` in production.** Without purge protection, anyone with delete permissions can permanently wipe a soft-deleted vault and destroy encryption keys immediately; note that once enabled, purge protection cannot be disabled on that vault.
4. **Watch private-endpoint reachability for runners.** Setting `public_network_access_enabled = false` blocks public internet runners from writing secrets or checking drift unless your CI agents sit inside a peered virtual network or use self-hosted private runners.

**Bad:** You deploy a Key Vault with `purge_protection_enabled = false`, `public_network_access_enabled = true`, and legacy access policies shared across applications.

**Good:** You enable `rbac_authorization_enabled = true` and `purge_protection_enabled = true`, disable public network access behind a Private Endpoint, and grant scoped `Key Vault Secrets User` RBAC roles per workload identity.

> [!question]- Think first: An RBAC-enabled Key Vault and its first `azurerm_key_vault_secret` apply in the same run, and the secret write fails with HTTP 403 even though the config declares an `azurerm_role_assignment`. What is the fix?
> **Solution:** A brand-new vault grants its creator no data-plane rights, and Terraform sees no attribute link between the role assignment and the secret resource. Add `depends_on = [azurerm_role_assignment.<name>]` on the secret so the grant completes first, and allow for RBAC propagation delay.

## 5. Securing state files and saved plans

Because legacy resources, TLS private keys, and outputs can still leave sensitive material in state, treat your remote state backend and saved `.tfplan` artifacts as Tier-0 secret stores. As Brikman Ch. 6 and Hafner Ch. 6 emphasize, losing control of a state file exposes both your entire architecture inventory and any plaintext attributes inside it. The same environmental exposure logic that motivates centralized secret stores applies to the artifacts that Terraform writes automatically [2].

*Table 3: Persisted Terraform artifacts, their threat model, and required Azure controls.*

| Artifact | Threat | Required Azure control |
|---|---|---|
| **Remote state (`backend "azurerm"`)** | Unauthorized Blob read leaks secrets and full estate topology; accidental delete strands resources | Set `use_azuread_auth = true` and `use_oidc = true`, disable storage shared access keys (`shared_access_key_enabled = false`), restrict access with Private Endpoints and container-scoped `Storage Blob Data Contributor`, and enable Blob versioning and soft delete |
| **Saved plan files (`-out=tfplan`)** | Contains proposed resource attributes and sensitive inputs in plaintext until applied | Never commit `.tfplan` files, never name them ending in `.tf`, store CI plan artifacts with short expiration and strict workflow ACLs, and apply or discard promptly |
| **Debug logs (`TF_LOG=TRACE`)** | Streams HTTP payloads, headers, and computed values | Never enable `TF_LOG=TRACE` by default in shared CI logs; redact tokens and secrets before attaching logs to bug reports |

Configure the remote backend with Entra ID authentication and OIDC so your state storage account never relies on static shared access keys:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-euwe"
    storage_account_name = "sttfstateprodeuwe01"
    container_name       = "tfstate"
    key                  = "app-prod.tfstate"
    use_azuread_auth     = true
    use_oidc             = true
  }
}
```

In your bootstrap root, disable shared key access (`shared_access_key_enabled = false`) and enable Blob versioning and soft delete on the state storage account, so every state access goes through Entra RBAC and accidental overwrites remain recoverable.

If your organization uses **OpenTofu (1.7+)** instead of HashiCorp Terraform, you can add a client-side `encryption {}` block inside `terraform {}` backed by Azure Key Vault keys so state and plan payloads are encrypted before leaving the runner, as explored in [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu|Theme 7, OpenTofu and provider internals]]. HashiCorp Terraform itself relies on backend encryption at rest and strict RBAC rather than built-in client-side state encryption.

## Key takeaways

- Classify every secret as an infrastructure secret (reversible encryption), customer secret (one-way salted hash), or personal secret (personal manager) before choosing a tool.
- `sensitive = true` masks CLI output only; `terraform.tfstate`, saved `.tfplan` files, and `terraform show -json` still store and print non-ephemeral values in plaintext.
- Follow the four-tier hierarchy: eliminate credentials with OIDC and Managed Identity first, inject secrets at runtime via AKS CSI or App Service Key Vault references second, use Terraform 1.10 `ephemeral` plus 1.11 write-only (`*_wo`) arguments third, and fall back to encrypted SOPS or Key Vault data sources fourth.
- Ephemeral values never touch persisted state attributes, and write-only arguments such as `value_wo` discard secrets immediately after calling the Azure API while using `value_wo_version` to drive intentional rotation.
- Configure production `azurerm ~> 4.0` Key Vaults with `rbac_authorization_enabled = true`, `purge_protection_enabled = true`, `public_network_access_enabled = false`, Private Endpoints, and scoped RBAC role assignments.
- Protect `backend "azurerm"` with Entra ID (`use_azuread_auth = true`, `use_oidc = true`), disabled storage account keys, Blob versioning, Private Endpoints, and strict controls over saved `.tfplan` artifacts.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** (or **6/7** / **6/8**) cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A teammate marks `db_password` as `sensitive = true` and passes it to `azurerm_mssql_server.administrator_login_password`. Which artifacts still hold the plaintext, and what exactly does the flag protect?

> [!success]- Show solution
> `terraform.tfstate`, any saved `.tfplan` binary, and JSON output from `terraform show -json` or `terraform state pull`. The flag only masks the CLI diff and log display with `(sensitive value)`.

### Question 2

A Function App reads `@Microsoft.KeyVault(VaultName=kv-app-prod-euwe-01;SecretName=api-key)`, the apply succeeds, and the app crashes on startup because the setting will not resolve. What two things do you verify?

> [!success]- Show solution
> That the app's managed identity has `Key Vault Secrets User` (or equivalent data-plane RBAC) on the vault, and that the vault stays reachable from the app when public network access is disabled.

### Question 3

You rotate the ephemeral password that feeds `value_wo`, yet `terraform plan` reports `No changes` for the secret. Why, and what makes Terraform write the new value?

> [!success]- Show solution
> Terraform stores `value_wo = null` and cannot diff the previous secret, so a changed ephemeral value alone is invisible. Incrementing `value_wo_version` signals the intentional update that pushes a fresh secret to Azure.

### Question 4

A root module declares `output "token" { value = var.bootstrap_token; ephemeral = true }` and Terraform refuses to run. Why, and where is `ephemeral = true` allowed?

> [!success]- Show solution
> Root outputs persist in `terraform.tfstate`, which violates the Golden Rule of Ephemerality. Ephemeral outputs are allowed only between child and parent modules, never at the root module.

### Question 5

An apply creates an RBAC-enabled vault plus its first secret in parallel, and the secret write returns 403 while the role assignment exists. What is missing from the configuration?

> [!success]- Show solution
> An explicit dependency. Add `depends_on = [azurerm_role_assignment.<name>]` on the secret resource, because Terraform otherwise creates both in parallel and the fresh vault grants no data-plane access until RBAC propagates.

### Question 6

Why does a hardened `backend "azurerm"` set `use_azuread_auth = true`, `use_oidc = true`, and disable storage shared access keys?

> [!success]- Show solution
> Shared access keys grant broad, non-expiring account access and leak easily through logs or shell history. Entra ID plus OIDC provides short-lived, container-scoped RBAC with an audit trail for every state read and write.

## References

1. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). https://doi.org/10.1109/ICSE.2019.00033
2. A. Rahman and L. Williams (2021). *Different Kind of Smells: Security Smells in Infrastructure as Code Scripts.* IEEE Security & Privacy. https://doi.org/10.1109/MSEC.2021.3065190
3. F. L. S. Vargas et al. (2026). *Security-First Evaluation of Text-to-Terraform: Benchmarking LLMs and SLMs for Secure IaC Generation.* SBSeg / arXiv:2608.02672. https://doi.org/10.48550/arXiv.2608.02672
4. R. Ward and B. Beyer (2014). *BeyondCorp: A New Approach to Enterprise Security.* ;login: The USENIX Magazine, 39(6), 6–11. https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf

**Next chapter:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest|Static analysis, native tests, and Terratest]] builds a layered verification pipeline around your hardened Azure modules, from offline linters and native `mock_provider` tests to real Go Terratest suites.
