---
tags: [az-104, exam-dump]
domain: "03_Compute"
topic: "Containers: ACR, ACI and AKS"
questions: 22
entries: 22
qnums: [157, 158, 202, 221, 237, 257, 270, 272, 279, 286, 325, 346, 383, 384, 444, 445, 462, 469, 491, 561, 567, 595]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# Containers- ACR, ACI and AKS (2 of 2)

**22 questions** · Dump Q157–Q595 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q157 - acr-dedicated-endpoint-deploy-failure

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure container registry named Registry1 that contains an image named image1.
You receive an error message when you attempt to deploy a container instance by using image1.
You need to be able to deploy a container instance by using image1.
Solution: You select Use dedicated data endpoint for Registry1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** Dedicated data endpoints only change which URLs serve image-layer **downloads** (replacing `*.blob.core.windows.net` redirects with registry-specific `*.data.azurecr.io` endpoints) so client firewall rules can be scoped. The registry remains publicly reachable and the deployment failure is an authentication problem — enabling a dedicated data endpoint does not give the container instance any credentials, so the deployment still fails.

- **A.** A data-endpoint toggle solves a firewall-scoping concern, not the ACI pull-auth error in this scenario.

- [Dedicated data endpoints for Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-dedicated-data-endpoints)
- [Deploy container instances that use a private Azure container registry](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-using-azure-container-registry)

---

## Q158 - acr-private-endpoint-deploy-failure

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You have an Azure container registry named Registry1 that contains an image named image1.
You receive an error message when you attempt to deploy a container instance by using image1.
You need to be able to deploy a container instance by using image1.
Solution: You create a private endpoint connection for Registry1.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** The deployment error is an authentication failure against the registry, not a network-reachability problem — Registry1's public endpoint is still accessible, so adding a private endpoint connection doesn't change anything for the failing ACI deployment. (A private endpoint would even require the client to connect over the private path; by itself it supplies no pull credentials.)

- **A.** A private endpoint addresses network isolation, not the credential-less pull that is failing.

- [Connect privately to a registry using Azure Private Link](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-endpoints)
- [Deploy container instances that use a private Azure container registry](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-using-azure-container-registry)

---

## Q202 - aci-persistent-storage-azure-files

You have an Azure subscription that contains an Azure Storage account.

You plan to create an Azure container instance named container1 that will use a Docker image named Image1.

Image1 contains a Microsoft SQL Server instance that requires persistent storage.

You need to configure a storage service for Container1.

What should you use?

- **A.** Azure Files
- **B.** Azure Blob storage
- **C.** Azure Queue storage
- **D.** Azure Table storage

**A.** Azure Files

**Why:** Azure Container Instances supports mounting an **Azure Files share** as a volume in the container. A SQL Server instance needs a file-system volume whose data survives container restarts, and Azure Files is the only storage service that ACI can mount as a volume. The data in the share persists independently of the container lifecycle.

- **B.** Azure Blob storage — blob containers cannot be mounted as file-system volumes by ACI; blobs are accessed over HTTP/REST, not as a database volume.
- **C.** Azure Queue storage — a message-queuing service; it provides no persistent file storage for SQL Server data.
- **D.** Azure Table storage — a NoSQL key/attribute store; not mountable and not suitable for SQL Server data files.

- https://learn.microsoft.com/en-us/azure/container-instances/container-instances-mount-azure-files
- https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction

---

## Q221 - runbook-resize-vm

You have an Azure subscription that contains an Azure virtual machine named VM1. VM1 runs a financial reporting app named App1 that does not support multiple active instances.

At the end of each month, CPU usage for VM1 peaks when App1 runs.

You need to create a scheduled runbook to increase the processor performance of VM1 at the end of each month.

What task should you include in the runbook?

- **A.** Add the Azure Performance Diagnostics agent to VM1.
- **B.** Modify the VM size property of VM1.
- **C.** Add VM1 to a scale set.
- **D.** Increase the vCPU quota for the subscription.
- **E.** Add a Desired State Configuration (DSC) extension to VM1.

**B.** Modify the VM size property of VM1.

**Why:** To increase processor performance you must change the VM size (SKU) to one with more vCPUs, e.g. `Set-AzVM -VMSize` / `az vm resize`. A scheduled runbook can do exactly that at month-end and downsize afterwards. Because App1 does not support multiple active instances, scaling **out** (more instances) is not an option — scaling **up** (resizing) is the correct mechanism.

- **A.** Azure Performance Diagnostics agent — collects performance data for troubleshooting; it does not improve CPU performance.
- **C.** Add VM1 to a scale set — scale sets add/remove instances (scale out), which App1 doesn't support; it doesn't change per-VM CPU capacity.
- **D.** Increase the vCPU quota — a quota only caps how many vCPUs you may *deploy*; it doesn't change VM1's actual compute power.
- **E.** DSC extension — applies configuration state to the OS; it cannot change the VM's hardware size.

- https://learn.microsoft.com/en-us/azure/automation/automation-intro
- https://learn.microsoft.com/en-us/azure/virtual-machines/sizes

---

## Q237 - azure-file-sync-steps

You have an Azure subscription that contains the resources in the following table.

![[465_1eeac30c-a6d5-479d-b4c0-cbf88fc2fa64.png]]

| Name | Type |
|---|---|
| RG1 | Resource group |
| store1 | Azure Storage account |
| Sync1 | Azure File Sync |

Store1 contains a file share named data. Data contains 5,000 files.

You need to synchronize the files in the file share named data to an on-premises server named Server1.

Which three actions should you perform? Each correct answer presents part of the solution.

NOTE: Each correct selection is worth one point.

- **A.** Create a container instance
- **B.** Register Server1
- **C.** Install the Azure File Sync agent on Server1
- **D.** Download an automation script
- **E.** Create a sync group

**B, C, E.** Register Server1; install the Azure File Sync agent on Server1; create a sync group.

**Why:** Deploying Azure File Sync requires: (1) installing the **Azure File Sync agent** on Server1 (C) — the package that enables Windows Server to sync with the Azure file share (registration is part of this workflow); (2) **registering Server1** with the Storage Sync Service Sync1 (B), establishing the trust relationship between the server and the sync service; and (3) creating a **sync group** in Sync1 (E), then adding the cloud endpoint (the `data` file share in store1) and a **server endpoint** pointing to the local path on Server1. The existing Sync1 service and file share mean no other objects must be created.

- **A.** Create a container instance — Azure Container Instances has no role in Azure File Sync.
- **D.** Download an automation script — not part of the File Sync deployment (the agent installer drives registration; sync groups are created in the portal).

- https://learn.microsoft.com/en-us/azure/storage/files/storage-sync-files-deployment-guide
- https://learn.microsoft.com/en-us/azure/storage/files/

---

## Q257 - kubectl-install-cli

You have an Azure Kubernetes Service (AKS) cluster named AKS1 and a computer named Computer1 that runs Windows 10. Computer1 has the Azure CLI installed.
You need to install the kubectl client on Computer1.
Which command should you run? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[159_cd4036d3-93a0-485c-a9fa-cc40aad80850.png]]

The answer area forms the command: `[Box1] aks [Box2] Install-cli`

| Box 1 (command prefix) | Correct |
| --- | --- |
| **az** | ✅ |
| docker | ❌ |
| msiexec.exe | ❌ |
| Install-Module | ❌ |

| Box 2 (group) | Correct |
| --- | --- |
| **aks** | ✅ (pre-filled as the fixed middle token) |
| /package | ❌ |
| -name | ❌ |
| pull | ❌ |

**`az` + `aks` → az aks install-cli**
**Why:** The Azure CLI command **`az aks install-cli`** downloads and installs **kubectl** (and helm) locally. The command follows the standard Azure CLI structure `az <service> <action>`: the prefix is `az`, the service group is `aks`, and the action is `install-cli`.

- **Box 1 – "docker":** `docker` is the container engine CLI — it cannot install kubectl.
- **Box 1 – "msiexec.exe":** the Windows installer tool has no built-in kubectl package; kubectl is not distributed via an MSI.
- **Box 1 – "Install-Module":** PowerShell's package cmdlet installs PowerShell modules, not the kubectl binary.
- **Box 2 – "/package", "-name", "pull":** these tokens are not Azure CLI actions; `az aks install-cli` is the correct action that completes the command.

- https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough
- https://learn.microsoft.com/en-us/cli/azure/aks

---

## Q270 - acr-aks-image-push

You create the following resources in an Azure subscription:
- An Azure Container Registry instance named Registry1
- An Azure Kubernetes Service (AKS) cluster named Cluster1
You create a container image named App1 on your administrative workstation.
You need to deploy App1 to Cluster1.
What should you do first?

- **A.** Run the docker push command.
- **B.** Create an App Service plan.
- **C.** Run the az acr build command.
- **D.** Run the az aks create command.

**A. Run the docker push command.**
**Why:** AKS pulls images from a container registry, so App1 must first be **in Registry1**. Because the image already exists (built) on the workstation, the next step is to tag it for Registry1 and **push** it with `docker push` (after `az acr login`), or to configure the AKS cluster to pull from Registry1. Once the image is in ACR, it can be deployed to Cluster1 via a Kubernetes manifest/`kubectl apply`.

- **B.** An App Service plan hosts App Service web apps, not AKS workloads — irrelevant to deploying an image to a Kubernetes cluster.
- **C.** `az acr build` builds an image *from source/Dockerfile inside ACR* and pushes it — used when the image doesn't already exist locally; here App1 is already built, so `docker push` is the first step.
- **D.** Cluster1 already exists — running `az aks create` again would create a new cluster, not deploy the image.

- https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli
- https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough

---

## Q272 - aks-lb-public-ip

You deploy an Azure Kubernetes Service (AKS) cluster named Cluster1 that uses the IP addresses shown in the following table.

| IP address | Assigned to |
| --- | --- |
| 131.107.2.1 | Load balancer front end |
| 192.168.10.2 | Kubernetes DNS service |
| 172.17.7.1 | Docker bridge address |
| 10.0.10.11 | Kubernetes cluster node |

![[176_377c3b8c-0fb1-447a-be4f-e6617fd17304.png]]

You need to provide internet users with access to the applications that run in Cluster1.
Which IP address should you include in the DNS record for Cluster1?

- **A.** 131.107.2.1
- **B.** 10.0.10.11
- **C.** 172.17.7.1
- **D.** 192.168.10.2

**A. 131.107.2.1**
**Why:** Internet traffic to applications running in an AKS cluster enters through the **load balancer front end** — the public IP that fronts the cluster (services of type LoadBalancer publish their endpoints here). A DNS record exposing Cluster1's applications to internet users must point to this **public** address, 131.107.2.1. All the other addresses are private/internal (RFC 1918 or node-internal) and unreachable from the internet.

- **B. (10.0.10.11)** is a cluster node's private IP inside the VNet — not reachable from the internet.
- **C. (172.17.7.1)** is the Docker bridge address on a node — purely node-internal.
- **D. (192.168.10.2)** is the internal Kubernetes DNS service (kube-dns/CoreDNS) cluster IP — resolvable only within the cluster.

- https://learn.microsoft.com/en-us/azure/aks/concepts-network
- https://learn.microsoft.com/en-us/azure/aks/load-balancer-standard

---

## Q279 - storage-app-access

You have an Azure Storage account named storage1.
You have an Azure App Service app named App1 and an app named App2 that runs in an Azure container instance. Each app uses a managed identity.
You need to ensure that App1 and App2 can read blobs from storage1. The solution must meet the following requirements:
- Minimize the number of secrets used.
- Ensure that App2 can only read from storage1 for the next 30 days.
What should you configure in storage1 for each app? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[181_48dbc439-e803-4a78-8470-84755bb7cd1a.png]]

**App1:**

| Option | Correct |
| --- | --- |
| Access keys | ❌ |
| Advanced security | ❌ |
| **Access control (IAM)** | ✅ |
| Shared access signatures (SAS) | ❌ |

**App2:**

| Option | Correct |
| --- | --- |
| Access keys | ❌ |
| Advanced security | ❌ |
| Access control (IAM) | ❌ |
| **Shared access signatures (SAS)** | ✅ |

**App1: Access control (IAM). App2: Shared access signatures (SAS).**
**Why:** App1 can use its **managed identity** with **RBAC** — granting a role such as Storage Blob Data Reader to the identity in storage1's **Access control (IAM)** blade — which uses **zero secrets**. For App2, the RBAC path cannot satisfy the "only for the next 30 days" requirement (role assignments aren't time-boxed to 30 days and granting the container identity broad RBAC wouldn't enforce expiry); a **read-only, scoped SAS with a 30-day expiry** gives App2 temporary blob read access that **automatically expires after 30 days**, keeping secret count minimal.

- **App1 – "Access keys":** storage account keys grant full account control and must be embedded in the app — the opposite of minimizing secrets.
- **App1 – "Advanced security":** not a blade for granting app access (it relates to Defender for Storage threat-detection features).
- **App1 – "Shared access signatures (SAS)":** unnecessary for App1 — managed identity + IAM is the cleaner, secret-free path.
- **App2 – "Access keys":** grants unlimited, non-expiring full-account access; fails the 30-day restriction.
- **App2 – "Advanced security":** does not grant read access.
- **App2 – "Access control (IAM)":** RBAC role assignments cannot be constrained to exactly the next 30 days the way a SAS expiry can.

- https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview
- https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles
- https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity

---

## Q286 - aks-cluster-autoscaler-tools

You have an Azure Kubernetes Service (AKS) cluster named AKS1.
You need to configure cluster autoscaler for AKS1.
Which two tools should you use? Each correct answer presents a complete solution.

- **A.** the kubectl command
- **B.** the az aks command
- **C.** the Set-AzVm cmdlet
- **D.** the Azure portal
- **E.** the Set-AzAks cmdlet

**B and D.**
**Why:** The AKS **cluster autoscaler** is a managed feature of the cluster's node pools. You enable and configure it either with the Azure CLI — `az aks update --resource-group ... --name AKS1 --enable-cluster-autoscaler --min-count ... --max-count ...` (and `az aks nodepool update` for a specific pool, plus `az aks update --autoscaler-profile ...` for profile settings) — or in the **Azure portal** on the node pool's **Scale** settings (enable *Cluster autoscaler* and set min/max node counts). Both are complete, supported solutions for a managed AKS cluster.

- **A.** `kubectl` manages Kubernetes objects (e.g., the Horizontal Pod Autoscaler). The managed cluster autoscaler is an Azure platform feature — you do not deploy/configure it by applying manifests with kubectl on AKS.
- **C.** `Set-AzVm` configures a virtual machine, not an AKS cluster or its node pools.
- **E.** There is no `Set-AzAks` cmdlet — the Az PowerShell cmdlet is `Set-AzAksCluster` (and even that doesn't enable the cluster autoscaler in the way the scenario requires; `az aks` and the portal are the supported paths).

- https://learn.microsoft.com/en-us/azure/aks/cluster-autoscaler
- https://learn.microsoft.com/en-us/azure/aks/use-cluster-autoscaler
- https://learn.microsoft.com/en-us/powershell/module/az.aks/

---

## Q325 - aks-cni-pod-ip

You have an Azure subscription.
You plan to deploy an Azure Kubernetes Service (AKS) cluster to support an app named App1.
On-premises clients connect to App1 by using the IP address of the pod. For the AKS cluster, you need to choose a network type that will support App1.
What should you choose?

- **A.** kubenet
- **B.** Azure Container Networking Interface (CNI)
- **C.** Hybrid Connection endpoints
- **D.** Azure Private Link

**B.** Azure Container Networking Interface (CNI)
**Why:** With **Azure CNI**, every pod receives an IP address from the Azure virtual network's subnet — the pod IPs are real, routable Azure VNet addresses, so on-premises clients (connected over ExpressRoute/VPN) can reach a pod directly by its IP. With kubenet, pods get IPs from a logical pod CIDR that is only routable within the cluster unless you add custom routes; direct on-prem → pod access is not supported by design. Hybrid Connection and Private Link are not AKS network plug-in types.

- **A.** kubenet assigns pods private, non-VNet addresses from the pod CIDR (e.g., 10.244.0.0/16); on-premises clients cannot route to pod IPs without complex custom routing and it is not supported directly.
- **C.** Hybrid Connection is an Azure Relay feature for app-level outbound connections — not a pod-addressing network type for AKS.
- **D.** Azure Private Link provides private connectivity to PaaS services — irrelevant to exposing pod IPs to on-premises clients.

- [Network concepts for applications in Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/concepts-network)
- [Configure Azure CNI networking in Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/configure-azure-cni)

---

## Q346 - aks-pod-service-cidr

You deploy an Azure Kubernetes Service (AKS) cluster that has the network profile shown in the following exhibit.
*(Exhibit — network configuration: kubenet (Basic) networking; VNet/subnet 172.17.0.1/16; Kubernetes service CIDR 10.0.0.0/16; pod CIDR 10.244.0.0/16 — not included in this export)*
Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[262_04b4a39b-4b05-4dff-856a-ca8c935ca251.png]]
*(Answer area exhibit — two dropdowns, three choices each: 10.244.0.0/16, 10.0.0.0/16, 172.17.0.1/16)*

**Box 1 — Containers will be assigned an IP address in the [answer choice] subnet.**
| Choices | Correct |
|---|---|
| **10.244.0.0/16** | ✅ |
| 10.0.0.0/16 | |
| 172.17.0.1/16 | |

**Box 2 — Services in the AKS cluster will be assigned an IP address in the [answer choice] subnet.**
| Choices | Correct |
|---|---|
| 10.244.0.0/16 | |
| **10.0.0.0/16** | ✅ |
| 172.17.0.1/16 | |

**Box 1 = 10.244.0.0/16. Box 2 = 10.0.0.0/16.**
**Why:** With the **kubenet** (basic) network plug-in, pods receive IPs from the cluster's **pod CIDR** (default `10.244.0.0/16`), a logical address space routed by the kube-router via route tables — not from the VNet subnet. Kubernetes **Services** get virtual IPs from the **service CIDR** (`10.0.0.0/16` here), used to assign internal services (including the DNS service) an address. The VNet subnet (`172.17.0.1/16`) hosts only the **nodes'** NICs.

- [Configure kubenet networking in Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/configure-kubenet)
- [Network concepts for applications in AKS](https://learn.microsoft.com/en-us/azure/aks/concepts-network)

---

## Q383 - azcopy-cannot-deploy-yaml

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You deploy an Azure Kubernetes Service (AKS) cluster named AKS1.
You need to deploy a YAML file to AKS1.
**Solution:** From Azure CLI, you run azcopy.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** `azcopy` is a command-line utility for copying data to and from Azure Storage accounts (blobs, files) — it has nothing to do with Kubernetes. To deploy a YAML manifest (deployment definition) to an AKS cluster, you use `kubectl` — e.g., `az aks get-credentials` to fetch the kubeconfig, then `kubectl apply -f file.yaml`. The azcopy solution does not meet the goal.

- **A. (Yes)** Incorrect — azcopy transfers storage data; it cannot apply Kubernetes manifests.

- https://learn.microsoft.com/en-us/cli/azure/aks
- https://learn.microsoft.com/en-us/azure/aks/concepts-clusters-workloads

---

## Q384 - az-aks-no-yaml-deploy

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.
You deploy an Azure Kubernetes Service (AKS) cluster named AKS1.
You need to deploy a YAML file to AKS1.
**Solution:** From Azure Cloud Shell, you run az aks.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No

**Why:** The `az aks` CLI command group manages the *cluster lifecycle* (create, scale, upgrade, get-credentials, enable add-ons, etc.) — none of its commands deploys a YAML workload manifest. To apply a YAML file to AKS1 you need Kubernetes tooling: run `az aks install-cli` and `az aks get-credentials` (optionally from Cloud Shell) and then `kubectl apply -f <file.yaml>`. The solution does not meet the goal.

- **A. (Yes)** Incorrect — `az aks` never sends manifests to the cluster; Kubernetes objects are applied via `kubectl` (or the Kubernetes API), not via the AKS management CLI.

- https://learn.microsoft.com/en-us/cli/azure/aks
- https://learn.microsoft.com/en-us/azure/aks/concepts-clusters-workloads

---

## Q444 - aks-yaml-az-aks

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You deploy an Azure Kubernetes Service (AKS) cluster named AKS1.
You need to deploy a YAML file to AKS1.

Solution: From Azure CLI, you run `az aks`.
Does this meet the goal?

- **A.** Yes
- **B.** No

**B.** No
**Why:** `az aks` is just the AKS command **group** in Azure CLI (e.g., `az aks create`, `az aks get-credentials`) — it manages the cluster resource, not workloads. To deploy a YAML manifest you must install **kubectl**, download cluster credentials with `az aks get-credentials`, and then run `kubectl apply -f <file>.yaml`.

- **A.** Running the bare `az aks` command group cannot apply a YAML manifest to the cluster — kubectl is required for workload deployment.

- [Deploy an AKS cluster and applications with kubectl (AKS walkthrough)](https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)
- [az aks command reference](https://learn.microsoft.com/en-us/cli/azure/aks)

---

## Q445 - aks-yaml-kubectl

Note: This question is part of a series of questions that present the same scenario. Each question in the series contains a unique solution that might meet the stated goals. Some question sets might have more than one correct solution, while others might not have a correct solution.
After you answer a question in this section, you will NOT be able to return to it. As a result, these questions will not appear in the review screen.

You deploy an Azure Kubernetes Service (AKS) cluster named AKS1.
You need to deploy a YAML file to AKS1.

Solution: From Azure CLI, you run the kubectl client.
Does this meet the goal?

- **A.** Yes
- **B.** No

**A.** Yes
**Why:** kubectl is the standard Kubernetes client for applying manifests. Install kubectl (e.g., `az aks install-cli`), fetch cluster credentials with `az aks get-credentials --resource-group ... --name AKS1`, then run `kubectl apply -f <file>.yaml`. This is the normal, supported way to deploy YAML files to AKS1, so the solution meets the goal.

- **B.** kubectl is exactly the tool designed to deploy YAML manifests to Kubernetes; there is no requirement that the file be applied through the Azure CLI itself.

- [Deploy an AKS cluster and applications with kubectl (AKS walkthrough)](https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)
- [az aks get-credentials / install-cli](https://learn.microsoft.com/en-us/cli/azure/aks)

---

## Q462 - aks-pod-network-policy

You have an Azure subscription.
You are deploying an Azure Kubernetes Service (AKS) cluster that will contain multiple pods. The pods will use kubenet networking.
You need to restrict network traffic between the pods.
What should you configure on the AKS cluster?

- **A.** the Azure network policy
- **B.** the Calico network policy
- **C.** pod security policies
- **D.** an application security group

**B.** the Calico network policy
**Why:** Controlling pod-to-pod traffic requires a Kubernetes **network policy** engine. With **kubenet**, only the **Calico** engine is supported — the Azure (NPM) network policy engine requires the Azure CNI plugin. Calico provides pod-level ingress/egress filtering on both kubenet and Azure CNI clusters.

- **A.** The Azure network policy engine is only supported on Azure CNI clusters, not kubenet.
- **C.** Pod security policies govern pod *specifications* (security contexts, privileges), not network traffic between pods — and PSP has been removed from Kubernetes.
- **D.** Application security groups work with NSG rules on NICs — they cannot filter pod-level (kubenet pod CIDR) traffic.

- [Secure traffic between pods using network policies in AKS](https://learn.microsoft.com/en-us/azure/aks/use-network-policies)
- [AKS network concepts (kubenet vs Azure CNI)](https://learn.microsoft.com/en-us/azure/aks/concepts-network)

---

## Q469 - aci-template-restart-policy

You plan to deploy an Azure container instance by using the following Azure Resource Manager template.

The template defines a **Microsoft.ContainerInstance/containerGroups** deployment named "webprod" in **westus** with:
- Container: "webprod", image **microsoft/iis:nanoserver**, TCP port **80**
- **restartPolicy: "OnFailure"**
- **ipAddresses**: type **Public**, port 80 TCP, ip = `[parameters('IPAddress')]`
- **osType: "Windows"**

![[312_1cc23301-adbc-47a9-aa79-890041760dfc.png]]

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the template.
NOTE: Each correct selection is worth one point.

![[313_f2b35330-26f4-4466-95c8-fed5e7680631.png]]

The answer area contains two drop-downs (the exhibit's regions mark the option rows under each drop-down):

**Box 1 — "Internet users [answer choice]."**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **can connect to the container from any device** | ✅ |
| 2 | cannot connect to the container | |
| 3 | can only connect to the container from devices that run Windows | |

**Box 2 — "If Internet Information Services (IIS) in the container fail, [answer choice]."**

| # | Option | Correct? |
|---|--------|----------|
| 1 | **the container will restart automatically** | ✅ |
| 2 | the container will only restart manually | |
| 3 | the container must be redeployed | |

**Box 1: can connect to the container from any device. Box 2: the container will restart automatically.**
**Why:**
- **Box 1: Yes (connect from any device)** — The template exposes the container group's port 80 on a **public IP**, so anyone on the internet can reach the IIS web server over HTTP using any device/OS/browser. `osType: "Windows"` describes the *container's* operating system, not the client's.
- **Box 2: Yes (restart automatically)** — `restartPolicy: "OnFailure"` tells Azure Container Instances to **restart the container automatically when the main process fails**. In the microsoft/iis image, IIS is the monitored main process (ServiceMonitor), so an IIS failure terminates the process and the container group restarts it automatically.

- **Box 1: cannot connect** — a public IP with port 80 is explicitly configured in `ipAddress`.
- **Box 1: only from Windows devices** — HTTP clients are OS-agnostic; osType refers to the image, not the client.
- **Box 2: only restart manually** — that matches `restartPolicy: "Never"`, not OnFailure.
- **Box 2: must be redeployed** — ACI handles restarts of the container group itself; no redeployment is needed for a failed main process under OnFailure.

- [Azure Container Instances restart policy](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-restart-policy)
- [Azure Container Instances overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview)

---

## Q491 - aks-azure-ad-oauth-endpoint

You have an Azure subscription that contains an Azure Active Directory (Azure AD) tenant named contoso.com and an Azure Kubernetes Service (AKS) cluster named AKS1.

An administrator reports that she is unable to grant access to AKS1 to the users in contoso.com.

You need to ensure that access to AKS1 can be granted to the contoso.com users.

What should you do first?

- **A.** From contoso.com, modify the Organization relationships settings.
- **B.** From contoso.com, create an OAuth 2.0 authorization endpoint.
- **C.** Recreate AKS1.
- **D.** From AKS1, create a namespace.

**B.** From contoso.com, create an OAuth 2.0 authorization endpoint.

**Why:** This is a legacy-era dump question: AKS authenticates Azure AD users through **OpenID Connect, an identity layer built on top of the OAuth 2.0 protocol**, using the tenant's authorization endpoints (in the classic AKS/Azure AD flow, the cluster's server and client apps are registered in Azure AD, creating those OAuth 2.0 endpoints). Enabling that authentication plumbing in contoso.com is the prerequisite "first step" before users can be granted access to AKS1 — RBAC roles or namespaces inside the cluster only become usable once Azure AD authentication works.

- **A.** Organization relationships are an Exchange Online/Microsoft 365 sharing concept — unrelated to Kubernetes authentication.
- **C.** Recreating the cluster is unnecessary; the identity integration is configured on the tenant/AKS side and the question asks what to do *first*.
- **D.** Namespaces scope Kubernetes RBAC roles *after* Azure AD authentication is in place; creating one doesn't solve the inability to grant access.

- [Access and identity options for Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/concepts-identity)
- [Use Azure AD (managed) integration in AKS](https://learn.microsoft.com/en-us/azure/aks/managed-aad)

---

## Q561 - aks-windows-containers-acr-integration

You are creating an Azure Kubernetes Services (AKS) cluster as shown in the following exhibit.

![[355_6f97dcf4-9a63-4c93-ad09-3c60f0625b79.png]]

Exhibit facts: Region West Europe · Kubernetes version **1.20.9** · Node pools **1** · Virtual nodes **Disabled** · Authentication method **Service principal** · AKS-managed Azure AD **Disabled** · **Network configuration: Kubenet** · Private cluster Disabled · Authorized IP ranges Disabled.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

Answer area (two drop-downs):

![[559_cbe0381e-9fe5-497f-b83f-5d184ca612dc.png]]

**Box 1** — *To ensure that you can create Windows containers in AKS1, you must [answer choice].*

| Option | Correct |
|---|---|
| enable virtual nodes | |
| increase the number of node pools | |
| modify the Kubernetes version setting | |
| **modify the Network configuration setting** | ✅ |

**Box 2** — *To ensure that you can integrate AKS1 with an Azure container registry, you must modify the [answer choice] setting.*

| Option | Correct |
|---|---|
| **AKS-managed Azure Active Directory Authentication method** | ✅ |
| Authorized IP ranges | |
| Kubernetes version | |
| Network configuration | |

The dump's hotspot regions mark the answer cells for both drop-downs (Box 1: 4 cells, Box 2: 5 cells) but do not encode the selection; the selections above follow the exhibit facts and the community-verified answer.

**Box 1: modify the Network configuration setting.**
**Why:** The exhibit shows the network configuration is **Kubenet**. Windows Server node pools in AKS are only supported with the **Azure CNI** network plugin, so the network configuration must be changed (to Azure CNI) before a Windows node pool can be added and Windows containers run. Virtual nodes and node-pool count do not unlock Windows containers, and Kubernetes 1.20.9 is not the blocker.

**Box 2: AKS-managed Azure Active Directory Authentication method.**
**Why:** ACR-to-AKS integration (`az aks update --attach-acr`) grants the **AcrPull** role to the **AKS kubelet managed identity** — the AKS-managed identity authentication path. The exhibit shows the cluster was created with **Authentication method: Service principal**, so the authentication method setting must be modified for the automatic ACR integration to work. Authorized IP ranges (API-server ingress), the Kubernetes version, and the network plugin do not control image pulls from ACR.

Box 1:
- **enable virtual nodes** — virtual nodes (Azure Container Instances) scale out *Linux* pods; they do not add Windows node-pool support.
- **increase the number of node pools** — additional Linux node pools still cannot run Windows containers.
- **modify the Kubernetes version setting** — Windows node pools are gated by the network plugin, not the cluster version.

Box 2:
- **Authorized IP ranges** — restricts who can reach the Kubernetes API server; irrelevant to pulling images from ACR.
- **Kubernetes version** — image pull/ACR attach does not depend on the cluster version.
- **Network configuration** — Kubenet vs. Azure CNI affects pod networking, not outbound registry access.

- https://learn.microsoft.com/en-us/azure/aks/concepts-network
- https://learn.microsoft.com/en-us/azure/aks/use-windows
- https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration

---

## Q567 - aks-nodepool-upgrade-max-surge

You have an Azure subscription that contains an Azure Kubernetes Service (AKS) cluster named Cluster1. Cluster1 hosts a node pool named Pool1 that has four nodes. You need to perform a coordinated upgrade of Cluster1. The solution must meet the following requirements:
- Deploy two new nodes to perform the upgrade.
- Minimize costs.
How should you complete the command? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

Answer area (the command with two drop-downs):

![[562_37a61c86-2ffe-4891-97ab-0a611ba71fc8.png]]

`az aks nodepool [Box 1] -n pool1 -g RG1 --cluster-name cluster1 [Box 2]`

**Box 1** (subcommand)

| Option | Correct |
|---|---|
| add | |
| get-updates | |
| scale | |
| **upgrade** | ✅ |

**Box 2** (parameter)

| Option | Correct |
|---|---|
| --max-count 2 | |
| --max-pods 2 | |
| **--max-surge 2** | ✅ |
| --node-count 2 | |

The dump's hotspot regions mark the option cells of both drop-downs but do not encode the selections.

**Box 1: upgrade.** A *coordinated* upgrade of an AKS node pool is a **surge upgrade**, performed with `az aks nodepool upgrade`. It cordon-drains and upgrades existing nodes while new (surge) nodes absorb the workload.
**Box 2: --max-surge 2.** `--max-surge 2` spins up **two additional nodes** during the upgrade (so the pool temporarily has 6 nodes: 4 original + 2 surge) and the surge nodes are removed afterwards — exactly "deploy two new nodes to perform the upgrade" while **minimizing cost** (the extra capacity is temporary).

Box 1:
- **add** — creates a *new* node pool, not an upgrade of Pool1.
- **get-updates** — lists pending updates; it doesn't perform an upgrade.
- **scale** — changes the node count permanently (more cost) and doesn't upgrade nodes.

Box 2:
- **--max-count 2** — autoscaler maximum node count; not an upgrade parameter and would leave a bigger pool (higher cost).
- **--max-pods 2** — sets the maximum pods per node; unrelated to upgrading.
- **--node-count 2** — would *set* the pool to 2 nodes (a scale operation), shrinking it instead of adding two surge nodes.

- https://learn.microsoft.com/en-us/azure/aks/upgrade-cluster
- https://learn.microsoft.com/en-us/azure/aks/concepts-cluster-upgrades

---

## Q595 - container-group-linux-only

You have an Azure subscription.
You plan to deploy the Azure container instances shown in the following table.

![[379_47ba8beb-d336-45da-a898-6caaaf5dbe9d.png]]

| Name | Operating system |
|---|---|
| Instance1 | Nano Server installation of Windows Server 2019 |
| Instance2 | Server Core installation of Windows Server 2019 |
| Instance3 | Linux |
| Instance4 | Linux |

Which instances can you deploy to a container group?

- **A.** Instance1 only
- **B.** Instance2 only
- **C.** Instance1 and Instance2 only
- **D.** Instance3 and Instance4 only

**D. Instance3 and Instance4 only**
**Why:** A container group (the ACI equivalent of a Kubernetes pod) schedules its containers on the same host, and **multi-container groups currently support only Linux containers** — for Windows containers, Azure Container Instances supports deployment of only a single container instance. The two Linux instances (Instance3 and Instance4) can therefore be placed in one container group; the two Windows instances cannot be combined in a group (nor with each other).

- **A / B.** A single Windows container is deployable, but not as a *container group* scenario; each Windows instance is limited to a single-container deployment.
- **C.** Mixing Nano Server and Server Core containers in one group isn't supported — and more fundamentally, Windows containers don't support multi-container groups at all.

- https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-groups
- https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview

---
