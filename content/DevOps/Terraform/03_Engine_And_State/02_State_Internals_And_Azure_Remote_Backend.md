---
tags: [terraform, azure, iac, devops, learning, state, backend, azurerm, blob-storage, locking, encryption]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Terraform in Depth (Hafner), Ch. 6 — why state exists, the three storage bars, state JSON anatomy, backends, partial configuration, cloud block, and migration"
  - "Terraform: Up and Running (Brikman), Ch. 3 — remote backends, locking, encryption, and the bootstrap problem; Ch. 6 — secrets in state and plan files"
  - "Mastering Terraform (Tinderholt), Ch. 1-2 and Ch. 10 — backend triangulation, partial configuration in CI, and state protection guidance"
  - "HashiCorp Terraform Associate (003) Exam Guide (Dhanasekaran and Gowda), Ch. 6 — backend rules, supported backends, and force-unlock"
  - "https://developer.hashicorp.com/terraform/language/backend/azurerm"
  - "https://opentofu.org/docs/language/state/encryption/ (OpenTofu client-side state encryption)"
  - "Gray, C. and Cheriton, D. (1989). Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency. ACM SOSP 1989. https://doi.org/10.1145/74851.74870"
  - "Burrows, M. (2006). The Chubby Lock Service for Loosely-Coupled Distributed Systems. USENIX OSDI '06. https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems"
  - "Hummer, W., Rosenberg, F., Oliveira, F., and Eilam, T. (2013). Testing Idempotence for Infrastructure as Code. ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19"
  - "Guerriero, M., Garriga, M., Tamburri, D. A., and Palomba, F. (2019). Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry. IEEE ICSME 2019. https://doi.org/10.1109/ICSME.2019.00092"
---

# 02 — State internals and the Azure remote backend

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Engine and State]] · Prev: [[DevOps/Terraform/03_Engine_And_State/01_DAG_Dependencies_Lifecycle_And_Checks|DAG, dependencies, lifecycle, and checks]] · Next: [[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State|State isolation, workspaces, and cross-state]]

> [!abstract] Abstract
> Terraform state is the persistent mapping from configuration addresses to real cloud object identifiers, serialized as versioned JSON in a remote backend whose durability, confidentiality, and availability govern every plan and apply [3]. Because concurrent writers can corrupt that single shared object, the `azurerm` backend serializes access through native Azure Blob leases — time-bounded mutual-exclusion grants whose semantics descend from distributed-systems leases and lock services [1], [2]. This note dissects the state document (`serial`, `lineage`, `outputs`, `resources`, `check_results`), states the formal lease-exclusivity and monotonicity invariants that protect it, and constructs the production Azure backend with passwordless Microsoft Entra ID authentication and bootstrap-based migration [4]. The thesis is that a state store must be engineered as a secret-bearing, lease-protected database whose convergence, $f(f(S)) = f(S)$, is verified by an empty plan [3].

**In one sentence:** State is Terraform's memory of the mapping between code and real Azure objects — written as plaintext JSON to a backend — so the backend must be durable, encrypted, highly available, and lease-locked before it ever touches production.

The governing rule is concise: **state is a secret-bearing database, not a cache file.** It records every attribute of every managed resource, including passwords and keys in plaintext, and losing or corrupting it blinds Terraform to infrastructure that still exists. The state store therefore receives the same access discipline as the secrets themselves, and the `azurerm` Blob backend with Microsoft Entra ID authentication is the production default on Azure.

The previous note controlled execution order. Every reviewed plan, however, diffed code against a snapshot that Terraform carried between runs — and that snapshot, not the graph, decides what Terraform believes exists. This note opens the snapshot (see Figure 1), states the three requirements any backend must satisfy, and then builds the production Azure Blob backend: triangulation, lease locking, passwordless authentication, bootstrap, and migration. Client-side encryption closes the note, explicitly labeled as an OpenTofu-only capability, because Hafner's book and the exam guide both stop at "encrypt the backend" and the tooling boundary must remain precise.

```mermaid
flowchart LR
    C["Configuration (HCL desired state)"] -->|"plan diff"| S["State document (serial, lineage, outputs, resources)"]
    R["Azure reality (ARM Resource IDs)"] -->|"refresh reads"| S
    S -->|"apply writes serial + 1 under lease"| B["azurerm backend (Storage Blob + lease)"]
    B -->|"state pull and remote reads"| C
```

*Figure 1: The state document mediates between configuration and Azure reality; every read and write passes through the lease-protected `azurerm` backend.*

> [!info] New to state files?
> Imagine a chess score sheet kept beside the board: every move is recorded so the game can be resumed, verified, or replayed. Terraform's state file is that score sheet for infrastructure — it records which real object (by its cloud-assigned ID) corresponds to each block in the code, plus the last-known attributes Terraform observed. Without the score sheet, Terraform would have to guess which tags or names belong to which resources on every run, and guesses fail the moment two similar resources exist.

## 1. Why state exists at all

State solves an identity problem that naming conventions cannot. Azure resources carry immutable identifiers assigned by the platform, and not every resource type is reliably searchable by tags or names at the speed and completeness a plan requires, so Terraform stores the authoritative linkage — code address to real object ID — in state instead of rediscovering it by guessing. That single decision yields three benefits Hafner identifies: **correct targeting** (updates and deletes hit the exact object Terraform created, even after renames in Azure), **performance** (steady-state plans read stored attributes instead of re-querying every API for every resource), and **simpler engine logic** (the diff between configuration and stored attributes is computed locally, with refresh narrowing the gap to reality).

State also carries resources that exist nowhere in the cloud. The `random`, `time`, `tls`, and `terraform_data` resources from Theme 2 have no Azure object at all; their entire existence is a generated password, a recorded timestamp, or a trigger value persisted in state. Deleting that state does not merely lose track of infrastructure — it loses the passwords, keys, and timestamps themselves, which is why state-only resources make backend hygiene non-negotiable even in small stacks. Glenn formalizes the relationship as the **state triplet**: codebase, state object in the backend, and running resources must agree, and every recovery procedure in this theme is ultimately "restore triplet agreement, then verify with a no-change plan."

> [!question]- Think first: You delete the state file for a stack that includes a `random_password`. Azure resources survive, but what else is permanently lost?
> **Solution:** The generated password stored only in state — state-only resources like `random_password`, `time`, `tls`, and `terraform_data` exist nowhere in Azure, so losing state loses the secret and any persisted timestamps or triggers, not just the code-to-ID mapping.

## 2. The three bars every backend must clear

Hafner evaluates state storage against three criteria, and a backend that fails any one of them fails in production regardless of convenience. **Resiliency** means durability against loss and corruption: Hafner cites S3's "eleven nines" durability as the reference point, and pairs it with his operational rule that untested backups are worthless — versioning and restore drills matter more than marketing numbers.

**Security** means protecting the state object as a secrets store, because state contains every attribute of every managed resource in plaintext, including sensitive values that `sensitive = true` merely hid from console output. **Availability** means the backend answers when pipelines call: Hafner sets the bar at 99.99% ("four nines," under roughly four and a half minutes of downtime per month), since no state access means no deploys at all. Guerriero et al. [4] document that industrial IaC adoption is shaped by exactly such maintainability and operational-support pain points, which places backend engineering among the first operational competencies a Terraform team must institutionalize.

*Table 1: The three backend requirements, their failure modes, and the Azure-native controls that satisfy them.*

| Bar | What failure looks like | What satisfies it |
|---|---|---|
| Resiliency | State blob deleted, overwritten, or silently corrupted; Terraform goes blind | Blob versioning and soft delete, tested restore, `state pull` backups after surgery |
| Security | Anyone with read access harvests passwords, keys, connection strings | Encryption at rest and in transit, RBAC-only access (no storage keys), private networking, tight audit logging |
| Availability | Backend outage blocks every plan and apply against that root | Geo-redundant storage tier, healthy region choice, short lock-timeout waits instead of manual retries |

Since Terraform 1.3, every built-in backend *can* meet these requirements, but Hafner warns that compatibility is not guaranteed across core versions — 1.3 itself deleted the lockless legacy backends — and that per-backend configuration (locking, encryption, logging, access, backup) is where production either happens or does not. Brikman's Chapter 3 reaches the same conclusion from the team-workflow side: never commit a local `terraform.tfstate` to version control, never share one laptop's state file as the team source of truth, and always run a remote backend with locking and encryption. The local backend remains fine for solo experiments, and Hafner is equally clear that it never belongs in production.

The failure mode those requirements prevent deserves emphasis. When a state object is lost or corrupted, the running Azure resources do not disappear — they become unmanaged orphans that Terraform can no longer update, replace, or destroy, while every subsequent plan proposes creating second copies under colliding names. Recovery then means painstaking re-import of each resource against matching code blocks until the plan converges to no changes, which is why prevention (versioning, soft delete, tested restores) always beats restoration heroics. Glenn states the same priority as policy: prefer prevention via access policy over restoration, and treat any state surgery as a narrow-window, fully verified operation.

Convergence itself is the empirical signature of idempotence: a configuration function $f$ applied to a state $S$ must satisfy

$$f(f(S)) = f(S)$$

where $S$ denotes the complete infrastructure state and $f$ denotes one `apply` of the configuration. Hummer et al. [3] formalize state-transition models for Infrastructure-as-Code and automate the testing of this idempotence property across repeated executions; in Terraform practice, a `terraform plan` that reports "No changes." is the observable witness that $f(f(S)) = f(S)$ holds for the managed address set.

After any deliberate state surgery an explicit backup is taken and proven readable. `terraform state pull` prints the raw backend JSON to stdout, so redirecting it to a file outside the repository and validating the JSON before touching anything is the standard pre-surgery check:

```bash
terraform state pull > backup-$(date +%F-%H%M).tfstate
jq -e '.version == 4' backup-*.tfstate
```

## 3. Anatomy of the state JSON

State is a single JSON document per root module, and reading it once reveals where Terraform's beliefs reside. The example below follows Hafner's Chapter 6 walkthrough shape — a child module containing a `random_password` and a `check` result — annotated field by field:

```json
{
  "version": 4,
  "terraform_version": "1.12.0",
  "serial": 6,
  "lineage": "7490ef49-0000-4000-8000-000000000001",
  "outputs": {
    "database_password": {
      "value": "plaintext-password-value",
      "type": "string",
      "sensitive": true
    }
  },
  "resources": [
    {
      "module": "module.database",
      "mode": "managed",
      "type": "random_password",
      "name": "database",
      "provider": "provider[\"registry.terraform.io/hashicorp/random\"]",
      "instances": [
        {
          "schema_version": 3,
          "attributes": {
            "result": "plaintext-password-value",
            "bcrypt_hash": "$2a$10$...",
            "length": 24
          },
          "sensitive_attributes": []
        }
      ]
    }
  ],
  "check_results": [
    {
      "object_kind": "check",
      "config_addr": "check.health_check",
      "status": "pass",
      "objects": [
        {
          "object_addr": "data.http.api",
          "status": "pass"
        }
      ]
    }
  ]
}
```

*Table 2: The semantic fields of a state document and the invariant each one enforces.*

| Field | Role | Invariant or consequence |
|---|---|---|
| `version` | State-format schema version (`4`) | Upgraded transparently by newer releases; writer version is informational |
| `terraform_version` | Release that wrote the file | Informational only; does not gate state compatibility |
| `serial` | Save counter | Increments by one per save; `state push` rejects files not newer than the backend |
| `lineage` | State-family UUID minted at first `init` | Immutable; `state push` rejects lineage mismatches across projects |
| `outputs` | Root-module outputs only, live values | Plaintext even when `sensitive = true`; child module outputs never appear |
| `resources` | Per-instance managed/data entries | Each instance stores `schema_version` and full provider-returned `attributes` |
| `check_results` | Persisted outcomes of `check` asserts | Keyed by config address; survives for dashboards and drift tooling |

> [!question]- Think first: `sensitive = true` is set on an output, yet the secret still appears in `terraform state show`. Why, and is there a state edit that fixes it?
> **Solution:** State stores the live `value` in plaintext for every output and every attribute; `sensitive = true` only masks CLI console output. The defense is backend encryption plus restricted access, not scrubbing JSON by hand — hand edits break `serial` and `lineage` invariants.

Seven fields carry the semantics summarized in Table 2. `version: 4` is the state-format schema version, upgraded transparently by newer releases (Hafner's copy reads 1.5.4 as the writer; the format version is what matters, not the writer). `terraform_version` records which release wrote the file and is informational only. **`serial`** increments by one on every save and acts as the overwrite guard: `terraform state push` refuses a file whose serial is not newer than the backend's, so stale copies cannot silently rewind history (the documented manual-edit trick bumps the serial by one to pass that check deliberately). **`lineage`** is a UUID minted at first `init` that never changes; it identifies one state family, and `state push` refuses lineage mismatches, which stops one project's state from being pushed over another's by accident.

Formally, a candidate document $S'$ is accepted against the current document $S$ exactly when lineage is preserved and the serial advances monotonically:

$$\text{accept}(S', S) \iff \ell(S') = \ell(S) \;\land\; s(S') > s(S)$$

Here $\ell(S)$ is the lineage UUID of state family $S$, $s(S)$ is its integer `serial`, and $\text{accept}(S', S)$ means `state push` accepts $S'$ over $S$. A normal save advances the counter as $s_{k+1} = s_k + 1$, so serial monotonicity ($s' > s$) orders revisions within one family while lineage equality ($\ell' = \ell$) prevents cross-project overwrites; together they form a simple logical epoch that complements the transport-level Blob lease.

The remaining fields hold content. `outputs` contains **root-module outputs only** — child module outputs never appear here — each with its live `value` in plaintext, which is why a `sensitive = true` output still exposes its secret to anyone who reads state. `resources` arrays carry one entry per managed or data resource: `module` (omitted at root), `mode` (`managed` or `data`), `type`, `name`, the `provider` source address in brackets, and `instances`, where each instance records `schema_version` (the provider's per-resource schema revision) and the full `attributes` map exactly as the provider returned them. **`check_results`** persists the pass/fail outcome of every `check` assert from the previous note, keyed by config address — the mechanism that lets failed health probes survive in state for dashboards and drift tooling to consume.

> [!warning] Production/Exam trap
> `sensitive = true` masks console output only; the value sits in `outputs` and in `attributes.result` as plaintext JSON. The exam tests this repeatedly: state files and saved plan files both contain secrets, `terraform show -json` prints them, and the correct defense is backend encryption plus restricted access — never scrubbing values out of state by hand.

## 4. The production azurerm backend on Azure Blob

The `azurerm` backend stores state as a blob in Azure Storage, located by four coordinates that *Mastering Terraform* calls triangulation: **resource group** (`resource_group_name`), **storage account** (`storage_account_name`), **blob container** (`container_name`), and **blob name** (`key`). Only the full quadruple identifies one state object, which is why a typo in any coordinate either fails `init` loudly or — worse — points at the wrong state quietly. The backend acquires a **native Azure Blob lease** on the state blob for the duration of each operation, providing the same mutual exclusion DynamoDB gives the S3 backend with no side table to provision. Concurrent runs block on the lease; `-lock-timeout=5m` makes a run wait politely instead of failing instantly (keep the timeout below the pipeline job timeout), and `terraform force-unlock <LOCK_ID>` — using the exact ID from the locking error — releases an orphaned lease after confirmation that no live run owns it.

```hcl
terraform {
  required_version = ">= 1.10, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-euwe"
    storage_account_name = "sttfstateprod001"
    container_name       = "tfstate"
    key                  = "app-prod.tfstate"
    use_azuread_auth     = true
    use_oidc             = true
  }
}

provider "azurerm" {
  subscription_id                 = "00000000-0000-0000-0000-000000000000"
  resource_provider_registrations = "core"
  features {}
}
```

The Blob lease is an instance of the classic lease abstraction introduced by Gray and Cheriton [1]: a writer is granted exclusive ownership of a resource for a bounded time interval and must renew before expiry or forfeit ownership. In the `azurerm` backend, a run $A$ holds the state blob exclusively over the half-open interval

$$\bigl[t^{A}_{\text{acquire}},\; t^{A}_{\text{expire}}\bigr), \qquad t^{A}_{\text{acquire}} \le t < t^{A}_{\text{expire}}$$

where $t^{A}_{\text{acquire}}$ is the timestamp at which the blob lease is granted to run $A$ and $t^{A}_{\text{expire}}$ is its expiry instant; mutual exclusion between two runs $A$ and $B$ requires

$$\bigl[t^{A}_{\text{acquire}}, t^{A}_{\text{expire}}\bigr) \cap \bigl[t^{B}_{\text{acquire}}, t^{B}_{\text{expire}}\bigr) = \varnothing, \qquad A \neq B.$$

If a holder dies, expiry ($t \ge t^{A}_{\text{expire}}$) permits a successor to acquire the lease, which is why `force-unlock` exists only to shorten a dead holder's lease, never to steal one from a live run (see Figure 2). Burrows [2] demonstrated in Chubby that coarse-grained distributed locks require lease renewal plus fencing or sequencer mechanisms so that a paused former holder cannot commit stale writes after expiry; Terraform mirrors that design at two levels, since the Blob lease excludes concurrent holders while serial monotonicity (Section 3) prevents a stale state document from overwriting a newer revision.

```mermaid
flowchart TD
    A["Run begins plan or apply"] --> B{"Acquire blob lease"}
    B -->|"Free"| C["Lease held: t_acquire <= t < t_expire"]
    B -->|"Held by another run"| D["Wait up to -lock-timeout"]
    D --> B
    C --> E["Write state with serial + 1"]
    E --> F["Release lease on exit"]
    C -->|"Holder dies; lease expires"| G["force-unlock only after holder proven dead"]
```

*Figure 2: Lease lifecycle for the `azurerm` backend — acquire, hold for $[t_{\text{acquire}}, t_{\text{expire}})$, commit a monotonically numbered state revision, and release or expire.*

Authentication is where production diverges from the books' older examples. *Mastering Terraform* teaches stored access keys and service-principal secrets for the backend; the current production shape is passwordless Microsoft Entra ID authentication: `use_azuread_auth = true` routes backend access through Microsoft Entra ID instead of a storage account key, `use_oidc = true` exchanges a short-lived federated token (for example from a CI identity) for that access, and `shared_access_key_enabled = false` on the storage account disables key-based authentication entirely so no key exists to leak. Grant the identity that runs Terraform (pipeline managed identity, workload identity, or federated service principal) the **Storage Blob Data Contributor** role scoped to the state container only — least privilege at the exact resource the backend touches, never subscription-wide data access (the access topology is summarized in Figure 3).

```mermaid
flowchart LR
    A["Terraform root (code + backend azurerm)"] -->|"4 coordinates: RG / storage / container / key"| B["Storage account sttfstateprod001"]
    B --> C["Blob container tfstate"]
    C --> D["Blob app-prod.tfstate"]
    D -->|"Lease lock held during plan/apply"| A
    E["Entra ID (use_azuread_auth + use_oidc)"] -->|"Storage Blob Data Contributor"| C
```

*Figure 3: Triangulation coordinates, Entra ID authorization, and lease direction between a Terraform root and its state blob.*

Three storage settings complete the production posture, and they are provisioned in the bootstrap root (Section 5) rather than by hand. Enable **blob versioning** so every state save keeps a restorable predecessor — Hafner's tested-backup rule made operational. Enable **soft delete** with a retention window so a deleted state blob is recoverable rather than final. Apply an Azure **CanNotDelete** resource lock on the storage account (or its resource group) so even a privileged mistaken delete operation is refused by the platform. Together with Geo-redundant storage (`GRS` or `GZRS`) and private networking where the estate requires it, these settings satisfy all three requirements from Section 2 on Azure-native tooling.

The bootstrap root declares that posture in code. Note the `azurerm ~> 4.0` shapes: the container takes `storage_account_id`, blob retention lives under `blob_properties`, and `shared_access_key_enabled = false` removes key authentication at the account level so Entra ID is the only door left:

```hcl
resource "azurerm_storage_account" "tfstate" {
  name                     = "sttfstateprod001"
  resource_group_name      = azurerm_resource_group.tfstate.name
  location                 = azurerm_resource_group.tfstate.location
  account_tier             = "Standard"
  account_replication_type = "GRS"

  shared_access_key_enabled = false

  blob_properties {
    versioning_enabled = true

    delete_retention_policy {
      days = 30
    }
  }
}

resource "azurerm_storage_container" "tfstate" {
  name                  = "tfstate"
  storage_account_id    = azurerm_storage_account.tfstate.id
  container_access_type = "private"
}

resource "azurerm_management_lock" "tfstate" {
  name       = "do-not-delete-tfstate"
  scope      = azurerm_storage_account.tfstate.id
  lock_level = "CanNotDelete"
  notes      = "Terraform state storage: Tier-0. Changes via the bootstrap root only."
}
```

Run-scoped access then lands as a single container-scoped assignment for the identity Terraform itself runs as. When the pipeline authenticates with a user-assigned managed identity or a federated service principal, this one grant is the entire data-plane permission the backend needs — no subscription-wide Storage Blob Data Contributor, no second key to rotate:

```hcl
resource "azurerm_role_assignment" "tfstate_pipeline" {
  scope                = azurerm_storage_container.tfstate.id
  role_definition_name = "Storage Blob Data Contributor"
  principal_id         = azurerm_user_assigned_identity.pipeline.principal_id
}
```

**Bad:** Committing a storage account `access_key` in the backend block and rotating it by hand when a laptop is lost. **Good:** `use_azuread_auth = true` with `use_oidc = true`, `shared_access_key_enabled = false` on the account, and a container-scoped Storage Blob Data Contributor assignment for the pipeline identity. The key never exists, so it never leaks, and Entra ID conditional access and audit logging govern every state read.

> [!question]- Think first: A security review asks why the `azurerm` backend block has no access key and why storage account key auth is disabled. What three settings make that work?
> **Solution:** `use_azuread_auth = true` routes backend access through Entra ID, `use_oidc = true` exchanges a short-lived federated token for it, and `shared_access_key_enabled = false` removes key authentication at the account. The pipeline identity gets only a container-scoped Storage Blob Data Contributor assignment.

## 5. Bootstrap, partial configuration, and migration

The backend itself faces a chicken-and-egg problem: the storage account and container that will hold state must exist before any `backend "azurerm"` block can use them, yet that storage infrastructure is itself Terraform-managed. The standard answer is a small **bootstrap root** — Brikman's `global/` folder — that runs with local state (or a temporary backend) precisely once to create the state resource group, storage account, container, versioning, soft delete, locks, and RBAC assignments. The real roots then migrate onto the new backend, and the bootstrap root's local state file is protected like any other state (ideally migrated into the backend it created, under its own key).

Production roots normally avoid hardcoding coordinates too, through **partial backend configuration**: commit an empty `backend "azurerm" {}` block, then supply the four coordinates at `init` time from CI variables or a `*.tfbackend` file:

```bash
terraform init \
  -backend-config="resource_group_name=rg-tfstate-prod-euwe" \
  -backend-config="storage_account_name=sttfstateprod001" \
  -backend-config="container_name=tfstate" \
  -backend-config="key=app-prod.tfstate"
```

Rather than passing four flags on every invocation, the coordinates are packaged into a dedicated `*.tfbackend` file passed with `-backend-config=app-prod.tfbackend`:

```hcl
# app-prod.tfbackend — supplied at init time, never imported by the configuration
resource_group_name  = "rg-tfstate-prod-euwe"
storage_account_name = "sttfstateprod001"
container_name       = "tfstate"
key                  = "app-prod.tfstate"
use_azuread_auth     = true
use_oidc             = true
```

The bootstrap root that creates that storage runs exactly once with local state, then migrates itself onto the backend it built. Its folder (`live/global/` in the next note's layout) stays separate from workload roots forever afterward: it is the only root allowed to change state-storage RBAC, locks, and retention, and every such change is a reviewed, narrow-window operation.

```bash
cd live/global
terraform init                  # local state, first run only
terraform apply                 # creates RG, storage account, container, locks
terraform state pull > global-bootstrap-backup.tfstate
```

Only after the storage posture verifies does migration begin, and migration always ends the same way: an empty plan against the new backend before anyone trusts it:

```bash
terraform init -migrate-state   # copy current state to the new azurerm backend
terraform plan                  # must report: No changes.
```

> [!question]- Think first: A root must move to a different backend while keeping its resources tracked, and its committed backend block is empty. How are the coordinates supplied, and which `init` flag copies state?
> **Solution:** Commit `backend "azurerm" {}` — backend blocks forbid `var.*` because they run at `init` — and pass coordinates via `-backend-config` flags or a `*.tfbackend` file; `terraform init -migrate-state` copies state, verified by a `No changes.` plan. `-reconfigure` would adopt the backend with empty state instead.

Partial configuration has two hard rules the exam loves. First, **a `backend` block forbids `var.*`, `local.*`, and data references**, because the backend is configured during `init` before variables are evaluated — the empty-block-plus-`-backend-config` pattern exists precisely to work around that constraint. Second, **`backend {}` XOR `cloud {}`**: a configuration carries exactly one backend, and the HCP Terraform `cloud` block (which replaces plan/apply with remote runs, not just storage) is mutually exclusive with every `backend` block (including `backend "azurerm"` and `backend "local"`). Hafner adds the practical corollary: prefer `-backend-config` files over inline `key=value` strings, because inline secrets land in shell history.

Changing backends is a guided migration, not a manual file copy. Edit the backend configuration, run `terraform init`, and Terraform detects the mismatch and offers to copy state: **`-migrate-state`** copies the current state version to the new backend (older versions and history remain the operator's responsibility to preserve), while **`-reconfigure`** adopts the new backend configuration without copying anything — a fresh, empty state at the new location. Choose migrate-state when the resources must stay tracked, choose reconfigure only when a clean slate is deliberate (for example, re-importing everything into a rebuilt backend), and always verify with an empty plan afterward.

> [!tip] Expert corner
> Hafner's Consul walkthrough generalizes to every backend: keep the committed block empty, pass a checked-in-but-secret-free `*.tfbackend` file per environment in CI, and inject credentials through environment variables or OIDC federation. Coordinates are not secrets; keys are — and with `use_azuread_auth` there are no keys to inject at all, which collapses the whole auth triad Hafner describes (hardcoded, config file, environment) into identity tokens.

## 6. Client-side encryption with OpenTofu (OpenTofu-only)

Everything above encrypts state in transit and at rest through the storage platform. OpenTofu additionally offers **client-side state encryption**, where the CLI encrypts the state (and plan) payload before it leaves the machine, using keys you control — so the backend operator, including Azure Storage itself, never sees plaintext. Hafner's book predates this feature's coverage (he teaches backend encryption only), so this section is current-tooling guidance sourced from the OpenTofu documentation rather than from the book.

```hcl
terraform {
  encryption {
    key_provider "pbkdf2" "my_passphrase" {
      passphrase = var.state_passphrase
    }

    method "aes_gcm" "aes_gcm_key" {
      keys = key_provider.pbkdf2.my_passphrase
    }

    method "unencrypted" "migration" {}

    state {
      method = method.aes_gcm.aes_gcm_key

      fallback {
        method = method.unencrypted.migration
      }
    }

    plan {
      method = method.aes_gcm.aes_gcm_key

      fallback {
        method = method.unencrypted.migration
      }
    }
  }
}
```

Read the block carefully before adoption. The `key_provider` derives key material (the example uses PBKDF2 over a passphrase supplied as a variable, fed from a secret store at run time); the `method "aes_gcm"` block applies AES-GCM encryption with that material; and the `state` and `plan` targets each declare an encryption method plus a `fallback` block referencing `method "unencrypted" "migration"` so OpenTofu can read existing plaintext payloads during migration before the fallback is removed. This is an **OpenTofu-only** feature: Terraform does not recognize the `encryption` block, so a configuration using it will not run under Terraform at all — the exact portability trade Hafner warns about when he notes that Terraform-to-OpenTofu stays easy while OpenTofu-to-Terraform becomes hard once engine-specific features enter the code. Keep the block in a `.tofu` file (which Terraform ignores) if both engines must share the same root, and keep backend encryption enabled regardless, because client-side encryption complements — never replaces — transport and at-rest protection.

> [!warning] Production/Exam trap
> Naming an `encryption` block in Terraform configuration is an error, not a no-op: the feature exists only in OpenTofu. On the exam and in review, the correct production answer for "secrets in state" under Terraform remains backend encryption, RBAC-only access, and short-lived credentials — client-side encryption is the OpenTofu steering-wheel choice, labeled as such everywhere it appears.

## Key takeaways

- State exists to bind code addresses to real cloud object IDs without search or guessing, to keep steady-state plans fast, and to persist state-only values such as generated passwords.
- Judge every backend on resiliency (eleven-nines durability, tested restores), security (plaintext secrets demand encryption and tight access), and availability (four nines, or no deploys happen).
- State JSON carries `version: 4`, `terraform_version`, incrementing `serial`, immutable `lineage`, root-only plaintext `outputs`, per-instance `attributes` under `schema_version`, and persisted `check_results`; `state push` accepts $S'$ over $S$ only when $\ell(S') = \ell(S)$ and $s(S') > s(S)$.
- The `azurerm` backend locates state by four coordinates (resource group, storage account, container, `key`) and locks it with a native Azure Blob lease whose exclusivity holds over $t_{\text{acquire}} \le t < t_{\text{expire}}$; `-lock-timeout` waits, `force-unlock <LOCK_ID>` releases a dead owner's lease.
- Run the backend passwordless: `use_azuread_auth = true`, `use_oidc = true`, `shared_access_key_enabled = false`, container-scoped Storage Blob Data Contributor, plus blob versioning, soft delete, and a CanNotDelete lock.
- Bootstrap the state infrastructure once from a `global/` root; commit empty `backend "azurerm" {}` blocks and pass coordinates with `-backend-config` or `*.tfbackend` files, because backend blocks forbid variables.
- `backend {}` and `cloud {}` are mutually exclusive; `-migrate-state` copies state to a new backend while `-reconfigure` starts fresh, and a "No changes." plan witnesses idempotence $f(f(S)) = f(S)$.
- Client-side `encryption {}` blocks are OpenTofu-only and break Terraform portability; Terraform's answer remains encrypted, RBAC-locked backends.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Why does Terraform need state at all if Azure resources have names and tags?

> [!success]- Show solution
> **Answer:** Names and tags are neither unique nor reliably searchable across all resource types; state stores the authoritative code-address-to-real-ID mapping (plus last-known attributes), which enables exact targeting, fast steady-state plans, and state-only resources like generated passwords.
>
> **Why:** Discovery by name is slow and ambiguous at scale; an immutable stored object ID keeps diffs deterministic and local.

### Question 2

`terraform state push` refuses your file citing serial. What changed, and what is the deliberate override?

> [!success]- Show solution
> **Answer:** `serial` increments on every save and acts as an overwrite guard, so a file older than the backend's serial is refused; the documented manual-edit path bumps `serial` by one (with backup and JSON validation) instead of reaching for `-force`.
>
> **Why:** The serial prevents a stale local copy from silently rewinding state history, and the documented override makes an intentional hand edit pass the same guard.

### Question 3

What are the four triangulation coordinates of `backend "azurerm"`, and what locks concurrent writers?

> [!success]- Show solution
> **Answer:** `resource_group_name`, `storage_account_name`, `container_name`, and `key`; writers serialize on a native Azure Blob lease — wait with `-lock-timeout`, release a dead owner's lease with `terraform force-unlock <LOCK_ID>`.
>
> **Why:** All four coordinates must match to identify one state blob, and the blob lease provides mutual exclusion with no side table to provision.

### Question 4

Why does the backend block forbid `var.*` references, and what pattern replaces them?

> [!success]- Show solution
> **Answer:** Backends are configured at `init` before variables evaluate, so references are illegal; commit an empty `backend "azurerm" {}` and pass coordinates via `-backend-config` flags or a `*.tfbackend` file.
>
> **Why:** Backend configuration runs during initialization, before the variable and data evaluation phases exist; partial configuration moves those values to `init` time.

### Question 5

Production config contains both a `cloud {}` block and `backend "azurerm" {}`. What happens?

> [!success]- Show solution
> **Answer:** Error: exactly one backend per configuration, and `cloud {}` (remote runs on HCP) is mutually exclusive with local backends; choose one integration style.
>
> **Why:** The `cloud` block replaces the local backend with HCP-managed remote runs, so the two backend declarations conflict at configuration validation.

### Question 6

A colleague proposes an `encryption {}` block to satisfy a Terraform-only security review. What is wrong with the plan?

> [!success]- Show solution
> **Answer:** Client-side state encryption is OpenTofu-only; Terraform rejects the block, so the reviewable production answer under Terraform is encrypted, RBAC-only backend storage with short-lived Entra ID credentials.
>
> **Why:** Naming `encryption {}` in Terraform configuration is an error, not a no-op, and the OpenTofu functionality breaks Terraform portability.

## References

1. C. Gray and D. Cheriton (1989). *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency.* ACM SOSP 1989 (SIGOPS Operating Systems Review). https://doi.org/10.1145/74851.74870
2. M. Burrows (2006). *The Chubby Lock Service for Loosely-Coupled Distributed Systems.* 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06). https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems
3. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). https://doi.org/10.1007/978-3-642-45065-5_19
4. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092

**Next chapter:** You now know what one state file contains and how to store it safely — but a single state holding every environment and component of a serious estate becomes a blast-radius and locking liability. Continue to [[DevOps/Terraform/03_Engine_And_State/03_State_Isolation_Workspaces_And_Cross_State|State isolation, workspaces, and cross-state]] to learn how file layout, CLI workspaces, and HCP workspaces trade off, and how roots safely consume each other's outputs.
