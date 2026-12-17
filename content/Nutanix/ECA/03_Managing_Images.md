---
tags: [nutanix, images, iso, categories, policies, learning]
created: 2026-11-17
updated: 2026-11-17
source:
  - Nutanix University — ECA 6.10, Module 3 "Managing Images"
---

# Chapter 03 — Managing Images

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/02_Cluster_Networking|02 — Cluster Networking]] · Next: [[Nutanix/ECA/04_Creating_and_Managing_VMs|04 — Creating & Managing VMs]]

**In this chapter** we deal with the raw material every VM is born from: **images**. A VM needs an operating system, and that OS arrives either as an **ISO** (to install from) or as a pre-built **disk image** (to boot from directly). We'll see where images live (the Image Service), how to upload them to Prism Element vs Prism Central, and then — the concept that unlocks scale — **categories** and **image placement policies**, which let you say "images tagged *Education* may only land on clusters tagged *Testing*" and have Nutanix enforce it automatically. This chapter is short, but the category/policy pattern it teaches returns in almost every later chapter (protection policies in 06, affinity in 04, Flow in 07).

---

## 3.1 Two kinds of images, one service

First, the vocabulary — because the two types are easy to mix up:

| Type | What it is | Typical use |
|---|---|---|
| **ISO image** | A file containing a copy of the data on an **optical disk** | Installing an OS the classic way: attach as CD-ROM, boot, install |
| **Disk image** | A **virtual clone of a physical disk** — the entire contents including file structure, files and folders | Booting a pre-installed VM directly; golden images |

The **Image Service** is the AHV feature that imports and configures both types, through **Prism Central or Prism Element**, so they're ready when you create VMs. Three facts to memorize about it:

> [!important] Image Service facts (exam material)
> - **Supported formats:** `raw, vhd, vhdx, vmdk, vdi, ova, iso, qcow2`.
> - It communicates on **port 2007** — that port must be open.
> - Images uploaded to **Prism Element** are usable on that **one cluster only**. Images **imported into Prism Central** are managed centrally — the file still sits on PE, but it can only be updated/modified **from PC**.

That last point is a deliberate design: PE keeps the storage, PC keeps the management. In practice it means: upload wherever is convenient, then **import to PC** if you run more than one cluster.

### Where you upload

- **In Prism Element**: **Settings → Image Configuration → Create Image** — name it, pick **disk or ISO**, choose a **storage container**, and select a source: **a URL or a file upload**.
- **In Prism Central**: the **Images dashboard** (Infrastructure application → Entities → Compute & Storage) — a dedicated page PE doesn't have. That's where the rest of this chapter lives.

> [!warning] The 2 GB rule
> Modern browsers cap file uploads — for **images larger than 2 GB, use a URL** (a remote server) instead of a file upload. The nice side effect: from a URL you can pull **multiple images in a single operation**.

## 3.2 The Images dashboard (Prism Central)

The dashboard has two tabs, and both carry policy weight:

- **List** — every image PC manages, with name, description, type, size and creator. Click a name to open the details page, which shows the owning cluster (its AOS version, hypervisor, host and VM counts), the policies that apply, and actions: **update, delete, add to catalog, manage categories**.
- **Policies** — this tab is the heart of the chapter: **Placement Policies** (which clusters receive which images) and **Bandwidth Throttling Policies** (limit how much bandwidth image-creation-from-URL may consume on specific clusters — because without a limit, it will happily eat every megabit the cluster has).

**Importing from PE to PC**: the **Import Images** button pulls in *all images on all clusters* or *selected images from one cluster*. One-way street — after import, management belongs to PC.

**The Actions menu**, briefly, since the exam probes it:

| Action | Fine print |
|---|---|
| **Update Image** | You can only **rename, change/add description, and change the type** (disk ↔ ISO). Nothing else. |
| **Delete** | Removes the image from PC **and every cluster** where it exists. **Cannot be undone.** |
| **Add Image to Catalog** | Adds a **copy** for Prism Self Service users. Deleting the original doesn't touch the catalog copy, and vice versa — they're independent. |
| **Manage Categories** | The gateway to automation — next section. |

## 3.3 Categories: the key-value pattern

Here is the single most reusable idea in Prism Central. A **category is a key-value pair** — for example, category `Department` with values `Marketing`, `Sales`, `Finance`, `Education`. The pattern that makes it powerful:

> [!important] The category pattern
> **Assign entities to a category → apply a policy to the category → the policy affects every associated entity.**
> You never again write policies against individual VMs or images; you write them against a *label* and attach labels to things.

Concrete example from the course: your backup policy must snapshot Marketing and Sales VMs once a day but Finance VMs every hour. You don't build two policies that each list VMs (which breaks the moment a new VM appears). You create a `Department` category, assign the VMs, and point per-department backup policies at the values. New Finance VM? Tag it, done.

A few operational details:

- Prism ships **built-in categories**, and you create custom ones on the **Categories dashboard** (Entities → Administration): a **name**, an optional **purpose**, and the **values**.
- Example from the course: custom category **`NTNXDepartment`** with values `Education, Sales, Marketing, CreativeServices, CustomerSuccess`.
- **You cannot assign entities to a category from the Categories dashboard** — assignment happens on the entity's own page. For an image: select it on the Images dashboard → **Actions → Manage Categories** → search, select, **Save**.
- Categories are not just for images — VMs, hosts, clusters, anything. This is the same mechanism reused by image placement (this chapter), VM-host affinity (chapter 04), protection policies (chapter 06) and Flow security policies (chapter 07).

## 3.4 Image placement policies: automation with teeth

With categories in hand, the last step is to make image distribution **automatic and enforceable**. The driving scenario is usually compliance: dev images must never land on a production cluster; a regulation may require that images stay within a specific country's clusters. Manually hoping engineers pick the right clusters doesn't survive an audit — so Prism lets you define it.

An **image placement policy** has three ingredients:

1. **Image categories** — which images the policy matches,
2. **Cluster categories** — the only clusters those images may be assigned to,
3. An **enforcement level**:

| Enforcement | Behavior |
|---|---|
| **Soft** | Clusters *not* covered by the policy **can still use** the images — a recommendation, not a wall |
| **Hard** | Non-specified clusters are **completely blocked** from using them — no exceptions |

Creating one is a single page: **Images dashboard → Policy → Placement Policies → Create Image Placement Policy** — name it, optionally describe it, pick the image categories and cluster categories, choose Soft or Hard.

![[03_Configuring-an-Image-Placement-Policy-1.png]]

> [!example] The course's worked example
> Policy **"Education Lab Images"**: images tagged `NTNXDepartment: Education` are assigned **only** to clusters tagged `Environment: Testing`, with **Hard** enforcement. Result: an Education-tagged ISO uploaded to PC will never silently appear on a production cluster.

Two things people trip on in the exam:

- **The order of operations**: first *create* the categories, then *apply* them to images and clusters respectively, then *configure* the policy. A category with no assignments matches nothing.
- **Policies take effect after a short delay**, not instantly — and when you upload an image, **all registered clusters are preselected by default**, so uncheck what you don't want if you're placing manually.

## Key takeaways

- **ISO** = optical disk copy (install from); **disk image** = full virtual disk clone (boot from). Formats: `raw vhd vhdx vmdk vdi ova iso qcow2`; service port **2007**.
- **PE images = single cluster; PC imports = central management** (file stays on PE, control moves to PC).
- **> 2 GB → upload via URL**; URL uploads support multiple images at once.
- **Category = key-value pair.** The pattern *entities → category → policy* is reused across images, VMs, protection, and security — learn it once here.
- **Placement policies** map image categories to cluster categories with **Soft** (allowed elsewhere) or **Hard** (blocked elsewhere) enforcement.

## Test yourself (course knowledge checks)

1. **Definition matching — "a key-value pair used to group entities"?** → ✅ **Categories**.
2. **Hundreds of images, multiple teams using self-service — how do you ensure the right users see the right collection?** → ✅ **Add images to specific catalogs.**
3. **Which statement about image management in PE and PC is accurate?** → ✅ Images can be uploaded to both, and PE images can later be **imported into PC** for unified management.
4. **You need reusable categories for Engineering, HR and Finance — also usable for other entity types. How?** → ✅ **Create a Department category with Engineering, HR and Finance as values.**
5. **Policy exhibit (Finance images → Dev clusters)** — which statement is true? → ✅ Images tagged `ABCDepartment: Finance` are automatically assigned to clusters tagged `Environment: Dev`.
6. **Policy exhibit — how many entities are associated with how many categories?** → ✅ **Four images associated with two categories.**

---

**Next chapter:** images ready, network ready — time to actually **create VMs**. In [[Nutanix/ECA/04_Creating_and_Managing_VMs|Chapter 04 — Creating & Managing VMs]] we walk the four-tab VM wizard, templates, Nutanix Guest Tools, projects with quotas, affinity rules, and X-Play playbooks that fix problems before you wake up.
