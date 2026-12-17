---
tags: [nutanix, learning, health, ncc, prism]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 8 "Cluster Health Fundamentals" (NHCF-SPO-750-008)
---

# Chapter 08 — Cluster Health Fundamentals

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/07_Performance_Fundamentals|07 — Performance Fundamentals]] · Next: [[Nutanix/NHCF/09_LCM_Fundamentals|09 — LCM Fundamentals]]

**In this chapter** we switch questions: chapter 07 asked *how fast* the cluster runs, this one asks *whether it is healthy*. We tour the health-at-a-glance surfaces of both consoles, descend into Prism Central's **Alerts** and **Events** dashboards, cross to Prism Element's **Health** dashboard, meet the cluster's built-in diagnostic engine (**NCC**), and finish with the evidence workflow — **logbay** log bundles. The full-depth companion is [[Nutanix/ECA/10_Health_Monitoring|ECA 10 — Health Monitoring]].

---

## 8.1 Two consoles, two altitudes

Health monitoring splits the way everything since [[Nutanix/NHCF/01_Nutanix_Concepts|01 — Fundamental Nutanix Concepts]] does: **Prism Central (PC)** manages many clusters, **Prism Element (PE)** manages one. PC health is a *roll-up* discipline — a quick glance across everything, a deep dive on demand; PE is a *pulse* discipline — real-time operational indicators for your local hardware and software.

In PC, the default dashboard carries several health-related widgets; look for the **Health Summary widget**, which counts VMs, hosts, and disks in **healthy versus warning or critical** states. Every specific dashboard (clusters, VMs, …) adds a **health column** rolling up each entity's current state, and **searching the word "health"** assembles a fleet-wide health view — the clusters themselves down to individual nodes, VMs, storage containers, and disks. Every entity there is **clickable** into a summary page with entity-specific details and actions — for example, a host's dedicated **alerts** tab, where selecting an alert tells you more.

In PE, the home dashboard is the health-at-a-glance view for the single cluster. The **health widget** shows a large color-coded status — **good, warning, or critical** — for the overall cluster, plus per-entity counts (the demo reads "150 healthy, 2 warning"). Beside it sits the widget the course calls *arguably the most important health metric for a Nutanix cluster*: the **cluster resiliency widget**, unique to PE. It shows exactly **how many failures the cluster can currently withstand without losing data** — the number your RF and failure-domain choices from [[Nutanix/NHCF/02_Storage_Fundamentals|02 — Storage Fundamentals]] earned. When a disk or node fails, it becomes a **progress bar with an ETA for the data rebuild**; selecting it opens a pop-up verifying that **metadata, OPLOG, and Zookeeper** are still redundant. The **alerts and tasks widgets** on the right add context: the most recent and urgent issues, such as a firmware upgrade or disk replacement in progress — or recently failed.

| Console | Health at a glance | Where the detail lives |
|---|---|---|
| **Prism Central** (multi-cluster) | Default dashboard's **Health Summary widget**; health column on every entity list; search **"health"** | **Alerts** and **Events** dashboards; each entity's **alerts** tab |
| **Prism Element** (single cluster) | Home **health widget** (overall state + counts) and the PE-only **cluster resiliency widget** | The dedicated **Health** dashboard (summary, checks, actions) |

> [!important] The cluster resiliency widget (quiz-tested)
> It answers **"how many concurrent component failures without data loss?"** — not resource waste (Cluster **Efficiency**), not space reserved for healing (**Rebuild Capacity**), not the "Smart" rebuild logic during upgrades (**Maintenance Resiliency**).

## 8.2 The Alerts dashboard in Prism Central

The glance says *something* is wrong; the Alerts dashboard says *what*. In PC you reach it from **Entities > Activity** in the **Infrastructure** application. It opens on the **List tab** with an **Alert Policies drop-down** for different alert-policy views, and groups alerts by **source entity, impact type, severity, status, cluster, the time first created, and the most recent occurrence** when an alert has repeated.

![[08m01_The-Alerts-Dashboard-1.png]]

Selecting an alert's name opens the **alert details page**: the left pane holds source entity, severity, impact, date and time, plus a link to a relevant **Nutanix KB article** when one exists; the rest of the page carries the summary, a description, and **potential remediation steps**. Two buttons close the loop: **Acknowledge** (you intend to take action) and **Resolve** (the issue has been remediated). The **Help (question mark) icon** next to Acknowledge opens the page's documentation on the **Support & Insights Portal** — the *Prism Central Alerts and Events Reference Guide* covers this view and the Events view below.

## 8.3 Alert policies — who defines what

Alerts fire because an **alert policy** matched a condition; the Alert Policies tab offers three views of them, and the taxonomy is worth remembering:

![[08m01_What-are-Alert-Policies-1.png]]

| View | What it lists |
|---|---|
| **User Defined** | All **custom** alert policies you defined |
| **System Defined** | All **default**, system-defined policies |
| **External Defined** | Policies defined by external entities — typically an application through an **API** |

## 8.4 The Events dashboard

Alerts are the system *complaining*; **events** are its *diary*. The Events dashboard holds messages describing **cluster-related activities performed by the user and the system** — logging in or out of Prism, creating or updating entities such as **storage containers, VMs, and snapshots**, or configuration updates for features such as **email notifications or Pulse**. Reach it from **Entities > Events** in the **Infrastructure** application; messages group by **source entity, event type (user action, system action, behavioral anomaly), cluster, and event creation date and time**. As with alerts, you can build **custom event views**, switch back and forth with the default views, and filter by **type, cluster, time created on, or message title**.

## 8.5 The three event types

**User action** events record what people did. Selecting an event name opens the **Event Details page** — details in the left pane, summary on the right; the course example is a user updating an **alert email configuration**, which generates the event. Combined with the **Audits** feature, these give you a detailed view of cluster activity: which entities were created, changed, or modified, and which users were responsible for which actions.

**Behavioral anomaly** events are subtler. A behavioral anomaly is a *sudden, unexpected change* in some aspect of system or entity performance — network, storage, CPU, memory — and can apply to VMs, hosts, CVMs, storage entities, or the cluster itself. It is **temporary and neither severe nor persistent enough to warrant an alert**; one blip is noise, but *repeated* occurrences on the same entities are worth investigating — a pattern, such as controller IO bandwidth creeping up frequently or regularly, may signal an underlying problem that could grow into a real cluster issue. Investigating anomalies is preventive medicine; the natural follow-up is the events → charts → confirmation loop from [[Nutanix/NHCF/07_Performance_Fundamentals|07 — Performance Fundamentals]].

> [!important] How anomaly detection works
> Each metric gets a **normal behavior band** defined from **historical data**. The anomaly detection module monitors the predefined metrics on a **daily basis** and publishes **baseline values**; it then measures usage **every five minutes** and compares it with the expected values — anything **outside the band is flagged as an anomaly**. (Official docs: *Behavioral Learning Tools* in the Intelligent Operations Guide.)

**System action** events are purely informational — **no user intervention required**. The classic example: an event for **VMs restarted due to HA failover**; the failover succeeded, so the message exists for information and audit purposes only.

## 8.6 The Prism Element Health dashboard — the diagnostic engine

The home page gives the pulse; the PE **Health dashboard** is the cluster's **primary diagnostic engine** — deep-dive troubleshooting, managing the Nutanix cluster-check framework, chasing root causes — organized into **three functional areas: summary, checks, and actions**.

The **health summary** spans the left and middle panes. The left pane organizes the cluster into groups of **logical and physical entities**, filtering health checks by component: **hardware** (disks, nodes, chassis), **software** (the VMs in the control plane), or **services** (data resiliency, networks). The middle pane follows your selection — **VMs** group by host, memory, disk capacity, health; selecting **disk capacity** buckets VMs by total capacity, and the demo's **50–100 GB** bucket shows one VM in **warning**. Hovering its colored circle pops up that VM's details.

The workflow trick is the **Currently Watching tracker** (top right): watching the VM group means tracking health checks for **all 14 VMs**, but selecting the suspect VM's colored circle drops the tracker **from 14 to 1** — and the **Checks tab** in the right pane then shows a **single health-check warning, related to VSS snapshots**, ready to act on.

## 8.7 NCC — the cluster checks itself

Dashboards report symptoms; **Nutanix Cluster Check (NCC)** hunts for disease: a **framework of diagnostic scripts pre-installed on every Nutanix node**, proactively assessing cluster health — **configuration issues, hardware failures, or software bugs before they cause downtime**. It runs **across all controller VMs simultaneously**, executing checks **locally on each node and aggregating the results**, so the diagnostic process itself has **no single point of failure**.

Two design choices keep it current. It is composed of **hundreds of independent plug-ins** that are **updated frequently, independently of the core AOS** — new health checks for newly discovered vulnerabilities without a full system upgrade. And almost every **FAIL or WARN result includes a direct link to a specific Nutanix KB article** with the exact remediation steps. With **Pulse** enabled, NCC can automatically transmit failure data to Nutanix support — often identifying a failing disk or service and **opening a support ticket before an administrator even notices**.

> [!info] Nutanix Insights
> One layer above Pulse sits **Nutanix Insights** — a cloud-based service analyzing **Pulse telemetry** to provide predictive trends and **configuration guidance**, catching configuration gaps *before* they become serious. (Analysis dashboards do root-cause troubleshooting; NCC's menus run diagnostics.)

Day to day, NCC runs itself. On the PE **Health dashboard**, the **Checks tab** lists the automatic checks for the cluster's entities — every check can run automatically, each on **its own default interval**:

> [!important] NCC default intervals (memorize)
> - **Critical system checks: every 5–10 minutes** — e.g. the **CVM memory usage** check, **cluster service status**.
> - **Hardware integrity checks: every 60 minutes** — e.g. the **DIMM size reduction** check.
> - **Configuration and best-practices checks: every 24 hours**.

Manual runs come from the **Actions drop-down menu → Run NCC Checks**, with **three options**:

| Option | When to use it |
|---|---|
| **All** | **Before any upgrade** — AOS, hypervisor, or firmware — to rule out latent hardware failures or software bugs that could make it fail or hang |
| **Failed / Warning** | **After you've applied a fix**, to confirm the previous failures are gone |
| **Specific** | Investigating one symptom — slow disk IO? Run the **disk and storage tiers** checks; no need for the BIOS version check |

Progress monitors on the **Tasks dashboard** like any operation; once complete, the Health dashboard summary shows the **total number of checks run, grouped by status**, pointing you at the entities to investigate and remediate. Scheduling NCC and much more lives in [[Nutanix/ECA/10_Health_Monitoring|ECA 10 — Health Monitoring]].

## 8.8 Collecting logs with logbay

The last step in any health workflow is evidence. A Prism Element log bundle — generated with the **logbay** utility — is a **massive, organized collection of logs from every node in the cluster**, categorized by **tags** per service and system layer: CVM service logs for **Stargate, Genesis, Zookeeper**; hypervisor and host logs; **lifecycle manager and upgrade logs**; and cluster health and diagnostic results. You collect them for **forensics, health validation, and support**.

The tags are the point. High **latency on a volume group** → read `Stargate.out`, which can reveal whether it's a specific physical-disk bottleneck or a noisy-neighbor VM that never showed in the UI charts. An **AOS upgrade hanging at 43%** → the LCM `ops.out` log, which may show a precheck failed because a Nutanix service took too long to stop — fix manually and resume.

The click path: **Health dashboard → right pane → Actions → Collect Logs**. Step one is **choosing the node**, and because each node is a self-contained unit (own controller VM, local disks), that choice is "the difference between finding a needle in a haystack and finding one in a small pile of hay": a full bundle from a large **16- or 32-node** cluster is quite large and slow to generate and download.

> [!warning] Node selection is not optional on big clusters
> A single SSD fails on **node 3** → collect from **only node 3**: the bundle shrinks by **~90%**, and the logs reach Nutanix support in **minutes**.

> [!example] Worked collection — the broken tenant network
> A small **three-node** cluster; a VM assigned to **VLAN 10** can't reach its gateway while the CVMs talk to each other just fine — storage network healthy, **tenant network broken**. The fault could be anywhere, so collect from **all nodes** to correlate timestamps across log files. On the log settings page, skip "all logs" for two surgical tags: **AHV config** (bridge and bond configurations) and **AHV logs** (the OVS VSwitched log) — enough to see a flapped physical NIC in a bond or the OVS bridge dropping packets from an **MTU mismatch**. Output preferences: last **two hours**, keep the cluster date and time, and **download locally** since you're investigating yourself first — a support bundle would instead go to a **secure FTP server** for Nutanix to access. Monitor on the **Tasks dashboard**; specific tags make it quick.

> [!info] Name that utility (a quiz favorite)
> **Logbay** generates log bundles in Prism Element; **Pulse** transmits telemetry to support; **Zookeeper** is a cluster coordination service that *generates its own logs* but isn't the collector; **Metropolis** is a service unique to Prism Central.

Log files by path and remote syslog are exactly where [[Nutanix/ECA/10_Health_Monitoring|ECA 10 — Health Monitoring]] picks this thread up. The loop is now complete: **glance** at the dashboards, **read** the alerts and events, **diagnose** with NCC, **collect** the logs — and only then change anything, which is what the next chapter automates.

## Key takeaways

- Health splits by console: **PC** rolls up many clusters (Health Summary widget, health columns, search **"health"**); **PE** tracks one cluster (home **health widget** + the PE-only **cluster resiliency widget**).
- The **cluster resiliency widget** — arguably PE's most important health metric — shows failures endurable **without data loss**; on failure it becomes a **rebuild progress bar + ETA**, and its pop-up verifies **metadata, OPLOG, Zookeeper**.
- PC **Alerts** (**Entities > Activity**): grouped list; details page with **KB link, remediation steps, Acknowledge/Resolve**, Help icon → Support & Insights Portal. Alert policies: **user / system / external defined**.
- PC **Events** (**Entities > Events**): **user action** (pairs with **Audits**), **behavioral anomaly** (**daily baselines, measured every 5 minutes, outside the normal behavior band**, below alert severity), **system action** (informational — HA-failover restarts).
- PE's **Health dashboard** is the diagnostic engine (**summary / checks / actions**); the **Currently Watching** tracker narrows scope **14 → 1** before you act.
- **NCC** runs on all CVMs (local + aggregated), **hundreds of plug-ins updated independently of AOS**, every **FAIL/WARN → KB link**; intervals **5–10 min** critical, **60 min** hardware, **24 h** config/best-practice; run **All** before upgrades.
- Logs come from **Health dashboard → Actions → Collect Logs** (**logbay**), tagged by service (`Stargate`, `Genesis`, `Zookeeper`, hypervisor, LCM); **select only affected nodes** (~90% smaller), download locally or **upload to secure FTP** for support.

## Test yourself (course quiz — passing score: 3 questions)

1. **Which specific widget in Prism Element displays the number of concurrent component failures a cluster can endure without data loss?**
   - ✅ Cluster Resiliency/Fault Tolerance widget
   - ☐ Cluster Efficiency Summary widget
   - ☐ Rebuild Capacity Reservation widget
   - ☐ Maintenance Resiliency Status widget

   *The resiliency widget is the "failures without data loss" metric; Efficiency finds waste, Rebuild Capacity reserves healing space, Maintenance Resiliency handles "Smart" rebuild logic during upgrades.*

2. **Which Nutanix utility is used within Prism Element to generate a comprehensive collection of diagnostic logs from every node?**
   - ☐ Metropolis
   - ✅ Logbay
   - ☐ Pulse
   - ☐ Zookeeper

   *Logbay generates the bundles; Metropolis is PC-only, Pulse is telemetry to support, Zookeeper is a coordination service that merely generates its own logs.*

3. **What feature in the Nutanix Cluster Check (NCC) output helps administrators resolve "FAIL" or "WARN" results?**
   - ☐ A visual marker on the Analysis session timeline
   - ✅ A direct link to a specific Nutanix KB article
   - ☐ An automatic email to the organization's helpdesk
   - ☐ A custom chart on the cluster home dashboard

   *Almost every FAIL/WARN carries a direct KB link with exact remediation steps; timelines belong to Analysis, and emails/charts aren't standard NCC output.*

4. **Which Nutanix support tool uses Pulse telemetry and analytics to identify cluster configuration gaps before they become serious?**
   - ☐ The Intelligent Operations Analysis dashboard
   - ✅ The Nutanix Insights predictive health engine
   - ☐ The Prism Element Data Resiliency Details pop-up
   - ☐ The Nutanix Cluster Check Action drop-down menu

   *Nutanix Insights is the cloud service analyzing Pulse data for predictive trends and configuration guidance; the Analysis dashboard is for root cause, the pop-up shows service status, NCC's menu runs diagnostics.*

5. **A single SSD has failed on Node 3 of a large 32-node Nutanix cluster. The administrator needs to send the appropriate diagnostic information to Nutanix Support as quickly as possible without generating an unnecessarily large file bundle. What should the administrator do?**
   - ☐ Run failed NCC checks for the whole cluster
   - ☐ Collect a full log bundle from the Health dashboard
   - ✅ Collect logs while selecting only Node 3 as the source
   - ☐ Open a support case via the Prism Central dashboard

   *Selecting only the failed node cuts the bundle (~90% in the demo) and speeds delivery; whole-cluster runs waste time on 32 nodes, and opening a case collects nothing.*

6. **An administrator plans a significant firmware upgrade next Sunday and wants to proactively ensure there are no existing hardware failures or software bugs that could cause the upgrade to fail or hang. What should the administrator do?**
   - ☐ Schedule a Cluster Usage Summary report for Saturday
   - ☐ Create an Analysis session for cluster latency and IOPS
   - ✅ Select Run NCC Checks and choose the option to run All
   - ☐ Review the Data Resiliency Status widget on the Home page

   *Run all NCC checks before AOS/hypervisor/firmware upgrades; reports are narrative, Analysis sessions chase performance, and the resiliency widget shows fault tolerance — not latent bugs.*

---

Next chapter: [[Nutanix/NHCF/09_LCM_Fundamentals|09 — LCM Fundamentals]], keeping the whole stack current.
