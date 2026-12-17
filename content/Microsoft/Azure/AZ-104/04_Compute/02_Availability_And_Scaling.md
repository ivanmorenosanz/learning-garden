---
tags: [azure, az-104, compute, availability, scaling, vmss, sla]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 21.01, 21.05
  - https://learn.microsoft.com/en-us/azure/virtual-machines/availability
  - https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview
  - https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview
---

# 02 — Availability, scaling and maintenance

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 4 — Compute|Compute]]

**In one sentence:** Design for failure with **availability sets** (rack/host), **availability zones** (datacentre), and **scale sets + autoscale** (capacity), while planning for patching and maintenance.

## 1. SLA cheat sheet

| Configuration | SLA | Protects against |
|---|---|---|
| Single VM, Standard HDD/SSD | 99.9% | Disk/host failure (with premium disks) |
| Single VM, Premium SSD | 99.9% | Disk/host failure |
| 2+ VMs in an **availability set** | 99.95% | Rack failure + planned host maintenance |
| 2+ VMs across **availability zones** | 99.99% | Datacentre failure |
| VM Scale Set (2+ instances) | 99.95% | Host/rack; 99.99% with zones |
| Multi-region active/active | Design-dependent | Region failure |

> SLA is a financial guarantee, not a design goal. A 99.99% target needs redundancy at every layer: region, zone, network, data, and deployment pipeline.

## 2. Fault domains and update domains

| Concept | Meaning |
|---|---|
| **Fault domain (FD)** | A group of hardware sharing power/network (a rack). An availability set spreads VMs across up to **3** FDs. |
| **Update domain (UD)** | A group rebooted together during platform maintenance. Up to **20** UDs. |

An availability set ensures your VMs don't all sit on the same rack or reboot at the same time.

```bash
az vm availability-set create \
  --resource-group rg-shop-prod \
  --name avset-app \
  --platform-fault-domain-count 3 \
  --platform-update-domain-count 5
```

Then create each VM with `--availability-set avset-app`. All VMs must be in the same resource group and region.

> [!warning] Availability sets are not zones
> An availability set is inside **one datacentre**. It does not survive a datacentre failure. Use **zones** for that. You cannot put an availability set across zones.

## 3. Availability zones

| Model | How | Example |
|---|---|---|
| **Zonal** | Pin each VM to a specific zone (`--zone 1/2/3`) | Two VMs in zones 1 and 2 behind a load balancer |
| **Zone-redundant** | The service replicates across zones automatically | Zone-redundant Standard LB, App Gateway v2, ZRS storage |
| **Regional** | No zone guarantee | Dev/test |

```bash
az vm create ... --zone 1
az vm create ... --zone 2
```

Design rules:

- Put at least **two** instances in different zones behind a load balancer.
- Use **zone-redundant** public IP/load balancer/App Gateway so the front end survives a zone loss.
- Keep data zone-redundant (ZRS/GZRS) or replicated across zones.
- Not every region has zones; not every VM size is available in every zone.

## 4. Vertical vs horizontal scaling

| | Vertical (scale up/down) | Horizontal (scale out/in) |
|---|---|---|
| What | Bigger/smaller VM | More/fewer instances |
| Downtime | Usually a reboot/resize | None if behind a load balancer |
| Limit | Max VM size | Service/architecture limits |
| Cost | Expensive at the top end | Linear, granular |
| Best for | Monolithic apps, databases | Stateless web/API tiers |
| Automation | Manual/scheduled | Autoscale rules |

Modern cloud design prefers **horizontal** scaling for stateless tiers and **vertical** only where the app can't scale out (e.g. a legacy database).

## 5. Virtual Machine Scale Sets (VMSS)

A VMSS is a group of identical (uniform) or mixed (flexible) VMs managed as one resource.

| Mode | Behaviour | Use |
|---|---|---|
| **Uniform** | All instances identical; optimised for large scale | Stateless web/API, batch |
| **Flexible** | Mixed sizes/images, manual or automatic scaling, can add existing VMs | Heterogeneous workloads, migration |

| Setting | Options |
|---|---|
| **Orchestration** | Uniform or Flexible |
| **Upgrade policy** | Manual, Automatic, Rolling |
| **Scaling** | Manual, autoscale (metric/schedule), predictive |
| **Health** | Application health extension / LB probe |
| **Networking** | Load balancer, App Gateway, NAT gateway |
| **Zone** | Zonal or zone-spanning |
| **Extensions** | Custom Script, Desired State Configuration, application health extensions |

VMSS extensions are configured on the scale-set model/profile, so new instances receive the same configuration. Use **Application Health Extension** for application-aware auto-heal and repair; an LB probe alone only controls traffic distribution. Dump Q184/Q320 test the difference between installing software with a Custom Script extension and keeping it healthy with the application-health extension.

```bash
az vmss create \
  --resource-group rg-shop-prod \
  --name vmss-web \
  --image Ubuntu2204 \
  --instance-count 2 \
  --vm-sku Standard_D2s_v5 \
  --upgrade-policy-mode automatic \
  --lb vmss-lb \
  --zones 1 2 3 \
  --generate-ssh-keys
```

### Autoscale

Autoscale uses rules:

```
IF CPU > 70% for 10 minutes
THEN increase instance count by 1 (max 10)
COOL DOWN 5 minutes

IF CPU < 30% for 10 minutes
THEN decrease instance count by 1 (min 2)
```

```bash
az monitor autoscale create \
  --resource-group rg-shop-prod \
  --resource vmss-web \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name autoscale-web \
  --min-count 2 --max-count 10 --count 2

az monitor autoscale rule create \
  --resource-group rg-shop-prod \
  --autoscale-name autoscale-web \
  --condition "Percentage CPU > 70 avg 10m" \
  --scale out 1

az monitor autoscale rule create \
  --resource-group rg-shop-prod \
  --autoscale-name autoscale-web \
  --condition "Percentage CPU < 30 avg 10m" \
  --scale in 1
```

Key settings:

- **Minimum / maximum / default** instance count.
- **Cool-down** prevents flapping.
- **Scale-in policy**: default (balance across zones/FDs), newest VM, oldest VM.
- **Schedule-based** rules for predictable peaks (e.g. 08:00 scale out).
- **Predictive autoscale** learns patterns (where supported).
- **Instance protection** prevents scale-in or upgrade of specific instances.

> [!tip] Expert corner — scale out early
> CPU is a lagging indicator. For web apps, scale on **request count/queue length** or use scheduled scaling ahead of known peaks. Set a minimum of 2 across zones so a single failure doesn't take the service down before autoscale reacts.

## 6. Maintenance and downtime

| Type | What happens | Control |
|---|---|---|
| **Planned maintenance** | Host patching/reboot | Availability sets/UDs, maintenance configurations, schedules |
| **Unplanned host failure** | Hardware failure | Zones, availability sets, auto-heal |
| **Guest OS patching** | You patch inside the VM | Update Manager, patching rings |
| **Planned platform updates** | Azure infrastructure | Maintenance control (where supported) |

**Maintenance control** lets you schedule platform maintenance windows for supported resources instead of accepting Azure's default. Use it for workloads that cannot tolerate arbitrary reboots.

**Proximity placement groups (PPG)** keep VMs physically close for low latency. Use for HPC/trading; PPGs reduce availability options (can't span zones), so don't use them for HA-critical tiers unless latency demands it.

## 7. Design pattern — 3-tier app

```mermaid
flowchart TD
  LB["Zone-redundant Standard LB / App Gateway"] --> W1["Web VM zone 1"]
  LB --> W2["Web VM zone 2"]
  W1 --> A1["App VM zone 1"]
  W2 --> A2["App VM zone 2"]
  A1 --> DB["Zone-redundant SQL / zone-redundant storage"]
  A2 --> DB
```

- Web and app tiers: VMSS across zones, autoscale, stateless.
- Data tier: zone-redundant managed database or replicated VMs.
- Front end: zone-redundant LB/App Gateway + WAF.
- Backups: Recovery Services vault with GRS.
- DR: second region with ASR or active/active.

## Exam traps

| Trap | Reality |
|---|---|
| "Availability set protects against a datacentre failure." | No; zones do. |
| "An availability set can span regions." | No. Same region and resource group. |
| "Scale up means more VMs." | No; scale up = bigger VM. Scale out = more VMs. |
| "Autoscale is instant." | It reacts after the metric window + cool-down. |
| "VMSS instances are always identical." | Uniform yes; Flexible can mix. |
| "Single VM has a 99.99% SLA." | 99.9% with Premium SSD; 99.99% needs zones. |
| "Maintenance control works for all resources." | Only supported resource types/regions. |
| "Proximity placement groups improve availability." | They improve latency; they can reduce availability options. |

## Exercises

### Exercise 1 — Design HA
A web app must survive a zone failure and scale during marketing campaigns. Design the compute tier.

> [!success]- Solution
> **VMSS (Flexible or Uniform) with instances across zones 1, 2, 3**, minimum 3, behind a **zone-redundant Standard Load Balancer** or **App Gateway v2** with WAF. Autoscale on CPU + request count, scheduled scale-out before campaigns. Store session state in Redis/Cosmos DB, not on the VM. Use zone-redundant storage for content. Health probes + rolling upgrades.

### Exercise 2 — Autoscale rule
Traffic triples every day at 09:00 and drops at 18:00. CPU-based autoscale reacts too late. What do you change?

> [!success]- Solution
> Add **schedule-based** scale rules: scale to 6 instances at 08:45 and back to 2 at 18:15 on weekdays, with metric rules as a safety net. Set a minimum of 2–3 across zones. Use request/queue metrics rather than CPU if available. Keep cool-downs to avoid flapping.

### Exercise 3 — Set vs zone
A legacy app runs two VMs and cannot be changed. The requirement is "99.95% within a region." Which option, and what is the trade-off?

> [!success]- Solution
> **Availability set** with 2+ VMs (99.95%), because the app can't be redesigned for zones/load balancing. Trade-off: it survives rack/host maintenance but not a datacentre failure. If 99.99% is required, the app must be made stateless and deployed across zones behind a load balancer.

## References

- [Availability options](https://learn.microsoft.com/en-us/azure/virtual-machines/availability)
- [Availability sets](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview)
- [Availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [VM Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview)
- [Autoscale](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview)
- [Maintenance control](https://learn.microsoft.com/en-us/azure/virtual-machines/maintenance-control)
- [Proximity placement groups](https://learn.microsoft.com/en-us/azure/virtual-machines/co-location)
- [Azure SLA](https://azure.microsoft.com/support/legal/sla/)
