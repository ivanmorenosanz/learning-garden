---
tags: [citrix, citrix-cloud, daas, learning, vdi]
created: 2026-10-14
updated: 2026-12-17
source:
  - https://docs.citrix.com/en-us/citrix-daas/overview
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details
  - https://docs.citrix.com/en-us/citrix-daas/secure
  - https://docs.citrix.com/en-us/citrix-daas/manage-deployment/zones
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/rendezvous-protocol.html
---

# Citrix Cloud (Citrix DaaS)

> Up: [[Citrix/Citrix|Citrix & VDI Architecture Hub]]

**Citrix DaaS** — the product formerly sold as the *Citrix Virtual Apps and Desktops service* and still commonly called **Citrix Cloud** — is Citrix's cloud-hosted way to deliver virtual apps and desktops. The contrast with the classic on-premises product is best expressed as a **split of the control plane from the resource locations**:

- **Citrix runs the control plane** in its cloud: Delivery Controllers, the site database, licensing, Studio and Monitor. No SQL cluster, no controller VMs, no controller upgrades — you are always on the service's current version.
- **The customer runs resource locations**: the hypervisors, the VDAs, Active Directory, and (usually) the gateway and StoreFront/FAS. These stay where your data and users are.

The two halves are joined by a small agent the customer installs on domain-joined machines in each resource location: the **Citrix Cloud Connector**.

## On-premises vs DaaS — who runs what

| Component | On-premises Citrix Virtual Apps and Desktops | **Citrix DaaS (Citrix Cloud)** |
|---|---|---|
| Delivery Controllers | Customer | **Citrix** (cloud) |
| Site SQL database | Customer | **Citrix** (cloud) |
| Studio / Monitor / licensing | Customer (on-prem consoles + license server) | **Citrix** (web console + cloud licensing) |
| Hypervisors / hosts | Customer | Customer (in the resource location) |
| VDAs | Customer | Customer |
| Active Directory | Customer | Customer |
| Gateway (NetScaler, optional) | Customer | Customer **or** Citrix Gateway service |
| StoreFront (optional) | Customer | Customer **or** Citrix StoreFront Cloud |
| Cloud Connector | — | **Customer** (required) |

The "you only update Windows on the connectors" line is the whole pitch: Citrix keeps the brokering tier current for you.

## Why an organisation picks it

- **Less infrastructure to run.** Controllers, the SQL site DB, licensing and the management consoles move to Citrix. The customer's remaining footprint is VDAs, connectors and the hosting layer.
- **Hybrid and multi-cloud.** One control plane can deliver from on-premises hypervisors and from public clouds at once, which is what makes "keep the data centre for some workloads, burst to cloud for others" practical.
- **Currency.** Web Studio and the service are kept at the latest release, so the painful controller upgrade cycles of the on-premises product largely disappear.
- **Zones = resource locations.** Because each resource location is automatically a zone, keeping sessions close to users and data is a first-class part of the design (see [[01_Cloud_Architecture_and_Connector|note 01]]).

The trade-offs to name honestly: you depend on the Citrix service being reachable, some control-plane actions are Citrix-managed, and you still run the connectors, the hosting layer and everything inside the session yourself.

## Components at a glance

| Group | Components |
|---|---|
| **Citrix-managed (control plane)** | Delivery Controllers, site database, licensing, web **Studio**, **Monitor** |
| **Customer-managed (resource location)** | **Cloud Connector(s)**, VDAs, hypervisors/host connections, Active Directory, gateway (NetScaler or the Gateway service), StoreFront (or StoreFront Cloud), **FAS** for SAML/IdP SSO |
| **Objects you configure** | Host connection, machine catalog, delivery group, application group, policies, tags |

Naming note: "Citrix Cloud" is the *platform*; "Citrix DaaS" is the *service* running on it. In this folder they are used interchangeably, as Citrix's own docs do.

## Notes in this folder

- [[01_Cloud_Architecture_and_Connector|01 — Cloud architecture & connector]] — control plane vs resource location, Cloud Connectors and HA, traffic and firewall direction, StoreFront/Workspace, zones.
- [[02_Catalogs_Delivery_Groups_and_Policies|02 — Catalogs, delivery groups & policies]] — hosting connections, machine catalogs and provisioning methods, delivery/application groups, tags, assignments, and Citrix policy delivery.
- [[03_Adaptive_Transport_EDT|03 — Adaptive transport (EDT)]] — HDX adaptive transport, EDT over UDP, the Preferred/Diagnostic settings, fallback to TCP, and the gateway/DTLS and firewall consequences.

## Mental model

```text
        CITRIX CLOUD (control plane)                       RESOURCE LOCATION (yours)
  ┌──────────────────────────────────┐              ┌──────────────────────────────────┐
  │ Delivery Controllers · SQL ·     │   outbound   │  Cloud Connector(s)  ──►  VDAs    │
  │ Studio · Monitor · licensing     │ ◄──HTTPS──── │  AD · hypervisors · StoreFront   │
  └──────────────────────────────────┘    443       │  Gateway / FAS                    │
                                                     └──────────────────────────────────┘
   user ──► Workspace / StoreFront ──► broker picks a VDA ──►  session
```

The single sentence to remember: *Citrix brokers from the cloud, the session runs in your resource location, and the **Cloud Connector** is the normal control-plane link across the line; Citrix Gateway service non-Rendezvous/fallback and Rendezvous are session-path exceptions.*

## Related learning path

- [[Citrix/CCC/CCC|CCC — architecture, communication flows, and PVS context]]
