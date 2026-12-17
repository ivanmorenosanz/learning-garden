---
tags: [azure, az-104, identity, rbac, authorization, pim]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 10.01–10.06, 11.01
  - https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
  - https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
  - https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-overview
---

# 02 — Azure RBAC

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 2 — Identity and governance|Identity & governance]]

**In one sentence:** Azure RBAC answers *"who can do what, where?"* by combining a **security principal**, a **role definition** and a **scope** into a role assignment.

```
Role assignment = Principal + Role definition + Scope
```

Example: *Ana (principal)* is *Storage Blob Data Contributor (role)* on *ststopprod (scope)*.

## 1. The three parts

| Part | What it is | Examples |
|---|---|---|
| **Security principal** | Who gets access | User, group, service principal, managed identity |
| **Role definition** | What actions are allowed | Owner, Reader, VM Contributor, custom role |
| **Scope** | Where it applies | Management group, subscription, resource group, resource |

Scopes inherit **downward**:

```
Management group
└── Subscription
    └── Resource group
        └── Resource
```

An assignment at subscription scope applies to every RG and resource below it. An assignment at resource scope applies to that resource only.

## 2. How evaluation works

1. Collect **all** role assignments for the principal (direct + via group membership) at the resource and all parent scopes.
2. Union the allowed `Actions` / `DataActions`.
3. Subtract any **deny assignments**.
4. If the requested action is in the resulting set, allow; otherwise deny.

Key consequences:

- RBAC is **additive** — there is no "deny" in a normal role assignment.
- **Deny assignments** (created by managed apps/Blueprints) override allows.
- The most specific scope does **not** override a broader allow; permissions accumulate.
- Group membership changes take effect after token refresh (usually minutes).

## 3. Built-in roles you must know

### Fundamental

| Role | Can do | Cannot do |
|---|---|---|
| **Owner** | Everything, including manage access | — |
| **Contributor** | Create/manage all resource types | Grant access, manage billing |
| **Reader** | View resources | Change anything, read data plane |
| **User Access Administrator** | Manage user access (role assignments) | Manage resources |
| **Role Based Access Control Administrator** | Manage role assignments, limited to RBAC | Other access management |

### Service-specific (high-yield)

| Role | Scope | Why it matters |
|---|---|---|
| **Virtual Machine Contributor** | VMs, disks, extensions | Can't manage the VNet or assign identities |
| **Network Contributor** | VNets, NSGs, IPs, LB | Common for network teams |
| **Storage Account Contributor** | Storage account control plane | **Cannot read blob data** |
| **Storage Blob Data Reader / Contributor / Owner** | Blob **data plane** | Needed to read/write blobs with Entra auth |
| **Storage File Data SMB Share Reader / Contributor / Elevated Contributor** | Azure Files over SMB | Identity-based file access |
| **Storage Queue Data Contributor** | Queue messages | Data plane |
| **Backup Contributor / Operator / Reader** | Recovery Services vault operations | Operator can run backups/restores, not change policy |
| **Monitoring Contributor / Reader** | Azure Monitor | Reader can view metrics/logs |
| **Log Analytics Contributor / Reader** | Workspace data | Query vs manage |
| **Key Vault Administrator / Secrets User / Crypto Officer** | Vault data plane | Secrets User reads secret values |
| **AcrPull / AcrPush** | Container registry | Image pull/push |
| **DNS Zone Contributor** | DNS zones | Record management |
| **Cost Management Reader / Contributor** | Billing | Budgets and cost analysis |

> [!warning] The #1 exam trap: control plane ≠ data plane
> `Storage Account Contributor` lets you manage the account (networking, keys, config) but **not read blobs**. Reading blob data needs `Storage Blob Data Reader` (or shared key/SAS). The same split exists for Key Vault, Service Bus, Event Hubs, Cosmos DB and others.

## 4. Assigning roles

Portal: target scope → **Access control (IAM)** → **Add role assignment** → choose role → choose member → review.

CLI:

```bash
# Assign Reader on a resource group
az role assignment create \
  --assignee ana@contoso.com \
  --role "Reader" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-shop-prod

# Assign to a group (preferred)
az role assignment create \
  --assignee-object-id <group-object-id> \
  --assignee-principal-type Group \
  --role "Contributor" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-shop-prod

# List effective assignments for a user
az role assignment list --assignee ana@contoso.com --all -o table

# List assignments at a scope, including inherited
az role assignment list --scope /subscriptions/<sub-id> --include-inherited -o table
```

PowerShell:

```powershell
New-AzRoleAssignment -SignInName ana@contoso.com `
  -RoleDefinitionName "Reader" `
  -ResourceGroupName rg-shop-prod

Get-AzRoleAssignment -SignInName ana@contoso.com |
  Select-Object RoleDefinitionName, Scope
```

> [!tip] Expert corner — use `--assignee-object-id`
> For guests, service principals and groups, `--assignee` (UPN/name) can be ambiguous or fail. Use the object ID plus `--assignee-principal-type` for deterministic automation.

## 5. Custom roles

When built-ins are too broad, define a custom role in JSON.

`shop-vm-operator.json`:

```json
{
  "Name": "Shop VM Operator",
  "Description": "Start, restart and deallocate Shop VMs. No create or delete.",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/<sub-id>"
  ]
}
```

```bash
az role definition create --role-definition shop-vm-operator.json
az role definition list --name "Shop VM Operator" -o table
```

Rules:

- `Actions` = control plane; `DataActions` = data plane.
- `NotActions` removes from the allowed set; it is **not** an explicit deny.
- `AssignableScopes` limits where the role can be assigned (subscription, RG, MG).
- Custom roles count against a tenant limit (plan for reuse).
- You cannot create a custom role that grants access you don't have.

## 6. Azure RBAC vs Microsoft Entra roles

| | Azure RBAC roles | Entra ID admin roles |
|---|---|---|
| Manages | Azure resources | Directory objects (users, groups, apps, devices) |
| Example | Contributor, Reader | Global Administrator, User Administrator |
| Scope | MG → subscription → RG → resource | Tenant (or administrative units) |
| Assigned in | Azure portal, CLI, PowerShell, ARM, REST | Entra admin center, Microsoft 365 admin, Graph PowerShell |
| Data plane | Yes, for supported services | Directory data |

A person can be **Global Administrator** and have **no** access to a subscription's resources. Conversely, an **Owner** of a subscription cannot manage Entra directory settings unless given an Entra role.

## 7. PIM and just-in-time access

**Privileged Identity Management (P2)** makes assignments **eligible** rather than permanent.

| Concept | Meaning |
|---|---|
| Eligible assignment | User can activate the role when needed |
| Active assignment | Role is currently held |
| Activation | Time-bound (e.g. 2 h), with MFA, justification, approval |
| Access review | Periodic recertification |
| Audit | Who activated what, when, why |

Use PIM for Owner, User Access Administrator, Global Administrator and other high-impact roles.

## 8. Deny assignments

- Created by **managed applications** and **Azure Deployment Stacks** deny settings. Older Blueprints assignments also created deny assignments, but Blueprints is in phased retirement (API removal scheduled for **31 January 2027**).
- Not editable by users.
- Evaluated **before** allow assignments; a deny always wins.
- Shown in **Access control (IAM) → Deny assignments**.

## 9. Interpreting effective access

Portal: **Access control (IAM) → Check access** for a user/group/service principal. It shows:

- Effective role assignments (direct + inherited + group).
- Deny assignments.
- Why an action is allowed or denied.

Checklist when troubleshooting:

1. Is the principal the right object (user vs group vs SP)?
2. Is the assignment at the right scope?
3. Is the role the right one (control vs data plane)?
4. Is a deny assignment or policy blocking it?
5. Is the token stale? Re-sign-in.
6. Is the resource behind a private endpoint/network restriction? RBAC allows it, but the network may not.

## Exam traps

| Trap | Reality |
|---|---|
| "Contributor can assign roles." | No. Owner or User Access Administrator can. |
| "Owner on an RG can assign at subscription scope." | No. The assignment must be at or above the target scope. |
| "A role at a child scope overrides a parent deny." | No. Deny assignments always win; allows are additive. |
| "Reader can list storage account keys." | Listing keys is a POST action; Reader cannot. |
| "Azure RBAC controls Entra ID roles." | No. They are separate systems. |
| "Guest users can't receive Azure roles." | They can; use object ID and principal type. |
| "Removing a user from a group removes access instantly." | Access is evaluated on token issuance; allow time or revoke sessions. |

## Exercises

### Exercise 1 — Least privilege for a pipeline
A GitHub Actions pipeline must deploy an App Service and write blobs to a storage account in `rg-shop-prod`. Design the role assignments.

> [!success]- Solution
> Create a service principal (or federated credential) and assign:
> - `Website Contributor` (or `Contributor`) on `rg-shop-prod` for App Service deployment.
> - `Storage Blob Data Contributor` on the storage account for blob writes.
> Do **not** give Owner at subscription scope. Prefer OIDC federation over a client secret. Scope each role to the narrowest resource.

### Exercise 2 — Custom role
Operations needs to start/stop/restart VMs but must not create, delete, or change disks. Write the role JSON and the assignment command.

> [!success]- Solution
> Use the `Shop VM Operator` role above with `Actions` for `read`, `start`, `restart`, `deallocate` only. `AssignableScopes` = the subscription. Then:
> ```bash
> az role definition create --role-definition shop-vm-operator.json
> az role assignment create --assignee-object-id <ops-group-id> \
>   --assignee-principal-type Group --role "Shop VM Operator" \
>   --scope /subscriptions/<sub-id>/resourceGroups/rg-shop-prod
> ```
> Note: `deallocate` is the action that stops billing; `stop` alone keeps the VM allocated.

### Exercise 3 — Effective access
Ana is in `grp-readers` (Reader on subscription) and `grp-storage` (Storage Blob Data Contributor on `stshop`). Can she read a blob in `stshop`? Can she delete the storage account?

> [!success]- Solution
> She can **read blobs**: Storage Blob Data Contributor grants data-plane read/write on `stshop`. She **cannot delete the storage account**: Reader is view-only at subscription scope, and no role grants `Microsoft.Storage/storageAccounts/delete`. Effective permissions are the union, not the most specific role.

### Exercise 4 — Why does the portal say "no access"?
A user has `Reader` on a resource group but gets "You do not have access" when opening a storage account's blob container. Why?

> [!success]- Solution
> Reader only grants the **control plane**. Viewing blob containers/data requires a **data-plane** role such as `Storage Blob Data Reader`, or shared key/SAS access. The portal's container view calls the blob data plane, which is a separate authorisation check.

## References

- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Role assignment best practices](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices)
- [Deny assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/deny-assignments)
- [PIM for Azure resources](https://learn.microsoft.com/en-us/azure/role-based-access-control/pim-azure-resource)
- [Entra admin roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/custom-overview)
- [Check access](https://learn.microsoft.com/en-us/azure/role-based-access-control/check-access)
