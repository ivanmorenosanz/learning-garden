---
tags: [terraform, azure, iac, devops, learning, state, import, moved, removed, drift, refactoring]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Terraform at Scale (Glenn), Ch. 5 — moved, removed, import, and module refactoring; Ch. 11 — state surgery and recovery procedures"
  - "Mastering Terraform (Tinderholt), Ch. 16–17 — importing existing Azure environments, aztfexport, Terraformer, quotas, and breakfix"
  - "Terraform in Depth (Hafner), Ch. 5–6 — graph, state surgery preference order, and drift taxonomy"
  - "Terraform: Up and Running (Brikman), Ch. 4–5 — modules, count versus for_each, and refactoring traps"
  - "https://developer.hashicorp.com/terraform/language/block/moved"
  - "https://developer.hashicorp.com/terraform/language/block/import"
  - "https://developer.hashicorp.com/terraform/language/block/removed"
  - "https://developer.hashicorp.com/terraform/language/import/generate-config"
  - "Bhagvanthakur, S. (2026). Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection. IEEE IC2E / arXiv:2608.18173. https://doi.org/10.48550/arXiv.2608.18173"
  - "Hummer, W., Rosenberg, F., Oliveira, F., and Eilam, T. (2013). Testing Idempotence for Infrastructure as Code. ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19"
  - "Rahman, A., Farhana, E., Parnin, C., and Williams, L. (2020). Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts. IEEE/ACM ICSE 2020. https://doi.org/10.1145/3377811.3380409"
  - "Nguyen, P. T. et al. (2026). TerraRepair: A Tool-Grounded LLM Agent for Infrastructure-as-Code Repair. arXiv:2607.11390. https://doi.org/10.48550/arXiv.2607.11390"
---

# 04 — State surgery, refactoring, import, and drift

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Engine and State]] · Prev: [[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State|State isolation, workspaces, and cross-state]] · Next: [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting|Debugging, logging, and troubleshooting]]

> [!abstract] Abstract
> State surgery is the disciplined transformation of Terraform's address-to-resource mapping so that refactoring, adoption, and retirement of infrastructure occur without destroying existing cloud objects. This note formalizes address remapping as a bijection over state addresses, enforced by declarative `moved` blocks, and defines configuration drift as the divergence $\Delta_{\text{drift}} = S_{\text{cloud}} \ominus S_{\text{state}}$ between observed cloud attributes and stored state [2]. It compares declarative `moved`, `removed`, and `import` blocks with imperative state subcommands and manual JSON edits along a preference ladder graded by reviewability and blast radius, while empirical defect-taxonomy work explains why dependency and configuration-data faults dominate brownfield adoption [3]. The thesis is that every safe migration — from `count` to `for_each`, from monolith to module, or from manual portal action to managed resource — is governed by one invariant: the post-change plan must be empty before and after cleanup, and risk-weighted drift triage and graph-grounded tooling accelerate convergence toward that state [1], [4].

**In one sentence:** State surgery is the disciplined practice of changing Terraform's memory — the mapping from code addresses to real Azure resources — so refactoring, import, or retirement proceeds without destroying and recreating real resources.

The governing rule is concise: **renaming code does not rename reality; Terraform matches state addresses, so every refactor needs an explicit `moved`, `import`, or `removed` instruction or Terraform plans to destroy what was meant to be kept.**

State splitting and addressing such as `azurerm_resource_group.app["prod"]` are already established. This note covers the moment every long-lived Azure estate eventually reaches: the code needs a new shape, the cloud already has real resources, and the only safe question is how to move Terraform's memory from the old address to the new one — or to bind it to a resource Terraform has never managed (see Figure 1).

```mermaid
flowchart TB
    subgraph T["State triplet (must converge to an empty plan)"]
        C["Codebase: desired addresses and attributes"]
        S["State: address to Resource ID plus cached attributes"]
        R["Reality: Azure objects and live attributes"]
        C <-->|"plan / apply"| S
        S <-->|"refresh reads / writes"| R
    end
    M["moved block: bijective address remap"] --> S
    I["import block: bind unmanaged Resource ID"] --> S
    REM["removed block: unbind without destroy"] --> S
    DR["Drift delta: S_cloud minus S_state"] -.-> R
    DR -.-> S
```

*Figure 1: The state triplet and the three declarative surgery primitives; drift represents divergence between observed cloud attributes and stored state, while `moved`, `import`, and `removed` rewrite the address-to-resource mapping.*

> [!info] New to state addresses?
> Consider a state address like a labeled shelf slot in a warehouse, and the Azure Resource ID like the serial number printed on the actual box. Terraform finds a box by its shelf slot, not by reading the serial number first. If the shelf is relabeled in code but nothing is said about the slot, Terraform assumes the old box should be thrown away and a new box ordered, even though the identical box is sitting right there.

## 1. Why HCL refactoring is not cloud refactoring

In ordinary software, renaming a variable is free because nothing outside the program remembers the old name. In Terraform, renaming a resource in HCL changes its **state address**, and that address is the join key between code and a real Azure resource that may hold production data. Terraform therefore treats a bare rename as two independent facts: the object at the old address no longer exists in code, so it should be destroyed, and the object at the new address is new, so it should be created.

That behavior is dangerous precisely where it looks most innocent. Moving a storage account, a Key Vault, or a virtual network block into a child module is a pure code tidy-up in the editor, yet without a `moved` block the plan will propose destroying the real network and recreating it empty. Reviewers who read only the diff and not the plan summary will miss the word "destroy" that matters.

**Bad:** Moving `azurerm_storage_account.this` into a new `storage` module with no instruction, and the next apply tears down production storage. **Good:** Adding one declarative block that tells Terraform the old address and the new address are the same object, so the plan shows only a move.

```hcl
moved {
  from = azurerm_storage_account.this
  to   = module.storage.azurerm_storage_account.this
}
```

> [!question]- Think first: You move `azurerm_key_vault.main` into `module.security`. The plan shows one destroy and one create. What went wrong, and what block fixes it?
> **Solution:** Terraform matches resources by state address, so moving the block changed the address. Add a `moved` block from the old address to the new one; the corrected plan should show a move with zero destroys before you apply.

The rule generalizes: **every address change is a state migration, not a text edit.** That includes moving between `count` and `for_each`, moving a resource into or out of a module, renaming a resource label, and moving a `for_each` key. In each case the mapping is written down in code, the plan is reviewed until it shows no destroy for that object, the change is applied, and only then is the temporary instruction cleaned up where the procedure requires it.

> [!warning] Production trap
> The most expensive Terraform accident is not a failed apply; it is a successful apply that destroyed a stateful resource someone only meant to rename. Always read the plan summary line — the counts of resources to add, change, and destroy — before approving any refactor, and treat an unexpected "destroy" on a database, storage account, or network as a stop sign, not a detail.

## 2. The state surgery preference ladder

Hafner (Terraform in Depth, Ch. 6) ranks surgery mechanisms from safest and most reviewable to most dangerous, and Glenn (Terraform at Scale, Ch. 5 and Ch. 11) applies the same ranking at enterprise scale. The highest rung that solves the problem is always used, and escalation happens only with a recorded reason.

*Table 1: State surgery preference ladder — use the highest rung that works; manual JSON editing is the last resort, never the default.*

| Rung | Mechanism | Survives review in Git? | Blast radius if wrong |
|---|---|---|---|
| 1 — Declarative blocks | `moved {}`, `removed {}`, `import {}` in `.tf` files | Yes — planned, reviewed, and auditable | Small — the plan shows the intent before apply |
| 2 — CLI subcommands | `terraform state mv`, `state rm`, `import`, `push` | Only if you record the command in a runbook or ticket | Medium — acts immediately on state, bypasses the plan review |
| 3 — Manual JSON edit | Hand-edit the state file, then `state push` | No — invisible unless you invent your own audit trail | Large — a typo can corrupt the whole state object silently |

Figure 2 visualizes the escalation decision behind Table 1. The ladder is sometimes summarized as **Declarative Blocks > CLI Subcommands > Manual JSON**. Declarative blocks win because they are versioned, they participate in the normal plan-and-review cycle, and a second engineer can replay the reasoning months later. CLI subcommands are legitimate for one-off repairs, but they leave no trace in code, so they must be paired with a ticket, a transcript, and an immediate empty-plan verification.

```mermaid
flowchart TD
    A["Address or binding change needed"] --> B{"Can a moved, import, or removed block express it?"}
    B -->|"Yes"| C["Rung 1: declarative block (Git-reviewed plan)"]
    B -->|"No: one-off emergency"| D["Rung 2: CLI state subcommand (ticket + backup)"]
    D --> E{"Is a validated state rewrite unavoidable?"}
    E -->|"No"| F["Apply narrow change; verify empty plan"]
    E -->|"Yes: last resort"| G["Rung 3: manual JSON edit + serial bump + push"]
```

*Figure 2: Escalation path through the state surgery preference ladder — declarative blocks first, CLI subcommands with full audit trail second, manual JSON editing only as a documented last resort.*

> [!question]- Think first: A one-off fix needs `terraform state mv`. Which rung of the surgery ladder is that, and what must accompany it?
> **Solution:** Rung 2 — CLI subcommands act immediately on state and leave no trace in Git. Pair with a ticket or runbook transcript, a `state pull` backup, and an immediate empty-plan verification. Prefer rung 1 declarative `moved` blocks when possible.

Manual JSON editing sits at the bottom for a concrete reason: the state file is a versioned JSON document with a `serial` number and a `lineage` UUID, and hand edits easily break invariants that Terraform does not validate. If rung 3 is ever reached, state is backed up with `terraform state pull` first, the JSON is validated, the `serial` is bumped so the version wins, and a refresh-only plan verifies the result before anyone applies real changes.

> [!tip] Expert corner
> Treat every state operation like a database migration: enumerate the affected addresses with `terraform state list`, snapshot state, make one narrow change, prove the plan is empty, and only then clean up. Glenn's enterprise procedures in Section 9 always end with the same gate — an empty plan on both the old and the new shape — because "the apply succeeded" is not evidence that the mapping is correct.

## 3. Refactoring with moved blocks

A `moved` block declares that an object previously managed at one address should now be managed at another address, with no change to the real Azure resource. Terraform evaluates `moved` blocks during planning, rewrites state addresses to match, and reports the move in the plan so reviewers can confirm that nothing is being destroyed. A `moved` block that references an address absent from state is a harmless no-op, which makes these blocks safe to leave in published modules.

Formally, let $A_{\text{old}}$ be the set of state addresses before a refactor and $A_{\text{new}}$ the set after it. A set of `moved` blocks defines an address mapping $\mu: A_{\text{old}} \to A_{\text{new}}$ that must be a bijection — injective (no two old addresses collapse onto one new address) and surjective onto the moved addresses — such that object identity is preserved:

$$\mu: A_{\text{old}} \xrightarrow{\;\sim\;} A_{\text{new}}, \qquad \text{state}'[\mu(a)] = \text{state}[a], \qquad \text{ID}(\mu(a)) = \text{ID}(a)$$

Here $A_{\text{old}}$ and $A_{\text{new}}$ are the address sets, $\mu(a)$ is the new address assigned to old address $a$, $\text{state}[a]$ is the stored object at address $a$, and $\text{ID}(a)$ is the immutable Azure Resource ID bound to that object. The identity equation $\text{ID}(\mu(a)) = \text{ID}(a)$ is the formal statement that a move survives refactoring without a destroy, while bijectivity ($|A_{\text{old}}| = |A_{\text{new}}|$ over the moved subset) forbids merging two tracked objects into one address, which Terraform rejects as an inconsistent mapping.

### 3.1 Migrating from count to for_each

The classic Azure refactor replaces numeric indices with stable string keys, because `count` addresses shift when a middle element is inserted or removed. Without a `moved` block, converting `azurerm_network_security_rule.rules[0]`, `[1]`, and `[2]` to `for_each` keys plans to destroy every rule and recreate it, which for a network security group means a window with missing rules.

**Bad:** Converting iteration styles with no mapping silently recreates every instance. **Good:** The old-to-new mapping is stated explicitly, one block per moved instance, and the plan shows moves instead of destroys.

```hcl
moved {
  from = azurerm_network_security_rule.rules[0]
  to   = azurerm_network_security_rule.rules["allow-https"]
}

moved {
  from = azurerm_network_security_rule.rules[1]
  to   = azurerm_network_security_rule.rules["allow-ssh-admin"]
}

moved {
  from = azurerm_network_security_rule.rules[2]
  to   = azurerm_network_security_rule.rules["allow-app-port"]
}
```

When the collection is large, the `moved` blocks are generated mechanically from the old index order and the intended key order, the generated file is reviewed like any other code, and the blocks are deleted only after the apply has settled — or left in place, since a `moved` block whose `from` address no longer exists does nothing.

### 3.2 Moving resources into child modules

Extracting a group of resources into a reusable child module follows the same pattern, with module prefixes added to both addresses. Glenn's 13-step extraction procedure (Terraform at Scale, Ch. 11) is exactly this: create the module, wire inputs and outputs, add `moved` blocks for each resource, and require a no-change plan before merging.

```hcl
moved {
  from = azurerm_virtual_network.main
  to   = module.network.azurerm_virtual_network.main
}

moved {
  from = azurerm_subnet.app
  to   = module.network.azurerm_subnet.this["app"]
}

moved {
  from = azurerm_subnet.data
  to   = module.network.azurerm_subnet.this["data"]
}
```

Notice what did not change: no Azure argument value changed, the resource group and location stayed identical, and the plan should report only state moves. If the plan also proposes updates, an argument changed at the same time as the address, which mixes two risks in one change; split them into two reviewed steps so a rollback stays simple.

## 4. Retiring resources with removed blocks

A `removed` block (Terraform 1.7 and later) drops an object from state without Terraform destroying the real resource — unless destruction is explicitly requested. Every `removed` block must contain a `lifecycle` sub-block that states intent, because silently deleting a state entry or silently destroying a production resource are both unacceptable defaults.

The orphan pattern is the common Azure case: a resource is handed to another team, another root module, or a manual process, and Terraform must forget it while leaving the real object running.

```hcl
removed {
  from = azurerm_storage_account.legacy_reports

  lifecycle {
    destroy = false
  }
}
```

Setting `destroy = false` removes the address from state and leaves the storage account untouched, so the next plan no longer manages it. Setting `destroy = true` (the explicit choice) schedules the real resource for deletion through the normal plan, which is the safe way to retire infrastructure that genuinely should be gone when the block is removed from code.

**Bad:** Deleting the resource block and running `state rm` from a laptop with no record, then discovering weeks later that nobody owns the orphaned account. **Good:** Committing the `removed` block with `destroy = false`, reviewing the plan showing the removal, applying it, and handing the resource to its new owner by name, Resource ID, and change ticket.

> [!warning] Production trap
> `removed` with `destroy = false` creates an **unmanaged** resource: Terraform will never again warn about it, bill it, or clean it up. Orphans are how estates accumulate mystery storage accounts and forgotten Key Vaults, so every orphaning needs a named new owner and a follow-up import or decommission date recorded outside Terraform.

## 5. Adopting existing resources with import blocks

A declarative `import` block (Terraform 1.5 and later) binds an existing Azure resource to a code address during planning, using its Azure Resource ID. This is the GitOps-friendly replacement for the imperative `terraform import` command, because the intent lives in a pull request that reviewers can see before anything changes.

```hcl
import {
  to = azurerm_storage_account.reports
  id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-app-prod-euwe/providers/Microsoft.Storage/storageAccounts/sttfreportsprod001"
}
```

> [!question]- Think first: An `import` block adopts a storage account in prod. Why does the two-pull-request pattern remove the block in a second PR?
> **Solution:** Import blocks carry environment-specific Resource IDs and are adoption scaffolding; removing them keeps the config reusable for staging and leaves pure desired state, while each PR still has one rollback story.

The import is a two-step contract: add the block and the matching resource block, run a plan that should show the import with no destructive change, apply it, then remove the `import` block so the configuration is reusable across environments. Leaving import blocks in place is not fatal for a single root module, but it sabotages reuse, because the next environment would attempt to import the same hardcoded ID again.

### 5.1 Importing many resources with for_each

When whole families are adopted — storage containers, NSG rules, role assignments — `for_each` on the import block keeps the mapping data-driven instead of generating dozens of near-identical blocks. The `id` expression may read variables, locals, and data sources, which lets one import pattern serve every environment through its tfvars file.

```hcl
import {
  for_each = var.existing_containers
  to       = azurerm_storage_container.reports[each.key]
  id       = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-app-prod-euwe/providers/Microsoft.Storage/storageAccounts/sttfstateprod001/blobServices/default/containers/${each.key}"
}
```

### 5.2 Generating configuration with -generate-config-out

For a first adoption the resource block itself is often needed, not just the binding. Running `terraform plan -generate-config-out=generated.tf` makes Terraform write a starter configuration file for imported resources that have no matching block yet, which is then reviewed, parameterized, and moved into the real files.

**Bad:** Generating configuration for a Key Vault, committing it unchanged, and discovering it contains raw identifiers, useless `depends_on` entries, and a private value that should have been a sensitive variable all along. **Good:** Generating, then editing — never committing generated output verbatim.

Generated files are scaffolding: keep the resource types and the nesting structure, replace literals with variables and locals, delete generated `depends_on` bloat that has no graph meaning, and run `terraform plan` until it is empty before merging. Rahman et al. [3] classify configuration-data and dependency defects among the eight recurring Infrastructure-as-Code (IaC) defect categories, and unedited generator output concentrates both — hardcoded literals are configuration-data defects, while spurious `depends_on` entries distort the dependency graph.

### 5.3 Identity-based imports in Terraform 1.12

Terraform 1.12 adds **identity-based import**, where a provider that defines an identity schema for a resource lets you import by structured identity attributes instead of by the opaque `id` string. Where the provider supports it, the `identity` argument replaces fragile string parsing with named fields, and generated configuration can emit identity values directly.

```hcl
import {
  to = azurerm_resource_group.adopted

  # Illustrative shape; exact identity keys depend on the provider's identity schema.
  identity = {
    subscription_id     = "00000000-0000-0000-0000-000000000000"
    resource_group_name = "rg-app-prod-euwe"
  }
}
```

Identity import is opt-in per resource type: if the provider has not defined an identity schema for that type, `id` remains in use. Do not mix both arguments in one block, and check the provider documentation for which Azure resources expose identity before standardizing a team pattern on it.

### 5.4 The two-pull-request GitOps pattern

Mastering Terraform (Tinderholt, Ch. 16) prescribes a two-pull-request pattern that enterprise teams adopt widely. Pull request one adds the resource blocks and `import` blocks and applies them, proving with an empty follow-up plan that Terraform now owns the resources; pull request two removes the now-redundant `import` blocks so the code is environment-portable again.

This sequence matters because the import block is scaffolding, not architecture. A configuration that still contains production IDs in import blocks cannot be reused for staging, cannot be reviewed as pure desired state, and will fail confusingly when someone copies the folder. Separating the adoption change from the cleanup change gives each pull request one purpose and one rollback story.

> [!tip] Expert corner
> Schedule adoption pull requests the way database migrations are scheduled: one resource family at a time, a pre-change `state pull` backup stored with the ticket, and a verification plan that must print "No changes" after the import apply. If the verification plan proposes updates, stop and fix the configuration — accepting a surprise update during adoption quietly rewrites production to match a guess.

## 6. Brownfield Azure adoption: Resource IDs, aztfexport, and scalpel import

Most enterprise Azure estates were built by portal, script, and incident response long before Terraform arrived. Brownfield adoption means binding Terraform to those existing resources, and Azure helps because every resource ID is a self-describing path.

### 6.1 Anatomy of an Azure Resource ID

An Azure Resource ID reads left to right from the broadest scope to the most specific object, so it can be deconstructed without any lookup call.

```text
/subscriptions/{subscriptionId}
/resourceGroups/{resourceGroupName}
/providers/{resourceProviderNamespace}/{resourceType}/{resourceName}
/{childType}/{childName}
```

```text
/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-app-prod-euwe/providers/Microsoft.Storage/storageAccounts/sttfstateprod001/blobServices/default/containers/tfstate
```

In that example the resource provider is `Microsoft.Storage`, the type is `storageAccounts`, and the child types `blobServices` and `containers` nest inside it. The practical payoff is speed: given any ID from the portal, the CLI, or a cost report, the subscription, resource group, provider resource type, and therefore the Terraform resource type (`azurerm_storage_container` in this case) are already known.

### 6.2 aztfexport versus Terraformer versus scalpel import

Two generators dominate Azure brownfield work, and they differ mainly in output shape and maintenance state. **aztfexport** is the Azure-native export tool: it walks a resource group or a whole subscription and generates `azurerm` configuration, filling gaps with `azapi` resources where the `azurerm` provider has no type yet, which makes its output more complete for unusual resources. **Terraformer** is the older multi-cloud importer (`terraformer import azure --resources=...`) that generates broadly serviceable code but tends to emit more literal-heavy output that needs heavier cleanup before it plans cleanly.

*Table 2: Brownfield adoption tools — choose by output quality and cleanup cost, not by novelty.*

| Approach | How it works | Strength | Cost you must budget for |
|---|---|---|---|
| `aztfexport` | Exports a resource group or subscription to `azurerm` plus `azapi` polyfill resources | Azure-native; handles types `azurerm` lacks | Generated-code debt; variable extraction still required |
| Terraformer | Multi-cloud importer with per-service resource selection | Mature; useful outside Azure | Older output style; more manual cleanup on Azure estates |
| Scalpel import | Write each resource block by hand, import it, then iterate on the plan diff | Cleanest possible code; you learn every attribute | Slow — hours for large resource groups |

The scalpel approach — empty resource block, import, plan, fix one diff at a time — is the slowest and produces the best code, because every retained attribute was a deliberate decision. Generator output is a starting point with known debt: hard-coded values where variables belong, write-only secrets that cannot be read back and therefore break validation, and `depends_on` clutter that adds no graph value. Cleaning that debt is not optional polish; unclean generated code produces perpetual diffs that poison drift detection for years.

**Good:** Running `aztfexport` into a scratch folder, harvesting the resource inventory and ID list, then writing hand-parameterized blocks in the real module and importing through reviewed pull requests.

```bash
aztfexport resource-group rg-app-prod-euwe --output-dir ./adopted-rg-app-prod-euwe
terraform state list
```

## 7. CLI state commands and lock recovery

Declarative blocks should carry routine refactors, but the CLI vocabulary remains necessary for inspection, emergencies, and provider migrations. Table 3 is the command set actually used in practice; notice how many of them are read-only or dry-run-first, which is the safety pattern to copy.

*Table 3: The state CLI surface, ordered from inspection to surgery.*

| Command | What it does | Safety note |
|---|---|---|
| `terraform state list` | Prints every managed address in state | Read-only; your first move in any incident |
| `terraform state show <address>` | Prints one object's stored attributes | Read-only; safe to paste into tickets after scrubbing secrets |
| `terraform state mv -dry-run <from> <to>` | Reports what a move would do | Always dry-run first; drop `-dry-run` only after review |
| `terraform state rm -dry-run <address>` | Reports what a removal would do | Forgetting is not deleting — the Azure resource survives |
| `terraform state pull > backup.tfstate` | Downloads a copy of state | Your backup before any rung-2 or rung-3 surgery |
| `terraform state push <file>` | Uploads a state file | Refuses lineage mismatch or older serial without `-force` |
| `terraform providers` / `state replace-provider` | Re-homes objects across provider addresses | Rare; needs an approval prompt and a backup |
| `terraform import <address> <id>` | Legacy imperative adoption | Prefer `import` blocks; keep CLI import for emergencies |

### 7.1 Recovering an orphaned lock with force-unlock

State locking serializes writers, so a canceled apply, a killed pipeline runner, or a crashed laptop can leave an **orphaned lock** that blocks every subsequent run. Recovery starts with proof, not force: confirm no Terraform process or pipeline job is legitimately running against that state, check who holds the lock if the backend reports the holder, and snapshot state with `state pull` before touching anything.

Only then is the lock released with the lock ID the backend itself reported, because `force-unlock` trusts the supplied ID as evidence that this specific stale lock is intended.

```bash
terraform plan
terraform force-unlock 8f3e2a10-1234-5678-abcd-0123456789ab
terraform plan -refresh-only
```

> [!warning] Production trap
> `terraform force-unlock` never checks whether another run is active — it cannot, because the lock file is the coordination mechanism. Running it against a live apply invites two writers corrupting one state object, so the confirmation step is the entire safety of the command; if the holder cannot be proven dead, the lock is not unlocked.

## 8. Drift: taxonomy, detection, and triage

**Drift** means the three-way agreement among code, state, and reality has broken: the real Azure resource no longer matches what state expects, or state no longer matches what code declares. Hafner's four-class taxonomy (Terraform in Depth, Ch. 6) identifies which repair is safe for each cause, and Glenn adds the operational rule that drift which is not classified becomes drift that cannot be trusted.

Formally, let $S_{\text{cloud}}$ be the attribute-value map observed from Azure during refresh and $S_{\text{state}}$ the attribute-value map recorded in the state file. The drift delta is

$$\Delta_{\text{drift}} = S_{\text{cloud}} \ominus S_{\text{state}} = \{\, (a, v) \in S_{\text{cloud}} : (a, v) \notin S_{\text{state}} \,\} \cup \{\, (a, v) \in S_{\text{state}} : (a, v) \notin S_{\text{cloud}} \,\}$$

where $(a, v)$ denotes an attribute name $a$ paired with its value $v$ and $\ominus$ denotes the attribute-wise symmetric difference between the two maps. Triplet agreement requires $S_{\text{code}} = S_{\text{state}} = S_{\text{cloud}}$, which is equivalent to $\Delta_{\text{drift}} = \varnothing$; an empty refresh-only plan therefore witnesses both zero drift and the idempotence property $f(f(S)) = f(S)$ that Hummer et al. [2] formalize for IaC convergence.

Bhagvanthakur [1] shows that not every element of $\Delta_{\text{drift}}$ carries equal risk: attribute-level severity taxonomies separate benign divergence (tags, cosmetic canonicalization) from high-impact security or availability divergence (public network access, missing encryption, reduced availability zones). Table 4 retains Hafner's causal four-class taxonomy, and Bhagvanthakur's severity lens complements it by prioritizing which delta elements demand immediate remediation rather than routine codification.

*Table 4: Four classes of drift and the repair each class deserves.*

| Class | Typical Azure example | Correct response |
|---|---|---|
| Accidental manual | Someone raises a VM size in the portal during an incident | Revert through Terraform or codify immediately; find out why the portal path exists |
| Intentional manual | On-call adds an NSG rule at 02:00 to unblock a release | Codify it in code the same morning, or freeze Terraform until you do |
| Conflicting automated | A data source now returns a new image; an autoscale policy adjusts replica count | Choose apply or ignore: codify the new value, or `ignore_changes` the externally managed attribute |
| Terraform errors | Apply created the resource but died before saving state | Import the created-but-untracked resource, or delete it manually and refresh-only plan |

Figure 3 presents the triage decision as a flowchart. Graph-grounded repair research supports this procedural posture: Nguyen et al. [4] demonstrate that automated Terraform repair grounded in local dependency graphs and provider schemas markedly improves fix accuracy, and the manual triage loop below applies the same principle by inspecting state addresses and live Azure attributes before editing configuration.

```mermaid
flowchart TD
    A["Plan shows unexpected diff"] --> B{"Does the real resource match code intent?"}
    B -->|"No: someone changed Azure by hand"| C["Codify the change or revert it via Terraform"]
    B -->|"Yes: Azure changed it for you"| D["Codify the new value or add ignore_changes"]
    B -->|"Unsure"| E["state list + show + Azure read"]
    E --> C
    C --> F["Plan must be empty before you merge"]
    D --> F
```

*Figure 3: Drift triage flowchart — distinguish manual divergence from automated convergence and classify before repairing.*

### 8.1 Detecting drift with a scheduled plan

Because Terraform the CLI does not monitor anything continuously, drift is detected by running plans on a schedule and treating the exit code as data. The `-detailed-exitcode` flag upgrades `terraform plan` from a boolean (success or failure) to a three-way signal: `0` means no drift, `1` means the plan itself errored, and `2` means changes are present.

```bash
terraform plan -detailed-exitcode -refresh-only -no-color
echo $?
```

> [!question]- Think first: A nightly `terraform plan -detailed-exitcode` exits 2 with a tag-only diff on a VM. Which drift class is this, and what are the two durable fixes?
> **Solution:** Conflicting-automated drift from an external process; either codify the externally applied value in Terraform or add `ignore_changes` for that attribute so the plan returns to exit code 0.

In automation those codes map directly to behavior: exit `0` closes the check silently, exit `2` opens or updates a drift issue with the plan attached, and exit `1` pages the owner because the pipeline itself is broken. `-refresh-only` is used for pure detection, because a detection job must never propose — let alone apply — infrastructure changes; remediation is a separate, reviewed pull request.

> [!tip] Expert corner
> Alert on exit `2` trends, not single occurrences. A state that drifts every Tuesday at the same time is usually an automated Azure process (policy remediation, autoscale, a maintenance job) doing legitimate work outside Terraform, and the durable fix is to codify that contract with `ignore_changes` or a data source — not to keep reverting it weekly.

## 9. Glenn's four enterprise recovery runbooks

Glenn (Terraform at Scale, Ch. 11) gives four worked recovery procedures for estates that outgrew their original shape. All four share one skeleton — enumerate addresses, plan on both sides, move or import, require an empty plan, clean the old shape, require an empty plan again, then merge — and all four are gated on a **no-change plan**, because that plan is the only proof that code, state, and reality agree in the new shape.

Runbook 1 — **Extract resources into a shared module:** pick the primary resources, create the module repository, wire inputs and outputs, rewrite addresses with `moved` blocks (or `state mv` through a wildcard job), validate a no-change plan on a feature branch, and only then merge.

Runbook 2 — **Split one state into two:** create the new backend, capture `terraform state list` from the combined state, import each address into the new state, require `terraform plan` with no changes, remove the addresses from the old state with `state rm -dry-run` first, require a no-change plan again, and clean up unused state promptly.

Runbook 3 — **Convert a static project into a reusable multi-environment project:** parameterize environment-specific values into variables, supply the backend per environment with `-backend-config`, give each environment its own tfvars file, and verify an empty plan per environment before promoting the pattern.

Runbook 4 — **Import untracked resources:** enumerate what Azure actually has through inventory and audit data, delete anything that should not exist instead of encoding garbage, add resource blocks (converting `count` to `for_each` where the estate warrants it), import, require an empty plan, and merge.

> [!important]
> Every runbook above has the same non-negotiable gate: **the plan must be empty** in the new shape before cleanup, and empty again after cleanup. An apply that "succeeded" with unexpected updates or destroys is a failed migration, however green the pipeline looks, and Glenn's procedures treat it that way.

**Bad:** Splitting a state over a weekend, leaving it half-moved on Monday, and spending the week unsure which backend owns each subnet. **Good:** Scheduling one narrow change window through a wildcard job, verifying empty plans on both states inside the window, and finishing — or rolling back from the `state pull` backup — before walking away.

## Key takeaways

- A bare rename or module move in HCL plans as destroy plus create, because Terraform matches resources by state address, not by Azure identity; `moved` blocks encode the bijection $\mu: A_{\text{old}} \xrightarrow{\sim} A_{\text{new}}$ that preserves $\text{ID}(\mu(a)) = \text{ID}(a)$.
- Prefer declarative surgery (`moved`, `removed`, `import`) over CLI state commands, and CLI commands over manual JSON edits; each step down the ladder trades reviewability for speed.
- `moved` blocks migrate `count` to `for_each` and resources into child modules without touching real Azure resources, and they are safe no-ops when the old address is absent.
- `removed` blocks with `lifecycle { destroy = false }` orphan a resource deliberately; pair every orphan with a named new owner.
- `import` blocks, `for_each` imports, `-generate-config-out`, and Terraform 1.12 identity imports make brownfield adoption reviewable, and the two-pull-request pattern keeps scaffolding out of reusable code.
- `aztfexport` beats Terraformer on Azure completeness, but scalpel import produces the cleanest code; generated configuration always carries cleanup debt concentrated in configuration-data and dependency defects.
- Classify drift before repairing it using $\Delta_{\text{drift}} = S_{\text{cloud}} \ominus S_{\text{state}}$ together with a severity lens, detect it on a schedule with `plan -detailed-exitcode` (0 = clean, 1 = error, 2 = changes), and gate every Glenn recovery runbook on an empty plan.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

You renamed `azurerm_storage_account.this` to `azurerm_storage_account.main` and the plan offers one destroy and one create. What is the correct fix, and what must the corrected plan show?

> [!success]- Show solution
> **Answer:** Add `moved { from = azurerm_storage_account.this, to = azurerm_storage_account.main }`, then require a plan that shows only the state move with zero destroys before you apply, because the address — not the Azure resource — is what changed.
>
> **Why:** Terraform matches resources by state address; without the mapping it sees an orphaned old address to delete and a new one to create.

### Question 2

A team needs Terraform to stop managing a storage account that another team will own. Which rung of the ladder fits, and what trap must the change ticket record?

> [!success]- Show solution
> **Answer:** Use a `removed` block with `lifecycle { destroy = false }` on rung 1, and record the new owner plus an import-or-decommission date, because the resource becomes unmanaged the moment the block applies.
>
> **Why:** The declarative block is reviewed in plan and leaves the real resource running, while the orphan needs an explicit owner and follow-up date outside Terraform.

### Question 3

Why does the two-pull-request import pattern remove `import` blocks in the second pull request instead of leaving them forever?

> [!success]- Show solution
> **Answer:** Import blocks contain environment-specific IDs and adoption scaffolding; leaving them breaks reuse for other environments and hides the pure desired state, so adoption and cleanup are reviewed as separate changes.
>
> **Why:** A reusable root must describe desired state only; the hardcoded Resource ID would attempt the same import in every environment.

### Question 4

`aztfexport` generated your Key Vault configuration, but the plan refuses to go quiet. Name two pieces of generated-code debt you expect to repair by hand.

> [!success]- Show solution
> **Answer:** Hard-coded literals that should be variables or locals, and read-back problems such as write-only secrets plus useless generated `depends_on` entries — all of which scalpel import avoids by construction.
>
> **Why:** Unedited generated code creates perpetual diffs and embeds environment-specific values, poisoning drift detection until it is parameterized.

### Question 5

A scheduled `terraform plan -detailed-exitcode` returns `2` every night with a tag-only diff on a virtual machine. Which drift class is this, and what are your two durable fixes?

> [!success]- Show solution
> **Answer:** Conflicting-automated drift, where an external process owns the attribute; either codify the externally applied value in Terraform, or add `ignore_changes` for the attribute so the plan stays at exit code `0`.
>
> **Why:** The platform process is legitimate but not representing desired state in code; codifying the contract or documenting the external owner removes the nightly noise.

### Question 6

Pipeline logs show "Error acquiring the state lock" and nobody can deploy. Walk the safe recovery sequence in order.

> [!success]- Show solution
> **Answer:** Prove no legitimate run is active, snapshot state with `terraform state pull`, release only the reported lock ID with `terraform force-unlock`, then run `terraform plan -refresh-only` to reconcile state with reality before resuming normal applies.
>
> **Why:** `force-unlock` never checks for a live holder, so proving the owner is dead is the entire safety; refresh-only confirms the triplet before anyone writes again.

## References

1. S. Bhagvanthakur (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* IEEE IC2E / arXiv:2608.18173. https://doi.org/10.48550/arXiv.2608.18173
2. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). https://doi.org/10.1007/978-3-642-45065-5_19
3. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409
4. P. T. Nguyen et al. (2026). *TerraRepair: A Tool-Grounded LLM Agent for Infrastructure-as-Code Repair.* arXiv:2607.11390. https://doi.org/10.48550/arXiv.2607.11390

**Next chapter:** [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting|Debugging, logging, and troubleshooting]] shows you how to make Terraform explain itself — verbose logs, the console, graph rendering, and the Azure breakfix playbook — when a plan or apply misbehaves.
