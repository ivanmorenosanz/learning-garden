---
tags: [nutanix, learning, troubleshooting, monitoring, networking]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 2 "Analyzing Problems on Nutanix Clusters"
---

# Chapter 01 — Analyzing Problems on Nutanix Clusters

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Next: [[Nutanix/AAPM/02_Storage_Features|02 — Storage Features]]

**In this chapter** we turn ECA's monitoring tools into a diagnostic method. [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]], [[Nutanix/ECA/10_Health_Monitoring|ECA 10]] and [[Nutanix/ECA/12_Performance_Troubleshooting|ECA 12]] taught you where to look; here you build a case: prove the cluster is healthy (NCC) and correctly configured, capture the traffic itself with `tcpdump` and traffic mirroring, apply the USE method, know what the Acropolis leader does when a host dies, and read the logs behind seven classic AHV failures — then assemble the monitoring fabric (dashboards, alerts, Analysis, reports, VM metrics) that surfaces problems before users complain.

---

## 1.1 What "a performance problem" actually is

Every cluster runs a workload served by the CPU, memory and storage subsystems of its hosts and CVMs, and every workload has a different profile, so the scope and impact of an issue is hard to pin down. Performance issues are rarely simple break/fix (unless hardware is failing); they surface as "not meeting expectations or requirements", and those are subjective: sometimes **20 ms read latency** is fine, sometimes not; **100% CPU** is sometimes a crisis, sometimes normal. Most measurements only matter when **user workloads are impacted**. So the method precedes any tool: define the issue **as narrowly as possible** (so the data you collect is relevant), then collect and analyze, diagnose, address.

## 1.2 NCC — the cluster's resident physician

[[Nutanix/ECA/10_Health_Monitoring|ECA 10]] introduced the Health dashboard and **NCC**; here we complete the taxonomy. NCC is cluster-resident software that diagnoses cluster health and identifies configurations qualified and recommended by Nutanix. It continuously and proactively runs **hundreds of checks**, raising an alert or automatically creating a Support case depending on what it finds, and it runs **as long as the individual nodes are up, regardless of cluster state**.

> [!important] Where NCC runs
> **Prism Element: web console + CLI. Prism Central: CLI only.**

| Status | Meaning | You owe it |
|---|---|---|
| **PASS** | Tested aspect healthy (also when not applicable) | Nothing |
| **FAIL** | Not healthy | **Immediate action**, or the cluster may become unavailable or need Support |
| **WARN** | Unexpected value | Investigate, resolve ASAP |
| **INFO** | Expected value that can't be judged PASS/FAIL; may carry a Nutanix recommendation | Read; implement promptly |
| **ERR** | The **plugin failed to execute** — a check error, not necessarily a cluster error | Can't confirm any status |

A **plugin** is a purpose- or component-specific code block inside a module, what everyone calls "a check"; a **module** is a logical group of common-purpose plugins, or of other modules.

The Health dashboard **Summary** tab shows the total checks available, the **Off** row (disabled), and counts scheduled / manual / event-triggered. Hover a row for detail (15 failed = 8 scheduled, 4 manual, 3 event-triggered); click a row for the filtered **Checks** tab; click a check for its description, history, **potential cause and potential resolutions**, plus controls to turn it off and update its alert policy.

## 1.3 Verifying cluster health before you take a node away

Before **restarting a CVM or AHV host, or entering maintenance mode**, confirm the cluster tolerates a single-node failure. UI path: run the **most recent NCC**, resolve **critical alerts**, then check the **Data Resiliency Status** widget on the Prism Element **Home** dashboard — anything other than **OK** gets fixed first.

![[02_verifying-cluster-health.jpg]]

CLI path, from a CVM:

```bash
nutanix@cvm$ ncli alert ls
nutanix@cvm$ ncli cluster get-domain-fault-tolerance-status type=node
```

The second command prints one block per component type — `STATIC_CONFIGURATION`, `ERASURE_CODE_STRIP_SIZE`, `METADATA`, `ZOOKEEPER`, `EXTENT_GROUPS`, `OPLOG`, `FREE_SPACE` — each with `Current Fault Tolerance` and `Last Update Time`.

> [!important] The pass line
> **Current Fault Tolerance must be ≥ 1** for all component types — below that, the cluster can't survive the node loss your maintenance is about to simulate.

## 1.4 Customizing, running, and scheduling NCC checks

NCC is built into Prism but customizable: Health dashboard → **Actions → Manage Checks** lets you select, run, enable or disable a check, **update its alert policy, change parameters, and set a schedule** (e.g. the **CVM CPU Utilization** check's `Cvm Peak Cpu Util Threshold Pct`). Manual runs: **Actions → Run NCC Checks** offers **All Checks** (default, count in brackets), **Failed/Warning only**, or **Specific Checks** (search, multi-select), plus an optional emailed report. Schedules: **Actions → Set NCC Frequency** — **every 4 hours, every day** (+ start time) or **every week** (+ day of week + start time). After remediating anything, re-run NCC and watch for failures/warnings; that loop is the exam answer, not "build a dashboard".

## 1.5 Validating cluster configuration — what "correct" looks like per workload

A healthy cluster can still be misconfigured for its workload; Nutanix publishes validated designs per workload (here: databases and unified storage).

**Storage** (distributed, shared-nothing; cluster creation auto-creates containers): for **databases**, data and logs go in a container with **compression enabled, zero delay, no deduplication, no erasure coding** (the default) — inline compression saves space and can improve DB performance, dedup adds overhead without saving space, EC burns CPU on parity/checksums (archives only); spread high-performance file systems over **multiple vDisks** (NDB does it automatically). Unified storage auto-creates containers you should recognize: **`Nutanix_<fileserver_name>_ctr`** per file server, and per object store **`objectsd<uniqueidentifier>`** (data) + **`objectsm<uniqueidentifier>`** (metadata). Enable **EC with the default strip size** for capacity; **dedup isn't enabled** for either; **Objects** takes **inline compression** unless the app already compresses; **Files** manages inline compression **per share at the file-server level (on by default)**, plus delayed compression at container level at deployment.

**Networking**: databases — Ethernet carries client, intra-DB and storage traffic; enable **LACP active-active**, check per-DB-VM network recommendations, **create VLANs for NDB**. Unified storage IP minimums (Files: **8 FSVMs per AZ**, two file servers × four FSVMs; Objects runs containerized on **Kubernetes**: **3 workers + 2 load balancers per AZ**):

| Service | Network | Minimum IPs | Scaling |
|---|---|---|---|
| **Files** | Client | **4** / file server (**8** / AZ) | +1 per FSVM |
| **Files** | Storage | **5** / file server (**10** / AZ) | +1 per FSVM |
| **Objects** | Public | **2** / AZ | load balancers can't scale out post-deployment |
| **Objects** | Storage | **10** / AZ | +1 per worker VM |

**Prism Central** must reach the **storage or client networks** of its file servers and the **storage and public networks** of its object stores; DR replication rides the **client/public networks** to the target AZ — **no stretched layer 2**. (An **Availability Zone** is an isolated location with redundant, separate power, networking and connectivity; more in [[Nutanix/AAPM/08_BC_and_DR|08 — BC and DR]].)

**High availability**: databases — unplanned: **AHV auto-restarts** the failed node's VMs on a survivor; planned: **rolling upgrades** with live migration. Unified storage adds **storage replication, snapshots, degraded node detection, self-healing**; **Files with 3+ FSVMs** survives node failure *and* Files upgrades (resources shift from a failed or upgrading FSVM to another; single-FSVM instances rely on hypervisor HA); a dead **Objects** worker → **load balancers redirect clients** (in-flight requests may fail; clients resend).

**Security**: the platform complies with **Section 508, FIPS 140-2 Level 1, NIST 800-53, TAA** — not via hundreds of options. Validated unified-storage picks: **internal-CA** certificates expiring **yearly**; **DaRE off**, no KMS; **HTTPS for Objects** (no SMB3/krb5p encryption); shares stay **Full Control**, access via **NTFS permissions**; **Pulse → Data Lens** analytics with **ransomware protection and email alerting**; **bucket versioning** (optional WORM, except Files Smart Tiering buckets); **microsegmentation** of FSVM/LB traffic to required ports.

**Monitoring**: two categories — **hardware** (identical for all clusters) and **storage** (events + performance/usage). Track **applications/databases, OS, hyperconverged platform, network, physical environment**, feeding capacity planning. **Prism Central does most event and performance monitoring, but every cluster still needs its own SMTP email alerts** (a different mailbox each) for PC outages; switches get separate **SNMP-based polling**. Tools: **Objects Manager** (a PC module) for Objects performance, utilization and alerts; **Files Management Console** for Files performance and utilization; **Prism** for storage runway; **Prism Central and Prism Element both** for Files alerts; **Data Lens** for anomaly and ransomware alerts.

## 1.6 tcpdump — packet capture on AHV

When the problem is on the wire, AHV already has the tool: it's based on **KVM**, so **tcpdump is installed by default** (AHV **20160925+**) and captures on **physical NICs and VM interfaces**. Triggers: multiple links and you need the **active** one; VMs **lost connectivity** on a host; VMs **unreachable externally**. Capture on a **pNIC** (`eth0`, `eth1`) or a **VM tap interface** (`tap0`, `tap1`), inbound, outbound, or **both (default)** — live over SSH or dumped to a **pcap** for **Wireshark**. Prefix `nohup` so a capture survives logout; `&` runs **multiple captures at different points simultaneously**; in cron, rotate with **`-C`** (size in MB) and **`-W`** (file count), or cap with **`-c`**:

```bash
root@AHV# tcpdump -nn -i eth2 -C 10 -W 10 -w /tmp/file.pcap   # → file.pcap0…9, ~9.6M each
root@AHV# tcpdump -i tap0 -Q in  -w tap0in.pcap               # inbound only
root@AHV# tcpdump -i tap0 -Q out -w tap0out.pcap              # outbound only
root@AHV# ( nohup tcpdump -i tap0 -w TestVM-A.pcap ) & ( nohup tcpdump -i tap1 -w TestVM-B.pcap )
root@AHV# tcpdump -r <pcap filename>                          # read a capture back
```

The two-VM form watches **both ends** of a conversation — filter by IP or MAC to narrow it to the pair; `-nn` keeps addresses and ports numeric.

**On a VM's tap**: `acli vm.list` (CVM) for the VM UUID, then `virsh dumpxml <vm> | grep tap` (AHV) for the tap interface (with **multiple vNICs, match each MAC to its tap**), then `tcpdump -i tap0 -w /tmp/filename.pcap`, filtered to the issue at hand (ARP resolution, ping timeouts…).

**On a physical interface**: find the bond and active slave first — with **LACP/balance-slb, capture on all member interfaces**:

```bash
root@AHV# ovs-appctl bond/list    # br0-up  active-backup  slaves eth2, eth3
root@AHV# ovs-appctl bond/show    # bond_mode, lacp_status, active slave mac …(eth2)
root@AHV# tcpdump -c 10000 -i eth2 -w /tmp/filename.pcap
```

Housekeeping: `ps -ef | grep -i tcpdump` finds strays; `killall -9 tcpdump` clears one node; `hostssh "killall -9 tcpdump"` from a CVM clears **all nodes**.

## 1.7 Traffic mirroring — a SPAN port inside AHV

**Traffic Mirroring** copies some or all packets from a set of **source ports** to the **vNIC of a guest VM** (inbound, outbound, or bidirectional) — for **security analysis, visibility, troubleshooting, and compliance**. Sources can mix: a **bond port mapped to a virtual switch** (`vs0`, `vs1`…), a **non-bond port mapped to a VS**, an **uplink port assigned to no VS or bridge**, and a **virtual port attached to a VM**.

> [!warning] Mirroring traps
> - The destination VM must run on the **same AHV host** as the sources.
> - **Delete the session before deleting** the destination VM/vNIC, or the session shows an error state.
> - **No mirroring bond members**: for `br0-up` (eth0+eth1) the source is `br0-up`, never eth0/eth1. Mixing source types, or two bonds, in one session *is* fine.
> - **No sessions on a host in maintenance mode.**
> - Moving an uplink to another virtual switch **fails the session silently — no alert is generated**.
> - With **TCP Segmentation Offload**, packets coalesce: **session packet count ≤ uplink count**, but byte counts are close.

Configuration is pure aCLI from a CVM:

```bash
nutanix@cvm$ acli vm.list                                  # destination VM name/UUID
nutanix@cvm$ acli vm.nic_create <vm-name> type=kSpanDestinationNic
nutanix@cvm$ acli vm.nic_get <vm-name>                     # vNIC MAC address
nutanix@cvm$ acli host.list                                # UUID of the host to monitor
nutanix@cvm$ acli net.create_span_session <name> description="text" \
  source_list={uuid=<host-uuid>,type=kHostNic,identifier=<source-port>,direction=<traffic-type>} \
  dest_list={uuid=<vm-uuid>,type=kVmNic,identifier=<vnic-mac>}
nutanix@cvm$ acli net.list_span_session ; acli net.get_span_session <name>
```

When the exam contrasts the two: *which link is active / a VM lost connectivity* → **tcpdump**; *security analysis and visibility into traffic flowing through ports* → **Traffic Mirroring**.

## 1.8 The USE method — a checklist for bottlenecks

With data in hand you need a method; the course adopts Brendan Gregg's **USE method** for analyzing critical resources, as a **custom checklist** for finding bottlenecks: **Errors** = number of error events; **Utilization** = **% of time a resource is busy** over a specified interval; **Saturation** = **accepted requests queued but not serviced**.

> [!important] Errors first
> Investigate **errors before everything** — they may go unnoticed while degrading performance: operations that **fail and retry**, and **devices in redundant pools that fail**.

Problems are often multiple at once, so USE pairs with the **problem statement, workload characterization, and drill-down** methods; some metrics read plainly, others must be judged against **workload requirements and expectations**.

## 1.9 Acropolis failures — how VMHA actually detects a dead host

To read a cluster's behavior during failure, learn its normal failure choreography. **VMHA failure detection** monitors cluster state and acts when an AHV host fails. Every CVM runs an **Acropolis service**; one CVM hosts the **Acropolis leader** (failure monitoring), the rest run **Acropolis workers**. The leader sends **one communication per second** to each host's **`libvirtd`**; if it fails and isn't re-established within **X seconds** (scenario-dependent), VMHA initiates the failure process, with automatic protection against **phantom VMs** so a cluster never runs two copies of one VM. Scenario 3's leader failure has three causes: the **management process on the leader's host fails**, the **host fails completely**, or the **host is network-partitioned**:

| Time | S1 — host unavailable | S2 — host network-partitioned | S3 — Acropolis leader fails |
|---|---|---|---|
| **T-** | Leader health-checks every host's `libvirtd` | same | same |
| **T0** | Leader loses connectivity to a host's `libvirtd` | same | The leader's host becomes unavailable |
| **T20** | Leader starts a **40-second timeout** | same | Remaining hosts **elect a new leader** |
| **T60** | Every CVM's **Stargate blocks I/O** from the lost host; leader waits for acknowledgments | Same block; partitioned VMs can't progress, so it's safe — they **die 45 s after their first failed I/O** | The **new** leader blocks I/O from the old leader's host |
| **T120** | VMs restart on available hosts (leader distributes start requests) | VMs restart | VMs restart |

The S1/S2 subtlety: a partitioned host is alive and can run its VMs, but with I/O blocked it can't touch the virtual disks — so its VMs die **45 seconds after the first failed I/O**, guaranteeing no second copy exists when they restart elsewhere at **T120**.

## 1.10 Common AHV errors — seven failures and the logs that solve them

Logs are the most important evidence, and few matter: on the **CVM**, `/home/data/logs/acropolis.out` (the **Acropolis service coordinates most activities**); on the **host**, `/var/log/libvirt/libvirtd.log`, `/var/log/libvirt/qemu/NTNX--CVM.log`, `/var/log/libvirt/qemu/<vm>.log`. Much of this condenses **KB 8832**.

- **Unreachable host** — *network*: answers pings **same subnet only** → fix **routing**; intermittent → **duplicate IP** (KB 3025); via the **IPMI console**, check `br0`: NICs on the bridge and bonds (KB 8835), active NIC in active/passive bonds (KB 2090). *Boot*: **powered off** (power on via IPMI), **stuck in BIOS** (hardware event log), or **crash loop**.
- **Host in a crash loop** — photograph the **call stack**, search the Support & Insights portal, else engage Support.
- **Unexpected host reboot** — concurrent **upgrades**? **power/overheating events**? Check uptime and last reboot date, the **IPMI event log**, `/var/log/mcelog` (timestamps must match). Run the **`ahv_crash_file_check`** NCC check: core dumps land in `/var/crash` subfolders named with the **crash date/time**.
- **Unexpected guest VM reboot** — eliminate in order: **host didn't reboot**; hosts reachable; **guest OS supported** (compatibility matrix); **`cluster_services_status`** NCC check (CVM services stable); guest logs (Windows System/Application event logs; Linux `/var/log/messages`, `messages.*.gz`); **QEMU log signatures**; only then `acropolis.out` **on the leader** + `/var/log/libvirt/qemu/<vm>.log` on the VM's host.
- **Inability to perform VM management actions** (Prism/acli) — usually the **Acropolis service**: read `acropolis.out` on the affected host **and the leader**, hunting **`Traceback (most recent call last)`** — the stack-trace signature of a sick Acropolis.
- **Stuck VM migration** — usually **slow, not stuck** (KB 3810).
- **Failed live migration, Jumbo frames** — physical switches not configured for the **higher MTU** (KB 10180).

## 1.11 Dashboards — the at-a-glance layer

[[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] documented the widget mechanics; AAPM re-confirms the behaviors worth having cold: dragging a widget **swaps** it with the target (nothing else moves); deleting shifts widgets **below it in the same column up one place, never horizontally** (blank spaces can remain); new widgets land **at the very end, ignoring blank spaces**; **Reset Dashboard** removes additions, restores deletions, reverts positions; the **+ Add Widgets** catalog groups are **Custom, Virtual Infrastructure, Hardware, Activity, Operations, Nutanix Data Recovery**. **Custom dashboards** (**Manage Dashboards → New Dashboard**) start **completely empty** — the course builds **PC VM Performance** from three Custom Chart widgets for the Prism Central VM (**ABC-VM**): **Hypervisor CPU Usage (%)**, memory, disk. That's also the exam answer for "quickly view PC VM performance across clusters": a custom dashboard, not the Health dashboard and not a per-VM metrics page.

## 1.12 Alerts and alert policies

The **Alerts dashboard** (Infrastructure application → **Entities > Activity → Alerts**) summarizes alerts **across all registered clusters**: color-coded severity, description, timestamp, entities; an alert opens its **details page** with summary, **possible causes and resolution guidance**. Policy changes in Prism Central apply to **all clusters under management** (**per-cluster exceptions** possible), and custom policies can target any entity (**VM, cluster, host, container**) — **one metric** each, with **warning and alert values**. The gem is **alert-driven root cause analysis**: per alert, Prism lists **probable causes and the most likely resolution**, with steps, items to review and logs to examine — some include a **performance chart where a bell marks the moment the alert fired**, so you can check whether the suggested metric was actually in violation then.

The **Alert Policies** views: **User Defined** (custom), **System Defined** (out-of-box defaults), **External Defined** (created by applications through the Nutanix API — **view only, never modify**).

> [!info] Prism Element vs Prism Central
> PE supports custom views and filters; **grouping by cluster, severity and impact type is unique to PC**. PE keeps one dashboard with Alerts / Alert Policies / Events tabs; PC has **separate Alerts and Events dashboards**, policies reachable from Alerts.

**Modifying system-defined policies**: List tab → **Alert Policies → System Defined** → click a name → **Update Policy**. Knobs vary: *"/home partition usage on a file server VM higher than threshold"* allows **critical, warning, or both** plus **cluster exceptions**; *"Advanced Networking Controller is not Healthy"* is **critical-only** but offers **auto-resolve**.

> [!warning] Auto-resolve is cosmetic
> It **resolves the alert message only**; the underlying issue still needs a playbook, an admin, or built-in self-healing. Your edits: severity checkboxes (unchecking disables those alerts), the **Auto Resolve** toggle, and **exceptions** excluding clusters.

**Creating custom policies**: **User Defined → Create Alert Policy** — entity types **VM, cluster, host**; one policy can cover all entities sharing criteria; create, update, delete, enable, disable at will.

> [!example] The worked policy — "VM CPU Usage"
> Watch **CPU usage of all VMs in all clusters**: **Entity Type = VM**, **Entity = All VMs**, **Metric = CPU usage** (name auto-generates; description optional), **Impact Type = Performance** — a context descriptor for whoever resolves the alert. **Enable policy** on; **auto-resolve deliberately off**, so anomalous VMs get investigated before their alerts clear. The numbers: anomaly alerts = **Warning**; **ignore all anomalies between 0 and 70%**; static threshold **critical if > 90%** sustained **10 minutes or more**. Finer limits exist (upper/lower bounds for critical, warnings at other limits) but aren't needed here. **Save.**

![[02_create-alert-policy-v2.png]]

## 1.13 The Analysis dashboard — correlation central

[[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] built charts here; AAPM sharpens the framing. The view stacks **every chart in time sync**, with **all alerts and events above the stack as colors and counts**; click any chart at a point in time and a **vertical line stretches through all of them** — one-click correlation. The rightmost column summarizes alerts and events without leaving the page; charts are customizable in number and size, and **each exports to CSV or JSON**.

Open it via **Entities > Analysis** in the **Intelligent Operations** application; it reopens your **last session** — first contact is the system-generated **Untitled Session** (ECA's text calls the same object the "Analysis Session"), holding just the **Alerts and Events monitor**. The **Actions** menu edits session details, **downloads or emails the report in CSV and/or PDF**, and **saves the session as a report configuration**. The **Alerts and Events** pane (top right) tabulates critical/warning alerts — red/yellow, most recent first, default-grouped by **Entity Type** (Prism Central VM, Cluster, Host, VM, Remote Site, Volume Group; regroupable by **Impact or Severity**) — and events in the three familiar categories: **User Action, Behavioral Anomaly, System Action**. The **Range** selector applies to **every chart**: **3 hours, 6 hours, 1 day, 1 week, 1 month, 3 months**, plus **Custom Range** (start/end date and time).

![[02_Analysis Dashboard copy.jpg]]

The chart taxonomy is unchanged from ECA 09: a **metric chart** is **one metric × one or more entities of the same type** (CPU of all CVMs); an **entity chart** is **many metrics × one entity** (CPU and memory of one VM). The **Add Chart** dialog defines several at once (**+ Add Another Chart** — the course adds all-CVMs **CPU usage (%)** plus all-guest-VMs CPU in one pass), and the **checkboxes under a chart prune** which entities draw.

> [!example] Events → chart → confirm
> The course powers on a few VMs and watches new events appear — **memory-related behavioral anomalies** on **KA-VM-CLONE**. Both charts measure CPU, so they show nothing relevant; instead of building a new chart, **options icon → Edit**, switch the metric to memory, **Update**. Hovering at the event's timestamp shows KA-VM-CLONE's memory stepping up — **not alert-worthy, but enough to explain the anomaly**. Charts plus alerts/events: identify, understand, remediate.

## 1.14 Reports — scheduled evidence for people who don't log in

[[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] covered report mechanics; keep the numbers sharp. **Intelligent Operations > Reports** lists **18 out-of-the-box reports** tagged **System** (VM Network Summary, VM Performance Summary, Environment Summary, Cluster Efficiency Summary…) with owner, import status, schedule, run frequency and last update. A report's details page offers **run / edit / clone / share / delete**; an **instance** can be resent (if email is configured) or deleted, and finished reports download as **PDF or CSV** from the **Download** column.

**Custom reports** start at **+ Report Configurations** → **New Report**: name it (pencil icon), then add **views** — **predefined** (licensing, alert details, runway, and the four efficiency profiles **inactive, constrained, overprovisioned, bully** from [[Nutanix/ECA/12_Performance_Troubleshooting|ECA 12]]) or **custom** (your own charts, e.g. physical resource consumption across hosts). Blocks drag into any order; the course's **Runway and Reclamation Report** uses six predefined views — **CPU/memory/storage runway + potential CPU/memory/storage reclaim** — with runway views previewing as **line charts**.

**Report Settings** (optional — defaults still run, view and download) holds six tabs: **Appearance** (logo, cover color, header color, copyright), **Add Schedule** (daily/weekly/monthly/yearly, generation time, data duration, user impersonation), **Email Settings** (recipients; subject and body **can't be edited directly — only prepended/appended**), **Report Retention**, **Report Format** (**PDF, CSV or both**), **Time Zone** (**default UTC**). **Reset to Default** restores all tabs.

> [!important] Report retention (ECA 09 made you memorize these too)
> **Number of Instances: max 25** — generating a 26th **deletes the oldest**. **Time Duration: max 3 months.** **Do not retain** keeps none. **Default: 10 instances.**

## 1.15 VM metrics — three PC paths, two PE tabs, one API

"The cluster is fine but *this* VM is slow" is the most common ticket, so the module ends at the VM. In **Prism Central**, from the VMs dashboard **List** view: **click a VM's name** → its **Metric widget** shows the **average for the last 15 minutes**; the details page's **Metric tab** exposes **all 23 metrics** for that VM (add any of them to the Analysis dashboard or a session); or use the **Metric tab's drop-down on the List view** to display one metric for **every VM this PC manages**.

In **Prism Element** (VMs dashboard → **Table** view → click the VM, below the **Action** links): the **VM Performance tab** shows **storage performance for the last 3 hours** alongside CPU and memory; the **I/O Metrics tab** breaks down performance **at a chosen point in time** (click inside the **Avg I/O Latency** graph), the tool for **characterizing the I/O a VM drives**.

For scripts, VM performance metrics come from the **v1 API — Prism Element only**:

```bash
GET https://{{cluster_ip}}:9440/PrismGateway/services/rest/v1/vms/cd2c7b17-68b9-4670-866fdd27e2b69804
```

— to the **cluster VIP** on **port 9440** (same port as v2.0/v3), naming the VM by **UUID**. The response carries the VM's name (here `Windows2016-Metrics`) and, the important part, its **stats section — the list of performance-related metrics**.

## Key takeaways

- Performance is **subjective until defined narrowly**; measurements only matter when **user workloads are impacted**.
- **NCC**: statuses **PASS/FAIL/WARN/INFO/ERR**; **PE = web console + CLI, PC = CLI only**; pre-maintenance gate = latest NCC, critical alerts cleared, **Data Resiliency Status = OK**, `ncli cluster get-domain-fault-tolerance-status type=node` ≥ **1**; after remediation, **re-run the failed/warning checks**.
- Config validation: DB containers = **compression (zero delay), no dedup, no EC**; Files container **`Nutanix_<name>_ctr`**, Objects **`objectsd…`/`objectsm…`**; Files **4 client / 5 storage IPs per file server**, Objects **2 public / 10 storage per AZ**; every cluster keeps its own **SMTP alerts**.
- `tcpdump` (default on AHV): pNIC + tap, **both directions default**, `-Q in|out`, cron needs **`-C`/`-W`**, cleanup `hostssh "killall -9 tcpdump"`. Traffic Mirroring: `kSpanDestinationNic` + `net.create_span_session`; **no bond-member sources**, destination **same host**, **delete the session before the VM**.
- **USE = Errors → Utilization (% busy) → Saturation (queued, unserved)** — errors first.
- VMHA: leader → `libvirtd` **once per second**; **T20** timeout/election, **T60** Stargate **I/O block**, **T120** VM restarts; partitioned-host VMs die **45 s after the first failed I/O**.
- AHV failures: `/home/data/logs/acropolis.out` is the key log; **`Traceback (most recent call last)`** = sick Acropolis; NCC checks **`ahv_crash_file_check`**, **`cluster_services_status`**; KBs **8832 / 3025 / 8835 / 2090 / 3810 / 10180**.
- The fabric: alert policies are **user/system/external defined**, **auto-resolve only clears the message** (worked policy: ignore 0–70%, warn >70%, critical >90% for 10 min); Analysis = **Untitled Session**, **metric vs entity charts**, export **CSV/JSON**; reports = **18 built-in, retention 25 / 3 months / default 10, PDF+CSV, UTC**; VM metrics = **23 metrics**, **15-min average widget**, **v1 API on port 9440 (PE only)**.

## Test yourself (course knowledge checks)

1. **Nutanix Support asks that logs be collected and uploaded directly to an FTP server. Which interface supports this?**
   - ☐ Prism Central
   - ✅ Prism Element
   - ☐ VM Dashboard
   - ☐ Health Dashboard

   *NCC — including log collection/upload — runs from the Prism Element web console (plus the CLI); PC has no NCC web interface.*

2. **Match the NCC outputs with their status types.** *(The drag-and-drop pairs didn't survive extraction — only the status tiles did, PASS marked correct. The mapping being tested:)*
   - ✅ **PASS** — tested aspect healthy; no action required (also when not applicable)
   - ☐ **FAIL** — unhealthy; **immediate action**, or the cluster may become unavailable
   - ☐ **WARN** — unexpected value; investigate and resolve ASAP
   - ☐ **INFO** — expected value that can't be judged PASS/FAIL; may carry a recommendation

   *The fifth status, **ERR** — the plugin failed to execute, a check error rather than a cluster error — wasn't offered.*

3. **After remediating a series of failed NCC checks, how do you confirm the problem is resolved?**
   - ☐ Add a custom widget to the Home dashboard to monitor NCC status.
   - ☐ Create a playbook to monitor the cluster.
   - ✅ Re-run NCC and look for failure/warnings.
   - ☐ Create a custom alerts dashboard to track cluster-wide performance issues.

   *The Run Checks dialog's failed/warning option exists exactly for this: remediate, then re-run the failing checks.*

4. **A host has multiple network links and the active one is unknown; a production VM on it lost connectivity. Which feature inspects the traffic?**
   - ☐ Traffic Mirroring
   - ☐ IGMP Snooping
   - ✅ tcpdump
   - ☐ Jumbo Frames

   *`tcpdump` ships with AHV and captures on physical NICs and tap interfaces — the tool for the active link and a VM's traffic.*

5. **An administrator must perform security analysis of network traffic and wants increased visibility into traffic flowing through various ports. Which feature supports these tasks?**
   - ✅ Traffic Mirroring
   - ☐ IGMP Snooping
   - ☐ RSS VirtIO-Net Multi-Queue
   - ☐ Jumbo Frames

   *Traffic Mirroring copies source-port packets to a destination VM's vNIC — built for security analysis, visibility, and compliance.*

6. **Three clusters connect to one Prism Central; the administrator wants to quickly view the performance and resource utilization of the Prism Central VMs. What's the move?**
   - ☐ Create an Analysis session that correlates VM resource utilization with cluster-level alerts and events.
   - ✅ Create a custom dashboard in Prism Central that displays the CPU and memory utilization of the Prism Central VMs.
   - ☐ View the Health dashboard to view the performance and resource utilization of the VMs.
   - ☐ View the Metrics page for a specific VM on the VMs dashboard.

   *The course builds exactly this ("PC VM Performance") — custom dashboards start empty and take Custom Chart widgets.*

7. **Refer to the exhibit — an alert policy. In which scenario will the cluster generate a critical alert?**
   - ☐ Only when CPU usage exceeds 40%
   - ☐ Only when CPU usage exceeds 50%
   - ✅ Only when CPU usage exceeds 60%
   - ☐ Only when CPU usage exceeds 70%

   *The exhibit's static threshold was Alert Critical If > 60% — a static-threshold critical fires only when the metric crosses that line.*

8. **The administrator wants to correlate performance data/charts with cluster alerts and events. Which Prism Central dashboard does this?**
   - ☐ Planning dashboard
   - ☐ Health dashboard
   - ☐ Reports dashboard
   - ✅ Analysis dashboard

   *The Analysis view stacks time-synced charts beneath the alerts-and-events strip, and a click drops a vertical line through every chart.*

9. **Team leads want a weekly cluster performance report in PDF format. Does Prism Central support this?**
   - ☐ Yes, Prism Central allows you to publish reports as PDF, CSV, and XLS files.
   - ☐ No, Prism Central only allows you to publish CSV reports.
   - ☐ No, Prism Central only allows publishing as editable documents (DOCX/DOC), but the admin can create a PDF themselves.
   - ✅ Yes, Prism Central allows you to publish reports as both PDF and CSV files.

   *The Report Format tab offers PDF, CSV or both, and Add Schedule handles "weekly". No XLS, no DOCX.*

10. **Refer to the exhibit — the VM GPU Summary report's schedule. How often will the report run?**
    - ✅ Weekly, Friday at 9:00 am
    - ☐ Weekly, Monday at 9:00 am
    - ☐ Monthly, Monday at 10:00 am
    - ☐ Monthly, Friday at 10:00 am

    *Add Schedule combines a frequency (weekly) with a day of week and generation time — the exhibit showed Friday at 9:00 am.*

---

Next chapter: [[Nutanix/AAPM/02_Storage_Features|02 — Storage Features]], where we go deep inside AOS storage.
