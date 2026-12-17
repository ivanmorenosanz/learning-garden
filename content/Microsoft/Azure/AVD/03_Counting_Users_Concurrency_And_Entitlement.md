---
tags: [azure, avd, kpi, concurrency, capacity, learning]
created: 2026-11-04
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/configure-scaling
---

# 03 — Counting users: named, unique, concurrent

> Up: [[AVD|Azure Virtual Desktop index]] · Prev: [[02_Monitoring_WVDConnections_And_Log_Analytics|02 — Monitoring, WVDConnections & Log Analytics]] · Next: [[04_Networking_Reverse_Connect_Shortpath_And_Private_Link|04 — Networking: Reverse Connect, RDP Shortpath & Private Link]]

"Users" is three different questions wearing the same word. Mixing them produces reports that are internally consistent and operationally wrong.

| KPI | Question it answers | Derived from | Goes up when… |
|---|---|---|---|
| **NamedUsers** | Who is *allowed* to use this? | Entitlements (RBAC on application groups) | Someone is granted access |
| **UniqueUsers** | Who actually *showed up* today/this month? | Distinct identities in the connection log | A new person connects |
| **ConcurrentUsers** | How many people were online *at the same moment*? | Overlap of session intervals | Sessions overlap more |

They are not interchangeable and they are not ordered: NamedUsers ≥ UniqueUsers in a healthy estate, but ConcurrentUsers can exceed UniqueUsers if a scope is defined by *sessions* (one person with two sessions counts twice). That last detail is a reporting trap, not a maths error.

## NamedUsers — the entitlement count

**Definition:** distinct principals that hold the connect role (`Desktop Virtualization User`) on any application group backing the pool.

Mechanics:

1. List application groups and keep the ones whose host-pool reference equals the pool you are reporting on.
2. Read role assignments at each application-group scope for that role.
3. For each assignment:
   - **User** → add the object ID.
   - **Group** → expand membership to users and add each user object ID.
   - **Service principal / device** → ignore; it is not a person.
4. De-duplicate object IDs.

Why object IDs and not names: a user can appear as `DOMAIN\sam`, `sam@example.com`, or a display name in different sources. The immutable object ID is the only safe key for a union.

Where it lies:

- **Stale entitlements** stay counted until removed. An offboarded user with a group membership is a "named user".
- **Disabled accounts** are still entitled.
- **Nested groups** must be expanded transitively; a direct-members-only implementation undercounts badly.
- **Direct `AssignedUser` on a personal host is not an entitlement.** It is placement. Counting it inflates the number with people who may not hold the role.

This is the number procurement cares about (licences, contract volume). It is *not* adoption.

## UniqueUsers — the distinct-identity count

**Definition:** number of distinct users with at least one session overlapping the reporting window, each counted once regardless of how many sessions or how long.

Mechanics: project `UserName`, normalise case, de-duplicate, count. The only subtlety is the window: a session that started the previous evening but is still alive at 09:00 must be included, or the morning looks quieter than it was.

Where it lies:

- A user who connects twice (two devices, reconnect) is still one user — that is the point.
- A shared account (kiosk, service) is one user no matter how many people use it.
- **Case and identity format** matter: `User@Example.com` and `user@example.com` must normalise to one key.

## ConcurrentUsers — the overlap count

**Definition:** the maximum number of distinct users with at least one live session at the same instant.

This is a **maximum overlap of intervals**, not a count of sessions and not an average. The reliable algorithm is a sweep line:

1. Turn each session into two events: `+1` at start, `-1` at end (clipped to the window).
2. Sort by timestamp.
3. Walk forward, applying all events that share a timestamp **as a group**.
4. Track a per-user counter so a user with two parallel sessions still contributes 1.
5. Record the maximum after each timestamp group.

Grouping by timestamp is what makes the result order-independent: if one user's session ends at 10:00 and another's begins at 10:00, the count did not dip to zero, and the maximum must not be computed in between.

### Worked example

| User | Session |
|---|---|
| A | 08:00–12:00 |
| B | 09:00–11:00 |
| C | 10:00–10:30 |

| Time | Event | Active users |
|---|---|---|
| 08:00 | A +1 | 1 |
| 09:00 | B +1 | 2 |
| 10:00 | C +1 | **3** ← peak |
| 10:30 | C −1 | 2 |
| 11:00 | B −1 | 1 |
| 12:00 | A −1 | 0 |

ConcurrentUsers = 3. UniqueUsers = 3. If A had a second overlapping session from 09:00 to 10:00, concurrent would still be 3 (A counts once), while a *session*-based count would say 4.

### Why distinct users, not sessions

| Counting sessions | Counting users |
|---|---|
| Measures load on hosts (good for sizing) | Measures people online (good for licensing/adoption) |
| One user with two devices inflates the peak | Stable per person |
| Sensitive to reconnect storms | Insensitive to reconnects |

Both are legitimate; they answer different questions. The dangerous case is comparing a session-based number with a user-based number and concluding capacity changed.

## Window, timezone and open sessions

| Decision | Consequence |
|---|---|
| **UTC day** | Reproducible across regions; every regional team sees a boundary at a different local hour. |
| **Local day** | Matches how the business talks; breaks when DST shifts or when the estate spans time zones. |
| **Report "yesterday"** | The only *complete* day. Reporting "today" always undercounts. |
| **Clip open sessions to window end** | Over-estimates briefly, never loses a session. |
| **Lookback longer than the longest session** | The only way to see sessions that began before the window. Too short a lookback silently drops them. |
| **Missing `Completed` event** | The session looks open until the window ends → concurrency drifts high. Status flags are the mitigation. |

## Tradeoffs vs. other sources

| Source | Strength | Weakness |
|---|---|---|
| Connection logs (this model) | Per-user, per-session, no agent on the host, works for any AVD pool with diagnostics | Depends on diagnostic coverage, ingestion latency, retention |
| Broker/API session counts | Real-time, authoritative for "now" | Not historical; API throttling; per-pool calls |
| In-guest agent / performance counters | Exact logged-on count | Needs an agent and network path; breaks on locked-down images |
| Billing/consumption data | Tied to cost | No user identity, no concurrency |

## Check yourself

1. A pool has 50 named users, 40 unique users yesterday, and a concurrent peak of 45. Is that possible, and what would explain it?
2. Why does the sweep line group events by timestamp instead of processing them one by one?
3. A user reconnects at 09:00 after a network drop. Which of the three KPIs changes, and which must not?

Next chapter: we now step beneath the session layer to examine how AVD traffic actually traverses firewalls and private networks without exposing RDP to the internet in [[04_Networking_Reverse_Connect_Shortpath_And_Private_Link|04 — Networking: Reverse Connect, RDP Shortpath & Private Link]].
