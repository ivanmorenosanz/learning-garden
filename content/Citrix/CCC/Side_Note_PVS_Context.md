---
tags: [citrix, ccc, pvs, context, daas, learning]
created: 2026-10-27
source:
  - https://docs.citrix.com/en-us/provisioning/current-release/configure/cloud-connector.html
  - https://docs.citrix.com/en-us/provisioning/current-release/configure/citrix-provisioning-catalog-in-studio.html
  - https://docs.citrix.com/en-us/provisioning/current-release/system-requirements.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
---

# Side note — PVS context

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Related: [[Citrix/CCC/03_Ports_And_Firewall|03 — Ports and firewall]] · [[Citrix/CCC/04_Operations_And_Troubleshooting|04 — Operations]] · [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]]

> [!info] PVS is not part of the Cloud Connector
> This note exists only to explain the points where **PVS touches the Cloud Connector**. It is not a PVS tutorial. For the full PVS product — vDisk modes, write cache, boot design, imaging, upgrades — use the dedicated [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]] path.

---

## What PVS is, in six bullets

- **PVS** = Citrix Provisioning. It delivers a Windows image by **streaming a shared vDisk** to target devices.
- A **vDisk** is the golden image; many machines can read it at once.
- A **target device** is the VM or physical machine that boots from the vDisk.
- **Standard Image** = shared, read-only base + per-device **write cache**.
- **Private Image** = one device, writes persist to the vDisk.
- PVS streaming uses **UDP 6910–6930** between the PVS server and the target device.

That is enough PVS to understand the connector boundary.

---

## Where the Cloud Connector fits

| Task                              | CCC involved? | Why                                              |
| --------------------------------- | ------------- | ------------------------------------------------ |
| Stream vDisk blocks               | **No**        | PVS server ↔ target device, local UDP data plane |
| Boot via PXE/BDM                  | **No**        | Target device ↔ DHCP/PVS                         |
| VDA registration                  | **Yes**       | VDA → connector, TCP 80 with Kerberos            |
| Broker launch command             | **Yes**       | Connector → VDA, TCP 80                          |
| Create AD machine accounts        | **Yes**       | Connector → AD                                   |
| Power on/off target VMs           | **Yes**       | Connector → hypervisor API                       |
| Create a PVS catalog in Studio    | **Yes**       | Connector → PVS SOAP/hypervisor operations       |
| Join the PVS farm to Citrix Cloud | **No**        | PVS console → Citrix Cloud, HTTPS 443            |
| Store the vDisk or SQL database   | **No**        | PVS infrastructure                               |
| Carry ICA/HDX                     | **No**        | User ↔ VDA                                       |

The short version:

> **The connector registers the PVS VDA and helps create the catalog. It never carries the vDisk stream or the ICA session.**

---

## The only ports that touch CCC

| Flow | Port | Why it matters to CCC |
|------|------|-----------------------|
| VDA (inside PVS target) → Cloud Connector | **TCP 80** | Registration and broker commands |
| Cloud Connector → PVS SOAP | **TCP 54321/54322** | PVS site/catalog operations when Citrix Cloud manages the farm |
| PVS Console → Citrix Cloud | **TCP 443** | Console sign-in and SDK traffic (not through CCC) |
| PVS server ↔ target device | **UDP 6910–6930** | vDisk streaming — data plane, not CCC |

Everything else in the PVS port matrix — PXE/TFTP, BDM two-stage boot, server-to-server, SQL, store access — belongs to PVS, not to the connector.

---

## The registration path is the same as any VDA

1. The target device boots from its vDisk and Windows starts.
2. The VDA service starts and reads **`ListOfDDCs`**.
3. It resolves the Cloud Connector FQDN and connects on **TCP 80**.
4. Kerberos authenticates both sides.
5. The connector proxies registration to Citrix Cloud over its existing **443** channel.
6. The machine appears as **Registered** and can be brokered.

If those steps work, the connector side is healthy. If the machine never appears, check the VDA, `ListOfDDCs`, port 80, DNS, time, and the machine account before blaming PVS.

---

## Two catalog-creation paths

| Path                              | What happens                                                                                           | When to use it                                |
| --------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| **PVS Console wizard**            | PVS console signs in to Citrix Cloud, creates devices/collection, then creates the catalog             | Existing PVS farm; PVS team owns provisioning |
| **Studio/Web Studio PVS catalog** | Studio creates a catalog with `ProvisioningSchemeType = PVS`; requires a registered PVS site and vDisk | Unified MCS/PVS management; **BDM only**      |

Both paths need:

- A Cloud Connector in the resource location.
- The PVS site registered with Citrix Cloud.
- Network access from the management path to the PVS SOAP endpoint.
- A PVS Enterprise or Platinum license for the cloud integration.

The farm-to-cloud association is **permanent**; plan the tenant before joining.

---

## What breaks at the boundary

| Symptom | Likely cause | Where to look |
|---------|--------------|---------------|
| Machine boots from PVS but never registers | VDA missing, `ListOfDDCs` wrong, TCP 80 blocked, time/DNS | CCC + VDA |
| Studio PVS catalog creation fails | Site not registered, BDM not used, unsupported hypervisor | CCC + PVS |
| PVS console cannot sign in to Citrix Cloud | Proxy/TLS inspection, 443 blocked | PVS console / network |
| Farm join cannot be undone | By design | Plan before joining |
| Streaming is slow or boot hangs | UDP 6910–6930, store IOPS, packet loss, write cache | PVS, not CCC |

---

## What is purely PVS (not this path)

Do not use the connector docs to troubleshoot these:

- vDisk creation, maintenance versions, promotion.
- Write cache sizing and destination.
- PXE vs BDM design, DHCP options, TFTP.
- PVS server-to-server replication and SQL HA.
- Streaming performance, store IOPS, packet loss.
- Target device collections and vDisk assignment.

Use [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]] for those.

---

## PVS diagrams (context)

### Architecture

![[Citrix/CCC/diagrams/05-pvs-architecture.jpg]]

*The connector is in the management/registration path; streaming is between PVS and the target device.*

### Boot to registration

![[Citrix/CCC/diagrams/06-pvs-boot.jpg]]

*The VDA registers through the connector after Windows starts from the streamed vDisk.*

---

## Check yourself

1. Does PVS vDisk streaming pass through the Cloud Connector?
2. Which CCC port is used for PVS catalog/site operations, and when is it needed?
3. Where does the VDA in a PVS target device register?
4. What are two things that are purely PVS and should not be troubleshooted as CCC issues?

<details>
<summary>Answers</summary>

1. No. Streaming is a local UDP data path between PVS and the target device.
2. TCP 54321/54322; only when Citrix Cloud must perform PVS site/catalog operations.
3. With the Cloud Connector, over TCP 80, using `ListOfDDCs`.
4. Any two: vDisk versions, write cache, PXE/BDM boot, streaming performance, SQL/store HA.

</details>

---

**Related:** [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]] · [[Citrix/CCC/03_Ports_And_Firewall|03 — Ports and firewall]] · [[Citrix/CCC/CCC|CCC learning path]]
