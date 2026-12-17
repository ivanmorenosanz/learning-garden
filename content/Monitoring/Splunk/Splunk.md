---
tags: [learning, splunk, monitoring, logging, observability]
created: 2026-10-28
updated: 2026-12-17
last-verified: 2026-10-29
source:
  - https://docs.splunk.com/Documentation/Forwarder/latest/Forwarder/Abouttheuniversalforwarder
  - https://docs.splunk.com/Documentation/Splunk/latest/Admin/Inputsconf
  - https://docs.splunk.com/Documentation/Splunk/latest/Admin/Outputsconf
  - https://docs.splunk.com/Documentation/Splunk/latest/Admin/Wheretofindtheconfigurationfiles
---

# Splunk — Architecture, Universal Forwarder & SPL

> Up: [[Monitoring/Monitoring|Monitoring & Observability Hub]]

Vendor-neutral theory for how **Splunk** collects, parses, indexes, and searches machine data at scale — with a focus on the **Universal Forwarder (`inputs.conf` / `outputs.conf`)**, configuration layering (`btool`), golden-image cloning (`clone-prep-clear-config`), and **SPL (Search Processing Language)**.

---

## The 60-Second Model: Splunk's Distributed Pipeline

Splunk splits log and metric processing across four tiers mapped to four pipeline phases:

```mermaid
flowchart LR
    subgraph Tier1["1. Data Input Tier (On Every Host)"]
        UF["Universal Forwarder (splunkd)<br/>Reads inputs.conf:<br/>• Files (monitor://)<br/>• WinEventLog://<br/>• Perfmon://<br/>• Scripted Inputs (script://)"]
    end

    subgraph Tier2["2. Parsing & Indexing Tier (Central)"]
        IDX["Splunk Indexer(s) (TCP 9997)<br/>Line breaking · Timestamp extraction<br/>Writes Rawdata + tsidx to Buckets<br/>(Hot -> Warm -> Cold -> Frozen)"]
    end

    subgraph Tier3["3. Search & Presentation Tier"]
        SH["Search Head(s)<br/>Runs SPL queries across Indexers<br/>Dashboards · Alerts · Lookups"]
    end

    subgraph Mgmt["Control Plane (Optional)"]
        DS["Deployment Server (TCP 8089)<br/>Pushes apps (inputs/outputs) to UFs"]
    end

    UF -->|"outputs.conf ([tcpout])<br/>Auto-LB + TLS over TCP 9997"| IDX
    SH <-->|"Distributed Search"| IDX
    DS -.->|"Phone home / Deploy apps"| UF
```

| Pipeline Phase | Where It Happens | What It Does |
|---|---|---|
| **1. Input** | **Universal Forwarder (UF)** on each monitored host | Reads raw bytes/events from local files, Windows Event Logs, Perfmon counters, or scheduled scripts (`inputs.conf`) and tags them with `host`, `source`, and `sourcetype`. |
| **2. Parsing** | **Indexer** (or Heavy Forwarder if deployed) | Breaks streams into individual events (`LINE_BREAKER`), parses timestamps (`TIME_PREFIX`, `TIME_FORMAT`), and applies `props.conf` / `transforms.conf` rules. |
| **3. Indexing** | **Indexer** | Compresses raw events into journals and builds high-speed inverted keyword indexes (`.tsidx` files) organized into time-bounded **buckets** (`hot` → `warm` → `cold` → `frozen`). |
| **4. Searching** | **Search Head** + **Indexers** | Parses user **SPL** queries, distributes the scan across indexers, extracts schema-on-read fields, and computes aggregations (`stats`, `timechart`). |

---

## Learning Path in This Folder

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[Monitoring/Splunk/01_Universal_Forwarder_Inputs_Outputs\|01 — Universal Forwarder: inputs.conf, outputs.conf & Cloning]] | 20 min | Write and debug `inputs.conf` (`monitor`, `WinEventLog`, `perfmon`, `script`) and `outputs.conf` (`tcpout`), resolve config precedence with `btool`, and anonymize cloned VDI masters with `clone-prep-clear-config` |
| 2 | [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials\|02 — Indexing Architecture, Buckets & SPL Essentials]] | 20 min | Explain UF vs. HF, bucket lifecycles (`hot`→`frozen`), the 5 default indexed fields, write fast SPL queries (`stats`, `timechart`, `eval`, `rex`, `lookup`), and troubleshoot dead forwarders |
