---
tags: [azure, az-104, compute, app-service, paas, deployment-slots]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 22.01, 23.01–23.02, 26.01
  - https://learn.microsoft.com/en-us/azure/app-service/overview
  - https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
  - https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots
---

# 03 — Azure App Service

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 4 — Compute|Compute]]

**In one sentence:** App Service is a PaaS platform that runs your web app, API or container on Microsoft-managed servers, with a **plan** that defines the hardware, scale and feature set.

## 1. Plan vs app

```
App Service plan  =  the servers (SKU, region, OS, scale)
   ├── App 1  (web)
   ├── App 2  (api)
   └── App 3  (staging slot)
```

- The **plan** is the unit of billing and scaling.
- Apps in the same plan share CPU/RAM/disk; one noisy app can affect the others.
- All apps in a plan must be in the same **region** and **OS** (Windows or Linux).
- You can scale the plan up (bigger SKU) or out (more instances).
- You can put apps in separate plans to isolate performance/cost.

## 2. Tiers

| Tier | Workload | Disk | Autoscale | Slots | Max instances |
|---|---|---|---|---|---|
| **Free (F1)** | Dev/test | 1 GB | No | 0 | 1 |
| **Shared (D1)** | Dev/test | 1 GB | No | 0 | 1 |
| **Basic (B1–B3)** | Dedicated dev/test | 10 GB | No | 0 | 3 |
| **Standard (S1–S3)** | Production | 50 GB | Yes | 5 | 10 |
| **Premium (P0v3–P3v3)** | High scale/performance | 250 GB | Yes | 5–20 | 30 |
| **Isolated (I1v2–I6v2)** | Security/isolation (ASE) | 1 TB | Yes | 20 | 100 |

> [!warning] Free/Shared limits
> No custom domain, no custom TLS binding, no deployment slots, no backup and no autoscale. The default `*.azurewebsites.net` hostname still has platform TLS. Fine for a demo, but not for production.

## 3. Runtime stacks

| OS | Stacks |
|---|---|
| **Windows** | .NET, .NET Core, ASP.NET, Java, Node.js, PHP, Python (some via containers) |
| **Linux** | .NET, Java, Node.js, Python, PHP, Ruby, Go (custom container) |

Deployment models:

- **Code** — zip deploy, GitHub Actions, Azure DevOps, local Git, FTP.
- **Container** — pull from ACR, Docker Hub, or a private registry.
- **Static Web Apps** — separate service for static front ends with GitHub integration.

## 4. Create an app

Portal: **App Services → Create → Web App** → RG, name (globally unique, `*.azurewebsites.net`), publish (code/container), runtime, OS, region, plan, networking, monitoring, tags.

CLI:

```bash
# Create a Linux plan and app
az appservice plan create \
  --name asp-shop-prod \
  --resource-group rg-shop-prod \
  --location westeurope \
  --is-linux \
  --sku S1

az webapp create \
  --name app-shop-prod-001 \
  --resource-group rg-shop-prod \
  --plan asp-shop-prod \
  --runtime "NODE:20-lts"

# Deploy a zip
az webapp deployment source config-zip \
  --resource-group rg-shop-prod \
  --name app-shop-prod-001 \
  --src .\app.zip
```

## 5. Deployment slots

Slots are live apps with their own hostname, config and content, running on the same plan.

- **Standard or higher** required.
- Typical flow: deploy to `staging` → warm up → **swap** with `production`.
- Swap is near-instant because the platform switches the hostnames.
- **Slot-specific settings** (e.g. connection strings, app settings) stay with the slot and do not swap.
- **Traffic routing** can send a percentage of production traffic to a slot for canary testing.
- **Swap with preview** lets you validate the target configuration before completing.
- Rolling back = swap back.

```bash
az webapp deployment slot create \
  --resource-group rg-shop-prod \
  --name app-shop-prod-001 \
  --slot staging

az webapp deployment slot swap \
  --resource-group rg-shop-prod \
  --name app-shop-prod-001 \
  --slot staging \
  --target-slot production
```

> [!tip] Expert corner — warm-up
> Enable **Auto Swap** only after configuring warm-up. A cold .NET/Java app can take 30+ seconds to start; if the slot isn't warmed, users hit errors right after the swap. Use the app's health endpoint and `WEBSITE_SWAP_WARMUP_PING_PATH`.

## 6. Custom domains and TLS

| Record | Where | Purpose |
|---|---|---|
| **CNAME** | `www` → `app.azurewebsites.net` | Subdomain mapping |
| **A** | apex → app's inbound IP | Apex/root domain |
| **TXT** | `asuid.<domain>` → verification ID | Proves domain ownership |

Steps:

1. Add the custom domain in **Custom domains**.
2. Create the CNAME/A + TXT records at your DNS provider.
3. Validate.
4. Bind a certificate:
   - **App Service managed certificate** — free, auto-renewed, Standard+; no wildcard.
   - **App Service Certificate** — purchased/managed via Azure.
   - **Bring your own** — PFX or Key Vault reference.
5. Enforce **HTTPS only**, set **minimum TLS 1.2**, enable **HSTS**.

For a Key Vault certificate, the App Service **managed identity** needs `Key Vault Secrets User` on the vault, and the vault must be reachable through the app's networking path. Create the certificate resource from the Key Vault certificate secret URI, then bind it to the custom hostname. Key Vault rotation alone does not replace the App Service certificate automatically unless you use a supported certificate source/rotation configuration — monitor expiry and reimport/rebind as required (dump Q047/Q146).

> [!warning] Apex verification record
> Current App Service custom-domain validation commonly adds a TXT record named **`asuid`** at the zone apex and **`asuid.<subdomain>`** for a subdomain. Always use the exact token/name shown by the portal; older material sometimes omits the subdomain prefix (dump Q030/Q552).

```bash
az webapp config hostname add \
  --resource-group rg-shop-prod \
  --webapp-name app-shop-prod-001 \
  --hostname www.contoso.com
```

## 7. Networking

| Direction | Feature | Purpose |
|---|---|---|
| **Inbound** | Access restrictions | Allow/deny by IP, service tag, or VNet |
| **Inbound** | Private endpoint | Private IP in your VNet; disable public access |
| **Inbound** | App Service Environment | Fully isolated, injected into a VNet |
| **Outbound** | Regional VNet integration | App reaches private resources in a VNet |
| **Outbound** | Hybrid Connections | Reach on-prem via relay (no VPN) |
| **Outbound** | NAT gateway | Predictable egress IP |

> [!warning] VNet integration is outbound only
> Regional VNet integration lets the app **call into** the VNet. It does **not** let clients reach the app privately — that requires a **private endpoint** or an ASE. A common exam trap.

## 8. Scaling

| Method | What it does |
|---|---|
| **Scale up** | Change the plan SKU (more CPU/RAM/features) |
| **Scale out** | Increase instance count (manual or autoscale) |
| **Autoscale** | Rules based on CPU, memory, queue, HTTP requests, schedule |
| **Automatic scaling** | Platform-managed (Premium v2/v3 and later, where available) |

Autoscale rules are set on the **plan**, not the app. All apps in the plan scale together.

### Worked autoscale timeline

Assume 2 instances, min 2, max 6, rule `CPU > 70% average over 10 minutes → add 1`, evaluation every minute, cooldown 5 minutes:

1. CPU crosses 70% at 09:00, but the rule cannot fire until the 10-minute window is satisfied.
2. At about 09:10, scale-out adds one instance (2 → 3).
3. The 5-minute cooldown prevents another scale action until about 09:15, even if CPU is still high.
4. If the condition remains true after cooldown, the next evaluation can add another instance, up to max 6.
5. Scale-in uses its own threshold/window (for example CPU < 30% for 20 minutes → remove 1) and scale-in policy.

The three timers answer different questions: **metric window** = how much history is evaluated; **evaluation frequency** = how often Azure checks; **cooldown** = how long to wait after an action. Dump Q045/Q326/Q525/Q560 test arithmetic with these timers, not just the rule text.

## 9. Backup and restore

- Requires **Standard** tier or higher.
- Backs up app content + configuration to a **storage account** (container).
- Optional database backup (connection string).
- Manual or scheduled; retention can be custom.
- You can include/exclude paths and choose whether to include linked databases. The `_backup.filter` file in the app root controls included/excluded folders.
- Restore to the same app or a new app/slot; restoring can overwrite the target app content.
- Slot backup is configured from the slot and restores to a target you choose; slot-specific settings are not interchangeable with production settings.

```bash
az webapp config backup create \
  --resource-group rg-shop-prod \
  --webapp-name app-shop-prod-001 \
  --container-url "<SAS URL>"
```

> [!tip] Dump links
> Q481 tests slot-backup retention, Q524 tests backup filtering, and Q549 tests restore targets. The plan to remember is: **backup is an App Service feature (Standard+), not Azure Backup in a Recovery Services vault**.

## 10. Monitoring and operations

| Tool | Use |
|---|---|
| **Application Insights** | Requests, dependencies, exceptions, performance |
| **Metrics** | CPU, memory, requests, response time, HTTP errors |
| **Log stream** | Live application logs |
| **Diagnostic settings** | Ship logs to Log Analytics/storage/Event Hub |
| **Health check** | Platform removes unhealthy instances |
| **Always On** | Keeps the app warm (Basic+; prevents idle unload) |
| **Kudu** | Advanced tools: process explorer, console, deployment logs |
| **App Service diagnostics** | Guided troubleshooting |

## 11. CI/CD

**Deployment Center** supports GitHub, Azure Repos, Bitbucket, local Git, and container registries. For GitHub it generates a workflow; for Azure DevOps a pipeline. Use slots for blue/green and keep secrets in Key Vault references or app settings (not code).

```yaml
# GitHub Actions sketch
- uses: azure/webapps-deploy@v3
  with:
    app-name: app-shop-prod-001
    slot-name: staging
    package: .
```

## Exam traps

| Trap | Reality |
|---|---|
| "Each app has its own plan." | Apps share a plan; the plan is the scale/billing unit. |
| "Free tier supports custom domains." | No. Custom domain/TLS require Basic or higher (managed cert Standard+). |
| "Deployment slots are available on Basic." | Standard or higher. |
| "VNet integration lets inbound traffic reach the app." | It is outbound only; use private endpoint/ASE for inbound. |
| "Slot swap moves app settings." | Slot-specific settings stay; others swap. |
| "App Service backup works on Free." | Standard+ and a storage account are required. |
| "A managed certificate supports wildcards." | App Service managed certificates do not support wildcards. |
| "Scaling the app scales only that app." | Scaling is per plan; all apps in the plan scale. |

## Exercises

### Exercise 1 — Choose a plan
A production API needs 3 deployment slots, autoscale to 8 instances, daily backups and a custom domain with TLS. Which tier minimum?

> [!success]- Solution
> **Standard (S1)** minimum: 5 slots, autoscale to 10 instances, backup, custom domains and TLS. If it needs more than 10 instances or heavier CPU, move to **Premium v3**. Free/Shared/Basic lack slots/autoscale/backup.

### Exercise 2 — Blue/green deploy
You must release with zero downtime and the ability to roll back in under a minute. Design the process.

> [!success]- Solution
> Create a `staging` slot (Standard+), configure slot-specific connection strings, deploy to staging, warm up via health endpoint, run smoke tests, then **swap** staging ↔ production. Rollback = swap back. Use traffic routing (e.g. 10%) for canary validation before the full swap. Keep the previous version in the slot until confidence is high.

### Exercise 3 — Private access
An app must call an internal API on a private IP in a VNet, and must not be reachable from the internet. What two features?

> [!success]- Solution
> **Regional VNet integration** for outbound calls to the private API, and a **private endpoint** (with public access disabled) for inbound private access to the app. Add Private DNS for the app's `privatelink.azurewebsites.net` name. Alternatively, use an **App Service Environment v3** for full isolation.

### Exercise 4 — Domain verification
A custom apex domain (`contoso.com`) fails validation. What records do you need?

> [!success]- Solution
> An **A record** at the apex pointing to the app's inbound IP, plus a **TXT record** at `asuid.contoso.com` with the verification ID from the portal. For a subdomain (`www`), a **CNAME** to `app.azurewebsites.net` plus the `asuid.www` TXT record. DNS propagation can take time; verify with `nslookup`.

## References

- [App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview)
- [App Service plans](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)
- [Deployment slots](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)
- [Custom domains](https://learn.microsoft.com/en-us/azure/app-service/manage-custom-dns-name)
- [TLS/SSL](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-bindings)
- [Networking](https://learn.microsoft.com/en-us/azure/app-service/networking-features)
- [Backup](https://learn.microsoft.com/en-us/azure/app-service/manage-backup)
- [Autoscale](https://learn.microsoft.com/en-us/azure/app-service/manage-automatic-scaling)
- [App Service Environment](https://learn.microsoft.com/en-us/azure/app-service/environment/overview)
