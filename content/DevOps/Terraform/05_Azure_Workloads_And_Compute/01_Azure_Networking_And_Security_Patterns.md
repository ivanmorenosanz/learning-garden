---
tags: [terraform, azure, azurerm, devops, learning, networking, vnet, nsg, private-endpoint, load-balancer]
created: 2026-12-16
updated: 2026-12-18
source:
  - "Mark Tinderholt, Mastering Terraform, Ch. 4 (virtual machine architecture and networking patterns) and Ch. 10 (Azure virtual machines: VNet, load balancer, NSG, and ASG code)"
  - "Kief Morris, Infrastructure as Code, Ch. 5 and Ch. 7 (shared stacks and cohesion applied to networking)"
  - "Robert Glenn, Terraform at Scale, Ch. 9 (network policies, hub-and-spoke, and peering properties)"
  - "AzureRM provider documentation, version 4.x: https://registry.terraform.io/providers/hashicorp/azurerm/latest"
  - "Microsoft Azure documentation, Virtual network peering and Private DNS: https://learn.microsoft.com/en-us/azure/virtual-network/"
---

# 17. Azure networking and security patterns

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Azure workloads and compute]] · Prev: [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces|IaC stack architecture and design forces]] · Next: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners|Azure VMs, VMSS, Packer, and provisioners]]

**In one sentence:** Azure networking is region-scoped, private-by-default infrastructure — virtual networks span all availability zones, hub-and-spoke peering carries shared services, NSGs with ASGs filter traffic by workload identity, and private endpoints keep platform traffic off the public internet.

If you remember only one thing: allocate address space deliberately with `cidrsubnet()`, peer VNets through the hub with gateway transit and user-defined routes, and never expose a workload directly when a private endpoint plus private DNS zone solves the same problem inside the VNet.

> [!info] New to VNets?
> A **virtual network (VNet)** is your private network boundary in one Azure region. Subnets inside it are neighborhoods for tiers, and the whole VNet behaves like one switch fabric your workloads plug into without any public IP addresses at all.

## 1. Region-scoped VNets and subnets

Mastering Terraform Chapter 10 draws the contrast that organizes everything else in this note. On AWS, a subnet is constrained to one availability zone inside its VPC, so multi-zone designs multiply subnets and force targeted applies while counts settle. On Azure, a subnet spans every availability zone in its region, so you design by tier and place individual resources into zones instead.

That single difference removes a whole category of Terraform contortion. You create one frontend subnet and one backend subnet, then distribute zonal virtual machines, zonal public IPs, and node pools across zones 1, 2, and 3 inside them. Availability becomes a placement decision on each resource, not a network topology decision.

Keep the VNet address space tight and governed. Tinderholt stresses enterprise IP governance for exactly this reason: overlapping CIDR blocks cannot peer later, and untangling a sprawling allocation after spokes multiply is far harder than reserving conservatively up front. Treat your CIDR plan like a contract every future spoke will inherit.

```hcl
locals {
  vnet_address_space = "10.24.0.0/16"
}

resource "azurerm_virtual_network" "workload" {
  name                = "vnet-app-prod-euwe"
  location            = var.location
  resource_group_name = azurerm_resource_group.connectivity.name
  address_space       = [local.vnet_address_space]

  tags = {
    environment = "prod"
    owner       = "platform"
  }
}

resource "azurerm_subnet" "frontend" {
  name                 = "snet-frontend"
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.workload.name
  address_prefixes     = [cidrsubnet(local.vnet_address_space, 2, 1)]
}

resource "azurerm_subnet" "backend" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.connectivity.name
  virtual_network_name = azurerm_virtual_network.workload.name
  address_prefixes     = [cidrsubnet(local.vnet_address_space, 2, 2)]
}
```

Read the `cidrsubnet()` calls as arithmetic you can audit in `terraform console`. Splitting a `/16` with two new bits yields `/18` chunks, and the third argument selects which chunk, so netnum 1 and netnum 2 carve two non-overlapping neighborhoods from one governed supernet. Reserve netnum 0 for future infrastructure tiers rather than spending it on the first application that asks.

> [!question]- Think first: A `/16` VNet is split with `cidrsubnet(local.vnet_address_space, 2, 3)`. What CIDR does it return, and why is netnum 0 reserved here?
> **Solution:** `cidrsubnet("10.24.0.0/16", 2, 3)` returns `10.24.192.0/18`. Two new bits yield four `/18` blocks; netnum 0 is reserved for future infrastructure tiers, so application tiers start at netnum 1 and you never renumber later.

**Bad:** You hardcode three overlapping `/24` ranges copied from a tutorial, then discover at peering time that the hub already owns one of them.

**Good:** You allocate from one supernet with `cidrsubnet()`, document the netnum map in the networking stack, and peer new spokes without renumbering anything.

> [!warning] Production trap
> A subnet spanning all zones does not make resources zone-resilient by default. A VM, public IP, or node pool still needs explicit zone placement, and zonal components must agree on zones or you silently lose resiliency (Section 5).

## 2. Hub-and-spoke peering, gateway transit, and routes

The enterprise shape Glenn describes—and Morris would call a Shared Stack—is hub-and-spoke. A central hub VNet hosts shared services such as Azure Firewall, gateways, and DNS, while each workload lives in a spoke VNet peered to the hub. Peering is non-transitive by design, so spoke A cannot reach spoke B through the hub peering alone; traffic must be routed and inspected deliberately, usually through the hub firewall with user-defined routes.

Two peering resources make one usable link, one in each direction, and overlapping CIDRs make peering impossible. Gateway transit is the hub's gift to its spokes: when the hub allows gateway transit and the spoke sets `use_remote_gateways = true`, the spoke can use the hub's VPN or ExpressRoute gateway without deploying its own. Forced tunneling through a firewall is the complementary pattern, where a route table sends default traffic to the hub inspection point instead of letting it egress directly.

```hcl
resource "azurerm_virtual_network_peering" "hub_to_spoke" {
  name                      = "peer-hub-to-app-prod"
  resource_group_name       = azurerm_resource_group.connectivity.name
  virtual_network_name      = azurerm_virtual_network.hub.name
  remote_virtual_network_id = azurerm_virtual_network.workload.id

  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = true
  use_remote_gateways          = false
}

resource "azurerm_virtual_network_peering" "spoke_to_hub" {
  name                      = "peer-app-prod-to-hub"
  resource_group_name       = azurerm_resource_group.connectivity.name
  virtual_network_name      = azurerm_virtual_network.workload.name
  remote_virtual_network_id = azurerm_virtual_network.hub.id

  allow_virtual_network_access = true
  allow_forwarded_traffic      = true
  allow_gateway_transit        = false
  use_remote_gateways          = true
}
```

Route tables, called **user-defined routes (UDRs)** in Azure, override system routes per subnet. Attach one route table to the backend subnet so its default route points at the hub firewall's private IP, which forces east-west and egress inspection through one governed choke point.

```hcl
resource "azurerm_route_table" "hub_firewall" {
  name                          = "rt-app-backend-via-hub"
  location                      = var.location
  resource_group_name           = azurerm_resource_group.connectivity.name
  bgp_route_propagation_enabled = true

  route {
    name                   = "default-via-firewall"
    address_prefix         = "0.0.0.0/0"
    next_hop_type          = "VirtualAppliance"
    next_hop_in_ip_address = azurerm_firewall.hub.ip_configuration[0].private_ip_address
  }

  tags = {
    environment = "prod"
    owner       = "platform"
  }
}

resource "azurerm_subnet_route_table_association" "backend" {
  subnet_id      = azurerm_subnet.backend.id
  route_table_id = azurerm_route_table.hub_firewall.id
}
```

Note that `azurerm ~> 4.0` uses `bgp_route_propagation_enabled = true` instead of the removed 3.x `disable_bgp_route_propagation = false` flag.

> [!question]- Think first: A spoke sets `use_remote_gateways = true`, but the hub peering leaves `allow_gateway_transit = false`. What happens at plan time, and what about at apply time?
> **Solution:** Azure rejects the spoke's `use_remote_gateways = true` unless the hub's peering allows gateway transit, so apply fails while the peering is being created. Both sides of the link must agree: `allow_gateway_transit = true` on the hub and `use_remote_gateways = true` on the spoke.

**Bad:** You peer every spoke to every other spoke in a full mesh, then drown in peering resources, overlapping routes, and uninspected east-west traffic.

**Good:** You peer each spoke only to the hub, enable gateway transit on the hub side, use remote gateways on the spoke side, and steer forced traffic through the hub firewall with UDRs.

> [!tip] Expert corner
> Peer in both directions in the same change and verify routes from a spoke VM NIC with `az network nic show-effective-route-table`. A half-built peering plans cleanly and routes nothing, which is the most common hub-and-spoke outage disguised as a successful apply.

## 3. NSGs and ASGs: filtering by workload identity

Azure splits traffic filtering into two cooperating constructs, and Mastering Chapter 4 maps them to the AWS pair you already know. **Network security groups (NSGs)** filter by IP ranges, ports, and protocol at the subnet or NIC, much like AWS network ACLs plus security groups combined. **Application security groups (ASGs)** label logical workloads, much like AWS security-group-to-security-group references, so rules can target the backend tier itself instead of a brittle list of its IP addresses.

Attach an ASG to each network interface with `azurerm_network_interface_application_security_group_association`, then reference ASG IDs in NSG rules with `source_application_security_group_ids` and `destination_application_security_group_ids`. When the backend tier rescales or gains a NIC, the logical membership follows without any CIDR edit.

```hcl
resource "azurerm_application_security_group" "frontend" {
  name                = "asg-app-prod-frontend"
  location            = var.location
  resource_group_name = azurerm_resource_group.workload.name
}

resource "azurerm_application_security_group" "backend" {
  name                = "asg-app-prod-backend"
  location            = var.location
  resource_group_name = azurerm_resource_group.workload.name
}

resource "azurerm_network_security_group" "backend" {
  name                = "nsg-app-prod-backend"
  location            = var.location
  resource_group_name = azurerm_resource_group.workload.name
}

resource "azurerm_network_security_rule" "allow_frontend_to_backend" {
  name                                       = "allow-frontend-to-backend-5000"
  priority                                   = 2001
  direction                                  = "Inbound"
  access                                     = "Allow"
  protocol                                   = "Tcp"
  source_port_range                          = "*"
  destination_port_range                     = "5000"
  source_application_security_group_ids      = [azurerm_application_security_group.frontend.id]
  destination_application_security_group_ids = [azurerm_application_security_group.backend.id]
  resource_group_name                        = azurerm_resource_group.workload.name
  network_security_group_name                = azurerm_network_security_group.backend.name
}
```

Manage rules as separate `azurerm_network_security_rule` resources, never as inline blocks mixed with separate resources. Mixing the two styles makes Terraform fight itself: one style deletes rules the other style created, and plans never go quiet. Pick the separate-resource idiom for every NSG in the estate and give every rule an explicit, documented priority.

**Bad:** You write NSG rules against frontend and backend CIDR ranges, then debug production whenever autoscaling adds an address your rule never mentioned.

**Good:** You reference the frontend and backend ASGs directly, so tier membership is the rule, and scaling changes membership without touching the NSG.

> [!warning] Production trap
> An ASG only works where it is attached. A rule referencing an ASG that no NIC carries matches nothing, silently. Review NIC associations whenever a rule mysteriously allows or denies traffic the configuration says should flow.

## 4. Private endpoints and private DNS zones

Public endpoints are the default you should usually refuse. A **private endpoint** gives a platform service, such as Key Vault or Storage, a private IP from your subnet, so traffic never crosses the public internet. A **private DNS zone** makes the public hostname resolve to that private IP inside your VNets, which is the half beginners forget until name resolution sends traffic the long way around.

Zone names are service-specific and non-negotiable. Key Vault answers to `privatelink.vaultcore.azure.net` and Blob Storage to `privatelink.blob.core.windows.net`. Link each zone to the VNets that must resolve it, and bind the endpoint to the zone with a `private_dns_zone_group` so Azure registers the DNS record automatically.

```hcl
resource "azurerm_private_dns_zone" "vault" {
  name                = "privatelink.vaultcore.azure.net"
  resource_group_name = azurerm_resource_group.connectivity.name
}

resource "azurerm_private_dns_zone_virtual_network_link" "vault_workload" {
  name                  = "link-vault-to-app-prod"
  resource_group_name   = azurerm_resource_group.connectivity.name
  private_dns_zone_name = azurerm_private_dns_zone.vault.name
  virtual_network_id    = azurerm_virtual_network.workload.id
}

resource "azurerm_key_vault" "main" {
  name                          = "kv-app-prod-euwe"
  location                      = var.location
  resource_group_name           = azurerm_resource_group.workload.name
  tenant_id                     = data.azurerm_client_config.current.tenant_id
  sku_name                      = "standard"
  rbac_authorization_enabled    = true
  public_network_access_enabled = false
  soft_delete_retention_days    = 7
  purge_protection_enabled      = true
}

resource "azurerm_private_endpoint" "vault" {
  name                = "pe-kv-app-prod"
  location            = var.location
  resource_group_name = azurerm_resource_group.workload.name
  subnet_id           = azurerm_subnet.backend.id

  private_service_connection {
    name                           = "psc-kv-app-prod"
    private_connection_resource_id = azurerm_key_vault.main.id
    is_manual_connection           = false
    subresource_names              = ["vault"]
  }

  private_dns_zone_group {
    name                 = "pdzg-kv-app-prod"
    private_dns_zone_ids = [azurerm_private_dns_zone.vault.id]
  }
}
```

Repeat the same three-piece pattern for Storage with zone `privatelink.blob.core.windows.net` and subresource `blob`. Then set `public_network_access_enabled = false` on the service itself, because a private endpoint alongside an open public endpoint still leaves the public door unlocked.

> [!question]- Think first: You configure a Blob Storage private endpoint with `subresource_names = ["blob"]`. Which private DNS zone name must you link, and which zone-group field ties the endpoint to it?
> **Solution:** Link `privatelink.blob.core.windows.net` to every consuming VNet and bind the endpoint with `private_dns_zone_group { private_dns_zone_ids = [...] }`. The zone link ensures name resolution reaches the private IP instead of the public endpoint.

**Bad:** You deploy a private endpoint, skip the DNS zone link, and conclude private networking "does not work" while clients keep resolving the public IP.

**Good:** You deploy the zone, link every consuming VNet, bind the endpoint with `private_dns_zone_group`, disable public network access, and verify resolution from inside the workload subnet.

> [!tip] Expert corner
> Treat DNS links as part of the endpoint contract, reviewed with the same rigor as peering. A spoke that was never linked resolves platform hostnames publicly, bypassing your inspection path while every dashboard still shows a healthy private endpoint.

## 5. The load balancer Lego set versus layer 7

Azure Load Balancer is a kit of cooperating resources rather than one resource, and Mastering Chapter 10 builds it piece by piece. The **public IP** must be Standard SKU, Static allocation, and zonal across zones 1, 2, and 3. The **load balancer** carries a frontend IP configuration pointing at that public IP, also zonal. A **backend address pool** is the logical container, **NIC associations** enroll each zonal VM, a **probe** proves backend health, and a **rule** combines the AWS listener and target group into one declaration, including `disable_outbound_snat = true` so backend source preservation stays deterministic.

```hcl
resource "azurerm_public_ip" "frontend" {
  name                = "pip-lb-app-prod-frontend"
  location            = var.location
  resource_group_name = azurerm_resource_group.workload.name
  allocation_method   = "Static"
  sku                 = "Standard"
  zones               = ["1", "2", "3"]
}

resource "azurerm_lb" "frontend" {
  name                = "lb-app-prod-frontend"
  location            = var.location
  resource_group_name = azurerm_resource_group.workload.name
  sku                 = "Standard"

  frontend_ip_configuration {
    name                 = "PublicIPAddress"
    public_ip_address_id = azurerm_public_ip.frontend.id
    zones                = ["1", "2", "3"]
  }
}

resource "azurerm_lb_backend_address_pool" "frontend" {
  loadbalancer_id = azurerm_lb.frontend.id
  name            = "frontend-pool"
}

resource "azurerm_network_interface_backend_address_pool_association" "frontend" {
  count                   = var.az_count
  network_interface_id    = azurerm_network_interface.frontend[count.index].id
  ip_configuration_name   = "internal"
  backend_address_pool_id = azurerm_lb_backend_address_pool.frontend.id
}

resource "azurerm_lb_probe" "frontend_http" {
  loadbalancer_id = azurerm_lb.frontend.id
  name            = "http-probe"
  protocol        = "Http"
  port            = 5000
  request_path    = "/"
}

resource "azurerm_lb_rule" "frontend_http" {
  loadbalancer_id                = azurerm_lb.frontend.id
  name                           = "http-rule"
  protocol                       = "Tcp"
  frontend_port                  = 80
  backend_port                   = 5000
  frontend_ip_configuration_name = "PublicIPAddress"
  probe_id                       = azurerm_lb_probe.frontend_http.id
  backend_address_pool_ids       = [azurerm_lb_backend_address_pool.frontend.id]
  disable_outbound_snat          = true
}
```

Every zonal component needs its zones set explicitly: on the public IP, on the frontend configuration, and on each backend VM. Miss one and the chain silently degrades from zonal to regional, which surfaces only during the zone failure you built the design to survive.

Azure Load Balancer is layer 4, meaning transport-level forwarding by IP and port with health probes and no understanding of HTTP semantics. Choose **Application Gateway** when you need layer 7 behavior: path-based routing, TLS termination with a Web Application Firewall, host-based listeners, and rewrite rules. Choose **Azure Bastion** for administration, because it brokers RDP and SSH over TLS through the portal or CLI with no public IP on the workload at all. Choose **Azure Firewall** in the hub when you need centralized inspection of egress and spoke-to-spoke traffic behind the UDRs from Section 2.

> [!question]- Think first: You need host-based routing, TLS termination with WAF, and admin SSH with no public IP on any VM. Which Azure services cover each requirement, and why is Azure Load Balancer alone insufficient?
> **Solution:** Application Gateway provides host-based routing, TLS termination, and WAF; Azure Bastion provides SSH and RDP with no public IPs. Azure Load Balancer is layer 4 only, so it understands neither HTTP host routing nor TLS termination or WAF inspection.

| Capability | Azure Load Balancer | Application Gateway |
|---|---|---|
| Layer | 4 (IP and port) | 7 (HTTP-aware) |
| Routing | Frontend port to backend port | Host and path rules, rewrites |
| TLS | Pass-through, terminate on backend | Terminate centrally, optional WAF |
| Typical fit | Raw TCP, zonal VM tiers | Web apps needing WAF and path routing |

```mermaid
flowchart LR
    A["Internet"] --> B["Application Gateway (L7, WAF)"]
    B --> C["Frontend tier (ASG)"]
    C --> D["Backend tier (ASG)"]
    E["Admin via Azure Bastion"] --> C
    C --> F["Hub firewall via UDR"]
```

**Bad:** You terminate TLS and publish one public load balancer per workload, each with its own policy drift and its own incident waiting to happen.

**Good:** You place one governed Application Gateway or hub firewall at the edge, keep load balancing layer 4 inside tiers, administer through Bastion, and inspect egress through the hub.

> [!warning] Exam trap
> "Which resource combines the listener and the target group?" is `azurerm_lb_rule`. "Which setting preserves backend visibility by disabling source NAT on the rule?" is `disable_outbound_snat = true`. "Which service gives RDP and SSH without public IPs on VMs?" is Azure Bastion.

## Key takeaways

- Azure VNets and subnets are region-scoped and span all availability zones, unlike AZ-scoped AWS subnets, so zone placement belongs on each resource.
- Allocate address space with `cidrsubnet()` from one governed supernet, keep blocks tight, and never overlap CIDRs you intend to peer.
- Hub-and-spoke peering is non-transitive, so spokes reach each other and the internet only through deliberate routes to hub services such as Azure Firewall.
- Enable `allow_gateway_transit` on the hub and `use_remote_gateways` on the spoke, and steer forced traffic with route tables and subnet associations.
- Use ASGs referenced from separate `azurerm_network_security_rule` resources to filter by workload identity, and never mix inline and separate rule styles.
- Private endpoints need matching private DNS zones, VNet links, and `private_dns_zone_group` bindings, plus `public_network_access_enabled = false` on the service.
- Assemble Azure Load Balancer from public IP, frontend configuration, backend pool, NIC associations, probe, and rule, with zones on every zonal piece and `disable_outbound_snat = true`.
- Reserve Application Gateway for layer 7 needs, Bastion for administration, and the hub firewall for centralized inspection.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/7** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Your AWS-trained colleague proposes three subnets in Azure, one per availability zone, for a zonal virtual machine tier. Explain why one subnet per tier is correct on Azure and where zone placement belongs instead.

> [!success]- Show solution
> Azure subnets are region-scoped and span every availability zone in the region, so one subnet per tier is sufficient. Zone placement is a property of each resource: set `zone` on VMs and `zones = ["1", "2", "3"]` on zonal resources such as public IPs and load balancer frontends.

### Question 2

A spoke VNet is peered to the hub, and a VM in the spoke can reach the internet and hub services. A VM in a second spoke cannot reach the first spoke. What two mechanisms are missing, and how do you verify the fix?

> [!success]- Show solution
> VNet peering is non-transitive, so spoke-to-spoke traffic needs a user-defined route through the hub (typically Azure Firewall) plus the appropriate route table association. Verify from a spoke VM NIC with `az network nic show-effective-route-table`, and confirm both directions of each peering exist.

### Question 3

You want spoke VNets to use the hub's ExpressRoute gateway without deploying a gateway per spoke. Which peering booleans on each side make that work?

> [!success]- Show solution
> Set `allow_gateway_transit = true` on the hub's peering to the spoke and `use_remote_gateways = true` on the spoke's peering to the hub. `use_remote_gateways` fails without gateway transit enabled on the hub side.

### Question 4

An NSG rule references an application security group, yet traffic from the frontend tier still hits the default deny. No frontend NIC carries the ASG. What is the fix, and which resource performs the association?

> [!success]- Show solution
> Attach the ASG to each frontend NIC with `azurerm_network_interface_application_security_group_association`. ASG rule matches are driven by NIC membership, so an unreferenced ASG matches no traffic.

### Question 5

Your NSG plan shows repeated rule deletions on every apply. What configuration mistake causes this, and what idiom should you standardize on in `azurerm ~> 4.0`?

> [!success]- Show solution
> You mixed inline `security_rule` blocks with separate `azurerm_network_security_rule` resources on the same NSG, so each style removes the other's rules. Standardize on separate rule resources with explicit priorities and remove all inline blocks.

### Question 6

A private endpoint for Key Vault exists and `public_network_access_enabled = false` is set, but a VM in a spoke VNet still resolves `kv-app-prod-euwe.vault.azure.net` to a public IP. Name the missing resources and fields.

> [!success]- Show solution
> Create the `azurerm_private_dns_zone` named `privatelink.vaultcore.azure.net`, link it to the spoke VNet with `azurerm_private_dns_zone_virtual_network_link`, and bind the endpoint via `private_dns_zone_group { private_dns_zone_ids = [...] }`. Without the VNet link and zone-group binding, resolution stays public.

### Question 7

For a zonal Azure Load Balancer across zones 1, 2, and 3, list the resources and attributes that must carry `zones = ["1", "2", "3"]`, and explain what `disable_outbound_snat = true` preserves.

> [!success]- Show solution
> Set zones on the Standard Static `azurerm_public_ip`, the load balancer `frontend_ip_configuration`, and each backend VM placed into its zone (enrolled through NIC associations). `disable_outbound_snat = true` on `azurerm_lb_rule` preserves the backend's original source IP for outbound connections instead of rewriting it to the load balancer frontend.

**Next chapter:** [[DevOps/Terraform/05_Azure_Workloads_And_Compute/02_Azure_VMs_VMSS_Packer_And_Provisioners|Azure VMs, VMSS, Packer, and provisioners]] puts workloads behind these networks — immutable Packer images, zonal VMs and scale sets, and provisioners kept firmly as a last resort.
