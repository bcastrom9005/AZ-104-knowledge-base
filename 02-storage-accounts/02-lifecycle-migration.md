# Blob & Files: Tiers, Data Protection, Object Replication, Lifecycle & Data Movement

> **Exam domain:** Implement and manage storage (**15–20%**, skills measured as of April 17, 2026).
> **Official skills covered:**
> - Configure object replication · Manage data by using Azure Storage Explorer and AzCopy.
> - Create and configure a file share in Azure Storage · Create and configure a container in Blob Storage · Configure storage tiers.
> - Configure soft delete for blobs and containers · Configure snapshots and soft delete for Azure Files · Configure blob lifecycle management · Configure blob versioning.
>
> Account creation, redundancy, network, SAS, keys, encryption and identity-based access for Files are in [02storage-config-security.md](02storage-config-security.md).

---

## 1. Blob Containers & Blob Types

### Containers
- Names are 3–63 characters: lowercase letters, digits and hyphens. They start with a letter or digit, and **hyphens can't repeat**.
- **Reserved containers:**
  - `$root` is the default container, so `https://acct.blob.core.windows.net/file.txt` works.
  - `$web` holds the static website.
  - `$logs` holds classic Storage Analytics logs and doesn't appear in normal listings.
- **Anonymous access level** (per container): **Private** (default), **Blob** (anonymous read of blobs only, no listing) and **Container** (read + list).
  - It only takes effect if the **account** allows it (`allowBlobPublicAccess=true`). That setting is **false by default** on new accounts.
  - The account setting **overrides** the container setting.
- Containers can't be nested. "Folders" are **virtual**, made of `/` in blob names, unless **HNS** is enabled. Then real directories exist, rename and delete are atomic, and POSIX ACLs apply.

### Blob types (fixed at creation, can't be changed)

| Type | Max size | Use | Tiering |
|---|---|---|---|
| **Block blob** | ~190.7 TiB (50,000 blocks × 4,000 MiB) | Files, images, backups, data lakes | ✅ Hot/Cool/Cold/Archive |
| **Append blob** | ~195 GiB | **Append-only logs** | ❌ (account default only; lifecycle can **delete** only) |
| **Page blob** | 8 TiB | **Random R/W**, VHDs (unmanaged disks) | ❌ |

```bash
az storage container create --account-name stcontosoprod01 -n reports --auth-mode login
az storage container create --account-name stcontosoprod01 -n public-assets --public-access blob --auth-mode login  # needs account to allow it
az storage container set-permission --account-name stcontosoprod01 -n public-assets --public-access off --auth-mode key

az storage blob upload --account-name stcontosoprod01 -c reports -f ./q3.pdf -n 2026/q3.pdf --tier Cool --auth-mode login
az storage blob list --account-name stcontosoprod01 -c reports --prefix 2026/ --auth-mode login -o table
az storage blob set-tier --account-name stcontosoprod01 -c reports -n 2026/q3.pdf --tier Archive --auth-mode login

# Metadata vs index tags (index tags are queryable across the account; usable in lifecycle filters)
az storage blob tag set --account-name stcontosoprod01 -c reports -n 2026/q3.pdf --tags Project=Apollo Status=Final --auth-mode login
az storage blob filter --account-name stcontosoprod01 --tag-filter "\"Project\"='Apollo'" --auth-mode login
```
```powershell
$ctx = New-AzStorageContext -StorageAccountName stcontosoprod01 -UseConnectedAccount
New-AzStorageContainer -Name reports -Context $ctx -Permission Off
Set-AzStorageBlobContent -File .\q3.pdf -Container reports -Blob 2026/q3.pdf -StandardBlobTier Cool -Context $ctx
(Get-AzStorageBlob -Container reports -Blob 2026/q3.pdf -Context $ctx).BlobClient.SetAccessTier("Archive")
```

### ⚠️ Exam traps
- **"Anonymous users must list and read blobs in a container"** → access level **Container**. **Blob** allows reading only, **with no listing**.
- **"Container set to Blob but users still get 404/409"** → the account has **`allowBlobPublicAccess=false`**.
- **"Store VHD files for unmanaged disks"** → **page blobs**. "Logs written by appending" → **append blobs**.

---

## 2. Access Tiers

| Tier | Online? | Min. retention (early-deletion charge) | Storage cost | Access cost | Default account tier? |
|---|---|---|---|---|---|
| **Hot** | ✅ | — | Highest | Lowest | ✅ |
| **Cool** | ✅ | **30 days** | Lower | Higher | ✅ |
| **Cold** | ✅ | **90 days** | Lower still | Higher still | ❌ (blob-level only) |
| **Archive** | ❌ **offline** | **180 days** | Lowest | Highest + **rehydration** | ❌ (blob-level only) |

### Rules
- The **account default tier** is **Hot or Cool** only. Blobs without an explicit tier **inherit** it. That's an "inferred" tier: changing the account default **re-tiers all inferred blobs**, and you're charged for it.
- **Blob-level tiering** works on **block blobs** in **GPv2** or Blob storage accounts. **Premium** accounts have no Hot/Cool/Cold/Archive tiers.
- **Archive limits:**
  - It isn't supported on **ZRS, GZRS or RA-GZRS** accounts, only **LRS, GRS and RA-GRS**.
  - An archived blob **can't be read**, and its metadata can be read but not modified.
  - Index tags can still be read and set.
- **Rehydration from Archive** works in one of two ways:
  1. **Change the tier** (Set Blob Tier) to Hot, Cool or Cold. The blob stays in place.
  2. **Copy** it to a **new blob** in an online tier. The archived original is kept.

  Rehydration **priority** can be:
  - **Standard**: up to **15 hours**.
  - **High**: typically **under 1 hour** for blobs smaller than 10 GB. It costs more.

  To get notified when it finishes, subscribe to the **Event Grid** event `Microsoft.Storage.BlobTierChanged`.
- **Early deletion:** moving or deleting a blob before its minimum period is billed **prorated** for the remaining days. That applies to Cool → Hot as well.
- 🔶 **Smart tier** (GA Apr 2026) lets Azure move blobs between Hot, Cool and Cold automatically based on access patterns.
  - It works on GPv2 accounts with **zonal redundancy** only.
  - It doesn't apply to page or append blobs.
  - It's newer than most question banks, but expect it in "minimize administrative effort" scenarios.

```bash
# Change account default tier
az storage account update -n stcontosoprod01 -g rg-storage --access-tier Cool

# Rehydrate in place (high priority)
az storage blob set-tier --account-name stcontosoprod01 -c archive -n big.bak --tier Hot --rehydrate-priority High --auth-mode login

# Rehydrate by copy (keeps archived original)
az storage blob copy start --account-name stcontosoprod01 \
  --destination-container restore --destination-blob big.bak \
  --source-uri "https://stcontosoprod01.blob.core.windows.net/archive/big.bak" \
  --tier Hot --rehydrate-priority Standard --auth-mode login

# Check rehydration status
az storage blob show --account-name stcontosoprod01 -c archive -n big.bak \
  --query "{tier:properties.blobTier, status:properties.rehydrationStatus}" --auth-mode login
```

### ⚠️ Exam traps
- **"Data must be available within 1 hour after 180+ days of storage"**:
  - **Archive with High-priority rehydration** works for blobs smaller than 10 GB.
  - If retrieval must be **immediate**, use **Cold**.
- **"Set Cold as the account default tier"** → **not possible**. Only Hot or Cool can be the default.
- **"Move a blob to Archive in a ZRS account"** → **fails**. Archive is only supported on LRS, GRS and RA-GRS.
- **"Delete a Cool blob after 10 days"** → it's billed for **30 days** (20 extra days of early deletion).

---

## 3. Blob Data Protection

| Feature | Protects against | Scope | Retention | Notes |
|---|---|---|---|---|
| **Blob soft delete** | Deletes and overwrites of blobs, snapshots and versions | Account (blob service) | 1–365 days | `Undelete Blob`. Billed as active data |
| **Container soft delete** | Container deletion | Account | 1–365 days | Restores the container **with its contents** |
| **Blob versioning** | Overwrites and deletes. Every write creates a **previous version** | Account | Until deleted (use lifecycle) | Version ID = timestamp. Restore by **copying a version over the base blob** |
| **Blob snapshots** | Manual point-in-time copy | Per blob | Until deleted | Read-only. Billed for **unique** blocks |
| **Change feed** | — (audit log of changes) | Account | Configurable / forever | Needed for PITR and object replication |
| **Point-in-time restore (PITR)** | Accidental changes across **many** block blobs | Container(s) / prefix | Up to (soft-delete retention − 1 day) | Needs **versioning + change feed + blob soft delete** |
| **Immutable storage (WORM)** | Any modification or deletion, even by admins | Container- or **version-level** | Time-based retention / **legal hold** | **Locked** policy = compliance (SEC 17a-4). Can't shorten or remove |
| **Resource lock (CanNotDelete)** | **Deleting the storage account itself** | Account (ARM) | — | Soft delete doesn't protect the account |

### How they interact
- **Versioning ON:**
  - Overwrite → the old data becomes a **previous version**.
  - Delete → the current version becomes a previous version, so **no current version** remains.
  - To recover, **promote** a version by copying it over the base blob.
- **Versioning OFF + soft delete ON:** overwriting a blob creates a **soft-deleted snapshot** of the old data, and deletion soft-deletes the blob.
- **Microsoft's recommended baseline:**
  - **Versioning + blob soft delete + container soft delete** (e.g. 7–14 days).
  - Plus a **CanNotDelete lock** on the account.
  - Use **lifecycle rules to delete old versions**, or the costs grow without bound.
- **HNS accounts:** PITR and object replication aren't supported. Check the current feature-support matrix before enabling versioning or soft delete on ADLS Gen2.
- **PITR limits:**
  - **Block blobs only** (GPv2).
  - It **can't restore deleted containers** (use container soft delete for that).
  - While a restore runs, operations on the affected containers are **blocked**.

```bash
# Baseline data protection on the blob service
az storage account blob-service-properties update -n stcontosoprod01 -g rg-storage \
  --enable-delete-retention true --delete-retention-days 14 \
  --enable-container-delete-retention true --container-delete-retention-days 14 \
  --enable-versioning true --enable-change-feed true --change-feed-days 30 \
  --enable-restore-policy true --restore-days 13

# Recover
az storage blob undelete --account-name stcontosoprod01 -c reports -n 2026/q3.pdf --auth-mode login
az storage container list --account-name stcontosoprod01 --include-deleted --auth-mode login --query "[?deleted]"
az storage container restore --account-name stcontosoprod01 -n reports --deleted-version <version> --auth-mode login

# List versions and promote one
az storage blob list --account-name stcontosoprod01 -c reports --prefix 2026/q3.pdf --include v --auth-mode login \
  --query "[].{name:name, version:versionId, current:isCurrentVersion}" -o table
az storage blob copy start --account-name stcontosoprod01 -c reports -b 2026/q3.pdf \
  --source-uri "https://stcontosoprod01.blob.core.windows.net/reports/2026/q3.pdf?versionId=<versionId>" --auth-mode login

# Snapshot
az storage blob snapshot --account-name stcontosoprod01 -c reports -n 2026/q3.pdf --auth-mode login

# Point-in-time restore (whole account or ranges)
az storage blob restore -n stcontosoprod01 -g rg-storage --time-to-restore 2026-12-06T08:00:00Z \
  --blob-range reports/2026/ reports/2027/

# Immutability: time-based retention (unlocked -> lock later) + legal hold
az storage container immutability-policy create --account-name stcontosoprod01 -g rg-storage -c audit --period 365
az storage container legal-hold set --account-name stcontosoprod01 -g rg-storage -c audit --tags case2026
```
```powershell
Enable-AzStorageBlobDeleteRetentionPolicy -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -RetentionDays 14
Enable-AzStorageContainerDeleteRetentionPolicy -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -RetentionDays 14
Update-AzStorageBlobServiceProperty -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -IsVersioningEnabled $true -EnableChangeFeed $true
Enable-AzStorageBlobRestorePolicy -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -RestoreDays 13
Restore-AzStorageBlobRange -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -TimeToRestore (Get-Date).AddHours(-6)
Restore-AzStorageContainer -Name reports -VersionId <version> -Context $ctx
```

### ⚠️ Exam traps
- **"Recover a deleted storage account"**:
  - Soft delete **doesn't** cover this.
  - Recovery is possible only within **14 days**, if no account with the same name was created in the meantime. Use portal "Restore deleted account" or a support request.
  - Prevent it with a **CanNotDelete lock**.
- **"Enable PITR"** → it requires **versioning, change feed and blob soft delete**, and the restore days must be **less than** the soft-delete retention.
- **"Restore yesterday's version of a blob that was overwritten"** → **versioning**, or soft delete (which creates soft-deleted snapshots). A blob **snapshot** only helps if someone took one manually.
- **"Users must not modify or delete files for 7 years, not even admins"** → **immutable storage with a locked time-based retention policy**. RBAC and locks can't do this.
- **"Version costs keep growing"** → add a lifecycle rule with `version.delete.daysAfterCreationGreaterThan`.

---

## 4. Object Replication (OR)

Object replication copies **block blobs asynchronously** from a source container to a destination container in **another account**, which can be in any region or subscription and, if allowed, in another tenant.

### Prerequisites and rules
- **Blob versioning** must be **on in both accounts**. **Change feed** must be **on in the source account**.
- Both accounts must be **GPv2 or Premium block blob**. **HNS (ADLS Gen2) isn't supported**.
- **What isn't replicated:**
  - Blob **snapshots**.
  - Blobs in the **Archive** tier.
  - Page and append blobs.
  - Blobs encrypted with a **customer-provided key (CPK)**.
- The **destination container becomes read-only** for clients while the policy exists, so writes there fail.
- **Topology:**
  - A policy maps **one source account to one destination account**.
  - A source account can replicate to **at most two destination accounts**.
  - A policy contains **rules**, and each rule is a container pair with optional **prefix** and **min creation time** filters.
- **Cross-tenant:** controlled by `allowCrossTenantReplication`. Accounts created after **15 Dec 2023** **disallow** it by default. You can also forbid it with Azure Policy.
- **Setup order:** create the policy on the **destination** first. That generates a policy ID and rule IDs, which you then apply to the **source**. The portal does both steps.
- **Monitoring:** replication status per blob is shown in the blob properties: `x-ms-or-<policy>_<rule>: complete|failed`. Replication is **asynchronous**, and normal OR has **no SLA** for replication time.

### OR vs GRS

| | **Object replication** | **GRS/GZRS** |
|---|---|---|
| Target | **Any region** or account you choose | **Paired region** only |
| Granularity | Container + prefix filter | Whole account |
| Read the destination? | ✅ Always (it's a normal account) | Only with RA-* |
| Use cases | Data distribution, lower read latency, dev/test copies, compliance copies, **filtered** data | DR / durability |
| Tiers | Source and destination can use different tiers | Same |

```bash
# 0) Prereqs
az storage account blob-service-properties update -n stsrc01 -g rg-src --enable-versioning true --enable-change-feed true
az storage account blob-service-properties update -n stdst01 -g rg-dst --enable-versioning true

# 1) Create policy on DESTINATION
az storage account or-policy create -n stdst01 -g rg-dst \
  --source-account stsrc01 --destination-account stdst01 \
  --source-container invoices --destination-container invoices-replica \
  --min-creation-time 2026-01-01T00:00:00Z --prefix-match 2026/

# 2) Apply the same policy (with generated IDs) on SOURCE
az storage account or-policy show -n stdst01 -g rg-dst --policy-id <policyId> > or.json
az storage account or-policy create -n stsrc01 -g rg-src -p @or.json

# Block cross-tenant OR
az storage account update -n stsrc01 -g rg-src --allow-cross-tenant-replication false
```
```powershell
$rule = New-AzStorageObjectReplicationPolicyRule -SourceContainer invoices -DestinationContainer invoices-replica -PrefixMatch "2026/"
$dst  = Set-AzStorageObjectReplicationPolicy -ResourceGroupName rg-dst -StorageAccountName stdst01 -PolicyId default `
          -SourceAccount stsrc01 -Rule $rule
Set-AzStorageObjectReplicationPolicy -ResourceGroupName rg-src -StorageAccountName stsrc01 -InputObject $dst
```

### ⚠️ Exam traps
- **"Configure object replication; what must you enable first?"** → **versioning on both** accounts and **change feed on the source**. Soft delete **isn't** required.
- **"Replicate an ADLS Gen2 (HNS) account"** → OR **isn't supported**. Use GRS or AzCopy/ADF.
- **"Archive blobs aren't appearing at the destination"** → by design. Archive blobs aren't replicated.
- **"Replicate to a region that isn't the paired region"** → **OR**, not GRS.
- **"OR across tenants fails"** → `allowCrossTenantReplication` is false.

---

## 5. Blob Lifecycle Management

A lifecycle policy is a **JSON policy**, one per account, with up to **100 rules**. Rules use **filters** and **actions** on `baseBlob`, `snapshot` and `version`.

| Element | Options |
|---|---|
| **filters.blobTypes** (required) | `blockBlob`, `appendBlob` (append: **delete only**) |
| **filters.prefixMatch** | `container/prefix`, up to 10 prefixes. An empty filter means the whole account |
| **filters.blobIndexMatch** | Blob **index tag** conditions (e.g. `Status == 'Final'`) |
| **Actions (baseBlob)** | `tierToCool`, `tierToCold`, `tierToArchive`, `enableAutoTierToHotFromCool`, `delete` |
| **Actions (snapshot / version)** | `tierToCool`, `tierToCold`, `tierToArchive`, `delete` |
| **Conditions** | `daysAfterModificationGreaterThan`, `daysAfterCreationGreaterThan`, **`daysAfterLastAccessTimeGreaterThan`** (needs **last access time tracking**), `daysAfterLastTierChangeGreaterThan` (only valid with `tierToArchive`) |

### Rules
- The policy runs **about once a day**. A new or changed policy can take **up to 24 h** to start, and a run may take longer on huge accounts. **It isn't immediate.**
- If several actions apply to the same blob, the **cheapest** one wins: delete > archive > cold > cool.
- **`enableAutoTierToHotFromCool`** moves a blob back to Hot when it's accessed. It only works with last-access-time conditions.
- **Premium block blob** accounts support only **delete** (they have no tiers). `tierToArchive` isn't supported on **ZRS/GZRS/RA-GZRS** accounts.
- **Blobs rehydrated from Archive:** use `daysAfterLastTierChangeGreaterThan` so the policy doesn't send them straight back to Archive.
- Lifecycle management itself is **free**. You pay for the **Set Blob Tier** and List operations it performs.

```json
{
  "rules": [
    {
      "name": "logs-tiering",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": { "blobTypes": ["blockBlob"], "prefixMatch": ["logs/"] },
        "actions": {
          "baseBlob": {
            "tierToCool":    { "daysAfterModificationGreaterThan": 30 },
            "tierToArchive": { "daysAfterModificationGreaterThan": 90, "daysAfterLastTierChangeGreaterThan": 7 },
            "delete":        { "daysAfterModificationGreaterThan": 2555 }
          },
          "snapshot": { "delete": { "daysAfterCreationGreaterThan": 90 } },
          "version":  { "delete": { "daysAfterCreationGreaterThan": 90 } }
        }
      }
    },
    {
      "name": "hot-on-access",
      "enabled": true,
      "type": "Lifecycle",
      "definition": {
        "filters": { "blobTypes": ["blockBlob"], "prefixMatch": ["media/"] },
        "actions": {
          "baseBlob": {
            "enableAutoTierToHotFromCool": true,
            "tierToCool": { "daysAfterLastAccessTimeGreaterThan": 30 }
          }
        }
      }
    }
  ]
}
```
```bash
# Last access time tracking is required for daysAfterLastAccessTimeGreaterThan
az storage account blob-service-properties update -n stcontosoprod01 -g rg-storage --enable-last-access-tracking true

az storage account management-policy create -n stcontosoprod01 -g rg-storage --policy @policy.json
az storage account management-policy show   -n stcontosoprod01 -g rg-storage
az storage account management-policy delete -n stcontosoprod01 -g rg-storage
```
```powershell
Enable-AzStorageBlobLastAccessTimeTracking -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01

$action = Add-AzStorageAccountManagementPolicyAction -BaseBlobAction TierToCool -DaysAfterModificationGreaterThan 30
$action = Add-AzStorageAccountManagementPolicyAction -InputObject $action -BaseBlobAction TierToArchive -DaysAfterModificationGreaterThan 90
$action = Add-AzStorageAccountManagementPolicyAction -InputObject $action -BaseBlobAction Delete -DaysAfterModificationGreaterThan 2555
$action = Add-AzStorageAccountManagementPolicyAction -InputObject $action -SnapshotAction Delete -DaysAfterCreationGreaterThan 90
$filter = New-AzStorageAccountManagementPolicyFilter -PrefixMatch logs/ -BlobType blockBlob
$rule   = New-AzStorageAccountManagementPolicyRule -Name logs-tiering -Action $action -Filter $filter
Set-AzStorageAccountManagementPolicy -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -Rule $rule
```

### ⚠️ Exam traps
- **"Move blobs to Cool 30 days after last access"** → enable **last access time tracking** first, then use `daysAfterLastAccessTimeGreaterThan`.
- **"Policy created an hour ago; nothing moved"** → expected. Allow **up to 24 h**.
- **"Lifecycle rule to tier append/page blobs"** → not supported. Append blobs can only be deleted, and page blobs aren't supported at all.
- **"Apply different rules per project in the same container"** → use **blob index tags** with `blobIndexMatch`, or prefixes.
- **"Delete previous versions after 90 days"** → `version.delete.daysAfterCreationGreaterThan: 90`.

---

## 6. Azure Files: Shares, Billing, Snapshots & Soft Delete

### Media tiers and billing models

| Model | Media | What you pay for | Notes |
|---|---|---|---|
| **Provisioned v2** (recommended for new deployments) | **SSD** and **HDD** | Provisioned **storage, IOPS and throughput**, set independently | GA 2025. Can be changed later (with limits on decreases) |
| **Provisioned v1** | SSD (Premium FileStorage) | Provisioned storage. IOPS and throughput scale with size | Legacy premium model |
| **Pay-as-you-go** | HDD (Standard GPv2) | Used storage + transactions. Share tiers: **Transaction optimized / Hot / Cool** | Tiers are **per share** and can be changed (that triggers transaction charges) |

- **Protocols:**
  - **SMB** (2.1/3.x) on all tiers.
  - **NFS 4.1** only on **SSD** (FileStorage). It needs **no** secure transfer and is protected by a VNet or PE.
  - **REST** (FileREST).
- A share's **max size** is **100 TiB**. On older standard accounts that requires **large file shares** to be enabled, which is irreversible, and those accounts historically lacked GRS/GZRS.
- The **quota** on a pay-as-you-go share is a **limit**, not a reservation. On provisioned shares, the **provisioned size** is what you pay for.
- 🔶 **`Microsoft.FileShares`** is a new top-level resource provider for file shares, outside a storage account. Initially it supports **SSD + NFS + provisioned v2** only.

### Share snapshots
- Snapshots are **share-level**, read-only, **incremental** and crash-consistent, with **up to 200 per share**.
- In Windows they appear as **"Previous Versions"**, so users can restore files themselves.
- You **can't delete a share that has snapshots** unless you delete the snapshots too (`--delete-snapshots include`).
- **Azure Backup for Azure Files** uses share snapshots in its snapshot tier, plus an optional **vaulted** tier, and manages the schedule and retention.

### Share soft delete
- It is **on by default for new accounts**, with **7 days** retention by default (1–365 days are allowed).
- It protects the **whole share** against deletion. It **doesn't** protect individual files; use snapshots or Backup for those.
- Soft-deleted data is **billed**, and the share and its snapshots are restored together.
- If **Azure Backup** protects a share in the account, soft delete is enabled automatically.

```bash
# Create a share (pay-as-you-go standard, hot tier, 1 TiB quota)
az storage share-rm create --storage-account stfiles01 -g rg-storage -n finance --quota 1024 --access-tier Hot
# Premium NFS share
az storage share-rm create --storage-account stpremfiles01 -g rg-storage -n linuxdata --quota 1024 --enabled-protocols NFS --root-squash RootSquash
# Change tier
az storage share-rm update --storage-account stfiles01 -g rg-storage -n finance --access-tier Cool

# Snapshots
az storage share-rm snapshot --storage-account stfiles01 -g rg-storage -n finance
az storage share-rm list --storage-account stfiles01 -g rg-storage --include-snapshot -o table

# Soft delete for shares
az storage account file-service-properties update -n stfiles01 -g rg-storage --enable-delete-retention true --delete-retention-days 14
az storage share-rm list --storage-account stfiles01 -g rg-storage --include-deleted --query "[?deleted]"
az storage share-rm restore --storage-account stfiles01 -g rg-storage -n finance --deleted-version <version>

# Delete share incl. snapshots
az storage share-rm delete --storage-account stfiles01 -g rg-storage -n finance --include snapshots
```
```powershell
New-AzRmStorageShare -ResourceGroupName rg-storage -StorageAccountName stfiles01 -Name finance -QuotaGiB 1024 -AccessTier Hot
New-AzRmStorageShare -ResourceGroupName rg-storage -StorageAccountName stfiles01 -Name finance -Snapshot
Update-AzStorageFileServiceProperty -ResourceGroupName rg-storage -StorageAccountName stfiles01 -EnableShareDeleteRetentionPolicy $true -ShareRetentionDays 14
Restore-AzRmStorageShare -ResourceGroupName rg-storage -StorageAccountName stfiles01 -Name finance -DeletedShareVersion <version>
```

### Mounting
```powershell
# Windows (key-based; identity-based: omit /user and key)
$connectTestResult = Test-NetConnection -ComputerName stfiles01.file.core.windows.net -Port 445
cmd.exe /C "cmdkey /add:`"stfiles01.file.core.windows.net`" /user:`"localhost\stfiles01`" /pass:`"$key`""
New-PSDrive -Name Z -PSProvider FileSystem -Root "\\stfiles01.file.core.windows.net\finance" -Persist
```
```bash
# Linux SMB
sudo mount -t cifs //stfiles01.file.core.windows.net/finance /mnt/finance \
  -o vers=3.1.1,credentials=/etc/smbcredentials/stfiles01.cred,dir_mode=0770,file_mode=0660,serverino,nosharesock,actimeo=30
# Linux NFS 4.1 (premium, via VNet/PE)
sudo mount -t nfs stpremfiles01.file.core.windows.net:/stpremfiles01/linuxdata /mnt/linuxdata -o vers=4,minorversion=1,sec=sys,nconnect=4
```

### 🔶 Azure File Sync (hybrid caching; scenario context)
- **Components:**
  - **Storage Sync Service** (the top-level resource).
  - **Sync group**, which has **exactly one cloud endpoint** (an Azure file share) and **many server endpoints** (paths on registered Windows Servers).
- A server can be registered with **only one** Storage Sync Service.
- **Cloud tiering** keeps hot files local and replaces cold ones with **pointers**, based on a **volume free space %** and/or a **date policy**.
- Changes made **directly in the Azure share** are detected by a change-detection job that runs **every 24 h**. Changes on server endpoints sync immediately.
- **Classic trap:** "Branch offices need fast local access to one central share" → **Azure File Sync**: one sync group, a server endpoint per branch, cloud tiering on.

### ⚠️ Exam traps
- **"Users must restore their own deleted files from Windows Explorer"** → **share snapshots** (Previous Versions).
- **"Protect against accidental share deletion"** → **share soft delete**, plus a CanNotDelete lock on the account.
- **"NFS share on a GPv2 standard account"** → not possible. Use **Premium FileStorage** (SSD).
- **"Mount fails from home office"** → **port 445** is blocked. See [02storage-config-security.md §8](02storage-config-security.md#8-identity-based-access-for-azure-files-smb).

---

## 7. Data Movement: AzCopy, Storage Explorer & Bulk Options

### AzCopy v10 — authorization

| Method | How | Notes |
|---|---|---|
| **Microsoft Entra** | `azcopy login` (interactive/device), or set **`AZCOPY_AUTO_LOGIN_TYPE`** = `DEVICE`, `MSI`, `SPN`, `AZCLI`, `PSCRED` or `WORKLOAD` | The identity needs **data roles** (e.g. Storage Blob Data Contributor). **Owner isn't enough** |
| **SAS** | Append `?<sas>` to the URL | Works for Blob and Files. Needed when the identity has no data role |
| Shared Key | ❌ **Not supported** by AzCopy directly | Generate a SAS instead |

### Commands

| Command | Purpose |
|---|---|
| `azcopy copy` (`cp`) | Upload, download, or **service-to-service** copy (server-side, data doesn't flow through the client) |
| `azcopy sync` | One-way sync based on **last-modified time**. `--delete-destination=true` removes extra files at the destination |
| `azcopy remove` / `make` / `list` | Delete, create container or share, list |
| `azcopy jobs list` / `show` / `resume` / `clean` | Job management. **Resume** after a failure using the job ID |
| `azcopy set-properties` | Change tier, metadata or tags in bulk |
| `azcopy bench` | Performance test |
| `azcopy env` | Show the effective environment variables |

```bash
# --- Auth ---
azcopy login --tenant-id <tenantId>                              # interactive
export AZCOPY_AUTO_LOGIN_TYPE=AZCLI; export AZCOPY_TENANT_ID=<tenantId>   # reuse az login session
export AZCOPY_AUTO_LOGIN_TYPE=MSI                                # on an Azure VM with managed identity

# --- Upload a folder recursively, set tier, verify MD5 ---
azcopy copy "./exports/*" "https://stcontosoprod01.blob.core.windows.net/reports/2026/" \
  --recursive --block-blob-tier Cool --put-md5 --include-pattern "*.csv;*.parquet"

# --- Download with SAS ---
azcopy copy "https://stcontosoprod01.blob.core.windows.net/reports/2026/?<SAS>" "./download" --recursive

# --- Service-to-service (account to account, server-side) ---
azcopy copy "https://stsrc01.blob.core.windows.net/data?<SAS>" \
            "https://stdst01.blob.core.windows.net/data?<SAS>" --recursive --s2s-preserve-access-tier=false

# --- On-prem file server -> Azure Files, preserving NTFS ACLs & timestamps ---
azcopy copy "\\\\fs01\\finance" "https://stfiles01.file.core.windows.net/finance?<SAS>" \
  --recursive --preserve-smb-permissions=true --preserve-smb-info=true

# --- Mirror (destructive on destination!) ---
azcopy sync "./site" "https://stweb01.blob.core.windows.net/\$web" --recursive --delete-destination=true

# --- Dry run, throttle, resume ---
azcopy copy ./big "https://.../c?<SAS>" --recursive --dry-run
azcopy copy ./big "https://.../c?<SAS>" --recursive --cap-mbps 200
azcopy jobs list
azcopy jobs resume <jobId> --source-sas "<SAS>" --destination-sas "<SAS>"
```

**Useful environment variables:** `AZCOPY_CONCURRENCY_VALUE` (parallelism), `AZCOPY_BUFFER_GB`, `AZCOPY_LOG_LOCATION` and `AZCOPY_JOB_PLAN_LOCATION` (move them off a small system disk).

### Azure Storage Explorer
- A cross-platform desktop app (Windows, macOS, Linux) that **uses AzCopy under the hood** for transfers.
- **Connection options:**
  - Entra sign-in, which supports multiple tenants.
  - **Account name + key**, connection string or **SAS URL**. SAS connections are scoped to the SAS's resources, e.g. only one container.
  - The local **Azurite** emulator.
- It manages blobs (tiers, snapshots, versions, soft-deleted items), files (snapshots), queues, tables and **ADLS Gen2 ACLs**. It can also generate SAS tokens and stored access policies.
- **It doesn't create storage accounts.** Use the portal, CLI or IaC.
- **Troubleshooting:**
  - "Entra sign-in but can't see data" → a **data role** is missing, or the firewall blocks the client IP.
  - Corporate proxy → configure the proxy in **Settings**.
  - TLS inspection → **import the SSL certificates**.

### Choosing a bulk migration path

| Scenario | Tool |
|---|---|
| Scripted, online, up to tens of TB, good bandwidth | **AzCopy** |
| Ad hoc, GUI, operator-driven | **Storage Explorer** |
| Huge datasets (tens of TB to PB), limited or no bandwidth | **Azure Data Box** family (Microsoft-supplied devices) |
| Ship **your own disks** (smaller offline transfers, export from Azure) | **Azure Import/Export** (uses the WAImportExport tool, BitLocker) |
| Managed online migration of NFS/SMB shares to Azure Files or Blob | **Azure Storage Mover** |
| Ongoing hybrid caching, lift-and-shift of file servers | **Azure File Sync** |
| Orchestrated pipelines and transforms | **Azure Data Factory** |

### ⚠️ Exam traps
- **"AzCopy with storage account key"** → not supported. Use a **SAS** or **Entra** (`azcopy login`).
- **"AzCopy login succeeds but 403 on upload"** → the identity lacks **Storage Blob Data Contributor**. Contributor or Owner (management plane) isn't enough.
- **"Copy between two accounts without downloading locally"** → **service-to-service `azcopy copy`**. It's server-side.
- **"Keep destination identical to source, removing extra files"** → **`azcopy sync --delete-destination=true`**.
- **"Migrate 200 TB with a 100 Mbps link within 2 weeks"** → **Data Box**. An online transfer would take months.
- **"Preserve NTFS ACLs copying to Azure Files"** → `--preserve-smb-permissions=true`, or Azure File Sync / Storage Mover.

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Blob docs – Access tiers overview](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)
- [Azure Blob docs – Rehydrate an archived blob](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview)
- [Azure Blog – Smart tier now generally available](https://azure.microsoft.com/en-us/blog/optimize-object-storage-costs-automatically-with-smart-tier-now-generally-available/)
- [Azure Updates (via mc.merill.net) – AZ559746: GA Smart Tier](https://mc.merill.net/message/AZ559746)
- [Azure Blog – Cold tier generally available](https://azure.microsoft.com/en-us/blog/efficiently-store-data-with-azure-blob-storage-cold-tier-now-generally-available/)
- [Azure Blob docs – Data protection overview](https://learn.microsoft.com/en-us/azure/storage/blobs/data-protection-overview)
- [Azure Blob docs – Soft delete for blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview)
- [Azure Blob docs – Soft delete for containers](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-container-overview)
- [Azure Blob docs – Blob versioning](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview)
- [Azure Blob docs – Point-in-time restore for block blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/point-in-time-restore-overview)
- [Azure Blob docs – Immutable storage for blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview)
- [Azure Blob docs – Object replication overview](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-overview)
- [Azure Blob docs – Configure object replication](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-configure)
- [Azure Blob docs – Prevent object replication across tenants](https://learn.microsoft.com/en-us/azure/storage/blobs/object-replication-prevent-cross-tenant-policies)
- [Azure Blob docs – Lifecycle management overview](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)
- [Azure Blob docs – Lifecycle management policy structure](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-policy-structure)
- [Azure Files docs – Understand Azure Files billing (provisioned v2)](https://learn.microsoft.com/en-us/azure/storage/files/understanding-billing)
- [Tech Community – Lower costs and boost flexibility with Azure Files provisioned v2](https://techcommunity.microsoft.com/blog/azurestorageblog/lower-costs-and-boost-flexibility-with-azure-files-provisioned-v2/4443621)
- [Azure Files docs – Share snapshots overview](https://learn.microsoft.com/en-us/azure/storage/files/storage-snapshots-files)
- [Azure Files docs – Soft delete to prevent accidental share deletion](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-prevent-file-share-deletion)
- [Azure Backup docs – Azure Files backup support matrix](https://learn.microsoft.com/en-us/azure/backup/azure-file-share-support-matrix)
- [Azure Files docs – Planning for an Azure File Sync deployment](https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-planning)
- [Azure Storage docs – Get started with AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
- [Azure Storage docs – Authorize AzCopy with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-authorize-azure-active-directory)
- [Azure Storage docs – AzCopy configuration settings (env vars)](https://learn.microsoft.com/en-us/azure/storage/common/storage-ref-azcopy-configuration-settings)
- [Tech Community – AzCopy support for Entra ID authentication](https://techcommunity.microsoft.com/blog/azurestorageblog/azcopy-support-for-entra-id-authentication/4037559)
- [GitHub – Azure/azure-storage-azcopy](https://github.com/Azure/azure-storage-azcopy)
- [Azure Storage docs – Storage Explorer troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/alerts/storage-explorer-troubleshooting)
- [Azure Architecture Center – Data transfer options (offline/online)](https://learn.microsoft.com/en-us/azure/architecture/data-guide/scenarios/data-transfer)
