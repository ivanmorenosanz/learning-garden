---
tags: [learning, high-availability, ha, reliability, distributed-systems]
created: 2026-11-29
updated: 2026-12-17
source:
  - https://pve.proxmox.com/pve-docs/chapter-ha-manager.html
  - https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_high_availability_clusters/index
---

# High Availability

> Up: [[Core Knowledge/Core Knowledge|Core Knowledge Hub]] · Related: [[Monitoring/Splunk/Splunk|Splunk & Monitoring]]

High availability is the discipline of keeping a service usable despite failures. It combines redundancy, failure detection, automatic recovery and safe data handling. The goal is not to prevent every failure; it is to make failures survivable and measurable.

This track starts with the concepts that determine whether a design is truly HA: **RTO, RPO, failure domains, quorum, fencing, state replication and active/passive versus active/active**. The chapters then apply those concepts to a small single-node Proxmox home lab.

---

## Learning path

| # | Note | Time | You will be able to… |
|---|---|---:|---|
| 1 | [[01_HA_Fundamentals\|01 — Availability, failure domains, quorum and HA patterns]] | 25 min | Explain why a backup is not HA, calculate downtime budgets, distinguish RTO from RPO, and evaluate active/passive and active/active designs |

---

## How to use this track

Read the chapter top-to-bottom before designing a cluster. The chapters use a worked example to show why a second service on the same physical host is not enough, why shared storage gates Proxmox HA, and why a local JSON file prevents safe active/active operation.

Next: [[01_HA_Fundamentals|01 — Availability, failure domains, quorum and HA patterns]].