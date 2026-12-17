---
tags: [nutanix, troubleshooting, alerts, anomaly-detection, inefficient-vms, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 12 "Investigating and Remediating Performance Issues"
---

# Chapter 12 — Investigating & Remediating Performance Issues

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/11_Maintenance_and_Upgrades|11 — Maintenance & Upgrades]]

**In this chapter** — the last technical chapter of the course — we close the loop: something is *slow*, and you get to say why. We'll build a monitoring **alert policy** (with behavioral-anomaly bands and static thresholds), configure **alert emails** without drowning anyone, learn the difference between alerts and **behavioral anomalies** (and how the system learns "normal"), add the NCC checks used for troubleshooting DR/LCM/security, meet the benchmarking tools (**Fio**, **IOmeter**) with their Nutanix-specific pitfalls, and finally profile the **four inefficient-VM types** — bully, constrained, over-provisioned, inactive — with their exact thresholds and remedies. The chapter ends with the human skill: how to *frame* a performance case so it's solable — the same questions Nutanix Support would ask you.

---

## 12.1 Alerts vs events vs anomalies — the taxonomy

Chapter 9 introduced the dashboards; here's the conceptual layer. An **alert** is the system saying "this condition, defined by a policy, is happening — act". An **event** is anything noteworthy that happened (a user action, a system action, a behavioral anomaly) — **events may be minor occurrences that aren't persistent or significant enough to become alerts**. And a **behavioral anomaly** is the interesting middle case: a sudden deviation from a metric's learned *normal band* — temporary, below alert thresholds, but worth noticing.

The **Alerts dashboard** (PC: Infrastructure → Entities) groups by source entity, impact, severity, status, cluster, first and most-recent occurrence; **Group By severity** reorganizes into **Warning / Info / Critical** tabs. Custom views can add columns like *Acknowledged By* or *Resolved At*; PE differences: **grouping by cluster/severity/impact is PC-only**, and PE keeps alerts, alert policies and events on a single dashboard.

Each alert's details page carries the whole troubleshooting kit: the source entity, severity, impact, a link to a **relevant Nutanix KB** when one exists, the description, and — the part you actually came for — **potential remediation steps**, plus **Acknowledge** ("I'm on it") and **Resolve** ("it's fixed") buttons.

## 12.2 Alert policies — teaching the system your thresholds

The **Alert Policies** views come in three flavors: **User Defined** (your customs), **System Defined** (editable within limits: severity choices, **auto-resolve**, per-cluster exceptions), and **External Defined** (created via the API by external apps — **view-only**).

Building a custom policy (the course's worked example — *VM CPU usage*): entity type **VM** → All VMs → metric **CPU usage** → impact type **Performance** → enable. Then the two trigger mechanisms, which can coexist:

- **Behavioral anomaly band** — "alert on every anomaly" at **Warning** severity, but **ignore anomalies between 0 % and 70 %** (only anomalies *above* 70 % fire).
- **Static threshold** — "alert **Critical** if CPU **> 90 % for 10 minutes or more**" — upper/lower bounds configurable separately for critical and warning.

> [!warning] Auto-resolve is cosmetic
> Enabling **auto-resolve** closes the *alert message* — it does **not** remediate the underlying issue. Real remediation needs a playbook (chapter 04's X-Play), an administrator, or the cluster's own self-healing.

**Alert emails** (Settings → Alerts and Notifications → Alert Email Configuration): PC emails are **in addition to** any per-cluster PE emails — to avoid duplicates, disable the customer-notification copy *in PE* on those clusters (keep the Nutanix support copy). PC requires an **SMTP server** and is **not enabled by default**. Options: email on every alert, a **daily digest**, skip-if-empty (all three on by default) + recipients; the **Custom Settings** tab routes by severity × impact × cluster × key phrases to different recipient sets.

## 12.3 Behavioral anomalies — how "normal" is learned

This mechanism deserves a moment of respect, because it's what makes Prism's monitoring feel magical. For key metrics, the system **publishes baseline values daily**, then **measures usage every five minutes** and compares against the learned band. Values outside the band are flagged as **behavioral anomaly events** — not alerts, but a running diary of "unusual for this cluster".

The anomaly event's **Actions** menu is unique to this event type (know these three for the exam):

- **Add to Analysis** — pushes the relevant chart (e.g. controller I/O bandwidth) onto the **Analysis dashboard**,
- **Select Analysis Session** — correlates metrics with alerts and events in a saved session (chapter 09),
- **Alert Setting** — jumps into the Create Alert Policy dialog to codify "if this happens again, page someone".

The investigative instinct the course teaches: an anomaly **not severe enough to alert** can still be the first symptom — repeated occurrences on the same entity deserve a look (a VM periodically spiking controller I/O bandwidth *is* a pattern even if no alert ever fires).

## 12.4 NCC checks for troubleshooting

The NCC toolkit (chapter 10) includes purpose-built checks for the exact trouble domains of this chapter — the matching exercise from the course:

| Check | Verifies | KB |
|---|---|---|
| `availability_zone_check` | The **AZ configured in a protection policy is accessible** | 5685 |
| `attached_vm_vg_protection_check` | VMs and their **VGs have different protection types** | 13040 |
| `recovery_plan_entities_protection_check` | **At least one entity in a recovery plan is protected** | 5795 |
| `protection_rule_max_entities_per_category_check` | A **category linked to a protection policy** doesn't exceed the recovery plan's recoverable maximum | 6306 |
| `test_hosts_in_maintenance_mode` | (LCM pre-check) any host in MM | 4584 |
| `secure_boot_check` | **Secure Boot configured and running on all nodes** | 8193 |
| `check_cvm_ssh_security` | Cluster uses Nutanix SSH security settings (lockdown, level) | 14104 |

Plus the hardware collector (output to `/home/nutanix/data/hardware_logs/`):

```bash
nutanix@cvm$ ncc hardware_info show_hardware_info --cvm_ip=Controller_VM_IP_addresses
```

**LCM troubleshooting** in brief: upgrade anatomy is *pre-checks → stage → migrate services/data → reboot → verify* (KB 6945); failure classes are download failures (URL unreachable), pre-check failures (reason shown in UI), framework errors (**`LcmRecoverableError`, `LcmOpsError`, `LcmLeadershipChange`** in logs), XC-platform iDRAC/PTAgent issues, and dark-site inventory mismatches. Master references: **KB 4409** (LCM troubleshooting), **KB 4584** (pre-checks), **KB 7536** (FAQs). One security-side constant: **port 22 (SSH) cannot be modified** — node-to-node, PULSE and alert traffic depend on it (PPSM; KB 3077).

## 12.5 Benchmarking: Fio and IOmeter

When *you* have to prove the storage is (or isn't) the problem, you benchmark — and on Nutanix, naive benchmarks lie. The failure modes are specific:

**Fio (Linux)**: use **random data** (the compression algorithm makes non-random data unrealistically fast — a file of zeros is every storage vendor's best friend); defeat OS caching (you're testing storage, not RAM); target the right disk (wrong target = **data loss**); match the production workload (block size, random vs sequential, read/write ratio, working set); **use a new vDisk** (an old one may have been **down-migrated to HDD** on hybrid clusters — chapter 05 tiering); know your platform type (hybrid/metro/all-flash ± NVMe). Reference: **KB 12075**.

**IOmeter (Windows)**: worker threads = **number of vCPUs** on the tested VM, all configured identically, same disk; working set = production-size or **≥ 16 GB**; outstanding I/Os matched to block size/hardware; **write pattern set to random** (same compression trap); formatted filesystem vs raw device depending on what the application uses; watch the **Dynamo.exe** process for errors. Known issue: **full-random write pattern fails on Windows Server 2016 / 2012 R2** (KB 12561).

And when Support wants the full picture: **`collect_perf`** from a CVM (KB 1993).

## 12.6 The four inefficient-VM profiles

Now the chapter's centerpiece — the taxonomy of misbehaving VMs, with exact thresholds. Find them via the **VM Efficiency widget** (main dashboard), the cluster's **Capacity** tab, the VM dashboard's **Anomalies** widget, alerts, Analysis charts, or NCC's resource checks (KB 2733).

![[12_Identifying-Problematic-or-Inefficient-VMs.jpg]]

| Profile | Symptom | Thresholds | Remedy |
|---|---|---|---|
| **Bully VM** | Steals resources from neighbors | **> 1 hour** of any: CPU ready **> 5 %**, memory swap **> 0 kbps**, or **Stargate CPU > 85 %** | **Limit its CPU and memory** |
| **Constrained VM** | Starving — not enough resources | Past **21 days**: CPU **> 90 %** (moderate) / **95 %** (severe); CPU ready > 5 %/10 %; memory > 90 %/95 %; memory swap > 0 kbps | **Increase CPU and/or memory** (hot-add works — chapter 04) |
| **Over-provisioned VM** | Wastefully oversized | Past **21 days**: CPU **< 50 %** / **< 20 %** with ready < 5 %; memory < 50 % / < 20 % with swap = 0 | **Remove resources — VM must be powered OFF** |
| **Inactive VM** | Dead or zombie | **Dead**: powered off ≥ **21 days**. **Zombie**: powered on but **< 30 total R/W I/Os** and **< 1000 bytes/day** for 21 days | **Archive or delete** |

Two operational notes that pair with chapter 04: adding resources is hot; **removing requires a power-off**; and **playbooks** can automate the whole detect→snapshot→resize→notify cycle. The **Capacity Runway** (chapter 09) will recommend either *fix inefficient VMs* or *add a node* — check here before buying hardware.

## 12.7 High CPU: ask *where* first

"High CPU" means three different problems depending on where you see it — a question worth asking before touching anything:

- **CVM** → can impact the VMs on one node **or the whole cluster**;
- **Hypervisor (host)** → generally impacts **VMs on that node**;
- **User VM** → impacts **only its own application**.

Then the diagnostic questions (KB 2345): constant or **periodic** (periodic spikes = antivirus or backup schedules)? Some or all hosts/VMs? Since when — recent updates? Is the **sizing right**?

## 12.8 Framing the case — the Support-grade checklist

Finally, the human protocol — the questions that turn "it's slow" into a solable case (KB 1995):

- What are the issues/concerns, and what are the **performance expectations** (an IOPS number, a latency threshold — what defines success)?
- Is it isolated to specific **applications, VMs, vDisks, hosts, CVMs** — with IDs and locations?
- Constant or intermittent? If intermittent — reproducible? At what times? Best window to capture?
- What's the **business impact**?
- How and where is it being **measured**?
- When did it start? Did the workload previously run on **non-Nutanix hardware** — with comparable CPU/memory/SSD sizing?
- Recent **changes or upgrades** in the environment?
- Any **corollary events** logged on participating devices? Any **non-default parameters** set?
- If a load generator is involved (vdbench, IOmeter): do its parameters **mimic the intended workload**?

## Key takeaways

- **Alerts** = policy conditions with remediation steps; **events** include user/system actions and **behavioral anomalies** (daily baselines, **5-minute measurements**, "normal band" deviations below alert threshold).
- Custom alert policies combine **anomaly bands** (ignore 0–70 %) and **static thresholds** (> 90 % for 10 min). **Auto-resolve closes the message, not the problem.**
- NCC troubleshooting checks map to domains (DR policies, LCM MM, Secure Boot, SSH security); **port 22 is untouchable**.
- Benchmarks: **random data, no caching, new vDisk**, production-like parameters; IOmeter threads = vCPUs, ≥ 16 GB working set.
- **Bully → limit; Constrained → add (hot); Over-provisioned → remove (powered off); Inactive/Zombie → archive/delete.** Thresholds: bully 1-hour ready > 5 %/swap > 0/Stargate > 85 %; the others 21-day windows.
- Frame cases with expectations, isolation, reproducibility, measurements, history, changes.

## Test yourself (course knowledge checks)

1. **Continually monitor engineering VMs' CPU and simplify identifying issues?** → ✅ **Create an alert policy for CPU usage with custom warning/critical thresholds.**
2. **Policy exhibit (disk usage, 90 %, 10 minutes)?** → ✅ Fires when **disk usage of the ABCDepartment:Finance VMs exceeds 90 % for more than 10 minutes**.
3. **Which profile identifies an oversized VM?** → ✅ **Over-provisioned VM.**
4. **Check matching?** → ✅ `availability_zone_check` = "AZ configured in the Protection Policy is accessible" (see the full table above for the rest).
5. **Profile ↔ solution matching?** → ✅ Bully → **limit CPU/memory**; Constrained → increase; Over-provisioned → remove excess; Zombie → **archive or delete**.

---

**That's the course.** You've gone from *what HCI is* to running, protecting, securing, migrating, monitoring, maintaining and troubleshooting a Nutanix platform. Next stop on the certification trail: the **NCP-MCI 6.x** exam (see [[Nutanix/ECA/ECA|the course index]] for pointers), and when you're ready to go deeper, the follow-on **AAPM** course slots right in as [[Nutanix/Nutanix|the hub's]] next track.
