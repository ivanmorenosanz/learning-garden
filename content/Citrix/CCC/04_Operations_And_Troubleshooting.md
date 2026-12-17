---
tags: [citrix, ccc, cloud-connector, daas, learning]
created: 2026-10-27
updated: 2026-11-24
source:
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-resource-locations/citrix-cloud-connector/technical-details.html
  - https://docs.citrix.com/en-us/citrix-cloud/overview/secure-deployment-guide-for-the-citrix-cloud-platform.html
  - https://docs.citrix.com/en-us/citrix-daas/secure.html
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/resource-location/cc-scale-and-size.html
  - https://docs.citrix.com/en-us/citrix-virtual-apps-and-desktops/manage-deployment/vda-registration.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/hdx-edt-support-for-gateway-service.html
  - https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/rendezvous-protocol.html
---

# 04 — Operations and troubleshooting

> Up: [[Citrix/CCC/CCC|CCC learning path]]
> Previous: [[Citrix/CCC/03_Ports_And_Firewall]] · Next: [[Citrix/CCC/05_Lab_And_Self_Test]]

> **Goal:** Install, size, secure, monitor, upgrade, and diagnose the Cloud Connector without turning a small issue into an outage. PVS is referenced only where it changes connector operations.

---

## 4.1 Installation checklist

### Before you install

| Check | Why |
|-------|-----|
| Windows Server 2016–2025, **not Server Core** | Supported OS; Server Core is not supported |
| Domain-joined to the target forest | AD proxy and Kerberos |
| Dedicated server, not a domain controller | Citrix explicitly recommends against DCs |
| Not in the DMZ | The connector belongs in the private network |
| 2 vCPU / 4 GB RAM / 20 GB disk minimum | Host requirement; 4 vCPU / 6 GB for LHC |
| .NET Framework 4.7.2+ and .NET 8 | Prerequisites |
| UTC time accurate | Kerberos, TLS, health checks |
| DNS resolves Citrix Cloud and AD | Connectivity and registration |
| Outbound TCP 443 to Citrix Cloud | Management channel |
| Outbound TCP 80 to CRL/OCSP endpoints | Certificate validation |
| Proxy configured in WinHTTP (if used) | The services use WinHTTP |
| TLS inspection disabled for Citrix Cloud | Prevents certificate trust failures |
| Root/intermediate CAs present | Validates Citrix Cloud and update packages |
| Antivirus exclusions reviewed | Avoid stream/agent performance issues |

### Install

1. Sign in to **Citrix Cloud**.
2. Go to **Resource Locations**.
3. Download **`cwcconnector.exe`**.
4. Run the installer on the dedicated server.
5. Sign in with a Citrix Cloud administrator account.
6. Wait for the connectivity health check to pass.
7. Confirm the connector appears in **Resource Locations**.
8. Repeat on the second connector; add a **third** if the connectors will proxy HDX.
9. Install the full connector set **before** relying on the resource location for production.

### After you install

- Verify **Event ID 10000** (connected to messaging service).
- Run a test VDA registration.
- Confirm the connector can reach AD, DNS, and the hypervisor; add PVS SOAP only if you create PVS catalogs.
- Document the connector names, IPs, resource location, zone, and service-key owner.
- Add the connector to monitoring.
- Confirm the reboot/update policy.

---

## 4.2 Sizing guidance

Minimum host requirement:

- **2 vCPU, 4 GB RAM, 20 GB disk.**

Citrix-tested recommendations for a single resource location:

| | Medium | Large | Maximum |
|---|---|---|---|
| Connectors for HA | 2 | 2 | 3 |
| VDAs | Up to 1,000 | 1,001–5,000 | 5,001–10,000 |
| Sessions | Up to 2,500 | Up to 10,000 | Up to 25,000 |
| Hosting connections | Up to 20 | Up to 40 | Up to 40 |
| vCPU per connector | 4 | 4 | 8 |
| Memory per connector | 6 GB | 8 GB | 10 GB |

Notes:

- If you use **Local Host Cache**, Citrix recommends at least **4 vCPU / 6 GB** per connector.
- These are tested guidelines, not hard limits. Test your own workload.
- For more than 5,000 VDAs, use **three** connectors for HA and scalability.
- Connector upgrades take one connector out of service at a time; a third connector avoids a capacity dip.

### HDX proxy sizing (Citrix Gateway service)

When Citrix Gateway service proxies HDX — **non-Rendezvous mode or Rendezvous fallback** — the connector is now carrying session traffic, not just control traffic:

- **Minimum: three Cloud Connectors** for high availability.
- Use current Intel Ice Lake, Cascade Lake, or newer processors and Azure Accelerated Networking (or equivalent).
- Citrix's tested single-connector starting points are shown below. They are **guidelines, not hard limits**, and assume the documented test conditions.

| vCPU per connector | RAM per connector | Concurrent HDX connections | HDX throughput |
|---:|---:|---:|---:|
| 2 | 8 GB | 500 | 100 Mbps |
| 4 | 16 GB | 1,000 | 200 Mbps |
| 8 | 32 GB | 2,000 | 400 Mbps |
| 16 | 64 GB | 4,000 | 700 Mbps |

Size the fleet for the expected proxy session count and throughput, preserve N+1 capacity during upgrades, and test with representative HDX workloads. A connector-proxied path is TCP only; EDT requires Rendezvous. Official source: [Cloud Connector sizing and scale considerations for HDX proxy](https://docs.citrix.com/en-us/citrix-gateway-service/size-and-scale-considerations-for-cloud-connectors.html).

---

## 4.3 High availability and placement

### The rule

> **Two connectors minimum for baseline control-plane HA; N+1 for production. At least three when the connectors proxy HDX, and three above 5,000 VDAs or when uninterrupted upgrades require spare capacity.**

### Why

- Each connector is **stateless**; load is distributed automatically.
- Citrix Cloud coordinates restarts so only **one connector restarts at a time**.
- With two connectors, an upgrade temporarily leaves one connector carrying the load.
- With three, you keep two active while one restarts.

### Placement

- Put connectors close (low latency) to **AD, DNS, hypervisors, and VDAs**.
- One resource location per datacenter/region is typical.
- Use **zones** if you need finer fault isolation or want to bind workloads to a subset of connectors.
- Do not put connectors behind a load balancer for VDA registration. VDAs use FQDNs and Kerberos SPNs; a VIP/alias does not have the right SPN.
- Do not place connectors in the DMZ.

### Failure behavior

| Scenario | Behavior |
|----------|----------|
| One connector down | Remaining connectors take over; usually no user impact |
| All connectors down in a resource location | New registrations/launches fail; existing direct/Rendezvous sessions usually continue, while sessions actively proxied through connectors depend on connector availability |
| Connector upgrade | One at a time; capacity temporarily reduced |
| Zone failure | Other zones continue; resources in the failed zone are unavailable |

---

## 4.4 Lifecycle and upgrades

### Evergreen updates

The connector is **self-updating**:

- Citrix Cloud pushes updates.
- The connector may reboot to complete an update.
- Restarts are coordinated so only one connector reboots at a time.
- Do **not** disable reboots or block the update service.

### Maintenance window

- Keep a maintenance window outside business hours.
- Allow at least **4 hours** for the restart coordination cycle.
- Ensure Windows Update is configured to install outside business hours.
- Do not manually reboot all connectors at once.

### What not to do

| Don't | Why |
|-------|-----|
| Install other Citrix components on the connector | Supported only as a dedicated role |
| Install the Remote PowerShell SDK on the connector | Explicitly unsupported; use a separate management host |
| Disable the connector's automatic updates/reboots | Breaks the evergreen model |
| Clone a connector VM after installation | Service keys and machine identity can conflict |
| Change service configuration manually | Updates may reset it; use supported settings |
| Put the connector in the DMZ | Expands the attack surface; it is an outbound agent |

### Upgrading the resource location

1. Verify the second/third connector is healthy.
2. Confirm monitoring shows no active alerts.
3. Let Citrix Cloud update one connector.
4. Verify health and VDA registration.
5. Repeat for the next connector.
6. Test a launch after each step.

---

## 4.5 Security hardening

### Network

- Private network, not DMZ.
- Outbound 443 only; no inbound internet.
- Restrict inbound LAN access to the ports actually needed (80/443 from VDA/StoreFront/NetScaler).
- Use a proxy if required; no SSL inspection.

### Identity

- Domain-joined, but the machine account should have **read-only** access (the AD default).
- Do not make the connector a domain controller.
- Restrict interactive logon to privileged administrators.
- Do not allow end users to log on.
- Use a dedicated service account for hypervisor (and optional PVS) integrations where applicable.

### Secrets

- The connector stores a **service key** for Citrix Cloud and may store hypervisor credentials.
- Secrets are protected with **DPAPI** on the connector host.
- Treat the connector as a tier-0 asset: if it is compromised, the attacker can act inside your resource location.
- Rotate credentials if a connector is compromised; Citrix can rotate service keys.

### Certificates

- Keep root/intermediate CAs current.
- Allow CRL/OCSP on TCP 80.
- Do not intercept TLS to Citrix Cloud.
- Monitor certificate expiry for any customer-managed certificates used for StoreFront/NetScaler/hypervisor.

### Antivirus

- Follow Citrix endpoint security guidance.
- Exclude connector log directories where appropriate; PVS exclusions belong to the PVS build.
- Test exclusions in a lab; do not blindly disable AV.

---

## 4.6 Monitoring

### Citrix Cloud

- **Resource Locations** page: connector health, last contact, version.
- **Connector notifications**: Citrix raises alerts for health, time sync, disk space, version, etc. Notifications are generated within about 2 hours.
- **Monitor**: sessions, registration, failures.
- **Cloud Health Check**: run health checks for the site and VDAs.

### Windows event logs

| Provider | Events to watch |
|----------|-----------------|
| `Citrix.CloudServices.AgentWatchDog` | 10000–10008 (connectivity/health) |
| `Citrix.CloudServices.Agent` | 10100–10103 (AD forest connectivity) |
| Citrix Remote Broker Provider | Registration/proxy errors |
| Citrix High Availability Service | LHC state (if used) |

### Log files

- `C:\ProgramData\Citrix\WorkspaceCloud\Logs`
- Installer logs:
  - `%AppData%\Local\Temp\CitrixLogs\CloudServicesSetup`
  - `%windir%\Temp\CitrixLogs\CloudServicesSetup`

Log retention is controlled by the `MaximumLogSpaceMegabytes` registry value.

### What to alert on

- Connector not in contact for > 5 minutes.
- Connector health check failed.
- Connector clock skew.
- Connector disk free < 20%.
- Connector CPU/memory/NIC sustained high, especially on the **Gateway service HDX proxy path**.
- VDA registration drop in a delivery group.
- SQL connection failures.

---

## 4.7 Troubleshooting runbook

### A. Connector shows "not in contact"

| Step | Check | Action |
|------|-------|--------|
| 1 | Outbound 443 | `Test-NetConnection citrix.cloud.com -Port 443` |
| 2 | DNS | `Resolve-DnsName citrix.cloud.com` |
| 3 | Proxy | `netsh winhttp show proxy`; test proxy CONNECT |
| 4 | TLS inspection | Exclude Citrix Cloud FQDNs |
| 5 | Time | `w32tm /query /status`; resync |
| 6 | Certificates/CRL | Check event logs; allow TCP 80 to CRL/OCSP |
| 7 | Service health | `Get-Service Citrix*`; restart agent services if directed |
| 8 | Event logs | Look for 10002/10003/10004 |

Do **not** immediately reinstall. Find the cause first; a reinstall may reproduce it and temporarily reduce redundancy.

### B. VDA is unregistered

| Step | Check |
|------|-------|
| 1 | Is the connector healthy? |
| 2 | `Test-NetConnection <cc-fqdn> -Port 80` from the VDA |
| 3 | `Resolve-DnsName <cc-fqdn>` from the VDA |
| 4 | Time skew between VDA and connector |
| 5 | `klist` for Kerberos tickets |
| 6 | Citrix Desktop Service running |
| 7 | `ListOfDDCs` contains the correct FQDNs |
| 8 | Machine account exists and is enabled |
| 9 | VDA version compatible with the catalog functional level |
| 10 | Event logs on VDA and connector |

### C. Launch fails after enumeration

| Step | Check |
|------|-------|
| 1 | Machine registered? |
| 2 | Connector → VDA TCP 80 (return path) |
| 3 | Determine the actual HDX path: direct, on-prem gateway, Rendezvous, or Gateway service proxy/fallback |
| 4 | VDA health check in Studio |
| 5 | ICA path: 1494/2598/443 from the actual client/gateway/proxy path to the VDA |
| 6 | If proxied: connector CPU, memory, NIC, and VDA 1494/2598 reachability |
| 7 | Gateway STA: connector 80/443 |
| 8 | VDA load/session limits |
| 9 | Citrix policies (HDX, firewall, etc.) |

### D. A PVS-provisioned machine boots but does not register

| Step | Check |
|------|-------|
| 1 | VDA installed in the vDisk? |
| 2 | `ListOfDDCs` points to the connector FQDN? |
| 3 | TCP 80 from target device to connector |
| 4 | DNS/time on the target device |
| 5 | Machine account in AD |

If those checks pass but the machine still does not register, the remaining cause is on the PVS side (streaming, vDisk assignment, target device state). See [[Citrix/CCC/Side_Note_PVS_Context|Side note — PVS context]].

### E. StoreFront 503 or enumeration failure

| Step | Check |
|------|-------|
| 1 | StoreFront → connector 80/443 |
| 2 | Connector healthy |
| 3 | StoreFront STA configuration |
| 4 | Certificates/trust |
| 5 | StoreFront monitor logs |

### F. Gateway STA error

| Step | Check |
|------|-------|
| 1 | NetScaler/Gateway → connector 80/443 |
| 2 | STA service on the connector |
| 3 | Time sync |
| 4 | STA URL/certificate configuration |
| 5 | Connector health |

### G. Connector high CPU/memory

| Cause | Action |
|-------|--------|
| HDX proxy traffic exceeds connector capacity | Add connectors; resize from the HDX proxy sizing table; confirm Rendezvous/fallback state |
| Too many VDAs per connector | Add connectors; resize |
| Health check storm / network instability | Check 443 stability and proxy |
| Antivirus scanning connector logs | Add exclusions |
| LHC enabled without extra resources | Resize to 4 vCPU/6 GB+ |
| Log growth | Check `MaximumLogSpaceMegabytes`; rotate |

---

## 4.8 Backup and disaster recovery

### Cloud Connector

- Treat it as **disposable**. You rebuild from the installer, not from a VM backup.
- Document:
  - Connector names/IPs/resource location/zone.
  - Proxy and certificate configuration.
  - Any customer-managed certificates.
  - Service-key ownership.
- Keep the installer and current prerequisites available offline.
- Do not restore an old connector snapshot into production; service keys and machine identity may conflict.

### PVS (optional context)

PVS has its own backup and recovery process (SQL, store, vDisk versions, device mappings). It is outside the connector's backup scope; see [[Citrix/PVS/PVS|Citrix Provisioning (PVS)]].

### Citrix Cloud configuration

- Use the **backup and restore** tooling for DaaS configuration.
- Export catalogs, delivery groups, policies, and application assignments.
- Keep the configuration export with your DR runbook.

### Recovery order

1. AD/DNS/DHCP/time.
2. Hypervisor.
3. Cloud Connectors.
4. Target devices / catalogs (and optional PVS infrastructure).
5. Delivery groups and access.
6. Validate registration and launch.

---

## 4.9 Change checklist

Before any change:

- [ ] Is the second/third connector healthy?
- [ ] Is there a maintenance window?
- [ ] Is the change reversible?
- [ ] Is there a test device/pool?
- [ ] Is monitoring active?
- [ ] Is the rollback plan documented?

After any change:

- [ ] Connector health green.
- [ ] VDA registration normal.
- [ ] Test launch succeeds.
- [ ] No new event log errors.
- [ ] Change recorded.

---

## 4.10 Check yourself

1. What is the minimum host size for a Cloud Connector?
2. How much memory does Citrix recommend for LHC?
3. How many connectors for 6,000 VDAs?
4. Why is a third connector common even below 5,000 VDAs?
5. Why should you not install the Remote PowerShell SDK on a connector?
6. What does Event ID 10000 mean?
7. Where are connector logs stored?
8. What should you check first when a connector is "not in contact"?
9. Why is restoring an old connector snapshot risky?
10. What is the recovery order after a full site outage?

<details>
<summary>Answers</summary>

1. 2 vCPU, 4 GB RAM, 20 GB disk.
2. At least 4 vCPU / 6 GB.
3. Three connectors (above 5,000 VDAs).
4. Upgrades restart one connector at a time; a third preserves capacity and availability. It is also the Citrix minimum when connectors proxy HDX.
5. It is explicitly unsupported; use a separate management host.
6. The connector established its long-lived outbound WebSocket to Citrix Cloud.
7. `C:\ProgramData\Citrix\WorkspaceCloud\Logs`.
8. Outbound 443, DNS, proxy, TLS inspection, time, and event logs.
9. Service keys and machine identity may conflict; rebuild instead.
10. AD/DNS/DHCP/time → hypervisor → connectors → catalogs/target devices → delivery groups → validate.

</details>

---

**Key takeaways**

- Two connectors minimum for baseline HA; **at least three for HDX proxy**, and three above 5,000 VDAs.
- The connector is **evergreen and disposable**; do not pet it.
- Monitor 443, port 80 registration, and connector health separately.
- Most connector incidents are **network/time/proxy**, not the software itself.
- Back up DaaS configuration; rebuild connectors; treat PVS backup as a separate PVS responsibility.

---

**Next:** [[Citrix/CCC/05_Lab_And_Self_Test]]
