---
tags: [terraform, azure, iac, devops, learning, debugging, logging, troubleshooting, tf-log, console]
created: 2026-12-16
updated: 2026-12-18
source:
  - "Terraform in Depth (Hafner), Ch. 5 — TF_LOG debugging recipe, console, graph, and show -json"
  - "Terraform at Scale (Glenn), Ch. 11 — never-clean plans, lock timeouts, -replace, -target, and -parallelism"
  - "Mastering Terraform (Tinderholt), Ch. 17 — breakfix: quotas, resource providers, timeouts, and private data-plane reachability"
  - "HashiCorp Terraform Associate (003) Exam Guide (Dhanasekaran and Gowda), Ch. 7 — troubleshooting workflow and log levels"
  - "https://developer.hashicorp.com/terraform/cli/log"
  - "https://developer.hashicorp.com/terraform/cli/commands/graph"
  - "https://developer.hashicorp.com/terraform/cli/commands/console"
---

# 05 — Debugging, logging, and troubleshooting

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Engine and State]] · Prev: [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|State surgery, refactoring, import, and drift]] · Next: [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning|Module design, composition, and versioning]]

**In one sentence:** Debugging Terraform means separating three noisy layers — core deciding what to do, the provider talking to Azure, and Azure itself answering — and turning logging up one layer at a time until the failing conversation is visible.

If you remember only one thing: **Start with `TF_LOG=debug terraform plan -parallelism=1`, because serialized execution plus verbose logs turns a parallel mystery into a readable sequence you can actually reason about.**

You can refactor state and detect drift, but some failures still arrive as a single red line — an authorization error, a timeout, a cycle — with no indication of which layer owns the problem. This note gives you the logging dials, the four inspection tools that answer most Azure questions without an apply, and the breakfix playbook for the failures that are specific to Azure rather than to Terraform.

> [!info] New to Terraform logging?
> Think of a Terraform run as a phone call between you, an interpreter, and Azure. Core is the interpreter deciding the order of sentences, the provider is your mouth speaking Azure's language, and Azure is the person on the other end actually answering. `TF_LOG` turns up the volume on that call so you can hear which speaker said the confusing thing.

## 1. Verbose logging: the TF_LOG dials

Terraform logs to standard error through the `TF_LOG` environment variable, with five levels from most to least verbose: `TRACE`, `DEBUG`, `INFO`, `WARN`, and `ERROR`. `TRACE` captures every internal detail including raw provider RPC traffic, `DEBUG` adds provider request and response detail that solves most real mysteries, `INFO` covers routine progress, and `WARN` and `ERROR` show only problems. Raise the level only as far as your question requires, because `TRACE` output is enormous and mostly internal graph-walk and RPC noise.

Pipeline runners and providers read related variables that split the stream by component, which is how you avoid drowning in a single undifferentiated flood of text.

Table 1: The logging environment variables and the question each one answers.

| Variable | Effect | Use it when |
|---|---|---|
| `TF_LOG` | Sets the minimum level for core and providers | Your first debugging move — start at `DEBUG` |
| `TF_LOG_CORE` | Overrides the level for Terraform core only | You suspect a graph, plan, or state decision |
| `TF_LOG_PROVIDER` | Overrides the level for provider plugins only | You suspect an Azure API request or response |
| `TF_LOG_PATH` | Appends log output to a file instead of the terminal | Long runs you need to search, diff, or attach to a ticket |

```bash
export TF_LOG=DEBUG
export TF_LOG_PATH=./terraform-debug.log
terraform plan -parallelism=1
```

Setting `TF_LOG_CORE=TRACE` with `TF_LOG_PROVIDER=DEBUG` (or the reverse) is the professional move when you already suspect a layer, because each side of the core-to-provider gRPC conversation becomes independently visible. Hafner's provider chapter (Terraform in Depth, Ch. 12) explains the mechanism: providers log through `tflog` keyed to these levels, and well-written providers mask sensitive fields in their log lines, while core logs its own graph and state decisions separately.

### 1.1 Scrubbing secrets before you share a log

Logs are not safe to paste into tickets by default. Provider debug output can include request headers, authorization material, connection strings, and computed attributes such as storage keys or JWTs, and a `TRACE` log of a full apply is effectively a transcript of your estate. Treat every log file the way you treat the state file: sensitive until proven clean.

Before you attach a log to a bug report, remove or redact subscription IDs if your policy requires it, tokens, client secrets, SAS signatures, and any `Authorization` header values, and prefer sharing the smallest excerpt that reproduces the failure. When in doubt, ask whether the receiving engineer needs the secret-bearing request at all — most Azure permission and quota failures are diagnosable from the status code, the ARM error code, and the resource ID alone.

> [!warning] Production trap
> A pasted `TF_LOG=TRACE` log in a public issue or a broadly read ticket can leak working credentials hours after you redact them from code. Scrub first, share the minimum excerpt second, and rotate any secret you accidentally published — redaction after publication is forensics, not prevention.

### 1.2 Classifying a bug: core, provider, or Azure

Three questions classify almost every Terraform failure within minutes. Did core build the graph and plan it intended (check the plan, the graph, and core logs)? Did the provider send the request you expected and what did Azure answer (check provider logs for the HTTP method, URL, and ARM error code)? Or did Azure refuse for a reason Terraform cannot fix, such as quota, a disabled resource provider, or a soft-deleted name (check the error code against Azure limits)?

If the plan graph is wrong, you have a configuration or core problem and the fix is in your HCL. If the plan is right but the Azure response is a well-formed refusal, you have a provider-compatibility or Azure-side problem, and the report belongs with the provider project or your Azure quota request — complete with the scrubbed provider log excerpt showing the exact request and response.

> [!question]- Think first: A failed apply shows a clean provider request and a `403` with a valid ARM error code. Which layer owns the bug, and what should you check first?
> **Solution:** Azure — core planned and the provider transmitted correctly, so the fix is permissions, quota, resource-provider registration, or network reachability, not HCL or Terraform internals.

## 2. The four inspection tools

### 2.1 Hafner's number one recipe

Hafner's first debugging recipe (Terraform in Depth, Ch. 5) is deliberately boring: `TF_LOG=debug terraform plan -parallelism=1`. Terraform runs up to ten operations in parallel by default, which interleaves log lines from independent resources into an unreadable braid. Forcing parallelism to one serializes the graph walk so the log reads as a story — this resource read, then that call failed — and the failing step stands still long enough to inspect.

**Bad:** You debug a parallel apply by staring at forty interleaved errors and guessing which block the real failure came from. **Good:** You rerun the failing plan serialized, find the single first error in sequence, fix that one thing, and rerun before you touch parallelism again.

```bash
TF_LOG=debug terraform plan -parallelism=1
```

### 2.2 The terraform console REPL

`terraform console` opens an interactive expression evaluator against your current configuration and state, which makes it the fastest safe place to test functions, interpolations, and collection logic without applying anything. Because it reads real data sources and variables, it answers Azure-shaped questions — CIDR arithmetic for subnet layouts, string transforms for naming conventions, `for` expressions over module outputs — in seconds.

```bash
terraform console
```

Once inside the interactive prompt, evaluate expressions directly against your loaded configuration:

```text
> cidrsubnet("10.20.0.0/16", 4, 5)
"10.20.80.0/20"
> cidrnetmask("10.20.80.0/20")
"255.255.240.0"
> format("st%s%s001", "tf", "prod")
"sttfprod001"
```

The console never writes state, so experiment freely — but remember it can still call data sources against live Azure, so a console session authenticates with the same identity as a plan and inherits the same permission failures if your credentials are wrong.

### 2.3 Rendering the graph

`terraform graph` emits the dependency graph in GraphViz DOT format, and piping it through Graphviz produces a picture you can hand to a teammate or a security reviewer. Plan-mode graphs (`-type=plan`, the default) show the simplified dependency view, while `-type=apply` on a saved plan renders the exact expanded view Terraform will execute, which is how you hunt circular dependencies and phantom edges. Pass `-draw-cycles` alongside an explicit `-type` flag when a cycle error needs highlighted edges.

```bash
terraform graph | dot -Tsvg > graph.svg
terraform graph -type=plan -draw-cycles | dot -Tsvg > cycles.svg
terraform plan -out=create.tfplan
terraform graph -type=apply -plan=create.tfplan | dot -Tpng > graph.png
```

A cycle in the picture is never a rendering artifact: it means your references genuinely loop (A needs B's attribute, B needs A's), and the fix is structural — hoist the shared value into a variable or local, or break the chain with an explicit data source — not a logging change.

### 2.4 Machine-readable plans with show -json

`terraform show -json <planfile>` converts a saved binary plan into structured JSON that tools and scripts can consume, which is the programmatic escape hatch when humans should not eyeball a thousand-line plan. Policy engines, cost tools, and custom drift reporters all read this format, and Glenn recommends JSON plan output as the input that lets automated review scale beyond the pipeline that produced it.

```bash
terraform plan -out=tfplan
terraform show -json tfplan > tfplan.json
terraform show -json tfplan | jq '.resource_changes[] | select(.change.actions == ["delete"])'
```

> [!question]- Think first: A plan fails with a cycle error and you need to show the looping references. Which `terraform graph` flags render the cycle picture?
> **Solution:** `terraform graph -type=plan -draw-cycles | dot -Tsvg > cycles.svg` (or `-type=apply -plan=...` with `-draw-cycles` on a saved plan); the cycle in the picture is real reference looping, fixed structurally by hoisting the shared value into a variable or local.

## 3. The Azure breakfix playbook

Mastering Terraform's Day 2 chapter (Tinderholt, Ch. 17) catalogs the failures that are Azure's, not Terraform's, and Glenn (Terraform at Scale, Ch. 11) adds the recovery discipline for the ones that leave state inconsistent. Work this section top to bottom when a plan looks correct but the apply fails in ways that have nothing to do with HCL syntax.

### 3.1 Regional SKU quotas and capacity

Quotas in Azure are scoped per subscription, per region, and often per VM family or SKU, so a plan can be perfectly valid while the region simply has no capacity for a `Standard_D8s_v5` in that zone. The ARM error names the quota or SKU explicitly, and the fix is administrative — request a quota increase, choose a different size or zone set, or deploy in a region with capacity — never a retry loop.

**Bad:** You rerun the same apply six times hoping capacity appears, while each attempt leaves partially created resources behind. **Good:** You read the quota error in the provider log, file the increase (or pick an available SKU), and clean up any untracked remnants from the failed attempts before you retry once.

### 3.2 Unregistered Azure Resource Providers

Some Azure services live behind resource providers that a fresh subscription has never registered, so the first deployment of, for example, a container or AI resource fails with a `MissingSubscriptionRegistration` error even though your credentials and code are correct. Enabling the registration is a one-time subscription operation, after which the same configuration applies without changes.

The modern `azurerm` pattern handles this declaratively: set the top-level `resource_provider_registrations = "core"` argument in the provider block, which registers the core providers your configuration needs during provider initialization instead of leaving you to discover them one failure at a time.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"

  features {}
}
```

### 3.3 Soft-delete and purge-protection name collisions

Key Vaults and storage accounts are soft-deleted by default, which means a destroyed `kv-tf-prod-001` continues to reserve its globally unique name during the retention window even though it no longer appears in portal listings. Recreating the same name fails with a collision error that looks like a Terraform bug until you list soft-deleted vaults and discover the ghost holding the name.

```bash
az keyvault list-deleted
az keyvault show-deleted --name kv-tf-prod-001
```

The durable fixes are to recover the soft-deleted vault when you actually want it back, purge it deliberately when you do not (respecting purge protection, which exists precisely to prevent accidental purge), or choose a fresh unique name. Choosing a new name silently is fastest, but it hides the governance question of whether the old vault's data was truly disposable.

**Bad:** Blindly incrementing the vault suffix (`-002`) without checking whether the soft-deleted vault holds recoverable secrets or purge protection. **Good:** You treat a name collision on Key Vault or Storage as an inventory question first — list deleted objects, decide recover versus purge versus rename explicitly, and record the decision.

### 3.4 Private-endpoint data-plane reachability from CI runners

When you private-endpoint everything — Storage with `public_network_access_enabled = false`, Key Vault reachable only through a private endpoint, NSGs denying inbound internet — your CI runner must sit inside the same network boundary or Terraform's own data-plane calls fail with authorization or network errors that masquerade as permission bugs. The management plane and the data plane are different doors, and locking the data-plane door locks Terraform out too.

> [!question]- Think first: Apply works from your laptop but fails with authorization errors in CI against a private-endpoint Key Vault. What do you rotate first?
> **Solution:** Nothing — test reachability from the CI runner first. Private-endpoint resources reject traffic outside the network boundary; the fix is a runner inside the VNet or with the right DNS and private path, not new credentials.

The fix is architectural, not credential-based: self-hosted runners inside the virtual network, a pipeline agent with a private endpoint and the right DNS resolution, or a deliberate jump path for breakfix. Diagnose this class by testing reachability from the runner itself before you rotate a single secret.

> [!warning] Production trap
> "It works from my laptop but fails in CI" on private data-plane resources is almost always network topology, not code. Your laptop is usually inside the corporate perimeter the resources trust; the hosted runner is not. Reproduce from the runner's network position before you change any Terraform.

### 3.5 Mid-apply timeouts and created-but-untracked resources

An apply that times out — a slow provider call, an overloaded ARM endpoint, a runner killed at its job limit — can leave Azure resources created in reality but never recorded in state, because Terraform saves state only as operations complete and confirm. The next plan is now lying to you: it will propose creating resources that already exist, and each retry risks a name collision or a duplicate.

Recovery follows Hafner's rule for failed state updates. For a resource Terraform created but never recorded, either import it (Section 5 of [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|the previous note]]) to adopt it into state, or delete it manually in Azure and run a refresh-only plan to reconcile. Never just rerun apply and hope the duplicate creation fails harmlessly.

```bash
terraform state list
terraform plan -refresh-only
```

### 3.6 Never-clean phantom diffs

Glenn names the **never-clean project**: a configuration whose plan shows a small phantom update forever, because the provider returns a canonical form different from what you configured — an ID format, a casing, a `45` that comes back as `45.0`, an ordered list that Azure reorders. The plan never reaches zero, so real drift hides inside the noise and your scheduled exit-code check from the previous note cries wolf nightly.

Fix the mismatch at its source: configure the exact format the provider reports (the most specific field constructor, the documented casing), upgrade the provider where the mismatch is a known canonicalization bug, and only as a last resort suppress the attribute with `ignore_changes`. A suppressed phantom is technical debt with interest — record why it exists and revisit it at the next provider major.

**Bad:** You teach the team to ignore a permanently dirty plan, and the week a real unauthorized change arrives, nobody notices because the plan is always dirty. **Good:** You keep the plan gate at exit code `0`, fix the canonical form mismatch in configuration, and reserve `ignore_changes` for attributes an external system genuinely owns.

## 4. Triage order for any failure

When an apply fails, resist the urge to edit code first. Confirm the layer (Section 1.2), serialize the run (Section 2.1), read the first error in sequence rather than the loudest error in the braid, and check the Azure-specific causes (Section 3) before you conclude the HCL is wrong. Most "Terraform is broken" tickets resolve at step one or two.

> [!question]- Think first: An apply times out after creating a storage account, and the next plan proposes creating it again. What are the two safe recoveries?
> **Solution:** Import the created-but-untracked account into state (and iterate the plan) or delete it in Azure and run `terraform plan -refresh-only` to reconcile. Never rerun apply hoping duplicate creation fails harmlessly.

```mermaid
flowchart TD
    A["Apply or plan fails"] --> B["TF_LOG=debug plan -parallelism=1"]
    B --> C{"First error in sequence?"}
    C -->|"Core/graph decision"| D["Fix HCL structure or references"]
    C -->|"Provider to Azure error"| E{"ARM error code"}
    E -->|"Quota / capacity"| F["Raise quota or change SKU/region"]
    E -->|"MissingSubscriptionRegistration"| G["Register resource provider"]
    E -->|"Name already exists"| H["Recover, purge, or rename soft-deleted object"]
    E -->|"Network / 403 on data plane"| I["Fix runner network reachability"]
```

> [!tip] Expert corner
> Keep a one-page breakfix runbook per root module that lists its Azure-specific traps — the vault that soft-deletes, the region whose quota fills quarterly, the runner that needs the virtual network. Glenn's point stands: the second occurrence of any failure should be a procedure, not a rediscovery.

## Key takeaways

- `TF_LOG` levels (`TRACE` through `ERROR`) plus `TF_LOG_CORE`, `TF_LOG_PROVIDER`, and `TF_LOG_PATH` let you raise volume on exactly one layer of the core-to-provider conversation.
- Scrub logs before sharing them: authorization headers, tokens, and storage keys ride along in debug and trace output.
- Hafner's recipe — `TF_LOG=debug terraform plan -parallelism=1` — serializes the graph so the first real error is visible in sequence.
- `terraform console` tests CIDR math, naming formats, and collection logic interactively without touching state; `terraform graph` renders cycles; `terraform show -json` feeds policy and cost tooling.
- Classify every failure as core, provider, or Azure before you fix anything, because each layer has a different owner and a different fix.
- Azure breakfix staples: regional SKU quotas, unregistered resource providers (`resource_provider_registrations = "core"`), soft-delete name collisions, private-endpoint reachability from CI runners, timeouts leaving untracked resources, and never-clean phantom diffs.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A parallel apply fails with a wall of interleaved errors. What is your first command, and why does it work?

> [!success]- Show solution
> **Answer:** `TF_LOG=debug terraform plan -parallelism=1`, because serializing the graph walk makes the log read in execution order so the single first error stands out from downstream noise.
>
> **Why:** Parallelism interleaves independent resource conversations; forcing one worker turns the braid into a readable sequence with a clear first failure.

### Question 2

Your provider log shows a clean request to Azure and a `403` with a valid ARM error code. Is this a core bug, a provider bug, or an Azure-side refusal?

> [!success]- Show solution
> **Answer:** An Azure-side refusal, because core planned correctly and the provider transmitted correctly; the fix belongs to permissions, quota, registration, or network reachability, not to Terraform internals.
>
> **Why:** A well-formed ARM refusal means the request reached Azure and was evaluated there; the report belongs with Azure or the provider project, with the scrubbed excerpt attached.

### Question 3

You must test `cidrsubnet` math for a new subnet layout without applying anything. Which tool fits, and what is its one caveat?

> [!success]- Show solution
> **Answer:** `terraform console`, which evaluates expressions interactively and never writes state; the caveat is that it still authenticates and can call data sources, so broken credentials fail there too.
>
> **Why:** The console reads your configuration and variables without touching state, but live data sources still require working Azure credentials.

### Question 4

Recreating a destroyed Key Vault fails with "already exists" even though the portal list is empty. What is happening and what are your three options?

> [!success]- Show solution
> **Answer:** The soft-deleted vault still reserves its globally unique name during retention; recover it, purge it deliberately (mind purge protection), or choose a fresh unique name.
>
> **Why:** Soft delete keeps the name reserved even when the object is hidden from normal listings; purge protection blocks deliberate purge until its window expires.

### Question 5

An apply timed out after creating a storage account, and the next plan wants to create it again. What are the two safe recovery paths?

> [!success]- Show solution
> **Answer:** Import the created-but-untracked account into state and iterate the plan to empty, or delete it manually in Azure and run `terraform plan -refresh-only` to reconcile state with reality.
>
> **Why:** The resource exists in Azure but state never recorded it; import binds the address or deletion plus refresh-only restores triplet agreement without duplicate collisions.

### Question 6

Your plan shows a tiny tag diff every night and the team has learned to ignore it. Name the syndrome and the durable fix.

> [!success]- Show solution
> **Answer:** A never-clean project, where provider canonical form differs from your configuration; fix the configured form to match what the provider reports, upgrade the provider if it is a known bug, and use `ignore_changes` only as a recorded last resort.
>
> **Why:** A permanently dirty plan hides real drift in noise and turns the scheduled exit-code gate into a false alarm; matching canonical form restores the exit-code signal.

**Next chapter:** [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning|Module design, composition, and versioning]] turns from repairing single deployments to designing reusable building blocks — root, child, leaf, and logic modules — that make the next hundred deployments boring on purpose.
