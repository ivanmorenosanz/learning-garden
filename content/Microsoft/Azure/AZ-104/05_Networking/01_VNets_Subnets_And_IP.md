---
tags: [azure, az-104, networking, vnet, subnet, ip-addressing]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 27.01–27.07, 34.01–34.04
  - https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview
  - https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses
  - https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq
---

# 01 — Virtual networks, subnets and IP addressing

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 5 — Virtual networking|Networking]]

**In one sentence:** A VNet is your private, regional network in Azure; subnets segment it, and every workload gets a private IP — with public IPs only where you deliberately expose something.

## 1. VNet building blocks

| Component | Scope | Purpose |
|---|---|---|
| **VNet** | One region, one subscription | Private address space |
| **Address space** | One or more CIDR blocks | The IP range(s) available |
| **Subnet** | Inside the VNet, one region | Segmentation, NSG/UDR attachment |
| **NIC** | Attached to a VM | Holds private IP(s), optional public IP |
| **NSG** | Subnet and/or NIC | Filter traffic |
| **Route table** | Subnet | Custom routing |
| **DNS** | VNet | Name resolution |

A VNet is **regional**. It does not span regions; use **peering** or a gateway to connect regions.

## 2. CIDR and subnetting

CIDR notation: `10.0.0.0/16` means the first 16 bits are fixed; the remaining 16 bits are host addresses.

| Prefix | Total addresses | Usable in Azure* | Typical use |
|---|---|---|---|
| /16 | 65,536 | 65,531 | Whole VNet |
| /24 | 256 | 251 | Standard subnet |
| /25 | 128 | 123 | Small subnet |
| /26 | 64 | 59 | Bastion/firewall subnet |
| /27 | 32 | 27 | Gateway subnet |
| /28 | 16 | 11 | Tiny subnet |
| /29 | 8 | **3** | Smallest allowed |

\* Azure reserves **5 addresses in every subnet**:

| Address | Reserved for |
|---|---|
| First (`.0`) | Network address |
| Second (`.1`) | Default gateway |
| Third (`.2`) | Azure DNS mapping |
| Fourth (`.3`) | Azure DNS mapping |
| Last (`.255`) | Broadcast |

Example: `10.0.1.0/24`

```
Network:        10.0.1.0
Gateway:        10.0.1.1
Azure DNS:      10.0.1.2, 10.0.1.3
Usable:         10.0.1.4 – 10.0.1.254
Broadcast:      10.0.1.255
Usable count:   251
```

> [!tip] Subnet calculator habit
> For a /24, usable = 256 − 5 = 251. For a /26, 64 − 5 = 59. If a question says "at least 60 IPs", a /26 is **not** enough — use /25.

### Rules

- Subnets must be within the VNet address space.
- Subnets must not overlap with each other.
- Smallest subnet is **/29**.
- You can add multiple address spaces to a VNet.
- You can resize a subnet only if it is empty (no deployed resources); plan growth.
- VNet address spaces must not overlap with on-premises or peered VNets.

## 3. Create a VNet and subnets

```bash
az network vnet create \
  --resource-group rg-shop-prod \
  --name vnet-shop-prod \
  --location westeurope \
  --address-prefixes 10.10.0.0/16 \
  --subnet-name web \
  --subnet-prefixes 10.10.1.0/24

az network vnet subnet create \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --name app \
  --address-prefixes 10.10.2.0/24

az network vnet subnet create \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --name data \
  --address-prefixes 10.10.3.0/24
```

Special subnets you must recognise:

| Subnet | Name | Size |
|---|---|---|
| VPN/ExpressRoute gateway | `GatewaySubnet` | /27 or larger (recommended) |
| Azure Bastion | `AzureBastionSubnet` | /26 or larger |
| Azure Firewall | `AzureFirewallSubnet` | /26 |
| Route Server | `RouteServerSubnet` | /27 |
| ACI VNet injection | delegated, **/24+ recommended** |

## 4. Private IP addresses

- Assigned to a **NIC** from the subnet range.
- **Dynamic** (default) or **static**.
- Dynamic private IPs can change when the VM is deallocated/restarted — use static for DNS, domain controllers, appliances.
- A NIC can have **multiple IP configurations**: one primary, several secondary.
- Multiple NICs per VM are possible (size-dependent).

```bash
# Create a NIC with a static private IP
az network nic create \
  --resource-group rg-shop-prod \
  --name nic-app01 \
  --vnet-name vnet-shop-prod \
  --subnet app \
  --private-ip-address 10.10.2.10

# Add a secondary IP configuration
az network nic ip-config create \
  --resource-group rg-shop-prod \
  --nic-name nic-app01 \
  --name ipconfig-secondary \
  --private-ip-address 10.10.2.11 \
  --subnet app
```

## 5. Public IP addresses

| Feature | Standard SKU (current) |
|---|---|
| Allocation | **Static only** |
| Security | **Closed by default** — allow inbound with NSG |
| Zones | Zone-redundant or zonal |
| Routing preference | Internet or Microsoft global network |
| Tier | Regional or Global (cross-region LB) |
| SKU | Standard (current; Basic retired) |
| Basic SKU | **Retired 30 September 2025** |

A public IP can associate with more than a VM NIC. Current targets include:

| Resource | Association point |
|---|---|
| VM / VM Scale Set | NIC or scale-set IP configuration |
| Public Load Balancer | Frontend IP configuration |
| VPN / ExpressRoute gateway | Gateway IP configuration |
| NAT gateway | Gateway IP configuration |
| Application Gateway / Azure Firewall | Frontend configuration |
| Bastion / Route Server / API Management | Public-IP/frontend configuration |

A public IP never attaches directly to a **VNet** or **VM object**. Dump Q118 is ambiguous because it asks for exactly two while NIC, public LB and VPN gateway are all valid; know the complete association list.

```bash
az network public-ip create \
  --resource-group rg-shop-prod \
  --name pip-app01 \
  --sku Standard \
  --allocation-method Static \
  --zone 1 \
  --idle-timeout 4

az network public-ip prefix create \
  --resource-group rg-shop-prod \
  --name pfx-shop \
  --length 28 \
  --sku Standard
```

A **public IP prefix** reserves a contiguous block — useful for allow-listing partner firewalls.

> [!warning] Basic SKU is gone
> If an exam question offers "Basic public IP" as an option for a new deployment, it is wrong. Standard is the only supported SKU for new public IPs.

## 6. Public vs private, dynamic vs static

| | Private IP | Public IP |
|---|---|---|
| Reachable from internet | No | Yes (if allowed) |
| Assigned to | NIC, LB frontend, gateway | NIC, LB, App Gateway, VPN gateway |
| Allocation | Dynamic or static | Static (Standard) |
| Billed | No | Yes (per hour + data) |
| Use | Internal traffic | Inbound/outbound internet |

## 7. DDoS Protection

Azure has always-on **Basic DDoS protection** at the platform edge, free for every public IP. **DDoS Protection Standard** adds tuning and response for public-facing workloads.

| | Basic (platform) | Standard / IP Protection |
|---|---|---|
| Cost | Free | Paid (per VNet or per public IP) |
| Protection | Common volumetric attacks | Adaptive tuning, layer 3/4 attack mitigation |
| Telemetry | Limited | Metrics, attack analytics, diagnostic logs |
| Alerts | No | Yes (Azure Monitor) |
| Response team | No | **DDoS Rapid Response** |
| SLA / cost protection | No | Yes |
| Scope | All public IPs | A VNet (Network Protection) or individual public IPs (IP Protection) |

Enable it on the **VNet** that contains public IPs (portal: VNet → DDoS protection → Enable, or create a DDoS protection plan). It complements NSGs, Azure Firewall and WAF: DDoS absorbs volumetric floods, the firewall filters L3–L7, WAF handles HTTP attacks.

## 8. Planning IP addressing

Checklist:

- [ ] Get the on-prem address ranges and **do not overlap**.
- [ ] Allocate a /16 per VNet (or larger if growth is expected).
- [ ] Use /24 per subnet; reserve /26+ for gateways/firewalls/Bastion.
- [ ] Leave gaps between subnets for growth.
- [ ] Plan hub-spoke (shared services in hub, workloads in spokes).
- [ ] Plan private endpoints and service endpoints.
- [ ] Decide DNS: Azure-provided, custom, or Private DNS zones.
- [ ] Plan IPv6 dual-stack only if required.
- [ ] Document the IP plan — it becomes the source of truth for firewalls and peering.

Example plan:

```
Hub VNet        10.0.0.0/16
  GatewaySubnet 10.0.0.0/27
  AzureBastionSubnet 10.0.0.64/26
  AzureFirewallSubnet 10.0.0.128/26
  Shared services 10.0.1.0/24

Prod VNet       10.10.0.0/16
  web           10.10.1.0/24
  app           10.10.2.0/24
  data          10.10.3.0/24
  private-endpoints 10.10.4.0/24

Dev VNet        10.20.0.0/16
  ...
```

## 9. VNet vs on-premises network

| Feature | Azure VNet | On-prem |
|---|---|---|
| Structure | Flat, virtual | Hierarchical (core/distribution/access) |
| Provisioning | Seconds | Hardware lead time |
| Devices | Software-defined | Physical routers/switches |
| Segmentation | Subnets + NSGs | VLANs + firewalls |
| Scale | Elastic | Hardware-bound |
| Isolation | NSG, Azure Firewall, private endpoints | Firewall, VLAN, ACL |

## Exam traps

| Trap | Reality |
|---|---|
| "A /24 gives 256 usable IPs." | 251 — Azure reserves 5. |
| "A /29 is too small to exist." | /29 is the smallest allowed (3 usable). |
| "VNets span regions." | Regional; use peering for cross-region. |
| "A public IP is required for outbound internet." | VMs can use SNAT via a load balancer/NAT gateway; public IP is optional. |
| "Private IPs are always static." | Default is dynamic; use static for appliances/DNS. |
| "You can attach a public IP directly to a VM object." | It attaches to the NIC (or a load balancer frontend). |
| "Basic public IP is fine for new deployments." | Retired 30 Sep 2025. |
| "Subnets can be resized anytime." | Only when empty; otherwise recreate/migrate. |

## Exercises

### Exercise 1 — Subnet sizing
You need a subnet for 60 VMs, each with one IP, plus 10 spare addresses. Which prefix?

> [!success]- Solution
> 60 + 10 = 70 usable addresses. A /25 gives 123 usable (128 − 5), a /26 gives 59 (too small). Choose **/25** (e.g. `10.10.5.0/25`). Always add headroom for Azure reserves, scale-out and load balancer probes.

### Exercise 2 — Address plan
Design a VNet for a three-tier app with 200 web instances, 40 app instances, 10 database nodes, and a Bastion. Use one /16.

> [!success]- Solution
> ```
> 10.20.0.0/16
>   web        10.20.1.0/24  (251 usable; 200 instances fits, but leave room)
>   app        10.20.2.0/24  (40 instances)
>   data       10.20.3.0/24  (10 nodes)
>   AzureBastionSubnet 10.20.4.0/26
>   GatewaySubnet      10.20.4.64/27
>   private-endpoints  10.20.5.0/24
> ```
> If web needs to scale beyond 251, use a /23 (`10.20.2.0/23`) or split across two subnets. Reserve the rest for growth.

### Exercise 3 — Static vs dynamic
A domain controller VM must keep the same private IP after deallocation. What do you configure, and why?

> [!success]- Solution
> Set the NIC's private IP allocation to **Static** (or reserve it via a dynamic assignment that Azure keeps). Dynamic IPs can change after deallocate/start, which would break DNS records and replication. Document the IP and add it to DNS. Do not use a public IP for a domain controller.

### Exercise 4 — Public exposure
A VM needs to serve HTTP to the internet but should not be reachable on RDP. Which components?

> [!success]- Solution
> A **Standard public IP** on the NIC or a load balancer, an **NSG** allowing TCP 80 from the internet and denying 3389 (or allowing it only from Bastion), and **Azure Bastion** for management. Better: put the VM behind a load balancer/App Gateway and keep no public IP on the VM. Use Just-in-Time access or Bastion for RDP.

## References

- [Virtual network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [VNet FAQ](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq)
- [Public IP addresses](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)
- [Private IP addresses](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/private-ip-addresses)
- [Subnet planning](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-vnet-plan-design-arm)
- [Azure reserved IP addresses](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq#are-there-any-restrictions-on-using-ip-addresses-within-these-subnets)
- [Public IP SKU retirement](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-basic-upgrade-guidance)
- [DDoS Protection overview](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-overview)
- [DDoS Protection SKUs](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-sku-comparison)
