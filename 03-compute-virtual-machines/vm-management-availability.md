# Virtual Machines: Sizing, Disks, Encryption, Availability, VMSS & Extensions

> **Exam domain:** Deploy and manage Azure compute resources (**20–25%**, skills measured as of April 17, 2026).
> **Skills covered:** Create a VM · Configure encryption at host · Move a VM to another RG, subscription or region · Manage VM sizes · Manage VM disks · Deploy VMs to availability zones and availability sets · Deploy and configure VM Scale Sets. Extensions and troubleshooting are included as operational context.

---

## 1. VM Creation Essentials

### Resources created with a VM (and what survives deletion)
| Resource | Created by default | Deleted with the VM? |
|---|---|---|
| VM (compute) | ✅ | — |
| OS managed disk | ✅ | Only if **"Delete with VM"** is checked (portal default: yes for new VMs) |
| Data disks | optional | Same per-disk `deleteOption` |
| NIC | ✅ | Per `deleteOption` |
| Public IP | optional | Per `deleteOption` |
| VNet / NSG | optional | ❌ Never. They're shared resources |

```bash
az vm create -g rg-app -n vm-web01 --image Ubuntu2204 --size Standard_D2s_v5 \
  --vnet-name vnet-spoke1 --subnet snet-app --public-ip-address "" --nsg "" \
  --admin-username azureuser --generate-ssh-keys --zone 1 \
  --os-disk-delete-option Delete --nic-delete-option Delete \
  --encryption-at-host true --assign-identity
```
```powershell
$cred = Get-Credential
New-AzVM -ResourceGroupName rg-app -Name vm-web02 -Location westeurope -Image Win2022Datacenter `
  -Size Standard_D2s_v5 -VirtualNetworkName vnet-spoke1 -SubnetName snet-app -Zone 2 `
  -Credential $cred -PublicIpAddressName "" -EncryptionAtHost
```

### Size naming convention (decode any SKU in the exam)
`Standard_D4ads_v5` = **D** family · **4** vCPU · **a** AMD · **d** local temp disk · **s** Premium storage capable · **v5** generation.

| Letter | Meaning |
|---|---|
| **s** | Supports **Premium SSD**. Without `s`, you **can't** attach Premium SSD |
| **d** | Has a local **temp disk** |
| **a** | AMD CPU |
| **p** | ARM-based (Ampere/Cobalt) CPU |
| **l** / **m** | Low memory / memory-intensive |
| **i** | Isolated (dedicated to one customer) |

| Family | Workload |
|---|---|
| **B** | Burstable (CPU credits): dev/test, low baseline |
| **D** | General purpose |
| **E** | Memory-optimized (databases, caches) |
| **F** | Compute-optimized (batch, web front ends) |
| **L** | Storage-optimized (high local NVMe throughput) |
| **M** | Very large memory (SAP HANA) |
| **N** (NC/ND/NV) | GPU |
| **H** | HPC |

### Single-VM SLA (depends on the disk type)
| Configuration | SLA |
|---|---|
| Single VM, **all disks Premium SSD / Premium SSD v2 / Ultra** | **99.9%** |
| Single VM, Standard SSD | 99.5% |
| Single VM, Standard HDD | 95% |
| 2+ VMs in an **Availability Set** | **99.95%** |
| 2+ VMs across **Availability Zones** | **99.99%** |

---

## 2. Managing VM Sizes (Resize)

### Rules
- Resizing a running VM causes a **restart**.
- If the target size is **available on the current hardware cluster**, the VM resizes with only a reboot.
- If it **isn't**, the VM must be **deallocated** first, so it can land on a different cluster.
- **Availability Set**: if the new size isn't available on the set's cluster, **all VMs in the set must be deallocated** before resizing, then started again.
- Some moves are blocked entirely: from a size **without** a temp disk to one **with** a temp disk (and vice versa), or between Gen1/Gen2 incompatible sizes. These require a redeploy or a different procedure.
- **Quota** is per region **and per VM family (vCPUs)**. "Operation could not be completed as it results in exceeding approved quota" → request a quota increase for that **family**, not the total.

```bash
az vm list-vm-resize-options -g rg-app -n vm-web01 -o table   # sizes valid on the CURRENT cluster
az vm resize -g rg-app -n vm-web01 --size Standard_D4s_v5
az vm list-usage -l westeurope -o table                       # quota per family
```
```powershell
$vm = Get-AzVM -ResourceGroupName rg-app -Name vm-web01
$vm.HardwareProfile.VmSize = "Standard_D4s_v5"
Update-AzVM -VM $vm -ResourceGroupName rg-app
Get-AzVMSize -ResourceGroupName rg-app -VMName vm-web01   # available sizes for resize
```

### ⚠️ Exam traps
- "The desired size doesn't appear in the resize list" → **deallocate** the VM, and the full list for the region appears.
- "Change the size of a VM in an availability set to a size that's unavailable on its cluster" → **stop (deallocate) all VMs in the set**.
- Switching a VM from `D4s_v5` to `D4_v5` while it has **Premium SSD** disks → **fails**. The non-`s` size doesn't support Premium storage.

---

## 3. Managing VM Disks

### Disk types
| Type | Max IOPS (per disk) | OS disk? | Host caching | Zone/region notes | Use case |
|---|---|---|---|---|---|
| **Standard HDD** | ~2,000 | ✅ | ✅ | LRS / ZRS not available | Backup, non-critical |
| **Standard SSD** | ~6,000 | ✅ | ✅ | LRS / **ZRS** | Web servers, light apps |
| **Premium SSD** | ~20,000 | ✅ | ✅ | LRS / **ZRS** | Production, needs an `s` VM size |
| **Premium SSD v2** | 80,000 | ❌ **data only** | ❌ | LRS | IOPS/throughput tuned **independently of size** |
| **Ultra Disk** | 400,000 | ❌ **data only** | ❌ | LRS | SAP HANA, top-tier DBs, transaction logs |

### Disk roles
- **OS disk**: persistent, registered as SATA drive `C:`/`/dev/sda`.
- **Temporary disk** (`D:` on Windows, `/dev/sdb1` or `/mnt` on Linux): **local to the host and NOT persistent**. Data is lost on **redeploy, deallocate, resize to another host, or host maintenance**. **Never store data there** (the Windows pagefile is OK).
- **Data disks**: the maximum count depends on the **VM size**.
- **Ephemeral OS disk**: stored on the local cache or temp disk. It's free, has low latency and **reimages fast**, but the VM **can't be stop-deallocated** (only reimaged/deleted) and **doesn't survive** host failures. It suits stateless VMSS.

### Host caching
| Setting | Use for |
|---|---|
| **ReadOnly** | Read-heavy data disks (SQL data files) |
| **None** | Write-heavy or sequential workloads (**SQL log files**), and disks larger than 4 TiB, where caching isn't supported |
| **ReadWrite** | OS disk (default). Only for apps that handle write-cache flushing |

Changing the caching on a data disk **detaches and re-attaches it**, so expect a brief I/O pause.

### Disk operations
| Operation | Requirement |
|---|---|
| **Expand data disk** | Usually **online**, with no downtime for most disk types. Then extend the partition in the OS |
| **Expand OS disk** | VM **deallocated** (classic rule) |
| **Shrink a disk** | ❌ **Not supported**. Create a smaller disk and copy the data |
| **Change type** (Standard ↔ Premium) | VM **deallocated** (or the disk detached) |
| **Change performance tier** (Premium SSD, without resizing) | Online, with a 12-hour cooldown between downgrades |
| **Detach data disk** | Online. Offline the volume in the OS first to avoid corruption |
| **Shared disk** (`maxShares` > 1) | Premium SSD / v2 / Ultra / Standard SSD. For clustered apps (WSFC, Pacemaker) |
| **Snapshot** | **Incremental** (cheaper, stored on Standard HDD, delta only) or **full** |

```bash
# Attach a new 256 GiB Premium data disk with ReadOnly caching
az vm disk attach -g rg-app --vm-name vm-web01 --name disk-data01 --new --size-gb 256 \
  --sku Premium_LRS --caching ReadOnly

# Expand the disk
az disk update -g rg-app -n disk-data01 --size-gb 512

# Convert type (VM must be deallocated)
az vm deallocate -g rg-app -n vm-web01
az disk update -g rg-app -n vm-web01_OsDisk_1 --sku Premium_LRS
az vm start -g rg-app -n vm-web01

# Incremental snapshot
az snapshot create -g rg-app -n snap-data01-$(date +%F) --source disk-data01 --incremental true
```
```powershell
$vm = Get-AzVM -ResourceGroupName rg-app -Name vm-web01
$diskCfg = New-AzDiskConfig -Location westeurope -CreateOption Empty -DiskSizeGB 256 -SkuName Premium_LRS -Zone 1
$disk = New-AzDisk -ResourceGroupName rg-app -DiskName disk-data02 -Disk $diskCfg
$vm = Add-AzVMDataDisk -VM $vm -Name disk-data02 -CreateOption Attach -ManagedDiskId $disk.Id -Lun 1 -Caching ReadOnly
Update-AzVM -VM $vm -ResourceGroupName rg-app
```

### ⚠️ Exam traps
- "Use Premium SSD v2 or Ultra as the **OS disk**" → **not supported**.
- "Data stored on `D:` disappeared after maintenance" → `D:` is the **temp disk**.
- "Reduce a 1 TiB disk to 512 GiB" → **not possible**.
- "A zonal VM in zone 1 must attach a disk in zone 2" → **not possible**. Disks must be in the **same zone**, or **ZRS** disks can attach to VMs in any zone.
- Ultra Disk/Premium SSD v2 need a **VM size that supports them**, and they're region- and zone-dependent.

---

## 4. Disk Encryption: Options Matrix

| Option | What is encrypted | Where | Key | Notes |
|---|---|---|---|---|
| **SSE with PMK** (platform-managed keys) | Managed disks, snapshots, images at rest | Storage service | Microsoft | **Always on**, can't be disabled |
| **SSE with CMK** | Same as above | Storage service | **Your key in Key Vault / Managed HSM** via a **Disk Encryption Set (DES)** | Key rotation, revocation |
| **Double encryption at rest** | Same + an infrastructure layer | Storage | PMK + CMK | DES type `EncryptionAtRestWithPlatformAndCustomerKeys` |
| **Encryption at host** ⭐ | **Temp disk + OS/data disk caches** + data flows to storage | **VM host** | PMK or CMK (DES) | **Exam skill.** Supersedes ADE for most cases |
| **Azure Disk Encryption (ADE)** | Inside the guest (BitLocker / DM-Crypt) | Guest OS | Key Vault | ⚠️ **Retires 15 Sep 2028**. No in-place migration to encryption at host |
| **Confidential disk encryption** | OS disk bound to the vTPM | Confidential VMs | PMK/CMK | DCasv5/ECasv5 etc. |

### Encryption at host: procedure
1. **Register the feature** on the subscription (one time).
2. The VM size must **support** it (most current sizes do).
3. To enable it on an **existing** VM, **deallocate** the VM first.
4. It's **incompatible with ADE**. A VM can't use both, and a VM that ever had ADE needs new disks and a new VM.

```bash
# 1) One-time subscription registration
az feature register --namespace Microsoft.Compute --name EncryptionAtHost
az feature show --namespace Microsoft.Compute --name EncryptionAtHost --query properties.state   # wait for "Registered"
az provider register -n Microsoft.Compute

# 2) Existing VM: deallocate -> enable -> start
az vm deallocate -g rg-app -n vm-web01
az vm update -g rg-app -n vm-web01 --set securityProfile.encryptionAtHost=true
az vm start -g rg-app -n vm-web01

# Scale set
az vmss update -g rg-app -n vmss-web --set virtualMachineProfile.securityProfile.encryptionAtHost=true
```
```powershell
Register-AzProviderFeature -FeatureName EncryptionAtHost -ProviderNamespace Microsoft.Compute
Stop-AzVM -ResourceGroupName rg-app -Name vm-web01 -Force
$vm = Get-AzVM -ResourceGroupName rg-app -Name vm-web01
Update-AzVM -VM $vm -ResourceGroupName rg-app -EncryptionAtHost $true
Start-AzVM -ResourceGroupName rg-app -Name vm-web01
```

### Customer-managed keys with a Disk Encryption Set
```bash
# Key Vault must have soft-delete + PURGE PROTECTION enabled
az keyvault create -g rg-sec -n kv-disks01 --enable-purge-protection true --enable-rbac-authorization true
az keyvault key create --vault-name kv-disks01 -n cmk-disks --protection software

KEY_URL=$(az keyvault key show --vault-name kv-disks01 -n cmk-disks --query key.kid -o tsv)
az disk-encryption-set create -g rg-sec -n des-cmk --key-url $KEY_URL --source-vault kv-disks01 \
  --encryption-type EncryptionAtRestWithCustomerKey --enable-auto-key-rotation true

# Grant the DES identity access to the key
DES_PRINCIPAL=$(az disk-encryption-set show -g rg-sec -n des-cmk --query identity.principalId -o tsv)
az role assignment create --assignee $DES_PRINCIPAL --role "Key Vault Crypto Service Encryption User" \
  --scope $(az keyvault show -n kv-disks01 --query id -o tsv)

# Apply to a disk (attached VM deallocated)
az disk update -g rg-app -n disk-data01 --encryption-type EncryptionAtRestWithCustomerKey --disk-encryption-set des-cmk
```

### ⚠️ Exam traps
- "Encrypt the **temp disk and caches**" → **encryption at host**. SSE doesn't cover them.
- "Enabling encryption at host fails with `EncryptionAtHost feature not enabled for subscription`" → register the **feature**.
- "Enable encryption at host on a **running** VM" → **deallocate first**.
- "Key Vault for a DES" → requires **purge protection**. The DES and the vault must be in the **same region and tenant**.
- **Deleting or disabling the CMK** makes the disks inaccessible, and VMs fail to start. That's the intended crypto-shredding behavior.
- New design questions that mention ADE → remember the **2028 retirement**. Encryption at host is the forward-looking answer.

---

## 5. Availability Sets vs. Availability Zones

| | **Availability Set** | **Availability Zones** |
|---|---|---|
| Protects against | **Rack/host failure** + **planned maintenance** inside **one datacenter** | **Entire datacenter failure** |
| Mechanism | **Fault domains** (FD: power/network rack, max **3**, region-dependent 2–3) and **update domains** (UD: reboot groups, **default 5, max 20**) | Physically separate zones **1, 2, 3** with independent power, cooling and networking |
| SLA | **99.95%** | **99.99%** |
| Latency between VMs | Lowest | Slightly higher (<2 ms round trip within a region) |
| Cost | Free (pay only for VMs) | Free, plus **inter-zone data transfer** charges |
| Assignment | **Only at creation time** | **Only at creation time** (zonal) |
| Combine both? | ❌ A VM can't be in an AS **and** a zone | |

### Rules
- A VM can be added to an availability set **only at creation**. To move an existing VM into an AS, **delete the VM (keep the disks) and recreate it** inside the AS.
- All VMs in an AS must be in the **same resource group** as the AS.
- Managed disks require an **"Aligned"** AS SKU. Classic AS + managed disks → convert to Aligned.
- Update domains are rebooted **one at a time**, with 30 minutes of recovery between them during platform maintenance.
- **Proximity placement groups** colocate VMs for the lowest latency. They can be combined with an AS. With zones, the PPG pins to one zone.
- An existing **non-zonal VM can now be moved into a zone**, using the zonal move feature or Resource Mover/ASR. For the exam, the safest answer is still **recreate**.

### Placement math (exam computes this)
"6 VMs in an AS with 2 FDs and 3 UDs" → each UD holds **2 VMs**. During planned maintenance, at most **2 VMs** (one UD) are down, and **4 remain**. In an FD failure, **3 VMs** go down.

```bash
az vm availability-set create -g rg-app -n avset-web --platform-fault-domain-count 2 \
  --platform-update-domain-count 5   # --sku Aligned is the default for managed disks
az vm create -g rg-app -n vm-web03 --image Win2022Datacenter --availability-set avset-web ...

az vm create -g rg-app -n vm-web-z2 --image Ubuntu2204 --zone 2 ...   # zonal VM
az vm list-skus -l westeurope --size Standard_D2s_v5 --zone -o table  # zone availability of a SKU
```
```powershell
New-AzAvailabilitySet -ResourceGroupName rg-app -Name avset-web -Location westeurope `
  -PlatformFaultDomainCount 2 -PlatformUpdateDomainCount 5 -Sku Aligned
```

### ⚠️ Exam traps
- "Protect against datacenter failure" → **Availability Zones**. An AS isn't enough.
- "Ensure at least N VMs remain during **planned maintenance**" → reason about **update domains**.
- "Ensure at least N VMs survive a **rack/power failure**" → reason about **fault domains**.
- "Add an existing VM to an AS" → **impossible without recreating** it.
- "Max fault domains" → **3** (some regions only 2). "Max update domains" → **20**.

---

## 6. Virtual Machine Scale Sets (VMSS)

### Orchestration modes
| | **Flexible** (default for new scale sets) | **Uniform** |
|---|---|---|
| VM model | Standard `Microsoft.Compute/virtualMachines` resources | Scale-set "instances" with an identical model |
| Mixed sizes / Spot + on-demand | ✅ | ❌ |
| Fault domain spreading | Max spreading or fixed FD count, across zones | FD/UD via placement groups |
| Max instances | 1,000 | 1,000 (platform image) / 600 (custom image) |
| Use case | Most new workloads, quorum-based apps, HA | Legacy large stateless fleets |

### Scaling
- **Manual**: set the instance count.
- **Autoscale** (Azure Monitor autoscale settings):
  - **Profile**: min / max / **default** instance count. The **default** count is used when metrics are unavailable.
  - **Rules**: metric (`Percentage CPU`, memory via guest metrics, App Insights, **queue length**) + time grain + statistic + operator + threshold + action + **cool down** (default **5 minutes**).
  - **Always pair scale-out with scale-in rules**. Autoscale also has **flapping protection**, so it won't scale in if the result would immediately trigger a scale-out.
  - **Schedule-based** profiles (business hours) and **predictive autoscale** (CPU, ML-based forecast).
- **Scale-in policy**: `Default` (balance across zones/FDs, then delete the **highest instance ID**), `NewestVM`, `OldestVM`. Add **instance protection** to keep specific VMs ("Protect from scale-in" / "Protect from scale-set actions").

### Upgrade policy (Uniform, and model updates in Flexible)
| Mode | Behavior |
|---|---|
| **Manual** | Existing instances keep the old model until you run `update-instances` / reimage |
| **Automatic** | All instances upgrade at once, in **random order**, which risks downtime |
| **Rolling** | Batches (max % unhealthy) with a pause. **Requires a health signal**: the LB health probe or the **Application Health extension** |

**Automatic OS image upgrades** and **automatic instance repairs** also require a **health signal**.

```bash
az vmss create -g rg-app -n vmss-web --image Ubuntu2204 --orchestration-mode Flexible \
  --vm-sku Standard_D2s_v5 --instance-count 2 --zones 1 2 3 --platform-fault-domain-count 1 \
  --vnet-name vnet-spoke1 --subnet snet-app --lb lb-web --backend-pool-name be-web \
  --upgrade-policy-mode Rolling --admin-username azureuser --generate-ssh-keys

# Autoscale: 2..10 instances, CPU-based out/in
VMSS_ID=$(az vmss show -g rg-app -n vmss-web --query id -o tsv)
az monitor autoscale create -g rg-app --resource $VMSS_ID -n as-vmss-web --min-count 2 --max-count 10 --count 2
az monitor autoscale rule create -g rg-app --autoscale-name as-vmss-web \
  --condition "Percentage CPU > 70 avg 10m" --scale out 2 --cooldown 5
az monitor autoscale rule create -g rg-app --autoscale-name as-vmss-web \
  --condition "Percentage CPU < 30 avg 10m" --scale in 1 --cooldown 5

# Scale-in policy + instance protection
az vmss update -g rg-app -n vmss-web --scale-in-policy OldestVM
az vmss update -g rg-app -n vmss-web --instance-id 3 --protect-from-scale-in true

# Manual scale
az vmss scale -g rg-app -n vmss-web --new-capacity 5
```
```powershell
$vmss = Get-AzVmss -ResourceGroupName rg-app -VMScaleSetName vmss-web
$vmss.Sku.Capacity = 5
Update-AzVmss -ResourceGroupName rg-app -VMScaleSetName vmss-web -VirtualMachineScaleSet $vmss
```

### ⚠️ Exam traps
- "Scale out when CPU > 70%, but instances never scale in" → **no scale-in rule** defined.
- "Autoscale doesn't add instances beyond 10" → the **max count** is hit, or the **vCPU quota** is reached.
- "Rolling upgrade fails to start" → there's **no health probe or Application Health extension**.
- "Scale based on the number of messages in a **Storage queue / Service Bus**" → autoscale rule on that **resource metric**. CPU isn't the only source.
- "Minimum of X VMs must always run, even when no metrics are available" → set the **default** and **minimum** counts.

---

## 7. Move a VM (RG · Subscription · Region)

| Target | Tool | Downtime / impact |
|---|---|---|
| **Another resource group** (same subscription) | `az resource move` / `Move-AzResource` / portal | **No downtime**. The resource ID changes |
| **Another subscription** (same Entra tenant) | Same tools | No downtime. **Same tenant required** |
| **Another region** | **Azure Resource Mover** (orchestrates with ASR) or **Azure Site Recovery**, or a backup and restore / image redeploy | Cutover downtime. A **new VM in the target region** |

### Move rules (RG / subscription)
- Move the VM **together with its dependents**: **managed disks, NIC(s), public IP**. The VNet can stay, or move with all its resources.
- **Both RGs are locked** for write/delete during the move, which can take up to 4 hours. The **region doesn't change**.
- **RBAC role assignments** scoped directly to the resource **aren't moved**. Re-create them.
- Cross-subscription moves require the target subscription to have the **resource provider registered** and enough **quota**.
- **Marketplace-plan VMs** require the plan to be available in the target subscription.
- VMs with **certificates from Key Vault** or **ADE** have limitations. Check the move-support matrix.
- **Validate first** with the `validateMoveResources` API.
- **Azure Backup**: you must **stop protection** (retain data) and remove restore point collections before moving, then reconfigure protection after the move.

```bash
# Collect VM + dependencies
VM_ID=$(az vm show -g rg-app -n vm-web01 --query id -o tsv)
OS_DISK=$(az vm show -g rg-app -n vm-web01 --query storageProfile.osDisk.managedDisk.id -o tsv)
NIC_ID=$(az vm show -g rg-app -n vm-web01 --query "networkProfile.networkInterfaces[0].id" -o tsv)

# Validate (returns 202/204 when OK)
az resource invoke-action --action validateMoveResources \
  --ids "/subscriptions/<sub>/resourceGroups/rg-app" \
  --request-body "{\"resources\":[\"$VM_ID\",\"$OS_DISK\",\"$NIC_ID\"],\"targetResourceGroup\":\"/subscriptions/<sub>/resourceGroups/rg-app2\"}"

# Move to another RG (add --destination-subscription-id for cross-subscription)
az resource move --destination-group rg-app2 --ids $VM_ID $OS_DISK $NIC_ID
```
```powershell
$vm  = Get-AzVM -ResourceGroupName rg-app -Name vm-web01
$ids = @($vm.Id, $vm.StorageProfile.OsDisk.ManagedDisk.Id, $vm.NetworkProfile.NetworkInterfaces[0].Id)
Move-AzResource -DestinationResourceGroupName rg-app2 -ResourceId $ids              # same subscription
Move-AzResource -DestinationSubscriptionId <subId> -DestinationResourceGroupName rg-app2 -ResourceId $ids
```

### ⚠️ Exam traps
- "Move a VM to **another region** using `Move-AzResource`" → **wrong**. Use **Azure Resource Mover** (or ASR).
- "Move to a subscription in **another tenant**" → not supported directly. Use an alternative such as a backup, a redeploy, or transferring the subscription.
- "After moving, the help desk lost access to the VM" → the **resource-scoped RBAC** assignment wasn't moved.
- Moving a VM **doesn't change its region**, even if the target RG's "location" metadata is different.

---

## 8. VM Extensions & Operations

### Custom Script Extension (CSE)
| Property | Value |
|---|---|
| Publisher/type | Windows: `Microsoft.Compute/CustomScriptExtension` · Linux: `Microsoft.Azure.Extensions/CustomScript` (v2) |
| Runs as | **SYSTEM** / **root** |
| Timeout | **90 minutes** |
| Instances per VM | **One CSE per VM**. Combine scripts into one, or use **Run Command (managed)** for multiple |
| Re-run | Running the **same config is a no-op**. Change `commandToExecute`/`fileUris`, or bump `forceUpdateTag` (`--force-update`) |
| Secrets | Put the storage key, SAS URLs and commands in **`protectedSettings`**, which are encrypted and only decrypted on the VM. Prefer **managed identity** to fetch blobs |
| Prerequisite | The **VM Agent** is running and the VM has outbound access to the script source (GitHub, Storage) |
| Logs | Win: `C:\WindowsAzure\Logs\Plugins\Microsoft.Compute.CustomScriptExtension\` · Linux: `/var/log/azure/custom-script/handler.log`, downloads in `/var/lib/waagent/custom-script/download/` |

> ⚠️ Scripts that **reboot** the VM break the extension state. Avoid reboots, or handle them through a separate mechanism.

```bash
# Linux CSE
az vm extension set -g rg-app --vm-name vm-web01 --publisher Microsoft.Azure.Extensions --name CustomScript \
  --version 2.1 --settings '{"fileUris":["https://stscripts.blob.core.windows.net/s/install.sh"]}' \
  --protected-settings '{"commandToExecute":"bash install.sh","managedIdentity":{}}'

# Windows CSE
az vm extension set -g rg-app --vm-name vm-web02 --publisher Microsoft.Compute --name CustomScriptExtension \
  --version 1.10 --settings '{"commandToExecute":"powershell -ExecutionPolicy Unrestricted -Command Install-WindowsFeature Web-Server"}'

az vm extension list -g rg-app --vm-name vm-web01 -o table
```
```powershell
Set-AzVMCustomScriptExtension -ResourceGroupName rg-app -VMName vm-web02 -Name CSE -Location westeurope `
  -FileUri "https://stscripts.blob.core.windows.net/s/setup.ps1" -Run "setup.ps1"
```

### Other operational tools
| Tool | Use |
|---|---|
| **Run Command** | Run a script without network access to the VM (it goes through the agent). Action run commands run **one at a time**. Managed (v2) supports multiple and async runs |
| **VMAccess extension** (`az vm user update` / "Reset password") | Reset the local admin password or SSH key, reset the RDP config |
| **Boot diagnostics** | Screenshot + serial log. **Managed storage** is recommended |
| **Serial console** | Text console access even when networking is broken. **Requires boot diagnostics** and a **local password user** |
| **Redeploy** | Moves the VM to a **new host**. **Temp disk data is lost**. Fixes host-level connectivity issues |
| **Reapply** | Re-runs the VM provisioning state. Fixes a "Failed" state |
| **Azure Monitor Agent** extension | Logs and metrics to Log Analytics through Data Collection Rules |

```bash
az vm run-command invoke -g rg-app -n vm-web02 --command-id RunPowerShellScript --scripts "Get-Service W3SVC"
az vm user update -g rg-app -n vm-web02 --username localadmin --password '<NewP@ss>'
az vm boot-diagnostics enable -g rg-app -n vm-web01
az vm boot-diagnostics get-boot-log -g rg-app -n vm-web01
az vm redeploy -g rg-app -n vm-web01
```
```powershell
Invoke-AzVMRunCommand -ResourceGroupName rg-app -VMName vm-web02 -CommandId RunPowerShellScript `
  -ScriptString "Get-NetFirewallProfile | Select Name, Enabled"
```

### "Can't RDP/SSH" troubleshooting order
1. Is the VM **running**, with the agent ready? Check **Boot diagnostics**: maybe it's stuck in Windows Update or a boot failure.
2. Run **IP flow verify** on port 3389/22. Is an NSG blocking it at the NIC or subnet?
3. Is there a **public IP or Bastion path**? Is a UDR forcing return traffic elsewhere?
4. **Guest firewall / RDP service** → use Run Command or the **Serial console**.
5. Credentials → **Reset password** (VMAccess).
6. Still broken → **Redeploy**.

### Spot VMs & cost levers (quick reference)
- **Spot**: up to 90% discount and **no SLA**. Eviction policy is **Deallocate** (disks are kept and still billed) or **Delete**. Eviction happens on **capacity** or when the **price exceeds your max price** (`-1` = never evict for price).
- **Azure Hybrid Benefit**: reuse Windows Server / SQL licenses with SA (`--license-type Windows_Server`).
- **Reservations / Savings plans**: 1- or 3-year commitment. Billing only, so no redeploy is needed.
- **Stopped (OS) ≠ deallocated.** A VM stopped from inside the OS is **still billed for compute**. Use `az vm deallocate`.

---

## Sources
- [AZ-104 study guide – Skills measured as of April 17, 2026](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [VM size naming conventions](https://learn.microsoft.com/en-us/azure/virtual-machines/vm-naming-conventions)
- [Resize a virtual machine](https://learn.microsoft.com/en-us/azure/virtual-machines/resize-vm)
- [Azure managed disk types](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
- [Ephemeral OS disks](https://learn.microsoft.com/en-us/azure/virtual-machines/ephemeral-os-disks)
- [Overview of managed disk encryption options](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption-overview)
- [Enable end-to-end encryption using encryption at host (CLI)](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-enable-host-based-encryption-cli)
- [Migrate from Azure Disk Encryption to encryption at host (ADE retirement 15 Sep 2028)](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption-migrate)
- [Message center AZ493779 – Retirement: Azure Disk Encryption](https://mc.merill.net/message/AZ493779)
- [Availability options for Azure VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/availability)
- [Availability sets overview](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview)
- [VMSS orchestration modes](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)
- [VMSS scale-in policy](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-scale-in-policy)
- [Move resources to a new resource group or subscription](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- [Move guidance for virtual machines](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-limitations/virtual-machines-move-limitations)
- [Azure Resource Mover overview](https://learn.microsoft.com/en-us/azure/resource-mover/overview)
- [Custom Script Extension for Windows](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows)
- [Custom Script Extension v2 for Linux](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-linux)
- [Run Command overview](https://learn.microsoft.com/en-us/azure/virtual-machines/run-command-overview)
- [Azure VM troubleshooting documentation](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/welcome-virtual-machines)
- [GitHub – Azure Quickstart Templates (VM / VMSS samples)](https://github.com/Azure/azure-quickstart-templates)
