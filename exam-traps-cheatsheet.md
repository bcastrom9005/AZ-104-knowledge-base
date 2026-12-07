# AZ-104 Exam Traps Cheatsheet

> **Purpose:** a final-review sheet with the highest-yield traps from all five domains, in *scenario → answer* form. Each row links to the section that explains the reasoning and commands.
> **How to use it:** cover the **Answer** column and answer aloud. Any row you miss means re-reading the linked section.
> **Outline:** skills measured as of April 17, 2026. See the [README](README.md) for the full index and the date-sensitive facts table.

---

## 1. Identity & Governance (20–25%)

### Entra ID: users, groups, licenses, B2B, SSPR

| Scenario | Answer | Ref |
|---|---|---|
| Dynamic membership for **devices** in an M365 group | **Impossible**. Use a **security** group with a device rule | [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups) |
| Mix users and devices in one dynamic group | **Impossible** | [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups) |
| Manually add a user to a dynamic group | **Impossible**. Fix the user's attribute | [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups) |
| Make an **existing** group assignable to Entra roles | **Create a new group** (`isAssignableToRole` is set only at creation) | [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups) |
| Minimum license for dynamic groups / SSPR writeback / group-based licensing | **Entra ID P1** | [Licenses](01-identity-governance/01-entra-id-hybrid-sync.md#3-licenses) |
| Block guest invitations from `gmail.com`, allow partners | **Collaboration restrictions** (deny or allow list) | [B2B](01-identity-governance/01-entra-id-hybrid-sync.md#4-external-users-b2b-collaboration) |
| Only certain people may invite guests | Restrict inviting to admin roles + the **Guest Inviter** role | [B2B](01-identity-governance/01-entra-id-hybrid-sync.md#4-external-users-b2b-collaboration) |
| Guest needs access to an Azure RG | **Azure RBAC** on the guest object at RG scope | [B2B](01-identity-governance/01-entra-id-hybrid-sync.md#4-external-users-b2b-collaboration) |
| Partner users are prompted for MFA twice | Cross-tenant access → inbound **trust MFA** | [B2B](01-identity-governance/01-entra-id-hybrid-sync.md#4-external-users-b2b-collaboration) |
| SSPR for Finance only | SSPR scope **Selected** + a Finance group | [SSPR](01-identity-governance/01-entra-id-hybrid-sync.md#5-self-service-password-reset-sspr) |
| Admins use security questions for SSPR | **Not possible**. Admins have a fixed two-method policy | [SSPR](01-identity-governance/01-entra-id-hybrid-sync.md#5-self-service-password-reset-sspr) |
| Hybrid users reset their AD password from the cloud | **Password writeback** (P1) | [SSPR](01-identity-governance/01-entra-id-hybrid-sync.md#5-self-service-password-reset-sspr) |
| 🔶 Sign-in must work when on-premises AD is down / leaked-credential detection | **Password hash sync** | [Hybrid](01-identity-governance/01-entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync) |
| 🔶 Enforce on-premises logon hours at sign-in | **Pass-through authentication** | [Hybrid](01-identity-governance/01-entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync) |
| 🔶 Disconnected forests, minimal on-premises footprint | **Cloud Sync**. **Hybrid join of devices** needs **Connect Sync** | [Hybrid](01-identity-governance/01-entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync) |
| 🔶 New AD user not in Entra yet | Wait ≤30 min, or `Start-ADSyncSyncCycle -PolicyType Delta`. An OU filter change needs **Initial** | [Hybrid](01-identity-governance/01-entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync) |

### RBAC, Policy, locks, management groups

| Scenario | Answer | Ref |
|---|---|---|
| Let someone assign roles without being Owner | **User Access Administrator**, or **RBAC Administrator** with conditions (least privilege) | [RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac) |
| A Contributor can't create a role assignment | By design. Contributor lacks `roleAssignments/write` | [RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac) |
| `NotActions` excludes VM delete, but the user still deletes VMs | Another role grants it. **NotActions isn't a deny** | [RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac) |
| Owner of the storage account gets 403 reading blobs with Entra auth | Needs a **Storage Blob Data** role (data plane) | [Storage auth](02-storage-accounts/02storage-config-security.md#4-authorization-methods-overview) |
| Custom role with `DataActions` at management group scope | **Not supported** | [MGs](01-identity-governance/01-rbac-policies.md#5-management-groups) |
| Prevent creating resources in East US, even for Owners | **Azure Policy Deny** (RBAC can't restrict properties) | [Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy) |
| Allowed-locations policy assigned. What happens to existing VMs elsewhere? | **Nothing**. They're flagged **non-compliant** only | [Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy) |
| Apply a tag to **existing** resources | **Modify** policy + a **remediation task** | [Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy) |
| DINE/Modify policy doesn't fix existing resources | Run a **remediation task**. The assignment's **managed identity** needs RBAC | [Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy) |
| Test a Deny policy without blocking anyone | Enforcement mode **DoNotEnforce**, or **Audit** first | [Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy) |
| Exclude an RG temporarily with an end date | A policy **exemption** with `expiresOn` (exclusions don't expire) | [Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy) |
| Prevent deletion but allow changes | **CanNotDelete** lock | [Locks](01-identity-governance/01-rbac-policies.md#4-resource-locks) |
| ReadOnly lock on the RG and the admin can't start a VM | By design. ReadOnly blocks POST actions too (start, listKeys…) | [Locks](01-identity-governance/01-rbac-policies.md#4-resource-locks) |
| A Contributor wants to remove a lock | **Can't**. It needs Owner / User Access Administrator | [Locks](01-identity-governance/01-rbac-policies.md#4-resource-locks) |
| Lock a management group | **Not possible**. Use Policy **DenyAction** | [Locks](01-identity-governance/01-rbac-policies.md#4-resource-locks) |
| Policy for all current and future subscriptions | Assign at the **Tenant Root Group** | [MGs](01-identity-governance/01-rbac-policies.md#5-management-groups) |
| A Global Admin can't see the root MG | **Elevate access** first | [MGs](01-identity-governance/01-rbac-policies.md#5-management-groups) |

### Subscriptions, RGs, tags, costs

| Scenario | Answer | Ref |
|---|---|---|
| VM in North Europe, RG metadata in West Europe | **Valid** | [RGs](01-identity-governance/01-subscriptions-tags-costs.md#1-resource-groups) |
| Rename a resource group | **Not possible**. Create a new one and move the resources | [RGs](01-identity-governance/01-subscriptions-tags-costs.md#1-resource-groups) |
| Move a subscription to another tenant. What breaks? | **Role assignments, custom roles, managed identities, Key Vault access** | [Subscriptions](01-identity-governance/01-subscriptions-tags-costs.md#2-subscriptions) |
| `MissingSubscriptionRegistration` | **Register the resource provider** | [Subscriptions](01-identity-governance/01-subscriptions-tags-costs.md#2-subscriptions) |
| Tags on the RG don't show on resources in cost analysis | Tags **aren't inherited**. Use Policy Modify or Cost Management tag inheritance | [Tags](01-identity-governance/01-subscriptions-tags-costs.md#3-tags) |
| Adding one tag wiped the others | A **Replace** operation was used. Use **Merge** | [Tags](01-identity-governance/01-subscriptions-tags-costs.md#3-tags) |
| Tag resources without modifying them | **Tag Contributor** | [Tags](01-identity-governance/01-subscriptions-tags-costs.md#3-tags) |
| Budget hit 100% and resources still run | Budgets **only alert**. Use an action group with a runbook, Logic App or Function to act | [Costs](01-identity-governance/01-subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor) |
| Warn **before** the money is spent | **Forecasted** budget threshold | [Costs](01-identity-governance/01-subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor) |
| View costs + create budgets, least privilege | **Cost Management Contributor** (Reader to view only) | [Costs](01-identity-governance/01-subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor) |

---

## 2. Storage (15–20%)

| Scenario | Answer | Ref |
|---|---|---|
| NFS file shares | **Premium FileStorage** (SSD). NFS on blob needs **HNS** | [Types](02-storage-accounts/02storage-config-security.md#1-storage-account-types) |
| Change Standard → Premium, or enable infrastructure encryption later | **New account** + copy (AzCopy) | [Types](02-storage-accounts/02storage-config-security.md#1-storage-account-types) |
| Survive a zone outage, keep data in one region | **ZRS** | [Redundancy](02-storage-accounts/02storage-config-security.md#2-redundancy) |
| Read the secondary without failover | **RA-GRS / RA-GZRS** | [Redundancy](02-storage-accounts/02storage-config-security.md#2-redundancy) |
| Redundancy after an **unplanned** failover | **LRS** in the new primary. Reconfigure GRS. **Planned** failover keeps geo | [Redundancy](02-storage-accounts/02storage-config-security.md#2-redundancy) |
| Archive tier on a ZRS/GZRS account | **Not supported** (LRS, GRS, RA-GRS only) | [Tiers](02-storage-accounts/02-lifecycle-migration.md#2-access-tiers) |
| Add `10.0.0.0/16` to the storage firewall IP rules | **Invalid**. Public IPs only. Use **VNet rules** | [Network](02-storage-accounts/02storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints) |
| VM in the same region blocked despite an IP rule for its public IP | Same-region traffic uses private IPs. Use a **VNet rule / PE** | [Network](02-storage-accounts/02storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints) |
| Azure Backup / Site Recovery blocked by the storage firewall | Enable the **trusted Microsoft services** exception | [Network](02-storage-accounts/02storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints) |
| Revoke one partner's SAS only | Delete or modify its **stored access policy**. Without one, the only option is key rotation, which breaks everyone | [SAS](02-storage-accounts/02storage-config-security.md#6-shared-access-signatures-sas) |
| Entra-signed SAS valid for 30 days | **Impossible**. User delegation SAS max is **7 days** | [SAS](02-storage-accounts/02storage-config-security.md#6-shared-access-signatures-sas) |
| SAS works from home but not from the office | `sip` mismatch, the **firewall**, clock skew on `st`, or the key was rotated | [SAS](02-storage-accounts/02storage-config-security.md#6-shared-access-signatures-sas) |
| `allowSharedKeyAccess=false`. Which SAS still works? | **User delegation SAS** only | [Keys](02-storage-accounts/02storage-config-security.md#5-access-keys) |
| Stored access policies per container | **Max 5**. Not usable with account or user delegation SAS | [Policies](02-storage-accounts/02storage-config-security.md#7-stored-access-policies) |
| Owner on the account can't mount the share with identity | Needs a **Storage File Data SMB Share** role (data plane) | [Files auth](02-storage-accounts/02storage-config-security.md#8-identity-based-access-for-azure-files-smb) |
| Everyone gets read on all shares with minimal effort | **Default share-level permission** | [Files auth](02-storage-accounts/02storage-config-security.md#8-identity-based-access-for-azure-files-smb) |
| SMB mount fails from home or an ISP network | **TCP 445 blocked**. Use VPN/ER + PE, or File Sync | [Files auth](02-storage-accounts/02storage-config-security.md#8-identity-based-access-for-azure-files-smb) |
| CMK option fails | Key Vault **purge protection** off, no **managed identity**, or a missing **Crypto Service Encryption User** role | [Encryption](02-storage-accounts/02storage-config-security.md#9-encryption) |
| A different key per customer in one account | **Encryption scopes** | [Encryption](02-storage-accounts/02storage-config-security.md#9-encryption) |
| Anonymous users must **list** blobs | Container access level **Container**. **Blob** level gives read only | [Containers](02-storage-accounts/02-lifecycle-migration.md#1-blob-containers--blob-types) |
| Cold as the account default tier | **Not possible**. Hot or Cool only | [Tiers](02-storage-accounts/02-lifecycle-migration.md#2-access-tiers) |
| Archive data needed within 1 hour | **High-priority rehydration** (blob under 10 GB). Immediate access needs **Cold** | [Tiers](02-storage-accounts/02-lifecycle-migration.md#2-access-tiers) |
| Prerequisites for PITR | **Versioning + change feed + blob soft delete**. Restore days < soft-delete days | [Protection](02-storage-accounts/02-lifecycle-migration.md#3-blob-data-protection) |
| Protect against deletion of the **storage account** | **CanNotDelete lock**. Soft delete doesn't cover the account | [Protection](02-storage-accounts/02-lifecycle-migration.md#3-blob-data-protection) |
| Nobody (even admins) may modify data for 7 years | **Immutable storage**, locked time-based retention | [Protection](02-storage-accounts/02-lifecycle-migration.md#3-blob-data-protection) |
| Object replication prerequisites | **Versioning on both** + **change feed on the source**. No HNS | [OR](02-storage-accounts/02-lifecycle-migration.md#4-object-replication-or) |
| Replicate to a non-paired region, filtered by prefix | **Object replication** (not GRS) | [OR](02-storage-accounts/02-lifecycle-migration.md#4-object-replication-or) |
| Tier to Cool 30 days after **last access** | Enable **last access tracking** + `daysAfterLastAccessTimeGreaterThan` | [Lifecycle](02-storage-accounts/02-lifecycle-migration.md#5-blob-lifecycle-management) |
| Lifecycle rule did nothing after an hour | Expected. Allow **up to 24 h** | [Lifecycle](02-storage-accounts/02-lifecycle-migration.md#5-blob-lifecycle-management) |
| Users restore their own deleted files in Explorer | **Share snapshots** (Previous Versions) | [Files](02-storage-accounts/02-lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete) |
| AzCopy with the account key | **Not supported**. Use a **SAS** or **Entra** login | [AzCopy](02-storage-accounts/02-lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options) |
| AzCopy login works, upload returns 403 | Missing **Storage Blob Data Contributor** | [AzCopy](02-storage-accounts/02-lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options) |
| Mirror the destination, deleting extra files | `azcopy sync --delete-destination=true` | [AzCopy](02-storage-accounts/02-lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options) |
| 200 TB over a slow link within 2 weeks | **Data Box** | [AzCopy](02-storage-accounts/02-lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options) |

---

## 3. Compute (20–25%)

### VMs, disks, availability, VMSS

| Scenario | Answer | Ref |
|---|---|---|
| Desired size missing from the resize list | **Deallocate** the VM (all VMs, if it's in an availability set) | [Resize](03-compute-virtual-machines/03-vm-management-availability.md#2-managing-vm-sizes-resize) |
| Resize `D4s_v5` → `D4_v5` with Premium SSD | **Fails**. Non-`s` sizes don't support Premium storage | [Resize](03-compute-virtual-machines/03-vm-management-availability.md#2-managing-vm-sizes-resize) |
| Shrink a managed disk | **Not possible** | [Disks](03-compute-virtual-machines/03-vm-management-availability.md#3-managing-vm-disks) |
| Data on `D:` vanished after maintenance | It's the **temp disk** | [Disks](03-compute-virtual-machines/03-vm-management-availability.md#3-managing-vm-disks) |
| Premium SSD v2 / Ultra as the OS disk | **Not supported** | [Disks](03-compute-virtual-machines/03-vm-management-availability.md#3-managing-vm-disks) |
| Zone 1 VM attaching a zone 2 disk | **Not possible** (a ZRS disk works) | [Disks](03-compute-virtual-machines/03-vm-management-availability.md#3-managing-vm-disks) |
| Encrypt the temp disk and caches | **Encryption at host** (register the feature, deallocate the VM) | [Encryption](03-compute-virtual-machines/03-vm-management-availability.md#4-disk-encryption-options-matrix) |
| New design that mentions ADE | ADE **retires 15 Sep 2028**. Prefer **encryption at host** | [Encryption](03-compute-virtual-machines/03-vm-management-availability.md#4-disk-encryption-options-matrix) |
| Survive a datacenter failure | **Availability zones** (an availability set isn't enough) | [Availability](03-compute-virtual-machines/03-vm-management-availability.md#5-availability-sets-vs-availability-zones) |
| Planned maintenance → ? Rack or power failure → ? | **Update domains** → **fault domains** (max FD 3, UD 20) | [Availability](03-compute-virtual-machines/03-vm-management-availability.md#5-availability-sets-vs-availability-zones) |
| Add an existing VM to an availability set | **Recreate** the VM | [Availability](03-compute-virtual-machines/03-vm-management-availability.md#5-availability-sets-vs-availability-zones) |
| VMSS never scales in | **No scale-in rule** | [VMSS](03-compute-virtual-machines/03-vm-management-availability.md#6-virtual-machine-scale-sets-vmss) |
| VMSS stuck at N instances | **Max count**, or **vCPU quota** | [VMSS](03-compute-virtual-machines/03-vm-management-availability.md#6-virtual-machine-scale-sets-vmss) |
| Rolling upgrade won't start | No **health probe / Application Health extension** | [VMSS](03-compute-virtual-machines/03-vm-management-availability.md#6-virtual-machine-scale-sets-vmss) |
| Move a VM to another region | **Azure Resource Mover** (or ASR), not `Move-AzResource` | [Move](03-compute-virtual-machines/03-vm-management-availability.md#7-move-a-vm-rg--subscription--region) |
| Help desk lost access after a move | **Resource-scoped RBAC** doesn't move | [Move](03-compute-virtual-machines/03-vm-management-availability.md#7-move-a-vm-rg--subscription--region) |

### Containers & App Service

| Scenario | Answer | Ref |
|---|---|---|
| ACR geo-replication or private endpoint | **Premium** SKU | [ACR](03-compute-virtual-machines/03-app-service-containers.md#2-azure-container-registry-acr) |
| Build an image without Docker | **`az acr build`** (ACR Tasks) | [ACR](03-compute-virtual-machines/03-app-service-containers.md#2-azure-container-registry-acr) |
| Pipeline pushes, runtime pulls | **AcrPush** / **AcrPull**. Not the admin user | [ACR](03-compute-virtual-machines/03-app-service-containers.md#2-azure-container-registry-acr) |
| Windows multi-container group, or Azure Files on Windows ACI | **Not supported** (Linux only) | [ACI](03-compute-virtual-machines/03-app-service-containers.md#3-azure-container-instances-aci) |
| Batch container keeps restarting | Restart policy **OnFailure / Never** | [ACI](03-compute-virtual-machines/03-app-service-containers.md#3-azure-container-instances-aci) |
| Scale to zero when idle | **Container Apps** Consumption, min replicas 0 | [ACA](03-compute-virtual-machines/03-app-service-containers.md#4-azure-container-apps-aca) |
| 80/20 traffic split between versions | ACA **Multiple** revision mode + weights | [ACA](03-compute-virtual-machines/03-app-service-containers.md#4-azure-container-apps-aca) |
| Cheapest App Service tier with a custom domain + TLS | **Basic** | [Plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans) |
| Cheapest tier with **slots** or **autoscale** | **Standard** | [Plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans) |
| More than 30 instances or network isolation | **Isolated v2 (ASE v3)** | [Plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans) |
| Free managed certificate for `*.contoso.com` | **Not possible** (no wildcards) | [TLS](03-compute-virtual-machines/03-app-service-containers.md#6-custom-domains-certificates--tls) |
| Custom domain validation fails | Missing **`asuid` TXT** record | [TLS](03-compute-virtual-machines/03-app-service-containers.md#6-custom-domains-certificates--tls) |
| Web app → SQL private endpoint (outbound) | **VNet integration** + DNS | [Networking](03-compute-virtual-machines/03-app-service-containers.md#8-networking-settings) |
| Users reach the app privately (inbound) | **Private endpoint on the app** | [Networking](03-compute-virtual-machines/03-app-service-containers.md#8-networking-settings) |
| Static outbound IP for a partner allow-list | VNet integration + **NAT Gateway** | [Networking](03-compute-virtual-machines/03-app-service-containers.md#8-networking-settings) |
| After a swap, prod uses the staging DB | The connection string wasn't a **slot setting** | [Slots](03-compute-virtual-machines/03-app-service-containers.md#9-deployment-slots) |
| Fastest rollback | **Swap again** | [Slots](03-compute-virtual-machines/03-app-service-containers.md#9-deployment-slots) |

### ARM & Bicep

| Scenario | Answer | Ref |
|---|---|---|
| Template that creates a resource group | **Subscription-scope** deployment (`az deployment sub create --location`) | [Scopes](03-compute-virtual-machines/03-arm-bicep-automation.md#3-deploying-scopes-commands-modes) |
| Remove resources not in the template | **Complete** mode (or deployment stacks) | [Modes](03-compute-virtual-machines/03-arm-bicep-automation.md#3-deploying-scopes-commands-modes) |
| Preview changes | **What-if** | [Scopes](03-compute-virtual-machines/03-arm-bicep-automation.md#3-deploying-scopes-commands-modes) |
| VM deploys before its NIC exists | **`dependsOn`** (JSON) or a symbolic reference (Bicep) | [Modify](03-compute-virtual-machines/03-arm-bicep-automation.md#4-modifying-existing-templates-exam-patterns) |
| `copyIndex()` starts at | **0** (`copyIndex(1)` starts at 1) | [Modify](03-compute-virtual-machines/03-arm-bicep-automation.md#4-modifying-existing-templates-exam-patterns) |
| ARM JSON → Bicep / Bicep → JSON | `az bicep decompile` / `az bicep build` | [Export](03-compute-virtual-machines/03-arm-bicep-automation.md#5-export--convert) |
| Template used last week, with its parameters | **Deployment history**, not "Export template" | [Export](03-compute-virtual-machines/03-arm-bicep-automation.md#5-export--convert) |

---

## 4. Virtual Networking (15–20%)

| Scenario | Answer | Ref |
|---|---|---|
| Usable IPs in a /28 | **11** (Azure reserves 5) | [Subnets](04-virtual-networking/04-vnet-peering-routing.md#1-virtual-network--subnet-fundamentals) |
| Bastion subnet name | Exactly **`AzureBastionSubnet`** | [Subnets](04-virtual-networking/04-vnet-peering-routing.md#1-virtual-network--subnet-fundamentals) |
| Move a VM to another VNet | **Redeploy**. Changing the subnet within the same VNet is fine | [Subnets](04-virtual-networking/04-vnet-peering-routing.md#1-virtual-network--subnet-fundamentals) |
| New VM in a VNet created after 31 Mar 2026 has no Internet | **Private subnet** by default. Add a **NAT Gateway** or explicit outbound | [Public IPs](04-virtual-networking/04-vnet-peering-routing.md#2-public-ip-addresses) |
| VNet1↔VNet2↔VNet3: can VNet1 reach VNet3? | **No**. Peering is **non-transitive** (use hub NVA/Firewall + UDR, or direct peering) | [Peering](04-virtual-networking/04-vnet-peering-routing.md#3-vnet-peering) |
| Peer overlapping address spaces | **Not possible** | [Peering](04-virtual-networking/04-vnet-peering-routing.md#3-vnet-peering) |
| Peering stuck in `Initiated` | Create the **other side** | [Peering](04-virtual-networking/04-vnet-peering-routing.md#3-vnet-peering) |
| Spoke uses the hub's VPN gateway | Hub: **Allow gateway transit**. Spoke: **Use remote gateways** (no gateway of its own) | [Peering](04-virtual-networking/04-vnet-peering-routing.md#3-vnet-peering) |
| UDR to an NVA, traffic dropped | Enable **IP forwarding** on the NVA NIC | [Routing](04-virtual-networking/04-vnet-peering-routing.md#4-routing-system-routes-udrs-bgp) |
| UDR `/16` to the NVA is ignored | A more specific system or peering route (**longest prefix wins**) | [Routing](04-virtual-networking/04-vnet-peering-routing.md#4-routing-system-routes-udrs-bgp) |
| Subnet NSG allows 443, NIC NSG has no rule | **Blocked**. Both NSGs must allow | [NSG](04-virtual-networking/04-vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg) |
| Deny at priority 100, Allow at 200 | **Denied**. The lowest number wins | [NSG](04-virtual-networking/04-vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg) |
| Custom DenyAll breaks the load balancer | Allow the **`AzureLoadBalancer`** tag above it | [NSG](04-virtual-networking/04-vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg) |
| Standard internal LB backend VMs have no Internet | Add a **NAT Gateway** | [LB](04-virtual-networking/04-load-balancing-dns.md#2-azure-load-balancer) |
| Mix Basic public IP with Standard LB | **Not allowed** (Basic SKUs are retired) | [LB](04-virtual-networking/04-load-balancing-dns.md#2-azure-load-balancer) |
| LB backend VMs in different VNets | **Not supported** | [LB](04-virtual-networking/04-load-balancing-dns.md#2-azure-load-balancer) |
| Path-based routing + WAF, regional | **Application Gateway WAF_v2** | [AGW](04-virtual-networking/04-load-balancing-dns.md#3-application-gateway) |
| Global HTTP routing + WAF + caching | **Front Door** | [Global](04-virtual-networking/04-load-balancing-dns.md#5-global-services-quick-reference) |
| Peered VNet2 can't resolve the private zone | **Link the zone to VNet2 too** | [Private DNS](04-virtual-networking/04-load-balancing-dns.md#7-private-dns-zones--name-resolution-inside-vnets) |
| Autoregistration in a second zone | **Fails**. One registration zone per VNet | [Private DNS](04-virtual-networking/04-load-balancing-dns.md#7-private-dns-zones--name-resolution-inside-vnets) |
| On-premises resolves Azure private zones | **DNS Private Resolver inbound endpoint** + a conditional forwarder | [Private DNS](04-virtual-networking/04-load-balancing-dns.md#7-private-dns-zones--name-resolution-inside-vnets) |
| Private access to PaaS from on-premises | **Private endpoint** (a service endpoint doesn't work over VPN/ER) | [PE vs SE](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps) |
| Must not require DNS changes | **Service endpoint** | [PE vs SE](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps) |
| PEs for Blob + Files + Queue | **3** (one per sub-resource) | [PE vs SE](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps) |
| A PE must be in the resource's region | **False**. It must be in its **VNet's** region | [PE vs SE](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps) |
| After enabling a service endpoint, the public-IP allow rule stopped matching | Traffic now uses the **private source IP**. Add a **VNet rule** | [PE vs SE](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps) |

---

## 5. Monitor & Maintain (10–15%)

| Scenario | Answer | Ref |
|---|---|---|
| Keep platform metrics for 1 year | A **diagnostic setting** to a workspace or storage (metrics store = 93 days) | [Platform](05-monitoring-backup/05-log-analytics-kql.md#1-azure-monitor-data-platform) |
| Who stopped the VM? | **Activity log** (90 days. Export for more) | [Platform](05-monitoring-backup/05-log-analytics-kql.md#1-azure-monitor-data-platform) |
| Guest memory, Windows events, Syslog from many VMs | **AMA + DCR** (association or Policy). Not diagnostic settings | [DCR](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| On-premises servers into Log Analytics | **Azure Arc**, then AMA + DCR | [DCR](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| Blob logs to a workspace | Diagnostic setting on **`blobServices/default`** | [DCR](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| Archive resource logs in a storage account in another region | **Not allowed** (same region) | [DCR](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| A user sees only their VM's logs | **Resource-context** access mode | [Workspace](05-monitoring-backup/05-log-analytics-kql.md#3-log-analytics-workspace-design) |
| VMs without a heartbeat | `Heartbeat \| summarize max(TimeGenerated) by Computer \| where … < ago(15m)` | [KQL](05-monitoring-backup/05-log-analytics-kql.md#4-kql-query--analyze-logs) |
| `has` vs `contains` | `has` matches whole terms (fast). `contains` matches substrings (slow) | [KQL](05-monitoring-backup/05-log-analytics-kql.md#4-kql-query--analyze-logs) |
| Azure outage in your region → ? Your VM is unavailable → ? | **Service Health** alert → **Resource Health** alert | [Alerts](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |
| Silence notifications during maintenance | **Alert processing rule** (suppression + schedule) | [Alerts](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |
| Only 1 SMS for 10 alerts in 2 minutes | **SMS rate limit** (1 every 5 minutes per number) | [Alerts](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |
| One metric alert for VMs in 3 regions | Multi-resource metric alerts need the **same region**, so use 3 rules or a log alert | [Alerts](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |
| Alert on deviation from the normal pattern | **Dynamic thresholds** | [Alerts](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |
| Storage E2E latency ≫ server latency | A **client or network** problem | [Insights](05-monitoring-backup/05-log-analytics-kql.md#6-azure-monitor-insights-vms-storage-networks) |
| Does an NSG block RDP from IP X? → ? Where does traffic to X go? → ? | **IP flow verify** → **Next hop** | [Network Watcher](05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor) |
| **Continuously** monitor latency to on-premises with alerts | **Connection Monitor** | [Network Watcher](05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor) |
| Connection Monitor has no data from a VM | The **Network Watcher agent** extension is missing, or an NSG blocks the port | [Network Watcher](05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor) |
| Back up disks, blobs, PostgreSQL flexible or AKS → ? VMs, SQL in VM, Files or MARS → ? | **Backup vault** → **Recovery Services vault** | [Vaults](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault) |
| VM and vault in different regions | **Can't back up** | [Vaults](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault) |
| Change vault GRS → LRS after protecting items | **Not possible** | [Vaults](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault) |
| Restore in the paired region at any time | **Cross Region Restore** (GRS vault) | [Vaults](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault) |
| A compromised admin must not delete backups | **MUA + Resource Guard** + locked immutability / always-on soft delete | [Security](05-monitoring-backup/05-azure-backup-recovery.md#3-vault-security-ransomware-resilience) |
| Back up a VM every 4 hours | **Enhanced policy** (no way back to Standard) | [Policies](05-monitoring-backup/05-azure-backup-recovery.md#4-backup-policies) |
| 15-minute RPO for SQL on a VM | **SQL in Azure VM backup** (log backups) | [Policies](05-monitoring-backup/05-azure-backup-recovery.md#4-backup-policies) |
| VM backup fails after a lock was added | Lock on **`AzureBackupRG_*`** | [Policies](05-monitoring-backup/05-azure-backup-recovery.md#4-backup-policies) |
| Customize the restored VM (size, availability set, static IP) | **Restore disks** + the ARM template | [Restore](05-monitoring-backup/05-azure-backup-recovery.md#5-backup-operations-azure-vms) |
| Recover a few files from a VM backup | **File-level recovery** (iSCSI script, 12 h) | [Restore](05-monitoring-backup/05-azure-backup-recovery.md#5-backup-operations-azure-vms) |
| Lost MARS passphrase | **Data can't be restored** | [Restore](05-monitoring-backup/05-azure-backup-recovery.md#5-backup-operations-azure-vms) |
| Backup Reports empty | A vault **diagnostic setting** (resource-specific) to a workspace is missing, or wait 24 h | [Reports](05-monitoring-backup/05-azure-backup-recovery.md#6-backup-monitoring-alerts--reports) |
| Where is the ASR vault for West Europe → North Europe? | **North Europe** (target). Cache storage account in **West Europe** | [ASR](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure) |
| DR drill without impact | **Test failover** into an **isolated VNet**, then **cleanup** | [ASR](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure) |
| After failover, protect back to the source | **Commit** → **Re-protect** → failback | [ASR](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure) |
| Lowest RTO → ? Lowest RPO → ? | **Latest processed** → **Latest** | [ASR](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure) |
| Ordered multi-tier failover + DNS update | **Recovery plan** + **Automation runbook** | [ASR](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure) |

---

## 6. Numbers to Memorize

| Item | Value |
|---|---|
| Reserved IPs per subnet | **5** (/29 = 3 usable, /28 = 11) |
| Management group depth | **6** levels below the root |
| Tags per resource | **50** |
| Role assignments per subscription | **4,000** |
| Fault domains / update domains (availability set) | **3** (2 in some regions) / **20** |
| Activity log retention | **90 days** |
| Platform metrics retention | **93 days** |
| Log Analytics interactive retention | **30 days** default, up to 2 years. Total up to **12 years** |
| Stored access policies per container/share/queue/table | **5** |
| User delegation SAS max lifetime | **7 days** |
| Blob min retention: Cool / Cold / Archive | **30 / 90 / 180 days** |
| Archive rehydration: Standard / High | **≤15 h** / **<1 h** (<10 GB) |
| Blob/container/share soft delete | **1–365 days** (shares default **7**) |
| Share snapshots per share | **200** |
| Lifecycle rules per policy / policies per account | **100 / 1** |
| Storage account name | **3–24**, lowercase + digits, globally unique |
| Backup soft delete | **14 days** default (enhanced up to 180) |
| VM instant restore (Standard / Enhanced) | **1–5 / 1–30 days** |
| Recovery points per protected item | **9,999** |
| ASR recovery point retention | **up to 15 days** (default 1). Crash-consistent every **5 min** |
| Recovery plan groups | **7** |
| File-level recovery mount validity | **12 h** |
| SMS / voice rate limit | **1 every 5 min** per number. Email **100/h** per address |
| Alert processing rules per subscription | **1,000** |
| App Service: Standard / Premium v3 / Isolated max instances | **10 / 30 / 100** |

---

## 7. "Which Service?" Quick Picks

| Need | Pick |
|---|---|
| L4 TCP/UDP regional load balancing | **Load Balancer (Standard)** |
| L7 HTTP(S) regional, path-based routing, WAF | **Application Gateway v2** |
| Global HTTP(S), CDN, WAF | **Front Door** |
| Global DNS-based routing (any protocol) | **Traffic Manager** |
| Central L3–L7 egress filtering, FQDN rules, threat intel | **Azure Firewall** |
| Outbound Internet with a static IP for private subnets | **NAT Gateway** |
| Browser RDP/SSH without public IPs | **Azure Bastion** |
| Restore files from last week | **Azure Backup** |
| Run in another region within minutes after a disaster | **Azure Site Recovery** |
| Replicate selected blobs to any region | **Object replication** |
| Move a VM to another region | **Azure Resource Mover** |
| Run a container without orchestration (fast, per-second billing) | **ACI** |
| Serverless containers with autoscale and scale to zero | **Container Apps** |
| Enforce resource configuration | **Azure Policy** |
| Control who can do what | **Azure RBAC** |
| Prevent accidental deletion | **Resource lock (CanNotDelete)** |

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure subscription and service limits, quotas, and constraints](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Azure Architecture Center – Choose a load-balancing service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)
- [Azure Architecture Center – Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree)
- Every row links to the domain file section whose `## Sources` lists the specific product documentation, GitHub repositories and Tech Community / Azure Updates posts behind it.
