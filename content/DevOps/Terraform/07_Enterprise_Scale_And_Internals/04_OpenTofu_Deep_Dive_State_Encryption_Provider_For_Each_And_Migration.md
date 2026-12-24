---
tags: [opentofu, terraform, state-encryption, provider-for-each, oci, migration, iac, devops, learning, theme-7]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Robert Hafner, Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu (Manning, 2025), Ch. 1 (history and OpenTofu) and Ch. 10 (advanced topics and .tofu files)"
  - "Yevgeniy Brikman, Terraform: Up and Running (O'Reilly, 3rd ed., 2022)"
  - "OpenTofu Documentation: https://opentofu.org/docs/"
  - "OpenTofu State Encryption Documentation: https://opentofu.org/docs/language/state/encryption/"
  - "D. L. Parnas (1972). On the Criteria to Be Used in Decomposing Systems into Modules. Communications of the ACM 15(12), 1053–1058. https://doi.org/10.1145/361598.361623"
  - "A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). A Systematic Mapping Study of Infrastructure as Code Research. Information and Software Technology / arXiv:1807.04872. https://arxiv.org/abs/1807.04872"
---

# 04. OpenTofu deep dive: client-side state encryption, provider for_each, OCI registries, and migration

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 7 — Enterprise Scale and Internals|Theme 7 — Enterprise Scale and Internals]] · Prev: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/03_Building_Custom_Providers_With_Plugin_Framework_And_Protocol_V6|03 — Building custom providers with Terraform Plugin Framework and Protocol v6]] · Next: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/05_Terraform_Enterprise_FDO_Agents_No_Code_And_Dynamic_Credentials|05 — Terraform Enterprise FDO, agents, no-code, and dynamic credentials]]

> [!abstract] Abstract
> OpenTofu is the MPL-2.0, Linux Foundation–governed fork of Terraform 1.5 that has since evolved a distinct roadmap: client-side state and plan encryption, early evaluation, dynamic provider iteration, OCI registries, and ephemeral values. IaC research establishes that state artifacts are simultaneously the system of record and a high-value secret store, so encrypting them at the client boundary addresses a structural risk rather than a configuration detail [5]. Parnas's criterion for information hiding implies that engine-level features which keep secrets out of stored artifacts—write-only attributes, ephemeral values, fallback key rotation—reduce coupling between infrastructure code and secrecy policy [4]. This chapter examines OpenTofu 1.6 through 1.11, the envelope-encryption architecture, dynamic `provider` blocks with `for_each`, registry independence, `.tofu` shadowing, and a zero-downtime migration runbook from Terraform [1], [2].

**In one sentence:** OpenTofu is a drop-in, MPL-2.0-governed engine whose differentiating features—client-side envelope encryption of state and plan, early evaluation, `for_each` on provider blocks, OCI modules, and ephemeral/write-only values—let teams harden the state boundary and remove static multi-region boilerplate without rewriting HCL.

**If you remember only one thing:** state encryption is **client-side**, so the KEK must be available wherever `plan` or `apply` runs, and during a cutover or key rotation you keep the **old** key in `fallback` until every state object has been rewritten under the new key.

> [!info] New to OpenTofu?
> Think of Terraform's state file as a safe full of spare house keys that historically sat unlocked on the front porch. OpenTofu's encryption wraps that safe in a second lock that only you hold: the cloud backend stores an unreadable box, and your Key Vault or passphrase unlocks the data key inside your own process, never on the backend.

## 1. Governance, registry independence, and the OpenTofu timeline

Terraform changed its license to the Business Source License 1.1 in August 2023, which prompted the community fork OpenTofu under the Linux Foundation with MPL-2.0 licensing and an open RFC and steering-committee process. The fork tracks Terraform's HCL dialect and provider protocol so existing providers and modules work unchanged, while its own releases add features that are not planned upstream. OpenTofu maintains an independent registry at `registry.opentofu.org` that mirrors community and verified providers and modules; providers that speak Protocol v6—including the ones built in the previous chapter—work identically under both engines.

OpenTofu versions are aligned with Terraform through 1.6 and diverge functionally from 1.7 onward [3]. Each release after 1.6 added one flagship capability that changes architecture decisions rather than syntax sugar, summarized in Table 1.

*Table 1: Terraform 1.10–1.14+ versus OpenTofu 1.6–1.11 feature comparison.*

| Capability | Terraform 1.10–1.14+ | OpenTofu 1.6 | OpenTofu 1.7–1.11 |
|---|---|---|---|
| Core HCL, modules, state, providers | Supported | Compatible with 1.5–1.6 | Supported |
| License and governance | BSL 1.1 (HashiCorp) | MPL-2.0, Linux Foundation | MPL-2.0, Linux Foundation |
| Registry | `registry.terraform.io` | `registry.opentofu.org` mirror | Independent registry |
| Client-side state encryption | Not available (relies on backend SSE) | No | Yes (1.7+: state, plan, remote state) |
| Early evaluation of `var`/`local` in `backend`/`module` | Not available | No | Yes (1.8+) |
| `for_each` on `provider` blocks | No | No | Yes (1.9+) |
| OCI registry modules/providers | No | No | Yes (1.10+) |
| S3 native state locking (`use_lockfile`) | Yes (1.10+) | No | Yes (1.10+) |
| Ephemeral values and write-only attributes | Write-only (1.11), ephemeral (1.10) | No | Yes (1.11: ephemeral + write-only) |
| `.tofu` file precedence over `.tf` | Not applicable | No | Yes (1.8+) |
| Stacks / HCP-only features | HCP Terraform / Terraform Enterprise | No | No [7] |

The version cadence is worth memorizing for migration planning: 1.6 established compatibility, 1.7 (May 2024) shipped encryption, 1.8 (July 2024) shipped early evaluation and `.tofu` shadowing, 1.9 (January 2025) shipped dynamic provider `for_each`, 1.10 (June 2025) shipped OCI registries and native S3 state locking, and 1.11 (December 2025) shipped ephemeral values and write-only attributes.

## 2. Client-side state and plan encryption (OpenTofu 1.7+)

State files contain resource identifiers, outputs, and often credentials in plaintext attributes, which is why remote backends historically depended on server-side encryption at rest. OpenTofu 1.7 adds an `encryption {}` block in the `terraform {}` configuration that encrypts state before it leaves the engine and decrypts it after reading it from the backend, using **envelope encryption**: a key-encryption key (KEK) held by an external KMS or derived from a passphrase wraps a randomly generated data-encryption key (DEK), and the DEK encrypts the payload with AES-GCM authenticated encryption. The formal relationship is straightforward:

$$C_{\text{payload}} = \text{AES-GCM}(K_{\text{DEK}}, P) \quad \text{and} \quad K_{\text{DEK}}^{\text{wrapped}} = \text{Wrap}(K_{\text{KEK}}, K_{\text{DEK}})$$

Here $P$ is the plaintext state or plan, $K_{\text{DEK}}$ is a per-method data key, $K_{\text{KEK}}$ is the master key that never leaves the KMS, and $C_{\text{payload}}$ is the ciphertext stored by the backend. Rotation only re-wraps or re-encrypts under a new DEK; the KEK identity is referenced by key name or key ID rather than embedded in state.

```mermaid
flowchart LR
    CFG["OpenTofu configuration<br/>(terraform encryption block)"] --> ENG["OpenTofu process<br/>(plan or apply)"]
    ENG -->|"Request DEK wrap/unwrap"| KMS["KEK backend<br/>(Azure Key Vault, AWS KMS, GCP KMS, OpenBao)"]
    KMS -->|"Wrapped DEK"| ENG
    ENG -->|"AES-GCM encrypt state and plan"| BE["Remote backend<br/>(S3, Azure Blob, GCS)"]
    BE -->|"Ciphertext only"| ENG
    ENG -->|"Fallback key list on rotate"| KMS
```

*Figure 1: Envelope encryption flow for OpenTofu state and plan files with external KEK providers and fallback rotation.*

A production configuration enables the `state`, `plan`, and `remote_state_data_sources` methods, uses an external key provider, and keeps the key name in a variable so environments point at different vaults.

```hcl
terraform {
  backend "s3" {
    bucket = "acme-tfstate-prod"
    key    = "network/terraform.tfstate"
    region = "eu-west-1"
    # Add use_lockfile = true on OpenTofu 1.10+ for native S3 state locking.
  }

  encryption {
    key_provider "azure_vault" "kek" {
      vault_uri = var.vault_uri
      key_name  = var.key_name
    }

    method "aes_gcm" "default" {
      keys = key_provider.azure_vault.kek
    }

    state {
      method   = method.aes_gcm.default
      enforced = true
    }

    plan {
      method   = method.aes_gcm.default
      enforced = true
    }

    remote_state_data_sources {
      default {
        method = method.aes_gcm.default
      }
    }
  }
}
```

The `enforced = true` flag rejects other methods or unencrypted payloads, which prevents a misconfigured pipeline from silently writing plaintext. For local development or air-gapped environments a `pbkdf2` key provider derives a KEK from a passphrase and salt; it is useful for tests but weaker than a KMS because the passphrase must be supplied through `TF_ENCRYPTION_PBKDF2_PASSPHRASE` or an interactive prompt rather than stored in code.

*Table 2: OpenTofu encryption key provider comparison.*

| Key provider | Key material location | Rotation model | Best fit |
|---|---|---|---|
| `azure_vault` | Azure Key Vault key | New key version plus fallback | Azure-native enterprises |
| `aws_kms` | AWS KMS symmetric key | Re-encrypt with new key ARN | AWS accounts and landing zones |
| `gcp_kms` | GCP Cloud KMS key ring | New key version | GCP workloads |
| `openbao` | OpenBao Transit engine | Rewrap via Transit key rotation | Self-hosted and multi-cloud |
| `pbkdf2` | Passphrase plus salt in environment | New salt and passphrase | Local tests and offline demos |

### Zero-downtime key rotation and unencrypted migration

Rotating a KEK or moving from unencrypted state to encrypted state requires two phases because state objects already stored under the backend carry the old encoding. OpenTofu solves this with `fallback` blocks: the primary method decrypts new data, and fallback methods are tried in order when a state object was written with a previous key or with no encryption at all.

```hcl
encryption {
  key_provider "aws_kms" "new" {
    kms_key_id = var.new_kms_key_arn
  }
  method "aes_gcm" "new" {
    keys = key_provider.aws_kms.new
  }
  method "unencrypted" "legacy" {}

  state {
    method   = method.aes_gcm.new
    enforced = true
    fallback {
      method = method.unencrypted.legacy
    }
  }
  plan {
    method   = method.aes_gcm.new
    enforced = true
  }
}
```

After one complete `plan` and `apply` cycle rewrites every state object under the new key, remove the `fallback` block and run a second no-change plan to prove no plaintext objects remain. Leaving `fallback` in place permanently defeats the `enforced` guarantee because an attacker who can replace the state object can also supply plaintext that the fallback decryptor accepts.

```hcl
# Bad: permanent unencrypted fallback after cutover
fallback { method = method.unencrypted.legacy }  # never removed

# Good: temporary fallback during cutover, removed after verifying a clean apply
# 1. add fallback unencrypted -> plan/apply
# 2. delete fallback -> plan/apply (no changes expected)
```

> [!warning] Production / exam trap
> OpenTofu encryption protects state and plan **at rest in the backend and on disk**, not from anyone who can run code with your KMS credentials. Do not log decrypted state with debug flags or wrap `tofu show -json` output into a shared artifact store without the same access controls. Key rotation and access control remain complementary, not substitutable.

The `remote_state_data_sources` method covers outputs pulled by `terraform_remote_state` data sources. Without it, a consuming stack reads the producer's encrypted state directly and fails to decode it, which is why encryption configuration should travel as a shared module or template across every stack in the estate.

> [!question]- Think first: a pipeline rotates the KMS key and immediately removes the old key provider. The next `plan` fails with a "no method could decrypt state" error. What did it miss?
> **Solution:** Existing state objects were still wrapped by the old key. Rotation requires writing the new key as primary, keeping the old key as a `fallback`, running an apply that rewrites state, and only then removing the fallback.

## 3. Early evaluation (OpenTofu 1.8+)

Terraform traditionally requires `backend` and `encryption` blocks to use only literal values or variables supplied via `-backend-config`, because these blocks are evaluated before variables and locals exist. That forces teams to duplicate bucket names, key prefixes, and vault URIs in `.tfbackend` files and CI flags. OpenTofu 1.8 introduces **early evaluation**, which computes `var.*` and `local.*` references usable in `backend`, `encryption`, and `module.source` blocks before the main evaluation phase.

```hcl
# Bad: duplicated values across backend file and variables (Terraform)
terraform {
  backend "s3" {}
}
# terraform init -backend-config="bucket=acme-tfstate-${ENV}" ...

# Good: OpenTofu 1.8+ early evaluation with one source of truth
variable "environment" { type = string }

locals {
  state_bucket = "acme-tfstate-${var.environment}"
  state_key    = "network/${var.environment}/terraform.tfstate"
}

terraform {
  backend "s3" {
    bucket = local.state_bucket
    key    = local.state_key
    region = "eu-west-1"
  }
}
```

Early evaluation also lets `encryption` blocks select vault URIs and key names per environment without duplicating modules, and lets `module` blocks compute `source` strings from locals for versioned internal registries. Constraints remain: the referenced variables and locals must be derivable without resource attributes, outputs, or data sources, and they must be known before initialization.

```hcl
# Early evaluation in module sources and encryption key selection
locals {
  module_version = "2.4.0"
  key_name       = "tofu-state-${var.environment}"
  vault_uri      = "https://acme.vault.azure.net/"
}

module "network" {
  source  = "oci://ghcr.io/acme/tofu-modules/network?tag=${local.module_version}"
  region  = var.region
}

terraform {
  encryption {
    key_provider "azure_vault" "kek" {
      vault_uri = local.vault_uri
      key_name  = local.key_name
    }
  }
}
```

The practical pattern is to centralize environment inputs in a small `env.tfvars` file and let early evaluation consume them in a single pass, instead of keeping backend and encryption settings in separate shell scripts that can drift from the directory configuration.

> [!tip] Expert corner
> Early evaluation does not make arbitrary expressions legal in `backend` blocks. Functions and references that depend on the state graph still fail at init time; keep these blocks to string interpolation over variables and locals that are fully known before `tofu init`.

Configuration authors should verify early-evaluation compatibility with `tofu init -backend=false` before wiring CI, because failures surface during initialization rather than during validation.

> [!question]- Think first: why does early evaluation matter for security, not only for convenience?
> **Solution:** It removes duplicated backend and encryption configuration from CI flags and `.tfbackend` files, so environment drift between the bucket in CI and the bucket in code cannot silently write encrypted or unencrypted state into the wrong place.

## 4. Dynamic provider iteration with `for_each` (OpenTofu 1.9+)

Multi-region and multi-account deployments traditionally copy-paste one aliased `provider` block per region and then repeat `providers = { aws = aws.us_east_1 }` on every module call or resource. OpenTofu 1.9 allows `for_each` directly on `provider` blocks, producing a map of provider instances addressed by key. Resources and modules then reference `aws.by_region[each.key]`, collapsing N static blocks into one dynamic definition.

```mermaid
flowchart TB
    V["var.regions = toset([us-east-1, eu-west-1, ap-southeast-1])"] --> P["provider aws with alias by_region<br/>for_each = var.regions"]
    P --> I1["aws.by_region[us-east-1]"]
    P --> I2["aws.by_region[eu-west-1]"]
    P --> I3["aws.by_region[ap-southeast-1]"]
    I1 --> R["resource aws_kms_key regional<br/>for_each = var.regions<br/>provider = aws.by_region[each.key]"]
    I2 --> R
    I3 --> R
```

*Figure 2: Dynamic provider fan-out from a single `for_each` provider block to regional resource instances.*

```hcl
variable "regions" {
  type    = set(string)
  default = ["us-east-1", "eu-west-1", "ap-southeast-1"]
}

provider "aws" {
  alias    = "by_region"
  for_each = var.regions
  region   = each.key
  default_tags {
    tags = { managed_by = "opentofu", region = each.key }
  }
}

resource "aws_kms_key" "regional" {
  for_each    = var.regions
  provider    = aws.by_region[each.key]
  description = "Regional state encryption key for ${each.key}"
  enable_key_rotation = true
}

module "regional_network" {
  source    = "./modules/vpc"
  for_each  = var.regions
  providers = { aws = aws.by_region[each.key] }
  cidr      = cidrsubnet("10.0.0.0/8", 8, index(tolist(var.regions), each.key))
}
```

For modules the `providers` map must contain exactly the provider configurations the module declares. Removing a region from `var.regions` destroys its provider instance and plans destruction of resources keyed by that region; this is intentional but dangerous, so protect production variables with validation and review, and never mix `count` and `for_each` on the same resource.

> [!question]- Think first: what happens to state if a region is removed from `var.regions` without `for_each` on the resource itself?
> **Solution:** The provider instance disappears, and resources still declared without `each.key` addressing move to the remaining provider or fail with an invalid provider reference. Always iterate both provider and resource/module over the same key set so removal is an explicit destroy plan.

## 5. OCI registries, ephemeral and write-only values, and `.tofu` shadowing

OpenTofu 1.10 added support for OCI registries as an alternative distribution channel for modules and provider mirrors. Artifacts are addressed with `oci://` URLs and tagged like container images, which lets organizations reuse existing supply-chain controls such as signing, scanning, and immutable digests.

```hcl
module "network" {
  source = "oci://ghcr.io/acme/tofu-modules/network?tag=2.4.0"
}
```

Ephemeral values and write-only attributes land in OpenTofu 1.11, matching the Terraform 1.10–1.11 concepts: ephemeral resources and ephemeral variables exist only during a single plan or apply run and are never persisted, and write-only attributes accept secrets without storing them in state. Combined with encryption, the practical guidance is to classify every value into one of three tiers: non-sensitive configuration, stored-but-encrypted state attributes, and ephemeral or write-only secrets that must never touch state at all.

`.tofu` shadowing lets a directory contain both `main.tf` and `main.tofu`; OpenTofu prefers the `.tofu` file while Terraform reads the `.tf` file. This enables dual-engine coexistence in shared module repositories during migration, although it also creates review risk because edits to the wrong file may be ignored by one engine.

*Table 3: OpenTofu release features and operational impact.*

| Version | Feature | Primary operational effect |
|---|---|---|
| 1.6 | Terraform 1.5–1.6 compatibility | Drop-in replacement for most configurations |
| 1.7 | State, plan, remote-state encryption | Secrets protected at rest by the client |
| 1.8 | Early evaluation | Single source of truth for `backend`, `encryption`, `module.source` |
| 1.9 | Provider `for_each` | Multi-region and multi-account fan-out without duplicates |
| 1.10 | OCI registry support and native S3 state locking | Module and provider distribution through OCI tooling; lockfile-based S3 locking |
| 1.11 | Ephemeral values and write-only attributes | Secrets never persisted in state or plan |

> [!important] `.tofu` shadowing rule
> Keep shared modules free of both `foo.tf` and `foo.tofu` for the same concern unless the duplication is intentional and documented. Prefer one engine per repository and use `.tofu` only inside an explicitly staged migration directory that is deleted after cutover.

## 6. Zero-downtime Terraform to OpenTofu migration runbook

A migration between engines is a change of binary and state writer, not a rewrite of infrastructure [6]. The safe pattern is a staged cutover where both engines never write the same state concurrently, and where a rollback binary is available until the new engine has completed one clean apply.

```mermaid
flowchart LR
    A["Audit configuration<br/>(BSL-only and HCP-only features)"] --> B["Backup state<br/>(backend version plus local copy)"]
    B --> C["Pin OpenTofu binary<br/>(tofu init with lockfile check)"]
    C --> D["Validate and plan<br/>(no changes expected)"]
    D --> E["Cutover apply<br/>(tofu apply saved plan)"]
    E --> F{"Clean no-change plan?"}
    F -->|"Yes"| G["Remove rollback path<br/>and update CI images"]
    F -->|"No"| H["Rollback<br/>(restore backup with Terraform)"]
```

*Figure 3: Zero-downtime migration pipeline from Terraform to OpenTofu with audit, backup, validation, cutover, and rollback gates.*

*Table 4: Terraform to OpenTofu migration checklist.*

| Step | Command or check | Pass criterion |
|---|---|---|
| Audit features | Search for HCP Terraform, Stacks, Sentinel, and cloud-only blocks | No unsupported blocks or documented workaround |
| Backup state | `terraform state pull > backup.tfstate` plus backend versioning | Backup readable and checksummed |
| Provider compatibility | `tofu init` and `tofu providers lock` | All providers resolve and checksums stay consistent |
| Plan parity | `tofu plan -out=cutover.tfplan` | No infrastructure changes versus last Terraform plan |
| Cutover | `tofu apply cutover.tfplan` | Apply succeeds with zero replaces or destroys |
| Verify | `tofu plan -detailed-exitcode` | Exit code 0 (no changes) |
| Rollback test | Restore backup in a sandbox with Terraform | Sandbox plan matches backup |
| CI cutover | Replace `terraform` binary with `tofu` | Pipeline green under OpenTofu |

```bash
# 1. Record the last Terraform state and pin the OpenTofu binary
terraform state pull > /tmp/backup/pre-cutover.tfstate
tofu version

# 2. Initialize with the OpenTofu registry and lock providers
tofu init -upgrade
tofu providers lock -platform=linux_amd64 -platform=darwin_arm64

# 3. Prove plan parity before touching live state
tofu plan -detailed-exitcode

# 4. Apply the reviewed plan and verify a clean follow-up plan
tofu apply -auto-approve
tofu plan -detailed-exitcode

# 5. Rollback path if verification fails
# cp /tmp/backup/pre-cutover.tfstate into a versioned backup and
# run terraform state push only while pipelines are paused
```

Three failure modes dominate real migrations. First, a configuration references a feature that exists only in HCP Terraform or Terraform Stacks, which OpenTofu rejects at parse time. Second, a provider version chosen by `terraform init` is absent or older in `registry.opentofu.org`, so `tofu init -upgrade` must be tested against the full provider set before the cutover window. Third, two pipelines share the same backend and one still invokes Terraform after OpenTofu has written state with an encryption header; the Terraform plan then fails to decode state. Pause Terraform pipelines and remove their service-principal write access before the first OpenTofu apply.

For teams that plan to keep both engines for a transition period, the runbook adds a dual-binary window: CI runs `tofu validate` and `tofu plan` against a read-only copy of state on every pull request while production writes still flow through Terraform, and the write cutover happens only after two consecutive weeks of parity. That window catches subtle provider schema differences and missing OpenTofu registry entries before any live state changes hands.

*Table 5: Rollback triggers and responses.*

| Trigger | Detect | Response |
|---|---|---|
| Plan parity diff | `tofu plan` shows changes before apply | Stop and resolve config difference |
| Apply failure | Non-zero exit mid-apply | Re-run with same binary; do not switch engines on partial state |
| State decode error in Terraform | Terraform plan fails after OpenTofu apply | Restore backup copy or continue on OpenTofu; never mix writers |
| Provider missing | `tofu init` cannot resolve provider | Add provider mirror or defer cutover |

## Key takeaways

- OpenTofu is an MPL-2.0, Linux Foundation–governed fork tracking Terraform HCL and Protocol v6 while shipping independent features from 1.7 onward.
- Client-side encryption uses envelope encryption: KEK in Azure Key Vault, AWS KMS, GCP KMS, OpenBao, or PBKDF2 wraps a DEK, and AES-GCM encrypts state, plan, and remote state data sources.
- Rotate keys and migrate from plaintext state with a temporary `fallback` method; remove the fallback immediately after a clean state rewrite.
- Early evaluation (1.8) lets `var` and `local` feed `backend`, `encryption`, and `module.source`, eliminating duplicated `.tfbackend` configuration.
- `for_each` on `provider` blocks (1.9) fans out resources and modules across regions or accounts from one definition; keep provider and resource key sets identical.
- OCI modules (1.10), ephemeral values and write-only attributes (1.11), and `.tofu` shadowing harden supply chain and secret handling.
- Migrate by auditing features, backing up state, proving plan parity, cutting over with one writer, and retaining a tested rollback path.

## Chapter exam

**Question 1 (security).** Why does OpenTofu encryption not eliminate the need to restrict backend read access?

> [!success]- Show solution
> **Answer:** Encryption protects ciphertext at rest, but anyone who can rewrite the state object can cause denial of service or swap in a different valid ciphertext.
>
> **Why:** AES-GCM provides confidentiality and integrity per object, not authorization. Backend write permissions must remain least-privilege, and state must be versioned so tampering is detectable.

**Question 2 (configuration).** Write the two changes required to migrate an unencrypted S3 backend to KMS encryption with zero downtime.

> [!success]- Show solution
> **Answer:** Add an `aes_gcm` method with a `fallback` to `method "unencrypted"`, run a plan and apply, then remove the fallback and verify a no-change plan.
>
> **Why:** Existing state objects are plaintext, so the engine needs the fallback to read them once, then rewrites them under the new key. Removing the fallback enforces encryption permanently.

**Question 3 (debugging).** `tofu plan` fails with "Token is not valid for backend configuration" in an early-evaluation migration. What is the likely cause?

> [!success]- Show solution
> **Answer:** A `backend` attribute references a local or variable that depends on a resource, data source, or unknown value, which early evaluation cannot compute.
>
> **Why:** Early evaluation runs before graph planning, so only literals, variables, and locals computable at init time are allowed in `backend`, `encryption`, and `module.source`.

**Question 4 (architecture).** A team uses `provider "aws" { for_each = var.accounts }` and wants to remove one account. What does the plan show?

> [!success]- Show solution
> **Answer:** Destruction of all resources and module instances keyed by that account, because the key disappears from the resource `for_each` set.
>
> **Why:** Provider `for_each` and resource `for_each` share keys; removing a key removes the instance from the plan and schedules destroy. Review removals as production changes.

**Question 5 (migration).** What happens if a Terraform pipeline keeps running after OpenTofu wrote encrypted state?

> [!success]- Show solution
> **Answer:** Terraform cannot decrypt the OpenTofu state file and fails with a decode or unsupported state error.
>
> **Why:** The encryption envelope is an OpenTofu-specific state format extension. Single-writer discipline and revoking old pipeline credentials are required before cutover.

**Question 6 (supply chain).** When would an OCI module source be preferable to a Git or HTTP source?

> [!success]- Show solution
> **Answer:** When the organization already enforces OCI image signing, scanning, immutable digests, and registry access controls.
>
> **Why:** OCI registries provide mature provenance and retention tooling, and OpenTofu 1.10 resolves `oci://` sources with tags or digests through that same infrastructure.

**Question 7 (design).** A shared module repository contains both `main.tf` and `main.tofu`. A Terraform user reports a bug that was already fixed. What is the likely cause?

> [!success]- Show solution
> **Answer:** The fix was applied only to `main.tofu`, while Terraform still reads `main.tf`.
>
> **Why:** `.tofu` shadowing applies only in OpenTofu. Dual-file migration directories must be treated as temporary and reviewed carefully so both engines receive fixes until Terraform support ends.

**Pass bar:** score at least 6 of 7. If you missed more than one question on encryption or migration, revisit sections 2 and 6 and log your result in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

1. OpenTofu. *OpenTofu Documentation*. https://opentofu.org/docs/
2. OpenTofu. *State Encryption Documentation*. https://opentofu.org/docs/language/state/encryption/
3. Robert Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications, Ch. 1 and Ch. 10.
4. D. L. Parnas (1972). *On the Criteria to Be Used in Decomposing Systems into Modules.* Communications of the ACM 15(12), 1053–1058. https://doi.org/10.1145/361598.361623
5. A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). *A Systematic Mapping Study of Infrastructure as Code Research.* Information and Software Technology / arXiv:1807.04872. https://arxiv.org/abs/1807.04872
6. Yevgeniy Brikman (2022). *Terraform: Up and Running: Writing Infrastructure as Code* (3rd ed.). O'Reilly Media.
7. HashiCorp. *Terraform Documentation*. https://developer.hashicorp.com/terraform/docs

**Next chapter:** continue to [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/05_Terraform_Enterprise_FDO_Agents_No_Code_And_Dynamic_Credentials|05 — Terraform Enterprise FDO, agents, no-code, and dynamic credentials]] to apply these engine capabilities to self-hosted enterprise platforms, agent pools, no-code modules, and short-lived dynamic credentials.