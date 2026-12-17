---
tags: [azure, az-104, foundations, arm, bicep, cli, powershell, iac]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 03.01–03.05, 04.01, 05.01–05.03
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview
  - https://learn.microsoft.com/en-us/cli/azure/
  - https://learn.microsoft.com/en-us/powershell/azure/
---

# 02 — ARM templates, Bicep, CLI and PowerShell

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 1 — Foundations|Foundations]]

**In one sentence:** Infrastructure as code means describing the **desired end state** in a file, then letting Azure Resource Manager make reality match it — and you can drive that from the portal, Azure CLI, PowerShell, Bicep or ARM JSON.

## Why not just click in the portal?

| Portal clicking | Infrastructure as code |
|---|---|
| Fast for one resource | Fast for the 50th identical environment |
| Hard to review | Pull request review, diff, history |
| Drift and snowflake environments | Repeatable, testable |
| No reliable rollback | Redeploy a previous version |
| Tribal knowledge | Documentation lives in the repo |

ARM is **declarative** and **idempotent**: you say *what* you want, not *how* to create it, and running the same deployment twice does not create duplicates.

## 1. ARM template anatomy

Every template has six useful sections (only `$schema`, `contentVersion` and `resources` are required):

| Section | Purpose |
|---|---|
| `$schema` | Which template language/version |
| `contentVersion` | Your own version marker (e.g. `1.0.0.0`) |
| `parameters` | Inputs supplied at deploy time |
| `variables` | Computed values used inside the template |
| `resources` | The things to create |
| `outputs` | Values returned after deployment |

### Complete working example

`main.json` — a storage account with a generated unique name:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "metadata": {
    "description": "Storage account with enforced TLS 1.2 and no public blob access."
  },
  "parameters": {
    "storagePrefix": {
      "type": "string",
      "minLength": 3,
      "maxLength": 11,
      "metadata": { "description": "3-11 lowercase letters/numbers." }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    },
    "skuName": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "allowedValues": ["Standard_LRS", "Standard_GRS", "Standard_ZRS"]
    }
  },
  "variables": {
    "storageName": "[concat(parameters('storagePrefix'), uniqueString(resourceGroup().id))]"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "[variables('storageName')]",
      "location": "[parameters('location')]",
      "sku": { "name": "[parameters('skuName')]" },
      "kind": "StorageV2",
      "properties": {
        "minimumTlsVersion": "TLS1_2",
        "allowBlobPublicAccess": false,
        "supportsHttpsTrafficOnly": true
      }
    }
  ],
  "outputs": {
    "storageName": {
      "type": "string",
      "value": "[variables('storageName')]"
    },
    "blobEndpoint": {
      "type": "string",
      "value": "[reference(resourceId('Microsoft.Storage/storageAccounts', variables('storageName'))).primaryEndpoints.blob]"
    }
  }
}
```

Key details:

- `uniqueString(resourceGroup().id)` produces a deterministic 13-character hash — same RG, same name, every deployment. That is why it is safe to redeploy.
- Storage names must be **3–24 characters**, lowercase letters and numbers only. `11 + 13 = 24`.
- `reference()` creates an **implicit dependency** — ARM will not read the endpoint before the account exists.

### Parameter file

`main.parameters.json`:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storagePrefix": { "value": "shopdev" },
    "skuName": { "value": "Standard_ZRS" }
  }
}
```

Deploy:

```bash
az deployment group create \
  --resource-group rg-shop-dev \
  --template-file main.json \
  --parameters @main.parameters.json
```

Preview first — this is the single most useful command in the exam:

```bash
az deployment group what-if \
  --resource-group rg-shop-dev \
  --template-file main.json \
  --parameters @main.parameters.json
```

### Deployment scopes

| Scope | Command | Typical use |
|---|---|---|
| Resource group | `az deployment group create` | Most workloads |
| Subscription | `az deployment sub create --location westeurope` | Resource groups, policies, budgets |
| Management group | `az deployment mg create` | Governance at scale |
| Tenant | `az deployment tenant create` | Tenant-level resources |

> [!warning] Complete mode
> `--mode Complete` deletes resources in the target scope that are **not** in the template. It is powerful for "make it exactly this" and dangerous if you point it at a shared resource group. Default is `Incremental`, which adds/updates but never deletes.

### Template functions you should recognise

| Function | Returns |
|---|---|
| `resourceGroup()` | Current RG object (`.location`, `.name`, `.id`) |
| `subscription()` | Current subscription object |
| `resourceId(type, name)` | Full resource ID |
| `reference(id)` | Runtime properties of a resource |
| `concat(a, b)` | String concatenation |
| `uniqueString(seed)` | Deterministic 13-char hash |
| `parameters('x')` / `variables('x')` | Input / computed value |
| `listKeys(id, version)` | Keys from a resource (avoid in outputs) |
| `if(condition, a, b)` | Conditional value |

### Secure parameters and Key Vault

Never put a password or token in a template or parameter file. Declare an ARM parameter as `secureString` (or `secureObject`) and supply its value from Key Vault at deployment time. The deploying identity needs permission to read the secret; the template stores only the Key Vault reference, not the secret value.

```json
"adminPassword": {
  "type": "secureString",
  "reference": {
    "keyVault": {
      "id": "/subscriptions/<sub-id>/resourceGroups/rg-platform/providers/Microsoft.KeyVault/vaults/kv-shop"
    },
    "secretName": "vm-admin-password"
  }
}
```

In Bicep, use `@secure() param adminPassword string` and pass the value securely from the deployment pipeline or a Key Vault parameter-file reference. Dump Q228/Q418 test the same rule: **Key Vault stores deployment secrets; ARM references them**.

### Repetition: ARM `copy` and Bicep loops

Use a loop when the number of similar resources is data-driven. In ARM JSON, the `copy` array repeats a resource; in Bicep, use `for` or comprehensions. The ARM example assumes `vmName`, `dataDiskCount` and `dataDiskSizeGB` parameters already exist.

```json
"copy": [
  {
    "name": "dataDisks",
    "count": "[parameters('dataDiskCount')]",
    "input": {
      "type": "Microsoft.Compute/virtualMachines/dataDisks",
      "apiVersion": "2023-09-01",
      "name": "[concat(parameters('vmName'), '/dataDisk', copyIndex('dataDisks'))]",
      "properties": {
        "diskSizeGB": "[parameters('dataDiskSizeGB')]",
        "lun": "[copyIndex('dataDisks')]",
        "createOption": "Empty"
      }
    }
  }
]
```

The equivalent Bicep pattern is:

```bicep
resource dataDisks 'Microsoft.Compute/virtualMachines/dataDisks@2023-09-01' = [for i in range(0, dataDiskCount): {
  name: 'dataDisk${i}'
  parent: vm
  properties: {
    diskSizeGB: dataDiskSizeGB
    lun: i
    createOption: 'Empty'
  }
}]
```

`copyIndex()` / the loop index gives each disk a unique name and LUN. Use `parallelism` only when the service supports parallel copies and dependencies allow it. Dump Q382 focuses on reading this pattern, not memorising every API property.

## 2. Bicep — the same thing, readable

Bicep is a domain-specific language that **transpiles to ARM JSON**. It is not a new API and not a runtime — `bicep build` produces the same JSON.

`main.bicep`:

```bicep
@description('3-11 lowercase letters/numbers.')
@minLength(3)
@maxLength(11)
param storagePrefix string

@allowed(['Standard_LRS', 'Standard_GRS', 'Standard_ZRS'])
param skuName string = 'Standard_LRS'

param location string = resourceGroup().location

var storageName = '${storagePrefix}${uniqueString(resourceGroup().id)}'

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageName
  location: location
  sku: { name: skuName }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    supportsHttpsTrafficOnly: true
  }
}

output storageName string = storage.name
output blobEndpoint string = storage.properties.primaryEndpoints.blob
```

Why Bicep wins for daily work:

- No `[ ]` expression soup, no escaped quotes.
- Type checking and IntelliSense in VS Code (Bicep extension).
- **Symbolic names** — `storage.properties...` instead of `reference(resourceId(...))`.
- Modules compose: `module network 'network.bicep' = { ... }`.
- Still deploys as ARM; you can decompile an existing JSON template.

Commands:

```bash
az bicep install
az bicep build --file main.bicep          # produce main.json
az bicep decompile --file main.json       # JSON -> Bicep (best effort)
az bicep lint --file main.bicep
az deployment group create -g rg-shop-dev -f main.bicep
```

VS Code: install the **Bicep** extension for live validation and the visualiser.

### Bicep modules

`network.bicep`:

```bicep
param vnetName string
param location string

resource vnet 'Microsoft.Network/virtualNetworks@2023-09-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: { addressPrefixes: ['10.0.0.0/16'] }
    subnets: [
      { name: 'web', properties: { addressPrefix: '10.0.1.0/24' } }
      { name: 'app', properties: { addressPrefix: '10.0.2.0/24' } }
    ]
  }
}

output vnetId string = vnet.id
```

`main.bicep`:

```bicep
module network 'network.bicep' = {
  name: 'network-deploy'
  params: {
    vnetName: 'vnet-shop-dev'
    location: resourceGroup().location
  }
}

output vnetId string = network.outputs.vnetId
```

## 3. Azure CLI

Cross-platform command line (`az`) — Bash-friendly, JSON output by default, JMESPath queries.

```bash
# Install (Windows)
winget install -e --id Microsoft.AzureCLI

# Login and select subscription
az login
az account list --output table
az account set --subscription "Production"
az account show

# Create a resource group
az group create --name rg-shop-dev --location westeurope

# Deploy
az deployment group create \
  --resource-group rg-shop-dev \
  --template-file main.bicep \
  --parameters storagePrefix=shopdev

# Query output (JMESPath)
az vm list --query "[?location=='westeurope'].{name:name, rg:resourceGroup}" -o table

# Delete (careful)
az group delete --name rg-shop-dev --yes --no-wait
```

Useful habits:

- `az find "create vm"` — search examples.
- `az vm create --help` — full parameter reference.
- `az interactive` — autocomplete shell.
- `-o table|json|tsv|yaml|none` — output format.
- `--query` uses JMESPath, **not** PowerShell filtering.

## 4. Azure PowerShell

The `Az` module wraps the same ARM API.

```powershell
# Install (current user)
Install-Module -Name Az -Repository PSGallery -Force -AllowClobber
Import-Module Az
Update-Module Az

# Login and context
Connect-AzAccount
Get-AzContext
Set-AzContext -Subscription "Production"

# Resource group
New-AzResourceGroup -Name rg-shop-dev -Location westeurope

# Deploy a template
New-AzResourceGroupDeployment `
  -ResourceGroupName rg-shop-dev `
  -TemplateFile .\main.bicep `
  -storagePrefix shopdev

# Query
Get-AzVM | Where-Object { $_.Location -eq 'westeurope' } |
  Select-Object Name, ResourceGroupName
```

> [!tip] CLI or PowerShell?
> Pick one and get fluent. CLI is terser and identical on Linux/macOS/Windows; PowerShell integrates with Windows admin scripts and object pipelines. The exam expects you to **read** both, not to memorise every cmdlet.

## 5. Azure Cloud Shell

Browser-based shell at [shell.azure.com](https://shell.azure.com).

| Feature | Detail |
|---|---|
| Shells | Bash (Azure CLI) and PowerShell (`Az` module) |
| Persistence | `$HOME` is backed by an Azure Files share (`clouddrive`) |
| Preinstalled | `az`, `kubectl`, `terraform`, `git`, `jq`, editors |
| Auth | Automatically authenticated as your portal identity |
| Limits | Session times out when idle; storage account is created in your subscription |
| Cost | No charge for the shell itself; the backing storage account can incur a small cost |

Handy in Cloud Shell:

```bash
git clone https://github.com/Azure/azure-quickstart-templates
code main.bicep     # opens a browser editor
```

## 6. Composing and reusing deployments

| Tool | What it does | When to use |
|---|---|---|
| **ARM template** | JSON deployment definition | Existing templates, export, exam questions |
| **Bicep** | Authoring language compiled to ARM | New infrastructure code |
| **Template spec** | Versioned ARM template stored in Azure, deployable by others | Platform team publishes approved building blocks |
| **Deployment stack** | Manages a deployment's resources as a unit, with deny settings | Enforce and clean up at scale |
| **Azure Verified Modules** | Microsoft-maintained Bicep modules | Don't reinvent networking/VM modules |

Template spec:

```bash
az ts create \
  --name storage-baseline \
  --resource-group rg-platform-iac \
  --template-file main.bicep \
  --version 1.0.0

az ts show --name storage-baseline --resource-group rg-platform-iac --version 1.0.0
```

> [!note] Azure Blueprints is retiring
> Blueprints never reached general availability. New definitions/versions were disabled on **31 July 2026**; new assignments and definition changes were disabled on **31 October 2026**. Existing assignments become read-only on **31 December 2026**, and the API/CLI/portal are removed on **31 January 2027**. Export anything still needed before retirement. Use **template specs** (or Git) to store/version templates and **deployment stacks** to deploy, manage lifecycle and apply deny settings.

## 7. Export and reverse-engineer

Portal: resource group → **Export template** — generates ARM JSON for existing resources. Useful for learning, but exported templates are often verbose and incomplete for some services.

CLI:

```bash
az group export --name rg-shop-dev > exported.json
az bicep decompile --file exported.json
```

> [!warning] Exported templates are a starting point
> They can contain hard-coded values, secrets, and resources that don't round-trip cleanly. Never deploy an export straight to production without review.

## Exam traps

| Trap | Reality |
|---|---|
| "Bicep is a separate deployment engine." | It compiles to ARM JSON and uses the same ARM API. |
| "Incremental mode deletes extra resources." | No — **Complete** mode does. |
| "`dependsOn` is always required." | Implicit dependencies via `reference()`/symbolic names often suffice; use `dependsOn` for ordering that isn't data-driven. |
| "`az deployment group` works for a subscription-scope template." | Use `az deployment sub`. |
| "Cloud Shell files are lost when the session ends." | `$HOME` persists in the `clouddrive` file share. |
| "A parameter file and a template file are interchangeable." | Parameter files only supply values; they contain no resources. |
| "CLI `--query` uses PowerShell syntax." | It uses **JMESPath**. |
| "A password can be placed in a parameter file if the file is private." | Use `secureString`/`secureObject` with a Key Vault reference. |
| "Loops require a fixed resource list." | ARM `copy` and Bicep loops can use a parameter-driven count. |

## Exercises

### Exercise 1 — Read a template
Given the `main.json` above, what is the storage account name if the resource group ID hashes to `abcdefghijklm` and `storagePrefix` is `shopdev`? Why is `uniqueString` preferred over `newGuid()`?

> [!success]- Solution
> `shopdevabcdefghijklm` — 7 + 13 = 20 characters, within the 24-character limit. `uniqueString` is **deterministic**: the same RG always produces the same suffix, so redeploying is idempotent. `newGuid()` changes every run and would create a new resource or fail on name collision.

### Exercise 2 — Convert to Bicep
Convert the storage template to Bicep and add an output for the account's primary blob endpoint.

> [!success]- Solution
> ```bicep
> param storagePrefix string
> param location string = resourceGroup().location
> param skuName string = 'Standard_LRS'
>
> var storageName = '${storagePrefix}${uniqueString(resourceGroup().id)}'
>
> resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' = {
>   name: storageName
>   location: location
>   sku: { name: skuName }
>   kind: 'StorageV2'
>   properties: {
>     minimumTlsVersion: 'TLS1_2'
>     allowBlobPublicAccess: false
>     supportsHttpsTrafficOnly: true
>   }
> }
>
> output storageName string = storage.name
> output blobEndpoint string = storage.properties.primaryEndpoints.blob
> ```
> Note the symbolic reference `storage.properties...` replaces `reference(resourceId(...))`.

### Exercise 3 — Safe deployment
You need to add a second subnet to an existing VNet that was deployed by a template. Which command do you run first, and which mode do you use?

> [!success]- Solution
> Run `az deployment group what-if` with the updated template to see the delta, then deploy in **Incremental** mode. Complete mode could delete unrelated resources in the resource group if they are not in the template.

### Exercise 4 — CLI query
List all VMs in `westeurope` with their names and resource groups, as a table.

> [!success]- Solution
> ```bash
> az vm list --query "[?location=='westeurope'].{name:name, rg:resourceGroup}" -o table
> ```
> The `?` filters the array; `{name:name, rg:resourceGroup}` projects only the fields you want.

### Exercise 5 — Modify deployment scope

A module currently creates a resource group and a storage account. Change it so the resource group is created at **subscription scope**, pass the new resource group's name to an RG-scoped module, and return the storage endpoint. Explain why `targetScope` changes the available functions and deployment command.

> [!success]- Solution
> Use `targetScope = 'subscription'` on the parent file and `az deployment sub create`. Create the resource group with `Microsoft.Resources/resourceGroups@...`. In the child module file, keep the default `resourceGroup` scope, pass `resourceGroupName` as a parameter, set `scope: resourceGroup(params('resourceGroupName'))` on the module, and expose `storage.properties.primaryEndpoints.blob` as a module output. At subscription scope, use `subscription()` rather than `resourceGroup()` for subscription metadata; at tenant scope, use `tenant()`.

## References

- [ARM templates overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview)
- [Template functions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions)
- [Bicep documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/)
- [Bicep modules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/modules)
- [Azure CLI reference](https://learn.microsoft.com/en-us/cli/azure/)
- [Azure PowerShell reference](https://learn.microsoft.com/en-us/powershell/azure/)
- [Cloud Shell overview](https://learn.microsoft.com/en-us/azure/cloud-shell/overview)
- [Azure Quickstart Templates](https://github.com/Azure/azure-quickstart-templates)
- [Template specs](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-specs)
- [Deployment stacks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks)
