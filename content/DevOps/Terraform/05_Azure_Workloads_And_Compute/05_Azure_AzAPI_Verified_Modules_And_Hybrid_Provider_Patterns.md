---
tags: [terraform, azure, azapi, avm, azurerm, bicep, modules, hybrid-provider, devops, learning]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Mark Tinderholt, Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure, Packt Publishing (2024)"
  - "Robert Glenn, Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform, O'Reilly Media (2026)"
  - "Kief Morris, Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age, O'Reilly Media"
  - "Begoug, Ouni, and Chouchen (2025), How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates, IEEE/ACM MSR 2025 — DOI: https://doi.org/10.1109/MSR66628.2025.00100"
  - "Rahman, Parnin, and Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, IEEE/ACM ICSE 2019 — DOI: https://doi.org/10.1109/ICSE.2019.00033"
  - "Hummer, Rosenberg, Oliveira, and Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013 — DOI: https://doi.org/10.1007/978-3-642-45065-5_19"
  - "Azure azapi Provider Registry — https://registry.terraform.io/providers/Azure/azapi/latest"
  - "HashiCorp azurerm Provider Registry — https://registry.terraform.io/providers/hashicorp/azurerm/latest"
  - "Azure Verified Modules (AVM) — https://azure.github.io/Azure-Verified-Modules/"
---

# 05. Azure AzAPI 2.x, Azure Verified Modules (AVM), and hybrid provider patterns

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Theme 5 — Azure Workloads and Compute]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|04 — Azure serverless, App Service, and zero downtime]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/06_Stateful_Databases_Edge_Networking_And_Multi_Region_DR|06 — Stateful databases, edge networking, and multi-region DR]]

> [!abstract] Abstract
> The typed `azurerm` provider exposes curated Azure resources, but its release cadence necessarily trails Day-0 ARM REST API versions and preview properties, creating a gap between what Azure ships and what Terraform can declare. `Azure/azapi ~> 2.0` closes that gap by projecting arbitrary ARM resource types, API versions, and HCL-native request bodies directly into Terraform state, while Azure Verified Modules (AVM) standardize reusable compositions on top of both providers [7][8]. Empirical studies of Terraform module dependency updates show that lagging or unpinned modules are a recurring maintenance hazard in enterprise estates, and idempotence research demonstrates that unmanaged imperative actions are a primary source of configuration drift [4][5][6]. This note formalizes provider coverage lag, the `azapi` resource anatomy, AVM interface contracts, dual-writer state ownership, and zero-downtime migration back to first-class `azurerm` resources, concluding that hybrid provider layering is a deliberate, governed architecture rather than an escape hatch.

**In one sentence:** Use `azapi` to reach Azure APIs that `azurerm` has not yet modeled, wrap both providers under AVM module contracts, and migrate back to native resources only when the typed provider catches up.

**If you remember only one thing:** Every Azure resource has exactly one state owner; mixing `azapi` and `azurerm` on the same resource is safe only when one side is an explicit, audited `azapi_update_resource` and the other side carries a matching `ignore_changes`.

> [!info] New to the provider gap?
> Think of `azurerm` as a translated menu and `azapi` as the raw kitchen order slip. The translated menu is pleasant, constrained, and reviewed, but a new dish Azure launches on Monday may not appear in the menu translation until the restaurant updates its print run weeks later. The kitchen order slip lets you request the new dish today, in the exact language the kitchen already understands, at the cost of writing the order yourself and validating it against the right recipe version.

## 1. Why `azurerm ~> 4.0` lags behind ARM REST

Azure ships resource capabilities through versioned ARM REST APIs, and each resource provider namespace publishes API versions such as `2025-01-01` or `2025-06-01-preview`. The `azurerm` provider is a typed wrapper maintained by HashiCorp, so every new property, SKU family, preview feature, or entirely new resource type must be hand-modeled, reviewed, tested against recorded HTTP interactions, and released through the provider registry [8]. That engineering discipline is precisely why `azurerm` is stable, but it guarantees a structural coverage lag between an Azure announcement and the first `azurerm` release that can express it, as the Azure-focused patterns in Tinderholt [1], Glenn [2], and Morris [3] illustrate.

The lag is not uniform, which matters more than its average. Stable generally available properties are usually mapped within weeks, preview properties can remain absent for months or be deliberately excluded until they graduate, and niche or quickly evolving resource types such as certain AI services, network appliances, and policy-adjacent extensions may never receive a first-class typed resource at all. A team that treats `azurerm` as the complete Azure API surface therefore cannot express a percentage of legitimate production architectures without either blocking on provider releases or escaping into ARM templates, Bicep, or scripts outside Terraform state.

Figure 1 contrasts how a freshly announced Azure property reaches state through each toolchain.

```mermaid
flowchart LR
    AZ["Azure announces new property (ARM API version)"] --> RM["azurerm typed model"]
    AZ --> AP["azapi generic ARM projection"]
    AZ --> BP["Bicep type definitions"]
    RM --> RM1["Model (days)"] --> RM2["Review and tests"] --> RM3["Provider release"]
    AP --> AP1["Available Day-0"] --> AP2["Author body in HCL"]
    BP --> BP1["Available on template release"] --> BP2["Deploy via ARM"]
    RM3 --> ST["Terraform state"]
    AP2 --> ST
    BP2 --> ST
```

*Figure 1: Coverage paths from an Azure API announcement to deployed infrastructure. The typed `azurerm` path passes through provider modeling and testing, whereas `azapi` projects the ARM contract directly into Terraform state on Day-0.*

> [!question]- Think first: A security team requires a preview property that `azurerm` does not model, but the platform team wants to keep the typed resource for everything else. What is the smallest safe Terraform design?
> **Solution:** Manage the resource with `azurerm`, then add a separate `azapi_update_resource` targeting that resource's ARM ID for the single preview property, and add `lifecycle { ignore_changes = [...] }` on the `azurerm` resource so the typed provider does not continuously revert the preview field. This keeps one primary owner and makes the override explicit and auditable.

## 2. AzAPI 2.x resource and data-source anatomy

AzAPI 2.x made a decisive ergonomic change: `body` is written as a native HCL object rather than a `jsonencode({...})` string, and Terraform's type system validates it in `terraform validate` and `terraform plan` before any HTTP call occurs. A minimal 2.x resource declares three mandatory concepts: `type` as the ARM namespace, resource type, and API version in the form `Microsoft.Namespace/type@api-version`; a `parent_id` or scope expressing where the resource lives; and `body` holding the request payload properties. The provider also accepts `name`, `location`, `tags`, `response_export_values`, `schema_validation_enabled`, `ignore_casing`, and `ignore_missing_property` to tune how responses and diffs are interpreted.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    azapi = {
      source  = "Azure/azapi"
      version = "~> 2.0"
    }
  }
}

resource "azapi_resource" "ai_foundry" {
  type      = "Microsoft.CognitiveServices/accounts@2025-06-01"
  name      = "ai-foundry-prod-eastus"
  parent_id = azurerm_resource_group.app.id
  location  = azurerm_resource_group.app.location
  body = {
    kind = "AIServices"
    sku = {
      name = "S0"
    }
    properties = {
      customSubDomainName                  = "ai-foundry-prod-eastus"
      publicNetworkAccess                  = "Disabled"
      allowProjectManagement               = true
      disableLocalAuth                     = true
      networkAcls = {
        defaultAction = "Deny"
        virtualNetworkRules = [
          { id = azurerm_subnet.private.id }
        ]
      }
    }
  }

  response_export_values   = ["properties.endpoint", "identity.principalId"]
  schema_validation_enabled = true
  tags                     = local.common_tags
}
```

The companion surface completes the provider. `azapi_data_source` reads any ARM resource by ID or type and name, including `resource_id`, `identity`, and `body`, which is invaluable for importing brownfield inventory without committed resources. `azapi_update_resource` patches selected properties on a resource that another provider or tool owns, accepting only the `type` and `body` fragments to merge instead of owning the whole lifecycle. `azapi_resource_action` issues imperative ARM POST actions such as key rotation, restart, failover, or permission refresh, exposing request body and response via `body` and `output`. `azapi_data_plane_resource` targets data-plane REST APIs that sit behind separate endpoints rather than ARM management hosts, and `azapi_resource_list` enumerates child resources of a parent for discovery, inventory, or dynamic `for_each` construction.

*Table 1: AzAPI 2.x building blocks and their state ownership contract.*

| Resource or data source | Lifecycle ownership | Typical enterprise use | Planning risk |
|---|---|---|---|
| `azapi_resource` | Full create, update, delete | Day-0 resource types and preview properties | Must manage schema validation and exported values |
| `azapi_update_resource` | Partial PATCH only | Preview property on an `azurerm`-owned resource | Requires `ignore_changes` on the primary owner |
| `azapi_resource_action` | No persistent state for the action | Key rotation, start, stop, failover triggers | Runs on every apply unless guarded by triggers |
| `azapi_data_source` | Read-only | Brownfield discovery and ID lookup | Sensitive response fields leak into state if unfiltered |
| `azapi_data_plane_resource` | Full data-plane lifecycle | Data-plane keys, role bindings, catalog items | Separate RBAC plane from ARM control plane |
| `azapi_resource_list` | Read-only enumeration | Dynamic child collection discovery | API throttling on large parents |

> [!warning] Production / Exam trap
> `azapi_resource_action` has no persistent resource object of its own, so a bare action block re-runs on every `terraform apply`. HashiCorp and Azure guidance treat actions as event triggers: pair them with `triggers = { rotated_at = var.rotation_epoch }` or a `terraform_data` timestamp so rotation happens exactly when intended and not during an unrelated networking change. Naively placing a key rotation action in a shared root module can rotate production secrets during routine drift correction.

## 3. Patching and imperatively acting on managed resources

`azapi_update_resource` solves the most common hybrid problem: a resource is best managed by `azurerm` because that provider handles its complex lifecycle, yet one recently released property is only reachable through ARM directly. The update resource takes the same `type` syntax with the API version that supports the new property, references the existing `resource_id`, and writes only the JSON merge patch fragment in `body`. Terraform records the patched properties in the update resource's own state, so deleting the update block later sends a patch that reverts those properties rather than deleting the underlying resource.

```hcl
resource "azurerm_eventgrid_namespace" "orders" {
  name                = "egns-orders-prod"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  tags                = local.common_tags

  lifecycle {
    ignore_changes = [local_auth_enabled, dynamic_routing_enrichment]
  }
}

resource "azapi_update_resource" "orders_preview" {
  type        = "Microsoft.EventGrid/namespaces@2025-04-01"
  resource_id = azurerm_eventgrid_namespace.orders.id
  body = {
    properties = {
      localAuthEnabled = false
      dynamicRoutingEnrichment = {
        enabled = true
      }
    }
  }
}
```

The `ignore_changes` line is not optional boilerplate; it is the contract that prevents a dual-writer fight. Without it, `azurerm` plans an update to restore its default or prior value on the next apply, and the two resources oscillate in a classic non-convergent reconciliation loop. When the property eventually lands in `azurerm`, delete the update resource first and confirm the state no longer references it, then switch the `azurerm` argument on in the same pull request so there is never a window in which both providers claim the same field.

The `azapi_resource_action` resource complements patching with discrete verbs. The example below rotates a secret-backed resource's key only when an operator bumps a rotation variable, and exports the resulting version identifier for downstream consumers without storing the secret itself.

```hcl
resource "azapi_resource_action" "rotate_key" {
  type        = "Microsoft.KeyVault/vaults/keys@2024-11-01"
  resource_id = "${azurerm_key_vault.core.id}/keys/cmk-worker"
  action      = "rotate"
  method      = "POST"

  body = {
    rotationPolicy = {
      lifetimeActions = [{
        trigger = { timeBeforeExpiry = "P30D" }
        action  = { type = "Rotate" }
      }]
    }
  }

  triggers               = { rotation_epoch = var.key_rotation_epoch }
  response_export_values = ["attributes.version"]
}
```

> [!important] Split provider configurations deliberately
> Keeping `azurerm` and `azapi` in the same lock file with independent version constraints lets you upgrade the generic provider for a new API version without forcing a major `azurerm` upgrade in the same change. In regulated estates, pin both providers to exact versions in a shared required-providers block and patch them through the same change-advisory review.

## 4. Azure Verified Modules: the Microsoft module standard

Azure Verified Modules is Microsoft's official standard for reusable Azure Terraform modules [9], split into resource modules prefixed `Azure/avm-res-` that wrap one Azure resource or a tightly coupled resource group, and pattern modules prefixed `Azure/avm-ptn-` that compose multiple resource modules into a reference architecture such as a landing zone, hub-and-spoke network, or application platform. Each resource module exposes a deliberately standardized interface across its arguments: `role_assignments` for RBAC on the deployed resource, `private_endpoints` for Private Endpoint and DNS zone wiring, `diagnostic_settings` for log and metric routing, `lock` for management locks, `tags` for consistent metadata, and `enable_telemetry` for module usage statistics.

The interface standardization is the real product. Without it, ten teams building their own storage account module produce ten incompatible schemas for locks, private endpoints, and diagnostics, and a platform engineer cannot write a policy or composition against any of them. With AVM, a caller can attach a Private Endpoint to any resource module that advertises `private_endpoints` using the same object shape, and a policy-as-code rule can assert that every storage or key vault module call supplies `diagnostic_settings` and `lock` without knowing which team wrote the wrapper.

AVM has also shifted its implementation posture toward `azapi` for resources and properties that the typed provider models slowly. An AVM resource module may internally use `azapi_resource` or `azapi_update_resource` behind the same stable interface while presenting optional properties, role assignments, and private endpoints to callers. That means adopting AVM is, in most real deployments, adopting a curated hybrid provider architecture rather than choosing only one provider.

```hcl
module "key_vault" {
  source  = "Azure/avm-res-keyvault-vault/azurerm"
  version = "0.10.2"

  name                = "kv-app-prod-eus"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  tenant_id           = data.azurerm_client_config.current.tenant_id
  enable_telemetry    = false
  tags                = local.common_tags

  lock = {
    kind = "CanNotDelete"
    name = "kv-app-prod-eus-lock"
  }

  diagnostic_settings = {
    to-law = {
      name                  = "sentinel-la"
      workspace_resource_id = azurerm_log_analytics_workspace.core.id
    }
  }

  private_endpoints = {
    primary = {
      subnet_resource_id            = azurerm_subnet.pe.id
      private_dns_zone_resource_ids = [azurerm_private_dns_zone.vault.id]
      subresource_name              = "vault"
    }
  }
}
```

*Table 2: AVM module families and governance responsibilities.*

| Family | Prefix example | Scope | Caller responsibility |
|---|---|---|---|
| Resource module | `Azure/avm-res-storage-storageaccount/azurerm` | One resource with standard interfaces | Supply interface objects, pin version, review lock and telemetry flags |
| Pattern module | `Azure/avm-ptn-hubspoke/azurerm` | Multi-resource reference architecture | Override organization-specific networking and naming |
| Utility module | `Azure/avm-utl-*` | Small reusable helpers | Validate compatibility with provider versions |
| Private registry mirror | Internal namespace | Vendored AVM copy | Re-sign, scan, and track upstream drift |

Pinning is non-negotiable in enterprise use. Begoug, Ouni, and Chouchen show that Terraform module updates are frequent, varied, and often merged without systematic review, which is exactly the environment in which an unpinned `version = "latest"` or a floating range silently changes production behavior during an unrelated apply [4]. Mirror AVM modules into an internal registry, pin exact semantic versions in every call, record the upstream commit or release checksum in a lock manifest, and upgrade through a scheduled change window with plan diff evidence.

> [!question]- Think first: Why does AVM standardize `private_endpoints` as an object map rather than asking callers to wire `azurerm_private_endpoint` themselves?
> **Solution:** Because `azurerm_private_endpoint` shares one subnet and one DNS zone across many services, and each caller wiring it independently duplicates DNS zone group logic, risks subnet IP exhaustion, and can silently miss DNS registration. Centralizing it inside the module interface gives one tested implementation of private link, DNS A records, and subresource naming across every resource type.

## 5. Safe coexistence: state ownership and dual-writer drift

The fundamental invariant of hybrid Terraform is single ownership per attribute. Terraform's reconciliation model is declarative and eventually convergent under the assumption that one configuration is the sole writer of each field; when two resources with different configurations both write the same ARM property, every apply from either side creates a diff the other side wants to undo [5]. Figure 2 shows the ownership topology that keeps this convergent.

```mermaid
flowchart TB
    subgraph Primary["Primary owner: azurerm resource"]
        A["azurerm_storage_account"] -->|"owns lifecycle and stable fields"| S1["ARM resource properties"]
    end
    subgraph Patch["Secondary owner: azapi_update_resource"]
        B["azapi_update_resource"] -->|"PATCHes preview field only"| S2["Preview property"]
    end
    S1 --> ARM["Single ARM resource"]
    S2 --> ARM
    A -.->|"ignore_changes on patched fields"| S2
    C["Drift detected on preview field"] -->|"reconcile via azapi only"| B
```

*Figure 2: Single-owner topology for hybrid management. The `azurerm` resource owns the resource lifecycle and ignores the preview fields that the narrow `azapi_update_resource` patches.*

*Table 3: Attribute ownership matrix for a hybrid-managed resource.*

| Attribute class | Owner | Drift reconciliation | Failure mode if misconfigured |
|---|---|---|---|
| Resource identity, name, location | `azurerm` resource | Typed provider plan | Replacement or taint on rename |
| Stable GA properties | `azurerm` resource | Typed provider plan | None when single-writer is preserved |
| Preview or Day-0 property | `azapi_update_resource` | Generic provider plan | Oscillation if `ignore_changes` is missing |
| Operational action (rotation) | `azapi_resource_action` | Triggered by explicit input | Repeated rotation on every apply |
| Read-only inventory output | `azapi_data_source` | Refreshed every plan | Sensitive fields exposed in state |

A practical discipline is to label every hybrid override with a review date and an upstream tracking link, because the secondary owner is intended to be temporary. Terraform's `lifecycle` meta-argument supports `prevent_destroy`, `ignore_changes`, and `create_before_destroy`; for a patched preview property, the specific pattern is `ignore_changes` on the exact argument names rather than a whole resource ignore, which would mask unrelated drift.

```hcl
# Bad: no ownership contract; both providers fight over the same field.
resource "azurerm_cognitive_account" "bad" {
  name                  = "cog-bad"
  location              = azurerm_resource_group.app.location
  resource_group_name   = azurerm_resource_group.app.name
  kind                  = "OpenAI"
  sku_name              = "S0"
  custom_subdomain_name = "cog-bad"
}

resource "azapi_update_resource" "bad_override" {
  type        = "Microsoft.CognitiveServices/accounts@2025-06-01"
  resource_id = azurerm_cognitive_account.bad.id
  body        = { properties = { allowProjectManagement = true } }
}

# Good: typed resource owns lifecycle and explicitly ignores the patched field.
resource "azurerm_cognitive_account" "good" {
  name                  = "cog-good"
  location              = azurerm_resource_group.app.location
  resource_group_name   = azurerm_resource_group.app.name
  kind                  = "OpenAI"
  sku_name              = "S0"
  custom_subdomain_name = "cog-good"

  lifecycle {
    ignore_changes = [allow_project_management]
  }
}

resource "azapi_update_resource" "good_override" {
  type        = "Microsoft.CognitiveServices/accounts@2025-06-01"
  resource_id = azurerm_cognitive_account.good.id
  body        = { properties = { allowProjectManagement = true } }
}
```

> [!tip] Expert corner
> In azapi 2.x, `ignore_missing_property` defaults to `true` for update resources, which prevents the provider from re-sending properties omitted from the merge patch and accidentally clearing array-valued sibling properties. Leave it at the default unless you are deliberately reconciling a full replacement payload, and prefer narrow patches with a single property path whenever the ARM API supports JSON merge patch semantics.

## 6. Migrating from `azapi` back to first-class `azurerm`

The correct lifetime of an `azapi` workaround is finite. Once `azurerm` models the resource or property, migrate state to the typed provider so the team regains schema validation, drift messages, documentation, and long-term maintenance. The mechanical part can be assisted by the `azapi2azurerm` CLI, which converts an `azapi_resource` block into an equivalent `azurerm_*` block and adjusts state accordingly, but the safe enterprise migration is the state-only swap: remove the old resource from state without destroying it, then import the live ARM ID into the new typed resource.

Terraform 1.7 and later, including OpenTofu 1.7 and later, support the `removed` block with `lifecycle { destroy = false }`, which is the modern declarative way to forget a resource during apply without issuing a destroy call [10]. You then add the typed `azurerm` resource and an `import` block keyed by the ARM resource ID. Because the underlying resource is untouched, there is no downtime and no data loss window; the only risk is schema mismatch between the two representations, which is surfaced by the plan after import.

```hcl
# Step 1: hand state ownership over to the typed provider without destroying.
removed {
  from = azapi_resource.ai_foundry
  lifecycle { destroy = false }
}

import {
  to = azurerm_cognitive_account.ai_foundry
  id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-app-prod-eastus/providers/Microsoft.CognitiveServices/accounts/ai-foundry-prod-eastus"
}

resource "azurerm_cognitive_account" "ai_foundry" {
  name                          = "ai-foundry-prod-eastus"
  location                      = azurerm_resource_group.app.location
  resource_group_name           = azurerm_resource_group.app.name
  kind                          = "OpenAI"
  sku_name                      = "S0"
  custom_subdomain_name         = "ai-foundry-prod-eastus"
  local_auth_enabled            = false
  public_network_access_enabled = false
  tags                          = local.common_tags
}
```

Figure 3 shows the phased migration pipeline and the verification gate at each step.

```mermaid
flowchart LR
    A["azapi_resource owns resource"] --> B["Author equivalent azurerm block offline"]
    B --> C["terraform plan against copy of state"]
    C --> D{"Plan shows no replace?"}
    D -->|"Yes"| E["Apply removed + import in one change"]
    D -->|"No"| F["Fix argument mapping or keep azapi"]
    E --> G["Run import verification and drift plan"]
    G --> H["Delete legacy override resources"]
    H --> I["azurerm owns lifecycle"]
```

*Figure 3: Zero-downtime migration from an AzAPI-managed resource to a first-class `azurerm` resource. The plan parity gate prevents accepting a hidden replacement caused by renamed or differently defaulted attributes.*

> [!question]- Think first: Why replace `terraform state rm` with a `removed` block during migration?
> **Solution:** `terraform state rm` is a manual imperative step that is invisible in code review and easy to forget or mis-sequence across environments, whereas a `removed` block with `destroy = false` is declarative, versioned, reviewed, and applied atomically with the accompanying `import` block. It also documents intent for future maintainers and avoids accidental destroy when `removed` is later deleted without an import.

## 7. Choosing the right tool: `azurerm`, `azapi`, Bicep, and AVM

In practice the four toolchains are complementary, not mutually exclusive. Bicep and ARM templates remain the Day-0 native deployment language backed by Microsoft's type definitions for the newest API versions; `azapi` brings the same Day-0 coverage into Terraform's plan and state graph; `azurerm` provides the broadest typed ergonomics and drift diagnostics; and AVM provides standardized, auditable compositions over whichever underlying provider a resource requires.

*Table 4: Comparative decision matrix across Azure IaC toolchains.*

| Dimension | `azurerm` | `azapi` | Bicep or ARM | AVM modules |
|---|---|---|---|---|
| API version lag | Weeks to months | Day-0 | Day-0 native | Inherits underlying provider |
| Schema validation | Typed provider schema | Optional embedded ARM schema | Strong type checking | Module input schema |
| Ergonomics for complex resources | High | Medium, verbose bodies | Medium | High through interface contract |
| Preview feature access | Aspects only | Full | Full | Only where module exposes it |
| Import and drift tooling | Mature | Generic but complete | Deployment-based | Inherits provider |
| Governance and audit | Native policy hooks | Requires policy and custom rules | Azure native | Standard interface auditing |
| Best fit | Long-lived GA workloads | Day-0 gap, patching, actions | Non-Terraform or Azure-native teams | Standardized enterprise compositions |

> [!warning] Production / Exam trap
> A common exam and production failure is assuming `azapi_resource` automatically validates every property against the ARM schema. `schema_validation_enabled = true` is useful during development, but it depends on embedded type definitions that can lag for preview API versions; in production, expensive validation comes from a plan-time preflight against the target subscription in a non-production environment, not from trusting a boolean alone.

API version pinning deserves the same change discipline as any dependency upgrade.

> [!tip] Expert corner
> Treat the API version inside `type` as a pinned dependency. Upgrading `Microsoft.Storage/storageAccounts@2024-01-01` to `@2025-06-01` can introduce stricter defaults or changed enum values in the ARM contract, so bump API versions in a dedicated pull request and inspect `terraform plan` for property removals or replacements rather than changing them opportunistically.

## Key takeaways

- `azurerm` coverage consistently trails Azure's ARM REST surface, especially for preview and niche resource types, and `azapi ~> 2.0` closes that gap inside Terraform state without leaving the plan graph.
- AzAPI 2.x uses native HCL `body` objects, explicit `type@api-version` strings, and `response_export_values` for outputs, replacing 1.x stringified JSON.
- `azapi_update_resource` patches a narrow set of fields on a resource owned by another provider, and must be paired with `ignore_changes` on the primary resource to avoid dual-writer oscillation.
- `azapi_resource_action` is an imperative trigger and will re-run on every apply unless gated by `triggers` or an explicit rotation input.
- Azure Verified Modules impose standardized interfaces such as `role_assignments`, `private_endpoints`, `diagnostic_settings`, `lock`, `tags`, and `enable_telemetry`, and many AVM modules are internally AzAPI-backed.
- Enterprise adoption requires exact version pinning, internal mirroring, and reviewed upgrades because empirical evidence shows Terraform module updates are frequent and often unreviewed.
- Migration from `azapi` to `azurerm` should be zero-downtime state handover using `removed` with `destroy = false` plus `import`, gated by a no-replacement plan.
- Single ownership per attribute is the first invariant to check in any hybrid provider incident.

## Chapter exam

**Question 1 (scenario).** A workload team needs `allowProjectManagement` on a Cognitive Services account, but the pinned `azurerm` provider does not expose the argument. They want the account lifecycle to stay in `azurerm`. Describe the resource topology and the single line that prevents config oscillation.

> [!success]- Show solution
> **Answer:** Keep the `azurerm_cognitive_account` as the primary owner, add an `azapi_update_resource` targeting the account ID with the ARM API version that supports the property, and add `lifecycle { ignore_changes = [allow_project_management] }` on the `azurerm` resource.
>
> **Why:** Without `ignore_changes`, the next `azurerm` plan attempts to reset the property to the provider default, so the two resources fight each apply and convergence never completes.

**Question 2 (code).** The following action rotates storage keys on every apply even when nothing changed. Fix it without removing the ability to rotate on demand.

```hcl
resource "azapi_resource_action" "rotate" {
  type        = "Microsoft.Storage/storageAccounts@2024-01-01"
  resource_id = azurerm_storage_account.sa.id
  action      = "regenerateKey"
  method      = "POST"
  body = { keyName = "key1" }
}
```

> [!success]- Show solution
> **Answer:** Add `triggers = { rotation_epoch = var.storage_key_rotation_epoch }` to the action resource and bump the variable only when a rotation is intended.
>
> **Why:** Action resources have no persistent object whose diff can settle, so Terraform treats them as re-createable on every plan unless `triggers` changes or `replace_triggered_by` is used to constrain execution.

**Question 3 (debugging).** After a team upgrades `azurerm` from 4.40 to 4.42, `terraform plan` wants to replace an `azapi_resource`-managed storage account because name and location changed in the plan. What likely happened and how do you investigate safely?

> [!success]- Show solution
> **Answer:** The typed-free `azapi_resource` block may be using interpolated values or API-version-defaulted fields whose audit shows drift, or a newer API version changed case or default behavior. Run a targeted `terraform plan` with `-refresh-only` first, inspect the JSON diff of the exported `body`, and verify whether `ignore_casing` or `ignore_missing_property` should be set; if the change is real, block the apply until a migration plan is reviewed.
>
> **Why:** `azapi_resource` diffs are computed from full ARM response bodies, so defaulted or case-normalized fields can appear as drift after provider or API-version changes and trigger destructive replacement if name or location is implicated.

**Question 4 (architecture).** Your organization wants every Azure module to expose consistent Private Endpoint, diagnostic settings, resource lock, and RBAC wiring. Which AVM module family and interface conventions should be enforced?

> [!success]- Show solution
> **Answer:** Adopt `Azure/avm-res-*` resource modules for individual resources and `Azure/avm-ptn-*` pattern modules for reference architectures, enforcing the standard interfaces `private_endpoints`, `diagnostic_settings`, `lock`, `role_assignments`, and `tags`.
>
> **Why:** Standard interfaces let platform policy and composition code treat heterogeneous resources uniformly, centralizing private DNS registration, logging, and lock semantics instead of relying on team-specific wrapper schemas.

**Question 5 (scenario).** During a migration from `azapi_resource` to `azurerm_storage_account`, an engineer runs `terraform state rm azapi_resource.sa` and then imports the resource. What are two risks, and what declarative mechanism avoids them?

> [!success]- Show solution
> **Answer:** The risks are forgetting the import or importing after an apply destroys or orphans the resource, and losing review visibility of the handover; use a `removed` block with `lifecycle { destroy = false }` paired with an `import` block in the same change.
>
> **Why:** The declarative pair is versioned, reviewed, and applied atomically, and `destroy = false` guarantees Terraform removes the old address from state without issuing a delete call.

**Question 6 (code).** Rewrite this AzAPI 1.x style JSON body in AzAPI 2.x native HCL syntax.

```hcl
resource "azapi_resource" "old" {
  type      = "Microsoft.ContainerRegistry/registries@2023-07-01"
  name      = "acrprod"
  parent_id = azurerm_resource_group.app.id
  location  = "eastus"
  body = jsonencode({
    sku = { name = "Premium" }
    properties = { adminUserEnabled = false }
  })
}
```

> [!success]- Show solution
> **Answer:** Replace `jsonencode({...})` with a native HCL object:

```hcl
resource "azapi_resource" "new" {
  type      = "Microsoft.ContainerRegistry/registries@2025-04-01"
  name      = "acrprod"
  parent_id = azurerm_resource_group.app.id
  location  = "eastus"

  body = {
    sku = {
      name = "Premium"
    }
    properties = {
      adminUserEnabled = false
    }
  }
}
```

> **Why:** AzAPI 2.x passes the HCL object directly into the provider's embedded ARM schema validation, giving plan-time type checking and clearer diffs than an opaque JSON string, and bumping the API version should be done deliberately rather than copied blindly.

**Question 7 (governance).** An auditor asks why production code cannot use `version = "~> 0.10"` for AVM modules or `version = "latest"` for `azapi`. Justify the policy with operational and empirical reasoning.

> [!success]- Show solution
> **Answer:** Floating constraints allow silent minor or patch upgrades during unrelated applies, changing resource behavior with no review trail; pin exact module and provider versions, mirror them in an internal registry, and upgrade through dedicated reviewed changes with plan evidence.
>
> **Why:** Empirical Terraform module dependency research shows updates are frequent and not consistently reviewed, and infrastructure idempotence depends on deterministic provider behavior across runs; floating versions make plan output environment-dependent [4][6].

**Pass bar:** Score at least 6 of 7 with correct reasoning before moving to [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

[1] Mark Tinderholt. *Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure.* Packt Publishing, 2024.
[2] Robert Glenn. *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform.* O'Reilly Media, 2026.
[3] Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age.* O'Reilly Media.
[4] M. Begoug, A. Ouni, and M. Chouchen. *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM MSR 2025. https://doi.org/10.1109/MSR66628.2025.00100
[5] W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam. *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19
[6] A. Rahman, C. Parnin, and L. Williams. *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM ICSE 2019. https://doi.org/10.1109/ICSE.2019.00033
[7] Azure. *AzAPI Provider Documentation.* https://registry.terraform.io/providers/Azure/azapi/latest
[8] HashiCorp. *AzureRM Provider Documentation.* https://registry.terraform.io/providers/hashicorp/azurerm/latest
[9] Microsoft. *Azure Verified Modules (AVM).* https://azure.github.io/Azure-Verified-Modules/
[10] HashiCorp. *Terraform Language Documentation (removed and import blocks).* https://developer.hashicorp.com/terraform/language

**Next chapter:** Continue with [[DevOps/Terraform/05_Azure_Workloads_And_Compute/06_Stateful_Databases_Edge_Networking_And_Multi_Region_DR|06 — Stateful databases, edge networking, and multi-region DR]].
