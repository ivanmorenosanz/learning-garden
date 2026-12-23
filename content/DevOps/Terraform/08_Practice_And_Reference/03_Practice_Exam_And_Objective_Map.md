---
tags: [terraform, opentofu, azure, exam, certification, practice, reference, learning, theme-8]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide (Packt, 2024), Ch. 1–10"
  - "Robert Glenn, Terraform at Scale (O'Reilly, 2026), Ch. 1–11"
  - "Robert Hafner, Terraform in Depth (Manning, 2025), Ch. 1–10"
  - "A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019), A Systematic Mapping Study of Infrastructure as Code Research, Information and Software Technology / arXiv:1807.04872"
  - "A. B. Kahn (1962), Topological Sorting of Large Networks, Communications of the ACM 5(11), 558–562"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, Middleware 2013"
  - "C. Gray and D. Cheriton (1989), Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency, SOSP 1989"
  - "F. Beetz and S. Harrer (2021), GitOps: The Evolution of DevOps?, IEEE Software"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019"
  - "R. Opdebeeck et al. (2025), An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance, IEEE/ACM MSR"
  - "S. Bhagvanthakur (2026), Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection, IEEE IC2E / arXiv:2608.18173"
  - "https://developer.hashicorp.com/certifications/infrastructure-automation"
  - "https://developer.hashicorp.com/terraform/docs"
---

# 03 — Practice exam and objective map

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 8 — Practice and Reference|Theme 8 — Practice and Reference]] · Prev: [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet|02 — CLI and HCL cheat sheet]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/04_Glossary|04 — Glossary]]

> [!abstract] Abstract
> This assessment map binds every Terraform Associate objective (`1a`–`9b`) to its primary vault note, complements the matrix with a twenty-item trap checklist, and evaluates applied judgment through thirty scenario-based questions with collapsed solutions. The questions target the formal and operational distinctions that separate superficial flag memorization from engineering competence: idempotent convergence [2], acyclic dependency ordering [4], lease-bounded state locking [3], drift reconciliation [8], policy-as-code governance [7], and IaC security smells [6]. The remediation protocol routes each missed question through its mapped objective back to a single source note and laboratory drill, reflecting the empirical finding that IaC defects cluster around configuration, dependency, idempotency, and security concerns [1]. Questions and official certification scope are cross-checked against current HashiCorp documentation because the Associate syllabus evolves across exam revisions [9, 10].

**In one sentence:** This exam map cross-references every Terraform Associate objective (`1a` through `9b`) to the exact vault notes, pairs them with a 20-point trap checklist, and tests your judgment across 30 scenario-based questions.

If you remember only one thing: read every question for the *precise mechanism* being tested (`-refresh-only` vs `-refresh=false`, `for_each` vs `count`, `validate` vs `plan`, CLI workspaces vs HCP workspaces), because exam distractors almost always swap adjacent commands or flags.

> [!warning] Exam retirement and current alignment
> HashiCorp retired the **Terraform Associate (003)** exam on **January 7, 2026** (existing 003 credentials remain valid until their two-year expiration date) and launched **Terraform Associate (004)** on **January 8, 2026**. Always verify the live exam guide on HashiCorp's certification portal before scheduling a sitting. The nine foundational domains mapped below remain the durable core for current Associate exams, OpenTofu workflows, and production Azure engineering.

### Exam domain weighting and remediation flow

Figure 1 connects the assessment instrument to its feedback loop: a 30-question diagnostic feeds a score band, which selects a remediation intensity, maps each missed item to one objective row in Table 1, and returns the learner to a timed re-test. Because the remediation path is keyed to observed errors rather than total study hours, every miss resolves to an identifiable note and laboratory exercise.

```mermaid
flowchart TD
    E["Practice exam: 30 scenario questions (Q1–Q30)"]
    D["Domain map 1a–9b (nine objective families)"]
    S["Score and classify missed items"]
    R1["0–15 correct (< 55%): Themes 1–3 and Labs 0–3"]
    R2["16–23 correct (55–79%): drill missed rows and CLI cheat sheet"]
    R3["24–30 correct (80%+): verify syllabus and run Lab 7 capstone"]
    L["Targeted single-note review via Table 1 objective matrix"]
    V["Timed 25-minute Pass 3 re-test"]
    E --> S
    S -->|"Below 55%"| R1
    S -->|"55–79%"| R2
    S -->|"80% or higher"| R3
    R1 --> L
    R2 --> L
    R3 --> V
    D -.->|"Maps each missed question to its primary note"| L
    L --> V
    V --> E
```

*Figure 1: Exam domain weighting bands and remediation flow from missed scenario question to objective row, source note, laboratory drill, and timed re-test.*

## 1. Complete 9-objective coverage matrix (`1a`–`9b`)

Use this matrix to diagnose weak domains after taking the practice exam below. Every sub-objective links directly to the primary vault note that teaches both the exam rule and its Azure `azurerm ~> 4.0` production equivalent.

| Obj | Sub-objective | Core skill tested | Primary vault note |
|---|---|---|---|
| **1a** | Explain IaC concepts | Define declarative Infrastructure as Code, version control, and repeatability | [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age\|01 — IaC principles and the Cloud Age]] |
| **1b** | Describe IaC advantages | Contrast declarative vs imperative, drift visibility, and idempotency | [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age\|01 — IaC principles and the Cloud Age]] |
| **2a** | Explain multi-cloud / provider-agnostic value | Compare Terraform provisioning vs ARM/Bicep and Ansible/Chef config management | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|02 — Terraform workflow and architecture]] |
| **2b** | Explain the benefits of state | Map config to real cloud IDs, compute diffs, and track dependencies | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|02 — State internals and the Azure remote backend]] |
| **3a** | Install and version Terraform providers | Configure `required_providers`, run `init`, and commit `.terraform.lock.hcl` | [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth\|03 — Setup, providers, and Azure auth]] |
| **3b** | Describe plugin-based architecture | Explain core vs standalone gRPC provider binaries downloaded into `.terraform/` | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu\|02 — Custom providers, alternative interfaces, and OpenTofu]] |
| **3c** | Use multiple providers in one config | Define aliased `provider` blocks and pass `provider = azurerm.alias` | [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region\|02 — Multi-provider, multi-subscription, and multi-region]] |
| **3d** | Explain how Terraform finds and fetches providers | Trace registry source addresses, constraints, `.terraform.lock.hcl`, and `-upgrade` | [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth\|03 — Setup, providers, and Azure auth]] |
| **4a** | Import existing infrastructure | Use CLI `terraform import` and declarative `import {}` with `-generate-config-out` | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State surgery, refactoring, import, and drift]] |
| **4b** | Inspect and manipulate state via CLI | Run `terraform state list`, `show`, `mv`, `rm`, `pull`, `push`, and `replace-provider` | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State surgery, refactoring, import, and drift]] |
| **4c** | Enable verbose debugging logs | Configure `TF_LOG`, `TF_LOG_CORE`, `TF_LOG_PROVIDER`, and `TF_LOG_PATH` safely | [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting\|05 — Debugging, logging, and troubleshooting]] |
| **5a** | Contrast and use module sources | Reference local paths, public/private registries, Git `?ref=`, and HTTP/object stores | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|01 — Module design, composition, and versioning]] |
| **5b** | Interact with module inputs and outputs | Pass arguments to child `module {}` blocks and read `module.<name>.<output>` | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|01 — Module design, composition, and versioning]] |
| **5c** | Explain variable scope in modules | Isolate child module scope from root variables/locals unless passed explicitly | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|01 — Module design, composition, and versioning]] |
| **5d** | Version modules properly | Pin Registry `version` constraints and Git `?ref=` tags (forbidden on local paths) | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|01 — Module design, composition, and versioning]] |
| **6a** | Describe the core workflow | Trace Write, Plan, and Apply without mutating infrastructure during Plan | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|02 — Terraform workflow and architecture]] |
| **6b** | Initialize a working directory (`init`) | Download providers/modules, configure backend, and migrate or reconfigure state | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|02 — Terraform workflow and architecture]] |
| **6c** | Validate configuration (`validate`) | Run offline syntax and type checks (knowing it skips `validation {}` and API calls) | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest\|02 — Static analysis, native tests, and Terratest]] |
| **6d** | Generate and inspect plans (`plan`) | Save binary plans with `-out`, use `-detailed-exitcode`, `-refresh-only`, `-replace` | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|02 — Terraform workflow and architecture]] |
| **6e** | Apply changes (`apply`) | Execute auto-plans or saved plan files cleanly with `-auto-approve` in CI | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows\|04 — CI/CD, GitOps, and team workflows]] |
| **6f** | Destroy managed infrastructure (`destroy`) | Preview with `plan -destroy` and tear down tracked resources with `destroy` | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|02 — Terraform workflow and architecture]] |
| **6g** | Format configuration (`fmt`) | Enforce canonical HCL2 style with `terraform fmt -check -recursive` in CI | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest\|02 — Static analysis, native tests, and Terratest]] |
| **7a** | Describe the default local backend | Explain `terraform.tfstate` and `terraform.tfstate.backup` risks for teams | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|02 — State internals and the Azure remote backend]] |
| **7b** | Manage state locking | Prevent concurrent writes and clear orphaned locks with `force-unlock <ID>` | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|02 — State internals and the Azure remote backend]] |
| **7c** | Configure backend and cloud auth | Supply credentials via env vars, OIDC, or CLI config rather than `.tf` files | [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth\|03 — Setup, providers, and Azure auth]] |
| **7d** | Compare remote backend options | Contrast `azurerm` Blob backend, S3, GCS, and HCP `cloud {}` capabilities | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|02 — State internals and the Azure remote backend]] |
| **7e** | Manage drift and state refresh | Reconcile out-of-band changes with `-refresh-only` and HCL alignment | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State surgery, refactoring, import, and drift]] |
| **7f** | Configure `backend {}` and `cloud {}` | Enforce single-backend rule, no variables inside `backend {}`, partial `-backend-config` | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|02 — State internals and the Azure remote backend]] |
| **7g** | Protect secrets in state | Encrypt remote state and lock down access because `sensitive` only masks output | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform\|01 — Secrets, Key Vault, and ephemeral Terraform]] |
| **8a** | Declare and assign variables and outputs | Apply the 6-tier precedence ladder, `validation {}`, and output exports | [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs\|02 — Variables, types, locals, and outputs]] |
| **8b** | Inject secrets securely | Use env vars, Key Vault / CSI injection, and `ephemeral` variables over plaintext | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform\|01 — Secrets, Key Vault, and ephemeral Terraform]] |
| **8c** | Use collection and structural types | Choose `list`, `tuple`, `set`, `map`, `object` (with `optional()`), and `any` | [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs\|02 — Variables, types, locals, and outputs]] |
| **8d** | Distinguish `resource` vs `data` blocks | Manage lifecycle with `resource` and read external infrastructure at plan with `data` | [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources\|01 — HCL blocks, resources, and data sources]] |
| **8e** | Address and connect resources | Reference `type.name[idx\|"key"].attr`, `module.x.out`, `count.index`, `each.key` | [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks\|04 — Iteration: for_each, count, and dynamic blocks]] |
| **8f** | Write expressions and built-in functions | Apply `for`, splat, ternary, `dynamic {}`, and pure vs impure built-in functions | [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions\|03 — Expressions, templates, and functions]] |
| **8g** | Manage dependencies and lifecycle | Rely on implicit attribute edges first, reserving `depends_on` for hidden deps | [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks\|01 — DAG, dependencies, lifecycle, and checks]] |
| **9a** | Describe HCP Terraform capabilities | Use remote runs, VCS speculative plans, private registry, and cost estimation | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms\|05 — HCP Terraform and TACOS platforms]] |
| **9b** | Collaborate and govern in HCP Terraform | Organize orgs/projects/workspaces, RBAC teams, workspace locks, Sentinel/OPA, Run Tasks | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms\|05 — HCP Terraform and TACOS platforms]] |

*Table 1: Complete nine-domain objective coverage matrix mapping sub-objectives `1a`–`9b` to tested skills and primary vault notes.*

## 2. Top 20 high-yield exam traps checklist

Review every checkbox before sitting an Associate exam or running a production state operation.

- [ ] **Plan never mutates reality:** `terraform plan` only reads cloud state and computes a diff; saved plans must never end with `.tf`.
- [ ] **`validate` skips variable rules and APIs:** `terraform validate` checks syntax and types offline, needs prior `init`, and does not evaluate `validation {}` blocks.
- [ ] **`fmt` is cosmetic and shallow:** `terraform fmt` never fixes syntax errors and only checks the current directory unless you add `-recursive`.
- [ ] **`refresh` is deprecated:** Replace `terraform refresh` with `terraform plan -refresh-only` followed by `terraform apply -refresh-only`.
- [ ] **`taint` is deprecated:** Replace `terraform taint` with `terraform apply -replace="<address>"` (or `lifecycle { replace_triggered_by = [...] }`).
- [ ] **`-target` risks partial state:** `-target` restricts graph scope and can leave dependencies stale; `-replace` forces recreation inside a normal plan.
- [ ] **`count` shifts indices:** Deleting index `0` of 3 shifts `1` and `2` downward and recreates downstream instances; use keyed `for_each` for named collections.
- [ ] **Precedence ladder order:** `-var` / `-var-file` (last wins) > `*.auto.tfvars` (lexical) > `terraform.tfvars.json` > `terraform.tfvars` > `TF_VAR_*` > `default`.
- [ ] **Count segments after `~>`:** `~> 4.1.0` allows `< 4.2.0` (patch only), whereas `~> 4.1` allows `< 5.0.0` (minor and patch).
- [ ] **Lock file discipline:** Commit `.terraform.lock.hcl`, use `init -lockfile=readonly` in CI, and run `init -upgrade` to bump locked providers.
- [ ] **`required_version` scopes CLI only:** `required_version` constrains the Terraform binary, never provider plugins or child module versions.
- [ ] **`backend {}` block limits:** Only one `backend` block per root, cannot reference variables/locals/data, and cannot coexist with `cloud {}`.
- [ ] **Migrating state needs `init`:** Changing backend coordinates requires `terraform init -migrate-state` (copy) or `-reconfigure` (fresh pointer).
- [ ] **`state rm` leaves cloud resources alive:** Removing an address from state stops management without deleting in Azure, and next apply recreates it unless code changes.
- [ ] **`sensitive = true` masks display only:** Secrets still live in plaintext inside `.tfstate` and saved `.tfplan` files, and print in `output -json` or `show -json`.
- [ ] **`import` CLI vs `import {}` block:** CLI `terraform import` imports one resource into an existing HCL block; `import {}` supports `-generate-config-out` and batching.
- [ ] **Implicit edges beat `depends_on`:** Attribute references create DAG order automatically; use `depends_on` only for hidden dependencies like Key Vault RBAC propagation.
- [ ] **CLI workspaces differ from HCP workspaces:** CLI workspaces fork state keys behind one backend config; HCP workspaces isolate full state, variables, RBAC, and runs.
- [ ] **Sentinel vs Run Tasks:** Sentinel (native HCL-run policies: advisory, soft-mandatory, hard-mandatory) reads `tfplan`/`tfconfig`/`tfstate`/`tfrun`; Run Tasks call external webhooks.
- [ ] **`check {}` warns while conditions block:** Failed `check {}` assertions emit warnings and persist to state without halting apply; `precondition`/`postcondition` fail the run.

## 3. Drill protocol and score diagnostic

Follow the three-pass drill discipline recommended by Dhanasekaran and Gowda: take the 30-question exam untimed on Pass 1, target missed objectives from Section 1 on Pass 2, and re-take under a 25-minute timer on Pass 3 until you score consistently above 80%. Error-driven remediation aligns with the systematic mapping of IaC research, which shows that defects and knowledge gaps concentrate in identifiable configuration, dependency, and security categories rather than distributing uniformly across the stack [1].

| Score range | Readiness signal | Next action |
|---|---|---|
| **0–15 correct (< 55%)** | Foundational gaps in CLI, state, or HCL syntax | Re-read Themes 1–3 and complete Labs 1–4 in [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|01 — Hands-on Azure labs]] |
| **16–23 correct (55–79%)** | Core workflow solid, traps in state surgery or modules | Drill the missed domain rows in Section 1 and review [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet\|02 — CLI and HCL cheat sheet]] |
| **24–30 correct (80%+)** | Exam-ready and production-fluent | Verify the current HashiCorp Associate syllabus and run the capstone in Lab 7 |

*Table 2: Score-band diagnostic mapping practice-exam results to readiness signals and remediation actions.*

## 4. Practice exam: 30 scenario-based questions

Answer each question before expanding its collapsed solution. Track every missed question back to Section 1 to target your review.

### Domain 1 & 2 — IaC concepts and Terraform's purpose (Q1–Q3)

**Q1. A platform engineer runs a Bash script using `az vm create` twice in a row. The second run fails with a name-collision error instead of leaving the VM untouched. Which IaC property did the script lack?**

- **A.** Immutability
- **B.** Idempotency
- **C.** Multi-cloud abstraction
- **D.** Dynamic block iteration

> [!success]- Show solution
> **B (Idempotency).** Procedural scripts often assume a blank starting state and fail on re-run unless explicitly coded to check existence. Declarative Terraform compares desired state with its state file and converges safely to zero changes when already compliant.

**Q2. Your company wants one workflow to provision Azure VNets, Azure SQL, and Cloudflare DNS records together, while using Ansible later for OS packages inside legacy appliances. Why is Terraform the right tool for the provisioning layer?**

- **A.** Terraform replaces configuration management tools by running SSH agents continuously
- **B.** Terraform exposes a declarative, plugin-based provisioning workflow across multiple APIs
- **C.** Terraform compiles HCL directly into native ARM templates before execution
- **D.** Terraform stores no state file when targeting multiple cloud providers

> [!success]- Show solution
> **B.** Terraform excels at API-driven resource provisioning across clouds and SaaS providers using one HCL syntax and state model, whereas Ansible specializes in in-guest configuration management.

**Q3. Why does Terraform require a state file instead of querying Azure resource tags on every run?**

- **A.** State guarantees encrypted secrets are never written to disk
- **B.** State maps HCL resource addresses to real provider IDs, detects deleted objects, and improves plan performance
- **C.** State removes the need to authenticate to Azure during `terraform plan`
- **D.** State automatically fixes manual Azure portal edits without human review

> [!success]- Show solution
> **B.** Not every resource supports consistent tags or queries, and without state Terraform could not distinguish a resource you removed from code from one you never managed.

### Domain 3 — Terraform basics and providers (Q4–Q7)

**Q4. A root configuration declares `version = "~> 4.12.0"` for `hashicorp/azurerm` inside `required_providers`. Which provider versions can `terraform init` install?**

- **A.** `4.12.0` through `4.99.9`, excluding `5.0.0`
- **B.** `4.12.0` and any `4.12.x` patch, rejecting `4.13.0` and `5.0.0`
- **C.** Only exact version `4.12.0`
- **D.** Any `4.x` version including `4.10.0`

> [!success]- Show solution
> **B.** With three segments (`4.12.0`), `~>` pins `major.minor` (`4.12`) and allows only the rightmost segment (patch) to increment (`>= 4.12.0, < 4.13.0`).

**Q5. An engineer updates `azurerm` from `~> 4.10.0` to `~> 4.14.0`, runs `terraform init`, and observes Terraform still downloads `4.10.3`. What fixes this cleanly?**

- **A.** Delete `provider "azurerm" {}` and re-run `terraform apply`
- **B.** Run `terraform init -upgrade` and commit the updated `.terraform.lock.hcl`
- **C.** Run `terraform validate -upgrade`
- **D.** Add `required_version = "~> 4.14.0"` inside `terraform {}`

> [!success]- Show solution
> **B.** `.terraform.lock.hcl` pins the exact previously resolved version (`4.10.3`). Running `terraform init -upgrade` resolves the newest version matching the updated constraint and updates the lock file.

**Q6. A module must create a primary Azure SQL database in `westeurope` (Subscription A) and a failover replica in a shared disaster-recovery subscription (Subscription B) within the same root config. How do you configure `azurerm`?**

- **A.** Declare two `backend "azurerm"` blocks with different `subscription_id` values
- **B.** Define a default `provider "azurerm"` and a second `provider "azurerm"` with `alias = "dr"`, then pass `provider = azurerm.dr` on DR resources
- **C.** Set two `ARM_SUBSCRIPTION_ID` environment variables separated by commas
- **D.** Put a `provider "azurerm"` block inside the child module for Subscription B

> [!success]- Show solution
> **B.** Provider aliases let one root manage multiple subscriptions cleanly; child modules should declare `configuration_aliases` and receive providers via `providers = {}` rather than hardcoding provider blocks.

**Q7. A developer on macOS ARM64 runs `terraform init` and commits `.terraform.lock.hcl`. When the Linux AMD64 GitHub Actions runner executes `terraform init -lockfile=readonly`, the job fails with missing checksums. What command prevents this?**

- **A.** `terraform fmt -recursive`
- **B.** `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`
- **C.** `terraform init -backend=false`
- **D.** `terraform state replace-provider`

> [!success]- Show solution
> **B.** `terraform providers lock` records provider hashes for every target OS/architecture in `.terraform.lock.hcl` so `-lockfile=readonly` passes in CI.

### Domain 4 — Outside the core workflow (Q8–Q11)

**Q8. You refactored an existing virtual network resource out of the root module into `module.network`, and `terraform plan` wants to destroy and recreate the production VNet. You run Terraform 1.11. What is the cleanest GitOps fix?**

- **A.** Run `terraform taint` on the VNet before applying
- **B.** Add a `moved` block (`from = azurerm_virtual_network.main` and `to = module.network.azurerm_virtual_network.this`) and review the zero-change plan
- **C.** Run `terraform apply -refresh=false`
- **D.** Delete the state file and re-run `terraform apply`

> [!success]- Show solution
> **B.** Declarative `moved {}` blocks remap state addresses during `plan`/`apply` safely in code review without destroying live Azure infrastructure.

**Q9. A manually created Azure resource group `rg-legacy-prod` must be brought under Terraform management. You add an `import {}` block to your config. Which flag lets Terraform scaffold the matching HCL block for you?**

- **A.** `terraform apply -auto-approve`
- **B.** `terraform plan -generate-config-out=imported.tf`
- **C.** `terraform import -generate-config-out=imported.tf`
- **D.** `terraform show -json imported.tf`

> [!success]- Show solution
> **B.** Since Terraform 1.5, `terraform plan -generate-config-out=<path>` reads `import {}` blocks and writes draft HCL resource blocks for review before applying.

**Q10. A teammate wants to drop an obsolete `azurerm_storage_account` from Terraform state while keeping the storage account running in Azure for another team. Which approach ensures Terraform neither deletes it nor tries to recreate it on the next apply?**

- **A.** Run `terraform state rm` and leave the `resource` block in `.tf` code
- **B.** Delete the `resource` block from HCL and add a `removed` block with `lifecycle { destroy = false }` (or run `terraform state rm` after deleting the `resource` block)
- **C.** Run `terraform destroy -target=...`
- **D.** Run `terraform plan -refresh-only`

> [!success]- Show solution
> **B.** Running `terraform state rm` alone leaves the `resource` block in HCL, so the next `apply` tries to recreate the storage account. Deleting the `resource` block from HCL alongside a `removed` block (`lifecycle { destroy = false }`) drops the resource from state without touching Azure.

**Q11. An intermittent `azurerm` API failure occurs only during `terraform apply`. Which environment configuration captures full provider HTTP debug logs to a file while eliminating concurrency noise?**

- **A.** `TF_LOG=INFO` and `terraform apply -refresh=false`
- **B.** `TF_LOG=TRACE TF_LOG_PATH=./debug.log` and `terraform apply -parallelism=1`
- **C.** `TF_LOG=WARN` and `terraform validate -json`
- **D.** `TF_INPUT=0` and `terraform graph -draw-cycles`

> [!success]- Show solution
> **B.** `TF_LOG=TRACE` (or `TF_LOG_PROVIDER=TRACE`) paired with `TF_LOG_PATH` writes full traces to disk, and `-parallelism=1` serializes execution so logs remain readable (remember to scrub secrets before sharing).

### Domain 5 — Modules (Q12–Q15)

**Q12. A child module references `file("scripts/bootstrap.sh")` inside a `local` value. It works when tested inside its own folder, but fails with `no such file or directory` when called from `live/prod/`. Why?**

- **A.** `file()` only works in root modules
- **B.** Relative file paths resolve from the current working directory (`path.cwd`), not the module directory (`path.module`)
- **C.** `locals` cannot call filesystem functions
- **D.** Child modules require `terraform get -update` before `file()` works

> [!success]- Show solution
> **B.** Always write `file("${path.module}/scripts/bootstrap.sh")` inside reusable modules so paths resolve relative to the module itself.

**Q13. You reference a module on GitHub using `source = "git::https://github.com/org/tf-azure-vnet.git?ref=v1.2.0"` and also add `version = "~> 1.2.0"` inside the `module` block. What happens on `terraform init`?**

- **A.** Terraform installs `1.2.9` if available
- **B.** Terraform errors because the `version` argument is valid only for Registry module sources, not Git URLs
- **C.** Terraform ignores `?ref=` and uses `version`
- **D.** Terraform saves the module checksum in `.terraform.lock.hcl`

> [!success]- Show solution
> **B.** Only Terraform Registry module sources accept the `version` meta-argument; Git sources pin versions via `?ref=<tag>` and modules are never recorded in `.terraform.lock.hcl`.

**Q14. A root module declares `variable "environment" { default = "prod" }` and calls a child `module "app" {}`. Inside the child module's `main.tf`, an engineer writes `tags = { env = var.environment }` without declaring `variable "environment"` inside the child module. What occurs?**

- **A.** The child inherits the root variable automatically
- **B.** `terraform validate` fails because child modules have isolated variable scope
- **C.** Terraform reads `TF_VAR_environment` directly into the child module
- **D.** Terraform substitutes `null` silently

> [!success]- Show solution
> **B.** Child modules cannot read root variables or locals unless explicitly declared in the child's `variables.tf` and passed through the `module` block.

**Q15. Your platform team wants to replace a deeply nested module hierarchy (`root -> platform -> network -> subnet`) that requires complex output plumbing with a cleaner design. Which pattern from Brikman and Glenn solves this?**

- **A.** Embed every leaf module inside one monolithic `super-module`
- **B.** Use flat **module composition**, where the root module calls cohesive leaf modules directly and wires their inputs and outputs
- **C.** Copy the module directory into `prod/` and `stage/` folders and edit each copy independently
- **D.** Replace all modules with `terraform_remote_state` calls inside leaf modules

> [!success]- Show solution
> **B.** Composition keeps leaf modules small, independent, and reusable by inverting control to the root module instead of creating deep embedding chains.

### Domain 6 — Core workflow (Q16–Q19)

**Q16. A GitHub Actions pull-request workflow must fail immediately if any `.tf` file in any subdirectory is not canonically formatted, without modifying files on the runner. Which command do you run?**

- **A.** `terraform validate -check`
- **B.** `terraform fmt -check -recursive`
- **C.** `terraform fmt -write=true`
- **D.** `terraform plan -detailed-exitcode`

> [!success]- Show solution
> **B.** `-check` returns a non-zero exit code without rewriting files, and `-recursive` descends into module subdirectories.

**Q17. A CI drift-detection cron job runs `terraform plan -detailed-exitcode` nightly. The step exits with code `2`. What does exit code `2` mean?**

- **A.** The HCL configuration failed syntax validation
- **B.** The state lock could not be acquired
- **C.** The plan succeeded and detected non-empty infrastructure changes (drift or pending updates)
- **D.** The remote backend credentials expired

> [!success]- Show solution
> **C.** With `-detailed-exitcode`, `0` means no changes, `1` means an error, and `2` means the plan succeeded with a non-empty diff.

**Q18. An operator saves a plan via `terraform plan -out=release.plan`. Before they run `terraform apply release.plan`, a teammate either updates the remote state via another apply or edits Azure resource group tags directly in the portal. What happens when the operator applies `release.plan`?**

- **A.** Terraform automatically refreshes and merges the teammate's tag change into `release.plan`
- **B.** Terraform does not re-plan: it rejects the saved plan as stale if remote state changed, or applies the exact frozen actions and overwrites out-of-band portal drift
- **C.** Terraform refuses to run unless `-auto-approve` is passed
- **D.** Terraform runs `terraform fmt` automatically before applying

> [!success]- Show solution
> **B.** Saved plans freeze the prior state snapshot, serial, and planned actions at plan time. Applying a saved plan skips planning: if another Terraform run incremented the state serial, `apply` errors with a stale-plan mismatch; if Azure changed out of band without updating state, `apply` overwrites that drift with the frozen plan.

**Q19. A junior engineer adds a `validation {}` regex check to `variable "storage_name"` and runs `terraform validate` with an invalid name in `terraform.tfvars` to test it. `terraform validate` passes. Why?**

- **A.** `validation {}` runs only during `terraform apply`, never earlier
- **B.** `terraform validate` does not load `.tfvars` files or evaluate variable `validation {}` conditions—run `terraform plan` or `terraform test` instead
- **C.** `validation {}` only triggers when `nullable = false` is set
- **D.** `validation {}` requires HCP Terraform remote execution

> [!success]- Show solution
> **B.** `terraform validate` validates internal HCL syntax and type consistency only; variable `validation {}` blocks execute during `plan`, `apply`, and `test`.

### Domain 7 — State and backends (Q20–Q23)

**Q20. Your team keeps one codebase with `backend "azurerm" {}` and separates `dev`, `stage`, and `prod` using `terraform init -backend-config="key=app-prod.tfstate"`. Why does `backend "azurerm" {}` omit `key` in Git instead of setting `key = var.state_key`?**

- **A.** `backend` blocks do not allow `use_azuread_auth` inside `.tf` files
- **B.** `backend` blocks cannot reference `var.*` or `local.*` expressions, so partial config lets CI inject per-environment keys cleanly
- **C.** Terraform refuses to encrypt state unless `backend` is empty
- **D.** Partial `backend` blocks disable remote locking for faster CI runs

> [!success]- Show solution
> **B.** Because `backend {}` blocks evaluate before variables and locals, partial backend configuration plus `-backend-config` lets one codebase target isolated state blobs per environment.

**Q21. A CI runner crashes mid-apply while holding a lease on `app-prod.tfstate` in Azure Blob Storage. Every subsequent plan fails with `Error acquiring the state lock` and prints `ID: 9f2a1c4e-...`. What is the right remediation?**

- **A.** Add `-lock=false` permanently to the CI pipeline
- **B.** Verify no other apply is actively running, then execute `terraform force-unlock 9f2a1c4e-...`
- **C.** Delete the `.tfstate` blob from the Azure portal
- **D.** Run `terraform workspace delete default`

> [!success]- Show solution
> **B.** Confirming no live process holds the lock and running `terraform force-unlock <LOCK_ID>` clears the orphaned lease without risking concurrent state corruption.

**Q22. Someone manually added an emergency NSG rule in the Azure portal during an outage, and the team decides to keep it permanently. Running `terraform apply -refresh-only` updates the state file. Does that stop the next `terraform plan` from wanting to delete the rule?**

- **A.** Yes, `-refresh-only` automatically writes the new rule into `main.tf`
- **B.** No, `-refresh-only` updates state only; you must also encode the matching `azurerm_network_security_rule` in HCL
- **C.** Yes, as long as `ignore_changes = all` is omitted
- **D.** No, you must run `terraform refresh` instead

> [!success]- Show solution
> **B.** `-refresh-only` aligns **state** with reality, not **code** with reality. Without adding the rule to HCL, the next normal `plan` detects that code lacks the rule and plans to delete it.

**Q23. You mark an `output "db_password"` with `sensitive = true` in a shared networking/data root consumed via `terraform_remote_state`. Which statement is true?**

- **A.** `db_password` is encrypted separately and hidden from `terraform_remote_state` consumers
- **B.** `db_password` is masked in CLI stdout, but remains stored in plaintext in the state JSON and readable by any state consumer or `terraform output -json`
- **C.** `sensitive = true` prevents Terraform from writing `db_password` to saved plan files
- **D.** `sensitive = true` automatically rotates the password in Key Vault

> [!success]- Show solution
> **B.** `sensitive = true` only redacts terminal display. Always restrict state RBAC, encrypt the storage account, and prefer Key Vault runtime injection or `ephemeral` values.

### Domain 8 — Read, generate, and modify configuration (Q24–Q27)

**Q24. An engineer provisions 3 Azure subnets using `count = length(var.subnets)` over `["snet-web", "snet-api", "snet-db"]`. Later they remove `"snet-web"` from the front of the list. What does `terraform plan` propose?**

- **A.** Destroy `"snet-web"` only, leaving `"snet-api"` and `"snet-db"` untouched
- **B.** Re-index `"snet-api"` (`[0]`) and `"snet-db"` (`[1]`) and destroy index `[2]`, forcing recreation/replacement of surviving subnets
- **C.** Automatically convert `count` to `for_each` without disruption
- **D.** Fail during `terraform validate`

> [!success]- Show solution
> **B.** `count` keys state addresses by numeric index, so removing an early element shifts all subsequent indices. Using `for_each = toset(...)` or a map keeps keys stable.

**Q25. Your configuration defines `variable "sku" { default = "Standard_B2s" }`, exports `TF_VAR_sku="Standard_D2s_v5"`, sets `sku = "Standard_D4s_v5"` in `terraform.tfvars`, and runs `terraform apply -var="sku=Standard_E2s_v5"`. Which VM size deploys?**

- **A.** `Standard_B2s`
- **B.** `Standard_D2s_v5`
- **C.** `Standard_D4s_v5`
- **D.** `Standard_E2s_v5`

> [!success]- Show solution
> **D (`Standard_E2s_v5`).** Command-line `-var` flags sit at Tier 6, the highest tier of the variable precedence ladder.

**Q26. A Terraform apply provisions an `azurerm_key_vault` and an `azurerm_key_vault_secret` in the same run, but the secret fails with `403 Forbidden` even though the Terraform service principal has RBAC assigned via `azurerm_role_assignment`. Why?**

- **A.** `azurerm_key_vault_secret` cannot run in the same root module as `azurerm_key_vault`
- **B.** Terraform has no implicit attribute dependency between the secret and the role assignment, so it attempts secret creation before RBAC exists
- **C.** `azurerm_key_vault` blocks secret creation unless `purge_protection_enabled = false`
- **D.** `data` sources must create Key Vault secrets instead of `resource` blocks

> [!success]- Show solution
> **B.** Because the secret references `key_vault_id` (not the role assignment), add `depends_on = [azurerm_role_assignment.<name>]` so Terraform waits for the data-plane permission before writing the secret.

**Q27. You add a `check "api_health"` block with a scoped `data "http" "endpoint"` block that curls your newly deployed App Service, and the endpoint returns HTTP `503` during `terraform apply`. What happens to the apply?**

- **A.** `terraform apply` immediately aborts and rolls back the App Service
- **B.** `terraform apply` completes, records the failed assertion in state, and emits a non-blocking warning
- **C.** `terraform validate` catches the HTTP `503` before `plan` runs
- **D.** Terraform automatically re-runs `apply` until it receives HTTP `200`

> [!success]- Show solution
> **B.** `check {}` blocks are continuous, non-blocking health assertions that warn on failure; use `lifecycle { precondition / postcondition }` when a failure must halt execution.

### Domain 9 — HCP Terraform and enterprise platforms (Q28–Q30)

**Q28. A security team configures an HCP Terraform Sentinel policy set to block deployments of public Azure Storage accounts by default, while allowing an authorized incident responder to override the failure during an emergency. Which enforcement level is required?**

- **A.** `advisory`
- **B.** `soft-mandatory`
- **C.** `hard-mandatory`
- **D.** `run-task-optional`

> [!success]- Show solution
> **B (`soft-mandatory`).** `advisory` only warns, `hard-mandatory` blocks with no override, and `soft-mandatory` stops the run until an authorized user overrides it with a justification.

**Q29. In a VCS-connected HCP Terraform workspace, what happens automatically when a developer opens a pull request against `main` versus when that pull request is merged?**

- **A.** Opening a PR runs `apply`; merging runs `destroy`
- **B.** Opening a PR triggers a **speculative plan** (read-only preview); merging triggers a full run (`plan` and queued/approved `apply`)
- **C.** Opening a PR locks the workspace indefinitely; merging runs `terraform fmt` only
- **D.** Both opening and merging require manual `terraform push` from a developer laptop

> [!success]- Show solution
> **B.** Speculative plans validate pull requests safely without mutating state or infrastructure, reserving state-mutating runs for merges to the tracked branch.

**Q30. Your company runs OpenTofu 1.8 in self-hosted GitHub Actions on a private Azure virtual network and wants HCP-like PR plan previews, per-PR locking, and OPA policy gates without migrating to HashiCorp's closed-source SaaS. Which platform model fits?**

- **A.** Local `terraform.tfstate` committed to Git
- **B.** An OpenTofu-compatible TACOS platform (such as Spacelift, env0, Scalr, or self-hosted Atlantis) with private runner agents
- **C.** `terraform refresh` scheduled via cron on a developer laptop
- **D.** Using `cloud {}` without a `hostname` argument in OpenTofu

> [!success]- Show solution
> **B.** OpenTofu-compatible TACOS platforms and self-hosted Atlantis bring PR speculative plans, state/run locking, and OPA gates into private Azure networks without HCP Terraform lock-in.

## 5. Exam-day pacing and OpenTofu scope delta

Keep these operational differences clear when switching between HashiCorp certification exams and production OpenTofu or Azure teams. Both exam alignment and production practice favor versioned-source-of-truth reconciliation over manual state intervention, the GitOps contract formalized by Beetz and Harrer [5].

| Dimension | HashiCorp Associate exam scope | Azure / OpenTofu production reality |
|---|---|---|
| **Workspaces** | Tests CLI workspaces (`terraform workspace`) and HCP workspaces neutrally | Prefer folder and `backend "azurerm"` key isolation over CLI workspaces for prod |
| **Policy engine** | Emphasizes Sentinel (`advisory`, `soft-mandatory`, `hard-mandatory`) | Use OPA/Conftest, Trivy, or Checkov when running OpenTofu or GitHub Actions |
| **State encryption** | Focuses on backend server-side encryption and RBAC access control | Combine Azure Storage encryption and RBAC with OpenTofu client-side state encryption where needed |
| **Deprecated commands** | Recognizes `refresh` and `taint` historically while testing `-refresh-only` and `-replace` | Never run `refresh` or `taint` in production; enforce `-refresh-only`, `-replace`, and `moved` blocks |
| **Module / CI parity** | Tests `.terraform.lock.hcl` and Registry `version` constraints | Use `terraform providers lock` across OSes and matrix-test `terraform` and `tofu` in CI |

*Table 3: HashiCorp Associate exam scope contrasted with Azure and OpenTofu production practice.*

> [!tip] Exam-day pacing check
> Read the last sentence of every scenario question first so you know whether the question asks for a **syntax check**, a **state mutation**, or a **plan preview**. On the 60-minute live exam, flag any ambiguous question, finish the full set in under 45 minutes, and use your final 15 minutes to verify exact flag names (`-refresh-only` vs `-refresh=false`, `-check` vs `-diff`, `fmt` vs `validate`).

## Key takeaways

- Map every missed practice question back to its exact objective (`1a`–`9b`) and re-read that single Theme note rather than rereading the whole curriculum.
- Separate **command purpose** from **flag behavior**: `-refresh-only` vs `-refresh=false`, `-replace` vs `-target`, and `validate` vs `plan` account for the majority of avoidable errors.
- Keep HCP Terraform (`cloud {}`, Sentinel, workspaces, private registry) and OpenTofu/self-hosted TACOS concepts distinct so you know which behaviors are engine-wide versus platform-specific.

## References

1. A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). *A Systematic Mapping Study of Infrastructure as Code Research.* Information and Software Technology (preprint: arXiv:1807.04872). https://arxiv.org/abs/1807.04872
2. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). DOI: https://doi.org/10.1007/978-3-642-45065-5_19
3. C. Gray and D. Cheriton (1989). *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency.* ACM SOSP 1989 (SIGOPS Operating Systems Review). DOI: https://doi.org/10.1145/74851.74870
4. A. B. Kahn (1962). *Topological Sorting of Large Networks.* Communications of the ACM, 5(11), 558–562. DOI: https://doi.org/10.1145/368996.369025
5. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. DOI: https://doi.org/10.1109/MS.2021.3119106
6. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). DOI: https://doi.org/10.1109/ICSE.2019.00033
7. R. Opdebeeck et al. (2025). *An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance.* IEEE/ACM MSR 2025. DOI: https://doi.org/10.1145/3793302.3793355
8. S. Bhagvanthakur (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* IEEE IC2E / arXiv:2608.18173. DOI: https://doi.org/10.48550/arXiv.2608.18173
9. HashiCorp. *Terraform Documentation.* https://developer.hashicorp.com/terraform/docs
10. HashiCorp. *Terraform Associate Certification Guide.* https://developer.hashicorp.com/certifications/infrastructure-automation

**Next chapter:** Look up any unfamiliar term from all six source books in [[DevOps/Terraform/08_Practice_And_Reference/04_Glossary|04 — Glossary]].
