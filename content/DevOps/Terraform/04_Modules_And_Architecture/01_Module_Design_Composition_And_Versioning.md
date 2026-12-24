---
tags: [terraform, azure, iac, devops, learning, modules, composition, versioning, registry, avm]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Terraform: Up and Running (Brikman), Ch. 4 and Ch. 8 — reusable modules, production-grade qualities, path.module, and version pinning"
  - "Infrastructure as Code (Morris), Ch. 5 and Ch. 10 — CUPID, cohesion and coupling, and library module patterns"
  - "Terraform at Scale (Glenn), Ch. 5 — root, leaf and logic modules, composition versus embedded modules, registries, and deprecation"
  - "Mastering Terraform (Tinderholt), Ch. 1 — module sources including GitHub and Azure DevOps SSH with pinned refs"
  - "Dalla Palma et al. (2021), Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics, IEEE Transactions on Software Engineering — DOI: https://doi.org/10.1109/TSE.2021.3051492"
  - "Begoug, Ouni, and Chouchen (2025), How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates, IEEE/ACM MSR 2025 — DOI: https://doi.org/10.1109/MSR66628.2025.00100"
  - "Rahman, Mahdavi-Hezaveh, and Williams (2019), A Systematic Mapping Study of Infrastructure as Code Research, Information and Software Technology — https://arxiv.org/abs/1807.04872"
  - "Guerriero et al. (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, IEEE ICSME 2019 — DOI: https://doi.org/10.1109/ICSME.2019.00092"
  - "https://developer.hashicorp.com/terraform/language/modules/develop"
  - "https://registry.terraform.io/browse/modules?provider=azurerm"
  - "Azure Verified Modules — https://azure.github.io/Azure-Verified-Modules/"
---

# 14. Module design, composition, and versioning

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 4 — Modules and Architecture|Modules and Architecture]] · Prev: [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting|Debugging, logging, and troubleshooting]] · Next: [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region|Multi-provider, multi-subscription, and multi-region]]

> [!abstract] Abstract
> At estate scale, repeated Azure configuration diverges into environment-specific copies unless it is factored into modules with explicit input and output contracts. This note formalizes Terraform module taxonomy, interface design qualities, flat composition, and supply-chain versioning as the architectural mechanisms that keep those contracts stable across callers [1]. Empirical research on Infrastructure-as-Code shows that structural complexity and dependency staleness are measurable predictors of maintainability risk and defect density [1][2]. The central thesis is that small, composable, testable, and versioned modules composed flatly at the root convert copy-pasted configuration into a governed, auditable platform.

**In one sentence:** A Terraform module is a reusable, versioned building block with an explicit input and output contract, and good module design is what turns copy-pasted Azure configuration into a composable platform.

**If you remember only one thing:** design modules to be small, composable, testable, and versioned — Brikman's four qualities — and compose leaf modules flatly at the root instead of embedding them into opaque nests.

You have spent three themes learning to write one deployment correctly: expressions, state, surgery, and debugging. The next problem arrives at estate scale, when the same virtual network, storage, and Key Vault pattern must appear in forty resource groups without forty diverging copies. Modules are Terraform's answer, and this note establishes the taxonomy, the design qualities, the composition rules, and the sourcing and versioning discipline that make modules safe to share.

Figure 1 maps the module taxonomy and contract boundaries described here.

```mermaid
flowchart TD
    Root["Root module (owns state, providers, backend)"]
    Logic["Logic module (naming, tags, CIDR validation)"]
    Net["Leaf module: network"]
    Sto["Leaf module: storage"]
    Kv["Leaf module: key-vault"]
    Reg[("Registry or Git tag: v1.2.0")]
    Root -->|"inputs: location, address_space"| Net
    Root -->|"inputs: name, rg, location"| Sto
    Root -->|"inputs: tenant, sku"| Kv
    Root -->|"inputs: env, region"| Logic
    Logic -->|"outputs: name, tags"| Root
    Net -->|"outputs: vnet_id, subnet_ids"| Root
    Sto -->|"outputs: storage_account_id"| Root
    Reg -.->|"pinned source + version"| Sto
```

*Figure 1: Module taxonomy and contract composition. Root modules own state and providers, logic modules derive policy values, leaf modules own resources, and every cross-boundary dependency travels through a declared input or output rather than hidden state.*

> [!info] New to modules?
> A module is like a recipe card compared to a single shopping list. Listing ingredients for tonight's dinner works once; a recipe card with named inputs (servings, spice level) and named outputs (the finished dish) works every time someone cooks. A Terraform module is that recipe card for infrastructure: variables go in, outputs come out, and the caller never repeats the steps inside.

## 1. The four kinds of module

Glenn (Terraform at Scale, Ch. 5) names four roles by position and content, and confusing them is the root of most module-design arguments. A **root module** is the directory you target with Terraform commands: it owns a state file, declares provider and backend configuration, and calls child modules. A **child module** is any module invoked through a `module` block; a **leaf module** is a child module that contains resources but calls no further modules, so it is where composition terminates.

The fourth kind surprises newcomers because it contains no cloud resources at all. A **logic module** computes derived values — safe names, tag maps, validated Classless Inter-Domain Routing (CIDR) allocations, compliance labels — and returns them as outputs, enforcing policy in code instead of in a conventions document that nobody reads.

*Table 1: Module roles by position and content.*

| Role | Owns state? | Contains resources? | Contains `module` blocks? | Example |
|---|---|---|---|---|
| Root module | Yes — one state per root | Usually calls children | Yes | `live/prod/networking/` |
| Child module | No — shares the caller's state | Usually | Sometimes | `modules/network/` |
| Leaf module | No | Yes | No | `modules/storage-account/` |
| Logic module | No | No — outputs only | No | `modules/naming/` |

**Bad:** You put provider blocks, backend configuration, and hardcoded environment names inside a shared child module, so the second caller inherits the first caller's subscription by accident.

**Good:** The root module alone declares providers and backend; child modules receive configuration through variables and providers passed explicitly by the caller.

```hcl
module "network" {
  source = "./modules/network"

  location            = var.location
  resource_group_name = "rg-app-prod-euwe"
  address_space       = ["10.20.0.0/16"]
}
```

### 1.1 Logic modules: compliance engines without resources

A logic module earns its keep when the same derivation must be correct everywhere: the naming convention for every resource, the tag set every resource group carries, the validation that a CIDR does not overlap. Because it returns outputs instead of creating resources, it is trivially testable with `terraform console` and a handful of unit-style assertions, and Glenn positions it as the enforcement boundary for policy that would otherwise live in review comments.

> [!question]- Think first: A module creates no resources and only returns a validated name and a tag map to every caller. Which of Glenn's module kinds is it, and how do callers use it?
> **Solution:** It is a logic module — outputs only, no resources, and no child `module` blocks. Callers pass its outputs into leaf modules as inputs, which enforces naming, tag, and validation policy in code instead of in review comments.

## 2. Standard module layout and variable scoping

Brikman's layout (Terraform: Up and Running, Ch. 4 and Ch. 8) remains the industry default because every tool in the ecosystem — documentation generators, test runners, registries — assumes it. Learn the shape once and every published module becomes instantly navigable.

*Table 2: The standard module file layout and what belongs in each file.*

| File or folder | Contents |
|---|---|
| `main.tf` | Resource and data blocks — the implementation |
| `variables.tf` | Input declarations with type, description, default, and validation |
| `outputs.tf` | The public contract callers depend on |
| `versions.tf` | `required_version` and `required_providers` pins |
| `README.md` | What the module does, example usage, inputs and outputs |
| `examples/` | Runnable minimal deployments — one caller per scenario |
| `tests/` | Native tests and fixtures beside the module they exercise |

Variable scoping follows the module boundary strictly. A child module sees only the variables its caller passes in its `module` block, values in its own `locals`, and computed attributes of resources it contains; it cannot read the caller's variables, the caller's locals, or the caller's resources directly. That isolation is a feature — it is what makes the module reusable — and every value that must cross the boundary crosses it explicitly as an input argument or an output reference such as `module.network.vnet_id`.

### 2.1 The `path.module` gotcha

File paths inside a module resolve relative to the **current working directory**, not relative to the module file where the path string happens to live. A template path written as `"templates/bootstrap.sh"` works when you run Terraform from the module folder and breaks the moment a root module two directories away calls the module — the classic "works on my machine" module bug.

Brikman's fix is mechanical: prefix module-relative assets with `path.module`, reserving `path.root` (the root module directory) and `path.cwd` (wherever you launched Terraform) for values that genuinely mean those things.

**Bad:** `filebase64("templates/cloud-init.yaml")` silently depends on where the operator happened to stand.

**Good:** Anchor the path to the module that owns the file, so every caller resolves identically.

```hcl
resource "azurerm_linux_virtual_machine" "app" {
  custom_data = filebase64("${path.module}/templates/cloud-init.yaml")
}
```

> [!question]- Think first: A shared module loads a script with `file("${path.root}/scripts/setup.sh")`. It works in your root but reads the wrong file from another caller. Which path variable should it use instead, and why?
> **Solution:** The module owns the script, so anchor to its own directory with `path.module`: `"${path.module}/scripts/setup.sh"`. `path.root` points at whichever root module is calling, so other callers resolve to a path outside the module or fail.

## 3. What makes a module good: Brikman's qualities and Morris's CUPID

Brikman (Terraform: Up and Running, Ch. 8) gives four qualities for production-grade modules, and Morris (Infrastructure as Code, Ch. 5) gives five assessing properties — CUPID — that explain the same choices from design theory. Use Brikman's list as your review checklist and Morris's list when a boundary decision needs justification beyond taste.

*Table 3: Brikman's four qualities as a module review checklist.*

| Quality | Rule | Failure it prevents |
|---|---|---|
| Small | One coherent thing per module; split when concerns multiply | Twenty-minute plans, everyone-is-admin permissions, unreviewable destroy lines |
| Composable | Modules snap together through inputs and outputs | Copy-paste clones that drift apart per environment |
| Testable | Ships a runnable example and an automated test | Modules exercisable only inside a production-sized stack |
| Versioned | Semantic version tags with pinned dependencies | Silent breaking upgrades and "works on my machine" drift |

*Table 4: Morris's CUPID properties, applied to Terraform modules.*

| Property | Meaning | Module signal |
|---|---|---|
| Composable | Small surface area, minimal dependencies | Few inputs, few outputs, no hidden reads of caller state |
| Unix philosophy | Does one thing well | The name alone predicts the contents |
| Predictable | Deterministic and observable | Plan shows exactly what the module will create |
| Idiomatic | Feels native to the platform | Azure-shaped arguments, not imported AWS habits |
| Domain-based | Mirrors the problem domain | A "database" module, not a "null-resource plus disk" pile |

These qualitative rules admit quantitative proxies. Dalla Palma et al. [1] show that structural product metrics such as resource count, interface size, and dependency degree correlate with defect proneness in Infrastructure-as-Code, so a module with disciplined fan-in and fan-out is measurably easier to maintain than an equally correct module with a sprawling dependency graph. A compact formalism helps reviewers argue about boundary choices with numbers rather than adjectives:

$$S(m) = |I(m)| + |O(m)|, \qquad I_{\text{inst}}(m) = \frac{C_{e}(m)}{C_{a}(m) + C_{e}(m)}$$

where $S(m)$ is the interface surface of module $m$, $I(m)$ and $O(m)$ are its declared input and output sets, $C_{e}(m)$ is the number of modules that depend on $m$ (afferent coupling, or fan-in), $C_{a}(m)$ is the number of modules $m$ depends on (efferent coupling, or fan-out), and $I_{\text{inst}}(m)$ is Martin's instability ratio. A high interface surface raises the cognitive cost of every call site, while an instability near 1 identifies volatile modules that every change reaches downstream.

Rahman et al. [3] and Guerriero et al. [4] independently identify testing and maintainability as the principal gaps in enterprise IaC practice. Modules answer both gaps: the interface gives test authors a stable contract, and examples plus native tests make the contract executable instead of aspirational.

### 3.1 Library module taxonomy

Morris's library patterns (Infrastructure as Code, Ch. 10) name the shapes modules actually take in large organizations, including the two anti-patterns you must learn to refuse in review.

*Table 5: Library module patterns and anti-patterns.*

| Pattern | Essence | Verdict |
|---|---|---|
| Facade Module | Simple stable interface hiding complex implementation | The default goal for shared modules |
| Domain Entity | Models a domain concept such as "database" or "endpoint" | The reusable unit worth versioning |
| Bundle Module | Several related modules consumed as one unit | Good for opinionated platform offerings |
| Stack Module | A library module that can also deploy as its own stack | Bridge pattern with its own state on demand |
| Obfuscation Module | Hides complexity and understanding together | Anti-pattern — consumers cannot debug what they cannot see |
| Spaghetti Module | Tangled, low-cohesion, implicit dependencies | Anti-pattern — refactor toward facades or inline it |

> [!question]- Think first: A consumer asks for a shared module that hides twenty resource blocks and documents neither its inputs nor its outputs. Which library pattern is that, and which pattern should replace it?
> **Solution:** That is an obfuscation module, which hides complexity and understanding together so consumers cannot plan or debug it. Replace it with a facade module (or domain entity) exposing a small, documented input and output interface over the implementation.

## 4. Composition versus embedded modules

HashiCorp guidance favors **composition**: the root module calls many leaf modules directly and wires their outputs together, keeping control visible at the top level. The alternative, **embedded modules** (a `module` block inside a child module, possibly nested deeper), hides the wiring inside the child and turns the root into a thin caller of opaque bundles. Terraform has no class inheritance, so composition versus embedding is the Terraform spelling of the composition-versus-inheritance question other ecosystems ask.

Figure 2 contrasts flat composition with embedded nesting.

```mermaid
flowchart TD
    subgraph Root["Good: flat composition at the root"]
        R["Root module"] --> N["Leaf: network"]
        R --> S["Leaf: storage"]
        R --> K["Leaf: key-vault"]
        R --> L["Logic: naming and tags"]
    end
    subgraph Embedded["Risky: embedded nesting"]
        E["Root module"] --> B["Bundle module"]
        B --> B1["Leaf: network"]
        B --> B2["Leaf: storage"]
        B1 --> B3["Leaf: dns inside network"]
    end
```

*Figure 2: Flat composition versus embedded nesting. Flat composition keeps every leaf visible and testable at the root, whereas embedded bundles hide wiring depth inside intermediate modules.*

Glenn (Terraform at Scale, Ch. 5) relaxes the rule in two disciplined ways. First, treat third-party remote modules as opaque terminating systems even if they embed internally — you cannot safely consume a published module at all if its internal composition disqualifies it, so composition strictness applies to your own local and internal modules. Second, an embedded **super-bundle** is justified when root-level wiring degenerates into data gymnastics: deconstructing one leaf's outputs to reconstruct another leaf's inputs, trust domains that must move together, or a matching game so fragile that one rename breaks three call sites.

When you claim the super-bundle exception, document the business justification inside the bundle, state that consumers must use it as a unit, and expect reviewers to challenge it — the exception is a deliberate architecture decision, not a convenience.

### 4.1 Where to place `for_each`

Glenn's placement heuristic (Terraform at Scale, Ch. 11) decides repetition in one question: are you replicating the whole stack, or varying one resource type inside a fixed stack? Cookie-cutter whole stacks get `for_each` on the `module` block at the root; a variable count of one resource type inside an otherwise fixed pattern gets `for_each` on the resource inside the leaf.

A root-level `module "app_stack"` with `for_each = var.environments` replicates the whole stack per environment, while inside the leaf this resource varies by container:

```hcl
resource "azurerm_storage_container" "reports" {
  for_each              = var.containers
  name                  = each.key
  storage_account_id    = azurerm_storage_account.this.id
  container_access_type = "private"
}
```

> [!warning] Exam trap
> Composition is the expected default answer, but "never embed" is wrong. The exam-grade distinction is: compose your own leaf modules flatly at the root; consume third-party modules as opaque units; justify an embedded super-bundle only when wiring cost or trust boundaries demand it, and say so explicitly.

## 5. Sources, registries, and versioning

A module's `source` argument is its supply chain, and Glenn's rule is to pick one internal channel and be consistent — mixed registry, bucket, and local-path estates double the maintenance for no benefit. Table 6 covers the channels you will meet, with the Azure Verified Modules option called out because Microsoft's own pattern library has become the default starting point for Azure work.

*Table 6: Module sources you will use, and when each wins.*

| Source | Syntax sketch | Best for |
|---|---|---|
| Public Registry | `source = "Azure/avm-res-storage-storageaccount/azurerm"` | Community modules, Azure Verified Modules |
| Microsoft AVM | `Azure/avm-res-*` resource modules, `Azure/avm-ptn-*` pattern modules | Opinionated, Microsoft-maintained Azure patterns |
| Private Registry | HashiCorp Cloud Platform (HCP) Terraform or a self-hosted registry endpoint | Internal golden modules with governance |
| Git (GitHub) | `git::https://github.com/org/repo.git//modules/x?ref=v1.2.0` | Versioned internal modules without a registry |
| Git (Azure DevOps) | `git::ssh://git@ssh.dev.azure.com/v3/{org}/{project}/{repo}//{path}?ref=v1.2.0` | Estates standardized on Azure DevOps SSH |
| Local path | `source = "./modules/storage"` | Early adoption, single-team experiments |

**Azure Verified Modules (AVM)** deserve emphasis: the `Azure/avm-res-*` family publishes one module per Azure resource type (storage accounts, virtual networks, Key Vaults) with Microsoft-reviewed defaults for private networking, diagnostics, and role-based access control (RBAC), while `Azure/avm-ptn-*` publishes pattern modules that compose resources into landing-zone shapes. Starting from AVM and wrapping its secure defaults beats authoring forty resource blocks by hand — subject to the composition relaxation in Section 4, where you consume the published module as an opaque unit.

Pinning is non-negotiable in every remote channel: name the version, tag, or ref (`?ref=v1.2.0`) explicitly and never float on a branch or default HEAD, because an unpinned module can change under a calm plan and turn a routine apply into an unreviewed upgrade. After changing a pin, run `terraform init -upgrade` so the module cache under `.terraform/modules` actually refreshes.

### 5.1 Semantic versioning and deprecation

Registries require Semantic Versioning — `MAJOR.MINOR.PATCH`, with prerelease suffixes such as `-beta` or `-rc.1` — and Git-tagged modules follow the same grammar. Reserve major bumps for breaking interface changes (renamed or retyped variables, removed outputs), minor bumps for backward-compatible features, and patches for fixes that change nothing at the contract surface. The pessimistic constraint operator makes the compatibility contract explicit:

$$v_{\text{req}} \in [v_{\text{min}},\ (M(v_{\text{min}})+1).0.0)$$

where $v_{\text{req}}$ is the resolved dependency version, $v_{\text{min}}$ is the pinned `MAJOR.MINOR.PATCH` tuple, and $M(v_{\text{min}})$ extracts its major component. The formula encodes the SemVer promise that minor and patch releases stay contract-compatible within one major line.

Begoug et al. [2] study real-world Terraform module updates and document a persistent tension between stability and technical lag: teams that never raise pins accumulate stale dependencies and security debt, while teams that float on branches absorb breaking changes they never reviewed. Their empirical evidence supports the middle path recommended here — explicit pins combined with a scheduled, tested upgrade cadence.

Deprecation needs a schedule, not a surprise: Glenn's formula flags breaking changes at least six months ahead (nine to twelve months is safer), never keeps more than three versions available or more than two supported, and ties the calendar to the module's major-cadence rather than imposing one estate-wide release train. Simple stable modules may need nothing beyond minor and patch discipline — scale the ceremony to the consumer count.

Generate the interface documentation mechanically with `terraform-docs` so the README inputs and outputs tables cannot drift from `variables.tf` and `outputs.tf`, and wire that generation into pre-commit hooks so stale docs fail the commit instead of misleading the next caller.

**Bad:** Configuration teleported between environments with `sed` or `awk` string replacement — placeholders in non-variable places, arcane per-environment edits, and files nobody dares touch.

**Good:** Every environment difference expressed as variables, per-environment `.tfvars` files, and per-environment backend keys, so the same reviewed code deploys everywhere by changing data, not text. Glenn names the `sed`/`awk` pattern a permanent anti-pattern (Terraform at Scale, Ch. 5): it survives at Fortune-scale estates only because nobody has paid to remove it yet.

> [!question]- Think first: You change a module's registry pin from `1.4.2` to `2.0.0`. Which command must you run so the cached module matches, and what sort of interface change justified the major bump?
> **Solution:** Run `terraform init -upgrade` so the module cache under `.terraform/modules` refreshes to the new version. A major bump signals a breaking contract change such as a renamed or retyped variable or a removed output.

### 5.2 Worked example: a secure storage module and its root call site

The module below is a deliberately small facade: one storage account and its private containers, secure defaults baked in, caller-supplied identity values, and a stable output contract. Note the `azurerm ~> 4.0` forms throughout: the container takes `storage_account_id`, and every argument sits on its own line so `terraform fmt` output and reviewed code are identical.

```hcl
# modules/azure-storage-secure/versions.tf
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

```hcl
# modules/azure-storage-secure/variables.tf
variable "name" {
  description = "Globally unique storage account name, alphanumeric lowercase."
  type        = string

  validation {
    condition     = can(regex("^[a-z0-9]{3,24}$", var.name))
    error_message = "The storage account name must be 3 to 24 lowercase alphanumeric characters."
  }
}

variable "resource_group_name" {
  description = "Resource group that will contain the storage account."
  type        = string
}

variable "location" {
  description = "Azure region for the storage account."
  type        = string
}

variable "tags" {
  description = "Tags applied to every resource in the module."
  type        = map(string)
  default     = {}
}

variable "containers" {
  description = "Blob containers to create, mapping container name to access type."
  type        = map(string)
  default     = {}
}
```

```hcl
# modules/azure-storage-secure/main.tf
resource "azurerm_storage_account" "this" {
  name                          = var.name
  resource_group_name           = var.resource_group_name
  location                      = var.location
  account_tier                  = "Standard"
  account_replication_type      = "GRS"
  https_traffic_only_enabled    = true
  shared_access_key_enabled     = false
  public_network_access_enabled = false

  tags = var.tags
}

resource "azurerm_storage_container" "this" {
  for_each              = var.containers
  name                  = each.key
  container_access_type = each.value
  storage_account_id    = azurerm_storage_account.this.id
}
```

```hcl
# modules/azure-storage-secure/outputs.tf
output "storage_account_id" {
  description = "Resource ID of the storage account."
  value       = azurerm_storage_account.this.id
}

output "container_ids" {
  description = "Resource IDs of the created containers, keyed by name."
  value       = { for name, container in azurerm_storage_container.this : name => container.id }
}
```

The root call site owns everything the module must not guess: provider authentication, backend state, environment identity, and the secure name itself.

```hcl
# live/prod/storage/main.tf (root module)
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-global"
    storage_account_name = "sttfstateprod001"
    container_name       = "tfstate"
    key                  = "prod-storage.tfstate"
    use_azuread_auth     = true
    use_oidc             = true
  }
}

provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"

  features {}
}

module "reports_storage" {
  source = "../../../modules/azure-storage-secure"

  name                = "sttfreportsprod001"
  resource_group_name = "rg-app-prod-euwe"
  location            = "westeurope"

  containers = {
    reports = "private"
  }

  tags = {
    app         = "reports"
    environment = "prod"
    owner       = "platform"
  }
}
```

Read the call site as the contract in action: the root decides environment and identity, the leaf decides how a secure storage account is built, and the only coupling between them is the five inputs and two outputs declared in between. Promoting this folder to a private registry or a Git tag changes nothing at the call site except the `source` line and an added `version` or `?ref=` pin — which is exactly the portability Brikman's versioning discipline is buying you.

Figure 3 traces the module upgrade lifecycle from publication to apply.

```mermaid
sequenceDiagram
    participant CI as "CI pipeline"
    participant Reg as "Registry or Git tag"
    participant TF as "terraform init"
    participant Cache as ".terraform/modules"
    participant Plan as "plan and apply"
    CI->>Reg: "Publish v2.0.0 with changelog and deprecation notice"
    CI->>TF: "Update pin to v2.0.0"
    TF->>Reg: "Fetch exact ref"
    TF->>Cache: "Refresh cached module"
    Cache->>Plan: "Resolve new contract"
    Plan-->>CI: "Review diff for renamed inputs or outputs"
```

*Figure 3: Module upgrade lifecycle. A major version is published once, consumed through an explicit pin, refreshed into the local cache with `terraform init -upgrade`, and reviewed as a contract change before apply.*

> [!tip] Expert corner
> When a second root module needs the same shape, that is your trigger to promote a local module to a versioned remote module — registry or Git tag — instead of copying the folder. Glenn's local-module warning is blunt: a local module leaked into another root silently becomes a remote module with two agendas, and divergence compounds from the first divergent edit.

## Key takeaways

- Root modules own state and provider configuration; child and leaf modules share the caller's state; logic modules create no resources and exist to enforce naming, tagging, and validation in code.
- Follow the standard layout — `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`, `examples/`, `tests/` — and anchor module-relative file paths with `path.module`, never the caller's working directory.
- Review modules against Brikman's four qualities (small, composable, testable, versioned) and Morris's CUPID properties, and refuse obfuscation and spaghetti modules in review.
- Compose your own leaf modules flatly at the root; consume third-party modules such as AVM as opaque units; claim the embedded super-bundle exception only with a documented justification.
- Place `for_each` on the `module` block when replicating whole stacks and on the resource when varying one type inside a fixed stack.
- Source modules deliberately — Public Registry and Microsoft Azure Verified Modules (`Azure/avm-res-*`), a private registry, pinned Git tags including Azure DevOps SSH `?ref=v1.2.0`, or local paths early on — and govern them with SemVer, a six-to-twelve-month deprecation schedule, `terraform-docs`, and variable-driven configuration instead of `sed`/`awk` edits.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A child module reads a template with `file("templates/app.sh")` and breaks when a new root calls it from another folder. What is the bug, and what is the one-line fix?

> [!success]- Show solution
> **Answer:** Relative paths resolve against the caller's working directory, not the module file. Anchor the path with `path.module` as `"${path.module}/templates/app.sh"` so every caller resolves identically.
>
> **Why:** `path.module` is the directory of the module that owns the file, so it remains stable regardless of which root module invokes the module or where the operator launched Terraform.

### Question 2

Which module kind enforces your naming and tagging conventions without creating anything, and how do you test it cheaply?

> [!success]- Show solution
> **Answer:** A logic module returns computed names and tags as outputs and creates no resources. Test it through `terraform console` and native assertions, because there is no Azure state to manage.
>
> **Why:** Removing resource creation keeps the derivation pure and fast to test, while exposing the policy as an executable contract instead of a review comment.

### Question 3

A reviewer demands you inline a third-party AVM pattern module because it embeds leaf modules internally. What is Glenn's ruling?

> [!success]- Show solution
> **Answer:** Refuse: treat published third-party modules as opaque terminating systems even when they embed internally. Reserve flat-composition strictness for your own local and internal modules.
>
> **Why:** You cannot safely consume a published module if its internal composition disqualifies it, so composition discipline applies to modules you own and authorize, not to versioned external contracts.

### Question 4

You must deploy the same app stack into three environments and create a variable number of storage containers inside each stack. Where does each `for_each` belong?

> [!success]- Show solution
> **Answer:** Place `for_each` on the `module` block at the root for whole-stack replication across environments, and on the container resource inside the leaf for the variable container count within one stack.
>
> **Why:** Whole-stack replication duplicates the entire lifecycle per environment, while per-resource iteration handles one varying resource type inside an otherwise fixed stack.

### Question 5

A Git-sourced internal module floats on its default branch and changed behavior under a calm plan. Name the two controls that prevent recurrence.

> [!success]- Show solution
> **Answer:** Pin an explicit tag with `?ref=v1.2.0` (or a registry `version`) at every call site, and run `terraform init -upgrade` after changing the pin so the cached module under `.terraform/modules` matches the reviewed version.
>
> **Why:** A branch or default HEAD moves without any code change, so the module can change behavior under a calm plan; an explicit ref makes every upgrade a reviewed diff.

### Question 6

Your module README's input table no longer matches `variables.tf`. Which tool fixes this class of problem, and what workflow keeps it fixed?

> [!success]- Show solution
> **Answer:** `terraform-docs` generates the inputs and outputs tables mechanically from the declarations. Wiring it into pre-commit hooks so stale documentation fails the commit keeps the contract honest permanently.
>
> **Why:** Generated documentation cannot drift silently from `variables.tf` and `outputs.tf`, so the README stays a truthful interface contract for callers.

## References

1. S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2021). *Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics.* IEEE Transactions on Software Engineering. DOI: https://doi.org/10.1109/TSE.2021.3051492
2. M. Begoug, A. Ouni, and M. Chouchen (2025). *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM International Conference on Mining Software Repositories (MSR 2025). DOI: https://doi.org/10.1109/MSR66628.2025.00100
3. A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). *A Systematic Mapping Study of Infrastructure as Code Research.* Information and Software Technology (preprint: arXiv:1807.04872). https://arxiv.org/abs/1807.04872
4. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). DOI: https://doi.org/10.1109/ICSME.2019.00092

**Next chapter:** [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region|Multi-provider, multi-subscription, and multi-region]] extends the module contract across boundaries — provider aliases, `configuration_aliases`, and passing providers into modules so one design deploys safely into many Azure subscriptions and regions.
