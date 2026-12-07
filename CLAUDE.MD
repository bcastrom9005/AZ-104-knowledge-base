# CLAUDE.md - AZ-104 Knowledge Base Agent

## Project Context
- **Goal:** Build an exhaustive, highly technical Markdown knowledge base for preparing the Microsoft Azure Administrator (AZ-104) certification.
- **Source Alignment:** Must strictly follow the official public **Microsoft AZ-104 Exam Study Guide / Skills Measured** outline as the structural backbone for domains and weights.
- **Constraint:** Microsoft Learn is explicitly rejected as the primary source because it lacks real-world edge cases, troubleshooting scenarios, CLI/PowerShell command nuances, and complex hybrid architectures. 
- **Target Audience:** A Cloud Operations Team Lead who needs deep architectural clarity, configuration rules, gotchas, and exam-focused traps.

## Technical Scope & Domains (Based on Official AZ-104 Syllabus)
> Weights per the official study guide, **"Skills measured as of April 17, 2026"**: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104

1. **Manage Azure identities and governance (20–25%):** Azure Entra ID (Hybrid Sync, PIM, Conditional Access), RBAC custom roles, Azure Policy, Management Groups, Subscriptions.
2. **Implement and manage storage (15–20%):** Storage Accounts (Redundancy types, Hierarchical Namespace, SAS tokens, Private endpoints, AzCopy, Lifecycle management).
3. **Deploy and manage Azure compute resources (20–25%):** ARM templates & Bicep, VMs (Sizing, Disks, Availability Sets/Zones, VMSS, Encryption at host, Move operations, Extensions), ACR, ACI, Container Apps, App Service Plans & App Service.
4. **Implement and manage virtual networking (15–20%):** VNets, VNet Peering (non-transitive behavior, service chaining), UDRs (User-Defined Routes), Load Balancer vs. Application Gateway vs. Azure Firewall, Private Endpoints vs. Service Endpoints, Azure DNS & Private DNS Zones.
5. **Monitor and maintain Azure resources (10–15%):** Log Analytics workspace queries (KQL), Azure Monitor alerts, Azure Backup (Recovery Services Vaults), Azure Site Recovery.

## File Generation Guidelines
- Output clean, well-formatted Markdown (`.md`).
- Focus heavily on **"Exam Traps"** (common exam pitfalls), **PowerShell / Azure CLI command snippets**, and **Architecture rules**.
- Keep explanations concise, structured with clear headings, tables for comparisons, and bullet points. Avoid filler text.
- End **every** `.md` file with a `## Sources` section listing the English references used (official product docs, Azure Architecture Center, GitHub repos, Tech Community / Azure Updates posts). Prefer product documentation and community sources over Microsoft Learn training modules.