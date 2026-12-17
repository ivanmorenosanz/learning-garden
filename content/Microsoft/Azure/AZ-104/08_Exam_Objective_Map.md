---
tags: [azure, az-104, certification, exam-map, learning]
created: 2026-11-24
updated: 2026-11-24
source:
  - https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104
  - [[00_Index|AZ-104 exam dump index]]
---

# 08 — AZ-104 exam objective map

> Up: [[AZ-104|AZ-104 index]] · Prev: [[04_Glossary|Glossary]] · Next: [[AZ-104|Back to the study path]]

This note is the bridge between the **official exam outline** and the study material. It answers three questions: what Microsoft says it will assess, where this vault explains it, and how heavily the saved question bank exercises it. Use it to find blind spots before booking the exam.

The baseline is **Skills measured as of 17 April 2026**, checked against the live study guide on **24 November 2026**. Domain weights are unchanged. The dump contains **606 source occurrences / 562 unique IDs**; counts below use unique retained IDs and can overlap when one question tests several skills.

> [!important] How to read the status
> **Ready** = theory covers the objective. **Thin dump** = theory is strong but the saved bank barely tests it. **Gap closed** = this revision added the missing operational detail. **Legacy/ambiguous** = the dump item is stale or not uniquely answerable; current theory and the caveat in [[00_Index|the dump index]] take precedence.

## Domain weights and study priority

| Domain | Weight | Unique dump IDs | Priority |
|---|---:|---:|---|
| Manage Azure identities and governance | 20–25% | 89 | High — largest administrative workflow gap |
| Implement and manage storage | 15–20% | 99 | High — broad service/SKU/security surface |
| Deploy and manage Azure compute resources | 20–25% | 145 | High — ARM/Bicep, VMs, App Service, containers |
| Implement and manage virtual networking | 15–20% | 155 | Highest question volume — NSG/routing/DNS drills |
| Monitor and maintain Azure resources | 10–15% | 74 | Medium — agents/alerts/backup/ASR detail |

## 1 — Manage Azure identities and governance (20–25%)

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Create users and groups | [[02_Identity_And_Governance/01_Microsoft_Entra_ID\|Entra ID]] | Q149, Q313, Q485, Q486, Q489 (5) | **Gap closed** — member vs guest/bulk workflows |
| Manage user and group properties | [[02_Identity_And_Governance/01_Microsoft_Entra_ID\|Entra ID]] | Q027, Q060, Q063, Q102, Q114, Q145, Q248, Q428, Q458, Q475, Q492 (11) | **Gap closed** — source of authority, naming, expiry, admin units |
| Manage licences in Microsoft Entra ID | [[02_Identity_And_Governance/01_Microsoft_Entra_ID\|Entra ID]] | Q017, Q040, Q102, Q133, Q145, Q166, Q546 (7) | **Gap closed** — direct/group/inherited/deletion rules |
| Manage external users | [[02_Identity_And_Governance/01_Microsoft_Entra_ID\|Entra ID]] | Q026, Q031, Q060, Q079, Q141, Q253, Q494, Q503–Q505, Q543 (11) | **Gap closed** — invite APIs, CSV, restrictions, redemption |
| Configure SSPR | [[02_Identity_And_Governance/01_Microsoft_Entra_ID\|Entra ID]] | Q130, Q283, Q478 (3) | Ready; Q130 remains contested |
| Manage built-in Azure roles | [[02_Identity_And_Governance/02_RBAC\|RBAC]] | 20 items, e.g. Q004, Q235, Q321, Q515, Q603 | Ready |
| Assign roles at different scopes | [[01_Foundations/01_Azure_Hierarchy_And_Regions\|Hierarchy]], [[02_Identity_And_Governance/02_RBAC\|RBAC]] | 14 items, e.g. Q012, Q128, Q429, Q530 | Ready |
| Interpret access assignments | [[02_Identity_And_Governance/02_RBAC\|RBAC]] | 18 items, e.g. Q274, Q509, Q516, Q523, Q587 | Ready |
| Implement and manage Azure Policy | [[02_Identity_And_Governance/03_Azure_Policy_And_Locks\|Policy]] | 12 items, e.g. Q198, Q200, Q456, Q470 | Ready |
| Configure resource locks | [[02_Identity_And_Governance/03_Azure_Policy_And_Locks\|Policy]] | Q093, Q176, Q236, Q328, Q344, Q374, Q442, Q602 (8) | Ready; Q344 source exhibit incomplete |
| Apply and manage tags | [[01_Foundations/03_Cost_Tags_And_Advisor\|Cost/tags]], [[02_Identity_And_Governance/03_Azure_Policy_And_Locks\|Policy]] | Q256, Q379, Q442, Q456, Q482, Q495 (6) | Ready |
| Manage resource groups | [[01_Foundations/01_Azure_Hierarchy_And_Regions\|Hierarchy]] | Q154, Q188, Q224, Q225, Q236, Q262, Q344, Q374, Q442, Q526 (10) | Ready |
| Manage subscriptions | [[01_Foundations/01_Azure_Hierarchy_And_Regions\|Hierarchy]] | Q019, Q085, Q154, Q188, Q193, Q194, Q526 (7) | Ready — review move prerequisites |
| Manage costs with alerts, budgets and Advisor | [[01_Foundations/03_Cost_Tags_And_Advisor\|Cost/tags]] | Q206, Q243, Q256, Q361 (4) | Ready |
| Configure management groups | [[01_Foundations/01_Azure_Hierarchy_And_Regions\|Hierarchy]] | Q012, Q128, Q193, Q334, Q470, Q512, Q515, Q526 (8) | Ready |

## 2 — Implement and manage storage (15–20%)

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Configure Storage firewalls and virtual networks | [[03_Storage/03_Storage_Security\|Storage security]] | Q067, Q082, Q107, Q117, Q120, Q232, Q460 (7) | Ready |
| Create and use SAS tokens | [[03_Storage/03_Storage_Security\|Storage security]] | Q029, Q039, Q056, Q077, Q088, Q142, Q209, Q308, Q518, Q584 (10) | Ready |
| Configure stored access policies | [[03_Storage/03_Storage_Security\|Storage security]] | Q137, Q585 (2) | Ready; thin dump |
| Manage access keys | [[03_Storage/03_Storage_Security\|Storage security]] | Q101, Q109, Q125, Q129, Q555, Q584 (6) | **Gap closed** — key-operator role |
| Configure identity-based access for Azure Files | [[03_Storage/03_Storage_Security\|Storage security]], [[03_Storage/04_Azure_Files_And_File_Sync\|Files]] | Q006, Q108, Q136, Q422, Q511, Q534 (6) | **Gap closed** — default share permissions and ACL interaction |
| Create and configure storage accounts | [[03_Storage/01_Storage_Accounts_And_Redundancy\|Accounts]] | 24 items, e.g. Q022, Q084, Q231, Q278, Q364 | Ready |
| Configure Azure Storage redundancy | [[03_Storage/01_Storage_Accounts_And_Redundancy\|Accounts]] | Q076, Q084, Q134, Q234, Q307, Q330, Q364, Q373, Q446, Q547, Q565 (11) | Ready; conversion caveat added |
| Configure object replication | [[03_Storage/01_Storage_Accounts_And_Redundancy\|Accounts]] | Q454, Q479, Q597 (3) | **Gap closed** — prerequisites, limits, existing-blob behaviour |
| Configure storage account encryption | [[03_Storage/03_Storage_Security\|Storage security]] | Q014, Q022, Q028, Q110, Q522, Q558 (6) | Ready |
| Manage data with Storage Explorer and AzCopy | [[03_Storage/04_Azure_Files_And_File_Sync\|Files]] | Q083, Q162, Q182, Q306, Q450, Q520, Q570 (7) | Ready |
| Create and configure an Azure Files share | [[03_Storage/04_Azure_Files_And_File_Sync\|Files]] | Q003, Q006, Q108, Q136, Q240, Q280, Q308, Q337, Q339, Q422, Q511, Q534 (12) | **Gap closed** — SMB Multichannel and UNC path |
| Create and configure a Blob container | [[03_Storage/02_Blob_Storage\|Blob]] | 17 items, e.g. Q039, Q086, Q369, Q413, Q564 | Ready |
| Configure storage tiers | [[03_Storage/01_Storage_Accounts_And_Redundancy\|Accounts]], [[03_Storage/02_Blob_Storage\|Blob]] | 12 items, e.g. Q086, Q231, Q330, Q446, Q599 | Ready |
| Configure soft delete for blobs and containers | [[03_Storage/02_Blob_Storage\|Blob]] | Q091 (1) | Ready; **thin dump** |
| Configure snapshots and soft delete for Azure Files | [[03_Storage/04_Azure_Files_And_File_Sync\|Files]] | None direct | **Gap closed** — restore walkthrough; thin dump |
| Configure blob lifecycle management | [[03_Storage/02_Blob_Storage\|Blob]] | Q086, Q092, Q369, Q413, Q564, Q588, Q599 (7) | Ready |
| Configure blob versioning | [[03_Storage/02_Blob_Storage\|Blob]] | Q091, Q454, Q479 (3) | Ready; mostly indirect coverage |

## 3 — Deploy and manage Azure compute resources (20–25%)

### ARM templates and Bicep

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Interpret an ARM template or Bicep file | [[01_Foundations/02_ARM_Bicep_And_Tools\|ARM/Bicep]] | 19 items, e.g. Q015, Q058, Q382, Q467, Q568 | Ready |
| Modify an existing ARM template | [[01_Foundations/02_ARM_Bicep_And_Tools\|ARM/Bicep]] | Q015, Q075, Q093, Q246, Q366, Q382, Q473, Q500, Q556 (9) | **Gap closed** — `copy` loops and Key Vault parameters |
| Modify an existing Bicep file | [[01_Foundations/02_ARM_Bicep_And_Tools\|ARM/Bicep]] | Q095 (1) | **Gap closed** — scope/module exercise; thin dump |
| Deploy resources with ARM/Bicep | [[01_Foundations/02_ARM_Bicep_And_Tools\|ARM/Bicep]] | Q057, Q074, Q096, Q222, Q246, Q467, Q519, Q557, Q568, Q583 (10) | Ready |
| Export ARM or convert ARM to Bicep | [[01_Foundations/02_ARM_Bicep_And_Tools\|ARM/Bicep]] | Q218, Q222, Q225, Q396, Q403, Q404 (6) | Ready |

### Virtual machines and containers

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Create a virtual machine | [[04_Compute/01_Virtual_Machines\|VMs]] | Q415 direct; Q048, Q220, Q267, Q317 related | Q415 **ambiguous** — CLI and PowerShell both inject cloud-init |
| Configure encryption at host | [[04_Compute/01_Virtual_Machines\|VMs]] | None direct; Q144/Q151 test ADE | Ready; **thin dump** |
| Move a VM to another RG, subscription or region | [[04_Compute/01_Virtual_Machines\|VMs]] | Q019, Q154, Q188, Q213, Q230, Q236, Q262, Q344 (8) | Ready — dependency checklist |
| Manage VM sizes | [[04_Compute/01_Virtual_Machines\|VMs]] | Q122, Q173, Q377 (3) | Ready |
| Manage VM disks | [[04_Compute/01_Virtual_Machines\|VMs]] | Q035, Q220, Q343, Q375 (4) | Ready |
| Deploy VMs to zones and availability sets | [[04_Compute/02_Availability_And_Scaling\|Availability]] | 18 items, e.g. Q097, Q197, Q204, Q266, Q423 | Ready |
| Deploy and configure VM Scale Sets | [[04_Compute/02_Availability_And_Scaling\|Availability]] | Q126, Q175, Q184, Q187, Q205, Q219, Q233, Q320 (8) | **Gap closed** — extensions, upgrade and health behaviour |
| Create and manage ACR | [[04_Compute/04_Containers\|Containers]] | 13 items, e.g. Q105, Q116, Q124, Q135, Q143, Q153 | **Gap closed** — admin username and Premium features |
| Provision a container with ACI | [[04_Compute/04_Containers\|Containers]] | Q064, Q104, Q139, Q140, Q147, Q202, Q469, Q595 (8) | Q104 **legacy** — current Windows/Linux VNet support, /24+, NAT |
| Provision a container with Container Apps | [[04_Compute/04_Containers\|Containers]] | Q046, Q053, Q140 (3) | **Gap closed** — /23 Consumption vs /27 workload profiles |
| Manage container sizing and scaling | [[04_Compute/04_Containers\|Containers]] | Q053, Q139, Q140 (3) | Ready — ACI fixed resources vs ACA scale rules |

### App Service

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Provision an App Service plan | [[04_Compute/03_App_Service\|App Service]] | Q045, Q055, Q155, Q172, Q186, Q229, Q326, Q465, Q525, Q560 (10) | **Gap closed** — worked autoscale timeline |
| Configure scaling for an App Service plan | [[04_Compute/03_App_Service\|App Service]] | Q045, Q155, Q326, Q525, Q560 (5) | **Gap closed** — window/frequency/cooldown arithmetic |
| Create an App Service | [[04_Compute/03_App_Service\|App Service]] | Q172, Q544 (2) | Ready; thin dump |
| Configure certificates and TLS | [[04_Compute/03_App_Service\|App Service]] | Q047, Q146 (2) | **Gap closed** — Key Vault managed-identity flow |
| Map an existing custom DNS name | [[04_Compute/03_App_Service\|App Service]], [[05_Networking/03_Azure_DNS\|DNS]] | Q030, Q265, Q552 (3) | Ready |
| Configure App Service backup | [[04_Compute/03_App_Service\|App Service]] | Q481, Q524, Q549 (3) | **Gap closed** — `_backup.filter`, slots, restore targets |
| Configure App Service networking | [[04_Compute/03_App_Service\|App Service]] | Q103, Q167, Q183, Q290, Q554 (5) | Ready |
| Configure deployment slots | [[04_Compute/03_App_Service\|App Service]] | Q186, Q217, Q425 (3) | Ready |

## 4 — Implement and manage virtual networking (15–20%)

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Create/configure VNets and subnets | [[05_Networking/01_VNets_Subnets_And_IP\|VNets]] | 18 items, e.g. Q115, Q251, Q275, Q437, Q541 | Ready |
| Create/configure VNet peering | [[05_Networking/04_VNet_Peering\|Peering]] | 18 items, e.g. Q050, Q099, Q112, Q314, Q405 | Ready |
| Configure public IP addresses | [[05_Networking/01_VNets_Subnets_And_IP\|VNets]] | 13 items, e.g. Q018, Q118, Q342, Q472, Q604 | **Gap closed** — full association list; Q118 ambiguous |
| Configure user-defined routes | [[05_Networking/05_Routing_Endpoints_PrivateLink\|Routing]] | Q113, Q121, Q127, Q152, Q294, Q338, Q443, Q483, Q554 (9) | Ready |
| Troubleshoot network connectivity | [[05_Networking/02_NSG_And_Bastion\|NSG]], [[06_Monitoring_And_Recovery/04_Network_Watcher\|Network Watcher]] | 37 items | Ready — use IP flow verify, next hop, Connection Monitor |
| Create/configure NSGs and ASGs | [[05_Networking/02_NSG_And_Bastion\|NSG]] | 27 items | Ready |
| Evaluate effective NSG rules | [[05_Networking/02_NSG_And_Bastion\|NSG]] | 11 items, e.g. Q255, Q293, Q439, Q591 | Ready |
| Implement Azure Bastion | [[05_Networking/02_NSG_And_Bastion\|NSG]] | Q005, Q018, Q050, Q054, Q059, Q087, Q366, Q566, Q594, Q601 (10) | **Gap closed** — Developer SKU and host scaling |
| Configure service endpoints for PaaS | [[05_Networking/05_Routing_Endpoints_PrivateLink\|Routing]] | Q067, Q082, Q089, Q460, Q551 (5) | Q089 contested; endpoint-policy detail added |
| Configure private endpoints for PaaS | [[05_Networking/05_Routing_Endpoints_PrivateLink\|Routing]] | Q089, Q107, Q158 (3) | Ready; **thin dump** |
| Configure Azure DNS | [[05_Networking/03_Azure_DNS\|DNS]] | 18 items, e.g. Q258, Q310, Q365, Q430, Q507 | **Gap closed** — registration-vs-resolution rule corrected |
| Configure internal/public Load Balancer | [[05_Networking/06_Load_Balancing\|Load balancing]] | 27 items | Ready — ignore retired Basic-SKU behaviour |
| Troubleshoot load balancing | [[05_Networking/06_Load_Balancing\|Load balancing]] | 16 items | **Gap closed** — probe blocked by NSG pattern |

## 5 — Monitor and maintain Azure resources (10–15%)

| Official skill | Theory note | Dump evidence | Status |
|---|---|---|---|
| Interpret metrics in Azure Monitor | [[06_Monitoring_And_Recovery/01_Azure_Monitor\|Monitor]] | Q401, Q441, Q525, Q528, Q596 (5) | Ready |
| Configure log settings in Azure Monitor | [[06_Monitoring_And_Recovery/01_Azure_Monitor\|Monitor]] | Q070, Q073, Q078, Q080, Q214, Q215, Q223, Q401, Q436, Q529, Q532, Q596 (12) | **Gap closed** — AMA/DCR/DCE/AMPLS; legacy answers flagged |
| Query and analyze logs | [[06_Monitoring_And_Recovery/02_Log_Analytics_And_KQL\|KQL]] | Q426, Q510 (2) | Ready; **thin dump** |
| Set up alert rules, action groups and processing rules | [[06_Monitoring_And_Recovery/03_Alerts\|Alerts]] | 15 items, e.g. Q016, Q305, Q332, Q569, Q580 | **Gap closed** — states, ARM-role email, rate limits |
| Configure/interpret VM, storage and network Insights | [[06_Monitoring_And_Recovery/01_Azure_Monitor\|Monitor]] | Q080, Q441, Q463, Q496, Q538, Q590, Q596 (7) | **Gap closed** — practical insight workflows |
| Use Network Watcher and Connection Monitor | [[06_Monitoring_And_Recovery/04_Network_Watcher\|Network Watcher]] | Q071, Q179, Q293, Q351, Q367, Q368, Q370, Q393, Q571, Q591 (10) | **Gap closed** — sources/endpoints/test groups; Q309 legacy |
| Create a Recovery Services vault | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]] | Q138, Q181, Q241, Q316, Q354 (5) | Ready |
| Create an Azure Backup vault | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]] | Q038, Q069, Q106, Q138, Q241, Q537 (6) | **Gap closed** — workload split and identity model |
| Create/configure a backup policy | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]] | Q066, Q069, Q150, Q284, Q354, Q400, Q537, Q542 (8) | **Gap closed** — Standard vs Enhanced and longest retention |
| Perform backup and restore | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]] | 25 items | Ready — file vs full-VM restore distinction added |
| Configure Site Recovery for Azure resources | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]] | None direct | **Gap closed** — Azure-to-Azure replication walkthrough; thin dump |
| Perform failover to a secondary region | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]] | Q577 (test failover only) | **Gap closed** — planned/unplanned failover, commit, reprotect, failback |
| Configure/interpret backup reports and alerts | [[06_Monitoring_And_Recovery/05_Backup_And_Site_Recovery\|Backup/ASR]], [[06_Monitoring_And_Recovery/03_Alerts\|Alerts]] | Q210 (1) | **Gap closed** — diagnostic destinations; thin dump |

## What changed in this revision

- Added Entra licence/external-user/source-of-authority workflows.
- Added App Service autoscale arithmetic, Key Vault certificates and backup filtering.
- Updated ACI VNet support and Container Apps subnet sizing.
- Expanded AMA/DCR/DCE/AMPLS, alert states and Connection Monitor architecture.
- Corrected the Private DNS autoregistration restriction and custom-DNS override.
- Added Azure Files permission/recovery details and the complete public-IP association list.
- Added Bastion Developer/scaling facts and the Standard LB probe/NSG troubleshooting pattern.
- Added Standard vs Enhanced VM backup, report destinations and the full ASR failover lifecycle.
- Deduplicated the VPN note and corrected dump counts, stale answers and ambiguous rationales.

## Deliberate limits

The saved dump contains **15 unique AKS questions** and **18 unique VPN/ExpressRoute questions**, but neither has comparable depth in the April 2026 skills list. Keep [[04_Compute/04_Containers\|AKS]] at awareness level and [[05_Networking/05_Routing_Endpoints_PrivateLink\|VPN/ExpressRoute]] as supporting networking context. Do not turn AZ-104 preparation into an AKS or network-specialty track just because an older dump is noisy.

For exact question-level caveats, use [[00_Index|the exam dump index]]. For final review, use [[03_Cheat_Sheet|the cheat sheet]] and score at least 80% on [[02_Practice_Questions|the 50-question practice set]] before booking.
