---
tags: [learning, monitoring, observability, logging, splunk, hub]
created: 2026-12-15
updated: 2026-12-17
---

# Monitoring & Observability Hub

> Up: [[index|Learning Hub]] · Related: [[Self-Hosting/06_Observability_Monitoring_and_Alerting|Self-Hosting Observability]] · [[Core Knowledge/Core Knowledge|Core Knowledge Hub]]

How telemetry gets off hosts, into searchable indexes and metrics stores, and onto dashboards or alerts before users notice an outage. This domain collects environment-neutral monitoring, log-aggregation, and alerting theory.

## Study Tracks in `Learning/Monitoring/`

| # | Track | Scope | Notes |
|---|---|---|---|
| 1 | **[[Monitoring/Splunk/Splunk\|Splunk Architecture, Universal Forwarder & SPL]]** | Universal Forwarder vs. Heavy Forwarder, `inputs.conf` (`monitor`, `WinEventLog`, `perfmon`, scripted inputs), `outputs.conf` (`tcpout`, load balancing, queues), configuration precedence & `btool`, golden-image `clone-prep-clear-config`, Indexer buckets (`hot`/`warm`/`cold`/`frozen`), and SPL essentials | `Splunk.md` + Notes `01`–`02` |

## Companion Track

- **[[Self-Hosting/06_Observability_Monitoring_and_Alerting|06 — Observability, monitoring and alerting]]** — companion Linux/self-hosted metrics, synthetic checks, and anti-fatigue alert design.
