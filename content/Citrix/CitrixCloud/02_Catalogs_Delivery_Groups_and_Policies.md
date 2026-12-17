---
tags: [citrix, daas, machine-catalog, delivery-group, tags, policies, learning]
created: 2026-10-14
source:
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/machine-catalogs-manage
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/machine-catalogs-create
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/delivery-groups-create
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/application-groups-create
  - https://docs.citrix.com/en-us/citrix-daas/manage-deployment/tags
  - https://docs.citrix.com/en-us/citrix-daas/policies/policies-create
  - https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/technical-overview
---

# 02 — Catalogs, delivery groups & policies

> Up: [[CitrixCloud|Citrix Cloud index]]

Once the connectors are in place, everything else is *brokering objects*: how machines get created (catalog), how they are grouped for users and for what they publish (delivery/application groups), how launches are steered (tags), who is entitled (AD groups), and how the session is configured (policies).

```text
host connection ──► machine catalog ──► delivery group ──► applications / desktops
 (hypervisor)        (the machines)      (users + what)         (what users launch)
                              │                 ▲
                        tags ─┘                 └─ application groups (optional)
```

## The brokering objects

| Object | What it is |
|---|---|
| **Host connection** | The credentials and location to talk to a hypervisor/cloud. Required to create machines and to power-manage them. Must sit in the same zone as the catalogs that use it. |
| **Machine catalog** | A group of machines with the same OS type and the same VDA. Created from an image; machines are either **pooled/random** (shared) or **static/assigned** (dedicated). |
| **Delivery group** | Picks machines from one or more catalogs, defines **which users** may access them, and publishes the **applications and/or desktops** for those users. |
| **Application group** | An *optional* way to publish a collection of applications across one or more delivery groups to a subset of users — an alternative to duplicating the same app into many delivery groups. |
| **Tag** | A string applied to machines (and to some objects); a **tag restriction** on a desktop or application group limits launches to machines carrying the tag. |

## Machine catalogs and provisioning methods

The catalog's **provisioning method** decides who created the machines:

| Provisioning method | What it means | Who manages machine lifecycle |
|---|---|---|
| **MCS (Machine Creation Services)** | The service creates and updates VMs from a master/prepared image on a supported host; image update → roll out all machines | Citrix DaaS service (with your host) |
| **Citrix Provisioning (PVS)** | An **integrated** Citrix Provisioning server, registered so the service can see its **device collection**, is used to provision the catalog | The PVS server manages streaming; the catalog points at the device collection |
| **Manual** | Machines are created and managed **outside** the site; they are only *registered* into the catalog | You (or another tool) |
| *(other tools / ESD)* | Images created by third-party tooling | You |

Notes that matter in practice:

- **Publishing matching:** an application added "From Start menu" is discovered on a machine in the selected delivery groups, so the catalog's contents decide what *can* be published.
- **Power management:** a catalog can be **power managed** (the service can start/stop/restart machines) when a host connection is available, even if the machines were **not created by MCS**. A **Manual** catalog can therefore be *power managed* as long as it is associated with a host connection — the two settings are independent.
- The provisioning method is shown in Studio in the catalog's *Machine Count* column ("MCS machine", "Citrix Provisioning", or "Manual").

### Why a PVS-provisioned target can be registered as *Manual* (and still power-managed)

This is a question that comes up whenever PVS and Citrix Cloud meet, so it is worth stating plainly:

1. The catalog provisioning method **"Citrix Provisioning"** requires the **PVS server to be integrated/registered** with the Citrix DaaS site, so the service can enumerate the **device collection** and provision from it.
2. If the PVS server is **not registered with Citrix Cloud**, that integration does not exist. The service cannot use the PVS device collection, so the catalog cannot be of the "Citrix Provisioning" type.
3. The machines still physically exist (PVS is streaming their vDisk), so they are brought into the catalog as **Manual** — the site is told about machines it did not create.
4. Because the catalog can still be linked to a **host connection**, those same machines can be **power managed** by the service (start/stop at the hypervisor), even though provisioning is manual and streaming is done by PVS outside the site.

In short: *PVS provisions the boot image; Citrix DaaS only registers the machine and (optionally) powers it on/off.* "Manual + power-managed" is therefore a normal, supported outcome, not a misconfiguration — as long as power management is genuinely wanted and the host connection is correct.

> [!warning] Manual means "the site does not manage the machine lifecycle"
> A Manual catalog is not updated by the service (no image roll-out), and deleting/adding machines is a manual (or external-tool) task. Power management and registration work; image management does not. Keep that split in mind when planning updates.

## Delivery groups, applications and desktops

A delivery group wizard adapts to the machine type:

| Machine type | What a delivery group can publish |
|---|---|
| Multi-session OS | applications and desktops together (shared) |
| Single-session OS, **static/assigned** | **either** applications **or** desktops (not both) |
| Single-session OS, **pooled/random** | applications and desktops together |
| Remote PC Access | desktops (physical machines) |

- **Applications** can be added from the Start menu (discovered on catalog machines), by file path, or from a package; **desktops** are published per delivery group, with optional tag restrictions and per-user allow/block lists.
- The wizard also carries *Policy Set*, *Scopes*, *App Protection*, and (for customer StoreFront) *Local Host Cache* steps — these are configuration surfaces, not separate objects.
- A user's access is granted by adding **AD users/groups** to the delivery group (or, more commonly in large environments, to the `_LP`/`_UP` group chain that the delivery group references — see the assignment section below).

## Tags and tag restrictions

- Tags are strings applied to **machines**, applications, catalogs, delivery groups and application groups.
- A **tag restriction** ("restrict launches to machines with tag X") is set on a **desktop** or an **application group**, and extends the Controller's machine selection: the Controller picks a machine from the delivery group subject to access policy, user lists, zone preference, launch readiness **and** the tag.
- Use case: one delivery group of many hosts, partitioned by tag so that, for example, a licensing-sensitive application only launches on machines carrying a particular tag — without building a second delivery group.
- **Auto tags** can add/remove tags on objects by rule, replacing periodic scripts.

## Assignment of user access via AD groups

- Resources are surfaced to **security groups**, not individuals, so membership changes propagate automatically. Active Directory is the identity source; the connectors resolve it.
- Citrix **policy assignments** (filters) accept several identity types in the web console: **AD, Microsoft Entra ID, Okta, Google Cloud** for the "User or Group" filter (VDA version dependent — the docs list 2507 or later). Delivery-group access itself is normally granted through AD groups. Catalogs and VDA registration, in any case, still depend on the AD domain the connectors serve.
- The common enterprise pattern (and the one the environment note mirrors) is a two-level **universal group → domain-local group** chain: users join a *universal* group, the universal group is nested into a *domain-local* group, and the domain-local group is added to the delivery group. Users inherit access; the delivery group never lists individuals.

## Policies in DaaS

Citrix policies define how a session behaves (display, bandwidth, redirects, security, transport…). Two facts drive everything:

- **Policy settings are either *computer* settings or *user* settings.**
  - **Computer settings** apply to the machine and take effect when the virtual desktop starts (even with no user logged on); changes apply at VDA restart / next logon.
  - **User settings** apply when a user connects or reconnects and define the user experience.
- **Assignments (filters) decide *who* a policy applies to.** Assignment types include User or Group, Delivery Group, Delivery Group type, **Tag**, Client IP, Client name, **Client platform**, OU, Access Control (gateway/connection type), and Citrix SD-WAN.

Policy mechanics:

- A default **Unfiltered** policy applies site-wide (subject to the GPO scope).
- Policies that match a connection are **ranked by priority**; for each setting, the value from the highest-priority policy wins. A higher-priority policy that *disables* a setting overrides a lower-priority policy that enables it; settings that are not configured are ignored.
- Assignment **mode** can be **Allow** (default) or **Deny**; a Deny assignment takes precedence over an Allow on the same connection.
- Some settings are **parent/child** (e.g. *Overall session bandwidth limit* must be configured before its child bandwidth limits). Disabling the parent disables the children.

## The registry-key method for pushing settings to VDA machines

Citrix policy settings can be delivered in more than one way, and this is the bit that confuses administrators who come from an AD/GPO background:

- In a **Citrix DaaS** deployment, policies are configured in **web Studio** and delivered to VDAs by the service.
- In an **on-premises** deployment (and optionally in DaaS), the same settings can be configured through **AD Group Policy** using Citrix's ADMX/ADM templates, which is the *Citrix Group Policy* engine.
- Under both models the settings ultimately land on the VDA as **policy registry values** (typically under `HKLM\SOFTWARE\Policies\Citrix\...` for machine policy and the user hive for user policy). Where the on-premises/delivery model allows it, administrators therefore sometimes deploy a setting **directly as a registry value or GPO "registry preference"** rather than through the Citrix policy UI — the "registry-key method".

Why this is useful to understand:

- It explains how a **non-Citrix** GPO (a plain Computer Configuration registry preference) can configure something Citrix would otherwise manage — for example, pointing VDAs at an address list (the **FAS** address list is a documented example: the FAS ADMX template writes the VDA's list of FAS addresses, and it can equally be written as a registry preference).
- It also means a setting can be delivered by a mechanism whose **precedence** differs from the Citrix policy engine. A directly written registry value is not a Citrix "policy setting" and does not participate in Citrix policy priority/ranking — it is just a registry value the VDA reads.

> [!warning] Registry-key delivery bypasses policy ranking — and Citrix advises against mixing
> Citrix explicitly warns that configuring **both** AD Group Policy *and* Citrix policies can cause assignments and settings not to apply as expected (see CTX127461). If you use the registry-key method, be deliberate: prefer the Citrix policy engine for anything that is a real Citrix setting, and reserve direct registry values for genuinely non-policy configuration (addresses, service endpoints) that the product exposes as registry keys. Confirm the exact key path against the product documentation for the component in question — do not infer it.

## Mental model

```text
Want a new audience of users?      → new delivery group (machines + users + apps/desktops)
Want the same app on fewer hosts?  → tags + tag restriction, not a new delivery group
Want one thing configured for all? → a policy, filtered to the group/tag it applies to
Want a machine Citrix didn't make? → Manual catalog, optionally power-managed
```
