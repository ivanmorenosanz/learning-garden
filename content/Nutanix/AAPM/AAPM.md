---
tags: [nutanix, hci, prism, ahv, aos, learning, hub, index]
created: 2026-11-18
updated: 2026-12-17
source:
  - Nutanix University — Advanced Administration & Performance Management (AAPM) Online 6.10 (~22 h)
---

# Nutanix AAPM — Advanced Administration & Performance Management (6.10)

> Up: [[Nutanix/Nutanix|Nutanix & HCI Hub]] · Prerequisite: [[Nutanix/ECA/ECA|Nutanix ECA]] · Related: [[Citrix/Citrix|Citrix & VDI Hub]]

This is the complete study track distilled from the **Nutanix University AAPM Online 6.10** course — the advanced deep dive for experienced Nutanix administrators, and the follow-on to [[Nutanix/ECA/ECA|ECA]]. Where ECA taught you to *operate* the platform (create, protect, monitor, upgrade), AAPM teaches you to *understand* it well enough to optimize it: what actually happens on the I/O path, how the network should be designed, how security and DR really work — and how to prove where a problem lives when something is slow. Like the ECA track, it is written as a **learning book**: read the chapters in order, because each one builds on the previous one and points forward to the next.

- **Course:** AAPM Online 6.10 · English · e-learning · **12 modules** — a 35-second intro video, **9 content modules** (course modules 2–10 = chapters 01–09 below), an **ungraded final assignment** (answer every question; no passing score) and a feedback survey
- **Software versions:** AOS 6.10 · Prism Central 2024.1.0.2
- **Prerequisites:** ECA training or an **NCP-MCI** certification, traditional virtualization/storage background, comfort with the Linux CLI
- **Certification:** AAPM maps to the **NCM-MCI 6.10** exam (Nutanix Certified Master – Multicloud Infrastructure). Nutanix's own guidance: the course material covers **70–80% of the exam** — the rest comes from independent study and hands-on experience.

> [!tip] Chapter numbering vs course module numbering
> The course's *content* modules are numbered 2–10 (module 1 is the intro video). The track's chapters are numbered **01–09** in course order. Image file prefixes in [[Nutanix/AAPM/images/README|images/]] keep the **course module numbers** (`02_*`…`10_*`), so a screenshot of the storage module is `03_...png` even though it illustrates chapter 02.

---

## How to read this track

The course itself is organized in six arcs, and the chapters follow them:

1. **Diagnose** (chapter 01): before tuning anything, learn to find the problem — health checks, config validation, packet capture, the USE method.
2. **Storage** (chapter 02): inside the Distributed Storage Fabric — constructs, the I/O data path, resiliency, and every space/performance optimization AOS offers.
3. **Networks** (chapters 03–04): the physical design (switches, bonds, leaf-spine) and the virtual overlay (Flow Virtual Networking, VPCs, gateways).
4. **VMs** (chapter 07): sizing vCPU/vRAM, CVM and Prism Central resources, vNUMA, GPUs, and programmatic provisioning.
5. **Security** (chapters 05–06): hardening the cluster itself (STIG, SCMA, IAM, encryption) and microsegmenting workloads with Flow Network Security.
6. **Survive** (chapters 08–09): business continuity theory — RPO/RTO, ransomware, web-scale protection — then implementing Nutanix DR end-to-end.

Each chapter ends with **Key takeaways** and the **course knowledge checks with the correct answers marked** — running through all of them is a full practice exam for the NCM-MCI. Callout boxes flag exam-critical values (`[!important]`), practical advice (`[!tip]`) and traps (`[!warning]`). Course diagrams live in [[Nutanix/AAPM/images/README|images/]].

## The chapters

| #   | Chapter                                                                   | The storyline in one line                                                                                                                                                                                                                                                      |
| --- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 01  | [[Nutanix/AAPM/01_Analyzing_Problems\|Analyzing Problems]]       | The diagnostic method: NCC and cluster validation, `tcpdump` and traffic mirroring, the USE method, Acropolis service failures — and the alerts, charts, reports and VM metrics that turn raw data into a case file                                                            |
| 02  | [[Nutanix/AAPM/02_Storage_Features\|Storage Features]]           | Inside the AOS I/O path: pools, containers, extents and the data path itself — then resiliency (RF, block/rack awareness) and the efficiency stack (thin provisioning, cloning, dedup, compression, EC) plus the performance accelerators (ILM, data locality, vDisk sharding) |
| 03  | [[Nutanix/AAPM/03_Network_Optimization\|Network Optimization]]   | The physical side: choosing switches, the recommended designs (leaf-spine, MLAG/LACP), every AHV bond mode, and reading the network configuration in Prism                                                                                                                     |
| 04  | [[Nutanix/AAPM/04_Overlay_Networks\|Overlay Networks]]           | Flow Virtual Networking: GENEVE overlays, VPCs and subnets, external gateways (NAT and No-NAT), floating IPs, static routes and network policies                                                                                                                               |
| 05  | [[Nutanix/AAPM/05_Cluster_Security\|Cluster Security]]           | Hardening the plane: STIGs and SCMA, Prism Central authentication with SAML IdPs, IAM, segmenting CVM traffic, Security Central, the encryption portfolio and audit logging                                                                                                    |
| 06  | [[Nutanix/AAPM/06_Flow_Network_Security\|Flow Network Security]] | Microsegmentation in practice: the FNS Next-Gen architecture, the category taxonomy, and the policy model — four current-generation types (Application, Isolation, VDI, Quarantine) plus Next-Gen Shared Services — built step by step                                                                                 |
| 07  | [[Nutanix/AAPM/07_VM_Performance\|VM Performance]]               | Right-sizing the workloads: vCPU/vRAM rules, CVM memory, Prism Central scale-out, vNUMA, GPU passthrough/vGPU with live migration, storage/network tuning — and provisioning via REST, aCLI and PowerShell                                                                     |
| 08  | [[Nutanix/AAPM/08_BC_and_DR\|BC and DR]]                         | The theory of survival: RPO/RTO and data protection trends, the BC portfolio, snapshots/clones and web-scale protection, self-service restore, third-party backup integration and the best-practice checklist                                                                  |
| 09  | [[Nutanix/AAPM/09_Implementing_DR\|Implementing DR]]             | The practice: protection domains and remote sites, Availability Zone pairing, protection policies, recovery plans, failover and failback — plus ransomware defense and troubleshooting DR itself                                                                               |

## What AAPM adds over ECA

| ECA gave you… | AAPM takes you into… |
|---|---|
| The Analysis dashboard, NCC and the four inefficient-VM profiles ([[Nutanix/ECA/09_Performance_Monitoring\|ECA 09]], [[Nutanix/ECA/10_Health_Monitoring\|10]], [[Nutanix/ECA/12_Performance_Troubleshooting\|12]]) | A full diagnostic method — packet captures, traffic mirroring, the USE method, Acropolis failure modes (ch. 01) |
| Containers, RF and dedup/EC at operator level ([[Nutanix/ECA/05_Cluster_Storage\|ECA 05]]) | The I/O data path itself: extents, Stargate internals, RF1 trade-offs, ILM, vDisk sharding, Flash Mode (ch. 02) |
| OVS bridges, bonds and VLAN subnets ([[Nutanix/ECA/02_Cluster_Networking\|ECA 02]]) | Physical design choices (leaf-spine, MLAG, bond-mode selection) and the full overlay stack with VPCs and gateways (ch. 03–04) |
| Flow policy basics and DARE ([[Nutanix/ECA/07_Security\|ECA 07]]) | SAML/IAM, SCMA hardening, Security Central, encryption portfolio — and the complete Flow Network Security policy system (ch. 05–06) |
| The VM wizard, templates, quotas ([[Nutanix/ECA/04_Creating_and_Managing_VMs\|ECA 04]]) | vNUMA, GPU features, CVM/PC sizing and API/CLI/PowerShell provisioning (ch. 07) |
| The RPO ladder and Nutanix DR concepts ([[Nutanix/ECA/06_Data_Protection_and_DR\|ECA 06]]) | The complete BC/DR design space, then a full implementation walkthrough with recovery plans and failover/failback (ch. 08–09) |

---

## Exam Pointers (NCM-MCI 6.10)

- Highest-yield areas across the course: the **AOS I/O path and storage constructs** (RF vs RF1, EC trade-offs, when dedup/compression apply), **bond modes** and when each fits, **Flow Virtual Networking constructs** (VPC, overlay subnet, gateway, floating IP), the **FNS policy types and category taxonomy**, the **USE method** and Acropolis failure analysis, **CVM memory sizing / vNUMA / GPU modes**, **DR mechanics** (AZ pairing, protection policies, recovery plans, failover vs failback, planned vs unplanned) and **ransomware** defenses.
- Every chapter's *Test yourself* section reproduces the actual course knowledge checks with the correct answers — running through all nine is a full practice exam.
- The course's final assignment is **ungraded** (answer every question, no passing score) — treat it as a self-check, then book the real exam.
