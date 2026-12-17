---
tags: [terraform, azure, iac, devops, study-plan, learning]
created: 2026-12-16
updated: 2026-12-17
source:
  - https://developer.hashicorp.com/terraform/docs
  - https://opentofu.org/docs/
  - https://www.hashicorp.com/certification/terraform-associate
  - https://learn.microsoft.com/en-us/azure/developer/terraform/
---

# 00 — Terraform study plan (10 weeks)

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Playbook: [[DevOps/Terraform/00_How_To_Learn_And_Progress|How to learn and track progress]]

**Goal:** You will go from never having run `terraform plan` to designing, testing, and shipping production-grade Azure infrastructure with Terraform or OpenTofu. You will finish with a layered, policy-checked stack in Git that you can explain and defend in an interview.

**Time budget:** Invest 6–8 hours per week for 10 weeks (about 60–80 hours total). If you already work in Azure and DevOps every week, you can compress the plan to 5–6 weeks by combining the day rows. If Azure identities and networking are new to you, take 12 weeks and repeat the lab in any week that feels rushed.

## Before you start

Complete every item below before your first `terraform apply`, because setup mistakes here waste billed hours later. If you have verified an item in a terminal, tick its box; do not tick a box merely because you installed the tool.

- [ ] You have a dedicated sandbox Azure subscription, separate from production and personal subscriptions.
- [ ] You have a cost budget with email alerts at a low threshold, and you know how to delete a resource group.
- [ ] You have installed Azure CLI and signed in, and `az account show` shows your sandbox subscription as active.
- [ ] `tenv` is installed, and Terraform `1.10`–`1.12+` (or OpenTofu) is pinned and selectable with `tenv use`.
- [ ] You have installed VS Code with the HashiCorp Terraform extension, and HCL syntax highlighting plus `terraform fmt` on save work.
- [ ] You have installed and configured Git, and you have a GitHub account with a private repository ready for your lab code.
- [ ] You use a password manager with MFA on both your Azure and GitHub accounts.
- [ ] You have blocked calendar time: either 2 × 3-hour sessions or 4 × 90-minute sessions per week.

> [!warning] Use a dedicated sandbox subscription
> Do not learn in a production subscription, because a single mistaken `terraform destroy` can delete real workloads. Create or request a sandbox subscription (or a tightly scoped sandbox resource group if you cannot create subscriptions), set the budget alert first, and delete each lab resource group when you finish.

## Weekly plan

Work the weeks in order and meet the mastery check before you move on. State safety in Weeks 4–5 and policy checks in Week 9 protect every later week, so do not skip them to reach the workload chapters faster.

### Week 1 — Foundations and tools

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age\|IaC principles and the Cloud Age]] | Explain snowflake systems, drift, and immutable infrastructure with one Azure example each |
| 2 | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|Terraform workflow and architecture]] | Run `init`, `validate`, `plan`, and `apply` on a single resource group and destroy it cleanly |
| 3 | [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth\|Setup, providers, and Azure auth]] | Pin `azurerm ~> 4.0`, configure `features {}`, and authenticate without a stored client secret |
| 4 | Review and setup drills | Score at least 70% on the Theme 1 exercises and verify every setup checklist item |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 0 — Sandbox setup and first apply]].

**Mastery check:** You can explain, in 60 seconds, why a snowflake server is a liability and what Terraform state actually records.

### Week 2 — HCL language, part 1

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources\|HCL blocks, resources, and data sources]] | Write formatted HCL2 with one argument per line and look up an existing resource with a `data` block |
| 2 | [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs\|Variables, types, locals, and outputs]] | Define typed variables with validation, derive names in `locals`, and mark secret outputs `sensitive = true` |
| 3 | [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions\|Expressions, templates, and functions]] | Build a conditional resource and a templated name with `for` expressions and core functions |
| 4 | Drills and review | Refactor a messy one-line block into canonical `terraform fmt` output and pass `terraform validate` |

**Mastery check:** You can write a complete root module from memory and predict its plan summary before you run `terraform plan`.

### Week 3 — HCL language, part 2

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks\|Iteration: for_each, count, and dynamic blocks]] | Replace a `count` collection with keyed `for_each` and explain why insertion no longer re-indexes resources |
| 2 | [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks\|Dynamic blocks]] | Emit repeated NSG rules or tags with a `dynamic` block instead of copy-pasted sub-blocks |
| 3 | [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources\|Utility providers and state-only resources]] | Generate a random suffix and a local file with utility providers, and state exactly what lands in state |
| 4 | Review and exercises | Score at least 80% on the Theme 2 exercises, including `for_each` versus `count` scenarios |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 1 — HCL, variables, and iteration]].

**Mastery check:** You can choose `for_each`, `count`, or a `dynamic` block for a new requirement and defend the choice in one sentence.

### Week 4 — Engine and state, part 1

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks\|DAG, dependencies, lifecycle, and checks]] | Read a visualized graph, break a deliberate cycle, and add a `check` block that fails on a bad SKU |
| 2 | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|State internals and the Azure remote backend]] | Bootstrap `backend "azurerm"` with a dedicated state container, Blob versioning, soft delete, and lease locking |
| 3 | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|Backend authentication]] | Switch the backend to `use_azuread_auth = true` and prove a second terminal respects the state lock |
| 4 | [[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State\|State isolation, workspaces, and cross-state]] | Split one root into per-environment roots with separate state keys and consume an output through remote state |

**Mastery check:** You can explain why state locking prevents corruption but cannot prevent two branches from reversing each other's intent.

### Week 5 — Engine and state, part 2

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|State surgery, refactoring, import, and drift]] | Import a portal-created resource group with an `import` block and reach an empty follow-up plan |
| 2 | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|Refactoring with moved blocks]] | Rename a resource address with a `moved` block and prove the plan shows no destroy |
| 3 | [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting\|Debugging, logging, and troubleshooting]] | Reproduce a provider error, then diagnose it with `TF_LOG` levels and plan JSON instead of guessing |
| 4 | Drift drill and review | Make an out-of-band portal change, detect it with a refresh-only plan, and reconcile it from code |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 2 — Remote state, import, and refactoring]].

**Mastery check:** You can reconcile drift and complete a refactor without destroying a stateful resource, and you can prove both with an empty plan.

### Week 6 — Modules and architecture

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|Module design, composition, and versioning]] | Extract a reusable network module with documented inputs and outputs, then pin it with a Git tag |
| 2 | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|Module composition]] | Compose two child modules into one root and keep the plan summary small enough to review line by line |
| 3 | [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region\|Multi-provider, multi-subscription, and multi-region]] | Pass aliased `azurerm` providers into a module with `configuration_aliases` across two regions |
| 4 | [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces\|IaC stack architecture and design forces]] | Score one real layout against CUPID and cohesion/coupling, and justify each state boundary in writing |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 3 — Modules and multi-subscription design]].

**Mastery check:** You can look at any root module and state in one sentence each what it owns, who consumes it, and what breaks if it changes.

### Week 7 — Azure workloads, part 1

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns\|Azure networking and security patterns]] | Build a VNet with private subnets, NSG rules as separate resources, and a private endpoint with private DNS |
| 2 | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns\|Networking security defaults]] | Set `public_network_access_enabled = false` where the service allows it and verify the deny with a negative test |
| 3 | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners\|Azure VMs, VMSS, Packer, and provisioners]] | Bake a Packer `azure-arm` image, deploy a VM scale set from it, and remove any `remote-exec` provisioner |
| 4 | Review and cost check | Configure rolling upgrades for the VMSS, confirm health probes gate replacement, and delete unused lab images |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 4 — Networking and immutable VMs]].

**Mastery check:** You can explain why you bake an image instead of configuring a live VM, and name one case where you deliberately do not.

### Week 8 — Azure workloads, part 2

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|Azure Kubernetes Service (AKS) with Terraform]] | Deploy an AKS cluster with a user-assigned identity and workload identity, in a root separate from workload manifests |
| 2 | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|AKS node pools and upgrades]] | Add a second node pool, set a Kubernetes version policy, and plan a cluster upgrade without downtime surprises |
| 3 | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime\|Azure serverless, App Service, and zero downtime]] | Deploy a Function App behind a staging slot, swap slots, and prove the production slot never goes empty |
| 4 | Review and exercises | Score at least 80% on the Theme 5 exercises, including a `create_before_destroy` cycle scenario |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 5 — AKS and serverless workloads]].

**Mastery check:** You can draw your Week 7–8 architecture, label every trust boundary, and state which parts Terraform owns and which parts the platform owns.

### Week 9 — Security, testing, and CI/CD

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform\|Secrets, Key Vault, and ephemeral Terraform]] | Enable RBAC authorization on a Key Vault, fetch secrets by managed identity, and prove no secret is committed to Git |
| 2 | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest\|Static analysis, native tests, and Terratest]] | Gate a pull request on `fmt`, `validate`, and `tflint`, then run one `terraform test` suite and one Terratest check |
| 3 | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps\|Policy as code, compliance, and FinOps]] | Deny public storage and missing tags over plan JSON with OPA or Conftest, and attach a cost estimate to the plan |
| 4 | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows\|CI/CD, GitOps, and team workflows]] | Wire GitHub Actions with OIDC login to post the plan on the pull request and apply the saved plan only from `main` |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 6 — Secrets, policy, and CI/CD]].

**Mastery check:** You can walk a reviewer through one pull request and show the plan, the policy results, and the saved-plan apply that shipped it.

### Week 10 — Enterprise scale and consolidation

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms\|HCP Terraform and TACOS platforms]] | Compare your `backend "azurerm"` setup with HCP Terraform and Terragrunt, and write down your justified choice |
| 2 | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering\|Enterprise Azure landing zones and layering]] | Sketch a layered landing zone with separate state per layer and label the owner of each layer |
| 3 | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu\|Custom providers, alternative interfaces, and OpenTofu]] | Explain the provider protocol and run `tofu` against one lab root to verify compatibility |
| 4 | [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|Practice exam and objective map]] plus [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet\|the CLI and HCL cheat sheet]] | Take the practice exam closed-book, review every wrong answer in [[DevOps/Terraform/08_Practice_And_Reference/04_Glossary\|the glossary]], and re-run the capstone lab from a clean sandbox |

**Lab:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 7 — Enterprise capstone and consolidation]].

**Mastery check:** You can score at least 80% on the practice exam, rebuild the capstone stack from Git alone, and explain each layer's state boundary.

## Daily rhythm (90 minutes)

Protect the order inside each session, because recall before reading is what makes the material stick. Shorten a day by cutting reading time, never by skipping the cleanup check.

1. **10 min** — recall yesterday with no notes: explain one concept out loud.
2. **30 min** — read one note and highlight only the decision tables.
3. **35 min** — write HCL and run `terraform plan` before you open any solution.
4. **10 min** — record three bullets in your own words plus one question to revisit.
5. **5 min** — check the plan summary, confirm no lab resource is silently billing, and plan tomorrow.

## Active-recall prompts

Use these prompts at the end of each week, standing up and away from the keyboard. If you need notes to answer one prompt, you have found next week's first task.

- "Explain the difference between mutable configuration and immutable replacement in one Azure example each."
- "When do you choose `for_each` over `count`, and what breaks if you insert into a `count` list?"
- "Why does `backend "azurerm"` with lease locking protect state, and what does it not protect?"
- "What does Terraform plan as a destroy when you rename a resource without a `moved` block?"
- "Why does a secret still land in state even when you fetch it from Key Vault?"
- "How does a `check` block or an OPA policy over plan JSON catch a mistake before apply?"
- "When do you split state into stacks instead of splitting code into modules?"
- "How do layered landing zones limit blast radius compared with one giant root module?"

## Resources

Use the official documentation whenever a book example disagrees with current tooling. The provider registry always describes the version you actually run.

| Resource | Use |
|---|---|
| [Terraform documentation](https://developer.hashicorp.com/terraform/docs) | Language, CLI, state, and testing reference |
| [OpenTofu documentation](https://opentofu.org/docs/) | Open-source fork behavior and migration notes |
| [HashiCorp `azurerm` provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest) | Resource arguments, deprecations, and 4.x renames |
| [Terraform on Microsoft Learn](https://learn.microsoft.com/en-us/azure/developer/terraform/) | AzureRM backend, authentication, and best-practice modules |
| [HashiCorp Terraform Associate (003)](https://www.hashicorp.com/certification/terraform-associate) | Official exam objectives for Theme 8 practice |
| [Azure documentation](https://learn.microsoft.com/en-us/azure/) | Service limits, regions, and networking concepts behind the patterns |

## Progress log

Log one row per week while the details are fresh, because the log is your evidence for what you actually mastered. A low confidence score is useful data, not a failure.

| Week | Date | Hours | Labs done | Confidence (1–5) | Notes |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |

**Next chapter:** Start Week 1 with [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age|01 — IaC principles and the Cloud Age]], and complete [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 0]] in your sandbox subscription.