---
tags: [terraform, hcl, azure, iac, devops, learning]
created: 2026-12-16
updated: 2026-12-18
source:
  - Robert Hafner, Terraform in Depth, Ch. 2 (HCL components and block anatomy)
  - Robert Glenn, Terraform at Scale, Ch. 4 (built-in fields and clean Terraform style)
  - Mark Tinderholt, Mastering Terraform, Ch. 2 and Ch. 10 (resources, data sources, and Azure networking)
  - HashiCorp Terraform documentation, Block syntax and expressions: https://developer.hashicorp.com/terraform/language/block-syntax
  - Microsoft Azure documentation, Resource naming rules: https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-naming-rules
---

# 2.1 — HCL blocks, resources, and data sources

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 2 — HCL Language|HCL Language]] · Prev: [[DevOps/Terraform/01_Foundations/03_Setup_Providers_And_Azure_Auth|Setup, providers, and Azure auth]] · Next: [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs|Variables, types, locals, and outputs]]

**In one sentence:** HCL organizes configuration as blocks, each with a type and zero, one, or two quoted labels, and Terraform derives the execution graph from references between blocks, not from the order you wrote them.

If you remember only one thing: a `resource` block asks Terraform to own an Azure object for its full lifecycle, while a `data` block only asks Terraform to look an existing object up and report its attributes back to you.

You finished Theme 1 knowing why Terraform separates configuration, state, and real infrastructure, and how providers authenticate to Azure. This note opens the language itself, because every later theme — iteration, modules, state surgery, and testing — is written in the same small set of blocks you will learn here.

> [!info] New to HCL?
> Think of a building plan. A `resource` block is an instruction to build a new room and keep maintaining it, while a `data` block is a tape measure held up against a room that already exists. The tape measure never builds anything, and it cannot move a wall.

## 1. Block anatomy: type, labels, and body

Every top-level statement in a native Terraform file is a **block**. A block has a **block type**, zero or more quoted **labels**, and a **body** wrapped in braces, and the combination tells Terraform exactly what kind of object the block describes.

```hcl
block_type "label1" "label2" {
  argument = value
}
```

The block type is a bare word with no quotes, such as `resource` or `variable`. The labels are quoted strings that give the block its address in the configuration, which is how you refer to that block later from other expressions.

The body holds two things that beginners often confuse. An **argument** is a single named assignment such as `name = "rg-app-prod-euwe"`. A **nested block** is a repeatable mini-block such as a `security_rule` inside a network security group, and Section 3 separates the two in detail.

Labels are not decorative, because the block type plus its labels form the unique address of the object. A resource addressed as `azurerm_subnet.app` has block type `resource`, first label `azurerm_subnet`, and second label `app`. No second resource in the same module may reuse that address.

> [!important] Labels are local identifiers, not Azure names
> Terraform reads labels as identifiers, not as Azure names. The second label `app` is merely your local nickname for the block inside this module, and it must be unique among blocks of the same type and first label, while the real Azure name you choose lives in the `name` argument inside the body.

## 2. All classic block types plus `ephemeral`

Terraform core defines a small fixed vocabulary of top-level block types, and each provider adds the resource and data source types that you slot into the `resource` and `data` blocks. The classic set contains twelve block types. Terraform 1.10 adds a thirteenth, `ephemeral`, for values that must never enter state.

The table below shows the block type, how many labels it takes, and what job it does in a configuration. If a block's label count does not match its type, Terraform rejects the block, so read the label column as a contract.

| Block type | Labels | Purpose |
| --- | --- | --- |
| `terraform` | none | Core and provider version constraints, backend selection, and feature experiments |
| `provider` | one: local provider name | Authenticates and scopes a provider, such as subscription and `features {}` for `azurerm` |
| `resource` | two: type and local name | Declares an Azure object Terraform creates, updates, and destroys |
| `data` | two: type and local name | Declares a read-only lookup of an existing object for use during planning |
| `variable` | one: variable name | Declares an input value that a caller can supply |
| `locals` | none | Defines named intermediate values computed from variables, resources, and data sources |
| `module` | one: module instance name | Calls a child module and passes its input variables |
| `import` | none | Declares that an existing Azure object should be adopted into state at a given address |
| `moved` | none | Declares that an object has moved to a new address without destroying the real object |
| `removed` | none | Declares that an object should be removed from state, with an explicit destroy-or-orphan choice |
| `check` | one: check name | Runs health assertions that warn but never block a run by themselves |
| `output` | one: output name | Exposes a value from the root module or from a child module to its caller |
| `ephemeral` | two: type and local name | Declares a short-lived value, such as a generated password, that is used during a run but never stored in state |

Label rules follow a simple pattern that you should internalize now. Singleton blocks such as `terraform` and `locals` take no labels, because only one logical instance makes sense per module. Single-label blocks such as `variable`, `output`, and `module` take a free-form name that you choose. The `provider` block takes the local provider name that you declared in `required_providers`.

Two-label blocks are the provider-backed ones. The first label is the provider's type name, such as `azurerm_subnet`, and it must match a data source or resource type exported by an installed provider, while the second label is your local name for that instance.

`import`, `moved`, and `removed` are the odd ones out, because they use arguments instead of labels to name their targets. An `import` block names its destination and Azure ID with `to` and `id`; a `moved` block uses `from` and `to`; and a `removed` block uses `from` plus a `lifecycle` subblock.

> [!warning] Exam trap
> The `ephemeral` block type is not the same as the `ephemeral = true` argument on a `variable` or `output` block. The block type declares a whole ephemeral resource value since Terraform 1.10, while the argument merely flags an existing variable or output so that Terraform does not persist its value.

```hcl
ephemeral "random_password" "database" {
  length  = 24
  special = false
}

locals {
  database_admin_password = ephemeral.random_password.database.result
}
```

> [!question]- Think first: Which block type would you use to declare a generated database password that must never be written to state?
> **Solution:** Use an `ephemeral` resource block such as `ephemeral "random_password" "database"`. The `ephemeral` block type declares a short-lived value that exists only during the run and is never persisted to state or plan files, which is different from the `ephemeral = true` argument that merely flags a `variable` or `output`.

## 3. Arguments, nested subblocks, and computed attributes

Inside any block body you will meet three kinds of names, and telling them apart explains most "unknown attribute" confusion in Azure configurations. You write an **argument** once as `name = value` to pass a value into the object. You write a **nested subblock** as a repeatable mini-block with its own arguments. A provider or Azure computes a **computed attribute** after creation, so you can read it but never set it.

Arguments are the primary interface of a resource. You must supply required arguments such as `name`, `location`, and `resource_group_name` on most `azurerm` resources so that Terraform knows their values at plan time. Optional arguments such as `tags` tune behavior, and the provider or Azure default controls any optional argument that you omit.

Nested subblocks group related settings into a structured child object, and the same subblock can usually appear zero, one, or many times. A network security group collects `security_rule` subblocks, a virtual machine collects an `os_disk` subblock and an optional `admin_ssh_key` subblock, and a subnet can carry `delegation` subblocks for services such as Azure Container Instances.

Computed attributes are the return channel. After `azurerm_resource_group.main` is created, Azure assigns its `id`, which is the full Azure resource ID, and you read it elsewhere as `azurerm_resource_group.main.id`, but you may never write `id = "..."` yourself inside the resource block.

```hcl
resource "azurerm_network_security_group" "app" {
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
```

> [!question]- Think first: In the network security group example above, why can you write `location = azurerm_resource_group.main.location` but never `id = "..."` inside the same resource?
> **Solution:** `location` is an argument you supply, and referencing `azurerm_resource_group.main.location` reads an argument from another block, whereas `id` on the network security group is a computed attribute that Azure assigns after creation. Computed attributes are read-only, so assigning them fails validation and you must read them by reference instead.

You cannot read a nested subblock back as if it were a plain argument in most cases, and you cannot assign to a computed attribute at all. When a plan shows `id = (known after apply)`, Terraform is telling you that the provider will learn that value from Azure during apply and then store it in state for later references.

> [!tip] Expert corner
> When a value you need is not a top-level argument, check whether the provider exposes it as a computed attribute or as a nested subblock before you reach for a workaround. Most Azure lookups you will ever need, from `principal_id` on a managed identity to `primary_blob_endpoint` on a storage account, are computed attributes you simply reference by their dotted address.

## 4. Why file and block order do not matter

Terraform loads every `.tf` file in a module directory and merges them into a single configuration, so block order on the page carries no execution meaning. Instead, Terraform builds a dependency graph from attribute references, and that graph, not your cursor position, decides what is planned and applied first.

If a subnet argument says `virtual_network_name = azurerm_virtual_network.main.name`, Terraform creates an edge from the subnet to the virtual network because the subnet cannot be planned until the virtual network name is known. If no such reference exists, the two blocks are independent and Terraform may process them in parallel.

```mermaid
flowchart LR
  files[".tf files in any order"] --> graph["Dependency graph from references"]
  graph --> vnet["Virtual network"]
  graph --> subnet["Subnet"]
  vnet -->|"name and address space"| subnet
  subnet --> nic["Network interface"]
```

**Bad:**

```hcl
resource "azurerm_subnet" "app" {
  name                 = "snet-app-prod-euwe"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [azurerm_virtual_network.main.address_space[0]]
}
```

**Good:**

```hcl
resource "azurerm_subnet" "app" {
  name                 = "snet-app-prod-euwe"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

The Bad example above fails both because `address_space` on `azurerm_virtual_network` is a set (which cannot be indexed with `[0]`) and because deriving a subnet prefix from a resource attribute instead of an explicit input makes the subnet brittle. The Good example declares an explicit, readable prefix and still depends on the virtual network through the name reference, which is the edge Terraform needs.

The conventional root-module file layout is a readability agreement, not a language requirement, and every experienced team uses roughly the same split. The table below shows the usual names and what each file conventionally holds, so that a new reader can find definitions without hunting.

| File | Conventional contents |
| --- | --- |
| `versions.tf` | The `terraform` block with `required_version`, `required_providers`, and the `backend` block |
| `providers.tf` | One `provider` block per provider configuration, including aliases |
| `variables.tf` | Every `variable` block for the module |
| `locals.tf` | Every `locals` block and other computed intermediate values |
| `main.tf` | Resources, data sources, and module calls that implement the infrastructure |
| `outputs.tf` | Every `output` block that exposes values to callers or operators |

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-euwe"
    storage_account_name = "sttfstateprodeuwe01"
    container_name       = "tfstate"
    key                  = "shop-prod.tfstate"
    use_azuread_auth     = true
  }
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"
  features {}
}
```

> [!question]- Think first: You move the `resource "azurerm_subnet" "app"` block into `outputs.tf` while leaving the virtual network in `main.tf`. Does that change the order in which Terraform plans the two objects?
> **Solution:** No. Terraform merges every `.tf` file in a module into one configuration and derives order from reference edges in the dependency graph, so the file split is a readability convention rather than an execution order. The subnet still depends on the virtual network only because its `virtual_network_name` references it.

Clean HCL style comes from team standards and tooling, not from the parser, and `terraform fmt` keeps it uniform. Run `terraform fmt` to canonicalize indentation and alignment. Run `terraform fmt -check -recursive` in continuous integration so that unformatted code fails the build.

Adopt these style rules from day one: snake_case for every local name, one argument per line, related arguments grouped with blank lines, and consistent placement of meta-arguments and `lifecycle` subblocks at the end of a block. `terraform fmt` aligns equals signs and fixes indentation, but it never reorders your arguments and never renames anything, so grouping remains your responsibility.

> [!tip] Expert corner
> Treat `terraform fmt -check -recursive` as a merge gate alongside `terraform validate`. Formatting disagreements waste review time, and a red `fmt -check` job is the cheapest possible signal that a change has not been through the team's standard toolchain yet.

## 5. Resources versus data sources on Azure

A `resource` block hands the full lifecycle of an Azure object to Terraform. Terraform creates the object if Terraform finds no matching object in state and refreshes its state attributes on each refresh. Terraform updates the object in place or replaces it when arguments change. Terraform destroys the object when you remove the block and run `terraform apply`, or when you replace the block with a `removed` block that uses the default destroy lifecycle.

A `data` block never creates, updates, or destroys anything. Terraform reads the object from Azure, normally during planning, and exposes the found object's attributes to the rest of your configuration as `data.<type>.<name>.<attribute>`.

That distinction sounds abstract until you wire real Azure objects. The client configuration data source needs no arguments at all. It returns the tenant ID, subscription ID, and client ID for your authenticated identity, which is why Key Vault examples always read `tenant_id` from it.

```hcl
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "main" {
  name                       = "kv-shop-prod-euwe"
  location                   = azurerm_resource_group.main.location
  resource_group_name        = azurerm_resource_group.main.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  soft_delete_retention_days = 7
  purge_protection_enabled   = true
  rbac_authorization_enabled = true
}
```

You read a subnet that already exists — perhaps because a platform team owns the virtual network — with a data source that takes the names you already know. If this same configuration creates the virtual network, Terraform defers the data read until after the virtual network exists, because the reference makes the dependency explicit.

```hcl
data "azurerm_subnet" "app" {
  name                 = "snet-app-prod-euwe"
  virtual_network_name = azurerm_virtual_network.main.name
  resource_group_name  = azurerm_resource_group.main.name
}

resource "azurerm_network_interface" "app" {
  name                = "nic-app-prod-euwe"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = data.azurerm_subnet.app.id
    private_ip_address_allocation = "Dynamic"
  }
}
```

Teams commonly read a shared Key Vault that a security team owns rather than create it, so application configurations can reference its URI and identity outputs without owning the vault lifecycle. In that pattern you supply the vault's resource group and name as inputs. The data source then contributes `vault_uri` and `id` to references in role assignments and secret lookups.

```hcl
data "azurerm_key_vault" "shared" {
  name                = "kv-shared-prod-euwe"
  resource_group_name = "rg-shared-prod-euwe"
}

data "azurerm_shared_image_version" "ubuntu" {
  name                = "1.4.0"
  gallery_name        = "acme_gallery_prod"
  resource_group_name = "rg-shared-images-prod-euwe"
}
```

The shared image version example shows the most consequential data-source behavior on Azure. Setting `name = "latest"` asks Terraform to resolve the newest published version at plan time. A new gallery publish can therefore make the next plan propose replacing every virtual machine that uses `data.azurerm_shared_image_version.ubuntu.id`. Pin `name = "1.4.0"` instead, and the lookup stays stable until you deliberately bump it.

No-match behavior differs sharply between singular and plural data sources, and misreading it causes confusing plan failures. A singular data source such as `azurerm_subnet`, `azurerm_key_vault`, or `azurerm_shared_image_version` fails the plan with a not-found error when nothing matches, because Terraform cannot produce the attributes you referenced.

Plural data sources behave differently, because they return collections. A data source such as `azurerm_subnets` that lists all subnets of a virtual network returns an empty list when nothing matches. `for` expressions and length checks can then handle the empty case gracefully.

> [!warning] Production trap
> Do not place `data "azurerm_shared_image_version"` with `name = "latest"` in a production configuration unless you truly want every new image publish to queue a fleet replacement. Pin an explicit version, or gate the upgrade behind a reviewed variable change, so that image promotion stays a deliberate release decision.

Data sources also participate in the graph through their arguments. If a data source's arguments reference a managed resource, Terraform defers the read until after that resource exists. Terraform shows those attributes as unknown during the first plan, and that behavior is correct rather than an error.

> [!question]- Think first: A `data "azurerm_subnet" "app"` block references `azurerm_virtual_network.main.name`, and the virtual network does not exist yet. Does the first plan fail while Terraform tries to look up the subnet?
> **Solution:** No. Because the data source's arguments reference a managed resource, Terraform defers the read until after that resource is created, so the lookup's attributes show as unknown in the first plan. That deferral is expected behavior, not an error.

## 6. Azure resource IDs and the mandatory `name`

Every Azure object you manage has a fully qualified **resource ID**, and Terraform stores that ID in state as the `id` attribute of the corresponding resource. The ID is a structured path that encodes the subscription, resource group, provider namespace, resource type, and resource name, so it can be deconstructed at sight and fed directly to `import` blocks later.

```text
/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/{resourceProviderNamespace}/{resourceType}/{resourceName}
```

A concrete storage account ID therefore reads as follows, and every segment position is fixed by the Azure Resource Manager contract. The `Microsoft.Network/virtualNetworks/{vnet}/subnets/{subnet}` form shows the nested-child variant, where a subnet ID extends its parent virtual network ID with an additional type and name pair.

```text
/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-shop-prod-euwe/providers/Microsoft.Storage/storageAccounts/stshopprodeuwe01
/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-shop-prod-euwe/providers/Microsoft.Network/virtualNetworks/vnet-shop-prod-euwe/subnets/snet-app-prod-euwe
```

> [!warning] Exam trap
> An Azure resource ID is not a name, and a Terraform address such as `azurerm_subnet.app` is neither of them. The address `azurerm_subnet.app` selects a block in configuration, the `name` argument `snet-app-prod-euwe` selects an Azure object inside its resource group, and the full resource ID selects that object uniquely across a subscription, and exam options routinely swap all three.

Unlike some clouds where a name is optional decoration, nearly every `azurerm` resource requires an explicit `name` argument, and several services additionally require globally unique names. Storage accounts accept only 3 to 24 lowercase letters and digits with no dashes, Key Vaults accept 3 to 24 letters, digits, and hyphens and must start with a letter, and container registries and function apps follow their own globally unique rules.

That requirement makes your naming convention load-bearing production design, not cosmetics. A widely used pattern prefixes every resource with a short type abbreviation and appends workload and environment tokens, such as `rg-shop-prod-euwe`, `vnet-shop-prod-euwe`, `snet-app-prod-euwe`, `kv-shop-prod-euwe`, and `st` plus a compact unique suffix for storage.

Tags travel with the name as your cost and compliance metadata. The `azurerm` provider has no provider-level default-tags mechanism, so you must set `tags` on each taggable resource, typically from one shared `local.common_tags` map that carries `application`, `environment`, `owner`, and `cost_center` keys consistently across the estate.

```hcl
locals {
  common_tags = {
    application = "shop"
    environment = "prod"
    owner       = "platform-team"
    cost_center = "cc-0042"
  }
}

resource "azurerm_virtual_network" "main" {
  name                = "vnet-shop-prod-euwe"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  address_space       = ["10.0.0.0/16"]

  tags = local.common_tags
}
```

> [!tip] Expert corner
> Compute names and tags once in `locals` rather than typing them into every resource. When the environment token or the region suffix changes, one edit propagates everywhere, and a mistyped storage account name stops being a surprise apply failure that only surfaces after a forty-minute plan.

## Key takeaways

- A block is `block_type "label1" "label2" { ... }`, and type plus labels form the block's unique address inside a module.
- Terraform defines twelve classic block types, and Terraform 1.10 adds the `ephemeral` block for values that must never be stored in state.
- Arguments are set by you, nested subblocks group repeated child settings, and computed attributes are read-only values supplied by Azure through the provider.
- File and block order carry no execution meaning, because Terraform derives execution order from references in the dependency graph.
- The standard file split is `versions.tf`, `providers.tf`, `variables.tf`, `locals.tf`, `main.tf`, and `outputs.tf`, kept clean with `terraform fmt`.
- A `resource` block owns an Azure object's lifecycle, while a `data` block only reads an existing object and fails the plan when a singular lookup finds nothing.
- Every Azure ID follows `/subscriptions/{id}/resourceGroups/{rg}/providers/{namespace}/{type}/{name}`, and almost every `azurerm` resource demands an explicit, convention-shaped `name` plus `tags`.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A module declares `data "azurerm_subnet" "app"` but no subnet with that name exists in the referenced virtual network. What does the plan do, and how does a plural data source such as `azurerm_subnets` differ?

> [!success]- Show solution
> **Answer:** The plan fails with a not-found error.
>
> **Why:** A singular data source cannot return null attributes for the references that consume them, so Terraform stops instead of guessing. A plural data source returns an empty collection, which a `for` expression or a length check can handle gracefully.

### Question 2

You move the `azurerm_subnet.app` block above the `azurerm_virtual_network.main` block in `main.tf`. Will the next apply now try to create the subnet first?

> [!success]- Show solution
> **Answer:** No, the apply order is unchanged.
>
> **Why:** The subnet's `virtual_network_name` argument references the virtual network, and that reference edge in the dependency graph, not file position, forces the virtual network to be created first.

### Question 3

Which of these can you set inside a resource block: `id`, `name`, or a `security_rule` subblock?

> [!success]- Show solution
> **Answer:** Only `name` as an argument and `security_rule` as a nested subblock.
>
> **Why:** The `id` attribute is computed by Azure and stored in state, so you read it by reference and never assign it yourself. Arguments and nested subblocks are the values you supply.

### Question 4

Your `data "azurerm_shared_image_version"` uses `name = "latest"` and a new gallery version was published last night. Why does the morning plan propose replacing production virtual machines?

> [!success]- Show solution
> **Answer:** Because the data source resolves at plan time and now returns a different image ID.
>
> **Why:** That changed ID flows into `source_image_id`, and a changed image forces VM replacement unless you pin an explicit version such as `1.4.0` or gate upgrades behind a reviewed variable.

### Question 5

An exam option says `azurerm_subnet.app` is the Azure resource ID of your subnet. What is wrong with that statement?

> [!success]- Show solution
> **Answer:** It confuses a Terraform address with an Azure resource ID.
>
> **Why:** `azurerm_subnet.app` addresses a block in configuration, whereas the Azure resource ID is the full `/subscriptions/.../providers/Microsoft.Network/virtualNetworks/.../subnets/...` path that Azure assigns and Terraform stores in state.

### Question 6

A storage account name `st-shop-prod-euwe` fails at apply time even though the configuration validated. What Azure rule did it break?

> [!success]- Show solution
> **Answer:** Storage account names must be globally unique and may contain only lowercase letters and digits, with no hyphens.
>
> **Why:** The name is syntactically valid HCL, so validation passes, but Azure rejects the hyphenated name during the API call. Deriving the name from a compact convention such as `stshopprodeuwe01` avoids the rejected characters entirely.

### Question 7

Your CI pipeline passes a short-lived database password into a module, and the module also generates a bootstrap password that must exist only during a run. Which two Terraform 1.10 features keep each value out of state?

> [!success]- Show solution
> **Answer:** Declare the CI input with `ephemeral = true` (and `sensitive = true`), and declare the generated value with an `ephemeral` resource block such as `ephemeral "random_password" "bootstrap"`.
>
> **Why:** Both mark values as short-lived so Terraform uses them during the run without writing them to state or plan files. The variable argument flags an existing input, while the block type declares a whole generated ephemeral value.

### Question 8

Which of these four blocks is rejected for having the wrong number of labels: `terraform "core" { ... }`, `provider "azurerm" { ... }`, `variable "name" { ... }`, or `resource "azurerm_subnet" { ... }`?

> [!success]- Show solution
> **Answer:** `terraform "core" { ... }` and `resource "azurerm_subnet" { ... }` are rejected.
>
> **Why:** A `terraform` block takes no labels, and a `resource` block requires two labels: the provider type name and your local name. `provider` takes one local provider name and `variable` takes one variable name, so those two are valid.

**Next chapter:** You will learn how values enter those blocks in the first place in [[DevOps/Terraform/02_HCL_Language/02_Variables_Types_Locals_And_Outputs|Variables, types, locals, and outputs]], where typed inputs, defaults, validation, and the exact precedence ladder turn raw configuration into a governed module contract.
