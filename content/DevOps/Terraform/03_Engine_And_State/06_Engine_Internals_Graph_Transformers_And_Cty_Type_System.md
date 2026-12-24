---
tags: [terraform, opentofu, iac, devops, learning, engine, graph, transformers, cty, internals]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Terraform in Depth (Hafner) — Terraform Core architecture, graph building, and provider protocol"
  - "Terraform at Scale (Glenn) — plan graph behavior, -parallelism, and state reconciliation at scale"
  - "Mastering Terraform (Tinderholt) — plan/apply lifecycle and provider schema semantics"
  - "Kahn, A. B. (1962). Topological Sorting of Large Networks. Communications of the ACM 5(11), 558–562. https://doi.org/10.1145/368996.369025"
  - "Tarjan, R. (1972). Depth-First Search and Linear Graph Algorithms. SIAM Journal on Computing 1(2), 146–160. https://doi.org/10.1137/0201010"
  - "Hummer, W., Rosenberg, F., Oliveira, F., and Eilam, T. (2013). Testing Idempotence for Infrastructure as Code. ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19"
  - "Shambaugh, R., Weiss, A., and Guha, A. (2016). Rehearsal: A Configuration Verification Tool for Puppet. ACM PLDI 2016. https://doi.org/10.1145/2908080.2908083"
  - "Sokolowski, D., and Salvaneschi, G. (2023). Towards Reliable Infrastructure as Code. IEEE ICSA-C 2023. https://doi.org/10.1109/ICSA-C57050.2023.00072"
  - "https://developer.hashicorp.com/terraform/internals/graph"
  - "https://developer.hashicorp.com/terraform/cli/commands/graph"
  - "https://pkg.go.dev/github.com/zclconf/go-cty/cty"
---

# 06. Engine internals: graph transformers, reconciliation algebra, and the cty type system

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Theme 3 — Engine and State]] · Prev: [[DevOps/Terraform/03_Engine_And_State/05_Debugging_Logging_And_Troubleshooting|05 — Debugging, logging, and troubleshooting]] · Next: [[DevOps/Terraform/03_Engine_And_State/07_Multi_Cloud_Backends_Performance_And_State_Disaster_Recovery|07 — Multi-cloud backends, performance, and state disaster recovery]]

> [!abstract] Abstract
> Terraform Core is a deterministic planner built on three collaborating abstractions: a directed acyclic dependency graph assembled by an ordered transformer pipeline, a stateless reconciliation function applied node-by-node that maps live infrastructure plus configuration to a planned state, and a structural type-and-value system that propagates unknowns and security marks through evaluation. This chapter formalizes the execution model as a DAG $G = (V, E)$, derives its topological ordering and parallel makespan bounds from graph theory [1][2], and traces the exact `GraphTransformer` stages that turn configuration blocks into walkable vertices. It then states the reconciliation map $\text{PlanResourceChange}(S_{\text{real}}, C_{\text{desired}}) \mapsto (\Delta_{\text{plan}}, S_{\text{planned}})$ and explains why convergence is a fixed point $f(f(S)) = f(S)$ only when providers are idempotent [3][4][5]. Finally, it dissects the `zclconf/go-cty` value model — dynamic versus structural types, `NullVal` versus `UnknownVal`, unknown propagation, and `ValueMarks` for `sensitive` and `ephemeral` — which explains why `for_each` rejects unknown keys and why dynamic graph expansion must resolve before the walk begins. The conclusion is that opaque plan failures and non-convergent applies are diagnosable consequences of these three mechanisms rather than provider magic.

**In one sentence:** Terraform Core compiles configuration into a DAG, evaluates it over `cty` values that may be unknown or marked, and reconciles the result against refreshed state through a provider API that must be idempotent for plans to stabilize.

**If you remember only one thing:** a plan is a graph walk whose vertices were expanded during planning from known values, so any unknown that reaches a key or count becomes an error, and any provider that is not idempotent breaks the fixed-point guarantee of the reconciliation loop.

> [!info] New to the Terraform engine?
> Think of Terraform Core as a chef reading a recipe and a provider as the kitchen equipment. Core never cooks; it writes a work order (the graph), checks what is already in the fridge (refreshed state), compares it with the recipe (configuration), and dispatches the same instruction twice to the equipment only when the first result changed nothing. The interesting engineering is in how Core decides the order, how it represents missing or not-yet-known ingredients, and how it proves the kitchen is already in the desired state.

## 1. Execution as a directed acyclic graph

Every Terraform run constructs a directed graph $G = (V, E)$ with vertices $V$ representing resources, data sources, providers, outputs, local values, and ordering-only nodes, and directed edges $(u, v) \in E$ meaning $u$ must complete before $v$ can evaluate. An edge is never declared directly by the practitioner; it is inferred from expression references, provider associations, and lifecycle rules. Because circular dependencies make a valid execution order impossible, the graph builder rejects any strongly connected component of size greater than one.

Formally, for a graph with $|V| = n$ vertices and $|E| = m$ edges, Kahn's algorithm computes a topological order in $O(n + m)$ time by repeatedly removing vertices with in-degree zero [1]. Tarjan's depth-first search computes all strongly connected components in $O(n + m)$ time and is the mechanism behind cycle diagnostics that name the exact reference path [2]. Terraform's walker does not need an explicit sorted list: it maintains a frontier of ready vertices (in-degree zero among uncompleted nodes) and dispatches them to a bounded worker pool.

*Figure 1: Execution model — topological readiness, bounded worker pool, and completion feedback.*

```mermaid
flowchart LR
    C["Configuration blocks and expressions"] --> B["Graph builder (vertices and inferred edges)"]
    B --> T["Ordered GraphTransformer pipeline"]
    T --> W["Validated DAG G = (V, E)"]
    W --> R["Ready frontier (in-degree zero)"]
    R --> P["Bounded worker pool (-parallelism=N)"]
    P -->|"vertex completed, decrement successors"| R
    P -->|"diagnostic or failure"| F["Plan or apply error report"]
```

Let $L_{\text{crit}}$ be the length of the longest directed path in $G$ (the critical path), let $W$ be the total work summed over all vertices, and let $P$ be the worker pool size bounded by `-parallelism=N` (default 10). Brent's scheduling theorem gives the lower bound $T_P \ge \max(L_{\text{crit}}, W / P)$, with an upper bound $T_P \le W / P + L_{\text{crit}}$. This explains why raising `-parallelism` accelerates wide, shallow graphs (many independent resources) while doing almost nothing for a deep dependency chain, and why a single slow resource on the critical path dominates wall-clock time regardless of pool size.

*Table 1: Graph concepts and their engine-level consequences.*

| Concept | Mathematical object | Terraform behavior | Practical consequence |
|---|---|---|---|
| Topological order | Linear extension of $(V, <)$ | Frontier of zero in-degree nodes | Execution order is deterministic per graph |
| Cycle detection | Strongly connected component with size greater than one | Plan aborts with the reference loop printed | Break cycles with `depends_on` removal or intermediate data |
| Critical path | Longest path $L_{\text{crit}}$ | Sets the minimum possible makespan | Serialize only unavoidable chains; parallelize fan-out |
| Worker pool | Bound $P$ from `-parallelism=N` | At most $N$ provider RPCs in flight | Tune against API throttling, not CPU |
| Transitive reduction | Minimal edge set preserving reachability | Removes redundant ordering edges | Shrinks graph without changing semantics |

## 2. The graph builder and its transformer pipeline

Terraform does not parse HCL directly into a runnable graph. Core first decodes configuration into a set of graph nodes (for example a `nodeExpandModule` for each module call and `nodeExpandPluralResource` for each resource with `count` or `for_each`), then applies an ordered sequence of graph transformers. Each transformer inspects the current graph and adds, rewires, or prunes edges and vertices; the resulting graph is validated for acyclicity before planning begins. The graph is therefore a pipeline output, not a parser output, and understanding the order of transformers explains many otherwise surprising plan edges.

*Table 2: Core transformer stages and the edges each one contributes.*

| Transformer | Input concern | Edges or vertices added | Failure mode when skipped or misordered |
|---|---|---|---|
| `ConfigTransformer` | Declared blocks in modules | Seed vertices for resources, data, variables, outputs | Missing nodes; no graph at all |
| `AttachStateTransformer` | Existing state for resource addresses | State-backed nodes and destroy actions for removed blocks | Orphaned resources never planned for deletion |
| `ProviderTransformer` | Provider configuration references | Provider configuration to provider instances | Provider configured too late or not at all |
| `ReferenceTransformer` | Expression traversals | Value-dependency edges from referenced to referencing | Wrong order, unknown values at evaluation time |
| `DestroyEdgeTransformer` | `depends_on` and lifecycle ordering | Ordering when destroying dependent resources first | Destroy in the wrong sequence; API failures |
| `CBDEdgeTransformer` | `create_before_destroy` lifecycle flags | Inverted create/destroy edges and transitive propagation | Replacement outage when destroy precedes create |
| `TransitiveReductionTransformer` | Reachability over the graph | Removes redundant transitive edges | Over-constrained graph, needlessly reduced parallelism |
| `RootTransformer` | Graph entry point | Synthetic root with edges into all roots | Multiple execution roots and unstable walk order |

`CreateBeforeDestroy` (`CBDEdgeTransformer`) deserves special attention because it performs a local edge inversion plus a transitive closure step. When a resource has `lifecycle { create_before_destroy = true }`, the edge between its destroy and create nodes is reversed so creation happens first; additionally, any dependency that would make the old instance unavailable during creation is also reordered, propagating CBD requirements transitively to upstream dependencies. A dependency without a CBD-compatible lifecycle can force replacement ordering that surprises operators, which is why the plan graph should be inspected rather than guessed.

*Figure 2: Effect of `CBDEdgeTransformer` on a replacement with an upstream dependency.*

```mermaid
flowchart TB
    subgraph before["Before CBD edge inversion (default destroy-then-create)"]
        A1["app_v1 (destroy)"] --> N1["network (stays)"] --> B1["app_v2 (create)"]
    end
    subgraph after["After CBD edge inversion (create-before-destroy)"]
        N2["network (must remain during replacement)"] --> A2["app_v2 (create)"] --> A3["app_v1 (destroy)"]
    end
    before --> after
```

The graph can be rendered without applying anything. The command `terraform graph -type=plan` emits the planned graph in Graphviz DOT, while `terraform graph -type=apply` emits the apply graph after refresh and state attachment; piping to `dot -Tsvg` visualizes the transformer output. Comparing the two graphs is the fastest way to see where an unexpected ordering edge came from, and it is also the practical check for whether `TransitiveReductionTransformer` collapsed a chain into a single dependency.

```bash
terraform graph -type=plan | dot -Tsvg > plan-graph.svg
terraform graph -type=plan | grep 'resource.azurerm_resource_group.main'
```

A DOT rendering makes the transformer output concrete. The snippet below shows the shape of a small plan graph: a provider configuration node, a resource group vertex, and a virtual network that references the group, with the reference edge directed from the dependency to the dependent node.

```dot
digraph "terraform-plan" {
  rankdir = "LR";
  "provider[azurerm]" [shape = box];
  "azurerm_resource_group.main" [shape = box];
  "azurerm_virtual_network.core" [shape = box];
  "provider[azurerm]" -> "azurerm_resource_group.main";
  "provider[azurerm]" -> "azurerm_virtual_network.core";
  "azurerm_resource_group.main" -> "azurerm_virtual_network.core";
}
```

> [!question]- Think first: a plan reports a cycle through a module variable and a resource attribute; which transformer produced the cycle, and what is the minimal fix?
> **Solution:** `ReferenceTransformer` converts expression traversals into edges. The variable references the resource attribute and the resource references the variable, so both edges exist by construction. Break the cycle by splitting the derived value into a separate resource or data source, or by moving the shared value into a root-level local evaluated before both nodes; adding `depends_on` only adds more edges and cannot remove the cycle.

Cycle failures are reproduced most easily by dumping both graph types and searching for the addresses named in the error. Keep in mind that the graph shown by `-type=plan` is the planned graph before destroy edges from state attachment are added; the apply graph is the one that includes the final state-driven ordering.

> [!tip] Expert corner
> `TransitiveReductionTransformer` removes edges that are already implied by a longer path, preserving reachability while shrinking the graph. That does not change semantics, but it changes the plan diagram and can reduce spurious ordering. When a diagram seems to show a removed dependency, verify reachability with the apply graph rather than trusting the reduced plan graph alone.

## 3. The three-way reconciliation algebra

Terraform's plan is a pure function over three state snapshots: prior state $S_{\text{prior}}$ recorded in the backend, refreshed live state $S_{\text{real}} = \text{Read}(S_{\text{prior}})$ obtained by calling provider `ReadResource` on each managed object, and desired configuration $C_{\text{desired}}$ decoded from HCL after variable and expression evaluation. For each resource instance, Core calls the provider's `PlanResourceChange` RPC:

$$\text{PlanResourceChange}(S_{\text{real}}, C_{\text{desired}}) \mapsto (\Delta_{\text{plan}}, S_{\text{planned}})$$

The returned plan action $\Delta_{\text{plan}}$ classifies the transition, and $S_{\text{planned}}$ is the predicted post-apply state, including values that are not yet known because the provider marks them `(known after apply)`.

*Figure 3: Three-way reconciliation state machine and the provider action classes.*

```mermaid
stateDiagram-v2
    [*] --> PriorState: read from backend
    PriorState --> RealState: ReadResource refresh
    RealState --> Compare: PlanResourceChange with desired config
    Compare --> NoOp: real equals desired
    Compare --> Create: absent in real
    Compare --> UpdateInPlace: mutable attribute difference
    Compare --> DeleteThenCreate: immutable attribute changed default
    Compare --> CreateThenDelete: immutable attribute changed with CBD
    Compare --> Forget: state removed block
    Compare --> Import: address adopted into state
    NoOp --> PlannedState
    Create --> PlannedState
    UpdateInPlace --> PlannedState
    DeleteThenCreate --> PlannedState
    CreateThenDelete --> PlannedState
    Forget --> PlannedState
    Import --> PlannedState
    PlannedState --> [*]
```

*Table 3: Plan action types, CLI symbol, and semantic effect on state and infrastructure.*

| Action | CLI symbol | Prior state | Real infrastructure | Planned state |
|---|---|---|---|---|
| NoOp | `.` | Present | Unchanged | Same resource version |
| Create | `+` | Absent | Created on apply | New object recorded |
| Update in place | `~` | Present | Mutated via API update | Attributes updated |
| Replace, delete first | `-/+` | Destroyed first | Recreated afterward | New object with same address |
| Replace, create first | `+/-` | Kept until replacement ready | New object then old removed | New object with same address |
| Forget | no symbol or note | Dropped from state only | Left untouched in cloud | Absent |
| Import | adoption notation | Added or adjusted | Read into state | Matches remote object |

Idempotence, in the sense studied for configuration management by Hummer et al. [3], means repeating the operation produces no further change: $f(f(S)) = f(S)$. In Terraform terms, after an apply records $S_{\text{planned}}$ as the new prior state, the next plan should be empty because $\text{PlanResourceChange}(\text{Read}(S_{\text{planned}}), C_{\text{desired}}) = (\text{NoOp}, S_{\text{planned}})$. Impure providers break this fixed point: an API that normalizes tags, injects default SKUs, or rewrites casing on read yields a live state that never matches the configuration, producing the "never-clean plan" anti-pattern. Shambaugh et al. [4] and Sokolowski and Salvaneschi [5] formalize similar convergence obligations for IaC and configuration verification; drift detection frameworks such as tfdrift classify the resulting divergence by severity. The practical diagnostic is to compare `terraform show -json` live values against the configuration and decide whether to normalize in HCL or file a provider bug.

```hcl
resource "azurerm_resource_group" "example" {
  name     = "rg-engine-demo"
  location = "westeurope"

  lifecycle {
    create_before_destroy = true
    ignore_changes        = [tags["lastReviewedBy"]]
  }
}

output "planned_id" {
  value       = azurerm_resource_group.example.id
  description = "Known or known-after-apply depending on whether the resource exists."
  sensitive   = false
}
```

> [!warning] Production / exam trap
> `terraform refresh` is not a separate snapshot; it is the `Read` leg of the same three-way function. A plan run with `-refresh=false` evaluates `PlanResourceChange(S_prior, C_desired)` against stale state and can plan a create for an object that already exists, or a delete for one that has already vanished. Only opt out of refresh when you have proven the state is current and the API cost is prohibitive.

The algebra also defines drift in a precise way: drift is any difference between $S_{\text{prior}}$ and $S_{\text{real}}$ caused outside Terraform, and it is surfaced before any provider plan decision. A `-refresh-only` apply writes $S_{\text{real}}$ back to state without changing infrastructure, which is the correct operation when an operator intentionally altered a resource out of band and wants state to catch up rather than revert it.

> [!question]- Think first: a resource shows a perpetual `~ tags` diff after every apply. Which leg of the algebra is impure, and how do you prove it?
> **Solution:** The provider's `ReadResource` response does not equal the value sent in `CreateResource` or `UpdateResource`; the diff is between refreshed live state and desired configuration. Prove it by comparing `terraform show -json` for the resource after apply against the configuration and against the provider's API response; if the cloud normalizes the value, encode that normalization in HCL or `ignore_changes` for the cosmetic attribute rather than accepting a never-clean plan.

## 4. The `zclconf/go-cty` type and value system

HCL evaluates expressions over `cty`, a Go library that separates types from values. A `cty.Type` is either a primitive type (`string`, `number`, `bool`), a collection type (`list`, `set`, `map`, `tuple`, `object`), or the dynamic pseudo-type `cty.DynamicPseudoType` used where the concrete type is not yet fixed, such as an empty list or a value produced by `jsondecode`. Values are immutable `cty.Value` structs that carry a type, raw bytes, and optional marks; they are never null pointers, which eliminates an entire class of Go nil bugs but requires explicit handling of the two special value states.

`cty.NullVal(T)` means a value of type $T$ is deliberately absent, while `cty.UnknownVal(T)` means a value of type $T$ exists but cannot be known until apply. In the CLI, unknown values appear as `(known after apply)` in plan output, and they propagate through every expression: any arithmetic, concatenation, conditional, or function call with an unknown operand yields an unknown result, with narrow exceptions such as short-circuiting boolean logic and the `try` and `can` functions, which can catch an error but not resolve an unknown. Unknowns are why plan output can show `id = (known after apply)` for a resource whose creation is planned.

The type system is structural: an `object` type is fixed by named attributes, a `tuple` type by positional element types, whereas `list`, `set`, and `map` require homogeneous element types. This distinction drives the classic error where a `for` expression produces a tuple and is assigned to a variable expecting a `list(string)`; the conversion is not automatic because `tuple` is not a subtype of `list`. Sokolowski and Salvaneschi [5] highlight that static typing constraints of this kind are a source of reliability in IaC, but only when authors understand the type conversions the language performs.

*Table 4: `cty` values, types, and propagation rules relevant to plan behavior.*

| Construct | Meaning | Example CLI artifact | Evaluation consequence |
|---|---|---|---|
| `cty.NullVal(T)` | Typed absence | `null` in plan or state | Counts as omitted for optional attributes |
| `cty.UnknownVal(T)` | Typed unknown | `(known after apply)` | Propagates through most expressions |
| Structural `object` | Named attributes with individual types | Variable object schema | Attribute-level differences are plan-visible |
| Dynamic pseudo-type | Type deferred until value is known | `jsondecode` results | Type errors surface after evaluation, not parse |
| `ValueMarks` | Metadata attached to a value | `(sensitive value)` | Marks propagate through expressions and outputs |

Marks are the other half of the value model. `ValueMarks` attach metadata to a `cty.Value` without altering its data; the two marks visible to practitioners are `sensitive` and `ephemeral`. When a marked value participates in an expression, marks propagate to the result, so an output derived from a sensitive input is itself sensitive unless explicitly wrapped or transformed, and an ephemeral value cannot be persisted to state or passed to a non-ephemeral context. This is why a `sensitive = true` variable causes downstream plan lines to be hidden and why ephemeral resources in Terraform 1.10+ and OpenTofu 1.11+ must be consumed within the same operation.

```go
package main

import (
	"fmt"

	"github.com/zclconf/go-cty/cty"
)

// Mark values are arbitrary comparable Go values; Terraform uses its own
// marks.Sensitive / marks.Ephemeral sentinels internally.
const sensitiveMark = "sensitive"

func planValue(existing cty.Value, desired cty.Value) cty.Value {
	if existing.IsNull() {
		// Creation: result is unknown until the provider returns.
		return cty.UnknownVal(desired.Type()).Mark(sensitiveMark)
	}
	if existing.RawEquals(desired) {
		return existing
	}
	return desired.Mark(sensitiveMark)
}

func main() {
	desired := cty.ObjectVal(map[string]cty.Value{
		"name": cty.StringVal("demo"),
	})
	fmt.Println(planValue(cty.NullVal(desired.Type()), desired).GoString())
}
```

The dynamic graph constraint follows directly: `count`, `for_each`, and module `for_each` determine how many vertices exist, which must happen while the graph is being built, before any provider call can produce a known value. Consequently `for_each` rejects maps or sets whose keys are unknown, and `count` rejects unknown numbers, with errors such as "The given value is not valid for for_each" or a count value that must be known at plan time. There are two legitimate remedies: derive the keys from a source that is known at plan time (locals, variables, data already resolved), or move the dynamic expansion into a later stage that can handle unknown keys, such as a provider-native feature or a two-phase apply.

```hcl
# Bad: keys depend on a resource attribute known only after apply.
resource "aws_subnet" "dynamic" {
  for_each = toset([aws_vpc.main.id]) # error: key not known until apply
  vpc_id   = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}

# Good: keys come from the configuration, and each subnet expands deterministically.
variable "subnet_cidrs" {
  type    = map(string)
  default = { a = "10.0.1.0/24", b = "10.0.2.0/24" }
}

resource "aws_subnet" "static" {
  for_each   = var.subnet_cidrs
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value
}
```

> [!important]
> Marks are metadata, not encryption. A `sensitive` mark hides a value from CLI output and state diffs but the value still exists in state until encryption or an ephemeral alternative removes it. Combine marks with encrypted state backends and ephemeral resources rather than treating `sensitive = true` as a confidentiality guarantee.

The practical consequence is that hiding a secret in the plan diff does not remove it from the state JSON or from provider logs. Teams that need true confidentiality use an encrypted state backend or OpenTofu state encryption, and move credentials into ephemeral write-only arguments where the provider supports them in the Terraform 1.11+ plugin framework.

> [!question]- Think first: `for_each = var.enabled ? toset(["a"]) : toset([])` works when `var.enabled` is a variable, but fails when it comes from a resource attribute. Why?
> **Solution:** The conditional expression returns an unknown set when the predicate is unknown, and the keys of that set cannot be enumerated while the graph is being built. Variables are known during configuration evaluation, resource attributes may only be known after apply. Move the predicate into a variable or local computed from configuration, or split the conditional into two separate resources.

### 4.1 Deferred changes, unknown narrowing, and plan-time expansion

Deferred changes let a provider return a `deferred` response when it cannot plan an object yet, for example because an upstream dependency does not exist and the provider cannot read its schema or region. Terraform exposes this capability as an experimental deferred-actions mode behind `terraform plan -allow-deferral` and as a first-class mechanism inside Terraform Stacks, while OpenTofu supports deferred responses through its provider protocol implementation. Core then marks the downstream object as deferred, renders the plan with a note that the change will be made later, and performs a second planning round during apply once the unknown becomes known. Deferred changes preserve the invariant that graph expansion occurs at plan time by never pretending that an unknown value is resolved; instead, the vertex remains in the graph and its attributes stay unknown.

Unknown narrowing is worth distinguishing from unknown elimination. Operations such as `length([unknown, "a"])` still yield an unknown number in general, while `coalesce(null, "x")` can discard null candidates and produce a known string, and `try` can convert an evaluation error into a fallback value. These are evaluation-level rules, not type-system coercion: the resulting `cty.Value` is known or unknown as a whole, and marks attached to any input propagate to the output. Authors who need a known value at plan time should restructure the expression so the unknown branch is never selected, rather than relying on a function to guess through an unknown.

The most common expansion errors follow a small set of patterns. A `for_each` over `resource.attr` fails because the keys are unknown; a `count` over `length(resource.attr)` fails for the same reason; a dynamic block over a for expression in a resource attribute is evaluated during configuration and may require conversion to a known collection. The fix in nearly every case is to move the data that determines cardinality into inputs known at configuration evaluation time and to let unknown values flow only into per-instance attributes.

```hcl
variable "environments" {
  type    = set(string)
  default = ["dev", "staging", "prod"]
}

locals {
  # Cardinality is known from configuration; per-instance attributes may be unknown.
  env_map = { for env in var.environments : env => {
    prefix = env
    id     = null
  } }
}

module "workload" {
  source   = "./modules/workload"
  for_each = local.env_map
  name     = "${each.value.prefix}-app"
}
```

### 4.2 Reading marks and unknowns in CLI artifacts

When a plan line shows `(known after apply)`, the provider has returned an unknown value for that attribute from its planning logic, typically because the cloud assigns an identifier or a computed address. When a plan line shows `(sensitive value)`, the value is known but marked; the two annotations can appear together when a computed field is also marked sensitive. Distinguishing them matters during code review: an unexpected `(known after apply)` often signals that an attribute is computed rather than configured, while an unexpected `(sensitive value)` signals a mark leak from an upstream variable or data source.

## 5. Reading the engine through its outputs

The three mechanisms compose into a debugging method: read the graph to see the order and the edges the transformers produced; read the JSON plan to see the three state snapshots and which actions `PlanResourceChange` returned; read the type and marks in errors to see where an unknown or structural type mismatch leaked into a key, a conditional, or an output. This method scales from a single resource to a landing-zone module tree because the engine's contracts are uniform across providers, while official Terraform and OpenTofu documentation confirms the graph transformer model [6] and the `cty` value contract is stable across both implementations.

OpenTofu shares the same graph-based engine lineage and `cty` value semantics, while diverging in areas such as state encryption and some CLI flags; when diagnosing an engine-level puzzle, verify whether the behavior belongs to shared Core semantics or to a specific implementation's extension [7]. Tools that serialize the plan, such as `terraform show -json`, are the portable interface for inspecting what Core decided without reading Go source. The following sequence turns a plan into the three artifacts used by the method above, keeping the saved plan file so that the displayed actions match exactly what apply would execute.

```bash
# Build and persist the plan, then inspect the graph and JSON decision record.
terraform plan -out=tfplan.bin
terraform graph -type=plan | dot -Tsvg > tfplan-graph.svg
terraform show -json tfplan.bin | jq '.resource_changes[] |
  select(.change.actions != ["no-op"]) |
  { address, actions: .change.actions,
    unknown: .change.after_unknown }'

# Apply the exact saved plan rather than re-planning against changed state.
terraform apply tfplan.bin
```

Saved plan files bind the graph, the unknown set, and the planned state to a single execution, so any later apply of that file cannot silently re-expand a `for_each` or reinterpret an unknown. Re-plan when variables, providers, or state change after saving, and treat a saved plan as stale once its state serial no longer matches the backend.

> [!question]- Think first: a massive apply spends most of its wall-clock time in a chain of three resources while two hundred independent resources finish quickly. What does Brent's bound predict, and what should you change?
> **Solution:** The makespan is dominated by $L_{\text{crit}} = 3$ plus the per-vertex latency of the slowest chain, while the wide fan-out is already limited by $W / P$. Increasing `-parallelism` reduces only the second term, so optimize the critical chain (cache lookups, reduce provider API latency, or split the state) rather than raising the worker pool and risking throttling.

## 6. Worked trace: why a changed name replaces a resource

Consider a resource group whose `name` attribute is immutable in the Azure Resource Manager provider, an application service plan that references the group, and a virtual machine that references the plan. Changing the group name yields the following chain through the three mechanisms. `ConfigTransformer` seeds the three resource vertices; `AttachStateTransformer` attaches the prior state and adds destroy nodes because the address stays the same while the object must be replaced; `ProviderTransformer` and `ReferenceTransformer` add provider and value edges; `DestroyEdgeTransformer` orders dependent destruction before dependency destruction by default.

During planning, `ReadResource` returns the live group so $S_{\text{real}}$ reflects the old name; `PlanResourceChange` compares the immutable attribute and returns `RequiresReplace` with the destroy-first action `-/+`. Because the group name changed, the plan for the dependent plan and virtual machine may also show updates if their references embed the group name or identifier. The `-/+` symbols are the engine's compressed notation for two vertices in the graph: a destroy vertex for the old address and a create vertex for the new address, both attached to the same resource state slot.

Adding `lifecycle { create_before_destroy = true }` to the group changes the traversal through `CBDEdgeTransformer`: the destroy vertex now depends on the create vertex, so the new group exists before the old one is removed. Upstream dependencies that would be destroyed too early receive propagated CBD requirements, which can produce a plan where dependent resources are also replaced create-first. Reviewing `terraform graph -type=apply` after enabling the flag shows whether the dependency chain was reordered as intended or whether an upstream resource without a CBD lifecycle constrains the plan.

The same trace explains a common surprise after enabling CBD: the number of replacements in the plan can grow. The growth is not a provider bug; it is the transitive propagation of create-before-destroy requirements through dependencies whose destruction would otherwise break the new object's creation. Where the original ordering is safe, removing CBD from the top-level resource is cheaper than forcing every dependency to replace in the opposite order.

*Table 5: Reading a plan symbol through the engine lens.*

| Plan line | Graph nodes implied | Reconciliation action | Idempotence check after apply |
|---|---|---|---|
| `.` | One node, no change | NoOp | Empty plan on next run |
| `+` | One create node | Create | Read returns planned attributes |
| `~` | One update node | Update in place | No diff for mutable attributes |
| `-/+` | Destroy node then create node | Replace, destroy first | New object planned on next run only if impure |
| `+/-` | Create node then destroy node | Replace, create first | Same address, old object removed after apply |

## Key takeaways

- Terraform execution is a walk over a validated DAG $G = (V, E)$; topological readiness is $O(|V|+|E|)$ and cycle diagnostics come from strongly connected component analysis.
- Wall-clock time is bounded below by $\max(L_{\text{crit}}, W / P)$; `-parallelism` tunes $P$ and cannot shorten the critical path.
- The graph is produced by an ordered transformer pipeline; `CBDEdgeTransformer` inverts replacement edges and propagates create-before-destroy requirements transitively.
- Planning is the reconciliation map $\text{PlanResourceChange}(S_{\text{real}}, C_{\text{desired}}) \mapsto (\Delta_{\text{plan}}, S_{\text{planned}})$ over prior state, refreshed live state, and desired configuration.
- Idempotent convergence requires $f(f(S)) = f(S)$; impure providers and unacknowledged drift produce never-clean plans.
- `cty` distinguishes `NullVal` from `UnknownVal`, propagates unknowns through expressions, and rejects unknown `for_each` keys because graph expansion happens during plan.
- `ValueMarks` carry `sensitive` and `ephemeral` metadata through evaluation; marks hide output and forbid persistence, but they are not encryption.
- `terraform graph -type=plan` and `terraform show -json` expose transformer and reconciliation decisions for diagnosis.

## Chapter exam

Pass bar: answer at least 6 of 7 correctly and explain the engine mechanism, not only the command, following the schedule in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

**1.** A resource replacement is planned as `-/+` even though `create_before_destroy = true` is set on the resource. What should you inspect first?

> [!success]- Show solution
> **Answer:** Confirm the actual lifecycle block is attached to the resource being replaced (not the module call or only one of several instances), then inspect `terraform graph -type=plan` and the apply graph for the destroy and create edges.
>
> **Why:** `CBDEdgeTransformer` only inverts edges when the vertex carries the CBD flag; a module-level or partial setting does not mark every instance, and dependency edges from non-CBD upstream resources can still constrain the order.

**2.** `terraform plan` shows `count = (known after apply)` for a resource. What caused it and what are the valid fixes?

> [!success]- Show solution
> **Answer:** The `count` expression depends on an unknown value, typically an attribute of a not-yet-created resource. Compute the count from variables, locals, or data known at plan time, or restructure the expansion into a provider-native mechanism.
>
> **Why:** Graph vertices are instantiated during the graph-building phase; a count that changes after apply would change the graph after it has already been walked, so Core rejects it.

**3.** Why does a conditional expression that selects between two `list(string)` values sometimes produce an error about a tuple?

> [!success]- Show solution
> **Answer:** A `for` expression yields a `tuple` of element types, not a `list`, and `cty` is structural. Wrap with `tolist(...)` or give the result a homogeneous type via `[for x in xs : x]` assigned to a `list(string)` context.
>
> **Why:** `tuple` and `list` are distinct collection types in `cty`; metadata propagates through conditionals without coercion unless the language inserts an explicit conversion.

**4.** After an apply succeeds, the next plan still proposes to update the resource's `description` to the value it already has. Where in the reconciliation algebra is the defect?

> [!success]- Show solution
> **Answer:** The provider's read path returns a normalized description that differs from the configured value, so `S_real` never equals `C_desired`.
>
> **Why:** Idempotence requires `Read` of the applied desired state to return the same value; either the provider must preserve the value or the configuration must express the normalized form.

**5.** Why can an output derived from a sensitive variable not be printed unless explicitly marked, and how does the CLI hide downstream plan values?

> [!success]- Show solution
> **Answer:** Marks propagate through expression evaluation, so any result computed from a sensitive operand carries the sensitive mark. The CLI renders marked values as `(sensitive value)` in plan and output display.
>
> **Why:** `ValueMarks` are carried on `cty.Value` results rather than tracked in a side table, which guarantees propagation through functions, conditionals, and nested collections.

**6.** A pipeline runs `terraform apply -refresh=false` on a state that was last refreshed days ago. Give one concrete failure it can produce and the invariant it violates.

> [!success]- Show solution
> **Answer:** It can attempt to create a resource that already exists remotely, or delete one that was removed manually. It evaluates `PlanResourceChange` with a stale prior state instead of `S_real`.
>
> **Why:** Refresh is the `Read` leg of the three-way reconciliation; skipping it removes the comparison against live infrastructure.

**7.** An ephemeral resource's attribute is referenced by a managed resource's persistent attribute. What error class do you expect in Terraform 1.10+ or OpenTofu 1.11+?

> [!success]- Show solution
> **Answer:** The ephemeral value cannot be stored in state, so the configuration is rejected; it must be consumed by an ephemeral-safe context within the same operation.
>
> **Why:** The `ephemeral` mark enforces the invariant that ephemeral values never persist to state; it propagates through expressions like the sensitive mark and constrains where values may terminate.

## References

1. Kahn, A. B. (1962). *Topological Sorting of Large Networks.* Communications of the ACM 5(11), 558–562. https://doi.org/10.1145/368996.369025
2. Tarjan, R. (1972). *Depth-First Search and Linear Graph Algorithms.* SIAM Journal on Computing 1(2), 146–160. https://doi.org/10.1137/0201010
3. Hummer, W., Rosenberg, F., Oliveira, F., and Eilam, T. (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19
4. Shambaugh, R., Weiss, A., and Guha, A. (2016). *Rehearsal: A Configuration Verification Tool for Puppet.* ACM PLDI 2016. https://doi.org/10.1145/2908080.2908083
5. Sokolowski, D., and Salvaneschi, G. (2023). *Towards Reliable Infrastructure as Code.* IEEE ICSA-C 2023. https://doi.org/10.1109/ICSA-C57050.2023.00072
6. HashiCorp Terraform Documentation — *Resource Graph* and `terraform graph` command reference. https://developer.hashicorp.com/terraform/internals/graph and https://developer.hashicorp.com/terraform/cli/commands/graph
7. OpenTofu Documentation — *OpenTofu Core concepts and state encryption.* https://opentofu.org/docs/

**Next chapter:** [[DevOps/Terraform/03_Engine_And_State/07_Multi_Cloud_Backends_Performance_And_State_Disaster_Recovery|07 — Multi-cloud backends, performance, and state disaster recovery]]
