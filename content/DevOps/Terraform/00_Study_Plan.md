---
tags: [terraform, opentofu, azure, aws, gcp, iac, devops, study-plan, learning]
created: 2026-12-16
updated: 2026-12-24
source:
  - https://developer.hashicorp.com/terraform/docs
  - https://developer.hashicorp.com/certifications/infrastructure-automation
  - https://opentofu.org/docs/
  - https://registry.terraform.io/providers/hashicorp/azurerm/latest
  - https://learn.microsoft.com/en-us/azure/developer/terraform/
  - https://www.hashicorp.com/certification/terraform-associate
---

# 00 — Terraform study plan (48 daily skills)

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Labs: [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Hands-on Azure labs]] · Exam: [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|Practice exam]]

**In one sentence:** Go from never having run `terraform plan` to designing, testing, and shipping production-grade Azure infrastructure with Terraform or OpenTofu, finishing with a layered, policy-checked stack in Git that you can explain and defend in an interview.

**If you remember only one thing:** Pin the engine and providers, commit the lock file, and never store a long-lived Azure secret you could replace with a federated identity.

**Time budget:** 45–90 minutes per day for 48 days, or a 25-minute busy-day sprint when time is short. If Azure identities and networking are new to you, keep the daily order and repeat the lab rather than skipping a day.

## How to use this plan

Each day owns one small skill, and the order is deliberate: the cold drill comes before the chapter, the chapter before the lab, and the solo pass check closes the day with notes and AI closed.

1. **Run the cold drill first (5–10 min):** write the HCL or predict the plan summary before opening the chapter, using `azurerm ~> 4.0`, Terraform `1.10`–`1.14+`, and OpenTofu `1.7`–`1.11+` semantics.
2. **Read the chapter and answer its collapsed `Think first` checkpoints (20–30 min):** commit to an answer before opening the solution or the next note.
3. **Complete the note's lab or HCL in your sandbox (20–40 min):** run `terraform fmt`, `validate`, `plan -out`, and `apply` from the saved plan; read the plan summary before you approve.
4. **Take the chapter's hidden-solution `Chapter exam` closed-book (10 min):** mark each answer pass or fail, not "almost", and record misses in the weak-spot log.
5. **Clean up and schedule (5 min):** run `terraform destroy` (then `az group delete` if needed), tick today's skill, and schedule reviews for D+1, D+3, D+7, and D+16.

**Busy-day sprint (25 min):** review 10 flashcards and run one cold drill. Do not skip the cleanup check if anything is still deployed.

## Setup checklist

Complete every item below before your first `terraform apply`. Tick a box only after you verify it in a terminal or portal, not merely because you installed something.

- [ ] You have a dedicated sandbox Azure subscription, separate from production and personal subscriptions.
- [ ] You have a monthly cost budget with email alerts at a low threshold, and you know how to delete a resource group.
- [ ] You have installed Azure CLI and signed in, and `az account show` lists your sandbox subscription as active.
- [ ] You have installed `tenv`, and Terraform `1.10`–`1.14+` (or OpenTofu `1.7`–`1.11+`) is pinned and selectable with `tenv use`.
- [ ] You have installed VS Code with the HashiCorp Terraform extension, and HCL highlighting plus `terraform fmt` on save work.
- [ ] You have configured Git and created a private GitHub repository for your lab code.
- [ ] You use a password manager with MFA enabled on both your Azure and GitHub accounts.

> [!warning] Use a dedicated sandbox subscription
> Do not learn in a production subscription, because a single mistaken `terraform destroy` can delete real workloads. Create or request a sandbox subscription (or a tightly scoped sandbox resource group if you cannot create subscriptions), set the budget alert first, and delete each lab resource group when you finish.

## Daily skill ladder

Work the phases in order. Each row links the chapter and lab that carry the day's skill, and every solo pass check is binary: pass means you can do it without notes.

### Phase 1 — Foundations (Days 1–3)

*Table 1: Phase 1 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 1 | IaC principles and the Cloud Age | [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age\|01 — IaC principles and the Cloud Age]] | Name one Azure snowflake VM, one drift signal, and one immutable replacement in 3 lines. | PASS if you define snowflake, drift, idempotency, and immutable infrastructure with an Azure example for each. |
| 2 | Terraform workflow and architecture | [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture\|02 — Terraform workflow and architecture]] · [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 0 — Sandbox setup and first apply]] | Write the 4-command core loop from memory and predict the plan summary for one new `azurerm_resource_group`. | PASS if Lab 0 reaches `1 to add, 0 to change, 0 to destroy`, a saved plan applies, and destroy leaves `No changes` and no resource group. |
| 3 | Setup, providers, and Azure auth | [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth\|03 — Setup, providers, and Azure auth]] | Pin `hashicorp/azurerm` to `~> 4.0`, add `features {}`, and choose an auth rung that uses no stored client secret. | PASS if `init` locks `azurerm ~> 4.0`, `validate` passes with `features {}`, and you can compare Entra ID, managed identity, and OIDC in one line each. |

### Phase 2 — HCL Language (Days 4–9)

*Table 2: Phase 2 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 4 | HCL blocks, resources, and data sources | [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources\|01 — HCL blocks, resources, and data sources]] | Write one `resource "azurerm_resource_group" "this"` and one `data "azurerm_client_config" "current"` with one argument per line. | PASS if `terraform fmt -check` is clean, the resource group is referenced by `id` or `name`, and you can say when a `data` block beats a `resource`. |
| 5 | Variables, types, locals, and outputs | [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs\|02 — Variables, types, locals, and outputs]] | Add a typed `variable "environment"` with a `validation` block for `dev` and `test`, one `locals` map, and a `sensitive = true` output. | PASS if `environment = "prod"` fails validation, resource names come from `local.*`, and the sensitive output is redacted in the CLI plan. |
| 6 | Expressions, templates, and functions | [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions\|03 — Expressions, templates, and functions]] | Write a `for` expression mapping subnet keys through `cidrsubnet("10.20.0.0/16", 8, 1)`, plus one ternary and one string template. | PASS if the plan shows the expected subnet CIDRs, the ternary picks the right value, and you can list 5 core functions from memory. |
| 7 | Iteration: for_each, count, and dynamic blocks | [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks\|04 — Iteration: for_each, count, and dynamic blocks]] | Switch a 2-item `count` list of `azurerm_subnet` blocks to keyed `for_each = var.subnets`, add a third key, and predict the diff first. | PASS if `terraform state list` shows `azurerm_subnet.tier["app"]`-style addresses and adding a key changes zero existing subnets. |
| 8 | Utility providers and state-only resources | [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources\|05 — Utility providers and state-only resources]] | Use `random_string` with `numeric = true` for a Storage Account suffix, then write a `time_sleep` and a `terraform_data` trigger. | PASS if the storage name is valid, the dependency edge appears in `terraform graph`, and you can name what each provider stores in state. |
| 9 | HCL synthesis, Lab 1, and cheat sheet | [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 1 — HCL, variables, random_string, and iteration]] · [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet\|02 — CLI and HCL cheat sheet]] | Build the Lab 1 VNet, `cidrsubnet` subnets, keyed NSG rules, and a `numeric = true` Storage Account without opening the solution; verify flags in the cheat sheet. | PASS if `terraform state list` shows keyed subnet and NSG-rule addresses, the `mgmt` key adds one subnet only, and every command you used is in the cheat sheet. |

### Phase 3 — Engine and State (Days 10–15)

*Table 3: Phase 3 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 10 | DAG, dependencies, lifecycle, and checks | [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks\|01 — DAG, dependencies, lifecycle, and checks]] | Predict the order of a resource group, VNet, and subnet; add one `depends_on`, one `lifecycle` rule, and a `check` block. | PASS if `terraform graph` shows the edges, the `check` block warns rather than fails on a bad SKU, and you can justify one `create_before_destroy` use. |
| 11 | State internals and the Azure remote backend | [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend\|02 — State internals and the Azure remote backend]] | Write a partial `backend "azurerm" {}` plus a `.tfbackend` file containing `use_azuread_auth = true`, and predict what state JSON records. | PASS if `init -backend-config` moves state to Blob, a second terminal hits the lease lock during a paused apply, and you name the three backend bars. |
| 12 | State isolation, workspaces, and cross-state | [[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State\|03 — State isolation, workspaces, and cross-state]] | Sketch one folder per environment and component with separate state keys, then add one `data "terraform_remote_state"` consumer. | PASS if each environment uses its own state key, the consumer reads only declared outputs, and you can explain why workspaces are weaker than separate roots. |
| 13 | State surgery, refactoring, import, and drift | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State surgery, refactoring, import, and drift]] | Create a resource group in the CLI, adopt it with an `import {}` block, then rename its address with a `moved {}` block; predict each plan first. | PASS if both transitions end in `No changes`, `terraform state list` shows the new address, and you can separate `moved` from `removed` and `state mv`. |
| 14 | Debugging, logging, and troubleshooting | [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting\|05 — Debugging, logging, and troubleshooting]] | Force a bad `azurerm` argument, then inspect it with `TF_LOG=DEBUG` and `terraform show -json` before editing code. | PASS if you isolate the failing address in plan JSON, quote the root error in the log, and explain why `-refresh-only` separates drift from config bugs. |
| 15 | State consolidation and Lab 2 | [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 2 — Entra azurerm remote backend, import, and moved]] · [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State surgery, refactoring, import, and drift]] | Run Lab 2 end to end: `backend "azurerm"` with `use_azuread_auth = true`, Entra Blob RBAC, `import {}`, `moved {}`, and a portal tag change to reconcile. | PASS if the follow-up plan is `No changes`, the lock blocks a concurrent plan, and code wins the drift without destroying the resource group. |

### Phase 4 — Modules and Architecture (Days 16–18)

*Table 4: Phase 4 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 16 | Module design, composition, and versioning | [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning\|01 — Module design, composition, and versioning]] | Extract a `./modules/network` child module with typed inputs, outputs, and a `required_providers` block; pin its source to a Git tag. | PASS if `terraform init` pulls the pinned tag, one root calls the module twice, and the child has no `provider` block of its own. |
| 17 | Multi-provider, multi-subscription, and multi-region | [[DevOps/Terraform/04_Modules_And_Architecture/02_Multi_Provider_Multi_Subscription_And_Multi_Region\|02 — Multi-provider, multi-subscription, and multi-region]] · [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 3 — Reusable modules and multi-subscription aliases]] | Add an aliased `azurerm.hub` provider, `configuration_aliases = [azurerm.hub]` in the child, and `providers = { azurerm.hub = azurerm.hub }` in the root. | PASS if the plan targets two provider configurations, the child embeds no credentials, and Lab 3's `spoke_vnet_id` output survives destroy and re-apply. |
| 18 | IaC stack architecture and design forces | [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces\|03 — IaC stack architecture and design forces]] | Mark one stack layout with each state boundary, its owner, and its consumer; decide where a new component belongs. | PASS if you justify every split with cohesion and coupling plus CUPID, and you can name one split signal and one merge signal. |

### Phase 5 — Azure Workloads (Days 19–23)

*Table 5: Phase 5 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 19 | Azure networking and security patterns | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns\|01 — Azure networking and security patterns]] | Design a VNet with private subnets, separate NSG rules, a Private Endpoint, and a matching Private DNS zone; set `public_network_access_enabled = false` where supported. | PASS if storage reports public access disabled, private DNS resolves from the VNet, and every NSG rule is its own resource rather than an inline block. |
| 20 | Azure VMs, VMSS, Packer, and provisioners | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners\|02 — Azure VMs, VMSS, Packer, and provisioners]] · [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 4 — Private networking and immutable VMs with Packer]] | Write a Packer `azure-arm` build ending in `waagent -force -deprovision+user`, then plan a zonal VM from the image lookup without `remote-exec`. | PASS if Lab 4's Storage Account is private behind a Private Endpoint and DNS link, the baked image boots with no runtime provisioning, and no provisioner runs at apply time. |
| 21 | Azure Kubernetes Service (AKS) with Terraform | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|03 — Azure Kubernetes Service (AKS) with Terraform]] | Declare an AKS cluster with `oidc_issuer_enabled = true`, `workload_identity_enabled = true`, a separate `node_resource_group`, and one federated identity credential. | PASS if `az aks show` returns an HTTPS issuer URL, the kubelet `AcrPull` assignment exists, and workload Kubernetes objects stay in a separate root. |
| 22 | Azure serverless, App Service, and zero downtime | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/04_Azure_Serverless_App_Service_And_Zero_Downtime\|04 — Azure serverless, App Service, and zero downtime]] | Plan a Linux Function App and a `staging` slot on a Standard `S1` plan (slots require Standard `S1` or higher, never `B1`); add one `create_before_destroy` rule and predict the diff. | PASS if `az functionapp deployment slot list` shows `staging`, a routine update plans `0 to destroy`, and you can explain why slots require Standard `S1` or higher, never `B1`. |
| 23 | Azure workloads consolidation and Lab 5 | [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 5 — AKS with Workload Identity and serverless Functions]] · [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform\|03 — Azure Kubernetes Service (AKS) with Terraform]] | Build Lab 5's two roots before opening the solution: ACR plus AKS workload identity, and a Function App with a `staging` slot on Standard `S1` or higher. | PASS if both roots destroy cleanly, the OIDC issuer and `AcrPull` grant verify, and Kubernetes manifests remain in the separate `k8s-glue` root. |

### Phase 6 — Security, Testing and CI/CD (Days 24–28)

*Table 6: Phase 6 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 24 | Secrets, Key Vault, and ephemeral Terraform | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform\|01 — Secrets, Key Vault, and ephemeral Terraform]] | Create an `azurerm_key_vault` with `rbac_authorization_enabled = true`, grant `Key Vault Secrets User` to a user-assigned identity, and add a `time_sleep` before a secret read. | PASS if no secret appears in Git or plaintext outputs, the plan shows `rbac_authorization_enabled = true`, and you can explain why state and plan files remain sensitive. |
| 25 | Static analysis, native tests, and Terratest | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest\|02 — Static analysis, native tests, and Terratest]] | Run `terraform fmt -check`, `validate`, and `tflint`, then write a `terraform test` with `mock_provider "azurerm" {}` asserting a Key Vault flag. | PASS if `terraform test` passes with zero Azure API calls, the mock file exists, and you can choose static, native, or Terratest for a given bug. |
| 26 | Policy as code, compliance, and FinOps | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps\|03 — Policy as code, compliance, and FinOps]] | Write a Rego rule denying a Key Vault unless `rbac_authorization_enabled == true`, then run `conftest test` over `terraform show -json`. | PASS if the policy fails the bad plan JSON and passes the fixed one, and you can attach a cost estimate to the plan loop. |
| 27 | CI/CD, GitOps, and team workflows | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows\|04 — CI/CD, GitOps, and team workflows]] · [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 6 — Key Vault RBAC, terraform test, OPA policy, and OIDC CI/CD]] | Wire a GitHub Actions workflow with `id-token: write`, OIDC Azure login, a PR plan comment, and saved-plan apply on `main`; run Lab 6's tests and Conftest policy. | PASS if the PR plan is reviewed before merge, only `main` applies the saved plan, and Lab 6's `terraform test` and OPA policy block a bad Key Vault. |
| 28 | HCP Terraform and TACOS platforms | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms\|05 — HCP Terraform and TACOS platforms]] | Compare `backend "azurerm"` with HCP Terraform and Terragrunt on locking, policy, cost, and OIDC; write a 3-line justified choice. | PASS if you can explain remote versus local runs, workspace RBAC, and when a TACOS platform beats an Azure Blob backend. |

### Phase 7 — Enterprise Scale, OpenTofu and Capstone (Days 29–30)

*Table 7: Phase 7 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 29 | Enterprise Azure landing zones and layering | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering\|01 — Enterprise Azure landing zones and layering]] · [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs\|Lab 7 — Full three-layer production capstone and Brikman's 13-row checklist]] | Sketch Layer 10, Layer 40, and Layer 50 with separate state keys, then build Lab 7's bootstrap, management, and workload layers and audit Brikman's 13 rows. | PASS if every layer plans `No changes`, each backend and remote-state block uses `use_azuread_auth = true`, and teardown runs 50 then 40 then 10. |
| 30 | Custom providers, alternative interfaces, and OpenTofu | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu\|02 — Custom providers, alternative interfaces, and OpenTofu]] · [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam and objective map]] · [[DevOps/Terraform/08_Practice_And_Reference/04_Glossary\|04 — Glossary]] | Explain the provider gRPC protocol and `.tofu` shadowing, run `tofu init && tofu plan` on one lab root, then take the practice exam closed-book. | PASS if the `tofu` plan matches Terraform, you score at least 80% on the practice exam, and you define state, DAG, backend, provider, module, and drift from the glossary unaided. |


### Phase 8 — Internals, Multi-Cloud Backends, Stacks and Terragrunt (Days 31–36)

*Table 7a: Phase 8 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 31 | IaC ecosystem comparison: Pulumi, Crossplane, Bicep, and Ansible | [[DevOps/Terraform/01_Foundations/04_IaC_Ecosystem_Comparison_Pulumi_Crossplane_Bicep_Ansible\|04 — IaC ecosystem comparison]] | List one scenario where Pulumi, Crossplane, Bicep, and Ansible each beats Terraform, and one where they lose. | PASS if you can contrast state model, language, and reconciliation loop for all four tools in one line each. |
| 32 | Ephemeral resources, write-only arguments, and modern HCL | [[DevOps/Terraform/02_HCL_Language/06_Ephemeral_Resources_Write_Only_Arguments_And_Modern_HCL\|06 — Ephemeral resources and modern HCL]] | Declare an `ephemeral` block for a short-lived token and a `*_wo` argument, then predict what appears in state. | PASS if the token never appears in state or saved plan, `*_wo_version` triggers an update, and you can explain `provider::` functions and `sensitive()`. |
| 33 | Engine internals: graph transformers and cty | [[DevOps/Terraform/03_Engine_And_State/06_Engine_Internals_Graph_Transformers_And_Cty_Type_System\|06 — Engine internals]] | Trace how a reference becomes an edge, then name which transformer reverses destroy ordering. | PASS if you explain `ReferenceTransformer`, `DestroyEdgeTransformer`, `CBDEdgeTransformer`, Kahn/Tarjan, and one cty conversion error. |
| 34 | Multi-cloud backends, performance, and state DR | [[DevOps/Terraform/03_Engine_And_State/07_Multi_Cloud_Backends_Performance_And_State_Disaster_Recovery\|07 — Multi-cloud backends and state DR]] | Sketch an S3 plus GCS plus Azure Blob backend matrix and predict which flag lowers plan latency. | PASS if you compare HTTP, Consul, pg, S3, GCS, and Azure backends and state an RPO/RTO recovery drill using `-minimal-refresh` and `-parallelism`. |
| 35 | Terragrunt, Atmos, and DRY multi-root orchestration | [[DevOps/Terraform/04_Modules_And_Architecture/04_Terragrunt_Atmos_And_DRY_Multi_Root_Orchestration\|04 — Terragrunt, Atmos, and DRY orchestration]] | Write a Terragrunt `include` and `dependency` block for two units without copying backend config. | PASS if `run-all` respects dependency order, each unit keeps its own state, and you can compare Terragrunt with an Atmos stack manifest. |
| 36 | Terraform Stacks: components, deployments, and deferred changes | [[DevOps/Terraform/04_Modules_And_Architecture/05_Terraform_Stacks_Components_Deployments_And_Deferred_Changes\|05 — Terraform Stacks]] | Split one root into `.tfcomponent.hcl` and `.tfdeploy.hcl` and predict how a deferred change resolves. | PASS if you explain components, deployments, linked stacks, and deferred changes, and distinguish Stacks files from classic `terraform` roots. |

### Phase 9 — AzAPI, Stateful DR, Advanced Testing and Air-Gapped Supply Chain (Days 37–40)

*Table 7b: Phase 9 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 37 | Azure AzAPI, verified modules, and hybrid provider patterns | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/05_Azure_AzAPI_Verified_Modules_And_Hybrid_Provider_Patterns\|05 — AzAPI, AVM, and hybrid patterns]] | Choose `azapi_resource` for one preview Azure feature and an AVM module for a standard landed VNet; explain why. | PASS if you can explain `Azure/azapi` 2.x payloads, AVM versioning, identity-based import, and when to mix `azapi` with `azurerm`. |
| 38 | Stateful databases, edge networking, and multi-region DR | [[DevOps/Terraform/05_Azure_Workloads_And_Compute/06_Stateful_Databases_Edge_Networking_And_Multi_Region_DR\|06 — Stateful databases, edge networking, and DR]] | Sketch Azure SQL failover group, Cosmos DB consistency, vWAN hub, and Private Link Service in one multi-region drawing. | PASS if you justify RPO/RTO choices for database replication and explain how edge networking and Private Link Service join regions. |
| 39 | Advanced Terraform testing: mocking, overrides, and continuous validation | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/06_Advanced_Terraform_Test_Mocking_Overrides_And_Continuous_Validation\|06 — Advanced Terraform testing]] | Write a `run` block with `override_resource`, `expect_failures`, and one continuous validation `check`. | PASS if a mocked test exercises a failure path with zero cloud calls and you can distinguish overrides from `mock_provider` and continuous validation. |
| 40 | Air-gapped supply-chain security, mirrors, and plugin caching | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/07_Air_Gapped_Supply_Chain_Security_Mirrors_And_Plugin_Caching\|07 — Air-gapped supply-chain security]] | Configure a `filesystem_mirror` and `TF_PLUGIN_CACHE_DIR`, then run `terraform providers mirror` offline. | PASS if `init` succeeds with registry access blocked, lockfile hashes match, and you can explain `h1:` and `zh:` hash differences. |

### Phase 10 — Multi-Cloud AWS/GCP, Custom Go Providers, OpenTofu Deep Dive and Professional Capstone (Days 41–45)

*Table 7c: Phase 10 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 41 | AWS architecture: IAM, VPC, EC2, EKS, Lambda, and S3 locking | [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/01_AWS_Terraform_Architecture_IAM_VPC_EC2_EKS_Lambda_And_S3_Locking\|01 — AWS Terraform architecture]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 12 — AWS S3 native locking]] | Write an S3 backend with `use_lockfile = true`, one IAM assume-role provider, and an IRSA/Pod Identity trust policy. | PASS if the bucket locks via `use_lockfile`, no static AWS keys exist, and you can explain IRSA vs. EKS Pod Identity vs. WIF. |
| 42 | GCP architecture: IAM, VPC, GCE, GKE, Cloud Run, and GCS state | [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/02_GCP_Terraform_Architecture_IAM_VPC_GCE_GKE_Cloud_Run_And_GCS_State\|02 — GCP Terraform architecture]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 12 — GCP GCS state and Workload Identity]] | Write a `backend "gcs"` block with bucket prefix and one GKE Workload Identity binding. | PASS if GCS versioning protects state, GKE Workload Identity maps service accounts, and you can compare GCS and S3 backend semantics. |
| 43 | Custom Go providers with Plugin Framework and Protocol v6; OpenTofu deep dive | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/03_Building_Custom_Providers_With_Plugin_Framework_And_Protocol_V6\|03 — Custom Go providers]] · [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/04_OpenTofu_Deep_Dive_State_Encryption_Provider_For_Each_And_Migration\|04 — OpenTofu deep dive]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 10 — OpenTofu state encryption]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 13 — custom Go provider]] | Scaffold a protocol v6 provider with a plan modifier, state upgrader, and muxed SDKv2 resource; then encrypt state with OpenTofu. | PASS if `terraform providers schema -json` shows your provider, `UpgradeState` migrates version 0 to 1, and OpenTofu state is encrypted at rest. |
| 44 | Advanced multi-cloud labs: ephemeral secrets, Terragrunt, and provider for_each | [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 8 — ephemeral secrets and write-only values]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 11 — Terragrunt DRY stack]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Lab 10 — OpenTofu provider for_each]] | Run Labs 8 and 11 without the solution: ephemeral DB credential injection plus a two-unit Terragrunt dependency graph, then review the provider `for_each` pattern from Lab 10. | PASS if secrets never enter state, `terragrunt run-all plan` orders units correctly, and all outputs stay minimal. |
| 45 | Incident runbook and professional capstone | [[DevOps/Terraform/08_Practice_And_Reference/06_Terraform_Troubleshooting_And_Incident_Runbook\|06 — Troubleshooting and incident runbook]] · [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam]] · [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs\|Labs 8–13]] | Walk `TF-TR-01` through `TF-TR-40` by symptom, recover from `errored.tfstate`, and take the 50-question Associate 004 plus Professional scenario exam closed-book. | PASS if you resolve 3 seeded incidents using the runbook, score at least 80% on the exam, and defend the 9-theme 52-note map and 200+ term glossary from memory. |

### Phase 11 — AI-Assisted Terraform, TFE FDO, Kubernetes, Helm, Vault and SaaS (Days 46–48)

*Table 7d: Phase 11 daily skills, drills, and solo pass checks.*

| Day | Daily skill | Note and lab | Try first (before reading) | Solo pass check |
|---|---|---|---|---|
| 46 | AI-assisted Terraform: MCP, security evaluation, and cross-variable validation | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/08_AI_Assisted_Terraform_MCP_Security_Eval_And_Automated_Repair\|08 — AI-assisted Terraform: MCP, security evaluation, and automated repair]] | Write a cross-variable `validation` guard pairing `environment` and SKU (then compare a `precondition`), and outline how the Terraform MCP Server grounds HCL generation before scanning it with Semgrep, KICS, or Snyk IaC. | PASS if the cross-variable rule blocks a mismatched environment/SKU pair, you can explain MCP schema grounding and bounded repair loops such as TerraFormer/TerraRepair, and you can name the security scanner that would catch a hardcoded secret before plan. |
| 47 | Terraform Enterprise FDO, HCP agents, no-code, and dynamic credentials | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/05_Terraform_Enterprise_FDO_Agents_No_Code_And_Dynamic_Credentials\|05 — Terraform Enterprise FDO, agents, no-code, and dynamic credentials]] | Sketch FDO components, an outbound-only `tfc-agent` pool inside a private network, and an OIDC dynamic credential exchange that avoids stored cloud keys. | PASS if you can distinguish FDO from hosted HCP Terraform, explain why agents need no inbound ports, describe how dynamic provider credentials are minted short-lived per run, and state where Run Tasks, Variable Sets, and no-code modules gate or reuse configuration. |
| 48 | Kubernetes, Helm, Vault, and SaaS providers as code | [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/03_Kubernetes_Helm_Vault_And_SaaS_Providers_As_Code\|03 — Kubernetes, Helm, Vault, and SaaS providers as code]] | Compare `helm_release` with `kubernetes_manifest` for one chart and one CRD, then configure a Vault policy and a GitHub or Cloudflare resource without embedding secrets in state. | PASS if you can explain when Helm owns chart lifecycle versus raw manifests, keep Vault dynamic secrets out of state via ephemeral resources, and describe least-privilege state and token scoping for SaaS providers such as GitHub, Cloudflare, and Datadog. |

## Topic AI tutor prompts

Copy one prompt per study session. Every prompt is grounded only in the current chapter plus Terraform `1.10`–`1.14+`, OpenTofu `1.7`–`1.11+`, `azurerm ~> 4.0`, and multi-cloud AWS/GCP provider documentation.

**1. Socratic Terraform tutor**

```text
Act as a Socratic Terraform tutor for [CHAPTER NAME]. Ground every answer in Terraform 1.10–1.14+, OpenTofu 1.7–1.11+, the azurerm ~> 4.0 provider, and AWS/GCP provider semantics where the chapter covers them. Ask one question at a time and give only the smallest hint that unblocks me. Never write complete HCL, never paste a finished configuration, and never reveal a solution until I answer. Stop when I can state the invariant in my own words.
```

**2. HCL and plan critique**

```text
Review this HCL and its terraform plan output for [CHAPTER NAME]. Use only azurerm ~> 4.0, Terraform 1.10–1.14+, OpenTofu 1.7–1.11+, and AWS/GCP provider semantics where relevant. Point to the single biggest correctness, security, or state-safety issue and explain why it matters in one paragraph. Do not rewrite the code; propose the smallest directional fix.
[PASTE HCL AND PLAN]
```

**3. Plan-prediction and bug-spotting quizzer**

```text
Quiz me on [CHAPTER NAME] with 5 plan-prediction questions. Each question gives a small azurerm ~> 4.0 HCL snippet and asks for the exact plan summary and resource addresses before I run Terraform. Then give 5 bug-spotting questions where one line violates Terraform 1.10–1.14+, OpenTofu 1.7–1.11+, or azurerm ~> 4.0 rules. Do not reveal answers until I reply.
```

**4. Spaced-review flashcard generator**

```text
Generate 10 spaced-review flashcards for [CHAPTER NAME], hardest first. Test only Terraform 1.10–1.14+, OpenTofu 1.7–1.11+, and azurerm ~> 4.0 facts that appear in real plans, state, modules, or Azure resources. Format each as "Q: ... / A: ..." with a one-line why-it-matters note, and keep every answer under 25 words.
```

**5. Teach-back test**

```text
Teach-back test for [CHAPTER NAME]. Play a curious beginner who has never used Terraform. Ask me "why?" after every explanation and challenge vague answers with one concrete Azure example. Do not correct me until I finish; then list the two gaps in my explanation and one precise fact from the Terraform 1.10–1.14+, OpenTofu 1.7–1.11+, or azurerm ~> 4.0 docs that closes each gap.
```

**6. Ten-minute tough role-play**

```text
Run a 10-minute tough role-play for [CHAPTER NAME]. Pick one role and announce it: Strict PR Reviewer, Production Drift Incident Responder, Azure Security & FinOps Architect, or Staff Platform Interviewer. Ask 5 hard questions grounded in Terraform 1.10–1.14+, OpenTofu 1.7–1.11+, and azurerm ~> 4.0. Score my answers from 1–10 on Safety, azurerm ~> 4.0 Accuracy, and Clarity, then give one concrete fix.
```

## Progress and spaced-review tracker

Keep entries vendor-neutral: record only skills, dates, and results — never subscription IDs, tenant IDs, employer, client, or internal project details.

**Phase checklist**

- [ ] Phase 1 — Foundations (Days 1–3)
- [ ] Phase 2 — HCL Language (Days 4–9)
- [ ] Phase 3 — Engine and State (Days 10–15)
- [ ] Phase 4 — Modules and Architecture (Days 16–18)
- [ ] Phase 5 — Azure Workloads (Days 19–23)
- [ ] Phase 6 — Security, Testing and CI/CD (Days 24–28)
- [ ] Phase 7 — Enterprise Scale, OpenTofu and Capstone (Days 29–30)
- [ ] Phase 8 — Internals, Multi-Cloud Backends, Stacks and Terragrunt (Days 31–36)
- [ ] Phase 9 — AzAPI, Stateful DR, Advanced Testing and Air-Gapped Supply Chain (Days 37–40)
- [ ] Phase 10 — Multi-Cloud AWS/GCP, Custom Go Providers, OpenTofu Deep Dive and Professional Capstone (Days 41–45)
- [ ] Phase 11 — AI-Assisted Terraform, TFE FDO, Kubernetes, Helm, Vault and SaaS (Days 46–48)

**Spaced-review table**

Record the date of each review; the Solo pass column in the ladder is the one that counts.

*Table 8: Per-skill completion and D+1, D+3, D+7, and D+16 review columns.*

| Day | Skill | Done | D+1 | D+3 | D+7 | D+16 | Notes |
|---|---|---|---|---|---|---|---|
| 1 | IaC principles and the Cloud Age | [ ] | | | | | |
| 2 | Terraform workflow and architecture | [ ] | | | | | |
| 3 | Setup, providers, and Azure auth | [ ] | | | | | |
| 4 | HCL blocks, resources, and data sources | [ ] | | | | | |
| 5 | Variables, types, locals, and outputs | [ ] | | | | | |
| 6 | Expressions, templates, and functions | [ ] | | | | | |
| 7 | Iteration: for_each, count, and dynamic blocks | [ ] | | | | | |
| 8 | Utility providers and state-only resources | [ ] | | | | | |
| 9 | HCL synthesis, Lab 1, and cheat sheet | [ ] | | | | | |
| 10 | DAG, dependencies, lifecycle, and checks | [ ] | | | | | |
| 11 | State internals and the Azure remote backend | [ ] | | | | | |
| 12 | State isolation, workspaces, and cross-state | [ ] | | | | | |
| 13 | State surgery, refactoring, import, and drift | [ ] | | | | | |
| 14 | Debugging, logging, and troubleshooting | [ ] | | | | | |
| 15 | State consolidation and Lab 2 | [ ] | | | | | |
| 16 | Module design, composition, and versioning | [ ] | | | | | |
| 17 | Multi-provider, multi-subscription, and multi-region | [ ] | | | | | |
| 18 | IaC stack architecture and design forces | [ ] | | | | | |
| 19 | Azure networking and security patterns | [ ] | | | | | |
| 20 | Azure VMs, VMSS, Packer, and provisioners | [ ] | | | | | |
| 21 | Azure Kubernetes Service (AKS) with Terraform | [ ] | | | | | |
| 22 | Azure serverless, App Service, and zero downtime | [ ] | | | | | |
| 23 | Azure workloads consolidation and Lab 5 | [ ] | | | | | |
| 24 | Secrets, Key Vault, and ephemeral Terraform | [ ] | | | | | |
| 25 | Static analysis, native tests, and Terratest | [ ] | | | | | |
| 26 | Policy as code, compliance, and FinOps | [ ] | | | | | |
| 27 | CI/CD, GitOps, and team workflows | [ ] | | | | | |
| 28 | HCP Terraform and TACOS platforms | [ ] | | | | | |
| 29 | Enterprise Azure landing zones and layering | [ ] | | | | | |
| 30 | Custom providers, alternative interfaces, and OpenTofu | [ ] | | | | | |
| 31 | IaC ecosystem comparison: Pulumi, Crossplane, Bicep, and Ansible | [ ] | | | | | |
| 32 | Ephemeral resources, write-only arguments, and modern HCL | [ ] | | | | | |
| 33 | Engine internals: graph transformers and cty | [ ] | | | | | |
| 34 | Multi-cloud backends, performance, and state DR | [ ] | | | | | |
| 35 | Terragrunt, Atmos, and DRY multi-root orchestration | [ ] | | | | | |
| 36 | Terraform Stacks: components, deployments, and deferred changes | [ ] | | | | | |
| 37 | Azure AzAPI, verified modules, and hybrid provider patterns | [ ] | | | | | |
| 38 | Stateful databases, edge networking, and multi-region DR | [ ] | | | | | |
| 39 | Advanced Terraform testing: mocking, overrides, and continuous validation | [ ] | | | | | |
| 40 | Air-gapped supply-chain security, mirrors, and plugin caching | [ ] | | | | | |
| 41 | AWS architecture: IAM, VPC, EC2, EKS, Lambda, and S3 locking | [ ] | | | | | |
| 42 | GCP architecture: IAM, VPC, GCE, GKE, Cloud Run, and GCS state | [ ] | | | | | |
| 43 | Custom Go providers with Plugin Framework and Protocol v6; OpenTofu deep dive | [ ] | | | | | |
| 44 | Advanced multi-cloud labs: ephemeral secrets, Terragrunt, and provider for_each | [ ] | | | | | |
| 45 | Incident runbook and professional capstone | [ ] | | | | | |
| 46 | AI-assisted Terraform: MCP, security evaluation, and cross-variable validation | [ ] | | | | | |
| 47 | Terraform Enterprise FDO, HCP agents, no-code, and dynamic credentials | [ ] | | | | | |
| 48 | Kubernetes, Helm, Vault, and SaaS providers as code | [ ] | | | | | |

**Weak spots and re-test log**

*Table 9: Log of failed solo checks and their re-test outcome.*

| Date | Day / skill | What broke or tripped me up | Fixed on solo re-test? |
|---|---|---|---|
| | | | |

## Official resources

*Table 10: Official references and the questions each answers.*

| Resource | Use |
|---|---|
| [Terraform documentation](https://developer.hashicorp.com/terraform/docs) | Language, CLI, state, backend, and testing reference |
| [OpenTofu documentation](https://opentofu.org/docs/) | OpenTofu 1.7–1.11 engine, state encryption, provider for_each, and migration notes |
| [HashiCorp azurerm provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest) | Resource arguments, deprecations, and 4.x schema changes |
| [Terraform on Microsoft Learn](https://learn.microsoft.com/en-us/azure/developer/terraform/) | AzureRM backend, authentication, and Azure best practices |
| [HashiCorp Terraform Certifications (Associate 004 & TAOP)](https://developer.hashicorp.com/certifications/infrastructure-automation) | Official exam objectives for the practice exam and professional track |
| [Azure documentation](https://learn.microsoft.com/en-us/azure/) | Service limits, regions, and networking concepts behind the patterns |
| [Terragrunt](https://terragrunt.gruntwork.io/docs/) | DRY multi-root orchestration, includes, and dependencies |
| [Atmos](https://atmos.tools/) | Configuration-as-data stack manifests for Terraform |

## Next step

Start Day 1 with [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age|01 — IaC principles and the Cloud Age]] and run [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|Lab 0 — Sandbox setup and first apply]].