---
tags: [nutanix, learning, microsegmentation, network-security, security-policy, categories]
created: 2026-11-18
updated: 2026-11-24
source:
  - Nutanix University — AAPM 6.10, Module 7 "Microsegmentation with Flow Network Security"
  - https://portal.nutanix.com/docs/Nutanix-Flow-Network-Security-Guide-Flow-Controller-vfc_7_6:fns-policy-types-in-microseg-r.html
---

# Chapter 06 — Microsegmentation with Flow Network Security

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/05_Cluster_Security|05 — Cluster Security]] · Next: [[Nutanix/AAPM/07_VM_Performance|07 — VM Performance]]

**In this chapter** we turn from hardening the platform (chapter 05) to governing the traffic that rides on it. [[Nutanix/ECA/07_Security|ECA 07 — Security]] introduced Flow policies as an admin-level task; here we design the full microsegmentation: why the perimeter firewall model collapses inside a datacenter, the allowlist/category policy language that makes per-VM enforcement scale, and the hands-on build — enable the feature, design the category taxonomy, then create application, isolation and quarantine policies. Three exam magnets get callouts: the **policy-type priority order**, the **`br.microseg` enforcement point**, and the fact that **microsegmentation ships disabled**.

---

## 6.1 Why microsegmentation — the perimeter has failed

The network is the foundation of the connected enterprise, and it keeps getting harder to see: distributed services and rapid SaaS/cloud growth multiply application complexity, and the need to *visualize, analyze and govern* network communications becomes critical.

Segmentation and firewalls are **perimeter defenses**: effective at a high level, but with little ability to restrict or police traffic *between* applications or VMs. Once an attacker gets past the perimeter, those safeguards are ineffective — the attacker sets up a base of operations inside the datacenter and hunts other high-value targets. The historical fix was ever-smaller perimeters (more VLANs, more hardware firewalls), but that means more security devices and complex configurations — better security at a cost that would prohibit most organizations.

**Microsegmentation** reduces the security perimeter down to **individual VMs** and introduces a **zero trust** policy that allows only required traffic between applications and users.

![[07_why-flow-microsegmentation.jpg]]
*The need for Flow Network Security — perimeter policing vs. per-VM enforcement.*

## 6.2 What Flow Network Security is

With the *why* in place, the *what* is a definition worth memorizing — the module's first knowledge check quotes it verbatim. **Flow Network Security (FNS)** is an **application-centric microsegmentation solution** providing protection of **east-west traffic** (VM-to-VM, inside the datacenter) based on **stateful, distributed firewall policies**. Fully integrated into **AHV**, it lets administrators write fine-grained rules about traffic sources, destinations, or microsegmentation itself — and the same policies make the traffic **visible**, so you can watch flows within and between application VMs. That granularity makes FNS a working layer of **defense-in-depth**. [[Nutanix/ECA/07_Security|ECA 07 — Security]] had you apply a policy as a task; this chapter is the design view underneath: the policy language, the enforcement machinery, and the taxonomy that decides whether it scales.

## 6.3 FNS Next-Gen — the 5.0.0 generation

Version hygiene before we design anything: FNS release **5.0.0** is the latest release of the product generation and deploys as **current-gen** or **next-gen**. Next-gen supports **network-controller-managed VLAN and VPC environments**, has a **different UI** from current-gen, and brings an **enhanced policy model**, **advanced policy operations**, and enterprise readiness: **v4 APIs**, **RBAC**, improved **scalability and resiliency**.

> [!important] FNS Next-Gen requirements (memorize)
> - The **Network Controller must be enabled**.
> - The default subnet type is **VLAN Basic** — ensure **Network-Controller-managed VLANs (no 'Basic' tag) and VPCs** are created.

Everything from here on assumes that next-gen foundation is in place.

## 6.4 The security policy model — application-centric and allowlist-based

The policy language is where FNS departs from firewall tradition: an **application-centric** language instead of the traditional **network-centric** one. You configure a policy on the VMs of the application you want to protect, then name the entities or networks — inbound and outbound — it may communicate with. Policies are expressed in **categories and subnets**, refined with **protocols and ports**, and you choose to **block all traffic the policy doesn't allow** or merely **monitor all traffic**, allowed and not.

### Application-centricity

Entities are identified by **the categories they belong to** — never by IP address, VLAN, or other network attributes — so a VM's traffic stays monitored **even if it migrates to another network or changes its IP address**. The defaults are inherently application-centric: for application policies the **default and recommended inbound option is Allowed List**; outbound defaults to allowing all destinations (a destination **Allowed List** is optional). **Forensic quarantine** defaults to **Allowed List in both directions** (changeable to Allow all); **strict quarantine** allows **no traffic in either direction**.

> [!warning] Two grammar traps
> - **VMs within a category can always talk to each other** — in a tiered app, no matter how you write the tier-to-tier rules, VMs inside a given tier communicate freely.
> - **You cannot write a block-list.** Any category or subnet not in the allowed list is blocked implicitly — the blocked set is far larger and grows far faster than the allowed set, which is exactly why the allowlist form keeps policies small, tight, and easy to modify, monitor and control.

### Enforcement modes

All policies — application, isolation, quarantine, VDI — run in one of three modes:

- **Save Mode** — saves the policy in **draft state without applying it**.
- **Apply (Enforce)** — blocks all traffic not allowed by the policy.
- **Apply (Monitor)** — allows all traffic, *including* what the policy would deny, so you can visualize both allowed and disallowed flows and fine-tune before enforcing.

You can switch between modes **as many times as you want**; the standard workflow is Monitor first, watch the would-be violations, then flip to Enforce.

### Automated enforcement

Policies use **categories** to identify their VMs, so enforcement is automatic regardless of how many VMs exist or their network attributes — and it doesn't need a live PC connection: Prism Central↔cluster connectivity is required **only when creating and modifying policies, or changing a policy's mode of operation**. A cluster that temporarily loses connectivity with its registered Prism Central keeps enforcing its applied policies; new policies and changes land when connectivity is restored.

## 6.5 The security policy types

The model tells you how policies *speak*; the types tell you what each is *for*. The framework inspects traffic that **originates and terminates within the datacenter** — eliminating the need for additional firewalls there. It is **workload-centric rather than network-centric**: traffic to and from VMs is scrutinized no matter how their network configurations change or where they reside, so the **virtualization team can implement these policies without relying on the network security team**. Policies attach to **categories** (logical VM groupings), not to VMs — however many VMs start up in a category, their traffic is secured **without administrative intervention, at any scale**. Prism Central provides the visualization-based configuration and monitoring, and can **forward Flow logs to an external syslog server**.

Current-generation Flow Network Security has **four policy types** — Application, Isolation, Quarantine and VDI. **Next-Gen adds Shared Services** as a fifth type for common infrastructure targets. The table is the module's spine; each type gets a subsection:

| Policy type | What it defines | Default behavior |
|---|---|---|
| **Application** | Allowed traffic to, from and between the tiers of one application — **ring fencing** | Inbound **Allowed List** (default *and recommended*); outbound allows all destinations unless you set a destination Allowed List |
| **Isolation** | Two category-defined groups that must not communicate | Blocks only group↔group; traffic to **undefined groups** and **within** each group still flows |
| **Quarantine** | A single VM cut off from the network | **Strict** denies all traffic; **Forensic** allows a defined set of sources/destinations for analysis |
| **VDI** | Identity-based security for VDI VMs | Category from the logged-in user's **AD group**; needs an AD domain + **service account**; lowest precedence |
| **Shared Services** *(Next-Gen)* | Common infrastructure targets (AD, DNS, backup) many apps must reach | Defined once, referenced by application policies instead of repeated in each |

### Application Security Policy — ring fencing

Identifies inbound and outbound network traffic for a single- or multitiered application, and controls traffic **between** its tiers. Securing an app by specifying allowed traffic between sources and destinations is called **application ring fencing**.

> [!example] The module's ring-fencing example
> Allow only VMs in `department: engineering` and `department: customer support` (the **allowed sources**) to reach an issue-tracking tool in `AppType: IssueTracker` (the **secured application**) — and let the tool send traffic *only* to the CRM in `AppType: CRM`. The secured app can be tiered with the built-in **AppTier** category — web, application and database tiers — with tier-to-tier rules between them.

### Isolation Environment Policy

Prevents **two defined groups** from communicating — for a limited number of groups requiring **absolute isolation**; the classic use case is environment separation: `Environment: HR` apps walled off from `Environment: Finance`. Watch the boundary: isolation still **allows traffic to undefined groups and traffic within a group** — to restrict those, use **application policies** instead.

### Quarantine Policy

By default, isolates a VM **from all other network devices** — the response when a VM is infected or compromised, optionally subjecting it to forensics. The **Default** category denies all traffic; a **Forensic** category allows the quarantined VM access to and from a defined set of destinations and sources that assist analysis. You **cannot modify the Default and Forensic categories** — FNS assigns them when you select the **quarantine action** for a VM.

### VDI Policy

Secures VDI environments with **identity-based categorization**: the VDI VM's category derives from the **Active Directory group membership of the logged-in user**. Configuration adds an AD domain for the **ID firewall (ID Based Security)** plus a **service account** for that domain.

### Shared Services (Next-Gen)

> [!info] The Next-Gen addition
> **Shared Services** is the Next-Gen addition to the four current-generation types: common infrastructure VMs — Active Directory, DNS, backup, NTP — that many applications must reach, defined once and referenced by application policies instead of being repeated in each.

### Prioritizing policies

> [!important] Policy-type priority order (memorize)
> Prism Central provides **no way to prioritize policies of a single type** — you cannot make one security policy outrank another. Priorities exist only **between** types: **Quarantine (highest) → Isolation → Application**; the **VDI policy takes last precedence** — a VM protected by an application security policy cannot simultaneously be protected by the VDI policy.

## 6.6 Service chaining — steering flows through NFVs

Application policies decide *what* is allowed; service chaining decides *where allowed traffic goes for inspection*. Each defined flow in an application policy can be directed through a **service chain** when a chain exists. A **service chain** defines a set of **network function VMs (NFVs)** for advanced traffic processing — for example, directing network traffic on a specific port to a VM for **antivirus scanning, deep packet inspection, or packet capture** — and multiple NFVs combine in a chain to apply multiple functions to guest VM traffic.

![[07_service-chaining.png]]
*Directing an application policy's defined flow through a service chain.*

## 6.7 Flow policy constructs — how enforcement actually works

Everything so far is design language; this is the machinery. FNS is configured through **Prism Central**, which defines the policies and categories for **many connected AHV clusters in one place**; each AHV host implements the rules using **OVS and OpenFlow** for distributed enforcement. Four constructs make that work.

**Categories** are simple **text key–value pairs** defining the groups of VMs policies are applied to. Typical keys: environment, application type, application tier — but any key/value that helps identify a VM works, and **AppType and AppTier are required** for application security policies. A production database VM might carry `AppTier: Database`, `AppType: Billing`, `Environment: Production`.

> [!info] Categories are not Flow-only
> The same categories are also used by **protection policies** — design once, reuse everywhere.

**Security policies** are defined rules determining what is allowed between a **source** and a **destination**. A rule inside an application policy covers **all the inbound and outbound traffic for a specific application tier**, and a single rule can include **multiple sources and multiple destinations**.

**Policy state** determines what action is taken when a rule is matched: **Enforce** allows only the defined flows and drops all others; **Monitor** allows all flows but highlights, on the policy visualization page, any packet that *would have* violated the policy.

> [!important] Where the packet gets judged (memorize)
> FNS policies are applied to a packet **once it leaves the UVM (user VM) and before it gets to any other VM** — inside the **microsegmentation bridge (`br.microseg`)** on the AHV host.

Policies are **built** on categories but **rule enforcement happens on the detected VM IP address**: FNS evaluates the categories and policies assigned to all VMs and programs the right rules into `br.microseg` on the host(s) where protected VMs run. The IP has to be *detected* first:

> [!tip] How the VM's IP becomes known
> - **Nutanix AHV IPAM**: the IP is known as soon as the NIC is provisioned; rules are programmed when the VM is **powered on**.
> - **Static IPs or external DHCP**: the **Acropolis process intercepts DHCP and ARP messages** to detect the IP — rules are enforced as soon as the IP is known.

## 6.8 Enabling microsegmentation — the feature ships disabled

None of the above is configurable until you flip one switch: **microsegmentation is disabled by default** in Prism Central. The enablement flow has four steps:

1. Open the **Microsegmentation** page from **Entities > Prism Central Settings**, or the **Settings (gear) icon** in the **Infrastructure** application.
2. The page shows the **Flow product offering and Flow license details**: without a license you get a **free 60-day trial**, after which a license is required to continue. It also lists additional requirements — the course scenario shows **2 GB of additional memory** being added to Prism Central.
3. The **Cluster Capability** section lists the compatible clusters (course scenario: `Cdev6`).
4. Tick **Enable Microsegmentation** and click **Save**; the confirmation page's **Security Policies** link takes you straight to policy creation.

> [!important] Enablement numbers (memorize)
> - Microsegmentation is **disabled by default**.
> - **60-day free trial**; license required after it expires.
> - **2 GB** of additional memory when enabled (course scenario).

> [!warning] Disabling is destructive
> **Disable Microsegmentation** turns the feature off **and removes all active security policies** — not a troubleshooting lever.

## 6.9 Categories — the building blocks of every policy

Policies speak in categories, so the taxonomy you design *is* the security model. When you create a category you can assign it **multiple values**, and the administrator selects from that list when adding it to an entity — an **Environment** key might carry Production, Development, Staging and Test, leaving a VM with the pair `Environment: Production`. Categories are extremely flexible, but they are **the building blocks of security policies**: think carefully about which VM groups you want to treat alike — isolating production from development, or a perimeter network with special access from the Internet. Prism Central ships **system categories** with special meaning in FNS; start from those and extend rather than inventing.

![[07_app-type-app-tier-categories.png]]
*AppType and AppTier — the system categories application policies are built on.*

**AppType** defines a group of VMs that belong to the **same application** — `AppType: Exchange` names every Exchange entity. Nutanix recommends creating new values inside AppType to match the apps running in your AHV environment: application policies use AppType values to manage traffic **to and from** the application, so define your apps with appropriate values (**AppType → Update** adds custom names). In next-gen, an application policy can secure an application with **any default or custom category** — not just AppType — and because a single policy can have **multiple secured entities**, one policy can protect multiple categories at once.

**AppTier** defines entities that serve the **same function** in an application — `AppTier: Exchange_Mbox` and `AppTier: Exchange_Edge` are two tiers of Exchange, each serving a different function. Application policies use AppTier values to secure communication **to, from, and between** tiers; create custom tiers under **Administration > Categories**, then select **AppTier**. Next-gen expresses the same intent as **rules between secured entities** instead of application tiers.

**Quarantine** categories exist only for the quarantine action: the standard category **denies all traffic** to an isolated VM; the **Forensic** category allows access to and from a **policy-defined** set of destinations and sources that assist analysis. You **cannot modify the Default and Forensic quarantine categories, and you cannot manually assign them to a VM** — FNS applies them when you select the quarantine action.

## 6.10 Creating custom categories — designing the taxonomy

System categories get you started; custom categories are where design taste enters. Nutanix recommends **updating the existing system categories where possible**, expanding them with values that suit your needs — your applications under AppType, your tiers under AppTier. One constraint matters: in current-gen FNS, **AppType and AppTier are the only categories you can select as the target of a security policy**; next-gen removes the restriction — **any category can be a secured entity**. Create entirely new categories only as needed, keeping things **as simple as possible while still achieving the result** — the smallest logical number of categories keeps policy creation quick and easy.

> [!example] One category per site type vs. one per site — the module's Exchange branch trade-off
> | Approach | Categories created | Exchange policy entries | Trade-off |
> |---|---|---|---|
> | **One per site type** | a single `SiteType: Branch` on all branch VMs | **1** entry covers every branch | Simple, while every branch shares the same relationship to HQ |
> | **One per site** | `Site: Branch-001` … `Site: Branch-004` | **4** inbound rules | Per-site control, but each site↔HQ relationship must be defined — slow with many sites |

> [!tip] Best of both worlds
> **Combine the approaches**: give most branch VMs `SiteType: Branch`, and maintain `Site: Branch-00x` categories **only for the sites whose rules actually differ** from the pattern.

## 6.11 Applying categories to VMs

Categories only matter once they're attached to workloads. In Prism Central, open the **VMs dashboard** from **Entities > Compute & Storage** in the **Infrastructure** application, select the VMs, and pick **Manage Categories** from the **Actions** drop-down; on the **Manage VM Categories** page, search the **Set Categories** field, select the category to associate, and click **Save**.

A VM can carry **more than one category** — exactly what makes §6.10's combined design work: connectivity *between* branches can key off one attribute (`Site: Branch-001`) while connectivity *from branches to HQ* keys off another (`SiteType: Branch`). Use the granular `Site` category where relationships are genuinely complex, the broad `SiteType` where they're uniform — thinking through an application's relationships first is what produces useful categories.

## 6.12 Creating and applying the policies

The build order matters, and the course is explicit about it: **categories first, policies second** — before configuring an application security policy, create the categories you need and associate the VMs you want to protect with them. From Prism Central you then create policies to secure applications, isolate environments, or secure VDI environments.

**Application security policy** — names a **secured application** plus its **allowed sources and destinations**: the §6.5 ring fence. The guide documents both next-gen scopes: **Creating an Application Policy within a VPC scope** and **with a VLAN scope**.

**Isolation environment policy** — identifies **two groups of VMs by category** and blocks all communication between the groups (traffic to undefined groups and within each group still flows).

**Quarantine policy** — the one type you don't build: Prism Central **includes system-defined quarantine policies** in both tiers — **Forensic** (isolate an infected VM but let a specified set of forensic tools communicate with it) and **Strict** (completely isolate a VM that must not have any traffic) — one of each per network scope:

| Network scope | Forensic | Strict |
|---|---|---|
| **VLAN subnets** | Quarantine Forensic Policy – VLAN Subnets | Quarantine Strict Policy – VLAN Subnets |
| **VPC** | Quarantine Forensic Policy – VPC | Quarantine Strict Policy – VPC |

Before you begin, ensure the VMs are quarantined **either by the strict or the forensic policy** — that choice defines whether anything at all may talk to the VM during the investigation.

## Key takeaways

- **FNS** = application-centric **microsegmentation** protecting **east-west** traffic with **stateful, distributed firewall** policies; perimeters shrink to **individual VMs** under a **zero trust**, allow-only-required rule.
- **Next-Gen 5.0.0** deploys as current-gen or next-gen; needs the **Network Controller** and **managed VLANs (no 'Basic' tag) + VPCs**; adds **v4 APIs, RBAC**, better scalability/resiliency.
- The policy language is **allowlist-based and category-expressed** — **no block-lists possible**; app-policy inbound default = **Allowed List**; **VMs within a category always talk to each other**.
- **Modes**: Save (draft) / Apply **Enforce** (block) / Apply **Monitor** (allow-all + visualize violations); switch freely. PC↔cluster connectivity is needed **only to create/modify policies or change mode** — enforcement survives a PC outage.
- **Types & priority**: four current-generation types — Quarantine → Isolation → Application, **VDI last**; **Next-Gen adds Shared Services**; **no prioritization within a single type**.
- **Enforcement**: rules live in **`br.microseg`** on each AHV host (OVS/OpenFlow), applied **after the packet leaves the UVM, before it reaches any other VM**; **category-built, IP-enforced** — AHV IPAM programs rules at power-on; Acropolis **intercepts DHCP/ARP** for static/external-DHCP VMs.
- **Enablement**: **disabled by default**; **60-day trial**; **2 GB** memory uplift (course scenario); **disabling removes all active policies**.
- **Categories**: **AppType** (application), **AppTier** (function/tier), **Quarantine** (Default/Forensic — unmodifiable, auto-assigned); current-gen policy targets are limited to AppType/AppTier, **next-gen allows any category**; keep the count small — `SiteType: Branch` = 1 rule vs `Site: Branch-00x` = per-site rules.
- **Service chains** steer defined flows through **NFVs** (antivirus, deep packet inspection, packet capture); **quarantine policies are system-defined** — Forensic/Strict for both VLAN subnets and VPCs.

## Test yourself (course knowledge checks)

1. **What is Flow Network Security?**
   - ☐ A software-based firewall solution for business-critical apps and data that allows you to quickly and easily secure a networked environment without significant deployment and management overhead.
   - ☐ A logically isolated network that provides the complete IP address space for hosting user-configured VPNs.
   - ☐ A series of Nutanix Cloud Manager tools that you can use to deploy networking features like VPCs and VPNs to support flexible app-driven networking.
   - ✅ An application-centric microsegmentation solution that provides protection of east-west traffic to your Nutanix environments based on stateful, distributed firewall policies.

   *Why:* the module's definition verbatim — the other options miss the three defining properties: **application-centric**, **east-west**, **stateful/distributed**.

2. **Match the policy types with their descriptions.**
   - ✅ **Application Security Policy** — identifies inbound and outbound traffic for a single or multitiered application and controls traffic between its tiers (ring fencing).
   - ☐ **Isolation Environment Policy** — prevents two category-defined groups from communicating, while traffic to undefined groups and within each group is still allowed.
   - ☐ **Quarantine Policy** — isolates a VM from all other network devices; Strict denies everything, Forensic allows a defined set of analysis sources and destinations.

   *Why:* the matching pairs each type with its function from §6.5 — application = allow-listed traffic for an app; isolation = two groups blocked from each other; quarantine = one VM cut off from everything.

3. **Refer to the exhibit. Which security policy is pictured in the image?**
   - ☐ Application Security Policy
   - ☐ Isolation Environment Policy
   - ✅ Quarantine Policy
   - ☐ VDI Policy

   *Why:* the exhibit shows a single VM denied communication with all other network devices — quarantine's defining behavior (strict by default, forensic when analysis tools must still reach it).

4. **Which networking feature must be enabled before creating security policies?**
   - ☐ Flow Network Security
   - ☐ Flow Virtual Networking
   - ✅ Microsegmentation
   - ☐ Managed Network

   *Why:* microsegmentation **ships disabled** — enable it via **Entities > Prism Central Settings → Microsegmentation** (or the Infrastructure gear icon) before any policy can be created.

5. **How do Flow Network Security policies ensure simplicity and consistency in the way security measures are applied to VMs/workloads?**
   - ☐ Flow uses the Prism Central Backup and Restore feature to automatically create application-consistent snapshots of VMs, ensuring that VM data is secured in the event of a failure.
   - ✅ Flow uses categories to apply policies to groups of VMs, so consistent security configurations can easily be applied to multiple VMs.
   - ☐ Flow policies automatically segment VM networks, separating and isolating multiple VMs from each other when they are placed on the same cluster, ensuring data security.

   *Why:* policies attach to **categories** (logical groupings), not to individual VMs or networks — one policy covers every VM in the group, at any scale, without administrative intervention.

---

Next chapter: [[Nutanix/AAPM/07_VM_Performance|07 — VM Performance]], where we tune the workloads themselves.
