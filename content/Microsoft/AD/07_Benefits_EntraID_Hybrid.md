---
tags: [windows, active-directory, entra-id, hybrid, sso, learning]
created: 2026-10-13
updated: 2026-11-24
source:
  - https://activedirectorypro.com/what-is-active-directory
  - https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect-v2
  - https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn
  - https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/harden-update-ad-fs-pingfederate
  - https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/cloud-sync-migration-faq
---

# 07 — Benefits, Entra ID & Hybrid Identity (PHS / PTA / Federation)

> Up: [[Microsoft/AD/AD|Active Directory index]] · Previous: [[Microsoft/AD/06_Management_Tools|06 — Management & diagnostic tools]]
> Related Azure deep dive: [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID|AZ-104 — Microsoft Entra ID]]

## 1. Why Centralize Identity in Active Directory?

1. **One identity per person:** 1,000 employees → create 1,000 accounts once in AD. Without AD, you would manage local SAM accounts (`lusrmgr.msc`) separately on every workstation, file server, and application server.
2. **Role-based permissions (`AGDLP`):** Grant permissions to groups (`G_Accounting`), never individuals. Onboarding, offboarding, or role transfers become a single group-membership update.
3. **Centralized security baselines (`GPO`):** Enforce password policies, Kerberos settings, firewall rules, [[Microsoft/FsLogix/FsLogix|FSLogix]], and [[Microsoft/AppLocker/AppLocker|AppLocker]] across thousands of servers from one console.

![[active-directory-benefits-1a.webp]]

![[active-directory-benefits-2.webp]]

---

## 2. On-Premises AD DS vs. Microsoft Entra ID (Formerly Azure AD)

**Microsoft Entra ID** is Microsoft's cloud-native identity and access management service for Microsoft 365, Azure resources, and modern SaaS apps. While it solves the same two verbs (**Authenticate** + **Authorize**), its protocols and structure are completely different from on-prem AD DS:

| Dimension | **Active Directory (AD DS)** | **Microsoft Entra ID** |
|---|---|---|
| **Primary network scope** | Corporate LAN / VPN / Datacenter | Internet / Cloud-first |
| **Authentication protocols** | **Kerberos (`88`)**, NTLM | **OIDC / OAuth 2.0**, **SAML 2.0**, WS-Federation (HTTPS `443`) |
| **Directory query protocol** | **LDAP / LDAPS (`389` / `636`)** | **Microsoft Graph REST API (`https://graph.microsoft.com`)** |
| **Hierarchy & structure** | Forests → Trees → Domains → **Nested OUs** | Flat **Tenant** (Users, Groups, Administrative Units — no OUs!) |
| **Policy & device management** | **Group Policy Objects (GPOs)** | **Conditional Access** + **Microsoft Intune (MDM)** |
| **Domain join for VMs/PCs** | Classic AD Domain Join | **Entra ID Joined** or **Hybrid Entra ID Joined** |

![[local-to-azure-ad.webp]]

---

## 3. Hybrid Identity: How Entra Connect Syncs On-Prem AD to Entra ID

Most enterprises run **Hybrid Identity**: on-premises **AD DS remains the authoritative source of truth** for users and groups, and **Microsoft Entra Connect** (or **Entra Cloud Sync**) synchronizes objects every **30 minutes** to Microsoft Entra ID so users have a single identity (`userPrincipalName`) across both on-prem VDI/SMB shares and cloud M365/Azure apps.

> [!important] 2026 transition — Microsoft Entra Cloud Sync
> Microsoft's cloud-native successor path for Entra Connect Sync is **Microsoft Entra Cloud Sync**. Migration is being rolled out in phases, and the deadline is **tenant-specific**: follow the date in your organization's Microsoft notification rather than assuming one universal migration date.
> If you remain on **Microsoft Entra Connect Sync**, upgrade to **2.6.84.0 or later** and configure **application-based authentication by 7 April 2027**. Otherwise, all Connect Sync synchronization services will fail when the service change takes effect. Cloud Sync is the recommended path where its [supported scenarios](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide) meet your requirements; see the official [migration FAQ](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/cloud-sync-migration-faq) and [Connect Sync hardening notice](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/harden-update-ad-fs-pingfederate).

![[azure-active-directory-2a.webp]]

### Choosing the Hybrid Authentication Method in Entra Connect

| Authentication Method | How Sign-In Works | Pros & Cons |
|---|---|---|
| **1. Password Hash Synchronization (PHS) (Microsoft Recommended Default)** | Entra Connect extracts the on-prem NTLM password hash, hashes it again with **1,000 iterations of PBKDF2-HMAC-SHA256** + per-user salt, and syncs that hash-of-a-hash to Entra ID. Cloud sign-in is validated **100% in the cloud**. | **Zero on-prem dependency at sign-in:** Users can still sign into M365/Azure even if your datacenter WAN or on-prem DCs go offline! Required for *Leaked Credentials Detection*. |
| **2. Pass-Through Authentication (PTA)** | No password hashes are stored in the cloud. When a user types their password into the Entra ID login page, Entra encrypts it onto a queue read by lightweight on-prem **PTA Agents**, which validate it directly against a local DC. | Enforces on-prem AD account lockouts/logon hours immediately without deploying AD FS, **but** cloud sign-in fails if all on-prem PTA agents/DCs are unreachable. |
| **3. Federation (AD FS / Ping / Okta)** | Entra ID redirects the browser to your on-prem Federation Server (`sts.company.com`), which authenticates the user and issues a signed SAML token back to Entra ID. | Supports legacy on-prem smart cards / 3rd-party MFA, but high infrastructure overhead (AD FS + Web Application Proxy farm becomes a Tier-0 single point of failure). |

*(Both PHS and PTA can be paired with **Seamless Single Sign-On**, which uses Kerberos tickets against the `AZUREADSSOACC$` computer account in on-prem AD so users on corporate domain-joined machines never have to type their password into a browser.)*

---

## 4. Device Identity States (And Where Citrix FAS Fits)

| Device State | Joined To | Typical Use Case |
|---|---|---|
| **1. AD Joined (On-Premises)** | On-prem AD DS only | Classic datacenter servers, PVS/MCS VDAs in legacy domains |
| **2. Entra ID Joined** | Cloud Entra ID only | Cloud-native laptops managed by Intune, cloud-only Azure Virtual Desktop (AVD) hosts |
| **3. Hybrid Entra ID Joined** | **Both** on-prem AD DS **and** registered as a device in Entra ID | Enterprise laptops and modern VDI session hosts that need both on-prem GPOs/Kerberos and cloud Conditional Access compliance |

> [!tip] How Hybrid Identity Connects to Citrix FAS
> When a user signs in to Citrix Workspace / Gateway using **Entra ID (SAML / OIDC + Conditional Access MFA)**, Citrix receives a cloud SAML assertion — **not** the user's on-prem AD password. To log that user smoothly into an on-premises **AD-joined VDA**, **[[Citrix/FAS|Citrix Federated Authentication Service (FAS)]]** mints a short-lived smart-card certificate mapped to the user's UPN so the VDA can complete a native Kerberos smart-card logon against on-prem AD DS!
