---
tags: [citrix, pvs, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - "Citrix Tech Brief `Citrix Provisioning` (Tech Zone, BDM + Azure/GCP sections)"
  - "CTX227725 (boot process)"
  - "PVS `7-15` product overview"
---

# 03 — Target boot: PXE vs BDM

> Up: [[Citrix/PVS/PVS|Citrix Provisioning index]]

## How a target boots (conceptual)

1. Firmware (BIOS/UEFI) hands off to a bootstrap loader.
2. Target gets an IP (DHCP), finds a PVS login server.
3. Bootstrap downloads (TFTP) or is already local (BDM-HD partition with all drivers).
4. Target logs in (`6910/UDP`), PVS locates the assigned vDisk, mounts it, streams blocks (`6910-6930` down, `6901/6902/6905` up).
5. OS boots from the streamed disk as if it were local.

The boot-method choice (PXE vs BDM) changes only steps 2–3.

## What BDM is

BDM (Boot Device Manager, `BDM.exe` + `BDMworker.dll`, run as administrator) **burns the PVS bootstrap onto a bootable device** instead of delivering it over the network at every boot.

The burned device contains:

- The **login-server list** (hosts + `6910/UDP`) — **hardcoded at burn time**. If these ever change, every BDM must be **reburned**. There is no dynamic discovery.
- The **UEFI (or BIOS) boot application** plus — in the HD-partition form — **all PVS streaming drivers**, so the VM speaks the PVS protocol at power-on with no TFTP download.

Burning **formats** the target partition — all data on it is lost, so always use a dedicated disk.

| Form | What it is | Use |
|---|---|---|
| BDM ISO (`*.iso`, ~300 KB) | Image attached as virtual CD | One-off boots. Two-stage: remainder still downloaded via TFTP `6969`. |
| BDM HD partition | Small FAT partition on a dedicated virtual disk, attached as second disk | Persistent boot disk for UEFI masters **and all workers**; reusable across VMs. |
| BDM boot disk (Azure/GCP, ~20 MB VHD) | Boot disk created with `BDM.exe` | Mandatory in Azure/GCP — PXE and ISO boot are unavailable there. |

## How a worker boots from BDM (the "first mile" of every session)

1. **UEFI** boots the BDM partition (it must be first in boot order).
2. The BDM app gets an IP via **plain DHCP** (`Use DHCP to retrieve Device IP`). No special DHCP options — unlike PXE.
3. It contacts a **login server** from its burned-in list (`6910/UDP`). The server checks **MAC → device entry → assigned vDisk** (why the console entry with correct MAC, collection, and `Boot from: vDisk` matters).
4. PVS hands back the vDisk; the worker **mounts it through StreamProcess** (`6910-6930/UDP` down, `6901/6902/6905/UDP` up).
5. Windows boots **from the streamed disk** as if local, pulling blocks on demand. Session writes go to the write cache, never to the base vDisk.

Why this matters at scale: steps 1–3 are the **only stateful per-VM boot config** in the whole design. The vDisk, collections, cache settings, failover — all live centrally on PVS. A fleet of workers is just "same BDM + same vDisk assignment + DHCP". If the BDM is stale (old login servers), **no worker boots**.

## BDM vs PXE — pros and cons

Both deliver the same bootstrap (`ARDBP32.BIN` logic). They differ only in *how the worker gets it*:

- **PXE path:** firmware PXE → DHCP options (`66` = TFTP server, `67` = bootfile) → TFTP download (`69/UDP`, PXE `4011/UDP`) → login/stream.
- **BDM-ISO path (two-stage):** boot ISO (server location hardcoded, no DHCP options) → remainder via TFTP (`6969/UDP`) → login/stream.
- **BDM-HD partition path (direct):** everything already on the partition → **no PXE, no TFTP, no DHCP options** (plain DHCP IP only) → straight to login/stream.

|                                 | PXE                                       | BDM ISO (two-stage)        | BDM HD partition                                       |
| ------------------------------- | ----------------------------------------- | -------------------------- | ------------------------------------------------------ |
| Needs DHCP options 66/67        | Yes — per VLAN/scope                      | No (hardcoded)             | No (hardcoded)                                         |
| Needs TFTP/PXE network services | Yes (`69`, `4011`)                        | Yes (`6969` second stage)  | **No**                                                 |
| Firewall/VLAN burden            | PXE+TFTP reachable from every worker VLAN | TSB `6969/2071` reachable  | Only DHCP + login/stream                               |
| UEFI + VMware friendly          | Fragile (firmware PXE quirks)             | OK                         | **Best**                                               |
| Boot time                       | Baseline                                  | Similar                    | **~5–10 s faster** (no PXE/TFTP wait, per `CTX227725`) |
| Reusable across VMs             | N/A (network property)                    | Re-attach ISO per boot     | **Copy one boot disk to any VM**                       |
| Works in Azure/GCP              | No                                        | No (no ISO boot)           | **Only option** (boot disk)                            |
| Per-VM config                   | Boot-order to network                     | CD attach + boot order     | Disk attach + UEFI order (device node!)                |
| Staleness risk                  | None (always current)                     | Reburn ISO on login change | **Reburn on login change, redistribute**               |
| Limitation                      | Requires PXE infra per VLAN               | Needs CD attach per boot   | **Not supported on Nutanix AHV (BDM partition)**       |

## BDM in the vDisk lifecycle (where it fits)

```text
Build master (local C:) → capture via Imaging Wizard ─┐
   (needs BDM to finish: phase 2 is diskless)          │
                                                       ▼
Promote Private → Standard, replicate stores, balance, assign collections
                                                       │
Workers boot ──BDM──▶ login ──▶ stream assigned vDisk (Standard + write cache)
                                                       │
Patch cycle: version vDisk → Maintenance device (BDM-booted, Private) → promote → workers reboot onto it
```

BDM is involved in **three** moments: finishing the capture, booting the vDisk-based master for validation, and booting every worker every day. It is *not* involved in promotion, replication, or assignment — those are Soap/console operations.

