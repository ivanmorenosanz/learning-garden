---
tags: [terraform, opentofu, providers, plugin-framework, custom-providers, azure, iac, devops, learning, theme-7]
created: 2026-12-16
updated: 2026-12-18
source:
  - "Robert Hafner, Terraform in Depth (Manning, 2025), Ch. 1 (history and OpenTofu), Ch. 10 (advanced topics and .tofu files), Ch. 11 (alternative interfaces), and Ch. 12 (custom providers)"
  - "https://developer.hashicorp.com/terraform/plugin/framework"
  - "https://opentofu.org/docs/language/state/encryption/"
---

# 27. Custom providers, alternative interfaces, and OpenTofu

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 7 — Enterprise Scale and Internals|Enterprise scale and internals]] · Prev: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering|Enterprise Azure landing zones and layering]] · Next: [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|01 — Hands-on Azure labs]]

**In one sentence:** Terraform Core is a small graph and state engine that talks to standalone Go provider binaries over gRPC Protocol v6 via the Plugin Framework, while `.tf.json`, `TF_IN_AUTOMATION=1` CLI wrappers, and OpenTofu (MPL-2.0, `.tofu` shadowing, and client-side `encryption {}`) let you extend or swap the engine cleanly.

If you remember only one thing: providers are separate compiled Go executables speaking gRPC to Terraform Core, so understanding their Plugin Framework v6 interfaces, `~/.terraformrc` `dev_overrides` with `direct {}`, `TF_ACC=1` acceptance tests, and OpenTofu compatibility boundaries lets you debug any engine behavior without guessing.

> [!info] New to custom providers?
> Think of Terraform Core as an orchestra conductor and each provider binary as a specialist musician. The conductor knows tempo, ordering (the DAG), and the score (state), while the musician knows how to translate instructions into real Azure, Kubernetes, or internal REST API calls over the shared gRPC Protocol v6 sheet music.

## 1. Why Terraform uses gRPC plugins

Terraform Core itself contains almost zero cloud-specific logic. It parses HCL, constructs the directed acyclic graph (DAG), compares desired configuration with state, and prints the execution plan. Every cloud operation—creating an Azure Resource Group, reading a Key Vault secret, or validating an endpoint—runs inside a separate **provider** binary invoked by Core over **gRPC Protocol v6**.

Modern custom providers are built in Go against `github.com/hashicorp/terraform-plugin-framework` (the Terraform Plugin Framework), which replaced the legacy SDKv2. Because providers run as separate OS processes, you never fork Terraform Core to add a resource; you implement standard Go interfaces and declare the provider in `required_providers`.

```mermaid
flowchart LR
    CORE["Terraform or OpenTofu Core<br/>(HCL Parser, DAG, State Engine)"]
    GRPC["gRPC Protocol v6<br/>(Local Subprocess RPC)"]
    PROV["Custom Provider Binary<br/>(Plugin Framework v6)"]
    API["Target Platform API<br/>(Azure ARM, Internal REST, SaaS)"]
    CORE <-->|"Schema, Plan, Apply, Import"| GRPC
    GRPC <-->|"Metadata, Configure, CRUD, Functions"| PROV
    PROV <-->|"HTTPS / JSON / SDK Calls"| API
```

**Bad:** Writing a custom Go provider immediately because one new Azure preview property is missing from `azurerm`, or because you want to trigger a single webhook. You take on Go maintenance, GPG release signing, and schema migration debt for one small gap.

**Good:** Using `azapi_resource` for day-zero Azure Resource Manager (ARM) properties, `http` or `external` data sources for lightweight lookups, and building a custom Plugin Framework provider only when you own an internal platform API that needs full CRUD lifecycle management and drift detection.

> [!question]- Think first: Why build a custom Go provider instead of reaching for `azapi_resource` when one ARM property is missing?
> **Solution:** A custom provider adds ongoing Go maintenance, GPG release signing, and schema migration debt, so `azapi_resource` handles day-zero ARM gaps. A custom provider only pays off when you own an internal platform API that needs full CRUD lifecycle management and drift detection.

## 2. Provider, resource, data source, and function interfaces

Hafner stresses designing the provider's HCL contract—resource names, attributes, defaults, and import IDs—before writing Go code. Breaking changes in a provider major version disrupt every downstream root module far more severely than refactoring a child module.

| Component | Required Go interface methods | Primary responsibility |
|---|---|---|
| **Provider** | `Metadata`, `Schema`, `Configure`, `Resources`, `DataSources`, `Functions` | Reports provider type prefix/version, configures one reusable HTTP/SDK client in `ProviderData`, and registers constructors |
| **Resource** | `Metadata`, `Schema`, `Configure`, `Create`, `Read`, `Update`, `Delete`, `ImportState` | Manages full remote object lifecycle; `Read` refreshes state for drift, while `ImportState` adopts existing objects by ID |
| **Data source** | `Metadata`, `Schema`, `Configure`, `Read` | Performs read-only filtered lookups and writes attributes into state during plan/refresh; never mutates remote objects |
| **Function** (`>= 1.8`) | `Metadata`, `Definition`, `Run` | Executes pure stateless transforms over input parameters with no client access and no state storage |

Two details trip up first-time provider authors:

- **Reuse the client from `Configure`:** Build and authenticate your API client once inside `Provider.Configure`, assign it to `resp.ResourceData` and `resp.DataSourceData`, and read `req.ProviderData` inside each resource and data source. Rebuilding clients per CRUD call leaks connections and breaks rate limiting.
- **Provider-defined functions are pure:** Introduced in Terraform 1.8 and OpenTofu 1.8, functions such as the `local` provider's `provider::local::direxists("${path.module}/scripts/")` (the missing directory sibling to `fileexists()`) receive parameters in `Run` and return a value without touching `ProviderData` or state. Older Terraform binaries ignore provider functions during discovery and error only if a configuration invokes one.

```go
func (f IdentityFunction) Metadata(_ context.Context, _ function.MetadataRequest, resp *function.MetadataResponse) {
	resp.Name = "resource_id_parts"
}

func (f IdentityFunction) Definition(_ context.Context, _ function.DefinitionRequest, resp *function.DefinitionResponse) {
	resp.Definition = function.Definition{
		Summary:             "Parse an Azure resource ID",
		MarkdownDescription: "Extracts subscription and resource group segments from an ARM resource ID.",
		Parameters: []function.Parameter{
			function.StringParameter{
				Name:                "resource_id",
				MarkdownDescription: "Full Azure Resource Manager ID string.",
			},
		},
		Return: function.StringReturn{},
	}
}
```

> [!question]- Think first: Why must a provider build its API client once in `Configure` rather than inside each CRUD method?
> **Solution:** `Configure` runs once per provider instance and assigns the client to `ProviderData`, which resources and data sources then read from `req.ProviderData`. Rebuilding clients per call leaks connections and breaks rate limiting, whereas provider-defined functions are pure and never touch `ProviderData`.

## 3. Schemas, `tfsdk` tags, diagnostics, and `tflog`

In the Plugin Framework, the **schema** is the single source of truth for validation, CLI masking, defaults, and generated documentation. Every schema attribute declares whether users supply it (`Required` or `Optional`), whether the provider supplies it (`Computed`), and optional modifiers such as `Sensitive`, `Default` (for example `stringdefault.StaticString(...)`), `DeprecationMessage`, and `MarkdownDescription`.

Your Go model structs bind to that schema through `tfsdk:"..."` struct tags. During `Create`, `Read`, `Update`, and `PlanModifiers`, the framework passes three distinct views—**Config** (what the user wrote), **Plan** (computed target state), and **State** (prior persisted attributes)—and your code must check `IsUnknown()` and `IsNull()` before reading any field.

> [!warning] Production trap: unknown values and `log.Fatal`
> Treating an unknown plan-time value as a concrete string causes nil-pointer or conversion panics when a user wires an output from another resource. Likewise, never call Go's standard `log.Fatal` inside a provider—crashing the gRPC subprocess prevents Terraform from saving state updates and can leave newly created cloud resources orphaned outside state.

Instead of failing fast on the first validation error, accumulate every error into `resp.Diagnostics` using `AddAttributeError` so users fix all mistakes in one plan pass. For internal telemetry, use `tflog` (which automatically honors `TF_LOG=DEBUG|TRACE`) and mask secret fields before writing any log line.

```go
type PlatformEndpointModel struct {
	Name     types.String `tfsdk:"name"`
	Endpoint types.String `tfsdk:"endpoint"`
	ApiToken types.String `tfsdk:"api_token"`
}

func (p *PlatformProvider) Configure(ctx context.Context, req provider.ConfigureRequest, resp *provider.ConfigureResponse) {
	var data PlatformEndpointModel
	tflog.Debug(ctx, "Configuring platform provider client")
	resp.Diagnostics.Append(req.Config.Get(ctx, &data)...)

	if data.ApiToken.IsUnknown() {
		resp.Diagnostics.AddAttributeError(
			path.Root("api_token"),
			"Unknown API token",
			"Set api_token statically, via TF_VAR, or target the upstream token resource first.",
		)
	}

	token := os.Getenv("PLATFORM_API_TOKEN")
	if !data.ApiToken.IsNull() && !data.ApiToken.IsUnknown() {
		token = data.ApiToken.ValueString()
	}

	if token != "" {
		ctx = tflog.SetField(ctx, "platform_api_token", token)
		ctx = tflog.MaskFieldValuesWithFieldKeys(ctx, "platform_api_token")
	} else {
		resp.Diagnostics.AddAttributeError(
			path.Root("api_token"),
			"Missing API credentials",
			"Provide api_token in the provider block or set PLATFORM_API_TOKEN.",
		)
	}

	if resp.Diagnostics.HasError() {
		return
	}
}
```

## 4. Local development, `dev_overrides`, and acceptance tests

You do not need to publish a binary to test provider changes locally. Compile the provider into `$GOBIN` (or `$HOME/go/bin`) with `go install`, then point Terraform at that local directory through `~/.terraformrc`.

```hcl
provider_installation {
  dev_overrides {
    "example.com/platform/azureaddon" = "/home/you/go/bin"
  }

  # Required so every other provider still downloads from its registry
  direct {}
}
```

Notice the `direct {}` block directly below `dev_overrides {}`. That single line is load-bearing: if you omit `direct {}`, Terraform treats `dev_overrides` as an exclusive allowlist and refuses to download `azurerm`, `random`, or any other registry provider.

**Bad:** Adding `dev_overrides {}` without `direct {}` and wondering why `terraform plan` suddenly fails to find `hashicorp/azurerm`.

**Good:** Keeping `direct {}` inside `provider_installation {}`, verifying `go env GOBIN` matches the override path, and skipping `terraform init` during rapid edit-compile loops (Terraform warns you that dev overrides are active and runs your local binary directly).

Provider testing splits into two distinct tiers:

- **Unit tests (`Test*`):** Run fast in memory with `go test ./...` and test helper logic or provider-defined functions without creating cloud resources.
- **Acceptance tests (`TestAcc*`):** Gated behind `TF_ACC=1` so CI does not accidentally spend real cloud budget on every pull request. Internally, acceptance tests invoke `resource.Test` with `ProtoV6ProviderFactories`, pass inline HCL configs across multiple `TestStep` stages, and verify `ImportState: true` and `ImportStateVerify: true` against a disposable sandbox subscription.

```bash
go install .
TF_ACC=1 go test ./... -v -run TestAccPlatformEndpoint
```

> [!question]- Think first: You add a `dev_overrides` block to `~/.terraformrc` and every registry provider disappears. What is missing?
> **Solution:** `direct {}` inside `provider_installation`. Without it, Terraform treats `dev_overrides` as an exclusive allowlist and refuses to download `azurerm`, `random`, or any other registry provider.

## 5. Documentation, GPG signing, and GoReleaser publishing

Before tagging a release, run `go generate` to invoke **`tfplugindocs`**. The tool reads every `MarkdownDescription` field in your schemas and functions, merges hand-written snippets from `examples/`, and emits the exact Markdown reference pages displayed on the Terraform Registry and OpenTofu Registry.

Publishing binaries to either public registry requires cryptographic provenance:

1. **Generate a GPG RSA-4096 keypair:** Run `gpg --full-generate-key`, choose RSA and RSA with `4096` bits, and export `public.pem` and `private.pem`.
2. **Register the public key:** Upload `public.pem` in the Terraform Registry web UI (tied to your GitHub organization) or submit a registry registration pull request/issue in the OpenTofu Registry repository.
3. **Store signing secrets in CI:** Save `GPG_PRIVATE_KEY` and `PASSPHRASE` as encrypted GitHub Actions secrets.
4. **Tag a SemVer release (`v1.2.0`):** Push a semantic version tag so **GoReleaser** cross-compiles binaries for Linux, macOS, and Windows, generates the `SHA256SUMS` file, signs it with your GPG key (`SHA256SUMS.sig`), and publishes the GitHub Release that registry clients resolve against `~> 1.2` constraints.

## 6. Alternative interfaces: `.tf.json`, CLI wrappers, and CDKTF

Sometimes humans do not write `.tf` files directly—internal developer portals, compliance generators, or deployment orchestrators need to generate configuration or drive Terraform programmatically. Hafner Ch. 11 highlights three interfaces and their strict trade-offs:

- **`.tf.json` (generated configuration):** Every `.tf.json` (or `.tofu.json` for OpenTofu) file contains one JSON object whose top-level keys match HCL block names (`variable`, `provider`, `resource`, `data`, `output`). Because JSON cannot hold comments and has no native HCL expression grammar, comments rely on a `"//"` metadata key convention, expressions must be wrapped inside `"${...}"` strings, and repeatable blocks such as `provider` become JSON arrays even when only one block exists.

```json
{
  "//": "Generated by platform-portal; do not hand-edit.",
  "variable": {
    "subscription_id": {
      "type": "string"
    }
  },
  "provider": {
    "azurerm": [
      {
        "subscription_id": "${var.subscription_id}",
        "resource_provider_registrations": "core",
        "features": [{}]
      }
    ]
  },
  "resource": {
    "azurerm_resource_group": {
      "app": {
        "name": "rg-generated-prod-euwe",
        "location": "West Europe"
      }
    }
  }
}
```

- **CLI subprocess wrapper (`TF_IN_AUTOMATION=1` and `-json`):** Terraform offers no official Go or Python SDK for driving its core engine, so platforms such as Terragrunt, Atlantis, Spacelift, and custom wrappers invoke `terraform` or `tofu` as a subprocess. Setting `TF_IN_AUTOMATION=1` suppresses interactive prompts and noisy next-step hints, while `-json` switches output into either a single JSON document (`show`, `validate`, `output`) or streaming **JSONL** (one JSON object per line on `plan` and `apply`) where `@level == "error"` carries structured `diagnostic` details.

```python
import json
import os
import subprocess

env = {**os.environ, "TF_IN_AUTOMATION": "1", "TF_LOG": "ERROR"}
proc = subprocess.run(
    ["tofu", "plan", "-json", "-input=false"],
    env=env,
    capture_output=True,
    text=True,
    check=False,
)

for line in proc.stdout.splitlines():
    event = json.loads(line)
    if event.get("@level") == "error" and "diagnostic" in event:
        diag = event["diagnostic"]
        raise RuntimeError(f"{diag.get('summary')}: {diag.get('detail')}")
```

- **CDKTF (Cloud Development Kit for Terraform):** CDKTF let teams write TypeScript, Python, Java, C#, or Go and run `cdktf synth` to emit `.tf.json` for Terraform. However, CDKTF supports **Terraform only** (not OpenTofu), wrapping BSL-licensed Terraform `>= 1.6` inside commercial third-party products carries licensing restrictions, and HashiCorp **archived and deprecated CDKTF in late 2025**—treat it as end-of-life and avoid it for greenfield platforms.

> [!warning] Exam and production trap: `.tf.json` and `terraform fmt`
> `terraform fmt` formats `.tf` and `.tfvars` files only—it never formats `.tf.json`. Worse, if a generator or editor forgets `"${...}"` around a reference in JSON, Terraform treats it as a literal string rather than a dependency edge.

## 7. Terraform vs. OpenTofu: licensing, `.tofu` shadowing, and state encryption

In August 2023, HashiCorp relicensed Terraform starting at `1.6` from Mozilla Public License 2.0 (MPL-2.0) to the **Business Source License (BSL 1.1)**. After an open manifesto backed by more than 150 organizations and 750 developers went unanswered, the community forked Terraform `1.5.x` (the last MPL-2.0 release) under the Linux Foundation and shipped **OpenTofu 1.6.0**.

| Dimension | Terraform (`>= 1.6`) | OpenTofu (`>= 1.6`) |
|---|---|---|
| **License and governance** | BSL 1.1 (source-visible, free internal use, bars competing hosted/embedded products without a HashiCorp license) | MPL-2.0 under the Linux Foundation / CNCF ecosystem with public RFC governance |
| **Provider ecosystem** | Largely MPL-2.0 | Uses the same providers; `registry.opentofu.org` mirrors the ecosystem |
| **Package managers** | Homebrew and Linux distros froze OSS packages at `1.5.7` | Distributed natively by Homebrew, apt, apk, and major OSS repositories |
| **Migration compatibility** | Baseline | Drop-in superset for HCL and state; migrating Terraform → OpenTofu is easy, whereas OpenTofu → Terraform breaks once OpenTofu-only features are adopted |
| **`cloud` block** | `hostname` defaults to `app.terraform.io` | `hostname` is **required** (no vendor default) |
| **File shadowing** | Reads `.tf` / `.tf.json` and ignores `.tofu` | `.tofu` and `.tofu.json` **shadow** same-basename `.tf` files (`main.tofu` overrides `main.tf`) |
| **Provider functions** | Supported `>= 1.8` | Supported `>= 1.8` |
| **Client-side encryption** | Not supported natively in Community CLI | Native `encryption {}` block (`>= 1.7`) for state and plan files |
| **Platform tooling** | HCP Terraform and CDKTF (Terraform-only) | Supported by Spacelift, env0, Scalr, Atlantis, Terragrunt, and Digger |

Two OpenTofu capabilities merit special architectural attention:

- **`.tofu` shadowing for portable modules:** When an OpenTofu-only feature (such as client-side encryption or dynamic state backends) must live in the same module folder used by Terraform callers, place the OpenTofu version in `backend.tofu` alongside `backend.tf`. Terraform ignores `.tofu` completely, while OpenTofu ignores `backend.tf` whenever `backend.tofu` exists in the same directory.
- **Client-side state encryption (`>= 1.7`):** Even with Azure Storage server-side encryption enabled, anyone with `Storage Blob Data Reader` on your state container can download plaintext state JSON containing sensitive outputs and keys. OpenTofu adds a `terraform { encryption { ... } }` block that encrypts state and plan files client-side before upload using a `key_provider` (such as `pbkdf2`, Azure Key Vault, or AWS KMS) and an `aes_gcm` method.

When migrating an **existing plaintext state** to OpenTofu client-side encryption, OpenTofu initially refuses to read unencrypted state unless you provide a temporary `method "unencrypted"` inside `fallback {}` with `enforced = false`:

```hcl
terraform {
  required_version = ">= 1.7.0"

  encryption {
    key_provider "pbkdf2" "state_key" {
      passphrase = var.state_passphrase
    }

    method "aes_gcm" "state_aes" {
      keys = key_provider.pbkdf2.state_key
    }

    # Temporary migration method: remove once the state is encrypted
    method "unencrypted" "migration_fallback" {}

    state {
      method   = method.aes_gcm.state_aes
      enforced = false

      fallback {
        method = method.unencrypted.migration_fallback
      }
    }
  }
}

variable "state_passphrase" {
  type        = string
  description = "Passphrase used to derive the client-side state encryption key."
  sensitive   = true
}
```

Follow a strict four-step migration sequence: back up the existing state file (`tofu state pull > backup.tfstate`), add the `encryption {}` block above with `enforced = false`, run `tofu apply` (which reads plaintext via `fallback` and writes AES-GCM ciphertext back to `backend "azurerm"`), and immediately delete `method "unencrypted"`, delete `fallback {}`, and set `enforced = true` so plaintext state is rejected forever.

> [!question]- Think first: You enable `encryption {}` on an existing plaintext state behind `backend "azurerm"`. How do you avoid losing it?
> **Solution:** Back up the state first, temporarily attach a `method "unencrypted"` inside `fallback {}` with `enforced = false`, run `tofu apply` so OpenTofu reads plaintext and writes ciphertext, then delete the fallback and set `enforced = true` to lock the state to ciphertext-only access.

## 8. Dual-engine CI matrix and decision guide

If you publish internal Azure modules or want low switching costs between Terraform and OpenTofu, validate every pull request against both engines in CI. Because `terraform test` runs suites serially, split test folders with `-filter` or per-directory matrix jobs, pin exact versions via `.terraform-version` and `.opentofu-version` using **`tenv`**, and mark only upcoming prerelease cells with `continue-on-error: true`.

```yaml
jobs:
  dual-engine-validate:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        engine: [terraform, opentofu]
        include:
          - engine: terraform
            bin: terraform
            version: "1.11.4"
          - engine: opentofu
            bin: tofu
            version: "1.9.0"
    steps:
      - uses: actions/checkout@v4
      - uses: tofuutils/setup-tenv@v3
      - name: Install pinned engine
        run: tenv ${{ matrix.engine }} install ${{ matrix.version }} && tenv ${{ matrix.engine }} use ${{ matrix.version }}
      - name: Format, validate, and test
        run: |
          ${{ matrix.bin }} fmt -check -recursive
          ${{ matrix.bin }} init -backend=false
          ${{ matrix.bin }} validate
          ${{ matrix.bin }} test -filter=tests/unit.tftest.hcl
```

> [!tip] Expert corner
> Provider-defined functions (`>= 1.8`) and `.tofu` shadowing are helpful escape hatches, but remember that client-side `encryption {}` makes your state file unreadable by the HashiCorp Terraform CLI. Treat enabling state encryption as a deliberate one-way architecture commitment unless you plan a reverse fallback migration.

## Key takeaways

- Terraform Core orchestrates HCL, the DAG, and state while delegating cloud operations to standalone Go binaries speaking **gRPC Protocol v6** via the Terraform Plugin Framework.
- A provider implements `Metadata`, `Schema`, `Configure` (reusing one client in `ProviderData`), `Resources` (`Create`/`Read`/`Update`/`Delete`/`ImportState`), `DataSources` (`Read`), and optional stateless `Functions` (`>= 1.8`).
- Use `tfsdk:"..."` structs, guard `IsUnknown()` / `IsNull()` across Config/Plan/State views, accumulate errors in `resp.Diagnostics`, log exclusively through `tflog` with masked secret keys, and never call `log.Fatal`.
- Local development uses `~/.terraformrc` `dev_overrides` paired with `direct {}` (omitting `direct {}` blocks all registry providers) and acceptance tests gated on `TF_ACC=1`.
- Releases generate registry docs via `tfplugindocs`, sign checksums with GPG RSA-4096 keys, and publish multi-OS binaries with GoReleaser.
- Programmatic interfaces include `.tf.json` (generated configs only), CLI wrappers using `TF_IN_AUTOMATION=1` and `-json` JSONL streams, and CDKTF (Terraform-only and archived late 2025).
- OpenTofu runs under MPL-2.0, adds `.tofu` file shadowing for side-by-side compatibility, supports client-side `encryption {}` with a temporary `method "unencrypted"` migration fallback, and pairs cleanly with a dual-engine CI matrix.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/7** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

You add `dev_overrides` in `~/.terraformrc` to test a custom provider, and `terraform plan` immediately fails to locate `hashicorp/azurerm`. What caused this?

> [!success]- Show solution
> You omitted `direct {}` inside `provider_installation`. Without `direct {}`, Terraform disables registry lookups for every non-overridden provider.

### Question 2

Why should a Plugin Framework provider call `tflog.MaskFieldValuesWithFieldKeys` and avoid Go's standard `log.Fatal`?

> [!success]- Show solution
> `tflog` integrates with `TF_LOG` levels and scrubs masked secret fields from CI logs, whereas `log.Fatal` terminates the gRPC plugin mid-operation and risks leaving newly provisioned resources unrecorded in state.

### Question 3

Which Go interface method handles `terraform import` and declarative `import {}` blocks, and how do provider-defined functions differ from data sources?

> [!success]- Show solution
> `ImportState` adopts existing remote objects into state by ID. Provider-defined functions (`>= 1.8`) run pure stateless transforms in `Run` with no client access (`ProviderData`) or state persistence, whereas data sources call remote APIs in `Read` and store attributes in state.

### Question 4

You are building a deployment wrapper around `tofu` or `terraform` in Python. Which environment variable and flag give you clean, parseable streaming errors?

> [!success]- Show solution
> Set `TF_IN_AUTOMATION=1` and pass `-json` to `plan` or `apply` to receive JSONL events, then inspect lines where `@level == "error"` and read the `diagnostic` object (`summary` and `detail`).

### Question 5

Why is CDKTF no longer recommended for new multi-language IaC platforms?

> [!success]- Show solution
> HashiCorp archived and deprecated CDKTF in late 2025; additionally, it supports Terraform only (not OpenTofu) and carries BSL `>= 1.6` commercial hosting limits.

### Question 6

You enable OpenTofu client-side state `encryption {}` on an existing `azurerm` backend and `tofu plan` fails because the existing blob is plaintext. How do you migrate without losing state?

> [!success]- Show solution
> Back up the state first, temporarily add `method "unencrypted" "migration_fallback" {}`, attach it inside `state { fallback { ... } enforced = false }`, run `tofu apply` to encrypt the state in place, and then delete the unencrypted fallback and set `enforced = true`.

### Question 7

A module folder must work for both Terraform and OpenTofu callers, but OpenTofu needs an encryption block in its backend configuration. How does `.tofu` shadowing solve this?

> [!success]- Show solution
> Place the OpenTofu backend configuration in `backend.tofu` next to `backend.tf`. Terraform ignores `.tofu` files entirely, while OpenTofu shadows `backend.tf` whenever a same-basename `.tofu` file exists, so both engines read their own version from the same directory.

**Next chapter:** [[DevOps/Terraform/08_Practice_And_Reference/01_Hands_On_Azure_Labs|01 — Hands-on Azure labs]] — work through eight progressive Azure sandbox labs from your first `apply` to a three-layer production capstone.
