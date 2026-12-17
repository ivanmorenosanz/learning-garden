---
tags: [citrix, ccc, cloud-connector, daas, learning]
created: 2026-10-27
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
---

# 05 — Lab and self-test

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/04_Operations_And_Troubleshooting]] · Next: [[Citrix/CCC/06_Cheat_Sheet]]

> **Goal:** Turn the CCC diagrams into muscle memory. Build a small connector-based resource location, break it deliberately, and prove you can explain what happens. PVS is an optional extension, not a requirement.

---

## 5.1 Lab design

### Core lab — CCC only

```text
[Internet]
    |
[Citrix Cloud]
    |
    |  outbound TCP 443
    |
[Cloud Connector 01] --- [Cloud Connector 02]
    |                          |
    +-----------+--------------+
                |
        [AD / DNS / DHCP]
                |
        [Hypervisor]
           |         |
      [VDA 01]   [VDA 02]
```

You can build the VDAs with **MCS** or manually. The point is to have machines that register through the connectors and can be launched.

### Optional PVS extension

If you want the full Citrix picture, add one PVS server and one target device **after** the core lab works:

```text
[PVS server] --- [vDisk store]
      |
[PVS target device] --- registers through [Cloud Connector]
```

PVS is optional because the connector behaviour you are testing — registration, brokering, ports, HA — is independent of how the VDA image was delivered. See [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

### Component list

| Component | Core? | Spec | Notes |
|-----------|-------|------|-------|
| Citrix DaaS trial | Yes | 1 tenant | Sign up at citrix.cloud.com |
| Cloud Connector | Yes | 2 × Windows Server 2022, 2 vCPU / 4 GB, 40 GB | Domain-joined, dedicated |
| Domain controller | Yes | 1 × Windows Server 2022 | AD DS, DNS, DHCP (lab only) |
| Hypervisor | Yes | XenServer/Hyper-V/VMware | Nested virtualization may be needed |
| VDA | Yes | 1–2 VMs | MCS or manual install |
| StoreFront | Optional | 1 × Windows Server | Only for the on-prem access path |
| NetScaler | Optional | 1 × NetScaler VPX | Only for the STA/Gateway path |
| PVS server | Optional | 1 × Windows Server 2022, 4 vCPU / 8 GB | SQL Express for lab |
| PVS target device | Optional | 1 × 2 vCPU / 4 GB, empty disk | BDM or PXE |

> **PVS licensing note:** joining a PVS farm to Citrix Cloud requires a PVS **Enterprise or Platinum** license. That is one reason to keep PVS out of the core lab.

### Network plan (example)

| Subnet | Purpose | Contains |
|--------|---------|----------|
| 10.10.10.0/24 | Management | DC, Cloud Connectors |
| 10.10.20.0/24 | VDI | VDAs (and optional PVS target) |
| 10.10.30.0/24 | Access (optional) | StoreFront, NetScaler |
| 10.10.40.0/24 | PVS (optional) | PVS server, store |

---

## 5.2 Build steps

### Phase 1 — Foundation

1. **Deploy the domain controller** with DNS and DHCP.
2. **Create OUs and accounts**:
   - OU for Citrix servers.
   - OU for VDI machines.
   - Hypervisor service account (lab only).
3. **Set NTP/time** on all servers.
4. **Create the hypervisor** and a management network.

### Phase 2 — Cloud Connectors

5. **Deploy two Windows Server VMs**, domain-join them, install .NET prerequisites.
6. **Download `cwcconnector.exe`** from Citrix Cloud → Resource Locations.
7. **Install on both**, sign in, verify health.
8. **Confirm the resource location and zone** appear in Citrix Cloud.
9. **Test outbound 443** and event 10000 on both.

### Phase 3 — Hosting connection and VDA

10. **Create a hosting connection** in Studio to your hypervisor.
11. **Create a network mapping** for the VDI subnet.
12. **Verify** Studio can inventory the hypervisor.
13. **Create a machine catalog** (MCS or manual) and a delivery group.
14. **Install/verify the VDA** and confirm it registers.

### Phase 4 — Publish and launch

15. **Publish a desktop or app** to a test user.
16. **Launch from Workspace** and confirm the session works.
17. **Record** which connector the VDA registered with.

### Phase 5 — Optional PVS extension

18. **Install SQL Express and the PVS server role.**
19. **Configure the farm, site, and store.**
20. **Join the farm to Citrix Cloud** from the PVS console.
21. **Create a vDisk and one target device** (BDM is simplest).
22. **Boot the target** and confirm the VDA registers through the connector.
23. **Stop here** if you only need CCC practice; the PVS details are in [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]].

### Phase 6 — Prove it

24. Run the validation tests below.
25. Capture screenshots, logs, and packet captures.
26. Write a one-page runbook for each failure.

---

## 5.3 Validation tests

### Core CCC tests

#### Test 1 — Stop one connector

- Power off CC-02.
- Wait for health to update.
- Launch a new session.
- **Expected:** launch succeeds through CC-01; Resource Locations shows CC-02 not in contact.
- **Observe:** how long until the console reflects it; any VDA re-registration events.

#### Test 2 — Block outbound 443

- Add a firewall rule blocking CC-01 → 443.
- **Expected:** CC-01 disconnects; CC-02 continues.
- **Observe:** event 10002, health status, user impact.
- **Restore** and confirm reconnection.

#### Test 3 — Block TCP 80 between VDA and connector

- Block TCP 80 from the VDA subnet to the connector.
- Restart the Citrix Desktop Service on one VDA.
- **Expected:** the VDA becomes unregistered; launches fail.
- **Observe:** VDA event 1002, connector logs, registration state.
- **Restore** and confirm re-registration.

#### Test 4 — Time skew

- Set a VDA clock 10 minutes ahead.
- Restart the Citrix Desktop Service.
- **Expected:** registration fails or behaves erratically.
- **Lesson:** Kerberos is unforgiving about time.

#### Test 5 — Connector list refresh

- Add a third connector (or remove one) from `ListOfDDCs`.
- Restart the Citrix Desktop Service on one VDA.
- **Observe:** how quickly the VDA learns the new list; compare with the 90-minute refresh.

#### Test 6 — StoreFront/STA (optional)

- Configure StoreFront to use the connectors.
- Configure NetScaler STA to the connectors.
- Launch through StoreFront/Gateway.
- **Observe:** XML and STA traffic on 80/443; ICA on 1494/2598.

### Optional PVS tests

These test the PVS boundary, not the connector itself. Skip them if you are not building the PVS extension.

- Stop the PVS Stream Service and reboot a target; observe the boot failure.
- Power off the PVS console; confirm existing sessions and streaming continue.
- Block UDP 6910–6930; observe a hung or failed boot.

Details: [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

---

## 5.4 Quiz

### Architecture

**1.** What does CCC stand for in this path, and what is its primary job?

**2.** Which side initiates the Cloud Connector's connection to Citrix Cloud?

**3.** Why does the Cloud Connector not need inbound internet ports?

**4.** Name the three planes and give one example of traffic in each.

**5.** What is the difference between a resource location and a zone?

**6.** Why is the Cloud Connector described as stateless?

### Communication

**7.** Which port does classic VDA registration use, and what protocol provides authentication?

**8.** Why can't `ListOfDDCs` use a load-balanced IP?

**9.** What are the two directions of the VDA ↔ connector channel?

**10.** Does ICA traffic pass through the Cloud Connector? Explain.

**11.** How does an on-premises StoreFront get enumeration data from Citrix Cloud?

**12.** What does NetScaler/Gateway use the Cloud Connector for?

**13.** What is the connector's outbound WebSocket used for?

**14.** What does Event ID 10000 mean?

### Operations

**15.** How many connectors should you deploy for 6,000 VDAs?

**16.** What happens to existing sessions if all connectors in a resource location fail?

**17.** Why is restoring an old connector snapshot a bad idea?

**18.** What should you check first when a VDA is unregistered?

**19.** Why does SSL inspection break the connector?

**20.** What is the recommended minimum connector size for LHC?

### PVS context — three questions

**21.** Does PVS vDisk streaming pass through the Cloud Connector? Why or why not?

**22.** Which CCC port is used for PVS catalog/site operations, and when is it needed?

**23.** Where does the VDA in a PVS target device register?

<details>
<summary>Answers</summary>

1. Citrix Cloud Connector; it is the outbound-only management channel between Citrix Cloud and a resource location.
2. The connector initiates outbound TCP 443 to Citrix Cloud.
3. It dials out and keeps a long-lived WebSocket; Citrix Cloud sends requests down that channel. No inbound path is required.
4. Control plane (Workspace/Broker), management/registration plane (VDA → connector TCP 80, AD lookups), data plane (ICA/HDX, PVS streaming).
5. A resource location is the network/security boundary; a zone is a logical subdivision created when connectors are added, used for fault isolation and placement.
6. State lives in Citrix Cloud; any healthy connector can serve any request.
7. TCP 80; Kerberos mutual authentication.
8. Kerberos validates the SPN; a VIP/alias does not have the correct SPN.
9. VDA → connector (registration/state) and connector → VDA (broker commands/policy).
10. No. After brokering, ICA goes user ↔ VDA (directly or via gateway). The connector only carries control traffic.
11. Through the Cloud Connector's XML/broker proxy over 80/443.
12. STA ticket validation (and optionally XML brokering).
13. Broker/registration/config/monitoring traffic between the connector and Citrix Cloud.
14. The connector established its long-lived outbound WebSocket to Citrix Cloud.
15. Three connectors (above 5,000 VDAs).
16. Existing sessions usually continue; new registrations/launches fail.
17. Service keys and machine identity may conflict; rebuild from the installer instead.
18. TCP 80 both ways, DNS, time, SPN, connector health, and the `ListOfDDCs` value.
19. It replaces the certificate chain and breaks the connector's trust validation.
20. At least 4 vCPU / 6 GB when LHC is used.
21. No. Streaming is a local data-plane flow between PVS and the target device.
22. TCP 54321/54322; only when Citrix Cloud must perform PVS site/catalog operations.
23. With the Cloud Connector, over TCP 80, using `ListOfDDCs`.

</details>

---

## 5.5 Whiteboard prompts

Practice explaining these out loud, with a blank whiteboard:

1. **Draw the CCC architecture.** Mark every port and which path is control, management, or data.
2. **Explain VDA registration** from service start to "Registered".
3. **Explain a user launch** from clicking an icon to pixels on the screen. Include the ICA ticket and the connector's role.
4. **Design HA for 8,000 users across two datacenters.** Where do the connectors go?
5. **Explain to a security team** why the connector needs no inbound internet ports and why SSL inspection must be excluded.
6. **A connector is "not in contact."** Walk through the first eight checks.
7. **A VDA is unregistered.** Walk through the flow and the likely causes.
8. **A user can enumerate but cannot launch.** Walk through the flows you would test, in order.
9. **Explain the 90-minute controller-list refresh** and why it matters during a connector change.
10. **Optional PVS context:** explain where PVS touches the connector and where it does not.

---

## 5.6 What to read next

- [[Citrix/CCC/04_Operations_And_Troubleshooting|04 — Operations and troubleshooting]]
- [[Citrix/CitrixCloud/CitrixCloud|Citrix Cloud (DaaS)]]
- [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]] — only if you need the image-delivery background
- [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]]
- [Cloud Connector technical details](https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html)
- [VDA registration](https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html)

---

## 5.7 Final checklist

You understand the CCC material when you can:

- [ ] Draw the three planes without notes.
- [ ] Explain why the connector is outbound-only.
- [ ] Trace VDA registration and name every port.
- [ ] Trace a user launch and explain where ICA goes.
- [ ] Explain the connector's role in StoreFront and STA.
- [ ] Build a connector firewall matrix.
- [ ] Diagnose a connector outage vs a VDA registration outage vs an ICA outage.
- [ ] Design HA for connectors and place them correctly.
- [ ] Explain the 90-minute controller-list refresh.
- [ ] Explain, in one paragraph, where PVS touches the connector — and where it does not.

---

**You are done when you can teach it.** The diagrams are your script; the ports are your proof.

**Next:** [[Citrix/CCC/06_Cheat_Sheet]]
