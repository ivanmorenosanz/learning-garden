---
tags: [terraform, opentofu, azure, cli, hcl, cheat-sheet, reference, learning, theme-8]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide (Packt, 2024), Ch. 3–8, 10"
  - "Robert Hafner, Terraform in Depth (Manning, 2025), Ch. 2–6, 9–10"
  - "Mark Tinderholt, Mastering Terraform (Packt, 2024), Ch. 1–3, 10–12, 16–17"
  - "Robert Glenn, Terraform at Scale (O'Reilly, 2026), Ch. 2–4, 6, 11"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed. (O'Reilly, 2022), Ch. 3–8"
  - "A. B. Kahn (1962), Topological Sorting of Large Networks, Communications of the ACM 5(11), 558–562"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, Middleware 2013"
  - "C. Gray and D. Cheriton (1989), Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency, SOSP 1989"
  - "F. Beetz and S. Harrer (2021), GitOps: The Evolution of DevOps?, IEEE Software"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019"
  - "R. Opdebeeck et al. (2025), An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance, IEEE/ACM MSR"
  - "S. Bhagvanthakur (2026), Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection, IEEE IC2E / arXiv:2608.18173"
  - "https://developer.hashicorp.com/terraform/cli/commands"
  - "https://opentofu.org/docs/cli/commands/"
---

# 02 — CLI and HCL cheat sheet

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 9 — Practice, Runbook, and Reference|Theme 9 — Practice, Runbook, and Reference]] · Prev: [[DevOps/Terraform/08_Practice_And_Reference/06_Terraform_Troubleshooting_And_Incident_Runbook|06 — Terraform troubleshooting and incident runbook]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]]

> [!abstract] Abstract
> This reference consolidates the Terraform and OpenTofu command-line interface, state-surgery operations, environment variables, plan notation, variable precedence, version constraints, built-in functions, and Azure `azurerm ~> 4.0` diagnostics into a single operational index. The workflow it encodes is not a convenience: each command maps to a formal operation over the desired-state graph, from topological ordering of dependencies [1] and idempotent convergence checks [2] to lease-bounded state locking [3] and drift-aware reconciliation [6]. Table rows are annotated with the failure mode each flag or operator prevents, so the reference functions equally as an incident diagnostic manual, a code-review checklist, and an exam drill surface. Where declarative blocks can replace imperative state surgery, the reference states the preferred GitOps-compatible form [4], and static-analysis commands align with documented IaC security smells and policy-as-code maintenance evidence [5, 7].

**In one sentence:** This desk reference puts every core and state-surgery CLI flag, environment variable, plan symbol, precedence rule, version constraint, top built-in function, and Azure gotcha fix on one scannable page.

If you remember only one thing: run `terraform fmt -check -recursive` and `terraform validate` before you trust code, inspect `terraform plan` summaries before you approve changes, and use `TF_LOG=DEBUG` with `-parallelism=1` whenever a provider error hides behind concurrent output.

> [!info] How to use this cheat sheet
> Use these tables during incidents, code reviews, and timed exam drills instead of guessing flag names from memory. For the full mental model behind any row, follow the linked Theme note or check [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting|Debugging, logging, and troubleshooting]].

### CLI lifecycle and state decision map

Figure 1 traces the canonical command sequence from configuration edit to applied state, including the branching decision points where destructive replacements or state refactors require a reviewable plan. The map makes explicit that state mutation is always mediated by a plan artifact, echoing the idempotent convergence and versioned-source-of-truth properties formalized in the IaC literature [2, 4].

```mermaid
flowchart TD
    A["Write or edit HCL (*.tf)"] --> B["terraform fmt -check -recursive"]
    B --> C["terraform init (providers, modules, backend)"]
    C --> D["terraform validate (offline syntax and types)"]
    D --> E["terraform plan -out=tfplan"]
    E --> F{"Diff contains -/+ or -?"}
    F -->|"No destructive change"| G["terraform apply tfplan"]
    F -->|"Replacement or destroy"| H{"Expected?"}
    H -->|"No"| I["Inspect forces replacement; fix config or use moved/import block"]
    I --> E
    H -->|"Yes"| G
    G --> J{"State surgery needed?"}
    J -->|"Declarative refactor"| K["moved / import / removed blocks in HCL"]
    J -->|"Emergency CLI only"| L["terraform state pull backup.tfstate"]
    L --> M["state mv / rm -dry-run, then execute"]
    K --> E
    M --> E
```

*Figure 1: CLI lifecycle and state decision map, including the replacement review gate and the declarative-before-imperative state-surgery branch.*

## 1. Core workflow CLI commands

Run these commands in a root module directory during daily development and CI/CD pipelines. Every command accepts `-chdir=<dir>` before the subcommand so automation can target a directory without changing shells. Semantics and flags follow the official HashiCorp Terraform CLI documentation [8] and the OpenTofu command reference [9]; provider migration details in Section 8 follow the `azurerm` provider documentation [10].

| Command | Purpose | Essential flags | Common trap |
|---|---|---|---|
| `terraform init` | Download providers and modules into `.terraform/`, configure backend, write lock file | `-upgrade`, `-backend-config=<file\|k=v>`, `-reconfigure`, `-migrate-state`, `-force-copy`, `-backend=false`, `-get=false`, `-input=false`, `-lockfile=readonly`, `-plugin-dir=<dir>` | Forgetting `-upgrade` after bumping `version` keeps the locked provider; `-force-copy` auto-approves state migration without prompt |
| `terraform fmt` | Rewrite `.tf` and `.tfvars` files to canonical HCL2 style | `-check` (non-zero exit if unformatted), `-diff`, `-recursive`, `-list=false`, `-write=false` | Non-recursive by default; checks formatting only and never validates types or references |
| `terraform validate` | Check HCL syntax, attribute types, and internal references offline | `-json`, `-no-color` | Requires prior `init`; skips state and Azure API calls and does **not** evaluate variable `validation {}` blocks |
| `terraform plan` | Refresh state, build DAG, and preview changes without mutating Azure | `-out=<file>`, `-destroy`, `-refresh-only`, `-refresh=false`, `-replace=<addr>`, `-target=<addr>`, `-var 'k=v'`, `-var-file=<f>`, `-detailed-exitcode`, `-generate-config-out=<f>`, `-lock=false`, `-lock-timeout=<dur>`, `-parallelism=<n>`, `-json` | Naming a saved plan with `.tf` makes Terraform parse it as config; `-detailed-exitcode` returns `2` when changes exist |
| `terraform apply` | Execute an auto-generated plan or a saved binary plan file | `<planfile>`, `-auto-approve`, `-compact-warnings`, `-replace=<addr>`, `-target=<addr>`, `-refresh-only`, `-lock-timeout=<dur>`, `-parallelism=<n>`, `-json` | Passing extra `-var` or `-target` flags with a saved `<planfile>` fails; `-auto-approve` skips interactive approval without pausing for plan review |
| `terraform destroy` | Plan and apply a full teardown of all resources in the current state | `-auto-approve`, `-target=<addr>`, `-lock-timeout=<dur>`, `-parallelism=<n>` | Alias for `apply -destroy`; always preview with `terraform plan -destroy` and verify directory/workspace first |

*Table 1: Core Terraform and OpenTofu workflow commands with essential flags and common operational traps.*

> [!warning] Production trap: never use `-refresh=false` or `-target` casually
> Skipping refresh with `-refresh=false` plans against stale state, while `-target` skips downstream dependencies and leaves the state triplet inconsistent. If an emergency forces `-target`, follow immediately with a full `terraform plan` and `terraform apply` to restore consistency.

## 2. Inspection, debugging, and registry CLI commands

Use these commands to inspect binary artifacts, test HCL expressions without modifying state, debug dependency cycles, and manage provider caches.

| Command | Purpose | Essential flags | Notes and caveats |
|---|---|---|---|
| `terraform show` | Render current state or a saved binary plan in human text or JSON | `-json`, `-no-color`, `[state\|planfile]` | `terraform show -json <planfile>` outputs sensitive values in plaintext for OPA/Conftest or Infracost |
| `terraform graph` | Emit the dependency DAG in GraphViz DOT format | `-type=plan\|apply\|plan-refresh-only\|plan-destroy`, `-plan=<file>`, `-draw-cycles` | Pipe to `dot -Tsvg > graph.svg`; use `-draw-cycles` to highlight circular dependencies |
| `terraform console` | Launch an interactive REPL to evaluate functions and expressions | `-state=<path>` (local only), `-var`, `-var-file` | Evaluates against state read-only but locks non-empty remote state while open; `uuid()` generates a new value per call |
| `terraform output` | Print root-module outputs recorded in the state file | `[name]`, `-json`, `-raw`, `-no-color` | `-raw` supports primitives only and prints `sensitive = true` values in plaintext |
| `terraform providers` | Display providers required by config and modules | `lock -platform=<os_arch>`, `mirror <dir>`, `schema -json` | Use `providers lock -platform=linux_amd64 -platform=windows_amd64 -platform=darwin_arm64` for mixed-OS teams |
| `terraform test` | Run native `.tftest.hcl` suites (Terraform/OpenTofu 1.6+, mocks 1.7+) | `-filter=<file>`, `-test-directory=<dir>`, `-verbose`, `-json` | Defaults to `command = apply` per `run` block; `command = plan` fails assertions on attributes unknown until apply |
| `terraform version` | Print CLI core version and installed provider versions | `-json` | Checks for newer releases unless disabled via `CHECKPOINT_DISABLE=1` |
| `terraform login` / `logout` | Store or delete an HCP Terraform / TFE API token locally | `[hostname]` (defaults to `app.terraform.io`) | `logout` only deletes the local `credentials.tfrc.json` entry; revoke the token on the server separately |

*Table 2: Inspection, debugging, testing, and registry CLI commands with flags and caveats.*

### Companion IaC, linting, policy, and FinOps CLI commands

| Command | Role in CI/CD | Essential invocation | Notes |
|---|---|---|---|
| `tflint` | Provider-aware linter (invalid SKUs, deprecated syntax) | `tflint --init && tflint --recursive` | Catches `azurerm` errors that `terraform validate` misses |
| `trivy` | Unified IaC security scanner using OPA/Rego (replaces `tfsec`) | `trivy config --severity HIGH,CRITICAL .` | Suppress false positives inline with `#trivy:ignore:ID` and a reason |
| `checkov` | Graph-based static compliance scanner | `checkov -d . --framework terraform` | Graph checks apply within one root module only |
| `conftest` | Evaluate custom OPA Rego policies over plan JSON | `terraform show -json tfplan \| conftest test -` | Portable across Terraform, OpenTofu, and Kubernetes YAML |
| `infracost` | Estimate monthly Azure/cloud cost delta on PRs | `infracost breakdown --path .` | Reads public pricing catalogs; estimates exclude enterprise discounts |
| `aztfexport` | Export existing Azure RG or subscription into HCL and state | `aztfexport resource-group rg-legacy-prod` | Generates `azurerm` and `azapi` code; refactor hard-coded output afterward |

*Table 3: Companion IaC, linting, policy, and FinOps commands for pull-request pipelines.*

```bash
# Minimal PR check sequence (offline + speculative plan)
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
tflint --init && tflint --recursive
trivy config --severity HIGH,CRITICAL .
```

## 3. State surgery, workspace, and deprecated CLI commands

Prefer declarative `moved`, `import`, and `removed` blocks in HCL over imperative CLI state mutations whenever possible. When CLI state surgery is unavoidable, pull a backup with `terraform state pull > backup.tfstate` first and preview with `-dry-run`. Imperative state mutation bypasses code review and is difficult to reconcile with version-controlled desired state, whereas declarative refactor blocks preserve a reviewable diff and align with the GitOps principle of an auditable, versioned source of truth [4].

| Command | Purpose | Essential flags | Deprecated replacement / rule |
|---|---|---|---|
| `terraform state list` | List tracked resource addresses in state | `[address_prefix]`, `-id=<provider_id>` | Read-only; filter by module path or exact resource ID |
| `terraform state show` | Print all stored attributes of one resource instance | `<address>` (required) | Read-only; format is HCL-like for reading, not valid copy-paste config |
| `terraform state mv` | Rename or relocate an address without destroying the Azure object | `-dry-run`, `<source> <dest>`, `-lock-timeout=<dur>` | Prefer declarative `moved { from = ... to = ... }` blocks for team code reviews |
| `terraform state rm` | Stop tracking a resource in state without deleting it in Azure | `-dry-run`, `<address>...` | Also delete the resource block from HCL (or use `removed { lifecycle { destroy = false } }`) so next apply does not recreate it |
| `terraform state replace-provider` | Rewrite provider registry source addresses inside state | `-auto-approve`, `<from_fqn> <to_fqn>` | Creates a mandatory backup; use when migrating namespaces or mirrors |
| `terraform state pull` / `push` | Download raw state JSON to stdout or upload a local JSON file | `push [-force] <file>` | `push` blocks lower `serial` or mismatched `lineage` unless `-force` is passed; raw JSON contains plaintext secrets |
| `terraform import` | Bind one existing Azure resource ID to a written HCL block | `<address> <azure_resource_id>`, `-var`, `-var-file` | Prefer `import { to = ... id = ... }` blocks plus `terraform plan -generate-config-out=generated.tf` |
| `terraform force-unlock` | Clear an orphaned remote lock using the ID printed in the error | `[-force] <LOCK_ID>` | Verify no teammate or CI job is running before unlocking; never bypass locks routinely |
| `terraform workspace` | Manage CLI state-prefix workspaces (`list`, `show`, `select`, `new`, `delete`) | `select -or-create <name>`, `delete -force <name>` | State blob uses `${key}env:${workspace}` in `backend "azurerm"` (for example, `app-prod.tfstateenv:staging`); use folder/backend isolation instead of workspaces for production |
| `terraform refresh` *(deprecated)* | Reconcile state with real infrastructure immediately without review | — | **Replaced by:** `terraform plan -refresh-only` followed by `terraform apply -refresh-only` |
| `terraform taint` / `untaint` *(deprecated)* | Mark a resource in state for forced replacement on next apply | — | **Replaced by:** `terraform apply -replace="<address>"` (single run) or `lifecycle { replace_triggered_by = [...] }` |

*Table 4: State inspection and surgery commands, with the declarative replacement for each deprecated operation.*

> [!tip] Expert corner: the safe state-split sequence
> Every state split or extraction follows the same five-step rule from [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|State surgery, refactoring, import, and drift]]: back up both states, `import` or `state mv` into the destination, verify `terraform plan` shows **no changes** in the destination, `state rm` from the source, and verify `terraform plan` shows **no changes** in the source.

## 4. Environment variables (`TF_*`, `ARM_*`, `PKR_VAR_*`)

Automation pipelines pass credentials, debug levels, and input overrides through environment variables so secrets never land in `.tf` or `.tfvars` files.

| Variable | Tool / scope | Purpose | Value / example |
|---|---|---|---|
| `TF_LOG` | Terraform / OpenTofu | Set unified diagnostic log verbosity (most to least verbose) or JSON output | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `JSON` |
| `TF_LOG_CORE` / `TF_LOG_PROVIDER` | Terraform / OpenTofu | Scope verbose logs separately to the engine or the provider plugin | `TF_LOG_PROVIDER=TRACE` |
| `TF_LOG_PATH` | Terraform / OpenTofu | Write logs to a file instead of flooding terminal stdout | `./tf-debug.log` (scrub secrets before sharing) |
| `TF_VAR_<name>` | Terraform / OpenTofu | Supply root input variable `<name>` (HCL syntax for complex types) | `TF_VAR_tags='{"env":"prod"}'` |
| `TF_IN_AUTOMATION` | Terraform / OpenTofu | Suppress interactive next-step hints in CI logs | `1` or `true` |
| `TF_INPUT` | Terraform / OpenTofu | Disable interactive prompts (equivalent to `-input=false`) | `0` or `false` |
| `TF_DATA_DIR` | Terraform / OpenTofu | Override the `.terraform` cache directory per environment/workspace | `.terraform-prod` |
| `TF_CLI_ARGS` / `TF_CLI_ARGS_<cmd>` | Terraform / OpenTofu | Append default flags globally or to one subcommand | `TF_CLI_ARGS_plan="-lock-timeout=5m"` |
| `TF_TOKEN_<host_with_underscores>` | Terraform / OpenTofu | Authenticate to HCP Terraform or a private registry without `login` | `TF_TOKEN_app_terraform_io="<token>"` |
| `TF_ACC` | Provider Go tests | Gate acceptance tests that create real cloud resources | `1` (used with `make testacc`) |
| `ARM_SUBSCRIPTION_ID` | `azurerm` / backend | Target Azure subscription GUID (mandatory in `azurerm ~> 4.0` if omitted in block) | `00000000-0000-0000-0000-000000000000` |
| `ARM_TENANT_ID` | `azurerm` / backend | Microsoft Entra ID tenant GUID | `00000000-0000-0000-0000-000000000000` |
| `ARM_CLIENT_ID` | `azurerm` / backend | Service principal or user-assigned managed identity application ID | App registration GUID |
| `ARM_CLIENT_SECRET` | `azurerm` / backend | Service principal secret (avoid in CI when OIDC is available) | Masked CI secret |
| `ARM_USE_OIDC` | `azurerm` / backend | Enable GitHub Actions or Azure DevOps workload identity federation | `true` (paired with `ARM_OIDC_TOKEN` or request token) |
| `ARM_USE_MSI` | `azurerm` / backend | Authenticate from an Azure VM, VMSS, or self-hosted runner managed identity | `true` |
| `ARM_USE_AZUREAD` | `azurerm` backend | Authenticate Blob state operations via Entra RBAC instead of storage keys | `true` (matches `use_azuread_auth = true`) |
| `PKR_VAR_<name>` | HashiCorp Packer | Supply Packer template variables (Azure `azure-arm` builder ignores `ARM_*`) | `PKR_VAR_arm_client_id`, `PKR_VAR_arm_client_secret`, `PKR_VAR_arm_subscription_id`, `PKR_VAR_arm_tenant_id` |

*Table 5: Terraform, OpenTofu, Azure, and Packer environment variables with scope and safe example values.*

## 5. Plan symbols and output markers

Read every line of the plan diff, not just the summary counter (`Plan: X to add, Y to change, Z to destroy`). The plan diff is the operational representation of a state-transition function; destructive symbols such as `-` and `-/+` demand explicit confirmation because they mutate live resources and can erase unmanaged drift without warning [6].

| Symbol / marker | Meaning during `terraform plan` | Operational impact |
|---|---|---|
| `+` | Resource will be created | Safe addition; verify naming and tags |
| `-` | Resource will be destroyed | **Stop and verify** before applying, especially on databases, disks, or VNets |
| `-/+` | Destroy existing resource, then create replacement (default replacement order) | Causes downtime unless fronted by a load-balanced pool or `create_before_destroy` |
| `+/-` | Create replacement first, repoint dependents, then destroy old (`create_before_destroy = true`) | Requires unique resource names or Azure will reject the duplicate create |
| `~` | Update existing resource in place | Lowest risk; verify no unexpected attribute resets |
| `<=` | Read data source during apply | Occurs when a data source depends on an attribute not known until apply |
| `# forces replacement` | Specific attribute diff forcing `-/+` or `+/-` | Inspect this line first to understand why Terraform wants to recreate a resource |
| `(known after apply)` | Value computed by Azure or another resource during `apply` | Cannot be used in `count`, `for_each`, or `terraform test` plan-mode assertions |

*Table 6: Plan-diff symbols and markers with their operational interpretation.*

## 6. Six-tier variable precedence ladder

Terraform loads root input variables from lowest priority to highest priority, so later sources override earlier ones. If an apply uses an unexpected value or wrong permission scope, check for a higher-precedence source shadowing your environment variable. Figure 2 shows the six tiers in ascending precedence, with lexical ordering inside the auto-loaded `.tfvars` tier and last-flag-wins semantics at the CLI tier.

```mermaid
flowchart LR
  T1["1. variable default<br/>(Lowest)"] --> T2["2. TF_VAR_* env vars"]
  T2 --> T3["3. terraform.tfvars"]
  T3 --> T4["4. terraform.tfvars.json"]
  T4 --> T5["5. *.auto.tfvars and *.auto.tfvars.json<br/>(Lexical order)"]
  T5 --> T6["6. -var and -var-file CLI flags<br/>(Last flag wins, Highest)"]
```

*Figure 2: Six-tier root variable precedence ladder, from lowest-priority defaults at Tier 1 to highest-priority CLI flags at Tier 6.*

- **HCP Terraform workspace variables:** Evaluate at Tier 6 (`-var` / `-var-file` level) during remote runs.
- **Interactive prompts:** Only fire when a variable has no `default` and no value from Tiers 2–6; `-input=false` converts missing values into an immediate error.
- **Child module inputs:** Receive values exclusively from the calling `module` block arguments; `.tfvars` files and `TF_VAR_*` never pass automatically into child modules.

## 7. Version constraint operators

The same syntax governs `required_version` (Terraform CLI core), `required_providers` versions, and Registry `module` versions. Comma-separated constraints act as logical **AND**.

| Operator | Meaning | Example | Accepted versions | Rejected versions |
|---|---|---|---|---|
| `=` (or bare string) | Exact version match only | `"= 4.14.0"` | `4.14.0` | `4.14.1`, `4.13.9` |
| `!=` | Exclude a broken release | `"!= 4.12.0, ~> 4.0"` | `4.11.0`, `4.13.0` | `4.12.0`, `5.0.0` |
| `>`, `>=`, `<`, `<=` | Open or bounded range | `">= 1.10.0, < 2.0.0"` | `1.10.0`, `1.12.1` | `1.9.9`, `2.0.0` |
| `~>` (2 segments) | Pessimistic constraint allowing **minor** and **patch** increments | `"~> 4.0"` | `4.0.0`, `4.14.2` | `3.9.0`, `5.0.0` |
| `~>` (3 segments) | Pessimistic constraint allowing **patch** increments only | `"~> 4.14.0"` | `4.14.0`, `4.14.9` | `4.13.0`, `4.15.0` |

*Table 7: Version constraint operators with accepted and rejected version ranges.*

> [!warning] Exam trap: count the segments after `~>`
> Only the **rightmost** specified version component can increment under `~>`. Writing `version = "~> 4.1"` allows `4.99.0` (all minor releases under 5.0), whereas `version = "~> 4.1.0"` locks minor `4.1` and allows only patch updates up to `< 4.2.0`.

## 8. HCL quick syntax and top 25 built-in functions

Terraform has **12 classic top-level block types** (`terraform`, `provider`, `resource`, `data`, `variable`, `locals`, `module`, `output`, `import`, `moved`, `removed`, and `check`), plus `ephemeral` in Terraform 1.10+. Write one argument per line with 2-space indentation, and place `provider "azurerm"` blocks only in root modules.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-euwe"
    storage_account_name = "sttfstateprod001"
    container_name       = "tfstate"
    key                  = "app-prod.tfstate"
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {
    key_vault {
      purge_protection_enabled = true
    }
  }
}
```

### Core HCL expressions, types, and meta-arguments

- **Type constraints:** Use primitives (`string`, `number`, `bool`), ordered collections (`list(T)`, `tuple([...])`), unordered unique sets (`set(T)`), and keyed structures (`map(T)`, `object({ name = string, tier = optional(string, "Standard") })`). Avoid `any` once a schema stabilizes.
- **Keyed iteration:** Prefer `for_each = toset(var.subnet_names)` or a typed `map(object(...))` so keys stay stable when items change; reserve `count = var.enabled ? 1 : 0` for binary toggles.
- **Transformations:** `[for k, v in var.subnets : k if v.public]` builds a filtered list, `{for s in var.items : s.env => s.id...}` groups duplicate keys into lists, and `values(var.subnets)[*].id` projects attributes with splat.
- **Nested blocks:** Use `dynamic "security_rule"` with `for_each = var.rules` and `content { ... }` to emit repeatable nested blocks, referencing `security_rule.value` (named after the block label, not `each`).
- **Lifecycle controls:** Use `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, `precondition`, and `postcondition` inside `lifecycle {}`; use top-level `check "name" {}` blocks for non-blocking warnings.

### `azurerm ~> 4.0` breaking renames and naming conventions

| Component | `azurerm 3.x` legacy form | `azurerm ~> 4.0` current form |
|---|---|---|
| Provider subscription | Implicit CLI fallback allowed | `subscription_id` or `ARM_SUBSCRIPTION_ID` required |
| Provider RP registration | `skip_provider_registration = true` | `resource_provider_registrations = "core"` (or `"none"`) |
| Key Vault authorization | `enable_rbac_authorization = true` | `rbac_authorization_enabled = true` |
| Storage container parent | `storage_account_name = ...` | `storage_account_id = azurerm_storage_account.this.id` |
| Static website hosting | Inline `static_website {}` on storage account | Standalone `azurerm_storage_account_static_website` with `storage_account_id` |
| Route table BGP propagation | `disable_bgp_route_propagation = false` | `bgp_route_propagation_enabled = true` (inverted boolean) |
| AKS node pool autoscaling | `enable_auto_scaling = true` | `auto_scaling_enabled = true` |
| Federated credential / AKS kubelet | `parent_id = ...` (`azurerm_federated_identity_credential`) | `user_assigned_identity_id = azurerm_user_assigned_identity.this.id` (also in `kubelet_identity`) |
| Function App hosting | `azurerm_function_app` | `azurerm_linux_function_app` / `azurerm_windows_function_app` |

*Table 8: `azurerm ~> 4.0` breaking renames and migration targets from legacy 3.x syntax.*

### Canonical folder layout and state JSON fields

```text
live/                         # Deployable root modules (one state file per folder)
  global/                     # Backend bootstrap storage account and Entra RBAC
  stage/                      # Non-prod root modules (network/, data/, services/)
  prod/                       # Prod root modules (network/, data/, services/)
modules/                      # Reusable, versioned child modules (no backend/provider blocks)
```

- **State JSON root keys:** `version` (`4`), `terraform_version`, `serial` (increments on every save to stop stale overwrites), `lineage` (persistent UUID minted at first `init`), `outputs` (root outputs only, plaintext), `resources`, and `check_results`.
- **Azure naming prefixes:** Prefix standard resources (`rg-`, `vnet-`, `snet-`, `nsg-`, `asg-`, `kv-`, `pip-`, `lb-`, `vm-`, `aks-`) and strip hyphens for globally unique alphanumeric names (`st...` for storage accounts, `acr...` for container registries).

### Operators, templates, and precedence

- **Operator precedence (highest to lowest):** unary (`!`, `-`), multiplicative (`*`, `/`, `%`), additive (`+`, `-`), comparison (`>`, `>=`, `<`, `<=`), equality (`==`, `!=` — never auto-convert types), logical AND (`&&`), logical OR (`||`), and ternary (`cond ? a : b`).
- **Template directives:** Inside `templatefile()` or heredocs (`<<-EOT ... EOT`), use `${var.name}` for interpolation, `%{ if cond }...%{ else }...%{ endif }` for conditionals, and `%{ for item in list }...%{ endfor }` for loops; strip surrounding whitespace with `~` (`%{~ for ... ~}`).

### Top 25 built-in functions

| Function | Family | What it does | Example / production note |
|---|---|---|---|
| `cidrsubnet(prefix, newbits, netnum)` | IP network | Subdivides a VNet CIDR into a subnet CIDR | `cidrsubnet("10.10.0.0/16", 8, 1)` returns `"10.10.1.0/24"` |
| `cidrhost(prefix, hostnum)` | IP network | Computes a specific host IP inside a subnet | `cidrhost("10.10.1.0/24", 4)` returns `"10.10.1.4"` |
| `cidrnetmask(prefix)` | IP network | Converts CIDR notation to dotted-decimal netmask | `cidrnetmask("10.10.0.0/16")` returns `"255.255.0.0"` |
| `templatefile(path, vars)` | Filesystem | Renders a template file with `${}` and `%{ for }`/`%{ if }` | `templatefile("${path.module}/cloud-init.tftpl", { port = 8080 })` |
| `file(path)` | Filesystem | Reads a UTF-8 file as a raw string at plan time | Always prefix module assets with `${path.module}/` |
| `fileexists(path)` | Filesystem | Returns `true` if a file exists at plan time | Useful in variable or `precondition` checks |
| `try(expr, fallback...)` | Safety / type | Returns the first expression that evaluates without error | `try(azurerm_linux_virtual_machine.this[0].id, null)` |
| `can(expr)` | Safety / type | Returns `true` if `expr` evaluates without error | Standard idiom inside `validation {}` (`can(regex(..., var.name))`) |
| `coalesce(vals...)` | Collection | Returns the first non-null argument (skipping `""` for strings) | `coalesce(var.custom_name, local.default_name)` |
| `lookup(map, key, default)` | Collection | Retrieves a map value with a fallback when absent | Prefer `try(map[key], default)` or typed defaults in modern HCL |
| `merge(maps...)` | Collection | Combines maps cleanly; later maps override matching keys | `merge(local.base_tags, var.extra_tags)` |
| `flatten(list)` | Collection | Flattens nested lists of lists into one flat list | Essential for building `for_each` maps over `(vnet, subnet)` pairs |
| `concat(lists...)` | Collection | Joins two or more lists in order | `concat(var.base_cidrs, var.extra_cidrs)` |
| `distinct(list)` | Collection | Removes duplicate elements while keeping first-seen order | Prevents duplicate role or CIDR errors |
| `compact(list)` | Collection | Removes empty-string `""` elements from a list | `compact([var.primary_ip, var.secondary_ip])` |
| `setunion(sets...)` | Collection | Returns the unique union of multiple sets | Used in access-matrix merges (for example combining base and per-app groups) |
| `length(collection)` | Collection | Returns count of characters, list items, or map keys | Validated at plan time if collection keys are plan-known |
| `one(list)` | Collection | Unwraps a 0-or-1-item list or set to `null` or the single value (errors if >1) | Cleaner than `length(x) > 0 ? x[0] : null` |
| `toset(list)` / `tolist()` / `tomap()` | Type | Explicitly converts collections for `for_each` or outputs | `for_each = toset(var.zones)` (deduplicates and drops order) |
| `format(spec, args...)` | String | Formats strings using `printf`-style verbs (`%s`, `%02d`) | `format("vm-web-%02d", count.index + 1)` |
| `replace(str, substr, rep)` | String | Replaces substrings or `/regex/` matches | `replace("acr-app-prod", "-", "")` strips dashes for ACR names |
| `regex(pattern, str)` | String | Extracts capture groups or fails if unmatched | Pair with `can(regex("^[a-z0-9]{3,24}$", var.name))` |
| `jsonencode(val)` / `yamlencode(val)` | Encoding | Serializes HCL maps/lists into valid JSON or YAML | Always prefer over heredoc string interpolation |
| `base64encode(str)` / `base64decode(str)` | Encoding | Encodes/decodes UTF-8 strings (e.g. AKS `kube_admin_config` certs) | Required for `custom_data` on Azure VMs and K8s provider blocks |
| `plantimestamp()` | Date / time | Captures a single plan-wide RFC 3339 timestamp | Never use `timestamp()` in resource arguments (causes perpetual diffs) |

*Table 9: Twenty-five high-frequency built-in functions with family, semantics, and production examples.*

## 9. Top 25 production and Azure gotchas diagnostic matrix

When an `azurerm ~> 4.0` deployment fails, hangs, or drifts unexpectedly, match your symptom below before debugging blindly. Persistent diffs and authorization races are the most common manifestations of state drift and secret-handling defects documented across empirical IaC studies [5, 6].

| # | Symptom | Root cause | Exact fix |
|---|---|---|---|
| 1 | `Provider "azurerm" requires explicit subscription_id` | `azurerm ~> 4.0` dropped implicit subscription fallback in many setups | Set `subscription_id` in `provider "azurerm"` or export `ARM_SUBSCRIPTION_ID` |
| 2 | Key Vault secret apply fails with `403 Forbidden` on new vault | Creator has no data-plane rights until role assignment propagates | Add `azurerm_role_assignment` (`Key Vault Secrets Officer`) and `depends_on` (or use `rbac_authorization_enabled = true`) |
| 3 | `Unsupported argument: enable_rbac_authorization` | `azurerm 4.0` renamed several boolean flags | Use `rbac_authorization_enabled = true` on `azurerm_key_vault` |
| 4 | `Unsupported argument: storage_account_name` on container | `azurerm 4.0` switched `azurerm_storage_container` to resource ID | Pass `storage_account_id = azurerm_storage_account.this.id` |
| 5 | `azurerm_resource_provider_registration` error or missing RP | Azure resource provider not registered in subscription | Set `resource_provider_registrations = "core"` (or `"all"`) directly inside `provider "azurerm" {}` |
| 6 | `Error acquiring the state lock` after canceled CI job | Crashed runner left an Azure Blob lease on the `.tfstate` blob | Confirm no live run exists, then run `terraform force-unlock <LOCK_ID>` |
| 7 | Destroying one middle item destroys and recreates tail resources | `count` binds state addresses to integer indices `[0]`, `[1]`, `[2]` | Migrate from `count` to `for_each` over a stable map/set using `moved` blocks |
| 8 | `Invalid count` / `Invalid for_each` unknown until apply | Cardinality or map keys depend on computed resource outputs | Derive `count`/`for_each` keys from input variables or `data` sources known at plan time |
| 9 | Secret values appear in plaintext inside `.tfstate` and `.tfplan` | `sensitive = true` masks console output only | Encrypt Azure Blob backend, enforce `use_azuread_auth = true` + tight RBAC, and use `ephemeral` values where supported |
| 10 | `terraform validate` passes, then `apply` rejects bad input | `terraform validate` skips `validation {}` blocks and Azure quotas | Run `terraform plan` (or `terraform test`) to trigger variable `validation {}` blocks |
| 11 | `terraform fmt -check` passes locally, fails in CI subfolders | `terraform fmt` is non-recursive unless `-recursive` is passed | Always run `terraform fmt -check -recursive` |
| 12 | `Error reading configuration` on saved plan file | Saved plan file ends with `.tf`, so Terraform parses it as HCL | Name saved plans without `.tf`, such as `-out=tfplan` or `-out=prod.tfplan` |
| 13 | Every `terraform plan` shows a perpetual timestamp diff | `timestamp()` or `uuid()` used inside a resource attribute | Replace with `plantimestamp()`, `uuidv5()`, or `time_static` / `time_rotating` resources |
| 14 | Every plan shows perpetual diff on NSG rules or route tables | Mixed inline `security_rule {}` blocks and standalone rule resources | Choose either inline blocks or separate `azurerm_network_security_rule` resources consistently |
| 15 | `Cycle` error when using `create_before_destroy = true` | Dependent resources inherit `create_before_destroy` and loop | Break the cycle by hoisting shared naming or splitting into two resources/roots |
| 16 | `check {}` block fails on first plan before resources exist | Scoped `data` source inside `check` has no implicit dependency | Add `depends_on = [module.target]` on the scoped `data` block inside `check` |
| 17 | `file("script.sh")` works from root, fails inside child module | Relative paths resolve from working directory, not module folder | Always use `${path.module}/script.sh` inside reusable modules |
| 18 | Teammates on Linux/macOS/Windows fail `init -lockfile=readonly` | `.terraform.lock.hcl` lacks checksums for other OS architectures | Run `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=windows_amd64` and commit |
| 19 | Teammate's PR silently reverts your recently merged change | Stale PR branch ran `apply` or bypassed main-only deployment | Deploy shared environments exclusively from `main` with short-lived PR branches |
| 20 | `terraform_remote_state` exposes database passwords to readers | Remote state data source reads the entire root `outputs` map | Prefer `data` source lookups, explicit variables, or minimal non-secret outputs |
| 21 | Load Balancer / VMs lose zone redundancy silently | `zones = ["1", "2", "3"]` omitted on Public IP or LB frontend | Specify matching `zones` on Public IP, Load Balancer frontend, VMs, and AKS node pools |
| 22 | Custom Packer Azure VM image fails to boot or hangs during provisioning | Final `waagent -force -deprovision+user` step missing or misordered | Run `waagent` deprovision as the mandatory last Packer `azure-arm` provisioner |
| 23 | AKS node pool rename fails in place | Changing `default_node_pool.name` requires a temporary pool name | Set `temporary_name_for_rotation = "tmppool"` on `default_node_pool` |
| 24 | Azure Function App fails apply with OS / plan mismatch | `azurerm_service_plan.os_type` disagrees with Linux/Windows function resource | Match `os_type = "Linux"` with `azurerm_linux_function_app` (or `"Windows"` with Windows) |
| 25 | Static site on `$web` serves a zip file download instead of HTML | CI uploaded `publish.zip` directly instead of extracted contents | Unzip the build artifact first, then run `az storage blob upload-batch -d '$web'` |

*Table 10: Top 25 `azurerm ~> 4.0` and Azure operational failures with root causes and exact remediations.*

## 10. Modern Terraform 1.10–1.14 CLI and flags

Newer Terraform releases add refresh minimization, machine-readable module inventories, native test parallelism, Stacks commands, and provider mirroring/locking without requiring a full platform migration. Use the exact versions available in your pipeline, because individual flags landed in different minor releases.

| Command / flag | Minimum release | Purpose | Production note |
|---|---|---|---|
| `terraform plan -minimal-refresh` | 1.14+ (opt-in flag) | Refresh only the subset of managed objects whose dependencies or identities changed | Cuts API calls and throttling on large roots; never pair with `-refresh=false` for drift checks |
| `terraform modules -json` | 1.14+ | List installed modules (source, version, directory) as JSON | Useful for SBOM and CI drift audits of module versions |
| `terraform test -parallelism=N` | 1.12+ | Limit concurrent operations within a test run's plan/apply (default 10) | Pair with `parallel = true` in the `test` block or individual runs; current CLIs also expose `-run-parallelism=N` to bound concurrent run blocks |
| `terraform stacks init` / `validate` / `providers lock` | 1.13+ | Initialize, validate, and lock providers for a Terraform Stacks configuration | Stacks are orchestrated by HCP Terraform; local CLI subcommands validate configuration only |
| `terraform providers mirror <dir>` | 0.13+ (stable) | Download every provider required by a configuration into a local filesystem mirror | Run on an internet-connected build host, then ship the directory to air-gapped runners |
| `terraform providers lock -platform=<os_arch>` | 0.14+ | Record checksums for extra OS/architecture platforms in `.terraform.lock.hcl` | Always include Linux CI, macOS ARM64 dev laptops, and Windows build agents |
| `use_lockfile = true` (S3 backend) | 1.10+ | Use native S3 conditional writes (`If-None-Match`) for state locking instead of a DynamoDB table | Replaces the legacy `dynamodb_table` argument; DynamoDB locking still works for older releases |

*Table 11: Modern Terraform 1.10–1.14 CLI commands, flags, and operational guidance.*

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  backend "s3" {
    bucket       = "tfstate-prod-eu-west-1"
    key          = "app-prod/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```bash
# Cross-platform lockfile and air-gapped provider mirroring
terraform providers lock \
  -platform=linux_amd64 \
  -platform=darwin_arm64 \
  -platform=windows_amd64

terraform providers mirror ./vendor/providers
terraform modules -json | jq -r '.[] | "\(.Key) \(.Version)"'
terraform test -test-directory=tests -parallelism=2 -verbose
```

## 11. OpenTofu 1.7–1.11 CLI, encryption, and OCI sources

OpenTofu keeps command parity with Terraform for core lifecycle commands (`tofu init`, `plan`, `apply`, `destroy`, `state`, `test`) and adds client-side state encryption, `provider` blocks with `for_each`, and OCI Registry module sources. Set `required_version` carefully because OpenTofu reports its own version string and features differ by minor release.

| Feature | Syntax / command | Notes |
|---|---|---|
| CLI binary parity | `tofu fmt`, `tofu validate`, `tofu plan -out=tfplan`, `tofu apply tfplan` | Same flags as Terraform for core workflow; use `tofu` in CI matrices to avoid binary confusion |
| State encryption | `terraform { encryption { ... } }` block | Encrypts state and plan files client-side with AES-GCM and a key provider |
| Key providers | `pbkdf2`, `aws_kms`, `gcp_kms`, `openbao` | Combine primary and `fallback` providers during key rotation |
| Provider `for_each` | `provider "aws" { alias = "by_region"; for_each = var.regions; region = each.value }` with `provider = aws.by_region[each.key]` | OpenTofu 1.9+ creates provider instances per region/account without hand-written alias blocks |
| OCI module source | `source = "oci://ghcr.io/org/modules/vnet"` | Pulls modules from OCI-compliant registries with tag/digest pins |

*Table 12: OpenTofu-specific CLI parity, state encryption, provider iteration, and OCI module syntax.*

```hcl
terraform {
  encryption {
    key_provider "pbkdf2" "passphrase" {
      passphrase = var.state_passphrase
    }

    method "aes_gcm" "default" {
      keys = key_provider.pbkdf2.passphrase
    }

    state {
      method   = method.aes_gcm.default
      enforced = true
    }

    plan {
      method   = method.aes_gcm.default
      enforced = true
    }
  }
}

module "vnet" {
  # Pin OCI module references to immutable tags or digests where the registry supports them.
  source = "oci://ghcr.io/acme/modules/vnet:2.4.1"
}
```

During key rotation, keep the old key as `fallback` so existing state can still be decrypted while new writes use the new key. OpenTofu `provider` `for_each` is especially useful for multi-region AWS or GCP roots where Terraform requires explicit `alias` blocks.

## 12. Ephemeral and write-only quick syntax

Terraform 1.10 introduced `ephemeral` resources and ephemeral input variables/outputs; Terraform 1.11 added write-only arguments (`*_wo`) for resources that must receive secrets without persisting them to state. OpenTofu 1.11 implements ephemeral values, ephemeral resources, and write-only attributes, so verify your engine version before relying on them.

```hcl
variable "db_password" {
  type      = string
  sensitive = true
  ephemeral = true
}

ephemeral "vault_kv_secret_v2" "db" {
  mount = "secret"
  name  = "app/db"
}

resource "azurerm_key_vault_secret" "db" {
  name         = "db-password"
  key_vault_id = azurerm_key_vault.this.id
  value_wo     = ephemeral.vault_kv_secret_v2.db.data["password"]
  value_wo_version = 1
}
```

| Construct | Applies to | State persistence | Key rule |
|---|---|---|---|
| `ephemeral = true` | Input variables and outputs | Never written to state or saved plan | Can only be consumed by ephemeral resources, write-only arguments, or provider configs |
| `ephemeral "<type>" "<name>" {}` | Ephemeral resource blocks | Read during plan/apply, not stored | Use for short-lived tokens, secrets, or credentials fetched at runtime |
| `*_wo` argument | Supported resource attributes (for example `value_wo`) | Value omitted from state | Pair with `*_wo_version` and bump the version to trigger an update |
| `*_wo_version` argument | Companion to `*_wo` | Stored as a normal integer | Changing it forces the provider to resend the write-only value |

*Table 13: Ephemeral and write-only constructs with state-persistence semantics.*

> [!warning] Production trap: ephemeral values are not a license to skip RBAC
> Ephemeral and write-only values stay out of state and saved plans, but they still appear in process memory, provider debug logs (`TF_LOG=TRACE`), and any downstream resource that copies them. Never enable `TF_LOG=TRACE` in a job handling live production secrets, and continue to encrypt remote state and restrict state access.

## 13. Multi-cloud auth and environment variables

Beyond the `TF_*` and `ARM_*` variables in Table 5, multi-cloud roots and wrapper tools read cloud-specific credential chains and plugin-cache configuration. Export credentials only in the CI job scope and rely on OIDC or workload identity instead of long-lived static keys.

| Variable | Provider / tool | Purpose | Example |
|---|---|---|---|
| `ARM_SUBSCRIPTION_ID` / `ARM_TENANT_ID` / `ARM_CLIENT_ID` | Azure `azurerm`, `azapi`, Azure backend | Subscription, tenant, and application identity | GUID values from the app registration |
| `ARM_CLIENT_SECRET` / `ARM_USE_OIDC` / `ARM_OIDC_TOKEN` | Azure | Secret auth fallback or federated workload identity | `ARM_USE_OIDC=true` with a short-lived JWT |
| `ARM_USE_MSI` / `ARM_USE_AZUREAD` | Azure | Managed identity auth and Entra RBAC for Blob state | `ARM_USE_MSI=true` on Azure runners |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_SESSION_TOKEN` | AWS provider and S3 backend | Static or temporary STS credentials | Prefer `AWS_WEB_IDENTITY_TOKEN_FILE` and `AWS_ROLE_ARN` in EKS/GitHub Actions |
| `AWS_REGION` / `AWS_DEFAULT_REGION` | AWS provider | Default region when omitted in config | `eu-west-1` |
| `AWS_PROFILE` | AWS SDK | Named profile from `~/.aws/config` for local development | `prod-readonly` |
| `GOOGLE_CREDENTIALS` / `GOOGLE_CLOUD_PROJECT` | Google provider | Service-account JSON path/content and default project | Prefer `GOOGLE_APPLICATION_CREDENTIALS` with Workload Identity Federation |
| `GOOGLE_REGION` / `GOOGLE_ZONE` | Google provider | Default region and zone for GCE/GKE resources | `europe-west3` |
| `TF_PLUGIN_CACHE_DIR` | Terraform / OpenTofu CLI | Shared on-disk plugin cache reused across working directories | `/opt/terraform-plugin-cache` (must be absolute; disable with `TF_PLUGIN_CACHE_MAY_BREAK_DEPENDENCY_LOCK_FILE=true` only in trusted CI) |
| `TF_CLI_CONFIG_FILE` | Terraform / OpenTofu CLI | Path to an alternate CLI configuration file instead of `~/.terraformrc` | `/etc/terraform/terraformrc` |
| `TG_*` (`TG_TF_PATH`, `TG_NON_INTERACTIVE`, `TG_LOG`) | Terragrunt | Select OpenTofu/Terraform binary, disable prompts, and set Terragrunt log level | `TG_TF_PATH=tofu`, `TG_NON_INTERACTIVE=true` |

*Table 14: Azure, AWS, GCP, Terraform CLI cache/config, and Terragrunt environment variables.*

## 14. Air-gapped `~/.terraformrc` `provider_installation` skeleton

In networks without registry access, configure the CLI to install providers only from a local filesystem mirror or unpacked directory. The `filesystem_mirror` source expects a registry-like directory layout (`<host>/<namespace>/<type>/<version>/<os>_<arch>/`), while `direct { exclude = ["registry.terraform.io/*/*"] }` prevents any outbound registry fallback.

```hcl
# ~/.terraformrc (or path exported via TF_CLI_CONFIG_FILE)
disable_checkpoint = true

provider_installation {
  filesystem_mirror {
    path    = "/opt/terraform-providers"
    include = ["registry.terraform.io/*/*"]
  }

  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}

plugin_cache_dir = "/opt/terraform-plugin-cache"
```

```bash
# On an internet-connected build host, populate the mirror layout
terraform providers mirror /opt/terraform-providers

# On the air-gapped runner, point at the config and initialize offline
export TF_CLI_CONFIG_FILE=/etc/terraform/terraformrc
terraform init -lockfile=readonly
```

> [!tip] Expert corner: verify checksums before shipping a mirror
> `.terraform.lock.hcl` records `zh:` SHA-256 hashes of official zip packages from signed registry metadata across platforms and opportunistically adds `h1:` hashes computed from the unpacked contents for installed platforms. Commit a lock file generated with `terraform providers lock -platform=...` so both `zh:` and `h1:` checksums are present for every target platform, then validate the mirror against it with `terraform init -lockfile=readonly`.

## 15. Troubleshooting quick links

When a command in this cheat sheet fails in production, jump straight to the matching diagnostic section rather than rereading every table.

| Symptom family | Where to look next |
|---|---|
| State lock error, backend auth, corrupted or stale state | [[DevOps/Terraform/08_Practice_And_Reference/06_Terraform_Troubleshooting_And_Incident_Runbook\|06 — Terraform troubleshooting and incident runbook]] |
| State surgery, `moved` / `import` / `removed` failures | [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift\|04 — State surgery, refactoring, import, and drift]] |
| Debug logs, provider timeouts, concurrency errors | [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting\|05 — Debugging, logging, and troubleshooting]] |
| Secrets, ephemeral values, Key Vault RBAC | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform\|01 — Secrets, Key Vault, and ephemeral Terraform]] |
| Native tests, mocks, CI gates | [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest\|02 — Static analysis, native tests, and Terratest]] |
| Air-gapped mirrors, OCI modules, modern OpenTofu features | [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu\|02 — Custom providers, alternative interfaces, and OpenTofu]] |
| Scenario drills and certification objectives | [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map\|03 — Practice exam and objective map]] |

*Table 15: Troubleshooting quick-link matrix from cheat-sheet command families to detailed notes.*

## Key takeaways

- Always pair `terraform fmt -check -recursive` with `terraform validate`, and remember that `validate` does not evaluate `validation {}` blocks or Azure API quotas.
- Replace deprecated `terraform refresh` and `terraform taint` with `terraform plan/apply -refresh-only` and `terraform apply -replace="<address>"`.
- Variable precedence runs strictly from `variable` defaults (lowest) up to `-var` / `-var-file` flags in CLI order (highest).
- `azurerm ~> 4.0` requires explicit `subscription_id` (or `ARM_SUBSCRIPTION_ID`), `resource_provider_registrations` at the provider root, `rbac_authorization_enabled` on Key Vault, and `storage_account_id` on storage containers.
- Treat state and saved plan files as secret-bearing artifacts because `sensitive = true` masks terminal display only.

## Test yourself

**1. You changed `required_providers` from `version = "~> 4.10.0"` to `version = "~> 4.14.0"`, ran `terraform init`, and Terraform still uses `4.10.2`. Why?**

> [!success]- Show solution
> `.terraform.lock.hcl` pins the exact checksum and version from the first `init`. Run `terraform init -upgrade` to resolve `4.14.x` and update the lock file, then commit `.terraform.lock.hcl`.

**2. A CI script sets `TF_VAR_location="northeurope"`, `terraform.tfvars` sets `location = "westeurope"`, and `01-override.auto.tfvars` sets `location = "germanywestcentral"`. Which region deploys?**

> [!success]- Show solution
> `germanywestcentral`. Tier 5 (`*.auto.tfvars`) overrides Tier 3 (`terraform.tfvars`) and Tier 2 (`TF_VAR_*`).

**3. Why does `terraform plan -out=dev.tf` fail on the very next command?**

> [!success]- Show solution
> Terraform treats any file ending in `.tf` in the working directory as HCL source configuration and tries to parse the binary plan file. Save plans without `.tf`, such as `-out=dev.tfplan`.

**4. During a refactor you want to drop an existing resource group from Terraform management without deleting it in Azure. What happens if you run `terraform state rm` alone?**

> [!success]- Show solution
> If the `resource "azurerm_resource_group"` block stays in `.tf` code, the next `terraform apply` tries to recreate it (or fails on name collision). Remove the block from HCL too, or remove the HCL block alongside a `removed { lifecycle { destroy = false } }` block.

**5. Your `terraform plan` creates an `azurerm_key_vault` and an `azurerm_key_vault_secret` in the same apply, and the secret creation returns `403 Forbidden`. What is the root cause?**

> [!success]- Show solution
> Creating a Key Vault does not automatically grant data-plane secret permissions to the caller, or the RBAC role assignment ran concurrently without an edge. Create an `azurerm_role_assignment` (e.g., `Key Vault Secrets Officer`) and reference it or add `depends_on` on the secret resource.

## References

1. A. B. Kahn (1962). *Topological Sorting of Large Networks.* Communications of the ACM, 5(11), 558–562. DOI: https://doi.org/10.1145/368996.369025
2. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). DOI: https://doi.org/10.1007/978-3-642-45065-5_19
3. C. Gray and D. Cheriton (1989). *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency.* ACM SOSP 1989 (SIGOPS Operating Systems Review). DOI: https://doi.org/10.1145/74851.74870
4. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. DOI: https://doi.org/10.1109/MS.2021.3119106
5. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). DOI: https://doi.org/10.1109/ICSE.2019.00033
6. S. Bhagvanthakur (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* IEEE IC2E / arXiv:2608.18173. DOI: https://doi.org/10.48550/arXiv.2608.18173
7. R. Opdebeeck et al. (2025). *An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance.* IEEE/ACM MSR 2025. DOI: https://doi.org/10.1145/3793302.3793355
8. HashiCorp. *Terraform CLI Commands Documentation.* https://developer.hashicorp.com/terraform/cli/commands
9. OpenTofu. *OpenTofu Documentation.* https://opentofu.org/docs/
10. HashiCorp. *Terraform `azurerm` Provider Documentation.* https://registry.terraform.io/providers/hashicorp/azurerm/latest

**Next chapter:** Test your mastery against every certification objective and 30 scenario questions in [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]].
