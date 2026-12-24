---
tags: [terraform, azure, serverless, functions, app-service, zero-downtime, devops, learning]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Mark Tinderholt, Mastering Terraform, Ch. 12, pp. 336-355"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 5"
  - "Kief Morris, Infrastructure as Code, Ch. 20"
  - "Robert Hafner, Terraform in Depth, Ch. 10"
  - "Jonas et al. (2019), Cloud Programming Simplified: A Berkeley View on Serverless Computing, UC Berkeley Technical Report / arXiv:1902.03383 — DOI: https://doi.org/10.48550/arXiv.1902.03383"
  - "Rahman, Parnin, and Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, IEEE/ACM ICSE 2019 — DOI: https://doi.org/10.1109/ICSE.2019.00033"
  - "Hummer, Rosenberg, Oliveira, and Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013 — DOI: https://doi.org/10.1007/978-3-642-45065-5_19"
  - "Beetz and Harrer (2021), GitOps: The Evolution of DevOps?, IEEE Software — DOI: https://doi.org/10.1109/MS.2021.3119106"
---

# 20. Azure serverless, App Service, and zero downtime

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Azure workloads and compute]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Azure Kubernetes Service (AKS) with Terraform]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/05_Azure_AzAPI_Verified_Modules_And_Hybrid_Provider_Patterns|05 — Azure AzAPI 2.x, Azure Verified Modules (AVM), and hybrid provider patterns]]

> [!abstract] Abstract
> Serverless and platform-as-a-service hosting invert the virtual-machine delivery order: Terraform provisions the execution platform first, and the pipeline publishes application packages into resources that must already exist. This note formalizes deployment-order inversion across virtual machines, containers, and serverless, App Service plan constraints, Key Vault reference authorization, deployment-slot swapping, and Expand and Contract migration as the safe-change model for live systems [1][2]. Berkeley's serverless analysis identifies cold-start latency, execution ceilings, and operational abstraction boundaries as the defining trade-offs of function platforms, while IaC security-smell research shows that inlined secrets and unguarded configuration settings are among the most common deployment defects [1][2]. The thesis is that zero downtime is a platform-supported release strategy built from content-driven replacement, health gating, double capacity, and reversible traffic switching, never a single Terraform lifecycle flag.

**In one sentence:** Serverless inverts the virtual machine order, because Terraform provisions a static site and function platform first, and only then do you publish the application packages into the platform that Terraform created.

**If you remember only one thing:** Match the deployment order to the paradigm, because a pipeline that bakes before Terraform for VMs will break completely when you reuse it for containers or serverless.

Figure 1 compares deployment order across VMs, containers, and serverless.

```mermaid
flowchart LR
    subgraph VMs["Virtual machines"]
        A["Packer builds image first"] --> B["Terraform launches VMs from image"]
    end
    subgraph Containers["Containers on AKS"]
        C["Terraform creates cluster first"] --> D["Docker pushes image to ACR"]
        D --> E["Kubernetes deploys pods"]
    end
    subgraph Serverless["Serverless on Azure"]
        F["Terraform creates platform first"] --> G["Publish packages"]
        G --> H["Upload to storage and function app"]
    end
```

*Figure 1: Deployment-order inversion across the three hosting paradigms. Virtual machines bake before Terraform runs, whereas containers and serverless provision the platform with Terraform first and deploy application artifacts afterward.*

> [!info] New to serverless?
> Think of renting a kitchen by the meal instead of owning a restaurant. With virtual machines you leased the whole building, installed the ovens yourself, and cooked in advance. With serverless you pay only when a dish is served, Azure maintains the kitchen, and you supply the recipe as a deployment package that the platform runs on demand.

## 1. Deployment-order inversion across the three paradigms

Theme 5 has now built one application three ways, and the build order changed every time. Mastering Terraform makes the contrast explicit in Ch. 12, because a pipeline author who assumes one fixed order will silently produce the wrong sequence for two of the three paradigms.

For virtual machines, application deployment happens inside the Packer build, before Terraform runs, because Terraform references the finished image when it launches instances. For containers, Terraform provisions the cluster first, and Docker then pushes an image into a registry that already exists. For serverless, the platform abstracts the operating system away entirely, so Terraform again runs first and you deploy a compatible package afterward.

*Table 1: Pipeline ordering and Terraform responsibility by hosting paradigm.*

| Paradigm | First in the pipeline | Deployable artifact | Who deploys it | Terraform's role |
|---|---|---|---|---|
| Virtual machines | Packer image build | Versioned VM image in the gallery | Packer, before Terraform | Launch VMs and VMSS from the image |
| Containers on AKS | Terraform cluster build | Container image in ACR | Docker and Kubernetes tooling, after Terraform | Provision cluster, registry, and identity glue |
| Serverless | Terraform platform build | Static files plus a function zip package | Azure CLI publish steps, after Terraform | Provision storage, plan, and app resources |

Jonas et al. [1] characterize serverless computing by the abstraction of servers entirely from the programmer, paying only for execution rather than idle capacity, and accepting platform-defined limits on execution duration and startup behavior. The deployment-order inversion follows directly from that abstraction: because the platform is a managed resource rather than a machine you configure, Terraform declares the platform and the application package arrives as data placed into it.

> [!question]- Think first: A pipeline reuses the VM ordering ("build artifact, then Terraform") for a Function App. Why does that break, and what is the correct sequence?
> **Solution:** Serverless inverts the VM order: Terraform must create the storage account, plan, and function app first so the targets exist. Only then does Azure CLI publish upload the static files to `$web` and the zip package to the function app.

**Bad:** You copy the VM pipeline to a Function App release, build a zip package first, and then discover that the function app name, storage account, and plan you need for upload do not exist yet.

**Good:** You apply Terraform to create the `$web` container and function app, publish your packages, and upload them into resources whose names came from Terraform outputs.

> [!warning] Production trap
> Deployment order is an architecture property, not a pipeline preference. Encapsulate each paradigm in its own workflow with its own ordering, and never let a shared "build then provision" template decide the sequence for you.

## 2. A static website on the `$web` container

The cheapest production host in Azure is a storage account. Mastering Ch. 12 opens with the arithmetic: a static site on Blob storage costs less than a cent per month at micro-transaction prices, against roughly USD 300 per month for a three-node Kubernetes cluster serving the same bytes. Azure handles load balancing, scaling, and TLS termination for the public endpoint.

Enable the static website feature and Azure creates the magic `$web` container, then routes the account's web endpoint to the index document inside it. The book's frontend is a Blazor WebAssembly publish output, which runs entirely client-side and therefore needs no server rendering tier at all.

```hcl
resource "azurerm_storage_account" "frontend" {
  name                     = "st${var.application_name}${var.environment_name}${random_string.main.result}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}

resource "azurerm_storage_account_static_website" "frontend" {
  storage_account_id = azurerm_storage_account.frontend.id
  index_document     = "index.html"
  error_404_document = "404.html"
}
```

In `azurerm ~> 4.0`, static website settings live in the standalone `azurerm_storage_account_static_website` resource using `storage_account_id`, replacing the deprecated inline `static_website` block on `azurerm_storage_account`. Storage account names are globally unique, so the book appends a `random_string` suffix to the application and environment prefix. That suffix is not vanity: two teams that both choose `stappprod` will collide at apply time because Azure reserves the name worldwide before Terraform can report a friendly error.

> [!question]- Think first: You migrate a static site config from `azurerm ~> 3.x` to `azurerm ~> 4.0`. Which resource replaces the inline `static_website` block, and which attribute links it to the account?
> **Solution:** Use the standalone `azurerm_storage_account_static_website` resource with `storage_account_id = azurerm_storage_account.frontend.id` (plus `index_document` and `error_404_document`). The `random_string` suffix on the account name keeps the globally unique storage name from colliding.

Deployment then hinges on one unglamorous detail: you upload unzipped files, never the archive. The publish step produces loose HTML, JavaScript, and CSS files, the pipeline zips them only to move the bundle between jobs, and the deploy job must unzip before it uploads into `$web`.

```bash
dotnet publish ./frontend --output ./publish
zip -r ../deployment.zip ./
mkdir -p ./upload-staging
unzip ./deployment.zip -d ./upload-staging
az storage blob upload-batch \
  --source ./upload-staging/wwwroot \
  --destination '$web' \
  --account-name "<frontend storage account name>"
```

> [!warning] Exam trap
> Uploading the zip itself into `$web` is the classic serverless trap from Mastering Ch. 12. The website then serves one archive file instead of a site. Unzip first, upload the extracted folder with `az storage blob upload-batch`, and keep the zip step only as an inter-job transport format.

## 3. Service plans choose your cost and latency ceiling

Function apps and web apps do not run on bare metal you rent. They run on an App Service plan declared as `azurerm_service_plan`, and that one SKU decision controls cold starts, execution limits, private networking, and whether you pay per execution or reserve capacity.

Mastering Ch. 12 contrasts the two families directly. The Consumption plan uses SKU `Y1`, charges nothing when idle, scales to zero, and caps each execution at ten minutes. The Premium plans use SKUs `EP1`, `EP2`, and `EP3`, reserve always-warm capacity, raise the execution cap to sixty minutes, and unlock virtual network integration plus explicit CPU and memory choices.

*Table 2: Consumption versus Premium App Service plans.*

| Dimension | Consumption `Y1` | Premium `EP1` to `EP3` |
|---|---|---|
| Cost model | Pay per execution and memory-seconds, nothing at idle | Reserved capacity with sunk monthly cost |
| Cold starts | Likely after idle periods, because instances scale to zero | Pre-warmed instances remove most cold-start latency |
| Execution ceiling | 10 minutes per invocation | Up to 60 minutes per invocation |
| Sizing control | Platform chooses the host; you do not pick CPU or memory | You select hardware tier per SKU |
| Virtual network integration | Not available for private networking | Supported for private endpoints and VNet routes |
| Best fit | Development, test, and spiky low-volume workloads | Production workloads with latency or networking requirements |

```hcl
resource "azurerm_service_plan" "functions" {
  name                = "asp-${var.application_name}-${var.environment_name}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  os_type             = "Linux"
  sku_name            = "EP1"

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}
```

Cold starts deserve a sentence of their own, because they convert a pricing footnote into a user-visible latency. A Consumption function that has sat idle must boot a runtime before your code executes, so the first request after a quiet period pays that startup cost in response time. Premium plans keep instances warm, which is why the book recommends Premium for production even though Consumption is cheaper for experiments.

The expected request latency of a serverless function is a mixture of cold and warm execution paths:

$$\mathbb{E}[L] = \pi_{c}\,L_{c} + (1 - \pi_{c})\,L_{w}$$

where $\mathbb{E}[L]$ is the expected request latency, $\pi_{c} \in [0,1]$ is the probability that a request arrives at an instance requiring cold initialization, $L_{c}$ is cold-start plus execution latency, and $L_{w}$ is warm execution latency. Premium plans reduce $\pi_{c}$ through pre-warmed instances, while execution-ceiling constraints such as the ten-minute Consumption cap are hard bounds rather than statistical trade-offs [1].

> [!tip] Expert corner
> Choose the plan by your strictest constraint, not by average traffic. If any invocation must run longer than ten minutes, must reach a private virtual network, or must answer without a cold start, Consumption fails that constraint on day one regardless of how cheap it looks in a demo.

## 4. Function apps on Linux and Windows plans

A function app is the deployable unit that runs your functions, and it comes in Linux and Windows varieties whose names must match the plan. Set `os_type = "Linux"` on the plan and declare `azurerm_linux_function_app`, or set `os_type = "Windows"` and declare `azurerm_windows_function_app`. Cross the pairing and the apply fails, because the plan and the app disagree about the operating system underneath the abstraction.

```hcl
resource "azurerm_linux_function_app" "main" {
  name                       = "func-${var.application_name}-${var.environment_name}"
  resource_group_name        = azurerm_resource_group.main.name
  location                   = azurerm_resource_group.main.location
  service_plan_id            = azurerm_service_plan.functions.id
  storage_account_name       = azurerm_storage_account.function.name
  storage_account_access_key = azurerm_storage_account.function.primary_access_key

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.function.id]
  }

  site_config {
    application_stack {
      dotnet_version = "8.0"
    }

    cors {
      allowed_origins     = ["https://portal.azure.com"]
      support_credentials = true
    }
  }

  app_settings = {
    SCM_DO_BUILD_DURING_DEPLOYMENT = "false"
    WEBSITE_RUN_FROM_PACKAGE       = "1"
  }

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}
```

Two app settings carry the deployment model. `SCM_DO_BUILD_DURING_DEPLOYMENT = "false"` tells Azure not to rebuild your package on its side, and `WEBSITE_RUN_FROM_PACKAGE = "1"` tells the host to run your prebuilt zip package instead of unpacking source. Together they make the pipeline artifact authoritative, which is exactly the build-once discipline from Theme 1.

Give the function app its own dedicated storage account. Sharing the frontend account is technically possible, but the book recommends a separate account because the function host stores its own runtime state there, and separation costs nothing when an empty storage account bills only for what it stores.

```hcl
resource "azurerm_storage_account" "function" {
  name                     = "stfunc${var.application_name}${var.environment_name}${random_string.main.result}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}
```

> [!question]- Think first: Your zip package is prebuilt by CI, yet the function app still compiles on deploy. Which two `app_settings` establish run-from-package behavior?
> **Solution:** Set `SCM_DO_BUILD_DURING_DEPLOYMENT = "false"` so Azure does not rebuild your package, and `WEBSITE_RUN_FROM_PACKAGE = "1"` so the host runs the prebuilt zip artifact instead of unpacking source.

Refactoring is the hidden tax of this paradigm. Mastering Ch. 12 rewrites ASP.NET controllers, with their verb attributes and `IActionResult` returns, into Azure Functions classes with a `FunctionName` attribute, an `HttpTrigger` parameter carrying the verb, and non-static classes for dependency injection. VMs and containers preserved the application model, while serverless improves operations and charges you in application restructuring.

> [!info] New to function apps?
> The function app is the restaurant from the opening analogy, and each individual function is one dish on its menu. The service plan is the kitchen size you rented, the storage account is the pantry where the host keeps its working supplies, and your zip package is the recipe bundle the kitchen executes per order.

## 5. Key Vault references need a matching RBAC grant

Secrets reach a function app in two very different ways. The easy way writes connection strings into `app_settings`, which lands them in Terraform state and in the app configuration where anyone with read access can see them. The correct way stores the value in Azure Key Vault and writes only a reference into `app_settings`, using the `@Microsoft.KeyVault(...)` syntax that the platform resolves at runtime.

```hcl
app_settings = {
  QUEUE_CONNECTION_STRING = "@Microsoft.KeyVault(VaultName=${azurerm_key_vault.main.name};SecretName=${azurerm_key_vault_secret.queue_connection_string.name})"
}
```

Syntax alone does nothing. The function app must present an identity that Key Vault trusts, so attach the user-assigned identity shown in the previous section and grant it `Key Vault Secrets User` on the vault. Without that role assignment, the reference resolves to an authorization failure at runtime, even though `terraform validate` and `apply` both succeed.

```hcl
resource "azurerm_role_assignment" "function_keyvault" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.function.principal_id
}
```

This reference pattern is the direct antidote to the hard-coded-secret smell that Rahman et al. [2] identify as one of the most damaging recurring IaC defects. Writing only a Key Vault reference into `app_settings` keeps credential material out of Terraform state, source control, and the app configuration surface, while the managed identity grant makes access auditable and revocable.

**Bad:** You set the `@Microsoft.KeyVault(...)` reference, skip the role assignment, and debug a healthy-looking deployment whose functions fail on their first secret read.

**Good:** You attach the identity, grant `Key Vault Secrets User`, and prove the resolution path with a deployed secret before you call the release done.

Deployment of the backend package then mirrors the frontend order in reverse packaging. The same publish output is zipped, but this time the zip itself is the artifact, because `WEBSITE_RUN_FROM_PACKAGE` expects a package.

```bash
az functionapp deployment source config-zip \
  --resource-group "<resource group name>" \
  --name "<function app name>" \
  --src ./deployment.zip
```

## 6. Web apps and deployment slots for instant swap

Not every workload fits a function model. A long-running web application belongs in `azurerm_linux_web_app` on the same service plan family, and App Service adds a release mechanism that virtual machines never had: deployment slots.

A slot is a complete second instance of your app configuration, with its own hostname, settings, and content, living beside production. You deploy the new version into the staging slot, test it under its slot hostname, and then swap slots so production traffic moves to the tested version in one operation. Swapping back is the same operation in reverse, which makes rollback a traffic decision instead of a redeployment.

```hcl
resource "azurerm_linux_web_app" "main" {
  name                = "app-${var.application_name}-${var.environment_name}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  service_plan_id     = azurerm_service_plan.functions.id

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.function.id]
  }

  site_config {
    application_stack {
      dotnet_version = "8.0"
    }
  }

  app_settings = {
    WEBSITE_RUN_FROM_PACKAGE = "1"
  }

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}

resource "azurerm_linux_web_app_slot" "staging" {
  app_service_id = azurerm_linux_web_app.main.id
  name           = "staging"

  site_config {
    application_stack {
      dotnet_version = "8.0"
    }
  }
}
```

Figure 2 shows blue-green traffic movement through App Service deployment slots.

```mermaid
flowchart LR
    Dev["Pipeline deploys new version"] --> Staging["Staging slot (own hostname + settings)"]
    Staging --> Verify["Warm up and test via slot hostname"]
    Verify -->|"checks pass"| Swap["Atomic slot swap"]
    Swap --> Prod["Production slot serves tested version"]
    Prod -->|"regression detected"| Rollback["Swap back to prior version"]
    Rollback --> Prod
```

*Figure 2: Blue-green release through App Service deployment slots. Traffic moves between two fully instantiated slot environments through an atomic swap, and rollback re-executes the same swap in reverse.*

> [!question]- Think first: You want to deploy into a `staging` slot and swap it with production for zero-downtime rollback. Which Azure App Service plan requirement gates deployment slots?
> **Solution:** Deployment slots are available only on Standard (`S1`), Premium, and higher App Service plans, not on Basic (`B1`) or Free tiers. Verify the plan SKU supports slots before designing a release around a swap.

Slots are plan-gated, so verify that your chosen SKU supports them before you design a release around a swap. The mechanism matters more than the resource name, because it gives you blue-green deployment as a platform feature rather than as two fleets and a routing script you maintain yourself.

> [!tip] Expert corner
> Test through the slot hostname exactly as users will experience production, including its app settings and connection strings. A slot swap promotes configuration together with code, so a staging-only setting that leaks into production settings is a release defect, not a platform quirk.

## 7. Zero downtime needs more than `create_before_destroy`

Brikman Ch. 5 and Morris Ch. 20 converge on one warning: zero downtime is a deployment strategy, not a Terraform flag. `create_before_destroy` is one building block inside that strategy, and used alone it buys you almost nothing.

The default replacement order deletes the old resource before creating its replacement, which guarantees a gap whenever names, ports, or capacity cannot be shared. Setting `lifecycle { create_before_destroy = true }` reverses that order, so the new resource exists before the old one is removed. That reversal helps only when three companion pieces also hold.

1. **A content-derived identity forces replacement.** The new launch configuration, image version, or slot content must surface as a changed name or attribute, or Terraform sees no reason to replace anything. Brikman's ASG pattern wires the fleet name to the launch configuration name for exactly this reason.
2. **Health gates completion.** Terraform must wait until enough new instances pass load balancer probes before it destroys the old fleet, as `min_elb_capacity` did for ASGs and as VMSS health probes do in Section 4 of the previous note.
3. **Capacity must hold both versions at once.** Blue-green and create-first patterns need room, budget, and quota for the overlap window, or the create half fails before the destroy half can help.

The overlap condition can be stated as a feasibility predicate:

$$C_{\text{quota}} \ge C_{\text{old}} + C_{\text{new}} \quad \wedge \quad \mathrm{Ready}(C_{\text{new}}) \quad \wedge \quad \Delta_{\text{identity}} \neq \varnothing$$

where $C_{\text{quota}}$ is the regional or subscription capacity available to the resource, $C_{\text{old}}$ and $C_{\text{new}}$ are the instance counts of the incumbent and replacement fleets, $\mathrm{Ready}(C_{\text{new}})$ is the health predicate over the replacement fleet, and $\Delta_{\text{identity}}$ is the content-derived attribute change that triggers replacement. If any conjunct fails, the replacement cannot be zero-downtime regardless of lifecycle settings.

*Table 3: Release strategies and Terraform's honest role in each.*

| Strategy | Mechanism | Traffic handling | Terraform's honest role |
|---|---|---|---|
| Rolling upgrade | Replace instances incrementally inside one fleet | Health-checked members serve throughout | Trigger the model change; the platform executes batches |
| Blue-green | Run a full second fleet or slot beside production | Switch all traffic at once after checks pass | Provision both sides; the platform or router performs the switch |
| Canary release | Send a small share of traffic to the new version first | Compare canary metrics against control, then widen or abort | Provision canary and control; analysis lives outside Terraform |
| `create_before_destroy` alone | Create the replacement before deleting the old resource | Depends entirely on surrounding routing and health logic | One lifecycle flag, never a complete strategy |

Brikman is blunt about the boundary: you cannot implement blue-green traffic shifting natively in Terraform. You provision the two fleets and the switch points, and then Azure features such as App Service slot swaps, Application Gateway listener rules, Azure Front Door routing, VMSS rolling upgrades, or AKS rollouts perform the shift. Hand-rolled scripts that flip routing by hand are the brittle alternative the platform features exist to replace.

> [!warning] Production trap
> A `create_before_destroy` loop can also deadlock your plan. If resource A must be created before resource B is destroyed, while B must be created before A is destroyed, Terraform reports a dependency cycle. Break the cycle by splitting resources or shortening the chain, and treat the cycle as a design signal rather than a nuisance to suppress.

## 8. Expand and contract makes live change safe

The hardest releases change data, not just code. Morris Ch. 20 gives the mandatory pattern for those releases: **Expand and Contract**, in three phases that you must never compress into one big-bang replacement.

Figure 3 traces the Expand and Contract migration lifecycle.

```mermaid
flowchart LR
    Expand["1. Expand: add new structure and dual-write"] --> Migrate["2. Migrate: shift traffic and readers with rollback available"]
    Migrate --> Contract["3. Contract: remove old structure after proof"]
    Expand -->|"v1 and v2 coexist"| Migrate
    Migrate -->|"metrics confirm zero dependency"| Contract
```

*Figure 3: The Expand and Contract migration lifecycle. Compatibility is introduced before traffic moves, migration proves correctness under live traffic, and contraction removes the legacy structure only after dependency metrics reach zero.*

1. **Expand.** Add the new alongside the old, such as a new column, table, subnet, endpoint, or fleet, and dual-write or dual-route so both versions coexist compatibly.
2. **Migrate.** Move traffic, readers, and writers gradually from old to new while you monitor error rates, latency, and data consistency, with rollback still available because the old path still works.
3. **Contract.** Remove the old structure only after metrics prove that nothing depends on it anymore.

Apply the same three phases to a database schema migration, a subnet move for a virtual network, an Application Gateway listener change, or a storage account replacement. In every case the expand phase creates compatibility, the migrate phase proves it under real traffic, and the contract phase deletes the scaffolding.

*Table 4: Expand and Contract phases applied to common Azure changes.*

| Change | Expand | Migrate | Contract |
|---|---|---|---|
| Database column rename | Add the new column and dual-write both | Backfill, switch readers, verify checksums | Drop the old column in a later release |
| Subnet migration for VMs | Create the new subnet and peer routes | Move instances in batches behind health checks | Remove the old subnet and stale rules |
| App Service slot promotion | Deploy to the staging slot beside production | Swap slots after slot-hostname verification | Retire the previous slot content on the next release |

Two Morris rules govern the whole pattern. **Separate software and data changes**, so one risky transition happens at a time, because incompatible v1 and v2 data formats forbid rolling and canary releases until expand-and-contract restores compatibility. And **segregate data infrastructure** into its own stack and lifecycle, so a compute release can never plan its way into a database destroy. Hummer et al. [3] show why this discipline matters for convergent IaC: repeated applies only reach a stable fixed point when state transitions are idempotent, and a partial data migration violates that property until the old and new structures are reconciled.

**Bad:** You rename a database column, deploy code that only reads the new name, and roll instances fleet-wide in one apply.

**Good:** You expand with a new column and dual-writes, migrate readers after backfill verification, and contract by dropping the old column in a separate reviewed release.

Feature hiding extends the same logic to application behavior. Deploy the new code path dark, behind a flag or an unrouted slot, prove it with synthetic traffic, and only then expose it to users. Morris calls the unused-but-live stage dark launching, and it pairs naturally with canary analysis when you widen exposure. Beetz and Harrer [4] observe that GitOps-style pipelines achieve their safety through exactly this separation of declared desired state from automated, observable convergence, which slot swaps and expand-contract releases preserve at the platform layer.

## 9. When not to use Terraform

Hafner Ch. 10 closes the compute arc with a boundary list, and Theme 5 is the right place to honor it. Terraform excels at declarative cloud resources with provider APIs. It degrades rapidly when you force it into imperative jobs that other tools already own.

*Table 5: Jobs better served outside Terraform.*

| Job | Use this instead | Why Terraform loses |
|---|---|---|
| Deploy onto Kubernetes | kubectl, Helm, or Argo CD | Manifests are YAML-native, and Terraform-on-Kubernetes stacks an abstraction on an abstraction |
| Build container images | CI builds with Docker, then push to ACR | Image builds are slow, application-coupled steps that belong in the app pipeline |
| Build machine images | Packer publishing to the gallery | Baking is templating, and Terraform should only launch the finished image |
| Roll out application versions progressively | AKS rollouts, slot swaps, or progressive delivery tooling | Traffic weights and canary analysis are runtime concerns, not plan concerns |
| Converge guest operating systems | Ansible from CI or cloud-init at boot | Configuration management and boot-time data are not provider resources |

The positive half of the boundary matters just as much. Terraform for cluster infrastructure is excellent, exactly as Hafner endorses for platform engineers. Terraform for the service plan, storage account, identity assignment, and slot that your release pipeline then uses is also excellent. The failure mode is never the tool choice in isolation, because it is the refusal to hand each job to the tool that models it natively.

> [!info] New to tool boundaries?
> A useful test takes ten seconds: ask whether a competent operator would describe the job as a noun or a verb. Terraform declares nouns, the resources that should exist. When your sentence turns into a sequence of imperative steps, restarts, and traffic manipulations, you have crossed into configuration, templating, or orchestration territory.

## Key takeaways

- Deployment order inverts by paradigm: VMs bake before Terraform, while containers and serverless provision with Terraform first and deploy packages afterward.
- A static website lives in the `$web` container of a storage account with `azurerm_storage_account_static_website` (`storage_account_id`), a globally unique suffixed name, and unzipped files uploaded with `az storage blob upload-batch`.
- Choose `azurerm_service_plan` by constraint: Consumption `Y1` scales to zero with cold starts and a ten-minute cap, while Premium `EP1` to `EP3` stays warm, allows sixty minutes, and supports virtual network integration.
- Pair `os_type` on the plan with the matching `azurerm_linux_function_app` or `azurerm_windows_function_app`, and give every function app a dedicated storage account.
- Reference secrets with `@Microsoft.KeyVault(VaultName=...;SecretName=...)` and grant the function's user-assigned identity `Key Vault Secrets User`, because the syntax without RBAC resolves to nothing.
- Use `azurerm_linux_web_app` deployment slots for blue-green release and rollback, after verifying that your plan SKU supports slots.
- Never treat `create_before_destroy` as a zero-downtime strategy by itself, because you also need content-driven replacement, health gating, and double capacity during the overlap.
- Choose rolling upgrades for in-fleet replacement, blue-green through slots or gateway routing for full-traffic switches, and canary releases when metrics must judge the new version.
- Make every data-bearing change with Expand and Contract, and separate software changes from data changes so incompatible formats never meet a rolling fleet.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/7** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Your release pipeline builds the function zip, then runs Terraform to create the function app. Why does the upload target not exist, and how should the order differ from the VM pipeline?

> [!success]- Show solution
> Serverless inverts the VM order: Terraform must apply first to create the service plan, storage account, and function app, then the pipeline uploads the package into those resources. VMs are the opposite because Packer bakes the artifact before Terraform launches instances from it.

### Question 2

The static site deploys cleanly, but visiting the web endpoint downloads a single file instead of rendering the page. What did the deploy step do wrong, and what is the fix?

> [!success]- Show solution
> The pipeline uploaded the zip archive itself into `$web`. Unzip the publish output first and run `az storage blob upload-batch --destination '$web'` over the extracted files, keeping the zip only as transport between CI jobs.

### Question 3

A function processes a twelve-minute report against a private database. Which plan family satisfies both constraints, and why does Consumption `Y1` fail?

> [!success]- Show solution
> Premium `EP1` to `EP3` supports up to sixty-minute executions and virtual network integration for private endpoints. Consumption `Y1` caps execution at ten minutes, lacks VNet integration, and risks cold starts after scaling to zero.

### Question 4

Apply succeeds with an `@Microsoft.KeyVault(...)` app setting, but the function fails at runtime reading the queue connection string. What is missing?

> [!success]- Show solution
> The RBAC grant. Attach the function app's user-assigned managed identity and assign it `Key Vault Secrets User` on the vault, because the reference syntax resolves only when the identity is authorized.

### Question 5

You deploy a `staging` slot on an App Service plan with `sku_name = "B1"` and creation fails or slots are unavailable. Why must the plan change, and which SKU tier is the baseline?

> [!success]- Show solution
> Azure App Service deployment slots require the Standard (`S1`) plan or higher (Premium), not Basic (`B1`) or Free. Move the plan to `S1` or higher before designing a slot swap release.

### Question 6

A release sets `lifecycle { create_before_destroy = true }` on a VM fleet and still causes downtime. Name the three companion pieces from Brikman Ch. 5 that zero downtime requires.

> [!success]- Show solution
> A content-derived name or attribute so Terraform has a reason to replace the resource, health gating that waits for new instances to pass probes before destroying the old, and enough capacity/quota to run both versions during the overlap window.

### Question 7

You must rename a database column in production without downtime. Describe Expand and Contract and the Morris rule about mixing software and data changes.

> [!success]- Show solution
> Expand by adding the new column and dual-writing both; migrate readers after backfill and checksum verification while rollback stays available; contract by dropping the old column in a later reviewed release. Separate software and data changes, because incompatible v1/v2 formats forbid rolling or canary deployments until compatibility exists.

## References

1. E. Jonas et al. (2019). *Cloud Programming Simplified: A Berkeley View on Serverless Computing.* UC Berkeley Technical Report / arXiv:1902.03383. DOI: https://doi.org/10.48550/arXiv.1902.03383
2. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). DOI: https://doi.org/10.1109/ICSE.2019.00033
3. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). DOI: https://doi.org/10.1007/978-3-642-45065-5_19
4. F. Beetz and S. Harrer (2021). *GitOps: The Evolution of DevOps?* IEEE Software. DOI: https://doi.org/10.1109/MS.2021.3119106

**Next chapter:** Continue with [[DevOps/Terraform/05_Azure_Workloads_And_Compute/05_Azure_AzAPI_Verified_Modules_And_Hybrid_Provider_Patterns|05 — Azure AzAPI 2.x, Azure Verified Modules (AVM), and hybrid provider patterns]] to close provider coverage gaps while keeping one clear state owner per Azure resource.
