---
tags: [self-hosting, observability, monitoring, alerting, learning]
created: 2026-12-15
updated: 2026-12-15
source:
  - "Prometheus documentation: overview and model — https://prometheus.io/docs/introduction/overview/"
  - "Prometheus documentation: alerting rules and hysteresis patterns — https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/"
  - "Grafana documentation: dashboards and alerting — https://grafana.com/docs/"
  - "Google SRE Workbook: alerting on symptoms, not causes — https://sre.google/workbook/alerting-on-slos/"
---

# 06 — Observability, Monitoring and Alerting

> Up: [[Self-Hosting|Self-Hosting index]] · Prev: [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|05 — Data durability, backups and CouchDB sync]] · Next: [[Self-Hosting/Self-Hosting|Self-Hosting index]]

Every previous chapter built something that can fail: a hypervisor, a filesystem, a container, a certificate, a backup. Layer 5 — **observability** — is how you find out about the failure *from the machine* instead of from a user, a corrupted restore, or a certificate that expired during the night. The beginner's mistake is treating "monitoring" as one tool. It is three distinct jobs with different state, different failure modes and different failure *silences*, and conflating them is how a dashboard ends up green while the service is down. This final chapter separates the three jobs, compares how telemetry can flow, and then spends most of its length on the part everyone under-designs: making alerts a human will still trust after the fortieth false page.

---

## 1. Three layers, three different questions

**Metrics and dashboards** answer *"what is the shape of things over time?"* A metrics system samples numeric time series — CPU percent, disk used, queue depth, backup duration — into a time-series store, and a dashboard renders them. The crucial property is that dashboards are **stateless views**: they show whatever was collected, they page nobody, and an unlooked-at dashboard is indistinguishable from a missing one.

**Stateful alerting** answers *"is something wrong right now, persistently enough to interrupt a human?"* An alert rule evaluates a condition continuously and owns *state*: pending, firing, resolved. When the condition holds long enough (section 3 is mostly about "long enough"), the alert leaves the machine and becomes a notification on your phone. Alerting is the only layer that can wake you — which is precisely why it must be engineered against crying wolf.

**Synthetic uptime checks** answer *"from outside, does the thing a user touches actually work?"* A small checker — ideally not on the same host, for reasons section 4 makes unavoidable — periodically performs the user's journey in miniature: resolve the name, complete the TLS handshake, fetch the front page, check the certificate's remaining validity. Synthetic checks are the only layer that experiences the system the way the internet does, which is how they catch the class of failure internal metrics cannot see: the expired certificate, the DNS record pointing at the wrong place, the proxy returning 502 while every container reports healthy.

The table frames the separation as a diagnostic tool: when reality and monitoring disagree, the disagreement itself tells you which layer lied.

| Layer | Question it answers | State it owns | Classic blind spot |
|---|---|---|---|
| Metrics / dashboards | "What has the shape been?" | Time-series history | Green graphs, dead service (wrong thing measured) |
| Stateful alerting | "Wrong long enough to page?" | Firing/resolved per rule | Alert fatigue; the muted channel |
| Synthetic checks | "Can an outsider still use it?" | Last success/failure per check | Checks the door while the house is fine (or vice versa) |

> [!important]
> **A service can be simultaneously healthy in one layer and down in another** — containers running (metrics fine), certificate expired (synthetic failing), nobody alerted because the disk rule's threshold was never crossed. You need all three layers precisely because each is blind to the others' failures.

## 2. Push versus pull: who initiates the telemetry?

Telemetry has to travel from the measured thing to the store, and there are two directions to send it.

**Pull** (the Prometheus model): the monitoring server periodically *scrapes* each target's metrics endpoint — `node_exporter` on a host, an `/metrics` handler in an application. Pull's great property is honesty about absence: if a target stops answering, the scrape fails and the *missing data itself* becomes a signal ("instance down"), with no extra machinery. Its cost is reachability: the collector must be able to connect *to* every target, which is awkward across NAT boundaries and impossible for targets that exist briefly (a container that lives for ninety seconds between scrapes is invisible).

**Push**: each agent sends its metrics (or a heartbeat) *to* a gateway when it has something to say. Pushing crosses NAT freely and suits ephemeral jobs — a backup script that runs nightly can push its exit status and duration, and the *absence* of the expected nightly push is itself the alert (a dead-man's switch). Push's weakness is the mirror of pull's strength: a silent agent looks exactly like a healthy one unless the gateway explicitly models expected cadence, so push systems need heartbeat-age alerts by construction.

```mermaid
flowchart LR
    classDef svc fill:#dbeafe,stroke:#2563eb
    classDef mon fill:#dcfce7,stroke:#15803d
    classDef alert fill:#fee2e2,stroke:#b91c1c

    HOST["Host and services<br/>exporters, backup jobs"]
    COL["Collector / time-series store<br/>dashboards render here"]
    RULES["Alert rules<br/>debounce, hysteresis, cooldown"]
    EXT["External synthetic checker<br/>different network, different host"]

    HOST -->|"pull: scrape /metrics<br/>absence is signal"| COL
    HOST -->|"push: heartbeat + exit status<br/>from jobs behind NAT"| COL
    COL --> RULES -->|"notification"| EXT
    EXT -.->|"independent: can see<br/>the monitor itself die"| COL

    class HOST svc
    class COL mon
    class RULES alert
    class EXT mon
```

> [!tip]
> **On one home host, run both shapes deliberately:** pull for the long-lived services living beside the collector (absence-is-signal is free), push for scheduled jobs (backups, syncs) whose *expected silence* must be alerted on. Chapter 02's silent-cron trap is exactly a missing push heartbeat that nobody modelled.

## 3. Alert fatigue is an engineering problem with engineering fixes

An alert that fires falsely fifty times does not get fixed fifty times; it gets muted once, and then the fifty-first — the real disk-full at 03:00 — arrives in a channel nobody reads. **Alert fatigue** is therefore not a discipline problem but a design problem, and it has known mechanical countermeasures. Each rule on a real system should be able to answer for all five:

- **Sustained-check debounce.** A single bad sample is weather; ten bad minutes is climate. Require the condition to hold continuously for a duration (`for: 10m`) before firing. A CPU spike during a backup window, a network blip, a container restart — all become non-events, while a genuinely stuck service still pages, ten minutes later and *correctly*.
- **Hysteresis (separate fire and clear thresholds).** If a disk alerts at >90% used, it must not clear at the same line it crossed on the way up — values oscillating around 90% would flap fire/resolve/fire per sample. Instead: fire above 90%, clear only below 85%. The dead-band between the thresholds absorbs oscillation; the alert changes state on *conviction*, not on noise.
- **Recovery confirmation.** Symmetrically, require N *consecutive good* checks before declaring resolved. One lucky successful probe inside a flapping outage should not close the incident and reopen it ninety seconds later — each transition is a notification, and notification spam is the fatigue being engineered against.
- **Per-alert cooldowns.** After an alert fires (or resolves), suppress re-notification of the *same* alert for a minimum interval. A service that crash-loops every four minutes is one incident with a long tail, not fifteen incidents.
- **Parent–child suppression.** Alerts form a dependency tree: router down, switch down, host down, then *every service on the host* failing. Paging for all forty children is strictly worse than paging for the one parent. Suppression rules say: if the parent is firing, children stay quiet until the parent clears — the single root-cause alert carries the actionable information, and the children resume (or clear silently) when the parent resolves.

> [!warning]
> **Every alert you write is a promise to a future tired human.** Before shipping a rule, state its debounce, its clear threshold, its cooldown and its parent. A rule that cannot answer those questions will be muted by the third false fire — taking the real incident with it.

```ini
# Prometheus-style rule sketch: debounce (for), hysteresis thinking, cooldown posture
groups:
  - name: host
    rules:
      - alert: DiskAlmostFull
        expr: host_filesystem_avail_bytes{mountpoint="/srv"} / host_filesystem_size_bytes{mountpoint="/srv"} < 0.10
        for: 15m                      # debounce: sustained only
        labels:
          severity: warning
        annotations:
          summary: "/srv below 10% free for 15m — check chapter 05 snapshots"
      # Clear condition is deliberately stricter in the dashboard/resolver:
      # resolve only above 15% free, so values hovering near 10% do not flap.
```

## 4. Synthetic checks: the outside view, including the monitor's own blind spot

Synthetic checks deliberately stand *outside* the system they judge — a different host, ideally a different network and provider — and perform the user's transaction: DNS resolution, TCP connect, TLS handshake with certificate-chain and **expiry-days** validation, HTTP status and body sanity. Their unique catches are worth listing because internal monitoring structurally misses them: certificates expiring while the service runs perfectly (chapter 04's ACME renewals usually prevent this; the check verifies that assumption), DNS records pointing at a stale address after a move, a proxy misrouting while backends report healthy, and the home connection itself being down in a way the LAN cannot see.

The same externality solves Layer 5's deepest problem on a single host: **the monitor shares fate with the monitored.** If the host dies, its dashboards, its alert rules and its notifier die in the same instant — a perfectly designed monitoring stack that can never report the one failure that matters most. An external synthetic checker is the minimal independent witness: it needs no access to internals, it keeps watching when everything home-grown is dark, and its "everything is unreachable" page is the one alert that correctly means *the host itself*. That is the bridge to the companion track:

> [!important]
> **Observability on a single host is not high availability.** Monitoring tells you quickly and precisely that your one host is dead; it does nothing to keep the service alive. Surviving host loss requires replication and failover across hosts — the subject of [[High Availability]], where this track's failure-domain language from chapter 01 becomes design input.

## Key takeaways

1. Three distinct layers: metrics/dashboards (shape over time, stateless), stateful alerting (wrong long enough to page, owns incident state), and synthetic checks (the outsider's user journey). Each is blind to the others' failures — a service can be green in one and down in another.
2. Pull telemetry (scrape `/metrics`) makes absence a signal but needs reachability; push telemetry (agents and job heartbeats to a gateway) crosses NAT and models scheduled work as a dead-man's switch, but silence means nothing unless cadence is explicitly alerted on.
3. Alert fatigue is a design flaw, not a human flaw. Debounce with sustained `for:` checks, clear with hysteresis thresholds and recovery confirmation, rate-limit with per-alert cooldowns, and suppress children when a parent is firing.
4. Synthetic checks from an external vantage catch the failures internal metrics cannot: expired certificates, wrong DNS, broken proxy paths — and the death of the monitored host itself.
5. Monitoring a single host perfectly still loses everything when the host dies. Observability is not high availability; that requires replication, which is [[High Availability]]'s subject.

## Test yourself

1. **Dashboards are green, users report the site down, and the certificate expired yesterday. Which layer failed to notice, and which layer should have?**
   ✅ Metrics/alerting: they measured the healthy host and services, not the user journey. The synthetic check layer (TLS handshake + expiry validation from outside) is the one designed to catch exactly this.

2. **A nightly backup stops running. With pull-only monitoring, why might nothing alert for a week?**
   ✅ Pull scrapes long-lived targets; a job that emits nothing between runs produces no absence signal. Push heartbeats with expected-cadence (dead-man's switch) alerting model scheduled work — silence itself becomes the alert.

3. **A disk alert fires and clears four times in an hour as usage hovers at the threshold. Name two mechanical fixes.**
   ✅ Hysteresis: fire above 90%, clear only below 85% (dead-band absorbs oscillation); plus recovery confirmation requiring consecutive good checks before resolving. A per-alert cooldown additionally caps notification rate.

4. **The router dies. Without suppression, how many alerts fire, and what does parent–child suppression do instead?**
   ✅ One per dependent service — potentially dozens, all saying the same thing. Suppression pages only for the parent (the router/host); children stay quiet while it fires and re-emerge or clear silently when it resolves.

5. **Your monitoring host is also your service host, and it suffers a total failure. What page do you receive, from what?**
   ✅ None from the home stack — dashboards, rules and notifier died with the host. Only an external synthetic checker (independent witness) can report "everything unreachable", which is the host-is-dead signal.

Next chapter: [[High Availability]] picks up exactly where this track's failure-domain language leaves off — replication, failover and quorum as the design answer to the single-host fate that Layer 0 introduced in chapter 01 and Layer 5 just admitted it cannot fix. Reaching it, you now hold the full stack: metal, host, containers, names, durability and observability, each understood well enough to break — and to be believed — on purpose.
