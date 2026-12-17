---
tags: [citrix, vdi, daas, pvs, ccc, fas, las, seamless, learning]
created: 2026-10-29
updated: 2026-12-17
source:
  - https://docs.citrix.com/en-us/citrix-gateway-service/citrix-gateway-service-for-storefront.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/rendezvous-protocol.html
---

# Citrix & VDI Architecture Hub

> Up: [[index|Learning Hub]]

This hub connects all six Citrix learning tracks in this folder into **one end-to-end mental model** — showing how image streaming (**PVS**), licensing (**LAS**), control-plane brokering (**Citrix Cloud & CCC**), federated single sign-on (**FAS**), and session launch (**Seamless / EDT**) work together when a user launches a virtual app or desktop.

---

## End-to-End Architecture: How Every Citrix Piece Fits Together

```mermaid
flowchart TB
    subgraph Cloud["1. Citrix Cloud Control Plane (Citrix-Managed)"]
        WS["Workspace / Web Studio / Monitor"]
        BRK["Cloud Broker & Site DB"]
        WS <--> BRK
    end

    subgraph RL["2. Customer Resource Location (Datacenter / VPC)"]
        CCC["Citrix Cloud Connector (CCC)<br/>Stateless Proxy · Outbound TCP 443"]
        SF["StoreFront / NetScaler Gateway<br/>(Optional On-Prem Access Tier)"]
        FAS["Federated Auth Service (FAS)<br/>Issues Virtual Smart-Card Certs via AD CS"]
        LAS["License Server (LAS)<br/>27000/TCP -> 7279/TCP Checkouts"]
        AD["Active Directory + DNS + GPO<br/>Kerberos · OUs · Loopback Policy"]

        subgraph Boot["3. Provisioning & Session Host Layer"]
            PVS["PVS Server<br/>Soap 54321/TCP · Stream 6910-6930/UDP"]
            VDA["Target VDA (Session Host)<br/>BDM Boot · RAM+Disk Write Cache<br/>BrokerAgent · wfshell/TWI Seamless Engine"]
        end
    end

    U["User Endpoint<br/>(Citrix Workspace App)"]

    %% Control & Registration
    CCC <-->|"Outbound HTTPS 443<br/>(WebSocket tunnel)"| BRK
    VDA <-->|"TCP 80 (WCF/Kerberos)<br/>Registration & Launch"| CCC

    %% Boot & Licensing
    VDA -->|"1. BDM Boot -> UDP 6910-6930<br/>Stream vDisk blocks"| PVS
    PVS -->|"PVS License Checkout"| LAS

    %% User Auth & Launch
    U -->|"2. SAML / OIDC Sign-In"| SF
    SF -->|"Request User Logon Cert"| FAS
    FAS <-->|"Mint Citrix_SmartcardLogon"| AD
    SF -->|"Broker Launch"| CCC
    VDA <-->|"3. Redeem Ticket & Smart-Card Logon<br/>+ GPO/RSOP Evaluation"| FAS & AD
    U <-->|"4. HDX / EDT Data Plane<br/>Direct / Rendezvous / Gateway<br/>(Gateway-service fallback can use CCC)"| VDA
```

---

## The Lifecycle of One Session (Chronological Order)

1. **Target Boot & Image Streaming ([[Citrix/PVS/PVS|PVS]] + [[Citrix/LAS|LAS]]):**
   - The diskless worker VM powers on from its **BDM partition**, gets an IP via DHCP, contacts the PVS login server on `UDP 6910`, and streams its assigned **Standard-mode vDisk** over `UDP 6910–6930` while writing session changes to its local **RAM-with-Disk-Overflow write cache**.
   - PVS checks out a PVS license from **[[Citrix/LAS|LAS]]** (`TCP 27000 → 7279`).
2. **VDA Registration with the Control Plane ([[Citrix/CCC/CCC|CCC]] + [[Citrix/CitrixCloud/CitrixCloud|Citrix Cloud]]):**
   - Once Windows boots, the VDA's `BrokerAgent` resolves the **Citrix Cloud Connector (`ListOfDDCs`)** via DNS, authenticates with Kerberos over **`TCP 80`**, and registers through the connector's outbound **`TCP 443`** WebSocket tunnel into **Citrix Cloud**.
3. **User Authentication & Federated Certificate Pre-Issuance ([[Citrix/FAS|FAS]]):**
   - The user signs in to Workspace or StoreFront/Gateway via **SAML / OIDC** (no Windows password exposed).
   - StoreFront/Workspace asks **[[Citrix/FAS|FAS]]** to request a short-lived `Citrix_SmartcardLogon` user certificate from the Microsoft Enterprise CA and holds the private key inside FAS.
4. **Brokering, Windows Logon, RSOP & Seamless Window Race ([[Citrix/Seamless/Seamless|Seamless]]):**
   - The broker selects a registered VDA and prepares the session via the **CCC**.
   - The VDA redeems the **FAS** ticket to complete a domain smart-card logon, evaluates **Group Policy / RSOP** ([[Microsoft/AD/05_Group_Policy|AD GPO]]), mounts the **[[Microsoft/FsLogix/FsLogix|FSLogix]]** profile container, and starts **`wfshell.exe` (the TWI seamless engine)**.
   - For a published app, the app (or App-V wrapper) must create a visible window before `ApplicationLaunchWaitTimeoutMS` and `ApplicationStartDelay` expire, or the session is torn down.
5. **HDX / EDT Session Data Plane ([[Citrix/CitrixCloud/03_Adaptive_Transport_EDT|Adaptive Transport EDT]]):**
   - The user's Citrix Workspace App connects directly, through an on-premises NetScaler/Gateway, or through Citrix Gateway service. Working Rendezvous normally bypasses the Cloud Connector for HDX traffic.
   - **Exception:** Citrix Gateway service in **non-Rendezvous mode** proxies HDX through Windows Cloud Connectors. Rendezvous can also fall back from EDT to TCP Rendezvous and then to proxying through Cloud Connectors. The connector-proxied path is TCP only.

> [!important] When ICA/HDX can traverse a Cloud Connector
> “HDX never uses the connector” is too broad. Direct LAN access, an on-premises gateway path, and a working Rendezvous path normally bypass it; **Citrix Gateway service non-Rendezvous deployments and Rendezvous fallback can proxy HDX through the Cloud Connector**. PVS vDisk streaming remains a separate local path and does not transit the connector.

> [!tip] Size the HDX proxy path
> If Citrix Gateway service proxies HDX, Citrix recommends **at least three Cloud Connectors** for high availability. This is separate from the baseline two-connector control-plane design. Size CPU, memory, network, and session throughput using the official [HDX proxy sizing guidance](https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html), then validate in your own environment.

---

## Learning Tracks in `Learning/Citrix/`

| Track | Scope | Notes |
|---|---|---|
| **[[Citrix/CitrixCloud/CitrixCloud\|1. Citrix Cloud (DaaS)]]** | Control plane vs. resource locations, catalogs, delivery groups, policies, and HDX Adaptive Transport (EDT) | `CitrixCloud.md` + Notes `01`–`03` |
| **[[Citrix/CCC/CCC\|2. Citrix Cloud Connector (CCC)]]** | Deep dive into connector architecture, registration/launch flows, firewall port matrix, troubleshooting, lab & cheat sheet | `CCC.md` + Notes `01`–`08` + `Side_Note_PVS_Context.md` |
| **[[Citrix/PVS/PVS\|3. Citrix Provisioning (PVS)]]** | Streaming architecture, vDisk modes, Write Cache types, versioning chains, PXE vs. BDM boot, Imaging Wizard capture, LTSR upgrades | `PVS.md` + Notes `01`–`05` |
| **[[Citrix/Seamless/Seamless\|4. Seamless Launch & RSOP Timeouts]]** | How `wfshell`/TWI timers work, why App-V helpers and slow DC/RSOP evaluation cause launch failures, and registry fixes | `Seamless.md` + Note `01` |
| **[[Citrix/FAS\|5. Federated Authentication Service (FAS)]]** | Smart-card certificate SSO for SAML/OIDC users, RA & user cert templates, rule ACLs, and security model | `FAS.md` |
| **[[Citrix/LAS\|6. Citrix License Server (LAS)]]** | FlexNet daemon ports (`27000`/`7279`/`8082`), `.lic` files, boot-time vs. session-time checkouts, heartbeats & grace | `LAS.md` |
