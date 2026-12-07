# Private Endpoints vs. Service Endpoints (+ Private Link & DNS)

> **Exam domain:** Implement and manage virtual networking (**15–20%**, skills measured as of April 17, 2026) → *Configure secure access to virtual networks*.
> **Skills covered:** Configure service endpoints for Azure PaaS · Configure private endpoints for Azure PaaS. This topic also overlaps with Storage → *Configure storage account network access* (see [../02-storage-accounts/02storage-config-security.md](../02-storage-accounts/02storage-config-security.md)).

---

## 1. Head-to-Head Comparison

| Aspect | **Service Endpoint** | **Private Endpoint** (Private Link) |
|---|---|---|
| What it is | A subnet feature that **extends the VNet identity** to the PaaS service | A **NIC with a private IP** in your subnet, mapped to **one specific resource** (and sub-resource) |
| Destination IP | The service's **public IP** (traffic stays on the Microsoft backbone) | A **private IP from your VNet** |
| Source IP seen by the service | The VM's **private IP** (instead of a public IP) | The VM's private IP |
| Granularity | The **entire service type** in the region (all storage accounts) | **A single resource instance** (`stcontoso` blob) |
| Reachable from **on-premises** (VPN/ER) | ❌ No | ✅ Yes |
| Reachable from **peered VNets** | ❌ No. Firewall rules are per subnet, so each subnet must be enabled and allowed | ✅ Yes |
| Data exfiltration protection | Partial, with **Service Endpoint Policies** (Storage only) | ✅ Built in. It maps to a specific instance |
| DNS changes needed | ❌ None | ✅ **Yes**: a `privatelink.*` Private DNS zone or equivalent |
| Public endpoint | Remains, restricted via the firewall "Selected networks" setting | Can be **disabled entirely** (`publicNetworkAccess: Disabled`) |
| Cost | **Free** | **Per hour per endpoint + per GB** processed |
| Configured on | **Subnet** (`serviceEndpoints`) **+** a service firewall VNet rule | **Subnet** (consumes an IP) + approval on the resource |
| Cross-region | Storage: the **paired region** with `Microsoft.Storage`, **all regions** with `Microsoft.Storage.Global` | Any region (the PE and the resource can be in different regions) |

### Decision keywords
| Scenario | Answer |
|---|---|
| "Access from **on-premises over ExpressRoute/VPN** privately" | **Private endpoint** |
| "**Cheapest** way to restrict a storage account to a subnet" | **Service endpoint** |
| "Prevent data exfiltration to **other storage accounts**" | **Private endpoint**, or **Service Endpoint Policy** if the question insists on service endpoints |
| "Disable **all** public access to the SQL server" | **Private endpoint** + `publicNetworkAccess = Disabled` |
| "No DNS changes allowed" | **Service endpoint** |
| "Expose **your own** app behind a Standard LB to consumers in other tenants" | **Private Link service** |

---

## 2. Service Endpoints

### How it works
1. Enable the service endpoint on the **subnet** (`Microsoft.Storage`, `Microsoft.Sql`, `Microsoft.KeyVault`, `Microsoft.AzureCosmosDB`, `Microsoft.Web`, `Microsoft.ServiceBus`, `Microsoft.EventHub`, ...).
2. Azure injects **optimized system routes** (next hop `VirtualNetworkServiceEndpoint`) for that service's public prefixes.
3. On the **resource firewall** (for example Storage → Networking → *Enabled from selected virtual networks and IP addresses*), add a **VNet rule** for that subnet.

### Behaviors to know
- Enabling a service endpoint on a subnet causes a **brief connectivity interruption** while the routes update. Existing TCP sessions to that service may reset.
- After you enable it, traffic to the service uses a **private source IP**. Any **IP-based firewall rule** that allowed the VNet's **public NAT IP** stops matching, and access breaks unless you add a VNet rule.
- **On-premises traffic never uses a service endpoint.** It reaches the public endpoint and must be allowed by an **IP rule for its public NAT IP**. For ExpressRoute Microsoft peering, allow the NAT IPs as well.
- **Service Endpoint Policies** (Storage only): attach a policy to the subnet that allows **only specific storage accounts**. This prevents exfiltration to arbitrary accounts.
- A service endpoint **doesn't** let **peered VNets** or **on-premises** use it. Each consuming subnet needs its own endpoint plus a VNet rule.

```bash
# 1) Enable on the subnet
az network vnet subnet update -g rg-net --vnet-name vnet-spoke1 -n snet-app \
  --service-endpoints Microsoft.Storage Microsoft.KeyVault

# 2) Lock the storage account to that subnet
az storage account update -g rg-data -n stcontosodata --default-action Deny
az storage account network-rule add -g rg-data --account-name stcontosodata \
  --vnet-name vnet-spoke1 --subnet snet-app

# Optional: Service endpoint policy (allow only this one account)
az network service-endpoint policy create -g rg-net -n sep-allow-one
az network service-endpoint policy-definition create -g rg-net --policy-name sep-allow-one -n def1 \
  --service Microsoft.Storage --service-resources $(az storage account show -g rg-data -n stcontosodata --query id -o tsv)
az network vnet subnet update -g rg-net --vnet-name vnet-spoke1 -n snet-app --service-endpoint-policy sep-allow-one
```
```powershell
$vnet = Get-AzVirtualNetwork -Name vnet-spoke1 -ResourceGroupName rg-net
Set-AzVirtualNetworkSubnetConfig -VirtualNetwork $vnet -Name snet-app -AddressPrefix 10.1.1.0/24 `
  -ServiceEndpoint Microsoft.Storage | Set-AzVirtualNetwork

$subnet = (Get-AzVirtualNetwork -Name vnet-spoke1 -ResourceGroupName rg-net).Subnets |
          Where-Object Name -eq snet-app
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName rg-data -Name stcontosodata -DefaultAction Deny
Add-AzStorageAccountNetworkRule -ResourceGroupName rg-data -Name stcontosodata -VirtualNetworkResourceId $subnet.Id
```
> 🎯 **Trap:** `Set-AzVirtualNetworkSubnetConfig` **overwrites** the subnet configuration. If you omit `-AddressPrefix`, `-NetworkSecurityGroup` or `-RouteTable`, you can unintentionally drop settings. Always pass the existing values.

---

## 3. Private Endpoints

### Anatomy
- **Private endpoint**: a read-only **NIC** (`<pe-name>.nic.<guid>`) with a private IP from your subnet.
- **Target sub-resource (`groupId`)**: one PE serves **one sub-resource**.

| Service | Sub-resources (`groupId`) | Private DNS zone |
|---|---|---|
| Storage – Blob | `blob` | `privatelink.blob.core.windows.net` |
| Storage – ADLS Gen2 (HNS) | `dfs` | `privatelink.dfs.core.windows.net` |
| Storage – Files | `file` | `privatelink.file.core.windows.net` |
| Storage – Queue / Table / Static web | `queue` / `table` / `web` | `privatelink.queue...` / `privatelink.table...` / `privatelink.web...` |
| Azure SQL Database | `sqlServer` | `privatelink.database.windows.net` |
| Key Vault | `vault` | `privatelink.vaultcore.azure.net` |
| App Service / Functions | `sites` | `privatelink.azurewebsites.net` |
| Azure Container Registry | `registry` | `privatelink.azurecr.io` |
| Recovery Services vault (Backup) | `AzureBackup` | `privatelink.<geo>.backup.windowsazure.com` |

> 🎯 **Trap:** a storage account with **Blob and File** access needs **two private endpoints** (`blob` and `file`). An **ADLS Gen2** account needs **`dfs` and `blob`** endpoints, because some operations still use the blob endpoint.

### Connection approval
- **Automatic**: you have `Microsoft.<Provider>/<resource>/privateEndpointConnectionsApproval/action` on the target, typically as Owner or Contributor.
- **Manual**: cross-subscription or cross-tenant without permissions. The resource owner **approves** the request in *Networking → Private endpoint connections*. The state goes from `Pending` to `Approved`.

### Network policies on the PE subnet
- By default, **NSGs and UDRs are NOT applied** to private endpoints.
- To enforce NSG rules or UDRs on PE traffic, enable **`privateEndpointNetworkPolicies`** on the subnet (`Enabled`, `NetworkSecurityGroupEnabled` or `RouteTableEnabled`).
- A UDR that covers the PE IP with a **less specific** prefix still loses to the automatic **/32 PE route**. You need the network policy enabled for the UDR to win, or a matching /32.

```bash
STG_ID=$(az storage account show -g rg-data -n stcontosodata --query id -o tsv)

# 1) Private endpoint for blob
az network private-endpoint create -g rg-net -n pe-stcontoso-blob \
  --vnet-name vnet-hub --subnet snet-pe --private-connection-resource-id $STG_ID \
  --group-id blob --connection-name pec-stcontoso-blob

# 2) Private DNS zone + VNet link
az network private-dns zone create -g rg-dns -n privatelink.blob.core.windows.net
az network private-dns link vnet create -g rg-dns -z privatelink.blob.core.windows.net -n link-hub \
  -v $(az network vnet show -g rg-net -n vnet-hub --query id -o tsv) -e false

# 3) DNS zone group = automatic A-record lifecycle (create/delete with the PE)
az network private-endpoint dns-zone-group create -g rg-net --endpoint-name pe-stcontoso-blob \
  -n default --private-dns-zone privatelink.blob.core.windows.net --zone-name blob

# 4) Close the public door
az storage account update -g rg-data -n stcontosodata --public-network-access Disabled

# Enable NSG/UDR enforcement on the PE subnet
az network vnet subnet update -g rg-net --vnet-name vnet-hub -n snet-pe \
  --private-endpoint-network-policies Enabled
```
```powershell
$stg  = Get-AzStorageAccount -ResourceGroupName rg-data -Name stcontosodata
$conn = New-AzPrivateLinkServiceConnection -Name pec-stcontoso-blob -PrivateLinkServiceId $stg.Id -GroupId blob
$sub  = (Get-AzVirtualNetwork -Name vnet-hub -ResourceGroupName rg-net).Subnets | ? Name -eq snet-pe
New-AzPrivateEndpoint -Name pe-stcontoso-blob -ResourceGroupName rg-net -Location westeurope `
  -Subnet $sub -PrivateLinkServiceConnection $conn

$zone = New-AzPrivateDnsZone -ResourceGroupName rg-dns -Name privatelink.blob.core.windows.net
$cfg  = New-AzPrivateDnsZoneConfig -Name privatelink.blob.core.windows.net -PrivateDnsZoneId $zone.ResourceId
New-AzPrivateDnsZoneGroup -ResourceGroupName rg-net -PrivateEndpointName pe-stcontoso-blob `
  -Name default -PrivateDnsZoneConfig $cfg
```

---

## 4. DNS: Where Private Endpoints Actually Break

### The CNAME chain (understand it once and many questions get easier)
After you create a PE, **public DNS** returns:
```
stcontosodata.blob.core.windows.net
   CNAME → stcontosodata.privatelink.blob.core.windows.net
      ├─ (inside a VNet linked to privatelink zone) A → 10.0.5.4      ✅ private
      └─ (anywhere else)        CNAME → blob.xxx.store.core.windows.net → public IP
```
- Clients **always use the normal FQDN** (`stcontosodata.blob.core.windows.net`). **Never** connect to `*.privatelink.*` directly, because TLS certificates don't cover that name.
- Whether the client gets a private or public IP depends **only on which DNS resolves the `privatelink` hop**.

### Hybrid DNS pattern (on-premises → private endpoint)
```
On-prem client → On-prem DNS
   conditional forwarder: blob.core.windows.net → 10.0.6.4 (DNS Private Resolver inbound endpoint)
       → Azure DNS 168.63.129.16 → privatelink.blob.core.windows.net (linked to hub VNet) → 10.0.5.4
```
- Forward the **public zone** (`blob.core.windows.net`), **not** `privatelink.blob.core.windows.net`. On-premises resolution follows the public CNAME first.
- Link the `privatelink` zones to the **hub VNet**, where the resolver/forwarder lives. Spokes use the hub DNS (custom DNS = resolver inbound IP, or a forwarding ruleset).
- **Centralize** the `privatelink.*` zones in one connectivity subscription. **Azure Policy** (`DeployIfNotExists`) auto-creates the DNS zone groups. This is the Azure Landing Zone pattern.

### Troubleshooting runbook
```bash
# From the VM (Linux) or on-premises
nslookup stcontosodata.blob.core.windows.net
#  Expected: ... Aliases: stcontosodata.privatelink.blob.core.windows.net  Address: 10.0.5.4
#  Got a public IP?  -> DNS path broken (zone not linked to this VNet / no forwarder / wrong forwarder zone)

# Check the PE NIC IP and FQDN mapping
az network private-endpoint show -g rg-net -n pe-stcontoso-blob --query "customDnsConfigs"

# Check the connection state
az network private-endpoint-connection list --id $STG_ID -o table
```
| Symptom | Root cause | Fix |
|---|---|---|
| Resolves to a **public IP** from an Azure VM | The `privatelink.*` zone isn't **linked** to the VM's VNet, or the VNet uses custom DNS that doesn't forward to 168.63.129.16 | Link the zone, or fix the forwarders |
| Resolves to a **public IP** from on-premises | No conditional forwarder, or the forwarder points to the wrong zone | Forward `blob.core.windows.net` to the resolver inbound endpoint |
| Resolves to the private IP, but there's **no connection** | An NSG (with network policies enabled) blocks it, an NVA has asymmetric routing, or the connection is **Pending** | Approve the connection, or check NSG/UDR |
| `403 AuthorizationFailure` from **outside** the VNet | Expected: `publicNetworkAccess = Disabled` | Use the PE path, or allow a specific IP |
| Works for blob but **not Azure Files (SMB 445)** | There's only a `blob` PE | Add a `file` PE + the `privatelink.file` zone. Also check that the ISP doesn't block 445 for public access |
| Stale A record after you delete the PE | The record was created manually, without a DNS zone group | Use **DNS zone groups** |
| Two zones with the **same `privatelink` name** in different RGs, both linked | A VNet **can't link two zones with the same name** | Consolidate into one central zone |

---

## 5. Private Link Service (provider side)

- It exposes **your own service** (behind a **Standard internal LB**) privately to consumers. They create a **private endpoint** that targets your Private Link service alias.
- Traffic is **NAT'd**. The provider sees a NAT IP from the PLS subnet, unless **TCP Proxy v2** is enabled to pass the client IP.
- Requires a **Standard LB** (Basic isn't supported). Disable `privateLinkServiceNetworkPolicies` on the PLS NAT subnet.
- Visibility and auto-approval are controlled by **subscription lists**.

```bash
az network vnet subnet update -g rg-prov --vnet-name vnet-prov -n snet-pls --disable-private-link-service-network-policies true
az network private-link-service create -g rg-prov -n pls-api --vnet-name vnet-prov --subnet snet-pls \
  --lb-name ilb-api --lb-frontend-ip-configs fe-api -l westeurope
```

---

## 6. Consolidated Exam Traps

1. **"Access a storage account from on-premises privately"** → **Private endpoint** (a service endpoint won't work across VPN/ER).
2. **"Subnet A has a service endpoint, and a VM in peered VNet B can't reach the storage"** → by design. Enable the endpoint on B's subnet **and** add a VNet rule, or use a PE.
3. **"Storage firewall allows VNet1/subnet1, and an admin in the portal at home gets 403 on blob listing"** → the data plane is blocked from the public Internet. Add the client IP or use the PE path. Management plane operations, such as viewing account properties, still work.
4. **"Minimum number of private endpoints for Blob + Files + Queue"** → **3**, one per sub-resource.
5. **"Must NOT require DNS changes"** → **Service endpoint**.
6. **"After enabling a service endpoint, Azure VMs lost access to a storage account that allowed their public NAT IP"** → the VMs now reach the service with their **private source IP**, so the IP rule stops matching. Add a **VNet rule** for the subnet.
7. **"Apply NSG rules to traffic to a PE"** → set **`privateEndpointNetworkPolicies`** on the subnet.
8. **"Allow trusted Azure services (Backup, Monitor, Event Grid) through the storage firewall"** → the exception checkbox **"Allow Azure services on the trusted services list"**, or **resource instance rules** for specific resource IDs.
9. **"A private endpoint must be in the same region as the resource"** → **False**. It must be in the **same region as its VNet**.
10. **"Same subscription required for PE and resource"** → **False**. Cross-subscription and cross-tenant work (with manual approval).

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Virtual network service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)
- [Service endpoint policies](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoint-policies-overview)
- [What is a private endpoint?](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)
- [Private endpoint DNS zone values (privatelink.* per service)](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
- [Private endpoint DNS integration scenarios (hybrid, Private Resolver)](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration)
- [Manage network policies for private endpoints](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy)
- [Azure Storage network security (firewall, trusted services, resource instances)](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security)
- [Cloud Adoption Framework – Private Link and DNS integration at scale](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/private-link-and-dns-integration-at-scale)
- [GitHub – dmauser/PrivateLink (Private Link DNS integration scenarios and labs)](https://github.com/dmauser/PrivateLink)
