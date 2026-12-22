---
tags: [nutanix, hci, ai, genai, kubernetes, nai, learning, hub, index]
created: 2026-11-18
updated: 2026-12-22
source:
  - Nutanix University — Nutanix Enterprise AI Administration (NAIA) Online 6.10 (~12 h 10 m)
---

# Nutanix NAIA — Enterprise AI Administration (6.10)

> Up: [[Nutanix/Nutanix|Nutanix & HCI Hub]] · Foundation: [[Nutanix/ECA/ECA|Nutanix ECA]] · AI theory: [[AI/00_MOCs/MOC_AI|Learning/AI hub]]

This is the study track distilled from the **Nutanix University NAIA Online 6.10** course (code `NAIA-610`, ~12 h 10 m, published Jul 2025) — the **GenAI administration specialization** of the Nutanix curriculum. **Nutanix Enterprise AI (NAI)** is Nutanix's platform for running generative-AI workloads *inside your own infrastructure*: a Kubernetes-borne service (on **NKP, EKS, AKS or GKE**) that serves LLMs through managed **endpoints** with per-tenant **projects, roles and API keys** — the data-sovereign alternative to public AI APIs. Where the vault's [[AI/00_MOCs/MOC_AI|AI tracks]] cover the theory of LLMs, endpoints and retrieval, this track is the infrastructure side: deploying the platform, wiring it to GPUs and storage, onboarding models, and keeping it observable.

- **Course:** NAIA Online 6.10 · English · e-learning · **6 modules** — an intro video, **3 content modules** (= chapters 01–03 below), an **ungraded final assignment** and a feedback survey
- **Prerequisites:** working knowledge of the Nutanix stack and Kubernetes; comfort with AI/ML vocabulary
- **Certification:** NAIA is officially paired with the **NCP-AI 6.10** certification — the *NCP-AI 6.10 Exam Readiness* and *Practice Exam* courses on Nutanix University are its follow-ons.

> [!tip] Chapter and image numbering
> Like AAPM, the course's content modules run 2–4 (module 1 is the intro video), so chapters 01–03 map to modules 2–4. Image file prefixes in [[Nutanix/NAIA/images/README|images/]] keep the **course module numbers** (`02_*`…`04_*`).

---

## The chapters

| # | Chapter | The storyline in one line |
|---|---|---|
| 01 | [[Nutanix/NAIA/01_Introduction_and_Installation\|Introduction & Installation]] | What NAI is and why you'd run GenAI on your own HCI: use cases, the deployment workflow and deployment types, requirements (Kubernetes versions, GPU configurations, storage classes), cluster setup on **NKP/EKS/AKS/GKE**, and the NAI install with first-time login |
| 02 | [[Nutanix/NAIA/02_Users_Models_Endpoints\|Users, Models & Endpoints]] | Post-install configuration: user management (roles, projects), onboarding AI/ML platforms, importing and managing **models**, exposing them as **endpoints**, and the **API key** lifecycle |
| 03 | [[Nutanix/NAIA/03_Monitoring_and_Troubleshooting\|Monitoring & Troubleshooting]] | The observability layer: metrics dashboards, audit events, and the playbook for **investigating common issues** — closing with the NCP-AI exam pointer |

## NAI in 30 seconds

| Term | Meaning |
|---|---|
| **NAI** | Nutanix Enterprise AI — a cloud-native GenAI platform deployed on Kubernetes, giving self-hosted LLM serving with your data staying put |
| **Deployment types** | How NAI lands on a K8s cluster (with GPU node pools and storage classes) — the course details the supported options |
| **Endpoint** | The served model interface — how consumers actually call an LLM (the infrastructure twin of the API concepts in [[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection\|AI Platform 01]]) |
| **API key** | Per-consumer credential for endpoint access, managed with rotation and scope |
| **Project / role** | NAI's tenancy layer — users, quotas and permissions, mirroring the Nutanix projects you know from [[Nutanix/ECA/04_Creating_and_Managing_VMs\|ECA 04]] |
| **Audit events** | The activity trail: who created/changed what, surfaced in the monitoring plane |

## How the track connects to the rest of the vault

- **The Nutanix side** assumes the platform from [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]]; Kubernetes-on-Nutanix context (NKP) appears at survey level there. Monitoring connects to [[Nutanix/ECA/10_Health_Monitoring|ECA 10]] and [[Nutanix/AAPM/01_Analyzing_Problems|AAPM 01]] for the diagnostic method.
- **The AI side** has its own theory home in this vault: the LLM/API/model-selection theory ([[AI/01_Courses/AI_Platform_Engineering/01_LLM_API_And_Model_Selection|AI Platform 01]]), RAG and retrieval ([[AI/01_Courses/RAG_Mastery/RAG|RAG track]]) and the AI hub ([[AI/00_MOCs/MOC_AI|Learning/AI]]). NAI is where that theory gets physical infrastructure.

---

## Exam pointers (NCP-AI 6.10)

- Highest-yield areas across the course: the **deployment types and requirements** (K8s versions, GPU configurations, storage classes), the **install workflow**, **user roles/projects**, the **model onboarding** path, **endpoint** configuration and the **API key** model, **metrics and audit events**, and the common-issue playbook.
- Each chapter's *Test yourself* reproduces the course knowledge checks (20 questions total) with the correct answers marked — running all three is a full practice run.
- The course is paired with the **NCP-AI 6.10 Exam Readiness** and **Practice Exam** courses on Nutanix University — those are the natural next step before booking the exam.
