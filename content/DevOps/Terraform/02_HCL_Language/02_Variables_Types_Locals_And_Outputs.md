---
tags: [terraform, hcl, variables, azure, iac, devops, learning]
created: 2026-12-16
updated: 2026-12-23
source:
  - Robert Glenn, Terraform at Scale, Ch. 2 (input variables, types, validation, and precedence pitfalls)
  - Robert Hafner, Terraform in Depth, Ch. 3 (types, optional object attributes, and validation)
  - Dhanasekaran and Gowda, HashiCorp Terraform Associate (003) Exam Guide, Ch. 3 and Ch. 6 (variable assignment and precedence)
  - HashiCorp Terraform documentation, Input variables: https://developer.hashicorp.com/terraform/language/values/variables
  - HashiCorp Terraform documentation, Type constraints: https://developer.hashicorp.com/terraform/language/expressions/types
  - HashiCorp Terraform documentation, Outputs: https://developer.hashicorp.com/terraform/language/values/outputs
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019: https://doi.org/10.1109/ICSE.2019.00033"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, ICSME 2019: https://doi.org/10.1109/ICSME.2019.00092"
  - "N. Saavedra and J. F. Ferreira (2022), GLITCH: Automated Polyglot Security Smell Detection in Infrastructure as Code, ASE 2022: https://doi.org/10.1145/3551349.3556945"
---

# 2.2 — Variables, types, locals, and outputs

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 2 — HCL Language|HCL Language]] · Prev: [[DevOps/Terraform/02_HCL_Language/01_HCL_Blocks_Resources_And_Data_Sources|HCL blocks, resources, and data sources]] · Next: [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions|Expressions, templates, and functions]]

> [!abstract] Abstract
> A Terraform module exposes a typed input contract, computes private intermediate values, and publishes a deliberate output surface to its callers. This chapter formalizes HCL's type constraints, validation predicates, six-tier precedence ladder, and the separation of `variable`, `locals`, and `output` scopes. Empirical studies of IaC security smells [1] and industrial adoption pain points [2] show that most configuration failures originate at imprecise input boundaries rather than inside resources. The chapter therefore argues that narrow types, explicit validation, and stable output names are the cheapest defense against both plan-time surprises and downstream misconfiguration.

**In one sentence:** Variables are a module's typed, validated input contract, locals are its private computed working set, and outputs are its deliberate public contract back to the caller.

If you remember only one thing: declaring a precise `type` plus a `validation` block turns silent Azure failures at apply time into clear, early, and cheap plan-time errors that name the exact module input to fix.

Blocks gave you the nouns of HCL in the previous note, but nouns alone cannot describe the same shop in development and in production. Variables parameterize those blocks, locals derive clean intermediate values from them, and outputs publish the results that other configurations and pipelines consume.

> [!info] New to variables, locals, and outputs?
> A module behaves like a machine with three interfaces: a `variable` is a typed input slot stating which values it accepts, a `local` is an internal mechanism transforming those inputs, and an `output` is the delivery interface through which results reach the caller.

Figure 1 summarizes the module contract pipeline from typed inputs through validation and locals to published outputs.

```mermaid
flowchart LR
  caller["Caller (tfvars, CI, parent module)"] --> var["variable: typed input contract"]
  var --> val["validation: predicates before plan"]
  val --> loc["locals: private derived values"]
  loc --> res["resource and data arguments"]
  res --> out["output: description, value, precondition"]
  out --> caller2["Root state or downstream module"]
```

*Figure 1: The module contract pipeline — typed inputs pass validation predicates, feed private `locals`, and surface through documented `output` blocks.*

## 1. The HCL type system

Every value in Terraform has a type, and a `variable` block's `type` argument is a **type constraint** that Terraform checks and converts against before your code runs. You get three primitive types for single values and a small family of collection and structural types for grouped values, and choosing the narrowest honest type is the core skill of this note.

The primitives are `string`, `number`, and `bool` for text, numeric, and true-or-false values respectively, and Terraform will implicitly convert between primitives when a supplied value arrives in a compatible form, such as `"true"` becoming `true` or `123` becoming `"123"`. Do not rely on that generosity in reusable modules, because implicit conversions hide caller mistakes until apply time.

Collections group values of one element type. A `list(T)` is an ordered sequence you index by position, a `set(T)` is an unordered, deduplicated collection you must iterate rather than index, and a `map(T)` is a set of named values that all share one element type, which is exactly the shape of Azure `tags`.

```hcl
variable "environment" {
  description = "Deployment environment used in names and tags."
  type        = string
  default     = "prod"
}

variable "zones" {
  description = "Availability zones for zonal resources."
  type        = list(string)
  default     = ["1", "2", "3"]
}

variable "common_tags" {
  description = "Tags applied to every taggable resource."
  type        = map(string)
  default     = {
    application = "shop"
    environment = "prod"
  }
}
```

Structural types describe fixed shapes instead of homogeneous collections. A `tuple([T1, T2, ...])` is a fixed-length sequence where each position has its own type, and an `object({...})` is a fixed schema of named attributes, each with its own type, where unknown extra keys supplied by the caller are dropped rather than rejected.

Object attributes can be marked optional in two flavors, and the distinction matters for module ergonomics. `optional(T)` makes the attribute nullable with a `null` value when the caller omits it, while `optional(T, default)` supplies a concrete fallback value so downstream code never has to test for `null` on that attribute.

```hcl
variable "virtual_machine" {
  description = "Virtual machine settings with optional extras."
  type        = object({
    name                 = string
    size                 = string
    admin_username       = string
    patch_mode           = optional(string, "AutomaticByPlatform")
    boot_diagnostics_uri = optional(string)
  })
  default     = {
    name           = "vm-shop-prod-euwe-0"
    size           = "Standard_D2s_v5"
    admin_username = "azureadmin"
  }
}
```

Two special values complete the system. `null` is not a type but the "unset" sentinel that optional attributes and nullable variables use to mean absent, and `any` is the unconstrained type that accepts anything and therefore validates almost nothing.

Type constraints can be stated set-theoretically: a constraint $\tau$ denotes an admissible value set $\lVert \tau \rVert$, and a supplied value $x$ is accepted exactly when $x \in \lVert \tau \rVert$ after the allowed primitive conversions.

$$\tau : \mathrm{Val} \to \mathrm{Type}, \qquad x \vdash \tau \iff x \in \lVert \tau \rVert$$

Here $\mathrm{Val}$ is the universe of HCL values, $\mathrm{Type}$ is the set of constraints (`string`, `list(T)`, `object({...})`, and so on), and $x \vdash \tau$ reads "$x$ satisfies constraint $\tau$"; choosing `any` makes $\lVert \tau \rVert = \mathrm{Val}$ and therefore removes the contract entirely.

Table 1 compresses the system into the distinctions you will actually choose between. Read the "shape" column first, because indexability and ordering drive most real-world type mistakes on Azure.

*Table 1: HCL type constraints, collection shape, and typical Azure usage.*

| Type | Shape | Index or iterate? | Typical Azure use |
| --- | --- | --- | --- |
| `string` | single text value | declare a variable holding one name | resource name suffix, SKU, location |
| `number` | single numeric value | declare a variable holding one count | instance count, retention days |
| `bool` | `true` or `false` | declare a toggle | `purge_protection_enabled`, feature flag |
| `list(T)` | ordered, homogeneous, allows duplicates | index `[0]` and iterate in order | `address_prefixes`, zone lists |
| `set(T)` | unordered, homogeneous, deduplicated | iterate only, never index | subnet names for `for_each`, NSG rule names |
| `map(T)` | named keys, homogeneous values | index by key `["key"]` or iterate | `tags`, key-value settings |
| `tuple([...])` | fixed length, heterogeneous per position | index by fixed position | a frontend and backend CIDR pair |
| `object({...})` | fixed named schema, heterogeneous | access by attribute `.name` | one VM or one App Service plan config |
| `any` | unconstrained | inspect with `type()` when forced to use it | placeholder only, never a finished contract |

> [!question]- Think first: You need one variable for Azure tags and another for subnet names that a `for_each` will iterate. Which narrowest type should you declare for each?
> **Solution:** Use `map(string)` for tags, because they are named values that all share one element type, and `set(string)` for subnet names, because a set is unordered and deduplicated and is iterated rather than indexed. Choosing `list(string)` for the subnet names would force a `toset` conversion at every `for_each` and invite position-based mistakes.

Glenn's warnings about types in *Terraform at Scale* deserve to be quoted as policy in any serious team. Overusing `any` defers every modeling decision to the worst possible moment, building one giant composite object forces callers to mirror a third-party module's internal validation in an unreadable mega-expression, and mixing essential fields with optional fields in that same object makes the essential data harder to see and easier to omit.

Bad:

```hcl
variable "everything" {
  description = "All shop settings, any shape accepted."
  type        = any
  default     = {
    rg     = "rg-shop-prod-euwe"
    vnet   = "10.0.0.0/16"
    vm     = "Standard_D2s_v5"
    extra1 = true
    extra2 = 42
  }
}
```

Good:

```hcl
variable "resource_group_name" {
  description = "Resource group that owns every shop resource."
  type        = string
  default     = "rg-shop-prod-euwe"
}

variable "vnet_address_space" {
  description = "Address space of the shop virtual network."
  type        = list(string)
  default     = ["10.0.0.0/16"]
}

variable "enable_purge_protection" {
  description = "Whether Key Vault purge protection stays enabled."
  type        = bool
  default     = true
}
```

The Good version looks more verbose, and that verbosity is the point. Each flat variable carries its own type, description, and validation opportunity, so a caller who passes the wrong shape gets a targeted error naming one input instead of a conversion failure deep inside a composite object.

Precise types also make automated analysis feasible. Saavedra and Ferreira demonstrate that a hierarchical intermediate representation exposing typed, provider-aware constructs enables technology-agnostic security smell detection across IaC languages [3]; permissive `any` inputs collapse exactly the type information on which such static checks depend.

> [!tip] Expert corner
> Prefer flat variables plus a few targeted `validation` blocks over one giant composite object, and reserve composite objects for genuinely cohesive units such as one VM's settings. Structure does solidify over time, so if you start with `any` as a placeholder, schedule the day you replace it with the real type before the module gains its first production caller.

## 2. Every `variable` block attribute

A `variable` block is more than a name and a type, because its optional arguments define documentation, fallback, secrecy, nullability, ephemerality, and validation as one contract. Every argument is optional, but a reusable module should set `description` and `type` on every variable and should set `default` only where "a different value is unlikely" is honestly true.

```hcl
variable "subscription_id" {
  description = "Azure subscription that receives every resource."
  type        = string
  sensitive   = true
  nullable    = false

  validation {
    condition     = can(regex("^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$", var.subscription_id))
    error_message = "The subscription_id must be a valid subscription GUID."
  }
}
```

`description` is user-facing documentation that registries and editors surface to callers, and it should state meaning and units, not merely repeat the variable name. `type` is the constraint covered in Section 1, `default` is the lowest-precedence value source in the ladder of Section 3, and `sensitive = true` masks the value in console output while still storing it in plain text in state and plan files.

`sensitive = true` is a display control, not encryption, and treating it as secrecy is a production incident waiting for a state leak. This matches the hard-coded secret smell documented by Rahman et al. in their SLIC study of IaC scripts [1]: a credential that reaches configuration or state in plain form remains exposed to anyone with repository or backend read access, regardless of how the console renders it. Mark credentials and tokens sensitive so logs stay readable, but protect the backend itself with tight access control and encryption, because anyone who can read state can read every sensitive value inside it.

`nullable = false` rejects an explicit `null` from the caller, which is the right choice for identifiers and names that must always have a real value. When `nullable` is left at its default of `true`, an omitted or null value flows into your `locals` and you must handle it with `coalesce`, conditionals, or optional object attributes.

`ephemeral = true`, available on variables since Terraform 1.10, marks a value that is used during the run but never written to state or plan files. Use it for short-lived secrets handed in by CI, and pair it with `sensitive = true` so the value is neither persisted nor printed, while remembering that backend access control remains your real secrecy boundary for everything else.

```hcl
variable "database_admin_password" {
  description = "Short-lived database administrator password from CI."
  type        = string
  sensitive   = true
  ephemeral   = true
}
```

Never use `default` as a pseudo-constant to smuggle a fixed value past callers. Any consumer can override a default through a variable file or a `-var` flag, so teams that try to freeze a value with a default plus review discipline are fighting an arms race they will eventually lose.

Reserve defaults for values that genuinely vary rarely, and for unity elements such as `[]` or `""` that feed `count` and `for_each` toggles. When a value must be identical for every consumer, compute it in a `locals` block inside the module instead, where no caller input can reach it.

### Validation blocks and cross-variable rules

A `validation` block pairs a `condition` expression with an `error_message`, and you may declare several validation blocks on one variable to express several independent rules. Validation runs before any Azure API call, which makes it the cheapest place in the whole workflow to reject a malformed name, an out-of-range retention period, or a SKU Azure does not offer in your region.

```hcl
variable "storage_account_name" {
  description = "Globally unique storage account name."
  type        = string
  nullable    = false

  validation {
    condition     = can(regex("^[a-z0-9]{3,24}$", var.storage_account_name))
    error_message = "The storage_account_name must be 3 to 24 lowercase letters or digits with no hyphens."
  }

  validation {
    condition     = var.storage_account_name != "sttfstateprodeuwe01"
    error_message = "The storage_account_name must not reuse the Terraform state storage account."
  }
}
```

Since Terraform 1.9, a `validation` condition may reference other variables and locals, provided the variable being validated appears somewhere in its own condition expression. That cross-variable ability lets you express rules such as "the backend subnet CIDR must fall inside the virtual network CIDR" directly on the input contract, instead of duplicating the same expression in a resource `precondition`.

```hcl
variable "app_subnet_cidr" {
  description = "App subnet CIDR inside the virtual network."
  type        = string
  nullable    = false

  validation {
    condition     = contains(var.allowed_subnet_cidrs, var.app_subnet_cidr)
    error_message = "The app_subnet_cidr must be one of the allowed subnet CIDRs for this virtual network."
  }
}

variable "allowed_subnet_cidrs" {
  description = "Subnet CIDRs carved from the virtual network address space."
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
}
```

K validation blocks attached to one input define a conjunction of predicates, so the input is accepted only when every rule holds at once:

$$\mathrm{Accepted}(x) \iff \bigwedge_{i=1}^{k} C_i(x)$$

Variable $x$ is the caller-supplied value, each $C_i$ is the boolean expression of `validation` block $i$, $k$ is the number of validation blocks on that variable, and $\bigwedge$ denotes logical conjunction; the first block whose predicate evaluates to `false` triggers its `error_message` before any provider RPC occurs.

> [!question]- Think first: Since Terraform 1.9, can a `validation` block on `app_subnet_cidr` reference another variable such as `allowed_subnet_cidrs`?
> **Solution:** Yes, provided the variable being validated appears somewhere in its own condition expression. That cross-variable ability lets you express rules such as "the subnet CIDR must be one of the allowed ranges" directly on the input contract instead of duplicating the check in a resource precondition.

The `error_message` must read as a complete sentence that starts with a capital letter and ends with a period or a question mark, and it should be written for the module consumer who must fix the value. Teams that write terse codes such as `"invalid"` force every caller into guesswork, while a full sentence such as the examples above tells the caller exactly what to change.

> [!warning] Exam trap
> `terraform validate` checks syntax and internal consistency but does not evaluate your `validation` conditions against real values. A configuration can validate cleanly and still fail at plan time on the first invalid variable value, so never present `validate` alone as proof that your input contract works.

## 3. The six-tier variable precedence ladder

When several sources supply a value for the same variable, Terraform applies them in a fixed ladder and only the winning value is used. "Later in the ladder wins" is the entire rule, and memorizing the exact six tiers is both an exam requirement and a daily debugging skill. Figure 2 arranges the six tiers in ascending order of priority.

```mermaid
flowchart TD
  a["1. default in the variable block"] --> b["2. TF_VAR_ environment variables"]
  b --> c["3. terraform.tfvars"]
  c --> d["4. terraform.tfvars.json"]
  d --> e["5. *.auto.tfvars files, lexical order"]
  e --> f["6. -var and -var-file flags, in given order"]
```

*Figure 2: The six-tier variable precedence ladder; each higher tier overrides every lower tier.*

Table 2 states each tier's source and its ordering rule.

*Table 2: Variable precedence tiers from lowest to highest priority.*

| Tier | Source | Order rule |
| --- | --- | --- |
| 1 | `default` in the `variable` block | used only when no higher source supplies a value |
| 2 | `TF_VAR_<name>` environment variables | one environment value per variable at most |
| 3 | `terraform.tfvars` | the conventional environment file |
| 4 | `terraform.tfvars.json` | overrides tier 3 when both files exist |
| 5 | `*.auto.tfvars` and `*.auto.tfvars.json` | lexical filename order, later file wins |
| 6 | `-var` and `-var-file` command-line options | order given on the command line, last one wins |

Precedence can be expressed as a selection over ranked sources. Let $S(x)$ be the set of sources that assign variable $x$, each with rank $\mathrm{rank}(s) \in \{1, \dots, 6\}$ from Table 2; then the resolved value is:

$$x^* = x_{s^*}, \qquad s^* = \arg\max_{s \in S(x)} \mathrm{rank}(s)$$

Here $x^*$ is the value Terraform actually uses, $s^*$ is the highest-ranked contributing source, and $\mathrm{rank}$ encodes the ladder position; when $S(x)$ is empty and no default exists, the plan stops with a missing required variable error.

> [!question]- Think first: A variable has `default = "dev"`, `TF_VAR_environment=prod`, a `terraform.tfvars` that sets `environment = "stage"`, and `-var environment=qa` on the command line. Which value wins, and where does `terraform.tfvars.json` rank?
> **Solution:** `-var environment=qa` wins because command-line options sit at tier 6, the top of the ladder. `terraform.tfvars.json` ranks at tier 4, above `terraform.tfvars` and `TF_VAR_*` but below every `*.auto.tfvars` file and every command-line option.

Consider a concrete auth-shadowing failure that wastes real hours. You export `TF_VAR_subscription_id` with the production subscription GUID and run `terraform plan`, yet Terraform authenticates against your old development subscription and then fails with permission errors on `kv-shop-prod-euwe`.

The cause is almost always a leftover `terraform.tfvars` file in the working directory still containing a development `subscription_id`, because tier 3 outranks tier 2 no matter how proudly you exported the environment variable. Your provider block honestly reports `var.subscription_id`, and the variable honestly resolved, but it resolved to a higher-tier source you had forgotten existed.

```bash
ls terraform.tfvars* *.auto.tfvars*
terraform plan -no-color | head -n 20
```

The durable fix is procedural, not magical. Pick one authoritative source per environment, delete or gitignore leftover variable files on shared machines, and let CI supply values through the `-var-file` tier where the choice is explicit in the pipeline definition.

> [!warning] Production trap
> Permission errors that survive correct-looking credentials are a precedence symptom until proven otherwise. Before you rotate service principals or widen role assignments, list every variable file in the directory and check the lexical order of your `*.auto.tfvars` files, because a file named `zz-local.auto.tfvars` wins over almost everything you intended.

## 4. Locals for clean decomposition

A `locals` block defines named, module-private values computed from variables, data sources, resources, and functions, and it is where your decomposition instinct belongs. Glenn and Hafner converge on the same advice: move logic out of `resource` blocks and into named locals, so that each expression gets a self-documenting alias and can be inspected, reused, and unit-reasoned about in the Terraform console.

Locals are the right home for derived names, normalized tags, merged settings, and any expression longer than a single reference. The resource block then reads like a declaration of intent, while the `locals.tf` file reads like the team's shared calculation notebook. This directly addresses the maintainability and testability burdens that practitioners report in industrial IaC adoption: isolated, named computations can be reviewed and tested in `terraform console` without provisioning cloud resources [2].

```hcl
locals {
  name_prefix = "shop-${var.environment}-${var.region_short}"
  common_tags = merge(var.common_tags, {
    environment = var.environment
    managed_by  = "terraform"
  })

  backend_subnet_name = "snet-backend-${var.environment}-${var.region_short}"
}
```

> [!tip] Expert corner
> Locals are your cheapest debugging surface. Open `terraform console` and evaluate `local.common_tags` or `local.name_prefix` directly, and you see the exact value a resource will receive without running a plan or touching state. When a plan surprises you, interrogate the local first and the resource second.

## 5. Outputs as module and state contracts

An `output` block publishes one named value from a module to its caller, and for a root module it also records that value in state for operators and pipelines. Outputs are therefore a contract surface: consumers bind to names you choose, so pick stable names, document them, and treat renaming an output as a breaking API change.

```hcl
output "resource_group_id" {
  description = "Azure resource ID of the shop resource group."
  value       = azurerm_resource_group.main.id
}

output "app_subnet_id" {
  description = "Azure resource ID of the app subnet."
  value       = data.azurerm_subnet.app.id
}
```

The `description` argument is rendered in registry documentation and in `terraform output` help, so write it for a consumer who has never seen your module. The `sensitive = true` argument masks the value in console output exactly as it does on variables, which means credentials should be exported through sensitive outputs and still treated as plain text inside state.

Sensitivity propagates outward through modules, and a child module output marked sensitive forces the consuming root output to be sensitive as well. If you forget that pairing, Terraform rejects the root output or leaks the secret in plain console text depending on version, so declare `sensitive = true` at every hop from the secret's birth to its final publication.

Outputs support a `precondition` block, which is a blocking assertion evaluated before the output value is trusted, and outputs do not support `postcondition` because the value already exists by the time an output is considered. Use an output precondition to assert invariants such as "the vault URI is an HTTPS URL" at the exact boundary where another team will consume it.

```hcl
output "key_vault_uri" {
  description = "URI of the shop Key Vault."
  value       = azurerm_key_vault.main.vault_uri

  precondition {
    condition     = startswith(azurerm_key_vault.main.vault_uri, "https://")
    error_message = "The Key Vault URI output must be an HTTPS URL."
  }
}
```

> [!question]- Think first: Can an `output` block declare a `postcondition` to verify its own value, or only a `precondition`?
> **Solution:** Only a `precondition`, because the output value already exists by the time the output is evaluated. Use the precondition to assert an invariant such as an HTTPS URI at the exact boundary where another team consumes the value.

An output can also carry `depends_on`, which creates an explicit ordering edge for values that carry no natural attribute dependency. The canonical case is a whole-module output consumed by a sibling module, where Terraform must not read the producing module's values before that module has finished applying.

> [!tip] Expert corner
> Standardize output names across modules, such as `<thing>_id`, `<thing>_name`, and `<thing>_uri`, and publish the cross-state values a downstream root genuinely needs rather than re-exporting your entire internals. A lean, stable output surface is what lets other teams consume your state through `terraform_remote_state` or data sources without coupling to your private resource layout.

Operators consume outputs through the CLI with three common forms. `terraform output` with no arguments lists every root output, `terraform output -raw <name>` prints a single string, number, or boolean value for shell scripts, and `terraform output -json` emits the full structured result, including sensitive values, for programmatic pipelines.

```bash
terraform output
terraform output -raw key_vault_uri
terraform output -json app_subnet_id
```

> [!warning] Exam trap
> `terraform output -raw` and `terraform output -json` both print sensitive values in plain text. They are scripting conveniences for trusted pipelines, not secrecy mechanisms, so never pipe them into shared logs or commit their output to a repository.

## Key takeaways

- Declare the narrowest honest `type` for every variable, because types are the module's input contract and `any` validates almost nothing.
- Use `list(T)` for ordered indexable collections, `set(T)` for unordered deduplicated iteration, `map(T)` for homogeneous named values such as tags, and `object({...})` with `optional(T)` or `optional(T, default)` for fixed schemas.
- Set `description` on every variable and output, reserve `default` for rarely changing values instead of pseudo-constants, and remember that `sensitive = true` masks display without encrypting state.
- Use `nullable = false` for values that must always exist, `ephemeral = true` since Terraform 1.10 for secrets that must never be persisted, and `validation` blocks with full-sentence messages for early plan-time rejection.
- Since Terraform 1.9, validation conditions may reference other variables and locals, provided the validated variable appears in its own condition.
- Precedence runs from lowest to highest as `default`, then `TF_VAR_*`, then `terraform.tfvars`, then `terraform.tfvars.json`, then `*.auto.tfvars` in lexical order, then `-var` and `-var-file` in command-line order.
- Locals decompose logic into named, inspectable values, while outputs with `description`, `sensitive`, `precondition`, and `depends_on` form the stable contract other modules and pipelines consume.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A caller passes an object with an extra `debug_mode` key into your `object({ name = string, size = string })` variable. What happens to that extra key?

> [!success]- Show solution
> **Answer:** Terraform drops the unknown key silently.
>
> **Why:** Object types have a fixed schema, and excess attributes supplied by the caller are discarded, which is why precise object modeling matters more than permissive `any` modeling. If the caller needed `debug_mode` to take effect, it must be declared in the type.

### Question 2

You mark a password variable `sensitive = true` and a teammate later reads the raw state file. Is the password protected?

> [!success]- Show solution
> **Answer:** No, it is stored in plain text in state.
>
> **Why:** Sensitivity only masks console output and does not encrypt state, so backend encryption and tight access control, not the flag, are your real protections.

### Question 3

`TF_VAR_subscription_id` points at production, yet the plan still targets development and fails on Key Vault permissions. What is the most likely cause?

> [!success]- Show solution
> **Answer:** A higher-tier source is shadowing the environment variable.
>
> **Why:** A leftover `terraform.tfvars` or `*.auto.tfvars` file outranks `TF_VAR_*` in the six-tier ladder, so list the variable files in the directory before you rotate credentials or touch role assignments.

### Question 4

Your virtual machine object needs `patch_mode` to default to `"AutomaticByPlatform"` when callers omit the attribute. Which type expression achieves that?

> [!success]- Show solution
> **Answer:** Use `optional(string, "AutomaticByPlatform")` for that attribute.
>
> **Why:** The two-argument form supplies a concrete fallback when the caller omits the attribute, while plain `optional(string)` leaves the attribute `null` and pushes null handling into your locals.

### Question 5

A child module output is sensitive and you re-export it from the root without `sensitive = true`. What breaks?

> [!success]- Show solution
> **Answer:** The root output must also be declared sensitive.
>
> **Why:** Sensitivity propagates across module boundaries, so omitting it at any hop either fails validation or prints the secret in plain console output depending on the Terraform version.

### Question 6

Which command prints exactly one string output for use in a shell script, and what is its caveat?

> [!success]- Show solution
> **Answer:** Use `terraform output -raw <name>`.
>
> **Why:** It is shell-friendly for string, number, and boolean outputs, but it prints sensitive values in plain text, so it belongs only in trusted pipelines and never in shared logs or committed output.

### Question 7

Your module validates `storage_account_name` so a hyphenated or uppercase name fails before any Azure call. Which `validation` block condition and message satisfy the rule?

> [!success]- Show solution
> **Answer:** Use `condition = can(regex("^[a-z0-9]{3,24}$", var.storage_account_name))` with a full-sentence `error_message` such as `"The storage_account_name must be 3 to 24 lowercase letters or digits with no hyphens."`
>
> **Why:** `can()` turns the regex evaluation into a boolean, and the validation runs at plan time before any Azure API call, so a malformed name fails cheaply and names the exact input to fix.

### Question 8

Why should a fixed value shared by every caller live in a `locals` block rather than a `variable` default?

> [!success]- Show solution
> **Answer:** Because any caller can override a variable default through a variable file or `-var`.
>
> **Why:** A default is the lowest-precedence tier in the six-tier ladder, not a constant, so a value that must be identical for every consumer belongs in `locals`, where no caller input can reach it.

## References

1. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). https://doi.org/10.1109/ICSE.2019.00033
2. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092
3. N. Saavedra and J. F. Ferreira (2022). *GLITCH: Automated Polyglot Security Smell Detection in Infrastructure as Code.* IEEE/ACM International Conference on Automated Software Engineering (ASE 2022). https://doi.org/10.1145/3551349.3556945

**Next chapter:** You will put those values to work inside blocks in [[DevOps/Terraform/02_HCL_Language/03_Expressions_Templates_And_Functions|Expressions, templates, and functions]], where operators, conditionals, string templates, and the full built-in function catalog turn typed inputs into concrete Azure configuration.
