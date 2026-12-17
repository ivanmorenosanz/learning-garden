---
tags:
  - azure
  - az-104
  - foundations
  - governance
  - arm
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 02.01–02.02
  - https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-setup/start
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview
  - https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview
---

# 01 — Azure hierarchy, regions and Resource Manager

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 1 — Foundations|Foundations]]

**In one sentence:** Azure organises everything as a tree — **tenant → management groups → subscriptions → resource groups → resources** — and deploys those resources into **regions** made of **availability zones**.

If you remember only one thing: **scope is everything**. Every RBAC assignment, policy, lock, budget and deployment happens at a point in that tree, and inherits downward.

## Why the hierarchy exists

| Layer | Solves | Question it answers |
|---|---|---|
| Tenant (Microsoft Entra ID) | Identity boundary | *Who are the people and apps?* |
| Management group | Governance at scale | *Which policy/RBAC applies to many subscriptions?* |
| Subscription | Billing + quota + isolation | *Who pays, and how much can we consume?* |
| Resource group | Lifecycle + grouping | *What is deployed, managed and deleted together?* |
| Resource | The actual thing | *What did we create?* |

```mermaid
flowchart TD
  T["Microsoft Entra tenant<br/>(identity)"] --> MG["Management groups<br/>(governance)"]
  MG --> S1["Subscription: Production"]
  MG --> S2["Subscription: Non-production"]
  S1 --> RG1["rg-web-prod"]
  S1 --> RG2["rg-data-prod"]
  RG1 --> R1["App Service"]
  RG1 --> R2["SQL Database"]
  RG2 --> R3["Storage account"]
  RG2 --> R4["Virtual machine"]
```

> [!info] New to Azure?
> Think of a **management group as a folder**, a **subscription as a credit card + quota**, and a **resource group as a project box**. You can move a project box between credit cards, but everything inside moves with it.

## 1. Tenant and directory

A **tenant** is a dedicated instance of **Microsoft Entra ID**. It holds users, groups, app registrations and devices.

- Created automatically when you sign up for Azure/Microsoft 365.
- Identified by a **tenant ID (GUID)** and an initial domain such as `contoso.onmicrosoft.com`.
- You can add **custom domains** (`contoso.com`) after verifying DNS.
- One tenant can be linked to **many subscriptions**; a subscription trusts exactly one tenant at a time.

**Tenant ≠ subscription.** A tenant can have zero subscriptions (licence-only Microsoft 365 customer) or dozens.

## 2. Management groups

Management groups group **subscriptions** (and other management groups) for governance.

| Fact | Value / rule |
|---|---|
| Maximum depth | 6 levels below the tenant root group |
| Parent | Each management group has exactly one parent |
| Default | Every tenant has one **Tenant Root Group** |
| Limits | 10,000 management groups per directory |
| What inherits | Azure Policy, RBAC, budget (some), locks |
| What does *not* inherit | Resource groups and resources do not live in management groups |

Typical layout:

```
Tenant Root Group
├── Platform
│   ├── Connectivity subscription
│   ├── Identity subscription
│   └── Management subscription
├── Landing Zones
│   ├── Prod
│   └── NonProd
└── Sandbox
```

**Why it matters:** assign `Reader` once at `Landing Zones` and every subscription below inherits it. Assign a "allowed locations" policy at `Prod` and it cannot be bypassed by subscription owners.

> [!warning] Exam trap
> A management group is **not** a resource container. You cannot put a storage account directly in a management group. Resources always live in a resource group inside a subscription.

## 3. Subscriptions

A subscription is both a **billing boundary** and a **scale/quota boundary**.

| Aspect | Detail |
|---|---|
| Billing | Pay-as-you-go, Enterprise Agreement (EA), Microsoft Customer Agreement (MCA), CSP, free/trial |
| Isolation | Resource quotas and service limits apply per subscription/region |
| Identity | Trusts one Entra tenant |
| Management | Can be moved between management groups |
| Access | RBAC assignments at subscription scope inherit to all RGs/resources |

Common reasons to use multiple subscriptions:

- **Environment separation** — prod vs non-prod, separate cost and blast radius.
- **Departmental billing** — chargeback/showback.
- **Quotas** — large workloads hit per-subscription limits.
- **Regulatory boundary** — data residency or sovereign requirements.
- **Dev/Test pricing** — separate subscription with discounted rates.

> [!tip] Expert corner — subscription is not a security boundary by itself
> Two subscriptions in the same tenant can be peered, can share a Log Analytics workspace, and can be administered by the same people. If you need a hard isolation boundary, combine separate subscriptions with separate tenants, conditional access, and network controls.

## 4. Resource groups

A resource group is a **logical container with a lifecycle**.

- Every resource must be in exactly **one** resource group.
- Resource groups **cannot be nested**.
- Deleting a resource group deletes **every resource inside it**.
- The resource group has a **location** (e.g. `West Europe`) — this stores *metadata* about the deployment, not the resources themselves. A resource group in `West Europe` can hold a VM in `Japan East`.
- Resources can be moved between resource groups/subscriptions, but not every resource type supports move, and dependencies matter.
- A resource group can contain resources from **multiple regions**.

**Design rule:** group resources by **shared lifecycle**, not by type. A web app, its database and its storage account usually belong together because they are deployed, backed up and deleted together.

Bad:

```
rg-all-storage      ← every storage account in the company
rg-all-vms
```

Good:

```
rg-shop-prod        ← app + db + storage + insights for the shop
rg-shop-dev
rg-platform-network ← shared hub network
```

## 5. Resources and resource IDs

Every resource has a **resource ID**:

```
/subscriptions/<subscription-id>/resourceGroups/<rg-name>/providers/<namespace>/<type>/<name>
```

Example:

```
/subscriptions/00000000-1111-2222-3333-444444444444/resourceGroups/rg-shop-prod/providers/Microsoft.Storage/storageAccounts/stshopprod001
```

- `Microsoft.Storage` is the **resource provider** (a service).
- `storageAccounts` is the **resource type**.
- The provider must be **registered** in the subscription before you can create that resource type (`az provider register --namespace Microsoft.Storage`). Most are registered automatically by the portal.

## 6. Regions, geographies and region pairs

A **region** is a set of datacentres in a geographic area, connected by a low-latency network.

| Concept | Meaning |
|---|---|
| Geography | e.g. Europe, United States, Asia Pacific — data residency boundary |
| Region | e.g. `West Europe`, `East US 2`, `Southeast Asia` |
| Region pair | Two regions in the same geography, at least ~300 miles apart, used by GRS and platform updates |
| Availability zone | Physically separate datacentre group inside a region |
| Edge zone | Azure extension close to users (latency-sensitive workloads) |
| Sovereign cloud | Separate instance (Azure Government, Azure China) |

Examples of pairs: `West Europe` ↔ `North Europe`, `East US` ↔ `West US`, `Southeast Asia` ↔ `East Asia`.

**Choosing a region** — weigh:

1. **Latency** to users and to on-premises.
2. **Service availability** — not every service/SKU/VM size exists in every region.
3. **Data residency and compliance**.
4. **Cost** — prices differ by region.
5. **Region pair / zone support** for resilience.
6. **Capacity** — popular VM sizes can be constrained.

## 7. Availability zones

An availability zone is a **physically separate group of datacentres** within a region — separate power, cooling and network.

- Most zone-enabled regions have **three** zones.
- Zones are **not** the same as fault domains in an availability set.
- **Zonal** deployment = you pin a resource to one zone (e.g. VM in zone 1).
- **Zone-redundant** deployment = the service replicates across zones automatically (e.g. zone-redundant storage, Standard Load Balancer, App Gateway v2).

| Deployment | SLA (typical) | Failure tolerated |
|---|---|---|
| Single VM, Premium SSD | 99.9% | Disk/host failure |
| Availability set (2+ VMs) | 99.95% | Rack + host update |
| Availability zones (2+ VMs) | 99.99% | Datacentre failure |
| Multi-region active/active | Higher, design-dependent | Region failure |

> [!warning] Exam trap
> Availability zones protect against a **datacentre** failure. Availability sets protect against **rack and host maintenance** inside one datacentre. They solve different problems and are configured differently.

## 8. Azure Resource Manager (ARM)

ARM is the **control plane** for Azure. Every portal click, CLI command, PowerShell cmdlet and SDK call ends up as an ARM request.

What ARM gives you:

| Capability | What it means |
|---|---|
| Declarative deployment | Describe the end state; ARM works out the calls |
| Idempotency | Re-deploying the same template does not duplicate resources |
| Orchestration | Creates independent resources in parallel, respects dependencies |
| Consistent API | Portal, CLI, PowerShell, SDK, REST all use the same model |
| Governance | RBAC, policy, locks and tags attach to ARM resources |
| Grouping | Deploy, tag, monitor and delete by resource group |
| Templates | Repeatable infrastructure as code (see [[02_ARM_Bicep_And_Tools\|note 02]]) |

**Control plane vs data plane:**

- **Control plane** = managing the resource (`create VM`, `list storage accounts`). Uses ARM and `*.management.azure.com`.
- **Data plane** = using the resource (`read a blob`, `query a database`). Uses the service endpoint and separate data permissions.

This is why a **Reader** on a storage account can see it in the portal but cannot read blob data, and why `Storage Blob Data Reader` exists.

## Worked example — build a small hierarchy

Portal: **Management groups** → create `Platform` and `LandingZones`; move subscriptions; then **Resource groups** → create `rg-shop-prod`.

CLI equivalent:

```bash
# Pick the right subscription first
az account list --output table
az account set --subscription "Production"

# Resource group (location stores metadata only)
az group create --name rg-shop-prod --location westeurope

# Management group (requires tenant-level permissions)
az account management-group create --name "landing-zones" --display-name "Landing Zones"

# Move a subscription under it
az account management-group subscription add \
  --name "landing-zones" \
  --subscription "<subscription-id>"
```

PowerShell equivalent:

```powershell
Connect-AzAccount
Set-AzContext -Subscription "Production"
New-AzResourceGroup -Name rg-shop-prod -Location westeurope
```

## Design checklist

- [ ] One tenant, or a documented multi-tenant reason.
- [ ] Management group tree reflects **governance**, not the org chart.
- [ ] Subscription split by environment and/or business unit, with a clear owner.
- [ ] Resource groups named by **workload + environment**, not by resource type.
- [ ] Every resource has `owner`, `environment`, `costCenter`, `workload` tags.
- [ ] Primary region chosen for latency, service availability and compliance.
- [ ] Secondary region and zone strategy documented.
- [ ] Naming convention follows CAF abbreviations (e.g. `st`, `vm`, `vnet`, `rg`, `asp`).

## Exam traps

| Statement | Reality |
|---|---|
| "A resource group's location is where its resources run." | False. It is metadata location only. |
| "Deleting a resource group keeps the resources." | False. It deletes everything inside. |
| "A resource can be in two resource groups." | False. Exactly one. |
| "Management groups contain resources." | False. They contain subscriptions and other management groups. |
| "Moving a resource to another region is the same as moving a resource group." | False. Cross-region move requires recreate/backup or a move feature for specific services. |
| "Each subscription needs its own tenant." | False. Many subscriptions can trust one tenant. |
| "Availability zones are the same as fault domains." | False. Zones are datacentre-level; fault domains are rack-level inside a datacentre. |

## Exercises

### Exercise 1 — Design the hierarchy
Contoso has 400 developers, three environments (dev/test/prod), two regions (West Europe primary, North Europe DR), and a central platform team that manages connectivity and identity. Design a management group and subscription layout. Justify each level.

> [!success]- Solution
> ```
> Tenant Root
> ├── Platform                 (policy: platform baseline, RBAC: central IT)
> │   ├── Connectivity         (hub VNets, firewalls, ExpressRoute)
> │   ├── Identity             (domain controllers, Entra Connect)
> │   └── Management           (Log Analytics, Automation, Backup)
> ├── LandingZones
> │   ├── Prod                 (deny public IPs, allowed locations = WEU/NEU)
> │   │   ├── Shop-Prod
> │   │   └── ERP-Prod
> │   └── NonProd
> │       ├── Shop-Dev
> │       └── Shop-Test
> └── Sandbox                  (budget caps, no hybrid connectivity)
> ```
> Rationale: platform subscriptions are governed centrally; prod and non-prod get different policy assignments; each workload gets its own subscription only if it needs separate quota/billing/security — otherwise resource groups inside a shared subscription are enough. Two regions support GRS/ASR; zones handle intra-region failure.

### Exercise 2 — Find the scope
A user has `Contributor` on `rg-shop-prod`. Can they create a storage account in `rg-shop-dev`? Can they assign `Reader` to a colleague on `rg-shop-prod`?

> [!success]- Solution
> No to both. `Contributor` is scoped to `rg-shop-prod` only, and Contributor **cannot manage access** (that requires `Owner` or `User Access Administrator`). They can create any resource inside `rg-shop-prod`, but not grant permissions.

### Exercise 3 — Pick a region
A latency-sensitive trading app serves London users, must keep data in the UK, and needs three availability zones. Which region and why? What if the service is unavailable there?

> [!success]- Solution
> `UK South` (London) is the natural primary: low latency, UK data residency, zone-redundant services. Pair with `UK West` for geo-redundancy/DR. If a required VM size or service is unavailable in UK South, check `UK West` or a nearby geography that still meets residency (e.g. `North Europe` only if the data-residency policy allows it).

## References

- [Azure setup and governance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-setup/start)
- [Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Regions and availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Azure naming conventions (CAF)](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Azure subscription limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
