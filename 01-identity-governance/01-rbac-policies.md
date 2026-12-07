# Azure RBAC, Azure Policy, Resource Locks & Management Groups

> **Exam domain:** Manage Azure identities and governance (**20–25%**, skills measured as of April 17, 2026).
> **Official skills covered:** Manage built-in Azure roles · Assign roles at different scopes · Interpret access assignments · Implement and manage Azure Policy · Configure resource locks · Configure management groups.
> Tags, resource groups, subscriptions and cost management are in [01-subscriptions-tags-costs.md](01-subscriptions-tags-costs.md).

---

## 1. The Governance Hierarchy

```
Tenant (Microsoft Entra ID)
└── Tenant Root Group  (management group, ID = tenant ID)
    ├── MG: Platform
    │   ├── MG: Connectivity → Subscription: sub-connectivity
    │   └── MG: Identity     → Subscription: sub-identity
    └── MG: Landing Zones
        ├── MG: Corp   → Subscription: sub-app1 → RG: rg-app1 → Resource: vm01
        └── MG: Online → Subscription: sub-web
```
- **RBAC assignments, Azure Policy assignments and budgets flow DOWN** through the hierarchy, and they're inherited.
- **Locks** apply at the subscription, RG or resource level, **not** at the MG level, and they're inherited downward.
- **Tags are NOT inherited** by default. Use Policy `Modify` to inherit them.

---

## 2. Azure RBAC

### Building blocks
**Role assignment = Security principal + Role definition + Scope**
| Element | Options |
|---|---|
| **Security principal** | User, group, service principal, **managed identity** (system or user-assigned) |
| **Role definition** | `Actions`, `NotActions`, `DataActions`, `NotDataActions`, `AssignableScopes` |
| **Scope** | Management group → subscription → resource group → resource. Inherited **downward** |

### Evaluation rules
- **Additive**: effective permissions = the **union** of all role assignments across all scopes and groups.
- **`NotActions` is NOT a deny.** It just subtracts from that role's `Actions`. Another role can still grant the action.
- **Deny assignments** block actions **even when a role allows them**. You **can't create them directly**. They come from **deployment stacks (deny settings)**, **managed applications** and Microsoft-managed scenarios. Blueprints, which used to create them, are retired.
- **Control plane** (`Actions`, `management.azure.com`) and **data plane** (`DataActions`) are separate. **Owner/Contributor have no `DataActions`**. They can manage a storage account but **can't read blob data with Entra auth**, unless shared key access lets them `listKeys`.
- **Propagation**: new assignments can take **up to ~10 minutes**, and longer for group membership with cached tokens. Sign out and back in, or run `az account clear` + `az login`.

### Core built-in roles
| Role | Can do | Can't do |
|---|---|---|
| **Owner** | Everything, **including assigning roles** | — (unless denied by a deny assignment) |
| **Contributor** | Create and manage all resources | **Assign roles**, manage Policy assignments/locks, **access data-plane** via Entra (DataActions) |
| **Reader** | View everything (control plane) | Change anything, read secrets/keys |
| **User Access Administrator** | **Manage role assignments** (and locks: `Microsoft.Authorization/*`) | Manage resources |
| **Role Based Access Control Administrator** | Manage role assignments, **optionally constrained by conditions** (e.g., only assign specific roles to specific principal types) | Manage resources, or manage locks and policy |

### Frequently tested specialist roles
| Role | Notes |
|---|---|
| **Virtual Machine Contributor** | Manage VMs, but **not** access to their VNet or storage account, and **no** login to the OS |
| **Virtual Machine Administrator Login / User Login** | **Entra ID login** to the VM OS (RDP/SSH) as admin or standard user. These are DataActions |
| **Network Contributor** | Manage networking resources |
| **Storage Account Contributor** | Manage the storage account, including **listKeys**, which gives **indirect data access** through the keys |
| **Storage Blob Data Reader / Contributor / Owner** | **Data-plane** blob access with Entra auth. Owner adds POSIX ACL management (ADLS) |
| **Storage File Data SMB Share Reader / Contributor / Elevated Contributor** | Azure Files identity-based access (share level) |
| **Key Vault Administrator / Secrets User / Crypto User** | Key Vault with the **RBAC permission model** |
| **Tag Contributor** | Manage tags **without** access to the resources themselves |
| **Resource Policy Contributor** | Create and manage policy definitions and assignments |
| **Monitoring Reader / Contributor** | Azure Monitor |
| **Backup Contributor / Operator / Reader** | Operator: run backup and restore, but **not** delete backups or change policies |
| **Cost Management Reader / Contributor**, **Billing Reader** | Costs and budgets |
| **Management Group Contributor / Reader** | MG hierarchy |

### Interpreting access assignments (exam method)
1. List **every assignment** affecting the user: direct + **via groups** + **inherited** from parent scopes.
2. **Union** the `Actions`/`DataActions`.
3. Subtract **deny assignments** only. `NotActions` don't cross roles.
4. Check **plane**: is the requested operation a control-plane action or a data action?
5. Check **scope**: the assignment must be at the **resource or an ancestor** of it. Assignments on a **sibling** scope don't count.

**Worked example:**
- User1 is in Group-Ops. Group-Ops has **Reader** at the **subscription**. User1 has **Contributor** on **RG-App**.
- → User1 can **modify resources in RG-App**. They can only **read** resources in other RGs, and they **can't assign roles** anywhere.
- → In RG-App, can they **read blob data** with Entra auth? **No.** They can get the account keys (`listKeys`) as Contributor, so they get indirect access if shared key auth is enabled.

### Custom roles
- **Who** can create them: a principal with `Microsoft.Authorization/roleDefinitions/write` on **all** `AssignableScopes` (typically **Owner** or **User Access Administrator**).
- `AssignableScopes`: subscriptions, RGs, or **one management group**. Custom roles with **`DataActions` can't be assignable at MG scope**.
- Up to **5,000 custom roles per tenant**.
- Start from a built-in role: export it as JSON, edit it, remove the `Id`, then create it.
- Wildcards: `Microsoft.Compute/*`, `*/read`. A wildcard **automatically includes future operations** of that provider.

```json
{
  "Name": "VM Operator (Start/Stop/Restart)",
  "IsCustom": true,
  "Description": "Start, stop, restart and read VMs. No create/delete.",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/deallocate/action",
    "Microsoft.Compute/virtualMachines/powerOff/action",
    "Microsoft.Network/networkInterfaces/read",
    "Microsoft.Resources/subscriptions/resourceGroups/read",
    "Microsoft.Insights/alertRules/*"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [ "/subscriptions/<sub-id>" ]
}
```

```bash
# Built-in role details
az role definition list --name "Virtual Machine Contributor" --output json
az role definition list --custom-role-only true -o table

# Custom role CRUD
az role definition create --role-definition @vm-operator.json
az role definition update --role-definition @vm-operator.json   # include "id"/"name" of the role
az role definition delete --name "VM Operator (Start/Stop/Restart)"   # fails while assignments exist

# Assignments at different scopes
az role assignment create --assignee ana.ruiz@contoso.com --role "Reader" --scope /subscriptions/<sub>
az role assignment create --assignee-object-id <groupId> --assignee-principal-type Group \
  --role "Contributor" --resource-group rg-app
az role assignment create --assignee <miPrincipalId> --assignee-principal-type ServicePrincipal \
  --role "Storage Blob Data Reader" \
  --scope $(az storage account show -g rg-data -n stcontosodata --query id -o tsv)
az role assignment create --assignee ops@contoso.com --role "Reader" \
  --scope /providers/Microsoft.Management/managementGroups/mg-landingzones

# Interpret: everything a principal has (including inherited and via groups)
az role assignment list --assignee ana.ruiz@contoso.com --all --include-inherited --include-groups -o table
az role assignment list --scope /subscriptions/<sub>/resourceGroups/rg-app --include-inherited -o table
```
```powershell
Get-AzRoleDefinition "Virtual Machine Contributor" | ConvertTo-Json | Out-File vmc.json
$role = Get-AzRoleDefinition "Virtual Machine Contributor"
$role.Id = $null; $role.IsCustom = $true; $role.Name = "VM Operator"
$role.Actions.Clear()
$role.Actions.Add("Microsoft.Compute/virtualMachines/start/action")
$role.AssignableScopes.Clear(); $role.AssignableScopes.Add("/subscriptions/<sub>")
New-AzRoleDefinition -Role $role                         # or: New-AzRoleDefinition -InputFile vm-operator.json

New-AzRoleAssignment -SignInName ana.ruiz@contoso.com -RoleDefinitionName "Reader" -Scope "/subscriptions/<sub>"
New-AzRoleAssignment -ObjectId <groupId> -RoleDefinitionName "Contributor" -ResourceGroupName rg-app
Get-AzRoleAssignment -SignInName ana.ruiz@contoso.com -ExpandPrincipalGroups | Format-Table Scope, RoleDefinitionName
Remove-AzRoleAssignment -SignInName ana.ruiz@contoso.com -RoleDefinitionName "Reader" -Scope "/subscriptions/<sub>"
```

### ⚠️ Exam traps
- "Grant the ability to **assign roles** without full Owner" → **User Access Administrator**, or **RBAC Administrator** with conditions, which is the least privilege option.
- "Contributor can't assign a managed identity a role in their RG" → Contributor **can't write role assignments**.
- "Custom role with `NotActions: Microsoft.Compute/virtualMachines/delete`, and the user still deletes VMs" → **another role** (e.g., Contributor via a group) grants it. NotActions isn't a deny.
- "User is Owner of the storage account but gets 403 reading blobs in the portal with **Microsoft Entra auth**" → needs **Storage Blob Data Reader/Contributor**. It's a data plane permission.
- "Assign a role to 200 users efficiently" → assign it to a **group**.
- "Role assigned, but the user still gets AuthorizationFailed" → **propagation and token refresh**. Sign out, then sign in.
- The **portal's "Check access"** blade or `az role assignment list --include-inherited --include-groups` → use these to interpret effective access.
- **Classic subscription administrators** (Account Admin, Service Admin, Co-Admin) were **retired in 2024**. Answers that mention them are distractors.
- **Limits**: **4,000 role assignments per subscription**, 500 per MG. Group-based assignments save quota.

---

## 3. Azure Policy

### Concepts
| Object | Purpose |
|---|---|
| **Policy definition** | JSON rule: `if` (conditions on resource properties via **aliases**) → `then` (**effect**) |
| **Initiative** (policy set) | A group of definitions with shared parameters, e.g., **Microsoft cloud security benchmark**, ISO 27001 |
| **Assignment** | A definition or initiative applied to a **scope** (MG/subscription/RG), with **parameters**, **exclusions** (child scopes), a **non-compliance message**, **enforcement mode** (Default / **DoNotEnforce**) and, for DINE/Modify, a **managed identity** |
| **Exemption** | Exempts a scope or resource from an assignment. Category **Waiver** or **Mitigated**, with an optional **expiration date** |
| **Remediation task** | Applies **DeployIfNotExists/Modify** to **existing** non-compliant resources |

- A definition is **saved at an MG or subscription** (its "definition location"). It can only be **assigned at or below** that location.
- **Mode**: `All` (evaluates RGs, subscriptions and all types) vs **`Indexed`** (only resource types that support **tags and location**). Use **Indexed** for tag and location policies on resources, so you don't flag RGs.

### Effects
| Effect | Behavior | Affects existing resources? |
|---|---|---|
| **Disabled** | Policy is off (useful as a parameterized effect) | — |
| **Append** | Adds fields during create/update (legacy) | Not until updated |
| **Modify** | **Adds, replaces or removes tags/properties** during create/update. Needs a **managed identity** with roles | Via a **remediation task** |
| **Deny** | **Blocks** the create/update request (`RequestDisallowedByPolicy`) | ❌ Existing resources are only **flagged non-compliant** |
| **DenyAction** | Blocks specific actions, such as **DELETE**, on matching resources | — |
| **Audit** | Logs a warning and marks non-compliance | Flags them |
| **AuditIfNotExists** | Audits when a **related resource** is missing (e.g., a VM **without** a diagnostics extension) | Flags them |
| **DeployIfNotExists (DINE)** | **Deploys** a related resource/config **after** the resource is created (an ARM template inside the policy). Needs a **managed identity** | Via a **remediation task** |
| **Manual** | Attestation-based compliance | — |

### Evaluation order (for a create/update request)
1. **Disabled** is checked first, and the rule is skipped.
2. **Append** and **Modify** alter the request.
3. **Deny** is evaluated, and the request is blocked if it matches.
4. **Audit** logs.
5. The resource provider succeeds, then **AuditIfNotExists** and **DeployIfNotExists** run, after a delay of about 10 minutes.

### Evaluation triggers & timing
- A new or updated **assignment** starts being evaluated after about **5–30 minutes** at the assigned scope.
- A **standard compliance scan** runs **every 24 hours**.
- **On-demand scan**: `az policy state trigger-scan` / `Start-AzPolicyComplianceScan`.
- Create/update of a resource is evaluated **immediately** (Deny/Modify), and compliance data updates within about 15 minutes.

### Classic built-in policies (know them by name)
| Built-in policy | Effect |
|---|---|
| **Allowed locations** | Deny |
| **Allowed locations for resource groups** | Deny (RGs are separate) |
| **Allowed virtual machine size SKUs** | Deny |
| **Not allowed resource types** | Deny |
| **Require a tag and its value on resources** | Deny (**doesn't apply to RGs**) |
| **Require a tag on resource groups** | Deny |
| **Inherit a tag from the resource group if missing** | **Modify** |
| **Add or replace a tag on resources** | Modify |
| **Configure diagnostic settings to Log Analytics** | DINE |
| **Audit VMs that do not use managed disks** | Audit |

### Custom definition example (deny public IPs on NICs)
```json
{
  "properties": {
    "displayName": "Deny NICs with public IPs",
    "mode": "All",
    "policyRule": {
      "if": {
        "allOf": [
          { "field": "type", "equals": "Microsoft.Network/networkInterfaces" },
          { "not": { "field": "Microsoft.Network/networkInterfaces/ipconfigurations[*].publicIpAddress.id", "notLike": "*" } }
        ]
      },
      "then": { "effect": "[parameters('effect')]" }
    },
    "parameters": {
      "effect": { "type": "String", "allowedValues": ["Audit","Deny","Disabled"], "defaultValue": "Deny" }
    }
  }
}
```

```bash
# Find a built-in definition
az policy definition list --query "[?displayName=='Allowed locations'].name" -o tsv

# Assign at a subscription with parameters and an exclusion
az policy assignment create --name allowed-locations --display-name "Allowed locations EU" \
  --policy e56962a6-4747-49cd-b67b-bf8b01975c4c \
  --scope /subscriptions/<sub> --params '{"listOfAllowedLocations":{"value":["westeurope","northeurope"]}}' \
  --not-scopes /subscriptions/<sub>/resourceGroups/rg-sandbox

# Modify/DINE needs an identity + location
INHERIT_DEF=$(az policy definition list --query "[?displayName=='Inherit a tag from the resource group if missing'].name" -o tsv)
az policy assignment create --name inherit-costcenter --policy $INHERIT_DEF \
  --scope /subscriptions/<sub> --params '{"tagName":{"value":"CostCenter"}}' \
  --mi-system-assigned --location westeurope --role Contributor --identity-scope /subscriptions/<sub>

# Remediate existing resources
az policy remediation create --name rem-costcenter --policy-assignment inherit-costcenter

# Compliance
az policy state trigger-scan --resource-group rg-app
az policy state summarize --subscription <sub>
az policy state list --filter "complianceState eq 'NonCompliant'" --query "[].resourceId" -o tsv

# Exemption with expiry
az policy exemption create --name exempt-legacy --policy-assignment allowed-locations \
  --exemption-category Waiver --expires-on 2027-03-31T00:00:00Z \
  --scope /subscriptions/<sub>/resourceGroups/rg-legacy
```
```powershell
$def = Get-AzPolicyDefinition | Where-Object { $_.DisplayName -eq 'Allowed locations' }   # property path varies by Az version
New-AzPolicyAssignment -Name allowed-locations -PolicyDefinition $def -Scope "/subscriptions/<sub>" `
  -PolicyParameterObject @{ listOfAllowedLocations = @('westeurope','northeurope') } `
  -NotScope "/subscriptions/<sub>/resourceGroups/rg-sandbox"

Start-AzPolicyComplianceScan -ResourceGroupName rg-app
Get-AzPolicyState -Filter "ComplianceState eq 'NonCompliant'" | Select-Object ResourceId, PolicyDefinitionName
Start-AzPolicyRemediation -Name rem-costcenter -PolicyAssignmentId <assignmentId>
```

### ⚠️ Exam traps
- "Assign **Allowed locations**. What happens to **existing** VMs in other regions?" → nothing. They're flagged **non-compliant**, but **not** deleted or moved.
- "Inherit the RG's `CostCenter` tag on **existing** resources" → **Modify** policy + a **remediation task**.
- "Tags on RGs aren't enforced by 'Require a tag on resources'" → that policy **ignores RGs**. Use **Require a tag on resource groups**.
- "DINE assignment created, but nothing deploys for existing resources" → it needs a **remediation task**, and the assignment's **managed identity** needs RBAC on the target scope.
- "Prevent anyone, **including Owners**, from creating resources in East US" → **Azure Policy** (Deny). RBAC can't restrict **properties** such as location or SKU.
- "Test a new Deny policy without blocking deployments" → enforcement mode **DoNotEnforce**, or use the **Audit** effect first.
- "Exclude one RG temporarily, with an automatic end date" → an **exemption** with `expiresOn`. **Exclusions** (`notScopes`) have no expiry.
- RBAC vs Policy: **RBAC = who can do actions**, **Policy = what resource configurations are allowed**.

---

## 4. Resource Locks

| Lock level (portal / API) | Blocks | Allows |
|---|---|---|
| **Delete** / `CanNotDelete` | Delete | Read + modify |
| **Read-only** / `ReadOnly` | Delete **and** modify (**all write and POST operations** on the control plane) | Read |

### Rules
- Apply at the **subscription, resource group or resource** level. Locks are **inherited** by child resources, and the **most restrictive** applies.
- Locks apply to **everyone, including Owners**. To change locked resources, someone with `Microsoft.Authorization/locks/*` (**Owner** or **User Access Administrator**) must **remove the lock first**.
- Locks protect the **control plane only**. A `CanNotDelete` lock on a storage account **doesn't stop deleting blobs**. A ReadOnly lock on a SQL server **doesn't stop data changes** in the database.
- Deleting an **RG that contains a locked resource** → **fails**.

### ReadOnly side effects (highly tested)
| Resource with a ReadOnly lock | Unexpected side effect |
|---|---|
| **Storage account** | `listKeys` is a **POST**, so it's **blocked**. The portal's key-based data browsing and anything that fetches keys fails |
| **VM** | **Start/stop/restart** are POST actions, so they're **blocked** |
| **App Service** | **Scale** and **deploy** settings changes are blocked. Visual Studio Server Explorer can't show files |
| **Resource group** | **Can't add new resources** or update any existing ones |
| **VNet / subnets** | Can't attach new NICs |
| **AKS / Azure Backup** | Locks on managed RGs or restore-point collections can **break operations** (e.g., Backup can't clean up restore points and hits limits) |

```bash
az lock create --name lock-nodelete --lock-type CanNotDelete --resource-group rg-prod --notes "Prod protection"
az lock create --name lock-ro --lock-type ReadOnly --resource-group rg-prod \
  --resource-name stprod01 --resource-type Microsoft.Storage/storageAccounts
az lock list --resource-group rg-prod -o table
az lock delete --name lock-nodelete --resource-group rg-prod
```
```powershell
New-AzResourceLock -LockName lock-nodelete -LockLevel CanNotDelete -ResourceGroupName rg-prod -Force
New-AzResourceLock -LockName lock-sub -LockLevel CanNotDelete -Scope "/subscriptions/<sub>"
Get-AzResourceLock -ResourceGroupName rg-prod
Remove-AzResourceLock -LockName lock-nodelete -ResourceGroupName rg-prod -Force
```

### ⚠️ Exam traps
- "Prevent accidental deletion while still allowing changes" → **CanNotDelete**.
- "A ReadOnly lock on the RG, and an admin can't start a VM" → by design.
- "An Owner can't delete a resource" → check for a **lock**, including one **inherited** from the RG or subscription.
- "A Contributor wants to remove a lock" → **can't**. Contributor lacks `Microsoft.Authorization/locks/delete`.
- "Can you lock a **management group**?" → **No**. Locks go on subscriptions, RGs and resources. Use **Policy DenyAction** for delete protection at scale.

---

## 5. Management Groups

### Rules & limits
- **Tenant Root Group**: created automatically. Its **ID = the tenant ID**, and it can't be moved or deleted.
- Initially **nobody has access** to the root MG. A **Global Admin must elevate access** (User Access Administrator at `/`) to manage it.
- Up to **10,000 MGs** per directory. The hierarchy supports **6 levels of depth**, **excluding** the root level and the subscription level.
- Each MG and each subscription has **exactly one parent**. An MG can have many children.
- **New subscriptions** land under the **root MG by default**. You can change this with the **default management group** setting under hierarchy settings, and require write permissions to create MGs.
- An MG **ID can't be changed** after creation. Only the display name can be changed.
- You can delete an MG **only if it has no child MGs or subscriptions**.

### Moving a subscription between MGs: required permissions
- On the **subscription**: **Owner** (or `Microsoft.Management/managementGroups/subscriptions/write`).
- On the **target parent MG**: **Management Group Contributor** (or Owner/Contributor) = write.
- On the **current parent MG**: write (unless it's the root MG).

```bash
az account management-group create --name mg-landingzones --display-name "Landing Zones"
az account management-group create --name mg-corp --display-name "Corp" --parent mg-landingzones
az account management-group subscription add --name mg-corp --subscription <subId>
az account management-group show --name mg-landingzones --expand --recurse
az account management-group update --name mg-corp --display-name "Corp Workloads"
az account management-group delete --name mg-corp     # must be empty
```
```powershell
New-AzManagementGroup -GroupName mg-landingzones -DisplayName "Landing Zones"
$parent = Get-AzManagementGroup -GroupName mg-landingzones
New-AzManagementGroup -GroupName mg-corp -DisplayName "Corp" -ParentId $parent.Id
New-AzManagementGroupSubscription -GroupName mg-corp -SubscriptionId <subId>
Get-AzManagementGroup -GroupName mg-landingzones -Expand -Recurse
```

### ⚠️ Exam traps
- "Apply a policy to **all current and future subscriptions** of the company" → assign it at the **Tenant Root Group** (or a top-level MG), and set the default MG for new subscriptions.
- "Maximum depth" → **6 levels** below root, not counting the subscription level.
- "Can a subscription belong to two MGs?" → **No**.
- "A Global Admin can't see the root MG" → **elevate access** first.
- "A custom role with `DataActions` at MG scope" → **not supported**.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [What is Azure RBAC?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Azure built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Understand Azure role definitions (Actions/NotActions/DataActions)](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)
- [Azure custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
- [Understand Azure deny assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/deny-assignments)
- [Delegate role assignment management with conditions](https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-overview)
- [Troubleshoot Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting)
- [Azure RBAC limits](https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshoot-limits)
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [Azure Policy definition structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure-basics)
- [Azure Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics)
- [Remediate non-compliant resources](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/remediate-resources)
- [Get compliance data (evaluation triggers)](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data)
- [Azure Policy exemption structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure)
- [Lock resources to prevent unexpected changes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Management groups overview](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [GitHub – Azure Policy built-in definitions and samples](https://github.com/Azure/azure-policy)
- [GitHub – Azure Landing Zones (Enterprise-Scale) MG hierarchy & policies](https://github.com/Azure/Enterprise-Scale)
- [AzAdvertizer – searchable catalog of built-in policies and RBAC roles](https://www.azadvertizer.net/)
