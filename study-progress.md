# 📋 AZ-104 Study Progress Tracker

> A checklist of **every official skill** in the AZ-104 outline (skills measured as of April 17, 2026), plus labs, practice tests and final exam readiness. Each skill links to the section of the knowledge base that covers it.

## How to Use

1. Mark items as done by changing `- [ ]` to `- [x]`. Commit the file so your progress is versioned.
2. Mark a **skill** done only when you can explain it **without notes** and answer its traps in the [cheatsheet](exam-traps-cheatsheet.md).
3. Mark a **lab** done only after you've built it in a sandbox subscription, ideally with CLI or PowerShell rather than only the portal.
4. Record practice test scores in each domain's **Practice** block. Aim for **≥ 80%** before moving on.
5. Add every missed concept to the **Weak Topics Log** at the end, and re-test it later.

**Check your progress from the terminal** (done / total per section):

```bash
awk '/^## /{s=substr($0,4); sub(/ — .*/,"",s)} /^- \[[ xX]\]/{t[s]++} /^- \[[xX]\]/{d[s]++} END{for(k in t){printf "%-22s %3d/%-3d %3d%%\n", k, d[k], t[k], 100*d[k]/t[k]; D+=d[k]; T+=t[k]} printf "%-22s %3d/%-3d %3d%%\n", "TOTAL", D, T, 100*D/T}' study-progress.md | sort
```

Example output:
```text
Domain 1                 4/26   15%
Domain 2                 0/26    0%
...
TOTAL                    4/140   2%
```

---

## Progress Overview

| Domain | Weight | Skills | Labs | Practice | Status |
|---|---|---|---|---|---|
| 1. Identity & Governance | 20–25% | 15 | 6 | 3 | ⬜ Not started |
| 2. Storage | 15–20% | 17 | 6 | 3 | ⬜ Not started |
| 3. Compute | 20–25% | 24 | 8 | 3 | ⬜ Not started |
| 4. Virtual Networking | 15–20% | 13 | 6 | 3 | ⬜ Not started |
| 5. Monitor & Maintain | 10–15% | 13 | 6 | 3 | ⬜ Not started |
| Final exam readiness | — | — | — | 9 | ⬜ Not started |

> Update the **Status** column by hand: ⬜ Not started · 🟨 In progress · 🟩 Done · 🔁 Needs review.

---

## Domain 1 — Manage Azure identities and governance (20–25%)

### Skills

**Manage Microsoft Entra users and groups**
- [ ] Create users and groups — [Users](01-identity-governance/01-entra-id-hybrid-sync.md#1-users) · [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups)
- [ ] Manage user and group properties (dynamic rules, role-assignable groups) — [Groups](01-identity-governance/01-entra-id-hybrid-sync.md#2-groups)
- [ ] Manage licenses in Microsoft Entra ID (group-based licensing errors) — [Licenses](01-identity-governance/01-entra-id-hybrid-sync.md#3-licenses)
- [ ] Manage external users (B2B, collaboration settings, cross-tenant access) — [External users](01-identity-governance/01-entra-id-hybrid-sync.md#4-external-users-b2b-collaboration)
- [ ] Configure self-service password reset (SSPR) — [SSPR](01-identity-governance/01-entra-id-hybrid-sync.md#5-self-service-password-reset-sspr)

**Manage access to Azure resources**
- [ ] Manage built-in Azure roles — [Azure RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac)
- [ ] Assign roles at different scopes — [Azure RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac)
- [ ] Interpret access assignments (additive model, NotActions, deny assignments) — [Azure RBAC](01-identity-governance/01-rbac-policies.md#2-azure-rbac)

**Manage Azure subscriptions and governance**
- [ ] Implement and manage Azure Policy (effects, remediation, exemptions) — [Azure Policy](01-identity-governance/01-rbac-policies.md#3-azure-policy)
- [ ] Configure resource locks — [Locks](01-identity-governance/01-rbac-policies.md#4-resource-locks)
- [ ] Apply and manage tags on resources (merge vs replace) — [Tags](01-identity-governance/01-subscriptions-tags-costs.md#3-tags)
- [ ] Manage resource groups — [Resource groups](01-identity-governance/01-subscriptions-tags-costs.md#1-resource-groups)
- [ ] Manage subscriptions — [Subscriptions](01-identity-governance/01-subscriptions-tags-costs.md#2-subscriptions)
- [ ] Manage costs by using alerts, budgets and Azure Advisor recommendations — [Cost Management](01-identity-governance/01-subscriptions-tags-costs.md#4-cost-management-budgets-alerts-advisor)
- [ ] Configure management groups — [Management groups](01-identity-governance/01-rbac-policies.md#5-management-groups)

### Labs
- [ ] Create a dynamic security group (user rule) and assign a license to it. Trigger and fix a license assignment error
- [ ] Invite a B2B guest and grant it Reader on a resource group
- [ ] Enable SSPR for a pilot group with 2 methods required
- [ ] Create a custom RBAC role from JSON and assign it at RG scope. Verify it with "Check access"
- [ ] Assign "Allowed locations" (Deny) and "Inherit a tag from the RG" (Modify), then run a remediation task
- [ ] Apply a ReadOnly lock and observe its side effects (VM start, listKeys). Create a budget with a forecasted alert and an action group

### Practice
- [ ] Domain 1 practice test #1 — score: ___% · date: ______
- [ ] Domain 1 practice test #2 (≥ 80%) — score: ___% · date: ______
- [ ] Reviewed every missed question against the [cheatsheet §1](exam-traps-cheatsheet.md#1-identity--governance-2025)

### 🔶 Optional (scenario context)
- [ ] Entra Connect Sync vs Cloud Sync, PHS/PTA/Federation — [Hybrid identity](01-identity-governance/01-entra-id-hybrid-sync.md#6--hybrid-identity-entra-connect-sync-vs-cloud-sync)
- [ ] Entra roles vs Azure RBAC, PIM, Conditional Access — [Entra roles & PIM](01-identity-governance/01-entra-id-hybrid-sync.md#7--entra-roles-vs-azure-rbac-pim-and-conditional-access-scenario-context)

---

## Domain 2 — Implement and manage storage (15–20%)

### Skills

**Configure access to storage**
- [ ] Configure Azure Storage firewalls and virtual networks — [Network access](02-storage-accounts/02storage-config-security.md#3-network-access-firewall-vnet-rules-private-endpoints)
- [ ] Create and use shared access signature (SAS) tokens — [SAS](02-storage-accounts/02storage-config-security.md#6-shared-access-signatures-sas)
- [ ] Configure stored access policies — [Stored access policies](02-storage-accounts/02storage-config-security.md#7-stored-access-policies)
- [ ] Manage access keys — [Access keys](02-storage-accounts/02storage-config-security.md#5-access-keys)
- [ ] Configure identity-based access for Azure Files — [Files identity](02-storage-accounts/02storage-config-security.md#8-identity-based-access-for-azure-files-smb)

**Configure and manage storage accounts**
- [ ] Create and configure storage accounts — [Account types](02-storage-accounts/02storage-config-security.md#1-storage-account-types)
- [ ] Configure Azure Storage redundancy (and failover) — [Redundancy](02-storage-accounts/02storage-config-security.md#2-redundancy)
- [ ] Configure object replication — [Object replication](02-storage-accounts/02-lifecycle-migration.md#4-object-replication-or)
- [ ] Configure storage account encryption — [Encryption](02-storage-accounts/02storage-config-security.md#9-encryption)
- [ ] Manage data by using Azure Storage Explorer and AzCopy — [Data movement](02-storage-accounts/02-lifecycle-migration.md#7-data-movement-azcopy-storage-explorer--bulk-options)

**Configure Azure Files and Azure Blob Storage**
- [ ] Create and configure a file share in Azure Storage — [Azure Files](02-storage-accounts/02-lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete)
- [ ] Create and configure a container in Blob Storage — [Containers](02-storage-accounts/02-lifecycle-migration.md#1-blob-containers--blob-types)
- [ ] Configure storage tiers (and archive rehydration) — [Access tiers](02-storage-accounts/02-lifecycle-migration.md#2-access-tiers)
- [ ] Configure soft delete for blobs and containers — [Data protection](02-storage-accounts/02-lifecycle-migration.md#3-blob-data-protection)
- [ ] Configure snapshots and soft delete for Azure Files — [Azure Files](02-storage-accounts/02-lifecycle-migration.md#6-azure-files-shares-billing-snapshots--soft-delete)
- [ ] Configure blob lifecycle management — [Lifecycle](02-storage-accounts/02-lifecycle-migration.md#5-blob-lifecycle-management)
- [ ] Configure blob versioning — [Data protection](02-storage-accounts/02-lifecycle-migration.md#3-blob-data-protection)

### Labs
- [ ] Lock a storage account down to one subnet (service endpoint + VNet rule), then reproduce and fix the portal "not authorized" error
- [ ] Create a service SAS bound to a stored access policy and revoke it by changing the policy. Create a user delegation SAS
- [ ] Rotate key1/key2 with zero downtime and set a key expiration policy
- [ ] Enable versioning + soft delete, overwrite and delete a blob, then recover both
- [ ] Configure object replication between two accounts with a prefix filter
- [ ] Write a lifecycle policy (Cool → Archive → Delete) and copy data with `azcopy copy` / `azcopy sync` using Entra auth

### Practice
- [ ] Domain 2 practice test #1 — score: ___% · date: ______
- [ ] Domain 2 practice test #2 (≥ 80%) — score: ___% · date: ______
- [ ] Reviewed every missed question against the [cheatsheet §2](exam-traps-cheatsheet.md#2-storage-1520)

---

## Domain 3 — Deploy and manage Azure compute resources (20–25%)

### Skills

**Automate deployment of resources by using ARM templates or Bicep files**
- [ ] Interpret an ARM template or a Bicep file — [ARM anatomy](03-compute-virtual-machines/03-arm-bicep-automation.md#1-arm-json-template-anatomy) · [Bicep](03-compute-virtual-machines/03-arm-bicep-automation.md#2-bicep-the-same-template-readable)
- [ ] Modify an existing ARM template — [Modifying templates](03-compute-virtual-machines/03-arm-bicep-automation.md#4-modifying-existing-templates-exam-patterns)
- [ ] Modify an existing Bicep file — [Modifying templates](03-compute-virtual-machines/03-arm-bicep-automation.md#4-modifying-existing-templates-exam-patterns)
- [ ] Deploy resources by using an ARM template or a Bicep file — [Scopes & modes](03-compute-virtual-machines/03-arm-bicep-automation.md#3-deploying-scopes-commands-modes)
- [ ] Export a deployment as an ARM template, or convert an ARM template to a Bicep file — [Export & convert](03-compute-virtual-machines/03-arm-bicep-automation.md#5-export--convert)

**Create and configure virtual machines**
- [ ] Create a virtual machine — [VM creation](03-compute-virtual-machines/03-vm-management-availability.md#1-vm-creation-essentials)
- [ ] Configure encryption at host — [Encryption matrix](03-compute-virtual-machines/03-vm-management-availability.md#4-disk-encryption-options-matrix)
- [ ] Move a VM to another resource group, subscription or region — [Move](03-compute-virtual-machines/03-vm-management-availability.md#7-move-a-vm-rg--subscription--region)
- [ ] Manage virtual machine sizes — [Resize](03-compute-virtual-machines/03-vm-management-availability.md#2-managing-vm-sizes-resize)
- [ ] Manage virtual machine disks — [Disks](03-compute-virtual-machines/03-vm-management-availability.md#3-managing-vm-disks)
- [ ] Deploy VMs to availability zones and availability sets — [Availability](03-compute-virtual-machines/03-vm-management-availability.md#5-availability-sets-vs-availability-zones)
- [ ] Deploy and configure Azure Virtual Machine Scale Sets — [VMSS](03-compute-virtual-machines/03-vm-management-availability.md#6-virtual-machine-scale-sets-vmss)

**Provision and manage containers in the Azure portal**
- [ ] Create and manage an Azure container registry — [ACR](03-compute-virtual-machines/03-app-service-containers.md#2-azure-container-registry-acr)
- [ ] Provision a container by using Azure Container Instances — [ACI](03-compute-virtual-machines/03-app-service-containers.md#3-azure-container-instances-aci)
- [ ] Provision a container by using Azure Container Apps — [Container Apps](03-compute-virtual-machines/03-app-service-containers.md#4-azure-container-apps-aca)
- [ ] Manage sizing and scaling for containers, including ACI and Container Apps — [ACI](03-compute-virtual-machines/03-app-service-containers.md#3-azure-container-instances-aci) · [Container Apps](03-compute-virtual-machines/03-app-service-containers.md#4-azure-container-apps-aca)

**Create and configure Azure App Service**
- [ ] Provision an App Service plan — [App Service plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans)
- [ ] Configure scaling for an App Service plan — [App Service plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans)
- [ ] Create an App Service — [App Service plans](03-compute-virtual-machines/03-app-service-containers.md#5-app-service-plans)
- [ ] Configure certificates and TLS for an App Service — [Domains & TLS](03-compute-virtual-machines/03-app-service-containers.md#6-custom-domains-certificates--tls)
- [ ] Map an existing custom DNS name to an App Service — [Domains & TLS](03-compute-virtual-machines/03-app-service-containers.md#6-custom-domains-certificates--tls)
- [ ] Configure backup for an App Service — [Backup](03-compute-virtual-machines/03-app-service-containers.md#7-backup--restore)
- [ ] Configure networking settings for an App Service — [Networking](03-compute-virtual-machines/03-app-service-containers.md#8-networking-settings)
- [ ] Configure deployment slots for an App Service — [Slots](03-compute-virtual-machines/03-app-service-containers.md#9-deployment-slots)

### Labs
- [ ] Deploy a Bicep file at RG scope with `what-if`. Decompile an exported ARM template to Bicep
- [ ] Create a subscription-scope deployment that creates a resource group
- [ ] Resize a VM (including a size that requires deallocation). Add and expand a data disk
- [ ] Enable encryption at host on a VM (register the feature, then deallocate)
- [ ] Deploy a Flexible VMSS across zones with CPU autoscale (scale-out **and** scale-in rules)
- [ ] Build an image with `az acr build`, run it on ACI with a managed identity pulling from ACR, then deploy it to Container Apps with scale-to-zero
- [ ] Create a Standard App Service plan with a web app, a staging slot, slot-specific settings and a swap
- [ ] Map a custom domain with a managed certificate, and configure VNet integration + access restrictions

### Practice
- [ ] Domain 3 practice test #1 — score: ___% · date: ______
- [ ] Domain 3 practice test #2 (≥ 80%) — score: ___% · date: ______
- [ ] Reviewed every missed question against the [cheatsheet §3](exam-traps-cheatsheet.md#3-compute-2025)

---

## Domain 4 — Implement and manage virtual networking (15–20%)

### Skills

**Configure and manage virtual networks in Azure**
- [ ] Create and configure virtual networks and subnets — [VNets & subnets](04-virtual-networking/04-vnet-peering-routing.md#1-virtual-network--subnet-fundamentals)
- [ ] Create and configure virtual network peering — [Peering](04-virtual-networking/04-vnet-peering-routing.md#3-vnet-peering)
- [ ] Configure public IP addresses — [Public IPs](04-virtual-networking/04-vnet-peering-routing.md#2-public-ip-addresses)
- [ ] Configure user-defined network routes — [Routing / UDR](04-virtual-networking/04-vnet-peering-routing.md#4-routing-system-routes-udrs-bgp)
- [ ] Troubleshoot network connectivity — [Network Watcher](04-virtual-networking/04-vnet-peering-routing.md#7-troubleshooting-toolkit-network-watcher)

**Configure secure access to virtual networks**
- [ ] Create and configure network security groups (NSGs) and application security groups (ASGs) — [NSG & ASG](04-virtual-networking/04-vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg)
- [ ] Evaluate effective security rules in NSGs — [NSG & ASG](04-virtual-networking/04-vnet-peering-routing.md#5-network-security-groups-nsg--application-security-groups-asg)
- [ ] Implement Azure Bastion — [Bastion](04-virtual-networking/04-vnet-peering-routing.md#6-azure-bastion)
- [ ] Configure service endpoints for Azure platform as a service (PaaS) — [Service endpoints](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#2-service-endpoints)
- [ ] Configure private endpoints for Azure PaaS — [Private endpoints](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#3-private-endpoints) · [DNS](04-virtual-networking/04-private-endpoints-vs-service-endpoints.md#4-dns-where-private-endpoints-actually-break)

**Configure name resolution and load balancing**
- [ ] Configure Azure DNS (public and private zones) — [Azure DNS](04-virtual-networking/04-load-balancing-dns.md#6-azure-dns-public-zones) · [Private DNS](04-virtual-networking/04-load-balancing-dns.md#7-private-dns-zones--name-resolution-inside-vnets)
- [ ] Configure an internal or public load balancer — [Load Balancer](04-virtual-networking/04-load-balancing-dns.md#2-azure-load-balancer)
- [ ] Troubleshoot load balancing — [Load Balancer](04-virtual-networking/04-load-balancing-dns.md#2-azure-load-balancer)

### Labs
- [ ] Build a hub-spoke with 2 spokes. Prove that peering is non-transitive, then fix it with an NVA/Firewall + UDR (with IP forwarding)
- [ ] Use NSG + ASG rules to allow web → app → db only. Verify with effective security rules and IP flow verify
- [ ] Deploy Azure Bastion and connect to a VM without a public IP
- [ ] Create a private endpoint for a storage account with a private DNS zone. Verify the CNAME chain with `nslookup`
- [ ] Create a private DNS zone with autoregistration, linked to two VNets
- [ ] Deploy a Standard public LB with a health probe. Break the probe (NSG/AzureLoadBalancer tag) and troubleshoot it

### Practice
- [ ] Domain 4 practice test #1 — score: ___% · date: ______
- [ ] Domain 4 practice test #2 (≥ 80%) — score: ___% · date: ______
- [ ] Reviewed every missed question against the [cheatsheet §4](exam-traps-cheatsheet.md#4-virtual-networking-1520)

---

## Domain 5 — Monitor and maintain Azure resources (10–15%)

### Skills

**Monitor resources in Azure**
- [ ] Interpret metrics in Azure Monitor — [Data platform](05-monitoring-backup/05-log-analytics-kql.md#1-azure-monitor-data-platform)
- [ ] Configure log settings in Azure Monitor (diagnostic settings, AMA + DCR) — [Log settings](05-monitoring-backup/05-log-analytics-kql.md#2-log-settings-diagnostic-settings--data-collection-rules)
- [ ] Query and analyze logs in Azure Monitor (KQL) — [KQL](05-monitoring-backup/05-log-analytics-kql.md#4-kql-query--analyze-logs)
- [ ] Set up alert rules, action groups and alert processing rules — [Alerts](05-monitoring-backup/05-log-analytics-kql.md#5-alerts-action-groups--alert-processing-rules)
- [ ] Configure and interpret monitoring of VMs, storage accounts and networks with Azure Monitor Insights — [Insights](05-monitoring-backup/05-log-analytics-kql.md#6-azure-monitor-insights-vms-storage-networks)
- [ ] Use Azure Network Watcher and Connection Monitor — [Network Watcher](05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor)

**Implement backup and recovery**
- [ ] Create a Recovery Services vault — [Vaults](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault)
- [ ] Create an Azure Backup vault — [Vaults](05-monitoring-backup/05-azure-backup-recovery.md#2-vaults-recovery-services-vault-vs-backup-vault)
- [ ] Create and configure a backup policy — [Policies](05-monitoring-backup/05-azure-backup-recovery.md#4-backup-policies)
- [ ] Perform backup and restore operations by using Azure Backup — [Backup & restore](05-monitoring-backup/05-azure-backup-recovery.md#5-backup-operations-azure-vms)
- [ ] Configure Azure Site Recovery for Azure resources — [Site Recovery](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure)
- [ ] Perform a failover to a secondary region by using Site Recovery — [Site Recovery](05-monitoring-backup/05-azure-backup-recovery.md#7-azure-site-recovery-azure-to-azure)
- [ ] Configure and interpret reports and alerts for backups — [Reports & alerts](05-monitoring-backup/05-azure-backup-recovery.md#6-backup-monitoring-alerts--reports)

### Labs
- [ ] Send Key Vault/storage resource logs and the Activity log to a Log Analytics workspace (diagnostic settings)
- [ ] Install AMA with a DCR on a VM, then write KQL for heartbeat, CPU and Windows events
- [ ] Create a metric alert, a log search alert and an activity log alert sharing one action group. Suppress them with an alert processing rule
- [ ] Create a Connection Monitor from a VM to an FQDN/port and read the topology. Run IP flow verify and next hop
- [ ] Back up a VM (Enhanced policy), then restore disks, restore as a new VM, and perform file-level recovery
- [ ] Replicate a VM with ASR to another region: test failover into an isolated VNet → cleanup → failover → commit → re-protect. Enable Backup Reports

### Practice
- [ ] Domain 5 practice test #1 — score: ___% · date: ______
- [ ] Domain 5 practice test #2 (≥ 80%) — score: ___% · date: ______
- [ ] Reviewed every missed question against the [cheatsheet §5](exam-traps-cheatsheet.md#5-monitor--maintain-1015)

---

## Final Exam Readiness

- [ ] Full-length practice exam #1 — score: ___% · date: ______
- [ ] Full-length practice exam #2 (≥ 80%) — score: ___% · date: ______
- [ ] Full-length practice exam #3 (≥ 85%, under timed conditions) — score: ___% · date: ______
- [ ] Re-read the whole [Exam Traps Cheatsheet](exam-traps-cheatsheet.md), including "Numbers to Memorize"
- [ ] Reviewed the README's Date-Sensitive Facts table (retirements and recent GA features)
- [ ] Checked the official study guide's change log for outline updates since April 17, 2026
- [ ] Practiced with the Microsoft Learn documentation open (it's allowed during the exam) and know how to search it quickly
- [ ] Every item in the Weak Topics Log below is re-tested and marked resolved
- [ ] Exam scheduled — date: ______ · Pearson VUE / online

---

## Weak Topics Log

Record every concept behind a missed practice question. Re-test it after 2–3 days, and mark it resolved only when you get it right without notes.

| Date | Domain | Topic / trap | Why I missed it | Section to review | Resolved |
|---|---|---|---|---|---|
| | | | | | ⬜ |
| | | | | | ⬜ |
| | | | | | ⬜ |

---

## Sources
- [Microsoft – Exam AZ-104 study guide (skills measured as of April 17, 2026)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Microsoft – Exam duration and experience (Microsoft Learn access during the exam)](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)
- [GitHub Docs – About task lists](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-tasklists)
- Skill-to-section mapping is based on the domain files of this repository. See their `## Sources` sections for the technical references.
