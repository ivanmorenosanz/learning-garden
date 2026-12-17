---
tags: [az-104, exam-dump]
domain: "03_Compute"
topic: "Containers: ACR, ACI and AKS"
questions: 22
entries: 22
qnums: [13, 46, 53, 64, 104, 105, 116, 123, 124, 132, 135, 137, 139, 140, 143, 144, 146, 147, 148, 150, 151, 153]
created: 2026-10-25
updated: 2026-11-24
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Containers- ACR, ACI and AKS (1 of 2)

**22 questions** · Dump Q13–Q153 · Study tip: cover the answer, pick one, then check the reasoning.

> [!warning] Current-service caveat in this note: Q104 (ACI Windows VNet support has changed)

---

## Q013 - AKS custom VNet region

You have an Azure subscription that contains the resource groups shown in the following table.

![[3_49195ae0-b6eb-470f-b5d7-53502379c8f5.png]]

The subscription contains the virtual networks shown in the following table.

![[394_2487ba39-8cf3-4aa5-9af7-5ce522c58f6c.png]]

You plan to deploy the Azure Kubernetes Service (AKS) clusters shown in the following table.

![[393_46568cf9-b3b2-4d14-83a5-c9b8d3064dc6.png]]

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

![[388_0e88ee14-cd72-4dce-8391-96d87ce005de.png]]

**Statement 1: No.** When you deploy an AKS cluster into an existing (custom) VNet, the cluster must be in the **same region as the VNet**. AKS1 is in **West US** but VNet2 is in **Central US** — the deployment cannot target it.
**Statement 2: Yes.** AKS2 (RG2, West US) can use VNet1 (RG1, West US): the region matches, and an AKS cluster may use a VNet that lives in a **different resource group** (even a different subscription, with the cluster's managed identity granted network permissions). Subnet1 is 10.1.0.0/16 — ample space for 100 nodes with Azure CNI (≈100 node IPs + 100×30 pod IPs ≈ 3,100 of 65k+ addresses).
**Statement 3: Yes.** AKS3 (RG3, East US, Kubenet) matches VNet3's region (East US). Kubenet with a custom VNet is supported — the subnet needs a route table (UDRs) and NSG rules, which AKS configures. Subnet3 (10.3.0.0/24) only needs 50 node IPs under Kubenet because pod IPs are not taken from the subnet.

- https://learn.microsoft.com/en-us/azure/aks/concepts-network
- https://learn.microsoft.com/en-us/azure/aks/configure-kubenet

---

## Q046 - container images supported services

You have an Azure subscription that contains the container images shown in the following table.

![[423_4f61beb4-35eb-4cb0-aab7-7216f8384cdf.png]]

You plan to use the following services:
- Azure Container Instances
- Azure Container Apps
- Azure App Service

In which services can you run the images? To answer, select the options in the answer area.
NOTE: Each correct answer is worth one point.

![[402_e916e3a5-1136-4954-9a58-f0455a415a9e.png]]

Answer area — two drop-downs, each with five options (image is 719×378; the dump's regions mark all ten option rows: Image1's options at y≈90/112/134/156/178, Image2's at y≈248/270/292/314/336):

| Option (both drop-downs) | Image1 (Windows Server) | Image2 (Linux) |
|---|---|---|
| Azure Container Instances only | ❌ (y≈90) | ❌ (y≈248) |
| Azure Container Apps only | ❌ (y≈112) | ❌ (y≈270) |
| **Azure Container Instances and App Services only** | ✅ (y≈134) | ❌ (y≈292) |
| Azure Container Apps and App Services only | ❌ (y≈156) | ❌ (y≈314) |
| **Azure Container Instances, Azure Container Apps, and App Services** | ❌ (y≈178) | ✅ (y≈336) |

**Image1: Azure Container Instances and App Services only. Image2: Azure Container Instances, Azure Container Apps, and App Services.**
**Why:** **Azure Container Apps runs Linux containers only** — it cannot run the Windows Server image. **Azure Container Instances** supports both Linux and Windows Server containers (Windows Server 2019/2022 SKUs). **Azure App Service** supports both Linux containers (Web App for Containers) and Windows containers (on Windows container plans). The Linux image (Image2) is therefore runnable in all three services; the Windows Server image (Image1) is runnable only in ACI and App Service.

- **Image1 — "Azure Container Instances only" / "Azure Container Apps only" / "Azure Container Apps and App Services only":** each either omits a service that runs Windows containers (ACI, App Service) or includes Container Apps, which is Linux-only.
- **Image1 — "all three":** Azure Container Apps does not support Windows containers.
- **Image2 — every option ending in "only" or omitting a service:** Linux containers are supported by all three services, so any subset is incomplete.

- https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview
- https://learn.microsoft.com/en-us/azure/container-apps/environment
- https://learn.microsoft.com/en-us/azure/app-service/overview

---

## Q053 - container apps environment subnet

You have an Azure subscription that contains the virtual networks shown in the following table.

![[428_682ff47c-597a-4e42-8b30-6521b64ada89.png]]

The subnets have the IP address spaces shown in the following table.

![[20_4be65474-c0a7-4995-abfe-2220ef3d4324.png]]

You plan to create a container app named contapp1 in the East US Azure region.
You need to create a container app environment named con-env1 that meets the following requirements:
- Uses its own virtual network.
- Uses its own subnet.
- Is connected to the smallest possible subnet.

To which virtual networks can you connect con-env1, and which subnet mask should you use? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[404_d6d92afb-306b-414f-af29-5a5a6e6eacd3.png]]

Answer area — two drop-downs (image is 771×459; the dump's regions mark all option rows):

| Virtual network drop-down (y≈90–242) | Correct? |
|---|---|
| VNet1 only | ❌ |
| VNet2 only | ❌ |
| **VNet3 only** | ✅ (y≈134) |
| VNet1 or VNet2 only | ❌ |
| VNet2 or VNet3 only | ❌ |
| VNet1 or VNet3 only | ❌ |
| VNet1, VNet2, or VNet3 | ❌ |

| Subnet mask drop-down (y≈315–411) | Correct? |
|---|---|
| /16 | ❌ |
| **/23** | ✅ (y≈339) |
| /24 | ❌ |
| /26 | ❌ |
| /28 | ❌ |

**Virtual network: VNet3 only. Subnet mask: /23.**
**Why:** A Container Apps environment needs a **dedicated subnet** (used by only that environment) with at least **512 IP addresses — a /23 or larger** for the consumption-only environment; /23 is therefore the smallest usable mask in the offered options (a /27 applies only to workload-profiles environments and isn't listed). Only **VNet3** has free address space to carve a new dedicated /23: its 172.16.0.0/16 space is nearly empty (Subnet3 uses only 172.16.1.0/24, and e.g. 172.16.2.0/23 fits without overlap). **VNet1** (10.1.128.0/23) has only 10.1.129.0/24 free — no contiguous /23 fits; **VNet2** (192.168.0.0/16) is fully consumed by Subnet21 and Subnet22 (two /17s = the entire space).

- **VNet1 only / VNet1 or VNet3 / all three:** VNet1 cannot host a new /23 (only half of its /23 space is free).
- **VNet2 only / VNet2 or VNet3:** VNet2's address space is fully allocated by its two /17 subnets.
- **/16, /24, /26, /28:** a /24 gives only 256 IPs (below the 512-IP minimum), /26 and /28 are far too small, and /16 wastes address space (not "smallest possible").

- https://learn.microsoft.com/en-us/azure/container-apps/networking?tabs=azure-cli
- https://learn.microsoft.com/en-us/azure/container-apps/vnet-custom?tabs=bash&pivots=azure-portal

---

## Q064 - dns name label scope

You have an Azure subscription that contains a resource group named RG1 and a virtual network named VNet1.
You plan to create an Azure container instance named container1.
You need to be able to configure DNS name label scope reuse for container1.
What should you configure for container1?

- **A.** the private networking type
- **B.** the public networking type
- **C.** a new subnet on VNet1
- **D.** a confidential SKU

**B.** the public networking type
**Why:** DNS name label scope reuse (TenantReuse / SubscriptionReuse / ResourceGroupReuse) applies to the auto-generated FQDN of a container instance's **public IP** (e.g., `mycontainer.eastus.azurecontainer.io`). The label is released and made reusable based on the selected scope — a feature of **public** container groups only.

- **A.** Private networking (VNet deployment) doesn't expose a public FQDN, so there is no DNS name label to reuse.
- **C.** A new subnet in VNet1 relates to VNet-injected container groups, not to public FQDN label reuse.
- **D.** The confidential SKU concerns hardware-level (AMD SEV-SNP) confidential computing, not DNS labels.

- https://learn.microsoft.com/en-us/azure/container-instances/how-to-reuse-dns-names
- https://learn.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-portal

---

## Q104 - aci-private-networking-os

You have an Azure subscription.
You are creating a new Azure container instance that will have the following settings:
- Container name: cont1
- SKU: Standard
- OS type: Windows
- Networking type: Public
- Memory (GiB): 2.5
- Number of CPU cores: 2

You discover that the Private setting for Networking type is unavailable.
You need to ensure that cont1 can be configured to use private networking.
Which setting should you change?

- **A.** Memory (GiB)
- **B.** Networking type
- **C.** Number of CPU cores
- **D.** OS type
- **E.** SKU

**D.** OS type (change it from Windows to Linux)
> [!warning] Current-service update (24/11/2026)
> This is the **dump-era answer**. Microsoft Learn now states that ACI virtual-network deployment is generally available for **Linux and Windows containers** in most regions. For a current design, Windows OS type is no longer the blocker; verify region support, delegate the subnet, use /24 or larger, and configure NAT gateway egress. Keep **D** only when answering this older question as keyed.

**Why (exam-era):** Azure Container Instances supports virtual-network (private) deployment for **Linux** container groups only — the older portal explicitly stated that Private networking was "not yet available for Windows containers". Changing the OS type to Linux unlocked Private networking, after which the container group could be deployed into a subnet of a VNet. Memory, CPU count, SKU, and the networking type itself were not the blocking factor.

- **A.** Memory size has no effect on networking availability.
- **B.** The Networking type is what you *want* to change, but Private is greyed out — it cannot be selected until the OS restriction is removed.
- **C.** CPU core count doesn't influence the supported networking types.
- **E.** SKU affects capabilities such as Confidential computing/GPU, not Windows vs Linux networking support.

- [Deploy container instances into an Azure virtual network (Linux-only limitation)](https://learn.microsoft.com/azure/container-instances/container-instances-vnet)
- [Azure Container Instances documentation](https://learn.microsoft.com/azure/container-instances/)

---

## Q105 - acr-admin-user

You have an Azure subscription that contains an Azure container registry named ContReg1.
You enable the Admin user for ContReg1.
Which username can you use to sign in to ContReg1?

- **A.** root
- **B.** admin
- **C.** administrator
- **D.** ContReg1

**D.** ContReg1
**Why:** When the **Admin user** is enabled for a container registry, Azure generates a single account whose **username is the registry name itself** (here `ContReg1`, lowercase when used for `docker login`) and a generated password (two passwords, rotatable with `az acr credential renew`). You can retrieve them via `az acr credential show` or the portal's Access keys blade. Only this registry-scoped admin account exists — there is no "root"/"admin"/"administrator" account.

- **A.** `root` is not an ACR account; ACR admin credentials have no root user.
- **B.** `admin` is a generic guess; the admin account's username is the registry name, not the literal string "admin".
- **C.** `administrator` does not exist as an ACR principal.

- [Authenticate with an Azure container registry (admin account)](https://learn.microsoft.com/azure/container-registry/container-registry-authentication)
- [Get admin credentials (az acr credential show)](https://learn.microsoft.com/azure/container-registry/container-registry-authentication#admin-account)

---

## Q116 - acr-cli-commands

You have an Azure subscription that uses Azure Container Instances.
You have a computer that has Azure Command-Line Interface (CLI) and Docker installed.
You create a container image named image1.
You need to provision a new Azure container registry and add image1 to the registry.
Which command should you run for each requirement? To answer, select the options in the answer area.
NOTE: Each correct answer is worth one point.

**Provision a registry: `az acr create`; Add image1: `docker push`.**
**Why:** `az acr create` is the CLI command that provisions an Azure container registry resource. To add a locally built image to it, you tag the image with the registry's login server (`<registry>.azurecr.io/image1`) and run **`docker push`** — Docker is installed on the machine, and pushing requires a docker login to the registry. `az acr build` builds images *in* ACR from source (not needed here), `az container create` runs a container instance, and `docker pull` downloads images.

- **az acr build:** compiles and uploads an image from source in the cloud — it is not how you provision the registry, and it isn't required to push an existing local image.
- **az container create:** creates an Azure Container Instance from an image; it neither creates a registry nor uploads one.
- **docker create:** creates a local container from an image without pushing anything to a registry.
- **docker pull:** downloads (retrieves) an image — the opposite of adding image1 to the registry.

- [az acr create — Azure CLI reference](https://learn.microsoft.com/cli/azure/acr)
- [Push your first image to a private Docker container registry](https://learn.microsoft.com/azure/container-registry/container-registry-get-started-docker-cli)

---

## Q123 - acr-admin-user-container-pull

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure container registry named Registry1 that contains an image named image1.
You receive an error message when you attempt to deploy a container instance by using image1.
You need to be able to deploy a container instance by using image1.
Solution: You set Admin user to Enable for Registry1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** Azure Container Instances fails to pull a private registry image when it has no credentials to authenticate against the registry. Enabling the **Admin user** on Registry1 creates a single admin account (username plus two passwords) that can be supplied as **Image registry credentials** when deploying the container instance, allowing ACI to authenticate and pull image1. It is a supported (if not least-privilege) way to get the deployment working.

- **B.** Answering "No" ignores that the admin account is a valid authentication mechanism for ACI deployments — providing registry credentials (including admin credentials) resolves the pull/auth failure.

- [Deploy container instances that use a private Azure container registry](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-using-azure-container-registry)
- [Authenticate with an Azure container registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication)

---

## Q124 - acr-dedicated-data-endpoints-premium

You have an Azure container registry named contoso2023 as shown in the following exhibit.

![[68_b2b8e685-6ebd-4125-909b-a6825a6dadff.png]]

You need to enable contoso2023 to use a dedicated data endpoint.
Which two settings should you configure for contoso2023? To answer, select the appropriate settings in the answer area.
NOTE: Each correct answer is worth one point.

The answer area (below) is the registry's portal left menu — 19 selectable items. The dump's `correct_regions` rects map to these rows (single column, grouped by the **Settings** and **Services** headers):

| # | Menu item | Correct? |
|---|---|---|
| 1 | Overview | No |
| 2 | Activity log | No |
| 3 | Access control (IAM) | No |
| 4 | Tags | No |
| 5 | Quick start | No |
| 6 | Events | No |
| 7 | Access keys | No |
| 8 | Encryption | No |
| 9 | Identity | No |
| 10 | **Networking** | ✅ |
| 11 | Microsoft Defender for Cloud | No |
| 12 | **Properties** | ✅ |
| 13 | Locks | No |
| 14 | Repositories | No |
| 15 | Webhooks | No |
| 16 | Geo-replications | No |
| 17 | Tasks | No |
| 18 | Connected registries (Preview) | No |
| 19 | Cache | No |

![[69_d0b5da2b-d59f-42ca-a188-079f2f5ad8c0.png]]

**Networking** and **Properties**.
**Why:** The exhibit shows the registry is on the **Standard** pricing plan, and dedicated data endpoints are a **Premium-only** feature — so you must first change the SKU. Per Microsoft docs, you change the pricing plan in the portal via **Settings → Properties → Pricing plan → Change** (upgrade to Premium). You then enable the feature in **Settings → Networking → Public access → Use dedicated data endpoint**. Exactly these two menu items configure everything required.

- **Access keys / Identity / Access control (IAM):** these manage registry authentication, not data endpoints.
- **Encryption / Locks / Tags / Repositories / Webhooks / Tasks / Geo-replications / Connected registries / Cache / Quick start / Events / Activity log / Overview:** none of these blades contain the SKU (pricing plan) or the dedicated data endpoint toggle.

- [Dedicated data endpoints for Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-dedicated-data-endpoints)
- [Azure Container Registry SKU features and limits](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)

---

## Q132 - custom-security-attributes-statements

(AZ-104 case study — ADatum Corporation. Relevant environment:)

![[81_8aca3bbe-5c1d-41c4-ac5b-6fccd301c10e.png]]

| Name | Microsoft Entra role | Azure role |
|---|---|---|
| Admin1 | Global Administrator | *None* |
| Admin2 | Attribute Definition Administrator | *None* |
| Admin3 | Attribute Assignment Administrator | *None* |
| User1 | *None* | Reader for RG2 and RG3 |

The tenant contains the groups shown in the following table.

![[82_8f10718d-5fc6-4596-8e36-d370798dfe05.png]]

| Name | Type |
|---|---|
| Group1 | Security group |
| Group2 | Microsoft 365 group |

The adatum.com tenant has a custom security attribute named Attribute1.
You need to implement the planned change for Attribute1 ("Assign Attribute1 to supported adatum.com resources").
For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

3 statements × 2 radio cells (Yes/No). The dump's `correct_regions` rects map to columns (x≈302 = Yes, x≈376 = No) and rows (y≈98, 140, 179):

| Statement | Yes | No |
|---|:---:|:---:|
| Admin1 can assign Attribute1 to Group1. | | ✅ |
| Admin2 can assign Attribute1 to User1. | | ✅ |
| Admin3 can assign Attribute1 to Group2. | | ✅ |

**No, No, No.**
**Why:**
- **Statement 1 (No):** Custom security attributes are gated by dedicated roles; by default **Global Administrator has no permissions to read, define, or assign them**. Admin1 would need the Attribute Assignment Administrator role.
- **Statement 2 (No):** The **Attribute Definition Administrator** role defines attribute sets and attribute definitions but cannot **assign** attribute values — only the Attribute Assignment Administrator can.
- **Statement 3 (No):** Even with the correct role, custom security attributes can only be assigned to **users and enterprise applications (service principals)**. Groups — including Microsoft 365 groups like Group2 — are **not** supported objects for custom security attributes.

> ⚠️ Note: several answer keys circulating for this case study mark statement 3 as **Yes** ("Attribute Assignment Administrator can assign to M365 groups"). That contradicts the current official documentation, which explicitly limits custom security attributes to users and service principals.

- Marking any statement "Yes" would require the actor to hold the Attribute Assignment Administrator role **and** the target to be a supported object (user or service principal) — no statement satisfies both.

- [What are custom security attributes in Microsoft Entra ID? — supported objects](https://learn.microsoft.com/en-us/entra/fundamentals/custom-security-attributes-overview)
- [Assign custom security attributes to users — prerequisites and roles](https://learn.microsoft.com/en-us/entra/identity/users/users-custom-security-attributes)
- [Manage custom security attribute assignments (Microsoft Graph) — "supported for users and service principals only"](https://learn.microsoft.com/en-us/graph/custom-security-attributes-examples)

---

## Q135 - acr-geo-replication-upgrade-sku

You have an Azure subscription that contains a Standard SKU Azure container registry named ContReg1.
You need to ensure that ContReg1 supports geo-replication.
What should you do first for ContReg1?

- **A.** Enable Admin user.
- **B.** Add a scope map.
- **C.** Add an automation task.
- **D.** Create a cache rule.
- **E.** Upgrade the SKU.

**E.** Upgrade the SKU
**Why:** Geo-replication is a **Premium-only** feature of Azure Container Registry — the SKU feature table marks it N/A for Basic and Standard. Before you can configure geo-replications, you must first upgrade ContReg1's pricing plan to Premium (Settings → Properties → Pricing plan → Change), then configure the replicas.

- **A.** The admin user is a registry authentication option; it has nothing to do with replication.
- **B.** Scope maps are used for repository-scoped (token-based) permissions.
- **C.** Automation tasks (ACR Tasks) run image builds/patches — unrelated.
- **D.** Cache rules implement artifact cache (pull-through from another registry); they don't enable geo-replication.

- [Geo-replication in Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-geo-replication)
- [Azure Container Registry SKU features and limits](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)

---

## Q137 - container-max-additional-access-policies

(AZ-104 case study — ADatum Corporation. Relevant facts:) storage1 (StorageV2, West US, hierarchical namespace = Yes) contains container **cont1** and file share **share1**. Planned change: *"In storage1, create a new container named **cont2** that has: three stored access policies named Stored1, Stored2, and Stored3; and a legal hold for immutable blob storage."*

![[75_d1169b1f-6499-4833-917b-f1d38022dafd.png]]

You implement the planned changes for cont2.
What is the maximum number of additional access policies you can create for cont2? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

The answer area (below) has two dropdowns, each offering values **0–5**. The dump's `correct_regions` rects map to the two dropdown option lists:

| Dropdown | Options (rows) | Correct value |
|---|---|:---:|
| Stored access policies | 0, 1, 2, 3, 4, 5 | ✅ **2** |
| Immutable blob storage policies | 0, 1, 2, 3, 4, 5 | ✅ **0** |

![[89_389e4629-a3a5-4bf3-af0c-610d4f2473d0.png]]

**Stored access policies: 2 — Immutable blob storage policies: 0.**
**Why:** A blob container can have a maximum of **5 stored access policies**; cont2 already has Stored1–Stored3, so 2 more can be created. For immutable blob storage, a container supports **one** immutability policy at a time — a **legal hold** is already in place, and a legal hold and a time-based immutability policy cannot coexist on the same container, so **0** additional immutable blob storage policies can be created.

- Any value above **2** for stored access policies exceeds the 5-policy limit; below 2 under-counts the remaining capacity.
- Any value above **0** for immutable blob storage policies is impossible: the legal hold already occupies the container's single immutability-policy slot.

- [Grant limited access to Azure Storage data using shared access signatures (SAS) — stored access policies](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Store business-critical blob data with immutable storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-immutable-storage)

---

## Q139 - container-group-cpu-resource-limits

You have an Azure subscription that contains a container group named Group1. Group1 contains two Azure container instances as shown in the following table.

![[92_d5f5d5f4-d83b-4968-baee-7abd8676b881.png]]

| Name | Resource request | Resource limit |
|---|---|---|
| container1 | 2 CPUs | 2 CPUs |
| container2 | 3 CPUs | 4 CPUs |

You need to ensure that container2 can use CPU resources without negatively affecting container1.
What should you do?

- **A.** Increase the resource limit of container1 to three CPUs.
- **B.** Increase the resource limit of container2 to six CPUs.
- **C.** Remove the resource limit for both containers.
- **D.** Decrease the resource limit of container2 to two CPUs.

**C.** Remove the resource limit for both containers.
**Why:** Per Azure Container Instances behavior, **if you do not specify a resource limit, the container's maximum resource usage is equal to its resource request**. Removing the limits makes container1's maximum exactly 2 CPUs and container2's maximum exactly 3 CPUs (their guaranteed requests), so container2 can no longer burst to 4 CPUs and contend with container1 — the group's combined usage stays at the 5 CPUs allocated for the group.

- **A.** Raising container1's limit doesn't stop container2 from bursting to 4 CPUs and stealing capacity.
- **B.** Raising container2's limit to 6 CPUs worsens overcommitment (2 + 6 > the group's allocation).
- **D.** A limit must be greater than or equal to the resource request — container2 requests 3 CPUs, so a 2-CPU limit is invalid and would throttle container2 below its guarantee.

- [Container groups in Azure Container Instances — resource allocation](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-groups)
- [Azure Container Instances FAQ](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-faq)

---

## Q140 - container-autoscale-capable-services

You have an Azure subscription.
You plan to deploy a container.
You need to recommend which Azure services can scale the container automatically.
What should you recommend?

- **A.** Azure Container Apps only
- **B.** Azure Container Instances only
- **C.** Azure Container Apps or Azure App Service only
- **D.** Azure Container Instances or Azure App Service only
- **E.** Azure Container Apps, Azure Container Instances, or Azure App Service

**C.** Azure Container Apps or Azure App Service only
**Why:** Azure **Container Apps** scales automatically via KEDA rules (HTTP traffic, queue length, CPU/custom metrics, scale to zero), and Azure **App Service** (including containerized web apps) supports automatic scaling through autoscale rules. **Azure Container Instances has no built-in autoscaling** — it's a single container group service that you must manually redeploy/scale, so any option including ACI is wrong.

- **A.** Omits App Service, which can also autoscale.
- **B.** ACI does not autoscale at all.
- **D. / E.** Include Azure Container Instances, which cannot automatically scale containers.

- [Set scaling rules in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [Overview of autoscale in Microsoft Azure](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started)
- [Azure Container Instances overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview)

---

## Q143 - acr-tasks-private-endpoints-skus

You have an Azure subscription that has the Azure container registries shown in the following table.

![[93_e2817e26-3a37-4d4f-a8a6-ef97370fe54f.png]]

| Name | Service tier |
|---|---|
| ContReg1 | Premium |
| ContReg2 | Standard |
| ContReg3 | Basic |

You plan to use ACR Tasks and configure private endpoint connections.
Which container registries support ACR Tasks and private endpoints? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Two dropdowns, each with three options. The dump's `correct_regions` rects map to rows:

| Dropdown | Options (rows) | Correct value |
|---|---|:---:|
| ACR Tasks | ContReg1 only / ContReg1 and ContReg2 only / **ContReg1, ContReg2, and ContReg3** | ✅ row 3 |
| Private endpoints | **ContReg1 only** / ContReg1 and ContReg2 only / ContReg1, ContReg2, and ContReg3 | ✅ row 1 |

![[94_fc084c33-65cf-4603-b01f-e8213dd8efc4.png]]

**ACR Tasks: ContReg1, ContReg2, and ContReg3 — Private endpoints: ContReg1 only.**
**Why:** ACR Tasks (quick builds, multi-step tasks, scheduled tasks) run in Azure-provided compute and are available in **Basic, Standard, and Premium** tiers — the SKU-specific Premium feature is only *dedicated agent pools* for Tasks. Private endpoints/private link, by contrast, are **Premium-only** (the SKU table marks them N/A for Basic and Standard), so only the Premium registry ContReg1 supports private endpoint connections.

- Any ACR Tasks answer excluding a tier is wrong — Tasks are tier-agnostic.
- Any private endpoints answer including ContReg2 (Standard) or ContReg3 (Basic) is wrong — private link/private endpoints are Premium-only features.

- [ACR Tasks overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview)
- [Azure Container Registry SKU features and limits](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)
- [Connect privately to a registry using Azure Private Link](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-endpoints)

---

## Q144 - ade-kek-cmdlet-and-key

(AZ-104 case study — ADatum Corporation. Relevant facts:) Vault1 (Key Vault) contains the keys shown in the following table. Technical requirement: *"Whenever possible, use **Azure Disk Encryption** and a **key encryption key (KEK)** to encrypt the virtual machines."*

![[80_4b2c465f-7b60-4612-b2b2-aa14302acd07.png]]

| Name | Type | Description |
|---|---|---|
| Key1 | RSA | Has a key size of 4096 |
| Key2 | EC | Has Elliptic curve name set to P-256 |

You need to meet the technical requirements for the KEK.
Which PowerShell cmdlet and key should you use?

- **A.** Set-AzVMDiskEncryptionExtension and Key2.
- **B.** Set-AzDiskEncryptionKey and Key2.
- **C.** Set-AzDiskDiskEncryptionKey and Key1.
- **D.** Set-AzVMDiskEncryptionExtension and Key1.

**D.** Set-AzVMDiskEncryptionExtension and Key1.
**Why:** Azure Disk Encryption is enabled with the `Set-AzVMDiskEncryptionExtension` cmdlet, which accepts the KEK via `-KeyEncryptionKeyUrl` (wrapping the data-encryption key — the "KEK" pattern). The KEK must be an **RSA** key: EC keys (Key2, P-256) are not supported as an ADE key encryption key, so Key1 (RSA, 4096-bit) is the correct key.

- **A.** Key2 is an EC key — unsupported as an ADE KEK.
- **B.** `Set-AzDiskEncryptionKey` is not an Az PowerShell cmdlet for this task, and Key2 is EC.
- **C.** `Set-AzDiskDiskEncryptionKey` does not exist; the correct cmdlet is Set-AzVMDiskEncryptionExtension.

- [Create and configure a key vault for Azure Disk Encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-key-vault)
- [Set-AzVMDiskEncryptionExtension (Az.Compute)](https://learn.microsoft.com/en-us/powershell/module/az.compute/set-azvmdiskencryptionextension)

---

## Q146 - app-service-tls-certificate-from-vault

(AZ-104 case study — ADatum Corporation. Relevant facts:) The subscription contains an Azure App Service web app (WebApp1) and Key Vault **Vault1** with the certificates shown in the following table. Technical requirement: *"Use TLS for WebApp1."*

![[79_f96718e7-fdc9-4c67-a17c-08ac51be51a7.png]]

| Name | Content type | Key type | Key size |
|---|---|---|---|
| Cert1 | PKCS#12 | RSA | 2048 |
| Cert2 | PKCS#12 | RSA | 4096 |
| Cert3 | PEM | RSA | 2048 |
| Cert4 | PEM | RSA | 4096 |

You need to configure WebApp1 to meet the technical requirements.
Which certificate can you use from Vault1?

- **A.** Cert1 only
- **B.** Cert1 or Cert2 only
- **C.** Cert1 or Cert3 only
- **D.** Cert3 or Cert4 only
- **E.** Cert1, Cert2, Cert3, or Cert4

**B.** Cert1 or Cert2 only
**Why:** App Service imports custom (private) certificates from Key Vault only when the secret is a **PFX certificate** — i.e., **PKCS#12** content containing the certificate **and its private key**. Cert1 and Cert2 are PKCS#12 with RSA keys (both supported sizes), while PEM-format secrets (Cert3/Cert4) lack the PFX-with-private-key form App Service requires for TLS bindings.

- **A.** Unnecessarily excludes Cert2 — PKCS#12/RSA/4096 is perfectly valid.
- **C. / D.** Include Cert3 or Cert4 — PEM content can't be used for an App Service custom TLS binding.
- **E.** Includes the PEM certificates, which are unsupported.

- [Add a TLS/SSL certificate in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-certificate)
- [Secure a custom DNS name with a TLS/SSL binding in App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-bindings)

---

## Q147 - acrpull-role-deploy-container-instance

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure container registry named Registry1 that contains an image named image1.
You receive an error message when you attempt to deploy a container instance by using image1.
You need to be able to deploy a container instance by using image1.
Solution: You assign the AcrPull role to ACR-Tasks-Network for Registry1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** ACR-Tasks-Network is not the identity that performs the ACI deployment, so granting it the AcrPull role does not give the container instance deployment any credentials to pull image1. The deployment still fails to authenticate against Registry1, so the goal is not met. (Even the correct identity-based approach — a managed identity on the container group with AcrPull, or admin credentials — is not what this solution does.)

- **A.** A role assignment to an unrelated/network object cannot authorize the ACI deployment to pull the image.

- [Deploy container instances that use a private Azure container registry](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-using-azure-container-registry)
- [Authenticate with an Azure container registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-authentication)

---

## Q148 - directories-hns-and-file-shares

(AZ-104 case study — ADatum Corporation. Relevant facts:) storage1 = StorageV2, **hierarchical namespace = Yes** (container cont1, share share1); storage2 = StorageV2, **hierarchical namespace = No** (container cont2, share share2). Planned change: *"Whenever possible, use **directories** to organize storage account content."*

![[75_d1169b1f-6499-4833-917b-f1d38022dafd.png]]

You need to implement the planned changes for the storage account content.
Which containers and file shares can you use to organize the content?

- **A.** share1 only
- **B.** cont1 and share1 only
- **C.** share1 and share2 only
- **D.** cont1, share1, and share2 only
- **E.** cont1, cont2, share1, and share2

**D.** cont1, share1, and share2 only
**Why:** Directory semantics exist in three places here: (1) **blob containers with hierarchical namespace (ADLS Gen2)** — cont1 is in storage1, which has HNS enabled, so it supports real directories; (2) **Azure File shares**, which are SMB/POSIX shares and inherently support directories — share1 and share2. cont2 lives in storage2 without hierarchical namespace, where blob containers provide only a flat namespace with "/" in object names — not true directories, so cont2 is excluded.

- **A. / B. / C.** Each omits valid targets (cont1 via HNS, or share2, which supports directories as any file share does).
- **E.** Includes cont2 — without hierarchical namespace it cannot provide directory-based organization.

- [Introduction to Azure Data Lake Storage Gen2 — hierarchical namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction)
- [Azure Files introduction](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction)

---

## Q150 - azure-backup-frequency-blob-fileshare

(AZ-104 case study — ADatum Corporation. Relevant facts:) storage1 (StorageV2, HNS = Yes) holds container **cont1** and share **share1**... actually per the case-study table: storage1 = container cont1 + share share1; storage2 = cont2 + share2. Technical requirement: *"Use Azure Backup to back up **cont1** and **share1** as frequently as possible."*

![[75_d1169b1f-6499-4833-917b-f1d38022dafd.png]]

You need to configure Azure Backup to meet the technical requirements for cont1 and share1.
To what should you set the backup frequency for each resource? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Two dropdowns, each with five options. The dump's `correct_regions` rects map to rows:

| Dropdown | Options (rows) | Correct value |
|---|---|:---:|
| cont1 | Every hour / Every 4 hours / Every 6 hours / Every 12 hours / **Daily** | ✅ Daily (row 5) |
| share1 | Every hour / **Every 4 hours** / Every 6 hours / Every 12 hours / Daily | ✅ Every 4 hours (row 2) |

![[97_52eca0b9-e520-4b77-84a2-c377b104fe5b.png]]

**cont1: Daily — share1: Every 4 hours.**
**Why:** For blobs (cont1), Azure Backup's vaulted backup policy for Azure Blobs lets you choose a frequency **between daily and weekly** — the most frequent supported schedule is **once per day**. For Azure Files (share1), the Azure Backup support matrix permits **up to 6 scheduled backups per day** — i.e., every 4 hours — which is the most frequent option offered.

> Note: Azure product limits have evolved since this exam item was authored (the current support matrix documents up to 24 scheduled snapshots/day on the snapshot tier), but the doc-consistent answer intended at exam-authoring time — and the one supported by the blob backup policy docs ("daily or weekly") — is cont1: Daily, share1: Every 4 hours.

- Any value more frequent than **Daily** for cont1 (hourly / 4h / 6h / 12h) is not supported by the blob backup policy (vaulted backups are daily/weekly; operational backup is continuous, not a schedule).
- Any value less frequent than **Every 4 hours** for share1 (6h / 12h / daily) fails "as frequently as possible" given the 6-per-day scheduled backup limit for file shares.

- [Overview of Azure Blobs backup — vaulted backup schedule](https://learn.microsoft.com/en-us/azure/backup/blob-backup-overview)
- [Back up Azure Files with Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-files)
- [Support matrix for Azure Files backup](https://learn.microsoft.com/en-us/azure/backup/azure-file-share-support-matrix)

---

## Q151 - ade-encryptable-vms

(AZ-104 case study — ADatum Corporation. Relevant facts:) Technical requirement: *"Whenever possible, use **Azure Disk Encryption (ADE)** and a **key encryption key (KEK)** to encrypt the virtual machines."* VM table:

![[76_590fbce5-708f-4d4e-be65-fee7690bb441.png]]

| Name | Size | Operating system | Description |
|---|---|---|---|
| VM1 | A | Red Hat Enterprise Linux (RHEL) | Uses ephemeral OS disks |
| VM2 | D | Windows Server 2022 | Has a basic volume |
| VM3 | B | Red Hat Enterprise Linux (RHEL) | Uses a standard SSDs |
| VM4 | M | Windows Server 2022 | Uses Write Accelerator disks |
| VM5 | E | Windows Server 2022 | Has a dynamic volume |

You need to configure encryption for the virtual machines. The solution must meet the technical requirements.
Which virtual machines can you encrypt?

- **A.** VM1 and VM3
- **B.** VM4 and VM5
- **C.** VM2 and VM3
- **D.** VM2 and VM4

**C.** VM2 and VM3
**Why:** The documented ADE limitations exclude: **ephemeral OS disks** (VM1), **dynamic volumes** (VM5), and **M-series VMs with Write Accelerator disks** (VM4). VM2 (Windows Server 2022 with a basic volume) works with BitLocker-based ADE, and VM3 (RHEL on standard SSDs) works with DM-Crypt-based ADE — and both support using a KEK (RSA Key1 in Vault1).

- **A.** Includes VM1 — ephemeral OS disks cannot be encrypted with ADE.
- **B.** VM4 (Write Accelerator) and VM5 (dynamic volumes) are both documented ADE blockers.
- **D.** Includes VM4 — M-series VMs with Write Accelerator disks are explicitly unsupported by ADE.

- [Azure Disk Encryption scenarios on Windows VMs — unsupported scenarios](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-windows)
- [Azure Disk Encryption scenarios on Linux VMs — unsupported scenarios](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-linux)

---

## Q153 - acr-content-trust-signed-images

You have an Azure subscription.
You plan to create an Azure container registry named ContReg1.
You need to ensure that you can push and pull signed images for ContReg1.
What should you do for ContReg1?

- **A.** Enable encryption by using a customer-managed key.
- **B.** Create a connected registry.
- **C.** Add a token.
- **D.** Enable content trust.

**D.** Enable content trust.
**Why:** **Content trust** in Azure Container Registry implements Docker Content Trust/Notary: it enables pushing and pulling **image signing** data so that only signed images (tags) are trusted and can be verified by clients. Enabling content trust on the registry is exactly the requirement for handling signed images.

- **A.** Customer-managed keys encrypt registry storage at rest — unrelated to image signing.
- **B.** A connected registry mirrors content to on-prem/IoT environments; it does not provide signing.
- **C.** Tokens are for repository-scoped access permissions (pull/push rights), not image signing.

- [Content trust in Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-content-trust)
- [Azure Container Registry SKU features and limits](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)

---
