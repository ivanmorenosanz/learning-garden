---
tags: [citrix, ccc, cloud-connector, daas, learning, glossary]
created: 2026-10-27
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
---

# 07 — Glossary

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/06_Cheat_Sheet]] · Next: [[Citrix/CCC/08_Reference_And_Diagrams]]

## Cloud Connector and Citrix Cloud

| Term | Meaning |
|------|---------|
| **AD** | Active Directory. Identity, machine accounts, groups, and Kerberos. |
| **Broker** | The Citrix Cloud service that decides which machine serves a session and issues the ICA ticket. |
| **Catalog** | A collection of machines with the same provisioning method and configuration. |
| **CCC** | In this path: Citrix Cloud Connector. Also abbreviated **CC**. |
| **Citrix Cloud** | The Citrix-managed control plane: Workspace, Broker, Config, Monitor, Licensing, Studio. |
| **Cloud Connector** | The outbound-only Windows agent that connects Citrix Cloud to a resource location. |
| **CRL / OCSP** | Certificate revocation checking. The connector uses HTTP 80 to reach these endpoints. |
| **DaaS** | Citrix Desktop as a Service. Citrix's cloud-delivered app and desktop virtualization service. |
| **Delivery group** | The entitlement layer that maps users/groups to machines and published apps/desktops. |
| **DHCP** | Dynamic Host Configuration Protocol. Provides IP addresses and boot options. |
| **HDX** | Citrix's user-experience protocol family carried inside ICA. |
| **ICA** | The protocol that carries the session between the user and the VDA. |
| **Kerberos** | The authentication protocol used for VDA registration and AD access. Sensitive to time skew and SPNs. |
| **LHC** | Local Host Cache. A continuity feature that lets a resource location keep brokering during a cloud outage. |
| **ListOfDDCs** | The VDA registry/policy value that lists the Cloud Connector FQDNs to register with. |
| **MCS** | Machine Creation Services. Citrix's clone-based provisioning method. |
| **Resource location** | The network/security boundary that contains Cloud Connectors and the resources they manage. |
| **Rendezvous** | A Citrix Gateway service capability that establishes a direct path between client and VDA. |
| **SPN** | Service Principal Name. Kerberos uses it to identify the service (for example, the connector). |
| **STA** | Secure Ticketing Authority. Issues/validates the short-lived tickets used for ICA launches. |
| **StoreFront** | Citrix's on-premises access/store component; optional with Citrix Cloud. |
| **VDA** | Virtual Delivery Agent. The Citrix agent inside the machine that runs the session. |
| **WinHTTP** | The Windows HTTP stack used by the Cloud Connector for proxy and outbound connections. |
| **Zone** | A logical subdivision of a resource location, created when connectors are added; used for fault isolation. |

## PVS context (side note)

These terms appear only because PVS is a common workload in a Citrix resource location. They are not the focus of this path; see [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]].

| Term | Meaning |
|------|---------|
| **BDM** | Boot Device Manager. A small boot disk/ISO that contains the PVS bootstrap and server list, avoiding PXE. |
| **Farm** | The top-level PVS deployment object containing sites, servers, stores, and devices. |
| **PVS** | Citrix Provisioning. Streams a shared vDisk image to target devices. |
| **PXE** | Preboot Execution Environment. Network boot using DHCP, TFTP, and a boot server. |
| **Site (PVS)** | A logical grouping of PVS servers and target devices; must be registered for Studio PVS catalog creation. |
| **SOAP (PVS)** | The PVS management API, default TCP 54321/54322. |
| **Store (PVS)** | A logical name for the physical path that holds vDisks. |
| **Stream Service** | The PVS service that streams vDisk blocks to target devices over UDP. |
| **Target device** | A VM or physical machine that boots from a PVS vDisk. |
| **vDisk** | The shared virtual disk image that PVS streams. |
| **Write cache** | The per-device store (RAM or disk) that absorbs writes to a standard vDisk. |

---

**Next:** [[Citrix/CCC/08_Reference_And_Diagrams]]
