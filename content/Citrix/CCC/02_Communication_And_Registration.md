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
  - https://docs.citrix.com/en-us/citrix-gateway-service/citrix-gateway-service-for-storefront.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/rendezvous-protocol.html
---

# 02 — Communication and registration

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/01_What_Is_The_Cloud_Connector]] · Next: [[Citrix/CCC/03_Ports_And_Firewall]]

> **Goal:** After this chapter you can trace any Citrix DaaS flow — connector bootstrap, VDA registration, user launch, admin action, StoreFront/STA — and name the port, direction, and failure symptom.

---

## 2.1 Two conversations, one connector

The Cloud Connector has two very different conversations:

| Conversation | Direction | Protocol / port | Purpose |
|--------------|-----------|-----------------|---------|
| **Connector ↔ Citrix Cloud** | Outbound only | TCP 443, TLS 1.2/1.3, long-lived WebSocket | Management, configuration, health, brokering proxy |
| **Connector ↔ VDA** | Both directions on the LAN | TCP 80, Kerberos-authenticated | VDA registration and broker commands |
| **StoreFront/Gateway → Connector** | Inbound on the LAN | TCP 80 or 443 | XML brokering and STA tickets |

The data plane is not one single path. PVS streaming never involves the connector; the HDX path depends on how the user accesses the session:

| Conversation | Direction | Protocol / port | Purpose |
|--------------|-----------|-----------------|---------|
| **User ↔ VDA** (direct, on-prem gateway, or working Rendezvous) | End to end | ICA/HDX: TCP/UDP 443, 1494, 2598 | The actual session; normally bypasses CCC |
| **Citrix Gateway service ↔ Cloud Connector ↔ VDA** | Gateway service to resource location | TCP proxy path; VDA commonly accepts 1494/2598 | **Non-Rendezvous mode or Rendezvous fallback** can proxy HDX through CCC |
| **PVS ↔ target device** (context) | Local network | UDP 6910–6930 (plus boot ports) | vDisk streaming — never carried by CCC |

The rest of this chapter walks through each conversation.

---

## 2.2 Connector bootstrap: from installer to "Connected"

### Prerequisites that matter

Before the installer runs, verify:

- Windows Server 2016–2025, **not Server Core**.
- Domain-joined to the forest you want to manage.
- **UTC time accurate** (within a few minutes).
- DNS resolves Citrix Cloud FQDNs and your domain.
- Outbound **TCP 443** to Citrix Cloud; **TCP 80** to CRL/OCSP endpoints for certificate validation.
- .NET Framework 4.7.2+ and .NET 8.
- Not a domain controller; not shared with other Citrix components.
- Proxy (if used) configured in **WinHTTP**, not only Internet Explorer settings.
- TLS inspection **disabled** for Citrix Cloud traffic.

### The bootstrap sequence

![[Citrix/CCC/diagrams/03-registration.jpg]]

1. **Download** `cwcconnector.exe` from **Citrix Cloud → Resource Locations**.
2. **Install** on the dedicated server. The installer creates the agent services and asks you to sign in to Citrix Cloud.
3. **Authenticate** with a Citrix Cloud administrator account. The connector receives a **service key** (a credential used for subsequent machine-to-machine authentication).
4. **Outbound connection**: the connector opens TCP 443 to Citrix Cloud and establishes a **long-lived WebSocket**.
5. **Health check**: the connector reports health; it appears in **Resource Locations** as connected.
6. **Configuration sync**: Citrix Cloud pushes resource-location settings, and the connector begins proxying requests.

The key event log entry is:

| Event | Meaning |
|-------|---------|
| **10000** | Connected to the messaging service (WebSocket established) |
| **10001** | Connected through a web proxy |
| **10002** | Unable to connect to the messaging service |
| **10003** | Unable to connect through the web proxy |
| **10004** | Clock out of sync |
| **10005–10008** | Hourly health check transitions |
| **10100** | Connected to the AD forest |
| **10101–10102** | Unable to connect to the forest |

Logs live in `C:\ProgramData\Citrix\WorkspaceCloud\Logs`.

### What "connected" really means

A green connector in the console means:

- The outbound 443 WebSocket is established.
- The connector can reach Citrix Cloud endpoints.
- The hourly health check passed.

It does **not** guarantee that:

- The connector can reach your hypervisor.
- The connector can reach PVS SOAP if you create PVS catalogs (optional).
- The VDA can reach the connector on port 80.
- AD lookups work for every domain.

That is why "connector healthy" and "VDA registered" are separate checks.

---

## 2.3 VDA registration: the most important flow

### The address book: `ListOfDDCs`

Every VDA needs to know where to register. In a DaaS deployment, that list contains the **Cloud Connector FQDNs**, not on-prem Delivery Controllers.

Where it comes from:

- Set at VDA install time (`/controllers` or the installer UI).
- Stored in the registry and updated by Citrix policy.
- Can be overridden with the `ListOfDDCs` registry value.

Use **FQDNs**, not a load-balanced IP or alias. Registration uses Kerberos, which validates the **SPN** of the target. A load-balanced IP does not have the right SPN, and mutual authentication fails.

### The registration sequence

1. **VDA starts** (boot, service restart, or network change).
2. **DNS lookup** of the connector FQDN from `ListOfDDCs`.
3. **TCP connection** to the connector on **port 80**.
4. **Kerberos mutual authentication**:
   - The VDA proves its identity to the connector.
   - The connector proves its identity to the VDA via its SPN.
5. **Registration request** is sent to the connector.
6. The connector **proxies the registration** to Citrix Cloud over its existing outbound 443 channel.
7. Citrix Cloud accepts the VDA, returns configuration and policy, and the machine appears as **Registered**.
8. A **heartbeat/registration channel** stays open. The VDA re-registers after a reboot, a connector change, or a network reset.

### Two channels, not one

Registration creates two directions of communication:

- **VDA → connector:** "I am here, here is my state."
- **Connector → VDA:** "Run this command, prepare this session, apply this policy."

Both use **TCP 80** on the LAN. This is why firewall rules must allow **bidirectional** TCP 80 between VDAs and connectors, not just one direction.

### What the states mean

| State | Meaning | Typical cause |
|-------|---------|---------------|
| **Registered** | Healthy control channel; machine can be brokered | — |
| **Unregistered** | VDA cannot complete registration | Port 80 blocked, DNS, time skew, SPN, connector down, domain trust |
| **Unknown** | Controller/connector has no recent data | Connector down, machine powered off, network partition |
| **Registration denied** | Authentication or policy rejection | Certificate, Kerberos, machine account, policy |

### The 90-minute rule

The **controller/connector list** is refreshed on a roughly **90-minute** cycle. If you add or remove connectors, VDAs may take up to 90 minutes to learn the new list (or you can restart the Citrix Desktop Service to speed it up). This is separate from the registration heartbeat itself.

### Common registration failures

| Symptom | Check first |
|---------|-------------|
| All VDAs unregistered after a connector change | Connector health, `ListOfDDCs`, port 80 |
| One VDA unregistered | VDA time, DNS, machine account, Citrix Desktop Service |
| Intermittent registration | Packet loss, port 80 inspection, connector CPU/memory |
| "Cannot connect to controller" event 1002 | DNS, firewall, time skew, SPN |
| Registrations work but launches fail | Broker ↔ VDA command path, port 80 return traffic, VDA health |

---

## 2.4 User launch: what happens when someone clicks an icon

![[Citrix/CCC/diagrams/04-launch.jpg]]

### Step by step

1. **User opens Workspace** (cloud) or StoreFront (on-prem).
2. **Authentication** happens against the configured identity provider (Citrix identity, Entra ID, AD + FAS, SAML, etc.).
3. **Enumeration**: Workspace asks the Broker which apps/desktops the user is entitled to.
4. **Launch request**: the user clicks an icon. Workspace sends the launch request to the Broker.
5. **Broker selects a machine**: it filters by delivery group, registration state, load, zone, and policies.
6. **Broker → connector → VDA**: the broker sends a prepare/reserve command through the connector to the VDA over TCP 80.
7. **VDA responds**: ready, session state, machine identity.
8. **Broker issues an ICA file** containing the VDA address, a short-lived ticket, and connection details.
9. **Workspace app connects to the VDA**:
   - Directly on the LAN: ICA/HDX to the VDA.
   - Through an on-premises NetScaler/Gateway: ICA/HDX through that gateway.
   - Through Citrix Gateway service with working Rendezvous: a direct VDA ↔ Gateway service path.
   - Through Citrix Gateway service without Rendezvous, or after Rendezvous fallback: HDX is proxied through the Cloud Connector.
10. **Session runs**: pixels, input, audio, USB, and printing flow **user ↔ VDA**. The connector is out of path for direct/on-prem/Rendezvous sessions, but is in path for Gateway service proxy/fallback sessions.

### What the ICA ticket does

The ticket is a **single-use, short-lived credential** that proves the client is allowed to connect to that specific VDA for that session. It is validated by the VDA (and by the STA/Gateway in a gateway deployment). It is not a password and it is not reusable.

### Where the connector is — and is not

For direct LAN access, an on-premises gateway, or a working Rendezvous session, the connector is **not** an ICA/HDX proxy. It does not see screen pixels, keystrokes, drive mappings, or audio on those paths.

The exception is **Citrix Gateway service**:

- **Non-Rendezvous mode:** the Gateway service uses Windows Cloud Connectors as the HDX proxy between the service and VDAs.
- **Rendezvous fallback:** if EDT fails, the session falls back to TCP with Rendezvous; if that also fails, it can fall back to proxying through Cloud Connectors.
- **Transport consequence:** EDT with Gateway service requires Rendezvous. A connector-proxied HDX path is TCP only.

So a slow or disconnected session on a direct/Rendezvous path usually does not implicate the connector; the same symptoms on a Gateway service proxy path can be a connector CPU, memory, NIC, or firewall issue.

---

## 2.5 Admin operations: how Studio reaches your datacenter

When an administrator changes something in Studio/Web Studio, the request travels through the same outbound channel:

```
Studio (browser)
   → Citrix Cloud API / Config
      → Cloud Connector (outbound 443 channel)
         → AD / hypervisor / PVS / VDA
            → result back up the chain
```

Examples:

| Admin action | What the connector does |
|--------------|-------------------------|
| Create a machine catalog | Calls the hypervisor API, creates AD machine accounts, may call PVS |
| Add machines to a catalog | Creates AD accounts, provisions VMs, registers them |
| Power on/off a machine | Calls the hypervisor API |
| Update a policy | Pushes configuration; the VDA picks it up |
| Enumerate users/groups | LDAP queries to AD |
| Create a PVS catalog | Calls PVS site/catalog APIs and the hypervisor |
| Run a health check | Probes VDA ports and registration state |

If the connector is offline, these operations fail **even though the Citrix Cloud console is up**. The console is the control plane; the connector is the hands.

---

## 2.6 StoreFront, NetScaler, and STA

Many enterprises keep an on-premises access layer. The flows are slightly different.

### On-premises StoreFront

```
User → StoreFront → Cloud Connector (80/443) → Citrix Cloud Broker
```

- StoreFront authenticates the user (or passes through authentication).
- StoreFront requests enumeration and launch data from the Cloud Connector using the Citrix XML protocol.
- The connector proxies those requests to Citrix Cloud.
- StoreFront receives the ICA file and hands it to the Workspace app.

Port: **TCP 443 inbound to the connector** is recommended; TCP 80 works but is not recommended.

### On-premises NetScaler/Gateway

```
User → NetScaler/Gateway → Cloud Connector (80/443) for STA
User → NetScaler/Gateway → VDA (1494/2598) for ICA
```

- The gateway needs **STA tickets** to validate session launch requests.
- The Cloud Connector hosts a **Secure Ticketing Authority** service and acts as the STA endpoint.
- The gateway validates the ticket, then proxies ICA to the VDA.

Port: **TCP 443 inbound to the connector** is recommended; TCP 80 is the fallback.

### Citrix Gateway service (cloud)

If you use the cloud Gateway service instead of an on-premises NetScaler:

- Citrix Gateway service handles external access.
- The connector still registers VDAs and brokers sessions.
- With working **Rendezvous**, the VDA connects directly and securely to the Gateway service/control plane, bypassing the connector for HDX (V2 can also bypass it for control traffic).
- In **non-Rendezvous mode**, the Gateway service proxies HDX through the Windows Cloud Connector.
- If EDT negotiation fails, the session falls back to TCP with Rendezvous; if that fails, it can fall back to proxying through Cloud Connectors.
- VDAs must accept the session flow on **TCP 1494/2598** when using Gateway service. EDT is only available on the Rendezvous path; connector-proxied HDX uses TCP.

> [!tip] Minimum connector count for HDX proxy
> Citrix recommends **at least three Cloud Connectors** when they function as HDX proxies. The official capacity table is a starting point (for example, a tested single 2-vCPU/8-GB connector handled 500 concurrent HDX connections at 100 Mbps under Citrix's test conditions), not a hard limit. Size and test for your own workload; see [HDX proxy sizing and scale considerations](https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html).

### Which access path should you use?

| Requirement | On-prem StoreFront + NetScaler | Cloud Workspace + Gateway service |
|-------------|-------------------------------|-----------------------------------|
| Maximum control over authentication UI | Yes | Limited |
| No on-prem access components | No | Yes |
| Existing NetScaler investment | Leverage it | Replace or coexist |
| Complex custom StoreFront branding | Yes | Limited |
| Fastest path to cloud | No | Yes |

---

## 2.7 Proxy, TLS, and certificates

### Proxy

The connector supports an **unauthenticated web proxy** for outbound traffic.

- Configure it in **WinHTTP** (`netsh winhttp set proxy ...`), because the connector services use WinHTTP/WinINet.
- Both the **installer** and the **services** need internet access.
- Do not rely only on Internet Explorer LAN settings.
- Allow **CONNECT** to TCP 443 for Citrix Cloud FQDNs.
- Exclude Citrix Cloud traffic from **SSL/TLS inspection**. The connector uses certificate pinning/validation; interception breaks it.

### Certificates

The connector validates:

- Citrix Cloud TLS certificates.
- Microsoft/Azure Service Bus certificates.
- Code-signing certificates for updates.

Requirements:

- Root and intermediate CAs present in the Windows certificate store.
- **CRL/OCSP** reachable on **HTTP 80** (this is certificate validation, not connector traffic).
- Correct system time; a skewed clock causes TLS and Kerberos failures.

### TLS versions

TLS 1.2 is required; TLS 1.3 is negotiated where supported. Keep both enabled.

---

## 2.8 Timing and heartbeat summary

| Event | Typical interval | Notes |
|-------|------------------|-------|
| Connector WebSocket | Long-lived | Reconnects automatically after network/proxy issues |
| Connector health check | Hourly | Event IDs 10005–10008 |
| VDA registration heartbeat | Continuous | Re-register after reboot/network change |
| Connector list refresh | Up to 90 minutes | Restart Citrix Desktop Service to accelerate |
| Configuration changes | Near real-time | Pushed over the WebSocket |
| Certificate/CRL checks | Periodic | Port 80 to CRL/OCSP endpoints |
| Connector reboot coordination | One at a time | Citrix Cloud coordinates restarts |

---

## 2.9 Traffic matrix: what goes where

| Flow | Source → Destination | Port | Through Cloud Connector? | Through Citrix Cloud? |
|------|----------------------|------|---------------------------|------------------------|
| User authentication / enumeration | Workspace app → Citrix Cloud | TCP 443 | No | Yes |
| VDA registration | VDA → Cloud Connector | TCP 80 | Yes (terminates) | Metadata only |
| Broker command | Cloud Connector → VDA | TCP 80 | Yes (initiates) | Metadata only |
| ICA/HDX (direct or Rendezvous) | User → VDA, or VDA ↔ Gateway service | TCP/UDP 443, 1494, 2598 | No | No (Gateway service only for Rendezvous) |
| ICA/HDX (on-prem gateway) | User → Gateway → VDA | TCP 443, 1494, 2598 | No | No (gateway only) |
| ICA/HDX (Gateway service proxy/fallback) | Gateway service → Cloud Connector → VDA | TCP; VDA commonly 1494/2598 | **Yes (HDX proxy)** | Gateway service path |
| PVS streaming | PVS server → target device | UDP 6910–6930 | No | No |
| PVS boot | Target device ↔ PVS | UDP 67/68/69, 4011, 6969 | No | No |
| PVS management | Console/Cloud Connector → PVS | TCP 54321/54322 | Sometimes | Metadata only |
| AD lookup | Cloud Connector → DC | TCP/UDP 389, 88, 53, 3268, 445 | Yes (originates) | No |
| Hypervisor API | Cloud Connector → hypervisor | TCP 443 (vendor-specific) | Yes (originates) | No |
| StoreFront XML | StoreFront → Cloud Connector | TCP 80/443 | Yes (terminates) | Metadata only |
| Gateway STA | NetScaler → Cloud Connector | TCP 80/443 | Yes (terminates) | Metadata only |
| Monitoring/telemetry | Cloud Connector → Citrix Cloud | TCP 443 | Yes (originates) | Yes |

---

## 2.10 Failure symptoms by flow

| Flow broken | What users see | First checks |
|-------------|----------------|--------------|
| Connector → cloud | Connector "not in contact"; new registrations/launches fail | 443 egress, proxy, DNS, clock, event 10002 |
| VDA → connector | VDA unregistered; machine unavailable | TCP 80, DNS, time, SPN, connector health |
| Connector → VDA | Launch hangs/fails after enumeration | TCP 80 return path, VDA service, firewall |
| Broker/cloud | Enumeration fails for all users | status.cloud.com, Workspace auth, identity provider |
| ICA path | Session launches but disconnects or performs poorly | Identify direct vs Rendezvous vs Gateway service proxy; check Gateway/VDA 1494/2598/443, network, HDX policies, and connector resources if proxied |
| StoreFront XML | StoreFront returns 503/504 | Connector 80/443, StoreFront monitor, STA |
| Gateway STA | "Cannot complete your request" / STA error | Connector 80/443, STA service, time |

---

## 2.11 Check yourself

1. Which side initiates the connector ↔ Citrix Cloud connection?
2. What port does classic VDA registration use, and why is Kerberos important?
3. Why can't you use a load-balanced IP in `ListOfDDCs`?
4. What are the two directions of the VDA ↔ connector channel?
5. At what point does ICA traffic start, and does it pass through the connector?
6. How does an on-premises StoreFront get enumeration data from Citrix Cloud?
7. What does a NetScaler use the Cloud Connector for?
8. Why does SSL inspection break the connector?
9. A user can enumerate resources but launches hang. Which flow do you check first?
10. Which two flows use TCP 80, and in which direction?

<details>
<summary>Answers</summary>

1. The connector initiates outbound TCP 443 to Citrix Cloud.
2. TCP 80; Kerberos provides mutual authentication and protects the registration channel.
3. Kerberos validates the SPN; a load-balanced IP/alias does not have the correct SPN.
4. VDA → connector (registration/state) and connector → VDA (broker commands/policy).
5. After brokering, when the Workspace app receives the ICA file. It normally goes user ↔ VDA (directly, via an on-premises gateway, or via working Rendezvous), **not** through the connector. Citrix Gateway service non-Rendezvous mode and Rendezvous fallback are the exceptions: they can proxy HDX through the connector.
6. Through the Cloud Connector's XML/broker proxy over 80/443.
7. STA ticket validation (and optionally XML brokering).
8. The connector validates Citrix Cloud certificates; interception replaces them and breaks trust/pinning.
9. The connector → VDA command path (TCP 80), then the ICA path.
10. VDA → connector (registration/state) and connector → VDA (broker commands/policy).

</details>

---

**Key takeaways**

- Two conversations: **443 outbound** to Citrix Cloud, **80 Kerberos** to VDAs.
- Registration is bidirectional; open port 80 both ways.
- ICA **usually** bypasses the connector; Gateway service non-Rendezvous and Rendezvous fallback can proxy it. PVS streaming never transits the connector.
- StoreFront/NetScaler use the connector for XML and STA.
- Most launch failures are either **registration** (80) or **ICA path** (1494/2598/443) — not the connector's 443 channel.

---

**Next:** [[Citrix/CCC/03_Ports_And_Firewall]]
