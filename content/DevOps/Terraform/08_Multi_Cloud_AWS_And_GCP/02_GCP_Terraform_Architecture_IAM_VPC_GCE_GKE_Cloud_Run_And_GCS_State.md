---
tags: [terraform, gcp, google-cloud, multi-cloud, iam, workload-identity-federation, vpc, gce, gke, cloud-run, gcs, devops, learning]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Mark Tinderholt, Mastering Terraform, Part 5 (Google Cloud and multi-cloud patterns), Packt Publishing"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., O'Reilly Media"
  - "M. Begoug, A. Ouni, and J. Khelifi (2025), Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study, IEEE Transactions on Services Computing — DOI: https://doi.org/10.1109/TSC.2025.3601051"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), Zero Trust Architecture (NIST SP 800-207) — DOI: https://doi.org/10.6028/NIST.SP.800-207"
  - "B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016), Borg, Omega, and Kubernetes, Communications of the ACM 59(5) — DOI: https://doi.org/10.1145/2890784"
  - "E. Jonas, J. Schleier-Smith, V. Sreekanti, et al. (2019), Cloud Programming Simplified: A Berkeley View on Serverless Computing — arXiv:1902.03383"
  - "HashiCorp Terraform Documentation: https://developer.hashicorp.com/terraform/docs"
  - "HashiCorp google Provider Registry: https://registry.terraform.io/providers/hashicorp/google/latest"
---

# 02. GCP Terraform architecture: IAM, Workload Identity Federation, VPC, GCE, GKE, Cloud Run, and GCS state

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 8 — Multi-Cloud, Kubernetes, and SaaS Ecosystem|Theme 8 — Multi-Cloud, Kubernetes, and SaaS Ecosystem]] · Prev: [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/01_AWS_Terraform_Architecture_IAM_VPC_EC2_EKS_Lambda_And_S3_Locking|01 — AWS Terraform architecture: IAM, OIDC, VPC, EC2, EKS, Lambda, and S3 native locking]] · Next: [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/03_Kubernetes_Helm_Vault_And_SaaS_Providers_As_Code|03 — Kubernetes, Helm, Vault, and SaaS providers as code]]

> [!abstract] Abstract
> Google Cloud organizes every resource under an organization, folder, and project hierarchy in which IAM policies inherit downward and the project is both the billing and API-enablement boundary. This note derives the production Google Terraform stack from `hashicorp/google ~> 6.0` provider configuration and API enablement through Workload Identity Federation for passwordless CI/CD, a GCS remote backend with object versioning and CMEK, the authoritative-versus-additive IAM trap, global VPC networking with Cloud NAT and Private Service Connect, Compute Engine managed instance groups, GKE Standard versus Autopilot, and Cloud Run v2 serverless deployments [1], [2]. The IAM discussion centers on one rule: `google_*_iam_policy` replaces the entire role binding and can lock an organization out, whereas `google_*_iam_member` adds one principal and is safe for modular composition. Empirical evidence from provider dependency studies shows that major-version provider upgrades carry non-trivial breaking-change risk, so provider pinning, `google-beta` separation, and plan-only upgrade pipelines are reliability controls [3]. Zero trust principles motivate eliminating service-account keys entirely and constraining every federated identity with attribute conditions [4].

**In one sentence:** GCP Terraform is a hierarchically inherited IAM graph scoped by project, where API enablement, Workload Identity Federation, additive IAM members, and a versioned GCS backend replace the account-centric plumbing of AWS.

**If you remember only one thing:** Never use `google_project_iam_policy` or `google_*_iam_binding` on shared projects; grant access exclusively with `google_*_iam_member` and enable APIs with `disable_on_destroy = false`.

> [!info] New to Google Cloud?
> Think of the Google Cloud resource hierarchy as a company filing cabinet: the organization is the company, folders are departments, and projects are individual drawers that hold resources. IAM policies are sticky notes placed on a drawer or on the cabinet above it, and every note on the path from the drawer to the company applies to the drawer's contents.

## 1. Resource hierarchy: organization, folders, projects, and the project factory

Resources are created inside projects, projects are grouped into folders, and folders sit under an organization node tied to a Cloud Identity or Workspace domain. Billing, quotas, API enablement, and most IAM grants are project-scoped, while organization policies and folder-level IAM provide guardrails. Effective permissions for a principal on a resource are the union of allow policies along the ancestry chain, minus any denied principal bindings:

$$P(p, r) = \bigcup_{a \in \mathrm{Ancestors}(r)} \mathrm{Allow}(p, a) \setminus \mathrm{Deny}(p, r)$$

where $p$ is the principal, $r$ is the target resource, $\mathrm{Ancestors}(r)$ is the chain from $r$ to the organization, $\mathrm{Allow}(p, a)$ is the set of roles granted to $p$ at ancestor $a$, and $\mathrm{Deny}(p, r)$ is any IAM deny policy evaluated at the resource. This union explains why a broad grant at folder level silently affects every project below it, and why folder structure is a security control rather than bookkeeping.

```mermaid
flowchart TD
    Org["Organization (example.com)"]
    FProd["Folder: Production"]
    FDev["Folder: Development"]
    PNet["Project: prd-network"]
    PApp["Project: prd-app"]
    PDev["Project: dev-app"]
    PFactory["Project Factory root (folders, projects, budgets, APIs)"]
    Org --> FProd --> PNet
    Org --> FProd --> PApp
    Org --> FDev --> PDev
    PFactory -.-> PNet
    PFactory -.-> PApp
```

*Figure 1: GCP resource hierarchy and the project factory. The factory root declares folders, projects, budget alerts, and API enablement once, while folder-level IAM and organization policies establish inheritance guardrails before workloads are deployed.*

A **project factory** turns this hierarchy into a repeatable module. Inputs describe project name, folder, billing account, budget, and enabled APIs; the module creates the project, attaches it to the folder, enables required services, and grants baseline roles. Production factories separate network projects from application projects so a shared VPC host project owns subnets and firewall policy while service projects attach to it.

```hcl
resource "google_folder" "production" {
  display_name = "Production"
  parent       = "organizations/${var.organization_id}"
}

resource "google_project" "app" {
  name            = "${var.application}-${var.environment}"
  project_id      = "${var.application}-${var.environment}-${var.project_suffix}"
  folder_id       = google_folder.production.name
  billing_account = var.billing_account
  deletion_policy = "PREVENT"
}
```

> [!question]- Think first: A contractor is granted `roles/editor` on a folder. Why does that affect a project created after the grant, and which mechanism restricts it?
> **Solution:** IAM policies inherit down the hierarchy to existing and future children, so a folder-level grant applies to every project created under it. Organization policies, IAM deny policies, tighter folder grants, and organization policy restrictions on `roles/editor` limit what the inherited role can do.

## 2. Providers, API enablement, and service accounts

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
    google-beta = {
      source  = "hashicorp/google-beta"
      version = "~> 6.0"
    }
  }
}

provider "google" {
  region  = var.region
  default_labels = {
    application = var.application
    environment = var.environment
    managed_by  = "terraform"
  }
}
```

Google requires each API to be enabled per project before its resources can exist [7]. `google_project_service` does that declaratively, but its default `disable_on_destroy = true` attempts to disable the API on removal, which can break other modules that still depend on it. Set `disable_on_destroy = false` in production projects.

```hcl
locals {
  required_apis = toset([
    "compute.googleapis.com",
    "container.googleapis.com",
    "run.googleapis.com",
    "servicenetworking.googleapis.com",
  ])
}
resource "google_project_service" "required" {
  for_each                   = local.required_apis
  project                    = google_project.app.project_id
  service                    = each.value
  disable_on_destroy         = false
  disable_dependent_services = false
}
```

Service accounts are Google Cloud's workload identities, but downloading a JSON key is an anti-pattern: keys never expire automatically, are frequently committed or pasted into CI variables, and bypass the attribute-scoped trust federation provides. Create service accounts with Terraform, grant roles to them additively, and let workloads obtain short-lived tokens through Workload Identity Federation, GKE Workload Identity, or attached service accounts.

**Bad:** You create a service account, run `gcloud iam service-accounts keys create`, and paste the JSON key into a CI secret so Terraform can authenticate.
**Good:** You create the service account, grant only needed project roles, restrict key creation, and federate the CI provider through a Workload Identity Pool with an attribute condition.

## 3. Workload Identity Federation for passwordless CI/CD

Workload Identity Federation (WIF) lets an external identity provider such as GitHub Actions exchange its OIDC token for a short-lived Google access token without any long-lived key. Terraform declares the workload identity pool, the OIDC provider, an attribute mapping, and a service account the federated principal may impersonate. The attribute condition is the security boundary: without it, any token from the issuer can enter the pool.

```hcl
resource "google_iam_workload_identity_pool" "github" {
  workload_identity_pool_id = "github-actions-${var.environment}"
}

resource "google_iam_workload_identity_pool_provider" "github" {
  workload_identity_pool_id          = google_iam_workload_identity_pool.github.workload_identity_pool_id
  workload_identity_pool_provider_id = "github"
  attribute_mapping = {
    "google.subject"       = "assertion.sub"
    "attribute.repository" = "assertion.repository"
  }
  attribute_condition = "assertion.repository == '${var.github_org}/${var.github_repo}'"
  oidc {
    issuer_uri = "https://token.actions.githubusercontent.com"
  }
}

resource "google_service_account_iam_member" "github_wif" {
  service_account_id = google_service_account.terraform.name
  role               = "roles/iam.workloadIdentityUser"
  member             = "principalSet://iam.googleapis.com/projects/${google_project.app.number}/locations/global/workloadIdentityPools/${google_iam_workload_identity_pool.github.workload_identity_pool_id}/attribute.repository/${var.github_org}/${var.github_repo}"
}
```

The GitHub workflow requests an ID token and passes it to `google-github-actions/auth`, which performs the STS token exchange and optional service-account impersonation. No JSON key exists anywhere in the system, and the resulting credentials expire with the job.

```yaml
name: terraform-apply
on: { push: { branches: [main] } }
permissions: { id-token: write, contents: read }
jobs:
  apply:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: projects/123456789/locations/global/workloadIdentityPools/github-actions-production/providers/github
          service_account: terraform-ci@acme-prd-app.iam.gserviceaccount.com
      - run: terraform init && terraform plan -out=tfplan && terraform apply -auto-approve tfplan
```

> [!warning] Production / exam trap
> An attribute condition that maps only `google.subject = assertion.sub` without constraining repository lets any GitHub repository obtain tokens that map to the pool. Always add `attribute_condition` on repository and environment claims, and test a token from an unauthorized repository as a negative test.

A WIF token is short-lived and bound to an issuer claim plus the condition evaluated at exchange time, so a leaked artifact cannot be replayed after expiry. A JSON key is a long-lived bearer secret that works from anywhere until revoked and is not tied to a repository claim.

> [!question]- Think first: Why is a WIF pool with an attribute condition safer than a service-account JSON key stored in GitHub Secrets?
> **Solution:** The WIF token is short-lived and only accepted when the issuer and repository claims satisfy the condition at exchange time, so a leaked artifact expires quickly and cannot be used from another repository. A JSON key remains a valid credential until someone manually revokes it.

## 4. GCS remote backend with versioning, locking, and CMEK

The Google Cloud Storage backend stores state as an object under a prefix in a versioned bucket. GCS provides strong read-after-write consistency and generation preconditions, which Terraform uses for native state locking without a separate lock table. Bucket configuration still matters: enable uniform bucket-level access, public access prevention, versioning, and customer-managed encryption keys (CMEK) for regulated workloads.

```hcl
terraform {
  backend "gcs" {
    bucket = "acme-tfstate-prd"
    prefix = "app/network"
  }
}

resource "google_storage_bucket" "tfstate" {
  name                        = "acme-tfstate-${var.environment}"
  location                    = var.region
  uniform_bucket_level_access = true
  versioning {
    enabled = true
  }
  encryption {
    default_kms_key_name = google_kms_crypto_key.tfstate.id
  }
}
```

**Bad:** You store state in an unversioned bucket with `allUsers` reader access, no CMEK, and a single `terraform.tfstate` object shared by every environment.
**Good:** You create one prefix per stack and environment, enforce uniform access and public access prevention, encrypt with CMEK, keep version history, and grant `roles/storage.objectAdmin` only to Terraform service accounts that need it.

*Table 1: State backends and locking across the three clouds.*

| Capability | Azure Blob (`azurerm`) | AWS S3 (`s3`) | GCP GCS (`gcs`) |
|---|---|---|---|
| Lock mechanism | Blob lease | `use_lockfile = true` (1.10+) or DynamoDB | Object generation precondition |
| Version history | Blob versioning | Bucket versioning | Object versioning |
| Encryption | Customer-managed key via Key Vault | SSE-KMS | CMEK via Cloud KMS |
| Access model | Entra ID RBAC | IAM policy plus bucket policy | IAM on bucket and project |
| Native state locking | Yes (lease) | Yes with lockfile | Yes |

## 5. The authoritative versus additive IAM trap

GCP IAM resources come in three shapes, and confusing them is the most damaging Terraform mistake on Google Cloud. `google_project_iam_policy` (and its folder, organization, and service-account siblings) is **authoritative for the entire resource**: it replaces every role binding, including bindings created by Google, other modules, or console administrators. `google_project_iam_binding` is authoritative for one role and replaces all members of that role. `google_project_iam_member` is additive and adds one principal to one role without touching anything else.

*Table 2: GCP IAM resource semantics and blast radius.*

| Resource | Scope | Effect on existing grants | Recommended use |
|---|---|---|---|
| `google_*_iam_policy` | Entire resource | Replaces all bindings for every role | Almost never; only full-policy ownership in a dedicated project |
| `google_*_iam_binding` | One role | Replaces all members of that role | Small dedicated projects where one module owns the role |
| `google_*_iam_member` | One role and one principal | Adds a single binding, preserves others | Default choice for modular, composable Terraform |

```hcl
# Bad: replaces every IAM binding on the project and can lock out admins.
resource "google_project_iam_policy" "bad" {
  project     = google_project.app.project_id
  policy_data = data.google_iam_policy.bad.policy_data
}
# Good: adds one principal to one role and leaves other grants untouched.
resource "google_project_iam_member" "terraform_ci" {
  project = google_project.app.project_id
  role    = "roles/container.developer"
  member  = "serviceAccount:${google_service_account.terraform.email}"
}
```

> [!warning] Production / exam trap
> Applying `_iam_policy` succeeds while silently removing administrators, CI roles, and Google-managed service agents, and recovery requires an organization-level principal with `resourcemanager.projects.setIamPolicy`. Never import an existing project with `google_project_iam_policy` as a first step. Use `google_project_iam_member` resources keyed by `for_each` over role-and-principal pairs, and remove a binding resource only after replacing it with equivalent member resources.

Service-account key management is the other half of the IAM surface, so constrain impersonation narrowly.

> [!tip] Expert corner
> Avoid granting `roles/iam.serviceAccountAdmin` to CI just to create keys; key creation is almost never the right capability for a pipeline. Grant `serviceAccountUser` on the specific account plus narrowly scoped project roles.

## 6. Global VPC, Cloud NAT, Private Service Connect, and IAP

A Google VPC is global: subnets are regional and automatically span zones within their region. Creating a VPC with `auto_create_subnetworks = false` is mandatory in production because auto mode creates a subnet in every region with a predetermined CIDR, preventing custom range planning and broadening the network surface. Firewall rules apply at VPC level, and Cloud Router plus Cloud NAT provides outbound internet access for private instances without external IPs.

```hcl
resource "google_compute_network" "vpc" {
  name                    = "${var.application}-vpc-${var.environment}"
  auto_create_subnetworks = false
}

resource "google_compute_subnetwork" "app" {
  name                     = "${var.application}-app-${var.region}"
  region                   = var.region
  network                  = google_compute_network.vpc.id
  ip_cidr_range            = "10.30.10.0/24"
  private_ip_google_access = true
  secondary_ip_range {
    range_name    = "pods"
    ip_cidr_range = "10.30.16.0/20"
  }
  secondary_ip_range {
    range_name    = "services"
    ip_cidr_range = "10.30.32.0/24"
  }
}

resource "google_compute_router_nat" "nat" {
  name                               = "${var.application}-nat"
  router                             = google_compute_router.nat.name
  region                             = var.region
  nat_ip_allocate_option             = "AUTO_ONLY"
  source_subnetwork_ip_ranges_to_nat = "ALL_SUBNETWORKS_ALL_IP_RANGES"
}
```

Private Service Connect enables private access to Google-managed and third-party services through consumer endpoints mapped to a service attachment, avoiding public IPs and internet egress. For administrative SSH, Identity-Aware Proxy tunneling (`gcloud compute ssh --tunnel-through-iap`) with the `35.235.240.0/20` source range replaces bastion hosts.

```mermaid
flowchart LR
    IAP["IAP tunnel (35.235.240.0/20)"] -->|"tcp 22"| SubA["Regional subnet: app tier"]
    VPC["Global VPC (auto_create_subnetworks = false)"] --> SubA
    VPC --> SubB["Regional subnet: data tier"]
    SubA --> NAT["Cloud Router + Cloud NAT"] -->|"egress"| GAS["Google-managed service"]
    SubA --> PSC["Private Service Connect endpoint"] --> GAS
```

*Figure 2: Global VPC with regional subnets, Cloud NAT via Cloud Router, IAP SSH access, and Private Service Connect endpoints.*

> [!question]- Think first: Why must `auto_create_subnetworks` be `false` in a production VPC, and what does `private_ip_google_access = true` change?
> **Solution:** Auto mode creates a subnet in every region with preassigned CIDRs that can overlap shared VPC or on-premises ranges, so disable it and define regional subnets explicitly. Private IP Google access lets instances without external IPs reach Google APIs through internal routing instead of requiring Cloud NAT or external addresses.

## 7. Compute Engine instance templates and managed instance groups

Compute Engine treats a VM as disposable capacity. The production Terraform pattern creates a `google_compute_instance_template` from a custom or hardened image, wraps it in `google_compute_instance_group_manager`, and attaches an autoscaler. Use `create_before_destroy` on the template so replacements succeed while the existing group still references the old template, and schedule rolling replacements explicitly.

```hcl
resource "google_compute_instance_template" "app" {
  name_prefix  = "${var.application}-"
  region       = var.region
  machine_type = "e2-standard-2"
  disk {
    source_image = var.base_image
  }
  network_interface {
    network    = google_compute_network.vpc.id
    subnetwork = google_compute_subnetwork.app.id
  }
  service_account {
    email  = google_service_account.app.email
    scopes = ["cloud-platform"]
  }
  lifecycle {
    create_before_destroy = true
  }
}

resource "google_compute_instance_group_manager" "app" {
  name               = "${var.application}-${var.environment}"
  project            = var.project_id
  zone               = "${var.region}-a"
  base_instance_name = var.application
  version {
    instance_template = google_compute_instance_template.app.id
  }
  update_policy {
    type                  = "PROACTIVE"
    minimal_action        = "REPLACE"
    max_surge_fixed       = 1
    max_unavailable_fixed = 0
  }
}
```

The update policy is the zero-downtime contract: `max_unavailable_fixed = 0` with positive surge creates replacement VMs before draining old ones. Pair the MIG with a global external or internal load balancer and a health check so autohealing recreates failed instances.

## 8. GKE Standard versus Autopilot and Workload Identity

GKE separates the control plane, which Google manages, from nodes, which either Google manages in Autopilot mode or the cluster owner manages in Standard mode. Burns et al. describe Kubernetes as a declarative API plus controllers that reconcile desired and observed state [5]; in GKE the Terraform boundary is again the cluster platform root, while Kubernetes manifests or Helm own in-cluster objects.

*Table 3: GKE Standard versus Autopilot in Terraform terms.*

| Dimension | GKE Standard | GKE Autopilot |
|---|---|---|
| Node management | Customer defines node pools, machine types, taints | Google provisions and scales nodes automatically |
| Default node pool | Remove with `remove_default_node_pool = true`, add named pools | No node pools to manage |
| Cost visibility | Node-level billing and discounts | Pod-level billing per requested resources |
| Workload constraints | Full control of DaemonSets, privileged pods | Restricted pod security and resource requests required |
| Terraform surface | `google_container_cluster` plus `google_container_node_pool` | `google_container_cluster` with `enable_autopilot = true` |

```hcl
resource "google_container_cluster" "primary" {
  name                     = "${var.application}-${var.environment}"
  project                  = var.project_id
  location                 = var.region
  remove_default_node_pool = true
  initial_node_count       = 1
  networking_mode          = "VPC_NATIVE"
  network                  = google_compute_network.vpc.id
  subnetwork               = google_compute_subnetwork.app.id
  ip_allocation_policy {
    cluster_secondary_range_name  = "pods"
    services_secondary_range_name = "services"
  }
  workload_identity_config {
    workload_pool = "${var.project_id}.svc.id.goog"
  }
}

resource "google_container_node_pool" "general" {
  name     = "general"
  cluster  = google_container_cluster.primary.id
  project  = var.project_id
  location = var.region
  autoscaling {
    min_node_count = 1
    max_node_count = 5
  }
  node_config {
    machine_type    = "e2-standard-2"
    service_account = google_service_account.gke_node.email
    workload_metadata_config {
      mode = "GKE_METADATA"
    }
  }
}
```

The `remove_default_node_pool = true` pattern exists because GKE creates a default node pool with a small machine type and broad scopes; Terraform cannot cleanly manage that pool, so you remove it and declare a dedicated pool with your own machine type, autoscaling, and metadata mode. The `google_service_account_iam_member` then binds one Kubernetes service account to one Google service account through Workload Identity.

## 9. Cloud Run v2 and Cloud Functions second generation

Cloud Run runs stateless containers on a fully managed serverless platform that scales to zero and bills per request and CPU or memory time. Cloud Functions second generation is built on Cloud Run and Eventarc, so the two share the same runtime and scaling model, a practical demonstration of the serverless abstraction described by Jonas et al. [6]. Prefer `google_cloud_run_v2_service` and `google_cloud_run_v2_service_iam_member` for new work.

```hcl
resource "google_cloud_run_v2_service" "api" {
  name     = "${var.application}-api-${var.environment}"
  location = var.region
  ingress  = "INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER"
  template {
    service_account = google_service_account.run_invoker.email
    scaling {
      max_instance_count = 10
    }
    containers {
      image = "${var.region}-docker.pkg.dev/${var.project_id}/apps/api:${var.image_tag}"
    }
  }
}

resource "google_cloud_run_v2_service_iam_member" "invoker" {
  location = google_cloud_run_v2_service.api.location
  name     = google_cloud_run_v2_service.api.name
  role     = "roles/run.invoker"
  member   = "serviceAccount:${google_service_account.api_client.email}"
}
```

**Bad:** You grant `roles/run.invoker` to `allUsers` on every Cloud Run service so the frontend can call the backend without authentication.
**Good:** You keep internal ingress, grant `roles/run.invoker` to the calling service account through `google_cloud_run_v2_service_iam_member`, and let callers mint ID tokens for the exact audience URL.

> [!tip] Expert corner
> `ingress = "INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER"` still allows requests from internal load balancers and VPC traffic; combine it with IAM invoker checks and Direct VPC egress when the service must reach private databases.

## 10. Three-cloud master translation matrix

*Table 4: Azure, AWS, and GCP Terraform master translation.*

| Concept | Azure | AWS | GCP |
|---|---|---|---|
| Top-level hierarchy | Management group, subscription, resource group | Organization, OU, account | Organization, folder, project |
| Machine identity | Managed identity / workload identity | IAM role + OIDC / Pod Identity | Service account + WIF / GKE Workload Identity |
| CI passwordless auth | Federated credential on app registration | `aws_iam_openid_connect_provider` + STS | Workload Identity Pool + provider + condition |
| Remote state lock | Blob lease | S3 `use_lockfile = true` | GCS object generation preconditions |
| Network boundary | Virtual network | VPC | Global VPC |
| Network firewall | Network security group | Security group | VPC firewall rule |
| Private service access | Private endpoint | Interface endpoint (PrivateLink) or gateway endpoint | Private Service Connect |
| VM autoscaling | VM scale set | Auto Scaling Group + launch template | Managed instance group + template |
| Managed Kubernetes | AKS | EKS | GKE Standard or Autopilot |
| Serverless | Functions / App Service | Lambda + API Gateway | Cloud Run v2 / Cloud Functions gen 2 |
| Secret store | Key Vault | Secrets Manager + KMS | Secret Manager + Cloud KMS |
| IAM mutation hazard | Role assignment is additive | Inline policy replaces policy | `_iam_policy` / `_iam_binding` replace grants |

> [!question]- Think first: You need to grant a new service account read access to a shared project that already has 40 role bindings managed by other teams. Which GCP IAM resource do you choose and why?
> **Solution:** Use `google_project_iam_member` for the specific role and principal. It is additive and leaves the 40 existing bindings intact, while `_iam_policy` would remove them all and `_iam_binding` would replace every member of that role.

## Key takeaways

- GCP permissions inherit down the organization, folder, and project chain; structure folders as security boundaries and keep network projects separate from application projects.
- Use a project factory to create projects, attach billing budgets, and enable APIs with `disable_on_destroy = false` to avoid teardown outages.
- Never distribute service-account JSON keys; federate CI through Workload Identity Pools with attribute conditions on repository and environment.
- The GCS backend locks state natively through object generation preconditions; pair it with versioning, CMEK, uniform access, and public access prevention.
- Default to `google_*_iam_member`; treat `_iam_policy` as catastrophic and `_iam_binding` as hazardous outside single-owner projects.

## Chapter exam

**Question 1.** During an apply, `google_project_iam_policy` removes all existing administrators and CI role bindings from a production project. What caused this and how is access restored?

> [!success]- Show solution
> **Answer:** `google_project_iam_policy` is authoritative for the entire project IAM policy and replaces every binding not present in its `policy_data`. Restore through an organization-level admin principal, then migrate to `google_project_iam_member` resources for every grant.
>
> **Why:** Full-policy resources take ownership of the whole IAM policy, so any binding created outside that resource is deleted on apply.

**Question 2.** A team wants to use `google_project_iam_binding` for `roles/viewer` in a shared project alongside another module using `_iam_member` for the same role. What happens on alternating applies?

> [!success]- Show solution
> **Answer:** The binding resource is authoritative for that role and replaces all members of `roles/viewer` with its own list, dropping the member added by `_iam_member`; the next apply of the member resource re-adds it, producing churn and access gaps. Use only `_iam_member` resources for that role.
>
> **Why:** Binding resources manage the complete member set for one role, while member resources manage a single entry, so mixing them creates a perpetual conflict.

**Question 3.** A GitHub Actions workflow uses WIF, but a security test shows a token from an unrelated repository can impersonate the Terraform service account. Which Terraform attribute is missing?

> [!success]- Show solution
> **Answer:** `attribute_condition` on `google_iam_workload_identity_pool_provider` is missing or too broad. Add a condition such as `assertion.repository == 'org/repo'` and also constrain the `principalSet` member on the service account binding to the matching attribute.
>
> **Why:** Without a condition, the provider accepts tokens for any subject from the issuer, and the `workloadIdentityUser` member can match the whole pool.

**Question 4.** Terraform destroys a test project and a shared Cloud SQL instance becomes unreachable for another team. Which `google_project_service` argument explains this and what value prevents it?

> [!success]- Show solution
> **Answer:** `disable_on_destroy` defaults to `true`, so destroying the service resource disables the API in the project and breaks dependents. Set `disable_on_destroy = false` on production projects and avoid managing shared APIs from ephemeral roots.
>
> **Why:** Disabling an API removes reachability for every resource and client that depends on it, not only the resource that declared the service.

**Question 5.** A Compute Engine instance template is updated, but the managed instance group keeps serving old VMs. Which settings control replacement and zero-downtime rollout?

> [!success]- Show solution
> **Answer:** The MIG `version` must point to the new template, `update_policy` must request `PROACTIVE` replacement with `minimal_action = "REPLACE"`, and the template needs `create_before_destroy` so replacement instances can be created before old ones are drained.
>
> **Why:** Updating a template alone does not update the MIG version or trigger rollout, and without surge capacity an in-place replacement causes downtime.

**Question 6.** An organization policy denies external IP addresses on all VMs. How do the instances reach Google APIs and external package mirrors?

> [!success]- Show solution
> **Answer:** Set `private_ip_google_access = true` on subnets for Google API access through internal routing, and deploy Cloud Router plus Cloud NAT for outbound internet egress. IAP tunneling with firewall range `35.235.240.0/20` provides SSH without external IPs.
>
> **Why:** Private Google Access and Cloud NAT separate internal API routing from outbound internet egress, and IAP removes the need for bastion hosts with public addresses.

**Question 7.** Your GCP project uses `google_container_cluster` with `remove_default_node_pool = true`. Why is an apply warning about the default node pool common, and what completes the pattern?

> [!success]- Show solution
> **Answer:** The cluster is created with `initial_node_count = 1` so GKE can bootstrap, and GKE removes the default node pool once Terraform drops it; you then add one or more `google_container_node_pool` resources with explicit machine type, autoscaling, and Workload Identity metadata configuration.
>
> **Why:** The default pool has unsuitable machine size and node scopes, and Terraform cannot manage it as a first-class node pool once removed, so dedicated pools are required for production.

**Pass bar:** Score 6 of 7 correct, including Questions 1, 3, and 4, and explain the authoritative versus additive IAM distinction from memory. Log your score in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

1. Mark Tinderholt (2024). *Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure*, Part 5 (Google Cloud and multi-cloud patterns). Packt Publishing.
2. Yevgeniy Brikman (2022). *Terraform: Up and Running: Writing Infrastructure as Code*, 3rd ed. O'Reilly Media.
3. M. Begoug, A. Ouni, and J. Khelifi (2025). *Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study.* IEEE Transactions on Services Computing. https://doi.org/10.1109/TSC.2025.3601051
4. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture.* NIST Special Publication 800-207. https://doi.org/10.6028/NIST.SP.800-207
5. B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016). *Borg, Omega, and Kubernetes.* Communications of the ACM 59(5), 50-57. https://doi.org/10.1145/2890784
6. E. Jonas, J. Schleier-Smith, V. Sreekanti, et al. (2019). *Cloud Programming Simplified: A Berkeley View on Serverless Computing.* arXiv:1902.03383. https://arxiv.org/abs/1902.03383
7. HashiCorp. *Terraform Documentation* and *`google` Provider Registry.* https://developer.hashicorp.com/terraform/docs and https://registry.terraform.io/providers/hashicorp/google/latest

**Next chapter:** [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/03_Kubernetes_Helm_Vault_And_SaaS_Providers_As_Code|03 — Kubernetes, Helm, Vault, and SaaS providers as code]] completes the multi-cloud picture with cluster-side manifests, Helm releases, Vault-managed secrets, and SaaS provider lifecycle management.