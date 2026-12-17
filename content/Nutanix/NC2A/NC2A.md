---
tags: [nutanix, hci, nc2, azure, hybrid-cloud, learning, hub, index]
created: 2026-11-18
updated: 2026-12-17
source:
  - Nutanix University — Nutanix Cloud Clusters on Azure Administration (NC2A-Azure) Online 6.6 (~4 h 30 m)
---

# Nutanix NC2A — Cloud Clusters on Azure Administration (6.6)

> Up: [[Nutanix/Nutanix|Nutanix & HCI Hub]] · Foundation: [[Nutanix/ECA/ECA|Nutanix ECA]] · Azure theory: [[Microsoft/Azure/AZ-104/00_Study_Plan|AZ-104 track]]

This is the study track distilled from the **Nutanix University NC2A-Azure Online 6.6** course — the administration specialization for **Nutanix Cloud Clusters (NC2)**, the Nutanix service that runs the exact same AOS/AHV stack you know from the [[Nutanix/ECA/ECA|ECA]] and [[Nutanix/AAPM/AAPM|AAPM]] tracks, but on **bare-metal instances inside public clouds** — here, Microsoft Azure. It is written as a **learning book**: three chapters in course order, each building on the previous one. Where ECA/AAPM taught you the platform, this track teaches you the layer Nutanix wraps *around* it in the cloud: the NC2 console, customers/organizations/clusters, subscriptions, cloud accounts, and the day-2 lifecycle of a cloud cluster.

- **Course:** NC2A-Azure Online 6.6 · code `NC2-AZU-200-660` · English · e-learning · **4 modules** — 3 content modules (= chapters 01–03) plus a feedback survey
- **Duration:** ~4 h 30 m · level: recommended (assumes you already know both sides)
- **Prerequisites (the course's own words):** prior knowledge of the Nutanix stack **and** Azure — creating Azure resources (app registrations, resource groups, VNets, NAT/VPN gateways), Azure networking, and Nutanix datacenter administration
- **Certification:** Nutanix pairs this course with the **NCP-CI-Azure 6.7 Exam Readiness** course — the track is the natural foundation for the **NCP-CI (Nutanix Certified Professional – Cloud Integration) Azure** certification.

> [!tip] Chapter and image numbering
> Unlike AAPM (whose content modules ran 2–10), this course's module numbers match the chapter numbers directly: modules 1–3 = chapters 01–03, and image prefixes in [[Nutanix/NC2A/images/README|images/]] are the same numbers.

---

## The chapters

| # | Chapter | The storyline in one line |
|---|---|---|
| 01 | [[Nutanix/NC2A/01_Getting_Started\|Getting Started with NC2]] | What NC2 is and why you'd run Nutanix in someone else's datacenter: use cases and benefits, the My Nutanix → NC2 console chain, the 30-day trial, subscription plans, and the entity hierarchy — **Customer → Organization → Cluster** — plus users, roles and authentication options |
| 02 | [[Nutanix/NC2A/02_Deploying_NC2_Azure\|Deploying & Configuring NC2 on Azure]] | The planning pass and the Azure legwork before any cluster exists: app registrations and RBAC, resource groups, the **two-VNet design**, NAT/VPN gateways, Flow networking prerequisites — then connecting the Azure cloud account to NC2 and wiring on-prem connectivity |
| 03 | [[Nutanix/NC2A/03_Managing_and_Monitoring\|Managing & Monitoring NC2]] | Day-2 operations: updating cluster capacity (add/remove nodes), the cluster lifecycle (**hibernate / resume / terminate** — with their timelines and side effects), UVM networks and user VMs, backup and recovery with **Cluster Protect**, and the monitoring / maintenance / troubleshooting toolkit |

## NC2 in 30 seconds

| Term | Meaning |
|---|---|
| **NC2** | Nutanix Cloud Clusters — full Nutanix HCI stack (AOS + AHV + Prism) deployed on bare-metal instances in a public cloud (Azure or AWS), managed as a cloud service |
| **My Nutanix** | The account portal — sign up here, subscribe to NC2, and launch the NC2 console from the Cloud Services section |
| **NC2 console** | The cloud control plane above your clusters: entities, subscriptions, deployments, monitoring |
| **Customer** | The highest business entity in NC2 — the tenant/subscription account; created automatically at signup, **cannot be manually created** |
| **Organization** | A business unit / environment grouping under a Customer — clusters live inside organizations |
| **Cloud cluster** | An NC2-deployed Nutanix cluster running on the provider's bare-metal instances — same Prism, same AOS, your cloud |
| **UVM** | User Virtual Machine — the guest workloads you run on an NC2 cluster |
| **Cluster Protect** | NC2's data-protection/backup configuration for cloud clusters |

## How the track connects to the rest of the vault

- **The Nutanix stack itself** is not re-taught here — it's the [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|same AOS/AHV/Prism architecture from ECA 01]], lifted onto Azure bare metal. Flow networking assumes [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]]; cluster monitoring assumes [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] / [[Nutanix/ECA/10_Health_Monitoring|10]]; diagnostics assume [[Nutanix/AAPM/01_Analyzing_Problems|AAPM 01]].
- **The Azure side** has its own theory track: VNets and subnets ([[Microsoft/Azure/AZ-104/05_Networking/01_VNets_Subnets_And_IP|AZ-104 networking]]), [[Microsoft/Azure/AZ-104/05_Networking/04_VNet_Peering|VNet peering]], [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|Azure RBAC]]) — the chapters link across where the course leans on them.
- Running Citrix on Nutanix (for example, a vDisk-creation workflow) stays on-prem today; NC2 is the natural extension path of that platform.

---

## Exam pointers (NCP-CI Azure)

- Highest-yield areas across the course: the **entity hierarchy** (Customer → Organization → Cluster, and which one can't be created manually), **subscription options** (usage-based, upfront commitment, bring-your-own licenses), the **two-VNet design** on Azure and what lives in each, the **cloud-account connection** workflow, **cluster lifecycle** mechanics (capacity updates, hibernate/resume/terminate and their timelines), **UVM networks**, and **Cluster Protect**.
- Each chapter's *Test yourself* reproduces the course quizzes (24 questions total) with the correct answers marked — running all three is a full practice run.
- The follow-on is the **NCP-CI-Azure 6.7 Exam Readiness** course on Nutanix University (the course this one is officially paired with).
