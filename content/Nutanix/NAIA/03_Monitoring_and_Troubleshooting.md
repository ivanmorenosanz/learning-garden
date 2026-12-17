---
tags: [nutanix, learning, nai, monitoring, troubleshooting, kubernetes]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NAIA 6.10, Module 4 "Monitoring and Investigating Issues"
---

# Chapter 03 — Monitoring & Investigating Issues

> Up: [[Nutanix/NAIA/NAIA|Nutanix NAIA index]] · Prev: [[Nutanix/NAIA/02_Users_Models_Endpoints|02 — Users, Models & Endpoints]]

**In this chapter** we graduate from building the platform to operating it. [[Nutanix/NAIA/01_Introduction_and_Installation|Chapter 01]] installed NAI and its Kubernetes prerequisites; [[Nutanix/NAIA/02_Users_Models_Endpoints|Chapter 02]] populated it with users, models, endpoints and API keys; now something will eventually misbehave — a slow endpoint, a failed import, an unreachable UI — and this final chapter builds your instrument panel: the metrics NAI collects and where to read them, the audit trail of who did what, the logging pipeline underneath, a `kubectl` evidence kit, and a seven-issue troubleshooting playbook for the failures the course says actually happen.

---

## 3.1 The observability stack — who collects what

NAI collects a variety of metrics related to **cluster usage, node usage, health, GPUs** and more. The stack underneath is a **Prometheus instance** plus **service monitors**: the Prometheus instance collects **inference request metrics** and **infrastructure metrics** from various sources, while the service monitors each watch a specific service — the **inference endpoint server**, the **node exporter**, and so on — continuously collecting metrics from their respective services and storing them in the Prometheus database. Once NAI is deployed, the numbers are already flowing.

The metric families map directly onto the GUI views of the next two sections:

| Domain | Metrics NAI collects |
|---|---|
| Inference traffic | **request count**; **request latency** |
| CPU | utilization — in the cluster **and per node** |
| Memory | usage — in the cluster **and per node** |
| GPU | utilization; memory usage; **GPU count** (cluster and per node); **used GPU count** (cluster and per node) |

> [!info] Full metric list
> See the *Viewing Cluster and Node Usage and Health Statistics* section of the **Nutanix Enterprise AI Guide** on the Support & Insights Portal.

You read these in two GUI surfaces — the **main dashboard** (summary widgets) and the **Infrastructure Usage and Health** page (detailed cluster/node views) — plus a third, non-metric surface: the **Audit Events** page, the activity trail that often explains a weird graph.

## 3.2 The main dashboard — eight widgets, one glance

Each dashboard widget answers one operational question at a glance:

![[04_NAI-2-3-dashboard-metrics.png]]

- **Endpoint Summary** — total number of endpoints **based on their status**, such as **Active, Failed, and Pending** (hibernated endpoints roll into this same widget's status breakdown, per the knowledge check).
- **View All Endpoints** — link straight to the **Endpoints** page.
- **Infrastructure Summary** — health status of **all the active inference endpoints**, plus **memory usage, CPU usage, disk usage, and the number of GPUs** in the Kubernetes cluster that hosts NAI.
- **View Usage Details** — link to the detailed usage statistics of the cluster and the individual nodes (section 3.3's page).
- **API Requests Summary** — total number of API requests and requests by status: **Successful, Failed, and Invalid**.
- **API Requests Trend** — the trend in API requests over a period of time.
- **Endpoints (Top 5)** — the five **most-used inference endpoints**, with the number of requests each has handled.
- **API Keys (Top 5)** — the five **most-used API keys**.

Three of the course's five knowledge checks are pure widget routing, which makes this list an exam magnet:

> [!important] Widget routing (from the knowledge checks)
> - *"Endpoint counts by status at a glance"* → **Endpoint Summary**
> - *"Service health + CPU/memory/disk/GPU overview"* → **Infrastructure Summary**
> - *"Most-used endpoint + its request count"* → **Endpoints (Top 5)**

> [!warning] The GPU count can lie
> The number of GPUs displayed **might be incorrect if the GPU operator pods** in your Kubernetes cluster **are unhealthy** — check the GPU operator before chasing a missing GPU.

## 3.3 Infrastructure Usage and Health — the cluster view

**View Usage Details** opens the page where the resource metrics live, reading the hosting Kubernetes cluster as a whole:

![[04_NAI-2-3-cluster-metrics.png]]

- **Kubernetes Cluster** — the name of the cluster hosting NAI.
- **Service Health** — the cumulative health status of **all the active inference endpoints**.
- **GPU Cards in Use** — GPUs currently in use in the cluster.
- **Cluster drop-down menu** — view metrics for the whole **cluster or specific nodes**.
- **Duration** — data for the **last 15 minutes, last hour, or last 24 hours**.
- **Memory Usage / CPU Usage** — the percentage of the cluster's memory / CPU capacity currently in use.
- **Nodes** — a summary table of all nodes: **names, GPUs currently in use, CPU capacity, and memory capacity**.

The subtle one is **Service Health**, because its triggers are narrower than they look:

> [!important] Service Health semantics
> **Healthy** = the health of *all* active inference endpoints is good; **Critical** = *one or more* is bad. The status flips only on **cluster infrastructure failures** — for example, inference endpoint pods being unhealthy, or the **Istio gateway** going down. **User-induced failures** — incorrect API key, missing API key, invalid model names — do **not** affect it.

> [!tip] Two health planes
> This page watches the **Kubernetes plane** (pods, gateways, GPU operators); the **platform plane** underneath — cluster hardware, NCC checks, Prism alerts — is the territory of [[Nutanix/ECA/10_Health_Monitoring|ECA 10 — Health Monitoring]]. When a NAI "Critical" appears, the USE-method discipline from [[Nutanix/AAPM/01_Analyzing_Problems|AAPM 01 — Analyzing Problems]] (check utilization and saturation before blaming the app) says look here first.

## 3.4 Node metrics — narrowing to one host

The **Cluster** drop-down switches the same page to **specific nodes**: for each node, the percentage of **memory, CPU, GPU capacity, and GPU memory capacity** it is using. And the **Nodes table** is itself the summary view — node ID, GPUs in use, and a compute and memory utilization summary for **all nodes at once**. That's the knowledge check's answer for reviewing compute/memory utilization cluster-wide: no per-node clicking required.

## 3.5 Audit events — who did what, when

Metrics tell you *what* happened; the **Audit Events** page tells you *who did it*. It lists the event messages captured in NAI's audit logs: **logging in or out; creating, updating, and deleting entities** such as API keys or endpoints; **model uploads; Pulse uploads**; and so on.

![[04_NAI-2-3-audit-events.jpg]]

Each message carries **Description** (the event name), **Action** (the operation type — it depends on the entity type), **Entity Type**, **User** (whose actions generated the message), and **Time**, and the **Filters** control narrows the list by **entity type, action, and user**:

| Filter dimension | Values |
|---|---|
| **Action** | `create`, `delete`, `log in`, `log out`, `reset password`, `update` |
| **Entity type** | API key, cluster config, endpoint, Hugging Face token, model, NVIDIA NGC personal key, user |

> [!tip] The login-history investigation
> To review *which users logged into and out of NAI on certain dates and times*, filter by the **user** entity and the **log in** / **log out** actions — no report generation or log export needed. More detail: the *Viewing Audit Events in Nutanix Enterprise AI* section of the Enterprise AI Guide.

## 3.6 Investigating performance issues — the triage funnel

For performance issues, **latency, or timeout errors**, the course prescribes a strict funnel — start at the widest view, drill down only when the current level can't explain the symptom:

1. **Resource metrics.** Review the **Infrastructure Usage and Health** section, at the cluster level or for specific nodes, over the **last 15 minutes and the last 24 hours** (the short window catches incidents; the long one catches patterns).
2. **Audit context.** If the metrics show unusual patterns, the **audits dashboard** can explain them — the course's example: **hibernation and reactivation of endpoints** changes the resources available for utilization.
3. **Endpoint details.** Drill into the **details page for a specific endpoint**, which shows the **model type, inference engine, GPU, and latency** alongside the request history.

> [!example] The course's worked example
> The endpoint details page shows **three requests made to the endpoint — all three failed**. That pattern warrants further investigation, and the page hands you the context: model type, inference engine, GPU, and latency on the same screen.

4. **Logs.** For more granular detail than any GUI view gives you, collect logs — the next two sections.

## 3.7 The log pipeline — Fluent Bit, Fluentd, Loki, Grafana

Four components collect and serve NAI's logs, each with a one-line job description:

| Component | Role in the pipeline |
|---|---|
| **Fluent Bit** | Fast, scalable, lightweight **log processor and forwarder** — collects log data from various sources (application logs, Kubernetes components) and forwards it to Fluentd. |
| **Fluentd** | **Log aggregator** — receives and processes log data from Fluent Bit, forwards it to the **Loki Distributor**. |
| **Loki** | Horizontally-scalable, highly-available, **multi-tenant log aggregation system** — components include a **compactor, distributor, gateway, ingester, querier, and querier frontend**. |
| **Grafana** | **Visualization and analytics platform** that supports Loki as a data source — the user-friendly interface for querying and visualizing log data. |

The flow: *sources → Fluent Bit → Fluentd → Loki (distributor → ingester → querier) → Grafana*.

> [!info] NAI borrows its platform's log collection
> NAI **relies on the log collection capabilities of the underlying Kubernetes distribution**. On **Nutanix Kubernetes Platform**, review the NKP documentation; if **NKP Insights** is in use, it may also provide valuable **historic and predictive analytics**.

## 3.8 Collecting logs — the kubectl way

In the **`nai-system` namespace**, pods carry component labels, so you can collect logs **regardless of the pod's generated name**:

```bash
kubectl logs -n nai-system --all-containers --prefix=true -l app.kubernetes.io/component=nai-api
kubectl logs -n nai-system --all-containers --prefix=true -l app.kubernetes.io/component=nai-db
kubectl logs -n nai-system --all-containers --prefix=true -l app.kubernetes.io/component=nai-iep-operator
kubectl logs -n nai-system --all-containers --prefix=true -l app.kubernetes.io/component=nai-ui
kubectl logs -n nai-system --all-containers --prefix=true -l app.kubernetes.io/component=prometheus
```

Two spots have **no consistent name or label**, so the label shortcut fails — list the pods first, then log by name:

- The **job pod `nai-iep-model-controller-*`** in `nai-system`, which sits in a **non-running state**: `kubectl get pods -n nai-system`, then `kubectl logs -n nai-system <name of nai-iep-model-controller-* pod>`. (It's where issue 5's Hugging Face errors are logged.)
- The **`nai-admin` namespace** — pods **running imported models**: `kubectl get pods -n nai-admin`, then `kubectl logs -n nai-admin --all-containers --prefix=true <name of pod>`.

> [!tip] Why the flags
> `-l` selects every pod of a component regardless of replica suffixes; `--all-containers` covers multi-container pods; `--prefix=true` prefixes each log line with its source so interleaved output stays attributable.

## 3.9 Collecting additional data — the evidence kit

Three `kubectl` commands plus a handful of cluster probes gather the rest of the evidence — the course's examples map straight onto the playbook below (note the `nai-nfs-storage` describe, issue 4's villain):

```bash
# display data about services, events, nodes, and so on
kubectl get events -n nai-system
kubectl get events -n nai-admin

# detailed information about a specified resource:
#   kubectl describe -n <namespace> <object type> [<object name>]
kubectl describe sc nai-nfs-storage
kubectl describe pod -n nai-system nai-db-*
kubectl describe pvc -n nai-system nai-db
kubectl describe deploy -n nai-system nai-db
kubectl describe deploy -n nai-system

# list information; -o yaml outputs the result as YAML:
#   kubectl get -n <namespace> <object type> [<object name>] -o yaml
kubectl get deploy -n nai-admin -o yaml
kubectl get deploy -n nai-admin nai-db -o yaml

# other data sources: services, nodes, cluster health
kubectl get nodes -o wide
kubectl get cs
kubectl get --raw='/readyz?verbose'
kubectl get --raw='/healthz?verbose'
kubectl get svc -n nai-system
kubectl get svc -n nai-admin
```

## 3.10 The common-issue playbook — seven failures you will meet

The course closes with seven real issues, each as Issue → Cause → Resolution. Notice the pattern before the detail: issues 1–3 are **install-time failures of the ingress stack** from chapter 01 (Istio, Knative, TLS/DNS); issues 4–7 are **run-time failures of the model-serving path** from chapter 02 (storage class, Hugging Face license, KServe, image pull credentials).

| # | Symptom | Root cause | Fix in one line |
|---|---|---|---|
| 1 | Deployment fails: `no matches for kind "VirtualService"` | Istio missing or its CRDs not applied — NAI needs **Istio ≥ 1.23.3** | Install/repair Istio via Helm; verify the `virtualservices.networking.istio.io` CRD |
| 2 | Fresh-install UI unreachable ("Unable to connect") | `knative-ingress-gateway` missing or misconfigured — Knative not installed | Install **Knative ≥ 1.17.0**; verify the gateway |
| 3 | UI: `PR_CONNECT_RESET_ERROR` / Secure Connection Failed | SSL certificate misconfiguration or DNS resolution problems | Align cert ↔ gateway hostname ↔ DNS ↔ URL |
| 4 | Model import: `Cluster storage not configured` | NFS storage class missing, not named `nai-nfs-storage`, or unavailable | Create the NFS SC or point `nai-core` at the custom name via `helm upgrade` |
| 5 | Hugging Face import: `Token unauthorized` | **Gated model** — license not accepted by the token's owner | Accept the license on the HF account, retry |
| 6 | Endpoint creation: `Error in kubernetes operation.` | CRD `inferenceservices.serving.kserve.io` missing — KServe not/partially installed | Install **KServe ≥ 0.14.0**, verify the CRD, retry |
| 7 | Endpoint creation: `Unable to pull runtime image with provided credentials` | Docker Hub access token expired or misconfigured | New token → update `imagePullSecret` → `helm upgrade nai-core` |

### Issue 1 — NAI deployment fails (Istio CRDs)

```text
Release "nai-core" does not exist. Installing it now.
Error: unable to build kubernetes objects from release manifest: resource mapping not found
for name: "nai-iep" namespace: "nai-system" from "":
no matches for kind "VirtualService" in version "networking.istio.io/v1beta1"
ensure CRDs are installed first
```

**Cause:** NAI requires **Istio v1.23.3 or later** on the Kubernetes cluster — either Istio is not installed, or the necessary Istio **Custom Resource Definitions (CRDs)** are missing or were not properly applied during installation.

**Resolution:** check whether Istio is installed — `kubectl get pods -n istio-system`. If not, install it:

```bash
export ISTIO_VERSION=1.24.1
helm repo add istio https://istio-release.storage.googleapis.com/charts --force-update
helm install istio-base istio/base -n istio-system --wait --set defaultRevision=default --create-namespace --version $ISTIO_VERSION
helm install istiod istio/istiod -n istio-system --wait --version $ISTIO_VERSION
helm install istio-ingressgateway istio/gateway -n istio-system --version $ISTIO_VERSION
```

If Istio *is* installed, verify the CRD: `kubectl get crd virtualservices.networking.istio.io` — **if this returns nothing, the CRD is missing**. Repair or reinstall with the `istio-base` line above (the course shows the expected output of exactly that repair).

### Issue 2 — Cannot access the NAI UI after a fresh installation

**Issue:** the browser shows "Unable to connect" or similar connection failures after a fresh install.

**Cause:** during NAI deployment a **VirtualService named `nai-iep`** delegates ingress traffic to the **`knative-ingress-gateway`**, managed by **Knative Serving** and deployed in the **`knative-serving` namespace** when Knative is installed. If that gateway is missing or misconfigured, ingress traffic is blocked and the UI is inaccessible.

**Resolution:** `kubectl get gateway knative-ingress-gateway -n knative-serving -o yaml`. If you get:

```text
Error from server (NotFound): namespaces "knative-serving" not found
```

then **Knative is not installed** — install **Knative version 1.17.0 or later**. If the gateway is present, verify that it is configured correctly.

### Issue 3 — Cannot access the NAI UI (SSL/DNS)

**Issue:** the browser reports a **Secure Connection Failed** error, often shown as `PR_CONNECT_RESET_ERROR`.

**Cause:** typically **SSL certificate misconfiguration or DNS resolution problems**.

**Resolution** — five checks, in order:

1. Verify the hostname in the SSL certificate: `openssl x509 -in ca.crt -noout -text | grep -E 'Subject:|DNS:'`
2. Ensure the certificate is **valid and not expired**.
3. Verify the hostname configured in the Knative ingress gateway: `kubectl get gateway -n knative-serving knative-ingress-gateway -o jsonpath={.spec.servers[0].hosts}` — it must **match the hostname in the SSL certificate**; on a mismatch, update the ingress gateway's configuration.
4. Obtain the Istio ingress gateway's external IP: `kubectl get svc -n istio-system istio-ingressgateway -o jsonpath={.status.loadBalancer.ingress[0].ip}`
5. Verify DNS with `dig <hostname>` — it must resolve to that external IP. Then access the NAI UI with the **correct hostname**: the URL must match the hostname in both the ingress gateway and the SSL certificate, otherwise the ingress gateway rejects the traffic.

### Issue 4 — Model import error (storage class)

**Issue:** model import fails with `Cluster storage not configured. Please contact admin.`

**Cause:** NAI requires an **NFS storage class** in the Kubernetes cluster for model downloads. One of three things is wrong: the NFS storage class is not configured in the cluster; the storage class is **not named `nai-nfs-storage`** and a custom name was not provided during deployment; or the configured storage class is misconfigured or unavailable.

**Resolution:** verify `nai-nfs-storage` exists; if not, configure an appropriate NFS storage class (see *Creating a Storage Class (Nutanix Files)* in the CSI Volume Driver documentation). If a custom storage class name is in use, point the Helm release at it:

```bash
helm upgrade nai-core ntnx-charts/nai-core --set defaultStorageClassName=<your-storage-class-name> --reuse-values -n nai-system
```

### Issue 5 — Hugging Face model import fails (gated model)

**Issue:** Hugging Face import fails; the `nai-iep-model-controller` pod logs:

```text
DEBUG events Token unauthorized to access Hugging Face Repo - meta-llama/Llama-2-13b-chat-hf
... "reason": "ModelProcessorJobFailed"
```

**Cause:** the model is a **gated model** on Hugging Face — its license terms must be accepted before access is granted, and the access token used by NAI is unauthorized because the license **has not been accepted by the token owner**.

**Resolution:** log in to Hugging Face with the account associated with the token used in NAI; navigate to the model page (e.g. **LLaMA 2 — `meta-llama/Llama-2-13b-chat-hf`**); read and accept the license terms; retry the import in NAI.

> [!warning] Service tokens
> If you're using a **service token** in NAI, ensure the **Hugging Face account that generated the token** has accepted the license — acceptance by another account doesn't help.

### Issue 6 — Endpoint creation fails with a generic error (KServe CRD)

**Issue:** endpoint creation fails with only the generic UI message `Error in kubernetes operation.` The real error is in the **`nai-api` pod**:

```text
E1004: the server could not find the requested resource (post inferenceservices.serving.kserve.io)
Log: failed to create endpoint with name llama3 in kubernetes for user with ID nai-8bbb8e66-…
```

**Cause:** NAI tries to create an **InferenceService** Kubernetes resource, but the cluster is missing the **CRD** for `inferenceservices.serving.kserve.io` — the **KServe controller** is not installed, or is misconfigured or partially installed.

**Resolution:** `kubectl get crd inferenceservices.serving.kserve.io`. If the server answers:

```text
Error from server (NotFound): customresourcedefinitions.apiextensions.k8s.io "inferenceservices.serving.kserve.io" not found
```

the CRD is missing and KServe is not installed — install **KServe version 0.14.0 or later** (official guide), verify the CRD, then retry the endpoint creation once the CRD is present and the KServe controller is running.

### Issue 7 — Endpoint creation fails with a specific message (image pull)

**Issue:** endpoint creation that **previously worked** starts failing with `Unable to pull runtime image with provided credentials`; describing the InferenceService shows:

```text
Revision "llama3-testing-predictor-00001" failed with message:
Unable to fetch image "docker.io/nutanix/nai-kserve-huggingfaceserver:e7295f58":
failed to resolve image to digest: GET https://auth.docker.io/token…
unexpected status code 401 Unauthorized: {"details":"incorrect username or password"}
```

**Cause:** the **Docker Hub access token** used to pull private images from the Nutanix repository has **expired**, or was incorrectly replaced or misconfigured.

**Resolution:**

1. Generate a new Docker Hub access token via the **Nutanix Support Portal**.
2. Export the current Helm values: `helm get values nai-core -n nai-system --all > current-values.yaml`
3. Update the **`imagePullSecret`** credentials in `current-values.yaml` — the `password` field takes the new access token:
   ```yaml
   imagePullSecret:
     credentials:
       email: <email>
       password: <new-access-token>
       registry: https://index.docker.io/v1/
       username: <your-username>
   ```
4. Apply and retry: `helm upgrade nai-core ntnx-charts/nai-core -n nai-system -f current-values.yaml`

> [!important] Playbook numbers to memorize
> - **Istio ≥ v1.23.3** required (the course resolution installs `1.24.1`) · **Knative ≥ 1.17.0** · **KServe ≥ 0.14.0**
> - Required names: storage class **`nai-nfs-storage`**, VirtualService **`nai-iep`**, gateway **`knative-ingress-gateway`** in namespace **`knative-serving`**, CRD **`inferenceservices.serving.kserve.io`**, Helm release **`nai-core`** in namespace **`nai-system`**.

## 3.11 What next?

That's the whole course. To receive **completion credit**, complete the quiz after this module: close the module and, in the NAI course in Nutanix University, select the item called **Final Assignment - NAIA**. To go deeper on NAI, the course points at four resources: the **NAI documentation**, a hands-on **Test Drive** of NAI, the **GPT-in-a-box Validated Design**, and the **NAI FAQs**.

## Key takeaways

- NAI's observability stack = a **Prometheus instance + service monitors** (inference endpoint server, node exporter, …); metrics cover inference request **count/latency**, CPU and memory (cluster + per node), GPU utilization/memory and GPU **count/used count** (cluster + per node).
- Dashboard widgets: **Endpoint Summary** (endpoints by status), **Infrastructure Summary** (endpoint health + memory/CPU/disk/GPU), **API Requests Summary/Trend**, **Endpoints (Top 5)**, **API Keys (Top 5)** — and the GPU count can be wrong if the **GPU operator pods** are unhealthy.
- **Infrastructure Usage and Health** shows cluster or per-node metrics for the **last 15 minutes / 1 hour / 24 hours**; **Service Health** goes Critical only on infrastructure failures (unhealthy endpoint pods, Istio gateway down) — never on user-induced errors like bad API keys; the **Nodes table** summarizes compute/memory utilization for all nodes.
- **Audit Events** filter by **entity type, action, and user**; actions are `create/delete/log in/log out/reset password/update`; entity types include API key, cluster config, endpoint, Hugging Face token, model, NVIDIA NGC personal key, user.
- The performance triage funnel: **resource metrics → audit context (hibernation/reactivation) → endpoint details page → logs**.
- Log pipeline: **Fluent Bit → Fluentd → Loki → Grafana**; collect with label selectors in `nai-system`, but the `nai-iep-model-controller-*` job pod and `nai-admin` model pods have **no consistent name or label** — list pods first.
- Evidence kit: `kubectl get events`, `kubectl describe`, `kubectl get -o yaml`, plus `readyz`/`healthz` raw probes, `get nodes -o wide`, `get svc`.
- Playbook magnets: **Istio ≥ 1.23.3, Knative ≥ 1.17.0, KServe ≥ 0.14.0**, storage class `nai-nfs-storage`; gated HF models need license acceptance; a 401 on image pull means the Docker Hub token in `imagePullSecret` expired.

## Test yourself (course knowledge checks)

1. **An administrator is looking for a quick summary of the status of all endpoints in a cluster — how many endpoints the cluster has, and how many are active, failed, pending, and hibernated. Is there a way to determine this at a glance?**
   - ✅ Yes, using the **Endpoints Summary widget** of the main NAI dashboard
   - ☐ Yes, using the Endpoint Status widget of the Endpoints dashboard
   - ☐ Yes, using the Cluster Summary widget of the main NAI dashboard
   - ☐ Yes, using the Summary chart of the Endpoints dashboard

   *The endpoint-by-status counts live on the main dashboard's Endpoints Summary widget.*

2. **An administrator wants an overview of service health for their NAI deployment as well as a summary of CPU, memory, disk, and GPU usage. Is there a way to quickly obtain this?**
   - ☐ Yes, from the Cluster Summary widget of the main NAI dashboard
   - ☐ Yes, from the Analysis page of the Audit and Metrics menu
   - ✅ Yes, from the **Infrastructure Summary widget** of the main NAI dashboard
   - ☐ Yes, from the Infrastructure Summary dashboard in the Admin Configuration menu

   *The Infrastructure Summary widget shows the health of all active inference endpoints plus memory, CPU, disk usage and GPU count.*

3. **An administrator is compiling a report on inference endpoints and needs the most frequently accessed and used endpoint, and the number of requests it has handled. Can this be obtained quickly from the NAI GUI?**
   - ☐ Yes, from the Inference Requests (Top 5) widget on the main dashboard of NAI
   - ✅ Yes, from the **Endpoints (Top 5) widget** on the main dashboard of NAI
   - ☐ Yes, from the Audit Events page, using the "Endpoint" entity type as a filter
   - ☐ No

   *Endpoints (Top 5) lists the five most-used endpoints and the number of requests they have handled.*

4. **An admin investigating unusual activity wants to review which users logged into and out of NAI on certain dates and times. Is there a quick way in the NAI GUI?**
   - ☐ Yes, export Kubernetes cluster logs from NAI — login details are listed there
   - ☐ Yes, generate a report from the audit events tab and search for the required information
   - ✅ Yes, **filter the Audit Events page** using the **user, log in, and log out** options
   - ☐ No

   *The Audit Events page filters by entity type, action, and user — "user" plus "log in"/"log out" reconstructs the login history.*

5. **An administrator wants to review the compute and memory utilization for all nodes in the cluster. Does NAI have a GUI summary view for this?**
   - ☐ No — metrics must be viewed per node via the Cluster drop-down menu on the Infrastructure Usage and Health page
   - ☐ No — NAI does not display metrics in the GUI; they are exported to a separate Prometheus instance in NKP
   - ✅ Yes — the **Infrastructure Usage and Health page has a Nodes table** displaying a summary of compute and memory utilization
   - ☐ Yes — the Analysis dashboard in NAI allows custom metric charts for compute and memory per node

   *The Nodes table lists each node's ID, GPUs in use, and a compute/memory utilization summary — all nodes at once.*

---

That's the course done. NAIA ends with its **ungraded final assignment** (the **Final Assignment - NAIA** item in Nutanix University — required for completion credit) and a feedback survey; the follow-on is the **NCP-AI 6.10** certification, for which this course is officially paired with the *NCP-AI Exam Readiness* and *Practice Exam* courses. For revision, the whole track — install, populate, operate — hangs off the index at [[Nutanix/NAIA/NAIA|Nutanix NAIA]]; run all three chapters' *Test yourself* sets (20 questions total) as a full practice pass before booking the exam.
