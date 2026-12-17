---
tags: [azure, az-104, compute, containers, acr, aci, container-apps, aks]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 24.01, 24.03–24.04
  - https://learn.microsoft.com/en-us/azure/container-registry/container-registry-intro
  - https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview
  - https://learn.microsoft.com/en-us/azure/container-apps/overview
---

# 04 — Containers: ACR, ACI, Container Apps and AKS

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 4 — Compute|Compute]]

**In one sentence:** Containers package an app and its dependencies into an immutable image; Azure gives you a **registry** (ACR) and three runtimes — **ACI** (simple), **Container Apps** (serverless), **AKS** (Kubernetes).

> The AZ-104 course covers containers vs VMs, Docker, ACI and a little AKS. The current exam also asks about **Azure Container Registry** and **Azure Container Apps**, so those are added here.

## 1. Containers vs virtual machines

| | Containers | VMs |
|---|---|---|
| Isolation | Process-level, shared kernel | Hardware-level, own kernel |
| Size | MBs | GBs |
| Start time | Seconds | Minutes |
| Density | High | Lower |
| OS | Shares host kernel (Linux/Windows) | Any guest OS |
| Persistence | Ephemeral by default | Persistent disk |
| Security boundary | Weaker | Stronger |
| Scaling | Horizontal, fast | Vertical or horizontal |
| Best for | Microservices, CI/CD, bursty workloads | Legacy apps, full OS control |

```mermaid
flowchart TB
  subgraph VM["Virtual machine"]
    APP1["App A + libs"] --> OS1["Guest OS"]
    APP2["App B + libs"] --> OS1
    OS1 --> HYP["Hypervisor"]
  end
  subgraph C["Containers"]
    C1["App A + libs"] --> ENG["Container runtime"]
    C2["App B + libs"] --> ENG
    ENG --> OS2["Host OS kernel"]
  end
```

## 2. Docker vocabulary

| Term | Meaning |
|---|---|
| **Image** | Read-only template (layers) |
| **Container** | Running instance of an image |
| **Dockerfile** | Build instructions |
| **Registry** | Image repository (ACR, Docker Hub) |
| **Tag** | Version label (`v1`, `latest`) |
| **Layer** | Cached filesystem diff; reuse speeds builds |

```bash
docker build -t shop-api:v1 .
docker tag shop-api:v1 myregistry.azurecr.io/shop-api:v1
docker push myregistry.azurecr.io/shop-api:v1
docker run -p 8080:80 shop-api:v1
```

> [!warning] `latest` is not a version
> `latest` is just a default tag. Pin immutable tags or digests in production so a rollout is reproducible.

## 3. Azure Container Registry (ACR)

A private, Azure-hosted Docker registry.

| SKU | Scale | Features |
|---|---|---|
| **Basic** | Dev/test | 10 GB, webhooks |
| **Standard** | Production | 100 GB, higher throughput |
| **Premium** | High scale/security | Geo-replication, private link, content trust, CMK, scope maps, 500 GB |

Features:

- **Geo-replication** — replicate images to multiple regions for fast pulls.
- **ACR Tasks** — build/patch images on commit or schedule.
- **Webhooks** — notify on push/delete.
- **Content trust** — signed images (Notary).
- **Private link** — private access from a VNet.
- **Retention policy** — auto-delete untagged manifests.
- **Scope maps** — fine-grained repository permissions.

```bash
az acr create \
  --resource-group rg-shop-prod \
  --name acrshopprod001 \
  --sku Premium \
  --admin-enabled false

az acr login --name acrshopprod001
az acr build --registry acrshopprod001 --image shop-api:v1 .

# Let AKS/Container Apps pull with a managed identity
az role assignment create \
  --assignee <managed-identity-id> \
  --role AcrPull \
  --scope <acr-id>
```

> [!warning] Admin user
> The ACR **admin account** is a single shared username/password. When enabled, the username is the **registry name** (for example `ContReg1`), not `admin`; retrieve or rotate its passwords with `az acr credential show` / `az acr credential renew`. It is convenient for labs but bypasses identity and auditing. Keep it disabled and use Entra ID + `AcrPull`/`AcrPush` for workloads.
>
> **Dedicated data endpoints** and **private endpoint** support require the **Premium** SKU. Geo-replication, content trust, CMK and retention policy are also Premium features in the current SKU comparison.

## 4. Azure Container Instances (ACI)

The fastest way to run a container in Azure — no cluster, no orchestration.

| Concept | Detail |
|---|---|
| **Container group** | One or more containers sharing lifecycle, network namespace, IP and storage |
| **Restart policy** | `Always`, `OnFailure`, `Never` |
| **Resources** | CPU and memory per container |
| **OS** | Linux or Windows |
| **Networking** | Public IP + DNS name label, or VNet injection (Linux and Windows) |
| **Storage** | Azure Files share mounted into containers |
| **Scaling** | None built-in; create/delete groups or use a orchestrator |
| **Billing** | Per second, per vCPU/GB |

```bash
az container create \
  --resource-group rg-shop-prod \
  --name aci-shop-api \
  --image acrshopprod001.azurecr.io/shop-api:v1 \
  --registry-login-server acrshopprod001.azurecr.io \
  --registry-identity <managed-identity-id> \
  --cpu 1 --memory 1.5 \
  --ports 80 \
  --dns-name-label shop-api-demo \
  --restart-policy Always
```

YAML deployment:

```yaml
apiVersion: 2021-09-01
location: westeurope
name: aci-shop-api
properties:
  containers:
    - name: api
      properties:
        image: acrshopprod001.azurecr.io/shop-api:v1
        resources:
          requests: { cpu: 1.0, memoryInGB: 1.5 }
        ports:
          - port: 80
  osType: Linux
  restartPolicy: Always
  ipAddress:
    type: Public
    ports:
      - protocol: TCP
        port: 80
    dnsNameLabel: shop-api-demo
```

```bash
az container create --resource-group rg-shop-prod --file deploy-aci.yaml
az container show --resource-group rg-shop-prod --name aci-shop-api --output table
az container logs --resource-group rg-shop-prod --name aci-shop-api --container-name api
```

VNet injection requires a **delegated subnet** (`Microsoft.ContainerInstance/containerGroups`). Current Microsoft guidance recommends **/24 or larger** because smaller subnets can exhaust address mappings while Azure releases IPs after container churn. For a VNet-deployed container group, outbound internet connectivity uses a **NAT gateway**; this is the supported egress configuration and gives a predictable source IP.

> [!warning] Exam-era versus current ACI behaviour
> Dump Q104 says Windows containers cannot use private networking and keys **OS type**. That reflected the older portal limitation. Microsoft Learn now states that VNet deployment is generally available for **Linux and Windows containers** in most ACI regions. Learn the dump-era answer for older question banks, but design new workloads from the current documentation.

## 5. Azure Container Apps (ACA)

Serverless containers on a managed Kubernetes platform — without managing Kubernetes.

| Concept | Meaning |
|---|---|
| **Environment** | Shared boundary for apps (VNet, logging) |
| **Container app** | The workload |
| **Revision** | Immutable snapshot of a deployment |
| **Ingress** | External or internal HTTP/TCP endpoint |
| **Scale rules** | HTTP, TCP, CPU, memory, KEDA (queue, cron, etc.) |
| **Scale to zero** | No cost when idle (min replicas 0) |
| **Dapr** | Optional microservice building blocks |
| **Jobs** | Run-to-completion workloads |

A custom-VNet environment needs a **dedicated infrastructure subnet**. The minimum depends on the environment type: **/23 or larger for a Consumption-only environment**, but **/27 or larger for a workload-profiles environment**. Workload-profiles subnets are delegated to `Microsoft.App/environments`; Consumption-only subnets are not. The environment can be **internal** (`--internal-only`) so its default domain resolves only inside the VNet.

```bash
az containerapp env create \
  --name cae-shop-prod \
  --resource-group rg-shop-prod \
  --location westeurope

az containerapp create \
  --name ca-shop-api \
  --resource-group rg-shop-prod \
  --environment cae-shop-prod \
  --image acrshopprod001.azurecr.io/shop-api:v1 \
  --target-port 80 \
  --ingress external \
  --min-replicas 0 --max-replicas 10 \
  --registry-server acrshopprod001.azurecr.io \
  --registry-identity <managed-identity-id>
```

Scale rule (HTTP concurrency):

```bash
az containerapp update \
  --name ca-shop-api \
  --resource-group rg-shop-prod \
  --scale-rule-name http-rule \
  --scale-rule-type http \
  --scale-rule-http-concurrency 50
```

Traffic splitting between revisions (blue/green/canary):

```bash
az containerapp ingress traffic set \
  --name ca-shop-api \
  --resource-group rg-shop-prod \
  --revision-weight <rev1>=90 <rev2>=10
```

## 6. Azure Kubernetes Service (AKS) — awareness

Managed Kubernetes:

- Microsoft manages the **control plane** (API server, etcd) — free tier or uptime SLA tier.
- You manage **node pools** (VMs), networking, scaling and workloads.
- Integrates with ACR, Entra ID, Azure Policy, Monitor, Key Vault.
- Use when you need the Kubernetes ecosystem, CRDs, operators, or portability.

AZ-104 does not require deep Kubernetes, but know **when** to choose it over ACA/ACI.

## 7. Decision table

| Need | Choose |
|---|---|
| Run one container quickly, no orchestration, short-lived | **ACI** |
| Serverless HTTP API/microservice, scale to zero, revisions | **Container Apps** |
| Full Kubernetes, operators, custom controllers, portability | **AKS** |
| Web app from code, managed platform, slots | **App Service** |
| Batch/ETL container that runs to completion | **ACI** (restart `Never`) or **ACA Jobs** |
| Private image registry | **ACR** |

## Exam traps

| Trap | Reality |
|---|---|
| "ACI autoscales." | No; it has no built-in autoscale. |
| "ACI containers in a group can bind the same port." | They share a network namespace; ports must be unique. |
| "Container Apps requires Kubernetes knowledge." | No; it is managed. |
| "ACR Basic supports geo-replication." | Premium only. |
| "ACR admin user is best practice." | No; use Entra ID/managed identity and `AcrPull`. |
| "Containers are more secure than VMs." | They share a kernel; isolation is weaker unless sandboxed. |
| "Scale to zero works on ACI." | Container Apps supports scale to zero; ACI does not. |
| "AKS control plane is always free." | There are free and paid tiers with different SLAs. |

## Exercises

### Exercise 1 — Choose a runtime
A team has a 20-second image-resize job triggered by a queue, and an HTTP API that should scale to zero at night. Which services?

> [!success]- Solution
> Image resize: **ACI** with `restartPolicy: Never` (or **Container Apps Jobs** if they want queue-based scaling and history). HTTP API: **Container Apps** with HTTP scale rule and `minReplicas: 0`. Use **ACR** for images and a managed identity with `AcrPull`.

### Exercise 2 — Private image pull
A Container App must pull from ACR without storing credentials. What do you configure?

> [!success]- Solution
> Enable a **system-assigned or user-assigned managed identity** on the Container App, assign it **AcrPull** on the ACR, and configure the registry with `--registry-identity <id>` (no username/password). Ensure the ACR is reachable (public or via private endpoint/VNet integration).

### Exercise 3 — Port conflict
Two containers in one ACI group both listen on port 80. The group fails to start. Why?

> [!success]- Solution
> Containers in a group share the same network namespace and IP, so they cannot bind the same port. Change one container's port (e.g. 8080) and route to it internally, or split them into separate container groups.

### Exercise 4 — Blue/green
How do you release a new Container Apps revision to 10% of users and roll back quickly?

> [!success]- Solution
> Deploy a new **revision** (immutable), keep the old one active, and set traffic weights (90/10) with `az containerapp ingress traffic set`. Monitor errors/latency; increase to 100% or shift back to the old revision instantly. Revisions make rollback a traffic change, not a redeploy.

## References

- [ACR overview](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-intro)
- [ACR SKUs](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)
- [ACI overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview)
- [ACI container groups](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-container-groups)
- [Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview)
- [Container Apps scaling](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [AKS overview](https://learn.microsoft.com/en-us/azure/aks/intro-kubernetes)
- [Docker documentation](https://docs.docker.com/)
