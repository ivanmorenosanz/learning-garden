---
tags: [az-104, exam-dump]
domain: "04_Networking"
topic: "VPN, gateways and ExpressRoute"
questions: 35
entries: 30
qnums: [71, 89, 118, 121, 127, 152, 161, 178, 185, 189, 191, 201, 292, 294, 302, 314, 338, 353, 359, 389, 405, 406, 407, 452, 455, 484, 502, 514, 527, 590]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# VPN, gateways and ExpressRoute

**30 questions** · Dump Q71–Q590 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Integrity notes
> Q071 appeared twice verbatim and is now stored once. Q089's contradictory service-endpoint/private-endpoint variants are consolidated into one contested entry. Q118 is ambiguous against current public-IP association targets.

---

## Q071 - connection monitor onprem agent

You have an Azure subscription that contains a virtual machine named VM1.
You have an on-premises datacenter that contains a domain controller named DC1. ExpressRoute is used to connect the on-premises datacenter to Azure.
You need to use Connection Monitor to identify network latency between VM1 and DC1.
What should you install on DC1?

- **A.** the Azure Connected Machine agent for Azure Arc-enabled servers
- **B.** the Azure Network Watcher Agent virtual machine extension
- **C.** the Log Analytics agent
- **D.** an Azure Monitor agent extension

**D.** an Azure Monitor agent extension
**Why:** Connection Monitor's on-premises monitoring is powered by the **Azure Monitor Agent**: Microsoft's dedicated page states the flow as (1) Arc-enable the host with the Connected Machine agent, then (2) **"Install Azure Monitor agent to enable the Network Watcher extension"** — AMA collects the connectivity-check telemetry. The **Log Analytics agent is no longer supported** for Connection Monitor sources. *Caveat:* the Connected Machine agent (A) is the required first prerequisite on a non-Azure machine, so some sources argue for A; the dump's and the community's dominant answer is D, and the agent that actually performs the monitoring is AMA.

- **A.** The Azure Connected Machine agent only onboard-boards DC1 for management ("it doesn't deliver any other functionality, and it doesn't replace Azure Monitor agent") — the monitoring checks still require AMA.
- **B.** The Network Watcher Agent VM extension can only be installed on **Azure VMs**, not on on-premises machines.
- **C.** The legacy Log Analytics agent is deprecated and explicitly no longer supported for monitoring on-premises machines with Connection Monitor.

- https://learn.microsoft.com/en-us/azure/network-watcher/azure-monitor-agent-with-connection-monitor
- https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview

---

## Q089 — Traffic from VM1 to storage1 over the Microsoft backbone (forced tunneling) ⚠️ CONTESTED

Your on-premises network contains a VPN gateway.
You have an Azure subscription that contains the resources shown in the following table.

![[37_18df523f-63f1-4c3c-957c-45197de3084e.png]]

| Name | Type | Description |
|---|---|---|
| vgw1 | Virtual network gateway | Gateway for Site-to-Site VPN to the on-premises network |
| storage1 | Storage account | Standard performance tier |
| Vnet1 | Virtual network | Enabled forced tunneling |
| VM1 | Virtual machine | Connected to Vnet1 |

You need to ensure that all the traffic from VM1 to storage1 travels across the Microsoft backbone network.
What should you configure?

> [!warning] ⚠️ Contested item — the dump itself contains contradictory variants
> This identical question appears **5 times** in the dump with two different answer keys:
> **Q89, Q156, Q606** → "private endpoints" · **Q90, Q98** → "service endpoints".
> Both technically keep VM→storage traffic on the Microsoft backbone. Primary answer: **service endpoints** (exam-era key; works without DNS changes and bypasses forced tunneling). Newer dumps and lab reports key **private endpoints** — know both.

**B. service endpoints** *(dump variants Q90/Q98)*
**Why:** Forced tunneling on Vnet1 creates a `0.0.0.0/0` route through the S2S VPN (vgw1) to on-premises. A **Microsoft.Storage service endpoint** on the subnet inserts a **more-specific system route** for the storage service's public prefixes, so storage traffic flows **directly over the Microsoft backbone and bypasses forced tunneling** — with **no DNS changes needed**. "Travels across the Microsoft backbone network" is verbatim service-endpoints doc language.

**Why "private endpoints" is also defensible** *(dump variants Q89/Q156/Q606)*: a private endpoint gives storage1 a private IP in the VNet and that traffic stays on the backbone (Private Link doc: "Traffic between your virtual network and the service travels the Microsoft backbone network"). Caveat: it only works if storage1's DNS name resolves to the private IP (private DNS zone); otherwise VM1→storage1 still resolves to the public IP and gets dragged into the forced-tunnel route.

**Why the others are wrong (both variants):**
- **Azure AD Application Proxy** — publishes on-premises web apps for remote users; unrelated to VM→storage routing.
- **An NSG** — filters (allow/deny) traffic; it cannot change the routing path, so storage traffic would still traverse the forced-tunnel route.
- **Azure Firewall** — inspects/filters egress but does not remove the forced-tunnel default route for storage traffic.
- **Azure Peering Service** — optimizes connectivity quality from **customer premises** to Microsoft edge; does not affect intra-Azure VM-to-storage traffic.

- [Virtual network service endpoints overview](https://learn.microsoft.com/azure/virtual-network/virtual-network-service-endpoints-overview)
- [Azure Private Link overview](https://learn.microsoft.com/azure/private-link/private-link-overview)

## Q118 - public-ip-association

You have an Azure subscription that contains the resources shown in the following table.

![[65_abe28971-9d9e-47b4-846e-cb3df7ada78a.png]]

| Name | Type |
|---|---|
| VM1 | Virtual machine |
| VNet1 | Virtual network |
| NIC1 | Network interface |
| LB1 | Load balancer |
| VPN1 | Virtual network gateway |

You create a public IP address named IP1.
Which two resources can you associate to IP1? Each correct answer presents a complete solution.
NOTE: Each correct selection is worth one point.

- **A.** VM1
- **B.** LB1
- **C.** NIC1
- **D.** VPN1
- **E.** VNet1

**BC.** LB1 and NIC1 *(dump key)*

> [!warning] Ambiguous as written
> Current Azure can associate a public IP with **LB1, NIC1 and VPN1** (gateway IP configuration), among other resources. The question asks for exactly two but provides three valid targets. The dump key BC reflects an older/narrower reading. For a current question, either ask for **three** answers (B/C/D) or restrict the wording to **NIC IP configuration and public Load Balancer frontend**.

**Why:** A public IP attaches to a NIC's IP configuration, a public Load Balancer frontend, or a VPN/ExpressRoute gateway IP configuration. It never attaches directly to the VM or VNet object.

- **A. VM1** — a public IP is never attached to the VM object itself; it attaches to the NIC's IP configuration, which is already covered by choice C.
- **D. VPN1** — valid in current Azure: a VPN/ExpressRoute gateway has a public IP association on its gateway IP configuration. It is excluded only by the dump's older two-answer key.
- **E. VNet1** — virtual networks never have public IPs; private addressing only.

- [Public IP addresses overview (what they associate with)](https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-addresses)
- [Associate a public IP to a NIC IP configuration](https://learn.microsoft.com/azure/virtual-network/ip-services/virtual-network-network-interface-addresses)

---

## Q121 - route-table-next-hop-virtual-appliance

You have an Azure subscription.
You create a routing table named RT1.
You need to add a route to RT1 that specifies the next hop IP address.
Which next hop type should you select?

- **A.** Internet
- **B.** Virtual network gateway
- **C.** Virtual network
- **D.** Virtual appliance

**D.** Virtual appliance
**Why:** The "Virtual appliance" next hop type is the only user-defined route (UDR) next hop that takes a manually specified IP address (the private IP of a Network Virtual Appliance such as a firewall). When you select *Virtual appliance* in the Azure portal route form, an extra **Next hop IP address** field appears and is mandatory. All other next hop types reference an Azure resource or a predefined behavior and do not accept a typed-in IP address.

- **A.** *Internet* routes matching traffic to the public Internet endpoint managed by Azure — no IP address is specified.
- **B.** *Virtual network gateway* sends traffic to an existing VPN/ExpressRoute gateway in the VNet — you select the gateway, not an IP.
- **C.** *Virtual network* keeps traffic inside the address ranges defined by the virtual network — no IP address is entered.

- [User-defined routes (UDR) and next hop types in Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Add, change, or delete a route table using the Azure portal](https://learn.microsoft.com/en-us/azure/virtual-network/manage-route-table)

---

## Q127 - nva-inspection-route-table

You have an Azure subscription that contains two peered virtual networks named VNet1 and VNet2.
You have a Network Virtual Appliance (NVA) named NetVA1.
You need to ensure that the traffic from VNet1 to VNet2 is inspected by using NetVA1.
What should you use?

- **A.** a local network gateway
- **B.** a route table that has custom routes
- **C.** a service endpoint
- **D.** IP address reservations

**B.** a route table that has custom routes
**Why:** Azure VMs route traffic by default directly over the peering. To force inter-VNet traffic through the appliance, you create custom user-defined routes (typically the **0.0.0.0/0** or VNet2 address prefix routes with next hop **Virtual appliance** = NetVA1's private IP) and associate them with VNet1's subnets — this is the documented "service chaining" pattern. You must also ensure the peerings allow forwarded traffic.

- **A.** A local network gateway represents an on-premises site for VPN/ExpressRoute connectivity — irrelevant between two VNets.
- **C.** A service endpoint tunnels traffic to a specific Azure PaaS service (storage, SQL, etc.) and cannot route VNet-to-VNet traffic.
- **D.** IP address reservations simply reserve IP addresses; they have no routing effect.

- [Virtual network traffic routing — user-defined routes and next hop types](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)

---

## Q152 - on-prem-access-vnet2-minimize-costs

You have an Azure subscription that contains two peered virtual networks named VNet1 and VNet2. VNet1 has a VPN gateway that uses static routing.
The on-premises network has a VPN connection that uses the VPN gateway of VNet1.
You need to configure access for users on the on-premises network to connect to a virtual machine on VNet2. The solution must minimize costs.
Which type of connectivity should you use?

- **A.** Azure Firewall with a private IP address
- **B.** service chaining and user-defined routes (UDRs)
- **C.** Azure Application Gateway
- **D.** ExpressRoute circuits to VNet2

**B.** service chaining and user-defined routes (UDRs)
**Why:** The cheapest path is to keep using the existing VNet1 VPN gateway and VNet peering: configure the peerings with gateway transit/forwarded traffic and apply **user-defined routes** so on-premises traffic entering VNet1 is forwarded ("service chained") to VNet2's VM — no new gateway, firewall, or circuit. Azure Firewall adds cost, Application Gateway is a Layer-7 web load balancer (not an any-protocol access path), and ExpressRoute circuits to VNet2 would be a much more expensive new connection.

- **A.** Azure Firewall is premium-priced and unnecessary for simple peered-network forwarding.
- **C.** Application Gateway only serves HTTP(S) web traffic and cannot provide general VM connectivity.
- **D.** ExpressRoute is the most expensive option and is not needed for access to a single peered VNet.

- [Virtual network traffic routing — UDRs, next hops, and service chaining with peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [VPN gateway overview — about VPN gateways](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways)

---

## Q161 - p2s-route-based-gateway

You have an Azure subscription that contains a policy-based virtual network gateway named GW1 and a virtual network named VNet1.

You need to ensure that you can configure a point-to-site connection from an on-premises computer to VNet1.

Which two actions should you perform? Each correct answer presents part of the solution.

- **A.** Add a service endpoint to VNet1
- **B.** Reset GW1
- **C.** Create a route-based virtual network gateway
- **D.** Add a connection to GW1
- **E.** Delete GW1
- **F.** Add a public IP address space to VNet1

**C and E.** Create a route-based virtual network gateway, and delete GW1.
**Why:** Point-to-site (P2S) VPN connections are supported **only** by **route-based** virtual network gateways — a policy-based gateway cannot accept P2S connections. A virtual network can contain only **one** virtual network gateway, so the existing policy-based GW1 must be deleted (E) before a new route-based gateway (C) can be created in VNet1. P2S is then configured directly on the new gateway (no connection object needed).

- **A.** Service endpoints extend VNet reachability to Azure PaaS services (e.g., Storage, SQL) over the Azure backbone. They do nothing for VPN connectivity from a remote computer into the VNet.
- **B.** Resetting GW1 regenerates the gateway's configuration/tunnel setup, but the gateway remains **policy-based**, which still cannot support P2S.
- **D.** Connection resources link a gateway to a local network gateway (site-to-site) or to another gateway (VNet-to-VNet). P2S connections are configured on the gateway itself and do not use a connection object.
- **F.** Gateways already use a dedicated public IP address; adding "a public IP address space" to the VNet has no effect on gateway or P2S capability.

- [About VPN gateway settings — VPN type: policy-based vs route-based](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings)
- [About point-to-site VPN](https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about)

---

## Q178 - reinstall-vpn-client

You have an Azure subscription named Subscription1 that contains two Azure virtual networks named VNet1 and VNet2. VNet1 contains a VPN gateway named VPNGW1 that uses static routing. There is a site-to-site VPN connection between your on-premises network and VNet1.

On a computer named Client1 that runs Windows 10, you configure a point-to-site VPN connection to VNet1.

You configure virtual network peering between VNet1 and VNet2. You verify that you can connect to VNet2 from the on-premises network. **Client1 is unable to connect to VNet2.**

You need to ensure that you can connect Client1 to VNet2.

What should you do?

- **A.** Download and re-install the VPN client configuration package on Client1.
- **B.** Select Allow gateway transit on VNet1.
- **C.** Select Allow gateway transit on VNet2.
- **D.** Enable BGP on VPNGW1

**A.** Download and re-install the VPN client configuration package on Client1.
**Why:** A point-to-site client only routes traffic for the address spaces baked into its VPN client configuration package. When a **new peering** is added, Client1's installed package still has no route for VNet2 — the S2S side works because the gateway learns/uses the peered routes, but the P2S client profile is stale. Re-downloading and re-installing the VPN client configuration package refreshes Client1's routes so VNet2 becomes reachable through the peering.

- **B.** "Allow gateway transit" on VNet1 lets the **peer** (VNet2) use VNet1's gateway for its own outbound connectivity — it isn't what's missing for P2S clients to traverse the peering, and S2S access to VNet2 already works.
- **C.** "Allow gateway transit" on VNet2 would be relevant if VNet2's resources needed to use a gateway — Client1 already uses the gateway in VNet1.
- **D.** Enabling BGP would require reconfiguring the S2S setup and isn't required for P2S clients to learn peered routes; the fix is refreshing the client package.

> [!info]- Also appears as **Q531** with reordered options — its marked answer **C** = same option.

- [About point-to-site routing](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-point-to-site-routing)
- [Create a point-to-site VPN connection (portal)](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal)

---

## Q185 - nsg-deny-rdp-internet

You have the Azure virtual network named VNet1 that contains a subnet named Subnet1. Subnet1 contains three Azure virtual machines. Each virtual machine has a public IP address.

The virtual machines host several applications that are accessible over **port 443** to users on the Internet.

Your on-premises network has a site-to-site VPN connection to VNet1.

You discover that the virtual machines can be accessed by using Remote Desktop Protocol (RDP) from the Internet **and** from the on-premises network.

You need to prevent RDP access to the virtual machines **from the Internet**, unless the RDP connection is established from the on-premises network. The solution must ensure that all the applications can still be accessed by the Internet users.

What should you do?

- **A.** Modify the address space of the local network gateway
- **B.** Create a deny rule in a network security group (NSG) that is linked to Subnet1
- **C.** Remove the public IP addresses from the virtual machines
- **D.** Modify the address space of Subnet1

**B.** Create a deny rule in a network security group (NSG) that is linked to Subnet1
**Why:** NSG rules are the right surgical control: add a **higher-priority allow rule for TCP 3389 from the on-premises address range** (arriving via the site-to-site VPN), then a **deny rule for TCP 3389 from the Internet** on the NSG attached to Subnet1. Only RDP is affected — the applications on port 443 keep working for Internet users because no rule touches 443.

- **A.** Changing the local network gateway's address space only affects which routes/traffic are sent over the VPN — it doesn't filter Internet-side access to the VMs.
- **C.** Removing the public IPs would also block the Internet users from reaching the 443 applications, violating the requirement.
- **D.** Modifying Subnet1's address space would break addressing/connectivity (including the VPN routes) without filtering RDP.

- [Network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Create, change, or delete a network security group](https://learn.microsoft.com/en-us/azure/virtual-network/manage-network-security-group)

---

## Q189 - p2s-client-certificate

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have a computer named Computer1 that has a point-to-site VPN connection to an Azure virtual network named VNet1. The point-to-site connection uses a **self-signed certificate**.

From Azure, you download and install the VPN client configuration package on a computer named Computer2.

You need to ensure that you can establish a point-to-site VPN connection to VNet1 from Computer2.

**Solution:** You modify the Azure Active Directory (Azure AD) authentication policies.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** This point-to-site connection authenticates with **client certificates** — each connecting computer must hold a client certificate that chains to the self-signed root certificate uploaded to the gateway. Computer2 has the VPN client package but no valid client certificate, so the connection fails. Azure AD authentication policies are irrelevant here (no Azure AD/OpenVPN authentication is in play). The fix: **export the client certificate with its private key** (PFX) from Computer1 and install it on Computer2 (or generate a new client certificate from the same root).

- **A.** *Yes* is wrong: modifying Azure AD authentication policies does not provision the required client certificate on Computer2.

- [Generate and export certificates for point-to-site (client certificates)](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site)

---

## Q191 - max-devices-per-user

Your company has a main office in London that contains 100 client computers.

Three years ago, you migrated to Azure Active Directory (Azure AD).

The company's security policy states that all personal devices and corporate-owned devices must be registered or joined to Azure AD.

A remote user named User1 is **unable to join a personal device to Azure AD** from a home network.

You verify that **User1 was able to join devices to Azure AD in the past**.

You need to ensure that User1 can join the device to Azure AD.

What should you do?

- **A.** Assign the User administrator role to User1.
- **B.** From the Device settings blade, modify the **Maximum number of devices per user** setting.
- **C.** Create a point-to-site VPN from the home network of User1 to Azure.
- **D.** From the Device settings blade, modify the **Users may join devices to Azure AD** setting.

**B.** From the Device settings blade, modify the Maximum number of devices per user setting.
**Why:** Each user has a cap (default **50**) on the number of devices they can register/join. Since User1 successfully joined devices in the past, the join permission was already in place — the most likely blocker now is that User1 has **hit the per-user device limit**. Increasing the limit in **Azure AD → Devices → Device settings → Maximum number of devices per user** restores the ability to join.

- **A.** The User administrator role manages users/groups, not device-join capabilities; it doesn't lift the device cap.
- **C.** A point-to-site VPN provides network connectivity — device joining is an identity-plane operation and needs no VPN.
- **D.** The "Users may join devices to Azure AD" setting controls **who** may join (All / Selected / None). Since User1 has joined devices before, this setting already permits User1 — changing it isn't what's blocking the new join.

- [Manage device identities using the Microsoft Entra admin center (Device settings)](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities)

---

## Q201 - expressroute-s2s-vpn-failover

You have an Azure subscription named Subscription1 that contains an Azure virtual network named VNet1. VNet1 connects to your on-premises network by using Azure ExpressRoute.

You plan to prepare the environment for automatic failover in case of ExpressRoute failure.

You need to connect VNet1 to the on-premises network by using a site-to-site VPN. The solution must minimize cost.

Which three actions should you perform? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- **A.** Create a connection
- **B.** Create a local site VPN gateway (a **local network gateway**)
- **C.** Create a VPN gateway that uses the VpnGw1 SKU
- **D.** Create a gateway subnet
- **E.** Create a VPN gateway that uses the Basic SKU

**A, B, C.** Create a connection; create a local network gateway; create a VPN gateway that uses the VpnGw1 SKU.

**Why:** ExpressRoute and a site-to-site VPN can coexist on the same VNet, with the VPN acting as the failover path. This requires three new resources: a VPN gateway on VNet1 (C), a **local network gateway** that represents the on-premises VPN device (B), and an IPsec **connection** between the two (A). Cost is minimized by using the cheapest supported SKU: **VpnGw1**. The Basic SKU gateway cannot coexist with an ExpressRoute circuit, and the GatewaySubnet already exists because the existing ExpressRoute gateway required it.

- **D.** Create a gateway subnet — VNet1 already has a GatewaySubnet: it is mandatory for the existing ExpressRoute gateway, so this is not an additional action.
- **E.** Create a VPN gateway that uses the Basic SKU — the Basic SKU does not support ExpressRoute/VPN coexistence (nor active-active or the newer features); the minimum for coexistence is Standard/HighPerformance, replaced by the VpnGw1+ SKUs.

- https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-coexist-resource-manager
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings

---

## Q292 - p2s-vpn-computer2

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have a computer named Computer1 that has a point-to-site VPN connection to an Azure virtual network named VNet1. The point-to-site connection uses a self-signed certificate.
From Azure, you download and install the VPN client configuration package on a computer named Computer2.
You need to ensure that you can establish a point-to-site VPN connection to VNet1 from Computer2.

**Solution:** You join Computer2 to Azure Active Directory (Azure AD).
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** A certificate-based point-to-site connection authenticates the client with a **client certificate issued by the same self-signed root CA** whose root certificate was uploaded to the VPN gateway. Installing the VPN client configuration package provides the VPN profile/tunnel settings, but Computer2 still needs a valid client certificate generated from that root certificate. Joining Computer2 to Azure AD does nothing for certificate-based authentication — Azure AD membership has no bearing on P2S certificate validation.

- **A.** Azure AD join is unrelated to P2S certificate authentication; without a client certificate chained to the uploaded root certificate, the tunnel is rejected.

- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal
- https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about

---

## Q294 - udr-gateway-subnet-nva

You have an Azure subscription that contains a virtual network named VNet1. VNet1 uses an IP address space of **10.0.0.0/16** and contains the VPN Gateway and subnets in the following table:

![[201_65ba03c9-9067-4e37-80e3-da675dd8337d.png]]

| Name | IP address range |
|---|---|
| Subnet0 | 10.0.0.0/24 |
| Subnet1 | 10.0.1.0/24 |
| Subnet2 | 10.0.2.0/24 |
| GatewaySubnet | 10.0.254.0/24 |

Subnet1 contains a virtual appliance named VM1 that operates as a router.
You create a routing table named RT1.
You need to route all inbound traffic from the VPN gateway to VNet1 through VM1.
How should you configure RT1?

- **Address prefix = 10.0.0.0/16** — "all inbound traffic … to VNet1" means every destination inside the VNet, so the route must cover the entire VNet address space, not a single /24.
- **Next hop type = Virtual appliance** — VM1 is the on-VNet router (NVA); a user-defined route with next hop type *Virtual appliance* points the traffic at VM1's IP address.
- **Assigned to = GatewaySubnet** — the route table must be associated with **GatewaySubnet**. A UDR on the gateway subnet is applied to the traffic the VPN gateway injects into the VNet (this is the standard forced-tunneling/NVA-inspection pattern). Associating it to Subnet0/Subnet1/Subnet2 would affect traffic *leaving* those subnets, not traffic arriving from the gateway.

- **10.0.1.0/24** would only steer traffic to Subnet1; destinations in Subnet0/Subnet2 would bypass VM1. **10.0.254.0/24** would loop gateway-bound traffic back and is nonsense as a destination prefix.
- **Virtual network** next hop would just route within the VNet fabric, bypassing the appliance; **virtual network gateway** next hop would send traffic back out through the gateway (hairpin), not to VM1.
- **Subnet0 / Subnet1 and Subnet2** associations do not influence packets as they leave the VPN gateway — only a GatewaySubnet association does.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#user-defined

---

## Q302 - s2s-vpn-sequence

You have an on-premises network that you plan to connect to Azure by using a site-to-site VPN.
In Azure, you have an Azure virtual network named VNet1 that uses an address space of 10.0.0.0/16. VNet1 contains a subnet named Subnet1 that uses an address space of 10.0.0.0/24.
You need to create a site-to-site VPN to Azure.
Which four actions should you perform in sequence? (More than one order of answer choices is correct; you receive credit for any correct order.)

![[213_e15e87fd-2914-44ca-b64e-af61b8364820.png]]

Available actions:
1. Create a local gateway. ✔ (slot 3)
2. Create a VPN gateway. ✔ (slot 2)
3. Create a gateway subnet. ✔ (slot 1)
4. Create a custom DNS server. *(distractor — unused)*
5. Create a VPN connection. ✔ (slot 4)
6. Create an Azure Content Delivery Network (CDN) profile. *(distractor — unused)*

**Correct order (per the dump's move data):**
1. **Create a gateway subnet**
2. **Create a VPN gateway**
3. **Create a local gateway**
4. **Create a VPN connection**

**Why:** A VPN gateway requires a dedicated **GatewaySubnet** in VNet1, so the subnet is created first. The **VPN gateway** (with its public IP) is then deployed into that subnet — it provides the Azure-side IPSec endpoint. The **local network gateway** represents the on-premises VPN device (its public IP and the on-prem address space, 10.0.0.0/16…/on-prem prefixes). Finally, the **VPN connection** links the virtual network gateway to the local network gateway with a shared key. Custom DNS servers and CDN profiles are irrelevant to a site-to-site VPN.

- **Create a custom DNS server** — DNS settings don't establish or order the VPN components.
- **Create an Azure Content Delivery Network (CDN) profile** — CDN is content caching for web assets, unrelated to IPSec tunnels.
- Any sequence that creates the VPN gateway **before** the gateway subnet fails, because the gateway needs the dedicated subnet to deploy into.

- https://learn.microsoft.com/en-us/azure/vpn-gateway/tutorial-site-to-site-portal
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings

---

## Q314 - connect-vnets-different-tenants

You have two subscriptions named Subscription1 and Subscription2. Each subscription is associated to a **different Azure AD tenant**.
- Subscription1 contains a virtual network named VNet1. VNet1 contains an Azure virtual machine named VM1 and has an IP address space of 10.0.0.0/16.
- Subscription2 contains a virtual network named VNet2. VNet2 contains an Azure virtual machine named VM2 and has an IP address space of 10.10.0.0/24.

You need to connect VNet1 to VNet2.
What should you do first?

- **A.** Move VM1 to Subscription2.
- **B.** Move VNet1 to Subscription2.
- **C.** Modify the IP address space of VNet2.
- **D.** Provision virtual network gateways.

**D. Provision virtual network gateways.**
**Why:** The subscriptions belong to **different Azure AD tenants**, and virtual network **peering is not supported across different tenants** — so the supported way to connect these VNets is a **VNet-to-VNet VPN (IPsec) connection**, which requires a **virtual network gateway in each VNet**. Since the address spaces (10.0.0.0/16 and 10.10.0.0/24) do not overlap, nothing must be changed there; provisioning the gateways is the first required step toward the VPN connection.

- **A.** Moving VM1 doesn't connect the networks — the VNets (and their subscriptions/tenants) would still be separate.
- **B.** VNet1 cannot simply be moved to Subscription2 — resources can't be moved between subscriptions tied to different tenants.
- **C.** The address spaces don't overlap (10.10.0.0/24 is outside 10.0.0.0/16), so changing VNet2's space isn't needed.

- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vnet-vnet-rm-ps
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings

---

## Q338 - peering-packet-routing

You have an Azure subscription that contains three virtual networks named VNET1, VNET2, and VNET3.
Peering for VNET1 is configured as shown in the following exhibit. *(VNET1 is peered to VNET2 and VNET3, both connected (bidirectional))*
Peering for VNET2 is configured as shown in the following exhibit. *(VNET2 → VNET1 connected; VNET2 → VNET3 not connected/reciprocal peering missing)*
Peering for VNET3 is configured as shown in the following exhibit. *(VNET3 → VNET1 connected only)*
*(Peering exhibits not included in this export)*
How can packets be routed between the virtual networks? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[254_b1d6cf84-ca7d-4c6a-8754-7387b2b60fd4.png]]
*(Answer area exhibit — two dropdowns, three choices each)*

**Box 1 — Packets from VNET1 can be routed to:**
| Choices | Correct |
|---|---|
| VNET2 only | |
| VNET3 only | |
| **VNET2 and VNET3** | ✅ |

**Box 2 — Packets from VNET2 can be routed to:**
| Choices | Correct |
|---|---|
| **VNET1 only** | ✅ |
| VNET3 only | |
| VNET1 and VNET3 | |

**Box 1 = VNET2 and VNET3. Box 2 = VNET1 only.**
**Why:** VNET1 has connected (reciprocal) peerings with both VNET2 and VNET3, so VNET1 can exchange traffic with both. VNET2's peering to VNET3 is not established (only the VNET2→VNET1 peering is connected), so traffic from VNET2 cannot reach VNET3 — and peering is **not transitive**, so there is no path VNET2 → VNET1 → VNET3. Gateway transit is disabled, so no VNet can borrow another's gateway to route around this.

- [Virtual network peering overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Verify connectivity between peers / create, change peerings](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering)

---

## Q353 - p2s-client-certificate

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have a computer named Computer1 that has a point-to-site VPN connection to an Azure virtual network named VNet1. The point-to-site connection uses a self-signed certificate.
From Azure, you download and install the VPN client configuration package on a computer named Computer2.
You need to ensure that you can establish a point-to-site VPN connection to VNet1 from Computer2.
Solution: You export the client certificate from Computer1 and install the certificate on Computer2.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** Native Azure certificate-authentication point-to-site VPNs validate clients against the **client certificates** that chain to the root certificate uploaded to the VPN gateway. The VPN client configuration package provides the VPN settings, but each connecting computer must also present a **valid client certificate** (with private key) that was issued by the uploaded root certificate. Exporting the client certificate from Computer1 (including the private key) and installing it on Computer2 gives Computer2 exactly that — the connection can then be established.

- **B.** Installing only the VPN client package leaves Computer2 without a client certificate, which is precisely what this solution fixes — the goal is met.

- [Generate and export certificates for point-to-site VPN connections](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site)
- [Point-to-site VPN overview](https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about)

---

## Q359 - s2s-vpn-ha-counts

You have an on-premises data center and an Azure subscription. The data center contains two VPN devices. The subscription contains an Azure virtual network named VNet1. VNet1 contains a gateway subnet.
You need to create a site-to-site VPN. The solution must ensure that if a single instance of an Azure VPN gateway fails, or a single on-premises VPN device fails, the failure will not cause an interruption that is longer than two minutes.
What is the minimum number of public IP addresses, virtual network gateways, and local network gateways required in Azure? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[277_3d938f26-f55a-48a9-b361-fa0083997d85.png]]
*(Answer area exhibit — three dropdowns, choices 1–4 each)*

| Dropdown | Choices | Correct |
|---|---|---|
| **Public IP addresses:** | 1, **2**, 3, 4 | **2** |
| **Virtual network gateways:** | **1**, 2, 3, 4 | **1** |
| **Local network gateways:** | 1, **2**, 3, 4 | **2** |

**Public IP addresses = 2. Virtual network gateways = 1. Local network gateways = 2.**
**Why:** A VPN gateway in **active-active mode** runs two instances; each instance needs its own **public IP** (2 total), while it remains a single **virtual network gateway** resource (1). To protect against a single on-premises device failure, each of the two VPN devices connects to the gateway — one connection per device — and each connection targets its own **local network gateway** resource representing that device's public IP and BGP/ASN settings (2). If one gateway instance or one on-prem device fails, the other tunnel keeps the site-to-site path alive with interruption well under two minutes.

- [About highly available VPN gateway configurations (active-active)](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-highlyavailable)
- [Site-to-site VPN connections (local network gateways)](https://learn.microsoft.com/en-us/azure/vpn-gateway/tutorial-site-to-site-portal)
- [VPN Gateway settings (gateway subnet, public IP, local network gateway)](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings)

---

## Q389 - s2s-vpn-new-york-office

You need to meet the connection requirements for the New York office.
What should you do? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Scenario: **Connect the New York office to VNet1 over the Internet by using an encrypted connection.**

![[283_7449a90c-7268-4443-a48e-3a32d6cd4b81.png]]

**From the Azure portal: Create a virtual network gateway and a local network gateway. — In the New York office: Configure a site-to-site VPN connection.**

**Why:** The requirement is an *encrypted connection over the Internet* — that is a site-to-site VPN. In Azure, this requires a **virtual network gateway** (the Azure-side VPN appliance, deployed into a GatewaySubnet) plus a **local network gateway** resource that represents the on-premises VPN appliance (its public IP and address prefixes), with a connection object (IPsec/IKE) linking them. On the New York side, the on-premises VPN device must be configured with the matching **site-to-site VPN connection** to complete the tunnel. ExpressRoute would be a *private* connection that does not travel over the internet, so it fails the stated requirement.

- **Create an ExpressRoute circuit only / Deploy ExpressRoute:** ExpressRoute provides a private, non-Internet connection through a connectivity provider — it does not go over the Internet as required, and a circuit alone is not a VPN setup.
- **Create a virtual network gateway only:** without a local network gateway (the abstraction of the on-premises VPN appliance and its routes), no site-to-site connection can be established.
- **Create an ExpressRoute circuit and an on-premises data gateway:** an on-premises *data gateway* is used for Power BI/data integration, not site-to-site network connectivity.
- **Create a virtual network gateway and an on-premises data gateway:** same issue — the second component must be a *local network gateway*, not a data gateway.
- **Deploy a DirectAccess server:** DirectAccess is a Windows remote-access (client VPN) technology, not a site-to-site branch-office connection.
- **Implement a Web Application Proxy:** publishes internal web applications for external users; it does not create an encrypted site-to-site network tunnel.

- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings
- https://learn.microsoft.com/en-us/azure/vpn-gateway/tutorial-site-to-site-portal
- https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/vpn

---

## Q405 - peering-gateway-transit-vnetb

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company's Azure subscription includes two Azure networks named VirtualNetworkA and VirtualNetworkB.
VirtualNetworkA includes a VPN gateway that is configured to make use of static routing. Also, a site-to-site VPN connection exists between your company's on-premises network and VirtualNetworkA.
You have configured a point-to-site VPN connection to VirtualNetworkA from a workstation running Windows 10. After configuring virtual network peering between VirtualNetworkA and VirtualNetworkB, you confirm that you are able to access VirtualNetworkB from the company's on-premises network. However, you find that you cannot establish a connection to VirtualNetworkB from the Windows 10 workstation.
You have to make sure that a connection to VirtualNetworkB can be established from the Windows 10 workstation.
**Solution:** You choose the Allow gateway transit setting on VirtualNetworkB.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** "Allow gateway transit" is enabled on the peered VNet that *has* the virtual network gateway — here **VirtualNetworkA** — while the other side (VirtualNetworkB) uses "Use remote gateways". The scenario already proves the gateway-transit configuration is correct because the on-premises network *can* reach VirtualNetworkB. The Windows 10 point-to-site client fails because its downloaded VPN client configuration predates the peering and therefore lacks routes for VirtualNetworkB — the fix is to **re-download/reinstall the VPN client configuration package** on the workstation, not to touch gateway transit.

- **A. Yes** — gateway transit belongs on the VNet with the gateway (VirtualNetworkA), not on VirtualNetworkB; and since on-prem already reaches VirtualNetworkB, the peering routing settings are already correct and changing them cannot fix the P2S client's stale routes.

- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
- https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about

---

## Q406 - peering-gateway-transit-vneta

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company's Azure subscription includes two Azure networks named VirtualNetworkA and VirtualNetworkB.
VirtualNetworkA includes a VPN gateway that is configured to make use of static routing. Also, a site-to-site VPN connection exists between your company's on-premises network and VirtualNetworkA.
You have configured a point-to-site VPN connection to VirtualNetworkA from a workstation running Windows 10. After configuring virtual network peering between VirtualNetworkA and VirtualNetworkB, you confirm that you are able to access VirtualNetworkB from the company's on-premises network. However, you find that you cannot establish a connection to VirtualNetworkB from the Windows 10 workstation.
You have to make sure that a connection to VirtualNetworkB can be established from the Windows 10 workstation.
**Solution:** You choose the Allow gateway transit setting on VirtualNetworkA.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** "Allow gateway transit" on VirtualNetworkA controls whether *VirtualNetworkB* may use VirtualNetworkA's VPN gateway — it governs routing in the VNet-to-VNet/S2S direction, which already works (on-premises reaches VirtualNetworkB, proving this setting is already in effect). It has no effect on which routes the **point-to-site client** holds. Because the P2S VPN client configuration was generated before the peering existed, the workstation lacks the VirtualNetworkB routes; the solution that meets the goal is to **download and reinstall the VPN client configuration package on the Windows 10 workstation** so it receives the updated route table.

- **A. Yes** — re-selecting a setting that is already enabled changes nothing; gateway transit does not push new routes to P2S clients, whose route set comes from the VPN client configuration package.

- https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal
- https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview

---

## Q407 - remote-workers-p2s-vpn

Your company has virtual machines (VMs) hosted in Microsoft Azure. The VMs are located in a single Azure virtual network named VNet1.
The company has users that work remotely. The remote workers require access to the VMs on VNet1.
You need to provide access for the remote workers.
What should you do?

- **A.** Configure a Site-to-Site (S2S) VPN.
- **B.** Configure a VNet-to-VNet VPN.
- **C.** Configure a Point-to-Site (P2S) VPN.
- **D.** Configure DirectAccess on a Windows Server 2012 server VM.
- **E.** Configure a Multi-Site VPN

**C.** Configure a Point-to-Site (P2S) VPN.
**Why:** Point-to-Site VPN is designed exactly for **individual client computers** (remote workers) that need to connect securely to an Azure VNet from anywhere over the internet — using certificates or Microsoft Entra authentication — without requiring a VPN device at a fixed location. Remote workers connecting their Windows laptops to VNet1 is the textbook P2S use case.

- **A. Site-to-Site (S2S) VPN** — requires an on-premises VPN device (router/firewall) at a fixed corporate site; it connects *networks*, not individual remote users.
- **B. VNet-to-VNet VPN** — connects two Azure virtual networks to each other; it provides no remote-user access.
- **D. DirectAccess on a Windows Server 2012 VM** — DirectAccess is an on-premises enterprise remote-access technology requiring AD, group policy and internal IPv6/DA infrastructure; it is not an Azure VNet access solution and would not be hosted "on a VM" this way.
- **E. Multi-Site VPN** — an S2S configuration connecting *multiple on-premises sites* to the gateway; again network-to-network, not for individual remote workers.

- https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about
- https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal

---

## Q452 - p2s-vpn-client-cert

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have a computer named Computer1 that has a point-to-site VPN connection to an Azure virtual network named VNet1. The point-to-site connection uses a self-signed certificate.
From Azure, you download and install the VPN client configuration package on a computer named Computer2.
You need to ensure that you can establish a point-to-site VPN connection to VNet1 from Computer2.

Solution: On Computer2, you set the Startup type for the IPSec Policy Agent service to Automatic.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** With certificate-based point-to-site VPN, authentication relies on a **client certificate chained to the trusted self-signed root certificate** uploaded to the gateway. The VPN client configuration package only installs the connection settings (gateway address, tunnel type, etc.) — it does not install a valid client certificate. Computer2 needs the **client certificate exported from Computer1 (with its private key) and imported on Computer2**. Changing the IPSec Policy Agent service startup type does nothing to solve certificate authentication.

- **A.** The IPSec Policy Agent service is a local Windows service; setting it to Automatic does not provision the required client certificate, so authentication still fails.

- [Configure a point-to-site VPN — certificate authentication](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal)
- [Create and export client certificates for P2S](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site)

---

## Q455 - virtual-wan-site-to-site

You have an Azure subscription that contains two on-premises locations named site1 and site2.
You need to connect site1 and site2 by using an Azure Virtual WAN.
Which four actions should you perform in sequence? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

![[306_587fd13a-eaf7-426c-97d2-a28e9f0cb3c6.png]]

Available actions (one is NOT used):

| Action | Used? |
|--------|-------|
| Create a virtual hub. | ✅ (2) |
| Create VPN sites. | ✅ (3) |
| Connect the virtual networks to the hub. | ✗ |
| Create a Virtual WAN resource. | ✅ (1) |
| Connect the VPN sites to the hub. | ✅ (4) |

**Sequence:**
1. **Create a Virtual WAN resource.**
2. **Create a virtual hub.**
3. **Create VPN sites.**
4. **Connect the VPN sites to the hub.**

**Why:** The site-to-site Virtual WAN workflow is exactly this order: create the Virtual WAN (hub-less container), add a virtual hub (the managed gateway resource in a region), define VPN sites representing each on-premises location (site1/site2 with their public IPs), and finally connect the VPN sites to the hub (which provisions the IPsec tunnels). "Connect the virtual networks to the hub" is not needed for connecting two on-premises sites to each other via the WAN. The dump's stored placement geometry decodes to this same order.

- **Connect the virtual networks to the hub** — irrelevant here: there are no Azure VNets in the scenario, and this step is only used to route VNets through the hub.
- Any order starting with hub/site creation fails — a hub, VPN site, or site connection must belong to an existing Virtual WAN resource.

- [Create a Site-to-Site connection using Azure Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-site-to-site-portal)
- [Azure Virtual WAN architecture / overview](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about)

---

## Q484 - p2s-vpn-client-package

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.

Your company's Azure subscription includes two Azure virtual networks named VirtualNetworkA and VirtualNetworkB.

VirtualNetworkA includes a VPN gateway that is configured to use static routing. A site-to-site VPN connection exists between your company's on-premises network and VirtualNetworkA.

You have configured a point-to-site VPN connection to VirtualNetworkA from a workstation running Windows 10. After configuring virtual network peering between VirtualNetworkA and VirtualNetworkB, you confirm that you are able to access VirtualNetworkB from the company's on-premises network. However, you find that you cannot establish a connection to VirtualNetworkB from the Windows 10 workstation.

You have to make sure that a connection to VirtualNetworkB can be established from the Windows 10 workstation.

**Solution: You download and re-install the VPN client configuration package on the Windows 10 workstation.**

Does the solution meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**

**Why:** The point-to-site VPN client configuration package contains the settings **and routes** the Windows 10 client needs, captured at the time the package was downloaded. Because the package was generated before the peering was created, it has no routes for VirtualNetworkB's address space, even though the gateway now learns those routes through gateway transit (which is why the on-premises site-to-site connection reaches VirtualNetworkB). Re-downloading and re-installing the VPN client package refreshes the client's routing table to include VirtualNetworkB, so the workstation can connect.

- **B. No:** would imply the peering or gateway transit had to be reconfigured. The peering and gateway are already functioning (proven by on-premises access); the only stale component is the client-side route table shipped in the VPN client package.

- [Point-to-site VPN FAQ (VPN Gateway)](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vpn-faq)
- [Configure a point-to-site connection to a VNet](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal)

---

## Q502 - vpn-gateway-standard-public-ip

You have an on-premises network that contains a database server named dbserver1.

You have an Azure subscription.

You plan to deploy three Azure virtual machines. Each virtual machine will be deployed to a separate availability zone.

You need to configure an Azure VPN gateway for a site-to-site VPN. The solution must ensure that the virtual machines can connect to dbserver1.

Which type of public IP address SKU and assignment should you use for the gateway?

- **A.** a basic SKU and a static IP address assignment
- **B.** a standard SKU and a static IP address assignment
- **C.** a basic SKU and a dynamic IP address assignment

**B.** a standard SKU and a static IP address assignment

**Why:** The VMs span separate availability zones, so the gateway should be a **zone-redundant VPN gateway** (VpnGw1AZ/2AZ/3AZ). Zone-aware gateways require **Standard SKU public IP addresses**, and Standard public IPs are always allocated **statically** — Microsoft states that new VPN gateways must use a Standard SKU public IP with static assignment. The Basic SKU doesn't support availability zones and is retired for new gateways.

- **A.** The Basic SKU public IP doesn't support availability zones and cannot pair with zone-aware gateway SKUs; it's the legacy combination.
- **C.** Basic + dynamic is the oldest legacy pattern and is incompatible with AZ gateways — dynamic assignment is being phased out for VPN gateways entirely.

- [Zone-redundant virtual network gateways](https://learn.microsoft.com/en-us/azure/vpn-gateway/about-zone-redundant-vnet-gateways)
- [Public IP addresses in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)
- [VPN Gateway FAQ](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vpn-faq)

---

## Q514 - expressroute-gateway-ergw3az

You have an on-premises datacenter and an Azure subscription.

You plan to connect the datacenter to Azure by using ExpressRoute.

You need to deploy an ExpressRoute gateway. The solution must meet the following requirements:
- Support up to 10 Gbps of traffic.
- Support availability zones.
- Support FastPath.
- Minimize costs.

Which SKU should you deploy?

- **A.** ERGw1AZ
- **B.** ERGw2
- **C.** ErGw3
- **D.** ErGw3AZ ✅

**D.** ErGw3AZ

**Why:** ErGw3AZ is the availability-zone-aware SKU that provides **10 Gbps**, is **zonal/zone-redundant across availability zones**, and supports **FastPath** — the only listed SKU satisfying all requirements at once. The non-AZ SKUs (ERGw2, ErGw3) don't support availability zones, and ERGw1AZ tops out at 1 Gbps.

- **A. ERGw1AZ:** supports AZ and FastPath, but only **1 Gbps** — fails the 10 Gbps requirement.
- **B. ERGw2:** 2 Gbps, no availability-zone support, no FastPath.
- **C. ErGw3:** 10 Gbps and FastPath, but is **not availability-zone aware** (no AZ suffix) — fails the zone requirement.

- [About ExpressRoute virtual network gateways (SKUs)](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-about-virtual-network-gateways)
- [About ExpressRoute FastPath](https://learn.microsoft.com/en-us/azure/expressroute/about-fastpath)

---

## Q527 - route-based-vpn-protocol

You plan to deploy route-based Site-to-Site VPN connections between several on-premises locations and an Azure virtual network.

Which tunneling protocol should you use?

- **A.** IKEv1
- **B.** PPTP
- **C.** IKEv2
- **D.** L2TP

**C.** IKEv2

**Why:** Route-based VPN gateways in Azure build IPsec/IKE **IKEv2** tunnels and select which traffic to encrypt based on routing (routes propagated to/from the gateway), which is what makes multiple on-premises locations and dynamic route management work. Policy-based (IKEv1) gateways instead select traffic by static address prefixes and are limited to a single S2S connection per gateway — unsuitable for a multi-site route-based design.

- **A.** IKEv1 — the tunneling protocol of **policy-based** gateways; supports only one S2S connection and prefix-based policy selection, not route-based multi-site connectivity.
- **B.** PPTP — legacy point-to-point VPN protocol; not supported for Azure VPN gateway Site-to-Site connections.
- **D.** L2TP — used (with IPsec or without) for **point-to-site** connections and some device configurations, not as the route-based S2S tunneling protocol for this scenario.

- [About VPN gateway settings (policy-based vs route-based)](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings)
- [Configure IPsec/IKE policy for S2S VPN connections](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-ipsecikepolicy-rm-powershell)

---

## Q590 - network-insights-expressroute

You have an Azure subscription that contains a virtual network named VNet1.
VNet1 uses two ExpressRoute circuits that connect to two separate on-premises datacenters.
You need to create a dashboard to display detailed metrics and a visual representation of the network topology.
What should you use?

- **A.** Azure Monitor Network Insights
- **B.** a Data Collection Rule (DCR)
- **C.** Azure Virtual Network Watcher
- **D.** Log Analytics

**A. Azure Monitor Network Insights**
**Why:** Azure Monitor **Network Insights** provides out-of-the-box, curated monitoring views for network resources — including a **detailed metrics dashboard and topology visualization for ExpressRoute circuits** (circuit availability, throughput, drop counts, peering health, and the connection topology between Azure and the on-premises datacenters). It is the built-in product purpose-made for "detailed metrics + visual topology of the network."

- **B. Data Collection Rule (DCR)** — defines *which* data Azure Monitor agents collect and where it goes; it doesn't render topology or ExpressRoute dashboards.
- **C. Azure Virtual Network Watcher** — provides tools (topology, connection troubleshoot, flow logs, packet capture), but the consolidated ExpressRoute dashboard with metrics and topology views is delivered by Network Insights; plain Network Watcher isn't the dashboard product.
- **D. Log Analytics** — stores and queries log data; you'd have to build everything yourself and there is no native ExpressRoute topology visualization.

- https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-overview
- https://learn.microsoft.com/en-us/azure/expressroute/expressroute-monitoring-metrics-alerts

---
