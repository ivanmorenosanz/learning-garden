---
tags: [nutanix, health, ncc, alerts, syslog, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 10 "Monitoring Cluster Health"
---

# Chapter 10 — Health Monitoring

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/09_Performance_Monitoring|09 — Performance Monitoring]] · Next: [[Nutanix/ECA/11_Maintenance_and_Upgrades|11 — Maintenance & Upgrades]]

**In this chapter** we answer the question that comes *before* performance tuning: **is the cluster healthy at all?** Chapter 9 gave you charts; this chapter gives you verdicts. We start with the at-a-glance views in Prism Central, descend into the **Prism Element Health dashboard** (the deep one — three panes, every entity type), then meet the star of the module: **Nutanix Cluster Check (NCC)** — the hundreds of automated diagnostic checks that run continuously, their five result statuses, scheduling, and when you must run them (before *any* maintenance, per chapter 11). We finish with the practical forensics kit: which **log file lives where** on the CVM, how to collect logs from the web console, and how to forward everything to a remote **syslog** server so the evidence survives even a compromised cluster.

---

## 10.1 Health at a glance (Prism Central)

PC's main dashboard already whispers health hints: the **cluster information widget** summarizes **anomalies in the last 24 hours**, **resource runway**, and **inefficient VM counts** — and every number is a doorway: clicking the inefficient-VM count, for instance, opens a **pre-filtered Events dashboard** (event type, time, cluster) listing overprovisioned VMs to review.

For the fuller picture, type **`health`** in PC's search field and press Enter. You get every entity with its status — **good, warning, critical, unknown** — plus latency and alert counts, grouped by clusters, hosts, VMs, storage containers and disks, with **View All** links drilling into each group's dashboards.

But the course is blunt about where the real health work happens: **Prism Element**, because its Health dashboard goes entity-deep for its single cluster and lets you run health checks right from the web console.

## 10.2 The Prism Element Health dashboard

The PE **Home dashboard** gives you the headline widgets: the **Health widget** (the familiar green/yellow/red hearts — first for the cluster, then scrolling through hosts, VMs, cluster services, disks, storage containers, storage pools) and the **Data Resiliency Status** widget — the one from chapter 5 that says **how many failures the cluster can currently withstand** (hover the question marks next to *Failure Domain* and *Fault Tolerance* for the definitions; click through for the per-component breakdown). Plus the alerts widgets from chapter 1: most recent **unresolved** critical/warning/info alerts, and the events counter.

Opening the **Health dashboard** (main menu dropdown) presents three panes, and knowing what each is *for* makes them easy to remember:

- **Left pane** — the entity index: the six monitored categories — **VMs, hosts, disks, storage pools, storage containers, and cluster services** — each row expandable and clickable.
- **Middle pane** — the census ("Currently Watching") with per-category breakdowns; click a group (say, VMs grouped by memory) to get a filtered page with its own filters (health, VM type, power state, CPUs) and the "see all in this group" view with per-VM icons.
- **Right pane** — the star: **Nutanix Cluster Check**, where check results live, checks are managed and run, and logs are downloaded.

> [!tip] Exam nibble
> "Which entities does the PE Health dashboard show?" — correct picks are from the six above (e.g. **hosts** and **storage containers**); *images, volume groups and GPUs* are the decoys that don't appear.

## 10.3 Nutanix Cluster Check (NCC)

**NCC is cluster-resident software** that diagnoses cluster health against configurations **qualified and recommended by Nutanix**. It **continuously and proactively runs hundreds of checks** and takes action on findings: raising an alert, or — depending on severity — **automatically creating a Nutanix Support case**. A detail that sounds minor but is exam material: NCC can run **as long as the individual nodes are up, regardless of cluster state** — a half-dead cluster still gets diagnosed.

Where it runs from:

| Console | NCC availability |
|---|---|
| **Prism Element** | Web console **and** CLI |
| **Prism Central** | **CLI only** — you cannot run NCC from the PC web console (a recurring exam answer) |

### The five result statuses

Every check returns exactly one of these, and the course wants you to distinguish them precisely — especially the two that are "not about the cluster":

| Status | Meaning |
|---|---|
| **PASS** | The tested aspect is healthy — no action needed (also returned when a check simply doesn't apply) |
| **FAIL** | Unhealthy — **requires immediate action**, or the cluster may become unavailable or need Support intervention |
| **WARN** | The plugin returned an **unexpected value you must investigate** — fix soon to keep the cluster healthy |
| **INFO** | An **expected value that can't be judged PASS/FAIL** — informational, possibly a Nutanix recommendation to implement |
| **ERR** | **The plugin itself failed to execute** — an error with the *check*, not necessarily the thing it checked |

> [!warning] The ERR subtlety
> **ERR ≠ FAIL.** A FAIL means the cluster has a problem; an ERR means *the check crashed* — you know less than before, but the entity may be fine. The matching question ("Plugin returned an expected value that cannot be evaluated as PASS/FAIL") = **INFO**.

### Running and scheduling

From the Health dashboard's right pane: **Actions → Run NCC Checks** with three scopes — **All checks** (default), **Failed/Warning only** (perfect for verifying a remediation), or **Specific checks** (search and multi-select) — plus an option to **email a report**. Scheduling lives under **Actions → Set NCC Frequency**: **every 4 hours, every day, or every week** (with time/day pickers), and automated results can be emailed if alert emails are configured.

A check's details page is genuinely useful for troubleshooting: description, history, **the cause of failure, potential resolutions**, and the levers to **turn the check off** or **update its alert policy**.

> [!important] When you must run NCC
> **Before node replacement — always** (Nutanix's explicit recommendation), and chapter 11 will add: before upgrades, and before any maintenance activity. NCC failing = fix it first.

## 10.4 The log file map

When a check points somewhere or you're on your own investigation, these are the files you go read — all rooted under `/home/nutanix/data/logs`:

| Log | Path | When you open it |
|---|---|---|
| Everything | `/home/nutanix/data/logs` | All process logs, levels INFO/WARNING/ERROR/FATAL |
| Self-monitoring | `…/logs/sysstats` | The node runs **ping** (reachability), **iostat** (device utilization), **sar** (CPU/memory/processes), **df** (disk free) every few minutes |
| Audit trail | `…/logs/consolidated_audit.log` | Actions performed across clusters |
| Cassandra | `…/logs/cassandra` | **`system.log` is the most useful**; the `cassandra_monitor` starter logs to the parent dir |
| **Genesis** | `…/logs/genesis.out` | **CVM down, no processes visible, service won't start** — why didn't Genesis bring it up? |
| **Prism Gateway** | `…/logs/prism_gateway.log` **on the Prism leader** | UI problems — long loading times |
| Stargate | `…/logs/stargate` | Storage I/O investigations |
| Zookeeper | `…/logs/zookeeper.out` | Only when other logs complain they can't reach Zookeeper |

> [!example] The diagnostic exam pair
> *"Routine maintenance; one CVM is offline and no active CVM processes are visible — how do you find the cause?"* → **Review the Genesis logs.** (Genesis is the process that starts services; if nothing started, Genesis's log is where the story is.)

## 10.5 Collecting logs from the web console

When Support asks for "the logs", don't SSH — the PE Health dashboard does it properly: **left pane → Actions → Collect Logs**, a three-step wizard:

1. **Nodes** — pick any subset of the cluster's nodes.
2. **Log settings** — everything, or a tagged selection.
3. **Output preferences** — the duration (in hours/days; **maximum 4 days** — larger values are refused in the field), optional before/after timestamps, a destination (**download locally, upload to a custom server, or upload to a Nutanix Support server** for an open ticket), and optional **anonymization**, which masks sensitive values such as IP addresses.

The package includes logs and configuration for the selected CVMs, hypervisor configuration, sysstats output, and alert info.

## 10.6 Syslog forwarding (Prism Central)

Local logs have an integrity problem: whoever compromises the cluster can also delete its logs. The fix is the same one chapter 7's `rsyslog-config` addressed from the CVM side — from the PC side, configure **Admin Center → Settings → Alerts and Notifications → Syslog Server**: server name, IP, **destination port**, transport **TCP or UDP**, and optionally **RELP** (Reliable Event Logging Protocol). Then choose the **Data Sources** — four modules: **API Audit, Audit, Security Policy Hitlogs, and Flow Service Logs** — each with its own severity level.

Multiple servers are supported, and you can split modules across them (audit logs to the SIEM, Flow logs to the network team's collector, for instance).

## Key takeaways

- PC search "health" gives the entity-status overview; the **PE Health dashboard** is the deep one — six entity categories, three panes.
- **NCC**: hundreds of continuous checks, **auto-creates Support cases**, runs even with the cluster down; **PE = web + CLI, PC = CLI only**; statuses **PASS / FAIL / WARN / INFO / ERR**; schedule **4-hourly / daily / weekly**; **always run before node replacement and upgrades**.
- Logs live under `/home/nutanix/data/logs` — **genesis.out** (services not starting), **prism_gateway.log** (UI slowness, on the Prism leader), **cassandra/system.log**, sysstats tools (ping/iostat/sar/df).
- Log collection: max **4 days**, anonymizable, downloadable or uploadable to Support.
- PC syslog: TCP/UDP + optional **RELP**; modules **API Audit, Audit, Security Policy Hitlogs, Flow Service Logs**.

## Test yourself (course knowledge checks)

1. **Status matching — "expected value that cannot be evaluated as PASS/FAIL"?** → ✅ **INFO.** (FAIL = unhealthy; ERR = plugin failed to execute; WARN = unexpected value to investigate.)
2. **PE Health dashboard entities (choose two)?** → ✅ **Hosts** + **Storage Containers**.
3. **Should NCC run before replacing nodes in a six-node cluster?** → ✅ **Yes — always.**
4. **Cluster tolerates 1 failure — how many nodes does it probably have?** → ✅ **3 to 4** (RF2 minimum shape).
5. **CVM offline, no processes visible — what to review?** → ✅ **Genesis logs.**
6. **Log-collection exhibit (4 days, Support server, anonymize)?** → ✅ The last **4 days** of logs go **securely to the Nutanix support server, with IP addresses masked**.

---

**Next chapter:** healthy today — now keep it that way. In [[Nutanix/ECA/11_Maintenance_and_Upgrades|Chapter 11 — Maintenance & Upgrades]] we put nodes in maintenance mode (and learn who refuses to migrate), shut down and start whole clusters safely, replace hardware, and let **LCM** orchestrate every upgrade.
