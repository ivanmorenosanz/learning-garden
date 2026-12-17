---
tags: [windows, active-directory, kerberos, ldap, gpo, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
  - https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles
---

# Active Directory (AD DS)

> Up: [[Microsoft/Microsoft|Microsoft & Cloud Hub]] · Related: [[Citrix/Citrix|Citrix & VDI Hub]] · [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID|Microsoft Entra ID]] · [[Microsoft/Windows_VDI_Internals/Windows_VDI_Internals|Windows VDI Internals]]

Centralized identity, authentication, authorization, and policy directory for Windows enterprise networks.

> [!success] Diagrams restored — 24/11/2026
> All **19 AD WebP assets** have been recovered. The inventory and source attribution are in [[Microsoft/AD/images/README|images/README]].

- **One identity → access everywhere:** Log on once (`Kerberos` TGT) to reach workstations, VDI session hosts, SMB shares, SQL databases, and internal apps without managing local accounts per server.
- Runs as the **Active Directory Domain Services (AD DS)** server role on Windows Server. Servers running that role are **Domain Controllers (DCs)** holding a writable replica of `C:\Windows\NTDS\ntds.dit`.
- Remains the on-premises backbone of enterprise identity and VDI (Citrix / AVD), usually synced to **Microsoft Entra ID** via **Entra Connect**.

![[active-directory-domain.webp]]

---

## Core Ideas in 30 Seconds

| Term | Meaning |
|---|---|
| **Authentication (AuthN)** | Prove *who you are* (password, smart card, or [[Citrix/FAS\|FAS]] certificate verified by a DC via **Kerberos** on `TCP/UDP 88`) |
| **Authorization (AuthZ)** | Decide *what you may touch* (resource compares your access token's **User + Group SIDs** against its Discretionary ACL) |
| **AD DS** | The Windows Server role providing the X.500/LDAP directory database (`ntds.dit`), Kerberos KDC, and Group Policy delivery |
| **Domain Controller (DC)** | A Windows Server running AD DS; holds a multi-master writable copy of its domain partition and `SYSVOL` share |
| **Domain** | Security, replication, and DNS namespace boundary (e.g. `ad.activedirectorypro.com`) |
| **Tree & Forest** | **Tree** = hierarchical domains sharing a contiguous DNS root; **Forest** = top-level security boundary of one or more trees sharing one **Schema**, **Configuration**, and **Global Catalog** |
| **Organizational Unit (OU)** | Container inside a domain used to link **Group Policies (GPOs)** and delegate administrative permissions (e.g. helpdesk password resets) |

---

## Learning Path in This Folder

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[Microsoft/AD/01_Overview_How_AD_Works\|01 — How AD works: AuthN, AuthZ, SIDs & Ports]] | 15 min | Trace how logon builds a security access token (`lsass.exe`), distinguish AuthN from AuthZ, and list essential AD firewall ports |
| 2 | [[Microsoft/AD/02_Logical_Structure_Forest_Tree_Domain\|02 — Logical structure: Forest, Tree, Domain & Partitions]] | 15 min | Explain `ntds.dit`, the 4 directory partitions (*Domain*, *Config*, *Schema*, *DNS*), the Global Catalog (`3268`), functional levels, and trusts |
| 3 | [[Microsoft/AD/03_Objects_Users_Groups_Computers_OU\|03 — Objects: Users, AGDLP Groups, Computers, gMSAs & OUs]] | 15 min | Apply the **AGDLP** group-nesting rule, understand computer secure-channel rotation, gMSAs, and why OUs differ from built-in containers |
| 4 | [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos\|04 — Replication, Sites, DC Locator, Kerberos & FSMO]] | 20 min | Trace the 6-step Kerberos ticket flow, DNS SRV + LDAP Ping DC Locator, intra-site vs. inter-site replication, and all 5 FSMO roles |
| 5 | [[Microsoft/AD/05_Group_Policy\|05 — Group Policy: GPC/GPT, LSDOU & VDI Loopback]] | 20 min | Explain GPC (AD) + GPT (`SYSVOL`), **LSDOU** precedence, **Loopback Processing (`Replace` vs. `Merge`)** on VDI hosts, and `Authenticated Users` filtering |
| 6 | [[Microsoft/AD/06_Management_Tools\|06 — Management & Diagnostic Tools (GUI, CLI, PowerShell)]] | 15 min | Use ADUC/ADAC/GPMC, run `dcdiag`, `repadmin`, `nltest`, `gpresult`, `w32tm`, and automate AD tasks with PowerShell |
| 7 | [[Microsoft/AD/07_Benefits_EntraID_Hybrid\|07 — Benefits, Entra ID & Hybrid Identity (PHS / PTA / Federation)]] | 15 min | Compare AD DS vs. Entra ID, choose between PHS, PTA, and Federation in Entra Connect, and distinguish Hybrid Entra Joined from Entra Joined |
| 8 | [[Microsoft/AD/08_LDAP_Global_Catalog_And_Scheduled_Task_Auth\|08 — LDAP Performance, Global Catalog (`GC://`) & Scheduled Task Auth]] | 15 min | Replace slow cross-domain `Get-ADUser` calls with `GC://:3268`, paginate huge groups (`member;range=0-1499`), and avoid Task Scheduler `S4U` LDAP failures |

Images live in [[Microsoft/AD/images/README|images/]] (diagrams from Active Directory Pro, reused for illustration).
