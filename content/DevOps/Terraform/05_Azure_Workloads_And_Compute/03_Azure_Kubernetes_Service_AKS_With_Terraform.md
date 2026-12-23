---
tags: [terraform, azure, aks, kubernetes, acr, workload-identity, devops, learning]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Mark Tinderholt, Mastering Terraform, Ch. 5 and Ch. 11, pp. 314-335"
  - "Robert Hafner, Terraform in Depth, Ch. 10"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 7"
  - "Burns, Grant, Oppenheimer, Brewer, and Wilkes (2016), Borg, Omega, and Kubernetes, Communications of the ACM 59(5) — DOI: https://doi.org/10.1145/2890784"
  - "Beetz and Harrer (2021), GitOps: The Evolution of DevOps?, IEEE Software — DOI: https://doi.org/10.1109/MS.2021.3119106"
  - "Rose, Borchert, Mitchell, and Connelly (2020), Zero Trust Architecture (NIST SP 800-207) — DOI: https://doi.org/10.6028/NIST.SP.800-207"
  - "Rahman, Parnin, and Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, IEEE/ACM ICSE 2019 — DOI: https://doi.org/10.1109/ICSE.2019.00033"
---

# 19. Azure Kubernetes Service (AKS) with Terraform

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Azure workloads and compute]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners|Azure VMs, VMSS, Packer, and provisioners]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|Azure serverless, App Service, and zero downtime]]

> [!abstract] Abstract
> Azure Kubernetes Service separates a managed control plane from customer-owned node pools, network integration, identities, and registry access, which makes the division of responsibility between Terraform and Kubernetes tooling an architectural decision rather than a tooling preference. This note formalizes the control-plane reconciliation loop, registry authorization, identity federation, secret delivery through the CSI driver, and the two-root layering pattern that resolves plan-time cluster reachability [1]. Foundational orchestration research describes Kubernetes as a declarative reconciler that continuously drives observed state toward desired state, while GitOps studies extend that reconciliation model to the delivery pipeline [1][2]. The thesis is that Terraform owns the cluster and its Azure identity wiring, while Helm, kubectl, or Argo CD own application deployments inside the cluster.

**In one sentence:** Terraform provisions the AKS cluster, its node pools, its registry, and its cloud identity glue in one root, and a second root then reads that cluster through a data source to configure only the Kubernetes-side bindings your workloads need.

**Thesis.** Terraform owns the cluster and the Azure identity wiring, while Helm, kubectl, or Argo CD own application deployments inside the cluster.

Figure 1 shows the AKS control-plane reconciliation and identity wiring.

```mermaid
flowchart TD
    Desired["Desired spec: Terraform root one + Git manifests"]
    API["AKS API server (managed control plane)"]
    Reconcile["Controllers reconcile observed to desired state"]
    Pools["Node pools: systempool + workloadpool (zones 1-3)"]
    Pods["Pods scheduled with tolerations and labels"]
    ACR["Azure Container Registry (Premium, zone redundant)"]
    OIDC["OIDC issuer + federated identity credential"]
    Entra["Microsoft Entra ID"]
    KV["Azure Key Vault"]
    Desired --> API
    API --> Reconcile
    Reconcile --> Pools
    Pools --> Pods
    ACR -->|"kubelet identity pulls with AcrPull"| Pools
    Pods -->|"projected service-account token"| OIDC
    OIDC --> Entra
    Entra -->|"managed identity token"| Pods
    Pods -->|"CSI driver fetches secrets"| KV
```

*Figure 1: AKS control-plane reconciliation and Azure identity wiring. Terraform declares the cluster, node pools, registry, and federation objects; the managed control plane then reconciles pods, while kubelet and workload identities authorize image pulls and secret reads [1].*

> [!info] New to Kubernetes?
> Think of AKS as a managed hotel for containers. Azure runs the control plane desk, the elevators, and the building systems, while node pools are the floors that hold your containers, called pods. You still decide how many floors to rent, which guests may enter, and how your own furniture is arranged in each room.

## 1. What AKS manages and what you still declare

Azure Kubernetes Service (AKS) is a managed Kubernetes control plane running on Azure virtual machines organized into node pools. Azure operates the API server, scheduler, and etcd-backed control components, and you declare the node pools, networking, identities, and registry access that surround them. Mastering Terraform Ch. 11 follows the same autonomous-vehicle platform from the previous note, now hosted as container images instead of baked VM images.

Burns et al. [1] describe the lineage from Borg and Omega to Kubernetes as a control loop in which a central API stores declarative desired state and independent controllers continuously reconcile observed state toward it:

$$S_{t+1} = R(S_t, D), \qquad S^{*} = R(S^{*}, D)$$

where $S_t$ is the observed cluster state at step $t$, $D$ is the declared desired specification, $R$ is the reconciliation operator composed from scheduler and controller loops, and $S^{*}$ is the converged state where observed and desired state agree. This loop is why Terraform should declare the platform and workload manifests declare application intent, rather than either tool scripting imperative steps against the other.

Three facts shape every Terraform decision in this note. First, deployment order flips compared with virtual machines, because Terraform creates the empty cluster before any container image runs in it. Second, AKS creates a second resource group for its internal resources, so you must name that group deliberately. Third, pod networking and identity need explicit Azure wiring, because a pod is not a VM with a managed identity attached.

The book chooses the Kubenet overlay network for its worked examples. Kubenet gives pods their own overlay network, so pod-to-pod security needs Kubernetes NetworkPolicies, because network security groups only govern the node network. Azure CNI instead assigns pods addresses from the virtual network, which changes your subnet sizing and your IP planning, so choose the mode before you size subnets.

Subnet capacity under Azure CNI must cover nodes, pods, and Azure's reserved addresses:

$$|H(p)| = 2^{32-p} - 5 \ \ge\ N_{\text{nodes}} + P_{\text{pods}} + N_{\text{reserve}}$$

where $p$ is the subnet prefix length, $|H(p)|$ is the usable address count, $N_{\text{nodes}}$ is the maximum node count, $P_{\text{pods}}$ is the maximum concurrent pod count that receives VNet addresses, and $N_{\text{reserve}}$ covers temporary upgrade surge nodes and platform addresses. This inequality is the reason a `/24` chosen for a "250 pod" cluster fails once node addresses and surge capacity are counted.

Subnets follow infrastructure boundaries in AKS, not application boundaries. One subnet for all node pools is the simplest start, but it limits scale and isolation as workloads grow. Segment subnets per node pool or workload class when isolation matters, and size them for the node and pod growth you actually expect.

> [!question]- Think first: A team sizes one `/24` subnet for all AKS node pools using Azure CNI, expecting 250 pods. What did they forget, and how does Kubenet differ?
> **Solution:** With Azure CNI, every pod consumes a real VNet address, so nodes plus pods quickly exhaust a `/24`; size subnets for both projected node and pod growth, or segment per node pool. Kubenet uses an overlay for pods and only assigns node addresses from the VNet, so NSGs cover nodes only and pod-to-pod security requires Kubernetes NetworkPolicies.

## 2. Azure Container Registry on the Premium tier

Container images need a private home, and Azure Container Registry (ACR) is that home. Mastering Ch. 11 provisions a Premium registry with zone redundancy enabled, because Premium is the tier that supports the replication and networking features a production cluster expects. The registry you create here is also a security boundary, so decide early whether teams share one registry or each team owns an isolated registry.

```hcl
resource "azurerm_container_registry" "main" {
  name                    = replace("acr${var.application_name}${var.environment_name}", "-", "")
  resource_group_name     = azurerm_resource_group.main.name
  location                = azurerm_resource_group.main.location
  sku                     = "Premium"
  admin_enabled           = false
  zone_redundancy_enabled = true

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}
```

The name expression is not decoration. ACR names must be globally unique and alphanumeric only, so the book strips dashes with `replace(..., "-", "")` and builds the name from the application and environment. If that compact name is already taken globally, append a random suffix exactly as you learned for storage accounts in the serverless note.

Access leaves the registry through role assignments, not through the registry admin account. The book grants `AcrPush` to the identity that publishes images from CI, and it grants `AcrPull` to the kubelet identity later in this note, so no shared admin password ever authenticates a production pull.

```hcl
resource "azurerm_role_assignment" "acr_push" {
  count                = length(var.container_registry_pushers)
  scope                = azurerm_container_registry.main.id
  role_definition_name = "AcrPush"
  principal_id         = var.container_registry_pushers[count.index]
}
```

Mastering Ch. 11 deliberately uses `count` for these assignments and says the drop-and-recreate churn is harmless, because role assignments are lightweight. Prefer `for_each` over named pushers in your own modules, but recognize the book's reasoning when you see `count` on permissions rather than on expensive infrastructure.

**Bad:** You enable the ACR admin account, store its password in pipeline secrets, and share it between developers, CI, and the cluster.

**Good:** You disable the admin account, grant `AcrPush` to the CI identity, grant `AcrPull` to the kubelet identity, and let Entra ID authorize every push and pull.

This role-based pattern directly counters two of the security smells cataloged by Rahman et al. [4]: hard-coded credentials and overly permissive access. A disabled admin account removes the shared long-lived secret entirely, and scoped `AcrPush` and `AcrPull` assignments enforce least privilege per principal.

> [!question]- Think first: `azurerm_container_registry` fails validation with a name containing dashes. How does the chapter's expression build a valid name, and why does the registry disable the admin account?
> **Solution:** ACR names must be globally unique and alphanumeric only, so `replace("acr${var.application_name}${var.environment_name}", "-", "")` strips dashes; add a random suffix if the compact name is taken. `admin_enabled = false` forces Entra ID role assignments (`AcrPush` for CI, `AcrPull` for the kubelet identity) instead of a shared admin password.

## 3. The cluster resource and its second resource group

The central resource is `azurerm_kubernetes_cluster`. Set a coherent `dns_prefix` for the API server name, set `node_resource_group` explicitly, and choose the SKU tier deliberately, because `node_resource_group` names the second resource group that AKS creates for load balancers, managed disks, and other internal resources.

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-${var.application_name}-${var.environment_name}"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  dns_prefix          = "${var.application_name}-${var.environment_name}"
  node_resource_group = "${azurerm_resource_group.main.name}-cluster"
  sku_tier            = "Standard"

  default_node_pool {
    name                        = "systempool"
    vm_size                     = var.aks_system_pool.vm_size
    auto_scaling_enabled        = true
    min_count                   = var.aks_system_pool.min_node_count
    max_count                   = var.aks_system_pool.max_node_count
    vnet_subnet_id              = azurerm_subnet.kubernetes.id
    os_disk_type                = "Ephemeral"
    os_disk_size_gb             = 30
    orchestrator_version        = var.aks_orchestration_version
    temporary_name_for_rotation = "tmpsyspool"
    zones                       = ["1", "2", "3"]

    upgrade_settings {
      max_surge = "33%"
    }
  }

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}
```

Every attribute in that block earns its place. `os_disk_type = "Ephemeral"` stores the operating system on VM-local storage for faster node provisioning, at the cost of losing that disk when the VM is deleted, which suits disposable nodes. `temporary_name_for_rotation` supplies the spare pool name Azure needs when it rotates a pool during upgrade, so renaming a pool without it fails.

`zones = ["1", "2", "3"]` applies the same zonal discipline you learned for virtual machines. The trailing `upgrade_settings` block sets `max_surge = "33%"`, which lets Azure add surge nodes during a Kubernetes upgrade so capacity never dips below the running workload while nodes drain and replace.

> [!warning] Production trap
> If you omit `node_resource_group`, AKS invents a name for the internal resource group and your naming, tagging, and cost reports inherit that invention. Worse, teams later delete that group by hand in the portal because it looks unlabeled. Always set `node_resource_group` to a coherent sibling name and tag your expectations accordingly.

## 4. Separate workload node pools with taints

The default node pool hosts Kubernetes system services, and it must exist in every cluster. Production workloads deserve their own pool, declared as a separate `azurerm_kubernetes_cluster_node_pool` with `mode = "User"`, so system components and your applications never compete for the same nodes.

```hcl
resource "azurerm_kubernetes_cluster_node_pool" "workload" {
  name                  = "workloadpool"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.main.id
  vm_size               = var.aks_workload_pool.vm_size
  auto_scaling_enabled  = true
  min_count             = var.aks_workload_pool.min_node_count
  max_count             = var.aks_workload_pool.max_node_count
  vnet_subnet_id        = azurerm_subnet.kubernetes.id
  os_disk_type          = "Ephemeral"
  orchestrator_version  = var.aks_orchestration_version
  mode                  = "User"
  zones                 = ["1", "2", "3"]

  upgrade_settings {
    max_surge = "33%"
  }

  node_labels = {
    role = "workload"
  }

  node_taints = [
    "workload=true:NoSchedule"
  ]
}
```

The taint is the enforcement mechanism. `node_taints = ["workload=true:NoSchedule"]` repels every pod that does not carry the matching toleration, so only deployments that explicitly target the workload pool are scheduled there. Mastering Ch. 11 calls taints a hard recommendation for production and skippable only for tire-kicking, because a noisy workload must never starve the system components that keep the cluster alive.

**Bad:** You run system pods and tenant workloads in the default pool and discover during an incident that a chatty application starved CoreDNS.

**Good:** You taint the user pool with `workload=true:NoSchedule`, add matching tolerations only to workload deployments, and keep system services on their reserved nodes.

For ingress, remember the Azure difference from Mastering Ch. 8. On AWS, the NGINX ingress controller annotates the application load balancer into shape. On Azure, AKS can provision a basic load balancer or an Application Gateway behind `LoadBalancer` services, but when you front NGINX with an Application Gateway you provision the gateway yourself and forward traffic to NGINX yourself, or you adopt the Application Gateway Ingress Controller instead.

> [!question]- Think first: Production workloads run in a `mode = "User"` node pool tainted `workload=true:NoSchedule`. A deployment with no toleration stays `Pending`. What must the deployment add, and why keep a separate user pool at all?
> **Solution:** The deployment must carry a matching toleration for `workload=true:NoSchedule` (and typically a node selector for the `role = workload` label). A separate user pool with taints prevents tenant workloads from starving system components such as CoreDNS on the default pool.

## 5. Three managed identities, three different jobs

AKS confuses beginners because the word identity appears three times with three unrelated meanings. Mastering Ch. 11 separates them cleanly, and you should too, because each identity receives different role assignments and fails in a different way when it is missing.

*Table 1: The three AKS identities and their role assignments.*

| Identity | Where it attaches | Role you grant | Symptom when missing |
|---|---|---|---|
| Control plane identity | The `identity` block on the cluster | `Managed Identity Operator` on the resource group | AKS cannot provision load balancers or manage internal resources |
| Kubelet identity | The `kubelet_identity` block on the cluster | `AcrPull` on the container registry | Nodes start, but image pulls fail with authorization errors |
| Workload identity | A federated credential bound to a pod service account | The workload's own roles, such as Key Vault access | Pods run, but API calls to Azure fail authentication |

Figure 2 separates the three AKS identities and their Azure scopes.

```mermaid
flowchart LR
    CP["Control plane identity"] -->|"Managed Identity Operator on RG"| RG["Cluster resource group"]
    Kubelet["Kubelet identity"] -->|"AcrPull on ACR"| ACR["Container registry"]
    SA["Kubernetes service account (annotated with client ID)"] -->|"projected OIDC token"| Fed["Federated identity credential subject match"]
    Fed --> WI["Workload identity (user-assigned)"]
    WI -->|"Key Vault Secrets User"| KV["Key Vault"]
```

*Figure 2: Separation of the three AKS identities. Control-plane, kubelet, and workload identities authenticate different actors to different Azure scopes, each with its own role assignment and failure symptom.*

### Identity one: the control plane identity

The control plane identity is the user-assigned managed identity that AKS uses to create and manage internal Azure resources. Attach it with the standard `identity` block, then grant it `Managed Identity Operator` scoped to the cluster resource group, exactly as the book does. A system-assigned identity works too, but Azure manages its lifecycle for you, so user-assigned is the deliberate choice when you want Terraform to own the identity.

```hcl
resource "azurerm_user_assigned_identity" "cluster" {
  name                = "id-aks-${var.application_name}-${var.environment_name}"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
}

resource "azurerm_kubernetes_cluster" "main" {
  # ...
  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.cluster.id]
  }
  # ...
}

resource "azurerm_role_assignment" "cluster_identity_operator" {
  scope                = azurerm_resource_group.main.id
  role_definition_name = "Managed Identity Operator"
  principal_id         = azurerm_user_assigned_identity.cluster.principal_id
}
```

### Identity two: the kubelet identity and its attribute mapping

Every node runs a kubelet agent that pulls container images and talks to the API server. That agent needs its own identity, attached through the cluster's `kubelet_identity` block, and that identity needs `AcrPull` on the registry or every pod on the node fails to start.

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  # ...
  kubelet_identity {
    client_id                 = azurerm_user_assigned_identity.cluster_kubelet.client_id
    object_id                 = azurerm_user_assigned_identity.cluster_kubelet.principal_id
    user_assigned_identity_id = azurerm_user_assigned_identity.cluster_kubelet.id
  }
  # ...
}

resource "azurerm_role_assignment" "cluster_kubelet_acr" {
  principal_id         = azurerm_user_assigned_identity.cluster_kubelet.principal_id
  role_definition_name = "AcrPull"
  scope                = azurerm_container_registry.main.id
}
```

> [!warning] Exam trap
> The kubelet block renames the identity outputs. The cluster asks for `client_id`, `object_id`, and `user_assigned_identity_id`, while the user-assigned identity exports `client_id`, `principal_id`, and `id`. Mastering Ch. 11 flags this mismatch explicitly, so map `object_id` to `principal_id` and `user_assigned_identity_id` to `id` or your plan fails on names that look correct.

### Identity three: workload identity for pods

Pods need Entra ID identities without storing credentials in the cluster. AKS Workload Identity provides that bridge through OpenID Connect (OIDC): the cluster issues signed tokens to service accounts, Entra ID exchanges those tokens for a managed identity, and the pod calls Azure APIs with that identity's permissions.

Enable the two cluster switches first, then create a federated identity credential that binds one managed identity to a Kubernetes service account.

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  # ...
  oidc_issuer_enabled       = true
  workload_identity_enabled = true
  # ...
}

resource "azurerm_federated_identity_credential" "main" {
  name                      = azurerm_user_assigned_identity.workload.name
  resource_group_name       = azurerm_resource_group.main.name
  audience                  = ["api://AzureADTokenExchange"]
  issuer                    = azurerm_kubernetes_cluster.main.oidc_issuer_url
  user_assigned_identity_id = azurerm_user_assigned_identity.workload.id
  subject                   = "system:serviceaccount:${var.k8s_namespace}:${var.k8s_service_account_name}"
}
```

Read the subject as an exact address. The string `system:serviceaccount:<namespace>:<service-account>` must match the Kubernetes service account that presents the token, character for character. A renamed namespace or service account silently breaks federation until the credential subject and the pod wiring agree again.

Token exchange succeeds only when every predicate holds simultaneously:

$$\text{valid} \iff \mathrm{iss}(t) = I_{\text{oidc}} \;\wedge\; \mathrm{sub}(t) = \text{system:serviceaccount:}ns:sa \;\wedge\; \mathrm{aud}(t) = \text{api://AzureADTokenExchange}$$

where $t$ is the projected service-account token, $\mathrm{iss}(t)$ is its issuer claim that must equal the cluster's `oidc_issuer_url` $I_{\text{oidc}}$, $\mathrm{sub}(t)$ is the subject claim that must equal the exact namespace-and-service-account string, and $\mathrm{aud}(t)$ is the audience claim. This exact-match predicate is the identity-centric, credential-free access model that Zero Trust Architecture prescribes for service-to-service authentication [3].

Complete the pod side in the Kubernetes root, where two small annotations and labels finish the circuit. The service account carries the managed identity's client ID, and the pod template opts into workload identity and names that service account.

```hcl
resource "kubernetes_service_account" "main" {
  metadata {
    namespace   = var.k8s_namespace
    name        = var.k8s_service_account_name
    annotations = {
      "azure.workload.identity/client-id" = azurerm_user_assigned_identity.workload.client_id
    }
  }
}
```

In your deployment manifest, set the pod label `"azure.workload.identity/use" = "true"` and set `service_account_name` in the pod spec to the account above. Mastering Ch. 11 shows the same three-part pattern on AWS EKS in Ch. 8, where an IAM role, an OIDC provider, and a service account annotation play identical roles.

> [!question]- Think first: The `kubelet_identity` block is written as `object_id = azurerm_user_assigned_identity.cluster_kubelet.object_id`, and plan fails. Which identity attribute does `object_id` map to, and which of the three identities is this?
> **Solution:** The `kubelet_identity` block asks for `client_id`, `object_id`, and `user_assigned_identity_id`, while the user-assigned identity exports `client_id`, `principal_id`, and `id`. So map `object_id = ...principal_id` and `user_assigned_identity_id = ...id`; this is the kubelet identity that needs `AcrPull` on the registry.

## 6. Key Vault secrets through the CSI driver

Secrets management in AKS takes two steps, and neither step puts a secret value into Terraform. Step one enables the Key Vault secrets provider add-on on the cluster with rotation. Step two declares a `SecretProviderClass` in the workload namespace, which tells the Secrets Store CSI driver which Key Vault objects to fetch for the pods that mount it.

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  # ...
  key_vault_secrets_provider {
    secret_rotation_enabled  = true
    secret_rotation_interval = "5m"
  }
  # ...
}
```

The `SecretProviderClass` names objects, never values. Its parameters carry the vault name, tenant ID, and workload identity client ID, while its `objects` list uses `yamlencode` to describe each secret by name and type. The driver then fetches the current value from Key Vault at mount time using workload identity, rotates it on the configured interval, and exposes it to the pod without your manifest or state ever containing the secret.

```hcl
resource "kubernetes_manifest" "secret_provider_class" {
  manifest = {
    apiVersion = "secrets-store.csi.x-k8s.io/v1"
    kind       = "SecretProviderClass"
    metadata = {
      name      = "web-app-secrets"
      namespace = var.k8s_namespace
    }
    spec = {
      provider = "azure"
      parameters = {
        usePodIdentity = "false"
        clientID       = var.service_account_client_id
        keyvaultName   = var.keyvault_name
        tenantId       = var.tenant_id
        cloudName      = ""
        objects        = yamlencode([
          {
            objectName    = "db-admin-password"
            objectType    = "secret"
            objectVersion = ""
          }
        ])
      }
      secretObjects = [
        {
          secretName = "db-admin-password"
          type       = "Opaque"
          data       = [
            {
              key        = "db-admin-password"
              objectName = "db-admin-password"
            }
          ]
        }
      ]
    }
  }
}
```

You avoid storing the secret value in etcd as a hand-written Kubernetes Secret, and you never store the value in Terraform state, because state records only the names and wiring above. Rotation happens without pod outages, because the driver refreshes the mounted secret and your application reads the new value on its own schedule. Grant the workload identity `Key Vault Secrets User` on the vault, or the authenticated driver still receives permission denied.

> [!tip] Expert corner
> Compare this pattern with a plain `azurerm_key_vault_secret` consumed by Terraform. Anything Terraform reads as a value persists in state, so the CSI driver pattern is superior precisely because Terraform handles references while the pod fetches values at runtime through its own identity.

## 7. Two-root layering reads the cluster back with a data source

One Terraform root cannot cleanly do both halves of this design. The `kubernetes` and `helm` providers need a reachable cluster at plan time, but the cluster does not exist until the `azurerm` root applies. Mastering Ch. 11 solves the deadlock with two roots and a data source bridge, and the same shape serves multi-provider designs in Brikman Ch. 7.

Figure 3 diagrams the two-root AKS layering.

```mermaid
flowchart LR
    A["Root 1: azurerm infrastructure"] --> B["ACR, AKS, identities, VNet"]
    B --> C["data azurerm_kubernetes_cluster"]
    C --> D["Root 2: kubernetes and helm providers"]
    D --> E["Service account and federation binding"]
    D --> F["SecretProviderClass and ConfigMaps"]
    E --> G["Pods use workload identity"]
    F --> G
```

*Figure 3: Two-root AKS layering. Root one provisions Azure infrastructure and completes apply; root two reads the live cluster through a data source and manages only cloud-coupled in-cluster bindings.*

Root one owns Azure resources and applies first. Root two contains no `azurerm` resources at all, only data sources that read root one's outputs by name, so it can plan against a cluster that already exists. Brikman Ch. 7 frames this as composing different providers at the root, where `azurerm` provisions the platform and `kubernetes` or `helm` configures what runs on it.

```hcl
data "azurerm_kubernetes_cluster" "main" {
  name                = var.kubernetes_cluster_name
  resource_group_name = var.resource_group_name
}

provider "kubernetes" {
  host                   = data.azurerm_kubernetes_cluster.main.kube_admin_config[0].host
  client_key             = base64decode(data.azurerm_kubernetes_cluster.main.kube_admin_config[0].client_key)
  client_certificate     = base64decode(data.azurerm_kubernetes_cluster.main.kube_admin_config[0].client_certificate)
  cluster_ca_certificate = base64decode(data.azurerm_kubernetes_cluster.main.kube_admin_config[0].cluster_ca_certificate)
}
```

The data source must use the real cluster name and resource group, normally passed as variables from root one's outputs or from CI. The three `base64decode` calls exist because the admin kubeconfig fields arrive base64-encoded, and the provider expects decoded PEM material for the client key, client certificate, and cluster CA.

### Resolve the Mastering versus Hafner boundary

Mastering Ch. 5 and Ch. 11 use the `kubernetes` provider for cloud-coupled glue, while Hafner Ch. 10 warns that managing workloads on Kubernetes with Terraform stacks an abstraction on an abstraction. Both positions are correct at different layers, and the two-root design is where they meet.

*Table 2: Ownership boundaries across the AKS delivery stack.*

| Layer | Owner | Examples |
|---|---|---|
| Cloud infrastructure | Terraform `azurerm` root | VNet, ACR, AKS cluster, node pools, managed identities, RBAC |
| Cloud identity glue | Terraform `kubernetes` root, narrowly | Service account annotation, federated credential subject, `SecretProviderClass`, ConfigMaps built from outputs |
| Application deployment | Helm, kubectl, or Argo CD | Deployments, Services, Ingress, HorizontalPodAutoscaler, application ConfigMaps and Secrets |
| Image lifecycle | CI pipeline | Build, tag by version, push to ACR with `AcrPush`, then reference the version as a variable |

Apply the boundary test whenever you reach for a `kubernetes_*` resource. If the resource exists to bind the cluster to Azure identity, networking, or secret storage, Terraform belongs there. If the resource describes your application workload, give it to Helm, kubectl, or Argo CD, where the YAML ecosystem, templating, and progressive delivery tooling already live.

Beetz and Harrer [2] describe GitOps as declarative desired state held in version control with automated reconciliation, which is exactly the mechanism Argo CD applies at the application layer of this boundary. Keeping cluster infrastructure in Terraform while application manifests reconcile through a GitOps controller preserves a single source of truth per layer without forcing one tool to model both layers.

**Bad:** You model every Deployment, Service, and Ingress in HCL across both roots, then debug a rollout through Terraform state, Kubernetes controllers, and Helm values at once.

**Good:** Root one builds the cluster, root two binds identity and secrets, and Argo CD rolls out application manifests that reference image versions produced by CI.

> [!warning] Production trap
> Root two plans against a live cluster, so its provider authentication and network reachability are part of its design. A private cluster that CI cannot reach will plan beautifully in a slide deck and fail in every pipeline run. Decide how the runner reaches the API server before you split the roots, not after the first failed apply.

## Key takeaways

- Provision ACR Premium with `zone_redundancy_enabled = true`, build its alphanumeric name with `replace()`, and authorize pushes and pulls with `AcrPush` and `AcrPull` instead of the admin account.
- Set `node_resource_group` deliberately, because AKS creates a second resource group for internal resources and inherits whatever name you leave unset.
- Configure `default_node_pool` with `os_disk_type = "Ephemeral"`, `temporary_name_for_rotation`, `zones = ["1", "2", "3"]`, and `upgrade_settings { max_surge = "33%" }`.
- Isolate production workloads in a separate `azurerm_kubernetes_cluster_node_pool` with `mode = "User"` and a `node_taints` entry such as `workload=true:NoSchedule`.
- Keep the three identities separate: control plane with `Managed Identity Operator`, kubelet with `AcrPull`, and pods through workload identity federation.
- Map kubelet attributes by their different names: `client_id` to `client_id`, `object_id` to `principal_id`, and `user_assigned_identity_id` to `id`.
- Enable `oidc_issuer_enabled` and `workload_identity_enabled`, create the `azurerm_federated_identity_credential` with the exact service account subject, and annotate the `kubernetes_service_account` with `azure.workload.identity/client-id`.
- Deliver Key Vault values through `key_vault_secrets_provider` and a `SecretProviderClass`, so secret values never enter your manifests or Terraform state.
- Split roots with `data "azurerm_kubernetes_cluster"` and let Terraform own cluster plus cloud glue while Helm, kubectl, or Argo CD own application deployments.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/7** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Your AKS cluster deploys, but load balancers and managed disks appear in a generated `MC_...` resource group with no tags. Which attribute was omitted, and what is the fix?

> [!success]- Show solution
> `node_resource_group` was omitted, so AKS invented a name for the second resource group that holds internal resources. Set `node_resource_group` explicitly beside the cluster resource group so naming, tagging, and cost reporting stay coherent.

### Question 2

Nodes join the cluster, but pods stay in `ImagePullBackOff` with authorization errors pulling from ACR. Which identity and role assignment are missing?

> [!success]- Show solution
> The kubelet identity needs `AcrPull` scoped to the container registry, with `principal_id` set to the kubelet user-assigned identity's `principal_id`. Without that grant, image pulls fail authorization even though nodes are healthy.

### Question 3

Terraform plan fails while defining `kubelet_identity`. You wrote `object_id = azurerm_user_assigned_identity.kubelet.object_id`. What is the correct mapping for all three fields?

> [!success]- Show solution
> Map `client_id = azurerm_user_assigned_identity.kubelet.client_id`, `object_id = azurerm_user_assigned_identity.kubelet.principal_id`, and `user_assigned_identity_id = azurerm_user_assigned_identity.kubelet.id`, because the cluster block renames the identity outputs.

### Question 4

Workload identity is enabled, pods run, and calls to Key Vault fail authentication. Name the pieces that must match for federation to work, plus the RBAC role the workload identity needs.

> [!success]- Show solution
> The `azurerm_federated_identity_credential` subject `system:serviceaccount:<namespace>:<service-account>` must match the Kubernetes service account exactly; the service account needs the `azure.workload.identity/client-id` annotation with the identity's client ID; the pod needs the `azure.workload.identity/use = "true"` label and matching `service_account_name`; and the workload identity needs `Key Vault Secrets User` on the vault.

### Question 5

A noisy tenant workload starves CoreDNS on the default node pool. How should node pools be arranged, and what field repels unintended pods?

> [!success]- Show solution
> Keep system services on the default pool and run production workloads in a separate `azurerm_kubernetes_cluster_node_pool` with `mode = "User"`, `node_taints = ["workload=true:NoSchedule"]` (or a matching taint), and `node_labels` for scheduling. Only deployments with the matching toleration schedule onto the workload pool.

### Question 6

A colleague wants to model every Deployment, Service, and Ingress in Terraform because the `kubernetes` provider exists. How do the two-root design and Hafner's boundary answer this?

> [!success]- Show solution
> Root one owns Azure infrastructure (`azurerm`: VNet, ACR, AKS, node pools, identities, RBAC). Root two, reading the live cluster via `data "azurerm_kubernetes_cluster"`, narrowly owns cloud-coupled glue such as service account annotations, federated credentials, and `SecretProviderClass`. Application workloads belong to Helm, kubectl, or Argo CD.

### Question 7

You deploy a pod that reads `db-admin-password` from Key Vault. Explain why the `SecretProviderClass` pattern keeps the secret value out of Terraform state, and what two cluster/provider elements make it work.

> [!success]- Show solution
> `SecretProviderClass` declares only object names and identity wiring, never secret values, so Terraform state contains references only. The `key_vault_secrets_provider` add-on on the cluster (with `secret_rotation_enabled = true`) plus the Secrets Store CSI driver fetch current values at mount time using workload identity, which needs `Key Vault Secrets User`.

## References

1. B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016). *Borg, Omega, and Kubernetes.* Communications of the ACM, 59(5), 50–57. DOI: https://doi.org/10.1145/2890784
2. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. DOI: https://doi.org/10.1109/MS.2021.3119106
3. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST Special Publication 800-207).* National Institute of Standards and Technology. DOI: https://doi.org/10.6028/NIST.SP.800-207
4. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). DOI: https://doi.org/10.1109/ICSE.2019.00033

**Next chapter:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|Azure serverless, App Service, and zero downtime]] flips the deployment order once more, then gives you the safe-change patterns that keep live systems serving traffic while they change.
