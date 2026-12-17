---
tags: [nutanix, learning, automation, x-play, ncm]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NMCAA Online 6.10, Module 1 "IT Operations Automation Using X-Play"
---

# Chapter 01 — IT Operations Automation Using X-Play

> Up: [[Nutanix/NMCAA/NMCAA|Nutanix NMCAA index]] · Next: [[Nutanix/NMCAA/02_Self_Service_Automation|02 — Self-Service Automation]]

**In this chapter** the NMCAA track opens with the operational half of Nutanix automation. Nutanix ships two complementary engines inside **Nutanix Cloud Manager (NCM)**: **X-Play** (pronounced *cross play*), which turns routine administrative tasks and issue remediation into codeless **playbooks**, and **NCM Self-Service** (formerly Calm), which turns infrastructure into a cloud-like consumption portal. [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04 — Creating & Managing VMs]] already had you create a playbook and a Self-Service project at task level; this module is the deep dive behind those buttons — the six trigger types, the eight action categories, **Autopilot**, and the run/export/report mechanics around a finished playbook. Self-Service takes over from the next chapter onward; here it only needs an introduction.

---

## 1.1 Two automation engines inside Nutanix Cloud Manager

Nutanix's pitch is a multicloud environment that delivers **scalability, availability, and flexibility** — achieved by simplifying infrastructure management across the entire lifecycle, **automating operations**, and **enabling self-service**. The tools that do the automating are what this whole track is about: **NCM Self-Service (formerly Calm)** and **X-Play** are both part of the Nutanix Cloud Manager solution package, and they split the automation problem cleanly between them — X-Play automates the *administrator's* world (monitor resources, remediate issues), while Self-Service automates the *consumer's* experience (order infrastructure the way you'd order from a cloud).

> [!info] A note on names
> **NCM Self-Service** and **Self-Service** refer to the same product. For consistency, the course — and these notes — just say "Self-Service" from here on.

Because the exam (and the next four chapters) treat the two engines as a pair, here is the split in one table:

| | **X-Play** | **NCM Self-Service** (formerly Calm) |
|---|---|---|
| What it automates | Routine administrative tasks and **auto-remediation** of issues — the IT admin's world | Consumption of IT resources — a cloud-like self-service portal |
| Unit of work | **Playbook** — a trigger firing an action or series of actions | **Blueprint** — VMs and applications with a full lifecycle |
| How you build it | **Code-free and visual** — any administrator can build, maintain, and troubleshoot | UI **or** a **Python-based DSL**, with seamless CLI ↔ UI conversion |
| Where it delivers | Scripts, VM resource adjustments, API and third-party integrations, multi-step procedures as one-click operations | Provisioning, scaling, cleanup, **day-2 operations**; published via the **Nutanix Marketplace** |

**X-Play** is an easy-to-use automation tool **available with Prism Pro** that helps you automate routine administrative tasks and auto-remediate issues that may occur in your system. What makes it special is its **code-free visual approach**: using playbooks, IT admins define a **trigger** — either a **system-generated alert** or a **manual action in Prism Central** — that results in the execution of an **action or series of actions** automatically, without writing a single line of code — which is what enables **any administrator**, not just scripters, to build, maintain, and troubleshoot automation. Common admin tasks like running scripts, or adjusting the resources allocated to a VM in response to the trigger of a constrained VM, are exactly the workload X-Play targets — and because it also integrates with APIs and third-party tools, even the most complex multi-step procedures can be turned into one-click operations.

**Self-Service**, meanwhile, is a **multi-cloud Infrastructure-as-a-Service framework** that creates a cloud-like self-service portal for consumption of IT resources, with application automation to provision complex services and lifecycle management including **day-2 operations**. Sysadmins and architects define VMs and applications via simple **blueprints** and control every aspect of the application lifecycle — **provisioning, scaling, and cleanup**. Blueprints are created through the UI or via code with a **Python-based DSL**, with seamless conversion between the CLI and UI formats. Once created, a blueprint is published to end users through the **Nutanix Marketplace**, instantly transforming a complex provisioning ticket into a simple one-click request. If you built the playbook and the Self-Service project in [[Nutanix/ECA/04_Creating_and_Managing_VMs|ECA 04]], you have already touched both engines; this chapter stays with X-Play.

> [!important] X-Play ships with Prism Pro
> The licensing fact exam-writers love: X-Play's automation is **available with Prism Pro** — pair it with the code-free promise and you have the answer to knowledge check 1's "what is X-Play?"

## 1.2 The playbook — and the six ways to fire one

A **playbook** is X-Play's unit of automation: one trigger, one or more actions, and an enable switch. The trigger is the interesting design decision, and the course is blunt about the range: "You can create playbooks using various triggers" — six of them, in fact, and knowledge check 2 makes you match trigger to description, so learn the one-liners now.

![[02_components-of-x-play-v2-triggers.png]]
*The course's trigger figure — six ways to fire a playbook.*

| Trigger | What fires it |
|---|---|
| **Alert** | You select an **alert policy**; when an alert is generated from that policy, the playbook's configured action runs |
| **Alerts matching criteria** | **Any alert matching specified criteria** — where the alert trigger is bound to one chosen policy, this one watches for a match |
| **Event** | A certain **type of event** being generated |
| **Manual** | You select an entity type — **VM, cluster, or host** — and trigger the playbook from the **Explore** view for that entity type |
| **Time** | The clock: the playbook runs **at the specified time** |
| **Webhook** | An external `POST` to the playbook's **webhook URL** |

> [!tip] Learn the trigger one-liners
> The matching exercise is pure recall, so anchor each trigger to its phrase: "at the specified time" → **Time**; "any alert matching specified criteria" → **Alerts matching criteria**; "a certain type of event" → **Event**; "a `POST` to the webhook URL" → **Webhook**. The manual trigger's tell is the **Explore** view and the entity types **VM, cluster, or host** — and remember it is the *only* trigger you fire yourself.

And the **webhook** trigger is the one that lets *external* systems — anything that can make an HTTP call — kick off Nutanix automation with no human in the loop.

## 1.3 Actions — what the playbook actually does

**Playbook actions** are the user-configured tasks a playbook performs, and you can define **one or more** of them — that's what turns a trigger into remediation rather than just noise. The catalog you choose them from is the **Action Gallery**, a dashboard that displays the actions usable in playbooks. The actions it holds "serve the most common IT automation use cases", and you can **filter actions based on the action type** — which is your hint that actions come in families.

![[02_Action Gallery.png]]
*Viewing the Action Gallery — filterable by action type.*

The course walks eight action families. Four of the names appear verbatim in the knowledge checks (alert, conditional, execution, utility), so treat the whole list as exam vocabulary:

| Action category | What it covers |
|---|---|
| **VM actions** | Powering VMs on/off, adding or removing **CPU and memory**, and other VM-level configurations |
| **Notification actions** | Send notifications via **email, Slack, Microsoft Teams**, etc. |
| **Alert actions** | Manage alerts — mark them **acknowledged or resolved**, or **forward them to external systems** like PagerDuty or ServiceNow |
| **Report actions** | Generate **custom reports** |
| **Delay / Wait actions** | Introduce delays or **wait for a specified duration** before executing the relevant action |
| **Execution actions** | Run automation workflows such as **runbooks and scripts** |
| **Utility actions** | Running **health checks**, executing **SQL queries**, and other maintenance operations |
| **Conditional actions** | Execute actions based on **specific conditions or matching criteria** |

> [!tip] The exam's favorite action pairing
> Knowledge check 3's scenario: during a patch deployment, some alerts are false positives while others must be escalated to ServiceNow. The winning combination is **alert actions** (forward the critical alerts to ServiceNow) plus **conditional actions** (resolve only the alerts matching your false-positive criteria). Not utility actions — those are health checks and SQL queries — and not execution actions, which run runbooks and scripts. And never "acknowledge everything": that silences the critical alerts too.

## 1.4 Autopilot — a playbook that chases a KPI

Some playbooks shouldn't fire once and stop; they should keep acting until a metric lands in a healthy band. X-Play's answer is **Autopilot**: run specific playbooks in Autopilot mode **until you achieve your desired Key Performance Indicator (KPI)**. Setting it up is four decisions, in the course's own order:

1. Select the **KPI metric** you want to monitor — such as CPU usage or memory usage.
2. Define the **target range** for that metric.
3. Set the **monitoring duration**.
4. Specify the **maximum number of attempts** allowed.

> [!important] Autopilot demands a metric-based alert trigger
> The Autopilot feature is **only accessible for playbooks that use metric-based alerts as triggers** — examples include **CPU usage, memory usage, and disk usage**. If the Autopilot option appears **greyed out** in your playbook, it indicates you have not selected a metric-based alert as the trigger. That exact diagnosis is knowledge check 4's only correct answer.

For step-by-step detail, the course points to the **Configuring Autopilot for Playbook** section of the *Intelligent Operations Guide* on the Nutanix Support & Insights Portal — worth a bookmark, since that guide also carries the reference procedures for everything else in this chapter.

## 1.5 Creating a playbook — three steps

Building a playbook in X-Play is deliberately simple, and the course compresses it to three steps:

1. **Set a trigger.**
2. **Define one or more actions.**
3. **Save and enable the playbook.**

Note what step 3 is really saying: saving alone is not the finish line. The **enable** half of the step is what arms the trigger — a saved-but-disabled playbook is a document, not an automation.

> [!tip] The module's hands-on practice
> The module ships three click-through simulations: **Creating a Playbook**, **Creating a Manually Triggered Playbook**, and **Creating an Alert Triggered Playbook**. If you have a lab available, run all three — they are the fastest way to internalize the trigger → actions → save-and-enable flow, and they preview exactly the workflows the rest of this chapter describes.

## 1.6 The sample playbook — right-sizing an over-provisioned VM

The course's worked example is worth slowing down for, because it shows every feature of this chapter cooperating in one place: a sample playbook for **reducing the memory of an over-provisioned VM**, in which "an alert for an over-provisioned VM can be resolved and remediated **without human intervention**."

![[02_sample-playbook-v1.png]]
*The sample playbook — trigger on the left, actions in execution order.*

The playbook is triggered **when an alert is generated in Prism**; the associated series of actions then runs **in the order shown**. In this example the playbook **waits until the end of the week** (a Delay action doing real work — no one wants a production VM bounced mid-week), then **shuts down the VM**, **reduces the memory**, and **powers it back on**. The corresponding **audit log** and **email notifications** reflect the series of events and actions that occurred — your evidence trail after the fact.

On top of that flow, the playbook is set to **Autopilot mode**. When triggered, it is configured to automatically run for **all vCenter VMs**, monitoring the **memory usage** metric; it will attempt **up to five times over a 24-hour period** to ensure memory usage falls within the **target range of 50% to 100%**, and it stops running once that KPI condition is met — a literal example of the max-attempts and monitoring-duration settings from section 1.4.

![[02_Autopilot-1.jpg]]
*Playbook Autopilot settings for the sample playbook.*

> [!example] How to read the 50–100% target
> An over-provisioned VM *wastes* memory, so its usage percentage sits low — say 4 GB consumed of 16 GB allocated (25%). Every time the playbook shrinks the allocation, the same consumed memory becomes a **higher** percentage. Autopilot keeps trimming until usage lands between **50%** (at least half the assigned memory is actually used) and **100%** (not constrained) — the target range is the definition of "right-sized," expressed as a KPI.

## 1.7 Day-to-day playbook management

Once a playbook exists, three mechanics cover the rest of its life: running it by hand, moving it between Prism Central instances, and reporting on what exists.

**Manual runs.** Most playbooks run automatically by default, based on the triggers you defined when creating them. If you need to run one on demand, build it with the **Manual** trigger type — recall from section 1.2 that this is the trigger where you select an entity type (**VM, cluster, or host**) and fire from the **Explore** view. The course's walkthrough does it from the **VMs dashboard** in Prism Central: select a VM, open the **Actions** menu, and run the playbook **on the selected entity**.

**Export and import.** Using the **Actions** menu of the **Playbooks dashboard** in Prism Central, you can export a playbook for **backup purposes** or import it to a **different instance of Prism Central**. Two rules guard the door:

> [!warning] Export/import rules
> - You can import a playbook to another Prism Central instance **only if that instance is running the same version or a newer one**.
> - **Only custom playbooks can be exported** — **system-defined playbooks cannot**. It is the same "system objects are protected" asymmetry you met with Analysis sessions in [[Nutanix/ECA/09_Performance_Monitoring|ECA 09 — Performance Monitoring]].

**Reports.** Using the **Generate Report** option, you can generate the **playbook list, plays, or actions page** as a **PDF or CSV** report. From there you can **download or email** the report, **save the report view**, or **save the report configuration**.

> [!info] Two different report features — don't mix them
> This is *not* the full **Reports dashboard** you met in [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] (Intelligent Operations → Reports, with its built-in reports, schedules, and retention limits). Playbook reports are lighter: a point-in-time export of the Playbooks page's content — playbook list, plays, or actions — in PDF or CSV, delivered by download or email.

> [!info] Where the official detail lives
> The **Intelligent Operations Guide** on the Nutanix Support & Insights Portal carries the reference procedures for this whole chapter: *Create a Playbook*, *Running a Playbook (Manual Trigger)*, *Exporting or Importing Playbooks*, and *Configuring Autopilot for Playbook*.

## Key takeaways

- **X-Play** is the **codeless** automation tool **available with Prism Pro**: playbooks let any administrator automate routine admin tasks and auto-remediate issues, with API and third-party integration turning multi-step procedures into one-click operations.
- **NCM Self-Service (formerly Calm)** is the other NCM engine — a multi-cloud IaaS framework where blueprints (UI or **Python-based DSL**) publish through the **Nutanix Marketplace** as one-click requests. It gets its deep dive from the next chapter on.
- A **playbook** = trigger + one or more actions, created in three steps: **set a trigger → define actions → save and enable**.
- Six triggers: **alert** (policy-based), **alerts matching criteria**, **event**, **manual** (VM/cluster/host via the **Explore** view), **time**, **webhook** (`POST` to its URL).
- Eight action categories: **VM, notification, alert, report, delay/wait, execution, utility, conditional** — browsed and filtered in the **Action Gallery**.
- **Autopilot** = KPI metric + target range + monitoring duration + max attempts, and it requires a **metric-based alert trigger** (CPU/memory/disk usage); a greyed-out Autopilot option means the trigger is not metric-based.
- Manual runs: **Manual** trigger → VMs dashboard → select the VM → **Actions** menu. Export: **custom playbooks only**; import: target Prism Central must run the **same or a newer version**.
- **Generate Report** exports the playbook list, plays, or actions page as **PDF or CSV** — download it, email it, save the report view, or save the report configuration.

## Test yourself

1. **What is Nutanix X-Play?**
   - ☐ A construct that facilitates automation by capturing all elements of an application, such as VMs, related binaries, sequences of operation, cloud/on-prem management, and configurations.
   - ☐ A multi-cloud application management framework that provides application-level automation and lifecycle management.
   - ✅ A codeless automation tool that allows you to automate routine administrative tasks and auto-remediate issues that may occur in the system.
   - ☐ An open source container orchestration system for deploying and managing container-based applications.

   ✅ — that is X-Play's own definition: **codeless**, routine administrative tasks, auto-remediation. The distractors describe a Self-Service **blueprint**, Self-Service itself, and a container orchestrator — none of them X-Play.

2. **Match the trigger with its description.**
   - ☐ Alerts matching criteria
   - ☐ Event
   - ✅ Time
   - ☐ Webhook

   ✅ **Time** — the description it matched is "trigger the playbook **at the specified time**." The other three pair with their own definitions from the module: alerts matching criteria → **any alert matching specified criteria**; event → **a certain type of event is generated**; webhook → **a `POST` to the webhook URL**.

3. **An administrator receives multiple alerts from Prism Central during a patch deployment. Some alerts are false positives, while others need to be escalated to ServiceNow. The administrator wants to automate this and decides to create a Playbook in Prism Central. Which combination of alert actions should be used to handle this scenario effectively? (Choose two.)**
   - ☐ Use utility actions to mark false positive alerts as resolved.
   - ✅ Use alert actions to forward critical alerts to ServiceNow.
   - ☐ Acknowledge all alerts to suppress further notifications.
   - ☐ Use execution actions to filter alerts based on severity.
   - ✅ Mark false positive alerts as resolved using conditional actions.

   ✅✅ — **alert actions** manage alerts (acknowledge/resolve, forward to external systems like PagerDuty and ServiceNow) and **conditional actions** fire on matching criteria, so only the false positives get resolved. Utility actions are health checks and SQL queries; execution actions run runbooks and scripts; and acknowledging everything would silence the critical alerts too.

4. **Refer to the exhibit. An administrator cannot enable Autopilot for a playbook that is designed to optimize VM performance by adjusting the CPU. Which of the following are likely reasons why Autopilot is unavailable in this scenario?**
   - ☐ The playbook uses a manual trigger.
   - ☐ The playbook does not include any actions.
   - ✅ The trigger is not a metric-based alert.
   - ☐ The KPI metric was not defined in the Autopilot configuration.

   ✅ — Autopilot is **only accessible for playbooks that use metric-based alerts as triggers** (CPU usage, memory usage, disk usage); if the option is greyed out, you have not selected a metric-based alert as the trigger.

---

Next chapter: [[Nutanix/NMCAA/02_Self_Service_Automation|02 — Self-Service Automation]], where automation graduates from tasks to applications.
