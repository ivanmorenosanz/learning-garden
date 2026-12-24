---
tags: [terraform, stacks, hcp-terraform, iac, devops, learning, modules, architecture, deferred-changes, orchestration, policy]
created: 2026-12-24
updated: 2026-12-24
source:
  - "HashiCorp Terraform Stacks Documentation — https://developer.hashicorp.com/terraform/language/stacks"
  - "HashiCorp Terraform Documentation — https://developer.hashicorp.com/terraform/docs"
  - "Terraform at Scale (Glenn), Ch. 5 and Ch. 10 — multi-environment estate structure, orchestration, and governance"
  - "Terraform in Depth (Hafner), Ch. 11 and Ch. 12 — OpenTofu portability and large-scale configuration patterns"
  - "Parnas (1972), On the Criteria to Be Used in Decomposing Systems into Modules, Communications of the ACM — DOI: https://doi.org/10.1145/361598.361623"
  - "Sokolowski, Weisenburger, and Salvaneschi (2023), Decentralizing Infrastructure as Code, IEEE Software — DOI: https://doi.org/10.1109/MS.2022.3192968"
  - "Opdebeeck et al. (2026), An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance, ACM — DOI: https://doi.org/10.1145/3793302.3793355"
  - "Dalla Palma et al. (2022), Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics, IEEE Transactions on Software Engineering — DOI: https://doi.org/10.1109/TSE.2021.3051492"
  - "Begoug, Ouni, and Chouchen (2025), How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates, IEEE/ACM MSR 2025 — DOI: https://doi.org/10.1109/MSR66628.2025.00100"
  - "OpenTofu Documentation — https://opentofu.org/docs/"
  - "Terragrunt Documentation — https://terragrunt.gruntwork.io/docs/"
  - "Atmos Documentation — https://atmos.tools/"
---

# 05. Terraform Stacks: components, deployments, and deferred changes

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 4 — Modules and Architecture|Theme 4 — Modules and Architecture]] · Prev: [[DevOps/Terraform/04_Modules_And_Architecture/04_Terragrunt_Atmos_And_DRY_Multi_Root_Orchestration|04 — Terragrunt, Atmos, and DRY multi-root orchestration]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns|01 — Azure networking and security patterns]]

> [!abstract] Abstract
> Traditional Terraform binds one configuration directory to one state, forcing multi-region and multi-environment estates into glue pipelines, forked roots, or cross-workspace `terraform_remote_state` chains that obscure dependency order and explode change cost. Terraform Stacks — generally available on HCP Terraform from Terraform 1.13 and extended in 1.14 with policy governance — introduce declarative `.tfcomponent.hcl` and `.tfdeploy.hcl` files that separate reusable components from deployment fan-out and model dependencies natively [1]. Its defining mechanism, deferred changes, allows a single stack run to create a cluster endpoint and dependent Kubernetes resources across sequential planning passes without external orchestration scripts, though the feature remains tied to HashiCorp's managed platform and unavailable in OpenTofu [2][10]. The central conclusion is that Stacks simplify orchestration only for organizations willing to accept platform lock-in, while smaller or OpenTofu-based estates remain better served by layered roots, Terragrunt, or Atmos.

**In one sentence:** Terraform Stacks replace multi-root glue with declarative components and deployments that the platform fans out, deploys, and re-plans automatically when earlier resources produce inputs for later ones.

**If you remember only one thing:** Deferred changes turn one apparently impossible plan into an ordered sequence of partial plans, so a single stack definition can safely create a cluster and then deploy its workloads without a human or shell script in between.

> [!info] New to Terraform Stacks?
> Think of a restaurant franchise blueprint. The blueprint describes every station, the equipment each needs, and how dishes flow between them (components). A regional opening plan lists which cities get restaurants and who approves each opening (deployments). When the kitchen equipment for a new city has not arrived yet, the opening manager marks the dependent prep steps as waiting, completes the delivery, and automatically resumes the remaining steps once the equipment is installed — that is a deferred change.

## 1. The multi-component orchestration problem

A single Terraform root can create a network, an Azure Kubernetes Service cluster, and Kubernetes workloads only if the workloads are modeled with the same providers and do not depend on runtime cluster endpoints that are unknown at plan time. In practice, teams split these into separate roots because cluster provisioning and workload deployment have different lifecycles, permissions, and teams [3], [4]. The split solves lifecycle alignment but creates an orchestration gap: someone must sequence the roots, pass outputs, and trigger the next pipeline stage after the cluster applies.

Native Terraform Stacks address this gap by making orchestration part of the configuration language and platform runtime. A stack is a collection of components and deployments described in two file types. `.tfcomponent.hcl` declares providers, components (wrapping ordinary Terraform modules), variables, outputs, and removed blocks. `.tfdeploy.hcl` declares deployment identities, deployment groups, auto-approval and orchestration rules, and cross-stack outputs for linked stacks [1]. Unlike workspace-per-root layouts, the stack runtime knows every component-deployment edge and can schedule them as one graph.

This preserves Parnas's modular boundaries at the component level while letting the platform coordinate across them [5], [6]. The risk is that the platform itself becomes a dependency: Stacks currently run on HCP Terraform or Terraform Enterprise, require Terraform 1.13 or later for general availability, and are not implemented by OpenTofu [10]. That trade-off must be evaluated explicitly before standardization.

*Table 1: Traditional multi-root orchestration versus Terraform Stacks.*

| Concern | Multi-root plus glue pipelines | Terraform Stacks |
|---|---|---|
| Root definition | One directory per environment-root | One component definition reused across deployments |
| Fan-out | Matrix jobs or copied workspaces | Multiple `deployment` blocks (up to 20) in `.tfdeploy.hcl` |
| Dependency wiring | `terraform_remote_state` or pipeline artifacts | Native component references and stack graph |
| Sequencing | External pipeline stages or manual gates | Platform orchestration rules and dependency order |
| Cross-component unknowns | Plan fails or requires two runs and manual trigger | Deferred changes and automatic re-plan passes |
| Portability | Any Terraform or OpenTofu binary | HCP Terraform or Terraform Enterprise only |
| Policy hooks | OPA or Sentinel per workspace | Stack-aware `tfpolicy` governance in 1.14+ |

> [!warning] Production / Exam trap
> Terraform Stacks are not a drop-in replacement for Terragrunt or Atmos. Their syntax is different (`.tfcomponent.hcl`, not `.tf`), their execution engine is the HCP Terraform platform, and `terraform stacks` commands require an authenticated platform context for real runs. Do not promise OpenTofu compatibility for a stack design; verify every module against stack constraints and provider support before committing.

The reason Stacks exist at all becomes clear when you trace a cluster and its workloads through a single traditional plan.

> [!question]- Think first: Why does a single traditional root often fail when it tries to create an AKS cluster and install Helm charts into that cluster in the same run?
> **Solution:** The Helm provider needs the cluster's API endpoint and credentials at provider configuration time, but those values are unknown until AKS creation finishes. Terraform plans with unknown values, so provider-dependent resources cannot be configured reliably in the same plan; splitting into two roots forces external sequencing, while Stacks use deferred changes to schedule a second plan pass automatically.

## 2. Stack syntax and architecture

### 2.1 `.tfcomponent.hcl` — providers, variables, components, outputs, removed

A `.tfcomponent.hcl` file defines what can be deployed. Provider blocks may use `for_each` over a set derived from variables, so a single component definition can target multiple regions or accounts. Component blocks reference ordinary versioned modules, and outputs publish values to the deployment layer or to downstream stacks.

```hcl
# stack/network/network.tfcomponent.hcl
variable "regions" {
  type = set(string)
  default = ["eastus", "westus2"]
}

variable "environment" {
  type = string
}

variable "subscription_id" {
  type = string
}

variable "tenant_id" {
  type = string
}

required_providers {
  azurerm = {
    source  = "hashicorp/azurerm"
    version = "~> 4.0"
  }
}

provider "azurerm" "this" {
  for_each = var.regions

  config {
    features {}
    subscription_id = var.subscription_id
    tenant_id       = var.tenant_id
  }
}

component "network" {
  for_each = var.regions

  source = "git::https://example.com/platform-modules.git//network?ref=v2.4.0"

  inputs = {
    location      = each.key
    environment   = var.environment
    address_space = ["10.20.0.0/16"]
  }

  providers = {
    azurerm = provider.azurerm.this[each.key]
  }
}

output "vnet_ids" {
  type  = map(string)
  value = { for region, c in component.network : region => c.vnet_id }
}

removed {
  from   = component.legacy_bastion
  source = "git::https://example.com/platform-modules.git//bastion?ref=v1.0.0"

  providers = {
    azurerm = provider.azurerm.this["eastus"]
  }
}
```

The `removed` block lets a stack retire a component definition while still tracking its prior instances for clean plan output, mirroring the module-level `removed` lifecycle pattern. Notice that provider instances are keyed by `each.key` and passed explicitly through the component's `providers` map; there is no implicit default provider leakage across regions.

### 2.2 `.tfdeploy.hcl` — deployments, identity, and orchestration

A `.tfdeploy.hcl` file turns components into concrete deployments. It defines OIDC identity tokens for cloud authentication, deployment blocks grouped logically, auto-approval rules, and orchestration rules that control when runs proceed automatically or wait for approval.

```hcl
# stack/network/network.tfdeploy.hcl
identity_token "azure_oidc" {
  audience = ["api://AzureADTokenExchange"]
}

deployment "network_eastus" {
  inputs = {
    regions         = ["eastus"]
    environment     = "prod"
    subscription_id = "00000000-0000-0000-0000-000000000000"
    tenant_id       = "00000000-0000-0000-0000-000000000000"
  }

  deployment_group = deployment_group.network_eastus
}

deployment "network_westus2" {
  inputs = {
    regions         = ["westus2"]
    environment     = "prod"
    subscription_id = "00000000-0000-0000-0000-000000000000"
    tenant_id       = "00000000-0000-0000-0000-000000000000"
  }

  deployment_group = deployment_group.network_westus2
}

deployment_group "network_eastus" {
  auto_approve_checks = [deployment_auto_approve.prod_network]
}

deployment_group "network_westus2" {
  auto_approve_checks = [deployment_auto_approve.prod_network]
}

deployment_auto_approve "prod_network" {
  check {
    condition = context.plan.changes.total == 0
    reason    = "Auto-approve only when there are no pending changes"
  }
}
```

Deployment blocks inherit inputs from their variables while isolating state per deployment, which is the blast-radius boundary in Stacks: each deployment has its own state file and run history. In Terraform 1.14 each deployment group holds one deployment, assigned through the deployment block's `deployment_group` argument, and the group attaches auto-approval rules through `auto_approve_checks`. Auto-approval is a condition on plan context, not a blanket setting, so teams can allow no-op runs while requiring human approval for real changes.

```mermaid
flowchart TD
    Comp["network.tfcomponent.hcl (components + providers)"] --> CompNet["component.network[each.key]"]
    Comp --> CompAKS["component.aks[each.key]"]
    Deploy["network.tfdeploy.hcl (deployments + rules)"] --> DepE["deployment network_eastus"]
    Deploy --> DepW["deployment network_westus2"]
    DepE -->|"inputs + identity_token"| CompNet
    DepW -->|"inputs + identity_token"| CompNet
    CompNet -->|"output vnet_ids"| CompAKS
    CompAKS -->|"own state per deployment"| State[("HCP Terraform state + run history")]
```

*Figure 1: A component definition is reused across deployments, each deployment receives its own inputs and cloud identity, and outputs flow between components inside the stack graph.*

### 2.3 Linked stacks and the `terraform stacks` CLI

For large platforms, independent stacks can publish outputs for consumption by other stacks. A producer stack declares `publish_output` blocks in `.tfdeploy.hcl`, and a consumer stack declares `upstream_input` blocks that reference the producer's outputs. This replaces fragile `terraform_remote_state` data sources with an explicit, reviewable cross-stack contract managed by the platform.

Local and CI workflows use the `terraform stacks` command family. `terraform stacks init` initializes a stack configuration directory, `terraform stacks validate` checks syntax and component wiring without running a plan, and `terraform stacks providers lock` generates the provider lock metadata required by the platform. Validation is intentionally cheap so pull requests can reject broken stack definitions before any deployment runs.

> [!tip] Expert corner
> Treat `.tfcomponent.hcl` and `.tfdeploy.hcl` as one reviewed unit in version control. A component change that alters an output consumed by `upstream_input` in another stack is a breaking API change even though no `.tf` file was edited; add a contract check in CI that validates all stacks and diffs published outputs.

## 3. Deferred changes deep dive

Deferred changes are the defining feature that elevates Stacks above multi-root scripted pipelines. The problem they solve is structural: Terraform's plan walks the dependency graph and computes every attribute it can, but some provider configurations — most notably Kubernetes and Helm providers pointed at a cluster created in the same configuration — require values that only exist after another resource is created. In a traditional root, those resources are marked unknown or the plan fails, forcing a second root and an external pipeline trigger.

With Stacks, the platform computes a **partial plan** when it encounters a component or dependency whose inputs are not yet known. The dependent resource or component is marked `deferred`, meaning its plan is postponed. Stage 1 applies the components whose inputs are fully known, such as the AKS or EKS cluster and its networking. The platform then records newly available outputs and automatically triggers a subsequent planning pass for the deferred components, which now receive concrete cluster endpoints and credentials. This loop repeats until no deferred changes remain or a human intervenes.

Formally, if a stack graph has components $C = \{c_1, \dots, c_n\}$ and dependencies $D \subseteq C \times C$, the platform finds the maximal subset $K \subseteq C$ whose transitive inputs are all known, applies $K$, expands the knowledge set with outputs $O(K)$, and iterates until $K = C$ or the remaining set has no runnable candidates. The number of passes is bounded by the longest dependency chain $L$ in the graph, giving $O(L)$ planning passes in the worst case.

*Table 2: Planned versus deferred behavior across two passes.*

| Pass | Cluster component | Workload component | Observed plan outcome |
|---|---|---|---|
| Pass 1 | Inputs known, plan complete | Cluster endpoint unknown | Workload marked deferred, cluster applies |
| Between passes | State updated with endpoint | Outputs propagated | Platform triggers re-plan automatically |
| Pass 2 | Unchanged, no-op | Endpoint known, plan complete | Workloads plan and apply |

```mermaid
sequenceDiagram
    participant Eng as Engineer or CI
    participant Plat as HCP Terraform Stack Runtime
    participant AKS as Cluster Component
    participant K8s as Workload Component

    Eng->>Plat: Trigger stack run (plan)
    Plat->>AKS: Compute plan (inputs known)
    Plat->>K8s: Evaluate dependencies (endpoint unknown)
    K8s-->>Plat: Mark resources as deferred
    Plat->>Eng: Present partial plan for approval
    Eng->>Plat: Approve Stage 1
    Plat->>AKS: Apply cluster component
    AKS-->>Plat: Output kube_endpoint and credentials
    Plat->>K8s: Auto-trigger Pass 2 plan with endpoint
    K8s->>K8s: Plan workloads against real cluster
    Plat->>Eng: Present Stage 2 plan (or auto-approve rule)
    Eng->>Plat: Approve Stage 2
    Plat->>K8s: Apply workloads
    K8s-->>Plat: Converged, no deferred changes remain
```

*Figure 2: Deferred changes multi-pass sequence for a cluster component and its dependent workload component.*

> [!warning] Production / Exam trap
> Deferred changes do not make an unsafe dependency disappear. If a deferred component's provider configuration depends on a value produced by a component later in the same pass, the platform simply postpones it; if that output is actually never produced, the run stalls with remaining deferred changes and needs diagnosis. Also remember that deferred resources are absent from the first plan's diff totals, so reviewers must inspect deferred markers rather than trusting the headline change count.

Approvers therefore need a precise reading of what a partial plan does and does not guarantee.

> [!question]- Think first: A plan shows the Kubernetes provider resources as deferred while the AKS cluster shows full create actions. Is this a bug, and what should the approver verify before applying?
> **Solution:** It is expected behavior: the cluster endpoint is unknown, so dependent workload resources cannot be planned yet. The approver should verify the cluster component inputs, provider version pins, and auto-approval rules, and expect a second plan for workloads after Stage 1 applies rather than assuming the first plan covers the whole stack.

## 4. Governance, workflow, and honest trade-offs

Terraform 1.14 extends stacks with `tfpolicy` governance, allowing policy checks expressed in the policy language to be evaluated against stack plans and deployments. This is significant because policy-as-code historically attached to individual workspaces; stack-aware policies can reason about deployment groups, component changes, and orchestration decisions in one place. Empirical work on policy as code shows adoption is growing but maintenance discipline is uneven, so policies should be few, versioned, and tested against representative plans [8].

The day-to-day workflow begins with authoring components and deployments, validating locally with `terraform stacks validate`, locking providers with `terraform stacks providers lock`, and opening a pull request that triggers a stack plan in HCP Terraform. Approval rules decide whether Stage 1 applies automatically. For teams running Terraform 1.10–1.13, some stack features and policy hooks vary by version, so pin the platform's Terraform version and verify the feature matrix before relying on them.

*Table 3: Decision matrix — when to choose each orchestration approach.*

| Scenario | Recommended approach | Reason |
|---|---|---|
| Small estate, few roots, OpenTofu | Plain layered roots | Lowest complexity, full portability |
| HCL-centric team, many units, OpenTofu | Terragrunt | Generated backend/provider, DAG, OpenTofu support [11] |
| YAML-centric platform, heavy config variation | Atmos | Immutable components, catalog deep merge [12] |
| Multi-region, deferred cluster-to-workload flow, already on HCP Terraform | Terraform Stacks | Native fan-out, deferred changes, stack policies |
| Strict no-platform-lock-in mandate | Layered roots or Terragrunt/Atmos | Stacks require HCP Terraform or Enterprise |

**Bad:** A root creates an AKS cluster and, in the same configuration, configures the Kubernetes provider with an endpoint referenced from `azurerm_kubernetes_cluster.this`. The plan either fails or plans resources against an unknown endpoint, so someone splits it into two repositories and a shell script that applies them in sequence without approval between stages.

**Good:** A stack defines the cluster and workload as separate components, wires the cluster output to the workload component, and lets deferred changes schedule Stage 1 apply followed by an automatic Stage 2 plan gated by an explicit approval rule.

In the component configuration, a workload component consumes the cluster endpoint directly with `component.aks.kube_endpoint`, which the stack runtime defers until the first pass publishes it; the deployment file supplies only per-deployment variables and approval rules.

```hcl
# stack/cluster.tfcomponent.hcl
variable "location" {
  type = string
}

variable "subnet_id" {
  type = string
}

required_providers {
  azurerm = {
    source  = "hashicorp/azurerm"
    version = "~> 4.0"
  }
}

provider "azurerm" "this" {
  config {
    features {}
  }
}

component "aks" {
  source = "git::https://example.com/platform-modules.git//aks?ref=v2.4.0"

  inputs = {
    location   = var.location
    subnet_id  = var.subnet_id
    node_count = 3
  }

  providers = {
    azurerm = provider.azurerm.this
  }
}

output "cluster_endpoint" {
  value = component.aks.kube_endpoint
}
```

```hcl
# stack/app.tfdeploy.hcl
deployment "app" {
  inputs = {
    location  = "eastus"
    subnet_id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-network/providers/Microsoft.Network/virtualNetworks/vnet-app/subnets/aks"
  }

  deployment_group = deployment_group.app_group
}

deployment_group "app_group" {
  auto_approve_checks = [deployment_auto_approve.no_changes]
}

deployment_auto_approve "no_changes" {
  check {
    condition = context.plan.changes.total == 0
    reason    = "No-op plans only; real changes require approval"
  }
}
```

The trade-off must be explicit: Stacks offer the cleanest native model for multi-component, multi-region orchestration and deferred dependency resolution, but they depend on the HashiCorp platform, on Terraform 1.13–1.14+ features, and on HCP Terraform's run model. Teams on OpenTofu 1.7–1.11 or on self-managed Terraform without HCP Terraform cannot use them and should choose Terragrunt, Atmos, or disciplined layered roots instead.

> [!important]
> Choose Stacks when the platform requirement is already satisfied and orchestration complexity is the bottleneck; choose layered roots or an external orchestrator when portability, OpenTofu compatibility, or minimal operational surface matters more than native deferred execution.

Cross-component contracts deserve the same scrutiny as public module interfaces, as one final scenario illustrates.

> [!question]- Think first: Your stack's Stage 1 applies a cluster, but Stage 2 remains deferred on the next run because an output name changed in the module. What class of failure is this?
> **Solution:** A broken cross-component contract. The workload deployment references an output that no longer exists or is not published by the cluster component, so deferred resources have no concrete input to consume. Fix the output contract, validate in CI, and inspect stack plan deferred markers before approval.

## Key takeaways

- Terraform Stacks replace multi-root glue and cross-workspace state reads with declarative `.tfcomponent.hcl` components and `.tfdeploy.hcl` deployments.
- Provider blocks inside `.tfcomponent.hcl` can fan out with `for_each`, while deployment blocks isolate state per environment and region.
- Deferred changes compute partial plans, mark unknown-dependent components as deferred, apply known stages, and automatically re-plan until convergence.
- `removed` blocks (with `providers`), `deployment_group` (attached via `deployment_group` plus `auto_approve_checks`), `deployment_auto_approve`, `publish_output`, and `upstream_input` provide lifecycle and cross-stack contracts.
- `tfpolicy` governance in Terraform 1.14+ evaluates policies at stack level, complementing workspace-level checks.
- The `terraform stacks` CLI family supports `init`, `validate`, and `providers lock`; validation belongs in pull-request CI.
- Stacks require HCP Terraform or Terraform Enterprise and Terraform 1.13+, so they are unavailable to OpenTofu estates.
- Empirical IaC research links dependency staleness and structural complexity to maintainability risk, so version pinning and contract validation remain essential regardless of orchestration model [7][9].

## Chapter exam

### Question 1

Explain why a stack can plan an AKS cluster and a Kubernetes workload deployment in one configuration while a single traditional root cannot reliably do so.

> [!success]- Show solution
> **Answer:** The stack marks workload resources as deferred in the first partial plan because the cluster endpoint is unknown, applies the cluster, then automatically re-plans workloads with concrete endpoint values. A traditional root attempts to configure the Kubernetes provider from an unknown attribute during the same plan and cannot complete provider setup reliably.
>
> **Why:** Deferred changes convert a single impossible plan into an ordered series of valid plans governed by the stack runtime, removing external script sequencing.

### Question 2

A teammate proposes replacing Terragrunt units with `.tfcomponent.hcl` stacks while the company standardizes on OpenTofu 1.10. What is the critical objection?

> [!success]- Show solution
> **Answer:** Terraform Stacks are an HCP Terraform / Terraform Enterprise feature implemented in HashiCorp Terraform 1.13+, not in OpenTofu. The proposal would break the OpenTofu standard and lock the estate to HashiCorp's platform.
>
> **Why:** Orchestration feature ownership and IaC engine compatibility are separate decisions; verify engine support before designing around a stack syntax.

### Question 3

Describe what happens between Stage 1 apply and Stage 2 plan in a deferred changes workflow, and what triggers the transition.

> [!success]- Show solution
> **Answer:** After Stage 1 applies, the cluster component publishes outputs such as endpoint and credentials; the platform detects that previously unknown inputs are now concrete and automatically triggers a re-plan for deferred components.
>
> **Why:** The runtime tracks deferred markers and dependency edges. No external pipeline is needed to trigger the second stage, but approval rules may still require a human gate.

### Question 4

An approver sees zero planned changes in a stack run and approves immediately, unaware that several resources were marked deferred. What review practice prevents this?

> [!success]- Show solution
> **Answer:** Reviewers must inspect deferred markers and per-component plan details rather than the headline change count, and verify that auto-approval only covers no-op plans. The deferred resources will be planned in a later pass with their own approval or auto-approval evaluation.
>
> **Why:** Deferred resources are excluded from the first plan's change totals, so headline metrics understate the real work still pending.

### Question 5

Your organization already runs HCP Terraform with 40 workspaces, uses `terraform_remote_state` between networking and application workspaces, and wants one graph with less pipeline glue. Which Stacks features map to the current pain points?

> [!success]- Show solution
> **Answer:** Components modeled with `.tfcomponent.hcl` replace workspace duplication, deployment blocks provide region/environment fan-out, stack-internal component references replace intra-stack `terraform_remote_state`, and `publish_output`/`upstream_input` replace cross-stack remote state reads. Deferred changes also remove manual two-stage triggering.
>
> **Why:** Mapping each existing pain point to a specific stack primitive clarifies migration scope and avoids adopting Stacks merely for novelty.

### Question 6

A stack plan fails validation in CI after a module refactor renames an output consumed by another stack. Which command would catch it cheaply, and what contract practice prevents recurrence?

> [!success]- Show solution
> **Answer:** `terraform stacks validate` catches broken stack wiring before runs, and contract tests plus versioned `publish_output`/`upstream_input` declarations prevent silent output renames. The upstream module version should be bumped with a documented breaking change.
>
> **Why:** Cross-stack outputs are an API. Treating them as versioned contracts and validating every stack in CI converts a late runtime failure into a pull-request failure.

### Question 7

Give two concrete reasons why a 15-root OpenTofu estate should stay on layered roots or Terragrunt instead of migrating to Terraform Stacks.

> [!success]- Show solution
> **Answer:** First, Terraform Stacks are unavailable in OpenTofu, so adopting them requires replacing the entire engine and buying into HCP Terraform or Terraform Enterprise. Second, at 15 roots the duplication and sequencing pain may not justify a new execution model, lock-in, and re-onboarding cost.
>
> **Why:** Architecture decisions should weigh platform cost and portability against measured orchestration pain; adopting a strong feature that violates ecosystem constraints creates a larger problem than the one it solves.

## References

1. HashiCorp. *Terraform Stacks Documentation.* https://developer.hashicorp.com/terraform/language/stacks
2. HashiCorp. *Terraform Documentation.* https://developer.hashicorp.com/terraform/docs
3. R. Glenn (2026). *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform.* O'Reilly Media.
4. R. Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications.
5. D. L. Parnas (1972). *On the Criteria to Be Used in Decomposing Systems into Modules.* Communications of the ACM 15(12), 1053–1058. DOI: https://doi.org/10.1145/361598.361623
6. D. Sokolowski, P. Weisenburger, and G. Salvaneschi (2023). *Decentralizing Infrastructure as Code.* IEEE Software. DOI: https://doi.org/10.1109/MS.2022.3192968
7. S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2022). *Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics.* IEEE Transactions on Software Engineering. DOI: https://doi.org/10.1109/TSE.2021.3051492
8. R. Opdebeeck et al. (2026). *An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance.* ACM. DOI: https://doi.org/10.1145/3793302.3793355
9. M. Begoug, A. Ouni, and M. Chouchen (2025). *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM MSR 2025. DOI: https://doi.org/10.1109/MSR66628.2025.00100
10. OpenTofu. *OpenTofu Documentation.* https://opentofu.org/docs/
11. Gruntwork. *Terragrunt Documentation.* https://terragrunt.gruntwork.io/docs/
12. Atmos. *Atmos Documentation.* https://atmos.tools/

**Next chapter:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns|Azure networking and security patterns]] begins Theme 5 by applying everything learned about modules, stacks, and state boundaries to the hardest shared component in Azure — virtual networks, subnets, private endpoints, and DNS.
