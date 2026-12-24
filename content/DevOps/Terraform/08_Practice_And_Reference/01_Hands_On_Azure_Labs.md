---
tags: [terraform, opentofu, azure, labs, hands-on, practice, devops, learning, theme-8]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 2–10 (including Table 8-2 Production-Grade Infrastructure Checklist)"
  - "Mark Tinderholt, Mastering Terraform, Ch. 10–12 and Ch. 16–17 (Azure VMs, AKS, Functions, import, Day-2)"
  - "Robert Hafner, Terraform in Depth, Ch. 5–6 and Ch. 9–10 (DAG, state surgery, native tests)"
  - "Robert Glenn, Terraform at Scale, Ch. 6–8 and Ch. 10 (state layering, OPA/SCA)"
  - "A. B. Kahn (1962), Topological Sorting of Large Networks, Communications of the ACM 5(11), 558–562"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, Middleware 2013"
  - "C. Gray and D. Cheriton (1989), Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency, SOSP 1989"
  - "F. Beetz and S. Harrer (2021), GitOps: The Evolution of DevOps?, IEEE Software"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), Zero Trust Architecture, NIST SP 800-207"
  - "https://learn.microsoft.com/en-us/azure/developer/terraform/"
  - "https://registry.terraform.io/providers/hashicorp/azurerm/latest"
---

# 01 — Hands-on Azure labs

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 9 — Practice, Runbook, and Reference|Theme 9 — Practice, Runbook, and Reference]] · Prev: [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/02_GCP_Terraform_Architecture_IAM_VPC_GCE_GKE_Cloud_Run_And_GCS_State|02 — GCP Terraform architecture: IAM, WIF, VPC, GCE, GKE, Cloud Run, and GCS state]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs|05 — Advanced hands-on labs (Labs 8–13)]]

> [!abstract] Abstract
> Eight progressive sandbox labs operationalize declarative infrastructure as code on Microsoft Azure using `azurerm ~> 4.0`, advancing from one resource group through remote state migration, reusable modules, private networking, container and serverless workloads, policy gates, and a three-layer production landing zone. The sequence exercises the convergence property formalized by Hummer et al., where reapplying an unchanged declarative configuration leaves the target system invariant [2], over a dependency graph that guarantees deterministic create and reverse-order destroy [1]. Remote state uses time-bounded Azure Blob leases for mutual exclusion [3], while private endpoints and Entra ID role assignments enact identity-centric Zero Trust controls [6] and pull-request policy gates apply GitOps reconciliation principles [4]. Every lab defines cost, validation, cleanup, and stretch criteria so full-lifecycle practice never leaves hourly-billed resources unattended.

**In one sentence:** Eight progressive sandbox labs take you from your first `azurerm ~> 4.0` apply through variables, `for_each`, Entra-backed remote state, reusable multi-subscription modules, private networking, Packer VMs, AKS and Functions, native testing and OPA policy, and a full three-layer production capstone verified against Brikman's 13-row checklist.

If you remember only one thing: run every lab inside a dedicated sandbox subscription with a low cost budget, inspect `terraform plan` before every apply, and run `terraform destroy` (plus `az group delete`) before closing your terminal so hourly Azure compute resources never idle overnight.

> [!warning] Sandbox safety and hourly billing
> Never run these labs against a production subscription. Resource groups, Key Vaults, and Storage Accounts cost pennies or zero, whereas **Standard Load Balancers, NAT Gateways, VM Scale Sets, AKS node pools, and Private Endpoints bill hourly** even when idle. Always destroy Labs 4, 5, and 7 as soon as you complete their verification steps.

### Lab progression and teardown architecture

The eight labs form a cumulative dependency chain in which each lab supplies a tested building block for the next, while cost-bearing labs branch into an explicit reverse-order teardown path (see Figure 1). The order mirrors the lifecycle of a production root module: local convergence first, then remote state, modular interfaces, network isolation, compute workloads, automated verification, and layered composition.

```mermaid
flowchart LR
    L0["Lab 0 — Sandbox setup and first apply (€0)"]
    L1["Lab 1 — HCL variables and for_each (< €0.01)"]
    L2["Lab 2 — Entra remote backend, import, and moved (< €0.01)"]
    L3["Lab 3 — Reusable modules and provider aliases (€0)"]
    L4["Lab 4 — Private Endpoints, Packer, and VMs (~€0.05–0.15/h)"]
    L5["Lab 5 — AKS Workload Identity and Functions (~€0.15–0.30/h)"]
    L6["Lab 6 — Key Vault RBAC, terraform test, OPA, and OIDC (€0)"]
    L7["Lab 7 — Three-layer production capstone (~€0.15–0.30/h)"]
    T["Reverse-order teardown (destroy -auto-approve and az group delete)"]
    L0 --> L1
    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L5 --> L6
    L6 --> L7
    L4 -.->|"Destroy immediately after validation"| T
    L5 -.->|"Destroy both roots after validation"| T
    L7 -.->|"Destroy Layer 50, then 40, then 10"| T
```

*Figure 1: Cumulative lab dependency chain and mandatory reverse-order teardown path for hourly-billed Azure resources.*

## Common setup and lab conventions

Export your sandbox subscription identifier once per terminal session so you never hardcode subscription GUIDs into HCL files. Every example below targets `azurerm ~> 4.0`, Terraform `1.10+` (or OpenTofu `1.8+`), and vendor-neutral names in `West Europe`; provider schemas follow the `azurerm` provider documentation [7] and Microsoft Learn Terraform on Azure guidance [8]. The standard loop enforces a reviewable plan artifact before any Azure API mutation, embodying the idempotent convergence invariant $f(f(S)) = f(S)$ established for IaC testing by Hummer et al. [2], where $S$ denotes the declared target state; because Terraform orders operations by topological sort of the reference graph [1], destroy simply reverses that order. Hard-coded credentials, public storage exposure, and missing transport encryption are avoided throughout because they rank among the recurring IaC security smells cataloged by Rahman et al. [5].

```bash
az login
az account set --subscription "<your-sandbox-subscription-id>"
export ARM_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"
export TF_VAR_subscription_id="$ARM_SUBSCRIPTION_ID"
```

Run the standard verification loop inside each lab folder before you approve changes:

```bash
terraform fmt -check -recursive
terraform init
terraform validate
terraform plan -out=lab.tfplan
terraform apply lab.tfplan
```

---

## Lab 0 — Sandbox setup and first apply

**Goal:** Prepare your Azure sandbox subscription, budget alert, pinned CLI toolchain, and execute a clean `init` → `validate` → `plan` → `apply` → `destroy` cycle on one resource group.

**Estimated cost:** €0 (resource groups carry no charge).

### Steps

1. **Create a budget alert in Azure Portal:** Open **Cost Management + Billing** → **Budgets** → **Add**, set a monthly threshold of €20, and configure email alerts at 50%, 80%, and 100%.
2. **Pin Terraform or OpenTofu with `tenv`:** Verify your Azure CLI and pinned engine version in the terminal, and enable the HashiCorp Terraform extension in VS Code with format-on-save turned on.

```bash
az account show --output table
tenv tf install 1.11.4
tenv tf use 1.11.4
terraform version
```

3. **Create `labs/lab0/main.tf`:** Pin `azurerm ~> 4.0`, declare the required `features {}` block, and provision one tagged resource group.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

resource "azurerm_resource_group" "lab" {
  name     = "rg-tflab0-dev-euwe"
  location = "West Europe"

  tags = {
    environment = "sandbox"
    managed_by  = "terraform"
  }
}

output "resource_group_id" {
  value       = azurerm_resource_group.lab.id
  description = "ARM ID of the Lab 0 resource group."
}
```

4. **Apply and inspect:** Run `terraform init`, `terraform validate`, `terraform plan -out=lab0.tfplan`, and `terraform apply lab0.tfplan`.

**Validation:** Confirm `az group show --name rg-tflab0-dev-euwe --query properties.provisioningState -o tsv` returns `Succeeded` and `terraform output resource_group_id` prints the ARM resource path.

**Cleanup:** Run `terraform destroy -auto-approve` and confirm `rg-tflab0-dev-euwe` no longer exists.

**Stretch task:** Switch the engine to OpenTofu (`tenv tofu install 1.9.0 && tenv tofu use 1.9.0`) in the same folder and confirm `tofu init && tofu plan` converges identically.

---

## Lab 1 — HCL, variables, `random_string`, and iteration

**Goal:** Build a variable-driven VNet, `cidrsubnet`-computed subnets, keyed `for_each` NSG rules, and a globally unique Storage Account + container using `azurerm ~> 4.0` idioms (`numeric = true` and `storage_account_id`).

**Estimated cost:** < €0.01 (LRS storage with zero blobs).

### Steps

1. **Create `labs/lab1/variables.tf`:** Add explicit types and a `validation {}` block for allowed environments.

```hcl
variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

variable "environment" {
  type        = string
  default     = "dev"
  description = "Short environment identifier."

  validation {
    condition     = contains(["dev", "test"], var.environment)
    error_message = "Environment must be dev or test for sandbox labs."
  }
}

variable "vnet_cidr" {
  type        = string
  default     = "10.20.0.0/16"
  description = "Root CIDR block for the lab VNet."
}

variable "subnets" {
  type = map(object({
    netnum = number
  }))
  default = {
    app = {
      netnum = 1
    }
    data = {
      netnum = 2
    }
  }
  description = "Subnets keyed by tier name."
}
```

2. **Create `labs/lab1/main.tf`:** Use `random_string` with `numeric = true` for a unique Storage Account name, wire `azurerm_storage_container` with `storage_account_id`, and iterate subnets and NSG rules via `for_each`.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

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

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

locals {
  location = "West Europe"

  nsg_rules = {
    allow_https = {
      priority               = 100
      destination_port_range = "443"
    }
    allow_app = {
      priority               = 110
      destination_port_range = "8443"
    }
  }
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "lab" {
  name     = "rg-tflab1-${var.environment}-euwe"
  location = local.location
}

resource "azurerm_storage_account" "lab" {
  name                     = "sttflab1${var.environment}${random_string.suffix.result}"
  resource_group_name      = azurerm_resource_group.lab.name
  location                 = azurerm_resource_group.lab.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  min_tls_version          = "TLS1_2"
}

resource "azurerm_storage_container" "state" {
  name                  = "tfstate"
  storage_account_id    = azurerm_storage_account.lab.id
  container_access_type = "private"
}

resource "azurerm_virtual_network" "lab" {
  name                = "vnet-tflab1-${var.environment}-euwe"
  resource_group_name = azurerm_resource_group.lab.name
  location            = azurerm_resource_group.lab.location
  address_space       = [var.vnet_cidr]
}

resource "azurerm_subnet" "tier" {
  for_each = var.subnets

  name                 = "snet-${each.key}"
  resource_group_name  = azurerm_resource_group.lab.name
  virtual_network_name = azurerm_virtual_network.lab.name
  address_prefixes     = [cidrsubnet(var.vnet_cidr, 8, each.value.netnum)]
}

resource "azurerm_network_security_group" "app" {
  name                = "nsg-tflab1-app-euwe"
  resource_group_name = azurerm_resource_group.lab.name
  location            = azurerm_resource_group.lab.location
}

resource "azurerm_network_security_rule" "inbound" {
  for_each = local.nsg_rules

  name                        = each.key
  priority                    = each.value.priority
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  source_port_range           = "*"
  destination_port_range      = each.value.destination_port_range
  source_address_prefix       = "VirtualNetwork"
  destination_address_prefix  = "*"
  resource_group_name         = azurerm_resource_group.lab.name
  network_security_group_name = azurerm_network_security_group.app.name
}

resource "azurerm_subnet_network_security_group_association" "app" {
  subnet_id                 = azurerm_subnet.tier["app"].id
  network_security_group_id = azurerm_network_security_group.app.id
}
```

**Validation:** Run `terraform apply`, then inspect `terraform state list` to verify keyed addresses such as `azurerm_subnet.tier["app"]` and `azurerm_network_security_rule.inbound["allow_https"]`. Keyed `for_each` addresses keep state identity stable as collection membership changes, preventing the index-shift replacements inherent to positional `count`.

**Cleanup:** Keep the storage account if you are continuing immediately into Lab 2; otherwise run `terraform destroy -auto-approve`.

**Stretch task:** Add a third subnet key (`mgmt`) in `var.subnets`, verify `terraform plan` adds only the new subnet without touching `app` or `data`, then remove `data` and confirm `app` stays untouched.

---

## Lab 2 — Entra `azurerm` remote backend, `import`, and `moved`

**Goal:** Migrate state to `backend "azurerm"` with Entra ID authentication (`use_azuread_auth = true`), verify Blob lease locking, adopt an external resource with `import {}`, and rename a resource address with `moved {}` at zero downtime. Azure Blob locking implements a time-bounded lease — the fault-tolerant mutual-exclusion mechanism described by Gray and Cheriton [3] — so two concurrent applies cannot corrupt the shared state object.

**Estimated cost:** < €0.01 (Blob versioning + state file storage).

### Steps

1. **Grant your user Blob data-plane access:** Look up your signed-in object ID and assign `Storage Blob Data Contributor` on the Lab 1 storage account (replace `<sa-name>` with your generated name).

```bash
USER_OID="$(az ad signed-in-user show --query id -o tsv)"
SA_ID="$(az storage account show -g rg-tflab1-dev-euwe -n <sa-name> --query id -o tsv)"
az role assignment create \
  --assignee-object-id "$USER_OID" \
  --assignee-principal-type User \
  --role "Storage Blob Data Contributor" \
  --scope "$SA_ID"
```

2. **Create `labs/lab2/backend.tf` and `labs/lab2/lab2.tfbackend`:** Keep the root `backend "azurerm" {}` block partial so environment coordinates stay out of code, and enable `use_azuread_auth = true` (use `use_oidc = true` when running from GitHub Actions OIDC).

```hcl
# backend.tf
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}
```

```hcl
# lab2.tfbackend
resource_group_name  = "rg-tflab1-dev-euwe"
storage_account_name = "<sa-name>"
container_name       = "tfstate"
key                  = "lab2-workload.tfstate"
use_azuread_auth     = true
```

3. **Initialize the remote backend and create a baseline resource:**

```bash
terraform init -backend-config=lab2.tfbackend
```

4. **Practice declarative `import {}`:** Create a resource group outside Terraform, add an `import {}` block, generate config, clean it up, and apply until `No changes`.

```bash
az group create --name rg-tflab2-legacy-euwe --location westeurope
```

```hcl
# main.tf
import {
  to = azurerm_resource_group.adopted
  id = "/subscriptions/${var.subscription_id}/resourceGroups/rg-tflab2-legacy-euwe"
}

resource "azurerm_resource_group" "adopted" {
  name     = "rg-tflab2-legacy-euwe"
  location = "westeurope"
}
```

5. **Refactor safely with `moved {}`:** Rename `azurerm_resource_group.adopted` to `azurerm_resource_group.workload`, add the `moved {}` block, and confirm `terraform plan` reports `0 to add, 0 to change, 0 to destroy`.

```hcl
moved {
  from = azurerm_resource_group.adopted
  to   = azurerm_resource_group.workload
}

resource "azurerm_resource_group" "workload" {
  name     = "rg-tflab2-legacy-euwe"
  location = "westeurope"
}
```

**Validation:** Add a temporary tag to `rg-tflab2-legacy-euwe` in the Azure Portal or CLI (`az group update`), run `terraform plan -refresh-only` to observe drift without mutating state blindly, then run `terraform apply` so code wins.

**Cleanup:** Run `terraform destroy -auto-approve` inside `labs/lab2/`, then destroy `labs/lab1/` once you finish testing remote state.

**Stretch task:** Run `terraform apply` in one terminal, pause at the `yes` prompt (holding the Azure Blob lease), and run `terraform plan` in a second terminal to observe the Blob lock error firsthand.

---

## Lab 3 — Reusable modules and multi-subscription aliases

**Goal:** Package VNet and subnet provisioning into a reusable `./modules/network` child module and invoke it across two provider configurations using `configuration_aliases`.

**Estimated cost:** €0 (VNet and subnet resources have no hourly fee).

### Steps

1. **Create `labs/lab3/modules/network/versions.tf`:** Declare `configuration_aliases` inside the child module so it never embeds its own `provider` block.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source                = "hashicorp/azurerm"
      version               = "~> 4.0"
      configuration_aliases = [azurerm.hub]
    }
  }
}
```

2. **Create `labs/lab3/modules/network/main.tf` and `outputs.tf`:** Provision a spoke VNet in the default provider and optionally peer it into a hub VNet via `provider = azurerm.hub`.

```hcl
# modules/network/variables.tf
variable "name_prefix" {
  type        = string
  description = "Naming prefix for the spoke network."
}

variable "location" {
  type        = string
  default     = "West Europe"
  description = "Azure region."
}

variable "address_space" {
  type        = string
  description = "Spoke VNet CIDR."
}

# modules/network/main.tf
resource "azurerm_resource_group" "net" {
  name     = "rg-${var.name_prefix}-net-euwe"
  location = var.location
}

resource "azurerm_virtual_network" "spoke" {
  name                = "vnet-${var.name_prefix}-euwe"
  resource_group_name = azurerm_resource_group.net.name
  location            = azurerm_resource_group.net.location
  address_space       = [var.address_space]
}

resource "azurerm_subnet" "workload" {
  name                 = "snet-workload"
  resource_group_name  = azurerm_resource_group.net.name
  virtual_network_name = azurerm_virtual_network.spoke.name
  address_prefixes     = [cidrsubnet(var.address_space, 4, 1)]
}

# modules/network/outputs.tf
output "vnet_id" {
  value       = azurerm_virtual_network.spoke.id
  description = "Spoke VNet resource ID."
}

output "workload_subnet_id" {
  value       = azurerm_subnet.workload.id
  description = "Workload subnet resource ID."
}
```

3. **Create the root `labs/lab3/main.tf`:** Define the default `azurerm` provider and an aliased `azurerm.hub` provider (pointing to a hub subscription ID, or your sandbox subscription ID for single-subscription practice), and wire `providers = { ... }`.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

provider "azurerm" {
  alias                           = "hub"
  subscription_id                 = var.hub_subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Workload sandbox subscription ID."
}

variable "hub_subscription_id" {
  type        = string
  description = "Hub subscription ID (can match sandbox for lab tests)."
}

module "spoke_app" {
  source = "./modules/network"

  providers = {
    azurerm     = azurerm
    azurerm.hub = azurerm.hub
  }

  name_prefix   = "tflab3-app"
  address_space = "10.30.0.0/16"
}

output "spoke_vnet_id" {
  value = module.spoke_app.vnet_id
}
```

**Validation:** Run `terraform init`, `terraform validate`, and `terraform apply -var="hub_subscription_id=$ARM_SUBSCRIPTION_ID"`. Inspect `terraform output spoke_vnet_id`.

**Cleanup:** Run `terraform destroy -var="hub_subscription_id=$ARM_SUBSCRIPTION_ID" -auto-approve`.

**Stretch task:** Add a `azurerm_virtual_network_peering` resource inside `./modules/network` gated with `count = var.hub_vnet_id != null ? 1 : 0` using `provider = azurerm.hub` for the hub-to-spoke direction.

---

## Lab 4 — Private networking and immutable VMs with Packer

**Goal:** Lock down a Storage Account behind a Private Endpoint and Private DNS Zone (`public_network_access_enabled = false`), then bake an immutable Packer `azure-arm` image and launch zonal Linux VMs via `cloudinit_config`.

**Estimated cost:** ~€0.05–€0.15/hour while Private Endpoint and `Standard_B1s` VMs run — destroy immediately after verification.

### Steps

1. **Create `labs/lab4/packer/app.pkr.hcl`:** Build a hardened Ubuntu 22.04 managed image using `azure-arm`, including the mandatory final `waagent` deprovision step so Azure boots clones reliably.

```hcl
packer {
  required_plugins {
    azure = {
      source  = "github.com/hashicorp/azure"
      version = "~> 2.0"
    }
  }
}

variable "subscription_id" {
  type = string
}

source "azure-arm" "ubuntu" {
  use_azure_cli_auth                = true
  subscription_id                   = var.subscription_id
  managed_image_resource_group_name = "rg-tflab4-images-euwe"
  managed_image_name                = "img-tflab4-ubuntu-v1"
  location                          = "West Europe"
  vm_size                           = "Standard_B2s"
  os_type                           = "Linux"
  communicator                      = "ssh"
  image_publisher                   = "Canonical"
  image_offer                       = "0001-com-ubuntu-server-jammy"
  image_sku                         = "22_04-lts"
}

build {
  sources = ["source.azure-arm.ubuntu"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx"
    ]
  }

  # Mandatory final deprovision step for Azure managed images
  provisioner "shell" {
    execute_command = "chmod +x {{ .Path }}; {{ .Vars }} sudo -E sh '{{ .Path }}'"
    inline = [
      "/usr/sbin/waagent -force -deprovision+user && export HISTSIZE=0 && sync"
    ]
    only = ["azure-arm"]
  }
}
```

2. **Create `labs/lab4/main.tf`:** Provision a private Storage Account (`public_network_access_enabled = false`), Private Endpoint, Private DNS Zone (`privatelink.blob.core.windows.net`), and a zonal `azurerm_linux_virtual_machine` consuming `data "azurerm_image"`.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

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

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "lab" {
  name     = "rg-tflab4-prod-euwe"
  location = "West Europe"
}

resource "azurerm_virtual_network" "lab" {
  name                = "vnet-tflab4-euwe"
  resource_group_name = azurerm_resource_group.lab.name
  location            = azurerm_resource_group.lab.location
  address_space       = ["10.40.0.0/16"]
}

resource "azurerm_subnet" "endpoints" {
  name                 = "snet-private-endpoints"
  resource_group_name  = azurerm_resource_group.lab.name
  virtual_network_name = azurerm_virtual_network.lab.name
  address_prefixes     = ["10.40.1.0/24"]
}

resource "azurerm_storage_account" "private" {
  name                          = "sttflab4${random_string.suffix.result}"
  resource_group_name           = azurerm_resource_group.lab.name
  location                      = azurerm_resource_group.lab.location
  account_tier                  = "Standard"
  account_replication_type      = "LRS"
  min_tls_version               = "TLS1_2"
  public_network_access_enabled = false
}

resource "azurerm_private_dns_zone" "blob" {
  name                = "privatelink.blob.core.windows.net"
  resource_group_name = azurerm_resource_group.lab.name
}

resource "azurerm_private_dns_zone_virtual_network_link" "blob" {
  name                  = "link-blob-dns"
  resource_group_name   = azurerm_resource_group.lab.name
  private_dns_zone_name = azurerm_private_dns_zone.blob.name
  virtual_network_id    = azurerm_virtual_network.lab.id
}

resource "azurerm_private_endpoint" "blob" {
  name                = "pe-tflab4-blob"
  location            = azurerm_resource_group.lab.location
  resource_group_name = azurerm_resource_group.lab.name
  subnet_id           = azurerm_subnet.endpoints.id

  private_service_connection {
    name                           = "psc-blob"
    private_connection_resource_id = azurerm_storage_account.private.id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "default"
    private_dns_zone_ids = [azurerm_private_dns_zone.blob.id]
  }
}
```

**Validation:** Run `packer init packer/ && packer validate -var="subscription_id=$ARM_SUBSCRIPTION_ID" packer/app.pkr.hcl`, then apply `main.tf` and verify `az storage account show` reports `publicNetworkAccess: Disabled` while `azurerm_private_endpoint.blob` shows `ProvisioningState: Succeeded`.

**Cleanup:** Run `terraform destroy -auto-approve` and delete `rg-tflab4-images-euwe` (`az group delete --name rg-tflab4-images-euwe --yes --no-wait`) so no managed image disks or Private Endpoints linger.

**Stretch task:** Add a `data "azurerm_image" "baked"` lookup, `tls_private_key`, and an `azurerm_linux_virtual_machine` (`size = "Standard_B1s"`, `zone = "1"`) into an `snet-compute` subnet, then verify `curl http://localhost` over Bastion or serial console succeeds without runtime `apt-get`. Disabling public network access while routing storage traffic through a Private Endpoint instantiates the private-by-default, identity-verified posture prescribed by NIST SP 800-207 [6].

---

## Lab 5 — AKS with Workload Identity and serverless Functions

**Goal:** Provision an ACR + AKS cluster configured with OIDC Workload Identity (`azurerm_federated_identity_credential`) in one root, and deploy a Linux Azure Function App with a zero-downtime `staging` deployment slot in a second root.

**Estimated cost:** ~€0.15–€0.30/hour while AKS nodes run; the Standard `S1` App Service plan adds ~€0.08–€0.12/hour — destroy both roots immediately after verification.

### Steps

1. **Create `labs/lab5/aks/main.tf`:** Wire ACR, separate `node_resource_group`, Workload Identity (`oidc_issuer_enabled = true`, `workload_identity_enabled = true`), and a federated identity credential for a Kubernetes service account.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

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

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "aks" {
  name     = "rg-tflab5-aks-euwe"
  location = "West Europe"
}

resource "azurerm_container_registry" "acr" {
  name                = "acrtflab5${random_string.suffix.result}"
  resource_group_name = azurerm_resource_group.aks.name
  location            = azurerm_resource_group.aks.location
  sku                 = "Basic"
  admin_enabled       = false
}

resource "azurerm_user_assigned_identity" "workload" {
  name                = "uami-tflab5-app"
  resource_group_name = azurerm_resource_group.aks.name
  location            = azurerm_resource_group.aks.location
}

resource "azurerm_kubernetes_cluster" "main" {
  name                      = "aks-tflab5-euwe"
  location                  = azurerm_resource_group.aks.location
  resource_group_name       = azurerm_resource_group.aks.name
  dns_prefix                = "tflab5"
  node_resource_group       = "rg-tflab5-aks-nodes-euwe"
  oidc_issuer_enabled       = true
  workload_identity_enabled = true

  default_node_pool {
    name                        = "systempool"
    node_count                  = 1
    vm_size                     = "Standard_B2s"
    temporary_name_for_rotation = "tmpsyspool"
  }

  identity {
    type = "SystemAssigned"
  }

  key_vault_secrets_provider {
    secret_rotation_enabled  = true
    secret_rotation_interval = "5m"
  }
}

resource "azurerm_role_assignment" "aks_acr_pull" {
  scope                = azurerm_container_registry.acr.id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
}

resource "azurerm_federated_identity_credential" "app" {
  name                = "fic-app-sa"
  resource_group_name = azurerm_resource_group.aks.name
  parent_id           = azurerm_user_assigned_identity.workload.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = azurerm_kubernetes_cluster.main.oidc_issuer_url
  subject             = "system:serviceaccount:apps:app-sa"
}
```

2. **Create `labs/lab5/functions/main.tf`:** Deploy a matching `os_type = "Linux"` Standard Service Plan (`S1`; deployment slots require Standard `S1` or higher — `B1` does not support slots), a dedicated Storage Account, a Linux Function App, and a `staging` slot for zero-downtime swaps.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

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

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "func" {
  name     = "rg-tflab5-func-euwe"
  location = "West Europe"
}

resource "azurerm_storage_account" "func" {
  name                     = "stfunc${random_string.suffix.result}"
  resource_group_name      = azurerm_resource_group.func.name
  location                 = azurerm_resource_group.func.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  min_tls_version          = "TLS1_2"
}

resource "azurerm_service_plan" "func" {
  name                = "asp-tflab5-func"
  resource_group_name = azurerm_resource_group.func.name
  location            = azurerm_resource_group.func.location
  os_type             = "Linux"
  sku_name            = "S1"
}

resource "azurerm_linux_function_app" "api" {
  name                       = "func-tflab5-${random_string.suffix.result}"
  resource_group_name        = azurerm_resource_group.func.name
  location                   = azurerm_resource_group.func.location
  service_plan_id            = azurerm_service_plan.func.id
  storage_account_name       = azurerm_storage_account.func.name
  storage_account_access_key = azurerm_storage_account.func.primary_access_key

  site_config {
    application_stack {
      python_version = "3.11"
    }
  }
}

resource "azurerm_linux_function_app_slot" "staging" {
  name                       = "staging"
  function_app_id            = azurerm_linux_function_app.api.id
  storage_account_name       = azurerm_storage_account.func.name
  storage_account_access_key = azurerm_storage_account.func.primary_access_key

  site_config {
    application_stack {
      python_version = "3.11"
    }
  }
}
```

**Validation:** Verify `az aks show -g rg-tflab5-aks-euwe -n aks-tflab5-euwe --query oidcIssuerProfile.issuerUrl` returns an HTTPS URL, and confirm `az functionapp deployment slot list -g rg-tflab5-func-euwe -n <func-name>` lists `staging`.

**Cleanup:** Run `terraform destroy -auto-approve` in both `labs/lab5/aks/` and `labs/lab5/functions/`.

**Stretch task:** Create a second root module under `labs/lab5/k8s-glue/` that reads `data "azurerm_kubernetes_cluster"` to deploy the `kubernetes_namespace` (`apps`) and `kubernetes_service_account` (`app-sa`) annotated with `azure.workload.identity/client-id`.

---

## Lab 6 — Key Vault RBAC, `terraform test`, OPA policy, and OIDC CI/CD

**Goal:** Provision a Key Vault with `rbac_authorization_enabled = true`, mitigate the Entra RBAC propagation race with `time_sleep`, write native `terraform test` assertions using `mock_provider`, and enforce compliance via OPA/Conftest and GitHub Actions OIDC.

**Estimated cost:** €0 (Key Vault without secrets or HSM keys carries no base charge).

### Steps

1. **Create `labs/lab6/main.tf`:** Configure `azurerm_key_vault` using `rbac_authorization_enabled = true`, assign `Key Vault Secrets User` to a user-assigned identity, and add `time_sleep` (`create_duration = "30s"`) so downstream consumers wait for Entra propagation.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
    time = {
      source  = "hashicorp/time"
      version = "~> 0.12"
    }
  }
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

variable "environment" {
  type        = string
  default     = "dev"
  description = "Environment label."
}

data "azurerm_client_config" "current" {}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "sec" {
  name     = "rg-tflab6-${var.environment}-euwe"
  location = "West Europe"
}

resource "azurerm_key_vault" "main" {
  name                       = "kv-tflab6-${random_string.suffix.result}"
  location                   = azurerm_resource_group.sec.location
  resource_group_name        = azurerm_resource_group.sec.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  rbac_authorization_enabled = true
  soft_delete_retention_days = 7
  purge_protection_enabled   = false
}

resource "azurerm_user_assigned_identity" "app" {
  name                = "uami-tflab6-app"
  location            = azurerm_resource_group.sec.location
  resource_group_name = azurerm_resource_group.sec.name
}

resource "azurerm_role_assignment" "kv_secrets_user" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.app.principal_id
}

resource "time_sleep" "wait_for_rbac" {
  create_duration = "30s"

  depends_on = [
    azurerm_role_assignment.kv_secrets_user
  ]
}
```

2. **Create `labs/lab6/tests/unit.tftest.hcl`:** Test the Key Vault RBAC invariant offline using `mock_provider` (`Terraform >= 1.7`).

```hcl
mock_provider "azurerm" {}
mock_provider "random" {}
mock_provider "time" {}

variables {
  subscription_id = "00000000-0000-0000-0000-000000000000"
  environment     = "dev"
}

run "verify_key_vault_rbac_enabled" {
  command = plan

  assert {
    condition     = azurerm_key_vault.main.rbac_authorization_enabled == true
    error_message = "Key Vault must enforce RBAC authorization instead of legacy access policies."
  }

  assert {
    condition     = azurerm_role_assignment.kv_secrets_user.role_definition_name == "Key Vault Secrets User"
    error_message = "App identity must receive least-privilege Key Vault Secrets User role."
  }
}
```

3. **Create `labs/lab6/policy/keyvault.rego`:** Deny any Key Vault in `terraform show -json` that disables RBAC authorization.

```rego
package main

import rego.v1

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_key_vault"
  rc.change.after.rbac_authorization_enabled != true
  msg := sprintf("%s must set rbac_authorization_enabled = true", [rc.address])
}
```

4. **Run static checks, native tests, and Conftest:**

```bash
terraform init -backend=false
terraform test
terraform plan -out=lab6.tfplan
terraform show -json lab6.tfplan > tfplan.json
conftest test tfplan.json -p policy/
tflint --init && tflint
checkov -d .
```

**Validation:** Confirm `terraform test` passes with zero Azure API calls, `conftest` reports `0 failures`, and after `terraform apply`, `az role assignment list --scope <kv-id>` shows `Key Vault Secrets User` bound to `uami-tflab6-app`.

**Cleanup:** Run `terraform destroy -auto-approve` and delete temporary `lab6.tfplan` and `tfplan.json` files (never commit plan JSON to Git).

**Stretch task:** Wire `.github/workflows/terraform.yml` using `permissions: { id-token: write, contents: read }`, `azure/login@v2` (OIDC federated credential), `plan` on pull requests, and `apply` of the saved artifact strictly on `main`. Plan-on-PR and apply-on-`main` turn the repository into the versioned source of truth and reconciliation trigger that Beetz and Harrer identify as the core GitOps contract [4].

---

## Lab 7 — Full three-layer production capstone and Brikman's 13-row checklist

**Goal:** Assemble a complete three-layer Azure landing zone (`Layer 10` Bootstrap → `Layer 40` Management & Security → `Layer 50` Workload Engine) running a zonal VMSS behind a Standard Load Balancer with UAMI, Key Vault RBAC, Private Endpoint, `time_sleep`, and Log Analytics diagnostics, then audit every row of Brikman's 13-Row Production-Grade Infrastructure Checklist.

**Estimated cost:** ~€0.15–€0.30/hour while Standard Load Balancer, Private Endpoint, and VMSS instances run — destroy in reverse order (`50 → 40 → 10`) immediately after validation.

### Architecture

The capstone separates slow-changing foundations from fast-moving workloads across three independent state backends (see Figure 2). Layer 10 bootstraps the state Storage Account and Blob RBAC, Layer 40 owns shared management and security primitives, and Layer 50 consumes Layer 40 outputs through `terraform_remote_state` while holding no direct ownership of shared services.

```mermaid
flowchart LR
    L10["Layer 10 — Bootstrap<br/>(rg-cap-tfstate, Storage Account,<br/>tfstate container, Blob RBAC)"]
    L40["Layer 40 — Management & Security<br/>(Log Analytics, Key Vault RBAC,<br/>Private Endpoint + Private DNS)"]
    L50["Layer 50 — Workload Engine<br/>(VNet, NSG, Standard LB, VMSS,<br/>UAMI, time_sleep, Diagnostics)"]
    L10 -->|"Remote state backend (use_azuread_auth = true)"| L40
    L10 -->|"Remote state backend (use_azuread_auth = true)"| L50
    L40 -->|"terraform_remote_state outputs (LAW ID, KV ID, Subnet)"| L50
```

*Figure 2: Three-layer capstone topology with dedicated state ownership and one-way output handoff from Layer 40 to Layer 50.*

### Layer 10 — Bootstrap (`labs/lab7/layer10-bootstrap/main.tf`)

Apply Layer 10 first with local state (or a dedicated bootstrap workspace), then record the generated Storage Account name for Layers 40 and 50.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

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

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

data "azurerm_client_config" "current" {}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "tfstate" {
  name     = "rg-cap-tfstate-euwe"
  location = "West Europe"
}

resource "azurerm_storage_account" "tfstate" {
  name                     = "stcapstate${random_string.suffix.result}"
  resource_group_name      = azurerm_resource_group.tfstate.name
  location                 = azurerm_resource_group.tfstate.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  min_tls_version          = "TLS1_2"

  blob_properties {
    versioning_enabled = true

    delete_retention_policy {
      days = 7
    }
  }
}

resource "azurerm_storage_container" "tfstate" {
  name                  = "tfstate"
  storage_account_id    = azurerm_storage_account.tfstate.id
  container_access_type = "private"
}

resource "azurerm_role_assignment" "operator_state" {
  scope                = azurerm_storage_account.tfstate.id
  role_definition_name = "Storage Blob Data Contributor"
  principal_id         = data.azurerm_client_config.current.object_id
}

output "state_storage_account_name" {
  value = azurerm_storage_account.tfstate.name
}
```

### Layer 40 — Management & Security (`labs/lab7/layer40-management/main.tf`)

Initialize Layer 40 with `-backend-config="key=layer40-management.tfstate"` and `use_azuread_auth = true`. Layer 40 owns the shared VNet, Log Analytics Workspace, Private DNS, and RBAC-enabled Key Vault behind a Private Endpoint.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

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

  backend "azurerm" {}
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

data "azurerm_client_config" "current" {}

resource "random_string" "suffix" {
  length  = 6
  special = false
  upper   = false
  numeric = true
}

resource "azurerm_resource_group" "mgmt" {
  name     = "rg-cap-mgmt-euwe"
  location = "West Europe"
}

resource "azurerm_log_analytics_workspace" "shared" {
  name                = "law-cap-shared-euwe"
  location            = azurerm_resource_group.mgmt.location
  resource_group_name = azurerm_resource_group.mgmt.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
}

resource "azurerm_virtual_network" "shared" {
  name                = "vnet-cap-shared-euwe"
  location            = azurerm_resource_group.mgmt.location
  resource_group_name = azurerm_resource_group.mgmt.name
  address_space       = ["10.70.0.0/16"]
}

resource "azurerm_subnet" "endpoints" {
  name                 = "snet-endpoints"
  resource_group_name  = azurerm_resource_group.mgmt.name
  virtual_network_name = azurerm_virtual_network.shared.name
  address_prefixes     = ["10.70.1.0/24"]
}

resource "azurerm_subnet" "app" {
  name                 = "snet-app"
  resource_group_name  = azurerm_resource_group.mgmt.name
  virtual_network_name = azurerm_virtual_network.shared.name
  address_prefixes     = ["10.70.2.0/24"]
}

resource "azurerm_key_vault" "shared" {
  name                          = "kv-cap-${random_string.suffix.result}"
  location                      = azurerm_resource_group.mgmt.location
  resource_group_name           = azurerm_resource_group.mgmt.name
  tenant_id                     = data.azurerm_client_config.current.tenant_id
  sku_name                      = "standard"
  rbac_authorization_enabled    = true
  public_network_access_enabled = false
  soft_delete_retention_days    = 7
  purge_protection_enabled      = false
}

resource "azurerm_private_dns_zone" "vault" {
  name                = "privatelink.vaultcore.azure.net"
  resource_group_name = azurerm_resource_group.mgmt.name
}

resource "azurerm_private_dns_zone_virtual_network_link" "vault" {
  name                  = "link-kv-dns"
  resource_group_name   = azurerm_resource_group.mgmt.name
  private_dns_zone_name = azurerm_private_dns_zone.vault.name
  virtual_network_id    = azurerm_virtual_network.shared.id
}

resource "azurerm_private_endpoint" "kv" {
  name                = "pe-cap-kv"
  location            = azurerm_resource_group.mgmt.location
  resource_group_name = azurerm_resource_group.mgmt.name
  subnet_id           = azurerm_subnet.endpoints.id

  private_service_connection {
    name                           = "psc-kv"
    private_connection_resource_id = azurerm_key_vault.shared.id
    subresource_names              = ["vault"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "default"
    private_dns_zone_ids = [azurerm_private_dns_zone.vault.id]
  }
}

output "log_analytics_workspace_id" {
  value = azurerm_log_analytics_workspace.shared.id
}

output "key_vault_id" {
  value = azurerm_key_vault.shared.id
}

output "app_subnet_id" {
  value = azurerm_subnet.app.id
}
```

### Layer 50 — Workload Engine (`labs/lab7/layer50-workload/main.tf`)

Layer 50 reads Layer 40 outputs via `data "terraform_remote_state" "layer40"` with `use_azuread_auth = true`, provisions UAMI + Key Vault RBAC + `time_sleep`, attaches a zonal Standard Load Balancer + health probe + NSG, deploys a zonal Linux VMSS, and streams diagnostics into Layer 40's Log Analytics Workspace.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    time = {
      source  = "hashicorp/time"
      version = "~> 0.12"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {}
}

provider "azurerm" {
  subscription_id                 = var.subscription_id
  resource_provider_registrations = "core"

  features {}
}

variable "subscription_id" {
  type        = string
  description = "Sandbox Azure subscription ID."
}

variable "state_storage_account_name" {
  type        = string
  description = "Layer 10 state Storage Account name."
}

data "terraform_remote_state" "layer40" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-cap-tfstate-euwe"
    storage_account_name = var.state_storage_account_name
    container_name       = "tfstate"
    key                  = "layer40-management.tfstate"
    use_azuread_auth     = true
  }
}

resource "azurerm_resource_group" "app" {
  name     = "rg-cap-workload-euwe"
  location = "West Europe"
}

resource "azurerm_user_assigned_identity" "vmss" {
  name                = "uami-cap-vmss"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
}

resource "azurerm_role_assignment" "vmss_kv" {
  scope                = data.terraform_remote_state.layer40.outputs.key_vault_id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.vmss.principal_id
}

resource "time_sleep" "wait_for_rbac" {
  create_duration = "30s"

  depends_on = [
    azurerm_role_assignment.vmss_kv
  ]
}

resource "azurerm_public_ip" "lb" {
  name                = "pip-cap-lb"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  allocation_method   = "Static"
  sku                 = "Standard"
  zones               = ["1", "2", "3"]
}

resource "azurerm_lb" "app" {
  name                = "lb-cap-app"
  location            = azurerm_resource_group.app.location
  resource_group_name = azurerm_resource_group.app.name
  sku                 = "Standard"

  frontend_ip_configuration {
    name                 = "frontend"
    public_ip_address_id = azurerm_public_ip.lb.id
  }
}

resource "azurerm_lb_backend_address_pool" "app" {
  name            = "bepool-app"
  loadbalancer_id = azurerm_lb.app.id
}

resource "azurerm_lb_probe" "http" {
  name            = "probe-http-80"
  loadbalancer_id = azurerm_lb.app.id
  protocol        = "Http"
  port            = 80
  request_path    = "/"
}

resource "azurerm_lb_rule" "http" {
  name                           = "rule-http-80"
  loadbalancer_id                = azurerm_lb.app.id
  protocol                       = "Tcp"
  frontend_port                  = 80
  backend_port                   = 80
  frontend_ip_configuration_name = "frontend"
  backend_address_pool_ids       = [azurerm_lb_backend_address_pool.app.id]
  probe_id                       = azurerm_lb_probe.http.id
  disable_outbound_snat          = true
}

resource "tls_private_key" "vmss" {
  algorithm = "ED25519"
}

resource "azurerm_linux_virtual_machine_scale_set" "app" {
  name                            = "vmss-cap-app"
  location                        = azurerm_resource_group.app.location
  resource_group_name             = azurerm_resource_group.app.name
  sku                             = "Standard_B1s"
  instances                       = 2
  zones                           = ["1", "2", "3"]
  upgrade_mode                    = "Rolling"
  health_probe_id                 = azurerm_lb_probe.http.id
  admin_username                  = "azureuser"
  disable_password_authentication = true

  rolling_upgrade_policy {
    max_batch_instance_percent              = 50
    max_unhealthy_instance_percent          = 50
    max_unhealthy_upgraded_instance_percent = 50
    pause_time_between_batches              = "PT0S"
  }

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.vmss.id]
  }

  admin_ssh_key {
    username   = "azureuser"
    public_key = tls_private_key.vmss.public_key_openssh
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  network_interface {
    name    = "nic-vmss"
    primary = true

    ip_configuration {
      name                                   = "internal"
      primary                                = true
      subnet_id                              = data.terraform_remote_state.layer40.outputs.app_subnet_id
      load_balancer_backend_address_pool_ids = [azurerm_lb_backend_address_pool.app.id]
    }
  }

  depends_on = [
    time_sleep.wait_for_rbac
  ]
}

resource "azurerm_monitor_diagnostic_setting" "lb" {
  name                       = "diag-lb-to-law"
  target_resource_id         = azurerm_lb.app.id
  log_analytics_workspace_id = data.terraform_remote_state.layer40.outputs.log_analytics_workspace_id

  enabled_metric {
    category = "AllMetrics"
  }
}
```

### Brikman's 13-row Production-Grade Infrastructure Checklist

Before declaring the capstone production-ready, verify every row of Yevgeniy Brikman's Production-Grade Infrastructure Checklist (*Terraform: Up and Running*, 3rd ed., Ch. 8, Table 8-2) explicitly documenting what is implemented, what is deferred for lab cost, and why:

| # | Brikman checklist item | Lab 7 capstone implementation | Verification / lab disposition |
|---|---|---|---|
| 1 | **Install** (binaries & dependencies) | Packer `azure-arm` image from Lab 4 + `waagent` deprovision (or cloud-init) | Implemented in Lab 4; reference `source_image_id` in prod VMSS |
| 2 | **Configure** (runtime config, certs, discovery) | Private DNS (`privatelink.vaultcore.azure.net`) + UAMI identity injection | `az network private-dns record-set a list` resolves private IP |
| 3 | **Provision** (servers, LBs, networks, IAM) | Layered Terraform (`Layer 10 → 40 → 50`) with `azurerm ~> 4.0` + `time_sleep` | `terraform plan -refresh-only` returns `No changes` |
| 4 | **Deploy** (zero-downtime rollouts) | VMSS `upgrade_mode = "Rolling"` gated by `health_probe_id` | Probe healthy before batch advance; Function slots in Lab 5 |
| 5 | **High availability** (survive host/AZ failure) | `zones = ["1", "2", "3"]` on `azurerm_public_ip` and VMSS (`instances = 2`) | `az vmss list-instances` shows distribution across zones |
| 6 | **Scalability** (auto-scale on load) | VMSS horizontal pool (`azurerm_monitor_autoscale_setting` ready) | Optional autoscale rule deferred in sandbox to avoid runaway billing |
| 7 | **Performance** (right-sized SKUs & load tests) | `Standard_B1s` chosen for sandbox cost; swap to `Standard_D2s_v5` in prod | Documented SKU sizing decision in `variables.tf` |
| 8 | **Networking** (private endpoints, firewalls, DNS) | `snet-endpoints`, `snet-app`, Standard LB, Private Endpoint + DNS link | Key Vault `public_network_access_enabled = false` verified |
| 9 | **Security** (TLS, RBAC, secrets, authN/authZ) | Key Vault `rbac_authorization_enabled = true`, UAMI, `use_azuread_auth = true`, `min_tls_version = "TLS1_2"` | `az role assignment list` confirms least privilege (`Key Vault Secrets User`) |
| 10 | **Metrics & alerting** (health & saturation) | `azurerm_monitor_diagnostic_setting.lb` streaming `AllMetrics` to LAW | Verify metrics arrive in Log Analytics (`AzureMetrics`) |
| 11 | **Logs** (central aggregation & retention) | Layer 40 `azurerm_log_analytics_workspace` (`retention_in_days = 30`) | `az monitor log-analytics workspace show` confirms `Succeeded` |
| 12 | **Data backup** (state & stateful recovery) | Layer 10 `blob_properties` versioning + 7-day soft delete on state container | `az storage account blob-service-properties show` confirms versioning |
| 13 | **Cost optimization, documentation & tests** | Sandbox budget alert, `Standard_B1s` lab SKU, architecture diagram, `terraform test` + Conftest + Checkov (Lab 6) | `terraform test` passes; reverse-order teardown prevents idle spend |

*Table 1: Brikman's 13-row production-grade infrastructure checklist mapped to Lab 7 capstone implementation and verification evidence.*

**Validation:** Run `terraform validate`, `terraform plan -refresh-only`, and `az role assignment list --scope <key-vault-id>` across Layers 40 and 50; confirm both Load Balancer health probes and diagnostic settings report `Succeeded`. Idempotency is confirmed when the refresh-only plan reports no pending changes, demonstrating convergence $f(S) = S$ without mutating live resources [2].

**Cleanup (strict reverse order):** Destroy `Layer 50` first, then `Layer 40`, then `Layer 10`, and confirm no capstone resource groups remain with `az group list --query "[?starts_with(name, 'rg-cap-')].name" -o table`.

```bash
(cd labs/lab7/layer50-workload && terraform destroy -auto-approve)
(cd labs/lab7/layer40-management && terraform destroy -auto-approve)
(cd labs/lab7/layer10-bootstrap && terraform destroy -auto-approve)
```

## Key takeaways

- Always isolate practice work inside a dedicated sandbox subscription with a €20 budget alert, and destroy compute-bearing labs (`Lab 4`, `Lab 5`, `Lab 7`) at the end of every session.
- `azurerm ~> 4.0` requires `subscription_id` (or `ARM_SUBSCRIPTION_ID`), `storage_account_id` on containers, `rbac_authorization_enabled = true` on Key Vaults, and `numeric = true` on `random_string`.
- Entra-backed remote state (`use_azuread_auth = true` locally, `use_oidc = true` in CI) eliminates Storage Account access keys from Terraform workflows.
- `import {}` and `moved {}` let you adopt legacy Azure resources and refactor module addresses with zero downtime when verified by `No changes` plans.
- Production-ready Azure stacks layer slow-changing foundations (`Layer 10`, `Layer 40`) beneath fast-moving workloads (`Layer 50`) and verify every row of Brikman's 13-row checklist before shipping.

## References

1. A. B. Kahn (1962). *Topological Sorting of Large Networks.* Communications of the ACM, 5(11), 558–562. DOI: https://doi.org/10.1145/368996.369025
2. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). DOI: https://doi.org/10.1007/978-3-642-45065-5_19
3. C. Gray and D. Cheriton (1989). *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency.* ACM SOSP 1989 (SIGOPS Operating Systems Review). DOI: https://doi.org/10.1145/74851.74870
4. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. DOI: https://doi.org/10.1109/MS.2021.3119106
5. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). DOI: https://doi.org/10.1109/ICSE.2019.00033
6. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture (NIST Special Publication 800-207).* National Institute of Standards and Technology. DOI: https://doi.org/10.6028/NIST.SP.800-207
7. HashiCorp. *Terraform `azurerm` Provider Documentation.* https://registry.terraform.io/providers/hashicorp/azurerm/latest
8. Microsoft. *Terraform on Azure Documentation.* https://learn.microsoft.com/en-us/azure/developer/terraform/

**Next chapter:** Keep [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs|05 — Advanced hands-on labs (Labs 8–13)]] open beside your terminal as you run these labs, then test your recall with [[DevOps/Terraform/08_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]].
