---
tags: [terraform, azure, aks, kubernetes, acr, workload-identity, devops, learning]
created: 2026-12-16
updated: 2026-12-16
source:
  - "Mark Tinderholt, Mastering Terraform, Ch. 5 and Ch. 11, pp. 314-335"
  - "Robert Hafner, Terraform in Depth, Ch. 10"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 7"
---

# 19. Azure Kubernetes Service (AKS) with Terraform

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Azure workloads and compute]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners|Azure VMs, VMSS, Packer, and provisioners]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|Azure serverless, App Service, and zero downtime]]

**In one sentence:** Terraform provisions the AKS cluster, its node pools, its registry, and its cloud identity glue in one root, and a second root then reads that cluster through a data source to configure only the Kubernetes-side bindings your workloads need.

If you remember only one thing: Terraform owns the cluster and the Azure identity wiring, while Helm, kubectl, or Argo CD own application deployments inside the cluster.

> [!info] New to Kubernetes?
> Think of AKS as a managed hotel for containers. Azure runs the control plane desk, the elevators, and the building systems, while node pools are the floors that hold your containers, called pods. You still decide how many floors to rent, which guests may enter, and how your own furniture is arranged in each room.

## 1. What AKS manages and what you still declare

Azure Kubernetes Service (AKS) is a managed Kubernetes control plane running on Azure virtual machines organized into node pools. Azure operates the API server, scheduler, and etcd-backed control components, and you declare the node pools, networking, identities, and registry access that surround them. Mastering Terraform Ch. 11 follows the same autonomous-vehicle platform from the previous note, now hosted as container images instead of baked VM images.

Three facts shape every Terraform decision in this note. First, deployment order flips compared with virtual machines, because Terraform creates the empty cluster before any container image runs in it. Second, AKS creates a second resource group for its internal resources, so you must name that group deliberately. Third, pod networking and identity need explicit Azure wiring, because a pod is not a VM with a managed identity attached.

The book chooses the Kubenet overlay network for its worked examples. Kubenet gives pods their own overlay network, so pod-to-pod security needs Kubernetes NetworkPolicies, because network security groups only govern the node network. Azure CNI instead assigns pods addresses from the virtual network, which changes your subnet sizing and your IP planning, so choose the mode before you size subnets.

Subnets follow infrastructure boundaries in AKS, not application boundaries. One subnet for all node pools is the simplest start, but it limits scale and isolation as workloads grow. Segment subnets per node pool or workload class when isolation matters, and size them for the node and pod growth you actually expect.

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

## 5. Three managed identities, three different jobs

AKS confuses beginners because the word identity appears three times with three unrelated meanings. Mastering Ch. 11 separates them cleanly, and you should too, because each identity receives different role assignments and fails in a different way when it is missing.

| Identity | Where it attaches | Role you grant | Symptom when missing |
|---|---|---|---|
| Control plane identity | The `identity` block on the cluster | `Managed Identity Operator` on the resource group | AKS cannot provision load balancers or manage internal resources |
| Kubelet identity | The `kubelet_identity` block on the cluster | `AcrPull` on the container registry | Nodes start, but image pulls fail with authorization errors |
| Workload identity | A federated credential bound to a pod service account | The workload's own roles, such as Key Vault access | Pods run, but API calls to Azure fail authentication |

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

| Layer | Owner | Examples |
|---|---|---|
| Cloud infrastructure | Terraform `azurerm` root | VNet, ACR, AKS cluster, node pools, managed identities, RBAC |
| Cloud identity glue | Terraform `kubernetes` root, narrowly | Service account annotation, federated credential subject, `SecretProviderClass`, ConfigMaps built from outputs |
| Application deployment | Helm, kubectl, or Argo CD | Deployments, Services, Ingress, HorizontalPodAutoscaler, application ConfigMaps and Secrets |
| Image lifecycle | CI pipeline | Build, tag by version, push to ACR with `AcrPush`, then reference the version as a variable |

Apply the boundary test whenever you reach for a `kubernetes_*` resource. If the resource exists to bind the cluster to Azure identity, networking, or secret storage, Terraform belongs there. If the resource describes your application workload, give it to Helm, kubectl, or Argo CD, where the YAML ecosystem, templating, and progressive delivery tooling already live.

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

## Test yourself

1. Your AKS cluster exists, but load balancers and disks land in a resource group with a generated name and no tags. Which attribute did you omit?
   ✅ **Answer:** `node_resource_group`. AKS creates a second resource group for internal resources, so set the name deliberately beside the cluster resource group.
2. Nodes join the cluster and pods stay `ImagePullBackOff` with authorization errors. Which identity or grant is missing?
   ✅ **Answer:** The kubelet identity needs `AcrPull` on the container registry. Without it, kubelet authenticates to ACR with no permission to pull.
3. The plan fails with an attribute error mapping the kubelet identity. You wrote `object_id = azurerm_user_assigned_identity.kubelet.object_id`. What is the correct mapping?
   ✅ **Answer:** Use `object_id = azurerm_user_assigned_identity.kubelet.principal_id`, `client_id = ...client_id`, and `user_assigned_identity_id = ...id`, because the kubelet block renames the identity outputs.
4. Pods run but calls to Key Vault return authentication failures after you enabled workload identity. Name the three pod-side pieces that must agree.
   ✅ **Answer:** The federated credential subject `system:serviceaccount:<namespace>:<service-account>`, the `azure.workload.identity/client-id` annotation on that service account, and the pod's `azure.workload.identity/use = "true"` label with the matching `service_account_name`.
5. A noisy tenant workload starves system pods on the default pool. How should production node pools be arranged?
   ✅ **Answer:** Keep system services on the default pool and run workloads in a separate `azurerm_kubernetes_cluster_node_pool` with `mode = "User"` and `node_taints = ["workload=true:NoSchedule"]`, tolerating that taint only in workload deployments.
6. A teammate proposes modeling every Deployment and Service in Terraform because the `kubernetes` provider exists. How do Mastering and Hafner resolve this?
   ✅ **Answer:** Terraform, per Hafner Ch. 10, should own the cluster and the cloud-coupled glue such as service account federation and `SecretProviderClass`, while Helm, kubectl, or Argo CD own application deployments, which matches Mastering's narrow second-root usage.

**Next chapter:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|Azure serverless, App Service, and zero downtime]] flips the deployment order once more, then gives you the safe-change patterns that keep live systems serving traffic while they change.
