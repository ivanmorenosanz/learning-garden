---
tags: [fslogix, application-masking, rule-sets, operations, learning]
created: 2026-10-13
updated: 2026-11-24
source:
  - https://learn.microsoft.com/en-us/fslogix/tutorial-application-rule-sets
  - https://learn.microsoft.com/en-us/fslogix/concepts-fslogix-apps-rule-editor-rule-sets
  - https://learn.microsoft.com/en-us/fslogix/overview-prerequisites
---

# 03 — Rule sets: authoring & deployment

> Up: [[FsLogix|FSLogix index]] · Concepts: [[02_Application_Masking_Concepts|02 — Application Masking concepts]]

This note is the neutral how-to behind any masking implementation: build the pair, prove it, publish it, keep it healthy.

## Authoring a rule set

1. Install **FSLogix Apps Rule Editor** on an admin machine that has the **same application build as the image** (ideally a copy of the base image). Run it as administrator if you intend to test locally.
2. `File → New` → name the rule set (one app or one concern per rule set).
3. Choose **"Choose from installed programs"**, pick the application, **Scan**. The scan enumerates binaries, shortcuts and registry entries and turns them into hiding rules.
4. **Review the generated rules.** The scan matches on names, so generic names drag in unrelated items. Delete anything that doesn't belong to the app.
5. Create the assignment: `Manage Assignments → Add` → pick the entity type (user, group, process, IP, computer, DN, environment variable) → set **Applies** Yes/No.
   - Remember: processing is **top to bottom**, later wins, and `Everyone` defaults to *Applies = No*.
   - Optionally *Save as Template* so new rule sets on this machine inherit the convention.
6. The Rule Editor saves the rule file automatically; the assignment lands in the paired `.fxa`. Keep both together from here on.

## Testing before rollout

| Test | What it proves | Notes |
|---|---|---|
| **Apply Rules to System** (Rule Editor, admin) | The rules themselves hide the app on this machine | Toggle on to hide, toggle again to restore. Fast, local, no logon needed. |
| Sign in as a test user **per audience** | The *assignments* resolve to the right people | Authoritative test; do at least one "should be hidden" and one "should stay visible" user. |
| Rule scan re-run on the golden image | Rules cover the real files/registry in the image | A rule set authored on a different app build silently misses items. |

AD Reporting is no longer available for simulation (deprecated), so per-audience sign-in testing is the replacement, not an optional extra.

## Publishing / deployment

FSLogix reads rule sets from a **rules location** on each session host — by default `C:\Program Files\FSLogix\Apps\Rules`. Place the `.fxr` and `.fxa` there.

- The service detects new/changed files, **compiles** them into an internal driver format (alongside a compiled-rules folder) and notifies the drivers, which update **live**. Rule changes don't need a session-host reboot.
- What does need managing is *how the files get to the host*: Group Policy file preferences / startup scripts, ConfigMgr (SCCM), Intune, or image baking. How quickly each host picks up a change depends on that distribution method, not on FSLogix.
- Rules only need to be on **session hosts** (where users sign in); authoring machines just need the Rule Editor.
- Read permissions for the source share (if rules are copied from one) must cover the computer accounts of the hosts.

## Operations

- **Monitor `frxsvc`** on every host. If the service is stopped, containers *and* masking both break silently — the session simply looks normal but unprotected.
- **Version the pairs.** Keep rule sets in source control or a versioned share with a known-good pair for rollback. Rolling back = restore the previous `.fxr` + `.fxa`; the live recompile applies it.
- **Change control.** A rule set change affects everyone at their next sign-in, per assignment. Treat a new assignment the way you would treat a new GPO linked at the domain.
- **Document the audience logic.** For each pair, record which group/condition defines "hidden" and which defines "visible", and where that group membership comes from.

## Troubleshooting first checks

| Symptom | Check first |
|---|---|
| No masking at all for anyone | `frxsvc` running on the host; rule files present in the rules location |
| A specific user isn't masked | Assignment order and entity (`Everyone`/Applies = No at the bottom hides it from everyone); SID resolution / DC line of sight; Entra cloud-only account |
| App should be hidden but is still visible | Is the file/registry item covered by a rule? Was the rule set built against a different app build? Are **both** `.fxr` and `.fxa` present? |
| App disappeared for the wrong people | Assignment audience too broad, or upstream group membership changed; re-check the complement logic of the audience |
| Files arrive on some hosts only | Distribution method (GPO/script/SCCM) timing and permissions; verify by listing the rules folder on a host |

## Checklist (neutral)

1. Define the audience: which group means "must not see this app", and where that membership comes from.
2. Author `.fxr` against the real image build; prune the scan.
3. Author `.fxa`; set assignments and their order deliberately.
4. Test locally (*Apply Rules to System*) and with real users from each audience.
5. Publish the pair to the rules location via the standard distribution mechanism.
6. Verify per audience on a running host; confirm `frxsvc` healthy.
7. Record the pair, the audience, and the owning group; keep a rollback copy.
8. Watch the upstream identity/group source — stale groups silently re-target masking.
