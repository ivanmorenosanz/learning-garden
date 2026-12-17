---
tags: [self-hosting, dns, tls, reverse-proxy, wireguard, networking, learning]
created: 2026-12-15
updated: 2026-12-15
source:
  - "RFC 8555: Automatic Certificate Management Environment (ACME) — https://www.rfc-editor.org/rfc/rfc8555"
  - "RFC 9110: HTTP Semantics — https://www.rfc-editor.org/rfc/rfc9110"
  - "RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3 — https://www.rfc-editor.org/rfc/rfc8446"
  - "WireGuard: protocol specification — https://www.wireguard.com/protocol/"
  - "WireGuard: whitepaper (Noise protocol, Curve25519, ChaCha20) — https://www.wireguard.com/paper/"
  - "RFC 1035: Domain Names — Implementation and Specification — https://www.rfc-editor.org/rfc/rfc1035"
  - "Caddy documentation: automatic HTTPS — https://caddyserver.com/docs/automatic-https"
---

# 04 — DNS, TLS, Reverse Proxies and WireGuard

> Up: [[Self-Hosting|Self-Hosting index]] · Prev: [[Self-Hosting/03_Docker_Containers_and_Networking|03 — Docker, containers and networking]] · Next: [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|05 — Data durability, backups and CouchDB sync]]

The containers of chapter 03 run happily on a private network, reachable by `localhost` and by LAN addresses such as `192.168.1.10`. Layer 3 is where that comfortable isolation ends: a service earns a *name* the whole internet can resolve, a *certificate* that proves the name is yours, a *route* through your router's NAT — or, more safely, a private tunnel that makes the route on a case-by-case basis. This chapter follows one request from a phone on a mobile network all the way to a container port, then turns around and builds the private path — WireGuard — for everything that should never be public at all.

---

## 1. Home NAT: the wall every inbound request must cross

Your home network almost certainly lives in RFC1918 private address space (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`). Private addresses are not routable on the public internet, so your router performs **NAT (Network Address Translation)**: many LAN hosts share one public IPv4 address, and the router rewrites return traffic to whichever LAN host it remembers asking. Two consequences shape everything below:

- **Outbound is easy, inbound is a decision.** Any LAN device can reach the internet freely. Nothing inbound reaches the LAN unless the router is told to forward a port to a specific host (port forwarding), a tunnel is opened *outbound* to a rendezvous point, or you use IPv6 with its global addresses and a firewall instead.
- **Some homes do not even own a public address.** Behind ISP-grade carrier NAT (CGNAT), the router's "public" IP is itself private space shared by many customers, and port forwarding simply does nothing. This is not a misconfiguration; it is the constraint that outbound tunnels (section 2) exist to dissolve.

> [!info]
> **Hairpinning** is the router's ability to route a LAN client's request to your public name back *into* the LAN. Many routers do it badly or not at all, which is why services often need a split-horizon DNS answer: the public name resolves to the router's public address from outside, and to the LAN address from inside. The reverse proxy in section 3 is also what makes that workable with one name.

## 2. Getting a public name: Dynamic DNS versus outbound tunnels

A name such as `app.example.com` must resolve to *some* address that reaches you. Home connections usually receive a dynamic public address that changes occasionally, which creates two standard solutions:

**Dynamic DNS (DDNS)** keeps a DNS name pointed at your current public address: a small updater on the LAN (router feature, or a scheduled job) periodically asks "what is my public IP now?" and updates the record at a provider such as FreeDNS or DuckDNS when it changes, with a short TTL so resolvers follow quickly. Inbound then needs a port forward on the router to the proxy host, and everything depends on that public address being genuinely yours.

**Outbound tunnels** (Cloudflare Tunnel is the archetype) invert the direction: a connector *inside* your LAN dials out to the provider's edge and holds the connection open; public requests arrive at the provider, travel down your outbound tunnel, and emerge at the service. No port forwarding, no public address — which is why tunnels work behind CGNAT where DDNS cannot.

The table frames the real trade-off, which is not reliability but *where the traffic and the trust go*:

| Property | Dynamic DNS + port forward | Outbound tunnel (e.g. Cloudflare Tunnel) |
|---|---|---|
| Needs public IPv4 | Yes — useless behind CGNAT | No — outbound only |
| Inbound ports opened | Yes, through your router | None |
| Path taken by traffic | Client directly to your router | Client to provider edge, then via tunnel |
| Latency / bandwidth | Direct; your line is the limit | Hairpinned via provider; UDP/QUIC and bandwidth terms apply |
| Protocol scope | Anything you forward (TCP/UDP) | Primarily HTTP(S) to the origin; raw protocols are limited or a different product |
| Terms and lock-in | Name only; fully yours | Provider terms govern use; name-to-service mapping lives with the provider |

> [!warning]
> **A tunnel is a dependency and a terms-of-service decision, not just a convenience.** Traffic transits a third party, the provider's acceptable-use terms apply to what you serve through it, and some tunnel transports ride UDP/QUIC whose behaviour through home routers and ISPs differs from plain TCP. DDNS plus a forwarded port keeps the path — and the responsibility — entirely yours.

## 3. The reverse proxy: one door, many services, automatic certificates

With a name and a route, requests arrive at Layer 3's front desk: the **reverse proxy**. A reverse proxy is an HTTP server that terminates the client's TLS connection, reads the request (host name, path, headers), and forwards it — usually over plain HTTP on the trusted LAN — to the right backend service, then returns the response. **Caddy** is the home-lab archetype because it fuses the proxy with automatic certificate management, but the concepts below are proxy-generic.

**Routing is Layer-7.** The proxy distinguishes services by the HTTP `Host` header selected via **SNI** (Server Name Indication, sent in the TLS handshake before any HTTP exists) and, within a host name, by URL path. Two canonical shapes:

```caddyfile
# Subdomain routing: each service gets a name
app.example.com {
    reverse_proxy 192.168.1.10:8080
}
docs.example.com {
    reverse_proxy 192.168.1.11:9000
}

# Path routing with stripping: /api/* forwards to the backend minus /api
app.example.com {
    handle_path /api/* {
        reverse_proxy 192.168.1.10:8080
    }
}
```

**Certificates are automated by ACME.** The proxy proves control of the name to a public CA (Let's Encrypt being the common one) using the **ACME** protocol, answering either an **HTTP-01** challenge (the CA fetches a token from your server on port 80) or a **TLS-ALPN-01** challenge (the CA completes a special TLS handshake on port 443). On success the CA issues a ~90-day certificate, and the proxy renews it automatically before expiry — which removes the historic home-lab failure mode, the forgotten annual certificate. Both challenge types need *some* inbound reachability on the relevant port, which is one more reason section 2's choice matters: a proxy behind a tunnel typically receives certificates via DNS-01 challenges or terminates at the provider instead.

**Response hardening is the proxy's job.** Because the proxy is the only public speaker, it attaches the headers that make browsers behave safely on your behalf:

- **`Strict-Transport-Security` (HSTS)** — "always use HTTPS for this name, and remember it."
- **`Content-Security-Policy` (CSP)** — which scripts, frames and origins the page may load; the main defence against injected content executing.
- **`X-Frame-Options`** — whether the page may be framed by other sites (clickjacking defence; CSP's `frame-ancestors` is its modern successor).
- Compression encoders — **`zstd`**, **`gzip`** and **`br`** (Brotli) — shrink text responses in flight; a modern proxy negotiates per client capability.

> [!important]
> **Path-stripping assumes the application agrees.** `handle_path /api/*` forwards `/api/users` as `/users`. If the backend was built expecting to live under `/api` (its links, redirects and asset URLs all say `/api/...`), stripping breaks it — endless 404s on sub-resources while the root page loads. The fixes are to route by subdomain instead, or configure the app's own base-path setting. *Stripping is a contract with the backend, not a proxy trick.*

**The proxy must also tell the truth about the original request**, because backends otherwise see only "a request from the proxy on localhost over plain HTTP":

- `X-Forwarded-For` — the original client address chain.
- `X-Forwarded-Proto` — `https` (the client-facing scheme).
- `X-Forwarded-Host` — the name the client asked for.

Applications build absolute URLs, secure cookies and audit logs from these headers — and should only trust them **from the proxy**, never from arbitrary clients, which is why this only works when the proxy is the single inbound door.

**Load balancing** is the proxy's other classic duty: one name, several backends, requests distributed round-robin (or by least-connections, consistent hashing, health-aware selection). On a single host the backends are usually several container replicas rather than several machines — the same routing logic, a smaller failure domain than chapter 06 will warn about.

```mermaid
flowchart LR
    classDef ext fill:#fef3c7,stroke:#d97706
    classDef proxy fill:#dbeafe,stroke:#2563eb
    classDef svc fill:#dcfce7,stroke:#15803d

    CLIENT["Client<br/>phone, browser, anywhere"]
    DNS["DNS name<br/>app.example.com"]
    PROXY["Reverse proxy<br/>TLS termination + ACME renewal<br/>X-Forwarded headers, HSTS/CSP"]
    A["Backend A<br/>192.168.1.10:8080"]
    B["Backend B<br/>192.168.1.11:8080"]

    CLIENT -->|"SNI + HTTP request"| DNS
    DNS --> PROXY
    PROXY -->|"round-robin"| A
    PROXY -->|"round-robin"| B

    class CLIENT,DNS ext
    class PROXY proxy
    class A,B svc
```

## 4. Private CAs and X.509 SANs: certificates for names the public cannot sign

Public CAs will only certify names you can prove you control over the public internet. A homelab is full of names that fail that test: `nas.lan`, a service addressed by its LAN IP `192.168.1.10`, devices on an isolated VLAN. For those, you run a **private CA** (a small local certificate authority — the `step-ca` and `mkcert` tools are the usual home-lab instruments) and install its root certificate into the trust stores of your own devices. Certificates you mint locally are then trusted locally, with no public footprint — at the honest price that *only your devices* trust them, which is exactly the point for a private name.

Whichever CA signs, the identity check lives in the certificate's **SANs (Subject Alternative Names)** — the list of DNS names and IP addresses the certificate claims. Modern browsers and clients ignore the legacy Common Name field entirely; the SAN list *is* the identity:

> [!warning]
> **An IP SAN and a DNS SAN are different claims.** A certificate for `app.example.com` does not cover reaching the same service at `192.168.1.10`, and vice versa. "It works by name but not by IP" (or the reverse) is almost always a SAN that lists one identity and not the other.

## 5. WireGuard: a private network with cryptographic routing

Everything in sections 1–4 publishes services *outward*, carefully. **WireGuard** does the opposite: it builds a private, encrypted network *inward*, over which hosts reach each other as if on one LAN, with no public exposure at all. It implements the **Noise protocol** framework for its handshake — Curve25519 key exchange for identity and session establishment, ChaCha20-Poly1305 authenticated encryption for the tunnel traffic, BLAKE2b hashing throughout — over a stateless UDP transport with ephemeral ports. The design consequence you feel is speed and simplicity: a WireGuard tunnel has no connection state to negotiate or expire, roaming between networks is a non-event (the source endpoint is relearned from authenticated packets), and the whole interface is configured in a handful of lines.

The concept that makes WireGuard different from older VPNs is **cryptokey routing**, expressed by one directive: **`AllowedIPs`**. For each peer, `AllowedIPs` is simultaneously:

- an **allowlist** — packets arriving from the tunnel whose source is outside the list are dropped;
- a **route table** — packets destined *to* addresses in the list are sent into the tunnel.

Routing then follows ordinary **longest-prefix match**: the most specific `AllowedIPs` entry wins. That rule produces the classic homelab trick: a peer on a remote LAN announces (or is configured with) its whole subnet, say `192.168.1.0/24`, but a single host on that LAN needs its traffic pulled into *your* tunnel specifically. Configure one peer with the `/32` — `AllowedIPs = 192.168.1.10/32` — and because `/32` is a longer prefix than `/24`, the routing table sends traffic for `192.168.1.10` into the tunnel ahead of the subnet route, while the rest of `192.168.1.0/24` follows the ordinary path. One host, carved out of an overlapping subnet, by prefix length alone.

```ini
# Peer carved out of an /24 by a /32 — longest prefix match does the work
# (example addresses only)
[Interface]
Address = 10.0.0.2/32
PrivateKey = <peer private key>

[Peer]
PublicKey = <server public key>
Endpoint = vpn.example.com:51820
AllowedIPs = 192.168.1.10/32
PersistentKeepalive = 25
```

> [!tip]
> **`PersistentKeepalive = 25`** (seconds) is the standard answer for a WireGuard peer behind NAT: a peer that never sends cannot be reached by the server, so the client sends a small authenticated packet every 25 seconds to keep the NAT mapping — and therefore the inbound path — alive.

```mermaid
flowchart LR
    classDef local fill:#dbeafe,stroke:#2563eb
    classDef remote fill:#dcfce7,stroke:#15803d
    classDef wg fill:#f3e8ff,stroke:#9333ea

    LAP["Laptop<br/>10.0.0.2/32"]
    WG["WireGuard tunnel<br/>Noise handshake, ChaCha20<br/>cryptokey routing"]
    SRV["Home host<br/>192.168.1.10 in AllowedIPs /32"]
    SUBNET["Rest of remote LAN<br/>192.168.1.0/24 via ordinary route"]

    LAP -->|"only 192.168.1.10 traffic enters tunnel"| WG
    WG -->|"longest prefix /32 wins"| SRV
    LAP -.->|"everything else"| SUBNET

    class LAP local
    class WG wg
    class SRV,SUBNET remote
```

> [!important]
> **Choose the door per service, not per server.** Public-worthy services (a shared photo gallery) belong behind the reverse proxy with public certificates. Everything administrative, sync-related or personal belongs behind WireGuard. "The VPN is up, so the service is exposed on the LAN anyway" is how private and public collapse into one audience — the scenario chapter 06's synthetic checks exist to catch.

Now that services are reachable — publicly by name or privately by tunnel — the next layer asks what happens when the machine underneath them fails: how data survives, how databases are copied without corrupting them, and how a synchronising database like CouchDB decides which copy of a document is real. That is [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|05 — Data durability, backups and CouchDB sync]].

## Key takeaways

1. Home NAT makes inbound a decision: nothing arrives uninvited, and behind CGNAT there may be no public address to forward to at all.
2. Dynamic DNS keeps a name pointed at a changing public IP (and needs a port forward); outbound tunnels invert the flow — no inbound ports, but traffic and terms flow through a provider.
3. A reverse proxy terminates TLS, routes by SNI/host/path, and renews certificates automatically via ACME HTTP-01 or TLS-ALPN-01. It also owns HSTS, CSP, `X-Frame-Options` and compression (`zstd`/`gzip`/`br`).
4. Path-stripping (`handle_path`) is a contract: the backend must agree to be served stripped, or it breaks on its own absolute URLs.
5. Backends learn the truth from `X-Forwarded-For`/`-Proto`/`-Host` — trusted only because the proxy is the single inbound door. Round-robin load balancing sits in the same layer.
6. A private CA signs names public CAs will not (`*.lan`, IP addresses). The SAN list is the certificate's identity: DNS SAN and IP SAN are separate claims.
7. WireGuard (Noise, Curve25519, ChaCha20-Poly1305, stateless UDP) routes cryptographically: `AllowedIPs` is both allowlist and route table, longest-prefix match lets a `/32` carve one host out of an overlapping LAN, and `PersistentKeepalive` holds NAT mappings open.

## Test yourself

1. **Your ISP uses CGNAT. You add a port forward for DDNS and nothing arrives. Why, and what is the structural fix?**
   ✅ Behind CGNAT the router has no public address to forward to — the "public" IP is shared ISP space. Use an outbound tunnel (or IPv6), which needs no inbound mapping.

2. **A proxy strips `/api` via `handle_path`, and the app's pages load but every sub-resource 404s. Why?**
   ✅ The backend builds absolute URLs under `/api/...` but now receives stripped paths — stripping assumed a contract the app never agreed to. Route by subdomain, or set the app's base path.

3. **Clients reach the service at `https://app.example.com` fine, but a health check to `https://192.168.1.10` fails certificate validation. What is missing?**
   ✅ An IP SAN for `192.168.1.10` in the certificate. A DNS SAN does not cover the IP identity (and the reverse is equally true).

4. **A backend logs every user as coming from `127.0.0.1`. Which headers are missing, and when may the backend trust them?**
   ✅ `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host` — trusted only when they come from the reverse proxy that is the single inbound door.

5. **Traffic to `192.168.1.10` must enter your WireGuard tunnel, but the rest of `192.168.1.0/24` must not. How?**
   ✅ Give the tunnel peer `AllowedIPs = 192.168.1.10/32`: longest-prefix match routes that host into the tunnel ahead of the `/24`.

Next chapter: [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|05 — Data durability, backups and CouchDB sync]] turns from *reaching* services to *surviving* them: the 3-2-1 rule, RPO versus RTO, why copying a live database corrupts it and which online methods do not, hardlink snapshots with `rsync` and `cp -al`, and CouchDB's revision-based sync with its soft deletes, tombstones, conflicts and the remote lock that keeps bulk writes safe.
