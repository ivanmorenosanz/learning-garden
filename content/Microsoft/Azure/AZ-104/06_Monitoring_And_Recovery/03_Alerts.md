---
tags: [azure, az-104, monitoring, alerts, action-groups]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 44.01–44.05
  - https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview
  - https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
  - https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-processing-rules
---

# 03 — Alerts, action groups and alert processing rules

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 6 — Monitoring and recovery|Monitoring & recovery]]

**In one sentence:** An alert rule watches a signal and fires when a condition is met; an **action group** decides who gets told and what runs; **alert processing rules** suppress or reroute notifications.

## 1. Alert rule anatomy

```
Scope (what) + Condition (when) + Action group (then) + Details (severity/name)
```

| Part | Example |
|---|---|
| **Scope** | A VM, resource group, subscription, workspace |
| **Condition** | CPU > 80% for 5 minutes; KQL result > 0 |
| **Action group** | Email ops, Teams webhook, runbook |
| **Severity** | 0 Critical … 4 Verbose |
| **Frequency / window** | Evaluate every 1 min over 5 min |
| **State** | Enabled/disabled, fired/resolved |

## 2. Alert types

| Type | Signal | Latency | Requires workspace |
|---|---|---|---|
| **Metric alert** | Platform/custom metric | Near real-time (1 min) | No |
| **Log search alert** | KQL query result | Minutes (ingestion lag) | **Yes** |
| **Activity log alert** | Control-plane event | Near real-time | No |
| **Resource health alert** | Azure resource health | Event-driven | No |
| **Smart detection** | Application anomalies | Minutes | App Insights |
| **Prometheus alerts** | Managed Prometheus metrics | Near real-time | Azure Monitor workspace |

### Metric alerts

- **Static threshold**: `Percentage CPU > 80`.
- **Dynamic threshold**: learns the normal pattern and alerts on anomalies (seasonality-aware).
- **Dimensions**: split by `Computer`, `StatusCode`, etc.
- **Aggregation**: avg, min, max, sum, count.
- Multiple conditions per rule (metric alert v2).

```bash
az monitor metrics alert create \
  --name alert-vm-cpu \
  --resource-group rg-shop-prod \
  --scopes <vm-id> \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --severity 2 \
  --action <action-group-id> \
  --description "CPU above 80% for 5 minutes"
```

### Log search alerts

- Run a KQL query on a schedule.
- Measure: **number of rows** or a numeric column.
- Threshold: `> 0`, `> 5`, etc.
- Dimensions: split by a column (e.g. `Computer`).
- **Number of violations** to reduce noise.
- **Mute actions** after firing (stateful).

```bash
az monitor scheduled-query create \
  --name alert-failed-logons \
  --resource-group rg-shop-prod \
  --scopes <workspace-id> \
  --condition "count 'query' > 10" \
  --condition-query query='SecurityEvent | where EventID == 4625' \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 1 \
  --action-groups <action-group-id>
```

> The CLI syntax for log alerts is awkward and has changed across extension versions. If the command above errors, configure the same rule in **Monitor → Alerts → Create → Log search** — the portal exposes the same fields (query, measure, threshold, frequency, window, dimensions).

### Activity log alerts

Trigger on control-plane events:

- Resource group deleted.
- Role assignment changed.
- Policy assignment changed.
- Service health incident.
- Autoscale event.

No workspace needed. Configure event category, operation, level, status and scope.

### Resource health alerts

Notify when Azure reports a resource as unavailable/degraded (platform issue, not app issue).

## 3. Severity

| Severity | Meaning | Typical use |
|---|---|---|
| **0** | Critical | Outage, data loss |
| **1** | Error | Major function broken |
| **2** | Warning | Degradation, threshold breach |
| **3** | Informational | Notable event |
| **4** | Verbose | Debug/trace |

Severity **0 is the highest**. Alerts can be filtered/routed by severity.

## 4. Action groups

An action group is a reusable list of notifications and actions.

| Action | Example |
|---|---|
| **Email** | `ops@contoso.com` |
| **SMS** | On-call phone |
| **Voice** | Critical escalation |
| **Push** | Azure mobile app |
| **Webhook** | Teams/Slack/PagerDuty |
| **Logic App** | Approval/ticket workflow |
| **Azure Function** | Custom remediation |
| **Automation Runbook** | Restart/scale |
| **Event Hub** | Stream to SIEM |
| **ITSM** | ServiceNow connector |

The **Email Azure Resource Manager Role** action notifies **user members** of the selected Azure role at the alert scope, including users who inherit the role through a group. It does not email a group object or a service principal (dump Q340).

```bash
az monitor action-group create \
  --name ag-ops \
  --resource-group rg-shop-prod \
  --short-name ops \
  --action email ops ops@contoso.com
```

> [!tip] Expert corner — common alert schema
> Enable the **common alert schema** on webhooks/Logic Apps so all alerts share a consistent JSON shape (`essentials`, `alertContext`, `customProperties`). It makes integrations reusable across metric, log and activity alerts.

## 5. Alert processing rules

Used to **suppress** or **reroute** notifications without editing every alert rule.

Examples:

- Suppress all alerts during a planned maintenance window.
- Route severity 0 to the on-call rotation, severity 2 to a Teams channel.
- Add an action group to all alerts in a subscription.

| Setting | Meaning |
|---|---|
| **Scope** | Subscription/RG/resource |
| **Filter** | Alert rule, severity, signal type, monitor service |
| **Schedule** | Always, once, recurring |
| **Action** | Suppress or apply an action group |

> [!warning] Processing rules do not stop evaluation
> They suppress **notifications/actions**. The alert still fires and is recorded. To stop evaluation, disable the alert rule.

## 6. Alert states

| State | Meaning |
|---|---|
| **Fired** | Condition met |
| **Resolved** | Condition no longer met (metric/log) |
| **New** | Not yet acknowledged |
| **Acknowledged** | Someone is working on it |
| **Closed** | Resolved/ignored |

State is per alert instance; use the Azure Monitor **Alerts** blade to triage.

There are two different state models: the **monitor condition** is `Fired` or `Resolved`; the **alert instance** has a user-managed lifecycle (`New`, `Acknowledged`, `Closed`). Suppressing notifications with a processing rule does not change either state. Action groups also enforce notification rate limits (for example email), so a burst of alerts may be throttled even when the rules all fired (dump Q016/Q332).

## 7. Designing alerts that don't cause fatigue

1. Alert on **symptoms users feel** (errors, latency, availability), not every metric.
2. Use **dynamic thresholds** for seasonal workloads.
3. Set **window > frequency** to avoid flapping.
4. Use **dimensions** to alert per instance, not on the aggregate.
5. Route by severity; page only for actionable criticals.
6. Suppress during maintenance with processing rules.
7. Link each alert to a **runbook** or dashboard.
8. Review alert volume monthly; delete noisy rules.

## Exam traps

| Trap | Reality |
|---|---|
| "Log alerts work without a workspace." | They require Log Analytics. |
| "Activity log alerts require a workspace." | No. |
| "Metric alerts are instant." | Near real-time, typically 1-minute granularity. |
| "Severity 4 is the most severe." | 0 is the most severe. |
| "Alert processing rules disable alerts." | They suppress/reroute actions; evaluation continues. |
| "An action group belongs to one alert rule." | It is reusable across many rules. |
| "Dynamic thresholds need no baseline." | They learn a baseline; allow time and enough data. |
| "Resource health alerts fire on app errors." | They reflect Azure platform/resource health, not app logic. |

## Exercises

### Exercise 1 — CPU alert
Alert when a VM's CPU exceeds 85% for 10 minutes, evaluated every 2 minutes, notify ops by email.

> [!success]- Solution
> Create a **metric alert** on the VM with condition `avg Percentage CPU > 85`, window 10m, frequency 2m, severity 2, action group `ag-ops` (email). Test by stressing the VM (e.g. `stress-ng`) or use a low threshold temporarily. Consider a dynamic threshold if the workload is seasonal.

### Exercise 2 — Failed logons
Alert when more than 20 failed Windows logons occur in 15 minutes on any single computer.

> [!success]- Solution
> Create a **log search alert** on the workspace:
> ```kql
> SecurityEvent
> | where EventID == 4625
> | summarize Failed = count() by Computer
> | where Failed > 20
> ```
> Frequency 5m, window 15m, measure = rows, threshold > 0, dimensions = `Computer`, severity 1. Add an action group to email/Teams and link to a runbook for account lockout investigation.

### Exercise 3 — Maintenance suppression
A patching window runs every Saturday 02:00–04:00. Alerts flood the on-call channel. What do you configure?

> [!success]- Solution
> An **alert processing rule** scoped to the affected subscriptions/resource groups, scheduled weekly Saturday 02:00–04:00, action **Suppress**, with a filter for the relevant alert rules/severities. Do not disable the rules; you still want the alert history. For critical security alerts, exclude them from suppression.

### Exercise 4 — Action routing
Severity 0 must page the on-call engineer; severity 2 should go to a Teams channel; severity 3 should be logged only.

> [!success]- Solution
> Create separate **action groups** (`ag-critical` with SMS/voice/pager, `ag-warning` with Teams webhook, `ag-log` with no actions or an Event Hub). Attach the right group to each alert rule, or use **alert processing rules** to route by severity. Use the common alert schema for the webhook.

## References

- [Alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
- [Metric alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-metric-overview)
- [Log alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-unified-log)
- [Activity log alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/activity-log-alerts)
- [Action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
- [Alert processing rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-processing-rules)
- [Common alert schema](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-common-schema)
- [Alert best practices](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-best-practices)
