---
tags: [terraform, opentofu, supply-chain, security, air-gapped, provider-mirror, plugin-cache, terraformrc, lockfile, oci, devops, learning, theme-6]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Kief Morris, Infrastructure as Code, 2nd ed. (dependency and supply-chain governance)"
  - "Robert Glenn, Terraform at Scale, Ch. 13-14 (air-gapped and enterprise provider distribution)"
  - "Robert Hafner, Terraform in Depth, Ch. 11-12 (providers, lock files, and OpenTofu OCI registries)"
  - "M. Begoug, A. Ouni, and M. Chouchen (2025). How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates. IEEE/ACM MSR 2025. https://doi.org/10.1109/MSR66628.2025.00100"
  - "M. Begoug, A. Ouni, and J. Khelifi (2025). Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study. IEEE Transactions on Services Computing. https://doi.org/10.1109/TSC.2025.3601051"
  - "R. Opdebeeck, A. Zerouali, and C. De Roover (2023). Infrastructure-as-Code Ecosystems. Software Ecosystems (Springer). https://doi.org/10.1007/978-3-031-36060-2_9"
  - "HashiCorp Terraform CLI configuration documentation: https://developer.hashicorp.com/terraform/cli/config/config-file"
  - "HashiCorp Terraform Dependency Lock File documentation: https://developer.hashicorp.com/terraform/language/files/dependency-lock"
  - "OpenTofu OCI registry documentation: https://opentofu.org/docs/cli/oci_registries/"
---

# 07. Air-gapped Terraform, supply-chain security, provider mirrors, and plugin caching

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Theme 6 — Security, Testing and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/06_Advanced_Terraform_Test_Mocking_Overrides_And_Continuous_Validation|06 — Advanced terraform test, mocking, overrides, continuous validation, and drift operations]] · Next: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/08_AI_Assisted_Terraform_MCP_Security_Eval_And_Automated_Repair|08 — AI-assisted Terraform: MCP, security evaluation, and automated repair]]

> [!abstract] Abstract
> A Terraform run executes third-party provider binaries and downloads arbitrary module code, making the dependency graph a first-class software supply-chain attack surface [1], [2], [6]. Empirical studies of Terraform ecosystems show that module and provider dependency updates are infrequent, heterogeneous, and poorly standardized across practitioners, which leaves teams exposed to mutable references and stale, vulnerable dependencies [4], [5]. The IaC ecosystems literature further documents the central role of registries and transitive module dependencies in propagation of defects [6]. This chapter models the threat surface — provider tampering, typosquatting, mutable Git refs, and unpinned transitive modules — and then specifies the controls: CLI `provider_installation` blocks with `filesystem_mirror`, `network_mirror`, and `direct` precedence; OpenTofu 1.10+ OCI provider mirrors and `oci://` module sources; the `h1:` and `zh:` cryptographic hash schemes in `.terraform.lock.hcl`; cross-platform lock generation and read-only CI enforcement; and the concurrency hazards of `TF_PLUGIN_CACHE_DIR`. The thesis is that an immutable, cryptographically verified mirror bootstrap is the only durable foundation for reproducible infrastructure.

**In one sentence:** Air-gapped Terraform security replaces every implicit network fetch with an explicit, hash-verified mirror and a read-only lock file, so a build that succeeds today reproduces byte-for-byte on an isolated runner tomorrow.

If you remember only one thing: `terraform init` is a package manager invocation — treat it like `pip install` or `npm ci`: pin exact versions, verify hashes through `.terraform.lock.hcl`, and serve providers only from a mirror you control.

> [!info] New to supply-chain security?
> Terraform itself is only the orchestrator. When you run `terraform init`, it downloads provider plugins (often tens of megabytes of executable Go binaries) and clones modules from Git or a registry. The configuration you reviewed never contained those binaries or module contents. An attacker who controls a download endpoint, a Git branch, or a typosquatted provider name therefore gets code execution inside your CI runner with cloud credentials in the environment.

## 1. Threat model of the Terraform and OpenTofu supply chain

As Hafner's treatment of the Terraform provider and module ecosystem emphasizes, a reproducible configuration must control every external artifact it resolves [3]. A Terraform project pulls executable code from two distinct ecosystems. Providers are versioned, signed binaries distributed through a registry and cached under `.terraform/providers`; modules are source trees fetched from a registry, Git, HTTP archives, or OCI repositories. Both flow into an execution context that routinely holds high-privilege cloud credentials, state backend tokens, and secret values.

The risk surface is not hypothetical. Opdebeeck et al. analyze the Terraform and IaC package ecosystem and document how central registries concentrate dependency risk and how transitive module relationships obscure what a root configuration actually executes [6]. Begoug et al. studied how practitioners update Terraform module dependencies and found that updates are infrequent, inconsistent, and often delayed, increasing exposure to known defects in pinned versions [4]; their companion study of AWS provider dependency updates reports similar slowness and risk profile for SDK-level updates [5]. A controller that ignores provider versions or tracks mutable refs converts rare updates into large, poorly tested jump changes.

*Table 1: Supply-chain threats mapped to controls*

| Threat | Attack vector | Consequence | Primary control |
|---|---|---|---|
| Provider binary tampering | Compromised registry mirror or MITM download | Arbitrary code execution in CI or laptop | `h1:`/`zh:` hashes in `.terraform.lock.hcl`, TLS, mirror ownership |
| Typosquatted provider | Namespace confusion, e.g. `hashicorp/azurerm` vs. lookalike | Malicious binary with cloud credentials | Explicit `required_providers` source addresses, allowlist mirror |
| Mutable Git module ref | `?ref=main` moved to malicious commit | Unreviewed module code executes | Commit SHA pinning, signed tags, module mirror proxy |
| Unpinned transitive module | Child module declares `>= 1.0` without lock | Silent upgrade on next init | Module registry with version constraints, review transitive graph |
| Credential exfiltration via plugin | Malicious provider reads environment | Cloud account compromise | Least-privilege OIDC, network egress allowlist |
| Supply-chain stale drift | Years-old provider with known CVEs [4], [5] | Exploitable vulnerabilities | Automated Renovate/Dependabot and periodic lock refresh |

> [!warning] Production / Exam trap
> Registry GPG signatures verify that a provider zip was published by the registry, not that it is safe. Signature verification plus `.terraform.lock.hcl` hash pinning protects integrity and reproducibility; it does not audit provider behavior. A compromised or malicious provider that was legitimately signed will pass both checks, so mirror allowlisting and provider reputation review remain necessary.

## 2. Pin everything: source addresses, versions, and module refs

Every module should begin with a `terraform` block that pins the required core version and declares exact provider source addresses. Writing `provider "azurerm"` without a `required_providers` entry implicitly resolves `hashicorp/azurerm` from the public registry, which both hides the dependency and invites namespace confusion. Pinning modules by semantic version constraint from a controlled source is equally essential.

```hcl
terraform {
  required_version = ">= 1.10.0, < 2.0.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "= 4.30.0"
    }
    azapi = {
      source  = "azure/azapi"
      version = "= 2.2.0"
    }
  }
}

module "landing_zone" {
  source = "git::https://git.example.internal/platform/terraform-modules.git//landing-zone?ref=8f3c2d1e9a7b4c6d5e0f1a2b3c4d5e6f7a8b9c0d"

  location = var.location
}
```

The `Bad:` contrast is common and dangerous in real repositories because the pitfall looks harmless in code review.

```hcl
# Bad: implicit provider, floating version, mutable branch, unpinned transitive module
terraform {
  required_version = ">= 1.0"
}

provider "azurerm" {
  features {}
}

module "network" {
  source = "git::https://git.example.internal/platform/network.git?ref=main"
}
```

A floating `>= 1.0` allows a breaking major provider upgrade on the next init, `?ref=main` allows any commit pushed to the branch to execute on the next pipeline run, and the implicit provider resolves from the public internet. The `Good:` version pins the provider with `=`, references an immutable commit SHA, and declares every provider source explicitly.

Tag a module release with a protected, signed Git tag and resolve it to a commit SHA in the reference; never point production at a branch name. Where an internal module registry exists, publish modules there with immutable versions and record the dependency in a lock-like file, because transitive module constraints alone cannot guarantee reproducibility.

> [!question]- Think first: Your repository pins `hashicorp/azurerm` to `= 4.30.0` and uses `?ref=v2.4.1` on an internal Git module. A reviewer says both are pinned, so the build is reproducible. What is still mutable?
> **Solution:** A Git tag is a name, not an immutable object; tags can be force-pushed or moved. For strict reproducibility, reference the commit SHA (or verify the tag signature in a controlled mirror). Only the provider version plus `.terraform.lock.hcl` hashes is fully immutable.

## 3. CLI configuration and `provider_installation`

Terraform reads CLI configuration from `~/.terraformrc` or, when `TF_CLI_CONFIG_FILE` is set, from that path [7]. The `provider_installation` block controls resolution order for provider plugins. It accepts repeated `filesystem_mirror`, `network_mirror`, and `direct` blocks, and each block can carry `include` or `exclude` glob patterns that limit which provider addresses it applies to.

*Table 2: Provider installation source types and their properties*

| Block | Source of plugins | Network required | Integrity check | Typical role |
|---|---|---|---|---|
| `filesystem_mirror` | Pre-populated local directory or read-only volume | No | `h1:` hash from lock file | Air-gapped runners, pre-baked images |
| `network_mirror` | HTTPS server serving registry-style JSON | Internal only | `h1:` and registry checksums | Central enterprise allowlist proxy |
| `oci_mirror` (OpenTofu 1.10+) | OCI registry holding provider artifacts | Internal OCI registry | OCI digest and lock-file hash | OCI-native platform shops |
| `direct` | Public registry over HTTPS | Yes | Registry GPG signature + lock file | Developer laptops, bootstrap only |

A `filesystem_mirror` directory can use one of two layouts. The unpacked layout mirrors the registry path: `registry.terraform.io/hashicorp/azurerm/4.30.0/linux_amd64/terraform-provider-azurerm_v4.30.0_x5`. The packed layout stores zip archives directly under `registry.terraform.io/hashicorp/azurerm/` with a filename that encodes version, OS, and architecture. The `terraform providers mirror <directory>` command generates the packed layout directly from a working configuration.

```hcl
# terraform.rc — air-gapped runner configuration
provider_installation {
  filesystem_mirror {
    path    = "/opt/terraform-mirror"
    include = ["registry.terraform.io/*/*"]
  }

  network_mirror {
    url     = "https://mirror.example.internal/terraform/"
    include = ["registry.terraform.io/hashicorp/*", "registry.terraform.io/azure/*"]
  }

  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
```

Resolution is evaluated in block order: the first block whose `include` or `exclude` matches a provider address and that can satisfy the requested version wins. The `direct { exclude = ["*/*"] }` idiom ensures no public registry access can ever occur even if a mirror is incomplete, so init fails loudly instead of silently reaching the internet. Matching on `registry.terraform.io/*/*` uses a host and namespace/type pattern where the first path element is the registry hostname.

A `network_mirror` server implements a small protocol. For a provider request, the client fetches `index.json` listing versions, then `<version>.json` containing per-platform download details and the registry-provided checksum, plus the zip archives themselves. Each `<version>.json` contains hashes prefixed with `h1:` for the directory hash; these hashes are what the client records in `.terraform.lock.hcl` and verifies on every subsequent init.

```json
{
  "archives": {
    "linux_amd64": {
      "url": "terraform-provider-azurerm_4.30.0_linux_amd64.zip",
      "hashes": [
        "h1:2Yqz3XbWmJb6XjXvEfCqjq0b1QjRk4G7M2v2L1aB9cE="
      ]
    },
    "darwin_arm64": {
      "url": "terraform-provider-azurerm_4.30.0_darwin_arm64.zip",
      "hashes": [
        "h1:Qx7vD9m2d4P0s5cK1n8t3WbVhRk0Zy8p2Xc4Lm6Jq0A="
      ]
    }
  }
}
```

The sample hashes above are illustrative structure only; production mirrors must be populated by `terraform providers mirror`, which computes real hashes from the actual downloaded artifacts. A mirrored provider must also include the protocol version metadata and checksums required by the client version; `terraform providers mirror -platform=...` accepts repeatable platform flags to pack multiple OS and architecture targets into one directory.

## 4. OpenTofu OCI registries for providers and modules

OpenTofu 1.10+ extends provider installation with an `oci_mirror` block, allowing a registry such as Harbor, Artifactory, or an enterprise OCI registry to serve provider binaries as OCI artifacts [9]. The block requires a `repository_template` that maps `namespace` and `type` (and optionally `hostname`) into the OCI repository path, and it accepts `include` and `exclude` patterns exactly like the other blocks. This is attractive for organizations already running OCI infrastructure because they gain artifact retention policies, immutable digests, and vulnerability scanning for providers.

```hcl
# terraform.rc — OpenTofu OCI provider mirror
provider_installation {
  oci_mirror {
    repository_template = "registry.example.internal/opentofu/providers/${namespace}/${type}"
    include             = ["registry.opentofu.org/*/*"]
  }

  direct {
    exclude = ["registry.opentofu.org/*/*"]
  }
}
```

OpenTofu also supports `oci://` module sources, allowing modules to be pulled from OCI repositories without a Git server. A module reference resolves to an OCI manifest and digest, and the content is cached locally like any other module.

```hcl
module "network" {
  source = "oci://registry.example.internal/opentofu/modules/vpc"
  # Pin to an immutable OCI digest rather than a mutable tag
}
```

For production, configure module sources with a digest-pinned reference or use a registry whose retention policy makes tags immutable, because a mutable OCI tag has the same weakness as a mutable Git branch.

## 5. Cryptographic lock files: `h1:` versus `zh:`

`.terraform.lock.hcl` records the selected provider versions and integrity hashes and is intended to be committed to version control [8]. The lock file contains two hash schemes. `zh:` is the SHA-256 hash of the downloaded zip archive, computed from the exact bytes returned by the registry. `h1:` is a directory-tree hash derived from the contents of the unpacked provider directory, independent of archive packaging, so it remains stable across recompression or different mirror serving formats.

*Table 3: Lock-file hash schemes and platform behavior*

| Scheme | Computed over | Stable across re-packing | Multi-platform support | Security role |
|---|---|---|---|---|
| `zh:` | Raw zip archive bytes | No | One entry per platform | Detects archive tampering |
| `h1:` | Directory tree of provider binary | Yes | One entry per platform | Canonical integrity check in modern Terraform/OpenTofu |

A lock file generated on Linux CI typically records only `linux_amd64` hashes, and a developer on macOS then sees an error or an attempted update, because lock files are platform-aware. The fix is to pre-generate hashes for every target platform using `terraform providers lock`, committing the result once so all developer and CI platforms verify against the same file.

```bash
terraform providers lock \
  -platform=linux_amd64 \
  -platform=linux_arm64 \
  -platform=darwin_arm64 \
  -platform=windows_amd64 \
  registry.terraform.io/hashicorp/azurerm \
  registry.terraform.io/azure/azapi
```

In CI, run `terraform init -lockfile=readonly` so Terraform refuses to modify the lock file and fails if a required platform hash or provider version is missing. This makes lock-file drift a build failure rather than a silent rewrite. Developer machines can run plain `init` to update the lock file when intentionally upgrading.

*Figure 1: Provider installation resolution and hash verification sequence.*

```mermaid
sequenceDiagram
    participant TF as "terraform init"
    participant CLI as "CLI config (provider_installation)"
    participant FS as "filesystem_mirror or network_mirror"
    participant LOCK as ".terraform.lock.hcl"
    participant SIG as "Registry GPG signature check"
    TF->>CLI: Request provider hashicorp/azurerm = 4.30.0 for linux_amd64
    CLI->>FS: Match include/exclude globs in block order
    FS-->>CLI: Return zip and h1/zh hashes
    CLI->>SIG: Verify registry signing key (direct source only)
    SIG-->>CLI: Signature valid
    CLI->>LOCK: Look up recorded h1 hashes for platform
    LOCK-->>CLI: Present or missing
    alt Hash matches lock file and readonly mode
        CLI->>TF: Install provider into .terraform/providers
    else Hash mismatch or missing hash
        CLI->>TF: Abort init with integrity error
    end
```

When installing directly from a public registry, Terraform verifies the provider's GPG signature using the registry's signing key and records the computed hashes. On subsequent runs, the lock file hash is authoritative, and a mismatch aborts installation. In a mirror topology, the internal mirror should preserve both the original artifacts and their hashes generated during a vetted bootstrap so that every downstream runner receives identical bytes.

> [!tip] Expert corner
> Never edit `.terraform.lock.hcl` by hand and never accept a lock file produced by an unreviewed machine. Generate lock updates in an isolated bootstrap job against a vetted mirror, include the hash diff in the pull request, and require a security reviewer whenever a provider's `zh:` or `h1:` hash changes for an existing version. A changed hash for a previously locked version is a red flag, not a routine update.

A practical consequence is that lock-file diffs deserve the same security scrutiny as provider version bumps themselves. Reviewers should confirm that new hashes correspond to an intentionally promoted mirror artifact and not an out-of-band re-download.

> [!question]- Think first: A CI job fails with an error that no `h1:` hash is recorded for `darwin_arm64`, while developers on macOS pass locally. The lock file was committed from Linux CI. What happened and what is the durable fix?
> **Solution:** The lock file was generated on `linux_amd64` only, so it lacks macOS hashes. Run `terraform providers lock` once with every target platform included, commit the resulting lock file, and keep `-lockfile=readonly` in CI. Developers should not regenerate the lock file ad hoc.

## 6. Plugin caching and its concurrency traps

To avoid re-downloading providers on every run, Terraform supports a plugin cache via `TF_PLUGIN_CACHE_DIR` or the `plugin_cache_dir` setting in CLI configuration. When the cache directory is populated, downloaded provider packages are stored once and reused across working directories. This saves bandwidth and time, especially for large providers, but it introduces a notorious concurrency hazard.

```hcl
# terraform.rc — enabling a shared plugin cache
plugin_cache_dir = "/var/cache/terraform/plugins"
```

By default, a shared writable cache is unsafe when multiple processes run `terraform init` concurrently. Two jobs can attempt to populate the same provider version at once, or a job can upgrade a provider in place while another job is reading it, leading to corrupted binaries, partial unpacking, or lock-file discrepancies. Terraform provides an escape hatch, `TF_PLUGIN_CACHE_MAY_BREAK_DEPENDENCY_LOCK_FILE`, but the name itself warns that using a shared cache can break dependency lock-file enforcement.

*Table 4: Plugin cache strategies compared*

| Strategy | Shared across jobs | Safe under concurrency | Lock-file integrity | Recommended use |
|---|---|---|---|---|
| No cache | No | Yes | Strict | Small projects, hermetic CI |
| Shared writable `TF_PLUGIN_CACHE_DIR` | Yes | No | Can break with concurrent init | Single developer laptop |
| Per-job ephemeral cache | No | Yes | Strict | CI runners with network mirror |
| Read-only pre-baked filesystem mirror | Yes | Yes | Strict | Enterprise air-gapped runners |

For CI fleets, the durable answer is a read-only pre-baked provider mirror baked into the runner image or mounted as a shared read-only volume. The combination of `filesystem_mirror`, a committed multi-platform lock file, and `-lockfile=readonly` is both faster and safer than a writable cache, because nothing ever mutates the artifact store during a job.

## 7. Private module registries and air-gapped bundle promotion

Air-gapped environments cannot fetch modules directly from public sources. The standard pattern is a staged supply chain: an internet-connected bootstrap zone downloads and vets artifacts, produces a signed bundle with checksums and SBOM metadata, promotes that bundle across a trust boundary, and publishes it to an internal registry accessible by isolated runners.

*Figure 2: Air-gapped mirror promotion pipeline.*

```mermaid
flowchart LR
    A["Internet-connected bootstrap zone"] --> B["terraform providers mirror (multi-platform)"]
    A --> C["Git clone modules at pinned commit SHA"]
    A --> D["Vulnerability and SBOM scan"]
    B --> E["Sign hashes and manifest"]
    C --> E
    D --> E
    E --> F["Promote bundle across trust boundary"]
    F --> G["filesystem_mirror volume"]
    F --> H["network_mirror or OCI registry"]
    F --> I["Private module registry (Git SHA or OCI digest)"]
    G --> J["Air-gapped runner image"]
    H --> J
    I --> J
    J --> K["terraform init -lockfile=readonly"]
```

A private module registry can be implemented with a controlled Git server, HCP Terraform private registry, GitLab's Terraform module registry, or an OCI registry for OpenTofu. Whatever the transport, the governance rule is the same: only immutable versions are consumable in production, and the registry records the provenance of each module version. For Git-backed modules, pinning by commit SHA in the consumer is still required, because a Git server may allow force pushes to tags.

```bash
#!/usr/bin/env bash
# promote_mirror.sh — build a verified multi-platform provider mirror bundle
set -euo pipefail

MIRROR_DIR="${1:-/opt/terraform-mirror}"
PLATFORMS=(
  "linux_amd64"
  "linux_arm64"
  "darwin_arm64"
  "windows_amd64"
)

rm -rf "$MIRROR_DIR"
mkdir -p "$MIRROR_DIR"

terraform providers mirror \
  $(printf -- '-platform=%s ' "${PLATFORMS[@]}") \
  "$MIRROR_DIR"

# Generate a manifest for the promotion gate
find "$MIRROR_DIR" -type f -print0 \
  | sort -z \
  | xargs -0 sha256sum > "$MIRROR_DIR/SHA256SUMS"

tar -C "$(dirname "$MIRROR_DIR")" -czf mirror-bundle.tar.gz "$(basename "$MIRROR_DIR")"
sha256sum mirror-bundle.tar.gz > mirror-bundle.tar.gz.sha256
```

The bootstrap job should also refresh lock files intentionally and open pull requests containing the hash diffs, so security and platform reviewers can see exactly which provider versions and hashes changed. Pair this with automated dependency monitoring from Renovate or Dependabot, configured to open PRs rather than auto-merge, and with scheduled vulnerability scanning of provider artifacts. Given the empirical finding that many teams lag significantly on dependency updates [4], [5], automation is the only reliable way to keep pinned providers patched without sacrificing reproducibility.

> [!question]- Think first: An air-gapped datacenter has no internet access, but `terraform init` still succeeds and downloads a new provider version that was never promoted. What configuration mistake allowed this?
> **Solution:** The `provider_installation` configuration either omitted the catch-all `direct { exclude = ["*/*"] }` rule or allowed a writable plugin cache or fallback that satisfied the request from an unpromoted path. With a correctly ordered `filesystem_mirror` plus `direct { exclude = ["*/*"] }`, init cannot reach the network and fails cleanly if the version is absent from the mirror.

Operators should therefore add a periodic negative test that removes one provider from a staging mirror and confirms init fails rather than falling back to public infrastructure.

> [!warning] Production / Exam trap
> Passing `-lockfile=readonly` in CI only prevents lock-file writes. It does not prevent `terraform init` from downloading a version that matches a loose constraint and currently exists on the mirror. Reproducibility requires both the lock file and immutable mirror contents; if the mirror is mutable, the same lock file can still resolve against altered artifacts and fail hashing — or succeed if someone regenerated the lock file.

## 8. Verification checklist for an air-gapped Terraform platform

Auditors and platform teams need repeatable controls. The following checklist captures the invariants that make a Terraform supply chain defensible.

1. Every module declares `required_version` and explicit `required_providers` with source addresses and exact or tightly bounded versions.
2. Every Git module reference uses a commit SHA or is served from an immutable-version registry.
3. `.terraform.lock.hcl` is committed and contains hashes for all target platforms generated by `terraform providers lock`.
4. CI runs `terraform init -lockfile=readonly` and fails on any missing or mismatched hash.
5. `TF_CLI_CONFIG_FILE` points to a managed `terraform.rc` whose `provider_installation` blocks end with `direct { exclude = ["*/*"] }` on air-gapped runners.
6. Provider mirrors are read-only at runtime and promoted only through a signed, checksummed bootstrap pipeline with SBOM and vulnerability scanning.
7. Shared plugin caches are either absent or replaced by read-only filesystem mirrors; no writable cache is shared across concurrent jobs.
8. Renovate or Dependabot opens reviewable PRs for provider and module updates, with hash diffs visible.

## Key takeaways

- `terraform init` downloads executable provider code and module source; treat it as a package-manager trust boundary.
- Pin providers with explicit `required_providers` source addresses and exact versions, and pin Git modules by commit SHA rather than branch or mutable tag.
- `provider_installation` resolves blocks in order; `filesystem_mirror` and `network_mirror` with a final `direct { exclude = ["*/*"] }` enforce allowlist-only resolution.
- A `filesystem_mirror` can be packed or unpacked; `terraform providers mirror` builds the packed layout for multiple `-platform` targets.
- OpenTofu 1.10+ adds `oci_mirror` for providers and `oci://` module sources, using OCI digests as immutable references.
- `.terraform.lock.hcl` stores `zh:` archive hashes and `h1:` directory-tree hashes; commit multi-platform hashes and enforce `-lockfile=readonly` in CI.
- A shared writable `TF_PLUGIN_CACHE_DIR` is unsafe under concurrent CI jobs and can break dependency lock files; prefer a read-only pre-baked mirror.
- Air-gapped module registries should consume immutable versions published through a signed, scanned promotion pipeline.

## Chapter exam

Pass bar: reproduce the mirror configuration and hash verification workflow from memory and score at least six of seven. Plan practice checkpoints with [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

**Question 1 — Lock file hash types.**
Explain the difference between a `zh:` hash and an `h1:` hash in `.terraform.lock.hcl`, and why modern tooling relies on `h1:`.

> [!success]- Show solution
> **Answer:** `zh:` is the SHA-256 hash of the downloaded zip archive, while `h1:` is a hash of the unpacked directory tree independent of archive packaging or compression. `h1:` is stable regardless of how the mirror packages the provider, so it works consistently across recompressed mirrors and different distribution paths.
>
> **Why:** If a mirror re-packs an artifact without changing its binary contents, a `zh:` hash changes and breaks the lock file, whereas the `h1:` directory hash remains identical and still proves content integrity.

**Question 2 — Cross-platform init failure.**
Linux CI passes `terraform init -lockfile=readonly`, but a macOS developer gets an error about missing hashes. What command fixes the lock file and what CI flag prevents recurrence?

> [!success]- Show solution
> **Answer:** Run `terraform providers lock -platform=linux_amd64 -platform=linux_arm64 -platform=darwin_arm64 -platform=windows_amd64` for the relevant provider addresses and commit the result; keep `-lockfile=readonly` in CI so future omissions fail fast.
>
> **Why:** Lock files are platform-aware, and `-lockfile=readonly` stops CI from silently rewriting them, forcing hash updates to happen through reviewed changes.

**Question 3 — Mirror precedence.**
Given blocks `filesystem_mirror` with `include = ["registry.terraform.io/*/*"]`, `network_mirror` with `include = ["registry.terraform.io/*/*"]`, and `direct` with `exclude = ["*/*"]`, where does `registry.terraform.io/hashicorp/azurerm` resolve?

> [!success]- Show solution
> **Answer:** It resolves from the `filesystem_mirror`. The first matching block in document order wins, and the mirror's `include` pattern covers every provider on `registry.terraform.io`. The `direct` block excludes everything, so no public fallback is possible.
>
> **Why:** Block order and glob matching are the entire allowlist mechanism; putting `direct` first or omitting the final exclude defeats the air-gap invariant.

**Question 4 — Mutable reference audit.**
A module block reads `source = "git::https://git.example.internal/modules/vpc.git?ref=v1.2"`. The tag is protected. Is this acceptable for strict reproducibility?

> [!success]- Show solution
> **Answer:** Not fully. A Git tag can be moved or force-pushed even when protected, so reproducibility requires pinning the commit SHA (`?ref=3c4d5e6...`) or consuming from a registry that enforces immutability and records provenance.
>
> **Why:** Protection rules govern who can move a tag, not whether the object it names can change; commit SHAs name immutable objects.

**Question 5 — Plugin cache concurrency.**
Eight parallel CI jobs on the same runner share `TF_PLUGIN_CACHE_DIR=/var/cache/terraform`. What can go wrong, and what replaces it?

> [!success]- Show solution
> **Answer:** Concurrent `terraform init` processes can race to unpack or overwrite provider files and produce corrupted binaries or lock-file mismatches, which is why the escape hatch `TF_PLUGIN_CACHE_MAY_BREAK_DEPENDENCY_LOCK_FILE` exists. Replace the writable shared cache with a read-only pre-baked `filesystem_mirror` baked into the runner image or mounted read-only.
>
> **Why:** A read-only mirror removes write contention and preserves hash verification, giving both speed and determinism.

**Question 6 — Threats from a malicious provider.**
A provider passes GPG signature verification, matches its `.terraform.lock.hcl` hash, and is served by an allowlisted mirror. Can it still compromise the environment?

> [!success]- Show solution
> **Answer:** Yes. Signatures and hashes prove provenance and integrity, not intent. A legitimately published but malicious or compromised provider can read environment variables and credential files during init and plan. Mitigations include strict provider allowlisting, least-privilege short-lived OIDC credentials, egress restriction, and behavioral review.
>
> **Why:** Cryptographic verification answers "is this the exact artifact the publisher released?", not "is the artifact trustworthy?".

**Question 7 — Air-gapped bootstrap.**
Design the minimum steps to move a new provider version from the internet into an air-gapped network without breaking lock-file integrity.

> [!success]- Show solution
> **Answer:** In an internet-connected bootstrap zone, update the version constraint, run `terraform providers mirror` for all target platforms, generate a checksum manifest, run vulnerability and SBOM scanning, sign the bundle, promote it across the trust boundary, publish it read-only into the air-gapped mirror or OCI registry, regenerate the multi-platform lock file against the vetted artifacts, review the hash diff, commit, and validate with `terraform init -lockfile=readonly` on an isolated runner.
>
> **Why:** Every byte in the isolated mirror must be traceable to a reviewed, scanned, and signed promotion event, and the lock file must be regenerated in the vetted environment so hashes match exactly what runners will verify.

## References

1. Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age*, 2nd ed. O'Reilly Media.
2. Robert Glenn (2026). *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform.* O'Reilly Media.
3. Robert Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications.
4. M. Begoug, A. Ouni, and M. Chouchen (2025). *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM MSR 2025. https://doi.org/10.1109/MSR66628.2025.00100
5. M. Begoug, A. Ouni, and J. Khelifi (2025). *Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study.* IEEE Transactions on Services Computing. https://doi.org/10.1109/TSC.2025.3601051
6. R. Opdebeeck, A. Zerouali, and C. De Roover (2023). *Infrastructure-as-Code Ecosystems.* Software Ecosystems (Springer). https://doi.org/10.1007/978-3-031-36060-2_9
7. HashiCorp Terraform Documentation — CLI configuration: https://developer.hashicorp.com/terraform/cli/config/config-file
8. HashiCorp Terraform Documentation — Dependency Lock File: https://developer.hashicorp.com/terraform/language/files/dependency-lock
9. OpenTofu Documentation — OCI Registries: https://opentofu.org/docs/cli/oci_registries/

**Next chapter:** Continue with [[DevOps/Terraform/06_Security_Testing_And_CI_CD/08_AI_Assisted_Terraform_MCP_Security_Eval_And_Automated_Repair|08 — AI-assisted Terraform: MCP, security evaluation, and automated repair]] to evaluate AI-assisted IaC generation, MCP tooling, and safe automated repair on top of a hardened supply chain.