# Storage Accounts: Configuration, Redundancy & Security

> **Exam domain:** Implement and manage storage (**15–20%**, skills measured as of April 17, 2026).
> **Official skills covered:** Configure Azure Storage firewalls and virtual networks · Create and use shared access signature (SAS) tokens · Configure stored access policies · Manage access keys · Configure identity-based access for Azure Files · Create and configure storage accounts · Configure Azure Storage redundancy · Configure storage account encryption.
> Object replication, tiers, data protection (soft delete, versioning, snapshots), lifecycle management, file shares/containers and AzCopy/Storage Explorer are in [02-lifecycle-migration.md](02-lifecycle-migration.md). Private endpoints vs service endpoints (deep dive) are in [../04-virtual-networking/04-private-endpoints-vs-service-endpoints.md](../04-virtual-networking/04-private-endpoints-vs-service-endpoints.md).

---

## 1. Storage Account Types

| Kind (`--kind`) | Performance | Services | Redundancy | Use case |
|---|---|---|---|---|
| **StorageV2** (GPv2) | Standard | Blob, Files, Queue, Table, ADLS Gen2 | LRS, ZRS, GRS, RA-GRS, GZRS, RA-GZRS | **The default for almost everything** |
| **BlockBlobStorage** | Premium (SSD) | Block + append blobs only | LRS, ZRS | Low latency, high transaction rate |
| **FileStorage** | Premium (SSD) | Azure Files only (SMB **and NFS**) | LRS, ZRS | Enterprise file shares, **NFS 4.1** |
| **StorageV2** + Premium SKU | Premium (SSD) | **Page blobs** only | LRS (ZRS in some regions) | Unmanaged VM disks (legacy) |
| ~~Storage~~ (GPv1), ~~BlobStorage~~ | Legacy | — | — | **Retired 13 Oct 2026.** Accounts not yet upgraded are migrated to GPv2 automatically |

### Architecture rules
- The **account name** must be **globally unique**, 3–24 characters, **lowercase letters and digits only**. It becomes the DNS name: `<name>.blob.core.windows.net`, `.file.`, `.queue.`, `.table.`, `.dfs.` and `.web.` (static website).
- **Performance tier (Standard/Premium) and kind are fixed at creation.** To move from Standard to Premium, you have to create a new account and copy the data.
- **Upgrading GPv1 to GPv2 is one-way**, free and non-disruptive. The default access tier after the upgrade is **Hot**, and operation pricing changes.
- **Hierarchical namespace (HNS, ADLS Gen2)** is chosen at creation. A one-way in-place upgrade is available, but it is **blocked** by several features, including object replication, point-in-time restore and some soft-delete or versioning combinations.
- **NFS 3.0 on blob** requires HNS and **network restriction**: a VNet or private endpoint, not public access. **NFS on Azure Files** requires **Premium FileStorage**, and secure transfer must be **disabled** for the NFS share because NFS doesn't use TLS. Network ACLs or a private endpoint protect it instead.
- The default limit is 250 storage accounts per region per subscription (500 with a quota increase).
- **TLS:** Azure Storage **retired TLS 1.0/1.1 on 3 Feb 2026**. **TLS 1.2 is the minimum** for all accounts (`--min-tls-version TLS1_2`).

```bash
# Standard GPv2, zone-redundant, hardened defaults
az storage account create -n stcontosoprod01 -g rg-storage -l westeurope \
  --kind StorageV2 --sku Standard_ZRS --access-tier Hot \
  --min-tls-version TLS1_2 --https-only true \
  --allow-blob-public-access false --allow-shared-key-access false \
  --default-action Deny --public-network-access Enabled

# ADLS Gen2 (HNS) + NFS-ready (fixed at creation)
az storage account create -n stdatalake01 -g rg-storage -l westeurope \
  --kind StorageV2 --sku Standard_LRS --hns true

# Premium file shares (NFS / high IOPS)
az storage account create -n stpremfiles01 -g rg-storage -l westeurope \
  --kind FileStorage --sku Premium_ZRS

# Inspect
az storage account show -n stcontosoprod01 -g rg-storage \
  --query "{kind:kind, sku:sku.name, tier:accessTier, hns:isHnsEnabled, tls:minimumTlsVersion, sharedKey:allowSharedKeyAccess}"
```
```powershell
New-AzStorageAccount -ResourceGroupName rg-storage -Name stcontosoprod01 -Location westeurope `
  -SkuName Standard_ZRS -Kind StorageV2 -AccessTier Hot `
  -MinimumTlsVersion TLS1_2 -EnableHttpsTrafficOnly $true -AllowBlobPublicAccess $false

# Upgrade GPv1 -> GPv2 (irreversible)
Set-AzStorageAccount -ResourceGroupName rg-storage -Name stlegacy01 -UpgradeToStorageV2 -AccessTier Cool
```

### ⚠️ Exam traps
- **"Store NFS file shares"** → **Premium FileStorage**. For NFS on blobs, use GPv2/BlockBlob **with HNS**.
- **"Change the storage account from Standard to Premium"** → **not possible**. Create a new account and use AzCopy.
- **"Queues/tables on a Premium account"** → only **Standard GPv2** supports queues and tables.
- **Archive tier** isn't supported on **ZRS, GZRS or RA-GZRS** accounts (only LRS, GRS, RA-GRS) or on Premium accounts. A scenario such as "Archive blobs in a ZRS account" is a trap. See [02-lifecycle-migration.md](02-lifecycle-migration.md).

---

## 2. Redundancy

| SKU | Copies | Scope | Read in secondary | Survives |
|---|---|---|---|---|
| **LRS** | 3 | 1 datacenter (one zone) | — | Disk / rack failure |
| **ZRS** | 3 | 3 **availability zones**, primary region | — | Zone failure (**synchronous**) |
| **GRS** | 6 | LRS in primary + LRS in **paired** region (async) | ❌ (only after failover) | Region failure |
| **RA-GRS** | 6 | Same as GRS | ✅ `<name>-secondary.blob.core.windows.net` | Region failure + read during outage |
| **GZRS** | 6 | **ZRS** in primary + LRS in paired region | ❌ | Zone **and** region failure |
| **RA-GZRS** | 6 | Same as GZRS | ✅ | Max durability (16 nines) + read access |

### Architecture rules
- **Geo-replication is asynchronous.** The **Last Sync Time** shows how far the secondary lags. Anything written after that time may be lost in an unplanned failover. RPO is typically **< 15 min**, but no SLA covers it.
- The secondary is always in the **paired region**. You **can't choose** it.
- **Failover types:**

| Type | Who triggers | Data loss | Redundancy afterwards |
|---|---|---|---|
| **Customer-managed planned failover** (GA Nov 2025) | You (DR drills, both regions healthy) | **None.** It waits for sync | **Geo-redundancy kept**. Primary and secondary swap, and you can fail back |
| **Customer-managed (unplanned) failover** | You (primary down) | **Possible** (data since Last Sync Time) | Account becomes **LRS** in the new primary. You must **reconfigure GRS** yourself, which re-copies all data and costs money |
| **Microsoft-managed failover** | Microsoft (major disaster) | Possible | — |

- **Changing redundancy:**
  - **LRS ↔ GRS/RA-GRS** and **ZRS ↔ GZRS/RA-GZRS** is a simple SKU change (`az storage account update --sku`).
  - **Adding or removing zone redundancy** (LRS → ZRS, GRS → GZRS) needs a **conversion**. It can be customer-initiated from the portal's "Redundancy" blade or by support request. Manual migration with AzCopy is the alternative.
  - You **can't convert** an account while a **failover** is in progress. Accounts that hold **Archive** blobs can't move to ZRS-family SKUs.

```bash
# LRS -> GRS (simple update)
az storage account update -n stcontosoprod01 -g rg-storage --sku Standard_RAGRS

# Check geo-replication status / Last Sync Time
az storage account show -n stcontosoprod01 -g rg-storage --expand geoReplicationStats \
  --query "{status:geoReplicationStats.status, lastSync:geoReplicationStats.lastSyncTime, canFailover:geoReplicationStats.canFailover, canPlannedFailover:geoReplicationStats.canPlannedFailover}"

# Unplanned failover (data loss possible; account ends up LRS)
az storage account failover -n stcontosoprod01 -g rg-storage --yes
# Planned failover (no data loss, keeps geo-redundancy)
az storage account failover -n stcontosoprod01 -g rg-storage --failover-type Planned --yes
```
```powershell
Set-AzStorageAccount -ResourceGroupName rg-storage -Name stcontosoprod01 -SkuName Standard_RAGZRS
$sa = Get-AzStorageAccount -ResourceGroupName rg-storage -Name stcontosoprod01 -IncludeGeoReplicationStats
$sa.GeoReplicationStats.LastSyncTime
Invoke-AzStorageAccountFailover -ResourceGroupName rg-storage -Name stcontosoprod01 -FailoverType Planned -Force
# Customer-initiated zone conversion (LRS -> ZRS)
Start-AzStorageAccountMigration -ResourceGroupName rg-storage -AccountName stcontosoprod01 -TargetSku Standard_ZRS
```

### ⚠️ Exam traps
- **"Survive a zone outage and keep data in one region (data residency)"** → **ZRS**. GZRS replicates to another region.
- **"Read data from the secondary region without failover"** → **RA-GRS / RA-GZRS** only.
- **"Minimize cost; data can be regenerated"** → **LRS**.
- **"After a (unplanned) failover the account is…"** → **LRS** in the former secondary region.
- **"Premium FileStorage with GRS"** → doesn't exist. Premium means **LRS/ZRS only**.
- Azure Files **large file shares** (100 TiB on standard) historically lacked GRS/GZRS support. Check the current matrix before choosing.

---

## 3. Network Access: Firewall, VNet Rules, Private Endpoints

### Public network access settings (`publicNetworkAccess` + `networkAcls.defaultAction`)

| Portal option | Effect |
|---|---|
| **Enabled from all networks** | `defaultAction=Allow`. Anyone with valid auth can reach the public endpoint |
| **Enabled from selected virtual networks and IP addresses** | `defaultAction=Deny`, plus IP rules, VNet rules (service endpoints) and resource instance rules |
| **Disabled** | Only **private endpoints** work. IP and VNet rules are ignored |

### Rules
- **IP network rules:**
  - Only **public** IPv4 addresses and CIDR ranges are allowed, up to **400 rules**. RFC 1918 private ranges are **not allowed**.
  - **/31 and /32 ranges aren't supported as CIDR.** Add those addresses as individual IPs.
  - IP rules **don't apply to traffic from the same Azure region** as the account, because that traffic uses private Azure IPs. Use **VNet rules or private endpoints** instead.
  - On-premises access through **ExpressRoute Microsoft peering** or **NAT** requires allowing the NAT public IPs.
- **VNet rules:**
  - The subnet needs the **`Microsoft.Storage` service endpoint**, or **`Microsoft.Storage.Global`** for cross-region access.
  - The VNet can be in another subscription, or even another tenant (cross-tenant needs the subnet's full resource ID and a PowerShell/CLI call).
- **Resource instance rules:** allow a specific Azure resource instance, such as a particular Synapse workspace or Data Factory, through its **managed identity**.
- **Exceptions (`bypass`):**
  - `AzureServices`: trusted Microsoft services such as Azure Backup, Event Grid, Azure Monitor and Site Recovery.
  - `Logging` and `Metrics`: read access to logs and metrics.
- **Private endpoints:**
  - You need **one PE per sub-resource** (`blob`, `file`, `queue`, `table`, `dfs`, `web`), plus a secondary PE for RA-GRS secondary reads (`blob_secondary`).
  - DNS goes through `privatelink.blob.core.windows.net` and similar zones.
  - The **firewall doesn't apply to PE traffic**. It still applies to the public endpoint.
- 🔶 **Network Security Perimeter (NSP):** a newer, cross-service perimeter for PaaS. It is good to know about, but the current AZ-104 skill wording is "firewalls and virtual networks".

```bash
# Lock down to selected networks
az storage account update -n stcontosoprod01 -g rg-storage --default-action Deny --bypass AzureServices Logging Metrics

# IP rule (public IP of on-prem NAT)
az storage account network-rule add -n stcontosoprod01 -g rg-storage --ip-address 203.0.113.0/24

# VNet rule (requires service endpoint on subnet)
az network vnet subnet update -g rg-net --vnet-name vnet-hub -n snet-app --service-endpoints Microsoft.Storage
az storage account network-rule add -n stcontosoprod01 -g rg-storage --subnet $(az network vnet subnet show -g rg-net --vnet-name vnet-hub -n snet-app --query id -o tsv)
# (pass the full subnet resource ID when the VNet is in another RG/subscription)

# Resource instance rule
az storage account network-rule add -n stcontosoprod01 -g rg-storage \
  --resource-id /subscriptions/<sub>/resourceGroups/rg-data/providers/Microsoft.Synapse/workspaces/syn-prod \
  --tenant-id <tenantId>

az storage account network-rule list -n stcontosoprod01 -g rg-storage

# Disable public access entirely (PE only)
az storage account update -n stcontosoprod01 -g rg-storage --public-network-access Disabled
```
```powershell
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName rg-storage -Name stcontosoprod01 -DefaultAction Deny -Bypass AzureServices,Logging,Metrics
Add-AzStorageAccountNetworkRule -ResourceGroupName rg-storage -Name stcontosoprod01 -IPAddressOrRange "203.0.113.0/24"
$subnet = Get-AzVirtualNetwork -ResourceGroupName rg-net -Name vnet-hub | Get-AzVirtualNetworkSubnetConfig -Name snet-app
Add-AzStorageAccountNetworkRule -ResourceGroupName rg-storage -Name stcontosoprod01 -VirtualNetworkResourceId $subnet.Id
```

### Troubleshooting matrix

| Symptom | Likely cause |
|---|---|
| Portal shows *"This request is not authorized to perform this operation"* when browsing containers | The **firewall** blocks **your client IP**. The portal's data-plane calls come from your browser. Add the client IP |
| VM in the same region can't reach the account despite an IP rule for the VM's public IP | Same-region traffic uses private IPs. Add a **VNet rule** (service endpoint) or a **PE** |
| Azure Backup or Site Recovery fails against a locked-down account | The **"Allow trusted Microsoft services"** exception is missing |
| PE configured, but the client still resolves the public IP | Private DNS zone **not linked** to the VNet, or the on-premises DNS doesn't forward to Azure DNS / DNS Private Resolver |
| `AuthorizationFailure` from a subnet with a service endpoint | The VNet rule is missing on the account, or the service endpoint was enabled on the wrong subnet |

### ⚠️ Exam traps
- **"Allow only VNet1/Subnet1; minimal cost; no private IP needed"** → **service endpoint + VNet rule**. "Access from on-premises over VPN/ER with a private IP" → **private endpoint**.
- **"Allow 10.0.0.0/16 in the storage firewall"** → **invalid**. IP rules accept public addresses only.
- **Disabling public network access** blocks portal browsing from outside the VNet as well, so admins need a jump host or a PE.

---

## 4. Authorization Methods Overview

| Method | Scope | Revocation | Recommended? |
|---|---|---|---|
| **Microsoft Entra ID (RBAC data roles)** | Blob, Queue, Table, Files (REST + SMB via Kerberos) | Remove the role assignment | ✅ **Preferred** |
| **Shared Key (access keys)** | Full control of the whole account | **Rotate** the key | ❌ Disable if possible (`allowSharedKeyAccess=false`) |
| **SAS (account / service)** | Scoped, time-bound | Rotate the signing key, or use a stored access policy | ⚠️ Use with an expiration policy |
| **User delegation SAS** | Blob (and ADLS) only, signed with Entra credentials | Revoke user delegation keys, or remove RBAC | ✅ Best kind of SAS |
| **Anonymous (public) read** | Blob containers | Set access level to Private, or set `allowBlobPublicAccess=false` | ❌ Disabled by default on new accounts |

### Data-plane RBAC roles (control plane ≠ data plane)

| Role | Grants |
|---|---|
| **Owner / Contributor** | Management plane, **including `listKeys`**. That means **indirect full data access** through the keys |
| **Reader** | Management plane read. **No data access** unless keys or data roles are added |
| **Storage Account Contributor** | Manage the account, including keys, so it also has **indirect data access** |
| **Storage Blob Data Owner** | Full blob data access + **POSIX ACL management** on ADLS Gen2 |
| **Storage Blob Data Contributor / Reader** | Read/write/delete blobs, or read only |
| **Storage Blob Delegator** | Get a **user delegation key** (to create a UD SAS) |
| **Storage Queue Data Contributor / Reader / Message Sender / Message Processor** | Queue data |
| **Storage Table Data Contributor / Reader** | Table data |
| **Storage File Data SMB Share Reader / Contributor / Elevated Contributor** | **Share-level** access over **SMB** (identity-based). "Elevated" adds the right to modify NTFS ACLs |
| **Storage File Data Privileged Reader / Contributor** | Files over **REST** (portal, AzCopy, SDK) with OAuth. Bypasses file and directory ACLs |

### ⚠️ Exam traps
- **"A user with Reader on the account can't see blobs in the portal"**:
  - Reader can't call `listKeys`, so the portal falls back to Entra auth, and the user has **no data role**.
  - Fix: assign **Storage Blob Data Reader**, or switch the container's "Authentication method" to Entra.
- **"Least privilege: an app must upload blobs to one container"** → **Storage Blob Data Contributor scoped to the container**. Contributor on the account is wrong.
- **"Data roles assigned but still 403"**:
  - **RBAC propagation** can take up to ~10 minutes.
  - Or the **firewall** blocks the request.
  - Or the account requires Entra auth while the client is still using a key.
- **"Prevent all key-based and SAS (account/service) access"** → set `allowSharedKeyAccess=false`. **User delegation SAS still works**, because it is signed with Entra.

---

## 5. Access Keys

- There are **two keys (key1 and key2)**, each 512-bit. **Either** one grants **full** access to all data and services in the account.
- **Rotation pattern (zero downtime):**
  1. Switch the apps to key2.
  2. Regenerate key1.
  3. Switch the apps back to key1.
  4. Regenerate key2.

  The better approach is to store keys in **Key Vault** and rotate them automatically.
- **Key expiration policy (`keyPolicy.keyExpirationPeriodInDays`):** this only **flags** overdue keys and can drive Azure Policy or Advisor alerts. It **doesn't block** expired keys.
- **Regenerating a key invalidates every account SAS and service SAS signed with it.** That includes service SASs bound to a stored access policy, because they are key-signed too.
- **`allowSharedKeyAccess=false`** rejects Shared Key and every key-signed SAS. Check the following before you flip it:
  - Azure Files **SMB with a storage key**. With identity-based access, SMB keeps working.
  - Older tools and services that still need keys, such as some Azure Monitor diagnostic paths and older Function App `AzureWebJobsStorage` settings.

```bash
az storage account keys list -n stcontosoprod01 -g rg-storage -o table
az storage account keys renew -n stcontosoprod01 -g rg-storage --key key1
az storage account update -n stcontosoprod01 -g rg-storage --key-exp-days 90
az storage account update -n stcontosoprod01 -g rg-storage --allow-shared-key-access false
# Connection string (uses key1)
az storage account show-connection-string -n stcontosoprod01 -g rg-storage
```
```powershell
Get-AzStorageAccountKey -ResourceGroupName rg-storage -Name stcontosoprod01
New-AzStorageAccountKey -ResourceGroupName rg-storage -Name stcontosoprod01 -KeyName key2
Set-AzStorageAccount -ResourceGroupName rg-storage -Name stcontosoprod01 -KeyExpirationPeriodInDay 90
Set-AzStorageAccount -ResourceGroupName rg-storage -Name stcontosoprod01 -AllowSharedKeyAccess $false
```

---

## 6. Shared Access Signatures (SAS)

### SAS types

| Type | Signed with | Scope | Supports stored access policy | Max lifetime |
|---|---|---|---|---|
| **User delegation SAS** | **User delegation key** (Entra credentials) | Blob / container / directory (ADLS) | ❌ | **7 days** (the key's max life) |
| **Service SAS** | Account key | One service: a blob, container, share, file, queue or table | ✅ | Unlimited (policy-limited) |
| **Account SAS** | Account key | One or more services, plus service-level ops (e.g. Get/Set Service Properties) | ❌ | Unlimited (policy-limited) |

### SAS token anatomy (`?sv=...&sig=...`)

| Param | Meaning |
|---|---|
| `sv` | Signed version (service API version) |
| `ss` | (Account SAS) services: `b` blob, `f` file, `q` queue, `t` table |
| `srt` | (Account SAS) resource types: `s` service, `c` container, `o` object |
| `sr` | (Service SAS) resource: `b` blob, `c` container, `d` directory, `s` share, `f` file |
| `sp` | Permissions: `r`ead `a`dd `c`reate `w`rite `d`elete `l`ist… **the order matters in the string** |
| `st` / `se` | Start / expiry (UTC) |
| `sip` | Allowed client IP or range |
| `spr` | Protocol: `https` or `https,http` |
| `si` | **Stored access policy identifier** (service SAS) |
| `skoid`, `sktid`, `ske`… | User delegation key fields (UD SAS) |
| `sig` | HMAC-SHA256 signature |

### Revoking a SAS (high-frequency exam topic)

| SAS type | How to revoke |
|---|---|
| Service SAS **linked to a stored access policy** | **Delete the policy, or change its expiry.** Only that policy's SASs are invalidated; nothing else is affected |
| Ad hoc service SAS / account SAS | **Regenerate the account key** that signed it. That also breaks everything else using the key |
| User delegation SAS | `az storage account revoke-delegation-keys` (revokes **all** UD keys), or remove the user's RBAC role or Delegator permission |

### SAS expiration policy
- This is an account-level `sasPolicy.sasExpirationPeriod` (e.g. `1.00:00:00`).
- **Action:**
  - **`Log`** is the default and only records SASs that exceed the period in the logs (diagnostic logs show `SasExpiryStatus`).
  - **`Block`** **rejects** SASs whose validity exceeds the period. It is newer and Microsoft-recommended.
- It covers **account, service and user delegation SAS**. Configuring it can require **rotating both keys once** if they were never rotated.

```bash
# --- User delegation SAS (preferred) ---
az storage container generate-sas --account-name stcontosoprod01 -n reports \
  --permissions rl --expiry 2026-12-10T00:00Z --auth-mode login --as-user -o tsv

# --- Service SAS for a blob (key-signed) ---
az storage blob generate-sas --account-name stcontosoprod01 -c reports -n q3.pdf \
  --permissions r --expiry 2026-12-08T18:00Z --https-only --ip 203.0.113.10 --account-key "$KEY" -o tsv

# --- Account SAS ---
az storage account generate-sas --account-name stcontosoprod01 --services bf --resource-types co \
  --permissions rwl --expiry 2026-12-31T00:00Z --https-only --account-key "$KEY" -o tsv

# --- SAS expiration policy (1 day) ---
az storage account update -n stcontosoprod01 -g rg-storage --sas-expiration-period 1.00:00:00

# --- Revoke all user delegation keys ---
az storage account revoke-delegation-keys -n stcontosoprod01 -g rg-storage
```
```powershell
# User delegation SAS
$ctx = New-AzStorageContext -StorageAccountName stcontosoprod01 -UseConnectedAccount
New-AzStorageContainerSASToken -Context $ctx -Name reports -Permission rl -ExpiryTime (Get-Date).AddDays(2)

# Account SAS (key context)
$kctx = New-AzStorageContext -StorageAccountName stcontosoprod01 -StorageAccountKey $key
New-AzStorageAccountSASToken -Context $kctx -Service Blob,File -ResourceType Container,Object -Permission rwl -ExpiryTime (Get-Date).AddDays(30) -Protocol HttpsOnly

# SAS expiration policy + Block action
Set-AzStorageAccount -ResourceGroupName rg-storage -Name stcontosoprod01 -SasExpirationPeriod "1.00:00:00" -SasExpirationAction Block

Revoke-AzStorageAccountUserDelegationKeys -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01
```

### ⚠️ Exam traps
- **"Revoke one partner's SAS without affecting others"** → it must have been issued against a **stored access policy**. Delete or modify that policy. Without one, the only option is key rotation, which breaks everyone.
- **"SAS valid for 30 days, signed with Entra credentials"** → impossible, because the **user delegation SAS max is 7 days**.
- **"SAS returns 403 although it hasn't expired"**:
  - **Clock skew**: `st` set to "now" on a client with a fast clock. Omit `st` or subtract 15 minutes.
  - The `sip` doesn't match the client's **public** IP.
  - The **firewall** blocks the client. A SAS doesn't bypass network rules.
  - The signing key was **rotated**.
  - The permission is missing (e.g. `l` for listing).
- **"Account SAS to change CORS or service properties"** → only an **account SAS** with `srt=s` can do that. A service SAS can't.
- A **SAS doesn't bypass the storage firewall.**
- **Shared Key disabled** → service and account SASs fail. Only **user delegation SAS** works.

---

## 7. Stored Access Policies

- A stored access policy is defined on a **container, file share, queue or table**, with **up to 5 policies each**.
- It holds `start`, `expiry` and `permissions`. A **service SAS** references it through `si=<policyName>`.
- **Fields are inherited.** A field set in the policy must **not** also be set in the SAS (e.g. expiry in both → error 403/400).
- Changing a policy takes effect for **existing** SASs. It can take **up to 30 seconds** to apply.
- **Not supported** for account SAS or user delegation SAS.
- **Immutability policies** (container-level WORM) are a separate feature, not a stored access policy.

```bash
az storage container policy create --account-name stcontosoprod01 -c reports -n partner-a \
  --permissions rl --expiry 2027-01-31T00:00Z --account-key "$KEY"
az storage container policy list --account-name stcontosoprod01 -c reports --account-key "$KEY"

# Service SAS bound to the policy (no expiry/permissions in the SAS itself)
az storage container generate-sas --account-name stcontosoprod01 -n reports --policy-name partner-a --account-key "$KEY" -o tsv

# Revoke: delete or expire the policy
az storage container policy update --account-name stcontosoprod01 -c reports -n partner-a --expiry 2000-01-01T00:00Z --account-key "$KEY"
az storage container policy delete --account-name stcontosoprod01 -c reports -n partner-a --account-key "$KEY"

# File share policy
az storage share policy create --account-name stcontosoprod01 -s finance -n ro-30d --permissions rl --expiry 2027-01-31T00:00Z --account-key "$KEY"
```
```powershell
$kctx = New-AzStorageContext -StorageAccountName stcontosoprod01 -StorageAccountKey $key
New-AzStorageContainerStoredAccessPolicy -Container reports -Policy partner-a -Permission rl -ExpiryTime (Get-Date).AddMonths(1) -Context $kctx
New-AzStorageContainerSASToken -Name reports -Policy partner-a -Context $kctx
Remove-AzStorageContainerStoredAccessPolicy -Container reports -Policy partner-a -Context $kctx
```

---

## 8. Identity-Based Access for Azure Files (SMB)

### Identity sources (one per storage account)

| Source | Identities | Client requirements | Typical scenario |
|---|---|---|---|
| **On-premises AD DS** | Hybrid users (**synced to Entra** for share-level RBAC) | Domain-joined client with **line of sight to a DC** | Classic lift-and-shift file servers |
| **Microsoft Entra Domain Services** | Entra users (synced into the managed domain) | VM **joined to the Entra DS domain**, in a VNet that can reach it | Cloud-only orgs that need Kerberos/NTLM |
| **Microsoft Entra Kerberos** (hybrid identities) | Hybrid users | **Entra joined or hybrid joined** clients (Windows 10/11, Server 2022+). No DC line of sight needed | AVD/FSLogix, remote users |
| 🔶 **Microsoft Entra Kerberos** (cloud-only identities) | Cloud-only users | Entra joined Windows 11 | **GA announced May 2026** (was preview). Check region and feature limits |

### The two layers of permissions

| Layer | Configured with | Notes |
|---|---|---|
| **Share-level** | **Azure RBAC**: Storage File Data SMB Share Reader / Contributor / Elevated Contributor, assigned to the **Entra identity** (user or group), **or** a **default share-level permission** for all authenticated identities | The identity must exist in **Entra ID**. For AD DS, users must be **synced**, because pure on-premises-only accounts can't get RBAC. Use the default share-level permission to cover them |
| **Directory/file-level** | **Windows ACLs (NTFS)** set with `icacls` or File Explorer | Enforced **in addition to** share-level. **Most restrictive wins** |

### Setup flow (AD DS)
1. Install the **AzFilesHybrid** PowerShell module on a domain-joined machine.
2. Run **`Join-AzStorageAccount`**. It creates a **computer account** (default) or a **service logon account** in AD representing the storage account. Watch the **AD password expiration** for that object: rotate its Kerberos key, or it breaks.
3. Assign **share-level RBAC**, or set a default share-level permission.
4. Mount with the **storage account key** (or as an admin with **Elevated Contributor**) and set the **NTFS ACLs**.
5. Users mount `\\<account>.file.core.windows.net\<share>` with their own credentials.

```powershell
# AD DS (run on a domain-joined machine with RSAT + AzFilesHybrid)
Import-Module AzFilesHybrid
Join-AzStorageAccount -ResourceGroupName rg-storage -StorageAccountName stfiles01 `
  -DomainAccountType ComputerAccount -OrganizationalUnitDistinguishedName "OU=AzureFiles,DC=contoso,DC=com"
Debug-AzStorageAccountAuth -StorageAccountName stfiles01 -ResourceGroupName rg-storage -Verbose   # diagnostics

# Rotate the AD object's Kerberos password (avoid expiry outage)
Update-AzStorageAccountADObjectPassword -RotateToKerbKey kerb2 -ResourceGroupName rg-storage -StorageAccountName stfiles01

# Entra Kerberos (hybrid identities)
Set-AzStorageAccount -ResourceGroupName rg-storage -StorageAccountName stfiles01 `
  -EnableAzureActiveDirectoryKerberosForFile $true -ActiveDirectoryDomainName contoso.com -ActiveDirectoryDomainGuid "<guid>"

# Default share-level permission for all authenticated identities
Set-AzStorageAccount -ResourceGroupName rg-storage -StorageAccountName stfiles01 `
  -DefaultSharePermission StorageFileDataSmbShareContributor

# Share-level RBAC scoped to one share
New-AzRoleAssignment -SignInName user@contoso.com -RoleDefinitionName "Storage File Data SMB Share Contributor" `
  -Scope "/subscriptions/<sub>/resourceGroups/rg-storage/providers/Microsoft.Storage/storageAccounts/stfiles01/fileServices/default/fileshares/finance"
```
```bash
# Entra Domain Services
az storage account update -n stfiles01 -g rg-storage --enable-files-aadds true
# Entra Kerberos
az storage account update -n stfiles01 -g rg-storage --enable-files-aadkerb true
# Default share permission
az storage account update -n stfiles01 -g rg-storage --default-share-permission StorageFileDataSmbShareReader

# Mount check: is port 445 reachable?
#   Windows: Test-NetConnection stfiles01.file.core.windows.net -Port 445
```

### Troubleshooting SMB mounts

| Symptom | Cause / fix |
|---|---|
| **System error 53 / 67 / timeout** | **TCP 445 outbound blocked** by the ISP or corporate firewall. Use **VPN/ExpressRoute + private endpoint**, Azure File Sync, or REST-based tools |
| **System error 5 (Access denied)** | Missing share-level RBAC, NTFS ACL denies, the **storage firewall** blocks the client, or the identity source is misconfigured |
| Access denied right after the RBAC assignment | Propagation delay (wait), or **Kerberos ticket cache**. Run `klist purge` and remount |
| Works with the key but not with identity | Run `Debug-AzStorageAccountAuth`, check the AD object password, the SPN `cifs/<account>.file.core.windows.net` and DC line of sight |
| SMB 1.0 client can't connect | Azure Files needs **SMB 2.1+**, and **SMB 3.x with encryption** for access from outside the region or on-premises |

### ⚠️ Exam traps
- **"Assign NTFS permissions to a cloud-only user via AD DS auth"**:
  - AD DS needs **hybrid users**.
  - Cloud-only users need **Entra DS**, or 🔶 Entra Kerberos cloud-only.
- **"Grant everyone in the org read access to all shares with minimal admin effort"** → a **default share-level permission**.
- **Only one AD source** can be enabled per storage account, so AD DS and Entra DS can't run together.
- **Share-level RBAC ≠ the Reader role.** A user with **Owner** on the storage account **still can't mount via identity** without a **Storage File Data SMB** role, because those are data roles.
- To **set the initial NTFS ACLs**, mount with the **storage key** or use **SMB Elevated Contributor**.

---

## 9. Encryption

### Encryption at rest (SSE)
- It is **always on** (AES-256, FIPS 140-2) for all data, all tiers and all redundancies. It **can't be disabled** and costs nothing extra.
- **Key options:**

| Option | Where the key lives | Notes |
|---|---|---|
| **Microsoft-managed keys (MMK)** | Microsoft | Default |
| **Customer-managed keys (CMK)** | **Key Vault or Managed HSM** | **Account-wide**. Rotation can be automatic, using a key version-less URI |
| **Customer-provided keys (CPK)** | The client sends the key **per request** (blob) | Azure doesn't store the key. Lose it and you lose the data |

- **CMK requirements:**
  - Key Vault with **soft delete + purge protection** enabled.
  - A **managed identity** (system- or user-assigned) on the storage account with the **Key Vault Crypto Service Encryption User** role, or a `get/wrapKey/unwrapKey` access policy.
  - **RSA or RSA-HSM** keys of 2048, 3072 or 4096 bits.
  - Key Vault firewall must allow trusted services.
  - **Cross-tenant CMK** works with a user-assigned MI plus a multi-tenant app.
- **Revoking CMK access** (disabling the key or removing permissions) makes the data **inaccessible** within about an hour. That works as a "crypto-shred" switch.
- **Queue and Table CMK:** these services use an account-scoped key **only if** you set `encryptionKeyTypeForQueue/Table = Account` **at account creation**. Otherwise they are MMK-only.
- **Infrastructure encryption** (double encryption at the infrastructure layer, with MMK) can **only be enabled at creation**.
- **Encryption scopes:**
  - Scope encryption to a **container or blob**, each with its own key (MMK or CMK). Multi-tenant isolation is the classic use.
  - A container can **force a default scope** (`--prevent-encryption-scope-override`).

### Encryption in transit
- **Secure transfer required** (`--https-only true`, the default) rejects HTTP and unencrypted SMB.
- **Minimum TLS 1.2** is enforced platform-wide since Feb 2026.
- **SMB 3.x encryption** is required unless you're in the same region and secure transfer is disabled. NFS shares need secure transfer **disabled**.

```bash
# CMK with user-assigned identity + auto-rotation (no key version)
az storage account update -n stcontosoprod01 -g rg-storage \
  --identity-type UserAssigned --user-identity-id $UAMI_ID \
  --encryption-key-source Microsoft.Keyvault \
  --encryption-key-vault https://kv-prod.vault.azure.net \
  --encryption-key-name sa-cmk \
  --key-vault-user-identity-id $UAMI_ID

# Infrastructure encryption + account-scoped keys for queue/table (creation only)
az storage account create -n stsecure01 -g rg-storage -l westeurope --sku Standard_LRS \
  --require-infrastructure-encryption true --encryption-key-type-for-queue Account --encryption-key-type-for-table Account

# Encryption scope + container default
az storage account encryption-scope create --account-name stcontosoprod01 -g rg-storage -n tenantA --key-source Microsoft.Storage
az storage container create --account-name stcontosoprod01 -n tenanta-data \
  --default-encryption-scope tenantA --prevent-encryption-scope-override true --auth-mode login
```
```powershell
Set-AzStorageAccount -ResourceGroupName rg-storage -AccountName stcontosoprod01 `
  -KeyvaultEncryption -KeyVaultUri https://kv-prod.vault.azure.net -KeyName sa-cmk `
  -IdentityType UserAssigned -UserAssignedIdentityId $uamiId -KeyVaultUserAssignedIdentityId $uamiId
New-AzStorageEncryptionScope -ResourceGroupName rg-storage -StorageAccountName stcontosoprod01 -EncryptionScopeName tenantA -StorageEncryption
```

### ⚠️ Exam traps
- **"Configure CMK, but the Key Vault option is greyed out or errors"**:
  - Key Vault **purge protection** isn't enabled.
  - Or the account has **no managed identity**.
  - Or the identity lacks the **Crypto Service Encryption User** role.
- **"Enable infrastructure encryption on an existing account"** → **not possible**. Create a new account.
- **"Encrypt each customer's blobs with a different key in the same account"** → **encryption scopes**.
- **"Disable encryption to improve performance"** → not possible. SSE is always on.
- **"Key Vault in a different region from the storage account"** → supported. A different **tenant** needs the cross-tenant CMK setup.

---

## 10. Governance Quick-Hits (Azure Policy for Storage)

| Built-in policy (display-name idea) | Effect |
|---|---|
| Storage accounts should disable public network access | Audit / Deny |
| Storage accounts should prevent shared key access | Audit / Deny |
| Storage account public access should be disallowed | Audit / Deny |
| Storage accounts should have the specified minimum TLS version | Audit / Deny |
| Storage accounts should use private link | AuditIfNotExists |
| Storage accounts should restrict network access using virtual network rules | Audit / Deny |
| Configure storage accounts to disable public network access | Modify |

```bash
# Find non-compliant accounts quickly with Resource Graph
az graph query -q "resources | where type =~ 'microsoft.storage/storageaccounts' \
 | project name, resourceGroup, kind, sku=sku.name, tls=properties.minimumTlsVersion, \
   publicBlob=properties.allowBlobPublicAccess, sharedKey=properties.allowSharedKeyAccess, \
   netDefault=properties.networkAcls.defaultAction"
```

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Storage docs – Storage account overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview)
- [Azure Storage docs – Data redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Azure Storage docs – Change how a storage account is replicated](https://learn.microsoft.com/en-us/azure/storage/common/redundancy-migration)
- [Azure Storage docs – Disaster recovery planning and failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance)
- [Azure Storage docs – How customer-managed planned failover works](https://learn.microsoft.com/en-us/azure/storage/common/storage-failover-customer-managed-planned)
- [Azure Updates (via mc.merill.net) – AZ522086: GA Planned Failover for Azure Storage](https://mc.merill.net/message/AZ522086)
- [Azure Storage docs – GPv1 account migration overview](https://learn.microsoft.com/en-us/azure/storage/common/general-purpose-version-1-account-migration-overview)
- [Azure Updates (via mc.merill.net) – AZ496964: Retirement of GPv1 and legacy blob storage accounts](https://mc.merill.net/message/AZ496964)
- [Tech Community – Azure Storage TLS 1.0 and 1.1 retirement](https://techcommunity.microsoft.com/blog/azurepaasblog/azure-storage---tls-1-0-and-1-1-retirement/4281140)
- [The Register – Microsoft retires TLS 1.0 and 1.1 (Feb 2026)](https://www.theregister.com/2026/02/03/microsoft_tls_deprecations/)
- [Azure Storage docs – Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security)
- [Azure Storage docs – Use private endpoints for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints)
- [Azure Storage docs – Authorize access to data in Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/authorize-data-access)
- [Azure Storage docs – Prevent Shared Key authorization](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent)
- [Azure Storage docs – Manage storage account access keys](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage)
- [Azure Storage docs – Grant limited access with SAS](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Azure Storage docs – Configure a SAS expiration policy](https://learn.microsoft.com/en-us/azure/storage/common/sas-expiration-policy)
- [Azure PowerShell PR #27908 – SasExpirationAction](https://github.com/Azure/azure-powershell/pull/27908)
- [Azure Storage docs – Create a user delegation SAS with Azure CLI](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-user-delegation-sas-create-cli)
- [Storage REST API – Define a stored access policy](https://learn.microsoft.com/en-us/rest/api/storageservices/define-stored-access-policy)
- [Tech Community – Working with stored access policies to control SAS](https://techcommunity.microsoft.com/blog/azurepaasblog/working-with-stored-access-policy-to-control-sas/3744484)
- [Azure Files docs – Identity-based authentication overview](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview)
- [Azure Files docs – Enable Microsoft Entra Kerberos for hybrid identities](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable)
- [Azure Blog – Azure Files Entra-only identities](https://azure.microsoft.com/en-us/blog/azure-files-entra-only-identities-advancing-cloud-native-identity-and-security/)
- [Azure Files docs – Troubleshoot SMB file shares](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/files/connectivity/files-troubleshoot-smb-connectivity)
- [Azure Storage docs – Customer-managed keys for account encryption](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)
- [Azure Storage docs – Encryption scopes for Blob storage](https://learn.microsoft.com/en-us/azure/storage/blobs/encryption-scope-overview)
- [Azure Storage docs – Infrastructure encryption](https://learn.microsoft.com/en-us/azure/storage/common/infrastructure-encryption-enable)
