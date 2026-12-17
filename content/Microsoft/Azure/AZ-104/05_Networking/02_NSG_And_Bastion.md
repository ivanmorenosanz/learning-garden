---
tags: [azure, az-104, networking, nsg, security, bastion, asg]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 28.01–28.02
  - https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview
  - https://learn.microsoft.com/en-us/azure/bastion/bastion-overview
  - https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups
---

# 02 — Network security groups and Azure Bastion

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 5 — Virtual networking|Networking]]

**In one sentence:** An NSG is a stateful L3/L4 packet filter attached to a subnet or NIC, and Bastion is a managed jump host that gives you RDP/SSH over TLS without exposing VMs to the internet.

## 1. NSG rules

Each rule has:

| Field | Examples |
|---|---|
| **Priority** | 100–4096; **lower number wins** |
| **Source** | IP/CIDR, service tag, ASG, `*` |
| **Source port** | `*` or a port/range |
| **Destination** | IP/CIDR, service tag, ASG, `*` |
| **Destination port** | `80`, `443`, `3389`, `1024-65535` |
| **Protocol** | TCP, UDP, ICMP, ESP, AH, Any |
| **Action** | Allow or Deny |
| **Name/description** | Documentation |

NSGs are **stateful**: if you allow inbound TCP 80, the return traffic is automatically allowed. You do not need a matching outbound rule.

## 2. Default rules

Every NSG starts with these; you cannot delete them, but a higher-priority (lower number) rule can override their effect.

### Inbound

| Priority | Name | Source | Destination | Port | Action |
|---|---|---|---|---|---|
| 65000 | AllowVnetInBound | VirtualNetwork | VirtualNetwork | Any | Allow |
| 65001 | AllowAzureLoadBalancerInBound | AzureLoadBalancer | Any | Any | Allow |
| 65500 | DenyAllInBound | Any | Any | Any | **Deny** |

### Outbound

| Priority | Name | Source | Destination | Port | Action |
|---|---|---|---|---|---|
| 65000 | AllowVnetOutBound | VirtualNetwork | VirtualNetwork | Any | Allow |
| 65001 | AllowInternetOutBound | Any | Internet | Any | Allow |
| 65500 | DenyAllOutBound | Any | Any | Any | **Deny** |

## 3. Evaluation order

```mermaid
flowchart LR
  IN["Inbound packet"] --> S["Subnet NSG"]
  S --> N["NIC NSG"]
  N --> VM["VM"]
  VM --> NO["NIC NSG outbound"]
  NO --> SO["Subnet NSG outbound"]
  SO --> OUT["Outbound"]
```

- **Inbound:** subnet NSG first, then NIC NSG. Both must allow.
- **Outbound:** NIC NSG first, then subnet NSG.
- Within an NSG, rules are evaluated by **priority** until a match; the first match wins.
- If no rule matches, the default deny applies.

> [!warning] Both layers matter
> A common troubleshooting mistake is fixing the NIC NSG while the subnet NSG still denies the traffic. Always check **effective security rules**.

## 4. Service tags

Service tags are Microsoft-maintained IP ranges; they update automatically.

| Tag | Represents |
|---|---|
| `VirtualNetwork` | VNet address space, peered VNets, on-prem via gateway |
| `AzureLoadBalancer` | Azure's health probe/load balancer source |
| `Internet` | Public internet (outside VNet) |
| `AzureCloud` | All Azure public IPs |
| `AzureActiveDirectory` | Entra ID endpoints |
| `Storage` | Azure Storage |
| `Sql` | Azure SQL |
| `KeyVault` | Key Vault |
| `AzureMonitor` | Azure Monitor |
| `AzureBackup` | Azure Backup |
| `EventHub`, `ServiceBus` | Messaging services |

Use tags instead of hard-coded Microsoft IPs; they stay current.

## 5. Application security groups (ASG)

ASGs group NICs by **role**, so rules read like business policy:

```
Allow  TCP 443  from  asg-web  to  asg-app
Allow  TCP 1433 from  asg-app  to  asg-db
```

- NICs must be in the **same VNet** as the ASG.
- An NSG rule can use an ASG as source or destination.
- Great for multi-tier apps; avoids maintaining IP lists.

```bash
az network asg create --resource-group rg-shop-prod --name asg-web
az network nic update --resource-group rg-shop-prod --name nic-web01 \
  --application-security-groups asg-web
```

## 6. Create rules

```bash
# Allow HTTP/HTTPS from the internet to the web subnet
az network nsg create --resource-group rg-shop-prod --name nsg-web

az network nsg rule create \
  --resource-group rg-shop-prod \
  --nsg-name nsg-web \
  --name Allow-HTTP-HTTPS \
  --priority 100 \
  --source-address-prefixes Internet \
  --destination-port-ranges 80 443 \
  --protocol Tcp \
  --access Allow

# Allow SSH only from the Bastion subnet
az network nsg rule create \
  --resource-group rg-shop-prod \
  --nsg-name nsg-web \
  --name Allow-SSH-Bastion \
  --priority 110 \
  --source-address-prefixes 10.0.0.64/26 \
  --destination-port-ranges 22 \
  --protocol Tcp \
  --access Allow

# Deny RDP from the internet
az network nsg rule create \
  --resource-group rg-shop-prod \
  --nsg-name nsg-web \
  --name Deny-RDP-Internet \
  --priority 120 \
  --source-address-prefixes Internet \
  --destination-port-ranges 3389 \
  --protocol Tcp \
  --access Deny

# Attach to a subnet
az network vnet subnet update \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --name web \
  --network-security-group nsg-web
```

List rules including defaults:

```bash
az network nsg rule list \
  --resource-group rg-shop-prod \
  --nsg-name nsg-web \
  --include-default \
  --output table
```

## 7. Effective rules and flow logs

- Portal: **NIC → Effective security rules** or **Subnet → Effective security rules**. It shows the combined inbound/outbound result, including defaults.
- **NSG flow logs** record allowed/denied flows; **VNet flow logs** are the newer replacement.
- **Traffic Analytics** visualises flow logs in Log Analytics.
- **Network Watcher → IP flow verify** tests a 5-tuple and tells you which rule allowed/denied it (see [[04_Network_Watcher|Network Watcher]]).

## 8. NSG vs Azure Firewall vs WAF

| | NSG | Azure Firewall | WAF |
|---|---|---|---|
| Layer | L3/L4 | L3–L7 | L7 HTTP(S) |
| Scope | Subnet/NIC | VNet/hub, centralized | App Gateway/Front Door |
| FQDN filtering | No | Yes | Host/path rules |
| TLS inspection | No | Yes (preview/limited) | Yes (App Gateway WAF) |
| Threat intelligence | No | Yes | OWASP rules |
| Cost | Free | Paid | Included with WAF SKU |
| Use | Basic segmentation | Central egress/ingress control | Web attack protection |

Use NSG for segmentation, Firewall for centralized egress/FQDN, WAF for HTTP attacks. They complement each other.

## 9. Azure Bastion

Bastion is a **managed jump host** deployed into your VNet. You connect to the Azure portal (or native client) over **TLS 443**, and Bastion connects to the VM over RDP/SSH inside the VNet.

Benefits:

- **No public IP** on VMs.
- No jump-host VM to patch.
- No NSG rules exposing 3389/22 to the internet.
- Works with Entra ID login (where supported).
- Auditable sessions (Premium).

| SKU | Highlights |
|---|---|
| **Developer** | Free, shared resource, one VM at a time, no peering, no `AzureBastionSubnet`; dev/test only |
| **Basic** | Dedicated, portal RDP/SSH, fixed 2 instances (40 RDP / 80 SSH sessions) |
| **Standard** | Native client, IP-connect, custom ports, file transfer, host scaling **2–50 instances** |
| **Premium** | Standard features + session recording and private-only deployment; host scaling 2–50 |

At maximum scale, Standard/Premium support up to **1,000 concurrent RDP** or **2,000 concurrent SSH** sessions. SKU upgrades are supported; downgrades require delete/recreate (dump Q601).

Requirements:

- Dedicated subnet named **`AzureBastionSubnet`**, **/26 or larger** for Basic/Standard/Premium. Developer uses a shared deployment and does not require this subnet.
- A public IP (Standard) for Basic/Standard; Premium supports private-only.
- NSG on the Bastion subnet allowing **443 inbound from Internet** and required outbound to `AzureCloud` (see Microsoft's required rules).
- The target VM must be in the same VNet or a peered/connected VNet.

```bash
az network vnet subnet create \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --name AzureBastionSubnet \
  --address-prefixes 10.10.0.64/26

az network public-ip create \
  --resource-group rg-shop-prod \
  --name pip-bastion \
  --sku Standard \
  --allocation-method Static

az network bastion create \
  --resource-group rg-shop-prod \
  --name bastion-shop \
  --public-ip-address pip-bastion \
  --vnet-name vnet-shop-prod \
  --location westeurope
```

Connect:

```bash
az network bastion ssh \
  --name bastion-shop \
  --resource-group rg-shop-prod \
  --target-resource-id <vm-id> \
  --auth-type ssh-key \
  --username azureuser \
  --ssh-key ~/.ssh/id_rsa
```

> [!warning] Bastion is not a VPN
> Bastion gives interactive RDP/SSH sessions. It does not provide site-to-site connectivity, and it does not make the VM reachable from your whole network. Use VPN/ExpressRoute for network-level connectivity.

## Exam traps

| Trap | Reality |
|---|---|
| "NSG is stateless." | It is **stateful**; return traffic is automatic. |
| "Higher priority number wins." | Lower number wins; 100 is evaluated before 200. |
| "Default rules can be deleted." | No, but custom rules can override them. |
| "NSG can filter by FQDN." | No; use Azure Firewall. |
| "NSG on the NIC is enough." | The subnet NSG is also evaluated; both must allow. |
| "ASG spans VNets." | ASGs are per VNet. |
| "Bastion needs a public IP on each VM." | No; that's the point. |
| "Bastion subnet can be /27." | It must be /26 or larger. |
| "Bastion replaces a VPN." | No; it is interactive access only. |

## Exercises

### Exercise 1 — Three-tier rules
Design NSG rules for web (80/443 from internet), app (8080 from web only), and data (1433 from app only). Management via Bastion.

> [!success]- Solution
> Use three subnets/NSGs and ASGs:
> - `nsg-web`: allow TCP 80/443 from `Internet`; allow TCP 22/3389 from `AzureBastionSubnet`; deny the rest (default).
> - `nsg-app`: allow TCP 8080 from `asg-web`; allow 22/3389 from Bastion; deny internet.
> - `nsg-data`: allow TCP 1433 from `asg-app`; deny internet and Bastion; no public IP.
> Attach each NSG to its subnet (and optionally NIC). Azure Load Balancer probes need `AzureLoadBalancer` if using an LB.

### Exercise 2 — Effective rule debugging
A VM's NIC NSG allows TCP 443 from the internet, but connections still fail. What do you check?

> [!success]- Solution
> Check the **subnet NSG** (inbound is subnet first, then NIC), the VM's guest firewall (Windows Firewall/iptables), whether the VM has a public IP or is behind an LB, the load balancer health probe, the route table (default route to an NVA/firewall), and whether the service is listening. Use **IP flow verify** and **effective security rules** to confirm.

### Exercise 3 — Bastion design
A regulated environment forbids public IPs on VMs and requires session recording. Which Bastion SKU and subnet?

> [!success]- Solution
> **Bastion Premium** (session recording, private-only) in an **AzureBastionSubnet /26**. Use a private IP/private-only deployment where supported, and do not assign public IPs to VMs. Restrict the Bastion NSG to 443 inbound from the internet (or from a private access path) and required outbound. Integrate with Entra ID and log sessions to storage.

## References

- [NSG overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [NSG rules](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
- [Service tags](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- [Application security groups](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups)
- [Effective security rules](https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-traffic-filter-problem)
- [Azure Bastion](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview)
- [Bastion SKUs](https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison)
- [Azure Firewall](https://learn.microsoft.com/en-us/azure/firewall/overview)
