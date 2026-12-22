---
tags: [nutanix, learning, ai, kubernetes, installation]
created: 2026-11-18
updated: 2026-12-22
source:
  - Nutanix University — NAIA 6.10, Module 2 "Introduction and Installation"
---

# Chapter 01 — Introduction & Installation (Nutanix Enterprise AI)

> Up: [[Nutanix/NAIA/NAIA|Nutanix NAIA index]] · Next: [[Nutanix/NAIA/02_Users_Models_Endpoints|02 — Users, Models & Endpoints]]

**In this chapter** we meet **Nutanix Enterprise AI (NAI)** — the product that turns a Kubernetes cluster into a governed home for LLM inference — and build its foundations end to end: what NAI is and how it relates to GPT-in-a-box, the three deployment types and their license minimums, every requirement and sizing number, the software stack underneath, cluster preparation on NKP, EKS, AKS and GKE, where the product files come from, and the three install paths (NKP catalog, Helm, air-gapped). The Nutanix platform under it all is [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]]'s territory; the LLM/endpoint concepts NAI manages are the ones the [[AI/00_MOCs/MOC_AI|Learning/AI hub]] tracks cover — this chapter is the bridge that lands them on Nutanix infrastructure.

---

## 1.1 What is Nutanix Enterprise AI?

Nutanix backs its enterprise-AI pitch — rapid deployment and scaling, less complexity and cost, secure high-performance access to insights — with **two solutions that answer two different questions**. **Nutanix Enterprise AI (NAI)** is the *product*: a solution that lets you securely **deploy, manage, and monitor AI models and inference endpoints on a Kubernetes cluster**. **Nutanix GPT-in-a-box** is the *blueprint*: a **validated reference architecture** for a secure generative pre-trained transformer (GPT) solution running privately on the Nutanix Cloud Platform. The exam-tying sentence: **NAI is the AI management product that powers the GPT-in-a-box solution.**

Zooming in on the product: NAI is an **AI model and endpoint management solution** for deploying GenAI models **on-prem or in the public cloud**. Its simple UI creates, manages and secures **LLMs and endpoints**; it integrates **out-of-the-box with NVIDIA NIM and Hugging Face** for validated LLMs, and also takes **your own custom or fine-tuned models**. Around that core: **role-based access control (RBAC)** for scaling across teams, **secure APIs** for enterprise AI apps, and **built-in metrics and monitoring** for visibility into gaps or problems. If the vocabulary — LLM, inference endpoint, API key — is new, the [[AI/00_MOCs/MOC_AI|Learning/AI hub]] is the vault's theory home for it: NAI is a management plane over exactly those concepts, parked on the infrastructure you know from [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]].

Where does it run? On **CNCF-certified Kubernetes environments**: **bare metal**, **Nutanix Kubernetes Platform (NKP)** (surveyed in the ECA track's Prism Central services overview), software partners such as **Rancher**, or hyperscaler container instances on **AWS, Azure, and Google Cloud**.

> [!important] Any CNCF-certified cluster — a literal exam scenario
> The course asks exactly this: an admin runs Rancher instead of NKP — can they deploy NAI? **Yes: NAI can be deployed on any CNCF-certified Kubernetes environment**, Rancher included. Not "yes but limited", not "no" — the certification is the requirement, not the distribution.

![[02_nai-at-a-glance.jpg]]
*NAI at a glance — the seven claims the course pins to this figure.*

- **Your models** — LLMs from Hugging Face or NVIDIA NIM, or your own discrete models.
- **Your control** — RBAC for different user types; endpoint APIs that are easily auditable and align with governance/compliance frameworks.
- **Your infrastructure** — built on Kubernetes: a standardized, private inference infrastructure for any environment, **including dark sites**; dev, prototyping and production on the same infrastructure.
- **Your agents** — the foundation for AI agents that automate, reason and perform functions such as **tool calling**, for secure shared service models.
- **Your economics** — a standardized, **cost-predictable LLM repository** under an LLM and endpoint control plane.
- **Your sovereignty** — a private, secure foundation for LLMs for all your AI applications, under your control.
- **Your visibility** — see where and how deployed inference components operate, from infrastructure to LLMs and endpoints.

## 1.2 Features and benefits

The course groups NAI's features into three categories:

1. **Model choice with an enterprise UI** — an elegant, enterprise-grade interface; choose models from Hugging Face or NVIDIA NIM, or upload your own LLMs.
2. **API tokens and integration** — create and manage **API tokens from a single interface**, plus **API code samples** to help integrate your applications with endpoints.
3. **Control and observability** — robust **RBAC** to securely scale usage across teams, **preflight testing** for AI models, and monitoring of hardware *and* software: **GPUs, Kubernetes resources, AI models, and APIs**. Reporting is integrated with **Nutanix Pulse**, enhancing your ability to leverage Nutanix Support resources.

Stacked together, the benefits: a **simple, wizard-driven UI**; **Nutanix-validated models or imported custom models**; endpoints and API keys **with a few clicks**; **natural-language model testing directly in the NAI UI**; secure access via **RBAC**; and health and security posture visible **at a glance** through built-in auditing and monitoring.

## 1.3 The high-level architecture

The course's architecture diagram shows **how various user roles interact with NAI, its components, and how those components interact with each other** — worth a slow look, because every box reappears in the sizing tables of 1.6.

![[02_NAI-2-3-high-level-architecture-larger-font.jpg]]
*NAI's high-level architecture: user roles at the edge, the control-plane components they reach, and the machinery those components orchestrate.*

Reading it against the rest of the module: **user roles** reach NAI through its **front-end UI** and **API**; behind them sit the **model controller** (the LLM model downloader operator), the **database** (application data in PostgreSQL) and **Prometheus** (metrics). Traffic arrives through an **Istio Ingress Gateway** — whose external IP address becomes the FQDN users type in. All of it runs on the CNCF-certified cluster of your choice, which is why so much of this chapter is Kubernetes plumbing.

## 1.4 The workflow, and the three ways to deploy it

The module frames the NAI **workflow** at exactly the altitude this chapter walks it: choose a deployment type, prepare a compatible Kubernetes cluster, get the NAI software, install it, log in — then models, endpoints and users (the next chapters) take over. First, then: *which deployment type is this?* Nutanix supports several distinct methods so the solution fits your infrastructure and operational goals, and names three:

| Deployment type              | What you deploy                                                                                                                                                                                 | Minimum licenses        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| **NAI for GPT-in-a-Box 2.0** | NAI on a Nutanix **validated solution stack**, on your choice of compatible hardware: **NCI** + **NKP** + **NDB** (Nutanix Database Service) + **Nutanix Unified Storage with 50 TiB of Files** | **NCI Pro and NKP Pro** |
| **NAI for Bare Metal**       | NAI on bare metal servers: **hardware and GPU AI accelerators** running a **CNCF-certified Kubernetes runtime**, plus **NKP**, plus NAI                                                         | **NKP Pro and NAI Pro** |
| **NAI Standalone**           | NAI on **any Kubernetes cluster** — bare metal, on-prem VMs, or public clouds such as **Amazon EKS, Azure AKS, Google GKE**                                                                     | **NAI Pro**             |

> [!important] License minimums per deployment type — memorize
> GPT-in-a-Box 2.0 → **NCI Pro + NKP Pro** · Bare Metal → **NKP Pro + NAI Pro** · Standalone → **NAI Pro**. The fuller the Nutanix stack, the more platform licenses it takes; only Standalone needs just the NAI license.

![[02_NAI-2-3-gpt-in-a-box-validated-design.png]]
*The GPT-in-a-Box 2.0 validated design — the full-stack deployment type, with NAI as the AI management plane on top.*

On the license itself: NAI is currently available with a **Pro** license, covering the choice of LLMs from Hugging Face or NVIDIA NIM, uploading your own AI models, **public cloud support**, API token creation and management, API code samples, RBAC, and monitoring of GPUs, Kubernetes resources, AI models and APIs.

## 1.5 Requirements — what the cluster must look like

Before NAI lands anywhere, its Kubernetes home must be shaped correctly. The module's general requirements, each non-negotiable:

- A **Kubernetes cluster with a compatible version** — versions are listed in the NAI documentation (the *Nutanix Enterprise AI Guide* on the Support & Insights Portal is the source of truth).
- A **worker node pool** with the resources to host an inference endpoint, based on the **inference engine** and **required number of GPUs** (numbers in 1.7).
- **Taint worker nodes with the `nvidia.com/gpu` key and `NoSchedule` effect**, so inference pods with a matching **toleration** — and only they — get scheduled there.
- A **ReadWriteMany (RWX) storage class** enabling static or dynamic provisioning of **NFS shares** for persistent volumes.
- That RWX class configured with **`VolumeBindingMode` set to `Immediate`**.
- A **LoadBalancer service** appropriate to your cluster — for an NKP cluster, **MetalLB**.
- An **FQDN** on a DNS domain your cluster can reach, pointing at the **external IP address of the Istio Ingress Gateway service**.
- A **CA-signed TLS certificate** for that FQDN.
- A **Linux version that supports GPU Passthrough**.

> [!important] The two storage/taint details the exam loves
> The RWX class must be **NFS-backed** and bound with **`VolumeBindingMode: Immediate`**, and GPU workers carry the **`nvidia.com/gpu:NoSchedule`** taint so only tolerating inference pods land there.

> [!info]
> This list is deliberately partial — the complete, up-to-date requirements live in the *Nutanix Enterprise AI Guide* on the Support & Insights Portal.

## 1.6 Sizing — control plane, workers, and every component

With the cluster's shape fixed, how big must it be? Three tables — cluster-level, per-component compute, per-component storage — all exam-grade numbers.

First the cluster itself: **three control-plane VMs and three worker VMs**:

| Node type | Nodes (VM) | vCPU per node | Memory per node | Storage per node | Total vCPU | Total memory |
|---|---|---|---|---|---|---|
| **Control plane** | 3 | 4 | 16 GB | 150 GB | 12 | 48 GB |
| **Worker** | 3 | 8 | 32 GB | 150 GB | 24 | 96 GB |

Then the NAI components' minimum compute:

| Component | Min vCPU | Min memory | Purpose |
|---|---|---|---|
| **API** | 8 | 4 GiB | API endpoint |
| **Model Controller** | `500m` | 500 MiB | LLM model downloader operator |
| **Front-end UI** | 2 | 2 GiB | Front-end |
| **Database** | 4 | 4 GiB | Application data |
| **Prometheus** | 8 | 4 GiB | Prometheus |

And their persistent storage, all **RWO**:

| Component | Min persistent storage | Access mode | Purpose |
|---|---|---|---|
| **Database** | 4 GiB | RWO | Application data in a **PostgreSQL** database |
| **Model** | 20 GiB | RWO | Model custom resource that initializes model storage |
| **Prometheus** | 20 GiB | RWO | Prometheus metrics data in the Prometheus database |

> [!tip]
> The surprise number is the **model controller at `500m` vCPU / 500 MiB** — it just orchestrates downloads, tiny next to the API's 8 vCPU. And the model PVC's 20 GiB minimum *seeds* model storage; it isn't the model warehouse.

## 1.7 GPUs — validated models, node-pool sizing, and the hard limits

NAI supports **several pre-validated LLMs**, each requiring certain types or numbers of GPUs; the NAI Guide lists which GPUs are validated against which models, and — for public clouds — the **GPU VM types** with the GPU models each VM offers. What the module commits to memory is the **minimum CPU and memory a node pool needs to host an inference endpoint**, per engine and GPU count:

| Inference engine | Resource | 1 GPU | 2 GPUs | 3 GPUs | 4 GPUs |
|---|---|---|---|---|---|
| **NVIDIA NIM** | CPU cores | 12 | 12 | 12 | 12 |
| | Memory (GiB) | 32 | 32 | 32 | 32 |
| **TGI** | CPU cores | 4 | 8 | 16 | 32 |
| | Memory (GiB) | 12 | 24 | 48 | 96 |
| **vLLM** | CPU cores | 8 | 8 | 8 | 8 |
| | Memory (GiB) | 16 | 32 | 64 | 128 |

Three shapes in one table: **NIM is flat** (12 cores / 32 GiB regardless), **TGI scales linearly in both** dimensions (4→32 cores, 12→96 GiB), **vLLM holds CPU at 8** while memory doubles per GPU (16→128 GiB).

> [!info]
> **TGI** is Hugging Face's Text Generation Inference server; **vLLM** is the high-throughput serving engine of the same family. You pick the engine when deploying a model — this table is what your node pool owes it.

> [!warning] NAI limitations (partial list — the Guide has the rest)
> - **Local users and permissions management are supported; Active Directory integration is NOT supported.**
> - **Only GPU operators configured with GPU Passthrough are supported.**

## 1.8 The software stack — nine components, each with a job

Under NAI sits a stack of standard cloud-native components, introduced as flashcards — three knowledge checks are literally "what is X?" for members of this list, so the one-line definitions matter:

- **Kubernetes** — a portable, extensible, open-source platform for managing containerized workloads and services, via declarative configuration and automation.
- **cert-manager** — an extensible **X.509 certificate controller** for Kubernetes and OpenShift: obtains certificates from public or private issuers, keeps them valid, renews them before expiry.
- **KServe** — a **standard Model Inference Platform on Kubernetes** for highly scalable use cases; provides a **CRD for serving predictive and generative ML models**.
- **Istio** — a **service mesh** managing and securing microservice communication: traffic flow, policy enforcement and monitoring with no application-code changes; brings load balancing, service discovery and security.
- **Knative Serving** — CRDs (**Services, Routes, Configurations, Revisions**) that define and control how your **serverless workload** behaves on the cluster.
- **NVIDIA GPU Operator** — uses the operator framework to **automate management of all NVIDIA software components needed to provision GPUs**: drivers, the container toolkit, the Kubernetes device plugin, and so on.
- **kube-prometheus-stack** — a monitoring/alerting solution: Kubernetes manifests, Grafana dashboards and Prometheus rules with documentation and scripts, for end-to-end cluster monitoring.
- **Nutanix Files** — software-defined, scale-out file storage: centralized, protected file shares that eliminate the third-party file server.
- **Nutanix CSI Driver** — leverages **Nutanix Volumes and Nutanix Files** for scalable, persistent storage for stateful applications; through the CSI provider, containers get persistent storage and **PVCs dynamically consume Nutanix storage**; Files storage classes give pods on multiple nodes multi-pod read/write access.

> [!warning] Platform-conditional pieces
> **Nutanix Files and the Nutanix CSI Driver are only required when deploying NAI on Nutanix Kubernetes Platform.** On EKS/AKS/GKE the same jobs go to the cloud CSI drivers of 1.9 — the other six components are required everywhere.

## 1.9 Setting up the Kubernetes cluster — NKP, EKS, AKS, GKE

Everything so far described the destination; here are the four paved roads to it. The course treats **NKP** as the guided tour and the hyperscalers as numbered checklists — and all four roads end at the same two steps: configure the **NAI-Core helm chart `values.yaml`**, then install the six components (**cert-manager, KServe, Istio, Knative-serving, NVIDIA GPU Operator, kube-prometheus-stack**).

| Platform | Route to a ready cluster | Storage classes | NAI values template |
|---|---|---|---|
| **NKP** | Management cluster (create new or use existing); components deployable from the **curated catalog** | Nutanix Files export → RWX via Nutanix CSI | `nkp-values.yaml` (ships with the chart) |
| **EKS** | AWS CLI → VPC via CloudFormation → EKS cluster → IAM roles → GPU node group | **EBS CSI → RWO** + **EFS CSI → RWX** | `aws-values.yaml` (ships with the chart) |
| **AKS** | Azure CLI → resource group → AKS cluster → preview extension → GPU node pool | handled in the values template | `aks-values.yaml` (created during setup) |
| **GKE** | gcloud CLI → enable services → GPU Operator Driver Manager cluster → GPU node pool + namespace/quota | **Google Files CSI driver + default RWX classes** via `gcloud services enable` | `gke-values.yaml` (created during setup) |

**NKP.** The guided path: new NKP deployment → **create a management cluster**; NKP already deployed → **use your existing management cluster**. NKP's edge is that it **deploys many required software components from a curated catalog with a few clicks** (the Platform Applications section of the NKP docs). Around the cluster you also **create a File Server** and **an NFS v4 export** on it — the NFS backend the RWX storage class will point at.

**EKS.** Ten numbered stages:

![[02_EKS Updated.jpg]]
*The EKS path as the course stages it — from AWS CLI configuration to a cluster ready for the NAI helm chart.*

1. **Configure the AWS CLI** — credentials, default output format, regions.
2. **Configure a VPC with public and private subnets** — via the **CloudFormation template provided by Amazon EKS**, so the VPC meets EKS networking requirements.
3. **Create the EKS cluster** — AWS console, AWS CLI, or **eksctl**; depending on method, also update kubeconfig, create an **IAM OpenID Connect provider**, and configure the **Amazon VPC CNI plugin**.
4. **Create a kubeconfig file** so `kubectl` can reach the cluster (it organizes cluster, user, namespace and authentication information).
5. **Create the EKS cluster IAM role** — used by EKS-managed clusters to manage nodes; built on the **`AmazonEKSClusterPolicy`** managed policy or a custom IAM policy.
6. **Create the EC2 node IAM role** — the kubelet daemon makes AWS API calls on the node's behalf, authorized via an IAM instance profile and policies.
7. **Create a GPU node group** — EKS managed node groups automate provisioning and lifecycle; nodes are simply **EC2 instances**.
8. **Configure storage classes** — the **EBS CSI driver** (manages EBS volumes) + an **RWO** class, then the **EFS CSI driver** (serverless, elastic file storage) + an **RWX** class.
9. **Configure the NAI-Core helm chart `values.yaml`** with the documented parameters.
10. **Install the other required components** — cert-manager, KServe, Istio, Knative-serving, NVIDIA GPU Operator, kube-prometheus-stack. Then NAI can be installed.

**AKS.** Seven stages, lighter on storage plumbing: configure the **Azure CLI** (or browser-based **Azure Cloud Shell**, no install needed); create an **Azure resource group** (holds related resources plus metadata and cross-resource views of metrics, policies, errors and warnings); create the **AKS cluster**; configure the **AKS preview extension** (a CLI extension, self-service and opt-in, for preview features); add a **GPU node pool** — same-config nodes group into pools, the cluster's initial pool is the **system node pool**, and **user node pools** exist to host application pods; then the shared final two steps — **values.yaml** and the six components.

**GKE.** Also seven stages, with the most opinionated cluster recipe: configure and authorize the **Google Cloud CLI** (Windows/Mac/Linux; a **user account or service account**); run **`gcloud services enable`** to bring up essential services — including the **Google Files CSI driver and default RWX storage classes**; create the GKE cluster **based on the GKE GPU Operator NVIDIA Driver Manager workflow**; create and add the **node pool**; configure it by creating the **`gpu-operator` namespace** for the NVIDIA GPU Operator and **a resource quota in it**; then `values.yaml` and the six components, same as everywhere.

## 1.10 Getting the NAI product files — Docker Hub or the Portal

The software comes from exactly two places, and one property of your environment decides which: whether it can reach the internet.

If your environment is **not air-gapped**, Nutanix recommends the **Nutanix Docker Hub private repository**, which serves the **container images for NAI** — using it instead of the Support Portal **streamlines installation and deployment**. Access is token-based: your organization can have **up to two tokens**, and **all users can create them**; tokens are generated (and deleted) through the Support Portal, both demonstrated as simulations in the course.

> [!important] Air-gapped is the exception — and it has its own source
> It is **only necessary to download NAI product files if you are deploying in an air-gapped environment**, and after download **the images must be pushed to a local registry before use**. For dark sites the source is the **Nutanix Support and Insights Portal** (its Downloads page, logged in) — not Docker Hub, not the Prism Central Marketplace, not LCM. Two separate knowledge checks hammer exactly this.

## 1.11 Installing NAI on an NKP cluster

The manual installation is taught in **three key stages — installing NAI on the NKP cluster, installing SSL certificates, and creating the Istio Gateway** (each a course demo) — and the tabbed walkthrough expands the first into eleven steps. Prerequisites first:

- New NKP deployment → **create a management cluster**; NKP already deployed → **use your existing management cluster**.
- The **Docker Hub credentials provided as part of your NAI purchase**.
- The NKP cluster has a **Pro or Ultimate license** applied.
- **Enable Prometheus Monitoring, Istio Service Mesh, NVIDIA GPU Operator, and KNative** on the cluster.

> [!warning] The Starter-license trap
> The course's own scenario: admin deploys NAI on an existing NKP cluster with a **Starter** license, reusing the existing management cluster. Verdict: **No — NKP needs a Pro or Ultimate license.** The management cluster was fine; the license is the blocker.

The eleven steps:

1. The **NKP catalog includes NAI as an endpoint** — log into the NKP dashboard, open the **Applications tab**, find the Nutanix Enterprise AI tile (configuration comes later).
2. From a terminal with network access to the management cluster and the **NKP CLI binary** installed, point kubeconfig at the management cluster — `export KUBECONFIG=mgmtCluster.conf` — noting your **workspace's namespace** for later steps.
3. View the workspace list in the management cluster: `nkp get workspaces`.
4. Create the Nutanix file storage class, replacing `<nfs-path>` and `<nfs-server>` with your Files export's details:

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nai-nfs-storage
parameters:
  nfsPath: <nfs-path>
  nfsServer: <nfs-server>
  storageType: NutanixFiles
provisioner: csi.nutanix.com
reclaimPolicy: Delete
volumeBindingMode: Immediate
EOF
```

5. Enable NAI from the UI: NKP **Applications tab** → select the **nutanix ai** application → **Enable**.
6. In the **Configuration tab**, paste the pull-secret block with the Docker Hub credentials from your NAI purchase:

```yaml
imagePullSecret:
  # Name of the image pull secret
  name: nai-iep-secret
  # Image registry credentials
  credentials:
    registry: https://index.docker.io/v1/
    username: <username>
    password: <password>
    email: <email>
naiApi:
  storageClassName: nai-nfs-storage
```

7. Patch the Istio gateway to enable HTTPS — port 80 redirecting, port 443 with the self-signed credential:

```bash
kubectl patch gateways.networking.istio.io knative-ingress-gateway -n knative-serving \
  --type='merge' --patch '{
  "spec": { "selector": { "istio": "ingressgateway" },
    "servers": [
      { "hosts": ["*"], "port": { "name": "http", "number": 80, "protocol": "HTTP" },
        "tls": { "httpsRedirect": true } },
      { "hosts": ["*"], "port": { "name": "https", "number": 443, "protocol": "HTTPS" },
        "tls": { "credentialName": "nai-self-signed-cert", "mode": "SIMPLE" } } ] } }'
```

8. In the **NAI dashboard ConfigMap**, update the endpoint with the **istio-ingressgateway service's external IP or FQDN**.
9. Grab that external IP or hostname from the cluster:

```bash
export NAI_UI_ENDPOINT=https://$(kubectl get svc istio-ingressgateway -n istio-system \
  -ojsonpath='{.status.loadBalancer.ingress[0].ip}' | grep -v '^$' || \
  kubectl get svc istio-ingressgateway -n istio-system \
  -ojsonpath='{.status.loadBalancer.ingress[0].hostname}')
```

10. Update the dashboard URL in the ConfigMap — where the workspace namespace from step 2 comes home:

```bash
kubectl patch cm nai-ui -n <workspace_namespace> \
  -p '{"data":{"dashboardLink":"'${NAI_UI_ENDPOINT}'"}}'
```

11. Run the two Knative configuration patches — node selectors on, scale-to-zero off:

```bash
kubectl patch configmap config-features -n knative-serving \
  --patch '{"data":{"kubernetes.podspec-nodeselector":"enabled"},"metadata":{"annotations":{"kustomize.toolkit.fluxcd.io/reconcile":"disabled"}}}'

kubectl patch configmap config-autoscaler -n knative-serving \
  --patch '{"data":{"enable-scale-to-zero":"false"},"metadata":{"annotations":{"kustomize.toolkit.fluxcd.io/reconcile":"disabled"}}}'
```

From here, the **NAI card on the cluster's Application Dashboard** opens the Nutanix Enterprise AI dashboard.

## 1.12 Installing NAI on any Kubernetes cluster — the Helm path

Standalone and hyperscaler clusters use the same `nai-core` Helm chart. Prerequisites: **site requirements met**, the **Kubernetes cluster set up** (per 1.9), a **generated Docker Hub access token**, **kubectl + Helm CLI** installed — plus the *Nutanix Enterprise AI Configuration Parameters* page if you want more than default chart behavior. Then four commands:

1. Add and update the Nutanix Helm repository (it hosts the `nai-core` chart):

```bash
helm repo add ntnx-charts https://nutanix.github.io/helm-releases && helm repo update ntnx-charts
```

2. Find the chart version to install:

```bash
helm search repo ntnx-charts/nai-core --versions
```

3. Pull and extract that version locally:

```bash
helm pull ntnx-charts/nai-core --version=<nai-core-version> --untar=true
```

4. Install it into the `nai-system` namespace:

```bash
helm upgrade --install nai-core ntnx-charts/nai-core \
  --version=NAI_CORE_VERSION -n nai-system --create-namespace --wait \
  --set imagePullSecret.credentials.username=DOCKER_USERNAME \
  --set imagePullSecret.credentials.email=DOCKER_USERNAME \
  --set imagePullSecret.credentials.password=DOCKER_API_KEY \
  --insecure-skip-tls-verify \
  --set naiApi.storageClassName=NAI_API_RWX_STORAGECLASS \
  --set defaultStorageClassName=NAI_DEFAULT_RWO_STORAGECLASS \
  -f ./nai-core/values.yaml
```

> [!example] The substitutions that make step 4 yours
> - `NAI_CORE_VERSION` — the chart version from step 2.
> - `DOCKER_USERNAME` / `DOCKER_API_KEY` — your Docker account and its API key (the access token from 1.10).
> - `NAI_API_RWX_STORAGECLASS` — your **ReadWriteMany** class name.
> - `NAI_DEFAULT_RWO_STORAGECLASS` — your **ReadWriteOnce** class name.
> - `-f ./nai-core/values.yaml` — the platform template: **EKS → `aws-values.yaml`, NKP → `nkp-values.yaml`** (both ship inside the chart), **AKS → `aks-values.yaml`, GKE → `gke-values.yaml`** (both created back in step 6 of the respective cluster setups).

## 1.13 Installing NAI in an air-gapped environment

The dark-site variant assumes nothing can be pulled at install time, so everything is staged into **an HTTPS-enabled internal container registry with trusted TLS/SSL certificates** first. Prerequisites: site requirements met, that registry, kubectl + Helm CLI, and the six components (**cert-manager, KServe, Istio, Knative-serving, NVIDIA GPU Operator, kube-prometheus-stack**) already installed on the cluster — the NAI Guide pins their versions. Then eight steps:

1. **Download the NKP Airgap Bundle and the NAI Helm charts** from the **Downloads page of the Support & Insights Portal** (logged in — otherwise the full download list stays hidden).
2. **Add the `nai-<version>.tar` file to your private container registry.**
3. Extract the chart tarball — `tar -xvzf nai-core-<version>.tgz` — which unpacks:

```
nai-core
├── Chart.yaml
├── README.md
├── aws-values.yaml
├── kind-values.yaml
├── nke-values.yaml
├── nkp-values.yaml
├── templates
│   ├── _helpers.tpl
│   ├── nai-admin
│   └── nai-components
└── values.yaml
```

> [!info]
> Besides the platform templates, the chart carries `kind-values.yaml` and `nke-values.yaml` — variants for kind test clusters and the legacy Nutanix Kubernetes Engine respectively.

4. If required, **push the `nai-core` chart to an internal private repository.**
5. **Make configuration changes** to the chart as your environment needs.
6. **Create your `values.yaml`** (the Guide ships a sample).
7. Patch Knative so it trusts the internal registry without tag checks — `image-registry-url` is your registry's URL **without `https://`**:

```bash
kubectl patch configmap config-deployment \
  -n knative-serving --type merge \
  -p '{"data":{"registries-skipping-tag-resolving":"$image-registry-url"}}'
```

8. **Install the `nai-core` Helm chart in the `nai-system` namespace** — the same install shape as 1.12, now fed entirely from your registry.

## 1.14 First-time login and the interface

Installation ends where operations begin: the **NAI card on the cluster's Application Dashboard** now opens the **Nutanix Enterprise AI dashboard**, at the `dashboardLink` you patched into the `nai-ui` ConfigMap — the Istio gateway's external address, HTTPS and certificate included. The module closes with demos of the manual install's remaining stages — **installing SSL certificates** and **creating the Istio Gateway** — and an interface tour that lands on the **home dashboard**, the jumping-off point for everything the rest of this track covers: users, models, endpoints, and the monitoring around them.

## Key takeaways

- **NAI = AI model and endpoint management on any CNCF-certified Kubernetes cluster** (bare metal, NKP, Rancher, EKS/AKS/GKE); **GPT-in-a-box is the validated reference architecture NAI powers**.
- Deployment types and licenses: **GPT-in-a-Box 2.0** (NCI+NKP+NDB+NUS with 50 TiB Files → **NCI Pro + NKP Pro**), **Bare Metal** (→ **NKP Pro + NAI Pro**), **Standalone** (→ **NAI Pro**).
- Cluster must-haves: compatible K8s version, **`nvidia.com/gpu`/`NoSchedule`**-tainted workers, **NFS-backed RWX class with `VolumeBindingMode: Immediate`**, a LoadBalancer (**MetalLB** on NKP), **FQDN → Istio Ingress Gateway external IP**, **CA-signed TLS cert**, GPU-Passthrough-capable Linux.
- Sizing: **3 control-plane VMs** (4 vCPU / 16 GB / 150 GB each) + **3 workers** (8 vCPU / 32 GB / 150 GB each); components from the API (8 vCPU / 4 GiB) down to the model controller (`500m` / 500 MiB); storage 4 / 20 / 20 GiB, all RWO.
- Inference-node sizing by engine: **NIM flat 12 cores / 32 GiB; TGI 4→32 cores / 12→96 GiB; vLLM 8 flat cores / 16→128 GiB** (1→4 GPUs).
- Software stack everywhere: **cert-manager, KServe, Istio, Knative Serving, NVIDIA GPU Operator, kube-prometheus-stack**; **Nutanix Files + CSI Driver only on NKP**.
- Hard limits: **no Active Directory** (local users only); **GPU Passthrough only**.
- Files come from the **Nutanix Docker Hub private repository** (recommended, token-gated, **max 2 tokens per org**) — or, for dark sites, the **Support & Insights Portal's Downloads page** (airgap bundle + helm charts), then a **local registry**.
- Install paths: **NKP** = Applications tile + 11 steps (storage class, pull secret, Istio HTTPS patch, dashboard link, Knative patches); **Helm** = repo add → search → pull → `helm upgrade --install` with the platform `values.yaml`; **air-gap** = the same chart from an internal registry plus the `config-deployment` registry-skip patch.

## Test yourself (course knowledge checks)

1. **An administrator manages a Kubernetes environment with Rancher, not NKP. Can they deploy and use NAI?**
   - ☐ No, Rancher is not a supported deployment environment.
   - ☐ No, NAI specifically needs Nutanix Kubernetes Platform to work.
   - ☐ Yes, but NAI functionality will be limited since Rancher is a supported but not fully validated platform.
   - ✅ Yes, NAI can be deployed on any CNCF-certified Kubernetes environment.
   *Why:* Rancher-managed clusters are CNCF-certified, and that certification — not NKP — is the deployment requirement.
2. **Which platform components does NAI monitor and provide data/metrics for? (Choose all that apply.)**
   - ✅ GPUs
   - ✅ Kubernetes Resources
   - ✅ AI models
   - ✅ APIs
   *Why:* NAI's monitoring spans hardware and software — GPUs, Kubernetes resources, AI models, and APIs — so all four apply.
3. **Which of these three types of models are supported for import to NAI: Hugging Face, NVIDIA, or custom models?**
   - ☐ Hugging Face only
   - ☐ NVIDIA only
   - ☐ The custom model only
   - ✅ All three are supported
   *Why:* NAI integrates out-of-the-box with NVIDIA NIM and Hugging Face, and also lets you upload your own models.
4. **What is the Nutanix CSI Driver?**
   - ☐ A standard Model Inference Platform on Kubernetes, built for highly scalable use cases.
   - ☐ A software-defined, scale-out file storage solution that lets you share files in a centralized and protected location.
   - ☐ It is a service mesh that manages and secures communication between microservices in a distributed application.
   - ✅ It leverages Nutanix Volumes and Nutanix Files to provide scalable and persistent storage for stateful applications.
   *Why:* that's its whole job — PVCs dynamically consuming Nutanix storage behind stateful apps.
5. **What is the NVIDIA GPU Operator?**
   - ☐ A portable, extensible, open-source platform for managing containerized workloads and services that facilitates both declarative configuration and automation.
   - ✅ It automates the management of all NVIDIA software components needed to provision GPUs.
   - ☐ It handles traffic flow, enforces policies, and monitors interactions without needing changes to application code.
   - ☐ A monitoring and alerting solution for Kubernetes clusters.
   *Why:* via the operator framework it manages drivers, the container toolkit, and the Kubernetes GPU device plugin.
6. **What is Istio?**
   - ☐ A Kubernetes Custom Resource Definition for serving predictive and generative machine learning models.
   - ☐ Resources such as Services, Routes, Configurations, and Revisions that are used to define and control how a serverless workload behaves on a cluster.
   - ✅ A service mesh that manages and secures communication between microservices in a distributed application.
   - ☐ A software-defined Object Store Service that addresses storage-related use cases for backup, long-term retention, and data storage for cloud-native applications using standard S3 APIs.
   *Why:* traffic flow, policy enforcement and monitoring between microservices — with no application-code changes.
7. **In the context of storage classes, what is RWO?**
   - ✅ ReadWriteOnce, which means that the volume can be mounted as read-write by a single node.
   - ☐ ReadWriteOnly, which means that the volume can be mounted as read-only by many nodes.
   - ☐ ReadWriteOnce, which means that the volume can be mounted as read-only by many nodes.
   - ☐ ReadOnlyMany, which means that the volume can be mounted as read-only by one node.
   *Why:* one node mounts it read-write — and multiple pods on that same node can share it.
8. **What is the purpose of the Nutanix Docker Hub Private Repository?**
   - ☐ It is one of many supported deployment platforms for NAI.
   - ☐ It is an authentication mechanism used to activate your installation of NAI.
   - ✅ It allows you to download container images for NAI.
   - ☐ It gives you access to the license files needed to install NAI-supported Kubernetes components in your environment.
   *Why:* it exists to serve NAI's container images — the recommended, streamlined source when you're not air-gapped.
9. **An administrator is installing NAI in a dark site (air-gapped). How can they obtain the necessary binaries?**
   - ☐ They cannot. Internet connectivity is needed to both install and use NAI.
   - ☐ From the Nutanix Docker Hub Private Repository.
   - ✅ From the Nutanix Support and Insights Portal.
   - ☐ From the Downloads > Test Drive page of the nutanix.com website.
   *Why:* the Support Portal carries all required files plus an air-gapped installation bundle made for dark sites; the Docker Hub repo needs connectivity.
10. **An administrator intends to deploy NAI on an existing NKP cluster with a Starter license, reusing the existing management cluster. Will the deployment succeed?**
    - ☐ Yes, all the requirements for NAI on NKP have been met.
    - ☐ No, the admin needs to create a new management cluster for use with NAI.
    - ✅ No, NKP needs either a Pro or an Ultimate license.
    - ☐ No, NAI cannot be deployed on an existing NKP cluster; a fresh NKP deployment is required.
    *Why:* the existing management cluster is fine — the license level is the blocker (Pro or Ultimate required).
11. **An administrator intends to deploy NAI at a dark site. From where can they get the required files, and which files are needed?**
    - ✅ The administrator needs to download the NAI Airgap Bundle and NAI Helm Charts from the Nutanix Support Portal.
    - ☐ They need to connect to the Nutanix Docker Hub Private Repository during installation and the files will download automatically.
    - ☐ The NAI Airgap Bundle and the NAI Helm Charts can both be downloaded from the Marketplace in Prism Central.
    - ☐ LCM can download the latest versions of both the NAI Airgap Bundle and the NAI Helm Charts.
    *Why:* dark-site installs need exactly those two artifacts — the Airgap Bundle and the Helm charts — and both live on the Nutanix Support Portal.

---

**Next chapter:** [[Nutanix/NAIA/02_Users_Models_Endpoints|02 — Users, Models & Endpoints]], where NAI gets its tenants and its brains.
