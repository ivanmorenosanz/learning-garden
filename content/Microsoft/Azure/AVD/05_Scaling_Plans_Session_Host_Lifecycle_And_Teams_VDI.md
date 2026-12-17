---
tags: [azure, avd, scaling-plans, session-host, teams, licensing, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/autoscale-scaling-plan
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/start-vm-on-connect
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/teams-on-avd
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/licensing
---

# 05 — Scaling plans, host lifecycle & Teams VDI

> Up: [[AVD|Azure Virtual Desktop index]] · Prev: [[04_Networking_Reverse_Connect_Shortpath_And_Private_Link|04 — Networking: Reverse Connect, RDP Shortpath & Private Link]] · Next: [[06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM|06 — Storage: FSLogix, Azure Files, Entra Kerberos & OneDrive KFM]]

In [[04_Networking_Reverse_Connect_Shortpath_And_Private_Link|Chapter 04]] you connected users safely to session hosts. Now we look at **day-2 operations**: how to stop paying Azure compute for empty desktops overnight, how the AVD agent keeps hosts registered, how users are licensed, and why Microsoft Teams needs special media offloading in VDI.

---

## 5.1 Scaling plans: Pooled vs. Personal automation

Azure bills VM compute (`CPU + RAM`) by the second while a VM is **Running** — even at 0% CPU. Only when a VM is **Deallocated** (not merely Windows "Shut down / Stopped") does Azure stop charging for compute, leaving only managed disk storage charges.

**AVD Autoscale Scaling Plans** automate VM start/stop schedules natively in the AVD control plane using the **`Desktop Virtualization Power On Off Contributor`** RBAC role assigned to the Windows Virtual Desktop service principal on your subscription. Depending on the host pool type, Autoscale uses two completely different strategies:

| Dimension | Pooled Scaling Plan | Personal Scaling Plan |
|---|---|---|
| **Core mechanism** | Capacity buffer across interchangeable hosts based on four daily phases (**Ramp-up → Peak → Ramp-down → Off-peak**) | Tracks **owner session state** per individual pinned VM (**Sign-in / Disconnect / Idle**) |
| **Load balancing** | Typically **`BreadthFirst`** during Ramp-up (spread morning logins), **`DepthFirst`** during Peak/Ramp-down (pack sessions so empty hosts can drain & deallocate!) | Not applicable — 1 user = 1 fixed VM |
| **Shutdown behavior** | Enables **Drain Mode**, waits optional grace period, optionally sends logoff notification & forces logoff during Off-peak, then deallocates | After configurable **Idle** or **Disconnected** delay, chooses **Deallocate** or **Hibernate** (saving RAM state cleanly!) |
| **Wake-up trigger** | Pre-boots minimum % of hosts (`Minimum percentage of hosts`) before 08:00 login storm; scales dynamically via capacity threshold % | Relies on **Start VM on Connect** — the AVD Broker powers on the deallocated/hibernated VM automatically when the user clicks the icon (~1–2 min cold start) |
| **Why it exists** | Prevents 20 VMs sitting empty at night while still guaranteeing morning login headroom | Cuts personal 1:1 desktop compute cost by 60–70% overnight without requiring custom PowerShell runbooks |

> [!important] Custom maintenance-window wrappers vs. native Scaling Plans
> Some enterprises pair personal scaling plans (for daily user idle shutdown) with a separate scheduled maintenance script that powers hosts *back on* for overnight Windows Update / SCCM patching waves using **Even / Uneven VM numbering**, so half the personal fleet patches without interrupting everyone at once.

---

## 5.2 Session host lifecycle: Agents, Drain Mode & redeploy vs. patch

Unlike traditional servers upgraded in place forever, healthy AVD fleets treat **pooled session hosts as disposable** and only patch **personal hosts** in place (or reimage cleanly).

### Inside the session host: two Windows services
Every AVD VM runs two Microsoft services installed during deployment (or golden image capture):

1. **Remote Desktop Agent Boot Loader (`RDAgentBootLoader`):** Lightweight watchdog service that always starts first, checks for updates, downloads the latest AVD Agent binary from Microsoft automatically, and starts the main agent.
2. **Remote Desktop Infrastructure Agent (`RDAgent`):** Registers the host with its Host Pool (using a time-limited **registration token** good for 1–27 hours at initial join), maintains the reverse-connect control channel, and accepts broker instructions.

> [!warning] Golden image rule: NEVER capture an already-registered agent
> If you install `RDAgent` into a Packer golden image with an active registration key, or capture a host whose `HKLM\SOFTWARE\Microsoft\RDInfraAgent\IsRegistered` registry value is `1`, cloned VMs will fail or overwrite the template's registration identity in the host pool! Always install the agent in golden images **unregistered** (using `REGISTRATIONTOKEN=""` or wiping registration keys before Sysprep), and pass a fresh host-pool registration token only when each session host boots from the template.

### Drain Mode vs. Maintenance
- Setting **`AllowNewSessions = $false`** (**Drain Mode** in the portal) stops the Broker from assigning *new* user connections to that host while allowing existing logged-on users to finish their work cleanly.
- To update pooled session hosts without downtime: enable Drain Mode on old hosts (or deploy a side-by-side batch of new hosts from a newer Azure Compute Gallery image version), let active users log off naturally at end of day, and delete the drained VMs cleanly via Terraform/Bicep.

---

## 5.3 Management & Identity: Entra ID Joined vs. Hybrid AD Joined

How a session host joins identity determines how you manage OS policies and authentication:

| Factor | Hybrid Entra ID Joined (AD DS + Entra) | Cloud-Only Microsoft Entra ID Joined |
|---|---|---|
| **Domain Controller needed?** | Yes — requires line-of-sight to AD DCs over VNet peering / VPN | **No DC required** on the VM |
| **OS Policy Engine** | Traditional **Group Policy (GPO)** + optional Co-management | **Microsoft Intune MDM** (Settings Catalog, Remediation scripts) |
| **Machine vs. User Policies** | Computer & User GPOs (`Loopback Processing` in VDI!) | `HKLM` device policies (shared hosts) + `HKCU` targeted user policies |
| **Single Sign-On (SSO)** | Kerberos / Entra Hybrid PRT | Native **Entra ID SSO** (`targetisaadjoined:i:1` in RDP properties, zero extra password prompt!) |
| **SMB / FSLogix Auth** | Native on-prem AD Kerberos | **Microsoft Entra Kerberos** (see [[06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM|Chapter 06]]) |

> [!tip] Watch the `targetisaadjoined:i:1` RDP property
> If users logging into a Microsoft Entra ID joined session host receive a second Windows username/password prompt *inside* the RDP window, check two things: (1) the Host Pool's custom RDP properties enable Entra SSO (`enablerdsaadauth:i:1` / `targetisaadjoined:i:1`), and (2) the client OS + Windows App support modern Entra token forwarding.

---

## 5.4 AVD Licensing & New Teams VDI Optimization

### Access Rights (Licensing)
Microsoft splits AVD entitlement by who uses the desktop:
- **Internal Employees:** Covered if the user already holds an eligible OS/M365 license (**Windows 10/11 Enterprise E3/E5**, **Microsoft 365 E3/E5/F3/Business Premium**, or Windows VDA). You pay **only** for Azure VM compute, disks, and networking — zero extra AVD broker fee.
- **External Users (Contractors / Partners / B2B Guests):** Commercial external access (where users do not bring an M365/Windows Enterprise license) uses **AVD Per-User Access Pricing** (a monthly per-user Azure meter assigned to the host pool or app group).

### New Microsoft Teams on AVD (WebRTC Media Offloading)
If you install standard consumer Teams inside a VDI VM without VDI media redirection, every video call compresses, decodes, mixes, and re-encodes high-bitrate video **inside the shared session host VM** — pinning host CPU to 100% and hairpinning audio through Azure and back!

**AVD Media Optimization (WebRTC Redirector + SlimCore)** solves this:
1. Install the **Remote Desktop WebRTC Redirector Service** (`MsRdcWebRTCSvc`) inside the golden image (and set `HKLM\SOFTWARE\Microsoft\Teams\IsWVDEnvironment = 1`).
2. Install the New **Microsoft Teams** MSIX / bootstrapper (`teamsbootstrapper.exe -p`).
3. At runtime, Teams on the session host offloads audio and video capture/encoding directly to the **user's local Windows App endpoint** via a WebRTC virtual channel — dropping session-host CPU by >70% and cutting audio latency cleanly.

---

## Key takeaways

- Always **Deallocate** (or Hibernate) AVD VMs to stop compute billing; plain guest OS shutdown stays billed. **Personal Scaling Plans** + **Start VM on Connect** automate this for 1:1 pools, while **Pooled Scaling Plans** pack users (`DepthFirst`) during ramp-down to drain hosts safely.
- **`RDAgentBootLoader`** updates **`RDAgent`** automatically; always keep golden images **unregistered** before capture so clones never collide on one host identity.
- Pure **Entra-joined AVD hosts** eliminate Domain Controllers, rely on **Intune MDM** instead of GPOs, and provide native **Entra ID SSO**.
- **Teams VDI Media Optimization** (`IsWVDEnvironment = 1` + WebRTC Redirector / SlimCore) is mandatory to keep voice/video off the VM CPU.

## Test yourself

1. A pooled scaling plan switches from `BreadthFirst` in the morning to `DepthFirst` at 17:00 during Ramp-down. Why? ✅ **Morning `BreadthFirst` spreads login storms evenly across booted hosts; evening `DepthFirst` packs remaining new sessions onto fewer hosts so idle hosts reach 0 sessions, enter Drain Mode, and can be deallocated cleanly.**
2. An operator runs `Stop-Computer` inside Windows on a personal AVD VM over RDP. Did Azure compute charges stop? ✅ **No! An OS-initiated shutdown puts the VM in `Stopped` (compute still allocated & billed), NOT `Stopped (Deallocated)` — only an Azure deallocate/scaling plan stops compute billing.**
3. Why must a Packer golden image capture `RDAgent` *without* registering it to a Host Pool? ✅ **Cloning a registered host copies its host-pool identity keys (`IsRegistered`), causing every provisioned VM to conflict or fail registration.**

Next chapter: we tackle the trickiest architectural puzzle in cloud-native VDI — where user profiles and files live on Azure Files and how Microsoft Entra Kerberos replaces domain controllers in [[06_Storage_FSLogix_Entra_Kerberos_And_OneDrive_KFM|06 — Storage: FSLogix, Azure Files, Entra Kerberos & OneDrive KFM]].
