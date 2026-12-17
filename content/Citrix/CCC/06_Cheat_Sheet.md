---
tags: [citrix, ccc, cloud-connector, daas, learning, cheat-sheet]
created: 2026-10-27
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
---

# 06 — Cheat sheet

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/05_Lab_And_Self_Test]] · Next: [[Citrix/CCC/07_Glossary]]

## The model

```text
Citrix Cloud (control plane)
   Workspace · Broker · Config · Monitor · Licensing
        ▲
        │ outbound TCP 443 (persistent WebSocket)
        │
Cloud Connector (resource location, stateless)
        │
        ├── TCP 80 ── VDA registration + broker commands
        ├── LDAP/Kerberos/DNS ── AD
        ├── HTTPS ── hypervisor API
        └── TCP 54321/54322 ── optional PVS catalog operations

Data plane (never through Citrix Cloud):
   User ◄── ICA/HDX (443 / 1494 / 2598) ──► VDA
   PVS ◄── UDP 6910–6930 ──► target device (optional)
```

## Ports that matter

| Flow | Port | Direction |
|------|------|-----------|
| Connector → Citrix Cloud | **TCP 443** | Outbound only |
| Connector → CRL/OCSP | **TCP 80** | Outbound |
| VDA ↔ Connector | **TCP 80** | Both directions |
| VDA ↔ Connector (WebSocket option) | TCP 443 | Both directions |
| StoreFront → Connector | TCP 443 (or 80) | Inbound LAN |
| NetScaler STA → Connector | TCP 443 (or 80) | Inbound LAN |
| User/Gateway → VDA | TCP/UDP **443, 1494, 2598** | Data plane |
| Cloud Connector → PVS SOAP (optional) | TCP 54321/54322 | Management |

## Flows in one line each

- **Connector bootstrap:** install → sign in → service key → outbound 443 → WebSocket → health → connected.
- **VDA registration:** VDA → DNS → connector TCP 80 → Kerberos → proxy over 443 → Registered.
- **User launch:** Workspace → Broker → connector → VDA (80) → ICA ticket → user ↔ VDA.
- **Admin action:** Studio → Citrix Cloud → connector → AD/hypervisor → result.
- **StoreFront:** user → StoreFront → connector (80/443) → Citrix Cloud.
- **Gateway STA:** NetScaler → connector (80/443) → ticket validated → ICA to VDA.
- **PVS (context):** target boots from vDisk, VDA registers through the connector; streaming never transits it.

## PVS context in four bullets

- PVS is an **optional image-delivery system** inside the resource location.
- PVS **streams** a vDisk to target devices over UDP 6910–6930.
- The VDA inside the target registers through the **CCC on TCP 80**.
- The connector touches PVS only for **registration, AD, hypervisor power, and catalog operations**.

Full detail: [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

## Triage map

| Symptom | First check |
|---------|-------------|
| Connector "not in contact" | 443 egress, proxy, DNS, clock, TLS inspection |
| VDA unregistered | TCP 80 both ways, DNS, time, SPN, connector health |
| Enumerate works, launch hangs | Connector → VDA 80, then ICA 1494/2598/443 |
| StoreFront 503 | StoreFront → connector 80/443, STA |
| Gateway "cannot complete request" | NetScaler → connector 80/443, time |
| PVS machine never boots (context) | DHCP 66/67, BDM, UDP 6910–6930, 6969 |
| PVS boots but never registers (context) | VDA in image, ListOfDDCs, TCP 80, AD/time |

## Numbers to remember

| Number | Meaning |
|--------|---------|
| **443** | Connector → Citrix Cloud |
| **80** | VDA ↔ connector registration/brokering |
| **1494 / 2598 / 443** | ICA/HDX |
| **2** | Minimum connectors per resource location |
| **3** | Connectors above 5,000 VDAs |
| **4 vCPU / 6 GB** | LHC recommendation |
| **90 min** | Controller/connector list refresh |
| **4 hours** | Restart coordination window |
| **54321/54322** | Optional PVS SOAP |
| **6910–6930 UDP** | Optional PVS streaming |

## Five rules

1. **Outbound 443 only** — no inbound internet.
2. **Port 80 is control, not pixels.**
3. **Two connectors minimum, N+1.**
4. **The connector is disposable; rebuild, don't pet it.**
5. **Time and DNS break more deployments than firewalls.**

## If you remember nothing else

> **Citrix Cloud brokers; the Cloud Connector connects; the VDA runs; ICA does not transit the cloud. PVS is context, not the connector's job.**

---

**Next:** [[Citrix/CCC/07_Glossary]]
