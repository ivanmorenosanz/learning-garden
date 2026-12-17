---
tags: [azure, avd, networking, reverse-connect, rdp-shortpath, private-link, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/network-connectivity
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/rdp-shortpath
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/private-link-overview
---

# 04 — Networking: Reverse Connect, RDP Shortpath & Private Link

> Up: [[AVD|Azure Virtual Desktop index]] · Prev: [[03_Counting_Users_Concurrency_And_Entitlement|03 — Counting users: named, unique, concurrent]] · Next: [[05_Scaling_Plans_Session_Host_Lifecycle_And_Teams_VDI|05 — Scaling plans, host lifecycle & Teams VDI]]

In the previous chapters you saw how the AVD control plane brokers a user onto a session host and logs the outcome. A newcomer coming from traditional on-premises RDS or VM RDP naturally asks: *if the session host lives inside a private Azure VNet with no public IP, how does the user's laptop reach it without a VPN or an open inbound TCP 3389 port?*

The answer is **Reverse Connect**, optionally accelerated by **RDP Shortpath**, and optionally locked down onto your private backbone with **Azure Private Link**.

![[Microsoft/Azure/AVD/images/avd-control-vs-data-plane-networking.jpg]]

---

## 4.1 Reverse Connect: why port 3389 never opens inbound

Traditional Remote Desktop Services requires an **inbound** listener on the session host (or an edge RD Gateway accepting incoming connections into the private network). Every open inbound port widens the attack surface and invites brute-force scans.

**Reverse Connect** flips the direction of network initiation completely. When the AVD agent starts on a session host, it immediately establishes persistent **outbound HTTPS (`TCP 443`)** control connections to the Microsoft-managed AVD Broker/Gateway (`rdgateway` / `.wvd.microsoft.com`). Because *both* the user's Windows App client and the session host connect **outbound** to Azure's regional Gateway on `TCP 443`, the Gateway can stitch their two TLS streams together in cloud memory without the user ever addressing the VM's private IP directly.

> [!important] Zero inbound ports needed on session hosts
> An AVD session host NSG needs **zero inbound rules from the internet** (not `3389`, not `443`). Only **outbound** `TCP 443` access (either direct, via NAT Gateway, or inspected through Azure Firewall) is needed for Reverse Connect to register and broker sessions.

How one Reverse Connect session establishes step by step:

1. **Idle listener:** The AVD Agent on the session host maintains outbound WebSocket/TLS channels to the AVD service over `TCP 443`.
2. **User launch:** The user signs in through Entra ID, receives their workspace feed (`TCP 443`), and clicks a Desktop or RemoteApp icon.
3. **Broker reservation:** The AVD Broker selects an available session host, generates a signed connection ticket, and notifies the host over its **existing outbound control channel**.
4. **Data channel stitch:** The session host opens a new **outbound `TCP 443` data connection** to the nearest AVD Gateway endpoint, while the user's client also connects **outbound `TCP 443`** to that Gateway.
5. **Relay:** The Gateway proxies encrypted RDP frames between both outbound TLS streams — meaning latency depends partly on round-trip distance to the Azure Front Door / AVD Gateway edge, and transport runs over TCP.

---

## 4.2 RDP Shortpath: upgrading from TCP Relay to direct UDP

Now that you know how Reverse Connect guarantees connectivity from anywhere, let's look at why AVD rarely stops at TCP `443` relay alone. Real-time desktop graphics, mouse telemetry, Teams audio, and 4K multi-monitor updates suffer from **TCP head-of-line blocking** when packets drop on Wi-Fi or WAN links — and routing packets through an extra internet Gateway adds unnecessary hop latency.

**RDP Shortpath** resolves both bottlenecks by keeping Reverse Connect as the bootstrap/control path, then dynamically negotiating a direct **UDP** transport path between the user client and the session host:

- Every session starts with Reverse Connect (`TCP 443`) first — **guaranteed baseline**.
- Immediately after login, the AVD host and client attempt to establish an **RDP Shortpath UDP** tunnel using **ICE / STUN / TURN**.
- If UDP succeeds, pixels and input switch seamlessly to UDP (better congestion handling, lower jitter, no Gateway bottleneck). If strict corporate firewalls block UDP, the session quietly stays on TCP Reverse Connect without dropping the user.

Microsoft supports two RDP Shortpath modes depending on where your users sit on the network. The table below contrasts both modes against the Reverse Connect baseline so you know which firewall ports to open in each design:

| Transport Mode | How Session Established | Firewall / Network Requirement | Best When |
|---|---|---|---|
| **Reverse Connect (TCP 443)** | Always-on fallback via AVD Gateway | Outbound `TCP 443` from Client & Session Host to AVD service tags | Locked-down corporate proxies blocking all UDP |
| **RDP Shortpath for Managed Networks** | Direct private UDP inside corporate LAN/VPN/ExpressRoute | Line-of-sight between client & session host + host inbound `UDP 3390` (customizable) | Campus / VPN users reaching Azure hosts over ExpressRoute / S2S VPN |
| **RDP Shortpath for Public Networks** | Dynamic UDP hole-punching via **STUN (`UDP 3478`)** or **Azure TURN relay** | Session host allows outbound UDP to STUN (`UDP 3478`) / TURN endpoints + ephemeral UDP | Remote / internet users needing smooth media/Teams without VPN |

> [!tip] Check your active transport inside a live session
> Click the **signal-strength icon** on the Windows App / Remote Desktop connection bar at the top of a full-screen session: it explicitly displays whether you are connected over **TCP** (Reverse Connect) or **UDP** (RDP Shortpath) along with live round-trip latency and bandwidth!

---

## 4.3 Private Link for AVD: keeping even the control plane off the public internet

Reverse Connect and Shortpath secure the VM subnet, yet by default the AVD client and session host still resolve the Microsoft AVD **Feed (`rdweb`)** and **Connection (`gateway`)** endpoints over public DNS and public Azure Front Door IPs. Strict regulated environments sometimes require that **management registration and client traffic never touch public internet routing**.

**Azure Private Link for AVD** places Microsoft-managed **Private Endpoints** directly inside your Azure VNet so traffic to the AVD control plane stays on Microsoft's private backbone:

- **Host-pool Private Endpoint (subresource `connection`):** Created in your session-host VNet (or Hub VNet) so session host registration and user Gateway data traffic flow through a private IP in your VNet instead of the public AVD Gateway IPs.
- **Workspace Private Endpoint (subresource `feed`):** Allows internal/VPN clients to enumerate available apps and desktops over private routing (`privatelink.wvd.microsoft.com`).
- **Global Discovery Private Endpoint (subresource `global`):** Required alongside `feed`/`connection` so the Windows App discovers which private workspace feeds belong to the user (`privatelink-global.wvd.microsoft.com`).

> [!warning] Public vs. Private Link interaction
> When you set `publicNetworkAccess = Disabled` on an AVD Host Pool or Workspace, **external internet users without VPN/ExpressRoute DNS access to your Private Link DNS zones are completely blocked**! Enterprise AVD designs carefully decide per pool whether users come purely over corporate VPN/ExpressRoute (Private Link) or directly from the internet with Entra Conditional Access MFA (`Enabled` or `EnabledForClientsOnly`).

---

## 4.4 Enterprise VNet, NSG & Firewall layout

Most enterprise AVD landing zones follow a **Hub-and-Spoke** network topology:

1. **Hub VNet:** Hosts shared connectivity (ExpressRoute / Site-to-Site VPN Gateway to on-premises Active Directory & core apps, **Azure Firewall / NVA** for centralized egress inspection, and **Azure Private DNS Resolver / DNS servers**).
2. **AVD Spoke VNet(s):** Contains dedicated subnets for:
   - **Session hosts** (personal/pooled VMs — no Public IPs attached!)
   - **Storage Private Endpoints** (`privatelink.file.core.windows.net` for FSLogix)
   - **Build / Image Factory subnet** (temporary Packer VMs + self-hosted CI/CD runners)
3. **Required Outbound Egress Rules:** On spoke route tables forcing `0.0.0.0/0` through an Azure Firewall or NVA, you MUST allow the **`WindowsVirtualDesktop`**, **`AzureActiveDirectory`**, and **`AzureMonitor`** service tags (plus **KMS TCP `1688`** `kms.core.windows.net` for Windows licensing activation, and CRL/OCSP certificate endpoints). Blocking `kms.core.windows.net` leaves newly deployed session hosts unlicensed after 30 days, while blocking `WindowsVirtualDesktop` leaves them perpetually `Unavailable` in the Host Pool!

---

## Key takeaways

- **Reverse Connect (`TCP 443` outbound)** removes the need for any inbound port (`3389`) on session hosts — both the VM agent and user client connect outbound to the AVD Gateway.
- **RDP Shortpath (`UDP`)** eliminates TCP head-of-line blocking: Managed mode uses `UDP 3390` over private VPN/ExpressRoute, while Public mode negotiates UDP directly via **STUN (`UDP 3478`)** or **TURN** relays.
- **Private Link for AVD** brings Workspace (`feed` + `global`) and Host Pool (`connection`) endpoints into your private VNet via Private DNS (`privatelink.wvd.microsoft.com`), with the tradeoff that public internet clients can no longer connect when public access is disabled.
- Centralized egress firewalls **must allow** `WindowsVirtualDesktop`, `AzureMonitor`, Entra endpoints, and **KMS (`1688/TCP`)**, or hosts fail registration and OS activation.

## Test yourself

1. A security auditor flags that your AVD session-host subnet NSG has no inbound rule on port `3389` and asks how users connect. Explain in two sentences. ✅ **Both the session host AVD agent and the user's client open outbound TLS connections (`TCP 443`) to the Microsoft-managed AVD Gateway (Reverse Connect), which stitches the streams together without any inbound ports on the VM.**
2. Remote employees complain that video calls inside AVD feel choppy even with low CPU usage, and the Windows App connection bar shows `Transport: TCP`. What feature is blocked, and which UDP port does public Shortpath probe first? ✅ **RDP Shortpath is failing UDP negotiation and falling back to Reverse Connect TCP. Public Shortpath probes STUN over `UDP 3478` (or falls back to TURN relay).**
3. You disable public network access on an AVD Host Pool and attach a `connection` Private Endpoint. Why might session host registration still fail if you forget the Private DNS zone? ✅ **Without an Azure Private DNS link (`privatelink.wvd.microsoft.com`), the session host resolves the AVD Gateway hostname to public internet IPs instead of the Private Endpoint IP inside the VNet.**

Next chapter: now that traffic can flow safely into session hosts, let's examine how AVD powers those hosts up and down automatically, keeps agents healthy, licenses users, and handles Microsoft Teams in [[05_Scaling_Plans_Session_Host_Lifecycle_And_Teams_VDI|05 — Scaling plans, host lifecycle & Teams VDI]].
