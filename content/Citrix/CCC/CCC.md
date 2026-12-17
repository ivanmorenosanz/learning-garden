---
tags: [citrix, ccc, cloud-connector, daas, learning]
aliases: [CCC, Citrix Cloud Connector]
created: 2026-10-27
updated: 2026-11-24
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/citrix-gateway-service-for-storefront.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
---

# Citrix Cloud Connector (CCC)

> Up: [[Citrix/Citrix|Citrix & VDI Architecture Hub]]

**A visual learning path for the connector: architecture, communication, ports, operations, and troubleshooting.**

> [!info] Scope
> **CCC = Citrix Cloud Connector** (the Windows Server agent, `cwcconnector.exe`). You will also see it abbreviated **CC**.
>
> This path is **CCC-first**. PVS appears only as a **side note** where it touches the connector, so you keep the full Citrix context without turning this into a PVS course.

> [!tip] Prerequisites
> - [[Citrix/CitrixCloud/CitrixCloud|Citrix Cloud (DaaS)]] — control plane, resource locations, connector basics.
> - [[Microsoft/AD/AD|Active Directory]] — Kerberos, DNS, machine accounts.
> - Optional context: [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]].

## The 60-second model

Citrix Cloud is the **control tower**; your datacenter is the **airport**.

- **Citrix Cloud** decides who gets which app or desktop.
- The **Cloud Connector** is the private radio link: it dials **out** on TCP 443 and never accepts inbound internet connections.
- **VDAs** register with the connector on TCP 80 and receive broker commands there.
- **ICA/HDX usually bypasses the connector:** direct access, an on-premises gateway, and working Rendezvous take a separate session path. **Citrix Gateway service non-Rendezvous mode and Rendezvous fallback can proxy HDX through the connector.**
- **PVS is optional context**: it streams a vDisk locally and its VDA uses the same connector registration path.

> **Citrix Cloud brokers; the Cloud Connector connects; the VDA runs; the HDX path depends on the access design.**

> [!important] Connector count depends on the role
> Use at least **two connectors** for the baseline control-plane design. If Citrix Gateway service proxies HDX — non-Rendezvous or Rendezvous fallback — Citrix recommends **at least three Cloud Connectors** for high availability, plus workload-based CPU, memory, and network sizing. See the official [HDX proxy sizing guidance](https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html).

## Learning path

| # | Note | Time | You will be able to… |
|---|------|------|----------------------|
| 1 | [[Citrix/CCC/01_What_Is_The_Cloud_Connector\|01 — What is the Cloud Connector?]] | 20 min | Explain what CCC is, where it sits, and what it does not carry |
| 2 | [[Citrix/CCC/02_Communication_And_Registration\|02 — Communication and registration]] | 30 min | Trace connector bootstrap, VDA registration, launch, admin, StoreFront/STA |
| 3 | [[Citrix/CCC/03_Ports_And_Firewall\|03 — Ports and firewall]] | 20 min | Build a correct connector firewall matrix |
| 4 | [[Citrix/CCC/04_Operations_And_Troubleshooting\|04 — Operations and troubleshooting]] | 25 min | Install, size, monitor, upgrade, and diagnose a connector |
| 5 | [[Citrix/CCC/05_Lab_And_Self_Test\|05 — Lab and self-test]] | 45 min | Build a connector lab and prove the flows |
| 6 | [[Citrix/CCC/06_Cheat_Sheet\|06 — Cheat sheet]] | 5 min | Review the numbers before a change window |
| 7 | [[Citrix/CCC/07_Glossary\|07 — Glossary]] | 5 min | Decode the acronyms |
| 8 | [[Citrix/CCC/08_Reference_And_Diagrams\|08 — Reference and diagrams]] | — | Edit the Mermaid diagrams |

**Side note:** [[Citrix/CCC/Side_Note_PVS_Context|PVS context]] — only the points where PVS touches the connector.

```mermaid
flowchart LR
  A["01 What is CCC"] --> B["02 Communication"]
  B --> C["03 Ports"]
  C --> D["04 Operations"]
  D --> E["05 Lab"]
  E --> F["06 Cheat sheet"]
  F --> G["07 Glossary"]
  G --> H["08 Reference"]
```

## Diagram gallery

### Full architecture

![[Citrix/CCC/diagrams/01-big-picture.jpg]]

*Control plane, resource location, optional PVS farm, and the data paths. Most HDX paths bypass the connector; Gateway service proxy/fallback paths can use it.*

### The three planes

![[Citrix/CCC/diagrams/02-planes.jpg]]

*Control plane vs management/registration plane vs data plane.*

### VDA registration

![[Citrix/CCC/diagrams/03-registration.jpg]]

*Connector bootstrap and VDA registration.*

### User launch

![[Citrix/CCC/diagrams/04-launch.jpg]]

*From icon click to ICA ticket; the session usually bypasses the connector, except Gateway service non-Rendezvous or Rendezvous fallback.*

### Failure domains

![[Citrix/CCC/diagrams/07-failure-domains.jpg]]

*What survives when a connector, PVS server, or region fails.*

PVS architecture and boot diagrams live in the side note: [[Citrix/CCC/Side_Note_PVS_Context|PVS context]].

## The five rules

1. **Outbound only.** The connector initiates TCP 443 to Citrix Cloud. Do not publish it to the internet.
2. **Port 80 is control, not pixels.** VDA registration and brokering use TCP 80 with Kerberos. ICA/HDX uses 1494/2598/443 on the actual session path; a Gateway service proxy path can include the connector.
3. **The connector is stateless.** Two or more per resource location for baseline HA; **at least three when it proxies HDX**. Rebuild, don't repair.
4. **The connector is not a proxy for everything.** PVS streaming and PVS SQL stay local. ICA/HDX is proxied only for supported Citrix Gateway service non-Rendezvous or fallback paths.
5. **Time and DNS break more deployments than firewalls.** Kerberos, certificates, and health checks depend on them.

## Progress checklist

- [ ] 01 — Explain CCC's role and what it does not carry
- [ ] 02 — Trace registration and launch on a whiteboard
- [ ] 03 — Build the connector firewall matrix
- [ ] 04 — Install and size the baseline two connectors, or at least three for HDX proxy
- [ ] 05 — Build the lab and run the failure tests
- [ ] 06 — Review the cheat sheet before a change window
- [ ] 07 — Decode every acronym
- [ ] 08 — Edit and re-render a Mermaid diagram
- [ ] Side note — Explain where PVS touches CCC and where it does not

## Related notes

- [[Citrix/CitrixCloud/CitrixCloud|Citrix Cloud (DaaS)]]
- [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]] — optional context
- [[Microsoft/AD/AD|Active Directory]]
- [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos|AD replication, sites, FSMO, Kerberos]]

## Sources

- [Citrix Cloud Connector](https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html)
- [Cloud Connector technical details](https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html)
- [Cloud Connector system requirements](https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/system-requirements.html)
- [Secure deployment guide](https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html)
- [Citrix DaaS technical security overview](https://docs.citrix.com/en-us/citrix-daas/secure.html)
- [VDA registration](https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html)
