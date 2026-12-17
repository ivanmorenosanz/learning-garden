---
tags: [citrix, ccc, cloud-connector, daas, learning]
created: 2026-10-27
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/resource-location/cc-scale-and-size.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
---

# 01 — What is the Cloud Connector?

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Next: [[Citrix/CCC/02_Communication_And_Registration]]

> **Goal:** Understand what the Cloud Connector is, why it exists, where it sits, and what it does — and does not — carry.

> [!info] Focus
> This learning path is about the **Citrix Cloud Connector**. PVS is included only where it touches the connector, as background for a full Citrix picture. The dedicated PVS path is [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]].

---

## 1.1 Why the Cloud Connector exists

Citrix Cloud runs the **control plane**: authentication, enumeration, brokering, configuration, monitoring, and licensing. Your apps and desktops run in a **resource location** that you control.

The problem is obvious:

- Citrix Cloud is on the public internet.
- Your hypervisors, Active Directory, PVS servers, and VDAs are inside a private network.
- You do **not** want to open inbound firewall ports, publish domain controllers, or build a site-to-site VPN just so Citrix can manage your estate.

The Cloud Connector solves this with a deliberately simple trick:

> **The connector is an outbound-only agent that lives in your network and keeps a long-lived connection to Citrix Cloud.**

Citrix Cloud can now send management requests "down" that connection. The connector performs the request locally — an LDAP lookup, a hypervisor API call, a broker command to a VDA — and sends the result back "up". No inbound internet path is required.

**Analogy:** the connector is a diplomatic courier. The embassy (Citrix Cloud) never enters your country. The courier lives in your country, reports to the embassy by phone, and carries out permitted errands locally.

---

## 1.2 The whole architecture on one page

![[Citrix/CCC/diagrams/01-big-picture.jpg]]


Read the diagram in four zones:

| Zone | What lives there | Job |
|------|------------------|-----|
| **User side** | Workspace app, browser, optional StoreFront, optional NetScaler/Gateway | Authenticate, enumerate, launch |
| **Citrix Cloud** | Workspace, Broker, Config, Monitor, Licensing | Control plane: decide *what* and *where* |
| **Resource location** | Cloud Connectors, AD/DNS/DHCP, hypervisor API, PVS farm, target devices | Execute: run and manage the workloads |
| **PVS farm** (inside the resource location) | PVS servers, SQL, vDisk store | Stream the image to target devices |

The important arrows:

- **Solid line, user → Citrix Cloud (443):** authentication and resource enumeration.
- **Solid line, Citrix Cloud ↔ Cloud Connector (443 outbound):** the management channel.
- **Solid line, Cloud Connector ↔ VDA (TCP 80):** registration and brokering control.
- **Solid line, user → VDA (ICA/HDX):** the actual session. It bypasses Citrix Cloud and the connector.
- **Solid line, target device → PVS (UDP 6910–6930):** vDisk streaming. It bypasses Citrix Cloud and the connector.

---

## 1.3 The three planes (the mental model that makes troubleshooting easy)

![[Citrix/CCC/diagrams/02-planes.jpg]]

### Plane 1 — Control plane (Citrix Cloud)

This is the brain:

- **Workspace** — user-facing store, authentication, resource enumeration.
- **Broker** — decides which machine will serve a session, reserves it, and issues the ICA ticket.
- **Configuration** — machine catalogs, delivery groups, policies, hosting connections.
- **Monitor** — sessions, historical data, alerts.
- **Licensing** — license usage and enforcement.
- **Studio / Web Studio** — the admin UI.

If the control plane is healthy but a connector is down, existing sessions usually keep running; **new registrations and new launches** in that resource location are affected.

### Plane 2 — Management and registration plane (resource location)

This is the translator between cloud intent and on-prem reality:

- **Cloud Connector** — outbound channel, AD proxy, broker proxy, hypervisor proxy, PVS management proxy, STA provider, config synchronizer.
- **Active Directory / DNS / DHCP** — identity, name resolution, address assignment.
- **Hypervisor API** — create, power on, power off, delete VMs.
- **PVS SOAP and management** — create and manage PVS catalogs, sites, and target devices.

This plane carries **commands and metadata**, not pixels.

### Plane 3 — Data plane (never through Citrix Cloud)

This is where the real work happens:

- **ICA / HDX** — keyboard, screen, audio, USB, printing, etc. User ↔ VDA.
- **PVS streaming** — vDisk blocks. PVS server ↔ target device.

This plane is deliberately kept local. It scales with your network and storage, not with Citrix Cloud's service.

> **Rule of thumb:** if a problem affects *one user's session quality*, think data plane. If it affects *registration, enumeration, or launching*, think control/management plane.

---

## 1.4 Component-by-component

### Citrix Cloud (control plane)

| Service | Role | What it does **not** do |
|---------|------|--------------------------|
| Workspace | User entry point | Does not carry ICA traffic |
| Broker | Session placement | Does not stream vDisks |
| Config | Catalog, delivery group, policy data | Does not store user documents |
| Monitor | Telemetry and history | Does not proxy sessions |
| Licensing | License checks | Does not manage PVS |
| Studio / Web Studio | Admin UI | Does not talk directly to your hypervisor |

### Cloud Connector

A dedicated Windows Server, domain-joined, inside the private network. Key properties:

- **Outbound TCP 443** to Citrix Cloud. No inbound internet.
- **Stateless** from the service's perspective: any healthy connector can serve any request.
- **Installed services** include the agent/watchdog, AD provider, remote broker provider, remote HCL (hypervisor) server, config synchronizer, STA service, WEM services, and monitor service.
- **One resource location can have many connectors.** At least two are required for production; N+1 is the recommended model.
- **A zone is created automatically** when you add a connector to a resource location. Zones give you fault isolation and let you place workloads close to their resources.

What the connector actually does:

1. Maintains the outbound WebSocket to Citrix Cloud.
2. Proxies VDA registration and broker commands.
3. Performs AD lookups and machine-account operations.
4. Calls hypervisor APIs for power management and provisioning.
5. Proxies PVS site/catalog operations where the DaaS workflow requires it.
6. Acts as an STA for on-premises NetScaler/Gateway.
7. Serves StoreFront XML and authentication traffic when you use an on-premises StoreFront.
8. Syncs configuration for Local Host Cache (optional, design-dependent).

### Resource location

The network and security boundary that contains the connectors and the resources they manage. It is not a "Citrix Cloud region". You can have:

- One resource location per datacenter.
- Multiple resource locations for geography, business units, or failure isolation.
- One resource location with multiple zones for finer fault isolation.

### VDA (Virtual Delivery Agent)

The agent inside the machine that actually runs the session. It:

- Registers with a Cloud Connector (or an on-prem Delivery Controller in a hybrid deployment).
- Receives broker commands.
- Hosts the ICA/HDX stack.
- Applies Citrix policies.

The VDA's registration target is controlled by **`ListOfDDCs`**, which in a DaaS deployment contains the Cloud Connector FQDNs.

### PVS (Citrix Provisioning)

A separate image-delivery system:

- Stores a **vDisk** (a shared base image).
- **Streams** blocks to target devices over UDP.
- Lets many machines boot from one image without copying it to every VM.
- Keeps image management in the PVS console, not in Citrix Cloud.

PVS is **context**, not the focus of this path. The connector only touches PVS for registration and catalog operations; streaming never transits it. See [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

### Optional access layer: StoreFront and NetScaler/Gateway

You do not need these for a pure cloud Workspace deployment, but many enterprises keep them:

- **StoreFront (on-premises):** authenticates users and provides the store. It talks to the Cloud Connector for XML brokering and STA.
- **NetScaler / Gateway:** provides external access, SSL offload, and HDX proxy. It talks to the Cloud Connector for STA tickets.

Both are **access-layer** components. They are not the control plane and they are not the data plane.

### Active Directory, DNS, DHCP, time

Boring, but critical:

- The connector must be domain-joined.
- Kerberos requires accurate time (UTC) and correct DNS.
- VDAs need machine accounts and DNS records.
- PVS target devices need DHCP/PXE or BDM configuration.
- Certificates require valid CRLs and trust chains.

---

## 1.5 Who owns what

| Thing | Owner | Where it lives | Backed up by |
|-------|-------|----------------|--------------|
| Workspace, Broker, Config, Monitor | Citrix | Citrix Cloud | Citrix |
| Cloud Connector VM | You | Resource location | Rebuild from installer |
| Active Directory | You | Resource location | Your AD backup |
| Hypervisor | You | Resource location | Your hypervisor backup |
| VDA image | You | PVS vDisk or MCS template | Your image process |
| PVS farm / SQL / store | You | Resource location | SQL + storage backup |
| User data / profiles | You | Resource location | Your file/profile backup |
| ICA session | You + user | User ↔ VDA | N/A (transient) |

---

## 1.6 What the Cloud Connector is — and is not

| It **is** | It is **not** |
|-----------|----------------|
| An outbound-only management agent | A reverse proxy for ICA/HDX |
| A proxy for AD, broker, hypervisor, PVS operations | A StoreFront replacement |
| A stateless, horizontally scalable component | A load balancer |
| A domain-joined Windows Server | A domain controller |
| A STA provider for on-prem Gateway | A Citrix Gateway |
| A configuration cache for LHC (optional) | The PVS streaming server |

Common misconceptions:

- **"All traffic goes through the connector."** No. Only control/management traffic. ICA and PVS streaming stay in the data plane.
- **"The connector must be in the DMZ."** No. Citrix recommends the private network, not the DMZ. It dials out; nothing dials in from the internet.
- **"PVS runs in Citrix Cloud."** No. PVS is always yours. Citrix Cloud creates catalogs and brokers; PVS streams locally.
- **"One connector is enough."** No. Two minimum, N+1 recommended. Upgrades restart connectors one at a time, so a third connector is common for continuous availability.
- **"The connector stores the site database."** No. The broker configuration lives in Citrix Cloud; the connector caches what it needs for LHC and proxies requests.

---

## 1.7 Failure domains: what happens when something breaks

![[Citrix/CCC/diagrams/07-failure-domains.jpg]]

| Failure | User impact | What still works | What to check |
|---------|-------------|------------------|---------------|
| One connector down | Usually none | All traffic via the remaining connector(s) | Resource Locations health, event logs |
| All connectors in a resource location down | New registrations/launches in that location fail; existing ICA sessions continue | Existing sessions, PVS streaming, local network | Connector health, outbound 443, proxy, DNS |
| Citrix Cloud outage | New brokering may fail; existing sessions continue | Existing ICA sessions; PVS streaming; local access | status.cloud.com, LHC/service continuity design |
| AD/DNS down | New registrations/logons fail; existing sessions continue | Existing sessions | DC health, DNS, time |
| Hypervisor API down | Power operations and provisioning fail | Running machines and sessions | Hypervisor, hosting connection |

**Design consequence:** HA is layered. Two connectors protect the management channel; AD/DNS and the hypervisor protect identity and power operations. PVS has its own HA (servers, SQL, store) and does not change the connector design.

---

## 1.8 PVS in one paragraph (context only)

PVS is an optional image-delivery system inside the resource location. It streams a shared vDisk to target devices; the VDA on each target registers with the Cloud Connector like any other VDA. PVS streaming, PVS SQL, and ICA never transit the connector. If you support PVS, the connector-related parts are catalog creation, AD machine accounts, hypervisor power operations, and VDA registration — not the streaming data path.

For the full PVS picture, use [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]]; for the boundary between PVS and the connector, use [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

---

## 1.9 Check yourself

1. In one sentence, why does Citrix Cloud need a Cloud Connector?
2. Which direction does the initial connection go: cloud → connector, or connector → cloud?
3. Which port carries VDA registration? Which port carries ICA?
4. Name three things the Cloud Connector proxies.
5. Name three things that do **not** pass through the Cloud Connector.
6. Why is a connector described as "stateless"?
7. What is the difference between a resource location and a zone?
8. If one connector dies, what happens to existing user sessions?
9. If Citrix Cloud is unavailable, can users still use existing sessions? Can they launch new ones?
10. Which component actually carries the user session: the connector, Citrix Cloud, or the VDA?

<details>
<summary>Answers</summary>

1. To provide an outbound-only management channel from Citrix Cloud into a private resource location without inbound firewall rules.
2. Connector → cloud (outbound TCP 443).
3. Registration: TCP 80 (classic WCF; WebSocket over 443 is also possible). ICA: 1494, 2598, or 443 (TCP/UDP).
4. AD, broker/VDA registration, hypervisor API, PVS operations, STA, StoreFront XML (any three).
5. ICA/HDX session traffic, PVS vDisk streaming, user data, PVS SQL traffic (any three).
6. Any healthy connector can serve any request; state is held in Citrix Cloud, not on the connector.
7. A resource location is the network/security boundary; a zone is a logical subdivision created when you add connectors, used for fault isolation and placement.
8. Existing sessions continue; the remaining connectors take over new control-plane work.
9. Existing sessions usually continue; new launches may fail unless you designed service continuity/LHC.
10. The VDA. The connector brokers; Citrix Cloud decides; the VDA runs the ICA/HDX session.

</details>

---

**Key takeaways**

- CCC is an **outbound-only management agent**, not a data-path proxy.
- Three planes: **control**, **management/registration**, **data**.
- Two connectors minimum; N+1 for production.
- PVS is optional context: it streams locally and never transits the connector.
- Most "Citrix is down" incidents are actually **one plane** failing, not all three.

---

**Next:** [[Citrix/CCC/02_Communication_And_Registration]]
