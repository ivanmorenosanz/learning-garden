---
tags: [nutanix, learning, security, encryption, iam]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — AAPM 6.10, Module 6 "Analyzing Nutanix Cluster Security Options"
---

# Chapter 05 — Analyzing Nutanix Cluster Security Options

> Up: [[Nutanix/AAPM/AAPM|Nutanix AAPM index]] · Prev: [[Nutanix/AAPM/04_Overlay_Networks|04 — Overlay Networks]] · Next: [[Nutanix/AAPM/06_Flow_Network_Security|06 — Flow Network Security]]

**In this chapter** we pivot from building infrastructure to locking it down: before security *policy* lands on chapter 04's network fabric (Flow, next chapter), the platform itself — AOS, AHV, the CVM, Prism Central — must be provably secure. [[Nutanix/ECA/07_Security|ECA 07 — Security]] introduced SCMA and the DARE key hierarchy at survey level; this module goes deep: SecDL, STIGs, IAM/RBAC/certificates, hardening, CVM traffic segmentation, Security Central, the full encryption menu, and logs and audits.

---

## 5.1 Security by design — the SecDL

Traditional three-tier security means multiple vendors and slow upgrades; Nutanix offers one vendor and a platform **secured by design**. The **security development life cycle (SecDL)** integrates security into every development stage — run cross-functionally by the **Nutanix Security Engineering and Research Team (nSERT)** with **agile** iteration (not waterfall), **automated security testing during development**, and **threat modeling** to assess and mitigate customer risk. Prioritizing security sometimes means removing code — Nutanix dropped **SSL** for **TLS**. In maintenance, nSERT publishes recommendations applied as **one-click upgrades in the Prism UI**, tested across **AOS, Files, the Self-Service Portal (SSP), DR and AHV**; **CVEs** ship in minor cycles, dependencies backported to latest versions in major cycles.

![[06_TN-2026-Information-Security_image3.jpg]]

## 5.2 STIGs and SCMA — compliance as code

Manual checks can't keep pace, so Nutanix automates validation. **Security Technical Implementation Guides (STIGs)** — **NIST**-based, for **DoD** and **PCI-DSS** baselines — are written in **XCCDF** under the **SCAP** standard: machine-readable, ideal for automated assessment and third-party probing. Nutanix conforms to the **RHEL 7 STIG as published by DISA** across storage and AHV, implemented on the **CVM and the Prism Central VM (PCVM)** — all check *and* fix content written as **single lines of executable code**: checking compliance is just running the STIG reports.

> [!important] Accreditation speed-up (exam favorite)
> Automated STIG testing shortened **DoD DIACAP** accreditation **from as long as a year to less than half an hour**; XCCDF also supports the **DIARMF** continuous-monitoring transition and is consumable by any XCCDF-aware third-party system.

A system is only secure as of its last verification, so **security configuration management automation (SCMA)** — the engine [[Nutanix/ECA/07_Security|ECA 07]] introduced — checks security entities for **Nutanix storage and AHV**, reports log inconsistencies, and **reverts drift to the baseline**; no more re-doing hardening after upgrades (companies used to delay needed upgrades just to preserve compliance).

> [!important] SCMA behavior
> - STIGs are scheduled **hourly, daily, weekly, or monthly**, at the **lowest system priority in the virtual storage controller** — no performance impact.
> - Clusters from the same **gold image inherit the same security controls** (set once), managed from Prism Central with embedded self-service.

## 5.3 Compliance frameworks and the Security dashboard

Security Central (5.11) also validates industry-standard compliance; the module names four frameworks:

| Compliance | Focus |
|---|---|
| **PCI-DSS (v3.2.1)** | PCI Security Standards Council rules for **cardholder data** storage/processing/transmission. |
| **STIG** | Deviation from the **OS/hypervisor baseline**; Nutanix implements the **CVM and PCVM** against the **RHEL 7 STIG (DISA)**. |
| **HIPAA (v5010)** | The 1996 patient **privacy / medical-record access** law. |
| **NIST CSF (v1.1)** | Framework improving the ability to **prevent, detect, respond** to cyberattacks. |

The **Security dashboard** surfaces posture for **all registered clusters** — issues, STIG compliance, hardening, vulnerabilities, local account passwords — via **Main dashboard → Security widget → View All Issues**. Its four widgets:

- **Summary** — pie of open issues; click for totals split into **Security Hardening, STIG Issues, Vulnerabilities, Local Account Passwords**.
- **STIG Policy** — snapshot of violations/deviations from the baseline STIG policy, by **controls and resources**.
- **Security Hardening** — hardening-control status, and where you **configure** controls.
- **Vulnerabilities** — **CVEs by AOS version** with recommended **upgrade paths**.

![[06_security-dashboard.png]]

> [!warning] Dashboard traps
> **STIG checks run only on the node running primary Prism Element.** Requirements: **Microservices enabled, AOS 6.6+, Prism Central 2022.9+, AHV or ESXi, Prism Admin role**.

## 5.4 User authentication — the three ways in

**RBAC** and **MFA** are key parts of **Zero Trust**; Prism Central authenticates three ways: a **local** PC account; **Active Directory/OpenLDAP** credentials when directory support is enabled; or **SAML** via a supported **identity provider (IdP)**, PC acting as **service provider**. With IAM, IdPs beyond **ADFS** exist (5.6).

- **Local users** (beyond the auto-created `admin`): **Admin Center → Entities > IAM → Identities** — **+ Add Local User** (username, names, enable/disable), **Actions → Edit** (email/password), **Actions → Disable User**.
- **Directories**: on the **IdP Configuration** tab via **Add Identity Provider**; fields depend on directory type:

> [!important] AD vs OpenLDAP fields
> **AD**: name, domain, **directory URL, search type, service account**. **OpenLDAP**: all of that **plus** user object class, user search base, username attribute, group object class, group search base, group member attribute and value. The same drop-down adds a **SAML IdP** or enables **Common Access Card (CAC)** authentication.

## 5.5 RBAC — built-in roles, custom roles, authorization policies

**RBAC** grants permissions by assigned role; the IAM **Roles tab** lists all roles with their users/groups (click any — the course example is **Prism Viewer** — for its full permissions). **Built-in roles**: in projects, **Project Admin, Developer, Consumer, Operator** by default. **Custom roles**: **Create Role → New Role** (or from an existing role) → name → tick operations → **Save**.

The step everyone forgets: **authenticated users and directories get no permissions by default** — access must be assigned explicitly via **role mapping**, i.e. an **authorization policy**: **Authorization Policies tab → + Create Authorization Policy** → select the **role** → set the **scope** (all instances of all entity types, or selected entities/instances) → select **users or user groups** → **Save**. That maps users onto predefined roles such as **Prism Admin, Cluster Admin, Cluster Viewer**.

## 5.6 IAM — the microservices-based auth layer

**Identity and Access Management (IAM)** is PC's authentication/authorization feature using **attribute-based access control (ABAC)**, enabled with **Microservices** — **default from PC 2022.9**, and automatic on upgrade to a minimum of **`pc.2022.9`**:

- **Scalable architecture** — **Kubernetes**-based; independent pods for **authentication (AuthN), authorization (AuthZ) and IAM data storage/replication**; auto-scaling, independent updates via **LCM**, **rolling** upgrades for zero downtime.
- **Secure by design** — **mTLS** between components; certificates provisioned by the **Microservices infrastructure (CMSP)**.
- **More SAML IdPs** — any **SAML 2.0-compliant** IdP; tested: **ADFS, Microsoft Entra ID, Okta, PingOne, Shibboleth, Keycloak**; logon **only from Prism Central** (no IdP-page login).
- **Adaptive login pages** — local + AD shows a **"Log In with your Nutanix Local Account"** link; SAML instances (e.g. Shibboleth, AD2) get their own page.

> [!important] IAM operational facts
> - **First login after upgrade**: click **Log in with your Nutanix Local Account**, use default **admin**; AD credentials work afterwards. Enabling CMSP **migrates existing auth/authz configurations**, including CAC.
> - **SAML SLO (signed single logout) is not supported** — an error appears on the SAML ADFS page at PC logout.
> - **Session maximum lifetime: 8 hours; idle timeout: 15 minutes**, then reauthentication.
> - Certificate client authentication also requires **CAC enabled** and **port `9441`** open.
> - On-prem IAM: PC on AOS running **AHV or ESXi** only.

**Adding a SAML IdP** (**IdP Configuration → SAML Identity Provider**): **only one identity provider at a time** (the **+ New IDP** link disappears once one exists); the IdP **must return `NameID`**, which PC uses for role mapping. Name the configuration, provide **username and email attributes** (optionally **group attributes + delimiter**), **import the IdP metadata file**; then **Download Metadata** below the Identity Providers table and upload that XML to the IdP to configure the **callback URL**.

## 5.7 Certificate management

Every AOS ships with a **self-signed SSL certificate**; Nutanix recommends a **CA-signed** replacement for production. Import validates the key/cert pair per **NIST SP800-131a** and **RFC 6460 (NSA Suite B)** — recommended configurations:

| Key type | Size/curve | Signature algorithm |
|---|---|---|
| RSA | `4096` | SHA-256, SHA-384 or SHA-512 |
| RSA | `2048` | SHA-256, SHA-384 or SHA-512 |
| EC DSA 256 | `prime256v1` | ecdsa-with-sha256 |
| EC DSA 384 | `secp384r1` | ecdsa-with-sha384 |
| EC DSA 521 | `secp521r1` | ecdsa-with-sha512 |

> [!warning] Certificate traps
> - **Client and CAC authentication only supports RSA 2048**; **RSA 4096** may not work with certain AOS/PC releases and can cause frequent service restarts (**KB 12775**).
> - **SHA-1 certificates fail import — including the root CA.**
> - The system holds **one custom SSL certificate** (new uploads replace the old); certificates install **cluster-wide only, from Prism** — never per-CVM.

Install at **Admin Center → Settings → SSL Certificate → Replace Certificate**: **Regenerate Self Signed Certificate** (new **RSA 2048**) or **Import Key and Certificate** (key type, private key, **Import Files**). The **interface gateway then restarts** — a valid cert applies immediately (browser sessions need reload + accept); an invalid one is **discarded, reverting to the original default**. Replacement follows the same procedure.

> [!example] Exporting a cert for third-party backup apps
> SSH to a CVM → `ncli cluster info` (virtual IP) → `python` + `import ssl` → `print ssl.get_server_certificate(('virtual_IP_address',9440), ssl_version=ssl.PROTOCOL_TLSv1_2)` — **port 9440**, **TLS 1.2**.

## 5.8 Authentication best practices — and Credential Guard

The course's authentication hardening checklist, each measure with its quirk:

- **Emergency local account** — `admin` guarantees Prism/CVM access when external services (AD) are down; external authentication requires an external IAM service with **service accounts** granted access via Prism user management. Not supported for **external application or REST API** authentication.
- **Modifying default passwords** — change the CVM `nutanix` password via `sudo passwd nutanix`; **a change on one CVM applies to all CVMs**; preserve the old password (the **PAM** module needs it to start a reset). `root`: **console and SSH direct login disabled** — use `admin` as the administrative emergency account.
- **Cluster lockdown** — **key-based SSH** to the CVM and AHV host (only `nutanix`/`admin`), passwords disabled. Manage at **Infrastructure → Prism Central Settings → More Settings → Cluster Lockdown**: remote login **enabled by default**; **+ New Public Key** adds, **X** deletes; removing all keys (and/or disabling remote login) locks SSH out entirely.
- **Admin session timeout** — default **15-minute idle logout**; override at **Settings → UI Settings → Security Settings**.
- **Password retry lockout** — **PC and PE** lock `admin` for **15 minutes** after repeated failures: *"Account locked due to too many failed attempts."*
- **Credential Guard** — virtualization-based security for the **LSASS** process (stores **NTLM and Kerberos** credentials). **Windows Defender Credential Guard** isolates credentials in the **VBS** module in AHV; each enabled Windows guest runs the OS **plus its own VBS**, defeating **Pass-the-Hash / Pass-the-Ticket** theft.

## 5.9 Hardening AHV and the CVM

**Hardening** configures a system to a standard — a **baseline** — but reaching it is only the beginning: the baseline must be *maintained* (hence SCMA), and **a single-function system is more secure than a multipurpose one** — shrink the attack surface by changing default passwords and removing unneeded software, logins and services. For AHV, nCLI plus four options:

- **AIDE (Advanced Intrusion Detection Environment)** — a Linux monitoring utility: `aide --init` (as root) builds a database of the files selected in the configuration file (**store it on read-only media or another machine**); `aide --check` compares system vs snapshot — unexpected changes produce a report, valid ones are folded in with `aide --update`.
- **High-strength password** — `enable-high-strength-password=true`: **`minlen=15`** (minimum length), **`difok=8`** (characters that must differ from the old password), **`remember=24`**, **`maxclassrepeat=4`** (consecutive same-class characters).
- **Core** — enable core dumps (recorded working memory at a crash) for troubleshooting.
- **Banner** — e.g. an "authorized users only" login warning.

CVM hardening uses nCLI too: display cluster configuration, **schedule weekly AIDE execution**, enable the strong-password policy, and more. Two certification defaults: **AOS and AHV are Common Criteria certified by default** (international certification, no extra configuration) and **Nutanix uses FIPS-validated cryptography by default**.

## 5.10 CVM network segmentation

Segmentation isolates a traffic subset onto its own network for security, resilience and performance; cluster traffic has two classes, and the interface split is exam material:

| Traffic | Contents | Interface |
|---|---|---|
| **Backplane** | Intra-cluster: CVM↔CVM and CVM↔host for **RF replication, host management, HA**; AHV **live migration** is also backplane; RDMA nodes use a separate **RDMA LAN** for Stargate-to-Stargate. | **`eth2`** |
| **Management** | **Prism, SSH, remote logging, SNMP** — defined as *any traffic not on the backplane*, so it includes user-VM↔CVM traffic (e.g. external iSCSI initiators reaching **Volumes**). | **`eth0`** |

Four techniques, in increasing order of separation:

- **Logical (VLAN-based)** — a **separate network segment (LAN)** for backplane; CVMs are **multihomed** (a new **vNIC** per CVM on the backplane network, hypervisor interface too), optionally on a **separate VLAN**; both segments share the **same external bridge/uplinks**; Prism-only, **no manual host steps**.
- **Physical** — a **dedicated virtual network with its own physical NICs** (true separation); **manually configure the virtual network on the hosts first**, then Prism configures the CVM vNIC.
- **Service-specific** — confine a service (e.g. **Volumes**) to its own vNIC + dedicated network; **one virtual network per service**; isolatable: **Management (default — cannot move from `eth0`), Backplane, RDMA, Service-Specific DR, Service-Specific Volumes**.
- **RDMA** — Foundation passes RDMA-enabled NICs through at imaging; the CVM uses **only the first of the two RDMA NICs**, on a vNIC named **`rdma0`**; **Foundation does not configure the RDMA LAN — create it from Prism** after cluster creation.

## 5.11 NCM Security Central

**Security Central** is a **SaaS** product giving visibility into security compliance **across multiple cloud environments**, detecting and remediating vulnerabilities in **near real time** via an **event-driven architecture** (cloud events automatically trigger/correlate audits), with **800+ out-of-the-box audit checks** for policies like **PCI-DSS, HIPAA, NIST**. Features: **Visibility** (security **heat map** + automated best-practice audits); **Optimization** (**one-click fix**; out-of-box HIPAA/PCI-DSS/CIS policies); **Control** (real-time detection policies, automated actions, **custom audits**). Workflow: **inventory collection** (compute, storage, cloud services, metadata, **IPFIX** traffic logs) → **800+ audits** across **IAM, network, data and storage layers** → **compliance reporting** (failed resources + fix instructions per standard) → **one-click remediation** → **extensibility** (custom audits/policies/views, e.g. a DEV team's regional view).

**Security planning** bridges to next chapter: ML on traffic aggregated from your Nutanix deployments **recommends microsegmentation policies** and helps categorize/group VMs — visualize traffic by **category/VLAN/cluster**, download **CSV**, see full details incl. **one-hop connections** plus externals, **generate inbound/outbound rule recommendations** and create an app security policy **in monitor mode**, and assign/reassign recommended Prism Central **categories**.

**User management** is two-tier: **Admin Access** = Read & Write on **all** cloud accounts; **User Access** = **Read Only or Read & Write on selected accounts** — least privilege. Add users at **Entities → Settings → User Management → Add User** (details + timezone → permissions → save). **Administrators** view the admin menu, add users, perform all read/write operations, manage cost centers, restrict account access; **Users** can never create users, and **read-only users cannot Click-to-Fix or schedule reports** (scopes: selected **AWS accounts, Azure subscriptions, Nutanix clusters**). **ADFS SSO** is integrated from your **My Nutanix** account — gotchas: Nutanix **Support access requires the SC account be added via MyNutanix**; ADFS groups are **Administrator user** (admin access) and **Security Central user** (per admin-assigned policy), and a **first-time** Security Central-group login gets **no cloud account access** (contact the account admin); with ADFS, **adding/deleting users and changing roles happen in ADFS, not Security Central**.

**Anomaly detection** — threat-detection audits mine **Nutanix network logs and AWS VPC logs** for **network- and user-behavior anomalies** (threats like **port scan, DDoS**). **UEBA (User and Entity Behavior Analytics)** uses ML to build a **baseline profile of regular activities**; deviations in **counts, patterns, place, time of day** become anomalies (unusual logins, access patterns, unauthorized access). Findings appear in the **Findings Report tab** of the Findings and Alerts view.

## 5.12 Data encryption — the two contexts and the at-rest menu

**Data encryption** renders data unintelligible without the key, in two contexts: **at-rest** (stored) and **in-transit** (moving). **Native software-based encryption (with or without SEDs) provides both; SED-only provides at-rest only** — in-transit currently applies **within a cluster for data RF**. At rest, choose **SEDs + external KMS** or **software-only AES-256** (irreversible once enabled; supports the **Native Key Manager, local or remote**, or an external KMS). Considerations, each exam-worthy:

- **Scope** — **AHV = cluster level only**; **ESXi/Hyper-V = cluster or container level** (set at creation; a cluster-level target **cannot already hold written user data**); Nutanix recommends **cluster-level**. **Mixed ESXi+AHV clusters** (AHV nodes storage-only) **count as ESXi** — both levels available.
- **Irreversible and uncancellable** — cannot be disabled once enabled; once the encrypt task starts it **cannot be canceled** and **resumes across cluster stop/restart**. Existing clusters with data encrypt via a **low-priority background task**; per-entity choices via **storage policies** in PC.
- **Switching** — **SED → software-only is allowed**; SED and non-SED drives mix (after software-only encryption, all drives count as unencrypted).
- **Replication is NOT encrypted** — data is read, decrypted, then sent; **enable encryption on each cluster** (add a third-party network solution to encrypt the transit itself).
- **No efficiency impact** (dedup, compression, EC, zero-block suppression) — encryption is the **last transformation**: compress first, then encrypt.

The key-manager pairing forms a four-option menu:

| Option | Story |
|---|---|
| **Software + Native KM** | **Most cost-effective** — no SED cost, no third-party KM licenses; **FIPS 140-2 Level 1** (NIST certified); existing clusters migrate **on the fly, no production impact**. |
| **Software + External KM** | SED-cost alternative for customers already invested in a third-party key manager. |
| **SED + External KM** | Hardware SEDs **require a third-party EKM**; SEDs run **30–60% more expensive** (+ EKM licensing if none in-house); recommended for **FIPS 140-2 Level 2**. |
| **SED + Software + EKM** | **Dual protection** — transitioning off SED (mixed SED/SSD) or extremely sensitive data where **two protection keys** beat one third-party KM. |

## 5.13 SED-based DARE

**SED-based DARE** — included in the **Ultimate license** — is the hardware path, using **TCG** and **KMIP** open standards with FIPS-validated drives. Install **SEDs for all data drives** (existing clusters convert by **replacing drives with SEDs**). Data is **always encrypted** but access is open **under the in-built manufacturer key** until **data protection is enabled** — then the CVM must supply the proper key, via the **TCG Security Subsystem Class (SSC) Enterprise protocol**. The key hierarchy [[Nutanix/ECA/07_Security|ECA 07]] sketched, in full:

- **DEK** — symmetric **AES-256** applied to all data; known **only to the drive controller**; **never leaves the physical subsystem**.
- **KEK** — encrypts/decrypts the DEK and authenticates to the drive; **one per drive**, from the drive's **FIPS-compliant RNG**, **32 bytes long**; generated locally but **stored on the KMS, not the node**; the **leader encryption key (MEK)** encrypts the KEKs; each node holds certificates/keys for its KMS connection.
- CVM↔KMS speaks **KMIP** — **one KMS required, multiple recommended, in clustered mode** (one resilient entity in the cluster config).
- **Power-cycle** — the CVM retrieves keys and unlocks drives; no correct keys, no data. A **re-seated drive locks**; a **stolen drive** is inaccessible without the KEK; a **stolen node**'s certificates can be **revoked**.

Features: encrypted on **all drives at all times**; theft-inaccessible; **secure destruction**; **password rotation at arbitrary times**; protection enable/disable anytime; **no performance penalty**; **MEK re-key at arbitrary times**. Configure in Prism Element: **Settings → Data-at-Rest Encryption → Edit Configuration → select KMS type → Enable Encryption**; an **external KMS** adds **Certificate Signing Request Information**, a new **KMS**, and **KMS CA certificates**. On an SED cluster the workflow offers **SED-based or AOS (software-only) encryption**.

## 5.14 Software-based DARE — and dual encryption

**Software-based DARE** uses **Intel AES-NI** instructions (default **AES-256**) to accelerate encryption with low CPU overhead, on **x86 AHV, ESXi and Hyper-V**; scope rules follow 5.12 (**ESXi/Hyper-V container-level, set at container creation; cluster-level set at cluster creation**). Irreversibility is deliberate: **administrators cannot turn encryption off** — preventing an insider from disabling the control and walking away with the data. The AOS machinery, by name:

- Keys live in a **distributed key-value store** served by **Mantle** — an HA service on **all nodes**, acting as **proxy for the EKM and internal AOS services** and enabling cluster-wide **key rotation**.
- A new encrypted container gets a **512-bit DEK**; **Mantle wraps it with a 256-bit KEK** (stored in the EKM for SEDs, or via the native-LKM process); to decrypt, **Mantle fetches the KEK to unwrap the DEK**; a starting **Stargate** fetches its key from Mantle and **caches it client-side**.
- Capacity transformations survive: new data is **hashed → compressed → encrypted → stored**, with **EC-X** still applicable; data is **encrypted at the source, then replicated** (no doubled work); **OpLog encryption is redone when data reaches the extent store** (different layouts/indexing schemes); **no two blocks of encrypted data share an initialization vector** — blocking pattern analysis.
- LKM features — **AHV cluster level** (empty or existing data); **ESXi/Hyper-V cluster or container level** (empty or existing); container-level **cannot become cluster-level later**, and **every new container** needs encryption enabled; plus theft-inaccessibility, secure destruction, **leader-key re-key at arbitrary times**, **native KMS supported**.
- Configuration picks **Native KMS (local)** — **minimum 3-node cluster** (1–2 nodes unsupported); **Native KMS (remote)** — for **ROBO**; or **External KMS** (own server, clustered mode recommended). License: **Ultimate, or an add-on to PRO**.

**Dual encryption** stacks SED **and** software-only, with keys in **an external key manager — the Native KMS is not supported**: in Prism Element, **Settings → Data at Rest Encryption → Cluster Encryption page → enable both Drive-based and Software-based → Save Encryption Type**, then continue the configuration.

## 5.15 The Native Local Key Manager and key backups

The **native local key manager (LKM)** removes external-KM cost and complexity: use it for **all clusters with three or more nodes**; smaller clusters run it in a **Prism Central scale-out instance (remote native key manager)**. It runs as a **service distributed among all nodes** — no separate VMs, activated from Prism Element or PC, no variable per-node add-on pricing.

Key handling mirrors the external model with one Nutanix twist. Data is encrypted with a **DEK — one per storage container** — normally wrapped by a **KEK** bound for the EKM; the native LKM instead **wraps the KEK with a 256-bit machine encryption key (MEK)**, and the **MEK is distributed among the CVMs via a splitting algorithm**. The shared MEK lets each node read what the others wrote, and reconstruction requires a **majority: K = ceiling(n / 2)**.

> [!example] Majority math (a literal exam pattern)
> In an **11-node cluster**, K = ceiling(11 / 2) = **6 nodes must be online** to decrypt the data.

![[06_TN-2026-Information-Security_image6.png]]

Backups are mandatory: each **new container raises an alert encouraging a backup** of the DEKs; the **password-protected** backup must be securely stored — after a catastrophic event, replicate the data and **reimport the backup keys** to recover.

> [!important] LKM rules
> **Never mix the LKM with a third-party EKM**; **dual encryption requires an EKM**; switching **EKM ↔ LKM** is allowed; **re-key of the Leader Keys** is supported. **Back up keys whenever a container is created or removed — NCC checks the backup status and alerts** if you skip it.

**Backing up keys** happens when software-only encryption is **first enabled** and **after regenerating keys**: per cluster in Prism Element (**Settings → Data at Rest Encryption → Manage Keys → password → Download Key Backup**) or consolidated for **all clusters** in PC (**Infrastructure → Entities → Hardware → Clusters → Actions → Download Encryption Keys**).

## 5.16 Data-in-transit and storage-policy-based encryption

The second context — **data-in-transit encryption** — encrypts **service-level traffic between cluster nodes**; with DARE it covers the entire data life cycle. Narrow by design:

> [!important] Data-in-transit facts
> - Prerequisites: **AOS 6.1.1** and **Prism Central `pc.2022.4`**; allow **port `2009`**.
> - **Supported only for the Stargate service; RDMA traffic encryption is not supported.**
> - If a CVM goes down, guest-VM→**remote**-CVM traffic is unencrypted; **Volume Group** traffic between guests is unencrypted when the target disk is on a remote CVM.
> - Expect an **impact on I/O latency and CPU performance**.

**Storage policy-based encryption** scopes at-rest encryption **at the VM level** — a policy-encrypted VM has the AOS data of **all attached vDisks** encrypted on disk. The **KMS choice is a cluster-wide setting** (native or third-party); the policy sets the scope — **cluster-wide or entity-scoping** (container or data-policy level). Rules: **not supported on containers with Erasure Coding or Deduplication enabled**; without **Entity Encryption** enabled on the cluster, the entity is marked **Non Compliant** and **no data is transformed** — exactly this module's final knowledge check. Once enabled in a policy it **cannot be disabled**; a VM leaving the policy (or a deleted policy) gets **unencrypted new writes, encrypted existing data**; **Volume Groups are not supported** (VG data stays unencrypted); unencrypted VMs must stay unencrypted during **cloning**. Features: a **unique key per storage container** is auto-generated; multi-tenant key isolation maps each tenant's VMs to their own container — **≤ 50 tenants per cluster recommended**; encryption applies to **new and existing VMs**; **data shared between encrypted and unencrypted VMs is encrypted**.

## 5.17 Managing logs and audits

The final pillar is evidence — what happened, who did it, provable. PC collects logs for **CVMs, file server, hardware, alerts and the system**; the PC VM runs a **subset of the CVM services plus Metropolis** (unique to PC), and PC logs mirror their CVM counterparts.

**Log forwarding** is a **cluster-wide setting** shipping all logs to a **central log host**, required because the CVM's appliance form factor means **system and audit logs do not support local log retention** — a significant increase in log traffic could be used to **orchestrate a DDoS**. Deploy the central host **in the management enclave**; if the system is compromised it **preserves log integrity**. nCLI forwards **system, audit, AIDE and SCMA logs** from all CVM nodes at the required level; the CVM's **audisp plugin** ships audit logs to rsyslog (**`/home/log/messages`**) — **searching `audispd` on the central host retrieves the full audit content**. The audit daemon's rules engine adheres to the **Operating System Security Requirements Guide (OS SRG)** and is embedded in the **CVM STIG**.

**Syslog monitoring from PC** forwards cluster logs — modules **API Audit, Audit, Security Policy Hitlogs, Flow Service Logs** — to external servers. Rules: logs are forwarded **from the CVM**, so they **display the CVM's IP**; protocols **TCP and UDP**, with **RELP** for reliable delivery (**requires TCP + `rsyslog-relp` on the server**); **multiple servers, each with its own log modules**; **Flow logs require the Flow feature**; and **the PC method propagates to all PE clusters — use nCLI if you don't want propagation**. Procedure: **Admin Center → Settings → Syslog Server → + Add Syslog Server** → name, **IP, port, transport protocol** → **Data Sources**: log modules + severity → **Save**. A configured server is **enabled by default**; the underlying nCLI command is **`rsyslog-config`**.

**Documenting the log fingerprint** provides forensic **non-repudiation**: on the CVM, `ssh-keygen -lf //id_rsa.pub` records each admin public key's fingerprint, compared against SSH daemon log entries forwarded to the central host (**`/home/log/secure`**). Once keys are included in Prism and verified, **disable password authentication** on all CVMs/AHV hosts — de-select **Enable Remote Login with password** in Cluster Lockdown. Finally, the **audits tab** in PC lists **all actions by administrators and users against AHV resources** (VM create/delete/update — when and by whom), and the Prism Web Console collects **log bundles** (CVM logs + configuration, hypervisor configuration, alert information).

## Key takeaways

- **SecDL** (nSERT) bakes security into every development stage; fixes ship as **one-click Prism upgrades tested across AOS, Files, SSP, DR, AHV**.
- **STIGs** are machine-readable (**XCCDF/SCAP**, RHEL 7 per **DISA**, on **CVM + PCVM**); **DIACAP accreditation fell from up to a year to under half an hour**. **SCMA**: scheduled **h/d/w/m**, **lowest system priority**, reverts drift to the baseline.
- **Security dashboard** widgets — **Summary / STIG Policy / Security Hardening / Vulnerabilities**; needs **microservices, AOS 6.6+, PC 2022.9+, AHV or ESXi, Prism Admin**; **STIG checks run only on the node running primary Prism Element**.
- **IAM** — ABAC on microservices, **default from pc.2022.9**; **one SAML IdP at a time** returning **NameID**; **sessions max 8 h, idle 15 min**; **CAC port 9441**; **RBAC permissions are never implicit** — build **authorization policies**.
- **Certificates** — default self-signed **RSA 2048**; **SHA-1 fails**; **client/CAC = RSA 2048 only**; **one custom cert**, cluster-wide; export via `ssl.get_server_certificate` on **port 9440**.
- **Hardening** — AIDE `--init/--check/--update`; strong passwords **minlen 15 / difok 8 / remember 24 / maxclassrepeat 4**; **AOS + AHV Common Criteria certified by default**; **FIPS-validated crypto**.
- **Segmentation** — backplane **`eth2`**, management **`eth0`**; logical → physical → per-service → RDMA (`rdma0`, **first of two NICs**; **Foundation doesn't configure the RDMA LAN — Prism does**).
- **Security Central** (SaaS) — **800+ audits**, **IPFIX** inventory, one-click fixes, ML microsegmentation planning, **UEBA**; Admin vs least-privilege User access; ADFS user/role management done **in ADFS**.
- **At-rest encryption** — SED (**FIPS 140-2 Level 2** with EKM; drives **30–60% costlier**) vs software **AES-256** (**Level 1**, cheapest with native KMS); **irreversible, uncancellable**; Mantle wraps the **512-bit DEK** in a **256-bit KEK**; native LKM splits a **256-bit MEK** — **K = ⌈n/2⌉** (11 → 6 nodes); **Native KMS (local) needs ≥ 3 nodes**; **back up keys per container create/remove — NCC alerts**.
- **In-transit** (**Stargate only, port 2009, AOS 6.1.1 / pc.2022.4, no RDMA**) and **storage policies** (no EC/dedup containers; **≤ 50 tenants**; **Non Compliant** without **Entity Encryption**). **Logs** — CVM-forwarded syslog (**TCP/UDP/RELP**, audisp → `/home/log/messages`), fingerprints via `ssh-keygen -lf`, PC **audits tab**.

## Test yourself (course knowledge checks)

**1. What is the Security Development Life Cycle (SecDL)?**

- ☐ Secures data while it is at rest using either self-encrypted drives or software-only encryption.
- ✅ Integrates security features into the software development process, including automated security testing during development and threat modeling to assess and mitigate customer risk from code changes.
- ☐ Detects and remediates security vulnerabilities in the cloud infrastructure at real time.
- ☐ Enhances security, resilience, and cluster performance by isolating a subset of traffic to its own network.

*Explanation:* SecDL is nSERT's development process; the distractors describe DARE, Security Central, and network segmentation.

**2. Match the Security dashboard widgets with their descriptions.**

- ✅ **Summary widget** → pie of open security issues; totals split into Security Hardening, STIG Issues, Vulnerabilities, Local Account Passwords.
- ✅ **STIG Policy widget** → snapshot of policy violations/deviations from the baseline STIG policy, by controls and resources.
- ✅ **Security Hardening widget** → hardening-control status, and where you configure controls.
- ✅ **Vulnerabilities widget** → CVEs by AOS version, with recommended upgrade paths.

*Explanation:* A matching exercise across the four widgets; the pairings above are each widget's role as the module defines it.

**3. An administrator wants to perform logical segmentation of management traffic from storage replication (or backplane) traffic. What should the administrator do?**

- ☐ Install and use a separate NIC for storage replication (or backplane) traffic.
- ☐ Confine traffic to a separate VNIC on the CVM and use a dedicated virtual network that has its own physical NICs.
- ✅ Create a separate network segment (LAN) for storage replication (or backplane) traffic.
- ☐ Isolate physical NICs in the network from each other.

*Explanation:* Logical segmentation = a separate LAN (optionally its own VLAN) with multihomed CVMs, on the **same** uplinks — no new NICs, no manual host steps.

**4. An administrator wants to physically isolate backplane traffic (intra-cluster traffic) from management traffic (Prism, SSH, SNMP). What should the administrator do?**

- ☐ Create a separate network segment (LAN) for backplane and management traffic.
- ✅ Isolate backplane and management traffic to a separate VNIC on the CVM and use a dedicated virtual network that has its own physical NICs.
- ☐ Install and use a separate NIC for backplane and management traffic.
- ☐ Isolate physical NICs in the network from each other.

*Explanation:* Physical segmentation = a dedicated virtual network with its own physical NICs; configure the virtual network on the hosts manually first.

**5. What is NCM Security Central?**

- ☐ An application-centric microsegmentation solution that provides protection of east-west traffic to your Nutanix environments based on stateful, distributed firewall policies.
- ✅ Nutanix software that helps organizations to gain visibility into security compliance status across multiple cloud environments.
- ☐ Nutanix software that creates software-based firewalls for your critical apps and data without the management overhead.
- ☐ A logically isolated network that provides the complete IP address space for hosting user-configured VPNs.

*Explanation:* Security Central is the SaaS compliance product — 800+ audits, heat map, one-click fixes, UEBA. The distractors describe Flow microsegmentation, the Flow virtual firewall, and a Flow virtual network.

**6. An administrator has configured storage policy-based encryption for VMs. After applying the storage policy, the admin discovers that the VMs are non-compliant and that Prism Central has not initiated an operation to encrypt VM data. What could the issue be?**

- ☐ The VM is already encrypted as part of a protection domain.
- ☐ Data-in-transit encryption has not been enabled on the cluster.
- ☐ The vDisks attached to the VM do not support encryption.
- ✅ Entity Encryption has not been enabled on the cluster.

*Explanation:* Storage-policy encryption requires **Entity Encryption** first — without it the entity is **Non Compliant** and nothing is transformed (and policy encryption is unsupported on EC/dedup containers anyway).

---

Next chapter: [[Nutanix/AAPM/06_Flow_Network_Security|06 — Flow Network Security]], where security policy moves into the virtual network itself.
