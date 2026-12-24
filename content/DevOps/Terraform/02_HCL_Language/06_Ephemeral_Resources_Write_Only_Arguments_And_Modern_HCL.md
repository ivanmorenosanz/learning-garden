---
tags: [terraform, opentofu, hcl, ephemeral, write-only, secrets, provider-functions, learning]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Robert Hafner, Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu (Manning)"
  - "Robert Glenn, Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform (O'Reilly)"
  - "Mark Tinderholt, Mastering Terraform (Packt)"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed. (O'Reilly)"
  - "D. Sokolowski and G. Salvaneschi (2023), Towards Reliable Infrastructure as Code, IEEE ICSA-C 2023"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, ICSE 2020"
  - "R. Opdebeeck, A. Zerouali, and C. De Roover (2023), Infrastructure-as-Code Ecosystems, Springer"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), Zero Trust Architecture, NIST SP 800-207"
  - "HashiCorp Terraform Documentation, https://developer.hashicorp.com/terraform/docs"
  - "Terraform Ephemeral Resources Documentation, https://developer.hashicorp.com/terraform/language/resources/ephemeral"
  - "OpenTofu Ephemeral Resources Documentation, https://opentofu.org/docs/language/resources/ephemeral/"
  - "HashiCorp Terraform Plugin Framework Docs, https://developer.hashicorp.com/terraform/plugin/framework"
  - "OpenTofu Documentation, https://opentofu.org/docs/"
---

# 06. Ephemeral resources, write-only arguments, and modern HCL (Terraform 1.10–1.14 and OpenTofu 1.8–1.11)

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 2 — HCL Language|Theme 2 — HCL Language]] · Prev: [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources|05 — Utility providers and state-only resources]] · Next: [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks|01 — DAG, dependencies, lifecycle, and checks]]

> [!abstract] Abstract
> For a decade, Terraform's `sensitive = true` marker redacted secrets from CLI output while still writing them in plaintext to `terraform.tfstate` and to saved plan files, a gap that security-smell studies of real IaC repositories repeatedly identify as a high-severity defect class [6], [7]. Terraform 1.10 introduced **ephemeral resources and values**, Terraform 1.11 added **write-only arguments** (`*_wo` paired with `*_wo_version`), and OpenTofu 1.11 shipped equivalents, completing a type-level lattice that keeps secret material out of both state and plan artifacts [1], [10]. This chapter formalizes the $\text{Plain} \sqsubset \text{Sensitive} \sqsubset \text{Ephemeral}$ taint lattice, traces the plugin-protocol `Open`, `Renew`, and `Close` lifecycle, derives the propagation rules for ephemeral values across module boundaries and expressions, and surveys the wider modern HCL surface: provider-defined functions, OpenTofu early evaluation, `for_each` on provider blocks, Terraform 1.12 identity-based imports, short-circuit logical operators, and Terraform 1.14 Actions and `list` query blocks (`.tfquery.hcl`).

**In one sentence:** `sensitive = true` only hides a value from your terminal, whereas ephemeral resources and write-only arguments make the engine guarantee that a secret never enters state or plan storage at all.

**If you remember only one thing:** A secret is safe in Terraform only when it flows from an ephemeral source, through an ephemeral-only expression, into a write-only argument or provider configuration, and never through a managed resource attribute, output, local that escapes, or saved plan.

> [!info] New to ephemeral values?
> Imagine a valet key. A **sensitive** value is a piece of paper inside an envelope: the valet can still read it by opening the envelope, and if the envelope is copied (state or plan), the secret is copied too. An **ephemeral** value is a whispered instruction that exists only while the valet is walking from the key desk to your car; nothing is written on paper, and once the door opens the whisper is gone.

## 1. The plaintext leak that `sensitive = true` never fixed

Before ephemeral values, the standard Terraform answer to secret handling was to mark variables and outputs `sensitive = true`. That marker affects **presentation only**: it redacts values in plan and apply logs and refuses to display them in outputs. It does not change what the engine persists. Every resource argument still lands in `terraform.tfstate`, including database administrator passwords, storage account keys, and private keys, and every saved binary plan (`terraform plan -out=tfplan`) embeds the planned attribute values in plaintext.

The consequence is well known in empirical IaC security research. The *Seven Sins* study of infrastructure-as-code scripts identifies hard-coded secrets and insecure defaults as recurring high-severity smells [6], and the *Gang of Eight* defect taxonomy classifies secret exposure in state and configuration as a primary defect category [7]. Tool-ecosystem studies likewise note that secret handling differs across engines and formats, so portability claims must be checked against each engine's state guarantees [5]. The practical pattern that grew around this limitation — fetching a secret with a `data` source such as `azurerm_key_vault_secret` — is equally broken: data source attributes are also persisted in state, so the secret you carefully pulled from a vault is now copied into your backend bucket [9].

*Table 1: Where secret material lands under the three mechanisms.*

| Mechanism | CLI output | Saved plan file | `terraform.tfstate` | Rotation honored by engine |
|---|---|---|---|---|
| Plain variable or resource attribute | Visible | Plaintext | Plaintext | Not applicable |
| `sensitive = true` on variable or output | Redacted | Plaintext | Plaintext | Not applicable |
| `data` source lookup | Redacted if sensitive | Plaintext | Plaintext | No; re-read on refresh |
| Ephemeral resource or value | Available only during run | Absent | Absent | Derived from `ephemeral` attributes |
| Write-only argument (`*_wo`) | Redacted | Not stored | Not stored | Yes, via `*_wo_version` bump |

The critical distinction in Table 1 is the third and fourth columns. A secret is truly **zero-secret-in-state** only when both the state file and any persisted plan artifact contain no plaintext copy. Achieving that requires two cooperating halves: an *ephemeral source* that yields the value at apply time, and a *write-only destination* that accepts the value without recording it. Ephemeral resources alone solve reads; write-only arguments alone solve writes; the combination closes the loop.

> [!warning] Production / Exam trap
> Marking a variable `sensitive = true` and placing it in `terraform.tfvars` still leaks it in two places: the variable file in Git and the state file after apply. Sensitivity is redaction, not encryption, and it never changes the fact that managed resource attributes are persisted.

## 2. The taint lattice and propagation algebra

Modern HCL treats secrecy as a type-system dimension, not a display hint. Every value in an expression carries one of three taint levels, ordered as $\text{Plain} \sqsubset \text{Sensitive} \sqsubset \text{Ephemeral}$. The inference rule for combining values takes the least upper bound (join):

$$\tau(e_1 \oplus e_2) = \operatorname{join}(\tau(e_1), \tau(e_2))$$

Here $\tau$ is the taint level of an expression, $\oplus$ is any HCL operator or function, and $\operatorname{join}$ returns the highest taint among operands, so combining a plain value with an ephemeral value yields an ephemeral result. The engine enforces a *context restriction* on consumption: an ephemeral value may only be consumed by contexts declared ephemeral-safe, otherwise the configuration fails validation rather than silently downgrading the taint.

Formally, if $C$ is the set of consumption contexts, the allowed subset is:

$$C_{\text{ephemeral}} = \{ \text{ephemeral block}, \text{provider block}, \text{connection block}, \text{provisioner block}, \text{write-only argument}, \text{ephemeral variable}, \text{ephemeral output}, \text{locals} \}$$

The important subtlety in this algebra is what happens to a **local value**. Locals may reference ephemeral values, but the local itself becomes ephemeral for propagation purposes, and it may then only be read inside an ephemeral-safe context. The same rule applies transitively through `for` expressions, conditionals, and function calls: taint is never laundered by an intermediate name.

*Table 2: Taint levels, guarantees, and allowed destinations.*

| Level | CLI display | State and plan persistence | Allowed destinations | Typical source |
|---|---|---|---|---|
| Plain | Visible | Persisted | Anywhere | Literals, non-secret IDs |
| Sensitive | Redacted | Persisted | Anywhere | User preference, legacy compatibility |
| Ephemeral | Available only during run | Never persisted | Ephemeral-safe contexts only | Ephemeral resources, ephemeral inputs |

The lattice also explains why ephemeral values are intentionally awkward to use. If an ephemeral value could flow into an ordinary resource attribute, the engine would either have to persist it or silently break planning, so it refuses the expression at validation time [2], [3]. The strictness is the guarantee: a configuration that passes validation has statically proven that no ephemeral value reaches state through a managed resource attribute [4].

> [!question]- Think first: A local value reads an ephemeral secret, then a regular `azurerm_storage_account` resource references that local for its `primary_access_key`. Does validation pass, fail, or pass with redacted state?
> **Solution:** Validation fails. The local inherits the ephemeral taint, and a managed resource attribute is not an ephemeral-safe destination, so the engine rejects the reference rather than persisting the secret.

## 3. The `ephemeral` block lifecycle

An ephemeral resource is declared with an `ephemeral` block and is provided by providers that implement the plugin-protocol extensions for ephemeral resources. Unlike managed resources, ephemeral resources have no state identity, no `terraform import`, no `destroy` event, and no drift tracking between runs. They are instantiated at the point the engine needs their attributes and discarded at the end of the operation.

Figure 1 shows the three-phase plugin lifecycle that every ephemeral resource implementation exposes:

```mermaid
sequenceDiagram
    participant Engine as Terraform or OpenTofu engine
    participant Provider as Provider plugin (gRPC)
    participant Vault as Secret backend (Key Vault or Vault)
    Engine->>Provider: Open (configuration and context)
    Provider->>Vault: Authenticate and fetch secret
    Vault-->>Provider: Secret payload and lease
    Provider-->>Engine: Ephemeral result plus renewal token
    alt Lease nearing expiry during long apply
        Engine->>Provider: Renew (renewal token)
        Provider->>Vault: Extend lease
        Provider-->>Engine: Fresh lease expiry
    end
    Engine->>Provider: Close (release token)
    Provider->>Vault: Revoke or close session (optional)
```

*Figure 1: The Open, Renew, and Close lifecycle of an ephemeral resource across the plugin protocol.*

The three operations have precise semantics. **Open** is called during planning or apply to materialize the value and may return a private renewal token. **Renew** is optional and lets long-running operations extend a short-lived lease before it expires mid-apply. **Close** is always called when the operation ends, even on failure, and is the only correct place to revoke leases or close connections. Because the engine never stores ephemeral results, a fresh run always calls `Open` again; there is no cached value to go stale.

```hcl
# Ephemeral resource: fetched during the run, never written to state
ephemeral "azurerm_key_vault_secret" "db_admin_password" {
  name         = "pg-admin-password"
  key_vault_id = azurerm_key_vault.app.id
}

# Ephemeral variable: caller-supplied at run time, excluded from state
variable "db_admin_password" {
  type      = string
  sensitive = true
  ephemeral = true
}
```

Ephemeral variables and outputs extend the mechanism across module boundaries. A variable marked `ephemeral = true` makes a *candidate* ephemeral: if the caller passes an ephemeral value, the taint propagates; if the caller passes a plain value, the variable is only as tainted as its input. An output marked `ephemeral = true` allows a child module to hand an ephemeral value back to the parent without violating the destination restriction. This is the module-boundary contract that makes ephemeral values compositional.

## 4. Write-only arguments and rotation with `*_wo_version`

Ephemeral resources solve the read path, but a managed resource attribute such as `administrator_password` still persists whatever you assign [12]. **Write-only arguments** solve the write path. A provider marks certain input attributes as write-only by exposing a pair of arguments: the value argument ends in `_wo` and the companion version argument ends in `_wo_version`. Write-only values are sent to the cloud API during apply and are never stored in state or plans.

Because the engine cannot detect a change in a value it never stored, it needs an explicit signal to re-send the secret. That signal is the version argument: incrementing `administrator_password_wo_version` (a plain integer stored in state) tells the engine that the write-only value changed and the API call must be issued again. This is a deliberate design trade-off — the engine stores only a non-sensitive counter, not the secret, while still supporting rotation.

Consider the PostgreSQL and SQL examples below. The password flows from an ephemeral resource directly into a write-only argument, and only the version counter is persisted:

```hcl
ephemeral "azurerm_key_vault_secret" "pg_password" {
  name         = "pg-admin-password"
  key_vault_id = azurerm_key_vault.app.id
}

resource "azurerm_postgresql_flexible_server" "orders" {
  name                = "pg-orders-prod-euwe"
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  version             = "16"
  sku_name            = "GP_Standard_D4ds_v5"
  storage_mb          = 131072

  administrator_login               = "pgadmin"
  administrator_password_wo         = ephemeral.azurerm_key_vault_secret.pg_password.value
  administrator_password_wo_version = var.pg_password_version
}

# Azure SQL equivalent: password is write-only, version triggers rotation
resource "azurerm_mssql_server" "ledger" {
  name                         = "sql-ledger-prod-euwe"
  resource_group_name          = azurerm_resource_group.app.name
  location                     = azurerm_resource_group.app.location
  version                      = "12.0"
  administrator_login                     = "sqladmin"
  administrator_login_password_wo         = ephemeral.azurerm_key_vault_secret.pg_password.value
  administrator_login_password_wo_version = var.pg_password_version
}
```

Rotation becomes an explicit, auditable operation. Bump `var.pg_password_version` from `1` to `2` in the same pull request that rotates the secret in Key Vault; the engine sees a changed version counter and reissues the API call with the new ephemeral password, while state continues to hold only the integer `2`. If you forget to bump the version, the resource will not update even though the vault secret changed — a failure mode that is loud in code review but silent at runtime.

```mermaid
flowchart LR
    A["Key Vault secret updated"] --> B["Pull request bumps pg_password_version"]
    B --> C["Plan sees write-only version change"]
    C --> D["Apply opens ephemeral resource"]
    D --> E["API call sends new password"]
    E --> F["State stores version integer only"]
```

*Figure 2: Rotation flow for a write-only database password driven by an ephemeral resource and a version counter.*

**Bad:** Using `administrator_password = data.azurerm_key_vault_secret.password.value` with `sensitive = true`, then hoping state-file encryption solves the problem after the secret is already in the backend.

**Good:** Using `ephemeral "azurerm_key_vault_secret"` feeding `administrator_password_wo` with an explicit `administrator_password_wo_version` rotation counter, so secrets never enter state or plan artifacts.

> [!question]- Think first: A team rotates the database password in Key Vault but forgets to increment `administrator_password_wo_version`. The apply reports no changes. Why is this expected behavior rather than a provider bug?
> **Solution:** The engine never stored the old write-only password, so it cannot compare the new secret to the old one. The version integer is the only persisted signal of change, so without a bump the engine correctly concludes nothing it tracks has changed.

## 5. Provider-defined functions: running logic inside the provider

Provider-defined functions extend HCL's built-in function set with functions implemented by providers [13]. They are called with the `provider::` namespace prefix, for example `provider::azurerm::parse_resource_id`, `provider::aws::arn_parse`, or `provider::kubernetes::manifest_decode` [14], [15]. They were introduced in Terraform 1.8 and are supported by OpenTofu, with coverage growing as providers adopt the plugin-framework function interface [11].

Provider functions are useful because they encode cloud-specific parsing and normalization without asking users to reimplement regular expressions in HCL. Parsing an Azure resource ID into subscription, resource group, and resource name, or decoding a Kubernetes manifest into a map, is deterministic logic that belongs next to the provider schema that defines the resource format.

```hcl
locals {
  # Parse an Azure resource ID into structured components
  rg_id = provider::azurerm::parse_resource_id(
    azurerm_resource_group.app.id
  )

  # Decode a Kubernetes manifest YAML document into an HCL object
  manifest = provider::kubernetes::manifest_decode(file("${path.module}/manifests/app.yaml"))

  # Parse an AWS ARN without hand-written regex
  arn = provider::aws::arn_parse("arn:aws:iam::123456789012:role/app-prod")
}
```

*Table 3: Modern HCL and engine features across Terraform and OpenTofu.*

| Feature | Terraform version | OpenTofu version | Engineering impact |
|---|---|---|---|
| Ephemeral resources and values | 1.10 | 1.11 | Zero secret in state and plan for reads |
| Ephemeral variables and outputs | 1.10 | 1.11 | Secrets cross module boundaries without persistence |
| Write-only arguments and `_wo_version` | 1.11 | 1.11 | Zero secret in state and plan for writes |
| Provider-defined functions (`provider::`) | 1.8 | 1.8 | Cloud-specific parsing inside HCL |
| Early evaluation in backend and module source | Not supported | 1.8 | Parameterized backends and module sources |
| `for_each` on `provider` blocks | Not supported | 1.9 | Multiple provider configurations without copy-paste |
| Identity-based `import` blocks | 1.12 | Roadmap parity | Import by cloud identity and human-friendly ID |
| Short-circuit logical operators | 1.12 | Compatible semantics | Avoid evaluating fragile branches |
| Actions and `list` query blocks (`.tfquery.hcl`) | 1.14 | Not yet available | Lifecycle operations and querying without state |
| Native `terraform test` | 1.6 | Compatible framework | Unit and integration tests in HCL |

> [!tip] Expert corner
> Provider-defined functions are pure from the engine's perspective: they receive evaluated arguments and return values during expression evaluation. Avoid calling them on values that only exist at apply time when you need them during planning, because plan-time evaluation of an unknown value yields an unknown result rather than an error.

## 6. OpenTofu early evaluation and provider `for_each`

OpenTofu 1.8 introduced **early evaluation**: variables and locals may be evaluated before the graph is built when they are needed in blocks that Terraform historically forced to be static, namely `backend`, `encryption`, and `module.source` [11]. This enables one codebase to parameterize its state backend per environment or tenant, and to select module sources dynamically, without generating wrapper files or invoking templating tools.

```hcl
# OpenTofu 1.8+: variables and locals are evaluated for backend configuration
variable "environment" {
  type = string
}

locals {
  state_key = "env/${var.environment}/terraform.tfstate"
}

terraform {
  backend "s3" {
    bucket = "example-opentofu-state"
    key    = local.state_key
    region = "eu-west-1"
  }
}
```

OpenTofu 1.9 added **`for_each` on `provider` blocks**, allowing one provider configuration to be instantiated across a map of regions or subscriptions [11]. This reduces the copy-paste of near-identical provider blocks and pairs naturally with `for_each` on resources and modules, where the resource expression selects the matching provider alias.

```hcl
# OpenTofu 1.9+: one provider configuration per region
locals {
  regions = {
    primary = "westeurope"
    dr      = "northeurope"
  }
}

provider "azurerm" {
  alias           = "regional"
  for_each        = local.regions
  subscription_id = var.subscription_id
  features {}
}

resource "azurerm_resource_group" "regional" {
  for_each = local.regions
  provider = azurerm.regional[each.key]
  name     = "rg-app-${each.key}"
  location = each.value
}
```

Terraform does not offer `for_each` on provider blocks; teams either generate provider files with a code generator or keep a fixed set of alias blocks. Knowing this divergence prevents a common migration surprise when trying to run the same codebase on both engines.

## 7. Terraform 1.12–1.14: identity imports, short-circuit logic, Actions, and queries

Terraform 1.12 introduced **identity-based `import` blocks**, where a resource's cloud identity can be expressed explicitly and human-readably, improving on opaque state addresses [9]. The same release added **short-circuit evaluation for the logical operators** `&&` and `||`, so a guard such as `var.enabled && var.settings.require_tls` no longer fails evaluating the right operand when `var.enabled` is false and `var.settings` is null. This matters in dynamic blocks and conditional expressions that previously needed `try()` or `can()` wrappers.

```hcl
locals {
  require_tls = var.enabled && var.settings.require_tls
}

# Terraform 1.12+: short-circuit prevents null access when enabled is false
# Identity-based import: human-readable cloud identifier
import {
  to = azurerm_storage_account.audit
  id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-app-prod/providers/Microsoft.Storage/storageAccounts/stauditprod"
}
```

Terraform 1.14 raised the abstraction level again with **Actions** and **Terraform Search** (`list` query blocks). Actions are provider-implemented lifecycle operations declared in `action` blocks and invoked with `-invoke` or `action_trigger` without modelling a resource, for example triggering a backup, rotating a credential, or invoking a failover on a managed service. `list` blocks live in separate `.tfquery.hcl` files and let `terraform query` enumerate real infrastructure from a provider without importing it into state, which supports inventory, auditing, and bulk-import workflows. These features are Terraform-only as of the 2026 release train; OpenTofu has not yet shipped equivalents, so designs that depend on them are not portable.

```hcl
# unmanaged.tfquery.hcl (Terraform 1.14+, run with: terraform query)
list "azurerm_resource_group" "all" {
  provider = azurerm
  limit    = 100

  config {
    # Provider-specific filters belong in this config block.
  }
}
```

*Figure 3 maps how the feature sets overlap between the two engines, so teams can plan portable code against the intersection.*

```mermaid
flowchart TD
    A["Portable intersection (Terraform and OpenTofu)"] --> B["HCL2 language, providers, state model"]
    A --> C["Provider-defined functions"]
    A --> D["Ephemeral values and write-only arguments"]
    E["Terraform-only (1.12 to 1.14+)"] --> F["Identity-based import blocks"]
    E --> G["Short-circuit logical operators"]
    E --> H["Actions and list query blocks"]
    I["OpenTofu-only (1.8 to 1.11+)"] --> J["Early evaluation in backend and module source"]
    I --> K["for_each on provider blocks"]
    I --> L["Native state encryption"]
```

*Figure 3: Feature footprint of portable HCL versus engine-specific extensions in Terraform and OpenTofu.*

## 8. Provable zero-secret-in-state in practice

The engineering payoff of the lattice and write-only arguments is that zero-secret-in-state becomes a property you can verify rather than a policy you hope holds. Verification is mechanical: after an apply, grep the state JSON and the saved plan artifact for the known secret prefix, and inspect the configuration graph for any path from an ephemeral value into a non-ephemeral destination.

The full end-to-end pattern uses an ephemeral resource as the source, write-only arguments as the sink, version counters for rotation, and native tests or policy checks to prevent regressions. Because the engine rejects illegal flows at validation time, most violations are caught before apply; the remaining risk is plaintext secrets committed in variable files or baked into container images through provisioners, which is why the zero-trust principle of minimizing stored credentials still applies to the surrounding pipeline [8].

**Bad:** Storing a database password as `var.admin_password`, referencing it in an ordinary resource attribute, marking the variable `sensitive = true`, and assuming the encrypted backend makes it acceptable.

**Good:** Keeping the password in a secret manager, reading it through an `ephemeral` resource, writing it through `administrator_password_wo`, rotating it by bumping `administrator_password_wo_version`, and validating that state and saved plans contain no secret material.

> [!question]- Think first: During a long-running apply, an ephemeral credential with a five-minute lease is opened, but the provider call takes seven minutes. Which lifecycle operation must the provider implement, and what happens if it does not?
> **Solution:** The provider must implement `Renew` to extend the lease before it expires. Without `Renew`, the credential expires mid-apply and the cloud API rejects the write, failing the apply after partial resource changes.

The same validation boundary applies to authentication. Provider configuration blocks are ephemeral-safe contexts precisely so that short-lived tokens can authenticate a run without being serialized, but each provider argument must opt into ephemeral handling in its schema before it accepts such a value.

> [!warning] Production / Exam trap
> Write-only arguments are not a replacement for provider configurations. A provider block can accept ephemeral values directly for authentication tokens or client secrets, but the provider must declare those inputs as ephemeral-safe; passing an ephemeral value to a non-ephemeral provider argument also fails validation.

## Key takeaways

- `sensitive = true` is presentation-only: values remain plaintext in `.tfstate` and saved plans, so it is not a secret-protection mechanism.
- Ephemeral resources are fetched at run time, follow an `Open`, `Renew`, and `Close` lifecycle, and never enter state or plan storage.
- Ephemeral variables and outputs propagate taint across module boundaries within ephemeral-safe contexts; locals inherit taint and cannot launder it.
- Write-only arguments (`*_wo`) keep secrets out of state on the write path, and `*_wo_version` counters trigger rotation.
- Taint follows $\text{Plain} \sqsubset \text{Sensitive} \sqsubset \text{Ephemeral}$, and the engine rejects illegal consumption at validation time.
- Provider-defined functions (`provider::`) bring cloud-specific parsing into HCL in both Terraform and OpenTofu.
- OpenTofu-specific features include early evaluation, `for_each` on provider blocks, and native state encryption; Terraform-specific features include identity-based imports, short-circuit operators, Actions, and `list` query blocks.
- Zero-secret-in-state is verifiable by inspecting state and plan artifacts and is enforced statically by the engine for ephemeral flows.

## Chapter exam

**Question 1 (diagnosis).** A security audit finds a database administrator password in plaintext in `terraform.tfstate` even though the variable is marked `sensitive = true`. Explain why and name the two changes required to fix the read path and the write path.

> [!success]- Show solution
> **Answer:** `sensitive = true` only redacts CLI output; it does not prevent persistence. Replace the secret input with an `ephemeral` resource or ephemeral variable, and replace the resource attribute with the provider's write-only argument (`*_wo`) plus its `*_wo_version` rotation counter.
>
> **Why:** Ephemeral values close the read path so the source is never persisted, and write-only arguments close the write path so the destination never stores the value.

**Question 2 (propagation).** Determine whether each of the following is valid, given `ephemeral.azurerm_key_vault_secret.db.value` is ephemeral: (a) assigned to an output without `ephemeral = true`, (b) assigned to a local then passed to a provider block, (c) assigned to a managed resource's ordinary attribute, (d) passed to a child module's ephemeral variable.

> [!success]- Show solution
> **Answer:** (a) Invalid — a regular output persists in state. (b) Valid — locals inherit taint and provider blocks are ephemeral-safe. (c) Invalid — ordinary managed resource attributes are not ephemeral-safe. (d) Valid — ephemeral variables accept ephemeral inputs across the boundary.
>
> **Why:** The taint lattice restricts ephemeral values to a fixed set of ephemeral-safe destinations, and an intermediate local does not clear the taint.

**Question 3 (rotation).** The vault secret changed, the pull request updated the secret value but left `administrator_password_wo_version = 1`. The plan reports no changes. Explain the engine's reasoning and the fix.

> [!success]- Show solution
> **Answer:** The engine cannot compare a write-only value it never stored, so the only tracked signal is the integer version. It sees no version change and plans nothing. Fix by incrementing the version counter in the same pull request as the secret rotation.
>
> **Why:** Storing only a non-sensitive version counter is the deliberate trade-off that enables rotation while keeping the password out of state.

**Question 4 (module boundary).** A reusable module fetches a secret internally with an `ephemeral` block and needs to return it to callers for use in their own write-only arguments. What declarations are required, and what must callers ensure?

> [!success]- Show solution
> **Answer:** The module must declare an `output` marked `ephemeral = true`, and callers must consume it only in ephemeral-safe contexts such as write-only arguments or provider blocks. If callers want to override the source, they declare an `ephemeral = true` input variable.
>
> **Why:** Ephemeral outputs preserve taint across module boundaries, so the value remains composable without ever becoming suitable for persistence.

**Question 5 (engine divergence).** A team uses `for_each` on a `provider` block and `module.source` referencing a local. Which engine are they targeting, and which of these features would fail on Terraform?

> [!success]- Show solution
> **Answer:** They are targeting OpenTofu 1.9 or later. `for_each` on provider blocks arrived in OpenTofu 1.9, and early evaluation of locals in `module.source` arrived in OpenTofu 1.8; neither is supported by Terraform.
>
> **Why:** OpenTofu extended early evaluation and provider iteration as engine-specific features, so code using them is not portable to Terraform.

**Question 6 (functions).** Rewrite the expression that extracts an IAM role name from an ARN using a hand-written regular expression into a provider-defined function, and explain one planning caveat.

> [!success]- Show solution
> **Answer:** Use `provider::aws::arn_parse(var.role_arn).resource` or the equivalent parsed attribute. The caveat is that if the ARN is unknown at plan time, the function result is also unknown, so plan-time validation is limited until apply.
>
> **Why:** Provider functions evaluate during expression evaluation, so unknown arguments propagate unknown results rather than failing or forcing values at plan time.

**Question 7 (short-circuit).** A conditional block evaluates `var.enabled && var.settings.require_tls` and crashes when `var.enabled` is false and `var.settings` is null on Terraform 1.11 but not on 1.12. Explain the behavioral change.

> [!success]- Show solution
> **Answer:** Terraform 1.12 introduced short-circuit evaluation for `&&` and `||`, so the right operand is not evaluated when the left operand already decides the result. On 1.11 both operands were evaluated, dereferencing null settings.
>
> **Why:** Short-circuit semantics align HCL with standard boolean logic and remove the need for `try()` or `can()` wrappers around guarded attribute access.

Pass bar: answer at least 6 of 7 correctly and explain each mechanism before checking the solution. Track your score in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

[1] R. Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications.

[2] R. Glenn (2026). *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform.* O'Reilly Media.

[3] Y. Brikman (2022). *Terraform: Up and Running*, 3rd ed. O'Reilly Media.

[4] D. Sokolowski and G. Salvaneschi (2023). *Towards Reliable Infrastructure as Code.* IEEE ICSA-C 2023. https://doi.org/10.1109/ICSA-C57050.2023.00072

[5] R. Opdebeeck, A. Zerouali, and C. De Roover (2023). *Infrastructure-as-Code Ecosystems.* Software Ecosystems (Springer). https://doi.org/10.1007/978-3-031-36060-2_9

[6] A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM ICSE 2019. https://doi.org/10.1109/ICSE.2019.00033

[7] A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM ICSE 2020. https://doi.org/10.1145/3377811.3380409

[8] S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST SP 800-207).* National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207

[9] HashiCorp Terraform Documentation. https://developer.hashicorp.com/terraform/docs

[10] Terraform Ephemeral Resources Documentation. https://developer.hashicorp.com/terraform/language/resources/ephemeral

[11] OpenTofu Documentation. https://opentofu.org/docs/

[12] OpenTofu Ephemeral Resources Documentation. https://opentofu.org/docs/language/resources/ephemeral/

[13] HashiCorp Terraform Plugin Framework Docs. https://developer.hashicorp.com/terraform/plugin/framework

[14] HashiCorp `azurerm` Provider Registry. https://registry.terraform.io/providers/hashicorp/azurerm/latest

[15] HashiCorp `aws` Provider Registry. https://registry.terraform.io/providers/hashicorp/aws/latest

**Next chapter:** [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks|01 — DAG, dependencies, lifecycle, and checks]] leaves the language surface and enters the execution engine, covering graph construction, dependency inference, lifecycle rules, and check blocks.
