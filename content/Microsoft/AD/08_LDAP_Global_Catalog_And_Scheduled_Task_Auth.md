---
tags: [windows, active-directory, ldap, global-catalog, kerberos, s4u, powershell, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/windows/win32/ad/global-catalog
  - https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/using-range-retrieval-in-ldap
  - https://learn.microsoft.com/en-us/windows/win32/taskschd/security-contexts-for-tasks
---

# 08 — LDAP Performance, Global Catalog (`GC://`) & Scheduled Task Auth

> Up: [[Microsoft/AD/AD|Active Directory index]] · Prev: [[Microsoft/AD/07_Benefits_EntraID_Hybrid|07 — Benefits, Entra ID & Hybrid Identity]]

In Chapters `01`–`07` you learned how Active Directory partitions, trusts, Kerberos, and Global Catalog work conceptually. When writing automation scripts across large multi-domain AD forests, two operational realities routinely catch engineers by surprise: **(1) sequential `Get-ADUser` scripts taking 10+ hours across WAN links**, and **(2) LDAP scripts working interactively yet failing when run from Windows Task Scheduler**.

---

## 8.1 ADWS (`9389`) vs. Raw LDAP (`389`) vs. Global Catalog (`GC:// 3268`)

By default, Microsoft's `ActiveDirectory` PowerShell module (`Get-ADUser`, `Get-ADGroupMember`) does **not** talk LDAP directly — it wraps queries through **Active Directory Web Services (ADWS)** on **`TCP 9389`**:

| Protocol / Transport | Port | Behavior in Multi-Domain Forests | When Fast / When Slow |
|---|---|---|---|
| **ADWS (`Get-ADUser`)** | `TCP 9389` | Queries one domain at a time (`-Server`). To locate a user in an unknown child domain across a 6-domain forest, loops often fire **6 separate WAN calls per user**! | Fine for 10 objects; catastrophic (`5–10 hours`!) for 15,000+ row-by-row lookups |
| **Domain LDAP (`LDAP://`)** | `TCP 389` / `636` (LDAPS) | Holds **100% of attributes** ONLY for that single domain; returns **LDAP Referrals** for objects in sibling domains (which fail or stall across firewalls) | Ideal for fast writes (`Add`/`Remove` group members) once you already know the exact Domain + DN |
| **Global Catalog (`GC://`)** | `TCP 3268` / `3269` (SSL) | A **read-only forest-wide replica** hosted on GC DCs containing **every object from EVERY domain** in the forest with its **Partial Attribute Set (PAS)**! | **100x faster** for cross-domain discovery/read resolution — queries a **local site DC** once instead of hopping across continents! |

> [!important] Which attributes live in the Global Catalog (`PAS`)?
> The Partial Attribute Set includes core identity keys (`distinguishedName`, `userPrincipalName`, `sAMAccountName`, `mail`, `objectGUID`, `objectSid`) — more than enough for user resolution! Note that **`member`** on Domain Local groups or obscure custom attributes may NOT be replicated to the GC everywhere; read group `member` lists via **`LDAP://`** against the group's own domain, and resolve foreign user DNs via **`GC://`**!

---

## 8.2 Three Techniques That Turn 10-Hour AD Scripts Into Minutes

### 1. Batched LDAP `OR` Filter Clauses (`DirectorySearcher`)
Instead of 15,000 separate network calls (`for each user -> lookup`), pack **100–150 targets into a single LDAP filter string** using `[System.DirectoryServices.DirectorySearcher]` (`[adsisearcher]`):

```powershell
# Resolve 150 UPNs in ONE single round-trip against the local Global Catalog!
$clauses = ($batchUpns | ForEach-Object { "(userPrincipalName=$(Escape-LdapFilter $_))" }) -join ""
$searcher.Filter = "(&(objectCategory=person)(objectClass=user)(|$clauses))"
$searcher.PropertiesToLoad.AddRange(@('distinguishedName', 'userPrincipalName', 'mail'))
$searcher.PageSize = 1000
```

> [!warning] Always escape LDAP filter & DN special characters!
> Passing unescaped `(`, `)`, `*`, `\`, `/` or `,` inside an LDAP filter or ADSI `member` path throws syntax exceptions or changes query logic! Escape filter characters using RFC 4515 hex sequences (`*` → `\2a`, `(` → `\28`, `)` → `\29`, `\` → `\5c`).

### 2. LDAP Range Retrieval (`member;range=0-1499`) for Large Groups
Standard Active Directory enforces `MaxValRange` (**1,500** multi-value items on older DCs / **5,000** on Win2008R2+ DCs). Calling `$group.Properties["member"]` or `Get-ADGroupMember` on a 12,000-member VDI entitlement group either **truncates silently at 1,500** or throws `The size limit for this request was exceeded`!

**LDAP Range Retrieval** pages cleanly through arbitrarily large groups via ADSI:
1. Request property `member;range=0-1499`.
2. Active Directory returns `member;range=0-1499` in the response keys.
3. Advance offsets (`1500-2999`, `3000-4499`, ...) until the returned attribute key ends with **`-*`** (e.g. `member;range=10500-*`), proving the final page was reached!

### 3. Batched ADSI Writes (`CommitChanges()`) + Anomaly Guards
Calling `Add-ADGroupMember` 2,000 times commits 2,000 separate transactions. With raw ADSI (`[adsi]"LDAP://<groupDN>"`), queueing batches of ~**200 additions/removals** in memory before calling `$group.CommitChanges()` slashes commit overhead dramatically — just remember to wrap each `CommitChanges()` batch in a `try/catch` **single-DN retry fallback** so one stale/deleted DN doesn't abort the whole 200-item batch, and place a **`>50% mass-removal sanity guard`** before deletes so an upstream empty CSV never wipes a production security group!

---

## 8.3 Why Scheduled Tasks Break Outbound LDAP (`S4U` vs. Stored Password)

Engineers frequently observe a baffling symptom: **an AD/LDAP script runs perfectly from your PowerShell console, yet fails immediately with "The server is not operational" or "An operations error occurred" when launched by Windows Task Scheduler!**

The culprit is almost always the Task Scheduler setting **"Do not store password"** (`TASK_LOGON_S4U`):

| Scheduled Task Setting | Windows Logon Type | Outbound Network / Kerberos / LDAP Behavior |
|---|---|---|
| **"Do not store password"** *(S4U — Service-for-User)* | `S4U` local token only (**NO cached credentials or Kerberos TGT!**) | Works ONLY for local CPU/disk work — **fails outbound network SMB, SQL SSPI, and LDAP/ADSI binds** as `NT AUTHORITY\ANONYMOUS LOGON` on the remote DC! |
| **"Store password"** *(Password / Managed Service Account)* | Full Network/Batch logon with **cached credentials & Kerberos TGT** | Service account receives real TGT from KDC (`TCP 88`), authenticates cleanly to **Global Catalog (`3268`), LDAP (`389`/`636`), SMB shares, and SQL SSPI**! |

> [!important] Fixes for Scheduled Tasks needing AD / SMB / SQL
> 1. **Production best practice:** Run the task under a **Group Managed Service Account ([[03_Objects_Users_Groups_Computers_OU#3.4 Service accounts & gMSAs|gMSA]])** (`DOMAIN\svc_name$`) — AD automatically rotates its 120-char password and grants full network Kerberos authentication without human password storage!
> 2. **Standard service account:** Select **"Run whether user is logged on or not"** with **"Do not store password" UNCHECKED** (supplying and vaulting the account password safely), and ensure the account has **Log on as a batch job** rights.

---

## Key takeaways

- Replace N×Domains serial `Get-ADUser` loops with local **Global Catalog (`GC://:3268`)** batched **`DirectorySearcher` OR filters** to cut 10-hour cross-domain scans down to minutes.
- Never trust bare `$group.Properties["member"]` on huge groups: use **LDAP Range Retrieval (`member;range=0-1499` until `-*`)** so members past 1,500 are never dropped.
- Add **single-DN fallback** and a **mass-deletion safety threshold** around batched ADSI `CommitChanges()` calls.
- Never check **"Do not store password" (`S4U`)** on a Scheduled Task that connects over the network to LDAP, SMB, or SQL SSPI — use a **gMSA** or stored-password batch logon!

## Test yourself

1. Why does querying `GC://forest-root:3268` return users from child domains in North America and Asia within milliseconds from a European server, whereas `LDAP://forest-root:389` fails or referrals across WAN links? ✅ **A Global Catalog DC holds a partial read-only replica of *every* domain in the forest locally on `TCP 3268`, avoiding cross-domain LDAP referrals.**
2. What attribute key in an ADSI range-retrieval response tells your loop that the final page of group members has been retrieved? ✅ **An ending wildcard range key such as `member;range=3000-*`.**
3. Why does a PowerShell LDAP script pass interactive testing as `svc_auto` but fail with anonymous/operations errors under Task Scheduler? ✅ **Because "Do not store password" configures an `S4U` logon token with no cached password or Kerberos TGT for outbound DC authentication.**
