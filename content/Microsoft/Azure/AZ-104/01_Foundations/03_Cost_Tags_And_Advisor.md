---
tags: [azure, az-104, foundations, cost, tags, advisor]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 08.01–08.07
  - https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources
  - https://learn.microsoft.com/en-us/azure/advisor/advisor-overview
---

# 03 — Cost management, tags and Azure Advisor

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 1 — Foundations|Foundations]]

**In one sentence:** Azure is consumption-priced, so cost control is a design activity — pick the right pricing model, make spend visible with **tags and budgets**, and remove waste that **Advisor** finds.

## 1. What you actually pay for

Every Azure bill is a sum of meters. The big ones:

| Category | Examples | Cost behaviour |
|---|---|---|
| Compute | VM vCPU/RAM per second, App Service plan, AKS nodes | Runs while allocated, even if idle |
| Storage | GB stored, transactions, early deletion | Grows with data + access pattern |
| Networking | Egress to internet, ExpressRoute, VPN, public IP, load balancer rules | Egress-heavy workloads surprise people |
| Databases | DTU/vCore, storage, backup | Often the largest line item |
| PaaS | Requests, execution time, messages | Scales with usage |
| Licensing | Windows Server, SQL Server | Avoidable with Azure Hybrid Benefit |
| Support | Support plan | Fixed monthly |

**Stopped ≠ free.** A VM that is merely *stopped* (not deallocated) still reserves compute. `az vm stop` keeps it allocated; `az vm deallocate` releases it. Disks and public IPs continue to bill either way.

## 2. Pricing models

| Model | Commit | Discount | Best for |
|---|---|---|---|
| **Pay-as-you-go** | None | 0% | Variable, short-lived, unknown workloads |
| **Reserved instances (RI)** | 1 or 3 years, specific SKU/region | Up to ~72% | Steady, predictable VMs/databases |
| **Savings plan** | 1 or 3 years, hourly spend commitment | Up to ~65% | Mixed compute, flexible SKU/region |
| **Spot VMs** | None, can be evicted | Up to ~90% | Batch, rendering, stateless, interruptible |
| **Azure Hybrid Benefit** | Existing Windows Server/SQL licences with Software Assurance | Licence portion removed | Customers with on-prem licences |
| **Dev/Test pricing** | Visual Studio subscription | Discounted rates | Non-production dev/test |
| **Free account** | 12 months + always-free tiers | — | Learning |

> [!tip] Expert corner — RI vs Savings Plan
> A **reservation** is tied to a family/SKU/region and is ideal when you know exactly what you'll run. A **savings plan** applies to a committed hourly spend across eligible compute, so it survives a VM resize or region change. Many organisations use savings plans as the default and reservations only for locked-in database SKUs.

## 3. Microsoft Cost Management

Found in **Cost Management + Billing**. The tools you must know:

| Tool | Purpose |
|---|---|
| **Cost analysis** | Slice spend by service, resource, resource group, tag, location, subscription over time |
| **Budgets** | Set a threshold and get alerts (actual or forecast) |
| **Cost alerts** | Anomaly, budget, credit, quota alerts |
| **Exports** | Scheduled CSV/Parquet to a storage account |
| **Cost allocation rules** | Split shared costs (e.g. hub network) across teams |
| **Advisor cost recommendations** | Rightsize, shutdown, reserved capacity |
| **Invoices** | Billing documents per period |

Budget example (CLI):

```bash
az consumption budget create \
  --budget-name "rg-shop-dev-monthly" \
  --amount 200 \
  --time-grain Monthly \
  --category Cost \
  --resource-group rg-shop-dev \
  --start-date 2026-10-01 \
  --end-date 2027-10-01
```

Portal: **Cost Management + Billing → Budgets → Add**. Set alerts at 50/80/100% of actual and forecast. A budget **does not stop spending** — it only notifies (unless you wire an action group to automation that stops resources).

## 4. Tags

Tags are **key/value metadata** attached to resources, resource groups and subscriptions.

```json
{
  "environment": "prod",
  "owner": "team-shop@contoso.com",
  "costCenter": "CC-1042",
  "workload": "shop",
  "dataClass": "confidential"
}
```

Rules that matter:

| Rule | Detail |
|---|---|
| Max tags per resource | **50** |
| Key length | up to 512 chars (value up to 256; keys up to 512) |
| Case sensitivity | Keys are **case-insensitive** for uniqueness (`Department` = `department`) |
| Inheritance | **None** — a tag on a resource group is *not* applied to resources automatically |
| Billing | Tags flow to cost analysis and invoices; use them for chargeback |
| Policy | Can require, append or inherit tags (see [[03_Azure_Policy_And_Locks\|Policy]]) |
| Locks | Tags do not prevent changes |

**Tag inheritance** is a common gap: the portal shows RG tags, but the resource may have none. Fix it with a **Modify** policy that appends the RG's tag to each resource, or enforce tags at deployment time.

CLI:

```bash
# Tag a resource group
az group update -n rg-shop-dev --set tags.environment=dev tags.owner=team-shop

# Tag a resource
az resource tag --ids <resource-id> --tags environment=dev costCenter=CC-1042

# Find untagged resources
az resource list --query "[?tags.environment==null].{name:name, type:type, rg:resourceGroup}" -o table
```

PowerShell:

```powershell
$rg = Get-AzResourceGroup -Name rg-shop-dev
$tags = @{ environment = 'dev'; owner = 'team-shop'; costCenter = 'CC-1042' }
Set-AzResourceGroup -Name $rg.ResourceGroupName -Tag $tags
```

### Tag strategy

| Tag | Why |
|---|---|
| `environment` | prod/dev/test — cost and policy slicing |
| `owner` | Who to call; also accountability |
| `costCenter` | Finance chargeback |
| `workload` / `application` | Group resources that form one service |
| `dataClass` | public/internal/confidential/restricted — drives security controls |
| `createdBy` / `deployedFrom` | Automation vs human |
| `expiryDate` | Sandbox cleanup |

> [!warning] Exam trap
> Tags are **not inherited**. If a question says "the resource group has tag X, so the VM has tag X", the answer is no unless a policy or deployment explicitly copied it.

## 5. Azure Advisor

Advisor analyses your resources and returns recommendations in five categories:

| Category | Example recommendation |
|---|---|
| **Cost** | Shut down underutilised VMs, buy reserved capacity, delete unattached disks |
| **Security** | Enable Defender for Cloud, restrict NSG ports, enable encryption |
| **Reliability** | Enable backup, use availability zones, fix health probes |
| **Operational excellence** | Use Resource Health, configure diagnostics |
| **Performance** | Upgrade SKU, enable Accelerated Networking, tune App Service |

Recommendations have **impact** (High/Medium/Low) and can be downloaded or sent to Log Analytics. Advisor is free; some remediations cost money.

## 6. Quotas and limits

Two different things:

- **Quota** — a soft limit you can request an increase for (e.g. vCPUs per region per subscription).
- **Limit** — a hard platform limit (e.g. 50 tags per resource, 5 reserved IPs per subnet).

Check usage: **Subscription → Usage + quotas**. CLI:

```bash
az vm list-usage --location westeurope -o table
az network list-usages --location westeurope -o table
```

A quota failure during deployment looks like `OperationNotAllowed` or `QuotaExceeded`. Design large landing zones with quota headroom, and raise requests before a migration cutover, not during it.

## 7. Cost design patterns

| Pattern | Saving |
|---|---|
| Auto-shutdown dev VMs | ~12h/day × 5 days = ~65% compute saving |
| Deallocate when idle | Stop paying compute |
| Use PaaS instead of IaaS where possible | No OS patching or idle VM |
| Right-size with Advisor | Remove overprovisioned vCPU/RAM |
| Delete unattached disks and old snapshots | Storage waste |
| Lifecycle blobs to Cool/Archive | Up to ~90% storage cost |
| Use CDN/Front Door for egress-heavy content | Lower egress + latency |
| Put shared services in a hub subscription | Avoid duplicate firewalls/VPNs |
| Budget + tag enforcement from day one | Prevents surprise invoices |

## Exam traps

| Trap | Reality |
|---|---|
| "A budget stops resources when reached." | No. It alerts; enforcement needs automation. |
| "Stopping a VM in the portal stops billing." | Only **deallocate** releases compute. Disks/IPs still bill. |
| "Tags on the resource group apply to all resources." | No inheritance. |
| "Reserved instances can be moved between regions freely." | Reservations are scope-bound (with some exchange options); savings plans are more flexible. |
| "Advisor changes resources automatically." | It recommends; you (or an automation) remediate. |
| "Cost analysis can split by tag even if resources are untagged." | Only if the tag exists on the resource (or cost allocation rules are used). |

## Exercises

### Exercise 1 — Cut a dev bill
A dev subscription runs 10 D4s_v5 VMs 24/7, but developers use them 09:00–18:00 Monday–Friday. What changes would you propose and roughly how much compute would you save?

> [!success]- Solution
> Enable **auto-shutdown** at 18:30 and start at 08:30 on weekdays (Azure Automation/Logic App or the VM auto-shutdown feature). Usage drops from 168 h/week to ~50 h/week, roughly **70%** compute saving. Also right-size with Advisor, use Spot or B-series for bursty dev workloads, and deallocate rather than stop. Disks still bill, so delete unused ones.

### Exercise 2 — Design tags
Finance wants monthly cost per application and per environment. Security wants to find confidential data. Operations wants an owner contact. Propose the minimum tag set and how to enforce it.

> [!success]- Solution
> `workload`, `environment`, `dataClass`, `owner`, `costCenter`. Enforce with an Azure Policy initiative at the management-group or subscription scope: **Require a tag on resources** (deny), plus **Inherit a tag from the resource group** (modify) for `environment`/`costCenter`. Add a budget per workload tag and export cost data monthly. Audit compliance in Policy → Compliance.

### Exercise 3 — Choose a pricing model
A company runs 40 D-series VMs continuously for three years, plus a batch rendering job that runs 2 hours nightly and can tolerate interruption. What do you recommend?

> [!success]- Solution
> **Reserved instances** or a **savings plan** for the 40 steady VMs (3-year term for maximum discount), and **Spot VMs** for the rendering job with eviction handling. Keep a small pay-as-you-go buffer for spikes. Apply **Azure Hybrid Benefit** if they own Windows Server licences with Software Assurance.

## References

- [Cost Management overview](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management)
- [Budget alerts](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Tag resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
- [Tag policies](https://learn.microsoft.com/en-us/azure/governance/policy/tutorials/govern-tags)
- [Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
- [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/)
- [Total cost of ownership calculator](https://azure.microsoft.com/pricing/tco/calculator/)
- [Reserved instances vs savings plans](https://learn.microsoft.com/en-us/azure/cost-management-billing/savings-plan/decide-between-savings-plan-reservation)
