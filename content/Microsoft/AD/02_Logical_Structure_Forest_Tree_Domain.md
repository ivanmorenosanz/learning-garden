---
tags: [windows, active-directory, forest, domain, global-catalog, learning]
created: 2026-10-13
updated: 2026-10-29
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview
---

# 02 — Logical Structure: Forest, Tree, Domain & Partitions

> Up: [[Microsoft/AD/AD|Active Directory index]] · Previous: [[Microsoft/AD/01_Overview_How_AD_Works|01 — How AD works]] · Next: [[Microsoft/AD/03_Objects_Users_Groups_Computers_OU|03 — Objects: users, groups, computers, OUs]]

AD separates **logical structure** (how objects, namespaces, and security boundaries are organized — Forests, Trees, Domains, OUs) from **physical structure** (where Domain Controllers sit on the network — Sites, Subnets, Site Links, covered in [[Microsoft/AD/04_Replication_Sites_FSMO_Kerberos|04]]).

![[forest-tree-domain.webp]]

---

## 1. Forest, Tree, and Domain

| Boundary | What It Is | What It Owns / Shares |
|---|---|---|
| **Forest** | **The true security boundary of Active Directory.** Top-level container holding one or more domain trees. | Shares **one Schema**, **one Configuration partition**, **one Global Catalog**, and **automatic two-way transitive trusts** between all domains inside it. *(Note: An admin in a child domain can escalate to Enterprise Admin in the same forest — so the Forest, not the Domain, is the ultimate security boundary!)* |
| **Tree** | A hierarchy of one parent domain and its child domains sharing a **contiguous DNS namespace** (`corp.example.com` → `emea.corp.example.com`). | Contiguous DNS naming + automatic parent-child transitive trusts. A single forest can contain multiple trees with distinct DNS roots (`example.com` and `subsidiary.org`). |
| **Domain** | Administrative, replication, and password-policy boundary identified by a DNS name (`ad.activedirectorypro.com`). | Its own **Domain directory partition** (users, groups, computers), its own **GPO links**, its own **RID/PDC/Infrastructure FSMO masters**, and its own default password/lockout policy. |

### Naming Best Practices
- Never name a new AD domain `.local` (breaks mDNS and public TLS certificate issuance) or use a bare single-label name.
- Always use a dedicated **subdomain of a registered DNS domain you own**, e.g. `ad.company.com` or `corp.company.com`, so internal and external DNS never collide.

---

## 2. Inside `ntds.dit`: The Four Directory Partitions

On every Domain Controller, the entire directory lives inside a single Extensible Storage Engine (ESE) database file (`C:\Windows\NTDS\ntds.dit`) backed by write-ahead transaction logs (`edb.log`). However, that database is divided into **four logical Directory Partitions (Naming Contexts)** that replicate to different scopes:

```mermaid
flowchart TB
    subgraph NTDS["ntds.dit on a Domain Controller"]
        P1["1. Schema Partition<br/>CN=Schema,CN=Configuration,DC=...<br/>Defines all object classes & attributes<br/>Replicated to: EVERY DC in the Forest"]
        P2["2. Configuration Partition<br/>CN=Configuration,DC=...<br/>Sites, Subnets, Site Links, Services, PKI<br/>Replicated to: EVERY DC in the Forest"]
        P3["3. Domain Partition<br/>DC=emea,DC=corp,DC=com<br/>Users, Groups, Computers, OUs of THIS domain<br/>Replicated to: Only DCs in THIS Domain"]
        P4["4. Application Partitions<br/>DC=DomainDnsZones / DC=ForestDnsZones<br/>AD-Integrated DNS records<br/>Replicated to: DNS DCs in Domain or Forest"]
    end
```

---

## 3. Schema & Global Catalog (GC)

### The Schema (`CN=Schema`)
The blueprint of the forest: defines every allowed **object class** (`user`, `computer`, `group`, `organizationalUnit`) and **attribute** (`sAMAccountName`, `userPrincipalName`, `mail`, `ms-Mcs-AdmPwd` for LAPS).
- **Forest-wide and additive:** Once you extend the AD Schema (for Exchange, SCCM, LAPS, or Citrix FAS), new classes/attributes can be deactivated, **never deleted**. Only the **Schema Master** FSMO holder can write schema changes.

### The Global Catalog (`TCP 3268` / `3269` SSL)
In a multi-domain forest, a DC in `emea.corp.com` only holds the full `Domain` partition for `emea`. How does it find a user in `americas.corp.com` or check forest-wide group memberships?
- A **Global Catalog (GC)** server is a Domain Controller that holds:
  1. A **full, writable replica** of its own domain's objects, plus
  2. A **partial, read-only replica** of every object in **all other domains in the forest** (containing the ~15–20% most commonly searched attributes: `sAMAccountName`, `userPrincipalName`, `mail`, `SID`, `Universal Group` memberships).
- **Two mandatory roles of the GC:**
  1. **Forest-wide search** on port `3268` (`3269` LDAPS).
  2. **Logon authentication in multi-domain forests:** Resolving **Universal Group** memberships and UPN (`user@company.com`) logons.
- **Placement rule:** Enable Global Catalog on **at least one DC per physical Site** (in modern single-domain forests, making **every DC a Global Catalog** is standard best practice).

---

## 4. Trusts (How Domains and Forests Connect)

A **Trust** allows users in one domain to be authenticated and authorized to access resources in another domain. Two properties define any trust:
1. **Direction (One-Way vs. Two-Way):** *Warning on terminology:* **Access always flows in the opposite direction of the trust arrow!** If **Domain A (Resource) trusts Domain B (Account)**, users in **Domain B** are allowed to access resources in **Domain A**.
2. **Transitivity (Transitive vs. Non-Transitive):** If $A \leftrightarrow B$ is transitive and $B \leftrightarrow C$ is transitive, then $A$ automatically trusts $C$.

| Trust Type | Created How | Direction | Transitive? | Purpose |
|---|---|---|---|---|
| **Parent–Child / Tree–Root** | Automatically when adding a domain to a forest | Two-way | **Yes** | Connects every domain inside the same forest automatically |
| **Shortcut Trust** | Manually between two deep child domains in the same forest | One- or Two-way | **Yes** | Shortens the Kerberos referral path between two heavily communicating child domains |
| **Forest Trust** | Manually between two Forest Root domains | One- or Two-way | **Yes** (across all domains in both forests) | M&A mergers or separate enterprise forests sharing resources |
| **External Trust** | Manually between two individual domains in different forests | One- or Two-way | **No** (strictly between those 2 domains) | Connecting to a single legacy domain without exposing the rest of its forest |

Next: [[Microsoft/AD/03_Objects_Users_Groups_Computers_OU|03 — Objects: users, groups, computers, OUs]]
