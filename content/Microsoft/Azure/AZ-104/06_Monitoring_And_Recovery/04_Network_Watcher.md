---
tags: [azure, az-104, networking, monitoring, network-watcher, troubleshooting]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 43.01–43.04
  - https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview
  - https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview
  - https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview
---

# 04 — Azure Network Watcher

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 6 — Monitoring and recovery|Monitoring & recovery]]

**In one sentence:** Network Watcher is Azure's network diagnostic toolkit — it answers "is this packet allowed?", "where does it go next?", and "why can't these two things talk?".

## 1. Overview

- **Regional** service, enabled automatically per region when you create a VNet.
- Resources live in `NetworkWatcherRG` (or a resource group you choose).
- Requires **Network Contributor** (or equivalent) on the target resources.
- Some tools require the **Network Watcher agent** extension on the VM (packet capture, connection troubleshoot/monitor).

## 2. Tools

| Tool | Question it answers |
|---|---|
| **Topology** | What is connected to what? |
| **IP flow verify** | Is this 5-tuple allowed or denied, and by which NSG rule? |
| **Next hop** | Where will traffic to this IP go? |
| **Connection troubleshoot** | Can this VM reach that endpoint right now? |
| **Connection monitor** | Is connectivity still healthy over time? |
| **NSG diagnostics** | Which rules apply to this flow? |
| **Packet capture** | What packets are on the wire? |
| **Flow logs** | What traffic is allowed/denied over time? |
| **Traffic analytics** | Aggregate flow logs into dashboards |
| **VPN troubleshoot** | Why is the VPN tunnel down? |

## 3. IP flow verify

Tests a 5-tuple (source IP/port, destination IP/port, protocol) against the NSGs on the VM's NIC and subnet.

Output:

- **Allow** or **Deny**.
- The **NSG rule name** that decided it.
- Direction (inbound/outbound).

```bash
az network watcher test-ip-flow \
  --resource-group rg-shop-prod \
  --vm vm-app \
  --direction Inbound \
  --protocol TCP \
  --local 10.10.2.4:80 \
  --remote 20.1.2.3:443
```

Use when: "I opened the port but it still doesn't work" — it tells you whether an NSG (and which one) is blocking.

> [!warning] IP flow verify checks NSGs, not the guest firewall
> If it says **Allow** but the connection still fails, check Windows Firewall/iptables, the app listener, the route table, and the load balancer.

## 4. Next hop

Shows the **next hop type and IP** for traffic from a VM NIC to a destination.

| Next hop type | Meaning |
|---|---|
| `VirtualNetwork` | Inside the VNet |
| `VnetPeering` | To a peered VNet |
| `Internet` | To the internet |
| `VirtualNetworkGateway` | To VPN/ExpressRoute |
| `VirtualAppliance` | To an NVA/firewall |
| `None` | Dropped (blackhole) |

```bash
az network watcher show-next-hop \
  --resource-group rg-shop-prod \
  --vm vm-app \
  --source-ip 10.10.2.4 \
  --dest-ip 10.20.1.10
```

Use when: traffic goes somewhere unexpected (asymmetric routing, UDR mistake, missing peering).

## 5. Connection troubleshoot vs connection monitor

| | Connection troubleshoot | Connection monitor |
|---|---|---|
| Type | One-time test | Continuous monitoring |
| Tests | TCP/ICMP/HTTP(S) | TCP/ICMP/HTTP(S) |
| Output | Latency, hops, path, errors | Availability, latency, alerts over time |
| Agent | VM extension | VM extension or agentless (where supported) |
| Use | Debug now | SLA/health tracking |

Connection Monitor is workspace-based and has four building blocks:

| Component | Meaning |
|---|---|
| **Source** | Azure VM/VMSS, agentless Azure resource, or Arc-enabled on-prem machine |
| **Endpoint** | The destination: Azure resource, external URL/IP, or on-prem machine |
| **Test configuration** | Protocol, port, frequency and success criteria |
| **Test group** | Sources + endpoints + tests, with coverage and alerting |

For an on-prem source, first connect the machine to **Azure Arc** with the Connected Machine agent, then install **Azure Monitor Agent** so the Network Watcher extension can run checks. The Connected Machine agent alone does not perform the monitoring (dump Q071). For Azure VMs, use the Network Watcher agent extension or supported agentless sources.

```bash
az network watcher test-connectivity \
  --resource-group rg-shop-prod \
  --source-resource <vm-id> \
  --dest-address 10.20.1.10 \
  --dest-port 443
```

## 6. NSG diagnostics

Evaluates a flow against all NSG rules and returns the effective allow/deny decision with the matching rule. Similar to IP flow verify but focused on NSG rule analysis.

## 7. Packet capture

Captures packets on a VM NIC:

- Filters (IP, port, protocol).
- Storage account or local file.
- Time/size limits.
- Requires the Network Watcher agent extension.

```bash
az network watcher packet-capture create \
  --resource-group rg-shop-prod \
  --vm vm-app \
  --name cap-app \
  --storage-account stshopprod001 \
  --time-limit 300 \
  --filters '[{"protocol":"TCP","remoteIPAddress":"20.1.2.3","localPort":"80"}]'
```

Use for deep protocol analysis (TLS handshakes, retransmits). Captures can contain sensitive data — restrict access.

## 8. Flow logs and traffic analytics

- **NSG flow logs** record allowed/denied flows through an NSG.
- **VNet flow logs** are the newer scope (whole VNet, not just NSG).
- Sent to a storage account, then optionally to Log Analytics/Traffic Analytics.
- Traffic Analytics aggregates flows into dashboards (top talkers, blocked traffic, malicious IPs).

Traffic Analytics requires **both a storage account** (raw flow-log destination) **and a Log Analytics workspace** (processed analytics). A workbook or Sentinel workspace is not a prerequisite, and NSG flow logs do not use a DCR (dump Q080).

Flow logs are the basis for "who talked to what" investigations and network cost/security analysis.

## 9. Topology and VPN troubleshoot

- **Topology** visualises VNets, subnets, NICs, gateways and peerings in a region.
- **VPN troubleshoot** diagnoses gateway/connection issues (tunnel state, IKE, routing). Think "VPN doctor".

## Exam traps

| Trap | Reality |
|---|---|
| "Network Watcher is global." | It is regional; resources are per region. |
| "IP flow verify tests the guest firewall." | It tests NSGs only. |
| "Next hop shows the full path." | It shows the next hop, not every hop. |
| "Connection monitor is one-time." | It is continuous; troubleshoot is one-time. |
| "Packet capture works without an agent." | It needs the Network Watcher agent extension. |
| "Flow logs capture packet payloads." | They capture flow metadata, not content. |
| "Network Watcher replaces Azure Monitor." | It is a network diagnostic tool that feeds Monitor. |
| "Topology spans subscriptions." | It is scoped to a subscription/region. |

## Exercises

### Exercise 1 — Port blocked
A VM's NSG allows TCP 443, but a client gets a timeout. IP flow verify says **Allow**. What next?

> [!success]- Solution
> Check the **guest OS firewall** (Windows Firewall/iptables), whether the app is listening on 443 (`netstat`/`ss`), the **subnet NSG** (IP flow verify covers both, so verify the VM/subnet selected), the **route table/next hop**, and any intermediate firewall/NVA. If the VM is behind a load balancer, check the health probe and backend port. Use packet capture if needed.

### Exercise 2 — Strange route
Traffic from a spoke to an on-prem server goes to the internet instead of the VPN gateway. Which tool and what do you check?

> [!success]- Solution
> **Next hop** on the spoke VM for the on-prem IP. If it returns `Internet`, check the route table (missing/wrong UDR), BGP propagation (`--disable-bgp-route-propagation`), gateway transit settings on the peering, and whether the on-prem prefix is advertised. Fix the UDR or peering, then retest.

### Exercise 3 — Intermittent connectivity
Users report intermittent latency to an API. Which tool do you use and why?

> [!success]- Solution
> **Connection monitor** — continuous tests with latency/availability metrics and alerts. One-time troubleshoot won't catch intermittent issues. Add tests from multiple source VMs/regions, monitor latency percentiles, and correlate with NSG flow logs/Network Watcher.

### Exercise 4 — Suspicious traffic
Security asks which IPs communicated with a VM last week. What do you enable?

> [!success]- Solution
> **VNet/NSG flow logs** to a storage account, plus **Traffic Analytics** to Log Analytics. Query the flow data for the VM's IP, direction and allowed/denied status. Flow logs are metadata only; for payloads, use packet capture (with legal approval).

## References

- [Network Watcher overview](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview)
- [IP flow verify](https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview)
- [Next hop](https://learn.microsoft.com/en-us/azure/network-watcher/next-hop-overview)
- [Connection troubleshoot](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview)
- [Connection monitor](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview)
- [Connection Monitor with AMA](https://learn.microsoft.com/en-us/azure/network-watcher/azure-monitor-agent-with-connection-monitor)
- [Traffic analytics](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics)
- [Packet capture](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-overview)
- [Flow logs](https://learn.microsoft.com/en-us/azure/network-watcher/flow-logs-overview)
- [Traffic analytics](https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics)
- [Topology](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-topology-overview)
