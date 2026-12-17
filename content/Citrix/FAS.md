---
tags: [citrix, fas, authentication, sso, certificates, learning]
created: 2026-10-14
updated: 2026-12-17
source:
  - https://docs.citrix.com/en-us/federated-authentication-service/federated-authentication-service.pdf
  - https://docs.citrix.com/en-us/federated-authentication-service/2212/install-configure.html
  - https://docs.citrix.com/en-us/federated-authentication-service/2212/deployment-architectures.html
  - https://docs.citrix.com/en-us/federated-authentication-service/2507-ltsr/federated-authentication-service.pdf
  - https://docs.citrix.com/en-us/citrix-daas/install-configure/session-authentication/fas
  - https://docs.citrix.com/en-us/storefront/current-release/stores/settings/fas.html
  - https://docs.citrix.com/en-us/citrix-cloud/citrix-cloud-management/identity-access-management/add-admins
---

# Citrix Federated Authentication Service (FAS)

> Up: [[Citrix/Citrix|Citrix & VDI Architecture Hub]]

Citrix **Federated Authentication Service** bridges a modern identity provider to a Windows domain logon. It "dynamically issues certificates for users, allowing them to log on to an Active Directory environment **as if they had a smart card**", so a user who authenticated to Citrix with **SAML** (or OIDC) — an identity flow that never gives the front end a Windows password — still gets a seamless, single sign-on session on a **domain-joined** VDA.

The problem it solves in one sentence: *the gateway/IdP can prove who the user is, but the Windows session still needs a domain credential — and there is no password to hand over.*

## Where the components sit

```text
  browser / Workspace app
        │  SAML / OIDC
        ▼
  ┌────────────────────┐        ┌──────────────────────────────┐
  │ Citrix Gateway /   │        │  StoreFront  or  Workspace   │  ← trusted to request certs
  │ Workspace (IdP)    │───────►│  (access tier)                │
  └────────────────────┘        └──────────────┬───────────────┘
                                                 │ request a certificate for the user
                                                 ▼
  Active Directory  ◄────  ┌───────────────────────────────┐  ──►  Microsoft Enterprise CA
  (user, groups, VDA)      │  FAS server(s)                 │       (AD CS, publishes
                           │  rules + embedded cert store   │        Citrix_SmartcardLogon)
                           └──────────────┬────────────────┘
                                          │ ticket redeemed at logon
                                          ▼
                              Delivery Controller ──► VDA (domain-joined session host)
```

| Component | Role |
|---|---|
| **FAS server** | The privileged service that issues user certificates and the logon tickets. Treated as security-sensitive — Citrix recommends a dedicated server, secured like a domain controller or CA. |
| **Microsoft Enterprise CA (AD CS)** | Issues the certificates FAS requests. Must publish the Citrix certificate templates. |
| **Active Directory** | Users, groups, VDA machine accounts; also the directory FAS rules reference. |
| **StoreFront / Workspace** | The trusted component that asks FAS for a certificate when a user requests access. |
| **Delivery Controller + VDA** | The VDA redeems the FAS ticket and performs a smart-card-style logon. |

## Certificate-per-user and how the private key is protected

- FAS issues a certificate **per user** (per logon/launch), using the **`Citrix_SmartcardLogon`** template. By default the certificate is valid for **one week**.
- The certificate and its **private key are held only by FAS**, in an **embedded database on the FAS server**. They are not handed to the user, and they are not stored on the VDA.
- Because only FAS has the private key, the VDA cannot sign anything itself: **the VDA sends each signing and decryption operation it needs to FAS**, which performs it on the user's behalf. This is what keeps the key off the session host.
- FAS itself holds one long-lived **authorization certificate** (the *Registration Authority* / *Request Agent* certificate, EKU "Certificate Request Agent") that lets it request user certificates autonomously. Issuing that certificate is a deliberate, administrator-approved step (the request appears as *pending* in the CA until a CA administrator issues it).

Citrix provides three templates, deployed by the FAS console into AD:

- `Citrix_RegistrationAuthority_ManualAuthorization` — short-lived, bootstraps the authorization.
- `Citrix_RegistrationAuthority` — the long-lived RA certificate stored by FAS.
- `Citrix_SmartcardLogon` — the per-user certificate used to log on to VDAs.

## The SSO flow, step by step

1. The user opens the store / Workspace and authenticates to the **IdP** (typically SAML at the gateway, or an OIDC provider).
2. The access tier, which is a **trusted** party to FAS, asks FAS for a certificate on behalf of that user.
3. FAS requests the certificate from the **CA** (using the RA certificate and the `Citrix_SmartcardLogon` template), retrieves it, and stores it in its embedded database.
4. FAS grants a **ticket** that allows **a single** Citrix session to authenticate with that certificate.
5. The Delivery Controller brokers the session; the **VDA connects to FAS and redeems the ticket**.
6. The VDA performs the logon with the certificate, and the domain sees it as a **standard smart-card logon**. Every signing/decryption step is proxied back to FAS, which alone holds the key.
7. If the user reconnects or relaunches, the cycle repeats (a new/refreshed certificate and ticket).

## Why a FAS certificate *permission* is granted to an AD group

FAS does not hand out certificates to anyone who asks. Each FAS **rule** carries an **Access control** list: "the list of trusted StoreFront server machines that are authorized to request certificates for logon or reconnection of users", and **the ACL entries can be individual AD objects *or groups***.

So the "certificate permission" is, concretely, the rule's ACL that authorises a caller to request/redeem certificates. Granting it to an **AD group** rather than to individual machines or accounts is simply good practice:

- Membership becomes the access control, so adding or removing a trusted server is a group-membership change, not a FAS rule edit.
- It keeps the FAS configuration stable while the set of trusted callers changes.
- It matches how the rest of the Citrix/Windows estate is administered (group-based entitlement).

Two points that surprise people:

- **The default permission denies everything.** The rule's default "Assert Identity" permission allows nothing, so you must explicitly allow the trusted callers.
- **Citrix Cloud–connected FAS ignores the StoreFront ACL.** Citrix states that when a rule is used by Citrix Cloud, "the StoreFront access permissions are ignored" — the **Cloud rule** governs cloud assertions instead. The same rule can still be used by an on-premises StoreFront, where the ACL *is* enforced.

Separately, **who may administer FAS** is governed by the **local Administrators group** on the FAS server (FAS provides mutually-authenticated Kerberos remote administration), and — in a Citrix Cloud context — the FAS server itself is registered into a **resource location**, with the Citrix Cloud administrator permissions controlling who can manage resource locations. Keep the two ideas distinct: *who may manage FAS* (local admins / cloud admins) versus *who may request certificates* (the rule ACL / Cloud rule).

## How it differs from plain MFA

MFA and FAS are often mentioned together, but they do different jobs:

| | MFA | FAS |
|---|---|---|
| Purpose | Strengthen *proof of identity* to the front end (gateway/IdP) | Turn that identity into a **domain credential** the VDA can use |
| Gives the session a Windows credential? | No | **Yes** — a short-lived user certificate used for smart-card logon |
| Where it applies | Authentication at the access tier | Logon inside the VDA session |
| Relationship | Can be (and often is) the identity flow FAS then brokered | Complements MFA; does not replace it |

So FAS is not "MFA for Citrix" — it is the **binding layer** that lets a non-password MFA/SAML identity log on to a domain-joined Windows session without a second credential prompt.

## Deployment notes worth knowing

- **HA and scale:** multiple FAS servers can share the load and fail over; multiple CAs can be configured for failover/load-balancing; user certificates can be **pre-generated** to cut logon latency.
- **Configuration:** the FAS console walks through deploying templates, setting up the CA, authorising FAS, and creating rules; advanced options use the FAS PowerShell module. **Group Policy** (the FAS ADMX template) points VDAs and StoreFront at the list of FAS servers.
- **StoreFront behaviour:** once FAS is enabled for a store, it handles SSO "always", even for authentication methods where StoreFront *did* receive a password. A store can be configured to **fall back to username/password** if no FAS server is available.
- **In-session use** is off by default (recommended): the certificate is used for logon/reconnection only, not exposed to applications in the session. Most environments get in-session resource access via Kerberos SSO instead.
- **Citrix Cloud:** FAS can be connected to Citrix Cloud (registered into a resource location) and can serve cloud *and* on-premises launches at the same time.
- **Versioning:** FAS is versioned alongside Citrix Virtual Apps and Desktops (LTSR and Current Release lines); the latest LTSR line referenced in the documentation at the time of writing is **2607 LTSR**.

> [!warning] FAS is a privileged component — treat it like a CA
> A FAS server can mint smart-card logon certificates for domain users. Compromise of FAS is comparable to compromise of the certificate authority. Citrix recommends a dedicated server secured like a DC/CA, careful control of the rule ACLs and the RA certificate, and monitoring. It is also latency-sensitive at logon, so network placement and HA matter.

