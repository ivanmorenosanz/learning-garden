---
tags: [terraform, opentofu, terragrunt, atmos, iac, devops, learning, modules, architecture, dry, orchestration, stacks]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Terraform: Up and Running (Brikman), Ch. 4 and Ch. 8 — module composition, root isolation, and version pinning"
  - "Infrastructure as Code (Morris), Ch. 5 and Ch. 10 — stack isolation, CUPID, and shared versus single-service stacks"
  - "Terraform at Scale (Glenn), Ch. 5 — root, leaf, and logic modules, registries, and multi-root de-duplication"
  - "Parnas (1972), On the Criteria to Be Used in Decomposing Systems into Modules, Communications of the ACM — DOI: https://doi.org/10.1145/361598.361623"
  - "Sokolowski, Weisenburger, and Salvaneschi (2023), Decentralizing Infrastructure as Code, IEEE Software — DOI: https://doi.org/10.1109/MS.2022.3192968"
  - "Begoug, Ouni, and Chouchen (2025), How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates, IEEE/ACM MSR 2025 — DOI: https://doi.org/10.1109/MSR66628.2025.00100"
  - "Dalla Palma et al. (2020), Toward a Catalog of Software Quality Metrics for Infrastructure Code, Journal of Systems and Software — DOI: https://doi.org/10.1016/j.jss.2020.110726"
  - "Dalla Palma et al. (2022), Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics, IEEE Transactions on Software Engineering — DOI: https://doi.org/10.1109/TSE.2021.3051492"
  - "Terragrunt Documentation — https://terragrunt.gruntwork.io/docs/"
  - "Atmos Documentation — https://atmos.tools/"
  - "HashiCorp Terraform Stacks Documentation — https://developer.hashicorp.com/terraform/language/stacks"
  - "OpenTofu Documentation — https://opentofu.org/docs/"
---

# 04. Terragrunt, Atmos, and DRY multi-root orchestration

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 4 — Modules and Architecture|Theme 4 — Modules and Architecture]] · Prev: [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces|03 — IaC stack architecture and design forces]] · Next: [[DevOps/Terraform/04_Modules_And_Architecture/05_Terraform_Stacks_Components_Deployments_And_Deferred_Changes|05 — Terraform Stacks: components, deployments, and deferred changes]]

> [!abstract] Abstract
> Multi-root Terraform preserves blast-radius isolation but duplicates backend configuration, provider wiring, and variable plumbing across every environment and region root, while naive de-duplication couples unrelated stacks and obscures failure domains [1][2]. This chapter examines two orchestration layers that sit above native Terraform: Terragrunt, which generates per-unit HCL and models cross-unit dependencies, and Atmos, which keeps immutable components separate from hierarchical YAML stack catalogs [7][8]. Drawing on Parnas's information-hiding criteria and empirical work on IaC structural complexity and dependency churn, it compares both tools against plain multi-root layouts and native Terraform Stacks so architects can choose the lowest-complexity mechanism that preserves explicit contracts and bounded blast radius [1][4][5][6].

**In one sentence:** DRY orchestration should eliminate repeated boilerplate without erasing the stack boundaries that contain failure and control state.

**If you remember only one thing:** Every abstraction layer above Terraform trades transparency for consistency; adopt it only when the generated artifacts remain readable, reviewable, and reproducible by a new engineer.

> [!info] New to DRY orchestration?
> Imagine a chain of restaurants that all share one standard operating manual but each has its own kitchen, cash register, and health inspection. The manual is reused (DRY), yet each kitchen fails independently and keeps its own books (isolated state). Terragrunt and Atmos are ways of distributing the manual and wiring each kitchen's address automatically, instead of photocopying the whole manual into every restaurant folder.

## 1. The DRY multi-root tension

A conventional multi-root layout stores one Terraform root per environment, region, and layer — for example `live/prod/eastus/network/` and `live/prod/westus2/network/` [3]. Each root owns its own state file, declares its own `terraform { backend "azurerm" {} }` block, configures `provider "azurerm"` with subscription and tenant values, and wires upstream outputs into local variables. At ten roots this is tolerable; at fifty it becomes a maintenance surface where a single backend key-format change requires fifty identical edits, and one missed edit silently writes production state into a staging container.

At the same time, the opposite failure is equally real. A single mega-root that instantiates every module for every environment removes duplication by collapsing all blast radius into one state and one plan. This violates Parnas's criterion that modules be decomposed around information hiding and change isolation: when an unrelated storage change requires replanning networking and Kubernetes, the decomposition no longer reflects the system's real boundaries [1]. Morris's stack-isolation principle reaches the same conclusion from operations, arguing that independent deployment lifecycles and independent teams justify independent stacks [2].

The correct target is therefore not maximal DRY. It is **orthogonal DRY**: remove textual duplication of plumbing (backend, provider, dependency addresses, version pins) while preserving one state per deployable unit and one explicit contract per dependency. Empirical studies of Infrastructure as Code report that structural complexity, module count, and dependency staleness correlate with defect proneness and maintenance burden, so both extremes — copy-paste sprawl and opaque meta-programming — carry measurable cost [5][6].

*Table 1: What should be shared versus isolated in a multi-root estate.*

| Concern | Share (DRY) | Isolate (per root/unit) | Rationale |
|---|---|---|---|
| Backend key, provider values | Generated from one template | Derived at runtime from unit path | Eliminates 50-edit backend drift |
| Module source and version pin | Pinned in one catalog or root config | Consumed by each unit | Prevents version skew |
| State file and lock | Never shared | Exactly one per unit | Bounds blast radius and plan time |
| Upstream outputs | Declared dependency contract | Fetched per downstream unit | Avoids hidden coupling |
| Environment sizing | Typed inputs in stack catalog | Applied per unit | Keeps one codebase, many instances |

> [!warning] Production / Exam trap
> Copying `terraform_remote_state` between roots to read outputs is a dependency edge, not shared state. Two roots that freely read each other's full state create an implicit contract on internal attribute names; a refactor in the upstream root then breaks downstream plans with no compile-time warning. Always publish a narrow output surface for cross-root consumption.

Testing the boundary between generation and reuse sharpens why backend configuration must be handled differently from ordinary module code.

> [!question]- Think first: Your team wants to move backend blocks into a shared child module to eliminate duplication. Why does this not work?
> **Solution:** Backend configuration cannot be defined inside reusable child modules; Terraform only allows `backend` in the root module of a configuration. De-duplication therefore requires a generator (Terragrunt, Atmos templating, or a scaffold script) that emits root files, additional HCL files included in the root, or tooling that injects backend settings at run time.

## 2. Terragrunt deep dive

Terragrunt is a thin orchestrator that wraps Terraform or OpenTofu commands, generates root configuration files, resolves cross-unit dependencies, and runs them in dependency order. Each deployable unit lives in its own directory with a `terragrunt.hcl` that usually contains only module source, inputs, and dependency declarations; shared plumbing lives in a parent `root.hcl`.

### 2.1 Root configuration, includes, and generation

The top-level `root.hcl` holds the shared backend and provider templates. Function calls such as `find_in_parent_folders("root.hcl")` and `path_relative_to_include()` let every child derive its own backend key from its directory path, so a unit at `prod/eastus/network` automatically receives key `prod-eastus-network.tfstate`.

```hcl
# live/root.hcl — shared at the top of the environment tree
locals {
  # Shared organization-level defaults, overridable per environment
  org_prefix = "contoso"
  tf_version = "1.13.0"
}

remote_state {
  backend = "azurerm"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    resource_group_name  = "rg-tfstate-${local.org_prefix}"
    storage_account_name = "sttfstatemulti"
    container_name       = "tfstate"
    key                  = "${replace(path_relative_to_include(), "/", "-")}.tfstate"
    use_azuread_auth     = true
  }
}

generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<-EOT
    terraform {
      required_version = ">= 1.10.0"
      required_providers {
        azurerm = {
          source  = "hashicorp/azurerm"
          version = "~> 4.0"
        }
      }
    }
    provider "azurerm" {
      features {}
      subscription_id = var.subscription_id
      tenant_id       = var.tenant_id
    }
  EOT
}
```

The generated files are real `.tf` files in the unit directory, which means `terraform`/`tofu` commands executed directly inside the unit still work after one Terragrunt run has materialized them. Because these files are machine-generated, they are conventionally listed in `.gitignore`; the `terragrunt.hcl` and `root.hcl` are the reviewable source of truth.

A child unit then stays short and readable:

```hcl
# live/prod/eastus/network/terragrunt.hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

terraform {
  source = "git::https://example.com/platform-modules.git//network?ref=v2.4.0"
}

locals {
  env      = "prod"
  region   = "eastus"
  peer_ref = "2026-12"
}

inputs = {
  name_prefix     = "${include.root.locals.org_prefix}-${local.env}-${local.region}"
  location        = local.region
  address_space   = ["10.20.0.0/16"]
  subscription_id = get_env("ARM_SUBSCRIPTION_ID")
  tenant_id       = get_env("ARM_TENANT_ID")
  tags = {
    environment = local.env
    region      = local.region
    owner       = "platform-team"
  }
}
```

### 2.2 Dependency blocks, mocks, and DAG execution

Units frequently need outputs from other units. The `dependency` block expresses that edge explicitly and controls how Terragrunt obtains outputs. For a clean-slate environment, upstream resources do not exist yet, so a strict `dependency` that fetches real outputs causes `validate` and `plan` to fail before the first `apply`. `mock_outputs` supplies deterministic placeholders for those commands, gated by `mock_outputs_allowed_terraform_commands`.

```hcl
# live/prod/eastus/aks/terragrunt.hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}

terraform {
  source = "git::https://example.com/platform-modules.git//aks?ref=v2.4.0"
}

dependency "network" {
  config_path = "../network"

  mock_outputs = {
    vnet_id          = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/mock/providers/Microsoft.Network/virtualNetworks/mock-vnet"
    aks_subnet_id    = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/mock/providers/Microsoft.Network/virtualNetworks/mock-vnet/subnets/aks"
  }
  mock_outputs_allowed_terraform_commands = ["validate", "plan"]
  mock_outputs_merge_strategy_with_state  = "shallow"
}

inputs = {
  location       = "eastus"
  vnet_id        = dependency.network.outputs.vnet_id
  aks_subnet_id  = dependency.network.outputs.aks_subnet_id
  node_pool_zones = ["1", "2", "3"]
}
```

The mocks are a compile-time stand-in, not a runtime bypass: once the network unit has been applied and its outputs exist, Terragrunt prefers real outputs even during `plan`. If the upstream state still lacks an output while running `apply`, the command fails fast, which is the intended guardrail against applying with fake identifiers.

Orchestration across many units uses `terragrunt run --all plan` (and the legacy alias `run-all plan`) which builds a directed acyclic graph from include and dependency edges and runs each unit's Terraform command in topological order, honoring parallelism limits. Because the graph is explicit, Terragrunt can enforce ordering without scripted state-file peeking, and `before_hook`/`after_hook` blocks can run shared validation, linting, or credential checks around each unit.

```hcl
# live/root.hcl — shared hooks applied to every included unit
before_hook "fmt_check" {
  commands = ["plan", "apply"]
  execute  = ["terraform", "fmt", "-check", "-recursive"]
}

after_hook "lint" {
  commands     = ["plan"]
  execute      = ["tflint", "--chdir=${get_terragrunt_dir()}"]
  run_on_error = false
}
```

Hooks should stay deterministic and side-effect-light; using them to patch state, rewrite plans, or depend on undeclared files turns the DAG runner into a hidden second configuration language. Keep hook commands identical in local and CI environments by pinning tool versions and passing inputs explicitly through environment variables or shared locals. Also account for `--terragrunt-parallelism` when many independent units plan against the same cloud subscription, because provider throttling can make aggressive fan-out slower than a modest concurrency limit.

The dependency graph also explains why Terragrunt plans scale better than ad hoc scripts: `run --all` knows which units are affected by changed inputs when include or dependency metadata changes, and a failure in one branch stops or isolates downstream work instead of leaving a partially applied estate with no recorded ordering.

```mermaid
flowchart TD
    Root["root.hcl (backend + provider templates)"] -->|"include root"| Net["Unit: prod/eastus/network"]
    Root -->|"include root"| AKS["Unit: prod/eastus/aks"]
    Root -->|"include root"| App["Unit: prod/eastus/app"]
    Net -->|"generates backend.tf + provider.tf"| NetState[("State: prod-eastus-network.tfstate")]
    AKS -->|"generates backend.tf + provider.tf"| AKSState[("State: prod-eastus-aks.tfstate")]
    App -->|"generates backend.tf + provider.tf"| AppState[("State: prod-eastus-app.tfstate")]
    Net -.->|"dependency outputs + mock_outputs"| AKS
    AKS -.->|"dependency outputs"| App
    AKS -->|"plan/apply fan-out"| DAG["run --all DAG runner"]
```

*Figure 1: Each Terragrunt unit derives its own backend key and provider configuration from a shared root include, while dependency blocks create the DAG that `run --all` executes in topological order.*

> [!tip] Expert corner
> Pin the Terragrunt CLI version in CI and set `TG_TF_PATH=tofu` to run the entire unit graph on OpenTofu instead of Terraform. Because Terragrunt generates standard `.tf` files and invokes the underlying binary, OpenTofu 1.7–1.11 works for modules that avoid Terraform-only features, but verify provider and state migration compatibility before switching an existing estate [10].

Newer Terragrunt releases also introduce a Stacks configuration file, `terragrunt.stack.hcl`, which declares generated units from reusable templates without requiring one hand-maintained directory per unit. It remains Terragrunt-specific syntax rather than native Terraform Stacks, so treat it as code generation plus DAG orchestration rather than as the HashiCorp product described in the next chapter.

> [!question]- Think first: A `plan` on a brand-new environment fails because the upstream network unit has never been applied. Which Terragrunt feature resolves this, and how is it bounded?
> **Solution:** `mock_outputs` combined with `mock_outputs_allowed_terraform_commands = ["validate", "plan"]` provides placeholder outputs so planning can proceed before upstream apply. The allow-list keeps mocks out of `apply`, preventing accidental use of fake IDs; once real state outputs exist they take precedence.

## 3. Atmos deep dive

Atmos takes a different separation strategy: it keeps Terraform components immutable and pushes all environment variation into hierarchical YAML stack configurations. A **component** is a reusable Terraform root under `components/terraform/<name>/`; a **stack** is a YAML file under `stacks/` that selects components and supplies inputs through inheritance and deep merge.

This separation matters because Terraform code and business configuration change at different cadences and have different reviewers. Component code is versioned and tested once; stack YAML is reviewed per environment and assembled through catalog inheritance, so a new region can often be added by composing existing catalog entries without touching any HCL.

```yaml
# stacks/catalog/vpc/defaults.yaml
components:
  terraform:
    vpc:
      metadata:
        component: vpc
      vars:
        enabled: true
        cidr_block: "10.20.0.0/16"
        tags:
          managed_by: atmos
```

```yaml
# stacks/orgs/contoso/prod/eastus.yaml
import:
  - catalog/vpc/defaults

vars:
  environment: prod
  region: eastus
  namespace: contoso

components:
  terraform:
    vpc:
      vars:
        cidr_block: "10.30.0.0/16"
        azs:
          - eastus-1
          - eastus-2
          - eastus-3
```

Atmos deep-merges maps while list replacement follows explicit merge rules, so environment stacks inherit catalog defaults and override only what differs. Commands stay in Atmos rather than shell wrappers around generated files: `atmos terraform plan <component> -s <stack>` resolves the merged configuration, renders a backend config and varfile, and calls Terraform or OpenTofu. There is no wrapper HCL template engine to debug, which lowers the conceptual surface for teams already comfortable with YAML and Git review.

```mermaid
flowchart LR
    Cat["stacks/catalog (shared defaults)"] --> Merge["Deep-merge resolver"]
    Org["stacks/orgs/contoso/prod/eastus.yaml"] --> Merge
    Merge -->|"resolved vars + backend"| Runner["atmos terraform plan/apply"]
    Comp["components/terraform/vpc (immutable HCL)"] --> Runner
    Runner -->|"plan/apply"| State[("Per-component state")]
```

*Figure 2: Atmos resolves environment-specific inputs by deep-merging stack catalog YAML, then invokes Terraform or OpenTofu against immutable components with generated backend configuration.*

> [!warning] Production / Exam trap
> Deep merge is convenient but can hide which layer supplied a value. A typo in an environment override key does not fail merge — it simply adds an unused key while the catalog default silently remains active. Always inspect the resolved configuration with Atmos describe commands in review and validate stack schemas in CI.

## 4. Comparative architecture and selection criteria

The four approaches occupy different points on the transparency-versus-consistency curve. Plain multi-root Terraform is the most transparent and the least DRY. Terragrunt adds generated HCL and a DAG runner while staying native-HCL and OpenTofu-compatible. Atmos emphasizes YAML catalogs and immutable components with a separate CLI. Native Terraform Stacks move orchestration into HCL stacks features with first-class deferred changes, but require HCP Terraform or Terraform Enterprise and do not run on OpenTofu [9].

*Table 2: Comparative architecture of multi-root orchestration options.*

| Dimension | Plain multi-root | Terragrunt | Atmos | Native Terraform Stacks |
|---|---|---|---|---|
| Primary unit | Directory root | Unit (`terragrunt.hcl`) | Component + stack | Component + deployment |
| Duplication removed | None | Backend, provider, deps | Inputs, backend, catalogs | Components, providers, deploys |
| Blast radius | One state per root | One state per unit | One state per component-stack | One state per deployment |
| OpenTofu support | Yes | Yes (`TG_TF_PATH=tofu`) | Yes via binary config | No |
| Lock-in | Lowest | Terragrunt CLI syntax | Atmos CLI + YAML model | HCP Terraform platform |
| CI integration | Direct CLI | `run --all` in CI | `atmos` commands in CI | HCP-driven runs |
| Onboarding cost | Low | Moderate | Moderate to high | High (new model) |
| Best fit | Small estate | HCL-centric teams | YAML-centric platform teams | HashiCorp-native multi-region estates |

A useful decision rule is to pick the tool that makes the dependency graph explicit with the fewest moving parts. If fewer than roughly ten roots exist and changes are infrequent, plain multi-root wins on transparency. When roots exceed what a team can update consistently by hand and modules are already strong, Terragrunt's generated HCL is a natural fit. When configuration variation is the dominant complexity and reviewers prefer declarative YAML, Atmos pays off. Choose native Terraform Stacks when the organization is already on HCP Terraform and needs built-in deferred changes and orchestration for multi-component deployments.

*Table 3: Failure-mode comparison and mitigation.*

| Failure mode | Most exposed tool | Mitigation |
|---|---|---|
| Stale generated `.tf` files | Terragrunt | Regenerate in CI and ignore generated files in Git |
| Merge-key typo hides default | Atmos | Schema validation plus resolved-config diff in review |
| Mock outputs used accidentally | Terragrunt | Restrict `mock_outputs_allowed_terraform_commands` |
| Hidden cross-root coupling | Plain multi-root | Publish narrow outputs and declare dependencies |
| Platform lock-in | Native Stacks | Evaluate portability before standardizing |

$$\text{Maintenance cost} = N_{\text{roots}} \cdot c_{\text{boilerplate}} + E_{\text{deps}} \cdot c_{\text{contract}} + M \cdot c_{\text{abstraction}}$$

In this informal cost model, $N_{\text{roots}}$ is the number of deployable roots, $E_{\text{deps}}$ is the number of explicit or implicit cross-root edges, $M$ is the number of orchestration mechanisms layered on top, and the $c$ terms are per-item review and debugging costs. Adding an orchestrator reduces the first term but raises the third; the model is useful only as a prompt to measure real change frequency, not as a precise forecast.

**Bad:** Duplicating backend blocks and provider configuration into every root by copy-paste, then fixing a storage account rename in forty-nine directories and missing one.

**Good:** Generating backend and provider configuration from a single shared template keyed by each unit's relative path, while leaving one state file and one root per unit.

> [!important]
> DRY at the plumbing layer, explicit at the contract layer. The moment an abstraction hides which state a change touches or which dependency supplies a value, it has stopped reducing cost and started increasing risk.

That principle becomes concrete when portability constraints eliminate one of the candidate orchestration layers outright.

> [!question]- Think first: Your organization runs OpenTofu 1.9 across three clouds and wants multi-region orchestration with zero platform lock-in. Between Terragrunt, Atmos, and native Terraform Stacks, which class of options is viable and why?
> **Solution:** Native Terraform Stacks are unavailable on OpenTofu and require HCP Terraform or Terraform Enterprise, so they are excluded. Both Terragrunt and Atmos can invoke OpenTofu; choose between them based on whether the team prefers generated HCL units (Terragrunt) or YAML stack catalogs over immutable components (Atmos).

## Key takeaways

- DRY orchestration should remove repeated backend, provider, and input plumbing while preserving one state per deployable unit and explicit dependency contracts.
- Parnas's information-hiding criterion and Morris's stack isolation both warn against collapsing unrelated concerns into a single mega-root just to avoid duplication [1][2].
- Terragrunt generates per-unit `backend.tf` and `provider.tf` from `root.hcl`, derives keys via `path_relative_to_include()`, and executes a dependency DAG with `run --all`.
- `dependency` blocks with `mock_outputs_allowed_terraform_commands = ["validate", "plan"]` enable clean-slate planning without letting fake outputs reach `apply`.
- Atmos separates immutable Terraform components from hierarchical YAML stack catalogs, relying on deep merge and resolved-config inspection to control variation.
- `terragrunt.stack.hcl` and native Terraform Stacks share a name but differ fundamentally: the former is Terragrunt code generation, the latter is a HashiCorp platform feature.
- OpenTofu compatibility narrows the choice to plain multi-root, Terragrunt, or Atmos; native Stacks require HCP Terraform or Terraform Enterprise.
- Module and provider dependency staleness is empirically linked to maintenance burden, so pin versions centrally regardless of orchestrator choice [4][6].

## Chapter exam

### Question 1

A Terragrunt estate has fifty units and a new engineer asks why `backend.tf` is missing from Git. Explain the intended workflow and the risk if generated files are committed.

> [!success]- Show solution
> **Answer:** `root.hcl` generates `backend.tf` and `provider.tf` at run time via `generate` blocks; these files are derived artifacts and normally ignored. Committing them risks drift from the template and accidental hand edits that are silently overwritten by `overwrite_terragrunt`.
>
> **Why:** The reviewable source of truth must be `root.hcl` and child `terragrunt.hcl`. Generated files should be reproducible from those inputs in CI, and `if_exists` policy should be deliberate so local edits are not trusted.

### Question 2

During the first CI run for a new environment, `terragrunt run --all plan` fails in the AKS unit because the network outputs do not exist. What is the minimal fix, and why not just add `apply` to the mock allow-list?

> [!success]- Show solution
> **Answer:** Add `mock_outputs` and keep `mock_outputs_allowed_terraform_commands = ["validate", "plan"]`. Adding `apply` would permit creation using placeholder subnet IDs, producing resources pointing at nonexistent paths.
>
> **Why:** Mocks exist to let static checks and plans proceed before upstream apply. The allow-list is the safety boundary; once upstream state is applied, real outputs take precedence automatically.

### Question 3

An Atmos stack override contains `cidr_blok: "10.40.0.0/16"` instead of `cidr_block`. What happens during deep merge, and what guardrail should have caught it?

> [!success]- Show solution
> **Answer:** The typo becomes an extra unused key while the catalog default `cidr_block` remains in effect, so the plan may still succeed with the wrong CIDR. Schema validation or a resolved-config diff in review catches unknown keys.
>
> **Why:** Map deep merge does not reject unknown keys by default. Treating stack YAML as a typed interface and validating it in CI prevents silent default inheritance.

### Question 4

Compare blast radius of a single mega-root that instantiates all environments versus a Terragrunt unit-per-environment layout.

> [!success]- Show solution
> **Answer:** The mega-root shares one state and lock across all environments, so one failed apply or corrupt lock affects everything and plans grow slow and risky. Unit-per-environment isolates each state and dependency edge, limiting failure and plan duration.
>
> **Why:** Blast radius follows state boundaries, not directory aesthetics. Isolating state per unit also enables parallel CI plans while keeping dependency ordering explicit.

### Question 5

Your team is on OpenTofu 1.10 and wants built-in multi-region deferred changes with no third-party CLI. A vendor proposes native Terraform Stacks. Evaluate the proposal.

> [!success]- Show solution
> **Answer:** The proposal is not compatible with the stated constraints: native Terraform Stacks require HCP Terraform or Terraform Enterprise and do not run on OpenTofu. Use layered roots or an orchestrator such as Terragrunt or Atmos, and emulate deferred dependencies with explicit layering.
>
> **Why:** Platform features and IaC engines are separate portability axes. Writing `.tfcomponent.hcl` stacks would also not be executable by OpenTofu, creating migration lock-in.

### Question 6

A reviewer objects that Terragrunt's generated provider configuration hides subscription selection from code review. Propose a concrete compromise.

> [!success]- Show solution
> **Answer:** Keep subscription and tenant values as explicit inputs or environment variables read in the unit and passed to the generated provider template, and add a CI check that renders the generated provider for each unit and diffs it or validates expected values.
>
> **Why:** Generation is acceptable when the inputs and template are reviewable and CI proves the rendered output. The anti-pattern is undocumented `get_env` calls that make the effective provider target invisible in review.

### Question 7

You must choose between Atmos and Terragrunt for a platform with 120 environment-region combinations, strong Terraform module testing, and a team that reviews HCL daily but rarely edits YAML. Which fits better, and what would flip the decision?

> [!success]- Show solution
> **Answer:** Terragrunt fits better because the team's expertise and review habits center on HCL and the heavy variation is plumbing (backend keys, provider wiring, dependency edges). Atmos would become preferable if configuration variation dominated and product teams needed to add environments through declarative catalogs without touching HCL.
>
> **Why:** Tool selection should minimize the number of new concepts the existing reviewers must maintain. Both tools can solve the DAG and duplication problem; the deciding factor is which configuration language becomes the long-term interface.

## References

1. D. L. Parnas (1972). *On the Criteria to Be Used in Decomposing Systems into Modules.* Communications of the ACM 15(12), 1053–1058. DOI: https://doi.org/10.1145/361598.361623
2. K. Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age* (2nd ed.). O'Reilly Media.
3. Y. Brikman (2022). *Terraform: Up and Running: Writing Infrastructure as Code* (3rd ed.). O'Reilly Media.
4. D. Sokolowski, P. Weisenburger, and G. Salvaneschi (2023). *Decentralizing Infrastructure as Code.* IEEE Software. DOI: https://doi.org/10.1109/MS.2022.3192968
5. S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2020). *Toward a Catalog of Software Quality Metrics for Infrastructure Code.* Journal of Systems and Software 170. DOI: https://doi.org/10.1016/j.jss.2020.110726
6. M. Begoug, A. Ouni, and M. Chouchen (2025). *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM MSR 2025. DOI: https://doi.org/10.1109/MSR66628.2025.00100
7. Gruntwork. *Terragrunt Documentation.* https://terragrunt.gruntwork.io/docs/
8. Atmos. *Atmos Documentation.* https://atmos.tools/
9. HashiCorp. *Terraform Stacks Documentation.* https://developer.hashicorp.com/terraform/language/stacks
10. OpenTofu. *OpenTofu Documentation.* https://opentofu.org/docs/

**Next chapter:** [[DevOps/Terraform/04_Modules_And_Architecture/05_Terraform_Stacks_Components_Deployments_And_Deferred_Changes|Terraform Stacks: components, deployments, and deferred changes]] moves from external orchestrators into native stack primitives — `.tfcomponent.hcl`, `.tfdeploy.hcl`, deferred changes across Kubernetes and cluster endpoints, and the governance trade-offs of HCP Terraform.
