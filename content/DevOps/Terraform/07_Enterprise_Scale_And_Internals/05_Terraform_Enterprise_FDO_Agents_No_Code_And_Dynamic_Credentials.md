---
tags:
  - terraform
  - enterprise
  - hcp-terraform
  - tfe
  - fdo
  - agents
  - dynamic-credentials
  - security
  - theme-7
created: 2026-12-24
updated: 2026-12-24
source:
  - "HashiCorp Terraform Documentation: https://developer.hashicorp.com/terraform/docs"
  - "HashiCorp Terraform Enterprise Deployment (Flexible Deployment Options): https://developer.hashicorp.com/terraform/enterprise/deploy"
  - "HCP Terraform Agents Documentation: https://developer.hashicorp.com/terraform/cloud-docs/agents"
  - "HCP Terraform Dynamic Provider Credentials: https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials"
  - "HCP Terraform Workload Identity Tokens: https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/workload-identity-tokens"
  - "HCP Terraform Run Tasks Documentation: https://developer.hashicorp.com/terraform/cloud-docs/workspaces/settings/run-tasks"
  - "HCP Terraform No-Code Provisioning: https://developer.hashicorp.com/terraform/cloud-docs/workspaces/no-code-provisioning/provisioning"
  - "HCP Terraform Explorer: https://developer.hashicorp.com/terraform/cloud-docs/workspaces/explorer"
  - "HCP Terraform Health: https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health"
  - "HashiCorp TFE Provider Registry: https://registry.terraform.io/providers/hashicorp/tfe/latest"
  - "RFC 7519 (2015), JSON Web Token (JWT): https://doi.org/10.17487/RFC7519"
  - "RFC 6749 (2012), The OAuth 2.0 Authorization Framework: https://doi.org/10.17487/RFC6749"
  - "Rose et al. (2020), Zero Trust Architecture (NIST SP 800-207): https://doi.org/10.6028/NIST.SP.800-207"
  - "Robert Glenn (2026), Terraform at Scale, O'Reilly Media"
---

# 05. Terraform Enterprise FDO, HCP Terraform Agents, No-Code modules, and Dynamic Provider Credentials

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 7 — Enterprise Scale and Internals|Theme 7 — Enterprise Scale and Internals]] · Prev: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/04_OpenTofu_Deep_Dive_State_Encryption_Provider_For_Each_And_Migration|04 — OpenTofu deep dive: state encryption, provider for_each, and migration]] · Next: [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/01_AWS_Terraform_Architecture_IAM_VPC_EC2_EKS_Lambda_And_S3_Locking|01 — AWS Terraform architecture: IAM, VPC, EC2, EKS, Lambda, and S3 locking]]

> [!abstract] Abstract
> Operating Terraform at enterprise scale shifts the hard problems away from HCL syntax and onto control-plane architecture, network topology, and credential lifecycle. This chapter examines four interconnected capabilities: Terraform Enterprise Flexible Deployment Options (FDO) as a container-native replacement for legacy Replicated installs that can run Active/Active across multiple application replicas; HCP Terraform agents (`tfc-agent`) that execute runs by outbound-only pull from private networks without exposing internal endpoints; dynamic provider credentials that exchange short-lived, phase-scoped OIDC JWTs [1] for cloud tokens under an OAuth 2.0-style token exchange model [2]; and the self-service governance layer of variable sets, projects, no-code modules, run tasks, Explorer views, and health assessments. All of it is framed through Zero Trust principles that eliminate implicit network trust and static long-lived secrets [3]. The central conclusion is that platform teams must manage the platform itself as code with the `hashicorp/tfe` provider, because manual control-plane configuration silently erodes every guarantee the runtime enforces.

**In one sentence:** Enterprise Terraform is a control plane plus a policy boundary: runs should execute through authenticated, short-lived, least-privilege channels that platform teams provision reproducibly as code.

**If you remember only one thing:** Separate the **plan** identity from the **apply** identity with phase-scoped OIDC tokens so that a pull request can read state and classify changes without ever holding write credentials.

> [!info] New to enterprise Terraform?
> Think of a hospital. The public lobby (the control plane UI and API) is modern and comfortable, but patients never walk directly into operating rooms: they pass through an access-controlled corridor. HCP Terraform agents and dynamic credentials are that corridor. The agent dials outward to receive work, and each surgical step (plan versus apply) gets its own temporary badge that expires minutes after use.

## 1. Control Plane Topology: Terraform Enterprise FDO

Terraform Enterprise historically shipped as a single-node Replicated appliance, which made high availability an infrastructure afterthought. Flexible Deployment Options (FDO) replaces that model with a container-native control plane that can run on Kubernetes (via Helm chart), Docker, Podman, OpenShift, or HashiCorp Nomad [4], [5]. The `terraform-enterprise` container packages the control-plane services—API/UI, archivist object-storage API, Sidekiq background workers, and task workers—while Terraform runs execute in isolated ephemeral containers or agent pods through a configurable run pipeline driver (`docker`, `kubernetes`, or `nomad`). Production `external` and `active-active` modes externalize PostgreSQL for relational metadata and object storage for state files, plans, configuration, and logs; `active-active` deployments also require an external Redis instance for caching and coordination between web and background workers.

FDO on Kubernetes is the reference topology and operates in `active-active` mode. Multiple application replicas sit behind a layer-4 load balancer or ingress with TLS terminated on the Terraform Enterprise pods, share the external PostgreSQL and object store, and use external Redis for queue and cache coordination so that any replica can serve any request. Rolling upgrades are possible because application containers are stateless; data durability lives in the external services, which must have their own backup, replication, and restore testing.

*Figure 1: Terraform Enterprise FDO Active/Active architecture on Kubernetes with externalized stateful services.*

```mermaid
flowchart TB
  subgraph Clients["Clients and Automation"]
    UI["Browser UI (TFE API)"]
    CLI["terraform CLI / CI runners"]
  end

  subgraph K8s["Kubernetes Cluster (FDO Helm release)"]
    LB["Layer 4 load balancer or ingress"]
    APP["terraform-enterprise replicas<br/>(API, UI, archivist, sidekiq, workers)"]
    RUN["Ephemeral run pods<br/>(Kubernetes run pipeline driver)"]
  end

  subgraph Ext["Externalized Operational Services"]
    PG[("PostgreSQL (HA primary + replica)")]
    OBJ[("Object storage (S3, Azure Blob, or GCS)")]
    REDIS[("External Redis (required for active-active)")]
  end

  subgraph Supply["Supply Chain"]
    Reg["Private registry or mirrored providers instantiated on demand"]
    Vault["External secrets manager (optional)"]
  end

  UI --> LB --> APP
  CLI --> LB
  APP --> PG
  APP --> OBJ
  APP --> REDIS
  APP --> RUN
  RUN --> PG
  RUN --> OBJ
  RUN --> Reg
  APP --> Vault
```

Air-gapped deployments mirror the Terraform Enterprise container image, Helm chart, and required providers and modules into internal registries so no runtime internet egress is required. Operators size capacity primarily by **concurrent runs**, because each run executes in an isolated container or pod that downloads providers and consumes CPU and memory; a useful first-order capacity model is depicted below.

$$ C_{\text{runners}} = \left\lceil \frac{\lambda_{\text{runs}} \cdot \bar{T}_{\text{run}}}{3600 \cdot \rho_{\text{target}}} \right\rceil + C_{\text{headroom}} $$

Here $\lambda_{\text{runs}}$ is peak runs per hour, $\bar{T}_{\text{run}}$ is mean run duration in seconds, $\rho_{\text{target}}$ is the maximum target utilization of worker capacity (for example 0.70), and $C_{\text{headroom}}$ absorbs bursts and rolling restarts. Under-sizing Redis or PostgreSQL, by contrast, manifests as background queue delays, cache misses, and API latency rather than crashed workers, which makes observability of those stores mandatory.

*Table 1: Terraform Enterprise FDO deployment topologies compared.*

| Topology | Compute runtime | Operational mode | External PostgreSQL | External object storage | External Redis | Typical fit |
|---|---|---|---|---|---|---|
| Kubernetes Helm (Active/Active) | `terraform-enterprise` replicas plus run pods | `active-active` | Required (HA) | Required | Required | Regulated enterprises, large concurrency |
| Docker Compose (single node) | One host, containers | `disk` (dev) or `external` | Required in `external` | Required in `external` | Not required (internal Redis) | Evaluation, small teams |
| Podman (rootless-friendly) | One host, containers | `disk` (dev) or `external` | Required in `external` | Required in `external` | Not required (internal Redis) | Restricted hosts without Docker daemon |
| Nomad jobs | Nomad client fleet | `external` or `active-active` | Required | Required | Required for `active-active` | Organizations already standardized on Nomad |

> [!warning] Production / Exam trap
> FDO is not "Replicated with a Helm chart wrapper." Replicated snapshots are gone; you own PostgreSQL backups, object-storage lifecycle policies, Redis persistence, and TLS certificate rotation [5]. An FDO migration that forgets object-storage transport encryption or Redis authentication has silently weakened the control plane.

The next checkpoint tests whether you understand which dependency exists purely to coordinate replicas.

> [!question]- Think first: why does Active/Active FDO require Redis when a single-node install does not?
> **Solution:** In single-node `disk` or `external` mode, Redis runs inside the `terraform-enterprise` container. In `active-active` mode multiple application replicas share background job queues (Sidekiq) and cache state, so an external Redis instance provides shared coordination and caching; without it, replicas cannot safely share queue and cache state. Workspace run locking itself is enforced by the control plane and PostgreSQL, not by Redis, so the external Redis requirement is about multi-replica coordination rather than duplicate applies.

## 2. HCP Terraform Agents: Outbound-Only Pull Execution

HCP Terraform is multi-tenant SaaS, and many enterprise workloads live in private VPCs, on-premises datacenters, or air-gapped segments where inbound access from a SaaS IP range is forbidden and internal Vaults, Git servers, and provider endpoints must never be exposed. The `tfc-agent` solves this with an inverted connection model: each agent process initiates outbound HTTPS (TCP 443) connections to HCP Terraform, long-polls for assigned run jobs, and executes one Terraform run at a time inside its network boundary [6]. No inbound firewall rule, no VPN peering from HashiCorp, and no public DNS record for internal targets is required.

Agents are registered into **agent pools** scoped to an organization, and workspaces or projects are bound to a pool, often by execution-mode setting (`agent` versus `remote`). Every workspace assigned to a pool is eligible for any healthy agent in that pool, so security isolation is achieved by creating separate pools per trust boundary—for example, one pool in a PCI network with a dedicated service account and one in a non-production network—rather than by hoping labels provide isolation. Agents auto-update minor versions by default (`TFC_AGENT_AUTO_UPDATE`), support single-execution mode with `-single`, and expose job-type filtering through `TFC_AGENT_ACCEPT` for plan/apply-only pools [6].

*Figure 2: Sequence of an HCP Terraform agent executing a private-network run via outbound long-poll.*

```mermaid
sequenceDiagram
  participant HCP as HCP Terraform Control Plane
  participant Agent as tfc-agent (private VPC)
  participant Mod as Private VCS / Vault
  participant Cloud as Private Cloud Endpoint

  Agent->>HCP: Outbound TLS 443 register and poll job queue
  HCP->>HCP: Queue run for workspace bound to agent pool
  HCP-->>Agent: Assign job with configuration version and variables
  Agent->>Mod: Pull configuration and short-lived secrets
  Agent->>Cloud: Plan using read-only dynamic credentials
  Agent->>HCP: Upload plan file and logs
  HCP-->>Agent: Assign apply job after approval
  Agent->>Cloud: Apply using write-capable dynamic credentials
  Agent->>HCP: Report apply outcome and state version
```

Horizontal autoscaling on Kubernetes uses pool tokens stored in a Secret, with either the HCP Terraform Operator or a KEDA-style scaler watching queue depth. Container hooks let platform teams customize the agent image—pre-baking Terraform versions, providers, OPA, or bespoke CLIs—so that run containers never need broad internet egress to download plugins.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: tfc-agent-payments
  namespace: terraform-agents
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tfc-agent-payments
  template:
    metadata:
      labels:
        app: tfc-agent-payments
    spec:
      serviceAccountName: tfc-agent-payments
      containers:
        - name: tfc-agent
          image: hashicorp/tfc-agent:latest
          env:
            - name: TFC_AGENT_TOKEN
              valueFrom:
                secretKeyRef:
                  name: tfc-agent-pool-token
                  key: token
            - name: TFC_AGENT_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          resources:
            requests:
              cpu: "500m"
              memory: "1Gi"
            limits:
              cpu: "2"
              memory: "4Gi"
```

> [!tip] Expert corner
> Treat agent pool tokens as root-equivalent credentials for their pool: a stolen token lets an attacker claim runs and read injected variables destined for that pool. Rotate tokens through the API, scope one pool per network zone, and mount the token via a Kubernetes Secret bound to a dedicated service account rather than baking it into the image.

## 3. Dynamic Provider Credentials: Phase-Scoped Workload Identity

Static cloud credentials stored as workspace variables are the largest recurring finding in Terraform security reviews. Dynamic provider credentials replace them with workload identity federation: before each run phase, HCP Terraform mints a short-lived OIDC JWT [1] whose subject encodes the organization, project, workspace, and run phase, and the provider (or Vault) exchanges it for a native cloud token using the configured federation trust [7], [14]. The token expires with the plan or apply timeout and includes custom claims such as `terraform_organization_name`, `terraform_project_name`, `terraform_workspace_name`, and `terraform_run_phase` [14].

The JWT subject follows the pattern `organization:<org>:project:<project>:workspace:<workspace>:run_phase:<plan|apply>`. Federated credentials on the cloud side match this subject (or a wildcarded subset) and the token audience. Because `run_phase` is part of the claim, an organization can register two separate identities per workspace: a read-only identity trusted only for `run_phase:plan` and a write-capable identity trusted only for `run_phase:apply`. This directly implements least privilege and the phase separation emphasized in Zero Trust guidance [3].

*Figure 3: Dynamic Provider Credentials splitting plan and apply identities through phase-scoped OIDC tokens.*

```mermaid
flowchart LR
  subgraph Run["HCP Terraform Run"]
    Plan["Plan phase<br/>run_phase:plan"]
    Apply["Apply phase<br/>run_phase:apply"]
  end

  subgraph IDP["External Identity Providers"]
    AZ["Azure Entra ID (UAMI federated credential)"]
    AWS["AWS IAM Role (web identity trust)"]
    GCP["Google Cloud Workload Identity Pool"]
    VLT["HashiCorp Vault (JWT auth role)"]
  end

  Plan -- "OIDC JWT sub phase=plan" --> AZ
  Apply -- "OIDC JWT sub phase=apply" --> AZ
  Plan -- "TFC_AWS_PROVIDER_AUTH" --> AWS
  Apply -- "TFC_AWS_PROVIDER_AUTH" --> AWS
  Plan -- "TFC_GCP_PROVIDER_AUTH" --> GCP
  Apply -- "TFC_GCP_PROVIDER_AUTH" --> GCP
  Plan -- "TFC_VAULT_PROVIDER_AUTH" --> VLT
  Apply -- "TFC_VAULT_PROVIDER_AUTH" --> VLT
  AZ --> RoleP["Reader role (plan)"]
  AZ --> RoleA["Contributor role (apply)"]
```

*Table 2: Dynamic credentials environment variables across four targets.*

| Target | Enable flag | Identity and configuration variables | Default audience | Phase mapping |
|---|---|---|---|---|
| Azure Entra ID | `TFC_AZURE_PROVIDER_AUTH=true` | `TFC_AZURE_RUN_CLIENT_ID` or both `TFC_AZURE_PLAN_CLIENT_ID` and `TFC_AZURE_APPLY_CLIENT_ID`; `ARM_SUBSCRIPTION_ID`, `ARM_TENANT_ID` | `api://AzureADTokenExchange` (`TFC_AZURE_WORKLOAD_IDENTITY_AUDIENCE`) | Separate federated credentials for `run_phase:plan` and `run_phase:apply` |
| AWS STS | `TFC_AWS_PROVIDER_AUTH=true` | `TFC_AWS_RUN_ROLE_ARN` or `TFC_AWS_PLAN_ROLE_ARN` and `TFC_AWS_APPLY_ROLE_ARN` | `aws.workload.identity` (`TFC_AWS_WORKLOAD_IDENTITY_AUDIENCE`) | Trust policy `sub` condition on `run_phase` |
| GCP WIF | `TFC_GCP_PROVIDER_AUTH=true` | `TFC_GCP_PRINCIPAL_TYPE` (default `service_account`), `TFC_GCP_WORKLOAD_PROVIDER_NAME` or `TFC_GCP_PROJECT_NUMBER` + `TFC_GCP_WORKLOAD_POOL_ID` + `TFC_GCP_WORKLOAD_PROVIDER_ID`, and `TFC_GCP_RUN_SERVICE_ACCOUNT_EMAIL` or plan/apply emails | Provider default (`TFC_GCP_WORKLOAD_IDENTITY_AUDIENCE`) | WIF attribute condition on `assertion.sub` |
| HashiCorp Vault | `TFC_VAULT_PROVIDER_AUTH=true` | `TFC_VAULT_ADDR`, `TFC_VAULT_RUN_ROLE` or `TFC_VAULT_PLAN_ROLE` and `TFC_VAULT_APPLY_ROLE`; optional `TFC_VAULT_NAMESPACE`, `TFC_VAULT_AUTH_PATH` | `vault.workload.identity` (`TFC_VAULT_WORKLOAD_IDENTITY_AUDIENCE`) | Vault JWT role bound claims on `sub` |

Each target accepts either one shared `RUN` identity for both phases or distinct `PLAN` and `APPLY` identities; `RUN` acts as the fallback when a phase-specific variable is omitted [7], [14].

The official Azure pattern registers federated credentials whose issuer is HCP Terraform on a service principal or user-assigned managed identity, then uses those identities for the `azurerm` provider token exchange. The following HCL2 plus `tfe` configuration wires separate plan and apply identities into workspace-level dynamic credentials.

```hcl
# Azure side: separate user-assigned identities with phase-scoped federated credentials
resource "azurerm_user_assigned_identity" "tf_plan" {
  name                = "id-tf-plan-payments"
  location            = azurerm_resource_group.platform.location
  resource_group_name = azurerm_resource_group.platform.name
}

resource "azurerm_user_assigned_identity" "tf_apply" {
  name                = "id-tf-apply-payments"
  location            = azurerm_resource_group.platform.location
  resource_group_name = azurerm_resource_group.platform.name
}

resource "azurerm_federated_identity_credential" "tf_plan" {
  name                = "hcp-terraform-plan"
  resource_group_name = azurerm_resource_group.platform.name
  parent_id           = azurerm_user_assigned_identity.tf_plan.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = "https://app.terraform.io"
  subject             = "organization:acme:project:payments:workspace:payments-prod:run_phase:plan"
}

resource "azurerm_federated_identity_credential" "tf_apply" {
  name                = "hcp-terraform-apply"
  resource_group_name = azurerm_resource_group.platform.name
  parent_id           = azurerm_user_assigned_identity.tf_apply.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = "https://app.terraform.io"
  subject             = "organization:acme:project:payments:workspace:payments-prod:run_phase:apply"
}

# HCP Terraform side: enable dynamic credentials via workspace environment variables
resource "tfe_variable" "azure_dynamic_auth" {
  workspace_id = tfe_workspace.payments.id
  category     = "env"
  key          = "TFC_AZURE_PROVIDER_AUTH"
  value        = "true"
  description  = "Enable OIDC workload identity for Azure provider"
}

resource "tfe_variable" "azure_plan_client_id" {
  workspace_id = tfe_workspace.payments.id
  category     = "env"
  key          = "TFC_AZURE_PLAN_CLIENT_ID"
  value        = azurerm_user_assigned_identity.tf_plan.client_id
  description  = "User-assigned managed identity used for plan phase"
}

resource "tfe_variable" "azure_apply_client_id" {
  workspace_id = tfe_workspace.payments.id
  category     = "env"
  key          = "TFC_AZURE_APPLY_CLIENT_ID"
  value        = azurerm_user_assigned_identity.tf_apply.client_id
  description  = "User-assigned managed identity used for apply phase"
}
```

> [!warning] Production / Exam trap
> Registering a federated credential with subject `organization:acme:project:payments:workspace:payments-prod:run_phase:apply` on the same identity used for plan grants the plan phase write capability. Always create two identities with two trust policies—one conditioned on `run_phase:plan` with Reader, one on `run_phase:apply` with Contributor—and never use a wildcard `*` subject in production.

When credential exchange fails, debugging is a matter of checking the three variables that connect the run to the trusted identity.

> [!question]- Think first: a workspace has dynamic credentials enabled, but the provider still fails with "no valid credentials." What are the first three things to inspect?
> **Solution:** Confirm the enable flag (`TFC_*_PROVIDER_AUTH=true`) is set in the right category (`env`, not `terraform`), verify the target identifier variable (client ID, role ARN, or service account email) matches the federated identity, and check the federated credential's subject/audience against the actual run phase. A mismatched `sub` or missing `issuer` fails token exchange silently at the cloud provider.

## 4. Self-Service Governance: Projects, Variable Sets, No-Code Modules, and Run Tasks

Large organizations cannot approve every HCL pull request, so the platform team encodes guardrails into the control plane. **Projects** group workspaces and define the RBAC hierarchy and default execution settings; **variable sets** inject shared configuration—provider versions, cloud subscription IDs, agent pool assignments—into every workspace attached to a project or organization. Project-scoped variable sets avoid the anti-pattern of copying identical variables into hundreds of workspaces, but they also create implicit dependencies, so precedence (workspace overrides variable set) must be understood by every operator [11].

**No-code provisioning modules** expose curated private-registry modules as self-service forms. The platform team owns a vetted module, marks a pinned module version as No-code Ready with `tfe_no_code_module` or the private-registry UI, and application teams instantiate it with typed form inputs and optional dropdown variable options without writing HCL [9]. Each provisioned workspace remains governed by its project's policy, credentials, and run tasks; provider credentials are typically supplied through a project-scoped variable set, and module-version upgrades surface as controlled notifications rather than automatic rewrites [9].

**Run tasks** are synchronous webhooks invoked at defined stages of a run. They allow external systems to return a pass/fail/error verdict that gates the workflow. Advisory tasks are informational; mandatory tasks block progression when they return failure [8].

*Table 3: Run task stages, timing, and enforcement behavior.*

| Stage | When invoked | Typical integration | Blocking when mandatory |
|---|---|---|---|
| `pre_plan` | Before `terraform plan` starts | Cost estimation setup, change-ticket validation | Yes, blocks plan |
| `post_plan` | After plan completes, before confirm/apply | Infracost cost diff, Checkov/Snyk scan, policy report | Yes, blocks apply approval |
| `pre_apply` | After apply approval, before apply begins | CMDB/ServiceNow change record verification | Yes, blocks apply |
| `post_apply` | After apply finishes | Audit logging, CMDB update, notification | Cannot undo completed apply; reports post-apply status |

```yaml
# Conceptual run-task webhook response body (returned to HCP Terraform)
{
  "status": "failed",
  "message": "Monthly cost delta exceeds project budget threshold",
  "url": "https://finops.example.com/runs/run-abc123/report"
}
```

> [!question]- Think first: should a cost-estimation task be advisory or mandatory on production workspaces?
> **Solution:** Cost visibility is usually advisory on non-production and mandatory on production only when a hard budget policy exists. Making it mandatory before the policy is tuned produces false blocking on legitimate changes and teaches teams to bypass the platform. Start advisory, measure false positives, then promote to mandatory with clear ownership.

**Explorer** provides cross-workspace visibility through four organization-scoped views—`workspaces`, `modules`, `providers`, and `tf_versions`—with structured filters, sorting, and field selection over workspace, module, provider, Terraform-version, drift, and continuous-validation-check metadata [12]. Questions such as "which workspaces still run a provider version with a critical advisory?" become API calls or saved views answerable without scraping every state file; the API returns paginated rows using `filter[<index>][<field>][<operator>][0]=<value>` parameters and enforces organization permissions and a 60-second query timeout [12].

```bash
# Explorer API: providers in use across the organization, most-used first
curl --header "Authorization: Bearer $TFE_TOKEN" \
  "https://app.terraform.io/api/v2/organizations/acme/explorer?type=providers&sort=-workspace_count"

# Explorer API: workspaces whose provider list contains AWS provider 4.x
curl --header "Authorization: Bearer $TFE_TOKEN" \
  "https://app.terraform.io/api/v2/organizations/acme/explorer?type=workspaces&filter%5B0%5D%5Bproviders%5D%5Bcontains%5D%5B0%5D=hashicorp/aws:4"
```

**Health assessments** combine drift detection with continuous validation of `check` blocks, preconditions, and postconditions, surfacing fleet-wide posture signals that feed the same governance review [13].

**Variable sets and module upgrades** close the loop: the platform team publishes a new module version, the drift-upgrade workflow compares provisioned workspaces against the curated version, and cost-policy run tasks re-evaluate affected resources before any bulk upgrade is promoted [8], [9].

## 5. Managing the Control Plane as Code with the `hashicorp/tfe` Provider

Every guarantee described above depends on the control plane being configured consistently. ClickOps configuration drifts instantly: someone changes a workspace's execution mode, attaches the wrong agent pool, or deletes a variable set during an incident. The `hashicorp/tfe` provider models projects, workspaces, variable sets, agent pools, no-code modules, and policy sets as resources so the platform team can apply a workspace-vending factory reviewed like application code [10], [11].

```hcl
terraform {
  required_providers {
    tfe = {
      source  = "hashicorp/tfe"
      version = "~> 0.60"
    }
  }
}

provider "tfe" {
  organization = "acme"
  # Prefer TFE_TOKEN from a short-lived admin token injected by CI;
  # never commit the token or store it in workspace variables.
}

resource "tfe_project" "payments" {
  organization = "acme"
  name         = "payments"
}

resource "tfe_agent_pool" "payments_private" {
  organization = "acme"
  name         = "payments-private-vpc"
  organization_scoped = false
}

resource "tfe_workspace" "payments" {
  organization = "acme"
  project_id   = tfe_project.payments.id
  name         = "payments-prod"
  auto_apply   = false
}

resource "tfe_agent_pool_allowed_workspaces" "payments" {
  agent_pool_id         = tfe_agent_pool.payments_private.id
  allowed_workspace_ids = [tfe_workspace.payments.id]
}

resource "tfe_workspace_settings" "payments" {
  workspace_id   = tfe_workspace.payments.id
  execution_mode = "agent"
  agent_pool_id  = tfe_agent_pool.payments_private.id
  depends_on     = [tfe_agent_pool_allowed_workspaces.payments]
}

resource "tfe_variable_set" "platform_baseline" {
  organization = "acme"
  name         = "platform-baseline"
  description  = "Shared provider and credential baseline for all teams"
}

resource "tfe_project_variable_set" "payments_baseline" {
  project_id      = tfe_project.payments.id
  variable_set_id = tfe_variable_set.platform_baseline.id
}
```

**Bad: ClickOps governance.** Someone manually flips `payments-prod` back to remote execution to debug an agent, then forgets to revert it; the private VPC endpoint is now unreachable and the next plan fails in production. **Good: factory-managed governance.** Execution mode, agent-pool allowlisting, and variable-set attachments live in `tfe_workspace_settings`, `tfe_agent_pool_allowed_workspaces` (require HCP Terraform for Business), and `tfe_project_variable_set` resources reviewed like application code, and any out-of-band edit surfaces as a plan diff on the next factory run [10], [11].

> [!important]
> The `tfe` provider authenticates with a high-privilege token that can create and destroy workspaces and variable sets across the organization. Run it only from a dedicated platform pipeline, use a short-lived token scoped to the platform team, and never let application teams hold tokens that can modify organization-level policy sets [10].

Consider the inheritance model when designing onboarding for a new team.

> [!question]- Think first: why scope agent pools and variable sets through projects rather than attaching them workspace by workspace?
> **Solution:** Project-level attachments create a single inheritance point: new workspaces automatically receive the baselines and the correct execution boundary, while RBAC is enforced at the project layer. Workspace-level manual attachment multiplies configuration drift and makes onboarding fragile.

## Key takeaways

- FDO is a container-native control plane for Kubernetes, Docker, Podman, OpenShift, or Nomad; production `external` and `active-active` modes require external PostgreSQL and object storage, and `active-active` also requires external Redis while high availability lives in those services rather than the application containers.
- HCP Terraform agents eliminate inbound connectivity by executing one Terraform run at a time inside the private network through outbound-only long-poll; isolate pools per trust boundary and rotate pool tokens like root credentials.
- Dynamic provider credentials replace static secrets with phase-scoped OIDC JWTs whose `sub` claim separates `plan` and `apply` identities across Azure, AWS, GCP, and Vault, with matching `PLAN` and `APPLY` environment variables.
- Projects and variable sets centralize RBAC and shared configuration; no-code modules give application teams guardrailed self-service without writing HCL.
- Run tasks gate runs synchronously at `pre_plan`, `post_plan`, `pre_apply`, and `post_apply`; begin advisory and promote to mandatory once false-positive rates are understood.
- Explorer's `workspaces`, `modules`, `providers`, and `tf_versions` views support filtered fleet inventory, while health assessments add drift detection and continuous validation of `check` blocks.
- Manage the platform with the `hashicorp/tfe` provider so workspace vending, agent assignment, no-code modules, and policy sets remain reproducible rather than ClickOps.

## Chapter exam

**Question 1.** Explain why an Active/Active FDO Kubernetes deployment needs Redis in addition to PostgreSQL and object storage.

> [!success]- Show solution
> **Answer:** Redis provides shared caching and background job queue coordination (Sidekiq) across multiple active application replicas. Single-node `disk` and `external` deployments run Redis inside the `terraform-enterprise` container, whereas Active/Active requires an external Redis instance. Workspace run locking is enforced by the control plane and PostgreSQL, not by Redis.
>
> **Why:** Single-node installs can keep cache and queue state in the application container; Active/Active multi-replica deployments need an external shared cache and queue coordinator, making Redis a mandatory production dependency.

**Question 2.** A customer requires that Terraform runs access an internal Vault and private Git server that are unreachable from the internet. What outbound connectivity is needed, and why is no inbound rule required?

> [!success]- Show solution
> **Answer:** The security team inspects outbound firewall logs from the private VPC and sees `tfc-agent` initiating HTTPS 443 connections to HCP Terraform. No inbound rules were added.
>
> **Why:** Agents use an outbound-only pull model; the control plane queues jobs and the agent long-polls for them, so internal Vaults and endpoints never require public exposure.

**Question 3.** A federated credential for Azure is configured with subject `organization:acme:project:payments:workspace:payments-prod:run_phase:plan`. What happens when the apply phase attempts to exchange its OIDC token for a managed identity token?

> [!success]- Show solution
> **Answer:** The `sub` claim encodes `run_phase:plan`, so any token presented during the apply phase has `sub` ending in `run_phase:apply` and fails the plan-only federated credential's subject match.
>
> **Why:** Phase scoping is enforced by the identity provider's trust policy comparing the JWT subject, not by trusting the client to behave; this is least privilege at the token acquisition boundary.

**Question 4.** A run task must block apply whenever estimated cost exceeds budget, but must not block plan execution. Which stage should it attach to, and how does advisory versus mandatory change the outcome?

> [!success]- Show solution
> **Answer:** A mandatory `post_plan` run task returning `failed` blocks the run from advancing to confirmation and apply; an advisory task returns the same verdict but only warns.
>
> **Why:** Stage selection controls timing and mandatory status controls blocking; placing cost, security, or change-ticket gates at `post_plan` lets reviewers see the verdict before approving apply.

**Question 5.** A workspace sets `TFC_AZURE_PROVIDER_AUTH = true` but the `azurerm` provider reports no credentials. The value was added with category `terraform`. Diagnose the error.

> [!success]- Show solution
> **Answer:** `TFC_AZURE_PROVIDER_AUTH=true` must be an `env` variable; category `terraform` exposes it to HCL interpolation rather than the provider's runtime environment, so the provider never sees the dynamic credential configuration.
>
> **Why:** Dynamic credential flags are consumed by the provider process from environment variables injected by HCP Terraform, so category and exact key name are both critical.

**Question 6.** Describe the resources and provider pattern for a workspace-vending factory that onboards a new application team into a dedicated agent pool and baseline variable set.

> [!success]- Show solution
> **Answer:** A workspace-vending factory stores `tfe_project`, `tfe_workspace`, `tfe_agent_pool`, `tfe_variable_set`, and policy attachments in version-controlled HCL executed by a platform pipeline with a scoped token.
>
> **Why:** Managing the platform as code prevents out-of-band changes to execution mode, pool assignment, and credentials, and gives auditability and peer review over every governance change.

**Question 7.** How would you use HCP Terraform Explorer to identify every workspace still running an unsupported provider version, and what governance action follows?

> [!success]- Show solution
> **Answer:** Use the Explorer `providers` view—optionally filtered and sorted over the API—to list provider versions with their workspace lists, and cross-reference the `workspaces` view (filtering the comma-separated `providers` field or failed-check status) to identify affected workspaces. Feed the results into a remediation queue or module-upgrade workflow.
>
> **Why:** Explorer aggregates control-plane metadata across the fleet without state-file scraping, enabling portfolio-level answers about provider currency, Terraform versions, drift, and failing continuous-validation checks.

*Pass bar: score at least 6 of 7, citing the FDO externalized services, agent outbound pull, phase-scoped OIDC subject, and `tfe` provider factory pattern. Continue to [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]] for spaced review.*

## References

1. M. Jones, J. Bradley, and N. Sakimura. *JSON Web Token (JWT)*. RFC 7519, 2015. https://doi.org/10.17487/RFC7519
2. D. Hardt, Ed. *The OAuth 2.0 Authorization Framework*. RFC 6749, 2012. https://doi.org/10.17487/RFC6749
3. S. Rose, O. Borchert, S. Mitchell, and S. Connelly. *Zero Trust Architecture (NIST SP 800-207)*. National Institute of Standards and Technology, 2020. https://doi.org/10.6028/NIST.SP.800-207
4. HashiCorp. *Terraform Documentation*. https://developer.hashicorp.com/terraform/docs
5. HashiCorp. *Terraform Enterprise Deployment (Flexible Deployment Options)*. https://developer.hashicorp.com/terraform/enterprise/deploy
6. HashiCorp. *HCP Terraform Agents*. https://developer.hashicorp.com/terraform/cloud-docs/agents
7. HashiCorp. *HCP Terraform Dynamic Provider Credentials*. https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials
8. HashiCorp. *HCP Terraform Run Tasks*. https://developer.hashicorp.com/terraform/cloud-docs/workspaces/settings/run-tasks
9. HashiCorp. *HCP Terraform No-Code Provisioning*. https://developer.hashicorp.com/terraform/cloud-docs/workspaces/no-code-provisioning/provisioning
10. HashiCorp. *`hashicorp/tfe` Provider*. https://registry.terraform.io/providers/hashicorp/tfe/latest
11. Robert Glenn. *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform*. O'Reilly Media, 2026.
12. HashiCorp. *HCP Terraform Explorer*. https://developer.hashicorp.com/terraform/cloud-docs/workspaces/explorer
13. HashiCorp. *HCP Terraform Health*. https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health
14. HashiCorp. *HCP Terraform Workload Identity Tokens*. https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/workload-identity-tokens

**Next chapter:** Proceed to [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/01_AWS_Terraform_Architecture_IAM_VPC_EC2_EKS_Lambda_And_S3_Locking|01 — AWS Terraform architecture: IAM, VPC, EC2, EKS, Lambda, and S3 locking]] to apply these enterprise controls to a full multi-cloud reference architecture.