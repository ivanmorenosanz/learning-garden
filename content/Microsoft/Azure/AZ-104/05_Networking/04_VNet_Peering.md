---
tags: [azure, az-104, networking, peering, hub-spoke]
created: 2026-10-21
source:
  - AZ-104 course modules 30.01–30.04, 35.01–35.04
  - https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
  - https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/hub-spoke
---

# 04 — Virtual network peering

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 5 — Virtual networking|Networking]]

**In one sentence:** Peering connects two VNets over Microsoft's private backbone so resources communicate by private IP — with **no gateways, no public internet, and no transitivity**.

## 1. What peering gives you

- Private, low-latency connectivity between VNets.
- Same region or **cross-region** (global peering).
- Same subscription, different subscription, or different tenant.
- Traffic stays on the Microsoft backbone (not the public internet).
- No VPN/ExpressRoute required.

```mermaid
flowchart LR
  A["VNet A<br/>10.0.0.0/16"] <-->|peering| B["VNet B<br/>10.1.0.0/16"]
  B <-->|peering| C["VNet C<br/>10.2.0.0/16"]
```

A and C are **not** connected; the dotted line in the text above is the missing transit path.

## 2. Requirements

| Requirement | Detail |
|---|---|
| Address spaces | Must **not overlap** |
| Direction | Peering is **reciprocal** — create one from A→B and one from B→A |
| State | Each side shows `Initiated` until the other side is created, then `Connected` |
| Permissions | Network Contributor (or equivalent) on both VNets |
| Region | Same or different (global peering) |
| Subscription/tenant | Supported with cross-scope permissions |
| Gateways | Optional gateway transit (see below) |

## 3. Peering settings

Each peering has four switches:

| Setting | Side | Meaning |
|---|---|---|
| **Allow virtual network access** | Both | Allow traffic between the VNets (default on) |
| **Allow forwarded traffic** | Receiver | Accept traffic forwarded by an NVA in the remote VNet |
| **Allow gateway transit** | Hub | Let the remote VNet use this VNet's VPN/ExpressRoute gateway |
| **Use remote gateways** | Spoke | Use the remote VNet's gateway |

### Gateway transit

```mermaid
flowchart TD
  ONP["On-premises"] -->|VPN/ExpressRoute| GW["Hub VNet<br/>GatewaySubnet"]
  GW --> H["Hub VNet"]
  H <-->|peering: allow gateway transit| S1["Spoke 1"]
  H <-->|peering: use remote gateways| S2["Spoke 2"]
```

- The hub has the VPN/ExpressRoute gateway.
- Hub peering: **Allow gateway transit = true**.
- Spoke peering: **Use remote gateways = true**.
- Both settings must be consistent; otherwise the spoke ignores the gateway.
- A VNet can use only **one** remote gateway.

## 4. Non-transitivity and service chaining

Peering is **not transitive**:

```
A ↔ B, B ↔ C  ⇒  A cannot reach C through B by default
```

Options for spoke-to-spoke:

1. **Full mesh** — peer every spoke to every spoke (scales poorly).
2. **Hub-and-spoke with an NVA/Azure Firewall** — spokes send traffic to the hub via **UDR**, the firewall forwards it to the other spoke.
3. **Azure Virtual WAN** — managed hub transit at scale.

Service chaining example:

```
Spoke subnet route table:
  10.2.0.0/16 -> VirtualAppliance 10.0.1.4 (hub firewall)
```

On the firewall, allow spoke-to-spoke traffic. On the peering, enable **Allow forwarded traffic** where needed.

> [!warning] Peering + UDR
> A UDR with next hop `VirtualAppliance` requires the NVA's NIC IP and IP forwarding enabled on the NVA. If the NVA is in a peered VNet, the peering must allow forwarded traffic.

## 5. Create peering

Portal: VNet → **Peerings → Add** → remote VNet → configure the four switches → repeat on the remote VNet.

CLI:

```bash
# Create two VNets
az network vnet create -g rg-shop-prod -n vnet-hub \
  --address-prefixes 10.0.0.0/16 --subnet-name GatewaySubnet --subnet-prefixes 10.0.0.0/27

az network vnet create -g rg-shop-prod -n vnet-spoke1 \
  --address-prefixes 10.1.0.0/16 --subnet-name app --subnet-prefixes 10.1.1.0/24

# Get IDs
HUB_ID=$(az network vnet show -g rg-shop-prod -n vnet-hub --query id -o tsv)
SPOKE_ID=$(az network vnet show -g rg-shop-prod -n vnet-spoke1 --query id -o tsv)

# Hub -> spoke (allow gateway transit)
az network vnet peering create \
  -g rg-shop-prod -n hub-to-spoke1 \
  --vnet-name vnet-hub --remote-vnet $SPOKE_ID \
  --allow-vnet-access --allow-gateway-transit

# Spoke -> hub (use remote gateways)
az network vnet peering create \
  -g rg-shop-prod -n spoke1-to-hub \
  --vnet-name vnet-spoke1 --remote-vnet $HUB_ID \
  --allow-vnet-access --use-remote-gateways

# Verify
az network vnet peering show -g rg-shop-prod -n hub-to-spoke1 \
  --vnet-name vnet-hub --query peeringState
```

## 6. Cross-subscription and cross-tenant

- Cross-subscription: you need permissions on both subscriptions; use the full resource ID of the remote VNet.
- Cross-tenant: both tenants must grant the peering principal permissions; use `az network vnet peering create --remote-vnet <full-id>` and complete the reciprocal peering in the other tenant.
- Cross-region global peering is billed for data transfer in both directions.

## 7. Peering vs VPN vs ExpressRoute

| | Peering | VPN Gateway | ExpressRoute |
|---|---|---|---|
| Connects | VNet ↔ VNet | VNet ↔ on-prem/other VNet | VNet ↔ on-prem |
| Transport | Microsoft backbone | Encrypted over internet | Private circuit |
| Latency | Low | Internet-dependent | Predictable |
| Bandwidth | High | Gateway SKU-dependent | Up to 100 Gbps |
| Cost | Data transfer | Gateway + egress | Circuit + gateway |
| Transitive | No | With BGP/NVA | With BGP |
| Encryption | Backbone-private, not end-to-end encrypted | IPsec | Private, not encrypted by default |

## 8. Troubleshooting checklist

1. Is the peering state **Connected** on **both** sides?
2. Do the address spaces overlap? (Peering creation would fail.)
3. Is `Allow virtual network access` enabled on both sides?
4. Is an NSG blocking traffic? (Peering does not bypass NSGs.)
5. Is a UDR sending traffic to a firewall/NVA that drops it?
6. For gateway transit: is `Allow gateway transit` set on the hub and `Use remote gateways` on the spoke?
7. Is the NVA's IP forwarding enabled?
8. Are you testing by private IP (not public/DNS)?
9. Is the destination listening and the guest firewall open?

## Exam traps

| Trap | Reality |
|---|---|
| "Peering is transitive." | No; A↔B and B↔C does not connect A↔C. |
| "Creating one peering is enough." | Both directions are required. |
| "Peering requires a VPN gateway." | No; it is direct backbone connectivity. |
| "Peered VNets can overlap." | No; overlapping address spaces cannot peer. |
| "Peering bypasses NSGs." | No; NSGs still apply. |
| "Gateway transit works with one setting." | Both sides must be configured consistently. |
| "Global peering is a VPN." | No; it is backbone peering across regions. |
| "Deleting one side cleans up both." | The other side remains disconnected/Initiated. |

## Exercises

### Exercise 1 — Hub and spoke
Design connectivity for 20 spokes, one shared VPN gateway, and central egress through Azure Firewall. Which peerings and settings?

> [!success]- Solution
> Peer each spoke to the hub (two peerings per spoke). Hub side: **Allow gateway transit** + **Allow forwarded traffic**. Spoke side: **Use remote gateways** + **Allow forwarded traffic**. Add a UDR on each spoke subnet: `0.0.0.0/0 → VirtualAppliance <firewall private IP>` and `10.0.0.0/16 → VirtualAppliance`. Do **not** peer spokes to each other; the firewall handles transit. Enable IP forwarding on the firewall/NVA. For internet egress, the firewall SNATs.

### Exercise 2 — Spoke-to-spoke
Two spokes must communicate, but the security team forbids full mesh. How?

> [!success]- Solution
> Keep the hub-spoke peerings and route spoke-to-spoke traffic through the hub **Azure Firewall/NVA** using UDRs (`10.2.0.0/16 → VirtualAppliance <hub firewall IP>`). Enable **Allow forwarded traffic** on the relevant peerings and IP forwarding on the NVA. Add firewall rules allowing the source/destination. This keeps a single inspection point and avoids N² peerings.

### Exercise 3 — Gateway transit fails
A spoke has `Use remote gateways` enabled, but on-prem routes don't reach it. What do you check?

> [!success]- Solution
> Check that the **hub peering** has `Allow gateway transit` enabled, the hub has a VPN/ExpressRoute gateway in `GatewaySubnet`, the spoke has no gateway of its own, and the on-prem router advertises/accepts the spoke address space. Also check NSGs/UDRs on the spoke and that the gateway is connected. Both peering settings must match.

### Exercise 4 — Cross-tenant
Two companies want to peer their VNets without merging tenants. What is required?

> [!success]- Solution
> Cross-tenant peering: each tenant grants the appropriate guest/user permissions on its VNet, and each side creates a peering to the other VNet's **full resource ID**. The reciprocal peering must be created in the other tenant. Address spaces must not overlap, and NSGs/UDRs apply. Document ownership and cost (data transfer).

## References

- [Peering overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Create peering](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-connect-virtual-networks-portal)
- [Gateway transit](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-peering-gateway-transit)
- [Hub-spoke architecture](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/hub-spoke)
- [Cross-tenant peering](https://learn.microsoft.com/en-us/azure/virtual-network/create-peering-different-subscriptions)
- [Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about)
