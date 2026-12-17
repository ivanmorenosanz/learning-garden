---
tags: [app-v, lifecycle, support-policy, deprecation, learning]
created: 2026-10-14
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-support-policy
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-for-windows
  - https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/app-v/appv-supported-configurations
  - https://learn.microsoft.com/en-us/lifecycle/announcements/mdop-extended
  - https://learn.microsoft.com/en-us/lifecycle/products/microsoft-application-virtualization-50
  - https://learn.microsoft.com/en-us/lifecycle/products/microsoft-application-virtualization-51
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview
  - https://learn.microsoft.com/en-us/lifecycle/policies/fixed
---

# 03 — Lifecycle & support policy

> Up: [[App-V|App-V index]]

App-V's support story is unusually easy to get wrong, because there are **three different products** sharing the name and one of them moved during 2026. This note separates them and records the dates with sources.

## The three things called "App-V"

| Component | Where it comes from | Lifecycle status (as documented 2026-10) |
|---|---|---|
| **App-V client** (desktop) | In-box in Windows 10 version 1607+ / Windows 11 **Enterprise and Education** | **Follows the lifecycle of its Windows version**; *not* deprecated |
| **App-V RDS client** | In-box in Windows Server 2016+ | Follows the Windows Server version lifecycle |
| **App-V sequencer** | Windows ADK | **Follows its Windows version's lifecycle**; *not* deprecated |
| **App-V server components** (Management, Publishing, Reporting, optionally Streaming) | MDOP / App-V server installer, on customer servers + SQL | **Fixed extended support through October 9, 2029** |
| **MDOP as a suite** (which bundled App-V 5.0/5.1) | MDOP subscription | **End of extended support April 14, 2026** |

The practical reading: the *client* is effectively an OS feature today, the *servers* are the part being wound down, and the *suite* date (April 2026) is not the same thing as the server date.

## What "fixed extended support" means

Microsoft's Fixed Lifecycle Policy has two phases. In **mainstream support** the product gets features, security and non-security fixes; in **extended support** it keeps receiving security updates and support, but **Microsoft will not accept requests for design changes or new features**. "Fixed extended support" therefore means *stable, security-maintained, frozen*. That is a fine state for a delivery mechanism whose format is not changing — and a reason not to build new strategy on it.

## The end-of-support dates, dated

| Date | Event | Source |
|---|---|---|
| **2019-09-13** | Microsoft standardises all MDOP tools on a single end-of-support date | MDOP extended-support announcement |
| **2023-01-10** | App-V 5.0/5.1 original end of extended support (later extended) | Lifecycle pages for App-V 5.0 / 5.1 |
| **2026-04-14** | **End of extended support for MDOP as a suite** (App-V 5.0/5.1, AGPM, DaRT, MBAM, UE-V) | MDOP extended-support announcement; App-V 5.0/5.1 lifecycle pages |
| **2026-10-05** | Current App-V support-policy page: client & sequencer follow the Windows lifecycle (not deprecated); **server in fixed extended support through October 9, 2029**; "Should I migrate away from App-V? **Yes**" | App-V in Windows support policy |
| **2029-10-09** | Documented end of fixed extended support for the App-V **server** | App-V in Windows support policy |

> [!warning] The FAQ answer changed during 2026 — quote it with a date
> An earlier version of the FAQ said the **server components were "still deprecated" and support would end in April 2026**, and that only the client and sequencer had moved to fixed extended support.
>
> Microsoft's page as of **2026-10-05** says the client/sequencer follow the Windows lifecycle and the **server is in fixed extended support through 2029**. If you publish the support statement anywhere, attach the retrieval date — the two are not contradictory, they are two revisions of the same page.

## Supported configurations (what runs where)

From the App-V "in Windows" supported-configurations page:

- **App-V client**: Windows 10/11 Enterprise and Education, enabled via GPO or PowerShell. In-box since Windows 10 1607; no longer an MDOP component.
- **App-V RDS client**: Windows Server 2016 Standard/Datacenter and later.
- **Sequencer**: part of the Windows ADK; use the ADK recommended for your OS version.
- **App-V server**: installable on Windows Server 2008 R2 SP1 (ESU) or later, but **not** on Server Core, **not** on a domain controller, and **not** with SQL Express. The management server role must not be co-located with Remote Desktop Services.

## Why organisations migrate away

The server product is no longer in active development, so the direction of travel is away from a self-hosted App-V server. The documented alternatives:

| Path | What changes |
|---|---|
| **MSIX** | Repackage to the modern Windows app package format; managed by Intune/ConfigMgr. A feature-by-feature App-V↔MSIX comparison is published by Microsoft. |
| **App-V app attach** (Azure Virtual Desktop) | Keeps existing `.appv` packages; attaches them to an AVD session dynamically instead of installing them. No App-V server required. |
| **MSIX app attach** | Same AVD model, MSIX packages. |
| **Third-party servers** | Non-Microsoft publishing/streaming products can serve existing App-V packages. |

Note the nuance: if the current feature set works, Microsoft does **not** require an immediate migration — but "development is constrained to bugs and security fixes, not new features", and the stated answer to "should I migrate?" is now yes. That is the tension to explain to a stakeholder: *nothing breaks on a date; the platform simply stops improving.*

> [!warning] Do not conflate the three dates
> The frequently-quoted "April 2026" is the **MDOP suite** date. It is *not* the in-box client's date (which tracks Windows) and *no longer* the server date (October 9, 2029). Any exception or risk statement should say which of the three it means.

