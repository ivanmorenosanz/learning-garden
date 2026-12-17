---
tags: [nutanix, hci, prism, ahv, aos, learning, hub, index]
created: 2026-11-17
updated: 2026-12-17
source:
  - Nutanix University course tracks (university.nutanix.com)
---

# Nutanix & Hyperconverged Infrastructure Hub

> Up: [[index|Learning Hub]] · Related: [[Citrix/Citrix|Citrix & VDI Hub]] · [[Microsoft/Microsoft|Microsoft & Cloud Hub]]

Vendor-level hub for everything Nutanix: the platform theory shared by all courses lives here, and each **Nutanix University course** gets its own subfolder with a course index and numbered module notes.

---

## Core Ideas in 30 Seconds

| Term | Meaning |
|---|---|
| **HCI** | Hyperconverged Infrastructure — servers (compute+storage) + hypervisor; each *node* joins a cluster that pools all storage into one pool, managed by a distributed software layer |
| **Nutanix Cloud Platform** | Hybrid multicloud platform unifying compute, virtualization, storage, networking, security and containers with one operating model |
| **NCI / NCM / NUS / NDB / EUC** | The five cloud solution *packages* (Infrastructure, Manager, Unified Storage, Database Service, End-User Computing) |
| **AOS** | The core distributed storage software — pools SSD/HDD across nodes, exports iSCSI/NFS/SMB, eliminates SAN/NAS |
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

## Course Tracks in This Folder

| Course | Status | Notes |
|---|---|---|
| **[[Nutanix/NHCF/NHCF\|Hybrid Cloud Fundamentals (NHCF learning path)]]** | ✅ Complete (Notes 01–09) | The entry ramp: nine short fundamentals courses (concepts, storage, networking, images, categories, VMs, performance, health, LCM) each with demo-video content distilled in and the scored course quizzes reproduced — the on-ramp to ECA and **NCA**-level certification prep. |
| **[[Nutanix/ECA/ECA\|Enterprise Cloud Administration (ECA 6.10)]]** | ✅ Complete (Notes 01–12) | Intermediate admin course around Prism Central: platform & Prism, networking, images, VMs, storage, DR, security, Move migration, monitoring, health, LCM, troubleshooting. Maps to **NCP-MCI 6.x**. |
| **[[Nutanix/AAPM/AAPM\|Advanced Administration & Performance Management (AAPM 6.10)]]** | ✅ Complete (Notes 01–09) | Advanced deep dive for experienced admins: the diagnostic method (NCC, tcpdump, USE), AOS storage internals (I/O path, RF/EC, efficiency stack), physical network design + Flow Virtual Networking overlays (VPCs, gateways), security hardening (STIG/SCMA, SAML/IAM, encryption) + Flow Network Security microsegmentation, VM tuning (vNUMA, GPU, CVM/PC sizing, API provisioning), and BC/DR theory turned into a full Nutanix DR implementation. Maps to **NCM-MCI 6.10**. |
| *NCP-MCI Exam Prep workshop* | planned | Certification prep |
| *Nutanix Business Continuity or other specializations (Unified Storage, NDB)* | planned | Product-specific tracks |
| **[[Nutanix/NAIA/NAIA\|Enterprise AI Administration (NAIA 6.10)]]** | ✅ Complete (Notes 01–03) | The GenAI specialization: deploying Nutanix Enterprise AI (NAI) on Kubernetes (NKP/EKS/AKS/GKE) with GPU and storage-class requirements, user/role/project administration, model onboarding, endpoints and API keys, and monitoring/audit/troubleshooting. Foundation for **NCP-AI 6.10**. |
| **[[Nutanix/NMCAA/NMCAA\|Multicloud Automation Administration (NMCAA Online)]]** | ✅ Complete (Notes 01–05) | The automation specialization: X-Play playbooks (six trigger types, Action Gallery, Autopilot KPI remediation), NCM Self-Service (accounts, projects/quotas, categories, Policy Engine, marketplace, VPC tunnels), blueprints & runbooks (component anatomy, single/multi-VM canvas, credentials, endpoints, runbook audit, X-Play↔Self-Service bridge), advanced Self-Service (variables, `@@{macros}@@`, scripts, Library) and configuration troubleshooting (Applications page, log archive). |
| **[[Nutanix/NC2A/NC2A\|Cloud Clusters on Azure Administration (NC2A-Azure 6.6)]]** | ✅ Complete (Notes 01–03) | The NC2 hybrid-cloud specialization: the NC2 console and entity hierarchy (Customer → Organization → Cluster), subscriptions, deploying clusters on Azure bare metal (app registration, two-VNet design, NAT/VPN gateways, cloud-account connection, on-prem connectivity), and day-2 operations (capacity, hibernate/resume/terminate, UVM networks, Cluster Protect, monitoring/troubleshooting). Foundation for **NCP-CI Azure**. |

> [!tip] Adding a new course
> Create `Learning/Nutanix/<COURSE>/` with a `<COURSE>.md` index + numbered module notes + `images/`, then add a row to the table above.

---

## Shared Reference

- Diagrams for each course live in that course's `images/` folder (e.g. [[Nutanix/ECA/images/README|ECA images]], [[Nutanix/AAPM/images/README|AAPM images]], [[Nutanix/NC2A/images/README|NC2A images]], [[Nutanix/NMCAA/images/README|NMCAA images]], [[Nutanix/NAIA/images/README|NAIA images]], [[Nutanix/NHCF/images/README|NHCF images]]).

## History

- **17/11/2026:** Created the hub and the complete **ECA 6.10** track (index + 12 chapter notes + images) from the Nutanix University course SCORM, captured with the xReady pipeline (login → blueprint → navTree → `und.js` LZW extraction) into `/tmp/opencode/nutanix/`.
- **18/11/2026:** Created the complete **AAPM 6.10** track (index + 9 chapter notes + 378 images) the same way, into `/tmp/opencode/nutanix/aapm/`. Course content modules are 2–10 (module 1 is an intro video, 11 the ungraded final assignment, 12 the feedback survey), so chapter numbers run one behind module numbers — image prefixes keep the module numbers. The nine chapters were drafted in parallel from the raw extraction and reviewed before upload.
- **18/11/2026:** Created the complete **NC2A-Azure 6.6** track (index + 3 chapter notes + 237 images) the same way, into `/tmp/opencode/nutanix/nc2a/`. Module numbers match chapter numbers (1–3; module 4 is the feedback survey). Gotcha worth remembering: this course's quiz data carries stale per-answer `correct` flags — the item's top-level singular `correct` field is the reliable answer marker, and the extractor was patched to use it (8/19 questions would otherwise be marked wrong, e.g. "NC2 runs on bare metal instances in public clouds").
- **18/11/2026:** Created the complete **NMCAA Online** track (index + 5 chapter notes + 111 images) into `/tmp/opencode/nutanix/nmcaa/`. New extraction variant: these modules are **Rise courses inside a custom SCORM wrapper** — no `locales/und.js`; instead the course JSON is a base64+LZW blob inline in `scormcontent/index.html` (extracted with the same LZW routine). The course's 5 modules ship in 3 SCORM packages, so image prefixes are package numbers (02–04) while chapters are 01–05. Image refs sometimes use the `crushedKey` (`rise/courses/<id>/<hash>`) while the file is stored under its display `key` — the downloader falls back to `key` when the crushed path 404s. Quiz markers were consistent (no NC2A-style stale-flag bug).
- **18/11/2026:** Created the complete **NAIA 6.10** track (index + 3 chapter notes + 40 images) into `/tmp/opencode/nutanix/naia/`. Third extraction variant: the Rise JSON is base64 (no LZW) in `scormcontent/locales/en.js` — locale `en`, not `und`. Maps to the **NCP-AI 6.10** certification (paired Exam Readiness + Practice Exam courses).
- **18/11/2026:** Created the complete **NHCF learning path** track (index + 9 chapter notes + 86 images) into `/tmp/opencode/nutanix/nhcf/` — the first *learning path*, not a single course. Three new extraction mechanics: the path definition comes from `v1/learning-paths/for-user/<id>` (10 member course blueprints); most modules are **Brightcove demo videos**, whose transcripts were pulled via the Brightcove Playback API (policy key embedded in the player page; the fastly-signed caption URL must be fetched **exactly as returned** — replacing http: with https: breaks the signature); and the per-course **quizzes are not SCORM at all** — they ride inside the course blueprint as `module_type: "Assessment"` with full questions, correct flags and explanations. Each course = one chapter, with Rise text + distilled video narrations + the scored quiz reproduced.
- **18/11/2026 (later):** **Pruned unused course images vault-wide** — the extractions stored 1,287 images but the notes only embed 89. Everything not referenced by a note was tombstoned (CLI `rm` + sync, ~1,198 images, ~65 MB); each track's `images/README.md` now lists only the referenced images with their chapters. The full sets remain locally under `/tmp/opencode/nutanix/*/images/` for the session's lifetime and can be re-extracted with the documented pipeline if ever needed.
- **24/11/2026:** Reconciled version-sensitive contradictions without rewriting course history: the ECA 6.10 / PC 2024.1 baseline is now labelled separately from current PC 7.6 capabilities for AHV Metro and volume groups; LCM 3.0 baseline scope is separated from current LCM 3.4 PC firmware/software updates; CFT is distinguished from data RF; advertised capacity is described as a logical upper bound; Flow is standardized to four current-generation types plus Next-Gen Shared Services. Official Nutanix documentation was used for the current-version claims, and the image-index table links were repaired.
