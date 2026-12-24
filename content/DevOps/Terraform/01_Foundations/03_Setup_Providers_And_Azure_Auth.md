---
tags: [terraform, opentofu, azure, azurerm, devops, learning, auth, providers]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Mark Tinderholt, Mastering Terraform, Ch. 1 and Ch. 10"
  - "Robert Hafner, Terraform in Depth, Ch. 1-2"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 2 and Ch. 7"
  - "Dhanasekaran & Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 3"
  - "AzureRM provider documentation, version 4.x"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), Zero Trust Architecture, NIST SP 800-207"
  - "R. Ward and B. Beyer (2014), BeyondCorp: A New Approach to Enterprise Security, USENIX ;login: 39(6)"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, ICSME 2019"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, ICSE 2020"
---

# 3. Setup, providers, and Azure auth

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 1 — Foundations|Foundations]] · Prev: [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture|2. Terraform workflow and architecture]] · Next: [[DevOps/Terraform/01_Foundations/04_IaC_Ecosystem_Comparison_Pulumi_Crossplane_Bicep_Ansible|04 — IaC ecosystem comparison: Terraform, OpenTofu, Pulumi, Crossplane, Bicep, and Ansible]]

> [!abstract] Abstract
> Reproducible Terraform execution depends on a verifiable supply chain that pins the engine, constrains provider versions, and commits cryptographic lock hashes before any cloud call occurs. Zero trust architecture treats every request as untrusted until identity is verified and least privilege is enforced [1], an approach first demonstrated at enterprise scale by BeyondCorp's shift from network-perimeter trust to identity- and context-verified access [2]. Industry studies show that multi-tool IaC workflows increase maintenance burden unless tool versions and interfaces are controlled explicitly [3], and real-world defect taxonomies classify provider and configuration-data mismatches as recurring failures [4]. This chapter pins Terraform or OpenTofu, decodes `azurerm ~> 4.0` constraints and the lock file, dissects the provider's mandatory blocks, evaluates the four-rung Azure authentication ladder from a stored-secret concession to passwordless OIDC federation, and ends with a copy-paste first deployment.

**In one sentence:** You pin Terraform or OpenTofu, pin every provider with a lock file your whole team shares, and authenticate to Azure through the strongest identity your context allows — ideally a passwordless one.

**If you remember only one thing:** reproducibility is a discipline, not a default — pin the CLI, pin the providers, commit the lock file, and never store a long-lived Azure secret you could replace with a federated identity.

> [!info] New to a provider?
> A **provider** is the plugin that translates your HCL into calls against one API. The `azurerm` provider translates to Azure Resource Manager, the `random` provider generates values locally, and Terraform Core itself knows none of these APIs. Installing Terraform without providers gives you an engine with no translators.

```mermaid
flowchart LR
    A["Version file (.terraform-version or .opentofu-version)"] --> B["Pinned engine (Terraform or OpenTofu)"]
    B --> C["Provider constraint (~> 4.0) plus lock hashes"]
    C --> D["azurerm provider plugin"]
    E["Azure identity (CLI, managed identity, or OIDC)"] --> D
    D --> F["Azure Resource Manager APIs"]
```

*Figure 1: The reproducible Terraform supply chain from pinned engine and locked provider to authenticated Azure API calls.*

## 1. Install and pin Terraform or OpenTofu

Install Terraform 1.10 or later (or OpenTofu 1.8 or later) from the HashiCorp or OpenTofu release archives, your operating system package manager, or a version manager. Package managers are convenient until they lag the release you need, which is why serious teams pin versions explicitly.

Two version managers dominate day-to-day work. **tfenv** manages Terraform versions, and **tenv** manages Terraform and OpenTofu side by side, which matters when CI validates both engines. Either tool reads a version file in your repository root so every developer and pipeline runs the same binary, as the supply chain in Figure 1 begins.

```bash
# Example tenv workflow: install the pinned engine for this repo
tenv install
terraform version
tofu version
```

Commit exactly one version file per engine you use. A `.terraform-version` file pins Terraform, and an `.opentofu-version` file pins OpenTofu, and both files contain nothing but a version string such as `1.12.2` or `1.10.0`.

**Bad:** Every developer installs whatever `apt` or Homebrew served this month, and bugs appear on one laptop only.

**Good:** The repository pins the engine version, tenv or tfenv installs it on demand, and CI asserts the same version before it runs a single plan.

> [!question]- Think first: Your laptop has Terraform 1.12 and CI has OpenTofu 1.9, and both run the same root. What file or tool keeps the engines aligned, and where does each engine read its version?
> **Solution:** Commit a version file per engine — `.terraform-version` for Terraform and `.opentofu-version` for OpenTofu — and let tenv or tfenv install the pinned binary. Each engine reads its own file, so both files must exist and stay in the repository.

Install the HashiCorp Terraform VS Code extension for HCL syntax highlighting, completion driven by provider schemas, and inline `terraform init` support. The extension improves editing speed, but it never replaces `terraform fmt` and `terraform validate` in CI.

> [!tip] Expert corner
> Use a Makefile or task runner that selects the engine with `TF_ENGINE=terraform` or `TF_ENGINE=tofu` and skips version switching in CI, where the pipeline image already pins the binary. One entrypoint keeps local and pipeline behavior identical.

## 2. The `terraform {}` settings block

Every root module opens with a `terraform {}` block that declares engine and provider requirements before any resource exists. Two arguments inside it cause most beginner confusion, so separate them cleanly.

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}
```

`required_version` constrains the **Terraform CLI binary only**, answering which engine versions may run this code while saying nothing about provider versions, because providers are separate plugins with their own releases.

`required_providers` constrains the **provider plugins**. Each entry binds a local name (the prefix you type, such as `azurerm`) to a source address and a version constraint, and `init` cannot even start until every required provider resolves.

Inside this block you also declare the backend (`backend "azurerm"` in Theme 3) and, on hosted platforms, the `cloud {}` block. Backend and cloud blocks never reference variables or data sources, because the backend must be configured before Terraform can evaluate anything.

> [!warning] Exam trap
> If a question says "`required_version` was raised but the provider did not upgrade," that is correct behavior, not a bug. Core and providers version independently, and the lock file in Section 5 records provider truth.

## 3. Registry tiers: where providers come from

When `init` resolves a source such as `hashicorp/azurerm`, it defaults to the public Terraform Registry at `registry.terraform.io` and downloads the newest provider matching your constraints (or the exact version your lock file already selects). That registry sorts providers into the tiers summarized in Table 1, which you should recognize on sight.

*Table 1: Terraform Registry provider tiers and their trust signals.*

| Registry tier | Maintained by | Trust signal | Example posture |
|---|---|---|---|
| Official | HashiCorp directly | Highest; shipped and supported by HashiCorp | `hashicorp/azurerm`, `hashicorp/random` |
| Partner | The cloud partner, verified by HashiCorp | Verified publisher, partner-maintained | Major cloud-service providers |
| Community | Anyone in the community | No verification; inspect source and releases yourself | Niche APIs and experimental services |
| Archived | Nobody; marked deprecated or unmaintained | Warning — the upstream API may be gone | Migrate off before it breaks you |

Treat tier as a risk input rather than a verdict. Community providers power legitimate niche integrations, but they demand extra scrutiny because unverified supply chains undermine reproducibility: read the source repository, check recent releases, and test upgrades in a sandbox before production.

Private registries exist for exactly this governance reason. HCP Terraform and self-hosted mirrors let an organization publish vetted providers and modules internally, so teams consume approved versions instead of whatever the public registry served yesterday.

> [!question]- Think first: A team wants to use a community provider for a niche Azure API. What extra due diligence should they perform, and what governance option keeps the estate on vetted versions?
> **Solution:** Community providers are unverified, so inspect the source repository, check recent releases and maintenance activity, and test upgrades in a sandbox. A private registry mirroring vetted providers and modules lets teams consume approved versions instead of public latest releases.

## 4. Version constraint math

Constraints look friendly and bite precisely. Master the operators, then master the one operator — the pessimistic operator `~>` — because it counts segments, as Table 2 shows.

*Table 2: Provider version constraint operators and accepted ranges.*

| Constraint | Meaning | Requires at least | Rejects |
|---|---|---|---|
| `= 4.20.0` or bare `4.20.0` | Exactly this version | 4.20.0 | Everything else |
| `!= 4.20.0` | Anything except this version | All others | 4.20.0 only |
| `>= 4.0.0, < 5.0.0` | A range; commas mean AND | 4.0.0 | Below 4.0.0 and 5.0.0 and above |
| `~> 4.0` | Pessimistic, two segments given | 4.0.0 | 5.0.0 and above |
| `~> 4.20.0` | Pessimistic, three segments given | 4.20.0 | 4.21.0 and above |

The `~>` rule is that only the **rightmost specified segment** may increase. Formally, for a selected provider version $v$, the two most common study-track constraints denote half-open intervals:

$$\begin{aligned}
\texttt{\~> 4.0} &\;\equiv\; 4.0.0 \le v < 5.0.0 \\
\texttt{\~> 4.20.0} &\;\equiv\; 4.20.0 \le v < 4.21.0
\end{aligned}$$

Here $v$ is the resolved provider version and $[a, b)$ denotes the set of versions at least $a$ and strictly below $b$. Work the examples until they are reflexes: `~> 4.0` accepts 4.20.0 and 4.99.1 but rejects 5.0.0, which is why this study track pins `azurerm ~> 4.0` for a whole major line.

`~> 4.20.0` accepts 4.20.7 but rejects 4.21.0, freezing you to patch fixes inside one minor release, and `~> 2.1` accepts 2.9.0 but rejects 3.0.0 by the same rightmost-segment rule.

**Bad:** You write `~> 4.20` expecting patch-only fixes and wake up to a minor-release behavior change in CI.

**Good:** You choose the segment count deliberately — `~> 4.0` for a major line with reviewed upgrades, or `~> 4.20.0` when you truly want patches only.

For `required_version`, Brikman's production guidance is to pin the minor or patch for shared roots and upgrade Terraform deliberately. A permissive `>= 1.10, < 2.0` is a fine floor for a learning track, but a team root should record the exact engine its lock file was validated against.

> [!warning] Exam trap
> The classic distractor swaps `~> 4.0` with `~> 4.0.0`. The first allows `< 5.0.0`; the second allows only `< 4.1.0`. Segment counting is the entire question.

## 5. `.terraform.lock.hcl` discipline

Constraints express intent, while the **dependency lock file** `.terraform.lock.hcl` records exact selected versions plus cryptographic hashes for every provider. `terraform init` creates or updates it, and you commit it to Git like source code.

```bash
terraform init                # create or refresh .terraform.lock.hcl
terraform init -upgrade       # re-resolve to newest matching versions, rewrite the lock
terraform init -lockfile=readonly   # CI mode: fail if the lock would change
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=windows_amd64
```

Each command answers a different operational need. Plain `init` honors your committed lock so a teammate gets byte-identical providers, and `init -upgrade` deliberately re-resolves constraints and rewrites the lock, which is how provider upgrades enter a repository — through a reviewed pull request, never by accident. Industry evidence on IaC adoption shows that teams routinely combine multiple tools, which makes an explicit lock file the contract that keeps developer machines, CI runners, and security scanners aligned [3].

`-lockfile=readonly` turns the lock into a CI gate. If a pull request would change selected provider versions, the pipeline fails instead of silently downloading something new, so unreviewed upgrades cannot slip through a green check.

Multi-OS teams need one extra step. By default `init` records hashes only for the platform that ran it, so a Windows developer running `init -lockfile=readonly` can fail with a lock written only on macOS. Regenerate multi-platform hashes with `terraform providers lock -platform=...` for every operating system and architecture your team uses, and commit the result.

> [!tip] Expert corner
> Modules are not recorded in the lock file — only providers are. Pin module versions in configuration with registry `version` arguments or Git `?ref=vX.Y.Z` tags, and read the lock file diff in every upgrade pull request before you merge.

**Bad:** A developer runs `init -upgrade` on a Friday, commits only the `.tf` change, and CI resolves a different provider on Monday.

**Good:** The lock file and the constraint change land in the same pull request, reviewers read the version diff, and CI runs with `-lockfile=readonly`.

> [!question]- Think first: A pull request adds a new provider without regenerating `.terraform.lock.hcl`, and CI runs `terraform init -lockfile=readonly`. What happens, and why is that the intended behavior?
> **Solution:** `init` fails because resolving the new provider would change the lock file, which readonly mode forbids. That gate forces the author to commit the resolved lock and hashes in the same reviewed pull request, so unreviewed provider versions cannot enter the pipeline.

## 6. `azurerm` 4.x anatomy

The AzureRM provider, `hashicorp/azurerm ~> 4.0`, carries several mandatory quirks that differ sharply from AWS and GCP habits. Tinderholt's Azure chapters build the same anatomy from worked examples, and 4.x hardens the requirements.

### Subscription-scoped and region-less

An `azurerm` provider block authenticates to one **Azure subscription** and covers every region inside it. There is no region argument on the provider, unlike the AWS provider's `region` or the GCP provider's `project` and `region` pair.

Each resource then carries its own `location`, because the subscription is the security and billing boundary while regions are deployment choices. To target more than one subscription you use provider aliases, but the alias selects the subscription (and its authentication), never the region — each resource's `location` still selects its region.

### Mandatory `subscription_id` and `features {}`

```hcl
provider "azurerm" {
  subscription_id = "00000000-0000-0000-0000-000000000000"
  features {}
}
```

You must tell the provider which subscription to target, either with `subscription_id` in the block or with the `ARM_SUBSCRIPTION_ID` environment variable. The provider refuses to guess, because an ambiguous subscription means resources landing in the wrong billing boundary.

The empty `features {}` block is mandatory in modern `azurerm` releases. It opts you into the provider's feature-flag surface, which currently governs behaviors such as preventing accidental deletion of resource groups. An empty block means "accept the defaults," and omitting the block fails validation in 4.x.

### Top-level `resource_provider_registrations`

Version 4.x moved automatic resource-provider registration to a top-level provider argument.

```hcl
provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"
  features {}
}
```

`"core"` registers the core Azure resource providers your resources need, instead of forcing you to register dozens of providers by hand in the portal. The argument lives at the provider level, never inside `features {}`, and swapping it for `"none"` is a deliberate hardening choice for locked-down landing zones.

> [!warning] Production trap
> Two 4.x renames catch upgraders from 3.x. Key Vault uses `rbac_authorization_enabled = true` instead of the old `enable_rbac_authorization`, and `azurerm_storage_container` takes `storage_account_id` instead of a storage account name. Copying 3.x snippets into a 4.x root fails on both.

Rename and schema mismatches like these belong to the configuration-data category of IaC defects documented in empirical taxonomies [4], which is why a pinned provider version and a `validate` gate catch them earlier than a failed apply.

## 7. The 4-rung Azure authentication ladder

Azure offers four authentication paths for Terraform, and they form the ladder in Figure 2 from convenient to passwordless. Climb as high as your context allows, and treat every rung below the top as a temporary concession, consistent with the zero trust principle that no access is implicitly trusted by network location [1].

```mermaid
flowchart TD
    A["Rung 1: Azure CLI (az login) - human interactive only"] --> B["Rung 2: Service principal - CI with stored secret"]
    B --> C["Rung 3: Managed identity - workloads on Azure"]
    C --> D["Rung 4: OIDC workload identity federation - passwordless CI"]
```

*Figure 2: The four-rung Azure authentication ladder from interactive CLI sign-in to passwordless OIDC federation.*

*Table 3: Azure authentication rungs, their storage of secrets, and their intended contexts.*

| Rung | Mechanism | Where it fits | Secret stored? | Verdict |
|---|---|---|---|---|
| 1. Azure CLI | `az login` caches a user token locally | Your laptop, learning and sandbox work | No long-lived secret; interactive sign-in | Fine for humans, forbidden in pipelines |
| 2. Service principal | Entra application registration with a client secret in `ARM_CLIENT_SECRET` | Legacy CI that cannot federate yet | Yes — a long-lived secret to rotate and guard | Works everywhere, weakest rung in CI |
| 3. Managed identity | Azure-hosted identity issued to a VM, App Service, or pipeline runner with no secret | Workloads and runners deployed on Azure | No secret exists to store | Excellent inside Azure |
| 4. OIDC federation | CI presents a short-lived OpenID Connect token; Entra exchanges it for access | GitHub Actions and Azure DevOps on hosted runners | No — tokens live for minutes | The production target |

> [!question]- Think first: A team runs Terraform from a self-hosted GitHub Actions runner hosted on an Azure VM. Which rung can they use for that runner, and why is it better than a service-principal secret?
> **Solution:** Rung 3, managed identity: Azure issues and rotates the identity for the Azure-hosted runner, so no secret is stored anywhere. A service principal still requires a long-lived client secret to create, store, and rotate.

### Rung 1: Azure CLI for humans

Running `az login` and then `terraform plan` works because the `azurerm` provider reuses your Azure CLI session when no better credential is configured. This is the fastest way to learn, and the correct way to iterate in a sandbox subscription.

It is also a personal identity. Your own Entra account, with your own permissions, must never apply production changes from a laptop, because attribution, revocation, and off-hours access all become unmanageable — the very perimeter-based assumptions that BeyondCorp and zero trust architectures replace with explicit identity verification per request [1], [2].

### Rung 2: Service principal with a client secret

The classic CI pattern creates an Entra app registration and its **service principal** in the tenant, grants the service principal scoped role assignments, and stores its secret as `ARM_CLIENT_SECRET` alongside `ARM_TENANT_ID`, `ARM_SUBSCRIPTION_ID`, and `ARM_CLIENT_ID`. Tinderholt's book models this pattern throughout, with a separate service principal per job — Terraform, Packer, and Docker push each getting least-privilege assignments.

**Bad:** One god-mode service principal secret lives in every pipeline, rotates never, and can write to every subscription.

**Good:** Each pipeline identity holds only its root's permissions, secrets live solely in your CI secret store, and rotation is a scheduled runbook task.

### Rung 3: Managed identity for Azure-hosted workloads

A **managed identity** is an identity Azure provisions and rotates for you. Attach a user-assigned managed identity to a virtual machine or App Service, grant it Key Vault or storage roles, and the workload authenticates with short-lived tokens. No secret exists anywhere for an attacker to steal.

For Terraform itself, managed identity shines when the runner lives on Azure — an Azure-hosted agent acquires tokens with `use_msi` on the backend and provider, again with nothing stored.

### Rung 4: Passwordless OIDC workload identity federation

The top rung removes the secret entirely, as Figure 3 shows. Your CI platform (GitHub Actions, Azure DevOps, GitLab) mints a short-lived OIDC token describing the exact repository, branch, and workflow, and Entra workload identity federation exchanges that token for Azure access with `use_oidc = true`.

```mermaid
flowchart LR
    A["CI runner (GitHub Actions)"] -->|"mints OIDC token"| B["Entra ID workload identity federation"]
    B -->|"verifies issuer, subject, audience"| C["Short-lived Azure access token"]
    C --> D["azurerm provider (use_oidc = true)"]
    D --> E["Azure Resource Manager APIs"]
```

*Figure 3: Passwordless OIDC token exchange from CI runner to Entra ID and short-lived Azure access.*

The security gain is bounded in time. For a token with issuance time $t_{\text{iat}}$ and expiry time $t_{\text{exp}}$, the validity window satisfies:

$$T_{\text{token}} = t_{\text{exp}} - t_{\text{iat}} \ll T_{\text{secret}}$$

Here $T_{\text{token}}$ is the OIDC token lifetime (minutes), $T_{\text{secret}}$ is the lifetime of a stored service-principal secret between rotation events (days or longer), $t_{\text{iat}}$ is the token issuance timestamp, and $t_{\text{exp}}$ is its expiry timestamp. A stolen federated token therefore expires before it can be stockpiled, in contrast to a client secret whose exposure persists until an operator rotates it.

```hcl
provider "azurerm" {
  tenant_id       = "00000000-0000-0000-0000-000000000000"
  subscription_id = "00000000-0000-0000-0000-000000000000"
  client_id       = "00000000-0000-0000-0000-000000000000"
  use_oidc        = true
  features {}
}
```

Federation subjects are the security contract. Bind the federated credential to one repository and one branch (or environment), so a token minted anywhere else is worthless. Authentication proves who the runner is; role assignments still decide what it may touch, so scope each federated identity to its subscription and resource groups.

> [!warning] Exam trap
> "Which Azure auth method stores no secret in CI?" is always Rung 4, OIDC workload identity federation. Azure CLI is interactive-only, a service principal stores a secret, and managed identity applies to Azure-hosted workloads rather than hosted CI runners minting tokens.

Environment variables still play a supporting role on every rung. Set `ARM_SUBSCRIPTION_ID` and `ARM_TENANT_ID` as plain (non-secret) pipeline variables, keep only true secrets in secret stores, and never write credentials into provider blocks or `.tfvars` files committed to Git.

## 8. Your first Azure deployment, copy-paste ready

Theory ends here. The following root creates one resource group and one storage account with a globally unique name, and it walks the full workflow from note 2. Save it as `main.tf` in an empty folder.

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"
  features {}
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
}

resource "azurerm_resource_group" "app" {
  name     = "rg-tfapp-prod-euwe"
  location = "West Europe"

  tags = {
    environment = "prod"
    owner       = "platform"
  }
}

resource "azurerm_storage_account" "app" {
  name                     = "sttfappprodeuwe${random_string.suffix.result}"
  resource_group_name      = azurerm_resource_group.app.name
  location                 = azurerm_resource_group.app.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = {
    environment = "prod"
    owner       = "platform"
  }
}
```

Storage account names must be globally unique across all of Azure and contain only lowercase letters and numbers, which is why the `random_string` suffix exists. The suffix is computed once, stored in state, and stable across later plans. Delete state and you mint a new suffix and a forced replacement, so guard your state file accordingly.

> [!info] New to random_string?
> The `random` provider creates values that exist only in state. That sounds useless until you meet a naming rule like Azure's global storage namespace, where a random suffix is the difference between a five-minute apply and a name-collision failure.

Replace the placeholder subscription GUID with your real subscription ID, or delete the `subscription_id` line and export `ARM_SUBSCRIPTION_ID` instead. Sign in with `az login` for this first local run, then execute the workflow exactly as note 2 prescribes.

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

Read the saved plan before applying. You expect three creates and the summary "Plan: 3 to add, 0 to change, 0 to destroy." On this first plan the storage account name shows as known after apply, because `random_string` generates its suffix only during `apply` and stores it in state for every later plan. Apply the saved file itself, never a freshly re-planned variant.

Verify the result without trusting the tool: run `az group show --name rg-tfapp-prod-euwe` and `az storage account list --resource-group rg-tfapp-prod-euwe`, then run `terraform plan` again and confirm it reports no changes. That empty second plan is the Golden Rule passing its smallest possible test.

When you finish learning, tear the lab down cleanly and prove the teardown.

```bash
terraform plan -destroy -out=destroy.tfplan
terraform apply destroy.tfplan
terraform plan
```

**Bad:** You walk away from a deployed lab storage account, and the random suffix you forgot becomes a recurring line on the subscription bill.

**Good:** You destroy through a reviewed destroy plan, confirm an empty post-destroy plan, and keep only the code so the experiment is reproducible tomorrow.

> [!tip] Expert corner
> Notice what this first root does not yet contain: no remote backend, so state lives on your laptop. That is correct for a first run and unacceptable for a team. Theme 3 moves this exact code onto the `azurerm` Blob backend with native lease locking and OIDC authentication.

## Key takeaways

- Pin the engine with tenv or tfenv plus `.terraform-version` or `.opentofu-version`, and edit with the Terraform VS Code extension without trusting it for validation.
- `required_version` constrains the CLI only, while `required_providers` binds local names to sources and provider version constraints.
- Registry tiers run Official, Partner, Community, and Archived — calibrate scrutiny to the tier, and prefer a private registry for governed estates.
- Version constraints reward segment counting: `~> 4.0` allows `< 5.0.0`, while `~> 4.20.0` allows only `< 4.21.0`.
- Commit `.terraform.lock.hcl`, upgrade with `init -upgrade` through review, gate CI with `-lockfile=readonly`, and record multi-OS hashes with `terraform providers lock`.
- `azurerm` is subscription-scoped and region-less, demands `subscription_id` or `ARM_SUBSCRIPTION_ID`, demands `features {}`, and takes `resource_provider_registrations` at the top level.
- Climb the auth ladder deliberately: Azure CLI for humans, service principals only as a legacy bridge, managed identity on Azure, and OIDC federation for passwordless CI.
- Your first deployment proves the whole loop: `init`, `validate`, plan to a saved file, apply that file, verify with an empty plan, and destroy through a reviewed plan.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Your laptop runs provider 4.44 while CI runs 4.20 against the same code. Which file or command discipline failed?

> [!success]- Show solution
> **Answer:** The committed `.terraform.lock.hcl` was ignored or not shared. Commit the lock file, honor it with plain `init`, and gate CI with `-lockfile=readonly` so selections cannot drift silently.
>
> **Why:** Constraints define a range, while the lock file records the exact selected version and hashes; without it each machine resolves its own match.

### Question 2

Which `azurerm` constraint accepts 4.57.0 but rejects 5.0.0, and which accepts only 4.20.x patches?

> [!success]- Show solution
> **Answer:** `~> 4.0` accepts 4.57.0 and rejects 5.0.0, because the rightmost of two segments may rise. `~> 4.20.0` accepts only versions at least 4.20.0 and below 4.21.0.
>
> **Why:** With `~>`, only the rightmost written segment may increment, so the segment count changes the promise entirely.

### Question 3

A pipeline fails with "features block is required" after a provider upgrade. What is missing?

> [!success]- Show solution
> **Answer:** The mandatory `features {}` block in the `azurerm` provider configuration. Add the empty block — with your `subscription_id` and top-level `resource_provider_registrations` — and re-run `init` and `validate`.
>
> **Why:** Modern `azurerm` releases use `features {}` to opt into default provider behaviors and fail validation when the block is absent.

### Question 4

Rank these for a hosted GitHub Actions production pipeline: stored service-principal secret, `az login` token, OIDC workload identity federation.

> [!success]- Show solution
> **Answer:** OIDC federation is strongest because it stores no secret and binds trust to repo and branch. The service principal works but stores a rotatable secret, and `az login` is for interactive human use only.
>
> **Why:** The authentication ladder ranks rungs by how long a credential survives theft; OIDC tokens live for minutes, service-principal secrets live until rotated, and an interactive token is tied to a person.

### Question 5

A teammate on Windows cannot `init` from the committed lock file that works on macOS. What command fixes it?

> [!success]- Show solution
> **Answer:** `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=windows_amd64` for every platform in use, then commit the regenerated lock file.
>
> **Why:** `init` records provider hashes only for the platform that ran it, so a lock generated on macOS lacks the Windows hashes and fails readonly verification.

### Question 6

Your first lab applies cleanly, but next month the storage account name collides on a rebuild. Which design element prevented this, and how does it stay stable?

> [!success]- Show solution
> **Answer:** The `random_string` suffix makes the globally unique name collision-resistant, and state stores the suffix so later plans reuse it instead of minting a new name each run.
>
> **Why:** Azure storage account names share one global namespace; persisting the random value in state keeps plans idempotent while still giving each new lab root a unique name.

### Question 7

Write the `azurerm` provider block skeleton for a passwordless GitHub Actions pipeline using OIDC, including the mandatory pieces.

> [!success]- Show solution
> **Answer:** Configure `tenant_id`, `subscription_id`, `client_id`, `use_oidc = true`, and `features {}`:
>
> ```hcl
> provider "azurerm" {
>   tenant_id       = "00000000-0000-0000-0000-000000000000"
>   subscription_id = "00000000-0000-0000-0000-000000000000"
>   client_id       = "00000000-0000-0000-0000-000000000000"
>   use_oidc        = true
>   features {}
> }
> ```
>
> **Why:** `use_oidc` tells the provider to exchange the runner's short-lived OIDC token for Azure access, so no client secret is stored; `features {}` and the subscription identity remain mandatory in 4.x.

### Question 8

Your root creates a resource group and a storage account with `random_string`. A colleague deletes the local `terraform.tfstate` and runs `terraform apply` again. What happens and why?

> [!success]- Show solution
> **Answer:** Terraform forgets the prior suffix and resource IDs, generates a new random suffix, and targets a new storage account name while the existing resources become unmanaged orphans. The rebuild is not a clean replacement and leaves the original account behind.
>
> **Why:** State is the mapping between code addresses and real Azure IDs; losing it removes Terraform's memory of what exists, which is why production state lives in a locked remote backend.

## References

1. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST Special Publication 800-207).* National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207
2. R. Ward and B. Beyer (2014). *BeyondCorp: A New Approach to Enterprise Security.* ;login: The USENIX Magazine, 39(6), 6–11. https://www.usenix.org/system/files/login/articles/login_dec14_02_ward.pdf
3. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092
4. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409

**Next chapter:** [[DevOps/Terraform/01_Foundations/04_IaC_Ecosystem_Comparison_Pulumi_Crossplane_Bicep_Ansible|04 — IaC ecosystem comparison: Terraform, OpenTofu, Pulumi, Crossplane, Bicep, and Ansible]] opens the language itself — block anatomy, resource and data-source semantics, meta-arguments, and the reference rules that turn the workflow you just ran into precise, graph-aware code.
