---
tags: [nutanix, learning, self-service, calm, automation]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NMCAA Online 6.10, Module 4 "Advanced Self-Service Capabilities"
---

# Chapter 04 — Advanced Self-Service Capabilities

> Up: [[Nutanix/NMCAA/NMCAA|Nutanix NMCAA index]] · Prev: [[Nutanix/NMCAA/03_Blueprints_and_Runbooks|03 — Blueprints & Runbooks]] · Next: [[Nutanix/NMCAA/05_Troubleshooting|05 — Troubleshooting]]

**In this chapter** we parametrize what [[Nutanix/NMCAA/03_Blueprints_and_Runbooks|03 — Blueprints & Runbooks]] built. A blueprint with every value hard-coded serves exactly one workload in one place; Self-Service's advanced features turn it into a living template. **Variables** hold the values that change from deployment to deployment and inherit down the entity tree, **macros** are the templating language that splices those values into scripts before they run, **scripts** define and customize the blueprint's behavior, and the **library** preserves the best tasks and variable types for every blueprint that follows.

---

## 4.1 Variables — the parameter layer of a blueprint

Start with the definition the module's first knowledge check asks for almost verbatim: **variables are properties associated with the services provisioned in blueprints** — the IP addresses, DNS names, and instance IDs of the things a blueprint creates. A variable's value can arrive in three ways: **static** (fixed at design time), **provided at run time**, or **generated during blueprint or action runs** — the third option makes a variable more than an input: it can be a message passed between tasks as the run progresses.

One flavor deserves its own callout. **Secret variables** let you include **sensitive data** in a blueprint **without exposing it to users with limited or fewer permissions** — and the restriction is surgical:

> [!important] Secret variables don't lock people out
> A user with a restricted permissions level **can still modify other parts of the blueprint** — the secret is masked, but the blueprint is not frozen for them.

Variables reach the code that needs them through **variable value inheritance**: **the variable value of a parent entity can be accessed by the child entity unless the properties or variables are overridden by another entity**. The course's example: define `Variable1` on the application profile, and all child entities of that profile can directly access its value in any task or script running on them, as `@@{variable1}@@` — unless another entity overrides it.

![[04_Variable Inhertance resized.png]]
*Variable value inheritance — a parent's value flows down to child entities unless something in between overrides it.*

That leads to the access rule worth memorizing, including the trap in its second half:

> [!important] Variable access syntax — and the replica trap
> Variables are read as `@@{variable_name}@@` within any task **on the entity where the variable is defined and all child entities that inherit it**. Two behaviors matter:
> - Plain `@@{variable_name}@@` delivers **only the value for the corresponding replica** in which the task is running.
> - To get **comma-separated values across all replicas**, use `@@{calm_array_variable_name}@@`.

> [!example] One variable, two replicas
> On a service with **2 replicas**, set a `backup_dir` variable through a set-variable eScript task:
> ```bash
> print "backup_dir=/tmp/backup_@@{calm_array_index}@@"
> ```
> You get `/tmp/backup_0` for replica 0 and `/tmp/backup_1` for replica 1 — each replica sees its own value spliced in, which is exactly what `@@{calm_array_index}@@` (a macro you'll meet properly in 4.4) is for.

*(Deeper reference: the* Variables Overview *section of the **Self-Service Administration and Operations Guide** on the **Support & Insights Portal** — the course's repeated pointer throughout this module.)*

## 4.2 Variable types — custom types and the platform catalog

A variable needs a *type*, and Self-Service lets you build your own: custom variable types are created from **Self-Service → Library → Create Variable Type**, with data types **string, multi-line string, integer, date, time, and list**. The **list** type is the flexible one — its values can be a **static list of values**, or you can **attach a script (an eScript or HTTP task) that retrieves the values dynamically at runtime**. While creating one you **associate a project** with it, and on the same page the **Share** option can share it with **multiple other projects** — the create-then-share pattern the library reuses at the end of this chapter.

![[04_Variable Types.jpg]]
*Creating a custom variable type.*

Alongside custom types, Self-Service ships **system-defined variables** for every platform it can deploy to. The course samples two per platform, collected below so you can see the shape of each family — every platform exposes the instance's address in some form, while the cloud providers add identity data of their own.

| Platform | Variable | What it gives you |
|---|---|---|
| Nutanix | `@@{id}@@` | ID of the platform identifier |
| Nutanix | `@@{address}@@` | IP address of the instance — the one Self-Service uses to access the VM |
| VMware | `@@{platform}@@` | Platform response for a GET query — the provider's response in JSON format |
| VMware | `@@{mac_address}@@` | MAC address of the VM |
| AWS | `@@{aws_instance_id}@@` | Instance ID of AWS |
| AWS | `@@{vm_zone}@@` | AWS zone of the instance |
| GCP | `@@{platform_data}@@` | Platform response for a GET query — JSON format from the provider |
| GCP | `@@{internal_ips}@@` | List of all the private IP addresses |
| Azure | `@@{resource_group}@@` | Resource group name in which the VM instance is created |
| Azure | `@@{address}@@` | IP address of the instance — the one Self-Service uses to access the VM |
| Kubernetes | `@@{K8sPublishedService.ingress}@@` | Load balancer IP for the public service |
| Kubernetes | `@@{K8sDeployement.platform}@@` | Platform data for the deployment |

> [!info] Where the complete lists live
> Each platform's full variable set has its own section of the **Self-Service Administration and Operations Guide** on the **Support & Insights Portal** (*Nutanix Variables*, *VMware Variables*, *AWS Variables*, *GCP Variables*, *Azure Variables*, *Kubernetes Variables*). The two-per-platform sample above is what the course expects you to recognize on sight.

## 4.3 Macros — the templating language that makes scripts generic

A variable holds a value; a **macro** is the syntax a script uses to reach for it. Macros are **part of a templating language for Self-Service scripts**, evaluated by the **execution engine *before* the script is run** — the engine parses each macro, resolves it to a value, and splices that value into the script text, so the script never sees macro syntax at run time. They expose the values of **variables and properties set on entities** — **user-defined or system-generated** (the platform catalog from 4.2 included) — and their purpose is to **make scripts generic and create reusable workflows**: write the script once, let the engine personalize it per deployment.

> [!important] Macro syntax — a knowledge check asks this directly
> Macros require a set of delimiters for evaluation — **`@@{` and `}@@`** — and **everything within these delimiters is parsed and evaluated**. The general form is `@@{variable_name}@@`, where `variable_name` is the name of the variable. Credentials get a two-part form: **`@@{cred_name.username}@@`** and **`@@{cred_name.secret}@@`**, where `cred_name` is the name with which the credential was created.

Macros are supported on six entities: **Application, Deployment, Service, Package, Virtual machine, and Runbooks** — and their scoping **follows the same property inheritance rules as variables**, tying this section straight back to 4.1: a macro visible on a parent entity is visible to its children unless overridden, just like `Variable1` on the application profile.

## 4.4 The macro catalog — built-in, platform, endpoint, and runbook macros

That's the grammar; now the vocabulary. The course groups the macros you'll actually reach for into four families, each answering a different question: **built-in macros** are Self-Service's own conveniences, **platform macros** read the VM's properties from its provider, **endpoint macros** describe *where* a task is running, and **runbook macros** identify *which runbook* is executing. The table collects the course's examples per family (each family also has a complete-list reference section in the same guide).

| Family | Macro | What it's for |
|---|---|---|
| **Built-in** | `@@{calm_array_index}@@` | Dynamically reference elements within an array — process each element in a list or manage resources dynamically |
| **Built-in** | `@@{calm_minute}@@` | Retrieve the numeric minutes — set time-based configurations dynamically within blueprints |
| **Platform** | `@@{platform}@@` | Access **all the properties of the VM** |
| **Platform** | `@@{platform.status.cluster_reference.uuid}@@` | Dynamically reference the **UUID of the cluster** on which the application is deployed / the runbook is executed |
| **Endpoint** | `@@{endpoint.type}@@` | The **type of endpoint** configured in your blueprints — run different actions or scripts based on it, or adjust configurations/behavior dynamically |
| **Endpoint** | `@@{endpoint.index}@@` | The **index of the IP address or VM** in a given endpoint — act on order/sequence, adjusting behavior by position or count |
| **Runbook** | `@@{calm_runbook_name}@@` | Dynamically refer to the **name of the runbook instance** — logging, notifications, any scenario needing the runbook's name |
| **Runbook** | `@@{calm_runbook_uuid}@@` | Dynamically reference the **UUID of the runbook being executed** — logging, auditing, uniquely identifying the runbook instance |

> [!example] Two worked uses from the course
> - **`@@{calm_array_index}@@` for hostnames**: deploying a web application that requires multiple servers, each with a unique host name? The macro can dynamically assign each server a host name from an array of host names during deployment.
> - **`@@{platform.status.cluster_reference.uuid}@@` for cluster-specific operations**: in the VM configuration of a blueprint, add a script task whose script uses the macro to retrieve the cluster UUID and perform a cluster-specific operation — it never hard-codes which cluster it lands on.

## 4.5 Scripts — what they're for in a blueprint

Macros live inside scripts, so the module steps back and asks what scripts are *for*: **Self-Service scripts are the automation scripts used to define or customize the behavior of application blueprints** — how a blueprint stops being a static description of VMs and starts *doing* things. The course maps their use to four jobs, which together cover a blueprint's whole life:

| Use case | What the script does there |
|---|---|
| **Infrastructure provisioning** | Defines the tasks that provision the underlying infrastructure resources — creating virtual machines, configuring networking, setting up storage |
| **Application configuration** | Installs and configures software components within the application environment |
| **Customization and integration** | Tailors blueprint behavior to your requirements — custom logic, workflows, or integration with external systems using APIs or other protocols |
| **Life cycle management** | Defines the actions performed during the application's life cycle — starting, stopping, scaling, or updating the application |

Read the rows as a timeline: provision the infrastructure, configure the software on it, integrate it with everything around it, then keep it alive through every start, stop, scale, and update.

## 4.6 The three script types — eScript, PowerShell, and shell

Those four jobs can be written in three languages, and what distinguishes them is *where each one runs and what it can touch*:

| Script type | What it is | What makes it distinct |
|---|---|---|
| **eScript** | A built-in, **restricted Python interpreter** (short for **Epsilon Script**) | Allows Python code to run **on Prism Central** in a controlled manner; contains many commonly used modules for scripting and automation |
| **PowerShell** | A scripting language **and** command-line shell, built on the **.NET Common Language Runtime (CLR)** | Multi-platform — task automation on **Windows, Linux, and macOS**; accepts and returns **.NET objects**, not just text; commonly used to build, test, and deploy **CI/CD** environment solutions |
| **Shell script** | A string of commands for a **UNIX shell** (a command line interpreter) | The commands form a single script that the shell sees and runs; saves time by automating repetitive manual tasks, following the parameters and subcommands included in the script |

> [!tip] eScript's trick: `urlreq` for external API calls
> eScript's restricted interpreter contains many commonly used modules — in particular the **`urlreq` requests module**, which is used to create **external API calls**. When a task must talk to something outside Prism Central, eScript is the built-in way to do it. (Full module list: the *Supported eScript Modules and Functions* section of the same guide.)

## 4.7 The Library — making good work reusable

Whichever language you write in, the best scripts deserve to outlive the blueprint they were born in. The **global task library** **saves commonly used scripts and tasks for use in other blueprints**, and the course's motivating example is exactly the scenario its final knowledge check tests:

> [!example] The CentOS cloud image
> A user commonly configures blueprints with a **CentOS cloud image**, and the first several commands of every such blueprint are the same: **update the operating system, then install basic, commonly used software**. Instead of typing that script manually into each blueprint, **publish it to the task library once**, then **import it into any blueprint that needs it**.

Two properties make the library powerful: once you add a task or variable to it, you can **share it across different projects, irrespective of the project in which it was created** (the library is global; projects only decide default visibility), and **existing tasks or variables can also be customized** — importing doesn't freeze the copy.

Getting a task *into* the library is a deliberate act, and it happens from *inside* blueprint configuration, not from the Library page:

> [!important] The publish path — a knowledge check tests this exact click-path
> To list a task in the Library you must **publish** it, using the **Publish to Library** functionality **under the service package while configuring your blueprints**. There is no "Add to Library" button on the Self-Service Library page for tasks — the course's own quiz offers exactly that phantom option as a distractor.

![[04_publish task to lib -v1.png]]
*Publishing a task to the library, from the service package in a blueprint.*

Once published, management lives on the **Library** page in Self-Service, under the **Tasks** tab:

1. **Assign a task to projects**: select the task you need to assign, then in the **task inspector panel** open the **Projects Shared With** dropdown, select **one or more projects**, and **save** the task.
2. **Delete a task**: select the task from the task library, select **Delete** in the inspector panel, and confirm with **Delete** in the confirmation window.

> [!warning] Library deletion is final
> Once you delete a task from the library, **you cannot use it in projects** — no soft delete, no undo. The confirmation window means what it says.

## 4.8 The Library — variables get a free pass

Tasks must be deliberately published; custom variable types get different treatment, and the contrast is worth its own callout:

> [!important] Custom variables are saved to the library automatically
> When you **create and save a custom variable**, it is **automatically saved to the library** — no publish step, no `Publish to Library`. If a quiz asks how a variable type gets into the library, the answer is: it just does.

From there, variable types get the same share-and-delete lifecycle as tasks, just on different tabs and windows:

- **Share with other projects**: select **Share** from the **Variable Type window**; in the **Share Variable window**, select a project from the dropdown menu and select **Done**. Variables can also be **updated after their creation** and shared across projects — sharing doesn't pin the original.
- **Delete**: go to the **Variable Types tab**, select the variable that needs to be deleted, and select **Delete** at the **bottom of the screen**.

> [!info] Where the library docs live
> The *Task Library Overview* and *Creating Variable Types* sections of the **Self-Service Administration and Operations Guide** (Support & Insights Portal) cover these workflows in full — the course links both here.

## Key takeaways

- **Variables are properties associated with the services provisioned in blueprints** (IPs, DNS names, instance IDs) — static, provided at run time, or generated during runs; **secret variables** hide sensitive values without stopping restricted users from modifying the rest of the blueprint.
- **Inheritance**: a parent entity's variable value is accessible by child entities as `@@{variable_name}@@` unless overridden; plain syntax serves **only the current replica**, `@@{calm_array_variable_name}@@` returns **comma-separated values across replicas**.
- Custom variable types are created at **Self-Service → Library → Create Variable Type** with data types **string, multi-line string, integer, date, time, list** — lists can be static or populated by an attached **eScript or HTTP task** at runtime; every platform ships its own system-defined variables.
- **Macros** are a templating language evaluated by the execution engine **before the script runs**; syntax `@@{variable_name}@@` between `@@{` and `}@@` (credentials: `@@{cred_name.username}@@` / `@@{cred_name.secret}@@`); supported on **Application, Deployment, Service, Package, Virtual machine, Runbook**, scoped like variables.
- Four macro families: **built-in** (`calm_array_index`, `calm_minute`), **platform** (`platform`, `platform.status.cluster_reference.uuid`), **endpoint** (`endpoint.type`, `endpoint.index`), **runbook** (`calm_runbook_name`, `calm_runbook_uuid`).
- Scripts define/customize blueprint behavior across **provisioning, configuration, integration, and life cycle**; three types — **eScript** (restricted Python on Prism Central, with `urlreq` for external API calls), **PowerShell** (.NET objects, Windows/Linux/macOS, CI/CD), **shell** (UNIX command strings).
- **Library**: tasks are published via **Publish to Library under the service package**, shared via **Projects Shared With** in the task inspector, and **deletion is permanent**; custom variable types are saved to the library **automatically** and shared via the **Share** option in the Variable Type window.

## Test yourself

The module's four knowledge checks, reproduced with the correct answers marked.

1. **In the context of Self-Service, what are variables?**
   - ☐ Variables are applications listed in the Marketplace.
   - ✅ Variables are properties associated with services provisioned in blueprints.
   - ☐ Variables are services provisioned in blueprints.
   - ☐ Variables are used to define user roles and permissions in Self-Service.
   *Variables attach properties — IPs, DNS names, instance IDs — to the services a blueprint provisions; they are neither the services themselves nor role/permission objects.*

2. **Which of the following are capabilities of the Library in Self-Service? (Choose two.)**
   - ☐ To add environment to a project.
   - ☐ To install, set up, and configure Self-Service.
   - ✅ To save user-defined tasks and scripts for reuse in other blueprints.
   - ☐ To add infrastructure to a project.
   - ✅ To share a custom variable with other projects.
   *The library persists user-defined tasks and scripts for reuse in other blueprints and shares tasks/variable types across projects — it doesn't handle environments, infrastructure, or the Self-Service installation.*

3. **What is the syntax of a macro in Self-Service?**
   - ☐ `$${variable_name}$$`
   - ✅ `@@{variable_name}@@`
   - ☐ `&&&{variable_name}&&&`
   - ☐ `@&{variable_name}@&`
   *Macros are evaluated between the `@@{` and `}@@` delimiters — everything within them is parsed and evaluated by the execution engine before the script runs.*

4. **An administrator frequently uses a script to configure CentOS VMs with updates and essential packages. To streamline blueprint creation across multiple projects, the administrator wants to make this script reusable and centrally managed. How can the administrator achieve this?**
   - ☐ Save the script as a task in the blueprint and reuse it by copying manually.
   - ✅ Use the **Publish to Library** option under the service package to add the task to the global task library.
   - ☐ Use the **Add to Library** option from Self-Service.
   - ☐ Create a new blueprint template and embed the script in every service.
   *This is the course's own CentOS example: publish the task once via **Publish to Library** under the service package, then import it into any blueprint that needs it.*

---

Next chapter: [[Nutanix/NMCAA/05_Troubleshooting|05 — Troubleshooting]], where automation goes wrong and you find out why.
