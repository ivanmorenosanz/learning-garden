---
tags: [azure, az-104, compute, virtual-machines, disks]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 20.01–20.04, 25.03
  - https://learn.microsoft.com/en-us/azure/virtual-machines/overview
  - https://learn.microsoft.com/en-us/azure/virtual-machines/sizes
  - https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types
---

# 01 — Virtual machines, sizing and disks

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 4 — Compute|Compute]]

**In one sentence:** An Azure VM is a **size** (CPU/RAM), an **image** (OS), one or more **disks**, a **NIC** on a VNet, and a set of **availability** choices — billed per second while allocated.

## 1. IaaS vs PaaS — when to use a VM

| Choose a VM when | Choose PaaS when |
|---|---|
| You need full OS control (legacy app, custom kernel, domain controller) | You want the platform to patch/scale |
| Lift-and-shift without refactoring | Cloud-native web/API workloads |
| Specialised software with licensing tied to the OS | Standard web apps, functions, containers |
| You need specific network appliances (NVA, firewall) | Managed databases, queues, identity |

VMs are the most flexible and the most maintenance-heavy option. You own patching, hardening, backup and scaling.

## 2. Anatomy

```mermaid
flowchart LR
  U["User / internet"] --> PIP["Public IP (Standard)"]
  PIP --> NIC["NIC + private IP"]
  NIC --> NSG["NSG (subnet + NIC)"]
  NSG --> VM["VM: size + image"]
  VM --> OS["OS disk"]
  VM --> DATA["Data disks"]
  VM --> TEMP["Temp disk (ephemeral)"]
  VM --> VNET["VNet / subnet"]
```

| Part | Notes |
|---|---|
| **Size** | vCPU, RAM, temp disk, max data disks, network bandwidth |
| **Image** | Marketplace, custom, gallery, community |
| **OS disk** | Windows/Linux, premium/standard, ephemeral option |
| **Data disks** | Up to the size limit; managed disks |
| **NIC** | One or more; private IP, optional public IP, NSG |
| **Availability** | Zone, availability set, or standalone |
| **Extensions** | Agents for monitoring, backup, DSC, custom scripts |

## 3. VM sizes

| Family | Optimised for | Example | Use |
|---|---|---|---|
| **A** | Basic/general (legacy) | A1–A8 | Dev/test only |
| **B** | Burstable CPU | B2s, B4ms | Low-average workloads, dev |
| **D** | General purpose | D2s_v5, D4s_v5 | Web servers, apps, most workloads |
| **E** | Memory optimised | E2s_v5, E4s_v5 | Databases, caches, SAP |
| **F** | Compute optimised | F2s_v2 | Batch, gaming, analytics |
| **L** | Storage optimised | L8s_v3 | Big data, NoSQL, high disk IO |
| **M** | Large memory | M128ms | SAP HANA, in-memory DB |
| **N** | GPU | NC, ND, NV | ML training, rendering, VDI |
| **H** | HPC | HB, HC | Simulation, CFD |
| **DC** | Confidential | DCsv3 | Confidential computing |

Suffixes matter:

- `s` — premium storage capable.
- `v5` — generation.
- `m` — memory-heavy variant.
- `-2` etc. — constrained vCPU (licence savings).
- `p` — ARM64 (where available).

**Burstable (B)** accumulates CPU credits when idle and spends them under load. Great for dev; bad for sustained CPU.

```bash
az vm list-sizes --location westeurope --output table
az vm list-skus --location westeurope --size Standard_D --output table
```

## 4. Disks

| Type | Media | Max IOPS | Use |
|---|---|---|---|
| **Ultra Disk** | SSD | Very high, configurable | SAP HANA, IO-intensive DB |
| **Premium SSD v2** | SSD | High, configurable | Production DB, flexible sizing |
| **Premium SSD** | SSD | High | Production VMs |
| **Standard SSD** | SSD | Medium | Dev/test, light production |
| **Standard HDD** | HDD | Low | Backup, archive, infrequent |

Rules:

- **Ultra Disk cannot be an OS disk** and requires specific regions/zones and VM sizes.
- **Premium SSD v2** cannot be used as an OS disk either (data disks only).
- **Temp disk** is local and **lost** on deallocate, resize, maintenance or host failure. Never store persistent data there.
- **Ephemeral OS disk** uses local/cache storage; fast and free of storage cost, but the OS resets on deallocate. Good for stateless/scale sets.
- **Managed disks** are the default; unmanaged disks (storage accounts/VHDs) are legacy.
- **Disk caching**: `None`, `ReadOnly`, `ReadWrite`. ReadOnly is typical for data disks; Write caching can lose data on host failure.
- **Shared disks** allow attaching one managed disk to multiple VMs (clustering).
- **Snapshots** are incremental, stored as managed snapshots; can be exported/copied.

```bash
# Add a 256 GB Premium SSD data disk
az vm disk attach \
  --resource-group rg-shop-prod \
  --vm-name vm-app \
  --name vm-app-data01 \
  --new \
  --sku Premium_LRS \
  --size-gb 256 \
  --lun 0
```

## 5. Create a VM

Linux:

```bash
az vm create \
  --resource-group rg-shop-prod \
  --name vm-app \
  --image Ubuntu2204 \
  --size Standard_D2s_v5 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name vnet-shop-prod \
  --subnet app \
  --public-ip-sku Standard \
  --nsg nsg-app \
  --zone 1
```

Windows:

```bash
az vm create \
  --resource-group rg-shop-prod \
  --name vm-win \
  --image Win2022Datacenter \
  --size Standard_D2s_v5 \
  --admin-username azureuser \
  --admin-password "ChangeMe-2026!" \
  --public-ip-sku Standard
```

Portal fields to know: subscription, RG, name, region, availability options, image, size, admin account, inbound ports, licensing, disks, networking, management (boot diagnostics, identity), advanced (extensions, cloud-init), tags.

### Azure Compute Gallery

A **Compute Gallery** is an Azure resource for storing and sharing custom VM images. It contains **image definitions** (the OS/application contract) and one or more **image versions**. Versions can be replicated to target regions and retained according to a lifecycle policy. VM Scale Sets and VM deployments reference a specific gallery image version so the same build is reproducible.

```bash
az sig create --resource-group rg-shop-prod --gallery-name gal-shop
az sig image-definition create \
  --resource-group rg-shop-prod --gallery-name gal-shop \
  --gallery-image-definition shop-web --os-type Linux \
  --publisher Contoso --offer ShopWeb --sku Web --hyper-v-generation V2
az sig image-version create \
  --resource-group rg-shop-prod --gallery-name gal-shop \
  --gallery-image-definition shop-web --gallery-image-version 1.0.0 \
  --managed-image /subscriptions/<sub-id>/resourceGroups/rg-images/providers/Microsoft.Compute/images/shop-web-1.0.0 \
  --target-regions westeurope northeurope
```

Use a gallery instead of a single managed image when you need versioning, regional replication, RBAC sharing or scale-set rollout control (dump Q048).

## 6. Day-2 operations

| Task | Command | Notes |
|---|---|---|
| Start | `az vm start -g rg -n vm` | Allocates compute |
| Stop (keep allocated) | `az vm stop -g rg -n vm` | **Still billed** for compute |
| Deallocate | `az vm deallocate -g rg -n vm` | Releases compute, stops billing |
| Restart | `az vm restart -g rg -n vm` | Reboot |
| Resize | `az vm resize -g rg -n vm --size Standard_D4s_v5` | Some sizes need deallocate |
| Redeploy | `az vm redeploy -g rg -n vm` | Moves to a new host; helps with host issues |
| Reapply | `az vm reapply -g rg -n vm` | Reapplies model/extension state |
| Run command | `az vm run-command invoke ...` | Script inside guest, no RDP |
| Serial console | Portal → Support + troubleshooting | Out-of-band console |
| Boot diagnostics | `az vm boot-diagnostics enable` | Screenshot/serial log |
| Generalize | `az vm generalize` | Prepare image (Sysprep/waagent) |
| Capture | `az vm capture` | Create a managed image |

> [!warning] Stop vs deallocate
> `az vm stop` is a guest shutdown; the VM remains **allocated** and you keep paying for compute. `az vm deallocate` releases the host. The portal's "Stop" button usually deallocates; CLI `stop` does not. Read the question carefully.

## 7. Networking

- Each VM has one or more **NICs**, each with private IP(s) and optional public IP.
- **Accelerated networking** (SR-IOV) reduces latency/CPU; requires a supported size and OS.
- **NSG** can be applied at subnet and NIC; both are evaluated.
- **Public IP** should be Standard SKU (Basic retired 30 Sep 2025), static, and ideally avoided — use Bastion, Load Balancer or App Gateway.
- **Private IP** is dynamic or static; dynamic can change on deallocate.
- **Multiple IP configurations** per NIC are supported (secondary IPs).

## 8. Encryption

| Layer | What it does |
|---|---|
| **SSE (platform-managed keys)** | Encrypts managed disks at rest (default) |
| **SSE with customer-managed keys** | Disk encryption set backed by Key Vault |
| **Encryption at host** | Encrypts temp disk + disk cache + data flows on the host |
| **Azure Disk Encryption (ADE)** | BitLocker (Windows) / dm-crypt (Linux) inside the guest |
| **Confidential disks** | Encrypts with VM-bound keys; protects against host access |

Enable encryption at host:

```bash
az feature register --namespace Microsoft.Compute --name EncryptionAtHost
az provider register --namespace Microsoft.Compute
az vm create ... --encryption-at-host true
```

Encryption at host must be enabled when the VM is created or deallocated/stopped for configuration, and it requires a supported VM size and region. It protects **temp disk, disk caches and data flows on the host**; it is not a substitute for guest-level **Azure Disk Encryption** when the requirement is BitLocker/dm-crypt with Key Vault-managed keys.

## 9. Extensions and management

| Extension | Purpose |
|---|---|
| **Azure Monitor Agent (AMA)** | Metrics/logs to Azure Monitor |
| **Dependency agent** | VM Insights map |
| **Custom Script Extension** | Run a script post-deploy |
| **DSC** | Desired State Configuration |
| **Azure Backup** | VM snapshot backup |
| **Network Watcher Agent** | Packet capture, connection troubleshoot |
| **Key Vault VM extension** | Fetch certificates |
| **Configuration (Guest Configuration)** | Assess OS configuration drift |
| **Update Manager** | Assess and schedule guest OS updates for Azure/Arc machines |

**Azure Update Manager** is the current control-plane tool for update assessment, scheduling and status across Azure VMs and Arc-enabled servers. It does not mean "Azure patches every VM automatically": you choose maintenance configurations, update classifications, reboot behaviour and scope. A **Custom Script Extension** performs a one-time post-deployment action; Update Manager manages recurring patch compliance (dump Q160).

```bash
az vm extension set \
  --resource-group rg-shop-prod \
  --vm-name vm-app \
  --name CustomScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"commandToExecute":"apt-get update && apt-get install -y nginx"}'
```

## 10. Moving a VM

| Move | Method |
|---|---|
| Resource group / subscription (same region) | `az resource move` (VM + NIC + disks + IP must move together) |
| Another region | Azure Resource Mover, or recreate from image/snapshot, or ASR |
| Another tenant | Recreate/export; not a direct move |

```bash
az resource move \
  --destination-group rg-shop-prod2 \
  --ids <vm-id> <nic-id> <os-disk-id> <data-disk-id>
```

> [!warning] Move prerequisites
> Stop/deallocate the VM, check that all dependent resources are in the same subscription and region, and confirm the target resource group doesn't already contain a resource with the same name. Cross-region "move" is really a migration.

## 11. Pricing

VM cost = **compute** (per second, while allocated) + **disks** + **networking** + **licensing** + **software** (marketplace).

Ways to reduce:

- **Azure Hybrid Benefit** for Windows Server/SQL licences.
- **Reserved instances / savings plans** for steady workloads.
- **Spot VMs** for interruptible batch.
- **B-series** for low-average CPU.
- **Auto-shutdown** and deallocate for dev.
- Right-size using Advisor.

## Exam traps

| Trap | Reality |
|---|---|
| "Stopped VM is free." | Only deallocated. Disks/IPs still bill. |
| "Ultra Disk can be the OS disk." | No. |
| "Temp disk persists across deallocate." | No, data is lost. |
| "Resize always works without downtime." | Some resizes require deallocation/reboot. |
| "Deleting a VM always deletes its disks." | Depends on the delete option; OS/data disks can remain. |
| "Availability set spans regions." | No; availability sets are regional. Zones are datacentre-level. |
| "A public IP is required to manage a VM." | Use Bastion, VPN, or private access. |
| "VM extensions work without the VM agent." | The agent is required for most extensions. |

## Exercises

### Exercise 1 — Size selection
A dev team runs a CI agent that is idle 80% of the day but bursts to 4 vCPU for 10 minutes. They want the cheapest option. Which series?

> [!success]- Solution
> **B-series (burstable)**, e.g. `Standard_B4ms`, which accumulates credits while idle and bursts to 4 vCPU. Watch credit depletion on long builds; if bursts exceed credits, move to D-series. Combine with auto-shutdown and Spot if the CI job tolerates eviction.

### Exercise 2 — Disk design
A SQL Server VM needs the OS disk, a 1 TB data disk with high IOPS, and a 2 TB log disk. Which disk types and caching?

> [!success]- Solution
> OS: Premium SSD (or ephemeral if stateless, but not for SQL). Data: **Premium SSD** or **Premium SSD v2/Ultra** for high IOPS; caching **ReadOnly** for read-heavy data (but not for SQL data files where write caching risks data loss — use `None` for SQL data/log). Log: Premium SSD with **None** caching. Separate data and log disks to avoid contention. Test IOPS with DiskSpd/fio and monitor.

### Exercise 3 — Cost leak
A subscription has 20 VMs "stopped" in the portal but the bill is unchanged. What happened?

> [!success]- Solution
> They were stopped from inside the guest or with `az vm stop`, so they remain **allocated**. Deallocate them (`az vm deallocate`) or enable auto-shutdown. Also check unattached disks, public IPs and snapshots. Confirm with `az vm list -d --query "[?powerState=='VM stopped']"` — if the state is `VM stopped` rather than `VM deallocated`, compute is still billed.

### Exercise 4 — Move
You must move a VM and its disks to another resource group in the same subscription. What are the steps?

> [!success]- Solution
> Deallocate the VM, identify all dependent resources (NIC, public IP, OS/data disks, availability set), and move them together with `az resource move --destination-group <rg> --ids ...`. Validate the VM starts and the private IP/DNS still work. Cross-subscription moves require both subscriptions in the same tenant and the resource providers registered; cross-region requires recreate/Resource Mover.

## References

- [Virtual Machines overview](https://learn.microsoft.com/en-us/azure/virtual-machines/overview)
- [VM sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes)
- [Managed disk types](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
- [Ephemeral OS disks](https://learn.microsoft.com/en-us/azure/virtual-machines/ephemeral-os-disks)
- [Encryption at host](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-enable-host-based-encryption-portal)
- [Move resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [VM extensions](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/overview)
- [Azure Hybrid Benefit](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/hybrid-use-benefit-licensing)
