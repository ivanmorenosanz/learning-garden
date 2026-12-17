---
tags: [azure, az-104, practice, exam, questions]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 exam objectives (April 2026)
  - Notes in this vault
---

# 02 — Practice questions

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 7 — Practice|Practice]]

**How to use:** answer all 50 without notes (60–75 minutes), then mark with the key. For every wrong answer, read the linked note and redo its exercises. Aim for **80%+** before booking the exam.

> [!tip] Exam technique
> Read the **last sentence** first. Underline "cheapest", "least privilege", "minimum effort", "existing", "not". Eliminate options that use retired SKUs or the wrong layer (L4 vs L7, DNS vs proxy).

---

## Section 1 — Identity and governance (Q1–10)

**1.** A user must read blob data in a storage account but must not be able to change the account's configuration or read its keys. Which role should you assign?

- A. Reader on the storage account
- B. Storage Account Contributor on the storage account
- C. Storage Blob Data Reader on the storage account
- D. Owner on the resource group

**2.** A deployment team must create and manage all resource types in `rg-app`, but must not grant access to others. Which role at the resource group?

- A. Owner
- B. Contributor
- C. Reader
- D. User Access Administrator

**3.** A policy assigned at the management group denies resources outside `westeurope`. A subscription Owner tries to create a VM in `eastus`. What happens?

- A. The VM is created and marked non-compliant
- B. The VM creation is denied
- C. The Owner can override the policy
- D. The VM is created in `westeurope` automatically

**4.** Users must reset their passwords in Entra ID and have the new password written back to on-premises AD. What is required?

- A. Entra ID Free only
- B. Entra ID P1 (or higher) and Entra Connect password writeback
- C. Entra ID P2 only
- D. A domain controller in Azure

**5.** A resource group has `environment=prod`, but its VMs have no tags. A cost report grouped by `environment` shows the VMs as untagged. What should you do?

- A. Enable tag inheritance in Cost Management
- B. Assign a Modify policy that inherits the tag from the resource group and remediate
- C. Move the VMs to a new resource group
- D. Add the tag manually to each VM; tags always inherit

**6.** A resource group has a `CanNotDelete` lock. An Owner runs `az group delete`. What happens?

- A. The delete succeeds because Owners bypass locks
- B. The delete fails until the lock is removed
- C. The resource group is soft-deleted
- D. Only the resources are deleted, not the group

**7.** A Global Administrator signs in to the Azure portal but cannot see any subscriptions. Why?

- A. Global Administrator is not an Azure RBAC role; access must be granted or elevated
- B. The account is not licensed
- C. The subscription is in another tenant
- D. Global Administrator only works in Microsoft 365

**8.** You need a group whose membership automatically includes all users in the Sales department. What do you configure, and which licence?

- A. Assigned group; Free
- B. Dynamic user group; Entra ID P1
- C. Microsoft 365 group; Free
- D. Dynamic device group; P2

**9.** A custom role must be assignable only within a specific subscription. Which property controls this?

- A. `Actions`
- B. `NotActions`
- C. `AssignableScopes`
- D. `DataActions`

**10.** A monthly budget is set to €200 with a 100% alert. Spend reaches €210. What happens?

- A. All resources are stopped
- B. The subscription is disabled
- C. An alert is sent; spending continues
- D. Azure automatically scales down the resources

---

## Section 2 — Storage (Q11–20)

**11.** A storage account must survive a zone failure in the primary region, survive a region failure, and allow reads from the secondary during a regional outage. Which SKU?

- A. `Standard_ZRS`
- B. `Standard_GRS`
- C. `Standard_RAGRS`
- D. `Standard_RAGZRS`

**12.** A blob is in the Archive tier and a user requests it. What must happen first?

- A. Nothing; Archive is readable
- B. Rehydrate it to Hot or Cool
- C. Change the account SKU
- D. Enable versioning

**13.** A user overwrites a blob by mistake and needs the previous content. Which feature is designed for this?

- A. Blob soft delete
- B. Blob versioning
- C. Container soft delete
- D. Object replication

**14.** A partner has a SAS that references a stored access policy. You must revoke it immediately without rotating the account key. What do you do?

- A. Delete the stored access policy
- B. Delete the container
- C. Disable soft delete
- D. Change the account tier

**15.** On-premises servers must reach a storage account over a private IP over ExpressRoute. Which feature?

- A. Service endpoint
- B. Private endpoint
- C. Public IP with firewall
- D. Azure CDN

**16.** You enable customer-managed keys for a storage account. What must the storage account have to access the Key Vault key?

- A. A shared access signature
- B. A managed identity with the Key Vault Crypto Service Encryption User role
- C. The account key stored in Key Vault
- D. A public endpoint on Key Vault

**17.** A Linux workload needs an NFS 4.1 share. Which account type and network configuration?

- A. Standard GPv2, public endpoint
- B. Premium FileStorage, restricted to a VNet
- C. Premium BlockBlob, public endpoint
- D. Standard GPv2, private endpoint

**18.** A logging container writes 20 GB/day, is read only during incidents, and must be retained for one year. Which lifecycle sequence is most cost-effective?

- A. Hot → delete after 7 days
- B. Hot 7 days → Cool 30 → Cold 90 → Archive 180 → delete/retain per policy
- C. Archive immediately
- D. Cool forever

**19.** 80 TB must be migrated with a 50 Mbps link. Which method?

- A. AzCopy over the internet
- B. Azure Data Box
- C. Storage Explorer
- D. File Sync

**20.** Which storage account name is valid?

- A. `st-shop-prod`
- B. `STSHOPPROD`
- C. `stshopprod001`
- D. `stshopprod001.blob.core.windows.net`

---

## Section 3 — Compute (Q21–30)

**21.** A VM is "stopped" in the portal but the compute charge continues. Which action releases the compute?

- A. `az vm stop`
- B. `az vm deallocate`
- C. `az vm restart`
- D. Delete the NIC

**22.** Two VMs must provide 99.99% availability within a region. What do you configure?

- A. An availability set
- B. Availability zones behind a zone-redundant load balancer
- C. A single VM with Premium SSD
- D. A proximity placement group

**23.** A VMSS must run between 2 and 10 instances based on CPU. Which two settings are required?

- A. Min/max instance count and an autoscale rule
- B. A public IP and a NAT rule
- C. An availability set and a probe
- D. A custom script extension and a lock

**24.** Can an Ultra Disk be used as a VM OS disk?

- A. Yes, always
- B. Yes, but only on Windows
- C. No, data disks only
- D. Only with a premium account

**25.** What happens to data on a VM's temporary disk after deallocation?

- A. It is retained
- B. It is replicated to another region
- C. It is lost
- D. It becomes a managed disk

**26.** A team wants a custom domain and TLS on App Service with the lowest cost. Which tier minimum?

- A. Free (F1)
- B. Shared (D1)
- C. Basic (B1)
- D. Isolated

**27.** Deployment slots require which App Service tier minimum?

- A. Free
- B. Shared
- C. Basic
- D. Standard

**28.** An App Service must call a private API in a VNet, but must not be reachable from the internet. Which combination?

- A. VNet integration only
- B. Private endpoint only
- C. VNet integration (outbound) + private endpoint (inbound)
- D. Hybrid connection only

**29.** Two containers in one ACI container group both listen on port 80. What happens?

- A. Azure load-balances between them
- B. The group fails; containers share a network namespace and cannot bind the same port
- C. The second container is moved to another group
- D. ACI assigns port 81 automatically

**30.** Which ACR feature requires the Premium SKU?

- A. Webhooks
- B. Geo-replication
- C. Docker push
- D. Repository

---

## Section 4 — Networking (Q31–40)

**31.** How many usable IP addresses does an Azure subnet `10.0.1.0/24` provide?

- A. 256
- B. 254
- C. 251
- D. 250

**32.** What is the smallest subnet you can create in a VNet?

- A. /28
- B. /29
- C. /30
- D. /32

**33.** An NSG allows inbound TCP 443. Is a separate outbound rule required for the response?

- A. Yes, always
- B. No; NSGs are stateful
- C. Only for HTTPS
- D. Only if a load balancer is used

**34.** Two NSG rules match a flow: priority 100 denies, priority 200 allows. What happens?

- A. Allowed; the higher number wins
- B. Denied; the lower number wins
- C. The last rule wins
- D. Both are ignored

**35.** VNet A is peered to B, and B is peered to C. Can A reach C by default?

- A. Yes, peering is transitive
- B. No; peering is non-transitive
- C. Yes, if gateway transit is enabled
- D. Only over global peering

**36.** A spoke must use the hub's VPN gateway. Which settings are required?

- A. Allow gateway transit on the hub peering and Use remote gateways on the spoke peering
- B. Allow virtual network access only
- C. Allow forwarded traffic on both sides only
- D. A UDR to the internet

**37.** A subnet has a UDR `10.0.0.0/16 → VirtualAppliance` and a BGP route `10.0.1.0/24 → VirtualNetworkGateway`. Where does traffic to `10.0.1.10` go?

- A. Virtual appliance
- B. Virtual network gateway, because /24 is a longer prefix
- C. Internet
- D. Dropped

**38.** A private endpoint for Blob Storage is created. Which DNS zone is required?

- A. `contoso.com`
- B. `privatelink.blob.core.windows.net`
- C. `blob.core.windows.net`
- D. `internal.contoso.com`

**39.** A web app needs `/api/*` and `/images/*` routed to different backend pools with WAF. Which service and SKU?

- A. Standard Load Balancer
- B. Application Gateway WAF_v2
- C. Traffic Manager
- D. Azure Front Door only

**40.** What is the minimum size of `AzureBastionSubnet`?

- A. /27
- B. /26
- C. /28
- D. /24

---

## Section 5 — Monitoring and recovery (Q41–50)

**41.** Which data source records "VM deleted" and "role assignment created"?

- A. Resource logs
- B. Activity log
- C. Application Insights
- D. VM insights

**42.** How long are platform metrics retained by default?

- A. 30 days
- B. 90 days
- C. 93 days
- D. 1 year

**43.** A log search alert requires which resource?

- A. A storage account
- B. A Log Analytics workspace
- C. An Event Hub
- D. A Recovery Services vault

**44.** Five alert rules must notify the same on-call team. What is the most efficient design?

- A. Create five action groups
- B. Create one action group and attach it to all five rules
- C. Create five alert processing rules
- D. Use a single metric alert

**45.** During a maintenance window, alerts should not notify anyone but must still be recorded. What do you configure?

- A. Disable the alert rules
- B. An alert processing rule that suppresses notifications
- C. Delete the action group
- D. Set severity to 4

**46.** In KQL, which operator removes rows that don't match a condition?

- A. `project`
- B. `where`
- C. `extend`
- D. `summarize`

**47.** Which query finds VMs that stopped sending heartbeats?

- A. `Heartbeat | summarize max(TimeGenerated) by Computer | where max_TimeGenerated < ago(30m)`
- B. `Perf | where CounterName == "Heartbeat"`
- C. `Event | where EventID == 4625`
- D. `AzureActivity | where OperationName has "heartbeat"`

**48.** What is the default soft-delete retention for Azure Backup?

- A. 7 days
- B. 14 days
- C. 30 days
- D. 90 days

**49.** Cross-region restore from a Recovery Services vault requires which vault redundancy?

- A. LRS
- B. ZRS
- C. GRS
- D. Locally redundant only

**50.** An ASR test failover should be performed into which network?

- A. The production VNet
- B. An isolated VNet
- C. The on-prem network
- D. The cache storage account

---

## Answer key

| Q | Answer | Why | Note |
|---|---|---|---|
| 1 | **C** | Blob data is a data-plane operation; `Storage Blob Data Reader` grants read without account management. Reader is control plane only; Contributor can manage the account but not read data. | [[03_Storage_Security]] |
| 2 | **B** | Contributor can create/manage resources but cannot grant access. Owner and User Access Administrator can. | [[02_RBAC]] |
| 3 | **B** | Policy Deny applies to all principals, including Owners. Policy overrides RBAC. | [[03_Azure_Policy_And_Locks]] |
| 4 | **B** | Writeback needs P1+ and a working Entra Connect writeback configuration. | [[01_Microsoft_Entra_ID]] |
| 5 | **B** | Tags do not inherit. A Modify policy with `addOrReplace` plus a remediation task copies the RG tag to resources. | [[03_Cost_Tags_And_Advisor]] |
| 6 | **B** | `CanNotDelete` blocks deletion until the lock is removed, even for Owners. | [[03_Azure_Policy_And_Locks]] |
| 7 | **A** | Entra admin roles and Azure RBAC are separate. Elevate access or assign an Azure role. | [[02_RBAC]] |
| 8 | **B** | Dynamic user groups require P1. Device groups also require P1. | [[01_Microsoft_Entra_ID]] |
| 9 | **C** | `AssignableScopes` limits where the role can be assigned. | [[02_RBAC]] |
| 10 | **C** | Budgets alert; they do not stop spending. Automation is needed to enforce. | [[03_Cost_Tags_And_Advisor]] |
| 11 | **D** | RA-GZRS = ZRS primary + geo-replication + read access to secondary. RA-GRS lacks zone resilience. | [[01_Storage_Accounts_And_Redundancy]] |
| 12 | **B** | Archive is offline; rehydrate to Hot or Cool before reading. | [[02_Blob_Storage]] |
| 13 | **B** | Versioning keeps previous versions on overwrite/delete. Soft delete is for deletions, not overwrites. | [[02_Blob_Storage]] |
| 14 | **A** | Deleting/modifying the stored access policy invalidates SAS tokens that reference it. | [[03_Storage_Security]] |
| 15 | **B** | Private endpoint gives a private IP reachable over ExpressRoute/VPN. Service endpoints don't extend on-prem. | [[05_Routing_Endpoints_PrivateLink]] |
| 16 | **B** | The storage account's managed identity needs `Key Vault Crypto Service Encryption User` on the vault/key. | [[03_Storage_Security]] |
| 17 | **B** | NFS 4.1 requires premium FileStorage and VNet restriction. Standard shares don't support NFS. | [[04_Azure_Files_And_File_Sync]] |
| 18 | **B** | Tier down as access cools, then archive; delete/retain per compliance. Archive immediately incurs early deletion and rehydration issues. | [[02_Blob_Storage]] |
| 19 | **B** | 80 TB over 50 Mbps is weeks/months; Data Box is the offline option. | [[04_Azure_Files_And_File_Sync]] |
| 20 | **C** | 3–24 lowercase letters/numbers, no hyphens. A is invalid; B has uppercase; D is a URL. | [[01_Storage_Accounts_And_Redundancy]] |
| 21 | **B** | `deallocate` releases the host; `stop` keeps it allocated. | [[01_Virtual_Machines]] |
| 22 | **B** | Zones give 99.99% for 2+ VMs; an availability set is 99.95% and single-DC. | [[02_Availability_And_Scaling]] |
| 23 | **A** | Autoscale needs min/max + rules (metric/schedule). | [[02_Availability_And_Scaling]] |
| 24 | **C** | Ultra Disks are data disks only; they cannot be OS disks. | [[01_Virtual_Machines]] |
| 25 | **C** | Temp disk is ephemeral and lost on deallocate/resize/maintenance. | [[01_Virtual_Machines]] |
| 26 | **C** | Custom domains/TLS require Basic or higher; managed certificates require Standard+. | [[03_App_Service]] |
| 27 | **D** | Slots require Standard or higher. | [[03_App_Service]] |
| 28 | **C** | VNet integration is outbound; private endpoint is inbound. | [[03_App_Service]] |
| 29 | **B** | Containers in a group share an IP/network namespace; ports must be unique. | [[04_Containers]] |
| 30 | **B** | Geo-replication is Premium-only. | [[04_Containers]] |
| 31 | **C** | 256 − 5 reserved = 251. | [[01_VNets_Subnets_And_IP]] |
| 32 | **B** | /29 is the smallest allowed (3 usable). | [[01_VNets_Subnets_And_IP]] |
| 33 | **B** | NSGs are stateful; return traffic is automatically allowed. | [[02_NSG_And_Bastion]] |
| 34 | **B** | Lower priority number is evaluated first; first match wins. | [[02_NSG_And_Bastion]] |
| 35 | **B** | Peering is non-transitive. Use a hub firewall/NVA or full mesh. | [[04_VNet_Peering]] |
| 36 | **A** | Both settings must be consistent: hub allows transit, spoke uses remote gateways. | [[04_VNet_Peering]] |
| 37 | **B** | Longest prefix wins before route source. | [[05_Routing_Endpoints_PrivateLink]] |
| 38 | **B** | Private endpoints use `privatelink.<service>.<domain>` zones. | [[03_Azure_DNS]] |
| 39 | **B** | App Gateway WAF_v2 does L7 path routing + WAF. LB is L4; Traffic Manager is DNS; Front Door is global. | [[06_Load_Balancing]] |
| 40 | **B** | `AzureBastionSubnet` must be /26 or larger. | [[02_NSG_And_Bastion]] |
| 41 | **B** | Activity log = control-plane events. Resource logs are data-plane; App Insights is app telemetry. | [[01_Azure_Monitor]] |
| 42 | **C** | Platform metrics are retained 93 days. | [[01_Azure_Monitor]] |
| 43 | **B** | Log alerts query a Log Analytics workspace. | [[03_Alerts]] |
| 44 | **B** | Action groups are reusable; one group attached to five rules. | [[03_Alerts]] |
| 45 | **B** | Alert processing rules suppress notifications; the alerts still fire/record. | [[03_Alerts]] |
| 46 | **B** | `where` filters rows; `project` selects columns; `extend` adds. | [[02_Log_Analytics_And_KQL]] |
| 47 | **A** | Heartbeat + max(TimeGenerated) per Computer, then filter older than 30m. | [[02_Log_Analytics_And_KQL]] |
| 48 | **B** | Soft delete defaults to 14 days (extendable). | [[05_Backup_And_Site_Recovery]] |
| 49 | **C** | Cross-region restore requires GRS. | [[05_Backup_And_Site_Recovery]] |
| 50 | **B** | Test failover runs in an isolated VNet so production is unaffected. | [[05_Backup_And_Site_Recovery]] |

## Score tracker

| Section | Correct | Total | % |
|---|---|---|---|
| Identity and governance | | 10 | |
| Storage | | 10 | |
| Compute | | 10 | |
| Networking | | 10 | |
| Monitoring and recovery | | 10 | |
| **Total** | | **50** | |

< 70% → re-read the notes and redo the exercises.
70–79% → review weak domains, retry in 3 days.
80–89% → good; drill the wrong answers and lab the weak areas.
90%+ → book the exam.

## More practice

- [Microsoft official practice assessment](https://aka.ms/AZ104-PA) — current and recommended
- [Legacy Learn practice assessment](https://aka.ms/AZ104-LearnPA) — no longer updated
- [Microsoft Learn AZ-104 path](https://learn.microsoft.com/en-us/training/paths/az-104-administrator-prerequisites/)
- [AZ-104 GitHub labs](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator)
- [Exam Readiness Zone](https://learn.microsoft.com/shows/exam-readiness-zone/)
