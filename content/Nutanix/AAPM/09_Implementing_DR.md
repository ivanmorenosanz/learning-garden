---
tags: [nutanix, learning, disaster-recovery, replication, ransomware]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 10 "Implementing Disaster Recovery"
---

# Chapter 09 — Implementing Disaster Recovery

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/08_BC_and_DR|08 — BC and DR]]

**In this chapter** we implement what [[Nutanix/AAPM/08_BC_and_DR|08]] argued on paper, moving past the concept level of [[Nutanix/ECA/06_Data_Protection_and_DR|ECA 06 — Data Protection & DR]]: the three replication methods and their RPOs, legacy protection domains and remote sites, then the Prism Central way — enable DR, pair AZs, build protection policies and recovery plans, wire the failover networks, and run test, planned and unplanned failovers. Ransomware defense and DR troubleshooting close the module.

---

## 9.1 Replication methods and DR solutions

DR is measured in two business numbers. The **RPO** is the maximum acceptable data-loss window — "an RPO of 8 hours" means 8 hours of data loss before a failure. The **RTO** is the maximum tolerable service-recovery window — "an RTO of 4 hours" means operational within 4 hours or less. A **DR topology** is replication plus recovery orchestration; three replication methods cover the RPO spectrum:

| Method | RPO | How |
|---|---|---|
| **Asynchronous** | ≥ 1 h (schedules ≥ 60 min only) | VMs/volume groups snapshotted locally, optionally replicated to one or more remote sites |
| **NearSync** | 1–15 min | Async snapshots plus **Lightweight Snapshots (LWS)** on SSDs — constant time, minimal user-I/O impact, scalable and distributed; replicated continuously, with an intermediate snapshot **every hour, retained 6 hours** as RTO checkpoints |
| **Synchronous** | 0 | **< 5 ms latency**; a secondary copy of *all* data — VM data, VM metadata, protection policies — on both clusters, so site failure loses nothing and VM live migration between sites works |

Synchronous at hypervisor level is **Metro Availability**: hypervisor clustering stretched across datacenters, minimizing unplanned downtime and migrating VMs between sites with zero downtime.

To eliminate lost-data cost, cut downtime cost, or meet regulation, the low-RPO options are Metro and NearSync — both protect mission-critical apps, allow granular restore control, and offer orchestrated DR workflows (local and remote). They differ in:

| | Metro Availability | NearSync |
|---|---|---|
| Latency | under 5 ms RTT (synchronous) | async-based, no bound |
| Granularity | storage **container** level | individual **VMs** |
| Data loss | zero | 1–15 min RPO (minimal app impact) |
| Load balancing | yes | no |
| Complexity | one **stretched hypervisor cluster** to build and maintain | conventional cluster pairs |

The third option is **Nutanix Cloud Services (DRaaS)**: no dedicated DR site (low capital investment), managed in Prism Central, with **one-click failover and nondisruptive testing**.

## 9.2 The legacy path: protection domains and remote sites

Legacy DR lives in Prism Element. A **protection domain (PD)** is a group of VMs or volume groups snapshotted locally or replicated to one or more clusters via a remote site. A **standard PD** holds entities (VMs, volume groups, storage containers) backed up locally and optionally replicated asynchronously — **names unique across sites**. A **metro availability PD** is an (active) container linked to a (standby) container **of the same name** on a remote site, synchronously replicated when metro availability is enabled.

Inside a PD, **consistency groups** snapshot VMs and volume groups crash-consistently:

> [!tip] Consistency group rules
> - Keep them **small** — dependent app/service VMs together (web server + database) so they recover consistently; **< 10 VMs** per group (tested to 50, smaller is more efficient).
> - An **application-consistent** group holds **only one VM**.
> - VDI (VMware **View Composer**/**MCS**): each protected VM — **including the gold image** — in its **own CG**, inside a single PD.

Create a PD (Async DR): **Data Protection → + Protection Domain → Async DR**. **Name** tab — name it (unique per cluster pair), **Create**. **Entities** tab — pick VMs/volume groups from **Unprotected Entities**, an existing or new consistency group, optionally **application consistent snapshots** and **auto protect related entities**. **Schedule** tab — replication frequency, retention, optional app-consistent snapshot; replicate to **local, remote, or both** → **Create Schedule**.

> [!important] PD limits (memorize)
> Names unique across sites (see the Nutanix **Configuration Maximums** page). VMware **SRM** and **Metro Availability** PDs: **3,200 files** max. **≤ 10 VMs per PD with LWS**. Group VMs by **similar RPO**. NearSync allows **one schedule** — NearSync VMs get their own PD.

A **remote site** stores the replications — a physical or cloud cluster. Prerequisite: VLANs and network mapping on **both** clusters. Create it: **Data Protection → + Remote Site → Physical Cluster** (or **Cloud**). **Details** — name, optional **Proxy**, capabilities **Backup** (replication target only) or **Disaster Recovery** (backup target *and* dynamic recovery: failover VMs run directly at the remote site), plus the remote cluster's **virtual IP and port**. **Settings** — optional **Bandwidth Throttling** and **Compression on Wire** (not default; more CPU). **Network Mapping** — **VLAN IDs** on both clusters plus the **vStore** (source container holding the VMs, destination container name) → **Save**.

> [!warning] Remote site traps
> Use the **virtual IP** — a remote CVM as proxy is a **single point of failure** for the whole communication. **NAT between clusters is unsupported**; the VIP and remote nodes must share a **subnet**.

## 9.3 Nutanix Disaster Recovery: the Prism Central way

Legacy DR is inflexible — no boot order, network mapping, or in-guest scripts — and re-protection is manual as apps scale. **Nutanix Disaster Recovery** pairs protection policies with recovery plans instead: **categories** group VMs and protect new entities automatically; recovery uses network mappings, staged boot order with optional inter-stage delays; and it's **validated and tested without affecting production**. Prism Central is the **management plane**, syncing categories, policies and recovery plans between PC instances, so everything an app needs for failover already sits at the recovery location. One AZ can hold multiple replication targets; an **availability zone** is all resources (e.g. NTNX clusters) connected to one PC in a territory or datacenter — deploy **scale-out PC** (three VMs) for management-plane resiliency and HA.

> [!important] Requirements and features
> **PC and Acropolis > 5.10** on both sites; **orchestration on AHV only**; create categories and assign VMs. Features: **RPO ≥ 1 h**, **1:1 replication target**, Async/NearSync/Sync, **failover and failback testing** with reporting, **re-IP after failover**. Scenarios: **planned failover/failback, unplanned failover, failover testing**.

Pairing makes one AZ primary, the others recovery sites: the primary replicates **recovery points** of the entities (guest VMs, volume groups, consistency groups) at RPO intervals; when it returns, entities replicate back, and every create/update syncs continuously.

![[10_getting-started-with-leap-v1.png]]

The figure is the simplest 1:1 case; one primary can also replicate to **two on-prem clusters in one location**, **two on-prem sites in different locations**, **one on-prem site plus Nutanix Cloud Services**, or **NCS only**. Two variants: **Nutanix DR** (between Nutanix clusters, same or different sites) and **Nutanix DRaaS** — the same policies and plans extended to Nutanix Cloud AZs.

## 9.4 The vocabulary of Nutanix DR

The exam's matching questions use these definitions almost verbatim:

| Term | Definition |
|---|---|
| **Availability Zone** | isolated locations, on-prem or cloud — independent datacenters on low-latency links; separate power/networking/connectivity per zone, so two zones rarely fail together |
| **Network Mapping** | a mapping between two virtual networks in paired sites; all VMs of the source network recover in the mapped network on failover/failback |
| **Primary AZ** | the AZ initially hosting the entities (guest VMs, volume groups, consistency groups) to protect |
| **Recovery AZ** | where entities recover when a planned or unplanned event causes primary downtime; **at most two** per entity |
| **Recoverable Entity** | a guest VM recoverable from a recovery point |
| **Recovery Plan** | the policy orchestrating recovery of protected entities at the recovery AZ |
| **Recovery Virtual Network** | the network VMs migrate **to** during failover/failback |
| **Source Virtual Network** | the network VMs migrate **from** |

## 9.5 Requirements, limits, and recommendations

Before enabling DR, meet the general and specific **requirements** (replication, license, hypervisor, hardware/software, user, **firewall ports**, networking) and the **limitations** (volume/consistency groups, RPO, VMs, virtual networks, Nutanix-to-vSphere mapping, failover) — both in the DR Guide. The recommendations are exam material:

> [!important] DR recommendations
> - **Create all entities** (policies, recovery plans, categories) at the **primary AZ**; upgrade **PC before PE**.
> - Never mix Sync-protected VMs into one recovery plan with Async/NearSync VMs — **the recovery fails** (Async + NearSync together is fine).
> - **Disable Synchronous replication before unpairing AZs** — unpairing mid-sync leaves the cluster **unstable**.
> - **Migrating PDs to policies**: keep the PD snapshots until the **first recovery point exists on PC**.
> - **Same-AZ DR**: a single PC going inactive means no failover — install it in a **different AZ (fault domain)**.
> - **Virtual networks**: map them **while creating the recovery plan**; no **overlapping subnets** or duplicate names.
> - **Containers**: same **name** on both clusters — recovery points go to the same-name container, else a **random** one.

SLAs: DR runs same-hypervisor or as **cross-hypervisor DR (CHDR)** — AHV↔ESXi both directions — replicating to a **max of two different Nutanix clusters** with Async (**≥ 1 h**), NearSync (**1–15 min**) or Sync (**0 RPO**) schedules; a Sync-protected VM targets **only one AHV cluster, in a different on-prem AZ**.

## 9.6 Protection policies: automating the snapshots

Automation needs two components: a **protection policy** (automates creation and replication of snapshots) and a **recovery plan** (the information required to start an application). Step zero is connectivity between sites, including cloud — Internet, site-to-site VPN or MPLS, direct connect or multimode fiber.

![[10_automating-recovery.png]]

A policy sets the **RPO, retention and entities** to protect, plus an optional remote location. **Categories** attach VMs — PC ships built-ins for common apps (**MS Exchange, Oracle**); create your own (application, location); VMs can join before or after the policy exists. Policies sync to paired AZs on create/update/delete, so **after a failover replication automatically reverses**; a policy created *at* the recovery AZ syncs back. A policy contains: **primary location**; **recovery location and target cluster** (or **automatic** — the system chooses); **RPO** (AOS 5.10+: **min 1 h**); **schedules**; **retention** — **linear** (keep a number of snapshots) or **roll-up** (advanced); the **application-consistent snapshot** option; **VM categories**.

> [!warning] Policy requirements
> A VM belongs to a PD **or** a policy — **not both**. Without **AHV IPAM**, retaining IPs requires **NGT**. Max **two policies per VM**; only **one** of them NearSync or DRaaS-targeted.

> [!tip] Policy best practices
> Apply via **categories**; for never-replicated VMs **create same-name containers on both sides** (a VM from a PD keeps its container). NearSync policies: **< 200 VMs**.

Per schedule: **Async** (1 h–<6 h, 6 h–<24 h, ≥ 23 h) allows **two recovery AZs, a unique schedule each**, syncing continuously and bidirectionally; reversed cloud→on-prem protection allows only **one** async schedule. **NearSync** (1–15 min): **one recovery AZ**; at creation specify **only VM categories** — individual VMs are added afterwards from the **VMs** page. **Sync**: all writes replicate synchronously to **one recovery AZ**; for raw nodes (HDD+SSD) up to **120 TB**, also **crash-consistent recovery points every 6 hours** (the first immediate); categories-only at creation.

> [!info] Version notes
> **AOS 5.17**: NearSync/Sync between two on-prem AHV/ESXi clusters on one PC, or on-prem AHV + Nutanix Cloud Services; Sync also between two on-prem **AHV clusters in the same AZ**. **AOS 5.19**: one policy replicates to **one or more recovery AZs** — at most two AHV/ESXi clusters.

Individual VMs (no category): **Infrastructure → Entities > Compute & Storage → VMs** → select → **Actions → Protect** → choose policy → **Protect**; unprotect via **Actions → Unprotect**.

## 9.7 Recovery plans: the runbook

The **recovery plan** orchestrates restoring protected VMs at the backup location — all at once, or in sequence with configurable **inter-stage delays**. It holds three things: the **boot order / power-on sequence** — up to **25 stages**, each a VM or category-based set (how multitier apps and infrastructure services come up in order); **IP address management** (new IP during failover/failback); and **network mappings** for failover/failback *and* test failover/failback.

IP handling: if IP schemas differ between datacenters, the runbook **re-IPs VMs automatically** — the only requirement is **NGT**. **Offset-based IP mapping** tracks the **last octet**: same subnets keep the IP; a new subnet keeps the **last four digits**, shown *before* the failover so DNS and similar changes can be pre-staged.

> [!example] Offset-based IP mapping
> SQL server `192.168.0.100` fails over to subnet `192.168.1.0/24` → comes up `192.168.1.100` — predictable, so DNS/firewall updates can be staged ahead of time.

Plans **sync bidirectionally** — the same plan fails over and fails back. With NGT they run **custom embedded scripts** post-failover (wallpaper, management-software updates). DRaaS plans can **create required networks during failover and assign public-facing IPs**. Validate and test first: DRaaS has a **built-in isolated test network**; on-prem, create a **nonroutable network** for the same segmentation — tests run beside production untouched.

> [!info] Version notes
> **AOS 5.17**: test and planned failover of **Sync-protected** VMs; Sync of **UEFI secure boot** VMs; **in-guest script execution via NGT**; recovery onto ESXi **even with conflicting files**; **static IP retention** after failover. **AOS 5.19**: **live migration** of Sync-protected VMs — zero downtime during planned failover.

> [!warning] Prerequisite
> **Protection policies with replication schedules must exist** before you create a recovery plan. Once tested, failover and failback of the entire infrastructure are **one click**.

## 9.8 Enabling DR and pairing availability zones

**Enable DR on both the primary and recovery sites** — without it, policies and plans still synchronize but **failover/failback cannot run**. Path: **Infrastructure → Entities > Prism Central Settings → Enable Disaster Recovery**; the **Enablement** tab runs automated prechecks, **How to Setup** shows instructions only, then **Enablement → Enable**.

Pair zones managed by **different Prism Centrals** before entities (policies, plans, recovery points) replicate between them; same site + single PC means **no pairing needed**. Path: **Entities > Administration → Availability Zones → Connect to Availability Zone** → **DRaaS Domain** (Nutanix Cloud ↔ on-prem) or **Physical Location** (on-prem↔on-prem, on-prem↔NC2, NC2↔NC2) → the remote PC's **IP, username, password** → **Connect**; success adds the new AZ to the dashboard, failure asks you to correct and re-enter.

## 9.9 Four networks per recovery plan

Failover needs networks to land on: production networks at both AZs, plus test networks for testing in both directions. Every recovery plan isolates production and test workflows with **four virtual networks** — **two production** (primary ↔ recovery production VN; production failover/failback confined there) and **two test** (each AZ's production network mapped to a **test VN in the recovery AZ**).

![[10_configuring-dr-virtual-networks.png]]

On-prem VNs are subnets bound to one **VLAN** — **create the production and test networks manually before your first recovery plan**. In Nutanix Cloud, networks live in VPCs — production in a VPC named **Production**, test in one named **Test**; uncreated networks are **dynamically created during failover** and **cleaned up after failback**. You can't add VPCs, but you can update them (DNS, DHCP) and secure them with policies. For DRaaS, stand up a **secure VPN between on-prem and Nutanix Cloud Services before data replication begins** — it links the on-prem PC to the Production VPC, and post-failover traffic between on-prem and the failed-over resources rides its **IPSec tunnel**.

## 9.10 Failover and failback: test, planned, unplanned

Both planned and unplanned failovers migrate protected VMs to the recovery AZ, starting in the cluster **named in the recovery plan**:

| Operation | When | What happens | The catch |
|---|---|---|---|
| **Test failover** | validate the configuration | VMs recover in the **test network** at the recovery AZ (a manually created subnet in the Test VPC in Nutanix Cloud) | needs recovery points **already at the recovery AZ**; primary VMs unaffected |
| **Planned failover** | foreseeable disruption — **maintenance, expansion** | plan **creates a recovery point → replicates it → starts the VM** at the recovery AZ | VMs must be at the primary beforehand; the migration point is **retained indefinitely**; VMs **no longer run at the primary** |
| **Unplanned failover** | disaster — **natural disasters, network failures** | VMs recover from the **most recent recovery point** (an earlier date/time is selectable) | data loss expected: at most the **least RPO** in the policy, or data since the **last manual recovery point** |

## 9.11 Ransomware: DR as the last line of defense

Chapter 08 met ransomware as the reason BC planning matters; this is the playbook. Ransomware (ransom + malware) hits on average **one in four U.S. companies**, a global attack every **11 seconds**, and evades malware detection via obfuscation — **dead-code insertion, encryption, runtime decoding**. No single control stops it: layer Nutanix built-ins with existing controls in **defense in depth** — prevent, detect, recover.

**Prevent**: hygiene (strong passwords/passphrases, employee training, segmentation, endpoint protection, RBAC, patching via **LCM**, CVE scanning) plus backup hardening — **local credentials, not AD integration**, so AD attacks can't reach data protection. Nutanix: hardened **AOS/Prism** (auditing, RBAC, IAM, MFA); **AHV + Flow microsegmentation** limiting spread; **Mine** with **immutable WORM** storage — locked copies **not even admin can delete**; **read-only immutable snapshots** for low-RTO restores; **Objects** WORM buckets. Keep backups healthy: schedules, policy reviews, **periodic restore tests**, keep known-infected datasets.

**Detect**: anomalies (failed authentications, traffic spikes, mass file updates), **layer-7 IDS/IPS**, **SIEM** with real-time analysis, honeypots, anomaly detection on resource/storage activity, periodic **restore + AV scan in a secure environment**, log scanning. Nutanix: **Flow service insertion/chaining** for virtual IDS/IPS; **Files Analytics + X-Play** — share-activity analytics triggering codeless security automation; **SIEM runs well on Nutanix** — hot data on HCI storage, cold on Objects.

**Recover**: plan ransomware in BCDR, not just natural disasters. Best case: a **clean snapshot from just before infection**; else the last backup cycle, verified uncorrupted. Match plans to recovery objectives, replicate to one or more locations, follow the **3-2-1 rule** — **three** copies, **two** media, **one** offsite — automate and test frequently. Nutanix: AOS native snapshots + replication + **runbook automation**; once the security team identifies the **ingress point**, policies leave a **safe point** to recover from; **DRaaS seeds the recovery site immediately** once policy + plan exist; **Mine** speeds restores.

## 9.12 Troubleshooting policies and recovery plans

Two failure families: policy application failures, and recovery-plan health via NCC.

**Policy processing failures** — applying a policy fails with an alert when the VM is **already protected by a PD on Prism Element**, has a **volume group attached**, is **not capable of backup and recovery (CBR)**, was **created via Prism Self Service and assigned to a project**, or its source/target cluster **doesn't support replication to the same AZ**. Fixes: verify in the PE UI or `ncli`; **unprotect on the PE cluster and retry**; or **delete the legacy PD**. A VM with a VG attached simply **cannot be protected** (KB 8472).

> [!example] VG protected by both NDR and a third party
> The **third-party** snapshot fails: the **`apols`** (VG snapshot) and **`castor`** (VG update) tasks error out, and the cerebro master log shows `kUnsupportedProtectionDomainAction — Protection domain 'pd_…' is entity centric`. Fix: protect the VG with **one or the other, not both** (KB 15877; compatibility work ongoing).

**Recovery-plan NCC health checks** — run from the Prism Central paired with an AZ:

| NCC check | Catches | KB |
|---|---|---|
| `recovery_plan_entities_protection_check` | ≥ 1 entity in a plan is protected by a policy | 5795 |
| `recovery_plan_entity_limit_check` | plan entity count **exceeds the max limit** — **critical** alert | 5717 |
| `recovery_plan_ip_mapping_conflict_check` | **mappings conflict between two plans** — a VM with the same IP from different plans fails its mapping and **comes up without the specified IP** | 7866 |
| `recovery_plan_modified_network_check` | **network names modified** — sync can fail at plan creation; VMs recover **without vNIC** | 11044 |
| `recovery_plan_last_test_status_check` | last test failover **> 3 months ago** — **INFO** alert | 5793 |
| `same_category_in_multiple_recovery_plans_check` | **same VM category in multiple plans** — execution **fails**; only one plan recovers the category | 5669 |

> [!tip] Test your failovers on a schedule
> Run a **test failover at least once every 3 months** so configuration-change errors surface in a test, not a real disaster — the cadence `recovery_plan_last_test_status_check` enforces.

**Stalled failover/validation**: check **cluster health and accessibility** (run the cluster health check, investigate findings) and **connectivity between all components** — PC VMs and cluster VMs must communicate; unresolved, contact Nutanix Support (KB 7403).

## Key takeaways

- **Replication tiers**: Async ≥ 1 h; NearSync 1–15 min (LWS on SSDs, hourly checkpoints kept 6 h); Sync 0 RPO < 5 ms. Metro = stretched cluster, container level, zero loss, load balancing; NearSync per-VM.
- **PDs**: unique names; SRM/Metro cap **3,200 files**; ≤ **10 VMs** per PD with LWS; NearSync PD = one schedule; CGs < 10 VMs, app-consistent CG = 1 VM, VDI VMs in own CGs. Remote sites: **VIP** (CVM = SPOF), no NAT, same subnet.
- **Nutanix DR**: **enable on both sites**; max **two recovery AZs**; CHDR both ways; Sync → one AHV cluster, different AZ; never mix Sync with Async/NearSync in one recovery plan.
- **Policies**: RPO ≥ 1 h; linear/roll-up retention; PD *or* policy; max two per VM (one NearSync/DRaaS); NearSync < **200 VMs**; NGT for re-IP; same-name containers.
- **Recovery plans**: ≤ **25 stages**; offset IP mapping keeps the **last octet**; sync bidirectionally; policies must exist first; failover/failback is then one click.
- **Four networks** per plan (2 prod + 2 test); on-prem networks before the first plan; Nutanix Cloud VPCs **Production/Test**; **VPN before replication**.
- **Failovers**: test = isolated; planned = create → replicate → start, point kept **indefinitely**; unplanned = most recent point, max loss = **least RPO**.
- **Ransomware**: local (not AD) backup credentials, WORM/immutable snapshots, Mine; IDS/IPS + SIEM + Files Analytics/X-Play; clean pre-infection snapshot, **3-2-1 rule**.
- **Troubleshooting**: policy failures (PD conflict, VG attached, non-CBR, Self-Service VMs); double-protected VGs fail third-party snapshots; six `recovery_plan_*` NCC checks; **test failover every 3 months**.

## Test yourself (course knowledge checks)

1. **Refer to the exhibit. How many VMs are protected by this protection domain, how often will the snapshots be generated, and how many snapshots will be retained?**
   - ☐ 3 VMs are protected, snapshots will be generated every 6 days, and 1 snapshot will be retained.
   - ☐ 4 VMs are protected, snapshots will be generated every 5 days, and 2 snapshots will be retained.
   - ✅ 3 VMs are protected, snapshots will be generated every 6 days, and 2 snapshots will be retained.
   - ☐ 2 VMs are protected, snapshots will be generated every 6 days, and 1 snapshot will be retained.

   *The exhibit shows 3 protected entities, a frequency of every 6 days, and a retention of 2 snapshots.*

2. **Match the Disaster Recovery terms with their Descriptions.**
   - ✅ Availability Zone (AZs)
   - ☐ Recovery Plan
   - ☐ Recovery Virtual Network
   - ☐ Source Virtual Network

   *The AZ is the isolated location set — on-prem or cloud, independent datacenters on low-latency links, physically separate power/networking. The rest: the **recovery plan** orchestrates recovery; the **recovery virtual network** is what VMs migrate *to*; the **source virtual network** is what they migrate *from*.*

3. **Before you can perform DR to Nutanix clusters at two different on-prem availability zones (AZs), you must first enable Disaster Recovery on which site?**
   - ✅ Both Primary and Recovery sites
   - ☐ Only Primary site
   - ☐ Only Recovery site
   - ☐ On the primary, recovery, and witness site.

   *DR must be enabled on both sites — policies and plans still synchronize without it, but failover and failback cannot run.*

4. **What does a protection policy do?**
   - ☐ Protects guest VMs and orchestrates DR to other Nutanix clusters when service disruption occurs at the primary availability zone.
   - ☐ Orchestrates the failover of protected guest VMs to a recovery availability zone.
   - ✅ Automates the creation and replication of snapshots.
   - ☐ Performs a planned or an unplanned failover at the primary availability zone.

   *The policy's whole job is snapshot automation. Orchestrating failover is the **recovery plan**; the other options describe Nutanix DR as a whole, or an operation you perform.*

5. **Match the recovery plan stages to the activity that occurs during a planned failover.**
   - ✅ Stage 1
   - ✅ Stage 2
   - ✅ Stage 3

   *Planned-failover order: **Stage 1** creates a recovery point of the protected VM, **Stage 2** replicates it to the recovery AZ, **Stage 3** starts the VM there. The point is retained indefinitely; the VMs no longer run at the primary.*

6. **In order to isolate production and test workflows, how many virtual networks does a recovery plan in Nutanix Disaster Recovery use?**
   - ☐ Three (Two production virtual networks and one test virtual network)
   - ✅ Four (Two production virtual networks and two test virtual networks)
   - ☐ Two (One production virtual network and one test virtual network)
   - ☐ Five (Three production virtual networks and two test virtual networks)

   *Four: the primary's production network maps to the recovery AZ's production network (production failover/failback), and each AZ's production network maps to a test network in the recovery AZ (test failover/failback).*

---

That's the course. All that remains is the **ungraded final assignment** — a completion quiz with no passing score, simply checking that you absorbed the nine chapters — and then the real finish line: the **NCM-MCI 6.10 certification**, where this chapter's DR mechanics (AZ pairing, protection policies, recovery plans, failover vs failback) rank among the highest-yield topics. The index at [[Nutanix/AAPM/AAPM|Nutanix AAPM]] links every chapter for a refresher — good luck on the exam.
