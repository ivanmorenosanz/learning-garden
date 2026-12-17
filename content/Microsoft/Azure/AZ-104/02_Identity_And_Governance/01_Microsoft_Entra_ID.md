---
tags: [azure, az-104, identity, entra-id, entra-join, sspr]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 06.01–06.05, 07.02, 12.01–12.02
  - https://learn.microsoft.com/en-us/entra/fundamentals/whatis
  - https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks
  - https://learn.microsoft.com/en-us/entra/identity/devices/overview
---

# 01 — Microsoft Entra ID, users, groups and devices

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 2 — Identity and governance|Identity & governance]]

**In one sentence:** Microsoft Entra ID (formerly Azure AD) is the cloud identity provider that authenticates every user, group, device and application in your tenant — and issues the tokens Azure uses for authorisation.

> [!info] New to Azure?
> Entra ID is **not** Windows Server Active Directory in the cloud. It has no LDAP, no Group Policy, no Kerberos ticket-granting service for legacy apps, and no OU tree. It is an HTTP/JSON identity service built for SaaS and OAuth/OIDC. For a side-by-side, see [[07_Benefits_EntraID_Hybrid|AD note 07]] and [[#Entra ID vs AD DS]].

## 1. Tenant, directory and edition

A **tenant** is a dedicated Entra ID instance.

| Property          | Example                                |
| ----------------- | -------------------------------------- |
| Tenant ID         | `00000000-1111-2222-3333-444444444444` |
| Initial domain    | `contoso.onmicrosoft.com`              |
| Custom domain     | `contoso.com` (DNS-verified)           |
| Default directory | The directory new subscriptions trust  |

### Editions

| Feature | Free | P1 | P2 |
|---|---|---|---|
| Users, groups, cloud password **change** | ✅ | ✅ | ✅ |
| SSPR cloud **reset** | ❌ | ✅ | ✅ |
| SSO to SaaS apps | ✅ | ✅ | ✅ |
| Conditional Access | ❌ | ✅ | ✅ |
| Dynamic groups, group-based licensing | ❌ | ✅ | ✅ |
| Password writeback to on-prem AD | ❌ | ✅ | ✅ |
| PIM (just-in-time roles) | ❌ | ❌ | ✅ |
| Identity Protection (risk-based) | ❌ | ❌ | ✅ |
| Access reviews, entitlement management | ❌ | ❌ | ✅ (Governance) |
| Hybrid identity (Connect Sync) | ✅ | ✅ | ✅ |

> Microsoft 365 Business Premium includes a subset of P1 capabilities. Always confirm the exact licence SKU in **Entra ID → Licenses** rather than assuming.

## 2. Objects in the directory

| Object | What it represents | Example |
|---|---|---|
| **User** | A person or service account | `ana@contoso.com` |
| **Group** | A collection for access/licensing | `grp-shop-developers` |
| **Device** | A laptop, phone, VM | `LAPTOP-042` |
| **Enterprise application** | An app configured for SSO | Salesforce |
| **App registration** | Your app's definition | `shop-api` |
| **Service principal** | The app's local identity in this tenant | `shop-api` SP |
| **Managed identity** | An Azure resource's identity | A VM's system-assigned identity |

### Users

- **Member** — belongs to the organisation, authenticates in the home tenant.
- **Guest** — external collaborator invited via **B2B**; authenticates in their home tenant and gets a guest object in yours.
- **Cloud-only** — created in Entra ID.
- **Synced** — mastered on-premises AD and synced via Entra Connect; limited attributes can be edited in the cloud.
- **Service accounts** — use a managed identity or workload identity where possible instead of a password.

User properties that matter: UPN, display name, mail, department, manager, usage location (required for licences), account enabled, sign-in logs.

**Source of authority matters:** a synced member's on-prem-mastered properties (for example `jobTitle`) are normally edited on-premises and flow to Entra. **Usage location is an exception** documented by Microsoft: it can be updated in Entra even for an AD-sourced user. Cloud-only members and guests are cloud-managed. Dump Q027/Q248 test this distinction.

```bash
# Create a cloud-only user
az ad user create \
  --display-name "Ana Silva" \
  --user-principal-name ana@contoso.onmicrosoft.com \
  --password "ChangeMe-2026!" \
  --force-change-password-next-sign-in true

# Block sign-in without deleting
az ad user update --id ana@contoso.onmicrosoft.com --account-enabled false

# Bulk create from CSV (CLI loop)
Import-Csv .\users.csv | ForEach-Object {
  az ad user create --display-name $_.DisplayName `
    --user-principal-name $_.UPN --password $_.Password
}
```

> Bulk user creation in the portal uses a **CSV template** (maximum 50 rows per upload). For larger directories, use Microsoft Graph PowerShell or `New-MgUser`.

### Managing licences

A licence assignment unlocks service plans; it does **not** grant an administrative role. Before assigning a licence, set the user's **usage location** because some services are unavailable in some countries. For group-based licensing, a missing user location inherits the tenant location.

| Task | Where / how |
|---|---|
| Assign or remove a user licence | Entra admin center → **Billing → Licences** → product → **Assign / Unassign**; or user → **Licenses** |
| Assign licences to a group | **Billing → Licenses → Assign licenses** → choose a security, mail-enabled security, or security-enabled Microsoft 365 group |
| Change enabled service plans | Select **Turn apps and services on or off**; this is how you avoid assigning unused plans |
| Find assignment failures | Product → **Errors & issues**, then **Reprocess** after fixing the cause |

Group-based licensing applies to **direct members only**; nested groups do not propagate licences. A licence inherited from a group cannot simply be removed on the user object — remove the group assignment or move the user out of the group. A group with an active licence assignment cannot be deleted until the licence is removed. When moving a user between licensed groups, add to the destination, confirm the new licence, then remove from the source to avoid a service gap.

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All", "Organization.Read.All"
$sku = Get-MgSubscribedSku | Where-Object SkuPartNumber -eq "AZURE_ENTRA_PREMIUM_P2"
Set-MgUserLicense -UserId "ana@contoso.com" `
  -AddLicenses @{ SkuId = $sku.SkuId } -RemoveLicenses @()
```

> [!tip] Dump links
> Q017/Q546 test direct-only group licensing; Q040 tests which group types can be licensed; Q145 tests deleting licensed groups; Q166 tests licence assignment versus directory roles. The reusable rule is: **licences enable features, roles grant permissions, and groups distribute licences only to direct members**.

### External users (B2B)

A **guest** is an external identity invited into your tenant. The guest authenticates with its home identity provider; your tenant stores a guest object and controls what it can access. Create guests through the **invitation** flow, not by creating a member user with `New-MgUser` or portal **Bulk create**.

| Need | Supported path |
|---|---|
| Invite one guest | Entra admin center → **Users → Invite user**, or `New-MgInvitation` |
| Invite many guests | **Users → Bulk operations → Bulk invite** with the downloaded CSV template |
| Programmatic bulk invite | Loop `New-MgInvitation` / `New-MgInvitation` over the source data |
| Restrict invited domains | **External Identities → External collaboration settings → Collaboration restrictions** |
| Limit what guests can see | **Guest user access restrictions** (separate from domain restrictions) |
| Review guest access | Access reviews (P2/Governance) or group/role assignment review |

The portal bulk-invite CSV requires the template's version row and column headings, plus at least **Email address to invite** and **Redirection url**. Remove the example row before upload. A CSV containing only names and email addresses is not a valid bulk-invite file (dump Q543). Invitations can be pending until the guest redeems them; check **User type = Guest** and redemption status rather than assuming an invite created a usable member account.

```powershell
New-MgInvitation `
  -InvitedUserDisplayName "Partner User" `
  -InvitedUserEmailAddress "partner@fabrikam.com" `
  -InviteRedirectUrl "https://myapps.microsoft.com" `
  -SendInvitationMessage $true
```

> [!warning] Two different restriction settings
> **Collaboration restrictions** control *which external domains* may be invited. **Guest user access restrictions** control *what guest objects can see* after they exist. Dump Q141 and Q253 depend on this distinction.

### Groups

| Type | Purpose | Membership |
|---|---|---|
| **Security** | Grant access to Azure resources/apps | Assigned or dynamic |
| **Microsoft 365** | Mailbox, Teams, SharePoint | Assigned or dynamic |

| Membership | How it works | Licence needed |
|---|---|---|
| **Assigned** | Add/remove members manually | Free |
| **Dynamic user** | Rule evaluates user attributes | P1 |
| **Dynamic device** | Rule evaluates device attributes | P1 |

Dynamic rule example:

```
user.department -eq "Sales" -and user.country -eq "Portugal"
```

Group administration also includes **naming policies** (prefix/suffix for Microsoft 365 groups), **expiration policies** (owner reminders and expiry), and **administrative units** (delegated management of a subset of users/groups). These are management controls, not RBAC scopes: an admin unit limits Entra directory administration but does not grant Azure resource access (dump Q114/Q458/Q492).

```bash
az ad group create --display-name "grp-shop-developers" --mail-nickname "grp-shop-developers"
az ad group member add --group "grp-shop-developers" --member-id <user-object-id>
```

> [!tip] Expert corner — nested groups
> Entra ID supports nested groups for **access**, but **not** for dynamic membership or group-based licensing in all cases. Keep licence groups flat. For Azure RBAC, nesting works but complicates troubleshooting; prefer role assignments to a small number of well-named groups.

### Devices

Three states — memorise the difference:

| State | Who owns it | Sign-in | Typical use |
|---|---|---|---|
| **Entra registered** | User (BYOD) | Personal account + work account | Personal laptop/phone accessing M365 |
| **Entra joined** | Organisation | Entra ID account only | Cloud-first Windows 10/11 laptop |
| **Hybrid joined** | Organisation | On-prem AD account, registered with Entra | Existing domain-joined estate |

- **Entra join** gives SSO to cloud apps, Intune enrolment, Conditional Access "compliant device" signals, and Windows Hello for Business.
- **Hybrid join** requires Entra Connect, a service connection point, and line-of-sight to a domain controller during join.
- **Registration** is for personal devices and does not give organisational control.

> Licensing: Entra join itself is available broadly, but **device writeback**, automated Intune enrolment and some Conditional Access device controls depend on P1/P2 or Intune licensing. Check the SKU before designing a device strategy.

Device settings also control **who may join devices**, whether MFA is required to join, and **additional local administrators** on Entra-joined devices. Those settings are separate from the join state and from Azure RBAC (dump Q171/Q244/Q362).

```powershell
# On the device (Windows)
dsregcmd /status
# Look at AzureAdJoined / DomainJoined / DeviceId / TenantName
```

## 3. Self-service password reset (SSPR)

SSPR lets users reset their own password after proving identity with **two methods**.

| Setting | Detail |
|---|---|
| Scope | None / Selected group / All users |
| Methods | Mobile app notification, mobile app code, email, mobile phone, office phone, security questions |
| Methods required | **2** for users; **2** for admins (and admins cannot use security questions) |
| Registration | Combined security info registration at `aka.ms/mysecurityinfo` |
| Writeback | Reset on-prem AD password too — requires **P1** + Entra Connect |
| Notifications | Email users/admins when a reset happens |
| Password Protection | Banned-password list + custom banned words — P1 |

Setup path: **Entra ID → Password reset → Properties** (scope) → **Authentication methods** (number and methods) → **Registration** (require users to register) → **Notifications** → **On-premises integration** (writeback).

> [!warning] Licensing nuance
> Entra ID **Free** includes cloud password **change** only (the user knows the old password). Cloud **reset** requires **Entra ID P1/P2** or Microsoft 365 Business Standard or higher. **On-premises writeback** requires P1/P2 (or Microsoft 365 Business Premium) plus Entra Connect.

```powershell
# Check a user's registered methods (Graph PowerShell)
Connect-MgGraph -Scopes "UserAuthenticationMethod.Read.All"
Get-MgUserAuthenticationMethod -UserId ana@contoso.com
```

> [!warning] Exam trap
> SSPR **writeback** requires **Microsoft Entra ID P1** (or higher) and a working Entra Connect configuration. Cloud-only **reset** also needs P1 (or Microsoft 365 Business Standard+); Free only allows password **change**.

## 4. Branding

**Entra ID → Company branding** customises the sign-in page:

- Background image, banner logo, square logo, favicon.
- Sign-in page text and self-service password reset link.
- Language-specific branding.
- Custom CSS (some capabilities require P2/Governance).

Why it matters: users trust what they recognise, and a branded reset link reduces helpdesk calls. Branding applies to the **tenant**, not per app (per-app branding exists for some scenarios).

## 5. Authentication and access controls

| Control | What it does | Licence |
|---|---|---|
| **Security defaults** | Baseline: MFA for admins, block legacy auth | Free |
| **Conditional Access** | If-then policies using user, location, device, app, risk | P1 |
| **MFA** | Additional proof: app, phone, FIDO2, certificate | Free/P1 |
| **Identity Protection** | Risk detections, risky sign-ins/users, auto-remediation | P2 |
| **PIM** | Just-in-time role activation, approval, access reviews | P2 |
| **Access reviews** | Periodic recertification of group/role membership | P2/Governance |

Conditional Access example policy:

```
Users: All users
Cloud apps: All cloud apps
Conditions: Outside named location "Corporate IPs"
Grant: Require multifactor authentication + compliant device
Session: Sign-in frequency 8 hours
```

> [!warning] Exam trap
> **Global Administrator** in Entra ID does **not** automatically grant Azure RBAC access to subscriptions. A Global Admin can elevate access temporarily (**Properties → Access management for Azure resources**) which grants User Access Administrator at the tenant root. Day-to-day administration should use scoped Azure RBAC roles.

## 6. Hybrid identity

Most enterprises keep on-prem AD and sync it to Entra ID.

| Method | How authentication works | Trade-off |
|---|---|---|
| **Password hash sync (PHS)** | Entra stores a hash of the password hash; validates in cloud | Simplest, resilient, enables leaked-credential detection |
| **Pass-through authentication (PTA)** | Entra calls a lightweight agent that validates against on-prem AD | No password hash in cloud, but depends on agents/on-prem |
| **Federation (AD FS)** | Entra redirects to your STS | Most complex; full control; legacy claims |

Sync engines:

| Tool | Use |
|---|---|
| **Entra Connect Sync** | Full-featured, single forest/account, transformations, writeback |
| **Entra Cloud Sync** | Lightweight agent, multi-forest, no complex transformations, HA |

Common sync features: OU filtering, attribute mapping, password writeback, device writeback, staging mode, seamless SSO.

## 7. Application identities

| Concept | What it is | Secret? |
|---|---|---|
| **App registration** | Definition of an app (client ID, redirect URIs, permissions) | Client secret/certificate |
| **Service principal** | The app's identity in a tenant; what RBAC assigns to | No, it's an object |
| **Managed identity** | Azure-managed identity for a resource | **No secret at all** |
| **System-assigned MI** | Tied to one resource; deleted with it | No |
| **User-assigned MI** | Standalone; attach to many resources | No |

```bash
# Create a service principal and assign it Reader on a resource group
az ad sp create-for-rbac --name "sp-shop-deploy" --role Reader \
  --scopes /subscriptions/<sub-id>/resourceGroups/rg-shop-prod

# Give a VM's system-assigned identity access to a storage account
az vm identity assign -g rg-shop-prod -n vm-app
az role assignment create --assignee <principal-id> \
  --role "Storage Blob Data Reader" \
  --scope <storage-account-id>
```

## Entra ID vs AD DS

| Feature | AD DS | Entra ID |
|---|---|---|
| Protocol | LDAP, Kerberos, SMB | HTTP/JSON, OAuth 2.0, OIDC, SAML |
| Structure | Forest/domain/OU | Flat tenant/directory |
| Policy | Group Policy | Conditional Access, Intune |
| Join | Domain join | Entra join / hybrid join |
| Auth | Domain controller | Cloud token service |
| Legacy apps | Native | Need Entra Domain Services or app proxy |

> If an app needs LDAP or Kerberos, Entra ID alone will not host it. **Microsoft Entra Domain Services** provides managed domain services (LDAP, Kerberos, NTLM, GPO) in Azure without running domain controllers.

## Exam traps

| Trap | Reality |
|---|---|
| "Entra ID is AD DS in the cloud." | Different protocols and structure; no GPO/OU/LDAP. |
| "Deleting a user is the only way to block access." | You can block sign-in, revoke sessions, or disable the account. |
| "Dynamic groups are free." | They require P1. |
| "SSPR works for admins with security questions." | Admins need two methods and cannot use security questions. |
| "Global Administrator can manage Azure resources." | Not unless Azure RBAC is granted or access is elevated. |
| "A guest user is a member of the tenant." | Guests are external users with limited default permissions. |
| "Group-based licensing works with nested groups." | Keep licence groups flat; nested licensing is not supported. |

## Exercises

### Exercise 1 — Choose the identity model
A company has 2,000 users, on-prem AD, Microsoft 365, and wants cloud SSO with minimal infrastructure. They also need password reset to update on-prem AD. Which sync and authentication method, and which licence?

> [!success]- Solution
> **Entra Connect Sync with password hash sync** (simplest, resilient) plus **password writeback** for SSPR. Licences: **Entra ID P1** (writeback, Conditional Access, dynamic groups). If they need PIM/Identity Protection, move to P2.

### Exercise 2 — Join type
A user has a personally owned MacBook and wants to read corporate email without giving IT full control. Which device state?

> [!success]- Solution
> **Entra registered** (BYOD). The device is known to Entra ID, the user gets SSO, and Conditional Access can require MFA or app protection, but IT does not get full device management. Entra join would imply organisational ownership.

### Exercise 3 — Group design
Design groups for a new "Shop" application with 30 developers, 5 operations engineers, and 3 auditors. Developers deploy, ops monitors, auditors read. Use least privilege and plan for joiner/mover/leaver.

> [!success]- Solution
> - `grp-shop-developers` → `Contributor` on `rg-shop-prod` (or a custom deploy role).
> - `grp-shop-operations` → `Monitoring Reader` + `Reader` on the resource group; `Backup Operator` if they restore.
> - `grp-shop-auditors` → `Reader` at subscription scope.
> - `grp-shop-owners` → `Owner` (small, 2–3 people) with PIM eligible assignment.
> - Assign groups, never individuals; drive membership from HR via dynamic rules or access packages; review quarterly with access reviews.

### Exercise 4 — SSPR troubleshooting
Users can register methods but the reset fails at the last step, and the on-prem password does not change. What do you check?

> [!success]- Solution
> Check (1) Entra ID licence is P1+, (2) Entra Connect has **password writeback** enabled and the connector is healthy, (3) the user is in the SSPR scope, (4) the on-prem account is not locked/disabled and the password policy allows the new password, (5) the Entra Connect service account has the required AD permissions (`Replicating Directory Changes`, `Reset Password`).

## References

- [What is Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)
- [Entra ID licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing)
- [Assign licences to groups](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses)
- [Bulk invite B2B users](https://learn.microsoft.com/en-us/entra/external-id/tutorial-bulk-invite)
- [External collaboration settings](https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure)
- [SSPR overview](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [Entra Connect sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-whatis)
- [Cloud Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync)
- [Device identity](https://learn.microsoft.com/en-us/entra/identity/devices/overview)
- [Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Entra user profile management](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-user-profile-info)
- [Administrative units](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
- [Device settings](https://learn.microsoft.com/en-us/entra/identity/devices/device-management-azure-portal)
- [Entra Domain Services](https://learn.microsoft.com/en-us/entra/identity/domain-services/overview)
