---
tags: [learning, splunk, monitoring, spl, indexing, troubleshooting]
created: 2026-10-29
updated: 2026-12-17
last-verified: 2026-10-29
source:
  - https://docs.splunk.com/Documentation/Splunk/latest/Indexer/HowSplunkstoresindexes
  - https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual
---

# 02 — Indexing Architecture, Buckets & SPL Essentials

> Up: [[Monitoring/Splunk/Splunk|Splunk index]] · Previous: [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs|01 — Universal Forwarder: inputs.conf & outputs.conf]]

## 1. Universal Forwarder (UF) vs. Heavy Forwarder (HF)

When designing data collection, Splunk offers two forwarder types:

| Feature | **Universal Forwarder (UF)** | **Heavy Forwarder (HF)** |
|---|---|---|
| **Binary / Footprint** | Dedicated lightweight binary (~50 MB RAM) | Full Splunk Enterprise binary with indexing disabled (~1–4 GB RAM) |
| **Parses events locally?** | **No** (sends raw 64 KB chunks; only splits structured CSV/JSON or WinEventLog if configured) | **Yes** — runs full parsing pipeline (`props.conf` / `transforms.conf`) before forwarding |
| **Can mask/drop/route per event regex?** | No (filtering is at the stanza/EventCode level in `inputs.conf`) | **Yes** — can regex-scrub PII (`SEDCMD`), drop events to `nullQueue`, or route events to different indexes |
| **Where it is deployed** | **Every endpoint / VDA / server** | **Aggregation gateway** (for syslog devices, HEC webhooks, or cloud API polling) |

---

## 2. How Indexers Store Data: Indexes & Bucket Lifecycle

When an Indexer receives events on `TCP 9997`, it writes them into a named **Index** (e.g. `main`, `win_ops`, `_internal`). Inside each index, data is stored in time-bounded directories called **Buckets**, each containing:
1. **`rawdata` (`journal.gz`):** The compressed original event text.
2. **Time-Series Index files (`.tsidx`):** Inverted keyword lexicon mapping every token (`"error"`, `"0x80070005"`, `"VDA01"`) to the exact byte offsets in `journal.gz`.

### The 5 Bucket Stages

```mermaid
flowchart LR
    H["1. Hot Bucket<br/>(Writable · SSD)<br/>Actively receiving new events;<br/>searchable immediately"] -->|"Max size / age<br/>or restart"| W["2. Warm Bucket<br/>(Read-Only · SSD)<br/>No longer written to;<br/>heavily searched recent data"]
    W -->|"Max warm count<br/>exceeded"| C["3. Cold Bucket<br/>(Read-Only · Cheaper Disk)<br/>Older historical data;<br/>still searchable"]
    C -->|"Retention period<br/>(frozenTimePeriodInSecs)"| F["4. Frozen<br/>Deleted permanently<br/>(or archived to S3/NAS)"]
    F -.->|"Manual restore<br/>(splunk rebuild)"| T["5. Thawed<br/>Restored archive<br/>for audit search"]
```

---

## 3. Schema-on-Read & the 5 Default Indexed Fields

Unlike SQL databases (which enforce a table schema before `INSERT`), Splunk uses **Schema-on-Read**: the indexer stores the raw text plus only a handful of base metadata fields, and the Search Head extracts additional fields dynamically at search time.

### Always Filter by These 5 Fields First!
Every search begins by scanning `.tsidx` files. The fastest searches narrow the scan immediately using:
1. **`index`** — Which physical index directory to open (`index=win_ops`).
2. **`_time`** — Selected in the time picker (`earliest=-24h@h latest=now`) so Splunk skips buckets outside that window completely.
3. **`sourcetype`** — Format of the data (`sourcetype="WinEventLog:System"`).
4. **`host`** — Originating machine (`host="VDA*"`).
5. **`source`** — File path, event channel, or script name (`source="WinEventLog:System"`).

> [!tip] Search Performance Golden Rule
> **Bad search:** `* "0x80070005"` (scans every index and every sourcetype).
> **Good search:** `index=win_ops sourcetype="WinEventLog:System" host="VDA*" "0x80070005"` (eliminates 99.9% of buckets and `.tsidx` entries before regex extraction even starts).

---

## 4. SPL (Search Processing Language) Essentials

SPL chains commands with the Unix pipe (`|`). Each stage receives a table of events/rows from the left and passes a transformed table to the right:

```spl
index=win_ops sourcetype="WinEventLog:System" EventCode IN (7031, 7034) earliest=-7d
| stats count AS crashes, latest(_time) AS last_crash BY host, Message
| where crashes >= 3
| sort - crashes
```

### Core SPL Commands Every Engineer Needs

| Command | Category | What It Does | Example |
|---|---|---|---|
| **`stats`** | Transforming (Fastest) | Aggregates fields (`count`, `dc` distinct count, `sum`, `avg`, `perc95`, `values`, `latest`) grouped `BY` keys. | `... \| stats dc(user) AS unique_users, avg(logon_sec) BY host` |
| **`timechart`** | Transforming | Aggregates metrics into time buckets (`span=5m`, `span=1h`) for line/column charts. | `... \| timechart span=15m avg(cpu_load) BY host` |
| **`eval`** | Streaming | Creates or modifies a field using math, string functions, `if()`, or `case()`. | `... \| eval duration_min = round(duration_sec / 60, 1)` |
| **`where`** | Filtering | Filters rows using boolean expressions or comparing two fields (`search` cannot compare two fields; `where` can!). | `... \| where free_mb < threshold_mb` |
| **`rex`** | Extraction | Extracts new fields on the fly using named PCRE regular expressions (`(?<field_name>pattern)`). | `... \| rex field=_raw "Error code: (?<err_code>0x[0-9a-fA-F]+)"` |
| **`dedup`** | Filtering | Keeps only the most recent $N$ events per field combination. *(Use `stats latest(...) BY ...` instead when aggregating large datasets!)* | `... \| dedup host` |
| **`lookup`** | Enrichment | Joins events against a static CSV or KV Store table (e.g. mapping `host` → `variant` or `region`). | `... \| lookup host_inventory.csv host OUTPUT variant, site` |

> [!warning] Avoid `join` and `transaction` at Scale — Prefer `stats`
> In Splunk, `join` and `transaction` pull all matching events onto the Search Head in memory and truncate silently at subsearch limits (`50,000` rows). Almost every correlation ("find logon followed by logoff for the same session") can be written $10\times$ faster and without row caps using **`stats earliest(_time) AS start, latest(_time) AS end, values(EventCode) AS codes BY host, session_id`**.

---

## 5. Troubleshooting Universal Forwarder Connectivity

When a host's data is missing from Splunk dashboards, follow this 4-step diagnostic sequence:

| Step | Check | Command / Query | What to Look For |
|---|---|---|---|
| **1. Is the UF service running?** | On the host | `Get-Service SplunkForwarder` | Must be `Running`. |
| **2. Is the UF connected to an Indexer?** | On the host | `& "$env:ProgramFiles\SplunkUniversalForwarder\bin\splunk.exe" list forward-server` | Look under **`Active forwards:`** (if indexers are listed under *Configured but inactive forwards*, check TCP 9997 firewall / TLS certs). |
| **3. Is `inputs.conf` actually active?** | On the host | `splunk btool inputs list --debug` | Verify `disabled = 0` and no higher-precedence `etc/system/local/inputs.conf` is overriding the stanza. |
| **4. What does `splunkd.log` say?** | On the host or in `_internal` | Read `C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log` or search `index=_internal host=<HOST> log_level IN (WARN, ERROR)` | Look for `TcpOutputProc` connection timeouts, `ExecProcessor` script errors, or `Blocked=true` queue backpressure. |

## Sources

- [Splunk Docs — How the Indexer Stores Indexes and Buckets](https://docs.splunk.com/Documentation/Splunk/latest/Indexer/HowSplunkstoresindexes)
- [Splunk Docs — Search Reference (SPL)](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
