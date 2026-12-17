---
tags: [azure, az-104, monitoring, log-analytics, kql]
created: 2026-10-21
source:
  - AZ-104 course modules 42.01–42.04, 45.01–45.02
  - https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
  - https://learn.microsoft.com/en-us/kusto/query/
  - https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries
---

# 02 — Log Analytics and KQL

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 6 — Monitoring and recovery|Monitoring & recovery]]

**In one sentence:** Log Analytics is the query engine and store for Azure Monitor logs, and **KQL** (Kusto Query Language) is how you turn raw records into answers.

## 1. Workspace

A **Log Analytics workspace** is the container for log data:

- Unique workspace ID and shared key (agent authentication).
- Region (data residency).
- Pricing tier (pay-as-you-go or commitment).
- Retention (interactive + archive).
- Access control (workspace RBAC + resource-context).

Create:

```bash
az monitor log-analytics workspace create \
  --resource-group rg-shop-prod \
  --workspace-name law-shop-prod \
  --location westeurope \
  --retention-time 90
```

## 2. Tables you will query

| Table | Contents |
|---|---|
| `Heartbeat` | Agent heartbeat (VM/AMA health) |
| `Perf` | Performance counters (CPU, memory, disk) |
| `Event` | Windows Event Log |
| `Syslog` | Linux syslog |
| `SecurityEvent` | Windows Security events (4624/4625 etc.) |
| `AzureActivity` | Control-plane activity log |
| `ContainerLog` / `ContainerLogV2` | Container stdout/stderr |
| `AppRequests` | Application Insights requests |
| `AppDependencies` | Outbound dependency calls |
| `AppExceptions` | Application exceptions |
| `AppTraces` | Custom traces |
| `Usage` | Ingestion volume by table |
| `_CL` | Custom log tables (suffix) |

> Table names are **case-sensitive**. `perf` is not `Perf`.

## 3. KQL anatomy

A query is a pipeline: each line takes the output of the previous one.

```kql
Perf
| where TimeGenerated > ago(1h)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
| render timechart
```

| Operator | Purpose |
|---|---|
| `where` | Filter rows |
| `project` | Select/rename columns |
| `project-away` | Remove columns |
| `extend` | Add computed columns |
| `summarize` | Aggregate (`count()`, `avg()`, `sum()`, `dcount()`, `arg_max()`) |
| `by` | Grouping key |
| `bin()` | Time bucket |
| `order by` / `sort by` | Sort |
| `top` | Top N |
| `take` / `limit` | Sample rows |
| `join` | Combine tables |
| `union` | Stack tables |
| `distinct` | Unique values |
| `parse` / `extract` | Parse strings |
| `mv-expand` | Expand arrays |
| `render` | Chart (`timechart`, `barchart`, `piechart`, `table`) |
| `ago()` / `now()` / `datetime()` | Time functions |

## 4. Query patterns

### CPU by VM

```kql
Perf
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| where TimeGenerated > ago(24h)
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 15m)
| render timechart
```

### Memory available

```kql
Perf
| where ObjectName == "Memory" and CounterName == "Available MBytes"
| summarize AvgAvailableMB = avg(CounterValue) by Computer, bin(TimeGenerated, 15m)
| render timechart
```

### Agent heartbeat / missing VMs

```kql
Heartbeat
| where TimeGenerated > ago(1h)
| summarize LastHeartbeat = max(TimeGenerated) by Computer
| where LastHeartbeat < ago(15m)
```

### Failed logons (Windows)

```kql
SecurityEvent
| where EventID == 4625
| where TimeGenerated > ago(24h)
| summarize FailedLogons = count() by Computer, Account, IpAddress
| order by FailedLogons desc
```

### Resource deletions

```kql
AzureActivity
| where OperationNameValue has "delete"
| where ActivityStatusValue == "Success"
| project TimeGenerated, Caller, ResourceGroup, ResourceProviderValue, OperationNameValue
| order by TimeGenerated desc
```

### Application failures

```kql
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize Failures = count() by Name, ResultCode
| order by Failures desc
```

### Join performance and heartbeat

```kql
Perf
| where CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer
| join kind=inner (
    Heartbeat
    | summarize LastHeartbeat = max(TimeGenerated) by Computer
) on Computer
| project Computer, AvgCPU, LastHeartbeat
```

### Top errors

```kql
AppExceptions
| where TimeGenerated > ago(24h)
| summarize Count = count() by ProblemId, OuterMessage
| top 10 by Count desc
```

## 5. Aggregation functions

| Function | Returns |
|---|---|
| `count()` | Number of rows |
| `dcount(field)` | Distinct count |
| `avg()`, `sum()`, `min()`, `max()` | Numeric aggregates |
| `arg_max(time, *)` | Row with the latest time |
| `make_set(field)` | Distinct values as an array |
| `make_list(field)` | All values as an array |
| `percentile(value, 95)` | 95th percentile |
| `countif(condition)` | Conditional count |

Example — 95th percentile response time:

```kql
AppRequests
| where TimeGenerated > ago(24h)
| summarize P95 = percentile(DurationMs, 95) by Name
| order by P95 desc
```

## 6. Time handling

- All timestamps are **UTC**.
- `ago(7d)`, `ago(1h)`, `ago(30m)`.
- `bin(TimeGenerated, 5m)` buckets into 5-minute windows.
- `startofday()`, `startofweek()`, `datetime(2026-10-01)`.
- Use `where TimeGenerated > ago(...)` **before** `summarize` to reduce data scanned.

## 7. Joins and unions

```kql
// inner join: only matching rows
SecurityEvent
| join kind=inner (Heartbeat) on Computer
| project TimeGenerated, Computer, EventID

// left outer: keep all left rows
Perf
| join kind=leftouter (Heartbeat) on Computer

// union: stack tables
union Event, Syslog
| where TimeGenerated > ago(1h)
| project TimeGenerated, Computer, Type
```

Join kinds: `innerunique` (default), `inner`, `leftouter`, `rightouter`, `fullouter`, `leftanti`, `leftsemi`, `anti`, `semi`.

> [!warning] Default join is `innerunique`
> It deduplicates the left side by the join key. If you need every row, specify `kind=inner`.

## 8. Saved queries, functions and workbooks

- **Saved queries** — reusable KQL in the workspace.
- **Functions** — parameterised KQL stored as a function (e.g. `GetCPU(computer, hours)`).
- **Workbooks** — interactive reports combining queries, parameters and visuals.
- **Dashboards** — pin charts/tiles.
- **Search jobs** — long-running queries over archived data.
- **Cross-workspace** — query multiple workspaces with `workspace("...")` or `union workspace(...)`.

## 9. Query limits and performance

| Limit | Value |
|---|---|
| Result rows returned | ~500,000 (UI truncates; use `take`) |
| Query timeout | 10 minutes (interactive) |
| Concurrent queries | Workspace limits apply |
| Data scanned | Cost/time grows with range |

Performance tips:

1. Filter on `TimeGenerated` first.
2. Use the specific table, not `search *`.
3. Filter before `summarize`/`join`.
4. Project only needed columns.
5. Use `materialize()` for reused subqueries.
6. Avoid `contains` when `==` or `has` works.

## Exam traps

| Trap | Reality |
|---|---|
| "`project` filters rows." | It selects columns; `where` filters rows. |
| "`extend` replaces a column." | It adds a new one (use `project` to rename). |
| "KQL is case-insensitive for table names." | Table names are case-sensitive. |
| "`ago()` returns a date string." | It returns a datetime relative to now. |
| "Join default keeps all rows." | Default is `innerunique`; specify `kind`. |
| "`search` is the fastest option." | It scans broadly; use a table + `where`. |
| "Results are never truncated." | The UI caps rows; use `take`/aggregations. |
| "Logs are in local time." | UTC. |

## Exercises

### Exercise 1 — Find idle VMs
Write a query that returns VMs whose average CPU over the last 24 hours is below 5%.

> [!success]- Solution
> ```kql
> Perf
> | where TimeGenerated > ago(24h)
> | where ObjectName == "Processor" and CounterName == "% Processor Time"
> | summarize AvgCPU = avg(CounterValue) by Computer
> | where AvgCPU < 5
> | order by AvgCPU asc
> ```
> Confirm with memory/network and business context before shutting anything down; some VMs are intentionally idle.

### Exercise 2 — Failed logons by IP
List the top 10 source IPs for failed Windows logons in the last 7 days.

> [!success]- Solution
> ```kql
> SecurityEvent
> | where TimeGenerated > ago(7d)
> | where EventID == 4625
> | summarize Failures = count() by IpAddress, Account
> | top 10 by Failures desc
> ```
> Add `| where IpAddress != "-"` to exclude local/system entries.

### Exercise 3 — Agent health
Find computers that have not sent a heartbeat in the last 30 minutes.

> [!success]- Solution
> ```kql
> Heartbeat
> | summarize LastHeartbeat = max(TimeGenerated) by Computer
> | where LastHeartbeat < ago(30m)
> | order by LastHeartbeat asc
> ```
> This identifies agent/network problems. Pair with `Usage` to confirm data ingestion.

### Exercise 4 — Join
Return each VM's average CPU and its last heartbeat time.

> [!success]- Solution
> ```kql
> Perf
> | where CounterName == "% Processor Time"
> | summarize AvgCPU = avg(CounterValue) by Computer
> | join kind=inner (
>     Heartbeat
>     | summarize LastHeartbeat = max(TimeGenerated) by Computer
>   ) on Computer
> | project Computer, AvgCPU, LastHeartbeat
> ```
> Use `leftouter` if you want VMs with no heartbeat to appear.

## References

- [Log Analytics overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)
- [Get started with KQL](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries)
- [KQL reference](https://learn.microsoft.com/en-us/kusto/query/)
- [Query best practices](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/query-optimization)
- [Saved queries](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/queries)
- [Workbooks](https://learn.microsoft.com/en-us/azure/azure-monitor/visualize/workbooks-overview)
- [Cross-workspace queries](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cross-workspace-query)
