# Subscriptions, Resource Groups, Tags & Cost Management

> **Exam domain:** Manage Azure identities and governance (**20–25%**, skills measured as of April 17, 2026).
> **Official skills covered:** Apply and manage tags on resources · Manage resource groups · Manage subscriptions · Manage costs by using alerts, budgets, and Azure Advisor recommendations.
> RBAC, Policy, locks and management groups are in [01-rbac-policies.md](01-rbac-policies.md). Moving resources between RGs and subscriptions is in [../03-compute-virtual-machines/03-vm-management-availability.md](../03-compute-virtual-machines/03-vm-management-availability.md#7-move-a-vm-rg--subscription--region).

---

## 1. Resource Groups

### Architecture rules
- A resource belongs to **exactly one** RG. RGs **can't be nested** and **can't be renamed**. To "rename" one, create a new RG and **move** the resources.
- The RG **location** only stores **metadata** (the deployment history and resource list). Resources in the RG **can be in any region**.
- If the RG's **metadata region** has an outage, you **can't update resources** in that RG through ARM, although the resources keep running in their own regions. That's why it's best to put the RG in the region where most of its resources live.
- Group by **shared lifecycle**: things deployed, updated and **deleted together** belong in one RG.
- **Deleting an RG deletes everything in it.** Locks on any resource inside it make the deletion **fail**. The process has no undo, although some resources (Key Vault, storage soft-delete) have their own recovery.
- The RG name is unique **per subscription**, with 1–90 characters.

```bash
az group create -n rg-app-prod -l westeurope --tags Env=Prod CostCenter=CC1001
az group list --tag Env=Prod -o table
az group show -n rg-app-prod --query "{loc:location, tags:tags}"
az resource list -g rg-app-prod -o table

# Delete (VMs can be force-deleted to speed up)
az group delete -n rg-app-dev --yes --no-wait --force-deletion-types Microsoft.Compute/virtualMachines
```
```powershell
New-AzResourceGroup -Name rg-app-prod -Location westeurope -Tag @{ Env = 'Prod'; CostCenter = 'CC1001' }
Get-AzResourceGroup -Tag @{ Env = 'Prod' }
Remove-AzResourceGroup -Name rg-app-dev -Force
```

### ⚠️ Exam traps
- "A VM in North Europe inside an RG located in West Europe" → **valid**.
- "Rename `rg-test` to `rg-prod`" → **not possible**. Create a new RG and move the resources.
- "RG deletion fails" → a **lock**, or a resource that blocks deletion. Examples are Recovery Services vaults with protected items or soft-deleted backups, and a subnet in use by a resource in another RG.

---

## 2. Subscriptions

### What a subscription is
- A **billing boundary** (one invoice line per subscription), an **access/management boundary** (RBAC and Policy scope) and a **scale boundary** (quotas and limits per subscription per region).
- It **trusts exactly one Entra tenant**, and a tenant can have **many** subscriptions.
- Offer types: **Free trial**, **Pay-As-You-Go**, **Enterprise Agreement (EA)**, **Microsoft Customer Agreement (MCA)**, **CSP**, **Visual Studio** (monthly credit).

### Operations
| Task | How / notes |
|---|---|
| **Switch context** | `az account set -s <id|name>` / `Set-AzContext -Subscription <id>` |
| **Rename** | Portal, or `az account subscription rename`. Needs Owner or Contributor on the subscription |
| **Move under a management group** | See [01-rbac-policies.md](01-rbac-policies.md#5-management-groups) |
| **Register a resource provider** | `az provider register -n Microsoft.ContainerInstance`. Error `MissingSubscriptionRegistration` → the provider isn't registered |
| **Quotas** | Per **region** and **VM family (vCPU)**, plus public IPs and more. Request increases in **Quotas** (portal), or with `az quota` / a support request |
| **Billing ownership transfer** | Moves **who pays**, between accounts or agreement types. RBAC usually stays when the tenant doesn't change |
| **Change directory (tenant)** | Moves the subscription to **another Entra tenant**. ⚠️ **All RBAC role assignments and custom roles are permanently deleted**. **Managed identities** (system and user-assigned) break and must be re-enabled or recreated. **Key Vault** `tenantId` and access policies must be updated. Entra-integrated resources (SQL Entra admin, AKS) need reconfiguration |
| **Cancel** | Billing stops and resources are deactivated. The subscription stays **disabled for 90 days**, during which you can reactivate it, and is then **deleted with its data**. Delete the resources first for a cleaner shutdown |
| **Spending limit** | **Only** on credit-based offers (Free trial, Visual Studio, Azure Pass). **Not** on Pay-As-You-Go or EA. When it's reached, resources are **deallocated** until the next period or until you remove the limit |

```bash
az account list -o table
az account set -s "sub-app-prod"
az account show --query "{name:name, id:id, tenant:tenantId}"
az provider list --query "[?registrationState=='NotRegistered'].namespace" -o tsv
az provider register -n Microsoft.App --wait
az vm list-usage -l westeurope -o table             # compute quota usage
```
```powershell
Get-AzSubscription
Set-AzContext -Subscription "sub-app-prod"
Register-AzResourceProvider -ProviderNamespace Microsoft.App
Get-AzVMUsage -Location westeurope
```

### ⚠️ Exam traps
- "Move a subscription to a new Entra tenant. What breaks?" → **role assignments, custom roles, managed identities, Key Vault access**.
- "Deploying ACI fails with `MissingSubscriptionRegistration`" → **register the resource provider**.
- "Stop deployments automatically when the PAYG bill reaches $500" → **impossible**. There's no spending limit on PAYG. Use a **budget + action group** that runs automation (for example, a runbook that deallocates VMs).
- "Separate billing per department with central governance" → **multiple subscriptions under a management group** hierarchy, plus tags.

---

## 3. Tags

### Rules & limits
| Rule | Value |
|---|---|
| Max tags per resource / RG / subscription | **50** name-value pairs |
| Tag **name** length | 512 characters (**128 for storage accounts**) |
| Tag **value** length | 256 characters |
| Case | Names are **case-insensitive** for operations. **Values are case-sensitive** |
| Forbidden characters in names | `< > % & \ ? /` |
| Inheritance | **NONE by default.** RG tags **don't** flow to resources. Use **Policy (Modify)**, or Cost Management's **tag inheritance** setting for billing data only |
| Unsupported | Some resource types don't support tags, and **classic** resources don't either |
| Permissions | **Write** on the resource, or **Tag Contributor**, which manages tags **without** access to the resource |

### Replace vs. merge: the most common operational mistake
| Command | Behavior |
|---|---|
| `az tag create --resource-id X --tags a=1` | **Replaces ALL** existing tags on X |
| `az tag update --resource-id X --operation Merge --tags a=1` | **Adds or updates**, and keeps the others ✅ |
| `az tag update ... --operation Replace` | Replaces all |
| `az tag update ... --operation Delete --tags a=1` | Removes only the listed tags |
| `az resource tag --tags a=1 ...` | **Replaces ALL** (legacy behavior), unless you pass `--is-incremental` |
| `az group update -n rg --set tags.a=1` | Adds or updates a single tag on an RG |
| `New-AzTag -ResourceId X -Tag @{a='1'}` | **Replaces ALL** |
| `Update-AzTag -ResourceId X -Tag @{a='1'} -Operation Merge` | **Merges** ✅ |
| `Set-AzResourceGroup -Name rg -Tag @{a='1'}` | **Replaces ALL** on the RG |

```bash
RID=$(az vm show -g rg-app-prod -n vm-web01 --query id -o tsv)
az tag update --resource-id $RID --operation Merge --tags Owner=ops@contoso.com Env=Prod
az tag list --resource-id $RID

# Find everything with a tag across the subscription
az resource list --tag Env=Prod --query "[].{name:name, type:type, rg:resourceGroup}" -o table

# Copy RG tags onto all its resources (merge)
TAGS=$(az group show -n rg-app-prod --query tags -o json)
for id in $(az resource list -g rg-app-prod --query "[].id" -o tsv); do
  az tag update --resource-id $id --operation Merge --tags $(echo $TAGS | jq -r 'to_entries|map("\(.key)=\(.value)")|join(" ")')
done
```
```powershell
$rid = (Get-AzVM -ResourceGroupName rg-app-prod -Name vm-web01).Id
Update-AzTag -ResourceId $rid -Tag @{ Owner = 'ops@contoso.com'; Env = 'Prod' } -Operation Merge
Get-AzTag -ResourceId $rid
Get-AzResource -TagName Env -TagValue Prod | Select-Object Name, ResourceType, ResourceGroupName
```

### Tag strategy (Team Lead view)
| Category | Example tags |
|---|---|
| Ownership / chargeback | `CostCenter`, `Owner`, `BusinessUnit` |
| Operations | `Env` (Prod/Test/Dev), `Criticality`, `MaintenanceWindow`, `BackupPolicy` |
| Automation | `AutoShutdown=19:00`, `Schedule=OfficeHours` |
| Compliance | `DataClassification`, `Regulatory` |

Enforce the strategy with Policy: **Require a tag on resource groups** (Deny) + **Inherit a tag from the resource group if missing** (Modify, plus remediation for existing resources).

### ⚠️ Exam traps
- "Tag the RG, then group costs by that tag in Cost analysis, and resources don't show it" → tags **aren't inherited**. Use **Policy Modify** or Cost Management **tag inheritance**.
- "A script added one tag, and all the other tags disappeared" → it used a **replace** operation (`az tag create`, `New-AzTag`, `Set-AzResourceGroup -Tag`). Use **Merge**.
- "Grant a team the right to tag resources without modifying them" → **Tag Contributor**.
- "51st tag fails" → the limit is **50**.

---

## 4. Cost Management: Budgets, Alerts, Advisor

### Cost Management toolset
| Tool | Use |
|---|---|
| **Cost analysis** | Explore accumulated, daily and **forecast** costs. **Group/filter by** service, RG, location, **tag** or meter. Save views |
| **Budgets** | Thresholds that **notify** or **trigger action groups**. They **don't stop resources by themselves** |
| **Cost alerts** | **Budget alerts**, **credit alerts** (EA prepaid credit), **department spending quota alerts** (EA), **anomaly alerts** (unusual daily spend, subscription scope) |
| **Exports** | Scheduled (daily/weekly/monthly) **CSV/Parquet** exports to a **storage account**, for Power BI or a FinOps toolkit |
| **Azure Advisor** | Recommendations. The **Cost** pillar covers right-sizing and reservations |
| **Pricing calculator / TCO calculator** | Estimate new workloads / compare on-premises vs Azure |

### Budgets
| Setting | Details |
|---|---|
| **Scopes** | Billing account/profile, **management group**, **subscription**, **resource group** (plus EA departments/enrollment) |
| **Type** | **Cost** or **Usage** (quantity) budgets |
| **Reset period** | Monthly, quarterly, annually (or billing month/quarter/year) |
| **Filters** | RG, resource, **tag**, service, location, meter |
| **Alert conditions** | **Actual** or **Forecasted** % of the budget (thresholds 0.01–1000%, up to **5** per budget) |
| **Recipients** | Emails, and **action groups** (at **subscription and RG** scopes) → email/SMS, **Automation runbook**, **Logic App**, **Function**, webhook, ITSM |
| **Latency** | Cost data lags **8–24 hours**. Budgets are evaluated about every 24 hours, so a budget **can't** react in real time |
| **Permissions** | Create/edit: **Owner, Contributor, Cost Management Contributor**. View: Reader, **Cost Management Reader** |

```bicep
// Budget with actual + forecasted alerts and an action group (best expressed in Bicep/ARM)
resource budget 'Microsoft.Consumption/budgets@2023-05-01' = {
  name: 'bud-rg-app-prod'
  properties: {
    category: 'Cost'
    amount: 5000
    timeGrain: 'Monthly'
    timePeriod: { startDate: '2026-12-01', endDate: '2027-11-30' }
    filter: { tags: { name: 'Env', operator: 'In', values: [ 'Prod' ] } }
    notifications: {
      actual80: {
        enabled: true, operator: 'GreaterThan', threshold: 80, thresholdType: 'Actual'
        contactEmails: [ 'finops@contoso.com' ], contactGroups: [ actionGroupId ]
      }
      forecast100: {
        enabled: true, operator: 'GreaterThan', threshold: 100, thresholdType: 'Forecasted'
        contactEmails: [ 'finops@contoso.com' ]
      }
    }
  }
}
```
```bash
az consumption budget create --budget-name bud-sub-monthly --amount 20000 --category cost \
  --time-grain monthly --start-date 2026-12-01 --end-date 2027-11-30
az consumption budget list -o table
az consumption usage list --start-date 2026-11-01 --end-date 2026-11-30 --top 10
```
```powershell
New-AzConsumptionBudget -Name bud-rg-app -Amount 5000 -Category Cost -TimeGrain Monthly `
  -StartDate 2026-12-01 -EndDate 2027-11-30 -ResourceGroupName rg-app-prod `
  -ContactEmail finops@contoso.com -NotificationKey actual80 -NotificationThreshold 80 -NotificationEnabled
Get-AzConsumptionBudget
```

### Azure Advisor
- **Five categories** (aligned with the Well-Architected Framework): **Cost**, **Security** (fed by Defender for Cloud), **Reliability**, **Performance**, **Operational Excellence**.
- Typical **Cost** recommendations:
  - **Right-size or shut down underutilized VMs**. The **CPU threshold** and **lookback period** are configurable per subscription.
  - **Buy reservations or savings plans** based on usage.
  - **Delete idle resources**, such as unattached disks, idle gateways and unused public IPs.
  - **Use Standard storage for snapshots**.
- **Advisor score**: a % per category, which tracks progress.
- **Postpone** or **dismiss** recommendations, and configure **Advisor alerts**. These are **activity log alerts** in Azure Monitor that fire when a **new** recommendation appears, so you can route them to action groups.
- Advisor **doesn't act automatically**. Remediation is manual or uses a "Quick Fix" where one is available.

```bash
az advisor recommendation list --category Cost -o table
az advisor configuration update --low-cpu-threshold 10           # VM right-sizing sensitivity (%)
az advisor recommendation disable --ids <recommendationId> --days 30   # postpone
```
```powershell
Get-AzAdvisorRecommendation -Category Cost | Select-Object ImpactedValue, ShortDescriptionProblem, Impact
Set-AzAdvisorConfiguration -LowCpuThreshold 10
```

### Cost optimization levers (decision table)
| Scenario | Lever |
|---|---|
| Steady 24×7 VM for 3 years | **Reserved Instance** (1/3 years, up to ~72% off). Scope: shared, subscription, RG or MG |
| Mixed and changing compute families/regions | **Savings plan for compute** (hourly $ commitment) |
| Interruptible batch/dev | **Spot VMs** |
| Existing Windows Server / SQL licenses with SA | **Azure Hybrid Benefit** |
| Dev/test VMs only in office hours | **Auto-shutdown** / Automation schedules + deallocate |
| Non-prod subscriptions | **Dev/Test pricing** (Visual Studio subscribers) |
| Find who spends what | **Tags** + Cost analysis "Group by tag" + exports |

### ⚠️ Exam traps
- "Budget reached 100%, but resources keep running" → by design. Budgets **only alert**. To stop resources, attach an **action group** that runs a **runbook, Logic App or Function**.
- "Alert **before** the money is spent" → a **Forecasted** threshold.
- "Notify when a new Advisor cost recommendation appears" → an **Advisor alert** (activity log alert) + an action group.
- "Least privilege for a FinOps analyst to view costs and create budgets for a subscription" → **Cost Management Contributor**. To only view, use **Cost Management Reader**.
- "Advisor isn't recommending resizing a VM at 8% CPU" → raise the **low CPU threshold** in the Advisor configuration.
- "Report monthly costs automatically to a storage account for Power BI" → **Cost Management exports**.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Manage resource groups (Azure portal / CLI / PowerShell)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli)
- [Azure Resource Manager overview (resource group location/metadata)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Use tags to organize your Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
- [Tag support for Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-support)
- [Group and allocate costs using tag inheritance](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/enable-tag-inheritance)
- [Transfer an Azure subscription to a different Microsoft Entra directory](https://learn.microsoft.com/en-us/azure/role-based-access-control/transfer-subscription)
- [Azure spending limit](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/spending-limit)
- [Resolve errors for resource provider registration](https://learn.microsoft.com/en-us/azure/azure-resource-manager/troubleshooting/error-register-resource-provider)
- [Azure subscription and service limits, quotas, and constraints](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Create and manage budgets](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Manage costs with budgets and action groups (automation)](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/cost-management-budget-scenario)
- [Use cost alerts to monitor usage and spending](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-mgt-alerts-monitor-usage-spending)
- [Cost Management exports](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports)
- [Azure Advisor overview](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview)
- [Reduce service costs with Azure Advisor](https://learn.microsoft.com/en-us/azure/advisor/advisor-reference-cost-recommendations)
- [Create Azure Advisor alerts](https://learn.microsoft.com/en-us/azure/advisor/advisor-alerts-portal)
- [Microsoft.Consumption/budgets – Bicep/ARM reference](https://learn.microsoft.com/en-us/azure/templates/microsoft.consumption/budgets)
- [GitHub – Microsoft FinOps toolkit](https://github.com/microsoft/finops-toolkit)
