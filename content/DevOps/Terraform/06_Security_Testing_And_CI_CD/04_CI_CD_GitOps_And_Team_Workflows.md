---
tags: [terraform, azure, ci-cd, gitops, github-actions, oidc, terragrunt, azure-devops, devops, learning, theme-6]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 10 (team workflow and Golden Rule)"
  - "Kief Morris, Infrastructure as Code, Ch. 14-16 and Ch. 19 (delivery workflows, build once deploy many, integration patterns)"
  - "Mark Tinderholt, Mastering Terraform, Ch. 6 (GitOps and CI/CD) and Ch. 10-12 (GitHub Actions)"
  - "Robert Glenn, Terraform at Scale, Ch. 7 (automating at enterprise scale) and Ch. 11 (source control failure modes)"
  - "Robert Hafner, Terraform in Depth, Ch. 7-8 (CI/CD, GitOps, and OIDC federation)"
  - "https://learn.microsoft.com/en-us/azure/developer/terraform/authenticate-to-azure-with-service-principal"
  - "F. Beetz and S. Harrer (2021). GitOps: The Evolution of DevOps? IEEE Software. https://doi.org/10.1109/MS.2021.3119106"
  - "M. Burrows (2006). The Chubby Lock Service for Loosely-Coupled Distributed Systems. USENIX OSDI 2006. https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems"
  - "M. Begoug, A. Ouni, and M. Chouchen (2025). How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates. IEEE/ACM MSR 2025. https://doi.org/10.1109/MSR66628.2025.00100"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry. IEEE ICSME 2019. https://doi.org/10.1109/ICSME.2019.00092"
---

# 24. CI/CD, GitOps, and team workflows

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Security, testing, and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code, compliance, and FinOps]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms|HCP Terraform and TACOS platforms]]

> [!abstract] Abstract
> GitOps treats version-controlled declarative state as the single source of truth and delegates all environment convergence to automated reconciliation, a model that maps naturally onto Terraform's plan-and-apply cycle [1]. Because Terraform applies operate on shared mutable cloud state, safe delivery also depends on distributed mutual exclusion and on branch discipline that locking alone cannot provide [2]. Empirical studies of industry adoption show that teams often combine multiple tools and delivery patterns, making reproducible dependency pinning and auditable execution paths decisive for consistency [3], [4]. This chapter analyzes Brikman's Golden Rule, the branching race that defeats state locking, Build Once Deploy Many, Glenn's Automation Ladder, and production GitHub Actions and Azure DevOps pipelines with OIDC federation. The thesis is that shared environments must accept applies exclusively from protected trunk branches through saved-plan promotion and short-lived federated identities.

**In one sentence:** Safe team Terraform enforces Brikman's Golden Rule — `main` matches production 1:1 — by keeping laptops in personal sandboxes, reviewing plans on short-lived pull requests, and applying saved plans from `main` through OIDC-authenticated CI/CD pipelines.

If you remember only one thing: state locking prevents two people from corrupting the state JSON file at the same instant, not two branches from overwriting each other's intent — so never apply feature branches to shared environments.

> [!info] New to GitOps for infrastructure?
> Application developers run code on `localhost` before pushing, and deploying twice from two branches usually hurts only one container. Infrastructure has no `localhost` and only one real Azure subscription per environment, so every unmerged edit applied from a laptop or side branch collides in the real cloud.

Figure 1 depicts the GitOps reconciliation loop.

```mermaid
flowchart LR
    G["Immutable desired state<br/>(protected main branch)"] --> D["Declarative diff<br/>(terraform plan from main)"]
    D --> PL["Policy, test, and cost gates<br/>(saved tfplan artifact)"]
    PL --> AP["Automated reconciliation<br/>(terraform apply tfplan via OIDC)"]
    AP --> C["Live Azure state<br/>(converged to commit SHA)"]
    C --> OBS["Continuous drift detection<br/>(scheduled plan -detailed-exitcode)"]
    OBS -->|"drift or new commit"| D
```

*Figure 1: GitOps reconciliation loop for Terraform, where protected trunk state drives plan, policy, saved-plan apply, and continuous drift detection back toward convergence.*

## 1. Brikman's Golden Rule and the branching race

Yevgeniy Brikman states the foundational invariant of team Terraform in one sentence: **the `main` branch of your live repository should be a 1:1 representation of what is actually deployed in production.** Every live resource must trace back to a block on `main`, and running `terraform plan` in any production root from `main` should report `No changes`.

GitOps formalizes that invariant as continuous reconciliation between a versioned desired state and the observed environment, which converts manual apply steps into auditable pipeline behavior [1]. The reconciliation map can be written as a state-transition operator over the desired commit $G_{\text{main}}$:

$$
S_{t+1} = \mathcal{R}(S_t, G_{\text{main}})
$$

where $S_t$ is the live infrastructure state at iteration $t$, $G_{\text{main}}$ is the declarative configuration on the protected trunk branch, and $\mathcal{R}$ is the plan-and-apply reconciler. Convergence is reached at fixed point $S^{*} = \mathcal{R}(S^{*}, G_{\text{main}})$ when the structural diff $\Delta(S^{*}, G_{\text{main}}) = \emptyset$, and commit races disappear only when every writer reconciles against the same $G_{\text{main}}$ ordering.

Many teams assume Git branches work the same way for Terraform as they do for microservices. They create long-lived `dev`, `stage`, and `prod` branches or deploy unmerged feature branches straight into staging because remote state locking protects them. Industry studies of IaC adoption document that multi-branch and multi-tool workflows are common precisely because teams underestimate this coupling between version history and shared cloud state [4].

Brikman's classic **Anna and Bill branching race** proves why state locking is not enough:

1. **Anna creates branch `upgrade-vm`** from `main`, bumps a Virtual Machine Scale Set SKU from `Standard_D2s_v5` to `Standard_D4s_v5`, and applies her branch to staging.
2. **Bill creates branch `add-tag`** from the same older `main` commit before Anna merges, adds a `cost-center` tag to the scale set, and runs `terraform apply` on staging.
3. **State locking stays silent** because Anna's run finished minutes ago, so Bill acquires the Blob lease cleanly and applies his code.
4. **Bill's apply silently reverts Anna's SKU upgrade** because his branch never contained her change, and Terraform faithfully converges Azure back to `Standard_D2s_v5`.

Figure 2 shows the Anna and Bill branching race under the state lease.

```mermaid
sequenceDiagram
    participant M as main branch (v1 - D2s_v5)
    participant A as Anna branch (upgrade to D4s_v5)
    participant B as Bill branch (add tag, still D2s_v5)
    participant S as Staging state and Azure VMSS
    M->>A: Branch from v1
    M->>B: Branch from v1
    A->>S: Apply D4s_v5 (lock acquired, succeeds)
    B->>S: Apply tag + old D2s_v5 (lock acquired, reverts Anna)
```

*Figure 2: Anna and Bill branching race showing how two sequential applies from divergent branches serialize cleanly under the state lease yet still erase intent.*

State locking serializes file writes; it cannot merge human intent across branches. Distributed lock services such as Chubby establish that leases and session-based locks guarantee mutual exclusion for a single critical section, not semantic ordering across independent writers [2]. As Robert Glenn warns in *Terraform at Scale*, a "protected `main` branch" is only a Git setting, not a delivery process, unless every shared environment accepts applies exclusively from `main`.

**Bad:** Engineers run `terraform apply` from feature branches against shared staging to "test before merging," or maintain long-lived `staging` and `production` branches that drift apart whenever hotfixes land on one branch only.

**Good:** Teams use **Trunk-Based Development** (GitHub Flow) with short-lived feature branches integrated daily, deploy shared environments only from `main`, and test work in progress inside isolated personal **sandbox subscriptions**.

> [!question]- Think first: Anna applies a VMSS SKU upgrade from a feature branch to staging, then Bill applies a tag from an older `main` commit. Why did state locking not prevent Bill from reverting her SKU?
> **Solution:** State locking serializes concurrent writes to the state file; Anna's run had already released its lease. Bill's apply converged staging to his branch's older code, which never contained her change, so Terraform faithfully removed it.

## 2. Sandbox subscriptions, trunk-based flow, and Build Once, Deploy Many

Because Terraform has no local cloud emulator faithful enough for Azure RBAC, private endpoints, or quota limits, every engineer needs a safe place to run `terraform apply` manually while developing. That place is a dedicated **sandbox subscription** (or an isolated sandbox resource group with strict budget alerts and nightly cleanup), never a shared staging environment.

Once you move from sandbox experiments into shared environments, your workflow flips from manual laptop applies to automated pipeline delivery:

1. **Develop locally in a sandbox:** Write HCL, run `terraform fmt`, `validate`, and `plan`/`apply` against your own sandbox subscription, then `terraform destroy` when finished.
2. **Open a short-lived pull request:** Push a `feature/*` branch, trigger CI static checks and a **speculative plan** (read-only plan posted to the PR), and ask teammates to review both the HCL diff and the plan summary.
3. **Merge to `main`:** Require green checks and peer approvals (avoiding rubber-stamp weekend merges that silently abandon standards), then merge cleanly into trunk.
4. **Deploy from `main`:** CI checks out `main`, produces a saved plan (`-out=tfplan`), pauses at a protected environment approval gate for production, and runs `terraform apply tfplan` using a federated OIDC identity.

Kief Morris adds a crucial constraint in *Infrastructure as Code*: **Build Once, Deploy Many**. If stage runs `terraform init` today and prod runs `terraform init` next Tuesday without pinned dependencies, both environments can download different provider patches or module commits from the exact same Git revision. Empirical analysis of Terraform module updates shows that dependency pinning and technical lag vary widely across real repositories, which is why explicit lock files and immutable tags matter more than repository hygiene habits [3].

> [!question]- Think first: Stage deploys Monday and production deploys Tuesday from the same Git commit, yet each resolves different provider patches. Which artifacts make Build Once, Deploy Many actually hold?
> **Solution:** A committed `.terraform.lock.hcl`, module sources pinned to immutable tags (`?ref=vX.Y.Z`), immutable image IDs, and a saved plan promoted from the reviewed run. Build on Deploy resolves dependencies afresh per environment and invites version skew.

*Table 1: Build on Deploy compared with Build Once, Deploy Many across deploy-time resolution, consistency risk, and Terraform implementation.*

| Model | What happens at deploy time | Consistency risk | Azure Terraform implementation |
|---|---|---|---|
| **Build on Deploy** | Resolves providers, modules, and images fresh per environment | High: staging and production can receive different binaries or images | Unpinned `required_providers`, floating `?ref=main` modules, missing lock file |
| **Build Once, Deploy Many** | Resolves and locks dependencies once per commit, then promotes identical artifacts | High confidence: tested artifacts match production byte-for-byte | Committed `.terraform.lock.hcl`, pinned `?ref=vX.Y.Z` module tags, immutable Packer image IDs, saved plan files |

> [!warning] Production trap
> Remember the deployment-order inversion from Theme 5: for Azure VMs and VMSS, Packer must bake and publish the versioned Compute Gallery image *before* Terraform runs; for AKS and serverless Function Apps, Terraform provisions the platform *first*, and application pipelines deploy containers or zip packages afterward.

## 3. Repository and multi-component integration patterns

As an Azure estate grows beyond one folder, you have to choose how repositories and pipelines integrate changes across components. Morris defines three integration models that apply regardless of whether you host on GitHub or Azure DevOps.

- **Fan-in:** Each component or root module builds and tests independently in its own repository or pipeline, then feeds its outputs or artifacts into a downstream integration stage before production release.
- **Federation:** Components deploy independently on their own cadences and integrate at runtime through explicit contracts (such as `terraform_remote_state` outputs or Azure resource IDs), verified with contract checks rather than lockstep deploys.
- **Monorepo:** All root modules and shared internal modules live in one repository, so a cross-cutting change updates both a module and its consumers in one atomic PR — provided path filters and `CODEOWNERS` keep unrelated roots from planning on every commit.

When comparing **monorepo versus polyrepo**, Glenn's rule cuts through tooling debates: **the state and lifecycle boundary is primary, and the repository boundary is secondary.** A monorepo with cleanly separated state folders beats a polyrepo whose repositories fight over one shared state file.

*Table 2: Monorepo compared with polyrepo across refactoring, access control, CI cost, and module duplication risk.*

| Dimension | Monorepo (many roots in one repo) | Polyrepo (one root per repo) |
|---|---|---|
| **Cross-cutting refactors** | Atomic single PR updating module and consumers | Coordinated multi-repo PRs with temporary version skew |
| **Access control** | Coarse repo access control lists (ACLs); relies on `CODEOWNERS` and path rules | Fine-grained Git ACLs per team and trust boundary |
| **CI execution cost** | Requires strict path filtering so one edit does not plan every root | Runs CI only for the touched root automatically |
| **Module duplication risk** | Lower because teams browse one tree | Higher unless backed by a private registry and catalog |

> [!question]- Think first: A monorepo holds 15 production root modules, and every small commit currently plans all of them. Which two controls keep CI scoped to the changed root?
> **Solution:** Path filters in the workflow so jobs trigger only for touched directories, plus `CODEOWNERS` reviews for the affected state folders. Clean state separation still matters more than repository count.

## 4. Glenn's Automation Ladder

Teams rarely jump straight from laptop CLI scripts to full self-service infrastructure on day one. Robert Glenn maps enterprise automation into a deliberate five-rung **Automation Ladder** — you climb one rung at a time, because skipping foundations (like pinned containers or unified execution) turns higher-level self-service into automated chaos.

Figure 3 presents Glenn's five-rung Automation Ladder.

```mermaid
flowchart LR
    R1["1. Recorded shell scripts<br/>(eliminate CLI typos)"]
    R2["2. Pinned containers<br/>(consistent TF binary everywhere)"]
    R3["3. Automation platform<br/>(CI/CD or TACOS, no laptops)"]
    R4["4. Connected pipelines and state of states<br/>(wildcard jobs, pub/sub, ephemeral envs)"]
    R5["5. Self-service and supervised autonomy<br/>(80% Pareto forms, AI-assisted PRs)"]
    R1 --> R2 --> R3 --> R4 --> R5
```

*Figure 3: Glenn's five-rung Automation Ladder progressing from recorded scripts to supervised self-service and ephemeral environments.*

> [!question]- Think first: A team jumps from laptop CLI scripts straight to a self-service portal, skipping pinned containers and a CI platform. What breaks, and where does AI-assisted code generation sit on Glenn's ladder?
> **Solution:** Skipping Rungs 2 and 3 leaves inconsistent Terraform binaries and no audited execution path, so self-service just automates unreviewed change. AI assistance belongs only at Rung 5 and stays supervised through pull request review, never auto-apply.

Three operational patterns at **Rung 4** separate resilient enterprise platforms from fragile pipeline scripts:

- **Wildcard jobs:** State surgery (`terraform state mv`, `state rm`, `import`, `-replace`, or emergency `-target`) still happens in real operations, even though laptops must never hold production write rights. A wildcard job is a tightly audited, platform-hosted workflow with dropdown parameters, temporary elevated access, mandatory `-dry-run` or plan review, and automated usage reporting so operators never bypass CI.
- **State of states:** When dozens of roots apply on different schedules, auditors and incident responders need to know which Git commit, module version, and pipeline run produced each live state file. Storing run metadata — commit SHA, pipeline URL, workspace, and timestamp — in a central registry or database (plus Azure resource tags) creates an auditable provenance trail across the entire estate.
- **Self-service and ephemeral environments:** At **Rung 5**, platform teams build simple web forms or pull-request templates covering the 80% Pareto path (such as requesting a new spoke VNet or ephemeral PR test environment) with automated teardown and IP address management (IPAM) and Classless Inter-Domain Routing (CIDR) tracking so temporary stacks do not leak cost or exhaust subnet space. Glenn notes that AI-assisted code generation belongs only at the top of this ladder and must remain **supervised** via PR review — never auto-applying unreviewed infrastructure under critical workloads.

> [!tip] Expert corner
> Glenn warns against locking your automation logic inside vendor-specific YAML syntax (GitHub Actions steps vs. GitLab stages vs. Azure Pipelines tasks). Wrap custom validation, backend selection, and plan-parsing logic inside single-invocation shell scripts or a pinned container entrypoint so migrating CI platforms becomes thin YAML translation rather than a rewrite.

## 5. Production GitHub Actions workflow with Azure OIDC

Modern Azure Terraform pipelines eliminate long-lived `ARM_CLIENT_SECRET` credentials. Instead, GitHub Actions requests a short-lived **OpenID Connect (OIDC)** JSON Web Token (JWT) (`id-token: write`) and exchanges it with Microsoft Entra ID Workload Identity Federation for an access token scoped to one repository, branch, or GitHub Environment. This design follows the same principle as the GitOps pull-based model, where credentials are minted per reconciliation event rather than stored in the source of truth [1].

The workflow below demonstrates four production controls working together: **PR quality gates and speculative plan**, **saved plan artifact (`tfplan`)**, **GitHub Environment manual approval** before production apply, and a **nightly scheduled drift check** using `terraform plan -detailed-exitcode`.

```yaml
name: Azure Terraform Pipeline

on:
  pull_request:
    branches: [main]
    paths:
      - "live/prod/networking/**"
  push:
    branches: [main]
    paths:
      - "live/prod/networking/**"
  schedule:
    - cron: "0 2 * * *" # Nightly drift detection at 02:00 UTC

permissions:
  id-token: write      # Required to request GitHub OIDC token for Entra ID
  contents: read
  pull-requests: write # Required to post speculative plan summary on PRs

env:
  TF_IN_AUTOMATION: "1"
  TF_WORKING_DIR: "live/prod/networking"
  ARM_USE_OIDC: "true"
  ARM_TENANT_ID: ${{ vars.AZURE_TENANT_ID }}
  ARM_SUBSCRIPTION_ID: ${{ vars.AZURE_SUBSCRIPTION_ID }}
  ARM_CLIENT_ID: ${{ vars.AZURE_CLIENT_ID }}

jobs:
  validate-and-plan:
    name: Validate and Plan
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.11.2"
          terraform_wrapper: false

      - name: Format and offline validation
        working-directory: ${{ env.TF_WORKING_DIR }}
        run: |
          terraform fmt -check -recursive
          terraform init -backend=false
          terraform validate

      - name: Static security scan (Trivy)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: "config"
          scan-ref: ${{ env.TF_WORKING_DIR }}
          exit-code: "1"
          severity: "HIGH,CRITICAL"

      - name: Azure OIDC login
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Initialize remote azurerm backend
        working-directory: ${{ env.TF_WORKING_DIR }}
        run: |
          terraform init \
            -input=false \
            -lockfile=readonly \
            -backend-config="env/prod.tfbackend"

      - name: Speculative plan (PR) or saved plan (main)
        if: github.event_name != 'schedule'
        working-directory: ${{ env.TF_WORKING_DIR }}
        run: |
          terraform plan -input=false -no-color -out=tfplan
          terraform show -no-color tfplan > tfplan.txt

      - name: Post speculative plan to PR
        if: github.event_name == 'pull_request'
        working-directory: ${{ env.TF_WORKING_DIR }}
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh pr comment "${{ github.event.pull_request.number }}" \
            --body-file tfplan.txt

      - name: Upload saved plan artifact for apply job
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v4
        with:
          name: prod-networking-tfplan
          path: ${{ env.TF_WORKING_DIR }}/tfplan
          retention-days: 1

      - name: Nightly drift check
        if: github.event_name == 'schedule'
        working-directory: ${{ env.TF_WORKING_DIR }}
        run: |
          set +e
          terraform plan -input=false -refresh-only -lock=false -detailed-exitcode -no-color
          EXIT_CODE=$?
          if [ "$EXIT_CODE" -eq 2 ]; then
            echo "::warning::Infrastructure drift detected against main!"
            exit 1
          elif [ "$EXIT_CODE" -eq 1 ]; then
            echo "::error::Terraform plan failed during drift check."
            exit 1
          fi

  apply-production:
    name: Apply Saved Plan (Production)
    needs: validate-and-plan
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production # Enforces required human reviewers in GitHub settings
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.11.2"
          terraform_wrapper: false

      - name: Azure OIDC login
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Download reviewed plan artifact
        uses: actions/download-artifact@v4
        with:
          name: prod-networking-tfplan
          path: ${{ env.TF_WORKING_DIR }}

      - name: Initialize backend and apply exact saved plan
        working-directory: ${{ env.TF_WORKING_DIR }}
        run: |
          terraform init -input=false -lockfile=readonly -backend-config="env/prod.tfbackend"
          terraform apply -input=false -auto-approve tfplan
```

Notice five deliberate details in this pipeline. First, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` live in GitHub `vars`, not `secrets`, because federated OIDC removes client secrets completely. Second, `-lockfile=readonly` guarantees CI fails immediately if someone bumped a provider version without committing `.terraform.lock.hcl`, which directly counters the dependency-drift patterns observed across Terraform repositories [3]. Third, `apply-production` executes the exact binary `tfplan` generated during `validate-and-plan` rather than re-planning, so an upstream change cannot sneak into production unreviewed.

Fourth, remember that saved `tfplan` artifacts contain **plaintext secrets** just like state files — set `retention-days: 1`, restrict artifact access to trusted maintainers, and treat workflow logs as sensitive. Fifth, `-detailed-exitcode` turns `terraform plan` into a reliable drift sensor because exit code `0` means no changes, `1` means an error, and `2` means Azure diverged from `main`.

> [!warning] Exam trap
> When saving a plan with `-out=tfplan`, never give the file a `.tf` extension (for example, `-out=plan.tf`). Terraform parses every `.tf` file in the working directory as HCL configuration, so naming a binary plan file with `.tf` breaks subsequent `terraform` commands.

## 6. Azure DevOps and Terragrunt notes

Many enterprise Azure teams run **Azure DevOps (ADO)** Pipelines instead of GitHub Actions. The security and workflow mechanics stay identical, with ADO constructs replacing GitHub equivalents:

- **Workload Identity Federation service connections:** Create an Azure Resource Manager service connection using **Workload identity federation (automatic or manual)** in ADO so pipelines obtain short-lived Entra OIDC tokens without secret expiry.
- **Environment approvals:** Place production `terraform apply` inside a YAML `deployment` job targeting an Azure Pipelines **Environment** configured with required approvers and branch checks (`refs/heads/main` only).
- **Private module sources:** Pin ADO Git repositories explicitly with tags, never floating default branches: `source = "git::ssh://git@ssh.dev.azure.com/v3/contoso-org/platform/terraform-azure-vnet//.?ref=v2.1.0"`.

When an estate uses Brikman's separate-folders layout across dozens of environments and components, pure HCL starts repeating `backend "azurerm" {}` blocks and common `provider` boilerplate. **Terragrunt** solves that repetition while preserving strict folder-level state isolation:

- **Don't Repeat Yourself (DRY) backends and providers:** A root `terragrunt.hcl` uses `remote_state` and `generate` blocks so child folders declare only their inputs and module source.
- **Explicit cross-stack dependencies:** `dependency` blocks pass outputs from `networking` into `aks` safely and let `terragrunt run-all plan` or `run-all apply` respect the cross-root directed acyclic graph (DAG).
- **Exact pinning by design:** Terragrunt encourages pinning exact module tags (`?ref=v1.4.2`) per environment folder so upgrading `dev` never silently alters `prod`.

**Bad:** You copy-paste identical `backend "azurerm"` and `provider "azurerm"` blocks across 40 folders and hope engineers update all 40 consistently when upgrading provider constraints.

**Good:** You use Terragrunt `generate` and `remote_state` blocks (or a thin platform scaffold plus shared modules) so backend plumbing stays consistent while every environment and component retains its own isolated state file.

## Key takeaways

- Brikman's Golden Rule requires `main` to match production 1:1, with every live directory returning `No changes` on `terraform plan`.
- Remote state locking prevents concurrent state writes, not the Anna and Bill branching race — deploy shared environments only from `main`, and iterate locally in personal sandbox subscriptions.
- Build Once, Deploy Many requires committing `.terraform.lock.hcl`, pinning module tags (`?ref=vX.Y.Z`), using immutable image versions, and applying saved binary plans (`-out=tfplan`).
- Choose Fan-in, Federation, or Monorepo based on team coupling and blast radius, remembering that state boundaries matter far more than Git repository count.
- Climb Glenn's Automation Ladder deliberately from scripts and pinned containers to CI platforms, wildcard jobs for audited state surgery, state-of-states provenance, and self-service.
- Authenticate GitHub Actions and Azure DevOps via Entra ID OIDC workload identity federation instead of stored `ARM_CLIENT_SECRET` keys, and detect drift nightly with `plan -detailed-exitcode`.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** (or **6/7** / **6/8**) cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Anna applies branch A (`Standard_D4s_v5`) to staging, then Bill branches from older `main` and applies branch B (`cost-center` tag) to staging. Why did the Blob lease not stop Bill from reverting the SKU?

> [!success]- Show solution
> The lease only blocks two processes writing at the same instant. Anna's run finished and released it, so Bill acquired a clean lock and Terraform converged staging back to his older branch, which lacked her change.

### Question 2

You add a saved plan step in GitHub Actions and want CI to fail when someone edits `required_providers` without updating `.terraform.lock.hcl`. Which init flag enforces that?

> [!success]- Show solution
> `-lockfile=readonly` together with `-input=false`. It verifies checksums against the committed lock file and fails rather than silently rewriting it.

### Question 3

A nightly job runs `terraform plan -detailed-exitcode`. What do exit codes `0`, `1`, and `2` mean?

> [!success]- Show solution
> `0` means the plan succeeded with no changes, `1` means the plan errored, and `2` means the plan succeeded but detected drift between `main` and live Azure.

### Question 4

You must move 12 resources into a child module in production, where workstation applies and `state mv` rights are revoked. How do you do it safely?

> [!success]- Show solution
> Prefer declarative `moved {}` blocks reviewed in a pull request. When CLI state surgery is unavoidable, run it through an audited wildcard job in CI with temporary elevated access and a plan-empty verification afterward.

### Question 5

Why does a saved `tfplan` artifact need short retention (`retention-days: 1`) and restricted artifact permissions?

> [!success]- Show solution
> Plan files contain resolved variable values, data source reads, and sensitive attributes in plaintext, so they carry the same exposure risk as the state file. Treat workflow logs and artifacts as sensitive too.

### Question 6

How does Terragrunt support Brikman's separate-folders layout across 30 environment folders without copy-pasting backend and provider blocks?

> [!success]- Show solution
> A root `terragrunt.hcl` uses `remote_state` and `generate` blocks to produce backends and providers for child folders, `dependency` blocks wire cross-folder outputs, and exact module tags pin each environment independently while keeping separate state files.

## References

1. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. https://doi.org/10.1109/MS.2021.3119106
2. M. Burrows (2006). *The Chubby Lock Service for Loosely-Coupled Distributed Systems.* 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06). https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems
3. M. Begoug, A. Ouni, and M. Chouchen (2025). *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM International Conference on Mining Software Repositories (MSR 2025). https://doi.org/10.1109/MSR66628.2025.00100
4. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092

**Next chapter:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms|HCP Terraform and TACOS platforms]] — compare managed Terraform Cloud/Enterprise and modern TACOS orchestrators against DIY GitHub Actions and Azure DevOps pipelines.
