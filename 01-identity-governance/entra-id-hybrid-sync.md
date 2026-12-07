# Microsoft Entra ID: Users, Groups, Licenses, External Users, SSPR & Hybrid Identity

> **Exam domain:** Manage Azure identities and governance (**20–25%**, skills measured as of April 17, 2026).
> **Official skills covered:** Create users and groups · Manage user and group properties · Manage licenses in Microsoft Entra ID · Manage external users · Configure self-service password reset (SSPR).
> **Scenario context (not listed verbatim in the current outline, but used in question stems):** Hybrid identity (Entra Connect / Cloud Sync), PIM, Conditional Access, Entra roles vs Azure RBAC. These are marked 🔶.

---

## 0. Tooling Note (PowerShell has changed)

| Module | Status | Use instead |
|---|---|---|
| `AzureAD` / `AzureADPreview` | **Retired** | **Microsoft Graph PowerShell** (`Microsoft.Graph.*`, `*-Mg*` cmdlets) |
| `MSOnline` (`*-Msol*`) | **Retired** | Microsoft Graph PowerShell |
| `Az.Resources` (`New-AzADUser`, `New-AzADGroup`) | Supported, but limited | Fine for basic user/group CRUD |
| Azure CLI `az ad ...` | Supported, but limited | Basic users, groups and apps. **No license or invitation commands**, so use `az rest` against Graph |

> 🎯 Exam stems may still show old `*-AzureAD*` or `*-Msol*` cmdlets. Recognize them, but expect `*-Mg*` in newer questions.

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All","Group.ReadWrite.All","Directory.ReadWrite.All"
```

---

## 1. Users

### User types
| Dimension | Values |
|---|---|
| **Source of authority** | **Cloud-only** (created in Entra) · **Synced** (Windows Server AD via Connect/Cloud Sync) · **External** (B2B guest from another tenant or a social/email identity) |
| **UserType** | **Member** · **Guest**. UserType controls default permissions and isn't the same as the source. An external user can be a Member, and you can convert a guest to a member |

### Rules
- **Synced users**: attributes owned by on-premises AD (name, UPN, department...) **can't be edited in Entra**. Change them in AD and let sync run. The portal greys them out.
- **UPN** must use a **verified domain** in the tenant, or the `*.onmicrosoft.com` default.
- **Deleted users** are **soft-deleted for 30 days**. They're restorable with the same object ID, licenses and group memberships, and **permanently deleted** after 30 days or by a manual purge.
- **Bulk operations** (portal): bulk create, bulk invite, bulk delete, and download users with a **CSV template**. These run as asynchronous jobs, and their results are downloadable.
- **Usage location** is **required before a license can be assigned directly**.

```bash
az ad user create --display-name "Ana Ruiz" --user-principal-name ana.ruiz@contoso.com \
  --password '<TempP@ss1!>' --force-change-password-next-sign-in true
az ad user update --id ana.ruiz@contoso.com --set department=Finance
az ad user list --filter "department eq 'Finance'" --query "[].userPrincipalName" -o tsv
az ad user delete --id ana.ruiz@contoso.com
```
```powershell
# Microsoft Graph PowerShell
$pw = @{ Password = '<TempP@ss1!>'; ForceChangePasswordNextSignIn = $true }
New-MgUser -DisplayName "Ana Ruiz" -UserPrincipalName ana.ruiz@contoso.com -MailNickname anaruiz `
  -AccountEnabled -PasswordProfile $pw -UsageLocation ES -Department Finance

Update-MgUser -UserId ana.ruiz@contoso.com -JobTitle "Controller"

# Restore a soft-deleted user
Get-MgDirectoryDeletedItemAsUser | Select-Object Id, DisplayName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId <objectId>

# Az module alternative
New-AzADUser -DisplayName "Luis Gil" -UserPrincipalName luis.gil@contoso.com -MailNickname luisgil `
  -Password (ConvertTo-SecureString '<TempP@ss1!>' -AsPlainText -Force)
```

---

## 2. Groups

### Group types × membership types
| | **Assigned** | **Dynamic user** | **Dynamic device** |
|---|---|---|---|
| **Security group** | ✅ | ✅ | ✅ |
| **Microsoft 365 group** | ✅ | ✅ | ❌ (M365 groups **can't contain devices**) |

| Feature | Security group | Microsoft 365 group |
|---|---|---|
| Purpose | Access to resources (RBAC, apps, licensing, policies) | Collaboration: shared mailbox, calendar, SharePoint, Teams |
| Members | Users, devices, service principals, **other groups (nesting)** | **Users only**. No nested groups, no devices |
| Mail-enabled | Optional | Always |
| Deleted group | **Hard-deleted** (classic rule; recreate it) | **Soft-deleted 30 days**, restorable |

### Dynamic membership
- Requires **Entra ID P1** (or a bundle that includes it, such as M365 E3/E5 or Business Premium) for **each unique user** in a dynamic group.
- A rule targets **either users or devices**, never both.
- You **can't manually add or remove members** in a dynamic group. Change the attribute or the rule.
- Processing is **asynchronous**: minutes to hours in large tenants. Check the **Dynamic membership processing status** on the group.
- You can change a group from **Assigned to Dynamic** (existing members are re-evaluated and may be removed) or from Dynamic to Assigned (current members are frozen).

```text
# User rules
(user.department -eq "Sales") -and (user.country -eq "Spain")
(user.jobTitle -contains "Engineer") -or (user.jobTitle -startsWith "Dev")
(user.userType -eq "Guest")
(user.accountEnabled -eq true) -and (user.employeeId -ne null)
user.memberOf -any (group.objectId -in ['<groupId1>','<groupId2>'])      # groups of groups

# Device rules
(device.deviceOSType -eq "Windows") -and (device.deviceOSVersion -startsWith "10.0.22")
(device.managementType -eq "MDM")
```

### Role-assignable groups (for Entra roles)
- `isAssignableToRole = true` **can only be set at creation**, and it **can't be changed later**.
- The group **can't be dynamic**, and it **can't be nested** inside another role-assignable group.
- Only **Global Admin / Privileged Role Admin** can manage membership. This prevents privilege escalation by group owners.

```bash
az ad group create --display-name sg-finance --mail-nickname sg-finance
az ad group member add --group sg-finance --member-id $(az ad user show --id ana.ruiz@contoso.com --query id -o tsv)
az ad group member list --group sg-finance --query "[].userPrincipalName" -o tsv
az ad group owner add --group sg-finance --owner-object-id <objectId>
```
```powershell
# Dynamic security group (Graph)
New-MgGroup -DisplayName "dyn-sales-es" -MailEnabled:$false -MailNickname "dyn-sales-es" -SecurityEnabled `
  -GroupTypes "DynamicMembership" `
  -MembershipRule '(user.department -eq "Sales") -and (user.country -eq "Spain")' `
  -MembershipRuleProcessingState "On"

New-MgGroupMember -GroupId <groupId> -DirectoryObjectId <userId>
New-AzADGroup -DisplayName sg-ops -MailNickname sg-ops     # Az module
```

### ⚠️ Exam traps
- "Automatically add **devices** running Windows to a group used by Teams" → **impossible**. M365 groups can't hold devices. Use a **security group** with a dynamic device rule.
- "Mix users and devices in one dynamic group" → **impossible**.
- "Add user X manually to a dynamic group" → **impossible**. Fix the attribute.
- "A group must be assignable to Entra roles, and it already exists" → **create a new group** with `isAssignableToRole`.
- "Nest a group inside an M365 group" → **not supported**.
- "Dynamic group membership, minimum license" → **Entra ID P1**.

---

## 3. Licenses

### Assignment methods
| Method | Details |
|---|---|
| **Direct** | Per user: portal, Graph `Set-MgUserLicense`. **Usage location required** |
| **Group-based licensing** | Assign the license to a **security group** (or a mail-enabled security / M365 group). Members inherit it. Requires **P1** (or E3/E5, Business Premium...). **Nested group members don't inherit** licenses; only direct members do |

- **Disable individual service plans** within a SKU, for example E5 without Exchange Online.
- An **inherited** license **can't be removed from the user directly**. Remove the user from the group, or change the group's assignment.
- A user can hold the same license **directly and inherited**. Removing one keeps the other, which is a common cleanup gotcha.
- With group-based licensing, if a user has no usage location, the **tenant's country** is used.

### Group licensing error states (portal: group → Licenses → "users with errors")
| Error | Cause | Fix |
|---|---|---|
| **CountViolation** | **Not enough licenses** purchased | Buy more or remove assignments, then **Reprocess** |
| **MutuallyExclusiveViolation** | Conflicting service plans, such as two Exchange plans | Disable the conflicting plan in one assignment |
| **DependencyViolation** | A required service plan is missing | Enable the dependent plan |
| **UsageLocationNotAllowed** | The service isn't available in the user's country | Change the usage location, or exclude the service |
| **ProxyAddressConflict** | Duplicate SMTP address in Exchange | Resolve the duplicate |

```powershell
Get-MgSubscribedSku | Select-Object SkuPartNumber, SkuId, ConsumedUnits, @{n='Enabled';e={$_.PrepaidUnits.Enabled}}

$e5 = Get-MgSubscribedSku | Where-Object SkuPartNumber -eq 'SPE_E5'
Update-MgUser -UserId ana.ruiz@contoso.com -UsageLocation ES          # required first for direct assignment
Set-MgUserLicense -UserId ana.ruiz@contoso.com -AddLicenses @(@{ SkuId = $e5.SkuId }) -RemoveLicenses @()

# Which licenses are inherited vs direct?
(Get-MgUser -UserId ana.ruiz@contoso.com -Property LicenseAssignmentStates).LicenseAssignmentStates |
  Select-Object SkuId, AssignedByGroup, State, Error
```
```bash
# No native az command for licenses -> Graph via az rest
az rest --method POST --uri "https://graph.microsoft.com/v1.0/users/ana.ruiz@contoso.com/assignLicense" \
  --body '{"addLicenses":[{"skuId":"<skuId>"}],"removeLicenses":[]}'
```

### Entra ID editions (what unlocks what)
| Feature | Free | **P1** | **P2** |
|---|---|---|---|
| Users/groups, basic SSO, MFA via security defaults | ✅ | ✅ | ✅ |
| Self-service password **change** (cloud users) | ✅ | ✅ | ✅ |
| **SSPR reset for cloud users** + **password writeback** (hybrid) | ❌ | ✅ | ✅ |
| **Dynamic groups**, **group-based licensing** | ❌ | ✅ | ✅ |
| **Conditional Access** | ❌ | ✅ | ✅ |
| Administrative units | ❌ | ✅ | ✅ |
| **PIM**, **Identity Protection** (risk-based CA), access reviews | ❌ | ❌ | ✅ (or **Entra ID Governance**) |

---

## 4. External Users (B2B Collaboration)

### Concepts
- **B2B collaboration**: the external user gets a **guest object** in your tenant (UserType = Guest by default) and authenticates **with their home identity provider** (their Entra tenant, a Microsoft account, Google, or an email one-time passcode).
- **Redemption**: the invitation is accepted through the email link or **direct link** (`myapps`/app URL). Before redemption the state is **PendingAcceptance**.
- **B2B direct connect**: Teams shared channels. There's **no guest object**, and it's controlled by **cross-tenant access settings**.
- **Billing**: the **MAU model**. The first **50,000 MAU** per month of external identities are free for P1/P2 features. The tenant must be **linked to an Azure subscription**.

### External collaboration settings (Entra → External Identities)
| Setting | Options |
|---|---|
| **Guest user access** | Same as members · **Limited** (default: can't enumerate users and groups) · **Most restrictive** (only their own objects) |
| **Guest invite settings: who can invite** | Anyone in the org, including guests · Members and users with specific admin roles · **Only users assigned to specific admin roles** (e.g., **Guest Inviter**) · No one |
| **Collaboration restrictions** | Allow invitations to **any domain** · **Deny list** of domains · **Allow list only** |
| **Self-service sign-up** via user flows | Enable/disable |

### Cross-tenant access settings
- **Inbound/outbound** defaults plus **per-organization** overrides by tenant ID or domain.
- **Trust settings**: **trust MFA**, **compliant device** and **hybrid-joined** claims from the partner tenant. This avoids double MFA prompts for guests.
- **Cross-cloud** settings for Azure Government and China.

```powershell
New-MgInvitation -InvitedUserEmailAddress partner@fabrikam.com -InvitedUserDisplayName "Partner Fabrikam" `
  -InviteRedirectUrl "https://myapps.microsoft.com" -SendInvitationMessage:$true

# Convert guest -> member (UserType change)
Update-MgUser -UserId <guestObjectId> -UserType Member

# List guests not yet redeemed
Get-MgUser -Filter "userType eq 'Guest'" -Property DisplayName,Mail,ExternalUserState |
  Where-Object ExternalUserState -eq 'PendingAcceptance'
```
```bash
az rest --method POST --uri https://graph.microsoft.com/v1.0/invitations \
  --body '{"invitedUserEmailAddress":"partner@fabrikam.com","inviteRedirectUrl":"https://myapps.microsoft.com","sendInvitationMessage":true}'
```

### ⚠️ Exam traps
- "Prevent users from inviting guests from `gmail.com` while still allowing partners" → **collaboration restrictions** with a **deny list** (or an allow list).
- "Only specific people may invite guests" → set who can invite to "**only users assigned to specific admin roles**" and give those people the **Guest Inviter** role.
- "Guests must not see the directory's user list" → guest access **Limited** (the default) or **Most restrictive**.
- "A guest needs access to an Azure resource group" → assign an **Azure RBAC role** to the **guest object** at the RG scope. Guests can hold RBAC roles.
- "Partner users get MFA twice" → in **cross-tenant access**, set inbound **trust MFA** from that partner.
- "Bulk invite 300 partner users" → portal **Bulk invite** (CSV) or a Graph script.

---

## 5. Self-Service Password Reset (SSPR)

### Configuration blades (Entra → Protection → Password reset)
| Setting | Details |
|---|---|
| **SSPR enabled** | **None** · **Selected** (scoped to a group) · **All** |
| **Authentication methods** | Number required: **1 or 2**. Available methods: mobile app notification, mobile app code, email, mobile phone (SMS/call), office phone, **security questions** (min 3 to register, min 3 to reset, from a pool of 3–5) |
| **Registration** | Require users to register at sign-in (Yes/No) · **Days before re-confirming** (default **180**, 0 = never) |
| **Notifications** | Notify users on password reset · **Notify all admins when other admins reset their password** |
| **Customization** | Helpdesk link or email |
| **On-premises integration** | **Password writeback** (needs Entra Connect or Cloud Sync, plus P1) · Allow users to unlock accounts without resetting |

### Rules
- **Administrators** (any Entra admin role) are **always enabled for SSPR** with a **strong two-gate policy**: **two methods**, **no security questions**. You can't relax this with the user SSPR settings.
- **Security questions** can't be used by admins. They're also the least secure method, so use them as a third option only.
- SSPR on **synced users** requires **password writeback**, or the reset fails because AD is the source of authority.
- **Licenses:** SSPR **reset** for cloud users needs **P1** (or M365 Business Premium...). Password **change** is free.
- **Authentication methods policy**: since **30 Sep 2025**, methods are **no longer managed** in the **legacy MFA/SSPR policies**. Migrate to the **unified Authentication methods policy**. Security questions are the exception and stay in the SSPR settings.
- **Combined registration**: users register MFA and SSPR methods once at `https://aka.ms/mysecurityinfo`.

```powershell
# Check which users have registered methods (Graph reports)
Get-MgReportAuthenticationMethodUserRegistrationDetail |
  Select-Object UserPrincipalName, IsSsprRegistered, IsSsprEnabled, IsSsprCapable, IsMfaRegistered
```

### Troubleshooting SSPR
| Symptom | Cause |
|---|---|
| "Your account is not enabled for password reset" | The user isn't in the **Selected** group, or SSPR is None |
| Synced user's reset fails: "We're sorry, we cannot reset your password at this time" | **Password writeback** is disabled, or the Connect sync account lacks the **Reset password** permission on the AD OU |
| The new password is rejected | **On-premises AD password policy** (history, complexity, minimum age) or **Entra Password Protection** banned list |
| An admin can't use security questions | By design (two-gate policy) |
| Users are never prompted to register | "Require users to register when signing in" is **No** |

### ⚠️ Exam traps
- "Enable SSPR only for the Finance department" → **Selected** + a (dynamic) **group** of Finance users.
- "Users must use two methods" → set the number of methods required to **2**.
- "Hybrid users must reset their AD password from the cloud" → enable **password writeback** in Entra Connect/Cloud Sync (P1).
- "Make admins use security questions" → **not possible**.
- "Minimum license for SSPR with writeback" → **Entra ID P1**.

---

## 6. 🔶 Hybrid Identity: Entra Connect Sync vs. Cloud Sync

| | **Entra Connect Sync** | **Entra Cloud Sync** |
|---|---|---|
| Architecture | **Full sync engine on a Windows Server** (SQL LocalDB / SQL Server) | **Lightweight provisioning agents** on-premises. The engine runs **in the cloud** |
| High availability | **One active server** + **staging-mode** server(s) for failover | **Multiple active agents** (built-in HA) |
| Disconnected / multi-forest (M&A) | Complex | ✅ Designed for it |
| **Device objects** (Hybrid Entra join) | ✅ | ❌ (use Connect Sync) |
| Exchange hybrid writeback, advanced attribute customization | ✅ | Limited |
| PHS | ✅ | ✅ |
| PTA / Federation configuration | ✅ (via the wizard) | Separate (PTA agent / AD FS) |
| Password writeback | ✅ | ✅ |
| Strategic direction | Legacy, maintained. Microsoft is phasing customers toward Cloud Sync, and minimum versions are enforced | **Microsoft's recommended path** for new deployments |

> Connect Sync builds must stay on a **supported 2.x version**. Microsoft has announced mandatory minimum versions and a phased transition toward Cloud Sync. **Check the version-history page** for the current minimum before the exam.

### Authentication methods
| Method | How | Pros / cons |
|---|---|---|
| **Password Hash Sync (PHS)** ⭐ | A hash of the AD password hash syncs to Entra, and Entra authenticates | Simplest. Works if on-premises is down. **Required for leaked-credential detection** (Identity Protection). Recommended default |
| **Pass-through Authentication (PTA)** | Entra forwards sign-in to **on-premises PTA agents**, which validate against AD | On-premises policies (logon hours, disabled accounts) apply instantly. **If all agents are down, there's no sign-in**. Deploy **≥3 agents** |
| **Federation (AD FS)** | Entra redirects to on-premises AD FS | Smartcards and third-party MFA. **Most complex**. Microsoft recommends migrating to PHS |
| **Seamless SSO** | Kerberos-based silent sign-in for domain-joined PCs | Pair it with PHS or PTA |

### Connect Sync operations
- The sync scheduler runs a **delta sync every 30 minutes** by default.
- **Filtering**: by **domain**, **OU**, **group** (pilot only) or **attribute**.
- **Prevent accidental deletes**: on by default, with a threshold of **500** deletions per cycle. Over the threshold, the export stops until an admin acts.
- **Source anchor** = `ms-DS-ConsistencyGuid` (objectGUID-based). It's used for **hard match**.
- **Soft match** on **UPN/proxyAddresses** links existing cloud users to on-premises users. Soft match is blocked by default for **admin-role accounts**.
- **Staging mode**: the server imports and syncs but **doesn't export**. Use it for HA, upgrades and config validation, and switch it to active during a failover.
- **Required permissions**: an **Entra Hybrid Identity Administrator** (or Global Admin) for setup, and **AD Enterprise Admin** for express settings.

```powershell
# On the Entra Connect server
Import-Module ADSync
Get-ADSyncScheduler                                   # interval, staging mode, next run
Start-ADSyncSyncCycle -PolicyType Delta               # sync changes now
Start-ADSyncSyncCycle -PolicyType Initial             # full sync (after filtering/rule changes)
Set-ADSyncScheduler -SyncCycleEnabled $false          # pause during maintenance
Get-ADSyncConnectorRunStatus
```

### ⚠️ Exam traps
- "Users must still sign in if on-premises AD is unavailable" → **PHS**.
- "Enforce on-premises **logon hours** at sign-in time" → **PTA** (or federation).
- "Detect leaked credentials" → requires **PHS**.
- "A new user created in AD doesn't appear in Entra yet" → wait **up to 30 minutes**, or run `Start-ADSyncSyncCycle -PolicyType Delta`.
- "Sync 4 disconnected forests after an acquisition, with minimal on-premises infrastructure" → **Cloud Sync**.
- "Hybrid Entra join of devices" → requires **Connect Sync** (device objects).
- "Two Entra Connect servers both active for the same tenant" → **not supported**. Use **one active + staging**.
- "Changed the OU filter, but objects didn't sync" → run a **full (Initial)** sync.

---

## 7. 🔶 Entra Roles vs. Azure RBAC, PIM and Conditional Access (scenario context)

### Two separate permission systems
| | **Entra roles** | **Azure RBAC roles** |
|---|---|---|
| Controls | Entra objects: users, groups, apps, licenses, domains | **Azure resources**: MGs, subscriptions, RGs, resources |
| Examples | Global Administrator, User Administrator, Groups Administrator, Helpdesk Administrator, License Administrator, Guest Inviter, Privileged Role Administrator | Owner, Contributor, Reader, User Access Administrator, VM Contributor |
| Scope | Tenant, **administrative unit**, or app | MG / subscription / RG / resource |
| Bridge | A **Global Admin** can **elevate access** (Entra → Properties → "Access management for Azure resources") to become **User Access Administrator at the root scope `/`** | — |

> 🎯 "A Global Administrator can't see any subscription" → by design. Use **elevate access**, then assign the needed RBAC role and **turn elevation off**.
> 🎯 "Reset passwords for non-admin users only, least privilege" → **Helpdesk Administrator** (or Password Administrator). "Manage users in the Spain office only" → **User Administrator scoped to an administrative unit** (P1).

### Privileged Identity Management (PIM): needs P2 / Entra ID Governance
- **Eligible** vs **active** assignments. Eligible users **activate** just in time (JIT) for a limited duration.
- Activation settings: **max duration** (1–24 h), require **MFA**, require **justification** and a ticket, require **approval**. Notifications go to admins.
- It covers **Entra roles**, **Azure resource roles** (MG/subscription/RG/resource) and **PIM for Groups** (membership/ownership).
- **Access reviews** recertify periodically and can auto-remove access when reviewers don't respond.

### Conditional Access: needs P1
- **Signals → decision → enforcement**: *If* users/groups + target resources (apps) + conditions (sign-in risk/user risk (P2), device platform, **locations / named locations**, client apps, device filters) *then* **grant** (block, require **MFA** / **authentication strength**, **compliant** or **hybrid-joined** device, approved app, terms of use) or **session** controls (sign-in frequency, app-enforced restrictions, Defender for Cloud Apps).
- **Report-only mode** lets you test policies. The **What If** tool simulates a sign-in.
- **Always exclude break-glass (emergency access) accounts.**
- **Security defaults** and Conditional Access are **mutually exclusive**. You must disable security defaults to use CA.
- **Mandatory Azure MFA** (Microsoft-enforced): phase 1 covered the **Azure portal**, Entra and Intune admin centers. Phase 2 extends to **Azure CLI, PowerShell, REST/IaC create/update/delete** operations. **Workload identities** (service principals, managed identities) are **not affected**, so automation should use them instead of user accounts.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Microsoft Graph PowerShell overview](https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview)
- [Dynamic membership rules for groups](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
- [Use Microsoft Entra groups to manage role assignments (role-assignable groups)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept)
- [What is group-based licensing?](https://learn.microsoft.com/en-us/entra/fundamentals/concept-group-based-licensing)
- [Identify and resolve license assignment problems for a group](https://learn.microsoft.com/en-us/entra/identity/users/licensing-groups-resolve-problems)
- [B2B collaboration overview](https://learn.microsoft.com/en-us/entra/external-id/what-is-b2b)
- [Configure external collaboration settings](https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure)
- [Cross-tenant access overview](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview)
- [How SSPR works](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [SSPR policies and restrictions (administrator two-gate policy)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-policy)
- [Migrate MFA and SSPR policy settings to the Authentication methods policy](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-methods-manage)
- [Message center MC1325414 – SSPR will require registered authentication methods](https://mc.merill.net/message/MC1325414)
- [Entra Connect Sync to Cloud Sync decision guide](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide)
- [What is Microsoft Entra Cloud Sync?](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync)
- [Entra Connect version release history](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history)
- [Choose the right authentication method (PHS/PTA/Federation)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn)
- [Entra Connect Sync scheduler](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-sync-feature-scheduler)
- [Elevate access to manage all Azure subscriptions and management groups](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin)
- [What is Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Planning for mandatory MFA for Azure](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication)
- [Petri – Microsoft Entra Connect vs. Microsoft Entra Cloud Sync](https://petri.com/microsoft-entra-connect-vs-microsoft-entra-cloud-sync/)
