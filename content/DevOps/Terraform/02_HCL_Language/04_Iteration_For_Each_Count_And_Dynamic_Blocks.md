---
tags: [terraform, azure, iac, devops, learning, hcl, iteration, for-each, count, dynamic-blocks]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Terraform: Up and Running, 3rd ed. (Brikman), Ch. 5 — loops, conditionals, and gotchas"
  - "Mastering Terraform (Tinderholt), Ch. 2 — for_each, count, for, conditionals, splat, and dynamic blocks"
  - "Terraform in Depth (Hafner), Ch. 4 — count and for_each, for expressions, splat, and dynamic blocks"
  - "Terraform at Scale (Glenn), Ch. 3–4 and Ch. 11; Terraform Associate (003) Exam Guide, Ch. 7 and Ch. 10"
  - "https://developer.hashicorp.com/terraform/language/meta-arguments/count"
  - "https://developer.hashicorp.com/terraform/language/meta-arguments/for-each"
  - "https://developer.hashicorp.com/terraform/language/expressions/for"
  - "https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019: https://doi.org/10.1109/ICSE.2019.00033"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, ICSE 2020: https://doi.org/10.1145/3377811.3380409"
  - "S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2021), Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics, IEEE TSE: https://doi.org/10.1109/TSE.2021.3051492"
---

# 2.4 — Iteration: for_each, count, for expressions, and dynamic blocks

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 2 — HCL Language|HCL Language]] · Prev: [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions|Expressions, templates, and functions]] · Next: [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources|Utility providers and state-only resources]]

> [!abstract] Abstract
> Terraform provides four iteration constructs that appear similar yet differ in whether they instantiate infrastructure and how they anchor instance identity. This chapter contrasts positional `count` addressing with keyed `for_each` addressing, formalizes the index-shift hazard as a mapping between configuration elements and state addresses, and analyzes comprehension and grouping semantics in `for` expressions. Defect-taxonomy findings [2] and structural-complexity metrics [3] explain why indexed fleets break on mid-list edits and why named keys reduce both replacement risk and review cost. Security-smell research [1] further shows that generated rule sets must remain auditable, which motivates the ownership model for inline versus separate NSG rules.

**In one sentence:** You use `count` only to switch a single resource on or off, you use `for_each` to create named copies of a resource or module, you use `for` expressions to transform data you already have, and you use `dynamic` blocks to repeat nested blocks inside one resource.

If you remember only one thing: **Identity is the whole lesson.** A `count` instance is identified by position (`[1]`), so removing the middle item destroys and recreates everything after it, whereas a `for_each` instance is identified by its key (`["web"]`), so removing one key destroys only that one instance.

In the previous note, you learned how to compute values with expressions, templates, and functions. Those computed values now raise the next practical question: how do you create three subnets, forty firewall rules, or an optional bastion host without copy-pasting the same block forty times? This note answers that question with four constructs that look similar but do different jobs, and the differences matter most on the second apply, not the first.

> [!info] New to iteration in a declarative language?
> Terraform has no imperative `for` loop and no `if` statement you can drop around a resource. `for_each` duplicates a block once per labeled entry, a `for` expression rewrites a collection into a new value, and a `dynamic` block expands nested blocks inside one parent resource; only the first two create infrastructure.

Figure 1 summarizes the decision among the four iteration constructs according to lifecycle effect and required identity.

```mermaid
flowchart TD
  q{"Need real Azure objects?"}
  q -->|"yes"| how{"Stable key per instance?"}
  q -->|"no"| data{"Transform existing data?"}
  how -->|"single on/off toggle"| count["count = cond ? 1 : 0"]
  how -->|"named collection"| fe["for_each over map or set"]
  data -->|"reshape data"| forx["for expression (list, map, filter, group)"]
  data -->|"repeat nested block"| dyn["dynamic block with content"]
```

*Figure 1: Choosing an iteration construct — `count` is reserved for 0/1 toggles, `for_each` owns keyed infrastructure, `for` expressions reshape data, and `dynamic` blocks repeat nested blocks.*

## 1. Four constructs, four different jobs

Start by separating the jobs before you memorize syntax. `count` and `for_each` are meta-arguments: they decide how many instances of a `resource` or `module` block exist, and each instance gets its own state address. A `for` expression is a value expression: it takes a collection you already have and returns a new list or map, but it creates nothing in Azure. A `dynamic` block is a generator for nested blocks: it repeats a sub-block such as `security_rule` inside a single parent resource.

Table 1 is the decision aid to internalize before writing any loop. Read it left to right: first ask whether you need real resources, named copies, or transformed data, and only then pick the construct.

*Table 1: Iteration constructs compared by lifecycle effect, instance identity, and intended use.*

| Construct | Creates real Azure objects? | Instance identity | Use it for | Avoid it for |
|---|---|---|---|---|
| `count` | Yes, numbered copies | Position, such as `[0]` and `[1]` | A 0/1 conditional toggle only | Any list a human will edit in the middle |
| `for_each` | Yes, keyed copies | Key, such as `["web"]` | Subnets, rules, role assignments, modules | Raw lists, and values unknown at plan time |
| `for` expression | No, transforms data | Not applicable | Lists, maps, filtering, grouping | Creating resources directly |
| `dynamic` block | Repeats nested blocks | Iterator named after the block | Repeated sub-blocks driven by data | Top-level resources and modules |

## 2. How count works, and why you should restrict it to a 0/1 toggle

`count` is Terraform's oldest and simplest iteration construct: set it to an integer and Terraform creates that many copies of the block, exposing `count.index` (zero-based) inside each copy. Brikman introduces it with three IAM users named by index, and the pattern transfers directly to Azure, for example when you spread identical virtual machines across zones with `zone = count.index + 1`. The construct is not wrong; it is simply identified by position, and position is fragile.

That fragility hides until the day someone edits the middle of the list. Walk through the exact disaster on Azure subnets. You create `web`, `api`, and `data` subnets with `count = length(var.subnet_names)`, so state holds `azurerm_subnet.main[0]` = `web`, `[1]` = `api`, and `[2]` = `data`. A teammate removes `api` from the list, and now Terraform reads `[0]` = `web`, `[1]` = `data`, and nothing at `[2]`.

The hazard follows directly from the address mapping. Let an ordered input be $L = [r_0, r_1, \dots, r_{n-1}]$; `count` binds each element to a state address by index, and deleting position $j$ shifts every trailing element by one:

$$A_i = (T, N[i]), \qquad L' = [r_0, \dots, r_{j-1}, r_{j+1}, \dots, r_{n-1}] \implies A'_i \leftrightarrow r_{i+1} \text{ for all } i \ge j$$

Symbol $T$ is the resource type, $N$ is the local block name, $A_i$ is the state address of instance $i$, and $L'$ is the edited list; because Terraform compares the new value at $A'_i$ against the old value at $A_i$, every trailing address appears renamed, so $n - 1 - j$ instances are proposed for replacement when the arguments are force-new. Rahman et al. document idempotency and dependency mistakes as recurring defect categories in real IaC scripts [2], and index-shift churn is the canonical idempotency failure caused by unstable identity.

**Bad:** A positional list of named subnets, where a middle removal renames and recreates trailing subnets:

```hcl
variable "subnet_names" {
  type    = list(string)
  default = ["web", "api", "data"]
}

variable "address_space" {
  type    = list(string)
  default = ["10.0.10.0/24", "10.0.20.0/24", "10.0.30.0/24"]
}

resource "azurerm_subnet" "main" {
  count                = length(var.subnet_names)
  name                 = var.subnet_names[count.index]
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.address_space[count.index]]
}
```

Terraform has no concept of "the api subnet"; it only knows index `1`. It therefore plans to rename `azurerm_subnet.main[1]` from `api` to `data` and to destroy `azurerm_subnet.main[2]`. Because `name` and `address_prefixes` force replacement on a subnet, that rename becomes a destroy and recreate, and every network interface, route, or workload attached to the old `data` subnet is disrupted for what looked like a one-line list edit. Glenn and the Associate (003) exam literature both name this index-shift recreation as the single most repeated `count` trap.

> [!warning] Production and exam trap
> Removing or inserting a middle element in a `count`-based list shifts every later index. Terraform then destroys and recreates the shifted resources because each index now points at a different real object. If your `count` list names real things that humans will edit, you have already scheduled that outage.

The safe home for `count` is the conditional toggle, where the only values are `0` and `1` and there is no list to shift. This is the idiom every book teaches: `count = var.enable ? 1 : 0` for an optional feature such as a bastion subnet, a diagnostic setting, or a scheduled autoscale action that only production needs.

**Good:** `count` used only as an on/off switch for one optional subnet:

```hcl
variable "enable_bastion" {
  type    = bool
  default = false
}

resource "azurerm_subnet" "bastion" {
  count                = var.enable_bastion ? 1 : 0
  name                 = "AzureBastionSubnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.250.0/24"]
}
```

When you switch the toggle off, Terraform destroys only `azurerm_subnet.bastion[0]`, and when you switch it on, Terraform creates only that instance. No other resource has an index that can move. That stability is why the rule in mature codebases is absolute: reserve `count` for 0/1 conditionals, and use `for_each` for every real collection.

> [!question]- Think first: You remove `api` from a `count`-based subnet list, and the plan destroys and recreates the `data` subnet. Why?
> **Solution:** Because `count` addresses are positions, so `data` moved from index 2 to index 1, and Terraform reads index 1 as a rename from `api` to `data`. A changed `name` or `address_prefixes` forces the subnet replacement while index 2 is destroyed, because `count` has no stable key to distinguish the two subnets.

## 3. How for_each works: maps, sets, and stable string addresses

`for_each` solves the identity problem by keying each instance with a string from the collection itself. Over a map, each instance is addressed as `["web"]`, and inside the block `each.key` is the map key while `each.value` is the whole value for that key. Over a set of strings, each element is both key and value, so `each.key == each.value`. Removing one key from the source map then destroys exactly one instance, and every other address stays put.

Formally, a map input $M$ induces a bijection $\phi: K \to R$ between key set $K$ and desired instance set $R$, and each instance is addressed by its key rather than by a position:

$$A_k = (T, N[k]), \qquad \phi(k) = r_k \in R, \qquad M \setminus \{k^*\} \implies \text{destroy only } r_{k^*}$$

Symbol $K$ is the set of map keys, $R$ the set of instance specifications, $\phi$ the key-to-instance map, $T$ and $N$ the resource type and local name, and $k^*$ the removed key; because the bijection preserves every other key, removing $k^*$ leaves all remaining addresses $A_k$ unchanged. Figure 2 contrasts the positional binding of `count` with the keyed binding of `for_each`.

```mermaid
flowchart LR
  subgraph c["count: positional identity"]
    c0["address [0] -> web"] --- c1["address [1] -> api"] --- c2["address [2] -> data"]
  end
  subgraph f["for_each: keyed identity"]
    f0["address key web -> web"] --- f1["address key api -> api"] --- f2["address key data -> data"]
  end
```

*Figure 2: `count` binds instances to positions and shifts on removal, whereas `for_each` binds each instance to a stable key.*

The subnet example is the canonical Azure use case. Each subnet needs its own name and address prefix, so you model the subnets as a map of objects keyed by a stable name, and you read `each.key` for the name and `each.value.address_prefix` for the prefix. State now holds `azurerm_subnet.main["web"]`, `azurerm_subnet.main["api"]`, and `azurerm_subnet.main["data"]`, and deleting `api` from the map destroys only `azurerm_subnet.main["api"]`.

**Good:** Keyed subnets with `for_each` over a map of objects:

```hcl
variable "subnets" {
  type = map(object({
    address_prefix = string
  }))
  default = {
    web = {
      address_prefix = "10.0.10.0/24"
    }
    api = {
      address_prefix = "10.0.20.0/24"
    }
    data = {
      address_prefix = "10.0.30.0/24"
    }
  }
}

resource "azurerm_subnet" "main" {
  for_each             = var.subnets
  name                 = each.key
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [each.value.address_prefix]
}
```

You commonly meet inputs as lists, because operators and modules hand you `["web", "api"]`-style lists of names. Terraform refuses a raw list in a resource-level `for_each`, for a precise reason: a list has no stable key to use as an instance address, so Terraform cannot tell which instance is which after an edit. You convert the list with `toset()`, which deduplicates it and makes each element its own key; you lose ordering and duplicates, and for named infrastructure that trade is almost always correct.

**Bad:** Writing `for_each = var.service_names` where `service_names` is a `list(string)` fails at plan time, because a list offers positions, not stable keys. Terraform rejects the block before any Azure call.

**Good:** Converting the list to a set first, so each name becomes a stable key:

```hcl
variable "service_names" {
  type    = list(string)
  default = ["web", "api"]
}

variable "subnet_prefixes" {
  type    = map(string)
  default = {
    web = "10.0.10.0/24"
    api = "10.0.20.0/24"
  }
}

resource "azurerm_subnet" "main" {
  for_each             = toset(var.service_names)
  name                 = each.value
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.subnet_prefixes[each.value]]
}
```

> [!question]- Think first: `for_each = var.service_names` fails because `service_names` is a `list(string)`. Why does Terraform reject it, and what are your two fixes?
> **Solution:** A list offers positions rather than stable keys, so Terraform cannot tell which instance is which after an edit. Convert the list with `toset(var.service_names)` when the element is the whole configuration, or model a map of objects when instances differ by more than their name.

Notice that `toset()` gives you names but not prefixes, so real code either keeps the map-of-objects form above or looks each prefix up by `each.value`; you never invent a prefix inside the loop. Prefer a map when instances differ by more than their name, and use `toset(var.list)` only when the single string is the whole configuration.

Accessing instances follows the same identity rule. With `for_each`, you read one instance by key, such as `azurerm_subnet.main["web"].id`, and you read all instances as a map with `values(azurerm_subnet.main)` or with a `for` expression. With `count`, you read by index, such as `azurerm_subnet.bastion[0].id`, and a toggle that is currently off has no `[0]` to read, so you guard such reads with a conditional expression or a `try()`.

> [!tip] Expert corner
> Choose the `for_each` key as if it were a database primary key, because in state it is one. Favor short, stable, human-readable names such as `web` over generated GUIDs or object hashes, and never key instances by a value that a later apply might change casually, such as a random suffix or a timestamp.

## 4. The unknown-at-plan limitation, and the clean fixes

Both `count` and `for_each` must be known at the start of the plan, before Terraform knows what apply will produce. Terraform builds the dependency graph first, expands every instance address from the meta-argument, and only then plans attribute values. If the collection itself depends on a resource attribute that does not exist yet, or on an impure function such as `timestamp()` or `uuid()`, Terraform cannot even name the instances, so it stops with an "Invalid for_each argument" error. Data sources that resolve during the initial refresh are the exception; data that depends on resources created in the same apply is not.

**Bad:** Writing `for_each = azurerm_virtual_network.main.subnet` derives the collection from a resource created in the same apply, so its members are unknown when Terraform expands instance addresses.

The instinct behind the bad example is understandable, but the fix is a design change, not a flag. First, depend on the input, not the computed output: if the subnet names and prefixes are knowable from variables or `locals`, put them there, because variables are known before the graph exists. Second, if the values genuinely originate in Azure, read them with a data source in a separate, earlier layer or root module, and pass the results in as variables to the consuming layer. Third, when only the count must be known early, Hafner's indirection works: set `count = length(var.subnet_names)` and pull each value out later with `element(var.subnet_names, count.index)`, accepting the positional fragility only where you have fenced the list.

Splitting one apply into targeted applies is the seductive non-fix. Terraform sometimes suggests creating the upstream resource first with `-target` and then applying the rest, and Hafner calls this approach, bluntly, a horrible practice. You give up the declarative guarantee that one apply converges the whole configuration; you make pipelines order-dependent, and you teach every future operator a fragile manual choreography for a problem that a variable or a layer boundary solves permanently.

## 5. How for expressions transform data: lists, maps, filtering, grouping, and splat

A `for` expression is Terraform's list comprehension. It iterates over a list, set, map, or object you already have and returns a transformed collection; over a list you receive only the value, while over a map or object you receive both key and value. Square brackets return a list, curly braces return a map or object, and in a map-producing expression the `=>` operator separates the new key from the new value.

A comprehension evaluates a projection function over a source collection, optionally guarded by a predicate $P$, and the map form binds each element to a derived key:

$$[\, f(x) \mid x \in X,\ P(x) \,], \qquad \{\, k(x) \mapsto v(x) \mid x \in X \,\}$$

Symbol $X$ is the input list, set, map, or object, $x$ ranges over its elements (or key-value pairs), $P(x)$ is the optional trailing `if` predicate, $f$ is the value projection, $k$ derives the output key, and $v$ derives the output value; grouping mode with `...` maps each key to the list of all values sharing it instead of failing on duplicate keys.

Filtering is built into the syntax with a trailing `if` clause, which is how you drop `null` entries or keep only production subnets without a separate resource-level conditional. The examples below iterate over a `subnet_details` map whose values carry `address_prefix` and `public` fields. Grouping mode uses a trailing ellipsis (`...`) after the value: when several inputs produce the same key, Terraform collects their values into a list under that key instead of erroring on duplicates. That makes grouping the right tool for "servers grouped by subnet" questions, where the key repeats by design.

```hcl
locals {
  public_prefixes = [for name, subnet in var.subnet_details : subnet.address_prefix if subnet.public]
  prefix_by_name  = { for name, subnet in var.subnet_details : name => subnet.address_prefix }
}
```

*Table 2: Identity and lifecycle semantics of `count`, `for_each`, and `for` expressions.*

| Property | `count` | `for_each` (map) | `for` expression |
|---|---|---|---|
| State address | `resource.name[i]` | `resource.name["key"]` | not applicable |
| Removal of middle element | shifts all trailing indices | removes only the matching key | recomputes data only |
| Accepted input shape | integer count | map, object, or set | any collection |
| Creates Azure objects | yes | yes | no |
| Safe default use | 0/1 toggle | keyed fleet | projection, filter, grouping |

The splat expression `[*]` is shorthand for the most common `for` projection. Writing `aws_iam_user.example[*].arn` for a `count`-based resource in Brikman's example, or `values(azurerm_subnet.main)[*].id` for a `for_each` resource on Azure, means "take every instance and collect this one attribute into a list." Everything splat can do, a `for` expression can also do; splat simply removes boilerplate. Remember its boundary: splat has no `if` clause, so the moment you need filtering, you switch to a `for` expression with `if`.

```hcl
output "all_subnet_ids" {
  value = values(azurerm_subnet.main)[*].id
}
```

Keep the jobs separate in your head and your code gets simpler. Use `for_each` when the loop must create infrastructure, use a `for` expression when the loop must reshape data feeding an argument, an output, or a `local`, and never expect a `for` expression to create or destroy anything in Azure.

> [!question]- Think first: You need subnet IDs grouped by tier, and several subnets can share a tier. Which construct fits, and what syntax captures the duplicates?
> **Solution:** Use a `for` expression in grouping mode, such as `{for name, subnet in azurerm_subnet.main : var.subnet_tiers[name] => subnet.id...}`. The trailing ellipsis collects values from repeated keys into a list under each key instead of erroring on duplicate keys.

## 6. How dynamic blocks repeat nested blocks inside one resource

Many Azure resources are configured with repeated nested blocks rather than single arguments: security rules inside a network security group, network rules inside a Key Vault, or conditions and actions inside a Front Door rule. You cannot put `for_each` on a sub-block directly, so Terraform provides the `dynamic` block, which generates sub-blocks from a collection. You name the `dynamic` block after the sub-block it creates, and inside `content` you refer to the current item through that name, such as `security_rule.value.protocol`, rather than through `each`.

That naming rule is also what makes nesting possible. Because the iterator is named after the block label, an outer dynamic block and an inner dynamic block each get their own iterator name, so an inner rule can still reference the outer item. You will rarely need nesting, but when you do, such as repeated match conditions inside each Front Door rule, the separate names are what keep the references unambiguous.

The concrete Azure pattern combines a variable holding rule objects with a `dynamic "security_rule"` block that projects each object into the nested block. Note what this example creates: the rules live *inside* the `azurerm_network_security_group` resource as inline blocks, which is a deliberate ownership choice whose consequences Section 7 examines.

```hcl
variable "nsg_rules" {
  type = list(object({
    name        = string
    priority    = number
    direction   = string
    access      = string
    protocol    = string
    source_port = string
    dest_port   = string
    source      = string
    destination = string
  }))
}

resource "azurerm_network_security_group" "main" {
  name                = "nsg-app-prod-euwe"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  dynamic "security_rule" {
    for_each = var.nsg_rules
    content {
      name                       = security_rule.value.name
      priority                   = security_rule.value.priority
      direction                  = security_rule.value.direction
      access                     = security_rule.value.access
      protocol                   = security_rule.value.protocol
      source_port_range          = security_rule.value.source_port
      destination_port_range     = security_rule.value.dest_port
      source_address_prefix      = security_rule.value.source
      destination_address_prefix = security_rule.value.destination
    }
  }
}
```

A `dynamic` block also works as a conditional toggle for a single nested block. Because `dynamic` accepts lists, you set `for_each = var.condition ? ["placeholder"] : []`, and the placeholder value is never used; an empty list generates no block, and a one-element list generates exactly one. Apply the same trick to Key Vault network rules, where `network_acls` is a single optional block: generate it only when `key_vault_private_only` is true.

```hcl
variable "key_vault_private_only" {
  type    = bool
  default = true
}

resource "azurerm_key_vault" "main" {
  name                = "kv-app-prod-euwe"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  tenant_id           = data.azurerm_client_config.current.tenant_id
  sku_name            = "standard"

  rbac_authorization_enabled = true

  dynamic "network_acls" {
    for_each = var.key_vault_private_only ? ["enabled"] : []
    content {
      default_action             = "Deny"
      bypass                     = "AzureServices"
      virtual_network_subnet_ids = [azurerm_subnet.main["data"].id]
    }
  }
}
```

Nested dynamics follow the same rule twice: an outer `dynamic "rule"` block (iterator `rule`) wraps an inner `dynamic "match_condition"` block (iterator `match_condition`) inside its `content`. The inner content can still read `rule.value` for the enclosing rule's name and order while it iterates `match_condition.value` for each condition. You rarely need this depth, so reach for it only when the provider schema truly nests repeatable blocks inside repeatable blocks, as Front Door rule sets do.

> [!question]- Think first: How do you conditionally generate a single optional nested block such as `network_acls` with a `dynamic` block?
> **Solution:** Set `for_each = var.key_vault_private_only ? ["enabled"] : []`. An empty list generates no block and a one-element list generates exactly one block, while the placeholder value itself is never used.

## 7. The inline-block versus separate-resource trap on network security groups

Azure gives you two ways to manage NSG rules, and they fight. With inline `security_rule` blocks (written directly or generated by the `dynamic` block in Section 6), the `azurerm_network_security_group` resource owns the full rule set, and Terraform sends the complete set to Azure on every apply. With separate `azurerm_network_security_rule` resources, each rule is its own state object attached to the group by `network_security_group_name`, and Terraform plans rule-by-rule diffs. Mixing both models on the same NSG makes Terraform and Azure disagree about who owns the rules, and the result is the classic perpetual diff: every plan proposes to add, remove, or reorder rules that the other model just wrote. Figure 3 depicts the two ownership models that must never share a single NSG.

```mermaid
flowchart LR
    subgraph Inline["Inline ownership"]
        A["azurerm_network_security_group<br/>with security_rule blocks"]
    end
    subgraph Separate["Separate ownership"]
        B["azurerm_network_security_group<br/>without inline rules"]
        C["azurerm_network_security_rule<br/>one resource per rule"]
        B --- C
    end
    A -. "never both on one NSG" .-> C
```

*Figure 3: Network security group ownership models — inline blocks and separate rule resources must never coexist on the same NSG.*

**Bad:** An NSG with inline rules, plus separate rule resources pointed at the same group:

```hcl
resource "azurerm_network_security_group" "main" {
  name                = "nsg-app-prod-euwe"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  security_rule {
    name                       = "allow-https-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

resource "azurerm_network_security_rule" "extra" {
  name                        = "allow-ssh-admin"
  priority                    = 110
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  source_port_range           = "*"
  destination_port_range      = "22"
  source_address_prefix       = "203.0.113.10/32"
  destination_address_prefix  = "*"
  resource_group_name         = azurerm_resource_group.main.name
  network_security_group_name = azurerm_network_security_group.main.name
}
```

On the next apply, the NSG resource tries to enforce its inline set, which does not include the SSH rule that the separate resource created, so Terraform plans to delete the rule that its sibling resource just created. The plan never converges, reviewers stop trusting plans, and someone eventually applies a destructive change believing it is harmless drift correction. The failure is not a provider bug; it is two owners writing to one Azure object.

Ownership boundaries are also security boundaries. Rahman et al. catalog overly permissive access as one of the recurring security smells in IaC scripts [1], and rule sets that are generated in bulk are particularly easy to audit only when each rule maps to a named, reviewable object whose source address and port scope are explicit. Separate rule resources keyed by name make such per-rule review practical, whereas an opaque inline list makes a single overly broad rule harder to isolate in review.

**Good:** One owner per NSG — separate rule resources keyed by name with `for_each`, converting the rule list to a map first, and an NSG with no inline rules:

```hcl
resource "azurerm_network_security_group" "main" {
  name                = "nsg-app-prod-euwe"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
}

resource "azurerm_network_security_rule" "main" {
  for_each                    = { for rule in var.nsg_rules : rule.name => rule }
  name                        = each.value.name
  priority                    = each.value.priority
  direction                   = each.value.direction
  access                      = each.value.access
  protocol                    = each.value.protocol
  source_port_range           = each.value.source_port
  destination_port_range      = each.value.dest_port
  source_address_prefix       = each.value.source
  destination_address_prefix  = each.value.destination
  resource_group_name         = azurerm_resource_group.main.name
  network_security_group_name = azurerm_network_security_group.main.name
}
```

Choose separate rule resources when different teams own different rules, when rules change at different cadences, or when you need per-rule diffs in review. Choose inline rules only when one module owns the entire rule set as a single unit and nobody else may touch the group. Whichever you pick, enforce the choice in review, because the plan will not warn you until the perpetual diff starts.

Iteration also changes the metrics that predict maintainability risk. Dalla Palma et al. show that structural product and process metrics of IaC code correlate with defect density [3]; replacing dozens of copied blocks with one keyed `for_each` resource reduces duplication and review surface, whereas a positional `count` fleet trades that complexity for identity fragility that surfaces only on later edits.

> [!warning] Production and exam trap
> `count` cannot be combined with `for_each` on the same block, and a resource-level `for_each` cannot accept a raw list. The exam and production answers are identical: convert lists with `toset()` when the element is the whole configuration, prefer a map of objects when instances carry several fields, and keep `count` for the 0/1 toggle.

## Key takeaways

- `count` identities are positional (`[1]`), so editing the middle of a `count` list destroys and recreates every trailing instance; reserve `count` for `cond ? 1 : 0` toggles.
- `for_each` identities are keys (`["web"]`), so removing one map entry destroys only that instance.
- Resource-level `for_each` accepts maps, objects, and sets only; convert lists with `toset()` and accept deduplication and loss of order.
- Inside `for_each`, `each.key` and `each.value` expose the current entry; for sets, both hold the same element.
- Terraform must know both meta-arguments at plan time; depend on variables and locals, split layers at data-source boundaries, and never treat `-target` bootstrapping as normal practice.
- `for` expressions transform data (`[for ...]`, `{for k, v in ... : k => v}`, `if` filtering, `...` grouping), and splat `[*]` is boilerplate-free projection without filtering.
- `dynamic` blocks repeat nested blocks with an iterator named after the block, support the `cond ? ["placeholder"] : []` toggle, and nest when labels differ.
- Give every NSG exactly one rule owner: either inline `security_rule` blocks or separate `azurerm_network_security_rule` resources, never both.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

You remove `api` from a `count`-based subnet list and the plan destroys and recreates the `data` subnet. Why?

> [!success]- Show solution
> **Answer:** Because `count` addresses are positions, so `data` moved from index 2 to index 1.
>
> **Why:** Terraform treats the rename at index 1 as a forced replacement because the `name` and `address_prefixes` changed, and it destroys index 2 because nothing remains there.

### Question 2

Why does `for_each = var.subnet_names` on a `list(string)` variable fail, and what is the fix when instances differ only by name?

> [!success]- Show solution
> **Answer:** Lists have no stable keys for state addresses, so you convert with `toset(var.subnet_names)` and read `each.value`.
>
> **Why:** A set gives each name its own key and deduplicates the list. If prefixes or sizes differ per subnet, use a map of objects instead so each instance carries its full configuration.

### Question 3

Your `for_each` collection is built from `azurerm_virtual_network.main.subnet` in the same apply and Terraform errors. What are the clean fixes?

> [!success]- Show solution
> **Answer:** Move the names and prefixes into variables or `locals`, or read them via a data source in an earlier layer.
>
> **Why:** Terraform must know every instance address before it can build the graph, and attributes of a resource created in the same apply are unknown at that point. Targeted first applies with `-target` only hide the design flaw and make pipelines order-dependent.

### Question 4

You need subnet IDs grouped by tier, with several subnets possibly sharing a tier. Which construct fits, and what syntax captures the duplicates?

> [!success]- Show solution
> **Answer:** A `for` expression in grouping mode: `{for name, subnet in azurerm_subnet.main : var.subnet_tiers[name] => subnet.id...}`.
>
> **Why:** The trailing ellipsis collects values from repeated keys into a list under each key instead of erroring on duplicate keys, which makes it the right tool when the key repeats by design.

### Question 5

When is splat `[*]` the wrong choice compared with a `for` expression?

> [!success]- Show solution
> **Answer:** Whenever you need filtering or transformation beyond one attribute projection.
>
> **Why:** Splat has no `if` clause, so the moment you need to drop entries or reshape values you switch to `[for ... : ... if ...]`.

### Question 6

A plan forever proposes deleting an SSH rule that a separate `azurerm_network_security_rule` resource manages. What is the root cause and the fix?

> [!success]- Show solution
> **Answer:** The parent NSG also declares inline `security_rule` blocks, so two owners write one rule set.
>
> **Why:** Remove the inline blocks and keep only the separate rule resources, keyed with `for_each`, so each rule has exactly one owner and Terraform plans rule-by-rule diffs.

### Question 7

What does this block generate when `var.key_vault_private_only` is `false`, and what changes when it is `true`?

```hcl
dynamic "network_acls" {
  for_each = var.key_vault_private_only ? ["enabled"] : []
  content {
    default_action = "Deny"
    bypass         = "AzureServices"
  }
}
```

> [!success]- Show solution
> **Answer:** When `false`, it generates zero `network_acls` blocks; when `true`, it generates exactly one block with `default_action = "Deny"` and `bypass = "AzureServices"`.
>
> **Why:** The empty list produces no block and the one-element list produces one, while the placeholder string `"enabled"` is never referenced inside `content`.

### Question 8

Given the `subnet_details` input below, what do the two locals evaluate to?

```hcl
variable "subnet_details" {
  type = map(object({
    address_prefix = string
    public         = bool
  }))
  default = {
    web  = { address_prefix = "10.0.10.0/24", public = true }
    api  = { address_prefix = "10.0.20.0/24", public = false }
    data = { address_prefix = "10.0.30.0/24", public = false }
  }
}

locals {
  public_prefixes = [for name, subnet in var.subnet_details : subnet.address_prefix if subnet.public]
  prefix_by_name  = { for name, subnet in var.subnet_details : name => subnet.address_prefix }
}
```

> [!success]- Show solution
> **Answer:** `public_prefixes` is `["10.0.10.0/24"]`, and `prefix_by_name` is `{ web = "10.0.10.0/24", api = "10.0.20.0/24", data = "10.0.30.0/24" }`.
>
> **Why:** The first expression uses a trailing `if` clause to keep only the public subnet and returns a list, while the second returns a map keyed by each subnet name using the `=>` operator.

## References

1. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). https://doi.org/10.1109/ICSE.2019.00033
2. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409
3. S. Dalla Palma, D. Di Nucci, F. Palomba, and D. A. Tamburri (2021). *Within-Project Defect Prediction of Infrastructure-as-Code Using Product and Process Metrics.* IEEE Transactions on Software Engineering. https://doi.org/10.1109/TSE.2021.3051492

**Next chapter:** Iteration is solved, but real infrastructure also needs randomness, time, keys, files, archives, and HTTP calls that have no cloud resource behind them. Continue to [[DevOps/Terraform/02_HCL_Language/05_Utility_Providers_And_State_Only_Resources|Utility providers and state-only resources]] to see how HashiCorp's utility providers persist those side effects in state without creating perpetual diffs.
