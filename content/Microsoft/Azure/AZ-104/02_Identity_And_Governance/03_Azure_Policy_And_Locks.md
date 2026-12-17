---
tags: [azure, az-104, governance, policy, locks, compliance]
created: 2026-10-21
source:
  - AZ-104 course modules 09.02–09.03
  - https://learn.microsoft.com/en-us/azure/governance/policy/overview
  - https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects
  - https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources
---

# 03 — Azure Policy and resource locks

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 2 — Identity and governance|Identity & governance]]

**In one sentence:** Azure Policy enforces **what** resources may look like (guardrails), while resource locks prevent **changes or deletion** even for people with full RBAC.

## 1. RBAC vs Policy vs Locks

| Control | Question | Default | Who can bypass |
|---|---|---|---|
| **RBAC** | *Who* can perform an action? | Deny unless allowed | Owners/User Access Admins can grant |
| **Azure Policy** | *What* is allowed to exist? | Allow unless a policy denies | Nobody; policy wins over RBAC |
| **Resource lock** | *Can this be changed/deleted?* | Allow | Nobody until the lock is removed |

They are complementary. RBAC gives a team Contributor; Policy stops them creating resources in the wrong region; a lock stops them deleting the production database.

## 2. Policy anatomy

```
Policy definition  →  (optional) Initiative  →  Assignment  →  Scope
```

| Object | What it is |
|---|---|
| **Policy definition** | The rule: `if` condition → `then` effect |
| **Initiative (policy set)** | A group of definitions tracked as one compliance unit |
| **Assignment** | Applies a definition/initiative to a scope |
| **Scope** | Management group, subscription, resource group |
| **Exclusion** | A child scope or resource removed from the assignment |
| **Exemption** | A time-bound waiver (waiver or mitigation) |

### A complete definition

Require an `environment` tag on all resources:

```json
{
  "mode": "Indexed",
  "displayName": "Require environment tag on resources",
  "description": "Resources must carry an environment tag so cost and security can be reported.",
  "metadata": {
    "category": "Tags",
    "version": "1.0.0"
  },
  "parameters": {
    "effect": {
      "type": "String",
      "allowedValues": ["Audit", "Deny", "Disabled"],
      "defaultValue": "Deny"
    }
  },
  "policyRule": {
    "if": {
      "field": "tags['environment']",
      "exists": "false"
    },
    "then": {
      "effect": "[parameters('effect')]"
    }
  }
}
```

- `mode: Indexed` evaluates only resources that support tags/location. Use `All` for resource groups and subscriptions.
- `field` can be a property, tag, alias or `type`.
- `effect` can be parameterised so the same definition can audit in dev and deny in prod.

### Effects

| Effect | Behaviour | Remediation |
|---|---|---|
| **Deny** | Blocks the create/update request | None |
| **Audit** | Allows but marks non-compliant in the activity log | None |
| **Append** | Adds fields to the request (e.g. required tag) | None |
| **Modify** | Adds/updates/removes properties or tags | Yes, for existing resources |
| **DeployIfNotExists (DINE)** | Deploys a related resource if missing | Yes |
| **AuditIfNotExists** | Audits if a related resource is missing | No |
| **Manual** | Requires attestation by a human | Attestation |
| **Disabled** | Turned off | — |

> [!tip] Expert corner — Append vs Modify
> `Append` only adds; it cannot update an existing value. `Modify` can add, update or remove, and supports `addOrReplace`, `add`, `remove` operations. Use `Modify` for tag inheritance from the resource group.

### Example — inherit a tag from the resource group

```json
{
  "mode": "Indexed",
  "displayName": "Inherit costCenter tag from resource group",
  "policyRule": {
    "if": {
      "field": "tags['costCenter']",
      "exists": "false"
    },
    "then": {
      "effect": "modify",
      "details": {
        "roleDefinitionIds": [
          "/providers/Microsoft.Authorization/roleDefinitions/b24988ac-6180-42a0-ab88-20f7382dd24c"
        ],
        "operations": [
          {
            "operation": "addOrReplace",
            "field": "tags['costCenter']",
            "value": "[resourceGroup().tags['costCenter']]"
          }
        ]
      }
    }
  }
}
```

The `roleDefinitionIds` GUID above is **Contributor** — the policy's managed identity needs it to modify resources.

## 3. Initiatives (policy sets)

An initiative groups definitions for a single assignment and compliance score.

Examples:

- **Microsoft cloud security benchmark**
- **NIST SP 800-53 Rev. 5**
- **PCI DSS v4**
- **ISO/IEC 27001:2013**
- **CIS Microsoft Azure Foundations Benchmark**
- A custom "Contoso baseline" combining allowed locations, required tags, allowed SKUs and diagnostic settings.

```bash
az policy set-definition create \
  --name contoso-baseline \
  --definitions @initiative.json \
  --display-name "Contoso baseline"
```

## 4. Assignment

```bash
# Assign a built-in policy to a resource group
az policy assignment create \
  --name "allowed-locations" \
  --policy "e56962a6-4747-49cd-b67b-bf8b01975c4c" \
  --scope /subscriptions/<sub-id> \
  --params '{"listOfAllowedLocations":{"value":["westeurope","northeurope"]}}'

# Assign an initiative with a system-assigned identity (for DINE/Modify)
az policy assignment create \
  --name "contoso-baseline" \
  --policy-set-definition "contoso-baseline" \
  --scope /subscriptions/<sub-id> \
  --mi-system-assigned \
  --location westeurope
```

Assignment properties that matter:

| Property | Meaning |
|---|---|
| **Enforcement mode** | `Default` (enforce) or `DoNotEnforce` (audit only, even Deny effects) |
| **Exclusions** | Child scopes/resources excluded from evaluation |
| **Exemptions** | Waiver/mitigation with expiry and reason |
| **Managed identity** | Required for `Modify`/`DeployIfNotExists` remediation |
| **Non-compliance messages** | Custom text shown to users |

> [!warning] Exam trap
> `DoNotEnforce` does **not** remove the assignment. It turns off the effect (including Deny) so you can test safely; compliance is still evaluated.

## 5. Compliance and remediation

Policy evaluates:

- On resource **create/update** (Deny is immediate).
- Every **24 hours** for compliance drift.
- On demand (**Evaluate** / `az policy state trigger-scan`).

Existing non-compliant resources are **not** changed by Deny/Audit. For `Modify` and `DeployIfNotExists`, create a **remediation task**:

```bash
az policy remediation create \
  --name "add-costcenter-tags" \
  --policy-assignment "/subscriptions/<sub-id>/providers/Microsoft.Authorization/policyAssignments/contoso-baseline" \
  --resource-group rg-shop-prod
```

The remediation task uses the assignment's managed identity, which needs the role listed in `roleDefinitionIds` at the remediation scope.

## 6. Common built-in policies

| Goal | Policy / initiative |
|---|---|
| Restrict regions | **Allowed locations** |
| Require tags | **Require a tag on resources** + **Inherit a tag from the resource group** |
| Restrict VM sizes | **Allowed virtual machine size SKUs** |
| Block public IPs | **Not allowed resource types** (select public IP) or a custom deny |
| Require TLS 1.2 | **Storage accounts should use TLS 1.2** |
| Require diagnostic settings | **Deploy Diagnostic Settings** initiative |
| Require backup | **Azure Backup should be enabled for Virtual Machines** |
| Enforce encryption | **Virtual machines should encrypt temp disks, caches and data flows** |
| Audit public blob access | **Storage accounts should prevent public blob access** |

## 7. Policy as code

Store definitions in Git, deploy with Bicep/ARM or CLI, and review changes like application code.

```bash
az policy definition create \
  --name "require-environment-tag" \
  --rules require-environment-tag.json \
  --params params.json \
  --display-name "Require environment tag"

az policy definition list --query "[?metadata.category=='Tags']" -o table
```

Use **policy aliases** to target properties that don't have a first-class `field` name:

```bash
az provider show --namespace Microsoft.Storage \
  --query "resourceTypes[?resourceType=='storageAccounts'].aliases" -o table
```

## 8. Resource locks

Two lock levels:

| Lock | Effect |
|---|---|
| **CanNotDelete** | Read and modify allowed; delete blocked |
| **ReadOnly** | Read allowed; create/update/delete blocked |

Rules:

- Locks are **inherited** from parent scopes; the most restrictive lock wins.
- Locks apply to the **control plane** — even an Owner must remove the lock before deleting.
- `ReadOnly` can break operations that use POST, such as **listing storage account keys**, restarting a VM, or writing to a Key Vault.
- Locks do **not** replace RBAC; they are a safety net against accidental deletion.
- Data-plane operations are not always blocked by a ReadOnly lock (service-dependent). Do not treat a lock as a data security control.

```bash
# Lock a resource group
az lock create --name "do-not-delete" --lock-type CanNotDelete \
  --resource-group rg-shop-prod

# Read-only lock on a storage account
az lock create --name "readonly" --lock-type ReadOnly \
  --resource-group rg-shop-prod --resource-name stshopprod001 \
  --resource-type Microsoft.Storage/storageAccounts

# Remove a lock (requires Owner/UAA)
az lock delete --name "do-not-delete" --resource-group rg-shop-prod
```

> [!tip] Expert corner — lock strategy
> Put `CanNotDelete` on **shared/platform** resource groups (hub network, domain controllers, backup vaults) and on **production** data stores. Avoid `ReadOnly` on resources that need routine management (VMs, App Service, storage accounts where keys are rotated) because it silently breaks automation.

## 9. Design pattern — governance layers

| Layer | Control |
|---|---|
| Management group | Allowed locations, required tags, deny public IPs, deploy diagnostics |
| Subscription | Budget, security baseline initiative, resource locks on platform RGs |
| Resource group | Workload-specific policy (allowed SKUs), tags, CanNotDelete lock |
| Resource | RBAC scoped to the resource, diagnostics, private endpoint |
| Deployment | Bicep + what-if + policy preflight |

## Exam traps

| Trap | Reality |
|---|---|
| "Policy deletes non-compliant resources." | No. It denies/audits; remediation changes only for Modify/DINE. |
| "A policy assignment at a resource group applies to the subscription." | No. Inheritance flows down, not up. |
| "Exclusions and exemptions are the same." | Exclusions remove a scope from evaluation; exemptions are time-bound waivers with a reason. |
| "Deny policies can be bypassed by subscription Owners." | No. Policy applies to all principals. |
| "A ReadOnly lock stops all data writes." | Not guaranteed; it targets control-plane operations. |
| "DINE works without a managed identity." | It needs an identity with the role specified in the definition. |
| "Policy changes apply instantly to existing resources." | Evaluation is periodic (up to 24 h) unless you trigger a scan/remediation. |

## Exercises

### Exercise 1 — Enforce tags without breaking deployments
You must ensure every resource has `environment` and `costCenter`. Teams forget them. Design the policy set.

> [!success]- Solution
> Two definitions in an initiative:
> 1. **Require `environment`** — `Deny` at production scope, `Audit` in dev.
> 2. **Inherit `costCenter` from the resource group** — `Modify` with a managed identity and Contributor role.
> Assign the initiative at the management group; exclude the sandbox subscription; create a remediation task for existing resources. Test with `DoNotEnforce` first.

### Exercise 2 — Restrict regions
The company allows only `westeurope` and `northeurope`. A developer deploys to `eastus` and succeeds. Why?

> [!success]- Solution
> Likely causes: the policy is assigned at a scope that doesn't include the subscription/RG, the assignment is in `DoNotEnforce`, the resource type is excluded, or the policy uses `Audit` not `Deny`. Check **Policy → Compliance**, the assignment scope, and the activity log for the denied request.

### Exercise 3 — Lock strategy
A storage account holds production backups. The team rotates keys weekly and runs automated restores. Which lock?

> [!success]- Solution
> `CanNotDelete` on the resource group or account. **Do not** use `ReadOnly`: key rotation and restore operations need POST/write control-plane calls, and ReadOnly would break them. Protect data separately with soft delete, immutable blobs and RBAC.

### Exercise 4 — Policy vs RBAC
A user is `Owner` on a resource group but cannot create a VM in `eastus`. They can create one in `westeurope`. Explain.

> [!success]- Solution
> An Azure Policy assigned at subscription or management-group scope denies resources outside the allowed locations. RBAC grants the *ability* to create, but Policy restricts *what* can be created. Policy wins over RBAC.

## References

- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects)
- [Policy definition structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure)
- [Policy initiatives](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/initiative-definition-structure)
- [Remediation](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/remediation-structure)
- [Policy as code](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-as-code)
- [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Azure Policy samples](https://github.com/Azure/azure-policy)
