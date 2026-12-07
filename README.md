# AZ-104 Knowledge Base — Microsoft Azure Administrator

A technical study base for **Exam AZ-104**. It's built on the official **Skills Measured (as of April 17, 2026)** outline and focuses on architecture rules, exam traps, Azure CLI / Az PowerShell commands and troubleshooting.

> **Quick start:**
> 1. Read the [Exam Traps Cheatsheet](exam-traps-cheatsheet.md) first, to see what the exam actually tests.
> 2. Then go deep on each domain, ordered by weight.
> 3. Re-read the cheatsheet the day before the exam.

---

## 1. Domain Map

| # | Domain (official name) | Weight | Files | Lines |
|---|---|---|---|---|
| 1 | **Manage Azure identities and governance** | **20–25%** | [entra-id-hybrid-sync.md](01-identity-governance/entra-id-hybrid-sync.md) · [rbac-policies.md](01-identity-governance/rbac-policies.md) · [subscriptions-tags-costs.md](01-identity-governance/subscriptions-tags-costs.md) | ~1,050 |
| 2 | **Implement and manage storage** | **15–20%** | [storage-config-security.md](02-storage-accounts/storage-config-security.md) · [lifecycle-migration.md](02-storage-accounts/lifecycle-migration.md) | ~1,150 |
| 3 | **Deploy and manage Azure compute resources** | **20–25%** | [vm-management-availability.md](03-compute-virtual-machines/vm-management-availability.md) · [app-service-containers.md](03-compute-virtual-machines/app-service-containers.md) · [arm-bicep-automation.md](03-compute-virtual-machines/arm-bicep-automation.md) | ~1,320 |
| 4 | **Implement and manage virtual networking** | **15–20%** | [vnet-peering-routing.md](04-virtual-networking/vnet-peering-routing.md) · [load-balancing-dns.md](04-virtual-networking/load-balancing-dns.md) · [private-endpoints-vs-service-endpoints.md](04-virtual-networking/private-endpoints-vs-service-endpoints.md) | ~1,010 |
| 5 | **Monitor and maintain Azure resources** | **10–15%** | [log-analytics-kql.md](05-monitoring-backup/log-analytics-kql.md) · [azure-backup-recovery.md](05-monitoring-backup/azure-backup-recovery.md) | ~940 |
| — | **Cross-domain review** | — | [exam-traps-cheatsheet.md](exam-traps-cheatsheet.md) | — |

**Suggested study order (by weight and dependency):**
1. Identity & Governance. RBAC, Policy and scopes appear in every other domain.
2. Compute.
3. Networking. Storage network access and private endpoints depend on it.
4. Storage.
5. Monitor & Backup.

---

## 2. Detailed Index

### 01 — Identity & Governance (20–25%)
- **[entra-id-hybrid-sync.md](01-identity-governance/entra-id-hybrid-sync.md)**
  - [Tooling note (Graph PowerShell)](01-identity-governance/entra-id-hybrid-sync.md#0-tooling-note-powershell-has-changed)
  - [Users](01-identity-governance/entra-id-hybrid-sync.md#1-users)
  - [Groups](01-identity-governance/entra-id-hybrid-sync.md#2-groups)
  - [Licenses](01-identity-governance/entra-id-hybrid-sync.md#3-licenses)
  - [External users (B2B)](01-identity-governance/entra-id-hybrid-sync.md#4-external-users-b2b-collaboration)
  - [SSPR](01-identity-governance/entra-id-hybrid-sync.md#5-self-service-password-reset-sspr)
  - 🔶 [Connect Sync vs Cloud Sync](01-identity-governance/entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync)
  - 🔶 [Entra roles, PIM, Conditional Access](01-identity-governance/entra-id-hybrid-sync.md#7--entra-roles-vs-azure-rbac-pim-and-conditional-access-scenario-context)
- **[rbac-policies.md](01-identity-governance/rbac-policies.md)**
  - [Hierarchy](01-identity-governance/rbac-policies.md#1-the-governance-hierarchy)
  - [Azure RBAC](01-identity-governance/rbac-policies.md#2-azure-rbac)
  - [Azure Policy](01-identity-governance/rbac-policies.md#3-azure-policy)
  - [Resource locks](01-identity-governance/rbac-policies.md#4-resource-locks)
  - [Management groups](01-identity-governance/rbac-policies.md#5-management-groups)
- **[subscriptions-tags-costs.md](01-identity-governance/subscriptions-tags-costs.md)**
  - [Resource groups](01-identity-governance/subscriptions-tags-costs.md#1-resource-groups)
  - [Subscriptions](01-identity-governance/subscriptions-tags-costs.md#2-subscriptions)
  - [Tags](01-identity-governance/subscriptions-tags-costs.md#3-tags)
  - [Budgets, cost alerts, Advisor](01-identity-governance/subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor)

### 02 — Storage (15–20%)
- **[storage-config-security.md](02-storage-accounts/storage-config-security.md)**
  - [Account types](02-storage-accounts/storage-config-security.md#1-storage-account-types)
  - [Redundancy & failover](02-storage-accounts/storage-config-security.md#2-redundancy)
  - [Firewall / VNet rules / PE](02-storage-accounts/storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints)
  - [Authorization overview](02-storage-accounts/storage-config-security.md#4-authorization-methods-overview)
  - [Access keys](02-storage-accounts/storage-config-security.md#5-access-keys)
  - [SAS](02-storage-accounts/storage-config-security.md#6-shared-access-signatures-sas)
  - [Stored access policies](02-storage-accounts/storage-config-security.md#7-stored-access-policies)
  - [Identity-based access for Azure Files](02-storage-accounts/storage-config-security.md#8-identity-based-access-for-azure-files-smb)
  - [Encryption](02-storage-accounts/storage-config-security.md#9-encryption)
- **[lifecycle-migration.md](02-storage-accounts/lifecycle-migration.md)**
  - [Containers & blob types](02-storage-accounts/lifecycle-migration.md#1-blob-containers--blob-types)
  - [Access tiers](02-storage-accounts/lifecycle-migration.md#2-access-tiers)
  - [Soft delete / versioning / PITR](02-storage-accounts/lifecycle-migration.md#3-blob-data-protection)
  - [Object replication](02-storage-accounts/lifecycle-migration.md#4-object-replication-or)
  - [Lifecycle management](02-storage-accounts/lifecycle-migration.md#5-blob-lifecycle-management)
  - [Azure Files](02-storage-accounts/lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete)
  - [AzCopy & Storage Explorer](02-storage-accounts/lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options)

### 03 — Compute (20–25%)
- **[vm-management-availability.md](03-compute-virtual-machines/vm-management-availability.md)**
  - [Creation](03-compute-virtual-machines/vm-management-availability.md#1-vm-creation-essentials)
  - [Resize](03-compute-virtual-machines/vm-management-availability.md#2-managing-vm-sizes-resize)
  - [Disks](03-compute-virtual-machines/vm-management-availability.md#3-managing-vm-disks)
  - [Encryption matrix](03-compute-virtual-machines/vm-management-availability.md#4-disk-encryption-options-matrix)
  - [Availability sets vs zones](03-compute-virtual-machines/vm-management-availability.md#5-availability-sets-vs-availability-zones)
  - [VMSS](03-compute-virtual-machines/vm-management-availability.md#6-virtual-machine-scale-sets-vmss)
  - [Move](03-compute-virtual-machines/vm-management-availability.md#7-move-a-vm-rg--subscription--region)
  - [Extensions](03-compute-virtual-machines/vm-management-availability.md#8-vm-extensions--operations)
- **[app-service-containers.md](03-compute-virtual-machines/app-service-containers.md)**
  - [Decision matrix](03-compute-virtual-machines/app-service-containers.md#1-compute-decision-matrix-containers-and-paas)
  - [ACR](03-compute-virtual-machines/app-service-containers.md#2-azure-container-registry-acr)
  - [ACI](03-compute-virtual-machines/app-service-containers.md#3-azure-container-instances-aci)
  - [Container Apps](03-compute-virtual-machines/app-service-containers.md#4-azure-container-apps-aca)
  - [App Service plans](03-compute-virtual-machines/app-service-containers.md#5-app-service-plans)
  - [Domains & TLS](03-compute-virtual-machines/app-service-containers.md#6-custom-domains-certificates--tls)
  - [Backup](03-compute-virtual-machines/app-service-containers.md#7-backup--restore)
  - [Networking](03-compute-virtual-machines/app-service-containers.md#8-networking-settings)
  - [Slots](03-compute-virtual-machines/app-service-containers.md#9-deployment-slots)
- **[arm-bicep-automation.md](03-compute-virtual-machines/arm-bicep-automation.md)**
  - [ARM anatomy](03-compute-virtual-machines/arm-bicep-automation.md#1-arm-json-template-anatomy)
  - [Bicep](03-compute-virtual-machines/arm-bicep-automation.md#2-bicep-the-same-template-readable)
  - [Scopes & modes](03-compute-virtual-machines/arm-bicep-automation.md#3-deploying-scopes-commands-modes)
  - [Modifying templates](03-compute-virtual-machines/arm-bicep-automation.md#4-modifying-existing-templates-exam-patterns)
  - [Export & convert](03-compute-virtual-machines/arm-bicep-automation.md#5-export--convert)

### 04 — Virtual Networking (15–20%)
- **[vnet-peering-routing.md](04-virtual-networking/vnet-peering-routing.md)**
  - [VNets & subnets](04-virtual-networking/vnet-peering-routing.md#1-virtual-network--subnet-fundamentals)
  - [Public IPs](04-virtual-networking/vnet-peering-routing.md#2-public-ip-addresses)
  - [Peering](04-virtual-networking/vnet-peering-routing.md#3-vnet-peering)
  - [Routing / UDR](04-virtual-networking/vnet-peering-routing.md#4-routing-system-routes-udrs-bgp)
  - [NSG & ASG](04-virtual-networking/vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg)
  - [Bastion](04-virtual-networking/vnet-peering-routing.md#6-azure-bastion)
  - [Network Watcher](04-virtual-networking/vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher)
- **[load-balancing-dns.md](04-virtual-networking/load-balancing-dns.md)**
  - [Decision matrix](04-virtual-networking/load-balancing-dns.md#1-decision-matrix-which-traffic-service)
  - [Load Balancer](04-virtual-networking/load-balancing-dns.md#2-azure-load-balancer)
  - [Application Gateway](04-virtual-networking/load-balancing-dns.md#3-application-gateway)
  - [Azure Firewall](04-virtual-networking/load-balancing-dns.md#4-azure-firewall-security-often-compared-with-lbagw)
  - [Global services](04-virtual-networking/load-balancing-dns.md#5-global-services-quick-reference)
  - [Azure DNS](04-virtual-networking/load-balancing-dns.md#6-azure-dns-public-zones)
  - [Private DNS](04-virtual-networking/load-balancing-dns.md#7-private-dns-zones--name-resolution-inside-vnets)
- **[private-endpoints-vs-service-endpoints.md](04-virtual-networking/private-endpoints-vs-service-endpoints.md)**
  - [Comparison](04-virtual-networking/private-endpoints-vs-service-endpoints.md#1-head-to-head-comparison)
  - [Service endpoints](04-virtual-networking/private-endpoints-vs-service-endpoints.md#2-service-endpoints)
  - [Private endpoints](04-virtual-networking/private-endpoints-vs-service-endpoints.md#3-private-endpoints)
  - [DNS](04-virtual-networking/private-endpoints-vs-service-endpoints.md#4-dns-where-private-endpoints-actually-break)
  - [Private Link Service](04-virtual-networking/private-endpoints-vs-service-endpoints.md#5-private-link-service-provider-side)
  - [Traps](04-virtual-networking/private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps)

### 05 — Monitor & Maintain (10–15%)
- **[log-analytics-kql.md](05-monitoring-backup/log-analytics-kql.md)**
  - [Data platform & metrics](05-monitoring-backup/log-analytics-kql.md#1-azure-monitor-data-platform)
  - [Diagnostic settings & DCRs](05-monitoring-backup/log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules)
  - [Workspace design](05-monitoring-backup/log-analytics-kql.md#3-log-analytics-workspace-design)
  - [KQL](05-monitoring-backup/log-analytics-kql.md#4-kql-query--analyze-logs)
  - [Alerts / action groups / APRs](05-monitoring-backup/log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules)
  - [Insights](05-monitoring-backup/log-analytics-kql.md#6-azure-monitor-insights-vms-storage-networks)
  - [Network Watcher & Connection Monitor](05-monitoring-backup/log-analytics-kql.md#7-network-watcher--connection-monitor)
- **[azure-backup-recovery.md](05-monitoring-backup/azure-backup-recovery.md)**
  - [Backup vs DR](05-monitoring-backup/azure-backup-recovery.md#1-backup-vs-disaster-recovery)
  - [RSV vs Backup vault](05-monitoring-backup/azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault)
  - [Vault security](05-monitoring-backup/azure-backup-recovery.md#3-vault-security-ransomware-resilience)
  - [Policies](05-monitoring-backup/azure-backup-recovery.md#4-backup-policies)
  - [Backup & restore](05-monitoring-backup/azure-backup-recovery.md#5-backup-operations-azure-vms)
  - [Reports & alerts](05-monitoring-backup/azure-backup-recovery.md#6-backup-monitoring-alerts--reports)
  - [Site Recovery](05-monitoring-backup/azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure)

### Cross-topic map (where a topic lives when it spans domains)

| Topic | Primary file | Also covered in |
|---|---|---|
| Storage firewall & private endpoints | [storage-config-security.md §3](02-storage-accounts/storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints) | [private-endpoints-vs-service-endpoints.md](04-virtual-networking/private-endpoints-vs-service-endpoints.md) |
| Data-plane RBAC (Storage Blob Data *, SMB roles) | [storage-config-security.md §4](02-storage-accounts/storage-config-security.md#4-authorization-methods-overview) | [rbac-policies.md §2](01-identity-governance/rbac-policies.md#2-azure-rbac) |
| Network Watcher | [log-analytics-kql.md §7](05-monitoring-backup/log-analytics-kql.md#7-network-watcher--connection-monitor) | [vnet-peering-routing.md §7](04-virtual-networking/vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher) |
| Moving resources (RG / subscription / region) | [vm-management-availability.md §7](03-compute-virtual-machines/vm-management-availability.md#7-move-a-vm-rg--subscription--region) | [subscriptions-tags-costs.md](01-identity-governance/subscriptions-tags-costs.md) |
| Disk encryption vs storage encryption | [vm-management-availability.md §4](03-compute-virtual-machines/vm-management-availability.md#4-disk-encryption-options-matrix) | [storage-config-security.md §9](02-storage-accounts/storage-config-security.md#9-encryption) |
| Azure Files protection (snapshots, soft delete, Backup) | [lifecycle-migration.md §6](02-storage-accounts/lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete) | [azure-backup-recovery.md §4](05-monitoring-backup/azure-backup-recovery.md#4-backup-policies) |
| Budgets → action groups | [subscriptions-tags-costs.md §4](01-identity-governance/subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor) | [log-analytics-kql.md §5](05-monitoring-backup/log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |

---

## 3. Conventions Used in Every File

| Marker | Meaning |
|---|---|
| `> **Exam domain:** …` | The header that names the official domain, its weight and the skills covered |
| **⚠️ Exam traps** | Typical wrong answers and distractors, written as *"scenario" → answer* |
| 🔶 | **Scenario context**: not listed verbatim in the current Skills Measured, but used in question stems or real operations (e.g., PIM, Conditional Access, Azure File Sync, smart tier) |
| ⭐ | An explicitly named exam skill that deserves extra attention |
| `bash` blocks | **Azure CLI** (`az …`) |
| `powershell` blocks | **Az PowerShell** (`*-Az*`). For Entra, it's **Microsoft Graph PowerShell** (`*-Mg*`) |
| `kusto` blocks | **KQL** queries for Log Analytics |
| `## Sources` | Every file ends with its English references (product docs, Architecture Center, GitHub, Tech Community, Azure Updates) |

---

## 4. Date-Sensitive Facts (retirements & recent changes)

Azure changes faster than question banks. If an answer option relies on one of these retired features, it's usually a **distractor**, while newer question pools may test the replacement.

| Change | Date | Replacement / impact | File |
|---|---|---|---|
| AzureAD / MSOnline PowerShell modules | Retired | **Microsoft Graph PowerShell** | [entra-id-hybrid-sync.md](01-identity-governance/entra-id-hybrid-sync.md#0-tooling-note-powershell-has-changed) |
| Classic subscription administrators | Retired 2024 | Azure RBAC | [rbac-policies.md](01-identity-governance/rbac-policies.md#2-azure-rbac) |
| Legacy MFA/SSPR policies → Authentication methods policy | 30 Sep 2025 | Manage methods in the **Authentication methods policy** | [entra-id-hybrid-sync.md](01-identity-governance/entra-id-hybrid-sync.md#5-self-service-password-reset-sspr) |
| Log Analytics agent (MMA/OMS) | Retired 31 Aug 2024 | **Azure Monitor Agent + DCR** | [log-analytics-kql.md](05-monitoring-backup/log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| Basic public IP & Basic Load Balancer | Retired 30 Sep 2025 | **Standard** SKU | [vnet-peering-routing.md](04-virtual-networking/vnet-peering-routing.md#2-public-ip-addresses) |
| NSG flow logs | No new ones since 30 Jun 2025, retire 30 Sep 2027 | **VNet flow logs** | [vnet-peering-routing.md](04-virtual-networking/vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher) |
| Azure Storage TLS 1.0/1.1 | Retired 3 Feb 2026 | **TLS 1.2 minimum** | [storage-config-security.md](02-storage-accounts/storage-config-security.md#1-storage-account-types) |
| Azure Diagnostics extension (WAD/LAD) | Announced for 31 Mar 2026 | **AMA** | [log-analytics-kql.md](05-monitoring-backup/log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| Default outbound access (new VNets → private subnets) | 31 Mar 2026 | **NAT Gateway** / explicit outbound | [vnet-peering-routing.md](04-virtual-networking/vnet-peering-routing.md#2-public-ip-addresses) |
| Application Gateway v1 | Retired 28 Apr 2026 | **Standard_v2 / WAF_v2** | [load-balancing-dns.md](04-virtual-networking/load-balancing-dns.md#3-application-gateway) |
| GPv1 & legacy BlobStorage accounts | Retired 13 Oct 2026 | **GPv2** (auto-migrated) | [storage-config-security.md](02-storage-accounts/storage-config-security.md#1-storage-account-types) |
| Backup center | Replaced | **Business Continuity Center → Resiliency in Azure** | [azure-backup-recovery.md](05-monitoring-backup/azure-backup-recovery.md#6-backup-monitoring-alerts--reports) |
| VM Insights Map + Dependency agent | Retire 30 Jun 2028 | AMA-based VM Insights (perf). Map is deprecated | [log-analytics-kql.md](05-monitoring-backup/log-analytics-kql.md#6-azure-monitor-insights-vms-storage-networks) |
| Azure Disk Encryption (ADE) | Retires 15 Sep 2028 | **Encryption at host** | [vm-management-availability.md](03-compute-virtual-machines/vm-management-availability.md#4-disk-encryption-options-matrix) |
| Storage customer-managed **planned** failover | GA Nov 2025 | No data loss, keeps geo-redundancy | [storage-config-security.md](02-storage-accounts/storage-config-security.md#2-redundancy) |
| Blob **smart tier** | GA Apr 2026 | Automatic Hot/Cool/Cold tiering (zonal accounts) | [lifecycle-migration.md](02-storage-accounts/lifecycle-migration.md#2-access-tiers) |

> **Facts with conflicting sources:** these are flagged inline in each file. Examples are the Entra Connect Sync minimum-version dates, SSPR registration enforcement dates, Trusted Launch + Standard backup policy, and cross-subscription VM backup. Check the linked official page before relying on them.

---

## 5. How to Study with This Base

1. **Per domain:** read the file, then **re-type the CLI/PowerShell snippets in a sandbox subscription**. The exam has fill-in-the-command and drag-and-drop questions.
2. **After each domain:** cover the answers in the [cheatsheet](exam-traps-cheatsheet.md) section for that domain and answer each scenario aloud.
3. **Labs that pay off most:**
   - Peering + UDR + NVA.
   - Storage firewall + private endpoint + DNS.
   - RBAC custom role + Policy remediation.
   - VMSS autoscale.
   - Deployment slots.
   - Backup → restore disks → file-level recovery.
   - ASR test failover.
   - A KQL query + log alert + alert processing rule.
4. **Final week:** go through the [Date-Sensitive Facts](#4-date-sensitive-facts-retirements--recent-changes) table and the whole cheatsheet, then check the official study guide's **change log** for outline updates.

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Microsoft – AZ-104 certification page](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/)
- [Azure Updates](https://azure.microsoft.com/en-us/updates/) and [Message Center mirror (mc.merill.net)](https://mc.merill.net/) — retirement and GA announcements
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- Per-topic references are listed in the `## Sources` section of each domain file.
