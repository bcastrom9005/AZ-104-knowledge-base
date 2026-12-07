# VNets, Peering, Routing (UDR) & Network Security

> **Exam domain:** Implement and manage virtual networking (**15–20%**, skills measured as of April 17, 2026).
> **Skills covered:** Create/configure VNets & subnets · Create/configure VNet peering · Configure public IPs · Configure UDRs · Troubleshoot network connectivity · Create/configure NSGs & ASGs · Evaluate effective security rules · Implement Azure Bastion · Service/private endpoints (see [04-private-endpoints-vs-service-endpoints.md](04-private-endpoints-vs-service-endpoints.md))

---

## 1. Virtual Network & Subnet Fundamentals

### Architecture rules
- A VNet belongs to **one region** and **one subscription**. A VNet can span **all Availability Zones** in its region without extra configuration.
- Address space: RFC 1918 is recommended, but **any range works** (including public ranges, which then become unreachable on the Internet from that VNet). You **cannot** use `224.0.0.0/4` (multicast), `255.255.255.255/32`, `127.0.0.0/8`, `169.254.0.0/16` or `168.63.129.16/32`.
- A VNet can have **multiple non-contiguous address spaces**. Subnets must fall inside one of them and **cannot overlap**.
- Smallest subnet is **/29** for IPv4 (8 addresses − 5 reserved = **3 usable**).
- Subnets **can** be resized only if **no resources** use addresses outside the new range. In practice, delete or move the NICs first.

### The 5 reserved IPs per subnet (classic exam question)
For subnet `10.0.1.0/24`:

| Address | Purpose |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | Default gateway (reserved by Azure) |
| `10.0.1.2`, `10.0.1.3` | Azure DNS IP mapping to the VNet space |
| `10.0.1.255` | Broadcast (Azure has no broadcast, but the address is still reserved) |

➡️ A `/24` gives **251** usable IPs, not 254. A `/28` gives **11**, not 14.

### Special-purpose subnets (exact names and minimum sizes)

| Subnet name (case-sensitive) | Used by | Min. size | Notes |
|---|---|---|---|
| `GatewaySubnet` | VPN / ExpressRoute gateway | /29 (use **/27** or larger) | No NSG (not supported). Avoid UDR `0.0.0.0/0` here |
| `AzureBastionSubnet` | Azure Bastion | **/26** | No UDR support. NSG allowed only with the specific required rules |
| `AzureFirewallSubnet` | Azure Firewall | **/26** | `0.0.0.0/0` route must point to `Internet` unless you use forced tunneling |
| `AzureFirewallManagementSubnet` | Firewall forced tunneling / Basic SKU | **/26** | Required for forced tunneling and for the Basic SKU |
| `RouteServerSubnet` | Azure Route Server | **/26** | |
| *(any name)* delegated | App Gateway v2 | /24 recommended | Dedicated: only App Gateways in it |

### ⚠️ Exam traps
- "How many VMs fit in a /28?" → **11**.
- Trying to name the Bastion subnet `BastionSubnet` → deployment fails. It must be `AzureBastionSubnet`.
- You **cannot move a VM to another VNet**. You redeploy it, for example by recreating it from its disks. You **can** move a NIC to another **subnet in the same VNet**.
- Changing a VM's VNet needs a redeploy. Changing its **subnet within the same VNet** is only a NIC IP configuration change. Expect the private IP to change, because a static IP must be free in the new subnet.

### CLI / PowerShell
```bash
# CLI: VNet + subnet
az network vnet create -g rg-net -n vnet-hub --address-prefixes 10.0.0.0/16 \
  --subnet-name snet-mgmt --subnet-prefixes 10.0.1.0/24 -l westeurope

az network vnet subnet create -g rg-net --vnet-name vnet-hub -n GatewaySubnet \
  --address-prefixes 10.0.255.0/27

# Add a second address space
az network vnet update -g rg-net -n vnet-hub --address-prefixes 10.0.0.0/16 10.100.0.0/16
```
```powershell
# PowerShell: the "get → modify in memory → Set" pattern (very common in exam snippets)
$vnet = Get-AzVirtualNetwork -Name vnet-hub -ResourceGroupName rg-net
Add-AzVirtualNetworkSubnetConfig -Name snet-app -AddressPrefix 10.0.2.0/24 -VirtualNetwork $vnet
$vnet | Set-AzVirtualNetwork      # <-- without this, NOTHING is persisted
```
> 🎯 **Trap:** In PowerShell, `Add-AzVirtualNetworkSubnetConfig` changes only the **local object**. A question that "forgets" `Set-AzVirtualNetwork` describes a change that never reaches Azure.

---

## 2. Public IP Addresses

| Feature | Standard SKU | Basic SKU |
|---|---|---|
| Status | Current | **Retired 30 Sep 2025** |
| Allocation | **Static only** | Static / Dynamic |
| Inbound default | **Closed** (an NSG must allow traffic) | Open |
| Availability Zones | Zonal / **zone-redundant** | No |
| Works with | Standard LB, NAT GW, App GW v2, Firewall, Bastion | Basic LB |

- **Public IP prefix**: a contiguous block (for example /28) of static Standard IPs. Useful for allow-listing at partners.
- A Standard public IP **cannot** be attached to a Basic LB, and SKUs must **match** across LB and public IP.
- Moving a public IP to another region is not supported. You recreate it, and the address changes.

### Default outbound access: retired, and exam-relevant
- Historically a VM without an explicit outbound method got an **implicit, unstable public SNAT IP**.
- **Since 31 March 2026**, **new VNets** create subnets as **private subnets by default** (`defaultOutboundAccess: false`). VMs there have **no Internet egress** until you add an explicit outbound method.
- Existing VNets keep their behavior unless you change the subnet.
- Exception: a VM in a private subnet can still reach **Azure Storage in the same region**.
- **Explicit outbound methods, in precedence order:**
  1. **NAT Gateway** on the subnet (recommended, and it wins over the others)
  2. Instance-level public IP on the NIC
  3. Standard LB **outbound rules**
  4. *(Azure Firewall / NVA via UDR `0.0.0.0/0`)*

```bash
az network public-ip create -g rg-net -n pip-natgw --sku Standard --zone 1 2 3
az network nat gateway create -g rg-net -n natgw-hub --public-ip-addresses pip-natgw --idle-timeout 10
az network vnet subnet update -g rg-net --vnet-name vnet-hub -n snet-app --nat-gateway natgw-hub
```

> 🎯 **Trap:** "VMs in a new VNet can't reach `windowsupdate.com`, and they have no public IP." → The subnet is **private by default**. Attach a **NAT Gateway**.

---

## 3. VNet Peering

### Architecture rules
| Property | Behavior |
|---|---|
| Types | **Regional** peering (same region) and **Global** peering (cross-region) |
| Scope | Across **subscriptions** and across **Entra tenants** (needs permissions in both) |
| Transitivity | **NOT transitive.** A↔B and B↔C does **not** give A↔C |
| Address spaces | **Must not overlap** at creation time |
| Directionality | A peering is a **link created on each side**. Both must be `Connected` |
| Latency/bandwidth | Microsoft backbone, same as within a VNet. No gateway, no encryption |
| Cost | Charged **per GB ingress and egress on both sides**. Global peering costs more |
| Resize address space | **Supported** on peered VNets. After the change, **sync** the peering |

### Peering states
- `Initiated`: only one side has been created.
- `Connected`: both sides exist. Traffic flows.
- `Disconnected`: one side was deleted. You must **delete and recreate** the remaining side.

### Peering settings (names change between portal and CLI)

| Portal | CLI flag | PowerShell switch | Meaning |
|---|---|---|---|
| Allow access to remote VNet | `--allow-vnet-access` | default on (`-BlockVirtualNetworkAccess` turns it off) | Basic connectivity |
| Allow forwarded traffic | `--allow-forwarded-traffic` | `-AllowForwardedTraffic` | Accept traffic that did **not originate** in the peer, such as traffic forwarded by an NVA |
| Allow gateway transit | `--allow-gateway-transit` | `-AllowGatewayTransit` | **Hub side**: let the peer use my VPN/ER gateway |
| Use remote gateways | `--use-remote-gateways` | `-UseRemoteGateways` | **Spoke side**: use the hub's gateway |

### Gateway transit rules
- Set `AllowGatewayTransit` on the **hub → spoke** link and `UseRemoteGateways` on the **spoke → hub** link.
- The spoke **must not have its own gateway** if it uses remote gateways.
- The hub gateway must exist **before** you enable `UseRemoteGateways`, or the call fails.
- Works with **Global peering** too.
- For on-premises to learn the spoke prefixes over BGP, the gateway advertises peered VNet ranges automatically when gateway transit is enabled.

### Hub-spoke and service chaining
Peering is non-transitive, so spoke-to-spoke traffic needs one of these:
1. **NVA / Azure Firewall in the hub** + **UDR in each spoke** (`10.2.0.0/16 → VirtualAppliance 10.0.3.4`) + `AllowForwardedTraffic` on the peerings. This is **service chaining**.
2. Direct spoke↔spoke peering (a mesh). It doesn't scale, and the limit is 500 peerings per VNet by default.
3. **Azure Virtual WAN** (a managed hub with transitive routing).
4. **Azure Virtual Network Manager (AVNM)** connectivity configurations (hub-spoke with "direct connectivity" or mesh).

### CLI / PowerShell
```bash
HUB_ID=$(az network vnet show -g rg-net -n vnet-hub --query id -o tsv)
SPOKE_ID=$(az network vnet show -g rg-spoke -n vnet-spoke1 --query id -o tsv)

# Hub -> Spoke (hub owns the gateway)
az network vnet peering create -g rg-net -n hub-to-spoke1 --vnet-name vnet-hub \
  --remote-vnet $SPOKE_ID --allow-vnet-access --allow-forwarded-traffic --allow-gateway-transit

# Spoke -> Hub (spoke uses hub gateway)
az network vnet peering create -g rg-spoke -n spoke1-to-hub --vnet-name vnet-spoke1 \
  --remote-vnet $HUB_ID --allow-vnet-access --allow-forwarded-traffic --use-remote-gateways

# Check state
az network vnet peering list -g rg-net --vnet-name vnet-hub -o table

# After resizing the hub address space -> resync remote side
az network vnet peering sync -g rg-spoke --vnet-name vnet-spoke1 -n spoke1-to-hub
```
```powershell
$hub   = Get-AzVirtualNetwork -Name vnet-hub    -ResourceGroupName rg-net
$spoke = Get-AzVirtualNetwork -Name vnet-spoke1 -ResourceGroupName rg-spoke

Add-AzVirtualNetworkPeering -Name hub-to-spoke1 -VirtualNetwork $hub `
  -RemoteVirtualNetworkId $spoke.Id -AllowForwardedTraffic -AllowGatewayTransit
Add-AzVirtualNetworkPeering -Name spoke1-to-hub -VirtualNetwork $spoke `
  -RemoteVirtualNetworkId $hub.Id -AllowForwardedTraffic -UseRemoteGateways

Get-AzVirtualNetworkPeering -VirtualNetworkName vnet-hub -ResourceGroupName rg-net |
  Select-Object Name, PeeringState, PeeringSyncLevel
```

### ⚠️ Exam traps
- **"VNet1↔VNet2 and VNet2↔VNet3 are peered. Can VNet1 VMs reach VNet3?"** → **No.** This is the most-tested networking fact.
- **Overlapping address spaces** (`10.0.0.0/16` and `10.0.0.0/16`) → peering **cannot be created**. Fix it by re-addressing one VNet. Moving resources would also require redeploying them.
- Only one side created → state `Initiated`, so **no traffic**.
- Spoke has its **own VPN gateway** and you try `UseRemoteGateways` → the call fails.
- Cross-tenant peering: the user needs **Network Contributor** (or `Microsoft.Network/virtualNetworks/peer/action`) on **both** VNets. Guest invitation or a multi-tenant identity is required.
- Peering ≠ encryption. If compliance demands encryption in transit, enable **VNet encryption** (on supported VM SKUs) or use a VPN.

---

## 4. Routing: System Routes, UDRs, BGP

### System routes (created automatically per subnet)
| Prefix | Next hop |
|---|---|
| VNet address space | `VirtualNetwork` |
| `0.0.0.0/0` | `Internet` (or none for private subnets) |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10` | `None` (dropped) unless they're in the VNet space |
| Peered VNet space | `VNetPeering` |
| Service endpoint prefixes | `VirtualNetworkServiceEndpoint` |

### Route selection algorithm (memorize)
1. **Longest prefix match wins** first, always. A `/24` UDR beats a `/16` system route.
2. If the prefixes are **identical**: **UDR > BGP > System route**.

### UDR next hop types
| Next hop type | Use case | Notes |
|---|---|---|
| `VirtualAppliance` | Force via NVA / Azure Firewall | Needs **next hop IP**. The NVA NIC needs **IP forwarding enabled** (Azure NIC setting **and** inside the OS) |
| `VirtualNetworkGateway` | Force to VPN gateway (forced tunneling) | **Route-based** VPN only. No IP specified |
| `VnetLocal` | Keep traffic inside the VNet | Overrides a broader route to an NVA |
| `Internet` | Send to Internet directly | Used, for example, on AzureFirewallSubnet `0.0.0.0/0` |
| `None` | **Blackhole** (drop) | |

> You **cannot** set `VNetPeering` or `VirtualNetworkServiceEndpoint` as UDR next hops. Those are system-only.

### Route table rules
- A route table must be in the **same region and subscription** as the VNet. It can be associated with **multiple subnets**, but a subnet has **at most one** route table.
- **Propagate gateway routes** (`disableBgpRoutePropagation`): set it to **No** to stop on-premises BGP routes from reaching the subnet. This is typical for spokes forced through Azure Firewall.
- UDRs apply to traffic **leaving** the subnet. They don't affect traffic **to** the subnet from elsewhere. That asymmetry causes most NVA problems.

### Asymmetric routing (troubleshooting classic)
Symptom: TCP sessions through a stateful NVA/Firewall reset or hang.
Cause: forward traffic goes through the NVA, but **return traffic bypasses it**, for example because only one spoke has the UDR. Fix it with **symmetric UDRs on both sides**, or SNAT on the NVA.

### CLI / PowerShell
```bash
az network route-table create -g rg-net -n rt-spoke1 --disable-bgp-route-propagation true

az network route-table route create -g rg-net --route-table-name rt-spoke1 -n default-to-fw \
  --address-prefix 0.0.0.0/0 --next-hop-type VirtualAppliance --next-hop-ip-address 10.0.3.4

az network vnet subnet update -g rg-spoke --vnet-name vnet-spoke1 -n snet-app \
  --route-table $(az network route-table show -g rg-net -n rt-spoke1 --query id -o tsv)

# Enable IP forwarding on the NVA NIC
az network nic update -g rg-net -n nic-nva01 --ip-forwarding true

# THE troubleshooting command: what routes does this NIC really have?
az network nic show-effective-route-table -g rg-spoke -n nic-vm01 -o table
```
```powershell
$rt = New-AzRouteTable -Name rt-spoke1 -ResourceGroupName rg-net -Location westeurope -DisableBgpRoutePropagation
Add-AzRouteConfig -RouteTable $rt -Name default-to-fw -AddressPrefix 0.0.0.0/0 `
  -NextHopType VirtualAppliance -NextHopIpAddress 10.0.3.4 | Set-AzRouteTable

Get-AzEffectiveRouteTable -NetworkInterfaceName nic-vm01 -ResourceGroupName rg-spoke | Format-Table
```
> `show-effective-route-table` works only when the VM is **running**.

### ⚠️ Exam traps
- UDR to NVA created, but traffic is dropped → **IP forwarding** not enabled on the NVA NIC.
- UDR `0.0.0.0/0 → VirtualAppliance` on a subnet with **Azure Bastion** → Bastion breaks. UDRs aren't supported on `AzureBastionSubnet`, and VMs need return paths.
- "Route 10.1.0.0/16 to the NVA" while a system `10.1.0.0/24` peering route exists → **the /24 wins**, so traffic **bypasses the NVA**. Add a more specific UDR (/24) or match the prefix.
- `VirtualNetworkGateway` next hop with a **policy-based** VPN gateway → not supported.

---

## 5. Network Security Groups (NSG) & Application Security Groups (ASG)

### NSG rule evaluation
- Rules are processed by **priority, from 100 to 4096. A lower number is processed first**, and processing **stops at the first match**.
- NSGs are **stateful**: return traffic is allowed automatically.
- Association: to a **subnet** and/or a **NIC**. The NSG must be in the **same region** as the target.
- **Order of evaluation:**
  - **Inbound:** Subnet NSG → **then** NIC NSG. Both must allow.
  - **Outbound:** NIC NSG → **then** Subnet NSG. Both must allow.

### Default rules (cannot be deleted, only overridden by lower priority numbers)
| Priority | Name | Direction | Action |
|---|---|---|---|
| 65000 | AllowVnetInBound | In | Allow `VirtualNetwork` → `VirtualNetwork` |
| 65001 | AllowAzureLoadBalancerInBound | In | Allow `AzureLoadBalancer` → Any |
| 65500 | DenyAllInBound | In | Deny |
| 65000 | AllowVnetOutBound | Out | Allow |
| 65001 | AllowInternetOutBound | Out | Allow `Internet` |
| 65500 | DenyAllOutBound | Out | Deny |

> 🎯 The `VirtualNetwork` service tag covers more than the VNet. It includes **peered VNets, on-premises ranges connected via the gateway, and UDR address prefixes**. A peered VNet is therefore allowed in by default.

### Service tags (most tested)
`Internet`, `VirtualNetwork`, `AzureLoadBalancer` (**health probes from `168.63.129.16`**), `Storage`, `Storage.WestEurope`, `Sql`, `AzureCloud`, `AzureMonitor`, `GatewayManager`, `AzureKeyVault`, `AzureActiveDirectory`.

### ASG rules
- An ASG groups NICs logically (`asg-web`, `asg-db`) so you can write rules without IP addresses.
- All NICs in an ASG must belong to the **same VNet**.
- When a rule uses ASGs as source **and** destination, **both ASGs must be in the same VNet**.
- A NIC can belong to multiple ASGs, up to the subscription limits.

### CLI / PowerShell
```bash
az network nsg create -g rg-net -n nsg-web
az network asg create -g rg-net -n asg-web
az network nsg rule create -g rg-net --nsg-name nsg-web -n allow-https --priority 200 \
  --direction Inbound --access Allow --protocol Tcp --destination-port-ranges 443 \
  --source-address-prefixes Internet --destination-asgs asg-web

az network vnet subnet update -g rg-net --vnet-name vnet-hub -n snet-web --network-security-group nsg-web
az network nic ip-config update -g rg-net --nic-name nic-web01 -n ipconfig1 --application-security-groups asg-web

# Effective (merged subnet + NIC) rules
az network nic list-effective-nsg -g rg-net -n nic-web01
```
```powershell
$rule = New-AzNetworkSecurityRuleConfig -Name allow-rdp-from-corp -Priority 300 -Direction Inbound `
  -Access Allow -Protocol Tcp -SourceAddressPrefix 203.0.113.0/24 -SourcePortRange * `
  -DestinationAddressPrefix * -DestinationPortRange 3389
New-AzNetworkSecurityGroup -Name nsg-mgmt -ResourceGroupName rg-net -Location westeurope -SecurityRules $rule

Get-AzEffectiveNetworkSecurityGroup -NetworkInterfaceName nic-web01 -ResourceGroupName rg-net
```

### ⚠️ Exam traps
- **Subnet NSG allows 443, NIC NSG has no rule** → the NIC default `DenyAllInBound` **blocks** it. Both layers must allow.
- Two rules: priority 100 Deny port 80, priority 200 Allow port 80 → **Denied**, because the first match wins.
- Custom `DenyAllInbound` at priority 4000 → **breaks LB health probes**. Add an allow for the `AzureLoadBalancer` tag **above** it.
- An NSG **cannot** be associated with `GatewaySubnet`. Behavior is unsupported and can break the gateway.
- A rule change takes effect within seconds and doesn't require a VM restart. Existing connections may persist until they time out.

---

## 6. Azure Bastion

| SKU | Key features |
|---|---|
| **Developer** | Free, shared infrastructure, **one VM at a time**, no dedicated subnet, a limited set of regions |
| **Basic** | Dedicated deployment, browser RDP/SSH, 2 instances fixed |
| **Standard** | + **Native client** (`az network bastion rdp/ssh`), **IP-based connection** (on-premises/peered VMs by IP), **shareable links**, host scaling (2–50), custom ports, file transfer (native client) |
| **Premium** | + **Session recording**, **private-only Bastion** (no public IP) |

- Subnet `AzureBastionSubnet` is **/26 minimum**. Bastion needs a **Standard public IP**, except for private-only Premium.
- **Bastion works across peered VNets** (regional and global). One Bastion in the hub serves all spokes. VMs need **no public IP**.
- SKU **upgrade only**: Basic → Standard → Premium. You **cannot downgrade**.

```bash
az network bastion create -g rg-net -n bas-hub --vnet-name vnet-hub --public-ip-address pip-bastion \
  --sku Standard --enable-tunneling true -l westeurope

# Native client (Standard+): RDP from your workstation
az network bastion rdp -g rg-net -n bas-hub --target-resource-id <vmResourceId>
az network bastion ssh -g rg-net -n bas-hub --target-resource-id <vmResourceId> --auth-type AAD
```
> 🎯 **Trap:** "Connect with the local `mstsc`/SSH client via Bastion" → needs the **Standard** SKU and **native client support**. "Connect to an on-premises server by IP via Bastion" → needs **Standard** and **IP-based connection**.

---

## 7. Troubleshooting Toolkit: Network Watcher

Network Watcher is enabled **automatically per region** when you create a VNet. Its resource group is `NetworkWatcherRG`.

> Connection Monitor setup, Network Insights and the full "which tool?" matrix are in [../05-monitoring-backup/05-log-analytics-kql.md](../05-monitoring-backup/05-log-analytics-kql.md#7-network-watcher--connection-monitor) (Domain 5 skill: *Use Azure Network Watcher and Connection Monitor*).

| Tool | Question it answers | Exam keyword |
|---|---|---|
| **IP flow verify** | "Is a packet from X:port to Y:port allowed or denied, **and which NSG rule** decides it?" | NSG blocking |
| **NSG diagnostics** | Same as IP flow verify, but evaluates **all NSGs in the path**, including ASGs | |
| **Next hop** | "Where does traffic from this VM to IP X go?" (shows the next hop type, IP and **route table ID**) | UDR / routing |
| **Effective security rules** | Merged NIC + subnet rules | |
| **Effective routes** | All routes applied to a NIC | |
| **Connection troubleshoot** | End-to-end reachability test VM → VM/FQDN/URI with latency and hops | "test connectivity" |
| **Connection monitor** | **Continuous** monitoring with alerts, including hybrid endpoints via the Azure Monitor agent | "continuously monitor latency" |
| **Packet capture** | Capture traffic to a storage account or file. Needs the **Network Watcher agent extension** on the VM | "capture packets" |
| **VPN troubleshoot** | Diagnoses gateways and connections | |
| **Flow logs** | Logs IP flows to storage, with Traffic Analytics through Log Analytics | |

### Flow logs: version change
- **NSG flow logs:** creating new ones is **blocked since 30 June 2025**, and they're **retired on 30 Sep 2027**.
- **VNet flow logs** replace them. They're enabled at the VNet, subnet or NIC scope and also capture traffic **not** governed by NSGs, plus AVNM security admin rules.

```bash
# Is RDP from the Internet allowed to vm01?
az network watcher test-ip-flow -g rg-net --vm vm01 --direction Inbound --protocol TCP \
  --local 10.0.1.4:3389 --remote 203.0.113.10:50000

# Where does traffic go?
az network watcher show-next-hop -g rg-net --vm vm01 --source-ip 10.0.1.4 --dest-ip 10.2.0.4

# End-to-end test
az network watcher test-connectivity -g rg-net --source-resource vm01 --dest-address www.bing.com --dest-port 443

# VNet flow logs + traffic analytics
az network watcher flow-log create -l westeurope -g rg-net -n fl-vnet-hub --vnet vnet-hub \
  --storage-account stflowlogs --workspace law-ops --traffic-analytics true --interval 10
```
```powershell
Test-AzNetworkWatcherIPFlow -NetworkWatcher $nw -TargetVirtualMachineId $vm.Id -Direction Inbound `
  -Protocol TCP -LocalIPAddress 10.0.1.4 -LocalPort 3389 -RemoteIPAddress 203.0.113.10 -RemotePort 50000

Get-AzNetworkWatcherNextHop -NetworkWatcher $nw -TargetVirtualMachineId $vm.Id `
  -SourceIPAddress 10.0.1.4 -DestinationIPAddress 10.2.0.4
```

### Scenario → tool decision table
| Scenario wording | Answer |
|---|---|
| "Identify **which security rule** blocks traffic" | **IP flow verify** |
| "Determine whether traffic **routes through the NVA**" | **Next hop** |
| "Verify connectivity and see **latency/hops** once" | **Connection troubleshoot** |
| "**Alert** when latency to on-premises exceeds X ms" | **Connection monitor** |
| "Analyze traffic **volume/patterns** over time" | **Flow logs + Traffic Analytics** |
| "Inspect packet **payloads**" | **Packet capture** |

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Virtual Network FAQ (reserved IPs, limits, peering)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq)
- [Virtual network peering overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Virtual network traffic routing (system routes, UDRs, route selection)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Network security groups – how they work](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)
- [Azure service tags overview](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- [Default outbound access in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Tech Community – Private subnets by default in Azure Virtual Networks](https://techcommunity.microsoft.com/t5/azure-networking-blog/private-subnets-by-default-in-azure-virtual-networks-what/ba-p/4513778)
- [Tech Community – Designing outbound connectivity for private subnets](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/designing-outbound-connectivity-for-private-subnets-in-azure/4514258)
- [Azure Bastion configuration settings (SKUs, subnet)](https://learn.microsoft.com/en-us/azure/bastion/configuration-settings)
- [VNet flow logs overview (NSG flow logs retirement)](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview)
- [Azure Architecture Center – Hub-spoke network topology](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke)
- [GitHub – Azure Landing Zones (Enterprise-Scale) reference implementation](https://github.com/Azure/Enterprise-Scale)
- [GitHub – MicrosoftLearning AZ-104 lab files](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator)
