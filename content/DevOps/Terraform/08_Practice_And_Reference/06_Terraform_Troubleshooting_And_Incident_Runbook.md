---
tags: [terraform, opentofu, terragrunt, runbook, troubleshooting, incidents, state, providers, multi-cloud, devops, learning, theme-9]
created: 2026-12-24
updated: 2026-12-24
source:
  - "HashiCorp Terraform Documentation"
  - "OpenTofu Documentation"
  - "Terragrunt Documentation"
  - "HashiCorp Terraform Plugin Framework Docs"
  - "HashiCorp Terraform Stacks Docs"
  - "HashiCorp azurerm Provider Registry"
  - "HashiCorp aws Provider Registry"
  - "HashiCorp google Provider Registry"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, IEEE/ACM ICSE 2020"
  - "C. Gray and D. Cheriton (1989), Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency, ACM SOSP 1989"
  - "Robert Glenn (2026), Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform, O'Reilly Media"
---

# 06. Terraform and OpenTofu production troubleshooting and incident runbook (TF-TR-01 to TF-TR-40)

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 9 — Practice, Runbook, and Reference|Theme 9 — Practice, Runbook, and Reference]] · Prev: [[DevOps/Terraform/08_Practice_And_Reference/05_Advanced_Multi_Cloud_Ephemeral_Terragrunt_And_Provider_Labs|05 — Advanced hands-on labs (Labs 8–13)]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet|02 — CLI and HCL cheat sheet]]

> [!abstract] Abstract
> This runbook consolidates forty production incidents observed when Terraform and OpenTofu operate against real cloud control planes, organized into eight operational domains of five entries each: state and backend locking, HCL and graph planning, provider supply chain, Azure-specific APIs, AWS and GCP multi-cloud integration, refactoring and drift, testing and CI/CD, and OpenTofu, Terragrunt, and Stacks. Each entry pairs the exact error signature with root-cause analysis, a non-destructive diagnostic command, a remediation sequence, and a preventive control. The taxonomy mirrors the defect categories identified in empirical Infrastructure-as-Code research [9] and treats every state mutation as a lease-protected distributed operation [10], because the majority of severe outages in this corpus originate from concurrent writes, partial applies, or uncontrolled schema drift rather than from syntax errors. Operators should read the triage decision tree first, jump via Table 1 to the matching symptom, and never run a remediation that writes state before capturing a backup.

**In one sentence:** Forty battle-tested Terraform and OpenTofu failure signatures — from orphaned `.tflock` objects and `errored.tfstate` partial applies to `azurerm` 4.x upgrades, STS audience mismatches, and Terragrunt missing-state errors — with exact errors, root causes, safe diagnostics, remediations, and prevention controls.

If you remember only one thing: before touching any state or lock, run `terraform state pull > backup.tfstate` (or copy the remote state object) and inspect with `terraform plan -refresh-only`; almost every "corrupted state" incident in this runbook was a hasty `force-unlock` or manual `state rm` that destroyed the only record of ownership.

## Incident triage decision tree

Use Figure 1 to route the symptom to the correct operational domain before executing any command. Routing by symptom rather than by hypothesis prevents the most common operator error: running state surgery for what is actually a provider authentication failure.

```mermaid
flowchart TD
    START["Incident reported: apply or plan failed"]
    LOCK{"Failure mentions lock, 412, lease, or BlobAlreadyExists?"}
    STATE{"Failure mentions state, lineage, serial, or backend init?"}
    PLAN{"Failure occurs at plan or validate stage?"}
    PROVIDER{"Failure mentions provider, plugin, gRPC, or registry?"}
    CLOUD{"Failure is an HTTP 4xx or 5xx from cloud API?"}
    DRIFT{"Does refresh or plan want to change resources nobody edited?"}
    CI{"Is the failure only in CI, tests, or policy gates?"}
    TOFU{"Are you using OpenTofu, Terragrunt, Stacks, or a local provider build?"}

    START --> LOCK
    LOCK -->|"Yes"| D1["Domain 1: State, locking and backend (TF-TR-01 to 05)"]
    LOCK -->|"No"| STATE
    STATE -->|"Yes"| D1
    STATE -->|"No"| PLAN
    PLAN -->|"Yes"| D2["Domain 2: HCL, graph and planning (TF-TR-06 to 10)"]
    PLAN -->|"No"| PROVIDER
    PROVIDER -->|"Yes"| D3["Domain 3: Provider, plugin and supply chain (TF-TR-11 to 15)"]
    PROVIDER -->|"No"| CLOUD
    CLOUD -->|"Azure 403/409/404"| D4["Domain 4: Azure-specific failures (TF-TR-16 to 20)"]
    CLOUD -->|"AWS or GCP"| D5["Domain 5: AWS and GCP multi-cloud (TF-TR-21 to 25)"]
    CLOUD -->|"No cloud call reached"| DRIFT
    DRIFT -->|"Yes"| D6["Domain 6: Refactoring, import and drift (TF-TR-26 to 30)"]
    DRIFT -->|"No"| CI
    CI -->|"Yes"| D7["Domain 7: Testing, policy and CI/CD (TF-TR-31 to 35)"]
    CI -->|"No"| TOFU
    TOFU -->|"Yes"| D8["Domain 8: OpenTofu, Terragrunt and Stacks (TF-TR-36 to 40)"]
    TOFU -->|"No"| ESCALATE["Capture debug logs and escalate with plan artifact"]
```

*Figure 1: Incident triage decision tree routing symptoms from the initial failure through lock, state, plan, provider, cloud, drift, CI, and ecosystem branches to one of eight operational domains.*

| Symptom signature | Likely entry |
|---|---|
| `Error acquiring the state lock` / `412 Precondition Failed` / `.tflock` exists | [[#TF-TR-01]] or [[#TF-TR-23]] |
| `errored.tfstate` file created after failed apply | [[#TF-TR-02]] |
| `state snapshot was created by Terraform` / serial or lineage mismatch | [[#TF-TR-03]] |
| State JSON corrupt or truncated / wrong resources after manual edit | [[#TF-TR-04]] |
| `Failed to install provider` during backend migration or init | [[#TF-TR-05]] |
| `The "for_each" value depends on resource attributes` | [[#TF-TR-06]] |
| `Cycle: ...` detected in graph | [[#TF-TR-07]] |
| Destroying and recreating many resources after inserting an item in a list | [[#TF-TR-08]] |
| `sensitive value` / `ephemeral` taint leaked into state or logs | [[#TF-TR-09]] |
| `attributes are required` / wrong type coercion / `null` vs empty string | [[#TF-TR-10]] |
| Provider hash mismatch across OS / `checksums previously recorded` | [[#TF-TR-11]] |
| `unexpected EOF` / plugin crashed / `grpc: the client connection is closing` | [[#TF-TR-13]] |
| `azurerm` 3.x to 4.x schema breaking changes | [[#TF-TR-15]] |
| `403 Forbidden` immediately after `role_assignments` create | [[#TF-TR-16]] |
| `VaultAlreadyExists` / soft-deleted vault name collision | [[#TF-TR-17]] |
| Constant drift between `azurerm` and `azapi` resources | [[#TF-TR-18]] |
| Private endpoint created but DNS resolution fails | [[#TF-TR-19]] |
| AKS `node_resource_group` or OIDC issuer errors | [[#TF-TR-20]] |
| `sts:AssumeRoleWithWebIdentity` `InvalidIdentityToken` | [[#TF-TR-21]] |
| `google_project_iam_policy` removed all project roles | [[#TF-TR-24]] |
| `API has not been used in project` / `SERVICE_DISABLED` | [[#TF-TR-25]] |
| `moved` block refuses to move between resource types | [[#TF-TR-26]] |
| `import` produced a plan that destroys the imported resource | [[#TF-TR-27]] |
| Accidentally removed resource from state | [[#TF-TR-28]] |
| `prevent_destroy` blocks decommissioning | [[#TF-TR-30]] |
| `terraform test` mock returns unknown value | [[#TF-TR-31]] |
| OPA/Conftest rejects a valid plan after provider upgrade | [[#TF-TR-32]] |
| Saved plan applied stale code after main branch moved | [[#TF-TR-33]] |
| `429 Too Many Requests` from ARM or AWS during large plan | [[#TF-TR-34]] |
| Secret appears in `TF_LOG=DEBUG` output | [[#TF-TR-35]] |
| OpenTofu state decryption fails after key rotation | [[#TF-TR-36]] |
| `.tofu` file overrides `.tf` unexpectedly | [[#TF-TR-37]] |
| Terragrunt `dependency` fails on clean environment | [[#TF-TR-38]] |
| Stacks deferred changes never resolved | [[#TF-TR-39]] |
| Custom provider shows perpetual diff after every plan | [[#TF-TR-40]] |

*Table 1: Quick symptom-to-runbook index mapping common error phrases to the exact TF-TR entry.*

---

## 1. State, locking and backend failures (TF-TR-01 to TF-TR-05)

### TF-TR-01 — Orphaned `.tflock` object after a crashed run

**Symptom / Exact Error:** `Error acquiring the state lock` followed by `Error message: ConditionalCheckFailedException` on DynamoDB or `412 Precondition Failed` on S3, or `BlobAlreadyExists` on Azure Blob when the `.tflock` object persists after a CI runner was killed mid-apply.

```text
Error: Error acquiring the state lock
Error message: operation error S3: PutObject, https response error StatusCode: 412,
  RequestID: ..., api error PreconditionFailed: At least one of the pre-conditions you specified did not hold
Lock Info:
  ID:        9d3c4a2e-...
  Path:      env/prod/terraform.tfstate
  Operation: OperationTypeApply
  Who:       ci-runner-17
  Version:   1.10.4
```

**Root Cause:** Terraform writes a lock object with an ownership ID and a conditional create (`If-None-Match: *` for S3, lease acquisition for Azure, put-if-absent for DynamoDB). An abrupt process kill, OOM, or spot-instance reclamation bypasses normal deferred unlock, leaving the object behind. The lock is a lease with a wall-clock owner, not a self-expiring mutex [Gray & Cheriton, 1989].

**Safe Diagnostic Command:** Confirm the owner is dead before releasing the lock. Do not force-unlock while another pipeline is running.

```bash
terraform force-unlock -help >/dev/null   # confirms subcommand availability only
terraform state pull >/tmp/state-now.tfstate 2>/dev/null || echo "state not pullable yet"
aws s3api head-object --bucket "$BUCKET" --key "env/prod/terraform.tfstate.tflock" \
  --query 'LastModified' --output text
```

**Remediation:** If and only if no active CI job owns the lock ID, remove the object directly (`aws s3api delete-object --bucket "$BUCKET" --key "env/prod/terraform.tfstate.tflock"`) or run `terraform force-unlock -force <LOCK_ID>`. Verify the state serial is unchanged before retrying the apply. For Azure, delete the blob lease via `az storage blob lease break --account-name "$SA" --container-name tfstate --blob-name "env/prod/terraform.tfstate"`.

**Prevention:** Configure CI job cancellation to send `SIGTERM` with a grace period so Terraform's deferred unlock runs; set max job time below the cloud default lease timeout; alert on `.tflock` objects older than 30 minutes.

### TF-TR-02 — `errored.tfstate` created after a partial apply

**Symptom / Exact Error:** An apply fails mid-run and leaves a second local file `errored.tfstate` next to the prior state, or the remote backend has recorded partial changes while the terminal prints `Error: ...` after several resources already succeeded.

**Root Cause:** When a provider returns an error after some resources were created, Terraform persists the successfully applied resources to prevent orphaned infrastructure, writing the backup copy to `errored.tfstate`. Operators who delete this file lose the mapping to created resources; operators who apply it blindly may revert valid changes made by the partially successful run.

**Safe Diagnostic Command:** Compare the partial and pre-run state inventories without writing either.

```bash
jq -r '.resources[] | "\(.type).\(.name) serial=\(.instances[0].attributes.id // "n/a")"' errored.tfstate | sort > /tmp/errored.txt
jq -r '.resources[] | "\(.type).\(.name) serial=\(.instances[0].attributes.id // "n/a")"' terraform.tfstate | sort > /tmp/prior.txt
diff -u /tmp/prior.txt /tmp/errored.txt
```

**Remediation:** Archive both files. Run `terraform refresh-only` (or `terraform plan -refresh-only`) to reconcile, inspect the diff for resources present in `errored.tfstate` but absent from the remote state, and apply to converge. If the remote state was already updated, promote `errored.tfstate` only after reviewing every diff line; never `state push` without a serial bump check.

**Prevention:** Keep `-lock-timeout` in CI, use small blast-radius root modules, and have every apply pipeline upload `errored.tfstate` as an artifact automatically on failure.

### TF-TR-03 — State serial and lineage mismatch after backend change or rollback

**Symptom / Exact Error:** `Error: Failed to save state` / `state snapshot was created by Terraform vX, which is newer than current` or during plan `Error: state snapshot was created ... lineage "abc", expected "def"` after restoring a backup or switching backend keys.

**Root Cause:** Every state document carries a monotonically increasing `serial` and an immutable `lineage` UUID. Restoring an older backup decreases the serial, and copying state between environments or workspaces changes the lineage. The backend rejects a write whose serial is lower than its stored serial to prevent silent overwrites.

**Safe Diagnostic Command:** Read both lineage and serial from the pulled state and the remote metadata.

```bash
terraform state pull | jq '{serial, lineage, terraform_version}'
aws s3api head-object --bucket "$BUCKET" --key "env/prod/terraform.tfstate" \
  --query 'Metadata' --output json
```

**Remediation:** Never edit the serial or lineage fields by hand. Roll forward by reapplying the configuration that produced the newer serial, or use `terraform state push -force` only as a documented break-glass with a pre-push copy and an incident note. For lineage mismatches caused by copying state across workspaces, start from the destination workspace's existing state and `terraform import` the resources rather than transplanting the document.

**Prevention:** Treat state backups as versioned immutable artifacts; tag backups with lineage and serial; forbid state copy between environments in CI policy and require a change approval for `state push`.

### TF-TR-04 — State drift or corruption from manual edits

**Symptom / Exact Error:** Plan output proposes replacing healthy production resources, `terraform state show` reports attributes that do not match the cloud, or `terraform validate` fails with `Error: Invalid JSON` / `unexpected EOF` after a manual `state pull` edit.

**Root Cause:** Hand-editing JSON state or using `terraform state rm`/`mv` without a corresponding `moved` block breaks the map between addresses and real resource IDs. Corruption may also come from an interrupted storage write, though cloud object stores and blob leases make that rare; far more often it is a merge conflict between two humans editing a local state file.

**Safe Diagnostic Command:** Validate the JSON, list resources that have no matching configuration, and inspect the refresh result without writing.

```bash
terraform state pull > /tmp/state-corrupt-backup.tfstate
jq empty /tmp/state-corrupt-backup.tfstate && echo "JSON valid"
terraform validate
terraform plan -refresh-only -detailed-exitcode; echo "exit: ${?}"
```

**Remediation:** If JSON is valid but resources drifted, run `terraform plan -refresh-only`, review, and accept with `terraform apply -refresh-only`. If JSON is corrupt, restore the last known-good object version (`aws s3api get-object --version-id ...` or Azure blob version restore) and replay the apply from the configuration. If a resource was wrongly removed from state but still exists in the cloud, recover with `terraform import` using its real ID.

**Prevention:** Remove the ability to edit state manually by restricting bucket and vault permissions to the Terraform service principal; enable versioning on state storage; never share local state files.

### TF-TR-05 — Backend migration failure during `terraform init -migrate-state`

**Symptom / Exact Error:** `Error: Failed to read state` or `Error: Backend initialization required, please run "terraform init"` after editing the `backend` block; or `terraform init -migrate-state` aborts with `Failed to migrate state: state contains resources not supported` when the new backend is unreachable.

**Root Cause:** The backend configuration changed (bucket, key, region, or encryption block) but the local `.terraform/terraform.tfstate` still records the old backend metadata. Running `init` without `-reconfigure` or `-migrate-state` prompts interactively, which fails in CI; or the new credentials lack permission so migration cannot read the old or write the new location.

**Safe Diagnostic Command:** Inspect the backend metadata file and verify credentials against the target backend separately before migrating.

```bash
cat .terraform/terraform.tfstate | jq '.backend'
terraform init -backend-config=/dev/null -reconfigure -input=false -no-color 2>&1 | head -40
```

**Remediation:** Take a state backup first, then run `terraform init -migrate-state -input=false`. If migration fails midway, revert the `backend` block to the old configuration, re-run `terraform init -reconfigure` to point metadata back at the old backend, confirm state access, fix the target bucket/IAM, and retry. Clear `.terraform/terraform.tfstate` only when you have verified the remote state is intact.

**Prevention:** Test backend changes in a non-production stack first; grant the CI principal write permissions on the new bucket before merging; never combine a backend change with resource changes in the same pull request.

---

## 2. HCL, graph and planning failures (TF-TR-06 to TF-TR-10)

### TF-TR-06 — `for_each` value depends on unknown resource attributes at plan

**Symptom / Exact Error:** `Error: Invalid for_each argument` with `The "for_each" set includes values derived from resource attributes that cannot be determined until apply, and so Terraform cannot determine the full set of keys that will be expanded` — typically when feeding a resource output into `for_each` of another module.

```text
Error: Invalid for_each argument
  on main.tf line 22, in resource "aws_iam_role_policy_attachment" "this":
  22:   for_each = toset(module.accounts[*].id)
The "for_each" set includes values derived from resource attributes that cannot be
determined until apply.
```

**Root Cause:** Terraform must know every instance key at plan time to build a stable address map. Resource attributes are unknown until the apply phase, so a `for_each` keyed on them cannot be planned.

**Safe Diagnostic Command:** Locate which attribute is unknown by inspecting the plan JSON.

```bash
terraform plan -out=tfplan.bin
terraform show -json tfplan.bin | jq -r '.resource_changes[] | select(.change.after_unknown != null) | .address' | head
```

**Remediation:** Key the `for_each` on a static input (`var.accounts`, a `locals` map, or `keys(var.names)`), and pass dynamic attributes as `input` or `value` fields. If a computed key is genuinely required, split the configuration into two applies: one that creates the parent, then a root or module invocation consuming outputs.

**Prevention:** Enforce a review rule that `for_each` keys must come from variables or locals; use `check` blocks to surface unknown-key risk early.

### TF-TR-07 — Cyclic dependency in the resource graph

**Symptom / Exact Error:** `Error: Cycle: ...` listing the resources in a circle, for example `module.network.aws_vpc.main, module.security.aws_security_group.app, module.network.aws_route_table.private`.

**Root Cause:** Bidirectional references between resources or modules, frequently introduced by a security group referencing a subnet that belongs to a VPC whose route table references the security group. Terraform's DAG requires an acyclic topological ordering [Kahn, 1962].

**Safe Diagnostic Command:** Visualize the dependency cycle with Graphviz after generating the graph.

```bash
terraform graph -type=plan > /tmp/graph.dot
grep -n "Cycle" /tmp/build.log | head
grep -E "->" /tmp/graph.dot | wc -l
terraform validate 2>&1 | sed -n '/Cycle/,+12p'
```

**Remediation:** Break the edge by removing the non-essential reference. Common fixes: use `aws_vpc_security_group_ingress_rule` with `security_group_id` only and pass CIDR strings instead of referencing the sibling SG; move shared outputs into a `data` source or a `locals` block; split tightly coupled resources into separate root modules or use a `depends_on` only in one direction.

**Prevention:** Keep module interfaces one-directional: foundation (network) feeds workload (compute) and never imports compute references back. Run `terraform validate` on every pull request so cycles fail before merge.

### TF-TR-08 — `count` re-indexing destroys cascading resources

**Symptom / Exact Error:** Plan proposes destroying and recreating many resources when a single element was inserted at the start of a list variable; addresses shift from `[0]` to `[1]` across all downstream resources.

**Root Cause:** `count` addresses instances by ordinal position, so inserting or removing an item changes every subsequent index. Resources keyed by index are then planned as delete-plus-create even though the logical item is unchanged. This is a classic IaC defect pattern documented in the Gang of Eight taxonomy [Rahman et al., 2020].

**Safe Diagnostic Command:** Check the plan summary for replacement counts caused by index shifts.

```bash
terraform plan -out=tfplan.bin
terraform show -json tfplan.bin | jq -r '
  [.resource_changes[] | select(.change.actions == ["delete","create"]) | .address] | length'
terraform state list | grep '\[0\]' | head
```

**Remediation:** Migrate stable collections from `count` to `for_each` keyed by a business identifier, and add `moved` blocks to map old indices to new keys so Terraform updates the state address in place instead of destroying. For an emergency, use `terraform state mv 'resource.old[1]' 'resource.new["east"]'` after backing up state.

**Prevention:** Reserve `count` for homogeneous resources whose position has no semantic meaning (for example, "exactly one"); default to `for_each` with `toset` or map keys for everything addressable.

### TF-TR-09 — Sensitive or ephemeral taint leaking into state or logs

**Symptom / Exact Error:** `Error: Invalid reference from ephemeral value` or `Ephemeral values cannot be referenced by a non-ephemeral resource`, or a `sensitive` output accidentally written by a wrapper script into CI logs as `(sensitive value)` bypassed by `-json` plan output.

**Root Cause:** Ephemeral values may only be consumed by ephemeral resources, write-only arguments, provider configuration, or outputs marked `ephemeral = true`; referencing one inside a managed resource attribute is rejected. Sensitive values are redacted in human output but appear in `terraform show -json` plan files unless the consumer redacts them.

**Safe Diagnostic Command:** Scan the plan JSON and state for sensitive markers before uploading artifacts.

```bash
terraform show -json tfplan.bin > /tmp/plan.json
jq '[.resource_changes[].change.after_sensitive | .. | booleans] | any' /tmp/plan.json
grep -c "sensitive" /tmp/plan.json
terraform state pull | grep -i '"password"' | head -3
```

**Remediation:** Move the value into an `ephemeral` resource or `*_wo` argument (with `*_wo_version`), mark outputs `sensitive = true`, and configure CI to never publish `plan.json` artifacts that contain sensitive data. If a secret already reached a plaintext state attribute, rotate it and migrate to a write-only field.

**Prevention:** Add a CI policy that rejects managed resource attributes named `password`, `secret`, `token`, or `key` unless paired with a write-only variant; trash plan artifacts after apply.

### TF-TR-10 — Type coercion and `null` attribute traps

**Symptom / Exact Error:** `Error: Invalid value for variable` on `number` expected and `string` given; or plan shows `null` where the cloud API requires an empty string/list, producing provider errors like `expected "" but got null` or perpetual diff between `null` and `[]`.

**Root Cause:** HCL performs implicit conversion between compatible primitive types but not between `null` and concrete zero values. Optional attributes without `default` remain `null`; provider schemas sometimes treat `null` differently from an empty list or map.

**Safe Diagnostic Command:** Evaluate the expression with a console session and inspect the variable type.

```bash
terraform console <<'EOF'
var.environment
type(var.environment)
coalesce(var.environment, "dev")
EOF
terraform plan -out=tfplan.bin && terraform show -json tfplan.bin | jq '.variables'
```

**Remediation:** Declare explicit types, set `default = "dev"` or `nullable = false` on optional variables (Terraform 1.1+), and normalize collections with `coalesce(var.list, [])` or `try(var.map, {})`. Use `toset()` when comparing unordered collections to avoid ordering diffs.

**Prevention:** Turn on `terraform validate` plus a `tflint` type check in pre-commit; avoid `any` variable types except at module boundaries where a documented conversion is required.

---

## 3. Provider, plugin and supply-chain failures (TF-TR-11 to TF-TR-15)

### TF-TR-11 — `.terraform.lock.hcl` cross-platform hash mismatch

**Symptom / Exact Error:** `Error: Failed to install provider` followed by `the current package for registry.terraform.io/hashicorp/azurerm 4.x is not compatible with the checksums previously recorded in the dependency lock file` when a Linux CI runner uses a lock file generated on macOS or Windows.

```text
Error: Failed to install provider
  Error while installing hashicorp/azurerm v4.10.0: the current package for
  registry.terraform.io/hashicorp/azurerm 4.10.0 doesn't match any of the checksums
  previously recorded in .terraform.lock.hcl
```

**Root Cause:** The lock file records checksums for the platforms present at `terraform providers lock` time. `terraform init` on Linux (the typical CI image) generated hashes only for `linux_amd64`; a macOS developer run then needs `darwin_arm64`, which is absent, and Terraform refuses to add a new hash silently when a lock file is present.

**Safe Diagnostic Command:** Inspect the platforms recorded in the lock file without modifying it.

```bash
grep -A8 'provider "registry.terraform.io/hashicorp/azurerm"' .terraform.lock.hcl
terraform providers lock -help >/dev/null
```

**Remediation:** Regenerate the lock file with every platform your team and CI use: `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=windows_amd64`. Commit the result. For an emergency on a trusted runner, `terraform init -upgrade` will update the lock file after review.

**Prevention:** Always generate lock files through `terraform providers lock` with the full platform matrix, and never commit a lock file produced by a single developer machine without running the platform command.

### TF-TR-12 — `TF_PLUGIN_CACHE_DIR` parallel CI corruption

**Symptom / Exact Error:** Intermittent `Error: Failed to install provider` with `file already exists` or `unexpected EOF` while reading a plugin zip, occurring only on parallel matrix jobs sharing a cache directory, or `plugin cache directory ... is not writable`.

**Root Cause:** Terraform's plugin cache assumes exclusive access while extracting provider binaries. Multiple `terraform init` processes sharing one cache directory race on the same extraction path, leaving partial directories or truncated binaries that fail checksum verification on later jobs.

**Safe Diagnostic Command:** Detect concurrent writers and verify cached binary checksums.

```bash
ls -la "$TF_PLUGIN_CACHE_DIR" | head
find "$TF_PLUGIN_CACHE_DIR" -name '*.tmp' -o -name '*.partial' | head
ps aux | grep -c '[t]erraform init'
```

**Remediation:** Remove the corrupt cached provider directory for the affected version and rerun `init` serially. Disable the shared plugin cache on parallel runners, or wrap `init` in `flock` so only one process populates the cache while others wait, then run plans concurrently.

**Prevention:** In CI, give each job an isolated cache or pre-populate the cache once in a setup step before matrix fan-out. Never place the cache on a network filesystem without file locking.

### TF-TR-13 — Air-gapped provider mirror returns 404

**Symptom / Exact Error:** `Error: Failed to query available provider packages` / `Could not retrieve the list of available versions for provider hashicorp/aws: could not connect to registry.terraform.io` in an air-gapped environment, or a local mirror returns `404 Not Found` for `index.json`.

**Root Cause:** The `provider_installation` `filesystem_mirror` path must contain the exact layout `registry.terraform.io/<namespace>/<provider>/<version>/<platform>/` including `terraform-provider-<name>_v<version>` and a valid `index.json`. Mirroring only the binary without the directory structure, or missing `linux_amd64` for the runner, yields 404.

**Safe Diagnostic Command:** Validate the mirror layout and test resolution offline.

```bash
find /opt/terraform-mirror -maxdepth 6 -type f | head -20
TF_CLI_CONFIG_FILE=/etc/terraform/mirror.tfrc terraform init -backend=false -input=false 2>&1 | tail -20
cat /etc/terraform/mirror.tfrc
```

**Remediation:** Rebuild the mirror with `terraform providers mirror /opt/terraform-mirror` from a connected host for the exact `required_providers` versions and platforms, copy the whole tree, and point `provider_installation { filesystem_mirror { path = "/opt/terraform-mirror" include = ["registry.terraform.io/*/*"] } direct { exclude = ["registry.terraform.io/*/*"] } }`. Re-run `init -upgrade` to refresh the lock hashes if needed.

**Prevention:** Automate mirror refresh in the same pipeline that publishes the provider version pin; test air-gapped `init` in a nightly canary before production changes.

### TF-TR-14 — Provider gRPC crash or `unexpected EOF`

**Symptom / Exact Error:** `Error: Plugin did not respond` / `The plugin encountered an error, and failed to respond to the plugin.(*GRPCProvider).ApplyResourceChange call` with `unexpected EOF` or a panic stack trace, often during large plans or destroys.

**Root Cause:** The provider process (or the Terraform CLI process) exceeded memory limits, hit a nil-pointer bug in the provider, or lost its standard input stream because the parent shell closed; less commonly, a proxy silently terminated the long-lived gRPC connection. `TF_REATTACH_PROVIDERS` misconfiguration during debugging can also leave a stale socket.

**Safe Diagnostic Command:** Capture the plugin log and crash directory, which Terraform writes automatically.

```bash
ls -lt crash.log* 2>/dev/null | head -3
TF_LOG=TRACE TF_LOG_PATH=/tmp/provider-trace.log terraform plan -no-color 2>&1 | tail -30
ulimit -a | grep -E 'memory|open files'
```

**Remediation:** Pin or upgrade the provider to a patch release that fixes the panic; reduce parallelism with `terraform plan -parallelism=5` for very large graphs; increase memory limits on the runner; delete stale `~/.terraform.d/` socket files if using `-debug`. Inspect `crash.log` for the Go panic line and file an upstream issue with the stack trace.

**Prevention:** Pin provider versions exactly in `required_providers`; run a nightly `plan` against non-production to catch provider regressions early; monitor runner memory during applies.

### TF-TR-15 — `azurerm` 3.x to 4.x breaking schema upgrade

**Symptom / Exact Error:** After bumping `azurerm` from `3.x` to `4.x`, `terraform validate` fails with `Unsupported argument: An argument named "resource_provider_registrations"` or plan fails with `Error: Missing required argument: "features" block` or deprecated resource attributes removed.

```text
Error: Unsupported argument
  on providers.tf line 9, in provider "azurerm":
  9:   skip_provider_registration = true
An argument named "skip_provider_registration" is not expected here.
```

**Root Cause:** `azurerm` 4.0 removed several provider-level flags (`skip_provider_registration`, `subscription_id` in some contexts, `partner_id`), changed default `resource_provider_registrations` behavior, removed deprecated resource arguments, and renamed Azure AD references to Entra ID. Configurations written for 3.x no longer type-check.

**Safe Diagnostic Command:** Target the provider version in a scratch copy and run validation with upgrade notes.

```bash
cp -r . /tmp/azurerm-upgrade-check && cd /tmp/azurerm-upgrade-check
terraform init -upgrade -backend=false -input=false
terraform validate 2>&1 | grep -E "Unsupported argument|Deprecated|Error:" | head -30
```

**Remediation:** Follow the provider's upgrade guide: move to `resource_provider_registrations = "core"` (or `"none"` when registration is managed externally), ensure every `provider "azurerm"` has an empty `features {}` block, replace removed attributes with their 4.x equivalents, and run `terraform plan` in a non-production environment. Apply only after confirming the plan shows no unintended destroys.

**Prevention:** Pin minor versions (`~> 3.117` then `~> 4.0`), read the upgrade guide before bumping major versions, and use `terraform providers lock` to keep the version consistent across CI.

---

## 4. Azure-specific production failures (TF-TR-16 to TF-TR-20)

### TF-TR-16 — Entra RBAC propagation race returns 403

**Symptom / Exact Error:** Immediately after `azurerm_role_assignment` creation, the next resource apply fails with `403 Forbidden` / `Authorization_RequestDenied` because the newly assigned principal cannot yet access the Key Vault, Storage Account, or subscription scope.

**Root Cause:** Entra role assignments are eventually consistent; the token cache can also hold a pre-assignment token for several minutes. Terraform considers the role assignment created as soon as ARM accepts it, but the authorization store has not propagated to the data-plane endpoint.

**Safe Diagnostic Command:** Check the current role assignments and whether the principal ID matches the identity Terraform used.

```bash
az role assignment list --scope "$RESOURCE_ID" --assignee "$PRINCIPAL_ID" -o table
az ad signed-in-user show --query id -o tsv
terraform state show azurerm_role_assignment.example | grep -E 'principal_id|scope'
```

**Remediation:** Add an explicit retry or delay resource between the role assignment and dependent resource, for example a `time_sleep` with `create_duration = "60s"` and `depends_on = [azurerm_role_assignment.example]`. Alternatively use a `check` + retry in the pipeline, or grant access at a parent scope (resource group or subscription) which typically propagates faster. Verify principal IDs are object IDs (not application IDs) for user-assigned managed identities.

**Prevention:** Place RBAC assignments in a separate foundational layer applied before workload layers, or use `time_sleep` consistently; avoid sharing one identity across parallel applies that race to grant it new permissions.

### TF-TR-17 — Key Vault soft-delete name collision

**Symptom / Exact Error:** `Error: checking for presence of existing Key Vault (Subscription: "...") (Name: "kv-prod"): ... StatusCode=403 ...` or `VaultAlreadyExists` / `Operation returned an invalid status 'Conflict'` when creating a Key Vault with a name used in the last 90 days.

**Root Cause:** Key Vault names are globally unique and remain reserved while the vault sits in the soft-deleted state (default retention 90 days). Even with `purge_protection_enabled = false`, deleting the resource leaves a recoverable object that blocks reuse until purged.

**Safe Diagnostic Command:** List soft-deleted vaults and inspect purge protection state without purging.

```bash
az keyvault list-deleted --query "[].{name:name,location:properties.location,purge:properties.purgeProtectionEnabled}" -o table
az keyvault show-deleted --name "kv-prod" --query 'properties.deletionDate' -o tsv 2>/dev/null || true
terraform state show azurerm_key_vault.prod | grep -E 'name|purge_protection'
```

**Remediation:** If purge protection is disabled, purge the soft-deleted vault (`az keyvault purge --name kv-prod --location westeurope`) and re-apply. If purge protection is enabled, recovery is impossible until retention expires; choose a new globally unique name or restore the vault (`az keyvault recover --name kv-prod --location westeurope`) and import it with `terraform import azurerm_key_vault.prod <resource-id>`.

**Prevention:** Generate names with a short random suffix; for disposable environments set `purge_protection_enabled = false` and `soft_delete_retention_days = 7`; never reuse a vault name across environments without checking `list-deleted`.

### TF-TR-18 — Dual-writer drift loop between `azurerm` and `azapi`

**Symptom / Exact Error:** After every apply, a subsequent `terraform plan` still shows changes to the same resource property — typically an `azurerm` resource and an `azapi_resource` or `azapi_update_resource` both managing the same Azure resource or property.

**Root Cause:** Two providers manage the same resource or overlapping properties: `azurerm` reads and writes the full resource model, while `azapi_update_resource` patches a subset. Each writer reverts the other's representation, producing a perpetual drift loop. This is the Terraform equivalent of two controllers reconciling the same object.

**Safe Diagnostic Command:** Identify duplicate writers by Azure resource ID across state.

```bash
terraform state list | grep -E 'azapi_|azurerm_'
terraform show -json | jq -r '.values.root_module.resources 
  | group_by(.values.id) 
  | map(select(length > 1)) 
  | map({id: .[0].values.id, addresses: [.[].address]})'
```

**Remediation:** Choose one owner per resource or per property. Either move the property fully into `azurerm` and remove the `azapi_update_resource`, or manage the whole resource with `azapi_resource` and stop using the `azurerm` resource. Where both must coexist, use `lifecycle { ignore_changes = [...] }` on the read-only overlap only after documenting ownership.

**Prevention:** Establish a provider ownership rule per resource type in the platform standards; do not let a module mix `azurerm` and `azapi` on the same target unless the properties are strictly disjoint and tested with a post-apply `plan -detailed-exitcode`.

### TF-TR-19 — Private Endpoint created but DNS resolution fails

**Symptom / Exact Error:** The private endpoint apply succeeds, yet clients resolve the storage or Key Vault hostname to a public IP or time out; `nslookup` returns the public CNAME and Terraform shows no drift.

**Root Cause:** A private endpoint attaches a NIC and private IP in a subnet, but name resolution depends on a private DNS zone (`privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net`) linked to the client VNet with an A record pointing at the private IP. Terraform often creates the endpoint without the zone, the virtual network link, or the DNS zone group registration.

**Safe Diagnostic Command:** Verify private DNS linkage and the registered A record without changing resources.

```bash
az network private-endpoint show --name "$PE_NAME" --resource-group "$RG" \
  --query 'customDnsConfigs[].fqdn' -o table
az network private-dns link vnet list --zone-name "privatelink.blob.core.windows.net" \
  --resource-group "$DNS_RG" -o table
az network private-dns record-set a list --zone-name "privatelink.blob.core.windows.net" \
  --resource-group "$DNS_RG" -o table
```

**Remediation:** Create or link the appropriate `azurerm_private_dns_zone` to the client VNet, then add `azurerm_private_dns_zone_group` with `private_dns_zone_ids` on the private endpoint so ARM writes the A record. Confirm `nslookup <account>.blob.core.windows.net` returns the private IP from a host inside the VNet.

**Prevention:** Use a shared private DNS zone module that creates zone, VNet link, and zone group together; add a post-apply connectivity check that resolves every private endpoint FQDN.

### TF-TR-20 — AKS `node_resource_group` and OIDC issuer errors

**Symptom / Exact Error:** `Error: retrieving OIDC Issuer URL: ... 404` or `node_resource_group cannot be changed` after an AKS configuration edit, or `Error: updating Managed Cluster ... unmanaged node resource group` when the node RG already exists.

**Root Cause:** `node_resource_group` is immutable once the cluster exists; changing it forces replacement or is rejected. OIDC federation requires `oidc_issuer_enabled = true` on the cluster before Workload Identity resources read the issuer URL, and the node resource group must not pre-exist with conflicting resources.

**Safe Diagnostic Command:** Inspect the cluster's OIDC settings and whether the node resource group is managed by the cluster.

```bash
az aks show --name "$CLUSTER" --resource-group "$RG" \
  --query '{oidc:oidcIssuerProfile, nodeRg:nodeResourceGroup, identity:identity}' -o json
az resource show --resource-group "$NODE_RG" --name "$NODE_RG" --namespace Microsoft.Resources --resource-type resourceGroups --query tags -o json
```

**Remediation:** Enable OIDC on the cluster first (`oidc_issuer_enabled = true`, `workload_identity_enabled = true`), apply, then create federated identity credentials using the output issuer URL. For a node RG change, use a `moved` block only if the resource type remains the same; otherwise create a new cluster and migrate workloads. Remove any pre-created node RG with conflicting resources before cluster creation.

**Prevention:** Treat AKS cluster core properties as immutable in module design; split cluster provisioning from workload identity federation into sequential applies; pin `azurerm` versions in the AKS module.

---

## 5. AWS and GCP multi-cloud failures (TF-TR-21 to TF-TR-25)

### TF-TR-21 — AWS `sts:AssumeRoleWithWebIdentity` OIDC audience or subject mismatch

**Symptom / Exact Error:** `Error: ... WebIdentityErr: failed to retrieve credentials ... InvalidIdentityToken: Incorrect token audience` or `Not authorized to perform sts:AssumeRoleWithWebIdentity` when GitHub Actions or another OIDC provider assumes a role.

**Root Cause:** The IAM role trust policy `Condition` must match both the token `aud` (for GitHub Actions, `sts.amazonaws.com`) and the `sub` claim pattern tightly (for example `repo:org/repo:ref:refs/heads/main`). A mismatch in repository name, branch, environment claim, or provider ID yields `InvalidIdentityToken` or access denied.

**Safe Diagnostic Command:** Decode the OIDC token claims locally in CI and compare with the trust policy.

```bash
# In the CI step before terraform init, with the token written to /tmp/oidc.jwt
cut -d. -f2 /tmp/oidc.jwt | base64 -d 2>/dev/null | jq '{sub, aud, iss}'
aws iam get-role --role-name "$ROLE_NAME" \
  --query 'Role.AssumeRolePolicyDocument.Statement[].Condition' --output json
```

**Remediation:** Update the trust policy `StringEquals` for `token.actions.githubusercontent.com:aud` to `sts.amazonaws.com` and `StringLike` for `sub` to the exact repository/branch or environment pattern. Ensure the workflow `permissions` block grants `id-token: write`. Confirm the OIDC provider thumbprint/audience matches the token issuer.

**Prevention:** Generate trust policies from a module that accepts explicit `repo`, `branch`, and `environment` inputs; add a CI preflight step that prints token claims on authentication failure.

### TF-TR-22 — S3 `use_lockfile` returns `412 Precondition Failed`

**Symptom / Exact Error:** `Error message: operation error S3: PutObject, https response error StatusCode: 412, api error PreconditionFailed` during `terraform plan` or `apply` with an S3 backend configured with `use_lockfile = true`.

**Root Cause:** Terraform 1.10's S3 native locking performs a conditional `PutObject` with `If-None-Match: *` on `<key>.tflock`. A 412 means the lock object already exists, either from a concurrent run or an orphaned lock after a crash. Unlike DynamoDB, the lock is a plain S3 object with no TTL.

**Safe Diagnostic Command:** Inspect the lock object's age and content before deciding whether to release it.

```bash
aws s3api get-object --bucket "$BUCKET" --key "env/prod/terraform.tfstate.tflock" /tmp/lock.json
cat /tmp/lock.json | jq '{ID, Who, Operation, Created, Version}'
aws s3api list-object-versions --bucket "$BUCKET" --prefix "env/prod/terraform.tfstate.tflock" \
  --query 'Versions[].[VersionId,LastModified,IsLatest]' -o table
```

**Remediation:** If the owner is no longer active, delete the lock object (`aws s3api delete-object --bucket "$BUCKET" --key "env/prod/terraform.tfstate.tflock"`) or run `terraform force-unlock -force <ID>`. Ensure the bucket has `PutObject`, `GetObject`, and `DeleteObject` permissions for the lock key; missing `s3:PutObject` returns 403 rather than 412.

**Prevention:** Ensure CI cancels gracefully and cleans locks; avoid two pipelines targeting the same key without concurrency groups in the CI system; enable S3 versioning so lock deletions leave an audit trail.

### TF-TR-23 — AWS Security Group inline versus standalone rule conflict

**Symptom / Exact Error:** Rules added through `aws_security_group_rule` or `aws_vpc_security_group_ingress_rule` disappear on the next apply, or plan repeatedly shows the inline `ingress` list shrinking to match only the inline block.

**Root Cause:** An `aws_security_group` with inline `ingress`/`egress` blocks is authoritative: each apply revokes every rule not declared inline. Standalone rule resources are additive. Mixing both against one group makes them fight, producing a constant drift loop and potential production access outages.

**Safe Diagnostic Command:** List all rules attached to the group and compare with Terraform state resources.

```bash
aws ec2 describe-security-group-rules --filters "Name=group-id,Values=$SG_ID" \
  --query 'SecurityGroupRules[].{proto:IpProtocol,port:FromPort,cidr:CidrIpv4}' -o table
terraform state list | grep -E "security_group.*rule|aws_security_group\."
```

**Remediation:** Remove all inline `ingress` and `egress` blocks from the `aws_security_group` resource and recreate those rules as `aws_vpc_security_group_ingress_rule` / `aws_vpc_security_group_egress_rule` resources. Apply once and confirm subsequent plans report no changes. Do not perform this migration during an incident window for critical groups.

**Prevention:** Standardize on standalone rule resources in module templates; add a `tflint` or OPA rule rejecting `aws_security_group` blocks containing inline `ingress`/`egress`.

### TF-TR-24 — `google_project_iam_policy` authoritative lockout

**Symptom / Exact Error:** Applying a configuration containing `google_project_iam_policy` removes all existing project IAM bindings not declared in HCL, locking out operators and CI with `Permission denied` on the next API call.

**Root Cause:** `google_project_iam_policy` is authoritative and replaces the entire policy, unlike `google_project_iam_member` and `google_project_iam_binding` which are additive or role-scoped. If the configuration only lists a service account binding, every other binding vanishes.

**Safe Diagnostic Command:** Read the current policy and check for an authoritative policy resource in state.

```bash
terraform state list | grep -E 'google_project_iam_(policy|binding|member)'
gcloud projects get-iam-policy "$PROJECT_ID" --format=json > /tmp/iam-before.json
jq '.bindings | length' /tmp/iam-before.json
```

**Remediation:** Restore the lost bindings from the pre-change policy or from audit logs immediately (`gcloud projects add-iam-policy-binding` or `gcloud projects set-iam-policy /tmp/iam-before.json` with care). Replace `google_project_iam_policy` with `google_project_iam_member` resources per role/member pair and remove the policy resource from state after confirming the replacement.

**Prevention:** Forbid authoritative IAM resources in module standards; require a `plan` review specifically checking for `google_project_iam_policy` or `aws_iam_policy`-style replacements; keep a break-glass admin outside Terraform-managed bindings.

### TF-TR-25 — GCP API not enabled or `disable_on_destroy` outage

**Symptom / Exact Error:** `Error 403: ... API has not been used in project ... before or it is disabled. Enable it by visiting https://console.developers.google.com/apis/api/<api>/overview?project=...` or after a destroy, dependent resources fail because an API was disabled by Terraform.

**Root Cause:** GCP services must be enabled per project via `google_project_service`. If the resource sets `disable_on_destroy = true` (the default in older configurations), destroying a bootstrap stack turns off APIs that unrelated workloads still depend on, causing widespread 403 errors.

**Safe Diagnostic Command:** List enabled services and find which Terraform resources own them.

```bash
gcloud services list --enabled --project "$PROJECT_ID" | head -20
terraform state list | grep google_project_service
gcloud services list --available --project "$PROJECT_ID" --filter="config.name:compute.googleapis.com"
```

**Remediation:** For a missing API, add `google_project_service` with the required API and re-apply; for an outage caused by disable, re-enable it immediately with `gcloud services enable <api>.googleapis.com --project "$PROJECT_ID"`. Set `disable_on_destroy = false` on all shared service enablement resources.

**Prevention:** Centralize API enablement in a foundation project layer; always set `disable_on_destroy = false` for APIs consumed outside the stack; use `depends_on` from dependent resources to the service enablement.

---

## 6. Refactoring, import and drift incidents (TF-TR-26 to TF-TR-30)

### TF-TR-26 — `moved` block across incompatible resource types

**Symptom / Exact Error:** `Error: Unsuitable value for move destination` or plan fails with `Error: Resource instance ... was moved to a different type, which is not supported` when a `moved` block maps an address to a different resource type or provider.

**Root Cause:** `moved` only renames or re-keys an address within the same resource type (and same provider configuration). It cannot translate schema attributes between different resource types, so Terraform refuses and requires a manual state change or a new resource plus destroy.

**Safe Diagnostic Command:** Preview the move with `-refresh=false` in a scratch state copy and check the plan address mapping.

```bash
cp terraform.tfstate /tmp/state-before.tfstate
terraform state list | grep -E "old_name|old_type"
terraform plan -refresh=false -no-color 2>&1 | grep -E "has moved to|Error" | head
```

**Remediation:** If the type is unchanged, correct the `moved` block (`from = old.type.name`, `to = new.type.name`). If the type changes, do not use `moved`; instead create the new resource type, import the existing object into it, remove the old resource from state with `terraform state rm`, and verify with plan. For same-object type rewrites (for example `azurerm` to `azapi`), plan a controlled cutover.

**Prevention:** Keep module refactors type-preserving; test `moved` blocks in a sandbox state restored from a backup before running in production.

### TF-TR-27 — `import` produces a plan that destroys the imported resource

**Symptom / Exact Error:** After `terraform import`, the very next `terraform plan` proposes to replace or destroy the imported resource because HCL attributes differ from the existing cloud object.

**Root Cause:** Import only maps the real object ID into state; it does not generate configuration matching the object. Any declared attribute that differs (or any `Optional + Computed` attribute left null) causes a replacement, and `import` with `lifecycle { prevent_destroy }` still plans replacement but blocks apply.

**Safe Diagnostic Command:** Compare the imported state attributes with the configuration and inspect replacement reasons.

```bash
terraform state show <address> > /tmp/imported-attrs.txt
terraform plan -out=tfplan.bin
terraform show -json tfplan.bin | jq -r '
  .resource_changes[] | select(.change.actions != ["no-op"]) 
  | "\(.address): \(.change.actions) -> \(.change.replace_paths // [])"'
```

**Remediation:** Use `terraform plan -generate-config-out=generated.tf` (Terraform 1.5+) or manually align every declared attribute with the real object, especially immutable fields such as name, location, and SKU. Re-run plan until it reports only intentional changes, and only then remove temporary `ignore_changes` used for discovery.

**Prevention:** Import into a scratch root with `-generate-config-out` first, commit reviewed config, then import in production; never import during an active change window without a rollback state backup.

### TF-TR-28 — Accidental `state rm` recovery

**Symptom / Exact Error:** Following `terraform state rm <address>`, the next plan proposes to create a duplicate resource, or an apply creates a second instance of a still-existing cloud object and fails with `AlreadyExists` / name conflict.

**Root Cause:** `state rm` removes the ownership mapping only; the real cloud resource remains, so Terraform now believes it does not exist. Recreating it either collides with the existing object or duplicates the resource.

**Safe Diagnostic Command:** Search state and cloud for the resource ID, and check local backups for the removed attributes.

```bash
terraform state list | grep -i "<name>" || echo "absent from state"
terraform state pull | jq -r '.resources[].type' | sort | uniq -c
grep -R "<address>" .terraform.tfstate.backup 2>/dev/null | head
```

**Remediation:** Re-import the existing cloud object to the exact address with `terraform import <address> <id>`, then verify plan shows no changes. If the resource was removed in code and is still in the cloud, either re-add the configuration and import, or delete the cloud resource out-of-band after confirming nothing depends on it. Always restore from a state backup before attempting manual reconstruction.

**Prevention:** Back up state before any `state rm`; use `moved` blocks and refactoring tools instead of `state rm`; require four-eyes review for commands that mutate state.

### TF-TR-29 — Failover-induced disaster recovery drift loop

**Symptom / Exact Error:** After a regional failover or DR promotion, `terraform plan` in the primary region wants to recreate the failed region's resources or revert the promoted replica, and every apply recreates objects that fail to provision because the region is degraded.

**Root Cause:** Terraform's configuration expresses the steady-state primary region. During a failover, the actual resources diverge from this intent. Applying without freezing the pipeline races with the DR runbook and can delete the promoted secondary or repeatedly attempt to create infrastructure in a failed region.

**Safe Diagnostic Command:** Confirm the failover state and compare declared region variables against live resources before any mutation.

```bash
terraform plan -refresh-only -no-color 2>&1 | head -40
terraform state pull | jq -r '.resources[] | select(.type | test("azurerm|aws|google")) | .instances[0].attributes.location // .instances[0].attributes.region // empty' | sort | uniq -c
```

**Remediation:** Freeze CD for affected stacks and mark them `paused`. Update the region/tier variables to reflect the promoted region or adopt the DR posture in configuration via a code change (and review), then run `refresh-only` to absorb reality. Never run a blind `apply` during an active failover; use `lifecycle { ignore_changes }` only as a temporary shield with an expiry ticket.

**Prevention:** Add a maintenance flag or pipeline gate that blocks applies for DR-managed stacks unless explicitly enabled; predefine a DR override configuration and test failover in game days.

### TF-TR-30 — `prevent_destroy` blocks legitimate decommissioning

**Symptom / Exact Error:** `Error: Instance cannot be destroyed` / `resource <address> has lifecycle.prevent_destroy set, but the plan calls for this resource to be destroyed`, blocking retirement of a resource that has been intentionally decommissioned.

**Root Cause:** `lifecycle { prevent_destroy = true }` is a plan-time guard that triggers whenever the plan includes a destroy or replacement. During decommissioning, the guard is correct and must be removed deliberately in code, not bypassed with state hacks.

**Safe Diagnostic Command:** Locate every `prevent_destroy` declaration and confirm the resource is truly scheduled for retirement with an approved change reference.

```bash
grep -rn "prevent_destroy" . --include="*.tf"
terraform plan -out=tfplan.bin 2>&1 | grep -B2 -A4 "prevent_destroy" | head -20
terraform state show <address> | head -20
```

**Remediation:** Remove the `prevent_destroy = true` line (or set `false`) in the same change that deletes or replaces the resource, commit with an explicit approval reference, and apply. If this is an accidental replacement of a still-needed resource, do not remove the guard: fix the attribute causing replacement (often an immutable property or a drifted name) instead.

**Prevention:** Pair every `prevent_destroy` resource with an owning code comment and owner; require a named change approval for edits that remove the guard; use `terraform plan` policy checks to flag replacement of protected resources.

---

## 7. Testing, policy and CI/CD incidents (TF-TR-31 to TF-TR-35)

### TF-TR-31 — `terraform test` mock returns unknown values

**Symptom / Exact Error:** In a `terraform test` run with `mock_provider`, assertions fail with `The condition result is unknown` / `Error: Expected known value, got unknown` when referencing a computed attribute that the mock did not define.

**Root Cause:** Mocks synthesize unknown values for computed attributes without defaults. Any assertion or downstream expression reading one of those attributes during plan is unknown, and an unknown condition cannot be evaluated as true or false.

**Safe Diagnostic Command:** Run the test with verbose output to identify the unknown attribute path.

```bash
terraform test -verbose -no-color 2>&1 | grep -E "unknown|attribute|mock" | head -20
terraform test -filter=tests/unit.tftest.hcl -json 2>/dev/null | jq '.diagnostics' | head -40
```

**Remediation:** Define deterministic values in `mock_provider` `mock_resource`/`mock_data_source` `defaults` blocks, or use `override_resource` / `override_data` in the specific run to inject known IDs and attributes. Assert on attributes that are configuration-derived or explicitly mocked.

**Prevention:** Give every mocked provider a `defaults` block listing all computed identifiers used by assertions; treat unknown-value test failures as test-design bugs, not flakes.

### TF-TR-32 — OPA/Conftest plan JSON schema drift after provider upgrade

**Symptom / Exact Error:** Conftest/OPA policy tests start failing on a previously passing plan, reporting missing fields in `resource_changes[].change.after` or a rule that flags every resource as "missing tags", immediately after a provider or Terraform upgrade.

**Root Cause:** Plan JSON is versioned (`format_version`) and provider schemas change between major versions. A policy assuming a field shape from `azurerm` 3.x produces `undefined` for renamed attributes in 4.x, and Rego `deny` rules that treat undefined as a violation fail closed.

**Safe Diagnostic Command:** Compare plan JSON format version and the specific field path evaluated by the policy.

```bash
terraform show -json tfplan.bin > /tmp/plan.json
jq '{format_version, terraform_version}' /tmp/plan.json
jq '.resource_changes[0].change.after | keys' /tmp/plan.json
conftest test --policy ./policy /tmp/plan.json
```

**Remediation:** Update Rego rules to handle both field names and undefined values (`object.get` / `object.keys`) or pin the provider schema version used for policy evaluation; add a contract test with a canonical plan fixture regenerated per provider major. Never disable policy gates to clear the failure.

**Prevention:** Version plan fixtures alongside provider upgrades; run `conftest test` on a golden plan in the provider bump PR before merging.

### TF-TR-33 — Stale saved plan applied after main moved

**Symptom / Exact Error:** Applying a saved `tfplan.bin` generated from an older commit succeeds but deploys unexpected changes, or fails with `Error: Saved plan is stale` when state has changed since the plan was created.

**Root Cause:** A saved plan captures the exact configuration, variable values, and prior state serial at plan time. If the state has changed (another apply, refresh, or import), Terraform rejects the plan as stale; if applied anyway from an out-of-date pipeline branch, it represents old code even though state has not changed, so it succeeds with unintended results.

**Safe Diagnostic Command:** Inspect what commit and state serial the saved plan encodes, and verify against current HEAD.

```bash
terraform show -json tfplan.bin | jq '{terraform_version, format_version, timestamp: .timestamp}'
terraform show -no-color tfplan.bin | head -20
git rev-parse HEAD && terraform state pull | jq '.serial'
```

**Remediation:** Discard the stale plan and regenerate from current `HEAD` after pulling latest main (`terraform plan -out=deploy.tfplan`). Confirm the plan artifact is always created and applied within the same workflow run on the same commit, using `artifacts` tied to the run ID.

**Prevention:** Enforce "plan and apply in one job or via immutable artifact with commit SHA binding"; fail CI if `git rev-parse HEAD` differs from the SHA recorded in plan metadata.

### TF-TR-34 — `429 Too Many Requests` from ARM or AWS throttling on large states

**Symptom / Exact Error:** During `terraform plan` or `apply` on a large state, providers fail with `429 Too Many Requests` (`Retry-After` header), `ThrottlingException`, `RequestLimitExceeded`, or Azure `SubscriptionRequestsThrottled`, sometimes followed by partial apply.

**Root Cause:** Default parallelism (10) and refresh of hundreds of resources multiply into thousands of concurrent API calls. ARM, AWS, and GCP each have per-subscription/per-account rate limits and burst quotas; a cold cache after a provider bump or a new environment can exhaust them.

**Safe Diagnostic Command:** Identify throttled resources and the rate window before retrying; reduce concurrency in a safe diagnostic plan.

```bash
terraform plan -parallelism=4 -refresh=true -no-color 2>&1 | tee /tmp/throttle.log
grep -cE "429|Throttling|Rate exceeded" /tmp/throttle.log
grep -E "429|Throttling" /tmp/throttle.log | head -5
```

**Remediation:** Lower `-parallelism` (for example 3 to 5) for the affected stack, split monolithic state into smaller stacks by domain, enable provider-level retry configuration where available, and honor `Retry-After` by running in off-peak windows. If a partial apply occurred, follow TF-TR-02.

**Prevention:** Shard state by lifecycle and blast radius; stagger scheduled applies; pre-warm provider caches; monitor API quota utilization and request limit increases for predictable large states.

### TF-TR-35 — Ephemeral secret exposed in debug logs

**Symptom / Exact Error:** Setting `TF_LOG=DEBUG` or `TF_LOG_PROVIDER=TRACE` during an incident writes request bodies to the terminal or CI log containing API keys, passwords, or bearer tokens from provider configuration.

**Root Cause:** Provider trace logging records raw HTTP request and response payloads, including headers and bodies, without redacting OAuth tokens or secret attributes. Debug logs are intended for local troubleshooting and are not safe for shared CI output.

**Safe Diagnostic Command:** Check existing logs for secret patterns without printing the secrets themselves, and restrict trace capture to local ephemeral files.

```bash
TF_LOG=TRACE TF_LOG_PATH=/tmp/tf-trace.log terraform plan -no-color >/dev/null 2>&1
grep -cE "authorization|Bearer|password|client_secret" /tmp/tf-trace.log
wc -l /tmp/tf-trace.log
```

**Remediation:** If a secret reached CI logs, revoke and rotate the credential immediately, purge log artifacts per the incident process, and treat the exposure as a security event. Re-run diagnostics with `TF_LOG=DEBUG` filtered or with `TF_LOG_PATH` inside an ephemeral local directory that is never uploaded.

**Prevention:** Never enable `TF_LOG=TRACE` in shared CI; set `TF_LOG_PATH` to a temp path that is destroyed with the runner; use OIDC short-lived credentials so leaked tokens expire quickly.

---

## 8. OpenTofu, Terragrunt and Stacks incidents (TF-TR-36 to TF-TR-40)

### TF-TR-36 — OpenTofu state encryption key or fallback mismatch

**Symptom / Exact Error:** `Error: Failed to decrypt state` / `failed to decrypt payload: cipher: message authentication failed` after rotating the passphrase or KMS key, or when running OpenTofu from a machine lacking the previous key.

**Root Cause:** OpenTofu encrypts state with the configured key provider and records the method metadata. If the current key provider cannot decrypt the existing envelope and no `fallback` method is configured with the old key, decryption fails authentication. Multi-writer scenarios can also occur when one runner still uses the old configuration.

**Safe Diagnostic Command:** Verify which key provider environment variables are set and inspect the envelope header without decrypting payloads.

```bash
jq 'keys' terraform.tfstate
jq '.encrypted_data | keys' terraform.tfstate 2>/dev/null
env | grep -E "TF_ENCRYPTION" | sed 's/=.*/=<redacted>/'
tofu plan -no-color 2>&1 | grep -iE "decrypt|fallback|key" | head -10
```

**Remediation:** Restore the previous key provider configuration alongside the new one, place it in `state { fallback { method = method.aes_gcm.old } }`, run one successful `tofu apply -refresh-only` to re-encrypt under the new key, then remove the fallback. Ensure every pipeline runner has the new key before removing the old one.

**Prevention:** Roll out key changes in two phases (add fallback, then remove fallback after all state rewritten); distribute encryption keys via KMS or secret manager, not local environment files.

### TF-TR-37 — `.tofu` versus `.tf` file shadowing surprise

**Symptom / Exact Error:** Running `tofu` uses a different configuration than `terraform` even though the directory looks identical, or a duplicate resource error appears after adding a `.tofu` file (`A resource with the ID ... already exists` / duplicate block error).

**Root Cause:** OpenTofu prefers files with `.tofu` extensions over identically named `.tf` files in the same directory; if both `main.tf` and `main.tofu` exist, OpenTofu loads only the `.tofu` variant while Terraform loads the `.tf` variant. Mixed directories therefore run different code depending on the binary.

**Safe Diagnostic Command:** List all `.tf`, `.tofu`, `.tf.json`, and `.tofu.json` files and detect name collisions.

```bash
find . -maxdepth 2 \( -name '*.tf' -o -name '*.tofu' -o -name '*.tf.json' -o -name '*.tofu.json' \) | sort
find . -name '*.tofu' -printf '%h/%f\n' | sed 's/\.tofu$//' | \
  while read -r base; do test -f "${base}.tf" && echo "SHADOW: ${base}"; done
tofu validate -no-color
```

**Remediation:** Remove the accidental duplicate or consistently rename files to `.tofu` only where OpenTofu-specific features are required, and ensure the other engine does not silently skip them. If the collision came from a generator, regenerate cleanly and run `tofu validate` and `terraform validate` in separate directories.

**Prevention:** Adopt one extension convention per repository; lint for shadowed filenames in pre-commit; never store OpenTofu-only blocks in `.tofu` files inside a repository also executed by Terraform.

### TF-TR-38 — Terragrunt `dependency` missing upstream state without `mock_outputs`

**Symptom / Exact Error:** `Error: Cannot process the dependency ... terraform output -json failed` or `Error: Unsupported attribute` / `no outputs found` when planning a fresh environment before the upstream layer has been applied.

**Root Cause:** A `dependency` block invokes `terraform output -json` in the target unit directory. On a clean slate there is no state or the output is empty, and without `mock_outputs` the dependency fails even for `plan` and `validate`.

**Safe Diagnostic Command:** Check the dependency configuration and whether upstream state exists without running apply.

```bash
grep -n -A12 "dependency" envs/dev/app/terragrunt.hcl
ls -la envs/dev/.state 2>/dev/null
terragrunt run-all validate --terragrunt-working-dir envs/dev --terragrunt-log-level error 2>&1 | head -20
```

**Remediation:** Add `mock_outputs` mirroring every output the downstream unit reads, restrict them to safe commands with `mock_outputs_allowed_terraform_commands = ["plan", "validate", "init"]`, and use `mock_outputs_merge_strategy_with_state = "shallow"` so real outputs override mocks once available. Ensure `inputs` reference `dependency.<name>.outputs` and not environment variables.

**Prevention:** Provide a reusable Terragrunt unit template where every `dependency` block requires `mock_outputs`; validate clean-slate `run-all plan` in ephemeral environments as part of CI.

### TF-TR-39 — Terraform Stacks deferred-change stall

**Symptom / Exact Error:** A Stacks deployment remains in `Deferred changes` or `Waiting for dependencies` state because a component's output depends on a resource that cannot be planned until an upstream component completes, or a removed component leaves stale deployments.

**Root Cause:** Stacks evaluates components across deployments using deferred changes when a value is unknown until apply; however, a component that never becomes known (for example because an upstream component failed or an output was removed) stalls its dependent deployments indefinitely. Component removal also requires orchestrator cleanup or the deployment orphan remains.

**Safe Diagnostic Command:** Inspect stack deployment status and dependency graph from the CLI without triggering a new run.

```bash
terraform stacks deployment list "$STACK_NAME" -o table
terraform stacks deployment show "$STACK_NAME" "$DEPLOYMENT" -o json | jq '{status, deferred_changes}'
terraform stacks stack show "$STACK_NAME" -o json | jq '.components'
```

**Remediation:** Fix the failing upstream component first, re-run the deployment, and confirm deferred changes resolve to planned values. If a removed component left stale state, run the documented stack destroy/detach procedure for that component only. Avoid forcing through deferred changes; resolve the unknown input.

**Prevention:** Keep component outputs minimal and known at plan time; order components explicitly; include Stacks deployment health monitoring and alerts for sustained deferred status.

### TF-TR-40 — Custom provider `PlanResourceChange` perpetual diff

**Symptom / Exact Error:** Custom provider resources show `~ size = (known after apply)` or a changed computed attribute on every `terraform plan` even though configuration is unchanged, and the `terraform-plugin-testing` `ExpectNonEmptyPlan` check fails with a persistent diff.

**Root Cause:** The provider's `PlanResourceChange` (or framework schema) leaves a computed attribute unknown when the configuration does not set it and the prior state holds a known value, because no `UseStateForUnknown` plan modifier is attached. Alternatively, `Update` writes a different canonical value than `Read` returns, so the next refresh detects drift.

**Safe Diagnostic Command:** Inspect the plan diff for computed attributes and dump framework debug logs for the resource.

```bash
terraform plan -out=tfplan.bin
terraform show -json tfplan.bin | jq -r '
  .resource_changes[] | select(.change.actions != ["no-op"]) 
  | {address, actions: .change.actions, after_unknown: .change.after_unknown}'
TF_LOG=DEBUG terraform plan 2>&1 | grep -iE "PlanResourceChange|planned state" | head -20
```

**Remediation:** Add `stringplanmodifier.UseStateForUnknown()` (or the matching type modifier) to computed attributes that stay unchanged when not configured, ensure `Read` returns canonical values identical to `Update`/`Create`, and normalize server defaults before writing state. Re-run `go test ./...` with the acceptance `TestCase` to confirm an empty second plan.

**Prevention:** Template all computed attributes with `UseStateForUnknown` by default; add the standard two-step acceptance test (apply, then plan with `ExpectNonEmptyPlan: false`) to every custom provider resource.

---

## Key takeaways

- Always capture a state backup and verify the lock owner before any remediation; force-unlock and manual state edits are the leading cause of escalated incidents.
- `errored.tfstate`, serial/lineage checks, and backend metadata explain most partial-apply and migration errors; roll forward rather than patching serials by hand.
- Plan-time failures (`for_each` unknown, cycles, `count` re-indexing, ephemeral taint) are prevented structurally by static keys, one-directional module graphs, `for_each` defaults, and write-only secret fields.
- Supply-chain incidents cluster around lock-file platform hashes, shared plugin caches, and major provider upgrades; pin versions, generate full-platform lock files, and isolate caches per job.
- Cloud-specific races (RBAC propagation, soft-delete names, dual-writer drift, private DNS, OIDC audience, additive versus authoritative IAM) are resolved by sequencing layers and choosing non-authoritative primitives.
- CI hygiene — immutable plan-to-apply binding, golden plan fixtures for policy, throttling awareness, and no trace logs in shared runners — prevents the majority of "worked locally" incidents.
- OpenTofu, Terragrunt, Stacks, and custom provider incidents all reduce to environment parity: encryption keys must match runners, file extensions must not shadow, dependencies need mocks, deferred values need upstream resolution, and computed attributes need plan modifiers.

The diagnostic commands and remediations follow the official Terraform [1], OpenTofu [2], Terragrunt [3], Plugin Framework [4], Stacks [5], and AzureRM/AWS/Google provider documentation [6], [7], [8], and they apply the defect taxonomy [9], distributed lease model [10], topological ordering [11], idempotence invariant [12], and enterprise pitfalls [13] that frame the incident classes.

## References

1. HashiCorp Terraform Documentation — https://developer.hashicorp.com/terraform/docs
2. OpenTofu Documentation — https://opentofu.org/docs/
3. Terragrunt Documentation — https://terragrunt.gruntwork.io/docs/
4. HashiCorp Terraform Plugin Framework Docs — https://developer.hashicorp.com/terraform/plugin/framework
5. HashiCorp Terraform Stacks Docs — https://developer.hashicorp.com/terraform/language/stacks
6. HashiCorp `azurerm` Provider Registry — https://registry.terraform.io/providers/hashicorp/azurerm/latest
7. HashiCorp `aws` Provider Registry — https://registry.terraform.io/providers/hashicorp/aws/latest
8. HashiCorp `google` Provider Registry — https://registry.terraform.io/providers/hashicorp/google/latest
9. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts*, IEEE/ACM ICSE 2020 — https://doi.org/10.1145/3377811.3380409
10. C. Gray and D. Cheriton (1989), *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency*, ACM SOSP 1989 — https://doi.org/10.1145/74851.74870
11. A. B. Kahn (1962), *Topological Sorting of Large Networks*, Communications of the ACM 5(11), 558–562 — https://doi.org/10.1145/368996.369025
12. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), *Testing Idempotence for Infrastructure as Code*, ACM/IFIP/USENIX Middleware 2013 — https://doi.org/10.1007/978-3-642-45065-5_19
13. Robert Glenn (2026), *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform*, O'Reilly Media.

**Next chapter:** Continue to [[DevOps/Terraform/08_Practice_And_Reference/02_CLI_And_HCL_Cheat_Sheet|02 — CLI and HCL cheat sheet]] for command references and HCL quick syntax tables.
