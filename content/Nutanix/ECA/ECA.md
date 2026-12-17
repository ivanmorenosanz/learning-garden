---
tags: [nutanix, hci, prism, ahv, aos, learning, hub, index]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — Enterprise Cloud Administration (ECA) Online 6.10 (ECA-SPO-610, ~19 h)
---

# Nutanix ECA — Enterprise Cloud Administration (6.10)

> Up: [[Nutanix/Nutanix|Nutanix & HCI Hub]] · Course index · Related: [[Citrix/Citrix|Citrix & VDI Hub]] · [[AVD|Azure Virtual Desktop]]

This is the complete study track distilled from the **Nutanix University ECA Online 6.10** course — an intermediate program for administrators with some Nutanix experience, designed **primarily around Prism Central** and everything it can do for one cluster or many. It is written as a **learning book**: read the chapters in order, because each one builds on the previous one and points forward to the next.

- **Course:** ECA-SPO-610 · English · e-learning · rated 5/5 · 14 modules (13 SCORM lessons + a feedback survey)
- **Prerequisites:** 1–2 years of holistic IT infrastructure experience, 6–12 months of Nutanix administration
- **Certification:** ECA maps to the **NCP-MCI 6.x** exam (Nutanix Certified Professional – Multicloud Infrastructure). Nutanix also offers an *NCP-MCI Exam Prep workshop*; the follow-on course is **AAPM** (Advanced Administration & Performance Management).

---

## How to read this track

The course itself is organized in four arcs, and the notes follow them:

1. **Foundations** (chapters 01–03): what the platform is, how the network inside it works, and where VMs get their OS from.
2. **Operating** (chapters 04–08): creating and managing VMs, the storage under them, protecting them, securing everything, and migrating workloads in.
3. **Observing** (chapters 09–10): performance charts and reports, then health, alerts and logs.
4. **Acting** (chapters 11–12): maintenance and upgrades, then performance troubleshooting.

Each chapter ends with **Key takeaways** and the **course knowledge checks with the correct answers marked** — treat those as flashcards for the exam. Callout boxes flag exam-critical values (`[!important]`), practical advice (`[!tip]`) and traps (`[!warning]`). Course diagrams live in [[Nutanix/ECA/images/README|images/]].

## The chapters

| # | Chapter | The storyline in one line |
|---|---|---|
| 01 | [[Nutanix/ECA/01_Nutanix_Platform_and_Prism\|The Nutanix Platform & Prism]] | Why HCI exists, the five cloud packages, the AOS services inside every CVM — and the split between Prism Element and Prism Central that shapes everything you do |
| 02 | [[Nutanix/ECA/02_Cluster_Networking\|Cluster Networking]] | How VMs, hosts and CVMs reach the physical network: OVS, bridges, bonds, VLANs and IPAM — plus segmentation and stretching subnets across sites |
| 03 | [[Nutanix/ECA/03_Managing_Images\|Managing Images]] | ISOs and disk images, the Image Service, and the category → policy pattern that Nutanix reuses everywhere |
| 04 | [[Nutanix/ECA/04_Creating_and_Managing_VMs\|Creating & Managing VMs]] | The four-tab VM wizard, templates, NGT, projects with quotas, affinity rules and X-Play automation |
| 05 | [[Nutanix/ECA/05_Cluster_Storage\|Cluster Storage]] | Inside the Distributed Storage Fabric: replication factor, containers, volume groups, and dedup / compression / erasure coding |
| 06 | [[Nutanix/ECA/06_Data_Protection_and_DR\|Data Protection & DR]] | Snapshots, protection domains and the RPO ladder: Metro Availability (0), NearSync (minutes), Async DR (hours) — plus Nutanix DR and backing up Prism Central itself |
| 07 | [[Nutanix/ECA/07_Security\|Security]] | Self-healing compliance (STIG/SCMA), authentication, 37-role RBAC, cluster lockdown, Flow microsegmentation and the DARE key hierarchy |
| 08 | [[Nutanix/ECA/08_Migration_with_Move\|Migration with Move]] | Bringing workloads home: the Move appliance, VADP + changed-block tracking, and cutovers measured in seconds per disk |
| 09 | [[Nutanix/ECA/09_Performance_Monitoring\|Performance Monitoring]] | The Analysis dashboard, metric vs entity charts, sessions, reports (and their retention limits), dashboards and capacity scenarios |
| 10 | [[Nutanix/ECA/10_Health_Monitoring\|Health Monitoring]] | The Health dashboard, NCC and its five statuses, the CVM log map, log collection and syslog forwarding |
| 11 | [[Nutanix/ECA/11_Maintenance_and_Upgrades\|Maintenance & Upgrades]] | The pre-maintenance ritual, maintenance mode and its exceptions, node/cluster shutdown order, hardware replacement, and LCM end-to-end |
| 12 | [[Nutanix/ECA/12_Performance_Troubleshooting\|Performance Troubleshooting]] | Alert policies and behavioral anomalies, benchmarking without lying to yourself, and the four inefficient-VM profiles with thresholds |

---

## Core Ideas in 30 Seconds

| Term | Meaning |
|---|---|
| **HCI** | Hyperconverged Infrastructure — servers (compute+storage) + hypervisor; each *node* joins a cluster that pools all storage into one pool, managed by a distributed software layer |
| **Nutanix Cloud Platform** | Hybrid multicloud platform unifying compute, virtualization, storage, networking, security and containers with one operating model |
| **NCI / NCM / NUS / NDB / EUC** | The five cloud solution *packages* (Infrastructure, Manager, Unified Storage, Database Service, End-User Computing) |
| **AOS** | The core storage software — pools SSD/HDD across nodes, exports iSCSI/NFS/SMB, eliminates SAN/NAS |
| **AHV** | Acropolis Hypervisor — included at no additional licensing cost |
| **Prism Element (PE)** | Per-cluster management UI (one instance per cluster; port 9440) |
| **Prism Central (PC)** | Multicluster management VM + advanced services (reporting, dashboards, X-Play, Self-Service, NKE, Files…) |
| **CVM** | Controller VM on each node running the AOS services (Zookeeper, Cassandra, Stargate, Curator…) |

## How the Nutanix Stack Fits Together

```mermaid
flowchart TB
    subgraph PC["Prism Central (VM)"]
        UI["Multicluster UI + APIs<br/>Reports · X-Play · Self-Service · NKE · Files"]
    end
    subgraph Cluster["Nutanix Cluster (1..N nodes)"]
        PE["Prism Element (per cluster)"]
        subgraph Node["Node (x86 server)"]
            AHV["AHV hypervisor + OVS"]
            CVM["Controller VM (CVM)<br/>Stargate · Curator · Cassandra · Zookeeper · Genesis"]
            DISK["SSD / HDD storage"]
        end
    end
    PC -->|manages| PE
    PE --> Node
    CVM -->|iSCSI/NFS to AHV| AHV
    AHV -->|tap ports| VMs["User VMs"]
```

**Three products ship in every NCI license tier:** AOS Storage, AHV Virtualization, and Prism.

---

## Exam Pointers (NCP-MCI 6.x)

- Highest-yield areas across the course: the **PE vs PC capability split**, default ports (**9440** Prism, **2007** image service, **3260** iSCSI data services), AOS service responsibilities, **RF and data resiliency**, **DR technology selection** (Metro vs NearSync vs Async — and the 15–59 minute gap that doesn't exist), Flow policy types, the **DARE key hierarchy** (DEK/KEK/MEK, KMIP), the Move source→target matrix, and the **LCM upgrade order**.
- Every chapter's *Test yourself* section contains the actual course knowledge-check questions with the correct answers — running through all of them is a full practice exam.
