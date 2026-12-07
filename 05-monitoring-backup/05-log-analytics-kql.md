# Azure Monitor: Metrics, Logs (KQL), Alerts, Insights & Connection Monitor

> **Exam domain:** Monitor and maintain Azure resources (**10–15%**, skills measured as of April 17, 2026).
> **Official skills covered:** Interpret metrics in Azure Monitor · Configure log settings in Azure Monitor · Query and analyze logs in Azure Monitor · Set up alert rules, action groups, and alert processing rules in Azure Monitor · Configure and interpret monitoring of virtual machines, storage accounts, and networks by using Azure Monitor Insights · Use Azure Network Watcher and Connection Monitor.
> Backup and Site Recovery are in [05-azure-backup-recovery.md](05-azure-backup-recovery.md). Network Watcher diagnostics (IP flow verify, next hop, NSG diagnostics, VNet flow logs) are covered in depth in [../04-virtual-networking/04-vnet-peering-routing.md](../04-virtual-networking/04-vnet-peering-routing.md).

---

## 1. Azure Monitor Data Platform

| Data type | Store | Collected by default? | Retention | Query with |
|---|---|---|---|---|
| **Platform metrics** | Azure Monitor **Metrics** (time-series DB) | ✅ Yes, for every resource | **93 days** | Metrics Explorer, alert rules, REST |
| **Guest OS metrics** (inside VM) | Metrics **and/or** Logs (`Perf` / `InsightsMetrics`) | ❌ Needs the **Azure Monitor Agent (AMA)** + a **DCR** | Per destination | Metrics Explorer / KQL |
| **Activity log** (control plane: who did what) | Activity log | ✅ Yes, subscription-level | **90 days** | Portal, `az monitor activity-log`. Send it to a workspace for KQL and longer retention |
| **Resource logs** (data plane, e.g. Key Vault access, storage reads) | Nothing until routed | ❌ Needs a **diagnostic setting** | Per destination | KQL (Log Analytics) |
| **Entra ID logs** (sign-ins, audit) | Entra | ✅ (30 days with P1/P2) | — | Export via Entra **diagnostic settings** |

### Metrics Explorer: interpretation rules
- **Aggregation matters.** Use **Avg** for CPU %, **Sum** for counts such as transactions and bytes, and **Max** for spikes. Also look at the **Count** of samples.
- **Time granularity** goes down to 1 minute. The chart auto-adjusts the grain for long ranges, so **short spikes get averaged away**.
- **Splitting and filtering** by a dimension (e.g. `ResponseType`, `ApiName`, `LUN`) shows *which* operation is failing.
- Metrics Explorer can **chart several resources of the same type in the same region**, or add charts to a dashboard or workbook.
- **Typical metrics to know:**
  - VM: `Percentage CPU`, `Available Memory Bytes` (needs the guest agent on older images), `Disk Read/Write Operations/Sec`, `Network In/Out Total`, `VmAvailabilityMetric`.
  - Storage: `Availability`, `SuccessE2ELatency` vs `SuccessServerLatency` (a large gap means a **client or network** issue), `Transactions` split by `ResponseType` (throttling = `ServerBusyError`/`ClientThrottlingError`), `UsedCapacity`.
  - Disks: `Data Disk IOPS Consumed Percentage`, `OS Disk Bandwidth Consumed Percentage` (≈100% means the **disk is capped**), `VM Cached/Uncached IOPS Consumed %` (VM-level cap).

```bash
# Metric definitions & values
az monitor metrics list-definitions --resource $VM_ID -o table
az monitor metrics list --resource $VM_ID --metric "Percentage CPU" --interval PT5M --aggregation Average Maximum --start-time 2026-12-06T00:00:00Z
az monitor metrics list --resource $SA_ID --metric Transactions --filter "ResponseType eq '*'" --aggregation Total

# Activity log: who deleted something in the last day
az monitor activity-log list --offset 1d --query "[?contains(operationName.value,'delete')].{when:eventTimestamp, who:caller, op:operationName.value, rg:resourceGroupName, status:status.value}" -o table
```
```powershell
Get-AzMetric -ResourceId $vmId -MetricName "Percentage CPU" -TimeGrain 00:05:00 -AggregationType Maximum -StartTime (Get-Date).AddHours(-6)
Get-AzActivityLog -StartTime (Get-Date).AddDays(-1) | Where-Object { $_.OperationName.Value -like "*delete*" } |
  Select-Object EventTimestamp, Caller, @{n='Op';e={$_.OperationName.Value}}, ResourceGroupName
```

### ⚠️ Exam traps
- **"Retain platform metrics for 1 year"** → route them with a **diagnostic setting** to a workspace or storage account. Metrics stay **93 days** in the metrics store.
- **"Who stopped the VM yesterday?"** → **Activity log**. Resource logs and guest logs don't hold control-plane operations.
- **"Monitor memory usage inside the VM"** → guest metrics need **AMA + a DCR**. They aren't platform metrics.

---

## 2. Log Settings: Diagnostic Settings & Data Collection Rules

### Diagnostic settings (for Azure resources and platform logs)
- They route **resource logs** (by **category** or **category group**: `allLogs`, `audit`) and/or **platform metrics** to one or more destinations:

| Destination | Use |
|---|---|
| **Log Analytics workspace** | KQL, alerts, workbooks, Insights |
| **Storage account** | Cheap archive or compliance. Use immutable storage for WORM |
| **Event Hubs** | Stream to a SIEM or third party (Splunk, etc.) |
| **Partner solutions** | Datadog, Elastic and others (native integrations) |

- A resource can have **up to 5 diagnostic settings**. Each **destination type** can appear only once **per setting**.
- **Destination region:**
  - The **storage account** and **event hub** must be in the **same region** as the resource (except for global resources).
  - The **workspace** can be in **any region**.
- **Destination tables:**
  - **Resource-specific** tables (e.g. `StorageBlobLogs`, `AzureFirewallNetworkRule`) are **preferred** over the legacy **`AzureDiagnostics`** table.
  - Many services now support only resource-specific mode.
- **Activity log export:** use a **subscription-level** diagnostic setting, which lands in the `AzureActivity` table. **Entra ID** uses its own diagnostic settings at the tenant level (`SigninLogs`, `AuditLogs`).
- **At scale:** assign the built-in **Azure Policy** initiatives "Enable allLogs category group resource logging…" (DeployIfNotExists) instead of configuring resources one by one.

```bash
# Key Vault: all logs + metrics to workspace
az monitor diagnostic-settings create -n diag-to-law --resource $KV_ID \
  --workspace $LAW_ID --export-to-resource-specific true \
  --logs '[{"categoryGroup":"allLogs","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'

# Storage: diagnostics are per SERVICE sub-resource (blob/file/queue/table)
az monitor diagnostic-settings create -n blob-diag --resource "$SA_ID/blobServices/default" --workspace $LAW_ID \
  --logs '[{"category":"StorageRead","enabled":true},{"category":"StorageWrite","enabled":true},{"category":"StorageDelete","enabled":true}]'

# Activity log -> workspace (subscription scope)
az monitor diagnostic-settings subscription create -n activity-to-law --location westeurope \
  --workspace $LAW_ID --logs '[{"category":"Administrative","enabled":true},{"category":"Policy","enabled":true},{"category":"ServiceHealth","enabled":true}]'

az monitor diagnostic-settings categories list --resource $KV_ID -o table
```
```powershell
$log = New-AzDiagnosticSettingLogSettingsObject -CategoryGroup allLogs -Enabled $true
$met = New-AzDiagnosticSettingMetricSettingsObject -Category AllMetrics -Enabled $true
New-AzDiagnosticSetting -Name diag-to-law -ResourceId $kvId -WorkspaceId $lawId -Log $log -Metric $met -LogAnalyticsDestinationType Dedicated
```

### Agents & Data Collection Rules (for VMs, VMSS and Arc servers)

| Agent | Status |
|---|---|
| **Azure Monitor Agent (AMA)** | ✅ **The only supported agent**. It's configured by **Data Collection Rules (DCRs)** |
| Log Analytics agent (MMA/OMS) | ❌ **Retired 31 Aug 2024** |
| Azure Diagnostics extension (WAD/LAD) | ❌ Retirement announced for **31 Mar 2026**. Migrate to AMA |
| Dependency agent | ⚠️ Only for the VM Insights **Map**, which **retires 30 Jun 2028** |

- **DCR** = **what** to collect (Windows events by XPath, Syslog facilities, perf counters, text and JSON logs, IIS logs) + optional **transformations (KQL)** + **where** to send it.
- **DCR association (DCRA)** links a DCR to a VM, VMSS or Arc machine. A **many-to-many** relationship is allowed.
- AMA uses the VM's **managed identity** (system-assigned is enabled automatically through the portal). **On-premises servers** need **Azure Arc** first.
- **Ingestion-time transformations** in the DCR can **filter or mask** data before ingestion, which reduces cost.

```bash
# Install AMA (Windows) on a VM
az vm extension set --name AzureMonitorWindowsAgent --publisher Microsoft.Azure.Monitor --vm-name vm-web01 -g rg-app --enable-auto-upgrade true
# Associate an existing DCR
az monitor data-collection rule association create --name dcra-web01 --rule-id $DCR_ID --resource $VM_ID
```
```powershell
Set-AzVMExtension -ResourceGroupName rg-app -VMName vm-web01 -Name AzureMonitorWindowsAgent `
  -Publisher Microsoft.Azure.Monitor -ExtensionType AzureMonitorWindowsAgent -TypeHandlerVersion 1.0 -EnableAutomaticUpgrade $true
New-AzDataCollectionRuleAssociation -AssociationName dcra-web01 -ResourceUri $vmId -DataCollectionRuleId $dcrId
```

### ⚠️ Exam traps
- **"Collect the Security event log / Syslog from 200 VMs into a workspace"** → **AMA + a DCR**, with the DCR **associated** to the VMs or assigned through Azure Policy. The answer **isn't** a diagnostic setting, because diagnostic settings don't read guest OS logs.
- **"Collect logs from on-premises servers"** → **Azure Arc** first, then AMA + DCR.
- **"Send storage account blob logs to a workspace"** → a diagnostic setting on the **blobServices/default** sub-resource, not just on the account.
- **"Archive resource logs in a storage account in another region"** → **not allowed**. The storage account must be in the same region.

---

## 3. Log Analytics Workspace Design

### Access control
- **Access mode:**
  - **Workspace-context:** the user is granted on the workspace and sees all tables they're allowed to.
  - **Resource-context:** the user opens **Logs** from a VM or other resource and sees only that resource's data, if the workspace setting is "**Use resource or workspace permissions**".
- **Roles:**
  - **Log Analytics Reader** queries all data.
  - **Log Analytics Contributor** also edits settings.
  - **Monitoring Reader / Contributor** covers alerts and settings, but **not data**.
- **Table-level RBAC** is granular. It works through custom roles on `.../tables/<name>` or **granular RBAC** with conditions.

### Retention & table plans

| Plan | Purpose | Interactive retention | Query | Alerts | Cost |
|---|---|---|---|---|---|
| **Analytics** | Default, full KQL | **30 days** default (31 days on Sentinel/App Insights tables), configurable up to **2 years** | Full KQL, joins | ✅ | Highest ingestion |
| **Basic** | Troubleshooting, high-volume verbose logs | 30 days (fixed) | Limited KQL, single table. **Pay per query** | Limited / ❌ | Low ingestion |
| **Auxiliary** | Low-touch audit / compliance data | 30 days | Slow, limited KQL. Pay per query | ❌ | Lowest |

- **Total retention**, which adds **long-term retention**, can reach **12 years**. Data in long-term retention is queried through **search jobs** or **restore**.
- Plan changes are limited to **one switch per table per week**.
- **Cost controls:**
  - **Commitment tiers** start at 100 GB/day.
  - A **daily cap** stops ingestion when it's reached, except for some security tables. Data is **lost** for the rest of the day, so a cap is no substitute for fixing noisy sources.
  - **DCR transformations** filter data before ingestion.
- **Design:** use **as few workspaces as possible**. Split only for **data sovereignty or region**, **hard tenant separation** or billing. Cross-workspace queries use `workspace("name").Table`.

```bash
az monitor log-analytics workspace create -g rg-mon -n law-prod-weu -l westeurope --retention-time 90 --sku PerGB2018
az monitor log-analytics workspace update -g rg-mon -n law-prod-weu --quota 50          # daily cap (GB)
az monitor log-analytics workspace table update -g rg-mon --workspace-name law-prod-weu -n ContainerLogV2 --plan Basic
az monitor log-analytics workspace table update -g rg-mon --workspace-name law-prod-weu -n SecurityEvent --retention-time 180 --total-retention-time 2556
```

---

## 4. KQL: Query & Analyze Logs

### Core operators (pipeline, top to bottom)

| Operator | Purpose | Example |
|---|---|---|
| `where` | Filter rows (put **time filters first**) | `where TimeGenerated > ago(1h)` |
| `project` / `project-away` / `project-rename` | Select, drop or rename columns | `project Computer, CounterValue` |
| `extend` | Add calculated columns | `extend GB = Quantity/1024` |
| `summarize ... by` | Aggregate | `summarize avg(CounterValue) by bin(TimeGenerated, 5m), Computer` |
| `count`, `dcount()`, `countif()`, `avg()`, `max()`, `percentile()`, `arg_max()` | Aggregations | `summarize arg_max(TimeGenerated, *) by Computer` (latest row per computer) |
| `top N by` / `sort by` / `take` | Order and limit | `top 10 by Count desc` |
| `distinct` | Unique values | `distinct Computer` |
| `join kind=inner/leftouter/leftanti` | Combine tables | Machines missing heartbeat = `leftanti` |
| `union` | Append tables | `union Event, Syslog` |
| `let` | Variables / sub-queries | `let threshold = 90;` |
| `parse` / `extract()` / `parse_json()` | Extract from strings / JSON | `parse_json(Properties).statusCode` |
| `bin()` | Time buckets | `bin(TimeGenerated, 1h)` |
| `render` | Chart | `render timechart` |
| `search` | Full-text across tables (slow, avoid in alerts) | `search "error"` |

**String operators:** `==` is case-sensitive and `=~` is case-insensitive. `has` matches **whole terms** and is fast (indexed). `contains` matches **substrings** and is slow. `startswith`, `in`, `!in`, `matches regex`.

### Exam-style queries

```kusto
// 1. VMs that stopped sending heartbeat in the last 15 minutes
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer
| where LastSeen < ago(15m)

// 2. Average CPU per computer, 5-minute buckets, chart
Perf
| where TimeGenerated > ago(4h)
| where ObjectName == "Processor" and CounterName == "% Processor Time" and InstanceName == "_Total"
| summarize AvgCPU = avg(CounterValue) by bin(TimeGenerated, 5m), Computer
| render timechart

// 3. Low free disk space (Windows logical disk, AMA perf counters)
Perf
| where ObjectName == "LogicalDisk" and CounterName == "% Free Space" and InstanceName != "_Total"
| summarize arg_max(TimeGenerated, CounterValue) by Computer, InstanceName
| where CounterValue < 10

// 4. Windows errors from the System log, top sources
Event
| where TimeGenerated > ago(1d) and EventLog == "System" and EventLevelName == "Error"
| summarize Count = count() by Source
| top 10 by Count desc

// 5. Who deleted resources (Activity log in workspace)
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue endswith "/DELETE" and ActivityStatusValue == "Success"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup, _ResourceId

// 6. Failed sign-ins by user (Entra logs routed to workspace)
SigninLogs
| where TimeGenerated > ago(1d) and ResultType != "0"
| summarize Failures = count() by UserPrincipalName, ResultDescription
| order by Failures desc

// 7. Storage: throttled / failed requests by operation
StorageBlobLogs
| where TimeGenerated > ago(1h) and StatusCode >= 400
| summarize count() by OperationName, StatusCode, StatusText
| order by count_ desc

// 8. Azure Firewall denied flows (resource-specific table)
AZFWNetworkRule
| where TimeGenerated > ago(1h) and Action == "Deny"
| summarize Hits = count() by SourceIp, DestinationIp, DestinationPort
| top 20 by Hits

// 9. Ingestion cost: which tables are biggest (billable GB, last 30 days)
Usage
| where TimeGenerated > ago(30d) and IsBillable == true
| summarize GB = sum(Quantity) / 1024 by DataType
| sort by GB desc

// 10. Machines in inventory with no heartbeat at all (leftanti join)
let expected = datatable(Computer:string) ["vm-web01","vm-web02","vm-sql01"];
expected
| join kind=leftanti (Heartbeat | where TimeGenerated > ago(1h) | distinct Computer) on Computer
```

```bash
az monitor log-analytics query -w <workspaceCustomerId> \
  --analytics-query "Heartbeat | summarize LastSeen=max(TimeGenerated) by Computer | where LastSeen < ago(15m)" -t P1D -o table
```
```powershell
$q = 'Perf | where CounterName == "% Processor Time" | summarize avg(CounterValue) by Computer'
(Invoke-AzOperationalInsightsQuery -WorkspaceId $workspaceCustomerId -Query $q -Timespan (New-TimeSpan -Hours 4)).Results
```

### ⚠️ Exam traps
- **Fill-in-the-blank KQL questions** test:
  - Operator order, e.g. `summarize` **before** `render`, and `where` **before** `summarize` for performance.
  - `bin()` for time buckets.
  - `has` vs `contains`.
  - `count()` vs `dcount()`.
- **The query scope** (workspace vs resource) changes which rows you see. "User sees only their VM's logs" → **resource-context** access.
- **`Heartbeat`** is the table for VM availability, **`Perf`** (or `InsightsMetrics` for VM Insights) for counters, **`Event`** for Windows events, **`Syslog`** for Linux, and **`AzureActivity`** for control plane.

---

## 5. Alerts, Action Groups & Alert Processing Rules

### Alert rule types

| Type | Signal | Notes |
|---|---|---|
| **Metric alert** | Platform or custom metrics | Near real time (1-min frequency). **Static or Dynamic thresholds** (ML baseline with sensitivity High/Medium/Low). **Multi-resource** rules work for the same type in the **same region**. Stateful by default |
| **Log search alert** | KQL over a workspace or resource | Frequency from 1 min to 24 h. **Dimensions** split per resource. Can be stateful (auto-resolve) or stateless. **Simple log search alerts** evaluate per row for near real-time |
| **Activity log alert** | Administrative events (e.g. "Delete VM"), Service Health, Resource Health, Policy, Autoscale | Subscription-level, **free**, always stateless |
| **Service Health alert** | Azure **service incidents**, planned maintenance and advisories for your regions and services | Activity log alert, category ServiceHealth |
| **Resource Health alert** | A **specific resource** becomes Unavailable or Degraded | Activity log alert, category ResourceHealth |
| **Prometheus alert** | Managed Prometheus (AKS) | PromQL |
| **Smart detection** | Application Insights anomalies | |

- **Severity:** **Sev 0** (Critical) through **Sev 4** (Verbose).
- **States:**
  - **Alert state** (user-managed): New → Acknowledged → Closed.
  - **Monitor condition** (system-managed): Fired → Resolved.

### Action groups
- An action group is a reusable set of **notifications** (email, SMS, push to the Azure mobile app, voice, **email Azure Resource Manager role**) and **actions** (Azure Function, Logic App, Automation runbook, **webhook / secure webhook**, ITSM, Event Hubs).
- It is a **global** resource and can be shared by many rules.
- **Rate limits:**
  - **SMS** and **voice**: no more than **1 every 5 minutes** per phone number.
  - **Email**: no more than **100 per hour** per address.
  - Rate-limited recipients receive a notification saying so.
  - Overall caps also apply per subscription (300 notifications per minute per region) and per alert rule (100 every 5 minutes per region).
- An action group allows **up to 10 webhook actions**.
- **"Email Azure Resource Manager role"** emails everyone holding a role, e.g. Owner, on the subscription. Only **user** members get the email. **Groups and service principals** don't, so verify the current behavior in the docs.
- **Common alert schema:** a standardized JSON payload for all alert types. Enable it per action for easier parsing in Logic Apps and Functions.

### Alert processing rules (APR)
- An APR applies to **fired alerts** at a scope (subscription, RG or resources), with filters (severity, alert rule, resource type, monitor service…) and an optional **schedule** (one-off or recurring).
- **Two kinds:**
  - **Suppress notifications**, e.g. during a maintenance window. The **alert still fires** and is recorded, but **its action groups don't run**.
  - **Apply action groups** at scale, e.g. "add the on-call AG to every Sev0 alert in the subscription".
- **Suppression wins** over adding action groups.
- An APR **doesn't stop alert evaluation**. To stop evaluation, **disable the alert rule**.
- The limit is **1,000 APRs per subscription**.

```bash
# Action group
az monitor action-group create -g rg-mon -n ag-ops --short-name ops \
  --action email ops-mail ops@contoso.com usecommonalertschema \
  --action sms ops-sms 34 600000000 \
  --action webhook teams-hook https://contoso.webhook.office.com/... usecommonalertschema

# Metric alert: CPU > 85% avg over 5 min (static)
az monitor metrics alert create -g rg-mon -n alert-cpu-high --scopes $VM_ID \
  --condition "avg Percentage CPU > 85" --window-size 5m --evaluation-frequency 1m \
  --severity 2 --action ag-ops --description "CPU high"

# Metric alert with dynamic threshold, multi-resource (all VMs in an RG, same region)
az monitor metrics alert create -g rg-mon -n alert-cpu-dyn \
  --scopes /subscriptions/<sub>/resourceGroups/rg-app --region westeurope --target-resource-type Microsoft.Compute/virtualMachines \
  --condition "avg Percentage CPU > dynamic medium 2 of 4 since 2026-12-01T00:00:00Z" --action ag-ops

# Log search alert: heartbeat missing, split per computer
az monitor scheduled-query create -g rg-mon -n alert-heartbeat --scopes $LAW_ID \
  --condition "count 'Hb' > 0" \
  --condition-query Hb="Heartbeat | summarize LastSeen=max(TimeGenerated) by Computer | where LastSeen < ago(10m)" \
  --evaluation-frequency 5m --window-size 15m --severity 1 --action-groups $AG_ID --auto-mitigate true

# Activity log alert: any VM deletion in the subscription
az monitor activity-log alert create -g rg-mon -n alert-vm-delete --scope /subscriptions/<sub> \
  --condition category=Administrative and operationName=Microsoft.Compute/virtualMachines/delete and status=Succeeded \
  --action-group $AG_ID

# Service Health alert (incidents + maintenance in West Europe)
az monitor activity-log alert create -g rg-mon -n alert-svc-health --scope /subscriptions/<sub> \
  --condition category=ServiceHealth --action-group $AG_ID

# Alert processing rule: suppress Saturday 22:00-02:00 maintenance for rg-app
az monitor alert-processing-rule create -g rg-mon -n apr-maint-weekly \
  --scopes /subscriptions/<sub>/resourceGroups/rg-app --rule-type RemoveAllActionGroups \
  --schedule-recurrence-type Weekly --schedule-recurrence Saturday \
  --schedule-recurrence-start-time 22:00:00 --schedule-recurrence-end-time 23:59:59 --schedule-time-zone "W. Europe Standard Time"

# Alert processing rule: add on-call AG to all Sev0 alerts in the subscription
az monitor alert-processing-rule create -g rg-mon -n apr-sev0-oncall --scopes /subscriptions/<sub> \
  --rule-type AddActionGroups --action-groups $AG_ONCALL_ID --filter-severity Equals Sev0
```
```powershell
$email = New-AzActionGroupEmailReceiverObject -Name ops-mail -EmailAddress ops@contoso.com -UseCommonAlertSchema $true
New-AzActionGroup -ResourceGroupName rg-mon -Name ag-ops -ShortName ops -Location global -EmailReceiver $email

$crit = New-AzMetricAlertRuleV2Criteria -MetricName "Percentage CPU" -TimeAggregation Average -Operator GreaterThan -Threshold 85
Add-AzMetricAlertRuleV2 -ResourceGroupName rg-mon -Name alert-cpu-high -TargetResourceId $vmId `
  -WindowSize 00:05:00 -Frequency 00:01:00 -Condition $crit -Severity 2 -ActionGroupId $agId
```

### ⚠️ Exam traps
- **"Notify when Azure has an outage affecting your region"** → **Service Health alert**. "Notify when *my* VM becomes unavailable because of a platform issue" → **Resource Health alert**.
- **"Stop notifications during a maintenance window without deleting rules"** → **alert processing rule** with a suppression schedule.
- **"The operator gets only 1 SMS although 10 alerts fired in 2 minutes"** → **SMS rate limit** of 1 every 5 minutes per number.
- **"Single alert rule for CPU on 50 VMs across 3 regions"** → multi-resource metric alerts need the **same region**, so create **3 rules**. A **log search alert** with **dimensions** is the alternative.
- **"Alert when CPU deviates from normal pattern"** → **dynamic thresholds**.
- **"Alert for when someone creates a public IP"** → an **activity log alert** on `Microsoft.Network/publicIPAddresses/write`. To prevent it, use Azure Policy instead.
- **"Run a script to fix the problem automatically"** → an action group with an **Automation runbook**, Function or Logic App.

---

## 6. Azure Monitor Insights (VMs, Storage, Networks)

| Insight | What it gives | Requirements |
|---|---|---|
| **VM Insights** | Performance workbooks (CPU, memory, disk, network across VMs and VMSS), top-N, trends. **Map** of processes and dependencies (legacy) | **AMA + VM Insights DCR** (perf → `InsightsMetrics`). The Map needs **process/dependency** collection, and **Map + Dependency agent retire 30 Jun 2028** (no new portal onboarding since 30 Sep 2025). Enable at scale with **Azure Policy** |
| **Storage Insights** | Availability, performance (E2E vs server latency), failures and capacity across **all accounts** in a subscription | **None**. It's built on platform metrics. Add a diagnostic setting for **log-based** failure drill-down |
| **Network Insights** | A topology and health view of all network resources: dependency view for LB, App Gateway, VPN/ER gateways and Firewall; **Connectivity** tab (Connection Monitor results); **Traffic** tab (flow logs / traffic analytics); diagnostic toolkit | None for the health view. Connection Monitor and flow logs need their own configuration |
| **Container Insights** | AKS nodes, pods, container logs | AMA (containerized) + DCR. Often paired with Managed Prometheus |
| **Workbooks** | Custom interactive reports combining metrics, logs, ARG and parameters | Templates in each Insight are workbooks you can copy and edit |

```bash
# Enable VM Insights at scale: assign the built-in initiative
az policy assignment create -n enable-vminsights --display-name "Enable Azure Monitor for VMs with AMA" \
  --policy-set-definition "<initiative-id: 'Enable Azure Monitor for VMs with Azure Monitoring Agent(AMA)'>" \
  --scope /subscriptions/<sub> --mi-system-assigned --location westeurope \
  --params '{"dcrResourceId":{"value":"'"$DCR_ID"'"}}'
```

### Interpretation cheatsheet
- **VM Insights "Available Memory" low + high disk IOPS** → paging. Resize to more RAM.
- **Storage Insights:** **E2E latency ≫ server latency** → the client, the network or a slow consumer. **Both** high → the throttling or partition limit has been reached. Check `ServerBusyError` and spread the load.
- **Storage Insights "Availability" < 100%** → split `Transactions` by **ResponseType**. `ClientOtherError` is often expected, e.g. 404 on existence checks. `AuthorizationError` points to SAS, RBAC or firewall problems.
- **Network Insights** shows a resource in red → open its health or alerts. For connectivity problems between endpoints, go to Connection Monitor.

---

## 7. Network Watcher & Connection Monitor

### Network Watcher (regional; auto-enabled per region in `NetworkWatcherRG`)

| Tool | Answers | Scope |
|---|---|---|
| **IP flow verify** | "Is this 5-tuple **allowed or denied** by an NSG, and by **which rule**?" | One VM NIC |
| **NSG diagnostics** | Same idea, but for **any** source (IP, service tag) including **multiple NSGs** (subnet + NIC) | VM, VMSS, App Gateway… |
| **Next hop** | "Where does traffic to IP X go (VirtualAppliance, Internet, VNetPeering, None…), and which **route table**?" | UDR troubleshooting |
| **Effective security rules / effective routes** | Merged NSG rules / route table on a NIC | NIC |
| **Connection troubleshoot** | **One-time** test of TCP/ICMP reachability from a VM to a VM, FQDN or IP. Shows hops, latency and the blocking component | Ad hoc |
| **Packet capture** | Capture traffic on a VM or VMSS (needs the **Network Watcher extension**), with filters, saved to storage or a local file | Deep troubleshooting |
| **VPN troubleshoot** | Diagnoses VPN gateways and connections | Gateways |
| **Topology** | Visual map of a VNet's resources | Subscription/VNet |
| **VNet flow logs** + **Traffic analytics** | Flow records (allowed/denied, bytes) for a whole VNet → storage → Log Analytics analytics | Replaces **NSG flow logs** (retire **30 Sep 2027**, no new ones since 30 Jun 2025) |

### Connection Monitor (continuous monitoring)
- It **continuously** tests reachability, **latency (RTT)** and **% failed checks** between **sources** and **destinations**, and keeps history and alerts.
- Classic Connection Monitor and Network Performance Monitor are **retired**.
- **Building blocks:**
  - **Connection monitor** (regional resource in Network Watcher) → **test groups**.
  - A test group holds **sources** (Azure VMs or VMSS with the **Network Watcher agent extension**, or on-premises and Arc machines with **AMA** / Arc agent), **destinations** (VMs, FQDNs, URLs, IPs, M365 endpoints) and **test configurations** (TCP port, HTTP(S) with status codes, ICMP; frequency; thresholds).
- **Outputs:**
  - Metrics: `ChecksFailedPercent`, `RoundTripTimeMs`.
  - A **topology view with per-hop issues**, e.g. a hop blocked by an NSG or UDR.
  - Logs in a **Log Analytics** workspace (`NWConnectionMonitorTestResult`, `NWConnectionMonitorPathResult`).
- **Alerts** come from metric alerts on the connection monitor resource.

```bash
# Network Watcher one-off tools
az network watcher test-ip-flow --vm vm-web01 -g rg-app --direction Inbound --protocol TCP \
  --local 10.1.1.4:443 --remote 203.0.113.10:50000
az network watcher show-next-hop --vm vm-web01 -g rg-app --source-ip 10.1.1.4 --dest-ip 10.2.0.4
az network watcher test-connectivity --source-resource vm-web01 -g rg-app --dest-address sql01.contoso.local --dest-port 1433
az network watcher packet-capture create -g rg-app --vm vm-web01 -n cap1 --storage-account stdiag01 --time-limit 300 \
  --filters '[{"protocol":"TCP","localPort":"443"}]'

# Network Watcher agent (required for Connection Monitor / packet capture on VMs)
az vm extension set --vm-name vm-web01 -g rg-app --name NetworkWatcherAgentWindows --publisher Microsoft.Azure.NetworkWatcher

# Connection Monitor: VM -> SQL on 1433 every 60s, results to workspace
az network watcher connection-monitor create -n cm-web-to-sql -l westeurope \
  --endpoint-source-name web01 --endpoint-source-resource-id $VM_ID \
  --endpoint-dest-name sql01 --endpoint-dest-address 10.2.0.4 \
  --test-config-name tcp1433 --protocol Tcp --tcp-port 1433 --frequency 60 \
  --workspace-ids $LAW_ID
az network watcher connection-monitor list -l westeurope -o table
```
```powershell
Test-AzNetworkWatcherIPFlow -NetworkWatcher $nw -TargetVirtualMachineId $vm.Id -Direction Inbound -Protocol TCP `
  -LocalIPAddress 10.1.1.4 -LocalPort 443 -RemoteIPAddress 203.0.113.10 -RemotePort 50000
Get-AzNetworkWatcherNextHop -NetworkWatcher $nw -TargetVirtualMachineId $vm.Id -SourceIPAddress 10.1.1.4 -DestinationIPAddress 10.2.0.4
Test-AzNetworkWatcherConnectivity -NetworkWatcher $nw -SourceId $vm.Id -DestinationAddress sql01.contoso.local -DestinationPort 1433
```

### ⚠️ Exam traps — which tool?

| Requirement | Tool |
|---|---|
| "Determine whether an NSG blocks RDP from a specific IP" | **IP flow verify** (or NSG diagnostics) |
| "Traffic to 10.2.0.4 isn't reaching the firewall NVA" | **Next hop** |
| "**Continuously** monitor latency between on-premises and an Azure VM and alert on packet loss" | **Connection Monitor** |
| "One-time check whether VM1 can reach VM2 on port 1433" | **Connection troubleshoot** |
| "Capture packets to analyze in Wireshark" | **Packet capture** |
| "Identify top talkers / which IPs communicate with the VNet" | **VNet flow logs + Traffic analytics** |
| "Monitor the health of all LBs and gateways in one view" | **Network Insights** |
| "Connection Monitor shows no data from an Azure VM" | The **Network Watcher agent extension** is missing, or an NSG blocks the test port |

---

## 8. Activity Log, Service Health & Resource Health (quick reference)

| Feature | Scope | Question it answers |
|---|---|---|
| **Activity log** | Subscription (control plane) | Who did what, when, and with what result |
| **Service Health** | Your subscriptions × regions × services | Is **Azure** having an incident, or is maintenance planned? (Health advisories, security advisories) |
| **Resource Health** | A single resource | Is **this resource** healthy, and if not, was it platform- or user-initiated? It keeps 30 days of history |
| **Azure Status page** | Global | A public view of widespread outages (not personalized) |

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Monitor docs – Metrics overview & Metrics Explorer](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-platform-metrics)
- [Azure Monitor docs – Diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)
- [Azure Monitor docs – Azure Monitor Logs overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs)
- [Azure Monitor docs – Table plans (Analytics / Basic / Auxiliary)](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-table-plans)
- [Azure Monitor docs – Configure data retention](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure)
- [Azure Monitor docs – Manage access to Log Analytics workspaces](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/manage-access)
- [Azure Monitor docs – Data collection rules overview](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview)
- [Azure Monitor docs – Migrate from WAD/LAD to Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration-wad-lad)
- [Azure Monitor docs – VM Insights Map & Dependency Agent retirement](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-maps-retirement)
- [Azure Updates (via mc.merill.net) – AZ491629: VM Insights Map & Dependency Agent retire 30 Jun 2028](https://mc.merill.net/message/AZ491629)
- [Kusto Query Language reference](https://learn.microsoft.com/en-us/kusto/query/)
- [GitHub – Azure Monitor Community (KQL queries, workbooks, alerts)](https://github.com/microsoft/AzureMonitorCommunity)
- [GitHub – Azure Monitor Baseline Alerts (AMBA)](https://github.com/Azure/azure-monitor-baseline-alerts)
- [Azure Monitor docs – Alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
- [Azure Monitor docs – Action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
- [Azure Monitor docs – Alert processing rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-processing-rules)
- [Azure Monitor docs – Service limits](https://learn.microsoft.com/en-us/azure/azure-monitor/service-limits)
- [Azure Monitor docs – Troubleshooting alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-troubleshoot)
- [Azure Blog – Scale action groups and suppress notifications](https://azure.microsoft.com/en-us/blog/scale-action-groups-and-suppress-notifications-for-azure-alerts/)
- [Azure Storage docs – Monitor Azure Storage with Storage Insights](https://learn.microsoft.com/en-us/azure/storage/common/storage-insights-overview)
- [Azure Network Watcher docs – Overview](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-overview)
- [Azure Network Watcher docs – Connection monitor overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview)
- [Azure Network Watcher docs – Network Insights](https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-overview)
- [Azure Service Health / Resource Health docs](https://learn.microsoft.com/en-us/azure/service-health/overview)
