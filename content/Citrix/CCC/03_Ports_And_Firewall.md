---
tags: [citrix, ccc, cloud-connector, daas, learning]
created: 2026-10-27
updated: 2026-11-24
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/resource-location/cc-scale-and-size.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/rendezvous-protocol.html
---

# 03 — Ports and firewall

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/02_Communication_And_Registration]] · Next: [[Citrix/CCC/04_Operations_And_Troubleshooting]]

> **Goal:** Build a firewall matrix for the Cloud Connector and the flows it supports, and know which ports are control, which are management, and which are data. PVS appears only as optional context.

---

## 3.1 Golden rules

1. **The Cloud Connector needs outbound TCP 443 to Citrix Cloud — nothing inbound from the internet.**
2. **VDA registration and brokering use TCP 80 on the LAN, in both directions.**
3. **ICA/HDX normally bypasses the Cloud Connector, but not always.** Direct, on-premises gateway, and working Rendezvous paths bypass it; Citrix Gateway service non-Rendezvous mode and Rendezvous fallback can proxy HDX through it. Open the required VDA ports on the actual session path.
4. **Use FQDNs, not IP addresses, in firewall rules for Citrix Cloud.** Citrix Cloud addresses change.
5. **Do not SSL-inspect Citrix Cloud traffic.** It breaks certificate validation and the connector.
6. **Ports are defaults.** Confirm them against your release and configuration before production.

---

## 3.2 Cloud Connector egress

| Source | Destination | Port | Protocol | Why |
|--------|-------------|------|----------|-----|
| Cloud Connector | Citrix Cloud FQDNs | **443** | TCP | Management channel, WebSocket, configuration, health |
| Cloud Connector | Azure Service Bus endpoints | **443** | TCP | Messaging/backplane used by Citrix Cloud services |
| Cloud Connector | CRL/OCSP endpoints | **80** | TCP | Certificate revocation checks (DigiCert, Microsoft, Amazon Trust, D-Trust) |
| Cloud Connector | DNS servers | **53** | TCP/UDP | Name resolution |
| Cloud Connector | NTP servers | **123** | UDP | Time synchronization |
| Cloud Connector | Web proxy (if used) | **443 / 8080** | TCP | Outbound via unauthenticated proxy |

Notes:

- The connector **initiates** all internet connections.
- **No inbound ports** from the internet are required or recommended.
- If a proxy is used, it must support **SSL/TLS pass-through (CONNECT)** and must **not** decrypt Citrix Cloud traffic.
- Port 80 is used for **certificate validation**, not for the connector's management traffic. Do not confuse it with VDA registration port 80.
- Citrix publishes the current FQDN allowlist; use it rather than hard-coded IPs.

---

## 3.3 Internal management flows

| Source | Destination | Port | Protocol | Why |
|--------|-------------|------|----------|-----|
| VDA | Cloud Connector | **80** | TCP | VDA registration (classic WCF) |
| Cloud Connector | VDA | **80** | TCP | Broker commands, policy, session preparation |
| VDA | Cloud Connector | **443** | TCP | WebSocket-based VDA communication (if enabled) |
| StoreFront | Cloud Connector | **443** (recommended) or **80** | TCP | XML brokering, enumeration, STA |
| NetScaler / Gateway | Cloud Connector | **443** (recommended) or **80** | TCP | STA ticket validation |
| Cloud Connector | Domain controllers | **53, 88, 389, 445, 464, 3268, 135, 49152–65535** | TCP/UDP | DNS, Kerberos, LDAP, SMB, RPC, password changes |
| Cloud Connector | Domain controllers | **636** | TCP | LDAPS (optional; LDAP signing/sealing is used by default) |
| Cloud Connector | Hypervisor API | **443** (vendor-specific) | TCP | Power management, VM creation, inventory |
| Cloud Connector | PVS SOAP | **54321 / 54322** | TCP | PVS site/catalog operations when proxied through the resource location |
| Cloud Connector | Citrix Cloud | **443** | TCP | Upstream management channel |

> **About WebSocket on 443:** Citrix supports WebSocket-based VDA communication as an alternative to classic WCF on port 80, but support depends on the VDA version and provisioning method (MCS vs PVS). Treat **TCP 80 both ways** as the baseline requirement and enable WebSocket only after checking your release's support matrix.

### AD port details

The connector uses LDAP signing and sealing, so LDAPS is not mandatory. However, the following are typically required:

| Port | Service |
|------|---------|
| 53 | DNS |
| 88 | Kerberos |
| 123 | NTP (time) |
| 135 | RPC endpoint mapper |
| 389 | LDAP |
| 445 | SMB (SYSVOL, netlogon, file shares) |
| 464 | Kerberos password change |
| 3268 | Global Catalog |
| 49152–65535 | Dynamic RPC |

If your security team restricts dynamic RPC, configure a fixed port range on the domain controllers and open that range instead.

---

## 3.4 PVS context (optional)

PVS is a separate image-delivery system in the resource location. Only a small part of its port matrix touches the Cloud Connector:

| Flow | Port | Why it matters to CCC |
|------|------|-----------------------|
| Cloud Connector → PVS SOAP | **TCP 54321/54322** | PVS site/catalog operations when Citrix Cloud manages the farm |
| PVS Console → Citrix Cloud | **TCP 443** | PVS console sign-in and SDK traffic (not through CCC) |
| PVS server ↔ target device | **UDP 6910–6930** | vDisk streaming — data plane, not CCC |

The full PVS port matrix, boot ports, and streaming design belong to the PVS path: [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]] and [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]].

---

## 3.5 ICA/HDX ports

| Source | Destination | Port | Protocol | Why |
|--------|-------------|------|----------|-----|
| User / Gateway | VDA | **1494** | TCP | ICA (default) |
| User / Gateway | VDA | **2598** | TCP | ICA with Session Reliability |
| User / Gateway | VDA | **443** | TCP | ICA over TLS |
| User / on-prem Gateway | VDA | **443** | UDP | HDX Adaptive Transport (EDT) |
| User / on-prem Gateway | VDA | **1494 / 2598** | UDP | EDT when configured on these ports |
| Cloud Connector (Gateway service proxy) | VDA | **1494 / 2598** | TCP | HDX proxy in non-Rendezvous mode or Rendezvous fallback |
| User | NetScaler/Gateway | **443** | TCP | External access |
| NetScaler/Gateway | Cloud Connector | **80 / 443** | TCP | STA |

Notes:

- ICA/HDX **usually** does not pass through the Cloud Connector. The exceptions are Citrix Gateway service **non-Rendezvous** deployments and **Rendezvous fallback**, which can proxy HDX through it.
- A connector-proxied HDX path is **TCP only**. EDT with Citrix Gateway service requires Rendezvous.
- A desktop VDA may only listen on 1494/2598 when a session launch is expected; a `telnet` test from an arbitrary host can fail even when the VDA is healthy.
- If you use **Citrix Gateway service**, VDAs must accept the session flow on **1494/2598 inbound**. With working Rendezvous, the VDA reaches the Gateway service directly; without it, the connector can be the proxy.

---

---

## 3.6 Scenario profiles

Use these as starting points, then trim to your design.

### Profile 1 — Minimal Citrix DaaS (MCS)

| From | To | Ports |
|------|----|-------|
| Cloud Connector | Citrix Cloud | TCP 443 |
| Cloud Connector | CRL/OCSP | TCP 80 |
| Cloud Connector | AD/DNS/NTP | 53, 88, 123, 135, 389, 445, 464, 3268, 49152–65535 |
| Cloud Connector | Hypervisor | TCP 443 |
| VDA | Cloud Connector | TCP 80 (both directions) |
| User | Citrix Cloud / Gateway | TCP 443 |
| User | VDA | TCP/UDP 443, 1494, 2598 |

### Profile 2 — DaaS + on-premises StoreFront

| From | To | Ports |
|------|----|-------|
| User | StoreFront | TCP 443 |
| StoreFront | Cloud Connector | TCP 443 (or 80) |
| StoreFront | Cloud Connector (STA) | TCP 443 (or 80) |

### Profile 3 — DaaS + on-premises NetScaler/Gateway

| From | To | Ports |
|------|----|-------|
| User | NetScaler/Gateway | TCP 443 |
| NetScaler/Gateway | Cloud Connector (STA) | TCP 443 (or 80) |
| NetScaler/Gateway | VDA | TCP 1494/2598 |

### Profile 4 — DaaS + Citrix Gateway service HDX proxy

Use this profile when the Gateway service proxies HDX because Rendezvous is not in use or a Rendezvous session has fallen back:

| From | To | Ports |
|------|----|-------|
| Cloud Connectors | Citrix Cloud | TCP 443 |
| VDA | Cloud Connector | TCP 80 both directions (registration/brokering baseline) |
| Cloud Connector | VDA | TCP 1494/2598 for the HDX proxy path |
| VDA | Citrix Gateway service | TCP 443 and UDP 443 when Rendezvous is enabled |

Deploy **at least three Cloud Connectors** for HDX proxy high availability and size them for concurrent sessions and throughput. A connector-proxied session is TCP only; do not expect EDT on that path. Validate the exact release's requirements before production.

### Optional PVS extension

If you also run PVS, add the connector-to-PVS management path (TCP 54321/54322) and the PVS data-plane rules. The connector itself never carries vDisk streaming. See [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

## 3.7 Example firewall policy (pseudo-config)

```text
# 1. Cloud Connector egress
allow tcp 443 from cc-subnet to citrix-cloud-fqdns
allow tcp 80  from cc-subnet to crl-ocsp-fqdns
allow udp 123 from cc-subnet to ntp-servers
allow tcp 53, udp 53 from cc-subnet to dns-servers
# If using a proxy:
allow tcp 443, tcp 8080 from cc-subnet to proxy

# 2. Management / registration
allow tcp 80 from vda-subnet to cc-subnet
allow tcp 80 from cc-subnet to vda-subnet
allow tcp 443 from storefront-subnet to cc-subnet
allow tcp 443 from netscaler-snip to cc-subnet

# 3. AD
allow tcp 53, udp 53, tcp 88, udp 88, tcp 135, tcp 389, udp 389,
      tcp 445, tcp 464, udp 464, tcp 3268, tcp 49152-65535
      from cc-subnet to dc-subnet

# 4. Hypervisor management
allow tcp 443 from cc-subnet to hypervisor-subnet
# Optional PVS management: allow tcp 54321/54322 from cc-subnet to pvs-subnet

# 5. ICA/HDX — direct, on-prem gateway, or working Rendezvous
allow tcp 1494, tcp 2598, tcp 443, udp 443 from user/gateway to vda-subnet
# Citrix Gateway service proxy/fallback only: permit the TCP proxy path to the VDA
allow tcp 1494, tcp 2598 from cc-subnet to vda-subnet
```

---

## 3.8 TLS inspection, proxy, and certificates

### Do not inspect Citrix Cloud traffic

The Cloud Connector validates Citrix Cloud certificates and uses a service key. SSL/TLS interception replaces the certificate chain and breaks trust. Exclude:

- Citrix Cloud FQDNs.
- Azure Service Bus endpoints.
- The connector's outbound 443 traffic in general.

### Proxy requirements

- **Unauthenticated** proxy (the connector does not support proxy authentication).
- Supports **CONNECT** to 443.
- Allows the Citrix Cloud FQDN allowlist.
- Configured in **WinHTTP**:
  ```powershell
  netsh winhttp set proxy proxy.lab.local:8080
  netsh winhttp show proxy
  ```
- The installer and the services both need proxy access.

### Certificate requirements

- Root and intermediate CAs for Citrix Cloud, Microsoft, Amazon Trust, and DigiCert.
- CRL/OCSP reachable on TCP 80.
- Accurate system time.
- Do not block the Windows certificate update mechanism.

---

## 3.9 Verification commands

### On the Cloud Connector

```powershell
# Outbound 443
Test-NetConnection citrix.cloud.com -Port 443

# DNS
Resolve-DnsName citrix.cloud.com

# Time
w32tm /query /status

# Proxy
netsh winhttp show proxy

# Connector services
Get-Service Citrix*

# Connector events
Get-WinEvent -LogName Application -ProviderName Citrix.CloudServices.AgentWatchDog -MaxEvents 50
```

### On the VDA

```powershell
# Registration port
Test-NetConnection <cloud-connector-fqdn> -Port 80

# DNS / time / Kerberos
Resolve-DnsName <cloud-connector-fqdn>
w32tm /query /status
klist

# VDA service
Get-Service CitrixDesktopService
```

### On the target device

```powershell
# Registration
Test-NetConnection <cloud-connector-fqdn> -Port 80

# ICA
Test-NetConnection <vda-ip> -Port 2598
```

---

## 3.10 Common firewall mistakes

| Mistake | Result | Fix |
|---------|--------|-----|
| Only opening TCP 443 outbound but blocking TCP 80 to CRLs | Connector install/health failures | Allow HTTP 80 to CRL/OCSP endpoints |
| Allowing VDA → CC 80 but not CC → VDA 80 | Registration succeeds; launches hang | Allow both directions |
| Using IP addresses for Citrix Cloud | Breaks when Citrix changes IPs | Use FQDNs |
| SSL-inspecting Citrix Cloud | Connector cannot connect | Exclude from inspection |
| Restricting RPC without a fixed range | AD lookups/connector health fail | Configure fixed RPC ports |
| Forgetting StoreFront/STA to CC | StoreFront 503 / Gateway STA errors | Allow 80/443 inbound to CC |
| Assuming 1494/2598 must always target the connector | Direct/Rendezvous sessions bypass it; Gateway service proxy/fallback may use it | Identify the actual session path, then permit only the required VDA inbound ports |

---

## 3.11 Check yourself

1. Which port does the Cloud Connector use for its management channel?
2. Why does the connector need TCP 80 outbound if "everything is 443"?
3. Which direction(s) must TCP 80 be open between VDA and connector?
4. Which port does the connector use to reach the PVS SOAP API, and when is it needed?
5. Does PVS vDisk streaming pass through the Cloud Connector?
6. Does ICA traffic pass through the Cloud Connector?
7. What port does an on-premises NetScaler use to reach the STA?
8. Why is SSL inspection a problem?
9. What happens if the connector cannot reach a domain controller?
10. Why should the connector not sit in the DMZ?

<details>
<summary>Answers</summary>

1. TCP 443.
2. Certificate revocation (CRL/OCSP) checks use HTTP 80.
3. Both directions.
4. TCP 54321/54322; only when Citrix Cloud must perform PVS site/catalog operations.
5. No — it is a local PVS ↔ target data path.
6. Normally no. Direct access, an on-premises gateway, and working Rendezvous bypass the connector. Citrix Gateway service non-Rendezvous mode and Rendezvous fallback can proxy ICA/HDX through it.
7. TCP 443 (recommended) or 80.
8. It replaces the certificate chain and breaks the connector's trust validation.
9. AD lookups and machine-account operations fail; VDA registration and catalogs can break.
10. It is an outbound-only agent; placing it in the DMZ expands attack surface without adding a needed inbound path.

</details>

---

**Key takeaways**

- **443 out, 80 in** is the connector's signature.
- **TCP 80 both ways** is the registration/brokering signature.
- **UDP 6910–6930** is the PVS streaming signature — context, not a CCC path.
- **1494/2598/443** is the ICA signature; the connector is in that path only for supported Gateway service proxy/fallback cases.
- If a port is open in the wrong place, it does nothing — put the rule on the actual path.

---

**Next:** [[Citrix/CCC/04_Operations_And_Troubleshooting]]
