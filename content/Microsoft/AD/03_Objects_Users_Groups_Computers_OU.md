---
tags: [windows, active-directory, groups, agdlp, gmsa, ou, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview
---

# 03 — Objects: Users, AGDLP Groups, Computers, gMSAs & OUs

> Up: [[Microsoft/AD/AD|Active Directory index]] · Previous: [[Microsoft/AD/02_Logical_Structure_Forest_Tree_Domain|02 — Logical structure]] · Next: [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos|04 — Replication, sites, FSMO & Kerberos]]

## 1. User Accounts & Naming Attributes

Each human employee gets a personal User object (never share accounts for interactive work). Three identity attributes on a User object show up constantly in VDI, SQL, and PowerShell:

| Attribute | Example | Where It Is Used |
|---|---|---|
| **`userPrincipalName` (UPN)** | `jim.halpert@activedirectorypro.com` | Modern sign-in format (matches email / Entra ID / SAML / [[Citrix/FAS\|FAS]] smart-card subject alternative name). Must be unique across the forest. |
| **`sAMAccountName`** | `jim.h` (often written `AD\jim.h`) | Pre-Windows 2000 logon name (max 20 characters for users, 15 characters + `$` for computers). Must be unique within the domain. |
| **`distinguishedName` (DN)** | `CN=Jim H,OU=Accounting,DC=ad,DC=activedirectorypro,DC=com` | Exact X.500 path of the object inside the directory hierarchy; changes whenever you move the object to another OU. |

![[user-account-1.webp]]

---

## 2. Groups & the AGDLP / AGuDLP Nesting Rule

Never grant file-share, SQL, or Citrix delivery-group permissions directly to individual User accounts. Always grant permissions to **Groups**.

![[security-group-1.webp]]

### Group Types vs. Group Scopes
- **Group Types:**
  - **Security Group:** Has a **SID** (`S-1-5-21-...`); can be placed in DACLs on files, shares, SQL logins, GPO security filters, and FSLogix/AppLocker rules. (Can also be mail-enabled.)
  - **Distribution Group:** Has **no SID**; used strictly for email distribution lists in Exchange. Cannot be used for permissions!
- **Group Scopes:**

| Scope | Who Can Be a Member? | Where Can It Be Assigned Permissions? | Replication Cost |
|---|---|---|---|
| **Global (`G`)** | Accounts & Global groups from the **same domain only** | Anywhere in the forest | Replicates only inside its own domain (zero Global Catalog bloat) |
| **Universal (`U`)** | Accounts, Global, & Universal groups from **any domain in the forest** | Anywhere in the forest | Membership is replicated to **every Global Catalog in the forest** |
| **Domain Local (`DL`)** | Accounts, Global, Universal from **any domain** + Domain Local from the **same domain** | **Only on resources in the same domain** | Stays strictly inside its own domain |

### The Microsoft Best-Practice Rule: **A → G → (U) → DL → P**

```mermaid
flowchart LR
    A["A: Accounts<br/>(User / Computer Objects)"] -->|"Member of"| G["G: Global Group (Role)<br/>e.g. ROLE_Accountants_EMEA<br/>(Who they are)"]
    G -->|"Nested into<br/>(Multi-domain only)"| U["U: Universal Group<br/>e.g. U_All_Accountants"]
    G -->|"Nested into"| DL["DL: Domain Local Group (Resource Access)<br/>e.g. ACL_AccountingShare_ReadWrite<br/>(What they can touch)"]
    U --> DL
    DL -->|"Granted"| P["P: Permissions (DACL)<br/>on Share / SQL / Citrix App"]
```

Why **AGDLP** scales cleanly in enterprise environments:
- **Global Groups (`G`) represent organizational roles** (*"Tenant-A Operations Engineers"*).
- **Domain Local Groups (`DL`) represent resource capabilities** (*"Modify access on `\\filesrv\TenantA_Logs`"*, *"Viewer on `Tenant-A` Power BI RLS"*).
- When a new team needs access to an existing share, you add their `G` role group into the share's `DL` group in AD (~1 second) instead of re-ACLing 2 million files on the file server!

![[active-directory-authorization-process-3.webp]]

---

## 3. Computer Objects, Secure Channels & Service Accounts (gMSA)

### Computer Objects (`sAMAccountName = <HOSTNAME>$`)
Joining a Windows machine to the domain creates a Computer object with its own AD account and password:
- The `Netlogon` service on the member machine **automatically rotates its computer account password every 30 days** against a Domain Controller.
- **Common VDI / Snapshot Pitfall:** If you revert a domain-joined VM to a hypervisor snapshot older than 30 days (or boot two VMs with the same computer account in RW mode), the local machine password no longer matches the password in AD (`"The trust relationship between this workstation and the primary domain failed"`).
  - **Repair without rejoining:** Run `Test-ComputerSecureChannel -Repair -Credential (Get-Credential)` from an elevated PowerShell prompt.
  - *(Note: For Citrix PVS Standard-mode workers, PVS manages the unique AD machine account password per target device automatically via the vDisk `.pvp` setting **Active Directory machine account password management**!)*

![[computer-object.webp]]

### Group Managed Service Accounts (gMSA)
For background services, scheduled tasks, SQL jobs, or IIS app pools that need domain identity across one or more servers:
- **Never use a human account or a static non-expiring `User` account** (high lateral-movement risk).
- Use a **Group Managed Service Account (`gMSA`, `msDS-GroupManagedServiceAccount`, ends with `$`)**: AD DS (`KDS Root Key`) generates a 240-byte complex password, rotates it automatically every 30 days, and allows multiple authorized servers (in a computer security group) to retrieve the password automatically without any human ever knowing or typing it.

---

## 4. Organizational Units (OUs) vs. Built-In Containers

An **Organizational Unit (OU)** is a directory container inside a domain used for two specific engineering purposes:
1. **Linking Group Policy Objects (GPOs):** Different OUs for `Workstations`, `Citrix_VDAs_Prod`, `Citrix_VDAs_Test`, `Domain Controllers`, and `Servers`.
2. **Delegating Administrative Control:** Using the *Delegation of Control Wizard* so a regional support group can reset passwords or manage computers in `OU=TenantA` without having permissions in `OU=TenantB` or `Domain Admins`.

![[organizational-unit-1.webp]]

> [!important] Built-in `CN=Users` and `CN=Computers` Are NOT OUs!
> When a new computer joins the domain without an explicit `-OUPath`, it lands in the default `CN=Computers` container (`class = container`, not `organizationalUnit`).
> **You cannot link a Group Policy Object (GPO) directly to `CN=Computers` or `CN=Users`!** Always move production servers and VDAs into dedicated OUs (or redirect the default computer container with `redircmp OU=StagingComputers,DC=...`).

Next: [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos|04 — Replication, sites, FSMO & Kerberos]]
