---
tags: [terraform, azure, iac, devops, learning, mastery-guide, progress]
created: 2026-12-17
updated: 2026-12-17
source:
  - https://developer.hashicorp.com/terraform/docs
  - https://opentofu.org/docs/
  - https://registry.terraform.io/providers/hashicorp/azurerm/latest
  - https://learn.microsoft.com/en-us/azure/developer/terraform/
  - https://www.hashicorp.com/certification/terraform-associate
  - "Hasan Toor, How to Use AI to Learn Any Skill 10x Faster (field guide)"
  - "Bloom, B. S. (1984). The 2 sigma problem: The search for methods of group instruction as effective as one-to-one tutoring. Educational Researcher."
  - "VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. Educational Psychologist."
  - "Kestin, G., Miller, K., et al. (2025). AI tutoring outperforms in-class active learning: an RCT. Scientific Reports."
  - "Bastani, H., et al. (2025). Generative AI can harm learning: evidence from a field experiment. PNAS."
  - "Roediger, H. L., & Karpicke, J. D. (2006). Test-enhanced learning: taking memory tests improves long-term retention. Psychological Science."
  - "Ebbinghaus, H. (1885). Über das Gedächtnis (Memory: A Contribution to Experimental Psychology)."
  - "Cepeda, N. J., et al. (2006). Distributed practice in verbal recall tasks: a review and quantitative synthesis. Psychological Bulletin."
  - "Ericsson, K. A., Krampe, R. T., & Tesch-Römer, C. (1993). The role of deliberate practice in the acquisition of expert performance. Psychological Review."
  - "De Simone, M., et al. (2025). Structured learning routes and foundational skills: evidence from the World Bank Edo State trial."
---

# 00 — How to learn Terraform and track your progress

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Related: [[DevOps/Terraform/00_Study_Plan|10-week study plan]] · [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Hands-on Azure labs]] · [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|Practice exam]]

**In one sentence:** Borrowing Terraform answers from AI or documentation gets one resource group deployed today, while building real infrastructure-as-code skill means you can predict a `terraform plan`, diagnose a state lock, and defend a layered Azure stack in production with every AI tab closed.

**If you remember only one thing:** Treat AI as a Socratic tutor that asks and critiques, not as a code vending machine that answers — if AI is doing the thinking, you are not learning.

## 1. Why this guide works (the research-backed rules)

Most learners use AI as a faster search box: they paste an error, copy the generated HCL, and run `terraform apply`. That workflow feels productive because the apply succeeds, yet it usually leaves you unable to explain why the plan wanted to destroy a resource or why a state lock appeared. The evidence below shows what actually builds durable skill: retrieval, feedback, spacing, and targeted practice on your weakest sub-skills.

The strongest pattern across decades of research is that one-to-one tutoring lifts learning far above passive instruction. Adding a structured AI tutor that questions your reasoning instead of handing over code reproduces part of that effect, but only when you attempt the problem first and face a solo test afterward. Terraform is easy to fake because a copied `terraform apply` can succeed without you understanding the plan; it is hard to prove because real skill appears only when you predict a plan, diagnose a state lock, or defend a destroy with the AI closed.

| Principle and study                                                                          | What the evidence shows                                                                                                                                                                                                                                                    | How this guide applies it                                                                         |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Tutor, not search box — Bloom (1984)                                                         | One-to-one tutoring lifted students about 2 standard deviations above classroom teaching, roughly the 98th percentile                                                                                                                                                      | Use AI as a personal tutor that diagnoses your gaps, not as a mass-instruction chatbot            |
| Tutor, not search box — VanLehn (2011)                                                       | Meta-analysis: human tutoring produced about 0.79 SD; step-based computer tutors produced about 0.76 SD                                                                                                                                                                    | Make the AI force step-by-step work instead of handing over finished HCL                          |
| Tutor, not search box — Kestin, Miller et al. (2025, *Scientific Reports*)                   | Harvard physics RCT with 194 students: a pedagogically constrained AI tutor produced more than 2× the learning gains of an active-learning class in less time                                                                                                              | A structured, question-driven AI session beats passively reading or watching a lecture            |
| Guardrails against the answer crutch — Bastani et al. (2025, *PNAS*)                         | Wharton math field experiment with nearly 1,000 students in Turkey: plain chat raised practice performance by 48% but students scored 17% worse on exams taken without AI; the guardrailed hint-only GPT Tutor raised practice by 127% with ±0% exam change versus control | Make the AI withhold finished HCL and ask for your attempt first, then close it for a solo test   |
| Make AI quiz you (testing effect) — Roediger & Karpicke (2006)                               | Repeated testing produced 61% one-week recall versus 40% for repeated rereading, while rereaders felt more confident                                                                                                                                                       | Answer quizzes and predict plans instead of rereading notes or AI summaries                       |
| Space it out (forgetting curve) — Ebbinghaus (1885); Cepeda et al. (2006)                    | Retention decays without review; spaced review beats massed review and the optimal gap grows with the retention interval                                                                                                                                                   | Schedule recall reviews on Day 1, Day 3, Day 7, and Day 16 instead of leaving notes untouched     |
| Practice with instant feedback (deliberate practice) — Ericsson, Krampe & Tesch-Römer (1993) | Expert performance grows from effortful practice on specific weaknesses with immediate feedback, not time served                                                                                                                                                           | Role-play tough reviews and drills targeted at your lowest-confidence sub-skill                   |
| Structure beats raw access — De Simone et al. (2025, World Bank Edo State trial in Nigeria)  | Students gained about 0.3 standard deviations in six weeks through a structured routine, roughly 1.5–2 years of ordinary schooling                                                                                                                                         | A repeatable daily loop produces more progress than unlimited but unstructured access to material |

> [!important] The core rule
> **If AI is doing the thinking, you are not learning. Make it ask, not answer.**

## 2. How to run every study session

Every study session follows the same six steps in the same order, because attempting recall before reading is what makes the material stick. If time runs short, trim minutes inside the step order rather than skipping the cleanup check or the solo test.

> **"Put AI inside a routine: same time, same steps, every day."**

```mermaid
flowchart LR
    A["1. Map (recall the target sub-skill)"] --> B["2. Attempt (write HCL or predict a plan)"]
    B --> C["3. Tutor (Socratic questions, source-grounded)"]
    C --> D["4. Quiz (bug-spot and plan prediction)"]
    D --> E["5. Teach Back (Feynman to a 12-year-old)"]
    E --> F["6. Solo Test (AI and notes closed)"]
    F --> G["Spaced Review (1 / 3 / 7 / 16d)"]
    G --> A
```

### Standard session (60–90 min)

Use this template on focused days and adjust it inside the 60–90 minute band by trimming tutor and quiz time, never by cutting cleanup.

| Step               | Minutes | What you do                                                                                          |
| ------------------ | ------- | ---------------------------------------------------------------------------------------------------- |
| 1. Map             | 5       | Say out loud which sub-skill you target and list two questions you cannot yet answer                 |
| 2. Attempt         | 25      | Write HCL or predict a `terraform plan` in a blank file before opening any note or AI chat           |
| 3. Tutor           | 15      | Paste the vault note and ask the Socratic Tutor prompt one question at a time                        |
| 4. Quiz            | 10      | Answer bug-spotting and plan-prediction questions with answers hidden until your reply               |
| 5. Teach Back      | 10      | Explain the mechanism aloud to an imaginary 12-year-old and answer every "why?"                      |
| 6. Solo Test       | 10      | Close AI and notes, then write one block, predict one plan, or explain one mechanism alone           |
| 7. Log and cleanup | 5       | Record gaps and spaced-review dates, then verify sandbox cleanup and confirm nothing bills overnight |

> **"Spend more time answering questions than reading answers."**

### Micro-sprint (25 min)

Use this sprint on busy days so the habit never breaks, because *structure beats raw access*.

| Step | Minutes | What you do |
|---|---|---|
| 1. Map | 2 | Name one sub-skill and one question from yesterday's session |
| 2. Attempt | 9 | Write or fix one small HCL block or predict one plan summary from memory |
| 3. Tutor | 5 | Ask one grounded question and wait for the smallest hint |
| 4. Quiz | 3 | Answer two recall questions with answers hidden |
| 5. Teach Back | 3 | Explain the concept in three sentences and survive one "why?" |
| 6. Solo Test | 2 | Reproduce one line or one rule with AI and notes closed |
| 7. Cleanup check | 1 | Confirm `terraform destroy` ran or no compute resource is running, then log the row |

> [!tip] Expert corner — source grounding
> **"Give AI the source. Ask it to cite where each answer comes from."** Always paste the relevant Terraform vault note (the note listed under "Ground your AI in" for your current sub-skill) or the matching official page from `developer.hashicorp.com/terraform/docs` or `registry.terraform.io/providers/hashicorp/azurerm/latest` into your AI tutor, and instruct it to teach *only* from that source, cite the note or doc section for every rule, and say "not in the provided source" when unsure. `azurerm` changed attribute names between 3.x and 4.x, so ungrounded AI often hallucinates outdated attributes such as `enable_rbac_authorization` instead of `rbac_authorization_enabled`, or suggests key-based access instead of `use_azuread_auth = true` on the `backend "azurerm"` block.

## 3. Skill decomposition and mastery roadmap

The 33-note vault decomposes into 10 ordered sub-skills ranked by how much each one unlocks. Work them in order, because each sub-skill assumes the mental models built by the ones above it.

### Sub-skill 01 — Core IaC mental model, state triplet, and Entra auth

- **Why it unlocks everything next:** Every later command, error message, and production decision depends on understanding the desired-state, state-file, and Azure-reality triangle and how Terraform authenticates to Azure without stored secrets.
- **Ground your AI in:** [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age|01 — IaC principles and the Cloud Age]], [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture|02 — Terraform workflow and architecture]], [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth|03 — Setup, providers, and Azure auth]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 0 — Sandbox setup and first apply]].
- **20-minute "Attempt First" cold drill:** In an empty folder, write `main.tf` from memory that pins `required_version = ">= 1.10.0, < 2.0.0"`, requires `azurerm ~> 4.0`, declares `features {}` inside the provider block, reads `subscription_id` from a variable, and creates one tagged `azurerm_resource_group` in `West Europe`. Run `terraform init`, `validate`, and `plan -out=lab0.tfplan`, predict the summary before you read it, then apply and destroy.
- **Feynman Teach-Back target ("Why?" test):** "Why does Terraform need a state file if Azure already knows what exists, and why does the provider block require an empty `features {}` block?"
- **Solo Test pass criterion (close AI & notes):** Explain the desired-state, state-file, and Azure-reality loop in 60 seconds using your resource group example, then run a clean apply and destroy with no credentials or subscription IDs hardcoded in HCL.

### Sub-skill 02 — Canonical HCL2, types, variables, and data sources

- **Why it unlocks everything next:** Clean blocks, typed inputs, `locals`, and outputs are the vocabulary you reuse in every module, test, and policy you write afterward.
- **Ground your AI in:** [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources|01 — HCL blocks, resources, and data sources]], [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs|02 — Variables, types, locals, and outputs]], [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions|03 — Expressions, templates, and functions]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 1 — HCL, variables, random_string, and iteration]].
- **20-minute "Attempt First" cold drill:** From a blank file, write a root with a string variable `environment` validated for `dev` or `test`, a `vnet_cidr` variable, a `subnets` map of `object({ netnum = number })`, a `data "azurerm_client_config" "current"` lookup, and a `locals` block that builds a consistent tag map. Output the resource group identifier and one `sensitive = true` value, then run `terraform fmt -check`, `validate`, and `plan`.
- **Feynman Teach-Back target ("Why?" test):** "Why do you declare a variable type if you already wrote the correct value, and why does `sensitive = true` hide a value in the plan but still leave it visible in state?"
- **Solo Test pass criterion (close AI & notes):** Write a 30-line root from memory with typed variables, a validation block, `locals`, a data source, and a sensitive output; it must pass `terraform validate` and produce the predicted plan.

### Sub-skill 03 — Identity-safe iteration (`for_each`, `count`, `dynamic`) and utility providers

- **Why it unlocks everything next:** Identity-safe resource addresses prevent accidental destroy-and-recreate cycles that dominate real Azure incidents, module lists, and policy loops.
- **Ground your AI in:** [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks|04 — Iteration: for_each, count, and dynamic blocks]], [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources|05 — Utility providers and state-only resources]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 1 — HCL, variables, random_string, and iteration]].
- **20-minute "Attempt First" cold drill:** Provision an `azurerm_subnet` collection with `for_each = var.subnets` and `cidrsubnet`, an `azurerm_network_security_rule` collection from a rule map, and a `random_string` with `numeric = true` for a Storage Account suffix. Run `terraform state list` and verify keyed addresses such as `azurerm_subnet.tier["app"]`. Remove one map key and predict whether any surviving subnet is re-indexed.
- **Feynman Teach-Back target ("Why?" test):** "Why does removing the middle item from a `count` list re-index resources, and why is `for_each` safer for identity-bearing collections?"
- **Solo Test pass criterion (close AI & notes):** Choose `for_each`, `count`, or a `dynamic` block for a new requirement and defend the choice in two sentences, backed by an actual plan showing only the new key added and zero changes to existing keys.

### Sub-skill 04 — DAG ordering, `lifecycle`, `check` blocks, and remote `azurerm` backend

- **Why it unlocks everything next:** Once you can read the dependency graph and trust remote state with lease locking, you can safely refactor, scale teams, and debug production plans.
- **Ground your AI in:** [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks|01 — DAG, dependencies, lifecycle, and checks]], [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend|02 — State internals and the Azure remote backend]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 2 — Entra azurerm remote backend, import, and moved]].
- **20-minute "Attempt First" cold drill:** Wire two resources through an implicit reference, inspect ordering with `terraform graph`, then add a `check` block that asserts an allowed SKU and a `lifecycle` rule you can explain. Configure a partial `backend "azurerm" {}` block plus a `.tfbackend` file using `use_azuread_auth = true`, initialize it with `terraform init -backend-config=...`, and predict what happens to existing state.
- **Feynman Teach-Back target ("Why?" test):** "Why does a Blob lease lock stop two applies from corrupting state, yet does not stop two branches from undoing each other's intended changes?"
- **Solo Test pass criterion (close AI & notes):** Sketch the DAG for five resources, explain why an implicit reference is preferred over `depends_on`, and complete a backend migration that ends in a clean `No changes` plan.

### Sub-skill 05 — State isolation, cross-state contracts, state surgery (`import`, `moved`, `removed`), and debugging

- **Why it unlocks everything next:** Production Terraform work is mostly safe state operations: splitting boundaries, adopting existing resources, and recovering from drift or confusing errors without destroying data.
- **Ground your AI in:** [[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State|03 — State isolation, workspaces, and cross-state]], [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|04 — State surgery, refactoring, import, and drift]], [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting|05 — Debugging, logging, and troubleshooting]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 2 — Entra azurerm remote backend, import, and moved]].
- **20-minute "Attempt First" cold drill:** Adopt a portal-created resource group with an `import` block until `plan` is empty. Rename its address using a `moved` block and prove `0 to add, 0 to change, 0 to destroy`. Add an out-of-band tag, inspect it with `terraform plan -refresh-only`, and diagnose one provider failure with `TF_LOG=DEBUG` and `terraform show -json`.
- **Feynman Teach-Back target ("Why?" test):** "Why does a `moved` block prevent a destroy, and why should you inspect a difference with `-refresh-only` before letting `apply` overwrite reality?"
- **Solo Test pass criterion (close AI & notes):** Show an empty plan after `moved` and after `import`, reconcile a drift drill, and explain the difference between a provider error and an Azure API error without opening notes.

### Sub-skill 06 — Composable modules, provider aliases, and stack boundaries (CUPID)

- **Why it unlocks everything next:** Modules and state boundaries determine blast radius, reviewability, and team ownership across every workload you build later.
- **Ground your AI in:** [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning|01 — Module design, composition, and versioning]], [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region|02 — Multi-provider, multi-subscription, and multi-region]], [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces|03 — IaC stack architecture and design forces]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 3 — Reusable modules and multi-subscription aliases]].
- **20-minute "Attempt First" cold drill:** Extract a `./modules/network` child module with `configuration_aliases = [azurerm.hub]` and no provider block of its own. From the root, define a default provider and an aliased `azurerm.hub` provider, pass `providers = { azurerm = azurerm, azurerm.hub = azurerm.hub }`, and expose one output. Sketch a table that names the stack boundary, owner, and consumer for each root.
- **Feynman Teach-Back target ("Why?" test):** "Why should a reusable module never declare its own provider block, and how do you decide where one module ends and a separate state stack begins?"
- **Solo Test pass criterion (close AI & notes):** State in one sentence each what a root owns, who consumes its outputs, and what breaks if it changes, and show a module invoked across two provider aliases.

### Sub-skill 07 — Private-by-default Azure networking and immutable compute (Packer, VMSS)

- **Why it unlocks everything next:** Azure security and reliability depend on private networking defaults and replacement-based compute rather than post-boot configuration.
- **Ground your AI in:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns|01 — Azure networking and security patterns]], [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners|02 — Azure VMs, VMSS, Packer, and provisioners]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 4 — Private networking and immutable VMs with Packer]].
- **20-minute "Attempt First" cold drill:** Write a VNet, an endpoint subnet, a Storage Account with `public_network_access_enabled = false`, a Private Endpoint, a `privatelink.blob.core.windows.net` Private DNS Zone, a virtual network link, and a Private DNS zone group. Separately outline a Packer `azure-arm` build ending with the `waagent -force -deprovision+user` step, and mark which resources bill hourly.
- **Feynman Teach-Back target ("Why?" test):** "Why is a Packer-baked image safer than running `apt-get` at boot through `remote-exec`, and why does disabling public access still need private DNS to keep the service usable?"
- **Solo Test pass criterion (close AI & notes):** Draw the client-to-Private-Endpoint-to-DNS path from memory, state the default-deny rule you applied, explain one case where you deliberately avoid baking an image, and clean up every billable resource.

### Sub-skill 08 — AKS, serverless/App Service, and zero-downtime replacement

- **Why it unlocks everything next:** Kubernetes and serverless workloads are where Terraform boundaries, identity federation, and replacement semantics show up together in real platform designs.
- **Ground your AI in:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|03 — Azure Kubernetes Service (AKS) with Terraform]], [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime|04 — Azure serverless, App Service, and zero downtime]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 5 — AKS with Workload Identity and serverless Functions]].
- **20-minute "Attempt First" cold drill:** Sketch and write the identity path for AKS Workload Identity: `oidc_issuer_enabled = true`, `workload_identity_enabled = true`, a user-assigned identity, and an `azurerm_federated_identity_credential` with audience `api://AzureADTokenExchange` and subject `system:serviceaccount:apps:app-sa`. Then write a Linux Function App on a Standard `S1` plan (deployment slots require Standard or higher) with a `staging` slot and explain when `create_before_destroy` breaks a cycle.
- **Feynman Teach-Back target ("Why?" test):** "Why must AKS cluster provisioning live in a separate root and state from Kubernetes workload manifests, and why does a staging slot swap avoid downtime when replacing an app resource may not?"
- **Solo Test pass criterion (close AI & notes):** Draw the AKS trust boundaries, label what Terraform owns versus what the platform owns, and explain from memory why `create_before_destroy` can create a dependency cycle with resource names.

### Sub-skill 09 — Secrets, native testing, policy as code, FinOps, and OIDC CI/CD

- **Why it unlocks everything next:** These controls turn personal HCL into reviewable production changes that a team can merge safely without storing keys or accidentally shipping public buckets.
- **Ground your AI in:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform|01 — Secrets, Key Vault, and ephemeral Terraform]], [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest|02 — Static analysis, native tests, and Terratest]], [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|03 — Policy as code, compliance, and FinOps]], [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|04 — CI/CD, GitOps, and team workflows]], [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms|05 — HCP Terraform and TACOS platforms]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 6 — Key Vault RBAC, terraform test, OPA policy, and OIDC CI/CD]].
- **20-minute "Attempt First" cold drill:** Write a Key Vault with `rbac_authorization_enabled = true`, a least-privilege role assignment, and a `time_sleep`, plus one `terraform test` file using `mock_provider` to assert an invariant. Write a Rego deny rule for one public-network or missing-tag condition, then outline a GitHub Actions workflow with `id-token: write` that applies a saved plan strictly from `main`.
- **Feynman Teach-Back target ("Why?" test):** "Why does a secret fetched at apply time still end up in state even when you use Key Vault, and why is OIDC short-lived federation safer than a stored service principal secret?"
- **Solo Test pass criterion (close AI & notes):** Walk a reviewer through one pull request end to end: plan summary, policy output, cost note, and saved-plan apply, while explaining why the saved plan must match the approved commit.

### Sub-skill 10 — Enterprise landing zones, custom providers, and OpenTofu portability

- **Why it unlocks everything next:** Enterprise design compresses everything above into scalable layers, and provider compatibility knowledge lets you choose tools based on evidence rather than hype.
- **Ground your AI in:** [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering|01 — Enterprise Azure landing zones and layering]], [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu|02 — Custom providers, alternative interfaces, and OpenTofu]], [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]], [[DevOps/Terraform/08_Practice_And_Reference/04_Glossary|04 — Glossary]], and [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 7 — Full three-layer production capstone and Brikman's 13-row checklist]].
- **20-minute "Attempt First" cold drill:** Sketch a three-layer landing zone with separate state keys for bootstrap, management/security, and workload, label each layer's owner and blast radius, and score one layout against CUPID. Compare `backend "azurerm"` with HCP Terraform and Terragrunt in a three-column decision table, then run `tofu init` and `tofu plan` on one lab root to test compatibility.
- **Feynman Teach-Back target ("Why?" test):** "Why should an enterprise estate never be one giant root module, and what does OpenTofu share with Terraform versus where do compatible tools diverge?"
- **Solo Test pass criterion (close AI & notes):** Defend the layer and state boundaries of your capstone, score at least 80% on the closed-book practice exam, and rebuild the capstone stack from Git alone using [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet|the CLI and HCL cheat sheet]] only for syntax lookup.

## 4. Source-grounded AI tutor prompt pack

Copy one prompt per session, paste the relevant vault note or official `azurerm ~> 4.0` and Terraform `1.10`–`1.12+` excerpt under `SOURCE`, and keep the AI in tutor mode throughout. Replace the placeholders before you send the prompt.

### Prompt 1 — Socratic tutor

```text
You are my Terraform tutor for Azure using azurerm ~> 4.0 and Terraform 1.10–1.12+.
Teach ONLY from the SOURCE I paste below. If a question needs a fact outside the SOURCE, say "not in the provided source" and stop.
Rules:
1. Ask me exactly ONE question at a time and WAIT for my answer before continuing.
2. Start with a diagnostic question about my current mental model, not a summary.
3. When I am wrong, give the smallest possible hint first. Give the full explanation only after I attempt twice.
4. Cite the SOURCE heading or line for every rule you state.
5. Never write the finished HCL for me unless I explicitly ask for a tiny 3-line syntax example after two failed attempts.
6. End each turn with one "why?" follow-up about state, DAG, lifecycle, modules, or RBAC.
Topic: [SUB-SKILL]
My current attempt: [PASTE MY HCL OR REASONING]
SOURCE:
[PASTE VAULT NOTE OR DOC EXCERPT]
```

### Prompt 2 — Attempt critique

```text
You are a strict Terraform code reviewer using ONLY the SOURCE below (azurerm ~> 4.0, Terraform 1.10–1.12+). If a fact is outside the SOURCE, say "not in the provided source".
Do NOT rewrite my HCL and do NOT paste a corrected file.
1. Restate in one sentence what my configuration actually asks Terraform to do.
2. Identify the SINGLE highest-impact mistake or risk, with the SOURCE citation that proves it.
3. Ask me one question that leads me to fix that mistake myself.
4. If I handle it correctly on the next reply, name the next highest-impact issue the same way.
Topic: [SUB-SKILL]
My HCL:
[PASTE HCL]
My current terraform plan summary: [PASTE PLAN SUMMARY]
SOURCE:
[PASTE VAULT NOTE OR DOC EXCERPT]
```

### Prompt 3 — Adaptive quizzer

```text
Quiz me on [SUB-SKILL] for Terraform on Azure (azurerm ~> 4.0, Terraform 1.10–1.12+), grounded ONLY in the SOURCE below.
Mix question types: conceptual, HCL bug-spotting, and "predict this terraform plan summary" scenarios.
Rules:
1. Ask ONE question at a time and HIDE the answer until I reply.
2. After I answer, give a verdict, cite the SOURCE, and record whether I missed it.
3. Escalate difficulty after two correct answers in a row.
4. Keep a running list of my misses and resurface each missed concept in a later question before the session ends.
5. Do not answer for me or reveal the answer list early.
Topic: [SUB-SKILL]
SOURCE:
[PASTE VAULT NOTE OR DOC EXCERPT]
```

### Prompt 4 — Spaced-repetition flashcard

```text
Turn today's Terraform study session into 10 high-signal flashcards grounded ONLY in the SOURCE below.
Rules:
1. Order them hardest first.
2. Each card has a short front question and a precise back answer with a SOURCE citation.
3. Tag every card for these review intervals: Day 1, Day 3, Day 7, Day 16.
4. Include at least two cards on failure modes or gotchas (for example state locks, moved blocks, RBAC propagation, or azurerm 4.x renames).
5. Output a plain markdown table: Front | Back | Source | Review intervals.
Topic: [SUB-SKILL]
Today's session notes and mistakes: [PASTE]
SOURCE:
[PASTE VAULT NOTE OR DOC EXCERPT]
```

### Prompt 5 — Curious 12-year-old teach-back

```text
You are a curious 12-year-old who knows nothing about Terraform but loves asking "why?".
I will explain [SUB-SKILL] to you in my own words. Use ONLY the SOURCE below; if a question needs a fact outside it, say "not in the provided source".
Rules:
1. After each explanation, ask ONE short "why?" question that targets hand-waving.
2. Interrupt immediately whenever I hand-wave state, leases, DAGs, modules, RBAC, or azurerm 4.x provider changes.
3. Do not supply the correct explanation; make me repair my own words.
4. If I stop hand-waving for three consecutive questions, say "you passed the why test" and list one thing I should still verify solo.
5. If I say "source check", confirm whether my statement matches the SOURCE and cite the heading.
My explanation: [PASTE]
SOURCE:
[PASTE VAULT NOTE OR DOC EXCERPT]
```

> **"Every gap the AI finds is a gap you just closed."**

### Prompt 6 — High-stakes deliberate practice role-play

```text
Act as a demanding Terraform practitioner for a 10-minute high-stakes role-play.
Use ONLY the SOURCE below for technical facts; if a question needs a fact outside it, say "not in the provided source".
Stay fully in character for 10 minutes, then STOP, step out of character, and score me 1–10 on:
- State & Blast-Radius Safety
- Idiomatic azurerm ~> 4.0 Accuracy
- Clarity Under Pushback
Base every technical objection on the SOURCE below and cite its heading. End with exactly ONE concrete fix to apply in the next round.
Persona: [CHOOSE FROM THE PERSONA TABLE]
Scenario: [DESCRIBE MY DESIGN, PLAN, OR HCL]
SOURCE:
[PASTE VAULT NOTE OR DOC EXCERPT]
```

### Terraform practice personas

| Persona | What they push on | Example opening challenge |
|---|---|---|
| Strict Principal Platform Engineer PR Reviewer | Reviewable diffs, `for_each` identity safety, module contracts, no unexplained destroys | "Walk me through this plan: why does adding one subnet show changes to three other resources?" |
| Production Drift Incident Commander | Drift detection, Blob lease locks, recovery order, blast radius during an outage | "Someone tagged the resource group in the portal during an apply. Calmly explain your next command." |
| Skeptical Cloud Security & FinOps Architect | Entra ID over keys, Key Vault RBAC, private endpoints, least privilege, idle hourly costs | "Why should I approve this Storage Account backend when you could use an access key?" |
| Tough Staff-Level Hiring Manager | Deep mechanisms, trade-offs, and exact failure modes without AI assistance | "Explain what state locks protect and what they cannot protect, using an example." |
| Platform Team Lead evaluating HCP/Terragrunt vs. `backend "azurerm"` | Team workflows, audit needs, state layering, tooling cost and lock-in | "Argue for or against HCP Terraform for a 20-person platform team on Azure." |

Each round runs 10 minutes in character, then stops for a 1–10 score on **State & Blast-Radius Safety**, **Idiomatic `azurerm ~> 4.0` Accuracy**, and **Clarity Under Pushback**, plus one specific fix to apply in the next round.

> **"Practice the part you're worst at, not the part you enjoy."**

## 5. Five ways to fool yourself in Terraform

The research catalogs five specific traps that make learning feel fast while leaving real skill untouched. Each one maps directly to a common Terraform failure mode.

| Trap | How it shows up in Terraform | Fix |
|---|---|---|
| Copy-paste | Pasting AI-generated HCL and running `apply` without predicting the `plan` diff or explaining the resources | Attempt the HCL from a blank file first, write your predicted plan summary, and let AI critique your attempt instead of producing code |
| Fluency illusion | Nodding along to an explanation of `for_each` or `moved` blocks without ever writing one from a blank file | Produce the HCL or the empty-plan proof solo with AI and notes closed before ticking a sub-skill |
| Endless reading | Reading all 33 notes or generating summaries of summaries instead of answering quizzes and running labs | Cap reading at 15 minutes per session, then move to retrieval quizzes, drills, and applying or planning in the sandbox |
| No schedule | One 5-hour weekend cram, then two weeks off while the forgetting curve wipes state surgery syntax and CLI flags | Use the 25-minute micro-sprint on busy days and track D+1, D+3, D+7, and D+16 reviews in the dashboard below |
| Blind trust | Accepting AI's outdated `azurerm` 3.x attributes such as `enable_rbac_authorization` instead of `rbac_authorization_enabled`, or SAS-key backends instead of Entra ID | Ground every prompt in the vault note or official `azurerm ~> 4.0` docs and verify every AI claim against the provider registry |

> [!warning] Production / exam trap
> **"The only real test is doing it without the AI."** Closing your notes but leaving an AI chat tab open is not a solo test. Close every AI tab and every vault note, then write one block, predict one plan, or explain one mechanism completely alone; if you need a hint, that sub-skill stays open for another review cycle.

## 6. Master progress dashboard

> [!info] Keep this tracker public-safe
> This page lives under `Learning/` and publishes publicly, so keep every entry vendor-neutral and free of private/work details: no real subscription IDs, tenant IDs, resource names from private environments, internal ticket numbers, or personal data. Use generic sandbox labels such as `rg-lab2-dev-euwe`.

### Sub-skill mastery checklist

Tick a box only after the sub-skill's solo test passes completely without AI or notes.

- [ ] **01 — Core IaC mental model, state triplet, and Entra auth**
- [ ] **02 — Canonical HCL2, types, variables, and data sources**
- [ ] **03 — Identity-safe iteration and utility providers**
- [ ] **04 — DAG ordering, lifecycle, check blocks, and remote `azurerm` backend**
- [ ] **05 — State isolation, cross-state contracts, state surgery, and debugging**
- [ ] **06 — Composable modules, provider aliases, and stack boundaries (CUPID)**
- [ ] **07 — Private-by-default Azure networking and immutable compute**
- [ ] **08 — AKS, serverless/App Service, and zero-downtime replacement**
- [ ] **09 — Secrets, native testing, policy as code, FinOps, and OIDC CI/CD**
- [ ] **10 — Enterprise landing zones, custom providers, and OpenTofu portability**

### 6.1 Sub-skill mastery and spaced-repetition matrix

| # | Sub-skill | Attempt date | Solo test date | D+1 | D+3 | D+7 | D+16 | Confidence (1–5) |
|---|---|---|---|---|---|---|---|---|
| 01 | Core IaC mental model, state triplet, and Entra auth | — | — | — | — | — | — | — |
| 02 | Canonical HCL2, types, variables, and data sources | — | — | — | — | — | — | — |
| 03 | Identity-safe iteration and utility providers | — | — | — | — | — | — | — |
| 04 | DAG ordering, lifecycle, check blocks, and remote `azurerm` backend | — | — | — | — | — | — | — |
| 05 | State isolation, cross-state contracts, state surgery, and debugging | — | — | — | — | — | — | — |
| 06 | Composable modules, provider aliases, and stack boundaries (CUPID) | — | — | — | — | — | — | — |
| 07 | Private-by-default Azure networking and immutable compute | — | — | — | — | — | — | — |
| 08 | AKS, serverless/App Service, and zero-downtime replacement | — | — | — | — | — | — | — |
| 09 | Secrets, native testing, policy as code, FinOps, and OIDC CI/CD | — | — | — | — | — | — | — |
| 10 | Enterprise landing zones, custom providers, and OpenTofu portability | — | — | — | — | — | — | — |

Your confidence rating is a self-report; a passed Solo Test with AI and notes closed is the score that counts.

### 6.2 Deliberate practice scorecard log

| Date | Persona | Weakest sub-skill targeted | Score 1 (Safety, 1–10) | Score 2 (Accuracy, 1–10) | Score 3 (Clarity, 1–10) | Total | Single fix for next round | Fix applied next round? |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — |
| — | — | — | — | — | — | — | — | — |
| — | — | — | — | — | — | — | — | — |

### 6.3 Gaps discovered and closed (teach-back and quiz log)

| Date | Sub-skill | Gap uncovered ("why?" broke down) | Source note that fixed it | Date closed | Solo re-test passed? |
|---|---|---|---|---|---|
| — | — | — | — | — | — |
| — | — | — | — | — | — |
| — | — | — | — | — | — |

### 6.4 Session consistency routine log

| Session # | Date | Sub-skill | Mode (60–90m / 25m) | Minutes | Loop step reached | On scheduled time? | Sandbox cleaned up? |
|---|---|---|---|---|---|---|---|
| 1 | — | — | — | — | — | — | — |
| 2 | — | — | — | — | — | — | — |
| 3 | — | — | — | — | — | — | — |
| 4 | — | — | — | — | — | — | — |
| 5 | — | — | — | — | — | — | — |
| 6 | — | — | — | — | — | — | — |
| 7 | — | — | — | — | — | — | — |
| 8 | — | — | — | — | — | — | — |
| 9 | — | — | — | — | — | — | — |
| 10 | — | — | — | — | — | — | — |

## Key takeaways

- The evidence is consistent: attempt first, make AI ask instead of answer, quiz yourself, space reviews at 1/3/7/16 days, and finish with a solo test.
- Ground every AI prompt in one vault note or official `azurerm ~> 4.0` / Terraform `1.10`–`1.12+` excerpt so it cannot feed you outdated 3.x attributes or key-based backends.
- Work the 10 sub-skills in order because state safety, module boundaries, and CI/CD each depend on the language and engine mental models beneath them.
- Run the 60–90 minute standard session on deep days and the 25-minute micro-sprint on busy days so structure, not free time, drives progress.
- Guard against copy-paste, fluency illusion, endless reading, missing schedules, and blind trust; each trap has one concrete Terraform fix.
- Track attempts, solo tests, spaced reviews, deliberate-practice scores, and gaps in the dashboard so your progress is evidence, not a feeling.

## Next step

Start Sub-skill 01 with [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age|01 — IaC principles and the Cloud Age]], then pair it with [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 0 — Sandbox setup and first apply]] and keep [[DevOps/Terraform/00_Study_Plan|the 10-week study plan]] beside you to schedule the week.