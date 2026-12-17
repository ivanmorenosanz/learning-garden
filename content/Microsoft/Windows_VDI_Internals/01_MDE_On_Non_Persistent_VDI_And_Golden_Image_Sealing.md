---
tags: [windows, vdi, mde, defender-for-endpoint, golden-image, appx, splunk, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://learn.microsoft.com/en-us/defender-endpoint/configure-endpoints-vdi
  - https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/dism-app-package--appx-or-appxbundle--servicing-command-line-options
---

# 01 — MDE on Non-Persistent VDI & Golden Image Sealing

> Up: [[Windows_VDI_Internals|Windows VDI Internals index]] · Next: [[02_UEFI_Secure_Boot_CA2023_And_WinRM_Remoting|02 — UEFI Secure Boot CA 2023, vTPM Parity & WinRM Parallel Remoting]]

In physical workstations and standalone servers, you install antivirus agents, management clients, and monitoring forwarders once and leave them running. On **non-persistent VDI** (such as Citrix PVS Standard Mode or MCS pools), every target machine boots from the **exact same frozen OS disk image** — so any machine-unique GUID or telemetry store accidentally baked inside the master image gets cloned verbatim across 50+ machines!

---

## 1.1 Why Cloning Breaks Microsoft Defender for Endpoint (`senseGuid`)

When **Microsoft Defender for Endpoint (MDE)** onboards a Windows OS (`Sense` service), it contacts Microsoft's cloud service and writes a unique sensor identity inside the guest OS:

- **`senseGuid` / `senseId`** inside `HKLM\SOFTWARE\Microsoft\Windows Advanced Threat Protection\`
- Local sensor queue and database inside `C:\ProgramData\Microsoft\Windows Defender Advanced Threat Protection\Cyber\` (`EventStore.db`, queue files)

If you capture and stream that master image straight to 50 worker VMs without cleaning MDE first, **all 50 workers report into the Microsoft Defender portal under the SAME `senseGuid`**! The portal sees frantic hostname flipping, overwrites active alerts/timeline events across devices, and triggers stale offboard failures.

### Normal vs. Non-Persistent VDI Onboarding Packages
Microsoft ships **two distinct MDE onboarding scripts** specifically for VDI:

1. **Standard Onboarding Package (`LocalScript` / Persistent):** Used on the **Master VM** itself *while it lives on the network*, so the master VM keeps its own permanent security sensor while receiving Windows Updates and software patches.
2. **Non-Persistent VDI Onboarding Script:** Tells the MDE sensor on cloned target workers at boot to generate a **fresh ephemeral `senseGuid`**, register cleanly as a non-persistent VDI object (`IsNonPersistentVDI = 1` / device tag), and match existing computer names cleanly on reboot instead of piling up thousands of dead stale records in Microsoft Defender!

### The Safe Two-Stage Master -> Optimization Split
Why do automated weekly pipelines use **two separate stages (Prep on Master vs. Seal on Optimization VM)**?
1. **Stage 1 (Master VM Prep):** Before cloning the golden disk, run the **MDE Offboarding script** (clean cloud deregistration), wait for `Sense` to stop, **wipe `Cyber\` files and `senseGuid`/`senseId` registry keys** while the disk is still clean, shut down, clone the vDisk, then boot the Master VM back up and **re-onboard the Master VM** cleanly so it stays protected all week!
2. **Stage 2 (Optimization VM Seal):** Boot an isolated Optimization VM from the *newly cloned* vDisk (never touching the Master again!), wipe leftover build telemetry, set `DeviceTagging` (`Group` tag in registry), drop the **Non-Persistent VDI onboarding script**, and power off — so the very first time any worker clones that vDisk, it generates its own unique `senseGuid` cleanly!

> [!important] Offboard tokens expire!
> MDE offboarding scripts downloaded from the Defender Security Center carry cryptographic signatures with a **validity window (typically 30 days)**. If a monthly scheduled offboard suddenly returns authorization errors (`Status 403` / signature expired), download a fresh offboarding package from the portal!

---

## 1.2 Why Other Agents (`SCCM` / `Altiris` / `Splunk`) Need Golden-Image Sealing

MDE is not the only agent storing unique machine state inside a golden image:

| Subsystem | What Breaks If Cloned Naive | Required Sealing Action Before Capture |
|---|---|---|
| **Endpoint Management (`SCCM` / `Altiris`)** | Cloned SMS certificates / Altiris GUIDs hijack one device record and start pushing duplicate jobs across workers (Plus: worker pools don't need full OS patch engines burning RAM in Standard Mode!) | **Uninstall** SCCM & Altiris agents cleanly on the Optimization VM and confirm uninstall Event ID (`11724` in Application log) before sealing! |
| **Splunk Universal Forwarder** | Cloned `instance.cfg` `guid` and hardcoded hostname cause every VDA clone to report to Splunk under the Master VM's server name | Stop `SplunkForwarder` and execute **`splunk.exe clone-prep-clear-config`** (see [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|Splunk UF 01]]) |
| **New Microsoft Teams & Store Apps (`AppX`)** | `Add-AppxPackage` installs apps ONLY into the *current* local admin profile — when a VDI user logs on with a clean FSLogix profile, Teams is missing! | Install **provisioned** per-machine packages using **`DISM /Online /Add-ProvisionedAppxPackage`** (or `teamsbootstrapper.exe -p`) so Windows registers the app cleanly for **every future user profile**! |
| **Temporary Build Local Admins** | Accounts or service helpers added solely for patching/installs remain in `Administrators` across production workers | Explicitly strip temporary/build accounts back out of `Administrators` during Optimization before powering off! |

---

## Key takeaways

- **Never clone an active MDE sensor (`senseGuid` / `Cyber\` store):** offboard cleanly, wipe sensor identity artifacts, re-onboard the **Master** normally, and arm the **Optimization** vDisk with the **Non-Persistent VDI** onboarding package before sealing.
- Strip **patching agents (`SCCM`/`Altiris`)**, temporary build admins, and Splunk clone state (**`splunk.exe clone-prep-clear-config`**) on the Optimization VM — never leave them inside Read-Only production workers.
- Modern Windows Store/UWP apps like **New Teams** require **provisioned installation (`DISM /Add-ProvisionedAppxPackage`)** on golden images rather than per-user AppX installs.

## Test yourself

1. Fifty Citrix PVS workers suddenly appear under the same single hostname in Microsoft Defender for Endpoint, overwriting each other's alerts. What was missed during image creation? ✅ **The golden image retained the Master VM's active MDE sensor identity (`senseGuid`/`senseId` and `Cyber\` store) instead of being offboarded, wiped, and re-armed with the Non-Persistent VDI onboarding script.**
2. Why do VDI pipelines install New Teams via `DISM /Add-ProvisionedAppxPackage` (or machine-wide bootstrapper) instead of `Add-AppxPackage`? ✅ **`Add-AppxPackage` only registers the app for the single active admin user; `ProvisionedAppxPackage` registers it at the OS image level so every future VDI user receives it upon first logon.**
3. Why does the weekly pipeline use a separate **Optimization VM** rather than uninstalling SCCM/Altiris on the Master VM directly? ✅ **The Master VM needs SCCM/Altiris installed all week to receive patches, whereas production workers shouldn't carry those agents — sealing happens on the disposable Optimization clone without breaking next week's Master patching.**

Next chapter: see what happens when golden images and target VMs boot under **UEFI Secure Boot, CA 2023 certificates, vTPM parity rules**, and how management scripts scale out via **WinRM & PowerShell 7 Parallelism** in [[02_UEFI_Secure_Boot_CA2023_And_WinRM_Remoting|02 — UEFI Secure Boot CA 2023, vTPM Parity & WinRM Parallel Remoting]].
