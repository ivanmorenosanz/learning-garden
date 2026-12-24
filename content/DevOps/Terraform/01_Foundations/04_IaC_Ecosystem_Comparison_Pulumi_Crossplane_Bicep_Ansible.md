---
tags: [terraform, opentofu, pulumi, crossplane, bicep, ansible, iac, devops, learning, comparison]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Kief Morris, Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age (O'Reilly)"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed. (O'Reilly)"
  - "Robert Hafner, Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu (Manning)"
  - "Mark Tinderholt, Mastering Terraform (Packt)"
  - "A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019), A Systematic Mapping Study of Infrastructure as Code Research, arXiv:1807.04872"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, ICSME 2019"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, Middleware 2013"
  - "D. Sokolowski and G. Salvaneschi (2023), Towards Reliable Infrastructure as Code, IEEE ICSA-C 2023"
  - "D. Sokolowski, P. Weisenburger, and G. Salvaneschi (2023), Decentralizing Infrastructure as Code, IEEE Software"
  - "R. Opdebeeck, A. Zerouali, and C. De Roover (2023), Infrastructure-as-Code Ecosystems, Springer"
  - "E. Jonas et al. (2019), Cloud Programming Simplified: A Berkeley View on Serverless Computing, arXiv:1902.03383"
  - "F. Beetz and H. Harrer (2022), GitOps: The Evolution of DevOps?, IEEE Software 39(4)"
  - "HashiCorp Terraform Documentation, https://developer.hashicorp.com/terraform/docs"
  - "OpenTofu Documentation, https://opentofu.org/docs/"
  - "Pulumi Documentation, https://www.pulumi.com/docs/"
  - "Crossplane Documentation, https://docs.crossplane.io/"
  - "Azure Bicep Documentation, https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/"
  - "Ansible Documentation, https://docs.ansible.com/"
---

# 04. IaC ecosystem comparison: Terraform, OpenTofu, Pulumi, Crossplane, Bicep, and Ansible

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 1 — Foundations|Theme 1 — Foundations]] · Prev: [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth|03 — Setup, providers, and Azure auth]] · Next: [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources|01 — HCL blocks, resources, and data sources]]

> [!abstract] Abstract
> Infrastructure as code is not one tool but a family of paradigms that differ in where desired state lives, what triggers reconciliation, and how a change reaches the cloud API [1], [5]. Systematic mapping and industry studies show that engineers routinely mix tools across the lifecycle, and that maintenance burden grows when the reconciliation boundary is chosen implicitly rather than deliberately [2], [6]. Idempotence is the common theoretical property all paradigms claim, yet it is only testable when the desired state, the observed state, and the convergence operator are each explicit [3]. This chapter formalizes five IaC paradigms, derives the drift-latency and consistency bounds that distinguish a state-store engine such as Terraform or OpenTofu from a continuous Kubernetes control plane such as Crossplane [4], [7], compares eight production tools across Day-0 coverage, portability, escape hatches, and operational cost, and closes with a hybrid reference architecture in which Terraform provisions the cluster while a control plane reconciles workloads inside it.

**In one sentence:** Terraform, Pulumi, Bicep, Crossplane, and Ansible are all reconciliation engines, and the decisive engineering question is not "which tool is best" but "where does the desired-state record live, and how fast can it heal drift".

**If you remember only one thing:** Terraform and OpenTofu are *batch reconcilers* against a private state file, Crossplane and other Kubernetes controllers are *continuous reconcilers* against etcd, and Ansible is a *procedural shell* unless you wrap it in idempotent modules — choose the paradigm for the lifetime and concurrency of the resource, not for team fashion.

> [!info] New to the IaC ecosystem?
> Think of a restaurant kitchen. **Terraform** is a head chef who reads the menu (your HCL) once per service, checks the pantry (state), and orders only the missing ingredients. **Crossplane** is a thermostat that re-reads the room temperature every few seconds and turns the heater on whenever it drifts. **Ansible** is a junior cook following a recipe card step by step, and the card only stays safe if every step says "add salt *if not already salted*". **Bicep** is a menu written in the restaurant's native dialect that only that chain understands.

## 1. A formal taxonomy of IaC paradigms

Every IaC tool can be described by four coordinates: the **desired-state artifact** (HCL, general-purpose code, YAML, ARM JSON), the **observation store** (a remote state file, the cloud API directly, Kubernetes etcd), the **reconciliation trigger** (a human running `apply`, a webhook, or a continuous controller loop), and the **execution model** (declarative graph planning, imperative task order, or controller reconcile). Formalizing these coordinates makes tool comparisons reproducible instead of anecdotal.

Let the desired state be a vector $d \in D$, the observed cloud state at time $t$ be $o(t) \in O$, and the reconciliation operator be $R: D \times O \to A$, where $A$ is a sequence of API mutations. A tool is **idempotent** at desired state $d$ when $R(d, o)$ emits no mutation whenever $o(t) \equiv d$ [3]. Terraform and OpenTofu implement $R$ as a plan-then-apply diff over a cached snapshot $\hat{o} = \text{state} \cup \text{refresh}(API)$, written as:

$$d \;\longrightarrow\; \text{refresh}(\hat{o}) \;\longrightarrow\; \Delta = d \ominus \hat{o} \;\longrightarrow\; \text{apply}(\Delta)$$

The symbol $d$ is the declared configuration graph, $\hat{o}$ is the prior state merged with a live refresh, $\Delta$ is the computed diff, and the operator $\ominus$ denotes structural difference over resource attributes. Because the operator runs only when a human or pipeline invokes `plan`/`apply`, the drift-healing latency is bounded below by the **apply interval** $T_{\text{apply}}$ rather than by a continuous loop.

Let $T_{\text{drift}}$ be the time at which an out-of-band mutation occurs and $T_{\text{detect}}$ the time the engine notices it. For a state-store engine driven by scheduled pipelines, the detection bound is:

$$L_{\text{detect}} = T_{\text{detect}} - T_{\text{drift}} \le T_{\text{apply}} + T_{\text{plan}} + T_{\text{queue}}$$

Here $T_{\text{apply}}$ is the interval between pipeline runs, $T_{\text{plan}}$ is the plan duration including provider refresh, and $T_{\text{queue}}$ is scheduling and approval latency. For a continuous Kubernetes controller with a resync period $T_{\text{resync}}$, the analogous bound shrinks to $L_{\text{detect}} \le T_{\text{resync}} + T_{\text{reconcile}}$, typically seconds, which is the mathematical reason Crossplane and Argo CD converge faster than nightly Terraform runs [7], [12].

*Table 1: The five IaC paradigms and their defining coordinates.*

| Paradigm | Representative tools | Desired-state store | Reconciliation trigger | Execution semantics |
|---|---|---|---|---|
| Declarative push-reconciliation | Terraform, OpenTofu | Remote object storage state file | Human or CI invoking `plan`/`apply` | Planned DAG diff against cached state |
| General-purpose language IaC | Pulumi, AWS CDK | Pulumi state backend or CloudFormation stack | Program execution (`pulumi up`) | Imperative program constructs desired graph |
| Kubernetes control-plane reconciliation | Crossplane, Argo CD, Flux | Kubernetes etcd via CRDs | Continuous in-cluster controller loop | Level-triggered reconcile to custom resources |
| Cloud-native template engines | Azure Bicep/ARM, CloudFormation, GCP Config Connector | Cloud provider stack or resource records | Deployment submission or controller sync | Provider-native expansion into API calls |
| Configuration management and image baking | Ansible, Packer, Chef, Puppet | Local playbook or image artifact | Run on host or image build step | Ordered tasks or immutable image build |

The taxonomy reveals a subtle but important distinction between **Day-0 provisioning** and **Day-2 operations**. Provisioning is a comparatively rare, graph-structured, cross-service workflow that benefits from explicit state and plan review. Day-2 operations are continuous, high-frequency, and often in-cluster, which is why the Decentralizing IaC line of work argues for splitting authority across localized controllers rather than one global pipeline [9]. Terraform is optimized for Day-0 and Day-2 infrastructure boundaries; Crossplane and GitOps controllers are optimized for the continuous interior of a cluster. Choosing one tool for both never quite fits the geometry of either problem.

> [!question]- Think first: A team's nightly Terraform apply detects an out-of-band security-group change 18 hours after it happened. Which term in the drift-latency bound dominates, and what architectural change reduces it without abandoning Terraform?
> **Solution:** $T_{\text{apply}}$ (the pipeline interval) dominates, because the engine only refreshes when a run is triggered. Reducing it requires more frequent scheduled plans, event-driven triggers from cloud audit logs, or delegating fast-changing policy objects to a continuous controller such as Crossplane or Azure Policy while Terraform keeps the slow infrastructure graph.

## 2. State-store engines: Terraform versus OpenTofu

Terraform and OpenTofu share the same HCL2 language, the same provider plugin protocol, and the same state-file model, so most practical differences are governance and release-cadence differences rather than paradigm differences [13], [14]. Both compute a plan against $\hat{o}$, both serialize the mapping from address to cloud ID into `terraform.tfstate`, and both rely on a locking backend to prevent concurrent writers corrupting that mapping.

The critical property of a state-store engine is that **state is a cache of cloud identity, not a source of truth about configuration** [11]. Losing state does not destroy resources, but it destroys the address-to-ID mapping, forcing imports and risking duplicate creation. This is why remote state with locking and versioning is non-negotiable, and why the engine's consistency guarantee is only as strong as the backend's compare-and-swap semantics.

OpenTofu diverged from Terraform under the Linux Foundation after the 2023 license change, and its language features mature on a parallel cadence: OpenTofu 1.8 added early evaluation of variables and locals in `backend`, `encryption`, and `module.source` blocks, OpenTofu 1.9 added `for_each` on provider blocks, and OpenTofu 1.11 added ephemeral resources alongside Terraform's 1.10 equivalent [10], [14]. For an organization, the functional choice is usually driven by licensing and registry compatibility, not capability, and the migration surface is small if the codebase avoids engine-specific experimental features.

*Table 2: State-store engines compared on operational truth and ecosystem surface.*

| Dimension | Terraform (1.10–1.14+) | OpenTofu (1.8–1.11+) | Practical consequence |
|---|---|---|---|
| License posture | Business Source License for the CLI | Mozilla Public License 2.0 | Legal review decides for regulated procurement |
| State format and locking | `terraform.tfstate` with backend locks | Compatible state with backend locks | Same operational discipline required |
| Provider protocol | Plugin protocol and registry | Registry plus OpenTofu registry mirror | Most providers work unchanged |
| State encryption | Not native; relies on backend encryption | Native client-side encryption block | OpenTofu can encrypt state before upload |
| Early variable evaluation | Limited backend variables | Variables and locals evaluated early | Cleaner parameterized backends in OpenTofu |
| Native tests | `terraform test` with HCL test files | Compatible testing framework | Either engine supports unit and integration tests |

> [!warning] Production / Exam trap
> "Idempotent" does not mean "safe to run continuously". A state-store engine that is run every five minutes from CI will fight with auto-scaling, patching, or another controller mutating the same attributes, producing a perpetual plan diff known as **configuration drift ping-pong**. Do not schedule a batch reconciler faster than the resources it owns actually change.

## 3. General-purpose-language IaC: Pulumi and the CDK family

Pulumi expresses desired state in general-purpose languages such as TypeScript, Python, Go, C#, and Java, executing the program to build a resource graph and then reconciling that graph against a state backend [15]. This gives teams real package managers, real type systems, and unit-testing ergonomics, at the cost of making infrastructure a Turing-complete program whose plan can depend on arbitrary runtime control flow.

This trade-off is well documented in the IaC reliability literature: general-purpose languages raise abstraction power but weaken static analyzability, because a conditional `if` around a resource declaration can make the desired state depend on data unavailable until execution [5], [9]. Terraform's declarative HCL deliberately forbids arbitrary loops with side effects so that the plan graph is a pure function of configuration, variables, and state. That purity is what makes static policy engines and plan review tractable.

The CDK family branches further. AWS CDK synthesizes CloudFormation templates, Azure's CDK for Terraform and Terraform CDK (`cdktf`) synthesize Terraform JSON, and Pulumi's own engine is its own reconciler. Note that **CDKTF was deprecated by HashiCorp in late 2025**, so new multi-cloud projects should treat CDKTF as legacy and choose either native HCL, Pulumi, or a supported cloud SDK. A minimal Pulumi program shows the flavor clearly:

```typescript
// Pulumi in TypeScript: a resource graph built by imperative code
import * as azure from "@pulumi/azure-native";
import * as pulumi from "@pulumi/pulumi";

const rg = new azure.resources.ResourceGroup("app-rg", {
  resourceGroupName: "rg-app-prod-euwe",
  location: "westeurope",
  tags: { environment: "prod", managedBy: "pulumi" },
});

export const resourceGroupId = rg.id;
```

**Bad:** Using general-purpose language freedom to call live APIs at preview time and generate a different number of resources on every run, destroying predictability.

**Good:** Keeping Pulumi programs pure — no network calls during preview, no random resource counts, explicit configuration objects — so `pulumi preview` matches `pulumi up`.

> [!important] Portability versus Day-0 coverage
> Multi-cloud portability is mostly a myth at the provider-argument layer. Pulumi and Terraform both expose cloud APIs almost verbatim, so a Pulumi program for Azure will not run on AWS without rewriting resource types and arguments. Portability lives at the **orchestration and workflow layer** (shared CI, policy, and module conventions), not in the resource syntax itself.

## 4. Kubernetes continuous reconciliation: Crossplane

Crossplane inverts the Terraform model. Instead of a CLI computing a plan against a local state file, Crossplane installs Custom Resource Definitions (CRDs) into a Kubernetes cluster and runs controllers that watch those resources continuously against etcd [16]. Platform teams define a **CompositeResourceDefinition (XRD)** to publish a new API kind, a **Composition** to express how that kind maps onto cloud resources, and a **Provider** to supply the managed resource controllers that call AWS, Azure, or GCP APIs.

The reconciliation loop is level-triggered rather than edge-triggered: the controller compares the desired spec in etcd with the observed external state on every watch event and resync, and drives the difference toward zero. This is the same control-loop pattern that Kubernetes uses for pods and deployments [4]. The consequence is that drift heal latency is bounded by the controller resync and API rate limits rather than by a pipeline schedule, and that the cluster's etcd becomes the source of truth for the desired state of fragmented cloud resources.

```yaml
# Crossplane: a platform API (XRD) composed of cloud managed resources
apiVersion: platform.example.io/v1alpha1
kind: CompositePostgres
metadata:
  name: orders-db
spec:
  compositionRef:
    name: azure-postgres
  parameters:
    storageGB: 128
    location: westeurope
---
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: azure-postgres
spec:
  compositeTypeRef:
    apiVersion: platform.example.io/v1alpha1
    kind: CompositePostgres
  resources:
    - name: flexibleServer
      base:
        apiVersion: dbforpostgresql.azure.upbound.io/v1beta1
        kind: FlexibleServer
        spec:
          forProvider:
            location: westeurope
            skuName: GP_Standard_D4ds_v5
            storageMb: 131072
      patches:
        - type: FromCompositeFieldPath
          fromFieldPath: spec.parameters.storageGB
          toFieldPath: spec.forProvider.storageMb
          transforms:
            - type: math
              math:
                multiply: 1024
```

Crossplane's strengths are continuous drift correction, self-service platform APIs, and a single Kubernetes-native control surface. Its costs are a heavyweight etcd dependency, degraded behavior if the control plane cluster is unavailable, and a provider coverage lag behind Terraform's registry because each managed resource must be generated and maintained. It is a poor fit for bootstrapping the cluster it lives in, since a controller cannot provision the etcd it depends on.

> [!question]- Think first: Why is Crossplane a poor choice for provisioning the Kubernetes cluster itself, but an excellent choice for provisioning databases inside that cluster's namespace model?
> **Solution:** Crossplane controllers run inside the cluster and persist desired state in that cluster's etcd, so they cannot create the cluster whose etcd they need. Once the cluster exists, however, Crossplane excels at continuously reconciling namespaced resources and can continuously heal database drift without waiting for a pipeline.

## 5. Cloud-native template engines: Bicep and the provider DSLs

Azure Bicep is a domain-specific language that compiles to ARM JSON templates and is deployed by Azure Resource Manager [17]. It has first-class Azure syntax, no separate state file because ARM tracks deployments and resources itself, and immediate access to new Azure features on the day they ship. AWS CloudFormation and GCP's Config Connector occupy analogous positions in their clouds: provider-native, high Day-0 coverage, deeply integrated with native IAM and policy, and structurally tied to one cloud.

```bicep
// Bicep: declarative, no separate state, native Azure deployment
param location string = resourceGroup().location
param serverName string
@secure()
param adminPassword string

resource pg 'Microsoft.DBforPostgreSQL/flexibleServers@2023-12-01-preview' = {
  name: serverName
  location: location
  sku: {
    name: 'GP_Standard_D4ds_v5'
    tier: 'GeneralPurpose'
  }
  properties: {
    version: '16'
    administratorLogin: 'pgadmin'
    administratorLoginPassword: adminPassword
    storage: {
      storageSizeGB: 128
    }
  }
}
```

The trade-off is clear. Bicep's deployment history and resource tracking give you drift detection and what-if analysis without the operational burden of a remote state file, but the state is opaque, the language has no multi-cloud abstractions, and cross-cloud policy and module reuse become bespoke. Most organizations therefore standardize on Bicep *per Azure landing zone* and on Terraform or Crossplane for the multi-cloud and cross-provider layer, rather than trying to force one DSL to cover every cloud.

## 6. Configuration management and image baking: Ansible and Packer

Ansible is a procedural configuration-management tool that connects over SSH or WinRM and executes ordered tasks [18]. Its idempotence is **task-level**, not graph-level: an individual module such as `package` or `service` checks current state before acting, but the playbook author controls order, and a poorly written `shell` task runs every time. Security-smell research on Ansible and Chef scripts finds recurring issues with unpinned downloads, plaintext secrets, and non-idempotent shell invocations [8], which is a direct consequence of procedural freedom.

Packer occupies a complementary role: it bakes an immutable machine image by running provisioners (often Ansible) during an image build, producing an artifact with a versioned identifier that is then rolled out declaratively. The modern pattern treats **image baking as build-time**, **configuration management as in-image convergence**, and **infrastructure provisioning as a declarative reconciler**. Ansible is an excellent fit for host-level configuration, network appliance automation, and ad-hoc operations; it is a poor fit for long-lived cloud resource graphs, which is why the hybrid pattern uses it inside Packer rather than as the network's source of truth.

```yaml
# Ansible: idempotent host configuration inside a Packer image build
- name: Configure baseline host
  hosts: all
  become: true
  tasks:
    - name: Ensure chrony is installed
      ansible.builtin.package:
        name: chrony
        state: present
    - name: Ensure chrony is enabled and running
      ansible.builtin.service:
        name: chrony
        state: started
        enabled: true
```

> [!tip] Expert corner
> Never use Ansible `shell:` for state that a declarative module can express. Every `shell` task moves your playbook from idempotent convergence to imperative guesswork, and it is the single most common source of non-idempotent Configuration Management defects found in empirical IaC studies [3], [8].

## 7. Decision matrix across eight production tools

The next table condenses the taxonomy into an engineering decision matrix. Read it as a set of default trade-offs, not absolute rules, because organizational context (existing skills, cloud strategy, compliance) shifts weights.

*Table 3: Full eight-tool decision matrix for infrastructure and configuration tooling.*

| Tool | Primary paradigm | Desired-state store | Drift healing | Multi-cloud | Day-0 cloud coverage | Escape hatch | Typical best fit |
|---|---|---|---|---|---|---|---|
| Terraform | Declarative push-reconciliation | Remote state file | On `plan`/`apply` | High via providers | High, provider lag weeks | `azapi_resource`, custom providers | Multi-cloud infrastructure graphs |
| OpenTofu | Declarative push-reconciliation | Remote state file with optional client encryption | On `plan`/`apply` | High via providers | High, mirrors Terraform registry | Same as Terraform plus encryption | License-sensitive multi-cloud estates |
| Pulumi | General-purpose language IaC | Pulumi state backend | On `pulumi up` | High via providers | High, SDK-generated | Native SDKs inside the program | Developer-heavy teams wanting typed languages |
| Crossplane | Kubernetes continuous reconciliation | Kubernetes etcd CRDs | Continuous controller loop | High via providers | Medium, lags Terraform | Raw managed resources, provider config | In-cluster self-service platform APIs |
| Argo CD / Flux | GitOps continuous reconciliation | Git repository plus etcd | Continuous controller loop | Not applicable (Kubernetes) | Full for Kubernetes objects | Kustomize patches, Helm values | Workload delivery inside clusters |
| Azure Bicep | Cloud-native template engine | ARM deployment records | On deployment or what-if | None | Day-0 Azure native | ARM JSON escape hatch | Azure-only landing zones |
| AWS CloudFormation | Cloud-native template engine | Stack records | On deployment or drift detection | None | Day-0 AWS native | Custom resources, CDK synthesis | AWS-only estates |
| Ansible | Configuration management | Implicit host state | On playbook run | High for hosts | Via modules, not resource graphs | `shell`, `command`, `raw` | Host configuration and image baking |
| Packer | Image baking | Built image artifact | Rebuild on change | High for image targets | Image formats across clouds | Custom provisioners and plugins | Immutable base machine images |

*Table 4: Consistency, latency, and blast-radius comparison across the three reconciliation archetypes.*

| Archetype | Consistency model | Typical drift-detection bound | Concurrency primitive | Primary blast radius |
|---|---|---|---|---|
| Batch state-store engine | Compare-and-swap on state lock | Pipeline interval plus plan time | State lock via backend lease | Whole root module if applied unchecked |
| Continuous Kubernetes controller | Lease and raft-backed etcd writes | Controller resync plus reconcile time | etcd optimistic concurrency | Single cluster, scoped by namespaces |
| Imperative host runner | Per-host task exit status | Next playbook execution | None; orchestration serialization | Hosts targeted by the play inventory |

The blast-radius column is where most production incidents originate. A single Terraform root that spans networking, identity, and data platforms creates a large coupled failure domain, whereas Crossplane Compositions and GitOps applications scope reconciliation to individual resources and namespaces. Neither is universally safer: a badly scoped Crossplane provider has cluster-wide API credentials, and a badly scoped Terraform module can delete a production database in one apply.

> [!question]- Think first: A platform team wants a self-service database API for application teams, continuous drift correction, and no ticket queue for every schema change. Which archetype fits the request, and what must still be owned by a batch reconciler?
> **Solution:** A continuous Kubernetes control-plane reconciler such as Crossplane fits the self-service and drift-healing requirements. The batch reconciler (Terraform) still owns the cluster bootstrap, networking, subscription-level identity, and any resource that must exist before the controller runs.

## 8. Hybrid coexistence architecture

In practice the winning architecture is not a single tool but a **layered ownership boundary**. Figure 1 shows the reference layering used by most mature cloud platforms in 2026:

```mermaid
flowchart TD
    subgraph Layer1["Layer 1: Cloud landing zone (Terraform or OpenTofu)"]
        A["Subscriptions, management groups, networking, IAM"]
        B["AKS or EKS cluster plus managed data services"]
    end
    subgraph Layer2["Layer 2: In-cluster control plane (Crossplane and Argo CD)"]
        C["Crossplane XRDs and Compositions"]
        D["Argo CD applications for workloads"]
    end
    subgraph Layer3["Layer 3: Machine image supply chain (Packer and Ansible)"]
        E["Packer image build with Ansible provisioners"]
        F["Container and node image registry"]
    end
    A --> B
    B --> C
    B --> D
    E --> F
    F --> B
    C --> G["Cloud APIs outside the cluster"]
    D --> H["Kubernetes namespaces inside the cluster"]
```

*Figure 1: Layered hybrid ownership from cloud landing zone through in-cluster reconciliation to the image supply chain.*

The interface between Layer 1 and Layer 2 is the sharpest boundary. Terraform creates the cluster, installs Crossplane and Argo CD via Helm or manifests, and then **hands off**: it does not attempt to manage the objects those controllers own. The contract is expressed as cluster credentials and a Kubernetes context, not as a shared state file.

```hcl
# Terraform provisions the cluster and hands operational ownership inward
resource "azurerm_kubernetes_cluster" "platform" {
  name                = "aks-platform-prod-euwe"
  location            = azurerm_resource_group.platform.location
  resource_group_name = azurerm_resource_group.platform.name
  dns_prefix          = "aks-platform-prod"
  kubernetes_version  = "1.33.0"

  default_node_pool {
    name       = "system"
    node_count = 3
    vm_size    = "Standard_D4ds_v5"
  }

  identity {
    type = "SystemAssigned"
  }

  oidc_issuer_enabled       = true
  workload_identity_enabled = true
}

# Handoff: the Kubernetes and Helm providers target the cluster
# so in-cluster controllers, not Terraform, own subsequent objects.
provider "kubernetes" {
  host                   = azurerm_kubernetes_cluster.platform.kube_config[0].host
  client_certificate     = base64decode(azurerm_kubernetes_cluster.platform.kube_config[0].client_certificate)
  client_key             = base64decode(azurerm_kubernetes_cluster.platform.kube_config[0].client_key)
  cluster_ca_certificate = base64decode(azurerm_kubernetes_cluster.platform.kube_config[0].cluster_ca_certificate)
}
```

The anti-pattern this boundary prevents is one of the most common in platform engineering. Teams start by provisioning a cluster with Terraform, then add Kubernetes manifests into the same configuration because it is convenient, and within a year the root contains hundreds of objects whose lifecycle, scaling, and rollbacks are handled by a batch reconciler that was never designed for that frequency.

**Bad:** Managing 500 Kubernetes manifests — deployments, config maps, horizontal pod autoscalers, service mesh policies — as `kubernetes_manifest` resources inside a single Terraform root applied from a pipeline on every merge.

**Good:** Terraform provisions the cluster and installs the GitOps controller; Argo CD reconciles the 500 manifests from Git continuously, and Crossplane owns the cloud resources those applications request through custom resources.

```mermaid
sequenceDiagram
    participant Eng as Platform engineer
    participant Git as Git repository
    participant TF as Terraform CI pipeline
    participant Cloud as Cloud API
    participant K8s as Kubernetes etcd
    participant XP as Crossplane controller
    Eng->>Git: Open pull request with HCL change
    Git->>TF: Trigger plan on merge
    TF->>Cloud: Reconcile landing zone and cluster resources
    TF->>K8s: Install controllers and hand-off contracts
    Eng->>Git: Commit application or database custom resource
    Git->>K8s: Argo CD applies desired state
    K8s->>XP: Watch custom resource event
    XP->>Cloud: Reconcile managed resource continuously
```

*Figure 2: Sequence of a hybrid change from pull request through batch provisioning and continuous in-cluster reconciliation.*

## 9. Choosing boundaries with explicit decision criteria

Four criteria resolve almost every tool-selection debate: **lifetime**, **change frequency**, **concurrency**, and **failure domain**. Long-lived, rarely changing resources with cross-service dependencies belong in a batch state-store engine. High-frequency, namespaced, or self-service resources belong in a continuous control plane. Host-level configuration belongs in an image build or configuration-management run. Cloud-native single-cloud landing zones may reasonably choose Bicep or CloudFormation for Day-0 coverage.

*Table 5: Boundary selection heuristic mapped to resource classes.*

| Resource class | Lifetime | Change frequency | Recommended paradigm | Rationale |
|---|---|---|---|---|
| Subscriptions, management groups, networking | Years | Rare | Terraform or OpenTofu | Cross-service graph, plan review, low churn |
| Kubernetes cluster and node pools | Years | Quarterly | Terraform or OpenTofu | Infrastructure lifecycle precedes controllers |
| Namespaced applications and policies | Months | Daily or hourly | Argo CD or Flux | Continuous GitOps reconciliation |
| Self-service databases and queues | Weeks to years | On demand | Crossplane | Continuous drift healing, namespace-scoped API |
| Base operating system images | Months | Monthly patching | Packer with Ansible | Immutable artifact, reproducible build |
| Legacy host configuration | Years | Occasional | Ansible | Procedural fit for stateful hosts |

The decision also carries an organizational cost that is often underestimated. Each additional engine adds a supply chain to pin, a policy language to integrate, and an on-call runbook to maintain. The IaC adoption study [6] found that tool sprawl correlates with maintenance friction, so the smallest number of paradigms that cleanly covers the boundary is usually the strongest architecture.

> [!question]- Think first: Your organization already uses Terraform for Azure, and a new team proposes adding Pulumi for the same landing zone because "TypeScript is nicer". What three questions should the architecture review ask?
> **Solution:** Ask (1) what boundary the new tool owns that Terraform cannot express, (2) who maintains the second supply chain, policy integration, and state backend, and (3) whether the team is willing to own the migration cost for existing modules. If the answers reduce to developer preference without a distinct boundary, reject the addition.

The final guardrail is attribute-level ownership. Even a well-chosen boundary fails in practice if two engines are allowed to write the same field, so the contract between layers should name the owning engine for each resource class and each mutable attribute.

> [!warning] Production / Exam trap
> Do not let two engines own the same attribute of the same resource. If Terraform and Crossplane both manage the `sku` of a database, they will reconcile toward different values forever, burning API quota and generating alerts. Ownership must be exclusive per attribute, documented as a contract between layers.

## Key takeaways

- IaC tools differ by desired-state store, reconciliation trigger, and execution model, not by whether they are "declarative".
- Terraform and OpenTofu are batch reconcilers whose drift-detection latency is bounded by the pipeline interval; Crossplane is a continuous controller bounded by resync and reconcile time.
- State files are identity caches that require locking and versioning; losing state forces imports rather than destroying resources.
- General-purpose-language IaC such as Pulumi increases abstraction power while reducing static analyzability relative to HCL.
- Bicep, CloudFormation, and Config Connector maximize Day-0 cloud coverage at the cost of multi-cloud portability.
- Ansible is idempotent only at the module level, and Packer turns configuration management into an immutable image artifact.
- Hybrid architectures succeed when ownership boundaries are exclusive: Terraform provisions the cluster, GitOps and Crossplane reconcile inside it, and Packer bakes the nodes.
- Every additional reconciliation engine adds a supply chain and on-call surface, so choose the minimum set of paradigms that respects the lifetime and change-frequency boundaries.

## Chapter exam

**Question 1 (architecture).** A platform has a Terraform pipeline that runs nightly and detects drift up to 24 hours late. The security team wants drift healed in under five minutes for network policies inside Kubernetes. What architectural change satisfies the requirement without rewriting the landing zone?

> [!success]- Show solution
> **Answer:** Keep Terraform for the landing zone and cluster, and move the fast-changing network policies into a continuous in-cluster controller such as Crossplane or a GitOps controller reconciled by Argo CD or Flux.
>
> **Why:** Detection latency for a batch engine is lower-bounded by the apply interval, so no Terraform tuning reaches sub-five-minute healing without destabilizing the infrastructure graph. Continuous controllers are built for that bound.

**Question 2 (code).** The following Terraform configuration fails to converge because a pipeline edits the same database SKU that a Crossplane Composition sets. Diagnose the root cause and propose the contract fix.

```hcl
resource "azurerm_postgresql_flexible_server" "db" {
  name                = "pg-orders-prod"
  resource_group_name = azurerm_resource_group.app.name
  location            = azurerm_resource_group.app.location
  sku_name            = "B_Standard_B1ms"
}
```

> [!success]- Show solution
> **Answer:** Two engines own the `sku_name` attribute and reconcile toward different values forever. Assign ownership of the database entirely to Crossplane, remove the resource from Terraform state with `terraform state rm`, and document the boundary.
>
> **Why:** Exclusive ownership per resource and attribute is the invariant that prevents ping-pong reconciliation and API quota exhaustion.

**Question 3 (comparison).** Explain why Bicep can perform drift detection without a state file while Terraform cannot.

> [!success]- Show solution
> **Answer:** Bicep compiles to ARM templates and Azure Resource Manager tracks deployments and resource relationships natively, whereas Terraform is cloud-agnostic and must record address-to-ID mappings itself in a remote state file.
>
> **Why:** The state file is the price Terraform pays for multi-cloud generality; ARM's native deployment history is the benefit Bicep receives for being single-cloud.

**Question 4 (idempotence).** An Ansible playbook runs a `ansible.builtin.shell` task that appends a line to `/etc/sysctl.conf`. On the second run the file has duplicate lines. Which property failed and how do you fix it?

> [!success]- Show solution
> **Answer:** Task-level idempotence failed because `shell` executes unconditionally. Replace it with `ansible.builtin.lineinfile` with a unique `regexp`, which checks the file before mutating it.
>
> **Why:** Ansible modules implement check-before-act semantics, but arbitrary shell commands bypass them, which is a recurring non-idempotence defect in configuration-management repositories.

**Question 5 (Pulumi).** A Pulumi program fetches the latest AMI ID from a live API during `pulumi preview`. Occasionally `preview` shows a resource replacement that `up` does not. What is the root cause and the fix?

> [!success]- Show solution
> **Answer:** The program is impure: it depends on live network state at preview time, so the desired state differs between runs. Pin the image ID as a configuration value or use a deterministic data lookup with recorded state.
>
> **Why:** General-purpose-language IaC turns infrastructure into a program, and deterministic preview requires that program output be a pure function of inputs and state.

**Question 6 (state).** A Terraform backend bucket is accidentally deleted and restored from an older backup. Resources created in the last week are missing from state. What happens on the next apply, and how do you recover safely?

> [!success]- Show solution
> **Answer:** Terraform plans to create duplicate copies of the missing resources. Recover by importing the missing resources with `terraform import` or generated configuration before running apply, then verify the plan is a no-op.
>
> **Why:** State is a mapping cache, so a stale state does not delete cloud resources but does cause attempted duplicate creation and potential name collisions.

**Question 7 (boundary design).** Justify why Packer and Ansible are better combined for node image creation than using Ansible as the sole tool to configure production nodes after deployment.

> [!success]- Show solution
> **Answer:** Packer bakes Ansible-provisioned configuration into an immutable, versioned image, so nodes boot converged and rollbacks are image rollbacks. Running Ansible on live production nodes is procedural, drift-prone, and lacks a declarative desired-state record.
>
> **Why:** Immutable image baking moves configuration convergence to build time and leaves a verifiable artifact, which is more reproducible than repeated in-place playbook execution.

Pass bar: answer at least 6 of 7 correctly and explain each mechanism before checking the solution. Track your score in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

[1] Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age.* O'Reilly Media.

[2] A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). *A Systematic Mapping Study of Infrastructure as Code Research.* Information and Software Technology. https://arxiv.org/abs/1807.04872

[3] W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19

[4] B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016). *Borg, Omega, and Kubernetes.* Communications of the ACM 59(5), 50–57. https://doi.org/10.1145/2890784

[5] D. Sokolowski and G. Salvaneschi (2023). *Towards Reliable Infrastructure as Code.* IEEE ICSA-C 2023. https://doi.org/10.1109/ICSA-C57050.2023.00072

[6] M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE ICSME 2019. https://doi.org/10.1109/ICSME.2019.00092

[7] R. Opdebeeck, A. Zerouali, and C. De Roover (2023). *Infrastructure-as-Code Ecosystems.* Software Ecosystems (Springer). https://doi.org/10.1007/978-3-031-36060-2_9

[8] A. Rahman, M. R. Rahman, C. Parnin, and L. Williams (2021). *Security Smells in Ansible and Chef Scripts: A Replication Study.* IEEE Security & Privacy. https://doi.org/10.1109/MSEC.2021.3065190

[9] D. Sokolowski, P. Weisenburger, and G. Salvaneschi (2023). *Decentralizing Infrastructure as Code.* IEEE Software. https://doi.org/10.1109/MS.2022.3192968

[10] R. Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications.

[11] Y. Brikman (2022). *Terraform: Up and Running*, 3rd ed. O'Reilly Media.

[12] F. Beetz and H. Harrer (2022). *GitOps: The Evolution of DevOps?* IEEE Software 39(4), 70–75. https://doi.org/10.1109/MS.2021.3119106

[13] HashiCorp Terraform Documentation. https://developer.hashicorp.com/terraform/docs

[14] OpenTofu Documentation. https://opentofu.org/docs/

[15] Pulumi Documentation. https://www.pulumi.com/docs/

[16] Crossplane Documentation. https://docs.crossplane.io/

[17] Azure Bicep Documentation. https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/

[18] Ansible Documentation. https://docs.ansible.com/

**Next chapter:** [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources|01 — HCL blocks, resources, and data sources]] moves from ecosystem boundaries into the concrete HCL2 syntax you will use to express Terraform and OpenTofu configurations.
