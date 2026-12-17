---
tags: [self-hosting, docker, containers, networking, learning]
created: 2026-12-15
updated: 2026-12-15
source:
  - "Docker documentation: Get started and concepts — https://docs.docker.com/get-started/"
  - "Docker documentation: Networking — https://docs.docker.com/engine/network/"
  - "Docker documentation: Volumes and bind mounts — https://docs.docker.com/engine/storage/"
  - "Docker Compose documentation — https://docs.docker.com/compose/"
  - "Linux man-pages: namespaces — https://man7.org/linux/man-pages/man7/namespaces.7.html"
  - "Linux Kernel documentation: overlayfs — https://docs.kernel.org/filesystems/overlayfs.html"
---

# 03 — Docker, Containers and Networking

> Up: [[Self-Hosting|Self-Hosting index]] · Prev: [[Self-Hosting/02_Linux_Storage_Permissions_and_Systemd|02 — Linux storage, permissions and systemd]] · Next: [[Self-Hosting/04_DNS_TLS_Reverse_Proxies_and_WireGuard|04 — DNS, TLS, reverse proxies and WireGuard]]

Chapter 01's LXC containers shared a kernel to be fast; chapter 02 gave the host the storage, permissions and supervision to stand on. **Docker** sits exactly on those two foundations and adds the thing neither provides: a *portable package* for a workload. An LXC container is a partition of one specific host; a Docker **image** is the same idea — namespaces, cgroups, a root filesystem — frozen into a file that runs identically on any Docker host. This chapter explains the mechanisms honestly (they are the same kernel features you met in chapter 01), then walks the four decisions Docker forces on every service: where its data lives, how its network is shaped, how its lifecycle is driven, and which of its conveniences are actually loaded weapons.

---

## 1. The kernel machinery: namespaces, cgroups v2, overlayfs

Strip away the CLI and a container is three kernel features composed — the same trio from chapter 01, now orchestrated by a daemon:

- **Namespaces** give the illusion of privacy: separate PID, network, mount, UTS (hostname) and user namespaces mean the process sees only its own processes, interfaces and filesystem root. A container's `ps` shows its own world; its `ip addr` shows only its virtual interfaces.
- **cgroups v2** give the accounting: the unified hierarchy (`/sys/fs/cgroup`) enforces memory limits (`memory.max`), CPU shares and caps, and I/O weights per container. When chapter 02's `earlyoom` kills a runaway process, it is usually a container that blew through *host* memory while its cgroup cap was either absent or set too generously to matter.
- **overlayfs** gives the layered filesystem: an image is a stack of read-only **layers**; starting a container adds one thin writable **upper layer** on top. Reads fall through to the layer that owns the file; writes copy up into the upper layer (copy-on-write). Deleting the container discards only the upper layer — the image layers are untouched and reusable by the next container. This is why containers start instantly and why `docker commit` and rebuilds are cheap: nothing is copied until it changes.

> [!important]
> **An image is immutable; a container is a running instance with a disposable upper layer.** Anything written outside a declared data location lives in that upper layer and dies with the container. That single fact explains half of all "Docker ate my work" stories — persistence must be *declared*, which is the next section.

```mermaid
flowchart TB
    classDef layer fill:#fef3c7,stroke:#d97706
    classDef run fill:#dbeafe,stroke:#2563eb

    IMG["Image: read-only layers<br/>base OS, dependencies, application"]
    UP["Container upper layer<br/>writable, discarded on removal"]
    VOL["Declared data location<br/>survives container removal"]
    IMG --> UP
    UP --> VOL

    class IMG layer
    class UP,VOL run
```

## 2. Where data lives: images, bind mounts, volumes, tmpfs

Docker offers three ways to give a container somewhere persistent to write, and they differ in *who can see the files* — which is the property that decides backup, debugging and chapter 01's UID-mapping pain:

| Mechanism | What it is | Files visible on host? | Typical use |
|---|---|---|---|
| Container writable layer | The overlayfs upper layer itself | Indirectly, under Docker's storage dir | Scratch only; never valuable data |
| **Bind mount** (`-v /srv/app/data:/data`) | A host directory (or file) grafted into the container at a path | **Yes, directly** — same inodes, same UID-mapping rules as chapter 01 | Service state under `/srv`, shared media, config you edit by hand |
| **Named volume** (`-v appdata:/data`) | A Docker-managed directory under `/var/lib/docker/volumes` | Opaque unless you inspect via a helper container | State you never edit directly; easy per-service lifecycle |
| **tmpfs** (`--tmpfs /run`) | RAM-backed filesystem, empty at every start | No — vanishes on restart | Runtime sockets, caches that must start clean |

```yaml
# compose.yaml fragment: one of each kind, on purpose
services:
  app:
    build: .
    ports:
      - "127.0.0.1:8080:8080"          # loopback-only publish (chapter 04)
    volumes:
      - /srv/app/data:/data            # bind mount: state you back up and inspect
      - app-cache:/cache               # named volume: declared below
    tmpfs:
      - /tmp                           # RAM-backed scratch, empty at every start
volumes:
  app-cache:
```

Bind mounts are the self-hosting default for state because chapter 05 can back up `/srv/app/data` with ordinary files, and you can `ls` it without asking Docker. Named volumes win when the data is internal machinery (a database's working files you will restore as a unit, not browse). tmpfs is for the opposite of persistence: sockets and scratch that *must* not survive a restart.

> [!tip]
> **A bind-mounted file is the same file.** Editing it on the host edits the container's world — including, as section 5 shows, the inode-replacement trap that makes this literally not true for one very common tool.

## 3. Networking: bridges with DNS, or host mode with none

By default every container joins a **bridge network** — effectively a private virtual LAN per Compose project (`docker0` for the default bridge). Three properties define life on a bridge:

1. **Container-to-container traffic uses names.** Docker runs an embedded DNS resolver (at `127.0.0.11` inside containers on custom networks); a service named `db` in the same Compose file is reachable at the hostname `db`, at its container port, with no IP bookkeeping. Rename the service and the DNS follows.
2. **Traffic from the host or LAN reaches a port only if you publish it**: `ports: ["8080:8080"]` maps a host port to the container port (the left side is the host, optionally bound to a specific host address such as `127.0.0.1`). Unpublished ports are reachable only from inside the bridge.
3. **Outbound traffic is NATed** through the host, so containers can reach the internet and the LAN without extra configuration.

**`network_mode: host`** throws this away deliberately: the container shares the host's network namespace outright. There are no published ports to declare — the process binds its listening socket directly on the host, on the host's interfaces, including **loopback**: a service bound to `127.0.0.1:8080` on the host is reachable at `127.0.0.1:8080` from the host and from host-mode containers, exactly as if it were a native process. Host mode is the right tool when a service genuinely needs LAN broadcast discovery, mDNS, or to see the host's real interface list (network monitors, some media servers). Its costs are equally real: **port conflicts** become your problem (two host-mode services cannot both take `8080`), container network isolation drops to zero, and the bridge's DNS conveniences vanish. Choose it per-service, with a reason you can say out loud.

```mermaid
flowchart LR
    classDef host fill:#dbeafe,stroke:#2563eb
    classDef cont fill:#dcfce7,stroke:#15803d
    classDef pub fill:#fef3c7,stroke:#d97706

    HOST["Host and LAN<br/>192.168.1.10 (example)"]
    BR["Compose bridge network<br/>embedded DNS: db, app, cache"]
    PUB["Published port<br/>127.0.0.1:8080 to container 8080"]
    HOSTNET["Host network namespace<br/>binds directly, incl. loopback"]

    HOST -->|"published ports only"| PUB --> BR
    HOST -.->|"same loopback and interfaces"| HOSTNET

    class HOST host
    class BR cont
    class PUB pub
    class HOSTNET host
```

> [!warning]
> **Bind published ports to `127.0.0.1` unless a service truly needs LAN reachability.** The default publish binds all host interfaces — including any public-facing one chapter 04 creates. Loopback-only publishing plus a reverse proxy in front (chapter 04) is the standard safe shape; "it worked when I tested from the same box" is how services end up silently world-exposed.

## 4. Compose lifecycle: up, recreate, and the `$$` escape

**Docker Compose** declares a set of services in `compose.yaml` and drives their lifecycle. The verbs worth internalising:

- `docker compose up -d` — create and start everything, detached. Idempotent: run it again and it reconciles.
- `docker compose ps` / `logs [-f] <service>` — state and output, straight from the daemon.
- `docker compose pull` — fetch newer images *without* starting anything. Pulling is not deploying.
- `docker compose up -d --force-recreate` — throw away the running containers and rebuild them from the current Compose file and images.

That last verb exists because of a fundamental rule: **a running container is immutable against config edits.** Change an environment variable, a volume or a port in `compose.yaml` and run plain `up -d` — Compose *will* notice and recreate changed services, but subtleties (a changed Dockerfile layer, a rebuilt image with the same tag) can leave you debugging a container that does not match the file you are reading. `--force-recreate` is the honest "make reality match the declaration" button; use it whenever the running thing surprises you.

The other Compose trap is textual. Compose interpolates `${VAR}` in the Compose file from your shell environment or a `.env` file *before* the container ever sees it. When the container's own entrypoint script needs a literal `$VAR` at runtime — shell parameter expansion inside the container, nginx variables, a healthcheck like `curl -f http://localhost:$PORT/` written inline — you must escape the dollar as **`$${VAR}`** in the Compose file so Compose leaves it alone and the container receives `${VAR}` literally. Unescaped, Compose substitutes (possibly empty) host-side values and the entrypoint breaks in ways that look like application bugs.

> [!example]
> `command: sh -c 'echo $${HOME} > /run/home.txt'` in `compose.yaml` — Compose passes `${HOME}` through untouched, and the *container's* shell expands it. Without the doubled dollar, Compose expands `${HOME}` first, on the host, at `up` time.

## 5. The `docker.sock` and the bind-mount inode trap

Two footguns recur so reliably they deserve named sections.

**`docker.sock` is root.** Mounting `/var/run/docker.sock` into a container (common for dashboards and watchdogs that manage other containers) hands that container full control of the daemon: it can start a *new* container with the host root filesystem bind-mounted and a shell in it. The mounted service did not need to be malicious — any bug or compromise inside it now inherits host root. Mitigations, in order of honesty: don't mount it; mount a read-only socket proxy that whitelists read endpoints; or run the daemon rootless. A monitoring container that can restart your database is, at minimum, a decision to write down.

**Bind-mounted files that refuse to change.** Edit a bind-mounted config file on the host with `sed -i` and the service inside the container keeps serving the *old* content — forever, until recreated. The mechanism is inodes: `sed -i` does not edit in place; it writes a new temporary file and renames it over the original, which creates a **new inode**. The bind mount, established at container start, points at the *old* inode; the rename replaced the directory entry, not the object the mount references. The container happily reads its pinned inode while the host shows new content at the same path. Fixes, any of which: edit the file from *inside* the container/at the mounted path in a way that preserves the inode (`sed -i`'s `--follow-symlinks` aside, in-place editing tools and `cp` overwrite-by-truncation preserve it); restart/recreate the container so the mount re-resolves the path; or avoid single-file bind mounts for config you edit often — mount the *directory* instead, so renames inside it are visible. (This is also why editors that save atomically-by-rename cause the same confusion.)

> [!warning]
> **"The config file changed but the service didn't notice" is an inode problem until proven otherwise.** Compare with `ls -i` on the host path and inside the container — different inode numbers, same pathname, mystery solved.

## 6. Housekeeping traps: prunes and boot-order races

**`docker image prune -af`** deletes every image not referenced by a running container — including the rollback tag you were keeping, the previous version you meant to fall back to, and the debug image you built yesterday. Dangling-image pruning (`docker image prune` alone) removes only untagged layers and is safe housekeeping; `-a` widens the blast radius to your entire local catalogue. On a host whose next deployment may be an offline rollback over a slow link, those "unused" images *are* the backup plan. Prune images deliberately, by tag, with the rollback decision made consciously.

**Boot-order mount races.** At boot, Docker may start a container bound to `/mnt/data/app` *before* the HDD carrying `/mnt/data` has mounted. The mount point is then just an ordinary empty directory on the root filesystem; the container starts happily, writes its state into that shadow directory on the system disk — and when the real disk mounts seconds later, the shadow directory is hidden *under* the mount, its contents intact but unreachable, while the service believes its data is empty and initialises fresh. The service looks broken in exactly the way chapter 02 predicted, and the "lost" data is sitting under the mount point. Defences stack: systemd mount dependencies (`After=mnt-data.mount`, `RequiresMountsFor=` on services sharing the host's boot), Compose `depends_on` cannot order mounts (it orders containers, not host devices), and a startup sanity check that the expected data is present before the service initialises onto it.

```mermaid
sequenceDiagram
    participant Boot as "Boot"
    participant Docker as "Docker daemon"
    participant CT as "Container"
    participant Disk as "Data disk"
    Boot->>Docker: start containers
    Docker->>CT: start with bind /mnt/data/app
    Note over CT: /mnt/data is still an empty<br/>directory on the system disk
    CT->>CT: initialises state in shadow directory
    Boot->>Disk: mount completes, covers shadow directory
    Note over CT,Disk: service sees empty data;<br/>real state hidden under the mount
```

## Key takeaways

1. A container is namespaces (privacy) + cgroups v2 (limits) + overlayfs layers (cheap, disposable root), orchestrated by the daemon. The writable layer dies with the container — persistence must be declared.
2. Bind mounts expose files on the host (backup and inspect freely); named volumes hide them in Docker's estate; tmpfs forgets everything on restart. Choose by who needs to see the data.
3. On a bridge network, services find each other by Compose service name via embedded DNS, and host/LAN reachability requires an explicit published port — bind it to `127.0.0.1` by default. `network_mode: host` trades all of that for direct binding, including loopback, at the cost of port conflicts and isolation.
4. Compose reconciles declarations to reality: `up -d`, `pull` (fetch only), `--force-recreate` (honest rebuild). Escape container-side variables as `$${VAR}` or Compose expands them on the host.
5. `/var/run/docker.sock` mount equals host-root capability for that container; and `sed -i` edits replace the inode a file bind mount points at, so the container never sees the change.
6. `docker image prune -af` deletes your rollback images too, and a container started before its disk mounted initialises into a shadow directory that the real mount then hides.

## Test yourself

1. **A service's data vanished after `docker compose down` and `up`. The data was never declared anywhere. Where did it live, and what is the fix?**
   ✅ In the container's writable overlay layer, discarded on removal. Declare a bind mount or named volume for valuable state.

2. **Two services `app` and `db` share a Compose file. How does `app` reach `db` on the default bridge, and what publishes unlisted ports to the LAN?**
   ✅ By the DNS name `db` at its container port via embedded DNS — and nothing: unpublished ports are bridge-only unless a `ports:` mapping publishes them.

3. **Your entrypoint script needs the container's `$PORT` at runtime, but Compose keeps substituting an empty host value. What is the fix?**
   ✅ Write `$${PORT}` in the Compose file so Compose passes `${PORT}` through literally for the container to expand.

4. **You edited a bind-mounted `app.conf` on the host with `sed -i`; the container still serves the old config. Why, and how do you confirm?**
   ✅ `sed -i` replaces the file by rename — new inode, old bind mount still pinned to the old inode. Confirm with `ls -i` on the host path vs inside the container; recreate the container or edit in place.

5. **After a reboot with a slow external disk, a service re-initialised its database from empty. What happened?**
   ✅ Boot-order race: the container started before `/mnt/data` mounted and wrote into the empty shadow directory on the system disk, which the completed mount then hid. Add systemd mount dependencies and a data-presence check.

Next chapter: [[Self-Hosting/04_DNS_TLS_Reverse_Proxies_and_WireGuard|04 — DNS, TLS, reverse proxies and WireGuard]] gives the containers from this chapter a way to be reached by name — through home NAT, Dynamic DNS or an outbound tunnel, a reverse proxy issuing itself automatic certificates, a private CA for names public CAs will not sign, and a WireGuard tunnel whose `AllowedIPs` routing reaches a single host on an overlapping LAN.
