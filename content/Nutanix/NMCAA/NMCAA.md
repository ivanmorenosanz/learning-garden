---
tags: [nutanix, hci, prism, calm, x-play, self-service, learning, hub, index]
created: 2026-11-18
updated: 2026-12-22
source:
  - Nutanix University — Nutanix Multicloud Automation Administration (NMCAA) Online (~16 h 15 m)
---

# Nutanix NMCAA — Multicloud Automation Administration

> Up: [[Nutanix/Nutanix|Nutanix & HCI Hub]] · Foundation: [[Nutanix/ECA/ECA|Nutanix ECA]]

This is the study track distilled from the **Nutanix University NMCAA Online** course (code `MCA-200-610`, ~16 h 15 m, published Aug 2025) — the **automation specialization** of the Nutanix curriculum. Where the [[Nutanix/ECA/ECA|ECA]] and [[Nutanix/AAPM/AAPM|AAPM]] tracks taught you to run and tune the platform, and [[Nutanix/NC2A/NC2A|NC2A]] moved it to Azure, NMCAA teaches you to make it drive itself: **X-Play playbooks** for no-code operational automation, **NCM Self-Service** (the product formerly known as Calm) for application lifecycle automation across multicloud, **blueprints and runbooks** as deployable repeatable artifacts, and the diagnostics when automation goes wrong. It is written as a **learning book**: five chapters in course order, each building on the previous one.

- **Course:** NMCAA Online · English · e-learning · 6 modules — an intro video, **5 content modules** (= chapters 01–05), an **ungraded final assignment** (answer every question, no passing score) and a feedback survey
- **Prerequisites:** the Nutanix administration baseline (ECA-level); comfort with what an application blueprint is conceptually
- **Certification:** NMCAA has no exam of its own — it is the elective/specialization course that pairs with the **NCM-MCI / NCA-MCI** family and feeds the automation topics those exams sample.

> [!tip] Chapter numbering vs SCORM package numbering
> The course's own modules 1–5 map directly to chapters 01–05 — but Nutanix packed those five modules into **three SCORM packages** (module 1 alone; module 2 alone; modules 3–5 together). Image file prefixes in [[Nutanix/NMCAA/images/README|images/]] keep the **package** numbers: `02_*` = chapter 01, `03_*` = chapter 02, `04_*` = chapters 03–05.

---

## The chapters

| # | Chapter | The storyline in one line |
|---|---|---|
| 01 | [[Nutanix/NMCAA/01_X_Play_Automation\|X-Play Automation]] | The no-code on-ramp: X-Play inside Nutanix Cloud Manager (Prism Pro licensing), the six trigger types, the eight action categories and the Action Gallery, building and manually running a playbook, **Autopilot** with KPI-driven remediation, and reports |
| 02 | [[Nutanix/NMCAA/02_Self_Service_Automation\|Self-Service Automation]] | NCM Self-Service (formerly Calm): enabling it, Nutanix accounts, projects and quota enforcement, categories, the **Policy Engine**, the marketplace, and tunneling into VPCs |
| 03 | [[Nutanix/NMCAA/03_Blueprints_and_Runbooks\|Blueprints & Runbooks]] | The reusable artifact: blueprint components (profiles, services, packages, tasks, credentials), single- and multi-VM blueprints on the canvas, marketplace publishing, endpoints, and runbooks — including runbook auditing and the X-Play↔Self-Service bridge (PC 2024.1+) |
| 04 | [[Nutanix/NMCAA/04_Advanced_Self_Service\|Advanced Self-Service]] | Parametrizing the blueprint: variables and their types, inheritance and the `@@{variable}@@` access syntax, macros (built-in, platform, endpoint, runbook families), script types, and the shared task/variable **Library** |
| 05 | [[Nutanix/NMCAA/05_Troubleshooting\|Troubleshooting]] | When automation fails: the Applications page and its logs, plays and run history, the application **log archive**, and the diagnostic workflow for failed configurations |

## The automation landscape in 30 seconds

| Term | Meaning |
|---|---|
| **NCM** | Nutanix Cloud Manager — the product package that unifies multicloud operations; Self-Service and X-Play are its automation wings |
| **X-Play** | No-code playbook automation available with **Prism Pro** licensing — trigger + actions, running inside Prism Central |
| **Playbook** | One automation unit in X-Play: a **trigger** (alert, event, time, webhook, manual…) plus a chain of **actions** |
| **Autopilot** | X-Play mode where a playbook re-runs until a KPI (e.g. memory usage in range) is met, up to a set number of attempts |
| **NCM Self-Service** | Application lifecycle automation (formerly **Calm**): blueprints, runbooks, marketplace, projects and quotas |
| **Blueprint** | A deployable application definition: services, packages, tasks, profiles and variables on a canvas |
| **Runbook** | A blueprint variant for day-2 operations — a repeatable task sequence that acts on existing infrastructure |
| **Policy Engine** | Self-Service governance: enforces quota and approval policies on projects and apps |
| **Marketplace** | The catalog where blueprints/runbooks are published and one-click launched by consumers |

## How the track connects to the rest of the vault

- ECA chapter 04 ([[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04]]) introduced X-Play playbooks, Self-Service projects, quotas and end-user VM creation at task level — this track is the deep dive those topics earned.
- ECA chapter 09 ([[Nutanix/ECA/09_Performance_Monitoring|ECA 09]]) is the alerting foundation X-Play triggers feed on.
- For platform-level diagnostics beyond the app layer: [[Nutanix/ECA/10_Health_Monitoring|ECA 10]] (logs, syslog) and [[Nutanix/AAPM/01_Analyzing_Problems|AAPM 01]] (the full diagnostic method).
- On the automation-as-code side, the vault's AI tracks ([[AI/01_Courses/Agents_MCP_And_SDLC/Agents|Agents]], [[AI/01_Courses/RAG_Mastery/RAG|RAG]]) cover the same lifecycle governance patterns at platform level.

---

## Exam pointers

- Highest-yield areas across the course: the **trigger taxonomy** (all six, and which are event-driven vs scheduled vs manual), the **action gallery** categories, Autopilot's KPI mechanics, Self-Service **enablement prerequisites**, **project quota** enforcement, the **Policy Engine**, blueprint **component anatomy** (and credentials at every level), **runbook** task types and audit, the `@@{variable}@@` **macro syntax**, variable **inheritance**, and the **Library** publish/share/delete rules.
- Each chapter's *Test yourself* reproduces the course knowledge checks (20 questions total) with the correct answers marked — running all five is a full practice run.
- The final assignment is ungraded (answer every question, no passing score) — treat it as a self-check.
