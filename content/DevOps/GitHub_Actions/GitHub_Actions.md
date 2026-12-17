---
tags: [devops, github-actions, cicd, oidc, runners, learning]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://docs.github.com/en/actions/writing-workflows
  - https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation
---

# GitHub Actions & Azure OIDC

> Up: [[DevOps/DevOps|DevOps Hub]] · Related: [[DevOps/Git/Git|Git]] · [[DevOps/Terraform/Terraform|Terraform]]

GitHub Actions is an event-driven automation platform built directly next to your Git repository. Every code push, Pull Request, cron schedule, or manual `workflow_dispatch` trigger can spin up a runner to plan Terraform, verify drift, bake a Packer image, or publish static docs — **without storing a single long-lived cloud client secret** when paired with **OpenID Connect (OIDC)** federation.

## Chapters in This Track

| # | Note | Question Answered |
|---|---|---|
| 01 | [[01_Workflows_Runners_And_Reusable_Pipelines\|01 — Workflows, Runners & Reusable Pipelines]] | *How do triggers, `concurrency`, reusable `workflow_call`, composite actions, Environments, and private VNet self-hosted runners fit together?* |
| 02 | [[02_Azure_OIDC_Workload_Identity_Federation\|02 — Passwordless Azure Auth via OIDC Federation]] | *How does a GitHub workflow authenticate to Azure Entra ID using a short-lived signed JWT instead of client secrets?* |

Start here: [[01_Workflows_Runners_And_Reusable_Pipelines|01 — Workflows, Runners & Reusable Pipelines]].
