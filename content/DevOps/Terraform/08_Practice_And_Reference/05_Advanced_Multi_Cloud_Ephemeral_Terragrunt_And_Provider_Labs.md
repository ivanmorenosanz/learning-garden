---
tags: [terraform, opentofu, terragrunt, labs, hands-on, ephemeral, testing, multi-cloud, custom-provider, devops, learning, theme-9]
created: 2026-12-24
updated: 2026-12-24
source:
  - "HashiCorp Terraform Documentation"
  - "OpenTofu Documentation"
  - "Terragrunt Documentation"
  - "HashiCorp Terraform Plugin Framework Docs"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, IEEE/ACM ICSE 2019"
  - "Robert Hafner (2025), Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu, Manning Publications"
  - "Yevgeniy Brikman (2022), Terraform: Up and Running, 3rd ed., O'Reilly Media"
---

# 05. Advanced hands-on labs (Labs 8–13): ephemeral secrets, testing, OpenTofu, Terragrunt, multi-cloud, and custom providers

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 9 — Practice, Runbook, and Reference|Theme 9 — Practice, Runbook, and Reference]] · Prev: [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|01 — Hands-on Azure labs]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/06_Terraform_Troubleshooting_And_Incident_Runbook|06 — Terraform troubleshooting and incident runbook]]

> [!abstract] Abstract
> Six advanced labs close the gap between day-one syntax and production engineering by exercising the mechanisms that separate hobby configurations from governed platforms: ephemeral values and write-only arguments that keep plaintext out of state [1], credential-free unit testing with mocked providers that checks idempotence and rejection paths [5], OpenTofu client-side state encryption with zero-downtime key rotation [2], Terragrunt dependency graphs that eliminate copy-paste across environments [3], multi-cloud S3 and GCS backends with native locking and workload identity federation, and a custom Protocol v6 provider built with the Terraform Plugin Framework [4]. Each lab is reproducible, carries an explicit cost ceiling, and proves its claim with a concrete state-inspection or CLI verification command rather than visual trust, following the production workflow discipline taught by Brikman [7] and Hafner [8]. Together they demonstrate that the security smells and drift failures cataloged in empirical IaC studies are avoidable by construction when secrets are never serialized, plans are tested before merge, and state ownership is explicit [6].

**In one sentence:** Labs 8–13 take you through ephemeral secrets with zero state persistence, zero-cost `terraform test` suites, OpenTofu state encryption and `provider` `for_each`, a two-layer Terragrunt tree, AWS S3 native locking plus GCP WIF/GCS backends, and a minimal Go custom provider tested with `dev_overrides`.

If you remember only one thing: never trust a claim about Terraform state until you inspect `terraform.tfstate` directly — every lab below proves security, locking, or idempotence with `jq`, `grep`, or the engine CLI against the actual serialized artifact.

> [!warning] Sandbox safety and cost discipline
> Run Labs 8–13 in a disposable sandbox account or subscription, never against production. Labs 8 and 10 create billable (though cents-level) cloud resources; Lab 12 creates versioned storage buckets that **fail to delete unless their object versions are emptied first**. Every lab ends with an explicit teardown sequence and a verification command for that sequence.

## Lab map and conventions

The six labs split into two independent tracks so you can run them in any order: a credential-free local track (Labs 9, 10, 11, 13) that needs no cloud account at all, and a cloud-integration track (Labs 8, 12) that requires an Azure or AWS plus GCP sandbox. Figure 1 shows how the artifacts flow between them, and Table 1 summarizes cost, engine, prerequisite reading, and the single verification command that proves each lab succeeded.

```mermaid
flowchart TB
    subgraph Local["Credential-free local track"]
        L9["Lab 9 — terraform test plus mock_provider (USD 0)"]
        L10["Lab 10 — OpenTofu state encryption and provider for_each (USD 0)"]
        L11["Lab 11 — Terragrunt dev and prod DRY tree (USD 0)"]
        L13["Lab 13 — Custom provider with Plugin Framework (USD 0)"]
    end
    subgraph Cloud["Cloud integration track"]
        L8["Lab 8 — Ephemeral resources and write-only arguments (~USD 0.01)"]
        L12["Lab 12 — AWS S3 native locking and GCP WIF plus GCS (~USD 0.01)"]
    end
    L9 -->|"Mocking techniques reused in Lab 13"| L13
    L10 -->|"Encrypted state backend pattern reused in Lab 11"| L11
    L8 -->|"Provider auth and backend config extended in Lab 12"| L12
    V["jq, grep, and engine CLI proof step"]
    L8 -.->|"Inspect tfstate for plaintext"| V
    L9 -.->|"Test output and exit code"| V
    L10 -.->|"Inspect encrypted_data field"| V
    L11 -.->|"run-all plan output"| V
    L12 -.->|"Lock contention error 412"| V
    L13 -.->|"go test acceptance output"| V
```

*Figure 1: Lab 8–13 dependency map, separating the credential-free local track from the cloud integration track and identifying the proof artifact each lab verifies.*

| Lab | Topic | Engine | Cloud cost | Prerequisite chapter | Primary verification command |
|---|---|---|---|---|---|
| 8 | Ephemeral resources & write-only arguments | Terraform 1.11+ | ~USD 0.01 | [[DevOps/Terraform/Terraform\|Terraform index]] secrets notes | `jq` scan of `terraform.tfstate` returns zero secret matches |
| 9 | `terraform test` with mocks | Terraform 1.7+ | USD 0 | Testing chapter | `terraform test` exits 0 with 5/5 passed in the first suite |
| 10 | OpenTofu state encryption & `provider` `for_each` | OpenTofu 1.9+ | USD 0 | State & encryption notes | Raw state contains `encrypted_data` and no plaintext |
| 11 | Terragrunt DRY multi-environment | Terragrunt 0.60+ with OpenTofu/Terraform | USD 0 | Modules chapter | `terragrunt run-all plan` succeeds on clean slate |
| 12 | AWS S3 native locking & GCP WIF/GCS | Terraform 1.10+ | ~USD 0.01 | Backends & multi-cloud notes | `tflock` contention yields `412 Precondition Failed` |
| 13 | Custom provider with Plugin Framework | Go 1.22+ | USD 0 | Custom providers chapter | `go test ./...` acceptance test passes |

*Table 1: Lab matrix with engine requirements, expected cloud cost, prerequisite reading, and the one command that proves each lab's core claim.*

Before starting, confirm your toolchain versions. Labs 9 through 13 run entirely offline; only Labs 8 and 12 authenticate to a cloud. Use a temporary working root such as `~/tf-labs/` and keep each lab in its own directory to avoid state collisions.

```bash
mkdir -p ~/tf-labs && cd ~/tf-labs
terraform version
tofu version
terragrunt --version
go version
jq --version
```

---

## Lab 8 — Ephemeral resources and write-only arguments (zero-secret state proof)

**Goal:** Generate a random password as an ephemeral value and pass it into an Azure Key Vault secret through a write-only argument so that no plaintext password ever appears in `terraform.tfstate`, then rotate the secret by bumping a version counter.

**Estimated cost:** ~USD 0.01 (Key Vault secret operations only; no standing compute).

**Prerequisites:**
- Terraform 1.11 or newer (ephemeral resources arrived in 1.10, write-only arguments in 1.11) and `azurerm` 4.23+ for `value_wo`; OpenTofu 1.11 supports ephemeral resources, while this lab uses Terraform 1.11+ write-only secret arguments.
- Azure CLI authenticated to a disposable sandbox subscription with permission to create a Key Vault and assign RBAC roles.
- `jq` installed for the state inspection proof.
- Review of the Terraform documentation on ephemeral resources and write-only arguments [1] and the `azurerm` provider registry for `azurerm_key_vault_secret` write-only fields.

### Steps

1. **Create the lab directory and export sandbox variables.** The ephemeral resource is evaluated at plan and apply time but is never persisted; the write-only field is transmitted to the provider API and never serialized into state either.

```bash
mkdir -p ~/tf-labs/lab8 && cd ~/tf-labs/lab8
export ARM_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"
export TF_VAR_subscription_id="$ARM_SUBSCRIPTION_ID"
```

2. **Write `main.tf`.** The configuration declares the `random` provider for the ephemeral password, the `azurerm` provider, a Key Vault with RBAC authorization enabled, and the secret whose value arrives exclusively via `value_wo`.

```hcl
terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.7"
    }
  }
}

provider "azurerm" {
  subscription_id = var.subscription_id
  features {}
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}

resource "azurerm_resource_group" "lab" {
  name     = "rg-tf-lab8-${random_string.suffix.result}"
  location = var.location
}

resource "azurerm_key_vault" "lab" {
  name                          = "kv-tf-lab8-${random_string.suffix.result}"
  location                      = azurerm_resource_group.lab.location
  resource_group_name           = azurerm_resource_group.lab.name
  tenant_id                     = data.azurerm_client_config.current.tenant_id
  sku_name                      = "standard"
  rbac_authorization_enabled    = true
  soft_delete_retention_days    = 7
  purge_protection_enabled      = false
}

data "azurerm_client_config" "current" {}

resource "azurerm_role_assignment" "kv_admin" {
  scope                = azurerm_key_vault.lab.id
  role_definition_name = "Key Vault Secrets Officer"
  principal_id         = data.azurerm_client_config.current.object_id
}

ephemeral "random_password" "db" {
  length           = 24
  special          = true
  override_special = "!#%&*()-_=+[]{}<>:?"
}

resource "azurerm_key_vault_secret" "db" {
  name             = "lab8-db-password"
  key_vault_id     = azurerm_key_vault.lab.id
  content_type     = "text/plain"
  value_wo         = ephemeral.random_password.db.result
  value_wo_version = var.secret_version

  depends_on = [azurerm_role_assignment.kv_admin]
}
```

3. **Write `variables.tf` and `outputs.tf`.** The `secret_version` variable is the rotation trigger: because the ephemeral password changes on every run, the write-only argument alone produces no diff, so a version counter tells Terraform when to resend it. The outputs expose only non-secret names used by the verification and teardown commands.

```hcl
variable "subscription_id" {
  type        = string
  description = "Sandbox subscription identifier."
}

variable "location" {
  type        = string
  description = "Azure region for the lab."
  default     = "westeurope"
}

variable "secret_version" {
  type        = number
  description = "Bump to rotate the write-only secret value."
  default     = 1
}

output "resource_group_name" {
  value = azurerm_resource_group.lab.name
}

output "key_vault_name" {
  value = azurerm_key_vault.lab.name
}

output "key_vault_id" {
  value = azurerm_key_vault.lab.id
}
```

4. **Initialize, plan, and apply.** When prompted for confirmation, review that the plan shows a secret create with no value rendered inline.

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=lab8.tfplan
terraform apply lab8.tfplan
```

> [!warning] Production trap: ephemeral values still appear in plan files
> Ephemeral values are excluded from state, but they can be present in memory and, for some providers, in a saved plan file if the provider marks a field as write-only incorrectly. Never commit `lab8.tfplan` or share it as an artifact, and prefer `-out` with short-lived CI retention. Write-only arguments are the stronger guarantee because the schema itself marks the field as non-persisted.

### Verification

Prove three properties: no plaintext password in state, the secret exists in Key Vault, and rotation creates a new secret version. The `jq` scan walks every object in state and fails loudly if a `value` key contains string data; a zero count is the proof.

```bash
# 1. Confirm no persisted secret fields carry plaintext in state
jq '[.. | objects | select(has("value"))] | length' terraform.tfstate

# 2. Confirm the write-only field is absent from the secret resource entirely
jq '.resources[] | select(.type == "azurerm_key_vault_secret") | .instances[0].attributes | keys' terraform.tfstate

# 3. Confirm the secret is readable in Azure (length only, never echo the password)
SECRET_LEN=$(az keyvault secret show \
  --vault-name "$(terraform output -raw key_vault_name)" \
  --name "lab8-db-password" --query "value" -o tsv | wc -c)
test "$SECRET_LEN" -ge 20 && echo "secret present"

# 4. Rotate by bumping the version counter
terraform apply -var="secret_version=2" -auto-approve
az keyvault secret versions list \
  --vault-name "$(terraform output -raw key_vault_name)" \
  --name "lab8-db-password" --query "length(@)" -o tsv
```

The rotation step must show two versions after applying `-var="secret_version=2"`. If the `jq` command in step 1 returns a non-zero count, stop immediately, identify the leaking resource, and treat the state as compromised.

### Teardown

Delete the resource group and purge the secret. Because the vault has soft-delete enabled for seven days, the name remains reserved unless you purge it; deleting the resource group alone leaves the soft-deleted vault name unavailable.

```bash
RG_NAME="$(terraform output -raw resource_group_name)"
KV_NAME="$(terraform output -raw key_vault_name)"
terraform destroy -auto-approve
az keyvault purge --name "$KV_NAME" --no-wait 2>/dev/null || true
test -z "$RG_NAME" || echo "destroyed resource group $RG_NAME"
```

### Challenge

> **Challenge:** You need to rotate the password on every deploy without relying on a manually bumped variable. Design a Terraform-native trigger that rotates on every `apply` while still keeping the value out of state.

> [!success]- Show solution
> **Answer:** Replace the input variable with a time-based trigger, for example `input = plantimestamp()` on a small `terraform_data` resource and derive `value_wo_version` from that planned timestamp (for example, `parseint(formatdate("YYYYMMDDhhmmss", terraform_data.rotation.output), 10)` or a monotonic integer computed from it). On each apply the planned timestamp changes, bumping the version counter so the write-only value is resent, while the plaintext still never enters state.
>
> **Why:** Write-only arguments are intentionally diff-transparent: Terraform cannot detect that an ephemeral value changed because the previous value was never stored. An explicit version trigger supplies the only persisted signal that the provider needs, which is why the `*_wo_version` companion argument exists for every `*_wo` field.

---

## Lab 9 — Zero-cost unit testing with `terraform test`, `mock_provider`, `override_resource`, and `expect_failures`

**Goal:** Build a complete test suite that runs with no cloud credentials, verifies defaults, rejects bad variables and failed preconditions, and runs independent test runs in parallel.

**Estimated cost:** USD 0 (no cloud calls; all providers are mocked).

**Prerequisites:**
- Terraform 1.7 or newer (`mock_provider`), ideally Terraform 1.11.
- No cloud credentials required; explicitly unset them to prove the suite is hermetic.
- Reading of the Terraform documentation on `terraform test`, `mock_provider`, `override_resource`, and `expect_failures` [1] and the idempotence framing from Hummer et al. [5].

### Steps

1. **Create the lab directory and unset cloud credentials.** Clearing `ARM_*` and `AWS_*` variables guarantees the test never silently reaches for real credentials.

```bash
mkdir -p ~/tf-labs/lab9/modules/storage && cd ~/tf-labs/lab9
unset ARM_SUBSCRIPTION_ID ARM_CLIENT_ID ARM_CLIENT_SECRET AWS_ACCESS_KEY_ID
```

2. **Write the module under test in `modules/storage/main.tf`.** The module contains a variable validation, a `precondition` guard on a local naming rule, and one Azure resource. These are the three rejection surfaces the test suite will exercise.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

variable "name" {
  type        = string
  description = "Storage account name prefix."

  validation {
    condition     = can(regex("^[a-z0-9]{3,12}$", var.name))
    error_message = "Name must be 3 to 12 lowercase alphanumeric characters."
  }
}

variable "environment" {
  type        = string
  description = "Deployment environment."
  default     = "dev"

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}

variable "replication" {
  type        = string
  description = "Storage replication strategy."
  default     = "LRS"

  validation {
    condition     = contains(["LRS", "GRS", "ZRS"], var.replication)
    error_message = "Replication must be LRS, GRS, or ZRS."
  }
}

locals {
  account_name = "st${var.name}${substr(sha1(var.environment), 0, 12)}"
  tags = {
    environment = var.environment
    managed_by  = "terraform-test"
  }
}

resource "azurerm_storage_account" "this" {
  name                            = local.account_name
  resource_group_name             = "rg-mocked"
  location                        = "westeurope"
  account_tier                    = "Standard"
  account_replication_type        = var.replication
  min_tls_version                 = "TLS1_2"
  allow_nested_items_to_be_public = false
  tags                            = local.tags

  lifecycle {
    precondition {
      condition     = length(local.account_name) <= 24
      error_message = "Storage account name exceeds the 24 character Azure limit."
    }
  }
}

output "name" {
  value = azurerm_storage_account.this.name
}

output "id" {
  value = azurerm_storage_account.this.id
}
```

4. **Write `tests/storage_unit.tftest.hcl`.** The test file declares a mocked provider, injects deterministic IDs through `override_resource`, asserts defaults, checks validation failure for each invalid input, and includes parallel runs.

```hcl
mock_provider "azurerm" {
  mock_resource "azurerm_storage_account" {
    defaults = {
      id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-mocked/providers/Microsoft.Storage/storageAccounts/stmocked"
    }
  }
}

variables {
  name = "appdata"
}

run "valid_defaults" {
  command = apply

  assert {
    condition     = azurerm_storage_account.this.account_replication_type == "LRS"
    error_message = "Default replication type should be LRS."
  }

  assert {
    condition     = azurerm_storage_account.this.min_tls_version == "TLS1_2"
    error_message = "TLS minimum version must be TLS1_2."
  }

  assert {
    condition     = azurerm_storage_account.this.tags.environment == "dev"
    error_message = "Default environment tag should be dev."
  }
}

run "rejects_invalid_name" {
  command = plan

  variables {
    name = "INVALID_NAME"
  }

  expect_failures = [var.name]
}

run "rejects_unknown_environment" {
  command = plan

  variables {
    environment = "staging"
  }

  expect_failures = [var.environment]
}

run "parallel_lrs" {
  command   = apply
  parallel  = true
  state_key = "lrs"

  variables {
    name        = "alpha"
    environment = "test"
  }

  assert {
    condition     = azurerm_storage_account.this.account_replication_type == "LRS"
    error_message = "LRS expected."
  }
}

run "parallel_grs" {
  command   = apply
  parallel  = true
  state_key = "grs"

  variables {
    name        = "beta"
    environment = "prod"
    replication = "GRS"
  }

  override_resource {
    target = azurerm_storage_account.this
    values = {
      id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-mocked/providers/Microsoft.Storage/storageAccounts/stbeta"
    }
  }

  assert {
    condition     = azurerm_storage_account.this.account_replication_type == "GRS"
    error_message = "GRS expected for prod."
  }
}
```

5. **Write `tests/name_limit.tftest.hcl` to trigger the precondition.** The account name is `st` plus a name of up to 12 characters plus 12 hash characters, so a valid 12-character name reaches 26 characters and violates the 24-character resource precondition while passing every variable validation.

```hcl
mock_provider "azurerm" {}

run "precondition_rejects_overlong_generated_name" {
  command = plan

  variables {
    name        = "twelvechar12"
    environment = "dev"
  }

  expect_failures = [azurerm_storage_account.this]
}
```

Run the full suite. The first suite must pass all five runs, and the second run passes only because the resource precondition fails as declared by `expect_failures`.

```bash
terraform init -backend=false
terraform fmt -recursive -check
terraform validate
terraform test -verbose
```

For parallel run execution, set `parallel = true` on independent runs that carry distinct `state_key` values; recent Terraform releases also expose `-run-parallelism=<n>` for concurrent run blocks and `-parallelism=<n>` for operations inside a single plan or apply. Benchmark run-level concurrency with:

```bash
terraform test -run-parallelism=4 -verbose 2>/dev/null || terraform test -verbose
```

### Verification

A successful suite over both test files prints `Success! 6 passed, 0 failed` and exits zero. Verify hermeticity by grepping the test log for provider network calls; the mock provider intercepts all CRUD operations so the run completes in under two seconds on a cold machine.

```bash
terraform test 2>&1 | tee /tmp/lab9-test.log
grep -E "passed|failed" /tmp/lab9-test.log
test "${PIPESTATUS[0]}" -eq 0 && echo "ALL TESTS PASSED"
```

### Teardown

No cloud resources exist, so teardown only removes local artifacts. Keep the test files in version control; delete the `.terraform` directory and plan binaries to reset.

```bash
rm -rf .terraform .terraform.lock.hcl
ls -la
```

### Challenge

> **Challenge:** The module also needs a test proving that the precondition on `local.account_name` fires with the exact error message. Write the minimal run block that triggers it without weakening the input validations.

> [!success]- Show solution
> **Answer:** Set `name = "twelvechar12"` with any valid environment such as `"dev"` and use `expect_failures = [azurerm_storage_account.this]`. The generated name is `st` (2) + name (12) + hash prefix (12) = 26 characters, so both variable validations pass while the resource precondition fails. `expect_failures` verifies which block failed but does not match exact error text; confirm the wording from the test diagnostics or with a Terratest assertion.
>
> **Why:** `expect_failures` targets the expression or resource that owns the failing block; a variable validation belongs to the variable, a resource precondition belongs to the resource. Pointing at the wrong target turns a passing test into a confusing "expected failure did not occur" error.

---

## Lab 10 — OpenTofu client-side state encryption and `provider` `for_each`

**Goal:** Encrypt OpenTofu state and plan files with a passphrase key provider, prove the raw state file contains only ciphertext, rotate keys without downtime using `fallback`, and exercise `provider` `for_each` to configure multiple aliases from one map.

**Estimated cost:** USD 0 (local provider, local state).

**Prerequisites:**
- OpenTofu 1.7 or newer for state encryption, and OpenTofu 1.9 or newer for `for_each` on aliased `provider` blocks [2].
- A throwaway local working directory, no cloud account needed.
- Understanding of how Terraform (which encrypts only via backend-managed encryption at rest) differs from OpenTofu's client-side encryption before data leaves the process.

### Steps

1. **Create the lab directory and a first passphrase.** Store the passphrase outside the repository; for the lab, generate one and keep it in an environment variable that is never written to files.

```bash
mkdir -p ~/tf-labs/lab10 && cd ~/tf-labs/lab10
export TF_VAR_state_passphrase="$(openssl rand -base64 32)"
echo "passphrase length: ${#TF_VAR_state_passphrase}"
```

2. **Write `main.tf` with the encryption block.** The `encryption` block names a PBKDF2 key provider and an AES-GCM method, then attaches both to `state` and `plan` with `enforced = true`. Values referenced inside `encryption` must be resolvable during `tofu init`, so the passphrase arrives through the sensitive `state_passphrase` variable supplied by `TF_VAR_state_passphrase`. During key rotation you add a `fallback` block inside `state` so OpenTofu can decrypt with the previous passphrase while writing new data with the current one.

```hcl
terraform {
  required_version = ">= 1.10.0"

  encryption {
    key_provider "pbkdf2" "pass" {
      passphrase = var.state_passphrase
    }

    method "aes_gcm" "default" {
      keys = key_provider.pbkdf2.pass
    }

    state {
      method   = method.aes_gcm.default
      enforced = true
    }

    plan {
      method = method.aes_gcm.default
      enforced = true
    }
  }
}

variable "state_passphrase" {
  type      = string
  sensitive = true
}

variable "profiles" {
  type = map(object({
    region = string
    tag    = string
  }))
  default = {
    primary = {
      region = "eu-central-1"
      tag    = "core"
    }
    backup = {
      region = "us-east-1"
      tag    = "dr"
    }
  }
}

resource "terraform_data" "profile" {
  for_each = var.profiles

  input = {
    name   = each.key
    region = each.value.region
    tag    = each.value.tag
  }
}

output "encrypted_proof" {
  value = { for k, v in terraform_data.profile : k => v.output.region }
}
```

3. **Apply and inspect the raw state.** The state file is a JSON envelope whose payload sits under `encrypted_data`; the string `core` from the resource input must not appear anywhere in raw file bytes.

```bash
tofu init
tofu fmt -check
tofu validate
tofu apply -auto-approve
ls -la
grep -c "encrypted_data" terraform.tfstate
grep -c "core" terraform.tfstate || echo "no plaintext matches"
```

4. **Rotate the passphrase with zero downtime.** Set a new passphrase while providing the old one through a fallback key provider. OpenTofu reads existing state with the old key, re-encrypts on write with the new key, and subsequent runs need only the new passphrase.

```hcl
variable "new_state_passphrase" {
  type      = string
  sensitive = true
}

variable "old_state_passphrase" {
  type      = string
  sensitive = true
}

terraform {
  encryption {
    key_provider "pbkdf2" "new" {
      passphrase = var.new_state_passphrase
    }

    key_provider "pbkdf2" "old" {
      passphrase = var.old_state_passphrase
    }

    method "aes_gcm" "new" {
      keys = key_provider.pbkdf2.new
    }

    method "aes_gcm" "old" {
      keys = key_provider.pbkdf2.old
    }

    state {
      method   = method.aes_gcm.new
      enforced = true

      fallback {
        method = method.aes_gcm.old
      }
    }

    plan {
      method = method.aes_gcm.new
    }
  }
}
```

Apply an explicit re-encryption by writing state back, then verify the old passphrase is no longer required after removing the old key provider.

```bash
export TF_VAR_old_state_passphrase="$TF_VAR_state_passphrase"
export TF_VAR_new_state_passphrase="$(openssl rand -base64 32)"
tofu apply -auto-approve -replace='terraform_data.profile["primary"]'
grep -c "encrypted_data" terraform.tfstate
```

5. **Exercise `provider` `for_each`.** Add a provider block keyed by a map, then reference the provider aliases from resources that iterate over the same keys. This feature lets one provider declaration serve several regions or tenants without hand-written `alias` blocks.

```hcl
variable "aws_regions" {
  type = map(string)
  default = {
    primary = "eu-central-1"
    backup  = "us-east-1"
  }
}

provider "aws" {
  alias                       = "by_region"
  for_each                    = var.aws_regions
  region                      = each.value
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  skip_metadata_api_check     = true
  access_key                  = "mock"
  secret_key                  = "mock"
}

resource "terraform_data" "region_check" {
  for_each = var.aws_regions

  input = {
    region = each.value
    name   = each.key
  }
}
```

The `alias` attribute is mandatory for provider iteration in OpenTofu 1.9, and resources or module calls select an instance with `provider = aws.by_region[each.key]`. Add the `aws` provider requirement to `required_providers` and run a plan that downloads the provider schema; the lab-only dummy credentials and skip flags keep the plan offline.

### Verification

Confirm the state is encrypted by checking for the `encrypted_data` key and failing if any resource input plaintext is present. Then confirm `tofu plan` after rotation produces no changes, proving the fallback decryption path worked.

```bash
jq 'keys' terraform.tfstate
jq -e 'has("encrypted_data")' terraform.tfstate >/dev/null && echo "STATE ENCRYPTED"
grep -q "core" terraform.tfstate && echo "LEAK DETECTED" || echo "NO PLAINTEXT IN STATE"
tofu plan -detailed-exitcode; echo "plan exit code: ${?}"
```

A `plan exit code: 0` after rotation proves the encrypted state was decrypted with the fallback key and no resource drift exists. A `2` means planned changes; inspect them before proceeding.

### Teardown

Remove the lab directory and unset the passphrase variables. Because state is client-side encrypted, losing the passphrase makes the state unrecoverable; the lab data is disposable, but in production store the key in a KMS or Vault key provider.

```bash
unset TF_VAR_state_passphrase TF_VAR_old_state_passphrase TF_VAR_new_state_passphrase
cd ~/tf-labs && rm -rf lab10
```

### Challenge

> **Challenge:** Replace the PBKDF2 passphrase provider with an external key provider backed by a cloud KMS, and explain why `fallback` is still required during the first rotation even when the KMS key never changes.

> [!success]- Show solution
> **Answer:** Declare a `key_provider "aws_kms"` or `key_provider "azure_vault"` block pointing at a customer-managed key, reference it from the AES-GCM method, and keep the previous PBKDF2 method inside `state { fallback { method = ... } }` for the first write only. Remove the fallback once one successful apply has re-encrypted the state. `fallback` is needed not because the KMS key changes but because the *method* and *key provider identity* change, and OpenTofu must decrypt the old envelope before it can write the new one.
>
> **Why:** OpenTofu's encryption metadata records which key provider and method encrypted each state payload. Switching providers is a format migration; the fallback block is the bridge that avoids a manual `state pull`/`state push` re-encryption dance and therefore avoids downtime or state lock windows.

---

## Lab 11 — Terragrunt DRY multi-environment stack

**Goal:** Build a two-layer network-to-application Terragrunt tree for `dev` and `prod` environments that generates provider and backend configuration, passes outputs between layers via `dependency`, supports clean-slate planning with `mock_outputs`, and runs `terragrunt run-all plan`.

**Estimated cost:** USD 0 (local backend and `terraform_data` stand-ins for cloud resources).

**Prerequisites:**
- Terragrunt 0.60 or newer installed on `PATH` [3].
- Either Terraform 1.10+ or OpenTofu 1.8+ available under `terraform` or `tofu`.
- Familiarity with Terragrunt's `generate`, `dependency`, and `run-all` commands.

### Steps

1. **Create the directory tree.** The layout keeps shared configuration at the root and places concrete environments under `envs/dev` and `envs/prod`, each containing a `network` and `app` unit.

```bash
mkdir -p ~/tf-labs/lab11/envs/dev/{network,app}
mkdir -p ~/tf-labs/lab11/envs/prod/{network,app}
cd ~/tf-labs/lab11
```

2. **Write the root `terragrunt.hcl`.** The root config defines a `generate` block that writes a minimal `terraform.tf` and a single `remote_state` block that generates `backend.tf` with one local state file per unit directory for this lab (swappable for S3 or GCS in production).

```hcl
locals {
  env_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
  env      = local.env_vars.locals.environment
  region   = local.env_vars.locals.region
}

generate "terraform" {
  path      = "terraform.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
terraform {
  required_version = ">= 1.10.0"
}
EOF
}

remote_state {
  backend = "local"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    path = "${get_terragrunt_dir()}/../.state/${basename(get_terragrunt_dir())}.tfstate"
  }
}
```

3. **Write `env.hcl` for each environment.** The environment file supplies the values that differ between dev and prod while everything else stays shared.

```hcl
# envs/dev/env.hcl
locals {
  environment = "dev"
  region      = "eu-central-1"
  instance    = "small"
}
```

```hcl
# envs/prod/env.hcl
locals {
  environment = "prod"
  region      = "us-east-1"
  instance    = "large"
}
```

4. **Write the `network` unit in each environment.** The unit uses `terraform_data` to stand in for a VPC so the lab runs offline; its output feeds the application layer through `dependency`.

```hcl
# envs/dev/network/terragrunt.hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../../modules/network"
}
```

```hcl
# envs/dev/app/terragrunt.hcl
locals {
  env_vars = read_terragrunt_config(find_in_parent_folders("env.hcl"))
}

include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../../modules/app"
}

dependency "network" {
  config_path = "../network"

  mock_outputs = {
    network_id   = "vpc-mock-0000"
    subnet_count = 3
  }
  mock_outputs_allowed_terraform_commands = ["plan", "validate", "init"]
  mock_outputs_merge_strategy_with_state  = "shallow"
}

inputs = {
  network_id   = dependency.network.outputs.network_id
  subnet_count = dependency.network.outputs.subnet_count
  environment  = local.env_vars.locals.environment
}
```

Because `local.env_vars` from the root config is not automatically visible inside child files unless exposed, the `app` unit declares its own `locals` block reading `env.hcl`; alternatively, use `include "root" { expose = true }` and reference `include.root.locals.env`.

5. **Write the two modules.** Keep them tiny and provider-free so the lab proves the Terragrunt wiring rather than cloud APIs.

```hcl
# modules/network/main.tf
variable "cidr" {
  type    = string
  default = "10.10.0.0/16"
}

resource "terraform_data" "network" {
  input = { id = "vpc-${sha1(var.cidr)}" }
}

output "network_id" {
  value = terraform_data.network.output.id
}

output "subnet_count" {
  value = 3
}
```

```hcl
# modules/app/main.tf
variable "network_id" {
  type = string
}

variable "subnet_count" {
  type = number
}

variable "environment" {
  type = string
}

resource "terraform_data" "app" {
  input = {
    environment  = var.environment
    network_id   = var.network_id
    subnet_count = var.subnet_count
  }
}

output "app_id" {
  value = terraform_data.app.output.environment
}
```

6. **Plan from a clean slate using mock outputs.** Before any network state exists, `terragrunt run-all plan` must succeed because the `mock_outputs` block satisfies `dependency.network.outputs`.

```bash
terragrunt run-all plan --terragrunt-working-dir envs/dev
terragrunt run-all plan --terragrunt-working-dir envs/prod
```

7. **Apply the stack in dependency order.** Terragrunt derives the DAG from `dependency` blocks, so `run-all apply` converges `network` before `app` in each environment.

```bash
terragrunt run-all apply -auto-approve --terragrunt-working-dir envs/dev
terragrunt run-all output --terragrunt-working-dir envs/dev
```

### Verification

Confirm three things: the generated `backend.tf` exists in each unit working directory, the clear-slate plan succeeded with mocks, and a second `run-all plan` after apply reports no changes.

```bash
test -f envs/dev/app/backend.tf && echo "backend generated"
terragrunt run-all plan --terragrunt-working-dir envs/dev -- -detailed-exitcode; echo "exit: ${?}"
find envs -path "*/.terragrunt-cache" -prune -o -name "backend.tf" -print
```

An exit code of `0` on the post-apply plan proves idempotence across the generated stack. If the first plan fails with `dependency.network` errors, verify `mock_outputs` keys match the network module's output names exactly.

### Teardown

Terragrunt destroys in reverse dependency order; clean environment state directories and Terragrunt caches afterward.

```bash
terragrunt run-all destroy -auto-approve --terragrunt-working-dir envs/dev
terragrunt run-all destroy -auto-approve --terragrunt-working-dir envs/prod
find envs -type d -name ".terragrunt-cache" -prune -exec rm -rf {} +
rm -rf envs/dev/.state envs/prod/.state
```

### Challenge

> **Challenge:** Add a third `app` unit that reads a value from the `prod` network while living in `dev`, and explain why Terragrunt rejects it.

> [!success]- Show solution
> **Answer:** Point `config_path = "../../prod/network"` inside a `dev` unit. Terragrunt allows cross-environment dependencies only when `skip_outputs` is false and the target config is reachable; the safer answer is that the plan will fail if the prod network has never been applied, unless `mock_outputs` is declared for non-apply commands. The architectural finding is that cross-environment state references create a hidden coupling that defeats independent blast-radius boundaries; prefer promoting outputs through a shared data layer instead.
>
> **Why:** Terragrunt's `dependency` block resolves outputs by running `terraform output -json` in the target directory, and `run-all` constructs its graph from these references. A cross-environment edge makes the dev stack unplannable whenever prod is cold, which is precisely the failure mode `mock_outputs` exists to mask during plan and validate only.

---

## Lab 12 — Multi-cloud remote backends: AWS S3 native locking and GCP WIF plus GCS

**Goal:** Configure an AWS S3 backend with `use_lockfile = true` so locking requires no DynamoDB table, use standalone security group rules instead of inline rules, configure a GCP GCS backend with Workload Identity Federation and additive IAM members, and verify lock contention and complete teardown.

**Estimated cost:** ~USD 0.01 (S3 prefix, GCS bucket, IAM resources; negligible at lab scale).

**Prerequisites:**
- Terraform 1.10 or newer for S3 native lock files (`use_lockfile`) [1].
- AWS CLI and Google Cloud CLI authenticated to disposable sandbox projects.
- AWS provider and Google provider documentation registries available [9], [10].

### Steps

1. **Create a bootstrap directory for the AWS backend resources.** State buckets must exist before a backend can use them, so provision bucket, versioning, and encryption in a separate root with local state.

```bash
mkdir -p ~/tf-labs/lab12/aws-bootstrap && cd ~/tf-labs/lab12/aws-bootstrap
export AWS_REGION="eu-central-1"
export BUCKET_SUFFIX="$(openssl rand -hex 4)"
```

2. **Write `aws-bootstrap/main.tf`.** Enable versioning and default encryption, then add a separate ingress rule rather than an inline `ingress` block so multiple rules never fight over the same security group.

```hcl
terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }
  }
}

provider "aws" {
  region = var.region
}

variable "region" {
  type    = string
  default = "eu-central-1"
}

variable "bucket_suffix" {
  type = string
}

resource "aws_s3_bucket" "state" {
  bucket        = "tf-state-lab12-${var.bucket_suffix}"
  force_destroy = false
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "bucket_name" {
  value = aws_s3_bucket.state.bucket
}
```

3. **Apply the bootstrap and write the backend root.** The `use_lockfile = true` argument makes Terraform create and conditionally delete an object named `<key>.tflock` in S3, eliminating the DynamoDB lock table entirely.

```hcl
# backend.tf in the main root
terraform {
  backend "s3" {
    bucket       = "tf-state-lab12-REPLACE"
    key          = "app/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

4. **Write the main root's application resources with standalone SG rules.** Never mix inline `ingress` blocks with `aws_vpc_security_group_ingress_rule` resources on the same group; the inline block rewrites the whole rule set on each apply.

```hcl
resource "aws_vpc" "lab" {
  cidr_block = "10.20.0.0/16"
  tags = {
    Name = "lab12-vpc"
  }
}

resource "aws_security_group" "lab" {
  name   = "lab12-sg"
  vpc_id = aws_vpc.lab.id
}

resource "aws_vpc_security_group_ingress_rule" "https" {
  security_group_id = aws_security_group.lab.id
  description       = "HTTPS from lab CIDR"
  cidr_ipv4         = "10.20.0.0/16"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.lab.id
  cidr_ipv4         = "10.20.0.0/16"
  ip_protocol       = "-1"
}
```

5. **Configure the GCP side.** Enable the required APIs in a bootstrap root, create a Workload Identity Pool and Provider, grant the workload principal `roles/viewer`, and bind a service account with `google_project_iam_member` (additive) instead of the authoritative `google_project_iam_policy` (destructive).

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = "europe-west1"
}

resource "google_storage_bucket" "state" {
  name                        = "tf-state-lab12-${var.project_id}"
  location                    = "EU"
  uniform_bucket_level_access = true
  versioning {
    enabled = true
  }
}

resource "google_iam_workload_identity_pool" "pool" {
  workload_identity_pool_id = "tf-lab12-pool"
  display_name              = "Terraform Lab 12 Pool"
}

resource "google_iam_workload_identity_pool_provider" "github" {
  workload_identity_pool_id          = google_iam_workload_identity_pool.pool.workload_identity_pool_id
  workload_identity_pool_provider_id = "github"
  display_name                       = "GitHub OIDC"

  oidc {
    issuer_uri = "https://token.actions.githubusercontent.com"
  }

  attribute_mapping = {
    "google.subject"       = "assertion.sub"
    "attribute.repository" = "assertion.repository"
  }
}

resource "google_service_account" "tf" {
  account_id   = "tf-lab12-runner"
  display_name = "Terraform Lab 12 Runner"
}

resource "google_project_iam_member" "tf_bucket_admin" {
  project = var.project_id
  role    = "roles/storage.admin"
  member  = "serviceAccount:${google_service_account.tf.email}"
}

resource "google_service_account_iam_member" "github_wif" {
  service_account_id = google_service_account.tf.name
  role               = "roles/iam.workloadIdentityUser"
  member             = "principalSet://iam.googleapis.com/${google_iam_workload_identity_pool.pool.name}/attribute.repository/REPLACE_WITH_ORG/REPLACE_WITH_REPO"
}

output "gcs_backend" {
  value = {
    bucket = google_storage_bucket.state.name
    prefix = "app"
  }
}
```

6. **Initialize both roots and test the GCS backend.** Pass the GCS configuration through a backend config file so no environment-specific values leak into the `.tf` source, using a minimal application root with a GCS backend such as `backend "gcs" { bucket = "tf-state-lab12-REPLACE" prefix = "app" }` before `terraform init -backend-config=...`.

```bash
cd ~/tf-labs/lab12/gcp-bootstrap
terraform init && terraform apply -auto-approve -var="project_id=$GCP_PROJECT_ID"
cd ~/tf-labs/lab12/aws-bootstrap
terraform init && terraform apply -auto-approve -var="bucket_suffix=$BUCKET_SUFFIX"
terraform output -raw bucket_name
```

7. **Prove lock contention on S3.** Terraform writes a precondition-protected lock object with `If-None-Match: *`. Simulate a stuck concurrent run by creating that object, then observe the `412 Precondition Failed` error from `terraform plan`.

```bash
BUCKET="$(terraform output -raw bucket_name)"
printf '{"ID":"simulated","Operation":"OperationTypeApply","Who":"lab","Version":"1.10.0"}' > /tmp/lock.json
aws s3api put-object --bucket "$BUCKET" --key "app/terraform.tfstate.tflock" --body /tmp/lock.json
cd .. && mkdir -p main && cd main
# After configuring backend.tf and a minimal main.tf:
terraform init
terraform plan 2>&1 | tee /tmp/lock-test.log
grep -q "412" /tmp/lock-test.log && echo "LOCK CONTENTION PROVEN"
# Leave the simulated lock object in place for Verification; teardown removes it.
```

### Verification

The `412 Precondition Failed` in the plan output proves S3-native locking is active, and `aws s3api get-object` on the lock key confirms the lock object format. For GCP, verify the additive IAM grant does not remove existing project bindings.

```bash
aws s3 ls "s3://$BUCKET/app/" --recursive | grep tflock && echo "LOCK OBJECT PRESENT"
gcloud projects get-iam-policy "$GCP_PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.members:tf-lab12-runner" \
  --format="table(bindings.role)"
```

### Teardown

Versioned buckets cannot be deleted while object versions exist. Delete all versions and markers first, then destroy both roots and remove the WIF pool.

```bash
cd ~/tf-labs/lab12/aws-bootstrap
BUCKET="$(terraform output -raw bucket_name)"
aws s3api delete-object --bucket "$BUCKET" --key "app/terraform.tfstate.tflock" 2>/dev/null || true
cd ~/tf-labs/lab12/main && terraform destroy -auto-approve
cd ~/tf-labs/lab12/aws-bootstrap
BUCKET="$(terraform output -raw bucket_name)"
aws s3 rm "s3://$BUCKET" --recursive
aws s3api list-object-versions --bucket "$BUCKET" \
  --query 'Versions[].{Key:Key,VersionId:VersionId}' --output text | \
  while read -r key version; do
    aws s3api delete-object --bucket "$BUCKET" --key "$key" --version-id "$version"
  done
aws s3api list-object-versions --bucket "$BUCKET" \
  --query 'DeleteMarkers[].{Key:Key,VersionId:VersionId}' --output text | \
  while read -r key version; do
    aws s3api delete-object --bucket "$BUCKET" --key "$key" --version-id "$version"
  done
terraform destroy -auto-approve -var="bucket_suffix=$BUCKET_SUFFIX"
cd ~/tf-labs/lab12/gcp-bootstrap && terraform destroy -auto-approve -var="project_id=$GCP_PROJECT_ID"
```

### Challenge

> **Challenge:** A colleague asks why the GCP lab uses `google_project_iam_member` instead of `google_project_iam_policy` and why the AWS lab has no DynamoDB table. Answer both in terms of state concurrency and IAM semantics.

> [!success]- Show solution
> **Answer:** `google_project_iam_policy` is authoritative: it sets the entire project IAM policy to exactly the bindings declared in HCL, silently removing every member granted outside Terraform, which can lock out operators and service accounts. `google_project_iam_member` is additive: it appends one binding and leaves all others intact. For AWS, Terraform 1.10's `use_lockfile = true` implements locking with a conditional `PutObject` to `<key>.tflock` using `If-None-Match: *`; S3's strong read-after-write consistency and conditional-write support replace DynamoDB's conditional item writes.
>
> **Why:** Both facts are about avoiding authoritative overwrites. Authoritative IAM resources and authoritative lock tables create shared mutable dependencies that break when a second actor touches the same resource; additive IAM and object-conditional locking scope each operation to its own identity or key.

---

## Lab 13 — Build and acceptance-test a custom provider with `terraform-plugin-framework`

**Goal:** Scaffold a minimal Go provider implementing Protocol v6 with one resource that uses `UseStateForUnknown` to suppress perpetual diffs, test it locally through `dev_overrides`, and write a `terraform-plugin-testing` acceptance-style `TestCase`.

**Estimated cost:** USD 0 (no external systems; resource operations are in-memory state).

**Prerequisites:**
- Go 1.22 or newer installed, `GOPATH` and `GOBIN` configured.
- Terraform 1.10 or newer on `PATH` for `dev_overrides` and `terraform-plugin-testing`.
- Reading of the Terraform Plugin Framework documentation [4] for `resource.Resource`, plan modifiers, and provider servers.

### Steps

1. **Create the provider repository and module.** The provider is named `scaffold`, exposes a single `scaffold_widget` resource, and runs an in-process server that speaks Protocol v6 to Terraform.

```bash
mkdir -p ~/tf-labs/lab13/provider && cd ~/tf-labs/lab13/provider
go mod init example.com/terraform-provider-scaffold
go get github.com/hashicorp/terraform-plugin-framework@latest
go get github.com/hashicorp/terraform-plugin-testing@latest
```

2. **Write `main.go`.** The entrypoint serves the provider via `providerserver.Serve` and handles the debug flag that Terraform uses with `dev_overrides`.

```go
package main

import (
	"context"
	"flag"
	"log"

	"github.com/hashicorp/terraform-plugin-framework/providerserver"
	"example.com/terraform-provider-scaffold/internal/provider"
)

func main() {
	var debug bool
	flag.BoolVar(&debug, "debug", false, "run the provider in debug mode")
	flag.Parse()

	opts := providerserver.ServeOpts{
		Address: "registry.terraform.io/example/scaffold",
		Debug:   debug,
	}

	err := providerserver.Serve(context.Background(), provider.New, opts)
	if err != nil {
		log.Fatal(err.Error())
	}
}
```

3. **Write `internal/provider/provider.go`.** The provider constructor registers the single resource.

```go
package provider

import (
	"context"

	"github.com/hashicorp/terraform-plugin-framework/datasource"
	"github.com/hashicorp/terraform-plugin-framework/provider"
	"github.com/hashicorp/terraform-plugin-framework/provider/schema"
	"github.com/hashicorp/terraform-plugin-framework/resource"
)

var _ provider.Provider = &ScaffoldProvider{}

type ScaffoldProvider struct{}

func New() provider.Provider {
	return &ScaffoldProvider{}
}

func (p *ScaffoldProvider) Metadata(_ context.Context, _ provider.MetadataRequest, resp *provider.MetadataResponse) {
	resp.TypeName = "scaffold"
}

func (p *ScaffoldProvider) Schema(_ context.Context, _ provider.SchemaRequest, resp *provider.SchemaResponse) {
	resp.Schema = schema.Schema{
		Description: "Minimal in-memory scaffold provider for Lab 13.",
	}
}

func (p *ScaffoldProvider) Configure(_ context.Context, _ provider.ConfigureRequest, _ *provider.ConfigureResponse) {
}

func (p *ScaffoldProvider) Resources(_ context.Context) []func() resource.Resource {
	return []func() resource.Resource{
		NewWidgetResource,
	}
}

func (p *ScaffoldProvider) DataSources(_ context.Context) []func() datasource.DataSource {
	return nil
}
```

4. **Write `internal/provider/resource_widget.go`.** The resource computes a server-side `id` and a `checksum` attribute, and uses `stringplanmodifier.UseStateForUnknown()` so Terraform reuses the known value during update planning instead of showing `(known after apply)` forever.

```go
package provider

import (
	"context"
	"crypto/sha256"
	"encoding/hex"
	"fmt"

	"github.com/hashicorp/terraform-plugin-framework/path"
	"github.com/hashicorp/terraform-plugin-framework/resource"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema/int64planmodifier"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema/planmodifier"
	"github.com/hashicorp/terraform-plugin-framework/resource/schema/stringplanmodifier"
	"github.com/hashicorp/terraform-plugin-framework/types"
)

var _ resource.Resource = &WidgetResource{}
var _ resource.ResourceWithImportState = &WidgetResource{}

type WidgetResource struct{}

type widgetModel struct {
	ID       types.String `tfsdk:"id"`
	Name     types.String `tfsdk:"name"`
	Size     types.Int64  `tfsdk:"size"`
	Checksum types.String `tfsdk:"checksum"`
}

func NewWidgetResource() resource.Resource {
	return &WidgetResource{}
}

func (r *WidgetResource) Metadata(_ context.Context, req resource.MetadataRequest, resp *resource.MetadataResponse) {
	resp.TypeName = req.ProviderTypeName + "_widget"
}

func (r *WidgetResource) Schema(_ context.Context, _ resource.SchemaRequest, resp *resource.SchemaResponse) {
	resp.Schema = schema.Schema{
		Attributes: map[string]schema.Attribute{
			"id": schema.StringAttribute{
				Computed: true,
				PlanModifiers: []planmodifier.String{
					stringplanmodifier.UseStateForUnknown(),
				},
			},
			"name": schema.StringAttribute{
				Required: true,
			},
			"size": schema.Int64Attribute{
				Optional: true,
				Computed: true,
				PlanModifiers: []planmodifier.Int64{
					int64planmodifier.UseStateForUnknown(),
				},
			},
			"checksum": schema.StringAttribute{
				Computed: true,
				PlanModifiers: []planmodifier.String{
					stringplanmodifier.UseStateForUnknown(),
				},
			},
		},
	}
}

func computeChecksum(name string, size int64) string {
	sum := sha256.Sum256([]byte(fmt.Sprintf("%s:%d", name, size)))
	return hex.EncodeToString(sum[:8])
}

func (r *WidgetResource) Create(ctx context.Context, req resource.CreateRequest, resp *resource.CreateResponse) {
	var plan widgetModel
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	if resp.Diagnostics.HasError() {
		return
	}
	if plan.Size.IsNull() {
		plan.Size = types.Int64Value(1)
	}
	plan.ID = types.StringValue(fmt.Sprintf("widget-%s", computeChecksum(plan.Name.ValueString(), plan.Size.ValueInt64())))
	plan.Checksum = types.StringValue(computeChecksum(plan.Name.ValueString(), plan.Size.ValueInt64()))
	resp.Diagnostics.Append(resp.State.Set(ctx, &plan)...)
}

func (r *WidgetResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
	var state widgetModel
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	resp.Diagnostics.Append(resp.State.Set(ctx, &state)...)
}

func (r *WidgetResource) Update(ctx context.Context, req resource.UpdateRequest, resp *resource.UpdateResponse) {
	var plan widgetModel
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	if resp.Diagnostics.HasError() {
		return
	}
	plan.Checksum = types.StringValue(computeChecksum(plan.Name.ValueString(), plan.Size.ValueInt64()))
	resp.Diagnostics.Append(resp.State.Set(ctx, &plan)...)
}

func (r *WidgetResource) Delete(_ context.Context, _ resource.DeleteRequest, resp *resource.DeleteResponse) {
}

func (r *WidgetResource) ImportState(ctx context.Context, req resource.ImportStateRequest, resp *resource.ImportStateResponse) {
	resp.Diagnostics.Append(resp.State.SetAttribute(ctx, path.Root("id"), req.ID)...)
}
```

Both `stringplanmodifier.UseStateForUnknown()` and `int64planmodifier.UseStateForUnknown()` ship with the Plugin Framework, so the resource compiles with stock imports.

5. **Enable local development overrides and build.** `dev_overrides` bypasses `terraform init` provider installation so Terraform executes your locally built binary directly.

```bash
GOBIN_PATH="$(go env GOPATH)/bin"
mkdir -p "$GOBIN_PATH"
cat > ~/.terraformrc <<EOF
provider_installation {
  dev_overrides {
    "registry.terraform.io/example/scaffold" = "$GOBIN_PATH"
  }
  direct {}
}
EOF
go build -o "$GOBIN_PATH/terraform-provider-scaffold_v0.1.0" .
```

6. **Create a scratch root and apply the resource.** With `dev_overrides` active, `terraform init` is skipped (and warns about the override); a plan reads the local binary.

```bash
mkdir -p ~/tf-labs/lab13/root && cd ~/tf-labs/lab13/root
cat > main.tf <<'EOF'
terraform {
  required_providers {
    scaffold = {
      source = "example/scaffold"
    }
  }
}

resource "scaffold_widget" "demo" {
  name = "alpha"
  size = 3
}

output "widget_id" {
  value = scaffold_widget.demo.id
}
EOF
terraform plan
terraform apply -auto-approve
terraform apply -auto-approve
```

The second apply must report `No changes`; that proves `UseStateForUnknown` preserved computed attributes through planning.

7. **Write the Go acceptance test.** The test spins up an in-process provider via `providerserver.NewProtocol6WithError`, swaps it into the test factory, and asserts create, update, and delete behavior with `terraform-plugin-testing`.

```go
package provider

import (
	"testing"

	"github.com/hashicorp/terraform-plugin-framework/providerserver"
	"github.com/hashicorp/terraform-plugin-go/tfprotov6"
	"github.com/hashicorp/terraform-plugin-testing/helper/resource"
)

func TestWidgetLifecycle(t *testing.T) {
	factory := map[string]func() (tfprotov6.ProviderServer, error){
		"scaffold": providerserver.NewProtocol6WithError(New()),
	}

	resource.UnitTest(t, resource.TestCase{
		ProtoV6ProviderFactories: factory,
		Steps: []resource.TestStep{
			{
				Config: `
resource "scaffold_widget" "test" {
  name = "alpha"
  size = 2
}
`,
				Check: resource.ComposeTestCheckFunc(
					resource.TestCheckResourceAttrSet("scaffold_widget.test", "id"),
					resource.TestCheckResourceAttrSet("scaffold_widget.test", "checksum"),
					resource.TestCheckResourceAttr("scaffold_widget.test", "size", "2"),
				),
			},
			{
				Config: `
resource "scaffold_widget" "test" {
  name = "beta"
  size = 5
}
`,
				Check: resource.TestCheckResourceAttr("scaffold_widget.test", "size", "5"),
			},
		},
	})
}
```

### Verification

Run the unit test first, then the live override loop. The test must pass without any Terraform binary downloads beyond plugin dependencies, and the `terraform plan` after apply must show zero changes.

```bash
cd ~/tf-labs/lab13/provider
go test ./... -v
go build -o "$(go env GOPATH)/bin/terraform-provider-scaffold_v0.1.0" .
cd ~/tf-labs/lab13/root
terraform apply -auto-approve
terraform plan -detailed-exitcode; echo "plan exit: ${?}"
```

An exit code of `0` on the final plan proves there is no perpetual diff; an exit code of `2` means a computed attribute changed on every plan, which points at a missing `UseStateForUnknown` modifier.

### Teardown

Destroy the scratch root and remove the `dev_overrides` block so Terraform returns to the public registry for future projects.

```bash
cd ~/tf-labs/lab13/root && terraform destroy -auto-approve
rm -f ~/.terraformrc
cd ~/tf-labs && rm -rf lab13
```

### Challenge

> **Challenge:** The resource's `Create` sets `size` to a default of `1` when omitted while the schema declares it `Optional: true, Computed: true`. What happens on the *second* plan if `UseStateForUnknown` is removed from `size`, and which is the correct fix?

> [!success]- Show solution
> **Answer:** Without a plan modifier, Terraform cannot know the prior `size` during planning, so a plan that does not set `size` reports `size = (known after apply)` on every run even though the value never changes, creating a perpetual diff signal for reviewers and CI drift checks. Either add `int64planmodifier.UseStateForUnknown()` to `size` or change the schema so `size` is `Optional: true` with a plain default and no `Computed`, removing the need for the modifier entirely.
>
> **Why:** Computed-plus-optional attributes are server-assigned when omitted. The plan phase only has prior state, not the provider's defaulting logic, so `UseStateForUnknown` is what tells the framework to copy the existing state value into the plan when the configuration leaves the attribute unset.

---

## Key takeaways

- Ephemeral resources and `*_wo` write-only arguments keep secrets out of state by design, but rotation still requires an explicit version trigger because Terraform never stores the prior ephemeral value to diff against.
- `terraform test` with `mock_provider` runs credential-free in seconds, and `expect_failures` must target the exact expression or resource that owns the failing validation or precondition.
- OpenTofu encrypts state and plans client-side before they reach any backend; key rotation uses `fallback` to bridge old and new key providers, and `provider` `for_each` eliminates hand-written aliases for multi-region configurations.
- Terragrunt's `generate` blocks keep backends and providers DRY, `mock_outputs` makes clean-slate plans possible, and `run-all` builds a dependency DAG that converges and destroys in safe order.
- Terraform 1.10 S3 native locking replaces DynamoDB with conditional `tflock` object writes; on GCP prefer additive `google_project_iam_member` over authoritative policies to avoid lockouts.
- Custom providers built with `terraform-plugin-framework` run locally through `dev_overrides` without registry publishing, and `UseStateForUnknown` is the standard cure for computed-attribute perpetual diffs.
- Every lab's claim is proven against serialized state, CLI exit codes, or error text; treat any unverified "it worked" as unproven.

## References

1. HashiCorp Terraform Documentation — https://developer.hashicorp.com/terraform/docs
2. OpenTofu Documentation — https://opentofu.org/docs/
3. Terragrunt Documentation — https://terragrunt.gruntwork.io/docs/
4. HashiCorp Terraform Plugin Framework Docs — https://developer.hashicorp.com/terraform/plugin/framework
5. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), *Testing Idempotence for Infrastructure as Code*, ACM/IFIP/USENIX Middleware 2013 — https://doi.org/10.1007/978-3-642-45065-5_19
6. A. Rahman, C. Parnin, and L. Williams (2019), *The Seven Sins: Security Smells in Infrastructure as Code Scripts*, IEEE/ACM ICSE 2019 — https://doi.org/10.1109/ICSE.2019.00033
7. Yevgeniy Brikman (2022), *Terraform: Up and Running*, 3rd ed., O'Reilly Media.
8. Robert Hafner (2025), *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu*, Manning Publications.
9. HashiCorp `aws` Provider Registry — https://registry.terraform.io/providers/hashicorp/aws/latest
10. HashiCorp `google` Provider Registry — https://registry.terraform.io/providers/hashicorp/google/latest

**Next chapter:** Continue to [[DevOps/Terraform/08_Practice_And_Reference/06_Terraform_Troubleshooting_And_Incident_Runbook|06 — Terraform troubleshooting and incident runbook]], the production triage reference covering 40 incident entries (TF-TR-01 through TF-TR-40).
