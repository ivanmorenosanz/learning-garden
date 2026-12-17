---
tags: [nutanix, learning, azure, nc2, hybrid-cloud]
created: 2026-11-18
updated: 2026-11-24
source:
  - Nutanix University — NC2A-Azure 6.6, Module 2 "Deploying and Configuring NC2 on Azure"
---

# Chapter 02 — Deploying & Configuring NC2 on Azure

> Up: [[Nutanix/NC2A/NC2A|Nutanix NC2A index]] · Prev: [[Nutanix/NC2A/01_Getting_Started|01 — Getting Started]] · Next: [[Nutanix/NC2A/03_Managing_and_Monitoring|03 — Managing & Monitoring]]

**In this chapter** we turn chapter 01's concepts into a running cluster. It's the longest journey in the track, and it runs in three acts: **plan** (what NC2 on Azure is, what it requires, and the six design areas you must decide before touching a console), **prepare both sides of the hybrid** (the on-prem Prism Central gets Flow networking; the Azure subscription gets allowlisted, an app registration, and a two-VNet landing zone), and **connect** (the Azure cloud account, the cluster itself, and finally the site-to-site VPN wiring that makes on-prem and cloud behave like one network). The Nutanix plumbing builds on the stack from [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]] and Flow theory from [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]]; the Azure side leans on the AZ-104 track's [[Microsoft/Azure/AZ-104/05_Networking/01_VNets_Subnets_And_IP|VNets and subnets]], [[Microsoft/Azure/AZ-104/05_Networking/04_VNet_Peering|VNet peering]] and [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|Azure RBAC]] notes.

---

## 2.1 How NC2 on Azure works — and what stays behind

Recall from [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]] what a Nutanix cluster is: hosts running the **AHV** hypervisor, each with its **Controller VM (CVM)**, all managed by Prism. NC2 on Azure places that *complete* HCI stack directly on an Azure **bare-metal instance** — the instance runs the CVM and AHV exactly like an on-prem node, and connects to the network through an Azure **Virtual Network (VNet)**. Clusters are created in *your* Azure account, with access to Azure services; the split of responsibilities matters:

- **Provisioning and cluster lifecycle** are driven by the **NC2 portal** (the cloud console you met in chapter 01).
- **Cluster management** happens through **Prism Central and Prism Element** — identical functionality to on-prem clusters.

Networking is the one place where NC2 is genuinely its own animal. AHV runs an **embedded distributed network controller** that integrates user VM networking with Azure networking: AHV assigns all user VM IPs to the bare-metal instance where the VMs are running. On top of that, NC2 on Azure uses **Flow Virtual Networking** to create an **overlay** — giving Nutanix administrators granular control over VM networks *while* those VMs still reach Microsoft Azure services. If overlay subnets, VPCs and Flow gateways feel familiar, that's because they are the same machinery you met in [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]]; this chapter is where it becomes the *only* way networking works, since Azure doesn't do VLANs.

Availability is handled by **Nutanix Disaster Recovery (DR)** — formerly **Leap** — protecting workloads by replicating them to a destination that is either another on-prem cluster or **another NC2 on Azure instance in a different availability zone**. That zone separation is what shields you when an AZ goes offline due to power, cooling, networking issues or scheduled maintenance.

> [!info] What an on-prem cluster has that an Azure cluster doesn't
> Several on-prem features simply **do not apply** to an NC2 cluster in Azure:
> - **No VLANs** — Azure doesn't support them. You never supply a VLAN ID when creating or updating a cluster network; the VLAN ID is replaced by the **subnet ID**, which uniquely identifies a given network.
> - **No cloud-infrastructure visibility** — you can't see ToR switches or similar, and there's no API support to discover cloud infrastructure components from a Nutanix cluster. Because the cluster sits in a single cloud network, the switch view is replaced by it, and all switch configuration options are disabled.
> - **Uplink configuration updates are disabled**, and the **Switch tab in the Hardware menu of Prism Element** is disabled too.

## 2.2 Requirements — the entry ticket

Before any setup, the course lists a hard set of prerequisites (and assumes you already know how to create Azure resources — app registrations, resource groups, VNets, NAT Gateways, VPN Gateways — plus general Azure networking; that knowledge is essential to operate any NC2 deployment on Azure):

- A **My Nutanix account** with access to the NC2 console.
- An **Azure account with an active subscription**.
- A **custom role** with the minimum permissions needed to access the Azure subscription.
- **Microsoft Entra ID** and permissions to create an **App Registration** — the app registration will use that custom role.
- **Networking tested and validated**, which means three things: connectivity between your on-prem cluster and Azure works; outbound internet access is configured in your Azure portal; and **IP forwarding is enabled for any network interface attached to a Flow Gateway VM**.
- Familiarity with the **supported regions and bare-metal instances** (what hardware exists, and where).

> [!warning] The easy-to-miss one
> Of the networking validations, **IP forwarding on Flow Gateway VM NICs** is the one people forget — it's part of the stated requirements, not an optional tuning step, and without it the Flow gateway can't do its job.

## 2.3 Planning the deployment — six design areas

Requirements are binary; design is where you actually make decisions. The course organizes the decision points into six areas — **Manageability, Security, Networking, Sizing, Data Protection, Configuration** — each with a checklist of parameters. These tables are worth internalizing as a planning method: they're the questions a real deployment asks you before the wizard ever opens.

**Manageability** — who owns and runs what:

| Design parameter | Remember to consider |
|---|---|
| My Nutanix | Is a free trial active, or a subscription? Have organizations been created? Have cloud accounts been created and attached to organizations? Have additional cluster administrators been added? |
| Prism Central | Required for NC2 on Azure — non-negotiable. |
| App registration | Has one been created? Has the **contributor role** been assigned? |
| Cluster use case | **General Purpose** (usable as a DR target or for general server virtualization) or **VDI** (decide: capacity-based or user-based)? |
| Azure region | Regulatory and data-sovereignty requirements; distance and latency relative to end users; availability of the desired bare-metal instances. |
| Azure keypair | Use an existing keypair or create a new one? |

**Security** — how the cluster is locked down and authenticated:

| Design parameter | Remember to consider |
|---|---|
| Data-at-Rest Encryption (DARE) | Will DARE be used, and are the required licenses available? Native or external key manager? An **external key manager must not reside on the encrypted cluster**. |
| Authentication | Is AD configured on-prem (then on-prem connectivity is required)? Will the Azure Entra ID service be used? Prism Central's IDP integration? Whatever you pick — plan for **role mapping** afterwards. |
| SSL certificates | Self-signed, or issued by a trusted CA? |
| Monitoring | Syslog? SNMP? |

**Networking** — the heart of the module, previewed here and built in §2.6–2.7:

| Design parameter | Remember to consider |
|---|---|
| VNet | Existing VNets (then get their **CIDR** ranges for setup) or new ones? For a new management VNet or Prism Central VNet: provision manually in Azure, or let the **NC2 console provision it automatically**. |
| Subnets | **All subnets and the cluster must reside in the same Availability Zone (AZ).** |
| On-prem connectivity | **ExpressRoute** → a dedicated physical WAN connection to Azure; **Azure VPN** → a point-to-point VPN tunnel between Azure and the on-premises firewall; **VNet peering** if another VNet in the Azure account already has connectivity to the on-prem environment. |
| Internet access | **Required to manage clusters from the NC2 console.** Via NAT gateway → NAT gateways are needed for **both** the management and Prism Central VNets. Via an on-prem firewall/gateway → on-prem connectivity must be configured first. |
| DNS | Azure DNS service? Azure customer-managed DNS resolvers (then peer to the networks containing them)? On-prem DNS infrastructure (then on-prem connectivity is needed first)? |

**Sizing** — and the cluster-shape rules that come back in the quiz:

| Design parameter | Remember to consider |
|---|---|
| Bare-metal instance type | **All nodes require the same instance type.** |
| Node count | Know the minimum/maximum for a production-supported cluster. **1-node clusters are not supported for production workloads and cannot be expanded beyond a single node. 2-node clusters cannot be created.** |

**Data protection**:

| Design parameter | Remember to consider |
|---|---|
| Nutanix DRaaS | If used for data protection, a **DRaaS subscription** is required. |
| Backup target | On-prem cluster as target (for Leap or a Protection Domain) → on-prem connectivity must be configured first. Azure cluster as target → the target cluster must reside in a **separate Availability Zone**. |
| Third-party backup | Must be **AHV-compatible** — options include **Veeam** and **HYCU**. |

**Configuration** — the knobs you'll set in the cluster wizard:

| Design parameter | Remember to consider |
|---|---|
| Cluster name | Naming conventions and IT policies for entity and asset names. |
| AOS version | LTS or STS? Does the selected version support the features the Azure cluster needs, or would a more recent version be more appropriate? |
| Cluster fault tolerance (CFT; formerly “redundancy factor”) | **Single-failure tolerance (course “RF2”) → minimum 3 nodes; double-failure tolerance (course “RF3”) → minimum 5 nodes.** |
| CVM RAM | The desired CVM RAM. |
| Deduplication | Only recommended for **full-clone VDI**. |
| Compression | Inline or post-process? |
| Erasure coding | If used, remember data must be **7 days write-cold**. |
| HA reservations | Enable? Will the **Flow Virtual Networking Gateway VM** be deployed in a High Availability (HA) configuration? |

> [!tip] Why this section matters later
> Every one of these parameters reappears as a wizard step or a prerequisite in §2.9 — the planning tables are effectively a script for the Create Cluster walkthrough. Answer them in order and deployment becomes selection, not improvisation.

## 2.4 Preparing the on-prem environment for NC2 connectivity

A hybrid cloud is two-sided, so before anything happens in Azure, the *on-prem* Prism Central needs Flow networking switched on and wired. Three tasks, all in Prism Central (the Flow concepts are the ones from [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]] — here they're the on-ramp for the hybrid link).

**Enable the Network Controller (formerly Advanced Networking).** The Network Controller is what unlocks Virtual Private Clouds, Overlay Subnets and the rest. In Prism Central, open the **Infrastructure** application from the Application Switcher, then **Prism Central Settings → Network Controller**. Two prerequisites must be in place before you click **Enable**: Prism Central must have access to `download.nutanix.com`, and **Microservices Infrastructure** must be configured. Once enabled, Prism Central shows deployment progress, and the page then reports the service status, health status, and the compatible clusters in your environment.

**Create an external subnet.** Subnets are created either on the **Subnets dashboard** or from the **VPC details view → Add Subnets**. To reach the dashboard: **Infrastructure → Network & Security → Subnets**, then **Create Subnet** — give it a name and pick a **Type** of **VLAN** or **Overlay** (the rest of the dialog adapts to the type). The course's example is a **VLAN subnet with IP address management enabled**, which needs exactly five things: a name, a type and cluster, the VLAN ID, **external connectivity for VPCs** enabled, and the **IP address pools**.

**Create a Virtual Private Cloud (VPC).** From **Infrastructure → Network & Security → Virtual Private Cloud**, click **Create VPC**, name it, then in the **External Connectivity** section click **Associate External Subnet** and pick the external subnet from the drop-down (this is what lets traffic leave the VPC). Optionally add **Externally Routable IP Addresses**, enter the **DNS server IP address**, and click **Create**.

## 2.5 Preparing Azure — allowlisting, resource providers, and the app registration

Now the Azure side, and the order here is strict: **nothing works until the subscription is allowlisted**, so that comes first.

**Allowlisting the subscription.** After your Azure account and subscription exist, you must **submit an Azure Support Case requesting the allowlisting of your NC2 subscription**. This is the critical, essential step that permits NC2 to use the resources in Azure — and it's an *Azure* case, not a Nutanix one (a favorite exam distinction). To validate it afterwards, open the **Resource providers** section of the **Settings** menu in Azure and confirm that **`Microsoft.Nutanix`** shows a status of **`Registered`**.

> [!warning] Do not jump the gun
> Do **not** perform any tasks in the NC2 console until the support case has been addressed and you have verified the allowlisting. Everything downstream — cloud account, cluster creation — depends on it.

**Register the resource providers.** An Azure **resource provider** is a set of REST operations that enable functionality for a specific Azure service — it defines which Azure resources you can deploy, with resource type names in the `{resource-provider}/{resource-type}` format. NC2 needs two providers registered: **`Microsoft.Network`** and **`Microsoft.Nutanix`**.

**Create the custom role, then the app registration.** To let NC2 provision and manage clusters in Azure, you create an **app registration** — but first you create a **custom role** carrying only the *minimum* privileges needed (the course shows an excerpt of its permissions as a sample), then create the app registration using this custom role. Two identity facts are worth remembering about app registrations in general:

- Registering an app establishes a trust relationship between your app and the **Microsoft identity platform** — and the trust is **unidirectional**: your app trusts the platform, not the other way around.
- Once created, the **application object cannot be moved between different tenants** (which is exactly why the quiz's "migrate NC2 resources between tenants" option is wrong).

![[02_3Zc-6lFMc4yB1k_m_IuC_js13rgkpkrd7.jpg]]
*A completed app registration — the Overview blade is where you harvest the Application ID and Directory ID.*

> [!example] The course demo, condensed
> In the Azure portal: open **Microsoft Entra ID** (hamburger menu, upper left) → **Users** under Manage → select the Azure user and, from the **Overview** tab, click the number next to **Group Member** to see its groups. Then search for **app registrations**, open the service, and click your application: this is where you gather the **Application ID** and **Directory ID** — the two values required to set up a cloud account in NC2. The **Applications & secrets** panel shows the password expiration of the secret — but note the **Secret value itself can only be obtained immediately after its creation**, so copy it when you make it.

Two limits and one verification command complete the picture:

> [!important] Credential facts for the exam
> - **Microsoft Azure limits client secrets to expire 2 years or less** after their creation date.
> - The **Secret value is only visible immediately after creation** — afterwards only its expiration is shown.
> - Verify allowlisting/providers from Cloud Shell: `Get-AzProviderFeature -ProviderNamespace microsoft.nutanix` (and `... microsoft.network`) — the **RegistrationState** must show **`Registered`**, which confirms the account has been allowed by Microsoft for bare-metal deployment.

## 2.6 The Azure landing zone — resource groups, VNets, subnets, peering

With identity sorted, you build the network fabric the cluster will land in. The theory behind all of this is in [[Microsoft/Azure/AZ-104/05_Networking/01_VNets_Subnets_And_IP|VNets and subnets]].

A **resource group** is Azure's container for related resources — it can hold everything for a solution or just the subset you want to manage as a group, and it also **stores metadata** for its resources (which is why compliance requirements may dictate that resource groups exist only in specific regions). The course's sample resource group gathers everything NC2 will touch: virtual networks, key pairs, gateways, network security groups, and so on.

> [!important] The VNet design (a literal quiz answer — memorize)
> NC2 on Azure requires **two Azure VNets**:
> - **`NTNX-Cluster-VNET`** — for the **AHV hosts and CVMs**.
> - **`NTNX-PC-FG-VNET`** — for **Prism Central and the Flow Virtual Networking Gateway VM**.
>
> You create them manually in Azure, or let the **NC2 console create them for you** as part of cluster deployment. A third network, **`NTNX-Transit-VNET`**, is **required for external connectivity** and acts as the **hub** between the Cluster VNet, the PC VNet, and the on-premises networks.

![[02_hZP6W63LGz_Kaqd__hbVUOqx1JHUlCYdw.png]]
*The preconfigured VNets: Cluster for AHV hosts and CVMs, PC-FG for Prism Central and the Flow Gateway VM, plus the Transit hub.*

Each VNet needs its own set of subnets — and their anatomy (what's NAT-ed, what's delegated) is where the Azure-specific mechanics live:

| VNet | Subnet | Purpose | NAT gateway? | Delegated? |
|---|---|---|---|---|
| Cluster VNet | **MGMT** | Management infrastructure (the AHV/CVM network) | ✅ assigned | ✅ `Microsoft.BareMetal/AzureHostedService` |
| PC-FG VNet | **PC** | Prism Central | ✅ assigned (**different** NAT gateway from MGMT's) | ✅ `Microsoft.BareMetal/AzureHostedService` |
| PC-FG VNet | **FG-Internal** | Private Flow gateway traffic | ❌ | ❌ |
| PC-FG VNet | **FG-External** | Public Flow gateway traffic | ❌ | ❌ |
| PC-FG VNet | BGP VM subnet | Only if **Flow Gateway HA** is used | — | — |
| Transit VNet | Gateway subnet | Lets the Virtual Network Gateway and Local Network Gateways communicate | — | — |

![[02_gdaZ4AnEl-nAHEnM_C4G013Tf8eZ_w6d5.png]]
*The subnets of the Prism Central VNet — PC, FG-Internal, FG-External (and BGP when HA is in play).*

The delegation detail is easy to skim past, so make it explicit: the `Microsoft.BareMetal/AzureHostedService` delegation is what **allows communication to the Azure bare-metal hardware**. Two structural rules fall out of this table:

> [!important] Two NAT/delegation rules
> - **Each VNet requires its own NAT Gateway** (the PC subnet's NAT gateway is a *different* one from the MGMT subnet's).
> - **Each VNet can only have a single delegated subnet.**

After creating the Cluster Management VNet and the Prism Central VNet, **the two VNets must be peered together** so that traffic between their subnets is routable — plain [[Microsoft/Azure/AZ-104/05_Networking/04_VNet_Peering|VNet peering]], with the Transit VNet peered to both and to on-prem. And one more non-negotiable:

> [!important] Custom DNS required
> **NC2 on Azure requires custom DNS servers** — they can be on-premises, within Azure, or public DNS servers. (This echoes the planning table: whichever you choose, it dictates what connectivity you need first.)

## 2.7 Gateways and the path back to on-prem

The last piece of Azure plumbing is the gateway tier, and the best way to see it is the course's tour of a working deployment. Search for **Virtual Network Gateways** in the portal and open the gateway: it was created in the **Gateway subnet** of the **Transit VNet** (the subnet whose whole job is letting the Virtual Network Gateway and Local Network Gateways communicate). Its **Overview** shows the essentials — the **Location** (region), the **SKU** (which varies depending on the kind of VPN established between the bare-metal instance and the local environment), the **Virtual network** (the Transit VNet), and the **Public IP address**, which is what the on-premises environment needs to establish the VPN tunnel into the cloud.

The mirror image is the **Local Network Gateway**, and its two fields are the ones to remember: the **IP address** — the external IP of the **on-premises router** the NC2 environment connects to — and the **Address Space(s)** — the networks **allowed** to communicate with the NC2 environment; **anything outside this address space is dropped**. Under **Connections**, the Status shows **`Connected`** along with the local network gateway the VPN is established with.

The planning table from §2.3 gave you the three ways to bridge on-prem and Azure; side by side they look like this:

| Connectivity option | What it takes |
|---|---|
| **ExpressRoute** | A dedicated **physical WAN connection** to Azure. |
| **Azure VPN** | A **point-to-point VPN tunnel** between Azure and the on-premises firewall. |
| **VNet peering** | Reuse: another VNet in the Azure account that **already has connectivity** to the on-prem environment. |

Notice how the choice cascades: internet access (required to manage clusters from the NC2 console) comes either from **NAT gateways in both VNets** or from the on-prem firewall — and the firewall route only exists after on-prem connectivity is configured. DNS is the same cascade: Azure DNS needs nothing extra, customer-managed resolvers need peering to their networks, on-prem DNS needs the on-prem link first.

## 2.8 Connecting the Azure cloud account to NC2

Both sides are now ready, so the next major step is **adding a cloud account** to your Azure organization — this is what gives the organization access to the resources it needs to create clusters. (Organizations themselves are chapter 01 territory; the course reuses **`edu-lab-org-azure`** here, and notes an organization can be created before *or* after the Azure account setup.)

One structural fact from the course demo is worth keeping: a cloud account configured at the **customer** entity is **inherited** by its organizations — the demo's pre-configured **`AZURE-Account`** sits on the default customer, and the **Training** organization simply inherits it. If needed, a different cloud account can be attached to a different organization. The credentials you supply when adding it are exactly the trio from §2.5: **Directory ID**, **Application ID**, and the **Secret Value** from the app registration.

Cloud accounts then have a lifecycle of their own, with three subtly different operations — the course is careful to distinguish them, and so should you be:

- **Deactivate** — NC2 console → **Organizations** tab → ellipsis on an organization with a cloud account attached → **Cloud accounts** → ellipsis next to the account → **Deactivate**. The change takes effect **immediately**, but it does **not** remove the account from NC2 or disassociate it from its organization or customer — it just switches it off.
- **Reactivate** — ellipsis of a deactivated account → **Activate**; the Active column updates and nothing else needs doing.
- **Reconnect** — a *different animal*: this re-establishes the connection **after a communication failure** between NC2 and the cloud account. Such a failure shows up as a status of **`U` (Unavailable)** instead of **`R` (Ready)**; once the underlying issue is resolved, an admin manually triggers it from the **Cloud Accounts** page → ellipsis → **Reconnect**, and the status returns to **`R`** if NC2 can now communicate again.

Two more account-management operations round this out:

- **Add regions** — Cloud Accounts page → ellipsis → **Add regions**: the pop-up lets you add **all supported regions at once** or pick specific ones, then **Save**.
- **Update configurations** — for updating the Azure credentials; the account must be connected to the Azure portal. Ellipsis → **Update** → on the **Configuration** tab enter the **Directory ID**, **Application ID** and **Secret Value** (the first two come from the **Overview** of your NC2 app registration in the Azure portal; if the client secret has expired, re-enter the credentials), then click **Verify Credentials**. Remember from §2.5 that **Azure limits client secrets to 2 years or less** — this update flow is how you ride over that limit.

> [!warning] Deactivation's precondition
> You **cannot deactivate a cloud account if its resources are being actively used** — any clusters using the account must be **terminated first**.

## 2.9 Creating the cluster from the NC2 console

Everything converges here. With prerequisites in place, the course demonstrates cluster creation **two ways**: first a cluster with *no* Azure resources pre-configured, letting NC2 create all the cloud resources the cluster will use; then a cluster on a cloud account where **everything is pre-configured** — networking (VNets, subnets, and so on), an existing key pair, **both NCI and AOS licenses** available, and Flow Networking. The wizard is the same either way; only the amount of picking differs.

> [!example] The Create Cluster walkthrough (General Purpose flavor)
> 1. **Enter the console** — `https://my.nutanix.com` → credentials → **Cloud Services** → **Launch** on the Nutanix Cloud Clusters (NC2) card. (Confirm the cloud account's reach: **Customers → default customer → Cloud accounts** shows the pre-configured **`AZURE-Account`** with permissions to provision Azure resources; **Organizations → Training → Cloud accounts** shows the organization inherited it.)
> 2. **Clusters → Create Cluster** — keep **General Purpose** (NC2 can also create clusters for deploying and managing **VDI**).
> 3. **General step** — Organization (`Training`), Cluster Name (`<your_initials>-azure-cluster`), Cloud Provider (**Azure**), Cloud Account (`AZURE-Account`), Region (**West US 2**). Under **Advanced Settings**, the lab ticks **Scheduled Cluster Termination** and schedules it for tomorrow at 11:59 PM — a lab-survival habit worth copying.
> 4. **Capacity step** — Number of Hosts **1**; Redundancy Factor **1** (**only recommended for non-production clusters**); Host type **AN36**. Initial clusters include only nodes of the **same instance type** — but you can expand later by adding nodes of **different instance types**, creating a **heterogeneous cluster**.
> 5. **Network step** — **Use an existing VNet** → select the **Cluster VNET** → select the **Management Subnet**.
> 6. **Software Configuration step** — License Option **AOS**; AOS Version **6.7**; Software Tier **Ultimate**.
> 7. **Prism Central step** — Prism Central Version **pc.2023.3**; the Resource Group section is configured automatically.
> 8. **Flow Networking step** — leave Desired Network bandwidth at the default **20 Gbps**; select your **Internal Subnet** and **External Subnet** entries; leave the **BGP subnet** blank; for **Flow Gateway VM Access through SSH** choose **Use an existing Key Pair**; for **Azure Route Server** choose **Use an Existing Hub vNET**, pick the Hub vNET, the correct **resource group**, and the correct **Resource Management** network.
> 9. **Summary step** — review, **Create**.

![[02_USpkCXZtPwUFxCIA_fuJbrtB046oCSGuc.png]]
*The Flow Networking step on a fully pre-configured account — subnets, key pair and hub VNet all become dropdown selections.*

> [!tip] Patience, then two IPs
> Deployment takes **approximately 4 hours**; monitor progress on the **Summary tab of the cluster details page**. Afterwards, the **Network tab** shows the **Prism Element IP (the Cluster Virtual IP)**, and its **Prism Central** sub-tab shows **VM IPs** — the Prism Central IP address of your NC2 instance. Write both down. From the **Summary tab** you can open Prism Element, update configuration or capacity, and terminate the cluster (some of these actions also live on the **Settings** tab).

## 2.10 Post-deployment — overlay network and the stretched subnet

The cluster now exists, but it's an island. Post-deployment configuration in Prism Central is what establishes connectivity between the NC2 cluster and the on-prem cluster. The on-prem half was done in §2.4 (Flow networking enabled, external network, overlay network, VPC created); the cloud half is a five-item checklist:

1. Create an **overlay network** (an overlay subnet inside a VPC).
2. Create a **subnet to stretch** between the clusters.
3. Create **site-to-site VPN gateways**.
4. Establish the **VPN connection**.
5. **Stretch the network** between the clusters.

Why overlays at all? Because a **VPC** is an independent, isolated IP address space — a logically isolated virtual network made of one or more subnets connected through a logical (virtual) router. IPs within a VPC must be unique, **but IPs may overlap across VPCs**; since VPCs are provisioned *on top of* another IP-based infrastructure (the network connecting the AHV nodes), they're called **overlay networks**. An **overlay network** in general is any virtualized network configured on top of an underlying virtual or physical network — a peer-to-peer network or a VPN are also examples, and a special-purpose multicast network can be built as an overlay inside an existing network. (All of this is AAPM 04's theory, applied verbatim — see [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]].)

> [!example] The overlay subnet the course builds
> From the NC2 **Prism Central → Subnets** (under Network & Security) → **Create Subnet**: Name **`NC2-Extend`**, Type **Overlay**, VPC **`transit-vpc`**, the NC2 cluster selected, the **Network IP Address/Prefix** and **Gateway IP** of the stretch network, an **IP pool** (Add IP Pool with Start/End addresses), and — under **Domain Settings** — the **Domain Name Servers**, then **Create**.

The *stretched* part is a **Layer 2 subnet extension** between on-prem local and remote clusters or sites. Terminology matters here: an **Availability Zone (AZ)** in this context is *one or more on-prem clusters or sites managed by one Prism Central instance* — so the **Local AZ** is the on-prem cluster under its Prism Central, and the **Remote AZ** is the cloud cluster in NC2 managed by *another* Prism Central. With L2 extension you can migrate a set of applications to the remote AZ **retaining their network bindings — IP address, MAC address, and default gateway** — because the VMs keep communicating over the **same broadcast domain**. That's the whole point: no re-architecting of the network topology, and therefore no downtime.

## 2.11 Site-to-site VPN gateways and connections — the last mile

The transport for that stretch is a pair of **network gateways**. A network gateway connects two networks together and can be used in **both VLAN and VPC networks** on AHV — you're extending the routing domain of one side to the other through a connection between two gateways, **one local and one remote**. The rule that governs them all:

> [!important] One service per gateway — forever
> A gateway pair may host **one** service — **VPN**, **VXLAN** or **BGP**. The same gateway **cannot host two services at the same time**, and **once created with one service it cannot be changed** — a gateway built with BGP service can never become a VPN gateway.

> [!example] The gateway pair the course builds (from the Connectivity board — Network & Security — in Prism Central)
> Two **local** gateways, one per side, mirror each other:
>
> | Field | On-prem-side local gateway | NC2-side local gateway |
> |---|---|---|
> | Name | `<your_initials>-on-prem` | `<your_initials>-NC2` |
> | Gateway Attachment | VPC | VPC |
> | VPC | `<your_initials>-VPC` | `transit-vpc` |
> | Cluster | `<your_cluster>` | `<NC2 cluster>` |
> | Floating IP | left blank | left blank |
> | Gateway Service | **VPN** | **VTEP** |
> | Routing / port | **eBGP**, ASN `645##` (`##` = cluster number — cluster 5 → `64505`) | **VxLAN (UDP) port `4789`** (default) |
>
> Then a **remote** gateway is created on the opposite side to represent the NC2 end: Name `<your_initials>-NC2`, Gateway Service **VPN**, **Public IP Address** = the **Service IP of the NC2 gateway** (write it down from the NC2 Prism Central), Vendor **Other**, Protocol **eBGP**, eBGP ASN = the NC2 local gateway's ASN.
>
> Finally the two **VPN connections**, one per side, mirrored:
>
> | Field | NC2 side (`NC2 to On-prem`) | On-prem side (`On-prem to NC2`) |
> |---|---|---|
> | IPSec Secret | `nutanix/4u` | `nutanix/4u` |
> | Local gateway | `<your_initials>-NC2`, VTI prefix `1.1.1.1/30` | `<your_initials>-On-prem`, VTI prefix `1.1.1.2/30` |
> | Connection Handshake | **initiator** (default) | **Receiver** |
> | Remote gateway | `<your_initials>-On-prem`, VTI prefix `1.1.1.2/30` | `<your_initials>-NC2`, VTI prefix `1.1.1.1/30` |

The waiting rules are part of the procedure, not courtesy: gateway creation **may take up to 20 minutes** (start the next step while it runs), **don't proceed until all local gateways show a status of `Up`**, and after both VPN connections are saved, **don't proceed until IPSec Status is `Connected` and EBGP Status is `Established`**. The proof it all worked: open the VPC → **Routes** tab and review the routes **learned dynamically from the VPN connection** — no static routes to maintain.

## Key takeaways

- **NC2 on Azure = the full HCI stack (CVM + AHV) on a bare-metal instance**: the NC2 portal drives provisioning and lifecycle, Prism Central/Element manage it, and Flow Virtual Networking provides the overlay because **Azure has no VLANs** (VLAN ID → subnet ID).
- **Order of operations**: Azure support case for **allowlisting** first (verify `Microsoft.Nutanix` = `Registered`) → register **`Microsoft.Network`** + **`Microsoft.Nutanix`** providers → **custom role**, then **app registration** with it → cloud account in NC2 using **Directory ID + Application ID + Secret Value**.
- **The landing zone**: **two VNets** — Cluster (AHV hosts + CVMs) and PC-FG (Prism Central + Flow Gateway VM) — plus a **Transit VNet** hub for external connectivity. **Each VNet needs its own NAT Gateway** and **can have only one delegated subnet** (`Microsoft.BareMetal/AzureHostedService`). **Custom DNS servers are required.**
- **Cluster shape rules**: all nodes same instance type; **1-node clusters aren't for production and can't be expanded; 2-node clusters can't be created**; RF 2 needs ≥ 3 nodes, RF 3 needs ≥ 5. Deployment takes **~4 hours**.
- **Cloud account lifecycle**: *deactivate* (immediate, non-destructive, impossible while clusters use the account), *reactivate*, and *reconnect* — the fix for a **communication failure** that flipped the status from **`R`** to **`U`**.
- **Hybrid connectivity** is a five-step chain: overlay subnet (in `transit-vpc`) → L2 stretch subnet → gateway pair → VPN connection → stretch. L2 extension preserves **IP, MAC and default gateway** across AZs.
- **Gateways host exactly one service** — VPN, VXLAN or BGP — **and it can never be changed**. The NC2 side uses **VTEP (VxLAN UDP `4789`)**, the on-prem side **VPN with eBGP** (ASN `645##`). Proceed only when gateways are **`Up`**, IPSec **`Connected`**, EBGP **`Established`** — routes are then learned **dynamically**.
- Secrets: **only visible at creation**, and Azure caps them at **2 years or less** — the Update Cloud Account flow re-enters credentials when one expires.

## Test yourself

1. **Which of the following is a requirement for NC2 on Azure?**
   - ✅ Entra ID and permissions to create an app registration.
   - ☐ IAM users with permissions to create a CloudFormation stack.
   - ☐ The correct vCPU quota in the bare-metal instance.
   - ☐ Nutanix Disaster Recovery configured on-prem.

   *The requirements list Microsoft Entra ID plus app-registration permissions — CloudFormation is AWS vocabulary, and neither vCPU quota nor on-prem DR is listed.*

2. **What steps must an administrator take to allowlist an NC2 subscription in Azure? Why is this necessary?**
   - ✅ The admin must submit an **Azure** support case and request allowlisting. This is necessary to allow NC2 to use the resources in Azure.
   - ☐ The admin must submit a **Nutanix** support case and request allowlisting.
   - ☐ The admin must create the required resource providers and register the NC2 with them.
   - ☐ The admin must create a custom user role for NC2.

   *Allowlisting is an Azure-side support case — the gate that lets NC2 use the subscription's resources; the custom role and resource providers are separate, later steps.*

3. **Why is an app registration needed for NC2 on Azure?**
   - ✅ To enable NC2 to provision and manage clusters.
   - ☐ To allow NC2 clusters to communicate with Nutanix Pulse.
   - ☐ To ensure that applications can be successfully deployed on or migrated to cloud clusters.
   - ☐ To allow NC2 resources to be migrated between different tenants as needed.

   *The app registration (with the custom role) is what authorizes NC2 to provision and manage clusters in the subscription — and the application object can't even move between tenants.*

4. **How many VNets does NC2 on Azure need? What are the VNets used for?**
   - ☐ One VNet, used for AHV hosts, CVMs, Prism Central, and the Flow Virtual Networking Gateway VM.
   - ✅ Two VNets — one for AHV hosts and CVMs; the other for Prism Central and the Flow Virtual Networking Gateway VM.
   - ☐ Three VNets — AHV hosts; CVMs; Prism Central + Flow Gateway.
   - ☐ Four VNets — AHV hosts; CVMs; Prism Central; Flow Gateway.

   *The two-VNet split: `NTNX-Cluster-VNET` for AHV hosts + CVMs, `NTNX-PC-FG-VNET` for Prism Central + the Flow Gateway VM (plus the transit VNet for external connectivity).*

5. **An administrator on a free trial deployed a single-node cluster and now cannot add two nodes to test a three-node cluster. What's wrong?**
   - ✅ 1-node clusters cannot be expanded.
   - ☐ Clusters with 2 or more nodes are only supported for production workloads.
   - ☐ A 3-node cluster cannot be created on a free trial of NC2.
   - ☐ The app registration has not been completed successfully.

   *The sizing rule is absolute: 1-node clusters cannot be expanded beyond a single node — the trial, the license and the app registration are all irrelevant.*

6. **An organization's cloud account connected successfully, but hours later the NC2 console shows a status of "U". What happened, and what should the administrator do?**
   - ✅ A communication failure has occurred between NC2 and Azure. The administrator needs to reconnect the cloud account.
   - ☐ A permissions failure — allowlist NC2 and repeat the app registration.
   - ☐ A networking issue — recreate and reconnect the Azure VNets.
   - ☐ A licensing violation — work with Nutanix Support.

   *`U` = Unavailable (vs `R` = Ready) after a communication failure; once the underlying issue is fixed, the fix is Cloud Accounts → ellipsis → **Reconnect**.*

---

Next chapter: [[Nutanix/NC2A/03_Managing_and_Monitoring|03 — Managing & Monitoring]], the day-2 operations.
