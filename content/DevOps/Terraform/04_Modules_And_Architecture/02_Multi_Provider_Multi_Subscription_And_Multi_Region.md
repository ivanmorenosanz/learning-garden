---
tags: [terraform, azure, azurerm, devops, learning, providers, aliases, multi-subscription, multi-region]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Mark Tinderholt, Mastering Terraform, Ch. 1, Ch. 2, Ch. 10, Ch. 11 and Ch. 17"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 7 (working with multiple providers)"
  - "Robert Hafner, Terraform in Depth, Ch. 2 (provider blocks and aliases)"
  - "Kief Morris, Infrastructure as Code, Ch. 5 and Ch. 12 (design forces and environments)"
  - "Rose, Borchert, Mitchell, and Connelly (2020), Zero Trust Architecture (NIST SP 800-207) — DOI: https://doi.org/10.6028/NIST.SP.800-207"
  - "Ward and Beyer (2014), BeyondCorp: A New Approach to Enterprise Security, ;login: USENIX Magazine 39(6) — https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf"
  - "Guerriero et al. (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, IEEE ICSME 2019 — DOI: https://doi.org/10.1109/ICSME.2019.00092"
  - "AzureRM provider documentation, version 4.x: https://registry.terraform.io/providers/hashicorp/azurerm/latest"
---

# 15. Multi-provider, multi-subscription, and multi-region

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 4 — Modules and Architecture|Modules and architecture]] · Prev: [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning|Module design, composition, and versioning]] · Next: [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces|IaC stack architecture and design forces]]

> [!abstract] Abstract
> Azure's provider model scopes `azurerm` to a subscription and authentication context while leaving region selection to each resource's `location` argument, a scoping rule that differs from AWS and GCP conventions. This note formalizes provider aliases, explicit `configuration_aliases` contracts, multi-provider composition, and multi-region state layout as the mechanisms that let one Terraform design cross trust and billing boundaries safely [1]. Zero Trust Architecture and BeyondCorp both argue that trust must attach to verified identity and explicit policy rather than implicit network or credential sharing, which is precisely what least-privilege subscription aliases and federated workload identities implement [1][2]. The thesis is that providers belong in root modules only, aliases name subscription roles rather than regions, and active-active regions require independent state boundaries.

**In one sentence:** On Azure, a provider alias selects a subscription and its authentication, never a region, so you use aliases to cross trust and billing boundaries while each resource still chooses its own `location`.

**Thesis.** Never hardcode a `provider {}` block inside a reusable module — declare `configuration_aliases` in the child and pass real providers in from the root with `providers = {}`, or your module can only ever deploy into the subscription its author happened to use.

Figure 1 traces provider alias routing across subscriptions.

```mermaid
flowchart TD
    Root["Root module (default subscription: workload)"]
    P0["provider azurerm (default)"]
    P1["provider azurerm.management (alias)"]
    R0["azurerm_resource_group.workload"]
    R1["azurerm_resource_group.management"]
    L0["location = West Europe"]
    L1["location = West Europe"]
    Sub0[("Workload subscription (billing + RBAC)")]
    Sub1[("Management subscription (shared services)")]
    Root --> P0
    Root --> P1
    P0 -->|"subscription_id"| Sub0
    P1 -->|"subscription_id"| Sub1
    Root --> R0
    Root --> R1
    R1 -->|"provider = azurerm.management"| P1
    R0 --> P0
    R0 --> L0
    R1 --> L1
```

*Figure 1: Provider alias routing on Azure. A root module holds one provider configuration per subscription, resources select a subscription and authentication context through the `provider` meta-argument, and each resource independently selects its region with `location` [1].*

> [!info] New to provider aliases?
> A provider is a translator plugin that speaks to one API. An alias is a second translator configuration for the same plugin. You point it at different credentials, a different subscription, or a different target API, and then you tell each resource which translator to use.

## 1. Why Azure aliases mean subscriptions, not regions

Provider scoping differs by cloud, and the difference decides what an alias is even for. Tinderholt makes the contrast explicit: AWS is account plus region, GCP is project plus region, and Azure is subscription only.

*Table 1: Provider scope by cloud and what an alias selects.*

| Cloud | Provider scope | What varies per resource | What an alias normally selects |
|---|---|---|---|
| AWS | Account and region | Region is fixed by the provider block | Region or account |
| GCP | Project and region | Region is normally fixed by the provider block | Project or region |
| Azure | Subscription only | Every resource sets its own `location` | Subscription and authentication |

The mapping from resource to provider context and region is therefore separable on Azure:

$$\pi(r) = \bigl(s(r),\ \theta(r)\bigr), \qquad \text{location}(r) = \ell(r)$$

where $r$ is a declared resource, $\pi(r)$ is the provider configuration resolved for that resource, $s(r)$ is its target subscription identifier, $\theta(r)$ is the credential context (tenant, service principal, or federated identity), and $\ell(r)$ is the resource's `location`. Because $\ell(r)$ does not depend on $\pi(r)$, a single alias can deploy resources into several regions, and region-named aliases encode no information the language requires.

Tinderholt calls multi-subscription aliasing "a very exotic deployment type," which fits a single-application estate. In an enterprise landing-zone design, however, the alias is everyday infrastructure, because subscriptions are your strongest Azure bulkhead for billing, policy, and blast radius.

The Azure subscription is the security and billing boundary. An identity granted rights in a platform or connectivity subscription must not silently gain rights in a workload subscription, and a workload pipeline must not be able to rewrite shared networking. Aliases let one root module operate deliberately on both sides of that boundary without sharing credentials.

*Table 2: Landing-zone subscriptions as trust boundaries.*

| Landing-zone subscription | Typical contents | Why it stays separate |
|---|---|---|
| Platform or management | State storage, automation identities, policy assignments | Compromise here must not grant workload rights |
| Connectivity | Hub virtual network, firewall, gateways, private DNS | Shared by many workloads, so changes need central review |
| Identity | Microsoft Entra ID objects and privileged access plumbing | Small, sensitive, and changed rarely |
| Workload (one or many) | Application resource groups, databases, app hosting | Deployable independently by product teams |

This separation is the cloud-native expression of Zero Trust Architecture: NIST SP 800-207 argues that no implicit trust should follow from network location or shared administrative credentials, and that enforcement should be identity-centric and policy-driven [1]. BeyondCorp reached the same conclusion earlier for enterprise networks, replacing perimeter trust with verified identity and device context [2]. Each subscription alias in Terraform is therefore an explicit, reviewable policy boundary rather than a naming preference.

**Bad:** One default `azurerm` provider with a broad service principal deploys connectivity, identity, and every workload, so one leaked credential rewrites the whole estate.

**Good:** The root holds one aliased provider per subscription, each alias authenticates with a least-privilege identity scoped to that subscription, and each resource names its alias explicitly or inherits the correct subscription by design.

> [!question]- Think first: A teammate wants a second `azurerm` provider alias named `westeurope` so one set of resources lands in West Europe while the default provider serves North Europe. Is that the right Azure pattern?
> **Solution:** No — on Azure an alias selects a subscription (and its authentication), not a region. A single provider block can already deploy resources to multiple regions through each resource's `location` argument, so aliases should exist only for distinct subscriptions or trust boundaries.

Region still matters, but it lives on the resource. Two resources can sit in the same subscription and different regions with no alias at all, which is the opposite of the AWS habit you may be unlearning.

> [!warning] Exam trap
> An `azurerm` alias does not select a region. If a question offers `provider = azurerm.westeurope` as a region selector, reject it. On Azure, the alias selects the subscription (and its auth); `location = "West Europe"` on the resource selects the region.

## 2. Provider aliases in the root module

Declare every alias you need in the root, with the mandatory 4.x anatomy repeated per alias. Each alias needs its own `subscription_id` (or its own environment variable at runtime) and its own `features {}` block.

```hcl
provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"
  features {}
}

provider "azurerm" {
  alias = "management"

  subscription_id                 = "11111111-1111-1111-1111-111111111111"
  resource_provider_registrations = "core"
  features {}
}
```

Attach the alias to a resource with the `provider` meta-argument, and keep `location` on the resource itself. The example below writes management objects into the management subscription while a workload resource group in the same root lands in the default workload subscription.

```hcl
resource "azurerm_resource_group" "management" {
  provider = azurerm.management

  name     = "rg-platform-mgmt-euwe"
  location = "West Europe"

  tags = {
    environment = "platform"
    owner       = "platform"
  }
}

resource "azurerm_resource_group" "workload" {
  name     = "rg-app-prod-euwe"
  location = "West Europe"

  tags = {
    environment = "prod"
    owner       = "app-team"
  }
}
```

> [!question]- Think first: A root declares a default `azurerm` provider and one alias `management`. How do you make a single resource group deploy into the management subscription, and how do you set its region?
> **Solution:** Set the `provider = azurerm.management` meta-argument on that resource and keep `location = "West Europe"` on the resource itself. The alias only switches subscription and authentication; region always comes from the resource's `location`.

**Bad:** You create a second alias called `europe` and a third called `americas`, expecting region selection, then wonder why both providers authenticate to the same subscription and the same resources ignore your intention.

**Good:** You create aliases named for subscriptions and trust boundaries — `management`, `connectivity`, `workload` — and you express regions purely with `location` values and variables.

> [!tip] Expert corner
> Name aliases after the subscription role, never after a region and never after a person. `azurerm.connectivity` tells a reviewer why a second identity exists. `azurerm.euwe` tells them nothing they can act on during an incident.

## 3. Passing providers into child modules

A reusable module must accept providers as an interface. Inside the child you declare which aliased providers you require, using `configuration_aliases`, and you consume them with the `provider` meta-argument on resources that need a non-default subscription.

```hcl
# Child module: versions.tf
terraform {
  required_providers {
    azurerm = {
      source                = "hashicorp/azurerm"
      version               = "~> 4.0"
      configuration_aliases = [azurerm.management]
    }
  }
}

# Child module: main.tf
resource "azurerm_resource_group" "shared" {
  provider = azurerm.management

  name     = var.management_resource_group_name
  location = var.location
}
```

The root then passes real provider configurations in. The map keys on the left are the local names the child declared, and the values on the right are the root aliases that satisfy them.

```hcl
module "shared_services" {
  source = "./modules/shared-services"

  providers = {
    azurerm            = azurerm
    azurerm.management = azurerm.management
  }

  management_resource_group_name = "rg-platform-mgmt-euwe"
  location                       = "West Europe"
}
```

**Bad:** The child module contains its own `provider "azurerm" { subscription_id = "..." }` block, so every consumer deploys into the author's subscription or fails outright.

**Good:** The child declares `configuration_aliases = [azurerm.management]`, the root passes `providers = {}`, and the same versioned module serves staging, production, and the management subscription without a fork.

> [!warning] Production trap
> Provider blocks belong in root modules only. A `provider {}` block inside a child module breaks reuse, prevents using `count`, `for_each`, or `depends_on` on the module call, and freezes one subscription into code you meant to share. If you find one during review, remove it and replace it with `configuration_aliases` plus a `providers` map at the call site.

Keep provider passing explicit and searchable. A future reader can grep for `providers =` and see every cross-subscription dependency in the estate, which is exactly the audit trail Morris asks for when he insists that dependencies be explicit contracts rather than hidden discovery.

> [!question]- Think first: A reusable child module declares its own `provider "azurerm" { subscription_id = "..." }` block. Which three module-call features does that break, and what two changes replace the block?
> **Solution:** A `provider {}` block inside a child freezes one subscription into shared code and prevents `count`, `for_each`, and `depends_on` on the module call. Remove the block, declare `configuration_aliases = [azurerm.management]` in the child's `required_providers`, and pass the real provider through a `providers = {}` map from the root.

## 4. Composing different providers in one system

Aliases multiply one provider. Composition combines different providers, each owning a different API plane. Brikman's chapter on multiple providers demonstrates the shape with a cloud provider plus a Kubernetes provider, and the Azure translation uses four planes at once.

*Table 3: Provider planes and their responsibilities.*

| Provider | Plane it owns | Example responsibility |
|---|---|---|
| `azurerm` | Azure Resource Manager | Virtual networks, Azure Kubernetes Service (AKS) clusters, registries, Key Vault |
| `azapi` | Any Azure Resource Manager type | Resource types `azurerm` has not modeled yet |
| `azuread` | Microsoft Entra ID | Groups, app registrations, service principals |
| `kubernetes` and `helm` | Inside a cluster | Namespaces, service accounts, chart releases |

`azapi` is the polyfill. When `azurerm` lacks a resource type, `azapi` can still create it through the ARM API, so you are not blocked on a provider release. Treat that as a bridge with an exit plan: track the upstream gap, because a mixed `azapi` and `azurerm` estate is harder to reason about during upgrades.

`azuread` is separate on purpose. It manages identities in the tenant, while `azurerm` manages resources in subscriptions. A group membership change and a resource deployment have different blast radii and different approvers, so they usually deserve different roots and different pipeline identities even when one system needs both.

Guerriero et al. [3] document that real industrial IaC estates routinely combine several tools and providers in one delivery chain, and that coordination complexity across those boundaries is a leading source of support burden. Keeping each provider plane in an explicit root with a narrow responsibility is the Terraform-side mitigation for exactly that observed complexity.

> [!info] New to azapi?
> Think of `azurerm` as the curated menu and `azapi` as ordering directly from the kitchen. The kitchen can cook anything Azure Resource Manager accepts, but you lose the waiter's knowledge of ingredients, allergens, and which dishes changed recipe this week.

### The AKS plan-time reachability caveat

The `kubernetes` and `helm` providers need a reachable cluster API endpoint during plan, because they read live cluster state. A cluster created in the same apply does not exist yet at plan time, so a single root that creates AKS and then configures the `kubernetes` provider deadlocks: the provider cannot configure itself with an endpoint that apply has not produced.

Tinderholt's worked AKS chapter solves this with two roots. Root one owns Azure infrastructure including the cluster. Root two reads the cluster back as a data source and configures the `kubernetes` provider from its admin config.

```hcl
# Root two: providers.tf
provider "kubernetes" {
  host                   = data.azurerm_kubernetes_cluster.main.kube_admin_config[0].host
  client_certificate     = base64decode(data.azurerm_kubernetes_cluster.main.kube_admin_config[0].client_certificate)
  client_key             = base64decode(data.azurerm_kubernetes_cluster.main.kube_admin_config[0].client_key)
  cluster_ca_certificate = base64decode(data.azurerm_kubernetes_cluster.main.kube_admin_config[0].cluster_ca_certificate)
}
```

Figure 2 shows how two roots resolve plan-time endpoint reachability.

```mermaid
flowchart LR
    A["Root one: azurerm"] --> B["Create AKS cluster and identities"]
    B --> C["Root one apply completes"]
    C --> D["Root two: data azurerm_kubernetes_cluster"]
    D --> E["Configure kubernetes provider from admin config"]
    E --> F["Plan and apply in-cluster bindings"]
```

*Figure 2: Two-root resolution of plan-time endpoint reachability. Root one provisions the cluster and finishes applying; root two reads the existing cluster through a data source so the Kubernetes provider can authenticate during plan.*

Read that bridge carefully and you see the production warning inside it. Admin credentials confer cluster-admin rights, so root two is a privileged union of cloud and cluster identity. Prefer workload-bound approaches where you can, restrict who can run root two, and never expose a private cluster endpoint without a deliberate network path from the runner that executes the plan.

**Bad:** One root creates the cluster and immediately manages in-cluster workloads, then fails at plan because the `kubernetes` provider has no endpoint, and the team "fixes" it by disabling plan review.

**Good:** Two roots separate cloud plumbing from in-cluster resources, root two consumes root one through a data source, and each root gets its own state, identity, and review gate. Terraform Stacks components solve the same ordering problem more elegantly where your platform supports them.

## 5. Multi-region Azure architectures

Multi-region design is where aliasing discipline and state discipline meet. Mastering Terraform Chapter 17 contrasts a single workspace (or single state) covering all regions with a separate workspace per region, and the book prefers separate workspaces for active-active designs despite the extra overhead. Translate "workspace" here as "separate state boundary" — separate root, backend key, or both — because production regions deserve independent locks, identities, and rollback.

The availability benefit of independent regions is bounded by the standard parallel-redundancy model:

$$A_{\text{multi}} = 1 - (1 - A_r)^{k}$$

where $A_{\text{multi}}$ is the composite availability across $k$ regions, $A_r$ is the availability of a single regional deployment, and $k$ is the number of mutually independent regions serving traffic. The formula assumes independence, so shared global dependencies such as a single identity provider, DNS control plane, or cross-region state backend reduce the realized value below the theoretical curve.

Figure 3 compares single-root and per-region state topologies.

```mermaid
flowchart TD
    A["One root, regions as variables"] --> B["One lock, one blast radius"]
    C["Separate root per region"] --> D["Independent locks and rollbacks"]
    D --> E["Active-active or active-passive per region"]
    B --> F["Simpler operations, painful regional failure"]
```

*Figure 3: Regional state topology trade-off. A single root serializes regional changes through one lock, while separate roots per region provide independent locks, rollbacks, and failure domains.*

*Table 4: Single state versus separate state per region.*

| Dimension | Single state for all regions | Separate state per region |
|---|---|---|
| Operations | One plan, one apply, one lock | More pipelines and backend keys to run |
| Failure handling | Regional outage blocks changes everywhere | Failover region keeps deploying independently |
| Blast radius | One bad change can touch every region | Bad change is contained until promoted |
| Rollback | Undo a multi-region plan atomically | Roll back one region without disturbing others |
| Best fit | Active-passive with rare changes | Active-active with independent scaling |

Active-passive runs a primary region for live traffic and a secondary region that stands ready, often warm or cold. Failover is a deliberate operation involving DNS or traffic routing, data replication checks, and a decision to promote the secondary. Your cost is lower, because the secondary can be smaller, but your recovery time is governed by promotion steps you must rehearse.

Active-active serves traffic from both regions concurrently. Each region must scale independently, replicate or partition data correctly, and accept writes without conflicts. Your cost is higher, and so is your design burden, but a single region failure degrades capacity instead of causing an outage. *Mastering Terraform*'s preference for separate state per region follows directly: concurrent regional changes cannot queue behind one lock.

> [!question]- Think first: Two active-active regions must scale independently and deploy concurrently. Which state layout does Mastering Terraform prefer, and what trade-off does a single state for all regions impose?
> **Solution:** Separate state per region — separate root and backend key — because independent locks, rollbacks, and blast radius let the regions deploy concurrently. A single state is simpler to operate, but one lock serializes regional changes and one bad change can touch every region.

**Bad:** One `for_each` over regions in a single root, one state lock serializing a West Europe fix while North Europe waits, and one accidental destroy wiping a resource group in every region.

**Good:** One reusable stack codebase instantiated per region, separate backend keys and identities per region, traffic managed by a global service such as Azure Front Door, and promotion from region to region through the pipeline rather than by hand.

Morris calls this a runtime design force pushing back into delivery and source-code design. Geography forces component boundaries, and those boundaries then force separate states, separate deployments, and often separate modules. Decide the geography force first, or the graph will decide it for you during an incident.

> [!tip] Expert corner
> Treat region promotion as a tested deployment, not a hope. If you cannot point to the last rehearsed failover — with timings for DNS propagation, data lag, and warm-up — then your "secondary region" is a billing line, not a resilience feature.

## Key takeaways

- `azurerm` is subscription-scoped and region-less, so an alias selects a subscription and its authentication while `location` on each resource selects the region.
- Use aliases primarily for multi-subscription landing zones that separate platform, connectivity, identity, and workload trust boundaries.
- Repeat the full 4.x provider anatomy (`subscription_id`, `resource_provider_registrations`, `features {}`) on every alias.
- Reusable modules declare `configuration_aliases` and receive providers through `providers = {}`; they never hardcode `provider {}` blocks.
- Compose `azurerm` with `azapi` for unmodeled ARM types, `azuread` for Entra objects, and `kubernetes` or `helm` for in-cluster resources.
- The `kubernetes` provider needs a reachable endpoint at plan time, so AKS estates usually split cloud infrastructure and in-cluster resources across two roots.
- Prefer separate state per region for active-active designs, and rehearse active-passive promotion until it is a deployment rather than a hope.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A root needs one resource group in the management subscription and one in the workload subscription, both in West Europe. How do you configure providers and resources?

> [!success]- Show solution
> Declare a default provider for the workload subscription and `provider "azurerm" { alias = "management" }` for the management subscription, each with `subscription_id`, `resource_provider_registrations`, and `features {}`. Set `provider = azurerm.management` only on the management resource group, and set `location = "West Europe"` on both resources.

### Question 2

Why does `provider = azurerm.management` fail to select a region even if the alias is named `euwe`?

> [!success]- Show solution
> On Azure, the alias selects the subscription and its authentication. Region selection is always the resource's `location` argument, so alias names must describe subscriptions, not geography.

### Question 3

Inside a reusable child module you find a hardcoded `provider "azurerm"` block with a subscription ID. What changes fix reuse?

> [!success]- Show solution
> Remove the provider block from the child, declare `configuration_aliases = [azurerm.management]` in the child's `required_providers`, use `provider = azurerm.management` on affected resources, and pass `providers = { azurerm = azurerm, azurerm.management = azurerm.management }` from the root call site.

### Question 4

Your single root creates AKS and then configures the `kubernetes` provider in the same apply. Why does plan fail, and what structure fixes it?

> [!success]- Show solution
> The `kubernetes` provider needs a reachable cluster endpoint at plan time, but the cluster does not exist until apply. Split into two roots: root one owns Azure infrastructure, and root two reads the cluster with `data "azurerm_kubernetes_cluster"` and configures `kubernetes` from `kube_admin_config`.

### Question 5

When does separate state per region beat one state covering every region?

> [!success]- Show solution
> When regions change concurrently or must fail over independently, as in active-active designs. Separate backend keys give independent locks, rollbacks, and blast radius, at the cost of more pipelines to operate.

### Question 6

Which provider do you reach for when `azurerm` has no resource type for a preview ARM feature?

> [!success]- Show solution
> `azapi`, which creates arbitrary ARM resource types through the generic API. Treat it as a bridge and track the upstream `azurerm` gap so you can migrate back during a deliberate upgrade.

## References

1. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST Special Publication 800-207).* National Institute of Standards and Technology. DOI: https://doi.org/10.6028/NIST.SP.800-207
2. R. Ward and B. Beyer (2014). *BeyondCorp: A New Approach to Enterprise Security.* ;login: The USENIX Magazine, 39(6), 6–11. https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf
3. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). DOI: https://doi.org/10.1109/ICSME.2019.00092

**Next chapter:** [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces|IaC stack architecture and design forces]] turns aliasing and composition into boundary decisions — how big each state should be, when to split or merge, and which Azure resource group or subscription each stack belongs in.
