---
tags: [networking, http, learning, index]
created: 2026-11-25
updated: 2026-12-17
---

# HTTP Downloads & Transfer Integrity

> Up: [[Networking/Networking|Networking Hub]] · Next: [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|01 — HTTP downloads, ranges & integrity]]

This track explains what happens between a client and a server when a file is downloaded, why some servers allow a download to be split across several connections, and how to prove that the resulting file is complete and unmodified. It is deliberately environment-neutral: the protocol, headers and integrity concepts apply to ISOs, installers, backups, logs, datasets and any other byte stream served over HTTP.

## Learning path

| Chapter | Question it answers | Main artefacts |
|---|---|---|
| [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|01 — HTTP downloads, ranges & integrity]] | How does a normal HTTP transfer work, and which response headers make resume and parallel download possible? | `GET`/`HEAD`, `200`, `206`, `Content-Range`, `ETag`, SHA-256 |
| [[Networking/HTTP/02_Download_Managers_Cloudflare_and_Operational_Safety|02 — Download managers, anti-bot pages & safe operations]] | How does `aria2` turn byte ranges into one file, and how do we operate it safely? | Segmentation, `.aria2` control files, retries, Cloudflare/JS pages, sparse files |

Read chapter 01 first. It establishes the HTTP semantics that chapter 02 builds on.

## The core idea

A download is not a single indivisible operation. Once a server advertises `Accept-Ranges: bytes`, the client can ask for precise slices such as `bytes=0-1048575`. Several slices can be transferred concurrently and written into their correct offsets in the same destination file. The server still sends one logical resource; only the transport is parallelised.

> [!important]
> Parallel connections improve throughput only when the bottleneck is per connection, per flow or server-side scheduling. They do not create bandwidth, and they can be counterproductive when the server limits the whole IP address or returns `429 Too Many Requests`.

## Related knowledge

- [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Azure Blob Storage]] — object storage, metadata and consistency concepts that often sit behind HTTP downloads.
- [[DevOps/Git/02_Backend_Objects_Refs|Git backend objects & refs]] — another example of content-addressed integrity, using hashes as identities.
- [[Self-Hosting/05_Data_Durability_Backups_and_CouchDB_Sync|05 — Data durability, backups and CouchDB sync]] — checksums and verification are also central to trustworthy backups.

Next chapter: [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|01 — HTTP downloads, ranges & integrity]].
