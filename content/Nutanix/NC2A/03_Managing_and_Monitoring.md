---
tags: [nutanix, learning, nc2, day-2-operations, backup-dr, monitoring]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NC2A-Azure 6.6, Module 3 "Managing and Monitoring NC2"
---

# Chapter 03 — Managing & Monitoring NC2

> Up: [[Nutanix/NC2A/NC2A|Nutanix NC2A index]] · Prev: [[Nutanix/NC2A/02_Deploying_NC2_Azure|02 — Deploying NC2 on Azure]]

**In this chapter** we cover everything that happens *after* [[Nutanix/NC2A/02_Deploying_NC2_Azure|chapter 02]] leaves you with a running cluster — the day-2 life of an NC2 deployment. The module splits into two lessons, and so does the chapter: **managing** (grow capacity, replace hosts, hibernate/resume/terminate, build UVM networks, run VMs, protect data with Nutanix DR and **Cluster Protect**) and **monitoring, maintaining, troubleshooting** (health dashboards, alerts, events, **NCC**, log collection, support access, **LCM** upgrades). The reassuring theme throughout: below the NC2 console this is the same Prism you already know from [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] and [[Nutanix/ECA/10_Health_Monitoring|ECA 10]] — the cloud changes the edges, not the core.

> [!info] Which cloud are we on?
> The course teaches NC2 management across **both** public clouds — Nutanix documents NC2 on AWS and NC2 on Azure as near-parallel guides — and several demo labs happen to run on an AWS cluster. Where a feature exists on only one side, the course says so explicitly: **hibernate/resume and Cluster Protect are NC2 on AWS only**, while the **support tunnel is Azure only**. All of it is quiz material, so it all stays in this chapter.

---

## 3.1 Updating cluster capacity — adding nodes and mixing types

The first management task is the oldest one in the book: the cluster you deployed is too small, and you want to grow it. As with on-prem Nutanix clusters, you can **add nodes** to a cloud cluster to increase capacity — but NC2 imposes a floor on who is allowed to grow:

> [!important] Expansion rules (exam favorite)
> - You need a **3-node cluster at minimum** to increase capacity — **one-node clusters cannot be expanded**.
> - NC2 also allows you to **mix certain instance types** when expanding (a *heterogeneous cluster*): deploy a base cluster with one node type (the lab uses `z1d.metal`) and add a different type (the lab uses `i3en.metal`) when expanding. The rule isn't "only those two types" — it's **any node type Nutanix documents as supported for node mixing/heterogeneous clusters** (see the *Creating a Heterogeneous Cluster* section of the NC2 on AWS Deployment and User Guide). That distinction is literally quiz question one.

This matters later because the same "add a node" machinery is what NC2 uses automatically when a host fails — section 3.11 shows the automatic version of what you're about to do by hand.

## 3.2 Manually replacing a host

If a host misbehaves or turns unhealthy, you don't have to wait for automation — you can **manually replace it from the NC2 console**. The replace-host operation is a controlled three-step swap: to replace **Host A** with **Host B**, NC2 will **add Host B to the cluster**, **migrate the VMs from Host A to Host B**, and then **remove Host A**. That exact sequence is another quiz question — worth memorizing in order.

The click-path: in the NC2 console, open the cluster (click its name, or the ellipsis → **Settings**), and on the **Summary** page open the **Hosts** tab — it lists every host's name, type, IP, **CVM IP**, and state. Click a host's ellipsis → **Replace Host**. The dialog warns you that host replacement can affect **rack-aware resiliency** (with a link to **KB 9723** on rack-awareness limitations), asks for a **reason**, and the confirmation button is labelled **Condemn** — the same verb NC2 uses internally when it condemns a failed node automatically.

> [!warning] You pay for the spare during the swap
> While VMs are migrating, you have **one additional host** in the cluster — and you **incur additional charges** for that new, extra host until the original has been replaced and removed.

## 3.3 The cluster lifecycle — hibernate, resume, terminate

Now that you can grow and repair a cluster, the next question is what to do with one you don't currently need. NC2 gives a cloud-native answer to a lifecycle problem on-prem clusters don't have: if you're not using a cluster for an extended period but want the option of using it in the future, you can **hibernate** it (**NC2 on AWS only**).

The mechanics are worth understanding rather than memorizing, because they explain the billing story. When a cluster is created, an **S3 bucket is created alongside it and stays empty until the first hibernate**. When you hibernate, **all cluster data is copied into that S3 bucket** and **all instances are stopped and released to AWS** — you give the hardware back. On resume, data is copied back to the hosts, *and a copy stays in the S3 bucket as a backup*.

> [!important] Hibernation — effects and timeline
> - **Before** hibernating you must **power off or migrate all VMs** running on the cluster.
> - Hibernating takes **~30–40 minutes**; the Cluster Status changes to **Hibernated**. Resuming takes **~30–40 minutes** and returns the status to **Running**.
> - While hibernated you are **not billed for Nutanix software usage or the bare-metal instances** — but AWS **may charge for the data stored in S3**.
> - **NC2 consumes none of your reserved licenses** while the cluster is hibernated; on resume, an appropriate license is **automatically applied from your reserved license pool** if enough reserved capacity is available.
> - After resume: data is recovered from S3 **in the same state** it had pre-hibernate, the **licensing state returns to what it was**, **host and CVM IP addresses stay the same**, and a copy of the data **remains in the S3 bucket for 6 days** after a successful resume.

The lab flow is long but every step is a real dependency, so here is the compressed version with all the numbers. First, stop everything inside the cluster: SSH to the Prism Central VM, run `cluster stop` (type `I agree`; it takes **5–8 minutes** — do not proceed until *all* services have stopped), then `sudo poweroff` to shut the PC VM down. Second, connect to the **CVM** — and note that in NC2 the **CVM can only be accessed with a private key: password authentication is disabled for both the CVM and the AHV host** — and confirm the Prism Central VM is really off (`acli vm.get <PC>`, and `acli vm.off <PC>` if it isn't). Third, from the NC2 console: cluster details → **Actions → Hibernate** → read the confirmation → **type the cluster name** → **Hibernate Cluster**. Copy the **Cluster ID** from the General section and paste it into the Amazon S3 dashboard's bucket search — you'll see the cluster data that was copied up during hibernation.

Resuming is the reverse with two waits: **Resume Cluster** (30–40 min to operational), then SSH to the CVM and `acli vm.on <PC>` — the PC VM takes **3–5 minutes** to boot (if SSH to it fails, it's still booting; wait 3–5 minutes and retry). Finally log into the PC VM and run `cluster start`. If you see ***"Failed to reach a node where Genesis is up"***, that just means Genesis is still starting — wait and let the services come up.

> [!important] You cannot hibernate a cluster if…
> - the **Cluster Protect feature has been enabled and is active**, or
> - the cluster is **hosting a Prism Central that protects other clusters**.
>
> To hibernate an ordinary protected cluster you must **unprotect it first**; to hibernate the cluster *hosting* Prism Central you must unprotect **that cluster and every other cluster managed by that Prism Central**, then turn Prism Central off.

**Terminating** is the end of the lifecycle, and it comes with the module's loudest warning: **only terminate clusters from the NC2 console — never delete resources directly from your public cloud console**. If you terminate (or delete nodes) from the cloud console, **NC2 will attempt to re-provision the missing nodes** — the very automation that heals failures will resurrect the cluster you tried to kill, and you'll pay for it. Two softer rules complete the picture: you **do not need to delete the license reservation** when terminating if you intend to use the same quantity of licenses in the future (just leave the reservation parked), and **don't delete the cluster on which Prism Central is deployed** while that Prism Central has multiple Prism Elements registered.

The three lifecycle actions compared — this is the table to keep in mind for the exam:

| Action | What happens | Timeline | Billing / licensing effect |
|---|---|---|---|
| **Hibernate** (AWS only) | All data → S3 bucket; instances stopped and **released to AWS**; copy kept in S3 | ~30–40 min | No software/bare-metal billing; **S3 storage may still be billed**; **reserved licenses untouched** |
| **Resume** | Data copied back from S3; copy stays in S3 **6 days**; IPs and license state unchanged | ~30–40 min (+3–5 min for PC VM, then `cluster start`) | License auto-applied from the reserved pool if capacity allows |
| **Terminate** | Cluster removed — **from the NC2 console only** | — | Keep the license reservation if you'll reuse the same quantity |

## 3.4 UVM networks and user VMs

With the cluster's life under control, the next layer is the workload layer: networks for **user VMs (UVMs)** and the VMs themselves. The rule that structures everything: **cloud subnets must exist in your cloud account *before* you create a VM network in Prism** — cloud subnets are then **mapped to networks in Prism**, and those networks are what actually enable VM connectivity. (The subnet planning behind this was [[Nutanix/NC2A/02_Deploying_NC2_Azure|chapter 02]]'s job; here we only consume it.)

Creating the Prism-side network is a Prism Element flow: **Settings → Network Configuration → Subnets tab → + Create Subnet** — give it a name, pick the cloud subnet from the **Cloud Subnet** dropdown (search for the subnet ID), add an **IP pool** (start and end address), leave **DHCP Settings** enabled, and enter comma-separated **Domain Name Servers**. The course demonstrates exactly this twice during the Cluster Protect recovery (creating a `Services-Network` and a `VM-Network`), which tells you it's the same flow for day-1 and for rebuilds.

Creating a VM is deliberately familiar — the module's point is that **managing VMs in NC2 is similar, if not identical, to on-prem**: updating VMs, modifying configuration, powering on/off, installing **NGT**, using affinity policies, all from Prism Central or Prism Element exactly as you do today. The lab proves it end-to-end: in Prism Central (**Infrastructure** app) it uploads an Alpine disk image via **Compute & Storage → Images → Add Image** (Image File → **+ Add File** → **Place image directly on clusters** → select all clusters → Save, then watch the **Create image** and **Image upload** tasks). Then **VMs → Create VM** (`AWS-Test-VM`), on **Resources** attach a disk with **Type: Disk**, **Operation: Clone from Image**, image `alpine.qcow2`; on **Networks** attach to subnet `VM-Network` with connection state **Connected** and assignment **Assign with DHCP**; set the boot configuration to **Legacy BIOS Mode**; and after creation, power the VM on, note its DHCP address, and browse to it — the demo VM serves a Nutanix Cloud Clusters page, proving the UVM network path works end-to-end.

## 3.5 Backup and recovery — the familiar Prism toolkit, aimed at the cloud

Now the reason the cluster exists: the data on it. The module's framing is blunt — your NC2 cluster "functions almost identically to a typical, on-prem Nutanix cluster," so the data-protection story is a recap of Prism Central's capabilities, with cloud differences flagged where they exist. The theory underneath (RPO/RTO, replication, BC/DR generally) is already in [[Nutanix/AAPM/08_BC_and_DR|AAPM 08]]; here we only care about the NC2 wiring.

Three layers of protection, in increasing order of orchestration:

- **Native replication** — Nutanix has inbuilt replication to recover from **complete cluster failure**; an **on-prem cluster can act as the remote site** for a cloud cluster. Asynchronous replication offers an **RPO of 1 hour**.
- **Nutanix Disaster Recovery** (formerly **Leap**) — if you want protection policies and recovery plans protecting applications *across multiple Nutanix clusters*, you set it up from Prism Central. This is the bulk of sections 3.6–3.7.
- **Third-party backup** — Nutanix recommends backup products **compatible with AHV** that target **S3 as a backup destination**; **HYCU** and **Veeam** are both AHV-compatible and **qualified as backup solutions for NC2**.

## 3.6 Availability zones and replication schedules

Before you can configure Nutanix DR you need its mental model, and one definition is pure exam material:

> [!important] What is an availability zone?
> Nutanix DR works with sets of **physically isolated locations called availability zones**, and **an instance of Prism Central represents an availability zone**. One AZ is the **primary site** for an application; one or more **paired** AZs serve as recovery sites.

Nutanix DR is **entity-centric and automated**: it uses **categories** to group guest VMs and protect them at scale, and application recovery is flexible — **network mappings**, an **enforceable VM start sequence**, and **inter-stage delays** — and can be **validated and tested without affecting production workloads**. The primary site replicates entities (**protection policies, recovery plans, recovery points**) to recovery sites at the specified **RPO** intervals; when the primary comes back, entities **replicate back** (reverse synchronization), so you can create or update entities at *either* side and they stay in sync.

![[03_dH8FA4Hll1t4h17x_4S3YsnOnHL1yRUHN.png]]

The diagram above shows the simplest pairing — one primary on-prem AZ and one recovery on-prem AZ — but a single primary can in fact replicate to and synchronize with: **up to two on-prem recovery clusters in the same physical location**, **two on-prem recovery sites in different physical locations**, **one on-prem recovery site in a different physical location plus Xi Cloud Services**, or **Xi Cloud Services only**.

The replication schedules are the numbers to memorize — and note the Prism Element vs Prism Central vocabulary shift:

| Schedule | RPO |
|---|---|
| **Asynchronous** | **1 hour or greater** |
| **NearSync** | **1 to 15 minutes** |
| **Synchronous** | **0** |

Prism Element enforces these schedules with **protection domains**; Prism Central uses **protection policies** — which is exactly where we go next.

Two enablement facts complete the theory. First, **Nutanix DR must be enabled on both the primary and secondary sites** before you can fail over; if it isn't enabled you can still create protection policies and recovery plans that *synchronize* to paired sites, but you **cannot perform failover and failback**. Enabling is quick: **Prism Central Settings → Enable Disaster Recovery** (in the Setup category) → let the pre-checks pass → **Enable**; the *Disaster recovery enablement* task takes **~3–5 minutes**. If your primary and secondary clusters are **at the same site and managed by a single Prism Central**, you only need to enable it **once** for both. Second, **pairing**: availability zones in two *different* sites under *different* Prism Centrals must be **paired** before they can replicate entities — but zones at the same site registered to one Prism Central need no pairing. You pair from **Administration → Availability Zones → Connect to Availability Zone** (type **Physical Location**, remote PC IP, admin credentials), and it's symmetrical: adding the cloud Prism Central as an AZ in your on-prem Prism Central **automatically creates the reverse AZ in the cloud Prism Central** — so you only do it **once, on one of the two clusters**.

## 3.7 Protection policies, recovery plans, and a planned failover

Now the hands-on: a **protection policy** automatically secures guest VMs via categories, and a **recovery plan** orchestrates recovering those VMs to a different cluster at the same or a different AZ. The lab builds the classic hybrid pair — on-prem primary, cloud recovery — in four moves:

- **Create the policy** (from the *on-prem* Prism Central): **Data Protection → Protection Policies → Create**; name it `Protect-test-VMs`; set **Primary Location** to **Local AZ** + the on-prem cluster; set **Recovery Location** to the cloud AZ (`PC_<AWS PC IP>`) + `nc2-aws-cluster`; then **+ Add Schedule** — protection type **Asynchronous**, take a snapshot every **Day(s)**, retention type **Linear**, retaining the latest **3 recovery points** on the local AZ **and 3** on the recovery AZ. (You can also add *local* schedules for either location; the lab adds only the replication schedule.)
- **Add entities**: on the Add Entities step, assign the categories **Test Servers: Linux** and **Test Servers: Windows** — every VM carrying those categories is now protected.
- **Create the recovery plan**: **Data Protection → Recovery Plans → Create New Recovery Plan**; name `Recover-test-VMs`; primary **Local AZ**, recovery `PC_<AWS PC IP>`; add `Test-VM` to the recovery sequence. On the **Network Settings** step choose a network type: **Non-stretch networks** map the primary's `Managed Network` to the recovery site's `VM-Subnet` (for both **Production** and **Test Fallback**), while **Stretch networks** use an L2 stretched network that **preserves the IP addresses of VMs migrated from on-premises to cloud** (primary `Stretched-Network` → recovery `NC2 Extend`). The stretched option is the Flow/L2 story from [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]] applied to DR.
- **Fail over**: because entities replicate between paired AZs, the **cloud Prism Central's Protection Policies and Recovery Plans dashboards already show** the policy and plan — you didn't have to recreate them. Select the recovery plan → **Actions → Validate** → **Proceed** (validate before you trust a plan), then **Actions → Failover**, failover type **Planned Failover**, type `Failover` to confirm.

> [!tip] Two failover gotchas from the lab
> - A **License Validation** warning may appear on failover — the lab proceeds with **Execute Anyway**.
> - The failover's tasks take **~5–8 minutes** (watch the plan's Summary tab and the Tasks → Failover tab). Afterwards `Test-VM` runs on the **cloud** cluster (launch its console to confirm) and is **gone from on-prem** — a planned failover is a *move*, not a copy.

## 3.8 Cluster Protect — insurance against losing an entire AZ (AWS only)

Everything so far protects against *logical* failure. **Cluster Protect** (NC2 on AWS only) exists for a scarier scenario: NC2 on AWS runs on **bare-metal instances with local NVMe storage**, so if **an AZ fails** — or if someone **terminates bare-metal nodes directly in the AWS console** — you can experience outright **data loss**. Cluster Protect mitigates exactly that: it stores **Prism Central configuration, UVM data, and volume group data (with snapshots) in AWS S3 buckets**, so after a failure you can **recreate the cluster with the same configuration and recover from S3** — business continuity even through a **complete AZ-level failure**.

![[03_YMlac-DAlAfv6T4G_zPc283ANdJGt16SA.png]]

Not everything rides along. The module is explicit about what's protected and what isn't — the right-hand column's services keep running but **their data is not recovered**:

| Protected services (metadata recovered) | Unprotected services (keep running, data NOT recovered) |
|---|---|
| Nutanix Disaster Recovery, Flow Network Security, Prism Pro (AIOps), VM management, Cluster management, Identity and Access Management (IAMv1), Categories, Networking | Nutanix Files, Self-Service, LCM, Nutanix Kubernetes Engine, Objects, Catalog, Images, VM templates, Reporting Template |

The operating rules, all of them quiz-worthy: you can register **multiple clusters with one Prism Central in the same AWS AZ** and protect them all through it; **Prism Central can be recovered on any AWS cluster it was previously registered with**; **all UVM and volume group data is protected automatically to S3 with a 1-hour RPO**; and **only the two most recent snapshots per protected entity are retained**. When recovery is initiated, the impacted clusters are **marked as failed** and **new recovery clusters with the same configurations are created through the NC2 console** — and here's a fork worth noting: if you had let the **NC2 console create your VPC, subnets, and security groups**, NC2 creates them again automatically during recovery; if you created them **manually**, you must **recreate them manually in the AWS console**.

> [!important] Cluster Protect prerequisites (the exam numbers)
> - License tier: **AOS Ultimate or NCI Ultimate**; software floor: **AOS 6.7 or higher** and **Prism Central 2023.3 or higher**.
> - **Only new cluster deployments** can be protected — clusters created on versions earlier than AOS 6.7 **cannot** be protected later.
> - A cluster that is a **DR source or target cannot also use Cluster Protect**.
> - The two S3 buckets must be **empty, dedicated** (only UVM/volume-group and Prism Central backups), have **public access blocked**, and — the detail the quiz loves — **be prefixed `nutanix-clusters`**: NC2 creates an IAM role scoped to that prefix, and **the protect commands fail if the prefix is wrong**.

## 3.9 Enabling Cluster Protect — the six setup steps

Cluster Protect is enabled as a checklist, and the course helpfully numbers it for you. **One**: deploy the cluster with protection — the cluster-creation wizard has a **Cluster Protect** tab where you select **I want to protect the cluster** (choosing *"I will protect the cluster myself / I do not need protection"* leaves Cluster Protect **Disabled** on the Summary page). **Two**: create **two S3 buckets** — one for UVM/volume-group data (the lab: `nutanix-clusters-uvm-vg-data`), one for Prism Central (`nutanix-clusters-pc-data`). **Three**: deploy Prism Central **in an NC2 cluster** and register the cluster with it — the Summary page's Cluster Protect widget tracks your progress with two steps, *Register to a Prism Central* and *Configure Prism Central and Cluster Protect* (in the lab, Prism Central was already deployed, so step one was already complete).

> [!warning] Prism Central must live in NC2 for Cluster Protect
> You **cannot use Cluster Protect if your NC2 cluster is connected to an on-prem Prism Central** — PC must be deployed in an NC2 cluster.

**Four**: protect Prism Central itself. SSH to the Prism Central VM and run `pcdr-cli protect -b s3_bucket_name -r aws_region` (bucket name and region substituted — remember the `nutanix-clusters` prefix or the command fails). Verify with `pcdr-cli list-protection-targets`: until the first sync completes it shows *sync in progress* — the **initial backup takes ~45–60 minutes** — after which it shows time elapsed since last sync. From then on **Prism Central's configuration is backed up once every hour** and lands in the bucket's **`pcdr/`** folder.

**Five**: enable **Multicloud Snapshot Technology (MST)** — the machinery that replicates protected UVMs and volume groups to S3. MST **uses Nutanix Disaster Recovery to periodically create recovery points with a 1-hour RPO** and pushes the snapshots to the bucket (that's quiz question seven: *MST uses Nutanix DR to create recovery points*). The command, run from the Prism Central VM:

`clustermgmt-cli deploy-cloudSnapEngine -b S3_bucket_name -r aws_region -i IP1,IP2,IP3 -s Private_Subnet`

— where `IP1,IP2,IP3` are the three IPs for the MST service VMs and `-s` is the **AWS private subnet configured for Prism Central**. It **deploys MST as a 3-VM cluster** and can take **up to 60 minutes** (30–45 in the lab); rerun the command to check status, and if the deployment fails, clean up with `clustermgmt-cli delete-cloudSnapEngine` and run it again. Once initialized, the bucket contains an `ltss_config` file.

> [!important] MST IP requirements (before you deploy)
> - Reserve **at least 3 IP addresses** in the Prism Element DHCP pool for MST.
> - The **static IPs** reserved for MST must be **outside the DHCP range of the MST subnet**.
> - **4 IPs from the DHCP range** of the MST subnet will be used by the MST VMs.

**Six**: protect the cluster itself — from the Prism Central VM, `clustermgmt-cli protect-cluster -u uuid`, where the UUID is the **Cluster ID shown on the cluster's Summary page in the NC2 console** (or from `nuclei cluster.list`). This creates a protection policy named **`s3-protection-rule-<UUID>`** whose **recovery location is the AWS S3 bucket**; the *Protecting cluster*, *Create protection rule*, and *Update VM* tasks take **~5–8 minutes** (the latter two may take a few minutes just to appear). On any protected VM, the **Recovery Points tab** shows when it was last backed up to S3 — with only the **two most recent recovery points** retained.

## 3.10 Recovering with Cluster Protect — the six-stage rebuild

The recovery demo is the module's centrepiece, and it's best remembered as six stages (each has its own video in the course, which is why the extraction is so long). The table is the skeleton; the prose underneath holds the details that make each stage work.

| Stage | What you do | Key command / time |
|---|---|---|
| **1. Set clusters to failed state** | Note the PC UUID first (you'll need it to recover PC from S3), then NC2 console → **Settings → Advanced → Set Cluster State to Failed** | `nuclei cluster.list` (piped through `head -4`) |
| **2. Recreate the failed cluster** | Summary → **Cluster Recovery → Start Cluster Recovery → Recreate the Impaired Cluster** → **Recreate Cluster**; the new cluster **must get a different name** (enforced); review **Previous Network Configuration** (the failed cluster's VPC + management subnet) and optionally change them under New Network Configuration | ~30–45 min; status **Recovery in Progress → Running** |
| **3. Recreate PC + UVM networks** | **Launch Prism Element** → EULA → **Disable Pulse** → Settings → Network Configuration → recreate `Services-Network` and `VM-Network` (cloud subnet, IP pool, DHCP, name servers) — the flow from section 3.4 | — |
| **4. Recover Prism Central** | PE Home → Prism Central widget → **Deploy** → **Upload Installation Binary** (metadata + binary, ~5–8 min), then from the recovered cluster's CVM: | `pcdr-cli recover -b nutanix-clusters-pc-data -r us-west-2 -n Services-Network -c <PC_UUID>` · task **~60–90 min** |
| **5. Redeploy MST** | From the recovered Prism Central: | `clustermgmt-cli deploy-cloudSnapEngine …` · **~30–45 min** |
| **6. Recover UVM/VG data** | Build the recovery plan, run an **unplanned failover**, finalize, re-protect | `clustermgmt-cli create-recovery-plan -o UUID_OldPE -n UUID_NewPE` → failover **~5–8 min** → `clustermgmt-cli finalize-recovery -u UUID_OldPE` → `clustermgmt-cli protect-cluster -u UUID_NewPE` |

The details worth keeping: in **stage 4**, after the *Prism Central Recovery* task finishes you log into the recovered PC (EULA; **Disable Pulse** — the *Do not enable Pulse for registered clusters* checkbox auto-selects), then register it from Prism Element: PC widget → **Connect** → enter the **PC IP/FQDN, port `9440`, admin credentials** — registration takes **1–2 minutes**. In **stage 5**, after MST comes back up, the VMs dashboard shows **only the Prism Central VM and the MST (MSP) VMs** — `AWS-Test-VM` is *not* there yet; the VMs come back in stage 6. There, `nuclei cluster.list` now lists **both** the failed cluster and the `-REC` recovery cluster; the created plan appears as **`s3-recovery-plan-<UUID_OldPE>`**, and you run **Actions → Failover → type `Failover`** — an **Unplanned Failover** — whose tasks take **~5–8 minutes**. `AWS-Test-VM` reappears, restored from S3; browse to its IP and the NC2 page confirms the restore. Finally, `finalize-recovery` **removes the category values, protection policies, and recovery plans associated with the failed cluster** (watch the removal tasks on the Tasks dashboard), and `protect-cluster` with the **new** cluster's UUID puts you back under protection — at which point the NC2 console shows the cluster status flipped from **Recovery in Progress** to **Running**.

**Disabling** Cluster Protect is the mirror image, from the Prism Central VM: `pcdr-cli list-protection-targets` → note the protection target's UUID → `pcdr-cli unprotect -u <protection_target_uuid>` → confirm `yes` (Nutanix **recommends keeping Prism Central protected** for seamless cluster recovery) → `nuclei cluster.list` for the cluster UUID → `clustermgmt-cli unprotect-cluster -u <uuid>` → confirm `Y` — which **deletes the categories, protection policies, and recovery plans** created for the recovered cluster.

---

That closes the *managing* half of the module — from here on the question changes from "how do I run and protect this thing?" to "how do I know it's healthy, and what do I do when it isn't?"

## 3.11 Monitoring cluster health — the Health dashboard and automatic node care

Health monitoring is where NC2 is *most* like on-prem: the Prism Element **Health dashboard** is the same three-column instrument panel you met in [[Nutanix/ECA/10_Health_Monitoring|ECA 10]]. Open it from the dashboard dropdown. The **left column** has a tab per entity type — **VMs, Hosts, Disks, Storage Pools, Storage Containers, Cluster Services** (plus **Protection Domains** and **Remote Sites** when configured) — each showing the entity total and health state. The **middle column** details whatever entity you selected, and the **right column**'s **Summary** tab rolls up all health checks by status and type.

![[03_G0IDIsITxCTypH-Z_oQakuNFRYEEoG88T.png]]

The course's guided walk is a good model of real troubleshooting. Click **Failed** on the Summary tab and the **Checks** tab opens with the offenders — in the lab, **Storage Container RF Status** has failed. Click the check: the middle column shows its **description, schedule, and run history**; the right column shows **causes of failure** and **possible resolutions with KB references**. Here the "failure" is deliberate: the lab runs a **single-node cluster, whose replication factor is 1 and cannot be changed** — so the correct fix is to **Turn Check Off** (confirm with **Yes**; the same page also lets you configure the check's **Alert Policy** and **Schedule**). From the right column's **Actions** menu you can manage checks, **set the NCC schedule**, **run NCC checks**, and **gather logs** — running **All Checks** takes **~2–5 minutes** and produces a downloadable output file.

> [!tip] KB numbers are URLs
> The NCC output file references Knowledge Base articles — any KB number resolves at `portal.nutanix.com/kb/<number>` (e.g. KB 1536 → `http://portal.nutanix.com/kb/1536`), so you can attempt a self-resolve before opening a support case.

Before moving on, the module injects the *cloud-native* health story — **automatic node failure detection**. NC2 can detect and remediate node failure as routine maintenance: it **detects node failure within a few minutes**, then **automatically condemns the failed node, adds a new node to the cluster, and removes the failed node**, bringing the replacement online in **approximately one hour** (varying with data-replication time and your setup). Depending on the failure type, workloads on the failed node are **migrated or restarted on the remaining nodes**. Note this is the *same* add-migrate-remove sequence as the manual host replacement in 3.2 — just triggered by NC2 instead of by you. That exact detection/replacement timing is the monitoring quiz's first question.

## 3.12 Alerts — dashboards, policies, and how to silence them

Both Prism Central and Prism Element show alerts and events, with dedicated dashboards where you can review, **acknowledge**, and **resolve** alerts and configure email notifications. The NC2-relevant part is Prism Central, plus the differences between the two consoles.

In Prism Central, every entity dashboard carries a filtered view — the **Clusters dashboard shows cluster-specific alerts** — and there are also **dedicated Alerts and Events dashboards** aggregating everything across all managed clusters. Open the Alerts dashboard via the **Infrastructure** application → **Activity → Alerts**: the **List** tab (default) groups alerts by **source entity, impact type, severity, status, cluster**, the time the alert was **first created**, and its **most recent occurrence**. The **Alert Policies** dropdown at the top switches between three policy worlds: **User Defined** (your custom policies), **System Defined** (the defaults), and **External Defined** (policies created by applications via the Nutanix API — you can **view but not modify** those).

Clicking an alert's name opens its details page: the **left pane** holds source entity, severity, impact type, date/time, and **a link to a relevant KB article when one exists**; the rest of the page shows a summary, description, and **potential remediation steps**; the top buttons are **Acknowledge** (you intend to take action) and **Resolve** (the issue is remediated), with a **Help** icon linking the documentation. One quiz question lives here: to see *just cluster-related alerts from the last two weeks*, use **both** the **Clusters** dashboard (pre-filtered for you) **and the Alerts** dashboard (manual filters) — neither alone is the answer.

Creating your own policy is a worked example worth internalizing:

> [!example] A custom VM CPU alert policy
> From **Alert Policies → User Defined → Create Alert Policy** (policies can target **VMs, clusters, or hosts**, and one policy can cover **all entities of a type** sharing criteria): set entity type **VM**, entity **All VMs**, metric **CPU usage** — the name **VM CPU Usage** auto-generates (editable). Set the **Impact Type** to **Performance** (it's a performance descriptor for whoever resolves the alert). Enable the policy on creation, but **skip auto-resolve** — you want anomalies investigated *before* the alert disappears. Then the thresholds: behavioral anomaly → **Warning** on every anomaly, **ignoring all anomalies between 0 and 70%**; static threshold → **Critical if > 90%** — in the course's specification, critical fires when CPU exceeds 90% **for 10 minutes or more**. Upper/lower bounds can be added for either severity if you need finer control.

Two silencing mechanics complete the section. To stop **one** alert: open its details page → click the **alert policy** link in the left pane → in **Update Policy**, **uncheck the Global Rule** for the offending severity and save — that disables all messages for that policy (the course's example unchecks **Warning** to silence the *"high time difference between Prism Central and registered Prism Elements"* alert). To stop **many** alerts during a planned maintenance window: use the **nuclei CLI** — but note this method **only works for the cluster entity type**.

And the Prism Element vs Prism Central differences, which the module states twice, so they matter:

| | Prism Central | Prism Element |
|---|---|---|
| Dashboards | **Separate** Alerts and Events dashboards; Alert Policies via the Alerts dashboard dropdown | **One dashboard** with tabs for Alerts, Alert Policies, and Events |
| Grouping | Grouping by **cluster, severity, and impact type** — **unique to Prism Central** | Custom views and filters, but no cluster/severity/impact grouping |

## 3.13 Events — three flavours, plus the NC2 console's Notification Center

Events are the lower-stakes sibling of alerts: messages describing cluster-related activities. The **Events dashboard** (Infrastructure → **Activity → Events**) groups messages by **source entity**, **event type**, **cluster**, and creation date/time, supports custom views, and filters via the text field or **Modify Filters** (type, cluster, time created, message title). Clicking an event opens a details page with the specifics on the left and a summary on the right. The taxonomy is the exam-relevant part — every event is one of exactly three types:

- **User action** — things people did, e.g. *an alert email configuration was updated*. Combined with Prism Central's **Audits** feature, these give you a detailed view of *which entities were created, changed, or modified, and which users did it*.
- **Behavioral anomaly** — a sudden, unexpected change in performance that is **not severe or persistent enough to warrant an alert**; it can relate to network, storage, CPU, or memory, and apply to VMs, hosts, CVMs, storage entities, or the cluster itself. The **anomaly detection module** defines a **normal behavior band** per metric from historical data, **publishes baseline values daily**, **measures usage every 5 minutes**, and **flags any value outside the band**. Repeated anomalies on the same entity are worth investigating — a regularly recurring increase in controller IO bandwidth can foreshadow a real cluster problem. Anomaly events get a unique **Actions** menu: **Add to Analysis** (pushes the metric chart — controller IO bandwidth in the example — onto the Analysis dashboard, your [[Nutanix/ECA/09_Performance_Monitoring|ECA 09]] hunting ground), **Select Analysis Session** (adds the chart to a saved session to correlate metrics with alerts and events), and **Alert Settings** (opens the Create Alert Policy window to turn the anomaly into a proper alert).
- **System action** — informational messages requiring no intervention, e.g. *VMs restarted due to HA failover*: everything worked, the message exists for information and audit purposes.

> [!important] Match these three for the quiz
> *Alert email configuration updated* → **user action**. *Unprecedented increase in controller IO bandwidth* → **behavioral anomaly**. *VMs restarted due to HA failover* → **system action**.

The NC2 console adds its own event stream, and this is the one place the *cloud layer* (not AOS) talks to you. Open it via the **ellipsis** next to any entity → **Notification Center** — and note the scope matters, because each scope sees different messages:

| Accessed from | Task notifications | Event messages |
|---|---|---|
| **Customer** | Validating cloud accounts, adding cloud accounts, checking limits for cluster creation | Cloud account status changes (e.g. available → unavailable) |
| **Organization** | Cluster initialization, cluster termination | Cluster creation failures, instance allocation issues, IP allocation issues, node provisioning |
| **Cluster** | Cluster hibernate, cluster resume | Host ping received, unresponsive host agents |

The Notification Center has **three tabs**. **Tasks**: cancel a still-running task or view its info, via each task's ellipsis. **Notifications**: a mix of **Info, Warning, and Critical** messages — the cluster-level examples are Info *"host ping received on time"* and Critical *"Host Agent was unresponsive for more than 120 seconds"*; any severity can be **acknowledged** (ellipses menu → **Acknowledge**, after which the ellipsis greys out). **Settings**: enable email notifications, add recipients, and choose which severities get mailed — **by default only Critical events are emailed**, with Info and/or Warning optional. The **Notifications tab for a cluster shows cloud-specific (AWS or Azure) events** for that entity, each with message, entity, severity, timestamp, and acknowledge state; the date picker defaults to a **30-day range** (with predefined options like **Past week**) and the filter icon narrows by **severity or type**. The **global Notification Center** (bell icon → **View All Notifications**, or via **My Profile**) aggregates alerts for **all customers, organizations, and entities**.

> [!important] The NC2 console does not display AOS events
> NC2-console notifications are the cloud control plane only — **AOS alerts live in the Prism Element web console**.

## 3.14 Health at a glance — Prism Central and the Prism Element Home dashboard

Beyond alerts and events, both Prism consoles offer calmer, summary-level health views — and the course walks both. Your cluster-health toolkit overall: **Prism Central**, the **Prism Element Health dashboard**, **NCC**, and the **NC2 console** for status and notifications.

In **Prism Central**, the main dashboard carries **Alerts** and **VM efficiency** widgets, and (license tier permitting) you can add more — the course adds a **cluster information widget** showing **anomalies in the last 24 hours**, the **resource runway**, and the **number of inefficient VMs**. Every number is clickable: clicking **44** anomalies opens a **filtered Events dashboard** (filtered on event type, time, and cluster) listing behavioral anomalies to review and remediate. For the whole-estate view, type **`health`** in the search field: Prism Central produces a summarized health page for **all entities in all managed clusters** — name, health status (**good, warning, critical, unknown**), latency, and critical/warning alert counts — grouped into **clusters, hosts, VMs, storage containers, and disks**. It's summary-only, so each group ends in a **View All** link; the course follows one **Warning** cluster into the Clusters dashboard to chase alerts, metrics, and configuration from there.

In **Prism Element**, the **Home dashboard** is the at-a-glance view, and its widgets are the last quiz's matching exercise:

- **Health widget** — health status for the cluster *and* its entities, in three states (**good/warning/critical**, as green/yellow/red heart icons); scrolling down reveals hosts, VMs, cluster services, disks, storage containers, and storage pools; clicking opens the **Health dashboard**.
- **Data Resiliency Status widget** — summarizes **how many failures the cluster can withstand** (the example cluster survives a single node failure); hovering the **Failure Domain** and **Fault Tolerance** labels pops up explanations, and clicking opens a details page showing how many component failures the cluster tolerates under the configured failure domain.
- **Alerts widgets** (three of them, one per severity — **critical, warning, informational**) — the most recent **unresolved** alerts; clicking one opens its details page on the Alerts dashboard.
- **Events widget** — the **total number of events** plus **how recently the last one occurred**; clicking opens the Events view of the Alerts dashboard.

The **Prism Element Health dashboard** itself is the drill-down instrument. Its **left pane** lists entity tabs — by default **8 categories: VMs, hosts, disks, storage pools, storage containers, protection domains, remote sites, cluster services** — all collapsed until clicked; the **middle pane** shows the same entities with more detail plus a **Currently Watching** counter (49 entities in the cluster, 14 currently in view); the **right pane** provides NCC access, past-check info, check management, and log downloads. Every group is clickable in both panes: selecting **VMs** expands the left pane into groupings (by host, memory, reserved memory, disk capacity…), hovering a middle-pane row highlights the matching group on the left (the Host row shows 6 VMs — three critical, one warning, two healthy), and clicking **Memory** opens a custom page separating the 14 VMs into **5 memory-size groups** with filters for health, VM type, power state, and CPU count. The course's punchline: only the **4–8 GB** group is problematic, and **See all in this group** drills into exactly those five VMs — each represented by a circular icon that reveals name and configuration on hover, so you can decide what to adjust.

## 3.15 Nutanix Cluster Check (NCC)

When dashboards aren't enough, you run the doctor. **NCC is cluster-resident software** that **helps diagnose cluster health and identifies configurations qualified and recommended by Nutanix** (that definition is verbatim quiz material). It **continuously and proactively runs hundreds of checks**, raising alerts or — depending on the issue — **automatically creating Nutanix Support cases**; and it can run **as long as the individual nodes are up, regardless of cluster state**. Where you can run it is a classic exam trap: **from Prism Element, both the web console and the command line; from Prism Central, the command line only**.

Every NCC test finishes with one of five statuses, and the distinctions matter:

| Status | Meaning | What you must do |
|---|---|---|
| **PASS** | The tested aspect is healthy (also returned when a check isn't applicable) | Nothing |
| **FAIL** | The tested aspect is **not healthy** | **Immediate action** — otherwise the cluster might become unavailable or need Nutanix Support |
| **WARN** | The plugin returned an **unexpected value** | User intervention, resolve soon to maintain health |
| **INFO** | An expected value that **can't be judged PASS/FAIL**; may carry a Nutanix recommendation | Read it; implement recommendations promptly |
| **ERROR** | The **check itself failed to execute** — an execution problem, not necessarily an entity problem | Investigate the check |

The **Summary tab** (right pane of the Health dashboard) shows the **total number of NCC checks**, the **Off** row (disabled checks), and how many checks are **scheduled to run automatically, need to be run manually, or are triggered automatically by cluster events** — hover a row for the breakdown (the example: 15 failed = **8 scheduled + 4 manual + 3 event-triggered**). Clicking a row filters the **Checks tab** to that status; clicking a check opens its details page with **description, brief history, cause of failure, and potential resolutions**, plus controls to **turn the check off** and **update its alert policy**; the left pane lists all failed checks so you can hop between them.

Running checks manually is the flow from 3.11: **Actions → Run NCC Checks**, choose **All Checks** (or only failed-and-warning, or specific checks), **Run**, and the Health check task completes in **~2–5 minutes**. To schedule instead: **Actions → Set NCC Frequency**, choosing **every four hours, every day** (pick a start time), **or every week** (day of week + start time) — and if alert emails are configured, the results of these automated checks can be **emailed to a list of recipients**.

## 3.16 Collecting logs — which log answers which question

When a case needs real evidence, you collect logs: from the Prism Element **Health dashboard → Actions → Collect Logs**, select the nodes (**+ Select Nodes** → all), and on **Log Settings** choose **All** — which gathers **all standard on-prem AOS logs *plus six logs specific to NC2***: `clusters_agents_upgrader`, `cluster_agent`, `host_agent`, `hostsetup`, `infra_gateway`, and `cloudnet`. (That six-log list is the NC2-specific fact here — memorize it as "the agents, the gateway, the network, and the upgrader".) On **Output Preferences**, set the duration (the lab uses **1 hour**) and the destination: **Download Locally**, or ship directly to Nutanix Support via **FTP/SFTP**, or a **Custom Server**.

> [!tip] Leave anonymization off
> The **Anonymize Output** checkbox masks sensitive information like IP addresses — but it's **resource-intensive and not recommended for effective debuggability**. Nutanix would rather see real IPs in the bundle.

The **Log Collector** task takes **~4–5 minutes** and downloads a zip you can attach to a support case. If you'd rather read logs yourself, the module recaps the canonical locations (full theory in [[Nutanix/ECA/10_Health_Monitoring|ECA 10]]; the diagnostic method is [[Nutanix/AAPM/01_Analyzing_Problems|AAPM 01]]):

| When something's wrong with… | Look at |
|---|---|
| Anything — the log root (process logs at INFO/WARNING/ERROR/FATAL, plus `sysstats` and `cassandra` subdirectories) | `/home/nutanix/data/logs` |
| Node self-monitoring | `/home/nutanix/data/logs/sysstats` — the node runs `ping` (is the network/host reachable), `iostat` (physical + logical I/O device activity), `sar` (system activity report: CPU, memory, disk, process/thread allocation), and `df` (disk free) **every few minutes** |
| Who did what across clusters | `data/logs/consolidated_audit.log` |
| Cassandra metadata DB | `/home/nutanix/data/logs/cassandra` — the `cassandra_monitor` process logs to the root, but the useful detail is in `system.log` |
| A service that didn't start, or a CVM reporting **Down** with no process listing (Genesis issues) | `/home/nutanix/data/logs/genesis.out` |
| The UI — long loading times, page problems | `/home/nutanix/data/logs/prism_gateway.log` (on the **Prism leader** — the node running the Nutanix web server) |
| The storage I/O path | `/home/nutanix/data/logs/stargate` |
| Zookeeper complaints (rarely; only if other logs report Zookeeper unreachable) | `/home/nutanix/data/logs/zookeeper.out` |

## 3.17 Troubleshooting deployment and connectivity issues

Prevention is cheaper, so the module closes the operational loop with the two failure classes you're most likely to actually cause. Cluster deployment failures can have many causes, but **two are the most common: incorrect cloud account configuration and incorrect or insufficient permissions**.

**Configuration and quotas**: NC2's requirements — **supported regions, instance types, networking requirements** — are listed in the NC2 on AWS and NC2 on Azure Deployment and User Guides, and a failed deployment often means one of them isn't met. The course's examples: an AWS account whose **vCPU limit is set too low**, or **Azure networking configured incorrectly so cluster nodes take too long to form**. The remediation checklist: meet the requirements, understand the limitations, know what infrastructure must be deployed and the deployment workflow, **check the notifications in the NC2 console** for specifics, and contact Nutanix Support if it persists.

**Permissions and policies**: in **AWS**, you need an IAM user with **`IAMFullAccess`, `AWS_ConfigRole`, and `AWSCloudFormationFullAccess`**; in **Azure**, you need an **App Registration with access to your subscription** (the object [[Nutanix/NC2A/02_Deploying_NC2_Azure|chapter 02]] had you build) so NC2 can provision and manage clusters. If either is misconfigured, NC2 can't create the cloud resources a deployment needs.

**Connectivity** is the third rail: both clouds must be configured so that (1) your **cloud cluster can connect to your on-prem datacenter**, (2) the **NC2 console can provision and orchestrate** the clusters, and (3) the **network constructs exist for hosts, CVMs, Nutanix services, and user VMs**. Two concrete failure examples: in **AWS**, if **VPN or DirectConnect** isn't set up correctly, **you cannot pair your cloud and on-prem clusters for data protection** — the DR of section 3.7 silently becomes impossible; in **Azure**, **every network interface attached to a Flow Gateway VM must have IP forwarding enabled — both in the Azure portal *and* in the operating system of the Flow Gateway VM**.

> [!warning] The Flow Gateway NIC trap (Azure)
> IP forwarding must be enabled **twice** — on the NIC in the Azure portal *and* inside the Flow Gateway VM's guest OS. Enable only one and your Flow overlay networking ([[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]]) quietly stops working.

## 3.18 Working with Nutanix Support — portals, authorization, and the tunnel

When self-service runs out, three doors open. The **Nutanix Support Portal** is where you read documentation, create support cases, and manage assets/licenses/subscriptions; the help you get depends on your organization's **Product Support Program**. For the cloud underneath, Nutanix recommends subscribing to an **AWS Support Plan** (for EC2 instances, VPCs, and friends) or an **Azure Support Plan** (for Entra ID, VNETs, and friends) — Nutanix supports the Nutanix layer, the cloud vendor supports theirs.

**Support authorization** (a recap of [[Nutanix/NC2A/01_Getting_Started|chapter 01]]'s material) controls what Nutanix can see. The **NC2 Specialists** group can **view customer names, organization names, and cluster details — but cannot access or change them**. When you report an NC2 issue, a specialist may request **admin-level access** to cluster entities to help troubleshooting, and **those access requests are granted by default**; you can manage support authorization to allow **complete or partial access, or block access entirely**, from the **Users** menu (reachable from either the **Customers** or **Organizations** tabs).

**The support tunnel** is the Azure-only escalation path — remote access for the Nutanix Support team to your cluster. Only the **Cluster Owner and Cluster Super Admin** can **open, close, or extend** a tunnel: open it for a set number of hours, close it any time, extend the duration; by default it **automatically closes after a defined period**. Nutanix keeps the connection secure and compliant by consolidating **connectivity, authentication, authorization, audit, and recorded sessions**. The prerequisite: **at least one CVM must be functional and accessible** — if enabling the tunnel fails, contact Nutanix Support. The path: NC2 console → **Clusters** → cluster name → **Settings → General** tab → **Support Tunnel** section → enter the hours → **Open Support Tunnel** (the button is **greyed out if you're not the Cluster Owner or Super Admin**). Once open, the section shows a **timer**, with options to **extend** or **close** — and closing **revokes the Nutanix Support team's remote access**.

## 3.19 Upgrading with Life Cycle Manager (LCM)

The last maintenance task is keeping the stack current, and NC2 hands it to the same tool as on-prem: **Life Cycle Manager**, which tracks and manages the software versions of all entities in the cluster. The lab runs it from Prism Element: **LCM** dashboard → **Settings** tab, where the **Update Source defaults to Nutanix Portal** — LCM downloads its bundles from the Nutanix Portal; clusters without internet can point at a **local web server** or upload bundles directly. Then the **Inventory** tab: note the LCM version (top right), click **Perform Inventory** — **the LCM framework automatically updates itself** if a newer version is available — and wait **~5–8 minutes**. The inventory then lists installed software versions, with one cloud-specific caveat:

> [!important] Cloud clusters are software-only
> **For a cloud cluster, the inventory does not display firmware versions, and you cannot use LCM to update firmware.** LCM on NC2 manages software only.

The lab then updates **NCC**: note the current NCC version in the inventory, open **Updates → Software**, select **NCC**, **View Update Plan**, **Apply 1 Updates** — the update completes in **~3–5 minutes**.

The theory underneath is worth having straight, because the quiz and the guides both lean on it. LCM consists of a **framework** plus a set of **modules**: the framework is accessed through Prism and acts as a **download manager** that validates and downloads module content; the modules are **independent of AOS** and carry libraries, images, metadata, and **checksums for security**. LCM performs exactly **two functions — inventory and upgrades — and LCM updates are not reversible**. Its selling points: **self-managing** (it auto-detects and self-updates its own orchestrator logic and module metadata), **dark-site support**, **upgrade pre-checks** for health, capacity, and version control, and **secure by design** (signed public-key cryptography on framework, modules, and compatibility metadata). Its reach: software updates for **AOS, AHV, Prism, Files, Objects, Calm, Karbon, NCC, and Foundation**; **batched processing** that collates **BIOS, BMC, boot drive, HDD, SSD, NIC, HBA, and expander** updates so pre/post-update actions run **once per host**; multi-hypervisor support (**AHV, ESXi, Hyper-V**); and a common firmware method across **Nutanix, HPE, Dell EMC, Lenovo, Fujitsu, Inspur, and Intel** hardware.

The dashboards differ slightly, and the module tabulates it for you: in **Prism Central** (Admin Center → **LCM**), the dashboard opens on the **Best Practices** tab — five widgets: **General Prerequisites, Updates, LCM Guide, FAQs, Troubleshoot Guide** — plus **Inventory, Updates, and Settings**. In **Prism Element**, the LCM dashboard has **five tabs: the same four plus Direct Uploads**, which is **unique to Prism Element** (dark sites can fetch a bundle and upload it directly, no local web server needed); Prism Element can also **run an NCC check from the Updates tab**, which Prism Central cannot.

![[03_Yuroby_uloelsW05_cJjNk6xirjB-okcB.jpg]]

The flowchart above is the upgrade procedure itself, and its safety property is the headline: **LCM updates a cluster one node at a time — a node goes down, gets updated, comes back up, and only then does LCM move on; never more than one node is down at the same time**, and if LCM hits a problem it **waits for you to resolve it** before touching the next node. The full sequence: 1) LCM **auto-updates its own framework** first if an update is available; 2) it runs its **pre-checks**; 3) it **assigns available updates to batches by dependency** — the classic example: on NX platforms **BIOS depends on BMC**, so they're batched and the BMC is always updated before the BIOS on each node; 4) it picks a node and performs **pre-update actions**; 5) it **performs the update** (per component); 6) it performs **post-update actions** and brings the node back; 7) once **cluster data resiliency is back to normal**, it moves to the next node. Nutanix publishes a **recommended upgrade order** (in the Acropolis Upgrade Guide, or via LCM's **Best Practices → FAQs → View More** KB), but in practice **LCM automatically considers the dependencies and orders the updates appropriately**.

Two closing operational notes. First, the upgrade process is three tasks — **perform inventory, upgrade LCM if necessary, choose the software to upgrade** — repeated as many times as needed; and **run NCC before an update** (cluster health must be clean) **and again after updates** — remembering from 3.15 that from Prism Central, NCC is **command-line only**. Second, inventory persistence: **inventory information for a node persists as long as the node stays in the chassis** — remove the node and LCM forgets it, so when it returns you must **perform inventory again**.

## Key takeaways

- **Capacity**: a **3-node minimum** is required to expand; **1-node clusters cannot be expanded**; expansion may **mix node types** — any combination Nutanix documents for heterogeneous clusters.
- **Replace host**: **add the new host → migrate VMs → remove the old host**, in that order; you're billed for the extra host during the swap.
- **Lifecycle**: hibernate/resume (**AWS only**) each take **~30–40 min**; data lands in S3 (a copy stays **6 days** post-resume); hibernated clusters burn **no software/bare-metal billing and no reserved licenses**; IPs and license state survive; **terminate only via the NC2 console** — cloud-console deletions get **re-provisioned**.
- **DR**: an **AZ = a physically isolated location = an instance of Prism Central**; schedules are **Async ≥1 h / NearSync 1–15 min / Sync 0 RPO**; PE uses protection domains, PC uses **protection policies**; pair AZs once, from either side.
- **Cluster Protect** (**AWS only**): PC config + UVM/volume-group data → S3 at a **1-hour RPO**, **two most recent snapshots** retained; buckets **must be prefixed `nutanix-clusters`**; requires **AOS/NCI Ultimate, AOS 6.7+, PC 2023.3+**, **new deployments only**, and can't coexist with a DR source/target role; **MST is a 3-VM cluster that uses Nutanix DR** to create recovery points.
- **Node failure**: NC2 detects it **within minutes** and has a replacement online in **~1 hour** — condemn, add, remove — migrating or restarting workloads.
- **Alerts/Events**: PC uniquely groups alerts by **cluster/severity/impact type** and splits Alerts and Events into **separate dashboards** (PE uses one dashboard with tabs); events are **user action / behavioral anomaly / system action**; anomalies are band-violations sampled **every 5 minutes** against **daily baselines**.
- **NC2 console Notification Center**: scope-dependent (customer/organization/cluster); severities Info/Warning/Critical (e.g. host agent unresponsive **>120 s**); email **defaults to Critical only**; **AOS events are not shown** — they live in Prism Element.
- **NCC**: run from **PE web + CLI, PC CLI only**; statuses **PASS/FAIL/WARN/INFO/ERROR**; schedule **every 4 h / daily / weekly**; NC2 log bundles add **six NC2-specific logs** (`cluster_agent`, `host_agent`, `hostsetup`, `infra_gateway`, `cloudnet`, `clusters_agents_upgrader`).
- **LCM**: on cloud clusters **software only — no firmware**; **one node at a time**, framework self-updates first, updates batched by dependency; **not reversible** — run NCC before and after.

## Test yourself (course knowledge checks)

### Quiz: Managing NC2

1. **A 3-node cluster of `z1d.metal` needs 4 more nodes. Which node types can be added during expansion?**
   - ☐ Only `z1d.metal` — NC2 does not support node mixing in clusters.
   - ☐ `z1d.metal` and `i3en.metal`, since they are the only two supported node types that can be mixed.
   - ✅ **Any node type that is supported for node mixing/heterogeneous clusters, as described in Nutanix documentation.**
   - ☐ Any EC2 metal instance type.
   *NC2 lets you mix certain instance types when expanding (the lab expands `z1d.metal` with `i3en.metal`) — the rule is "any type documented as supported for node mixing," not a fixed pair.*

2. **Which statement about hibernating an NC2 on AWS cluster is correct?**
   - ☐ Cluster data is removed from the associated Amazon S3 bucket in three days.
   - ☐ Instances in the cluster are not released to AWS for a period of six days.
   - ✅ **NC2 will not consume any reserved licenses while the cloud cluster is hibernated.**
   - ☐ The cluster hosting Prism Central protecting other clusters must be hibernated first.
   *Hibernation stops software/bare-metal billing and freezes reserved-license consumption until resume re-applies a license from the pool; the S3 copy actually persists 6 days after resume, instances are released immediately, and a PC-hosting cluster must be unprotected (not hibernated) first.*

3. **Host A must be manually replaced with Host B. Arrange the steps NC2 performs.**
   - ✅ **Step 1 → Add Host B to the cluster.**
   - ✅ **Step 2 → Migrate the VMs that are on Host A to Host B.**
   - ✅ **Step 3 → Remove Host A.**
   *The replace-host operation adds the new host, migrates the old host's VMs onto it, then removes the old host — with one extra host (and its charges) existing during the migration.*

4. **Which statement about availability zones in Nutanix Disaster Recovery is correct?**
   - ✅ **An availability zone is a physically isolated location, represented by an instance of Prism Central.**
   - ☐ An availability zone is a backup target in a Nutanix-compatible cloud, like AWS, GCP, or Azure.
   - ☐ An availability zone is a category or group of VMs that will be backed up or recovered in the event of a disaster.
   - ☐ An availability zone is a 3-node cluster in a designated backup location meant exclusively as a backup target for the primary site.
   *The module's definition: DR works with sets of physically isolated locations, and one Prism Central instance represents one AZ — one primary, one or more paired recovery AZs.*

5. **The S3 buckets created for Cluster Protect should be prefixed with _________________.**
   - ✅ **`nutanix-clusters`**
   - ☐ `NC2onAWS-clusters` · ☐ `protect-NC2clusters` · ☐ `nutanix-clusterprotect`
   *NC2 creates an IAM role with permissions for S3 buckets with the `nutanix-clusters` prefix — with any other prefix the Prism Central and cluster protection commands fail.*

6. **In a complete AWS AZ-level failure, Cluster Protect ensures the recovery of _____________ and _____________.**
   - ✅ **Prism Central configuration data**
   - ✅ **UVM data** *(completing the second blank — the module's own words: "recover your UVM data and Prism Central configuration from these S3 buckets")*
   - ☐ Nutanix Files data · ☐ Images data · ☐ LCM data
   *Files, Images, and LCM are explicitly on the unprotected list — their services keep running but their data is not recovered.*

7. **The MST uses ______________ to periodically create recovery points.**
   - ☐ Nutanix Self-Service · ✅ **Nutanix Disaster Recovery** · ☐ Acropolis File Services · ☐ AOS Storage
   *MST uses Nutanix DR to periodically create recovery points with a 1-hour RPO and push the snapshots to the S3 bucket.*

### Quiz: Monitoring and Maintaining NC2

1. **How does NC2 handle node failures?**
   - ✅ **NC2 automatically detects node failures within a few minutes of them occurring and brings a replacement node online within approx. one hour.**
   - ☐ NC2 emails designated admins, who must then initiate the host replacement process.
   - ☐ NC2 automatically triggers a support case with the cloud provider for investigation and remediation.
   - ☐ NC2 generates critical alerts in PC and PE and automatically lowers the cluster's Fault Tolerance until a replacement is provisioned.
   *Automatic node failure detection is routine NC2 maintenance: detect within minutes, condemn the failed node, add a new one, remove the old one — ~1 hour to replacement, varying with data replication.*

2. **An administrator wants a list of just cluster-related alerts from the past two weeks. Which Prism Central dashboard(s) allow this?**
   - ☐ Only the Alerts dashboard, with a filter applied.
   - ☐ Only the Analysis dashboard, with specific metrics selected.
   - ✅ **Both the Alerts and the Clusters dashboards — the Clusters dashboard contains a filtered list of cluster-specific alerts, and the Alerts dashboard can be manually filtered.**
   - ☐ Both the Analysis and the Clusters dashboards.
   *Entity dashboards (like Clusters) come pre-filtered to that entity's alerts; the dedicated Alerts dashboard aggregates everything and takes manual filters.*

3. **Match each event to its event type.**
   - ✅ **Alert email configuration updated → User action**
   - ✅ **Unprecedented increase in controller IO bandwidth → Behavioral anomaly**
   - ✅ **VMs restarted due to HA failover → System action**
   *User actions are things people did; behavioral anomalies are changes outside the normal band (not severe enough for an alert); system actions are informational — HA failover succeeded, nothing to do.*

4. **What is Nutanix Cluster Check?**
   - ✅ **Cluster-resident software that can help diagnose cluster health and identify configurations qualified and recommended by Nutanix.**
   - ☐ Cluster-resident software designed to automatically remediate critical alerts and hardware failures.
   - ☐ Cluster-resident software that validates upgrade compatibility in LCM before inventory and upgrade.
   *NCC runs hundreds of checks continuously, raising alerts or auto-creating Support cases — it diagnoses; it doesn't auto-remediate or gate LCM.*

5. **Match the Prism Element Home dashboard widgets to their purpose.**
   - ✅ **Health Widget → Displays the health status for the cluster as a whole, as well as cluster entities.**
   - ✅ **Data Resiliency Widget → Summarizes the number of failures that a cluster can withstand.**
   - ✅ **Alerts Widget → Lists recent issues or anomalies that might require attention.**
   *Three states (good/warning/critical) for Health, failures-withstood for Data Resiliency, unresolved recent alerts for the Alerts widgets — exactly as on the Home dashboard.*

---

That's the whole course — module 4 is only a feedback survey, with no final assignment, so your revision loop is simply to re-run the three chapters' *Test yourself* sets from the index at [[Nutanix/NC2A/NC2A|Nutanix NC2A]] (24 questions in total, all course-verified). When you're ready for the certification itself, the natural next step is the **NCP-CI-Azure 6.7 Exam Readiness** course this track is officially paired with.
