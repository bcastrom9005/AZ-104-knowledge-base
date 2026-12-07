# ☁️ AZ-104: Microsoft Azure Administrator Knowledge Base

A detailed, highly technical Markdown knowledge base for preparing for and passing the **Microsoft Azure Administrator (AZ-104)** certification exam.

Basic study guides only scratch the surface. This repository focuses on **real-world architectural edge cases**, **troubleshooting scenarios**, the details of **Azure CLI / Az PowerShell commands** and **common exam traps**. It follows the official **Skills Measured (as of April 17, 2026)** outline.

> **Quick start:**
> 1. Read the [Exam Traps Cheatsheet](exam-traps-cheatsheet.md) first, to see what the exam actually tests.
> 2. Then go deep on each domain, ordered by weight, and track each official skill, lab and practice score in the [Study Progress Tracker](study-progress.md).
> 3. Re-read the cheatsheet the day before the exam.

---

## 📂 Repository Structure

The content follows the official **Microsoft AZ-104 Exam Study Guide (Skills Measured)**, with one folder per exam domain:

```text
AZ-104-knowledge-base/
├── README.md                       # This file: index, domain map, date-sensitive facts
├── exam-traps-cheatsheet.md        # ~150 "scenario → answer" traps + numbers to memorize
├── study-progress.md               # Checklist: 82 official skills, labs, practice scores, weak topics
├── CLAUDE.MD                       # Authoring rules for AI assistants (scope, style, sources)
├── 01-identity-governance/         # Entra ID, Hybrid Sync, RBAC, Azure Policy, Subscriptions, Costs
│   ├── 01-entra-id-hybrid-sync.md
│   ├── 01-rbac-policies.md
│   └── 01-subscriptions-tags-costs.md
├── 02-storage-accounts/            # Redundancy, Network access, SAS, Encryption, Lifecycle, AzCopy
│   ├── 02storage-config-security.md
│   └── 02-lifecycle-migration.md
├── 03-compute-virtual-machines/    # VMs, Disks, Availability, VMSS, ACR/ACI/Container Apps, App Service, ARM/Bicep
│   ├── 03-vm-management-availability.md
│   ├── 03-app-service-containers.md
│   └── 03-arm-bicep-automation.md
├── 04-virtual-networking/          # VNets, Peering, UDRs, NSGs, Load Balancing, DNS, Private Endpoints
│   ├── 04-vnet-peering-routing.md
│   ├── 04-load-balancing-dns.md
│   └── 04-private-endpoints-vs-service-endpoints.md
└── 05-monitoring-backup/           # Azure Monitor, KQL, Alerts, Network Watcher, Backup, Site Recovery
    ├── 05-log-analytics-kql.md
    └── 05-azure-backup-recovery.md
```

---

## 🗺️ Domain Map

| # | Domain (official name) | Weight | Files | Lines |
|---|---|---|---|---|
| 1 | **Manage Azure identities and governance** | **20–25%** | [01-entra-id-hybrid-sync.md](01-identity-governance/01-entra-id-hybrid-sync.md) · [01-rbac-policies.md](01-identity-governance/01-rbac-policies.md) · [01-subscriptions-tags-costs.md](01-identity-governance/01-subscriptions-tags-costs.md) | ~1,050 |
| 2 | **Implement and manage storage** | **15–20%** | [02storage-config-security.md](02-storage-accounts/02storage-config-security.md) · [02-lifecycle-migration.md](02-storage-accounts/02-lifecycle-migration.md) | ~1,150 |
| 3 | **Deploy and manage Azure compute resources** | **20–25%** | [03-vm-management-availability.md](03-compute-virtual-machines/03-vm-management-availability.md) · [03-app-service-containers.md](03-compute-virtual-machines/03-app-service-containers.md) · [03-arm-bicep-automation.md](03-compute-virtual-machines/03-arm-bicep-automation.md) | ~1,320 |
| 4 | **Implement and manage virtual networking** | **15–20%** | [04-vnet-peering-routing.md](04-virtual-networking/04-vnet-peering-routing.md) · [04-load-balancing-dns.md](04-virtual-networking/04-load-balancing-dns.md) · [04-private-endpoints-vs-service-endpoints.md](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md) | ~1,010 |
| 5 | **Monitor and maintain Azure resources** | **10–15%** | [05-log-analytics-kql.md](05-monitoring-backup/05-log-analytics-kql.md) · [05-azure-backup-recovery.md](05-monitoring-backup/05-azure-backup-recovery.md) | ~940 |
| — | **Cross-domain review** | — | [exam-traps-cheatsheet.md](exam-traps-cheatsheet.md) | ~300 |
| — | **Progress tracking** | — | [study-progress.md](study-progress.md) | ~290 |

**Suggested study order (by weight and dependency):**
1. Identity & Governance. RBAC, Policy and scopes appear in every other domain.
2. Compute.
3. Networking. Storage network access and private endpoints depend on it.
4. Storage.
5. Monitor & Backup.

---

## 📑 Detailed Index

### 01 — Identity & Governance (20–25%)
- **[01-entra-id-hybrid-sync.md](01-identity-governance/01-entra-id-hybrid-sync.md)**
  - [Tooling note (Graph PowerShell)](01-identity-governance/01-entra-id-hybrid-sync.md#0-tooling-note-powershell-has-changed)
  - [Users](01-identity-governance/01-entra-id-hybrid-sync.md#1-users)
  - [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups)
  - [Licenses](01-identity-governance/01-entra-id-hybrid-sync.md#3-licenses)
  - [External users (B2B)](01-identity-governance/01-entra-id-hybrid-sync.md#4-external-users-b2b-collaboration)
  - [SSPR](01-identity-governance/01-entra-id-hybrid-sync.md#5-self-service-password-reset-sspr)
  - 🔶 [Connect Sync vs Cloud Sync](01-identity-governance/01-entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync)
  - 🔶 [Entra roles, PIM, Conditional Access](01-identity-governance/01-entra-id-hybrid-sync.md#7--entra-roles-vs-azure-rbac-pim-and-conditional-access-scenario-context)
- **[01-rbac-policies.md](01-identity-governance/01-rbac-policies.md)**
  - [Hierarchy](01-identity-governance/01-rbac-policies.md#1-the-governance-hierarchy)
  - [Azure RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac)
  - [Azure Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy)
  - [Resource locks](01-identity-governance/01-rbac-policies.md#4-resource-locks)
  - [Management groups](01-identity-governance/01-rbac-policies.md#5-management-groups)
- **[01-subscriptions-tags-costs.md](01-identity-governance/01-subscriptions-tags-costs.md)**
  - [Resource groups](01-identity-governance/01-subscriptions-tags-costs.md#1-resource-groups)
  - [Subscriptions](01-identity-governance/01-subscriptions-tags-costs.md#2-subscriptions)
  - [Tags](01-identity-governance/01-subscriptions-tags-costs.md#3-tags)
  - [Budgets, cost alerts, Advisor](01-identity-governance/01-subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor)

### 02 — Storage (15–20%)
- **[02storage-config-security.md](02-storage-accounts/02storage-config-security.md)**
  - [Account types](02-storage-accounts/02storage-config-security.md#1-storage-account-types)
  - [Redundancy & failover](02-storage-accounts/02storage-config-security.md#2-redundancy)
  - [Firewall / VNet rules / PE](02-storage-accounts/02storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints)
  - [Authorization overview](02-storage-accounts/02storage-config-security.md#4-authorization-methods-overview)
  - [Access keys](02-storage-accounts/02storage-config-security.md#5-access-keys)
  - [SAS](02-storage-accounts/02storage-config-security.md#6-shared-access-signatures-sas)
  - [Stored access policies](02-storage-accounts/02storage-config-security.md#7-stored-access-policies)
  - [Identity-based access for Azure Files](02-storage-accounts/02storage-config-security.md#8-identity-based-access-for-azure-files-smb)
  - [Encryption](02-storage-accounts/02storage-config-security.md#9-encryption)
- **[02-lifecycle-migration.md](02-storage-accounts/02-lifecycle-migration.md)**
  - [Containers & blob types](02-storage-accounts/02-lifecycle-migration.md#1-blob-containers--blob-types)
  - [Access tiers](02-storage-accounts/02-lifecycle-migration.md#2-access-tiers)
  - [Soft delete / versioning / PITR](02-storage-accounts/02-lifecycle-migration.md#3-blob-data-protection)
  - [Object replication](02-storage-accounts/02-lifecycle-migration.md#4-object-replication-or)
  - [Lifecycle management](02-storage-accounts/02-lifecycle-migration.md#5-blob-lifecycle-management)
  - [Azure Files](02-storage-accounts/02-lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete)
  - [AzCopy & Storage Explorer](02-storage-accounts/02-lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options)

### 03 — Compute (20–25%)
- **[03-vm-management-availability.md](03-compute-virtual-machines/03-vm-management-availability.md)**
  - [Creation](03-compute-virtual-machines/03-vm-management-availability.md#1-vm-creation-essentials)
  - [Resize](03-compute-virtual-machines/03-vm-management-availability.md#2-managing-vm-sizes-resize)
  - [Disks](03-compute-virtual-machines/03-vm-management-availability.md#3-managing-vm-disks)
  - [Encryption matrix](03-compute-virtual-machines/03-vm-management-availability.md#4-disk-encryption-options-matrix)
  - [Availability sets vs zones](03-compute-virtual-machines/03-vm-management-availability.md#5-availability-sets-vs-availability-zones)
  - [VMSS](03-compute-virtual-machines/03-vm-management-availability.md#6-virtual-machine-scale-sets-vmss)
  - [Move](03-compute-virtual-machines/03-vm-management-availability.md#7-move-a-vm-rg--subscription--region)
  - [Extensions](03-compute-virtual-machines/03-vm-management-availability.md#8-vm-extensions--operations)
- **[03-app-service-containers.md](03-compute-virtual-machines/03-app-service-containers.md)**
  - [Decision matrix](03-compute-virtual-machines/03-app-service-containers.md#1-compute-decision-matrix-containers-and-paas)
  - [ACR](03-compute-virtual-machines/03-app-service-containers.md#2-azure-container-registry-acr)
  - [ACI](03-compute-virtual-machines/03-app-service-containers.md#3-azure-container-instances-aci)
  - [Container Apps](03-compute-virtual-machines/03-app-service-containers.md#4-azure-container-apps-aca)
  - [App Service plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans)
  - [Domains & TLS](03-compute-virtual-machines/03-app-service-containers.md#6-custom-domains-certificates--tls)
  - [Backup](03-compute-virtual-machines/03-app-service-containers.md#7-backup--restore)
  - [Networking](03-compute-virtual-machines/03-app-service-containers.md#8-networking-settings)
  - [Slots](03-compute-virtual-machines/03-app-service-containers.md#9-deployment-slots)
- **[03-arm-bicep-automation.md](03-compute-virtual-machines/03-arm-bicep-automation.md)**
  - [ARM anatomy](03-compute-virtual-machines/03-arm-bicep-automation.md#1-arm-json-template-anatomy)
  - [Bicep](03-compute-virtual-machines/03-arm-bicep-automation.md#2-bicep-the-same-template-readable)
  - [Scopes & modes](03-compute-virtual-machines/03-arm-bicep-automation.md#3-deploying-scopes-commands-modes)
  - [Modifying templates](03-compute-virtual-machines/03-arm-bicep-automation.md#4-modifying-existing-templates-exam-patterns)
  - [Export & convert](03-compute-virtual-machines/03-arm-bicep-automation.md#5-export--convert)

### 04 — Virtual Networking (15–20%)
- **[04-vnet-peering-routing.md](04-virtual-networking/04-vnet-peering-routing.md)**
  - [VNets & subnets](04-virtual-networking/04-vnet-peering-routing.md#1-virtual-network--subnet-fundamentals)
  - [Public IPs](04-virtual-networking/04-vnet-peering-routing.md#2-public-ip-addresses)
  - [Peering](04-virtual-networking/04-vnet-peering-routing.md#3-vnet-peering)
  - [Routing / UDR](04-virtual-networking/04-vnet-peering-routing.md#4-routing-system-routes-udrs-bgp)
  - [NSG & ASG](04-virtual-networking/04-vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg)
  - [Bastion](04-virtual-networking/04-vnet-peering-routing.md#6-azure-bastion)
  - [Network Watcher](04-virtual-networking/04-vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher)
- **[04-load-balancing-dns.md](04-virtual-networking/04-load-balancing-dns.md)**
  - [Decision matrix](04-virtual-networking/04-load-balancing-dns.md#1-decision-matrix-which-traffic-service)
  - [Load Balancer](04-virtual-networking/04-load-balancing-dns.md#2-azure-load-balancer)
  - [Application Gateway](04-virtual-networking/04-load-balancing-dns.md#3-application-gateway)
  - [Azure Firewall](04-virtual-networking/04-load-balancing-dns.md#4-azure-firewall-security-often-compared-with-lbagw)
  - [Global services](04-virtual-networking/04-load-balancing-dns.md#5-global-services-quick-reference)
  - [Azure DNS](04-virtual-networking/04-load-balancing-dns.md#6-azure-dns-public-zones)
  - [Private DNS](04-virtual-networking/04-load-balancing-dns.md#7-private-dns-zones--name-resolution-inside-vnets)
- **[04-private-endpoints-vs-service-endpoints.md](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md)**
  - [Comparison](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#1-head-to-head-comparison)
  - [Service endpoints](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#2-service-endpoints)
  - [Private endpoints](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#3-private-endpoints)
  - [DNS](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#4-dns-where-private-endpoints-actually-break)
  - [Private Link Service](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#5-private-link-service-provider-side)
  - [Traps](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#6-consolidated-exam-traps)

### 05 — Monitor & Maintain (10–15%)
- **[05-log-analytics-kql.md](05-monitoring-backup/05-log-analytics-kql.md)**
  - [Data platform & metrics](05-monitoring-backup/05-log-analytics-kql.md#1-azure-monitor-data-platform)
  - [Diagnostic settings & DCRs](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules)
  - [Workspace design](05-monitoring-backup/05-log-analytics-kql.md#3-log-analytics-workspace-design)
  - [KQL](05-monitoring-backup/05-log-analytics-kql.md#4-kql-query--analyze-logs)
  - [Alerts / action groups / APRs](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules)
  - [Insights](05-monitoring-backup/05-log-analytics-kql.md#6-azure-monitor-insights-vms-storage-networks)
  - [Network Watcher & Connection Monitor](05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor)
- **[05-azure-backup-recovery.md](05-monitoring-backup/05-azure-backup-recovery.md)**
  - [Backup vs DR](05-monitoring-backup/05-azure-backup-recovery.md#1-backup-vs-disaster-recovery)
  - [RSV vs Backup vault](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault)
  - [Vault security](05-monitoring-backup/05-azure-backup-recovery.md#3-vault-security-ransomware-resilience)
  - [Policies](05-monitoring-backup/05-azure-backup-recovery.md#4-backup-policies)
  - [Backup & restore](05-monitoring-backup/05-azure-backup-recovery.md#5-backup-operations-azure-vms)
  - [Reports & alerts](05-monitoring-backup/05-azure-backup-recovery.md#6-backup-monitoring-alerts--reports)
  - [Site Recovery](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure)

### Cross-topic map (where a topic lives when it spans domains)

| Topic | Primary file | Also covered in |
|---|---|---|
| Storage firewall & private endpoints | [02storage-config-security.md §3](02-storage-accounts/02storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints) | [04-private-endpoints-vs-service-endpoints.md](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md) |
| Data-plane RBAC (Storage Blob Data *, SMB roles) | [02storage-config-security.md §4](02-storage-accounts/02storage-config-security.md#4-authorization-methods-overview) | [01-rbac-policies.md §2](01-identity-governance/01-rbac-policies.md#2-azure-rbac) |
| Network Watcher | [05-log-analytics-kql.md §7](05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor) | [04-vnet-peering-routing.md §7](04-virtual-networking/04-vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher) |
| Moving resources (RG / subscription / region) | [03-vm-management-availability.md §7](03-compute-virtual-machines/03-vm-management-availability.md#7-move-a-vm-rg--subscription--region) | [01-subscriptions-tags-costs.md](01-identity-governance/01-subscriptions-tags-costs.md) |
| Disk encryption vs storage encryption | [03-vm-management-availability.md §4](03-compute-virtual-machines/03-vm-management-availability.md#4-disk-encryption-options-matrix) | [02storage-config-security.md §9](02-storage-accounts/02storage-config-security.md#9-encryption) |
| Azure Files protection (snapshots, soft delete, Backup) | [02-lifecycle-migration.md §6](02-storage-accounts/02-lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete) | [05-azure-backup-recovery.md §4](05-monitoring-backup/05-azure-backup-recovery.md#4-backup-policies) |
| Budgets → action groups | [01-subscriptions-tags-costs.md §4](01-identity-governance/01-subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor) | [05-log-analytics-kql.md §5](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules) |

---

## 🧭 Conventions Used in Every File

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

## 📅 Date-Sensitive Facts (retirements & recent changes)

Azure changes faster than question banks. If an answer option relies on one of these retired features, it's usually a **distractor**, while newer question pools may test the replacement.

| Change | Date | Replacement / impact | File |
|---|---|---|---|
| AzureAD / MSOnline PowerShell modules | Retired | **Microsoft Graph PowerShell** | [01-entra-id-hybrid-sync.md](01-identity-governance/01-entra-id-hybrid-sync.md#0-tooling-note-powershell-has-changed) |
| Classic subscription administrators | Retired 2024 | Azure RBAC | [01-rbac-policies.md](01-identity-governance/01-rbac-policies.md#2-azure-rbac) |
| Legacy MFA/SSPR policies → Authentication methods policy | 30 Sep 2025 | Manage methods in the **Authentication methods policy** | [01-entra-id-hybrid-sync.md](01-identity-governance/01-entra-id-hybrid-sync.md#5-self-service-password-reset-sspr) |
| Log Analytics agent (MMA/OMS) | Retired 31 Aug 2024 | **Azure Monitor Agent + DCR** | [05-log-analytics-kql.md](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| Basic public IP & Basic Load Balancer | Retired 30 Sep 2025 | **Standard** SKU | [04-vnet-peering-routing.md](04-virtual-networking/04-vnet-peering-routing.md#2-public-ip-addresses) |
| NSG flow logs | No new ones since 30 Jun 2025, retire 30 Sep 2027 | **VNet flow logs** | [04-vnet-peering-routing.md](04-virtual-networking/04-vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher) |
| Azure Storage TLS 1.0/1.1 | Retired 3 Feb 2026 | **TLS 1.2 minimum** | [02storage-config-security.md](02-storage-accounts/02storage-config-security.md#1-storage-account-types) |
| Azure Diagnostics extension (WAD/LAD) | Announced for 31 Mar 2026 | **AMA** | [05-log-analytics-kql.md](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules) |
| Default outbound access (new VNets → private subnets) | 31 Mar 2026 | **NAT Gateway** / explicit outbound | [04-vnet-peering-routing.md](04-virtual-networking/04-vnet-peering-routing.md#2-public-ip-addresses) |
| Application Gateway v1 | Retired 28 Apr 2026 | **Standard_v2 / WAF_v2** | [04-load-balancing-dns.md](04-virtual-networking/04-load-balancing-dns.md#3-application-gateway) |
| GPv1 & legacy BlobStorage accounts | Retired 13 Oct 2026 | **GPv2** (auto-migrated) | [02storage-config-security.md](02-storage-accounts/02storage-config-security.md#1-storage-account-types) |
| Backup center | Replaced | **Business Continuity Center → Resiliency in Azure** | [05-azure-backup-recovery.md](05-monitoring-backup/05-azure-backup-recovery.md#6-backup-monitoring-alerts--reports) |
| VM Insights Map + Dependency agent | Retire 30 Jun 2028 | AMA-based VM Insights (perf). Map is deprecated | [05-log-analytics-kql.md](05-monitoring-backup/05-log-analytics-kql.md#6-azure-monitor-insights-vms-storage-networks) |
| Azure Disk Encryption (ADE) | Retires 15 Sep 2028 | **Encryption at host** | [03-vm-management-availability.md](03-compute-virtual-machines/03-vm-management-availability.md#4-disk-encryption-options-matrix) |
| Storage customer-managed **planned** failover | GA Nov 2025 | No data loss, keeps geo-redundancy | [02storage-config-security.md](02-storage-accounts/02storage-config-security.md#2-redundancy) |
| Blob **smart tier** | GA Apr 2026 | Automatic Hot/Cool/Cold tiering (zonal accounts) | [02-lifecycle-migration.md](02-storage-accounts/02-lifecycle-migration.md#2-access-tiers) |

> **Facts with conflicting sources:** these are flagged inline in each file. Examples are the Entra Connect Sync minimum-version dates, SSPR registration enforcement dates, Trusted Launch + Standard backup policy, and cross-subscription VM backup. Check the linked official page before relying on them.

---

## 📚 How to Study with This Base

1. **Per domain:** read the file, then **re-type the CLI/PowerShell snippets in a sandbox subscription**. The exam has fill-in-the-command and drag-and-drop questions. Tick each skill and lab in [study-progress.md](study-progress.md) as you finish it.
2. **After each domain:** cover the answers in the [cheatsheet](exam-traps-cheatsheet.md) section for that domain and answer each scenario aloud. Then take a **domain-specific practice test** (e.g., Tutorials Dojo).
3. **Labs that pay off most:**
   - Peering + UDR + NVA.
   - Storage firewall + private endpoint + DNS.
   - RBAC custom role + Policy remediation.
   - VMSS autoscale.
   - Deployment slots.
   - Backup → restore disks → file-level recovery.
   - ASR test failover.
   - A KQL query + log alert + alert processing rule.
4. **Final week:** go through the Date-Sensitive Facts table above and the whole cheatsheet, then check the official study guide's **change log** for outline updates.

---

## 🧠 How to Use with Google NotebookLM

This repository also works as an AI-powered **"theoretical brain"** inside [Google NotebookLM](https://notebooklm.google.com/). It complements hands-on labs and practice exams.

NotebookLM shows sources as a **flat list**, not nested folders. To get the most out of it:

1. **Clone or download the repository:**
   ```bash
   git clone https://github.com/bcastrom9005/AZ-104-knowledge-base.git
   cd AZ-104-knowledge-base
   ```
2. **Create a notebook**, for example *AZ-104 – Cloud Operations & Architecture*.
3. **Prepare the sources.** Every file name already starts with its domain number (`01-…` to `05-…`), so the order survives in NotebookLM's flat view. Copy all files into one flat folder, or merge each domain into a single source. Either script writes to `notebooklm-upload/`, which git ignores:
   ```bash
   # Option A: one source per file (13 files + cheatsheet)
   mkdir -p notebooklm-upload
   cp 0*/*.md notebooklm-upload/
   cp exam-traps-cheatsheet.md notebooklm-upload/00-exam-traps-cheatsheet.md

   # Option B: one source per domain (5 files + cheatsheet)
   mkdir -p notebooklm-upload
   for d in 0*/; do cat "$d"*.md > "notebooklm-upload/${d%/}.md"; done
   cp exam-traps-cheatsheet.md notebooklm-upload/00-exam-traps-cheatsheet.md
   ```
4. **Upload** the files from `notebooklm-upload/` as local sources.
5. **Run the study loop:**
   1. Review one domain in the notebook.
   2. Take a practice test for that domain.
   3. For **every missed question**, ask the notebook which architectural limit or exam trap explains the right answer. Example prompt: *"Why can't VNet1 reach VNet3 through VNet2? Quote the rule and the related exam trap."*

> Every claim in these files cites its sources, so NotebookLM answers stay traceable back to official documentation.

---

## 🤖 Updating or Extending the Base with AI

The repository is designed to be maintained, audited or extended with any AI coding assistant or LLM (Claude Code, ChatGPT, local models through Ollama, …).

1. **Provide context.** Point the assistant at the repository root and include [CLAUDE.MD](CLAUDE.MD) in its instructions. It holds the project rules: official outline and weights, target audience, English-only content, and a mandatory `## Sources` section.
2. **Enforce technical depth.** Ask for real-world architectural constraints, Azure CLI (`az`) and Az PowerShell snippets, and explicit **⚠️ Exam traps**, not generic summaries.
3. **Keep the conventions.** Ask it to keep the file's domain header, numbered sections, the 🔶 marker for off-outline topics, and the `## Sources` section. It should also update the **Date-Sensitive Facts** table and the [cheatsheet](exam-traps-cheatsheet.md) whenever a retirement or limit changes.
4. **Verify before merging.** Check new dates and limits against the official docs (Azure Updates, product docs) and make sure the internal links and anchors still resolve.

**Example prompt:**

> *"Act as an Azure Cloud Architect. Review the Markdown files in `04-virtual-networking/` against the current AZ-104 skills measured. Update them with the latest routing behaviors, add explicit exam traps and Az PowerShell snippets, flag any retired features, and update each file's `## Sources` section, the README's Date-Sensitive Facts table and the cheatsheet."*

---

## 🤝 Contributing

Contributions, corrections and new troubleshooting edge cases are welcome. Open a **Pull Request**, or submit an **Issue** if you spot an outdated Azure limit, a retired feature, or a new exam scenario worth adding.

When contributing:
- Write content in **English** and follow the conventions above.
- **Cite a source** for every new fact, limit or date in the file's `## Sources` section.
- Test CLI/PowerShell snippets when possible, or mark them as untested.

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Microsoft – AZ-104 certification page](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/)
- [Azure Updates](https://azure.microsoft.com/en-us/updates/) and [Message Center mirror (mc.merill.net)](https://mc.merill.net/) — retirement and GA announcements
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- [Google NotebookLM](https://notebooklm.google.com/)
- Per-topic references are listed in the `## Sources` section of each domain file.
