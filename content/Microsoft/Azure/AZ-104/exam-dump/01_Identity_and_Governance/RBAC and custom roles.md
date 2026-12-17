---
tags: [az-104, exam-dump]
domain: "01_Identity_and_Governance"
topic: "RBAC and custom roles"
questions: 20
entries: 12
qnums: [4, 235, 274, 321, 334, 402, 429, 509, 516, 523, 530, 587]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# RBAC and custom roles

**12 questions** · Dump Q4–Q587 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q004 - User Access Administrator VNet1

You have an Azure subscription named Subscription1 that contains a virtual network named VNet1. VNet1 is in a resource group named RG1.
Subscription1 has a user named User1. User1 has the following roles:
- Reader
- Security Admin
- Security Reader
You need to ensure that User1 can assign the Reader role for VNet1 to other users.
What should you do?

- **A.** Remove User1 from the Security Reader role for Subscription1. Assign User1 the Contributor role for RG1.
- **B.** Assign User1 the User Access Administrator role for VNet1.
- **C.** Remove User1 from the Security Reader and Reader roles for Subscription1.
- **D.** Assign User1 the Contributor role for VNet1.

**B.** Assign User1 the User Access Administrator role for VNet1.
**Why:** Granting RBAC roles to other users requires a role that includes `Microsoft.Authorization/roleAssignments/write` — i.e., **Owner** or **User Access Administrator**. Assigning **User Access Administrator at the VNet1 scope** gives User1 exactly the delegation right needed (and nothing broader than the other options). Reader, Security Admin, and Security Reader are read-only for resource data and do not allow role assignment.

- **A.** Contributor (even at RG1 or VNet1 scope) can manage resources but explicitly **cannot** manage access — it lacks `Microsoft.Authorization/roleAssignments/write`. Removing Security Reader is irrelevant.
- **C.** Removing roles reduces what User1 can do; it never adds the ability to assign roles.
- **D.** Same issue as A: Contributor cannot delegate/assign roles.

> [!info]- Also appears as **Q10** with reordered options — its marked answer **B** = "Assign User1 the Access Administrator role for VNet1.".

> [!info]- Also appears as **Q51** with reordered options — its marked answer **C** = "Assign User1 the Owner role for VNet1.".

> [!info]- Also appears as **Q61** with reordered options — its marked answer **C** = same option.

> [!info]- Also appears as **Q62** with reordered options — its marked answer **D** = same option.

> [!info]- Also appears as **Q421** with reordered options — its marked answer **B** = same option.

> [!info]- Also appears as **Q480** with reordered options — its marked answer **B** = "Assign User1 the Owner role for VNet1.".

> [!info]- Also appears as **Q593** with reordered options — its marked answer **C** = "Assign User1 the Owner role for VNet1.".

> [!info]- Also appears as **Q605** with reordered options — its marked answer **B** = "Assign User1 the Owner role for VNet1.".

- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview

---

## Q235 - rbac-least-privilege-contributor

You have an Azure subscription that contains a user named User1.

You need to ensure that User1 can deploy virtual machines and manage virtual networks. The solution must use the principle of least privilege.

Which role-based access control (RBAC) role should you assign to User1?

- **A.** Owner
- **B.** Virtual Machine Contributor
- **C.** Contributor
- **D.** Virtual Machine Administrator Login

**C.** Contributor

**Why:** The requirement spans two resource families: deploying VMs (which involves creating NICs, disks, and IP addresses) and **managing virtual networks**. *Virtual Machine Contributor* only covers Microsoft.Compute — it cannot create or manage Microsoft.Network resources like VNets — so it is insufficient. **Contributor** grants full management of all resource types (VMs, VNets, NICs, disks) without permission to manage access (no role assignments), making it the least-privilege built-in role that satisfies both requirements.

- **A.** Owner — can manage everything **including role assignments**; that excess privilege violates least privilege when access management isn't required.
- **B.** Virtual Machine Contributor — covers VM operations but **cannot manage virtual networks** (no Microsoft.Network write permissions); goal not met.
- **D.** Virtual Machine Administrator Login — only grants SSH/RDP **login** rights to VMs; no ability to deploy VMs or manage networks.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles

---

## Q274 - custom-rbac-role

You have an Azure subscription named Subscription1 that has a subscription ID of c276fc76-9cd4-44c9-99a7-4fd71546436e.
You need to create a custom RBAC role named CR1 that meets the following requirements:
- Can be assigned only to the resource groups in Subscription1
- Prevents the management of the access permissions for the resource groups
- Allows the viewing, creating, modifying, and deleting of resources within the resource groups
What should you specify in the assignable scopes and the permission elements of the definition of CR1? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[178_957b2981-149a-4921-bdde-80b715ed4778.png]]

**"assignableScopes" options:**

| Option | Correct |
| --- | --- |
| "/" | ❌ |
| "/subscriptions/c276fc76-9cd4-44c9-99a7-4fd71546436e" | ❌ |
| **"/subscriptions/c276fc76-9cd4-44c9-99a7-4fd71546436e/resourceGroups"** | ✅ |

**"notActions" options:**

| Option | Correct |
| --- | --- |
| **"Microsoft.Authorization/*"** | ✅ |
| "Microsoft.Resources/*" | ❌ |
| "Microsoft.Security/*" | ❌ |

**assignableScopes: "/subscriptions/c276fc76-9cd4-44c9-99a7-4fd71546436e/resourceGroups". notActions: "Microsoft.Authorization/*".**
**Why:** Setting assignableScopes to the subscription's **resourceGroups path** restricts CR1 so it can only be assigned at **resource-group scopes within Subscription1** (not at subscription, management-group, or individual-resource scope). With `"actions": ["*"]` the role covers all management operations — including access management. Adding **"Microsoft.Authorization/*"** to `notActions` removes exactly those **access-permission management** actions (role assignments, role definitions) while still allowing viewing, creating, modifying, and deleting of resources.

- **assignableScopes "/"**: makes the role assignable at *every* scope in the tenant — far too broad.
- **assignableScopes "/subscriptions/…":** allows the role to be assigned at the subscription scope too, violating "assigned only to the resource groups".
- **notActions "Microsoft.Resources/*":** that namespace covers deployments, resource groups management, subscriptions listing — blocking it would break resource-group/deployment operations, not access management.
- **notActions "Microsoft.Security/*":** governs Security Center/security policies, not access permissions.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions

---

## Q321 - admin1-requirement-subscription-iam

You need to meet the user requirement for Admin1.
What should you do?

> **Note:** This item is part of a question series; the preceding scenario text (which states the exact requirement for Admin1) is not included in this dump export. The widely-accepted requirement in this item is that Admin1 must be able to grant/assign other users access to the subscription.

- **A.** From the Azure Active Directory blade, modify the Groups
- **B.** From the Azure Active Directory blade, modify the Properties
- **C.** From the Subscriptions blade, select the subscription, and then modify the Access control (IAM) settings
- **D.** From the Subscriptions blade, select the subscription, and then modify the Properties

**C.** From the Subscriptions blade, select the subscription, and then modify the Access control (IAM) settings
**Why:** Access to Azure resources (users, groups, service principals, managed identities) is managed with Azure RBAC, and role assignments are created in the **Access control (IAM)** blade of the scope in question — here, the subscription. The Azure Active Directory blades only manage directory objects (groups, users) and tenant-level settings, not Azure resource access. The subscription's Properties blade only shows/changes subscription-level attributes (e.g., name, status), not permissions.

- **A.** The Azure AD **Groups** blade manages group membership and group settings (e.g., dynamic membership) — it does not grant roles on the subscription.
- **B.** The Azure AD **Properties** blade contains tenant-level settings (e.g., "Access management for Azure resources" elevation toggle, name, contact info); it is not how you assign RBAC roles to users on a subscription.
- **D.** The subscription **Properties** blade shows subscription metadata (name, status, offer/ID); permissions cannot be changed there.

- [Assign Azure roles using the Azure portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal)
- [What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

---

## Q334 - policy-tenant-root-mg

You have an Azure subscription linked to an Azure Active Directory tenant. The tenant includes a user account named User1.
You need to ensure that User1 can assign a policy to the tenant root management group.
What should you do?

- **A.** Assign the Owner role for the Azure Subscription to User1, and then modify the default conditional access policies.
- **B.** Assign the Owner role for the Azure subscription to User1, and then instruct User1 to configure access management for Azure resources.
- **C.** Assign the Global administrator role to User1, and then instruct User1 to configure access management for Azure resources.
- **D.** Create a new management group and delegate User1 as the owner of the new management group.

**C.** Assign the Global administrator role to User1, and then instruct User1 to configure access management for Azure resources.
**Why:** To assign a policy at the **tenant root management group** scope, the user needs write access at that scope — by default nobody has Azure RBAC access to the root group. The only supported path is **elevation**: a **Global administrator** enables *Access management for Azure resources* in the tenant, which grants the user the **User Access Administrator** role at the tenant root scope; from there the user can assign policies (and roles) at the root management group. Subscription Owner or a child management group never reaches the tenant root scope.

- **A.** Owner on a subscription covers only that subscription's scope, and conditional access policies are sign-in controls in Entra ID — unrelated to Azure Policy assignments at the management group.
- **B.** Subscription Owner cannot elevate access — *Access management for Azure resources* (elevation) is only available to Global administrators; a subscription-scoped role never reaches the tenant root.
- **D.** A new management group you create sits **below** the tenant root; owning it grants no permissions on the tenant root group itself, and policy must be assigned at the root.

- [Elevate access to manage all Azure subscriptions and management groups](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [What are Azure management groups?](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)

---

## Q402 - role1-custom-role-command

You need to implement Role1.
Which command should you run before you create Role1? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[285_94210199-ef36-41eb-862c-305a7c8d5152.png]]

**Box 1: Get-AzRoleDefinition  |  Box 2: ConvertTo-Json**

The full command: `Get-AzRoleDefinition -Name "Reader" | ConvertTo-Json`

**Why:** To create a custom role (Role1), the standard workflow is to start from an existing built-in role as a template. `Get-AzRoleDefinition -Name "Reader"` retrieves the Reader role definition object, and piping it to `ConvertTo-Json` produces the JSON you then edit (Name, Actions, NotActions, AssignableScopes) and feed to `New-AzRoleDefinition` to create Role1. This is the documented procedure for creating a custom role from a copy of an existing role.

- **Find-RoleCapability** — a PowerShell (JEA) cmdlet for role capabilities files; it is not an Azure RBAC cmdlet.
- **Get-AzureADDirectoryRole** — returns *Microsoft Entra directory (admin) roles* (e.g., Global Administrator), not Azure resource role definitions.
- **Get-AzResourceProvider** — lists resource providers/operations for the subscription; it cannot produce a role definition.
- **ConvertFrom-Json** — converts JSON *into* objects; the pipeline here needs to *produce* JSON, not parse it.
- **ConvertFromString / ConvertTo-Xml** — ConvertFromString is not a standard cmdlet for this purpose, and XML is not the format used by role definition templates.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/tutorial-custom-role-powershell

---

## Q429 - vnet-rbac-configurations

You have an Azure subscription named Subscription1 that contains a virtual network VNet1.
You add the users in the following table.

| User | Role |
|---|---|
| User1 | Owner |
| User2 | Security Admin |
| User3 | Network Contributor |

![[503_92558a92-3ecd-467c-a832-ab29f95d424a.png]]

Which user can perform each configuration? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[495_13395c6c-8553-4e0f-806e-bb351efb6d4f.png]]

**Add a subnet to VNet1: User1 and User3 only  |  Assign a user the Reader role to VNet1: User1 only**
**Why:**
- **Adding a subnet** requires `Microsoft.Network/virtualNetworks/subnets/write`. The **Network Contributor** role (User3) includes all `Microsoft.Network/*` actions, and **Owner** (User1) includes every action. **Security Admin** (User2) is scoped to Microsoft Security (Security Center) operations and includes no `Microsoft.Network` permissions.
- **Assigning the Reader role** requires `Microsoft.Authorization/roleAssignments/write`, granted by **Owner** or **User Access Administrator**. Of the three users, only **User1 (Owner)** has it — Network Contributor and Security Admin do not include `Microsoft.Authorization/roleAssignments/write`.

- **User2 for either task** — Security Admin can view/edit security policies and alerts in Security Center only; it grants neither network write access nor role-assignment rights.
- **User3 for role assignment** — Network Contributor has no `Microsoft.Authorization/roleAssignments/write`.
- **Answers excluding User1 from subnet creation** — Owner implicitly permits all actions, including subnets.

- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
- https://learn.microsoft.com/en-us/azure/role-based-access-control/resource-provider-operations

---

## Q509 - custom-role-dataactions-scopes

You configure the custom role shown in the following exhibit.

![[330_5ed1b0fd-0924-473f-bb5b-f072a80fe658.png]]

Exhibit summary — role1 (custom, `roleType: Custom`, `assignableScopes: ["/subscriptions/3d6209d5-c714-4440-9556-d6342086c2d7/"]`) with `actions` including `Microsoft.Authorization/*/read`, `Microsoft.Compute/virtualMachines/*`, `Microsoft.Compute/virtualMachineScaleSets/*`, network read/join actions, `Microsoft.Support/*`; `notActions: []`, `dataActions: []`, `notDataActions: []`.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

![[529_e687b77d-139a-4a30-9f54-26c0becc2220.png]]

Two drop-down menus (answer area), each with the same six choices:

- actions
- roletype
- notActions
- dataActions ✅ (Box 1)
- notDataActions
- assignableScopes ✅ (Box 2)

**Statement 1:** To ensure that users can sign in to virtual machines that are assigned role1, modify the **dataActions** section.
**Statement 2:** To ensure that role1 can be assigned only to a resource group named RG1, modify the **assignableScopes** section.

**Box 1: dataActions — Box 2: assignableScopes.**

**Why:**
- **Box 1:** Signing in to a VM (Kerberos/RDP with Entra credentials) is a **data-plane** operation controlled by data actions such as `Microsoft.Compute/virtualMachines/login/action` and `loginAsAdmin/action`. role1's `dataActions` array is empty, so users cannot sign in via Azure RBAC; adding those data actions to the `dataActions` section enables VM sign-in.
- **Box 2:** Which scopes a role can be assigned to is defined solely by **`assignableScopes`**. To restrict role1 to a single resource group, change its assignable scope from the subscription path to `/subscriptions/<sub>/resourceGroups/RG1`.

- **actions / notActions:** control management-plane provider operations (ARM), not VM sign-in; they have no effect on who can log in to the OS.
- **roletype:** only states whether the role is built-in or custom ("CustomRole") — it governs nothing about sign-in or scope.
- **notDataActions:** subtracts *denied* data actions from the role; with an empty dataActions list, populating notDataActions still grants nothing.
- **assignableScopes (Box 1) / dataActions (Box 2):** swapped — scope restriction is not a permissions concern, and sign-in is not a scope concern.

- [Azure custom roles — understand role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Sign in to a Linux VM using Microsoft Entra ID and RBAC](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-linux)

---

## Q516 - custom-role-assignable-scopes

You have two Azure subscriptions named Sub1 and Sub2.

An administrator creates a custom role that has an assignable scope to a resource group named RG1 in Sub1.

You need to ensure that you can apply the custom role to any resource group in Sub1 and Sub2. The solution must minimize administrative effort.

What should you do?

- **A.** Select the custom role and add Sub1 and Sub2 to the assignable scopes. Remove RG1 from the assignable scopes. ✅
- **B.** Create a new custom role for Sub1. Create a new custom role for Sub2. Remove the role from RG1.
- **C.** Create a new custom role for Sub1 and add Sub2 to the assignable scopes. Remove the role from RG1.
- **D.** Select the custom role and add Sub1 to the assignable scopes. Remove RG1 from the assignable scopes. Create a new custom role for Sub2.

**A.** Select the custom role and add Sub1 and Sub2 to the assignable scopes. Remove RG1 from the assignable scopes.

**Why:** A custom role definition is editable — `assignableScopes` can be updated in place (portal, ARM template, or `Set-AzRoleDefinition`). Changing the scope from the RG1 path to the two subscription paths (`/subscriptions/<Sub1>` and `/subscriptions/<Sub2>`) makes the role assignable to any resource group in both subscriptions. This is a single edit on one role definition — minimal administrative effort.

- **B.** Duplicating the role into two new custom roles means two definitions to maintain forever — maximum effort and drift risk.
- **C.** A "new custom role for Sub1" that also includes Sub2 is contradictory (the new role can't span both without the same assignableScopes edit) and still discards the existing role.
- **D.** Creating an additional role for Sub2 doubles maintenance; the single existing role can simply cover both subscriptions.

- [Create or update Azure custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Azure role definitions — assignableScopes](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)

---

## Q523 - custom-rbac-role-statements

You have the following custom role-based access control (RBAC) role.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Row 1: No. Row 2: Yes. Row 3: Yes.**

**Why:**
- **Box 1: No** — Assigning roles requires the action `Microsoft.Authorization/roleAssignments/write`. Role1's `notActions` list contains `Microsoft.Authorization/*/Write` (and `*/Delete`), which strips every write/delete operation in the Microsoft.Authorization namespace; the role only grants `Microsoft.Authorization/*/read`.
- **Box 2: Yes** — Actions include `Microsoft.Compute/virtualMachines/*` (create, update, delete VMs) plus `Microsoft.Resources/deployments/*`, so assigned users can deploy new virtual machines.
- **Box 3: Yes** — Setting a static private IP requires `Microsoft.Network/networkInterfaces/write` (+ subnet join); actions include `Microsoft.Network/networkinterfaces/*`, which covers NIC updates.

- [Azure custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Understand Azure role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)

---

## Q530 - role-assignment-inheritance

You have the role assignment file shown in the following exhibit.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

NOTE: Each correct selection is worth one point.

**Box 1: User1 and User3 are. Box 2: User1 and User4.**

**Why:**
- **Box 1:** User3 is assigned Owner **directly at VM1's resource scope**. User1 is assigned Owner at the **subscription scope**, and role assignments are inherited by all child scopes — so User1 effectively holds Owner for VM1 as well. User2's Owner assignment is at RG2 (doesn't cover VM1 in RG1) and User4 holds Contributor at RG1, not Owner.
- **Box 2:** Creating a VM in RG1 requires management-plane rights over RG1: User1 (Owner at subscription scope, inherited down to RG1) and User4 (Contributor at RG1) qualify. User2 (Owner only at RG2) and User3 (Owner only at VM1's resource scope — a resource-scope assignment cannot create new resources in the parent RG) do not.

- [Understand scope for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)
- [Azure built-in roles for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)

---

## Q587 - group-nesting-rbac-roles

You have an Azure subscription that contains the users shown in the following table.

![[373_6c0b0894-c80d-46d7-9f1a-d789f98700d9.png]]

| Name | Member of |
|---|---|
| User1 | Group1 |
| User2 | Group2 |
| User3 | Group3 |

The groups are configured as shown in the following table.

![[374_0b504cd4-700a-43b4-9ebe-2d4ac66b97a4.png]]

| Name | Type | Azure AD roles can be assigned to the group |
|---|---|---|
| Group1 | Security | Yes |
| Group2 | Security | Yes |
| Group3 | Microsoft 365 | Yes |

You have a resource group named RG1 as shown in the following exhibit.

![[573_09be4ae3-3424-4d5d-a599-47ec46ba3752.png]]

RG1 Access control (IAM) facts: **Group1 → Role: Owner, Scope: This resource**.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**No, No, Yes.**
**Why:**
- **Statement 1: No.** All three groups have *"Azure AD roles can be assigned to the group" = Yes*, i.e., they are **role-assignable groups**. Microsoft Entra ID does not support adding groups as members of role-assignable groups ("Nesting is currently not supported for groups that can be assigned to a role"), so Group2 cannot be nested into Group1.
- **Statement 2: No.** Nesting a **Microsoft 365 group** into a security group is not supported at all ("We currently don't support adding Microsoft 365 groups to Security groups"), and Group1 is also role-assignable — doubly impossible.
- **Statement 3: Yes.** For **Azure RBAC** role assignments, a Microsoft 365 group is a valid security principal: assigning Owner on RG1 to Group3 grants every member, including User3, the Owner role. (The "Azure AD roles can be assigned" flag concerns *directory* roles, not Azure resource roles.)

- **Statement 1 "Yes"** — nesting normally propagates RBAC roles to transitive members, but role-assignable groups cannot contain other groups, so this path is blocked.
- **Statement 2 "Yes"** — M365 groups can't be nested into security groups, regardless of RBAC transitivity.
- **Statement 3 "No"** — M365 groups *can* receive Azure RBAC role assignments (they only can't for Entra directory roles).

- https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept
- https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups
- https://learn.microsoft.com/en-us/azure/role-based-access-control/overview

---
