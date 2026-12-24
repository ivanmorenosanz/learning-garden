---
tags: [terraform, opentofu, iac, devops, learning, state, backend, s3, azurerm, gcs, performance, disaster-recovery]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Terraform at Scale (Glenn) — state backend architecture, large-state performance, and splitting strategies"
  - "Terraform in Depth (Hafner) — backend configuration, migration, and OpenTofu backend differences"
  - "Mastering Terraform (Tinderholt) — remote state operations, import, and disaster recovery"
  - "Gray, C., and Cheriton, D. (1989). Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency. ACM SOSP 1989. https://doi.org/10.1145/74851.74870"
  - "Burrows, M. (2006). The Chubby Lock Service for Loosely-Coupled Distributed Systems. USENIX OSDI 2006. https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems"
  - "Lamport, L. (1978). Time, Clocks, and the Ordering of Events in a Distributed System. Communications of the ACM 21(7), 558–565. https://doi.org/10.1145/359545.359563"
  - "Gilbert, S., and Lynch, N. (2002). Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services. ACM SIGACT News 33(2), 51–59. https://doi.org/10.1145/564585.564601"
  - "Bhagvanthakur, S. (2026). Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection. arXiv:2608.18173. https://arxiv.org/abs/2608.18173"
  - "https://developer.hashicorp.com/terraform/language/backend"
  - "https://developer.hashicorp.com/terraform/language/backend/s3"
  - "https://developer.hashicorp.com/terraform/language/backend/azurerm"
  - "https://opentofu.org/docs/language/settings/backends/"
---

# 07. Multi-cloud backends, large-state performance engineering, and state disaster recovery

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Theme 3 — Engine and State]] · Prev: [[DevOps/Terraform/03_Engine_And_State/06_Engine_Internals_Graph_Transformers_And_Cty_Type_System|06 — Engine internals: graph transformers, reconciliation algebra, and the cty type system]] · Next: [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning|01 — Module design, composition, and versioning]]

> [!abstract] Abstract
> Remote state backends are the consistency layer of Infrastructure as Code: they persist the mapping from resource addresses to real object identifiers while serializing concurrent plans through locks and conditional writes. This chapter compares every production backend — Azure Blob (`azurerm`), AWS S3 (`s3`) with Terraform 1.10+ native `use_lockfile` locking versus legacy DynamoDB locking, Google Cloud Storage (`gcs`), PostgreSQL (`pg`), Consul, HTTP, OCI Object Storage, and HCP Terraform `cloud` — and derives the locking and consistency guarantees each one relies on from lease and mutual-exclusion theory [1][2][3][4]. It then specifies zero-downtime backend-to-backend migration using `terraform init -migrate-state`, presents a refresh-latency model $T_{\text{plan}} \approx \lceil N / P \rceil \cdot \bar{t}_{\text{API}}$ that explains throttling at scale, and documents partial-apply forensics when an apply crashes mid-walk, including the emergency `errored.tfstate` fallback and versioned-object restoration followed by `terraform state push`. The conclusion is that state durability is an operational discipline measured in RPO and RTO, not a checkbox in a backend block; drift caused by out-of-band change and partial failure must be classified and reconciled deliberately [5].

**In one sentence:** A production state backend is a distributed lock plus a versioned, encrypted object store, and your recovery plan must account for every transition between prior state, live state, and a possibly crashed apply.

**If you remember only one thing:** lock every state write, version every state object, and keep the lineage and serial of any restored state intact or Terraform will refuse to push it or silently fork your history.

> [!info] New to state backends?
> A backend is a shared filing cabinet with a single key. Only one engineer can hold the key at a time, so two applies cannot overwrite each other's work; every time a plan is saved, the cabinet keeps the old sheet in a numbered archive drawer so a mistaken edit can be rolled back. Choosing a cabinet on Azure, AWS, Google Cloud, or PostgreSQL changes who manufactures the key and how the archive drawer is numbered, but not the basic rule: hold the key, write a complete new sheet, file the old one away.

## 1. The backend contract: lineage, serial, locks, and versioned objects

Every Terraform state document carries metadata that the engine uses to protect history. `lineage` is a globally unique identifier generated when the state is first created and preserved across every backend migration; `serial` is a monotonically increasing integer incremented on every state write. A backend write is accepted only if the supplied state matches the expected lineage and has a serial greater than the stored serial, which makes accidental rollback or cross-environment overwrite detectable. State also records the backend schema and remote object identifiers, and it is the authoritative record of what Terraform manages.

Mutual exclusion is a lease-based distributed lock as described by Gray and Cheriton [1]: the lock holder acquires a time-bounded grant, renews it periodically while the operation runs, and releases it on completion, while an expired lease allows another holder to proceed. Lamport's logical clocks and event ordering formalize why a lock must serialize all state mutations in a single total order [3]; Chubby's design demonstrates the practical shape of a highly available lock service with sessions and timeouts [2], and Gilbert and Lynch explain the consistency-versus-availability trade-offs a lock service necessarily makes under partition [4]. Backend implementations map this abstract lock onto different primitives: a Blob lease, an S3 `.tflock` object written with a conditional `If-None-Match: *` request, a DynamoDB conditional item write, a Consul session, a PostgreSQL advisory lock, or an object-generation precondition on GCS [6].

*Figure 1: Lock acquisition sequence — Azure Blob lease versus S3 native lockfile.*

```mermaid
sequenceDiagram
    participant T as Terraform CLI
    participant A as Azure Blob Storage
    participant S as AWS S3
    participant D as DynamoDB legacy
    T->>A: Acquire lease on tfstate blob (15 to 60 seconds)
    A-->>T: Lease ID and timeout
    T->>A: Renew lease during plan and apply
    T->>A: Write state with lease ID precondition
    A-->>T: New blob version and updated serial
    T->>A: Release lease
    T->>S: Put .tflock with If-None-Match *
    S-->>T: 200 Created or 412 Precondition Failed
    T->>S: Write tfstate object as new version
    S-->>T: New version ID
    T->>S: Delete .tflock object
    Note over T,D: Legacy path uses conditional write to DynamoDB lock item
```

S3's native lockfile path in Terraform 1.10+ removes the DynamoDB dependency: Terraform writes an empty `<key>.tflock` object using S3's conditional write support with `If-None-Match: *`, which succeeds only if the object does not exist; a `412 Precondition Failed` response means another run holds the lock. Because S3 conditional writes are atomic per object, no secondary service is required, and bucket versioning plus SSE-KMS provide durability and encryption at rest. Legacy configurations using `dynamodb_table` still function in the 1.x line but are deprecated in favor of `use_lockfile`; the DynamoDB table must have a hash key named `LockID` and be provisioned with on-demand capacity.

*Table 1: Eight production state backends compared.*

| Backend | Locking primitive | Encryption at rest | Versioning and history | Best fit | Key limitation |
|---|---|---|---|---|---|
| `azurerm` | Blob lease (lease ID preconditions) | Azure Storage SSE with customer-managed keys | Blob versioning and soft delete | Azure-first estates with Entra ID auth | Lease renewal depends on long-run stability |
| `s3` | Native `.tflock` conditional write (1.10+) or DynamoDB item lock | SSE-S3, SSE-KMS, DSSE-KMS | Bucket versioning and object lock | AWS and multi-cloud shared backends | Native lockfile needs explicit bucket policy for `s3:PutObject` |
| `gcs` | Native object generation preconditions | Google-managed or CMEK | Object versioning and retention | GCP estates | Cross-project IAM must allow generation writes |
| `pg` | PostgreSQL advisory locks | Disk or transparent encryption | Schema rows plus backups | On-prem or self-managed teams | Database becomes a critical dependency |
| `consul` | Consul session locks | Consul gossip TLS and ACLs | KV history plus snapshots | HashiCorp stack organizations | Operational overhead of running Consul |
| `http` | Optional lock and unlock endpoints | TLS plus server-side storage | Depends on server implementation | Vendor-managed state (GitLab) | Lock semantics depend on endpoint support |
| `oci` (1.12+) | Object Storage preconditions | OCI vault keys or managed encryption | Object versioning | Oracle Cloud estates | Newer backend with fewer field reports |
| `cloud` (HCP) | Managed remote run locks | Managed encryption | Managed version history | HashiCorp hosted workflows | Remote execution model and cost |

## 2. Copy-paste backend configurations

Each subsection shows a minimal, production-oriented backend block. Providers and workspaces assume separate directories or separate `key` values per environment; never share one state key across environments [6], [7].

### 2.1 AzureRM with Blob leases and Entra ID authentication

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod"
    storage_account_name = "sttfstateprod01"
    container_name       = "tfstate"
    key                  = "landing-zone/prod.tfstate"
    subscription_id      = "00000000-0000-0000-0000-000000000000"
    tenant_id            = "00000000-0000-0000-0000-000000000000"
    use_azuread_auth     = true
    snapshot             = true
  }
}
```

Setting `use_azuread_auth = true` removes storage account keys from the trust path and requires the principal running Terraform to hold `Storage Blob Data Contributor` on the container. Enable blob versioning and soft delete on the storage account and require TLS 1.2 or later, because the backend stores plaintext state unless the values are individually sensitive; state-level encryption is the responsibility of Azure Storage SSE with customer-managed keys. `snapshot = true` stores a copy of the prior state blob alongside the new one during writes, adding an additional rollback source without relying only on account-level requirements.

### 2.2 AWS S3 with native lockfile versus legacy DynamoDB

```hcl
# Good: Terraform 1.10+ native S3 locking; no DynamoDB table required.
terraform {
  backend "s3" {
    bucket       = "tfstate-prod-euw1"
    key          = "platform/prod/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    kms_key_id   = "arn:aws:kms:eu-west-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    use_lockfile = true
  }
}
```

The legacy form replaces `use_lockfile = true` with `dynamodb_table = "tf-locks-prod"` and agrees on a fixed table name per region. Migrating from the legacy form is a backend configuration change only: leave `dynamodb_table` in place during the first transition or run with both briefly only if your Terraform version accepts it, then remove DynamoDB once all operators use 1.10+ clients. Bucket versioning is mandatory for recovery; without it a corrupted state overwrite has no previous version to restore, and `use_lockfile` does not solve durability.

```hcl
# Bad: legacy DynamoDB lock with no bucket versioning or KMS key.
terraform {
  backend "s3" {
    bucket         = "tfstate-prod-euw1"
    key            = "platform/prod/terraform.tfstate"
    region         = "eu-west-1"
    dynamodb_table = "tf-locks-prod"
  }
}
```

### 2.3 Google Cloud Storage with generation preconditions

```hcl
terraform {
  backend "gcs" {
    bucket       = "tfstate-prod-euc1"
    prefix       = "platform/prod"
    kms_key_name = "projects/tf-prod/locations/europe-west4/keyRings/tfstate/cryptoKeys/state"
  }
}
```

The GCS backend serializes updates with object generation preconditions, which is the GCS analogue of S3 conditional writes. Enable object versioning and, where compliance requires, bucket retention; the state object's generation number is used to reject stale writes. Workload identity federation from CI avoids long-lived service account keys, and IAM should grant `roles/storage.objectAdmin` only on the state bucket rather than project-wide.

### 2.4 PostgreSQL with advisory locks and schema isolation

```hcl
terraform {
  backend "pg" {
    conn_str    = "postgresql://terraform@db.internal:5432/tfstate?sslmode=require"
    schema_name = "landing_zone_prod"
  }
}
```

The PostgreSQL backend stores each state document in a table and uses session-level advisory locks keyed against the workspace to serialize access. Give each environment or business unit its own `schema_name` to avoid cross-workspace lock contention and simplify backup boundaries. Supply credentials through `PGUSER` or a connection string from a secret store rather than committing them; TLS with certificate verification is required for any non-loopback database.

### 2.5 Consul, HTTP, OCI Object Storage, and HCP Terraform cloud

```hcl
# Consul KV backend with ACL token from the environment.
terraform {
  backend "consul" {
    address = "https://consul.internal:8501"
    scheme  = "https"
    path    = "terraform/platform/prod"
  }
}

# HTTP backend pointing at GitLab Managed Terraform State.
terraform {
  backend "http" {
    address        = "https://gitlab.example.com/api/v4/projects/42/terraform/state/prod"
    lock_address   = "https://gitlab.example.com/api/v4/projects/42/terraform/state/prod/lock"
    unlock_address = "https://gitlab.example.com/api/v4/projects/42/terraform/state/prod/lock"
    lock_method    = "POST"
    unlock_method  = "DELETE"
  }
}

# OCI Object Storage backend introduced in Terraform 1.12+.
terraform {
  backend "oci" {
    bucket   = "tfstate-prod"
    key      = "platform/prod/terraform.tfstate"
    namespace = "axyz12345678"
    region   = "eu-frankfurt-1"
  }
}

# HCP Terraform or Terraform Cloud remote execution.
terraform {
  cloud {
    organization = "platform-org"
    workspaces {
      name = "platform-prod"
    }
  }
}
```

Consul stores state in KV entries and uses session locks, making it suitable when Consul is already a tier-zero dependency. The HTTP backend delegates locking to the server's lock and unlock endpoints; GitLab Managed Terraform State implements these with optimistic concurrency, so verify that lock endpoints are configured or runs will not be mutually exclusive. OCI Object Storage supports versioning and preconditions, and the backend integrates with OCI IAM and vault-managed keys. The `cloud {}` block delegates planning and applying to HCP Terraform, which eliminates local state handling entirely but changes the execution model: local `terraform apply` triggers a remote run, and policy sets and run triggers govern promotion.

> [!warning] Production / exam trap
> `terraform init -backend=false`, `azurerm` with storage access keys, and an unversioned bucket are the three most common state-loss configurations. Access keys bypass Entra ID audit trails, and an unversioned bucket turns a bad `state push` or crashed parallel write into an unrecoverable incident. Versioning plus identity-based auth plus locking is the minimum bar for any production backend.

These failure modes are auditable in configuration review: search every backend block for inline keys, confirm versioning on the storage container or bucket, and check that the CI identity has only state-object permissions. The next question applies the same lock lifecycle reasoning to the S3 native lockfile under an interrupted pipeline.

> [!question]- Think first: an S3 state bucket uses `use_lockfile = true` and has versioning enabled, but a pipeline job with `s3:DeleteObject` is interrupted after writing the `.tflock` object. What happens next, and how do you recover?
> **Solution:** The lockfile remains because the delete of the `.tflock` object never ran; the next run receives `412 Precondition Failed`. Recover by confirming no apply is still running, then deleting only the `.tflock` object (for example via `aws s3 rm s3://bucket/key.tflock`) and retrying; never disable locking to work around it. Versioning protects the state object, not the lock object, so the stale lock must be removed deliberately.

## 3. Zero-downtime backend-to-backend migration

Moving a state file between backends is a metadata operation on the state document, not a re-create of infrastructure, provided the state is copied with its `lineage` and `serial` intact. The supported path is to change the `backend` block and run `terraform init -migrate-state`; Terraform reads the current state from the old backend, offers to copy it to the new backend, and writes it with the same lineage. If no state exists in the old backend and you want Terraform to abandon it and start fresh in the new location, use `terraform init -reconfigure` instead; this option also resets the local `.terraform/terraform.tfstate` backend cache without offering migration.

*Figure 2: Zero-downtime backend migration with verification and rollback gates.*

```mermaid
flowchart TD
    A["Freeze applies in the old backend (notify operators)"] --> B["Back up state: terraform state pull > backup.tfstate"]
    B --> C["Verify backup lineage, serial, and resource count"]
    C --> D["Edit backend block to new backend"]
    D --> E["terraform init -migrate-state (copy with same lineage)"]
    E --> F{"State present in new backend with matching lineage?"}
    F -->|"No"| G["Rollback: restore old backend block and init -migrate-state back"]
    F -->|"Yes"| H["terraform plan -lock-timeout=60s shows zero changes"]
    H --> I["Unfreeze applies and retire old backend write credentials"]
    G --> J["Incident review, keep old backend intact"]
```

Three invariants govern migration safety. First, the backup captured with `terraform state pull` must be stored outside both backends and verified to contain the expected lineage, serial, and resource count; this is the rollback source if migration is interrupted. Second, no apply may run against either backend during the switch, because a plan on the old backend between backup and migration produces a state newer than the copy. Third, the rollback path is symmetric: revert the backend block, run `init -migrate-state` back to the old location, and confirm the plan is clean. Removing old-backend credentials only after a clean plan in the new backend prevents a one-way migration into an unverified location.

*Table 2: Migration commands and their exact behavior.*

| Command | Reads old state | Copies state | When to use |
|---|---|---|---|
| `terraform init -migrate-state` | Yes | Yes, preserving lineage | Normal backend move or credentials change |
| `terraform init -reconfigure` | No | No | New empty backend or intentional abandon of old state |
| `terraform state pull > backup.tfstate` | Yes | Local file | Mandatory pre-migration backup and inspection |
| `terraform state push backup.tfstate` | No | Overwrites destination | Disaster restore only, with serial and lineage checks |
| `terraform init -migrate-state -force-copy` | Yes | Yes, without confirmation | Automation where prompts must be suppressed |

> [!tip] Expert corner
> Backend configuration does not support variables in `backend` blocks, so teams often duplicate backend blocks per environment or generate them with partial configuration files passed via `-backend-config`. Partial configuration keeps secrets out of committed files and allows the same root module to target different keys, but it also means a missing `-backend-config` flag silently falls back to defaults; always fail fast in CI when required backend keys are absent.

The migration checklist below operationalizes the invariants with commands that can be scripted in a change window, including the exact backup and verification steps.

```bash
# 1. Freeze applies and capture a verified backup.
terraform state pull > "backup-$(date +%Y%m%dT%H%M%S).tfstate"
jq -r '.lineage, .serial, (.resources | length)' backup-*.tfstate

# 2. Migrate after editing the backend block.
terraform init -migrate-state -force-copy

# 3. Prove the new backend serves the same state.
terraform plan -lock-timeout=120s
```

> [!question]- Think first: a colleague runs `terraform init -reconfigure` after editing the backend block instead of `-migrate-state`. The plan shows every resource marked for creation. What happened and how do you fix it?
> **Solution:** `-reconfigure` abandoned the old state without copying it, so the new backend started with an empty state and Terraform plans to create everything from scratch. Stop before applying, restore the old backend block, run `terraform init -migrate-state` to copy the state into the new backend, then verify the plan is empty. If an apply already started, interrupt it and import or restore state before further changes.

## 4. Large-state performance engineering

At scale, plan duration is dominated by provider refresh calls. Modeling $N$ managed resource instances, a worker pool of $P$ concurrent operations bounded by `-parallelism=N`, and mean provider API latency $\bar{t}_{\text{API}}$, the refresh phase takes approximately:

$$T_{\text{refresh}} \approx \left\lceil \frac{N}{P} \right\rceil \cdot \bar{t}_{\text{API}}$$

The critical-path term from [[DevOps/Terraform/03_Engine_And_State/06_Engine_Internals_Graph_Transformers_And_Cty_Type_System|chapter 06]] adds on top when dependencies serialize refresh, so the true bound is $T_{\text{plan}} \ge \max(L_{\text{crit}}, W / P)$ with refresh cost folded into $W$. Doubling `-parallelism` halves the first term only until cloud API quotas or provider rate limits become the bottleneck, at which point higher concurrency produces HTTP 429 responses and retry storms that make the plan slower, not faster.

Rate limits arrive as `429 Too Many Requests` (Azure Resource Manager, AWS APIs, Google Cloud APIs) or provider-specific throttling codes such as `RequestLimitExceeded`. The correct response is exponential backoff with jitter in the provider retry configuration plus a lower parallelism ceiling in CI. AzureRM exposes `ARM_THROTTLING` style retry controls through provider arguments, AWS providers expose `max_retries`, and Google providers allow `request_timeout` tuning; all of them still require staying below the subscription or project quota, which is the actual constraint. Measure the 95th percentile plan duration and throttle rate per state file before raising parallelism.

*Table 3: Performance levers, effect, and failure mode.*

| Lever | Mechanism | Expected effect | Trap |
|---|---|---|---|
| `-parallelism=N` | Worker pool size $P$ | Reduces $\lceil N / P \rceil$ term | Triggers 429 throttling above API quota |
| `-refresh=false` | Skips the `Read` leg | Cuts plan time substantially | Plans against stale state can create duplicates or miss deletions |
| `-minimal-refresh` (1.12+) | Refreshes only resources whose configuration or dependencies changed | Cuts refresh calls with smaller plans | Requires Terraform 1.12+; verify drift assumptions |
| `TF_PLUGIN_CACHE_DIR` | Reuses provider binaries across directories | Speeds up `init` and reduces bandwidth | Concurrent `init` processes can corrupt cache entries; serialize or isolate per job |
| State splitting | Shrinks $N$ per state | Linear reduction in refresh calls and blast radius | Cross-state dependencies require `terraform_remote_state` or explicit contracts |
| Provider retry tuning | Backoff with jitter | Absorbs transient throttling | Excessive retries inflate wall-clock time and mask quota exhaustion |

`-minimal-refresh`, introduced in Terraform 1.12, refreshes only resources that are part of the planned change graph rather than every managed object. It is valuable for large states where most resources are untouched, but it changes the scope of drift detection: drift in resources outside the minimal set is not surfaced in that run, so schedule periodic full refreshes or drift-detection jobs rather than relying on minimal refresh alone. `-refresh=false` is more dangerous still; reserve it for emergency recovery when the provider API is unavailable or a known-broken import has produced an unreadable attribute, and always follow it with a full refresh-only plan.

```bash
# Safe parallel tuning after measuring throttling.
export TF_PLUGIN_CACHE_DIR="/tmp/terraform-plugin-cache"
terraform plan -parallelism=20 -lock-timeout=120s

# Terraform 1.12+ minimal refresh for a large but narrow change.
terraform plan -minimal-refresh -parallelism=15

# Emergency only: skip refresh, then reconcile explicitly afterward.
terraform plan -refresh=false
terraform apply -refresh-only
```

State file size and blast radius grow together: a monolithic state with more than roughly 200 to 500 resources becomes slow to plan, tends to be locked for long periods, and makes a single bad plan risky for the whole estate. Split along ownership, lifecycle, and change-frequency boundaries, not arbitrary resource counts, and keep shared outputs explicit. Each split state needs its own backend key, its own CI run, and a documented dependency on upstream states; splitting without ownership boundaries just relocates the monolith into many coupled states.

> [!question]- Think first: a plan that used to take four minutes now takes twenty-five and logs show intermittent `429` responses. Should you lower or raise `-parallelism`, and what else should you check first?
> **Solution:** Lower `-parallelism` to stop the retry storm while checking subscription quotas, provider retry settings, and the number of resources whose configuration actually changed. Throttling makes effective concurrency collapse because retries occupy worker slots; reducing $P$ below the quota ceiling restores throughput. Then consider minimal refresh or state splitting for long-term duration.

## 5. State disaster recovery and partial-apply forensics

An apply is not transactional across resources: the walker persists state after each completed vertex and may partially update infrastructure before failing. When a crash or process kill occurs mid-apply, Terraform writes a local emergency file named `errored.tfstate` in the working directory containing the last known state, and the next successful apply may reject it or require manual reconciliation. The first rule of forensics is to preserve every artifact: the backend object and its versions, any `errored.tfstate`, logs, and the plan file, before attempting any write.

*Figure 3: Partial-apply crash recovery flowchart.*

```mermaid
flowchart TD
    C["Apply crashes mid-walk or returns an interrupted error"] --> A["Copy errored.tfstate and preserve logs and plan file"]
    A --> B{"Does backend state show the partial progress?"}
    B -->|"Yes"| D["Run terraform plan -refresh-only to inspect real drift"]
    B -->|"No"| E["Restore latest valid object version in Blob, S3, or GCS"]
    E --> D
    D --> F{"Plan shows only expected remaining changes?"}
    F -->|"Yes"| G["Run targeted apply or full apply to converge"]
    F -->|"No"| H["Reconcile with import or state rm or state push from verified backup"]
    H --> D
    G --> I["Verify clean plan and archive incident artifacts"]
```

Serial and lineage conflicts arise when a restored state has a lower serial than the backend's current state or a different lineage. Terraform refuses `state push` with a serial mismatch unless the operator passes a flag or raises the serial, and it refuses a lineage mismatch because the two states are from different histories. Never edit lineage to force a push; merge or restore from the correct history instead. The safe recovery order is: identify the latest known-good object version in cloud versioning, restore it to a scratch location, inspect it with `terraform show`, then push it with `terraform state push` after confirming lineage and serial, and finally run `terraform plan -refresh-only` to reconcile any real infrastructure that diverged after the restored snapshot.

Removing a resource from state accidentally with `terraform state rm` does not delete the cloud object; the resource becomes unmanaged and the next plan proposes to create a new one, causing duplicate infrastructure if applied blindly. The fix is to restore the prior state version or re-import the existing object with `import` blocks or `terraform import` before applying any plan that creates the same resource. Similarly, corrupted state cannot be repaired in place: restore the last good version, verify JSON integrity with a parser, and only then resume normal operations. Post-incident drift detection should classify residual divergence using a severity taxonomy [5] and feed findings back into alerts rather than manual spot checks.

*Table 4: Disaster recovery runbook matrix.*

| Scenario | Detection signal | Primary recovery | Verification and prevention |
|---|---|---|---|
| Apply process killed mid-run | Interrupted error, local `errored.tfstate` | Preserve artifacts, refresh-only plan, resume apply | Clean plan; enable remote backend versioning |
| Backend state corrupted | JSON parse failure or plan panic | Restore prior object version (Blob snapshots, S3/GCS versioning), `state push` | Parse restored JSON, verify lineage and serial |
| Accidental `state rm` | Plan proposes to create an existing resource | Restore prior state version or import existing object | No duplicate resources; protect state with lock and review gate |
| Wrong backend targeted (`-reconfigure`) | Plan wants to create everything | Stop, restore old backend, `init -migrate-state` | Empty plan after migration; require backend flags in CI |
| Stale lock after crash | Lock timeout or 412/423 error | Confirm no active run, remove stale lock or wait for lease expiry | Audit lock holder; tune lease duration |
| Out-of-band drift | Refresh-only plan shows diffs | Decide revert or `-refresh-only` adopt; classify severity | Drift alerting; scheduled refresh-only plan |

> [!warning] Production / exam trap
> Never delete or force-unlock a state lock while an apply might still be running, and never hand-edit `serial` or `lineage` to bypass a `state push` guard. Both actions create the exact conditions for two concurrent writes or a forked history, and cloud versioning will not save you from a state that is internally consistent but semantically wrong. Verify the lock holder and the running processes first.

A useful forensic rule is that every write to the backend must be explainable by a known run: check the backend audit log for the principal and timestamp, match it against CI job records, and confirm whether any local operator had a state lock. If the audit trail cannot attribute a write, treat the state as suspect until reconciled rather than applying over it.

> [!important]
> `terraform plan -refresh-only` followed by `terraform apply -refresh-only` is the canonical post-incident reconciliation step: it updates `prior` state to match live infrastructure without mutating the cloud, making the next normal plan meaningful. Run it after every partial apply, restored snapshot, or out-of-band emergency change before resuming routine applies.

This reconciliation is not a substitute for restoring a legitimate history; it only aligns recorded state with observed resources. Use the version-restore workflow first when state content is missing or corrupted, and use refresh-only afterward to absorb real-world drift that accumulated during the outage.

> [!question]- Think first: after restoring an S3 state object from a version three days old, `terraform state push` is rejected with a serial mismatch. What should you do next?
> **Solution:** Do not force the push blindly. Compare the restored state's serial and lineage with the current backend object and with any newer backup or `errored.tfstate`. If the backend object is corrupted, restore the newest valid version that still has the expected lineage and, if needed, push with `-force` only after confirming the restored serial is intentionally chosen; then run `-refresh-only` to reconcile real drift. If the lineage differs, you are restoring a different history and must merge or import instead.

## Key takeaways

- Backends provide lineage and serial protection, distributed locking, encryption, and versioning; versioning plus versioned objects is the minimum for recoverability.
- Terraform 1.10+ supports native S3 locking via `use_lockfile = true` and conditional `If-None-Match` writes, making legacy DynamoDB tables unnecessary for new configurations.
- Azure Blob leases, GCS generation preconditions, PostgreSQL advisory locks, and Consul sessions all realize the same lease-based mutual exclusion model.
- `terraform init -migrate-state` copies state with lineage intact; `-reconfigure` abandons old state and is the wrong choice during a backend move.
- Plan time scales as $\lceil N / P \rceil \cdot \bar{t}_{\text{API}}$ until cloud throttling dominates; tune parallelism against quotas and use minimal refresh deliberately.
- Split monolithic states along ownership and lifecycle boundaries once they exceed roughly 200 to 500 resources, and keep shared outputs explicit.
- After a partial apply, preserve `errored.tfstate`, restore the latest valid versioned object, `state push` with valid lineage and serial, then run `-refresh-only`.
- Never bypass serial or lineage guards or force-remove locks while an apply might still be active.

## Chapter exam

Pass bar: answer at least 6 of 7 correctly with both the recovery action and the invariant it preserves, following the schedule in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

**1.** You are moving a state from Azure Blob to S3 and want no downtime. Which command copies state, and what must be true before unfreezing applies?

> [!success]- Show solution
> **Answer:** Back up with `terraform state pull`, update the backend block, run `terraform init -migrate-state`, then run `terraform plan` against the new backend and confirm an empty plan before unfreezing operators. The lineage and serial must match the backup.
>
> **Why:** Migration copies the same state document; a non-empty plan or mismatched lineage means the new backend is not carrying the correct history, so rollback via the old backend is still safe.

**2.** A pipeline receives a `412 Precondition Failed` writing to S3 with `use_lockfile = true`. Why did it happen and why is raising the retry count insufficient?

> [!success]- Show solution
> **Answer:** Another run holds the `<key>.tflock` object, or a crashed run left a stale lockfile. Retries only help for short contention; a stale lock requires confirming no apply is active and deleting the `.tflock` object.
>
> **Why:** The lockfile is an atomic existence check; retries preserve mutual exclusion but cannot clear a lock whose owner is gone.

**3.** A plan on 1,200 resources is slower after raising `-parallelism` from 10 to 40. Explain using the latency model.

> [!success]- Show solution
> **Answer:** The cloud API throttles at high concurrency, so provider calls return 429 responses and enter backoff; effective service rate falls below the nominal $P$. Reduce parallelism toward the quota ceiling and address retry configuration or split the state.
>
> **Why:** The model assumes a fixed $\bar{t}_{\text{API}}$; throttling increases $\bar{t}_{\text{API}}$ faster than the reduction in $\lceil N / P \rceil$.

**4.** Why is `-refresh=false` dangerous during normal operations, and what command should always follow an emergency use?

> [!success]- Show solution
> **Answer:** It plans against stale state, so deleted or out-of-band modified resources can be recreated or missed. Follow it with `terraform plan -refresh-only` and `apply -refresh-only` to reconcile state with reality.
>
> **Why:** Refresh is the read leg of reconciliation; skipping it removes the comparison between recorded and live state.

**5.** After a failed apply, `errored.tfstate` exists locally and the backend also has partial progress. Which artifact wins, and what is the first safe step?

> [!success]- Show solution
> **Answer:** Preserve `errored.tfstate`, logs, and the plan file, then inspect the backend state and run a refresh-only plan to see actual drift before writing anything. The backend is the system of record; the local file is forensic evidence.
>
> **Why:** Applying again over an unknown combination of partial writes risks duplicate resources; refresh-only makes real infrastructure visible without mutation.

**6.** A `state push` is rejected because the restored state has a different lineage. What does this mean and what must not be done?

> [!success]- Show solution
> **Answer:** The restored file is from a different state history, not simply an older snapshot of the same state. Do not edit lineage to force the push; restore the correct lineage's history or import resources into the current state.
>
> **Why:** Lineage ties the state to one history across migrations; forcing a mismatch can silently fork history and lose tracking of existing resources.

**7.** When should a monolithic state be split, and what two characteristics should guide the split boundary?

> [!success]- Show solution
> **Answer:** Split once refresh time, lock duration, or blast radius becomes operationally significant, typically past roughly 200 to 500 resources, guided by ownership boundaries and lifecycle or change-frequency boundaries.
>
> **Why:** Splitting shrinks $N$ per plan and confines risk, but arbitrary splits create cross-state coupling that is worse than the monolith; boundaries must align with how teams own and change resources.

## References

1. Gray, C., and Cheriton, D. (1989). *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency.* ACM SOSP 1989. https://doi.org/10.1145/74851.74870
2. Burrows, M. (2006). *The Chubby Lock Service for Loosely-Coupled Distributed Systems.* USENIX OSDI 2006. https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems
3. Lamport, L. (1978). *Time, Clocks, and the Ordering of Events in a Distributed System.* Communications of the ACM 21(7), 558–565. https://doi.org/10.1145/359545.359563
4. Gilbert, S., and Lynch, N. (2002). *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services.* ACM SIGACT News 33(2), 51–59. https://doi.org/10.1145/564585.564601
5. Bhagvanthakur, S. (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* arXiv:2608.18173. https://arxiv.org/abs/2608.18173
6. HashiCorp Terraform Documentation — *Backend configuration* and S3, AzureRM, GCS, PG, Consul, HTTP, and OCI backend references. https://developer.hashicorp.com/terraform/language/backend
7. OpenTofu Documentation — *State and backend configuration.* https://opentofu.org/docs/language/settings/backends/

**Next chapter:** [[DevOps/Terraform/04_Modules_And_Architecture/01_Module_Design_Composition_And_Versioning|01 — Module design, composition, and versioning]]
