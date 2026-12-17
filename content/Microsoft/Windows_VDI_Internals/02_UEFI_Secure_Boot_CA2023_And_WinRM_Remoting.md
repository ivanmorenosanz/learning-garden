---
tags: [windows, vdi, uefi, secure-boot, ca-2023, vtpm, winrm, powershell, learning]
created: 2026-12-10
updated: 2026-12-10
source:
  - https://support.microsoft.com/en-us/topic/kb5025885-how-to-manage-the-windows-boot-manager-revocations-for-secure-boot-changes-associated-with-cve-2023-24932-41a975df-beb2-40c1-99a3-b3ff139f832d
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_remote
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/foreach-object
---

# 02 — UEFI Secure Boot CA 2023, vTPM Parity & WinRM Parallel Remoting

> Up: [[Windows_VDI_Internals|Windows VDI Internals index]] · Prev: [[01_MDE_On_Non_Persistent_VDI_And_Golden_Image_Sealing|01 — MDE on Non-Persistent VDI & Golden Image Sealing]]

In [[01_MDE_On_Non_Persistent_VDI_And_Golden_Image_Sealing|Chapter 01]] you prepared the OS *inside* the golden image. Once that disk image moves across hypervisors (**VMware vSphere**, **Nutanix AHV**, **Hyper-V**) or boots on fleet targets, **firmware parity (`UEFI`, `Secure Boot`, `vTPM`)** decides whether the VM reaches the Windows desktop or drops straight into a bootloader failure. Afterward, managing that fleet relies heavily on **WinRM** and **PowerShell parallelism**.

---

## 2.1 UEFI Secure Boot Key Hierarchy (`PK`, `KEK`, `db`, `dbx`) & CA 2023 Rollover

**UEFI Secure Boot** stops bootkits by verifying digital signatures on `bootmgfw.efi` before Windows loads. Every UEFI VM stores four cryptographic databases inside its virtual **NVRAM**:

- **`PK` (Platform Key) & `KEK` (Key Exchange Key):** Root trust keys authorizing updates to the allow/deny lists.
- **`db` (Authorized Signature Database):** Trusted signing certificates — **if a certificate is in `db`, UEFI trusts bootloaders signed by it**.
- **`dbx` (Forbidden Signature Database):** Revoked, compromised bootloaders (`BlackLotus` CVE-2023-24932!) — **never allowed to boot even if signed**.

### Why Microsoft's UEFI CA 2011 -> CA 2023 Rollover Breaks VDI Clones!
Microsoft's original **Windows UEFI CA 2011** certificate expires in June 2026 (`KB5025885`). As Windows Server and Windows 11 receive monthly updates, Microsoft introduces **`Windows UEFI CA 2023`** into `db` and signs new boot managers (`bootmgfw.efi`) with **CA 2023** (while optionally revoking older CA 2011 bootloaders in `dbx`):

1. You patch the **Master VM** (updating both `bootmgfw.efi` on the shared **vDisk** AND the Master VM's virtual **NVRAM `db`**).
2. Older **Target VMs** keep their **own private NVRAM files** on the hypervisor — untouched by vDisk streaming!
3. When a target VM with an outdated 2011-only NVRAM tries to stream the CA-2023-signed vDisk bootloader, UEFI immediately aborts before Windows starts with **`LoadImage: Access Denied`**!

**Fix:** Refresh target VM NVRAM templates/certificates cleanly (applying hypervisor firmware template updates or `AvailableUpdates=0x5944` staged updates across persistent target disks / templates, and matching hypervisor UEFI compatibility during upgrades).

---

## 2.2 Secure Boot vs. vTPM vs. Credential Guard — First-Boot NIC Parity

Beginners often lump **UEFI Secure Boot**, **vTPM**, and **Credential Guard** together as one toggle. Knowing the difference explains a famous Nutanix AHV BSOD trap:

| Security Feature | Layer Where It Lives | Purpose |
|---|---|---|
| **UEFI Secure Boot** | Hypervisor virtual firmware + EFI partition | Verifies bootloader/driver signatures before Windows starts; **changes virtual PCI/ACPI firmware tables exposed to the guest on first OS boot!** |
| **vTPM (Virtual TPM 2.0)** | Hypervisor virtual cryptographic chip | Stores BitLocker keys, **Credential Guard** secrets, and device attestation quotes inside virtual TPM NVRAM |
| **Credential Guard** | Windows VBS (`Virtualization-Based Security`) inside OS | Isolates LSASS NTLM/Kerberos hashes in a hypervisor-protected enclave inside RAM (requires VBS / Hyper-V nesting or supported hardware) |

> [!warning] Hypervisor Firmware Parity Trap (`First Boot PNP Device ID`)
> On hypervisors like **Nutanix AHV**, booting Windows Server for the *very first time* with **Secure Boot OFF** causes Windows Plug-and-Play (`PnP`) to bind its virtual NIC to a slightly different PCI/ACPI **`PNP Device ID`** than booting first with **Secure Boot ON**. If a vDisk mastered under one firmware profile streams onto target VMs built under the opposite profile, `bnistack6.sys` / PVS fails to match the NIC and triggers a **`60-second BSOD`** when applying the streaming IP! **Rule:** Master VM, Optimization VM, and every Target VM MUST keep identical **Secure Boot / vTPM / UEFI** toggles matching the cluster baseline!

---

## 2.3 WinRM Remoting (`5985`/`5986`) & PS7 Parallel Runspaces

Agentless fleet automation (rebooting 80 VMs cleanly after maintenance, checking services every 5 minutes, collecting event metrics) relies on **PowerShell Remoting (`WSMan / WinRM`)** paired with concurrency controls:

### WinRM Fundamentals (`5985` / `5986`)
- **HTTP `5985` vs. HTTPS `5986`:** In an AD domain, default WinRM over **`TCP 5985`** still **encrypts the payload using Kerberos** automatically! Over non-domain workgroup links (e.g. Packer cloud builds or IP connections without Kerberos), always enforce **HTTPS `TCP 5986`**.
- **Readiness Gate after VM Boot:** Knowing a hypervisor API says `PowerState = ON` only means the VM BIOS turned on — NOT that Windows services or WinRM are ready! Always poll `Test-NetConnection -Port 5985` (or `Test-WSMan`) in a wait loop before firing `Invoke-Command`.
- **Execution Modes:**
  - `New-PSSession` + `Copy-Item -ToSession`: Ideal for pushing installer zips directly into target C: paths over the existing WinRM tunnel without exposing SMB shares.
  - `Invoke-Command -ComputerName $targets -ThrottleLimit 30`: Native PowerShell fan-out — runs one persistent threadpool across 30 servers at a time without spawning 30 heavy `powershell.exe` processes.

### PowerShell 5.1 Background Jobs vs. PowerShell 7 `ForEach-Object -Parallel`
When orchestrating hypervisor APIs (like Nutanix Prism REST `Stop-NutanixVM`) that block sequentially inside a single script:
- **PS 5.1 (`Start-Job` / `Wait-Job`):** Spawns heavyweight separate OS processes per task (high RAM/startup overhead; does NOT share live variables unless re-imported cleanly).
- **PS 7+ (`ForEach-Object -Parallel { ... } -ThrottleLimit 5`):** Spawns lightweight **.NET threads (`Runspaces`)** inside one host process! Remember three critical rules for `-Parallel` blocks:
  1. Prefix external variables inside the block with **`$using:`** (`$using:PrismCenter`).
  2. Each runspace starts with a **clean session state**: you MUST re-import custom `.psm1` modules or recreate API tokens/auth headers inside the script block (unless modules auto-load cleanly).
  3. Always cap concurrency with **`-ThrottleLimit`** (typically `5`–`10`) so hypervisor API endpoints or domain controllers are never DDOS'd!

---

## Key takeaways

- **UEFI `db`/`dbx`** lives in each VM's hypervisor **NVRAM**, separate from the shared PVS vDisk — mismatched **CA 2011 vs. CA 2023** certs cause immediate `LoadImage: Access Denied` at boot.
- Keep **Secure Boot, vTPM, and UEFI settings 100% identical** between Master, Optimization, and Target VMs (or risk NIC `PNP Device ID` mismatches and 60s BSODs).
- **Domain WinRM (`5985`)** encrypts payloads via Kerberos automatically; after VM start, gate on **`5985` / `Test-WSMan`** readiness, not hypervisor power state alone.
- Prefer **PS 7 `ForEach-Object -Parallel -ThrottleLimit N`** with `$using:` variables and per-runspace module imports for high-speed API orchestration.

## Test yourself

1. A patched vDisk works on the Master VM and newly created target VMs, yet fails on 40 older existing target VMs with **`LoadImage: Access Denied`** before Windows starts. Why didn't updating the vDisk fix the old targets? ✅ **Because the UEFI `db`/`dbx` key store lives in each target VM's individual hypervisor NVRAM, not inside the streamed `.vhdx` — older NVRAM lacked the Microsoft UEFI CA 2023 certificate.**
2. Why does checking hypervisor `PowerState == ON` fail as a readiness gate right before calling `Invoke-Command`? ✅ **Because `PowerState == ON` flips true the instant the virtual power turns on — 30–60 seconds *before* Windows finishes booting and starts the `WinRM` (`5985`) listener.**
3. You move a serial reboot script to PowerShell 7 `ForEach-Object -Parallel` and every thread fails reporting "function `Stop-NutanixVM` not recognized". What did you forget? ✅ **PowerShell 7 `-Parallel` runspaces do not inherit loaded modules or in-memory variables automatically — import required `.psm1` modules (and re-establish connections) inside the `-Parallel` block and reference outer variables with `$using:`.**
