---
tags: [terraform, azure, landing-zone, caf, layering, azapi, stacks, team-topologies, devops, learning, theme-7]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Robert Glenn, Terraform at Scale, Ch. 6, Ch. 8-10, and Ch. 12 (state topology, signals, M&A, observability, MVI, maturity model)"
  - "Kief Morris, Infrastructure as Code, Ch. 5-9, Ch. 12, and Ch. 14-20 (stack patterns, Team Topologies, integration, Strangler Fig)"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 3, Ch. 7, and Ch. 10 (state isolation, aliases, Golden Rule)"
  - "Mark Tinderholt, Mastering Terraform, Ch. 16-18 (import, Day-2 breakfix, Terraform Stacks)"
  - "https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/"
  - "https://developer.hashicorp.com/terraform/language/stacks"
  - "S. Bhagvanthakur (2026). Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection. IEEE IC2E / arXiv:2608.18173. https://doi.org/10.48550/arXiv.2608.18173"
  - "S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2021). Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics. IEEE Transactions on Software Engineering. https://doi.org/10.1109/TSE.2021.3051492"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). Zero Trust Architecture (NIST Special Publication 800-207). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207"
  - "F. Beetz and S. Harrer (2021). GitOps: The Evolution of DevOps? IEEE Software. https://doi.org/10.1109/MS.2021.3119106"
---

# 26. Enterprise Azure landing zones and layering

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 7 — Enterprise Scale and Internals|Enterprise scale and internals]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms|HCP Terraform and TACOS platforms]] · Next: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu|Custom providers, alternative interfaces, and OpenTofu]]

> [!abstract] Abstract
> Enterprise Azure Terraform scales safely when state boundaries mirror the governance bulkheads of the Cloud Adoption Framework, because each state partition bounds the blast radius of a plan and apply to a single layer. Infrastructure-as-Code defect research links structural complexity and process metrics to elevated defect density, which makes monolithic roots disproportionately risky at enterprise scale [1]. Drift-severity taxonomies further show that out-of-band divergence must be classified by security and availability impact rather than treated as uniform noise [2]. This chapter formalizes layered landing zones (`Layer 10 → 40 → 50 → 60`) through one-way remote-state contracts, workspace-driven data engines, and Terraform Stacks, grounded in Zero Trust segmentation [3] and GitOps reconciliation [4]. The chapter argues that disciplined state partitioning, not repository layout, determines whether a platform can evolve incrementally without cross-team lock contention.

**In one sentence:** Enterprise Azure Terraform scales safely by aligning Cloud Adoption Framework subscriptions with atomic state layers (`Layer 10 → 40 → 50 → 60`), parameterizing variants through data-driven workspace engines, and evolving estates incrementally with Stacks, Strangler Fig migrations, and Platform Enablement teams.

If you remember only one thing: align your Terraform state boundaries with Azure's governance bulkheads — management groups, subscriptions, and resource groups — so a mistake in a daily workload apply can never lock, read, or destroy foundational platform infrastructure.

> [!info] New to landing zones?
> Think of an Azure landing zone like a multi-tenant apartment building rather than a single giant tent. Management groups are the building codes, subscriptions are fireproof walls between floors, resource groups are locked rooms, and Terraform layers are separate maintenance crews — the plumbing crew (`Layer 40`) does not share keys or schedules with the furniture crew (`Layer 50`).

```mermaid
flowchart TD
    S10["Layer 10: Bootstrap<br/>(state storage, backend RBAC, CI OIDC apps)"]
    S40["Layer 40: Management and Monitoring<br/>(Log Analytics, central Key Vaults, alerts)"]
    S50["Layer 50: Workload Engine<br/>(AKS, AVD, app hosting variants)"]
    S60["Layer 60: Image Factory<br/>(Compute Gallery, golden image versions)"]
    S10 --> S40 --> S50
    S10 --> S60
    S50 -.->|"one-way remote state and data lookups"| S40
```

*Figure 1: Layered landing-zone state graph where foundational layers are referenced one-way by higher layers, preventing cross-layer blast radius propagation.*

## 1. Azure Cloud Adoption Framework (CAF) landing zones as bulkheads

When one root module grows to own backend storage, hub networking, Key Vaults, Log Analytics, and every application workload, every `terraform plan` inherits the blast radius of the entire organization. Plans slow down while refreshing thousands of unchanged rules, teams queue behind one Blob lease lock, and an accidental tag refactor can propose replacing shared infrastructure. Dalla Palma et al. show that structural complexity and process metrics in IaC repositories correlate with defect density, formalizing why large monolithic roots accumulate risk faster than their resource count alone suggests [1].

Microsoft's **Cloud Adoption Framework (CAF)** solves this at the cloud layer using a strict governance hierarchy, and Brikman's state-isolation discipline maps onto that hierarchy cleanly (see Figure 2):

```mermaid
flowchart TD
    MG["Management Groups<br/>(Azure Policy, naming, region guardrails)"]
    CONN["Connectivity Subscription<br/>(Hub VNet, Azure Firewall, Private DNS, Bastion)"]
    MGMT["Management Subscription<br/>(Log Analytics, Key Vault, Monitoring, State Storage)"]
    IDN["Identity Subscription<br/>(Entra Domain Services, PKI)"]
    WORK["Workload Subscriptions<br/>(App Prod, App Non-Prod, AVD)"]
    RG["Resource Groups by Lifecycle<br/>(rg-app-workers vs rg-app-data)"]
    MG --> CONN
    MG --> MGMT
    MG --> IDN
    MG --> WORK
    CONN -->|"Hub-and-spoke peering"| WORK
    WORK --> RG
```

*Figure 2: Azure Cloud Adoption Framework hierarchy mapping management groups, platform subscriptions, workload subscriptions, and lifecycle-split resource groups.*

- **Management Groups:** Apply Azure Policy guardrails top-down (allowed Azure regions, mandatory tags, deny public Blob access) so non-compliant plans fail even if an engineer skips local checks.
- **Platform Subscriptions:** Separate **Connectivity** (hub VNet, Azure Firewall, Private DNS zones, Bastion), **Management** (Log Analytics, central Key Vaults, alert rules, Terraform state storage), and **Identity** into slow-moving shared stacks owned by the platform team.
- **Workload Subscriptions:** Isolate applications and environment classes (`prod` vs. `non-prod`) into separate subscriptions so quotas, Owner-role assignments, and OIDC pipeline identities never cross trust boundaries.
- **Resource Groups:** Subdivide each workload subscription by change frequency and risk — placing replaceable compute in `rg-app-workers-euwe` and stateful storage in `rg-app-data-euwe`.

Zero Trust architecture establishes that segmentation boundaries must align with trust levels rather than physical convenience, a principle that applies directly to subscription and state partitions [3]. A production and non-production pair sharing one subscription would violate this boundary regardless of naming discipline, because quotas and role assignments form a shared attack surface.

**Bad:** Deploying staging and production into the same Azure subscription with one pipeline identity because "we separate them by resource group naming." Both share subscription vCPU quotas, and any broad RBAC grant exposes production state and disks.

**Good:** Assigning separate subscriptions per environment class and platform role, peering workload spoke VNets into the Connectivity hub, and scoping each pipeline's Entra OIDC identity to its own subscription or resource group.

> [!question]- Think first: Why separate production and non-production into different Azure subscriptions instead of resource groups?
> **Solution:** Subscriptions are hard quota and RBAC trust boundaries. Sharing one subscription lets both environments contend for vCPU quotas, and any broad role grant or pipeline identity crosses into production state and disks, so naming-based separation never provides real isolation.

## 2. Multi-layer state architecture (`Layer 10 → 40 → 50 → 60`)

Even inside well-separated subscriptions, teams need a clear dependency order between shared foundations and fast-moving workloads. Numbered state layers turn that order into an explicit architecture where each layer has its own root module, its own `azurerm` backend state file (`*.tfbackend`), its own pipeline identity, and its own release cadence (see Figure 1).

![[DevOps/Terraform/images/terraform-layered-landing-zone-state.jpg]]

Notice how the diagram above separates four distinct layers sitting atop a single hardened `azurerm` remote backend pattern (`use_azuread_auth = true`, native Blob lease locking, and one `*.tfbackend` coordinate file per layer). Formally, the blast radius of a state partition $\mathcal{S}_\ell$ is the set of resources whose lifecycle can be affected by a plan or apply against that state:

$$
B(\mathcal{S}_\ell) = \bigcup_{r \in \mathcal{S}_\ell} \mathrm{Dep}(r)
$$

where $B(\mathcal{S}_\ell)$ is the blast radius of layer $\ell$, $\mathcal{S}_\ell$ is the set of managed resource addresses stored in that layer's state, and $\mathrm{Dep}(r)$ is the transitive dependency closure of resource $r$ within the same state. Because dependency edges between layers are one-way remote-state reads rather than writes, partitions stay disjoint in mutation authority, so $B(\mathcal{S}_{10}) \cap B(\mathcal{S}_{50}) = \emptyset$ with respect to destructive operations; a daily Layer 50 apply cannot replace Layer 10 state storage or Layer 40 audit infrastructure.

*Table 1: State layers, their Azure ownership, release cadence, and owning team.*

| Layer | Owns (Azure examples) | Release cadence | Owning team |
|---|---|---|---|
| **Layer 10 — Bootstrap** | State storage account, Blob state containers, backend RBAC, docs static web app, CI OIDC apps | Almost never | Platform team |
| **Layer 40 — Management & Monitoring** | Log Analytics workspace, Data Collection Endpoints/Rules (DCE/DCR), KQL alerts, central Key Vaults, automation | Deliberately, rarely | Platform / Security team |
| **Layer 50 — Workload Engine** | AVD host pools, app groups, session hosts, AKS clusters, or app hosting consuming Layer 40 outputs | Daily | Product / Operations teams |
| **Layer 60 — Image Factory** | Packer build infrastructure, Azure Compute Gallery, image definitions, golden image versions | Continuously (automated) | Platform / Image team |

Two mechanisms wire these atomic states together without collapsing them into a monolith: **`data "terraform_remote_state"`** passes published outputs one way from Layer 40 into Layer 50, and **aliased providers** (`provider = azurerm.management`) let a Layer 50 root place or attach resources across subscription boundaries.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"
  features {}
}

provider "azurerm" {
  alias                           = "management"
  subscription_id                 = "11111111-1111-1111-1111-111111111111"
  resource_provider_registrations = "core"
  features {}
}

data "azurerm_client_config" "current" {}

data "terraform_remote_state" "layer40" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-tfstate-prod-euwe"
    storage_account_name = "sttfstateprodeuwe01"
    container_name       = "tfstate"
    key                  = "layer40-management.tfstate"
    use_azuread_auth     = true
  }
}

resource "azurerm_key_vault" "shared" {
  provider                   = azurerm.management
  name                       = "kv-shared-prod-euwe"
  location                   = "West Europe"
  resource_group_name        = "rg-platform-mgmt-euwe"
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  rbac_authorization_enabled = true
  soft_delete_retention_days = 7
  purge_protection_enabled   = true
}

resource "azurerm_resource_group" "workload" {
  name     = "rg-app-prod-euwe"
  location = "West Europe"
}

resource "azurerm_monitor_diagnostic_setting" "workload_rg" {
  name                       = "diag-to-layer40-law"
  target_resource_id         = azurerm_resource_group.workload.id
  log_analytics_workspace_id = data.terraform_remote_state.layer40.outputs.log_analytics_workspace_id

  enabled_log {
    category = "Administrative"
  }
}
```

> [!important] One-way state contracts
> Layer 40 applies first, publishes minimal typed outputs, and Layer 50 plans against that fresh remote state. Circular reads (Layer 40 reading Layer 50) create Glenn's tightly coupled state deadlock and must be broken by hoisting shared values into variables or a lower layer. Remember also that `terraform_remote_state` exposes **all** root outputs of the producer state, including sensitive ones — keep Layer 40's output surface minimal, or use native `azurerm_*` data sources when looking up independently managed objects.

## 3. Workspace-driven YAML and CSV engines

Horizontal scale brings a second problem: deploying the same Layer 50 workload shape across dozens of business units, regions, or virtual desktop variants without copy-pasting HCL directories (Kief Morris's **Snowflakes as Code** anti-pattern). The enterprise solution pairs one thin HCL engine with versioned **YAML or CSV definition files** selected by `terraform.workspace`.

Earlier notes warned against using CLI workspaces to isolate staging from production because all workspaces share one backend and switching is invisible in a terminal. Here, workspaces play a strictly scoped role: **`terraform.workspace` acts only as a data selector**, while real isolation still comes from per-variant backend keys, subscriptions, and pipeline RBAC.

```hcl
locals {
  workspace_folder = "${path.module}/variants/${terraform.workspace}"
  yaml_files       = fileset(local.workspace_folder, "**/*.yaml")
  definitions      = [for f in local.yaml_files : yamldecode(file("${local.workspace_folder}/${f}"))]
  variants         = { for d in local.definitions : d.name => d }
}

resource "azurerm_resource_group" "variant" {
  for_each = local.variants

  name     = "rg-${each.value.name}-${each.value.region_code}"
  location = each.value.location

  tags = merge(
    each.value.tags,
    {
      workspace = terraform.workspace
      layer     = "50"
    }
  )
}
```

For bulk tabular data such as firewall rules, subnet allocations, or host-pool sizing matrices, replace `yamldecode()` with `csvdecode()` using the same `for_each` normalization pattern:

```hcl
locals {
  pool_rows = csvdecode(file("${local.workspace_folder}/host_pools.csv"))
  host_pools = {
    for row in local.pool_rows : row.pool_name => {
      type               = row.type
      max_session_limit  = tonumber(row.max_session_limit)
      load_balancer_type = row.load_balancer_type
    }
  }
}
```

> [!question]- Think first: If all workspaces share one backend, what limits the blast radius of `terraform.workspace` in a YAML engine?
> **Solution:** The workspace acts only as a data-folder selector; real isolation comes from pipeline-enforced workspace selection, a distinct `-backend-config` key and `subscription_id` per variant, `CODEOWNERS`, and HCL schema validation, so a bad variant edit cannot reach production state.

Enforce four mandatory guardrails so workspaces never become Brikman's wrong-environment footgun:

1. **Pipeline-derived selection only:** CI selects the workspace from workflow inputs or branch rules and verifies `terraform workspace show` matches the expected backend key before running `plan`.
2. **Isolated backend keys and subscriptions:** Pass a distinct `-backend-config` key and `subscription_id` per workspace variant so a bad YAML PR in a dev variant cannot touch production state.
3. **Path-based `CODEOWNERS`:** Let operations engineers add variants via PR inside `variants/<name>/` without editing shared HCL engine modules.
4. **Schema validation in HCL:** Attach variable `validation {}` or `check {}` blocks over decoded YAML/CSV maps so invalid Azure regions or missing cost-center tags fail on the PR immediately.

> [!tip] Expert corner
> Keep the HCL engine boring and the YAML flat. The moment teams try to encode conditional logic or loops inside YAML keys, move that logic back into a reviewed Terraform module and keep YAML strictly as typed input data.

## 4. Real-world enterprise Azure traps and escapes

Clean architecture still meets Azure API quirks in production. Knowing the underlying mechanism turns mysterious apply failures into mechanical fixes (see Table 2):

*Table 2: Common enterprise Azure traps, their underlying mechanism, and production escapes.*

| Trap | Underlying mechanism | Production escape |
|---|---|---|
| **Day-zero ARM fields missing** | Microsoft releases new ARM API properties months before `azurerm` generates typed schemas | Use `azapi_resource` or `azapi_update_resource` as a temporary wrapper, then migrate to `azurerm` once supported |
| **Intermittent `403 AuthorizationFailed` after RBAC** | `azurerm_role_assignment` returns HTTP 201 immediately, while Entra ID RBAC propagates asynchronously (15–60 seconds) | Insert `time_sleep` (`create_duration = "30s"`) with `depends_on` before resources like Disk Encryption Sets or Key Vault reads |
| **`azurerm` 4.x attribute renames** | Breaking schema updates (e.g., Key Vault `enable_rbac_authorization` → `rbac_authorization_enabled`) break unpinned snippets | Pin `~> 4.0`, commit `.terraform.lock.hcl` with multi-OS hashes, and test upgrades in sandbox PRs |
| **Regional quotas and SKU shortages** | A clean `terraform plan` reserves zero capacity; regional vCPU quotas and SKU stock fail at `apply` | Build pre-flight quota checks, parameterize fallback VM SKUs, and budget quota-increase lead time |
| **Soft-delete name squatting** | Deleted Key Vaults and Storage Accounts reserve their globally unique names during retention | Add `random_string` suffixes to ephemeral names and avoid destroy-recreate cycles on production vaults |
| **Private-endpoint runner reachability** | Public GitHub/HCP runners cannot reach Key Vault or Storage backends with `public_network_access_enabled = false` | Run self-hosted CI runners or TACOS agents (`tfc-agent`) inside a peered Azure VNet subnet |

Below is the canonical `time_sleep` RBAC stabilization pattern alongside an `azapi_resource` escape hatch for day-zero Azure properties:

```hcl
resource "azurerm_role_assignment" "des_kv" {
  scope                = azurerm_key_vault.shared.id
  role_definition_name = "Key Vault Crypto Service Encryption User"
  principal_id         = azurerm_user_assigned_identity.disk_encryption.principal_id
}

resource "time_sleep" "wait_for_entra_rbac" {
  create_duration = "30s"

  depends_on = [
    azurerm_role_assignment.des_kv
  ]
}

resource "azapi_resource" "preview_feature" {
  type      = "Microsoft.Compute/galleries/images@2024-03-03"
  name      = "img-avd-win11-preview"
  parent_id = azurerm_shared_image_gallery.factory.id
  location  = "West Europe"

  body = {
    properties = {
      osType = "Windows"
    }
  }
}
```

> [!question]- Think first: A role assignment apply succeeds, then the next resource fails with `403 AuthorizationFailed` but passes on retry. What is happening?
> **Solution:** Azure Resource Manager returns `201` before Entra ID RBAC finishes propagating (15–60 seconds). Add a `time_sleep` with `create_duration = "30s"` and `depends_on` on the role assignment, then make the downstream resource depend on that `time_sleep` so the first apply is deterministic.

## 5. Terraform Stacks and live decomposition patterns

Traditional multi-root designs hit a notorious deadlock when one root creates an AKS cluster and a second root configures the `kubernetes` or `helm` provider from the cluster's credentials — providers cannot configure themselves from unknown apply-time outputs in a single plan. **Terraform Stacks** (introduced in modern Terraform 1.10+ workflows) solve multi-component orchestration natively using two declarative files:

- **`.tfstack.hcl`:** Declares `component` blocks (each wrapping a root-like module with its own isolated state) and wires typed outputs across components (`component.aks.kube_config`), allowing Terraform to defer downstream provider setup until upstream components apply.
- **`.tfdeploy.hcl`:** Declares `deployment` blocks for each environment (`dev`, `prod`) and passes short-lived OIDC **`identity_token`** blocks into providers for passwordless cross-environment orchestration.

```hcl
# components.tfstack.hcl
component "aks" {
  source = "./modules/aks"

  inputs = {
    subscription_id = var.workload_subscription_id
    cluster_name    = var.cluster_name
  }

  providers = {
    azurerm = provider.azurerm.workload
  }
}

component "k8s_baseline" {
  source = "./modules/k8s-baseline"

  inputs = {
    namespace = "apps"
  }

  providers = {
    kubernetes = provider.kubernetes.aks
  }
}
```

```hcl
# deployments.tfdeploy.hcl
identity_token "azurerm" {
  audience = ["api://AzureADTokenExchange"]
}

deployment "prod" {
  inputs = {
    workload_subscription_id = "00000000-0000-0000-0000-000000000000"
    cluster_name             = "aks-app-prod-euwe"
    azure_oidc_token         = identity_token.azurerm.jwt
  }
}
```

Where Terraform Stacks is unavailable (older Terraform versions, OpenTofu estates, or custom TACOS setups), Terragrunt `dependency` blocks with `run-all` or CI-orchestrated `Layer 10 → 40 → 50 → 60` pipelines remain the portable standard.

When an existing enterprise estate outgrows a monolith, Glenn classifies the **signals to split or merge** into three tiers — use measurable signals to trigger the conversation, evident signals to schedule the work, and subjective signals to confirm the seam (see Table 3):

*Table 3: Split-or-merge signal tiers used to trigger and schedule state decomposition.*

| Signal tier | What to measure or observe |
|---|---|
| **Measurable** | Lines of HCL, resources in state, plan time spent checking unchanged objects, lock-delay wait times, and **more than one distinct operating team** sharing one root |
| **Evident** | Merger or acquisition, new cloud platform adoption (such as AKS), or disproportionate growth in one graph branch |
| **Subjective** | Deeply tangled dependency graphs, hot/cold resource churn, rising review cost per trivial edit, and team dread |

Once signals fire, evolve the live estate safely using two patterns:

1. **Strangler Fig decomposition:** Grow new layered roots alongside the monolith, carve out one cohesive domain (such as networking or data) at a time using `import` into the new state and `state rm` from the old, and verify that both roots show `No changes` on `terraform plan` after every slice.
2. **State Reproduction Swap (M&A and reorganizations):** Stand up greenfield layered roots that `import` the same live Azure resources, verify KPIs (matching resource IDs, identical outputs, reduced change lead time), and cut over in one rehearsed wildcard-job window. During mergers and acquisitions, Glenn stresses evaluating both estates with engineers from both companies and **conforming to the more mature platform**, rather than blindly forcing the smaller company onto an outdated monolith.

> [!warning] Production trap
> Never begin splitting a production state on a Friday afternoon or leave a Strangler Fig slice half-migrated over a weekend. Execute `import` → plan-empty check → `state rm -dry-run` → `state rm` → plan-empty check inside one narrow change window via an audited CI job.

## 6. Team topologies, MVI, observability, and maturity model

Technical layers fail if your organization structure fights them. **Conway's Law** guarantees that your Terraform repositories and states will mirror your team communication lines — so design team boundaries intentionally rather than discovering them through merge conflicts and lock queues.

- **Infrastructure Instance Management Team (anti-pattern at scale):** One central ops team executes every apply via tickets, creating bottlenecks and slow DORA lead times.
- **Full-Stack Infrastructure Team:** Each product team owns its entire stack independently, maximizing speed but risking duplicated modules and inconsistent security unless supported by standards.
- **Platform / Enablement Team (recommended):** A central platform team treats internal engineers as customers, publishing paved-road golden modules, `Layer 10/40` foundations, CI templates, and policy libraries so product teams self-serve safely inside `Layer 50`.

Start that platform team with Glenn's **Minimum Viable Infrastructure (MVI)**: ship the smallest safe paved path first (minimal resources, high security floor — because an MVI security gap is an incident, not a minor bug), attached immediately to a **Build → Measure → Learn** observability loop.

Track five operational metrics across your estate (built-in on HCP Terraform, or assembled from logs and CI telemetry on OpenTofu):

- **Drift dashboard:** Nightly `-detailed-exitcode` results showing out-of-band ClickOps edits per subscription.
- **Pipeline queue depth and lock wait time:** Leading indicator that a root module has grown too large or has too many teams sharing one state.
- **Plan vs. apply duration split:** Highlights bloated states spending 15 minutes refreshing unchanged resources.
- **Workspace activity heatmap:** Identifies hot spots needing further split alongside dead roots ready for archival.
- **Compliance and validation results:** Stored separately from state with joinable run IDs for security audits.

Drift dashboards become actionable only when detected divergence is ranked by severity rather than counted uniformly, because benign tag noise and high-impact security drift demand different response latencies [2]. GitOps reconciliation loops generalize the same idea: periodic plans compare live Azure state with the protected branch and surface every divergence for classification before remediation [4].

Finally, assess progress using Glenn's **Terraform Maturity Model** across five pillars — **Technology, People, Process, Policy, and Business Outcomes**. Maturity contains no partial levels (a chain is only as strong as its least-mature pillar), and the goal is **business efficiency**, not maximum automation everywhere (see Table 4):

*Table 4: Terraform maturity model pillars contrasted between early and mature business-efficient stages.*

| Pillar | Early / ad-hoc stage | Mature / business-efficient stage |
|---|---|---|
| **Technology** | Local CLI runs, monolithic state, manual secrets | Layered remote states, OIDC auth, golden registry modules |
| **People** | Single hero team or ticket bottlenecks | Platform Enablement team empowering autonomous product teams |
| **Process** | Informal portal edits, inconsistent branching | Trunk-based PR plans, saved applies, audited wildcard jobs |
| **Policy** | Discipline-enforced PDF guidelines | Shift-left SCA/OPA gates plus Azure Policy guardrails |
| **Business Outcomes** | Slow lead times and surprise outage blasts | Predictable DORA metrics, clear tag cost attribution, bounded risk |

> [!question]- Think first: Your platform team automates every resource type, yet lead times stay slow. Which maturity pillar is failing?
> **Solution:** Maturity contains no partial levels — it is limited by its least-mature pillar. Maxing out Technology cannot compensate for slow Process or weak People and Policy; the goal is business efficiency, not blanket automation.

## Key takeaways

- Align Terraform state boundaries directly to Azure CAF Management Groups, Platform vs. Workload Subscriptions, and lifecycle-split Resource Groups.
- Decompose enterprise estates into atomic layers (`Layer 10` Bootstrap → `Layer 40` Management → `Layer 50` Workloads → `Layer 60` Image Factory) wired one-directionally by `terraform_remote_state` (`use_azuread_auth = true`) and cross-subscription aliased providers.
- Use `terraform.workspace` + `fileset()` + `yamldecode()`/`csvdecode()` only as a configuration selector backed by pipeline-enforced selection, per-variant backend keys/subscriptions, `CODEOWNERS`, and HCL schema checks.
- Plan defensively for real-world Azure traps: `azapi` for day-zero properties, `time_sleep` for Entra RBAC propagation, `~> 4.0` lock-file discipline against breaking renames, quota checks, soft-delete name collisions, and VNet-internal runners.
- Adopt Terraform Stacks (`.tfstack.hcl` / `.tfdeploy.hcl`) for native multi-component provider handoffs, and use Strangler Fig or State Reproduction Swap to decompose monoliths and merge M&A estates safely.
- Pair Conway's Law with a Platform Enablement team shipping Minimum Viable Infrastructure (MVI), observability dashboards, and balanced maturity across Technology, People, Process, Policy, and Business Outcomes.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/7** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Why does a `Layer 50` workload root module often declare both `data "terraform_remote_state" "layer40"` and an aliased `provider "azurerm" { alias = "management" }`?

> [!success]- Show solution
> `terraform_remote_state` reads published **values** (such as a Log Analytics workspace ID) one-directionally from Layer 40's state, whereas the aliased provider gives Layer 50 **placement rights** to deploy or attach a resource inside the separate Management subscription. Remember that `terraform_remote_state` exposes all of Layer 40's outputs, including sensitive ones, so keep its output surface minimal.

### Question 2

In a workspace-driven YAML engine, how do you reconcile Brikman's warning against CLI workspaces with using `terraform.workspace` to load `variants/${terraform.workspace}/`?

> [!success]- Show solution
> Use `terraform.workspace` strictly as a data-folder selector, never as your isolation mechanism: enforce workspace selection inside CI pipelines, map each variant to its own backend key and subscription, and guard edits with `CODEOWNERS` and HCL schema validation.

### Question 3

An apply creates an `azurerm_role_assignment` for a Disk Encryption Set and immediately fails with `403 AuthorizationFailed` on the next resource, yet succeeds on retry. What happened, and how do you make the first apply deterministic?

> [!success]- Show solution
> Azure Resource Manager returned `201` before Entra ID finished propagating the RBAC assignment globally (15–60 seconds). Insert a `time_sleep` resource with `create_duration = "30s"` and `depends_on` on the role assignment, and make the downstream resource depend on that `time_sleep`.

### Question 4

When should you reach for `azapi_resource`, and what cleanup discipline must accompany it?

> [!success]- Show solution
> Use `azapi_resource` when Microsoft ships a day-zero ARM property or preview resource type that `azurerm` does not yet model. Pin `azapi`, keep the JSON body readable in the root module, and treat every `azapi_resource` as technical debt to migrate back to native `azurerm` once supported.

### Question 5

Your team must absorb an acquired company's Terraform estate into your landing zone within one quarter. Which evolution pattern fits an all-or-nothing consolidation, and how should you pick the target standard?

> [!success]- Show solution
> Use a **State Reproduction Swap**: build greenfield layered roots, `import` the existing live resources, compare outputs and KPIs, and cut over in one rehearsed window. Evaluate both estates jointly and conform to whichever platform is more mature and modern, not automatically the larger company's codebase.

### Question 6

Why does a Platform Enablement team measure Minimum Viable Infrastructure (MVI) differently from a typical product MVP?

> [!success]- Show solution
> Both ship the smallest useful slice attached to a Build → Measure → Learn feedback loop, but MVI enforces a **high security and compliance floor** from day one because a missing guardrail in infrastructure is a live security incident, not a minor UI bug.

### Question 7

How do Terraform Stacks solve the provider self-configuration deadlock that blocks multi-root AKS designs?

> [!success]- Show solution
> A `.tfstack.hcl` file wraps each root as a `component` with isolated state and wires typed outputs between them, so Terraform can defer configuring a downstream provider (such as `kubernetes`) until the upstream `aks` component has applied and exposed credentials. A `.tfdeploy.hcl` file adds per-environment `deployment` blocks with short-lived `identity_token` inputs for passwordless orchestration.

## References

1. S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2021). *Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics.* IEEE Transactions on Software Engineering. https://doi.org/10.1109/TSE.2021.3051492
2. S. Bhagvanthakur (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* IEEE IC2E / arXiv:2608.18173. https://doi.org/10.48550/arXiv.2608.18173
3. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST Special Publication 800-207).* National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207
4. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. https://doi.org/10.1109/MS.2021.3119106

**Next chapter:** [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu|Custom providers, alternative interfaces, and OpenTofu]] — look inside the gRPC Plugin Framework, `.tf.json` and CLI wrappers, and OpenTofu's license and compatibility model.
