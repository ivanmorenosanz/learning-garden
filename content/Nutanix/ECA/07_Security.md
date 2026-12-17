---
tags: [nutanix, security, rbac, flow, encryption, kms, learning]
created: 2026-11-17
updated: 2026-11-24
source:
  - Nutanix University — ECA 6.10, Module 7 "Securing a Nutanix Cluster"
---

# Chapter 07 — Security

> Up: [[Nutanix/ECA/ECA|Nutanix ECA index]] · Prev: [[Nutanix/ECA/06_Data_Protection_and_DR|06 — Data Protection & DR]] · Next: [[Nutanix/ECA/08_Migration_with_Move|08 — Migration with Move]]

**In this chapter** we secure everything we've built. Security in Nutanix has a distinctive philosophy: it's **self-healing by design** — the platform continuously verifies its own security baseline and *automatically reverts* any deviation, without waiting for an administrator. We'll tour that philosophy (SecDL, STIG, SCMA), then get practical: who can log in (**authentication** — directories, SAML, smart cards), what they may do (**RBAC** with 37 built-in roles and custom roles), what happens to SSH access in **cluster lockdown**, how east-west traffic is policed by **Flow Network Security**, and finally how data at rest is encrypted (**DARE**) with its elegant DEK/KEK/MEK key hierarchy and the KMS conversation around it. The DARE key hierarchy is the deepest technical dive in this chapter — take it slowly, it's heavily represented in the exam.

---

## 7.1 The philosophy: security that heals itself

Three acronyms define Nutanix's approach, and they answer different questions:

- **SecDL (Security Development Lifecycle)** — security is baked into every step of product *development*. It's the "why you can trust the product" answer, not something you configure.
- **STIG (Security Technical Implementation Guide)** — the CVM complies with the **RHEL 7 STIG as published by DISA** — hardening rules for the boot loader, packages, filesystem, services, file ownership, authentication, kernel and logging. For reference frameworks, Nutanix points to **NIST 800-53** and **DISA STIG**.
- **SCMA (Security Configuration Management Automation)** — the self-healing part. Built on **SaltStack**, it **continually assesses** the OS/hypervisor security baseline, reports and logs deviations, and **reverts non-compliant components to baseline automatically** — no admin intervention. It can be scheduled **hourly, daily, weekly or monthly**, and it runs at the **lowest system priority inside the virtual storage controller**, so you can run it as often as policy demands with no performance impact.

> [!tip] Self-healing in one sentence
> STIG defines *what compliant looks like*; **SCMA notices and repairs deviations automatically**. "Without manual administrative intervention" is the exam phrase to recognize.

Security fixes arrive continuously as **Nutanix Security Advisories** (vulnerability descriptions + affected versions), and the **Security dashboard** (PC) rolls the posture up into widgets — requirements: **microservices infrastructure enabled, AOS ≥ 6.6, PC ≥ 2022.9**, AHV/ESXi compatible hypervisor, and the **Prism Admin** role to view it. Its four widgets: **Summary** (issue pie: hardening / STIG / vulnerabilities / local passwords), **STIG Policy** (baseline violations; note — **STIG checks run only on the node running primary Prism Element**), **Security Hardening** (control status + configuration), and **Vulnerabilities** (CVEs by **AOS version** plus recommended upgrade paths).

## 7.2 Authentication: proving who you are

Prism Central accepts three identity sources, all managed from the **Identity and Access Management (IAM)** page:

| Source | Fine print |
|---|---|
| **Active Directory / OpenLDAP** | AD needs name, domain, directory URL, search type, service account. OpenLDAP adds the plumbing: user/group object classes, search bases, username and group-member attributes |
| **SAML SSO** | Requires an identity provider — see the IAM twist below |
| **Local users** | Covered in 7.3 |

**The SAML twist**: PC's SAML support depends on the **IAM feature** (identity and access management with attribute-based access control, **disabled by default**). Without IAM enabled, your only SAML IDP option is **ADFS**. With IAM enabled, the club grows to **Azure ADFS, Okta, PingOne, Shibboleth and Keycloak**. IAM itself is modern plumbing: it runs on **Kubernetes** with separate pods for authentication, authorization and data, and its components talk **mutual TLS (mTLS)** with certificates provisioned by the microservices infrastructure.

Configuring a SAML IDP is a metadata exchange: on the PC side (**IAM page → IdP Configuration → Add Identity Provider → SAML**) you name it, map the **username attribute**, **email attribute** and optional **group attribute** (+ delimiter), and **upload the IDP's metadata XML**. On the IDP side, you download PC's own metadata from the same tab and upload it there — that's how the IDP learns the **callback URL**.

### Client authentication: making it two-way

Normal logins are one-way: the *server* shows a certificate so you can trust it. **Client authentication** flips a copy of that ceremony at the user — the server now verifies *your* certificate too, from a local store or a **Common Access Card (CAC)** (the smart card you insert, PIN, and your personal certificate gets extracted). Prism validates the chain against your organization's signing certificate, extracts the **EDIPI** identifier from the cert, and matches it to an AD account.

> [!warning] CAC limits (exam nuggets)
> - Certificate and basic authentication **coexist**: if a cert is present at login it's used; otherwise basic auth applies.
> - **The REST API cannot use CAC certificates** — plan automation credentials accordingly.

## 7.3 Users and roles: RBAC

**Local users**: the built-in `admin` is created automatically, **cannot be deleted**, and — unlike every other account — **its roles cannot be changed**. Everyone else is created from **IAM → Identities → + Add Local User** (first/last name, email, username, password, language, enabled/disabled). In **PE** (Settings → Users and Roles → Local User Management) the same job has one quirk worth knowing:

> [!tip] Username character rules (PE)
> **Dashes and underscores are valid** (`john-smith`, `john_smith`); **periods are NOT** (`john.smith` gets rejected). Small, but it's literally an exam answer.

PE keeps authorization simple with three local roles — **User Admin** (full admin *plus* user management), **Cluster Admin** (full admin, *no* user management), **Backup Admin** (backup tasks only). PC, by contrast, ships **37 built-in roles** — Super Admin, Self-Service Admin, Prism Admin, Project Admin, VPC Admin, Network Infra Admin, Prism Viewer, Operator, Developer, Consumer… — each visible on the **Roles dashboard** with its services, entity types and allowed actions (click a role to see every operation with its **API endpoints**).

The rulebook for built-ins vs customs:

> [!important] Built-in vs custom roles
> **Built-in roles can be assigned and duplicated — never updated or deleted.** Custom roles can be **assigned, duplicated, updated and deleted**. (Spot built-ins by the "System" tag.)

**Creating a custom role**: Roles dashboard → Create Role → name/description → assign **operations to entities**: filter by entity type (typing `AHV` shows AHV VM and friends) or search for an operation; each operation's tooltip documents it; some operations need **related operations** added for the role to actually function → Save, optionally straight into **Save and Create Authorization Policy**.

**Assigning roles** — the part everyone gets wrong once: users coming from a configured IDP have **no permissions at all by default** — everything must be granted explicitly. The granting artifact is the **authorization policy** (three tabs: **Choose Role** → **Define Scope** — which entity types/instances, with an auto-grant option for future entity types → **Assign Users**). For the three big presets (**Super Admin, Prism Admin, Viewer**) this is called *role mapping*; for custom roles it's *role assignment* — same dialog family.

### Cluster lockdown

The blunt instrument for SSH hygiene: lockdown **disables password-based SSH** and enforces **key-based access** to CVMs and hosts. Only the default **`nutanix` and `admin`** accounts may connect. You can register multiple public keys — or, if policy demands zero SSH, remove them all and SSH dies entirely.

### Hardening and log shipping via nCLI

The CVM-side hardening knobs (and the reason you'd type them):

```bash
nutanix@cvm$ ncli cluster edit-hypervisor-security-params enable-aide=true   # weekly AIDE runs on AHV
nutanix@cvm$ ncli cluster edit-cvm-security-params enable-aide=true         # weekly AIDE on the CVM
nutanix@cvm$ ncli cluster edit-cvm-security-params enable-lock-status=true  # lock the security config
nutanix@cvm$ ncli cluster get-cvm-security-config                            # view cluster-wide SCMA policy
```

**AIDE** = Advanced Intrusion Detection Environment. And to keep logs trustworthy even if the cluster is compromised, ship them out:

```bash
ncli> rsyslog-config add-module server-name=remote_server module-name=module level=loglevel include-monitor-logs={false|true}
```

That forwards **system, audit, AIDE and SCMA logs** from all controller nodes to a remote syslog server — the same *log integrity* idea chapter 10's syslog configuration covers from the PC side.

## 7.4 Flow Network Security: microsegmentation for east-west traffic

Why does a firewall not suffice inside the datacenter? Two reasons. First, perimeter firewalls defend against *outside* threats — they say nothing about a compromised machine attacking its neighbors. Second, virtualized workloads **move constantly** (power on, migrate, change IP/VLAN), and traditional firewalls build rules on exactly those unstable coordinates.

**Flow Network Security** is Nutanix's answer, and its core idea flips the coordinate system: policies attach to **categories**, not to IPs or VLANs. A VM can migrate anywhere, change address, change network — as long as its category stays attached, its policy follows it. **Workload-centric, not network-centric.**

Two more design choices matter:

- **Whitelist model** — you only ever specify what is *allowed*; everything else is blocked. You can't even list "blocked" entities — the blocked set is huge and grows fast, the allowed set is small and stable.
- **Two enforcement modes** — **Monitor** (log-only; all traffic allowed — the right place to start while you learn what a policy would do) and **Enforce** (deny everything not allowed).

Current-generation Flow Network Security has four policy types, each answering a different operational question. Next-Gen adds **Shared Services** for common infrastructure targets:

| Policy type | The question it answers |
|---|---|
| **Application Security Policy** | "How may the tiers of *my application* talk to each other and the outside?" — multitier rules |
| **Isolation Environment** | "How do I wall off two groups completely?" — blocks **all** traffic *between* the groups (prod vs dev), while each group's internal traffic keeps flowing |
| **Quarantine** | "This VM is infected — cut it off now." |
| **VDI** | "Can policy follow the *user*?" — rules based on AD users/groups; Flow's **ID firewall** auto-categorizes desktops at login |

## 7.5 Data-at-Rest Encryption (DARE)

The finale: encrypting everything on disk. Two implementation routes:

| Route | Mechanism | Notes |
|---|---|---|
| **SED-based** | **Self-Encrypting Drives** (FIPS 140-2 validated) + external **KMS** | The drive's own controller encrypts; zero performance penalty |
| **Software-based** | AOS encrypts with **AES-256** | Keys live in the **Nutanix Native Key Manager** (local or remote) or an **external KMS** |

Ground rules for both: supported on AHV/ESXi/Hyper-V; **AHV software encryption is cluster-level only** (ESXi/Hyper-V may do container- or cluster-level); **once enabled, encryption can never be disabled**; encrypting an existing cluster runs as a **low-priority background task that cannot be cancelled** (it even resumes after a cluster restart); and you **can convert SED-based → software-based**.

### The SED key hierarchy — follow one write

This is the exam's favorite security deep-dive, so let's walk it as a story with three keys:

1. Every drive has a symmetric **DEK (Data Encryption Key, AES-256)** — generated *inside the drive controller* and **never leaves the drive**. The data is encrypted with it; nobody, not even the CVM, ever sees the DEK itself.
2. To unlock the drive you need a **KEK (Key Encryption Key)** — think *PIN* or *authentication key*. **Each drive gets its own KEK**, generated by the drive's FIPS-compliant random number generator. Here's the critical move: the KEK is created on the node but **never stored locally — it's sent to the KMS**.
3. All those KEKs are themselves wrapped by the **MEK (leader encryption key)**, which can be re-keyed at any time.
4. The CVM talks to the KMS via **KMIP** over certificates. **One KMS is required; multiple clustered KMSes are recommended** so the cluster can survive a KMS failure.
5. When a node powers on, its CVM **retrieves the drive keys from the KMS** to unlock the drives.

Why this design wins the failure scenarios:

> [!important] Theft scenarios (exam answers)
> - **Drive stolen** → data inaccessible: the KEK lives only in the KMS, never on the drive.
> - **Node stolen** → the KMS can **revoke that node's certificates**, so its CVM can't fetch the keys.
> - If the CVM can't reach the KMS, it can't read the drives — by design.

## Key takeaways

- **STIG** = compliance baseline (RHEL 7 / DISA); **SCMA/SaltStack** = continuous **self-healing** to that baseline, schedulable hourly→monthly, lowest priority. Security dashboard needs **microservices, AOS ≥ 6.6, PC ≥ 2022.9**.
- Authentication: AD/OpenLDAP, SAML (IAM off = **ADFS only**; IAM on = Okta, Ping, Shibboleth, Keycloak…), local users. Client auth = two-way certs; **REST API can't use CAC**.
- `admin`: undeletable, roles locked. PE usernames: **dashes/underscores yes, periods no**. **37 built-in roles** (assign/duplicate only); customs do everything. IDP users get **zero default permissions** — grant via authorization policies.
- **Cluster lockdown** = SSH keys only, `nutanix`/`admin` only.
- **Flow**: category-based whitelist microsegmentation; **Monitor vs Enforce**; four current-generation policy types (Application, Isolation, Quarantine, VDI), with **Next-Gen Shared Services** as the addition.
- **DARE**: DEK (in drive, never leaves) ← KEK (per drive, in KMS) ← MEK; **KMIP**; never disable-able; SED → software conversion allowed; **software DARE can't be disabled**.

## Test yourself (course knowledge checks)

1. **Security dashboard widget matching (policy violations vs baseline)?** → ✅ **STIG Policy**.
2. **True/False: PC supports custom roles with granular permissions over VMs, images, OVAs, reports, clusters?** → ✅ **True** — custom roles take custom permissions for entities from VMs to subnets.
3. **A user must view and modify user accounts on an AHV cluster — which role?** → ✅ **User Admin**.
4. **Policy type matching — "multitier application traffic control"?** → ✅ **Application Security Policy**.
5. **Password SSH disabled, keys required — which feature?** → ✅ **Cluster Lockdown**.
6. **Which two DARE statements are true?** → ✅ **Software-based DARE cannot be disabled**; ✅ **SED-based DARE can be changed to software-only**. (False traps: KEK stored locally — it isn't, it goes to the KMS; "a native KMS can't be used for software DARE" — it can.)

---

**Next chapter:** with the platform secured, let's bring workloads *into* it. In [[Nutanix/ECA/08_Migration_with_Move|Chapter 08 — Migrating Workloads with Nutanix Move]] we deploy the Move appliance and walk an ESXi VM all the way to AHV — seeding, changed-block tracking, and the seconds-per-disk cutover.
