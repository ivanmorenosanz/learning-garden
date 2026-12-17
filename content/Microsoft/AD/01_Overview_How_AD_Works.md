---
tags: [windows, active-directory, authentication, authorization, learning]
created: 2026-10-13
updated: 2026-10-29
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
---

# 01 — How AD Works: Authentication, Authorization, SIDs & Ports

> Up: [[Microsoft/AD/AD|Active Directory index]] · Next: [[Microsoft/AD/02_Logical_Structure_Forest_Tree_Domain|02 — Logical structure: forest, tree, domain]]

## 1. The Three Core Jobs of AD DS

**AD DS (Active Directory Domain Services)** does three things for a Windows network:
1. **Directory Service (`LDAP`):** A centralized, replicated database (`ntds.dit`) storing objects — users, computers, security groups, printers, and service accounts.
2. **Authentication Service (`Kerberos` / `NTLM`):** Verifies the identity of users and computers when they sign in or boot.
3. **Authorization & Policy Service (`SIDs` / `DACLs` / `GPOs`):** Supplies the group memberships and centralized security policies that determine what each user or machine is allowed to access.

First shipped with Windows 2000 Server (replacing flat Windows NT 4.0 domains). Additional identity roles in the Active Directory family (*AD CS* Certificate Services, *AD FS* Federation Services, *AD LDS* Lightweight Directory Services, *AD RMS* Rights Management) integrate with AD DS — see [[Microsoft/AD/06_Management_Tools|06]] for tools and [[Microsoft/AD/07_Benefits_EntraID_Hybrid|07]] for cloud hybrid.

![[active-directory-domain-services-1.webp]]

---

## 2. Under the Hood: SIDs and the Windows Security Access Token

Windows never uses human-readable names (`jim` or `G_Accounting`) inside access control lists on disk; it uses immutable **Security Identifiers (SIDs)**:

```text
S - 1 - 5 - 21 - 3623811015 - 3361044348 - 30300820 - 1104
│   │   │   └───────────────┬──────────────────────┘   └──┬─┘
│   │   │                   │                             └── Relative ID (RID): unique per object in domain
│   │   │                   │                                 (500 = built-in Admin, 512 = Domain Admins, 1000+ = custom objects)
│   │   └─ Identifier Auth  └── 96-bit Domain Identifier (unique to this AD domain)
│   └───── Revision (1)
└───────── Literal "S" (SID)
```

### What happens when a user logs on (`lsass.exe` Access Token)
When Jim signs in to a domain-joined workstation or Citrix VDA:
1. The Domain Controller authenticates Jim via Kerberos and returns the **Privilege Attribute Certificate (PAC)** inside his Kerberos ticket, listing Jim's **User SID** plus the **SID of every Security Group** Jim belongs to (directly or via nested groups).
2. The local security authority (`lsass.exe`) on the workstation builds Jim's **Access Token** in kernel memory containing:
   - Jim's User SID,
   - All of Jim's Group SIDs,
   - Jim's local User Rights / Privileges (e.g. `SeInteractiveLogonRight`, `SeRemoteInteractiveLogonRight`).
3. Every process Jim launches inherits a copy of this Access Token.
4. When Jim opens a file share or SQL database, Windows compares the SIDs in Jim's Access Token against the **Discretionary Access Control List (DACL)** on the resource.

> [!warning] Why Group Changes Require Re-Logon (or `klist purge`)
> Because a user's Group SIDs are stamped into their Kerberos TGT and local Access Token **at logon time**, adding a user to an AD security group does **not** affect their already-open VDA or desktop session! The user must **log off and log back on** (or purge Kerberos tickets with `klist purge` for network resources) to get a fresh token containing the new Group SID.

---

## 3. Worked Walkthrough: Authenticate vs. Authorize

### Example 1 — Authenticate (Logon)
Jim (accountant) has a unique AD user account with UPN, office, phone, and group memberships:
1. Jim logs on to his domain-joined laptop with username + password (or smart card).
2. The logon request goes to a Domain Controller over **Kerberos (`TCP/UDP 88`)**.
3. The DC verifies Jim's credentials and returns a Ticket-Granting Ticket (TGT) with his SIDs.
4. Jim is authenticated to the domain.

![[active-directory-authorization-process-a.webp]]

### Example 2 — Authorize (Allow)
Jim opens his mail, a contract file on the file server, and the accounting database:
1. Jim's machine requests Kerberos service tickets and presents Jim's security token to each resource.
2. Each resource checks its DACL against Jim's User + Group SIDs (`G_Accounting`).
3. All three resources see an explicit `Allow` ACE and grant access.

![[active-directory-authorization-process-1a.webp]]

### Example 3 — Authorize (Mixed Allow / Deny)
Pam (sales) tries the same three resources:
1. AD authenticates Pam's identity fine.
2. Authorization check: Mail ✓, Contract file ✓, Accounting DB ✗ (Pam is not in `G_Accounting`).
3. Pam gets the first two and receives `Access Denied (0x80070005)` on the Accounting DB.

![[active-directory-authorization-process-2.webp]]

---

## 4. Essential Active Directory Firewall Ports Matrix

Every system that joins or authenticates against AD (including VDI VDAs, PVS servers, and [[Citrix/CCC/03_Ports_And_Firewall|Citrix Cloud Connectors]]) requires these ports open to the Domain Controllers:

| Port & Protocol | Service | What Uses It |
|---|---|---|
| **`53` TCP/UDP** | **DNS** | **Mandatory prerequisite:** Locating DCs (`_ldap._tcp.dc._msdcs.<domain>` SRV records) and resolving hostnames |
| **`88` TCP/UDP** | **Kerberos KDC** | Default authentication (AS-REQ / TGS-REQ ticket issuance and password changes via `464`) |
| **`389` TCP/UDP** | **LDAP** | Directory queries (`TCP 389`) and **DC Locator LDAP Ping / CLDAP (`UDP 389`)** |
| **`636` TCP** | **LDAPS (LDAP over TLS)** | Encrypted LDAP queries (required for password resets or secure binds from external apps) |
| **`3268` / `3269` TCP** | **Global Catalog (GC / GC-SSL)** | Forest-wide searches and resolving Universal Group memberships at logon |
| **`445` TCP** | **SMB** | Reading Group Policy Templates (`\\<DC>\SYSVOL` and `NETLOGON`), Netlogon secure channel |
| **`123` UDP** | **NTP / W32Time** | Time synchronization (**Kerberos fails if clock skew exceeds 5 minutes!**) |
| **`135` TCP + `49152–65535` TCP** | **RPC Endpoint Mapper + Dynamic RPC** | AD replication, Group Policy RPC calls, Certificate Services enrollment, remote management |

Next: [[Microsoft/AD/02_Logical_Structure_Forest_Tree_Domain|02 — Logical structure: forest, tree, domain]]
