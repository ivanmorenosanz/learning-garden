---
tags: [nutanix, learning, troubleshooting, self-service, x-play, log-collection]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NMCAA Online 6.10, Module 5 "Identifying and Resolving Configuration Issues"
---

# Chapter 05 — Identifying & Resolving Configuration Issues

> Up: [[Nutanix/NMCAA/NMCAA|Nutanix NMCAA index]] · Prev: [[Nutanix/NMCAA/04_Advanced_Self_Service|04 — Advanced Self-Service]]

**In this chapter** we close the track with the safety net. Chapters [[Nutanix/NMCAA/01_X_Play_Automation|01]]–[[Nutanix/NMCAA/04_Advanced_Self_Service|04]] taught you to *build* — X-Play playbooks, Self-Service projects and marketplaces, blueprints and runbooks, the DSL and macros — and in most cases what you build will simply run. This module is about the days it doesn't: how to **validate playbook configurations**, how to **identify why a blueprint deployment failed**, and how to **locate the Self-Service logs** when the console doesn't tell you enough. The comfort to take away: almost every diagnostic you need already lives inside the product — the **Plays** dashboard for playbook runs, the **Blueprints page** and **Applications page** for deployments, and a well-defined set of log files behind them all.

---

## 5.1 Where automation breaks — the chapter's map

The module starts from an honest premise: when you use Self-Service to launch or deploy blueprints, in most cases you should face no issues. **But if configuration errors exist**, the launch or deployment might not work as planned — or tasks and actions might not run as intended. Configuration, not platform failure, is the default suspect, and the module is a method for finding it.

Two halves of the stack can break, and each half surfaces its errors differently:

- **The X-Play side** — playbooks and action templates from [[Nutanix/NMCAA/01_X_Play_Automation|01]]. Failures appear as **action failures**, or as an inability to create, update, or delete playbooks and action templates at all.
- **The Self-Service side** — accounts, projects, blueprints and the applications deployed from them ([[Nutanix/NMCAA/02_Self_Service_Automation|02]]–[[Nutanix/NMCAA/03_Blueprints_and_Runbooks|03]]). Failures appear at **save time** (validation refuses to store a broken blueprint) or at **run time** (a launched application lands in an error state).

By the end you should be able to do exactly what the module's three learning goals promise: **validate playbook configurations**, **identify some causes of deployment failure**, and **locate troubleshooting data and collect logs for Self-Service**. The mindset is the one you met in [[Nutanix/AAPM/01_Analyzing_Problems|AAPM 01 — Analyzing Problems]] — narrow "something is wrong" down to "this specific step failed for this specific reason" — except the breadcrumbs are execution logs and audit trees instead of alerts. Anything *below* the automation layer (cluster health, log shipping, syslog) is [[Nutanix/ECA/10_Health_Monitoring|ECA 10 — Health Monitoring]] territory; this chapter stays inside Self-Service and X-Play.

## 5.2 X-Play: validating playbook configurations

Start with X-Play, because its failures are the cheapest to diagnose. For errors such as **action failures** — or when you find you simply **cannot create, update, or delete playbooks and action templates** — you need to **check the playbook configuration** to identify the cause and fix the error. The playbook itself is both the usual culprit and the checklist: re-walking it against a known-good configuration is the fix-first move.

For step-by-step instructions to ensure a playbook is configured correctly, the course points at the **Create a Playbook** section of the **Intelligent Operations Guide** on the Support & Insights Portal — the same creation flow (triggers, conditions, actions) you learned in [[Nutanix/NMCAA/01_X_Play_Automation|01]].

> [!tip] Configuration first, platform second
> A playbook that refuses to save, update, or run is usually a misconfigured trigger, condition, or action — not a broken platform. Before assuming the worst, re-read the playbook against the *Create a Playbook* procedure and confirm every action's inputs. Only when the configuration provably checks out does it become a platform problem.

## 5.3 X-Play: Plays — where playbook runs leave their evidence

Validation tells you a playbook is well-formed; **Plays** tells you what actually happened when it ran. You use **Plays to monitor the status of the playbooks you have run**: for each play it displays information such as the **execution start time, the execution end time, and the result status** — and, critically, **error messages**. Reading those messages is the fastest way to identify the cause of a playbook's error.

When you need more than the summary, the dashboard doubles as the execution log. **Selecting a play lets you expand it to see the status, input, and output for each action** in that play. That per-action view is the troubleshooting gold: it tells you not just *that* the run failed, but *which action* failed, what it was handed, and what it returned.

> [!important] Where do playbook execution logs live?
> On the **Plays dashboard** — select a play, expand it, and read the **status, input, and output of each action**. The knowledge check's wrong options are all plausible-sounding places that don't exist: there is no `Logs > Plays > Playbooks` tab on the Alerts dashboard, no `Library > Log Library` tab on the Blueprints page, and the Self-Service Settings page archives *application* logs, not playbook logs.

> [!info] Lab it safely
> The module ships two short simulations here: first **import a problem playbook**, then **troubleshoot it**. A deliberately broken playbook in a sandbox is the cheapest lab you'll ever get — and it rehearses exactly the loop you'll meet for blueprints in 5.7.

## 5.4 Self-Service: the two diagnostic surfaces

Switching to the Self-Service side: when configuring **accounts and projects**, or when deploying blueprints, you might face errors with **authentication, platform validation, playbook execution, or blueprints**. The module names the two resources that help you identify and resolve these issues — and they map cleanly onto the timeline of a deployment:

| Page | Catches errors… | What it gives you |
|---|---|---|
| **Blueprints page** | before deployment — at **save time** | validation refuses to save a broken blueprint; errors listed under a yellow warning |
| **Applications page** | during/after deployment — at **run time** | application state (running vs error) and the **Audit tab**'s provisioning tree |

The order matters: you can't launch a blueprint that never saved, so by the time an error reaches the Applications page it's a runtime problem — credentials that were accepted at design time failing at execution, a script that doesn't run, a substrate that can't be created. Each page gets its own close-up.

## 5.5 The Blueprints page — errors caught at save

The rule here is absolute: **when a blueprint is saved, its configuration is validated; if validation errors are detected, the configuration is not saved.** That gives you a useful invariant — a blueprint that exists in the library passed structural validation — and it means save-time errors can't slip past quietly. To view one, open the **Blueprints page** and select the blueprint to see its details; an error is denoted by a **yellow warning message** on the details page, and **selecting the warning message displays the errors**.

The course delivers this through two tabs — **Viewing Blueprint Errors** and **Platform Validation Errors** — and it's worth being precise about them: both describe *exactly the same mechanism* (validate → refuse to save → yellow warning on the details page), and the worked case in both is **invalid credentials**. The blueprint was built with credentials that don't authenticate, and the resolution is to **correct the credentials for each listed task — such as the package install and package uninstall tasks**. In other words, invalid credentials can reach you either way, but the fix is the same: per-task credential correction on the blueprint.

> [!important] Save-time validation blocks the save
> A blueprint with validation errors **is not saved** — the broken configuration never reaches the library. On the details page, the **yellow warning message** is the marker; select it to read the specific errors (the course example: invalid credentials on the package install/uninstall tasks, fixed by correcting each task's credentials).

> [!info] Reference
> For more, see the **Viewing Blueprint Error** section of the **Self-Service Administration and Operations Guide** on the Support & Insights Portal. The blueprint anatomy you're inspecting here is the one built in [[Nutanix/NMCAA/03_Blueprints_and_Runbooks|03]].

## 5.6 The Applications page — state and the Audit tab

If the Blueprints page is design-time, the **Applications page** is where deployed things tell you how they're doing. It lets you view and perform various functions for the **applications launched from blueprints** (the acting side — update actions, soft delete and friends — was [[Nutanix/NMCAA/04_Advanced_Self_Service|04]]'s business) and, more importantly here, it **provides information on the state of an application: whether it is running or in an error state**.

The deep diagnostic tool hides one tab over. In the application's details page, the **Audit tab** lets you **monitor or audit the application's provisioning progress** — and if an error occurs during the execution of a blueprint, **the Audit tree shows the error**. The course's quick example is a **SQL application carrying an error message**: to resolve it, you check the **run logs**. The generalization is the takeaway: whenever errors are encountered with other running applications, one way to identify the issue is simply to check the Applications page.

![[04_The Applications Page.png]]
*The Applications page — the state of applications launched from blueprints.*

> [!info] Reference
> For more, see the **Applications in Self-Service** section of the **Self-Service Administration and Operations Guide** on the Support & Insights Portal.

## 5.7 A worked example: Test-app, from banner to blueprint

Time to run the full loop on a deliberately broken application. Sometimes, due to configuration issues, you encounter an error only when you **publish or launch** a blueprint — and this example walks the entire path from "something is red" to "here is the exact line to delete".

**Step 1 — Overview: confirm that it's broken.** Our **Test-app** has an error. The word **Error** appears at the top of the Test-app's Application page, and the **App Status widget on the right of the page displays both the error status and the error count**. From the Overview tab we know *that* the application is in error — the widget even counts them — but not yet what the error is or where it occurred.

**Step 2 — Services: locate it.** Switch to the **Services tab** and the application resolves into its two services, **Oracle18c** and **AppGen20**. **Both have errors**, indicated by **red and orange dots at the top right corners of the service tiles** — and the dots are layered per component: for **Oracle18c, the service, the package, and the VM have all encountered errors**, while for **AppGen20, the service and package have errored but the VM is up and running**. That split already narrows the search: AppGen20's problem lives above the VM layer; Oracle18c's reaches all the way down.

![[04_Troubleshooting Issues with Applications-2.jpg]]
*The Services tab: both services flagged, but only Oracle18c's VM is in error — this is the exhibit the knowledge check's error-count question is drawn from.*

**Step 3 — Audit: identify it.** Switch to the **Audit tab** and you get much more detail about what happened. In this case there has been an issue with the **Create task** — specifically with the creation of the **Oracle substrate**. Drill down further on the **VM creation operation** and the root cause appears: the error is the result of a **script failure**. A **Cloud-init script has been unable to generate the required ISO, and VM creation failed as a result**.

**Step 4 — Blueprint: remediate it.** To investigate further and fix the issue, return to the source — the blueprint. On the blueprint page, **select the service with the error (Oracle18c)**, then **select the VM tab of the Inspector pane and scroll down to the Guest Customization section**. Here is our culprit:

> [!example] The actual fault
> In the Guest Customization section of the Oracle18c VM, **a line of text that was deliberately introduced caused the failure** — it broke the Cloud-init script so it couldn't generate the required ISO. **Simply removing the text solves the problem.**

The course is candid that live troubleshooting is likely to be neither this simple nor this easy — but the structural point stands: **the tools to identify an error are available within Self-Service itself**, and the loop is repeatable.

> [!tip] The four-step loop, generalized
> **Overview** tells you *that* (error status + count) → **Services** tells you *where* (which service, and whether the VM itself is implicated) → **Audit** tells you *what* (which task and operation failed, and why) → **Blueprint** tells you *how to fix it* (the configuration that produced the failing step).

> [!warning] Know when to escalate
> When in doubt, if an issue seems too complex to troubleshoot locally, **always contact Nutanix Support**. The loop above is for configuration issues; anything persistent or platform-flavored is a support case, not a personal quest.

> [!info] Two simulations close the section
> Just like the X-Play pair in 5.3, you first **import a problem blueprint**, then **troubleshoot the problem blueprint** — a rehearsal of exactly this four-step loop.

## 5.8 Log collection — the Self-Service log files

Everything so far has been console forensics. When a failure is deeper — a service that won't start, a volume group that won't mount — you go to the files. Self-Service (formerly **Calm**) runs as a set of containers on Prism Central, and each moving part writes its own logs. The module provides the complete map:

| Log location | What it tells you |
|---|---|
| `/home/docker/nucalm/logs` | Microservices logs from the **Nutanix Self-Service container** |
| `/home/docker/epsilon/logs` | Microservices logs from the **Epsilon container** |
| `/home/nutanix/data/logs/genesis.out` | Enabling the container service and **starting the Self-Service and Epsilon containers** |
| `/home/nutanix/data/logs/epsilon.out` | Starting the **Epsilon service** |
| `/home/nutanix/data/logs/nucalm.out` | Starting **Self-Service** |
| `/home/docker/docker-latest/plugins/*/rootfs/nvp.log` | The **Docker Volume plug-in** used to create or mount the Self-Service Volume Group when the Epsilon container starts |
| `/home/log/messages` | Communication with the **Prism web console cluster** — mounting the volume group and network communication issues |

The paths split into three families, which is how you'd actually use them: the **startup story** (`genesis.out`, `nucalm.out`, `epsilon.out`) answers *"why won't the services come up?"*; the **container microservice logs** (`/home/docker/nucalm/logs`, `/home/docker/epsilon/logs`) answer *"what is the service doing wrong now?"*; and the two plumbing logs answer *"why can't it reach its dependencies?"* — `nvp.log` for the volume group, `/home/log/messages` for the Prism web console cluster.

> [!important] The volume-group symptom
> If volumes are **not listed by Docker Volumes**, check `/home/docker/docker-latest/plugins/*/rootfs/nvp.log` to find out **why the Self-Service Volume Group is not mounted** — that's the log of the Docker Volume plug-in that creates or mounts the volume group when the Epsilon container starts.

> [!info] Reference
> The full reference is the **Nutanix Self-service (formerly Calm) Log Files** section of the **Acropolis Advanced Administration Guide** on the Support & Insights Portal. For the platform-level view of log collection and shipping (syslog), see [[Nutanix/ECA/10_Health_Monitoring|ECA 10 — Health Monitoring]].

## 5.9 Downloading the application log archive

One last mechanism, and it answers a question the live console can't: what happened to the logs of applications that are long gone? **Application logs are archived by the system periodically to clear resources** — the running view is not the only copy. You download the archive from the **Settings** page:

> [!important] The App Log Archive click-path
> 1. Log into **Prism Central as an administrator**.
> 2. Navigate to **Self-Service** and select **Settings** at the top right.
> 3. In the **App Management** section, select **App Log Archive**.
> 4. Select **Download**.

![[04_Downloading the Application Log Archive.jpg]]
*Downloading the application log archive from the Self-Service Settings page.*

> [!warning] The knowledge check marks TWO correct answers here
> *"From where can you download the archived application logs?"* — the course marks both **"In Prism Central, from the Settings page of Self Service"** (the documented click-path above) **and** **"In Prism Element, from the Health dashboard"** as correct. Trust the marks: know the Prism Central path cold, and remember that Prism Element's Health dashboard is credited as a source of the archive too.

## Key takeaways

- **X-Play failures** (action failures; unable to create/update/delete playbooks or action templates) → **check the playbook configuration first**, validated against the *Create a Playbook* procedure in the Intelligent Operations Guide.
- **Plays** is the playbook execution log: execution start/end time, result status, and error messages per run; select a play and expand it for **status, input, and output of each action**.
- **Blueprint save = validation**: errors **block the save**; the **yellow warning message** on the blueprint details page shows them. The course example: **invalid credentials**, fixed by correcting credentials **per listed task** (package install / uninstall).
- **Applications page** shows app state (running vs error); the **Audit tab** tracks provisioning progress and **the Audit tree shows execution errors**.
- The worked loop: **Overview (that) → Services (where) → Audit (what) → Blueprint (fix)**. Test-app's fault: a **Cloud-init script failed to generate the required ISO** → VM creation failed; the offending text sat in the **Guest Customization** section of the service's **VM tab in the Inspector pane**. When it's too complex, **contact Nutanix Support**.
- **Self-Service log files**: containers `/home/docker/nucalm/logs` and `/home/docker/epsilon/logs`; startup `/home/nutanix/data/logs/genesis.out`, `epsilon.out`, `nucalm.out`; volume plug-in `/home/docker/docker-latest/plugins/*/rootfs/nvp.log`; Prism web console communication `/home/log/messages`.
- **App Log Archive**: logs are **archived periodically to clear resources**; download via Prism Central → Self-Service → **Settings → App Management → App Log Archive → Download** — and remember the second marked answer, **Prism Element's Health dashboard**.

## Test yourself

The module's four knowledge checks, reproduced with the correct answers marked.

1. **Where can you find playbook execution logs?**
   - ☐ On the Alerts dashboard, under the Logs > Plays > Playbooks tab.
   - ✅ On the Plays dashboard, where you can view the status, input, and output for each action in a play.
   - ☐ On the Blueprints page, under the Library > Log Library tab.
   - ☐ On the Self-Service Settings page, where you can download the playbook log archive.
   *Plays shows the execution log: select a play and expand it to read each action's status, input, and output (5.3).*

2. **From where can you download the archived application logs?** *(two options are marked correct in the course)*
   - ☐ In Prism Element, from the Settings page of Self Service.
   - ☐ In Prism Central, from the Pulse configuration page.
   - ✅ In Prism Central, from the Settings page of Self Service.
   - ✅ In Prism Element, from the Health dashboard.
   *The documented path is Prism Central → Self-Service → Settings → App Management → App Log Archive → Download (5.9); the course also credits Prism Element's Health dashboard as a source of the archive.*

3. **Refer to the exhibit.** The figure displays an application whose deployment has encountered errors and failed. Based on the information shown here, how many errors has the application encountered?
   - ☐ 1
   - ✅ 2
   - ☐ 3
   - ☐ 4
   *The Services tab shows both services — Oracle18c and AppGen20 — flagged with error dots, as in the 5.7 screenshot: two errors.*

4. **Refer to the exhibit.** The application shown has encountered an error, and the application creation process has failed. Based on the information shown, what is the cause of the error?
   - ☐ The Oracle substrate could not be created due to a licensing issue.
   - ✅ A VM creation task has failed because of an error with the script used.
   - ☐ A VM creation task has failed because the environment in which the application is being deployed does not meet the minimum configuration requirements.
   - ☐ The Oracle provisioning task has failed due to improperly configured minimums in the cluster.
   *The Audit-tab drill-down showed the Create task's VM creation operation failing because the Cloud-init script couldn't generate the required ISO (5.7, step 3).*

---

The course closes by echoing its own learning goals: you can now **validate playbook configurations**, **identify some causes of deployment failure**, and **locate troubleshooting data and collect logs for Self-Service** — the complete safety net under everything chapters 01–04 built. That was the final content chapter of the track; what remains is the course's **ungraded final assignment** (answer every question — there is no passing score, it exists purely to consolidate what you've learned) and a short **feedback survey**. When you're ready to revise, the whole track — X-Play, Self-Service, blueprints and runbooks, the DSL, and this troubleshooting companion — is indexed at [[Nutanix/NMCAA/NMCAA|Nutanix NMCAA]].
