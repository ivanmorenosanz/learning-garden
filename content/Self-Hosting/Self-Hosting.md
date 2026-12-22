---
tags: [self-hosting, foundations, learning, index]
created: 2026-12-15
updated: 2026-12-22
source:
  - "Proxmox VE documentation — https://pve.proxmox.com/pve-docs/index.html"
  - "Docker documentation — https://docs.docker.com/get-started/"
  - "systemd documentation — https://www.freedesktop.org/software/systemd/man/latest/"
  - "Let's Encrypt: ACME protocol and certificate challenges — https://letsencrypt.org/how-it-works/"
  - "WireGuard: protocol specification — https://www.wireguard.com/protocol/"
  - "Apache CouchDB documentation — https://docs.couchdb.org/en/stable/"
---

# Self-Hosting — Foundations

> Up: [[index|Learning Hub]]

This track is the **vendor-neutral theory underneath a self-hosted server**: what each layer of a self-hosted system actually is, why it exists, and how it works, explained before any specific host, IP address or command ever appears. Read it top to bottom and you will be able to look at any self-hosting setup — your own, a tutorial, or a production incident report — and name the layer that is talking to you. The concrete implementation of these ideas on one particular machine lives in separate operational notes; this track deliberately contains no environment values at all, so nothing here goes stale when a host is rebuilt or a network is renumbered.

That separation is the point. Theory answers *"why did that fail, and in which layer?"* — the applied notes answer *"what is configured on this box, right now?"* When something breaks at 02:00, the theory is what tells you whether you are looking at a dead disk, a full disk, a container that never started, a certificate that expired, a backup that was never online-safe, or an alert that fired forty times because nobody debounced it. Each chapter below builds one layer of that mental model, in dependency order, and ends by handing you to the next.

---

## The 60-Second Mental Model

A self-hosted system is a stack of six layers. Each layer only promises a small thing to the layer above it, and each layer assumes the one below it behaves. Almost every self-hosting failure can be located by asking, top-down or bottom-up: *which layer stopped keeping its promise?*

- **Layer 0 — Metal and hypervisor.** Physical hardware, and the decision of whether each workload gets a full virtual machine, a lightweight OS container, or runs directly on the host. Isolation, passthrough and failure domains are decided here. Covered in [[Self-Hosting/01_Virtualization_Proxmox_VMs_and_LXCs|01 — Virtualization: Proxmox, VMs and LXCs]].
- **Layer 1 — Host operating system, storage and services.** The Linux host itself: the filesystem hierarchy, users and permissions, where disks are mounted, how memory pressure is handled, and the init system that starts everything else. Covered in [[Self-Hosting/02_Linux_Storage_Permissions_and_Systemd|02 — Linux storage, permissions and systemd]].
- **Layer 2 — Containers and workloads.** Applications packaged with their dependencies, running in namespaces with measured resource limits, storing data through deliberate mount choices. Covered in [[Self-Hosting/03_Docker_Containers_and_Networking|03 — Docker, containers and networking]].
- **Layer 3 — Names, certificates and reachability.** How a service on a private home network gets a public name, a trusted TLS certificate, a safe route through NAT, or a private tunnel in. Covered in [[Self-Hosting/04_DNS_TLS_Reverse_Proxies_and_WireGuard|04 — DNS, TLS, reverse proxies and WireGuard]].
- **Layer 4 — Data durability.** Backups that are actually restorable, database-safe copy methods, and synchronisation systems whose conflict behaviour you understand before you trust them. Covered in [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|05 — Data durability, backups and CouchDB sync]].
- **Layer 5 — Observability.** Knowing that something is wrong before your users do: metrics, dashboards, alert rules engineered against alert fatigue, and synthetic uptime checks. Covered in [[Self-Hosting/06_Observability_Monitoring_and_Alerting|06 — Observability, monitoring and alerting]].

```mermaid
flowchart TB
    classDef l0 fill:#fee2e2,stroke:#b91c1c
    classDef l1 fill:#ffedd5,stroke:#c2410c
    classDef l2 fill:#fef9c3,stroke:#a16207
    classDef l3 fill:#dcfce7,stroke:#15803d
    classDef l4 fill:#dbeafe,stroke:#2563eb
    classDef l5 fill:#f3e8ff,stroke:#9333ea

    L5["Layer 5: Observability<br/>metrics, alerts, uptime checks"]
    L4["Layer 4: Data durability<br/>backups, snapshots, sync"]
    L3["Layer 3: Names and reachability<br/>DNS, TLS, proxies, VPN"]
    L2["Layer 2: Containers and workloads<br/>Docker, LXC, Compose"]
    L1["Layer 1: Host OS and storage<br/>Linux, filesystems, systemd"]
    L0["Layer 0: Metal and hypervisor<br/>VMs, containers, passthrough"]

    L0 --> L1 --> L2 --> L3 --> L4 --> L5

    class L0 l0
    class L1 l1
    class L2 l2
    class L3 l3
    class L4 l4
    class L5 l5
```

Read the diagram bottom-up: nothing in Layer 2 can start before Layer 1 has a booted system with mounted disks, and nothing in Layer 3 can be reached before Layer 2 is actually listening. Read it top-down when debugging: if the dashboard is green but users cannot connect, walk down; if the host will not boot, walk up from the bottom.

> [!important]
> **A failure in a lower layer presents as a failure in every layer above it.** A dead disk looks like a crashing database, a missing backup and a red dashboard at the same time. Naming the layer is the first diagnostic step; chapter 06 returns to this from the monitoring side.

> [!tip]
> This track is environment-neutral by design. Examples use generic addresses such as `192.168.1.10` and names such as `app.example.com`. Where a concrete machine implements a concept, the applied note is named — never copied into the theory.

---

## Learning Path in This Folder

The table below is your reading order. Each chapter assumes the layers below it, so read 01 before 02 and 03 before 04; chapters 05 and 06 can be skimmed in that order on a second pass once the stack is running.

| # | Note | Time | You will be able to… |
|---|---|---|---|
| 1 | [[Self-Hosting/01_Virtualization_Proxmox_VMs_and_LXCs\|01 — Virtualization: Proxmox, VMs and LXCs]] | 25 min | Distinguish bare-metal, Type-1 and Type-2 hypervisors, compare full VMs with LXC containers, and explain bridges, Virtio, passthrough and failure domains |
| 2 | [[Self-Hosting/02_Linux_Storage_Permissions_and_Systemd\|02 — Linux storage, permissions and systemd]] | 30 min | Place services in the filesystem hierarchy, reason about UID/GID, ACLs and mount options, split SSD and HDD workloads, and write safe systemd units and timers |
| 3 | [[Self-Hosting/03_Docker_Containers_and_Networking\|03 — Docker, containers and networking]] | 30 min | Explain namespaces, cgroups v2 and overlayfs, choose between bind mounts, volumes and tmpfs, and operate Compose safely — including the `docker.sock` and inode traps |
| 4 | [[Self-Hosting/04_DNS_TLS_Reverse_Proxies_and_WireGuard\|04 — DNS, TLS, reverse proxies and WireGuard]] | 30 min | Trace a request from the public internet through NAT, Dynamic DNS or a tunnel, through a reverse proxy with automatic certificates, and into a private WireGuard network |
| 5 | [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync\|05 — Data durability, backups and CouchDB sync]] | 25 min | Apply the 3-2-1 rule, compute RPO and RTO, copy live databases safely, build hardlink snapshots, and reason about CouchDB revisions, tombstones and sync conflicts |
| 6 | [[Self-Hosting/06_Observability_Monitoring_and_Alerting\|06 — Observability, monitoring and alerting]] | 25 min | Separate metrics, alerting and synthetic checks, choose push or pull telemetry, and engineer alert rules that survive contact with a tired human at 03:00 |

---

## Companion Tracks

This track intentionally stops where neighbouring theory begins. Four companion tracks pick up the threads:

- [[Networking/HTTP/HTTP|HTTP Downloads & Integrity]] — what happens inside an HTTP transfer itself: ranges, resume, checksums and why a finished download is not automatically a correct one. Chapter 04 of this track assumes you can read a status line and a header block.
- [[High Availability]] — what changes when one host is no longer acceptable: replication, failover, and why monitoring a single host is not the same thing as surviving its death. Chapter 06 ends where this track begins.
- [[AI/01_Courses/Agents_MCP_And_SDLC/Agents|AI Agents & MCP]] — agents, tools and the Model Context Protocol as a Layer-2 workload with its own trust boundaries; the container and networking rules in chapter 03 apply to it unchanged.
- [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform]] — serving models as a service: the resource, networking and observability layers of this track applied to inference in particular, including the hardware-transcoding-versus-CPU trade-offs introduced in chapter 01.

## Key takeaways

1. Self-hosting is a six-layer stack, from hypervisor at the bottom to observability at the top, and each layer only assumes the one below it behaves.
2. Most failures present in an upper layer but originate in a lower one; naming the layer is the first diagnostic step.
3. This track is the theory half. Configuration, hostnames and addresses are deliberately kept out of it.
4. Read the chapters in order: 01–03 build the machine, 04 exposes it safely, 05 makes its data survivable, and 06 makes its failures visible.

## Test yourself

1. **A service dashboard shows green, but users on the internet cannot reach the service. Which layers do you check first?**
   ✅ Layer 3 (names, certificates, NAT, proxy) and Layer 2 (is the workload actually listening?) — the dashboard only proves Layer 5, which is downstream of both.

2. **Why does this track use example addresses like `192.168.1.10` instead of a real host's address?**
   ✅ Theory must outlive any single machine. Real environment values belong in separate operational notes, where they can be updated without rewriting the explanation.

3. **Chapter 06 ends by linking to [[High Availability]]. What question does this track deliberately *not* answer?**
   ✅ "What happens when the single host itself dies?" — surviving host failure is high availability, a companion track, not a property of monitoring one box well.

Next chapter: [[Self-Hosting/01_Virtualization_Proxmox_VMs_and_LXCs|01 — Virtualization: Proxmox, VMs and LXCs]] starts at the very bottom of the stack, Layer 0, and asks the first real design question of self-hosting: with one physical machine, how many logical machines should you pretend to have — and what exactly does each kind of pretend machine promise?
