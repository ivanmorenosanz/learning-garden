---
tags: [devops, github-actions, cicd, workflows, runners, tfcmt, learning]
created: 2026-12-10
updated: 2026-12-15
source:
  - https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
  - https://docs.github.com/en/actions/sharing-automations/reusing-workflows
  - https://docs.github.com/en/actions/hosting-your-own-runners
---

# 01 — Workflows, Runners & Reusable Pipelines

> Up: [[GitHub_Actions|GitHub Actions index]] · Next: [[02_Azure_OIDC_Workload_Identity_Federation|02 — Passwordless Azure Auth via OIDC Federation]]

If you already know [[DevOps/Git/Git|Git]], think of GitHub Actions as the execution engine watching your repository branches and Pull Requests. Before deploying cloud changes automatically, you need to understand **five structural concepts**: workflow anatomy, triggers, concurrency locks, reusable pipelines vs. composite actions, and **why enterprise cloud workflows run on private self-hosted runners**.

---

## 1.1 Anatomy of a Workflow YAML (`.github/workflows/*.yml`)

Every workflow lives under `.github/workflows/` and connects an **event (`on`)** to one or more **jobs**, each executed sequentially step-by-step on a virtual or container **runner**:

- **`on:` (Triggers):** What starts the run — common triggers are `pull_request` (plan & lint PRs before merge), `push` (apply or deploy after merge), `schedule` (cron drift checks), and **`workflow_dispatch`** (manual UI/REST API launch with typed `inputs`, which external PowerShell orchestrators use to trigger GitHub Actions programmatically!).
- **`permissions:` (Least Privilege `GITHUB_TOKEN`):** Restricts what the automatic per-job `GITHUB_TOKEN` can touch — e.g. `contents: read`, `pull-requests: write` (to post `tfcmt` plan comments), and `id-token: write` (strictly needed to mint an OIDC JWT).
- **`concurrency:` (Preventing State Corruption):** Ensures two runs against the same workspace or environment do not collide:
  ```yaml
  concurrency:
    group: terraform-${{ github.ref }}-${{ inputs.workspace }}
    cancel-in-progress: false   # NEVER cancel an active terraform apply mid-flight!
  ```
- **GitHub Environments & Approval Gates:** Assigning `environment: prod` on a job links it to environment-scoped variables, OIDC federated subject claims, and optional **required human reviewers** before `terraform apply` runs.

> [!warning] Never set `cancel-in-progress: true` on infrastructure `apply` jobs!
> Canceling a `terraform apply` job while cloud resources are half-created can leave orphan resources and a stale Blob state lease lock. Set `cancel-in-progress: true` ONLY for read-only PR `plan`/lint jobs!

---

## 1.2 Reusable Workflows vs. Composite Actions

As repositories grow from 2 pipelines to 15, copying the same 60 lines of Azure login + Terraform setup across every YAML file creates a maintenance nightmare. GitHub provides two cleanly separated reuse mechanisms:

| Mechanism | Call Syntax | What It Replaces | Key Constraint |
|---|---|---|---|
| **Reusable Workflow** (`on: workflow_call`) | `uses: org/repo/.github/workflows/tf-deploy.yml@v1` (at **job** level) | Whole multi-step jobs, Environments, secret passing, standard deploy choreography | Caller jobs using `uses:` **cannot** mix custom inline `steps:` in the same job |
| **Composite Action** (`.github/actions/<name>/action.yml`) | `uses: ./.github/actions/setup-tools` (inside a **step**) | Shared CLI tool installation (`terraform`, `packer`, `ansible`, `az`), custom bash helpers | Runs inside caller's existing job VM; shares `steps:` cleanly around custom logic |

> [!tip] Combining both cleanly
> Mature IaC repositories define **composite actions** (`setup-terraform`, `azure-login-oidc`) to keep tooling versions identical, and call them from **reusable `workflow_call` templates** parameterized by layer (`layer40`, `layer50`, `layer60`) and workspace!

---

## 1.3 Self-Hosted Runners Inside Private VNets

By default, GitHub runs jobs on **GitHub-hosted runners** sitting on the public internet. Those runners work for public SaaS builds — **and fail immediately** when your enterprise security team disables public network access on your Terraform State Storage Account, Key Vault, or Packer WinRM port (`5986`).

The solution is a **Self-Hosted Runner** (VM or Azure Container App Job running GitHub's open-source `actions/runner` agent) deployed inside a dedicated **runner subnet inside your private Azure VNet**:

1. **Outbound-only polling:** Just like the Citrix Cloud Connector, the self-hosted runner polls GitHub Enterprise outbound over `HTTPS 443` — no inbound port from GitHub to your Azure VNet is required!
2. **Private endpoint reachability:** Because the runner NIC lives inside the VNet (or peered hub), Terraform can read Private-Endpoint Blob state, Key Vault Secrets/HSMs, and Packer can push Ansible over private WinRM `5986` to private temporary build VMs with zero public IPs.
3. **Ephemeral vs. Persistent Runners:** Best practice uses **ephemeral** single-job containers/VMs so leftovers in `/tmp` or cached tokens never bleed between repositories or PR authors.

---

## 1.4 GitHub Apps vs. PATs & Automated PR Plan Comments (`tfcmt`)

- **GitHub Apps over Personal Access Tokens (PATs):** A PAT is tied to one human employee (who might change teams and break 12 pipelines overnight!) and carries broad user permissions. A **GitHub App installation** generates short-lived, installation-scoped tokens strictly for allowed repositories when workflows need cross-repo checkout or dispatch.
- **Terraform Commenter (`tfcmt`):** When a PR touches YAML or `.tf` files, running `terraform plan` alone forces reviewers to dig through thousands of raw console log lines. Tools like **`tfcmt`** parse `terraform plan` output and post/update a clean **collapsed diff comment directly inside the Pull Request**, showing exact resource `Add / Change / Destroy` counts before anyone approves merge!

---

## Key takeaways

- Always pair `concurrency` (`cancel-in-progress: false` on `apply`) and **`permissions`** (`id-token: write`, minimal scope) in deployment workflows.
- Use **Composite Actions** for shared CLI/setup steps inside a job, and **Reusable Workflows (`workflow_call`)** for standardized multi-job pipelines.
- **Private VNet self-hosted runners** solve private Storage/Key Vault/WinRM access cleanly with outbound-only `443` connectivity.
- Prefer **GitHub Apps** over personal PATs for cross-repo automation, and **`tfcmt`** to surface Terraform plan diffs right in PR reviews.

## Test yourself

1. A colleague turns on `cancel-in-progress: true` for a `Layer 50 terraform apply` workflow to save runner time. Why is that dangerous? ✅ **Aborting `terraform apply` mid-flight can leave cloud resources partially deployed and trap the Azure Blob state file under a stuck lease lock.**
2. Your Terraform State Storage Account has `public_network_access_enabled = false` with a Private Endpoint. Why does switching from `runs-on: ubuntu-latest` to an internal `runs-on: [self-hosted, vnet]` runner immediately fix `terraform init`? ✅ **A self-hosted runner placed inside the Azure VNet resolves Private DNS and reaches the Storage Private Endpoint over private routing rather than the blocked public endpoint.**
3. What is the difference between a composite action and a reusable workflow? ✅ **A composite action bundles reusable `steps` inside a caller's job; a reusable workflow (`on: workflow_call`) encapsulates one or more full `jobs` (including environments and runners).**

Next chapter: we unlock the single most important security pattern in modern cloud CI/CD — **zero-secret authentication to Azure using OIDC Federation** — in [[02_Azure_OIDC_Workload_Identity_Federation|02 — Passwordless Azure Auth via OIDC Federation]].
