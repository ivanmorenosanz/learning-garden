---
tags: [azure, avd, architecture, host-pool, rbac, learning]
created: 2026-11-04
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/terminology
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/configure-host-pool-load-balancing
  - https://learn.microsoft.com/en-us/azure/virtual-desktop/rbac
---

# 01 — Architecture, host pools and the access chain

> Up: [[AVD|Azure Virtual Desktop index]] · Next: [[02_Monitoring_WVDConnections_And_Log_Analytics|02 — Monitoring, WVDConnections & Log Analytics]]

AVD separates **what Microsoft runs** from **what you run**. Almost every operational question — "why can't this user connect", "which object do I scale", "where do I read the session log" — is answered by knowing which side of that line the object sits on.

## Control plane vs data plane

![[Microsoft/Azure/AVD/images/avd-control-vs-data-plane-networking.jpg]]

| | Control plane (Microsoft) | Data plane (your subscription) |
|---|---|---|
| Runs | Broker, gateway, web client, feed, diagnostics ingestion | Session host VMs, images, disks, VNets, FSLogix storage |
| You configure | Workspaces, application groups, entitlements, scaling plan | Host pools, session hosts, images, load balancing, diagnostics |
| You patch | Nothing | The OS image, the AVD agent, applications |
| Failure looks like | "Service unavailable", feed not loading, token errors | Host not registered, black screen, profile mount failure |

The control plane decides *which* host a user lands on. It does not make that host healthy. This is why "the portal says the host pool is healthy" and "the user cannot log in" are both true at the same time.

## Host pools

A host pool is the unit of **placement**: it groups session hosts that are interchangeable (pooled) or individually owned (personal).

| Property | Pooled | Personal |
|---|---|---|
| User → host | Assigned at connect time by the broker | Fixed: the host has an `AssignedUser` |
| Host count vs user count | Fewer hosts than users | One host per user |
| Scaling | Start/stop hosts with a pooled scaling plan (ramps capacity on schedule/demand) | Always-on OR **Personal Scaling Plan** + **Start VM on Connect** (deallocate/hibernate when idle or disconnected) |
| Load balancing | `BreadthFirst` (spread) or `DepthFirst` (pack) | Not applicable |
| `MaxSessionLimit` | Caps sessions per host | Effectively 1 |
| Reporting consequence | Concurrency measures *simultaneous users across shared hosts* | Concurrency measures *how many owners are online*, and user-per-machine ratios are meaningful |

`MaxSessionLimit` matters for capacity maths: it is the broker's admission threshold per host, not a hard OS limit. A host can be technically capable of more sessions than the pool allows, or the reverse. Modern AVD personal estates often pair **Start VM on Connect** with **Personal Scaling Plans** (covered in [[05_Scaling_Plans_Session_Host_Lifecycle_And_Teams_VDI|Chapter 05]]) so unused 1:1 desktops do not burn 24/7 compute bills.

### Naming is data

Host pools in most estates encode **location** and **pool index** in the name — for example `<prefix>-<site>-<nn>`. Session host names often encode the same pair. That is not cosmetic: when there is no asset database to join on, the name is the only key that lets a machine inventory, a connection log, and a capacity report agree on what "one pool" means.

The trap: name-derived scopes are *conventions*, not guarantees. Rename a pool, add a suffix, or create a pool with a different scheme, and every report that parses the name silently splits or merges rows. Before trusting a name-derived key, compare the distinct keys produced by the two independent sources (inventory vs. connection log) and confirm they are the same set.

## Application groups and workspaces

| Object | Holds | Why it exists |
|---|---|---|
| **Application group** | A desktop or a set of RemoteApps, plus the role assignments that entitle users | Separates *what is published* from *where it runs*. One host pool can back several app groups (e.g. a full desktop and a single app for contractors) with different audiences. |
| **Workspace** | One or more application groups | The client-facing bundle. Users see workspaces; they never see host pools. |
| **Session** | A live connection between one user and one session host | **Not an AVD object.** It is a runtime event, not a portal object, and it belongs to a *host pool*, not to the workspace. |

Because entitlements live on the application group, the same session host can serve two audiences with different rights. That is a feature for publishing and a complication for reporting: "users of this host pool" is the union of the entitlements of every application group that points at it.

## Workspace, application group and sessions (the object graph)

Three different questions get answered by three different objects. Mixing them up is the usual
reason "the session isn't in the workspace".

```mermaid
flowchart LR
    U["User / group<br/>(Entra ID)"] -->|"role assignment<br/>Desktop Virtualization User"| AG["Application group<br/>publishes desktop or apps"]
    AG -->|"host pool ARM path"| HP["Host pool<br/>names the resource"]
    AG -->|"listed in"| WS["Workspace<br/>what the client shows"]
    HP --> SH["Session hosts<br/>the VMs"]
    U -.->|"connects at run time"| SH
    SH -.->|"emits WVDConnections<br/>User, host, Started/Completed"| LA["Log Analytics"]
```

| Question | Object that answers it | Where to look |
|---|---|---|
| Who is allowed in? | Application group (RBAC) | App group → Access control (IAM) |
| What does the user see in the client? | Workspace | Portal → AVD → Workspaces → Application groups |
| Which VM did they land on, and when? | Host pool / session host | Host pool → Session hosts, or portal → **AVD → Host pools → \<pool\> → Sessions** |
| Who connected, to which host, from when to when? | Session history | Log Analytics `WVDConnections` (diagnostics on the host pool) |

The chain and why each link exists:

- **User → application group** is *authorization*. The role assignment is the only thing that
  entitles; the workspace never grants rights.
- **Application group → host pool** is *resolution*: the app group names which machines can serve
  what it publishes. This is the link that puts a user on a VM without the workspace knowing.
- **Application group → workspace** is *presentation*. A workspace lists app groups; moving a
  group between workspaces changes the client's icon list and nothing else.
- **User → session host** is *runtime*. A session is created when the broker places the connection,
  and it is attached to the host pool — the workspace is not in that path at all.

So a session belongs to the **host pool**, the permission belongs to the **application group**, and
the **workspace** only decides what is displayed. Three separate stores, and only one of them
(Log Analytics) keeps history.

## Session hosts

A session host is an Azure VM plus three things:

1. **The AVD agent** — registers the VM with the host pool and accepts brokered connections.
2. **The agent boot loader** — keeps the agent healthy across reboots and updates.
3. **A registration token** — a time-limited secret used at registration. Expired token is the classic "host shows Unavailable" cause.

Registration is a *pull* from the host to the AVD control plane, so a host behind an egress-restricted network can register without inbound ports. This is also why the host's own network path can be fine while the user's connection still fails at the gateway.

## The access chain, step by step

```mermaid
flowchart TD
    A["1 · User authenticates<br/>Entra ID token"] --> B{"2 · Entitled?<br/>Desktop Virtualization User<br/>on an application group"}
    B -- No --> X["No icon, or 403 on connect"]
    B -- Yes --> C["3 · Workspace feed<br/>lists the app group"]
    C --> D["4 · Broker picks a host<br/>pooled: load balance<br/>personal: AssignedUser"]
    D --> E{"5 · Host registered<br/>and available?"}
    E -- No --> Y["Connection fails<br/>'No available resources'"]
    E -- Yes --> F["6 · Gateway + reverse connect<br/>session established"]
    F --> G["7 · User profile<br/>FSLogix container attaches"]
```

1. **Authentication** happens against Entra ID. The AVD service never sees the password.
2. **Authorization** is an Azure RBAC check: does the caller have `Desktop Virtualization User` (which grants the **`dataAction`** `Microsoft.DesktopVirtualization/applicationGroups/useApplications/action` and `Microsoft.DesktopVirtualization/appAttachPackages/useApplications/action`) on an application group reachable from the workspace? No entitlement means no icon — or an immediate rejection if the client tries to launch by ID.
3. **Feed** returns the application groups the user can see.
4. **Broker placement** uses the host pool's load-balancing algorithm and `MaxSessionLimit`. Personal pools instead look up `AssignedUser`.
5. **Host availability** requires a live agent registration.
6. **Reverse connect** means the host opens the connection to the gateway; the user's client never needs a route to the VM.
7. **Profile attach** is outside AVD's control plane (FSLogix or another profile solution). A perfectly brokered session can still fail here.

### Why this order matters for troubleshooting

Work down the chain, not across it:

- No icon → entitlement (step 2) or workspace publishing (step 3).
- Icon but "no available resources" → registration (step 5) or `MaxSessionLimit`.
- Connects then disconnects at sign-in → profile (step 7) or image/GPO.
- Works for one user, not another → entitlement or `AssignedUser`, not the host.

## Where the groups that grant access live

The entitlement is an Azure RBAC assignment on the **application group** — never on the host
pool, the resource group or the session hosts. A user can see a workspace and still get no icon
because the assignment sits one level below what the portal shows first.

Two equivalent portal routes:

1. **Azure Virtual Desktop → Application groups → <app group> → Access control (IAM) →
   Role assignments**, filtered by `Desktop Virtualization User`.
2. **Subscriptions → <subscription> → Access control (IAM) → Role assignments**, with the scope
   set to the application group.

Both lists show the assigned object type — `User`, `Group` or `ServicePrincipal` — and link to
the object in Entra ID. To follow a group to its people: **Entra ID → Groups → <group> →
Members**, plus **Member of** for nesting. A nested group is not traversed unless the assignment
names the parent, and a user inside a group that is not assigned gets nothing.

```powershell
# Every principal entitled on one application group
$scope = "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.DesktopVirtualization/applicationGroups/<appGroup>"
Get-AzRoleAssignment -Scope $scope -RoleDefinitionName 'Desktop Virtualization User' |
    Select-Object DisplayName, SignInName, ObjectType, ObjectId
```

Reading that output correctly:

- **Direct user assignments are normal.** The list is not "the groups"; it is every principal,
  and some entries are individuals. An icon in the client proves the user is entitled somehow,
  not that a group granted it.
- **`AssignedUser` on a personal host is placement, not permission.** It decides *which* host the
  broker offers once the entitlement exists; on its own it grants nothing.
- **The workspace only bundles.** Adding or moving a workspace changes what the client shows,
  not who is allowed in.
- **An empty list usually means the wrong scope.** Checking the host pool or the resource group
  returns nothing and looks like "the assignment was deleted".

## Counting "entitled" users

The only AVD-native definition of an entitled user is: **a principal that holds the connect role on an application group backing the host pool**.

```mermaid
flowchart LR
    HP["Host pool"] --> AG["Application group(s)<br/>HostPoolArmPath = host pool"]
    AG --> RA["Role assignments<br/>Desktop Virtualization User"]
    RA --> U["User principal"]
    RA --> G["Group principal<br/>expand members"]
    RA --> SP["Service principal<br/>no human users"]
```

Three consequences:

- **Direct assignments and group assignments must be unioned.** A user can be entitled twice (direct + via group); counting assignments rather than distinct principals double-counts.
- **Nested groups require transitive expansion.** A direct member list is not enough; you want every user that is transitively a member, de-duplicated by object ID.
- **`AssignedUser` on a personal session host is not an entitlement.** It is placement. A user can be pinned to a host and still lack the role (they will not connect), or hold the role and not be pinned (the broker will not place them on someone else's personal host).

What entitlement counting deliberately ignores: whether the user ever logged in, whether the account is disabled, and whether the assignment is stale. That is why "named users" is a *licensing/contract* number, not an adoption number.

## Check yourself

1. A host pool has two application groups: a desktop for all staff and a RemoteApp for contractors. Which object do you query to count "users of this pool", and why is the host pool object the wrong answer?
2. A user is `AssignedUser` on a personal host but gets "no available resources". Which link in the chain is broken, and what would you check?
3. Why is a name-derived pool key dangerous, and what is the cheap test that proves two sources agree on it?

Next chapter: now that you understand how AVD objects fit together, let's see how AVD emits connection telemetry into Log Analytics in [[02_Monitoring_WVDConnections_And_Log_Analytics|02 — Monitoring: diagnostics, WVDConnections & Log Analytics]].
