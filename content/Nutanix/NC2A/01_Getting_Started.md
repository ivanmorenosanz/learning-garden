---
tags: [nutanix, learning, nc2, hybrid-cloud, azure]
created: 2026-11-18
updated: 2026-11-18
source:
  - Nutanix University — NC2A-Azure 6.6, Module 1 "Getting Started with NC2"
---

# Chapter 01 — Getting Started with NC2

> Up: [[Nutanix/NC2A/NC2A|Nutanix NC2A index]] · Next: [[Nutanix/NC2A/02_Deploying_NC2_Azure|02 — Deploying NC2 on Azure]]

**In this chapter** we leave the datacenter without leaving the stack: **Nutanix Cloud Clusters (NC2)** runs the AOS/AHV/Prism software from the ECA and AAPM tracks on bare metal instances inside a public cloud. We walk the on-ramp in order — what NC2 is and why you'd want it, the **My Nutanix account** and workspaces, subscribing (trial, portal, or marketplace), the **NC2 console** and its **customer → organization → cluster** hierarchy, then users, roles, authentication options, and support authorization. Three exam magnets: the **bare metal** wording, the **highest business entity**, and **Secure Anonymous** authentication.

---

## 1.1 What is NC2 — the stack you know, on someone else's hardware

**NC2 runs the core Nutanix HCI stack — including AOS, AHV and Prism, the software you met in [[Nutanix/ECA/01_Nutanix_Platform_and_Prism|ECA 01]] — on bare metal instances in public clouds.** It is an **extension of the Nutanix Cloud Platform**: it replicates the core Nutanix HCI software used on-premises into a public cloud environment, so a provisioned cluster appears like any traditional **AHV cluster**, just running in a cloud provider's datacenters.

![[01_Q86pKeU1Epe19Ihx_dWBceaKzsnYzO9zm.png]]
*The Nutanix stack with NC2 — same AOS/AHV/Prism layers, deployed on cloud bare metal.*

Three consequences:

- **No retooling** — move VM-encapsulated applications to the public cloud without retooling, code changes, or new skillsets.
- **Optimal placement** — leverage the strengths of private and public clouds, placing each application where it fits best.
- **One data plane, one management plane** — NC2 uses the same data and management planes on-premises and in multiple clouds, so migrating, extending, or bursting applications and data means a **single management console for all locations**.

The goal is a **hybrid multicloud platform** running applications in private or public clouds, operated as a **true single cloud** — deliberately **standalone**, with no further investments from Nutanix. On Azure, NC2 doesn't replace anything you know from [[Microsoft/Azure/AZ-104/01_Foundations/01_Azure_Hierarchy_And_Regions|Azure hierarchy]]: the cluster lives inside your subscription and consumes Azure building blocks (a vNet, instances) while presenting as an ordinary Nutanix cluster.

## 1.2 Use cases — where NC2 earns its keep

The exam matches use cases to advantages, so learn each pairing verbatim:

- **App Migration** — migrate applications to the public cloud **without refactoring workloads or rewriting applications**; direct integrations with public cloud provider services get on-prem workloads to the cloud faster and ease modernization.
- **Backup / Disaster Recovery** — run an NC2 cluster as your **remote backup and data replication site**, quickly recovering business-critical workloads after a DR event at the primary datacenter. The cloud provider's **geographical presence and elasticity** enable an **Elastic DR** configuration (theory: [[Nutanix/ECA/06_Data_Protection_and_DR|ECA 06]]); DR costs drop because you **expand the cloud cluster only when the need arises**.
- **On-Demand / Burst Capacity** — provision additional capacity when you're running out on-prem, operated through a **single management plane** across datacenter and NC2.

Additional use cases: **geographical expansion, datacenter consolidation, cloud native**. For more, see the [Nutanix Bible](https://www.nutanixbible.com/classic) and the [NC2 on AWS](https://portal.nutanix.com/page/documents/details?targetId=Nutanix-Clusters-AWS:Nutanix-Clusters-AWS) / [NC2 on Azure](https://portal.nutanix.com/page/documents/details?targetId=Nutanix-Cloud-Clusters-Azure:Nutanix-Cloud-Clusters-Azure) documentation.

## 1.3 Key benefits — why it feels like one cloud

- **Multicloud visibility, control, and operations** — a single, unified management control plane to see, manage, move, and secure data and applications across clouds; workload utilization and security settings visible **current and historical**, with the ability to keep workloads optimized and in compliance.
- **Application mobility** — migrate to the public cloud without retooling or refactoring (the same phrase as App Migration — it recurs in the quiz).
- **Dynamic access to IT resources** — on-prem and off-prem applications merge into one cohesive, unified multicloud infrastructure, so you can rapidly provision cloud IT resources for **usage surges** or **failover** to cloud backup resources during an outage.
- **Cloud-native integration and app development** — native integration with the public clouds gives direct access to their cloud-native tools and services; the **Kubernetes engine in NC2** builds, manages, and hosts modern cloud-native apps in the developer's environment of choice.
- **Cost benefits** — see the callout.

> [!important] Subscription cost options — three flavors
> **Pay based on your actual usage**, make an **upfront commitment**, or use your **existing Nutanix licenses** with NC2 — and for a large number of use cases NC2 can also optimize the running cost of virtual machines.

## 1.4 My Nutanix — the front door to NC2

A **My Nutanix account** is your identity for Nutanix services, support, and tools, **required to subscribe to, access, and manage NC2**. Create one at `https://my.nutanix.com/page/signup`, providing **first and last name, company name, job title, phone number, country, email ID, and a My Nutanix password** (mind the password requirements shown there), read the Nutanix License and Services Agreement and Privacy Statement, and click **Submit**.

> [!warning] Company email only
> You **must use a company email address** — personal domain email addresses are **not allowed**.

**Submit** shows a confirmation page and triggers an email from `mynutanix@nutanix.com`; click its link to verify, then sign in at `https://my.nutanix.com/page/login`. Secure the account: My Nutanix supports **multi-factor authentication** via **Google Authenticator** or an **email verification code**, configured under the profile menu (top right) → **Profile settings** → **Multi-Factor Authentication**.

> [!tip] Default and recommended MFA
> **Google Authenticator is selected by default and is the recommended** choice; switch to **Email** if you prefer.

## 1.5 Workspaces and the Cloud Services portal

After login you land in your **default workspace**. A **workspace** (formerly called a *tenant*) groups users and services for **permissions, billing, and administration** of products and services; you can belong to several and switch between those you create or are invited to.

A **personal workspace** is created in exactly two cases: when you create a new My Nutanix account, and when an existing user **without a workspace** is invited to join an existing workspace.

> [!warning] Personal workspaces are permanent
> You **cannot leave, delete, or transfer ownership** of a personal workspace.

The portal's applications are grouped into collections — four matter to us:

- **Tools** — **Sizer** (sizing and budgeting), **Collector** (collects, stores, analyzes, and sizes your environment), **X-Ray** (benchmarking).
- **Support and training** — Support and Insights Portal, Nutanix University, community forums, Test Drive.
- **Cloud services** — home of the **NC2 tile you'll launch from**, plus Cost Governance, Karbon Platform Services, Nutanix DRaaS, and more.
- **Billing and administration** — Billing Center, Admin Center, and creating/managing **API keys** for cloud connections.

More detail: the [Nutanix Cloud Services Administration Guide](https://portal.nutanix.com/page/documents/details?targetId=Xi-Cloud-Services-Administration-Guide:Xi-Cloud-Services-Administration-Guide) on the Nutanix Support Portal.

## 1.6 Getting an NC2 subscription — trial, portal, or marketplace

Nutanix offers a **30-day free trial**; whether you start a trial or subscribe from the My Nutanix portal, both flows end the same way — you are **automatically logged into the NC2 console**. Existing cloud customers can instead subscribe through a marketplace:

- **Azure Marketplace** — `https://azuremarketplace.microsoft.com/en-us/marketplace/apps/nutanixinc.nc2_azure_nci?tab=Overview`: summary of the NC2 on Azure offering, **plans and pricing**, and reviews.
- **AWS Marketplace** — `https://aws.amazon.com/marketplace/pp/prodview-vz6ncav2wyjue`: overview of NC2 on AWS, pricing, usage information (fulfilment options and the end user license agreement — **EULA**), support information, and customer reviews.

Whichever route, remember the three subscription flavors from §1.3 — **actual usage, upfront commitment, existing licenses** — and expect a first-login banner pointing you at the **Billing Center** to choose one.

## 1.7 First login — the NC2 console

The first login is automatic; every later one is two steps: in your My Nutanix dashboard scroll to the **Cloud Services** section and click **Launch** on the **Nutanix Cloud Clusters (NC2)** tile. A first-time console is deliberately bare — its emptiness is your to-do list:

- **No clusters.**
- A **default organization** and a **default customer**, both created when you sign up for NC2.
- The **Clusters** tab selected by default — as on every login.

**Message banners** across the top advertise actions and features: on a fresh account, a welcome message with an option to visit the billing center and choose a subscription, plus a prompt to learn about **Cluster Protect** (covered later in this course). Even mature accounts with organizations, cloud accounts, and clusters keep getting banners for new features.

![[01_DrizBOtINXQGvAZy_lzwOYb74Klj8BXPu.png]]
*Key UI elements of the NC2 console — clusters, organizations, and customers each own a navigation tab.*

Two fixtures serve everything in this chapter: the **user menu** (username → **My Profile**; the **General** tab shows your My Nutanix account information, the **IDP method**, and your **Roles**) and the **Notification Center** with **Tasks, Notifications, and Subscriptions** — Tasks and Notifications also have icons (checklist, bell) left of your username.

## 1.8 The Clusters tab — your fleet at a glance

The Clusters tab lets you create a new cluster, search and filter existing ones, and shows per cluster: **name, organization, associated cloud account and region, creation time and date, number of hosts, use case** (**General Purpose** or **Virtual Desktop Infrastructure [VDI]**), and **status** (**Running** or **Hibernated**).

The row's **ellipsis** holds fleet-level actions: **Audit Trail, Users, Notification Center**, update the **configuration or capacity**, and **hibernate or terminate** the cluster.

Clicking the **cluster name** opens its **Summary** page — same audit/hibernate/terminate options, plus the details an admin lives in:

- **Host information** — host name, IP address, **CVM IP address**, host type, status.
- **Network configuration** — **Prism Element IP address** and **allowlisted IPs**; allowlisted IPs for **core Nutanix services** and enabled services; for AWS the **VPC configuration**, for Azure the **vNet and Flow Gateway configuration** (theory: [[Nutanix/AAPM/04_Overlay_Networks|AAPM 04]] for Flow, [[Microsoft/Azure/AZ-104/05_Networking/01_VNets_Subnets_And_IP|VNets and subnets]] for the Azure side).
- **Cluster settings** — general (**URL slug**, description, **support tunnel configuration**); capacity (**host type**, **number of hosts**); configuration (**license options**, **software tier**).
- A link to **launch Prism Element** for the cluster.

> [!tip] Azure clusters — the Flow Gateway section
> Azure clusters add a **Flow Gateway** section showing the gateway's **status, version, and the size of the Flow Gateway VMs** — the Azure-specific plumbing on this page.

> [!info] AWS clusters — Cloud Resources and Advanced
> AWS clusters show **Cloud Resources** (resource IDs for the **instance, network interface, placement group, S3 bucket, and security groups**) and **Advanced**, home of **Cluster Protect** for NC2 on AWS: setting the cluster's status to *failed* makes NC2 **stop monitoring node health** (hibernation and capacity changes are blocked), after which you can **start the cluster recovery process**, **recreate the cluster with the same configuration**, or **restore all cluster data**.

## 1.9 The entity hierarchy — customers, organizations, clusters

The navigation pane mirrors the business hierarchy — the module's most exam-relevant structure:

| Level | What it is | How it exists | Rules |
|---|---|---|---|
| **Customer** | The tenant (account) used to set up and subscribe to NC2 — the **My Nutanix account** behind your trial/subscription | Created **by default** at signup | **Highest-level business entity**; you **cannot manually create** a new Customer |
| **Organization** | Container for **unique environments per department**, segregating clusters by requirement | Created by you, under a customer | Holds **cloud accounts**; a **single cloud account can be added to multiple organizations** |
| **Cluster** | The NC2 cluster itself | Created by you, **within an organization** | Shown on the Clusters tab with its owning organization |

![[01_0xWOI0BTxIPWu0lq_xOjMj6gkdBtZfE1M.png]]
*The Customers tab with the default customer — the top of the hierarchy.*

Two course examples for organizations: **Dev/Test and Prod** as separate organizations so their clusters — and the applications on them — stay fully separate, with one or more clusters in each; and a **Finance** organization holding a cluster that runs only finance-related applications. **Cloud accounts** added to organizations provide the resources needed to create clusters.

> [!important] Cloud account placement — the ordering rule
> Cloud accounts can be added at **both customer and organization level**:
> - Add a cloud account to the **customer** and every organization created **afterwards gets it by default**.
> - Want separate accounts per organization? **Create the organizations first**, then add cloud accounts to *those* organizations.

The **Organizations tab** lists each organization's **name, associated customer, optional description, URL, and status** (**Active** or **Inactive**). Its ellipsis menu: view **audit trail**; view and configure **users**; view **sessions** using the organization; **terminate** the organization (only after **all resources have been retired**); view **tasks and notifications**; view/update **cloud accounts**; update basic info (**name, URL name, description, website, notes**).

Full setup is a two-sided checklist — cloud provider side: creating a new AWS or Azure cloud account (if using a new one with NC2) and **configuring cloud account networking**; NC2 side: creating an **organization**, creating and configuring **NC2 users**, **connecting a cloud account**, creating **clusters**. The last two are later chapters; the rest is this one.

## 1.10 Creating an organization — the worked example

The hands-on flow introduces three surfaces you'll reuse: the create dialog, the **Update** window, and the **Audit Trail**.

1. **Organizations** → **Create Organization** → type the **Organization Name** → **Create**.
2. Ellipsis → **Update** → **Basic Info** tab → add a **Description** → **Save** (upper-right corner).
3. Open the **Terminate** tab (this is where organizations are deleted) → **Terminate** → **read the warning** → **Cancel**.
4. Ellipsis → **Audit Trail**: an **"Updated Organization"** entry for your change; open its ellipsis to inspect the details **in JSON**, including the **`description`** key you just typed.

> [!warning] Audit Trail scope
> Accessed from an **organization's** ellipsis menu, the Audit Trail shows **only operations performed on that Organization**.

> [!example] Empty organizations are normal — for now
> Freshly created organizations are **empty**: no cloud accounts, so **no clusters can be created in them yet**. The org is still essential preparation for cloud account connection and cluster creation.

## 1.11 NC2 users and roles

People enter through **My Nutanix**: NC2 users are added to your My Nutanix account and assigned roles. Two numbers and one naming trap define the landscape:

> [!important] The three-admin limit
> Signing up gives you **Account Administrator** permissions automatically — and you can add **two more** Account Admins to a single My Nutanix account, for a **total of three**.

> [!warning] Two role systems, similar names
> **My Nutanix and NC2 user roles are named differently and grant different permissions.** My Nutanix signup → *Account Administrator*; subscribing to NC2 → **Customer Administrator** in NC2. Don't mix the vocabularies in an exam answer.

New My Nutanix users come in via **SAML integration** (Active Directory, Okta, and others) with My Nutanix, or by **inviting specific users** to the NC2 console. The built-in **NC2 roles** attach to customers, organizations, and clusters:

| Scope | Role | What it can do |
|---|---|---|
| **Customer** | **Customer Administrator** | **Highest level of access** — creates and manages multiple organizations and clusters; can modify permissions for **all user roles** |
| **Customer** | **Customer Auditor** | **Read-only** at customer, organization, and account levels |
| **Customer** | **Customer Security Administrator** | Only **Audit Trail** and **Users** at the customer level; manages all authentication providers, configures **SAML2** providers/functions, manages users for organizations and accounts |
| **Organization** | **Organization Administrator** | Created only by a **Customer Administrator**; manages the organizations and accounts assigned to them |
| **Organization** | **Organization Auditor** | **Read-only** access to organizations and their clusters |
| **Organization** | **Organization Security Administrator** | Audit Trail and Users at the organization level; manages authentication providers, configures SAML2, manages users for organizations and accounts |
| **Cluster** | **Cluster Administrator** | Accesses and manages clusters assigned by the Organization or Customer administrator |
| **Cluster** | **Cluster Super Admin** | Can **open, close, or extend a Support Tunnel** for the Nutanix Support team |
| **Cluster** | **Cluster Auditor** | **Read-only** access to clusters in organizations |
| **Cluster** | **Cluster User** | Accesses clusters assigned by Cluster, Organization, or Customer Administrators |

**Where you invite from determines what you can grant**: users can be added from the Cluster, Organization, and Customer entities, and available roles vary — an **organization admin** must be invited from the **customer or organization** entity, a **customer auditor** only from the **customer** entity. Administrators can only **grant permissions based on their own access**: a Customer Administrator can assign any role to any cluster or organization under that customer; an Organization Administrator only for their organization and its clusters. The invitation is a two-task dance — an admin invites (Task 1), and **only the recipient** can accept it (Task 2).

> [!example] The course's invitation scenario
> Two users are added **as organization admins, from the Customer entity**, both using basic authentication — the highest sensible vantage point for granting org-scoped roles.

## 1.12 Authentication options — six ways in

NC2 supports six authentication options — the comparison matters because two have no Prism equivalent:

| Option | How it works | When you'd use it |
|---|---|---|
| **Username and password** | Simple local credentials, similar to the **local users** feature in Prism ([[Nutanix/ECA/07_Security\|ECA 07]]) | Small teams without a directory |
| **My Nutanix** | Each user needs a **My Nutanix account of their own** | Employees in the Nutanix ecosystem |
| **Google Authentication** | Federated Google identity | Google-standardized shops |
| **SAML2** | Enterprise SSO — **AD, Okta**, and others | Corporate identity integration |
| **API** | Programmatic access | Automation and tooling |
| **Secure Anonymous** | Creates **many users without email invitations or activation**, no identity provider integration | **Guest users** (clients or anonymous, not employees) and large groups for **training and certification tests** |

![[01_TRVXKjGCABmPVhbM_Qq0jzSirgms5XktO.jpg]]
*The NC2 authentication options and the Enforce Settings toggle.*

> [!important] Enforce Settings locks the levels below the customer
> With **Enforce Settings** enabled, authentication options are **locked for any entity lower in the hierarchy than a customer**. At the organization level every method is **greyed out** — you can still open the **Basic, My Nutanix, and Support** tabs and **invite users** to view or manage organizations, but **cannot enable new authentication methods**. Enable/disable happens only **at the customer level** while enforcement is on.

## 1.13 Secure Anonymous — guest access without an identity provider

**Secure Anonymous** mints users **without email invitations or activation**, with no identity provider integration — access for **guest users**: anyone who is not an employee and won't use NC2 regularly or frequently. The course exercises it end-to-end with one anonymous user holding **two roles** (Organization Auditor + Customer Auditor):

1. **Confirm enforcement** — **Organizations → ellipsis → Users**: the Authentication tab can't be changed (enforced at the customer level). Toggling **Enforce Settings** at the customer would relax this, but the **recommended practice is to configure authentication methods at the customer level**.
2. **Enable it** — **Customers → ellipsis → Users → Authentication** → toggle **Secure Anonymous** → **Save**; a new **Secure Anonymous** tab appears.
3. **Add a provider** — on that tab, **Add Provider**: a **Description**, **Token Duration** (the course sets **15 minutes**), then roles — **Organization Auditor** for the test organization (**Add**), **Customer Auditor** for the default customer — and **Save**.
4. **Generate tokens** — provider's ellipsis → **Playground** → toggle **Embed token in a URL** → **Generate Anonymous Tokens**.

> [!tip] The token is a URL
> With **Embed token in a URL** selected, the token is prefixed with `https://cloud.nutanix.com/#token=` — the copied URL opens the NC2 console directly, no login form.

The customer's **Audit Trail** records all three steps: **Updated customer authentication settings**, **Create anonymous access provider**, **Generate tokens** — each inspectable in JSON.

Logging in proves the roles behave exactly as §1.11's table promises. In a **private browser window**, paste the token URL, accept the **NUTANIX CLOUD SERVICES TERMS OF SERVICE** (**I Accept**), and you're in as **Anonymous User**:

- **My Profile → General** shows the two roles the provider defined: **Organization Auditor** and **Customer Auditor**.
- On **Organizations**, **Create Organization is greyed out** (hover: no permissions) and the org's **Update** is greyed out — Organization Auditor is **read-only**.
- On **Customers → Users**, the authentication options are **read-only** — Customer Auditor grants read access on customers only.

Log out from the user menu and close the private window.

## 1.14 Managing support authorization

The last question inverts the direction: *what can Nutanix Support do inside your estate?* The Nutanix Support team includes the **NC2 Specialists**: they can **view customer names, organization names, and cluster details**, but **cannot access these entities or make changes**. When you report an NC2 issue, a specialist may request **admin-level access to cluster entities** for troubleshooting — and **such requests are granted by default**.

Manage this under **Customers** (or Organizations) → ellipsis → **Users** → **Support** tab, in the **Support Authorization** section — three levels:

- **Full access to all organizations and accounts**
- **Full access, but without the ability to start sessions and manage users**
- **No access at all**

Below, **Authorized Nutanix Personnel** scopes access to individuals: **+ Add Personnel** → enter their email → **Save** grants full access **only to the support personnel you specified**.

> [!tip] Revoke when resolved
> After the issue is resolved, set Support Authorization to **No access** or **remove the specialist's email**; manually granted emails can be deleted at any time.

Two audit guarantees close the loop: the customer's Audit Trail records **"Updated customer support settings"** (JSON shows the personnel's email and access type), and —

> [!important] Specialist actions are logged
> **Any changes an NC2 specialist makes are logged in the NC2 audit trail** — default-granted access is never invisible access.

## Key takeaways

- **NC2 = core Nutanix HCI stack (AOS, AHV, Prism) on bare metal instances in public clouds** — a hybrid multicloud platform operated as a true single cloud, same data and management planes everywhere.
- **Use cases:** App Migration (no refactor/rewrite), Backup/DR (Elastic DR; expand only when needed), On-Demand/Burst — plus geographical expansion, datacenter consolidation, cloud native.
- **My Nutanix is mandatory** (company email only; MFA via Google Authenticator — default/recommended — or email). Workspaces group users and services for permissions, billing, administration; a **personal workspace can't be left, deleted, or transferred**.
- **Subscribe via** 30-day free trial, My Nutanix portal, or the Azure/AWS Marketplace; cost flavors — actual usage, upfront commitment, existing licenses.
- **Hierarchy: Customer (highest, auto-created, not manually creatable) → Organization (unique environments per department) → Cluster.** A cloud account added to a customer is inherited by new orgs **by default** — create orgs first for separate accounts.
- **Clusters tab** columns: name, org, cloud account/region, creation date, hosts, use case (**General Purpose/VDI**), status (**Running/Hibernated**); Azure adds a **Flow Gateway** section, AWS **Cloud Resources** and **Cluster Protect**.
- **Roles:** max **three Account Admins** per My Nutanix account; subscribing → **Customer Administrator**. Ten NC2 roles follow the Administrator/Auditor/Security Administrator pattern per entity, plus **Cluster Super Admin** (Support Tunnel) and **Cluster User**.
- **Authentication:** username/password, My Nutanix, Google, SAML2, API, **Secure Anonymous** (tokenized, invitation-free — `https://cloud.nutanix.com/#token=…`). **Enforce Settings** locks methods below the customer.
- **Support authorization** defaults to granting NC2 Specialists' admin-access requests; scope it full/partial/none or whitelist personnel by email — **every specialist change hits the audit trail**.

## Test yourself

1. **Nutanix Cloud Clusters (NC2) runs the core Nutanix HCI stack on _____________________.**
   - ☐ Bare metal servers on-prem.
   - ✅ **Bare metal instances in public clouds.**
   - ☐ Custom-built application servers in public clouds.
   - ☐ Virtual server instances in private clouds.

   *NC2 replicates the on-prem HCI software on bare metal instances in a cloud provider's datacenters, appearing as an ordinary AHV cluster.*

2. **Match the NC2 use cases with their advantages.**
   - ✅ **App Migration** → No need to refactor or rewrite apps.
   - ✅ **Backup** → Quickly recover business-critical workloads in case of a DR event.
   - ✅ **On-Demand/Burst Capacity** → Quickly provision additional resources in case of on-prem capacity constraints.

   *Straight from the use-case tabs: direct cloud integrations speed migration; the cloud cluster is a remote backup/replication site (Elastic DR); burst absorbs on-prem exhaustion via one management plane.*

3. **What is the purpose of an Organization in NC2?**
   - ✅ **To set up unique environments for different departments in your company.**
   - ☐ To view information about customers and clusters.
   - ☐ To access and manage the NC2 subscription for your organization.
   - ☐ To group users and services for permissions, billing, and administration of products and services.

   *Organizations segregate clusters per department (Dev/Test vs Prod). The last option defines a My Nutanix **workspace** — a deliberate distractor.*

4. **Which of the following is the highest business entity in the NC2 platform?**
   - ☐ Organization
   - ☐ Cluster
   - ✅ **Customer**

   *The customer — the My Nutanix account that subscribed — tops the hierarchy; orgs live under it, clusters inside orgs, and customers can't be manually created.*

5. **The __________________ authentication option in NC2 allows you to add users without needing to activate them or send email invitations.**
   - ☐ Google Authentication
   - ☐ SAML2
   - ✅ **Secure Anonymous**
   - ☐ API

   *Secure Anonymous mints tokenized users with no invitations, no activation, no identity provider — built for guests and training/certification groups.*

6. **Match the NC2 user roles with their descriptions.**
   - ✅ **Cluster Super Admin** → Open, close, or extend a Support Tunnel for the Nutanix Support team.
   - ✅ **Customer Administrator** → Create organizations and clusters. Manage all available entities and users.
   - ✅ **Organization Administrator** → Manage organizations and assigned accounts.

   *Each role matches its entity's scope: customer admin at the top, org admins managing what's assigned them, and the cluster super admin's privilege is the Support Tunnel.*

---

Next chapter: [[Nutanix/NC2A/02_Deploying_NC2_Azure|02 — Deploying NC2 on Azure]], where the planning gets real.
