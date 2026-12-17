---
tags: [azure, avd, monitoring, log-analytics, kql, learning]
created: 2026-11-04
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/diagnostics-log-analytics
  - https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
  - https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings
---

# 02 — Monitoring: diagnostics, `WVDConnections`, Log Analytics

> Up: [[AVD|Azure Virtual Desktop index]] · Prev: [[01_AVD_Architecture_And_Access|01 — Architecture, host pools & the access chain]] · Next: [[03_Counting_Users_Concurrency_And_Entitlement|03 — Counting users: named, unique, concurrent]]

Now that you know how the AVD control plane and data plane fit together, let's look at how AVD records what actually happened inside sessions. AVD keeps no built-in historical session database you can query later — it emits **diagnostic events** per host pool, and only if you turn them on.

## The pipeline

```mermaid
flowchart LR
    HP["Host pool<br/>resource"] --> DS["Diagnostic setting<br/>categories: Connection, Error, ..."]
    DS --> LAW["Log Analytics workspace<br/>WVDConnections table"]
    LAW --> Q["Query API<br/>KQL · workspace-scoped"]
    Q --> R["Report rows<br/>Domain · KPI · Value · Scope · Date"]
```

A diagnostic setting is a **resource-level** object: it points a resource's log categories at a destination. For AVD the destination is usually a Log Analytics workspace (Event Hubs and storage accounts are also possible, but they are sinks, not query engines).

## Beyond `WVDConnections`: AMA, DCE, and Custom Ingestion DCRs (`*_CL`)

Host-pool **Diagnostic Settings** only capture control-plane session events (`WVDConnections`, `WVDErrors`). A production AVD platform typically combines **three** ingestion paths into the same Log Analytics workspace:

| Ingestion Path | Source | Mechanism | Resulting Tables |
|---|---|---|---|
| **1. Platform Diagnostics** | AVD Host Pool | Diagnostic Setting (`Connection`, `Error`, `AgentHealthStatus`) | `WVDConnections`, `WVDErrors`, `WVDAgentHealthStatus` |
| **2. Guest OS Telemetry** | Session Host VMs | **Azure Monitor Agent (AMA)** + Data Collection Rule (**DCR**) | `Perf`, `Event` |
| **3. Custom App / Serverless Telemetry** | Azure Function / scripts | **Data Collection Endpoint (DCE)** + Custom Ingestion DCR (Logs Ingestion API) | Custom `*_CL` tables (e.g. host/session summaries) |

> [!info] Why DCE + Custom DCRs exist
> Built-in diagnostic settings only log what Microsoft decides to emit, and AMA only collects OS-level performance counters and Windows event logs. When automation (such as a monitoring Function App) needs to push enriched JSON metrics — like session duration aggregates or custom hostpool health flags — it authenticates via Managed Identity to a **Data Collection Endpoint (DCE)** and writes rows through a **Data Collection Rule (DCR)** schema directly into a custom `*_CL` table.

## Diagnostic settings

| Choice | What to know |
|---|---|
| **Category** | `Connection` feeds `WVDConnections` (and the network-data table). `Error` feeds `WVDErrors`. Others cover checkpoints, registration and agent health. |
| **Category group `allLogs`** | Shorthand for "every category". Convenient, but it also opts you into future categories — and into their ingestion cost. |
| **Destination** | One workspace is the norm. Two workspaces for one host pool means the query must fan out or pick one; a reporting job should refuse to guess. |
| **Scope** | Per host pool, not per subscription. A new host pool with no diagnostic setting is invisible to reporting even though the rest of the estate is fine. |

The rule that follows: **a report can only be as complete as the diagnostic coverage**. Before blaming the query for a missing pool, list the host pools and check which ones have an enabled `Connection` log and where it goes.

## `WVDConnections`: one row per state change

`WVDConnections` is an append-only event table. A single user connection produces several rows sharing one `CorrelationId`:

| State | Meaning |
|---|---|
| `Started` | The client asked the broker for a resource |
| `Connected` | A session host accepted the connection and the session began |
| `Completed` | The session ended cleanly (or was terminated normally) |
| `Failed` | The connection attempt ended in an error |

Fields that matter for reporting:

| Field | Why |
|---|---|
| `CorrelationId` | The join key. All states of one connection attempt share it. |
| `TimeGenerated` | When the event was ingested/generated — the timestamp used for interval maths. |
| `State` | Which transition this row is. |
| `UserName` | The signed-in identity. Can be empty on some rows. |
| `_ResourceId` | The host pool ARM ID. This is how you scope a query to one pool. |
| `SessionHostName` | The host that served the session, when the event carries it. |

Two properties of the model are easy to get wrong:

- **It is event-shaped, not session-shaped.** There is no "session duration" column. You reconstruct a session by pairing the first `Connected` with the `Completed` of the same `CorrelationId`.
- **Completion is not guaranteed.** A host that crashes, is deallocated, or loses its agent may never write `Completed`. The session then looks open forever unless the query caps it.

### Reconstructing sessions in KQL

The shape of the query is always the same:

```kusto
WVDConnections
| where TimeGenerated >= ago(30d)
| where _ResourceId =~ "<host pool resource id>"
| where State in ('Connected', 'Completed')
| summarize StartTime = minif(TimeGenerated, State == 'Connected'),
            EndTime   = minif(TimeGenerated, State == 'Completed'),
            UserName  = take_anyif(UserName, State == 'Connected' and isnotempty(UserName))
          by CorrelationId
```

- `minif(value, predicate)` is a **conditional minimum** — the earliest `Connected`, the earliest `Completed`. It reads like a filter but aggregates in one pass.
- `take_anyif` grabs an arbitrary non-empty value that satisfies the predicate. It is the pragmatic way to carry `UserName` from the connected row into the session row.
- `by CorrelationId` collapses the event stream into one row per connection.

Then the interval is made explicit:

```kusto
| extend IsOpen  = isnull(EndTime)
| extend EndTime = coalesce(EndTime, <window end>)   // open sessions are clipped
| where EndTime > <window start> and EndTime > StartTime
```

`coalesce` is the difference between "the session never ended" and "the session was still running when the report closed". Clipping is a deliberate over-estimate: it is better to count an open session until the window ends than to drop it.

## The two workspace identifiers

| Identifier | Looks like | Used by |
|---|---|---|
| **ARM resource ID** | `/subscriptions/.../workspaces/<name>` | `Get-AzDiagnosticSetting` output (`WorkspaceId`), RBAC, ARM REST |
| **Workspace ID (`customerId`)** | a GUID | The Log Analytics **query API** (`Invoke-AzOperationalInsightsQuery -WorkspaceId`) |

They are not interchangeable. A diagnostic setting gives you the ARM ID; a query needs the GUID. Reading the workspace resource over ARM (`api-version=2022-10-01`) and taking `properties.customerId` is the bridge. This is also a second permission boundary: read on the host pool does not imply query rights on the workspace.

## Live sessions vs session history

Two places, two purposes, and only one of them is a record:

| Need | Where | Scope |
|---|---|---|
| "Right now: who is connected where" | Portal → **AVD → Host pools → \<pool\> → Sessions** (or `Get-AzWvdUserSession -ResourceGroupName <rg> -HostPoolName <pool>`) | Live sessions only. Closing a session removes it from the view. |
| "Last Tuesday: who connected to which host, from when to when" | Log Analytics → `WVDConnections` | History, bounded by retention and by the diagnostic setting existing. |

The sessions blade hangs off the **host pool**, not the workspace, because a session is a runtime
object of the pool. A user entitled through an application group in workspace A can be connected to
a host in a pool that also backs an app group in workspace B — the workspace view tells you nothing
about that, and the sessions view tells you nothing about entitlements.

When you want a quick check of the latest terminal state per connection attempt without splitting rows that have an empty `UserName` on one transition, group strictly **`by CorrelationId`** and carry a non-empty `UserName`:

```kusto
WVDConnections
| where TimeGenerated > ago(7d)
| summarize arg_max(TimeGenerated, State),
            UserName = take_anyif(UserName, isnotempty(UserName))
          by CorrelationId
| where State == 'Connected'          // active unless Completed or Failed arrived later
```

> [!warning] Never group `arg_max` by both `CorrelationId, UserName`
> Because some `WVDConnections` transition rows omit `UserName` (or normalize differently), grouping by both splits one `CorrelationId` into two groups — making the same connection appear active AND completed at the same time!

## Permissions, retention, latency, cost

| Concern | Reality |
|---|---|
| Query permission | The identity needs Log Analytics read on the **workspace** (e.g. `Log Analytics Reader`), not just on the host pool. |
| Retention | Interactive retention defaults to 30 days; longer retention costs more or needs export. A "last 90 days" report over a 30-day workspace silently loses history. |
| Ingestion latency | Events are not queryable instantly. A job that runs immediately after midnight may miss the last minutes of the day it is reporting. |
| Cost | You pay per GB ingested and per GB-month retained. `allLogs` on a busy estate is the usual surprise. |
| Empty table | An empty `WVDConnections` usually means "no diagnostic setting", not "nobody connected". |

## Failure modes worth memorising

1. **No diagnostic setting** → no rows at all. Looks identical to "zero users".
2. **Two workspaces, one queried** → a subset of pools, no error.
3. **Missing `Completed`** → sessions appear open; concurrency drifts upward.
4. **Lookback shorter than the longest session** → a session that started before the window is invisible, even though it was active inside it.
5. **Timezone drift** → a UTC-day report and a local-day report disagree by a shift's worth of users, and neither is wrong.

## Check yourself

1. A host pool reports zero connections for yesterday, but users say they worked. What are the first two things you check before touching the query?
2. Why does the query use `minif` for both `StartTime` and `EndTime` instead of `min` and `max` over all rows?
3. What breaks if the workspace's interactive retention is 30 days and the report asks for 90?

Next chapter: once sessions are reconstructed, let's trace the three distinct user KPIs and the sweep-line algorithm in [[03_Counting_Users_Concurrency_And_Entitlement|03 — Counting users: named, unique, concurrent]].
