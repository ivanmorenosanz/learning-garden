---
tags: [terraform, azure, testing, tflint, trivy, checkov, terraform-test, terratest, learning]
created: 2026-12-16
updated: 2026-12-16
source:
  - "Kief Morris, Infrastructure as Code, Ch. 17, 18"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 9"
  - "Robert Hafner, Terraform in Depth, Ch. 7, 9"
  - "Robert Glenn, Terraform at Scale, Ch. 10"
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 4, 10"
  - "https://developer.hashicorp.com/terraform/language/tests"
  - "https://developer.hashicorp.com/terraform/language/tests/mocking"
  - "https://terratest.gruntwork.io/docs/"
---

# 22. Static analysis, native tests, and Terratest

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Security, testing, and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform|Secrets, Key Vault, and ephemeral Terraform]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code, compliance, and FinOps]]

**In one sentence:** Because you cannot run pure offline unit tests on cloud APIs, reliable Terraform delivery stacks fast offline static scanners, native `terraform test` suites with mock providers, and real ephemeral Azure deployments driven by `terraform test` or Terratest.

If you remember only one thing: green static checks never prove an Azure deployment works, so layer fast offline gates early to fail in seconds and run real ephemeral apply-and-destroy tests on the changes that carry cloud runtime risk.

> [!info] New to infrastructure testing?
> Think of testing a commercial airplane before passengers board. You inspect the blueprint for missing bolts (`fmt` and `validate`), check safety regulations against the design (`tflint` and `trivy`), run a flight simulator (`terraform test` with `mock_provider`), and finally fly a real test aircraft in restricted airspace before scrapping or resetting it (`terratest` in an ephemeral Azure resource group).

## 1. The Terraform test pyramid and Swiss cheese model

Traditional application teams rely on a tall pyramid with thousands of sub-millisecond unit tests at the bottom. Brikman Ch. 9 and Morris Ch. 17 explain why Terraform breaks that classic shape: declarative HCL has no business runtime of its own, because a module's entire purpose is calling Azure Resource Manager APIs.

Mocking every cloud endpoint leaves nothing meaningful to assert, so an infrastructure test pyramid has a **flatter bottom** and shifts verification upward toward real provisioned behavior. Morris pairs this adapted pyramid with the **Swiss cheese model**: every testing tool has blind spots, so you stack diverse layers until no single defect can slip straight through all of them.

```mermaid
flowchart LR
    A["Layer 1: Offline static and SCA<br/>(fmt, validate, tflint, trivy, checkov)"] --> B["Layer 2a: Native mock tests<br/>(terraform test + mock_provider)"]
    B --> C["Layer 2b: Plan and policy<br/>(terraform plan + OPA / Sentinel)"]
    C --> D["Layer 3: Ephemeral Azure apply<br/>(terraform test apply or Terratest Go)"]
    D --> E["Outcome checks + Destroy<br/>(HTTP / SDK assert + defer Destroy + Janitor)"]
```

Progressive testing puts the cheapest, fastest checks first and saves expensive cloud provisioning for commits that already passed syntax, security, and mock gates. Glenn Ch. 10 adds a practical guardrail against dogma: avoid arbitrary test-coverage percentages, encode past production incidents as regression tests, and run heavy end-to-end suites on schedules or targeted paths rather than blocking every typo fix.

## 2. Morris's five test-instance lifecycles

Whenever tests provision real Azure resources, you must decide how long those test environments live. Morris Ch. 18 catalogs five test-instance lifecycles, each trading feedback speed against configuration drift and parallel safety.

| Lifecycle pattern | How it works | Azure mapping | Trade-off |
|---|---|---|---|
| **Persistent Test Stack** | One long-lived test environment updated in place on each run | Dedicated shared test subscription or long-lived `rg-test-shared` | Fast feedback and low setup time, but testers collide and accumulated drift creates snowflakes |
| **Ephemeral Test Stack** | Created from scratch per PR or test run, asserted, then destroyed | Unique `rg-test-<run-id>` created and deleted per CI job | Clean, parallel-safe, and production-faithful, but slower and costs compute on every run |
| **Dual Persistent + Ephemeral** | Persistent stack for fast dev iteration; ephemeral stack for gated merge verification | Developer sandbox subscription plus CI per-PR ephemeral resource groups | Balances developer speed with clean merge assurance; requires maintaining both paths |
| **Periodic Stack Rebuild** | Persistent stack torn down and rebuilt from code on a schedule (e.g. weekly) | Scheduled pipeline destroys and re-applies `rg-test-shared` | Bounds drift and exposes missing dependencies without paying per-commit rebuild latency |
| **Continuous Stack Reset** | Stack destroyed and rebuilt very frequently (nightly or every pipeline) | Nightly destroy-and-apply across core platform modules | Makes hidden drift impossible to survive; demands high rebuild automation |

Notice how Morris also frames **testing in production**: some failure modes—real customer traffic patterns, full regional quotas, and live downstream integrations—cannot be reproduced in a test subscription. Deliberate production testing uses canary releases, dark launches, and synthetic health checks with bounded blast radius, rather than treating your first real apply as the test.

## 3. Layer 1: Static analysis and security scanning

Offline static analysis and **static code analysis (SCA)** inspect `.tf` files in seconds without Azure credentials or state access. Run these gates locally via pre-commit hooks or a `Makefile` and enforce them in CI before any runner touches an Azure subscription.

| Tool | What it checks | Typical CI command | Critical blind spot |
|---|---|---|---|
| **`terraform fmt`** | Canonical HCL formatting and indentation | `terraform fmt -check -recursive -diff` | Cosmetic only; `-recursive` is off by default |
| **`terraform validate`** | HCL syntax, block structure, type consistency, internal refs | `terraform init -backend=false && terraform validate` | Skips `validation {}` blocks on variables and makes zero Azure API calls |
| **TFLint** | Cloud-specific rules (`azurerm` VM sizes, regions, naming, deprecated args) | `tflint --init && tflint --recursive` | Rulesets lag brand-new Azure API releases; review `--fix` changes carefully |
| **Trivy** | Misconfigurations, hardcoded secrets, and IaC security (replaced archived `tfsec`) | `trivy config --severity HIGH,CRITICAL .` | Evaluates declared HCL/plan rules without runtime Azure RBAC context |
| **Checkov** | Graph-based cross-resource security policies and compliance checks | `checkov -d . --framework terraform` | Graph checks inspect only one root module at a time |

Configure TFLint with the `azurerm` plugin in `.tflint.hcl` so invalid Azure SKUs and regions fail on your laptop instead of ten minutes into an apply:

```hcl
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "azurerm" {
  enabled = true
  version = "0.27.0"
  source  = "github.com/terraform-linters/tflint-ruleset-azurerm"
}
```

Watch two major traps across static scanners that both Glenn Ch. 10 and Hafner Ch. 7 warn about:

1. **The `terraform validate` trap (Glenn p. 439):** `terraform validate` confirms syntax and internal references, yet it **does not evaluate `validation {}` blocks** inside `variable` definitions because variable values are supplied at plan time. Never treat `validate` as policy or input enforcement.
2. **The Checkov single-root graph caveat (Glenn p. 431):** Checkov's strength is building a resource graph to catch relationships (for example, whether a storage account or Key Vault links to a Private Endpoint). However, that graph spans **only one root module**, so splitting networking and workloads across layered Azure states defeats cross-root graph checks unless you pair Checkov with plan-time or Azure Policy checks.

When a finding is an intentional architectural exception, document the justification inline rather than silencing the entire scanner. Both Trivy (`#trivy:ignore:AVD-AZU-0011` with an inline comment or `.trivyignore`) and Checkov (`#checkov:skip=CKV_AZURE_59:Behind Application Gateway WAF`) enforce or encourage explicit reason strings so reviewers can audit every relaxation.

**Bad:** You disable Checkov and Trivy globally in CI because a single legacy module triggers false positives, and you assume `terraform validate` enforces all variable validation rules.

**Good:** You run `fmt -check -recursive`, `validate`, `tflint`, and one primary SCA scanner (`trivy` or `checkov`) in CI, fail on unapproved `HIGH`/`CRITICAL` findings, and require documented inline skip reasons reviewed in PRs.

## 4. Layer 2: Native `terraform test` and mock providers

Since version **1.6**, Terraform and OpenTofu ship a native HCL test runner invoked with `terraform test` (or `tofu test`). Since version **1.7**, the framework also supports **mock providers**, letting you unit-test module logic, conditionals, naming, and custom `validation {}` or `precondition` rules in under a second with zero Azure credentials.

Test files live alongside the module under `tests/` and end in `*.tftest.hcl`. Each `run` block executes either `command = plan` or `command = apply` (the default) and evaluates `assert` blocks directly against any module output, resource attribute, data source, or local value by address.

Hafner Ch. 9.4 highlights why this direct address access beats external test frameworks for module logic: you never have to plumb temporary `output` blocks just to inspect an internal resource property. However, `command = plan` carries one classic trap: if your assertion reads an attribute whose value is unknown until Azure creates the resource (such as an auto-generated endpoint or ID), Terraform fails with `Unknown condition value`.

To test logic and defaults without calling Azure, declare `mock_provider "azurerm" {}` (supported in 1.7+). A bare `mock_provider` returns zero-value defaults by type (`0`, `false`, `""`, `{}`, `[]`), which you customize in three ways:

1. **Inline defaults (`mock_resource` / `mock_data`):** Supply realistic fake Azure attributes across all runs in the file.
2. **Reusable mock libraries (`*.tfmock.hcl`):** Place shared mock blocks inside a directory and load them with `mock_provider "azurerm" { source = "./tests/mocks" }`, remembering that `source` must point to a **directory**, not an individual file.
3. **Instance-scoped overrides (`override_resource`, `override_data`, `override_module`):** Override specific target addresses at file top level (every run) or inside a single `run` block (only that run) to simulate edge cases such as disabled public access or specific tenant IDs.

```hcl
# tests/mocks/azurerm.tfmock.hcl
mock_data "azurerm_client_config" {
  defaults = {
    tenant_id       = "00000000-0000-0000-0000-000000000000"
    subscription_id = "11111111-1111-1111-1111-111111111111"
    object_id       = "22222222-2222-2222-2222-222222222222"
  }
}

mock_resource "azurerm_key_vault" {
  defaults = {
    id        = "/subscriptions/11111111-1111-1111-1111-111111111111/resourceGroups/rg-test/providers/Microsoft.KeyVault/vaults/kv-test-01"
    vault_uri = "https://kv-test-01.vault.azure.net/"
  }
}
```

```hcl
# tests/key_vault_unit.tftest.hcl
mock_provider "azurerm" {
  source = "./tests/mocks"
}

variables {
  location            = "westeurope"
  resource_group_name = "rg-app-test-euwe"
  key_vault_name      = "kv-app-test-euwe-01"
}

run "enforces_secure_defaults" {
  command = plan

  assert {
    condition     = azurerm_key_vault.prod.rbac_authorization_enabled == true
    error_message = "Key Vault must enforce Azure RBAC authorization by default."
  }

  assert {
    condition     = azurerm_key_vault.prod.purge_protection_enabled == true
    error_message = "Key Vault must enable purge protection by default."
  }

  assert {
    condition     = azurerm_key_vault.prod.public_network_access_enabled == false
    error_message = "Key Vault must disable public network access by default."
  }
}

run "rejects_oversized_vault_name" {
  command = plan

  variables {
    key_vault_name = "kv-this-key-vault-name-exceeds-twenty-four-chars"
  }

  expect_failures = [
    var.key_vault_name,
  ]
}

run "overrides_single_tenant_edge_case" {
  command = plan

  override_data {
    target = data.azurerm_client_config.current
    values = {
      tenant_id = "99999999-9999-9999-9999-999999999999"
    }
  }

  assert {
    condition     = azurerm_key_vault.prod.tenant_id == "99999999-9999-9999-9999-999999999999"
    error_message = "Key Vault must inherit the overridden tenant_id for this run."
  }
}
```

> [!warning] Production trap
> Mock tests catch logic errors in milliseconds, but mocks drift from real Azure provider behavior whenever `azurerm` changes schema rules or API validation. Never replace real integration applies with mocks alone, and watch out for `prevent_destroy = true` on resources inside real `command = apply` tests, because `terraform test` automatically destroys its ephemeral test state at the end of a run and will error on cleanup (Glenn Ch. 10).

Because the native test runner is baked into the CLI binary itself, `terraform test` introduces **version coupling** (Hafner Ch. 9.4): a Terraform 1.6 runner cannot parse `mock_provider` (1.7+), and Terraform 1.5 cannot run `terraform test` at all. Pin versions with `tenv` (`.terraform-version` and `.opentofu-version`), and configure a CI matrix across `{terraform, opentofu}` and target versions—using `-filter` or per-directory jobs for parallelism because `terraform test` executes test runs serially inside one invocation:

```yaml
strategy:
  fail-fast: false
  matrix:
    include:
      - tool: tf
        cli: terraform
        version: "1.11.2"
      - tool: tofu
        cli: tofu
        version: "1.9.0"

steps:
  - uses: actions/checkout@v4
  - uses: tofuutils/tenv-action@v1
  - run: |
      tenv ${{ matrix.tool }} install ${{ matrix.version }}
      tenv ${{ matrix.tool }} use ${{ matrix.version }}
      ${{ matrix.cli }} fmt -check -recursive
      ${{ matrix.cli }} init -backend=false
      ${{ matrix.cli }} validate
      ${{ matrix.cli }} test
```

## 5. Layer 3: Real integration tests with Terratest (Go)

Mock tests and plan previews cannot prove that Azure accepts your SKU in `westeurope`, that your network security group (NSG) rules allow health probes, or that your Function App actually responds with HTTP 200. For full integration and outcome verification—especially across older Terraform versions or complex multi-step workflows—use **Terratest**, Gruntwork's Go testing library taught in Brikman Ch. 9.

Brikman breaks Terratest down into a repeatable **five-step pattern**:

1. Keep modules small and standalone.
2. Create an easy-to-deploy example configuration in `examples/<name>/`.
3. Call `terraform.InitAndApply` in Go against an isolated sandbox subscription.
4. Validate real cloud behavior using `modules/azure` Go SDK helpers, HTTP requests, or database queries.
5. Guarantee cleanup with `defer terraform.Destroy(t, terraformOptions)` so resources are torn down even when an assertion panics or fails.

```go
package test

import (
	"os"
	"strings"
	"testing"

	"github.com/gruntwork-io/terratest/modules/azure"
	"github.com/gruntwork-io/terratest/modules/random"
	"github.com/gruntwork-io/terratest/modules/terraform"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestKeyVaultModuleIntegration(t *testing.T) {
	t.Parallel()

	subscriptionID := os.Getenv("ARM_SUBSCRIPTION_ID")
	require.NotEmpty(t, subscriptionID, "ARM_SUBSCRIPTION_ID must be set")

	uniqueID := strings.ToLower(random.UniqueId())
	rgName := "rg-terratest-" + uniqueID
	kvName := "kvtt" + uniqueID

	terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
		TerraformDir: "../examples/key-vault",
		Vars: map[string]interface{}{
			"resource_group_name": rgName,
			"key_vault_name":      kvName,
			"location":            "westeurope",
		},
	})

	defer terraform.Destroy(t, terraformOptions)
	terraform.InitAndApply(t, terraformOptions)

	outputVaultName := terraform.Output(t, terraformOptions, "key_vault_name")
	assert.Equal(t, kvName, outputVaultName)

	exists := azure.ResourceGroupExists(t, rgName, subscriptionID)
	assert.True(t, exists, "Expected test resource group to exist in Azure")
}
```

Run Go tests with an explicit timeout (`go test -v -timeout 30m ./...`) because Go's default 10-minute test timeout kills slow Azure deployments mid-apply and skips `defer` cleanup. Wrap `terraform.Options` with `terraform.WithDefaultRetryableErrors` and Terratest's `retry` package so transient Azure Resource Manager throttling or RBAC propagation delays do not flake CI.

> [!tip] Expert corner
> Even with `defer terraform.Destroy`, canceled CI jobs or network drops will occasionally strand test resource groups. Tag every test resource group with `created_by = "terratest"` and a `created_at` timestamp, enforce subscription budget alerts, and run a nightly **orphan janitor** (via Azure CLI or PowerShell runbook) that deletes any `rg-terratest-*` resource group older than four hours.

```bash
# Scheduled orphan janitor sweep in an isolated test subscription
cutoff=$(date -u -d "4 hours ago" +"%Y-%m-%dT%H:%M:%SZ")
for rg in $(az group list --tag created_by=terratest --query "[?tags.created_at != null && tags.created_at < '$cutoff'].name" -o tsv); do
  az group delete --name "$rg" --yes --no-wait
done
```

## 6. Choosing the right test layer

Use each test layer for the specific risk it eliminates rather than trying to make one tool do everything.

| Dimension | Layer 1: Static and SCA (`fmt`, `validate`, `tflint`, `trivy`, `checkov`) | Layer 2: Native `terraform test` (Plan + `mock_provider`) | Layer 2/3: Native `terraform test` (`command = apply`) | Layer 3: Terratest (Go) |
|---|---|---|---|---|
| **Speed** | Seconds | Sub-second to seconds | Minutes (real Azure APIs) | Minutes to tens of minutes |
| **Azure credentials needed** | No | No | Yes (isolated sandbox) | Yes (isolated sandbox) |
| **Language** | CLI / YAML / Rego | HCL (`*.tftest.hcl`) | HCL (`*.tftest.hcl`) | Go (`*_test.go`) |
| **Access to internals** | Abstract syntax tree (AST) / single-root graph | Any resource, local, data, output | Any resource, local, data, output | Root `outputs` + Go SDK / HTTP |
| **Proves real Azure behavior** | No | No (mocks can drift) | Yes (state + Azure assertions) | Yes (full HTTP, SSH, SDK, retry) |
| **TF version coupling** | None | TF/OpenTofu 1.7+ for mocks | TF/OpenTofu 1.6+ | None (wraps any CLI binary) |
| **Best fit** | Every commit and PR | Fast module logic, conditionals, `validation {}` | Greenfield HCL modules without Go teams | Complex integration, HTTP/DB outcome tests, multi-version estates |

## Key takeaways

- Declarative Terraform cannot be pure-unit-tested offline; combine Morris's flatter-bottomed test pyramid with the Swiss cheese model so static, mock, plan, and real apply layers cover each other's gaps.
- Choose a test-instance lifecycle deliberately: persistent sandboxes maximize speed, ephemeral `rg-test-<id>` stacks guarantee isolation, and periodic or continuous rebuilds prevent drift.
- Run `terraform fmt -check -recursive`, `terraform validate`, `tflint` (with `tflint-ruleset-azurerm`), and an SCA scanner (`trivy` or `checkov`) on every PR, while remembering that `validate` skips variable `validation {}` blocks and Checkov's graph stops at one root module.
- Use native `terraform test` (`*.tftest.hcl`) with `mock_provider "azurerm"` and `*.tfmock.hcl` files to verify HCL logic, defaults, and `expect_failures` in under a second, and test across a `{terraform, opentofu}` CI matrix.
- Use Terratest in Go for real integration and outcome testing with unique resource group names, `t.Parallel()`, retry handling, `defer terraform.Destroy`, and an explicit `-timeout` flag.
- Pair ephemeral integration tests with scheduled **orphan janitors** and subscription budget alerts so failed or canceled test runs never leave billing snowflakes behind.

## Test yourself

1. A colleague removes `tflint` and `terraform test` from CI, arguing that `terraform validate` already validates variable constraints and Azure resource configurations. What two mistakes are they making?
   ✅ **Answer:** First, `terraform validate` skips `validation {}` blocks on input variables because values are supplied at plan time. Second, `validate` makes zero Azure API calls and cannot detect invalid Azure SKUs, regions, or runtime failures caught by TFLint or real applies.
2. You enable Checkov in a multi-state Azure landing zone where `01-networking/` creates a Private Endpoint subnet and `02-keyvault/` creates the Key Vault. Why might Checkov still miss a cross-component relationship check?
   ✅ **Answer:** As Glenn Ch. 10 warns, Checkov builds its resource graph only within a single root module. Relationships spanning separate states and root modules sit outside that single graph and need plan-level or Azure Policy enforcement.
3. In a `*.tftest.hcl` file with `command = plan`, an assertion checks `azurerm_storage_account.this.primary_blob_endpoint`. Why does Terraform fail with `Unknown condition value`?
   ✅ **Answer:** `primary_blob_endpoint` is computed by Azure only after resource creation, so it is unknown during `plan`. Use `command = apply` for computed outputs, or supply deterministic mock values with `mock_provider` (1.7+).
4. You want to share standard Azure mock data across twelve test files using `mock_provider "azurerm" { source = "./tests/mocks/azurerm.tfmock.hcl" }`, and Terraform errors on `source`. How do you fix it?
   ✅ **Answer:** Point `source` to the directory (`source = "./tests/mocks"`), not an individual `.tfmock.hcl` file. Terraform loads every mock file inside the specified directory.
5. Why should every Go Terratest command pass `-timeout 30m` (or another explicit duration) and tag created resource groups for a scheduled janitor?
   ✅ **Answer:** Go's default 10-minute test timeout aborts slower Azure deployments before `defer terraform.Destroy` can run, and canceled CI jobs also leak resources. An explicit timeout plus an automated janitor deleting old `rg-terratest-*` groups prevents orphaned billing snowflakes.
6. When should you pick native `terraform test` with `mock_provider` over Terratest, and when does Terratest still win?
   ✅ **Answer:** Choose native `terraform test` for greenfield Terraform/OpenTofu 1.7+ modules where you want sub-second HCL logic tests and direct access to internal locals and resources without Go code. Keep or choose Terratest when supporting older Terraform versions or running complex outcome checks (HTTP probes, database queries, multi-step retries) in Go.

**Next chapter:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code, compliance, and FinOps]] moves from testing individual modules to enforcing organization-wide security, regulatory, and cost guardrails over every plan before apply runs.
