---
tags: [nutanix, hci, prism, ahv, aos, learning, hub, index]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — Nutanix Hybrid Cloud Fundamentals (NHCF) learning path (~4 h 25 m, 9 courses)
---

# Nutanix NHCF — Hybrid Cloud Fundamentals (learning path)

> Up: [[Nutanix/Nutanix|Nutanix & HCI Hub]] · The deep track it feeds: [[Nutanix/ECA/ECA|Nutanix ECA]]

This is the study track distilled from the **Nutanix University *Nutanix Hybrid Cloud Fundamentals (NHCF)* learning path** — the entry ramp of the Nutanix curriculum: nine short self-paced courses (codes `NHCF-SPO-750-001`…`-009`, ~4 h 25 m total) aimed at administrators moving in from legacy virtualization or starting their Nutanix careers. Each course is short (15 minutes to 1 h 22 m), mixes **reading lessons with demo videos and a scored quiz**, and becomes one chapter here. Read the chapters in order — they build the platform piece by piece — and treat the whole track as the on-ramp to [[Nutanix/ECA/ECA|ECA]], which covers the same nine topics at full administration depth.

- **Path:** NHCF · 9 content courses + a feedback survey · English · self-paced online
- **Format per course:** text lessons + demo videos (transcripts distilled into the chapters) + a **scored course quiz** (passing scores noted per chapter; all questions reproduced with ✅ answers and the course's own explanations)
- **Certification:** NHCF is the fundamentals program that positions you for the **NCA** (Nutanix Certified Associate) level of the certification ladder.

> [!tip] Chapter and image numbering
> Chapters 01–09 map one-to-one to the path's courses 1–9. Image file prefixes in [[Nutanix/NHCF/images/README|images/]] are `<course>m<module>` (e.g. `02m01_` = course 2, its first extracted module) because each course contains several modules, some of which are videos with no images at all.

---

## The chapters

| # | Chapter | The storyline in one line |
|---|---|---|
| 01 | [[Nutanix/NHCF/01_Nutanix_Concepts\|Fundamental Nutanix Concepts]] | The 30,000-foot view: what a cluster/node/CVM is, **Prism Element vs Prism Central**, the Hardware dashboard, **Pulse**, and the Support & Insights Portal — the vocabulary everything else uses |
| 02 | [[Nutanix/NHCF/02_Storage_Fundamentals\|Storage Fundamentals]] | The pooled disk: AOS storage, **replication factor**, failure domains and fault tolerance, resiliency preference, capacity reservation, and creating a storage container |
| 03 | [[Nutanix/NHCF/03_Networking_Fundamentals\|Networking Fundamentals]] | The wires: AHV networking concepts, unmanaged networks, the **Network Visualizer**, and reading network configuration in Prism Central |
| 04 | [[Nutanix/NHCF/04_Image_Management\|Image Management Fundamentals]] | The OS shelf: the Image Service, and **importing vs uploading** images to Prism Central |
| 05 | [[Nutanix/NHCF/05_Prism_Categories\|Prism Central Categories]] | The tagging system Nutanix reuses everywhere: key–value **categories** and the default storage policy assignment |
| 06 | [[Nutanix/NHCF/06_VM_Management\|VM Management Fundamentals]] | The workloads: creating and cloning VMs, updating resources, **recovery points**, and exporting a VM as QCOW2 |
| 07 | [[Nutanix/NHCF/07_Performance_Fundamentals\|Performance Fundamentals]] | The pulse: the **Analysis dashboard**'s built-in and custom charts, and working with reports |
| 08 | [[Nutanix/NHCF/08_Health_Fundamentals\|Health Fundamentals]] | The wellbeing check: health monitoring in PE and PC, running **health checks**, and collecting logs |
| 09 | [[Nutanix/NHCF/09_LCM_Fundamentals\|LCM Fundamentals]] | Keeping it current: what **Life Cycle Manager** is, its rolling one-node-at-a-time upgrades, and performing inventories from both Prism Element and Prism Central |

## The NHCF ladder in 30 seconds

| Term | Meaning |
|---|---|
| **Cluster / node / CVM** | The three-layer vocabulary: nodes join a cluster; each node runs a Controller VM serving all I/O |
| **Prism Element (PE)** | Per-cluster management console (port `9440`) — the Hardware dashboard and Network Visualizer live here |
| **Prism Central (PC)** | Multicluster management — images, categories, reports and LCM orchestration live here |
| **RF / failure domains** | How AOS keeps copies of your data — replication factor across nodes, blocks or racks as failure domains |
| **Categories** | Key–value tags on entities (VMs, images) that policies attach to — the pattern behind image placement, storage policies and governance |
| **Analysis dashboard** | PC's charting surface — metric charts over entities, built-in or custom |
| **Health checks / NCC** | The cluster's self-diagnosis; run on demand or scheduled, from PE or PC |
| **LCM** | Life Cycle Manager — inventory + rolling upgrades of software and firmware, one node at a time |

## How the track connects to the rest of the vault

- Every chapter here has a **deep companion in ECA** (linked inside each chapter): concepts → [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]], storage → [[Nutanix/ECA/05_Cluster_Storage|ECA 05]], networking → [[Nutanix/ECA/02_Cluster_Networking|ECA 02]], images/categories/VMs → [[Nutanix/ECA/03_Managing_Images|ECA 03]]/[[Nutanix/ECA/04_Creating_and_Managing_VMs|04]], performance → [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]], health → [[Nutanix/ECA/10_Health_Monitoring|ECA 10]], LCM → [[Nutanix/ECA/11_Maintenance_and_Upgrades|ECA 11]].
- The advanced follow-ons after ECA: [[Nutanix/AAPM/AAPM|AAPM]] (deep administration), [[Nutanix/NC2A/NC2A|NC2A]] (hybrid cloud on Azure), [[Nutanix/NMCAA/NMCAA|NMCAA]] (automation) and [[Nutanix/NAIA/NAIA|NAIA]] (GenAI).

---

## Exam pointers (NCA level)

- Highest-yield areas across the path: **PE vs PC** and which dashboard lives where, the **three-node minimum** and node-count options, **RF and failure domains**, the category→policy pattern, the Analysis dashboard, health checks, and **LCM's inventory-before-upgrade rule**.
- Each chapter's *Test yourself* reproduces the course quiz (57 questions total) with ✅ answers and the course's own explanations — running all nine is a full NCA-level practice exam.
- The path ends with a feedback survey only — after the nine quizzes, you're ready for the deep track ([[Nutanix/ECA/ECA|ECA]]) and the NCA certification.
