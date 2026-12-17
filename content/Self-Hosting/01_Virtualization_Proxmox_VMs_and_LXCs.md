---
tags: [self-hosting, virtualization, proxmox, kvm, lxc, learning]
created: 2026-12-15
updated: 2026-12-15
source:
  - "Proxmox VE documentation: QEMU/KVM virtual machines — https://pve.proxmox.com/pve-docs/chapter-qemu-kvm.html"
  - "Proxmox VE documentation: Linux containers (LXC) — https://pve.proxmox.com/pve-docs/chapter-pct.html"
  - "Linux Kernel documentation: Virtio — https://docs.kernel.org/driver-api/virtio/index.html"
  - "Linux man-pages: cgroups v2 — https://man7.org/linux/man-pages/man7/cgroups.7.html"
  - "Proxmox VE documentation: PCI passthrough — https://pve.proxmox.com/pve-docs/chapter-qemu-kvm.html"
---

# 01 — Virtualization: Proxmox, VMs and LXCs

> Up: [[Self-Hosting|Self-Hosting index]] · Prev: [[Self-Hosting/Self-Hosting|Self-Hosting index]] · Next: [[Self-Hosting/02_Linux_Storage_Permissions_and_Systemd|02 — Linux storage, permissions and systemd]]

Layer 0 of the stack is the question every self-hoster answers first, usually without noticing they answered it: *I have one physical machine — how do I run several independent systems on it, and how independent are they really?* The answer decides your failure domains, your update cadence, whether you can give a workload a graphics chip, and whether a kernel upgrade reboots everything or nothing. This chapter builds that decision from first principles: what a hypervisor is, what a full virtual machine promises, what an OS-level container promises instead, and what both of them borrow from the host underneath.

---

## 1. Bare metal, Type-1 and Type-2: where the hypervisor sits

Start with the simplest arrangement. A **bare-metal** install puts one operating system directly on the hardware: one kernel, one set of drivers, everything the machine does goes through that single system. It is fast and simple, and every workload shares the fate of every other — one kernel panic, one reckless `rm`, one bad update, and the whole machine is down or compromised together.

A **hypervisor** inserts a thin layer between the hardware and the guest systems, whose whole job is to carve CPU, memory and devices into slices and present each guest with the convincing illusion of its own private machine. Where that layer sits defines the classic split:

- **Type-1 (bare-metal)** hypervisors run *directly* on the hardware. There is no general-purpose host OS underneath; the hypervisor *is* the lowest software layer, and guests run on top of it. Proxmox VE, VMware ESXi and Xen in server mode are the textbook examples. Because the hypervisor owns the hardware directly, it can schedule virtual CPUs efficiently, own the device drivers, and enforce isolation with nothing else in the way.
- **Type-2 (hosted)** hypervisors run *inside* a general-purpose operating system, as an ordinary application that happens to use hardware virtualization extensions. VirtualBox and VMware Workstation on a desktop are the familiar cases. The hosted OS still owns the hardware first — it schedules the hypervisor process like any other program — which is convenient for trying things out and structurally weaker for a server that must run unattended: your "server" now depends on a desktop OS, its updates, its sleep settings and its login session.

> [!important]
> **Type-1 vs Type-2 is a statement about where the hypervisor sits, not about quality.** A Type-1 hypervisor such as Proxmox VE is itself a small, dedicated Linux system whose kernel runs KVM — there is no wasted second OS, but there *is* a real kernel down there, and when it crashes, every guest crashes with it.

The practical consequence for a home server: a Type-1 platform like Proxmox VE boots into its own hypervisor system and presents a management interface for many guests. You then run your real services *inside* those guests — as full VMs or as containers, which is the next decision — and the hypervisor host itself stays boring, small and rarely touched.

## 2. Full virtual machines: a whole computer, emulated

A **full virtual machine** is a complete computer in software. CPU instructions execute on the real CPU using hardware virtualization extensions (Intel VT-x / AMD-V), the hypervisor and the guest kernel cooperate to schedule virtual CPUs onto physical ones, and the guest boots its *own* kernel, loads its *own* drivers, and believes — correctly, from its point of view — that it owns a machine.

That own-kernel property is the entire value proposition. A VM can run a different operating system than the host, a different kernel version, a different module set. Databases that demand tuned kernel parameters, appliances shipped as a disk image, a Windows guest — anything that wants to be a whole computer — belongs in a VM.

The cost is that a VM must be *given* a machine: virtual CPU, virtual RAM, a virtual disk, a virtual network card. Early virtualization **emulated** real hardware chip-for-chip — the guest talked to a software model of a specific old network card or disk controller — and emulation is slow, because every device access has to be translated by the hypervisor. Modern platforms instead offer **paravirtualization**: the guest is given drivers that talk directly to the hypervisor through a deliberately simple, fast interface. The canonical such interface is **Virtio**, and in a Proxmox guest you will meet it as:

- **`virtio-scsi`** — the virtual disk controller most guests should use. The guest sees a SCSI disk with a fast, queue-based driver; throughput and latency are far better than the fully emulated `ide` or `sata` controllers, and modern Linux kernels ship the driver in-tree, so the guest usually needs nothing installed.
- **`virtio-net`** (typically `virtio-net-pci`) — the virtual network card, again a paravirtual driver instead of an emulated model of a specific physical NIC.
- Supporting **virtio-balloon** (lets the host reclaim guest RAM dynamically) and **virtio-rng** (a fast entropy source) complete the usual set.

> [!tip]
> When a guest feels mysteriously slow at disk or network despite a fast host, check the device model before you check the hardware. An emulated NIC or IDE disk on a modern host is a software bottleneck you chose by accident in a dropdown.

## 3. LXC containers: one kernel, many partitions

An **LXC container** (Linux Containers, the technology Proxmox's `pct` uses) answers the same "many systems, one machine" question completely differently: it does not emulate a computer at all. All containers **share the host kernel**. What makes them separate systems is two kernel mechanisms working together:

- **Namespaces** partition the *view*: each container gets its own process tree (PID namespace), its own network interfaces and routing table (network namespace), its own mount tree (mount namespace), its own hostname. From inside, it looks like a private machine.
- **cgroups** (control groups, v2 in any modern install) partition the *resources*: hard limits and shares on CPU time, memory, and block I/O per container, enforced by the one shared kernel.

Because there is no second kernel to boot and no hardware to emulate, a container starts in about a second, consumes almost no memory beyond its actual workload, and sips CPU when idle. For Linux services that happily run on the host's kernel — a file server, a media server, a DNS resolver — that efficiency is exactly right.

Two consequences follow immediately, and both are load-bearing:

**The kernel is shared, so the kernel version is shared.** A container cannot run a different kernel than the host, cannot load its own kernel modules, and cannot run a non-Linux OS. Anything needing a specific kernel, driver or kernel setting must be a VM.

**UID mapping turns container users into host strangers.** An *unprivileged* container — the only kind you should run on a multi-service host — maps container-internal UIDs onto a high host range, conventionally `100000` and upward: root *inside* the container is UID `100000` on the host, and a container file owned by "uid 1000" appears on the host as uid `101000`. This is a security feature, not a nuisance: if a process escapes its container, it lands on the host as an unprivileged nobody, not as root. The flip side is visible whenever host and container disagree about who owns a file — a container looks at your shared media folder and reports everything owned by `nobody`. Chapter 02's permissions discussion is where this mapping becomes something you have to work with daily.

> [!warning]
> **Privileged containers surrender the mapping.** A privileged LXC gives container root the host's real UID 0, which mostly defeats the namespace isolation. Run unprivileged unless a specific device absolutely requires it — and then treat that container as guilty until proven innocent.

The table below frames the VM-versus-LXC choice as what it really is: not fast-versus-slow, but *what is shared and what is not*. Read the columns as promises: a VM promises a separate kernel; a container promises a separate view of one kernel.

| Property | Full VM (KVM/QEMU) | LXC container |
|---|---|---|
| Kernel | Its own, any version | The host's, always |
| Operating systems | Linux, Windows, BSD, anything bootable | Linux only, host-compatible |
| Boot time | Tens of seconds (a real boot) | ~1 second (a process start) |
| Idle overhead | Guest kernel + services in RAM | Almost nothing beyond the workload |
| Isolation boundary | Hypervisor: strong | Namespaces: weaker, kernel-shared |
| Kernel upgrades | Guest untouched | Guest reboots with host kernel |
| Device access | Emulated/paravirtual, or passed through whole | Host devices, shared or bind-exposed |

## 4. The bridge: how guests get onto your LAN

Whichever kind of guest you run, it needs network identity. In Proxmox the usual arrangement is disarmingly simple: the host creates a Linux bridge, conventionally named **`vmbr0`**, joining the physical network card to the virtual interfaces ("taps") of every guest. The bridge is a Layer-2 switch in software: frames arriving on the physical NIC are forwarded to the right guest's tap, and a guest's outgoing frames appear on the LAN exactly as if a physical machine had sent them. Each VM and container therefore typically takes its *own* IP address from your router's DHCP — `192.168.1.50` might be one guest, `192.168.1.51` the next — and is reachable like any physical host on the LAN.

```mermaid
flowchart LR
    classDef host fill:#dbeafe,stroke:#2563eb
    classDef guest fill:#dcfce7,stroke:#15803d
    classDef lan fill:#fef3c7,stroke:#d97706

    LAN["Home LAN<br/>router and switch"] --> NIC["Physical NIC<br/>eno1 (example)"]
    NIC --> BR["Linux bridge vmbr0<br/>software switch"]
    BR --> TAP1["tap101i0"]
    BR --> TAP2["veth pair"]
    TAP1 --> VM["Full VM<br/>own kernel, own IP"]
    TAP2 --> CT["LXC container<br/>host kernel, own IP"]

    class VM,CT guest
    class BR host
    class LAN lan
```

The bridge is also the mental hook for everything chapter 04 will do: once a guest has a LAN identity, the questions become about *names* and *certificates* for that identity, not about the guest itself. And when you later give Docker containers their own bridge networks (chapter 03), you are nesting a second, smaller switch inside this one.

## 5. CPU policy: governors, EPP and polite overcommit

A hypervisor host is a scheduler's scheduler: physical cores are time-shared among virtual CPUs, and two knobs on the *host* decide how eagerly those cores spend energy.

The **CPU governor** is the kernel's policy for reacting to load: `performance` pins the clock high and burns power for responsiveness; `ondemand` and `powersave` scale frequency up and down with demand. Proxmox hosts commonly sit at a middle setting and rarely need attention — unless a workload is latency-sensitive, in which case a governor stuck at minimum frequency explains mystery sluggishness better than any guest setting will.

The companion knob is **EPP (Energy Performance Preference)**, exposed per-core as `energy_performance_preference` with values running from `performance` through `balance_performance` and `balance_power` to `power`. Where the governor answers "how fast should the clock react?", EPP answers "how much does this machine favour speed over watts when it has a choice?" On a 24/7 home server the honest default is a balanced setting: workloads are bursty, idle hours dominate the electricity bill, and a transcoding job that takes 10 % longer at half the power is usually a good trade.

> [!tip]
> A VM's vCPU count larger than the host's physical threads is normal **overcommit** — guests rarely peak simultaneously — but it is borrowed time. Size for the sum of *typical* peaks plus headroom, not for the sum of maxima, or every guest will feel contention on the one evening everything runs at once.

## 6. Passthrough: giving a guest a piece of real hardware

Sometimes a workload should not share a device but *own* it. **PCI passthrough** (via VFIO on Linux/KVM) hands a physical PCIe device — a network card, an HBA disk controller, a GPU — exclusively to one VM: the host stops touching it, the guest drives it with its own driver, and performance is essentially bare-metal. The trade-offs are structural, not tuning details:

- The device can belong to **exactly one** guest at a time. There is no sharing it with the host or a second VM (short of SR-IOV-capable hardware that deliberately slices itself).
- The host **loses the device entirely** — pass through your only display output and your hypervisor host goes headless-console-blind, which is survivable over SSH and miserable over a crash cart.
- Driver and firmware expectations move into the guest; a device the guest kernel cannot drive is a device you now own twice.

The case you will actually meet in a home lab is the integrated GPU. Modern CPUs carry a capable iGPU — Intel's Quick Sync being the famous example — and media servers such as Jellyfin or Plex can use it to **hardware-transcode** video: the GPU's fixed-function encode/decode blocks convert a 4K stream to a 1080p stream at a fraction of the CPU cost of software transcoding. The comparison that matters:

| Transcoding path | Speed | CPU cost | Quality | Power |
|---|---|---|---|---|
| **Hardware (VA-API / Quick Sync)** via the iGPU | Very fast, many streams | Small | Good, slightly below software at equal bitrate | Low |
| **Software (CPU, e.g. x264/x265)** | Slow, few streams | Saturates cores | Best available | High |

In a container, VA-API usually needs only device nodes exposed into the guest and the right user permissions — the iGPU is shared with the host without passthrough. In a full VM, hardware transcoding generally means passing the iGPU (or a slice of it, on hardware that supports SR-IOV) into the guest. Either way the reasoning is the same: *transcoding is a fixed-function workload, so put it on the fixed-function hardware and keep the CPU for everything else* — a principle chapter 06's dashboards will let you verify rather than believe.

> [!warning]
> Passthrough is a decision about the host console and recovery path, not just about the guest. Before passing through the GPU, confirm you can still administer the host headless, over SSH, with the display output gone.

## 7. Spinning disks down: who controls the platter?

Hard drives in a home server spend most of their lives idle, and a drive that spins at rest wastes power, makes noise and wears its motor and bearings. **hd-idle** exists to fix this: it watches a disk for inactivity (in modern installs it works from the kernel's disk statistics with a per-drive idle timeout) and commands the drive into standby after a quiet period, waking it on the next access.

The virtualization wrinkle is that **the guest does not control the physical disk — the host does.** A VM's virtual disk is a file (or a block device slice) on host storage. The guest can idle its guest kernel all it likes; if the *host* is polling that disk — a snapshot job, a monitoring agent reading SMART counters, Docker writing a log somewhere on the same spindle — the platter stays up. Conversely, the host's hd-idle timeout applies no matter how busy a single guest believes it is, because the host sees the aggregate device activity. So in practice:

- Configure spindown on the **host**, against physical devices, with timeouts long enough to survive normal bursty access patterns.
- Audit **host-side pollers** (monitoring checks, backup jobs, log writes) that keep waking the disk; a drive that spins up every five minutes for a health check has defeated the purpose.
- Expect USB-attached drives to be the flakiest: the USB-SATA bridge between the enclosure and the drive decides whether standby commands even reach the platter, and some bridges interpret them creatively. A drive that never sleeps behind one enclosure may sleep perfectly behind another.

## 8. Failure domains: what dies together

Everything above collapses into one question you should be able to answer for any design: **when X fails, what else stops?** That set of things is the *failure domain*, and virtualization choices are really failure-domain choices:

- **Host kernel panic or power loss** kills every guest, VM and container alike. No in-host arrangement survives it — which is why chapter 06's monitoring living on the same host cannot, by itself, be called high availability.
- **A guest kernel panic** in a VM kills only that VM; the host and sibling guests continue. This is the strongest isolation money cannot quite buy elsewhere, and the reason anything untrusted or kernel-fussy belongs in a VM.
- **A container escape or host kernel bug** in a shared-kernel design hurts everything, because the containers were never separate kernels — they were views. Unprivileged UID mapping (section 3) is what keeps an escape from becoming immediate host root.

```mermaid
flowchart TB
    classDef host fill:#fee2e2,stroke:#b91c1c
    classDef vm fill:#dcfce7,stroke:#15803d
    classDef ct fill:#fef3c7,stroke:#d97706

    HOST["Host kernel<br/>shared fate of everything"]
    HOST --> VM1["VM A<br/>own kernel: isolated panic"]
    HOST --> VM2["VM B<br/>own kernel: isolated panic"]
    HOST --> CT1["Container 1<br/>host kernel"]
    HOST --> CT2["Container 2<br/>host kernel"]

    class HOST host
    class VM1,VM2 vm
    class CT1,CT2 ct
```

> [!important]
> **Virtualization groups your failures; it does not eliminate them.** A hypervisor turns one machine's worth of risk into well-labelled compartments — but the compartments share a hull. True survival of host loss is replication across hosts, the subject of [[High Availability]].

Now that the machine-within-a-machine question is settled, the next layer up is the machine itself: the Linux system those guests run on, where its files live, who is allowed to touch them, and who starts everything at boot. That is [[Self-Hosting/02_Linux_Storage_Permissions_and_Systemd|02 — Linux storage, permissions and systemd]].

## Key takeaways

1. Type-1 hypervisors run on the bare metal; Type-2 hypervisors run inside a general-purpose OS. A server platform wants Type-1.
2. A full VM is a whole computer with its own kernel — strong isolation, real boot time. An LXC container shares the host kernel and is separated by namespaces plus cgroup limits — near-zero overhead, weaker boundary.
3. Unprivileged containers map internal UIDs to a high host range (container root ≈ host UID 100000), which is precisely what makes container escape survivable.
4. Virtio paravirtualization (`virtio-scsi`, `virtio-net`) is the fast path; emulated devices are a self-inflicted bottleneck.
5. The Linux bridge `vmbr0` puts every guest on the LAN with its own IP; passthrough gives one guest exclusive ownership of a device, at the cost of the host losing it.
6. Spindown is controlled by the host against physical disks; host-side pollers are the usual reason a drive never sleeps.
7. Every design choice at this layer is a failure-domain choice: shared kernel means shared fate.

## Test yourself

1. **A workload needs kernel module `hdrv` from kernel 6.1, but your host runs 6.8. VM or container — and why?**
   ✅ Full VM. Containers share the host kernel and cannot bring their own; the VM boots its own 6.1 kernel.

2. **Root inside your unprivileged LXC writes a file to a shared folder. Which UID owns it on the host?**
   ✅ UID 100000 (the conventional unprivileged mapping) — not 0. This is the container-escape protection working as designed.

3. **Your media VM is slow at network throughput although the host NIC is idle. First thing to check?**
   ✅ The virtual NIC model: an emulated NIC instead of `virtio-net` (and an emulated disk instead of `virtio-scsi`) throttles the guest in software.

4. **The host's monitoring agent checks SMART data every minute and your HDD never spins down. Which layer owns the fix?**
   ✅ The host (Layer 0/1): spindown is a host decision against the physical disk, and the host-side poller is what keeps defeating hd-idle.

5. **A guest kernel panics at 03:00. What else goes down with it?**
   ✅ Only that VM. Sibling VMs and containers keep running — unless the *host* kernel is the one that panicked, in which case everything stops.

Next chapter: [[Self-Hosting/02_Linux_Storage_Permissions_and_Systemd|02 — Linux storage, permissions and systemd]] moves up one layer to the host operating system itself — the filesystem hierarchy, permissions and ACLs, mount options, `zram` and `earlyoom`, and the systemd machinery that starts, schedules and silently fails everything above it.
