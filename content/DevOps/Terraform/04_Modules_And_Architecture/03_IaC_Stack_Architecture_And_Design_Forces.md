---
tags: [terraform, azure, iac, devops, learning, architecture, stacks, design-forces, cohesion, coupling]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Kief Morris, Infrastructure as Code, Ch. 5 (design principles and forces), Ch. 6-7 (components and stack patterns), Ch. 8 (configuring stack instances), Ch. 9 (integrating stacks), Ch. 12 (environments)"
  - "Robert Glenn, Terraform at Scale, Ch. 6 (optimizing state) and Ch. 8 (evolving projects and signals for change)"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 3 and Ch. 8 (state isolation and production-grade modules)"
  - "Mark Tinderholt, Mastering Terraform, Ch. 17 (managing production environments)"
  - "Dalla Palma et al. (2021), Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics, IEEE TSE — DOI: https://doi.org/10.1109/TSE.2021.3051492"
  - "Guerriero et al. (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, IEEE ICSME 2019 — DOI: https://doi.org/10.1109/ICSME.2019.00092"
  - "Beetz and Harrer (2021), GitOps: The Evolution of DevOps?, IEEE Software — DOI: https://doi.org/10.1109/MS.2021.3119106"
  - "Rahman, Mahdavi-Hezaveh, and Williams (2019), A Systematic Mapping Study of Infrastructure as Code Research, Information and Software Technology — https://arxiv.org/abs/1807.04872"
---

# 16. IaC stack architecture and design forces

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 4 — Modules and Architecture|Modules and architecture]] · Prev: [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region|Multi-provider, multi-subscription, and multi-region]] · Next: [[DevOps/Terraform/04_Modules_And_Architecture/04_Terragrunt_Atmos_And_DRY_Multi_Root_Orchestration|04 — Terragrunt, Atmos, and DRY multi-root orchestration]]

> [!abstract] Abstract
> A Terraform stack boundary is an architectural decision about what changes together, fails together, and is owned by whom, and mis-sized boundaries degrade delivery metrics as surely as defective resource code. This note systematizes Morris's design forces, dependency-injection contracts, stack sizing patterns, and Glenn's split-or-merge signals into a decision framework for Terraform root modules and their Azure bulkheads [1]. Empirical IaC research and industrial surveys confirm that complexity, coupling, and cross-team coordination are among the strongest predictors of maintainability problems and operational friction [1][2]. The thesis is that boundaries should be derived from change cohesion, explicit interfaces, and measured signals — never from folder aesthetics or resource counts alone.

**In one sentence:** A stack boundary is a decision about what changes together, fails together, and is owned by whom, so you size each Terraform root by its design forces rather than by how much code you managed to write in one folder.

**If you remember only one thing:** when unrelated workloads share one state, every change deploys everything, tests everything, and risks everything — split along cohesion of change and ownership until each state is small enough to plan, review, and roll back with confidence.

Figure 1 diagrams the anatomy of a stack boundary.

```mermaid
flowchart TD
    Forces["Design forces (source, delivery, runtime, cross-stage)"]
    Cohesion["Cohesion: elements that change together"]
    Coupling["Coupling: interfaces that isolate change"]
    Boundary["Stack boundary: one root, one state, one pipeline"]
    Contract["Explicit contracts: outputs, variables, registries"]
    Bulkhead["Azure bulkheads: resource group (lifecycle) and subscription (trust)"]
    Forces --> Cohesion
    Forces --> Coupling
    Cohesion --> Boundary
    Coupling --> Contract
    Boundary --> Bulkhead
    Contract --> Boundary
```

*Figure 1: Stack boundary anatomy. Design forces push simultaneously on change cohesion and inter-component coupling; the resulting stack boundary is materialized as a root module, a state boundary, an explicit contract surface, and Azure resource-group or subscription bulkheads.*

> [!info] New to stacks?
> Morris uses stack for any separately deployable unit of infrastructure code plus its running instances. In Terraform terms, picture one root module, one backend key, one state file, and one deployment pipeline. That bundle is your stack, whatever folder name you give it.

## 1. Cohesion, coupling, and CUPID

Start with two diagnostic questions before you draw any boxes. Morris argues that grouping decisions live or die on cohesion inside a component and coupling between components.

**Cohesion** asks whether the elements inside one component belong together. The practical test is historical: which elements most often change in the same commit or the same incident fix? Elements that rarely change with the rest belong elsewhere, because keeping them together forces you to modify and deploy everything to change one thing.

**Coupling** asks how much a change in one component forces a change in another. Tightly coupled components change together by necessity, so a networking tweak routinely requires a workload change. Loosely coupled components communicate through a declared interface, so most changes stay local.

Commit history turns cohesion into a measurable quantity. For two configuration elements $a$ and $b$, define the co-change similarity:

$$J(a,b) = \frac{|H(a) \cap H(b)|}{|H(a) \cup H(b)|}$$

where $H(a)$ is the set of version-control commits that modified element $a$, $H(b)$ is the commit set for $b$, and $J(a,b) \in [0,1]$ is the Jaccard similarity of the two histories. Pairs with high $J$ belong inside one stack; pairs near zero with heavy traffic are coupling candidates that need an explicit interface.

Splitting a low-cohesion monolith creates coupling risk, and that is not an argument against splitting. It is an argument for explicit interfaces, which are the subject of Section 3. Separation without contracts just moves the pain from the plan to the integration meeting. Guerriero et al. [2] report from industry practice that testability and maintainability are the dominant support challenges in IaC estates, which is why interface quality and change cohesion deserve explicit analysis rather than intuition.

Morris also imports Daniel Terhorst-North's **CUPID** properties as assessment lenses rather than rules. Use them when you review a proposed boundary.

*Table 1: CUPID properties as boundary assessment questions.*

| CUPID property | Question you ask of a stack or module |
|---|---|
| Composable | Can you test and deliver this piece in isolation with a small surface area? |
| Unix philosophy | Does it do one thing well through a consistent, simple usage model? |
| Predictable | Can you see what it will provision, is doing, and has done? |
| Idiomatic | Does its use feel natural to someone who knows Azure resources? |
| Domain-based | Does its structure mirror the capability it provides, not an implementation accident? |

**Bad:** You change inbound networking for one service, plan the entire estate root, wait twenty minutes, and reread a thousand-line diff to find the one destroy hidden inside it.

**Good:** You plan only that service's stack, read a short diff end to end, and apply a change whose blast radius you already understood before you pressed enter.

> [!question]- Think first: A storage account and a private endpoint changed together in nine of the last ten commits, while the hub firewall changes quarterly. Which two design diagnostics do those commit patterns expose?
> **Solution:** High cohesion inside the storage account plus private endpoint component — they change together, so they belong in one stack. Low coupling toward the hub firewall — it rarely changes with them, so a stack boundary between them keeps routine changes local instead of forcing a full estate plan.

## 2. Design forces

Morris names the constraints that should guide every boundary decision as **design forces**. No single force wins. A good split optimizes one force without bankrupting another, and a bad merge pretends the losing forces will not collect payment later.

### Forces for source code

Source-code forces shape repositories and working sets. **Ownership** aligns code permissions with the people expected to edit it, because repository permissions are set at a coarse level and folder-level exceptions stay opaque. **Working sets** describe the related files a person touches in one change, so code people change together should be reachable together. **Delivery scope** keeps the code for one component together so a push builds and tests that component without hunting across intermixed projects.

### Forces for packaging and delivery

Delivery forces govern how safely code becomes running infrastructure. **Downtime management** asks which workloads a change can interrupt and who must agree to a window, a negotiation that grows painful with every extra workload sharing the stack. **Workload alignment** warns that a shared runtime instance couples delivery: a database shared by five applications cannot upgrade until all five are ready, while separate instances upgrade as each application becomes ready. **Compliance** requires controls and approvals before certain changes, so regulated components often need their own delivery path and audit trail.

### Forces for runtime

Runtime forces decide what must scale, survive, or stay legally separate once deployed. **Scaling** limits replication to parts that actually need copies, because replicating a quiet database alongside a hot menu-browsing service wastes money and time. **Geography** places replicas near users while sometimes keeping shared parts central, which again argues for separately deployable pieces. **Resilience** separates data-bearing components that need restore-from-backup recovery from compute that rebuilds cleanly from code.

**Data regulation and partitioning** isolate credit-card or personal data, and sometimes isolate one customer's data for contractual reasons, even when the code shape is identical. **Component lifecycles** capture different change rates and rebuild costs: patch compute freely, but never trigger a database restore as a side effect. **Hosting cost** avoids replicating expensive parts you do not need in every region or environment, and runtime decisions feed back into earlier stages when, for example, separate instances convince you to refactor delivery itself.

### Cross-stage forces

Cross-stage forces apply at every step of the lifecycle. **Cognitive size** is the ability to hold a component in your head: larger components take longer to test and debug, widen blast radius, and coordinate nonlinearly as resources multiply. James Lewis's microservice heuristic applies here verbatim — the right size is no bigger than what you can fit into your head.

**Change scope** counts how many components a typical change must modify, test, and coordinate, which you learn best from commit history rather than from architecture diagrams. **Organizational structure** invokes Conway's law: components multiple teams must edit will fracture along team boundaries anyway, so you either align boundaries deliberately or use the inverse Conway maneuver and align teams to the architecture you want. **Ownership cost** rises with variation, because every distinct component type multiplies patching, testing, and support effort.

**Security** cuts across all stages in a way beginners miss. Separating code folders does not force an attacker through network layers, because the real attack vector is permission to call the Azure API. Morris's answer is separate Azure accounts — in Azure terms, separate subscriptions with separate identities — so compromising a workload subscription does not hand over monitoring, state storage, or connectivity.

> [!warning] Production trap
> Do not draw a stack boundary and declare it secure. A folder boundary is a change-management boundary. A subscription boundary with a distinct identity is a security boundary. Confusing the two leaves your monitoring and state storage reachable from the very workload identity an attacker just stole.

Figure 2 shows the four design-force families converging on one boundary decision.

```mermaid
flowchart TD
    A["Source forces<br/>Ownership, working sets, delivery scope"] --> E["Stack boundary decision"]
    B["Delivery forces<br/>Downtime, workload alignment, compliance"] --> E
    C["Runtime forces<br/>Scaling, geography, resilience, data, lifecycle, cost"] --> E
    D["Cross-stage forces<br/>Cognitive size, change scope, org structure, security"] --> E
    E --> F["One root, one state, one pipeline per stack"]
```

*Figure 2: The four design-force families converging on one stack boundary decision. Every family constrains the same boundary, so optimizing a single force in isolation transfers cost to the others.*

## 3. Providers, consumers, and dependency injection

Every dependency between stacks should be an explicit contract declared by the provider and consumed deliberately. Morris tells the cautionary tale of a monitoring team that quietly reused the Kubernetes team's subnets and broke when the owning team restructured them, proving that implicit discovery fails exactly when you can least afford it. Outputs, naming conventions, and tagging rules are contracts. Honor them or renegotiate them; never guess them.

Never build a circular dependency. A provider must never consume from its own direct or indirect consumers, because the graph then has no valid deployment order and every change becomes a negotiation. Diagram producer-to-consumer arrows quarterly and hunt for cycles before Terraform finds them for you at apply time.

Compose at the component level, not at the raw-resource level. A consumer should depend on a provider component's interface — subnet IDs, a cluster endpoint, a DNS zone name — rather than on that component's internal resource graph. The interface can then be swapped per context, with a heavy production network in one deployment and a lightweight test fixture in another.

That swap is **dependency injection** in Morris Chapter 9's sense. The consumer declares the parameters it needs, and something outside the consumer — a wrapper root, a pipeline, or a composition — supplies real values in production and fakes in tests. Your stack code stops knowing where its dependencies come from, so testing one stack no longer requires deploying its neighbors.

```hcl
# Consumer stack: declares what it needs, never how to find it
variable "subnet_ids" {
  description = "Subnet IDs supplied by the networking stack or a test fixture."
  type        = list(string)
}

resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-app-${var.environment_name}"
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = "aks-app-${var.environment_name}"
  node_resource_group = "rg-aks-nodes-${var.environment_name}"

  default_node_pool {
    name           = "systempool"
    node_count     = 2
    vm_size        = "Standard_D2s_v5"
    zones          = ["1", "2", "3"]
    vnet_subnet_id = var.subnet_ids[0]
  }

  identity {
    type = "SystemAssigned"
  }
}
```

**Bad:** The compute stack hardcodes subnet names `cluster_subnet_0` through `cluster_subnet_2` and silently depends on the networking team's naming, so a rename breaks production with no plan warning in either stack.

**Good:** The networking stack publishes `subnet_ids` as an output, a wrapper root or pipeline injects them as `var.subnet_ids`, tests inject fixture IDs, and the contract is visible in code review.

> [!question]- Think first: A compute stack consumes `subnet_ids` from the networking stack's outputs, and the networking stack now reads a cluster ID from the compute stack to configure peering. Which rule does this violate, and how do you break the cycle?
> **Solution:** It creates a circular dependency, because a provider must never consume from its own consumer or the graph has no deployment order. Move the peering into a separate consumer stack that reads both outputs, or inject test fixtures through a wrapper root instead of making the provider depend on its consumer.

## 4. The stack sizing catalog

Morris Chapter 7 catalogs sizing patterns by motivation, applicability, consequences, and implementation. Translate every row into Azure with two nouns: a **resource group** is your per-environment, per-component bulkhead for lifecycle and RBAC, and a **subscription** is your trust, billing, and policy bulkhead. One state per stack instance then maps naturally to one backend key per resource-group set.

Figure 3 contrasts healthy stack sizing patterns with their decay paths.

```mermaid
flowchart LR
    A["Full System Stack"] --> B["Monolithic Stack (anti-pattern)"]
    B --> C["Application Group Stack"]
    C --> D["Single Service Stack"]
    D --> E["Micro Stacks"]
    D --> F["Shared Stack"]
    G["Reusable Stack (one codebase, many instances)"] --> D
    H["Snowflakes as Code (anti-pattern)"] -.->|drift| B
```

*Figure 3: Stack sizing patterns and their decay paths. Healthy patterns decompose toward single-service and micro stacks, while monolithic accretion and copied snowflake projects form the two named anti-pattern attractors.*

*Table 2: Stack sizing patterns, applicability, and watch-outs.*

| Pattern | Shape | Use when | Cost and watch-out |
|---|---|---|---|
| Full System Stack | All infrastructure for one system in a single stack | Simple estates and single applications that deploy fast and change together | No integration overhead, but deploy speed and cohesion decay quickly as it grows |
| Monolithic Stack (anti-pattern) | Unmanageably large, low-cohesion stack serving many workloads | Nobody chooses it; it grows because adding to the existing project feels easier | High coupling, slow applies, batched risky changes, poor delivery metrics |
| Application Group Stack | One stack per group of related apps or one owning team | Team-aligned ownership and cohesive shared infrastructure inside the group | Ownership moves force splits, and the group stack can itself grow monolithic |
| Single Service Stack | One stack per deployable service, containing only its dedicated infrastructure | Microservices and autonomous teams that need independent delivery | Duplication risk, mitigated with libraries or reusable stack instances |
| Micro Stacks | One service split across stacks by concern such as compute, storage, and networking | Concerns change at different rates or carry different risks | More orchestration, testing, and integration complexity per service |
| Shared Stack | Subset used by multiple workloads, such as networking, a cluster, or monitoring | Connectivity and platform services consumed by many teams | Ownership must be singular and limits explicit, or contention returns |
| Reusable Stack | One stack project deployed as many parameterized instances | Repeated shapes across environments, regions, or services | Parameter discipline becomes the product; instances must not fork |
| Snowflakes as Code (anti-pattern) | A copied code project per instance, edited divergently | Accidental, usually by copying a folder per environment | Fixes land in some copies only, and copies drift apart permanently |
| Multi-Environment Stack (anti-pattern) | All environments in one deployed stack instance | Tempting for beginners who want one project for everything | A test change can break production, because the blast radius is everything |

Read the Full System row charitably. Morris endorses it for simple estates where deployment is fast and resources change together. The pattern fails by accretion, not by intent, which is why its neighbor row exists.

> [!question]- Think first: Which stack sizing pattern does Morris endorse for simple, fast-deploying estates, and which neighboring rows are named anti-patterns?
> **Solution:** The Full System Stack is acceptable when one system deploys fast and all its resources change together. Its failure modes are the Monolithic Stack and Snowflakes as Code anti-patterns, with the Multi-Environment Stack also flagged as an anti-pattern that puts every environment in one blast radius.

### Diagnosing a monolithic stack

Morris's sidebar diagnostic deserves verbatim attention, because symptoms arrive before anyone admits the boundary is wrong. Ask whether pieces are hard to understand as a whole, whether onboarding takes too long, and whether debugging routinely sprawls across unrelated resources.

Watch for fixes that frequently cause new problems, for a growing share of effort spent merely managing complexity, and above all for the leading indicator: multiple people or teams working the same stack simultaneously. Simultaneous editing forces coordination load, review queues, and lock contention onto every change, and no naming convention fixes that.

Morris sharpens the definition in a way that surprises beginners. A stack is not a monolith because it includes everything. It is a monolith because it contains too many resources. Size belongs to the state and its deployment surface, not to the folder tree.

The delivery consequences compound. Longer deploys slow the test-fix-test cycle, so teams batch changes to amortize the wait, and batching raises failure rates while lowering deployment frequency. Lead time, frequency, change-fail percentage, and time to recover all degrade together, which Glenn readers will recognize as the measurable shadow of the same disease in Section 7.

**Bad:** One root named `infrastructure` holds the hub network, three applications, and two databases for dev and prod, so a Friday hotfix waits behind a Monday network change.

**Good:** A shared connectivity stack owns the hub, one single-service stack per application owns its dedicated resources, and a micro stack owns the database lifecycle, each with its own state, identity, and pipeline.

### Mapping patterns to Azure bulkheads

Place a Shared Stack in the connectivity subscription, one resource group per environment inside it. Place Single Service Stacks in workload subscriptions, one resource group per service and environment. Split a Micro Stack when the data lifecycle must outlive compute churn, giving the database its own resource group and state so compute replacement never threatens data.

Treat subscription choice as the security force made physical. Production data with strict regulation belongs in its own subscription boundary, not merely its own folder, because Azure Policy, role-based access control (RBAC), and billing all attach most cleanly at subscription scope. Resource groups remain the finer bulkhead for environment times component, which mirrors Brikman's separate-root-per-environment-and-component layout almost mechanically.

> [!tip] Expert corner
> Review commit history before you redraw boundaries. Morris and Glenn converge here: the elements that changed together in the last quarter are telling you where cohesion actually lives, whatever the architecture diagram claims.

## 5. Configuring stack instances without snowflakes

A Reusable Stack stands or falls on how instances differ. Morris Chapter 8 insists that parameters create unique identity per instance — names, tags, and IDs that never collide — and that parameters stay few, obvious, and typed, because every parameter is interface surface your consumers must learn.

*Table 3: Instance configuration patterns, Terraform mechanisms, and trade-offs.*

| Pattern | Terraform and Azure mechanism | Trade-off |
|---|---|---|
| Configuration in Code | Instance values hardcoded behind conditionals in stack code | Simplest for one instance; couples code to environments and hides facts in logic |
| Manual Stack Parameters | A human types values at deploy time in the console or CLI | Flexible but unrepeatable, error-prone, and weakly audited |
| Stack Environment Variables | `TF_VAR_...` values read at execution | Simple and pipeline-friendly; visibility depends on your pipeline |
| Scripted Parameters | A script computes or hardcodes values, then runs Terraform | Powerful; the script becomes hidden logic you must test |
| Stack Configuration Files | Versioned per-instance `.tfvars` files beside shared code | Reviewable and repeatable; manage file sprawl and keep secrets out |
| Deployment Wrapper Stack | A thin root that calls the reusable module with instance values | Clean separation; one more indirection to explain |
| Pipeline Stack Parameters | CI computes and passes values per stage | Consistent and audited; local parity needs deliberate work |
| Stack Parameter Registry | A central service holds parameters per instance | Scales to many teams; you must operate and govern the registry |

Notice the wrapper stack at the center of the table, because it is the Terraform-native shape. A thin root per instance calls a versioned reusable module, passing a typed variable file. Code stays single, instances stay distinct, and review shows exactly which values differ.

```hcl
# Wrapper root for one instance: live/prod/app/main.tf in plain Terraform
module "app" {
  source = "../../../modules/single-service"

  providers = {
    azurerm = azurerm
  }

  application_name = "tfapp"
  environment_name = "prod"
  location         = "West Europe"
  instance_count   = 3
}
```

Morris classifies Configuration in Code as an anti-pattern when instance knowledge leaks into shared logic, because every configuration change then demands stack-code testing. Prefer selection by explicit parameter — a size of `S`, `M`, or `L` — over branching on environment names scattered through resources.

Secrets deserve their own sentence in every configuration review. Generate secrets with a tool rather than inventing them in files, store them in Azure Key Vault or encrypted files with Azure-side keys, and prefer runtime injection through managed identity so the secret never transits stack configuration at all. Brikman's caveat still applies: any secret Terraform must write into a resource lands in state in plain text, so protect the backend as fiercely as the vault.

> [!question]- Think first: A thin wrapper root calls one versioned reusable stack module and passes a per-instance `.tfvars` file. Which Morris Chapter 8 pattern is the wrapper, and what must never live inside that variable file?
> **Solution:** It is the Deployment Wrapper Stack paired with Stack Configuration Files, keeping code single while each instance stays distinct. Secrets must not live in the `.tfvars` files: generate them, store them in Key Vault, and inject them at runtime through managed identity, because anything Terraform writes into a resource also lands in state in plain text.

### Parameter registries

A **Stack Parameter Registry** centralizes per-instance values in one governed location. Morris describes tool-integrated registries, packaged configuration artifacts, IaaS registry services, and registries you build yourself, with a design choice between a single registry and multiple registries by ownership. In Azure terms, your candidates are versioned `.tfvars` in Git, HashiCorp Cloud Platform (HCP) Terraform variable sets, Azure App Configuration, or Key Vault for the secret slice.

Adopt a registry when instance count and team count make file sprawl the bottleneck. Stay with versioned files when instances are few and reviewability matters more than lookup convenience. Either way, naming conventions for registry keys are contracts, so govern them like outputs.

> [!warning] Exam trap
> Copying a stack folder per environment is Snowflakes as Code, not configuration. If each copy needs its own fix, you have variation without a parameter model, and drift is a matter of time. The exam-safe answer is always one reusable project plus per-instance configuration.

## 6. Discovering resources across stacks

Stacks cannot be islands, so Morris Chapter 9 catalogs three discovery patterns for finding a provider's resources from a consumer. The choice trades coupling, tool lock-in, and auditability, and it deserves the same deliberation as the boundary itself.

*Table 4: Cross-stack discovery patterns and their trade-offs.*

| Pattern | Mechanism | Strength | Weakness |
|---|---|---|---|
| Resource Matching | Query Azure by name, tag, or label convention with data sources | No cross-stack tooling coupling; works across tools and teams | Brittle: renames and retags break consumers implicitly |
| Stack State Lookup | Read the provider stack's outputs through `terraform_remote_state` | Explicit contract through outputs; Terraform-native | Temporal coupling on apply order; state readers see every output |
| Integration Registry Lookup | Provider publishes IDs to a shared registry; consumer looks them up | Decoupled, discoverable, and auditable across tools | The registry becomes a critical service to keep truthful |

**Resource Matching** in Terraform means data sources filtered by the naming and tagging convention the provider team explicitly supports, such as subnets tagged for a cluster tier. The moment a consumer matches, that pattern becomes a contract: if the provider renames subnets, the consumer breaks without any code change on either side being reviewed together.

**Stack State Lookup** means `terraform_remote_state` reading another root's outputs. It is explicit and searchable, and Brikman teaches it as the standard cross-component wire. Its costs are ordering coupling — the producer must apply first — and exposure, because remote-state readers can see every published output, including sensitive ones they do not need.

```hcl
data "terraform_remote_state" "network" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-platform-state-euwe"
    storage_account_name = "sttfstateprodeuwe"
    container_name       = "tfstate"
    key                  = "network-prod.tfstate"
  }
}

module "app" {
  source = "../../../modules/single-service"

  providers = {
    azurerm = azurerm
  }

  subnet_ids = data.terraform_remote_state.network.outputs.subnet_ids
}
```

**Integration Registry Lookup** publishes identifiers to a shared key-value registry — in Azure estates, often Azure App Configuration, a database, or your platform's service catalog — and consumers read only what the provider deliberately published. The provider team can then reimplement internals freely behind stable registry keys, while the registry itself becomes a service you must back up, lock, and monitor.

Morris describes implementation escalators you should climb deliberately. Discovery can start in consumer stack code, which is easiest and most coupled, and then move to dependency injection, where a wrapper supplies values and tests supply fakes.

From there, discovery can move into a deployment script for flexibility at the cost of declarative clarity, or terminate in a **composition** — a top-level wiring definition that assembles stacks like components, which is the declarative endpoint Terragrunt and Terraform Stacks both chase.

Beetz and Harrer [3] formalize GitOps as declarative desired state stored in a versioned source of truth with automated reconciliation. The discovery patterns above are the plumbing that makes such reconciliation tractable: when every cross-stack dependency is a published contract in version control, a reconciler can converge the estate without hidden imperative glue.

> [!tip] Expert corner
> Prefer data-source lookups, then input variables injected by a wrapper, then remote state, in that order where you can. Each step rightward trades a little explicitness for a little convenience, and the estate eventually pays for the convenience during an incident.

## 7. Glenn's signals to split or merge

Robert Glenn's *Terraform at Scale* Chapters 6 and 8 give you the operating dashboard Morris's theory needs. Track these signals per root module from the day you create it, review them quarterly, and escalate the trend — not a single bad week — to whoever owns the redesign decision.

### Measurable signals

Measurable signals are easy to track and should be tracked before they hurt. **Lines of code** across `.tf` and `.tfvars` files mean little alone but reveal sprawl when paired with resource count. **Number of resources** in state exposes growth and hints at emergent domains hiding inside one root. **Number of child modules at the root**, combined with activity skew, exposes incongruent lifecycles: one hot child and several inert ones rarely belong in one deployment unit.

**Frequency of lock delays** and their **aggregate duration** measure contention directly, because every apply locks the state and every waiter pays. Lock contention follows the queueing relationship:

$$W_q = \frac{\rho\,\mu^{-1}}{1 - \rho}, \qquad \rho = \frac{\lambda}{\mu}$$

where $W_q$ is the mean time a change waits for the state lock, $\lambda$ is the arrival rate of change requests, $\mu$ is the service rate at which applies release the lock, and $\rho < 1$ is the lock utilization. As $\rho$ approaches one, wait time grows nonlinearly, which explains why one extra team on a busy stack degrades delivery disproportionately.

Glenn gives no megabyte or resource-count threshold, deliberately: size a state by plan duration, lock delay, and blast radius, never by file size. **Number of distinct operating teams** is his brightest red line. More than one team operating a project forces a decision — split the project, consolidate responsibility, or merge the teams — and drifting without deciding is the worst option.

### Evident signals

Evident signals need no instrumentation, because organizational and platform shifts announce themselves directly:

- A **merger or acquisition** forces reconciliation of two root-module estates.
- A **cloud transition** or **extension to another cloud provider** forces evaluation of which components transfer and which require redesign.
- **Adopting a new infrastructure or data platform**, such as AKS or a streaming platform, usually deserves its own project atop the base.
- **Disproportionate expansion** of one branch signals an emergent domain that has outgrown its parent.

### Subjective and indirect signals

Subjective signals require judgment, and Glenn lists them without embarrassment. The **dependency graph** shape reveals layers and domains no folder tree shows. **Non-normalized development activity** — a few hot resources receiving most changes while a cold tail sits inert — marks seams where change rates diverge. Recurrent **merge conflicts**, especially across teams, mark ownership seams drawn in the wrong place.

Add the **material cost per update**, including labor, compute, and subscription attribution, and watch **team velocity** trend. Falling velocity, rising stress, and attrition are legitimate signals that a configuration has become too complex to operate, even when every metric dashboard glows green.

Glenn's state pathologies complete the picture. A state can be locked by an orphaned run, broken by a partial failure, gridlocked by a protected resource whose sibling failed, bloated by thousands of unchanged resources checked on every plan, or simply fragmented across too many states tracked in a spreadsheet after over-splitting by resource type. Balanced states, environment alignment through versioned modules and variables rather than copied code, and prompt cleanup of unused states are his standing recommendations.

Plan time deserves your first instrumentation. Brikman's warning recurs across both books: if plan and apply take twenty minutes, the boundary is wrong, because nobody reviews a thousand-line plan carefully and everybody batches changes to avoid paying the wait twice.

Dalla Palma et al. [1] supply the empirical backing for this operational caution: process metrics such as change frequency and structural metrics such as resource counts measurably predict defect proneness in IaC projects. Rahman et al. [4] similarly identify testing, security, and defect analysis as persistent gaps in IaC research, which is why Glenn's signals deserve tracking rather than intuition.

> [!warning] Production trap
> A never-clean plan — the same phantom update on every run — poisons every signal above. Fix eternal drift first by matching the provider's canonical values or by explicitly ignoring the volatile attribute, or your split-and-merge decisions will chase a formatting bug instead of an architecture problem.

## Key takeaways

- Diagnose boundaries with cohesion of change inside a component and coupling of change between components, then assess candidates with CUPID.
- Walk Morris's four force families — source, delivery, runtime, and cross-stage — before you split or merge, and expect Conway's law to enforce your org chart on your state file.
- Treat provider outputs and published names as explicit contracts, never consume circularly, and inject dependencies so tests can substitute fakes.
- Size stacks deliberately along the Full System, Application Group, Single Service, Micro, Shared, and Reusable patterns, and watch for the monolith symptoms that mean a Full System Stack has decayed.
- Never copy stack code per instance. Snowflakes as Code guarantees drift; one reusable project plus typed per-instance configuration prevents it.
- Configure instances with versioned files, pipeline parameters, wrapper roots, or a governed registry, and keep secrets in Key Vault with runtime injection where possible.
- Discover cross-stack resources by matching supported names and tags, by `terraform_remote_state` outputs, or by an integration registry, escalating toward injection and composition as coupling grows.
- Track Glenn's measurable, evident, and subjective signals per root — especially lock delays, plan duration, and team count above one — and split or merge on trends, not on file size.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A single root now deploys the hub network, three services, and both databases. Developers complain that onboarding is slow, debugging sprawls, and fixes cause new problems. Which Morris pattern and diagnostic apply?

> [!success]- Show solution
> **Answer:** This is a Monolithic Stack. The symptoms match Morris's sidebar exactly, and the leading indicator to check is multiple teams editing the same stack simultaneously. Split toward Shared, Single Service, and Micro stacks along change cohesion.
>
> **Why:** A root that is hard to understand, slow to onboard, and risky to debug has outgrown its boundary, and concurrent editors turn every change into a coordination and lock-contention problem.

### Question 2

Which Azure objects best express a Micro Stack split for a data-bearing service?

> [!success]- Show solution
> **Answer:** Separate roots and states per concern — compute in one resource group, data in its own resource group with its own backend key and longer lifecycle — inside the workload subscription. Compute replacement must never trigger a database rebuild or restore.
>
> **Why:** Micro Stacks isolate concerns that change at different rates, so churning compute cannot threaten data-bearing resources or widen a routine plan into a database lifecycle decision.

### Question 3

A teammate proposes copying `live/prod/app` to `live/stage/app` and editing the copy per environment. Name the anti-pattern and the correct structure.

> [!success]- Show solution
> **Answer:** Snowflakes as Code. Keep one reusable stack or module project and differentiate instances with typed parameters through versioned `.tfvars` files, pipeline parameters, or a parameter registry.
>
> **Why:** Copied projects have no shared source of truth, so fixes land in some copies only and the environments drift apart permanently.

### Question 4

A consumer stack finds subnets by an undocumented naming wildcard. Which discovery pattern is this, and what contract does it create?

> [!success]- Show solution
> **Answer:** Resource Matching. The matching pattern becomes a contract, so the provider team must communicate supported patterns and preserve them, or the dependency breaks silently. Prefer supported tags or published outputs for cross-team use.
>
> **Why:** A data source filtered by names or tags discovers resources implicitly; renaming or retagging on the provider side breaks every consumer without a reviewed interface change.

### Question 5

Your root's plans now take 25 minutes, lock waits queue every afternoon, and two teams commit daily. Which Glenn signals fired, and what decision do they force?

> [!success]- Show solution
> **Answer:** Two measurable signals fired — frequency and aggregate duration of lock delays, plus distinct operating teams greater than one — alongside Brikman's 20-minute plan-duration threshold for bloated state. Decide deliberately to split by team and lifecycle, consolidate responsibility, or merge teams.
>
> **Why:** Lock wait time grows nonlinearly as utilization approaches one, and more than one operating team is Glenn's red line requiring an explicit ownership decision rather than drift.

### Question 6

Configuration for twelve service instances now lives in twelve forked module copies. Which Morris Chapter 8 pattern scales this safely?

> [!success]- Show solution
> **Answer:** A Stack Parameter Registry — or versioned configuration files with pipeline parameters as the lighter step — so one codebase serves every instance and values live in a governed, auditable location.
>
> **Why:** Parameters keep instance identity distinct without forking code, and a governed registry scales lookup and review once file sprawl becomes the bottleneck.

## References

1. S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2021). *Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics.* IEEE Transactions on Software Engineering. DOI: https://doi.org/10.1109/TSE.2021.3051492
2. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). DOI: https://doi.org/10.1109/ICSME.2019.00092
3. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. DOI: https://doi.org/10.1109/MS.2021.3119106
4. A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). *A Systematic Mapping Study of Infrastructure as Code Research.* Information and Software Technology (preprint: arXiv:1807.04872). https://arxiv.org/abs/1807.04872

**Next chapter:** [[DevOps/Terraform/04_Modules_And_Architecture/04_Terragrunt_Atmos_And_DRY_Multi_Root_Orchestration|04 — Terragrunt, Atmos, and DRY multi-root orchestration]] applies stack thinking to the hardest shared component of all — the virtual network — with hub-and-spoke peering, NSGs and ASGs, private endpoints, and the Azure Load Balancer Lego set in canonical `azurerm ~> 4.0` code.
