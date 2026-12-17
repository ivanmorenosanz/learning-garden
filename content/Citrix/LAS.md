---
tags: [citrix, licensing, learning]
created: 2026-10-13
updated: 2026-12-17
source:
  - "Citrix Licensing documentation (architecture and components)"
  - "`Communication Ports Used by Citrix Technologies`"
  - "PVS `7-15` guides `Configure the farm` (Licensing page)"
---

# Citrix License Server (LAS)

> Up: [[Citrix/Citrix|Citrix & VDI Architecture Hub]]

Central license authority for the whole Citrix farm: PVS, Delivery Controllers, and other components all check out their licenses from it instead of carrying local `.lic` files.

- One license server can serve an entire farm (PVS + CVAD together).
- Related: licensing concepts + LTSR constraints in [[Citrix/PVS/05_LTSR_CU_Upgrade_Concepts#Licensing: file-based vs License Server (LAS)|Learning 05 licensing]].

## 1. Components and ports

| Component | Port | What it does |
|---|---|---|
| License Server Manager | `27000/TCP` | Entry point. Every product connects here first |
| `CITRIX` vendor daemon | `7279/TCP` | Grants or denies each checkout from the license pool |
| Licensing Manager (web UI) | `8082/TCP` | Dashboard: installed licenses, live checkouts, usage history, alerts |
| Telemetry / cloud upload | `443/TCP` | License telemetry upload to Citrix (mandatory in newer LTSRs) |

All four run on the license-server machine (often co-installed on a Delivery Controller, or standalone for larger farms).

## 2. License files (`.lic`)

A license file is a signed text file (FlexNet format) containing `INCREMENT` lines. Each line grants: a **feature** (product/edition, e.g. PVS or CVAD edition), a **version**, a **count** (seats), and an **expiry/SA date**. The vendor daemon reads these files at startup and builds the pool it grants checkouts from.

- Installed by importing through the Licensing Manager (`:8082`) or copying into the license files folder; the daemon picks them up without reinstalling anything.
- File-based licensing (legacy, EOL 15 Apr 2026) meant copying `.lic` files onto **each product server**. LAS means the `.lic` files live in **one** place and products check out over the network.

## 3. Data workflow: what messages go over the wire

Conceptual level (the wire protocol itself is FlexNet proprietary). Every exchange is product → License Server Manager → vendor daemon:

```text
Product (PVS server / Controller)          License Server
        │                                          │
        │── 1. connect ──────────────────────────▶ │  27000/TCP
        │    "I'm <product/version>, serving         License Server Manager
        │     <farm/site>, need licenses"            accepts, hands to daemon
        │                                          │
        │── 2. checkout ─────────────────────────▶ │  7279/TCP
        │    (feature, version, count=1)              CITRIX daemon:
        │                                           pool -= 1 → GRANT
        │                                           pool empty → DENY
        │◀── 3. grant / deny ───────────────────── │
        │                                          │
        │── 4. heartbeat (periodic) ─────────────▶ │  7279/TCP
        │    "still using it"                       renews the hold
        │                                          │
        │── 5. check-in ─────────────────────────▶ │  7279/TCP
        │    "done" (shutdown/logoff)               pool += 1
```

Key properties:

- **Checkout is per active consumer:** a PVS target holds its license while it streams; a concurrent-user (CCU) session holds its license while logged on. Shutdown/logoff checks the license back into the pool.
- **Denial is explicit:** out-of-licenses or unreachable server returns a denial the product surfaces in its own logs (PVS: StreamProcess/event log; Controller: Studio/Director alerts) — it never silently degrades.
- **Heartbeats renew the hold:** a network blip shorter than the grace window doesn't kill running targets/sessions; a prolonged outage does, once grace is exhausted.
- **Grace:** products keep serving for a grace window when the license server is unreachable, then refuse new checkouts. The exact window is version-dependent — read the countdown in the `:8082` dashboard, don't rely on memory.

## 4. Full flow: user connects to a desktop

Two independent checkouts happen on one user logon — PVS at boot time, CVAD at session time:

```text
① Target boots ──BDM──▶ PVS login ──▶ farm requests PVS-license checkout from LAS
       │                        (27000 → 7279, feature = PVS entitlement)
       │── granted ──▶ streams vDisk, registers with Delivery Controller
       │── denied ───▶ target never reaches a bootable state (check PVS event log)
       │
② User clicks desktop in StoreFront ──▶ DDC brokers ──▶ DDC requests session-license
       │                        checkout from LAS (user/device or concurrent model)
       │── granted ──▶ session launches on the (already PVS-licensed) target
       │── denied ───▶ launch rejected at brokering (check Studio/Director + :8082)
```

So a "user can't connect" case splits cleanly: targets down/not booting → suspect the **PVS checkout** (farm Licensing tab, PVS logs); targets fine but launch rejected → suspect the **session checkout** (Studio licensing, `:8082` pool exhausted). User/device licenses additionally have a long allocation (released back ~90 days after last use) while concurrent licenses return at logoff — which is why a Monday-morning login storm fails differently under each model.

## 5. How to configure it (generic procedure)

1. **Install the License Server** (standalone Windows Server, or co-installed on a Controller). Open `27000`, `7279`, `8082` inbound.
2. **Import the `.lic` files** via `https://<license-server>:8082` (or copy to the license files folder). Dashboard must show the expected counts and SA dates.
3. **Point the PVS farm at it:** PVS Console → Farm Properties → **Licensing** tab (or the Config Wizard → Licensing page): hostname + port `27000`. Applies to subsequent checkouts — reboot a test target to validate.
4. **Point the Controllers at it:** Studio → Licensing: same server. Launch a test session to validate the session checkout.
5. **Validate end to end:**
   - `Test-NetConnection <license-server> -Port 27000` from every PVS server and Controller.
   - `:8082` dashboard shows checkouts moving when targets boot and sessions launch.
   - On the license server: `lmstat -a` shows the `CITRIX` daemon up with issued licenses.
   - Negative test (maintenance window only): stop the license service, confirm running workloads survive inside grace and new checkouts are denied with clear log entries — this proves monitoring will catch a real outage.
