---
tags: [nutanix, learning, self-service, automation, projects, marketplace]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NMCAA Online 6.10, Module 2 "Application Automation Using NCM Self-Service"
---

# Chapter 02 — Application Automation Using NCM Self-Service

> Up: [[Nutanix/NMCAA/NMCAA|Nutanix NMCAA index]] · Prev: [[Nutanix/NMCAA/01_X_Play_Automation|01 — X-Play Automation]] · Next: [[Nutanix/NMCAA/03_Blueprints_and_Runbooks|03 — Blueprints & Runbooks]]

**In this chapter** we climb from X-Play's infrastructure plays to the application layer. [[Nutanix/NMCAA/01_X_Play_Automation|01 — X-Play Automation]] introduced the NCM package; this chapter deploys its second occupant — **NCM Self-Service** (formerly **Calm**), the blueprint-driven engine that automates the full application lifecycle across AHV, VMware and the public clouds. We follow the adoption path in build order: prerequisites and enablement, provider accounts (including the multi-Prism Central pattern), categories, the Policy Engine with its quotas, tunnels into VPCs, the Scheduler, projects, and the Marketplace that makes it all self-service. If [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]] had you working inside a ready-made project at task level, this chapter gives those same objects — projects, quotas, accounts — their full administrative depth.

---

## 2.1 What Self-Service is — application automation, not just VM creation

Self-Service provides **application automation and life cycle management** for the Nutanix Enterprise Cloud and public clouds. Where Prism Central's VM workflows stop at the machine, Self-Service orchestrates the *provisioning, scaling, and management of whole applications* across multiple environments — a more agile, **application-centric** infrastructure with lower **OpEx**. It supports private, public, and hybrid cloud implementations alike.

Applications are defined with simple **blueprints** that administrators create and deploy. IT managers can use pre-integrated blueprints or build their own, publish them to the **Nutanix Marketplace**, and hand the keys to application developers or lines of business — who set up and manage applications from the Marketplace in a self-service manner *while IT retains full control of the infrastructure*. That balance — freedom for consumers, control for administrators — is the design center of the whole chapter.

Three specifics from the module's feature list pin down what that means technically:

- Both **provisioning and day-2 operations** of *traditional multitiered* applications and *modern distributed services* are automated via blueprints.
- For custom enterprise software, each application's **services** — the relevant **VMs or containers, configurations, and related binaries** — are packaged into one easy-to-use blueprint.
- Hybrid deployments are fully automated, scaling multitiered and distributed applications across **Nutanix AHV, VMware ESXi, Amazon Web Services (AWS), AWS GovCloud, Google Cloud Platform (GCP), and Microsoft Azure**.

Control stays centralized through built-in lifecycle processes — **Request → Approval → Provisioning → Management → Scaling → Reclamation → Decommission** — with **role-based access control (RBAC)** limiting each user's operations by permission.

## 2.2 Why teams adopt it — the business case in eight reasons

The module frames the *why* first: businesses prioritize applications over VMs, but applications are complex, their health is essential for SLAs, and hybrid cloud multiplies the problem because platforms evolve faster than the applications they support. Self-Service offers a **single control point** for that complexity, on eight counts:

- **Application-Focused Simplicity** — the Nutanix Enterprise OS abstracts infrastructure complexity; users request applications without understanding cloud architecture or backend provisioning, billed **based on usage**.
- **AppStore for Quick Start** — a library of ready-to-use blueprints, usable as-is or customized, accelerating adoption and powering a **two-sided marketplace** of partner and third-party apps without deep technical dives.
- **Multi-Cloud Ready** — a unified automation layer across **AHV, VMware, AWS, Azure, GCP, and Kubernetes**; all AppStore blueprints are optimized for Nutanix.
- **Seamless App Mobility** — workload movement across clouds **with or without downtime**, avoiding vendor lock-in; DevOps never rewrite automation per platform.
- **Custom Runbooks for Flexibility** — most enterprise apps are in-house, so users define their **own runbooks alongside pre-packaged ones** for unique processes and architectures.
- **CI/CD Pipeline Integration** — a **single pane of glass** for code changes, builds, and tests across the pipeline, improving collaboration and delivery speed.
- **Budgeting and Cost Control** — usage tracking across users and teams, normalized across public *and* private clouds; accountability returns idle resources to IT instead of hoarding.
- **Policy Engine for Governance** — business rules **separated from infrastructure logic** instead of hardcoded, so evolving policies don't force widespread script changes; governance enforced while self-service stays flexible.

The last two anticipate this chapter's mechanics: quotas make empowerment safe, and the Policy Engine (section 2.10) enforces both.

## 2.3 Use cases — Self-Service in the field

The module condenses the above into five use cases:

- **Automated management of complex applications** — the complete lifecycle from deployment and configuration to scaling.
- **Empowering teams with application self-service** — multiple teams deploy and manage their own applications through a secure self-service portal.
- **One-click deployment of complex applications** — multi-tier applications launch with a single click, reducing time and errors.
- **Accelerated Dev/Test provisioning** — development and testing environments spin up quickly for agile workflows and faster iteration.
- **Unified hybrid and multicloud management** — one interface across private hypervisors, hybrid clouds, and public cloud platforms.

> [!tip] Use cases are exam currency
> Two map directly onto the module's knowledge check: *automating deployment with blueprints* and *building a developer self-service portal with the Marketplace*. Alert remediation, live-migration scheduling, and cost governance are deliberately absent from the list.

One feature from the module's cards deserves its own line: provisioning spans cloud environments including **VMware — on both Nutanix and non-Nutanix platforms**. Remember that for the next section, because it *sounds* contradictory to the enablement rules but isn't.

## 2.4 Prerequisites — what must be true before you enable anything

Self-Service is **integrated into Prism Central** and requires no additional VMs — deployment is an app install from the Nutanix Marketplace by a Prism Central administrator. First, the prerequisites:

- **Version compatibility** — the Prism Central version must be compatible with Self-Service; check the Software Interoperability page on the Support & Insights portal.
- **Registration** — the Prism Central running Self-Service must be registered to the **same cluster on which the Prism Central VM runs**.
- **Hypervisors** — supported **only on AHV and ESXi on a Nutanix cluster**; **not Hyper-V**; **not vSphere Essentials** (it lacks **hot-pluggable virtual hardware**).
- **Data services IP** — a **unique data services IP** configured on the cluster running Prism Central.
- **Memory** — minimum **`4 GB` for a small Prism Central, `8 GB` for a large Prism Central**.
- **Ports** — all required ports for communication between the Prism Central web console and Prism Central must be open.
- **DNS** — reachable from Prism Central; an unreachable DNS server **slows down the deployment**.

> [!important] Enablement numbers to memorize
> Memory floor **4 GB small / 8 GB large PC**; hypervisors **AHV and ESXi on a Nutanix cluster only** — never Hyper-V, never vSphere Essentials (hot-pluggable virtual hardware is the reason).

> [!warning] Two traps in that list
> - **Do not change the data services IP after Self-Service enablement.** A hard rule, not a recommendation.
> - Enablement says ESXi *on a Nutanix cluster*, yet section 2.3 said VMware can target *non-Nutanix* platforms. Both are true: **where Self-Service runs** is restricted; **where it deploys to** (as a provider account) is not.

## 2.5 Preparing the environment — before the first blueprint exists

A few components must be configured *before* you start using Self-Service, because they're consumed at **blueprint creation time**:

- **Image configuration for VMs** — with Nutanix as your provider, any image you intend to use in VMs must be **added and configured in Prism Central before the blueprint is created**.
- **SSH key (optional)** — if you want SSH keys as the authentication method while configuring or launching blueprints.
- **Directory Service** — to authenticate users or groups of users via **LDAP**, configure **LDAP or OpenLDAP in Prism Central**.

> [!tip] Why configure LDAP before enabling Self-Service?
> Per the module, LDAP lets you **authenticate Self-Service users and determine their privileges and level of access** — it is *not* embedded in blueprints, and there is no Self-Service management interface outside Prism Central. Both distractors appear in the module's own knowledge check.

## 2.6 Categories — the policy glue that groups entities

A **category** is a **grouping of entities into a key-value pair**. New entities are usually assigned based on some criteria, and **policies are then tied to the entities grouped by a specific category value** — categories are how infrastructure becomes *addressable* by policy.

The module's example: a **Department** category with values **Engineering, Finance, and HR**. Once entities carry those values, an **isolation policy** isolates Engineering VMs from Finance VMs, a single **VM-Host Affinity policy** applies to Engineering *and* HR VMs, and an **image placement policy** applies to an image associated with the HR value. Prism Central lets you quickly view any of these relationships.

![[03_Categories example.jpg]]

Creating one is deliberately simple: in the **Infrastructure** application, navigate to **Administration > Categories**, select **Create Category**, and provide the **category name, description, and category values**.

## 2.7 Enabling the Marketplace and deploying Self-Service

Self-Service arrives through the Marketplace, so the Marketplace must exist first. Log on to Prism Central with your **local admin account** and, from the **Application Switcher**, select **Admin Center > Marketplace > Enable Marketplace**.

> [!important] Marketplace enablement facts
> - **Not supported on x-small Prism Central deployments.**
> - Requires an **additional `2 GB` of memory for a small Prism Central and `4 GB` for a large one** — on top of Self-Service's own 4/8 GB floors.
> - A **unique data services IP** must be configured in the Prism Element cluster running on Prism Central.
> - **AHV and ESXi on a Nutanix cluster only** — not Hyper-V, not vSphere Essentials (same hot-pluggable-hardware reason).

With the Marketplace up, deploying is three clicks: in the **Marketplace dashboard**, find the **Self Service** tile, select **Get**, then **Deploy**, and confirm. After deployment the app appears on the **My Apps** page and is accessible from the **Application Switcher** — the same pattern chapter 01 used for X-Play, since both are NCM apps inside the same Prism Central.

## 2.8 Provider accounts — where applications land, including other Prism Centrals

Self-Service's world is organized around **provider accounts**: cloud services, bare metal, or existing machines that you use to **deploy, monitor, and govern your applications**. You can configure **multiple accounts of the same provider** — a detail that matters in section 2.14's scenario.

The **Nutanix** provider is special in two ways. First, **all AHV clusters registered to your Prism Central instance are automatically added as provider accounts**. Second, you can add a **remote Prism Central** as an account — unlocking the **multi-Prism Central pattern**: a single *global* Self-Service instance runs on one Prism Central (the **host or parent**), while other Prism Centrals act as **remote instances** connected to it, the global instance managing apps deployed across them all.

![[03_Configuring a Nutanix Account.png]]
*(PC = Prism Central, PE = Prism Element)*

> [!info] Remote Prism Centrals are provisioning drones
> In a multi-Prism Central setup, remote Prism Centrals **only handle provisioning tasks for deployed apps** — the management brain stays with the global instance on the host.

Two operational rules make the pattern work, and both appear in the module's knowledge check:

- Each remote Prism Central is added as an **account** to the host, and you must **add this account to your project before creating and launching a blueprint** to it.
- Before launching the **first blueprint** to a destination remote Prism Central site, perform the **image checkout on the destination Prism Element cluster**.

Beyond Nutanix, the module lists the system providers you can configure as accounts:

| Provider account | Notes |
|---|---|
| **Nutanix** | Registered AHV clusters are added **automatically**; a remote Prism Central is added **manually** in a multi-PC setup. |
| **VMware** | Configured manually — and per section 2.3, VMware targets may sit on Nutanix *or* non-Nutanix platforms. |
| **AWS / Azure / GCP** | Configured manually as accounts. |
| **Kubernetes** | Configured manually as an account. |
| **Nutanix Cloud** | Configured manually — Nutanix's own cloud as a provider target. |

## 2.9 Tunnels into VPCs — orchestrating inside Flow networks

Self-Service can network VMs on **overlay networks** using **Virtual Private Clouds (VPCs)** within the **Flow Virtual Networking** framework. A **VPC is an independent and isolated IP address space** — a logically isolated virtual network — and isolation is strict in both directions: VMs created with VPC subnets **cannot communicate with a VM outside the VPC**, and VMs outside **cannot reach the VMs within it**.

That isolation blocks an orchestration engine that needs to reach inside the VPC for orchestration activities and script-based tasks. The answer is a **tunnel**: you set up the **tunnel VM in any one of the subnets within the VPC**, and the module lists everything required for it to work:

- **Flow Virtual Networking enabled** in the Prism Central hosting the Self-Service instance.
- The **Network Controller enabled**.
- An **external subnet (VLAN) attached to the VPC** — external subnets let VMs inside the VPC reach VMs outside the VPC network, and this is how the tunnel VM reaches the Policy Engine VM to establish the tunnel.
- VMs inside the VPC able to **ping the Policy Engine VM and Prism Central**.
- Traffic from the tunnel VM to the **Policy Engine VM permitted on TCP port `2222`**.
- The **target VM** allowing the default **port `22` for SSH** or **port `5985` for PowerShell** script execution.
- The **Policy Engine enabled in Self-Service** so the tunnel VM can communicate with Self-Service.
- The tunnel VM sized at **`2 vCPUs`, `2 GiB` memory, `10 GiB` disk**.

![[03_Establishing a Tunnel Between Self-Service and a VPC.png]]

> [!important] Tunnel numbers to memorize
> Tunnel VM → Policy Engine VM: **TCP `2222`**. Target VM scripts: **`22` SSH / `5985` PowerShell**. Tunnel VM sizing: **2 vCPUs / 2 GiB / 10 GiB disk**.

## 2.10 The Policy Engine — quotas, approvals, tunnels, schedules

The **Policy Engine** is the enforcement brain behind most of this chapter: a **single VM set up for a single Prism Central instance or a scale-out Prism Central** — enabling it for your Self-Service instance creates and deploys **a new VM**. As an administrator, it lets you:

- **Enforce resource quota policies** for infrastructure resources — **compute, memory, and storage**.
- **Orchestrate applications through tunnels on a VPC** on Nutanix accounts (the section 2.9 wiring exists *for* this).
- **Enforce approval policies** to manage resources and control actions in your environment.
- **Schedule application actions and runbook executions** — the Scheduler of section 2.13 rides on this.

Enable it from the **Admin Center Settings** of your Prism Central, with a short pre-flight: an **available IP address on the same network as your Prism Central VM** (Prism Central uses it to create the Policy Engine VM); if an **HTTP proxy** is configured, add the Policy Engine IP to the **HTTP-proxy allowlist**; and — the ordering rule — **enable the Marketplace before enabling the Policy Engine**.

> [!important] Policy Engine VM facts
> Enabling it creates a VM with **`4 vCPUs`, `6 GiB` memory, and `40 GiB` disk space**; its IP must come from **the same network as the Prism Central VM**; and **Marketplace must be enabled first** — the Policy Engine depends on it, never the reverse.

> [!warning] Upgrades don't propagate automatically
> When you upgrade Prism Central and the Policy Engine was enabled on the previous version, **you must also upgrade the Policy Engine using LCM** — otherwise the enforcement brain stays a version behind.

## 2.11 Quota policies — allocation at two levels

The Policy Engine's flagship job is quota enforcement. A **quota policy enforces a usage limit on an infrastructure resource for a project**, restricting project members from exceeding the specified limits so that a single project — or a few projects — **cannot overrun the infrastructure**. The same mechanism caps resources **at the provider account level, across all projects of that provider account**.

> [!warning] Quotas protect, but can't conjure resources
> If the **cluster itself runs out of a resource**, project members cannot use it **even if their project hasn't reached its limit**.

Quotas are allocated at **the account and project levels**, and enforcement depends on four factors: the **status of the Policy Engine** (enforcement *requires* it enabled), the **quotas allocated to the Nutanix and VMware provider accounts**, the **quotas allocated at the project level**, and the **quotas allocated to the Nutanix and VMware accounts within a project**. Side by side, the layers look like this:

| Quota layer | What it bounds |
|---|---|
| **Provider account (global)** | Total consumption **across all projects** using that account. |
| **Account within a project** | What one project's members can consume **via that specific account**. |
| **Project level** | What the project can consume **overall**, across its accounts. |

![[03_Quota Policy Enforcementv2.png]]

Project-level allocation lives on the project's **Policies tab** — a unified view of every quota limit defined for the project *and* the accounts within it. The module attaches four conditions:

- Project-level limits **cannot be less than the total quotas allocated to the accounts within the project** — though you *can* increase project-level limits afterwards.
- You **can define project-level limits without defining limits** for the associated Nutanix or VMware accounts at all.
- Project-level limits **cannot exceed the sum of the account-level quotas allocated to the associated providers** — with a Nutanix account *and* a VMware account, the project ceiling can't top the sum of those accounts' *global* allocations.
- **Disabling quota at the project level stops checks immediately**: from that moment, the Policy Engine no longer performs quota utilization checks for any action within the project.

> [!tip] The quota sandwich
> A project's quota must sit **at or above the sum of its accounts' in-project quotas** and **at or below the sum of its providers' global quotas**. When planning numbers, start from the global account ceilings and work inward.

## 2.12 Quota checks in action — when the Policy Engine counts

The Policy Engine **performs quota checks for every resource provisioning request** — for single-VM applications, multi-VM applications, and VMs created from your Prism Central instance within a project. The *timing* depends on the application shape:

> [!important] When quota checks fire
> **Single-VM applications**: at **blueprint launch** or **application update**. **Multi-VM applications**: at **blueprint launch**, **application update**, or **scale-out** (increasing the replicas of a service deployment).

For a launch, update, or scale-out to succeed, **the requested resource must be within the quota limits of the associated provider *and* the project**. On violation, a notification shows the **associated project**, the **associated account** (if applicable), and the **reasons for the violation**. The flow runs in reverse too: a **scale-down or application delete** releases consumed resources **back into the available quota pool**.

Day-to-day quota management happens on the same **Policies tab**, and its scope depends on Self-Service itself: with **Self-Service disabled** in your Prism Central instance, quotas can be defined and managed **only for Nutanix (AHV)**; with **Self-Service enabled**, for **Nutanix (AHV) and VMware accounts**. From that tab you can **enable or disable project-level quota checks**, **assign quota limits for the project**, **edit quota limits for the associated Nutanix and VMware accounts within the project**, and **view the quota utilization report** — which lets a **Prism admin and a project admin** view and analyze the **project-wise usage of infrastructure resources for each cluster**.

## 2.13 The Scheduler — lifecycle actions on a clock

The **Scheduler** schedules **application actions and runbook executions**, supporting **recurring and one-time jobs** for critical operations across the application life cycle. Schedulable items: any **user-defined application action**, **application snapshot create/restore — only on AHV** — and the pre-defined **system actions: Start, Stop, Restart, Delete, and Soft Delete**. The module's example: schedule a **Stop** and a **Start** action on a single-VM Self-Service application to run at a particular date and time.

Two entity types are supported — **application actions** (Start and Stop at a chosen date and time, plus custom-defined actions and the AHV snapshot create/restore actions) and **runbook executions** (runbooks scheduled to run at a particular date and time).

> [!info] Scheduler jobs have role ownership
> A user can modify a job *you* created if they have **access to the entity** *and* **Allow Collaboration is enabled** in the associated project — a developer's job on an application is editable by any consumer with access to that same application. With Allow Collaboration **disabled**, **only the job's creator can modify it**.

## 2.14 Projects — the self-service container, and a two-team scenario

Everything above — accounts, quotas, environments — is stitched together by the **project**: a **framework to which you add users and groups, infrastructure, and environment**, letting Self-Service users at different levels use available cluster resources to create blueprints. A project defines:

- The **user accounts and groups** that can create blueprints and deploy Marketplace applications.
- The **networks** used when an application is deployed.
- The **configuration of VMs** in blueprints — **vCPUs, RAM, storage, base images**, and **Cloud-Init or Sysprep scripts**.
- The **quota and snapshot policy definitions**.
- The **credentials** that authenticate user access to various services in Self-Service.

This is the same object you drove at task level in [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]], where a project decided who could build a VM and against which limits; now you've seen the machinery underneath — accounts feeding it, quotas bounding it, the Policy Engine policing it.

> [!example] The hybrid-cloud, two-team scenario
> **Problem:** a customer has a hybrid cloud — AHV on-prem and Microsoft Azure — and two teams: one for on-prem, one for Azure. They want the Marketplace's self-service, but the on-prem team must **only deploy on AHV and never see the Azure team's VMs**, and the Azure team must **only deploy on Azure and never see the AHV VMs**.
> **Solution:** two accounts, two projects, RBAC doing the isolation. Create **two separate accounts** (one AHV, one Azure); create **two projects** (one per team) and use **RBAC** to control who sees what, so the on-prem project contains only the AHV account and the cloud project only the Azure account. Finally, **configure the environment for each project** — with the Marketplace, it's a requirement that **the environment is completed for the accounts and operating systems the blueprint will use**.

## 2.15 The NCM Marketplace — the storefront that makes it self-service

The chapter closes where consumers live. The **NCM Marketplace** provides consumers and publishers a **common platform to instantly consume app resources**, with **provisioning options based on roles**. It ships **pre-seeded and validated blueprints** — ready for piloting new tools with developers and collaboratively deciding adoption — and you can create custom blueprints and publish them to the Marketplace too. The catalog has three categories:

| Marketplace category | What it holds |
|---|---|
| **Hybrid Cloud Apps** | Third-party or open-source applications **developed and certified by Nutanix** — e.g. **LAMP, Icinga, CouchDB, Docker Swarm** — deployable not just on Nutanix but also on **VMware or public clouds**. |
| **Custom Apps** | Applications configured through **app blueprints** in Self-Service, then **approved and published by an administrator** for end-user consumption. |
| **Runbooks** | **Collections of tasks configured to run sequentially at different endpoints**, built in Self-Service, approved and published by an administrator. |

Note the governance thread in the last two rows: nothing consumer-facing reaches the Marketplace without an **administrator's approval and publish step** — the same "freedom for consumers, control for administrators" balance the chapter opened with, now visible as a workflow.

## Key takeaways

- **Self-Service** (formerly Calm) automates the whole application lifecycle — **Request → Approval → Provisioning → Management → Scaling → Reclamation → Decommission** — across **AHV, VMware (Nutanix and non-Nutanix), AWS, AWS GovCloud, GCP, and Azure**, with RBAC for control.
- **Enablement floors**: PC memory **4 GB small / 8 GB large** (Marketplace adds **+2 GB / +4 GB**, x-small unsupported); **AHV and ESXi on Nutanix only** — never Hyper-V or vSphere Essentials; configure a **unique data services IP** and *never change it after enablement*.
- **Environment prep precedes blueprints**: images must exist in Prism Central first; SSH keys optional; LDAP/OpenLDAP to authenticate users and their privileges.
- **Categories** are key-value groupings that policies bind to; provider **accounts** are where apps land — registered AHV clusters are auto-added, a **remote Prism Central** must be added as an account *and to the project*, with **image checkout on the destination Prism Element cluster** before the first blueprint launch.
- **Policy Engine** (VM: **4 vCPUs / 6 GiB / 40 GiB**, IP from the PC network, Marketplace enabled first, upgraded via **LCM**) enforces quotas, approvals, VPC-tunnel orchestration, and the Scheduler.
- **Quotas** live at account and project levels; a project ceiling sits **between the sum of in-project account quotas and the sum of global provider quotas**; checks fire at launch/update (single-VM) and launch/update/**scale-out** (multi-VM); scale-down and delete release quota back.
- **VPC tunnels** need Flow Virtual Networking, the Network Controller, an external subnet on the VPC, **TCP `2222`** to the Policy Engine, **`22`/`5985`** on the target, and a tunnel VM of **2 vCPUs / 2 GiB / 10 GiB**.
- **Marketplace catalog**: **Hybrid Cloud Apps** (Nutanix-certified — LAMP, Icinga, CouchDB, Docker Swarm), **Custom Apps**, and **Runbooks** — the latter two always admin-approved and published.

## Test yourself (module knowledge checks)

1. **Which of the following are use cases for Self-Service? (Choose two.)**
   - ✅ Automate infrastructure deployment using blueprints.
   - ☐ Automatically remediate and resolve cluster alerts and events.
   - ☐ Schedule and manage live migration of VMs to address resource contention.
   - ✅ Build a developer self-service portal with the Marketplace.
   - ☐ Facilitate cost governance when managing multiple cloud and on-prem deployments.

   *Blueprint-driven automation and team self-service through the Marketplace are two of the module's five use cases; alert remediation, live-migration scheduling, and cost governance never appear in that list.*

2. **Before you enable Self-Service, you can optionally choose to configure LDAP. Why would you choose to do this?**
   - ☐ If configured, LDAP can be configured in blueprints, allowing authentication to be automatically set up when an application is deployed.
   - ✅ If configured, LDAP allows you to authenticate Self-Service users and determine their privileges/level of access.
   - ☐ If configured, LDAP allows admin users to access and manage Self-Service outside of Prism Central, using the custom Self-Service management interface.

   *The module is explicit: configure LDAP or OpenLDAP in Prism Central to authenticate users or groups of users for Self-Service — authentication and privileges, nothing more.*

3. **Match the term with its description.**
   - ☐ Quota
   - ✅ Account
   - ☐ Project
   - ☐ Runbook

   *The description paired here is "cloud services, baremetals, or existing machines that you can use to deploy, monitor, and govern your applications" — the module's verbatim definition of a provider **Account** (a Quota is a usage limit, a Project is the users/infrastructure/environment framework, a Runbook is a sequential task collection).*

4. **An administrator has set up Self-Service in a multi-Prism Central environment. After adding a remote Prism Central account to the host Prism Central, the administrator is unable to deploy blueprints to it. What could be the possible reasons? (Choose two.)**
   - ✅ The remote Prism Central was not added to the project before blueprint creation.
   - ☐ The remote Prism Central is running on an unsupported hypervisor.
   - ✅ Image checkout was not performed on the destination Prism Element cluster.
   - ☐ The host Prism Central is not registered to any cluster.
   - ☐ The Policy Engine is not enabled.

   *The module's multi-PC rules: add the remote PC account **to your project before creating and launching a blueprint**, and perform the **image checkout on the destination Prism Element cluster** before the first blueprint launch.*

---

Next chapter: [[Nutanix/NMCAA/03_Blueprints_and_Runbooks|03 — Blueprints & Runbooks]], where applications become deployable, repeatable artifacts.
