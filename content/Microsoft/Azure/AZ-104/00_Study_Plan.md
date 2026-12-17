---
tags: [azure, az-104, study-plan, learning]
created: 2026-10-21
updated: 2026-11-24
source:
  - https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104
  - https://learn.microsoft.com/en-us/training/paths/az-104-administrator-prerequisites/
---

# 00 — AZ-104 study plan (8 weeks)

> Up: [[AZ-104|AZ-104 index]]

**Goal:** go from "I've never opened the Azure portal" to passing AZ-104 with a working lab you can explain in an interview.

**Time budget:** 6–8 hours/week for 8 weeks (~50–65 hours). If you already administer Microsoft 365 or Windows Server, you can compress to 5–6 weeks; if Azure is completely new, take 10–12 weeks.

## Before you start

- [ ] An Azure subscription (free account, PAYG, or Visual Studio credits).
- [ ] A password manager and MFA on the account.
- [ ] A budget with alerts (start at €/$20–50 for labs).
- [ ] Azure CLI and/or PowerShell 7 installed locally (or use Cloud Shell).
- [ ] VS Code + Bicep extension.
- [ ] A notebook or this vault for lab notes.
- [ ] A calendar block: 2 × 3-hour sessions or 4 × 90-minute sessions per week.

> [!warning] Use a dedicated lab subscription
> Don't learn in a production subscription. Create a `az104-lab` subscription (or resource group) and delete it at the end. Set a budget and auto-shutdown before your first VM.

## Weekly plan

### Week 1 — Foundations and tools

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[01_Azure_Hierarchy_And_Regions\|Hierarchy and regions]] | Draw your tenant → MG → subscription → RG design |
| 2 | [[02_ARM_Bicep_And_Tools\|ARM, Bicep, CLI, PowerShell]] | Deploy a storage account from Bicep |
| 3 | [[03_Cost_Tags_And_Advisor\|Cost, tags, Advisor]] | Create a budget + tag policy |
| 4 | Review + exercises | Score ≥ 70% on Foundations exercises |

**Lab:** [[01_Hands_On_Labs#Lab 1 — Governance foundation|Lab 1]].

### Week 2 — Identity and governance

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[01_Microsoft_Entra_ID\|Entra ID, users, groups, devices]] | Create 3 users, 2 groups, 1 guest |
| 2 | [[01_Microsoft_Entra_ID\|SSPR and branding]] | Enable SSPR for a test group |
| 3 | [[02_RBAC\|RBAC]] | Assign Reader/Contributor/custom role at 3 scopes |
| 4 | [[03_Azure_Policy_And_Locks\|Policy and locks]] | Deny a region + require a tag |

**Lab:** [[01_Hands_On_Labs#Lab 2 — Identity and least privilege|Lab 2]].

### Week 3 — Storage

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[01_Storage_Accounts_And_Redundancy\|Storage accounts and redundancy]] | Create LRS + ZRS accounts, compare |
| 2 | [[02_Blob_Storage\|Blob storage]] | Upload, lifecycle, soft delete, snapshot |
| 3 | [[03_Storage_Security\|Storage security]] | SAS, stored policy, firewall, private endpoint |
| 4 | [[04_Azure_Files_And_File_Sync\|Files and File Sync]] | Create/mount a share, AzCopy a folder |

**Lab:** [[01_Hands_On_Labs#Lab 3 — Storage end-to-end|Lab 3]] and [[01_Hands_On_Labs#Lab 4 — Azure Files|Lab 4]].

### Week 4 — Compute part 1

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[01_Virtual_Machines\|VMs, sizing, disks]] | Create a Linux + Windows VM |
| 2 | [[02_Availability_And_Scaling\|Availability and scaling]] | Availability set + VMSS autoscale |
| 3 | [[03_App_Service\|App Service]] | Deploy an app with a staging slot |
| 4 | [[04_Containers\|Containers]] | ACR + ACI + Container App |

**Lab:** [[01_Hands_On_Labs#Lab 5 — Virtual machines|Lab 5]] and [[01_Hands_On_Labs#Lab 6 — App Service|Lab 6]].

### Week 5 — Networking part 1

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[01_VNets_Subnets_And_IP\|VNets, subnets, IP]] | Design and create a 3-tier VNet |
| 2 | [[02_NSG_And_Bastion\|NSG and Bastion]] | Allow 80/443, deny RDP, deploy Bastion |
| 3 | [[03_Azure_DNS\|DNS]] | Public zone + private zone + alias |
| 4 | [[04_VNet_Peering\|Peering]] | Hub-spoke with gateway transit settings |

**Lab:** [[01_Hands_On_Labs#Lab 7 — Networking and NSG|Lab 7]] and [[01_Hands_On_Labs#Lab 8 — Peering and DNS|Lab 8]].

### Week 6 — Networking part 2

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[05_Routing_Endpoints_PrivateLink\|Routing, UDR, endpoints]] | Forced tunneling + private endpoint |
| 2 | [[06_Load_Balancing\|Load balancing]] | Standard LB with 2 VMs + probe |
| 3 | [[06_Load_Balancing\|App Gateway]] | Path-based routing (watch cost) |
| 4 | Review + troubleshooting | IP flow verify / next hop drills |

**Lab:** [[01_Hands_On_Labs#Lab 9 — Load balancing|Lab 9]] and [[01_Hands_On_Labs#Lab 10 — Private endpoint|Lab 10]].

### Week 7 — Monitoring and recovery

| Day | Focus | Deliverable |
|---|---|---|
| 1 | [[01_Azure_Monitor\|Azure Monitor]] | Diagnostic settings + metrics |
| 2 | [[02_Log_Analytics_And_KQL\|Log Analytics and KQL]] | 10 queries |
| 3 | [[03_Alerts\|Alerts]] | CPU + failed-logon alerts |
| 4 | [[04_Network_Watcher\|Network Watcher]] + [[05_Backup_And_Site_Recovery\|Backup/ASR]] | Backup + restore a VM |

**Lab:** [[01_Hands_On_Labs#Lab 11 — Monitoring|Lab 11]] and [[01_Hands_On_Labs#Lab 12 — Backup and restore|Lab 12]].

### Week 8 — Consolidation

| Day | Focus |
|---|---|
| 1 | Re-read [[03_Cheat_Sheet\|cheat sheet]] and [[08_Exam_Objective_Map\|objective map]]; fix weak spots |
| 2 | [[02_Practice_Questions\|Practice questions]] (first pass, open book) |
| 3 | Second pass, closed book; review every wrong answer |
| 4 | Microsoft practice assessment + exam booking |
| 5 | Light review, sleep, exam |

## Daily rhythm (90 minutes)

1. **10 min** — recall yesterday (no notes): explain one concept out loud.
2. **30 min** — read one note, highlight only exam-critical tables.
3. **35 min** — do the exercises *before* opening solutions.
4. **10 min** — write 3 bullets in your own words + one question to revisit.
5. **5 min** — plan tomorrow.

## Active-recall prompts

Use these to test yourself:

- "Explain the difference between a management group and a subscription."
- "When would I use a service endpoint instead of a private endpoint?"
- "Why can a Reader not read blob data?"
- "What happens to a VM when I stop it vs deallocate it?"
- "How does a UDR interact with a BGP route?"
- "What licence do I need for SSPR writeback?"
- "Which vault for blob backups?"
- "What is the difference between an availability set and a zone?"

If you can answer these in 60 seconds each, you're close.

## Resources

| Resource | Use |
|---|---|
| [Microsoft Learn AZ-104 path](https://learn.microsoft.com/en-us/training/paths/az-104-administrator-prerequisites/) | Structured modules + sandbox |
| [Microsoft practice assessment](https://aka.ms/AZ104-PA) | Current official question style (recommended) |
| [Legacy Learn practice assessment](https://aka.ms/AZ104-LearnPA) | Older assessment; no longer updated |
| [AZ-104 GitHub labs](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator) | Instructor-led lab instructions |
| [John Savill's Technical Training](https://www.youtube.com/@NTFAQGuy) | Deep-dive AZ-104 study cram |
| [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) | Design patterns |
| [Azure updates](https://azure.microsoft.com/updates/) | Retirement/changes |
| [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/products/) | Troubleshooting |

## Exam-day tips

- Read the **last sentence** first — it usually contains the actual question.
- Watch for **"cheapest"**, **"least privilege"**, **"minimum effort"**, **"existing"** — they change the answer.
- Eliminate options that use a **retired SKU** (Basic public IP/LB) or a service that can't do the job (NSG for FQDN, LB for path routing).
- For "which tool" questions, anchor on layer: L4 = LB, L7 = App Gateway/Front Door, DNS = Traffic Manager.
- For "which storage" questions, anchor on protocol: SMB/NFS = Files, object = Blob, disk = managed disk.
- Don't leave blanks; flag and return.
- The exam is scenario-heavy — practice explaining *why* an option is wrong, not just which is right.

## If you fail

1. Read your score report by domain.
2. Re-do the labs for the weakest domain, not just the notes.
3. Re-take the Microsoft practice assessment until ≥ 85%.
4. Rebook after 1–2 weeks; focus on the lowest domain first.
5. Don't memorise question dumps — the exam randomises and penalises shallow knowledge.

## Progress log

| Week | Date | Hours | Labs done | Confidence (1–5) | Notes |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
