---
tags: [az-104, exam-dump]
domain: "01_Identity_and_Governance"
topic: "Azure Policy, locks and tags"
questions: 8
entries: 8
qnums: [164, 198, 200, 453, 456, 470, 495, 512]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Azure Policy, locks and tags

**8 questions** · Dump Q164–Q512 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Dump answers corrected in this note: Q200

---

## Q164 - marketplace-terms-powershell

You recently created a new Azure subscription that contains a user named Admin1.

Admin1 attempts to deploy an Azure Marketplace resource by using an Azure Resource Manager template. Admin1 deploys the template by using Azure PowerShell and receives the following error message:

> User failed validation to purchase resources. Error message: Legal terms have not been accepted for this item on this subscription. To accept legal terms, please go to the Azure portal (http://go.microsoft.com/fwlink/?LinkId=534873) and configure programmatic deployment for the Marketplace item or create it there for the first time.

You need to ensure that Admin1 can deploy the Marketplace resource successfully.

What should you do?

- **A.** From Azure PowerShell, run the Set-AzApiManagementSubscription cmdlet
- **B.** From the Azure portal, register the Microsoft.Marketplace resource provider
- **C.** From Azure PowerShell, run the Set-AzMarketplaceTerms cmdlet
- **D.** From the Azure portal, assign the Billing administrator role to Admin1

**C.** From Azure PowerShell, run the Set-AzMarketplaceTerms cmdlet
**Why:** Marketplace images/offers carry publisher **legal terms** that must be accepted once per subscription before programmatic (template/PowerShell) deployment works. `Set-AzMarketplaceTerms` (Az.MarketplaceOrdering module) accepts the terms for a given publisher/offer/SKU on the subscription, after which the template deployment succeeds.

```powershell
Get-AzMarketplaceTerms -Publisher "<publisher>" -Product "<offer>" -Name "<sku>"
Set-AzMarketplaceTerms -Publisher "<publisher>" -Product "<offer>" -Name "<sku>" -Accept
```

- **A.** `Set-AzApiManagementSubscription` configures subscriptions **inside an API Management instance** — completely unrelated to Marketplace legal terms.
- **B.** Registering a resource provider isn't the problem; the failure is the missing acceptance of legal terms (handled by the `Microsoft.MarketplaceOrdering` agreements API, not by registering `Microsoft.Marketplace`).
- **D.** The Billing administrator role manages invoices and payment methods. It neither accepts Marketplace terms nor affects template deployments.

- [Set-AzMarketplaceTerms (Az.MarketplaceOrdering module)](https://learn.microsoft.com/en-us/powershell/module/az.marketplaceordering/set-azmarketplaceterms)

---

## Q198 - sql-policy-scope-exclusion

You have an Azure policy as shown in the following exhibit:

![[462_e887fc2f-7d39-4fdd-ac07-4ff592e8009f.png]]

Exhibit details: **Scope** = Subscription 1; **Exclusions** = Subscription 1/ContosoRG1; **Policy definition** = *Not allowed resource types*; **Parameter** (Not allowed resource types) = `Microsoft.Sql/servers`.

**What is the effect of the policy?**

- **A.** You are prevented from creating Azure SQL servers anywhere in Subscription 1.
- **B.** You can create Azure SQL servers in ContosoRG1 only.
- **C.** You are prevented from creating Azure SQL Servers in ContosoRG1 only.
- **D.** You can create Azure SQL servers in any resource group within Subscription 1.

**B.** You can create Azure SQL servers in ContosoRG1 only.
**Why:** The *Not allowed resource types* policy with parameter `Microsoft.Sql/servers` applies a **deny** effect at the **subscription scope** — so creating Azure SQL servers is blocked anywhere in Subscription 1. However, **ContosoRG1 is excluded** from the assignment, meaning the policy is not evaluated there and SQL server creation is allowed **only** in that resource group.

- **A.** ContosoRG1 is excluded from the assignment, so SQL servers *can* still be created there.
- **C.** The exclusion flips the restriction, not the denial: the denial applies everywhere **except** ContosoRG1.
- **D.** Every other resource group inside Subscription 1 is covered by the deny effect.

- [Azure Policy effects (deny)](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)
- [Tutorial: disallow resource types with Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/tutorials/disallowed-resources)

---

## Q200 - disallowed-resource-types

You have an Azure subscription that contains the resources shown in the following table:

![[101_7d4aa83e-6ac9-4cc9-91af-8635902ded23.png]]

| Name | Type | Resource group |
| --- | --- | --- |
| VNET1 | Virtual network | RG1 |
| VNET2 | Virtual network | RG2 |
| VM1 | Virtual machine | RG2 |

The status of VM1 is **Running**.

You assign an Azure policy as shown in the exhibit:

![[102_cc62c61b-48ee-4831-bf39-99d8b5345c9d.png]]

Exhibit details — *Assign Policy*: **Scope** = Azure Pass/RG2; **Policy definition** = *Not allowed resource types*; **Parameter** (Not allowed resource types) = 3 selected: `Microsoft.ClassicNetwork/virtualNetworks`, `Microsoft.Network/virtualNetworks`, `Microsoft.Compute/virtualMachines`.

For each of the following statements, select **Yes** if the statement is true. Otherwise, select **No**.

![[103_d1b2dd86-21a6-4167-a045-be4e384c21f9.png]]

The answer area shows three statement rows, each with a Yes and a No radio-button column (left column = Yes, right column = No).

> ⚠️ **Corrected answer** — the dump's region data marks **all six** Yes/No cells (an impossible answer set), so the dump provides no usable key here. The cells below are determined from Azure Policy behavior. Note that several circulated answer keys (e.g., Exam Topics' suggested answer) mark row 2 as *Yes*; that is technically incorrect — see the per-cell reasoning.



- [Azure Policy effects (deny — evaluated on create and update requests)](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)
- [Determine policy compliance (when evaluation runs)](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data)
- [Tutorial: disallow resource types with Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/tutorials/disallowed-resources)

---

## Q453 - policy-not-allowed-types

You have an Azure subscription that contains the resources shown in the following table:

| Name | Type | Resource group |
|------|------|----------------|
| VNET1 | Virtual network | RG1 |
| VM1 | Virtual machine | RG1 |

![[305_d4bba116-30b5-460f-ba76-f6abd2d9c438.png]]

The **Not allowed resource types** Azure policy that has policy enforcement enabled is assigned to RG1 and uses the following parameters:
- Microsoft.Network/virtualNetworks
- Microsoft.Compute/virtualMachines

In RG1, you need to create a new virtual machine named VM2, and then connect VM2 to VNET1.
What should you do first?

- **A.** Remove Microsoft.Compute/virtualMachines from the policy.
- **B.** Create an Azure Resource Manager template.
- **C.** Add a subnet to VNET1.
- **D.** Remove Microsoft.Network/virtualNetworks from the policy.

**A.** Remove Microsoft.Compute/virtualMachines from the policy.
**Why:** The **Not allowed resource types** built-in policy uses the **Deny** effect, so the portal/API blocks creating any listed resource type in RG1 — including VM2 (Microsoft.Compute/virtualMachines). Before anything else you must remove the virtualMachines type from the policy parameters so VM creation is allowed. Connecting VM2 to the already-existing VNET1 does not create a new virtual network, so the virtualNetworks entry does not block the second requirement.

- **B.** An ARM template cannot override an enforced Deny policy — the deployment is still blocked by policy.
- **C.** Adding a subnet doesn't address the denial of the VM resource type (and the subnet creation may itself be evaluated against policy).
- **D.** Removing virtualNetworks from the policy only matters if you were creating a new VNet; VNET1 already exists, so this doesn't unblock creating VM2.

- [Azure Policy definition structure (Deny effect, Not allowed resource types)](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure)
- [Understand Azure Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)

---

## Q456 - policy-append-tag-scope

You have an Azure subscription named Sub1 that contains the Azure resources shown in the following table.

| Name | Type |
|------|------|
| RG1 | Resource group |
| storage1 | Storage account |
| VNET1 | Virtual network |

![[307_a8e48d56-c29a-47ce-a18a-51e13f09608e.png]]

You assign an Azure policy that has the following settings:
- Scope: Sub1
- Exclusions: Sub1/RG1/VNET1
- Policy definition: Append a tag and its value to resources
- Policy enforcement: Enabled
- Tag name: Tag4
- Tag value: value4

You assign tags to the resources as shown in the following table.

| Resource | Tag |
|----------|-----|
| Sub1 | Tag1:subscription |
| RG1 | Tag2:IT |
| storage1 | Tag3:value1 |
| VNET1 | Tag3:value2 |

![[308_e2a48caf-ae86-4533-9b82-ac3548f04cf9.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[514_f8e0102b-e8a6-4b27-9ed5-f3df045454fa.png]]

The answer area shows three statements with Yes/No radio buttons (the exhibit's regions mark the Yes and No cells for each row):

| # | Statement | Yes | No |
|---|-----------|-----|----|
| 1 | RG1 has the Tag2:IT tag assigned only | | ✅ |
| 2 | Storage1 has the Tag1:subscription, Tag2:IT, Tag3:value1, and Tag4:value4 tags assigned. | | ✅ |
| 3 | VNET1 has the Tag2:IT and Tag3:value2 tags assigned only | | ✅ |

**Statement 1: No. Statement 2: No. Statement 3: No.**
**Why:**
- **Box 1: No** — The Append policy's scope is Sub1, which includes RG1, so the policy **appends Tag4:value4 to RG1**. RG1 ends up with Tag2:IT *and* Tag4:value4 — not Tag2 only.
- **Box 2: No** — Tags applied to a subscription or resource group are **not inherited** by the resources, so Storage1 never gets Tag1:subscription or Tag2:IT. Storage1 keeps its Tag3:value1 and the policy appends Tag4:value4 — two tags, not four.
- **Box 3: No** — VNET1 is **excluded** from the policy, so Tag4 is not appended. Tags are not inherited, so VNET1 has only its own Tag3:value2 — the claim that it also has Tag2:IT is false.

- **Statement 1: Yes** — ignores that the Append policy also tags the resource group itself (Microsoft.Resources/subscriptions/resourceGroups is a policy-applicable resource).
- **Statement 2: Yes** — assumes tags flow down from Sub1/RG1 to the resource; inheritance does not happen by default.
- **Statement 3: Yes** — assumes inheritance of Tag2 from RG1 and misreads the exclusion; the exclusion prevents Tag4, and nothing gives VNET1 Tag2.

- [Use tags to organize your Azure resources (no inheritance)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
- [Understand Azure Policy effects — Append](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)

---

## Q470 - initiative-definitions-roles

You need to ensure that **User1 can create initiative definitions**, and **User4 can assign initiatives to RG2**. The solution must meet the technical requirements.
Which role should you assign to each user? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[518_bfeeccd3-31e0-473d-b8b3-7fe2ab418ec0.png]]

The answer area contains two drop-downs (the exhibit's regions mark the four option rows under each drop-down):

**Box 1 — User1 (create initiative definitions):**

| # | Option | Correct? |
|---|--------|----------|
| 1 | Contributor for RG1 | |
| 2 | Contributor for Sub1 | |
| 3 | Security Admin for RG1 | |
| 4 | **Resource Policy Contributor for Sub1** | ✅ |

**Box 2 — User4 (assign initiatives to RG2):**

| # | Option | Correct? |
|---|--------|----------|
| 1 | Contributor for RG2 | |
| 2 | Contributor for Sub1 | |
| 3 | Security Admin for Sub1 | |
| 4 | **Resource Policy Contributor for RG2** | ✅ |

**User1: Resource Policy Contributor for Sub1. User4: Resource Policy Contributor for RG2.**
**Why:** Creating **initiative (policy set) definitions** requires `Microsoft.Authorization/policySetDefinitions/write`, which the **Resource Policy Contributor** role grants — initiative definitions live at the subscription (or management group) level, so the role is assigned at Sub1. Assigning initiatives requires `Microsoft.Authorization/policyAssignments/write`, also granted by Resource Policy Contributor, scoped to RG2 for User4. This is also the least-privileged combination: per Microsoft, the plain **Contributor** role is explicitly denied `Microsoft.Authorization/*/Write`, so it can neither create definitions nor create assignments.

- **Contributor for RG1 / Contributor for Sub1** — Contributor's NotActions include `Microsoft.Authorization/*/Write`, so policy definitions/assignments cannot be created; it's also over-privileged if it did work.
- **Security Admin for RG1 / Security Admin for Sub1** — that role manages Microsoft Defender for Cloud security policies and alerts only; it grants no Azure Policy definition/assignment rights.
- **User4: Contributor for RG2 / Contributor for Sub1** — same Contributor limitation: no ability to create policy assignments despite owning other resources in the RG.

- [Azure RBAC permissions in Azure Policy (Resource Policy Contributor)](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Azure built-in roles — Resource Policy Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)

---

## Q495 - policy-tags-vnet1-vnet2

You have an Azure subscription that contains the resources shown in the following table:

![[324_04902383-f94c-4c87-80bb-d47444ce00e3.png]]

| Name | Type | Resource group | Tag |
|---|---|---|---|
| RG6 | Resource group | Not applicable | None |
| VNET1 | Virtual network | RG6 | Department: D1 |

You assign a policy to RG6 as shown in the following table:

![[325_749556ff-5ca3-4a0f-8122-afec743d8b04.png]]

| Section | Setting | Value |
|---|---|---|
| Scope | Scope | Subscription1/RG6 |
| | Exclusions | None |
| Basics | Policy definition | Apply tag and its default value |
| | Assignment name | Apply tag and its default value |
| Parameters | Tag name | Label |
| | Tag value | Value1 |

To RG6, you apply the tag: `RGroup: RG6`.

You deploy a virtual network named VNET2 to RG6.

Which tags apply to VNET1 and VNET2? To answer, select the appropriate options in the answer area.

![[326_1c18ade0-ae24-497d-90a9-31436a1f6a53.png]]

Two drop-down menus (answer area):

**VNET1:**
- None
- Department: D1 only ✅
- Department: D1, and RGroup: RG6 only
- Department: D1, and Label: Value1 only
- Department: D1, RGroup: RG6, and Label: Value1

**VNET2:**
- None
- RGroup: RG6 only
- Label: Value1 only ✅
- RGroup: RG6, and Label: Value1

**VNET1: Department: D1 only — VNET2: Label: Value1 only.**

**Why:** Append/Modify tag policies act on resources at creation or update — an existing resource like VNET1 is only marked non-compliant and requires a remediation task to change, so VNET1 keeps just `Department: D1`. When VNET2 is deployed into RG6 after the assignment, the policy adds the missing tag `Label: Value1`. Tagging the resource group with `RGroup: RG6` never propagates: **resources do not inherit tags from their resource group**, so no answer containing RGroup is correct for either VNet.

> ⚠️ Note: some dump variants key VNET1 as "Department: D1, and Label: Value1 only". That contradicts documented policy behavior — modify/append do not change already-existing resources unless a remediation task runs (none is described in the question). ExamTopics lab testing reproduces "Department: D1 only".

- **VNET1 = None:** ignores the tag VNET1 already has (Department: D1).
- **VNET1 with "RGroup: RG6":** assumes resource-group tags are inherited — they are not.
- **VNET1 with "Label: Value1":** assumes the policy retroactively tags resources that pre-date the assignment — it doesn't without remediation.
- **VNET2 = None / "RGroup: RG6" / "RGroup + Label":** None ignores the tag policy; any RGroup inclusion assumes non-existent tag inheritance from RG6.

- [Assign policy definitions for tag compliance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-policies)
- [Azure Policy modify effect (existing resources are not changed)](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-modify)
- [Use tags to organize your Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

---

## Q512 - policy-assignment-exclusion-scopes

You have an Azure subscription that contains the hierarchy shown in the following exhibit.

![[331_3fe7ad21-c9a8-409d-990b-6061c1ac54ee.png]]

Hierarchy: **Tenant Root Group → ManagementGroup1 → Subscription1 → RG1 → VM1**

You create an Azure Policy definition named Policy1.

To which Azure resources can you assign Policy1 and which Azure resources can you specify as exclusions from Policy1? To answer, select the appropriate options in the answer area.

![[537_ea698b96-8f01-48f5-8c99-67d7b49df250.png]]

Two drop-down menus (answer area):

**You can assign Policy1 to:**
- Subscription1 and RG1 only
- ManagementGroup1 and Subscription1 only
- Tenant Root Group, ManagementGroup1, and Subscription1 only
- Tenant Root Group, ManagementGroup1, Subscription1, and RG1 only
- Tenant Root Group, ManagementGroup1, Subscription1, RG1, and VM1 ✅

**You can exclude Policy1 from:**
- VM1 only
- RG1 and VM1 only
- Subscription1, RG1, and VM1 only
- ManagementGroup1, Subscription1, RG1, and VM1 only ✅
- Tenant Root Group, ManagementGroup1, Subscription1, RG1, and VM1

**Assign: Tenant Root Group, ManagementGroup1, Subscription1, RG1, and VM1 — Exclude: ManagementGroup1, Subscription1, RG1, and VM1 only.**

**Why:** Azure Policy assignments can be made to **management groups (including the tenant root group), subscriptions, resource groups, and individual resources** — Microsoft's overview lists all four scopes explicitly. Exclusions (`notScopes`) must be **subscopes of the assignment**, so every child scope can be excluded: ManagementGroup1, Subscription1, RG1, and VM1. The **Tenant Root Group can never be an exclusion**, because there is no scope above it that could host the assignment (when assigned at tenant root, the root is the assignment scope itself, not an excludable subscope).

- **Assign options excluding VM1 or the tenant root group:** understate the supported scopes — both the tenant root group (a management group) and individual resources (e.g., a VM, via the resource's Policies blade or CLI) are valid assignment targets.
- **Exclude = "Tenant Root Group, ...":** impossible — the tenant root group is the top of the hierarchy and can never be an excludable subscope of any assignment.
- **Exclude = "Subscription1, RG1, and VM1 only" / "RG1 and VM1 only" / "VM1 only":** all understate exclusions — child management groups and subscriptions below the assignment scope are fully excludable.

- [Overview of Azure Policy (assignment scopes)](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Scope in Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/scope)
- [Azure Policy assignment structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/assignment-structure)

---
