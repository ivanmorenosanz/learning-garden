---
tags: [azure, az-104, networking, load-balancer, application-gateway, waf]
created: 2026-10-21
updated: 2026-11-24
source:
  - AZ-104 course modules 32.01–32.03, 33.01–33.03, 37.01
  - https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
  - https://learn.microsoft.com/en-us/azure/application-gateway/overview
  - https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview
---

# 06 — Load balancing: Load Balancer and Application Gateway

> Up: [[AZ-104|AZ-104 index]] · Theme: [[AZ-104#Theme 5 — Virtual networking|Networking]]

**In one sentence:** Azure Load Balancer distributes **TCP/UDP** flows at layer 4, while Application Gateway terminates **HTTP(S)** at layer 7 with URL routing, TLS and WAF.

## 1. Choose the right front door

| Service | Layer | Scope | Best for |
|---|---|---|---|
| **Azure Load Balancer** | L4 (TCP/UDP) | Regional | Any TCP/UDP workload, high throughput, low latency |
| **Application Gateway** | L7 (HTTP/S) | Regional | Web apps, URL routing, TLS termination, WAF |
| **Azure Front Door** | L7 (HTTP/S) | Global | Global acceleration, CDN, WAF, failover |
| **Traffic Manager** | DNS | Global | DNS-based routing (no proxy) |
| **Azure Virtual WAN** | Network | Global | Branch/hub connectivity, not app LB |

Rule of thumb:

- Need **TCP/UDP**, non-HTTP, or extreme performance → **Load Balancer**.
- Need **paths/hosts/TLS/WAF** in one region → **Application Gateway**.
- Need **global HTTP** acceleration and failover → **Front Door**.
- Need **DNS-only** global distribution → **Traffic Manager**.

## 2. Azure Load Balancer

### Components

| Component | What it is |
|---|---|
| **Frontend IP** | Public or private IP clients connect to |
| **Backend pool** | NICs, IPs, or VMSS instances |
| **Health probe** | TCP/HTTP/HTTPS check every few seconds |
| **Load-balancing rule** | Frontend + port + protocol + backend port + probe |
| **Inbound NAT rule** | Port forwarding to a specific VM (e.g. RDP) |
| **Outbound rule** | SNAT for backend internet access |

```mermaid
flowchart LR
  C["Clients"] --> FE["Frontend IP :443"]
  FE --> R["LB rule"]
  R --> B1["VM 1"]
  R --> B2["VM 2"]
  R --> B3["VM 3"]
  P["Health probe"] -.-> B1
  P -.-> B2
  P -.-> B3
```

### SKU

| SKU | Status | Notes |
|---|---|---|
| **Basic** | **Retired 30 September 2025** | No new deployments |
| **Standard** | Current | Static IP, secure by default, zones, HA ports, outbound rules, 99.99% SLA |
| **Gateway** | For NVAs | Chained to gateway load balancers |

Standard LB is **closed by default**: you need an NSG rule to allow inbound traffic. Basic was open by default.

### Distribution and session persistence

| Mode | Hash | Persistence |
|---|---|---|
| **5-tuple (default)** | Source IP, source port, dest IP, dest port, protocol | None |
| **3-tuple** | Source IP, dest IP, protocol | Client IP + protocol |
| **2-tuple** | Source IP, dest IP | Client IP |

If an app needs sticky sessions, set **Client IP** persistence (2-tuple). For stateless HTTP, keep the default and store state externally.

### Health probes

- Protocol: TCP, HTTP, HTTPS.
- Source IP: **168.63.129.16** (Azure platform) — allow it in NSGs/firewalls.
- Interval, threshold, port.
- A failed probe removes the instance from rotation.
- HTTP probes can check a path (e.g. `/health`) and status code.

> [!warning] The repeated load-balancer trap
> Standard LB is secure by default, but a custom **Deny all inbound** rule with a priority lower than `65001` can also block the platform health probe. If every backend is unhealthy, inspect the probe path/port **and** the subnet/NIC NSG for a rule that denies `AzureLoadBalancer` or `168.63.129.16`. Deleting or narrowing that deny rule restores probe traffic; changing session persistence or adding a public IP to the backend does not (dump Q024/Q336/Q358/Q363).

### HA ports and outbound

- **HA Ports** (internal Standard LB): load-balance all ports for active/active NVAs.
- **Outbound rules**: explicit SNAT port allocation for backend VMs; useful when VMs have no public IP.
- **Floating IP**: allows the backend to see the original destination IP (Direct Server Return), used for SQL AlwaysOn.

```bash
az network public-ip create -g rg-shop-prod -n pip-lb --sku Standard --allocation-method Static

az network lb create \
  --resource-group rg-shop-prod \
  --name lb-web \
  --sku Standard \
  --public-ip-address pip-lb \
  --frontend-ip-name fe-web \
  --backend-pool-name be-web

az network lb probe create \
  --resource-group rg-shop-prod \
  --lb-name lb-web \
  --name probe-http \
  --protocol Http \
  --port 80 \
  --path /health

az network lb rule create \
  --resource-group rg-shop-prod \
  --lb-name lb-web \
  --name rule-http \
  --protocol Tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name fe-web \
  --backend-pool-name be-web \
  --probe-name probe-http

# Add a VM NIC to the pool
az network nic ip-config address-pool add \
  --resource-group rg-shop-prod \
  --nic-name nic-web01 \
  --ip-config-name ipconfig1 \
  --lb-name lb-web \
  --address-pool be-web
```

Internal LB: use `--private-ip-address` on the frontend and a private subnet. No public IP.

## 3. Application Gateway

### Components

| Component | What it does |
|---|---|
| **Frontend IP** | Public or private |
| **Listener** | Port + protocol + host name (HTTP/HTTPS) |
| **Routing rule** | Binds listener → backend pool + HTTP settings |
| **Backend pool** | VMs, VMSS, App Service, IP/FQDN |
| **HTTP settings** | Backend port/protocol, cookie affinity, connection draining, timeouts |
| **Health probe** | Custom path/host/status codes |
| **WAF policy** | OWASP rules, bot protection, custom rules |

### Routing

- **Basic**: all requests → one backend pool.
- **Path-based**: `/images/*` → image pool; `/api/*` → API pool.
- **Multi-site**: `shop.contoso.com` and `blog.contoso.com` on one gateway.
- **Redirect**: HTTP → HTTPS, or `old.contoso.com` → `new.contoso.com`.
- **Rewrite**: change URL/headers.

```bash
az network application-gateway create \
  --resource-group rg-shop-prod \
  --name agw-web \
  --location westeurope \
  --sku WAF_v2 \
  --capacity 2 \
  --vnet-name vnet-shop-prod \
  --subnet appgw \
  --public-ip-address pip-agw \
  --frontend-port 443 \
  --http-settings-port 80 \
  --http-settings-protocol Http \
  --servers 10.10.2.4 10.10.2.5
```

Add a path-based rule in the portal: **Rules → Add → Path-based**, then map `/api/*` to the API pool and `/images/*` to the images pool. Each path needs a backend pool + HTTP setting.

### TLS and WAF

- **SSL termination** at the gateway; optional **end-to-end TLS** to the backend.
- **SNI** for multiple certificates on one listener.
- **WAF_v2**: OWASP Core Rule Set, bot protection, custom rules, exclusion lists.
- **Autoscale**: min/max capacity (v2).
- **Zone redundancy**: v2 across zones.

> [!warning] 502 Bad Gateway
> Application Gateway returns 502 when the backend is unreachable or unhealthy. Check: health probe path/status, NSG between gateway subnet and backend, backend listening on the configured port, TLS certificate/host header, and whether the backend FQDN resolves. Use **Backend health** in the portal.

## 4. Decision examples

| Scenario | Choice |
|---|---|
| SQL Server AlwaysOn listener (TCP 1433) | Internal **Standard Load Balancer** (floating IP) |
| Multi-tenant SaaS with host-based routing | **Application Gateway** (multi-site) + WAF |
| Global web app with failover | **Front Door** + WAF |
| UDP game server | **Load Balancer** |
| Simple DNS round-robin across regions | **Traffic Manager** |
| gRPC/HTTP2 | **Application Gateway** (v2) or Front Door |

## 5. Troubleshooting

| Symptom | Check |
|---|---|
| All backends unhealthy | Probe port/path, NSG, guest firewall, app listening |
| 502 from App Gateway | Backend health, host header, TLS, timeout |
| Some clients stick to one VM | Session persistence / 5-tuple hash |
| No outbound internet from VMs | Outbound rule/SNAT, NAT gateway, public IP |
| LB not reachable | Standard LB is closed by default — add NSG allow |
| HTTPS fails | Certificate binding, SNI, TLS version, backend protocol |

## Exam traps

| Trap | Reality |
|---|---|
| "Load Balancer terminates TLS." | No; it is L4. App Gateway does TLS termination. |
| "Basic LB is fine for new deployments." | Retired 30 Sep 2025. |
| "Standard LB is open by default." | Closed; NSG rules are required. |
| "App Gateway is global." | Regional; Front Door is global. |
| "Traffic Manager proxies traffic." | It returns DNS answers; traffic flows directly. |
| "Health probes come from the client." | They come from `168.63.129.16`. |
| "Session persistence is always on." | Default 5-tuple has no persistence. |
| "WAF is a separate gateway." | WAF is a SKU/feature of App Gateway or Front Door. |

## Exercises

### Exercise 1 — Choose a service
A web app needs `/api` and `/images` routed to different pools, TLS termination, and OWASP protection. Which service and SKU?

> [!success]- Solution
> **Application Gateway WAF_v2** with path-based routing, an HTTPS listener, TLS certificates, and a WAF policy. If global presence is needed, put **Front Door** in front (or use Front Door alone with origin groups). A standard Load Balancer cannot do path routing or WAF.

### Exercise 2 — SQL AlwaysOn
Two SQL VMs need a single internal listener on 1433 that preserves the server's IP. What do you configure?

> [!success]- Solution
> An **internal Standard Load Balancer** with a private frontend, a backend pool containing both SQL VMs, a TCP 1433 rule with **floating IP enabled**, and a health probe on 1433 (or the SQL health endpoint). Configure the AlwaysOn availability group listener to use the LB frontend IP. No public IP.

### Exercise 3 — 502 debugging
After adding a second backend, half the requests return 502. What is the likely cause?

> [!success]- Solution
> The new backend is failing the health probe (wrong port/path, NSG, guest firewall, app not started, TLS/host header mismatch). App Gateway removes unhealthy backends, but during the transition you may see 502s. Check **Backend health**, fix the probe/app, and confirm the backend responds on the configured HTTP setting.

### Exercise 4 — Sticky sessions
Users lose their cart when the load balancer switches VMs. How do you fix it without changing the app?

> [!success]- Solution
> Configure **client IP affinity** (2-tuple) on the LB rule, or **cookie-based affinity** on Application Gateway. Better long-term: externalise session state to Redis/Cosmos DB so the app is stateless and any backend can serve any request. Sticky sessions complicate scaling and failover.

## References

- [Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview)
- [Load Balancer SKUs](https://learn.microsoft.com/en-us/azure/load-balancer/skus)
- [Health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview)
- [Application Gateway overview](https://learn.microsoft.com/en-us/azure/application-gateway/overview)
- [Application Gateway routing](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-http-settings)
- [WAF](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview)
- [Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-overview)
- [Traffic Manager](https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-overview)
- [Load balancing decision guide](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)
