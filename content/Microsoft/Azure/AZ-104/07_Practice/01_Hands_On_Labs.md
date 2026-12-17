---
tags: [azure, az-104, labs, hands-on, practice]
created: 2026-10-21
source:
  - AZ-104 course demos (all modules)
  - https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator
---

# 01 — Hands-on labs

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 7 — Practice|Practice]]

Twelve labs plus a setup lab that cover every exam domain. Each lab has a **goal**, **steps**, **validation**, **cleanup** and a **stretch** task.

> [!warning] Before you start
> Use a dedicated lab subscription/resource group. Set a budget. Delete `rg-az104-lab` at the end of each session (or at least weekly). App Gateway, Bastion, Firewall and VPN gateways bill hourly even when idle — the labs flag these.

## Common setup

```bash
# Variables used throughout
RG=rg-az104-lab
LOC=westeurope
az login
az account set --subscription "<your-lab-subscription>"
az group create --name $RG --location $LOC
```

Portal equivalents are noted where the GUI teaches more than the CLI.

---

## Lab 0 — Set up your lab environment

**Goal:** a working subscription, CLI, budget and editor before you build anything.

**Cost:** €0.

### Steps

1. **Subscription** — use a free account, pay-as-you-go, or Visual Studio credits. Never use production.
2. **Install the Azure CLI** (Windows):

   ```powershell
   winget install -e --id Microsoft.AzureCLI
   az version
   ```

   macOS: `brew install azure-cli`. Linux: see the [install docs](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

3. **Install Azure PowerShell** (optional but useful for the exam):

   ```powershell
   Install-Module -Name Az -Repository PSGallery -Force -AllowClobber
   Connect-AzAccount
   ```

4. **Sign in and select the subscription:**

   ```bash
   az login
   az account list --output table
   az account set --subscription "<your-lab-subscription>"
   az account show
   ```

5. **Create the lab resource group and a budget:**

   ```bash
   az group create --name rg-az104-lab --location westeurope
   ```

   Portal: **Cost Management + Billing → Budgets → Add** (€20/month, alerts at 50/80/100%).

6. **Cloud Shell alternative** — open [shell.azure.com](https://shell.azure.com) if you can't install the CLI. It is pre-authenticated and persists files in `$HOME`.

7. **VS Code + Bicep extension** — install [VS Code](https://code.visualstudio.com/) and the **Bicep** extension for validation and visualisation.

### Validate

```bash
az account show --query "{name:name, id:id, tenant:tenantId}"
az group show -n rg-az104-lab --query "{name:name, location:location}"
```

### Cleanup

Keep the resource group for the other labs. Delete it at the end of the course:

```bash
az group delete -n rg-az104-lab --yes --no-wait
```

### Stretch

Open Cloud Shell, run `az interactive`, and use `az find "create vm"` to explore the CLI's built-in examples.

---

## Lab 1 — Governance foundation

**Goal:** build the resource hierarchy, tags, budget, policy and lock.

**Services:** management groups, resource group, tags, Cost Management, Azure Policy, locks.
**Cost:** €0.

### Steps

```bash
# 1. Resource group with tags
az group create -n $RG -l $LOC
az group update -n $RG --set tags.environment=lab tags.owner=you@example.com tags.costCenter=LAB-104

# 2. Budget with alerts (portal is easier: Cost Management + Billing → Budgets)
az consumption budget create \
  --budget-name budget-az104-lab \
  --amount 20 \
  --time-grain Monthly \
  --category Cost \
  --resource-group $RG \
  --start-date 2026-10-01 --end-date 2026-12-31

# 3. Find and assign the built-in "Allowed locations" policy
POLICY_ID=$(az policy definition list --query "[?displayName=='Allowed locations'].name | [0]" -o tsv)
az policy assignment create \
  --name allowed-locations-lab \
  --policy "$POLICY_ID" \
  --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG \
  --params '{"listOfAllowedLocations":{"value":["westeurope","northeurope"]}}'

# 4. Lock the resource group
az lock create --name lock-no-delete --lock-type CanNotDelete --resource-group $RG
```

Portal: **Management groups** → create `mg-az104-lab` and move the lab subscription under it (optional, needs tenant permissions). **Policy → Compliance** to see the assignment.

### Validate

```bash
az group show -n $RG --query tags
az policy assignment list --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG -o table
az lock list --resource-group $RG -o table
```

### Cleanup

```bash
az lock delete --name lock-no-delete --resource-group $RG
az group delete -n $RG --yes --no-wait
```

### Stretch

Create a custom policy that requires an `owner` tag and assign it at the management group with `Audit` in dev and `Deny` in prod.

---

## Lab 2 — Identity and least privilege

**Goal:** create users/groups, assign roles at different scopes, build a custom role.

**Services:** Entra ID, RBAC.
**Cost:** €0 (P1 features need a trial licence).

### Steps

```bash
# Users
az ad user create --display-name "Lab Ana" --user-principal-name ana.lab@<tenant>.onmicrosoft.com \
  --password "LabPass-2026!" --force-change-password-next-sign-in true

az ad user create --display-name "Lab Rui" --user-principal-name rui.lab@<tenant>.onmicrosoft.com \
  --password "LabPass-2026!" --force-change-password-next-sign-in true

# Groups
az ad group create --display-name "grp-lab-readers" --mail-nickname "grp-lab-readers"
az ad group create --display-name "grp-lab-contributors" --mail-nickname "grp-lab-contributors"

# Add members (get object IDs first)
ANA_ID=$(az ad user show --id ana.lab@<tenant>.onmicrosoft.com --query id -o tsv)
az ad group member add --group "grp-lab-readers" --member-id $ANA_ID

# Role assignments
az role assignment create --assignee-object-id <readers-group-id> --assignee-principal-type Group \
  --role Reader --scope /subscriptions/$(az account show --query id -o tsv)

az role assignment create --assignee-object-id <contributors-group-id> --assignee-principal-type Group \
  --role Contributor --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG
```

Custom role: use the `Shop VM Operator` JSON from [[02_RBAC|RBAC]] and:

```bash
az role definition create --role-definition shop-vm-operator.json
az role assignment create --assignee-object-id $ANA_ID --assignee-principal-type User \
  --role "Shop VM Operator" --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RG
```

Portal: **Entra ID → Password reset** → enable SSPR for `grp-lab-readers`, require 2 methods. **Entra ID → Company branding** → add a sign-in background.

### Validate

```bash
az role assignment list --assignee $ANA_ID --all -o table
```

Sign in as Ana in a private browser and try to create a resource group (should fail) and start/stop a VM (should succeed if the custom role is assigned).

### Cleanup

```bash
az ad group delete --group "grp-lab-readers"
az ad group delete --group "grp-lab-contributors"
az ad user delete --id ana.lab@<tenant>.onmicrosoft.com
az ad user delete --id rui.lab@<tenant>.onmicrosoft.com
az role definition delete --name "Shop VM Operator"
```

### Stretch

Use **Check access** in the portal to explain why Ana can read a storage account but not its blobs. Add `Storage Blob Data Reader` and retest.

---

## Lab 3 — Storage end-to-end

**Goal:** create an account, upload blobs, protect them, tier them, and share one safely.

**Services:** Storage account, Blob, lifecycle, SAS, soft delete.
**Cost:** < €1 for the lab.

### Steps

```bash
# 1. Standard GPv2, ZRS, Hot
az storage account create -n staz104lab$RANDOM -g $RG -l $LOC \
  --sku Standard_ZRS --kind StorageV2 --access-tier Hot \
  --min-tls-version TLS1_2 --allow-blob-public-access false --https-only true

SA=$(az storage account list -g $RG --query "[0].name" -o tsv)

# Owner/Contributor are CONTROL PLANE only. Grant yourself data-plane access:
ME=$(az ad signed-in-user show --query id -o tsv)
az role assignment create --assignee $ME --role "Storage Blob Data Owner" \
  --scope $(az storage account show -n $SA -g $RG --query id -o tsv)
# Wait 1–2 minutes for the role assignment to propagate.

# 2. Container and upload
az storage container create -n data --account-name $SA --auth-mode login
echo "hello az-104" > hello.txt
az storage blob upload -c data -n hello.txt -f hello.txt --account-name $SA --auth-mode login

# 3. Versioning + soft delete
az storage account blob-service-properties update --account-name $SA -g $RG \
  --enable-versioning true --enable-delete-retention true --delete-retention-days 7

# 4. Lifecycle: Cool after 30 days, Archive after 90, delete after 365
az storage account management-policy create --account-name $SA -g $RG --policy @policy.json

# 5. Read-only SAS for 2 hours
az storage blob generate-sas -c data -n hello.txt --account-name $SA \
  --permissions r --expiry $(date -u -d "+2 hours" +%Y-%m-%dT%H:%MZ) \
  --auth-mode key --full-uri
```

`policy.json`:

```json
{
  "rules": [{
    "name": "tier-data",
    "enabled": true,
    "type": "Lifecycle",
    "definition": {
      "filters": { "blobTypes": ["blockBlob"], "prefixMatch": ["data/"] },
      "actions": {
        "baseBlob": {
          "tierToCool": { "daysAfterModificationGreaterThan": 30 },
          "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
          "delete": { "daysAfterModificationGreaterThan": 365 }
        }
      }
    }
  }]
}
```

### Validate

- `az storage blob list -c data --account-name $SA --auth-mode login -o table`
- Open the SAS URL in a private browser (works) and try to list the container (fails).
- Delete the blob, then list with `--include-deleted` (soft delete).

### Cleanup

```bash
az storage account delete -n $SA -g $RG --yes
```

### Stretch

Enable a **stored access policy**, generate a SAS that references it, then delete the policy and prove the SAS stops working.

---

## Lab 4 — Azure Files

**Goal:** create a premium file share, mount it, snapshot it, and (optionally) sync it.

**Services:** Azure Files, snapshots, File Sync.
**Cost:** Premium file share ~€0.15/GB/month (a 10 GB share is ~€1.50/month); delete after the lab.

### Steps

```bash
az storage account create -n staz104files$RANDOM -g $RG -l $LOC \
  --sku Premium_LRS --kind FileStorage

FS=$(az storage account list -g $RG --query "[?kind=='FileStorage'].name | [0]" -o tsv)

az storage share-rm create --storage-account $FS -g $RG -n team --quota 10

KEY=$(az storage account keys list -n $FS -g $RG --query "[0].value" -o tsv)
az storage file upload --account-name $FS --share-name team --source hello.txt --path hello.txt --account-key $KEY

az storage share snapshot --account-name $FS --name team --account-key $KEY
```

Mount from a **Linux VM** in the same VNet (or use a public endpoint for the lab):

```bash
sudo mkdir -p /mnt/team
sudo mount -t cifs //$FS.file.core.windows.net/team /mnt/team \
  -o vers=3.1.1,username=$FS,password=$KEY,dir_mode=0777,file_mode=0777,serverino
```

Windows:

```powershell
net use Z: \\$FS.file.core.windows.net\team /u:AZURE\$FS $KEY
```

### Validate

- `ls /mnt/team` shows `hello.txt`.
- Portal: **File share → Snapshots** shows the snapshot.
- Optional: install the File Sync agent on a Windows Server VM, create a Storage Sync Service + sync group + cloud endpoint + server endpoint.

### Cleanup

```bash
az storage account delete -n $FS -g $RG --yes
```

### Stretch

Enable **soft delete** for the share, delete a file, and restore it. Then configure **identity-based access** with Entra Kerberos (requires a domain-joined client).

---

## Lab 5 — Virtual machines

**Goal:** create a VM, add a disk, resize it, stop/deallocate, and inspect the cost difference.

**Services:** VM, NIC, NSG, managed disk.
**Cost:** B2s ~€0.03/hour + disk; deallocate when done.

### Steps

```bash
az network vnet create -g $RG -n vnet-lab --address-prefixes 10.50.0.0/16 \
  --subnet-name app --subnet-prefixes 10.50.1.0/24

az vm create -g $RG -n vm-lab --image Ubuntu2204 --size Standard_B2s \
  --vnet-name vnet-lab --subnet app --public-ip-sku Standard \
  --admin-username azureuser --generate-ssh-keys

az vm open-port -g $RG -n vm-lab --port 80

# Add a 64 GB Standard SSD data disk
az vm disk attach -g $RG --vm-name vm-lab --name vm-lab-data --new --sku StandardSSD_LRS --size-gb 64 --lun 0

# Deallocate (stops compute billing)
az vm deallocate -g $RG -n vm-lab
az vm start -g $RG -n vm-lab

# Resize (may require deallocate)
az vm resize -g $RG -n vm-lab --size Standard_B2ms
```

### Validate

```bash
az vm show -g $RG -n vm-lab -d --query "{size:hardwareProfile.vmSize, power:powerState, public:publicIps}"
az vm list -g $RG -d -o table
```

SSH in and run `lsblk` to see the data disk; format/mount it.

### Cleanup

```bash
az vm delete -g $RG -n vm-lab --yes
az disk delete -g $RG -n vm-lab-data --yes
az network public-ip delete -g $RG -n vm-labPublicIP
```

> Deleting a VM does not always delete its NIC, public IP or disks. Clean them explicitly.

### Stretch

Create the same VM in **zone 1** and **zone 2**, put them behind a Standard Load Balancer, and stop one to see the probe remove it.

---

## Lab 6 — App Service

**Goal:** deploy a web app, add a staging slot, swap, and configure a custom domain (optional).

**Services:** App Service plan, web app, deployment slot.
**Cost:** S1 plan ~€0.10/hour; delete the plan after.

### Steps

```bash
az appservice plan create -g $RG -n asp-lab --is-linux --sku S1
az webapp create -g $RG -n app-az104-$RANDOM --plan asp-lab --runtime "NODE:20-lts"

# Minimal Node app
mkdir app && cd app
cat > server.js <<'EOF'
const http = require('http');
const port = process.env.PORT || 8080;
http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello AZ-104 from ' + (process.env.SLOT_NAME || 'production') + '\n');
}).listen(port);
EOF
zip -r app.zip server.js
az webapp deployment source config-zip -g $RG -n app-az104-<suffix> --src app.zip

# Slot
az webapp deployment slot create -g $RG -n app-az104-<suffix> --slot staging
az webapp deployment source config-zip -g $RG -n app-az104-<suffix> --slot staging --src app.zip
az webapp deployment slot swap -g $RG -n app-az104-<suffix> --slot staging --target-slot production
```

### Validate

```bash
curl https://app-az104-<suffix>.azurewebsites.net
az webapp deployment slot list -g $RG -n app-az104-<suffix> -o table
```

### Cleanup

```bash
az appservice plan delete -g $RG -n asp-lab --yes
```

### Stretch

Add a custom domain with a CNAME + `asuid` TXT record (use a test domain you own), bind an App Service managed certificate, and enforce HTTPS.

---

## Lab 7 — Networking and NSG

**Goal:** build a 3-tier VNet, write NSG rules, and prove them with IP flow verify.

**Services:** VNet, subnets, NSG, ASG, Bastion (optional).
**Cost:** Bastion ~€0.20/hour; skip if cost-sensitive.
**Prerequisite:** none, but the IP flow verify step creates a small test VM in the web subnet.

### Steps

```bash
az network vnet create -g $RG -n vnet-3tier --address-prefixes 10.60.0.0/16 \
  --subnet-name web --subnet-prefixes 10.60.1.0/24
az network vnet subnet create -g $RG --vnet-name vnet-3tier -n app --address-prefixes 10.60.2.0/24
az network vnet subnet create -g $RG --vnet-name vnet-3tier -n data --address-prefixes 10.60.3.0/24

az network nsg create -g $RG -n nsg-web
az network nsg rule create -g $RG --nsg-name nsg-web -n allow-http --priority 100 \
  --source-address-prefixes Internet --destination-port-ranges 80 443 --protocol Tcp --access Allow
az network nsg rule create -g $RG --nsg-name nsg-web -n allow-ssh-bastion --priority 110 \
  --source-address-prefixes 10.60.0.64/26 --destination-port-ranges 22 --protocol Tcp --access Allow
az network nsg rule create -g $RG --nsg-name nsg-web -n deny-rdp --priority 120 \
  --source-address-prefixes Internet --destination-port-ranges 3389 --protocol Tcp --access Deny

az network vnet subnet update -g $RG --vnet-name vnet-3tier -n web --network-security-group nsg-web
```

Bastion (optional):

```bash
az network vnet subnet create -g $RG --vnet-name vnet-3tier -n AzureBastionSubnet --address-prefixes 10.60.0.64/26
az network public-ip create -g $RG -n pip-bastion --sku Standard --allocation-method Static
az network bastion create -g $RG -n bastion-lab --public-ip-address pip-bastion --vnet-name vnet-3tier -l $LOC
```

### Validate

```bash
az network nsg rule list -g $RG --nsg-name nsg-web --include-default -o table

# Create a small test VM in the web subnet for flow verification
az vm create -g $RG -n vm-nsg-test --image Ubuntu2204 --size Standard_B1s \
  --vnet-name vnet-3tier --subnet web --public-ip-address "" \
  --admin-username azureuser --generate-ssh-keys

LOCALIP=$(az vm show -g $RG -n vm-nsg-test --query privateIps -o tsv)
az network watcher test-ip-flow -g $RG --vm vm-nsg-test --direction Inbound --protocol TCP \
  --local $LOCALIP:80 --remote 20.1.2.3:12345
```

### Cleanup

```bash
az vm delete -g $RG -n vm-nsg-test --yes
az network bastion delete -g $RG -n bastion-lab
az network public-ip delete -g $RG -n pip-bastion
```

### Stretch

Add an ASG for web/app NICs and rewrite the rules using ASGs instead of CIDRs.

---

## Lab 8 — Peering and DNS

**Goal:** peer a hub and spoke, configure gateway transit settings, and resolve a private zone.

**Services:** VNet peering, private DNS.
**Cost:** < €1 (data transfer only).

### Steps

```bash
az network vnet create -g $RG -n vnet-hub --address-prefixes 10.70.0.0/16 --subnet-name shared --subnet-prefixes 10.70.1.0/24
az network vnet create -g $RG -n vnet-spoke --address-prefixes 10.71.0.0/16 --subnet-name app --subnet-prefixes 10.71.1.0/24

HUB=$(az network vnet show -g $RG -n vnet-hub --query id -o tsv)
SPOKE=$(az network vnet show -g $RG -n vnet-spoke --query id -o tsv)

az network vnet peering create -g $RG -n hub-to-spoke --vnet-name vnet-hub --remote-vnet $SPOKE \
  --allow-vnet-access --allow-gateway-transit
az network vnet peering create -g $RG -n spoke-to-hub --vnet-name vnet-spoke --remote-vnet $HUB \
  --allow-vnet-access --use-remote-gateways

az network private-dns zone create -g $RG -n internal.contoso.test
az network private-dns link vnet create -g $RG -z internal.contoso.test -n link-spoke \
  --virtual-network vnet-spoke --registration-enabled true
az network private-dns record-set a add-record -g $RG -z internal.contoso.test -n api -a 10.71.1.10
```

### Validate

```bash
az network vnet peering list -g $RG --vnet-name vnet-hub -o table
az network vnet peering show -g $RG -n hub-to-spoke --vnet-name vnet-hub --query peeringState
```

From a VM in the spoke, `nslookup api.internal.contoso.test` should return `10.71.1.10`.

### Cleanup

```bash
az network vnet peering delete -g $RG -n hub-to-spoke --vnet-name vnet-hub
az network vnet peering delete -g $RG -n spoke-to-hub --vnet-name vnet-spoke
```

### Stretch

Add a third VNet and prove that peering is **not transitive** (spoke1 cannot reach spoke2 without a UDR/firewall).

---

## Lab 9 — Load balancing

**Goal:** put two web VMs behind a Standard Load Balancer and watch the health probe.

**Services:** Load Balancer, VMs, NSG.
**Cost:** 2 × B1s + LB (~€0.05/hour); delete after.
**Prerequisite:** `vnet-lab` with subnet `app` (Lab 5) and `nsg-web` (Lab 7), or adapt the names.

### Steps

```bash
az network public-ip create -g $RG -n pip-lb --sku Standard --allocation-method Static
az network lb create -g $RG -n lb-lab --sku Standard --public-ip-address pip-lb \
  --frontend-ip-name fe --backend-pool-name be

az network lb probe create -g $RG --lb-name lb-lab -n probe-80 --protocol Http --port 80 --path /
az network lb rule create -g $RG --lb-name lb-lab -n rule-80 --protocol Tcp \
  --frontend-port 80 --backend-port 80 --frontend-ip-name fe --backend-pool-name be --probe-name probe-80

for i in 1 2; do
  az vm create -g $RG -n vm-web$i --image Ubuntu2204 --size Standard_B1s \
    --vnet-name vnet-lab --subnet app --public-ip-address "" --nsg nsg-web \
    --admin-username azureuser --generate-ssh-keys \
    --custom-data cloud-init.txt
  NIC=$(az vm show -g $RG -n vm-web$i --query networkProfile.networkInterfaces[0].id -o tsv)
  az network nic ip-config address-pool add -g $RG --nic-name $(basename $NIC) \
    --ip-config-name ipconfig1 --lb-name lb-lab --address-pool be
done
```

`cloud-init.txt` installs nginx and writes the hostname:

```yaml
#cloud-config
package_upgrade: true
packages: [nginx]
runcmd:
  - echo "Hello from $(hostname)" > /var/www/html/index.html
```

### Validate

```bash
LBIP=$(az network public-ip show -g $RG -n pip-lb --query ipAddress -o tsv)
for i in 1 2 3 4; do curl http://$LBIP; done
```

Stop one VM (`az vm deallocate`) and curl again; the probe removes it after a few failures.

### Cleanup

```bash
az vm delete -g $RG -n vm-web1 --yes
az vm delete -g $RG -n vm-web2 --yes
az network lb delete -g $RG -n lb-lab
az network public-ip delete -g $RG -n pip-lb
```

### Stretch

Add an HTTPS listener with a self-signed cert, or switch to an internal LB and test from a VM in the same VNet.

---

## Lab 10 — Private endpoint

**Goal:** access a storage account over a private IP with public access disabled.

**Services:** Storage, Private Link, Private DNS.
**Cost:** Private endpoint ~€0.01/hour + data.
**Prerequisite:** `vnet-lab` from Lab 5 (or create an equivalent VNet).

### Steps

```bash
SA=staz104pe$RANDOM
az storage account create -n $SA -g $RG -l $LOC --sku Standard_LRS --kind StorageV2 --allow-blob-public-access false

az network vnet subnet create -g $RG --vnet-name vnet-lab -n private-endpoints --address-prefixes 10.50.2.0/24

az network private-endpoint create -g $RG -n pe-$SA --vnet-name vnet-lab --subnet private-endpoints \
  --private-connection-resource-id $(az storage account show -n $SA -g $RG --query id -o tsv) \
  --group-id blob --connection-name conn-$SA

az network private-dns zone create -g $RG -n privatelink.blob.core.windows.net
az network private-dns link vnet create -g $RG -z privatelink.blob.core.windows.net -n link-lab \
  --virtual-network vnet-lab --registration-enabled false

az network private-endpoint dns-zone-group create -g $RG --endpoint-name pe-$SA -n default \
  --private-dns-zone $(az network private-dns zone show -g $RG -n privatelink.blob.core.windows.net --query id -o tsv) \
  --zone-name privatelink.blob.core.windows.net

az storage account update -n $SA -g $RG --default-action Deny
```

### Validate

From a VM in `vnet-lab`:

```bash
nslookup $SA.blob.core.windows.net
# should return 10.50.2.4 (the private endpoint IP), not a public IP
curl -I https://$SA.blob.core.windows.net
```

From your laptop (outside the VNet), the same name should fail/timeout.

### Cleanup

```bash
az storage account delete -n $SA -g $RG --yes
```

### Stretch

Add a second private endpoint for `file` and confirm both A records exist in their respective privatelink zones.

---

## Lab 11 — Monitoring

**Goal:** send VM logs/metrics to Log Analytics, query them with KQL, and create an alert.

**Services:** Azure Monitor, Log Analytics, alerts.
**Cost:** ingestion is small; a few cents for the lab.
**Prerequisite:** `vm-lab` from Lab 5 (running).

### Steps

```bash
az monitor log-analytics workspace create -g $RG -n law-lab -l $LOC --retention-time 30
WS=$(az monitor log-analytics workspace show -g $RG -n law-lab --query customerId -o tsv)
WSID=$(az monitor log-analytics workspace show -g $RG -n law-lab --query id -o tsv)

# Platform diagnostics for the VM
az monitor diagnostic-settings create -g $RG -n diag-vm \
  --resource $(az vm show -g $RG -n vm-lab --query id -o tsv) \
  --workspace $WSID \
  --metrics '[{"category":"AllMetrics","enabled":true}]'

# Guest logs: enable VM insights in the portal (recommended) or install AMA + DCR
```

KQL in **Logs**:

```kql
Perf
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
| render timechart
```

Alert:

```bash
az monitor metrics alert create -g $RG -n alert-cpu-lab \
  --scopes $(az vm show -g $RG -n vm-lab --query id -o tsv) \
  --condition "avg Percentage CPU > 80" --window-size 5m --evaluation-frequency 1m \
  --severity 2 --description "Lab CPU alert"
```

### Validate

- `az monitor metrics list --resource <vm-id> --metric "Percentage CPU" -o table`
- Query `Heartbeat | summarize max(TimeGenerated) by Computer` (after VM insights is on).
- Force CPU with `stress-ng` and watch the alert fire.

### Cleanup

```bash
az monitor log-analytics workspace delete -g $RG -n law-lab --yes --force
```

### Stretch

Create an action group with an email and a webhook, attach it to the alert, and add an alert processing rule that suppresses notifications on weekends.

---

## Lab 12 — Backup and restore

**Goal:** back up a VM, delete a file, restore it, and inspect the recovery point.

**Services:** Recovery Services vault, Azure Backup.
**Cost:** vault storage is small; delete the vault after (soft delete may delay deletion).
**Prerequisite:** `vm-lab` from Lab 5 (running).

### Steps

```bash
az backup vault create -g $RG -n rsv-lab -l $LOC

az backup policy create -g $RG --vault-name rsv-lab -n policy-daily \
  --policy '{
    "schedulePolicy": {"schedulePolicyType": "SimpleSchedulePolicy", "scheduleRunFrequency": "Daily", "scheduleRunTimes": ["2026-10-21T02:00:00Z"]},
    "retentionPolicy": {"retentionPolicyType": "LongTermRetentionPolicy", "dailySchedule": {"retentionTimes": ["2026-10-21T02:00:00Z"], "retentionDuration": {"count": 30, "durationType": "Days"}}}
  }'

az backup protection enable-for-vm -g $RG --vault-name rsv-lab --vm vm-lab --policy-name policy-daily
az backup protection backup-now -g $RG --vault-name rsv-lab \
  --container-name iaasvmcontainerv2;$RG;vm-lab --item-name vm-lab --retain-until 30-11-2026

az backup job list -g $RG --vault-name rsv-lab -o table
```

Restore (disks) from the portal: **Recovery Services vault → Backup items → Azure Virtual Machine → Restore → Restore disks**. Or:

```bash
az backup restore restore-disks -g $RG --vault-name rsv-lab \
  --container-name iaasvmcontainerv2;$RG;vm-lab --item-name vm-lab \
  --rp-name <recovery-point-name> --storage-account <staging-storage-account>
```

### Validate

- The backup job succeeds and a recovery point appears.
- Restore a single file using **File recovery** (mount the recovery point) and compare the content.
- Check **Backup Center → Jobs** and **Backup reports**.

### Cleanup

```bash
# Disable protection and delete data before deleting the vault
az backup protection disable -g $RG --vault-name rsv-lab \
  --container-name iaasvmcontainerv2;$RG;vm-lab --item-name vm-lab --delete-backup-data true --yes

az backup vault delete -g $RG -n rsv-lab --yes
```

> Soft delete may keep data for 14 days; a vault with soft-deleted items can't be deleted until it expires (or you disable soft delete first, which is intentionally restricted).

### Stretch

Configure **geo-redundant** storage on the vault, enable **cross-region restore**, and restore the VM into a different region. Then add **Azure Site Recovery** for a second region and run a **test failover** into an isolated VNet.

---

## Lab checklist

- [ ] Lab 0 — Setup
- [ ] Lab 1 — Governance
- [ ] Lab 2 — Identity
- [ ] Lab 3 — Storage
- [ ] Lab 4 — Files
- [ ] Lab 5 — VMs
- [ ] Lab 6 — App Service
- [ ] Lab 7 — NSG
- [ ] Lab 8 — Peering/DNS
- [ ] Lab 9 — Load Balancer
- [ ] Lab 10 — Private endpoint
- [ ] Lab 11 — Monitoring
- [ ] Lab 12 — Backup

## Cost cheat sheet

| Resource | Approx. cost | Tip |
|---|---|---|
| B1s/B2s VM | €0.01–0.04/hour | Deallocate, auto-shutdown |
| Standard SSD 64 GB | ~€5/month | Delete unattached disks |
| S1 App Service | ~€0.10/hour | Delete the plan |
| Bastion | ~€0.20/hour | Delete after the lab |
| App Gateway v2 | ~€0.25/hour+ | Delete after the lab |
| Azure Firewall | ~€1.25/hour+ | Avoid unless required |
| VPN Gateway | ~€0.05–0.20/hour | Delete after the lab |
| Private endpoint | ~€0.01/hour | Delete with the resource |
| Log Analytics | per GB ingested | Set a daily cap |

Always confirm prices in the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) for your region/currency.
