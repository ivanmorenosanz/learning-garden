---
tags: [terraform, azure, policy-as-code, opa, conftest, sentinel, azure-policy, compliance, finops, infracost, learning]
created: 2026-12-16
updated: 2026-12-16
source:
  - "Kief Morris, Infrastructure as Code, Ch. 21"
  - "Robert Glenn, Terraform at Scale, Ch. 9, 10, 12"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 8, 9"
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 9"
  - "https://www.openpolicyagent.org/docs/latest/"
  - "https://www.conftest.dev/"
  - "https://www.infracost.io/docs/"
---

# 23. Policy as code, compliance, and FinOps

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Security, testing, and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest|Static analysis, native tests, and Terratest]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD, GitOps, and team workflows]]

**In one sentence:** Policy as code shifts security, regulatory compliance, and cost guardrails left into automated plan gates backed by Azure Policy, so unsafe or over-budget infrastructure is stopped before `terraform apply` ever runs.

If you remember only one thing: evaluate automated policies against resolved plan JSON (`terraform show -json tfplan`) before apply and backstop them with Azure Policy at the management group level, rather than relying on manual ticket reviews after the fact.

> [!info] New to policy as code?
> Think of an architectural building inspector who checks every blueprint automatically before concrete is poured, instead of walking through the finished building weeks later with a clipboard and a demolition notice. Compliance by construction gives engineers pre-approved blueprints (facade and logic modules), while compliance by verification checks every plan automatically in seconds.

## 1. Shift-left governance and Glenn's architecture principles

Traditional enterprises enforce governance through change advisory boards (CABs) and post-deploy security audits that create multi-week queues. Morris Ch. 21 teaches **shift-left compliance** as the antidote: move controls as close to the developer's editor and pull request as possible by combining **compliance by construction** (golden modules, logic modules, and input validation) with **compliance by verification** (automated policy gates on every plan).

```mermaid
flowchart LR
    A["1. Construction<br/>Facade modules + logic modules + validation"] --> B["2. Plan generation<br/>terraform plan -out=tfplan"]
    B --> C["3. Plan policy gate<br/>OPA/Conftest or Sentinel + Infracost"]
    C --> D["4. Apply to Azure<br/>terraform apply tfplan"]
    D --> E["5. CSP backstop<br/>Azure Policy at Management Group"]
```

Glenn Ch. 9 anchors that governance model in four organizational principles so security rules help teams ship safely instead of grinding delivery to a halt:

1. **Single Responsibility Principle (SRP) as "one group of stakeholders":** Do not create one module per resource type. Group resources owned and approved by one cohesive stakeholder group so policy boundaries align with real team accountability.
2. **Separation of Concerns (SoC):** Keep dependencies one-way with explicit interfaces and zero implementation leakage, preventing a network change from silently breaking application compliance.
3. **Defense in Depth:** Layer identity controls, network boundaries, CI plan checks, and Azure Policy guardrails so a failure in one control cannot expose production data.
4. **Balance competing policies instead of expecting perfect reconciliation:** A regional quota policy and a region allow-list from two separate teams can lie dormant for years until both limits collide in a week-long **policy gridlock** (Glenn Ch. 1). Document compensating controls and maintain a fast, auditable exception path.

## 2. OPA, Rego, and Conftest over plan JSON

Static scanners reading raw `.tf` files struggle whenever values come from `for_each` maps, `locals`, module defaults, or `.tfvars` precedence rules. Evaluating **Open Policy Agent (OPA)** Rego policies with **Conftest** against `terraform show -json tfplan` solves that blind spot because Terraform has already resolved every variable, expression, and `for_each` expansion into concrete `resource_changes`.

As Glenn Ch. 10 notes, both Trivy and KICS run OPA Rego under the hood, so learning Rego transfers directly across your CI toolchain and works identically for both Terraform and OpenTofu. Generate the JSON plan in CI and pass it straight to `conftest test`:

```bash
terraform plan -out=tfplan
terraform show -json tfplan > tfplan.json
conftest test --policy policy/ tfplan.json
```

Below is a complete, production-ready Rego v1 policy (`policy/azure_security.rego`) that denies any planned create or update for public Azure Storage Accounts and for Azure Key Vaults missing purge protection or Azure RBAC authorization.

```rego
package main

import rego.v1

is_create_or_update(actions) if {
  some action in actions
  action in ["create", "update"]
}

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_storage_account"
  is_create_or_update(rc.change.actions)

  public_access := object.get(rc.change.after, "public_network_access_enabled", true)
  public_access != false

  msg := sprintf(
    "Storage account %s must set public_network_access_enabled = false.",
    [rc.address],
  )
}

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_storage_account"
  is_create_or_update(rc.change.actions)

  some rule in object.get(rc.change.after, "network_rules", [])
  rule.default_action == "Allow"

  msg := sprintf(
    "Storage account %s must set network_rules.default_action = \"Deny\".",
    [rc.address],
  )
}

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_key_vault"
  is_create_or_update(rc.change.actions)

  object.get(rc.change.after, "purge_protection_enabled", false) != true

  msg := sprintf(
    "Key Vault %s must enable purge_protection_enabled = true.",
    [rc.address],
  )
}

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_key_vault"
  is_create_or_update(rc.change.actions)

  object.get(rc.change.after, "rbac_authorization_enabled", false) != true

  msg := sprintf(
    "Key Vault %s must enable rbac_authorization_enabled = true.",
    [rc.address],
  )
}
```

Notice how `object.get(..., default)` combined with `!= false` guards against both omitted attributes and explicit `null` values in Terraform plan JSON—for instance, `azurerm_storage_account` defaults `public_network_access_enabled` to `true` when omitted, so checking only `== true` would miss an unset field. Keep Rego unit tests (`policy/azure_security_test.rego`) beside your policy files and run `conftest verify` in CI so policy edits cannot break production pipelines silently:

```rego
package main

import rego.v1

test_denies_public_storage_account if {
  result := deny with input as {"resource_changes": [{
    "address": "azurerm_storage_account.public",
    "type": "azurerm_storage_account",
    "change": {
      "actions": ["create"],
      "after": {"public_network_access_enabled": true},
    },
  }]}
  count(result) == 1
}

test_allows_private_key_vault if {
  result := deny with input as {"resource_changes": [{
    "address": "azurerm_key_vault.prod",
    "type": "azurerm_key_vault",
    "change": {
      "actions": ["create"],
      "after": {
        "purge_protection_enabled": true,
        "rbac_authorization_enabled": true,
      },
    },
  }]}
  count(result) == 0
}
```

## 3. HashiCorp Sentinel and HCP policy sets

If your organization runs **HCP Terraform** or **Terraform Enterprise (TFE)**, HashiCorp provides **Sentinel**, a proprietary policy-as-code engine integrated directly into remote runs (Exam Guide Ch. 9). Modern HCP Terraform supports both Sentinel and OPA policy sets, though Sentinel itself does not run in OpenTofu or standalone GitHub Actions without HCP/TFE.

Sentinel policies declare one of three enforcement modes:

- **Advisory:** Logs a warning on failure and lets the apply proceed (useful for rolling out new rules before enforcing them).
- **Soft-mandatory:** Stops the run on failure, but allows authorized team leads or platform admins to override with a recorded reason.
- **Hard-mandatory:** Stops the run unconditionally until the Terraform code is fixed.

Sentinel evaluates policies after `plan` and before `apply` using four built-in imports: `tfplan` (planned changes), `tfconfig` (written HCL configuration), `tfstate` (prior state before the run), and `tfrun` (workspace, organization, and cost metadata). Do not confuse policy sets with **Run Tasks**, which are webhook callbacks to external third-party services (such as security scanners or FinOps tools) triggered at `pre-plan`, `post-plan`, `pre-apply`, or `post-apply`.

| Dimension | OPA / Rego + Conftest | HashiCorp Sentinel |
|---|---|---|
| **Ecosystem portability** | Open source (Cloud Native Computing Foundation, CNCF); runs in CI, Kubernetes Gatekeeper, Terraform, and OpenTofu | Proprietary to HCP Terraform and Terraform Enterprise |
| **Inputs inspected** | `terraform show -json tfplan` (plus raw HCL/JSON/YAML) | `tfplan`, `tfconfig`, `tfstate`, and `tfrun` imports |
| **Enforcement levels** | `deny` (fail) and `warn` (advisory) via Conftest / TACOS | `advisory`, `soft-mandatory` (overridable), and `hard-mandatory` |
| **Best fit** | Multi-tool teams using GitHub Actions, Azure Pipelines, or OpenTofu | Organizations standardized on HCP Terraform or TFE |

> [!warning] Exam trap
> Sentinel runs **at plan time (pre-apply)** and cannot observe post-apply cloud attributes that Azure has not yet created. It *can*, however, inspect prior state through the `tfstate` import alongside `tfplan`, `tfconfig`, and `tfrun`.

## 4. Azure Policy as the cloud backstop

Pipeline policy gates only protect changes that pass through Terraform. Anyone who opens the Azure Portal with elevated permissions, runs an `az` CLI command during an outage, or deploys across two separate Terraform roots bypasses Conftest and Sentinel completely.

**Azure Policy** assigned at the **Management Group** or **Subscription** scope closes that gap inside **Azure Resource Manager (ARM)** itself, acting as your cloud service provider (CSP) backstop:

- **`Deny` effect:** Rejects non-compliant ARM API calls (such as creating a public IP or deploying outside approved EU regions). Because ARM enforces `Deny` when resources are written, `terraform plan` succeeds while `terraform apply` fails with `RequestDisallowedByPolicy`.
- **`Audit` / `AuditIfNotExists`:** Flags non-compliant estates in Microsoft Defender for Cloud and Azure Policy compliance dashboards without blocking deployments.
- **`Modify` / `DeployIfNotExists`:** Automatically injects tags, diagnostic settings, or private DNS entries after creation—which creates **configuration drift** on your next `terraform plan` unless your Terraform modules declare matching settings or explicitly manage `ignore_changes`.

**Bad:** You rely solely on `Modify` Azure Policies to fix missing tags and diagnostic settings after Terraform finishes, causing every subsequent `terraform plan` to show noisy drift.

**Good:** You pair `Deny` Azure Policies at the Management Group backstop with matching defaults in your Terraform facade modules and OPA plan checks, so developers fail fast in PRs rather than mid-apply.

## 5. Regulatory architectures and RBAC patterns

Glenn Ch. 9 translates high-level compliance frameworks into concrete infrastructure topologies and identity and access management (IAM) patterns that map directly onto Azure subscriptions and RBAC.

### Regulatory architecture shapes

| Framework | Core architectural mandate | Azure Terraform translation |
|---|---|---|
| **HIPAA** (Health Insurance Portability and Accountability Act) | Protect protected health information (PHI) confidentiality and integrity; sign a Business Associate Agreement (BAA) only after technical controls exist | Private VNets with no public data endpoints, TLS/mTLS everywhere, Private Endpoints, Log Analytics audit trails, short-lived auditable CI access |
| **GDPR** (General Data Protection Regulation) | Data residency, encryption at rest and in transit, breach detection, retention/erasure | Management-group region allow-lists (`westeurope`, `northeurope`), customer-managed keys in Key Vault, immutable audit logs, tightly scoped elevated credentials |
| **Zero Trust** | Never trust network location; verify every hop and segment lifecycles | Application Security Groups (`azurerm_application_security_group`) and service identities instead of broad Classless Inter-Domain Routing (CIDR) rules, bidirectional network security group (NSG) controls, separate state per trust boundary |

### Authoritative versus non-authoritative RBAC

Every cloud platform handles permission bindings as a union of grants, with one absolute rule from Glenn Ch. 9: **explicit Deny always wins** (in Azure, via Azure Policy `Deny` or Azure Deny Assignments). When managing identity access in Terraform, distinguish **authoritative** bindings (which declare and enforce the complete set of permissions for a role/group, removing anything added out of band) from **non-authoritative** bindings (individual `azurerm_role_assignment` or `azuread_group_member` resources that add one grant without touching others).

Never manage the same role or Entra ID group with both authoritative and non-authoritative resources, or consecutive applies will fight each other in an endless add-and-remove loop. Glenn's recommended posture layers **general-restrictive** guardrails at management-group/subscription scope (such as Azure Policy `Deny` on public endpoints), delegates **specific-permissive** `azurerm_role_assignment` maintenance near each workload team's resources, and reserves authoritative bindings for sensitive service identities where any ad-hoc grant must be reverted automatically.

**Bad:** Platform engineering manages an Entra security group with `azuread_group { members = [...] }` (authoritative), while an application module attaches extra identities with `azuread_group_member` (non-authoritative), causing every apply in one root to undo the other.

**Good:** You assign a single ownership model per identity boundary—authoritative membership for high-privilege break-glass groups, and non-authoritative `azurerm_role_assignment` resources scoped tightly to each workload's resource group or Key Vault.

## 6. FinOps and cost estimation in the plan loop

Cloud cost surprises happen when a pull request silently switches an App Service Plan from `P1v3` to `P3v3` or deploys an unrequested zone-redundant Premium gateway. Pairing cost visibility with mandatory tagging turns FinOps into a routine PR check rather than a month-end finance escalation.

### Infracost and HCP Cost Estimation

- **Infracost (open-source CLI and GitHub/Azure DevOps integration):** Reads your saved plan JSON (`terraform plan -out=tfplan && terraform show -json tfplan | infracost breakdown --path -`) or HCL directory (`--path .`), calculates per-resource monthly cost deltas, and posts a breakdown table directly on the pull request. Pair it with `--sync-usage-file` for traffic-based estimates and fail or escalate PRs when the monthly delta crosses a budget threshold without a finance approval tag.
- **HCP Terraform Cost Estimation:** Enabled at the **organization settings** level (disabled by default in HCP Terraform, Exam Guide Ch. 9), automatically displaying estimated monthly cost changes on runs for supported AWS, Azure, and GCP resources, optionally fed into Sentinel `tfrun.cost_estimate` rules.

```bash
# Price a saved Terraform plan in CI and post or gate on the JSON diff
terraform plan -out=tfplan
terraform show -json tfplan > tfplan.json
infracost breakdown \
  --path tfplan.json \
  --usage-file infracost-usage.yml \
  --format table
```

> [!tip] Expert corner
> Cost estimators price public retail rates for supported resources—they do not capture negotiated Enterprise Agreement (EA) discounts, Reserved Instances, or spiky data-egress charges. Treat plan-time cost diffs as an early warning system for SKU mistakes, and rely on mandatory Azure cost-allocation tags plus Azure Cost Management for real spend tracking.

### Mandatory tagging for cost attribution

Glenn Ch. 12 and Mastering Ch. 10 both treat consistent resource tagging as a non-negotiable interface for cost attribution and Minimum Viable Infrastructure (MVI) feedback loops. Enforce a standard tag contract (`application`, `environment`, `owner`, `cost-center`) in a shared logic module and reject untagged resource plans in OPA before apply.

```hcl
locals {
  mandatory_tags = {
    application = var.application_name
    environment = var.environment_name
    owner       = var.owner_team
    cost-center = var.cost_center
  }
}

resource "azurerm_resource_group" "app" {
  name     = "rg-${var.application_name}-${var.environment_name}-${var.region_short}"
  location = var.location
  tags     = local.mandatory_tags
}
```

## Key takeaways

- Shift compliance left by pairing **compliance by construction** (facade and logic modules with defaults and `validation {}`) with **compliance by verification** (automated policy gates on plans and CSP backstops).
- Apply Glenn's governance rules: frame SRP as one group of stakeholders, keep dependencies one-way, layer Defense in Depth, and resolve competing policies with documented exceptions rather than gridlock.
- Run OPA/Rego policies via Conftest against `terraform show -json tfplan` so policies inspect resolved `for_each` instances and variable values across both Terraform and OpenTofu.
- Use HashiCorp Sentinel in HCP Terraform or TFE with `advisory`, `soft-mandatory`, or `hard-mandatory` enforcement over `tfplan`, `tfconfig`, `tfstate`, and `tfrun`, and recognize Run Tasks as external webhook integrations.
- Enforce Azure Policy at the Management Group level as your non-bypassable cloud backstop (`Deny` fails at apply time; `Modify` causes Terraform drift unless mirrored in code).
- Keep HIPAA, GDPR, and Zero Trust boundaries segmented by state and identity, never mix authoritative and non-authoritative permission bindings on the same target, and bring FinOps into PRs with Infracost or HCP Cost Estimation plus mandatory cost-center tags.

## Test yourself

1. Why is running Conftest against `terraform show -json tfplan` stronger than scanning raw `.tf` files alone?
   ✅ **Answer:** Raw `.tf` files leave variables, `.tfvars` precedence, `locals`, and `for_each` expansions unresolved. Plan JSON resolves every expression into concrete `resource_changes[].change.after` attributes that reflect what Terraform will actually send to Azure.
2. In your Rego policy for `azurerm_storage_account`, a developer omits `public_network_access_enabled` completely, and a naive check `rc.change.after.public_network_access_enabled == true` lets it pass. How do you prevent that bypass?
   ✅ **Answer:** Use `object.get(rc.change.after, "public_network_access_enabled", true)` (or explicitly require `== false`) so missing optional fields that default to permissive behavior in Azure are treated as violations.
3. Compare Sentinel's `soft-mandatory` mode with `hard-mandatory`, and name the four Sentinel imports.
   ✅ **Answer:** `soft-mandatory` blocks a run on failure unless an authorized user explicitly overrides it with a justification, whereas `hard-mandatory` cannot be overridden and forces a code fix. Sentinel's four imports are `tfplan`, `tfconfig`, `tfstate`, and `tfrun`.
4. An organization deploys an Azure Policy with the `Deny` effect blocking `Standard_G*` VM SKUs, and another Azure Policy with the `Modify` effect adding a `managed-by-policy` tag. How does each affect Terraform?
   ✅ **Answer:** The `Deny` policy allows `terraform plan` to succeed and then fails `terraform apply` at the ARM API boundary (`RequestDisallowedByPolicy`). The `Modify` policy succeeds at apply time and then creates drift on the next `terraform plan` unless the tag is mirrored in code or ignored.
5. Why should you never manage the same Entra ID group or RBAC role scope with both an authoritative resource and separate non-authoritative membership resources?
   ✅ **Answer:** Authoritative resources overwrite the full membership or permission set to match their own list, deleting grants added by non-authoritative resources, which then recreate those grants on the next run in an infinite loop.
6. What is the difference between Infracost and HCP Terraform Cost Estimation, and what blind spot do both share?
   ✅ **Answer:** Infracost is open-source and portable across CI pipelines, Terraform, and OpenTofu, whereas HCP Terraform Cost Estimation is an organization-level setting (disabled by default) built into HCP/TFE. Both estimate public retail list prices and do not reflect negotiated Enterprise Agreement discounts, reserved capacity, or unpredictable egress spikes.

**Next chapter:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD, GitOps, and team workflows]] brings secrets, tests, policy gates, and cost diffs together into automated trunk-based pull request pipelines that uphold Brikman's Golden Rule of Terraform.
