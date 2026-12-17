---
tags: [nutanix, learning, categories, prism-central, storage-policy]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 5 "Fundamentals of Prism Central Categories" (NHCF-SPO-750-005)
---

# Chapter 05 — Fundamentals of Prism Central Categories

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/04_Image_Management|04 — Image Management]] · Next: [[Nutanix/NHCF/06_VM_Management|06 — VM Management]]

**In this chapter** we meet the tagging system the whole Nutanix stack reuses. **Categories** are metadata key–value pairs — `Department: Engineering` — that group entities into logical sets so **policies** can aim at the set instead of at individual VMs. The course shows the pattern three ways (Flow microsegmentation, DR protection, cost reporting), walks the assign/unassign click-path, then demos assigning the **default storage policy** via the system-defined `Storage:$Default` category — adding the vocabulary later chapters assume: **category inheritance**, **realized** and **unrealized entities**.

---

## 5.1 What a category is — a key–value pair policies can find

In Prism Central, **categories are essentially metadata tags used to group and organize entities** — VMs, hosts, clusters — **into logical sets**, functioning as **key-value pairs**: a Key could be `Department`, the Value `Engineering`. Their true power is **Policy-Based Management**: instead of applying settings to individual entities one by one, you apply a policy to a category — and **any VM you tag with that category automatically inherits the policy**.

> [!important] The category pattern (the one idea to carry)
> **Assign entities to a category → apply a policy to the category → every tagged entity inherits the policy.** Enforcement happens through **category inheritance, never direct assignment** — there is no "apply this policy to VM X," only "tag VM X so the policy finds it."

This is the same mechanism [[Nutanix/ECA/03_Managing_Images|ECA 03]] applied to **image placement**, and the glue that returns in [[Nutanix/NMCAA/02_Self_Service_Automation|NMCAA 02]], where projects bind isolation, VM-host affinity and placement policies to category values, and in the Flow security policies next.

## 5.2 What categories buy you — three real-world uses

Three scenarios, one per conversation categories most often serve: security, data protection and money.

**Microsegmentation** via **Flow Network Security** is perhaps the most common use of categories. Instead of firewall rules based on **IP addresses (which can change)**, you define security boundaries with categories. Create `AppType` with values `Web`, `App`, `DB`; a security policy then says: *"Only VMs in `AppType:App` can talk to `AppType:DB`."* Deploy 10 new database VMs and you don't touch the firewall — **tag them `AppType:DB` and they are instantly protected and restricted by the existing policy**.

**Automated data protection** automates your **RPO (Recovery Point Objective) strategy**: create `DataProtection` with values **Gold (1-hour snapshots)** and **Silver (24-hour snapshots)** and link your Nutanix Disaster Recovery policies to them. A developer creating a mission-critical SQL server just tags it `Gold` — **Prism Central immediately begins replicating that VM every hour to the secondary site**, no storage admin needed.

**Smart resource planning & reporting** makes sense of a "sea of VMs" for utilization and billing: a `CostCenter` category with business-unit values (`Sales`, `Marketing`, `R&D`) lets the **Capacity Runway** and reporting dashboards **filter by these categories** — instead of "the cluster is 80% full," you report **exactly how much storage R&D consumes vs. Sales**, making **internal showback/chargeback** easier for IT leadership.

## 5.3 Assigning and unassigning categories

Tags are *defined* centrally but *assigned* on the entity's own page — the rule [[Nutanix/ECA/03_Managing_Images|ECA 03]] showed for images. A VM can carry **more than one category at a time, including multiple category types** (say a `Site` and a `SiteType` value), so one VM can be a security-boundary member, a DR tier and a cost object simultaneously.

To **assign**: select the VM on the **VMs dashboard**, then from the **Actions** menu select **Manage Categories**. In the **Manage VM Categories** window, search for and select the category key–value pairs you want. After assigning values, **any policies associated with those values can be applied to the VM**.

To **unassign**: the same window lists the key–value pairs currently assigned to the VM — clear the selected value via the **red "-" icon**. Once removed, **the VM is no longer associated with any policies tied to that category**.

![[05m01_image24.png]]

## 5.4 The demo — assigning the default storage policy

The video (230 s) puts the pattern to work: placing a VM under the **default storage policy**. A **storage policy** manages **storage attributes such as compression and encryption at the entity level** rather than the **storage container** level. Historically, storage settings like replication and compression were tied to the container — one VM needing different settings meant **moving it to a different storage container**. Storage policies break that limitation, applying to **entities such as virtual machines or volume groups** — via categories, of course.

> [!important] The default storage policy arrives as a category
> The **system-defined category `Storage:$Default` is used to apply the default storage policy**: assigning a VM to that policy *means* assigning this category to the VM, because policy enforcement occurs through **category inheritance rather than direct assignment**.

In Prism Central's **infrastructure application**, the demo runs:

1. Expand **Compute** and select **VMs**.
2. Select a VM → **Actions → Other actions → Manage categories**.
3. In the **Set categories** section (left), search for the category; the **plus button** next to its name assigns it to the VM.
4. The **Possible associated policies** section **updates automatically** — the **default storage policy** is now associated with the assigned category: an impact preview **before you save**.
5. A second category, `Environment:Dev`, marks the VM as **dev/test, not production**. The policies panel **displays nothing new — no policies are presently associated with that category**; link one later and it would automatically apply to this VM.
6. **Save**, then open the VM's **Details page**: the **Policies and Management widget** shows **two categories and one storage policy** now associated.

> [!warning] A category without a policy is just a label
> Assigning `Environment:Dev` changes nothing by itself — **no storage performance changes occur if no policy is linked to that category**. Compliance and realization status exist only under a governing policy (quiz question 6 below).

### Realized vs. unrealized — proving the policy took effect

Applying a policy doesn't mean storage changes happen instantly — the demo verifies compliance instead. Select the **default storage policy** to open its details page; the middle widget counts governed entities in two compliance states:

| Term | Meaning |
|---|---|
| **Realized entity** | Policy **successfully applied** — hardware and software have **confirmed the entity meets all the policy's requirements** |
| **Unrealized entity** | **Belongs to a category governed by a storage policy but does not yet meet** its requirements |

The demo shows **no unrealized entities** — policy applied *and* VM compliant. Selecting the **Realized entities** count opens the **Entities page**: the VM's status is **Compliant** — the default policy is assigned **and has taken effect**.

> [!tip] The verification loop worth copying
> **Assign → save → Details page (Policies and Management widget) → policy details (realized vs. unrealized) → Entities page (Compliant)** — the evidence chain from "I tagged a VM" to "the policy is in force."

## Key takeaways

- **Category = a logical grouping of entities into a key–value pair** (`Department: Engineering`) — a management construct, *not* a storage pool, volume group or data center.
- **Policy-Based Management**: policies attach to categories and tagged entities **inherit** them — enforcement via **category inheritance, never direct assignment**.
- Three flagship uses: **Flow microsegmentation** (boundaries on categories, not changeable IPs), **RPO automation** (`DataProtection`: **Gold = 1-hour snapshots, Silver = 24-hour**, linked to DR policies), **showback/chargeback** (`CostCenter` filters in Capacity Runway and reporting dashboards).
- Assign: **VMs dashboard → select VM → Actions → Manage Categories**; unassign via the **red "-" icon**; a VM can hold **multiple categories of multiple types** (e.g. `Site` + `SiteType`).
- **Storage policies** manage compression/encryption **at the entity level** (VMs, volume groups), breaking the historical container-level limitation; the **default storage policy** is applied by tagging with the system-defined category **`Storage:$Default`**.
- **Realized** = applied and confirmed compliant; **unrealized** = governed but not yet compliant; **a category with no linked policy changes nothing**.

## Test yourself (course quiz — passing score: 3 questions)

1. **What is the definition of a category in Nutanix Prism Central?**
   - ✅ A logical grouping of entities into a key-value pair.
   - ☐ A physical grouping of nodes into a storage pool.
   - ☐ A software grouping of vDisks into a volume group.
   - ☐ A management grouping of clusters into a data center.
   *A category is specifically the key–value grouping used for management; pools, volume groups and data centers are different constructs.*

2. **Which system-defined category assigns the default storage policy to a VM?**
   - ☐ The Environment:Dev category.
   - ✅ The Storage:$Default category.
   - ☐ The AppFamily:Backup category.
   - ☐ The AnalyticsExclusions category.
   *`Storage:$Default` is the system-defined category for default storage-policy inheritance; the others are user-defined or classification categories.*

3. **In Prism Central, what is the relationship between policies and virtual machines?**
   - ☐ Policies are assigned directly to the individual VMs.
   - ☐ Policies are linked to specific storage containers only.
   - ✅ VMs inherit policies through assigned category values.
   - ☐ VMs receive policies via direct cluster-level assignment.
   *Direct assignment isn't supported — VMs inherit policies via their categories; policies also break the old container-only limitation.*

4. **What does "Realized entity" indicate in the context of a Nutanix storage policy?**
   - ☐ An entity that is assigned to a category but is not yet compliant.
   - ☐ An entity that has been successfully moved to a different container.
   - ✅ An entity that meets all the requirements of the assigned policy.
   - ☐ An entity that has a user-defined category rather than a system one.
   *Realized = hardware and software have confirmed the entity meets all policy requirements; unrealized = governed but not yet compliant.*

5. **Apply a specific encryption setting to one mission-critical database VM without affecting other workloads in the same storage container (settings were historically container-level).**
   - ☐ Move the VM to a new container with encryption enabled.
   - ✅ Create a storage policy, apply a specific category to it, and apply the same category to the VM.
   - ☐ Assign the VM to the default storage pool for the cluster.
   - ☐ Enable encryption directly on the VM hardware details page.
   *Storage policies manage attributes like encryption at the entity level via categories — the container move was the historical method; direct hardware assignment isn't the Nutanix model.*

6. **`Environment:Dev` is assigned to a group of web-server VMs; no policy is linked to it yet (one is planned later). Do any storage changes occur?**
   - ☐ Performance changes immediately as policies are directly applied to VMs.
   - ✅ No changes occur if no policy is linked to that category.
   - ☐ The VM becomes a realized entity once the category is saved.
   - ☐ The VM status changes to compliant for the default policy.
   *Categories group entities, but configurations only apply when a policy is actually linked to the value — compliance and realization exist only under a governing policy.*

---

Next chapter: [[Nutanix/NHCF/06_VM_Management|06 — VM Management]], where the categories pay off.
