---
tags: [terraform, azure, hcp-terraform, terraform-enterprise, tacos, sentinel, opa, spacelift, devops, learning, theme-6]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 9 (HCP Terraform capabilities — Objective 9)"
  - "Robert Hafner, Terraform in Depth, Ch. 6 (cloud block) and Ch. 8 (CD platforms, OIDC, and TACOS comparison)"
  - "Mark Tinderholt, Mastering Terraform, Ch. 18 (Terraform Cloud capability groups and pricing tiers)"
  - "Robert Glenn, Terraform at Scale, Ch. 7 (automation platforms) and Ch. 10 (observability and policy)"
  - "https://developer.hashicorp.com/terraform/cloud-docs"
  - "R. Opdebeeck et al. (2025). An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance. IEEE/ACM MSR 2025. https://doi.org/10.1145/3793302.3793355"
  - "F. Beetz and S. Harrer (2021). GitOps: The Evolution of DevOps? IEEE Software. https://doi.org/10.1109/MS.2021.3119106"
  - "M. Burrows (2006). The Chubby Lock Service for Loosely-Coupled Distributed Systems. USENIX OSDI 2006. https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry. IEEE ICSME 2019. https://doi.org/10.1109/ICSME.2019.00092"
---

# 25. HCP Terraform and TACOS platforms

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Security, testing, and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD, GitOps, and team workflows]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/06_Advanced_Terraform_Test_Mocking_Overrides_And_Continuous_Validation|06 — Advanced terraform test, mocking, overrides, continuous validation, and drift operations]]

> [!abstract] Abstract
> HCP Terraform and TACOS platforms replace ad hoc CI/CD glue with a purpose-built control plane that binds remote state, run history, role-based access control, policy evaluation, and dynamic credentials to each workspace. Empirical studies of Policy-as-Code adoption show that organizations increasingly expect plan-time policy, yet rule maintenance and portability across toolchains remain persistent challenges [1]. GitOps reconciliation principles explain why managed platforms that trigger speculative plans from version control and gate applies with approvals reduce drift compared with manual CLI execution [2]. This chapter analyzes execution modes, hierarchical RBAC, locking semantics, and the TACOS market through the lens of distributed mutual exclusion [3] and industrial IaC adoption constraints [4]. The chapter argues that a workspace is an administrative boundary for state, identity, and governance, whereas a CLI workspace is only a state-file prefix.

**In one sentence:** HCP Terraform and TACOS platforms replace DIY CI/CD plumbing with managed state, speculative PR plans, RBAC, policy gates, private registries, and OIDC dynamic credentials built specifically for infrastructure runs.

If you remember only one thing: an HCP Terraform workspace is a full administrative boundary holding state, variables, run history, and RBAC — completely different from a CLI `terraform workspace` that only prefixes state files inside one shared backend.

> [!info] New to TACOS platforms?
> **TACOS** stands for **Terraform Automation and Collaboration Software**. General CI runners like GitHub Actions know how to run arbitrary shell commands, so you must assemble state locking, PR plan comments, drift schedules, and approval gates yourself. A TACOS platform is a purpose-built control plane for Terraform and OpenTofu that gives you those infrastructure guardrails out of the box.

Figure 1 diagrams the HCP Terraform and TACOS control-plane loop.

```mermaid
flowchart LR
    VCS["Version control<br/>(pull request or merge)"] --> W["Workspace control plane<br/>(state, variables, RBAC, run history)"]
    W --> P["Plan execution<br/>(remote VM or VNet tfc-agent)"]
    P --> G["Governance gates<br/>(Sentinel/OPA, Run Tasks, cost)"]
    G -->|"approved plan"| A["Apply execution<br/>(run-phase OIDC identity)"]
    A --> S["Remote state<br/>(workspace lease serialized)"]
    S --> W
```

*Figure 1: HCP Terraform and TACOS control-plane loop connecting version control triggers, isolated plan and apply execution, governance gates, and lease-serialized remote state.*

## 1. Community vs. HCP Terraform vs. Terraform Enterprise

HashiCorp Terraform ships in three editions, and Exam Objective 9 tests both why teams outgrow the Community CLI and what the managed tiers add.

- **Terraform Community Edition:** The free local CLI binary (`terraform`) paired with a self-managed backend such as `backend "azurerm"`. It gives you no central run history, no built-in RBAC, no team UI, no private module registry, and no native policy or cost-estimation gates unless you build them inside CI/CD.
- **HCP Terraform (formerly Terraform Cloud):** HashiCorp's multi-tenant SaaS control plane at `app.terraform.io`. It hosts remote state, runs plans and applies inside disposable containers, integrates with GitHub/Azure DevOps/GitLab, enforces Sentinel or OPA policies, and exposes a private registry and drift detection (Free tier up to 500 managed resources, plus Standard and Plus paid tiers).
- **Terraform Enterprise (TFE):** A self-hosted distribution of the same platform installed inside your own Azure subscription, VNet, or data center. Organizations choose TFE for strict data residency, air-gapped networks, unlimited concurrency scaling, and custom enterprise compliance controls.

Notice a crucial ecosystem split: **HCP Terraform and TFE support HashiCorp Terraform only** (BSL-licensed from Terraform 1.6 onward), whereas competing TACOS platforms added first-class **OpenTofu** support after the 2023 license change. Industry studies of IaC adoption document that heterogeneous toolchains persist across organizations, which explains why platform portability has become a first-order selection criterion alongside feature coverage [4].

*Table 1: HashiCorp Terraform editions compared across hosting, state visibility, governance features, and engine compatibility.*

| Capability | Community CLI | HCP Terraform (SaaS) | Terraform Enterprise (Self-hosted) |
|---|---|---|---|
| **Hosting & data residency** | Self-managed runner + `backend "azurerm"` | HashiCorp-managed SaaS (`app.terraform.io`) | Customer-hosted inside your Azure VNet or air-gapped network |
| **State & run visibility** | Blob JSON only; logs live inside CI jobs | Central state, run timeline, drift detection, Explorer | Same as HCP plus custom concurrency, Security Assertion Markup Language (SAML) single sign-on (SSO), and audit trails |
| **Governance & modules** | DIY via GitHub Actions + Trivy/Conftest | Private Registry, RBAC, Sentinel/OPA, Run Tasks | Same as HCP with enterprise SLA and custom private network reachability |
| **Engine compatibility** | Terraform or OpenTofu | HashiCorp Terraform only | HashiCorp Terraform only |

**Migrating from Community to HCP Terraform** follows four predictable steps: map each live directory to an HCP workspace, replace `backend "azurerm" {}` with a `cloud {}` block, run `terraform init` (confirming state copy when prompted), and move `ARM_*` credentials and `.tfvars` values into HCP Variable Sets before connecting VCS triggers.

> [!question]- Think first: Which of the three HashiCorp editions runs OpenTofu, and which one exists for air-gapped, strict data-residency estates?
> **Solution:** Only the Community CLI can drive OpenTofu; HCP Terraform and Terraform Enterprise support HashiCorp Terraform only. Terraform Enterprise is the self-hosted edition for air-gapped networks, custom concurrency, and strict compliance controls.

## 2. How runs start and where they execute

HCP Terraform separates **workflow** (what triggers a run) from **execution mode** (which machine runs `terraform plan` and `terraform apply`). Understanding both dimensions clarifies almost every exam scenario under Objective 9a, while the separation itself mirrors the GitOps reconciliation model where triggers are decoupled from the execution environment [2].

### Three run workflows

1. **VCS-driven (UI/VCS):** Connect a workspace to a Git repository (GitHub, Azure DevOps Services, GitLab, or Bitbucket). Opening a pull request triggers a **speculative plan** (read-only preview posted back to the PR), while merging to the tracked branch triggers a queued plan and apply.
2. **CLI-driven:** Engineers configure a `cloud {}` block in HCL, run `terraform login` (which writes an API token to `~/.terraform.d/credentials.tfrc.json`, or pass `TF_TOKEN_app_terraform_io` in CI), and run `terraform plan` or `apply` locally while execution and state storage happen remotely in HCP. Remember on the exam that `terraform logout` deletes only the local credential file — revoking the token server-side is a separate action in the HCP UI.
3. **API-driven:** External portals, ServiceNow workflows, or custom scripts push configuration versions and trigger runs over the HCP Terraform REST API.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  cloud {
    organization = "contoso-platform"

    workspaces {
      name = "azure-prod-networking"
    }
  }

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

> [!warning] Exam trap
> Inside a `terraform {}` block, **`cloud {}` and `backend "remote" {}` (or `backend "azurerm" {}`) are mutually exclusive**. You can configure `cloud {}` or a single `backend` block, never both in the same root module.

### Three execution modes

*Table 2: HCP Terraform execution modes mapped to plan/apply location, state storage, and Azure deployment fit.*

| Execution mode | Where `plan`/`apply` executes | State storage | Best Azure fit |
|---|---|---|---|
| **Remote (default)** | Disposable managed VMs in HCP Terraform | Managed in HCP | Standard public-endpoint Azure deployments with full team run logs |
| **Local** | Your laptop or custom CI runner | Managed in HCP | Legacy tooling needing local files; loses central run history and speculative PR logs |
| **Agent** | Self-hosted `tfc-agent` container inside your Azure VNet | Managed in HCP | Private-endpoint Azure Key Vaults, AKS private API servers, and firewalled backends |

Because **Agent mode** uses pull-based outbound HTTPS polling from inside your Azure VNet (`tfc-agent` running on AKS, Azure Container Instances, or a VM), your firewall never needs inbound ports open to the internet. That solves the same private-endpoint reachability problem that self-hosted GitHub Actions runners solve in DIY pipelines.

> [!question]- Think first: Your Key Vault and AKS API server sit behind private endpoints, and the security team refuses inbound firewall rules. Which HCP execution mode works, and why?
> **Solution:** Agent execution mode, with `tfc-agent` deployed inside the Azure VNet. The agent polls HCP Terraform over outbound HTTPS, so plans and applies run inside the private network without any inbound port.

## 3. Hierarchy, RBAC, and workspace locking

HCP Terraform organizes governance cleanly from top to bottom, matching Objective 9b (see Figure 2):

```mermaid
flowchart TD
    ORG["Organization (billing, policies, private registry, SSO)"]
    PROJ["Project (business unit or environment group, inherited permissions)"]
    WS["Workspace (state, variables, run history, lock)"]
    TEAM["Teams and RBAC (Read, Plan, Write, Admin)"]
    ORG --> PROJ
    PROJ --> WS
    ORG --> TEAM
    TEAM --> PROJ
    TEAM --> WS
```

*Figure 2: HCP Terraform governance hierarchy linking organizations, projects, workspaces, and team RBAC scopes.*

- **Organization:** The top-level tenant boundary holding billing, global variable sets, Sentinel/OPA policy sets, notifications, and the private registry.
- **Projects:** Logical folders grouping workspaces (for example, `platform-core` vs. `payments-prod`) so teams inherit permissions across all workspaces in a domain.
- **Workspaces:** Self-contained execution units holding one state file, workspace variables, variable sets, VCS trigger settings, and an immutable run audit log.
- **Teams and RBAC:** Organization owners invite users via email and assign them to teams with granular permissions (`Read`, `Plan`, `Write`, `Admin`, or custom permissions) at the organization, project, or workspace scope.

Two locking concepts sound identical on paper and cause classic exam errors:

- **Workspace locking (HCP UI/API feature):** An operator manually locks a workspace in HCP Terraform to freeze **all** new runs (UI, VCS, CLI, and API) during an incident or maintenance window until explicitly unlocked.
- **CLI `terraform force-unlock <LOCK_ID>`:** Releases an orphaned state-file lease lock (for example, after a crashed local or `backend "azurerm"` run) using the exact lock ID printed in the error message.

Distributed lock services establish that a lease grants exclusive ownership of a critical section for at most one holder at a time, with explicit release or expiration [3]. HCP workspace isolation extends that mutual exclusion to a full administrative boundary, formalized as the per-workspace concurrency invariant:

$$
\bigl|\{\, r \in \mathcal{R}(w) : \text{lock}(r, t) = 1 \,\}\bigr| \le 1
$$

where $\mathcal{R}(w)$ is the set of runs targeting workspace $w$, $\text{lock}(r,t) \in \{0,1\}$ indicates whether run $r$ holds the workspace state lock at time $t$, and the cardinality bound guarantees at most one concurrent state-mutating run per workspace. The invariant covers CLI, VCS, UI, and API triggers uniformly, independent of which execution mode performs the work.

**Bad:** Treating `terraform workspace new prod` in the CLI as equivalent to an HCP workspace, sharing one `azurerm` storage credential across `dev` and `prod` while hoping nobody forgets `terraform workspace select`.

**Good:** In HCP Terraform, assigning separate projects, teams, and OIDC workload identities per workspace so a developer with `Plan` access on `payments-prod` cannot trigger applies or read another project's secrets.

> [!question]- Think first: An operator must freeze every run on a workspace during an incident, while a crashed CLI run left an orphaned state lease. Which two mechanisms apply, and why are they different?
> **Solution:** Workspace locking in HCP Terraform freezes all UI, VCS, CLI, and API runs until explicitly unlocked. `terraform force-unlock <LOCK_ID>` releases one orphaned state-file lease from a crashed local or `backend "azurerm"` run using the exact lock ID.

## 4. Private Registry, Run Tasks, policy, cost, and OIDC

Beyond remote execution, HCP Terraform bundles five enterprise governance features that DIY pipelines otherwise assemble from multiple tools.

### Private registry

Every organization includes a **Private Registry** sharing the same discovery UI as the public Terraform Registry, restricted strictly to authenticated organization teams. To publish a module to the Private Registry cleanly, follow HashiCorp's repository rules:

1. Hold admin access on the connected Git repository so HCP can register a webhook.
2. Name the repository **`terraform-<PROVIDER>-<NAME>`** (for example, `terraform-azurerm-spoke-vnet`).
3. Tag releases using **Semantic Versioning** (`v1.2.0` or `1.2.0`), because registry `version = "~> 1.2"` constraints resolve only against SemVer tags.

### Run tasks

**Run Tasks** call external HTTP webhooks synchronously during a workspace run's lifecycle. Unlike native policy checks, Run Tasks delegate verification to third-party services (for example, Snyk, Prisma Cloud, Wiz, or an internal configuration management database (CMDB) compliance check) at four exact stages:

- **`pre-plan`** — validates configuration or repository metadata before Terraform calculates a plan.
- **`post-plan`** — inspects the generated plan JSON (after plan, before apply) for security, compliance, or cost gates.
- **`pre-apply`** — runs immediately before apply starts (after approvals/policy checks) for final change-window verification.
- **`post-apply`** — verifies deployed state or notifies external inventory/monitoring systems after apply succeeds.

Each Run Task is configured as **Advisory** (warn only) or **Mandatory** (fail and halt the run if the external webhook returns failure).

> [!question]- Think first: A team wants an external compliance scanner to block applies right after Terraform finishes planning. Should that be a `validation {}` block, a Sentinel policy, or a Run Task, and at which stage?
> **Solution:** A mandatory Run Task at `post-plan`. `validation {}` only enforces module variable contracts inside HCL, Sentinel evaluates plan and state JSON natively, and Run Tasks call external webhooks at `pre-plan`, `post-plan`, `pre-apply`, or `post-apply`.

### Policy as code: Sentinel vs. OPA

HCP Terraform enforces compliance guardrails **at plan time (between plan and apply)** using **Policy Sets** attached organization-wide or per project/workspace. It supports both HashiCorp's proprietary **Sentinel** language and open-source **OPA (Rego)**. Empirical policy-as-code research finds that adoption is driven by governance consistency at the pipeline boundary, while long-term costs center on maintaining and reviewing policies as environments evolve [1].

*Table 3: Sentinel enforcement levels and their behavior on policy failure.*

| Enforcement level | Behavior on policy failure | Override allowed? | Typical Azure use case |
|---|---|---|---|
| **Advisory** | Logs warning, run continues | Not needed | Tracking deprecated SKU adoption before enforcement |
| **Soft-mandatory** | Halts run before apply | Yes, by authorized users/teams | Blocking missing cost tags unless an on-call lead records an override |
| **Hard-mandatory** | Halts run permanently until fixed | Never | Blocking public Blob access or unencrypted Key Vaults |

Sentinel policies inspect four built-in imports: **`tfplan`** (proposed changes), **`tfconfig`** (HCL configuration), **`tfstate`** (prior state), and **`tfrun`** (workspace, user, cost estimate, and run metadata). Keep the portability trade-off in mind: **Sentinel works only in HCP Terraform and TFE**, whereas **OPA/Rego** policies run identically in HCP, Spacelift, Scalr, env0, and local Conftest/GitHub Actions pipelines.

Below is a compact Sentinel rule checking `tfplan/v2` to forbid public network access on Azure Storage accounts before apply starts:

```sentinel
import "tfplan/v2" as tfplan

storage_accounts = filter tfplan.resource_changes as _, rc {
  rc.type is "azurerm_storage_account" and
  (rc.change.actions contains "create" or rc.change.actions contains "update")
}

main = rule {
  all storage_accounts as _, sa {
    sa.change.after.public_network_access_enabled is false
  }
}
```

The exact same guardrail written in **OPA Rego** operates on `terraform show -json` input (`input.resource_changes`), which makes Rego rules reusable across HCP Terraform, Spacelift, env0, Scalr, and GitHub Actions Conftest gates:

```rego
package terraform.azure.storage

import rego.v1

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_storage_account"
  some action in rc.change.actions
  action in ["create", "update"]
  object.get(rc.change.after, "public_network_access_enabled", true) != false
  msg := sprintf("Storage account %s must disable public_network_access_enabled.", [rc.address])
}
```

### Notifications, run triggers, and drift detection

HCP Terraform also replaces glue scripts between workspaces and chat tools:

- **Notifications:** Send Slack, Microsoft Teams, or generic webhook alerts when a run is queued, needs manual confirmation, errors, or finishes applying.
- **Run Triggers:** Subscribe a downstream workspace (for example, `payments-app-prod`) to an upstream workspace (`platform-connectivity-prod`) so a successful upstream apply automatically queues a downstream plan.
- **Continuous Drift Detection (Plus/Enterprise):** Schedules periodic background refreshes to alert when Azure resources diverge out-of-band, turning Glenn's observability requirement into a built-in dashboard that operationalizes GitOps convergence monitoring [2].

> [!tip] Expert corner
> Never confuse `validation {}` blocks, Run Tasks, and Sentinel/OPA policy sets. Input `validation {}` checks module variable contracts inside HCL, Sentinel/OPA evaluates plan and state JSON natively inside HCP, and Run Tasks call external third-party SaaS webhooks at `pre-plan`, `post-plan`, `pre-apply`, or `post-apply`.

### Cost estimation and dynamic OIDC credentials

**Cost Estimation** calculates estimated monthly resource spend and cost deltas directly inside the HCP run screen between plan and apply. On the exam, remember one detail: **Cost Estimation is an organization-level setting disabled by default**, and it only estimates supported Azure, AWS, and GCP resources with predictable catalog pricing (prefer **Infracost** when you need OpenTofu or GitHub Actions portability).

For Azure authentication, HCP Terraform supports **Dynamic Provider Credentials via OIDC**. Rather than pasting a rotating `ARM_CLIENT_SECRET` into workspace variables, configure a workspace or Variable Set with environment variables so HCP mints a short-lived JWT per phase (`plan` vs. `apply`) and exchanges it with Microsoft Entra ID. The two run phases are deliberately asymmetric in privilege:

$$
\text{Perm}(\text{plan}) \subseteq \text{Perm}(\text{apply})
$$

where $\text{Perm}(\text{plan})$ is the Azure role scope granted to the federated identity for the `run_phase:plan` subject and $\text{Perm}(\text{apply})$ is the role scope granted for `run_phase:apply`. Keeping the plan identity read-only ($\text{Reader}$) and reserving write roles for apply limits the blast radius of a compromised speculative run, and the strict subset relation holds whenever planning genuinely requires less authority than mutation.

```hcl
# Example workspace environment variables (set in HCP Terraform Variable Set)
# TFC_AZURE_PROVIDER_AUTH       = "true"
# TFC_AZURE_RUN_CLIENT_ID       = "22222222-2222-2222-2222-222222222222"
# ARM_TENANT_ID                 = "33333333-3333-3333-3333-333333333333"
# ARM_SUBSCRIPTION_ID           = "00000000-0000-0000-0000-000000000000"
```

In Microsoft Entra ID, your federated identity credential matches the exact HCP subject claim (`organization:<org>:project:<proj>:workspace:<ws>:run_phase:plan` or `apply`). That lets you assign a read-only `Reader` identity for `plan` runs and restrict `Contributor` or `User Access Administrator` exclusively to `apply` runs, while HCP **Explorer** gives platform teams a single cross-workspace query view of providers, modules, and drift across the organization.

Remember two variable rules when migrating into HCP Terraform:

- **HCP workspace variables sit at the highest precedence tier** alongside CLI `-var` / `-var-file` flags, overriding `terraform.tfvars` and `*.auto.tfvars` checked into Git.
- **Terraform Enterprise (TFE) capabilities** matter when regulations prohibit SaaS control planes: self-managed deployment inside your own Azure VNet, active/active clustering, custom private network egress, and air-gapped provider mirrors.

## 5. TACOS platform comparison matrix

HCP Terraform is only one option in the TACOS market. As Robert Hafner observes in *Terraform in Depth*, licensing changes (BSL vs. Mozilla Public License 2.0, MPL-2.0) and existing CI investments push many Azure teams toward OpenTofu-native TACOS platforms or GitHub-native orchestrators. Empirical industry studies similarly report that teams weigh integration fit and operational flexibility heavily when standardizing on multi-tool delivery stacks [4].

*Table 4: TACOS platforms compared by OpenTofu support, execution model, policy engine, cost gate, and organizational fit.*

| Platform | OpenTofu support | Execution / private VNet | Policy engine | Cost gate | Best fit |
|---|---|---|---|---|---|
| **HCP Terraform / TFE** | No (Terraform only) | Remote SaaS or self-hosted `tfc-agent` (TFE self-hosted) | Sentinel and OPA | Native (opt-in) | Organizations standardized on HashiCorp Terraform wanting turnkey SaaS or TFE |
| **Spacelift** | Yes (first-class) | SaaS workers or private worker pools | OPA (plan, push, approval, trigger) | Infracost integration | Teams wanting flexible custom workflows, Ansible/K8s alongside OpenTofu/TF |
| **env0** | Yes (first-class) | SaaS or self-hosted Kubernetes/Docker agent | OPA | Native + Infracost | Self-service environment templates with budget quotas and time-to-live (TTL) teardown |
| **Scalr** | Yes (first-class) | SaaS or self-hosted agents | OPA | Native + Infracost | Enterprises wanting HCP-like hierarchical scopes (`Account -> Env -> Workspace`) with OpenTofu |
| **Atlantis** | Yes (custom binary) | Self-hosted server in your Azure VNet/AKS | Conftest (OPA) via workflow hooks | Infracost plugin | Lean teams wanting PR-comment GitOps (`atlantis plan` / `atlantis apply`) with zero SaaS dependency |
| **Digger** | Yes | Runs directly inside your existing GitHub Actions runners | OPA / Conftest | Infracost | Teams wanting TACOS locking and PR UX without exposing cloud secrets outside GitHub Actions |
| **GitHub Actions + Terragrunt** | Yes | GitHub-hosted or Azure VNet self-hosted runners | Trivy / Checkov / Conftest | Infracost CLI | Engineering orgs already standardized on GitHub Environments who want zero vendor lock-in |

## Key takeaways

- Terraform Community Edition gives you the local engine without central run logs, RBAC, private registry, or policy/cost gates; HCP Terraform adds them as SaaS, and Terraform Enterprise hosts them inside your own network.
- HCP Terraform supports CLI-driven (`cloud {}`), VCS-driven (speculative PR plans + merge runs), and API-driven workflows, executed via Remote, Local, or VNet-internal Agent modes.
- Never confuse CLI `terraform workspace` (prefixes state inside one shared backend) with HCP Terraform workspaces (isolated state, variables, RBAC, run history, and workspace locking).
- Private Registry modules follow `terraform-<provider>-<name>` repository naming and SemVer tags (`v1.2.0`), while Run Tasks invoke external webhooks at `pre-plan`, `post-plan`, `pre-apply`, or `post-apply`.
- Sentinel evaluates `tfplan`, `tfconfig`, `tfstate`, and `tfrun` at plan time with advisory, soft-mandatory, or hard-mandatory modes, while OPA/Rego transfers cleanly across OpenTofu and competing TACOS platforms.
- Dynamic OIDC credentials in HCP Terraform (`TFC_AZURE_PROVIDER_AUTH = "true"`) eliminate static `ARM_CLIENT_SECRET` rotation and can separate read-only plan identities from apply identities.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** (or **6/7** / **6/8**) cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Key Vault and Storage Accounts use private endpoints, so public internet access is blocked, and the team wants HCP Terraform without opening inbound firewall ports. Which execution mode works?

> [!success]- Show solution
> Agent execution mode with `tfc-agent` deployed inside the Azure VNet. The agent pulls work over outbound HTTPS, so plans and applies run inside the private network with no inbound rules.

### Question 2

You add both a `cloud {}` block and a `backend "azurerm" {}` block inside `terraform {}`. What happens on `terraform init`?

> [!success]- Show solution
> Init fails immediately with a configuration error: `cloud {}` and `backend {}` are mutually exclusive, so a root module configures exactly one of them.

### Question 3

Which Sentinel enforcement level stops an apply on policy failure but still lets an authorized security lead record an exception and proceed?

> [!success]- Show solution
> `soft-mandatory`. `advisory` only warns, and `hard-mandatory` blocks until the configuration itself is fixed.

### Question 4

A team wants an external PCI-DSS scanner to run right after `terraform plan` finishes and before any apply approval. Sentinel policy or Run Task, and at which stage?

> [!success]- Show solution
> A mandatory Run Task at the `post-plan` stage. Sentinel executes native policy code inside HCP, while Run Tasks integrate external services by webhook at `pre-plan`, `post-plan`, `pre-apply`, or `post-apply`.

### Question 5

A module is committed as `azure-aks-baseline` and tagged `release-1`. Why does the HCP Terraform Private Registry reject the publish?

> [!success]- Show solution
> Registry modules must follow `terraform-<PROVIDER>-<NAME>` naming (for example, `terraform-azurerm-aks-baseline`) and use Semantic Versioning tags such as `v1.0.0`.

### Question 6

A team runs OpenTofu 1.8+, wants Entra OIDC inside its existing GitHub Actions runners without handing cloud credentials to an external SaaS, and needs only PR locking plus plan comments. Which TACOS options fit?

> [!success]- Show solution
> Digger (runs inside existing GitHub Actions runners with PR locking), Atlantis (self-hosted in your own VNet or AKS), or GitHub Actions plus Terragrunt. HCP Terraform does not support OpenTofu at all.

## References

1. R. Opdebeeck et al. (2025). *An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance.* IEEE/ACM International Conference on Mining Software Repositories (MSR 2025). https://doi.org/10.1145/3793302.3793355
2. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. https://doi.org/10.1109/MS.2021.3119106
3. M. Burrows (2006). *The Chubby Lock Service for Loosely-Coupled Distributed Systems.* 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06). https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems
4. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092

**Next chapter:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/06_Advanced_Terraform_Test_Mocking_Overrides_And_Continuous_Validation|06 — Advanced terraform test, mocking, overrides, continuous validation, and drift operations]] — prove configurations with credential-free mocked tests, surgical overrides, and severity-classified drift pipelines.
