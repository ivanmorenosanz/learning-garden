---
tags: [terraform, azure, databases, postgresql, azure-sql, cosmos-db, redis, networking, front-door, disaster-recovery, devops, learning]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Mark Tinderholt, Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure, Packt Publishing (2024)"
  - "Robert Glenn, Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform, O'Reilly Media (2026)"
  - "Yevgeniy Brikman, Terraform: Up and Running: Writing Infrastructure as Code, 3rd ed., O'Reilly Media (2022)"
  - "Gilbert and Lynch (2002), Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services, ACM SIGACT News — DOI: https://doi.org/10.1145/564585.564601"
  - "Hummer, Rosenberg, Oliveira, and Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013 — DOI: https://doi.org/10.1007/978-3-642-45065-5_19"
  - "Rose, Borchert, Mitchell, and Connelly (2020), Zero Trust Architecture, NIST SP 800-207 — DOI: https://doi.org/10.6028/NIST.SP.800-207"
  - "HashiCorp azurerm Provider Registry — https://registry.terraform.io/providers/hashicorp/azurerm/latest"
  - "HashiCorp Terraform Documentation — https://developer.hashicorp.com/terraform/docs"
---

# 06. Stateful databases, edge networking, and multi-region disaster recovery

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 5 — Azure Workloads and Compute|Theme 5 — Azure Workloads and Compute]] · Prev: [[DevOps/Terraform/05_Azure_Workloads_And_Compute/05_Azure_AzAPI_Verified_Modules_And_Hybrid_Provider_Patterns|05 — Azure AzAPI 2.x, Azure Verified Modules (AVM), and hybrid provider patterns]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform|01 — Secrets, Key Vault, and ephemeral Terraform]]

> [!abstract] Abstract
> Stateful data tiers and global edge entry points concentrate recovery risk because an erroneous replacement destroys durable data rather than a reproducible compute instance, and they are the components most commonly exempted from routine disaster-recovery rehearsals. Azure's managed databases expose zone-redundant high availability, geo-replication, and customer-managed key encryption, while edge services such as Front Door, Application Gateway with WAF v2, Azure Firewall, Bastion, and Virtual WAN define the ingress and segmentation perimeter. This note develops Terraform guardrails for stateful resources, copy-paste `azurerm ~> 4.0` patterns for PostgreSQL Flexible Server, Azure SQL failover groups, Cosmos DB, and managed Redis, expand-and-contract zero-downtime migrations, and formal RPO/RTO and composite availability reasoning for multi-region active-passive and active-active topologies [1][2][3]. Consistency and partition-tolerance trade-offs under network partitions motivate why multi-region database replication settings and failover automation must be explicit rather than inferred from Terraform state [4].

**In one sentence:** Stateful databases and edge networking require Terraform configurations that protect data from accidental replacement, express failover explicitly, and never let a routine apply override a live disaster-recovery failover.

**If you remember only one thing:** Terraform manages the desired steady-state topology, while failover controllers manage the live primary replica; if those two writers share a field without an ownership contract, your next apply becomes a second disaster.

> [!info] New to stateful Azure data tiers?
> Think of a stateless web server as a paper cup you can replace in seconds and a production database as a library that carries years of irreplaceable records. Replacing the cup is a non-event; replacing the library wing because someone changed a zone setting is catastrophic, and moving the library to another building requires copying every shelf before closing the old reading room.

## 1. Why stateful data tiers have asymmetric blast radius

Stateless compute is designed around replaceability: an image is immutable, sessions are externalized, and a destroyed virtual machine or container simply gets recreated from the pipeline. Stateful data tiers invert every one of those properties. A database carries durable business records, accumulated schema migrations, identity bindings, encryption key wrappers, and network allow lists; a Terraform plan that replaces a database drops all of them, and backups may restore only to a point in time with data loss and hours of validation.

The resource patterns below follow current AzureRM provider semantics [7] and Terraform language behavior [8]. The risk is compounded by drift sources that are intentional. Autoscaling storage grows past the Terraform-declared size, zone failover changes which replica is primary, geo-replication promotes a secondary region, and automated maintenance rotates certificates or node SKUs. If Terraform is configured to diff these operational realities, every apply detects drift and proposes to rewrite them, either causing perpetual plan noise or accidentally reversing a real failover. Stateless guardrails therefore center on immutability and fast replacement, whereas stateful guardrails center on accident prevention, narrow property ownership, and separation between steady-state topology and live failover state.

*Table 1: Terraform guardrails for stateful data resources.*

| Guardrail | Terraform mechanism | Threat mitigated | Operational caveat |
|---|---|---|---|
| Prevent accidental deletion | `lifecycle { prevent_destroy = true }` | Replacement or destroy from a mis-edit | Blocks legitimate decommissioning until removed in a reviewed change |
| Ignore autoscaling and operator fields | `lifecycle { ignore_changes = [storage_mb, zone] }` | Plan drift from platform autoscaling and failover | Hides intentional changes to those fields |
| Keep secrets out of state | Write-only `*_wo` and `*_wo_version` arguments | Plaintext admin passwords in state or plan | Requires Terraform 1.11+ or OpenTofu 1.10+ write-only support; version must be bumped to reapply |
| Encrypt with customer keys | `customer_managed_key` blocks and Key Vault access | Platform-managed key compliance gaps | Key rotation and purge protection are separate lifecycle concerns |
| Isolate the data plane | Private Endpoint plus delegated or dedicated subnet | Public internet exposure | DNS zone registration must be automated or names do not resolve |
| Preserve across replacement | `create_before_destroy` where supported | Outage during SKU or tier changes | Not supported for every engine; validate with plan and staging |

> [!warning] Production / Exam trap
> `prevent_destroy` is a lifecycle guard, not a backup strategy. It is ignored when the entire state file is lost or when an engineer edits the block out in a hurried change, and it blocks Terraform's own replacement cycles. Pair it with Azure-native point-in-time restore, geo-redundant backups, and long-term retention on every production database, and test restores on a schedule.

## 2. Production `azurerm ~> 4.0` patterns for stateful engines

The four engine families below cover the majority of Azure application backends, and each has a distinct Terraform ownership surface. PostgreSQL Flexible Server is the most Terraform-sensitive because storage growth and HA state are frequently changed outside infrastructure code; Azure SQL and Failover Groups add a second region and a failover-policy object; Cosmos DB spans locations and consistency levels; and Redis or Managed Redis is typically a cache with stricter latency tolerance but important TLS and private-endpoint settings.

The PostgreSQL example enables Zone-Redundant HA, private DNS, and Microsoft Entra authentication, while using an ephemeral random password only for the initial administrator path and marking auto-grow storage as ignored so monthly storage growth does not cause plan drift.

```hcl
resource "azurerm_postgresql_flexible_server" "orders" {
  name                          = "psql-orders-prod-weu"
  resource_group_name           = azurerm_resource_group.data.name
  location                      = azurerm_resource_group.data.location
  version                       = "16"
  sku_name                      = "GP_Standard_D4ds_v5"
  storage_mb                    = 131072
  auto_grow_enabled             = true
  backup_retention_days         = 35
  geo_redundant_backup_enabled  = true
  public_network_access_enabled = false

  high_availability {
    mode                      = "ZoneRedundant"
    standby_availability_zone = "2"
  }
  authentication {
    active_directory_auth_enabled = true
    password_auth_enabled         = false
    tenant_id                     = data.azurerm_client_config.current.tenant_id
  }
  identity { type = "SystemAssigned" }
  lifecycle {
    prevent_destroy = true
    ignore_changes  = [storage_mb, zone]
  }
  tags = local.common_tags
}
resource "azurerm_private_dns_zone" "postgres" {
  name                = "privatelink.postgres.database.azure.com"
  resource_group_name = azurerm_resource_group.data.name
}
resource "azurerm_private_dns_zone_virtual_network_link" "postgres" {
  name                  = "orders-vnet-link"
  private_dns_zone_name = azurerm_private_dns_zone.postgres.name
  resource_group_name   = azurerm_resource_group.data.name
  virtual_network_id    = azurerm_virtual_network.spoke.id
}
```

Azure SQL Database paired with a Failover Group exposes the second region as a Terraform object, which is exactly where the failover-drift trap begins. Terraform can declare the server, elastic pool, database, and failover group policy, but during a real regional outage an operator or Azure's automated failover promotes the secondary server. If the database resource carries `failover_group_id` or replication-related fields that change on promotion, the next apply may try to fail back or replace the database.

```hcl
resource "azurerm_mssql_server" "orders_primary" {
  name                          = "sql-orders-prod-weu"
  resource_group_name           = azurerm_resource_group.data.name
  location                      = azurerm_resource_group.data.location
  version                       = "12.0"
  minimum_tls_version           = "1.3"
  public_network_access_enabled = false
  identity { type = "SystemAssigned" }
  lifecycle { prevent_destroy = true }
}

resource "azurerm_mssql_database" "orders" {
  name         = "orders"
  server_id    = azurerm_mssql_server.orders_primary.id
  sku_name     = "GP_Gen5_8"
  zone_redundant = true
  max_size_gb  = 2048
  lifecycle {
    prevent_destroy = true
    ignore_changes  = [max_size_gb, zone_redundant]
  }
}

resource "azurerm_mssql_failover_group" "orders" {
  name               = "fog-orders-prod"
  server_id          = azurerm_mssql_server.orders_primary.id
  databases          = [azurerm_mssql_database.orders.id]

  partner_server {
    id = azurerm_mssql_server.orders_secondary.id
  }
  read_write_endpoint_failover_policy {
    mode          = "Manual"
    grace_minutes = 60
  }
  lifecycle {
    ignore_changes = [read_write_endpoint_failover_policy]
  }
}
```

Cosmos DB offers the clearest example of consistency versus availability trade-offs. The resource declares multiple `geo_location` blocks, the default consistency level, and zone redundancy inside each location; changing `default_consistency_level` is a stateful decision with application-visible consequences, so it belongs in a specific reviewed change rather than incidental cleanup.

```hcl
resource "azurerm_cosmosdb_account" "catalog" {
  name                = "cosmos-catalog-prod"
  location            = azurerm_resource_group.data.location
  resource_group_name = azurerm_resource_group.data.name
  offer_type          = "Standard"
  kind                = "GlobalDocumentDB"
  consistency_policy {
    consistency_level       = "Session"
    max_interval_in_seconds = 5
  }
  geo_location {
    location          = azurerm_resource_group.data.location
    failover_priority = 0
    zone_redundant    = true
  }
  geo_location {
    location          = "westeurope"
    failover_priority = 1
    zone_redundant    = true
  }
  backup {
    type = "Continuous"
    tier = "Continuous30Days"
  }
  is_virtual_network_filter_enabled = true
  public_network_access_enabled     = false
  local_authentication_disabled     = true
  lifecycle {
    prevent_destroy = true
    ignore_changes  = [geo_location, failover_priority]
  }
}
```

For managed Redis tiers, the Terraform surface differs between the classic `azurerm_redis_cache` and the newer Azure Managed Redis resource, so validate which resource type the organization standardizes on before copying examples. The invariant remains: TLS minimum version, private endpoint, diagnostic settings, and no public access.

```hcl
resource "azurerm_redis_cache" "sessions" {
  name                = "redis-sessions-prod-weu"
  location            = azurerm_resource_group.data.location
  resource_group_name = azurerm_resource_group.data.name
  capacity                      = 2
  family                        = "P"
  sku_name                      = "Premium"
  shard_count                   = 2
  minimum_tls_version           = "1.2"
  public_network_access_enabled = false
  redis_configuration { maxmemory_policy = "allkeys-lru" }
  lifecycle { prevent_destroy = true }
}
```

> [!question]- Think first: Why does `ignore_changes = [geo_location, failover_priority]` on Cosmos DB not mean Terraform stops managing the account?
> **Solution:** It only excludes those two arguments from diff reconciliation while the rest of the account remains managed. Terraform still enforces encryption, backup policy, firewall, and public access settings, but accepts that an operator or Azure failover may reorder or add locations at runtime.

## 3. Expand-and-contract zero-downtime stateful migrations

Changing a database's SKU, engine version, subnet, or deployment model often cannot be done as an in-place Terraform update, and a naive replacement plan would delete production data. Expand-and-contract converts one destructive change into a sequence of additive, reversible, and finally dissipative steps: create the new target alongside the old one, replicate or dual-write, validate, shift traffic, verify, and only then decommission the old tier inside a reviewed change with `prevent_destroy` removed.

```mermaid
flowchart LR
    A["Expand: provision new tier"] --> B["Replicate or dual-write"]
    B --> C{"Lag and checksum within SLO?"}
    C -->|"No"| B
    C -->|"Yes"| D["Freeze writes briefly or keep dual-write"]
    D --> E["Cut over connection strings"]
    E --> F["Validate application traffic"]
    F --> G["Contract: remove old tier from state and delete"]
```

*Figure 2: Expand-and-contract timeline for a stateful migration. The contraction step happens only after the new tier has served production traffic and verified data parity.*

In Terraform terms, the old resource is moved into its own module or workspace with `prevent_destroy` temporarily removed only in the final contraction change, and the application connection string is an output that switches from the old endpoint to the new endpoint. Keeping the cutover behind a single variable or Front Door origin switch gives a fast rollback path during the validation window. For same-engine replica promotion, the sequence is create read replica, wait for replication lag to reach zero, promote the replica, repoint the application, and then remove the old primary declaration.

```hcl
# Expand: both tiers exist; application traffic switches via one output variable.
locals {
  active_database_endpoint = var.cutover_complete ? (
    azurerm_postgresql_flexible_server.new.fqdn
  ) : azurerm_postgresql_flexible_server.old.fqdn
}

output "database_endpoint" {
  value = local.active_database_endpoint
}
```

> [!warning] Production / Exam trap
> Never perform the contraction (destroy of the old database) in the same pull request as the expansion and cutover. If the application has cached the old endpoint, has in-flight writes, or discovers a schema incompatibility after cutover, the old tier is the fastest rollback target. Keeping it running for a defined bake period is intentional redundancy, not wasted spend.

The same additive-first logic governs network transitions on a live database.

> [!question]- Think first: Expand-and-contract must also be applied to networking when moving a database from public access to a delegated private subnet. Which two Terraform resources must be created before the database's network mode changes?
> **Solution:** First the private endpoint or delegated subnet and its network association, and second the Private DNS zone plus virtual network link and A record registration. Only after those exist and resolve correctly from the application subnet should the database switch to private-only access and public access be disabled.

## 4. Enterprise edge networking patterns

Edge networking defines how traffic enters Azure, how it is inspected, and how internal services are exposed to other networks safely. Custom hub-and-spoke gives maximum control and is the common baseline for existing enterprises; Azure Virtual WAN provides Microsoft-managed hub routing and global transit across branches and regions with less custom peering upkeep. Azure Firewall with Firewall Policy centralizes egress and east-west inspection, Bastion provides browser-based administrative access without public RDP or SSH on virtual machines, Application Gateway with WAF v2 handles regional layer-7 routing and web attack inspection, Azure Front Door provides global anycast layer-7 routing with origin groups and caching, and Private Link Service lets service owners publish internal load-balancer-backed services to consumers across VNet and tenant boundaries without exposing their network ranges.

```mermaid
flowchart TB
    U["Internet users"] --> FD["Azure Front Door (global L7, WAF, origin groups)"]
    FD --> AG["Application Gateway + WAF v2 (regional L7)"]
    AG --> APP["App Service or AKS ingress"]
    ADMIN["Operators"] --> BAS["Azure Bastion (no public RDP/SSH)"]
    BAS --> VM["Private VMs"]
    subgraph Hub["Hub VNet or Virtual WAN hub"]
        FW["Azure Firewall + Policy"] --> HUB["Route intent and egress inspection"]
    end
    APP --> PE["Private Endpoint"]
    PE --> DB["PostgreSQL and Redis private DNS"]
    subgraph Partner["Partner VNet or tenant"]
        PLS["Private Link Service"] --> ILB["Internal Load Balancer"]
    end
    ILB --> APP
    APP --> FW
```

*Figure 3: Layered Azure edge security architecture from global Front Door through regional WAF and hub inspection to private data endpoints, Bastion administration, and Private Link Service exposure.*

*Table 2: Edge networking selector by requirement.*

| Requirement | Primary service | Terraform resource family | Key pitfall |
|---|---|---|---|
| Global HTTP routing, failover, WAF | Azure Front Door | `azurerm_cdn_frontdoor_*` | Origin health probes and custom domain certificate validation |
| Regional L7 routing and WAF | Application Gateway v2 | `azurerm_application_gateway` with WAF policy | Subnet sizing and backend health probe configuration |
| Centralized egress and inspection | Azure Firewall and Policy | `azurerm_firewall` plus `azurerm_firewall_policy` | Route table next-hop and forced tunneling symmetry |
| Branch and multi-region transit | Azure Virtual WAN | `azurerm_virtual_wan` and hub resources | Hub route customizations and overlapping address spaces |
| Admin access without public IPs | Azure Bastion | `azurerm_bastion_host` | Subnet naming and NSG rules blocking Bastion |
| Cross-tenant private service exposure | Private Link Service | `azurerm_private_link_service` and endpoint connections | NAT subnet and approval workflow for consumer connections |

A production Front Door configuration declares a profile, endpoint, origin group with health probes, and origins, and keeps WAF policy separate so the policy can be audited as a security object rather than buried inside routing code.

```hcl
resource "azurerm_cdn_frontdoor_profile" "web" {
  name                = "afd-web-prod"
  resource_group_name = azurerm_resource_group.edge.name
  sku_name            = "Premium_AzureFrontDoor"
}

resource "azurerm_cdn_frontdoor_origin_group" "web" {
  name                     = "origins-web"
  cdn_frontdoor_profile_id = azurerm_cdn_frontdoor_profile.web.id
  load_balancing {
    sample_size                 = 4
    successful_samples_required = 3
  }
  health_probe {
    path                = "/healthz"
    protocol            = "Https"
    interval_in_seconds = 30
  }
}

resource "azurerm_cdn_frontdoor_origin" "app_gateway" {
  name                           = "appgw-weu"
  cdn_frontdoor_origin_group_id  = azurerm_cdn_frontdoor_origin_group.web.id
  host_name                      = azurerm_public_ip.appgw.fqdn
  certificate_name_check_enabled = true
  origin_host_header             = "app.contoso.example"
  priority                       = 1
  weight                         = 1000
}
```

Private Link Service makes internal services consumable by another tenant without leaking VNet topology, aligning with zero-trust segmentation principles where trust is evaluated per service identity and explicit connection approval rather than network location [6].

```hcl
resource "azurerm_private_link_service" "catalog_api" {
  name                                        = "pls-catalog-api-prod"
  location                                    = azurerm_resource_group.edge.location
  resource_group_name                         = azurerm_resource_group.edge.name
  auto_approval_subscription_ids              = [var.consumer_subscription_id]
  visibility_subscription_ids                 = [var.consumer_subscription_id]
  load_balancer_frontend_ip_configuration_ids = [azurerm_lb_frontend_ip_configuration.catalog.id]
  nat_ip_configuration {
    name                          = "primary"
    primary                       = true
    subnet_id                     = azurerm_subnet.pls_nat.id
    private_ip_address_allocation = "Dynamic"
  }
}
```

> [!tip] Expert corner
> Prefer Azure Front Door Premium with Private Link origins when the regional origin is an internal Application Gateway or internal load balancer that must not be reachable from the internet. Standard Front Door origins require a public origin endpoint, whereas Private Link origin support removes that exposure and keeps the origin path private inside the virtual network.

Administrative access is the second half of the edge perimeter and follows the same private-first principle.

> [!important] Bastion and zero-trust operations
> Azure Bastion eliminates public management IPs on virtual machines, but it does not eliminate identity or RBAC risk. Combine `azurerm_bastion_host` with Entra-based VM login, just-in-time access policy, and session recording or diagnostic logs, and keep the Bastion subnet NSG rules aligned with the documented required ports.

## 5. Multi-region disaster recovery: RPO, RTO, and composite availability

Disaster recovery is a pair of quantified objectives and a tested operating procedure, not merely a second copy of the region's Terraform. Recovery point objective, RPO, bounds how much data may be lost measured in time; recovery time objective, RTO, bounds how long service restoration may take. Asynchronous database replication usually caps RPO at seconds to minutes, while synchronous replication reduces RPO toward zero at the cost of write latency and regional coupling. RTO includes detection, decision, failover initiation, DNS or Front Door convergence, application validation, and rollback if the failover is bad.

Availability across independent components combines multiplicatively in failure probability rather than additively in availability. For two independent replicas with availabilities $A_1$ and $A_2$, the probability that both fail simultaneously is $(1 - A_1)(1 - A_2)$, so composite availability is:

$$A_{\text{multi}} = 1 - (1 - A_1)(1 - A_2)$$

The symbol legend is: $A_{\text{multi}}$ is composite availability of the redundant pair, and $A_1$ and $A_2$ are the individual availabilities of each region or component expressed as fractions between zero and one. The formula assumes independence, so shared control planes, shared DNS, shared identity, or a single Front Door profile configured without healthy failover constrain real availability below the theoretical value, a caveat consistent with CAP-theorem reasoning about partitioned distributed systems [4].

*Table 3: DR tiers, typical topology, and achievable RPO and RTO.*

| DR tier | Topology | Data strategy | Typical RPO | Typical RTO | Terraform topology implication |
|---|---|---|---|---|---|
| Backup and restore | Single region | Geo-redundant backups | Hours | Hours to days | One state for primary plus restore automation |
| Pilot light | Secondary region pre-created minimal | Async geo-replica | Minutes | Tens of minutes to hours | Two region roots, secondary scaled down |
| Warm standby | Both regions running reduced capacity | Async replication plus read replicas | Seconds to minutes | Minutes to tens of minutes | Two symmetric roots, capacity variables |
| Active-active | Both regions serving traffic | Multi-master or globally replicated data | Near zero to seconds | Near zero for regional failure | Per-region roots plus global Front Door and DNS |

> [!question]- Think first: Two regions each advertise 99.9 percent availability. What is composite availability under the independence assumption, and what common Azure dependency breaks that assumption?
> **Solution:** $1 - 0.001 \times 0.001 = 0.999999$, or 99.9999 percent. In practice global Front Door DNS, Entra ID token issuance, shared Key Vault, and the shared Terraform state backend are single points of dependency, and Azure regional pairs are far enough apart for most failures but not an absolute guarantee against correlated control-plane incidents.

```mermaid
flowchart TB
    U["Users"] --> FD["Azure Front Door (priority 1 primary, priority 2 secondary)"]
    FD -->|"Priority 1"| PR["Primary region weu"]
    FD -->|"Priority 2 failover"| SR["Secondary region eus"]
    subgraph P["Primary region weu"]
        PA["App Service or AKS"] --> PDB["PostgreSQL primary (Zone-Redundant HA)"]
        PA --> PKE["Key Vault and Private DNS"]
    end
    subgraph S["Secondary region eus"]
        SA["Warm standby compute"] --> SDB["Read replica or SQL secondary"]
        SA --> SKE["Key Vault replica"]
    end
    PDB -->|"async replication"| SDB
    PDB -->|"geo-redundant backup"| BK["Geo-redundant backup store"]
    DR["DR orchestrator or manual runbook"] -->|"promote replica, disable origin, document"| S
```

*Figure 1: Active-passive multi-region disaster recovery topology. Front Door routes by priority, databases replicate asynchronously, and failover orchestration promotes the secondary while Terraform state reflects the declared steady state.*

## 6. The failover-drift trap and DR ownership boundaries

The most dangerous Terraform DR failure is not a missing resource; it is a successful failover followed by an automated pipeline applying the regular Terraform plan. If the failover group object, Cosmos DB priority ordering, Front Door origin priority, or database replication role is declared in Terraform and changed by the live failover, that apply sees drift and attempts to restore the declared primary. The result can be a fail-back during degraded primary conditions, data divergence, or even a replacement plan on the database itself.

The resolution is an explicit ownership boundary between steady-state topology and live failover state. Terraform owns resource existence, networking, encryption, backup policy, and endpoint definitions; a failover controller or documented runbook owns the mutable fields that change during an event, and those fields are excluded with narrow `ignore_changes` while a state-lock or pause gate blocks autonomous applies during incident response. When the incident ends, a deliberate reconciliation change updates the declared primary so the configuration once again matches reality.

```hcl
# Bad: Terraform declares mutable failover ordering and fights live failover.
resource "azapi_resource" "bad_cosmos" {
  type      = "Microsoft.DocumentDB/databaseAccounts@2024-11-15"
  parent_id = azurerm_resource_group.data.id
  body = { locations = [
    { locationName = "westeurope", failoverPriority = 0 },
    { locationName = "eastus", failoverPriority = 1 }
  ] }
}

# Good: topology is declared, live failover state is not continuously reconciled.
resource "azurerm_cosmosdb_account" "good" {
  name                = "cosmos-catalog-prod"
  location            = "westeurope"
  resource_group_name = azurerm_resource_group.data.name
  offer_type          = "Standard"
  kind                = "GlobalDocumentDB"
  consistency_policy { consistency_level = "Session" }
  geo_location {
    location          = "westeurope"
    failover_priority = 0
  }
  geo_location {
    location          = "eastus"
    failover_priority = 1
  }
  lifecycle {
    prevent_destroy = true
    ignore_changes  = [geo_location, failover_priority]
  }
}
```

> [!warning] Production / Exam trap
> Pausing CI/CD applies during an incident is necessary but insufficient if a scheduled pipeline or a developer laptop can still run `terraform apply`. Use remote state locking, a change-freeze policy enforced in pipeline configuration, and a documented post-incident reconciliation procedure. Never use `terraform state mv` or manual state edits as the failover mechanism; record the actual post-failover topology and then update code in a reviewed change.

DR game days turn recovery from a slide deck into verified evidence. A game day script should break a dependency or simulate a regional failure in a non-production or controlled production window, record detection time, execute the runbook, measure achieved RPO and RTO against the tier targets, and verify that an autonomous `terraform plan` run after failover either reports no changes or is blocked by the freeze policy until reconciliation. The same exercise validates backup restores, DNS certificate readiness in the secondary region, quota capacity for warm standby scale-up, and Key Vault secret availability.

> [!question]- Think first: Why is a warm standby cheaper than active-active but more expensive than a pilot light, and which Terraform design choice controls the difference?
> **Solution:** Warm standby runs reduced compute in the secondary region so scale-up is quick, whereas pilot light keeps only data replication and pre-created minimal network and identity; active-active doubles serving capacity and requires multi-master or conflict-resolving data. Terraform controls the difference through per-region capacity variables and the composition of each regional root module rather than duplicating code.

## 7. Operational delivery, testing, and failure modes

Stateful and edge resources should not be validated only with `terraform validate` or a footing that stops at static checks. Plan-time policy tests should assert that every `azurerm_postgresql_flexible_server` or `azurerm_mssql_database` has `prevent_destroy`, that public network access is disabled for data tiers, that diagnostic settings route to a central workspace, and that Front Door has at least one health probe. Integration environments should run restore drills from geo-redundant backups and timed failover drills at a cadence defined by the DR tier, and CI should produce a JSON plan artifact that reviewers inspect for any `destroy` or `replace` action on resources tagged as stateful.

Idempotence is itself a production property for hybrid and stateful estates. Running a second apply immediately after a successful one should produce an empty plan; if it does not, the most common causes are unignored autoscaling fields, action resources without triggers, defaulted API properties, or a failover field being reasserted by `azurerm` after an operator or Azure automation changed it [5]. Treat non-empty second plans as defects to fix in configuration ownership, never as acceptable noise.

## Key takeaways

- Stateful data tiers have asymmetric blast radius because replacement destroys durable data and operational fields drift intentionally through autoscaling and failover.
- Apply `prevent_destroy`, narrow `ignore_changes`, customer-managed encryption, private endpoints, and write-only credentials together on every production database.
- PostgreSQL Flexible Server, Azure SQL failover groups, Cosmos DB, and Redis each expose distinct Terraform ownership fields; treat consistency levels and failover priorities as intentional reviewed changes.
- Expand-and-contract converts destructive stateful changes into additive provision, replication and validation, traffic cutover, and deferred contraction.
- Edge architecture layers Front Door, Application Gateway with WAF v2, Azure Firewall, Bastion, Virtual WAN, and Private Link Service according to exposure, inspection, transit, and administration requirements.
- Multi-region composite availability follows $A_{\text{multi}} = 1 - (1 - A_1)(1 - A_2)$ under independence, but shared DNS, identity, Front Door, and state backends bound real-world availability.
- Never let Terraform continuously reconcile live failover state; establish an explicit ownership boundary, incident freeze, and post-event reconciliation change.
- Verify DR with timed game days and restore drills that measure achieved RPO and RTO, not with documentation alone.

## Chapter exam

**Question 1 (scenario).** A production PostgreSQL Flexible Server plan suggests replacing the database because its `storage_mb` was manually increased by autoscaling. What two changes should be made, and what risk must still be mitigated outside Terraform?

> [!success]- Show solution
> **Answer:** Add `lifecycle { ignore_changes = [storage_mb] }` and `prevent_destroy = true`, then rely on geo-redundant backups and tested restores for protection.
>
> **Why:** Autoscaling legitimately changes storage outside Terraform, so ignoring that field prevents perpetual plans that could shrink or replace the server, while `prevent_destroy` stops accidental replacement; neither substitutes for backup and restore verification.

**Question 2 (code).** Identify the two defects in this SQL failover group configuration for a regulated production environment.

```hcl
resource "azurerm_mssql_failover_group" "fog" {
  name             = "fog-orders"
  server_id        = azurerm_mssql_server.primary.id
  databases        = [azurerm_mssql_database.orders.id]
  partner_server { id = azurerm_mssql_server.secondary.id }
  read_write_endpoint_failover_policy {
    mode          = "Automatic"
    grace_minutes = 60
  }
}
```

> [!success]- Show solution
> **Answer:** The failover group lacks `lifecycle { ignore_changes = [read_write_endpoint_failover_policy] }` or an explicit ownership policy for live failover, and automatic failover with a 60-minute grace period may exceed the required RTO and needs to be justified against business and data-consistency requirements; also the primary and secondary databases must be encrypted and private, which is not shown [7].
>
> **Why:** If operators or Azure automation change the failover policy during an incident, Terraform will plan to restore the declared value and potentially fight the live state; automatic failover can also promote secondary during transient issues with data-loss implications depending on replication setup.

**Question 3 (math).** Three independent components each provide 99.9 percent availability. Compute composite availability under independence and explain one reason the real value may be lower.

> [!success]- Show solution
> **Answer:** $1 - (1 - 0.999)^3 = 1 - 10^{-9} \approx 99.9999999$ percent under strict independence; the real value is lower because shared identity, DNS, Key Vault, or Front Door dependencies are not independent and can fail together.
>
> **Why:** Composite availability multiplies failure probabilities under independence, but correlated control-plane dependencies and shared configuration errors violate that assumption.

**Question 4 (architecture).** An internal API in VNet A must be consumed by a partner tenant in VNet B without exposing VNet A's IP ranges or opening public endpoints. Which Azure service pattern and Terraform resources implement this?

> [!success]- Show solution
> **Answer:** Use Azure Private Link Service in VNet A backed by an internal load balancer with a NAT subnet, and have the partner create a Private Endpoint with an approved connection in VNet B plus private DNS.
>
> **Why:** Private Link Service lets consumers connect through an approved private endpoint that maps to the load balancer's frontend without routing into the provider VNet or exposing public IPs.

**Question 5 (debugging).** After a successful Cosmos DB regional failover, the nightly Terraform pipeline starts and proposes to swap failover priorities back. What is the root cause and the correct sequence of actions?

> [!success]- Show solution
> **Answer:** Terraform still declares the old priority order and is diffing against live failover state; freeze applies during the incident, confirm the live configuration, update the declarative `geo_location` priorities in a reviewed post-incident change, and keep `ignore_changes` on failover fields until reconciliation completes.
>
> **Why:** The failover-drift trap occurs when Terraform and the failover mechanism both claim the same mutable fields; establishing an ownership boundary and reconciling intentionally prevents a second outage.

**Question 6 (scenario).** Describe the zero-downtime sequence to migrate an application database from public endpoint to private endpoint without a maintenance window.

> [!success]- Show solution
> **Answer:** Create the private endpoint or delegated subnet, Private DNS zone, VNet link, and records first; verify name resolution and connectivity from the application subnet; then disable public access and switch the database networking mode; finally validate traffic and remove temporary public allow rules.
>
> **Why:** The expand-and-contract principle requires the new private path to exist and be verified before removing the old path, so applications never lose connectivity during the transition.

**Question 7 (governance).** A team wants to replace manual DR runbooks with an automated pipeline that runs `terraform apply` in the secondary region on failure detection. What must be true before allowing this automation?

> [!success]- Show solution
> **Answer:** The pipeline must only manage secondary resources that are independent of live failover state, use protected state with locking and geo-redundant backend, avoid reconciling mutable failover priorities, include health gates and rollback, and be exercised in game days that verify RPO and RTO against targets.
>
> **Why:** Automated apply against a region whose data promotion happened outside Terraform can fight live failover state; automation is safe only after clear ownership separation, tested state access during primary-region failure, and measured recovery outcomes.

**Pass bar:** Score at least 6 of 7 with correct reasoning before moving to [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

[1] Mark Tinderholt. *Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure.* Packt Publishing, 2024.
[2] Robert Glenn. *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform.* O'Reilly Media, 2026.
[3] Yevgeniy Brikman. *Terraform: Up and Running: Writing Infrastructure as Code.* 3rd ed., O'Reilly Media, 2022.
[4] S. Gilbert and N. Lynch. *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services.* ACM SIGACT News 33(2), 51–59, 2002. https://doi.org/10.1145/564585.564601
[5] W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam. *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19
[6] S. Rose, O. Borchert, S. Mitchell, and S. Connelly. *Zero Trust Architecture (NIST SP 800-207).* National Institute of Standards and Technology, 2020. https://doi.org/10.6028/NIST.SP.800-207
[7] HashiCorp. *AzureRM Provider Documentation.* https://registry.terraform.io/providers/hashicorp/azurerm/latest
[8] HashiCorp. *Terraform Language Documentation.* https://developer.hashicorp.com/terraform/docs

**Next chapter:** Continue with [[DevOps/Terraform/06_Security_Testing_And_CI_CD/01_Secrets_Key_Vault_And_Ephemeral_Terraform|01 — Secrets, Key Vault, and ephemeral Terraform]].
