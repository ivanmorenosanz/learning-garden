---
tags: [terraform, opentofu, testing, tftest, mocking, mocking-providers, drift-detection, continuous-validation, ci-cd, devops, learning, theme-6]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed. (testing and CI chapters)"
  - "Robert Hafner, Terraform in Depth, Ch. 9-10 (terraform test, mocking, and drift)"
  - "Robert Glenn, Terraform at Scale, Ch. 10-12 (validation at enterprise scale and drift operations)"
  - "M. Chiari, M. De Pascalis, and M. Pradella (2022). Static Analysis of Infrastructure as Code: A Survey. IEEE ICSA-C 2022. https://doi.org/10.1109/ICSA-C54293.2022.00049"
  - "P. R. R. Konala, V. Kumar, and D. Bainbridge (2023). SoK: Static Configuration Analysis in Infrastructure as Code Scripts. IEEE CSR 2023. https://doi.org/10.1109/CSR57506.2023.10224925"
  - "R. Opdebeeck, A. Zerouali, and C. De Roover (2023). Control and Data Flow in Security Smell Detection for Infrastructure as Code: Is It Worth the Effort? IEEE/ACM MSR 2023. https://doi.org/10.1109/MSR59073.2023.00079"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). Testing Idempotence for Infrastructure as Code. ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19"
  - "S. Bhagvanthakur (2026). Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection. arXiv:2608.18173. https://arxiv.org/abs/2608.18173"
  - "HashiCorp Terraform test documentation: https://developer.hashicorp.com/terraform/language/tests"
  - "OpenTofu test documentation: https://opentofu.org/docs/language/tests/"
---

# 06. Advanced terraform test, mocking, overrides, continuous validation, and drift operations

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Theme 6 — Security, Testing and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/05_HCP_Terraform_And_TACOS_Platforms|05 — HCP Terraform and TACOS platforms]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/07_Air_Gapped_Supply_Chain_Security_Mirrors_And_Plugin_Caching|07 — Air-gapped supply-chain security, mirrors, and plugin caching]]

> [!abstract] Abstract
> Native `terraform test` (Terraform 1.6+ and OpenTofu 1.6+) turns a configuration into a testable unit whose plans and applies can be exercised without cloud credentials by substituting providers with `mock_provider` and by surgically overriding resources with `override_resource`, `override_data`, and `override_module` [7], [8]. Static configuration analysis and control-flow-sensitive smell detection argue that many infrastructure defects are visible before apply, yet they cannot evaluate the dynamic outputs, for-each graph expansions, and provider contracts that only a real plan or apply exercises [1], [2], [3]. Post-deployment, idempotence testing establishes that repeated applies should converge to a fixed point [4], while a drift-severity taxonomy separates benign tag noise from security-critical divergence such as open network rules or disabled encryption [5]. This chapter dissects the complete `.tftest.hcl` grammar, negative testing through `expect_failures`, state sharing via `state_key`, parallel execution in Terraform 1.12+, reusable `.tfmock.hcl` libraries, and scheduled drift pipelines using `terraform plan -refresh-only -detailed-exitcode`. The thesis is that native tests with provider mocks plus severity-classified drift detection yield fast, deterministic, credential-free validation that defeats alert fatigue.

**In one sentence:** Modern Terraform testing combines credential-free unit tests through `mock_provider` and surgical overrides with scheduled `check` blocks and severity-classified drift plans, so every plan claim is verified before merge and every runtime divergence is triaged by risk rather than by raw noise.

If you remember only one thing: a test that needs a real cloud subscription is an integration test, not a unit test — `mock_provider` and `override_resource` let you assert every output, `for_each` key, and validation failure in milliseconds with zero cost.

> [!info] New to Terraform testing?
> Think of a Terraform configuration as an electronic circuit board. Static analysis checks the schematic for missing fuses, `terraform validate` checks the symbols are legal, `terraform plan` simulates power flow, and `terraform apply` actually plugs it into the wall. Native `terraform test` gives you a bench power supply with programmable fake components (`mock_provider`), so you can probe the board in isolation before connecting real voltage.

## 1. Why native testing exists and where it sits in the verification stack

Infrastructure code differs from general-purpose code in two ways that make conventional testing awkward: the `plan` phase already executes expression evaluation, `for_each` expansion, and provider schema validation, while the `apply` phase mutates shared, billed, stateful cloud resources. A systematic survey of static analysis for IaC shows that most existing tools operate on syntax and data-flow graphs without evaluating provider semantics [1], and an SoK of static configuration analysis confirms that cross-resource semantics are largely out of reach for purely static analyzers [2]. Control- and data-flow-sensitive smell detectors improve precision but still cannot execute HCL functions such as `jsonencode` or `cidrsubnet` against real values [3].

Native `terraform test` fills the gap between static analysis and expensive integration environments, and operational guidance for production Terraform recommends keeping fast credential-free checks in the pull-request loop [6]. A `.tftest.hcl` file can run `command = plan` against mocked providers to prove that a module produces the expected resource attributes, and `command = apply` against mocked providers to prove that outputs derived from provider-computed attributes are wired correctly. Because provider responses under mocks are deterministic, tests are reproducible and runnable inside hermetic CI runners without OIDC federation or subscription access.

*Table 1: Verification layers from cheapest to most authoritative*

| Layer | Executes expressions | Needs credentials | Cost | Primary defect class caught |
|---|---|---|---|---|
| `terraform fmt -check` | No | No | Near zero | Formatting and diffs |
| `terraform validate` | Type-check only | No | Seconds | Invalid schema, bad variable types |
| `terraform test` (`plan`) | Yes, mocked | No | Seconds | Logic errors, bad defaults, output wiring |
| `terraform test` (`apply`) | Yes, mocked | No | Seconds | Computed attribute propagation, `for_each` keys |
| Real `plan` / `apply` | Yes, live | Yes | Minutes, billed | Provider contract drift, quota limits |
| Scheduled `check` blocks | Runtime API probes | Yes (read-only) | Low | TLS expiry, endpoint health after apply |

The first four layers belong in pull-request CI; the final two belong in scheduled operations and guarded environments. Hummer et al. established that infrastructure must converge to an idempotent fixed point under repeated execution [4], which translates into asserting that a second plan after a mocked apply is empty.

## 2. Anatomy of a `.tftest.hcl` file

A test file is a set of top-level declarations executed in document order. The parser recognizes the optional `test` block plus `variables`, `provider`, `run`, `mock_provider`, and the `override_resource`, `override_data`, and `override_module` blocks; OpenTofu supports the same surface with its own version cadence. JSON equivalents (`.tftest.json`, `.tfmock.json`) mirror the structure for machine-generated suites.

`variables` declares input values for every `run` unless overridden per run. `provider` configures a provider instance, and `mock_provider` replaces a provider with generated fake data. Each `run` block is the atomic unit, specifying a `command`, optional `module { source = "./modules/..." }`, variables, `assert` blocks, `expect_failures`, and state behavior. A `run` defaults to `command = apply`; set `command = plan` when you only need a fast, read-only check, and use `command = apply` against in-memory mocked state so computed attributes materialize for downstream outputs.

```hcl
# tests/sendmail.tftest.hcl
variables {
  resource_group_name = "rg-smtp-test"
  location            = "westeurope"
  allowed_cidrs       = ["10.10.0.0/24"]
}

run "creates_public_ip_only_when_enabled" {
  command = plan
  variables { public_ip_enabled = true }
  assert {
    condition     = length(azurerm_public_ip.smtp) == 1
    error_message = "Public IP must be created when public_ip_enabled is true."
  }
}
```

The plan-mode run proves conditional resource creation; provider-computed attributes need apply.

An `assert` block requires `condition == true`; otherwise Terraform reports `error_message` and marks the run failed. Attribute values that depend on provider-generated IDs are `(known after apply)` during `plan`, so asserting on them requires `command = apply` with a mocked provider. `module { source = ... }` lets a test exercise a child module directly, and per-run `variables` enable table-testing multiple environment shapes from one file.

> [!warning] Production / Exam trap
> A `run` with `command = plan` cannot assert on attributes computed at apply time, such as `id`, `default_hostname`, or `principal_id`. Switch that run to `command = apply` under a mock provider rather than weakening the assertion to something trivial.

## 3. Negative testing with `expect_failures`

Every guard in production HCL should have a failing test. `validation` on variables, `precondition` and `postcondition` on resources and data sources, and `check` blocks all raise failures that `expect_failures` can assert via block references such as `var.allowed_cidrs` or `aws_instance.web`. The run passes only if those specific blocks fail. If a reviewer weakens a `validation` rule to accept `0.0.0.0/0`, the negative test stops passing and surfaces the regression at the pull-request gate.

```hcl
run "rejects_world_open_cidr" {
  command = plan
  variables { allowed_cidrs = ["0.0.0.0/0"] }
  expect_failures = [var.allowed_cidrs]
}

run "rejects_single_environment_in_prod" {
  command = plan
  variables {
    environment    = "prod"
    instance_count = 1
  }
  expect_failures = [aws_autoscaling_group.app]
}
```

*Table 2: Guard types and how to test each with `expect_failures`*

| Guard construct | Location | Expected reference form | Typical policy enforced |
|---|---|---|---|
| `validation` | `variable` block | `var.name` | CIDR range, naming, enumeration |
| `precondition` | `resource` / `data` / `output` | `resource_type.name` | Environment invariants, encryption required |
| `postcondition` | `resource` / `data` | `resource_type.name` | Provider result sanity, non-empty output |
| `check` | Top-level or resource-scoped | `check.name` | Runtime or policy assertion, non-blocking by default |

Common mistakes include expecting failure on a resource that reports the error from a nested module output, or listing a block that never evaluates because a conditional branch was never entered. Test the branch that activates the guard, not the disabled branch. A `check` never blocks a plan or apply by default, which makes it suitable for continuous validation; model hard gates as `precondition` blocks instead.

> [!question]- Think first: You wrote `expect_failures = [aws_security_group.web]` for a precondition that lives on an `aws_vpc_security_group_ingress_rule` resource. Why does the test fail to recognize the expected failure?
> **Solution:** The failure is attached to the resource that owns the `precondition`, not the security group it references. Point `expect_failures` at `aws_vpc_security_group_ingress_rule.rule`, because Terraform matches the failing block address, not graph neighbors.

## 4. State sharing across runs with `state_key`

By default each `run` starts from isolated state, which is ideal for independent proofs but prevents two-step workflows. `state_key` opts runs into a named state bucket that persists across `run` blocks in the same file, so the second run plans on top of resources created by the first. This tests that a module is idempotent or that adding a CIDR rule produces a targeted change rather than a replacement [4].

```hcl
run "initial_network" {
  command   = apply
  state_key = "network"
  module { source = "./modules/virtual-network" }
  variables { address_space = ["10.20.0.0/16"], subnets = { app = "10.20.1.0/24" } }
}

run "second_plan_uses_existing_state" {
  command   = plan
  state_key = "network"
  module { source = "./modules/virtual-network" }
  variables { address_space = ["10.20.0.0/16"], subnets = { app = "10.20.1.0/24" } }
  assert {
    condition     = azurerm_virtual_network.this.address_space[0] == "10.20.0.0/16"
    error_message = "Planned address space must remain stable across the second run."
  }
}
```

Native `terraform test` has no built-in plan-change counter, so the second run above proves stable attribute values rather than an empty diff directly; enforce zero-diff idempotence with `terraform plan -detailed-exitcode` after a test apply or with Terratest's `plan` check.

## 5. Mocking providers and surgical overrides

Real provider calls are the enemy of fast, hermetic tests. `mock_provider` replaces a provider with an in-memory implementation that synthesizes type-appropriate defaults for every computed attribute, so `command = apply` succeeds instantly. `mock_resource` and `mock_data` inside `mock_provider` set stable defaults for a type, while `override_resource`, `override_data`, and `override_module` surgically replace one address or module for one run.

```hcl
mock_provider "azurerm" {
  mock_resource "azurerm_linux_web_app" {
    defaults = {
      id                   = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-test/providers/Microsoft.Web/sites/app-demo"
      default_hostname     = "app-demo.azurewebsites.net"
      outbound_ip_addresses = "203.0.113.10,203.0.113.11"
    }
  }
  mock_data "azurerm_client_config" {
    defaults = {
      tenant_id       = "11111111-1111-1111-1111-111111111111"
      subscription_id = "00000000-0000-0000-0000-000000000000"
    }
  }
}
```

```hcl
run "output_uses_primary_outbound_ip" {
  command = apply
  override_data {
    target = data.azurerm_client_config.current
    values = {
      tenant_id       = "11111111-1111-1111-1111-111111111111"
      subscription_id = "00000000-0000-0000-0000-000000000000"
    }
  }
  override_resource {
    target = azurerm_linux_web_app.api
    values = {
      default_hostname      = "api-prod.azurewebsites.net"
      outbound_ip_addresses = "203.0.113.10,203.0.113.11"
    }
  }
  assert {
    condition     = output.primary_outbound_ip == "203.0.113.10"
    error_message = "Output must select the first outbound IP."
  }
}

run "stub_expensive_dns_module" {
  command = plan
  override_module {
    target = module.private_dns_zone
    outputs = {
      zone_id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-test/providers/Microsoft.Network/privateDnsZones/example.internal"
    }
  }
  assert {
    condition     = output.dns_zone_id == "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-test/providers/Microsoft.Network/privateDnsZones/example.internal"
    error_message = "Root module must expose the stubbed DNS zone id."
  }
}
```

All override blocks take an unlabeled `target` attribute pointing at the resource, data source, or module address; `override_resource` and `override_data` supply `values`, while `override_module` supplies `outputs`. `override_during = plan` or `apply` chooses when mocks are active in Terraform 1.11+. Reusable mock definitions live in `.tfmock.hcl` files containing bare `mock_resource` and `mock_data` blocks, loaded through the directory path in `source` on `mock_provider`, avoiding copy-paste across suites.

```hcl
# tests/mocks/azure/data.tfmock.hcl
mock_resource "azurerm_resource_group" {
  defaults = {
    id       = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-mock"
    location = "westeurope"
  }
}
```

```hcl
# tests/storage.tftest.hcl
mock_provider "azurerm" { source = "./tests/mocks/azure" }
```

*Mocking primitives — `mock_provider` covers a whole provider, `mock_resource` and `mock_data` cover one type, `override_resource`, `override_data`, and `override_module` cover one address or module, and `.tfmock.hcl` with `source` shares fakes across files; none require credentials or cost.*

> [!tip] Expert corner
> Prefer `override_resource` over a giant `mock_provider` block when a test needs one specific value. The override fails loudly if the target address is renamed, whereas broad `mock_resource` defaults silently continue returning stale values for a resource type the module no longer creates.

## 6. Parallel test execution in Terraform 1.12+

Terraform 1.6 through 1.11 ran `run` blocks sequentially within a file. Terraform 1.12 introduced opt-in parallel execution through the `test { parallel = true }` block or per-run `parallel = true`; current CLI releases also expose `-run-parallelism=<n>` for concurrent run blocks and `-parallelism=<n>` for operations within one plan or apply. OpenTofu introduced its own parallel test semantics across 1.8–1.10, so pin the tool version matching the syntax you rely on.

```hcl
# tests/parallel.tftest.hcl
test {
  parallel = true
}

mock_provider "aws" {}

run "environment_dev" {
  command   = plan
  state_key = "dev"
  variables {
    environment    = "dev"
    instance_count = 1
  }
  assert {
    condition     = aws_instance.app.instance_type == "t3.micro"
    error_message = "Dev must use t3.micro."
  }
}

run "environment_prod" {
  command   = plan
  state_key = "prod"
  variables {
    environment    = "prod"
    instance_count = 3
  }
  assert {
    condition     = aws_instance.app.instance_type == "m6i.large"
    error_message = "Prod must use m6i.large."
  }
}
```

Runs in a parallel file must not share state or filesystem side effects.

Parallelism is safe only when runs are independent. Runs sharing a `state_key`, relying on `local-exec` side effects, or writing the same temporary directory can race, producing flaky failures. Keep parallel `true` for wide table tests that are pure plans, and keep idempotence runs sequential.

```mermaid
sequenceDiagram
    participant CLI as "terraform test CLI"
    participant Core as "Terraform core"
    participant Mock as "mock_provider (in-memory)"
    participant Over as "override_resource / override_data"
    participant Mod as "Configuration under test"
    CLI->>Core: Load .tftest.hcl and run block
    Core->>Mod: Evaluate variables and expressions
    Mod->>Core: Request provider schema and planned attributes
    Core->>Mock: Configure fake provider (no network)
    Mock-->>Core: Deterministic default values
    Core->>Over: Apply address-specific overrides
    Over-->>Core: Exact values for target resources
    Core-->>CLI: Evaluate assert conditions
    CLI->>CLI: Report pass or failure with error_message
```

*Figure 1: Resolution order during a mocked test run — fake defaults come from the mock provider, then address-specific overrides replace values before assertions run.*

> [!question]- Think first: A test file sets `state_key = "shared"` on two runs and adds `test { parallel = true }` at the top. What fails first?
> **Solution:** Runs sharing a state file are not eligible for parallel execution, so the shared state forces serialization; if the runs instead target separate resources while sharing one `state_key`, concurrent writes still race. Give each run a distinct `state_key` or remove `parallel = true` from runs that must share state.

## 7. Continuous validation with scheduled check blocks

`check` blocks express assertions evaluated during ordinary plans and applies, including `-refresh-only` runs that exercise them against current remote data. Unlike preconditions, a failing `check` produces a warning rather than aborting the operation, making it suitable for monitoring production without blocking emergency changes.

```hcl
data "tls_certificate" "api" { url = "https://api.example.com" }
check "tls_certificate_expiry" {
  assert {
    condition     = dateadd(data.tls_certificate.api.certificates[0].not_after, 30 * 24, "h") > timestamp()
    error_message = "The API certificate expires in less than 30 days."
  }
}
check "api_is_healthy" {
  data "http" "health" { url = "https://api.example.com/healthz" }
  assert {
    condition     = data.http.health.status_code == 200
    error_message = "Health endpoint returned ${data.http.health.status_code}."
  }
}
```

Scoped data sources inside a `check` refresh on every plan but never mutate infrastructure. Pair `check` blocks with a scheduled `terraform plan -refresh-only -detailed-exitcode`; the `-refresh-only` flag refreshes state and evaluates checks without proposing writes, and `-detailed-exitcode` returns `2` when the plan is non-empty.

*Table 3: Exit codes for `terraform plan -detailed-exitcode`*

| Exit code | Meaning | Operational interpretation |
|---|---|---|
| `0` | Succeeded, no changes | State matches remote reality and no check failures |
| `1` | Error | Configuration, provider, auth, or state failure; investigate immediately |
| `2` | Succeeded, changes present | Drift or pending change; classify severity before paging |
| Other | Signal or crash | Runner or OOM failure; retry and inspect infrastructure |

Because `-detailed-exitcode` reports only whether the plan is non-empty, a tag edit returns the same exit code `2` as a disabled encryption setting. That ambiguity is the raw material of alert fatigue and motivates severity classification.

## 8. Severity-classified drift triage

Bhagvanthakur's `tfdrift` demonstrates that treating every drift event equally produces unmanageable noise; a severity taxonomy that classifies drift by risk allows responders to page only on security-critical divergence while keeping benign changes in a dashboard backlog [5]. The taxonomy separates informational drift such as provider-added tags from configuration drift on mutable attributes and from security-critical drift such as newly opened network ports, disabled encryption, altered IAM policies, or removed logging.

```mermaid
flowchart TD
    A["Scheduled cron (every 6h)"] --> B["terraform plan -refresh-only -detailed-exitcode"]
    B --> C{"Exit code"}
    C -- "0" --> D["Record clean baseline"]
    C -- "1" --> E["Page platform on-call (error)"]
    C -- "2" --> F["Parse plan JSON (terraform show -json)"]
    F --> G["Classify changed attributes"]
    G --> H{"Security-critical change?"}
    H -- "Yes (SG/NSG, IAM, encryption, logging)" --> I["P1 ticket and page owner"]
    H -- "No (tags, metadata, comments)" --> J["P4 backlog item or auto-tag sync"]
    F --> K["Capture drift snapshot and diff"]
    K --> L["Store evidence for audit"]
```

*Figure 2: Drift classification pipeline from scheduled plan to severity-routed action.*

```python
# drift_classify.py — minimal severity classifier over plan JSON
SECURITY_CRITICAL = {
    ("azurerm_network_security_rule", "destination_address_prefix"),
    ("azurerm_network_security_rule", "access"),
    ("azurerm_key_vault", "public_network_access_enabled"),
    ("azurerm_role_assignment", "role_definition_id"),
    ("azurerm_storage_account", "enable_https_traffic_only"),
}
BENIGN = {"tags", "display_name", "description", "comments"}
def classify(rt, attr):
    return "P1" if (rt, attr) in SECURITY_CRITICAL else "P4" if attr in BENIGN else "P2"
```

Network security rules opening `0.0.0.0/0`, encryption toggles, public network exposure, role assignments, and diagnostic settings belong in the highest tier. Tags, display names, and provider-added annotations belong in the lowest; everything else defaults to medium, which opens a same-day ticket without paging.

> [!warning] Production / Exam trap
> Running a scheduled drift job with plain `terraform plan -detailed-exitcode` instead of `-refresh-only` can still report drift, but it also evaluates postconditions and may propose destructive replacements caused by provider schema upgrades. In read-only drift monitors, always use `-refresh-only -lock=false` against a read-only credential so the job cannot mutate state or take locks that block deployments.

Automating remediation for every drift is tempting, yet an out-of-band change is often an authorized emergency action, so human review remains mandatory for the highest tier.

> [!important] Security-critical drift must never be auto-remediated silently
> Auto-tagging benign drift is acceptable, but automatically reverting an open firewall rule or IAM change can either mask an incident or break an authorized emergency change. Severity P1 drift should page a human, preserve the plan JSON as evidence, and require an audited apply.

## 9. Production CI/CD pipeline for tests and drift

The following GitHub Actions workflow runs native tests on every pull request with no cloud credentials, then runs a scheduled drift detection job with a read-only identity and severity classification. Unit tests gate merges; drift runs on a schedule and reports by severity.

```yaml
name: terraform-test-and-drift
on:
  pull_request:
    paths: ["infra/**"]
  schedule:
    - cron: "0 */6 * * *"
  workflow_dispatch:
permissions:
  contents: read
  id-token: write
jobs:
  unit-tests:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: infra } }
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: "1.12.6" }
      - run: |
          terraform fmt -check -recursive
          terraform init -backend=false -lockfile=readonly
          terraform validate
          terraform test -filter=tests/unit/*.tftest.hcl
  drift-detection:
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: infra } }
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: "1.12.6" }
      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.DRIFT_READONLY_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - run: terraform init -lockfile=readonly
      - id: drift
        run: |
          set +e
          terraform plan -refresh-only -lock=false -detailed-exitcode -out=drift.tfplan
          echo "exitcode=$?" >> "$GITHUB_OUTPUT"
          exit 0
      - if: steps.drift.outputs.exitcode == '2'
        run: |
          terraform show -json drift.tfplan > drift.json
          python3 scripts/drift_classify.py drift.json
      - if: always()
        run: rm -f drift.tfplan drift.json
```

The `Bad:` version runs tests against a real subscription, ignores the lock file, and pages on every non-zero exit code:

```yaml
# Bad
- run: terraform init && terraform test -filter=tests/integration/*.tftest.hcl
- run: terraform plan -detailed-exitcode || if [ $? -eq 2 ]; then curl -X POST "$SLACK_WEBHOOK" -d drift; fi
```

The **Good:** pipeline keeps unit tests credential-free, pins providers through `-lockfile=readonly`, exports structured plan JSON for severity triage, uses `-lock=false` with a read-only identity, and deletes plan artifacts so they never leak into logs.

> [!question]- Think first: The scheduled drift job returns exit code `2` every run for the same three resources, all changes being provider-added `tags`. What is the correct remediation?
> **Solution:** Do not page. Let the classifier route those resources to the lowest severity tier, then reconcile tags through the normal apply path or mark them with `lifecycle { ignore_changes = [tags["lastModified"]] }` where the provider-managed tag is out of scope. Paging on repeated benign drift is alert fatigue.

## 10. Testing and drift operations together

Tests and drift detection answer different questions. Tests prove what configuration will do before apply; drift detection observes what the real platform does after apply. A module with excellent mocked tests can still fail in production because a provider computes a different `default_hostname`, and drift detection cannot tell you whether a conditional branch for a future environment is correct.

Treat drift remediation as a feedback loop into tests: every P1 drift incident should add an `expect_failures` test or stricter precondition if preventable through configuration, and every provider contract surprise should add an `override_resource` test documenting the expected computed value.

## Key takeaways

- `terraform test` evaluates real HCL expressions, `for_each` expansion, and provider schema validation without cloud credentials when providers are mocked.
- `mock_provider` generates deterministic fake values; `mock_resource` and `mock_data` customize defaults; `.tfmock.hcl` files make mocks reusable across suites.
- `override_resource`, `override_data`, and `override_module` narrow mocking to one address or module so tests assert exact outputs and complex expressions.
- `expect_failures` turns `validation`, `precondition`, `postcondition`, and `check` into regression-tested contracts; point it at the block that declares the failure.
- `command = plan` cannot assert provider-computed attributes; use `command = apply` with mocks when outputs depend on computed IDs or hostnames.
- `state_key` shares state across sequential runs to test idempotence and must never be combined with `parallel = true`.
- Scheduled `terraform plan -refresh-only -detailed-exitcode -lock=false` with a read-only identity is the safe drift primitive; exit code `2` alone is not a severity signal.
- Severity-classified drift triage — paging only on security-critical changes such as open network rules, disabled encryption, or IAM escalation — defeats alert fatigue.

## Chapter exam

Pass bar: explain and reproduce every mechanism in this chapter and score at least six of seven. Plan your practice cadence with [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

**Question 1 — Mocked apply versus plan.**
A module outputs `public_ip = azurerm_public_ip.nat.ip_address`. A `command = plan` test asserting `output.public_ip != ""` fails. Why, and what is the minimal fix?

> [!success]- Show solution
> **Answer:** During `plan`, `ip_address` is computed by the provider and is `(known after apply)`, so the condition cannot be proven true. Change that run to `command = apply` under a `mock_provider` with an `override_resource` or `mock_resource` supplying a stable `ip_address`.
>
> **Why:** Plan-time assertions only see values derivable from configuration and prior state; provider-computed attributes require an apply phase, and mocks make that phase deterministic and free.

**Question 2 — Expect failures target.**
Where must `expect_failures` point for a `postcondition` that checks `self.id != ""` on `azurerm_storage_account.data`?

> [!success]- Show solution
> **Answer:** It must reference `azurerm_storage_account.data`, the resource block that owns the `postcondition`.
>
> **Why:** `expect_failures` matches failing guard addresses, not data sources or variables mentioned inside the condition. Referencing `var.x` would only work for a `validation` on that variable.

**Question 3 — Reusable mocks.**
Your team has twelve modules that all need the same fake `azurerm_client_config`. How do you avoid duplicating the mock block in every test file?

> [!success]- Show solution
> **Answer:** Create `tests/mocks/azure/data.tfmock.hcl` containing bare `mock_resource` and `mock_data` blocks such as `mock_data "azurerm_client_config" { defaults = { ... } }` (no `mock_provider` wrapper), then reference the directory in each test file with `mock_provider "azurerm" { source = "./tests/mocks/azure" }`.
>
> **Why:** `source` on `mock_provider` lets multiple test files share a single mock library, keeping fake subscription and tenant IDs consistent across the suite.

**Question 4 — State key and parallelism.**
A test file has `parallel = true`, two runs with `state_key = "app"`, and one independent plan run. Which runs can execute together?

> [!success]- Show solution
> **Answer:** None of the state-sharing runs can run concurrently with each other. The portable fix is to remove `parallel = true` or isolate the independent run in another file.
>
> **Why:** Two runs mutating the same state key contend for the same state and produce nondeterministic ordering; shared state implies a sequential dependency.

**Question 5 — Drift exit codes.**
Your scheduled pipeline uses `terraform plan -refresh-only -detailed-exitcode`. The job exits `1`, not `2`. What class of problem does exit code `1` represent, and should the classifier run?

> [!success]- Show solution
> **Answer:** Exit code `1` means the command itself errored — bad credentials, provider plugin failure, state lock or backend error, or invalid configuration. The classifier should not run because no valid plan file exists; this path should page the platform on-call directly.
>
> **Why:** Only exit code `2` produces a usable plan describing drift. Treating `1` as drift hides broken monitoring behind a false sense of coverage.

**Question 6 — Alert fatigue.**
Operations receives forty drift alerts per week, thirty-six of which are tag-only changes, two are expired certificates, and two are NSG rule changes. Propose a concrete triage redesign.

> [!success]- Show solution
> **Answer:** Parse `terraform show -json drift.tfplan` and classify each changed address and attribute into severity tiers. Auto-route tag-only changes to a low-priority backlog or reconcile them with `ignore_changes`, page immediately on NSG rule and encryption or IAM changes, and treat expiring certificates as time-bound medium-high alerts via `check` blocks. Keep the plan JSON as audit evidence.
>
> **Why:** `-detailed-exitcode` only distinguishes empty from non-empty plans; severity requires inspecting what changed, and Bhagvanthakur's taxonomy shows that risk-based classification reduces noise while preserving security-critical signal.

**Question 7 — Security-critical drift.**
A console administrator opens port 22 to `0.0.0.0/0` on a production NSG. The scheduled drift job classifies it P1. Should the pipeline auto-revert it by applying the configuration?

> [!success]- Show solution
> **Answer:** No. P1 drift should page a human, preserve the plan JSON as forensic evidence, and route through an audited apply or incident process. Silent auto-revert can mask an active compromise or break an authorized break-glass change.
>
> **Why:** Terraform state and configuration reflect intended state, but an out-of-band change may be an emergency response or an attacker action; automated reversion without human review destroys both evidence and operational context.

## References

1. M. Chiari, M. De Pascalis, and M. Pradella (2022). *Static Analysis of Infrastructure as Code: A Survey.* IEEE ICSA-C 2022. https://doi.org/10.1109/ICSA-C54293.2022.00049
2. P. R. R. Konala, V. Kumar, and D. Bainbridge (2023). *SoK: Static Configuration Analysis in Infrastructure as Code Scripts.* IEEE CSR 2023. https://doi.org/10.1109/CSR57506.2023.10224925
3. R. Opdebeeck, A. Zerouali, and C. De Roover (2023). *Control and Data Flow in Security Smell Detection for Infrastructure as Code: Is It Worth the Effort?* IEEE/ACM MSR 2023. https://doi.org/10.1109/MSR59073.2023.00079
4. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19
5. S. Bhagvanthakur (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* arXiv:2608.18173. https://arxiv.org/abs/2608.18173
6. Yevgeniy Brikman (2022). *Terraform: Up and Running: Writing Infrastructure as Code*, 3rd ed. O'Reilly Media.
7. HashiCorp Terraform Documentation — Tests and mocking: https://developer.hashicorp.com/terraform/language/tests
8. OpenTofu Documentation — Testing: https://opentofu.org/docs/language/tests/

**Next chapter:** Continue with [[DevOps/Terraform/06_Security_Testing_And_CI_CD/07_Air_Gapped_Supply_Chain_Security_Mirrors_And_Plugin_Caching|07 — Air-gapped supply-chain security, mirrors, and plugin caching]] to harden the supply chain every test and drift job depends on.
