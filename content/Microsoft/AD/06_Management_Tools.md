---
tags: [windows, active-directory, tools, powershell, troubleshooting, learning]
created: 2026-10-13
updated: 2026-11-24
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/powershell/module/activedirectory/
---

# 06 — Management & Diagnostic Tools (GUI, CLI & PowerShell)

> Up: [[Microsoft/AD/AD|Active Directory index]] · Previous: [[Microsoft/AD/05_Group_Policy|05 — Group Policy]] · Next: [[Microsoft/AD/07_Benefits_EntraID_Hybrid|07 — Benefits & Entra ID hybrid]]

On a Domain Controller, management consoles sit under *Windows Administrative Tools*. On an admin workstation or jump host, install **RSAT (Remote Server Administration Tools)**:
```powershell
Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0"
```

---

## 1. Everyday GUI Consoles (`.msc` / `.exe`)

| Console | Launch Command | Primary Responsibility |
|---|---|---|
| **AD Users and Computers (ADUC)** | `dsa.msc` | Daily driver: create/move/manage Users, Groups, Computers, and OUs; delegate OU permissions. *Tip: Always enable **View > Advanced Features** to see the **`Attribute Editor`** and **`Object`** tabs!* |
| **AD Administrative Center (ADAC)** | `dsac.exe` | Modern PowerShell-backed GUI: manage **AD Recycle Bin** (restore deleted objects without authoritative restore), **Fine-Grained Password Policies (PSOs)**, Dynamic Access Control, and view the live **Windows PowerShell History** pane for every GUI click. |
| **Group Policy Management (GPMC)** | `gpmc.msc` | Create, link, enforce, back up, restore, and model GPOs (`Group Policy Modeling` / `Group Policy Results`). |
| **AD Sites and Services** | `dssite.msc` | Bind IP **Subnets** to **Sites**, configure Site Links & costs, toggle **Global Catalog** checkbox on `NTDS Settings`, and force manual replication. |
| **AD Domains and Trusts** | `domain.msc` | Raise Domain/Forest Functional Levels, configure Forest/External/Shortcut Trusts, and add alternative **UPN suffixes**. |
| **ADSIEdit / LDP** | `adsiedit.msc` / `ldp.exe` | Low-level raw LDAP editor across `Default naming context`, `Configuration`, and `Schema`. Powerful and dangerous — use with care. |
| **DNS Manager** | `dnsmgmt.msc` | Manage AD-integrated lookup zones and `_msdcs` SRV records that AD relies on. |

---

## 2. Essential CLI Diagnostic Commands (Health, Replication, DC Locator, Time)

When troubleshooting authentication, replication, or slow VDI logons, these CLI tools give immediate ground truth:

| Tool & Command | What It Checks & How to Read the Output |
|---|---|
| **`dcdiag /v /c /d /e`** | Runs comprehensive health tests across all DCs (`Connectivity`, `Advertising`, `Replications`, `Services`, `FsmoCheck`, `NetLogons`, `DNS`). |
| **`repadmin /replsummary`** | High-level summary of replication health across all DCs: check **`Largest Delta`** and **`Fails / Total`** (should be `0`). |
| **`repadmin /showrepl * /csv \| ConvertFrom-Csv \| Where-Object { $_.'Number of Failures' -gt 0 }`** | Pinpoints exact failing replication links, naming contexts, and error codes. |
| **`repadmin /syncall /AdeP`** | Forces immediate push replication across all partners and partitions (`A` = all partitions, `d` = identify by DN, `e` = enterprise/cross-site, `P` = push). |
| **`nltest /dsgetdc:<domain>`**<br/>**`nltest /dsgetsite`** | Shows which Domain Controller authenticated this machine, its IP, flags (`GC`, `KDC`, `TIMESERV`), and compares `DcSiteName` vs. `OurSiteName` (see [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos\|04]]). |
| **`netdom query fsmo`** | Lists the current holder of all 5 FSMO roles (Schema, Domain Naming, PDC, RID, Infrastructure). |
| **`dfsrdiag ReplicationState`** | Checks whether `SYSVOL` Group Policy file replication is in sync or backlogged. |
| **`w32tm /query /status`**<br/>**`w32tm /monitor`** | Verifies NTP time source and measures clock skew in seconds across all DCs (remember: $> 5\text{ min}$ skew breaks Kerberos!). |
| **`setspn -L <account>`**<br/>**`setspn -X`** | Lists registered Kerberos Service Principal Names on an account (`-L`) or scans the entire forest for duplicate SPNs (`-X`). |
| **`klist`** / **`klist purge`** | Displays cached Kerberos tickets (`TGT` + service tickets) in the current logon session, or purges them to force re-fetching group SIDs. |

---

## 3. Essential `ActiveDirectory` PowerShell Recipes

```powershell
Import-Module ActiveDirectory

# 1. Inspect a user's lock status, password age, and full nested group memberships
Get-ADUser -Identity "jdoe" -Properties LockedOut, PasswordLastSet, PasswordExpired, LastLogonDate, memberOf
Get-ADPrincipalGroupMembership -Identity "jdoe" | Select-Object Name, GroupScope, GroupCategory, SID

# 2. Unlock a locked-out user and find which DC processed the lockout (via PDC Emulator)
Unlock-ADAccount -Identity "jdoe"

# 3. Find all inactive computer accounts (no logon in 90+ days)
Search-ADAccount -ComputersOnly -AccountInactive -TimeSpan 90.00:00:00 |
  Select-Object Name, DNSHostName, LastLogonDate, DistinguishedName

# 4. Bulk-add users from a CSV or filter into a Security Group
Get-ADUser -Filter "Department -eq 'Operations' -and Enabled -eq $true" |
  ForEach-Object { Add-ADGroupMember -Identity "G_Operations_Admins" -Members $_ }

# 5. Test and repair a broken Computer Secure Channel on a member server/VDA
Test-ComputerSecureChannel -Verbose
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

Next: [[Microsoft/AD/07_Benefits_EntraID_Hybrid|07 — Benefits & Entra ID hybrid]]
