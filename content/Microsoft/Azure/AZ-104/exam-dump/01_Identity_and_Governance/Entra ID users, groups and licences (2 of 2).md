---
tags: [az-104, exam-dump]
domain: "01_Identity_and_Governance"
topic: "Entra ID users, groups and licences"
questions: 30
entries: 30
qnums: [313, 327, 329, 362, 381, 390, 394, 397, 409, 410, 419, 428, 458, 459, 475, 478, 485, 486, 489, 492, 493, 494, 503, 504, 505, 515, 543, 545, 546, 551]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Entra ID users, groups and licences (2 of 2)

**30 questions** · Dump Q313–Q551 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q313 - new-tenant-user-accounts

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains the following users in an Azure Active Directory tenant named contoso.onmicrosoft.com:

![[475_3cb3fa87-a648-4563-8529-c7bb9ed2c7b0.png]]

| Name | Role | Scope |
|---|---|---|
| User1 | Global administrator | Azure Active Directory |
| User2 | Global administrator | Azure Active Directory |
| User3 | User administrator | Azure Active Directory |
| User4 | Owner | Azure Subscription |

User1 creates a **new Azure Active Directory tenant** named external.contoso.onmicrosoft.com.
You need to create new user accounts in external.contoso.onmicrosoft.com.
**Solution:** You instruct User2 to create the user accounts.
Does that meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** The new tenant external.contoso.onmicrosoft.com is a **completely separate Azure AD tenant** — administrative roles do **not** carry across tenants. User2's Global administrator role applies to the **contoso.onmicrosoft.com** tenant only; in the new tenant User2 is just an unprivileged external identity with no rights to create user accounts. (The user who **creates** a tenant — User1 — automatically becomes Global administrator of that new tenant, so only User1 meets the goal.)

- **A.** Would require User2 to hold a privileged role in external.contoso.onmicrosoft.com, which they don't — tenant roles are scoped per tenant.

- https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference
- https://learn.microsoft.com/en-us/entra/fundamentals/users-default-permissions
- https://learn.microsoft.com/en-us/entra/identity/users/users-quick-start-create-user

---

## Q327 - subnets-peering-s2s-statements

You manage two Azure subscriptions named Subscription1 and Subscription2.
Subscription1 has the following virtual networks:
- **VNET1** — address space `10.10.10.0/24`
- **VNET2** — address space `172.16.0.0/16`

The virtual networks contain the following subnets:
- **VNET1** — Subnet11: `10.10.10.0/24` (consumes the entire address space)
- **VNET2** — Subnet21: `172.16.0.0/24`

Subscription2 contains the following virtual network:
- **VNETA** — address space `10.10.128.0/17`, location: Canada Central
- VNETA subnets — SubnetA1: `10.10.128.0/24`, GatewaySubnet: `10.10.128.255/27`

*(Subnet-table exhibits not included in this export.)*
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[237_3056bd45-10f9-4339-8c07-2f40385f3c58.png]]
*(Answer area exhibit — three statements with Yes/No radio buttons)*

| Statements | Yes | No |
|---|---|---|
| A Site-to-Site connection can be established between VNET1 and VNET2. | | ✅ |
| VNET1 and VNET2 can be peered. | ✅ | |
| VNET1 and VNETA can be peered. | ✅ | |

**Statement 1: No. Statement 2: Yes. Statement 3: Yes.**
**Why:**
- **Statement 1 (No):** A VNet-to-VNet (site-to-site) VPN requires a VPN gateway in **both** VNets, and a VPN gateway requires a dedicated **GatewaySubnet**. VNET1's only subnet (10.10.10.0/24) consumes the entire /24 address space, so there is no room to create a GatewaySubnet in either VNet — the connection cannot be established.
- **Statement 2 (Yes):** Peering only requires that the address spaces do **not** overlap. 10.10.10.0/24 and 172.16.0.0/16 are disjoint, and peering is supported across subscriptions and even different Entra tenants.
- **Statement 3 (Yes):** 10.10.10.0/24 (10.10.10.0–10.10.10.255) does not overlap 10.10.128.0/17 (10.10.128.0–10.10.255.255). The VNets are in different regions, but **global VNet peering** is supported.

- [Virtual network peering overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Create a peering across different subscriptions](https://learn.microsoft.com/en-us/azure/virtual-network/create-peering-different-subscriptions)
- [About the gateway subnet for VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings#gwsub)

---

## Q329 - global-admins-subscription-access

You have an Azure Active Directory (Azure AD) tenant that contains three global administrators named Admin1, Admin2, and Admin3.
The tenant is associated to an Azure subscription. Access control for the subscription is configured as shown in the Access control exhibit.
*(Access control exhibit — Admin3 is assigned the Owner role on the subscription; Admin1 and Admin2 have no subscription roles — not included in this export)*
You sign in to the Azure portal as Admin1 and configure the tenant as shown in the Tenant exhibit.
*(Tenant exhibit — Admin1 enables "Access management for Azure resources", i.e., elevates access — not included in this export)*
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[241_5a6528bf-75d6-4e1b-ae8e-5d9b5c1574a0.png]]
*(Answer area exhibit — three statements with Yes/No radio buttons)*

| Statements | Yes | No |
|---|---|---|
| Admin1 can add Admin 2 as an owner of the subscription. | ✅ | |
| Admin3 can add Admin 2 as an owner of the subscription. | ✅ | |
| Admin2 can create a resource group in the subscription. | | ✅ |

**Statement 1: Yes. Statement 2: Yes. Statement 3: No.**
**Why:**
- **Statement 1 (Yes):** By enabling **Access management for Azure resources** (elevate access) in the tenant, Admin1 (a Global administrator) is granted the **User Access Administrator** role at the tenant root scope. That role can create role assignments at any scope, so Admin1 can assign Owner on the subscription to Admin2.
- **Statement 2 (Yes):** The subscription's Access control (IAM) shows **Admin3 = Owner** on the subscription. Owner includes `Microsoft.Authorization/roleAssignments/write`, so Admin3 can add Admin2 as Owner.
- **Statement 3 (No):** Admin2 is a Global administrator in the tenant only. Entra ID roles grant no Azure subscription permissions, Admin2 did not elevate access, and creating a resource group requires `Microsoft.Resources/subscriptions/resourceGroups/write` — which Admin2 does not have.

- [Elevate access to manage all Azure subscriptions and management groups](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin)
- [Azure built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Assign Azure roles using the Azure portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal)

---

## Q362 - azure-ad-device-settings-join-mfa

You need to configure the Device settings to meet the technical requirements and the user requirements.
Which two settings should you modify? To answer, select the appropriate settings in the answer area.

![[482_5845a758-07f8-46ee-8cb3-29b6a866387a.png]]

**Users may join devices to Azure AD = Selected; Require Multi-Factor Auth to join devices = Yes.**

**Why:** The technical requirement states that *only selected users* should be able to join devices, so the "Users may join devices to Azure AD" setting must be changed from **All** to **Selected** (and the allowed users/groups specified). The user requirement states that when users join devices to Azure AD, they must use a mobile phone to verify their identity — that is exactly what the **Require Multi-Factor Auth to join devices = Yes** setting enforces. These are the two settings that must be modified; the remaining settings keep their defaults.

- **Row 1 – All:** this is the default and allows *every* user to join devices, violating the "only selected users" requirement.
- **Row 1 – None:** blocks all device joins, which contradicts the requirement that selected users *can* join.
- **Row 2 – Additional local administrators (Selected/None):** controls who receives local admin rights *after* a device is joined — it does not control who may join or how they verify identity.
- **Row 3 – Users may register their devices (All/None):** governs device *registration* (BYOD "Register" scenario), not Azure AD *join*; no requirement asks to change it.
- **Row 4 – No (MFA):** leaves device join without MFA, violating the mobile-phone verification requirement.
- **Row 5 – Maximum devices per user:** a quota setting with no bearing on either requirement.

- https://learn.microsoft.com/en-us/entra/identity/devices/device-management-azure-portal
- https://learn.microsoft.com/en-us/entra/identity/devices/overview

---

## Q381 - netlogon-restart-no-sync

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure Active Directory (Azure AD) tenant named weyland.com that is configured for hybrid coexistence with the on-premises Active Directory domain.
You have a server named DirSync1 that is configured as a DirSync server.
You create a new user account in the on-premise Active Directory. You now need to replicate the user information to Azure AD immediately.
**Solution:** You restart the NetLogon service on a domain controller.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** The NetLogon service handles on-premises domain operations (domain controller discovery, secure channel to workstations, pass-through authentication) — it has no involvement with directory synchronization to Azure AD. Directory synchronization is performed by the sync engine on DirSync1, which runs its own schedule; to push the new user to Azure AD immediately you run a sync cycle on DirSync1 (e.g., `Start-ADSyncSyncCycle -PolicyType Delta` on an Azure AD Connect server). Restarting NetLogon on a DC does nothing to the sync pipeline.

- **A. (Yes)** Incorrect — no Azure AD synchronization component is affected by NetLogon on a domain controller.

- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-feature-scheduler
- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect

---

## Q390 - dynamic-groups-conditional-access

You need to recommend a solution to automate the configuration for the finance department users. The solution must meet the technical requirements.
What should you include in the recommendation?

- **A.** Azure AD B2C
- **B.** dynamic groups and conditional access policies
- **C.** Azure AD Identity Protection
- **D.** an Azure logic app and the Microsoft Identity Management (MIM) client

**B.** dynamic groups and conditional access policies

**Why:** Dynamic membership groups automatically add/remove users based on user attributes (e.g., `department -eq "Finance"`), so every finance user is placed in the right group with zero manual effort. A Conditional Access policy targeting that group then enforces the required configuration (such as requiring MFA) for exactly those users. Together this gives a fully automated, attribute-driven configuration for the finance department.

- **A.** Azure AD B2C is a customer-identity (CIAM) platform for external end users of applications — it is not used to manage internal employee policy.
- **C.** Identity Protection *detects* risky sign-ins/users and can trigger MFA registration flows, but it doesn't provide attribute-based group automation or static configuration enforcement for a department.
- **D.** A logic app plus MIM is a heavy, custom identity-management integration — far more administrative effort than native dynamic groups + Conditional Access.

- https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview

---

## Q394 - setupcomplete-cmd-scripts

Your company has an Azure Active Directory (Azure AD) tenant that is configured for hybrid coexistence with the on-premises Active Directory domain.
The on-premise virtual environment consists of virtual machines (VMs) running on Windows Server 2012 R2 Hyper-V host servers.
You have created some PowerShell scripts to automate the configuration of newly created VMs. You plan to create several new VMs.
You need a solution that ensures the scripts are run on the new VMs.
Which of the following is the best solution?

- **A.** Configure a SetupComplete.cmd batch file in the %windir%\setup\scripts directory.
- **B.** Configure a Group Policy Object (GPO) to run the scripts as logon scripts.
- **C.** Configure a Group Policy Object (GPO) to run the scripts as startup scripts.
- **D.** Place the scripts in a new virtual hard disk (VHD).

**A.** Configure a SetupComplete.cmd batch file in the %windir%\setup\scripts directory.

**Why:** Windows natively executes `%windir%\setup\scripts\SetupComplete.cmd` automatically the first time the OS finishes setup — right after image generalization/provisioning, at every user logon-independent point, and **without requiring domain connectivity**. For new VMs built from generalized images this guarantees the scripts run on each machine as it is created. This is also the pattern Microsoft calls out for Azure VM provisioning, where Group Policy processing is disabled during provisioning, making GPO-based scripts unreliable on first boot.

- **B.** Logon scripts only run when a *user* logs on, and the mapping depends on GPO application — the scripts wouldn't reliably run on every newly created VM.
- **C.** Startup scripts depend on Group Policy processing, which can be unavailable/blocked during VM provisioning (no domain connectivity at first boot, or during image preparation).
- **D.** Simply placing scripts on a VHD does nothing — nothing executes them automatically.

- https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/add-a-custom-script-to-windows-setup
- https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/agent-windows

---

## Q397 - initial-sync-not-immediate

Note: The question is included in a number of questions that depicts the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company has an Azure Active Directory (Azure AD) tenant named weyland.com that is configured for hybrid coexistence with the on-premises Active Directory domain.
You have a server named DirSync1 that is configured as a DirSync server.
You create a new user account in the on-premise Active Directory. You now need to replicate the user information to Azure AD immediately.
**Solution:** You run the Start-ADSyncSyncCycle -PolicyType Initial PowerShell cmdlet.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** `Start-ADSyncSyncCycle -PolicyType Initial` triggers a **full initial synchronization** — it re-evaluates the entire directory rather than just recent changes, and can take a very long time on tenants with many objects, so it is not the "immediately" answer. The immediate, lightweight way to push the new user is the delta cycle (`Start-ADSyncSyncCycle -PolicyType Delta`). Additionally, note that the `ADSync` module belongs to Azure AD Connect — a legacy DirSync server would not even have this cmdlet. The solution does not meet the goal.

- **A. (Yes)** An Initial sync would eventually replicate the user, but it performs a slow full re-synchronization rather than the immediate incremental sync the requirement demands (and on a true legacy DirSync server the cmdlet doesn't exist).

- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-feature-scheduler
- https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect

---

## Q409 - mfa-usage-model-portal

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company makes use of Multi-Factor Authentication for when users are not in the office. The Per Authentication option has been configured as the usage model.
After acquiring a different company and adding the new employees to Azure Active Directory (Azure AD), you are informed that these employees should also make use of Multi-Factor Authentication.
To achieve this, the Per Enabled User setting must be set for the usage model.
**Solution:** You reconfigure the existing usage model via the Azure portal.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The usage model (**Per Authentication** vs **Per Enabled User**) of an Azure Multi-Factor Authentication provider is chosen when the provider is created and **cannot be changed afterward** — neither in the portal nor through any API. To move to the Per Enabled User model, you must create a **new MFA provider** with that usage model (and configure the tenant/client to use it). MFA providers are a legacy concept tied to the retired MFA Server, which is exactly why the exam expects "cannot reconfigure the existing provider".

- **A. Yes** — the usage model is fixed at provider creation; there is no portal option (or CLI/PowerShell command) that reconfigures an existing provider's usage model.

- https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-mfa-howitworks
- https://learn.microsoft.com/en-us/azure/active-directory/authentication/howto-mfa-userstates

---

## Q410 - mfa-usage-model-cli

Note: The question is included in a number of questions that depict the identical set-up. However, every question has a distinctive result. Establish if the solution satisfies the requirements.
Your company's Azure solution makes use of Multi-Factor Authentication for when users are not in the office. The Per Authentication option has been configured as the usage model.
After acquiring a different company and adding the new employees to Azure Active Directory (Azure AD), you are informed that these employees should also make use of Multi-Factor Authentication.
To achieve this, the Per Enabled User setting must be set for the usage model.
**Solution:** You reconfigure the existing usage model via the Azure CLI.
Does the solution meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The usage model of an MFA provider (Per Authentication / Per Enabled User) is set only at provider creation and is immutable afterwards. There is **no Azure CLI command** (nor portal option, PowerShell cmdlet, or REST call) that changes the usage model of an existing provider. Meeting the goal requires creating a **new MFA provider** configured as Per Enabled User.

- **A. Yes** — the tool used (CLI vs portal) is irrelevant; no tool can modify the usage model of an existing MFA provider.

- https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-mfa-howitworks
- https://learn.microsoft.com/en-us/azure/active-directory/authentication/howto-mfa-userstates

---

## Q419 - upload-image-add-azvhd

Your company has an Azure Active Directory (Azure AD) tenant that is configured for hybrid coexistence with the on-premises Active Directory domain.
You plan to deploy several new virtual machines (VMs) in Azure. The VMs will have the same operating system and custom software requirements.
You configure a reference VM in the on-premise virtual environment. You then generalize the VM to create an image.
You need to upload the image to Azure to ensure that it is available for selection when you create the new Azure VMs.
Which PowerShell cmdlets should you use?

- **A.** Add-AzVM
- **B.** Add-AzVhd
- **C.** Add-AzImage
- **D.** Add-AzImageDataDisk

**B.** Add-AzVhd
**Why:** `Add-AzVhd` uploads a on-premises VHD file (here, the generalized image created with Sysprep) as a **page blob into Azure Blob storage**. Once the VHD resides in Azure storage, you create a managed image (or managed disk) from it, which then becomes selectable when creating the new VMs. It is the canonical cmdlet for moving local generalized images to Azure.

- **A. Add-AzVM** — no such cmdlet exists in the Az module (VM creation uses New-AzVM; configuration uses New-AzVMConfig).
- **C. Add-AzImage** — no such cmdlet exists; images are created with New-AzImage after the VHD is uploaded.
- **D. Add-AzImageDataDisk** — attaches a *data disk* to an existing managed image object; it does not upload anything.

- https://learn.microsoft.com/en-us/powershell/module/az.compute/add-azvhd
- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/prepare-for-upload-vhd-image

---

## Q428 - dynamic-groups-user-membership

You have an Azure Active Directory (Azure AD) tenant named adatum.com. Adatum.com contains the groups in the following table.

| Name | Group type | Membership type | Membership rule |
|---|---|---|---|
| Group1 | Security | Dynamic user | `(user.city -startsWith "m")` |
| Group2 | Microsoft 365 | Dynamic user | `(user.department -notIn ["human resources"])` |
| Group3 | Microsoft 365 | Assigned | *Not applicable* |

![[502_b68ec462-3095-43fd-8f33-b580865d454e.png]]

You create two user accounts that are configured as shown in the following table.

| Name | City | Department | Office 365 license assigned |
|---|---|---|---|
| User1 | Montreal | Human resources | Yes |
| User2 | Melbourne | Marketing | No |

![[294_f6ff2072-b4ca-4f39-804e-fbdff14f809d.png]]

Of which groups are User1 and User2 members? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[295_5cf41cc6-5f81-432e-b7fb-88e24b3d0a14.png]]

**User1: Group1 only  |  User2: Group1 and Group2 only**
**Why:**
- **User1 → Group1 only.** Dynamic rules are case-insensitive: `user.city -startsWith "m"` matches **Montreal** → Group1. For Group2, `user.department -notIn ["human resources"]` evaluates to **false** because "Human resources" matches (case-insensitively) the list entry, so User1 is excluded. Group3 is *Assigned* — nobody was explicitly added to it.
- **User2 → Group1 and Group2 only.** **Melbourne** starts with "m" → Group1. **Marketing** `-notIn ["human resources"]` is true → Group2. Group3 is assigned-type and User2 was not added.

- **User1 in Group2** — `-notIn` is false when the value matches a list entry; "Human resources" matches "human resources" case-insensitively.
- **Any answer including Group3** — Group3's membership is *Assigned*; no assignment was made for User1/User2.
- **User2 missing Group1 or Group2** — both rules evaluate true for Melbourne/Marketing.
- **User2 = Group1 and Group3 / etc.** — same Group3 problem.

- https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership
- https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule

---

## Q458 - user-management-admin-units

You have three offices and an Azure subscription that contains an Azure Active Directory (Azure AD) tenant.
You need to grant user management permissions to a local administrator in each office.
What should you use?

- **A.** Azure AD roles
- **B.** administrative units
- **C.** access packages in Azure AD entitlement management
- **D.** Azure roles

**B.** administrative units
**Why:** **Administrative units** are Azure AD containers that let you scope administrative permissions to a subset of users/groups/devices — e.g., one AU per office. You add each office's users to its AU and assign a local administrator the **User Administrator** (or similar) Azure AD role **scoped to the AU**, so each admin can manage (create, update, delete, reset passwords) only the users in their own office.

- **A.** Assigning directory-wide Azure AD roles grants permissions across the whole tenant, not per office — no scoping.
- **C.** Entitlement management access packages grant users/groups access to **resources** (apps, sites, groups), not delegated user-management rights.
- **D.** Azure RBAC roles control Azure **resources** (subscriptions/resource groups), not directory user management.

- [Administrative units in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
- [Assign scoped administrative unit roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-assign-roles)

---

## Q459 - logic-app-contributor

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure Directory (Azure AD) tenant named Adatum and an Azure Subscription named Subscription1. Adatum contains a group named Developers.
Subscription1 contains a resource group named Dev.
You need to provide the Developers group with the ability to create Azure logic apps in the Dev resource group.

Solution: On Dev, you assign the Logic App Contributor role to the Developers group.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** The **Logic App Contributor** built-in role grants full management of logic apps, including creating and updating them (Microsoft.Logic/workflows/*). Assigning it to the Developers group at the **Dev resource group** scope gives the group exactly the ability to create and manage logic apps inside Dev. Roles can be assigned to Azure AD groups directly, so this solution meets the goal.

- **B.** Logic App Contributor at the Dev scope is the correct, direct fit for "create logic apps in the Dev resource group" — there is no missing permission (e.g., Contributor would work too, but it is not required).

- [Azure built-in roles (Logic App Contributor)](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Azure Logic Apps overview](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-overview)

---

## Q475 - bulk-delete-users-file

You have an Azure Active Directory (Azure AD) tenant.
You plan to delete multiple users by using Bulk delete in the Azure Active Directory admin center.
You need to create and upload a file for the bulk delete.
Which user attributes should you include in the file?

- **A.** The user principal name and usage location of each user only
- **B.** The user principal name of each user only
- **C.** The display name of each user only
- **D.** The display name and usage location of each user only
- **E.** The display name and user principal name of each user only

**B.** The user principal name of each user only
**Why:** The Azure AD **bulk delete** operation uses a CSV template whose required column is the **user principal name (UPN)** of each user to delete. You download the template from *Users → Bulk operations → Bulk delete*, fill in the UPNs, and upload it. No display name or usage location is needed (usage location is a bulk *create/update* attribute, not delete).

- **A.** Usage location isn't used for bulk delete; the extra column is unnecessary.
- **C.** Display name alone doesn't uniquely identify accounts and isn't the template's key column.
- **D.** Neither display name nor usage location identifies the deletion target.
- **E.** Display name is redundant — UPN only is sufficient and required.

- [Bulk delete users in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-bulk-delete)

---

## Q478 - sspr-security-questions

You have an Azure subscription that contains an Azure Active Directory (Azure AD) tenant named contoso.com. The tenant is synced to the on-premises Active Directory domain. The domain contains the users shown in the following table:

| Name | Role |
|------|------|
| SecAdmin1 | Security administrator |
| BillAdmin1 | Billing administrator |
| User1 | Reports reader |

![[531_306a9f80-ab59-477f-b81c-fc177801e4ff.png]]

You enable self-service password reset (SSPR) for all users and configure SSPR to have the following authentication methods:
- Number of methods required to reset: 2
- Methods available to users: Mobile phone, Security questions
- Number of questions required to register: 3
- Number of questions required to reset: 3

You select the following security questions:
- What is your favorite food?
- In what city was your first job?
- What was the name of your first pet?

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[315_ff019265-b4d7-44e3-bed3-153305e73200.png]]

The answer area shows three statements with Yes/No radio buttons (the exhibit's regions mark the Yes and No cells for each row):

| # | Statement | Yes | No |
|---|-----------|-----|----|
| 1 | SecAdmin1 must answer the following question during the self-service password reset: In what city was your first job? | | ✅ |
| 2 | BillAdmin1 must answer the following question during the self-service password reset: What is your favorite food? | | ✅ |
| 3 | User1 must answer the following question during the self-service password reset: What was the name of your first pet? | ✅ | |

**Statement 1: No. Statement 2: No. Statement 3: Yes.**
**Why:**
- **Boxes 1 & 2: No** — **Security questions are not available to administrator accounts** in SSPR. Because of their elevated privileges, admins (Security administrator, Billing administrator) are required to use stronger methods (phone call/SMS, authenticator app, email) and can never answer security questions during reset, even if questions are configured tenant-wide.
- **Box 3: Yes** — User1 is a regular user. Security questions are available, 3 questions must be registered, 3 must be answered during reset, and with only Mobile phone + Security questions available and 2 methods required, User1 must complete both — including answering **all three** selected questions, among them "What was the name of your first pet?".

- **Statement 1/2: Yes** — ignores the documented restriction that security questions are disabled for admin accounts.
- **Statement 3: No** — contradicts the configuration: a regular user with 3 questions registered/required will be asked the pet question during reset.

- [How Azure AD SSPR works — authentication methods and restrictions](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [SSPR authentication methods (security questions not for admins)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)

---

## Q485 - global-admin-create-users

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains the following users in an Azure Active Directory tenant named contoso.onmicrosoft.com:

![[317_1ef816eb-f403-4c9b-8c40-2671176f46e6.png]]

| Name | Role | Scope |
|---|---|---|
| User1 | Global administrator | Azure Active Directory |
| User2 | Global administrator | Azure Active Directory |
| User3 | User administrator | Azure Active Directory |
| User4 | Owner | Azure Subscription |

User1 creates a new Azure Active Directory tenant named external.contoso.onmicrosoft.com.

You need to create new user accounts in external.contoso.onmicrosoft.com.

**Solution: You instruct User1 to create the user accounts.**

Does that meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**

**Why:** The user who creates a new tenant automatically becomes a **Global Administrator of that new tenant**. User1 created external.contoso.onmicrosoft.com, so User1 holds the Global Administrator role in the new tenant and can create user accounts there — regardless of the roles held in contoso.onmicrosoft.com. Directory roles are tenant-scoped, and User1's Global Administrator role in the destination tenant is exactly the privilege needed to create users.

- **B. No:** would only be correct if the instructed user lacked a directory role in the new tenant (as with User3's User administrator role or User4's subscription Owner role, which don't extend to external.contoso.onmicrosoft.com). User1 is the tenant creator and therefore a Global Administrator in it.

- [Microsoft Entra built-in roles (permissions reference)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
- [Add users and assign roles in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-users)

---

## Q486 - user-administrator-wrong-tenant

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains the following users in an Azure Active Directory tenant named contoso.onmicrosoft.com:

![[475_3cb3fa87-a648-4563-8529-c7bb9ed2c7b0.png]]

| Name | Role | Scope |
|---|---|---|
| User1 | Global administrator | Azure Active Directory |
| User2 | Global administrator | Azure Active Directory |
| User3 | User administrator | Azure Active Directory |
| User4 | Owner | Azure Subscription |

User1 creates a new Azure Active Directory tenant named external.contoso.onmicrosoft.com.

You need to create new user accounts in external.contoso.onmicrosoft.com.

**Solution: You instruct User3 to create the user accounts.**

Does that meet the goal?

- **A.** Yes
- **B.** No

**B. No**

**Why:** Directory roles are scoped to a **single tenant**. User3 holds the User administrator role only in contoso.onmicrosoft.com; in the newly created external.contoso.onmicrosoft.com tenant, User3 has no directory role at all. Only User1 — who created the new tenant and is therefore its Global Administrator — can create users there. User3 cannot create accounts in a tenant where they hold no administrative role.

- **A. Yes:** would assume the User administrator role follows the user across tenants. It does not — the role's scope is the Azure Active Directory (contoso.onmicrosoft.com) where it was assigned, not the new tenant.

- [Microsoft Entra built-in roles (permissions reference)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
- [Delegate administration by administrative unit and role scope](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)

---

## Q489 - subscription-owner-no-directory-role

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription that contains the following users in an Azure Active Directory tenant named contoso.onmicrosoft.com:

![[475_3cb3fa87-a648-4563-8529-c7bb9ed2c7b0.png]]

| Name | Role | Scope |
|---|---|---|
| User1 | Global administrator | Azure Active Directory |
| User2 | Global administrator | Azure Active Directory |
| User3 | User administrator | Azure Active Directory |
| User4 | Owner | Azure Subscription |

User1 creates a new Azure Active Directory tenant named external.contoso.onmicrosoft.com.

You need to create new user accounts in external.contoso.onmicrosoft.com.

**Solution: You instruct User4 to create the user accounts.**

Does that meet the goal?

- **A.** Yes
- **B.** No

**B. No**

**Why:** Azure RBAC roles (such as subscription **Owner**) grant control over Azure **resources**, but they grant no Microsoft Entra directory privileges. To create user accounts, a user needs a directory role — Global Administrator or User Administrator — **in the target tenant**. User4 has no directory role in contoso.onmicrosoft.com and no role whatsoever in the newly created external.contoso.onmicrosoft.com tenant, so User4 cannot create users there.

- **A. Yes:** would assume subscription Owner implies directory administration. Resource-level RBAC and tenant-level directory roles are entirely separate permission systems; only User1 (the tenant creator / Global Administrator of the new tenant) meets the goal.

- [Microsoft Entra built-in roles (permissions reference)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
- [Azure RBAC built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)

---

## Q492 - m365-group-expiration-policy

You have a Microsoft 365 tenant and an Azure Active Directory (Azure AD) tenant named contoso.com.

You plan to grant three users named User1, User2, and User3 access to a temporary Microsoft SharePoint document library named Library1.

You need to create groups for the users. The solution must ensure that the groups are deleted automatically after 180 days.

Which two groups should you create? Each correct answer presents a complete solution.

- **A.** a Microsoft 365 group that uses the Assigned membership type
- **B.** a Security group that uses the Assigned membership type
- **C.** a Microsoft 365 group that uses the Dynamic User membership type
- **D.** a Security group that uses the Dynamic User membership type
- **E.** a Security group that uses the Dynamic Device membership type

**A and C.** a Microsoft 365 group with Assigned membership — and — a Microsoft 365 group with Dynamic User membership

**Why:** The Microsoft Entra **group expiration policy** (group lifecycle) can only be applied to **Microsoft 365 groups** — security groups cannot be auto-expired or auto-deleted. Membership type is irrelevant to expiration: an expiration policy set in Microsoft Entra ID applies to all Microsoft 365 groups, whether their membership is Assigned or Dynamic User, and unrenewed groups are soft-deleted after the configured lifetime (180 days). Both A and C therefore satisfy the auto-deletion requirement.

- **B.** Security groups (assigned) have no expiration policy — they are never automatically deleted.
- **D.** Security groups with dynamic user membership still cannot be expired/deleted automatically.
- **E.** Security groups with dynamic device membership cannot expire, and device-based groups are the wrong tool for granting SharePoint library access to users.

- [Set expiration for Microsoft 365 groups](https://learn.microsoft.com/en-us/entra/identity/users/groups-lifecycle)
- [Create a dynamic group and check status](https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule)

---

## Q493 - dynamic-device-group-membership

You have an Azure Active Directory tenant named Contoso.com that includes the following users:

![[319_4ecb11a4-1ea3-400c-9871-ffdb9551e2dd.png]]

| Name | Role |
|---|---|
| User1 | Cloud device administrator |
| User2 | User administrator |

Contoso.com includes the following Windows 10 devices:

![[320_0efc7516-4dac-4851-a314-e5ef017109b7.png]]

| Name | Join type |
|---|---|
| Device1 | Azure AD registered |
| Device2 | Azure AD joined |

You create the following security groups in Contoso.com:

![[321_bfcb0a52-754a-4a1c-ae0e-af37bc8c4c45.png]]

| Name | Membership type | Owner |
|---|---|---|
| Group1 | Assigned | User2 |
| Group2 | Dynamic Device | User2 |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[525_a7b1d52c-a1da-43b9-9e8d-e472c76d73b9.png]]

Hot area — three statements with Yes/No radio cells:

| Statement | Yes | No |
|---|---|---|
| User1 can add Device2 to Group1 | ☐ | ✅ |
| User2 can add Device1 to Group1 | ✅ | ☐ |
| User2 can add Device2 to Group2 | ☐ | ✅ |

**No / Yes / No.**

**Why:**
- **Box 1: No.** The Cloud device administrator role manages devices (properties, BitLocker keys, device settings), but it carries **no group-management permissions**. User1 cannot modify the membership of Group1.
- **Box 2: Yes.** User2 is both the **owner of Group1** and a **User administrator**; owners (and User administrators) can add members to their assigned groups, and Azure AD registered devices are valid group members (they have device objects in the tenant).
- **Box 3: No.** Group2 uses **Dynamic Device** membership: its members are calculated automatically from the dynamic membership rule, and manual additions of devices are not possible — regardless of ownership or admin role.

- **Box 1 = Yes:** would assume any device-focused role can administer groups. Group membership changes require the Groups/User administrator role or group ownership, which User1 does not have.
- **Box 2 = No:** would assume Azure AD registered devices can't be group members. Registered devices have device objects and can be members of security groups just like joined devices.
- **Box 3 = Yes:** would ignore that membership of a dynamic group is exclusively rule-driven; the Add member operation is unavailable and any manual assignment is rejected.

- [Microsoft Entra device identity documentation (overview)](https://learn.microsoft.com/en-us/entra/identity/devices/overview)
- [Create a dynamic group and check status](https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule)
- [Microsoft Entra built-in roles (permissions reference)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)

---

## Q494 - access-review-guest-scope

You have an Azure Active Directory (Azure AD) tenant named contoso.com that contains the users shown in the following table:

![[322_81285ff7-dacf-4483-8607-9647b362f050.png]]

| Name | Type | Member of |
|---|---|---|
| User1 | Member | Group1 |
| User2 | Guest | Group1 |
| User3 | Member | None |
| UserA | Member | Group2 |
| UserB | Guest | Group2 |

User3 is the owner of Group1. Group2 is a member of Group1.

You configure an access review named Review1 as shown in the following exhibit:

![[323_c17dc3f4-b3b3-453c-a687-1972b93c7dbc.png]]

Key Review1 settings: Users to review = **Members of a group**, Scope = **Guest users only**, Group = **Group1**, Reviewers = **Group owners**.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[526_ad3bed01-34c2-4241-94f7-951d169794d7.png]]

Hot area — three statements with Yes/No radio cells:

| Statement | Yes | No |
|---|---|---|
| User3 can perform an access review of User1 | ☐ | ✅ |
| User3 can perform an access review of UserA | ☐ | ✅ |
| User3 can perform an access review of UserB | ✅ | ☐ |

**No / No / Yes.**

**Why:** Review1 is scoped to **guest users only** within Group1, and the reviewers are the **group owners** — User3, as owner of Group1, is the reviewer.
- **User1** is a *Member*-type user, so User1 is excluded from a guest-only review → **No**.
- **UserA** is also a *Member* (via Group2), so UserA is outside the guest-only scope → **No**.
- **UserB** is a *Guest*. In a group access review, nested groups are automatically flattened, so members of Group2 (a member of Group1) appear as individual users in the review. UserB therefore lands in the guest-only scope of Group1's review and User3 can attest UserB's access → **Yes**.

- **Box 1 = Yes:** would ignore the "Guest users only" scope — members are never included in this review instance.
- **Box 2 = Yes:** same reason; UserA is a member, not a guest, so the review never surfaces UserA to User3.
- **Box 3 = No:** would assume nested group members are invisible to group access reviews. Microsoft documents that nested groups are flattened and their users appear as individuals in group reviews.

- [Create an access review of groups and applications](https://learn.microsoft.com/en-us/entra/id-governance/create-access-review)
- [What are access reviews?](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)

---

## Q503 - powershell-newazureaduser-guests

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure Active Directory (Azure AD) tenant named contoso.com.

You have a CSV file that contains the names and email addresses of 500 external users.

You need to create a guest user account in contoso.com for each of the 500 external users.

**Solution: You create a PowerShell script that runs the New-AzureADUser cmdlet for each user.**

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**

**Why:** `New-AzureADUser` creates **internal member** user objects; it does not send B2B invitations and cannot provision external users as guests. Creating guest accounts for external users requires the invitation flow — `New-AzureADMSInvitation` (Microsoft Graph invitations API) — which sends the invitation email and creates the guest account upon redemption. Looping New-AzureADUser over the CSV would create 500 member accounts, not guests.

- **A. Yes:** would assume any user-creation cmdlet can produce guest accounts. Guests are created through the B2B invitation process, not by direct user creation.

- [Bulk invite B2B collaboration users (tutorial)](https://learn.microsoft.com/en-us/entra/external-id/tutorial-bulk-invite)
- [Quickstart: Add a guest user and send an invitation](https://learn.microsoft.com/en-us/entra/external-id/b2b-quickstart-add-guest-users-portal)

---

## Q504 - bulk-create-not-guests

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure Active Directory (Azure AD) tenant named contoso.com.

You have a CSV file that contains the names and email addresses of 500 external users.

You need to create a guest user account in contoso.com for each of the 500 external users.

**Solution: From Azure AD in the Azure portal, you use the Bulk create user operation.**

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**

**Why:** The **Bulk create user** operation creates *internal member accounts* with initial passwords and sends **no invitation emails** — Microsoft's documentation states explicitly that to bulk invite external guest users you must use the **Bulk invite** operation instead. Bulk create cannot produce guest accounts, so the goal of creating 500 guest users is not met.

- **A. Yes:** would confuse "bulk create" with "bulk invite". Only the invite flow sends B2B invitations and creates guest accounts for external users.

- [Bulk create users in the Azure portal](https://learn.microsoft.com/en-us/entra/identity/users/users-bulk-add)
- [Bulk invite B2B collaboration users (tutorial)](https://learn.microsoft.com/en-us/entra/external-id/tutorial-bulk-invite)

---

## Q505 - newazureadmsinvitation-guests

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure Active Directory (Azure AD) tenant named contoso.com.

You have a CSV file that contains the names and email addresses of 500 external users.

You need to create a guest user account in contoso.com for each of the 500 external users.

**Solution: You create a PowerShell script that runs the New-AzureADMSInvitation cmdlet for each external user.**

Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**

**Why:** `New-AzureADMSInvitation` is the cmdlet that performs **Azure AD B2B invitations**: for each email address it sends an invitation and creates a **guest user** object in the tenant. Running it in a loop over the 500 CSV rows creates a pending guest account per external user, exactly meeting the goal.

- **B. No:** would be the answer only for member-account creation approaches (New-AzureADUser / Bulk create). The invitation cmdlet is precisely the supported mechanism for guest accounts.

- [Quickstart: Add a guest user and send an invitation](https://learn.microsoft.com/en-us/entra/external-id/b2b-quickstart-add-guest-users-portal)
- [Bulk invite B2B collaboration users (tutorial)](https://learn.microsoft.com/en-us/entra/external-id/tutorial-bulk-invite)

---

## Q515 - user-access-administrator-root-mg

You have 15 Azure subscriptions.

You have an Azure Active Directory (Azure AD) tenant that contains a security group named Group1.

You plan to purchase an additional Azure subscription.

You need to ensure that Group1 can manage role assignments for the existing subscriptions and the planned subscriptions.

The solution must meet the following requirements:
- Use the principle of least privilege.
- Minimize administrative effort.

What should you do?

- **A.** Assign Group1 the Owner role for the root management group.
- **B.** Assign Group1 the User Access Administrator role for the root management group.
- **C.** Create a new management group and assign Group1 the User Access Administrator role for the group.
- **D.** Create a new management group and assign Group1 the Owner role for the group.

**B.** Assign Group1 the **User Access Administrator** role for the root management group

**Why:** The **User Access Administrator** role can only manage access to Azure resources — exactly the "manage role assignments" requirement, and strictly less privilege than Owner (which also lets members create/delete/modify resources). The **root management group** automatically contains every subscription in the tenant, including the 15 existing ones and any future subscription (new subscriptions are placed under the tenant root), so a single assignment covers all present and planned subscriptions with zero ongoing administration.

- **A.** Owner on the root management group grants full resource management across the whole tenant — far more privilege than needed; violates least privilege.
- **C.** A new management group wouldn't contain the existing subscriptions unless you move all of them (and future subscriptions wouldn't inherit) — extra administrative effort and incomplete coverage.
- **D.** Same coverage problem as C, plus Owner is over-privileged.

- [What are Azure management groups?](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure built-in roles — User Access Administrator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged)

---

## Q543 - bulk-invite-guest-users

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure Active Directory (Azure AD) tenant named contoso.com.

You have a CSV file that contains the names and email addresses of 500 external users.

You need to create a guest user account in contoso.com for each of the 500 external users.

Solution: From Azure AD in the Azure portal, you use the Bulk invite users operation.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**

**Why:** The portal's *Bulk invite users* operation is the right *feature* for guests, but its CSV upload is strict: the template requires, per row, an **email address to invite** and a **redirection URL** (`inviteRedirectURL`). Tested in the portal, uploading a CSV that contains only names and email addresses fails validation ("The csv file you uploaded is not valid… missing a property required for user invite: Redirection url [inviteRedirectURL] Required"). Because the provided CSV lacks the required redirection URL column, the solution as stated does not meet the goal. (The PowerShell variants that use `New-AzureADMSInvitation` / `New-MgInvitation` are the ones that succeed with name+email data.)

- **A.** "Yes" assumes the CSV can be uploaded as-is; the bulk-invite upload rejects it because the mandatory `inviteRedirectURL` column/value is missing.

- [Bulk invite B2B collaboration users (CSV template requirements)](https://learn.microsoft.com/en-us/entra/external-id/tutorial-bulk-invite)
- [Invite B2B users in bulk (PowerShell)](https://learn.microsoft.com/en-us/entra/external-id/bulk-invite-powershell)

---

## Q545 - clone-custom-roles

You have an Azure subscription that is linked to an Azure AD tenant. The tenant contains the custom role-based access control (RBAC) roles shown in the following table.

From the Azure portal, you need to create two custom roles named Role3 and Role4. Role3 will be an Azure subscription role. Role4 will be an Azure AD role.

Which roles can you clone to create the new roles? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Role3: Role1 and built-in Azure subscription roles only. Role4: Role2 only.**

**Why:**
- **Role3 (Azure subscription / Azure RBAC role):** In the Azure portal, creating a custom subscription role can start by cloning **any existing role in that scope tree — built-in or custom**. So both Role1 (custom) and the built-in Azure subscription roles can be cloned.
- **Role4 (Azure AD / directory role):** Custom Microsoft Entra roles can only be created by duplicating an **existing custom** directory role — built-in Azure AD roles cannot be cloned (their permissions are service-managed). Therefore only Role2 can be cloned to create Role4.

- [Azure custom roles (cloning existing roles)](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Create a custom role in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/roles/custom-create)

---

## Q546 - p2-license-group

You have an Azure AD tenant named adatum.com that contains the groups shown in the following table.

Adatum.com contains the users shown in the following table.

You assign the Azure Active Directory Premium Plan 2 license to Group1 and User4.

Which users are assigned the Azure Active Directory Premium Plan 2 license?

- **A.** User4 only
- **B.** User1 and User4 only
- **C.** User1, User2, and User4 only
- **D.** User1, User2, User3, and User4

**B. User1 and User4 only**

**Why:** Group-based licensing applies to **direct members only — nested groups are not supported** ("Group-based licensing doesn't currently support nested groups; if you assign licenses to a nested group, only users in the first-level group are assigned licenses"). Group1's only direct member is User1; User2 is a direct member of Group2 and User3 of Group3 (both nested), so they receive nothing. User4 was licensed directly. Result: User1 (via Group1) and User4 (direct).

- **A.** User4 only — misses User1, who is a direct member of the licensed Group1.
- **C.** User1, User2, and User4 only — assumes nested membership flows the license down to User2, which licensing does not support.
- **D.** User1, User2, User3, and User4 — assumes nested groups propagate licenses (through Group2 and Group3), which they do not.

- [Group-based licensing (nested-group limitation)](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses)
- [Assign licenses to users by group membership in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/licensing-groups-assign)

---

## Q551 - service-endpoints-minimum

You have an Azure subscription that contains eight virtual machines and the resources shown in the following table.

You need to configure access for VNET1. The solution must meet the following requirements:

- The virtual machines connected to VNET1 must be able to communicate with the virtual machines connected to VNET2 by using the Microsoft backbone.
- The virtual machines connected to VNET1 must be able to access storage1, storage2, and Azure AD by using the Microsoft backbone.

What is the minimum number of service endpoints you should add to VNET1?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 5

**B. 2**

**Why:** Service endpoints are added **per service**, not per resource:
1. One **Microsoft.Storage** endpoint on VNET1's subnet enables backbone-routed access to *both* storage1 and storage2 (one endpoint covers all storage accounts).
2. One **Microsoft.AzureActiveDirectory** endpoint covers access to Azure AD/Microsoft Entra over the backbone.

VNet-to-VNet communication (VNET1 ↔ VNET2) travels over the Microsoft backbone through **VNet peering** — it requires no service endpoint. KeyVault1 is not named in the requirements, so no Microsoft.KeyVault endpoint is needed. Total: 1 + 1 = 2.

- **A.** 1 — misses that the requirements name two different services (Storage **and** Azure AD); a Storage endpoint does not cover Entra ID traffic.
- **C.** 3 — would add a KeyVault endpoint that no requirement asks for (and/or double-counts a Storage endpoint that already covers both accounts).
- **D.** 5 — endpoint counts follow services, not individual resources (2 storage accounts + AD + peering do not map to five endpoints).

- [Virtual network service endpoints overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)

---
