---
tags: [learning, high-availability, ha, reliability, rto, rpo, quorum, fencing]
created: 2026-11-29
updated: 2026-12-17
source:
  - https://pve.proxmox.com/pve-docs/chapter-ha-manager.html
  - https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_high_availability_clusters/assembly_getting-started-with-pacemaker-configuring-and-managing-high-availability-clusters
  - https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_high_availability_clusters/assembly_configuring-fencing-configuring-and-managing-high-availability-clusters
---

# 01 — Availability, Failure Domains, Quorum and HA Patterns

> Up: [[High Availability|High Availability index]]

## 1. What high availability really means

A service is highly available when it can continue operating, or recover automatically, after a component fails. High availability is therefore a **system property**, not a feature of one binary. It depends on hardware, network, storage, software, operations and the way state is replicated.

The simplest way to reason about availability is to compare allowed downtime with the value of the service:

| Availability | Approximate downtime per year | Typical interpretation |
|---:|---:|---|
| 99% | 3.65 days | A best-effort home service may accept this |
| 99.9% | 8.76 hours | A reasonable target for a home-lab dashboard |
| 99.99% | 52.56 minutes | Requires automatic failover and operational discipline |
| 99.999% | 5.26 minutes | Very difficult and expensive; usually needs multiple independent failure domains |

The table matters because each additional nine is not a small improvement. Moving from 99.9% to 99.99% reduces the annual downtime budget from hours to minutes. That is why HA designs become progressively more complex: the remaining failures are rarer, harder to detect and more expensive to eliminate.

> [!important] Availability is measured at the service boundary
> A cluster can have every node running and still be unavailable to users if the floating IP, TLS certificate, load balancer or state store is down. Measure the user-visible endpoint, not only the process.

---

## 2. RTO and RPO: two different promises

Before choosing a design, define **how quickly** the service must recover and **how much data** may be lost. These are separate objectives:

- **RTO — Recovery Time Objective:** maximum acceptable time until the service is usable again.
- **RPO — Recovery Point Objective:** maximum acceptable age of the data recovered after the failure.

A backup taken every night may have an RPO of 24 hours. A synchronous block replica may have an RPO near zero for acknowledged writes. Neither statement says anything about RTO: restoring a large backup can still take hours.

For a small home-lab service, a practical target might be:

- **RTO:** 5 minutes;
- **RPO:** 1 minute;
- **endpoint:** the same IP or DNS name before and after failover;
- **client behaviour:** agents reconnect without re-enrollment and browsers reconnect their SSE stream.

> [!example] Why the distinction matters
> If the service fails at 12:00 and the last replicated state is from 11:59:40, the RPO is 20 seconds. If the standby becomes healthy at 12:03, the RTO is 3 minutes. A design can meet one objective and miss the other.

---

## 3. Failure domains and single points of failure

A **failure domain** is a set of components that can fail together. Two web servers on the same motherboard share a failure domain. Two servers in the same room may share power, cooling or network failures. True independence requires deliberately separating those dependencies.

Common failure domains include:

- physical host and motherboard;
- power supply, UPS and electrical circuit;
- local disk and storage controller;
- hypervisor and management plane;
- virtual bridge and physical switch;
- LAN subnet, router and firewall;
- shared storage array;
- DNS, DHCP or certificate authority;
- the monitoring system itself.

A **single point of failure (SPOF)** is any component whose failure breaks the service. Redundancy removes a SPOF only when the redundant components do not share the same failure domain.

> [!warning] The same-host standby trap
> Running a service in an LXC and a second copy in a VM on the same Proxmox host protects against an LXC or process crash. It does not protect against the host failing, because both copies disappear together. This is improved restartability, not host high availability.

---

## 4. Redundancy, clustering and backups are different

These terms are often used as synonyms, but they solve different problems:

- **Redundancy** adds extra capacity or components, such as two disks or two power supplies.
- **Clustering** coordinates multiple nodes so they can detect failures and move work.
- **Fault tolerance** hides a failure so users may not notice it at all.
- **Backup and restore** recovers data after loss, corruption or accidental deletion.
- **Disaster recovery** restores service after a larger event, often in another location.

A RAID array can protect against one disk failure, but it does not protect against accidental deletion, malware or loss of the whole server. A cluster can restart a service on another node, but if its only state copy is corrupt, it merely restarts the corruption.

> [!important] Replication is not backup
> Synchronous replication copies every write, including mistakes. Offline, retained backups are still required. HA answers “how do we keep running?”; backup answers “how do we recover the data?”

---

## 5. Quorum: deciding who may act

A distributed cluster must make decisions even when some nodes cannot communicate. **Quorum** is the minimum number of votes required to form a valid majority and make changes.

For a cluster with `N` voting nodes, a majority is:

```text
floor(N / 2) + 1
```

Examples:

| Voting nodes | Quorum | Failure tolerance |
|---:|---:|---|
| 1 | 1 | None |
| 2 | 2 | A split 1–1 has no majority |
| 3 | 2 | One node can fail |
| 5 | 3 | Two nodes can fail |

Two-node clusters are dangerous because a network partition can leave one node on each side, and neither side has a majority. A third lightweight voter, such as a qdevice, can reduce this risk, but it does not replace careful failure-domain design.

> [!tip] Odd voter counts are intentional
> Three or five voters are common because they provide clear majority rules without the split-brain ambiguity of an even two-node cluster.

---

## 6. Fencing and split-brain

Quorum decides who may act. **Fencing** ensures that a node which must not act is actually prevented from acting.

Fencing can be:

- power fencing through a managed PDU or IPMI/iDRAC/iLO;
- storage fencing that revokes access to shared disks;
- a watchdog that reboots an isolated node;
- network fencing that blocks traffic from the old active node.

Without fencing, an old active node may continue writing after the cluster has promoted a new one. That condition is called **split-brain**, and it can produce divergent databases, duplicate service instances or corrupted storage.

```mermaid
flowchart LR
  PART["Network partition"] --> OLD["Old active node<br/>still believes it is primary"]
  PART --> NEW["New node<br/>promoted by majority"]
  OLD -->|"must be fenced"| STOP["Stop / reboot / revoke storage"]
  NEW --> WRITE["Single writer resumes"]
```

> [!warning] Fencing is a data-integrity feature
> Pacemaker and Proxmox HA require fencing for safe failover. “The old node will probably die” is not a fencing strategy. The cluster needs a way to guarantee that it can no longer write.

---

## 7. Active/passive versus active/active

Once quorum and fencing are understood, the next decision is how many instances serve traffic at once.

### Active/passive

In **active/passive**, one instance serves traffic and another waits to take over. This is the simplest HA pattern for stateful applications because only one instance writes at a time.

Benefits include:

- easier state consistency;
- simpler capacity planning;
- lower licence and resource cost;
- natural fit for local JSON state, file services and small databases.

The cost is that standby capacity is idle most of the time, and failover is usually brief but not seamless.

### Active/active

In **active/active**, multiple instances serve traffic simultaneously. This improves capacity and can make individual node failures almost invisible, but only if the application is designed for concurrent access.

Requirements usually include:

- a shared, replicated database;
- stateless application nodes or shared session state;
- a load balancer with health checks;
- idempotent writes and concurrency control;
- distributed caching or pub/sub where needed;
- a clear strategy for schema changes and rolling upgrades.

> [!important] Two processes do not automatically make active/active
> If two service instances each write their own `state.json`, they diverge. A load balancer does not solve that. Active/active is an application architecture, not just a network setting.

---

## 8. State is the hardest part

Compute is easy to duplicate. Correct state is harder. Before designing HA, classify every piece of state:

| State type | Example | Typical strategy |
|---|---|---|
| Reconstructable | Static application files | Reinstall from source or image |
| Configuration | `.env`, certificates | Versioned secret/config management plus backup |
| Session state | Browser login cookie | Shared signing secret or shared session store |
| Operational state | Agent hashes, latest metrics | Single-writer replicated store |
| Historical data | Metrics and events | Database with replication and retention |
| Identity | TLS private key, agent tokens | Secure backup and controlled distribution |

The replication strategy must match the state. Copying application code every minute does not protect enrollment hashes. Sharing only the TLS certificate does not preserve history. Backing up only `state.json` does not reconstruct the LXC or its service unit.

This is why a service whose entire mutable state is local to one process and one JSON file is a good active/passive candidate but a poor active/active candidate.

---

## 9. Stable network identity and health checks

Failover is useless if clients do not know where to connect. HA designs therefore use a stable endpoint:

- a floating IP managed by keepalived or a cluster resource agent;
- a DNS name with a short TTL;
- a load balancer VIP;
- or, in a VM/CT platform, an IP that moves with the guest.

Health checks must verify the **service**, not merely the host. A process can be running while the API is broken, the disk is full or TLS is misconfigured. Useful checks include:

- HTTP `/api/health` through the real TLS endpoint;
- disk space and filesystem health;
- replication health and split-brain state;
- quorum and fencing status;
- application-specific read/write tests.

Checks that are too aggressive cause false failovers. Checks that are too slow hide outages. Tune detection time, retry count and failback policy together.

---

## 10. Applying the concepts to a home lab

A home lab rarely needs the same availability as a payment platform, but it can still benefit from disciplined design. A sensible maturity path is:

1. **Document the service and its dependencies.**
2. **Back up configuration and state off-host.**
3. **Test a restore.**
4. **Add independent health monitoring.**
5. **Add a warm standby on an independent host if the service matters.**
6. **Add quorum, fencing and automatic failover.**
7. **Only then consider active/active.**

For a service running on a single Proxmox node, true host HA is not yet possible. The highest-value improvement is a tested backup of the service's container. The next architectural decision is whether to add an independent application host for active/passive failover or grow into a three-node Proxmox cluster with shared storage.

---

## Key takeaways

- HA is a system property; redundancy in one component does not remove every SPOF.
- RTO and RPO are different and must be defined before choosing a design.
- Same-host standby protects against some software failures, not host failure.
- Quorum prevents ambiguous decisions; fencing prevents the old active node from writing.
- Active/passive is simpler for stateful services; active/active requires application changes.
- Replication is not backup, and a backup is not HA.
- Stable network identity, correct TLS and meaningful health checks are part of the service.
- For the current home lab, backups are the prerequisite; automatic HA requires independent hardware and shared/replicated state.

---

## Test yourself

**1. A service backup is taken nightly. What is its approximate RPO?**  
✅ Up to 24 hours, assuming no more recent copy.

**2. A service runs twice on the same Proxmox host. Is this host HA?**  
✅ No. Both instances share the `host-1` failure domain.

**3. Why can a two-node cluster be problematic during a network partition?**  
✅ Each side may have one vote, so neither has a majority; without quorum and fencing, split-brain is possible.

**4. What is the difference between RTO and RPO?**  
✅ RTO is time to restore service; RPO is how much recent data may be lost.

**5. Why is `rsync` every minute not equivalent to synchronous replication?**  
✅ It creates a non-zero RPO and can diverge or overwrite newer state unless single-writer and fencing rules are enforced.

**6. What must change before the service can safely run active/active?**  
✅ It needs a shared replicated database or equivalent state layer, shared session handling, concurrency-safe ingestion and SSE fan-out.

**7. Does Proxmox HA make backups unnecessary?**  
✅ No. HA restarts service; it does not retain historical copies of deleted or corrupt data.

Next: return to [[High Availability|High Availability index]].