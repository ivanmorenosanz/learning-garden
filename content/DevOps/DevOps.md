---
tags: [devops, iac, git, terraform, cicd, github-actions, packer, ansible, learning, hub]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://git-scm.com/doc
  - https://developer.hashicorp.com/terraform/docs
  - https://docs.github.com/en/actions
  - https://developer.hashicorp.com/packer/docs
  - https://docs.ansible.com/ansible/latest/os_guide/intro_windows.html
---

# DevOps, IaC & Version Control Hub

> Up: [[index|Learning Hub]] · Related: [[Microsoft/Azure/Azure|Microsoft Azure Hub]] · [[Microsoft/Azure/AVD/AVD|Azure Virtual Desktop]]

Modern cloud and VDI engineering replaces manual portal clicks, ad-hoc scripts, and long-lived passwords with five tightly integrated DevOps disciplines. Every change starts in version control (**Git**), flows through automated pipelines (**GitHub Actions** with passwordless Azure OIDC), converges cloud infrastructure declaratively (**Terraform**), bakes immutable golden images (**Packer**), and configures guest operating systems cleanly (**Ansible**):

```mermaid
flowchart LR
    GIT["1. Git<br/>Version Control · PRs · Trunk"] --> GHA["2. GitHub Actions CI/CD<br/>Private Self-Hosted Runners<br/>Passwordless Azure OIDC"]
    GHA -->|"Provisions Cloud Infra"| TF["3. Terraform (IaC)<br/>Layers 10 -> 40 -> 50 -> 60<br/>Azure Blob Remote State"]
    GHA -->|"Triggers Image Build"| PK["4. Packer Image Factory<br/>Temp VM -> Sysprep -> ACG"]
    PK -->|"Configures Guest OS"| ANS["5. Ansible for Windows<br/>WinRM 5986 Playbooks & Roles"]
    ANS -->|"Seals Golden Image"| IMG["Azure Compute Gallery<br/>Replicated Image Version"]
    IMG -->|"Provisions Fleet"| AVD["Cloud Workloads & AVD"]
```

## Study Tracks in `Learning/DevOps/`

Read these tracks in workflow order — start with Git if you need version-control fundamentals, then work through Terraform as the core infrastructure language, and finish with CI/CD pipelines and immutable image automation.

| # | Track | Scope | Notes |
|---|---|---|---|
| 1 | **[[DevOps/Git/Git\|Git Internals & Workflows]]** | Snapshots vs. diffs, the three states (`working tree`, `index`, `HEAD`), `.git/objects` & reflog, branching/merge/rebase DAGs, remotes, and daily undo workflows | `Git.md` + Notes `01`–`06` |
| 2 | **[[DevOps/Terraform/Terraform\|Terraform — Infrastructure as Code (Azure-First)]]** | Complete 8-theme, 33-note zero-to-pro Azure-first mastery vault synthesized from 6 books + Terraform 1.10–1.12 / `azurerm` 4.x / OpenTofu: Study Plan, Foundations, HCL & Utility Providers, Engine & State, Modules & Stack Architecture, Azure Workloads (Networking, VMSS/Packer, AKS, Serverless), Security/Testing/CI-CD/HCP, Enterprise Landing Zones & Custom Providers, plus 8 Hands-On Labs, Cheat Sheet, 30-Q Exam, and Glossary | `Terraform.md` + `00_Study_Plan.md` + 8 Themes (`31` Notes) |
| 3 | **[[DevOps/GitHub_Actions/GitHub_Actions\|GitHub Actions & Azure OIDC]]** | Workflow YAML anatomy, triggers, reusable `workflow_call` pipelines, composite actions, private VNet self-hosted runners, `tfcmt` PR plans, and passwordless Entra ID OIDC federation | `GitHub_Actions.md` + Notes `01`–`02` |
| 4 | **[[DevOps/Packer_Image_Factory/Packer_Image_Factory\|Packer Image Factory & Compute Gallery]]** | Immutable golden-image build loops, HCL2 templates, private build VNets, `Sysprep /mode:vm`, Managed Image constraint for Confidential VMs, and Azure Compute Gallery replication | `Packer_Image_Factory.md` + Note `01` |
| 5 | **[[DevOps/Ansible_Windows/Ansible_Windows\|Ansible for Windows (WinRM)]]** | Agentless push automation from Linux CI runners to Windows hosts over WinRM HTTPS `5986`, NTLM vs. Kerberos auth, YAML roles/loops, idempotency, and `ansible.windows` modules | `Ansible_Windows.md` + Note `01` |
