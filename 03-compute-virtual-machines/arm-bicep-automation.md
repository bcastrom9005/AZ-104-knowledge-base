# Automate Deployments with ARM Templates & Bicep

> **Exam domain:** Deploy and manage Azure compute resources (**20–25%**, skills measured as of April 17, 2026).
> **Skills covered:** Interpret an ARM template or a Bicep file · Modify an existing ARM template · Modify an existing Bicep file · Deploy resources with an ARM template or a Bicep file · Export a deployment as an ARM template, or convert an ARM template to a Bicep file.
> Exam questions show a template snippet and ask **what gets deployed, what fails, or which line to change**. Read templates like code.

---

## 1. ARM JSON Template Anatomy

```jsonc
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#", // scope: RG
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storagePrefix": { "type": "string", "minLength": 3, "maxLength": 11 },
    "storageSku": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "allowedValues": [ "Standard_LRS", "Standard_GRS", "Standard_ZRS" ]
    },
    "location":   { "type": "string", "defaultValue": "[resourceGroup().location]" },
    "accountCount": { "type": "int", "defaultValue": 2 },
    "deployDiag": { "type": "bool", "defaultValue": false },
    "adminPassword": { "type": "securestring" }
  },
  "variables": {
    "storageName": "[concat(parameters('storagePrefix'), uniqueString(resourceGroup().id))]"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[concat(variables('storageName'), copyIndex())]",
      "location": "[parameters('location')]",
      "sku": { "name": "[parameters('storageSku')]" },
      "kind": "StorageV2",
      "copy": { "name": "stgLoop", "count": "[parameters('accountCount')]" }
    },
    {
      "condition": "[parameters('deployDiag')]",
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[concat('diag', uniqueString(resourceGroup().id))]",
      "location": "[parameters('location')]",
      "sku": { "name": "Standard_LRS" },
      "kind": "StorageV2",
      "dependsOn": [ "stgLoop" ]
    }
  ],
  "outputs": {
    "firstStorageId": {
      "type": "string",
      "value": "[resourceId('Microsoft.Storage/storageAccounts', concat(variables('storageName'), '0'))]"
    }
  }
}
```

### Section reference
| Section | Required | Purpose |
|---|---|---|
| `$schema` | ✅ | Determines the **deployment scope**: `deploymentTemplate.json` = RG, `subscriptionDeploymentTemplate.json` = subscription, `managementGroupDeploymentTemplate.json`, `tenantDeploymentTemplate.json` |
| `contentVersion` | ✅ | Your own versioning, any `x.x.x.x` |
| `parameters` | ❌ | Values supplied at deployment. Types: `string`, `securestring`, `int`, `bool`, `object`, `secureObject`, `array` |
| `variables` | ❌ | Computed values that are reused. Variables **can't** reference `reference()` or other runtime values |
| `functions` | ❌ | User-defined functions |
| `resources` | ✅ | What to deploy |
| `outputs` | ❌ | Values returned after deployment. **Never output secrets** |

### Functions you must recognize
| Function | Returns / use |
|---|---|
| `resourceGroup().location` / `.id` | The RG location (common default) and its ID |
| `subscription().subscriptionId` | The current subscription |
| `uniqueString(seed)` | A **deterministic** 13-character hash. **The same seed gives the same value**, so it's idempotent across redeploys |
| `concat()`, `format()`, `toLower()` | String building |
| `parameters('x')`, `variables('y')` | References |
| `resourceId(type, name)` | The full resource ID |
| `reference(resourceIdOrName)` | **Runtime** properties of a deployed resource. It creates an implicit dependency |
| `copyIndex(offset)` | Loop index, **starting at 0** (or at the offset) |
| `listKeys(id, apiVersion)` | Keys and secrets at runtime |
| `utcNow()` | Only allowed in a parameter's **defaultValue** |

### Interpreting the template above (typical exam questions)
| Question | Answer |
|---|---|
| How many storage accounts deploy with the default parameters? | **2** (`accountCount = 2`, and `deployDiag = false` skips the diag account) |
| Names of the loop accounts? | `<prefix><hash>0` and `<prefix><hash>1`, because `copyIndex()` starts at **0** |
| Where are they deployed if `location` isn't passed? | In the **resource group's location** |
| Deploy with `storageSku = Premium_LRS`? | **Fails validation**, because the value isn't in `allowedValues` |
| `storagePrefix = "contosoprod1234"` (15 characters)? | **Fails**, because `maxLength` is 11 |
| Redeploy the same template to the same RG? | **No new accounts**. `uniqueString(resourceGroup().id)` is stable, so it's an **idempotent** update |
| Deploy to a **different RG**? | **Different names**, because the hash seed changed |

---

## 2. Bicep: the Same Template, Readable

```bicep
targetScope = 'resourceGroup'          // default; also 'subscription' | 'managementGroup' | 'tenant'

@minLength(3)
@maxLength(11)
param storagePrefix string

@allowed([ 'Standard_LRS', 'Standard_GRS', 'Standard_ZRS' ])
param storageSku string = 'Standard_LRS'

param location string = resourceGroup().location
param accountCount int = 2
param deployDiag bool = false

@secure()
param adminPassword string

var storageName = '${storagePrefix}${uniqueString(resourceGroup().id)}'

resource stg 'Microsoft.Storage/storageAccounts@2023-05-01' = [for i in range(0, accountCount): {
  name: '${storageName}${i}'
  location: location
  sku: { name: storageSku }
  kind: 'StorageV2'
}]

resource diag 'Microsoft.Storage/storageAccounts@2023-05-01' = if (deployDiag) {
  name: 'diag${uniqueString(resourceGroup().id)}'
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  dependsOn: [ stg ]                    // explicit only because there's no property reference
}

// Reference an EXISTING resource (not deployed, only read)
resource kv 'Microsoft.KeyVault/vaults@2023-07-01' existing = {
  name: 'kv-shared01'
  scope: resourceGroup('rg-sec')
}

// Modules = reusable Bicep files (compiled INTO the template, no hosting/SAS needed)
module vnet 'modules/vnet.bicep' = {
  name: 'vnetDeploy'
  params: { location: location, addressPrefix: '10.10.0.0/16' }
}

output firstStorageId string = stg[0].id
output vnetId string = vnet.outputs.vnetId
```

### Bicep vs. ARM JSON (what changes)
| Concept | ARM JSON | Bicep |
|---|---|---|
| Dependencies | Explicit `dependsOn` | **Implicit**, through symbolic name references (`stg.id`). Use `dependsOn` only when there's no reference |
| Loops | `copy` + `copyIndex()` | `[for i in range(0, n): {...}]` or `[for item in array: {...}]` |
| Conditions | `"condition": bool` | `= if (expr) {...}` |
| String interpolation | `concat()` / `format()` | `'${a}-${b}'` |
| Secure params | `"type": "securestring"` | `@secure() param x string` |
| Existing resources | `reference()` + `resourceId()` | `existing` keyword |
| Reuse | Linked/nested templates (the linked one needs an **accessible URI**, such as a SAS) | **Modules** (local files, registries `br:`, template specs `ts:`) |
| State | **None.** Both are declarative, with no state file (unlike Terraform). ARM compares against Azure | Same |

> Bicep **compiles (transpiles) to ARM JSON**. Azure Resource Manager only ever receives JSON. Whatever ARM can't do, Bicep can't do either. Bicep support for new resource types and API versions is available **from day zero**.

---

## 3. Deploying: Scopes, Commands, Modes

### Scope → command
| Scope | Azure CLI | PowerShell | Notes |
|---|---|---|---|
| **Resource group** | `az deployment group create -g <rg>` | `New-AzResourceGroupDeployment` | Most common. The RG must exist |
| **Subscription** | `az deployment sub create -l <loc>` | `New-AzSubscriptionDeployment` / `New-AzDeployment` | **`--location` is required** (it stores deployment metadata). Creates RGs, policies, RBAC |
| **Management group** | `az deployment mg create -m <mg> -l <loc>` | `New-AzManagementGroupDeployment` | Policy definitions, assignments |
| **Tenant** | `az deployment tenant create -l <loc>` | `New-AzTenantDeployment` | Management groups. Needs tenant-root permissions |

```bash
# Bicep or JSON, same command
az deployment group create -g rg-app --template-file main.bicep \
  --parameters storagePrefix=contoso accountCount=3 --parameters @main.parameters.json

# Bicep parameter file (.bicepparam)
az deployment group create -g rg-app --template-file main.bicep --parameters main.bicepparam

# Preview changes first
az deployment group what-if -g rg-app --template-file main.bicep --parameters main.bicepparam

# Remote template (quickstart repo)
az deployment group create -g rg-app \
  --template-uri https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/quickstarts/microsoft.storage/storage-account-create/azuredeploy.json

# Subscription scope (creating an RG)
az deployment sub create -l westeurope --template-file rg.bicep --parameters rgName=rg-new
```
```powershell
New-AzResourceGroupDeployment -ResourceGroupName rg-app -TemplateFile .\main.bicep `
  -TemplateParameterFile .\main.parameters.json -storagePrefix contoso -WhatIf

New-AzResourceGroupDeployment -ResourceGroupName rg-app -TemplateFile .\azuredeploy.json -Mode Complete -Confirm
New-AzSubscriptionDeployment -Location westeurope -TemplateFile .\rg.bicep -rgName rg-new
```
> PowerShell exposes template parameters as **dynamic cmdlet parameters** (`-storagePrefix contoso`). CLI uses `--parameters key=value`. Deploying `.bicep` files from CLI/PowerShell requires the **Bicep CLI** (`az bicep install`, which the Az CLI installs automatically).

### Deployment modes (RG scope only)
| Mode | Resources in the template | Resources in the RG **not** in the template |
|---|---|---|
| **Incremental** (default) | Created or updated | **Left untouched** |
| **Complete** | Created or updated | **DELETED** |

**Complete mode details:**
- Resources with a **`condition` that evaluates to false** are **not deleted**, even though they aren't deployed.
- **Resource locks** (`CanNotDelete`) block the deletion, and the deployment **fails**.
- Complete mode applies only to **RG-scope** deployments. Nested and linked templates always deploy in **incremental** mode.
- **Run `what-if` before any Complete deployment.**
- **Deployment stacks** are the modern replacement for managing lifecycle and deletion. They support `--action-on-unmanage deleteResources|detachAll` and **deny settings** to prevent out-of-band changes.

**Incremental mode gotcha:** "incremental" works at the **resource** level, not the **property** level. A redeployed resource takes **all** the properties from the template. Properties you omit can **revert to their defaults**. The classic example is a VNet redeployed **without its `subnets` array**, which can try to **delete the existing subnets**. It fails if they're in use.

### Parameter files
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storagePrefix": { "value": "contoso" },
    "adminPassword": {
      "reference": {
        "keyVault": { "id": "/subscriptions/<sub>/resourceGroups/rg-sec/providers/Microsoft.KeyVault/vaults/kv-deploy" },
        "secretName": "vmAdminPassword"
      }
    }
  }
}
```
```bicep
// main.bicepparam
using './main.bicep'
param storagePrefix = 'contoso'
param adminPassword = az.getSecret('<sub>', 'rg-sec', 'kv-deploy', 'vmAdminPassword')
```
**Key Vault reference requirements:**
- The vault needs **`enabledForTemplateDeployment = true`**.
- The deploying identity needs **`Microsoft.KeyVault/vaults/deploy/action`** on the vault (Owner/Contributor have it, or use a custom role).
- The KV reference works **only on `securestring`/`secureObject` parameters**.

---

## 4. Modifying Existing Templates (exam patterns)

| Requirement | ARM JSON change | Bicep change |
|---|---|---|
| Deploy to the RG's region instead of a hardcoded one | `"location": "[resourceGroup().location]"` | `param location string = resourceGroup().location` |
| Let users choose only approved SKUs | Add `allowedValues` | Add `@allowed([...])` |
| Make a resource optional | Add `"condition": "[parameters('deployX')]"` | `= if (deployX) {...}` |
| Deploy N copies | Add `copy` + `copyIndex()` in the name | `[for i in range(0, n): {...}]` |
| Ensure the VM deploys after the NIC | `"dependsOn": [ "[resourceId('Microsoft.Network/networkInterfaces', variables('nicName'))]" ]` | Reference `nic.id` in the VM's `networkProfile` (implicit) |
| Globally unique name | `uniqueString(resourceGroup().id)` | Same function |
| Don't expose the password in history | `securestring` param + KV reference | `@secure()` |
| Add a data disk to a VM | Append to `storageProfile.dataDisks[]` with a unique `lun` | Same in Bicep |

### Common deployment errors
| Error code | Meaning / fix |
|---|---|
| `InvalidTemplate` | Syntax error, a bad function, or a circular dependency |
| `ResourceNotFound` / `ParentResourceNotFound` | A **missing `dependsOn`**, or the parent wasn't deployed first |
| `DeploymentFailed` → check the **inner** operation errors | `az deployment operation group list -g rg --name <deployment>` |
| `RequestDisallowedByPolicy` | **Azure Policy** denied it. Check the policy assignment |
| `SkuNotAvailable` | VM size or SKU restricted in that region/zone, or no capacity |
| `QuotaExceeded` / `OperationNotAllowed` | vCPU family quota |
| `StorageAccountAlreadyTaken` | Global name collision. Use `uniqueString()` |
| `AuthorizationFailed` | Missing RBAC (e.g., deploying KV references, role assignments at a scope) |
| `DeploymentQuotaExceeded` | 800-deployment history limit per RG. Azure now **auto-deletes** old entries, so this is rare |

```bash
az deployment group show -g rg-app -n main --query properties.error
az deployment operation group list -g rg-app --name main --query "[?properties.provisioningState=='Failed']"
```
```powershell
Get-AzResourceGroupDeploymentOperation -ResourceGroupName rg-app -DeploymentName main |
  Where-Object { $_.ProvisioningState -eq 'Failed' } | Select-Object -ExpandProperty StatusMessage
```

---

## 5. Export & Convert

### Export options
| Source | How | Result |
|---|---|---|
| **Resource group** (current state) | Portal → RG → **Export template**, or `az group export` / `Export-AzResourceGroup` | A template of the **current resources**, with names parameterized optionally |
| **Single resource / selection** | Portal → resource → Export template, or `az group export --resource-ids` | Template for those resources only |
| **Deployment history** | Portal → RG → **Deployments** → select one → **Template** | The **exact template that was deployed**, including its parameters, variables and expressions |
| **Before deploying (portal wizard)** | Create blade → **"Download a template for automation"** | The template plus a parameters file for what you configured |

### Limitations of exporting the RG's current state
- Some resource types **can't be exported**. The portal shows warnings. Up to **200 resources** per export.
- The output contains **hardcoded values**, such as IDs, `dependsOn` lists and default property values, and **no loops or conditions**. Clean it up before you reuse it.
- **Secrets aren't exported**, for example VM admin passwords, which become parameters with no value.
- An export from **deployment history** keeps the original authoring. An export from **current state** reflects reality, including manual changes. Exam questions test this difference.

### Convert ARM JSON → Bicep (decompile) and Bicep → JSON (build)
```bash
az bicep decompile --file azuredeploy.json        # -> azuredeploy.bicep (best-effort; review warnings)
az bicep decompile-params --file azuredeploy.parameters.json   # -> .bicepparam
az bicep build --file main.bicep                  # -> main.json (ARM JSON)
az bicep lint --file main.bicep

az group export -g rg-app > rg-app-export.json    # export current state
```
```powershell
Export-AzResourceGroup -ResourceGroupName rg-app -Path .\rg-app-export.json -IncludeParameterDefaultValue
bicep decompile .\azuredeploy.json
```
> In VS Code, the **Bicep extension** can paste ARM JSON as Bicep ("Paste as Bicep") and run **Insert Resource** (it imports an existing resource by ID into Bicep).

### ⚠️ Exam traps (whole file)
- "Deploy a template that **creates a resource group**" → **subscription-scope** deployment (`az deployment sub create`), which **needs `--location`**.
- "Remove resources that aren't defined in the template" → **Complete** mode, or deployment stacks. Incremental never deletes.
- "Complete mode didn't delete a resource with `condition: false`" → by design.
- "Get the template that was used last week, with its parameters" → **Deployments** history, not "Export template" on the RG.
- "Convert ARM JSON to Bicep" → **`az bicep decompile`**. Bicep → JSON is **`az bicep build`**.
- "Linked template fails: cannot access URI" → the linked template must be reachable by ARM (public URL or **SAS**). Bicep **modules** avoid this, because they compile into one file.
- "Preview what a deployment will change" → **what-if** (`az deployment group what-if` / `-WhatIf`).
- "Template deploys a VM, then fails because the NIC isn't found" → add **`dependsOn`** (JSON) or reference `nic.id` (Bicep).
- `copyIndex()` **starts at 0**. `copyIndex(1)` starts at 1.
- A `securestring` with a `defaultValue` is a bad practice and a linter warning, because the default ends up in the template.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [ARM template structure and syntax](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/syntax)
- [ARM template functions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions)
- [ARM deployment modes (Incremental vs Complete)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-modes)
- [ARM what-if operation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-what-if)
- [Use Key Vault to pass secure parameter values](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/key-vault-parameter)
- [Export a template from the portal](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/export-template-portal)
- [Bicep file structure and syntax](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/file)
- [Decompile ARM template JSON to Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/decompile)
- [Deployment stacks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks)
- [Troubleshoot common Azure deployment errors](https://learn.microsoft.com/en-us/azure/azure-resource-manager/troubleshooting/common-deployment-errors)
- [GitHub – Azure/bicep (language, CLI, linter)](https://github.com/Azure/bicep)
- [GitHub – Azure Verified Modules / Bicep public registry](https://github.com/Azure/bicep-registry-modules)
- [GitHub – Azure Quickstart Templates](https://github.com/Azure/azure-quickstart-templates)
