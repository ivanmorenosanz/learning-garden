---
tags: [terraform, azure, iac, devops, learning, dag, dependencies, lifecycle, check-blocks, plan-modes]
created: 2026-12-16
updated: 2026-12-18
source:
  - "Terraform in Depth (Hafner), Ch. 5 — the plan/DAG, graph command, plan modes, replace, targeting, parallelism, and the six planning pitfalls; Ch. 2.7 and Ch. 10.6 — lifecycle meta-arguments, preconditions/postconditions, and check blocks"
  - "Mastering Terraform (Tinderholt), Ch. 2 — the Azure Key Vault depends_on teaching example and meta-arguments; Ch. 10 — the RBAC Key Vault model"
  - "HashiCorp Terraform Associate (003) Exam Guide (Dhanasekaran and Gowda), Ch. 3, Ch. 6, and Ch. 10 — implicit versus explicit dependencies, plan flags, and the validations trio"
  - "https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle"
  - "https://developer.hashicorp.com/terraform/language/block/check"
  - "Terraform in Depth (Hafner), Ch. 6 — terraform_data bridge trick for replace_triggered_by"
---

# 01 — DAG, dependencies, lifecycle, and checks

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Engine and State]] · Prev: [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources|Utility providers and state-only resources]] · Next: [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend|State internals and the Azure remote backend]]

**In one sentence:** Terraform derives the execution order from your attribute references — a directed acyclic graph (DAG) of resource, data, provider, and meta nodes — and you override that order only for real dependencies the references cannot express, such as Key Vault data-plane grants and Entra ID propagation lag.

If you remember only one thing: **References order the graph; `depends_on` is only for hidden dependencies.** Prefer wiring one resource's attribute into another, because the reference both passes the value and creates the edge. Reach for `depends_on` only when the dependency is real but cannot be referenced directly, and treat any need for `-target` to force an order as proof that the module boundary is wrong.

You finished the language notes able to iterate, transform values, and persist side effects in state. The engine question now sits in front of you: when Terraform reads that configuration, in what order do the Azure API calls actually run, how do you change that order deliberately, and how do you stop a replacement from cascading through resources you never meant to touch? This note answers those three questions in sequence, then closes with the six planning pitfalls Hafner catalogs in Chapter 5 of *Terraform in Depth*.

> [!info] New to dependency graphs?
> Think of a cooking recipe where steps name each other's outputs: you cannot whisk the eggs before cracking them, because the whisk step needs the cracked eggs as inputs. A DAG ("directed acyclic graph") is that recipe idea formalized: each **node** is a step, each **edge** is a "needs the output of" relationship, and "acyclic" simply means no step can directly or indirectly need itself. Terraform refuses to run a graph containing a cycle, and the error message names the loop so you can break it.

## 1. How the DAG turns references into ordering

Terraform builds a graph before it touches Azure. Hafner decomposes the node kinds into three families: **resource nodes** (one node per resource instance, including data source instances, so `azurerm_subnet.main["a"]` is its own node), **provider configuration nodes** (one node per `provider` block or alias, because authentication and scoping must exist before any resource using that provider can run), and **meta nodes** (grouping scaffolding for `count` and `for_each` expansions, which exist to organize the per-instance nodes rather than to call any API). Edges come from attribute references: wherever `azurerm_network_interface.app` mentions `azurerm_subnet.main.id`, the subnet node must finish before the network interface node starts.

Execution then walks the graph with bounded parallelism. By default Terraform runs up to 10 actions at once (`-parallelism=10`), where an action is a provider call such as a create, read, update, or delete. Hafner stresses the two natural brakes on that speed: dependencies themselves serialize work (the subnet cannot exist before the virtual network), and Azure API rate limits throttle bursts, although well-built providers absorb retries internally. Destroy runs the same graph in reverse topological order — dependents first, dependencies last — so the virtual machine is deleted before its network interface, which is deleted before its subnet, and so on down to the resource group.

You can inspect the graph directly. `terraform graph` emits GraphViz DOT format, which you render with the `dot` tool, and the `-type` flag selects the simplified plan view (`plan`, the default), the expanded per-instance apply view (`apply`, planned from a saved plan file, available since Terraform 1.7), the refresh-only view, or the destroy view. Reach for the apply graph when a plan-time error hides the real per-instance ordering, and pass `-draw-cycles` with `-type=plan` (or `-type=apply -plan=...`) to `terraform graph` when a cycle error needs a picture.

```bash
terraform graph > graph.dot
terraform graph | dot -Tsvg > graph.svg
terraform plan -out=create.tfplan
terraform graph -type=apply -plan=create.tfplan | dot -Tpng > graph.png
```

A small Azure stack shows the three node families at work. The resource group feeds the virtual network, which feeds the subnet, which feeds the network interface, which feeds the virtual machine — every edge is an implicit attribute reference, so no `depends_on` appears anywhere in that chain. In parallel, the `azurerm_client_config` data source feeds the Key Vault, the Key Vault feeds its access grant, and the grant feeds the secret that a later pipeline step reads. The provider configuration node sits beneath all of it, because no `azurerm` resource can be created before its provider is configured.

```mermaid
flowchart TD
    P["Provider configuration node (azurerm features {})"] --> RG["azurerm_resource_group.main"]
    RG --> VNET["azurerm_virtual_network.main"]
    VNET --> SNET["azurerm_subnet.main"]
    SNET --> NIC["azurerm_network_interface.app"]
    NIC --> VM["azurerm_linux_virtual_machine.app"]
    CC["data azurerm_client_config.current"] --> KV["azurerm_key_vault.main"]
    KV --> RA["azurerm_role_assignment.kv_secrets_user"]
    RA --> SEC["azurerm_key_vault_secret.database_password"]
```

> [!question]- Think first: A destroy plan removes a VM, its NIC, its subnet, the VNet, and the resource group. Which order does Terraform delete them, and why?
> **Solution:** Reverse topological order — VM, NIC, subnet, VNet, resource group — because destroy walks the same DAG backwards so dependents are removed before anything they reference. The ordering comes from the implicit attribute references, not from file order.

**Bad:** Reading a long plan top to bottom and assuming the file order is the execution order. **Good:** Sketching the reference chain first — resource group, network, subnet, interface, virtual machine — and confirming that every ordering you depend on is a real attribute edge. File order is meaningless in HCL; only references build edges.

> [!tip] Expert corner
> When an apply fails inside a burst of parallel calls, serialize the graph and raise logging in the same breath: `TF_LOG=debug terraform plan -parallelism=1`. Ten interleaved provider conversations collapse into one readable sequence, and the failing call stands out immediately. Restore the default parallelism as soon as you have the diagnosis, because production applies finish faster in parallel.

## 2. Implicit dependencies versus explicit depends_on

An **implicit dependency** exists wherever one block references another block's attribute. The reference passes data and creates the graph edge in a single gesture, which is why Glenn and Hafner both treat references as the preferred mechanism: the value flows, the order is provable from the code, and destroy naturally unwinds in reverse. An **explicit dependency** is the `depends_on` meta-argument, which creates the edge without passing any value. Use it when a real ordering requirement exists but no attribute can be referenced — the classic Azure cases both involve permissions that Azure evaluates outside the resource graph.

The first classic case is the Key Vault data-plane race that *Mastering Terraform* uses as its `depends_on` teaching example in Chapter 2. A freshly created vault grants its creator no data-plane rights by itself, so writing `azurerm_key_vault_secret` before the access grant exists fails authorization. Worse, the secret and the grant share no attribute edge — the secret needs the vault `id`, and the policy also needs the vault `id`, but neither references the other — so Terraform happily creates them in parallel and the secret races the policy. The fix is an explicit edge from the secret to the grant:

```hcl
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "top_secret" {
  name                       = "kv-app-prod-euwe"
  location                   = azurerm_resource_group.main.location
  resource_group_name        = azurerm_resource_group.main.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  soft_delete_retention_days = 7
  purge_protection_enabled   = true
  # Access-policy model for this example: RBAC authorization stays disabled
  # (the RBAC equivalent appears in the next example).
  rbac_authorization_enabled = false
}

resource "azurerm_key_vault_access_policy" "terraform" {
  key_vault_id = azurerm_key_vault.top_secret.id
  tenant_id    = data.azurerm_client_config.current.tenant_id
  object_id    = data.azurerm_client_config.current.object_id
  secret_permissions = [
    "Get",
    "List",
    "Set",
  ]
}

resource "azurerm_key_vault_secret" "foo" {
  name         = "database-password"
  value        = random_password.database.result
  key_vault_id = azurerm_key_vault.top_secret.id

  depends_on = [
    azurerm_key_vault_access_policy.terraform,
  ]
}
```

Two model warnings belong next to that example. Modern `azurerm ~> 4.0` vaults normally use the RBAC model (`rbac_authorization_enabled = true` plus `azurerm_role_assignment` grants, as in the second example below), while the access-policy model above is the older equivalent; mixing both models on one vault is an error, so you pick one per vault and stay consistent. And the `depends_on` edge you just wrote orders creation *and* destruction, because Terraform respects explicit dependencies in both directions — deleting the policy before the secret would recreate the same race in reverse.

The second classic case is Entra ID propagation lag, and it survives even with a correct graph edge. Azure RBAC assignments are eventually consistent: the assignment API returns success minutes before the data plane honors the new permission, so a Key Vault secret write immediately after its role assignment fails intermittently with `403`. The durable pattern routes the wait through a `time_sleep` resource (covered in Theme 2) so the delay becomes a graph node instead of a pipeline `sleep` or a hopeful retry:

```hcl
resource "azurerm_role_assignment" "key_vault_secrets_user" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}

resource "time_sleep" "wait_for_rbac" {
  create_duration = "120s"

  depends_on = [
    azurerm_role_assignment.key_vault_secrets_user,
  ]
}

resource "azurerm_key_vault_secret" "database_password" {
  name         = "database-password"
  value        = random_password.database.result
  key_vault_id = azurerm_key_vault.main.id

  depends_on = [
    time_sleep.wait_for_rbac,
  ]
}
```

> [!question]- Think first: A Key Vault secret write fails intermittently with `403` right after its role assignment succeeds. Should you add `depends_on` to fix it?
> **Solution:** No — `depends_on` creates the graph edge but cannot wait out eventual consistency. Insert a `time_sleep` resource gated on the role assignment, then gate the secret on the sleep, so the propagation delay becomes an explicit graph node sized to your measurements.

**Bad:** Hiding the propagation race behind a pipeline retry loop that re-runs the whole apply. **Good:** Encoding the wait in the graph with `time_sleep` gated on the assignment and the secret gated on the sleep, sized to what your measurements justify (often 60–180 seconds for RBAC). You remove the sleep later only when you move the secret write into a subsequent apply layer where propagation has long since completed.

> [!warning] Production/Exam trap
> `depends_on` never passes data. If you catch yourself writing `depends_on` to obtain a value, restructure so the value flows through a real attribute reference instead. The exam loves this distinction: implicit dependencies (references) order and feed data, while explicit dependencies (`depends_on`) only order — and the Key Vault access-policy race is the canonical "real dependency, no reference available" scenario.

## 3. Plan and execution modes

A normal `terraform plan` refreshes state from Azure, rebuilds the graph, diffs configuration against refreshed state, and prints the execution plan without touching real infrastructure. Table 1 summarizes the flags that change which parts of that pipeline run; two of them (`refresh` and `taint`) are deprecated names you must know for the exam but never use in fresh code, because their modern replacements keep reviewability:

| Mode or flag | What it does | Modern guidance |
|---|---|---|
| *(default)* `plan` / `apply` | Refresh, diff, and (on apply) execute | The everyday loop; prefer saved plans (`-out=`) for reviewed changes |
| `-destroy` (with `plan`) | Preview a full teardown in reverse graph order | Always preflight destroys with `plan -destroy`, never bare `destroy` |
| `-refresh-only` | Update state and outputs to match reality; change no infrastructure | The supported replacement for legacy `terraform refresh` (post-0.15.4) |
| `terraform refresh` | Mutates state with no plan review | **Deprecated** — can silently drop resources from state on expired credentials |
| `-replace=<addr>` | Force destroy-and-recreate of one instance during this plan/apply | The supported replacement for `taint` (since 0.15.2); repeat the flag per instance |
| `terraform taint <addr>` | Marks state immediately, no plan review | **Deprecated** — "no good reason" to use it, per Hafner |
| `-target=<addr>` | Restrict the run to one address (plus its dependencies) | Emergency/debug only; needing it routinely means the module boundary is wrong |
| `-refresh=false` | Skip the Azure refresh for a faster, staler plan | Dangerous; at most a solo-developer convenience, never in CI |
| `-detailed-exitcode` | Exit `0` (no changes), `1` (error), or `2` (changes present) | The standard CI drift gate; treat exit `2` as "drift detected" |

Three of those rows deserve prose. First, `-refresh-only` exists because the legacy `refresh` command mutated state blind: no plan artifact, no review, and a nasty failure mode where expired credentials make resources vanish from state even though they still exist in Azure. The refresh-only plan/apply pair gives you the same state synchronization as a reviewable, saved-plan change. Second, `-replace=` supersedes `taint` for the same reason — taint rewrote state immediately and bypassed the plan you were supposed to review, whereas `-replace=` states the forced replacement inside the plan itself, where reviewers see the destroy line before approving. Third, `-target` is an anti-pattern in Hafner's framing and in Glenn's state doctrine: a targeted apply skips dependency updates and can persist an inconsistent state triplet, so if you ever use it you follow immediately with a full apply, and if you need it routinely you split the root module instead.

**Bad:** Running `terraform taint` on a wedged virtual machine and applying from memory. **Good:** Running `terraform plan -replace='azurerm_linux_virtual_machine.app["0"]'`, reading the replacement and everything it cascades to, then applying that reviewed plan. The replacement belongs in the plan artifact, never in a side-channel state mutation.

> [!question]- Think first: A CI drift job runs `terraform plan -detailed-exitcode`. What do exit codes `0`, `1`, and `2` mean, and which extra flag keeps the job from proposing changes?
> **Solution:** `0` means no changes, `1` means the plan itself errored, and `2` means changes are present; add `-refresh-only` so the job only detects drift against reality without proposing infrastructure changes for apply.

## 4. The lifecycle block in depth

The `lifecycle` meta-argument block holds per-resource deployment rules. You may write at most one `lifecycle` block per resource, data source, module, or output block, its values must be literal or plan-known (meta-arguments are processed first, before computed values exist), and Hafner lists four arguments plus the condition families covered in the next section. Table 2 summarizes the four standing arguments; the prose below covers the two traps that cause real outages.

| Argument | Default behavior it changes | Use it for |
|---|---|---|
| `create_before_destroy = true` | Default is destroy-then-create; this creates the replacement first, repoints references, then deletes the old | Zero/low-downtime replacements (VMSS fleets, load balancer configurations) |
| `prevent_destroy = true` | Allows `terraform destroy` and destroy plans (blocks them when set) | Almost never (see caveats below); prefer `ignore_changes` |
| `ignore_changes = [attr]` / `= all` | The listed attributes stop triggering updates and replacements | Externally managed values: ASG desired counts, container image versions, tagging bots |
| `replace_triggered_by = [...]` | Replacement happens when the referenced resource (or attribute) changes | Forcing replacement on otherwise in-place updates; needs the `terraform_data` bridge for locals |

`create_before_destroy` is the zero-downtime primitive Brikman builds rolling deployments on, but it carries a collision warning: create-first fails when names, IPs, or other unique identifiers must be freed before reuse, which is why the default remains destroy-first. Combine it with a content-derived name so a configuration change actually produces a new identity, and with health gating so the old fleet survives until the new fleet passes probes. Without those companions, `create_before_destroy` alone buys you a brief moment where two resources exist and a longer window where nothing healthy serves traffic.

`prevent_destroy` looks like a safety switch and behaves like a false one. Hafner warns to use it "exceedingly rarely" for three compounding reasons: the value must be a literal `true`, so you cannot scope it to production only; it blocks destroy plans entirely, which breaks ephemeral environment teardown and CI cleanup; and deleting the block — a one-line diff in a routine refactor — silently deletes the protection with it. The durable alternative for "never replace this" is `ignore_changes` on the volatile attributes, which stops replacement triggers without blocking lifecycle operations you legitimately need.

`ignore_changes` deserves the same precision. Listing attributes (`ignore_changes = [tags]`) freezes exactly those fields after creation, while `ignore_changes = all` turns the resource read-only: Terraform still reads its attributes for references, but never proposes updates against it. The canonical Azure uses are a container image version owned by a progressive-delivery system, autoscaler-managed instance counts, and externally applied tags — in each case the value legitimately lives outside Terraform, and the ignore rule documents that ownership in code instead of fighting reverts forever.

`replace_triggered_by` forces replacement when an otherwise indifferent change lands — for example, an instance size that updates in place on the virtual machine but must instead roll the fleet. The argument accepts resource references (`[azurerm_linux_virtual_machine.app]`, any change) or attribute-scoped references (`[azurerm_linux_virtual_machine.app.size]`, that attribute only), but it cannot reference variables or locals directly. Hafner's bridge trick closes that gap: compute the predicate in a `local`, wrap it in a `terraform_data` resource whose `triggers_replace` watches the local, and point `replace_triggered_by` at the wrapper's `output`:

```hcl
locals {
  size_family = startswith(var.instance_size, "Standard_D") ? "balanced" : "other"
}

resource "terraform_data" "size_family" {
  input = local.size_family

  triggers_replace = {
    size_family = local.size_family
  }
}

resource "azurerm_linux_virtual_machine" "app" {
  name                = "vm-app-prod-euwe-0"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  size                = var.instance_size
  admin_username      = "azureuser"
  # Required network_interface_ids, os_disk, and source_image_reference omitted for brevity.

  lifecycle {
    create_before_destroy = true

    replace_triggered_by = [
      terraform_data.size_family.output,
    ]
  }
}
```

**Bad:** Setting `prevent_destroy = true` on every production resource and discovering at teardown time that ephemeral CI environments cannot be destroyed at all. **Good:** Scoping protection with `ignore_changes` on the externally managed attributes, controlling destroy rights with RBAC and pipeline identity, and reserving `prevent_destroy` for the rare resource where a destroy plan itself is the hazard.

## 5. Preconditions, postconditions, and check blocks

Beyond the four standing arguments, `lifecycle` hosts **preconditions** and **postconditions**: unlimited `{ condition, error_message }` blocks evaluated against the owning instance, where `self` refers to that instance. A precondition runs before the resource operation and stops the run on failure; a postcondition runs after creation (or, on a data source, after the read) and likewise stops the run. Because `self` resolves per instance, conditions work cleanly under `for_each` without index wrangling, and postconditions on data sources double as existence proofs — verify that a dependency really exists at plan time instead of trusting a variable. Hafner's canonical data-source pattern validates attributes of a looked-up image (such as checking OS type or deprecation) before any virtual machine consumes it:

```hcl
data "azurerm_image" "app" {
  name                = var.app_image_name
  resource_group_name = var.image_resource_group_name

  lifecycle {
    postcondition {
      condition     = self.os_type == "Linux"
      error_message = "The selected image must be a Linux image."
    }
  }
}
```

**Check blocks** (`check "name" {}`) are the deliberate opposite in one respect: they are **non-blocking**. A failed `assert` inside a check warns and records the result in state (`check_results`, which you will meet in the next note), but execution continues. That reporting posture suits health probes and posture assertions where you want visibility without gating the deployment. A check block may contain many `assert` blocks, and its unique power is **scoped data sources**: data blocks declared inside the check exist only there, are evaluated only for that check, and support only the `depends_on` and `provider` arguments. Hafner's health-check example probes an HTTP endpoint and asserts a 2xx status:

```hcl
check "health_check" {
  data "http" "api" {
    url = var.healthcheck_endpoint

    request_headers = {
      Accept = "application/json"
    }

    depends_on = [
      module.api,
    ]
  }

  assert {
    condition     = data.http.api.status_code >= 200 && data.http.api.status_code < 300
    error_message = "Health check failed with status code ${data.http.api.status_code}."
  }
}
```

> [!question]- Think first: A `check` block probes an HTTP endpoint and warns on the very first greenfield plan before the app exists. What single argument fixes it, and where does it go?
> **Solution:** Add `depends_on` pointing at the module or resource that creates the app on the scoped `data` block inside the `check`. Without a dependency, that scoped data source runs during the first plan before the target exists.

Memorize the trap Hafner labels explicitly: **without an implicit dependency or an explicit `depends_on`, a check with scoped data runs on the very first plan, before anything it probes exists.** A health check that reads only `var.healthcheck_endpoint` fires immediately and fails against infrastructure that has not launched yet, producing a warning on every greenfield plan and eroding trust in the signal. The fix is the `depends_on` on the scoped data source shown above, pointing at the module or resource that must exist first. Choose deliberately between the families: precondition/postcondition to *gate* (fail the run), `check` to *report* (warn and record), and variable `validation` (Terraform 1.9+ permits cross-variable conditions) for input-shape rules that need no resource context.

> [!tip] Expert corner
> Preconditions on data sources are Glenn's preferred existence check at estate scale: instead of propagating a "does the network exist?" variable through every consumer root, each consumer asserts the dependency at plan time and fails with a readable message. Pair that with `check` blocks for post-deploy probes, and your roots fail loudly for the right reason — missing dependency versus broken service — instead of dying later with a raw provider `404`.

## 6. Six DAG and planning pitfalls

Hafner's Chapter 5.7 pitfall taxonomy is the diagnostic table for this entire theme; memorize the mechanism column and you will recognize each failure from its error message alone. Table 3 states all six pitfalls with the book's prescribed fix, from circular graphs to corrupted state:

| Pitfall | Mechanism | Fix |
|---|---|---|
| Circular dependencies | A references B, B references C, C references A; plan dies with `Cycle: a, b, c` | Break the loop: hoist the shared value into a `var` or `local`, or extract it into an upstream root ([[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State\|State isolation, workspaces, and cross-state]]) |
| Cascading replacements | One attribute change marks `forces replacement`, and every downstream dependent replaces too (Hafner's CA example replaced five certificates) | Watch `forces replacement` lines in every plan; `ignore_changes` the culprit attribute; shorten dependency chains |
| Hidden dependencies | A real ordering need with no attribute edge (NAT gateway before internet gateway; the Key Vault race is the same species) | Explicit `depends_on`, accepting the tension with cascading replacements; `time_sleep` when the hidden dependency is propagation lag |
| Eternal drift | Provider canonical form differs from your input (45 vs 45.0, boolean versus string, list reordering, empty string versus null) | Match the API's canonical form; file a provider issue when the mismatch is the provider's; `ignore_changes` as the documented last resort |
| Plan-unknown cardinality | `count`/`for_each` over a value computed during apply, so the graph cannot be built before apply | Depend on the input variable instead of the resource attribute; or the `count` plus `element()` indirection; never routine `-target` bootstrapping |
| Failed state updates | Apply creates the resource but crashes before saving state, so Terraform is blind to a real object | Updates/deletes: refresh-only apply. Creates: `import` the orphan, or delete it manually and refresh-only |

Notice how the fixes trade against each other, which is Hafner's deeper point. `depends_on` cures hidden dependencies and worsens cascading replacements; `ignore_changes` cures cascades and eternal drift but can mask genuine changes you wanted managed. There is no universally safest setting, only a deliberate choice per edge, recorded in code and reviewed in the plan. The plan-unknown cardinality row connects back to Theme 2's iteration rules: both `count` and `for_each` collections must be known at plan time, so derive cardinality from variables and data sources — values known before apply — rather than from managed-resource attributes.

```mermaid
flowchart LR
    A["Cycle error or cascade?"] --> B["Read forces replacement lines"]
    B --> C["Is the edge real data flow?"]
    C -->|"Yes"| D["Keep the reference; hoist shared values to locals"]
    C -->|"No, ordering only"| E["depends_on; add time_sleep if propagation lags"]
```

> [!warning] Production/Exam trap
> A clean plan is a contract, not a guarantee of a clean apply. Names can collide, quotas can exhaust, and data sources can change between plan and apply, so an apply can still fail after a perfect preview. The exam tests the inverse trap as well: `-refresh=false` plans lie with confidence because they diff against stale state, which is why CI always refreshes.

## Key takeaways

- References create implicit edges that both order the graph and pass data; `depends_on` only orders, so reserve it for hidden dependencies with no referenceable attribute.
- The DAG has resource instance nodes, provider configuration nodes, and `count`/`for_each` meta nodes; default parallelism is 10, and destroy unwinds the graph in reverse.
- The Key Vault data-plane races teach both hidden-dependency patterns: an access grant with `depends_on` (access-policy model) and RBAC propagation absorbed by `time_sleep` (RBAC model).
- Prefer `-refresh-only` over deprecated `refresh` and `-replace=` over deprecated `taint`; treat `-target` as an emergency-only escape hatch and `-refresh=false` as a stale-plan hazard.
- `create_before_destroy` needs content-derived naming and health gating to deliver zero downtime; `prevent_destroy` is literal-only and blocks ephemeral teardown, so prefer `ignore_changes`.
- `replace_triggered_by` cannot read variables or locals, so bridge through `terraform_data` with `triggers_replace`.
- Preconditions and postconditions gate with `self`; `check` blocks only warn and record, and scoped data sources there need `depends_on` or they run on the first plan before anything exists.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A vault secret and its access policy are created in parallel and the secret fails with authorization denied. Why, and what is the graph fix?

> [!success]- Show solution
> **Answer:** The secret and the policy share no attribute edge (both only reference the vault), so Terraform races them; add `depends_on = [azurerm_key_vault_access_policy.terraform]` to the secret — or use the RBAC model with a role assignment plus `time_sleep`.
>
> **Why:** Both resources depend on the vault `id` only, so the DAG places them at the same level; the explicit edge orders the secret after the grant in both creation and destruction.

### Question 2

A role assignment succeeds but the dependent Key Vault write still returns `403` intermittently. What mechanism absorbs this, and how is it wired?

> [!success]- Show solution
> **Answer:** Entra ID RBAC propagation lag; insert `time_sleep` with `depends_on` on the role assignment and gate the secret write with `depends_on = [time_sleep...]`, sized from your measurements.
>
> **Why:** A graph edge orders resources but cannot wait out eventual consistency, so the delay must become its own node between the grant and the secret.

### Question 3

Which commands replace the deprecated `refresh` and `taint`, and why were the old ones retired?

> [!success]- Show solution
> **Answer:** `terraform plan/apply -refresh-only` replaces `refresh`, and `plan/apply -replace=<addr>` replaces `taint`; the old commands mutated state with no reviewable plan, and `refresh` could drop resources from state on expired credentials.
>
> **Why:** The replacements put the state change or forced replacement inside a saved, reviewable plan artifact instead of applying a side-channel state mutation.

### Question 4

Why does `lifecycle { prevent_destroy = true }` rarely belong in production modules?

> [!success]- Show solution
> **Answer:** It must be a literal (cannot scope to prod only), it blocks destroy plans so ephemeral environments cannot tear down, and deleting the block silently deletes the protection.
>
> **Why:** A block-level boolean is not environment-aware, and a one-line refactor removes it with no signal — `ignore_changes` on volatile attributes is the durable alternative.

### Question 5

A `check` health probe fails on the very first plan of a greenfield root. What went wrong?

> [!success]- Show solution
> **Answer:** Without an implicit dependency or `depends_on`, the scoped data source runs during the first plan before the probed infrastructure exists; add `depends_on` to the scoped data source pointing at the producing module or resource.
>
> **Why:** Check blocks are non-blocking, so the bad probe only warns — but it fires on every greenfield plan and erodes trust in the signal until the dependency is wired.

### Question 6

`for_each` over `azurerm_virtual_network` attributes fails with "cannot be determined until apply." What are the two sanctioned escapes?

> [!success]- Show solution
> **Answer:** Derive cardinality from a plan-known input (variable or data source) instead of the managed attribute, or use `count` plus `element()` indirection so only the count must be known early; routine `-target` bootstrapping is an anti-pattern.
>
> **Why:** The graph must be built before apply, so any `count`/`for_each` collection must be known at plan time; `element()` moves the unknown attribute access inside resource arguments instead of the graph keys.

**Next chapter:** You can now control ordering, replacements, and assertions — but every graph Terraform builds depends on the state snapshot it diffs against, and that JSON file holds your secrets in plaintext. Continue to [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend|State internals and the Azure remote backend]] to learn what state contains, where it must live, and how the Azure Blob backend locks it safely.
