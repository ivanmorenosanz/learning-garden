---
tags: [terraform, kubernetes, helm, gitops, vault, secrets, github, cloudflare, datadog, saas, ephemeral, devops, learning, theme-8]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Kief Morris, Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age, O'Reilly Media"
  - "Yevgeniy Brikman (2022), Terraform: Up and Running, 3rd ed., O'Reilly Media"
  - "Mark Tinderholt (2024), Mastering Terraform, Packt Publishing"
  - "Robert Glenn (2026), Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform, O'Reilly Media"
  - "B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016), Borg, Omega, and Kubernetes, Communications of the ACM 59(5), 50–57 — https://doi.org/10.1145/2890784"
  - "F. Beetz and S. Harrer (2022), GitOps: The Evolution of DevOps?, IEEE Software 39(4), 70–75 — https://doi.org/10.1109/MS.2021.3119106"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), Zero Trust Architecture (NIST SP 800-207) — https://doi.org/10.6028/NIST.SP.800-207"
  - "J. H. Saltzer and M. D. Schroeder (1975), The Protection of Information in Computer Systems, Proceedings of the IEEE 63(9), 1278–1308 — https://doi.org/10.1109/PROC.1975.9939"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, IEEE/ACM ICSE 2019 — https://doi.org/10.1109/ICSE.2019.00033"
  - "A. B. Kahn (1962), Topological Sorting of Large Networks, Communications of the ACM 5(11), 558–562 — https://doi.org/10.1145/368996.369025"
  - "HashiCorp Terraform Documentation: https://developer.hashicorp.com/terraform/docs"
  - "HashiCorp Terraform Stacks Documentation: https://developer.hashicorp.com/terraform/language/stacks"
  - "OpenTofu Documentation: https://opentofu.org/docs/"
  - "HashiCorp kubernetes Provider Registry: https://registry.terraform.io/providers/hashicorp/kubernetes/latest"
  - "HashiCorp helm Provider Registry: https://registry.terraform.io/providers/hashicorp/helm/latest"
  - "HashiCorp vault Provider Registry: https://registry.terraform.io/providers/hashicorp/vault/latest"
  - "GitHub Provider Registry: https://registry.terraform.io/providers/integrations/github/latest"
  - "Cloudflare Provider Registry: https://registry.terraform.io/providers/cloudflare/cloudflare/latest"
  - "Datadog Provider Registry: https://registry.terraform.io/providers/datadog/datadog/latest"
---

# 03. Beyond IaaS: Kubernetes, Helm, HashiCorp Vault, and SaaS providers as code

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 8 — Multi-Cloud, Kubernetes, and SaaS Ecosystem|Theme 8 — Multi-Cloud, Kubernetes, and SaaS Ecosystem]] · Prev: [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/02_GCP_Terraform_Architecture_IAM_VPC_GCE_GKE_Cloud_Run_And_GCS_State|02 — GCP Terraform architecture: IAM, WIF, VPC, GCE, GKE, Cloud Run, and GCS state]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|01 — Hands-on Azure labs]]

> [!abstract] Abstract
> A production platform is rarely a single cloud account: it is a dependency graph across compute networks, Kubernetes control planes, package bootstrapping, secret engines, Git repositories, edge DNS and WAF, and observability monitors. Terraform's value lies in ordering these heterogeneous resources through one declarative graph, yet the same property turns scope creep into an operational hazard when Terraform is asked to own high-churn application deployments or persisted secret values [1], [2], [6]. This chapter derives the exact boundary between infrastructure orchestration and continuous delivery by contrasting Terraform, GitOps controllers, and application CI, then examines the `hashicorp/kubernetes`, `hashicorp/helm`, `hashicorp/vault`, `integrations/github`, `cloudflare/cloudflare`, and `datadog/datadog` providers in depth. Vault management is split into control-plane configuration (mounts, auth backends, policies, engines) and its dangerous legacy data-source path that writes secret material into plaintext state, versus Terraform 1.10+ ephemeral resources feeding Terraform 1.11+ write-only arguments. The main conclusion is that Terraform should own the control plane and bootstrap layer of every ecosystem, while controllers and application pipelines own the data plane and runtime objects, and SaaS providers must be isolated into separate roots because of rate limits and human UI drift [3], [8].

**In one sentence:** Terraform should own the low-churn control plane that spans clouds, clusters, secrets engines, and SaaS configuration, and hand off high-churn runtime objects to GitOps controllers and application CI while keeping secret values out of state entirely.

**If you remember only one thing:** Draw the ownership line by change frequency and secret sensitivity: bootstrap CRDs, Vault mounts, DNS zones, repo rulesets, and SLO definitions belong in Terraform; Deployments, pod ephemera, and secret values do not.

> [!info] New to platform orchestration?
> Imagine a theater. Terraform builds the building, installs the electrical and fire systems, wires the ticketing office, and locks the opening-night roster. The stage director and the daily rehearsal schedule — who plays which role in tonight's show and how many seats are sold — change hourly and belong to a different system, not the building contractor.

## 1. Why Terraform extends beyond cloud IaaS

Cloud resource providers such as AWS, Google, and Azure stop at the infrastructure boundary: they create virtual networks, clusters, buckets, and identity roles, but they do not configure what runs inside a Kubernetes cluster, what policies a Vault server enforces, or which firewall rule a Cloudflare zone applies. Terraform crosses these boundaries because provider plugins share one expression language, one dependency graph, and one plan/apply transaction loop. The engine treats every resource from every configured provider as a vertex in a single directed acyclic graph, so an EKS cluster, a Helm release of cert-manager, a Vault Kubernetes auth role, a Cloudflare DNS record pointing at the ingress load balancer, and a GitHub environment protecting the deployment repository can be ordered without bespoke glue scripts [1], [6].

Formally, let $G = (V, E)$ be the graph of resources and their dependencies produced by the configuration, where an edge $(u, v) \in E$ means $v$ consumes an attribute of $u$. Terraform evaluates $G$ in a topological order $\pi$ consistent with Kahn's algorithm, so every parent is created or read before any child references it [9]. When a subset $S \subseteq V$ of resources changes, the blast radius is the forward-reachable set:

$$R(S) = \left| \{\, v \in V : \exists u \in S,\ u \to^{*} v \,\} \right|$$

where $S$ is the changed set, $u \to^{*} v$ denotes a directed path of length zero or more from $u$ to $v$, and $R(S)$ counts downstream resources whose computed attributes or lifecycle may be affected. A monolithic root that mixes a VPC, a cluster, and a hundred SaaS objects has a large $R(S)$ for trivial edits, which is why root decomposition is a risk control rather than a stylistic preference [8].

```mermaid
flowchart LR
    Cloud["Cloud IaaS (VPC, IAM, EKS/GKE)"]
    Boot["Cluster bootstrap (CRDs, RBAC, cert-manager)"]
    Secret["Secrets plane (Vault mounts, policies)"]
    Edge["SaaS plane (Cloudflare, GitHub, Datadog)"]
    GitOps["GitOps controller (ArgoCD or Flux)"]
    CI["Application CI (build, test, image tag)"]
    Runtime["Runtime objects (Deployments, Pods)"]
    Cloud --> Boot --> GitOps --> Runtime
    CI --> GitOps
    Secret -.-> Boot
    Edge --> Cloud --> Secret
```

*Figure 1: The platform dependency chain from cloud IaaS through cluster bootstrap and control planes to the GitOps and application-CI runtime handoff. Terraform owns everything up to and including the GitOps bootstrap; ArgoCD or Flux continuously reconciles runtime objects from Git.*

The boundary where Terraform must stop is defined by three forces: reconciliation frequency, state semantics, and secret material. Terraform is a planning engine with explicit checkpoints, not a continuous controller; every drift correction needs a run, a plan, and an apply, so an object that changes dozens of times per day produces constant plan noise, lock contention, and state write amplification. High-churn application deployments, horizontal pod autoscaler targets, canary rollouts, and ephemeral jobs belong to a controller that reconciles continuously from a desired-state source, which is precisely the problem Kubernetes controllers and GitOps operators were designed to solve [1], [2]. Likewise, any value that is persisted in Terraform state or plan files must be treated as observable by anyone holding the backend, so secret values should never be modeled as ordinary Terraform attributes [3], [5].

*Table 1: Boundary matrix separating Terraform, GitOps controllers, and application CI by ownership and change profile.*

| Layer | Primary owner | Typical change frequency | State or source of truth | Terraform verdict |
|---|---|---|---|---|
| Cloud network, IAM, managed cluster | Terraform | Days to weeks | Remote backend state | Own it |
| Cluster bootstrap: CRDs, RBAC, cert-manager, External Secrets, ArgoCD | Terraform with Helm | Weeks | Remote backend state | Own it as a dedicated root |
| Vault mounts, auth backends, ACL policies, PKI and DB engines | Terraform | Weeks | Vault server plus Terraform state | Own control plane, never secret values |
| GitOps application manifests | ArgoCD or Flux from Git | Minutes to hours | Git commit plus cluster status | Hand off; Terraform creates the Application only |
| Deployments, replica counts, HPA targets, Jobs | GitOps or HPA controller | Seconds to hours | Live cluster plus Git | Do not own in Terraform |
| DNS, WAF rules, repo rulesets, SLO definitions | Terraform in an isolated SaaS root | Days to weeks | SaaS API plus remote backend state | Own it, isolated from IaaS roots |

> [!question]- Think first: A team wants Terraform to manage every Kubernetes `Deployment` and `ConfigMap` in a production cluster alongside the VPC and the EKS cluster. What fails first as the team grows?
> **Solution:** Plan/apply latency and drift volume fail first. Deployments change many times a day, so nightly GitOps-style reconciliation becomes an endless Terraform plan queue, while a single root couples application releases to network and cluster changes. The clean answer is a small Terraform bootstrap layer plus a GitOps controller that owns workloads.

## 2. Kubernetes and Helm providers: bootstrapping a cluster as code

The `hashicorp/kubernetes` provider talks directly to the Kubernetes API server, and the `hashicorp/helm` provider wraps Helm's chart lifecycle. Both authenticate with the cluster certificate and an exec-based credential plugin so no static kubeconfig or token is stored in state. Pin provider versions and chart versions explicitly; an unpinned Helm chart is an implicit remote dependency that changes under the plan, which mirrors the broader lesson from module dependency studies that version constraints are reliability controls [7], [8].

```hcl
terraform {
  required_providers {
    kubernetes = { source = "hashicorp/kubernetes", version = "~> 2.38" }
    helm       = { source = "hashicorp/helm", version = "~> 3.0" }
  }
}
provider "helm" {
  kubernetes = {
    host                   = module.cluster.endpoint
    cluster_ca_certificate = base64decode(module.cluster.ca_certificate)
    exec = { api_version = "client.authentication.k8s.io/v1beta1", command = "aws", args = ["eks", "get-token", "--cluster-name", module.cluster.name] }
  }
}
```

The `helm_release` resource is the correct tool for platform components that are distributed as charts: ingress controllers, cert-manager, the External Secrets Operator, and ArgoCD itself. Bootstrapping order matters because ArgoCD cannot reconcile until its own chart is installed, cert-manager's custom resource definitions must exist before any `Certificate` object is applied, and the External Secrets Operator must be healthy before workloads reference `ExternalSecret` objects. Set `atomic = true` and a bounded `timeout` so a failed install rolls back instead of leaving a half-configured controller, and pass structured values with `yamlencode` rather than dozens of positional `set` blocks.

```hcl
resource "helm_release" "cert_manager" {
  name             = "cert-manager"
  repository       = "https://charts.jetstack.io"
  chart            = "cert-manager"
  version          = "v1.18.2"
  namespace        = "cert-manager"
  create_namespace = true
  atomic           = true
  cleanup_on_fail  = true
  timeout          = 600
  values = [
    yamlencode({
      crds = { enabled = true }
      replicaCount = 2
      resources = {
        requests = { cpu = "100m", memory = "128Mi" }
        limits   = { memory = "256Mi" }
      }
    }),
  ]
}
resource "helm_release" "argo_cd" {
  name             = "argocd"
  repository       = "https://argoproj.github.io/argo-helm"
  chart            = "argo-cd"
  version          = "7.8.0"
  namespace        = "argocd"
  create_namespace = true
  atomic           = true
  timeout          = 900
  depends_on       = [helm_release.cert_manager]
}
```

For individual objects, the provider offers `kubernetes_manifest`, which sends a manifest using Server-Side Apply and records the negotiated field manager. Server-Side Apply makes ownership explicit: each field manager owns the fields it sets, and conflicts surface instead of being silently overwritten. Configure the `field_manager` block with a unique `name` per root and leave `force_conflicts = false` unless you are deliberately taking over a field, and set `wait` fields so readiness is verified. The classic plan-time trap is that `kubernetes_manifest` must discover the resource's OpenAPI schema from the API server during `plan`, and a CustomResourceDefinition created by the same configuration does not exist yet at plan time, so validation fails with a message about the kind not being registered.

```hcl
resource "kubernetes_manifest" "cluster_issuer" {
  manifest = {
    apiVersion = "cert-manager.io/v1"
    kind       = "ClusterIssuer"
    metadata   = { name = "letsencrypt-production" }
    spec = {
      acme = {
        server               = "https://acme-v02.api.letsencrypt.org/directory"
        email                = var.acme_email
        privateKeySecretRef  = { name = "letsencrypt-production-key" }
        solvers              = [{ dns01 = { cloudflare = { email = var.acme_email } } }]
      }
    }
  }
  field_manager {
    name            = "terraform-platform-bootstrap"
    force_conflicts = false
  }
  depends_on = [helm_release.cert_manager]
}
```

**Bad:** putting the CRD Helm release and every `kubernetes_manifest` of that custom resource in the same root and assuming `depends_on` solves the plan-time schema lookup. Terraform discovers schemas before it applies dependencies, so the first plan on a fresh cluster fails even though the dependency graph is correct.

**Good:** split the cluster bootstrap into layered roots, or apply the CRD-producing release first, then apply the objects in a second root that reads the cluster from remote state or a data source. A layered root makes the schema dependency explicit in the pipeline and is independently testable, which is the same reason platform teams separate tier-zero bootstrap from namespaces and policies [6], [8]. Where available, Terraform Stacks deferred changes and component-level dependencies can also decouple evaluation of values that are unknown until a parent component finishes; the deferred-change facility is still evolving, so verify behavior in the target Terraform release [11].

```mermaid
flowchart TD
    R1["Root 1: cluster and namespaces (EKS/GKE, IAM)"]
    R2["Root 2: CRDs and controllers (Helm)"]
    R3["Root 3: policy objects (ClusterIssuer, RBAC)"]
    Ghost["GitOps repository (manifests, values)"]
    Argo["ArgoCD reconciliation loop"]
    Pods["Live cluster workloads"]
    R1 --> R2 --> R3 --> Argo
    Ghost --> Argo --> Pods
```

*Figure 2: Layered bootstrap roots above GitOps. Terraform stops after creating ArgoCD projects and application registration; ArgoCD continuously reconciles workloads from Git [2].*

The Terraform-to-GitOps handoff is a deliberate contract, not a failure to use Terraform fully. Kubernetes itself is built around controllers that continuously compare observed state with declared desired state [1], and GitOps extends that loop to a Git repository as the single source of truth [2]. Terraform should create the namespace, RBAC roles, ArgoCD `AppProject`, and one `Application` (or `ApplicationSet`) per workload, then stop. Application manifests, image tags, replica counts, and Helm values for application releases live in the GitOps repository and are promoted by application CI. This split keeps Terraform's graph small, keeps cluster credentials out of every application change, and gives the team Git-native review and rollback without running a plan against production for a one-line env change.

> [!question]- Think first: You place a `kubernetes_manifest` for a `ClusterIssuer` in the same root as the `helm_release` that installs cert-manager. The first plan on a new cluster fails with an error that the `cert-manager.io/v1` kind is not registered, yet the second plan succeeds. Why?
> **Solution:** The first run has to discover the OpenAPI schema before any resources exist, and `kubernetes_manifest` performs REST mapping at plan time. After the first apply installs cert-manager, the CRD is registered and the next plan finds the schema. Split the roots or install CRDs first so a clean environment does not depend on a failed-then-retried apply.

## 3. HashiCorp Vault as code and dynamic secrets

Vault splits cleanly into a control plane and a data plane. The control plane is low-churn configuration: secret engine mounts, authentication backends, ACL policies, Kubernetes or OIDC role mappings, PKI roles, and database connection definitions. That layer is an excellent Terraform target because it is declarative, reviewable, and rarely edited. The data plane is every secret value read, generated, or rotated at runtime; that layer must not flow through state. This separation directly implements least privilege and complete mediation from classical protection principles [4]: consumers receive short-lived, narrowly scoped credentials from a broker rather than long-lived static secrets embedded in configuration [3].

```hcl
# Token comes from VAULT_TOKEN injected by OIDC workload identity in CI.
provider "vault" {
  address = var.vault_address
}
resource "vault_mount" "kv_v2" {
  path    = "kv"
  type    = "kv"
  options = { version = "2" }
}
resource "vault_auth_backend" "kubernetes" {
  type = "kubernetes"
  path = "kubernetes"
}
resource "vault_kubernetes_auth_backend_config" "app" {
  backend            = vault_auth_backend.kubernetes.path
  kubernetes_host    = var.kubernetes_api_url
  kubernetes_ca_cert = var.kubernetes_ca_cert
}
resource "vault_policy" "payments_app" {
  name   = "payments-app"
  policy = <<-EOT
    path "kv/data/payments/config" { capabilities = ["read"] }
    path "database/creds/payments-rw" { capabilities = ["read"] }
    path "pki/issue/payments" { capabilities = ["create", "read"] }
  EOT
}
```

Dynamic secret engines are the strongest reason to manage Vault as code. A database secrets engine mount plus a `vault_database_secret_backend_connection` declares the connection to PostgreSQL or MySQL, and a `vault_database_secret_backend_role` defines the exact SQL creation statement and default time-to-live for ephemeral users. An application then reads `database/creds/payments-rw` and receives a username and password that expire automatically. Compare the maximum exposure window of a static credential rotated on interval $T_{\text{rot}}$ against a dynamic lease of length $T_{\text{lease}}$ with revocation lag $\Delta_{\text{revoke}}$:

$$E_{\text{static}} = T_{\text{rot}}, \qquad E_{\text{dynamic}} = T_{\text{lease}} + \Delta_{\text{revoke}}$$

where $E_{\text{static}}$ is the lifetime of a static secret after creation, $E_{\text{dynamic}}$ is the lease lifetime plus the worst-case window before revocation, and by construction $T_{\text{lease}} \ll T_{\text{rot}}$. A leaked dynamic credential is useless once the lease ends, and every lease is attributable to one workload identity [3].

```hcl
# var.pg_admin_password is declared as an ephemeral sensitive variable.
resource "vault_mount" "database" {
  path = "database"
  type = "database"
}
resource "vault_database_secret_backend_connection" "payments_pg" {
  backend       = vault_mount.database.path
  name          = "payments-pg"
  allowed_roles = ["payments-rw"]
  postgresql {
    connection_url      = "postgresql://{{username}}:{{password}}@${var.pg_host}:5432/payments?sslmode=require"
    username            = var.pg_admin_username
    password_wo         = var.pg_admin_password
    password_wo_version = 1
  }
}
resource "vault_database_secret_backend_role" "payments_rw" {
  backend               = vault_mount.database.path
  name                  = "payments-rw"
  db_name               = vault_database_secret_backend_connection.payments_pg.name
  default_ttl           = 3600
  max_ttl               = 86400
  creation_statements   = ["CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';"]
  revocation_statements = ["DROP ROLE IF EXISTS \"{{name}}\";"]
}
```

The `password_wo` argument requires Terraform 1.11+ (or OpenTofu 1.11+) and a Vault provider release that supports write-only attributes in the PostgreSQL connection block; older engines require configuring the connection out-of-band with bootstrap automation or rotating the administrative credential aggressively [10]. Never substitute the deprecated `password` argument unless the plan and state artifacts are treated as secret material.

The legacy path is `data "vault_generic_secret"`. Reading a secret through that data source pulls the plaintext value into the Terraform state graph, the plan file, and any saved JSON plan artifact, even when the output is marked `sensitive = true`; empirical IaC security-smell studies classify hard-coded and state-exposed credentials among the most persistent defect classes because review tools cannot see into a serialized state blob [5]. Terraform 1.10 introduced ephemeral resources and ephemeral variables, and Terraform 1.11 introduced write-only arguments suffixed with `_wo` plus a companion `_wo_version` integer. An ephemeral resource such as `ephemeral "vault_kv_secret_v2"` fetches the value in memory during plan and apply, feeds it directly into a write-only argument of a downstream resource, and persists nothing to state [10].

**Bad:** using a `data "vault_generic_secret"` source to read a secret and pass it to a resource or output, relying on `sensitive = true` for safety even though plaintext lands in state, saved plans, and `terraform show -json`.

**Good:** an ephemeral Vault reader feeding a write-only argument, so state records only the version marker.

```hcl
ephemeral "vault_kv_secret_v2" "db" {
  mount = vault_mount.kv_v2.path
  name  = "payments/database"
}
resource "aws_secretsmanager_secret_version" "payments_db" {
  secret_id                = var.payments_db_secret_arn
  secret_string_wo         = jsonencode(ephemeral.vault_kv_secret_v2.db.data)
  secret_string_wo_version = 3
}
```

*Table 2: Legacy Vault data sources compared with ephemeral resources and dynamic engines.*

| Concern | Legacy `data "vault_generic_secret"` | `ephemeral "vault_kv_secret_v2"` + `*_wo` | Dynamic secret engine lease |
|---|---|---|---|
| Persisted in `terraform.tfstate` and saved plan files | Yes, plaintext | No, value lives only in run memory | No secret value; only engine config |
| Exposed by `terraform show -json` | Yes | No | No |
| Rotation trigger | Re-read on every plan | Change `*_wo_version` or ephemeral input | TTL expiry plus re-read |
| Blast radius of leak | Long-lived static credential | None if ephemeral channel is secure | Bounded by lease TTL |
| Terraform version requirement | Any legacy version | Terraform 1.10+ ephemeral, 1.11+ write-only | Provider dependent |

The protection principle is Saltzer and Schroeder's least privilege applied to the state file itself [4]: assume anyone with backend read access sees every persisted attribute, so minimize what is persisted rather than who is trusted. Zero Trust Architecture reinforces the same design from the network side, replacing implicit trust in long-lived credentials with per-request authentication and short-lived sessions brokered by a policy engine [3]. OpenTofu 1.11+ supports ephemeral resources and write-only attributes, matching Terraform's ephemeral/write-only model; earlier OpenTofu 1.7–1.10 releases do not, so keep these blocks in a Terraform-only or OpenTofu 1.11+ root and confirm provider support before migrating [12].

> [!question]- Think first: A database password is fetched by `data "vault_generic_secret"` and only assigned to a resource argument marked `sensitive`. A teammate says the password is therefore safe. What is wrong?
> **Solution:** `sensitive = true` only suppresses CLI display; the plaintext value is still serialized into state, saved plan files, and JSON show output. Any state backend reader or artifact store user can recover it. Replace the data source with an ephemeral `vault_kv_secret_v2` feeding a write-only `password_wo` argument, or switch to dynamic Vault database credentials with a short TTL.

## 4. SaaS and control-plane providers as code

The same Terraform graph that provisions cloud networks can manage the SaaS control planes around them. Each provider requires its own credentials and carries its own API semantics, so the core design question is not whether to model these resources as code but how to isolate them so a rate limit or UI edit in one service cannot stall an infrastructure release [8].

**GitHub bootstrap (`integrations/github`).** Terraform should manage the repositories, branch protection, teams, and deployment environments that protect the infrastructure pipeline itself. A `github_repository` with `visibility = "private"` and a `github_repository_ruleset` requiring pull requests and signed commits creates the review gate that all subsequent changes flow through. `github_team_membership` grants repository access through teams rather than personal permissions, and GitHub Actions OIDC deployment environments let workflows assume cloud roles with short-lived federated tokens, so no long-lived cloud keys need to live in repository secrets [13], [14]. Where an environment secret is unavoidable, define `github_actions_environment_secret` only for values that cannot be federated, and always apply the organization-level secret scanning setting and least-privilege repository permissions.

```hcl
resource "github_repository" "platform_iac" {
  name       = "platform-iac"
  visibility = "private"
}
resource "github_repository_ruleset" "main_protected" {
  repository  = github_repository.platform_iac.name
  name        = "main-protected"
  target      = "branch"
  enforcement = "active"
  conditions {
    ref_name {
      include = ["~DEFAULT_BRANCH"]
      exclude = []
    }
  }
  rules {
    deletion            = true
    non_fast_forward    = true
    required_signatures = true
    pull_request {
      required_approving_review_count = 2
    }
    required_status_checks {
      required_check {
        context = "terraform-plan"
      }
    }
  }
}
```

Prefer OIDC over `github_actions_environment_secret` whenever the downstream cloud supports workload identity federation, because Terraform state stores even encrypted secret material in readback form through the provider. The snippet above is a deliberate guardrail: `legacy_token` is the exception that proves the rule, and the production environment adds a manual approval gate for infrastructure deploys.

**Cloudflare edge control plane (`cloudflare/cloudflare`).** Cloudflare owns DNS, TLS edge configuration, WAF rulesets, and Zero Trust tunnels. Managing zones and records in Terraform decouples edge routing from the origin cloud: the same module can point a hostname at an AWS load balancer today and a GCP load balancer after a migration, with review and audit history. `cloudflare_dns_record` creates DNS records, `cloudflare_ruleset` expresses WAF and cache rules in phase-based expressions, and `cloudflare_zero_trust_tunnel_cloudflared` plus its configuration resource exposes internal services without opening inbound firewall ports. Cloudflare's provider v5 renamed over forty resources and moved several schemas to the public API shape—for example `cloudflare_record` became `cloudflare_dns_record`, `cloudflare_zone` now takes an `account` object, and rulesets use a `rules` list; pin the provider major version and migrate renamed resources with `moved` blocks or `terraform import` helpers rather than in-place state rewriting [6], [8].

```hcl
resource "cloudflare_zone" "example" {
  account = {
    id = var.cloudflare_account_id
  }
  name = "example.com"
}
resource "cloudflare_dns_record" "api" {
  zone_id = cloudflare_zone.example.id
  name    = "api.example.com"
  type    = "CNAME"
  ttl     = 1
  content = module.ingress.load_balancer_hostname
  proxied = true
}
resource "cloudflare_ruleset" "waf_custom" {
  zone_id = cloudflare_zone.example.id
  name    = "edge-waf-custom"
  kind    = "zone"
  phase   = "http_request_firewall_custom"
  rules = [
    {
      action      = "block"
      description = "Block admin paths outside the office network"
      expression  = "(http.request.uri.path contains \"/admin\" and not ip.src in {203.0.113.0/24})"
      enabled     = true
    }
  ]
}
```

**Datadog observability as code (`datadog/datadog`).** Monitoring definitions are infrastructure definitions: a `datadog_monitor` alert threshold and a `datadog_service_level_objective` encode what "healthy" means for a service. Co-versioning SLOs and alert thresholds alongside the module that owns the compute and database means a breaking infrastructure change and the updated threshold land in one reviewed pull request. Define monitors with a notification `message`, tag-based grouping, and explicit role limits (prefer a `datadog_restriction_policy` or the legacy `restricted_roles` attribute), and define SLOs with explicit target thresholds and a rolling window so the error budget is computable from the objective and the measurement window.

```hcl
resource "datadog_service_level_objective" "payments_availability" {
  name = "Payments API availability"
  type = "metric"
  query {
    numerator   = "sum:trace.http.request.hits.by_http_status{service:payments,http.status_class:2xx}.as_count()"
    denominator = "sum:trace.http.request.hits{service:payments}.as_count()"
  }
  thresholds {
    timeframe = "30d"
    target    = 99.9
  }
  timeframe        = "30d"
  target_threshold = 99.9
}
resource "datadog_monitor" "payments_error_budget_burn" {
  name             = "Payments SLO burn rate high"
  type             = "slo alert"
  message          = "Payments API is burning error budget faster than policy. Runbook: https://runbooks.example.com/payments"
  query            = "burn_rate(\"${datadog_service_level_objective.payments_availability.id}\").over(\"1h\").long_window(\"5h\") > 14.4"
  tags             = ["service:payments", "env:prod"]
  restricted_roles = [var.oncall_role_id]
}
```

*Table 3: SaaS provider risk matrix and isolation strategy.*

| Provider | Primary rate-limit exposure | Main drift source | Blast radius of a shared root | Recommended isolation |
|---|---|---|---|---|
| GitHub | Per-token and secondary abuse limits on repo, ruleset, and team calls | Human UI edits to rulesets, branch protection, and webhooks | Deployment of cloud resources blocks on GitHub throttling | Separate `github` root per organization; plan only on repository changes |
| Cloudflare | Per-account and per-zone request caps; bulk DNS edits consume quota | Dashboard DNS and WAF emergency edits | Edge DNS outage if plan accidentally deletes a zone record | Dedicated `edge` root; `prevent_destroy` on zone and critical records |
| Datadog | Per-organization API and monitor write limits; bulk reads are expensive | On-call engineers tweaking thresholds in the UI | Monitoring drift hides real incidents while a plan fails | Separate `observability` root; allow list for UI-managed monitors |
| Vault | Per-cluster API limits; mount writes are heavy | Manual policy or mount changes during incidents | Secret issuance for every workload if auth config is wrong | Separate `vault-config` root; break-glass procedures reconciled back |

> [!warning] Production / exam trap
> A single root that contains AWS networking, EKS, Helm releases, and GitHub rulesets cannot plan in an offline or rate-limited environment: provider initialization fetches schemas, data sources, and chart metadata for every provider before the graph is evaluated, so a GitHub or Datadog throttle turns a network change into a failed pipeline. Splitting SaaS providers into their own roots is a rate-limit and credential-isolation control, not merely organization.

## 5. State blast-radius, drift, and rate-limit traps in SaaS providers

SaaS APIs are designed for interactive humans and application traffic, not for the burst of list, read, and diff calls Terraform emits during refresh. Refresh reads every managed object across every provider in the root before producing a plan, so a root with hundreds of Datadog monitors or Cloudflare records generates a large read burst on every run. Isolate SaaS providers into roots with their own state files and schedules; trigger them only when their files change or on a slower maintenance window, and never couple them into the same state as VPC or cluster resources [8].

Human UI edits create a second class of failure: SaaS platforms invite emergency changes during incidents, so GitHub rulesets, Cloudflare WAF expressions, and Datadog thresholds drift quickly. Treat drift as data, not surprise: run `terraform plan -refresh-only` to inspect differences without proposing changes, and when a UI change is legitimate adopt it with a code update in the same pull request. When an object exists outside state, adopt it with an `import` block rather than deleting and recreating it; avoid `terraform state rm` unless an import path is blocked, because removal alone only makes Terraform forget ownership.

**Bad:** running a full `terraform apply -auto-approve` on a combined root after an on-call engineer edited a Datadog threshold or Cloudflare WAF rule in the UI, silently reverting the emergency mitigation and consuming API quota across every provider.

**Good:** running `terraform plan -refresh-only` on the isolated SaaS root, reviewing the diff, and either encoding the new value in code with an `import` where needed or reverting deliberately in a normal pull request with a human approval gate. For critical zones and monitors, add `lifecycle { prevent_destroy = true }` and require plan approval in CI.

```mermaid
flowchart LR
    Repo["Git monorepo (directory per root)"]
    IaaS["Root: cloud IaaS (network, IAM, clusters)"]
    K8s["Root: cluster bootstrap (Helm, CRDs, RBAC)"]
    Vault["Root: vault-config (mounts, auth, policies)"]
    SaaS["Root: saas-control (GitHub, Cloudflare, Datadog)"]
    Repo --> IaaS
    Repo --> K8s
    Repo --> Vault
    Repo --> SaaS
    IaaS -->|"remote state outputs"| K8s
    IaaS -->|"remote state outputs"| Vault
    IaaS -->|"remote state outputs"| SaaS
```

*Figure 3: Root isolation by failure domain. Cross-root data flows through read-only remote state outputs or data sources, so a SaaS API throttle or Vault change cannot block cloud IaaS applies.*

> [!tip] Expert corner
> Give every Server-Side Apply field manager a deterministic name tied to the root (for example `terraform-platform-bootstrap`), and add a short ownership comment in the GitOps repository listing which fields the GitOps controller is allowed to mutate. When a conflict appears, `kubectl get -o yaml --show-managed-fields` reveals exactly which manager owns the contested field, turning a vague "Terraform wants to overwrite production" ticket into a one-field decision.

An operating cadence is only trustworthy when its failure domains are visible; the next checkpoint tests the relationship between root scope and API failure modes.

> [!question]- Think first: Your SaaS root refresh takes eleven minutes and frequently fails with HTTP 429 from Datadog, blocking an urgent Cloudflare DNS fix that lives in the same root. What architectural change resolves both symptoms?
> **Solution:** Split the SaaS root by provider and failure domain — one root for Cloudflare edge, one for Datadog observability, one for GitHub — and pin their trigger paths in CI. The 429 disappears because each root refreshes far fewer objects at a lower cadence, and a Datadog outage can no longer block an emergency DNS change.

## Key takeaways

- Terraform's multi-provider graph is ideal for low-churn control planes spanning cloud IaaS, cluster bootstrap, Vault configuration, DNS and WAF, repositories, and observability; the graph is a liability for high-churn runtime objects.
- Stop Terraform at the GitOps boundary: it creates namespaces, RBAC, ArgoCD projects, and bootstrap charts, then hands application manifests to ArgoCD or Flux [1], [2].
- `helm_release` bootstraps platform controllers with pinned chart versions and atomic rollback; `kubernetes_manifest` uses Server-Side Apply, and CRDs must exist before plan-time schema discovery, so layer bootstrap roots or use Stacks deferred changes [11].
- Separate Vault control-plane configuration from secret values: manage mounts, auth backends, policies, and dynamic engines as code, but never read secret plaintext through legacy `data "vault_generic_secret"`.
- Terraform 1.10+ ephemeral resources and 1.11+ write-only `*_wo` arguments keep secret values out of state and plan artifacts; prefer dynamic short-lived leases over static credentials, consistent with least privilege and zero trust [3], [4].
- Isolate SaaS providers (GitHub, Cloudflare, Datadog) into their own roots, reconcile legitimate drift with `import` blocks and `-refresh-only` plans, and keep a `managed_by = "terraform"` tag with pinned provider versions everywhere [6], [8].

## Chapter exam

**Question 1 (boundary design).** A platform team maintains a Terraform root containing an AWS VPC, an EKS cluster, cert-manager via Helm, and application `Deployment` manifests. Releases lag by days and plans frequently show unexpected changes to replica counts. Diagnose the problem and propose the target architecture.

> [!success]- Show solution
> **Answer:** The Deployment manifests and replica counts are high-churn runtime objects owned by a controller; they do not belong in the infrastructure root. Split into a cloud IaaS root, a cluster bootstrap root for cert-manager and GitOps controllers, and a GitOps repository where ArgoCD or Flux owns the application manifests and the HPA owns replicas.
>
> **Why:** Terraform's plan/apply model cannot continuously reconcile frequent changes, and every application release becomes an infrastructure plan with a large blast radius across the VPC and cluster [1], [2].

**Question 2 (Helm and CRDs).** A junior engineer adds a `kubernetes_manifest` for an ArgoCD `Application` into the same root as the `helm_release` of ArgoCD. The first plan fails with an error that the `Application` kind is not registered. What is the root cause and the cleanest fix?

> [!success]- Show solution
> **Answer:** The provider must discover the OpenAPI schema for `Application` during plan, before the Helm release that installs the ArgoCD CRDs has run. The cleanest fix is a two-root layering: apply the ArgoCD Helm release in the bootstrap root, then plan the `Application` manifests in a downstream root that reads the cluster from state.
>
> **Why:** `depends_on` only orders apply operations; it cannot make a plan-time API discovery succeed for a resource whose CRD does not exist yet. Layering also makes clean-environment failures deterministic.

**Question 3 (Helm release hygiene).** Your `helm_release` for ingress-nginx uses `version = "latest"`, no `atomic`, and forty `set` blocks for values. What failure modes does this introduce, and how do you fix each?

> [!success]- Show solution
> **Answer:** `version = "latest"` resolves a different chart on every plan, causing unplanned upgrades and state churn; pin an exact chart version and upgrade deliberately. Without `atomic = true`, a failed installation leaves partial controller objects; enable atomic install with a bounded timeout. Forty positional `set` blocks are brittle and obscure types; replace them with a single `yamlencode({...})` values block.
>
> **Why:** Unpinned chart versions are implicit remote dependencies, and partial Helm installs leave the cluster in a state that requires manual cleanup before the next apply [7], [8].

**Question 4 (Vault secret leakage).** A module reads a database password with `data "vault_generic_secret"`, marks the output `sensitive = true`, and passes the value into a managed database resource. Security review asks what is still exposed. Answer precisely.

> [!success]- Show solution
> **Answer:** The plaintext password is still written into `terraform.tfstate`, saved plan files, and `terraform show -json` output, even though the CLI hides it. Reviewers with read access to the state backend or CI plan artifacts can recover it. Replace the data source with an ephemeral `vault_kv_secret_v2` feeding a write-only `password_wo` argument, or better, switch to Vault dynamic database credentials with a short lease.
>
> **Why:** `sensitive = true` only controls display; persistence is determined by the construct type, not the output attribute [5], [10].

**Question 5 (Vault dynamic secrets).** An application reads `database/creds/payments-rw` from Vault. A credential leaks in an application log. What bounds the damage, and which Terraform resources define that bound?

> [!success]- Show solution
> **Answer:** The damage is bounded by the lease's default and maximum time-to-live and policy scope. `vault_database_secret_backend_role` sets `default_ttl = 3600` and `max_ttl = 86400`, and `vault_policy` limits the application to the `payments-rw` path. Once the lease expires or is revoked, the leaked credential fails.
>
> **Why:** Dynamic credentials replace long-lived static secrets with short-lived, attributable leases, reducing the exposure window from rotation interval to lease length plus revocation lag [3], [4].

**Question 6 (SaaS drift).** An on-call engineer disables a Cloudflare WAF rule during an incident via the dashboard. The next scheduled Terraform run applies the old rule and reopens the exposure. What process and Terraform primitives prevent this?

> [!success]- Show solution
> **Answer:** Run `terraform plan -refresh-only` first to surface the UI change without applying, then reconcile it explicitly: encode the temporary change in code or a reviewed pull request, and use an `import` block plus targeted plan when adopting existing resources. Add `prevent_destroy = true` on critical zone and record resources and require plan approval for the edge root.
>
> **Why:** SaaS dashboards are high-drift surfaces; unmanaged emergency edits conflict with declarative state, and an unattended `apply` silently reverts mitigations in production.

**Question 7 (root isolation and rate limits).** Your combined root refreshes GitHub, Cloudflare, Datadog, AWS, and Kubernetes on every pull request and hits HTTP 429 from Datadog, failing a time-sensitive Cloudflare record change. Design the root splitting and explain the blast-radius algebra.

> [!success]- Show solution
> **Answer:** Split into separate roots per failure domain (cloud IaaS, cluster bootstrap, vault configuration, edge/DNS, observability, GitHub), each with its own state and CI trigger path. For a changed set $S$ confined to the Cloudflare root, the forward-reachable set $R(S)$ stays within that root instead of reaching every provider resource, so a Datadog throttling failure cannot block the Cloudflare change.
>
> **Why:** Refresh reads every managed object in the root; smaller roots reduce API burst and rate-limit exposure, and isolated state prevents cross-provider failures from cascading [9], [10].

Pass bar: answer 5 of 7 correctly, including Questions 2, 4, and 7. Track your progress in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

1. B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016), *Borg, Omega, and Kubernetes*, Communications of the ACM 59(5), 50–57 — https://doi.org/10.1145/2890784
2. F. Beetz and S. Harrer (2022), *GitOps: The Evolution of DevOps?*, IEEE Software 39(4), 70–75 — https://doi.org/10.1109/MS.2021.3119106
3. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), *Zero Trust Architecture (NIST SP 800-207)*, National Institute of Standards and Technology — https://doi.org/10.6028/NIST.SP.800-207
4. J. H. Saltzer and M. D. Schroeder (1975), *The Protection of Information in Computer Systems*, Proceedings of the IEEE 63(9), 1278–1308 — https://doi.org/10.1109/PROC.1975.9939
5. A. Rahman, C. Parnin, and L. Williams (2019), *The Seven Sins: Security Smells in Infrastructure as Code Scripts*, IEEE/ACM ICSE 2019 — https://doi.org/10.1109/ICSE.2019.00033
6. Kief Morris, *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age*, O'Reilly Media.
7. Mark Tinderholt (2024), *Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure*, Packt Publishing.
8. Robert Glenn (2026), *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform*, O'Reilly Media.
9. A. B. Kahn (1962), *Topological Sorting of Large Networks*, Communications of the ACM 5(11), 558–562 — https://doi.org/10.1145/368996.369025
10. HashiCorp Terraform Documentation — https://developer.hashicorp.com/terraform/docs
11. HashiCorp Terraform Stacks Documentation — https://developer.hashicorp.com/terraform/language/stacks
12. OpenTofu Documentation — https://opentofu.org/docs/
13. D. Hardt (ed.) (2012), *The OAuth 2.0 Authorization Framework*, IETF RFC 6749 — https://doi.org/10.17487/RFC6749
14. M. Jones, J. Bradley, and N. Sakimura (2015), *JSON Web Token (JWT)*, IETF RFC 7519 — https://doi.org/10.17487/RFC7519

**Next chapter:** The conceptual track ends here and moves into guided practice: continue with [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|01 — Hands-on Azure labs]] to build, break, and diagnose the Terraform stacks described across Themes 1–8.