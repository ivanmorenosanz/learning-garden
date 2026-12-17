---
tags: [windows, vdi, mde, secure-boot, ca-2023, winrm, pvs, learning]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/defender-endpoint/configure-endpoints-vdi
  - https://support.microsoft.com/en-us/topic/kb5025885-how-to-manage-the-windows-boot-manager-revocations-for-secure-boot-changes-associated-with-cve-2023-24932-41a975df-beb2-40c1-99a3-b3ff139f832d
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/foreach-object
---

# Windows VDI Internals & Sealing Hub

> Up: [[Microsoft/Microsoft|Microsoft & Cloud Hub]] · Related: [[Citrix/PVS/PVS|Citrix PVS Theory]] · [[Monitoring/Splunk/Splunk|Splunk Architecture]]

Cloning one golden Windows image to dozens or hundreds of non-persistent VDI workers triggers low-level OS collisions and firmware mismatches that rarely appear on physical PCs. This track gathers the core **Windows internals** required to build, seal, boot, and remotely manage non-persistent VDI fleets cleanly.

## Chapters in This Track

| # | Note | Question Answered |
|---|---|---|
| 01 | [[01_MDE_On_Non_Persistent_VDI_And_Golden_Image_Sealing\|01 — MDE on Non-Persistent VDI & Golden Image Sealing]] | *Why does cloning break Microsoft Defender for Endpoint (`senseGuid`), how do you seal Splunk/AppX/SCCM cleanly, and why run two sealing stages?* |
| 02 | [[02_UEFI_Secure_Boot_CA2023_And_WinRM_Remoting\|02 — UEFI Secure Boot CA 2023, vTPM Parity & WinRM Parallel Remoting]] | *How do UEFI `db`/`dbx` certificates trigger CA 2023 `LoadImage` errors vs. NIC PnP BSODs, and how does PS7 parallel WinRM fan-out work safely?* |
