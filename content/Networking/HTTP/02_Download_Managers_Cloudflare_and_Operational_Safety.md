---
tags: [networking, http, aria2, cloudflare, downloads, security, learning]
created: 2026-11-25
updated: 2026-12-17
---

# 02 — Download Managers, Anti-Bot Pages & Safe Operations

> Up: [[Networking/HTTP/HTTP|HTTP track index]] · Prev: [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|01 — HTTP downloads, ranges & integrity]]

Chapter 01 established the protocol: a server that supports byte ranges can return individual slices with `206 Partial Content`. This chapter explains how a download manager uses that capability, why parallel connections sometimes help, and how to operate the process without losing data or abusing the source.

## 1. Why parallel download can be faster

A single TCP connection does not always saturate the available bandwidth. The limiting factor may be:

- a per-connection speed limit on the server;
- latency and congestion-window behaviour on a long-distance path;
- a CDN node that schedules each flow conservatively;
- packet loss affecting one flow more than another;
- application-level throttling in the file host.

Several connections can aggregate more throughput when any of those limits apply. The improvement is empirical: if four test connections each achieve about 280 KB/s, sixteen connections might approach several MiB/s. If the ISP link is already saturated, or the server caps the whole client IP, more connections change nothing.

```mermaid
flowchart LR
    subgraph Before["One connection"]
        C1["Client"] -->|"120 KB/s"| S1["Server"]
    end
    subgraph After["Several range requests"]
        C2["Client"] -->|"~280 KB/s"| S2["Server"]
        C2 -->|"~280 KB/s"| S2
        C2 -->|"~280 KB/s"| S2
        C2 -->|"~280 KB/s"| S2
    end
```

> [!important]
> Start conservatively. Four to eight connections are often enough. Increase only if measurements show a benefit and the server is not returning `429`, resetting connections or otherwise objecting.

## 2. What `aria2` actually does

`aria2` is a command-line download manager supporting HTTP(S), FTP, BitTorrent, Metalink and other protocols. For an HTTP range-capable file, its workflow is:

1. Resolve redirects and inspect the remote representation.
2. Determine the total size from `Content-Length` or `Content-Range`.
3. Divide the remaining transfer into segments.
4. Issue concurrent `GET` requests with appropriate `Range` headers.
5. Validate each response and write the returned bytes at the correct file offset.
6. Persist progress in `<output>.aria2`.
7. Retry failed segments with backoff.
8. Report completion only after every segment has been received.

It is not a torrent and it does not require peers. The “pieces” are HTTP byte ranges from one origin or from configured mirrors.

### Main options

| Option | Purpose | Practical note |
|---|---|---|
| `-x N`, `--max-connection-per-server=N` | Maximum connections to one server | Does not exceed the server's own limits |
| `-s N`, `--split=N` | Number of segments/connections for the download | The effective count is constrained by `-x` and file size |
| `-k SIZE`, `--min-split-size=SIZE` | Minimum size before aria2 creates another segment | `1M` is a reasonable starting point |
| `-c`, `--continue=true` | Resume an interrupted download | Keep both `.part` and `.aria2` |
| `-d DIR`, `--dir=DIR` | Destination directory | Must be writable and have enough free space |
| `-o NAME`, `--out=NAME` | Output filename relative to `--dir` | Use a temporary name such as `.part` |
| `--file-allocation=none` | Do not preallocate the full file | Saves immediate disk allocation but may create a sparse file |
| `--max-tries=N` | Maximum attempts per download | Use a finite value to avoid infinite loops |
| `--retry-wait=N` | Seconds between retries | Increase if the server is rate-limiting |
| `--timeout=N` | Network timeout | Does not mean total runtime |
| `--lowest-speed-limit=SPEED` | Abandon a connection below this speed | Optional; version-specific options must be checked |
| `--summary-interval=N` | Progress-summary interval | Useful in logs and unattended runs |

A basic command is:

```bash
aria2c \
  -x 16 -s 16 -k 1M -c \
  --file-allocation=none \
  --dir=/path/to/destination \
  --out=file.iso.part \
  'https://example.test/file.iso'
```

> [!warning]
> Option names vary between `aria2` versions. For example, `--lowest-speed-limit-time` is not available in every build. Check the installed binary with `aria2c --help=lowest` or `aria2c --help=all` instead of assuming an option exists.

## 3. Installation choices

On a normal Debian or Ubuntu system with administrative access:

```bash
sudo apt update
sudo apt install aria2
aria2c --version
```

On a managed or shared system where package installation is not allowed, a portable extraction can be used for a one-off:

```bash
mkdir -p /tmp/aria2/debs /tmp/aria2/root
cd /tmp/aria2/debs
apt-get download aria2 libaria2-0
for pkg in ./*.deb; do
  dpkg-deb -x "$pkg" /tmp/aria2/root
done

LD_LIBRARY_PATH=/tmp/aria2/root/usr/lib/x86_64-linux-gnu \
  /tmp/aria2/root/usr/bin/aria2c --version
```

This does not modify system packages, but it is ephemeral and architecture-specific. For repeated use, install the package properly or place the extracted tree in a stable user-owned location.

> [!tip]
> Verify dependencies with `ldd` if the extracted binary fails to start. Missing libraries such as `libatk-1.0.so.0`, `libgbm.so.1` or `libXcomposite.so.1` indicate an incomplete runtime environment, not a broken URL.

## 4. Resume, mirrors and retries

If a download stops, preserve the partial output and control file, then run the same command again. Aria2 reads the control file and requests only missing or incomplete ranges.

A signed URL may expire while the partial file is still valid. In that case, obtain a fresh direct URL and resume against the same `.part` and `.aria2` files. The remote object must still be the same representation; a changed `ETag` or checksum means the old partial state may no longer be trustworthy.

Multiple mirrors can be supplied as multiple URLs:

```bash
aria2c -x 8 -s 8 -k 1M -c \
  --dir=/path/to/destination \
  --out=file.iso.part \
  'https://mirror-a.example.test/file.iso' \
  'https://mirror-b.example.test/file.iso'
```

Aria2 can use the mirrors as sources for the same logical file. This is useful when a publisher provides equivalent endpoints, but it does not make untrusted mirrors interchangeable: the final checksum remains mandatory.

## 5. When parallel download is the wrong tool

Parallel segmentation is unnecessary or harmful when:

- the file is small and connection setup costs dominate;
- the server does not support byte ranges;
- the server caps the entire client IP;
- the endpoint is an API with request-based billing or strict rate limits;
- the representation changes during transfer;
- the source explicitly restricts concurrent connections;
- a torrent or resumable object-storage transfer is the supported distribution method.

If a range test returns `200 OK` instead of `206`, use a sequential download:

```bash
curl --fail --location --continue-at - \
  --output file.iso.part \
  'https://example.test/file.iso'
```

or:

```bash
wget --continue --output-document=file.iso.part \
  'https://example.test/file.iso'
```

## 6. Pages protected by JavaScript or anti-bot challenges

Some file hosts do not expose the binary URL directly. A command-line request may receive `403 Forbidden` with a page titled “Just a moment…” or “Performing security verification”. That is an HTML challenge response, not the file.

There are two legitimate approaches:

1. **Open the page in a normal authorised browser.** Complete any verification the site requires, then use the browser's download manager or inspect the final download request in developer tools.
2. **Automate an authorised browser session.** Tools such as Playwright can load the page, wait for the download control, and capture the request or redirect that leads to the file.

Automation should interact with the page as a user would. It should not solve CAPTCHAs, bypass logins or evade access controls without authorisation.

### Extracting a redirect-based download endpoint

A common pattern is an HTMX link:

```html
<a hx-get="/file-id/download?t=short-lived-token">Download</a>
```

The browser requests that endpoint with headers such as:

```http
HX-Request: true
HX-Current-URL: https://host.example/file-id
Referer: https://host.example/file-id
```

The server may answer with no body and a custom redirect header:

```http
HTTP/1.1 204 No Content
HX-Redirect: https://files.example/d/file-id?v=signed-token
```

The custom header is not a normal HTTP `Location`, so `curl -L` alone does not follow it. The client must read `HX-Redirect`, resolve it against the page URL and then perform the actual file request.

> [!warning]
> Tokens and signed URLs are temporary credentials. Do not hard-code them in scripts or documentation. Re-extract them from an authorised session when they expire.

### Reader proxies are not download managers

A text-extraction proxy can sometimes reveal a page title, file size, checksum or even the HTML `hx-get` attribute. That is useful for discovery, but it is not a reliable way to transfer large binaries. The final file request should be made directly from the authorised client whenever possible.

## 7. Operational safety

Large downloads consume disk space, network capacity and server goodwill. A safe workflow treats the output as temporary until it has been verified.

### Before starting

- Confirm the source and your authorisation to download the file.
- Resolve the final direct URL, not just the landing page.
- Check free space with `df -h /destination`.
- Record the expected size and checksum, if published.
- Start with a small range test.
- Choose a temporary output name and avoid overwriting an existing final file.

### During the download

- Monitor the download manager's reported progress.
- Reduce connections if the server returns `429` or resets streams.
- Keep logs when running unattended.
- Do not delete `.aria2` or rename the partial file while the download is active.

### Sparse files and misleading sizes

With `--file-allocation=none`, the output can be sparse. `ls -lh` may show the apparent full size even though only part of the file has been written. Use the download manager's progress as the authoritative transferred-byte count, and use `du -h` when inspecting actual allocated blocks.

### After the download

- Confirm the exact byte size.
- Compute SHA-256 and compare it with a trusted expected value.
- Only then remove the `.aria2` control file and rename `.part` to the final name.
- If the checksum fails, keep the partial evidence and investigate; do not publish the file as complete.

## 8. Troubleshooting matrix

| Symptom | Likely cause | What to inspect or change |
|---|---|---|
| `403` with an HTML challenge | Anti-bot verification, missing session, expired access | Response body, cookies, referer, authorised browser session |
| `403` on the final file URL | Signed URL expired or required headers missing | Re-extract the URL; preserve required referer/user-agent/session |
| Range request returns `200` | Server ignores or refuses ranges | Use one connection; do not force segmentation |
| `416 Range Not Satisfiable` | Offset is beyond EOF or remote size changed | Compare local offset, `Content-Length` and fresh metadata |
| `429 Too Many Requests` | Connection or request rate too high | Lower `-x`/`-s`, increase retry wait, respect `Retry-After` |
| Download restarts from zero | Control file missing, URL/options changed, or server representation changed | Preserve `.part` + `.aria2`; use the same output name and fresh equivalent URL |
| Very low aggregate speed | Per-IP cap, saturated link, distant server, failing routes | Test a few connections; do not simply increase to 64 |
| `unrecognized option` from aria2 | Option unavailable in that version/build | Run `aria2c --help=<keyword>` and remove unsupported flags |
| Binary fails with missing shared library | Portable package extraction lacks dependencies | Run `ldd`; install or extract the required libraries locally |
| Checksum mismatch | Corruption, wrong file, changed remote object, or untrusted expected digest | Re-download, verify source and expected hash; do not rename to final |

## 9. Example log evidence

A successful segmented transfer should show all connections completing and then report `OK` or `100%`. A useful log also records the final size and checksum:

```text
[#a6dd60 4.7GiB/4.7GiB(100%) CN:16 DL:2.3MiB]
Download Results:
a6dd60 | OK | 2.3MiB/s | 100 | file.iso.part

Download complete; verifying SHA-256...
4f59662a96fc1da48c1b415d6c369d08af55ddd64e8f1c84e0166d9e50405d7a  file.iso.part
Verified and saved: file.iso
```

The hash shown is illustrative; always compare with the digest published for the actual file.

## Takeaways

1. `aria2` parallelises one HTTP resource by requesting multiple byte ranges; it is not peer-to-peer.
2. Parallel connections help only with per-connection or per-flow bottlenecks.
3. `.part` and `.aria2` together are the resumable state of a segmented download.
4. A fresh signed URL can be used to resume an existing partial file, provided the remote object is unchanged.
5. Anti-bot pages are a separate problem from transfer speed. Use an authorised browser session and capture the real endpoint.
6. Sparse output can make `ls -lh` misleading; trust the download manager's progress and verify final size plus checksum.
7. Reduce connection count when the server signals overload or rate limiting.

## Test yourself

1. **Why can four 280 KB/s connections be faster than one 120 KB/s connection?**  
   ✅ Because the server or path is limiting each flow independently, so aggregate throughput can increase.

2. **What must be kept to resume an aria2 segmented download?**  
   ✅ The partial output and its `.aria2` control file.

3. **What does a `204 No Content` response with `HX-Redirect` require the client to do?**  
   ✅ Read the custom header, resolve the target URL and request it explicitly.

4. **Why is `ls -lh` not a reliable progress indicator with `--file-allocation=none`?**  
   ✅ The file may be sparse and its apparent size may already equal the full expected size.

5. **What is the correct response to `429 Too Many Requests`?**  
   ✅ Reduce concurrency, wait according to `Retry-After` and retry with backoff rather than adding connections.
