---
tags: [nutanix, monitoring, reports, dashboards, capacity-planning, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 9 "Monitoring Cluster Performance"
---

# Chapter 09 — Performance Monitoring

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/08_Migration_with_Move|08 — Migration with Move]] · Next: [[Nutanix/ECA/10_Health_Monitoring|10 — Health Monitoring]]

**In this chapter** we build your operational instrument panel. Chapters 1–8 created infrastructure; now we watch it breathe. Prism Central gives you five complementary tools, and the chapter walks each one in the order you'd adopt them: the **Analysis dashboard** (build charts, watch metrics), **sessions** (save chart groupings), **project quotas** (the consumption side of chapter 4's projects), **reports** (scheduled, emailable, customizable), and finally the **Planning dashboard** (model future capacity with scenarios before you buy hardware). Two exam magnets live here: the **metric vs entity chart** distinction, and the **report retention limits** — both get callouts below.

---

## 9.1 The Analysis dashboard — where every investigation starts

Find it under **Intelligent Operations → Analysis** (the Application Switcher). The first thing you'll notice is that it doesn't start empty-or-generic — it opens **your last session**, and on first contact that's the default system-generated **"Analysis Session"**, which contains a single chart: the **Alerts and Events monitor**. That monitor is actually a great orientation tool: hover over any point in time and it shows how many critical alerts, warning alerts and events were generated at that moment. Clicking the **Alerts and Events List** link (top right) opens the details — the **Alerts tab** (color-coded red/yellow counts, chronological, groupable by Entity Type / Impact / Severity, each entry clickable into a details page with **causes and resolutions** plus acknowledge/resolve buttons) and the **Events tab** (events in the three categories you'll meet again in chapter 12: **User Action, Behavioral Anomaly, System Action**).

One control matters for everything at once: the **date range** selector — **3 hours, 6 hours, 1 day, 1 week, 1 month, 3 months, or Custom** — and it applies to **every chart on the page**, not just the one you're studying. (Which also means: sessions with mixed purposes fight over it — see sessions next.)

## 9.2 Sessions — saving your chart setups

A **session** is just a saved grouping of charts you can switch between — one for "storage latency deep-dive", one for "CVM health", one for the dashboard you show your boss. Manage them from **Switch Session → View All Sessions** (the Sessions dashboard): filterable, editable, and deletable — with one asymmetry:

> [!warning] Session rules
> - **Only custom sessions can be deleted** — the system-defined "Analysis Session" is permanent (though editable).
> - Creating a session that you **navigate away from without renaming or adding a chart is silently discarded** — a blank copy of the Analysis page isn't saved as a session.

## 9.3 The two chart types — an exam favorite

Here's the cleanest bit of taxonomy in the course, and it decides how you build every chart. When you click **+ Add Chart**, you're implicitly answering one question: *do I want one metric for many things, or many metrics for one thing?*

| Chart type | Definition | Example |
|---|---|---|
| **Metric chart** | **ONE metric × MANY entities of one type** | CPU usage of **all CVMs** in the cluster — one line each, side by side |
| **Entity chart** | **MANY metrics × ONE entity** | CPU **and** memory (and GPU) of **one single VM** |

> [!tip] Choosing correctly — the exam phrasing
> *"Correlate CPU consumption of all CVMs over time"* → a **metric chart** (CVM CPU usage, all CVMs) on the Analysis dashboard. *"Watch everything about one suspicious VM"* → **entity charts** for that VM. The Add Chart dialog can also define **several charts at once** (+ Add Another Chart), and checkboxes under a finished chart let you prune which entities it actually draws.

Editing an existing chart is one click on its **options icon → Edit** — change the metric (say, from CPU to Memory), rename, **Update**. The course's worked example is worth internalizing as a method: it noticed **memory-related behavioral anomaly events** (via the Events tab), edited one chart from CPU to **Memory Usage (%)**, hovered the chart at the event's timestamp, and saw the culprit VM's memory step up — *not enough to trigger an alert, but enough to explain the event*. That loop — **events → charts → confirmation** — is the core troubleshooting workflow of this whole module.

## 9.4 Project quotas — watching what consumers use

Chapter 4 created projects with quota limits; here's where utilization becomes visible. On the project's **Policies → Quotas** page you can enable quota checks, set **vCPU, memory and disk** limits for the project (each must be **≥ the sum of its accounts' quotas**), and read the utilization bars (hover for consumed vs allocated). The **Quota Utilization Report** has three tabs: **Resource Utilization** (totals + per cluster), **Quota Utilization** (per account, per cluster, percentages), and **App Quota Utilization** (Self-Service apps).

## 9.5 Reports — scheduled, branded, delivered

The **Reports dashboard** (Intelligent Operations → Reports) starts you off with **18 built-in reports** (tagged "System" — VM Network Summary, VM Performance Summary, Environment Summary, Cluster Efficiency Summary…), each showing run history with **run / edit / clone / share / delete** actions, instances you can resend or delete, and downloads as **PDF or CSV**.

**Building a custom report** (New Report page): name it (pencil icon), then add **views** — two kinds:

- **Predefined views**: licensing, alert details, runway information, and the efficiency menagerie — **inactive, constrained, overprovisioned and bully VMs** (you'll meet all four profiles again, with thresholds, in chapter 12).
- **Custom views**: your own charts, e.g. a bar chart of physical resource consumption across hosts.

Views drag-and-drop into your preferred layout; the course example assembles a *Runway and Reclamation Report* from six predefined views (CPU/memory/storage runway + the three reclaim potentials) and watches them preview as line charts.

**Report Settings** (top right) is where customization lives, tab by tab: **Appearance** (logo, cover/header colors, copyright), **Add Schedule** (daily/weekly/monthly/yearly, generation time, data duration, user impersonation), **Email Settings** (recipients; note the subject/body can't be edited directly — only **prepended** and **appended**), **Report Format** (PDF, CSV, or both), **Time Zone** (default **UTC**), and the tab with the exam's favorite numbers:

> [!important] Report retention limits (memorize)
> - **Number of instances**: at most **25** kept — generating a 26th **deletes the oldest**. **Default: 10** if nothing is configured.
> - **Time duration**: at most **3 months**.
> - Or tick **Do not retain** and keep none.
> - If you run a report 30 times with the default instance-based policy of 25 → **25 remain** (that was a literal exam exhibit).

## 9.6 Dashboards — yours, arranged your way

The PC **main dashboard** is customizable in three ways, each with a quirk worth knowing before you rearrange things:

- **Moving widgets**: click and drag. Diagonal drags **swap** the two widgets rather than pushing everything sideways — plan for that.
- **Deleting widgets**: the × on hover. The gap closes **vertically only** (widgets below move up; nothing slides horizontally — you may leave a hole).
- **Reset Dashboard**: restores the default arrangement and resurrects deleted widgets.

Adding widgets opens the **Add Widgets** catalog: **Custom** (your charts), **Virtual Infrastructure** (VM efficiency), **Hardware** (cluster CPU/latency/runway/storage), **Activity** (tasks, discovered apps), **Operations** (plays, reports), **Data Recovery**. Each selection previews before you commit, and you can keep adding without leaving the page.

**Custom dashboards** (Manage Dashboards → New Dashboard) start **completely empty** — you add widgets from the same catalog (the course example builds a "PC VM Performance" dashboard from three custom charts: hypervisor CPU, memory and disk for the Prism Central VM itself). They then sit alongside the Main Dashboard in the dashboards menu.

## 9.7 The Planning dashboard — capacity crystal ball

The last tool changes the question from *"what is happening?"* to *"what will happen, and what should we buy?"* — **Intelligent Operations → Planning**, with two tabs.

### Scenarios: what-if modeling

A **scenario** models a cluster (existing, or brand-new with an optional vendor), adds **workloads** and **resources**, and projects whether the **runway** covers your target. The **Scenario Parameters** set the **target runway duration: 1–12 months**, plus the capacity configuration: **replication factor (2 or 3)**, CPU/memory/storage **reservation percentages**, and CPU/memory **overcommit ratios**.

- **Workloads** (Add/Adjust → New Workload) come in flavors: **SQL server, VMs, VDI, Splunk, Xen App, and Change in Demand** — each with its own parameters (e.g. databases per VM for SQL).
- **Resources**: either click **Recommend** and let Prism propose hardware (the course example: a **three-node** recommendation that turned the runway all-blue), or add nodes manually (model, CPU/mem, HDD/SSD capacity, **1–4 nodes**, start date).
- The **Runway Projection** chart updates live as you add things: **all blue = sufficient**, red = a resource that runs out before the target date. Two views: **Runway** (projection) and **Usage** (current + historical). Save, **generate a PDF**, or **share** the scenario (View only or **Editor** — editors can run, edit, and re-share).

### Capacity tab: runway for what exists

The **Capacity** tab summarizes **cluster, CPU, memory and storage runway** for **Nutanix and non-Nutanix** registered clusters (non-Nutanix shows vCenter datastores once a vCenter is registered). But runway math needs history, and Nutanix is explicit about how much:

> [!important] Capacity data requirements (exam numbers)
> - **Minimum 21 days of data** before baseline runway estimates appear (and about a day after cluster registration for data to start arriving).
> - The engine checks the **past 90 days** for monthly **seasonality**, and can use **up to 365 days** of history to refine the baseline if a pattern is found.

Finally, **Capacity Configurations** (Intelligent Operations → Operations Settings) decide how paranoid the runway is: **Auto Detect** reserves headroom equal to the cluster **minus its largest single node** (survive a node failure), **None** reserves nothing, and the percentage reservations for CPU/memory/storage — **all defaulting to 0** (a trap for "how much memory is reserved by default?" → **0**).

## Key takeaways

- **Analysis dashboard** = charts + the Alerts & Events monitor; the range selector (3 h … 3 months, custom) applies to **every chart on the page**.
- **Sessions** = saved chart groupings; **only custom sessions can be deleted**; an untouched new session isn't saved.
- **Metric chart = 1 metric × many entities; entity chart = many metrics × 1 entity.** The troubleshooting loop: events → chart → confirm.
- **Reports**: 18 built-in; custom = predefined + custom views; retention **max 25 instances / 3 months, default 10**; formats PDF/CSV; timezone default UTC; email subject/body only prepend/append.
- **Dashboards**: diagonal drag = swap; deletion shifts vertically; custom dashboards start empty.
- **Planning**: scenarios (1–12 month runway, RF 2/3, Recommend or manual 1–4 nodes); capacity needs **21 days** baseline, 90-day seasonality check, 365-day max history; reservations default **0**, Auto Detect = minus largest node.

## Test yourself (course knowledge checks)

1. **Scheduled, automatically emailed infrastructure reports for department heads?** → ✅ **Reports in Prism Central.**
2. **Correlate CPU consumption of all CVMs over time?** → ✅ **Add a CVM CPU usage (metric) chart to the Analysis dashboard.**
3. **Report exhibit with retention — how many instances kept?** → ✅ **25.**
4. **Scenario exhibit (VDI starting in two months)?** → ✅ Current resources handle CPU and storage, **but not the memory load** when the VDI workload starts.
5. **How much memory is reserved in case of node failure (default capacity config)?** → ✅ **0.**

---

**Next chapter:** performance is one half of operations — *health* is the other. In [[Nutanix/ECA/10_Health_Monitoring|Chapter 10 — Health Monitoring]] we read the Health dashboard, run and schedule **NCC** checks, learn the log files by path, and ship everything to a remote syslog server.
