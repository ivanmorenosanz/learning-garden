---
tags: [terraform, azure, policy-as-code, opa, conftest, sentinel, azure-policy, compliance, finops, infracost, learning]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Kief Morris, Infrastructure as Code, Ch. 21"
  - "Robert Glenn, Terraform at Scale, Ch. 9, 10, 12"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 8, 9"
  - "Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 9"
  - "https://www.openpolicyagent.org/docs/latest/"
  - "https://www.conftest.dev/"
  - "https://www.infracost.io/docs/"
  - "R. Opdebeeck et al. (2025). An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance. IEEE/ACM MSR 2025. https://doi.org/10.1145/3793302.3793355"
  - "P. Jana et al. (2026). TerraFormer: Automated Infrastructure-as-Code with LLMs Fine-Tuned via Policy-Guided Verifier Feedback. IEEE/ACM ICSE / arXiv:2601.08734. https://doi.org/10.1145/3786583.3786898"
  - "A. Rahman, C. Parnin, and L. Williams (2019). The Seven Sins: Security Smells in Infrastructure as Code Scripts. IEEE/ACM ICSE 2019. https://doi.org/10.1109/ICSE.2019.00033"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). Zero Trust Architecture (NIST Special Publication 800-207). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207"
---

# 23. Policy as code, compliance, and FinOps

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Security, testing, and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/02_Static_Analysis_Native_Tests_And_Terratest|Static analysis, native tests, and Terratest]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD, GitOps, and team workflows]]

> [!abstract] Abstract
> Policy as code converts security, regulatory, and cost guardrails into executable predicates evaluated against resolved Terraform plans before any cloud API call mutates Azure. Empirical studies of policy-as-code adoption document growing governance demand alongside non-trivial rule maintenance overhead, which makes policy testability and clear ownership essential properties of the pipeline [1]. Formal verification loops that feed policy outcomes back into configuration synthesis confirm that encoding constraints as machine-checkable predicates is the common basis for both human and automated remediation [2]. This chapter formalizes plan-time policy evaluation as a mapping from resolved plan JSON to allow or deny decisions, pairs it with FinOps delta estimation, and positions Azure Policy as the non-bypassable cloud backstop. By encoding recurring security smells [3] and Zero Trust segmentation principles [4] as versioned policy, organizations replace post-deploy audit queues with pre-apply enforcement.

**In one sentence:** Policy as code shifts security, regulatory compliance, and cost guardrails left into automated plan gates backed by Azure Policy, so unsafe or over-budget infrastructure is stopped before `terraform apply` ever runs.

If you remember only one thing: evaluate automated policies against resolved plan JSON (`terraform show -json tfplan`) before apply and backstop them with Azure Policy at the management group level, rather than relying on manual ticket reviews after the fact.

> [!info] New to policy as code?
> Think of an architectural building inspector who checks every blueprint automatically before concrete is poured, instead of walking through the finished building weeks later with a clipboard and a demolition notice. Compliance by construction gives engineers pre-approved blueprints (facade and logic modules), while compliance by verification checks every plan automatically in seconds.

Figure 1 shows the shift-left policy and FinOps control loop.

```mermaid
flowchart LR
    C["Configuration change<br/>(HCL pull request)"] --> P["Resolved plan<br/>(terraform show -json tfplan)"]
    P --> E["Policy predicate<br/>P(Plan_JSON) in {allow, deny}"]
    E -->|"allow"| A["Apply saved plan<br/>(terraform apply tfplan)"]
    E -->|"deny"| R["Blocked with diagnostics<br/>(developer remediates in PR)"]
    P --> F["Cost delta gate<br/>Delta C = C_planned - C_baseline"]
    F -->|"within budget"| A
    F -->|"over budget"| R
    A --> B["Azure Policy backstop<br/>(Deny / Audit / Modify at ARM)"]
```

*Figure 1: Shift-left policy and FinOps control loop in which resolved plan JSON is gated by a policy predicate and cost delta before an approved apply reaches Azure.*

## 1. Shift-left governance and Glenn's architecture principles

Traditional enterprises enforce governance through change advisory boards (CABs) and post-deploy security audits that create multi-week queues. Morris Ch. 21 teaches **shift-left compliance** as the antidote: move controls as close to the developer's editor and pull request as possible by combining **compliance by construction** (golden modules, logic modules, and input validation) with **compliance by verification** (automated policy gates on every plan). Empirical analysis of policy-as-code adoption shows that this combination improves consistency, although rule maintenance becomes a first-class engineering responsibility rather than a one-time setup [1].

Figure 2 traces the end-to-end governance pipeline from construction to the provider backstop.

```mermaid
flowchart LR
    A["1. Construction<br/>Facade modules + logic modules + validation"] --> B["2. Plan generation<br/>terraform plan -out=tfplan"]
    B --> C["3. Plan policy gate<br/>OPA/Conftest or Sentinel + Infracost"]
    C --> D["4. Apply to Azure<br/>terraform apply tfplan"]
    D --> E["5. CSP backstop<br/>Azure Policy at Management Group"]
```

*Figure 2: End-to-end governance pipeline from construction through plan-time policy gates to the cloud service provider backstop.*

Glenn Ch. 9 anchors that governance model in four organizational principles so security rules help teams ship safely instead of grinding delivery to a halt:

1. **Single Responsibility Principle (SRP) as "one group of stakeholders":** Do not create one module per resource type. Group resources owned and approved by one cohesive stakeholder group so policy boundaries align with real team accountability.
2. **Separation of Concerns (SoC):** Keep dependencies one-way with explicit interfaces and zero implementation leakage, preventing a network change from silently breaking application compliance.
3. **Defense in Depth:** Layer identity controls, network boundaries, CI plan checks, and Azure Policy guardrails so a failure in one control cannot expose production data.
4. **Balance competing policies instead of expecting perfect reconciliation:** A regional quota policy and a region allow-list from two separate teams can lie dormant for years until both limits collide in a week-long **policy gridlock** (Glenn Ch. 1). Document compensating controls and maintain a fast, auditable exception path.

> [!question]- Think first: What distinguishes compliance by construction from compliance by verification, and what does Glenn's policy gridlock warn about?
> **Solution:** Construction embeds guardrails in facade and logic modules through defaults and `validation {}`; verification runs automated gates against every generated plan. Policy gridlock happens when independently reasonable policies from separate teams collide and silently block delivery, so you need documented exceptions and an auditable override path.

## 2. OPA, Rego, and Conftest over plan JSON

Static scanners reading raw `.tf` files struggle whenever values come from `for_each` maps, `locals`, module defaults, or `.tfvars` precedence rules. Evaluating **Open Policy Agent (OPA)** Rego policies with **Conftest** against `terraform show -json tfplan` solves that blind spot because Terraform has already resolved every variable, expression, and `for_each` expansion into concrete `resource_changes`. Formally, the policy gate is a predicate over the resolved plan:

$$
P(\text{Plan}_{\text{JSON}}) \in \{\text{allow}, \text{deny}\}
$$

where $\text{Plan}_{\text{JSON}}$ is the JSON document emitted by `terraform show -json tfplan`, $P$ is the conjunctive set of Rego rules (every `deny` rule must be empty for `allow`), and the result is either `allow` (apply proceeds) or `deny` (apply halts with diagnostics). Because $P$ reads resolved attributes rather than raw HCL, omitted defaults cannot hide from a correctly written predicate.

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

Notice how `object.get(..., default)` combined with `!= false` guards against both omitted attributes and explicit `null` values in Terraform plan JSON—for instance, `azurerm_storage_account` defaults `public_network_access_enabled` to `true` when omitted, so checking only `== true` would miss an unset field. Keep Rego unit tests (`policy/azure_security_test.rego`) beside your policy files and run `conftest verify` in CI so policy edits cannot break production pipelines silently, a discipline that mirrors the maintenance overhead reported in empirical policy-as-code studies [1]:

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

> [!question]- Think first: A developer omits `public_network_access_enabled` from an `azurerm_storage_account`, and your Rego rule checks `rc.change.after.public_network_access_enabled == true`. Why does the rule pass it, and how do you close the gap?
> **Solution:** An omitted argument appears absent or `null` in plan JSON, and Azure defaults it to `true`. Guard with `object.get(rc.change.after, "public_network_access_enabled", true) != false` so missing fields are treated as violations, and cover the rule with a unit test.

## 3. HashiCorp Sentinel and HCP policy sets

If your organization runs **HCP Terraform** or **Terraform Enterprise (TFE)**, HashiCorp provides **Sentinel**, a proprietary policy-as-code engine integrated directly into remote runs (Exam Guide Ch. 9). Modern HCP Terraform supports both Sentinel and OPA policy sets, though Sentinel itself does not run in OpenTofu or standalone GitHub Actions without HCP/TFE.

Sentinel policies declare one of three enforcement modes:

- **Advisory:** Logs a warning on failure and lets the apply proceed (useful for rolling out new rules before enforcing them).
- **Soft-mandatory:** Stops the run on failure, but allows authorized team leads or platform admins to override with a recorded reason.
- **Hard-mandatory:** Stops the run unconditionally until the Terraform code is fixed.

Sentinel evaluates policies after `plan` and before `apply` using four built-in imports: `tfplan` (planned changes), `tfconfig` (written HCL configuration), `tfstate` (prior state before the run), and `tfrun` (workspace, organization, and cost metadata). Do not confuse policy sets with **Run Tasks**, which are webhook callbacks to external third-party services (such as security scanners or FinOps tools) triggered at `pre-plan`, `post-plan`, `pre-apply`, or `post-apply`.

*Table 1: OPA/Rego with Conftest compared with HashiCorp Sentinel across portability, inputs, enforcement, and organizational fit.*

| Dimension | OPA / Rego + Conftest | HashiCorp Sentinel |
|---|---|---|
| **Ecosystem portability** | Open source (Cloud Native Computing Foundation, CNCF); runs in CI, Kubernetes Gatekeeper, Terraform, and OpenTofu | Proprietary to HCP Terraform and Terraform Enterprise |
| **Inputs inspected** | `terraform show -json tfplan` (plus raw HCL/JSON/YAML) | `tfplan`, `tfconfig`, `tfstate`, and `tfrun` imports |
| **Enforcement levels** | `deny` (fail) and `warn` (advisory) via Conftest / TACOS | `advisory`, `soft-mandatory` (overridable), and `hard-mandatory` |
| **Best fit** | Multi-tool teams using GitHub Actions, Azure Pipelines, or OpenTofu | Organizations standardized on HCP Terraform or TFE |

> [!warning] Exam trap
> Sentinel runs **at plan time (pre-apply)** and cannot observe post-apply cloud attributes that Azure has not yet created. It *can*, however, inspect prior state through the `tfstate` import alongside `tfplan`, `tfconfig`, and `tfrun`.

## 4. Azure Policy as the cloud backstop

Pipeline policy gates only protect changes that pass through Terraform. Anyone who opens the Azure Portal with elevated permissions, runs an `az` CLI command during an outage, or deploys across two separate Terraform roots bypasses Conftest and Sentinel completely. A Zero Trust security posture treats every write path as untrusted until independently verified, which is why the cloud control plane itself must enforce the same invariants [4].

**Azure Policy** assigned at the **Management Group** or **Subscription** scope closes that gap inside **Azure Resource Manager (ARM)** itself, acting as your cloud service provider (CSP) backstop:

- **`Deny` effect:** Rejects non-compliant ARM API calls (such as creating a public IP or deploying outside approved EU regions). Because ARM enforces `Deny` when resources are written, `terraform plan` succeeds while `terraform apply` fails with `RequestDisallowedByPolicy`.
- **`Audit` / `AuditIfNotExists`:** Flags non-compliant estates in Microsoft Defender for Cloud and Azure Policy compliance dashboards without blocking deployments.
- **`Modify` / `DeployIfNotExists`:** Automatically injects tags, diagnostic settings, or private DNS entries after creation—which creates **configuration drift** on your next `terraform plan` unless your Terraform modules declare matching settings or explicitly manage `ignore_changes`.

**Bad:** You rely solely on `Modify` Azure Policies to fix missing tags and diagnostic settings after Terraform finishes, causing every subsequent `terraform plan` to show noisy drift.

**Good:** You pair `Deny` Azure Policies at the Management Group backstop with matching defaults in your Terraform facade modules and OPA plan checks, so developers fail fast in PRs rather than mid-apply.

> [!question]- Think first: One Azure Policy uses `Deny` to block a VM SKU, another uses `Modify` to inject a `managed-by-policy` tag. How does each affect Terraform, and why does `Modify` keep causing noise?
> **Solution:** `Deny` lets `terraform plan` succeed and fails `terraform apply` with `RequestDisallowedByPolicy` at the ARM boundary. `Modify` applies cleanly but changes the resource after Terraform finishes, so the next plan shows drift unless the module declares the matching tag or ignores the difference.

## 5. Regulatory architectures and RBAC patterns

Glenn Ch. 9 translates high-level compliance frameworks into concrete infrastructure topologies and identity and access management (IAM) patterns that map directly onto Azure subscriptions and RBAC (see Table 2). These controls operationalize recurring IaC security smells such as overly permissive access and missing encryption as enforceable directory-wide invariants rather than individual code review notes [3].

### Regulatory architecture shapes

*Table 2: Regulatory and security frameworks mapped to their architectural mandates and Azure Terraform implementations.*

| Framework | Core architectural mandate | Azure Terraform translation |
|---|---|---|
| **HIPAA** (Health Insurance Portability and Accountability Act) | Protect protected health information (PHI) confidentiality and integrity; sign a Business Associate Agreement (BAA) only after technical controls exist | Private VNets with no public data endpoints, TLS/mTLS everywhere, Private Endpoints, Log Analytics audit trails, short-lived auditable CI access |
| **GDPR** (General Data Protection Regulation) | Data residency, encryption at rest and in transit, breach detection, retention/erasure | Management-group region allow-lists (`westeurope`, `northeurope`), customer-managed keys in Key Vault, immutable audit logs, tightly scoped elevated credentials |
| **Zero Trust** | Never trust network location; verify every hop and segment lifecycles | Application Security Groups (`azurerm_application_security_group`) and service identities instead of broad Classless Inter-Domain Routing (CIDR) rules, bidirectional network security group (NSG) controls, separate state per trust boundary |

### Authoritative versus non-authoritative RBAC

Every cloud platform handles permission bindings as a union of grants, with one absolute rule from Glenn Ch. 9: **explicit Deny always wins** (in Azure, via Azure Policy `Deny` or Azure Deny Assignments). When managing identity access in Terraform, distinguish **authoritative** bindings (which declare and enforce the complete set of permissions for a role/group, removing anything added out of band) from **non-authoritative** bindings (individual `azurerm_role_assignment` or `azuread_group_member` resources that add one grant without touching others).

```mermaid
flowchart LR
    A["Authoritative bindings<br/>(azuread_group with full members)"] --> G["Shared Entra group<br/>permission union"]
    N["Non-authoritative bindings<br/>(azuread_group_member / role_assignment)"] --> G
    G --> C["Compounding conflict<br/>each apply removes the other side's grants"]
    C --> F["Single ownership model<br/>authoritative only for break-glass groups"]
```

*Figure 3: Conflict between authoritative and non-authoritative permission bindings on the same identity boundary, and the single-ownership resolution.*

Never manage the same role or Entra ID group with both authoritative and non-authoritative resources, or consecutive applies will fight each other in an endless add-and-remove loop (see Figure 3). Glenn's recommended posture layers **general-restrictive** guardrails at management-group/subscription scope (such as Azure Policy `Deny` on public endpoints), delegates **specific-permissive** `azurerm_role_assignment` maintenance near each workload team's resources, and reserves authoritative bindings for sensitive service identities where any ad-hoc grant must be reverted automatically.

**Bad:** Platform engineering manages an Entra security group with `azuread_group { members = [...] }` (authoritative), while an application module attaches extra identities with `azuread_group_member` (non-authoritative), causing every apply in one root to undo the other.

**Good:** You assign a single ownership model per identity boundary—authoritative membership for high-privilege break-glass groups, and non-authoritative `azurerm_role_assignment` resources scoped tightly to each workload's resource group or Key Vault.

> [!question]- Think first: Platform engineering declares full group membership with an authoritative `azuread_group` block, while an application module adds members with `azuread_group_member`. What happens on every subsequent apply?
> **Solution:** The authoritative resource resets membership to its own list, deleting grants added by the non-authoritative resources, which recreate them on the next run. The two roots fight in an endless add-and-remove loop, so pick one ownership model per identity boundary.

## 6. FinOps and cost estimation in the plan loop

Cloud cost surprises happen when a pull request silently switches an App Service Plan from `P1v3` to `P3v3` or deploys an unrequested zone-redundant Premium gateway. Pairing cost visibility with mandatory tagging turns FinOps into a routine PR check rather than a month-end finance escalation. Formally, the FinOps gate compares the planned monthly spend against the merged baseline:

$$
\Delta C = C_{\text{planned}} - C_{\text{baseline}}
$$

where $\Delta C$ is the monthly cost delta for the pull request, $C_{\text{planned}}$ is the estimated monthly cost of the resolved plan, and $C_{\text{baseline}}$ is the cost of the current default-branch state. The gate denies the plan when $\Delta C > B$ and no finance approval tag is present, where $B$ is the configured per-PR budget threshold.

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

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** (or **6/7** / **6/8**) cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Why is `conftest test` against `terraform show -json tfplan` stronger than a scanner that reads only raw `.tf` files?

> [!success]- Show solution
> Raw HCL leaves variables, `.tfvars` precedence, `locals`, module defaults, and `for_each` expansions unresolved. Plan JSON contains concrete `resource_changes[].change.after` attributes, so a policy judges exactly what Terraform will send to Azure.

### Question 2

A Rego rule for `azurerm_storage_account` checks `rc.change.after.public_network_access_enabled == true`, and a developer simply omits the argument. Why does the policy pass, and how do you fix it?

> [!success]- Show solution
> The omitted attribute is missing or `null` in plan JSON while Azure defaults it to `true`. Use `object.get(rc.change.after, "public_network_access_enabled", true) != false` so an unset field counts as a violation, and add a Rego unit test.

### Question 3

Contrast Sentinel's `soft-mandatory` and `hard-mandatory` modes, and name the four built-in imports Sentinel evaluates.

> [!success]- Show solution
> `soft-mandatory` halts the run but lets authorized users record an override; `hard-mandatory` halts until the configuration itself is fixed. The imports are `tfplan`, `tfconfig`, `tfstate`, and `tfrun`.

### Question 4

A `Deny` Azure Policy blocks `Standard_G*` VM SKUs and a `Modify` policy injects a tag. How does each behavior surface in Terraform?

> [!success]- Show solution
> `Deny` allows `terraform plan` to succeed and fails `terraform apply` with `RequestDisallowedByPolicy`. `Modify` succeeds during apply and creates drift on the next plan unless the module declares the same tag or ignores the change.

### Question 5

Platform engineering manages an Entra group authoritatively with `azuread_group { members = [...] }`, and an app module adds members with `azuread_group_member`. What breaks?

> [!success]- Show solution
> Each apply removes the other side's grants, producing an endless add-and-remove loop. Choose one ownership model per identity boundary: authoritative membership for break-glass groups, scoped non-authoritative role assignments elsewhere.

### Question 6

Compare Infracost with HCP Terraform Cost Estimation and name the blind spot both share.

> [!success]- Show solution
> Infracost is an open-source CLI that runs in any CI, Terraform, or OpenTofu pipeline, while HCP Cost Estimation is an organization-level setting disabled by default inside HCP/TFE. Both price public retail rates and miss negotiated Enterprise Agreement discounts, reserved capacity, and spiky egress charges.

## References

1. R. Opdebeeck et al. (2025). *An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance.* IEEE/ACM International Conference on Mining Software Repositories (MSR 2025). https://doi.org/10.1145/3793302.3793355
2. P. Jana et al. (2026). *TerraFormer: Automated Infrastructure-as-Code with LLMs Fine-Tuned via Policy-Guided Verifier Feedback.* IEEE/ACM ICSE / arXiv:2601.08734. https://doi.org/10.1145/3786583.3786898
3. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). https://doi.org/10.1109/ICSE.2019.00033
4. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST Special Publication 800-207).* National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207

**Next chapter:** [[DevOps/Terraform/06_Security_Testing_And_CI_CD/04_CI_CD_GitOps_And_Team_Workflows|CI/CD, GitOps, and team workflows]] brings secrets, tests, policy gates, and cost diffs together into automated trunk-based pull request pipelines that uphold Brikman's Golden Rule of Terraform.
