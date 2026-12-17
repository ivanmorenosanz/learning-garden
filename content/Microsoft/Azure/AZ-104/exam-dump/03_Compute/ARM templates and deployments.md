---
tags: [az-104, exam-dump]
domain: "03_Compute"
topic: "ARM templates and deployments"
questions: 26
entries: 26
qnums: [15, 57, 58, 74, 93, 96, 149, 154, 159, 160, 169, 188, 190, 222, 224, 225, 246, 264, 289, 382, 448, 467, 500, 557, 568, 583]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# ARM templates and deployments

**26 questions** · Dump Q15–Q583 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q015 - ARM template dependsOn imageReference

You have an Azure subscription.
You need to deploy a virtual machine by using an Azure Resource Manager (ARM) template.
How should you complete the template? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[389_30591091-9356-43ee-bf66-30eeb8217c97.png]]

**Dropdown 1: resourceId.** **Dropdown 2: ImageReference.**
**Why:** In `dependsOn` you reference a resource by its identifier with the `resourceId()` function — e.g. `[resourceId('Microsoft.Network/networkInterfaces/', 'VM1')]` — so the VM waits for its NIC to exist. (Using `reference()` inside `dependsOn` is not valid — it returns a runtime object, not an ID.) For a **platform image**, `storageProfile` uses the `imageReference` object, which carries `publisher`, `offer`, `sku`, and `version` — exactly the elements shown in the snippet.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-syntax
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions
- https://learn.microsoft.com/en-us/azure/templates/microsoft.compute/virtualmachines

---

## Q057 - arm template resource groups

You have an Azure subscription that contains the resource groups shown in the following table.

![[434_9ca703df-70ca-4edb-aefb-8fb85b0e25af.png]]

You create the following Azure Resource Manager (ARM) template named deploy.json.

![[433_9f0b0128-e317-4184-a60d-b81bc860b0a6.png]]

You deploy the template by running the following cmdlet.

![[432_5f4f63b7-2fcb-4023-b2de-a98429e7c727.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[407_d3dfc1e7-f990-41c6-a9e6-63ef75904ce5.png]]

Exhibit facts: existing RGs — **RG1 (East US)**, **RG2 (West US)**. Template — one `Microsoft.Resources/resourceGroups` resource with `"location": "eastus"`, `"name": "[concat('RG', copyIndex())]"`, and a copy loop with **count 4**. Deployment cmdlet — `New-AzSubscriptionDeployment -Location westus -TemplateFile deploy.json` (subscription-level deployment).

Answer area — three statements with Yes/No radio cells (image is 892×316; rows at y≈130/177/222, columns Yes at x≈743, No at x≈826):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| The template creates a resource group named RG0 in the East US Azure region. | (743,130) | (826,130) | ✅ **Yes** (743,130) |
| The template creates four new resource groups. | (743,177) | (826,177) | ❌ **No** (826,177) |
| The template creates a resource group named RG3 in the West US Azure region. | (743,222) | (826,222) | ❌ **No** (826,222) |

**Yes. No. No.**
**Why:** `copyIndex()` starts at **0**, so the copy loop creates **RG0, RG1, RG2, RG3** — all with the template's hardcoded location **eastus** — hence RG0 is created in East US (Yes). RG1 and RG2 **already exist** in the subscription, so they are not "new" resource groups (and the PUT for RG2 conflicts with its existing West US location, failing that operation), so only RG0 and RG3 are new (No). RG3 is created in **East US**, not West US (No). Subscription-level deployment is required because creating resource groups is a subscription-scoped operation.

- **Statement 1 — "No":** copyIndex() begins at 0, so RG0 is genuinely created (in eastus as defined in the resource).
- **Statement 2 — "Yes":** only two of the four targeted groups (RG0, RG3) are new; RG1/RG2 pre-exist and the RG2 attempt fails on a location conflict.
- **Statement 3 — "Yes":** the template's location is `eastus`; `-Location westus` on `New-AzSubscriptionDeployment` only sets the deployment metadata location, not the resource groups' region.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-to-subscription
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/copy-resources

---

## Q058 - arm template deployment order

You have an Azure subscription that contains a resource group named RG1.
You plan to create an Azure Resource Manager (ARM) template to deploy a new virtual machine named VM1. VM1 must support the capture of performance data.
You need to specify resource dependencies for the ARM template.
In which order should you deploy the resources? To answer, move all resources from the list of resources to the answer area and arrange them in the correct order.

![[408_88d007c4-e72b-4ad0-92da-12358bb9cb94.png]]

Resources list (left column, top → bottom): **virtual machine**, **Azure Monitor extension**, **network interface**, **virtual network**.

The dump's `answer_raw` geometry maps each source item to an answer-area slot (source y → destination y):
- virtual machine (y≈52) → slot 3 (y≈156)
- Azure Monitor extension (y≈104) → slot 4 (y≈207)
- network interface (y≈157) → slot 2 (y≈107)
- virtual network (y≈208) → slot 1 (y≈54)

**Sequence: 1. virtual network → 2. network interface → 3. virtual machine → 4. Azure Monitor extension**
**Why:** Dependency chains flow downward: the **network interface** depends on the **virtual network** (and its subnet); the **virtual machine** depends on the network interface (and its OS disk); and the **Azure Monitor extension** (the agent that collects performance/diagnostic data) is a child resource that depends on the virtual machine. Deploying in this order satisfies every `dependsOn` chain and enables performance-data capture.

- Any order placing the NIC before the VNet or the VM before the NIC would fail at deployment because the referenced resource wouldn't exist yet.
- Placing the Azure Monitor extension anywhere but last breaks its parent/child dependency on the VM — extensions require the VM to exist first.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/best-practices
- https://learn.microsoft.com/en-us/azure/azure-monitor/agents/agents-overview

---

## Q074 - subscription deployment template rgs

You purchase a new Azure subscription.
You create an Azure Resource Manager (ARM) template named deploy.json as shown in the following exhibit.

![[24_15e60db9-59eb-418c-8a7a-a97a25da251c.png]]

You connect to the subscription and run the following command.
`New-AzDeployment –Location westus –TemplateFile "deploy.json"`

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[25_f3d46549-1df0-4164-bd0e-aea7bd8834f6.png]]

Exhibit facts: parameters — `obj1` (object, default with **4** top-level properties: propA, propB, propC, propD), `par1` (string, allowedValues centralus/eastus/westus, default **eastus**); variable `var1` = `[westus, centralus, eastus]` (**3** items). Resources — three `Microsoft.Resources/resourceGroups`:
1. copy loop: `[concat('RGS', copyIndex())]`, count **2**, location eastus → **RGS0, RGS1**
2. `[concat('ResGrp', '8')]`, location `[last(variables('var1'))]` → **ResGrp8**, **eastus**
3. `[concat('RGroup', length(parameters('obj1')))]`, location `[parameters('par1')]` → **RGroup4**, **eastus**

Answer area — three statements with Yes/No radio cells (image is 577×208; rows at y≈95/136/176, columns Yes at x≈458, No at x≈545):

| Statement | Yes cell | No cell | Correct |
|---|---|---|---|
| Three resource groups are created when you run the script. | (458,95) | (545,95) | ❌ **No** (545,95) |
| A resource group named RGroup5 is created. | (458,136) | (545,136) | ❌ **No** (545,136) |
| All the resource groups are created in the East US Azure region. | (458,176) | (545,176) | ✅ **Yes** (458,176) |

**No. No. Yes.**
**Why:** The copy loop (count 2 → RGS0, RGS1) plus the two other resource-group resources (ResGrp8, RGroup4) create **four** resource groups, so "three" is false. `length(parameters('obj1'))` counts the object's top-level properties (**4**), so the name is **RGroup4**, not RGroup5. All locations resolve to East US: hardcoded `eastus`, `last(var1)` = `eastus`, and `par1`'s default `eastus` — so every resource group lands in East US. (`New-AzDeployment` runs a subscription-level deployment, which is required to create resource groups in a template.)

- **Statement 1 — "Yes":** 2 (copy loop) + 2 (individual resources) = 4 resource groups, not 3.
- **Statement 2 — "Yes":** length(obj1) = 4 (propA, propB, propC, propD), producing RGroup4.
- **Statement 3 — "No":** the `-Location westus` parameter only tags the deployment record; every resource group resolves its own location to eastus.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-to-subscription
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions

---

## Q093 - arm-template-locks

Your company purchases a new Azure subscription.
You create a file named Deploy.json as shown in the following exhibit.

![[39_23301041-d3fa-46fc-9d7e-a340a5523f45.png]]

Key content: the template creates **three resource groups** with `copy` (`count: 3`, `name: [concat('RG', copyIndex())]` → **RG0, RG1, RG2**), then two nested `Microsoft.Resources/deployments` that apply locks:
- in resource group **RG1**: a `Microsoft.Authorization/locks` with `level: "CanNotDelete"`
- in resource group **RG2**: a `Microsoft.Authorization/locks` with `level: "ReadOnly"`

You connect to the subscription and run the following cmdlet.
`New-AzDeployment -Location westus -TemplateFile "deploy.json"`
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = Yes, Row 2 = No, Row 3 = Yes.**
**Why:**
- **Deploy VM to RG1: Yes.** RG1 has a **CanNotDelete** lock, which blocks only deletion; creating and modifying resources is still permitted, so a VM deployment succeeds.
- **Deploy VM to RG2: No.** RG2 has a **ReadOnly** lock — every write operation (including ARM deployments that create or modify resources) is rejected, so no VM can be deployed.
- **Manually create RG3: Yes.** The template creates RG0, RG1 and RG2 (`copyIndex()` is zero-based); there is no lock at subscription level, so a new resource group named RG3 can be created manually at any time.

- [Create resource groups and resources at subscription level](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-to-subscription)
- [Lock resources to protect your infrastructure (CanNotDelete vs ReadOnly)](https://learn.microsoft.com/azure/azure-resource-manager/management/lock-resources)
- [Iterate over resources in ARM templates (copyIndex is zero-based)](https://learn.microsoft.com/azure/azure-resource-manager/templates/copy-resources)

---

## Q096 - subscription-deployment-cmdlet

You have an Azure subscription.
You create the following Azure Resource Manager (ARM) template named Template.json.

![[41_468fe63f-4af4-4d7a-b5fe-f7e5948f18db.png]]

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "variables": {},
  "resources": [
    {
      "type": "Microsoft.Resources/resourceGroups",
      "apiVersion": "2022-12-01",
      "location": "eastus",
      "name": "Marketing"
    }
  ],
  "outputs": {}
}
```

You need to deploy Template.json.
Which PowerShell cmdlet should you run from Azure Cloud Shell?

- **A.** New-AzSubscriptionDeployment
- **B.** New-AzManagementGroupDeployment
- **C.** New-AzResourceGroupDeployment
- **D.** New-AzTenantDeployment

**A.** New-AzSubscriptionDeployment
**Why:** The template creates a **resource group** (`Microsoft.Resources/resourceGroups`), which can only be deployed at **subscription** scope — resource groups cannot be deployed by `New-AzResourceGroupDeployment`. The explicit cmdlet for subscription-scoped deployments is `New-AzSubscriptionDeployment` (the older alias `New-AzDeployment` also targets subscription scope, but `New-AzSubscriptionDeployment` is the unambiguous, documented option here).

- **B.** `New-AzManagementGroupDeployment` targets management-group scope — used for policy definitions or resources that support MG scope, not for creating resource groups in this template's context.
- **C.** `New-AzResourceGroupDeployment` deploys *into an existing* resource group; it cannot create the resource group defined in this template.
- **D.** `New-AzTenantDeployment` targets tenant scope and would not be used to create a resource group in a subscription.

- [Deploy ARM templates with PowerShell (New-AzSubscriptionDeployment)](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-powershell)
- [Create resource groups and resources at subscription level](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-to-subscription)

---

## Q149 - bulk-import-dynamic-groups-csv

You have a Microsoft Entra tenant.
You plan to perform a bulk import of users.
You need to ensure that imported user objects are added automatically as the members of a specific group based on each user's department.
The solution must minimize administrative effort.
Which two actions should you perform? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** Create groups that use the Assigned membership type.
- **B.** Create an Azure Resource Manager (ARM) template.
- **C.** Create groups that use the Dynamic User membership type.
- **D.** Write a PowerShell script that parses an import file.
- **E.** Create an XML file that contains user information and the appropriate attributes.
- **F.** Create a CSV file that contains user information and the appropriate attributes.

**C.** Create groups that use the Dynamic User membership type and **F.** Create a CSV file that contains user information and the appropriate attributes.
**Why:** Microsoft Entra bulk user creation (Bulk create in the Entra admin center) consumes a **CSV template** containing the user attributes — including `department` — which is the supported, lowest-effort bulk import mechanism. Once the users carry the department attribute, a **dynamic user group** with a rule such as `(user.department -eq "Sales")` automatically adds each imported user to the right group with no scripting or per-user maintenance.

- **A.** Assigned groups require manual member management — contradicts "automatically" and "minimize administrative effort."
- **B.** ARM templates deploy Azure resources, not Entra directory objects via bulk import.
- **D.** A custom PowerShell parser adds unnecessary effort versus the built-in bulk CSV flow.
- **E.** Entra bulk operations use **CSV**, not XML (XML is a legacy AD bulk format).

- [Bulk create users in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-bulk-create)
- [Add or remove group members automatically — dynamic membership](https://learn.microsoft.com/en-us/entra/identity/users/groups-create-rule)

---

## Q154 - move-subscription-not-host

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.
You receive a notification that VM1 will be affected by maintenance.
You need to move VM1 to a different host immediately.
Solution: From the resource group blade, move VM1 to another subscription.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Moving a VM between resource groups or subscriptions changes only the management (ARM) scope — it does **not** redeploy the VM onto a different physical host, so it does nothing about the platform maintenance notification. The documented way to move a VM to a new host immediately is **Redeploy** (which shuts the VM down, moves it to a new node, and powers it back on). Also note that subscription moves for VMs require moving dependent resources together.

- **A.** A subscription move is a control-plane operation with no host/placement change — the maintenance event would still affect VM1.

- [Move resources to a new subscription or resource group (VM requirements)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [Redeploy a Windows VM to a new Azure node](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows)

---

## Q159 - vm-redeploy-new-host

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.
You receive a notification that VM1 will be affected by maintenance.
You need to move VM1 to a different host immediately.
Solution: From the VM1 Redeploy + reapply blade, you select Redeploy.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** The **Redeploy** operation shuts down the VM, **moves it to a new node (host) within the Azure infrastructure**, and powers it back on while retaining configuration options and associated resources — precisely what's needed to escape the affected host ahead of planned maintenance. In the portal this is done from the VM's **Help → Redeploy + reapply** blade.

- **B.** Answering "No" ignores that redeployment is the documented mechanism for migrating a VM to a new Azure host immediately.

- [Redeploy a Windows VM to a new Azure node](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows)
- [Redeploy a Linux VM to a new Azure node](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/redeploy-to-new-node-linux)

---

## Q160 - vm-updates-one-time-update

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.
You receive a notification that VM1 will be affected by maintenance.
You need to move VM1 to a different host immediately.
Solution: From the VM1 Updates blade, select One-time update.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The **Updates** blade (Azure Update Manager) — including a *One-time update* — installs operating system patches on the VM. It never changes the VM's physical placement, so VM1 remains on the same host and the maintenance event still applies. The correct action is **Redeploy** from the Redeploy + reapply blade, which moves the VM to a new host.

- **A.** OS patching (on-demand or scheduled) is not a host/placement operation.

- [Azure Update Manager overview](https://learn.microsoft.com/en-us/azure/update-manager/overview)
- [Redeploy a Windows VM to a new Azure node](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows)

---

## Q169 - resource-creation-date

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1. Subscription1 contains a resource group named RG1. RG1 contains resources that were deployed by using templates.

You need to view the date and time when the resources were created in RG1.

**Solution:** From the Subscriptions blade, you select the subscription, and then click **Programmatic deployment**.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** The **Programmatic deployment** setting on the Subscriptions blade controls the acceptance of Marketplace legal terms for programmatic (template/CLI/PowerShell) deployment of Marketplace items. It has nothing to do with resource creation dates. To see when resources were created, use the **Activity Log** (filter by resource group and the "Create/Write" operations) or inspect the resource's JSON in Resource Explorer, where the `createdTime` property is exposed.

- **A.** *Yes* is wrong because Programmatic deployment only governs Marketplace terms acceptance — it displays no resource creation timestamps at all.

- [View the Azure activity log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log)
- [Move/create resources and templates — Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)

---

## Q188 - move-subscription-no

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.

You receive a notification that VM1 will be affected by **maintenance**.

You need to move VM1 to a **different host immediately**.

**Solution:** From the Overview blade, you move the virtual machine to a **different subscription**.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** Moving a resource to another subscription changes its **billing/management scope**, not the physical hardware it runs on. The VM would stay on the same host (and moving to another subscription is a lengthy operation, not "immediate"). The correct action is to **Redeploy** the VM, which shuts it down and brings it up on a new node within the Azure infrastructure.

- **A.** *Yes* is wrong: a subscription move never re-places the VM on different hardware.

- [Move resources to a new subscription or resource group](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [Redeploy Windows virtual machines in Azure (redeploy to a new node)](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows)

---

## Q190 - redeploy-new-node

> Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
>
> After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.

You receive a notification that VM1 will be affected by **maintenance**.

You need to move VM1 to a **different host immediately**.

**Solution:** From the **Redeploy** blade, you click **Redeploy**.

Does this meet the goal?

- **A.** Yes
- **B.** No

**A. Yes**
**Why:** **Redeploying** a VM shuts it down, moves it to a **new node** within the Azure infrastructure, and powers it back on, retaining all configuration options and associated resources. This is the designed, immediate way to escape a host that is slated for planned maintenance.

- **B.** *No* would be incorrect — Redeploy is precisely the mechanism that relocates a VM to a different physical host without recreating it.

- [Redeploy Windows virtual machines in Azure (redeploy to a new node)](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/windows/redeploy-to-new-node-windows)

---

## Q222 - save-template-deploy-options

You have an Azure virtual machine named VM1 that runs Windows Server 2019.

You save VM1 as a template named Template1 to the Azure Resource Manager library.

You plan to deploy a virtual machine named VM2 from Template1.

What can you configure during the deployment of VM2?

- **A.** operating system
- **B.** administrator username
- **C.** virtual machine size
- **D.** resource group

**D.** Resource group

**Why:** Saving a VM as a template captures the VM's resource configuration (image/OS, size, admin credentials) as a fixed template definition. When you deploy from the template gallery, you select the **subscription and target resource group** for the deployment — the resource group is the deployment destination you configure, while the template's captured settings (OS image, size, admin user) are carried over from Template1.

- **A.** Operating system — comes from the template's image reference (Windows Server 2019); it is not re-selected at deployment.
- **B.** Administrator username — captured in the template; the gallery deployment does not prompt to change it.
- **C.** Virtual machine size — the template stores the VM size of VM1; it is not re-chosen during deployment from the saved template.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-template-portal
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview

---

## Q224 - rg-deployments-creation-date

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1. Subscription1 contains a resource group named RG1. RG1 contains resources that were deployed by using templates.

You need to view the date and time when the resources were created in RG1.

Solution: From the RG1 blade, you click Deployments.

Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes

**Why:** Every template deployment is recorded in the resource group's **Deployments** blade, and each deployment entry shows a **Timestamp** (date and time). Because the resources in RG1 were created through template deployments, opening the deployments for RG1 shows when each deployment (and therefore the resources it created) was executed — the goal is met.

- **B.** No — incorrect: deployment history does include the date and time of each deployment that created the resources.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/deployment-history

---

## Q225 - rg-automation-script-no

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.

After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1. Subscription1 contains a resource group named RG1. RG1 contains resources that were deployed by using templates.

You need to view the date and time when the resources were created in RG1.

Solution: From the RG1 blade, you click Automation script.

Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** **Automation script** (Export template) generates a downloadable ARM template representing the *current* state of the resources in RG1. It contains resource definitions, not creation history — no date and time of resource creation is shown. The correct place is the **Deployments** blade (deployment timestamps).

- **A.** Yes — incorrect: an exported template reflects configuration only and does not display when resources were created.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-template-portal
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/deployment-history

---

## Q246 - arm-template-location

You have an Azure Resource Manager template named Template1 that is used to deploy an Azure virtual machine.
Template1 contains the following text:

![[142_1bae1c0e-a933-497d-b687-22b36cb7da74.png]]

The variables section in Template1 contains the following text:
`"location": "westeurope"`
The resources section in Template1 contains the following text:

![[143_421765ea-2aa9-4b13-a185-c828862608a3.png]]

You need to deploy the virtual machine to the West US location by using Template1.
What should you do?

- **A.** Modify the location in the resources section to westus
- **B.** Select West US during the deployment
- **C.** Modify the location in the variables section to westus

**A. Modify the location in the resources section to westus**
**Why:** The VM resource block in the resources section **hardcodes** `"location": "westeurope"`. The parameter's `defaultValue` is only used if the resource actually references it (`parameters('location')`), which it does not — and the variables entry is likewise never referenced by the resource. Because the resource block overrides/ignores both, the only effective change is to edit the **resources section** value to `"westus"` (which is also inside the parameter's `allowedValues` list).

- **B.** Nothing in the template reads a runtime location selection — the location is fixed inside the resource JSON, so a deployment-time choice has no effect.
- **C.** Changing the variables section has no effect because the resource block does not reference the `location` variable; the hardcoded `"westeurope"` still wins.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-syntax
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/parameters

---

## Q264 - vm-maintenance-redeploy

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it.

You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.
You receive a notification that VM1 will be affected by maintenance.
You need to move VM1 to a different host immediately.
Solution: From the Update management blade, you click Enable.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** **Update Management** is an Azure automation feature for managing OS **patches and updates** (installing updates on VMs) — it has nothing to do with relocating a VM to a different physical host. To move a VM off its host immediately, you use the **Redeploy** operation (VM → Redeploy), which shuts down the VM, moves it to a new node on the same cluster, and powers it back on (the Redeploy button has been renamed to **Reset** in newer portal versions; CLI/PowerShell `az vm redeploy` / `Redeploy-AzVM` work the same way).

- **A.** Enabling Update Management schedules patch compliance/installs; it never triggers host relocation, so the stated goal (move to a different host immediately) is not met.

- https://learn.microsoft.com/en-us/azure/virtual-machines/windows/redeploy-to-new-node
- https://learn.microsoft.com/en-us/azure/update-manager/update-mgmt-overview

---

## Q289 - view-resource-creation-date

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure subscription named Subscription1. Subscription1 contains a resource group named RG1. RG1 contains resources that were deployed by using templates.
You need to view the date and time when the resources were created in RG1.

**Solution:** From the Subscriptions blade, you select the subscription, and then click Resource providers.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B. No**
**Why:** The **Resource providers** blade only lists resource providers and their registration states (e.g., Microsoft.Compute, Microsoft.Storage). It contains no per-resource creation timestamps. To see when resources were created you would use the **Activity Log** (filter on resource group and "Create" operations), query **Azure Resource Graph** (e.g., `resourceChanges`/creation-time properties), or inspect the template deployment history in RG1.

- **A.** Resource provider registration has no connection to the creation date of individual resources — the blade never shows dates/times.

- https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log
- https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types

---

## Q382 - arm-template-copy-loop-datadisks

You have an Azure subscription.
You need to use an Azure Resource Manager (ARM) template to create a virtual machine that will have multiple data disks.
How should you complete the template? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[282_99bb85fa-6a99-421b-a35c-5c4490bdf2a2.png]]

**Dropdown 1: `"copy": [` — Dropdown 2: `"[copyIndex`**

**Why:** To create multiple data disks in one template, ARM uses the **copy loop**: inside `storageProfile` you add `"copy": [{ "name": "dataDisks", "count": "[parameters('numberOfDataDisks')]", "input": { ... } }]`, which repeats the input once per disk. Within each iteration, the logical unit number (LUN) must be unique per disk, so it is set with the copy-loop function: `"lun": "[copyIndex('dataDisks')]"`. `copyIndex('dataDisks')` returns the current iteration index of the loop named `dataDisks` (0, 1, 2, …), producing a distinct LUN for every disk.

- **Dropdown 1 – `"copyIndex": [`** is not a valid ARM template element; `copyIndex` is a *function* used inside values, not a container.
- **Dropdown 1 – `"dependsOn": [`** declares deployment ordering between resources; it cannot generate repeated disk definitions.
- **Dropdown 2 – `"[copy`** is not a complete/valid expression for the LUN.
- **Dropdown 2 – `"[dependsOn`** is not a template function and cannot produce per-iteration LUN values.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/copy-resources
- https://learn.microsoft.com/en-us/azure/templates/microsoft.compute/virtualmachines

---

## Q448 - vm-maintenance-move-host

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You have an Azure virtual machine named VM1. VM1 was deployed by using a custom Azure Resource Manager template named ARM1.json.
You receive a notification that VM1 will be affected by maintenance.
You need to move VM1 to a different host immediately.

Solution: From the Overview blade, you move the virtual machine to a different resource group.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Moving a VM between resource groups is a **metadata/management operation** — it changes where the VM's ARM resource object lives but does **not** change the physical host the VM runs on. To move a VM to a different host immediately you must **redeploy** the VM (e.g., `az vm redeploy` or **Help → Redeploy** in the portal), which shuts down the VM, moves it to a new node on the same physical cluster, and powers it back on — or apply the pending maintenance, which reallocates the VM.

- **A.** A resource group move never touches the underlying fabric/host; the maintenance notification would still apply to VM1.

- [Maintenance and updates for virtual machines in Azure (redeploy/maintenance moves)](https://learn.microsoft.com/en-us/azure/virtual-machines/maintenance-and-updates)
- [Move resources to a new resource group or subscription](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)

---

## Q467 - arm-template-new-azresourcegroupdeployment

You have an Azure subscription that contains the resources shown in the following table:

| Name | Type |
|------|------|
| ManagementGroup1 | Management group |
| RG1 | Resource group |
| 9c8bc1cd-7655-4c66-b3ea-a8ee101d8f75 | Subscription ID |
| Tag1 | Tag |

![[311_cc6c4782-2d2f-4d8d-8208-7aa69c29c983.png]]

In Azure Cloud Shell, you need to create a virtual machine by using an Azure Resource Manager (ARM) template.
How should you complete the command? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[517_e59da968-b360-41b2-969f-cd13b1d4cbeb.png]]

The answer area shows a PowerShell snippet with two drop-down boxes (the exhibit's regions mark the four option rows under each drop-down):

```powershell
$adminPassword = Read-Host -Prompt "Enter the administrator password" -AsSecureString
[Box 1] `
[Box 2] `
-TemplateUri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/101-vm-simple-windows/azuredeploy.json" `
-adminUsername LocalAdministrator -adminPassword $adminPassword -dnsLabelPrefix ContosoVM1
```

**Box 1 — cmdlet:**

| # | Option | Correct? |
|---|--------|----------|
| 1 | New-AzVm | |
| 2 | New-AzResource | |
| 3 | New-AzTemplateSpec | |
| 4 | **New-AzResourceGroupDeployment** | ✅ |

**Box 2 — parameter:**

| # | Option | Correct? |
|---|--------|----------|
| 1 | -Tag Tag1' | |
| 2 | **-ResourceGroupName RG1'** | ✅ |
| 3 | -GroupName ManagementGroup1' | |
| 4 | -Subscription 9c8bc1cd-7655-4c66-b3ea-a8ee101d8f75 | |

**Box 1: New-AzResourceGroupDeployment. Box 2: -ResourceGroupName RG1.**
**Why:** The completed command is:

```powershell
New-AzResourceGroupDeployment `
-ResourceGroupName RG1 `
-TemplateUri "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/101-vm-simple-windows/azuredeploy.json" `
-adminUsername LocalAdministrator -adminPassword $adminPassword -dnsLabelPrefix ContosoVM1
```

`New-AzResourceGroupDeployment` is the cmdlet that deploys an ARM template (via `-TemplateUri`) into a resource group, and `-ResourceGroupName RG1` names the target resource group from the exhibit. `-adminUsername`, `-adminPassword`, and `-dnsLabelPrefix` are template parameters passed straight through.

- **Box 1: New-AzVm** — creates a VM directly with cmdlet parameters; it has no `-TemplateUri` template-deployment pipeline.
- **Box 1: New-AzResource** — low-level generic resource CRUD cmdlet, not a template deployment.
- **Box 1: New-AzTemplateSpec** — creates a template *spec* resource (storing a template), not a deployment from a URI.
- **Box 2: -Tag Tag1'** — tags the deployment, irrelevant to completing a template deployment.
- **Box 2: -GroupName ManagementGroup1'** — not a parameter of New-AzResourceGroupDeployment, and deployments target resource groups, not management groups.
- **Box 2: -Subscription …** — not a parameter of the cmdlet; subscription is chosen via context (`Set-AzContext`).

- [Deploy resources with ARM templates and Azure PowerShell](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-powershell)
- [New-AzResourceGroupDeployment reference](https://learn.microsoft.com/en-us/powershell/module/az.resources/new-azresourcegroupdeployment)

---

## Q500 - arm-template-domain-join

You have an Azure subscription. The subscription contains a virtual machine that runs Windows 10.

You need to join the virtual machine to an Active Directory domain.

How should you complete the Azure Resource Manager (ARM) template? To answer, select the appropriate options in the answer area.

![[527_79e39d6e-6be0-4e90-9aca-39cfceb62518.png]]

Template excerpt (cleaned):

```json
{
  "apiVersion": "2017-03-30",
  "type": "[Box 1]",
  "name": "[concat(parameters('VName'), '/joindomain')]",
  "location": "[parameter('location')]",
  "properties": {
    "publisher": "Microsoft.Compute",
    "type": "JsonADDomainExtension",
    "typeHandlerVersion": "1.3",
    "autoUpgradeMinorVersion": true,
    "settings": {
      "Name": "[parameters('domainName')]",
      "User": "[parameters('domainusername')]",
      "Restart": "true",
      "Options": "3"
    },
    "[Box 2]": {
      "Password": "[parameters('domainPassword')]"
    }
  }
}
```

Two drop-down menus (answer area):

**Box 1 (resource type):**
- "Extensions"
- "Microsoft.Compute/VirtualMachines"
- "Microsoft.Compute/virtualMachines/extensions" ✅

**Box 2 (settings block for the password):**
- "ProtectedSettings" ✅
- "Settings"
- "Statuses"

**Box 1: "Microsoft.Compute/virtualMachines/extensions" — Box 2: "ProtectedSettings".**

**Why:** To domain-join a VM from a template you deploy the **JsonADDomainExtension** as a child extension resource, whose resource type is `Microsoft.Compute/virtualMachines/extensions` (with the VM name concatenated into the resource name — here `[concat(parameters('VName'), '/joindomain')]`). Sensitive values such as the domain-join **password** must be passed in `protectedSettings`, which Azure encrypts and doesn't return in GET responses or logs; non-sensitive data (domain name, user, restart options) stays in plain `settings`.

- **Box 1 = "Extensions":** not a valid Azure resource type on its own.
- **Box 1 = "Microsoft.Compute/VirtualMachines":** would replace the VM itself rather than deploy the domain-join extension to it.
- **Box 2 = "Settings":** plain settings are returned in plaintext by ARM APIs and logged — never place a password there.
- **Box 2 = "Statuses":** not a template property; statuses are extension runtime state, not an input section.

- [Join a Windows Server VM to a managed domain using a template](https://learn.microsoft.com/en-us/entra/identity/domain-services/join-windows-vm-template)
- [Protected settings for VM extensions](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/template-description)

---

## Q557 - template-deployment-commands

You have an Azure subscription.

You create the following file named Deploy.json.

You connect to the subscription and run the following commands.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Row 1: Yes. Row 2: No. Row 3: Yes.**

**Why:**
- **Box 1: Yes** — `New-AzResourceGroup` creates the resource group RG1 (1 resource) and the deployment's copy loop creates **3 storage accounts** — 4 new resources in total.
- **Box 2: No** — the template sets each storage account's location to `[resourceGroup().location]`, and RG1 is created in **centralus** (Central US), so the storage accounts go to Central US, not West US. (The unused `location` parameter defaulting to "westus" is never referenced.)
- **Box 3: Yes** — `copyIndex()` is **zero-based**, so the first iteration evaluates to `0storage<hash>…` — the first storage account's name starts with the prefix 0.

- [Deploy multiple instances of resources in ARM templates (copy/copyIndex)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/copy-resources)
- [Deploy resources with ARM templates and Azure PowerShell](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-powershell)

---

## Q568 - arm-deployment-complete-mode

You have an Azure subscription that contains a resource group named RG1.
You plan to use an Azure Resource Manager (ARM) template named template1 to deploy resources. The solution must meet the following requirements:
- Deploy new resources to RG1.
- Remove all the existing resources from RG1 before deploying the new resources.
How should you complete the command? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (the command with two drop-downs):

![[563_f76f9c88-e656-41f0-91a5-a17d60bd42b6.png]]

`New-AzResourceGroupDeployment -TemplateUri "https://contoso.com/template1" -TemplateParameterfile params.json [Box 1] RG1 -Mode [Box 2]`

**Box 1**

| Option | Correct |
|---|---|
| -Name | |
| -QueryString | |
| **-ResourceGroupName** | ✅ |
| -Tag | |

**Box 2** (`-Mode`)

| Option | Correct |
|---|---|
| All | |
| **Complete** | ✅ |
| Incremental | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Box 1: -ResourceGroupName.** `New-AzResourceGroupDeployment` deploys to a *resource group*; `-ResourceGroupName RG1` targets the deployment at RG1.
**Box 2: Complete.** In **complete** mode, Resource Manager **deletes resources that exist in the resource group but are not defined in the template** before/while deploying the new resources — exactly "remove all the existing resources from RG1 before deploying the new resources."

Box 1:
- **-Name** — names the deployment object itself, not the target group.
- **-QueryString** — adds query-string parameters to `-TemplateUri` (e.g., for linked templates/SAS tokens).
- **-Tag** — applies tags to the deployment resource; doesn't select the target group.

Box 2:
- **All** — not a valid deployment mode.
- **Incremental** — Resource Manager leaves existing resources in the group untouched and only adds/updates what the template defines, so old resources would remain.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-modes
- https://learn.microsoft.com/en-us/powershell/module/az.resources/new-azresourcegroupdeployment

---

## Q583 - arm-template-resourceid-variables

You plan to deploy the following Azure Resource Manager (ARM) template.

![[572_ca48e4ae-dfb5-401f-8654-013c583f7fc5.png]]

Template facts: `"parameters": {}` (empty) · variables include **`"sku": "Standard"`**, `"netname": "APP1"`, and `vnetId`/`lbId` built with the **2-argument form of `resourceId()`** — e.g. `resourceId('Microsoft.Network/virtualNetworks/', 'VNET1')`. The load balancer's frontend IP references subnet ID `[concat(variables('vnetId'),'/subnets/', variables('netname'))]`.

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**No, Yes, No.**
**Why:**
- **Statement 1: No.** The frontend IP's subnet ID is built as `…/virtualNetworks/VNET1/subnets/<netname>`, and `netname` = **APP1**. The subnet name is the *value* of the variable (APP1), not the literal string "VNET1/netname".
- **Statement 2: Yes.** `resourceId('Microsoft.Network/virtualNetworks/', 'VNET1')` is the 2-argument form, which resolves the resource **in the same resource group as the deployment** ("To get the resource ID for a resource in the same subscription but *different* resource group, provide the resource group name" — none is provided here). For the LB's frontend to resolve, VNET1 must exist in the target resource group, so the template can only be deployed to the resource group that contains VNET1.
- **Statement 3: No.** `sku` is a **variable** with a hard-coded value (`"Standard"`), and the template's `parameters` section is empty. Variables are evaluated inside the template and cannot be supplied at deployment time.

- **Statement 1 "Yes"** — would only be true if the variable's *value* were the literal string "VNET1/netname"; its value is APP1.
- **Statement 2 "No"** — assumes any resource group would work; with the 2-argument `resourceId()` the VNET is always resolved in the deployment's resource group, so other groups fail.
- **Statement 3 "Yes"** — conflates variables with parameters; only declared parameters are settable from the command line.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions-resource
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/syntax

---
