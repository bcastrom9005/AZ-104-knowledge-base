# App Service & Containers (ACR · ACI · Container Apps)

> **Exam domain:** Deploy and manage Azure compute resources (**20–25%**, skills measured as of April 17, 2026).
> **Skills covered:** Create and manage ACR · Provision containers with ACI and Container Apps · Manage sizing and scaling for containers · Provision an App Service plan · Configure scaling for an App Service plan · Create an App Service · Configure certificates and TLS · Map a custom DNS name · Configure backup · Configure networking settings · Configure deployment slots.

---

## 1. Compute Decision Matrix (containers and PaaS)

| Requirement | Service |
|---|---|
| Run a container **quickly**, with no orchestration: batch jobs, build agents, simple tasks | **ACI** |
| Microservices with **autoscaling (including to zero)**, revisions, traffic splitting, Dapr, KEDA, without managing Kubernetes | **Container Apps** |
| Full Kubernetes API control | **AKS** (outside the AZ-104 core) |
| Web apps and APIs (code or a container) with slots, custom domains, TLS and backups | **App Service** |
| Store and replicate **private container images** | **ACR** |

---

## 2. Azure Container Registry (ACR)

### SKUs
| Feature | Basic | Standard | **Premium** |
|---|---|---|---|
| Included storage | 10 GiB | 100 GiB | 500 GiB |
| Webhooks | 2 | 10 | 500 |
| **Geo-replication** | ❌ | ❌ | ✅ |
| **Private endpoints / firewall rules** | ❌ | ❌ | ✅ |
| Customer-managed keys | ❌ | ❌ | ✅ |
| Availability-zone redundancy | ✅* | ✅* | ✅ |
| Retention policy for untagged manifests | ❌ | ❌ | ✅ |
| Anonymous pull | ❌ | ✅ | ✅ |

\* Zone redundancy used to be a Premium-only feature. Microsoft has since been enabling it by default across tiers in supported regions. For the exam, "zone-redundant registry" historically maps to **Premium**.

You can change the SKU **up or down** at any time, with no downtime, as long as the lower SKU supports the features in use.

### Authentication (from best to worst)
1. **Managed identity / Entra ID** + RBAC: **`AcrPull`** (pull), **`AcrPush`** (push + pull), `AcrDelete`.
2. **Service principal** with `AcrPull`, for CI systems outside Azure.
3. **Repository-scoped tokens**: granular, per repository.
4. **Admin user**: **disabled by default**, one shared credential with full push and pull. Some legacy ACI/App Service setups need it. It's **not recommended**.

### Naming & behavior
- The registry name is **globally unique**, **5–50 alphanumeric characters** (no hyphens). The login server is `<name>.azurecr.io`.
- **ACR Tasks**: build in the cloud (`az acr build`), with no local Docker needed. They can trigger on a **base image update**, a **git commit** or a **timer**.
- **`az acr import`**: copies images from Docker Hub, MCR or another ACR without a local pull/push. It's also used to avoid Docker Hub rate limits.

```bash
az acr create -g rg-cont -n acrcontoso01 --sku Premium --admin-enabled false
az acr login -n acrcontoso01                               # Docker credential via Entra token
az acr build -r acrcontoso01 -t api:v1 .                    # cloud build from Dockerfile
az acr import -n acrcontoso01 --source mcr.microsoft.com/azuredocs/aci-helloworld:latest -t hello:v1
az acr replication create -r acrcontoso01 -l eastus         # Premium only
az acr repository list -n acrcontoso01 -o table
az acr repository show-tags -n acrcontoso01 --repository api -o table

# Grant pull to a workload identity
az role assignment create --assignee <principalId> --role AcrPull \
  --scope $(az acr show -n acrcontoso01 --query id -o tsv)
```
```powershell
New-AzContainerRegistry -ResourceGroupName rg-cont -Name acrcontoso01 -Sku Premium -Location westeurope
Connect-AzContainerRegistry -Name acrcontoso01
```

### ⚠️ Exam traps
- "Replicate images to **East US and West Europe** with a single login server" → **Premium** + **geo-replication**.
- "Restrict the registry to a VNet / private endpoint" → **Premium**.
- "A pipeline should push, and the runtime should only pull" → **AcrPush** for CI, **AcrPull** for the runtime identity. Don't use the admin user.
- "Build an image **without Docker installed**" → **`az acr build`** (ACR Tasks).

---

## 3. Azure Container Instances (ACI)

### Core concepts
- **Container group**: the deployable unit, similar to a Kubernetes pod. Its containers share the **lifecycle, local network (localhost), IP/DNS label and volumes**, and are scheduled on the **same host**.
- **Multi-container groups are Linux only.** Windows container groups run **a single container**.
- **Billing per second**, for the vCPU and memory **requested**.
- **No built-in autoscaling.** You scale by creating more container groups, or use **Container Apps** or AKS virtual nodes.
- Deploy multi-container groups with **YAML** or an **ARM/Bicep** template. The CLI's flags handle **a single container**.

### Sizing (resource requests & limits)
- Each container declares **requests** (`--cpu`, `--memory`). The group's total is the sum of all requests.
- **Limits** cap usage and can't be lower than the requests.
- The maximum CPU and memory per group **depend on the region and OS**. Check `az container list-capabilities` (or the region-availability page) before you size a group.
- **GPU** SKUs are available in select regions. To change the size of an existing group, you **redeploy** it.

### Restart policies
| Policy | Behavior | Use |
|---|---|---|
| **Always** (default) | Restarts the container whenever it exits | Long-running web servers |
| **OnFailure** | Restarts only on a non-zero exit code | Batch jobs that must succeed |
| **Never** | Runs once | One-off tasks. Exit code 0 → `Succeeded` |

### Networking & storage
- **Public**: a public IP + a **DNS name label** → `<label>.<region>.azurecontainer.io`.
- **Private (VNet deployment)**: inject into a **delegated subnet** (`Microsoft.ContainerInstance/containerGroups`). There's **no public IP**. Outbound goes through the VNet (NAT GW/Firewall).
- **Volumes**: **Azure Files** (persistent, **Linux containers only**), `emptyDir` (shared scratch space between containers), `secret` volumes. `gitRepo` is deprecated.
- **Secure environment variables** (`--secure-environment-variables`) aren't shown in the portal or the API output.

```bash
# Simple public container with restart policy and DNS label
az container create -g rg-cont -n aci-hello --image mcr.microsoft.com/azuredocs/aci-helloworld \
  --os-type Linux --cpu 1 --memory 1.5 --ports 80 --dns-name-label contoso-hello-01 \
  --restart-policy OnFailure

# Pull from ACR with a managed identity + Azure Files volume
az container create -g rg-cont -n aci-api --image acrcontoso01.azurecr.io/api:v1 \
  --os-type Linux --cpu 2 --memory 4 --assign-identity <uamiResourceId> --acr-identity <uamiResourceId> \
  --azure-file-volume-account-name stcontosofiles --azure-file-volume-account-key <key> \
  --azure-file-volume-share-name data --azure-file-volume-mount-path /mnt/data \
  --vnet vnet-spoke1 --subnet snet-aci          # private deployment

# Multi-container group from YAML
az container create -g rg-cont -f aci-sidecar.yaml

# Troubleshooting
az container show -g rg-cont -n aci-api --query "{state:instanceView.state, events:containers[0].instanceView.events}"
az container logs -g rg-cont -n aci-api
az container attach -g rg-cont -n aci-api          # live stdout/stderr
az container exec -g rg-cont -n aci-api --exec-command "/bin/sh"
```
```powershell
$c = New-AzContainerInstanceObject -Name hello -Image mcr.microsoft.com/azuredocs/aci-helloworld `
       -RequestCpu 1 -RequestMemoryInGb 1.5 -Port @(New-AzContainerInstancePortObject -Port 80)
New-AzContainerGroup -ResourceGroupName rg-cont -Name aci-hello -Location westeurope -Container $c `
  -OsType Linux -RestartPolicy OnFailure -IPAddressType Public -IPAddressDnsNameLabel contoso-hello-02
```

### ⚠️ Exam traps
- "Run a **Windows** container with a sidecar in the same group" → **not supported**. Multi-container groups are Linux only.
- "Mount an Azure Files share into a **Windows** ACI container" → **not supported**.
- "Container runs a batch job, completes, and keeps restarting" → the restart policy is **Always**. Use **OnFailure** or **Never**.
- "ACI must scale automatically on HTTP load" → ACI **can't**. Use **Container Apps**.
- "The container is stuck in `Waiting` / `ImagePullBackOff`" → registry credentials or identity are missing (**AcrPull**), or the image name or tag is wrong.

---

## 4. Azure Container Apps (ACA)

### Architecture
- **Container Apps environment**: the secure boundary. Apps in one environment share a **VNet** and a **Log Analytics workspace**, and can call each other by name.
- **Container app** → **revisions**, which are **immutable snapshots**. Changing the image, env vars or scale rules (*revision-scope* changes) creates a **new revision**. Changing ingress, secrets or registries (*application-scope* changes) **doesn't**.
- **Revision modes**: **Single** (default, the new revision replaces the old one automatically) or **Multiple** (several active revisions + **traffic splitting** by %, for blue/green and canary releases).
- **Ingress**: **external** (Internet) or **internal** (environment/VNet only), HTTP or TCP. It's disabled by default.
- **Jobs**: run-to-completion tasks (manual, scheduled with cron, or event-driven).
- **Dapr** sidecars and **KEDA**-based scaling are built in.

### Workload profiles (plans)
| Profile | Billing | Scale to zero | Notes |
|---|---|---|---|
| **Consumption** | Per second of vCPU/memory actually used | ✅ | Default in every environment. Up to **4 vCPU / 8 GiB per replica**. CPU:memory is fixed at **1:2** (0.25/0.5Gi … 4/8Gi) |
| **Dedicated** (D/E/NC series) | Per node | Apps scale to zero, but nodes are billed | Larger sizes, GPUs, isolation |
| **Flex** | Per profile | ❌ | Needs a **/25** or larger subnet |

**Custom VNet subnet size**: a **workload profiles environment** needs a **/27 minimum**. A legacy **Consumption-only** environment needs **/23**. The subnet is delegated to `Microsoft.App/environments`.

### Scaling
| Setting | Default | Notes |
|---|---|---|
| **Min replicas** | **0** | Set **≥ 1** to avoid cold starts or for always-on background workers |
| **Max replicas** | **10** | Up to **1,000** (the portal allows 300) |
| **HTTP rule** | 10 concurrent requests per replica | Scales on concurrent requests |
| **TCP rule** | — | Concurrent connections |
| **Custom (KEDA)** | — | Service Bus, Storage Queue, Event Hubs, Kafka, cron, **CPU/memory** |
| Polling interval / cooldown | 30 s / 300 s | |

- Multiple rules: the app scales out when **any** rule's condition is met.
- **CPU/memory rules can't scale to zero**. Event-driven (queue) rules **can**.

```bash
az extension add -n containerapp --upgrade
az provider register -n Microsoft.App

az containerapp env create -g rg-cont -n cae-prod -l westeurope \
  --logs-workspace-id <lawCustomerId> --logs-workspace-key <lawKey> \
  --infrastructure-subnet-resource-id <subnetId> --enable-workload-profiles

az containerapp create -g rg-cont -n ca-api --environment cae-prod \
  --image acrcontoso01.azurecr.io/api:v1 --registry-server acrcontoso01.azurecr.io --registry-identity system \
  --target-port 8080 --ingress external --cpu 0.5 --memory 1.0Gi \
  --min-replicas 0 --max-replicas 20 \
  --scale-rule-name http-rule --scale-rule-type http --scale-rule-http-concurrency 50

# Queue-based scaling (Service Bus) with a secret
az containerapp update -g rg-cont -n ca-worker --min-replicas 0 --max-replicas 30 \
  --scale-rule-name sb-rule --scale-rule-type azure-servicebus \
  --scale-rule-metadata queueName=orders messageCount=20 --scale-rule-auth connection=sb-conn

# Blue/green: multiple revision mode + traffic split
az containerapp revision set-mode -g rg-cont -n ca-api --mode multiple
az containerapp update -g rg-cont -n ca-api --image acrcontoso01.azurecr.io/api:v2 --revision-suffix v2
az containerapp ingress traffic set -g rg-cont -n ca-api --revision-weight ca-api--v1=80 ca-api--v2=20
az containerapp revision list -g rg-cont -n ca-api -o table
az containerapp logs show -g rg-cont -n ca-api --follow
```

### ⚠️ Exam traps
- "Pay nothing when idle" → Container Apps **Consumption** with **min replicas = 0**. ACI and App Service can't scale to zero.
- "The app scales on CPU but never reaches zero" → by design. **CPU/memory rules need at least one replica**.
- "Run 80/20 traffic between v1 and v2" → **Multiple** revision mode + traffic weights.
- "The app is reachable only by other apps in the environment" → **internal** ingress.
- "Changed a secret, but the running replicas didn't pick it up" → secret changes **don't create a new revision**. **Restart the revision** or create a new one.

---

## 5. App Service Plans

### Tiers
| Tier | Compute | Max instances | **Autoscale** | **Slots** | Custom domain | TLS binding | Backups | Notes |
|---|---|---|---|---|---|---|---|---|
| **Free (F1)** | Shared | 1 | ❌ | ❌ | ❌ | ❌ | ❌ | 60 CPU-min/day |
| **Shared (D1)** | Shared | 1 | ❌ | ❌ | ✅ | ❌ | ❌ | Windows only |
| **Basic (B1–B3)** | Dedicated | **3** (manual) | ❌ | ❌ | ✅ | ✅ | ✅ (production slot only) | Dev/test, low traffic |
| **Standard (S1–S3)** | Dedicated | **10** | ✅ (rules) | **5** | ✅ | ✅ | ✅ | Classic production entry point |
| **Premium v3/v4 (P*v3, P*v4)** | Dedicated, faster | **30** | ✅ rules + **automatic scaling** | **20** | ✅ | ✅ | ✅ | Zone redundancy, more memory per core |
| **Isolated v2 (I*v2)** | **App Service Environment v3**, single-tenant in your VNet | **100** | ✅ | 20 | ✅ | ✅ | ✅ | Full network isolation |

### Plan rules
- The plan defines the **region, OS (Windows/Linux), tier and instance count**. **All apps in the plan share the same instances**, and a scale-out scales **every app** in the plan.
- **Scale up** = change the tier/size (more CPU/RAM/features). **Scale out** = add instances.
- An app can be **moved to another plan only within the same resource group and region** (the same "webspace"). Moving it to another region means **recreating** it (or cloning or backup/restore).
- **Linux and Windows apps can't share a plan.**
- **Zone redundancy**: Premium v2+ or Isolated v2. Set it at plan creation for older plans. Newer plans can toggle it.

### Scaling options
| Option | Tier | Behavior |
|---|---|---|
| **Manual** | Basic+ | Fixed instance count |
| **Rules-based autoscale** (Azure Monitor) | **Standard+** | Metric rules (CPU %, memory %, HTTP queue length, data in/out) or schedules on the **plan** |
| **Automatic scaling** | **Premium v2/v3/v4** | Platform-managed, HTTP-traffic-driven, with **pre-warmed instances** and a per-app max burst. No rules to write |

```bash
az appservice plan create -g rg-web -n asp-prod --sku P1V3 --is-linux --number-of-workers 2 --zone-redundant
az webapp create -g rg-web -p asp-prod -n app-contoso-prod --runtime "DOTNETCORE:8.0"

# Scale up (tier) / scale out (instances)
az appservice plan update -g rg-web -n asp-prod --sku P2V3
az appservice plan update -g rg-web -n asp-prod --number-of-workers 4

# Rules-based autoscale on the PLAN
PLAN_ID=$(az appservice plan show -g rg-web -n asp-prod --query id -o tsv)
az monitor autoscale create -g rg-web --resource $PLAN_ID -n as-asp-prod --min-count 2 --max-count 10 --count 2
az monitor autoscale rule create -g rg-web --autoscale-name as-asp-prod \
  --condition "CpuPercentage > 70 avg 10m" --scale out 1
az monitor autoscale rule create -g rg-web --autoscale-name as-asp-prod \
  --condition "CpuPercentage < 30 avg 15m" --scale in 1

# Automatic scaling (Premium)
az appservice plan update -g rg-web -n asp-prod --elastic-scale true --max-elastic-worker-count 20
```
```powershell
New-AzAppServicePlan -ResourceGroupName rg-web -Name asp-prod -Location westeurope -Tier PremiumV3 `
  -WorkerSize Small -NumberofWorkers 2 -Linux
New-AzWebApp -ResourceGroupName rg-web -Name app-contoso-prod -AppServicePlan asp-prod -Location westeurope
Set-AzAppServicePlan -ResourceGroupName rg-web -Name asp-prod -Tier Standard -NumberofWorkers 3
```

### ⚠️ Exam traps
- "Need **autoscale** at the lowest cost" → **Standard (S1)**.
- "Need **deployment slots** at the lowest cost" → **Standard (S1)**. Basic has **no slots**.
- "Need a **custom domain with TLS** at the lowest cost" → **Basic (B1)**.
- "Need **more than 10 instances**" → **Premium v3** (up to 30). For **more than 30**, or **network isolation**, use **Isolated v2 / ASE v3**.
- "Move the app to a plan in **another region**" → not supported. Recreate or clone it.
- "App A is CPU-heavy and slows App B" → they share the plan's instances. **Move one app to its own plan**.

---

## 6. Custom Domains, Certificates & TLS

### Custom domain mapping
| Domain | DNS records needed |
|---|---|
| **Subdomain** (`www.contoso.com`) | **CNAME** `www` → `app-contoso-prod.azurewebsites.net` **+** TXT `asuid.www` = the app's **Custom Domain Verification ID** |
| **Apex / root** (`contoso.com`) | **A** record `@` → the app's inbound IP **+** TXT `asuid` = the verification ID |
| **Wildcard** (`*.contoso.com`) | CNAME `*` + TXT `asuid` |
| Pre-validate without downtime (migration) | Add **only** the `asuid` TXT record first, bind the domain, then switch the CNAME/A |

The minimum tier for a custom domain is **Shared (D1)**. A TLS binding needs **Basic (B1)** or higher.

### Certificate options
| Option | Cost | Wildcard | Exportable | Renewal | Notes |
|---|---|---|---|---|---|
| **App Service Managed Certificate** | **Free** | ❌ | ❌ | Auto | Basic+. Domain must point **directly** to the app (CNAME/A), not through Traffic Manager. No private apps |
| **App Service Certificate** (purchased) | Paid | ✅ (wildcard SKU) | ✅ via Key Vault | Auto-renew | Stored in **Key Vault** |
| **Import from Key Vault** | — | ✅ | — | Synced from KV | The App Service resource provider (or the app's managed identity) needs **read access to secrets** |
| **Upload PFX** | — | ✅ | — | Manual | **Password-protected PFX**, private key included, **≥ 2048-bit RSA**, full chain |

### TLS bindings & settings
- **SNI SSL**: multiple certs on a shared IP. This is the norm and works with modern clients.
- **IP-based SSL**: dedicated IP. **The app's inbound IP changes**, so **update the A record**.
- **HTTPS Only**: redirects HTTP → HTTPS.
- **Minimum TLS version**: default **1.2**, and **1.3** is supported. It's set separately for the **SCM site**.
- **Client certificates (mTLS)**: Required / Optional / Ignore, with exclusion paths.

```bash
az webapp show -g rg-web -n app-contoso-prod --query customDomainVerificationId -o tsv
az webapp config hostname add -g rg-web --webapp-name app-contoso-prod --hostname www.contoso.com

# Free managed certificate + SNI binding
az webapp config ssl create -g rg-web -n app-contoso-prod --hostname www.contoso.com
THUMB=$(az webapp config ssl list -g rg-web --query "[?subjectName=='www.contoso.com'].thumbprint" -o tsv)
az webapp config ssl bind -g rg-web -n app-contoso-prod --certificate-thumbprint $THUMB --ssl-type SNI

# Upload PFX / import from Key Vault
az webapp config ssl upload -g rg-web -n app-contoso-prod --certificate-file wild.pfx --certificate-password '<pwd>'
az webapp config ssl import -g rg-web -n app-contoso-prod --key-vault kv-certs --key-vault-certificate-name wild-contoso

az webapp update -g rg-web -n app-contoso-prod --https-only true
az webapp config set -g rg-web -n app-contoso-prod --min-tls-version 1.2 --ftps-state Disabled
```
```powershell
New-AzWebAppSSLBinding -ResourceGroupName rg-web -WebAppName app-contoso-prod -Name www.contoso.com `
  -CertificateFilePath .\wild.pfx -CertificatePassword '<pwd>' -SslState SniEnabled
```

### ⚠️ Exam traps
- "**Free** certificate for `*.contoso.com`" → **not possible**. Managed certificates don't support wildcards.
- "After enabling **IP-based SSL**, the site is unreachable through `contoso.com`" → the **A record** still points to the old IP.
- "Domain validation fails" → the **`asuid` TXT** record is missing or wrong, or DNS hasn't propagated.
- "A CNAME at the apex" → invalid DNS. Use an **A record** (or an alias record in Azure DNS).

---

## 7. Backup & Restore

| | **Automatic backups** | **Custom backups** |
|---|---|---|
| Tiers | Basic, Standard, Premium, Isolated | Basic, Standard, Premium, Isolated |
| Configuration | **None**. On by default | Requires a **storage account + container** (SAS-based access) |
| Frequency / retention | Hourly, **30 days** retention | Scheduled (hours/days) or on-demand. Retention is configurable |
| Max size | **30 GB** | **10 GB**, of which **4 GB** can be a linked database |
| Partial backups (exclude folders) | ❌ | ✅ (`_backup.filter`) |
| Linked databases | ❌ | ✅ (support **ends 31 Mar 2028**) |
| Basic tier | Production slot only | Production slot only |

### Restore behavior
- The **target app or slot is stopped during the restore**. **Restore to a staging slot, then swap** to minimize downtime.
- You can restore to a **new app** or to **another slot**, and you can choose whether to restore the site configuration.
- For a storage account behind a firewall, the app needs **VNet integration** with a route to that storage.

```bash
# On-demand custom backup to storage (container SAS URL)
az webapp config backup create -g rg-web --webapp-name app-contoso-prod \
  --container-url "https://stbackups.blob.core.windows.net/webapp?<SAS>" --backup-name manual-2026-12-06

# Schedule: every 24h, keep 30 days, keep at least one
az webapp config backup update -g rg-web --webapp-name app-contoso-prod \
  --container-url "https://stbackups.blob.core.windows.net/webapp?<SAS>" \
  --frequency 1d --retention 30 --retain-one true

az webapp config backup list -g rg-web --webapp-name app-contoso-prod -o table
az webapp config backup restore -g rg-web --webapp-name app-contoso-prod --backup-name manual-2026-12-06 \
  --container-url "<SAS-url>" --target-name app-contoso-prod --overwrite
```

---

## 8. Networking Settings

### Inbound vs. outbound features (most-tested distinction)
| Direction | Feature | Purpose | Tier |
|---|---|---|---|
| **Inbound** | **Access restrictions** | Allow or deny by IP, **service tag** (for example `AzureFrontDoor.Backend` + an `X-Azure-FDID` header check) or **service endpoint subnet**. Rules are evaluated by **priority**, and the **SCM site** has separate rules (or "use main site rules") | All |
| **Inbound** | **Private endpoint** | Private IP in your VNet for inbound traffic. You can then disable public access | Basic+ |
| **Inbound** | **App-assigned address** (IP SSL) | Dedicated inbound IP | Basic+ |
| **Outbound** | **VNet integration** (regional) | Lets the app **call** resources in or through a VNet (private endpoints, on-premises via VPN/ER) | Basic+ |
| **Outbound** | **Hybrid Connections** | Reach a specific `host:port` on-premises through a relay agent, without a VPN | Basic+ |
| **Outbound** | **NAT Gateway** (via VNet integration) | A static outbound IP | Basic+ |
| Both | **ASE v3** | The app runs inside your VNet | Isolated v2 |

### VNet integration rules
- Use a **dedicated subnet** delegated to `Microsoft.Web/serverFarms`: **/28 minimum**, **/26 recommended**. Each plan instance uses an IP, and scaling or slot swaps need headroom.
- **Route All** (`vnetRouteAllEnabled`) sends **all outbound traffic** into the VNet, so UDRs, NSGs, NAT Gateway and Azure Firewall apply. It's the default in newer configurations.
- VNet integration is **outbound only**. It does **not** make the app privately reachable. For that, use a **private endpoint**.
- To resolve **private DNS zones** (for example `privatelink.database.windows.net`), the integrated VNet must be linked to the zone, or the app needs `WEBSITE_DNS_SERVER` pointed at custom DNS.

```bash
# Outbound: VNet integration + route all
az webapp vnet-integration add -g rg-web -n app-contoso-prod --vnet vnet-spoke1 --subnet snet-appsvc-int
az webapp config set -g rg-web -n app-contoso-prod --vnet-route-all-enabled true

# Inbound: allow only Front Door with this FDID, deny the rest
az webapp config access-restriction add -g rg-web -n app-contoso-prod --rule-name allow-afd --priority 100 \
  --action Allow --service-tag AzureFrontDoor.Backend --http-header x-azure-fdid=<front-door-id>
az webapp config access-restriction set -g rg-web -n app-contoso-prod --use-same-restrictions-for-scm-site true

# Inbound private: private endpoint (groupId = sites)
az network private-endpoint create -g rg-web -n pe-app-contoso --vnet-name vnet-hub --subnet snet-pe \
  --private-connection-resource-id $(az webapp show -g rg-web -n app-contoso-prod --query id -o tsv) \
  --group-id sites --connection-name pec-app
```

### ⚠️ Exam traps
- "The web app must reach a SQL DB **through its private endpoint**" → **VNet integration** (outbound) + a DNS zone link. A private endpoint on the **app** doesn't help with outbound calls.
- "Internal users must reach the app **privately**" → a **private endpoint on the app**. VNet integration doesn't provide this.
- "Access restrictions block the Kudu/SCM site unexpectedly" (or don't block it) → the SCM site has **separate rules**.
- "The app needs a **static outbound IP** for a partner allow-list" → VNet integration + **NAT Gateway**. The default outbound IPs are shared and can change with a scale-up across tiers.

---

## 9. Deployment Slots

### Rules
- Slots are **live apps** with their own hostname (`app-contoso-prod-staging.azurewebsites.net`). They run on the **same plan instances** and share its resources.
- **Standard: 5 slots**, Premium: **20**, Isolated: **20**. **Basic and below: none.**
- **Swap**: warms the source slot by applying the target slot's settings and hitting the app, **then switches routing**. There's **no cold start in production**, and you **roll back by swapping again**.

### What swaps and what stays (exam favorite)
| **Swapped** (follows the code) | **Not swapped** (stays with the slot) |
|---|---|
| General settings (framework version, 32/64-bit, web sockets) | **Publishing endpoints** |
| **App settings** and **connection strings** (unless marked **Deployment slot setting**, a "sticky" setting) | **Custom domain names** |
| Handler mappings | **Non-public certificates and TLS bindings** |
| Public certificates | **Scale settings** |
| WebJobs content | **WebJobs schedulers** |
| Path mappings | **IP / access restrictions** |
| | **Always On**, diagnostic settings, CORS |
| | **VNet integration**, **managed identities** |
| | Settings ending in `_EXTENSION_VERSION` |

> 🎯 "Staging must use the **staging DB**, and production must use the **production DB**, after a swap" → mark the connection string as a **Deployment slot setting** (sticky).

### Swap features
- **Swap with preview** (multi-phase): phase 1 applies the target settings to the source and pauses so you can validate, phase 2 completes the swap. Cancel if validation fails.
- **Auto swap**: deploying to staging swaps to production automatically after warm-up. It's not supported on **Linux / Web App for Containers**.
- **Testing in production**: route **X% of traffic** to a slot. A client stays pinned through the `x-ms-routing-name` cookie.
- **Custom warm-up**: `applicationInitialization` in `web.config`, or the `WEBSITE_SWAP_WARMUP_PING_PATH` / `WEBSITE_SWAP_WARMUP_PING_STATUSES` app settings.

```bash
az webapp deployment slot create -g rg-web -n app-contoso-prod --slot staging --configuration-source app-contoso-prod

# Sticky (slot) setting
az webapp config appsettings set -g rg-web -n app-contoso-prod --slot staging \
  --slot-settings DB_CONN="Server=sql-staging;..."

# Swap, preview swap, reset
az webapp deployment slot swap -g rg-web -n app-contoso-prod --slot staging --target-slot production
az webapp deployment slot swap -g rg-web -n app-contoso-prod --slot staging --action preview
az webapp deployment slot swap -g rg-web -n app-contoso-prod --slot staging --action reset

# 10% of production traffic to staging
az webapp traffic-routing set -g rg-web -n app-contoso-prod --distribution staging=10

# Auto swap (Windows)
az webapp deployment slot auto-swap -g rg-web -n app-contoso-prod --slot staging --auto-swap-slot production
```
```powershell
New-AzWebAppSlot -ResourceGroupName rg-web -Name app-contoso-prod -Slot staging
Switch-AzWebAppSlot -ResourceGroupName rg-web -Name app-contoso-prod -SourceSlotName staging -DestinationSlotName production
```

### ⚠️ Exam traps
- "After a swap, production points to the staging database" → the connection string wasn't marked as a **slot setting**.
- "After a swap, the custom domain or certificate moved" → it **didn't**. Domains and TLS bindings stay with the slot.
- "The plan is **Basic**, and you need a staging slot" → **scale up to Standard**.
- "Roll back a bad release fastest" → **swap again**.
- "Scale production to 10 instances, but staging stays at 1" → **impossible**. Slots share the **plan**, and scale settings are per plan.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Architecture Center – Choose an Azure compute service](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree)
- [Azure Container Registry service tiers](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)
- [ACR roles and permissions](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-roles)
- [ACR Tasks overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview)
- [ACI container groups](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-groups)
- [ACI restart policies](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-restart-policy)
- [Mount an Azure Files share in ACI](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files)
- [Container Apps – Set scaling rules](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [Container Apps – Workload profiles overview](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview)
- [Container Apps – Quotas](https://learn.microsoft.com/en-us/azure/container-apps/quotas)
- [Container Apps – Revisions](https://learn.microsoft.com/en-us/azure/container-apps/revisions)
- [Container Apps – Networking](https://learn.microsoft.com/en-us/azure/container-apps/networking)
- [App Service plans overview](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)
- [Map a custom DNS name to App Service](https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain)
- [Add and manage TLS/SSL certificates in App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-certificate)
- [Back up and restore your app in App Service](https://learn.microsoft.com/en-us/azure/app-service/manage-backup)
- [App Service networking features](https://learn.microsoft.com/en-us/azure/app-service/networking-features)
- [App Service VNet integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)
- [App Service access restrictions](https://learn.microsoft.com/en-us/azure/app-service/overview-access-restrictions)
- [Set up staging environments (deployment slots)](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)
- [Azure subscription and service limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Tech Community – Azure Container Apps cost observability (workload profiles)](https://techcommunity.microsoft.com/blog/startupsatmicrosoftblog/understanding-azure-container-apps-costs-aca-compute-metrics-and-cost-observabil/4559672)
