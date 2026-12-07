# Load Balancing (LB · App Gateway · Firewall · Global) & Azure DNS

> **Exam domain:** Implement and manage virtual networking (**15–20%**, skills measured as of April 17, 2026) → *Configure name resolution and load balancing*.
> **Skills covered:** Configure Azure DNS · Configure an internal or public load balancer · Troubleshoot load balancing. Application Gateway, Azure Firewall, Traffic Manager and Front Door appear in "which service should you use" scenario questions.

---

## 1. Decision Matrix: Which Traffic Service?

| Service | OSI layer | Scope | Protocols | Key differentiator |
|---|---|---|---|---|
| **Azure Load Balancer** | **L4** | Regional (+ cross-region tier) | TCP/UDP (any port) | Ultra-low latency, no TLS/HTTP awareness |
| **Application Gateway** | **L7** | **Regional** | HTTP/HTTPS/WebSocket/HTTP2 | URL path routing, host headers, **TLS termination**, **WAF**, cookie affinity |
| **Azure Front Door** | **L7** | **Global** (anycast edge) | HTTP/HTTPS | Global HTTP acceleration, CDN caching, WAF at the edge |
| **Traffic Manager** | **DNS** | **Global** | Any (DNS only) | Returns an endpoint DNS answer. **Traffic doesn't pass through it** |
| **Azure Firewall** | L3–L7 | Regional | Any | **Stateful security**: FQDN filtering, threat intelligence, DNAT. Not a load balancer |
| **Gateway Load Balancer** | L3/L4 | Regional | Any | Transparently chains third-party NVAs in front of a Standard LB/IP |

### Decision keywords
| Scenario phrase | Answer |
|---|---|
| "Distribute **RDP/SQL/TCP 1433/UDP**" | **Load Balancer** |
| "Route `/images/*` to pool A and `/video/*` to pool B" | **Application Gateway** (path-based) |
| "Protect against **SQL injection / XSS** for a regional web app" | **App Gateway WAF_v2** |
| "Single global HTTP entry point with failover across regions + caching" | **Front Door** |
| "Route users to the **closest region**, non-HTTP" | **Traffic Manager** (Performance) or the **cross-region LB** |
| "Users in Germany must hit the EU endpoint **for compliance**" | **Traffic Manager – Geographic** |
| "Allow outbound only to `*.github.com`" | **Azure Firewall** (application rule, FQDN) |
| "Offload TLS **and** re-encrypt to the backend" | **App Gateway end-to-end TLS** |

---

## 2. Azure Load Balancer

### SKU comparison
| Feature | **Standard** | Basic |
|---|---|---|
| Status | Current | **Retired 30 Sep 2025** (migrate to Standard) |
| Backend pool | Any VM/VMSS/IP **in a single VNet**, up to **5,000** instances | VMs in a single **availability set or VMSS**, up to 300 |
| Health probes | TCP, HTTP, **HTTPS** | TCP, HTTP |
| Availability Zones | Zone-redundant / zonal | ❌ |
| Security | **Secure by default**: an **NSG must allow** inbound | Open by default |
| HA Ports | ✅ (internal only) | ❌ |
| Outbound rules | ✅ | ❌ |
| SLA | 99.99% | none |
| Global peering | Frontend reachable | Not reachable via global peering |

### Components (exam asks you to order/configure these)
1. **Frontend IP configuration**: a public IP (public LB) or a private IP from a subnet (internal LB / ILB).
2. **Backend pool**: **NIC-based** (references VM NIC IP configurations) or **IP-based** (references IP + VNet). Either way, all targets live in **one VNet**.
3. **Health probe**: protocol, port, path (for HTTP/S) and interval. A target is marked down when it **fails to respond for the probe's interval** (configurable).
4. **Load-balancing rule**: frontend IP:port → backend pool:port, plus a probe.
5. **Inbound NAT rule**: port forwarding, for example frontend `:50001` → VM1 `:3389`. Newer versions support NAT rules targeting a **backend pool** with port ranges.
6. **Outbound rule**: explicit SNAT for backend instances.

### Distribution modes (session persistence)
| Mode | Hash | Use case |
|---|---|---|
| **None** (default) | **5-tuple** (src IP, src port, dst IP, dst port, protocol) | Stateless apps |
| **Client IP** | **2-tuple** (src IP, dst IP) | Session stickiness by client |
| **Client IP and protocol** | **3-tuple** | Stickiness per protocol |

> 🎯 **Trap:** "Users lose their shopping cart (session state) behind the LB" → set the session persistence to **Client IP**. If it's an HTTP app, App Gateway **cookie-based affinity** is the better L7 answer.

### Advanced features
- **HA Ports** (internal Standard LB): a rule with protocol `All` and port `0` balances **all ports and protocols**. This is the classic setup for **NVA high availability** behind a UDR.
- **Floating IP (Direct Server Return)**: the backend receives the frontend IP as the destination. It's required for **SQL Server Always On AG listeners** and some clustering setups.
- **TCP reset on idle** and an idle timeout of 4–100 minutes. Use keepalives for long-lived connections.
- **Cross-region (global) LB**: a global frontend IP whose backends are regional Standard **public** LBs. It's L4 and anycast, with instant failover and no DNS TTL.

### Health probe and NSG interplay
- Probes originate from **`168.63.129.16`** (the `AzureLoadBalancer` service tag).
- The default NSG rule `AllowAzureLoadBalancerInBound` (65001) permits them. A custom "deny all" rule with a lower number **breaks the probes**, and all backends show as **unhealthy**.

### CLI / PowerShell
```bash
# Public Standard LB
az network public-ip create -g rg-web -n pip-lb-web --sku Standard --zone 1 2 3
az network lb create -g rg-web -n lb-web --sku Standard --public-ip-address pip-lb-web \
  --frontend-ip-name fe-web --backend-pool-name be-web

az network lb probe create -g rg-web --lb-name lb-web -n hp-http --protocol Http --port 80 --path /health
az network lb rule create -g rg-web --lb-name lb-web -n rule-http --protocol Tcp \
  --frontend-port 80 --backend-port 80 --frontend-ip-name fe-web --backend-pool-name be-web \
  --probe-name hp-http --load-distribution SourceIP --disable-outbound-snat true

# NAT rule for RDP to a single VM
az network lb inbound-nat-rule create -g rg-web --lb-name lb-web -n nat-rdp-vm1 \
  --protocol Tcp --frontend-port 50001 --backend-port 3389 --frontend-ip-name fe-web

# Add a VM NIC to the backend pool
az network nic ip-config address-pool add -g rg-web --nic-name nic-vm1 --ip-config-name ipconfig1 \
  --lb-name lb-web --address-pool be-web

# Internal LB with HA Ports (NVA pair)
az network lb create -g rg-net -n ilb-nva --sku Standard --vnet-name vnet-hub --subnet snet-nva \
  --private-ip-address 10.0.3.4 --frontend-ip-name fe-nva --backend-pool-name be-nva
az network lb rule create -g rg-net --lb-name ilb-nva -n ha-ports --protocol All \
  --frontend-port 0 --backend-port 0 --frontend-ip-name fe-nva --backend-pool-name be-nva --probe-name hp-nva
```
```powershell
$fe    = New-AzLoadBalancerFrontendIpConfig -Name fe-web -PublicIpAddress $pip
$be    = New-AzLoadBalancerBackendAddressPoolConfig -Name be-web
$probe = New-AzLoadBalancerProbeConfig -Name hp-http -Protocol Http -Port 80 -RequestPath /health `
           -IntervalInSeconds 5 -ProbeCount 2
$rule  = New-AzLoadBalancerRuleConfig -Name rule-http -FrontendIpConfiguration $fe -BackendAddressPool $be `
           -Probe $probe -Protocol Tcp -FrontendPort 80 -BackendPort 80 -LoadDistribution SourceIP
New-AzLoadBalancer -Name lb-web -ResourceGroupName rg-web -Location westeurope -Sku Standard `
  -FrontendIpConfiguration $fe -BackendAddressPool $be -Probe $probe -LoadBalancingRule $rule
```

### Troubleshooting checklist (LB not distributing traffic)
1. **Backend health**: check the `DipAvailability` (health probe status) metric in Azure Monitor, under LB **Insights**.
2. Is the **NSG** on the NIC/subnet allowing the **client traffic** (Standard is closed by default) **and** `AzureLoadBalancer`?
3. Is the **app listening on the probe port/path** inside the VM? An HTTP probe needs **200 OK**. A 301 redirect counts as **unhealthy**.
4. Is a guest **OS firewall** (Windows Firewall/iptables) blocking the probe?
5. The `VipAvailability` (data path) metric shows frontend reachability.
6. **You cannot test an internal LB from a backend VM in its own pool**. Hairpinning isn't supported, so the flow may fail. Test from a VM outside the pool.

### ⚠️ Exam traps
- **Mixing SKUs:** a Basic public IP with a Standard LB, or VMs with Basic PIPs in a Standard LB backend → **not allowed**.
- Backend VMs **in different VNets** → not supported. A backend pool is scoped to **one VNet**.
- **Outbound connectivity:** a VM in a Standard **internal** LB backend has **no outbound Internet** from the LB. Add a **NAT Gateway**.
- An HTTP probe returning a **3xx/4xx/5xx** is treated as **unhealthy**.
- "LB distributes traffic **unevenly**" with Client IP mode and users behind one corporate NAT → expected. All those users share one source IP.

---

## 3. Application Gateway

### Core facts
- **v2 only** (`Standard_v2`, `WAF_v2`). The **v1 SKUs were retired on 28 Apr 2026**. v2 has autoscaling, zone redundancy, a static VIP, header rewrites and Key Vault certificates.
- Requires a **dedicated subnet** containing only Application Gateways. Use **/24** for v2 autoscaling headroom. Each instance consumes an IP.
- Components: **Frontend IP** (public, private or both) → **Listener** (port, protocol, hostname, certificate) → **Routing rule** (basic or path-based) → **Backend pool** (VMs, VMSS, IPs/FQDNs, App Service) + **Backend settings** (port, protocol, affinity, probe, timeouts).

### Listener types
| Type | Use |
|---|---|
| **Basic** | One site per frontend IP:port |
| **Multi-site** | Many hostnames (`contoso.com`, `fabrikam.com`) on one IP:port. Needs **host headers / SNI**. Up to **5 hostnames** per listener, wildcards allowed |

### TLS options
- **TLS termination**: the gateway decrypts traffic, and it goes to the backend over HTTP.
- **End-to-end TLS**: the gateway decrypts, inspects (WAF), and **re-encrypts** to the backend. The backend cert must be from a trusted CA, or upload a trusted root certificate in v2.
- **Key Vault integration**: the gateway uses a **user-assigned managed identity** with `get` access to secrets (RBAC role **Key Vault Secrets User**).

### WAF
- **WAF_v2** with **WAF Policy** (OWASP CRS / the Microsoft Default Rule Set, custom rules, bot protection).
- Modes: **Detection** (log only) → **Prevention** (block). Start with Detection in production.

### NSG requirements on the App Gateway subnet (v2)
- **Inbound allow** `GatewayManager` → ports **65200–65535** (infrastructure). Required.
- **Inbound allow** `AzureLoadBalancer`.
- **Inbound allow** client traffic on the listener ports (80/443).
- Blocking these makes the gateway **unhealthy or failed**.

### 502 Bad Gateway troubleshooting (very common)
| Cause | Check / fix |
|---|---|
| All backends **unhealthy** | Portal → **Backend health**. Check the probe path, host header and status codes |
| NSG/UDR on the **backend subnet** blocks the App Gateway subnet | Allow from the AGW subnet range |
| **Custom DNS** can't resolve a backend FQDN | Fix the VNet DNS servers |
| **Request timeout** (default 20 s) shorter than app response time | Increase it in Backend settings |
| Backend cert CN/SNI doesn't match the host name | "Override with new host name" / pick the host name from the backend target |
| Empty backend pool | Add targets |

```bash
az network application-gateway create -g rg-web -n agw-web --sku WAF_v2 --capacity 2 \
  --vnet-name vnet-hub --subnet snet-agw --public-ip-address pip-agw --priority 100 \
  --servers 10.0.2.4 10.0.2.5 --http-settings-port 80 --http-settings-protocol Http \
  --waf-policy waf-pol-web

# Path-based rule
az network application-gateway url-path-map create -g rg-web --gateway-name agw-web -n pm-web \
  --paths /images/* --address-pool pool-images --default-address-pool pool-default \
  --http-settings appGatewayBackendHttpSettings --default-http-settings appGatewayBackendHttpSettings

az network application-gateway show-backend-health -g rg-web -n agw-web -o table
```

### ⚠️ Exam traps
- App Gateway is **regional**. A "global" HTTP scenario points to **Front Door**.
- App Gateway can't share its subnet with **VMs or anything else**.
- "Load-balance RDP/TCP 3389 with L7 features" → impossible. App Gateway is HTTP(S) only. Its **TCP/TLS proxy** support (L4) exists but is out of the usual exam scope.
- WAF is available **only on WAF_v2**, not Standard_v2 (or through Front Door Premium/Standard).

---

## 4. Azure Firewall (security, often compared with LB/AGW)

| SKU | Features |
|---|---|
| **Basic** | SMB, ~250 Mbps, threat intel in alert mode only. Requires `AzureFirewallManagementSubnet` |
| **Standard** | L3–L7, FQDN filtering, FQDN tags, threat intel (alert/deny), **DNS proxy**, autoscale to 30 Gbps |
| **Premium** | + **TLS inspection**, **IDPS**, **URL filtering** (full path), **web categories** by URL |

### Rule processing order (memorize)
1. **DNAT rules**: inbound port translation. They add an implicit network rule for the translated traffic.
2. **Network rules**: L3/L4 (IP, port, protocol, service tags, IP groups, FQDNs via DNS proxy).
3. **Application rules**: L7 FQDN/URL for HTTP/S and MSSQL.

- If a **network rule matches**, application rules are **not evaluated**.
- With a **Firewall Policy**: **Rule Collection Groups** (priority) → **Rule Collections** (priority, Allow/Deny) → rules. Child policies inherit parent policy rules, and parent rules take precedence.
- The default action is **deny all**. Anything not explicitly allowed is blocked.

### Forced tunneling and SNAT
- Spoke UDR `0.0.0.0/0 → Firewall private IP` plus "propagate gateway routes = No" gives you inspected egress.
- **SNAT**: the firewall SNATs to a public IP for Internet-bound traffic. It doesn't SNAT private RFC 1918 destinations by default (this is configurable).
- **Forced tunneling** (sending firewall egress on-premises) requires `AzureFirewallManagementSubnet` (/26) with its own public IP.

```bash
az network firewall policy create -g rg-net -n fwpol-hub --sku Standard
az network firewall policy rule-collection-group create -g rg-net --policy-name fwpol-hub -n rcg-app --priority 300
az network firewall policy rule-collection-group collection add-filter-collection -g rg-net \
  --policy-name fwpol-hub --rcg-name rcg-app -n allow-web --collection-priority 100 --action Allow \
  --rule-type ApplicationRule --rule-name allow-github --source-addresses 10.1.0.0/16 \
  --protocols Https=443 --target-fqdns "*.github.com"
```

> 🎯 **Trap:** "Allow VMs to reach Windows Update only" → an **application rule** with the **FQDN tag** `WindowsUpdate`. An NSG can't filter by FQDN.

---

## 5. Global Services Quick Reference

### Traffic Manager routing methods
| Method | Behavior |
|---|---|
| **Priority** | Active/passive failover |
| **Weighted** | Split by weight (A/B testing, gradual migration) |
| **Performance** | Lowest-latency endpoint for the user (based on DNS resolver location) |
| **Geographic** | By user geography (**data sovereignty / compliance**) |
| **MultiValue** | Returns multiple healthy IPv4/IPv6 addresses (endpoints must be external IPs) |
| **Subnet** | Maps client IP ranges to endpoints |

- **Nested profiles** combine methods, for example Performance at the top and Weighted per region.
- Failover speed depends on the **DNS TTL** and the probe interval. Clients cache old answers, which makes failover slower than with Front Door or a cross-region LB.

### Front Door (Standard/Premium)
- Anycast edge, split TCP, caching, rules engine, managed certificates.
- **Premium** adds **Private Link origins**, so your origin needs no public exposure, plus bot protection.
- Lock down the origin: allow only the `AzureFrontDoor.Backend` service tag **and** validate the `X-Azure-FDID` header.

---

## 6. Azure DNS (Public Zones)

### Architecture rules
- A zone hosts DNS records for a domain. Azure **doesn't sell domains** except through App Service Domains. You **delegate** a domain by updating the registrar's **NS records** with the **4 Azure name servers** (`ns1-0X.azure-dns.com/.net/.org/.info`).
- **SOA** and **NS** record sets at the apex are **created automatically**, and you can't delete the apex NS.
- **Child zone delegation** (`dev.contoso.com`): create the child zone, then add an **NS record set** named `dev` in the parent zone that points to the child's name servers.
- The zone name must be unique **within a resource group**. The same zone name can exist in different subscriptions or RGs, each with different name servers.

### Record types and rules
| Type | Notes |
|---|---|
| A / AAAA | IPv4 / IPv6 |
| **CNAME** | **Not allowed at the zone apex**. A CNAME record set holds **one** record |
| MX, TXT, SRV, CAA, PTR, NS, SOA | Standard |
| **Alias record** | Points to an **Azure resource**: a **public IP**, **Traffic Manager profile**, **Front Door**, **CDN endpoint**, or another record set in the same zone. It **updates automatically** when the resource IP changes and **works at the apex** |

> 🎯 **Trap:** "Point `contoso.com` (the apex) to a Traffic Manager profile or Front Door" → a CNAME is invalid at the apex, so use an **alias record**.
> 🎯 **Trap:** "Prevent dangling DNS records when a public IP is deleted" → use an **alias record**, which follows the resource lifecycle.

```bash
az network dns zone create -g rg-dns -n contoso.com
az network dns zone show -g rg-dns -n contoso.com --query nameServers   # give these to the registrar
az network dns record-set a add-record -g rg-dns -z contoso.com -n www -a 20.50.1.10
az network dns record-set cname set-record -g rg-dns -z contoso.com -n shop -c shop.azurewebsites.net

# Alias at the apex to a public IP
az network dns record-set a create -g rg-dns -z contoso.com -n "@" \
  --target-resource $(az network public-ip show -g rg-web -n pip-agw --query id -o tsv)
```
```powershell
New-AzDnsZone -Name contoso.com -ResourceGroupName rg-dns
New-AzDnsRecordSet -Name www -RecordType A -ZoneName contoso.com -ResourceGroupName rg-dns -Ttl 3600 `
  -DnsRecords (New-AzDnsRecordConfig -IPv4Address 20.50.1.10)
```

### Troubleshooting public DNS
```bash
nslookup -type=NS contoso.com          # Are the Azure name servers authoritative? (delegation)
nslookup www.contoso.com ns1-01.azure-dns.com   # Query Azure directly, bypassing caches
```
- The record resolves from Azure name servers but not publicly → delegation at the registrar is missing or wrong.
- A changed record still resolves to the old value → the **TTL** cache hasn't expired.

---

## 7. Private DNS Zones & Name Resolution Inside VNets

### Name resolution options
| Option | Resolves | Cross-VNet? | On-premises? |
|---|---|---|---|
| **Azure-provided DNS** (`168.63.129.16`) | Hostnames **within the same VNet** + public names | ❌ | ❌ |
| **Azure Private DNS zones** | Custom private names (`corp.contoso.internal`) + `privatelink.*` zones | ✅ (via VNet links) | Only via a **DNS Private Resolver** or a forwarder |
| **Custom DNS servers** (AD DS DCs, BIND) | Anything | ✅ | ✅ |
| **Azure DNS Private Resolver** | Bridges on-premises ↔ Azure private zones | ✅ | ✅ |

### Private DNS zone rules
- A zone is a **global** resource. It's linked to VNets via **Virtual network links**.
- **Autoregistration**: when enabled on a link, **VM A records** (and PTR) are created and removed automatically. Only **VMs** register, not PaaS or LBs.
- **A VNet can have autoregistration enabled with only ONE private DNS zone.** It can be linked to many zones (up to 1,000) for resolution.
- A zone can have up to **100 autoregistration VNet links** and **1,000 total links**.
- A **peering doesn't share DNS zone links**. Each VNet that must resolve the zone needs **its own link**, or a hub DNS design.
- The zone name **can't** be the same as a public zone you need to resolve unless you deliberately want **split-horizon**, where internal clients get the private answer.

### Azure DNS Private Resolver
- **Inbound endpoint**: a private IP in a dedicated, **delegated subnet (/28 min)**. On-premises DNS servers **conditionally forward** Azure zones to this IP.
- **Outbound endpoint** + **DNS forwarding ruleset**: Azure VNets forward `onprem.contoso.local` to on-premises DNS servers. Link the ruleset to the VNets.
- It replaces "DNS forwarder VMs" in hub designs.

### Custom DNS servers on a VNet
- Setting VNet DNS servers takes effect on VMs **only after a reboot or DHCP lease renewal** (`ipconfig /renew`).
- To keep resolving Azure private zones, the custom DNS server must **forward to `168.63.129.16`**. That IP is reachable only from inside Azure.
- You can also set DNS on a **NIC**, which overrides the VNet setting.

```bash
az network private-dns zone create -g rg-dns -n corp.contoso.internal
az network private-dns link vnet create -g rg-dns -z corp.contoso.internal -n link-hub \
  -v $(az network vnet show -g rg-net -n vnet-hub --query id -o tsv) -e true   # -e = registration enabled
az network private-dns record-set a add-record -g rg-dns -z corp.contoso.internal -n app01 -a 10.0.2.10

# Set custom DNS on the VNet
az network vnet update -g rg-net -n vnet-hub --dns-servers 10.0.1.4 10.0.1.5

# DNS Private Resolver
az dns-resolver create -g rg-dns -n dnspr-hub --id $(az network vnet show -g rg-net -n vnet-hub --query id -o tsv) -l westeurope
```
```powershell
New-AzPrivateDnsZone -Name corp.contoso.internal -ResourceGroupName rg-dns
New-AzPrivateDnsVirtualNetworkLink -ZoneName corp.contoso.internal -ResourceGroupName rg-dns `
  -Name link-spoke1 -VirtualNetworkId $spoke.Id -EnableRegistration
```

### ⚠️ Exam traps
- "VM in VNet2 can't resolve `app01.corp.contoso.internal`, and VNet2 is peered to VNet1, which is linked" → **link the zone to VNet2 too**.
- "Enable autoregistration for VNet1 in zone B" while VNet1 already autoregisters in zone A → **fails**. Only one registration zone per VNet.
- "On-premises clients must resolve Azure private zones" → **DNS Private Resolver inbound endpoint** + a conditional forwarder on-premises. `168.63.129.16` is **not** routable from on-premises.
- "Changed VNet DNS servers, and VMs still use the old ones" → **restart the VMs** (or renew DHCP).
- Azure-provided DNS **can't** resolve VM hostnames **across** VNets. Use private DNS zones.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Architecture Center – Load-balancing options decision guide](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)
- [Azure Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Load Balancer distribution modes](https://learn.microsoft.com/en-us/azure/load-balancer/distribution-mode-concepts)
- [Troubleshoot Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-troubleshoot)
- [Application Gateway infrastructure configuration (subnet, NSG)](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure)
- [Troubleshoot Application Gateway 502 errors](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-troubleshooting-502)
- [Azure Firewall rule processing logic](https://learn.microsoft.com/en-us/azure/firewall/rule-processing)
- [Traffic Manager routing methods](https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-routing-methods)
- [Azure DNS alias records](https://learn.microsoft.com/en-us/azure/dns/dns-alias)
- [Private DNS autoregistration](https://learn.microsoft.com/en-us/azure/dns/private-dns-autoregistration)
- [Azure DNS Private Resolver overview](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview)
- [GitHub – Azure Quickstart Templates (LB, App Gateway, Firewall samples)](https://github.com/Azure/azure-quickstart-templates)
