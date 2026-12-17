---
tags: [citrix, ccc, cloud-connector, daas, learning, diagrams, mermaid]
created: 2026-10-27
updated: 2026-11-24
source:
  - Local Mermaid sources bundled with this path
---

# 08 — Reference and diagrams

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/07_Glossary]]

Obsidian renders Mermaid directly. These are the editable sources for the attached JPGs.

The first diagrams are **CCC-focused**. The last two are **PVS context** — they explain where PVS touches the connector, but PVS itself is a separate learning path.

If a diagram looks different after an Obsidian upgrade, check the syntax against the Mermaid version bundled with Obsidian.

## Full architecture

```mermaid
flowchart LR
  subgraph USERS["USER SIDE"]
    U["User device<br/>Workspace app / browser"]
    SF["StoreFront<br/>optional, on-prem"]
    NS["NetScaler / Gateway<br/>optional, on-prem or cloud"]
  end

  subgraph CLOUD["CITRIX CLOUD - control plane"]
    WS["Workspace<br/>auth + enumeration"]
    BR["Broker + Config<br/>+ Monitor + Licensing"]
  end

  subgraph RL["RESOURCE LOCATION"]
    CC1["Cloud Connector 01"]
    CC2["Cloud Connector 02"]
    AD["AD / DNS / DHCP"]
    HV["Hypervisor / cloud API"]
    TD["VDA / target device<br/>PVS optional"]
  end

  subgraph FARM["PVS FARM - optional context"]
    PVS1["PVS Server 01<br/>SOAP + Stream"]
    PVS2["PVS Server 02<br/>SOAP + Stream"]
    SQL[("SQL DB")]
    STORE[("vDisk store")]
  end

  U -->|"HTTPS 443"| WS
  U -->|"ICA / HDX"| NS
  SF -->|"80 / 443 XML + STA"| CC1
  NS -->|"80 / 443 STA"| CC1
  NS -->|"ICA / HDX"| TD
  WS --> BR
  BR <-->|"outbound 443"| CC1
  BR <-->|"outbound 443"| CC2
  CC1 <-->|"TCP 80"| TD
  CC2 <-->|"TCP 80"| TD
  CC1 -->|"LDAP / Kerberos / DNS"| AD
  CC1 -->|"VM actions"| HV
  TD -->|"UDP 6910-6930"| PVS1
  PVS1 --> STORE
  PVS2 --> STORE
  SQL --> PVS1
  SQL --> PVS2
```

## Three planes

```mermaid
flowchart TB
  subgraph P1["1. CONTROL PLANE - Citrix Cloud"]
    A1["Studio / Web Studio<br/>admin experience"]
    A2["Broker<br/>decides where sessions run"]
    A3["Config / Monitor / Licensing"]
  end

  subgraph P2["2. MANAGEMENT AND REGISTRATION PLANE - resource location"]
    B1["Cloud Connector<br/>outbound-only agent"]
    B2["AD / DNS / DHCP"]
    B3["Hypervisor API"]
    B4["PVS SOAP and management"]
  end

  subgraph P3["3. DATA PLANE - never through Citrix Cloud"]
    C1["ICA / HDX session<br/>user to VDA"]
    C2["PVS vDisk streaming<br/>PVS server to target device"]
  end

  A1 --> A2
  A2 -->|"outbound 443<br/>to Cloud Connector"| B1
  B1 -->|"AD lookups, VM actions,<br/>VDA registration"| B2
  B1 --> B3
  B1 --> B4
  B1 -->|"sets up and manages"| C1
  B4 -->|"boots and streams"| C2
  A2 -.->|"no session or vDisk data"| C1
```

## Connector bootstrap and VDA registration

```mermaid
sequenceDiagram
  autonumber
  participant Admin
  participant CC as Cloud Connector
  participant DC as Domain Controller / DNS
  participant Cloud as Citrix Cloud
  participant VDA

  Admin->>CC: Install cwcconnector.exe on a domain-joined server
  CC->>DC: DNS, Kerberos and LDAP lookups
  CC->>Cloud: Outbound TCP 443 + service key
  Cloud-->>CC: Long-lived WebSocket established
  Note over CC,Cloud: Event 10000 - ConnectedToMessagingService
  Cloud->>CC: Push configuration and policy changes
  CC->>Cloud: Hourly health check and telemetry

  VDA->>DC: Resolve ListOfDDCs (connector FQDN)
  VDA->>CC: TCP 80, Kerberos-authenticated registration
  CC->>Cloud: Proxy registration over existing 443 channel
  Cloud-->>CC: Accept and return configuration
  CC-->>VDA: Registration accepted
  loop Every 90 minutes or on change
    VDA->>CC: Re-register and heartbeat
    CC->>Cloud: Sync state
  end
```

## User launch

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant WA as Workspace app
  participant WS as Workspace / IdP
  participant BR as Broker (cloud)
  participant CC as Cloud Connector
  participant VDA as PVS target VDA

  U->>WA: Open an app or desktop
  WA->>WS: Authenticate with SAML or AD
  WS->>BR: Enumerate authorized resources
  BR->>CC: Find a registered VDA and reserve a session
  CC->>VDA: Broker command over TCP 80
  VDA-->>CC: Ready and session state
  BR-->>WA: ICA file plus single-use ticket
  WA->>VDA: ICA / HDX over 443, 1494 or 2598
  Note over WA,VDA: Session pixels and input flow user to VDA.<br/>They do not pass through Citrix Cloud or the connector.
```

## PVS architecture (context)

```mermaid
flowchart TB
  subgraph CLOUD["Citrix Cloud"]
    STUDIO["Studio / Web Studio"]
    BR["Broker"]
  end

  subgraph RL["Resource location"]
    CC["Cloud Connector"]
    HV["Hypervisor"]
    TD["Target device VM<br/>empty local disk"]
    VDA["VDA"]

    subgraph FARM["PVS farm"]
      CON["PVS Console"]
      SOAP["PVS Server<br/>SOAP 54321 / 54322"]
      STREAM["Stream Service<br/>UDP 6910-6930"]
      DB[("SQL database")]
      STORE[("vDisk store")]
    end
  end

  STUDIO -->|"HTTPS 443"| BR
  BR <-->|"outbound 443"| CC
  CON -->|"HTTPS 443 SDK traffic"| BR
  CC -->|"PVS site and catalog operations"| SOAP
  CC -->|"proxy VM actions"| HV
  HV -->|"creates VM"| TD
  CON -->|"TCP 54321"| SOAP
  SOAP --> DB
  STREAM --> STORE
  STREAM --> DB
  TD -->|"boot: BDM or PXE"| STREAM
  STREAM -->|"vDisk blocks"| TD
  TD --> VDA
  VDA -->|"register: TCP 80"| CC
```

## PVS boot to registration (context)

```mermaid
sequenceDiagram
  autonumber
  participant HV as Hypervisor
  participant TD as Target device
  participant DHCP as DHCP / DNS
  participant PVS as PVS Server
  participant AD as Active Directory
  participant CC as Cloud Connector
  participant Cloud as Citrix Cloud

  HV->>TD: Power on empty VM, NIC first in boot order
  TD->>DHCP: DHCP request
  DHCP-->>TD: IP address plus boot options
  alt BDM boot
    TD->>PVS: Read BDM disk, contact Stream Service
  else PXE boot
    TD->>PVS: PXE and TFTP boot (67 / 68 / 69 / 4011)
  end
  PVS-->>TD: Bootstrap image
  TD->>PVS: Stream vDisk over UDP 6910-6930
  TD->>TD: Windows starts from the shared vDisk
  TD->>AD: Machine account and domain join
  TD->>CC: VDA registration over TCP 80
  CC->>Cloud: Proxy registration over 443
  Cloud-->>CC: Registration accepted
  CC-->>TD: Registered and ready
  Note over TD,Cloud: The machine now appears as available in the machine catalog.
```

## Failure domains

```mermaid
flowchart TB
  subgraph CLOUD["Citrix Cloud"]
    BR["Broker"]
  end

  subgraph RLA["Resource location A - primary"]
    A1["Cloud Connector A1"]
    A2["Cloud Connector A2"]
    VA["VDA pool A"]
    PA1["PVS Server A1"]
    PA2["PVS Server A2"]
  end

  subgraph RLB["Resource location B - secondary"]
    B1["Cloud Connector B1"]
    B2["Cloud Connector B2"]
    VB["VDA pool B"]
  end

  BR --- A1
  BR --- A2
  BR --- B1
  BR --- B2
  A1 --- VA
  A2 --- VA
  B1 --- VB
  B2 --- VB
  VA --> PA1
  VA --> PA2
```



## Related notes

- [[Citrix/CCC/CCC|CCC learning path]]
- [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]]
- [[Citrix/CitrixCloud/CitrixCloud|Citrix Cloud (DaaS)]]
- [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]]
- [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos|AD replication, sites, FSMO, Kerberos]]
