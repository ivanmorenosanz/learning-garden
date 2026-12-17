---
tags: [terraform, azure, packer, virtual-machines, vmss, iac, devops, learning]
created: 2026-12-16
updated: 2026-12-16
source:
  - "Kief Morris, Infrastructure as Code, Ch. 11"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 1 and Ch. 5"
  - "Robert Hafner, Terraform in Depth, Ch. 10"
  - "Mark Tinderholt, Mastering Terraform, Ch. 10, pp. 282-313"
---

# 18. Azure VMs, VMSS, Packer, and provisioners

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Azure workloads and compute]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/01_Azure_Networking_And_Security_Patterns|Azure networking and security patterns]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Azure Kubernetes Service (AKS) with Terraform]]

**In one sentence:** You bake a tested virtual machine image with Packer, publish that image as a versioned Azure Compute Gallery image, and then let Terraform launch identical zonal VMs or a rolling VM scale set from it instead of patching running servers.

If you remember only one thing: change servers by replacement, not by mutation, because a new image version is testable, promotable, and reversible while a patched running server accumulates drift you cannot reproduce.

> [!info] New to baking and frying?
> Morris Ch. 11 uses a kitchen analogy you should keep. **Baking** means building a complete machine image offline, with the operating system, runtime, application, and service configuration already inside it. **Frying** means booting instances from that finished image. You do not fry a raw potato and season it inside the fryer, and you do not install your application over SSH after a production VM boots if you can bake it first.

## 1. Baking versus frying and the three server-update strategies

Kief Morris, *Infrastructure as Code*, Ch. 11, separates two decisions that beginners often merge into one `remote-exec` script. The first decision is how a fresh instance receives its configuration. The second decision is how you change servers that are already running.

For a fresh instance, Morris describes three creation routes: pulling configuration at boot with an init system such as cloud-init, pushing configuration from outside with Ansible over SSH or WinRM, or baking everything into an image before booting instances. Baking is the default in this note because the image becomes a versioned artifact that you test before any production server exists.

For running servers, Morris gives exactly three update strategies. Mastering Terraform Ch. 10 applies the third strategy to Azure: application code, the .NET runtime, a systemd service, and a local user and group are baked into the image, and deployment means publishing a new image version and replacing the VMs.

| Strategy | How change happens | Drift risk | Rollback | When it is defensible |
|---|---|---|---|---|
| Push on change | You apply a configuration tool to servers that apparently need the change when a change arises | High, because forgotten or unknown servers keep unique histories | Manual and uneven across the fleet | Legacy estates mid-migration, or a tiny static fleet you sweep rigorously |
| Continuous configuration sync | An agent on every server continually reapplies desired state on a schedule | Lower, because the agent detects and corrects drift, but mutation risks remain | Reapply the prior desired state everywhere | Stateful appliances where replacement is genuinely impossible |
| Immutable change by replacement | Entire configuration lives in the image, so change means building a new image version and replacing every instance | Lowest, because every instance starts from the same tested bytes | Redeploy the previous image version | The default for cloud VMs, VMSS fleets, AKS node pools, and containers |

**Bad:** A release script SSHs into each running VM, copies a new build over the old one, restarts a service, and hopes all six VMs received identical treatment.

**Good:** Packer builds image version `1.4.0` with the new build inside it, Terraform points the fleet at that version, and unhealthy instances are replaced before they receive traffic.

> [!warning] Production trap
> Immutability ends at first boot. Once an instance writes logs, caches, or local files, it starts accumulating its own history. Frequent replacement bounds that drift window, which is why replaceable fleets beat long-lived hand-patched servers even when both started from the same golden image.

## 2. Packer `azure-arm` publishes a versioned gallery image

Packer is a server templating tool, not a provisioning tool. It boots a temporary Azure VM from a Marketplace base image, runs provisioners against that temporary VM, snapshots the managed disk, and publishes the result as an Azure managed image or as a version in an Azure Compute Gallery.

Mastering Terraform Ch. 10 builds two images this way, one for a frontend role and one for a backend role. The Azure pattern in this note upgrades that idea with a Compute Gallery, because a gallery stores many named image definitions and many versions under each definition, and Terraform can then reference one exact version.

### Packer authentication differs from Terraform authentication

This difference surprises everyone who copies environment variables from a Terraform job into a Packer job. Terraform reads its Azure credentials from the `ARM_TENANT_ID`, `ARM_SUBSCRIPTION_ID`, `ARM_CLIENT_ID`, and `ARM_CLIENT_SECRET` environment variables. The Packer `azure-arm` builder does not read those variables.

Instead, Packer requires all four service principal attributes explicitly as template variables. In CI you therefore use a separate service principal per job and expose its values with the `PKR_VAR_` prefix, where only the client secret belongs in a secret store.

```hcl
source "azure-arm" "vm" {
  client_id       = var.arm_client_id
  client_secret   = var.arm_client_secret
  subscription_id = var.arm_subscription_id
  tenant_id       = var.arm_tenant_id
  # ...
}
```

```bash
PKR_VAR_arm_client_secret="<packer service principal client secret>" packer build -var-file="variables.pkrvars.hcl" ./
```

Notice the naming discipline in Mastering Ch. 10. Cloud-specific inputs carry a platform prefix, such as `azure_primary_location` in Packer variables and `PKR_VAR_arm_*` for Azure credentials in CI. That prefix prevents collisions when one template multi-targets Azure and another cloud, because region strings and VM sizes are not interchangeable.

### The `azure-arm` builder and the gallery

The Azure plugin is declared at `github.com/hashicorp/azure` with a version constraint around `2.0.0`. Unlike the AWS builder in Mastering Ch. 7, the Azure builder needs no image lookup data source for a Marketplace image, because you name the publisher, offer, and SKU directly. The region and VM size remain Azure strings, such as `westus2` and `Standard_DS2_v2`, never AWS strings such as `us-west-2`.

```hcl
packer {
  required_plugins {
    azure = {
      source  = "github.com/hashicorp/azure"
      version = "~> 2.0.0"
    }
  }
}

source "azure-arm" "vm" {
  client_id       = var.arm_client_id
  client_secret   = var.arm_client_secret
  subscription_id = var.arm_subscription_id
  tenant_id       = var.arm_tenant_id

  image_publisher = "canonical"
  image_offer     = "0001-com-ubuntu-server-jammy"
  image_sku       = "22_04-lts"

  location                     = var.azure_primary_location
  vm_size                      = var.azure_vm_size
  os_type                      = "Linux"
  communicator                 = "ssh"
  allowed_inbound_ip_addresses = [var.agent_ipaddress]

  shared_image_gallery_destination {
    subscription         = var.arm_subscription_id
    resource_group       = var.azure_gallery_resource_group_name
    gallery_name         = var.azure_gallery_name
    image_name           = "frontend-linux"
    image_version        = var.image_version
    replication_regions  = [var.azure_primary_location]
    storage_account_type = "Standard_LRS"
  }
}
```

```mermaid
flowchart LR
    A["Marketplace base image"] --> B["Packer temporary VM"]
    B --> C["Install app + waagent deprovision"]
    C --> D["Azure Compute Gallery version"]
    D --> E["Terraform VMSS rolling upgrade"]
```

The temporary VM exists only to be provisioned and snapshotted. Packer provisioners install the runtime, copy the application package into place, create the service user and group, and register the systemd service. Nothing in that list belongs in a Terraform `remote-exec` block on a production VM, because every item is identical on every instance and therefore belongs in the baked image.

### The mandatory final deprovision step

Every Azure Linux image has one non-negotiable last step. Before Packer shuts down the temporary VM and snapshots its disk, you must generalize the Linux agent with `waagent` deprovisioning. Miss this step, or run it before later provisioners recreate user state, and VMs booted from the image will not behave correctly.

```hcl
provisioner "shell" {
  execute_command = local.execute_command
  inline          = [
    "/usr/sbin/waagent -force -deprovision+user && export HISTSIZE=0 && sync"
  ]
  only = ["azure-arm"]
}
```

The `only = ["azure-arm"]` argument matters as much as the command. It scopes the step to the Azure builder when one template builds images for several clouds, and it marks the step as platform-specific rather than part of the shared application configuration. Keep this provisioner last in the template, always.

> [!tip] Expert corner
> Treat the image version as the release. Build once, test that exact image version by booting a throwaway VM from it, and then let Terraform reference the same version in every environment. If staging and production reference different bytes, you did not promote an artifact, you rebuilt a snowflake.

## 3. Zonal VMs from a gallery image version

Azure differs from AWS in a way that simplifies networking and complicates resiliency. An Azure virtual network and its subnets span all Availability Zones in a region, so you design subnets around application tiers, not around zones. Resiliency then comes from explicitly placing each VM in a zone and setting `zones = ["1", "2", "3"]` on every component that supports it.

Mastering Ch. 10 contrasts two resiliency modes. A regional solution uses an availability set, which spreads VMs across fault domains that do not share a power source or top-of-rack switch. A zonal solution places VMs in different Availability Zones—separate physical datacenters in the same region—and skips capacity-only allocation, which guarantees nothing.

| Mode | Mechanism | Guarantee | Use in this note |
|---|---|---|---|
| Availability Sets | Place VMs in an availability set with a chosen fault-domain count | Different power source and network switch per fault domain | Legacy regional fallback when zones are unavailable |
| Availability Zones | Set one zone per VM and `zones = ["1", "2", "3"]` on zonal resources | Different physical datacenter per zone | The production default throughout Theme 5 |
| No placement choice | Accept Azure capacity-based allocation | No meaningful fault-domain guarantee | Never for production workloads |

The zonal rule is repetitive on purpose. Set `zones = ["1", "2", "3"]` on the public IP address, on the load balancer frontend, on each virtual machine or node pool, and on any other zonal resource in the design. Miss one component and you silently own a regional single point of failure inside an otherwise zonal architecture.

### Reference one exact gallery version

The book's Ch. 10 code reads a managed image with `data "azurerm_image"`. The gallery pattern in this note is the versioned successor: Terraform reads one exact `azurerm_shared_image_version` and passes its ID to every VM. Bumping the version input is therefore the entire deployment operation for a new application build.

```hcl
data "azurerm_shared_image_version" "frontend" {
  name                = var.frontend_image_version
  image_name          = "frontend-linux"
  gallery_name        = var.azure_gallery_name
  resource_group_name = var.azure_gallery_resource_group_name
}
```

Declare each gallery image definition (`azurerm_shared_image_gallery` plus `azurerm_shared_image` with its publisher, offer, and SKU identifier) once, usually in a platform or shared-images root, and let workload roots consume versions through the data source above.

### Keep cloud-init thin at boot

Baking does not mean boot-time configuration disappears. A small amount of per-instance data still cannot be baked, because it differs per server or must never be stored in a shared image. Keep that residue thin and pass it with cloud-init, exactly as Hafner Ch. 10 recommends: Packer installs software, cloud-init supplies instance-specific configuration.

```hcl
data "cloudinit_config" "frontend" {
  count = var.az_count

  part {
    filename     = "cloud-config.yaml"
    content_type = "text/cloud-config"
    content      = yamlencode({
      hostname         = "frontend-${count.index}"
      manage_etc_hosts = true
    })
  }
}
```

Secrets do not belong in that thin payload either. Attach a user-assigned managed identity to the VM and grant it `Key Vault Secrets User` on the vault with `rbac_authorization_enabled = true`, so the instance fetches secrets at runtime with its own identity instead of carrying them inside a reusable image.

```hcl
resource "azurerm_linux_virtual_machine" "frontend" {
  count                 = var.az_count
  name                  = "vm-${var.application_name}-${var.environment_name}-frontend${count.index}"
  resource_group_name   = azurerm_resource_group.main.name
  location              = azurerm_resource_group.main.location
  size                  = var.vm_size
  admin_username        = var.admin_username
  zone                  = tostring(count.index + 1)
  network_interface_ids = [azurerm_network_interface.frontend[count.index].id]
  source_image_id       = data.azurerm_shared_image_version.frontend.id
  custom_data           = data.cloudinit_config.frontend[count.index].rendered

  admin_ssh_key {
    username   = var.admin_username
    public_key = tls_private_key.ssh.public_key_openssh
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.frontend.id]
  }
}
```

Notice what this resource does not contain: no application install, no `remote-exec` provisioner, and no secret value, because a new release only changes `frontend_image_version` and replacement does the rest.

> [!warning] Exam trap
> Availability Sets are not Availability Zones. An availability set spreads VMs across fault domains inside one datacenter generation, while `zones = ["1", "2", "3"]` spreads resources across physical datacenters. Exam writers exploit that confusion, so name the guarantee out loud before you choose the mechanism.

## 4. Production scale-out means VMSS with rolling upgrades

Static zonal VMs are the learning shape from Mastering Ch. 10, and they are correct for a small fixed fleet. Production workloads that must scale, heal, and upgrade without a maintenance window belong in an `azurerm_linux_virtual_machine_scale_set`, which is Azure's counterpart to an autoscaling group with a launch-template-like VM profile.

> [!info] New to scale sets?
> Think of a VMSS as a vending machine for identical servers. You describe the product once, in the VM profile, and Azure stocks, removes, heals, and restocks instances to match the count you declared. You never hand-label individual cans.

Mastering Ch. 10 discusses VMSS architecturally, as dynamic scaling plus auto-heal plus policies for failure, upgrade, and scale. The production resource below wires those policies explicitly, because a scale set without a health probe and a rolling upgrade policy will happily replace healthy capacity with broken capacity.

| VMSS control | What you set in Terraform | What breaks without it |
|---|---|---|
| `upgrade_mode = "Rolling"` | Replace instances in batches during an upgrade | `Manual` upgrades stall until an operator acts per instance |
| `rolling_upgrade_policy` | Batch size, unhealthy percentages, and pause between batches | One bad batch can replace the whole fleet before health signals arrive |
| `health_probe_id` | The load balancer probe that gates new instances | Broken instances receive traffic because nothing proves readiness |
| `automatic_instance_repair` | Restart or replace instances that stay unhealthy past a grace period | Dead instances occupy capacity forever until a human notices |
| `identity` block | Attach the same user-assigned managed identity to every instance | Instances boot without the Key Vault or registry access the image expects |

Define the health probe first, because the scale set references its ID. The probe in Mastering Ch. 10 checks HTTP on the application port at the root path, and the load balancer rule binds that probe to the backend address pool the scale set joins.

```hcl
resource "azurerm_lb_probe" "frontend_probe_http" {
  loadbalancer_id = azurerm_lb.frontend.id
  name            = "http"
  protocol        = "Http"
  port            = 5000
  request_path    = "/"
}
```

```hcl
resource "azurerm_linux_virtual_machine_scale_set" "frontend" {
  name                = "vmss-${var.application_name}-${var.environment_name}-frontend"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = var.vmss_sku
  instances           = var.vmss_instances
  zones               = ["1", "2", "3"]
  upgrade_mode        = "Rolling"

  admin_username  = var.admin_username
  source_image_id = data.azurerm_shared_image_version.frontend.id

  admin_ssh_key {
    username   = var.admin_username
    public_key = tls_private_key.ssh.public_key_openssh
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  network_interface {
    name    = "nic-frontend"
    primary = true

    ip_configuration {
      name                                   = "internal"
      subnet_id                              = azurerm_subnet.frontend.id
      load_balancer_backend_address_pool_ids = [azurerm_lb_backend_address_pool.frontend.id]
      primary                                = true
    }
  }

  identity {
    type         = "UserAssigned"
    identity_ids = [azurerm_user_assigned_identity.frontend.id]
  }

  health_probe_id = azurerm_lb_probe.frontend_probe_http.id

  rolling_upgrade_policy {
    max_batch_instance_percent              = 20
    max_unhealthy_instance_percent          = 20
    max_unhealthy_upgraded_instance_percent = 20
    pause_time_between_batches              = "PT30S"
  }

  automatic_instance_repair {
    enabled      = true
    action       = "Restart"
    grace_period = "PT10M"
  }

  tags = {
    application = var.application_name
    environment = var.environment_name
  }
}
```

Read the upgrade policy as a safety budget. Azure replaces at most twenty percent of instances per batch, stops when too many new instances fail their probe, and pauses between batches so signals can arrive. `automatic_instance_repair` covers the steady state between upgrades, restarting an instance that remains unhealthy past the grace period (`PT10M` to `PT90M`) instead of leaving a corpse in the pool.

**Bad:** You point the scale set at a new image version with `upgrade_mode = "Manual"` and then replace instances one by one from a runbook at 02:00.

**Good:** You set `upgrade_mode = "Rolling"`, bound each batch with `rolling_upgrade_policy`, gate every new instance with `health_probe_id`, and let automatic instance repair handle failures between releases.

> [!tip] Expert corner
> A VMSS upgrade is a rolling deployment owned by Azure, not by Terraform. Terraform changes the desired model when the image version changes, and Azure executes the batches. Compare that division of labor with Brikman Ch. 5, where Terraform triggers the replacement and the platform feature performs the safe rollout.

## 5. Provisioners are a strict last resort

Every book in this track reaches the same verdict, and Hafner Ch. 10 states it as a warning box: using provisioners is most likely a bad idea. Provisioners create points of failure, add deployment time, behave unpredictably, and make modules less portable and harder to debug. Use one only when no better mechanism exists.

A provisioner runs a command or copies a file when Terraform creates or destroys a resource. That sounds convenient, but it smuggles imperative scripting back into a declarative system. Terraform no longer knows what the script changed, cannot plan the effect, and usually cannot detect drift afterward.

| Provisioner element | What it does | Why it hurts |
|---|---|---|
| `connection` | Defines how Terraform reaches a machine over SSH or WinRM, optionally via bastion or SOCKS proxy | Encodes network reachability into the module and fails when paths change |
| `remote-exec` | Runs `inline`, `script`, or `scripts` commands on the remote machine | Imperative mutation with no drift detection and no idempotency guarantee |
| `local-exec` | Runs one `command` on the machine executing Terraform | Couples the module to the runner, its tools, and its working directory |
| `file` | Copies `source` or writes `content` to a `destination` on the remote machine | Destination directories must pre-exist and ordering hacks follow |
| `when = destroy` | Runs only when the owning resource is destroyed or replaced | Deleting the resource block deletes the cleanup hook with it |
| `on_failure` | Chooses `fail` by default or `continue` to ignore provisioner errors | The default taints the resource, while `continue` hides real breakage |

Provisioners run in the order you define them, at create time by default. A failed provisioner with the default `on_failure = fail` stops the apply and taints the resource, so the next plan destroys and recreates it. Setting `on_failure = continue` keeps the apply moving by deliberately ignoring the failure, which trades a visible stop for invisible damage.

The `when = destroy` form deserves special suspicion. Hafner notes the paradox: if you erase the resource block from code to remove the resource, you also erase the destroy-time provisioner. Use destroy-time provisioners only for resources Terraform destroys naturally, never as your cleanup strategy for abandoned code.

```hcl
resource "azurerm_linux_virtual_machine" "example" {
  name                  = "vm-${var.application_name}-${var.environment_name}-example"
  resource_group_name   = azurerm_resource_group.main.name
  location              = azurerm_resource_group.main.location
  size                  = var.vm_size
  admin_username        = var.admin_username
  network_interface_ids = [azurerm_network_interface.frontend[0].id]
  source_image_id       = data.azurerm_shared_image_version.frontend.id

  connection {
    type        = "ssh"
    user        = var.admin_username
    private_key = file("~/.ssh/id_rsa")
    host        = self.private_ip_address
  }

  provisioner "remote-exec" {
    inline = [
      "sudo systemctl restart frontend"
    ]
  }
}
```

Treat the block above as a specimen, not a pattern. It exists so you recognize the shape in legacy code and replace it. The private key path, the bastion decision, and the service restart all belong somewhere else.

### Alternatives that keep each job with its proper tool

Hafner Table 10.4 maps each provisioner purpose to a superior alternative, and Mastering Ch. 10 demonstrates the first row in full. Restate the table in Azure terms and apply it before you reach for a provisioner.

| Provisioner purpose | Use this instead | Why it wins |
|---|---|---|
| Install software on a server | Bake software into a Packer image published to the gallery | The image is tested once and booted identically everywhere |
| Configure a freshly launched instance | Pass a thin `cloudinit_config` payload as `user_data` | Declarative, plan-visible, and scoped to per-instance residue |
| Install an Azure agent or extension | Use an Azure VM extension resource in Terraform | The extension lifecycle is a real resource with real state |
| Run logic when several resources change | Use `terraform_data` with `triggers_replace` plus `depends_on` | Decouples the trigger from any single resource and runs once |
| Converge guest configuration repeatedly | Run Ansible from CI against the fleet | Configuration management is Ansible's job, with its own checks |
| Save machine metadata locally | Use outputs or the `local` provider | Files written by Terraform should be Terraform resources |

The `terraform_data` row needs care, because it is still a provisioner host. Its value is decoupling: triggers can reference any attribute from any resource, and the provisioner runs once when any trigger changes instead of once per attached resource. Reach for it when a last-resort provisioner must react to a combination of inputs, not as a general scripting license.

> [!warning] Production trap
> A module that silently uses `remote-exec` exports its assumptions about SSH keys, bastion hosts, and network paths to every consumer. Those consumers inherit failure modes they cannot see in the plan. If a module needs a provisioner, its README must say so in the first paragraph, with the alternative that was rejected and why.

## Key takeaways

- Bake with Packer and fry with Terraform: the image carries software and application code, and Terraform only launches instances from a tested version.
- Morris Ch. 11 gives three update strategies, and immutable change by replacement is the default because it minimizes drift and makes rollback a redeploy.
- Packer `azure-arm` authentication uses explicit `PKR_VAR_arm_*` variables, unlike Terraform, which reads the `ARM_*` environment variables.
- Publish images to Azure Compute Gallery and reference one exact `azurerm_shared_image_version` from every VM and VMSS.
- End every Azure Linux Packer build with `/usr/sbin/waagent -force -deprovision+user && export HISTSIZE=0 && sync` under `only = ["azure-arm"]`, or the image will not boot correctly.
- Set `zones = ["1", "2", "3"]` on every zonal component, because Availability Zones guarantee different datacenters while Availability Sets only guarantee different fault domains.
- Run production fleets as VMSS with `upgrade_mode = "Rolling"`, a bounded `rolling_upgrade_policy`, `health_probe_id`, `automatic_instance_repair`, and an attached user-assigned identity.
- Treat every provisioner as a last resort and replace it with Packer, cloud-init, a VM extension, `terraform_data`, or CI-run Ansible.

## Test yourself

1. A server was patched by hand during an incident and now differs from its siblings. Which Morris strategy produced that drift, and what is the durable fix?
   ✅ **Answer:** Push on change produced the drift. Rebuild the fix into a new Packer image version and replace the fleet from that tested image.
2. Your Packer GitHub Actions job sets `ARM_CLIENT_SECRET` and the Azure builder still fails authentication. Why does Terraform succeed with the same variable?
   ✅ **Answer:** The `azure-arm` builder ignores `ARM_*` variables. Packer needs the four attributes as template variables, supplied in CI as `PKR_VAR_arm_client_id`, `PKR_VAR_arm_client_secret`, `PKR_VAR_arm_subscription_id`, and `PKR_VAR_arm_tenant_id`.
3. VMs built from a Packer image boot but behave as if a deleted user still exists. Which mandatory step was skipped or misordered?
   ✅ **Answer:** The final `/usr/sbin/waagent -force -deprovision+user && export HISTSIZE=0 && sync` provisioner, scoped with `only = ["azure-arm"]`, must run last before snapshot.
4. A design puts VMs in an availability set and claims datacenter-level resiliency. What is wrong with that claim?
   ✅ **Answer:** An availability set spreads VMs across fault domains, meaning different power and switching, not different datacenters. Zonal resiliency requires `zones = ["1", "2", "3"]` and one zone per instance.
5. A VMSS points at a new image version but the old instances keep serving for days. Which settings are missing?
   ✅ **Answer:** `upgrade_mode = "Rolling"` with a `rolling_upgrade_policy` performs batched replacement, `health_probe_id` gates new instances, and `automatic_instance_repair` heals unhealthy instances between upgrades.
6. A module copies config files with a `file` provisioner followed by `remote-exec` restarts. Name two alternatives and the reason each wins.
   ✅ **Answer:** Bake stable files and software into the Packer image, and pass per-instance files through a thin cloud-init payload. Both are tested or plan-visible, unlike imperative copies that Terraform cannot drift-check.

**Next chapter:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/03_Azure_Kubernetes_Service_AKS_With_Terraform|Azure Kubernetes Service (AKS) with Terraform]] replaces baked VM images with container images, and you will see exactly where Terraform should stop and Kubernetes tooling should take over.
