---
tags: [azure, az-104, monitoring, azure-monitor, metrics, logs, app-insights]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 40.01–40.06
  - https://learn.microsoft.com/en-us/azure/azure-monitor/overview
  - https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-platform-metrics
  - https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs
---

# 01 — Azure Monitor: metrics, logs and insights

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 6 — Monitoring and recovery|Monitoring & recovery]]

**In one sentence:** Azure Monitor collects **metrics** (numbers over time), **logs** (structured records), and the **activity log** (control-plane events), then lets you visualise, alert and act on them.

## 1. The data platform

| Signal | What it is | Retention | Example |
|---|---|---|---|
| **Metrics** | Numeric time series, lightweight | 93 days (platform metrics) | CPU %, requests/sec, disk IOPS |
| **Logs** | Structured records in a workspace | Workspace retention (default 30 days, extendable) | Event logs, IIS logs, traces |
| **Activity log** | Subscription-level control-plane events | 90 days | "VM started", "role assignment created" |
| **Traces** | Distributed request paths (App Insights) | Workspace retention | Request → SQL → HTTP dependency |

```mermaid
flowchart LR
  R["Azure resources"] --> M["Metrics"]
  R --> D["Diagnostic settings"]
  D --> LA["Log Analytics workspace"]
  D --> ST["Storage account"]
  D --> EH["Event Hub"]
  A["Activity log"] --> LA
  V["VMs / containers<br/>AMA / DCR"] --> LA
  APP["Apps<br/>App Insights"] --> LA
  M --> AL["Alerts"]
  LA --> AL
  LA --> WB["Workbooks / dashboards"]
```

## 2. Metrics

- **Platform metrics** are emitted automatically by Azure resources.
- **Custom metrics** can be sent via the API/SDK or the Azure Monitor agent.
- **Dimensions** are key/value labels (e.g. `StatusCode=500`, `Instance=vm-01`), enabling splitting and filtering.
- **Metrics Explorer** charts them; **metrics alerts** evaluate them near real-time.
- Retention: **93 days** for platform metrics (longer with diagnostic export).

Useful metrics:

| Resource | Metrics |
|---|---|
| VM | Percentage CPU, Available Memory, Disk IOPS, Network In/Out |
| App Service | Requests, Average Response Time, Http5xx, CPU |
| Storage | Transactions, Latency, Availability, UsedCapacity |
| Load Balancer | Health Probe Status, SNAT Connection Count |
| SQL | DTU/vCore %, CPU, IO, connections |

> [!warning] Guest metrics are not automatic
> "Percentage CPU" is a host metric. Memory, disk free space and guest-level counters require the **Azure Monitor Agent** and a **data collection rule** (or VM insights).

## 3. Logs and Log Analytics

Logs land in a **Log Analytics workspace** (a logical container with a retention and pricing tier).

Sources:

- **Resource logs** via **diagnostic settings** (control plane + data plane logs).
- **Guest OS logs** via **AMA** + DCR (Windows Event Log, Syslog, performance counters).
- **Application logs** via Application Insights or the SDK.
- **Activity log** export.
- **Platform logs** (Azure Firewall, NSG flow logs, etc.).

Diagnostic settings destinations:

| Destination | Use |
|---|---|
| **Log Analytics workspace** | Query/alert with KQL |
| **Storage account** | Long-term archive, cheap |
| **Event Hub** | Stream to SIEM/third party |
| **Partner solution** | Datadog, Splunk, etc. |

### AMA, DCR, DCE and AMPLS

These four objects form the current guest-log collection path. Confusing them is a common exam failure:

| Object | Job |
|---|---|
| **Azure Monitor Agent (AMA)** | Runs on the VM/Arc server and collects the data selected by a DCR |
| **Data collection rule (DCR)** | Defines data sources, transformations and destinations; one DCR can send to multiple workspaces |
| **Data collection endpoint (DCE)** | Provides configuration/ingestion endpoints; required for Private Link and certain sources such as Windows Firewall logs |
| **Azure Monitor Private Link Scope (AMPLS)** | Defines the Azure Monitor resources reachable through a private endpoint; add workspaces/DCEs, then create the endpoint and DNS path |

Windows event collection is filtered **on the agent with XPath**, not KQL. For example, `System!*[System[(EventID=1001)]]` collects only System event ID 1001 (dump Q070). KQL queries the data after ingestion.

For network-isolated monitoring, create/configure the **AMPLS first**, add the Log Analytics workspace and required DCEs, then create the private endpoint/DNS zones and disable public access as appropriate. Use **Private Only** access mode when the requirement is to prevent reaching Azure Monitor resources outside the AMPLS (dump Q037).

> [!warning] Legacy agents are retired
> The Log Analytics agent (MMA/OMS) retired on **31 August 2024**. Windows/Linux Azure Diagnostics extensions (WAD/LAD) retired on **31 March 2026**. New designs use **AMA + DCR**; older dump answers that rely on MMA or LAD are exam-era artefacts, not current implementation guidance (Q214/Q215/Q223).

```bash
# Send platform metrics for a VM to a workspace
az monitor diagnostic-settings create \
  --name diag-vm \
  --resource <vm-id> \
  --workspace <workspace-id> \
  --metrics '[{"category":"AllMetrics","enabled":true}]'
```

> Guest OS logs (Event Log, Syslog, performance counters) are **not** collected by this diagnostic setting. They need the **Azure Monitor Agent** + a **DCR** (or VM insights).

> [!tip] Expert corner — workspace design
> One workspace per region/tenant is common; separate workspaces when you need different retention, access control, or data residency. Cross-workspace queries work, but they add latency and complexity. Use **resource-context** access so teams see only their resources' logs.

## 4. Activity log

The activity log records **control-plane** operations at subscription scope:

- Resource created/updated/deleted.
- Role assignment changes.
- Policy assignments.
- Service health events.
- Autoscale events.

It does **not** contain guest OS logs or application requests. Retention is **90 days**; export it to Log Analytics/storage for longer.

```powershell
Get-AzLog -ResourceGroupName "rg-shop-prod" -StartTime 2026-10-01T00:00 -EndTime 2026-10-21T23:59
Get-AzLog -MaxRecord 20
```

```bash
az monitor activity-log list \
  --resource-group rg-shop-prod \
  --start-time 2026-10-01T00:00:00Z \
  --offset 7d \
  --output table
```

## 5. Service Health and Resource Health

Three related but different signals:

| | Azure Status | Service Health | Resource Health |
|---|---|---|---|
| Scope | All Azure | Your subscriptions/services/regions | One resource |
| Content | Global outages | Personalized advisories, incidents, maintenance | Is *this* resource healthy? |
| Action | Public page | Alerts + history | Alerts + troubleshooting |

- **Service Health** tells you whether an Azure incident or planned maintenance affects *your* services/regions. Configure **Service Health alerts** (email/SMS/webhook) for incidents, maintenance, advisories and health history.
- **Resource Health** tells you whether a specific resource is available, degraded or unavailable, and why (platform vs customer action).
- **Azure Status** is the global public page — useful context, not personalized.

These are control-plane health signals. They do **not** replace application monitoring (App Insights) or guest monitoring (AMA). Use all three: Azure Status for context, Service Health for your subscription, Resource Health for the specific resource, App Insights/AMA for your workload.

## 6. Insights

| Insight | What it adds |
|---|---|
| **VM insights** | Performance charts, dependency map, guest health |
| **Container insights** | Node/pod metrics, logs, inventory for AKS/ACA |
| **Application insights** | Request/dependency/exception telemetry, availability tests |
| **Storage insights** | Capacity, transactions, latency, availability |
| **Network insights** | Topology, connectivity, traffic |
| **Backup reports** | Job success, protected items, storage usage |

VM insights requires the **Azure Monitor Agent** + a **DCR**; the old Log Analytics agent (MMA) is retired.

For the exam, interpret insights by the question they answer:

- **VM insights:** Is a guest OS healthy, which process/dependency is slow, and is an agent reporting? Enable it from the VM's **Insights** pane or associate the VM insights DCR; validate `Heartbeat`, `Perf` and the dependency map.
- **Storage insights:** Which account is nearing capacity, latency or transaction limits? It aggregates storage metrics/logs; enable it at subscription scope and select accounts.
- **Network insights:** Which traffic is flowing, blocked or unhealthy? Use topology, traffic analytics, flow logs and Connection Monitor rather than treating "Network insights" as one agent.

## 7. Application Insights

APM for web apps, APIs and services.

| Feature | Detail |
|---|---|
| **Telemetry** | Requests, dependencies, exceptions, traces, page views, custom events |
| **Connection string** | Replaces the old instrumentation key; identifies the workspace |
| **Availability tests** | URL ping / standard / custom TrackAvailability |
| **Application map** | Visual dependency graph |
| **Live metrics** | Near-real-time stream |
| **Sampling** | Reduces volume while preserving statistically representative traces |
| **Workspace-based** | Recommended; data lands in Log Analytics |

```bash
az monitor app-insights component create \
  --app appi-shop-prod \
  --resource-group rg-shop-prod \
  --location westeurope \
  --workspace <workspace-id>
```

Enable from App Service: **Application Insights → Turn on**, or set the connection string in app settings.

## 8. Cost control

Azure Monitor billing:

- **Log ingestion** per GB (pay-as-you-go or commitment tiers).
- **Retention** beyond the included period.
- **Metrics** queries/API calls (mostly included).
- **Alerts** per rule.
- **Web tests** per test.

Ways to save:

- Filter logs at the agent/DCR (don't ingest debug logs).
- Use **basic logs** for high-volume, low-touch data.
- Set **daily caps** per workspace.
- Use **commitment tiers** for predictable ingestion.
- Archive to storage instead of keeping everything interactive.
- Sample Application Insights telemetry.

## Exam traps

| Trap | Reality |
|---|---|
| "Activity log contains application errors." | No; it is control-plane only. |
| "Metrics are kept forever." | Platform metrics: 93 days. |
| "Diagnostic settings are on by default." | Most resource logs require configuration. |
| "MMA is the current agent." | It is retired; use **AMA** + DCR. |
| "Application Insights needs an instrumentation key." | New resources use a **connection string**. |
| "Guest memory metrics appear automatically." | Need AMA/DCR or VM insights. |
| "Logs and metrics are the same." | Metrics are numeric time series; logs are records. |
| "A workspace is regional." | Yes; choose the region for data residency/latency. |

## Exercises

### Exercise 1 — Collect guest logs
You need Windows Security event logs from 50 VMs in Log Analytics. What do you deploy?

> [!success]- Solution
> Install the **Azure Monitor Agent** on the VMs (via VM extension, policy, or Arc for on-prem), create a **data collection rule** that selects the Security channel and sends it to the workspace, and associate the DCR with the VMs. Grant the agent's managed identity the Monitoring Metrics Publisher role on the DCR. Confirm with a `SecurityEvent` query.

### Exercise 2 — Retention
Audit requires 7 years of logs, but interactive queries are only needed for 90 days. Design the retention.

> [!success]- Solution
> Keep **90 days interactive** in Log Analytics and set **archive** retention (up to 12 years) or export to **immutable blob storage** for the remainder. Use **search jobs** or restore for occasional long-range queries. Consider a commitment tier for predictable ingestion. Document legal hold requirements.

### Exercise 3 — Missing metrics
A VM's CPU chart works, but memory is blank. Why?

> [!success]- Solution
> CPU is a host metric emitted by the platform. Memory is a **guest** metric and requires the **Azure Monitor Agent** + a DCR/VM insights performance counter collection. Install AMA, enable VM insights, and verify the DCR is associated. Also check the guest OS supports the counter.

### Exercise 4 — Activity log alert
You need to know when someone deletes a resource group. Which signal and tool?

> [!success]- Solution
> Use the **activity log** (control plane), filtered on `Microsoft.Resources/subscriptions/resourceGroups/delete`, with an **activity log alert** and an action group (email/Teams/webhook). Activity log retention is 90 days; export to Log Analytics for longer history and complex queries.

## References

- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
- [Metrics data platform](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-platform-metrics)
- [Logs data platform](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs)
- [Diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)
- [Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-overview)
- [Data collection rules](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview)
- [Data collection endpoints](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-endpoint-overview)
- [Azure Monitor Private Link](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/private-link-security)
- [Storage insights](https://learn.microsoft.com/en-us/azure/azure-monitor/insights/storage-insights-overview)
- [Network insights](https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-overview)
- [VM insights](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-overview)
- [Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Activity log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log)
- [Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview)
- [Resource Health](https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview)
