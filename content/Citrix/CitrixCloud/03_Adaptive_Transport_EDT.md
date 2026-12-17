---
tags: [citrix, hdx, edt, adaptive-transport, networking, learning]
created: 2026-10-14
source:
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/adaptive-transport
  - https://docs.citrix.com/en-us/citrix-daas/hdx-transport/adaptive-transport/enlightened-data-transport
  - https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/2311/hdx-transport/adaptive-transport
  - https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/2203-ltsr/technical-overview/hdx/adaptive-transport
  - https://docs.citrix.com/en-us/xenapp-and-xendesktop/7-15-ltsr/technical-overview/hdx/adaptive-transport
  - https://support.citrix.com/external/article/CTX220732/how-to-configure-hdx-enlightened-data-tr.html
---

# 03 — Adaptive transport (EDT)

> Up: [[CitrixCloud|Citrix Cloud index]]

**HDX adaptive transport** is Citrix's mechanism for carrying ICA session data over the **UDP-based Enlightened Data Transport (EDT)** protocol instead of (or in preference to) TCP. It exists because TCP's congestion behaviour is poor on long-haul, lossy or congested links: a single dropped packet stalls the whole stream. EDT responds better to changing network conditions while keeping server scalability.

EDT is **Citrix-proprietary on top of UDP** — not QUIC, not a generic UDP tunnel. It still carries all the normal ICA virtual channels.

## The policy setting and its three values

The setting is the **HDX Adaptive Transport** Citrix policy. In current Citrix Virtual Apps and Desktops / Citrix DaaS releases it has these values:

| Value | Behaviour |
|---|---|
| **Preferred** | Adaptive transport enabled. **EDT (UDP) is the primary transport, with automatic fallback to TCP.** *(This is the default in current releases.)* |
| **Diagnostic mode** | Adaptive transport enabled, but **only EDT** — fallback to TCP is **disabled**. For testing/troubleshooting, because if UDP cannot get through the session fails rather than degrading. |
| **Off** | Adaptive transport disabled; only **TCP** is used. |

> [!warning] The default changed between releases
> In **7.15 LTSR** adaptive transport was **Off** by default and had to be enabled manually. From **7.16** — and in the 2203/2311 LTSRs and current DaaS — **Preferred** is the default. If you are reading an old runbook that says "enable HDX Adaptive Transport", check the release: on anything modern it is already on.

The policy takes effect when the user **reconnects** the ICA session (a fresh connection), not mid-session. It can also be overridden **client-side** by the Workspace app administrative template (or by the `HDXoverUDP` registry value / configuration file), so a client can force TCP even when the server policies say Preferred.

## EDT vs TCP, briefly

| | TCP (ICA) | **EDT (ICA over UDP)** |
|---|---|---|
| Transport | TCP | UDP (with reliability implemented above UDP by Citrix) |
| Best on | Clean, low-latency LAN | Long-haul WAN, internet, lossy/congested links |
| Behaviour on packet loss | Head-of-line blocking: one loss stalls the stream | More tolerant; responds to changing conditions, higher throughput |
| Channels affected | all ICA channels | all ICA channels (Thinwire display, client drive mapping, printing, multimedia redirection, …) |
| Ports | TCP **1494** and **2598** | UDP **1494** and **2598** |
| Fallback | — | Automatic to TCP in **Preferred** mode |

EDT's benefit is throughput and interactivity on imperfect networks. Audio and real-time media can be separated from EDT by the *Audio over UDP real-time transport* policy (EDT is a reliable protocol, so pulling audio out of it and onto its own UDP path can reduce delay), but that is an optimisation, not a requirement.

## Fallback and the gateway (NetScaler)

This is the part that decides whether internal users actually get UDP:

- **Internal connections** connect the Workspace app straight to the VDA. If the client network and the VDA allow UDP **1494/2598**, EDT is used.
- **External connections** pass through a gateway. For EDT to survive to the VDA, the **gateway (NetScaler/NetScaler Gateway)** must itself support EDT, which means:
  - **DTLS** configured on the gateway **vServer** (EDT is UDP; the gateway terminates a DTLS session), and
  - the gateway must be able to relay the UDP flow to the VDA.
- If any hop cannot carry UDP — a gateway without EDT/DTLS, a firewall that drops UDP 1494/2598, a client that forces TCP — then in **Preferred** mode the session **falls back to TCP automatically**. The user still connects; they just lose the EDT benefit. This silent fallback is the usual explanation for "adaptive transport is enabled but Director shows TCP".

```text
                          UDP 1494/2598 reachable end to end?
  client ──► gateway (DTLS on vServer) ──► VDA          →  EDT active  ("HDX / UDP")
     │            │
     └────────────┴── any hop blocks UDP ──► fall back to TCP  →  "HDX / TCP"
                          (unless Diagnostic mode, which would fail instead)
```

## MTU, MSS and fragmentation

- EDT packets can be fragmented in a way that degrades performance **or prevents a session from opening**. To avoid this, EDT performs **MTU Discovery**, which is **enabled by default**.
- **Session Reliability must be enabled** for MTU Discovery (and for EDT through NetScaler Gateway / the Gateway service) to work.
- Where MTU Discovery cannot be used, the workaround is to configure **MSS** appropriately for the network (Citrix KB CTX231821).
- MTU Discovery with **Multi-Stream ICA** requires VDA 2209 or later.

## Firewall and port implications

- To get EDT you must allow **UDP 1494 and 2598** on every segment between the client (or gateway) and the VDA — the client-side LAN, the DMZ gateway, and the server-side network.
- If you *only* ever allow TCP, everything still works, just on TCP. That is a legitimate choice; it should just be a deliberate one, and it explains why "enable EDT" sometimes appears to do nothing.
- For remote access, the gateway needs the **DTLS** flow (UDP) allowed as well as its usual TCP TLS flow.

## Confirming which transport is actually in use

- On the VDA: `netstat -a` shows the ICA **UDP** listeners (1494/2598) when UDP is active.
- On the VDA: `CtxSession.exe` reports the session connection type.
- In **Director / Monitor**: the session's **Connection Type** shows *HDX*; the protocol column shows **UDP** for EDT and **TCP** for fallback (or "n/a" if RDP is in use).
- Policy conflicts are the common false alarm: a Citrix policy, a GPO preference, the Workspace app template or a manual `HDXoverUDP` setting can each override the intended value — check all of them before concluding the network is at fault.

## A short RDP/UDP contrast (optional)

RDP has a similar modern transport story: **RDP-UDP** (UDP **3390**, with an option for RDP-UDP2 over a wider UDP range) carries the same "better on lossy links, automatic fallback to TCP" idea. The parallel is useful when explaining EDT to people who know RDP, but the two are separate protocols and separate port sets — do not assume a firewall opening for one helps the other.

> [!warning] Ports and DTLS behaviour are product-version dependent
> The port numbers (UDP/TCP **1494** and **2598** for ICA) are stable across releases, but the exact gateway configuration wording, the default policy value, and MTU Discovery behaviour have changed between versions. Confirm against the version-specific page for the release in use rather than a generic runbook.
