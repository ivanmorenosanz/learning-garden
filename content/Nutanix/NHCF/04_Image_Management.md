---
tags: [nutanix, learning, image-service, prism-central, ahv]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NHCF learning path, Course 4 "Nutanix Image Management Fundamentals" (NHCF-SPO-750-004)
---

# Chapter 04 — Nutanix Image Management Fundamentals

> Up: [[Nutanix/NHCF/NHCF|Nutanix NHCF index]] · Prev: [[Nutanix/NHCF/03_Networking_Fundamentals|03 — Networking Fundamentals]] · Next: [[Nutanix/NHCF/05_Prism_Categories|05 — Prism Central Categories]]

![[04m01_kQkwtPhj6qPbQmJ6.jpg]]

**In this chapter** we meet the **image service** — the AHV feature that turns OS media and VM disks into reusable, centrally managed building blocks. The course front-loads a distinction that shapes everything else: an image can live *at a cluster*, managed by that cluster's Prism Element, or *in the catalog*, managed by Prism Central — and the two models behave differently. We define the two image types, walk both demos (uploading a fresh image to Prism Central, importing an existing one from Prism Element), and close with **image placement policies** and their soft/hard enforcement levels.

---

## 4.1 What the image service manages — and where it lives

Nutanix uses "image" for two different things. There are two types of images: **ISO images** and **disk images**. An ISO image is a file containing a copy of the data on an **optical disk**; a **disk image** is a **virtual clone of a physical disk** — the entire data, including the file structure, files, and folders from the disk, is saved in it. Both are working material: ISO and disk image files can be imported through either Prism Central or Prism Element and are then used to **install an operating system or applications**. Prism Central adds one more trick — you can **clone an existing VM disk** and add it to the image list.

The **image service** is the feature that makes this work: available on **AHV clusters**, it lets you import and configure OS ISO and disk image files using either Prism Central or Prism Element. It is deliberately format-agnostic, supporting `raw`, `vhd`, `vhdx`, `vmdk`, `vdi`, `ova`, `iso`, and `qcow2` disk formats — media from a VMware or VirtualBox world drops in without conversion.

Where an image *lives* decides who manages it, and this is the course's core nuance:

- Images **uploaded to Prism Element** reside in, and can be managed by, **only that Prism Element** — in essence they're available on a **single cluster**.
- With **Prism Central**, you can **migrate images manually** to Prism Central and manage all images for **one or more clusters from a single location**. A migrated image **remains on Prism Element**, but can only be **updated, modified, and managed from Prism Central** from then on.

> [!important] The image service needs port 2007
> The image service uses **port `2007`**, so it must be open (the full list is in the **Port Reference** document, Software Documentation section of the Support & Insights Portal). Don't confuse it with port `9440` — that's the general Prism web console.

## 4.2 Why centralize? The argument for Prism Central

Managing images individually at Prism Element works for a small collection, but as a deployment scales it's **a recipe for version sprawl**. Manage them in Prism Central and you maintain **one gold image**: update it once and every cluster pulls the exact same **hash-verified file** — critical for compliance and troubleshooting. The import demo builds four concrete advantages:

- **No repeat uploads.** In Prism Element, an ISO on ten clusters means ten uploads. In Prism Central you use **categories**: tell Prism Central every cluster tagged *region EMEA* needs this Windows Server 2025 image, and an eleventh cluster added to that category later gets the image **pushed automatically**. (Categories are the mechanism — the subject of [[Nutanix/NHCF/05_Prism_Categories|the next chapter]].)
- **Role-based access control.** Prism Element permissions are often all-or-nothing for that cluster; Prism Central can give a junior admin or dev team the ability to **view and use** the centralized catalog **without administrative rights** over the clusters' hardware or storage settings.
- **CDN for your private cloud.** Instead of every admin downloading a 5 GB ISO from the internet, upload it once to Prism Central, which distributes it to clusters **over the backbone, often using compression** to save time and bandwidth.
- **One management plane.** Prism Central has a dedicated **Images dashboard** — every ISO and disk image across all registered clusters in one view, with upload, import, and placement-policy controls.

Centralization has sharp edges, and the demo names all three:

> [!warning] Centralized images — three operational traps
> - **Bandwidth.** Moving images from a remote Prism Element cluster to Prism Central and back out via placement policies consumes real bandwidth — with thin pipes between geographic sites, **schedule the initial sync off-peak** to avoid throttling VM traffic.
> - **Version drift.** Once an image is managed in Prism Central, avoid manual changes via the local Prism Element UI. PC-managed images are often marked **read-only or system-managed** on the PE side — and if you update an ISO in Prism Element anyway, **Prism Central won't know unless you re-import**.
> - **Deletion blast radius.** Delete an image from the Prism Central catalog that was the source for several clusters and **those clusters may lose access to it for new VM deployments**. Existing VMs are fine — their data is already in the local **vdisk**.

## 4.3 Two doors into the catalog — upload vs import

Getting bits into that catalog takes one of two roads. Prism Central distinguishes **uploading** (bringing a new file into the centralized repository) from **importing** (taking custody of an image already on a Prism Element cluster) — the distinction decides your first click:

| | **Upload** | **Import** |
|---|---|---|
| Where the file starts | Your computer, a URL, an NFS/SMB share, or a disk attached to a VM | Already uploaded on a Prism Element cluster |
| Where it lands | Prism Central's centralized image repository | Stays on Prism Element; managed from Prism Central |
| Typical use | Introduce a brand-new gold image | Inventory scattered images, or promote one verified image |

Both roads end on the **Images dashboard**, ready for categories and placement policies. Uploading means adding a VM image (ISO or disk) into Prism Central's centralized repository so it can be **reused for VM creation across one or more registered clusters** — eliminating repeated uploads to individual clusters and simplifying image lifecycle management from a single interface.

## 4.4 Uploading an image to Prism Central

Before touching the UI, the upload demo insists on prerequisites — an image failing any of these wastes an upload window:

- **Storage capacity** is sufficient on the target clusters; **network connectivity** is stable to prevent upload failures.
- The file is in a **supported format** — typically ISO for installation media, or disk formats such as RAW, QCOW2, or VHD — and **doesn't exceed supported size limits**.
- The cluster **hypervisor and AOS version** are compatible with the image type, and the **required ports between Prism Central and the clusters are open** for image distribution.

The flow begins at **Compute → Images** in Prism Central. The **Images dashboard** is the centralized management hub of the image service — a single unified repository for the media files used to deploy and update VMs across all registered clusters; from here you upload new images, import images already on Prism Element, and define image placement policies. Select **Add Image**, and the first page asks how Prism Central should get the bytes — **three ways to specify an image source**:

1. **Upload a file directly** from your computer.
2. **Provide a URL** to an image on a web server or an **NFS or SMB share**.
3. **Create a reusable image from a disk already attached to a VM**.

The demo takes the URL route, then names the image, selects a type, and fills the optional **Description** and **Checksum** fields (keeping the default name; the correct type — *disk* — was already selected). The checksum is a quiz favorite:

> [!important] What the checksum field is really for
> A **checksum** is a **digital fingerprint** whose primary purpose is **data integrity** — verifying the file you upload is exactly the source file, with no corruption or unauthorized changes. Large images are susceptible to **bit rot or packet loss** during upload; the checksum lets Prism Central verify the file arrived **one hundred percent intact**. Vendors publish a hash (usually **SHA-256**); entering it proves the image wasn't tampered with or swapped for a malicious version — and if IT policy mandates checksums, this is where they go. It is *not* compression (Prism Central handles that during backbone distribution), not encryption, and not placement (that's categories).

**Next** opens the second page: **where the uploaded image will be available**. The demo environment has one registered cluster, so one checkbox — but in a larger deployment this is where you'd stop selecting clusters manually and define an **image placement policy** instead (4.6). The demo places the image directly on its one cluster and selects **Save**, monitors the upload on the **Tasks dashboard**, and confirms on the Images dashboard: the **Rocky Linux image** is uploaded and ready for use.

## 4.5 Importing an image from Prism Element

The import demo runs in reverse: the image already exists on a cluster, and Prism Central adopts it. It starts in **Prism Element → Settings → Image Configuration** — essentially **the local image library for a specific cluster**.

> [!example] Uploading at the cluster level (Prism Element)
> Select **Upload Image** and enter a name. Note that the **self-service container is selected by default** as the destination — the demo deliberately picks a different container. Then specify an **image source**: a **URL** Prism can fetch from, or a **file already downloaded** to the machine you're on. **Save**, watch the **Tasks dashboard**, and when the task completes the image appears on the Image Configuration page with status **Active** — ready for use.

The container default is not a footnote — it's the other quiz favorite from this course:

> [!important] SelfServiceContainer — the landing zone for Prism Central
> The **self-service container** is a **system-defined storage container automatically created on Nutanix clusters** to act as the **primary landing zone for resources managed by Prism Central**. The quiz names it **SelfServiceContainer**; distractors are `default-container-9692` (may exist on a cluster, but isn't the system-defined PC container) and the invented `NutanixManagementContainer` / `PrismCentralImagesContainer`.

Now switch to Prism Central: **Compute → Images → Import Image**. The dialog offers **import all images**, or **just some images from a specific cluster** — a choice that maps to two different jobs:

> [!example] Scenario A — fresh Prism Central over ten standalone clusters
> A new Prism Central instance now oversees **ten existing standalone clusters**, each with its own Windows 2022 template and assorted diagnostic ISOs. Choose **import all images**: you get a **full inventory** in one view — and discover, say, **twelve versions of the same Ubuntu ISO**. Delete the eleven stale ones, set a placement policy to distribute the gold version back out, and you've standardized the company in one session.

> [!example] Scenario B — one hardened image off a dev cluster
> Engineers on dev cluster *dev-01* built a perfectly hardened, pre-configured **Rocky Linux** image needed on *prod New York* and *prod London*. Importing *all* images would drag along the fifty test ISOs and broken VM disks on the dev cluster — so choose **import images from a specific cluster** and take only the one verified image.

Either way: make the selection, **Save**, check success on the **Tasks dashboard**, and the image appears on the Images dashboard — now managed by Prism Central and able to take advantage of **categories, placement policies, and more**. Remember 4.1's nuance: it **remains on Prism Element**, but can only be **updated, modified, and managed from Prism Central**.

## 4.6 Placement policies — the librarian

Both demos end with the same question: an image is in the catalog, but which clusters should hold a copy, and who decides? The **image placement policy** exists to **automate and govern the distribution of VM images across multiple clusters**. The demo's framing is worth keeping: the **Images dashboard acts as the library, and placement policies act as the librarian**, ensuring the right images are always on the right clusters without manual intervention. A policy matches images to clusters by **criteria** — categories, which [[Nutanix/ECA/03_Managing_Images|ECA 03 — Managing Images]] develops into full placement-policy mechanics and chapter 05 covers as a topic in its own right.

The one design decision when defining a policy is its **enforcement level**. In both cases images are pushed to the clusters defined in the policy; the difference is what happens when someone tries to route around it:

| | **Soft enforcement** | **Hard enforcement** |
|---|---|---|
| Policy push | Images pushed to policy-defined clusters | Images pushed to policy-defined clusters |
| Manual override | **Allowed** — images can be copied to clusters outside the policy's parameters | **Prevented** — no manual overrides |
| Use when | Convenience and speed | **Compliance and licensing requirements** |

The quiz dresses this up as a scenario: moving a verified VMDK from dev to several production clusters while guaranteeing **no manual override can place it on non-compliant clusters** requires **hard enforcement**. The wrong answers fail differently — **bandwidth throttling** limits network consumption but doesn't govern placement, and **category mapping** identifies the entities a policy matches without defining enforcement level.

## Key takeaways

- **Two image types**: an ISO image is a copy of optical-media data; a disk image is a virtual clone of a physical disk (structure, files, folders). The image service (an **AHV** feature) supports `raw`, `vhd`, `vhdx`, `vmdk`, `vdi`, `ova`, `iso`, `qcow2`.
- **Port `2007`** must be open for the image service — not `9440` (Prism web console), `8080`, or `2222` (SSH to storage controllers).
- **Location decides management**: images uploaded to Prism Element are single-cluster; images migrated to Prism Central remain on the cluster but are managed only from Prism Central.
- **Prism Central = one gold image**: categories auto-push to newly tagged clusters, RBAC grants catalog use without cluster admin rights, and backbone distribution (with compression) works like a private CDN. Traps: sync bandwidth, drift if edited via Prism Element, and deletion cutting clusters off from new deployments.
- **Upload vs import**: upload brings a new file (computer, URL, NFS/SMB share, or an existing VM's disk) into the PC repository; import adopts an image already on Prism Element — **all images** for inventory, or **a specific cluster's images** to cherry-pick.
- **Checksum = data integrity** (a digital fingerprint, typically SHA-256) — not compression, not encryption, not placement.
- **SelfServiceContainer** is the system-defined container auto-created on clusters as the landing zone for Prism Central resources.
- **Placement policies**: soft enforcement permits manual overrides; **hard enforcement** prevents them — use hard for compliance and licensing.

## Test yourself (course quiz — passing score: 3 questions)

1. **Which specific network port must be open to allow the Nutanix Image Service to function correctly?**
   - ☐ Port 8080
   - ✅ **Port 2007**
   - ☐ Port 9440
   - ☐ Port 2222
   > The image service uses `2007`; `9440` is the Prism web console, `8080` is alternate web traffic, `2222` is SSH to storage controllers.

2. **What is the primary purpose of entering a checksum when uploading a new image to Prism Central?**
   - ✅ **To verify data integrity of the file.**
   - ☐ To compress the image during the upload.
   - ☐ To encrypt the file for secure storage.
   - ☐ To define the cluster placement policy.
   > A checksum is a digital fingerprint proving the file arrived intact; compression happens during backbone distribution, encryption is a separate function, and placement comes from categories.

3. **Which Nutanix storage container is created by default to store resources (such as images) managed by Prism Central?**
   - ☐ Default-container-9692
   - ✅ **SelfServiceContainer**
   - ☐ NutanixManagementContainer
   - ☐ PrismCentralImagesContainer
   > SelfServiceContainer is the system-defined container automatically created on clusters as the landing zone for PC resources; the others are ordinary or invented names.

4. **What is the definition of an ISO image within the Nutanix Image Service?**
   - ✅ **A binary copy of an optical disk.**
   - ☐ A virtual clone of a physical disk.
   - ☐ A compressed archive of a VM disk.
   - ☐ A configuration file for a virtual VM.
   > ISO = copy of optical media; the "virtual clone of a physical disk" is a disk image; a compressed VM-disk archive describes an OVA.

5. **An administrator needs to move a verified VMDK disk image from a development cluster to several production clusters, and wants to guarantee that no manual overrides can move this image to non-compliant clusters. Which placement policy setting should be used?**
   - ☐ Bandwidth Throttling
   - ☐ Soft Enforcement
   - ✅ **Hard Enforcement**
   - ☐ Category Mapping
   > Hard enforcement blocks manual overrides to meet compliance and licensing; soft allows them, bandwidth throttling governs network use, and category mapping identifies entities without setting enforcement.

6. **A company deploys a new Prism Central instance to manage 10 existing standalone clusters, each with its own version of a Windows template. The administrator wants to standardize by identifying all existing images and then distributing a single "gold image." Which action comes first?**
   - ☐ Create a bandwidth throttling policy.
   - ☐ Upload the gold image via URL.
   - ✅ **Import all images from all clusters.**
   - ☐ Configure a hard enforcement policy.
   > Importing everything first builds the full inventory that reveals version sprawl; uploading the gold image and setting policies come after the centralized library exists.

---

Next chapter: [[Nutanix/NHCF/05_Prism_Categories|05 — Prism Central Categories]], the tagging system Nutanix reuses everywhere.
