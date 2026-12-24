---
title: Learning Hub
tags: [learning, hub, index]
created: 2026-10-29
updated: 2026-12-24
---

# Learning Hub — Environment-Neutral Product Theory & Study Tracks

> **What this hub contains:**
> - **`Learning/` (this folder)** holds **environment-neutral product theory**: vendor product concepts, protocols, architectures, math, and study tracks explained without tying them to any one organisation's deployment.
> - Examples use generic names (such as `Tenant-A`, `Region-B`, `APP-SRV-01`); company-specific IPs, hostnames, customer variant names, and implementation choices are deliberately kept out of these notes.

---

## All Learning Tracks at a Glance

```mermaid
flowchart TB
    L["Learning/ (Theory Root)"]
    L --> AI["1. AI Engineering — 7-Stage Mastery Path<br/>Math · Deep Learning · Build LLM · Build Reasoning · AI Engineering · Evals · Agents · Systems Performance<br/>12 courses · 43 atomic concepts · full academic-paper format"]
    L --> CTX["2. Citrix & VDI<br/>Citrix Cloud · CCC · PVS · Seamless · FAS · LAS"]
    L --> MS["3. Microsoft & Cloud<br/>AD · Azure (AZ-104 & AVD) · FSLogix · AppLocker · App-V · VDI Internals · Power BI"]
    L --> IAC["4. DevOps, IaC & VCS<br/>Git · Terraform (Azure) · GitHub Actions/OIDC · Packer · Ansible"]
    L --> MON["5. Monitoring & Logs<br/>Splunk Architecture, UF & SPL"]
    L --> NTX["6. Nutanix & HCI<br/>Prism · AHV · AOS · DR · LCM"]
    L --> NET["7. Networking & HTTP<br/>Ranges · Resume · Integrity · Parallel downloads"]
    L --> HA["8. Core Knowledge & HA<br/>RTO · RPO · Quorum · Fencing · Failover"]
    L --> SH["9. Linux & Self-Hosting<br/>Proxmox · Systemd · Docker · Caddy · WireGuard · Backups · Alerting"]
```

---

## 1. Artificial Intelligence Engineering (`Learning/AI/`)

- **[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]** — Master map of the seven-stage AI mastery curriculum (Core Stages 1–6 + Bonus Stage 7), the five architectural layers (foundation model, RAG/embeddings, orchestration/agents, tools/MCP/Code Mode, platform services), 12 courses, 43 canonical atomic concepts, full academic-paper format, and all labs, cheat sheets, and practice exams.
  - **Core 6-Stage Mastery Path + Bonus Stage 7** (each course has an entry index, a day-by-day `00_Study_Plan.md`, academic-paper chapters, hidden-solution chapter exams, and verified primary references):
    - **Stage 1 — Math:** **[[AI/01_Courses/Math_For_ML/Math_For_ML|Mathematics for Machine Learning (Deisenroth, Faisal & Ong)]]** — 10-day study plan (`[[AI/01_Courses/Math_For_ML/00_Study_Plan|00_Study_Plan]]`): linear algebra and analytic geometry, SVD/eigen/Cholesky, vector calculus and backpropagation, probability and change of variables, optimization (Lagrange/KKT/convexity), linear regression, PCA, GMMs/EM, and SVMs.
    - **Stage 2 — Deep Learning:** **[[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning (Simon J.D. Prince)]]** — 12-day study plan (`[[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]]`): losses/MLE, SGD/momentum/Adam, backpropagation and initialization, performance and double descent, CNNs/ResNets, normalization, transformers, GNNs, GANs/flows, VAEs/ELBO, diffusion/score matching, RL, and theory.
    - **Stage 3A — Inside LLMs (1):** **[[AI/01_Courses/Build_LLM_From_Scratch/Build_LLM_From_Scratch|Build a Large Language Model From Scratch (Sebastian Raschka)]]** — 7-day study plan (`[[AI/01_Courses/Build_LLM_From_Scratch/00_Study_Plan|00_Study_Plan]]`): BPE and sliding windows, embeddings, causal/multi-head attention, full GPT implementation, pretraining/decoding, classification/instruction fine-tuning, and LoRA.
    - **Stage 3B — Inside LLMs (2):** **[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model From Scratch (Sebastian Raschka)]]** — 9-day study plan (`[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]]`): deterministic math verifiers, CoT sampling and self-consistency, self-refinement and log-probability scoring, RLVR with GRPO, clipping/KL/format rewards, and reasoning distillation.
    - **Stage 4 — AI Systems:** **[[AI/01_Courses/AI_Engineering_Huyen/AI_Engineering|AI Engineering (Chip Huyen, Ch. 1–10)]]** — 12-day study plan (`[[AI/01_Courses/AI_Engineering_Huyen/00_Study_Plan|00_Study_Plan]]`): evaluation and model selection, prompting, RAG, agents, fine-tuning, dataset engineering, inference optimization, progressive architecture, and user feedback loops.
    - **Stage 5 — Evals:** **[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Evals for AI Engineers / Agent Evaluation (Shankar & Husain)]]** — 16-day study plan (`[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00_Study_Plan]]`): Three Gulfs and error analysis, graders, calibrated LLM-as-a-judge (TPR/TNR, κ, Rogan–Gladen), `pass@k`/`pass^k`/Wilson statistics, benchmarks, isolated harnesses, Swiss Cheese CI/CD, red teaming, and optimization cascades.
    - **Stage 6 — AI Agents:** **[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents (Grootendorst & Alammar)]]** — 6-day study plan (`[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]]`): CoALA memory architectures and context engineering, tool usage/learning, MCP, planning/reflection, evaluation touchpoints, single-/multi-agent architectures, multimodal and coding agents, fine-tuning, and SLMs.
    - **Stage 7 (Bonus — Hardware & Serving):** **[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering (Chris Fregly)]]** — 7-day study plan (`[[AI/01_Courses/AI_Systems_Performance_Engineering/00_Study_Plan|00_Study_Plan]]`): superchips, OS/Kubernetes and goodput, NCCL/RDMA and storage I/O, GPU architecture/CUDA/Roofline, kernel fusion/Triton/compiler and parallelism, disaggregated prefill–decode, KV cache, and dynamic optimization.
  - **Companion tracks (all with `00_Study_Plan.md`):**
    - **[[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch (20-Phase Deep Dive)]]** (`[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|12-day study plan]]`) — Build the core stack yourself: math and classical ML, autograd, transformers, generative models, RL, LLMs from scratch, multimodal, tools and protocols, agents and swarms, serving, safety, and capstone projects.
    - **[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering (Notes 01–06)]]** (`[[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|6-day study plan]]`) — LLM APIs and model selection, system-prompt architecture, identity/roles/OAuth, prompt caching and model routing, guardrails and safety, and observability and continual evaluation.
    - **[[AI/01_Courses/RAG_Mastery/RAG|RAG & Embeddings Track (Notes 01–06)]]** (`[[AI/01_Courses/RAG_Mastery/00_Study_Plan|6-day study plan]]`) — Document parsing, structure-aware and parent-child chunking, Contextual Retrieval, vector embeddings math (Cosine, Dot Product, L2, Matryoshka), HNSW and quantization, Hybrid Search (BM25 + Dense + RRF), Cross-Encoder reranking, RAGAS evaluation, OWASP LLM01/LLM08 security, and a 12-symptom troubleshooting cheat sheet.
    - **[[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents, MCP & Code Mode Track]]** (`[[AI/01_Courses/Agents_MCP_And_SDLC/00_Study_Plan|7-day study plan]]`) — Deterministic workflows vs. autonomous ReAct agents, ACI tool design, agent memory, **[[AI/01_Courses/Agents_MCP_And_SDLC/04_MCP|MCP (Model Context Protocol)]]**, **[[AI/01_Courses/Agents_MCP_And_SDLC/06_Code_Mode|Cloudflare Code Mode]]**, **[[AI/01_Courses/Agents_MCP_And_SDLC/07_Code_Mode_vs_MCP|Code Mode vs MCP]]**, and **[[AI/01_Courses/Agents_MCP_And_SDLC/01_Agentic_SDLC|Agentic SDLC]]**.
  - **43 canonical atomic concepts** (`02_Atomic_Concepts/`): Group 01 Foundations (11), Group 02 LLM Apps & RAG (6), Group 03 Prompting, Agents & Protocols (9), Group 04 Evaluation, Observability & Alignment (9), and Group 05 Production Infrastructure & Governance (8) — including the five new atoms on probability/Bayesian inference/information theory, CNNs/ResNets/normalization/GNNs, deep-learning theory/double descent, reasoning models/RLVR/GRPO/test-time compute, and GPU architecture/CUDA/Roofline/distributed training.
  - **Labs, cheat sheets, and exams (`03_Labs_And_Practice/`):** 6 hands-on lab packs (including new Math & Deep Learning — 6 Labs, LLM & Reasoning Model — 6 Labs, and AI Agents & Systems Performance — 5 Labs), 6 cheat sheets (including new Math & Deep Learning and LLM, Reasoning & Systems Performance sheets), 4 practice exams including the **[[AI/03_Labs_And_Practice/Practice_Exams/GOAT_AI_Comprehensive_Exam_40Q|Comprehensive AI Mastery — 40-Question Exam]]** (all seven stages, hidden solutions, pass bar 32/40), and the [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]].

---

## 2. Citrix & Virtual Desktop Infrastructure (`Learning/Citrix/`)

- **[[Citrix/Citrix|Citrix & VDI Architecture Hub]]** — How all six Citrix components interact from user login to session launch.
  - **[[Citrix/CitrixCloud/CitrixCloud|Citrix Cloud (Citrix DaaS) (Notes 01–03)]]** — Control plane vs. resource location split, machine catalogs, delivery groups, policies, and HDX Adaptive Transport (EDT over UDP).
  - **[[Citrix/CCC/CCC|Citrix Cloud Connector (CCC) (Notes 01–08)]]** — Outbound TCP 443 control channel, VDA registration, StoreFront/STA flows, firewall port matrix, operations, lab self-test, cheat sheet, and diagrams.
  - **[[Citrix/PVS/PVS|Citrix Provisioning (PVS) (Notes 01–05)]]** — Real-time vDisk block streaming (`StreamProcess` vs. `SoapServer`), Private vs. Standard modes, the 5 Write Cache types (RAM with Disk Overflow), VHDX/AVHDX versioning chains, PXE vs. BDM target boot, Imaging Wizard 3-phase capture, and LTSR upgrade concepts.
  - **[[Citrix/Seamless/Seamless|Citrix Seamless Launch & RSOP Timeouts (Note 01)]]** — How `wfshell.exe` and the TWI seamless engine track windows, why App-V helpers and slow Group Policy / RSOP DC lookups trigger launch timeouts (`6004/6001`, `UPM 5007`), and `LogoffCheckSysProcs` / `ApplicationLaunchWaitTimeoutMS` tuning.
  - **[[Citrix/FAS|Citrix Federated Authentication Service (FAS)]]** — Bridging SAML/OIDC web sign-in to Windows AD smart-card logon via virtual per-user certificates issued by an Enterprise CA.
  - **[[Citrix/LAS|Citrix License Server (LAS)]]** — FlexNet license checkout (`27000/TCP` → `7279/TCP`), PVS boot-time vs. CVAD session-time checkouts, heartbeats, and grace periods.

---

## 3. Microsoft Windows Server, VDI, Azure & BI (`Learning/Microsoft/`)

- **[[Microsoft/Microsoft|Microsoft & Cloud Hub]]** — How AD, GPOs, FSLogix, AppLocker, App-V, Windows VDI Internals, Azure, and Power BI fit together.
  - **[[Microsoft/AD/AD|Active Directory (AD DS) (Notes 01–08)]]** — AuthN/AuthZ, SIDs & access tokens, Forests/Trees/Domains/Partitions (`NTDS.dit`), Global Catalog (`GC://:3268`), AGDLP group nesting, gMSAs, Kerberos 6-step ticket flow, DNS DC Locator, KCC replication, FSMO roles, Group Policy, CLI/PS tools, Entra ID Hybrid sync, LDAP range paging (`member;range=0-1499`), and Task Scheduler `S4U` traps.
  - **[[Microsoft/FsLogix/FsLogix|FSLogix (Notes 01–04)]]** — Kernel filter drivers (`frxsvc`, `frxdrv.sys`, `frxdrvvt.sys`), Profile vs. ODFC Containers, Cloud Cache (`CCDLocations`), Application Masking (`.fxr`/`.fxa` rule sets), sign-in VHDX mount flow, `Redirections.xml`, concurrency modes, and troubleshooting locked VHDX / temp profiles.
  - **[[Microsoft/AppLocker/AppLocker|AppLocker (Notes 01–03)]]** — Rule collections (Exe, Script, MSI, DLL, Packaged), Publisher/Path/Hash conditions, AuditOnly vs. EnforceMode, default rules pitfall, and AppLocker vs. SRP/WDAC.
  - **[[Microsoft/App-V/App-V|Microsoft App-V 5 (Notes 01–03)]]** — Application virtualization & sequencing, virtual filesystems/registries (VFS/VREG), Publishing Server vs. standalone client, Connection Groups, and Server 2025 / deprecation lifecycle.
  - **[[Microsoft/Windows_VDI_Internals/Windows_VDI_Internals|Windows VDI Internals & Sealing (Notes 01–02)]]** — MDE `senseGuid` cloning & 2-stage golden-image sealing, `DISM` provisioned AppX, UEFI Secure Boot `CA 2023` rollover (`db`/`dbx`), vTPM/Credential Guard firmware parity, WinRM `5985`/`5986`, and PS7 parallel runspaces.
  - **[[Microsoft/Azure/Azure|Microsoft Azure Hub]]** — Cloud administration and virtual desktop tracks:
    - **[[Microsoft/Azure/AZ-104/AZ-104|Microsoft Azure Administrator (AZ-104) (25 Topic Notes + Objective Map + Labs + Exam Dump)]]** — Complete certification study track across Identity & Governance, Storage, Compute, Networking, Monitoring & Recovery, Hands-On Labs, Cheat Sheet, Glossary, practice questions and an official-objective coverage map.
    - **[[Microsoft/Azure/AVD/AVD|Azure Virtual Desktop (AVD) (Notes 01–07)]]** — Control plane vs. data plane, host pools & RBAC (`useApplications`), `WVDConnections` + DCE/DCR diagnostics, user KPI sweep-line maths, Reverse Connect & Shortpath & Private Link, Pooled/Personal Scaling Plans, Provisioned v2 SSD + Entra Kerberos + OneDrive KFM, and Confidential VMs (AMD SEV-SNP + HSM CMK).
  - **[[Microsoft/PowerBI/PowerBI|Power BI Modeling, DAX & Dynamic RLS (Notes 01–02)]]** — Star Schema (`1:*`), grain discipline, DAX filter vs. row context (`CALCULATE`), Power Query M, row-matched Dynamic RLS (`Viewer` role rule), and PBIP (`TMDL` + `PBIR`) source control.

---

## 4. DevOps, Infrastructure as Code & Version Control (`Learning/DevOps/`)

- **[[DevOps/DevOps|DevOps, IaC & Version Control Hub]]** — End-to-end delivery pipeline from source control through cloud provisioning, CI/CD, and golden-image automation:
  - **[[DevOps/Git/Git|Git Internals & Workflows (Notes 01–06)]]** — Snapshots vs. diffs, the three states (working tree, index, `HEAD`), `.git/objects` (`blob`, `tree`, `commit`, `tag`) & refs/reflog, branching/merge/rebase DAGs, remotes & collaboration workflows, and the daily command + undo ladder.
  - **[[DevOps/Terraform/Terraform|Terraform (8 Themes, 33 Notes)]]** — Complete AZ-104-style Azure-first IaC mastery vault synthesized from 6 books + Terraform 1.10–1.12 / `azurerm` 4.x / OpenTofu: 10-Week Study Plan, Foundations (IaC principles, State Triplet, Azure auth ladder), HCL Language (types, functions, `for_each`/`dynamic`, utility providers), Engine & State (DAG, `azurerm` Blob backend, isolation, state surgery, debugging), Modules & Architecture (CUPID, composition, multi-subscription, stack design forces), Azure Workloads (Networking/Private Link, VMs/VMSS/Packer, AKS + Workload Identity/CSI, Functions/App Service & zero-downtime), Security/Testing/CI-CD (ephemeral/write-only secrets, `terraform test`/Terratest, OPA/Sentinel/Azure Policy/FinOps, GitHub Actions OIDC, HCP/TACOS), Enterprise Scale & Internals (Landing Zones `10→40→50→60`, custom Go providers, OpenTofu), and Practice & Reference (8 Hands-On Azure Labs, CLI/HCL Cheat Sheet, 30-Q Practice Exam & Objective Map, A–Z Glossary).
  - **[[DevOps/GitHub_Actions/GitHub_Actions|GitHub Actions & Azure OIDC (Notes 01–02)]]** — Workflows, triggers, `concurrency`, reusable pipelines vs. composite actions, private VNet self-hosted runners, `tfcmt` PR diffs, and passwordless Entra ID OIDC federation (`id-token: write`, FIC subject claims).
  - **[[DevOps/Packer_Image_Factory/Packer_Image_Factory|Packer Image Factory & Compute Gallery (Note 01)]]** — HCL2 templates, disposable build VMs, `Sysprep /mode:vm`, Managed Image capture constraints for Confidential VMs, and Azure Compute Gallery replication.
  - **[[DevOps/Ansible_Windows/Ansible_Windows|Ansible for Windows (WinRM) (Note 01)]]** — Agentless push automation from Linux CI runners to Windows hosts over WinRM `5986`, playbooks/roles/variables, idempotency, and `ansible.windows` modules (`win_regedit`, `win_updates`, `win_powershell`).

---

## 5. Monitoring & Observability (`Learning/Monitoring/`)

- **[[Monitoring/Monitoring|Monitoring & Observability Hub]]** — Telemetry collection, log indexing, and alerting theory.
  - **[[Monitoring/Splunk/Splunk|Splunk Architecture, Universal Forwarder & SPL (Notes 01–02)]]** — Universal Forwarder vs. Heavy Forwarder, `inputs.conf` (`monitor`, `WinEventLog`, `perfmon`, scripted inputs), `outputs.conf` (`tcpout`, load balancing, queues), configuration precedence & `btool`, golden-image `clone-prep-clear-config`, Indexer buckets (`hot`/`warm`/`cold`/`frozen`), and SPL search essentials.

---

## 6. Nutanix & Hyperconverged Infrastructure (`Learning/Nutanix/`)

- **[[Nutanix/Nutanix|Nutanix & HCI Hub]]** — Platform-level theory (HCI, cloud solution packages NCI/NCM/NUS/NDB/EUC, AOS/AHV/Prism stack) and the entry point for every Nutanix University course track.
  - **[[Nutanix/NHCF/NHCF|Hybrid Cloud Fundamentals (NHCF learning path) (Notes 01–09)]]** — The NCA-level entry ramp, from the Nutanix University NHCF learning path (nine short courses, ~4½ h): fundamental Nutanix concepts (cluster/node/CVM, Prism Element vs Central, Hardware dashboard, Pulse, Support & Insights Portal), storage fundamentals (AOS constructs, replication factor, failure domains, fault tolerance, containers), networking fundamentals (AHV bridges, bonds, VLANs/IPAM, Network Visualizer, PC network dashboards), image management (the Image Service, import vs upload, placement policies), Prism Central categories (key–value tagging and the category→policy pattern), VM management (create/clone, recovery points, QCOW2 export), performance fundamentals (Analysis dashboard, charts, reports), health fundamentals (PE/PC health, alerts, events, NCC, log collection) and LCM fundamentals (rolling upgrades, inventory and update scope across Prism Element and Prism Central by version) — with every course's scored quiz reproduced with answers. Feeds **NCA** certification and the [[Nutanix/ECA/ECA|ECA]] deep track.
  - **[[Nutanix/ECA/ECA|Enterprise Cloud Administration (ECA 6.10) (Notes 01–12)]]** — Complete study track from the Nutanix University ECA Online 6.10 course: AOS services (Zookeeper, Cassandra, Stargate, Curator), Prism Element vs Prism Central, AHV networking (OVS, bonds, subnets, segmentation, subnet extension), image service and placement policies, VM management (templates, NGT, projects, affinity, X-Play playbooks), DSF storage constructs (RF, containers, volume groups, dedup/compression/EC-X), data protection (protection domains, Metro Availability, NearSync, Nutanix DR, PCBR), security (RBAC, Flow microsegmentation, DARE/KMS), workload migration with Nutanix Move, performance monitoring (Analysis, reports, capacity planning), health monitoring (NCC, logs, syslog), LCM maintenance and upgrades, and performance troubleshooting (inefficient VMs, anomaly detection) — with all course knowledge-check Q&As. Maps to **NCP-MCI 6.x**.
  - **[[Nutanix/AAPM/AAPM|Advanced Administration & Performance Management (AAPM 6.10) (Notes 01–09)]]** — The advanced follow-on to ECA, from the Nutanix University AAPM Online 6.10 course: the diagnostic method (NCC, cluster validation, `tcpdump`/traffic mirroring, USE method, Acropolis failures, alerts/charts/reports), AOS storage internals (constructs, I/O data path, RF/block-rack awareness, thin provisioning/cloning/dedup/compression/EC, ILM/data locality/vDisk sharding), physical network design (leaf-spine, MLAG/LACP, bond modes) and Flow Virtual Networking overlays (VPCs, overlay subnets, NAT/No-NAT gateways, floating IPs, policies), cluster security (STIG/SCMA, SAML IdP, IAM, CVM traffic segmentation, Security Central, encryption, audit) and Flow Network Security microsegmentation (category taxonomy, four current-generation policy types plus Next-Gen Shared Services), VM performance (vCPU/vRAM, CVM memory, PC scale-out, vNUMA, GPU passthrough/vGPU, REST/aCLI/PowerShell provisioning), and BC/DR from theory (RPO/RTO, web-scale protection, ransomware, self-service restore) to implementation (AZ pairing, protection policies, recovery plans, failover/failback) — with all course knowledge-check Q&As. Maps to **NCM-MCI 6.10**.
  - **[[Nutanix/NC2A/NC2A|Cloud Clusters on Azure Administration (NC2A-Azure 6.6) (Notes 01–03)]]** — The NC2 hybrid-cloud specialization, from the Nutanix University NC2A-Azure Online 6.6 course: what NC2 is and its use cases, the My Nutanix → NC2 console chain, subscription plans, the entity hierarchy (Customer → Organization → Cluster) and user roles/authentication; Azure deployment prerequisites (app registrations, resource groups, the two-VNet design, NAT/VPN gateways, Flow networking, cloud-account connection, on-prem connectivity); and day-2 operations (cluster capacity updates, hibernate/resume/terminate lifecycle, UVM networks, user VMs, backup/recovery and Cluster Protect, monitoring, maintenance and troubleshooting) — with all 24 course quiz Q&As. Foundation for **NCP-CI Azure**.
  - **[[Nutanix/NMCAA/NMCAA|Multicloud Automation Administration (NMCAA Online) (Notes 01–05)]]** — The automation specialization, from the Nutanix University NMCAA Online course: X-Play playbooks (six trigger types, eight action categories, Action Gallery, manually running and exporting playbooks, Autopilot KPI-driven remediation, reports), NCM Self-Service (formerly Calm: enabling it, Nutanix accounts, projects and quota enforcement, categories, Policy Engine, marketplace, VPC tunnels), blueprints and runbooks (component anatomy, single/multi-VM canvas, credentials at every level, marketplace publishing, endpoints, runbook task types, runbook audit, the X-Play↔Self-Service bridge), advanced Self-Service (variables and their types, inheritance, `@@{macro}@@` syntax, script types, the shared Library) and configuration troubleshooting (Applications page, plays, log archive) — with all 20 course knowledge-check Q&As.
  - **[[Nutanix/NAIA/NAIA|Enterprise AI Administration (NAIA 6.10) (Notes 01–03)]]** — The GenAI specialization, from the Nutanix University NAIA Online 6.10 course: what Nutanix Enterprise AI (NAI) is, deployment workflow/types and requirements (Kubernetes on NKP/EKS/AKS/GKE, GPU configuration, storage classes), the three install paths (NKP catalog, Helm, air-gapped) and first login; user/role administration and the HF/NGC credential flow, model onboarding (pre-validated vs custom NIMs), endpoints (Knative concurrency, hibernation) and API keys; and the observability stack (Prometheus, dashboards, audit events) with the seven-issue troubleshooting playbook — with all 20 course knowledge-check Q&As. Foundation for **NCP-AI 6.10**.

---

## 7. Networking & Protocols (`Learning/Networking/`)

- **[[Networking/Networking|Networking Hub]]** — Transport, HTTP transfer, and protocol fundamentals.
  - **[[Networking/HTTP/HTTP|HTTP Downloads & Transfer Integrity (Notes 01–02)]]** — Environment-neutral theory of HTTP file transfers: `GET`/`HEAD`, redirects, `Content-Length`, `Content-Disposition`, `Accept-Ranges`, inclusive byte ranges, `206 Partial Content`, `Content-Range`, `ETag`/`If-Range`, resumable state, SHA-256 versus authenticity, parallel segmentation with `aria2`, `.aria2` control files, sparse files, anti-bot/JavaScript landing pages, rate-limit etiquette and safe finalisation.

---

## 8. Core Knowledge & Reliability (`Learning/Core Knowledge/`)

- **[[Core Knowledge/Core Knowledge|Core Knowledge Hub]]** — Cross-cutting systems architecture and reliability fundamentals.
  - **[[Core Knowledge/High Availability/High Availability|High Availability Fundamentals (Note 01)]]** — Availability budgets, RTO/RPO, failure domains, SPOFs, redundancy versus backup, quorum, fencing, split-brain, active/passive versus active/active, state replication and health checks.

---

## 9. Linux & Self-Hosting (`Learning/Self-Hosting/`)

- **[[Self-Hosting/Self-Hosting|Linux & Self-Hosting (Notes 01–06)]]** — Environment-neutral theory of running your own server: Proxmox VMs and LXCs, Linux storage/permissions/systemd, Docker containers and networking, DNS/TLS/reverse proxies/WireGuard, data durability (backups and CouchDB sync), and observability/monitoring/alerting.

---

## History

- **24/11/2026:** Reframed `Learning/` as **environment-neutral product theory** rather than vendor-neutral theory: vendor product concepts belong here, while company-specific deployment details belong in implementation notes. Genericized the company-specific examples in RAG 01, AI Platform 02, AD 04 and AD 06, added the verified 2026 Entra Cloud Sync transition notice to AD 07, and linked the new AZ-104 official-objective map.
- **25/11/2026:** Added the **Networking & HTTP** track: byte ranges, resume, integrity, parallel download managers and safe handling of JavaScript-protected file pages.
- **29/11/2026:** Added the **Reliability & High Availability** track covering RTO/RPO, failure domains, quorum, fencing and HA patterns.
- **10/12/2026:** Expanded from-scratch theory for AVD, BI reporting & VDI operations: added **AVD Chapters 04–07** (Reverse Connect/Shortpath/Private Link, Scaling Plans & Teams, FSLogix/Provisioned v2/Entra Kerberos/OneDrive KFM, Confidential VMs & HSM CMK), **Terraform Chapter 11** (`azurerm` Blob state & layered landing zones), **AD Chapter 08** (`GC://`, LDAP range paging & Task Scheduler `S4U`), and three new tracks (**`Learning/DevOps/`** covering GitHub Actions/OIDC, Packer Image Factory & Ansible for Windows; **`Learning/Microsoft/PowerBI/`** covering Star Schema/DAX/Dynamic RLS/PBIP; and **`Learning/Microsoft/Windows_VDI_Internals/`** covering MDE sealing, UEFI Secure Boot CA 2023 & WinRM parallel remoting).
- **15/12/2026:** Added track **9. Linux & Self-Hosting** (`Learning/Self-Hosting/`, Notes 01–06); rewrote **Terraform** from scratch as a 15-chapter Azure-first book synthesized from 6 books + Terraform 1.10–1.12 / `azurerm` 4.x / OpenTofu; consolidated the `Learning/` hierarchy by moving `Terraform/` and `Git/` into `Learning/DevOps/`, adding missing domain hubs (`Core Knowledge.md`, `Monitoring.md`, `Networking.md`, `Microsoft/Azure/Azure.md`), and indexing `Learning/AI/Platform/` in this hub.
- **16/12/2026:** Rebuilt `Learning/DevOps/Terraform/` into an AZ-104-style 8-theme, 33-note Azure-first mastery vault (12,000+ lines synthesized from all 6 books, with 10-week study plan, 8 hands-on Azure labs, CLI/HCL cheat sheet, 30-question practice exam + objective map, and A–Z glossary), verified end-to-end by independent copy-editing and technical verification worker bots.
- **21/12/2026:** Added and expanded **AI Agent Evaluation Mastery Course** (`Learning/AI/Agent_Evaluation/`, 5 themes, 19 notes, synthesized from Shankar & Husain's *Evals for AI Engineers* [O'Reilly, 2026] and Anthropic's *Demystifying Evals for AI Agents*): 16-day study plan, Three Gulfs & error analysis, collaborative alignment, deterministic/outcome & calibrated LLM-as-a-judge grading (Train/Dev/Test splits + Rogan-Gladen bootstrap CIs), `pass@k`/`pass^k`/Wilson statistics, 4-stage tool eval & Transition Failure Heatmaps, multi-turn/synthetic-RAG/computer-use benchmarks, isolated harnesses & frameworks, CI/CD Swiss Cheese, guardrails & judge drift, safety/red-team evals, custom human-review UIs & trace EDA, systematic accuracy/cost improvement (cascades, routing, LoRA), 7 runnable Python/pytest labs, desk cheat sheet, 35-question practice exam, and 105-term A–Z glossary.
