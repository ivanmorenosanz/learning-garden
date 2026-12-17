---
tags: [citrix, citrix-cloud, cloud-connector, zones, architecture, learning]
created: 2026-10-14
updated: 2026-11-24
source:
  - https://docs.citrix.com/en-us/citrix-daas/overview
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details
  - https://docs.citrix.com/en-us/citrix-daas/secure
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/resource-location
  - https://docs.citrix.com/en-us/citrix-daas/manage-deployment/zones
  - https://docs.citrix.com/en-us/citrix-gateway-service/citrix-gateway-service-for-storefront.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/rendezvous-protocol.html
---

# 01 — Cloud architecture & connector

> Up: [[CitrixCloud|Citrix Cloud index]]

The whole architecture reduces to a boundary: on one side the **control plane** in Citrix Cloud, on the other the **resource locations** you own, joined by the **Cloud Connector**. If you understand what a connector is and which direction it talks, you understand the troubleshooting model.

## Control plane vs resource location

```text
      Citrix Cloud (control plane)                     Resource location (customer)
 ┌───────────────────────────────────────┐        ┌────────────────────────────────────────┐
 │ Delivery Controller (broker)          │        │  Cloud Connector (×2+ baseline;        │
 │ Site DB · Studio · Monitor            │◄──443──►│  ×3+ when proxying HDX; domain-joined) │
 │ Licensing                             │ outbound│  VDAs  (register via the connector)    │
 │ StoreFront Cloud (optional)           │        │  Active Directory domain controllers    │
 └───────────────────────────────────────┘        │  Hypervisors / host connections         │
                                                   │  StoreFront (customer) · Gateway · FAS  │
                                                   └────────────────────────────────────────┘
```

- **Citrix-managed**: Delivery Controllers, the site database, Studio, Monitor, licensing. Citrix handles their redundancy, updates and patching.
- **Customer-managed**: everything in the resource location, plus the connectors.

## The Cloud Connector

- It is the **communications channel** between Citrix Cloud and the resource location. In the resource location it **acts as a proxy for the Delivery Controller** — a VDA registers with "a Delivery Controller" using the local connector as its proxy.
- It is a **domain-joined Windows machine** running the connector services. Onboarding it registers the **domain(s)** it lives in with Citrix Cloud (visible under *Identity and Access Management → Domains*), which is how AD group assignment and VDA registration are enabled.
- It is installed from the Citrix Cloud console (`cwcconnector.exe`) and chooses its resource location during setup.

### How connectors pair and stay available

- **At least two connectors per resource location** for baseline control-plane HA, ideally more, using an **N+1** model (size for the load, add one for resilience).
- **At least three connectors** when Citrix Gateway service proxies HDX through them. Size CPU, memory, NIC, and throughput for the proxy workload using the official [HDX proxy sizing guidance](https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html).
- Connectors are **stateless** and load is distributed across all of them automatically — there is no manual load-balancing configuration.
- If one is unavailable, the others keep the resource location connected. If all are down, VDAs in that zone cannot register with the cloud (Local Host Cache, below, may still broker).

### What a connector actually carries

| Traffic | Direction | Purpose |
|---|---|---|
| Connector ↔ Citrix Cloud | **Outbound HTTPS (TCP 443) only** | Broker/registration/config/monitoring; can traverse an HTTP proxy |
| Connector ↔ VDAs | Inbound/outbound (port 80 commonly used, plus 1494/2598 when the Gateway service is in play) | Registration and brokering; **HDX proxy** for Gateway service non-Rendezvous or Rendezvous fallback |
| Connector ↔ StoreFront | Inbound 443 (recommended) or 80 | Resource enumeration / STA for customer-hosted StoreFront |
| Connector ↔ Gateway (as STA) | Inbound 443 (recommended) or 80 | Session ticket validation |
| Connector ↔ AD domain controllers | Standard AD ports | User/group resolution and VDA machine accounts |
| Connector ↔ hypervisors | Outbound | Power management and provisioning, per host connection |

### What does *not* need inbound firewall from Citrix

This is the point that makes DaaS easy to sell to a network team:

- **All TLS connections between the Cloud Connector and Citrix Cloud are initiated by the connector, outbound.** *"No in-bound firewall port mapping is required."* No Citrix IP ranges need to reach into the network for the control plane.
- The wide-area flow is **connector → `*.cloud.com` over 443**. Proxies are supported.
- The exceptions are local: if you route session traffic through **Citrix Gateway service**, VDAs must accept the session flow (1494/2598). In non-Rendezvous mode, or after Rendezvous fallback, the Cloud Connector proxies HDX between the Gateway service and the VDA. A connector-proxied path is TCP only.

## StoreFront / Workspace behaviour

Two access tiers exist, and both can be used at once:

| Access tier | Who runs it | Notes |
|---|---|---|
| **Citrix StoreFront Cloud** (Workspace) | Citrix | The managed Workspace/StoreFront; needs no on-prem access infrastructure. |
| **StoreFront** (customer) | Customer, usually behind a Gateway | Retains credential/local-network control and can serve the resource location when the WAN to Citrix Cloud is down (Local Host Cache). |

The access tier is a *separate* concern from brokering: the Controller decides which machine a launch lands on; StoreFront/Workspace presents the resources and hands the launch to the Controller (via the connectors). A customer Gateway in front of StoreFront is also where MFA/SAML and **FAS** SSO live (see [[Citrix/FAS|FAS]]).

## Zones

- **A resource location *is* a zone.** Creating a resource location and adding a connector creates the zone automatically; they synchronise roughly every five minutes.
- A VDA **registers with a local connector** and **never** with a connector in another zone. If a connector fails, the VDA tries the other connectors in its own zone.
- Placing a **machine catalog** in a zone implies its VDAs are in that zone (so the catalog should be in the same zone as the host connection that provisions it). Gateway instances can also be associated with a zone and are then preferred for launches into it.
- **Zone preference** decides which zone serves a launch, in priority order **application home → user home → user location**, subject to load balancing within the preferred zone and to the "no failover" restrictions an administrator can set.
- **Local Host Cache (LHC)** lets a zone keep brokering from a local connector when the cloud is unreachable — provided a StoreFront exists in that zone. During such an outage only machines registered in that zone are available.

> [!warning] The connector is not optional and is not a general-purpose gateway
> Two frequent misreadings: (1) the connector is *the* path for brokering — VDAs do not normally talk to Citrix Cloud themselves for registration (Rendezvous V2 can bypass connectors for VDA communication on supported non-domain-joined/Entra-joined machines); (2) the connector is **usually not** the session path — direct, on-premises gateway, and working Rendezvous flows bypass it. **Citrix Gateway service non-Rendezvous deployments and Rendezvous fallback are exceptions: they can proxy HDX through the connector.**

## Relation to the machine catalogs they serve

- Connectors are installed **per resource location / per AD forest** — a catalog of domain-joined machines needs connectors in that domain so VDAs can register.
- Multiple domains/forests may need their own connector set (or Connector Appliances) if the trust is not a simple parent/child; Citrix's technical-details article gives the forest/trust scenarios.
- Because connectors resolve AD groups and VDA machine accounts, they are also what makes **group-based assignment** of catalogs and delivery groups work.

## Mental model

```text
outbound-only control path:   connector ──443 HTTPS──►  *.cloud.com     (no inbound needed)
in-location brokering path:   VDA ──registers──► local connector ──► broker
session path:                 user ──► Workspace/Gateway ──► VDA          (usually bypasses CCC)
Gateway-service exception:   Gateway service ──► Cloud Connector ──► VDA (non-Rendezvous / fallback)
```
