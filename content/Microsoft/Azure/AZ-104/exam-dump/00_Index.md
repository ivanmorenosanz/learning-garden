---
tags: [az-104, exam-dump, index]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted from ProfExam format)
  - Answer verification — every question independently reviewed against Microsoft Learn documentation
---

# 00 — Exam dump index

> Up: [[AZ-104|AZ-104 index]]

The full **PremiumDumps AZ-104 (2026-03-31) question bank** — 606 questions decrypted from the `.vcex` file, deduplicated to **562 unique question IDs**, with answers independently reviewed against Microsoft Learn and explicit caveats where the dump is ambiguous, legacy or contradicted by current service behaviour.

## The notes

| Note | Dump occurrences | Unique entries |
|---|---:|---:|
| **Identity & governance** | | |
| [[01_Identity_and_Governance/Entra ID users, groups and licences (1 of 2)\|Entra ID users & groups (1)]] | 30 | 30 |
| [[01_Identity_and_Governance/Entra ID users, groups and licences (2 of 2)\|Entra ID users & groups (2)]] | 30 | 30 |
| [[01_Identity_and_Governance/RBAC and custom roles\|RBAC & custom roles]] | 20 | 12 |
| [[01_Identity_and_Governance/Azure Policy, locks and tags\|Policy, locks & tags]] | 8 | 8 |
| [[01_Identity_and_Governance/Moving resources and subscriptions\|Moving resources & subscriptions]] | 9 | 9 |
| **Storage** | | |
| [[02_Storage/Storage accounts and redundancy\|Storage accounts & redundancy]] | 29 | 29 |
| [[02_Storage/Blob storage, lifecycle and tiers\|Blob storage, lifecycle & tiers]] | 24 | 23 |
| [[02_Storage/Azure Files and File Sync\|Azure Files & File Sync]] | 34 | 27 |
| [[02_Storage/AzCopy, SAS and storage security\|AzCopy, SAS & storage security]] | 17 | 17 |
| [[02_Storage/Import-Export and Data Box\|Import/Export & Data Box]] | 3 | 3 |
| **Compute** | | |
| [[03_Compute/VMs, disks and extensions\|VMs, disks & extensions]] | 23 | 23 |
| [[03_Compute/Scale sets and availability\|Scale sets & availability]] | 19 | 19 |
| [[03_Compute/Containers - ACR, ACI and AKS (1 of 2)\|Containers ACR/ACI/AKS (1)]] | 22 | 22 |
| [[03_Compute/Containers - ACR, ACI and AKS (2 of 2)\|Containers ACR/ACI/AKS (2)]] | 22 | 22 |
| [[03_Compute/App Service plans and web apps\|App Service & web apps]] | 36 | 33 |
| [[03_Compute/ARM templates and deployments\|ARM templates & deployments]] | 26 | 26 |
| **Networking** | | |
| [[04_Networking/VNets, peering and Bastion\|VNets, peering & Bastion]] | 28 | 28 |
| [[04_Networking/NSGs and security rules (1 of 2)\|NSGs (1)]] | 20 | 20 |
| [[04_Networking/NSGs and security rules (2 of 2)\|NSGs (2)]] | 20 | 20 |
| [[04_Networking/Load balancers\|Load balancers]] | 42 | 29 |
| [[04_Networking/VPN, gateways and ExpressRoute\|VPN, gateways & ExpressRoute]] | 35 | 30 |
| [[04_Networking/DNS zones and records\|DNS zones & records]] | 16 | 16 |
| [[04_Networking/Routing, Firewall and App Gateway\|Routing, Firewall & App Gateway]] | 13 | 12 |
| **Monitoring & recovery** | | |
| [[05_Monitoring_and_Recovery/Azure Monitor, alerts and Log Analytics\|Azure Monitor & Log Analytics]] | 32 | 29 |
| [[05_Monitoring_and_Recovery/Backup and Recovery Services (1 of 2)\|Backup & Recovery (1)]] | 26 | 23 |
| [[05_Monitoring_and_Recovery/Backup and Recovery Services (2 of 2)\|Backup & Recovery (2)]] | 22 | 22 |
| **Total** | | |

`Dump occurrences` counts repeated source questions before deduplication; `Unique entries` counts the retained headings in the notes.

## How to study with this dump

1. **Cover the answer block**, read the question, commit to a choice.
2. Uncover and compare — then read **"Why the others are wrong"**: that's where the exam discriminates.
3. For every question you miss, follow the **References** links and add your own summary line.
4. Spaced repetition: do one topic note per day (~25 questions), then re-do it 3 days later.

## Answer-verification report

Each question was re-derived independently before comparing it with the dump key. The counts below describe that initial review; the 24/11 current-service caveats supersede any answer that conflicts with current documentation.

- **537/606 high confidence** — dump answer verified correct against docs
- **66 medium, 3 low** — dump answer kept (community-consistent) but genuinely ambiguous or exam-era-specific; each note flags the ambiguity in an explicit callout
- **Dump answers corrected (10)**:

| Q | Dump said | Verified answer | Why the dump was wrong |
|---|---|---|---|
| Q040 | B | **D** | Group-based licensing supports security groups and mail-enabled security groups → Group1, Group2 and Group3 |
| Q104 | B | **D** | ACI: Private networking is greyed out because Windows container groups can't join a VNet — change the **OS type**, not the networking type |
| Q193 | (corrupt region data) | No / Yes / Yes | Dump's regions marked every cell |
| Q200 | (corrupt region data) | No / No / No | A deny policy never deallocates a running VM (circulated keys say No/Yes/No — wrong) |
| Q210 | Box1: storage1–3 / Box2: Analytics3 | **storage3 only / all three workspaces** | Backup diagnostic storage must be same-region as the vault; LA workspace can be any region (dump had it backwards) |
| Q255 | Yes/Yes/Yes | **No/Yes/Yes** | Subnet allow (101) + NIC Block (125) both apply — NIC-level deny wins; priorities only compete within one NSG |
| Q259 | Endpoint3 only | **Endpoint2 and Endpoint3** | No mechanism skips Endpoint2 — the 24-hour change-detection job syncs it |
| Q336 | B (No) | **A (Yes)** | The custom deny rule blocks LB health probes; deleting it restores the probe path — dump key was wrong |
| Q507 | Yes/Yes/Yes | **No/Yes/Yes** | Public DNS zones have no auto-registration |
| Q603 | (corrupt region data) | Yes / No / Yes | Region data marked all 6 radio cells — answer re-derived from role/scope data |

> [!tip] The dump's hot-area answer geometry is corrupt for **many** questions (regions mark *every* selectable cell instead of the correct ones). All hot-area answers in these notes were re-derived from the actual exhibit images, not the dump metadata.

## Current-service and integrity caveats (24/11/2026)

The March 2026 dump predates several service changes and contains a few ambiguous items. These are flagged in-place rather than silently changing the historical key:

| Q | Issue | Current guidance |
|---|---|---|
| Q027 | Dump says synced users cannot edit `usageLocation` in Entra | `usageLocation` is editable in Entra even for AD-sourced users; `jobTitle` remains source-authoritative |
| Q073 | Dump keys DCE for IIS logs | Ordinary IIS collection uses AMA + DCR; DCE is required for Private Link and specific sources, not IIS by default |
| Q104 | Dump says ACI VNet is Linux-only | Current ACI VNet deployment supports Linux and Windows; use delegated /24+ subnet and NAT gateway egress |
| Q118 | Exactly two answers, but LB/NIC/VPN gateway are all valid public-IP targets | Treat as ambiguous; current association list includes gateway IP configurations |
| Q214/Q215/Q223 | MMA and LAD answers | MMA retired 31 Aug 2024; WAD/LAD retired 31 Mar 2026; use AMA + DCR |
| Q309 | Keys Network Performance Monitor | NPM is closed to new tests; use Connection Monitor (not offered in the old item) |
| Q340 | Answer D is right; rationale falsely says groups are unsupported | ARM-role email resolves user members of a group; service principals are excluded |
| Q415 | CLI and PowerShell can both inject cloud-init | Marked ambiguous; know `az vm create --custom-data` and `New-AzVM -CustomData` |
| Q565 | Action list/answer missing | Sequence re-derived as ZRS Recovery Services vault → policy → enable VM backup |

## Known dump quirks

- **Duplicates:** 15 repeated-question clusters containing **44 duplicate occurrences** were folded into single entries, e.g. the LB1 session-persistence question appears 14× and the "User1 assign Reader role" question 9×.
- **Contradictory variants:** [[04_Networking/VPN, gateways and ExpressRoute|Q089/Q090]] — the same question keys "service endpoints" in some dumps and "private endpoints" in others; both explained, recommendation documented.
- The dump marks only the first ~10 questions as free/demo — all 606 were recovered via the license file key.
