---
tags: [nutanix, learning, blueprints, runbooks, self-service, automation]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NMCAA Online 6.10, Module 3 "Working With Blueprints and Runbooks"
---

# Chapter 03 — Working With Blueprints & Runbooks

> Up: [[Nutanix/NMCAA/NMCAA|Nutanix NMCAA index]] · Prev: [[Nutanix/NMCAA/02_Self_Service_Automation|02 — Self-Service Automation]] · Next: [[Nutanix/NMCAA/04_Advanced_Self_Service|04 — Advanced Self-Service]]

**In this chapter** we build the things chapter 02's foundation exists to deliver. [[Nutanix/NMCAA/02_Self_Service_Automation|02 — Self-Service Automation]] gave us projects, accounts, environments and an empty marketplace; here we fill it, learning to create **blueprints** (single-VM and multi-VM), push them through the **Marketplace Manager** publishing pipeline, manage the resulting applications, and automate everything else with **endpoints and runbooks**. If [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04]] showed you Self-Service applications from the admin's chair, this chapter seats you in the blueprint developer's.

---

## 3.1 Blueprints — the framework behind every Self-Service application

A **blueprint** is the framework for every application that you model by using Self-Service. Blueprints are **templates that describe all the steps required to provision, configure, and execute tasks** on the services and applications you create: you build one to represent the architecture of an application, then run it **repeatedly** to create an instance, provision, and launch that application. One blueprint, many application instances — that reusability is the entire point.

Blueprints come in two shapes, and the choice follows the application you intend to deploy:

- **Single-VM blueprint** — a framework to create and provision an instance and launch apps that require **only one virtual machine**. Its calling card is speed: single-VM blueprints let you quickly provide **Infrastructure-as-a-Service (IaaS)** to your end users.
- **Multi-VM blueprint** — a framework for apps requiring **multiple VMs**, where you define the underlying infrastructure of the VMs, the application details, and the actions carried out on the blueprint **until the termination of the app**.

> [!info] A note on names
> The course's diagrams still carry the heritage branding (the intro figure is titled *Introduction to Calm Blueprints*): **Calm** is the old name for what Prism Central now calls **Self-Service**, and published items land in the **NCM Marketplace**. All three names describe the same machinery.

## 3.2 The Self-Service DSL — automating the automation

Before we build blueprints by hand, it's worth knowing you can build them — and everything around them — in code. The **Self-Service Domain-Specific Language (DSL)** is a specialized, **open-source, Python-based programming language** that lets you define and automate tasks and application workflows within your blueprints and runbooks. It also supports executing **CLI commands**, so you can use Self-Service features and functionality conveniently, efficiently, and automatically.

Why reach for the DSL when the canvas is right there? The module gives five advantages:

- **Ease of use** — a straightforward interface for interacting with your project: run key actions directly from the command line with short, easy-to-remember commands, without navigating complex GUIs or writing extensive code.
- **Efficient automation** — trigger specific actions programmatically in Python and fold Self-Service into larger automation pipelines or processes; automate complex task sequences and repetitive operations with minimal manual intervention.
- **Accessibility** — a platform-agnostic means of interacting with Self-Service: run commands from local machines, servers, or containerized/virtualized environments.
- **Portability** — a CLI interface doesn't depend on any specific operating system or graphical environment (unlike a GUI), so the automation travels to a wide range of environments.
- **Version control and reproducibility** — store DSL modules in **Git or GitLab**, track changes, and guarantee the same actions execute consistently across environments and team members.

And four situations where it shines: **create app blueprints** (e.g. a web-server blueprint defining the VM, its OS, the software packages, and advanced capabilities); **manage applications** (start, stop, restart, or any custom Day-2 action); **automate tasks with runbooks** — a runbook being *an automation workflow with a sequence of tasks that you can run on different endpoints* (file that away for §3.12); and **run Self-Service features** such as Approvals, Job Scheduling, and Launching Marketplace Items.

## 3.3 Anatomy of a blueprint — the components

![[04_main-components-blueprint-v1.jpg]]

Every blueprint — single-VM or multi-VM — is assembled from the same shelf of parts. The course defines six primary components, and their *relationships* matter as much as their definitions:

| Component | What it is |
|---|---|
| **Application profile** | Different combinations of service, package, and VM (infrastructure choices) within one blueprint — you pick one at launch |
| **Service** | Logical entity exposed by an **IP address**, spanning **all** application profiles, managed by Self-Service |
| **Substrate** | The underlying **cloud + VM instance** pair — Self-Service's infrastructure abstraction layer |
| **Action** | A runbook that accomplishes a particular task on your application, enforcing order of operations across services |
| **Package install / uninstall** | Operations run at Create and Delete time, **unique to each application profile** |
| **Pre-create / Post-delete tasks** | Tasks run **before** a service is provisioned / **after** it is deleted |

**Application profiles** are the multi-platform trick: they let the *same* set of services and packages run on different platforms. A profile determines **where an application should run** — on a Nutanix provider account or on an Azure account, for example — and controls **T-shirt sizing**: the value of a variable might change based on selecting a small or a large instance of the application. You select the profile while launching the blueprint.

**Services** are how the application talks to the world: end users and services communicate with each other over a network via their **exposed IP addresses and ports**.

**Substrates** are what make profiles possible: when you select the desired cloud, Self-Service displays all the fields required for creating a virtual machine instance on that particular cloud — that combination of fields is the substrate. Because it's the abstraction layer, Self-Service can change **where or how applications are deployed simply by changing the substrate**.

**Actions** are where the taxonomy deepens. They automate any process — **backup, upgrade, new user creation, clean-up** — and enforce an order of operations across services. They split along two axes: *profile vs. service*, and *system-defined vs. custom*:

- **Profile actions** run on the whole application: **Create** runs when you launch the blueprint, **Stop** gracefully stops the application when you don't need it for a period, **Start** brings it back to running state. **System-defined profile actions** are automatically created by Self-Service in every blueprint and underlying application, and the developer **cannot directly edit their tasks or task order**. **Custom profile actions** are created by the developer to expose a set of operations to the application user — common ones are **Upgrade, Scale In, and Scale Out** — with individual tasks manually added in the desired order.
- **Service actions** run on an individual service. The critical restriction: they **cannot be run directly by the application user**, only indirectly via a profile action or a package install/uninstall. System-defined service actions run only when the corresponding profile action runs (the Stop service action fires when a user runs the Stop profile action). Custom service actions capture repeatable operations — e.g. if the App service should fetch new code from git during **both** Create and Upgrade, write one custom service action and reference it in both, rather than maintaining two duplicate task sets.
- **Custom actions** — the most common a developer adds are **Scale-In** and **Scale-Out**. Scale-In decreases the number of **replicas** of a service deployment; Scale-Out increases them. In both cases, the number of instances added or removed **per action is defined in the blueprint, while configuring the task in the profile-level action**.

> [!important] The action rules that get tested
> - **System-defined actions exist in every blueprint** — and their tasks/order **cannot be edited** by the developer.
> - **Service actions can never be run directly by the application user** — only via a profile action or a package install/uninstall.
> - **Scale-In/Scale-Out replica counts live in the blueprint**, configured in the profile-level action's task.

**Package install/uninstall** operations run when you first launch a blueprint or when you finally delete the entire application — in other words, during the **Create or Delete profile actions** — and they are **unique to each application profile**, so task contents can vary by underlying cloud or by size. Their classic job is installing software:

> [!example] Package install
> Install PostgreSQL on the provisioned VM with `sudo yum -y install postgresql-server postgresql-contrib`.

**Pre-create and post-delete tasks** bracket a service's life. A **pre-create** task runs *before* the service is provisioned — e.g. fetch static IP addresses from an **IPAM service** up front, which restricts the broadcast traffic needed to obtain IPs during provisioning. A **post-delete** task runs *after* the service is deleted — e.g. release those assigned IP addresses, again restricting broadcast traffic.

Beyond the six primaries, Self-Service has four configuration-specific components that appear inside blueprint settings:

| Component | Role |
|---|---|
| **Macros** | Part of a templating language for Self-Service scripts, **evaluated by the execution engine before the script runs**; make scripts generic and workflows reusable |
| **Variables** | User-defined or added by Self-Service; always present in the context of an entity, directly accessible in scripts on that entity **or any of its child entities** |
| **Categories** | Metadata **key + values** labels on cloud resources, used for cost allocation, reporting, compliance, security |
| **Dependencies** | One service's reliance on another (or several) for properties such as IP addresses and DNS names; they define task execution order |

> [!example] Dependency ordering
> If **service 2 is dependent on service 1**, then **service 1 starts first and stops after service 2** — dependencies govern both bring-up and teardown order.

Macros get a fuller treatment in §3.10, and much deeper coverage in the next chapter.

## 3.4 Credentials — one identity story, four places

Blueprints need to log into the machines they create. **Credentials** abstract identity settings while connecting to an external system and authenticate a user to access various services in Self-Service, supporting **key-based and password-based authentication**. The subtlety — and the trap — is that credentials live at **four levels**, each with different rules:

- **Environment** — this is chapter 02 territory: a **Project Admin** adds multiple credentials and configures VM default specifications for each selected provider as part of the project/environment configuration. An environment must be configured *before* anyone launches an application from the marketplace, and the recommendation is **at least one credential of each secret type (SSH or password) defined under each environment**. At launch, these values are **patched wherever the credential values are empty**.
- **Blueprints and runbooks** — developers add credentials directly to a blueprint; they are **referenced after the VM is provisioned**. Self-Service supports **export and import of blueprints across different Prism Central or Self-Service instances, along with the secrets**: the developer encrypts credentials with a **passphrase** and decrypts them on the other instance with the *same* passphrase to create the blueprint copy.
- **Marketplace** — all **global** marketplace items ship with **empty** credential values; **locally published** blueprints can carry the values *if* the developer enabled **Publish with Secrets** (§3.9). When you launch a marketplace item, credentials are patched wherever the value is empty; if the project's environment has **multiple credentials of a particular type**, you get the option to select which one to use for the launch.
- **Applications** — owners can change an application's credential value **multiple times, until the application is deleted**; when an action is triggered, the **latest value available at that point** in the application instance is used.

> [!warning] Two credential traps
> - Credentials defined in a project's **environment** have **no significance or impact** on the credentials you define **within the blueprint** — separate worlds, no inheritance.
> - Changing a credential at the **application** level does **not** impact the value at the corresponding **blueprint** level.

## 3.5 Creating a single-VM blueprint

The fast path to IaaS starts on the **Blueprints** page: select **+ Create Blueprint** and choose between **Single VM Blueprint** and **Multi VM/Pod Blueprint** — single-VM blueprints can be created with your **Nutanix, VMware, AWS, GCP, or Azure** accounts. A single-VM blueprint provides several configuration pages: basic VM configuration plus advanced configuration (credentials, package install, package uninstall). The setup process is similar across infrastructure types and involves **four broad tasks**:

1. Updating **blueprint settings**.
2. Providing **VM details**.
3. Specifying **VM configuration**.
4. (Optional) Configuring **advanced options**.

> [!warning] Prerequisites
> Before creating blueprints: a **project** must exist and an **environment** must be configured, and **Prism Element must be registered with your Prism Central**.

The four wizard steps, in order:

- **Step 1 — Blueprint Settings**: name the blueprint, provide a brief description, select the **project** and the **environment**. This step is common for all provider accounts.
- **Step 2 — VM Details**: provide a VM name and associate a **provider account** and an **operating system** with the blueprint. Also common for all providers.
- **Step 3 — VM Configuration**: multiple sections — **General Configuration, Disks, Boot Configuration, Categories**, and others. In General Configuration you: select the **cluster**; edit the VM name (optional); enter **vCPUs, cores per vCPU, and memory**; select **guest customization** (to customize the default OS properties); select the **OS disk image**; select a **firmware type**; select a **category** (tagging the VM to a defined category in Prism Central); and add a **network adapter with a subnet**.
- **Step 4 — Advanced Options (optional)**: four areas — **adding credentials** (to enable packages and actions), **checking the logon status** of the VM after provisioning, configuring **pre-create, post-create, or post-delete VM tasks and packages**, and **adding an action**.

> [!tip] The runtime icon
> Want the consumer to override a default at launch? Select the **runtime icon in the upper right of each field** — any setting with runtime enabled lets the launching user **overwrite the default value**. That toggle is the difference between a rigid template and a consumable one.

## 3.6 Launching a blueprint — two views of the same form

Launching a blueprint deploys your application and starts it. As an admin, the blueprint launch page gives you **two views**, and switching between them is how you QA your own work:

| View | Shows | Why use it |
|---|---|---|
| **View as Consumer** | Only the **editable fields** consumers require | Preview the simpler launching experience your consumers will get |
| **View as Developer** | **All** editable and non-editable fields | Verify how you configured each field and the experience that configuration provides |

Once the configuration is complete, **deploy the blueprint for validation**: the system validates the provided **platform-specific data against the selected provider**. If validation fails, an error message appears; if it succeeds, the application becomes available on the **Applications page**, from which you launch it.

## 3.7 Creating a multi-VM blueprint — seven tasks and a canvas

![[04_creating-a-multi-vm-blueprint-v1.jpg]]

Multi-VM blueprints (also available for **Nutanix, VMware, AWS, GCP, or Azure**) come into play once a provider is configured and a project exists, and the process broadly involves **seven tasks**:

1. **Adding a credential** — authenticate a user to access services with **SSH keys or a password**.
2. **Adding a service** — services are the **virtual machine instances, existing machines, or bare-metal machines** you provision and configure with Self-Service; each exposes the IP address and ports on which requests are received. Provision a single-service instance or multiple services, per your application's topology.
3. **Configuring the VM, package, and service for your provider account** — define the underlying infrastructure, application details, and actions carried out until the application's termination.
4. **Adding and configuring an application profile** — the service/package/VM combinations from §3.3, selected at launch.
5. **Creating an action** — a set of operations run on the application created by running the blueprint.
6. **(Optional) Adding and configuring Scale Out and Scale In** — add or remove resources such as VMs to manage load.
7. **Setting up the service dependencies** — define the order in which tasks must be executed.

The multi-VM blueprint editor is built around a canvas — the course's example canvas holds **two VMs with their services**:

![[04_Example-multi-Vm-canvas-v2.jpg]]

Three working areas, and the division of labor between them:

- **Application Overview panel** (left) — choose what to configure: add and configure **application profiles and services**, then configure **actions, snapshot and restore configurations, and VM update configurations**.
- **Blueprint Canvas** (center) — visually build and configure the application. Add **custom tasks and actions for each service** and configure them in the inspector panel; with multiple services, **set dependencies by selecting the dependency icon and dragging it to the service** you want to create the dependency on.
- **Inspector Panel** (right) — the selected application profile or service appears here for editing. When configuring a service it offers three tabs: **VM** (essential VM configuration information), **Package** (specify the package name and create tasks to install or uninstall it — task types include **Execute, Delay, HTTP, and Set Variable**), and **Service** (define the **number of replicas** and, if needed, add **service-level variables** that enable dynamic configuration during deployment or throughout the application lifecycle).

> [!example] What the course actually builds
> The module's demos construct the classic three-tier application — a **MySQL database service**, an **Apache web server service**, and a **load balancing service** — followed by a simulation wiring the **service dependencies** between them. The capstone exercises launch a full **LAMP stack** and configure Day-2 operations and an approval policy on top of it.

## 3.8 Day-2 — managing, scaling, updating, cloning and deleting applications

After a blueprint launches successfully, the application appears on the **Applications** tab in Self-Service. Selecting **Manage** opens the Application details page, showing the application name, **source blueprint**, state, application owner, creation time, last updated date, and **cost details**. From here you run application-level actions — **create, start, restart, stop** — and advanced actions such as **cloning the application, creating or restoring snapshots, and updating VM configuration**.

**Scaling.** As a blueprint developer, you can add **update configurations** for a service in the blueprint. The feature updates the VM of a *running* application to a higher or lower configuration — vCPU, memory, disks, networking, or categories (tags) — **with minimal downtime** on a running production application.

> [!warning] Live VM-update platform support
> Updating the VM configuration of a running **multi-VM** app is supported on **Nutanix and VMware** platforms only, and the update process on Nutanix/VMware is **different from other providers**. Two steps: **add an update configuration to the app blueprint**, then **run the corresponding action from the Manage tab** of the application.

**Updating actions and credentials.** On a single-VM application you can add or update **credentials, custom actions, post delete tasks, or package uninstall tasks** from the **Overview** tab: open the **Update** dropdown and select **Update Actions and Credentials**, then select and update the required fields.

> [!warning] Runtime editability is a design-time decision
> Dynamic variables are **runtime editable by default**, but you **cannot mark a variable as runtime editable if you add it while updating an app** — that flag must be set when the variable is created.

**Cloning.** From the **Overview** tab, available with **Nutanix, VMware, or AWS** as the provider. The clone has the **same VM configuration as the source application**: select **Clone**, enter name and description, **Save**.

**Deleting.** From the **Manage** tab, two flavors — and the difference is a favorite exam distinction:

> [!important] Delete vs Soft Delete
> - **Delete** removes the application **including the underlying VMs on the provider side**.
> - **Soft Delete** removes the application from the **Self-Service environment only** — the VMs live on at the provider.

## 3.9 The Marketplace — publishing what you built

Chapter 02 introduced the marketplace as the consumer's storefront; this is the publisher's side of the counter. The **Marketplace** provides **preconfigured application blueprints and runbooks for instant consumption** — a common platform for publishers and consumers.

The **Marketplace Manager** is the admin console for it: manage custom blueprints, marketplace application blueprints, and runbooks — **approve, reject, launch, publish, unpublish, assign a category, and select projects** for a blueprint. It organizes the pipeline into two tabs: **Approved** (the list of approved blueprints and runbooks) and **Approval Pending** (those awaiting approval).

The publishing lifecycle runs in four moves:

1. **Submit.** After you configure a blueprint, submit it for approval from the administrator. In the **blueprint editor**, select **Publish**; the **Publish Blueprint** window opens with two tabs. On the **General** tab: choose to publish a **new blueprint or a new version of an existing one**, enter the name, the **version in `x.x.x` format**, and an optional description; optionally add an icon (**Change** → upload an image from your computer). Two toggles matter here — enable **Publish with Secrets** to include secret variables such as credentials from the blueprint, or enable **Publish without platform-dependent configuration** to clear all the platform-dependent fields and macros used in the Blueprint VM configuration (making the item portable across platforms). On the **Change Log** tab: describe the changes from the last version (required when publishing a new version). Then **Submit for Approval**.
2. **Approve.** In the Marketplace Manager's **Approval Pending** tab, select the blueprint or runbook and, from the inspector panel, select the **approve check mark**.
3. **Publish.** In the **Approved** tab, select the approved item; in the Inspector Panel select the **category**, verify or select **one or more projects**, select **Apply**, then **Publish**. The blueprint or runbook is published in the **NCM Marketplace**.
4. **Unpublish / Delete.** **Unpublish** (from the **Approved** tab, via the inspection panel) removes an item you no longer want listed — and you can republish it later if necessary. **Only unpublished items can be deleted**: to delete a published item, unpublish it first. The delete itself lives in the inspector panel's **Delete** icon, reachable from either the **Approval Pending** or the **Approved** tab.

> [!example] The module's marketplace loop
> The exercises run the full circle: publish a single-VM blueprint to the marketplace, launch a blueprint *from* the marketplace, unpublish and delete it — then **import the deleted single-VM blueprint back in** (the passphrase-protected export/import from §3.4) — and finally publish a pre-seeded blueprint and launch it into a running application.

## 3.10 Script types and macros — the code inside the tasks

Every task in a blueprint ultimately runs code. **Self-Service scripts** are the automation scripts you use to define or customize the behavior of application blueprints — serving infrastructure provisioning, application configuration, customization and integration, and lifecycle management. Three flavors, each with a distinct engine:

| Script type | What it is |
|---|---|
| **eScript** | A built-in, **restricted Python interpreter** that allows Python code to run **on Prism Central in a controlled manner** |
| **Shell** | A string of commands for a **UNIX shell** (a command-line interpreter); the commands come together as a single script that the shell sees and runs |
| **PowerShell** | A scripting language and command-line shell built on the **.NET Common Language Runtime (CLR)** — a multi-platform solution supporting task automation on **Windows, Linux, and macOS** |

**Macros** deserve their own paragraph, because they change *when* code gets its values. Macros are part of a **templating language for Self-Service scripts**, **evaluated by Self-Service's execution engine before the script is run** — they give scripts access to the values of **variables and properties set on entities**, whether user-defined or system-generated, and make scripts generic and workflows reusable. Macros support six entities: **Application, Deployment, Service, Package, Virtual machine, and Runbooks**.

> [!info] Chapter 04 picks this thread up
> Variables, macros and a shared library get a whole module of their own next — this section is only the cameo appearance.

## 3.11 Endpoints — aiming the automation

Blueprints aim at services they created themselves; runbooks need a target you point at. **Endpoints** are the target resources where the defined tasks in a blueprint or runbook are run — a **collection of IP addresses or VMs**, where the VM collection can be a **static selection or dynamic, with filter rules applied**.

Endpoints come in three types: a **Linux machine**, a **Windows machine**, or an **HTTP service endpoint**. For the Windows and Linux types you can also select **virtual machines as the target type** — useful when you need to run a set of scripts on multiple VMs and then restart them (the course's example: **upgrading software on your VMs**). After selecting VMs as the target type, you select the **provider account**, which lists all associated VMs; you can filter the list and either select VMs manually or enable **automatic selection of the filtered VMs**.

Creating one: in Prism Central navigate to **Self-Service** > **Endpoints** and select **Create Endpoint**. The course example sets the endpoint type to **Linux** (Windows and HTTP are the alternatives) and the target type to **VMs** — connecting to virtual machines rather than static IP addresses. A **Nutanix local account** serves as the provider and lists the associated VMs; you then pick them manually or use **Auto Select VMs** with filters that narrow the list by attributes like **name, tags, or resource usage**.

> [!important] Filters resolve at execution time
> The **actual resolution of VMs based on the filters occurs at runbook execution time** — the endpoint dynamically targets the correct resources when the automation runs. A VM that starts matching the filter *after* the endpoint was created is still caught by the next run.

Deleting one requires the **developer role**: on the Endpoint page, select the endpoint, choose **Delete** from the **Action** list, and confirm in the Delete window.

## 3.12 Runbooks — automation without an application

![[04_Runbooks.png]]

A **runbook** is a framework to automate routine tasks and procedures **across multiple applications without the involvement of a blueprint or an application** — equivalently, a **collection of tasks defined to run sequentially at different endpoints**. That is the distinction that matters: blueprints provision and manage applications; runbooks are free-floating task sequences you aim at endpoints.

The task types you can define in a runbook form the heart of runbook design:

| Task | What it does |
|---|---|
| **Execute** | Run **Shell, PowerShell, and eScript** (custom Python) scripts |
| **Set Variable** | Run a script and create variables |
| **Delay** | Set a delay interval between two tasks or actions |
| **HTTP** | Perform **REST calls** to an HTTP endpoint |
| **While Loop** | Iterate over multiple tasks **until the defined condition is met** |
| **Decision** | Define different flows or paths **based on the exit condition** |
| **VM Power On** | Power on the VMs present in the **VM endpoint type** |
| **VM Power off** | Power off the VMs in the VM endpoint type |
| **VM Restart** | Restart the VMs in the VM endpoint type |
| **Database Operation** | Configure database management–related tasks |

**Creating** one: navigate to the **Runbook** page in Self-Service and select **Create Runbook**. On the Create Runbook page, add the runbook name and description, select the **project**, and optionally provide a **default endpoint**, then **Proceed**. On the **Editor** tab, click **+Add Task** — the course's example adds an **Execute** task that runs a shell script.

**Publishing**: to make a runbook available at the Marketplace, you must **submit the runbook for publishing**; after it is approved and published, members from different projects can view and execute it from the Marketplace. The submission process is **identical to publishing a blueprint** (§3.9).

> [!warning] Published runbooks are frozen
> You **cannot modify a runbook after it is published**. Members of projects the runbook is assigned to can **run** it or **clone it within their own project** from the marketplace — the published original is immutable. Updating means unpublish, edit, republish.

**Manual execution**: on the Runbook page, select the runbook and choose **Execute** from the **Action** drop-down menu. On the Execute Runbook page you can (optionally) **change the endpoint** or **update the added variables** — but only those variables **marked as runtime editable when they were added to the runbook**.

**Automatic execution**: with the **X-Play and Self-Service integration in Prism Central 2024.1 and later**, you can use the automation capabilities of **playbooks** to execute a runbook created in Self-Service. A playbook can be configured to execute a **marketplace runbook or a non-marketplace runbook**, using the playbook action **`Execute a Self-Service Runbook`**.

## 3.13 A runbook in action — the application audit scenario

The module closes the runbook story with a scenario, and it's the cleanest illustration of *when* a runbook is the right tool rather than a blueprint:

> [!example] The audit request
> An admin is asked to **compile a list of all the applications deployed by Self-Service and submit a report at the earliest**. No provisioning, no application lifecycle — just an inventory task across everything Self-Service manages.
>
> **Solution:** create a **runbook** that lists all the applications deployed by Self-Service and then generates the report. Routine task, multiple targets, no blueprint or application involvement — precisely the runbook's job description from §3.12.

## Key takeaways

- A **blueprint** is a template describing **all the steps to provision, configure, and run tasks** on services/applications; **single-VM** = fast IaaS, **multi-VM** = full architecture managed until app termination.
- Blueprint components: **application profiles** (platform + T-shirt sizing, chosen at launch), **services** (IP-exposed, span all profiles), **substrates** (cloud + VM abstraction), **actions**, **packages** (run at Create/Delete, per-profile), **pre-create/post-delete** tasks; plus **macros, variables, categories, dependencies** (service 1 starts first and stops after service 2).
- Action rules: **system-defined actions exist in every blueprint and can't be edited**; **service actions can't be run directly by users** (only via profile actions or package ops); **Scale-In/Out replica counts are defined in the profile-level action**.
- **Credentials** live at four levels — environment (patched where empty at launch, one per secret type), blueprint/runbook (**passphrase**-encrypted export/import), marketplace (**Publish with Secrets**), application (changeable until deleted). Environment credentials **don't** affect blueprint ones; app-level changes **don't** touch the blueprint.
- Construction: single-VM = **4 tasks** (settings → VM details → VM configuration → optional advanced options) with the **runtime icon** marking consumer-editable fields; multi-VM = **7 tasks** on a canvas of **Application Overview panel + Blueprint Canvas + Inspector Panel** (VM/Package/Service tabs; package task types **Execute, Delay, HTTP, Set Variable**; dependencies via the dependency icon); launch offers **View as Consumer/Developer** and **validates platform-specific data against the selected provider**.
- Day-2: running-app VM updates on **Nutanix/VMware only** (update configuration + action from Manage tab); clone on **Nutanix/VMware/AWS**; **Delete** removes provider VMs, **Soft Delete** leaves them.
- Marketplace flow: **Publish → Submit for Approval → approve check mark → category + projects → Apply → Publish** (version `x.x.x`, optional **Publish with Secrets** / **Publish without platform-dependent configuration**); **only unpublished items can be deleted**.
- **Runbooks** = sequential task sets (10 task types) run at **endpoints** (Linux/Windows/HTTP; static or filtered VM selection, **resolved at execution time**); **published runbooks can't be modified** (run or clone only); X-Play (PC **2024.1+**) executes them via **`Execute a Self-Service Runbook`**; the audit scenario (list all Self-Service apps + report) is the canonical runbook use case.

## Test yourself

1. **What is a blueprint in Nutanix Self-Service?**
   - ✅ A template that describes all the steps required to provision, configure, and run tasks on the services and applications that are created.
   - ☐ A mechanism for exposing simple configuration choices to end users at the time of application deployment, such as where the application should run.
   - ☐ A logical entity exposed by an IP, which spans all application profiles, and is managed by Self-Service.

   *The two distractors are literally the definitions of an application profile and a service — a blueprint sits above them as the full template.*

2. **Match the blueprint component with its description.**
   - ✅ Services
   - ☐ Application Profile
   - ☐ Substrate
   - ✅ Credentials

   *The correctly matched components were **Services** (a logical entity exposed by an IP address, spanning all application profiles) and **Credentials** (abstracted identity settings for connecting to external systems); Application Profile and Substrate did not match the given descriptions.*

3. **A _______________ is a framework to automate routine tasks across multiple applications without the involvement of a blueprint or an application.**
   - ☐ Playbook
   - ☐ Play
   - ✅ Runbook
   - ☐ Endpoint

   *That is the runbook's definition verbatim — playbooks (X-Play) are the things that can trigger runbooks, and endpoints are merely their targets.*

4. **What does 'publishing a blueprint' mean?**
   - ☐ Deploying an application from a blueprint that is available in the Marketplace.
   - ✅ Making a blueprint available in the Marketplace so that users can deploy the associated application.
   - ☐ Saving a blueprint to an external location outside of Self-Service to be available for external users.
   - ☐ Saving a blueprint to the Self Service library.

   *Publishing is the publisher-side act of listing the blueprint in the Marketplace; deploying is what consumers do with it afterwards.*

---

Next chapter: [[Nutanix/NMCAA/04_Advanced_Self_Service|04 — Advanced Self-Service]], where blueprints get variables, macros and a shared library.
