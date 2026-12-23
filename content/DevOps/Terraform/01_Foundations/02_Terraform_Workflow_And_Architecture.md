---
tags: [terraform, azure, iac, devops, learning, workflow, state]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 1-2 and Ch. 10"
  - "Robert Hafner, Terraform in Depth, Ch. 1-2 and Ch. 5-6"
  - "Robert Glenn, Terraform at Scale, Ch. 1 and Ch. 6"
  - "Dhanasekaran & Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 1-4"
  - "A. B. Kahn (1962), Topological Sorting of Large Networks, Communications of the ACM 5(11)"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, Middleware 2013"
  - "R. Shambaugh, A. Weiss, and A. Guha (2016), Rehearsal: A Configuration Verification Tool for Puppet, PLDI 2016"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, ICSE 2020"
---

# 2. Terraform workflow and architecture

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 1 — Foundations|Foundations]] · Prev: [[DevOps/Terraform/01_Foundations/01_IaC_Principles_And_Cloud_Age|1. IaC principles and the Cloud Age]] · Next: [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth|3. Setup, providers, and Azure auth]]

> [!abstract] Abstract
> Terraform reconciles three artifacts — declared code, recorded state, and live cloud reality — into a reviewed execution plan before making any change. Declarative convergence corresponds to repeated application of a transition function whose fixpoint models idempotence [1], and the dependency graph that orders that transition is scheduled by topological traversal linear in graph size [2]. Because a plan is computed before execution, static verification of declarative configuration can catch determinism and idempotency faults earlier than runtime feedback [3], yet empirical defect taxonomies show that configuration-data, dependency, and service faults still escape syntax checks [4]. This chapter explains the code–state–reality triplet, the plugin and gRPC architecture of Terraform Core, the `init` to `destroy` workflow, how to read execution plan symbols, and why saved binary plans enforce the Golden Rule of Terraform.

**In one sentence:** Terraform reads your declared desired state, compares it with a state snapshot and with real Azure resources, then converges reality toward your code through a reviewable plan.

**If you remember only one thing:** you never guess what `apply` will do — you run `plan`, read every symbol in the execution plan, and only then apply the exact plan you reviewed.

> [!info] New to declarative?
> A recipe (procedural) lists steps: "buy flour, then mix, then bake." A photo of the finished cake (declarative) shows the target: "the cake on the table looks like this." Terraform works from the photo — you declare the target, and Terraform figures out the steps to reach it.

The convergence loop in Figure 1 frames the rest of this chapter.

```mermaid
flowchart LR
    A["HCL code (.tf files)"] --> B["terraform plan (refresh and diff)"]
    C["State snapshot (backend)"] --> B
    D["Azure APIs (current reality)"] --> B
    B --> E["Execution plan (+ ~ -)"]
    E --> F{"Review gate"}
    F -->|"approved"| G["terraform apply (saved plan)"]
    F -->|"rejected"| A
    G --> D
    G --> C
```

*Figure 1: Terraform's declarative convergence loop, where code, state, and live reality meet at the plan review gate before any apply mutates Azure.*

## 1. Declarative versus procedural

Brikman Ch. 1 contrasts two programming styles, and the contrast in Table 1 explains most beginners' confusion on their first `terraform apply`.

**Procedural (imperative) code** tells the machine how to perform each step in order. You write the sequence, you handle ordering, and you handle what happens when a step runs twice.

**Declarative code** describes the desired end state and leaves sequencing to the tool. You state what should exist, and Terraform derives the order of creates, updates, and deletes from a dependency graph.

*Table 1: Procedural scripts compared with declarative Terraform.*

| Question | Procedural script | Declarative Terraform |
|---|---|---|
| What do you write? | Ordered steps such as create, then attach, then configure | Desired resources with attributes and references |
| Who decides the order? | You, explicitly, in every script | Terraform, from the dependency graph |
| What happens on a re-run? | Often duplicates resources or fails partway | Converges toward the same desired state |
| How do you preview risk? | By reading and reasoning about every step | By reading a generated execution plan |

### Brikman's ten-to-fifteen-servers example

Brikman illustrates the trap with a small scaling change. Suppose a bash script creates ten web servers, and next month the team needs fifteen.

A procedural script written for ten servers typically contains a loop or a fixed list built for that number. To reach fifteen, someone edits the script, and the new run often creates brand-new servers instead of recognizing the ten that already exist, because the script has no memory of what it built before.

**Bad:** Re-running a create-only script after editing the count from 10 to 15 leaves you with duplicate servers, orphaned disks, and a bill that nobody can explain.

**Good:** You change `instance_count` from 10 to 15 in one variable, run `plan`, and Terraform proposes exactly five creates because state remembers the existing ten.

This memory is the deep difference. Procedural scripts act, while declarative stateful tools reconcile, and repeated reconciliation converges toward a fixpoint rather than replaying side effects [1]. The declarative model also makes re-runs boring, and boring is exactly what you want from production automation.

### The same idea with an Azure resource group

Translate the example to Azure. A procedural approach might run `az group create`, then `az storage account create`, then `az network nsg create`, with shell logic to skip whatever already exists, so every edge case becomes your problem.

A declarative approach declares the whole target in HCL, and Terraform computes the diff. The resource group, the storage account, and the network security group exist in code whether they exist in Azure yet or not.

```hcl
resource "azurerm_resource_group" "app" {
  name     = "rg-app-prod-euwe"
  location = "West Europe"
}
```

Run `plan` before the group exists and Terraform proposes a create. Run it again after a successful apply and Terraform proposes no changes. Change `location` in code and the plan shows the consequence before Azure feels it.

> [!warning] Exam trap
> The exam describes Terraform as declarative and idempotent. Idempotent here means re-running `apply` with unchanged code converges to the same state instead of creating duplicates. A raw procedural script without state checks is the classic non-example.

Hafner adds an honest caveat: Terraform's HCL is declarative at the resource level, but you can still write procedural-flavored logic inside provisioners and scripts. Research on configuration verification shows why this distinction matters, because declarative semantics permit static reasoning about determinism and idempotency before execution [3], while embedded scripts reintroduce unconstrained control flow. Treat that logic as a last resort, because it weakens the very reconciliation that makes Terraform safe.

> [!question]- Think first: You add a second `azurerm_resource_group` block to a root that already manages one group, then run `terraform apply`. Why does Terraform create only the new group instead of duplicating the existing one?
> **Solution:** State records the first group's address and real resource ID, so the plan compares desired code with state and reality and marks only the new block as `+`. A procedural script without memory would have no way to know the first group already exists.

## 2. The state triplet: code, state, and cloud reality

Glenn's **state triplet** is the mental model that organizes everything in this note, shown in Figure 2. Three things must agree, and `plan` is the process that compares all three.

*Table 2: The three members of Glenn's state triplet.*

| Triplet member | Where it lives | What it represents |
|---|---|---|
| Code | Your `.tf` files in Git | The desired state you declared |
| State | `terraform.tfstate` in your backend | Terraform's snapshot mapping code addresses to real resource IDs |
| Cloud reality | Azure itself | What actually exists right now |

**State is memory, not truth.** State records what Terraform believed at the last successful apply, including real resource IDs, attributes, and dependency information. Azure remains the truth, so Terraform refreshes state from Azure during planning before it computes a diff.

```mermaid
flowchart LR
    A["Code: desired state (.tf files)"] --> B["Terraform plan"]
    C["State: last known snapshot"] --> B
    D["Cloud reality: Azure right now"] --> B
    B --> E["Execution plan: + ~ - symbols"]
    E --> F["terraform apply"]
    F --> D
    F --> C
```

*Figure 2: The state triplet — code, state snapshot, and Azure reality converge through plan and apply.*

Read Figure 2 as a loop with a gate. Code, state, and reality flow into `plan`, the plan is the gate you review, and only `apply` may change reality and then rewrite state to match.

### State convergence

Formally, the pending change set computed during planning is the set difference between declared and observed attributes:

$$\Delta = S_{\text{desired}} \setminus S_{\text{observed}}$$

Here $\Delta$ is the change set shown in the execution plan, $S_{\text{desired}}$ is the attribute set declared in code, and $S_{\text{observed}}$ is the attribute set refreshed from Azure and matched through state. A second apply over an unchanged configuration yields $\Delta = \varnothing$, the empty plan that certifies convergence; this is the operational form of the idempotence property formalized for IaC state transitions [1].

Each state is also **atomic** in Glenn's terminology: a state knows only the resources in its own code and knows nothing about other states. Cross-state wiring must be built deliberately from outputs, as later notes cover, because no state can see its neighbors by magic.

> [!info] New to the backend?
> The **backend** is simply where the state file lives. Local state means one file on one laptop. A remote backend such as Azure Blob storage means your whole team shares one locked, encrypted state object. You will configure that backend properly in note 3 and Theme 3.

### What breaks when the triplet disagrees?

Disagreement is normal and manageable, as long as you diagnose which corner moved; Table 3 maps the common cases.

*Table 3: Diagnosing disagreements among code, state, and Azure reality.*

| Disagreement | Typical cause | Safe response |
|---|---|---|
| Code differs from state | You edited HCL but have not applied yet | Run `plan` and review the proposed diff |
| State differs from reality | Someone changed Azure outside Terraform | Encode the change in code, or let the plan revert it deliberately |
| Code differs from reality | Drift plus an unapplied edit combined | Refresh through `plan`, read the full diff, then decide |
| State is missing or stale | Deleted backend object or failed apply | Restore state, or import reality back into state carefully |

**Bad:** You notice portal drift and run `apply -auto-approve` from memory, hoping Terraform "fixes everything."

**Good:** You run `plan`, read whether Terraform proposes reverting the hand edit, and you explicitly decide to encode or revert that change in a pull request.

The triplet also explains Brikman's most quoted gotcha: a valid plan can still fail to apply. The plan compares code, state, and the reality Terraform can see at plan time, while a name registered by someone else, a quota exhausted after `plan`, or an API inconsistency between plan and apply can still break the apply. Empirical defect studies place service and configuration-data faults among the recurring IaC defect categories [4], which is why operations must stay idempotent and retry-safe.

## 3. Plugin and gRPC architecture

Terraform's second core idea is a split between a cloud-agnostic engine and cloud-specific plugins, illustrated in Figure 3. Hafner Ch. 2 and the Associate (003) objectives both test this split directly.

**Terraform Core** is the engine: it parses HCL, builds the dependency graph, reads and writes state, computes plans, and drives execution order. Core contains no Azure, AWS, or Kubernetes knowledge of its own.

**Provider plugins** are separate binaries, one per service family, that speak Terraform's plugin protocol (gRPC — protocol v5 or v6 depending on the provider; providers built on the plugin framework use v6) to Core. The `azurerm` provider knows Azure Resource Manager APIs, the `aws` provider knows AWS APIs, and the `kubernetes` provider knows the Kubernetes API.

```mermaid
flowchart LR
    A["You: HCL code + CLI commands"] --> B["Terraform Core engine"]
    B -->|"gRPC protocol v5/v6"| C["azurerm provider plugin"]
    B -->|"gRPC protocol v5/v6"| D["random provider plugin"]
    C --> E["Azure APIs"]
    D --> F["Local state values only"]
    B --> G["State backend"]
```

*Figure 3: Terraform Core orchestrates provider plugins over gRPC, keeping cloud-specific knowledge inside the plugins.*

### Why Core stays cloud-agnostic

Because providers carry the service knowledge, Core can orchestrate any combination of vendors in one graph. One root module can provision an Azure virtual network with `azurerm`, generate a suffix with `random`, and create a Kubernetes namespace with the `kubernetes` provider, and Core treats all three as graph nodes with attributes and dependencies.

Core orders those graph nodes by topological sorting, a classic problem whose efficient algorithms run in $O(|V| + |E|)$ time for $|V|$ vertices and $|E|$ dependency edges [2]. That linear bound is why cycle detection and plan graph construction remain fast even for large configurations, and why a dependency cycle is reported as a structural error before any API call occurs.

This split buys you three practical freedoms. You upgrade providers independently of Core, because `init` downloads the provider versions your constraints and lock file select. You add a new cloud by adding its provider, not by replacing your engine. And provider authors write plugins in Go against a framework, without forking Terraform itself.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}
```

`terraform init` downloads those provider binaries into `.terraform/providers/` and records exact versions and hashes in `.terraform.lock.hcl`. Note 3 covers version constraints and that lock file in the depth they deserve.

> [!tip] Expert corner
> When a plan error mentions a provider attribute, you are reading plugin vocabulary, not Core vocabulary. Check the `azurerm` documentation for that resource first, and only suspect Core when graph, state, or lifecycle behavior itself misbehaves.

Each provider can expose several kinds of objects to Core. **Resources** manage lifecycle — create, read, update, delete — for real objects, while **data sources** read existing objects without managing them. **Functions**, offered by providers built on recent framework versions (including `azurerm` 4.0), expose pure data transforms such as parsing an Azure resource ID, and **ephemeral resources** read short-lived values without storing them in state.

> [!question]- Think first: A plan fails with `Unsupported argument` on a resource attribute. Should you suspect Terraform Core or the provider plugin, and why?
> **Solution:** Suspect the provider plugin. Resource attributes are provider vocabulary passed over gRPC to Core, so check the provider's documentation and version for that resource before considering Core behavior.

## 4. The core workflow, step by step

The Associate (003) objectives name this sequence the core workflow: write, then plan, then apply. In daily CLI practice you run six verbs in a disciplined order, summarized in Table 4.

*Table 4: The six-step CLI workflow and what each verb guarantees.*

| Step | Command | What it does | What it never does |
|---|---|---|---|
| 1 | `terraform init` | Downloads providers and modules, configures the backend, reads the lock file | Create or change any real infrastructure |
| 2 | `terraform fmt` | Rewrites HCL to canonical formatting | Change the meaning of your code |
| 3 | `terraform validate` | Checks syntax and internal reference consistency | Call Azure APIs or read state values as proof |
| 4 | `terraform plan` | Refreshes state, diffs code against reality, prints the execution plan | Mutate real infrastructure |
| 5 | `terraform apply` | Executes the reviewed plan and writes new state | Silently substitute a different plan in saved-plan mode |
| 6 | `terraform destroy` | Plans and executes full teardown of the configuration | Know which workspace or directory you meant — you must check |

Run the steps in this order every time, even when muscle memory begs you to skip ahead. `fmt` before `validate` keeps diffs clean in pull requests, and `validate` before `plan` catches typos in seconds instead of minutes.

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

Conditions matter inside the sequence. If you changed provider or backend configuration, you re-run `init` before anything else. If you only edited a resource attribute, you may go straight to `plan`, but running `fmt -check` and `validate` costs almost nothing.

> [!question]- Think first: You only renamed a variable in a `.tf` file and want the fastest safe loop before `plan`. Which commands do you run, and what does `validate` still not prove?
> **Solution:** Run `terraform fmt -check` and `terraform validate`, then `terraform plan`. `validate` checks syntax and internal references only; it does not call Azure, confirm values exist, or prove quotas allow your sizes.

`terraform destroy` is `plan -destroy` followed by applying that destroy plan. Preview it with `terraform plan -destroy` whenever the target matters, confirm you are in the right directory and workspace, and remember that destroy is irreversible for most resources.

> [!warning] Production trap
> `validate` proves your HCL is internally consistent; it does not prove values exist, quotas allow your sizes, or your variable values pass validation. Teams that treat a green `validate` as a green light ship typos in values straight to a failed apply.

## 5. Reading an execution plan

The execution plan is Terraform's contract with you, and its symbols are examination vocabulary and production vocabulary at the same time, as Table 5 defines.

*Table 5: Execution plan symbols and their Azure meaning.*

| Symbol | Meaning in the plan | Example in Azure |
|---|---|---|
| `+` | Create a new resource | A new `azurerm_resource_group` appears |
| `-` | Destroy an existing resource | An old storage account is removed |
| `~` | Update an existing resource in place | Tags change on a virtual network |
| `-/+` | Destroy then create (replacement, forced by certain attribute changes) | Changing a resource's `name` or `location` |
| `+/-` | Create then destroy (replacement with `create_before_destroy`) | A virtual machine scale set replaced without a gap |

Always read the plan summary line before you approve anything. Terraform ends with a sentence such as "Plan: 3 to add, 1 to change, 0 to destroy," and that sentence is the fastest honest summary of blast radius in all of IaC. A defect taxonomy of IaC scripts distinguishes syntax faults from configuration-data and dependency faults [4], which is precisely why the plan — which exercises provider semantics and current data — matters more than a green syntax check.

### A real Azure plan, walked through

Suppose your code declares a resource group and a storage account whose name uses a random suffix, and you run `terraform plan -out=tfplan` in an empty subscription scope for the first time.

```text
Terraform will perform the following actions:

  # random_string.suffix will be created
  + resource "random_string" "suffix" {
      + id          = (known after apply)
      + length      = 6
      + lower       = true
      + numeric     = true
      + result      = (known after apply)
      + special     = false
      + upper       = false
    }

  # azurerm_resource_group.app will be created
  + resource "azurerm_resource_group" "app" {
      + location = "westeurope"
      + name     = "rg-app-prod-euwe"
    }

  # azurerm_storage_account.app will be created
  + resource "azurerm_storage_account" "app" {
      + location                 = "westeurope"
      + name                     = (known after apply)
      + resource_group_name      = "rg-app-prod-euwe"
      + account_tier             = "Standard"
      + account_replication_type = "LRS"
    }

Plan: 3 to add, 0 to change, 0 to destroy.
```

Now read it like a reviewer, not like a tourist. Every line carries a `+`, so this is a pure create plan with no destructive risk.

The storage account name is *not* fully known yet, even though the random suffix resource sits ahead of it in the graph. `random_string` generates its value during `apply` and stores it in state, so the plan shows the storage name as known after apply — watch for "(known after apply)" values, which mark attributes a provider will only reveal during apply.

**Bad:** You scan for the word "Plan:" and approve any sentence containing "0 to destroy" without checking which resources are being created, where, and with what exposure.

**Good:** You verify each `+` block's name, location, and tier, confirm the summary counts match the blocks you read, and then apply the saved plan file you just reviewed.

Change one tag on that storage account next week and the same walkthrough shows `~` on exactly one resource. Change the account `name` and the plan shows `-/+`, a replacement, because storage account names are immutable in Azure. That difference between an in-place update and a forced replacement is the single most valuable habit `plan` teaches you.

> [!warning] Exam trap
> `-/+` and `+/-` both mean replacement, but they differ in ordering. `-/+` destroys first, while `+/-` creates first and destroys after, typically because `create_before_destroy` is set. The downtime implications are opposite, so the exam tests the distinction.

## 6. Saved binary plans

For anything beyond a laptop experiment, you split planning from applying with a saved plan file.

```bash
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

A saved plan is a **binary plan file**: Terraform's exact, frozen execution plan, including the state and configuration it was computed from. `terraform apply tfplan` executes that file and refuses to silently substitute a different plan computed later.

That freezing is the point. Between `plan` and `apply`, a teammate can merge code, Azure can drift, and a quota can vanish, while a saved plan makes the reviewed artifact and the applied artifact identical. Static verification of declarative configuration shares the same philosophy of proving properties before execution [3], and pipelines therefore plan in pull requests and apply the saved file after approval.

> [!warning] Production trap
> Never name a saved plan with a `.tf` extension such as `-out=plan.tf`. Terraform treats `.tf` files as configuration, so your plan file becomes stray HCL that breaks later `init`, `fmt`, and `validate` runs. Use a name with no `.tf` suffix, such as `tfplan`.

Save plans with care in a second sense. Saved plans contain the same sensitive values as state, in plain text inside the binary file. Encrypt pipeline artifacts, restrict who can download them, and expire them quickly.

If you need to inspect a saved plan programmatically, run `terraform show -json tfplan` and pipe the JSON to your policy or review tooling. If the current directory has moved on, `apply` of a stale saved plan fails by design — re-plan, re-review, and apply the fresh file instead of forcing the old one.

> [!question]- Think first: A saved plan from yesterday is applied today after a teammate merged new HCL, and the apply fails. Was the saved plan tampered with, and what should happen next?
> **Solution:** No. The saved plan freezes the configuration and state it was computed from, so a stale plan fails by design when the directory has moved on. Re-plan from the new code, review that fresh plan, and apply the new file.

## 7. Brikman's Golden Rule of Terraform

Brikman Ch. 10 closes the workflow story with the rule that governs team behavior:

> The `main` branch of the live repository should be a 1:1 representation of what is actually deployed in production.

Operationally, the rule means every deployed resource traces to a line of code on `main`, and a `terraform plan` run from `main` in each live root reports "No changes." If the plan proposes changes, either production was changed outside code or code was merged without applying, and both are incidents to resolve deliberately rather than noise to ignore.

The rule has three corollaries worth memorizing:

1. You apply shared environments only from `main`, never from a feature branch, because Terraform maps code to one real world and competing branches corrupt that mapping.
2. You review the plan, not just the code diff, because the plan shows destructive intent in Azure terms.
3. You experiment locally only in a sandbox subscription, because Terraform has no localhost — every apply touches a real API somewhere.

**Bad:** Two long-lived branches each apply to the same production state for weeks, each silently reverting the other's intent on the next plan.

**Good:** Short-lived pull-request branches produce speculative plans for review, merge to `main`, and only `main` applies — through the pipeline identity, with the saved plan attached to the run.

## Key takeaways

- Declarative desired state beats procedural step scripts because stateful reconciliation makes re-runs converge instead of duplicating, as Brikman's ten-to-fifteen-servers example shows.
- The state triplet — code, state snapshot, and cloud reality — must agree, and `plan` is the comparison that proves agreement or exposes drift.
- Terraform Core is a cloud-agnostic engine, and provider plugins communicate over gRPC to carry cloud-specific knowledge for Azure, AWS, and Kubernetes alike.
- Run the workflow in order: `init`, `fmt`, `validate`, `plan`, `apply`, and `destroy` only as a previewed last step.
- Read every plan symbol: `+` creates, `-` destroys, `~` updates in place, `-/+` replaces destroy-first, and `+/-` replaces create-first.
- Saved binary plans freeze the reviewed artifact with `-out=tfplan`, and you must never give a plan file a `.tf` extension.
- A valid plan can still fail at apply time, so you keep names unique, operations idempotent, and retries harmless.
- Brikman's Golden Rule makes `main` a 1:1 map of production, verified by an empty plan in every live root.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A bash script creates ten servers, and you edit it to create fifteen and re-run it. Why does this fail, and what does Terraform do differently?

> [!success]- Show solution
> **Answer:** The script has no memory, so it creates fifteen new servers instead of five more. Terraform compares code with state and reality, so changing the count from 10 to 15 plans exactly five creates.
>
> **Why:** Declarative reconciliation adjusts the difference between desired and actual state, while procedural code only replays steps and duplicates what it cannot recognize.

### Question 2

A portal edit changed a storage account tag, and your next plan wants to revert it. Which triplet members disagree, and what are your two honest options?

> [!success]- Show solution
> **Answer:** State and reality disagree because Azure moved without code moving. You either encode the tag change in code or deliberately apply the revert — both are decisions, never accidents.
>
> **Why:** `plan` refreshes state from Azure, so it sees the hand edit as a diff against your declared code; ignoring the diff leaves the triplet inconsistent.

### Question 3

Why can one Terraform root mix `azurerm`, `random`, and `kubernetes` resources without three engines?

> [!success]- Show solution
> **Answer:** Terraform Core is cloud-agnostic and orchestrates provider plugins over gRPC. Each provider binary carries its own cloud knowledge while Core owns graph, state, and ordering.
>
> **Why:** Core speaks only the plugin protocol and state/plan lifecycle; each plugin translates resource blocks into its provider API, so new clouds are added as plugins rather than engines.

### Question 4

Your plan summary reads "Plan: 1 to add, 1 to change, 1 to destroy" with a `-/+` on a storage account. What happened?

> [!success]- Show solution
> **Answer:** One attribute forced replacement, shown as destroy-then-create, so that single resource accounts for the one destroy and the one add. The remaining `~` update is the one change — always read the per-resource blocks before approving.
>
> **Why:** Immutable Azure attributes such as a storage account name cannot be updated in place, so Terraform schedules a replacement and the summary counts both the destroy and the create.

### Question 5

A pipeline runs `terraform plan -out=prod.tf` and later steps fail mysteriously during module loading. What went wrong?

> [!success]- Show solution
> **Answer:** The `.tf` suffix made Terraform treat the binary plan as configuration. Save plans without a `.tf` extension, such as `-out=tfplan`, then apply that exact file.
>
> **Why:** Terraform loads every `.tf` file in the directory as HCL, so a binary plan with that extension corrupts later `init`, `fmt`, and `validate` runs.

### Question 6

A feature branch applies a network change to shared production state for two weeks. Which Golden Rule corollary does this break, and what is the correct flow?

> [!success]- Show solution
> **Answer:** Shared environments apply only from `main`. The branch should produce a speculative plan for review, merge through a pull request, and apply from `main` via the pipeline.
>
> **Why:** One state maps to one real world, so competing branches applying to the same state silently revert each other's intent on the next plan.

### Question 7

You run `terraform validate` in CI and it passes, but the pipeline fails during `plan` because the chosen VM size is unavailable in the region. Explain why `validate` did not catch this.

> [!success]- Show solution
> **Answer:** `validate` checks HCL syntax and internal references without calling Azure. `plan` refreshes state and queries the provider and cloud APIs, so it is the first step that detects unavailable values, quotas, or unknown names.
>
> **Why:** A green `validate` proves only that your code is structurally consistent; only a real plan against the target subscription exposes external constraints.

### Question 8

Write the CLI sequence that plans to a saved file, inspects it, and applies exactly that file. Why apply the file instead of a fresh `terraform apply`?

> [!success]- Show solution
> **Answer:** `terraform plan -out=tfplan`, then `terraform show tfplan`, then `terraform apply tfplan`. Applying the file guarantees that the plan you reviewed is the plan that executes.
>
> **Why:** A fresh `terraform apply` recomputes a plan and may silently include changes merged or drifted between review and execution, while the saved binary plan freezes the exact reviewed actions.

## References

1. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). https://doi.org/10.1007/978-3-642-45065-5_19
2. A. B. Kahn (1962). *Topological Sorting of Large Networks.* Communications of the ACM, 5(11), 558–562. https://doi.org/10.1145/368996.369025
3. R. Shambaugh, A. Weiss, and A. Guha (2016). *Rehearsal: A Configuration Verification Tool for Puppet.* ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI 2016). https://doi.org/10.1145/2908080.2908083
4. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409

**Next chapter:** [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth|3. Setup, providers, and Azure auth]] installs and pins the toolchain, decodes version constraints and the lock file, dissects the `azurerm` provider, and climbs the four-rung Azure authentication ladder to your first real deployment.
