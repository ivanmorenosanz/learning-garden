---
tags: [az-104, exam-dump]
domain: "03_Compute"
topic: "App Service plans and web apps"
questions: 36
entries: 33
qnums: [30, 45, 47, 55, 103, 126, 155, 167, 168, 172, 183, 186, 212, 217, 229, 236, 265, 268, 290, 320, 326, 425, 463, 465, 481, 496, 524, 525, 538, 544, 549, 552, 560]
created: 2026-10-25
source:
  - Microsoft Azure Administrator.AZ-104.PremiumDumps.2026-03-31.606q.vcex (decrypted)
  - Answer verification: independent review against Microsoft Learn docs
---

# App Service plans and web apps

**33 questions** · Dump Q30–Q560 · Study tip: cover the answer, pick one, then check the reasoning.

---

## Q030 - App Service Standard TXT verification

You need to configure a new Azure App Service app named WebApp1. The solution must meet the following requirements:
- WebApp1 must be able to verify a custom domain name of app.contoso.com.
- WebApp1 must be able to automatically scale up to eight instances.
- Costs and administrative effort must be minimized.
Which pricing plan should you choose, and which type of record should you use to verify the domain? To answer, select the appropriate options in the answer area. NOTE: Each correct answer is worth one point.

![[392_232148a6-9140-408b-839b-ea5a8ef5660e.png]]

**Pricing plan: Standard.** App Service **autoscaling** (scale out to N instances) requires **Standard tier or higher**; Basic is limited to **3 instances** and doesn't support autoscale, and Free/Shared run on shared infrastructure without scale-out or SLA. Standard supports up to 10 instances (enough for the required 8) and is the cheapest tier that meets the requirement.
**Record type: TXT.** Custom-domain verification in App Service uses the domain-ownership **TXT record** (`asuid.app.contoso.com`), which Azure App Service uses to validate you own the domain before mapping it.

- https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
- https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain

---

## Q045 - autoscale rule max instances

You have an Azure App Service app named App1 that contains two running instances.

You have an autoscale rule configured as shown in the following exhibit.

![[422_102f160d-a4ec-41df-9ae7-47e31c11311a.png]]

For the Instance limits scale condition setting, you set Maximum to 5.
During a 30-minute period, App1 uses 80 percent of the available memory.
What is the maximum number of instances for App1 during the 30-minute period?

- **A.** 2
- **B.** 3
- **C.** 4
- **D.** 5

**D.** 5
**Why:** The rule scales **out** (Increase count by **1**) when average Memory Percentage is **greater than 70** over a **15-minute** duration, with a **5-minute cool-down**. With memory sustained at 80% for 30 minutes, autoscale evaluates repeatedly and can add one instance after each 5-minute cool-down: 2 → 3 → 4 → 5. The instance-limit **Maximum of 5** is reached but not exceeded — autoscale never violates the configured limit.

- **A. 2** — the start count; the scale-out rule (80% > 70% for 15+ minutes) definitely triggers.
- **B. 3** — autoscale continues scaling after the 5-minute cool-down as long as the threshold keeps breaching.
- **C. 4** — there is enough time (30 min > 15 min initial trigger + two 5-min cool-downs) for a third scale-out to reach the maximum.

- https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-understanding-settings

---

## Q047 - app service key vault certificate

You have an Azure AD tenant named contoso.com.
You have an Azure subscription that contains an Azure App Service web app named App1 and an Azure key vault named KV1. KV1 contains a wildcard certificate for contoso.com.
You have a user named user1@contoso.com that is assigned the Owner role for App1 and KV1.
You need to configure App1 to use the wildcard certificate of KV1.
What should you do first?

- **A.** Create an access policy for KV1 and assign the Microsoft Azure App Service principal to the policy.
- **B.** Assign a managed user identity to App1.
- **C.** Configure KV1 to use the role-based access control (RBAC) authorization system.
- **D.** Create an access policy for KV1 and assign the policy to User1.

**B.** Assign a managed user identity to App1.
**Why:** To import/use a Key Vault certificate in App Service, the web app must be granted access to the vault through a **managed identity**; the identity then needs **Get** permission on the certificate (via access policy or Key Vault RBAC). This is the documented prerequisite — App Service pulls the Key Vault certificate on behalf of the app using the app's managed identity, so creating the identity is the **first** step.

- **A.** Assigning the *Microsoft Azure App Service* principal an access policy is the legacy pattern; the supported flow is App1's own managed identity with Get permission on the certificate.
- **C.** Switching KV1's authorization to RBAC doesn't by itself give App1 access to the certificate — you would still need a managed identity, and access-model choice is not the first step.
- **D.** User1 is already **Owner** of KV1; granting User1 another access policy doesn't help because it is App1's process (not the user's) that must read the certificate.

- https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-certificate
- https://learn.microsoft.com/en-us/azure/key-vault/general/tutorial-net-create-vault-azure-web-app

---

## Q055 - minimum app service plans

You plan to create the Azure web apps shown in the following table.

![[431_569b8b86-f247-49b6-b519-81fba18a05cb.png]]

What is the minimum number of App Service plans you should create for the web apps?

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**B.** 2
**Why:** All apps sharing an App Service plan must run in the same region **and on the same operating system**. Here, **ASP.NET v4.8 (WebApp2) is Windows-only** and **Python 3.11 (WebApp4) is Linux-only**, so at least two plans are required: one **Windows** plan (WebApp1/.NET 6, WebApp2/ASP.NET v4.8, WebApp3/PHP 8.1 — all three runtimes are available on Windows) and one **Linux** plan (WebApp4, plus WebApp1/WebApp3 could alternatively run there).

- **A. 1** — impossible: a single plan is tied to one OS, which cannot host both ASP.NET v4.8 (Windows-only) and Python (Linux-only).
- **C. 3 / D. 4** — more than needed; .NET 6 and PHP 8.1 are cross-platform runtimes that coexist on the same Windows (or Linux) plan as the other apps.

> [!info]- Also appears as **Q506** (identical wording). Same answer.

- https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
- https://learn.microsoft.com/en-us/azure/app-service/overview

---

## Q103 - webapp-vnet-integration

You have an Azure subscription that contains the virtual networks shown in the following table.

![[50_4cdfa42e-4b54-457f-aa82-eb9517242b64.png]]

| Name | Subnet | Subnet-associated NSG | Peered with |
|---|---|---|---|
| VNet1 | Subnet1 | NSG1 | VNet2 |
| VNet2 | Subnet2 | NSG2 | VNet1 |

The subscription contains the virtual machines shown in the following table.

![[51_2ba01078-2839-4748-8abc-344372be1082.png]]

| Name | Connected to |
|---|---|
| VM1 | Subnet1 |
| VM2 | Subnet2 |

The subscription contains the Azure App Service web apps shown in the following table.

![[453_0c21082f-ac5f-4f4e-8b48-1f9084c3e114.png]]

| Name | Description |
|---|---|
| WebApp1 | Uses the Premium pricing tier and has virtual network integration with VNet1 |
| WebApp2 | Uses the Isolated pricing tier and is deployed to Subnet2 |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.
NOTE: Each correct selection is worth one point.

**Row 1 = Yes, Row 2 = No, Row 3 = Yes.**
**Why:**
- **WebApp1 → VM2: Yes.** Regional VNet integration routes outbound traffic from WebApp1 through VNet1; because VNet1 and VNet2 are peered, the app can reach VM2 in VNet2 (no additional configuration needed for outbound calls to peered networks).
- **NSG1 controls inbound traffic to WebApp1: No.** NSGs applied to the VNet-integration subnet govern **outbound** traffic from the app. Inbound traffic to the app arrives at the App Service front end, not through Subnet1, so NSG1 doesn't control it.
- **WebApp2 → VM1: Yes.** The Isolated tier runs in an App Service Environment inside Subnet2 (VNet2); outbound connections from ASE-hosted apps can reach resources across the VNet peering, so WebApp2 can communicate with VM1 in peered VNet1.

- [App Service virtual network integration (NSG and peering behavior)](https://learn.microsoft.com/azure/app-service/overview-vnet-integration)
- [App Service Environment networking](https://learn.microsoft.com/azure/app-service/environment/networking)

---

## Q126 - vmss-custom-script-extension-nginx

You plan to deploy several Azure virtual machines that will run Windows Server 2022 in a virtual machine scale set by using an Azure Resource Manager template.
You need to ensure that NGINX is available on all the virtual machines after they are deployed.
What should you use?

- **A.** Azure Custom Script Extension
- **B.** Deployment Center in Azure App Service
- **C.** Microsoft Entra Application Proxy
- **D.** the Publish-AzVMDscConfiguration cmdlet

**A.** Azure Custom Script Extension
**Why:** The Custom Script Extension downloads and executes a script on every VM instance when it is provisioned (and on re-provision), which is the standard template-based way to install software such as NGINX on all VMs of a scale set. It can be declared directly in the ARM template (`Microsoft.Compute/virtualMachineScaleSets` → `extensions`), so NGINX is present on every instance after deployment without manual steps.

- **B.** Deployment Center belongs to Azure App Service, not to virtual machine scale sets.
- **C.** Microsoft Entra Application Proxy publishes internal web apps to external users — it installs nothing on the VMs.
- **D.** `Publish-AzVMDscConfiguration` only packages/uploads a DSC configuration to Azure Storage; it never applies anything. Applying DSC requires `Set-AzVMDscExtension`, which is not an option.

> [!info]- Also appears as **Q499** with reordered options — its marked answer **C** = same option.

- [Custom Script Extension for Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows)
- [Publish-AzVMDscConfiguration (Az.Compute reference)](https://learn.microsoft.com/en-us/powershell/module/az.compute/publish-azvmdscconfiguration)

---

## Q155 - app-service-scale-out-rules-cpu

You have a Standard Azure App Service plan named Plan1.
You need to ensure that Plan1 will scale automatically when the CPU usage of the web app exceeds 80 percent.
What should you select for Plan1?

- **A.** Automatic in the Scale out method settings
- **B.** Rules Based in the Scale out method settings
- **C.** Premium P1 in the Scale up (App Service plan) settings
- **D.** Standard S1 in the Scale up (App Service plan) settings
- **E.** Manual in the Scale out method settings

**B.** Rules Based in the Scale out method settings
**Why:** Rules-based scale out (classic autoscale rules backed by Azure Monitor) lets you define a **metric trigger — CPU percentage > 80** — and an action to add instances. The "Automatic" scale-out method scales on HTTP traffic and queue length, not CPU thresholds, so for a CPU-triggered rule you must choose **Rules Based**.

- **A.** Automatic scaling reacts to HTTP traffic/queue length, not to a CPU percentage threshold.
- **C. / D.** Scaling up (changing the plan SKU) changes per-instance size/price; it does not create a CPU-based autoscale rule.
- **E.** Manual scaling requires a human to change the instance count — the opposite of automatic.

- [Get started with autoscale in Azure](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started)
- [App Service overview — scaling](https://learn.microsoft.com/en-us/azure/app-service/overview)

---

## Q167 - webapp-smb-vpn-gateway

Your on-premises network contains an SMB share named Share1.

You have an Azure subscription that contains the following resources:
- A web app named webapp1
- A virtual network named VNET1

You need to ensure that webapp1 can connect to Share1.

What should you deploy?

- **A.** an Azure Application Gateway
- **B.** an Azure Active Directory (Azure AD) Application Proxy
- **C.** an Azure Virtual Network Gateway

**C.** an Azure Virtual Network Gateway
**Why:** App Service **VNet Integration** connects webapp1 to VNET1, and a **VPN gateway** deployed in VNET1 creates the site-to-site tunnel to the on-premises network where Share1 lives. That gives webapp1 network reachability to the on-premises SMB share. SMB (port 445) is a private network protocol, so a private connectivity path (VPN gateway) is required.

- **A.** Azure Application Gateway is a layer-7 load balancer for HTTP/HTTPS traffic entering Azure. It neither tunnels to on-premises networks nor handles SMB.
- **B.** Azure AD Application Proxy publishes internal **web/HTTP** applications to external users — the opposite direction of this requirement, and it does not proxy SMB traffic.

- [App Service virtual network integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)
- [Create a site-to-site VPN connection in the Azure portal](https://learn.microsoft.com/en-us/azure/vpn-gateway/tutorial-site-to-site-portal)

---

## Q168 - web-server-logging-500

You have an Azure web app named webapp1.

Users report that they often experience HTTP 500 errors when they connect to webapp1.

You need to provide the developers of webapp1 with real-time access to the connection errors.

The solution must provide all the connection error details.

What should you do first?

- **A.** From webapp1, enable Web server logging
- **B.** From Azure Monitor, create a workbook
- **C.** From Azure Monitor, create a Service Health alert
- **D.** From webapp1, turn on Application Logging

**A.** From webapp1, enable Web server logging
**Why:** HTTP 500s are web-server-level HTTP failures, and **Web server logging** (IIS logs) captures the complete HTTP request/response details — status codes, substatus, Win32 error codes, referer, and so on. Once enabled, developers get real-time visibility through the Log stream and can query the full error details. This is the first step; without the logs being generated, there is nothing to stream, visualize, or alert on.

- **B.** Workbooks visualize data that has already been collected (e.g., Log Analytics); they don't collect the HTTP error details and are not a first step here.
- **C.** Service Health alerts notify you about Azure platform/service incidents — not about HTTP 500 errors generated by your own application.
- **D.** Application logging captures application-level output (stdout/trace messages) from the app itself. HTTP 500 request failures with full connection details are recorded in the **web server** logs, which is why A is the better fit.

- [Enable App Service diagnostics logging (web server logs, application logs, Log stream)](https://learn.microsoft.com/en-us/azure/app-service/troubleshoot-diagnostic-logs)

---

## Q172 - one-app-service-plan

You have a deployment template named Template1 that is used to deploy 10 Azure web apps.

You need to identify what to deploy **before** you deploy Template1. The solution must **minimize Azure costs**.

What should you identify?

- **A.** five Azure Application Gateways
- **B.** one App Service plan
- **C.** 10 App Service plans
- **D.** one Azure Traffic Manager
- **E.** one Azure Application Gateway

**B.** one App Service plan
**Why:** Every web app must run inside an App Service plan, and a **single plan can host multiple web apps** (same OS, region, and pricing tier). One plan is the prerequisite for deploying the web apps, and hosting all 10 apps on it shares the instance cost — the cheapest valid option.

- **A. / E.** Application Gateways are layer-7 load balancers for incoming HTTP(S) traffic; they are not a prerequisite for deploying web apps, and they add significant cost.
- **C.** 10 App Service plans each bill their own instances — 10× the cost for no benefit when one plan can host all 10 apps.
- **D.** Traffic Manager is DNS-based traffic distribution across endpoints; it is not a prerequisite for deploying web apps.

- [App Service plans overview](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)

---

## Q183 - webapp-vnet-integration

You have an Azure web app named webapp1.

You have a virtual network named VNET1 and an Azure virtual machine named VM1 that hosts a MySQL database. VM1 connects to VNET1.

You need to ensure that **webapp1 can access the data hosted on VM1**.

What should you do?

- **A.** Deploy an internal load balancer
- **B.** Peer VNET1 to another virtual network
- **C.** Connect webapp1 to VNET1
- **D.** Deploy an Azure Application Gateway

**C.** Connect webapp1 to VNET1
**Why:** App Service **VNet Integration** attaches webapp1 to VNET1, giving it outbound connectivity into the VNet — so it can reach the MySQL database on VM1 over the private IP. This is the direct, single-step fix.

- **A.** An internal load balancer balances traffic to multiple backend VMs; it does nothing to connect a web app to a VNet.
- **B.** Peering to *another* virtual network doesn't help — VM1 is already in VNET1, and webapp1 still isn't attached to any VNet.
- **D.** Application Gateway is an HTTP(S) load balancer for inbound web traffic; it doesn't give webapp1 private network access to the database VM.

- [App Service virtual network integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)

---

## Q186 - scale-up-deployment-slots

You create an App Service plan named Plan1 and an Azure web app named webapp1.

You discover that the option to create a **staging slot** is unavailable.

You need to create a staging slot for Plan1.

What should you do first?

- **A.** From Plan1, scale up the App Service plan
- **B.** From webapp1, modify the Application settings
- **C.** From webapp1, add a custom domain
- **D.** From Plan1, scale out the App Service plan

**A.** From Plan1, scale up the App Service plan
**Why:** Deployment slots are only available on the **Standard, Premium, or Isolated** pricing tiers. Scaling **up** (changing the tier of Plan1, e.g., Free/Basic → Standard) unlocks the deployment slots feature; after that you can add the staging slot under the Deployment slots blade.

- **B.** Application settings configure environment variables/connection strings — they don't enable slots.
- **C.** Custom domains are unrelated to slot availability.
- **D.** Scaling **out** increases the number of instances within the same tier; instance count has no effect on slot support.

- [Set up staging environments in Azure App Service (pricing tier requirements)](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)

---

## Q212 - availability-zones-three-vms

You plan to deploy three Azure virtual machines named VM1, VM2, and VM3. The virtual machines will host a web app named App1.

You need to ensure that at least two virtual machines are available if a single Azure datacenter becomes unavailable.

What should you deploy?

- **A.** all three virtual machines in a single Availability Zone
- **B.** all virtual machines in a single Availability Set
- **C.** each virtual machine in a separate Availability Zone
- **D.** each virtual machine in a separate Availability Set

**C.** Each virtual machine in a separate Availability Zone.

**Why:** An availability zone is a physically separate datacenter within an Azure region with independent power, cooling, and networking. Spreading VM1, VM2, and VM3 across three different zones ensures that the failure of any single datacenter (zone) leaves at least two VMs running. This is the only option that directly protects against a datacenter-level outage.

- **A.** All three VMs in a single Availability Zone — placing them in one zone means a failure of that datacenter takes down all three VMs.
- **B.** All VMs in a single Availability Set — availability sets only provide fault/update domain protection **within one datacenter**; they do not protect against datacenter loss.
- **D.** Each VM in a separate Availability Set — each VM alone in its own set provides no isolation benefit between VMs and still offers no datacenter-level protection.

- https://learn.microsoft.com/en-us/azure/virtual-machines/availability
- https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview

---

## Q217 - slot-swap-revert

You have an Azure web app named App1. App1 has the deployment slots shown in the following table:

![[112_fd2527fb-b2a7-4048-907c-016dd939e6e8.png]]

| Name | Function |
|---|---|
| webapp1-prod | Production |
| webapp1-test | Staging |

In webapp1-test, you test several changes to App1.

You back up App1.

You swap webapp1-test for webapp1-prod and discover that App1 is experiencing performance issues.

You need to revert to the previous version of App1 as quickly as possible.

What should you do?

- **A.** Redeploy App1
- **B.** Swap the slots
- **C.** Clone App1
- **D.** Restore the backup of App1

**B.** Swap the slots

**Why:** After swapping, the previous (good) production version is sitting in the **webapp1-test** slot and the problematic version is in **webapp1-prod**. Swapping the slots back is instantaneous — both versions already exist in Azure, so no redeploy, rebuild, or restore is required. Slot swap is the standard fast rollback mechanism for App Service.

- **A.** Redeploy App1 — requires rebuilding/redeploying the previous version; slower than a swap and unnecessary since the old version already exists in a slot.
- **C.** Clone App1 — cloning creates a new app in another App Service plan/region; it does not revert production.
- **D.** Restore the backup of App1 — restoring a backup replaces app content/settings and takes far longer than an instant swap; it's for data/content recovery, not slot rollbacks.

- https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots

---

## Q229 - app-service-plan-compatibility

You have the App Service plans shown in the following table.

![[118_7c1ed93a-091a-49b9-b4e4-6ae9d85171f0.png]]

| Name | Operating system | Location |
|---|---|---|
| ASP1 | Windows | West US |
| ASP2 | Windows | Central US |
| ASP3 | Linux | West US |

You plan to create the Azure web apps shown in the following table.

![[119_1f0defcc-a56b-4aee-a29e-9e61d929d1a9.png]]

| Name | Runtime stack | Location |
|---|---|---|
| WebApp1 | .NET Core 3.0 | West US |
| WebApp2 | ASP.NET 4.7 | West US |

You need to identify which App Service plans can be used for the web apps.

What should you identify? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: ASP1 and ASP3 only.** .NET Core 3.0 apps run on **either** Windows or Linux, so both ASP1 (Windows) and ASP3 (Linux) qualify — both are also in West US, matching WebApp1's location. ASP2 is excluded because the app's region must match the plan's region (ASP2 is Central US).

**Box 2: ASP1 only.** ASP.NET 4.7 is a **Windows-only** runtime, so the plan must be Windows (ASP1); the Linux plan ASP3 cannot host it. ASP2 is again excluded by region.

- https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans
- https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore

---

## Q236 - resource-locks-webapp-move

You have Azure subscriptions named Subscription1 and Subscription2.

Subscription1 has following resource groups:

![[129_7dc4d1d1-1965-42e9-89c3-0e80cf0981ab.png]]

| Name | Region | Lock type |
|---|---|---|
| RG1 | West Europe | None |
| RG2 | West Europe | Read Only |

RG1 includes a web app named App1 in the West Europe location.

Subscription2 contains the following resource groups:

![[130_44639bfe-d401-46f6-b56d-7edd9f2d34ac.png]]

| Name | Region | Lock type |
|---|---|---|
| RG3 | East Europe | Delete |
| RG4 | Central US | none |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

NOTE: Each correct selection is worth one point.

**Statement 1: No.** RG2 carries a **ReadOnly** lock. Microsoft documents that a read-only lock on a resource group prevents moving existing resources **into or out of** that group — the move (a write/PUT into RG2) is blocked until the lock is removed.

**Statement 2: Yes.** A **Delete (CanNotDelete)** lock only blocks *deletion*; creating/moving resources into the group remains a permitted write operation. App Service resources (web apps) can also be moved across subscriptions (moving App1 with its App Service resources from RG1 in Subscription1 to RG3 in Subscription2), subject to standard App Service move limitations.

**Statement 3: Yes.** RG4 has no lock and the cross-subscription move of a web app is supported — the move succeeds, and App1 keeps its West Europe location (moves never change a resource's region).

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources
- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-limitations/app-service-move-limitations

---

## Q265 - webapp-custom-domain

You have an Azure subscription that contains a web app named webapp1.
You need to add a custom domain named www.contoso.com to webapp1.
What should you do first?

- **A.** Create a DNS record
- **B.** Add a connection string
- **C.** Upload a certificate.
- **D.** Stop webapp1.

**A. Create a DNS record**
**Why:** Mapping a custom domain to an App Service app requires proving **domain ownership** — you create a DNS record (a **CNAME** for a subdomain like `www.contoso.com`, or an **A record/TXT verification record** for an apex domain) at the domain registrar that points to the web app (e.g., webapp1.azurewebsites.net). The DNS record is the foundational step: without it, the domain mapping and any certificate binding for the hostname cannot be validated.

- **B.** Connection strings configure application settings/runtime behavior — unrelated to domain mapping.
- **C.** Certificates are uploaded/bound *after* the custom domain is added and validated; the domain must first resolve via DNS.
- **D.** Stopping the app is not part of the domain-mapping workflow.

- https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain

---

## Q268 - move-webapp-policy

You have an Azure subscription named Subscription1. Subscription1 contains the resource groups in the following table.

| Name | Azure region | Policy |
| --- | --- | --- |
| RG1 | West Europe | Policy1 |
| RG2 | North Europe | Policy2 |
| RG3 | France Central | Policy3 |

![[172_fa47b0bf-6e6f-4a3b-94dd-409634f1069f.png]]

RG1 has a web app named WebApp1. WebApp1 is located in West Europe.
You move WebApp1 to RG2.
What is the effect of the move?

- **A.** The App Service plan for WebApp1 remains in West Europe. Policy2 applies to WebApp1.
- **B.** The App Service plan for WebApp1 moves to North Europe. Policy2 applies to WebApp1.
- **C.** The App Service plan for WebApp1 remains in West Europe. Policy1 applies to WebApp1.
- **D.** The App Service plan for WebApp1 moves to North Europe. Policy1 applies to WebApp1.

**A. The App Service plan for WebApp1 remains in West Europe. Policy2 applies to WebApp1.**
**Why:** Moving a resource between resource groups (or subscriptions) **does not change the resource's location** — WebApp1 and its App Service plan stay physically in West Europe. The move does change management scope: policies assigned at the **destination** resource group (RG2 → Policy2) now apply to WebApp1 (policies are evaluated at the scope hierarchy of the resource's new group). Note the App Service *plan* itself is a separate resource that must be moved along with the app (and moving an app without its plan is blocked), but either way its location never changes.

- **B. / D.** A resource-group move never relocates a resource to another Azure region — the app service plan cannot "move to North Europe".
- **C.** Policy1 was assigned to RG1 (the old group); after the move, the resource is governed by RG2's Policy2, not by the source group's policy.

- https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription
- https://learn.microsoft.com/en-us/azure/governance/policy/overview

---

## Q290 - ilb-and-waf-recommendation

You have an Azure subscription named Sub1.
You plan to deploy a multi-tiered application that will contain the tiers shown in the following table.

![[191_fa4826c4-8d79-4134-b819-62714719805c.png]]

| Tier | Accessible from the Internet | Number of virtual machines |
|---|---|---|
| Front-end web server | Yes | 10 |
| Business logic | No | 100 |
| Microsoft SQL Server database | No | 5 |

You need to recommend a networking solution to meet the following requirements:
1. Ensure that communication between the web servers and the business logic tier spreads equally across the virtual machines.
2. Protect the web servers from SQL injection attacks.

Which Azure resource should you recommend for each requirement?

- **Box 1: an internal load balancer.** The business logic tier is not Internet-facing; the web tier must distribute its calls equally across the 100 business-logic VMs at layer 4. An Azure **internal load balancer** balances private (VNet-internal) traffic across a backend pool — exactly the east-west distribution required.
- **Box 2: an application gateway that uses the WAF tier.** SQL injection is an application-layer (OWASP top-10) attack. **Azure Web Application Firewall (WAF) on Application Gateway** inspects HTTP/HTTPS traffic at layer 7 with Core Rule Set (CRS) rules and centrally blocks SQL injection and other common exploits against the web servers.

- **an application gateway that uses the Standard tier** — Application Gateway Standard provides layer-7 load balancing but **no** attack protection; it cannot stop SQL injection (that's what the WAF SKU adds).
- **a network security group (NSG)** — an NSG filters traffic by IP/port/protocol (L3/L4); it has no payload inspection and cannot detect SQL injection, and it does not distribute load.
- **a public load balancer** — it balances Internet-facing traffic to the web tier; it is the wrong tool for balancing web→business-logic (internal) traffic and provides no SQL injection protection.

- https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview
- https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-internal-portal
- https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview

---

## Q320 - vmss-dsc-nginx

You plan to deploy several Azure virtual machines that will run Windows Server 2019 in a virtual machine scale set by using an Azure Resource Manager template.
You need to ensure that NGINX is available on all the virtual machines after they are deployed.
What should you use?

- **A.** Deployment Center in Azure App Service
- **B.** A Desired State Configuration (DSC) extension
- **C.** the New-AzConfigurationAssignment cmdlet
- **D.** a Microsoft Intune device configuration profile

**B. A Desired State Configuration (DSC) extension**
**Why:** The **DSC VM extension** applies a PowerShell DSC configuration (wmf/metaconfig) to each VM as it is provisioned, guaranteeing the desired software state — here, NGINX — on every instance of the scale set at deployment time. In an ARM template, the extension is declared in the VMSS `extensionProfile`, so every instance scales out with NGINX already installed. This is the standard post-deployment configuration mechanism for template-based deployments.

- **A.** App Service Deployment Center deploys **web apps** from source control — it's unrelated to VMs in a scale set.
- **C.** `New-AzConfigurationAssignment` assigns Azure *guest configuration/auto-patch* assignments — it's not a post-deployment app installation mechanism for a new VMSS, and NGINX availability at deployment time needs an extension.
- **D.** Intune device configuration profiles manage enrolled end-user devices, not Azure VMSS instances provisioned by ARM templates.

> [!info]- Also appears as **Q466** with reordered options — its marked answer **B** = "a Desired State Configuration (DSC) extension".

- https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/dsc-windows
- https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview

---

## Q326 - autoscale-instance-count-cpu

You have the App Service plan shown in the following exhibit. *(App Service plan exhibit — plan instance limits, maximum = 5 — not included in this export)*
The scale-in settings for the App Service plan are configured as shown in the following exhibit. *(Scale-in rule: average CPU below 30% → decrease count by 1; cool-down = 5 minutes — not included in this export)*
The scale out rule is configured with the same duration and cool down time as the scale in rule.
Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.
NOTE: Each correct selection is worth one point.

![[473_ba4b90d6-d801-4f2f-a9c1-a1f25b96b52e.png]]
*(Answer area exhibit — two dropdowns, each with choices 1–5)*

| Statement | Dropdown choices | Correct |
|---|---|---|
| Box 1: If after deployment CPU usage is 70 percent for one hour and then reaches 90 percent for five minutes, at that time the total number of instances will be ___ | 1, 2, 3, 4, **5** | **5** |
| Box 2: If after deployment the CPU maintains constant usage of 90 percent for one hour, and then the average CPU usage is below 25 percent for nine minutes, at that point the number of instances will be ___ | 1, 2, **3**, 4, 5 | **3** |

**Box 1 = 5. Box 2 = 3.**
**Why:**
- **Box 1 (5):** While average CPU stays at or above the 70% scale-out threshold, autoscale adds instances one at a time (duration + 5-minute cool-down between actions). Over a full hour at ≥70% the plan repeatedly scales out until it hits the plan's maximum instance limit of **5**; the later 90% spike keeps the threshold satisfied, so the count stays at 5.
- **Box 2 (3):** The 90% hour first scales the plan out to its maximum of 5. When CPU then drops below the scale-in threshold, the scale-in rule removes one instance; after the 5-minute cool-down, with CPU still below the threshold, it removes one more — 5 → 4 → **3**. A third scale-in would require another full duration/cool-down cycle, which does not complete within the nine-minute window.

- [Best practices for Autoscale in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-best-practices)
- [Get started with Autoscale in Azure](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started)

---

## Q425 - deployment-slot-test-update

You have an app named App1 that runs on an Azure web app named webapp1.
The developers at your company upload an update of App1 to a Git repository named Git1.
Webapp1 has the deployment slots shown in the following table.

| Name | Function |
|---|---|
| webapp1-prod | Production |
| webapp1-test | Staging |

![[291_127ea208-9686-4b66-9c1d-9b3e148f25e7.png]]

You need to ensure that the App1 update is tested before the update is made available to users.
Which two actions should you perform? Each correct answer presents part of the solution.
NOTE: Each correct selection is worth one point.

- **A.** Swap the slots
- **B.** Deploy the App1 update to webapp1-prod, and then test the update
- **C.** Stop webapp1-prod
- **D.** Deploy the App1 update to webapp1-test, and then test the update
- **E.** Stop webapp1-test

**A. Swap the slots  and  D. Deploy the App1 update to webapp1-test, and then test the update**
**Why:** webapp1-test is the **staging** slot: deploy the new App1 build from Git1 there and test it while production (webapp1-prod) keeps serving users untouched. Once the update passes testing, **swapping the slots** promotes the tested version into webapp1-prod with zero downtime (and provides a safe rollback path). This is the canonical App Service staging-deployment workflow.

- **B.** Deploying directly to webapp1-prod exposes the untested update to production users — the opposite of the requirement.
- **C.** Stopping webapp1-prod takes production offline; it has nothing to do with testing.
- **E.** Stopping webapp1-test only makes the staging slot unavailable; it does not deploy or test the update.

- https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots

---

## Q463 - app-insights-iis-agent

You have the web apps shown in the following table:

| Name | Web framework | Hosting environment |
|------|---------------|---------------------|
| App1 | Microsoft ASP.NET | An on-premises physical server that runs Windows Server 2019 and has Internet Information Services (IIS) configured |
| App2 | Microsoft ASP.NET Core | An Azure virtual machine that runs Windows Server 2019 and has Internet Information Services (IIS) configured |

![[519_17ebba6f-3b5f-4767-b859-38d2993cfa34.png]]

You need to monitor the performance and usage of the apps by using Azure Application Insights.
The solution must minimize modifications to the application code.
What should you do on each app? To answer, select the appropriate options in the answer area.
NOTE: Each correct selection is worth one point.

![[515_e6b6903d-f212-4d97-bd02-63152ca2a7ca.png]]

The answer area contains two drop-downs, App1 and App2, each with the same four choices (the exhibit's regions mark the four option rows under each drop-down):

| # | Option | App1 | App2 |
|---|--------|------|------|
| 1 | Install the Log Analytics agent | | |
| 2 | Install the Azure Monitor agent | | |
| 3 | Use the Application Insights SDK | | |
| 4 | **Install the Application Insights Agent** | ✅ | ✅ |

**App1: Install the Application Insights Agent. App2: Install the Application Insights Agent.**
**Why:** Both apps are **ASP.NET / ASP.NET Core apps hosted by IIS** — on a physical on-premises server and on an Azure VM respectively. The **Application Insights Agent** (Status Monitor v2) provides *codeless* instrumentation for exactly this combination: IIS-hosted .NET apps on Azure VMs and on-premises servers, with zero modification of the application code. It collects requests, dependencies, performance counters, and usage telemetry.

- **Install the Log Analytics agent** — the legacy agent collects logs/monitoring data for Log Analytics; it does not provide Application Insights APM (requests, dependencies, exceptions).
- **Install the Azure Monitor agent** — same category: events/metrics collection, not Application Insights performance/usage monitoring.
- **Use the Application Insights SDK** — works, but requires adding the SDK and code/configuration changes to the application, violating the "minimize modifications" requirement.

- [Application Insights for Azure VMs and virtual machine scale sets](https://learn.microsoft.com/en-us/azure/azure-monitor/app/azure-vm-vmss-apps)
- [Application Insights for Azure App Service (codeless monitoring)](https://learn.microsoft.com/en-us/azure/azure-monitor/app/azure-web-apps)

---

## Q465 - asp5-linux-locations

You have web apps in the West US, Central US and East US Azure regions.
You have the App Service plans shown in the following table:

| Name | Operating system | Location | SKU and size |
|------|------------------|----------|--------------|
| ASP1 | Windows | West US | Standard S1 |
| ASP2 | Linux | Central US | Premium V2 P1v2 |
| ASP3 | Linux | East US | Premium V2 P1v2 |
| ASP4 | Linux | East US | Premium V2 P1v2 |

![[310_b09590d8-4fa7-46ae-ab05-6afddf85ed19.png]]

You plan to create an additional App Service plan named ASP5 that will use the Linux operating system.
You need to identify in which of the currently used locations you can deploy ASP5.
What should you recommend?

- **A.** West US, Central US, or East US
- **B.** Central US only
- **C.** East US only
- **D.** West US only

**A.** West US, Central US, or East US
**Why:** A **new App Service plan** (not an app added to an existing plan) can be created in any region — the OS of existing plans in that region is irrelevant, and West US already runs apps fine even though it only has a Windows plan. Linux plans can be created in all three currently used locations; the presence of ASP1 (Windows) in West US does not prevent creating a Linux plan there. ASP3 and ASP4 (two Linux plans in East US) prove multiple Linux plans per region are allowed.

- **B / C / D** — each wrongly assumes a region-level OS restriction; no such restriction exists for App Service plans. The only OS rule is that you cannot mix Windows and Linux apps within the *same* plan, which doesn't apply to a new plan.

- [App Service plan overview](https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans)
- [Azure subscription service limits — App Service](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#app-service-limits)

---

## Q481 - app-service-slot-backup-retention

You have two Azure App Service apps named App1 and App2. Each app has a production deployment slot and a test deployment slot.

The Backup Configuration settings for the production slots are shown in the following table:

![[532_00291141-8801-4abb-8951-dab6229de9e3.png]]

| App | Backup every | Start backup schedule from | Retention (Days) | Keep at least one backup |
|---|---|---|---|---|
| App1 | 1 day | January 6, 2021 | 0 | Yes |
| App2 | 1 day | January 6, 2021 | 30 | Yes |

For each of the following statements, select Yes if the statement is true. Otherwise, select No.

![[522_3ddf7acf-8ee1-498e-afe4-f74737768a1d.png]]

Hot area — three statements, each with a Yes and a No radio cell:

| Statement | Yes | No |
|---|---|---|
| On January 15, 2021, App1 will have only one backup in storage. | ☐ | ✅ |
| On February 6, 2021, you can access the backup of the App2 test slot from January 15, 2021. | ☐ | ✅ |
| On January 15, 2021, you can restore the App2 production slot backup from January 6 to the App2 test slot. | ✅ | ☐ |

**No / No / Yes.**

**Why:**
- **Box 1: No.** For App Service custom backups, a retention value of 0 days means **indefinite** retention (Microsoft documents "Set to 0 for indefinite retention"). App1 takes a daily backup starting January 6 and nothing expires, so on January 15 roughly nine backups are in storage — not one. "Keep at least one backup: Yes" only guarantees the most recent backup survives retention expiry; it does not purge older backups.
- **Box 2: No.** The backup configuration applies to the **production slots only**. A scheduled backup covers only the slot it is configured on, and no backup is configured for the App2 test slot, so no "backup of the App2 test slot" exists to access on February 6.
- **Box 3: Yes.** The January 6 backup of App2's production slot is still within its 30-day retention window on January 15, and an App Service backup can be restored to any app or slot — including a different deployment slot — in the same subscription.

- **Box 1 = Yes:** assumes 0-day retention deletes each backup immediately, leaving only one. Documented behavior is the opposite: 0 days = indefinite retention, so backups accumulate.
- **Box 2 = Yes:** assumes the test slot inherits the production slot's backup schedule or that a production backup can be addressed as a test-slot backup. The configuration shown is scoped to the production slots; test slots are not backed up unless configured separately.
- **Box 3 = No:** would assume the January 6 backup expired or that a backup can only be restored over the slot it came from. The 30-day retention still covers January 6 on January 15, and restore-to-slot is supported.

- [Back up an app - Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/manage-backup)
- [Set up staging environments in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots)

---

## Q496 - application-insights-profiler-traces

You have an Azure App Service web app named App1.

You need to collect performance traces for App1.

What should you use?

- **A.** Azure Application Insights Profiler
- **B.** the Activity log
- **C.** the Deployment center
- **D.** the Diagnose and solve problems settings

**A.** Azure Application Insights Profiler

**Why:** Application Insights **Profiler** is the purpose-built tool that automatically collects detailed **performance traces** — code-level CPU sampling profiles of requests running on App Service apps. The traces show which code paths consume the most time, which is exactly "performance traces". Enabling Profiler on App1 (via App Insights) satisfies the requirement directly.

- **B.** The Activity log records control-plane/management events (creates, deletes, role assignments) — not code-level performance traces.
- **C.** The Deployment center configures source control/CI-CD deployments; it collects nothing about runtime performance.
- **D.** "Diagnose and solve problems" is guided troubleshooting built on health/metrics; it consumes data but is not the tool that collects performance traces (that's Profiler).

- [Application Insights Profiler overview](https://learn.microsoft.com/en-us/azure/azure-monitor/profiler/profiler-overview)
- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)

---

## Q524 - webapp-backup-filter

You have an Azure App Service app named WebApp1 that contains two folders named Folder1 and Folder2.

You need to configure a daily backup of WebApp1. The solution must ensure that Folder2 is excluded from the backup.

What should you create first, and what should you use to exclude Folder2? To answer, select the appropriate options in the answer area.

NOTE: Each correct selection is worth one point.

**Box 1: An Azure Storage account. Box 2: A _backup.filter file.**

**Why:**
- **Box 1:** App Service custom backups write app configuration, file content, and any connected databases to a **storage account and container** (the account must be in the same subscription as the app). Creating the storage account (and a container in it) is the first step before scheduling the daily backup.
- **Box 2:** To exclude files or folders from backups, create a **`_backup.filter`** file in `D:\home\site\wwwroot` of the app and list the folders/files to exclude (e.g., `\Folder2`). The next backup skips those paths.

- [Back up and restore an app in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/manage-backup)

---

## Q525 - cpu-metric-granularity

You have an Azure App Service plan named ASP1.

CPU usage for ASP1 is shown in the following exhibit.

Use the drop-down menus to select the answer choice that completes each statement based on the information presented in the graphic.

NOTE: Each correct selection is worth one point.

**Box 1: four times. Box 2: scaled up.**

**Why:**
- **Box 1:** The chart header shows *Local Time: Last 30 days (Automatic - 6 hours)* — the time granularity of each aggregated data point is **6 hours**. With 24 hours in a day, the average CPU percentage is calculated **4 times per day** (24 ÷ 6).
- **Box 2:** The chart shows `CPU Percentage (Max)` repeatedly pegged at **100%** while `Avg` stays low (~3.6%) — the workload is hitting a CPU performance limit. Microsoft's guidance is to **scale up** (move to a larger instance/SKU) when workloads hit a performance limit such as CPU or I/O and you need to react quickly to performance issues.

- [Troubleshoot metric data in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/metrics-troubleshoot)
- [Scale up an app in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up)

---

## Q538 - multi-step-web-test

You have an Azure web app named App1.

You need to monitor the availability of App1 by using a multi-step web test.

What should you use in Azure Monitor?

- **A.** Azure Service Health
- **B.** Azure Application Insights
- **C.** the Diagnostic settings
- **D.** metrics

**B.** Azure Application Insights

**Why:** Multi-step web tests (classic availability tests that record a sequence of web requests, e.g., a login + search + purchase flow) are a feature of **Application Insights availability monitoring**. In Application Insights you create the multi-step test (uploaded as a Visual Studio webtest file) and Azure Monitor executes it from multiple worldwide points, alerting on failures or performance degradation. No other Azure Monitor feature offers recorded multi-step synthetic transactions.

- **A.** Azure Service Health reports Azure platform incidents and planned maintenance affecting your resources — not synthetic application testing.
- **C.** Diagnostic settings stream platform logs and metrics to destinations; they do not execute web tests.
- **D.** Metrics plot numeric telemetry (CPU, requests, etc.); they cannot run a recorded sequence of user steps.

- [Application Insights availability tests overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability-overview)
- [Monitor availability and responsiveness of any web page](https://learn.microsoft.com/en-us/azure/azure-monitor/app/monitor-web-app-availability)

---

## Q544 - web-deploy-least-privilege

You have an Azure App Services web app named App1.

You plan to deploy App1 by using Web Deploy.

You need to ensure that the developers of App1 can use their Azure AD credentials to deploy content to App1.

The solution must use the principle of least privilege.

What should you do?

- **A.** Assign the Owner role to the developers
- **B.** Configure app-level credentials for FTPS
- **C.** Assign the Website Contributor role to the developers
- **D.** Configure user-level credentials for FTPS

**C.** Assign the Website Contributor role to the developers

**Why:** The *Website Contributor* built-in role lets assigned users manage (and therefore **deploy content to**) a web app — including publishing via Web Deploy, FTP, and local Git — without granting any management rights over the App Service plan, resource group, or subscription. It is the least-privilege publishing role for developers, and it works with Microsoft Entra (Azure AD) identities because deployment authorization is enforced through Azure RBAC rather than through the shared publishing credentials.

- **A.** Owner grants full control of the app *plus the ability to assign roles* — vastly broader than publishing content; violates least privilege.
- **B.** App-level credentials for FTPS are shared, per-app basic credentials (username/password) — not the developers' Azure AD identities.
- **D.** User-level credentials are tenant-wide basic FTP credentials tied to the user account, but they grant FTP publishing broadly and are not the Azure AD-based RBAC approach the requirement asks for.

- [Azure built-in roles for Azure RBAC (Website Contributor)](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
- [Deploy your app to Azure App Service using FTP/S](https://learn.microsoft.com/en-us/azure/app-service/deploy-ftp)

---

## Q549 - webapp-backup-target

You have an Azure subscription that contains the storage accounts shown in the following table.

You deploy a web app named App1 to the West US Azure region.

You need to back up App1. The solution must minimize costs.

Which storage account should you use as the target for the backup?

- **A.** storage1
- **B.** storage2
- **C.** storage3
- **D.** storage4

**B. storage2**

**Why:** App Service custom backups require the backup destination storage account to be in the **same subscription and region as the web app** — so only the West US accounts (storage2, storage3) qualify. To minimize costs, use the **standard BlobStorage (v1 blob-only)** account rather than *BlockBlobStorage*, which is a premium (SSD-backed) account with significantly higher storage costs. storage2 is therefore the cheapest compliant target.

- **A.** storage1 — StorageV2 but in **Central US**, outside App1's region.
- **C.** storage3 — in West US but a premium *BlockBlobStorage* account — not cost-minimal.
- **D.** storage4 — *FileStorage* (premium files) in **East US** — wrong region and wrong service type.

- [Back up and restore an app in Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/manage-backup)

---

## Q552 - custom-domain-asuid

You need to configure an Azure web app named contoso.azurewebsites.net to host www.contoso.com.

What should you do first?

- **A.** Create A records named www.contoso.com and asuid.contoso.com.
- **B.** Create a TXT record named asuid that contains the domain verification ID.
- **C.** Create a CNAME record named asuid that contains the domain verification ID.
- **D.** Create a TXT record named www.contoso.com that has a value of contoso.azurewebsites.net.

**B.** Create a TXT record named asuid that contains the domain verification ID.

**Why:** Before App Service will accept a custom domain, it must prove you own that domain. You add the **domain verification ID as a TXT record named `asuid`** (asuid.www or asuid for the domain, depending on the record type being added) in DNS **first**; the "Add custom domain" validation in the portal uses it. Only after ownership validation succeeds do you add the A/CNAME record that points the domain at the app.

- **A.** An `asuid` entry is a **TXT** record, not an A record; an A record for www alone won't pass ownership validation.
- **C.** The verification record is always a TXT record; asuid is not a CNAME.
- **D.** The TXT verification record must be named `asuid` (carrying the verification ID), not `www.contoso.com`; the www record is CNAME/A pointing at the app and comes after validation.

- [Map an existing custom DNS name to Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain)
- [Secure a custom DNS name with TLS/SSL binding](https://learn.microsoft.com/en-us/azure/app-service/configure-ssl-bindings)

---

## Q560 - autoscale-instances-cooldown

You have an Azure App Service web app named app1.

You configure autoscaling as shown in the following exhibit.

You configure the autoscale rule criteria as shown in the following exhibit.

Use the drop-down menus to select the answer choice that answers each question based on the information presented in the graphic.

NOTE: Each correct selection is worth one point.

**Box 1: 2 instances. Box 2: 5 minutes.**

**Why:**
- **Box 1:** CPU at 80% exceeds the 70% threshold. The rule requires the condition to hold for the **10-minute duration**; that occurs at t=10 min, when autoscale performs the action "increase count by 1" — from the default/minimum of **1 instance to 2 instances**. At the 15-minute mark, 2 instances are running (a second scale action can't occur until the cool-down elapses).
- **Box 2:** The rule's **cool-down period is 5 minutes**. After a scale-out action completes, autoscale waits for the cool-down before evaluating another scale action, so the earliest an additional instance can be created is 5 minutes later.

- [Get started with autoscale in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-get-started)
- [Autoscale best practices](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-best-practices)

---
