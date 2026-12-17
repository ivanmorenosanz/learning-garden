---
tags: [azure, az-104, glossary, reference]
created: 2026-10-21
updated: 2026-11-24
source:
  - Notes in this vault
---

# 04 — Glossary

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 7 — Practice|Practice]]

Plain-English definitions of the terms used across the course. Terms in **bold** are exam-critical.

## A

**ACR (Azure Container Registry)** — Private Docker registry in Azure. SKUs Basic/Standard/Premium; Premium adds geo-replication.

**ACI (Azure Container Instances)** — Run a container without a cluster. Billed per second; no built-in autoscale.

**Action group** — Reusable list of notifications/actions (email, SMS, webhook, runbook) attached to alert rules.

**Activity log** — Subscription-level record of control-plane operations (create/update/delete), retained 90 days.

**AD DS (Active Directory Domain Services)** — Traditional on-prem directory (LDAP/Kerberos/GPO). Different from Entra ID.

**Affinity / session persistence** — Keeping a client on the same backend. LB: 2-tuple client IP; App Gateway: cookie.

**Agent (Azure Monitor)** — Software on a VM that sends logs/metrics. Current: **AMA**; retired: MMA/Log Analytics agent.

**AKS (Azure Kubernetes Service)** — Managed Kubernetes; Microsoft runs the control plane.

**Alias record (Azure DNS)** — A/AAAA/CNAME that points to an Azure resource and follows IP changes; can be used at the apex.

**AMA (Azure Monitor Agent)** — Current agent for guest logs/metrics, configured by **DCR**.

**AMPLS (Azure Monitor Private Link Scope)** — Set of Azure Monitor resources reachable through one private endpoint; add workspaces/DCEs, then configure DNS/access mode.

**App registration** — Definition of an application in Entra ID (client ID, redirect URIs, permissions).

**App Service plan** — The compute SKU/region/OS behind App Service apps; the unit of scale and billing.

**ARM (Azure Resource Manager)** — Azure's control plane and declarative deployment engine.

**ASG (Application Security Group)** — Groups NICs by role so NSG rules can reference roles instead of IPs.

**ASR (Azure Site Recovery)** — Replication and orchestrated failover to a secondary region/site.

**Availability set** — Groups VMs across fault/update domains inside one datacentre; 99.95% SLA.

**Availability zone** — Physically separate datacentre group in a region; 99.99% for multi-zone designs.

**Azure Firewall** — Managed, stateful L3–L7 firewall in a dedicated subnet; FQDN filtering, threat intel, DNAT.

**Azure Policy** — Guardrails that define what resources may look like; can deny/audit/modify/deploy.

## B

**Bastion** — Managed jump host for RDP/SSH over TLS 443; requires `AzureBastionSubnet` (/26+).

**Bicep** — Declarative IaC language that compiles to ARM JSON.

**Blob** — Object storage for unstructured data; block, append and page blobs.

**Blob versioning** — Keeps every previous version of a blob on overwrite/delete.

**Budget** — Cost threshold with alerts; does not stop spending by itself.

**Backup vault** — Azure Backup vault for Blobs, managed disks, PostgreSQL, AKS and newer workloads; not VMs/Files.

**BYOIP / public IP prefix** — Reserved contiguous public IP range for allow-listing.

## C

**CIDR** — Notation for IP ranges (`10.0.0.0/16`). Azure reserves 5 addresses per subnet.

**Cloud Shell** — Browser terminal with Azure CLI/PowerShell and persistent `$HOME` storage.

**Compute Gallery** — Azure resource for versioned custom VM image definitions and replicated image versions.

**CMK (customer-managed key)** — Encryption key you own in Key Vault, used by a service via managed identity.

**Conditional Access** — Entra ID if-then policies (user, location, device, app, risk) — requires P1.

**Container** — Lightweight, isolated app process sharing the host kernel.

**Container Apps** — Serverless containers with revisions, scale-to-zero, KEDA rules, Dapr.

**Control plane** — Managing a resource (create/configure). Contrast **data plane** (using it).

**Custom role** — Azure RBAC role defined in JSON with Actions/NotActions/DataActions/AssignableScopes.

## D

**Data Box** — Physical appliance for large offline data transfers.

**Data plane** — Using a resource's data (read a blob, query a DB). Separate permissions from control plane.

**DCR (Data Collection Rule)** — Declarative config for AMA: what data to collect and where to send it.

**DCE (Data Collection Endpoint)** — Configuration/ingestion endpoints for AMA; required for Private Link and certain data sources.

**Deny assignment** — Explicit deny created by managed apps or deployment-stack deny settings; overrides allows.

**Deployment slot** — Live App Service instance (staging/production) used for zero-downtime swaps; Standard+.

**Deployment stack** — Manages a deployment's resources as a unit with deny settings.

**DINE (DeployIfNotExists)** — Policy effect that deploys a related resource; needs remediation + identity.

**DNS zone** — Container for DNS records; public or private.

**Domain (Entra)** — A verified DNS name in a tenant (e.g. `contoso.com`).

**Dynamic group** — Group membership from attribute rules; requires P1.

## E

**Egress** — Data leaving Azure; billed.

**Entra Connect** — Sync engine between on-prem AD and Entra ID.

**Entra Domain Services** — Managed domain services (LDAP/Kerberos/GPO) in Azure.

**Entra Kerberos** — Azure Files SMB authentication using Kerberos tickets issued by Entra ID; no domain controller required for cloud-only identities.

**Entra ID** — Microsoft's cloud identity provider (formerly Azure AD).

**Entra join** — Device joined directly to Entra ID (cloud-first).

**Ephemeral disk** — Local/temporary disk; data lost on deallocate/maintenance.

**Enhanced backup policy** — Azure VM policy subtype for Trusted Launch/newer disks, multiple daily backups and longer snapshot retention.

**ExpressRoute** — Private, dedicated connection from on-prem to Azure (not the internet).

## F

**Fault domain** — Group of hardware sharing power/network; availability sets spread across up to 3.

**File Sync** — Agent-based sync/caching of Azure Files on Windows Servers, with cloud tiering.

**Flow log** — Metadata record of allowed/denied network flows (NSG/VNet).

**Front Door** — Global L7 entry point: CDN, WAF, acceleration, failover.

## G

**General-purpose v2 (GPv2)** — Default storage account kind supporting Blob/Files/Queue/Table.

**Geo-redundant storage (GRS)** — 6 copies across a primary and paired region.

**Global peering** — VNet peering across regions.

**Guest user** — External B2B collaborator in a tenant.

## H

**Hub-and-spoke** — Network topology with a central hub (firewall/gateway) and peered spokes.

**Hybrid Azure AD join** — Domain-joined device also registered with Entra ID.

**Hybrid benefit** — Reuse Windows Server/SQL licences with Software Assurance in Azure.

## I

**IaC (Infrastructure as Code)** — Describing infrastructure in files (ARM/Bicep/Terraform).

**IMDS** — Instance Metadata Service at `169.254.169.254`; used by managed identities.

**Initiative** — A group of policy definitions assigned and tracked together.

**IP flow verify** — Network Watcher tool that tests a 5-tuple against NSGs.

## K

**Key Vault** — Secret/key/certificate store with RBAC and access policies.

**KQL (Kusto Query Language)** — Query language for Log Analytics/App Insights.

## L

**Latency** — Time for a packet/request to travel; region/zone choice matters.

**Load Balancer** — L4 TCP/UDP distribution (Standard SKU).

**Lock** — `CanNotDelete` or `ReadOnly`; inherited, applies even to Owners.

**Log Analytics workspace** — Store/query engine for Azure Monitor logs.

**LRS (Locally Redundant Storage)** — 3 copies in one datacentre.

## M

**Managed disk** — Azure-managed VM disk (vs unmanaged VHD in a storage account).

**Managed identity** — Secretless identity for an Azure resource (system- or user-assigned).

**Management group** — Container for subscriptions/policies/RBAC; max 6 levels deep.

**MARS agent** — Backup agent for on-prem Windows files/folders/system state; 3 backups/day.

**MABS** — Azure Backup Server (DPM-based) for central on-prem protection.

**Metrics** — Numeric time-series data; platform metrics retained 93 days.

**MFA** — Multi-factor authentication.

**MMA** — Microsoft Monitoring Agent (Log Analytics agent), retired Aug 2024.

## N

**NAT gateway** — Managed outbound SNAT for a subnet; predictable egress IP.

**Network Watcher** — Regional network diagnostic toolkit (IP flow verify, next hop, capture, flow logs).

**Connection Monitor** — Continuous Network Watcher connectivity/latency tests built from sources, endpoints, test configurations and test groups.

**NIC** — Network interface; holds private IPs and optional public IP.

**NSG** — Stateful L3/L4 packet filter on subnet/NIC; priority 100–4096, lower wins.

**NVA** — Network virtual appliance (firewall/router VM); requires IP forwarding + UDR.

## O

**Object replication** — Async blob replication between accounts; requires versioning + change feed.

**On-premises** — Your own datacentre.

**Outbound rule** — LB rule that controls SNAT for backend internet access.

## P

**PaaS** — Platform as a service (App Service, SQL DB); provider manages OS.

**Peering** — Private VNet-to-VNet connection; non-transitive, reciprocal.

**PIM** — Privileged Identity Management; just-in-time roles, requires P2.

**Policy assignment** — Applying a policy/initiative to a scope.

**Private endpoint** — Private IP in your VNet for a PaaS service via Private Link.

**Private Link** — Technology behind private endpoints; can also expose your own service.

**Private zone** — DNS zone resolvable only from linked VNets.

**Public IP** — Internet-routable IP; Standard SKU is static and closed by default.

## Q

**Quota** — Soft limit you can request an increase for (e.g. vCPUs per region).

## R

**RBAC** — Role-based access control: principal + role + scope.

**Recovery Services vault** — Backup vault for VMs, Files, SQL/HANA, MARS/MABS.

**Region** — Geographic Azure datacentre set.

**Region pair** — Paired regions in the same geography, used by GRS.

**Remediation task** — Applies Modify/DINE policy to existing resources.

**Resource group** — Lifecycle container for resources; cannot be nested.

**Resource ID** — Full ARM path to a resource.

**Resource lock** — See **lock**.

**Role definition** — Permissions (Actions/DataActions) of a role.

**Route table / UDR** — Custom routes associated with a subnet.

**RPO** — Recovery point objective: max acceptable data loss (time).

**RTO** — Recovery time objective: max acceptable downtime.

## S

**SAS** — Shared access signature: time-limited, permission-scoped URL token.

**Scale set (VMSS)** — Group of identical/mixed VMs managed and scaled together.

**Service endpoint** — Extends VNet identity to a PaaS service over the backbone; public IP remains.

**Service principal** — App identity in a tenant; what RBAC assigns to.

**Service tag** — Microsoft-maintained IP group (VirtualNetwork, Internet, Storage, Sql…).

**Site Recovery** — See **ASR**.

**SLA** — Service-level agreement (financial/availability guarantee).

**Soft delete** — Retain deleted blobs/files/backups for a recovery window.

**SSPR** — Self-service password reset.

**Storage account** — Globally unique namespace for Blob/Files/Queue/Table.

**Subnet** — Segment of a VNet; smallest /29.

**Subscription** — Billing + quota + isolation boundary.

**Symmetric routing** — Return traffic takes the same path; required for stateful firewalls.

## T

**Tag** — Key/value metadata; max 50/resource; no inheritance.

**Tenant** — Entra ID instance; identity boundary.

**Terraform** — Third-party IaC tool (not required for AZ-104, useful in practice).

**Traffic Manager** — DNS-based global load balancer (not a proxy).

**TXT record** — Text record; used for domain verification (`asuid`).

## U

**UDR** — User-defined route; overrides system routes on prefix tie.

**Update domain** — Group of VMs rebooted together during maintenance (up to 20).

**Update Manager** — Azure control-plane service for update assessment, scheduling and status across Azure/Arc machines.

## V

**Vault** — Backup container (Recovery Services or Backup vault).

**VNet** — Virtual network: private, regional address space.

**VNet integration (App Service)** — Outbound access from an app into a VNet.

**VM** — Virtual machine: IaaS compute with full OS control.

**VMSS** — Virtual Machine Scale Set.

**VPN Gateway** — Encrypted site-to-site/point-to-site connection over the internet.

## W

**WAF** — Web Application Firewall (OWASP rules) on App Gateway/Front Door.

**Webhook** — HTTP callback used by action groups/integrations.

**Wildcard certificate** — Covers `*.contoso.com`; App Service managed certs do not support wildcards.

## Z

**Zone-redundant** — Service replicates across availability zones automatically (ZRS, Standard LB, App Gateway v2).

**ZRS** — Zone-redundant storage: 3 copies across zones in one region.

---

## Quick "which one?" index

| If the question says… | Think… |
|---|---|
| "least privilege" | RBAC, data-plane role, scoped assignment |
| "must not be able to grant access" | Contributor, not Owner |
| "survive a datacentre failure" | Availability zones |
| "survive a region failure" | GRS/GZRS, ASR |
| "read from secondary" | RA-GRS/RA-GZRS |
| "on-premises access to PaaS" | Private endpoint |
| "no public IP" | Private endpoint, Bastion |
| "path-based routing" | Application Gateway |
| "TCP/UDP" | Load Balancer |
| "global HTTP" | Front Door |
| "DNS-based" | Traffic Manager |
| "FQDN filtering" | Azure Firewall |
| "just-in-time role" | PIM |
| "what changed" | Activity log |
| "guest OS logs" | AMA + DCR |
| "retain 7 years" | Archive/immutable, backup retention |
| "cheapest" | LRS, B-series, Basic/Standard tier, deallocate |
| "zero downtime deploy" | Deployment slots |
| "scale to zero" | Container Apps |
| "no cluster management" | Container Apps |
