# Azure Backup & Azure Site Recovery

> **Exam domain:** Monitor and maintain Azure resources (**10–15%**, skills measured as of April 17, 2026).
> **Official skills covered:** Create a Recovery Services vault · Create an Azure Backup vault · Create and configure a backup policy · Perform backup and restore operations by using Azure Backup · Configure Azure Site Recovery for Azure resources · Perform a failover to a secondary region by using Site Recovery · Configure and interpret reports and alerts for backups.
> Metrics, logs, KQL and alerting fundamentals are in [05-log-analytics-kql.md](05-log-analytics-kql.md). Storage-native protection (soft delete, versioning, snapshots) is in [../02-storage-accounts/02-lifecycle-migration.md](../02-storage-accounts/02-lifecycle-migration.md).

---

## 1. Backup vs Disaster Recovery

| | **Azure Backup** | **Azure Site Recovery (ASR)** |
|---|---|---|
| Goal | **Restore data** to a point in time, e.g. after corruption, ransomware or deletion | **Keep the business running**. Fail over whole workloads to another region or zone |
| RPO | Hours (daily), down to ~4 h (enhanced VM policy), 15 min (SQL log backups) | **Seconds to minutes** (continuous replication; crash-consistent points every 5 min) |
| RTO | Hours (restore + rebuild) | **Minutes** (boot replicas). The SLA covers a 2-hour RTO per protected instance |
| Retention | Days to **99 years** (long-term) | Up to **15 days** of recovery points |
| Typical exam keyword | "Restore a deleted file", "keep monthly backups for 7 years" | "Region outage", "fail over to secondary region", "DR drill without impact" |

> They're complementary. A production VM normally has **both**: Backup for retention and ASR for DR.

---

## 2. Vaults: Recovery Services Vault vs Backup Vault

| Feature | **Recovery Services vault (RSV)** | **Backup vault** |
|---|---|---|
| Resource type | `Microsoft.RecoveryServices/vaults` | `Microsoft.DataProtection/backupVaults` |
| **Workloads** | **Azure VMs**, **SQL Server in Azure VM**, **SAP HANA in Azure VM**, **Azure Files**, **MARS agent** (on-premises files, folders, system state), **MABS/DPM**, **Azure Site Recovery** | **Azure Disks** (managed disk snapshots), **Azure Blobs** (operational + vaulted), **Azure Database for PostgreSQL (flexible)**, **AKS**, plus newer datasources (e.g. ADLS, Cosmos/MySQL variants as they arrive) |
| Site Recovery | ✅ | ❌ |
| CLI | `az backup …` | `az dataprotection …` (extension) |
| PowerShell | `Az.RecoveryServices` | `Az.DataProtection` |
| Shared security features | Soft delete (enhanced, always-on), **immutable vault**, **MUA via Resource Guard**, CMK, private endpoints, cross-region restore (GRS) | Same family (some features differ per datasource) |

### Architecture rules
- **Region:** the vault must be in the **same region** as the datasource (Azure VMs, Files, disks…).
  - **ASR is the opposite.** The vault for Azure-to-Azure DR is normally created in the **target (DR) region**, and **never in the source region** for a region-level DR.
- **Subscription:** the classic rule is "VM and vault in the same subscription". **Cross-subscription backup** (same tenant, same region) has since been introduced, and **Cross Subscription Restore** is GA. On the exam, assume **same region** is mandatory.
- **Vault storage redundancy:** **GRS** (default), **LRS** or **ZRS**.
  - It **can only be changed before the first item is protected**. Afterwards you have to stop protection and use a new vault.
  - **Cross Region Restore (CRR)** requires **GRS**. Once enabled it **can't be disabled**, and it lets you restore in the **paired** region at any time, not just during an outage.
- **Limits:**
  - **500 RSVs** per subscription per region.
  - **2,000 datasources** (VMs) per vault, max **1,000 Azure VMs** per vault recommended.
  - **9,999 recovery points** per protected item.
- **Deleting a vault** fails while it holds **protected items, soft-deleted items, registered servers/storage accounts or ASR items**, or while private endpoints or other dependencies exist. Remove them in that order.

```bash
# Recovery Services vault (set redundancy BEFORE protecting anything)
az backup vault create -g rg-bcdr -n rsv-prod-weu -l westeurope
az backup vault backup-properties set -g rg-bcdr -n rsv-prod-weu \
  --backup-storage-redundancy GeoRedundant --cross-region-restore-flag true
az backup vault backup-properties show -g rg-bcdr -n rsv-prod-weu

# Backup vault (Data Protection)
az extension add -n dataprotection
az dataprotection backup-vault create -g rg-bcdr --vault-name bv-prod-weu -l westeurope \
  --type SystemAssigned --storage-settings datastore-type="VaultStore" type="LocallyRedundant"
```
```powershell
$rsv = New-AzRecoveryServicesVault -ResourceGroupName rg-bcdr -Name rsv-prod-weu -Location westeurope
Set-AzRecoveryServicesBackupProperty -Vault $rsv -BackupStorageRedundancy GeoRedundant -EnableCrossRegionRestore
Set-AzRecoveryServicesVaultContext -Vault $rsv   # older cmdlets need the context; newer accept -VaultId

$store = New-AzDataProtectionBackupVaultStorageSettingObject -Type LocallyRedundant -DataStoreType VaultStore
New-AzDataProtectionBackupVault -ResourceGroupName rg-bcdr -VaultName bv-prod-weu -Location westeurope -StorageSetting $store -IdentityType SystemAssigned
```

### ⚠️ Exam traps
- **"Back up Azure managed disks / Blobs / PostgreSQL flexible / AKS"** → **Backup vault**. "Azure VMs, SQL in VM, Azure Files, on-premises files (MARS)" → **Recovery Services vault**.
- **"VM in West Europe, vault in North Europe"** → **can't back up**. The vault must be in the same region.
- **"Change vault redundancy from GRS to LRS after configuring backups"** → **not possible**.
- **"Restore VM backups in the paired region without waiting for Microsoft to declare an outage"** → **Cross Region Restore** on a **GRS** vault.
- **"Configure Site Recovery for VMs in West Europe"** → the vault goes in the **target** region, e.g. North Europe.

---

## 3. Vault Security (ransomware resilience)

| Feature | What it does | Notes |
|---|---|---|
| **Soft delete** | Deleted backup data is retained for **14 days** at no cost (default) | **Enhanced soft delete**: 14–180 days. Can be made **always-on**, which is **irreversible** |
| **Immutable vault** | Blocks operations that would **reduce retention or delete recovery points** | **Unlocked** = can be disabled. **Locked** = irreversible |
| **Multi-user authorization (MUA)** | Critical operations (disable soft delete, reduce retention, stop protection with delete, disable MUA) need permission on a **Resource Guard** | Put the Resource Guard in **another subscription or tenant** owned by a security admin. Approval often goes through **PIM** |
| **RBAC** | **Backup Contributor** (everything except deleting the vault and granting access), **Backup Operator** (back up and restore, but **can't remove backups or manage policies**), **Backup Reader** | Restoring a VM also needs rights on the **target** RG, VNet and storage |
| **Private endpoints** | Backup traffic (MARS, SQL/HANA in VM) over private IPs | VM backup itself uses snapshots, so the PE matters mainly for workload backups |
| **CMK** | Encrypt backup data with your Key Vault key | Must be configured **before** protecting items |
| **Security level** | Portal shows **Poor / Fair / Good / Excellent** | **Excellent** = immutability or soft delete **locked/always-on** + **MUA** |

```bash
az backup vault backup-properties set -g rg-bcdr -n rsv-prod-weu --soft-delete-feature-state AlwaysON --soft-delete-duration 30
az backup vault update -g rg-bcdr -n rsv-prod-weu --immutability-state Locked     # irreversible
```

### ⚠️ Exam traps
- **"An admin deleted backup data. Can you recover it?"** → **Yes**, within the soft-delete period (default 14 days). **Undelete** the item, then resume protection.
- **"Prevent even a compromised Backup Contributor from deleting backups"** → **MUA + Resource Guard** in a separate subscription, plus a locked immutable vault.
- **"Backup Operator must also change backup policies"** → not allowed. Use **Backup Contributor**.

---

## 4. Backup Policies

### Azure VM policies

| | **Standard policy** | **Enhanced policy** |
|---|---|---|
| Frequency | Once daily / weekly | **Multiple backups per day**, every **4 h** minimum (4/6/8/12 h), or daily/weekly |
| Instant restore (snapshot tier) retention | **1–5 days** (default 2) | **1–30 days** (default 7) |
| Vault-tier retention | Daily / weekly / monthly / yearly (up to 99 years, 9,999 points) | Same |
| Required for | — | **Trusted Launch** (historically: Standard support for Trusted Launch has since been added via CLI/PS/REST), **Premium SSD v2 / Ultra disks** |
| Switching | Standard → Enhanced: ✅ (migration) | Enhanced → Standard: ❌ **not allowed** |

- **First backup = full**. Later backups are **incremental** at the block level.
- **Snapshots** stay **in your subscription**, in RG `AzureBackupRG_<region>_1` by default or a custom RG. **Don't lock that RG**, or backups fail.
- A **policy change** applies to **all items** using that policy.
- **Instant restore** from snapshots is fast because restore starts **before** the transfer to the vault finishes.
- **Selective disk backup:** you can **exclude data disks**, e.g. TempDB or scratch disks, to reduce cost. Configure it in the portal (Enhanced policy), CLI or PowerShell.

### Other workload policies

| Workload | Policy specifics |
|---|---|
| **SQL Server in Azure VM** | **Full** (daily/weekly) + **Differential** (weekly, only if full is weekly) + **Log** (every **15 min** → RPO 15 min). Auto-protection protects new DBs on an instance |
| **SAP HANA in VM** | Full / differential / incremental / log backups. Snapshot-based options exist |
| **Azure Files** | **Snapshot** tier (share snapshots, up to multiple per day) and **vaulted** tier (data copied to the vault, long-term retention). Snapshot limit per share: 200 |
| **MARS (files/folders)** | Up to **3 backups per day**. Retention daily/weekly/monthly/yearly |
| **Azure Disks** (Backup vault) | Incremental **snapshots** in a snapshot RG, multiple per day possible. **No vault tier** (operational only). Disk backup is crash-consistent |
| **Azure Blobs** (Backup vault) | **Operational** = continuous, PITR inside the source account (uses soft delete, versioning, change feed). **Vaulted** = copies to the vault (protects against account deletion) |

```bash
# List / show policies
az backup policy list -g rg-bcdr -v rsv-prod-weu -o table
az backup policy show -g rg-bcdr -v rsv-prod-weu -n DefaultPolicy > vm-policy.json
# Edit JSON (schedule, retention) then create a custom policy
az backup policy create -g rg-bcdr -v rsv-prod-weu -n pol-vm-daily-30d --policy @vm-policy.json --backup-management-type AzureIaasVM
```
```powershell
# Enhanced policy, every 4 hours, 7-day instant restore, 30 daily points
$sched = Get-AzRecoveryServicesBackupSchedulePolicyObject -WorkloadType AzureVM -BackupManagementType AzureVM -PolicySubType Enhanced -ScheduleRunFrequency Hourly
$sched.HourlySchedule.Interval = 4
$sched.HourlySchedule.WindowStartTime = (Get-Date "2026-12-08 08:00:00Z").ToUniversalTime()
$sched.HourlySchedule.WindowDuration = 12
$ret = Get-AzRecoveryServicesBackupRetentionPolicyObject -WorkloadType AzureVM -ScheduleRunFrequency Hourly
$ret.DailySchedule.DurationCountInDays = 30
New-AzRecoveryServicesBackupProtectionPolicy -Name pol-vm-enh-4h -WorkloadType AzureVM -BackupManagementType AzureVM `
  -RetentionPolicy $ret -SchedulePolicy $sched -VaultId $rsv.ID
$pol = Get-AzRecoveryServicesBackupProtectionPolicy -Name pol-vm-enh-4h -VaultId $rsv.ID
$pol.SnapshotRetentionInDays = 7
Set-AzRecoveryServicesBackupProtectionPolicy -Policy $pol -VaultId $rsv.ID
```

### ⚠️ Exam traps
- **"Back up a VM every 4 hours"** → **Enhanced policy**. Standard is once per day at most.
- **"Restore quickly from the last 2 days"** → **instant restore** (snapshot tier).
- **"RPO of 15 minutes for a SQL database on a VM"** → **SQL in Azure VM backup** with **log backups every 15 min**. A VM backup isn't enough.
- **"Backups fail after someone applied a ReadOnly / CanNotDelete lock to the RG"** → a lock on the **restore-point collection RG** (`AzureBackupRG_*`) blocks snapshot cleanup and creation.
- **"Keep weekly backups for 10 years and monthly for 7"** → **GFS retention** (weekly / monthly / yearly) in **one policy**.

---

## 5. Backup Operations (Azure VMs)

### How VM backup works
1. Azure Backup installs the **backup extension**: **VMSnapshot** on Windows, **VMSnapshotLinux** on Linux. The VM agent must be **running** and the VM needs **outbound** connectivity to Azure.
2. It takes a snapshot:
   - **Windows:** **app-consistent** through **VSS**. It falls back to file-system consistent.
   - **Linux:** **file-system consistent** by default. It's **app-consistent** only with **pre/post scripts**.
   - VM **not running**: crash-consistent (it still works on **stopped/deallocated** VMs).
3. The snapshot data is transferred to the vault.
- **ADE-encrypted VMs:** the vault needs **Key Vault access** (Backup Management Service permissions or RBAC) to back up keys and secrets.

```bash
# Protect a VM
az backup protection enable-for-vm -g rg-bcdr -v rsv-prod-weu --vm $(az vm show -g rg-app -n vm-web01 --query id -o tsv) --policy-name DefaultPolicy

# On-demand backup (retain until a date)
az backup protection backup-now -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 \
  --backup-management-type AzureIaasVM --retain-until 31-01-2027

# Jobs and items
az backup job list -g rg-bcdr -v rsv-prod-weu --status Failed -o table
az backup item list -g rg-bcdr -v rsv-prod-weu -o table
```
```powershell
$pol = Get-AzRecoveryServicesBackupProtectionPolicy -Name DefaultPolicy -VaultId $rsv.ID
Enable-AzRecoveryServicesBackupProtection -ResourceGroupName rg-app -Name vm-web01 -Policy $pol -VaultId $rsv.ID

$c = Get-AzRecoveryServicesBackupContainer -ContainerType AzureVM -FriendlyName vm-web01 -VaultId $rsv.ID
$item = Get-AzRecoveryServicesBackupItem -Container $c -WorkloadType AzureVM -VaultId $rsv.ID
Backup-AzRecoveryServicesBackupItem -Item $item -ExpiryDateTimeUTC (Get-Date).AddDays(30).ToUniversalTime() -VaultId $rsv.ID
```

### Restore options (Azure VM)

| Option | Result | Notes |
|---|---|---|
| **Create new VM** | A new VM from the recovery point | Quick. Needs a **target RG + VNet/subnet** in the same region (or the secondary region with CRR) |
| **Restore disks** | Managed disks + an **ARM template** in a staging storage account | **Customize** before creating: size, availability set, extensions, static IP. **Use this when "create new VM" doesn't allow your configuration** |
| **Replace existing** | Replaces the disks of the existing VM | The VM **must exist**. A snapshot of the current disks is taken first |
| **Cross Region Restore** | Restore in the **paired region** | GRS vault + CRR enabled. Uses **vault-tier** points |
| **Cross Subscription Restore** | Restore to another subscription in the same tenant | Vault-tier points |
| **File-level recovery (ILR)** | Mount the recovery point as **iSCSI drives** through a **downloaded script**, then copy files | The script and connection are valid for **12 h**. **Unmount** when done. Needs outbound HTTPS 443 to the vault (Windows/Linux) |

```bash
# Recovery points
az backup recoverypoint list -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 \
  --backup-management-type AzureIaasVM -o table

# Restore disks (managed disks into target RG, template in staging SA)
az backup restore restore-disks -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 \
  --rp-name <rpName> --storage-account stbackupstaging01 --target-resource-group rg-restore

# Restore as a new VM (alternate location)
az backup restore restore-disks -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 \
  --rp-name <rpName> --storage-account stbackupstaging01 --restore-mode AlternateLocation \
  --target-vm-name vm-web01-restored --target-resource-group rg-restore \
  --target-vnet-name vnet-app --target-vnet-resource-group rg-net --target-subnet-name snet-app

# File-level recovery: mount / unmount
az backup restore files mount-rp -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 --rp-name <rpName>
az backup restore files unmount-rp -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 --rp-name <rpName>

# Cross Region Restore (secondary region)
az backup recoverypoint list ... --use-secondary-region
az backup restore restore-disks ... --use-secondary-region
```
```powershell
$rp = Get-AzRecoveryServicesBackupRecoveryPoint -Item $item -VaultId $rsv.ID | Select-Object -First 1
Restore-AzRecoveryServicesBackupItem -RecoveryPoint $rp -StorageAccountName stbackupstaging01 `
  -StorageAccountResourceGroupName rg-bcdr -TargetResourceGroupName rg-restore -VaultId $rsv.ID -VaultLocation westeurope
Get-AzRecoveryServicesBackupRPMountScript -RecoveryPoint $rp -VaultId $rsv.ID      # ILR script
Disable-AzRecoveryServicesBackupRPMountScript -RecoveryPoint $rp -VaultId $rsv.ID
```

### Azure Files restore
- **Full share** or **item-level** restore (files and folders), to the **original** or an **alternate** share. Conflicts are handled by **overwrite** or **skip**.
- Restore copies use the snapshot or vaulted recovery point. NTFS ACLs can be restored too.

### MARS agent (on-premises / Azure VM file-level)
- It backs up **files, folders and system state** on **Windows only**. It doesn't support Linux.
- It registers with **vault credentials**, which are **valid for 10 days**.
- **Encryption passphrase:** a minimum of **16 characters**, held by **you**. **If you lose it, the data can't be restored.** Store it in Key Vault.
- Up to **3 backups per day**. For **whole on-premises VMs or apps** (Hyper-V/VMware, SQL, Exchange), use **MABS** or **DPM**.

### Stop protection

| Option | Effect |
|---|---|
| **Stop backup and retain data** | No new backups. Existing points are kept (billed) **according to the policy, or indefinitely** ("retain forever" for the existing points) |
| **Stop backup and delete data** | Points are deleted, then **soft-deleted** for 14+ days. MUA/immutability may block this |

```bash
az backup protection disable -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 \
  --backup-management-type AzureIaasVM --delete-backup-data false --yes
az backup protection undelete -g rg-bcdr -v rsv-prod-weu --container-name vm-web01 --item-name vm-web01 --backup-management-type AzureIaasVM --workload-type VM
```

### Troubleshooting VM backup

| Error (typical text) | Cause / fix |
|---|---|
| `UserErrorGuestAgentStatusUnavailable` / VM agent unreachable | **VM agent** isn't running or is outdated. Restart the agent and update it |
| `ExtensionSnapshotFailedNoNetwork` / snapshot timeout | No **outbound** access. Allow the **AzureBackup**, **Storage** and **AzureActiveDirectory** service tags, or a proxy/NAT |
| `UserErrorRpCollectionLimitReached` / RG lock errors | A **lock** on `AzureBackupRG_*` blocks cleanup of old restore points. Remove the lock |
| VSS writer failures (Windows) | A VSS writer is in a bad state. Restart the services (`vssadmin list writers`), or set the registry key to take file-system-consistent backups |
| Backup succeeds but is only crash-consistent | VM was **stopped**, or Linux has no pre/post scripts |
| `UserErrorKeyvaultPermissionsNotConfigured` | ADE VM: grant Backup access to Key Vault |

---

## 6. Backup Monitoring, Alerts & Reports

- **Built-in Azure Monitor alerts** for Backup are **on by default** for job failures and security events (e.g. soft delete disabled, backup data deleted).
  - They route through **action groups** and **alert processing rules**, like any Azure Monitor alert. You configure notification with an APR plus an action group.
  - **Classic backup alerts** (vault "Backup alerts" emails) are **deprecated**.
- **Backup jobs and items** are viewable in the vault, or at scale in **Resiliency in Azure**. Backup center became **Azure Business Continuity Center**, now part of the Resiliency experience. Backup center is only reachable from Help.
- **Backup Reports:**
  - Built on **Azure Monitor workbooks** over Log Analytics.
  - **Prerequisite:** create a **diagnostic setting on each vault** (or by Azure Policy at scale) sending the **resource-specific** backup tables to a **Log Analytics workspace**: `CoreAzureBackup`, `AddonAzureBackupJobs`, `AddonAzureBackupPolicy`, `AddonAzureBackupStorage`, `AddonAzureBackupProtectedInstance`, and `ASRJobs` / `ASRReplicatedItems` for Site Recovery.
  - Data appears within **~24 h**.
  - Reports cover backup items, usage (billed instances, storage), jobs, policies, optimization (inactive resources, retention savings) and policy adherence.
- **Metrics** (Backup Health Events, Restore Health Events) allow metric alerts too.

```bash
# Vault diagnostic setting for Backup Reports (resource-specific mode)
az monitor diagnostic-settings create -n backup-reports --resource $RSV_ID --workspace $LAW_ID --export-to-resource-specific true \
  --logs '[{"category":"CoreAzureBackup","enabled":true},{"category":"AddonAzureBackupJobs","enabled":true},
           {"category":"AddonAzureBackupPolicy","enabled":true},{"category":"AddonAzureBackupStorage","enabled":true},
           {"category":"AddonAzureBackupProtectedInstance","enabled":true},
           {"category":"ASRReplicatedItems","enabled":true},{"category":"AzureSiteRecoveryJobs","enabled":true}]'
```
```kusto
// Failed backup jobs, last 24h
AddonAzureBackupJobs
| where TimeGenerated > ago(1d) and JobOperation == "Backup" and JobStatus == "Failed"
| project TimeGenerated, BackupItemUniqueId, JobFailureCode, VaultName
```

### ⚠️ Exam traps
- **"Backup Reports show no data"** → there's **no diagnostic setting** on the vault, it sends to the **AzureDiagnostics** table instead of **resource-specific** tables, or you haven't waited 24 h.
- **"Email the team when any backup job fails across 20 vaults"** → the **built-in Azure Monitor alerts** with an **alert processing rule** that routes them to an **action group**. There's no need to create 20 log alerts.
- **"Single view across all vaults, subscriptions and tenants"** → **Business Continuity Center / Resiliency**. Use **Azure Lighthouse** across tenants.

---

## 7. Azure Site Recovery (Azure-to-Azure)

### Architecture

| Component | Where | Purpose |
|---|---|---|
| **Recovery Services vault** | **Target** region (any region other than the source; zone-to-zone DR uses the same region) | Orchestration, replication policy, recovery plans |
| **Mobility service extension** | Source VM (**installed automatically** for A2A) | Captures disk writes. Agent **auto-update** is managed through an **Automation account** (default ON) |
| **Cache storage account** | **Source** region | Buffers changes before they're sent to the target. Standard GPv2. A **Premium** cache only for very high churn |
| **Target resources** | Target region | Target RG (`<rg>-asr`), **VNet/subnet** (network mapping), replica **managed disks**, availability set or zone, PPG, capacity reservation |
| **Replication policy** | Vault | **Recovery point retention** (0–**15 days**, default **1 day / 24 h**). **App-consistent snapshot frequency** (off by default, 1–12 h). **Crash-consistent** points every **5 min** |

### Networking requirements
- The source VMs need **outbound HTTPS 443** to ASR endpoints. Allow these **service tags** in the NSG/firewall:
  - `AzureSiteRecovery`
  - `Storage.<region>` (the cache account)
  - `AzureActiveDirectory`
  - `EventHub.<target region>`
  - `GuestAndHybridManagement` (for agent auto-update)
- **Don't use an authenticated proxy.** ASR doesn't support it.
- **Network mapping:** a source VNet maps to a target VNet. If you use the **same address space**, the replica keeps its **IP** when the subnet matches. Plan DNS, NSGs, public IPs and **load balancers** in the target region (or let ASR create them).

### Failover workflow

```
Enable replication ──► Initial replication (full) ──► Protected (delta replication)
        │
        ├─► TEST FAILOVER ──► isolated test VNet (no impact on production or replication) ──► CLEANUP test failover
        │
        └─► FAILOVER (choose recovery point) ──► VMs running in target ──► COMMIT
                                                                     │
                                                                     └─► RE-PROTECT (replicate target → source)
                                                                               └─► FAILBACK (failover again) ──► COMMIT ──► RE-PROTECT
```

| Recovery point option | Meaning |
|---|---|
| **Latest (lowest RPO)** | Processes all data received by ASR first. Lowest RPO, **highest RTO** |
| **Latest processed** | Most recent point already processed. **Lowest RTO** (default for recovery plans) |
| **Latest app-consistent** | Most recent app-consistent point |
| **Custom** | A specific point |

- **Test failover:**
  - Use an **isolated VNet**, never the production target VNet. This prevents IP or DNS conflicts.
  - Replication **keeps running**.
  - **Clean up** afterwards, which deletes the test VMs.
- **Failover** includes an option to **shut down source machines** first, used for planned scenarios to minimize data loss.
- **Commit** finalizes the failover. After a commit you **can't change the recovery point**.
- **Re-protect** starts reverse replication. Failback is a **second failover** in the opposite direction.

### Recovery plans
- A recovery plan groups VMs into **up to 7 groups** that fail over **in order** (e.g. DB → app → web).
- **Pre/post actions** can be **Azure Automation runbooks** (e.g. update DNS, attach a public IP or LB) or **manual actions** (a pause for human confirmation).
- One click runs a test failover or failover of a **whole application**.

```powershell
# Key cmdlets (Az.RecoveryServices) – A2A
Set-AzRecoveryServicesAsrVaultContext -Vault $rsvTarget
$fabric    = Get-AzRecoveryServicesAsrFabric -Name "asr-a2a-default-westeurope"
$container = Get-AzRecoveryServicesAsrProtectionContainer -Fabric $fabric
$rpi       = Get-AzRecoveryServicesAsrReplicationProtectedItem -ProtectionContainer $container -FriendlyName vm-web01
$rpi.ReplicationHealth; $rpi.ProtectionState    # Normal / Protected

# Test failover into isolated VNet, then cleanup
$job = Start-AzRecoveryServicesAsrTestFailoverJob -ReplicationProtectedItem $rpi -Direction PrimaryToRecovery -AzureVMNetworkId $isolatedVnetId
Start-AzRecoveryServicesAsrTestFailoverCleanupJob -ReplicationProtectedItem $rpi -Comment "DR drill OK"

# Real failover → commit → re-protect
$rp = Get-AzRecoveryServicesAsrRecoveryPoint -ReplicationProtectedItem $rpi | Sort-Object RecoveryPointTime -Descending | Select-Object -First 1
Start-AzRecoveryServicesAsrUnplannedFailoverJob -ReplicationProtectedItem $rpi -Direction PrimaryToRecovery -RecoveryPoint $rp -PerformSourceSideActions
Start-AzRecoveryServicesAsrCommitFailoverJob -ReplicationProtectedItem $rpi
Update-AzRecoveryServicesAsrProtectionDirection -ReplicationProtectedItem $rpi -AzureToAzure `
  -ProtectionContainerMapping $reverseMapping -LogStorageAccountId $cacheSaInTargetRegion

# Recovery plan
$plan = Get-AzRecoveryServicesAsrRecoveryPlan -Name rp-app-prod
Start-AzRecoveryServicesAsrTestFailoverJob -RecoveryPlan $plan -Direction PrimaryToRecovery -AzureVMNetworkId $isolatedVnetId
```

### Support notes and gotchas
- **Supported:**
  - **Managed disks**, ADE-encrypted VMs, and **zone-to-zone** DR (within a region with AZs).
  - **Trusted Launch** VMs, Gen2 VMs, and **Capacity Reservation** in the target.
  - **Proximity placement groups.**
- **Disk changes:**
  - **Adding a disk** to a replicated VM requires **enabling replication for the new disk**. Health shows a warning until you do.
  - **Resizing** a replicated disk is supported for most disk types, but check the matrix.
- **Not a substitute for backup.** Corruption or ransomware **replicates within seconds**. Retention is at most 15 days.
- **Ultra disks, some shared-disk scenarios, and VMs with ephemeral OS disks** have restrictions. Check the support matrix.
- **Agent updates** for A2A are automatic through the vault's **Automation account**. Monthly update rollups ship fixes and new kernel support.
- **Other ASR scenarios** (good to know): VMware/physical → Azure (configuration/process server, a.k.a. the **ASR replication appliance**) and Hyper-V → Azure (Provider + Recovery Services agent).

### ⚠️ Exam traps
- **"Validate DR without affecting production and without stopping replication"** → **test failover** into an **isolated VNet**, then **cleanup**.
- **"After failover, protect the VMs back to the original region"** → **Re-protect**, which must come before any failback.
- **"Can't change the recovery point after failover"** → the failover was **committed**.
- **"Fail over 3-tier app in order and update DNS automatically"** → a **recovery plan** with groups + an **Automation runbook**.
- **"Choose recovery point for the lowest RTO"** → **Latest processed**. For the lowest RPO → **Latest**.
- **"Replication fails: VM can't reach Site Recovery endpoints"** → an NSG or firewall blocks outbound 443 to the required **service tags**, or an authenticated proxy is in the way.
- **"Where is the vault created for A2A DR from West Europe to North Europe?"** → **North Europe**, the target. The **cache storage account** goes in **West Europe**, the source.
- **"Protect against zone failure within the same region"** → **zone-to-zone DR** with ASR, or deploy across zones natively.

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Backup docs – Recovery Services vaults overview](https://learn.microsoft.com/en-us/azure/backup/backup-azure-recovery-services-vault-overview)
- [Azure Backup docs – Backup vaults overview](https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview)
- [Azure Backup docs – Support matrix](https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix)
- [Azure Backup docs – Support matrix for Azure VM backups](https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix-iaas)
- [Azure Updates – GA Cross Subscription Restore for Azure VMs](https://azure.microsoft.com/updates/generally-available-cross-subscription-restore-for-azure-virtual-machines/)
- [Azure Backup docs – Security overview](https://learn.microsoft.com/en-us/azure/backup/security-overview)
- [Azure Backup docs – Secure by default (soft delete, immutability, MUA)](https://learn.microsoft.com/en-us/azure/backup/secure-by-default)
- [Azure Backup docs – Back up an Azure VM using Enhanced policy](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-enhanced-policy)
- [Azure Backup docs – Migrate Azure VM backups from standard to enhanced policy](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vm-migrate-enhanced-policy)
- [Azure Backup docs – Restore Azure VM data in the portal](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)
- [Azure Backup docs – Recover files from Azure VM backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm)
- [Azure Backup docs – Troubleshoot Azure VM backup failures](https://learn.microsoft.com/en-us/troubleshoot/azure/backup/backup-azure-vms-troubleshoot)
- [Azure Backup docs – Configure Azure Backup reports](https://learn.microsoft.com/en-us/azure/backup/configure-reports)
- [Azure Backup docs – Azure Monitor based alerts for Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-monitoring-built-in-monitor)
- [Tech Community – Switch to Azure Business Continuity Center](https://techcommunity.microsoft.com/blog/azurestorageblog/switch-to-azure-business-continuity-center-for-your-at-scale/4246169)
- [Resiliency in Azure – Overview](https://learn.microsoft.com/en-us/azure/resiliency/resiliency-overview)
- [Microsoft Q&A – What happened to Backup Center](https://learn.microsoft.com/en-us/answers/a/1831277)
- [Azure Site Recovery docs – Azure-to-Azure architecture](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-architecture)
- [Azure Site Recovery docs – Azure-to-Azure support matrix](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-support-matrix)
- [Azure Site Recovery docs – Azure-to-Azure common questions](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-common-questions)
- [Azure Site Recovery docs – Networking guidance for Azure-to-Azure](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-about-networking)
- [Azure Site Recovery docs – Recovery plans overview](https://learn.microsoft.com/en-us/azure/site-recovery/recovery-plan-overview)
- [Azure Site Recovery docs – Mobility service auto-update (A2A)](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-autoupdate)
- [Microsoft Support – Update Rollup 79 for Azure Site Recovery](https://support.microsoft.com/en-us/servicing/azure/update/2025/05/update-rollup-79-for-azure-site-recovery)
- [Azure Updates – Retain recovery points up to 15 days with ASR](https://azure.microsoft.com/es-es/updates/retain-recovery-now-points-up-to-15-days-with-azure-site-recovery/)
- [GitHub – Azure Backup & Site Recovery samples (Azure/azure-quickstart-templates)](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.recoveryservices)
