---
tags: [self-hosting, linux, systemd, storage, permissions, learning]
created: 2026-12-15
updated: 2026-12-15
source:
  - "Filesystem Hierarchy Standard 3.0 — https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html"
  - "systemd documentation: service units — https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html"
  - "systemd documentation: resource control and sandboxing — https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html"
  - "systemd documentation: timers — https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html"
  - "Linux man-pages: ACLs and getfacl/setfacl — https://man7.org/linux/man-pages/man5/acl.5.html"
  - "Linux man-pages: fstab — https://man7.org/linux/man-pages/man5/fstab.5.html"
---

# 02 — Linux Storage, Permissions and systemd

> Up: [[Self-Hosting|Self-Hosting index]] · Prev: [[Self-Hosting/01_Virtualization_Proxmox_VMs_and_LXCs|01 — Virtualization: Proxmox, VMs and LXCs]] · Next: [[Self-Hosting/03_Docker_Containers_and_Networking|03 — Docker, containers and networking]]

Chapter 01 decided how many logical machines your hardware pretends to be. This chapter is about the machine underneath all of them: the Linux host that owns the disks, decides who may touch which file, and starts — or silently fails to start — everything above it. Layer 1 mistakes are the most expensive kind, because they present as layer 2, 3 and 4 symptoms: a container that "cannot write its database" is very often a mount that never happened, a permission bit nobody set, or a service unit that died on boot while nobody was watching. So we go slowly: where files live, who owns them, how disks are mounted, what happens when memory runs out, and how systemd ties it all together.

---

## 1. The filesystem hierarchy: every directory has a job

Linux presents every disk as one tree, and the **Filesystem Hierarchy Standard (FHS)** is the convention that assigns each top-level directory a job. You do not need to memorise the standard; you need the handful of directories a self-hosted service actually lives in, and the reasoning the standard gives for each:

| Path | What belongs there | Why it matters on a server |
|---|---|---|
| `/srv` | Data served by your own services: ` /srv/app`, `/srv/media`, `/srv/data` | "Site-specific data provided by the system" — your services' persistent state, separate from the OS |
| `/mnt` | Mount points for removable or secondary media: `/mnt/data`, `/mnt/backup` | The conventional place a disk is *attached*; a service path under `/mnt` silently changes meaning if the mount fails (see chapter 03) |
| `/opt` | Third-party software installed by hand | Vendor bundles and self-contained installs that are neither OS packages nor your own data |
| `/etc` | Host configuration: `/etc/fstab`, service configs, credentials files | The only tree you edit to change how the machine behaves; back it up like code |
| `/var/log` | Logs: journal spillover, service logs, cron output | Grows without bound if unmanaged; also the first place to look when something "just stopped" |
| `/var/lib` | State files belonging to system services (databases, spool dirs) | Package-managed state; distinct from `/srv` because the OS owns its layout |
| `/home` | Human user home directories | Keep out of service paths: a service should never depend on a person's login directory existing |

Two habits fall out of this table. First, give each service a home under `/srv/<name>` and treat that directory as the service's estate — its data, its config, its logs symlinked or pointed there. When chapter 05 backs something up, it backs up `/srv`. Second, mount bulky disks through `/mnt/<purpose>` and then *link or bind* service paths to them deliberately, rather than pointing services straight at a mount point that may briefly be an empty directory. That distinction — mount point versus service path — is the difference between a failed mount producing an obvious error and one producing a quietly empty data directory.

## 2. Users, groups, umask and ACLs: permission is a sentence, not a vibe

Every file has an owner (**UID**), a group (**GID**) and a twelve-bit permission mode read as three triples — owner, group, others — for read, write and execute. That model answers "who may do what" with exactly three audiences, which is usually not what you meant. Three mechanisms extend it without replacing it:

- **`umask`** is the default mask subtracted from new files and directories: with the typical `022`, new files are `644` and directories `755`; with `002` (groups common on multi-user systems) they are `664`/`775`, group-writable by default. The umask is inherited, invisible, and the reason two admins create "the same" file with different permissions.
- **setgid on a directory** (`chmod 2775`) makes new files inherit the *directory's* group instead of the creator's primary group. `2775` on `/srv/shared-media` means: owner read-write-execute, group read-write-execute, others read-execute, and every new file lands in the owning group. For a folder several services and users must share, setgid is the difference between "works when I do it" and "works, period":

```bash
# Collaborative service directory: group-writable, group inherited by new files
sudo install -d -m 2775 -o root -g media /srv/media
```

- **POSIX ACLs** (`getfacl` / `setfacl`) add named users and groups to a single file's permission sentence: `setfacl -m u:alice:rwX /srv/media` grants one named user access without disturbing the base mode. ACLs are how you express "the backup user may read everything under `/srv`, but write only under `/srv/../backup`" without inventing a group per exception.

> [!warning]
> **Membership of the `docker` group is root-equivalence in a trench coat.** Any user who can talk to the Docker daemon can ask it to run a container with the host's `/` bind-mounted in — which is host root with extra steps. Chapter 03 returns to `docker.sock`; the Layer-1 version of the rule is simply: treat `docker` group membership with the same suspicion as `sudo`.

> [!tip]
> When a service "cannot write" a file, read the sentence out loud from the *service user's* point of view: `namei -l /srv/app/data.db` prints every directory on the path with its mode and owner, and the first `x`-missing or wrong-group hop is almost always your answer.

## 3. Mounts: fstab, noatime, nofail and fsck order

A disk only exists for Linux once it is **mounted** at a directory. Persistent mounts are declared in `/etc/fstab`, one line per filesystem. A representative line for a bulk HDD, with identifiers invented for the example, looks like:

```text
# <file system>          <mount point>  <type>  <options>                        <dump> <pass>
UUID=1234abcd-0000-4a1b   /mnt/data      ext4    defaults,noatime,nofail          0      2
```

Each column earns its place. **UUID** names the filesystem by identity rather than device name (`/dev/sdb` can become `/dev/sdc` after a hardware change; a UUID cannot). Three options deserve understanding rather than copying:

- **`noatime`** stops the kernel updating each file's last-access time on read. On mechanical disks and SSDs alike that metadata write is pure overhead for server workloads — writing a timestamp every time a file is read — and `noatime` removes it. (The milder `relatime`, the modern default, updates access time at most once a day; `noatime` is the honest choice for bulk data.)
- **`nofail`** tells the boot process: if this mount cannot happen, carry on booting instead of dropping to an emergency shell. For a *data* disk that is exactly right — the server should come up and report the missing disk (chapter 06) rather than refuse to boot until a human attaches a USB drive. Never use `nofail` on the root filesystem.
- The final **`pass` number** (`0 2` above) is the fsck order at boot: `0` means never check, `1` is reserved for the root filesystem, and `2` means "check me, in parallel with the other `2`s". Skipping checks (`0`) on data volumes trades boot speed for a filesystem that may degrade silently; `2` is the sane default for local disks.

```mermaid
flowchart LR
    classDef boot fill:#dbeafe,stroke:#2563eb
    classDef disk fill:#fef3c7,stroke:#d97706
    classDef warn fill:#fee2e2,stroke:#b91c1c

    BOOT["Boot: systemd reads /etc/fstab"] --> M1{"Mounts succeed?"}
    M1 -->|"local disks"| FSCK["fsck pass 2<br/>parallel checks"]
    M1 -->|"/mnt/data missing, nofail"| RUN["Server boots<br/>missing disk reported by monitoring"]
    M1 -->|"root fs fails"| EMERG["Emergency shell<br/>human required"]
    FSCK --> RUN

    class BOOT boot
    class RUN boot
    class EMERG warn
```

### SSD versus HDD: match the medium to the access pattern

The mount options above are identical for both media; the *workload split* is not. The physical difference is seek time: an HDD head moving to a random block takes milliseconds, an SSD answers in microseconds. That single fact dictates placement:

| Workload pattern | Examples | Put it on the… |
|---|---|---|
| Small random reads/writes, latency-sensitive | Databases (SQLite, PostgreSQL), container overlayfs, VM system disks, `/var/log` hot tail | **SSD** |
| Large sequential reads/writes, capacity-bound | Media libraries, photo archives, backup targets, ISO stores | **HDD** |

> [!important]
> **A database on a spinning disk is not "a bit slower" — it is a different system.** Random I/O on an HDD collapses to tens of operations per second; the same random pattern on an SSD handles thousands. Put state on the SSD and bulk bytes on the HDD, and let chapter 05's snapshot jobs copy between them on a schedule.

## 4. Memory pressure: zram, swapfiles and earlyoom

When RAM fills, Linux has two safety valves, and a self-hosted box benefits from both being understood rather than either being cargo-culted.

**Swap** traditionally meant a partition or file on disk: slow, but it lets the kernel shed cold pages instead of dying. **zram** compresses that idea: it creates a swap device *in RAM*, compressing pages (LZ4 or zstd) so the machine effectively holds more memory than it physically has, at CPU cost instead of disk latency. For a small host whose working set spikes — a container fleet waking up together — a modest zram swap (often configured around half to all of RAM) absorbs transient pressure far more gracefully than disk swap, which thrashes. The trade is real: zram spends CPU and a slice of RAM on compression, and if the *sustained* working set exceeds RAM, no compression saves you. zram handles bursts; it does not fix undersizing.

**earlyoom** addresses the failure mode swap cannot: the kernel's own OOM killer, which acts only when memory is fully exhausted and then picks a victim by heuristic — sometimes the database, sometimes the most important process you own, while the machine freezes for seconds first. earlyoom is a userspace watchdog that watches memory and swap percentages and kills the largest consumer *before* total exhaustion, while the system is still responsive enough for the victim's supervisor to restart it cleanly. On a multi-service host, "restart the greedy container" beats "kernel shot the database during a write" every time.

## 5. systemd: the machine's organising principle

**systemd** is PID 1: it mounts filesystems, starts services, and supervises them for the life of the machine. Two scopes matter. **System units** belong to the machine (`systemctl status`, run as root, configuration under `/etc/systemd/system`). **User units** belong to a login (`systemctl --user`, configuration under `~/.config/systemd/user`) and survive only while that user session exists — with lingering (`loginctl enable-linger`) if they must run unattended. A home server's services are overwhelmingly system units: they must start at boot, before anyone logs in, and be findable by `systemctl status <name>` at 03:00.

A service unit is a small declarative file with three sections — `[Unit]` says *what this is and what it needs*, `[Service]` says *how to run it*, `[Install]` says *when `enable` should hook it into boot*:

```ini
[Unit]
Description=Example data service
After=network-online.target mnt-data.mount

[Service]
Type=simple
User=appuser
WorkingDirectory=/srv/app
ExecStart=/usr/local/bin/app-server --config /etc/app/app.conf
Restart=on-failure
RestartSec=5
UMask=0027

[Install]
WantedBy=multi-user.target
```

Read the directives as promises. `After=...mnt-data.mount` is a *boot-order promise*: this service starts only after the data disk's mount unit completes — the systemd-native answer to chapter 03's boot-order race. `Restart=on-failure` turns a crash into a supervisor's problem instead of yours. `User=` runs the process as an unprivileged account rather than root. (`UMask=0027`, below, closes the file-permission leak.)

### Drop-ins: overriding without forking

Vendor units live in `/usr/lib/systemd/system` and should not be edited directly — a package update will overwrite your changes. The sanctioned mechanism is a **drop-in**: a directory named `<unit>.service.d/` holding small `.conf` files applied in order, with `/etc` drop-ins taking precedence over `/run` over `/lib`. To add sandboxing or an environment variable to a packaged service, you write `/etc/systemd/system/example.service.d/override.conf` containing just a `[Service]` section with your additions, then `systemctl daemon-reload`. Your intent survives upgrades; the vendor file stays pristine.

### Sandboxing directives

systemd units can voluntarily surrender privileges, and for services you wrote or inherited, these are the high-value ones:

- **`ProtectSystem=strict`** mounts `/usr`, `/boot`, `/etc` and `/var` read-only (or `/` nearly so), leaving only explicitly writable paths — pair it with `ReadWritePaths=/srv/app` to whitelist the service's estate.
- **`NoNewPrivileges=true`** forbids the process from gaining privileges via setuid binaries or file capabilities — a one-line removal of a whole escalation class.
- **`UMask=0027`** creates files `640` and directories `750`: group-readable, world-blind, regardless of what the invoking shell's umask was.
- Supporting cast worth knowing by name: `PrivateTmp=true` (private `/tmp`), `DynamicUser=yes` (ephemeral system user), `RestrictAddressFamilies=`, `LockPersonality=`. None of these make a service *correct*; together they shrink what "compromised" can reach.

After changing any unit or drop-in, `sudo systemctl daemon-reload` makes systemd re-read its configuration; forgetting it is the classic "I edited the file and nothing happened" — the running unit keeps the old definition until reload (and a restart).

## 6. Timers versus cron, and the clock underneath both

Scheduled work on systemd systems is usually a **timer unit** paired with a service unit: the timer decides *when*, the service decides *what*. `OnCalendar=` takes calendar expressions — `daily`, `weekly`, `Mon..Fri 03:30`, `*-*-* 03:30:00` — and two options make timers behave properly around downtime:

- **`Persistent=true`** runs the job at next boot if its scheduled time passed while the machine was off. A backup that was due at 03:30 during a power cut still happens at 09:00 wake — arguably late, certainly better than silently skipped until tomorrow.
- **`RandomizedDelaySec=`** smears a fleet of timers across minutes so a dozen nightly jobs do not stampede the disk simultaneously.

Versus **cron**: cron is simpler, older, and still everywhere — one crontab, shell syntax, no units to inspect. systemd timers win on observability (`systemctl list-timers` shows next/last runs; the journal shows output), on dependencies (a timer can require a mount), and on `Persistent=`. Cron wins on portability to systems without systemd. Either is defensible; running *both* for the same job is how you get duplicates.

> [!warning]
> **`OnCalendar` uses the host's local timezone, and a UTC host will betray you.** If the host clock is UTC (recommended — see below) but you think in local time, `03:30` fires at 03:30 UTC, which may be 04:30 or 02:30 local depending on season. systemd accepts an explicit zone with `OnCalendar=Mon..Fri 03:30 Europe/Berlin` (example zone) — write the zone you mean.

### The host clock: UTC everywhere, display locally

The kernel clock is what it is; every process reads the same instant. The convention that prevents a class of bugs: **run the host clock in UTC** (NTP via `chrony` or `systemd-timesyncd`), and let each *container* and application apply its own display timezone via an environment variable such as `TZ=Europe/Berlin`. Filesystem timestamps are then unambiguous instants; logs from three containers interleave correctly; daylight-saving transitions render locally without shifting stored data. A container whose `TZ` is wrong is a cosmetic bug; a host whose clock is wrong poisons every timestamp on the machine.

### The silent-cron trap: no MTA, no failure mail

Historically, a failing cron job sent its output as email to the local user. On a modern server there is usually **no MTA (mail transfer agent)** installed, so that mail goes nowhere — which means *a silently failing scheduled job looks exactly like a successful one*. This is the single most common way home-server backups die: the job errors nightly for months, output vanishes into the void, and the discovery happens during the restore that matters.

> [!important]
> **Any scheduled job whose failure you would not notice is not scheduled — it is hoped.** Redirect output to a log file under `/var/log`, check exit codes (`systemd` surfaces them in `systemctl status`), or — best — let chapter 06's monitoring notice the *absence* of success. Silence is never evidence of health.

## Key takeaways

1. The FHS is a placement logic: services under `/srv`, mounts under `/mnt`, configuration in `/etc`, logs in `/var/log`. Service paths and mount points are different things — keep them different.
2. Permissions are a sentence with three audiences (owner/group/other); umask sets the defaults, setgid `2775` shares directories by inheritance, and POSIX ACLs add named exceptions. The `docker` group is root-equivalent.
3. `/etc/fstab` by UUID, with `noatime` for bulk efficiency, `nofail` on data disks so a missing drive cannot brick boot, and fsck pass `2` for local filesystems.
4. Split by access pattern: random-I/O state (databases, container layers) on SSDs, sequential bulk (media, backups) on HDDs.
5. zram absorbs memory bursts in compressed RAM; earlyoom kills the greedy process *before* the kernel OOM killer freezes the box choosing a victim.
6. systemd system units run the machine; user units run per-login. Drop-ins under `*.service.d/*.conf` override vendor units without forking them. `ProtectSystem`, `NoNewPrivileges` and `UMask` are cheap, real sandboxing.
7. Timers (`OnCalendar`, `Persistent=`, explicit timezone) beat cron on observability; host clocks belong in UTC with per-container `TZ=` for display; and without an MTA, cron/systemd failure output must be logged or monitored — never assumed delivered.

## Test yourself

1. **A data disk fails to mount at boot. The server should still come up and report the problem. Which fstab option, and why not on the root line?**
   ✅ `nofail` on the data disk's line — boot continues without it. On the root filesystem, continuing without `/` is meaningless, so `nofail` there hides a fatal problem.

2. **Several users and services must write into `/srv/shared` and read each other's files. Which mode and why?**
   ✅ `2775` with a shared group: group-writable, and the setgid bit makes new files inherit the directory's group instead of their creator's.

3. **Your nightly backup cron job has been failing for a month. Why did nobody get told?**
   ✅ No MTA: cron mails output to a local mailbox that does not exist as a delivery path, so failures vanish. Log to `/var/log`, check exit status, or monitor for the absence of success.

4. **What does `ProtectSystem=strict` plus `ReadWritePaths=/srv/app` promise?**
   ✅ The service sees the OS filesystem read-only and may write only under its whitelisted estate — a compromised process cannot rewrite `/etc` or other services' state.

5. **A timer set for 03:30 fires an hour late after daylight saving ends. What is the likely cause and fix?**
   ✅ The host clock is UTC (or `OnCalendar` lacks a zone), so 03:30 means 03:30 UTC. Pin the zone explicitly: `OnCalendar=... Europe/Berlin` (example), or set the timer to the intended UTC time.

Next chapter: [[Self-Hosting/03_Docker_Containers_and_Networking|03 — Docker, containers and networking]] takes the workloads from chapter 01's containers one level more portable — namespaces, cgroups v2 and overlayfs under Docker, the storage and networking choices Compose forces on you, and the traps (`docker.sock`, inode-replacing edits, image prunes, boot-order races) that Layer-1 knowledge now lets you recognise on sight.
