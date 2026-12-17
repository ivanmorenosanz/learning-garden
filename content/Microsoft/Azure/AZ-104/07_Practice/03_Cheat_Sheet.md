---
tags: [azure, az-104, cheat-sheet, reference]
created: 2026-10-21
updated: 2026-11-24
source:
  - Notes in this vault
  - https://learn.microsoft.com/en-us/azure/
---

# 03 — Cheat sheet

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 7 — Practice|Practice]]

One-page tables for the last 48 hours. If a row surprises you, open the linked note.

## Hierarchy and scope

```
Tenant (Entra ID)
└── Management group (max 6 levels, 10,000 per tenant)
    └── Subscription (billing + quota)
        └── Resource group (lifecycle; one region for metadata)
            └── Resource
```

| Question | Answer |
|---|---|
| Where do RBAC/policy/locks inherit? | Downward from MG → subscription → RG → resource |
| Can an RG contain resources from multiple regions? | Yes |
| Does an RG location = resource location? | No, metadata only |
| Delete RG → | Deletes all resources inside |
| Resource in two RGs? | Never |
| Max tags/resource | 50 |
| Tag inheritance | None (use a Modify policy) |

## Identity

| Need | Use |
|---|---|
| Cloud identity provider | Microsoft Entra ID (ex-Azure AD) |
| Legacy LDAP/Kerberos/GPO in Azure | Entra Domain Services |
| Sync on-prem AD | Entra Connect Sync or Cloud Sync |
| Simple cloud auth | Password hash sync (PHS) |
| No password hash in cloud | Pass-through auth (PTA) |
| On-prem STS | Federation (AD FS) |
| Cloud-only laptop join | Entra join |
| Existing domain laptop | Hybrid join |
| BYOD | Entra registered |
| SSPR reset | Entra ID P1+ (or M365 Business Standard+) |
| SSPR writeback | P1+ and Entra Connect |
| Dynamic groups | P1 |
| Conditional Access | P1 |
| PIM / Identity Protection | P2 |
| App identity without secrets | Managed identity |

## RBAC

| Role | Can | Cannot |
|---|---|---|
| Owner | Everything + access | — |
| Contributor | Manage resources | Grant access |
| Reader | View control plane | Read data plane |
| User Access Administrator | Manage access | Manage resources |
| Storage Blob Data Reader | Read blob data | Manage account |
| Storage Account Contributor | Manage account | Read blob data |
| Backup Operator | Run backup/restore | Change policy |

```
Assignment = Principal + Role + Scope
Effective = union of allows − deny assignments
```

| Trap | Truth |
|---|---|
| Contributor can assign roles | No |
| Most specific scope overrides | No, allows are additive |
| Reader can list keys | No (POST action) |
| Azure RBAC = Entra roles | No |

## Policy

| Effect | Does |
|---|---|
| Deny | Blocks create/update |
| Audit | Allows, marks non-compliant |
| Append | Adds fields |
| Modify | Adds/updates/removes; remediation |
| DeployIfNotExists | Deploys related resource; remediation |
| AuditIfNotExists | Audits missing related resource |
| Manual | Attestation |

- Policy wins over RBAC.
- `DoNotEnforce` = audit only, assignment remains.
- Existing resources need **remediation** for Modify/DINE.
- Exclusions remove a scope; exemptions are time-bound waivers.

## Storage

| Account type | Services |
|---|---|
| Standard GPv2 | Blob, Files, Queue, Table |
| Premium BlockBlob | Block blobs |
| Premium FileStorage | Azure Files only |
| Premium PageBlob | Page blobs/VHDs |

| Redundancy | Copies | Read secondary | Zone-safe |
|---|---|---|---|
| LRS | 3 (1 DC) | No | No |
| ZRS | 3 zones | No | Yes |
| GRS | 6 (2 regions) | No | No |
| GZRS | 6 | No | Yes |
| RA-GRS | 6 | Yes | No |
| RA-GZRS | 6 | Yes | Yes |

| Tier | Min duration | Read |
|---|---|---|
| Hot | — | Immediate |
| Cool | 30 days | Immediate |
| Cold | 90 days | Immediate |
| Archive | 180 days | Rehydrate first |

| SAS type | Signed with | Scope |
|---|---|---|
| User delegation | Entra ID | Blob only, max 7 days |
| Service | Account key/policy | One service |
| Account | Account key | Multiple services |

- Stored access policy: max **5** per container/share; revoke by deleting/changing it.
- Account name: 3–24 lowercase alphanumeric, globally unique.
- Azure Files SMB port **445**; NFS 4.1 needs **premium** + VNet.
- File Sync: Storage Sync Service → sync group → cloud endpoint + server endpoint; NTFS, not system volume.

## Compute

| Need | Choice |
|---|---|
| Full OS control | VM |
| Managed web app | App Service |
| One container, no orchestration | ACI |
| Serverless containers, scale to zero | Container Apps |
| Kubernetes | AKS |
| Private registry | ACR |

| Disk | OS disk? | Use |
|---|---|---|
| Ultra | No | High-IO data |
| Premium SSD v2 | No | High-IO data |
| Premium SSD | Yes | Production |
| Standard SSD | Yes | Dev/test |
| Standard HDD | Yes | Backup/archive |

| Config | SLA |
|---|---|
| Single VM + Premium SSD | 99.9% |
| Availability set (2+) | 99.95% |
| Zones (2+) | 99.99% |
| VMSS (2+) | 99.95% / 99.99% with zones |

- `stop` = still billed; `deallocate` = compute released.
- Temp disk lost on deallocate.
- Availability set: 3 FDs, 20 UDs, one datacentre.
- Scale up = bigger; scale out = more.

## App Service

| Tier | Custom domain | Slots | Autoscale | Backup |
|---|---|---|---|---|
| Free/Shared | No | No | No | No |
| Basic | Yes | No | No | No |
| Standard | Yes | 5 | Yes | Yes |
| Premium | Yes | 5–20 | Yes | Yes |
| Isolated | Yes | 20 | Yes | Yes |

- Plan = scale/billing unit; apps share it.
- VNet integration = outbound; private endpoint = inbound.
- Swap warms up the source slot; slot-specific settings don't swap.
- Custom domain: CNAME (sub) or A (apex) + `asuid` TXT (`asuid.<sub>` for a subdomain).
- App Service backup: Standard+, storage account + SAS, optional DB, include/exclude paths.

## Networking

| Prefix | Total | Usable* |
|---|---|---|
| /16 | 65,536 | 65,531 |
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 |
| /29 | 8 | 3 |

\*Azure reserves 5: network, gateway, 2× DNS, broadcast.

| Special subnet | Size |
|---|---|
| `GatewaySubnet` | /27+ |
| `AzureBastionSubnet` | /26+ |
| `AzureFirewallSubnet` | /26 |
| `RouteServerSubnet` | /27 |
| ACI delegated subnet | /24+ recommended |
| Container Apps infrastructure subnet | /23 Consumption-only; /27 workload profiles |
| ACI VNet injection | delegated; /24+ recommended |

| NSG default inbound | Priority | Action |
|---|---|---|
| AllowVnetInBound | 65000 | Allow |
| AllowAzureLoadBalancerInBound | 65001 | Allow |
| DenyAllInBound | 65500 | Deny |

- Lower priority number wins; first match wins.
- Stateful: return traffic automatic.
- Inbound: subnet NSG → NIC NSG. Outbound: NIC → subnet.
- NSG = L3/L4; Firewall = L3–L7; WAF = L7 HTTP.

| Port | Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80/443 | HTTP/HTTPS |
| 88 | Kerberos |
| 389/636 | LDAP/LDAPS |
| 445 | SMB |
| 1433 | SQL |
| 2049 | NFS |
| 3389 | RDP |
| 5985/5986 | WinRM |
| 168.63.129.16 | Azure platform/DNS |
| 169.254.169.254 | Instance Metadata Service |

## Routing and peering

| Next hop | Meaning |
|---|---|
| VirtualNetwork | Inside VNet |
| VnetPeering | Peered VNet |
| Internet | Public |
| VirtualNetworkGateway | VPN/ExpressRoute |
| VirtualAppliance | NVA/firewall IP |
| None | Drop |

- Longest prefix wins; tie → UDR > BGP > system.
- Peering is **non-transitive**; both directions required; no overlapping IPs.
- Gateway transit: hub `Allow gateway transit` + spoke `Use remote gateways`.
- Service endpoint: subnet identity, PaaS public IP, free, no on-prem; endpoint policy can restrict destination accounts.
- Private endpoint: private IP, DNS zone, paid, works on-prem; enable subnet network policies if NSG/firewall enforcement is required.

## DNS

| Record | Use |
|---|---|
| A/AAAA | Name → IP |
| CNAME | Name → name (not apex) |
| Alias | Azure resource, apex-capable |
| TXT | Verification (`asuid`) |
| MX | Mail |
| NS | Delegation |
| CAA | CA authorisation |

- Delegate at the registrar with the 4 Azure NS records.
- Private zone must be linked to the VNet.
- Autoregistration: many VNets may register into one zone; **one registration zone per VNet**.
- Private endpoint zone: `privatelink.<service>.<domain>`.

## Load balancing

| Service | Layer | Scope |
|---|---|---|
| Load Balancer | L4 | Regional |
| Application Gateway | L7 | Regional |
| Front Door | L7 | Global |
| Traffic Manager | DNS | Global |

- Standard LB: static IP, closed by default, zones, HA ports, 99.99%.
- Basic LB/public IP: retired 30 Sep 2025.
- Health probe source: 168.63.129.16.
- LB distribution: 5-tuple default; 2-tuple = client IP affinity.
- App Gateway: listener + rule + backend pool + HTTP settings + probe; WAF_v2 for OWASP.
- 502 = backend health/probe/NSG/TLS/host header.

## Monitoring

| Signal | Retention |
|---|---|
| Platform metrics | 93 days |
| Activity log | 90 days |
| Log Analytics interactive | 30 days default (extendable) |
| Archive | up to 12 years |

| Alert | Needs workspace | Latency |
|---|---|---|
| Metric | No | Near real-time |
| Log search | Yes | Minutes |
| Activity log | No | Near real-time |
| Resource health | No | Event |

- Severity 0 = critical, 4 = verbose.
- Action groups are reusable.
- Alert processing rules suppress/reroute; they don't disable evaluation.
- AMA + DCR replaces MMA (retired Aug 2024); WAD/LAD retired Mar 2026.
- Connection Monitor on-prem: Arc Connected Machine agent **plus AMA**; test groups combine sources, endpoints and tests.
- Traffic Analytics prerequisites: NSG/VNet flow logs + storage account + Log Analytics workspace.

## Backup and DR

| Vault | Workloads |
|---|---|
| Recovery Services | VMs, SQL/HANA in VM, Files, MARS/MABS |
| Backup vault | Blobs, disks, PostgreSQL, AKS; **not VMs/Files** |

- VM policy: **Enhanced** for Trusted Launch / Premium SSD v2 / Ultra Disk / multiple daily backups.
- Soft delete default **14 days**.
- Cross-region restore requires **GRS**.
- MARS: Windows files/folders/system state, max **3/day**.
- MABS: central, Linux/SQL/SharePoint/Hyper-V/VMware.
- ASR: replication + recovery plan + test failover (isolated VNet) + reprotect.
- Backup = retention/point-in-time; ASR = low RTO/RPO regional failover.

## CLI / PowerShell equivalents

| Task | Azure CLI | PowerShell |
|---|---|---|
| Login | `az login` | `Connect-AzAccount` |
| Context | `az account set -s <sub>` | `Set-AzContext -Subscription <sub>` |
| RG | `az group create -n -l` | `New-AzResourceGroup -Name -Location` |
| Deploy | `az deployment group create -g -f` | `New-AzResourceGroupDeployment` |
| List VMs | `az vm list -o table` | `Get-AzVM` |
| Start VM | `az vm start -g -n` | `Start-AzVM` |
| Deallocate | `az vm deallocate -g -n` | `Stop-AzVM -StayProvisioned:$false` |
| Role | `az role assignment create` | `New-AzRoleAssignment` |
| Policy | `az policy assignment create` | `New-AzPolicyAssignment` |
| Backup | `az backup ...` | `Get-AzRecoveryServicesVault` |

## Decision tree for "which service?"

```
Need HTTP path/host routing?
├── Yes → global? → Front Door
│         └── regional? → Application Gateway (WAF_v2)
└── No → TCP/UDP?
          ├── Yes → Load Balancer (Standard)
          └── No → DNS-only? → Traffic Manager

Need storage?
├── Object → Blob
├── SMB/NFS share → Azure Files
├── VM disk → Managed Disk
└── Queue/NoSQL → Queue/Table

Need compute?
├── Full OS → VM
├── Web app from code → App Service
├── One container → ACI
├── Serverless containers → Container Apps
└── Kubernetes → AKS
```

## Exam-day numbers to remember

| Number | Meaning |
|---|---|
| 5 | Reserved IPs per subnet |
| 50 | Tags per resource |
| 3–24 | Storage account name length |
| 6 | Management group depth |
| 100–4096 | NSG priority range |
| 65000–65500 | NSG default rule priorities |
| 93 | Platform metric retention (days) |
| 90 | Activity log retention (days) |
| 30 | Default Log Analytics retention (days) |
| 14 | Backup soft delete (days) |
| 3 | MARS backups/day |
| 7 | User delegation SAS max (days) |
| 5 | Stored access policies per container |
| 26 | Bastion subnet minimum |
| 29 | Smallest subnet |
| 445 | SMB port |
| 3389 / 22 | RDP / SSH |
| 168.63.129.16 | Azure platform DNS/probe |
