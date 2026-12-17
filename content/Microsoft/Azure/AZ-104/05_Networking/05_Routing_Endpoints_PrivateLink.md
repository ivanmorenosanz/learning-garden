---
tags: [azure, az-104, networking, routing, udr, service-endpoints, private-link, firewall]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 31.01–31.05, 36.01–36.03
  - https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview
  - https://learn.microsoft.com/en-us/azure/virtual-network/vnet-integration-for-azure-services
  - https://learn.microsoft.com/en-us/azure/private-link/private-link-overview
---

# 05 — Routing, service endpoints and Private Link

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 5 — Virtual networking|Networking]]

**In one sentence:** Azure routes traffic automatically with **system routes**, lets you override them with **UDRs**, and gives you two ways to reach PaaS privately — **service endpoints** (subnet identity, public IP) and **private endpoints** (private IP in your VNet).

## 1. System routes

Every subnet has system routes:

| Address prefix | Next hop | Meaning |
|---|---|---|
| VNet address space | `VirtualNetwork` | Traffic inside the VNet |
| `0.0.0.0/0` | `Internet` | Default route to the internet |
| `10.0.0.0/8` | `None` | RFC1918 not routed by default |
| `172.16.0.0/12` | `None` | RFC1918 |
| `192.168.0.0/16` | `None` | RFC1918 |
| `100.64.0.0/10` | `None` | Carrier-grade NAT |
| Peered VNet prefix | `VNetPeering` | Peered VNet |
| On-prem prefix (BGP) | `VirtualNetworkGateway` | VPN/ExpressRoute |
| Service endpoint prefix | `VirtualNetworkServiceEndpoint` | PaaS via service endpoint |

> [!info] Why are RFC1918 ranges `None`?
> Azure does not route private ranges by default because they may overlap with your on-prem network. You must add a UDR or gateway route if you need them.

## 2. Route selection

When multiple routes match a destination:

1. **Longest prefix match** wins (`10.0.1.0/24` beats `10.0.0.0/16`).
2. If prefixes are equal: **UDR > BGP > system route**.
3. If still equal, Azure picks one deterministically (documented behaviour).

This order is a favourite exam question: a UDR with `0.0.0.0/0` overrides the system internet route even if BGP advertises a default.

## 3. User-defined routes (UDR)

A route table contains routes and is associated with **subnets** (one table per subnet, one table can serve many subnets).

| Next hop type | Meaning |
|---|---|
| `VirtualNetwork` | Within the VNet |
| `Internet` | Public internet |
| `VirtualNetworkGateway` | VPN/ExpressRoute gateway |
| `VirtualAppliance` | An NVA/firewall private IP (IP forwarding required) |
| `None` | Drop traffic (black hole) |

```bash
az network route-table create \
  --resource-group rg-shop-prod \
  --name rt-app \
  --disable-bgp-route-propagation false

# Send all internet-bound traffic to the hub firewall
az network route-table route create \
  --resource-group rg-shop-prod \
  --route-table-name rt-app \
  --name default-to-firewall \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.0.1.4

# Blackhole a specific subnet
az network route-table route create \
  --resource-group rg-shop-prod \
  --route-table-name rt-app \
  --name block-dev \
  --address-prefix 10.99.0.0/16 \
  --next-hop-type None

# Associate with a subnet
az network vnet subnet update \
  --resource-group rg-shop-prod \
  --vnet-name vnet-spoke1 \
  --name app \
  --route-table rt-app
```

### Forced tunneling

Send all internet-bound traffic to on-prem or a firewall:

```
0.0.0.0/0 -> VirtualNetworkGateway (VPN/ExpressRoute)
```

or

```
0.0.0.0/0 -> VirtualAppliance <firewall IP>
```

For gateway forced tunneling, the on-prem device must advertise `0.0.0.0/0` (or you use a UDR to the gateway). Check that the gateway subnet has no NSG/UDR that breaks it.

## 4. Network virtual appliances (NVAs)

An NVA is a VM that routes/filters traffic (firewall, router, WAF, SD-WAN).

Requirements:

- NIC **IP forwarding** enabled.
- The NVA's guest OS must route (iptables, routing service, etc.).
- UDRs on the source subnets point to the NVA's private IP.
- NSGs must allow traffic to/from the NVA.
- Avoid **asymmetric routing**: return traffic must take the same path, or stateful firewalls drop it.

```bash
az network nic update \
  --resource-group rg-shop-prod \
  --name nic-nva \
  --ip-forwarding true
```

> [!warning] Azure Firewall is not an NVA
> Azure Firewall is a managed PaaS firewall in a dedicated `AzureFirewallSubnet`; you don't manage the VM. NVAs are IaaS and you own patching/HA. Both can be the next hop of a UDR.

## 5. Service endpoints

A service endpoint extends your **VNet identity** to a PaaS service over the Microsoft backbone.

How it works:

1. Enable the service endpoint on a **subnet** (e.g. `Microsoft.Storage`).
2. The PaaS firewall allows that **VNet/subnet**.
3. Traffic from the subnet to the PaaS service uses the Azure backbone.
4. The PaaS service still has a **public IP** and the source appears as the subnet's private IP (via the endpoint).

```bash
az network vnet subnet update \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --name app \
  --service-endpoints Microsoft.Storage

az storage account update \
  --name stshopprod001 \
  --resource-group rg-shop-prod \
  --default-action Deny \
  --bypass AzureServices

az storage account network-rule add \
  --account-name stshopprod001 \
  --resource-group rg-shop-prod \
  --vnet-name vnet-shop-prod \
  --subnet app
```

Limitations:

- Not available from **on-premises** (the subnet identity doesn't extend over VPN/ER).
- The PaaS service still uses a public endpoint; DNS resolves to public IP.
- Regional; not all services support it.
- Free.

A **service endpoint policy** can further restrict egress from the subnet to specific PaaS accounts. Endpoint = network path and subnet identity; policy = which destination service resources are allowed. Dump Q067/Q082 test this distinction.

## 6. Private Link and private endpoints

A **private endpoint** is a NIC in your subnet with a private IP for a PaaS service (or your own service via Private Link Service).

```mermaid
flowchart LR
  VM["VM 10.10.2.4"] --> PE["Private endpoint<br/>10.10.4.5"]
  PE -->|Private Link| SA["Storage account<br/>(public access disabled)"]
```

How it works:

1. Create a private endpoint for a **sub-resource** (e.g. `blob`, `file`, `sqlServer`).
2. Azure creates a NIC with a private IP in your subnet.
3. DNS: a `privatelink.*` zone maps the public name to the private IP.
4. Disable public access on the PaaS service.
5. Approve the connection if it crosses subscriptions/tenants and the provider requires manual approval.
6. If the private-endpoint subnet must enforce NSG or firewall rules, enable **network policies** on that subnet; private endpoints otherwise bypass subnet network policies by default.

The private endpoint targets a **sub-resource** (`group-id`), not the whole service: for example `blob`, `file`, `sqlServer`, `vault`, `sites`. One PaaS resource can need several private endpoints and several `privatelink` DNS zones.

```bash
az network private-endpoint create \
  --resource-group rg-shop-prod \
  --name pe-stshopprod001-blob \
  --vnet-name vnet-shop-prod \
  --subnet private-endpoints \
  --private-connection-resource-id <storage-account-id> \
  --group-id blob \
  --connection-name conn-stshopprod001-blob

az network private-dns zone create \
  --resource-group rg-shop-prod \
  --name privatelink.blob.core.windows.net

az network private-dns link vnet create \
  --resource-group rg-shop-prod \
  --zone-name privatelink.blob.core.windows.net \
  --name link-prod \
  --virtual-network vnet-shop-prod \
  --registration-enabled false
```

### Service endpoint vs private endpoint

| | Service endpoint | Private endpoint |
|---|---|---|
| Private IP in VNet | No | **Yes** |
| PaaS public endpoint | Still used | Can be disabled |
| On-prem access | No | Yes (via VPN/ER + DNS) |
| DNS changes | No | Yes (privatelink zone) |
| Cost | Free | Paid (per endpoint + data) |
| Granularity | Subnet/service | Resource/sub-resource |
| Cross-tenant | No | Yes (approval) |
| Use | Simple lockdown | True private access |

> [!tip] Expert corner — when to choose which
> Use **service endpoints** for simple, same-region, Azure-only access with minimal cost. Use **private endpoints** when you need on-prem access, no public exposure, cross-tenant access, or per-resource granularity. Many landing zones standardise on private endpoints and disable public access entirely.

## 7. Hybrid connectivity: VPN Gateway and ExpressRoute

Most real environments connect Azure to on-premises. Two services do that:

| | VPN Gateway | ExpressRoute |
|---|---|---|
| Transport | Encrypted IPsec over the internet | Private dedicated circuit (carrier) |
| Bandwidth | Gateway SKU-dependent (up to ~10 Gbps) | 50 Mbps – 100 Gbps |
| Latency | Internet-dependent | Predictable |
| SLA | 99.95% (active-active, zone-redundant where supported) | 99.95% |
| Encryption | IPsec | Not encrypted by default (use MACsec/VPN over ER if required) |
| Use | Quick, cheap, small sites | Regulated/large workloads, predictable performance |

**VPN Gateway** components:

- `GatewaySubnet` in the VNet (/27+).
- **Virtual network gateway** (the Azure side).
- **Local network gateway** (the on-prem address space + public IP).
- **Connection** (shared key/IPsec policy).
- **BGP** optional, for dynamic routing and failover.
- **Route-based** gateway for point-to-site, multi-site and most modern designs; **policy-based** is the older IKEv1 site-to-site model.
- Modes: site-to-site (S2S), point-to-site (P2S — Entra ID, certificate or RADIUS), VNet-to-VNet.
- Active-active gateways or zone-redundant SKUs for HA; a single gateway is a single point of failure.

**ExpressRoute** components:

- **Circuit** (provider-provisioned, ExpressRoute Direct or partner).
- **Peering**: private (VNet), Microsoft (M365/Azure public services), public (legacy).
- **ExpressRoute gateway** in `GatewaySubnet`; choose a SKU that supports required features such as FastPath or zone redundancy.
- **Connection** between the circuit and the gateway.
- Redundancy: two circuits/locations for the advertised 99.95% SLA.

Both gateways can coexist; a VNet can have **one** gateway of each type. If VPN and ExpressRoute advertise the same prefix, ExpressRoute is preferred by default. Use **gateway transit** on peering so spokes share the hub gateway (see [[04_VNet_Peering|Peering]]).

> [!warning] Gateway troubleshooting basics
> Check the `GatewaySubnet` (no NSG/UDR that breaks it), the shared key/IPsec parameters, BGP ASN/peer IP, on-prem firewall rules (UDP 500/4500, ESP), and the connection status. A single gateway is a single point of failure; use active-active or dual circuits for production.

## 8. Azure Firewall (context)

| Feature | Detail |
|---|---|
| Type | Managed, stateful, L3–L7 |
| Subnet | `AzureFirewallSubnet` /26 |
| Rules | Network (L3/L4), application (FQDN), NAT (DNAT) |
| Threat intelligence | Built-in feed, alert/deny |
| Premium | TLS inspection, IDPS, URL filtering |
| Policy | Azure Firewall Policy (central governance) |
| HA | Built-in, zone-redundant |

Use it as the **next hop** for spoke UDRs to centralise egress and inspect traffic. It is not free; design the hub-spoke cost model.

## Exam traps

| Trap | Reality |
|---|---|
| "System routes always win." | A UDR with the same prefix wins over system/BGP. |
| "Longest prefix loses to route source." | Longest prefix is evaluated first; source only breaks ties. |
| "Service endpoints give a private IP." | No; the PaaS service keeps its public IP. |
| "Service endpoints work from on-prem." | No; use private endpoints/VPN. |
| "Private endpoints work without DNS." | The public name must resolve to the private IP via a privatelink zone. |
| "UDR next hop `VirtualAppliance` needs no IP forwarding." | The NVA NIC must have IP forwarding enabled. |
| "You can associate multiple route tables to one subnet." | One route table per subnet. |
| "Azure Firewall is an NVA you patch." | It is a managed service. |

## Exercises

### Exercise 1 — Forced tunneling
All internet traffic from a spoke must go through a hub firewall at `10.0.1.4`. Write the route and the peering/NVA requirements.

> [!success]- Solution
> Create a route table with `0.0.0.0/0 → VirtualAppliance 10.0.1.4`, associate it with the spoke subnets, and ensure the hub firewall is reachable via peering (`Allow forwarded traffic` on the relevant peering if the firewall is in the hub). Enable IP forwarding on the firewall/NVA. Add firewall rules for allowed destinations. Check return routing so traffic is symmetric.

### Exercise 2 — Service endpoint or private endpoint?
A storage account must be reachable only from a VNet and from on-premises servers over ExpressRoute. Which option?

> [!success]- Solution
> **Private endpoint**. Service endpoints do not extend to on-premises. Deploy the private endpoint in a subnet, link the `privatelink.blob.core.windows.net` zone to the VNet, configure on-prem DNS conditional forwarding to Azure DNS/Resolver, and disable public access. Grant data-plane RBAC to the on-prem identity (or use a SAS).

### Exercise 3 — Route selection
A subnet has a UDR `10.0.0.0/16 → VirtualAppliance 10.0.1.4` and a BGP route `10.0.1.0/24 → VirtualNetworkGateway`. Where does traffic to `10.0.1.10` go?

> [!success]- Solution
> To the **VirtualNetworkGateway**, because `10.0.1.0/24` is a longer prefix than `10.0.0.0/16`. Longest prefix wins before route source. If both routes had the same prefix, the UDR would win.

### Exercise 4 — Blackhole
You need to block traffic to a specific partner subnet `10.99.0.0/16` while allowing everything else. What route?

> [!success]- Solution
> Add a UDR `10.99.0.0/16 → None` on the relevant subnets. `None` drops the traffic. Confirm no more-specific route overrides it. This is a routing control, not a security boundary — pair it with NSG/firewall rules.

## References

- [UDR overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Route selection](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#how-azure-selects-a-route)
- [Service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)
- [Private Link](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview)
- [Private endpoint DNS](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
- [Azure Firewall](https://learn.microsoft.com/en-us/azure/firewall/overview)
- [NVA overview](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/dmz/nva-ha)
- [VPN Gateway overview](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways)
- [ExpressRoute overview](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction)
- [ExpressRoute and VPN coexistence](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-coexist-resource-manager)
