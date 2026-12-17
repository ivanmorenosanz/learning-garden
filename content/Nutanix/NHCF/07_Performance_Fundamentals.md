---
tags: [nutanix, learning, performance, monitoring, reports]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 7 "Cluster Performance Fundamentals" (NHCF-SPO-750-007)
---

# Chapter 07 — Cluster Performance Fundamentals

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/06_VM_Management|06 — VM Management]] · Next: [[Nutanix/NHCF/08_Health_Fundamentals|08 — Health Fundamentals]]

**In this chapter** we stop building and start watching. Prism Central monitors performance with four instruments — the **Analysis dashboard** for interactive troubleshooting, **sessions** that make investigations returnable, two chart types for asking precise questions of your data, and the **Reports** engine that turns raw metrics into scheduled, emailable narrative. Two worked investigations (a Monday-morning memory stall and a creeping latency mystery) show the method end to end.

---

## 7.1 Four lenses on performance

Prism Central's performance monitoring is centralized and real-time — **VM, storage, and networking** performance across **multiple registered Nutanix clusters**, watched from one place. Four key elements:

- The **Analysis dashboard** — analyse cluster performance with **custom or built-in charts**.
- The **Sessions dashboard** — create **custom groupings of charts and data**, switch quickly, and save custom **entity and metric performance charts**.
- The **Reports dashboard** — **create, customize, and export reports**, delivered **directly to a mailbox**.
- **Custom dashboards** — customize the main dashboard with widgets for your needs.

Dashboards answer *"what is happening right now"*, the Analysis dashboard *"when did this start and what else changed?"*, reports *"what happened, and who needs to know?"* — the deeper treatment is [[Nutanix/ECA/09_Performance_Monitoring|ECA 09 — Performance Monitoring]].

## 7.2 The Analysis dashboard — where investigations live

Find it via **Application Switcher → Intelligent Operations → Analysis**. It opens **your last session** — first time, the default system-generated **Analysis Session**. A **session** is a grouping of charts and metrics toggled at will. The default session holds **no performance data**, but its **Alerts and Events monitor** charts alerts and events over time — hover any point to see how many **critical** alerts, **warning** alerts, and **events** were generated then.

![[07m01_image18.jpg]]

Three regions make up the screen:

- **Top Menu Bar** — view session info, create or modify sessions, add charts, view alerts and events, and edit, delete, or close the current session.
- **Alerts and Events Monitor** — alerts and events for a **selected time range** (predefined or customized).
- **Chart Monitors** — the custom charts you create are displayed here.

Beyond switching sessions you can **add custom charts**, view the **unresolved-alerts list** and **full events list** behind the monitor, and **customize the date range** driving both. Both surfaces are documented in the *Nutanix Cloud Manager Guide* (**Analysis Dashboard**, **Sessions Management** sections).

## 7.3 Sessions — saving the workspace for next Monday

A one-off glance rarely closes an investigation, so Prism Central lets you save one. A **session** is a grouping of charts on the Analysis dashboard: create several, each with its own collection ("SQL performance deep dive", "monthly capacity audit"), switch at will, and return later to the same entities and metrics, preloaded and refreshed. Reach the **Sessions dashboard** via **Switch Session** (top left) → **View All Sessions**.

![[07m01_image19.jpg]]

It lists **system-defined and custom sessions** — by default exactly **one** system-defined session, the **Analysis session**. From here you can filter sessions by **keywords** in name or description, add columns with the **View by** option, **edit** details, or **delete** a session.

> [!warning] The deletion asymmetry
> **Only custom sessions can be deleted** — the system-defined Analysis session cannot be deleted. **Both** kinds **can be edited**.

> [!important] The licence gate (exam favourite)
> Since Prism Central **2023.3**, **both system-generated and user-defined** Analysis sessions require a valid **NCM (Nutanix Cloud Manager)** license — not AOS, NGT, or Prism Central licensing.

[[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] adds the trap that an abandoned new session is silently discarded.

## 7.4 The two chart types — one question decides everything

Every chart build starts with one question: *one metric for many things, or many metrics for one thing?*

| Chart type | What it watches | Course example |
|---|---|---|
| **Metric chart** | a **single metric** for **one or more entities of the same entity type** | CPU utilization of **all CVMs** in the cluster |
| **Entity chart** | **multiple metrics** for a **single entity** | CPU **and** memory of **one VM** |

> [!tip] Reading the exam's phrasing
> *"Monitor one metric across every CVM"* → a **metric chart**. *"Watch everything about one suspicious VM"* → an **entity chart**. Histogram and "Analysis" charts aren't chart types in this taxonomy — classic wrong-answer bait.

## 7.5 A built-in chart in action — the Monday memory mystery

Every **Monday at 9 AM**, critical SQL databases and VDI instances begin to lag — stuttering apps, a few VMs crashed **out-of-memory** — and cluster summary shows **memory usage at 92%**: high, but point-in-time. Spike, slow crawl, or cluster/storage event? The demo adds the **cluster memory usage percentage** chart to a session, because the Analysis dashboard is the primary **root cause analysis** workspace — where the rest of Prism Central answers *"what is happening right now,"* it answers *"when did this start, and what else changed at that exact moment?"* Charts **stack** (storage controller latency for vDisks, write IOPS, …), and **events and alerts overlay the timeline** — a marker shows exactly when a VM was power-cycled, a snapshot was taken, or a high-latency alert fired; a monitor entry opens a drillable pane of what occurred then.

> [!example] Adding a built-in chart to a session
> 1. Rename the session for the job (a cluster performance investigation).
> 2. Application Switcher → **Infrastructure** → **Hardware** → **Clusters** → select the cluster → **Metrics** tab.
> 3. On the **Memory Usage** widget, select the **ellipsis** (upper right) → **Add to Analysis** — back in the session, the chart is displayed.

Memory issues are rarely just "out of RAM" — usually configuration or hardware imbalance:

- **Ballooning and swap.** High cluster memory makes the hypervisor **balloon**, reclaiming VM memory; correlate with **hypervisor swap rates** — aligned spikes mean physical RAM is exhausted, slow disk serving as fake RAM.
- **The HA buffer.** The cluster reserves memory so survivors can host a failed node's VMs: at **85%** usage you may have 15% free and still be unable to power on new VMs — not full, but operationally at capacity.
- **A single leaky VM.** Overlay the memory usage of the **top five most resource-intensive VMs** and look for one curve mirroring the cluster's total.

## 7.6 A custom chart in action — the creeping latency

The second demo builds the chart itself: a high-density VDI/file-server cluster enabled **post-process deduplication and compression** six months ago; today logins and file opens take **twice as long** — yet disks aren't full, per-VM read/write volumes are unchanged, and the **healthy** container's latency creeps toward **10–15 ms** against a usual **2 ms**.

> [!example] Building the custom chart
> On the Analysis dashboard select **Add Chart** → Entity: **Storage Container** → Search Entities: the default container → Metric: **Storage Controller IOPS** → name the chart → **Add**.

One chart is one step of root cause analysis. Add a second — say **CVM CPU usage** — and the story resolves: the VDI VMs ask for **10,000 IOPS**, the storage controller processes **30,000**; the extra **20,000** are **metadata and background IO** as the CVM works overtime compressing, deduplicating, and moving blocks of a very full, fragmented container during post-processing.

> [!tip] Three investigations with storage controller IOPS
> - **Intermittent stuttering** → overlay **storage controller latency** on controller IOPS and find the **knee in the curve** — the IOPS threshold where latency climbs exponentially: that hardware's **performance ceiling**.
> - **Windows VM with high disk queue lengths** → compare **VM IOPS vs container controller IOPS**: container low but VM latency high → the **guest OS or virtual SCSI controller**; both high → the **physical storage layer**.
> - **Apps in container A slow, A's VM metrics normal** → suspect a **noisy neighbour**: put multiple containers' IOPS charts in one view — a spike in container B (backup job, database migration) exactly when A's latency rises is your culprit.

## 7.7 Reports — the narrative layer

The last tool changes the audience. **Reports** **generate, schedule, and distribute documentation** — centralized monitoring of health, performance, and efficiency across the hybrid multi-cloud estate. Dashboards serve live watching; reports are for **long-term tracking and external communication**, the narrative that turns raw performance and capacity data into readable summaries. Two predefined reports worth knowing: **Environment Summary** (cluster counts, host/VM counts, total capacity utilization, top consumers) and **VM Efficiency** (waste and bottlenecks: VMs consuming excess resources, needing more, wasting resources, inactive or **zombie VMs**).

> [!important] Spotting a predefined report
> Predefined, out-of-the-box reports are identified by a **"System"** tag next to their name — "Default," "General," and "Standard" are not terms Prism Central uses.

The demo's scenario: a university cluster hosts **500 virtual desktops** for computer labs; the fall semester adds a graphic design track of **150 memory-heavy desktops**, so you need the last full-capacity period's metrics to decide whether more capacity is required — run the **Cluster Usage Summary** report.

> [!example] Running a predefined report
> 1. **Intelligent Operations → Reports**, select **Cluster Usage Summary** → **Run**.
> 2. Name the instance; choose the entity (**Cluster**) — leave the field blank and Prism Central automatically includes the **first 20 clusters, sorted alphabetically by entity name**.
> 3. Choose a **time zone** and **report format**; optionally add **email recipients**; **Run**.
> 4. Generation takes a few minutes; open the report's name for the details page listing its instances.

> [!important] Instance retention (memorize)
> By default the **last 10 instances** are kept; the **11th** generation automatically deletes the oldest. Retention is configurable for **fewer than ten**.

> [!important] Entity limits by format (memorize)
> **PDF** reports support a **maximum of 2,000 entities**; beyond that, generate **CSV**, which supports up to **25,000**.

Then the data shows **two additional nodes** are needed — but finance wants the **licensing impact** (compatibility, spare licences, expiry) in the same document. Built-in reports **cannot be modified directly**: select the report → **Actions → Clone**, name it, keep its views, and add new ones from the **Add Views** pane — **Custom** (widget from scratch), **Predefined** (off-the-shelf Nutanix widgets, including **License Details**), **Saved** (charts saved elsewhere in Prism Central, bridging dashboards and reports). Add **License Details**, set its row dropdown to **Cluster Detail**, save and run (name, time zone, **PDF**, no email): the details page shows **one instance**, the clone's first run, and the PDF carries usage *and* licensing data.

Finally, scheduling: VDI consumption is **a staircase, not a flat line** — each week's 4K renders and 3D projects push the load higher, and monthly checks would miss the contention line until a student calls about Photoshop freezing. Select the report → **Actions → Schedule** → **weekly, every Sunday at 6 AM**, **data for the last week** → **Save**; the **Scheduled** column confirms automatic runs. [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] extends this with the full Report Settings surface and custom views from your own charts.

## Key takeaways

- Four lenses: **Analysis dashboard** (built-in and custom charts), **Sessions dashboard** (saved chart groupings), **Reports dashboard** (customizable, exportable, emailable), **custom dashboards** (widgets).
- The **Analysis dashboard** is the root-cause workspace — *"when did this start and what else changed?"* — stacking charts and **overlaying events and alerts on the timeline**; hover the **Alerts and Events monitor** for critical/warning/event counts.
- **Sessions**: **only custom sessions can be deleted**, both kinds are editable, and since **Prism Central 2023.3** every Analysis session needs a valid **NCM license**.
- **Metric chart = one metric × many entities of one type; entity chart = many metrics × one entity.**
- Built-in charts: entity details **Metrics** tab → **⋯ → Add to Analysis**. Custom charts: **Add Chart** (entity → search → metric → name).
- **Reports**: predefined wear a **"System"** tag and **must be cloned before editing**; blank cluster selection = **first 20 clusters alphabetically**; **10 instances kept by default**; **PDF ≤ 2,000 entities, CSV ≤ 25,000**; schedules like **weekly Sunday 6 AM, last week's data**.

## Test yourself

Passing score: **3 questions**.

**1. How does Prism Central visually identify predefined, out-of-the-box report configurations on the Reports dashboard?**

- ☐ A "Default" tag next to their name.
- ☐ A "General" tag next to their name.
- ✅ A "System" tag next to their name.
- ☐ A "Standard" tag next to their name.

*Predefined reports wear a "System" tag; the other terms aren't used.*

**2. By default, how many instances of a generated report does Prism Central maintain before deleting the oldest version?**

- ☐ 5
- ✅ 10
- ☐ 15
- ☐ 20

*The last 10 instances are kept; the 11th generation deletes the oldest.*

**3. Which type of custom chart monitors the performance of one or more metrics for a single physical or virtual entity?**

- ☐ Metric Chart
- ✅ Entity Chart
- ☐ Histogram Chart
- ☐ Analysis Chart

*Entity chart = multiple metrics × one entity; metric chart is one metric × many entities.*

**4. What licensing requirement was introduced starting from Prism Central 2023.3 to access user-defined Analysis sessions?**

- ✅ A valid NCM license.
- ☐ A valid AOS license.
- ☐ A valid NGT license.
- ☐ A valid Prism Central license.

*Since PC 2023.3, both system- and user-defined Analysis sessions need a valid NCM license.*

**5. What is the maximum number of entities allowed for a report generated in PDF format in Prism Central?**

- ☐ 1000 entities.
- ✅ 2000 entities.
- ☐ 5000 entities.
- ☐ 10000 entities.

*PDF max 2,000 entities; beyond that use CSV — up to 25,000.*

**6. Investigating a recurring Monday SQL issue, an administrator wants a dedicated workspace to save specific charts and return to later with updated data. What should they do?**

- ☐ Create a custom report configuration.
- ☐ Run an Environment Summary report.
- ✅ Start a new Analysis dashboard session.
- ☐ View the real-time health dashboard.

*A session is a saved, returnable troubleshooting workspace; reports are for long-term summaries.*

---

Next chapter: [[Nutanix/NHCF/08_Health_Fundamentals|08 — Health Fundamentals]], from performance to wellbeing.
