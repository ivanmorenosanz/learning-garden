---
tags: [az-104, exam-dump]
domain: "01_Identity_and_Governance"
topic: "Entra ID users, groups and licences"
questions: 30
entries: 30
qnums: [12, 17, 26, 27, 31, 40, 42, 60, 63, 79, 102, 114, 128, 130, 133, 141, 145, 165, 166, 171, 192, 207, 208, 211, 244, 248, 253, 276, 277, 283]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Entra ID users, groups and licences (1 of 2)

**30 questions** · Dump Q12–Q283 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Answer notes: Q40 corrected; Q27 corrected for current usage-location behaviour; Q130 remains contested

---

## Q012 - RBAC inheritance management group

You have three Azure subscriptions named Sub1, Sub2, and Sub3 that are linked to an Azure AD tenant.
The tenant contains a user named User1, a security group named Group1, and a management group named MG1. User1 is a member of Group1.
Sub1 and Sub2 are members of MG1. Sub1 contains a resource group named RG1. RG1 contains five Azure functions.
You create the following role assignments for MG1:
- Group1: Reader
- User1: User Access Administrator
You assign User1 the Virtual Machine Contributor role for Sub1 and Sub2.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[387_01ac5b4a-2616-40a4-9f61-7e003e53fc88.png]]

**Statement 1: Yes.** The Reader role is assigned at **MG1**, and RBAC roles inherit down the hierarchy: MG1 → Sub1 → RG1 → the Azure functions. Group1 members therefore get Reader (view access) on the functions in RG1, including their configurations.
**Statement 2: Yes.** User1 has **User Access Administrator** at MG1; that permission inherits to every subscription and resource group under MG1, including RG1. UAA can assign any role, including Owner, at RG1.
**Statement 3: No.** User1's write role on Sub1/Sub2 is **Virtual Machine Contributor**, which can create/manage VMs *inside an existing resource group* but does not include `Microsoft.Resources/subscriptions/resourceGroups/write`, so it cannot create a new resource group. Their other roles (UAA = RBAC management only; Reader via Group1 = read-only) don't help.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview
- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles

---

## Q017 - group-based licensing nested groups

You have an Azure AD tenant named adatum.com that contains the groups shown in the following table.

![[7_2dde3ed9-3775-4000-b318-0a5d333ea7c2.png]]

| Name | Type | Member of |
| --- | --- | --- |
| Group1 | Security | *None* |
| Group2 | Security | Group1 |

adatum.com contains the users shown in the following table.

![[8_19fe04d8-c27a-4ef9-8eda-5785eab921dc.png]]

| Name | Member of |
| --- | --- |
| User1 | Group1 |
| User2 | Group2 |

You assign an Azure Active Directory Premium P2 license to Group1 as shown in the following exhibit.

![[395_52c30177-4585-4027-801f-d4ac6b77b050.png]]

Assignment options: Premium P1 **Off**, Premium P2 **On**, MFA **On**, Microsoft Defender for Cloud Apps Discovery **Off**.
Group2 is NOT directly assigned a license.
For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[390_306c2c46-8c02-4e35-b841-5df9390ae59f.png]]

**Statement 1: Yes.** The Defender for Cloud Apps Discovery plan was toggled **Off** in the Group1 assignment, so User1 does not get it through the group — but it is a separate product you can assign **directly to User1** (direct assignment coexists with group-based licensing).
**Statement 2: No.** User1's P2 license is **inherited** from Group1. Inherited licenses cannot be removed on the user object — you must remove the license from the group (or remove User1 from the group); the portal blocks deleting a group-inherited license directly.
**Statement 3: No.** Group-based licensing **does not support nested groups**: only *direct (first-level)* members of the licensed group receive licenses. User2 is a member of Group2, which is itself a member of Group1 — User2 receives no P2 license.

- https://learn.microsoft.com/en-us/entra/fundamentals/concept-group-based-licensing
- https://learn.microsoft.com/en-us/entra/identity/users/licensing-group-advanced

---

## Q026 - New-MgUser guest fail

You have an Azure Active Directory (Azure AD) tenant named contoso.com.
You have a CSV file that contains the names and email addresses of 500 external users.
You need to create a guest user account in contoso.com for each of the 500 external users.
**Solution: You create a PowerShell script that runs the New-MgUser cmdlet for each external user.**
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** `New-MgUser` (POST /users in Microsoft Graph) creates **internal/member** user objects; it cannot create B2B **guest** accounts for external users. Guest user accounts are created through the **invitation** flow — the Microsoft Graph `invitations` API (`New-MgInvitation` in the Graph SDK), the portal's "Invite user" flow, or bulk invitation — which sends an invite email and provisions the recipient as `userType = Guest`.

- **A.** Even though New-MgUser can technically create user objects, the created users would be members (and they have no credentials/flow for external users) — this does not meet the stated goal of creating guest accounts for external users.

- https://learn.microsoft.com/en-us/graph/api/resources/invitation
- https://learn.microsoft.com/en-us/graph/api/user-post-users

---

## Q027 - synced user attributes azure AD

You have a hybrid deployment of Azure Active Directory (Azure AD) that contains the users shown in the following table.

![[13_dcc1ec6d-3100-487a-8250-074aee08d1b8.png]]

| Name | User type | On-premises sync enabled |
| --- | --- | --- |
| User1 | Member | No |
| User2 | Member | Yes |
| User3 | Guest | No |

You need to modify the JobTitle and UsageLocation attributes for the users.
For which users can you modify the attributes from Azure AD? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[14_972444e8-7bcd-4844-9071-dcae5d6d600a.png]]

**JobTitle: User1 and User3 only. UsageLocation: User1, User2 and User3.**
**Why:** `jobTitle` for a synced user is mastered on-premises and is read-only in Entra, so only cloud-managed User1 and guest User3 can change it from Entra. **Usage location is the exception:** Microsoft documents that it can be updated directly in Entra even for an AD-sourced user, so all three users can change `usageLocation` in the portal. Q248 in this same dump applies that current rule consistently.

- https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-user-profile-info
- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-sync-attributes-synchronized
- https://learn.microsoft.com/en-us/graph/api/resources/groups-overview

---

## Q031 - New-MgInvitation guest success

You have an Azure Active Directory (Azure AD) tenant named contoso.com.
You have a CSV file that contains the names and email addresses of 500 external users.
You need to create a guest user account in contoso.com for each of the 500 external users.
**Solution: You create a PowerShell script that runs the New-MgInvitation cmdlet for each external user.**
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** `New-MgInvitation` (Microsoft Graph POST /invitations) is the B2B **invitation** API: it creates the guest user object in the tenant (`userType = Guest`) and sends an invitation email to the external recipient. Looping over the 500 CSV entries with this cmdlet creates a pending/created guest account for each external user — the goal is met. (The companion solution using `New-MgUser` fails because that creates member users, not guests.)

- **B.** The invitation cmdlet is precisely the supported way to programmatically provision external guest users; each call provisions one guest account plus the invite email, so "No" is incorrect.

- https://learn.microsoft.com/en-us/graph/api/resources/invitation
- https://learn.microsoft.com/en-us/graph/api/user-post-users

---

## Q040 - licensing security-enabled groups

You have an Azure AD tenant that contains the groups shown in the following table.

![[417_91811962-bd9c-4235-8859-87ce22e269d8.png]]

| Name | Type | Security |
| --- | --- | --- |
| Group1 | Security | Enabled |
| Group2 | Mail-enabled security | Enabled |
| Group3 | Microsoft 365 | Enabled |
| Group4 | Microsoft 365 | Disabled |

You purchase Azure Active Directory Premium P2 licenses.
To which groups can you assign a license?

- **A.** Group1 only
- **B.** Group1 and Group3 only
- **C.** Group3 and Group4 only
- **D.** Group1, Group2, and Group3 only
- **E.** Group1, Group2, Group3, and Group4

**D.** Group1, Group2, and Group3 only
**Why:** Group-based licensing is supported for **security groups** and for **Microsoft 365 groups with `securityEnabled = true`**. Group1 is a plain security group; Group2 is a **mail-enabled security group** — a security group (`securityEnabled = true`) that can also receive email, so it can be licensed (current Microsoft 365 licensing docs explicitly list "security groups, mail-enabled groups, or Microsoft 365 groups" as licenseable); Group3 is a Microsoft 365 group with the security property enabled. Group4 is a Microsoft 365 group with security **disabled** — group-based licensing does not apply to it.

- **A.** Excludes Group3 — a security-enabled Microsoft 365 group can receive licenses.
- **B.** Excludes Group2 — a mail-enabled security group is a security group (`securityEnabled=true`), which supports group-based licensing. *(This is the dump's answer; it reflects the older treatment of MESGs as Exchange-managed.)*
- **C.** Excludes Group1 and wrongly includes Group4 (security disabled → not licenseable).
- **E.** Includes Group4, which cannot be licensed because its security property is disabled.

- https://learn.microsoft.com/en-us/entra/fundamentals/concept-group-based-licensing
- https://learn.microsoft.com/en-us/entra/identity/users/licensing-group-advanced
- https://learn.microsoft.com/en-us/graph/api/resources/groups-overview

---

## Q042 - default user role permissions

You have an Azure AD tenant.
You need to modify the **Default user role permissions** settings for the tenant. The solution must meet the following requirements:
- Standard users must be prevented from creating new service principals.
- Standard users must only be able to use PowerShell or Microsoft Graph to manage their own Azure resources.

Which two settings should you modify? To answer, select the appropriate settings in the answer area.
NOTE: Each correct answer is worth one point.

![[400_97772101-b097-474b-a6ed-8e0854d301ab.png]]

The answer area shows the **User settings → Default user role permissions** page with six selectable controls (Entra ID | User settings):

| # | Selectable setting (current value) | Correct? |
|---|---|---|
| 1 | **Users can register applications** (Yes) | ✅ — set to **No** |
| 2 | Restrict non-admin users from creating tenants (No) | ❌ |
| 3 | Users can create security groups (Yes) | ❌ |
| 4 | **Restrict access to Azure AD administration portal** (No) | ✅ — set to **Yes** |
| 5 | Allow users to connect their work or school account with LinkedIn (Yes/Selected group/No) | ❌ |
| 6 | Show keep user signed in (Yes) | ❌ |

(Guest user access restrictions are shown but are not a selectable region.)

**Box 1 — Users can register applications → No. Box 2 — Restrict access to Azure AD administration portal → Yes.**
**Why:** When users register an application in Entra ID, a service principal is automatically created, so setting **Users can register applications** to **No** stops standard users from creating new service principals. Setting **Restrict access to Azure AD administration portal** to **Yes** blocks standard (non-administrator) users from the Azure portal / Entra admin center; they can still manage their own profile and directory objects with PowerShell or the Microsoft Graph API.

- **Restrict non-admin users from creating tenants** — governs tenant creation, not service principals or portal access.
- **Users can create security groups** — relates to group self-service, unrelated to service principals.
- **LinkedIn account connections** — third-party profile connection setting, irrelevant.
- **Show keep user signed in** — browser session persistence setting, unrelated to administration access.

- https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions

---

## Q060 - guest user redemption status

You have an Azure AD tenant that contains a user named External User.
External User authenticates to the tenant by using external195@gmail.com.
You need to ensure that External User authenticates to the tenant by using contractor@gmail.com.
Which two settings should you configure from the Overview blade? To answer, select the appropriate settings in the answer area.
NOTE: Each correct answer is worth one point.

![[22_12617079-7e56-4e8d-86a4-0d7d11099a45.png]]

Answer area — the guest user's **Overview blade** (image is 1163×638; the dump's regions mark eight clickable items — five property rows at x≈241, w≈517: y≈325/353/382/411/442, and three tiles at y≈530):

| Clickable item | Region (x, y) | Correct? |
|---|---|---|
| User principal name row (external195_gmail.com#EXT#@sk230415outlook.onmicrosoft.com) | (241, 325) | ❌ |
| Object ID row | (241, 353) | ❌ |
| Created date time row | (241, 382) | ❌ |
| User type row (Guest) | (241, 411) | ❌ |
| **Identities row** | (241, 442) | ✅ |
| **Account status tile** (Enabled, Edit) | (243, 530) | ❌ |
| Sign-ins tile | (599, 531) | ❌ |
| **B2B collaboration tile** (Invitation state: Accepted — Reset redemption status) | (954, 531) | ✅ |

**The Identities row and the B2B collaboration tile (Reset redemption status).**
**Why:** A B2B guest authenticates with the email identity used to redeem the invitation, so both items must change: edit the user's **identities/email** to add the new address (contractor@gmail.com) under Email/Other emails, and **reset the redemption status** from the **B2B collaboration** tile so the guest must re-redeem the invitation — and sign in — using the new email. Microsoft's documented procedure for changing a guest's sign-in email is exactly these two steps (update the email in the user's properties/identities, then reset redemption status on the user's Overview tab, under My Feed).

- **User principal name / Object ID / Created date time / User type rows** — read-only display fields of the guest object; they cannot be configured here.
- **Account status tile (Edit)** — only enables/disables the account (blocks sign-in entirely), it doesn't change which identity the guest uses.
- **Sign-ins tile** — shows sign-in activity; it has no configuration role in changing the guest's email.

- https://learn.microsoft.com/en-us/entra/external-id/reset-redemption-status

---

## Q063 - dynamic membership rule marketing

You have an Azure AD tenant.
You need to create a Microsoft 365 group that contains only members of a marketing department in France.
How should you complete the dynamic membership rule? To answer, select the appropriate options in the answer area.
NOTE: Each correct answer is worth one point.

![[409_1e5558df-be74-4474-bc75-78df7b32bceb.png]]

Answer area — a rule template `( [Box1] -eq "Marketing") [Box2] (user.country [Box3] "France")` with three drop-downs (image is 928×287; the dump's regions mark the option rows of each drop-down — Box1 options at y≈133/158/183/208, Box2 options at y≈133/156/179, Box3 options at y≈134/159/183/207):

| Box 1 (property) | Correct? |
|---|---|
| device.managementType | ❌ (y≈133) |
| device.organizationalUnit | ❌ (y≈158) |
| **user.department** | ✅ (y≈183) |
| user.usageLocation | ❌ (y≈208) |

| Box 2 (operator) | Correct? |
|---|---|
| **and** | ✅ (y≈133) |
| or | ❌ (y≈156) |
| typeof | ❌ (y≈179) |

| Box 3 (operator) | Correct? |
|---|---|
| -and | ❌ (y≈134) |
| **-eq** | ✅ (y≈159) |
| -in | ❌ (y≈183) |
| -match | ❌ (y≈207) |

**(user.department -eq "Marketing") and (user.country -eq "France")** — Box 1: `user.department`, Box 2: `and`, Box 3: `-eq`.
**Why:** The dynamic membership rule must select users whose department is Marketing **and** whose country is France. `user.department` is the user property holding the department, `and` requires both conditions, and `-eq` performs an exact case-insensitive string comparison against the literal values.

- **device.managementType / device.organizationalUnit** — device properties, not user attributes (a user-based rule can't use them).
- **user.usageLocation** — holds the user's Azure service region (two-letter country code used for licensing), not the department or country of employment.
- **Box 2: or** — would include users in Marketing outside France (and vice versa); the requirement is membership in both.
- **Box 2: typeof** — not a valid operator for combining membership rules.
- **Box 3: -and** — a binary operator, invalid between `user.country` and the value; **-in** is for matching against a list; **-match** is for regular-expression matching — none express an exact equality with "France".

- https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule
- https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership

---

## Q079 - guest user invitations newmginvitation

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure Active Directory (Azure AD) tenant named contoso.com.
You have a CSV file that contains the names and email addresses of 500 external users.
You need to create a guest user account in contoso.com for each of the 500 external users.
Solution: You create a PowerShell script that runs the New-MgUser cmdlet for each user.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** `New-MgUser` creates **internal (member)** directory users — it cannot create B2B **guest** accounts. External users must be invited with the **New-MgInvitation** cmdlet (Microsoft.Graph.Identity.SignIns), which sends a B2B invitation and creates the guest user when redeemed. Using New-MgUser in a loop would produce 500 member accounts, not guests — the goal is not met.

- **A. Yes** — a member account is not a guest user account; the external users would neither receive invitations nor have the guest user type/external identity.

- https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.identity.signins/new-mginvitation
- https://learn.microsoft.com/en-us/entra/external-id/

---

## Q102 - entra-delete-users-groups

You have a Microsoft Entra tenant that contains the groups shown in the following table.

![[48_dea6b808-be67-4a97-93e5-9e6ea4aa2086.png]]

| Name | Type | Has an assigned license |
|---|---|---|
| Group1 | Security | Yes |
| Group2 | Security | No |
| Group3 | Microsoft 365 | Yes |
| Group4 | Microsoft 365 | No |

The tenant contains the users shown in the following table.

![[49_cdc27184-42d2-4cc3-a3a7-9605492458aa.png]]

| Name | Member of | Has a direct assigned license |
|---|---|---|
| User1 | *None* | Yes |
| User2 | Group1 | No |
| User3 | Group4 | Yes |
| User4 | *None* | No |

Which users and groups can you delete? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

**Users: User1, User2, User3, and User4 (all); Groups: Group2 and Group4 only.**
**Why:** Any Microsoft Entra user can be deleted regardless of licenses — deleting a user with a direct or inherited license simply releases the license, and the account is soft-deleted (recoverable for 30 days). Groups, however, **cannot be deleted while they have an active license assigned** — you get an error until the licenses are removed from the group. Group1 (Security, licensed) and Group3 (M365, licensed) are therefore blocked; the unlicensed Group2 and Group4 can be deleted. (User3's license is direct, so deleting Group4 does not remove User3.)

- [Group-based licensing — deleting a group with an assigned license](https://learn.microsoft.com/entra/identity/users/licensing-group-advanced)
- [Add or delete users using Microsoft Entra ID](https://learn.microsoft.com/entra/fundamentals/add-users)

---

## Q114 - group-naming-policy

You have a Microsoft Entra tenant.
You need to ensure that when a new Microsoft 365 group is created, the group name is automatically formatted as follows:

![[61_e767c350-226c-4ff3-82ad-66666f86e25a.png]]

`<Department><Group name>`

Which three actions should you perform in sequence in the Microsoft Entra admin center? To answer, move the appropriate actions from the list of actions to the answer area and arrange them in the correct order.

**1. Create a group naming policy. 2. Set Add prefix to Attribute. 3. Set Select type to Department.**
**Why:** The Microsoft 365 group naming policy combines prefix/suffix entries that are either a fixed **String** or a user **Attribute** (Department, Company, Office, etc.). The required format `<Department><Group name>` places the Department value immediately before the generated group name, so the **prefix** must be of type **Attribute**, and the attribute to use is **Department**. Creating/enabling the naming policy is the first step, then the prefix type and the attribute selection.

- **Set Add prefix to String:** would prepend a constant text, not the user's department.
- **Set Add suffix to String / Attribute:** would append the department after the group name (`<Group name><Department>`), the reverse of the required format.
- **Customize the company branding:** configures sign-in page appearance — irrelevant to group names.

- [Enforce a naming policy for Microsoft 365 groups in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/users/groups-naming-policy)
- [Microsoft 365 group naming policy (string and attribute types)](https://learn.microsoft.com/microsoft-365/solutions/groups-naming-policy-overview)

---

## Q128 - management-group-rbac-statements

You have a Microsoft Entra tenant that is linked to the subscriptions shown in the following table.

![[70_9db81e0c-4fd1-487b-8182-c3a38e062fb9.png]]

| Sub Name | Management group | Parent management group |
|---|---|---|
| Sub1 | Tenant Root Group | *Not applicable* |
| Sub2 | MG1 | Tenant Root Group |
| Sub3 | MG2 | Tenant Root Group |

You have the resource groups shown in the following table.

![[71_29624d6c-eb42-4fe2-97bf-9e65d71a7a33.png]]

| RG Name | Subscription | Description |
|---|---|---|
| RG1 | Sub1 | Contains a storage account named storage1 |
| RG2 | Sub2 | Contains a web app named App1 |
| RG3 | Sub3 | Contains a virtual machine named VM1 |

You assign roles to users as shown in the following table.

![[72_52761550-19ff-4020-9266-920ca67989ea.png]]

| User | Role | Scope |
|---|---|---|
| User1 | Contributor | MG2 |
| User2 | Storage Account Contributor | storage1 |
| User3 | User Access Administrator | Tenant Root Group |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

The answer area (below) has 3 statements × 2 radio cells (Yes/No). The dump's `correct_regions` rects map to columns (x≈644 = Yes, x≈760 = No) and rows (y≈128, 184, 236):

| Statement | Yes | No |
|---|:---:|:---:|
| User1 can resize VM1. | ✅ | |
| User2 can create a new storage account in RG1. | | ✅ |
| User3 can assign User1 the Owner role for RG3. | ✅ | |

![[73_06cf36d6-e54d-4c7b-9c1e-be3b4144e65c.png]]

**Yes, No, Yes.**
**Why:**
- **Statement 1 (Yes):** User1 is Contributor at MG2; Sub3 (and therefore RG3/VM1) is a child of MG2, and Azure RBAC assignments inherit down the management group hierarchy. Contributor includes `Microsoft.Compute/virtualMachines/write`, which is the action needed to change a VM's size.
- **Statement 2 (No):** User2's Storage Account Contributor role is scoped to the **storage1 resource itself**. Role assignments apply at that scope and below — creating a *new* storage account in RG1 requires a role assignment at the RG1 (or higher) scope.
- **Statement 3 (Yes):** User3 is User Access Administrator at the Tenant Root Group, which is the top of the hierarchy and covers every subscription, resource group, and resource beneath it — including RG3. UAA can manage (assign/remove) all role assignments, including Owner, for RG3.

- Marking Statement 1 "No" ignores inheritance from MG2 to Sub3/RG3/VM1.
- Marking Statement 2 "Yes" ignores that Storage Account Contributor manages an existing account — the assignment is on the resource, not RG1.
- Marking Statement 3 "No" ignores that User Access Administrator at Tenant Root Group scope governs role assignments across the entire hierarchy below it.

- [Azure built-in roles — Contributor and User Access Administrator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [What are Azure management groups?](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Understand role definitions / role assignment scopes](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)

---

## Q130 - sspr-enablement-identity-types

You have an Azure subscription that contains the Microsoft Entra identities shown in the following table.

![[74_7d83a879-1da5-4764-b64c-4e32ce607d7e.png]]

| Name | Type |
|---|---|
| User1 | User |
| Group1 | Security group |
| Group2 | Microsoft 365 group |

You need to enable self-service password reset (SSPR).
For which identities can you enable SSPR in the Azure portal?

- **A.** User1 only
- **B.** Group1 only
- **C.** User1 and Group1 only
- **D.** Group1 and Group2 only
- **E.** User1, Group1, and Group2

**D.** Group1 and Group2 only
**Why:** SSPR is scoped in the portal as **None / Selected / All**. With *Selected* you choose a **Microsoft Entra group** — you cannot enable SSPR for an individual user account directly (User1 alone is therefore excluded). Both security groups and Microsoft 365 groups are Microsoft Entra groups, and the official documentation refers to the SSPR scope group simply as "a Microsoft Entra group" without restricting its type.

> ⚠️ **Contested question:** the dump/community is split (D = 42 votes, C = 36 votes). Some sources claim only security groups can be the SSPR group (which would make B correct). No current Microsoft Learn page restricts the SSPR group to security groups, and C's claim that individual users can be enabled directly is contradicted by the portal behavior ("you can only enable one Microsoft Entra group for SSPR"), so D remains the most defensible answer.

- **A.** SSPR cannot be toggled on a single user object — enablement is via group membership.
- **B.** Unnecessarily restrictive: the docs don't limit the SSPR group to security groups.
- **C.** Includes User1 (not directly enableable) and wrongly excludes Group2.
- **E.** Includes User1, who cannot be enabled for SSPR directly.

- [Enable Microsoft Entra self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr)
- [Deployment considerations for Microsoft Entra self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-deploy)

---

## Q133 - fabric-license-assignment-entra-free

You have a Microsoft Entra tenant configured as shown in the following exhibit.

![[84_6c6cf924-e00f-4da7-9c23-cdcf684be68b.png]]

(Tenant overview: Name = Default Directory; Primary domain = sk230128outlook.onmicrosoft.com; **License = Microsoft Entra ID Free**)

The tenant contains the identities shown in the following table.

![[85_ba1bf535-6b1f-4f6c-942b-d978b597b4ea.png]]

| Name | Type |
|---|---|
| User1 | User account |
| Group1 | Security group |
| Group2 | Microsoft 365 group |

You purchase a Microsoft Fabric license.
To which identities can you assign the license?

- **A.** User1 only
- **B.** User1 and Group1 only
- **C.** User1 and Group2 only
- **D.** User1, Group1, and Group2

**A.** User1 only
**Why:** Assigning licenses to a **group** (group-based licensing) requires **Microsoft Entra ID Premium P1** or greater. This tenant is licensed **Microsoft Entra ID Free**, so group-based licensing is not available — licenses can only be assigned directly to the individual user object (User1).

- **B. / D.** Include Group1 — group-based licensing needs Entra ID P1, which the tenant does not have.
- **C.** Group2 is a Microsoft 365 group; it also can't receive licenses on a Free-tier tenant.

- [Group-based licensing in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/licensing-group-advanced)
- [Microsoft Fabric licensing](https://learn.microsoft.com/en-us/fabric/enterprise/licenses)

---

## Q141 - external-collaboration-restrictions-domains

You have a Microsoft Entra tenant named contoso.com.
You collaborate with an external partner named fabrikam.com.
You plan to invite users in fabrikam.com to the contoso.com tenant.
You need to ensure that invitations can be sent only to fabrikam.com users.
What should you do in the Microsoft Entra admin center?

- **A.** From Cross-tenant access settings, configure the Tenant restrictions settings.
- **B.** From Cross-tenant access settings, configure the Microsoft cloud settings.
- **C.** From External collaboration settings, configure the Guest user access restrictions settings.
- **D.** From External collaboration settings, configure the Collaboration restrictions settings.

**D.** From External collaboration settings, configure the Collaboration restrictions settings.
**Why:** Under **Identity → External Identities → External collaboration settings**, the **Collaboration restrictions** control determines which external domains are allowed for B2B invitations — you can allow invitations only to the specified (allow-listed) domains, e.g., fabrikam.com, and deny others. This is exactly the "invitations only to fabrikam.com users" requirement.

- **A.** Cross-tenant access **Tenant restrictions** control what external users/devices can access *your Microsoft 365 resources from your tenant* (reverse direction); they don't filter outbound invitations by domain.
- **B.** Cross-tenant access **Microsoft cloud settings** manage cross-cloud (Azure AD government/China) collaborations — unrelated.
- **C.** Guest user access restrictions set the permission level of guest users (restricted access, limited properties) — they don't restrict which domains can be invited.

- [Allow or block invitations to B2B users from specific organizations](https://learn.microsoft.com/en-us/entra/external-id/allow-or-block-domains)
- [Configure external collaboration settings](https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure)

---

## Q145 - delete-users-groups-with-licenses

You have a Microsoft Entra tenant that contains the users shown in the following table.

![[95_510b4eb2-9431-42c2-8452-e886bea2811e.png]]

| Name | Member of | Assigned license |
|---|---|---|
| User1 | Group1 | Microsoft Entra ID P2 |
| User2 | Group2 | *None* |
| User3 | *None* | Microsoft Entra ID P2 |
| User4 | *None* | *None* |

The tenant contains the groups shown in the following table.

![[501_e0349f93-975e-4b5a-9642-7eaeac64c933.png]]

| Name | Member of | Assigned license |
|---|---|---|
| Group1 | *None* | *None* |
| Group2 | Group3 | Microsoft Entra ID P2 |
| Group3 | Group4 | *None* |
| Group4 | *None* | Microsoft Entra ID P2 |

Which users and groups can be deleted? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Two dropdowns. The dump's `correct_regions` rects map to rows:

| Dropdown | Options (rows) | Correct value |
|---|---|:---:|
| Users | User4 only / User3 and User4 only / User2 and User4 only / **User1, User2, User3, and User4** | ✅ row 4 |
| Groups | Group1 only / Group4 only / **Group1 and Group3 only** / Group1, Group2, Group3, and Group4 | ✅ row 3 |

![[96_ad0da456-77a0-44f7-9111-ca3c7fc60f90.png]]

**Users: User1, User2, User3, and User4 — Groups: Group1 and Group3 only.**
**Why:** **All four users** can be deleted: deleting a user removes only that user's license consumption and leaves other users' access unaffected. For groups, Microsoft explicitly blocks deleting **a group that has an active license assigned** — the licenses must be removed first. Group2 and Group4 each hold a Microsoft Entra ID P2 assignment, so they cannot be deleted; Group1 and Group3 carry no direct license, so they can be deleted (Group3's membership in Group4 doesn't block deletion — nested groups aren't used for license propagation anyway).

- Any Users answer excluding licensed users (User1/User3) is wrong — licensed users delete normally.
- **Group2 / Group4:** cannot be deleted while their active P2 license assignment exists ("It isn't possible to delete a group with an active license assigned").
- Selecting all four groups is wrong for the same reason.

- [Scenarios, limitations, and known issues for groups that manage licensing — deleting a group with an assigned license](https://learn.microsoft.com/en-us/entra/identity/users/licensing-group-advanced)
- [Delete a user in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/users-delete)

---

## Q165 - directory-role-assignment

You have an Azure Active Directory (Azure AD) tenant that contains 5,000 user accounts.

You create a new user account named AdminUser1.

You need to assign the **User administrator** administrative role to AdminUser1.

What should you do from the user account properties?

- **A.** From the Licenses blade, assign a new license
- **B.** From the Directory role blade, modify the directory role
- **C.** From the Groups blade, invite the user account to a new group

**B.** From the Directory role blade, modify the directory role
**Why:** Azure AD administrative roles are assigned on the user object via **Users → AdminUser1 → Assigned roles (Directory role)** — select *User administrator* and save. This grants the delegated admin permissions (create/manage users and groups, reset passwords, etc.) without granting tenant-wide Global administrator rights.

- **A.** Licenses (Free/P1/P2) grant feature entitlements (e.g., MFA, Conditional Access); they do not assign administrative roles.
- **C.** The Groups blade manages group membership and group-based licensing/access, not directory role assignment.

- [Microsoft Entra built-in roles reference (includes User administrator)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
- [Default user permissions in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions)

---

## Q166 - assign-premium-licenses

You have an Azure Active Directory (Azure AD) tenant named contoso.onmicrosoft.com that contains 100 user accounts.

You purchase 10 Azure AD Premium P2 licenses for the tenant.

You need to ensure that 10 users can use all the Azure AD Premium features.

What should you do?

- **A.** From the Licenses blade of Azure AD, assign a license
- **B.** From the Groups blade of each user, invite the users to a group
- **C.** From the Azure AD domain, add an enterprise application
- **D.** From the Directory role blade of each user, modify the directory role

**A.** From the Licenses blade of Azure AD, assign a license
**Why:** Premium features (PIM, Identity Protection, Conditional Access, etc.) are unlocked by **assigning a Premium P2 license to each user**. With 10 licenses purchased, you assign them directly on **Azure AD → Licenses → Azure Active Directory Premium P2 → Licensed users / + Assign** to the 10 chosen users. (Group-based licensing is also possible, but the license assignment itself happens through the licensing functionality, not merely adding users to a group.)

- **B.** Inviting users to a group doesn't by itself assign licenses — group-based licensing must be explicitly configured on the license, not via group invitations.
- **C.** Enterprise applications are for SSO/app integration; they have nothing to do with licensing.
- **D.** Directory roles grant administrative permissions, not product features. A role assignment does not activate Premium features.

- [Assign licenses to users by group in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/license-users-groups)

---

## Q171 - local-admin-device-settings

You sign up for Azure Active Directory (Azure AD) Premium P2.

You need to add a user named admin1@contoso.com as an **administrator on all the computers that will be joined to the Azure AD domain**.

What should you configure in Azure AD?

- **A.** Device settings from the Devices blade
- **B.** Providers from the MFA Server blade
- **C.** User settings from the Users blade
- **D.** General settings from the Groups blade

**A.** Device settings from the Devices blade
**Why:** The **"Additional local administrators on Azure AD joined devices"** setting lives in **Azure AD → Devices → Device settings**. Entering admin1@contoso.com there makes that account a local administrator on every device joined to Azure AD — without modifying each computer or assigning per-device rights.

- **B.** The MFA Server blade (providers) belongs to the legacy on-premises Azure MFA Server — unrelated to device local administrators.
- **C.** User settings (e.g., "Users can register applications", restrictions on the admin portal) don't control device local admin membership.
- **D.** Groups general settings control group creation/join policies, not device local administrators.

- [Manage device identities using the Microsoft Entra admin center (Device settings)](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities)

---

## Q192 - devtest-labs-user-no

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure Directory (Azure AD) tenant named Adatum and an Azure Subscription named Subscription1. Adatum contains a group named Developers.

Subscription1 contains a resource group named Dev.

You need to provide the Developers group with the ability to **create Azure logic apps** in the Dev resource group.

**Solution:** On Subscription1, you assign the **DevTest Labs User** role to the Developers group.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** The **DevTest Labs User** role grants only limited DevTest Labs operations (connect/start/restart/stop VMs in a lab, etc.) — it cannot create logic apps. To allow creating logic apps you'd assign **Contributor** or the **Logic App Contributor** role at the scope of the Dev resource group.

- **A.** *Yes* is wrong: DevTest Labs User has no `Microsoft.Logic/*` permissions at all.

- [Azure built-in roles (DevTest Labs User, Logic App Contributor)](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)

---

## Q207 - traffic-analytics-network-contributor

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You need to ensure that an Azure Active Directory (Azure AD) user named Admin1 is assigned the required role to enable Traffic Analytics for an Azure subscription.

Solution: You assign the Network Contributor role at the subscription level to Admin1.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** Enabling Traffic Analytics requires creating the flow-log resource **and** permissions beyond networking: reading the Log Analytics workspace and retrieving its shared keys (`Microsoft.OperationalInsights/workspaces/sharedkeys/action`), creating data collection rules/endpoints (`Microsoft.Insights/dataCollectionRules/*`), and fetching storage SAS/keys (`Microsoft.Storage/storageAccounts/listKeys/action`). Microsoft explicitly documents that the **Network Contributor role does not include** the OperationalInsights, Insights, and Storage actions that Traffic Analytics requires — so this assignment is insufficient.

- **A.** Yes — incorrect: Network Contributor alone lacks the Storage, Compute, OperationalInsights, and data-collection-rule actions required to enable Traffic Analytics; Owner (or Contributor) at subscription scope is the supported path.

- https://learn.microsoft.com/en-us/azure/network-watcher/rbac-permissions
- https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics

---

## Q208 - traffic-analytics-owner-role

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You need to ensure that an Azure Active Directory (Azure AD) user named Admin1 is assigned the required role to enable Traffic Analytics for an Azure subscription.

Solution: You assign the Owner role at the subscription level to Admin1.

Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

**Why:** Enabling Traffic Analytics requires Network Watcher flow-log permissions plus the ability to read the Log Analytics workspace and its shared keys, manage data collection rules, and access storage account keys. The **Owner** built-in role includes all of those actions (Microsoft.Network/*, Microsoft.OperationalInsights/*, Microsoft.Insights/*, Microsoft.Storage/*), so a subscription-scope Owner assignment fully satisfies the requirement.

- **B.** No — incorrect: unlike Network Contributor or Reader, Owner is not missing any of the actions Traffic Analytics needs, so the goal is met.

- https://learn.microsoft.com/en-us/azure/network-watcher/rbac-permissions
- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles

---

## Q211 - traffic-analytics-reader-role

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You need to ensure that an Azure Active Directory (Azure AD) user named Admin1 is assigned the required role to enable Traffic Analytics for an Azure subscription.

Solution: You assign the Reader role at the subscription level to Admin1.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** Reader is a read-only role — it grants `*/read` only. Enabling Traffic Analytics requires **write** actions: creating the flow-log resource (`Microsoft.Network/networkWatchers/flowLogs/write`), creating data collection rules and endpoints in the workspace's resource group, and retrieving workspace shared keys. A Reader assignment cannot perform any of these, so the goal is not met.

- **A.** Yes — incorrect: read-only permissions are insufficient to enable Traffic Analytics; at minimum Owner/Contributor-level rights (or a custom role with the documented minimum actions) are needed.

- https://learn.microsoft.com/en-us/azure/network-watcher/rbac-permissions
- https://learn.microsoft.com/en-us/azure/network-watcher/traffic-analytics

---

## Q244 - aad-joined-local-admins

You have an Azure Active Directory (Azure AD) tenant named adatum.com that contains the users shown in the following table.

| Name | Role |
| --- | --- |
| User1 | None |
| User2 | Global administrator |
| User3 | Cloud device administrator |
| User4 | Intune administrator |

![[139_68f09feb-9423-47f8-829a-082a3f167467.png]]

Adatum.com has the following configurations:
- Users may join devices to Azure AD is set to User1.
- Additional local administrators on Azure AD joined devices is set to None.

You deploy Windows 10 to a computer named Computer1. User1 joins Computer1 to adatum.com.
You need to identify the local Administrator group membership on Computer1.
Which users are members of the local Administrators group?

- **A.** User1 only
- **B.** User2 only
- **C.** User1 and User2 only
- **D.** User1, User2, and User3 only
- **E.** User1, User2, User3, and User4

**C. User1 and User2 only**
**Why:** At the time of an (Microsoft) Entra/Azure AD join, Microsoft Entra ID adds to the local Administrators group: **the Global Administrator role**, the **Microsoft Entra Joined Device Local Administrator** role, and **the user who performed the join**. User1 performed the Azure AD join (allowed by the device setting), so User1 is a local admin. User2 holds the Global Administrator role, which is added automatically at join time — the "Additional local administrators" setting being **None** only means no *extra* users are added via the Microsoft Entra Joined Device Local Administrator role. User3 (Cloud device administrator) and User4 (Intune administrator) are not granted local admin rights by default.

- **A.** Misses User2: the Global Administrator role is placed into the local Administrators group during the Azure AD join even when the "Additional local administrators" setting is None.
- **B.** Misses User1: the user who performs the Azure AD join is always added to the local Administrators group.
- **D.** User3's Cloud device administrator role does not confer local administrator rights on Entra joined devices.
- **E.** User4's Intune administrator role is an Intune admin-center role and does not confer local administrator rights either.

- https://learn.microsoft.com/en-us/entra/identity/devices/assign-local-admin
- https://learn.microsoft.com/en-us/azure/active-directory/devices/device-management-azure-portal

---

## Q248 - hybrid-user-attributes

You have a hybrid deployment of Azure Active Directory (Azure AD) that contains the users shown in the following table.

| Name | Type | Source |
| --- | --- | --- |
| User1 | Member | Azure AD |
| User2 | Member | Windows Server Active Directory |
| User3 | Guest | Microsoft account |

![[145_1b821e0e-701b-4e50-a612-afbc174f957d.png]]

You need to modify the JobTitle and UsageLocation attributes for the users.
For which users can you modify the attributes from Azure AD? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[146_39bb37d2-6cae-432f-909e-874738207978.png]]

**JobTitle:**

| Option | Correct |
| --- | --- |
| User1 only | ❌ |
| User1 and User2 only | ❌ |
| **User1 and User3 only** | ✅ |
| User1, User2, and User3 | ❌ |

**UsageLocation:**

| Option | Correct |
| --- | --- |
| User1 only | ❌ |
| User1 and User2 only | ❌ |
| User1 and User3 only | ❌ |
| **User1, User2, and User3** | ✅ |

**JobTitle: User1 and User3 only. UsageLocation: User1, User2, and User3.**
**Why:** For users whose source of authority is **Windows Server Active Directory** (User2), identity/contact/job info — including **JobTitle** — must be updated in the on-premises AD and synced up. However, **UsageLocation is a Microsoft Entra (Azure AD) attribute**, and Microsoft documents that you can update it directly in the Entra admin center even for synced users, so UsageLocation can be set for all three users. User1 is a cloud-native member (fully editable in Azure AD), and User3's guest account backed by a Microsoft account is a cloud object in the tenant, editable from Azure AD.

- **JobTitle – any option including User2:** JobTitle for a synced user is authoritative in Windows Server AD; it is read-only from Azure AD and must be changed on-premises.
- **JobTitle – "User1 only":** misses User3 — a B2B guest with a Microsoft account identity is a cloud object in the tenant whose job/title info can be edited from Azure AD.
- **UsageLocation – "User1 only" / "User1 and User3 only":** misses User2 — UsageLocation is not an on-premises-authoritative attribute in this context; Entra allows admins to set it directly for synced users.
- **UsageLocation – no "None"-style distractors needed:** the key trap is assuming synced users cannot have *any* attribute changed from the cloud — only on-premises-authoritative attributes (identity, contact, job info) are locked.

- https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-user-profile-info
- https://learn.microsoft.com/en-us/entra/identity/hybrid/whatis-hybrid-identity

---

## Q253 - guest-invite-external-collaboration

You have an Azure Active Directory (Azure AD) tenant named contoso.onmicrosoft.com.
The User administrator role is assigned to a user named Admin1.
An external partner has a Microsoft account that uses the partner's own email address to sign in.
Admin1 attempts to invite the external partner to sign in to the Azure AD tenant and receives the following error message:
`Unable to invite user <email>: Generic authorization exception.`
You need to ensure that Admin1 can invite the external partner to sign in to the Azure AD tenant.
What should you do?

- **A.** From the Users settings blade, modify the External collaboration settings.
- **B.** From the Custom domain names blade, add a custom domain.
- **C.** From the Organizational relationships blade, add an identity provider.
- **D.** From the Roles and administrators blade, assign the Security administrator role to Admin1.

**A. From the Users settings blade, modify the External collaboration settings.**
**Why:** Who may send guest invitations, and from which domains, is governed by the tenant's **external collaboration settings** (guest invite settings and collaboration restrictions). If invites are restricted (e.g., "Only admins in the most privileged roles can invite guests", or blocked domains), a User administrator's invitation attempt fails with a generic authorization error. Adjusting these settings so that Admin1 is permitted to invite guests resolves the failure.

- **B.** Custom domains affect UPN/dns naming, not the authorization to invite B2B guests.
- **C.** Identity providers under cross-tenant/organizational relationships are for federation of sign-in flows, not for granting invite rights.
- **D.** Admin1 already has the User administrator role, which includes inviting guests; a Security administrator role would not change the tenant-level invite restrictions blocking the operation.

- https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure
- https://learn.microsoft.com/en-us/entra/external-id/add-users-administrator

---

## Q276 - logic-app-operator-role

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure Directory (Azure AD) tenant named Adatum and an Azure subscription named Subscription1. Adatum contains a group named Developers.
Subscription1 contains a resource group named Dev.
You need to provide the Developers group with the ability to create Azure logic apps in the Dev resource group.
Solution: On Subscription1, you assign the Logic App Operator role to the Developers group.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** The **Logic App Operator** role only lets you manage *existing* logic apps — enabling/disabling them, viewing runs, and reading definitions; it explicitly **cannot create or edit** logic app definitions. Additionally, the assignment is made at **Subscription1 scope** rather than at the Dev resource group, which is broader than required (the goal only concerns Dev). The correct approach is to assign the **Contributor** role (or Logic App Contributor) **on the Dev resource group**.

- **A.** Both the role's capability gap (no create permission) and the scope choice (subscription instead of the Dev group) make this solution fail the goal.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/overview

---

## Q277 - contributor-dev-rg

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure Directory (Azure AD) tenant named Adatum and an Azure subscription named Subscription1. Adatum contains a group named Developers.
Subscription1 contains a resource group named Dev.
You need to provide the Developers group with the ability to create Azure logic apps in the Dev resource group.
Solution: On Dev, you assign the Contributor role to the Developers group.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**
**Why:** The **Contributor** role grants full management of all resources in the assigned scope, **including the ability to create new resources** (and delete/manage existing ones, except role assignments). Assigning Contributor **at the Dev resource-group scope** lets members of the Developers group create logic apps inside Dev — meeting the goal with the correct, least-broad scope.

- **B.** Contributor's permission set (`Microsoft.Logic/*` among all management actions) explicitly includes creating resources in the scope, so the solution satisfies the requirement.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/overview

---

## Q283 - sspr-group2-auth-methods

You have an Azure Active Directory (Azure AD) tenant named contoso.onmicrosoft.com that contains the users shown in the following table.

![[184_dd2d0ea3-dca9-4cb7-a417-2b9109cfa548.png]]

| Name | Member of | Role assigned |
|---|---|---|
| User1 | Group1 | None |
| User2 | Group2 | None |
| User3 | Group1, Group2 | User administrator |

You enable password reset for contoso.onmicrosoft.com as shown in the Password Reset exhibit.

![[185_4e3301a4-91b9-48b0-a497-4510b0c17cce.png]]

(Self service password reset enabled: **Selected** → **Group2**; note: *"Admins are always enabled for self-service password reset and are required to use two authentication methods to reset their password."*)

You configure the authentication methods for password reset as shown in the Authentication Methods exhibit.

![[186_7078045a-b8bb-4958-a301-9c7550956ed6.png]]

(Number of methods required to reset: **2**; Methods available to users: **Mobile phone** ✔, **Security questions** ✔; Number of questions required to register: **5**; Number of questions required to reset: **3**; 10 security questions selected.)

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

**No, No, No.**
- **Statement 1: No.** User2 is in Group2, so SSPR covers him — but the tenant requires **2 authentication methods** to reset. Security questions count as **one** method; answering 3 questions correctly satisfies only the question sub-requirement of that single method, not the two-method reset gate. He would also need his registered mobile phone.
- **Statement 2: No.** SSPR is enabled only for **Group2** (Selected). User1 is only in Group1 and holds no administrative role, so she is not enabled for self-service reset at all. (Also, the *mobile phone app* (Authenticator app notification/code) is not even an enabled method — only Mobile phone (SMS/call) and Security questions are.)
- **Statement 3: No.** User3 has the **User administrator** role. Administrators are always enabled for SSPR but under a separate **two-gate admin policy** that requires two authentication methods and **does not allow security questions** for password reset. So User3 cannot use/add security questions in the reset process.

- https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-policy
- https://learn.microsoft.com/en-us/entra/identity/authentication/howto-sspr-policy
- https://learn.microsoft.com/en-us/entra/identity/authentication/concept-registration-sspr

---
