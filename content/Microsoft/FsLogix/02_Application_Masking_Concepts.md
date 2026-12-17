---
tags: [fslogix, application-masking, rule-sets, learning]
created: 2026-10-13
source:
  - https://learn.microsoft.com/en-us/fslogix/concepts-fslogix-apps-rule-editor-rule-sets
  - https://learn.microsoft.com/en-us/fslogix/tutorial-application-rule-sets
  - https://learn.microsoft.com/en-us/fslogix/troubleshooting-feature-deprecation
---

# 02 — Application Masking (app hiding) concepts

> Up: [[FsLogix|FSLogix index]]

**Application Masking** = per-user/per-group hiding of installed applications at sign-in, implemented with **Rule Sets**. Nothing is uninstalled and no image is split: the base image stays identical for every audience, and group membership decides what a user can see.

The one-line summary: *rules say WHAT to hide, assignments say WHO it is hidden from.*

## Rule Sets = two paired files

| File | Extension | Contains | Answers |
|---|---|---|---|
| Rule file | `.fxr` | The rules: hiding, redirection, specify-value actions on files, folders, registry keys/values, printers, fonts | **WHAT** |
| Assignment file | `.fxa` | The assignments: which users/groups/computers/conditions the rules apply to | **WHO** |

Both files must exist on the host. A newly created rule set starts with `Everyone` assigned and **Applies = No**, so a rule file with no usable assignment hides nothing for anyone. Treat them as one artefact — version, copy and roll back them together.

## Types of rules

| Rule type | Effect |
|---|---|
| **Hiding rule** | Hides files, folders, registry keys/values, printers or fonts from the assigned users. This is the "app blocking" rule. |
| **Redirection rule** | Redirects specific (non-profile) data into the user's container so it follows the user between hosts. |
| **Specify value rule** | Sets a registry value at sign-in for a user/group — typically to make an HKLM value vary per signing user. |
| ~~App container (VHD) rule~~ | **Retired** 2025-02-11. |
| ~~Java rules / Java Rule Editor~~ | **Retired** 2025-02-11. |

To hide an app you generally don't need to author anything by hand: the Rule Editor scans the machine for the application and generates the hiding rules (binaries, Start Menu shortcuts, registry entries) as a starting point, which you then review.

Keep one rule set focused on one type of customization (one app, or one concern). Small rule sets are easier to test and troubleshoot than a monolith.

## Assignments

A Rule Set is attached to entities, each with **Applies = Yes** or **Applies = No**:

- User, Group
- Process
- Network location (IP address)
- Computer
- Directory container (distinguished name)
- Environment variable (any variable present at sign-in)

Two behaviours that cause most real-world incidents:

1. **Order matters.** The assignment file is processed **top to bottom**; a later matching entry overrides an earlier one.
   - `Everyone: No` on top, `Domain Users: Yes` below → applies to Domain Users only.
   - `Everyone: No` moved to the bottom → the rule set applies to *nobody*.
2. **The default is safe, not working.** Every new rule set ships with `Everyone` / Applies = No, so "nothing is hidden" is the default state until an assignment matches.

Assignments can be saved as a **template**; that template becomes the default assignment layout for new rule sets on the same machine — useful for keeping a naming/ordering convention.

## Evaluation at sign-in

```text
user signs in
  → frxsvc reads Rule Sets (.fxr + .fxa) from the rules location
  → resolves the signing user's SIDs against the assignments (domain controller required)
  → compiles matching rule sets into the driver format
  → frxdrv.sys / frxdrvvt.sys apply hide/redirect at file-system and registry level
  → the session sees a "clean" machine: hidden items simply do not exist
```

Consequences of this model:

- **AD is required.** Assignments can't target Entra ID cloud-only accounts, and the host needs line of sight to a domain controller to resolve SIDs. Cloud-only or unreachable-DC users get no masking.
- Identity and group quality matter: the masking audience *is* group membership. If upstream group/license sync is stale, users are masked wrongly with no error anywhere.
- Hiding is done by the drivers for the whole session, so it also covers launching the app by direct path — but it is **not** an execution-control policy (see comparison below).

## Masking vs. the alternatives

| Approach | Mechanism | Strength | Weakness |
|---|---|---|---|
| **FSLogix Application Masking** | Hide files/registry per user at sign-in (filter drivers) | One image, per-group control, reversible by assignment change | Not a security boundary; needs healthy `frxsvc` on every host; group data must be right |
| Separate image per audience | Publish different vDisks/images | Complete isolation | Multiplies capture, promotion, replication and patching work per image |
| App-V / MSIX app attach / dynamic delivery | Package and deliver apps on demand | Granular app delivery, faster image updates | Extra packaging and publishing infrastructure |
| AppLocker / WDAC | Execution control rules with audit and events | Real enforcement, auditing, blocklist reporting | Not audience-scoped the same way; different design and operations |
| GPO / script deleting shortcuts | Remove Start Menu entries | Trivial | Cosmetic only; app still installable/runnable, unmanaged |

Rule of thumb: **masking is a user-experience/licensing control** ("this audience must not see or use the app"), not a security control. If the requirement is "this must never execute, and we need evidence", use AppLocker/WDAC.

## Caveats that come from the theory

- **Hiding ≠ uninstalling.** The binaries stay on the image; masking doesn't remove or relicense anything. It only prevents the assigned audience from seeing/using the app.
- **Over-masking risk.** Generated rules are name-based scans and can match unrelated items (`Access`, `Project`, `Teams` are generic words). Review and prune the rule list before publishing.
- **Blast radius.** A rule set assigned too broadly, or with a wrong order, can hide core items from a whole population at next sign-in. Always test as a user from each audience.
- **Validation tooling changed.** The Rule Editor's **AD Reporting** feature (simulate "would this apply to user X") was **deprecated 2023-08-22**, as was Rule Set license reporting. Current practice: test rule sets locally with *Apply Rules to System* and validate with real test sign-ins per audience.
- **Dependencies to keep healthy:** `frxsvc` running on every session host, the rules location readable, and DC reachability. All three are common failure points for "masking stopped working".
