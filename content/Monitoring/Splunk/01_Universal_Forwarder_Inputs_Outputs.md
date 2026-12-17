---
tags: [learning, splunk, monitoring, universal-forwarder, configuration]
created: 2026-10-28
updated: 2026-12-17
last-verified: 2026-10-29
source:
  - https://docs.splunk.com/Documentation/Forwarder/latest/Forwarder/Abouttheuniversalforwarder
  - https://docs.splunk.com/Documentation/Splunk/latest/Admin/Inputsconf
  - https://docs.splunk.com/Documentation/Splunk/latest/Admin/Outputsconf
  - https://docs.splunk.com/Documentation/Splunk/latest/Admin/Wheretofindtheconfigurationfiles
---

# 01 — Universal Forwarder: `inputs.conf`, `outputs.conf` & Cloning

> Up: [[Monitoring/Splunk/Splunk|Splunk index]] · Next: [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|02 — Indexing Architecture, Buckets & SPL Essentials]]

## 1. Why the Universal Forwarder (UF) Exists

The **Splunk Universal Forwarder (`splunkd`)** is a lightweight, dedicated agent installed on monitored endpoints and servers (such as Citrix VDAs, PVS servers, and Domain Controllers).

Unlike a full Splunk Enterprise instance or a **Heavy Forwarder (HF)**:
- The UF **does not parse, index, or run a web UI**. It streams minimally processed data blocks to central indexers.
- Because it skips regex field extraction and indexing locally, its CPU and RAM footprint on session hosts stays minimal (typically `< 50–100 MB` RAM and `< 1–2%` CPU).
- Everything it does is controlled by plain-text `.conf` INI files:
  - **`inputs.conf`** declares **what** local data to collect.
  - **`outputs.conf`** declares **where** to send it.

---

## 2. `inputs.conf` — Declaring What Is Collected

Each stanza in `inputs.conf` defines a data source and stamps every collected event with metadata (`index`, `sourcetype`, `source`, `disabled = 0|1`).

### 2.1 The Four Main Input Stanza Types

| Stanza Type | Syntax Example | What It Collects & Key Parameters |
|---|---|---|
| **1. File & Directory Monitor** | `[monitor://C:\Logs\App\*.log]` | Tails log files in real time (tracks file read offset in the **fishbucket** `splunk_private_db` so restarts don't re-send old lines).<br/>• `ignoreOlderThan = 7d` — skip archived files.<br/>• `crcSalt = <SOURCE>` — needed when rotated logs start with identical header lines. |
| **2. Windows Event Logs** | `[WinEventLog://System]`<br/>`[WinEventLog://Application]`<br/>`[WinEventLog://Microsoft-Windows-GroupPolicy/Operational]` | Hooks into the Windows Event Log API.<br/>• `whitelist = 1074, 6005-6008` (or `EventCode="^(4624\|4625)$"`) — **critical** to avoid flooding indexers with noisy events.<br/>• `blacklist = 4634, 4688`<br/>• `current_only = 0\|1` — `1` ignores historical events prior to UF start.<br/>• `renderXml = true\|false` — XML format is faster to parse and language-independent (immune to German/Spanish OS locale differences!). |
| **3. Windows Performance Monitor** | `[perfmon://CPU]`<br/>`[perfmon://Memory]` | Samples Windows Perfmon counters on a timer.<br/>• `object = Processor`<br/>• `counters = % Processor Time; % Privileged Time`<br/>• `instances = _Total`<br/>• `interval = 60` (seconds between samples). |
| **4. Scripted Inputs** | `[script://$SPLUNK_HOME\etc\apps\<app>\bin\scripts\check_health.ps1]` | Executes a custom script (PowerShell, Python, batch, bash) on a schedule and captures everything the script writes to **`stdout`** as a Splunk event.<br/>• `interval = 300` (run every 300 s) or a 5-field cron schedule (`*/5 * * * *`).<br/>• Used whenever telemetry is not in a static log or Perfmon counter (e.g. querying Citrix session state, checking service health, or computing custom metrics). |

### 2.2 Complete Annotated `inputs.conf` Example

```ini
# Default settings inherited by all stanzas in this file unless overridden
[default]
index = win_ops_metrics

# 1. Monitor critical System events (reboots, service crashes)
[WinEventLog://System]
disabled = 0
current_only = 1
whitelist = 1074, 6005, 6006, 6008, 7031, 7034, 7036
sourcetype = WinEventLog:System

# 2. Sample CPU and Memory every 60 seconds
[perfmon://SystemCPU]
disabled = 0
object = Processor
counters = % Processor Time; % User Time
instances = _Total
interval = 60
sourcetype = Perfmon:CPU

# 3. Run a custom PowerShell health script every 5 minutes
[script://$SPLUNK_HOME\etc\apps\ops_telemetry\bin\scripts\Get-HostHealth.ps1]
disabled = 0
interval = 300
sourcetype = custom:host:health
```

> [!tip] Writing Good Scripted Inputs (`[script://...]`)
> Have your PowerShell script emit **single-line `key=value` pairs** (or a single compact JSON line) with an explicit ISO-8601 timestamp at the front:
> `2026-10-29T08:15:00Z status="OK" active_sessions=42 write_cache_free_mb=12400`
> Splunk automatically extracts `key=value` fields at search time with zero custom regex config!

---

## 3. `outputs.conf` — Declaring Where Events Go

`outputs.conf` configures the **TCP Output processor (`[tcpout]`)** that transmits data from the Universal Forwarder to the Indexer tier (default port **`9997/TCP`**).

```ini
[tcpout]
defaultGroup = primary_indexers
# Prevent the forwarder from indexing data locally if indexers are unreachable
indexAndForward = false

[tcpout:primary_indexers]
# Comma-separated list of indexers; UF automatically load-balances across them
server = splunk-idx01.example.internal:9997, splunk-idx02.example.internal:9997
autoLBFrequency = 30
# Wait for indexer acknowledgment before dropping events from the local queue
useACK = true
# Buffer in memory / disk if indexers are temporarily unreachable
maxQueueSize = 50MB
sslCertPath = $SPLUNK_HOME\etc\auth\server.pem
sslRootCAPath = $SPLUNK_HOME\etc\auth\cacert.pem
sslVerifyServerCert = true
```

### Key `outputs.conf` Behaviors
1. **Automatic Load Balancing (`autoLBFrequency`):** The forwarder does not send every event to every indexer; it switches from one healthy indexer in `server` to the next every $N$ seconds (default 30 s) at a safe event boundary, spreading load evenly and failing over automatically if one indexer goes down.
2. **Backpressure & Queues (`maxQueueSize` / `usePersistentQueue`):** If all indexers are unreachable, the UF holds events in its output queue. Once the output queue fills up, backpressure pauses file-tailing (`monitor://`) so no log lines on disk are lost; however, volatile inputs (`perfmon://`, `script://`) drop samples once queues stay full.
3. **Shared Provisioning Layer:** Because every VDA in a PVS/MCS farm sends telemetry to the same indexer cluster, `outputs.conf` is typically identical across the entire fleet.

---

## 4. Configuration Directory Precedence & Debugging with `btool`

Splunk does not have a single monolithic `inputs.conf`. Instead, it merges `.conf` files across multiple directories under `$SPLUNK_HOME/etc/` (`C:\Program Files\SplunkUniversalForwarder\etc\`).

### The Precedence Hierarchy (Highest Wins)
When the same stanza/key appears in multiple files, Splunk merges them in this strict order (**#1 beats #4**):

```text
1. etc/system/local/          <-- Highest priority (local host overrides — avoid in managed fleets!)
2. etc/apps/<app_name>/local/ <-- App-level local overrides (ASCII sort order A -> Z)
3. etc/apps/<app_name>/default/ <-- Shipped app defaults
4. etc/system/default/        <-- Lowest priority (factory defaults — NEVER edit!)
```

### How to Inspect the Effective Merged Configuration (`btool`)
Never guess which `inputs.conf` or `outputs.conf` is winning on a machine. Run **`splunk btool`** with `--debug` to print every active line alongside the exact file path it came from:

```powershell
# Show the final merged inputs.conf and which file each setting came from:
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool inputs list --debug

# Check only WinEventLog stanzas:
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool inputs list WinEventLog --debug

# Verify outputs.conf target indexers:
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool outputs list --debug
```

> [!warning] Restart Required + Ephemeral vs. Golden-Image Edits
> 1. Editing `inputs.conf` or `outputs.conf` on disk **does nothing until the `SplunkForwarder` service is restarted** (`Restart-Service SplunkForwarder` or `splunk restart`).
> 2. On non-persistent PVS / MCS workers, editing a `.conf` file on a running worker only lasts until the next reboot (when the write cache is wiped) or until the configuration distribution job overwrites the folder. Durable changes belong in the **central configuration repository / golden master image**.

---

## 5. Forwarder Identity on Cloned VMs (PVS / MCS Golden Images)

When the Universal Forwarder starts for the first time, it generates two host-specific identity markers:
1. A unique **Instance GUID** stored in `$SPLUNK_HOME\etc\instance.cfg`.
2. Default **`host = <HOSTNAME>`** in `$SPLUNK_HOME\etc\system\local\inputs.conf` and `serverName = <HOSTNAME>` in `$SPLUNK_HOME\etc\system\local\server.conf`.

### What Breaks If You Seal a Master Image Without Resetting Identity
If you install the UF on a PVS or MCS master VM (`MASTER-VDI-01`), start the service once, and capture the vDisk without resetting Splunk:
- All 200 worker VMs booted from that vDisk share the **exact same `instance.cfg` GUID** (causing Deployment Server confusion) and may stamp events with `host = MASTER-VDI-01` instead of their own worker hostname!

### The Standard Sealing Fix: `splunk clone-prep-clear-config`
Before shutting down the master VM for image capture, run:

```powershell
Stop-Service SplunkForwarder -Force
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" clone-prep-clear-config
```

What `clone-prep-clear-config` does:
- Strips the hardcoded `host` and `serverName` entries from `etc\system\local\inputs.conf` and `server.conf`.
- Clears the instance GUID in `etc\instance.cfg` and resets fishbucket state.
- Leave the service **stopped** during capture (`Set-Service SplunkForwarder -StartupType Automatic`, but do not start it on the master after running `clone-prep-clear-config`). When each cloned worker VM boots under its own hostname, `splunkd` starts and initializes a fresh GUID and sets `host = $env:COMPUTERNAME` automatically.

## Sources

- [Splunk Docs — About the Universal Forwarder](https://docs.splunk.com/Documentation/Forwarder/latest/Forwarder/Abouttheuniversalforwarder)
- [Splunk Docs — inputs.conf Specification](https://docs.splunk.com/Documentation/Splunk/latest/Admin/Inputsconf)
- [Splunk Docs — outputs.conf Specification](https://docs.splunk.com/Documentation/Splunk/latest/Admin/Outputsconf)
- [Splunk Docs — Attribute Precedence & btool](https://docs.splunk.com/Documentation/Splunk/latest/Admin/Wheretofindtheconfigurationfiles)

Next: [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|02 — Indexing Architecture, Buckets & SPL Essentials]]
