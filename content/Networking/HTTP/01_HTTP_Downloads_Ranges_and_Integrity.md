---
tags: [networking, http, https, range, checksum, sha256, learning]
created: 2026-11-25
updated: 2026-11-25
---

# 01 — HTTP Downloads, Ranges & Integrity

> Up: [[Networking/HTTP/HTTP|HTTP track index]] · Prev: — · Next: [[Networking/HTTP/02_Download_Managers_Cloudflare_and_Operational_Safety|02 — Download managers, anti-bot pages & safe operations]]

## 1. A download is a sequence of HTTP messages

At the simplest level, a client asks a server for a resource and the server returns its bytes. The browser, `curl`, `wget` and `aria2` differ in how they manage that exchange, but the protocol is the same.

A typical request looks like this:

```http
GET /files/example.iso HTTP/1.1
Host: downloads.example.test
User-Agent: example-client/1.0
Accept: */*
```

A successful response starts with a status line and then carries headers and, usually, a body:

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Length: 5144817664
Accept-Ranges: bytes
ETag: "2gtemvaqgfm3"
Content-Disposition: attachment; filename="example.iso"

<binary bytes>
```

The status line tells the client whether the request succeeded. The headers describe the representation: its type, length, validators, whether it can be resumed and which filename the server suggests. The body is the file itself.

`HEAD` performs the same request semantics but asks the server not to send the body. It is therefore the cheapest way to inspect a direct download URL before transferring gigabytes.

> [!tip]
> A direct URL is not necessarily the URL shown in the browser's address bar. File-hosting pages often expose a page first and only reveal the real file endpoint after JavaScript, a redirect or a short-lived signed token.

## 2. Status codes that matter during a download

The status code is the first diagnostic to inspect. A `403` challenge page is not the same problem as a missing file, and a server that ignores a range request may still be perfectly usable for a sequential download.

| Code | Meaning in this context | Typical action |
|---|---|---|
| `200 OK` | Full representation returned | Normal sequential download; if a `Range` header was sent and this is returned, the server may have ignored the range |
| `206 Partial Content` | Only the requested byte range returned | Expected for segmented or resumed transfers |
| `301` / `302` / `303` / `307` / `308` | Redirect to another URL | Follow it with `curl -L` or let the download manager follow redirects |
| `304 Not Modified` | Cached representation is still valid | Relevant to conditional requests, not a new file body |
| `400 Bad Request` | Malformed request or invalid range syntax | Check the URL and `Range` header |
| `403 Forbidden` | Access denied, expired token, missing cookie/referer, or anti-bot challenge | Inspect the body; use an authorised browser session if the site requires it |
| `404 Not Found` | Resource does not exist at this URL | Re-check the link and path |
| `410 Gone` | Resource existed but was removed | Obtain a new link |
| `416 Range Not Satisfiable` | Requested range lies outside the resource | Check the local offset and the remote size |
| `429 Too Many Requests` | Rate limit exceeded | Reduce connections and respect `Retry-After` |
| `500` / `502` / `503` / `504` | Server or gateway failure | Retry with backoff; do not hammer the server |

> [!warning]
> A `200` response can still contain an HTML error page if a proxy or file host is misconfigured. Always inspect `Content-Type`, `Content-Disposition` and the final size before assuming the body is the requested file.

## 3. Headers that describe the transfer

Headers are metadata, but during large downloads they are operational controls. The following table shows which questions each header answers.

| Header | Question it answers | Why it matters |
|---|---|---|
| `Content-Length` | How many bytes are in this response body? | Gives an exact expected size for a complete `200` response |
| `Content-Range` | Which part of the complete resource is this response? | Present on `206`; lets the client place the bytes at the correct offset |
| `Accept-Ranges: bytes` | Does the server support byte-range requests? | Required for robust resume and parallel segmentation |
| `ETag` | Which version of the representation is this? | Validator for conditional requests and safe resume |
| `Last-Modified` | When was the representation last changed? | Alternative validator for conditional requests |
| `Content-Disposition` | Should the body be saved as a file, and with what name? | Often carries the real filename |
| `Content-Type` | What media type is the body? | Helps detect HTML challenge pages saved as `.iso` or `.zip` |
| `Location` | Where is the resource redirected? | Reveals the next hop or final file endpoint |
| `Retry-After` | How long should the client wait before retrying? | Prevents a retry loop from worsening a `429` or `503` |

A useful first inspection is:

```bash
curl -sSIL --max-time 30 'https://example.test/file.iso'
```

The `-I` asks for `HEAD`, `-L` follows redirects, and `-sS` keeps the output quiet while still showing errors.

> [!important]
> `Content-Length` in a `206` response describes the returned slice, not the whole file. The complete size appears in `Content-Range: bytes <start>-<end>/<total>`.

## 4. Byte ranges are inclusive

HTTP byte ranges use zero-based offsets, and both ends are inclusive. This off-by-one detail is a common source of truncated or overlapping downloads.

```http
Range: bytes=0-1048575
```

This asks for bytes `0` through `1048575`, which is exactly `1 MiB` of data. The server should answer:

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-1048575/5144817664
Content-Length: 1048576
```

Other valid forms include:

```http
Range: bytes=1048576-2097151
Range: bytes=5144716800-
```

The last form means “from this offset to the end of the resource”. A suffix range such as `bytes=-1024` asks for the final 1024 bytes.

You can test a range without saving the body:

```bash
curl -sS -D - -o /dev/null \
  -r 0-1048575 \
  'https://example.test/file.iso'
```

Expected evidence is `HTTP/1.1 206 Partial Content` and a `Content-Range` header. If the server returns `200 OK` with the full body, it ignored the range. If it returns `416`, the requested interval cannot exist for the current representation.

### Why this enables parallel download

Suppose a 100 MiB file is split into four ranges:

```text
connection 1 → bytes 0-26214399
connection 2 → bytes 26214400-52428799
connection 3 → bytes 52428800-78643199
connection 4 → bytes 78643200-104857599
```

Each connection receives a `206` response and writes only its slice. When all slices finish, the destination contains the original 100 MiB file in the correct order. No manual concatenation is required when the download manager performs positioned writes into the same output file.

```mermaid
flowchart LR
    C["Download manager"] --> R1["GET Range 0-25%"]
    C --> R2["GET Range 25-50%"]
    C --> R3["GET Range 50-75%"]
    C --> R4["GET Range 75-100%"]
    R1 --> W["Write at offset 0"]
    R2 --> W
    R3 --> W
    R4 --> W
    W --> F["One complete file"]
```

> [!warning]
> Splitting a file is safe only while the representation stays unchanged. If the remote object is replaced mid-transfer, different ranges may come from different versions. Validators such as `ETag` and a final checksum are what expose that problem.

## 5. Resume is a range request plus state

A sequential downloader can often resume by sending:

```http
Range: bytes=<number-of-bytes-already-on-disk>-
```

If the local file is intact and the remote representation has not changed, the server returns `206` starting at that offset. The client appends the new bytes to the existing file.

Conditional headers make this safer:

```http
Range: bytes=18673664-
If-Range: "remote-etag"
```

`If-Range` tells the server to honour the range only if the current representation still matches the supplied validator. If it does not match, the server should return the full `200` representation rather than a slice from a different version.

A segmented downloader needs more state than a single offset. It must remember which ranges are complete, which are partial and where each connection stopped. `aria2` stores that state in a companion control file, usually named `<output>.aria2`.

> [!tip]
> Treat `.part` and `.aria2` as a pair. Deleting the control file while keeping a segmented partial file can turn a resumable multi-connection download into an ambiguous sequential partial file.

## 6. Completion and integrity are different questions

A transfer can finish without being correct. A truncated file, a stale cache, a replaced remote object or a disk fault can all produce a file whose transfer reported success.

There are three separate checks:

1. **Transport completion:** Did every expected byte arrive, and did the connection close cleanly?
2. **Size check:** Does the local file have exactly the expected number of bytes?
3. **Integrity check:** Does the local content match a trusted digest or signature?

For a complete `200` response, the size check is:

```bash
stat -c '%s' file.iso
```

Compare it with the server's `Content-Length`. For a segmented transfer, also confirm that the download manager reports all segments complete.

A cryptographic digest is computed locally:

```bash
sha256sum file.iso
md5sum file.iso
```

The result is compared with a digest published by the source. SHA-256 is the practical default for modern file distribution. MD5 is shorter and still useful for accidental-corruption checks, but it is not appropriate where deliberate tampering is a concern.

| Mechanism | Detects accidental corruption? | Detects deliberate substitution? | Typical use |
|---|---:|---:|---|
| File size | Sometimes | No | Fast sanity check |
| MD5 | Yes | Weak against deliberate collision attacks | Legacy mirrors, quick checks |
| SHA-256 | Yes | Strong, when the expected digest is trusted | ISOs, installers, datasets, backups |
| Digital signature / signed checksum | Yes | Yes, provided the signing key is trusted | High-assurance software distribution |

> [!important]
> A checksum downloaded from the same untrusted page as the file proves consistency, not authenticity. If an attacker can replace both, the hash still matches. For high-assurance downloads, obtain the checksum or signature through a separate trusted channel and verify the signing key.

### Atomic finalisation

A safe downloader writes to a temporary name, verifies it, and only then publishes the final filename:

```bash
test "$(stat -c '%s' file.iso.part)" -eq 5144817664
printf '%s  %s\n' \
  '4f59662a96fc1da48c1b415d6c369d08af55ddd64e8f1c84e0166d9e50405d7a' \
  'file.iso.part' | sha256sum -c -
mv -- file.iso.part file.iso
```

This prevents another process or user from treating an incomplete file as the final artefact.

## 7. Security and trust boundaries

HTTP transfers cross several trust boundaries: the local machine, the local network, proxies, CDNs and the origin server. HTTPS protects the connection between client and the serving endpoint, but it does not prove that the endpoint is the intended publisher or that the content is safe.

Practical rules:

- Use HTTPS whenever available, and do not disable certificate verification to “fix” a download.
- Treat URLs containing `token`, `signature`, `X-Amz-Signature`, `v=` or similar parameters as secrets. They may grant temporary access.
- Do not paste signed URLs, cookies or authorization headers into public notes, logs or tickets.
- Sanitise `Content-Disposition` filenames before using them as local paths. Reject path separators and traversal components.
- Never execute a downloaded file merely because the transfer completed. Verify its source and checksum first.
- Respect authentication, licensing and rate limits. A browser challenge is not an invitation to bypass access controls; use a legitimate authorised session when the service requires one.

> [!warning]
> `curl URL | sh` removes the opportunity to inspect or verify a script before execution. Download to a file, inspect it, verify it, and only then decide whether to run it.

## 8. A compact decision tree

```mermaid
flowchart TD
    A["Have a direct file URL?"] -->|No| B["Open page in an authorised browser<br/>and find the real download endpoint"]
    A -->|Yes| C{"HEAD succeeds?"}
    B --> C
    C -->|No| D["Inspect status/body:<br/>403 challenge, 404, expired token, network"]
    C -->|Yes| E{"Accept-Ranges: bytes?"}
    E -->|Yes| F["Test one small range<br/>expect 206 + Content-Range"]
    E -->|No| G["Sequential download with curl/wget<br/>or aria2 using one connection"]
    F -->|206| H["Use aria2 for resume/parallel transfer"]
    F -->|200| G
    F -->|416/error| I["Check offset, size and URL"]
    H --> J["Verify exact size and trusted SHA-256"]
    G --> J
    J --> K["Atomically rename .part to final name"]
```

## Takeaways

1. A file download is an HTTP representation transfer; the visible page URL may only be an intermediary.
2. `HEAD`, `Content-Length`, `Content-Type` and `Content-Disposition` let you inspect the transfer before committing bandwidth and disk space.
3. Byte ranges are zero-based and inclusive. A successful range request returns `206 Partial Content` with `Content-Range`.
4. `Accept-Ranges: bytes` is the server-side prerequisite for parallel segmentation.
5. Resume needs both a starting offset and proof that the remote representation has not changed.
6. Completion, size and integrity are separate checks. A trusted SHA-256 or signature is the strongest practical final check.
7. Parallel connections help with per-connection bottlenecks, not with a saturated link or a per-IP limit.

## Test yourself

1. **What does `Range: bytes=0-1023` request?**  
   ✅ Exactly 1024 bytes, because both endpoints are inclusive.

2. **A client sends a range request and receives `200 OK`. What is the safest interpretation?**  
   ✅ The server ignored or refused the range and returned the full representation; do not assume segmented download is available.

3. **Where is the total file size in a `206` response?**  
   ✅ In the final component of `Content-Range: bytes start-end/total`, not necessarily in `Content-Length`.

4. **Why can a matching SHA-256 still be insufficient?**  
   ✅ If the expected digest came from the same untrusted source as the file, both could have been replaced together.

5. **What two files should be preserved to resume an `aria2` segmented download?**  
   ✅ The partial output file and its `.aria2` control file.

Next chapter: [[Networking/HTTP/02_Download_Managers_Cloudflare_and_Operational_Safety|02 — Download managers, anti-bot pages & safe operations]].
