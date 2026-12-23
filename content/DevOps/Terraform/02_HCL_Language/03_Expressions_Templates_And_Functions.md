---
tags: [terraform, hcl, expressions, functions, azure, iac, devops, learning]
created: 2026-12-16
updated: 2026-12-23
source:
  - Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 8 (complete built-in function catalog)
  - Robert Hafner, Terraform in Depth, Ch. 2, Ch. 4, and Ch. 10 (expressions, templates, provider functions, and CIDR functions)
  - Robert Glenn, Terraform at Scale, Ch. 3 (logic placement, operators, templates, and function families)
  - Mark Tinderholt, Mastering Terraform, Ch. 2 (function catalog by family and Azure examples)
  - HashiCorp Terraform documentation, Functions: https://developer.hashicorp.com/terraform/language/functions
  - HashiCorp Terraform documentation, Template syntax: https://developer.hashicorp.com/terraform/language/expressions/strings
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013: https://doi.org/10.1007/978-3-642-45065-5_19"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, ICSE 2020: https://doi.org/10.1145/3377811.3380409"
  - "P. Jana et al. (2026), TerraFormer: Automated Infrastructure-as-Code with LLMs Fine-Tuned via Policy-Guided Verifier Feedback, ICSE / arXiv:2601.08734: https://doi.org/10.1145/3786583.3786898"
---

# 2.3 — Expressions, templates, and functions

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 2 — HCL Language|HCL Language]] · Prev: [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs|Variables, types, locals, and outputs]] · Next: [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks|Iteration: for_each, count, for expressions, and dynamic blocks]]

> [!abstract] Abstract
> HCL expressions compose variables, locals, templates, operators, and functions into deterministic value computations that feed declarative blocks. This chapter formalizes type unification in conditionals, the pure-impure function distinction, and the CIDR arithmetic that underpins Azure subnet allocation. The idempotency model of Hummer et al. [1] explains why impure calls such as `timestamp()` manufacture perpetual diffs, while empirical defect taxonomies [2] show that conditional and syntax mistakes cluster around expression complexity. The chapter concludes that routing computation through named pure `locals` produces both plan stability and verifier-friendly configuration, a property also emphasized in policy-guided synthesis research [3].

**In one sentence:** Expressions compute values from variables, locals, and resource references with operators and functions, and disciplined teams keep that computation in named `locals` values rather than burying it inline inside resource blocks.

If you remember only one thing: a pure function such as `cidrsubnet` or `uuidv5` returns the same output for the same inputs on every run, while an impure function such as `timestamp` or `uuid` manufactures a brand-new value every evaluation and therefore manufactures a perpetual diff.

You now know how typed values enter a module and how outputs publish them, so this note teaches you to transform those values. Operators make decisions, templates render text such as cloud-init scripts and policy documents, and the built-in function catalog performs the everyday data work of Azure configuration.

> [!info] New to expressions and functions?
> An HCL expression is a computation written directly into configuration: variables supply the operands, a `local` stores an intermediate result under a meaningful name, and a function is a named operation such as a subnet splitter invoked with typed arguments.

Figure 1 traces the evaluation pipeline from typed inputs through pure computation into resource arguments, and isolates the path by which impure calls create perpetual diffs.

```mermaid
flowchart LR
  inputs["Variables, locals, data attributes"] --> eval["Expression evaluation (operators, ternary, templates)"]
  eval --> pure["Pure functions (cidrsubnet, uuidv5, jsonencode)"]
  pure --> result["Deterministic value"]
  result --> locals["Named local"]
  locals --> args["Resource and data arguments"]
  impure["Impure calls (timestamp, uuid)"] --> drift["Fresh value each evaluation"]
  drift --> diff["Perpetual plan diff"]
```

*Figure 1: Expression evaluation pipeline — pure computations route through named locals into resource arguments, whereas impure calls create unstable values that produce perpetual diffs.*

## 1. Operators and the ternary conditional

HCL expressions use familiar operator families, and Terraform applies ordinary arithmetic precedence with parentheses available when grouping is unclear. Arithmetic operators are `+`, `-`, `*`, `/`, and `%` for addition, subtraction, multiplication, division, and modulo, and they operate on numbers, with Terraform converting compatible primitive values when necessary.

Comparison operators are `==`, `!=`, `<`, `<=`, `>`, and `>=`, and logical operators are `&&`, `||`, and `!` for and, or, and not. A common Azure pattern combines them to guard a setting, such as enabling diagnostic settings only when a boolean variable is true and the environment is not a sandbox.

```hcl
locals {
  enable_diagnostics = var.enable_monitoring && var.environment != "sandbox"
  minimum_tls        = var.environment == "prod" ? "TLS1_2" : "TLS1_0"
  retention_days     = max(var.retention_days, 7)
}
```

The conditional is the ternary expression `condition ? true_value : false_value`, and it is the primitive behind count toggles, optional resources, and environment-specific defaults throughout this course. You read it as "if the condition holds, the value is the first branch, otherwise the second branch," and Terraform requires the condition to be a boolean.

```hcl
locals {
  create_nat_gateway = var.environment == "prod" ? 1 : 0
  app_subnet_cidr    = var.create_backend ? "10.0.2.0/24" : "10.0.1.0/24"
}
```

Ternary branches must **unify to a single type**, because Terraform resolves one result type for the whole conditional expression. The unification trap is that mismatched branch shapes, such as a list in one branch and a scalar in the other, or a tuple of strings against a list of numbers without a common convertible type, produce a type error at plan time even though each branch looks harmless alone. Type unification can be stated as a rule over branch types:

$$\mathrm{type}(c ? e_1 : e_2) = \mathrm{unify}\big(\mathrm{type}(e_1),\, \mathrm{type}(e_2)\big)$$

Here $c$ is the boolean condition, $e_1$ and $e_2$ are the two branch expressions, and $\mathrm{unify}$ returns the single common result type or fails if no conversion exists; a list arm and a scalar arm therefore have no common type and halt the plan. Rahman et al. classify conditional mistakes of this kind among the recurring defect categories observed across real IaC scripts [2], which makes the unification check a predictable failure mode rather than an edge case.

**Bad:**

```hcl
locals {
  # ERROR-prone: the branches do not unify to one clean shape.
  subnet_prefixes = var.split_subnets ? ["10.0.1.0/24"] : "10.0.1.0/24"
}
```

**Good:**

```hcl
locals {
  # Both branches are list(string), so the conditional unifies cleanly.
  subnet_prefixes = var.split_subnets ? ["10.0.1.0/24", "10.0.2.0/24"] : ["10.0.1.0/24"]
}
```

When unification fails, restructure so both branches deliberately produce the same type, using `toset`, `tolist`, or a wrapped list on the scalar side. Broad `any`-typed values make this worse, because Terraform cannot infer a common type at all and reports the failure far from the ternary that caused it.

> [!warning] Exam trap
> A ternary whose branches are a `list` in one arm and a bare scalar in the other is the classic type-unification failure. Wrap the scalar in a list, or convert both arms with the same function, so that the conditional has exactly one result type no matter which branch executes.

Glenn's placement rule governs everything in this section: keep logic out of `resource` blocks and into `locals`. An inline conditional inside a resource argument hides data flow inside the one place readers skim for intent, while the same conditional named in `locals.tf` becomes searchable, reusable, and testable in `terraform console`.

**Bad:**

```hcl
resource "azurerm_storage_account" "app" {
  name                     = "st${var.application}${var.environment}${var.region_short}01"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = var.environment == "prod" ? "GRS" : "LRS"
  min_tls_version          = var.environment == "prod" ? "TLS1_2" : "TLS1_0"

  tags = local.common_tags
}
```

**Good:**

```hcl
locals {
  storage_account_name = "st${var.application}${var.environment}${var.region_short}01"
  replication_type     = var.environment == "prod" ? "GRS" : "LRS"
  minimum_tls_version  = var.environment == "prod" ? "TLS1_2" : "TLS1_0"
}

resource "azurerm_storage_account" "app" {
  name                     = local.storage_account_name
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = local.replication_type
  min_tls_version          = local.minimum_tls_version

  tags = local.common_tags
}
```

The Good version makes `locals.tf` the single place anyone reads to know what production actually receives. When you find yourself writing a second `?` operator on the same theme, that repetition is Terraform telling you the value deserves a local name.

> [!question]- Think first: Your ternary reads `var.split_subnets ? ["10.0.1.0/24"] : "10.0.1.0/24"`. What fails at plan time, and how do you fix it?
> **Solution:** The branches do not unify to a single type, because one arm is a list and the other is a scalar string. Wrap the scalar arm in a list or convert both arms to the same collection type so the conditional resolves to one result type.

## 2. String templates, heredocs, and path variables

You build short strings with **string interpolation**, which embeds `${...}` expressions directly inside a quoted string. Interpolation is ideal for names, tag values, and URIs, and the expression inside the braces can be any valid expression, including a function call or a conditional.

```hcl
locals {
  key_vault_name = "kv-${var.application}-${var.environment}-${var.region_short}"
  vault_uri_ref  = "@Microsoft.KeyVault(VaultName=${local.key_vault_name};SecretName=db-password)"
}
```

Long multi-line text belongs in a **heredoc**, which opens with `<<EOT` or the indented variant `<<-EOT` and closes with a line containing only the delimiter. The indented `<<-` form strips leading spaces from every line, so the embedded script aligns with your HCL indentation instead of fighting it.

```hcl
locals {
  bootstrap_script = <<-EOT
    #!/bin/bash
    set -euo pipefail
    echo "bootstrapping ${local.key_vault_name} in ${var.environment}" >> /var/log/bootstrap.log
    systemctl enable --now shop-agent
  EOT
}
```

Template directives add control flow inside those strings. The `%{ if ... } ... %{ else } ... %{ endif }` directive renders one branch of text, and the `%{ for ... } ... %{ endfor }` directive repeats a chunk per collection element. A leading `~` strips adjacent whitespace when the rendered output must be exact, as with generated JSON or YAML.

For anything larger than a snippet, render from a file with `templatefile()`, which reads a template file, evaluates its directives and interpolations against a map of variables you pass, and returns the finished string. Keep the template beside the module that uses it, and keep the variable map as a named local so the rendered contract is reviewable in one place.

```hcl
locals {
  rendered_user_data = templatefile("${path.module}/templates/user-data.sh.tftpl", {
    environment      = var.environment
    key_vault_name   = local.key_vault_name
    monitoring_space = azurerm_log_analytics_workspace.main.workspace_id
  })
}
```

> [!question]- Think first: Your module reads a template with `${path.cwd}/templates/user-data.sh.tftpl` and works on your laptop but fails in CI. Which path variable fixes it, and why?
> **Solution:** Replace `path.cwd` with `path.module`. `path.cwd` is the directory from which the operator ran Terraform, so it changes with the shell or pipeline runner, while `path.module` always resolves to the directory of the module containing the expression.

Three built-in path variables tell you where you are standing, and confusing them is a reliable source of works-on-my-machine failures. `path.module` is the directory of the current module. `path.root` is the directory of the root module that invoked everything. `path.cwd` is the directory from which you ran the Terraform command, which changes with your shell and should almost never appear in reusable code.

*Table 1: Built-in path variables and their safe usage in reusable modules.*

| Path variable | Meaning | Safe use |
| --- | --- | --- |
| `path.module` | directory of the module containing the expression | default choice for files that belong to the module |
| `path.root` | directory of the root module | rare, only when the root genuinely owns the asset |
| `path.cwd` | current working directory of the operator | avoid in module code, because it depends on who ran the command |

> [!warning] Production trap
> A `file()` or `templatefile()` path built from `path.cwd` works in your terminal and fails in CI, because the pipeline runner stands in a different directory. Anchor every module-owned file to `path.module`, and reserve `path.root` for the deliberate case where the root module owns templates for all of its children.

## 3. Pure versus impure functions

Functions transform data, and they never act on Azure directly. Creating and destroying objects is the job of resources and data sources, while a function such as `lower`, `cidrsubnet`, or `jsonencode` merely computes a return value from its arguments.

That purity distinction has a sharp operational edge. A **pure function** returns the same result for the same inputs every time, so plans stay stable and reviewable, while an **impure function** returns a new value on each evaluation, so embedding it in a resource argument manufactures a perpetual diff in which every plan proposes a change and every apply appears busy while accomplishing nothing.

Purity and convergence admit compact formal statements. A function $f$ is pure when identical inputs yield identical outputs, and a reconciliation transition $h$ over state $S$ is idempotent when a second application changes nothing, the property that Hummer et al. define and test for IaC frameworks [1]:

$$f(x) = f(x') \text{ whenever } x = x', \qquad h(h(S)) = h(S)$$

Here $x$ and $x'$ are argument tuples, $S$ is a state snapshot, and $h$ is one Terraform reconciliation pass; a pure expression preserves $h(h(S)) = h(S)$ because it contributes the same value on every pass, whereas an impure call breaks the fixed point and forces $h(h(S)) \neq h(S)$ through repeated diffs.

Figure 2 contrasts the stable path of pure computations routed through locals with the diff-generating path of impure calls placed in resource arguments.

```mermaid
flowchart TD
  locals["locals: named pure computations"] --> resource["resource arguments"]
  pure["pure functions: cidrsubnet, uuidv5, upper"] --> locals
  impure["impure functions: timestamp, uuid"] -->|"avoid in arguments"| trap["perpetual diff on every plan"]
  trap --> fix["use random and time providers instead"]
```

*Figure 2: Pure functions consolidate into locals and stabilize plans, while impure calls in resource arguments break convergence and require stateful providers.*

Route pure computations through `locals` into resource arguments, and keep impure calls out of arguments entirely.

## 4. The built-in function catalog by family

Terraform ships roughly one hundred built-in functions in named families, and no professional memorizes every signature. Learn the family map below, recognize the famous members on sight, and reach for `terraform console` to experiment with an unfamiliar function before you embed it in code.

### 4.1 Numeric functions

Numeric functions perform arithmetic helpers that operators alone do not cover. They are pure, they are cheap, and they appear constantly in retention, sizing, and zone calculations on Azure.

*Table 2: Numeric functions and representative Azure calculations.*

| Function | Job | Example |
| --- | --- | --- |
| `abs(n)`, `ceil(n)`, `floor(n)` | absolute value and rounding up or down | `ceil(1.2)` returns `2` |
| `max(a, b, ...)`, `min(...)`, `pow(base, exp)`, `log(n, base)` | largest or smallest argument, exponentiation, logarithm | `max(var.retention_days, 7)` |
| `parseint(s, base)`, `signum(n)` | string-to-integer in a base and `-1`/`0`/`1` sign indicator | instance sizing and direction checks |

### 4.2 String functions

String functions shape names, messages, and identifiers, which on Azure means shaping globally unique names and tag values without manual error. Most are pure text transforms you can verify instantly in the console.

*Table 3: String functions for names, identifiers, and tag normalization.*

| Function | Job | Example |
| --- | --- | --- |
| `format(fmt, args...)`, `formatlist(fmt, args...)` | printf-style rendering, optionally per list element | `format("st%s%s01", "shop", "prod")` |
| `lower(s)`, `upper(s)`, `title(s)`, `trimspace(s)`, `trim(s, chars)`, `chomp(s)` | case transforms and whitespace trimming | normalize environment tokens |
| `replace(s, search, repl)`, `regex(pattern, s)`, `regexall(pattern, s)` | substring or regex replacement and capture groups | strip hyphens for storage names, extract segments from an Azure ID |
| `join(sep, list)`, `split(sep, s)`, `strrev(s)`, `substr(s, off, len)`, `indent(spaces, s)` | string and list conversion, reversal, slicing, indentation | build comma-separated policy values |
| `strcontains(s, sub)`, `startswith(s, prefix)`, `endswith(s, suffix)` | substring and affix tests | validate URIs and resource IDs |

### 4.3 Collection functions

Collection functions are the workhorses of Azure configuration, because tags, subnets, rules, and role assignments are all collections. Their main hazards are ordering assumptions and index assumptions, so treat set and map members as iteration sources rather than assuming list order.

*Table 4: Collection functions for tags, subnets, rules, and role assignments.*

| Function | Job | Example |
| --- | --- | --- |
| `length(c)`, `keys(m)`, `values(m)`, `lookup(m, k, default)` | size, map keys or values, safe map access with fallback | `length(var.zones)`, optional tag with a default |
| `contains(c, v)`, `element(list, index)`, `index(c, v)` | membership test, wrap-around access, position of a value | is this CIDR allowed, pair items by `count.index` |
| `concat(a, b, ...)`, `distinct(list)`, `compact(list)`, `flatten(list)` | concatenate, deduplicate, drop empties, flatten nesting | merge prefix lists, gather nested rules |
| `merge(m1, m2, ...)`, `chunklist(list, size)`, `slice(list, start, end)` | merge maps (later keys win), chunk and sublist operations | layer `common_tags` over defaults |
| `sort(list)`, `reverse(list)`, `range(start, end, step)`, `zipmap(keys, values)` | ordering, generated integers, map from two lists | `range(3)` returns `[0, 1, 2]`, pair subnet names with CIDRs |
| `setunion`, `setintersection`, `setproduct`, `setsubtract`, `matchkeys`, `transpose` | set algebra, pattern filtering, one-to-many map inversion | compare desired and existing rule sets |
| `sum(list)`, `alltrue(list)`, `anytrue(list)`, `one(c)` | numeric total, every-or-any boolean test, single-element unwrap | total vCPU, unwrap a singleton lookup |

### 4.4 Encoding functions

Encoding functions convert between Terraform values and text formats such as JSON, YAML, and CSV, which is how externally authored data enters your Azure configuration cleanly. Decode at the boundary into typed locals, then let the rest of your code work with native Terraform types.

*Table 5: Encoding functions for boundary decoding and payload rendering.*

| Function | Job | Example |
| --- | --- | --- |
| `jsonencode(v)`, `jsondecode(s)` | value to JSON string and back | network security rules as JSON |
| `yamlencode(v)`, `yamldecode(s)` | value to YAML string and back | `yamldecode(file("${path.module}/app.yaml"))` |
| `csvdecode(s)` | CSV text to a list of maps, first row as headers | subnet inventory from a network team file |
| `base64encode(s)`, `base64decode(s)`, `base64gzip(s)`, `urlencode(s)`, `textencodebase64(s, encoding)`, `textdecodebase64(s, encoding)` | base64, gzip, URL, and explicit-encoding text conversion | encode a script for `custom_data` |

The CSV case deserves a sentence of caution, because `csvdecode` turns the header row into map keys and every data row into a `map(string)` of strings. Validate numeric fields after decoding at your boundary, rather than discovering a stringly typed port number in the middle of a subnet rule.

### 4.5 Filesystem functions

Filesystem functions read local files and reason about local paths, and they execute on the machine running Terraform at plan time. That locality is both their power and their trap, because files must exist where Terraform runs, not where Azure runs.

*Table 6: Filesystem functions and their plan-time execution scope.*

| Function | Job | Example |
| --- | --- | --- |
| `file(path)`, `filebase64(path)` | read a whole file as a string or base64 text | `file("${path.module}/scripts/agent.sh")` |
| `fileexists(path)`, `fileset(path, pattern)` | boolean existence test and set of matching filenames | `fileset("${path.module}/policies", "*.json")` |
| `templatefile(path, vars)` | render a template file with variables | user-data and policy templates |
| `abspath(path)`, `dirname(path)`, `basename(path)`, `pathexpand(path)` | absolute paths, parent and final segments, `~` expansion | derive names from file paths |

### 4.6 IP network functions and worked Azure subnetting

The four CIDR functions are the subnet calculator of this course, and Classless Inter-Domain Routing (CIDR) notation such as `10.0.0.0/16` states a network address plus a prefix length saying how many address bits belong to the network. Borrowing bits from the host portion carves that network into smaller subnets whose prefix length grows by the number of borrowed bits.

Start from a typical Azure virtual network address space of `10.0.0.0/16`, which holds 65,536 addresses across all of its subnets. Borrowing 8 bits with `cidrsubnet("10.0.0.0/16", 8, 1)` yields `10.0.1.0/24`, one of 256 possible `/24` subnets, because `2^8` equals 256 and netnum `1` selects the second block in zero-based counting.

Subnet carving follows exact arithmetic. Given a parent prefix of length $p$, borrowing $b$ bits yields a child prefix length $p' = p + b$, exactly $N = 2^{b}$ child blocks, and the base address of block $n$ shifts by $n \cdot 2^{32 - p'}$ addresses:

$$p' = p + b, \qquad N = 2^{b}, \qquad a_n = a + n \cdot 2^{32 - p'}$$

Symbol $p$ is the parent prefix length (16 for `10.0.0.0/16`), $b$ is the `newbits` argument (8), $p'$ is the resulting child prefix length (24), $N$ is the number of available child blocks (256), $a$ is the parent network address as a 32-bit integer, and $n$ is the zero-based `netnum` argument; substituting $b = 8$ and $n = 1$ gives the second `/24` block starting at `10.0.1.0`.

```hcl
locals {
  vnet_cidr = "10.0.0.0/16"

  # Borrow 8 bits: 256 subnets of /24, netnums 0, 1, 2, ...
  app_subnet_cidr     = cidrsubnet(local.vnet_cidr, 8, 1) # 10.0.1.0/24
  backend_subnet_cidr = cidrsubnet(local.vnet_cidr, 8, 2) # 10.0.2.0/24

  app_subnet_mask = cidrnetmask(local.app_subnet_cidr)   # 255.255.255.0
  gateway_ip      = cidrhost(local.app_subnet_cidr, 10)  # 10.0.1.10
}
```

Table 7 states each CIDR function's job and its Azure reading. Keep the worked numbers beside the definitions, because exam questions and network reviews both ask you to compute these results by hand.

*Table 7: CIDR functions and worked Azure subnet examples.*

| Function | Job | Azure reading |
| --- | --- | --- |
| `cidrsubnet(prefix, newbits, netnum)` | carve one subnet by borrowing `newbits` and selecting block `netnum` | `cidrsubnet("10.0.0.0/16", 8, 2)` is `10.0.2.0/24` |
| `cidrsubnets(prefix, newbits...)` | carve several sequential subnets at once | `cidrsubnets("10.0.0.0/16", 4, 4, 8)` returns `10.0.0.0/20`, `10.0.16.0/20`, and `10.0.32.0/24` |
| `cidrhost(cidr, hostnum)` | address of host `hostnum` inside a CIDR, negative counts from the end | `cidrhost("10.0.1.0/24", 10)` is `10.0.1.10` |
| `cidrnetmask(cidr)` | dotted subnet mask for a prefix | `cidrnetmask("10.0.1.0/24")` is `255.255.255.0` |

Azure reserves five addresses in every subnet: the network address (`.0`), the default gateway (`.1`), two addresses (`.2` and `.3`) that map Azure DNS into the virtual network, and the broadcast address (the last address). A `/24` therefore leaves 251 usable addresses for your resources, and a `/20` leaves 4,091, so size subnets for growth rather than for today's instance count.

> [!warning] Production trap
> Hand-typed CIDRs that ignore the reserved five addresses produce subnets that Azure accepts but that exhaust earlier than your spreadsheet predicted. Compute subnet sizes with `cidrsubnet`, record the usable count as total addresses minus five, and keep a written allocation register so two teams never carve the same range twice.

Glenn adds the enterprise caveat that CIDR governance often belongs to a network team, with ranges passed into modules as explicit variables or read from a structured file. Use `cidrsubnet` inside a module when the topology is standardized and factory-like, and accept externally allocated ranges when a central IP address management process owns the address space.

> [!question]- Think first: What does `cidrsubnet("10.0.0.0/16", 8, 2)` return, and how many `/24` subnets does borrowing those 8 bits create?
> **Solution:** It returns `10.0.2.0/24`. Borrowing 8 bits creates `2^8`, or 256, `/24` subnets, and the zero-based netnum `2` selects the third block, which begins at `10.0.2.0`.

## 5. Type conversion and safety functions

Conversion functions normalize values whose caller-supplied shape is inconvenient, and safety functions let you probe a value without crashing the run. They are the controlled answer to imperfect inputs, used at boundaries rather than as a blanket for hiding your own bugs.

*Table 8: Type conversion and safety functions for boundary handling.*

| Function | Job | Example |
| --- | --- | --- |
| `tostring(v)`, `tonumber(v)`, `tobool(v)` | convert a primitive to the named type | `tonumber("45")` returns `45` |
| `tolist(v)`, `toset(v)`, `tomap(v)` | convert a collection to the named kind | `toset(var.subnet_names)` for `for_each` |
| `try(expr, fallback...)`, `can(expr)` | first non-erroring expression, and boolean error test | `try(azurerm_linux_virtual_machine.app[0].id, null)`, `can()` in validation |
| `coalesce(v1, v2, ...)`, `coalescelist(a, b, ...)` | first non-null, non-empty value or first non-empty list | `coalesce(var.override_cidr, local.default_cidr)` |
| `one(c)`, `sensitive(v)`, `nonsensitive(v)`, `type(v)` | single-element unwrap, sensitivity flag copies, dynamic type inspection | unwrap a filtered singleton safely |

> [!question]- Think first: When should you reach for `try(expr, fallback)` and when should you use `can(expr)`?
> **Solution:** Use `try` in resources and locals to supply a safe default for a legitimately optional computed value, and use `can` where a boolean answer is required, most often inside `validation` conditions that test a regex or conversion. Do not use `try` to swallow genuine failures you do not understand.

`toset` deserves special respect because it is the bridge from lists to `for_each`. Converting `var.subnet_names` with `toset` deduplicates entries and removes ordering, which is exactly right for named subnets and exactly wrong for an ordered zone preference list.

`try` and `can` are a matched pair with different homes. Use `try(expression, fallback)` in resources and locals to supply a safe default for an optional computed value, and use `can(expression)` where a boolean answer is required, most often inside `validation` conditions that test a regex or a conversion.

```hcl
locals {
  # Safe reads for optional or not-yet-created values.
  first_vm_id   = try(azurerm_linux_virtual_machine.app[0].id, null)
  resolved_cidr = coalesce(var.app_cidr_override, local.app_subnet_cidr)
  subnet_set    = toset(var.subnet_names)
}
```

> [!warning] Production trap
> Do not use `try` to silence errors you do not understand. A fallback that swallows a genuine Azure failure turns a loud plan error into a quiet wrong deployment, so reserve `try` for values that are legitimately optional and logically absent in some configurations.

## 6. Date and time functions

Date and time functions format and shift timestamps, and one member of the family is the most famous perpetual-diff generator in Terraform: `timestamp()` returns the current UTC time on every evaluation, so any resource argument fed by it changes on every plan even when nothing real changed. The examples below contrast that trap with a plan-stable stamp.

*Table 9: Date and time functions and their plan-stability behavior.*

| Function | Job | Behavior |
| --- | --- | --- |
| `timestamp()` | current time in RFC 3339 format | changes on every evaluation, perpetual diff |
| `plantimestamp()` | timestamp fixed for one plan operation | stable during a single plan, changes next plan |
| `formatdate(fmt, ts)`, `timeadd(ts, duration)`, `timecmp(a, b)` | render, shift, and compare timestamps | human-readable outputs, expiry dates |

**Bad:**

```hcl
locals {
  # Fresh timestamp on every evaluation causes a perpetual diff.
  deployed_at = timestamp()
}
```

**Good:**

```hcl
locals {
  # Stable within a plan, intended for tags and release stamps.
  deployment_stamp = formatdate("YYYY-MM-DD", plantimestamp())
}
```

When you need a value that changes exactly once and then persists, reach for the `time` provider resources such as `time_static` or `time_rotating` instead of either function. The provider records the timestamp in state, so the plan compares equal on every subsequent run until you deliberately rotate it.

## 7. Hash and crypto functions

Hash functions turn strings and files into fixed-length digests, and the UUID pair in this family teaches the pure-impure lesson in miniature. `uuid()` generates a fresh random version 4 UUID on every call, while `uuidv5()` derives a deterministic version 5 UUID from a namespace and a name, returning the identical value for identical inputs on every run.

*Table 10: Hash and crypto functions with determinism behavior.*

| Function | Job | Behavior |
| --- | --- | --- |
| `uuid()` | random version 4 UUID | new value every evaluation, perpetual diff risk |
| `uuidv5(namespace, name)` | deterministic version 5 UUID from a namespace and name | same inputs, same UUID, every run |
| `md5(s)`, `sha1(s)`, `sha256(s)`, `sha512(s)`, `base64sha256(s)`, `base64sha512(s)` | hexadecimal or base64 digest of a string | content fingerprints for files and payloads |
| `bcrypt(s)`, `filemd5(path)`, `filesha256(path)` | salted password hash and file content digests | detect script or policy file changes |

Use `uuidv5("dns", local.key_vault_name)` when you need a stable synthetic identifier derived from a name, and reserve `uuid()` for one-time values that a stateful provider should really own. Hashing file contents with `filesha256` is the standard trigger for re-rendering a script or replacing a virtual machine extension when its payload actually changes.

> [!tip] Expert corner
> In `terraform console`, evaluate `uuidv5("dns", "kv-shop-prod-euwe")` twice and watch the identical answer return. That thirty-second experiment teaches the pure function contract better than any definition, and it is the same reflex you should apply to `cidrsubnet` and `plantimestamp` before trusting them in production code.

## 8. Provider-defined functions

Since Terraform and OpenTofu 1.8, providers can ship their own functions alongside their resources and data sources, and you call them with a namespaced `provider::` prefix. The canonical example is the `local` provider's `direxists()` function, which answers whether a directory exists, the directory counterpart that the built-in `fileexists()` never had.

```hcl
locals {
  scripts_dir_exists = provider::local::direxists("${path.module}/scripts")
  config_present     = local.scripts_dir_exists && fileexists("${path.module}/config/app.yaml")
}
```

Provider-defined functions are pure transforms in the same sense as built-ins, returning a value from their arguments without touching Azure state. Older Terraform versions ignore provider functions until one is actually used, at which point they report that the function is unavailable, so pin your `required_version` floor honestly when a module depends on one. Determinism at this level also matters to automated tooling: Jana et al. report that policy-guided verifier feedback rewards configurations whose evaluation is predictable and checkable [3], which is precisely what pure, namespaced expressions provide.

> [!warning] Exam trap
> `provider::local::direxists()` is a function, not a data source and not a resource. It joins no dependency graph, creates no state entry, and can be evaluated in locals and conditionals exactly like `fileexists()`, which is precisely why Hafner presents it as the missing sibling of the built-in file functions.

## Key takeaways

- Operators cover arithmetic, comparison, and logical tests, and the ternary `condition ? a : b` requires both branches to unify to one result type.
- Keep expression logic in named `locals` values instead of inline inside `resource` blocks, so computations stay searchable, reusable, and console-inspectable.
- Use `${...}` interpolation for short strings, indented heredocs `<<-EOT` for multi-line text, `%{ if }` and `%{ for }` directives for templated content, and `templatefile()` with `path.module` for file-based templates.
- Anchor module files to `path.module`, treat `path.root` as the deliberate exception, and avoid `path.cwd` in reusable code because the working directory belongs to the operator.
- Know the function families by intent: numeric, string, collection, encoding such as `yamldecode` and `csvdecode`, filesystem such as `fileset` and `fileexists`, IP network, type conversion and safety, date and time, and hash and crypto.
- Compute Azure subnets with `cidrsubnet`, `cidrsubnets`, `cidrhost`, and `cidrnetmask`, and remember that Azure reserves five addresses in every subnet.
- Prefer pure functions such as `uuidv5` and `plantimestamp` in arguments, and meet genuinely impure needs with the `random` and `time` providers or the built-in `terraform_data` resource instead of `timestamp()` and `uuid()`.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Your conditional reads `var.split ? ["10.0.1.0/24"] : "10.0.1.0/24"` and the plan fails on types. What is the defect?

> [!success]- Show solution
> **Answer:** The branches do not unify to a single type.
>
> **Why:** One arm is a list and the other is a scalar string, so wrap the scalar arm in a list or convert both arms to the same collection type before the conditional can resolve.

### Question 2

`cidrsubnet("10.0.0.0/16", 8, 2)` is evaluated for your backend subnet. What CIDR does it return?

> [!success]- Show solution
> **Answer:** It returns `10.0.2.0/24`.
>
> **Why:** Borrowing 8 bits creates 256 `/24` subnets, and zero-based netnum `2` selects the third block, which begins at `10.0.2.0`.

### Question 3

Every plan proposes a tag update because `deployed_at` uses `timestamp()`. Which function or provider fixes the perpetual diff?

> [!success]- Show solution
> **Answer:** Use `plantimestamp()` for a plan-stable stamp, or a `time` provider resource for a persisted one.
>
> **Why:** `timestamp()` changes on every evaluation, while `plantimestamp()` is fixed within one plan and `time_static` records one value in state so subsequent plans compare equal.

### Question 4

CI fails with a missing template file while your laptop plan succeeds using `path.cwd`. What went wrong?

> [!success]- Show solution
> **Answer:** The template path depended on the operator's working directory.
>
> **Why:** CI runs Terraform from a different directory, so anchoring the path to `path.module` makes the module find its own files anywhere.

### Question 5

You need a stable synthetic identifier for a Key Vault that is identical across runs and machines. Which UUID function do you choose, and why?

> [!success]- Show solution
> **Answer:** Choose `uuidv5(namespace, name)` because it is deterministic.
>
> **Why:** The same namespace and name always derive the same version 5 UUID, unlike `uuid()`, which generates a fresh random value on every call and manufactures a perpetual diff.

### Question 6

A module checks for a scripts directory with a data source workaround. What provider-defined function replaces that pattern since Terraform 1.8?

> [!success]- Show solution
> **Answer:** Use `provider::local::direxists(path)`.
>
> **Why:** The `local` provider ships this namespaced function as the directory counterpart of `fileexists()`, callable in locals and conditionals without creating a state entry or joining the dependency graph.

### Question 7

What does `cidrsubnets("10.0.0.0/16", 4, 4, 8)` return, and how many addresses remain usable in each block after Azure's reservation?

> [!success]- Show solution
> **Answer:** It returns `10.0.0.0/20`, `10.0.16.0/20`, and `10.0.32.0/24`, leaving 4,091, 4,091, and 251 usable addresses respectively.
>
> **Why:** A `/20` holds 4,096 addresses and a `/24` holds 256, and Azure reserves five addresses in every subnet for the network address, gateway, DNS mapping, and broadcast.

### Question 8

Your local reads `resolved_cidr = coalesce(var.app_cidr_override, local.app_subnet_cidr)`. What does it return when the override is `null`, and when is `try` the better choice?

> [!success]- Show solution
> **Answer:** It returns the first non-null, non-empty value, so `local.app_subnet_cidr` when the override is `null`.
>
> **Why:** `coalesce` handles legitimately absent or empty values, while `try` is for expressions that would error, such as indexing an optional or not-yet-created resource; never use `try` to silence an error you do not understand.

## References

1. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). https://doi.org/10.1007/978-3-642-45065-5_19
2. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409
3. P. Jana et al. (2026). *TerraFormer: Automated Infrastructure-as-Code with LLMs Fine-Tuned via Policy-Guided Verifier Feedback.* IEEE/ACM ICSE / arXiv:2601.08734. https://doi.org/10.1145/3786583.3786898

**Next chapter:** You will now stamp those computed values across many objects at once in [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks|Iteration: for_each, count, for expressions, and dynamic blocks]], where `count`, `for_each`, `for` expressions, and `dynamic` blocks turn one carefully written resource into a governed fleet.
