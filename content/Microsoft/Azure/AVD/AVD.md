---
tags: [azure, avd, virtual-desktop, learning]
created: 2026-11-04
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/overview
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/terminology
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/diagnostics-log-analytics
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/network-connectivity
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/autoscale-scaling-plan
  - https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-overview
---

# Azure Virtual Desktop (AVD)

> Up: [[Microsoft/Azure/Azure|Microsoft Azure Hub]] · Related: [[Citrix/Citrix|Citrix & VDI Hub]] · [[Microsoft/Azure/AZ-104/AZ-104|AZ-104]] · [[Microsoft/FsLogix/FsLogix|FSLogix]] · [[DevOps/DevOps|DevOps & IaC Hub]]

AVD is Microsoft's desktop-and-app streaming service. The part that brokers connections — the web client, the gateway, the session directory, the diagnostics pipeline — is run by Microsoft. The part that actually executes the user's session — the session host VMs, the images, the storage, the network — runs in your Azure subscription.

That split is the whole product. It is why a team can offer Windows desktops without operating RD Connection Brokers, RD Gateways, RD Web Access, or a Citrix Delivery Controller: those roles exist, but Microsoft operates them.

## The stack in one picture

![[Microsoft/Azure/AVD/images/avd-control-vs-data-plane-networking.jpg]]

## Core ideas in 30 seconds

| Term | Meaning |
|---|---|
| **Host pool** | The group of session hosts that serve the same desktops/apps. The unit that users are *not* assigned to directly, and the unit that diagnostics and scaling are configured on. |
| **Application group** | The logical app collection — a **Desktop** app group (full desktop) or a **RemoteApp** group (published apps). This is where **entitlements** (role assignments) live. |
| **Workspace** | The grouping shown to the user in the client. It aggregates one or more application groups into a feed. |
| **Session host** | A VM with the AVD agent and agent boot loader installed, registered into exactly one host pool. |
| **Pooled vs personal** | Pooled = many users share hosts, sessions are load-balanced. Personal = one user is pinned to one host (often paired with Personal Scaling Plans & Start VM on Connect). |
| **Reverse Connect & Shortpath** | Outbound-only `TCP 443` broker tunnel (zero inbound port `3389`) optionally upgraded to direct **UDP** via Managed Networks (`3390`) or public **STUN (`3478`) / TURN**. |
| **`Desktop Virtualization User`** | The built-in Azure RBAC role that grants "may connect through this application group" (`useApplications/action`). Assigned on the **application group**, not on the VM. |
| **`WVDConnections`** | The Log Analytics table that records connection state transitions when host-pool diagnostics are enabled. |

## Why the design exists

| Alternative | Why AVD does it differently |
|---|---|
| Self-hosted RDS | You run the broker, gateway and web roles, patch them, and size them for peak. AVD removes that tier entirely. |
| Citrix / VMware Horizon | Those products own the brokering layer and add their own value (HDX, policies, app layering). AVD competes by being native to Azure identity, RBAC and monitoring. |
| Plain VMs + RDP | No broker, no feed, no load balancing, no central entitlement model. Every user needs to know a hostname and open port `3389`. |

The tradeoff AVD accepts: control-plane behaviour is Microsoft's, so the only way to observe a session is through the **diagnostic settings** you configure per host pool (and custom DCE/DCR telemetry pipelines).

## Full Study Path (From Scratch — Notes 01–07)

Read these seven chapters in order to build complete AVD mastery from first principles through Confidential VMs and Entra Kerberos storage:

| # | Note | Core Question Answered |
|---|---|---|
| 1 | [[01_AVD_Architecture_And_Access\|01 — Architecture, host pools and the access chain]] | *Who is allowed to connect, and through which AVD objects?* |
| 2 | [[02_Monitoring_WVDConnections_And_Log_Analytics\|02 — Monitoring: diagnostics, WVDConnections, DCE/DCR & Log Analytics]] | *How do host-pool diagnostics, AMA, and DCE/DCR telemetry reach Log Analytics?* |
| 3 | [[03_Counting_Users_Concurrency_And_Entitlement\|03 — Counting users: named, unique, concurrent]] | *What do the three user KPIs actually measure, and how does the sweep-line algorithm avoid double-counting?* |
| 4 | [[04_Networking_Reverse_Connect_Shortpath_And_Private_Link\|04 — Networking: Reverse Connect, RDP Shortpath & Private Link]] | *How do users connect without inbound firewall ports, when does UDP kick in, and how does Private Link isolate the control plane?* |
| 5 | [[05_Scaling_Plans_Session_Host_Lifecycle_And_Teams_VDI\|05 — Scaling plans, host lifecycle & Teams VDI]] | *How do Pooled & Personal Scaling Plans cut compute cost, how does `RDAgent` register, and how is Teams offloaded?* |
| 6 | [[06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM\|06 — Storage: FSLogix, Azure Files, Entra Kerberos & OneDrive KFM]] | *How do Entra-joined hosts mount FSLogix profiles via Entra Kerberos on Provisioned v2 SSD without DCs, and why keep user files in OneDrive KFM?* |
| 7 | [[07_Confidential_VMs_Key_Vault_HSM_And_Disk_Encryption_Sets\|07 — Confidential VMs, Key Vault HSM & Disk Encryption Sets]] | *How do AMD SEV-SNP, vTPM, HSM-backed CMKs, and the Confidential VM Orchestrator protect memory and disks?* |

## Check yourself

1. A user says "I can see the desktop icon but connecting fails". Which two objects would you inspect first, and why is the VM itself the *last* place to look? ✅ **Check (1) RBAC entitlement (`Desktop Virtualization User`) & `AssignedUser` state, and (2) Session Host AVD agent registration & Host Pool `MaxSessionLimit` / Drain Mode — before digging into the guest OS.**
2. Why can a host pool have perfect diagnostics enabled and still show no session history for last month? ✅ **Either interactive workspace retention expired (< 30 days), the diagnostic setting was only enabled recently, or permissions are missing on the Log Analytics workspace itself.**
3. What is the difference between being *entitled* to a desktop and being *counted* as a unique user? ✅ **Entitlement (`NamedUsers`) measures RBAC role assignment potential; `UniqueUsers` counts distinct identities who actually opened a session during the period.**
