---
tags: [citrix, pvs, imaging-wizard, vhd, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - "Citrix `Using the Imaging Wizard to create a virtual disk` (CR/2607/2402 LTSR)"
  - "CTX125740"
  - "Citrix Tech Brief `Citrix Provisioning`"
---

# 04 — Imaging Wizard Concepts

> Up: [[Citrix/PVS/PVS|Citrix Provisioning index]] · Previous: [[Citrix/PVS/03_Target_Boot_PXE_BDM|03 — Target boot: PXE vs. BDM]] · Next: [[Citrix/PVS/05_LTSR_CU_Upgrade_Concepts|05 — LTSR / CU upgrade concepts]]

## 1. What the Imaging Wizard Is (and Why It Beats Manual Capture)

The **Citrix Provisioning Imaging Wizard (`ImagingWizard.exe`)** — installed inside the master VM as part of the PVS Target Device software — converts a master VM's local OS disk into a network-streamed vDisk (`.vhdx` + `.pvp`) on the PVS store.

Under the hood, it performs an **online block-level clone backed by Microsoft Volume Shadow Copy Service (VSS)**:
1. Registers the master VM as a **Target Device** in a PVS collection (using the MAC address of the NIC bound during Target Device installation).
2. Instructs the PVS server (over **SOAP `TCP 54321`**) to create an empty `.vhdx` and `.pvp` in the chosen Store in **Private Image Mode**.
3. Reboots the master VM **into a diskless network boot (via BDM or PXE)** so the empty remote `.vhdx` is mounted over the PVS streaming driver, takes a clean **VSS snapshot** of the local `C:` drive, and uploads the blocks over **UDP (`6910–6930` / `6901–6905`)** into the mounted vDisk.

---

## 2. The Three-Phase Capture Sequence

```mermaid
sequenceDiagram
    participant Admin as Admin (Hypervisor Console!)
    participant Master as Master VM (Local C: + BDM Disk)
    participant SOAP as PVS SoapServer (TCP 54321)
    participant Stream as PVS StreamProcess (UDP 6910-6930)
    participant Store as PVS Store (.vhdx + .pvp)

    Note over Admin,Store: Phase 1 — Metadata & Empty vDisk Creation (Booted from Local Disk)
    Admin->>Master: Run ImagingWizard.exe (Enter PVS FQDN, never IP!)
    Master->>SOAP: Authenticate (Kerberos) -> Create Device entry + Empty Private vDisk
    SOAP->>Store: Create <name>.vhdx (empty) + <name>.pvp (Private mode)
    Master->>Master: Prepare network boot stub & reboot VM

    Note over Admin,Store: Phase 2 — Network Boot & VSS Block Upload (BDM First in Boot Order)
    Master->>Stream: Boot from BDM -> Login (UDP 6910) -> Mount empty remote vDisk
    Master->>Master: diskpart automount online -> Take VSS Snapshot of local C:
    Master->>Stream: Stream blocks from VSS snapshot -> Write into remote .vhdx
    Stream->>Store: Persist blocks to <name>.vhdx
    Master->>Master: Capture 100% complete -> Shut down VM

    Note over Admin,Store: Phase 3 — Verification & Promotion
    Admin->>Master: Detach local OS disk (keep BDM + Write Cache disk) -> Power on
    Master->>Stream: Boot 100% diskless from new vDisk (verify via PVS Status Tray)
    Admin->>SOAP: Promote Private -> Standard mode + Configure Write Cache + Replicate
```

---

## 3. Critical Rules & Gotchas During Capture

Full vDisk lifecycle after capture is covered in [[Citrix/PVS/02_vDisk_Modes_WriteCache_Versioning|02]]. Below are the rules that make or break the Imaging Wizard run itself:

| Rule / Setting | What Happens If You Get It Wrong | Correct Practice |
|---|---|---|
| **1. Always use the Hypervisor Console, NEVER RDP** | Between Phase 1 and Phase 2, the wizard reboots the VM and rebinds the network stack to the PVS filter driver, **dropping RDP connections and aborting the capture**. | Run the Imaging Wizard from the VMware / Nutanix / Hyper-V **VM console session** logged on as a domain/PVS administrator. |
| **2. Connect to Farm by FQDN Hostname, NEVER by IP** | Entering a raw IP (`10.x.x.x`) in *Connect to Farm* forces Windows to fall back from Kerberos to **NTLM**, which `SoapServer` rejects (or fails when reverse DNS PTR records are missing). | Always enter the PVS server **FQDN** (`pvs01.domain.tld`) so Kerberos mutual authentication succeeds over `TCP 54321`. |
| **3. Target Device Name $\neq$ Master VM Hostname** | If you register the PVS Target Device with the exact same name as the permanent Master VM, AD machine account password rotation on the booted target will break the Master VM's domain trust! | Give the temporary capture Target Device entry a distinct name (e.g. `TMP-CAPTURE-01`). |
| **4. UEFI vs. BIOS Partition Sizing** | On **UEFI** VMs, the wizard captures the **entire boot disk** (EFI System Partition + MSR + OS `C:`) as a unit — per-partition deselection or shrinking inside the wizard is only supported on legacy BIOS. | Ensure destination vDisk size $\ge$ source disk size. If you need a smaller vDisk, shrink the source disk before building the master; if you need a larger vDisk, run `diskpart` `extend` after capture. |
| **5. `diskpart automount enable`** | In Phase 2, when the VM network-boots and mounts the empty remote `.vhdx`, Windows Server leaves newly attached disks `Offline` by default if `automount` is disabled — causing the block copy to fail immediately! | Run `diskpart` → `automount enable` before starting the wizard (and disable again after sealing if required by security baselines). |
| **6. Result Mode Is Always `Private`** | A freshly captured vDisk cannot boot multiple workers and has no write cache configured yet. | After verifying the image, shut down the capture VM, open vDisk Properties in the PVS Console, switch **Private → Standard**, set **Cache in Device RAM with Overflow to Hard Disk**, and replicate across site stores. |
| **7. Licensing Mode (KMS / MAK / AD-Based)** | If Windows/Office licensing prep is skipped in the wizard, every booted worker shares the same CMID or fails activation. | Select the matching corporate activation method (**KMS** or **AD-Based Activation**) on the wizard's Volume Licensing page. |

Next: [[Citrix/PVS/05_LTSR_CU_Upgrade_Concepts|05 — LTSR / CU upgrade concepts]]
