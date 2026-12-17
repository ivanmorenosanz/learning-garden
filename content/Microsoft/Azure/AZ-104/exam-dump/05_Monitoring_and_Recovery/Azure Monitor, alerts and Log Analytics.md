---
tags: [az-104, exam-dump]
domain: "05_Monitoring_and_Recovery"
topic: "Azure Monitor, alerts and Log Analytics"
questions: 32
entries: 29
qnums: [16, 37, 41, 68, 70, 73, 78, 80, 81, 142, 206, 214, 215, 223, 305, 318, 323, 332, 340, 401, 424, 426, 436, 441, 510, 532, 569, 580, 596]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Azure Monitor, alerts and Log Analytics

**29 questions** · Dump Q16–Q596 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Current-service caveats: Q073, Q214, Q215, Q223
> These older items involve DCE-for-IIS, MMA or LAD. The in-place notes preserve the dump-era key and explain the current AMA/DCR guidance.

---

## Q016 - alert user response states

You have an Azure subscription that contains the alerts shown in the following exhibit.

![[5_99764e9f-c708-4ab0-8110-df2448a3270a.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[6_d9a9ff2f-6c3b-41b4-95ec-9550a2bf6b0a.png]]

Exhibit summary: 4 alerts, all severity **4 – Verbose**, all with alert condition **Fired**. Two Alert2 instances have **User response = New** (fired 4/29/2022 2:09 PM); two Alert1 instances have **User response = Closed** (fired 4/29/2022 2:04 PM).

**Alert1: cannot be changed.** The User response lifecycle is **New → Acknowledged → Closed**, and **Closed is terminal** — an alert instance whose user response is Closed cannot be reopened or set to another state.
**Alert2: can be changed to Acknowledged or Closed.** An alert whose user response is **New** can be advanced by a user to **Acknowledged** or directly to **Closed**; both transitions are permitted from New.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview

---

## Q037 - AMPLS private link first

You have an Azure subscription. The subscription contains virtual machines that connect to a virtual network named VNet1.
You plan to configure Azure Monitor for VM Insights.
You need to ensure that all the virtual machines only communicate with Azure Monitor through VNet1.
What should you create first?

- **A.** a data collection rule (DCR)
- **B.** a Log Analytics workspace
- **C.** an Azure Monitor Private Link Scope (AMPLS)
- **D.** a private endpoint

**C.** an Azure Monitor Private Link Scope (AMPLS)
**Why:** The Azure Monitor Private Link Scope is the top-level object that defines which Azure Monitor resources (Log Analytics workspaces, and also Microsoft Entra-ish endpoints: DCEs) communicate through a private network. You create the **AMPLS first**, then map it to the Log Analytics workspace(s), and only then create the **private endpoint inside VNet1** and connect the VMs' network/DNS to it. With AMPLS + private endpoint + public network access disabled, the agents' ingestion and query traffic is forced through VNet1.

- **A.** A DCR configures *what* data the Azure Monitor agent collects and where it sends it; it doesn't define the private network path and is not the first object to create.
- **B.** The Log Analytics workspace already exists implicitly/needs to exist eventually, but the workspace alone doesn't restrict communication to VNet1 — the AMPLS is what scopes Azure Monitor into the private network (and you then attach the workspace to the AMPLS).
- **D.** A private endpoint is created *after* the AMPLS (an AMPLS can't exist without knowing its scoped resources; the endpoint connects the AMPLS to VNet1), so it is not the first step.

- https://learn.microsoft.com/en-us/azure/azure-monitor/logs/private-link-security
- https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-enable-overview

---

## Q041 - storage blob data contributor

You have an Azure subscription that contains the resources shown in the following table.

![[15_a977440a-bc25-4ab5-92e8-0603414cac76.png]]

You need to assign Workspace1 a role to allow read, write, and delete operations for the data stored in the containers of storage1.
Which role should you assign?

- **A.** Storage Account Contributor
- **B.** Contributor
- **C.** Storage Blob Data Contributor
- **D.** Reader and Data Access

**C.** Storage Blob Data Contributor
**Why:** Operations on blob *data* (reading, writing, deleting blobs inside containers) are data-plane operations and require a Storage Blob Data role at the scope of the storage account, container, or a broader scope. **Storage Blob Data Contributor** grants exactly read, write, and delete access to blob data and containers, and can be assigned to Workspace1's managed identity (Synapse workspaces have a system-assigned identity).

- **A.** Storage Account Contributor — a management-plane role; it manages the storage account (settings, keys, network rules) but grants **no data-plane access** to containers/blobs.
- **B.** Contributor — management-plane only; can manage the storage account resource but cannot read or write blob data.
- **D.** Reader and Data Access — provides read-only access to storage data (and hides account keys); it cannot write or delete blobs.

- https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access
- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles

---

## Q068 - stream analytics backlogged events

You have an Azure subscription that contains an Azure Stream Analytics job named Job1.
You need to monitor input events for Job1 to identify the number of events that were NOT processed.
Which metric should you use?

- **A.** Out-of-Order Events
- **B.** Output Events
- **C.** Late Input Events
- **D.** Backlogged Input Events

**D.** Backlogged Input Events
**Why:** The **Backlogged Input Events** metric counts input events that have been received by the job but are **backlogged — waiting and not yet processed**. A non-zero (or growing) value indicates the job cannot keep up with incoming volume; it is the direct measure of unprocessed input events.

- **A.** Out-of-Order Events counts events that arrived out of order relative to the arrival policy — they were still processed (possibly dropped per policy).
- **B.** Output Events counts events the job successfully **emitted** — the opposite of unprocessed events.
- **C.** Late Input Events counts events that arrived after the configured late-arrival tolerance window — a subset dropped as late, not the total backlog of unprocessed events.

- https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-monitoring

---

## Q070 - dcr windows event xpath

You have an Azure subscription. The subscription contains virtual machines that run Windows Server.
You have a data collection rule (DCR) named Rule1.
You plan to use the Azure Monitor Agent to collect events from Windows System event logs.
You only need to collect system events that have an ID of 1001.
Which type of query should you use for the data source in Rule1?

- **A.** SQL
- **B.** XPath
- **C.** KQL

**B.** XPath
**Why:** The **Windows event log data source** in a data collection rule filters events on the agent side using **XPath queries** — e.g. `System!*[System[(EventID=1001)]]` collects only System log events with ID 1001. The XPath expression is supplied in the DCR's `XPathQuery` field for the Windows Event Log data source.

- **A.** SQL has no role in DCR event filtering; it isn't a supported query type for agent data sources.
- **C.** KQL is used to query data already stored in Log Analytics / Azure Data Explorer, not to filter collection at the agent.

- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-collection-rule-azure-monitor-agent

---

## Q073 - iis logs data collection endpoint

You have an Azure subscription. The subscription contains 10 virtual machines that run Windows Server.
Each virtual machine hosts a website in IIS and has the Azure Monitor Agent installed.
You need to collect the IIS logs from each virtual machine and store them in a Log Analytics workspace.
What should you configure first?

- **A.** a data collection endpoint
- **B.** an Azure Monitor Private Link Scope (AMPLS)
- **C.** Diagnostic settings
- **D.** VM insights
- **E.** a private endpoint

**A.** a data collection endpoint
> [!warning] Current-service correction (24/11/2026)
> The dump keys **A (DCE)**, but the current DCE documentation says a DCE is required for **Private Link** and certain sources such as **Windows Firewall logs**; ordinary IIS-log collection through AMA uses a **DCR** and does not by itself require a DCE. For a current implementation, create/associate the DCR (and a DCE only if Private Link or the selected source requires it). Keep **A** only as the older exam key.

**Why (dump-era):** IIS logs are collected from guest machines by the **Azure Monitor Agent through a data collection rule (DCR)**, and the dump's source material treated the DCE as the first required object. The portal can auto-create a DCE when required; a DCR itself is not among the offered options, which makes DCE the intended "first" step in this question.

- **B.** AMPLS is a Private Link construct for isolating Azure Monitor traffic; it isn't needed for standard log collection.
- **C.** Diagnostic settings apply to **Azure platform resources** (platform logs/metrics), not to guest IIS logs on IaaS VMs.
- **D.** VM insights is a built-in monitoring solution for performance/dependency data, not the mechanism for collecting custom IIS logs.
- **E.** A private endpoint is a networking feature, unrelated to initiating log collection.

- https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-endpoint-overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-iis

---

## Q078 - sql database diagnostic destination

You have an Azure subscription that contains an Azure SQL database named DB1.
You plan to use Azure Monitor to monitor the performance of DB1. You must be able to run queries to analyze log data.
Which destination should you configure in the Diagnostic settings of DB1?

- **A.** Send to a Log Analytics workspace.
- **B.** Archive to a storage account.
- **C.** Stream to an Azure event hub.

**A.** Send to a Log Analytics workspace.
**Why:** Diagnostic settings route DB1's logs/metrics to a destination; only the **Log Analytics workspace** destination supports interactive **KQL queries** to analyze the collected log data. Storage accounts are for archival retention only, and event hubs are for streaming to external systems.

- **B.** Archiving to a storage account only persists the logs as blobs; you cannot run ad-hoc queries against them there.
- **C.** Streaming to an event hub forwards data to external consumers (SIEM, custom pipelines) — not a queryable analysis store.

- https://learn.microsoft.com/en-us/azure/azure-sql/database/metrics-diag-telemetry
- https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/platform-logs-overview

---

## Q080 - traffic analytics prerequisites resources

You have an Azure subscription that contains multiple virtual machines in the West US Azure region.
You need to use Traffic Analytics in Azure Network Watcher to monitor virtual machine traffic.
Which two resources should you create? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** a Log Analytics workspace
- **B.** an Azure Monitor workbook
- **C.** a storage account
- **D.** a Microsoft Sentinel workspace
- **E.** a Data Collection Rule (DCR) in Azure Monitor

**A.** a Log Analytics workspace — **C.** a storage account
**Why:** Traffic Analytics is built on **NSG flow logs**: each flow log requires a **storage account** destination where the raw flow logs are written, and Traffic Analytics processes them into a **Log Analytics workspace** for querying and visualization. Both resources must exist (and Traffic Analytics must be supported in the region) before enabling it on the NSGs.

- **B.** An Azure Monitor workbook is a visualization layer — optional and not part of the Traffic Analytics data pipeline.
- **D.** A Microsoft Sentinel workspace is a SIEM built on Log Analytics; Traffic Analytics needs a plain Log Analytics workspace, not Sentinel.
- **E.** NSG flow logs / Traffic Analytics don't use Data Collection Rules — they are configured directly on the NSG's flow-log resource.

- https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics
- https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-nsg-flow-logging-overview

---

## Q081 - monitor-alert-action-group

You have an Azure subscription that contains a virtual machine named VM1.
You plan to deploy an Azure Monitor alert rule that will trigger an alert when CPU usage on VM1 exceeds 80 percent.
You need to ensure that the alert rule sends an email message to two users named User1 and User2.
What should you create for Azure Monitor?

- **A.** an action group
- **B.** a mail-enabled security group
- **C.** a distribution group
- **D.** a Microsoft 365 group

**A.** an action group
**Why:** In Azure Monitor, every alert rule fires an *action group* when its condition is met. An action group defines the notifications and actions to take — including **Email/SMS/Push/Voice** notifications to specific recipients (such as User1 and User2) and webhooks, Logic Apps, Azure Functions, or ITSM actions. The alert rule references the action group, so creating one action group with two **Email** entries (one per user) satisfies the requirement.

- **B.** A mail-enabled security group is a Microsoft 365/Exchange object for messaging permissions, not something Azure Monitor consumes; Azure Monitor sends to explicit email addresses or webhooks, not group mailboxes.
- **C.** A distribution group is an Exchange recipient object for sending mail to groups of people — Azure Monitor alerts cannot be pointed at it as a notification target.
- **D.** A Microsoft 365 group is a collaboration/identity object (Teams/SharePoint); Azure Monitor has no integration that emails a M365 group directly from an alert rule.

- [Create and manage action groups — Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Azure Monitor alerts overview](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-overview)

---

## Q142 - sas-expiry-upper-limit-warning

You have an Azure subscription that contains a storage account named storage1. The storage account contains a blob that stores images.
Client access to storage1 is granted by using a shared access signature (SAS).
You need to ensure that users receive a warning message when they generate a SAS that exceeds a seven-day time period.
What should you do for storage1?

- **A.** Enable a read-only lock.
- **B.** Configure an alert rule.
- **C.** Add a lifecycle management rule.
- **D.** Set Allow recommended upper limit for shared access signature (SAS) expiry interval to Enabled.

**D.** Set Allow recommended upper limit for shared access signature (SAS) expiry interval to Enabled.
**Why:** On the storage account's Configuration page, enabling the **SAS expiration policy** setting (*Allow recommended upper limit for SAS expiry interval*) and setting the upper limit (e.g., 7 days) makes the portal **show a warning to anyone generating a SAS whose validity interval exceeds the recommended upper limit**, along with the recommended maximum. With the default *Log* action the SAS still works but is flagged (SasExpiryStatus); with *Block*, out-of-policy SAS tokens are denied outright.

- **A.** A read-only (CanNotDelete/ReadOnly) resource lock prevents changes to the account — it doesn't influence SAS generation.
- **B.** An alert rule fires on metrics/log conditions in Azure Monitor; it cannot produce a warning at SAS-generation time.
- **C.** Lifecycle management rules move or delete blobs based on age — unrelated to SAS lifetimes.

- [Configure an expiration policy for shared access signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/sas-expiration-policy)
- [Grant limited access to Azure Storage resources using SAS](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)

---

## Q206 - advisor-underutilized-vms

You have an Azure subscription.

You have 100 Azure virtual machines.

You need to quickly identify underutilized virtual machines that can have their service tier changed to a less expensive offering.

Which blade should you use?

- **A.** Monitor
- **B.** Advisor
- **C.** Metrics
- **D.** Customer insights

**B.** Advisor

**Why:** Azure Advisor analyzes your resource configuration and usage telemetry and produces personalized **Cost recommendations**, including "right-size underutilized virtual machines" — it explicitly tells you which VMs have low CPU/network utilization and can be shut down, resized, or moved to a cheaper tier. It is designed exactly for this triage across a large set of VMs.

- **A.** Monitor — Azure Monitor collects metrics/logs, but you would have to build your own queries/alerts; it does not generate right-sizing recommendations out of the box.
- **C.** Metrics — a metrics view is per-resource time-series data; it does not rank or recommend which VMs to downsize.
- **D.** Customer insights — not an Azure virtual machine optimization blade (Azure Advisor is the recommendation engine).

- https://learn.microsoft.com/en-us/azure/advisor/advisor-overview
- https://learn.microsoft.com/en-us/azure/advisor/advisor-cost-recommendations

---

## Q214 - log-analytics-alert-mma

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure virtual machine named VM1 that runs Windows Server 2016.

You need to create an alert in Azure when more than two error events are logged to the System event log on VM1 within an hour.

Solution: You create an Azure Log Analytics workspace and configure the data settings. You install the Microsoft Monitoring Agent on VM1. You create an alert in Azure Monitor and specify the Log Analytics workspace as the source.

Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

> [!warning] Legacy-agent question
> **A** is the dump-era answer. The Log Analytics agent (MMA/OMS) retired on **31 August 2024**, so this is not a valid new design. Current implementation: **AMA + DCR** collecting the System event channel into Log Analytics, then a log-search alert. If a current exam option says MMA, treat it as retired.

**Why (dump-era):** The workspace collects data, the Microsoft Monitoring Agent sends Windows System events, and a workspace-based log alert counts Error rows over the one-hour window. All required links exist in that legacy architecture.

- **B.** No — incorrect: with the workspace, its data settings, the agent connected to it, and the workspace-based alert rule, event data flows and the alert works.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview

---

## Q215 - log-analytics-alert-mma-extension

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure virtual machine named VM1 that runs Windows Server 2016.

You need to create an alert in Azure when more than two error events are logged to the System event log on VM1 within an hour.

Solution: You create an Azure Log Analytics workspace and configure the data settings. You add the Microsoft Monitoring Agent VM extension to VM1. You create an alert in Azure Monitor and specify the Log Analytics workspace as the source.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why (dump-era):** The series distinguishes a manually installed and configured MMA from merely adding the extension; without verified System-event ingestion, the workspace alert has no data to count.

> [!warning] Current answer and rationale
> MMA is retired, so **No** remains the practical answer for a new design, but not because of the manual-versus-extension distinction. Use **Azure Monitor Agent + DCR**, verify `Event` ingestion, then create the log-search alert. The old MMA extension could connect to a workspace; the dump's historical rationale was narrower than the service reality.

- **A.** Yes — the dump's key (and most-voted community answer) marks the extension-only solution as not meeting the goal in this series.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview

---

## Q223 - linux-vm-lad

You have an Azure subscription named Subscription1.

You deploy a Linux virtual machine named VM1 to Subscription1.

You need to monitor the metrics and the logs of VM1.

What should you use?

- **A.** Azure HDInsight
- **B.** Linux Diagnostic Extension (LAD) 3.0
- **C.** the AzurePerformanceDiagnostics extension
- **D.** Azure Analysis Services

**B.** Linux Diagnostic Extension (LAD) 3.0

> [!warning] Retired option
> **B** is the dump-era key. WAD/LAD retired on **31 March 2026**. For a current Linux VM, use **Azure Monitor Agent + DCR** for metrics/logs and VM insights for guest health. Do not propose LAD for a new deployment.

**Why (dump-era):** LAD 3.0 collected Linux system metrics and syslog and could send them to storage/monitoring destinations. It was purpose-built for that older diagnostics path.

- **A.** Azure HDInsight — a managed Hadoop/Spark analytics service for big data; unrelated to monitoring a single Linux VM.
- **C.** AzurePerformanceDiagnostics extension — a Windows-targeted performance troubleshooting tool used to collect perf data for support cases; it is not the metrics/logs collection mechanism for Linux VMs.
- **D.** Azure Analysis Services — an enterprise BI/semantic modeling service; not a VM monitoring tool.

- https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/diagnostics-linux

---

## Q305 - alert-rules-action-groups

You have an Azure subscription that contains an Azure Storage account named storage1 and the users shown in the following table.

![[217_58d39ea2-f835-475a-a3ec-f11932d84ea2.png]]

| Name | Member of |
|---|---|
| User1 | Group1 |
| User2 | Group2 |
| User3 | Group1 |

You plan to monitor storage1 and to configure email notifications for the signals shown in the following table.

![[218_15354639-ad10-4277-8ec3-59cb80c90a0b.png]]

| Name | Type | Users to notify |
|---|---|---|
| Ingress | Metric | User1 and User3 only |
| Egress | Metric | User1 only |
| Delete storage account | Activity log | User1, User2, and User3 |
| Restore blob ranges | Activity log | User1 and User3 only |

You need to identify the minimum number of alert rules and action groups required for the planned monitoring.
How many alert rules and action groups should you identify?

- **Alert rules = 4.** Each alert rule evaluates **one signal**: two metric alerts (Ingress, Egress) and two activity-log alerts (Delete storage account, Restore blob ranges). One rule per signal is the minimum — 4 rules.
- **Action groups = 3.** Every alert rule needs exactly one action group, but action groups can be **reused across rules**. The minimum is set by the distinct notification recipient sets: {User1, User3} (Ingress + Restore blob ranges), {User1} (Egress), and {User1, User2, User3} (Delete storage account) — three different sets, so **3 action groups**. You can't merge them: sharing the Egress alert's group with any other would notify User3 too, violating "User1 only."

- **Fewer than 4 alert rules** is impossible: a single rule fires on a single signal, and there are 4 distinct signals (2 metrics + 2 activity-log categories).
- **Fewer than 3 action groups** would deliver the wrong recipients for at least one alert; **4 or more** wastes action groups since the {User1, User3} group can be shared by two alerts.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview
- https://learn.microsoft.com/en-us/azure/storage/common/monitor-storage

---

## Q318 - event-log-alert

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure virtual machine named VM1 that runs Windows Server 2016.
You need to create an alert in Azure when more than two error events are logged to the System event log on VM1 within an hour.
**Solution:** You create an event subscription on VM1. You create an alert in Azure Monitor and specify VM1 as the source.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Windows event log entries are not Azure Monitor platform metrics — they live on the VM and must first be **collected into a Log Analytics workspace** (via the Log Analytics agent or Azure Monitor Agent data-collection rules). The correct solution is to configure log collection for the **System event log**, then create a **scheduled query (log) alert rule** that counts error events over a 1-hour window and fires when the count exceeds two. An **Event Grid event subscription on VM1** does nothing here — Event Grid doesn't capture Windows event logs — and you can't create a metric alert directly against guest event logs.

- **A.** Event subscriptions + a "VM1 as source" alert cannot evaluate Windows event log content; the events never reach Azure Monitor, so the alert would never fire on the required condition.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log
- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-sources-windows-events
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview

---

## Q323 - alert-rule-log-analytics-target

You have an Azure virtual machine named VM1.
Azure collects events from VM1.
You are creating an alert rule in Azure Monitor to notify an administrator when an error is logged in the System event log of VM1.
Which target resource should you monitor in the alert rule?

- **A.** virtual machine extension
- **B.** virtual machine
- **C.** metric alert
- **D.** Azure Log Analytics workspace

**D.** Azure Log Analytics workspace
**Why:** Windows event log data collected from VM1 by Azure Monitor is stored in a **Log Analytics workspace** as log data (the `Event` table). A log alert rule queries Log Analytics (KQL) on a schedule and fires when results match the criteria — so the alert rule's target (scope) is the **Log Analytics workspace**, not the VM. Metrics alerts monitor numeric metrics, and the VM/extension are collection components, not where the events are stored.

- **A.** The virtual machine extension (e.g., the Log Analytics/Monitor agent) collects the events, but the collected data lands in the workspace — the extension is not what you monitor.
- **B.** The virtual machine is the data *source*; event data is forwarded to the workspace, and the alert must be scoped to where the data is queried.
- **C.** A metric alert evaluates numeric platform metrics — event-log entries are log data, not metrics.

- [Log alerts in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types#log-alerts)
- [Overview of Log Analytics in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)
- [Azure Monitor alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

---

## Q332 - alert-email-sms-rate-limit

You have an Azure subscription named Subscription1.
In Subscription1, you create an alert rule named Alert1.
The Alert1 action group is configured as shown in the following exhibit.
*(Exhibit — action group with an Email action (admin@contoso.com) and an SMS action (+1 555 0100 100) — not included in this export)*
Alert1 alert criteria triggered every minute.
Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[246_3f769c8d-aa1f-4480-b78d-6cf6d34bea2a.png]]
*(Answer area exhibit — two dropdowns with choices 0, 4, 6, 12, 60)*

**Box 1 — The number of email messages that Alert1 will send in an hour is ___**
| Choices | Correct |
|---|---|
| 0 | |
| 4 | |
| 6 | |
| 12 | |
| **60** | ✅ |

**Box 2 — The number of SMS messages that Alert2 will send in an hour is ___**
| Choices | Correct |
|---|---|
| 0 | |
| 4 | |
| 6 | |
| **12** | ✅ |
| 60 | |

**Box 1 = 60. Box 2 = 12.**
**Why:**
- **Box 1:** The alert criteria fire every minute → 60 firings per hour. Email notifications are rate limited only at **no more than 100 emails per hour** per recipient, so all 60 emails are delivered — **60**.
- **Box 2:** SMS is rate limited to **no more than 1 SMS every 5 minutes** to a particular phone number. With alerts firing every minute, the rate limiter allows only one SMS per 5-minute window → 60 / 5 = **12** SMS per hour.

- [Rate limiting for voice calls, SMS messages, and emails](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-rate-limiting)
- [Create and manage action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)

---

## Q340 - arm-role-email-notification

You have an Azure subscription that contains the identities shown in the following table.
*(Exhibit — User1 (user), User2 (user, member of Group1), Principal1 (service principal), Principal2 (service principal, member of Group1), Group1 (group) — not included in this export)*
User1, Principal1, and Group1 are assigned the Monitoring Reader role.
An action group named AG1 has the Email Azure Resource Manager Role notification type and is configured to email the Monitoring Reader role.
You create an alert rule named Alert1 that uses AG1.
You need to identify who will receive an email notification when Alert1 is triggered.
Who should you identify?

- **A.** User1 and Principal1 only
- **B.** User1, User2, Principal1, and Principal2
- **C.** User1 only
- **D.** User1 and User2 only

**D.** User1 and User2 only
**Why:** The **Email Azure Resource Manager Role** action emails **user members** of the selected role at the alert scope. It does not send mail to a group object or service principal as an identity, but it does resolve user members of a group that holds the role. User1 holds Monitoring Reader directly; User2 receives it through Group1. Principal1 and Principal2 are service principals and are excluded, so exactly User1 and User2 are notified.

- **A.** Principal1 has Monitoring Reader but is a service principal — the Email ARM Role action does not email service principals.
- **B.** Includes both service principals, which are explicitly unsupported by this action type.
- **C.** Omits User2, who receives the mail as a user-type member of Group1 holding Monitoring Reader.

- [Create and manage action groups (Email Azure Resource Manager Role)](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
- [Azure Monitor alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)

---

## Q401 - azure-monitor-infrastructure-metrics

You administer a solution in Azure that is currently having performance issues.
You need to find the cause of the performance issues pertaining to metrics on the Azure infrastructure.
Which of the following is the tool you should use?

- **A.** Azure Traffic Analytics
- **B.** Azure Monitor
- **C.** Azure Activity Log
- **D.** Azure Advisor

**B.** Azure Monitor
**Why:** Azure Monitor is the centralized platform that collects **platform metrics** from every Azure resource (VMs, network interfaces, storage, gateways, etc.). Metrics describe the health and performance of the *infrastructure itself* (CPU, disk IOPS, latency, connection counts) and Metrics Explorer / metric alerts let you correlate them to find the root cause of performance degradation. It is the only option here that collects and exposes infrastructure *metrics* for diagnosis.

- **A. Azure Traffic Analytics** — analyzes NSG flow logs to visualize traffic patterns between VMs, ports, and geographies. It is network-flow oriented, not a general metrics diagnostic tool.
- **C. Azure Activity Log** — an audit trail of *control-plane* operations (who created/deleted/modified resources and settings). It does not record runtime performance metrics.
- **D. Azure Advisor** — delivers proactive configuration *recommendations* (cost, reliability, performance best practices); it does not let you investigate live metric data for a specific incident.

- https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/data-platform

---

## Q424 - system-log-alert-log-analytics

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure virtual machine named VM1 that runs Windows Server 2016.
You need to create an alert in Azure when more than two error events are logged to the System event log on VM1 within an hour.
**Solution:** You create an Azure Log Analytics workspace and configure the Agent configuration settings. You install the Microsoft Monitoring Agent on VM1. You create an alert in Azure Monitor and specify the Log Analytics workspace as the source.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** The Microsoft Monitoring Agent (Log Analytics agent) installed on VM1 streams the Windows **System event log** into the Log Analytics workspace (enabled via the workspace's *Agent configuration* → Windows event logs). Once the data flows, an **Azure Monitor log alert** (scheduled query rule) with the workspace as its scope can evaluate a query such as:

```kql
Event
| where EventLog == "System" and EventLevelName == "Error"
| summarize count() by bin(TimeGenerated, 1h)
```

and fire when the count exceeds 2 within a 1-hour window. This pipeline collects the events in Azure and evaluates the threshold — it meets the goal.

- **B. No** — the described architecture is a valid one for log-based alerting; the rejected alternatives in this series route data to a storage account, which Azure Monitor alerts cannot query. (Some dumps debate the "alert source" wording, but the community and dump key treat this solution as meeting the goal.)

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log
- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/log-analytics-agent

---

## Q426 - kql-search-error-events

You have an Azure subscription named Subscription1 that contains an Azure Log Analytics workspace named Workspace1.
You need to view the error events from a table named Event.
Which query should you run in Workspace1?

- **A.** `Get-Event Event | where {$_.EventType == "error"}`
- **B.** `search in (Event) "error"`
- **C.** `select * from Event where EventType == "error"`
- **D.** `search in (Event) * | where EventType -eq "error"`

**B.** `search in (Event) "error"`
**Why:** Log Analytics queries are written in **Kusto Query Language (KQL)**. The `search` operator with an `in (<table>)` clause restricts the search to the specified table — `search in (Event) "error"` scans the **Event** table for the term "error" and returns the matching rows. It is the only syntactically valid KQL among the choices.

- **A.** `Get-Event` is a **PowerShell** cmdlet (with PowerShell's `where { }` syntax) — invalid in Log Analytics.
- **C.** `select * from ... where` is **SQL** syntax, not KQL.
- **D.** `search in (Event) *` is not valid Kusto search syntax (no wildcard-all term is permitted like this), and the `-eq` comparison with the pipe combination is malformed for the search operator.

> [!info]- Also appears as **Q501** with reordered options — its marked answer **A** = same option.

> [!info]- Also appears as **Q513** with reordered options — its marked answer **B** = "Event | search "error"".

> [!info]- Also appears as **Q550** with reordered options — its marked answer **B** = "Event | search "error"".

- https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/searchoperator
- https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/index

---

## Q436 - system-log-alert-storage-account

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure virtual machine named VM1 that runs Windows Server 2016.
You need to create an alert in Azure when more than two error events are logged to the System event log on VM1 within an hour.
**Solution:** You create an Azure storage account and configure shared access signatures (SASs). You install the Microsoft Monitoring Agent on VM1. You create an alert in Azure Monitor and specify the storage account as the source.
Does that meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Event-log data from the Microsoft Monitoring Agent flows into a **Log Analytics workspace**, not into a blob storage account — and Azure Monitor alert rules cannot take a storage account as a queryable event source. Storage accounts (even with SAS) don't provide the query engine that log alerts need to evaluate "more than two error events within an hour". The solution that meets the goal is a **Log Analytics workspace + the agent's event-log configuration + a log alert on the workspace** (see Q424).

- **A. Yes** — there is no "storage account as source" alert type in Azure Monitor for event logs; the events would never be evaluated for the threshold, so no alert can fire.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log
- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/log-analytics-agent
- https://learn.microsoft.com/en-us/azure/azure-monitor/overview

---

## Q441 - inspect-vm-traffic-metrics

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You manage a virtual network named VNet1 that is hosted in the West US Azure region.
VNet1 hosts two virtual machines named VM1 and VM2 that run Windows Server.
You need to inspect all the network traffic from VM1 to VM2 for a period of three hours.

Solution: From Azure Monitor, you create a metric on Network In and Network Out.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Azure Monitor platform metrics such as Network In and Network Out are **aggregate counters** — they report total bytes in/out sampled at regular intervals. They cannot show individual packets, sessions, or connection attempts, so they do not let you *inspect* the actual traffic between VM1 and VM2. To inspect all traffic for a defined period you must use **Network Watcher packet capture** (full packet capture, up to 3 hours per capture session) or **NSG flow logs** (a record of all allowed/denied flows to and from the NIC).

- **A.** Network In/Out metrics are only aggregate byte counts with no per-packet or per-connection detail — they cannot be used to inspect traffic content or flows.

- [Network Watcher packet capture overview](https://learn.microsoft.com/en-us/azure/network-watcher/packet-capture-overview)
- [Network Watcher monitoring overview](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-monitoring-overview)

---

## Q510 - kql-azureactivity-project-columns

You have an Azure subscription that has diagnostic logging enabled and is configured to send logs to a Log Analytics workspace.

You are investigating a service outage.

You need to view the event time, the event name, and the affected resources.

How should you complete the query? To answer, select the appropriate options in the answer area.

![[536_c8ba5cc9-a718-4031-8c1a-9a230b1dbdcf.png]]

Completed query (cleaned):

```kusto
[Box 1]
| where TimeGenerated > datetime(10-01-2020) and TimeGenerated < datetime(10-07-2020)
| where Level == 'Critical'
[Box 2] TimeGenerated, OperationNameValue, _ResourceId
```

Two drop-down menus (answer area):

**Box 1 (table name):**
- AzureActivity ✅
- Heartbeat
- NetworkMonitoring
- Perf

**Box 2 (pipeline operator before the column list):**
- `| extend`
- `| join`
- `| print`
- `| project` ✅

**Box 1: AzureActivity — Box 2: | project.**

**Why:** Activity log data ingested into Log Analytics lives in the **AzureActivity** table, which records subscription-level/management events with the fields needed here: `TimeGenerated` (event time), `OperationNameValue` (event name), and `_ResourceId` (affected resources). The `**| project**` operator then selects exactly those columns — the standard KQL way to limit output to a subset of columns.

- **Heartbeat:** VM/agent liveness records — no activity-log event data.
- **NetworkMonitoring:** network probe/monitoring data, not Azure management events.
- **Perf:** performance counters collected from monitored VMs; a service-outage activity-log investigation doesn't query it.
- **Box 2 `| extend`:** creates new computed columns, doesn't restrict output.
- **Box 2 `| join`:** merges two tables on a key — irrelevant here.
- **Box 2 `| print`:** outputs a single scalar row, discarding table records.

- [Azure Monitor activity log — schema and usage](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log)
- [Overview of log queries in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-query-overview)

---

## Q532 - centrally-monitor-activity

You have an Azure Active Directory (Azure AD) tenant that is linked to 10 Azure subscriptions.

You need to centrally monitor user activity across all the subscriptions.

What should you use?

- **A.** Azure Application Insights Profiler
- **B.** access reviews
- **C.** Activity log filters
- **D.** a Log Analytics workspace

**D.** a Log Analytics workspace

**Why:** Every subscription writes control-plane user activity to its **Azure Activity log**. By configuring diagnostic settings to send each subscription's activity log entries into a single **Log Analytics workspace**, all entries land in the `AzureActivity` table of one workspace, where they can be queried with KQL and monitored centrally across all 10 subscriptions. This is the standard pattern for consolidated activity monitoring.

- **A.** Application Insights Profiler captures application performance profiles (code-level traces) for apps — not user/administrative activity across subscriptions.
- **B.** Access reviews periodically re-certify access to groups, apps, and roles (governance attestation); they do not collect or centralize activity events.
- **C.** Activity log filters only narrow the activity log view **within one subscription** in the portal; they provide no cross-subscription consolidation.

- [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log)
- [Log Analytics workspace overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-workspace-overview)

---

## Q569 - activity-log-alert-processing-rule

You have an Azure subscription named Sub1 that contains the resources shown in the following table.

![[358_e3077417-6105-4c7e-8879-a1c026c545da.png]]

| Name | Description |
|---|---|
| RG1 | Resource group |
| Action1 | Action group that sends an email message to admin1@contoso.com |

Sub1 contains the following alert rule:
- **Name:** Alert1 · **Scope:** All resource groups in Sub1 · **Include all future resources** · **Condition:** All administrative operations · **Actions:** Action1

Sub1 contains the following alert processing rule:
- **Name:** Rule1 · **Scope:** Sub1 · **Rule type:** Suppress notifications · **Apply the rule:** On a specific time · **Start:** August 10, 2022 · **End:** August 13, 2022

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Yes, No, Yes.**
**Why:**
- **Statement 1: Yes.** An alert *processing* rule only suppresses or filters **notifications**; it never hides or disables the alert rule itself. Alert1 keeps firing for administrative operations (a resource group creation is `Microsoft.Resources/subscriptions/resourceGroups/write`) and remains listed in the Azure portal during the suppression window.
- **Statement 2: No.** August 12 falls inside Rule1's scheduled window (Aug 10–13) and Rule1's scope is the whole subscription, so notifications are **suppressed** — no email goes to admin1@contoso.com.
- **Statement 3: Yes.** Assigning a tag is a control-plane write (`Microsoft.Resources/tags/write`) — an administrative operation. Alert1 scopes to all resource groups including future resources, so it fires; August 15 is outside the suppression window, so Action1 sends the email.

- **Statement 1 "No"** — confuses suppression of notifications with removal of the alert rule; the processing rule doesn't change Alert1's visibility or existence.
- **Statement 2 "Yes"** — ignores that the activity occurs within the Aug 10–13 suppression window covering all of Sub1.
- **Statement 3 "No"** — tag assignments are administrative operations on a resource in scope, and the date is after the suppression window ends.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/activity-log-alerts
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-processing-rules
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview

---

## Q580 - activity-log-alert-scopes

You have an Azure subscription that is linked to an Azure AD tenant. The tenant contains two users named User1 and User2.
The subscription contains the resources shown in the following table.

![[365_fc19f993-82f5-42bb-8262-5488a8416f1b.png]]

| Name | Type | Description |
|---|---|---|
| RG1 | Resource group | None |
| VM1 | Virtual machine | Created in RG1 |

The subscription contains the alert rules shown in the following table.

![[366_a1d05cab-5045-4db0-bcf9-1c528692b14b.png]]

| Name | Scope | Condition |
|---|---|---|
| Alert1 | RG1 | All Administrative operations |
| Alert2 | VM1 | All Administrative operations |

The users perform the following actions:
- User1 creates a new virtual disk and attaches the disk to VM1
- User2 creates a new resource tag and assigns the tag to RG1 and VM1

Which alert rules are triggered by each user? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (two drop-downs, identical choices):

![[564_191aad3b-d9cc-4a73-9d97-a10b04d42e27.png]]

| Option | Box User1 | Box User2 |
|---|---|---|
| No alert is triggered | | |
| Only Alert1 is triggered | | |
| **Only Alert2 is triggered** | ✅ | |
| **Alert1 and Alert2 are triggered** | | ✅ |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**User1: Only Alert2 is triggered.** Creating a disk and attaching it to VM1 are administrative operations whose evaluated target is the operation performed against **VM1** — within the scope of Alert2. Per the exam's expected reading, no operation is performed *on RG1 itself* (the disk's creation location is not RG1 per the question's framing), so Alert1 (scoped to RG1) is not triggered.
**User2: Alert1 and Alert2 are triggered.** Assigning a tag to **RG1** is an administrative write (`Microsoft.Resources/tags/write`) on RG1 → fires **Alert1**; assigning the tag to **VM1** is an administrative write on VM1 → fires **Alert2**.

- **User1 — "No alert is triggered"** — attaching the disk is a write operation on VM1, so Alert2 definitely fires.
- **User1 — "Only Alert1 is triggered" / "Alert1 and Alert2 are triggered"** — the question frames User1's actions around the disk and the VM, not RG1; the exam treats only the VM-scoped rule as firing.
- **User2 — "Only Alert1 is triggered"** — the tag write on VM1 also matches Alert2's VM1 scope.
- **User2 — "Only Alert2 is triggered"** — the tag write on RG1 matches Alert1's resource-group scope.
- **User2 — "No alert is triggered"** — tag assignments are administrative operations and match both scopes.

- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/activity-log-alerts
- https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview

---

## Q596 - azure-monitor-agent-multi-workspace

You have an Azure subscription that contains two Log Analytics workspaces named Workspace1 and Workspace2 and 100 virtual machines that run Windows Server.
You need to collect performance data and events from the virtual machines. The solution must meet the following requirements:
- Logs must be sent to Workspace1 and Workspace2.
- All Windows events must be captured.
- All security events must be captured.
What should you install and configure on each virtual machine?

- **A.** the Azure Monitor agent
- **B.** the Windows Azure diagnostics extension (WAD)
- **C.** the Windows VM agent

**A. the Azure Monitor agent**
**Why:** The **Azure Monitor agent (AMA)** uses **Data Collection Rules (DCRs)** that can deliver the same collected data to **multiple Log Analytics workspaces** simultaneously, and a DCR's Windows event log data source can capture **all event levels** including the **Security event log** (every event). WAD supports only a single destination workspace per configuration, so it cannot satisfy the dual-workspace requirement.

- **B. Windows Azure diagnostics extension (WAD)** — legacy diagnostics; data goes to one Log Analytics workspace (or storage/event hub) per configuration, and multi-workspace delivery/security-event completeness require reconfiguring each workspace — it can't meet the requirements.
- **C. the Windows VM agent** — merely the guest agent enabling VM extensions; it collects no performance counters or events by itself.

- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview
- https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview

---
