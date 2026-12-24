---
tags: [terraform, opentofu, providers, plugin-framework, protocol-v6, go, grpc, mux, iac, devops, learning, theme-7]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Robert Hafner, Terraform in Depth (Manning, 2025), Ch. 12 (custom providers)"
  - "D. L. Parnas (1972). On the Criteria to Be Used in Decomposing Systems into Modules. Communications of the ACM 15(12), 1053–1058. https://doi.org/10.1145/361598.361623"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). Testing Idempotence for Infrastructure as Code. ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19"
  - "M. Thomson and C. Benfield (2022). HTTP/2 (RFC 9113). https://doi.org/10.17487/RFC9113"
  - "https://developer.hashicorp.com/terraform/plugin/framework"
  - "https://developer.hashicorp.com/terraform/plugin/framework/migrating"
  - "https://developer.hashicorp.com/terraform/plugin/testing"
  - "https://opentofu.org/docs/"
---

# 03. Building custom providers with Terraform Plugin Framework and Protocol v6

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 7 — Enterprise Scale and Internals|Theme 7 — Enterprise Scale and Internals]] · Prev: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/02_Custom_Providers_Alternative_Interfaces_And_OpenTofu|02 — Custom providers, alternative interfaces, and OpenTofu]] · Next: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/04_OpenTofu_Deep_Dive_State_Encryption_Provider_For_Each_And_Migration|04 — OpenTofu deep dive: state encryption, provider for_each, and migration]]

> [!abstract] Abstract
> Terraform and OpenTofu Core execute a graph of resource nodes and delegate every lifecycle transition to provider plugins that run as separate processes and speak the Plugin Protocol over gRPC transported by HTTP/2. Parnas's criterion for modular decomposition—information hiding behind narrow interfaces—predicts that provider binaries can evolve independently of the engine only when the schema and RPC contract are explicit and versioned [2], while HTTP/2 multiplexing provides the transport foundation for that process boundary [4]. Cross-provider idempotence research shows that correctness depends on every `Read`, `Plan`, and `Apply` transition reaching a fixed point under repeated reconciliation [3]. This chapter walks through Protocol v5 versus v6, the Go Plugin Framework implementation of a full provider with plan modifiers, validators, write-only attributes, state upgraders, and imports, zero-downtime migration with `terraform-plugin-mux`, and the acceptance-test and release pipeline required to publish to both the Terraform and OpenTofu registries [1], [5].

**In one sentence:** A custom provider is a Go binary that declares a schema and implements CRUD, planning, validation, import, upgrade, ephemeral, and function RPCs over gRPC Protocol v6, and the Plugin Framework turns that contract into strongly typed Go with explicit null and unknown semantics.

**If you remember only one thing:** **unknown** means "the engine will learn this value during apply," **null** means "absent," and a plan modifier is the only legal place to decide whether an unknown value may be copied from prior state or must force replacement—getting those three states wrong is the root cause of most provider bugs.

> [!info] New to custom providers?
> Think of Terraform Core as a restaurant maître d' who only takes orders and tracks tables, while each provider is a kitchen line cook who knows the recipes. The maître d' never touches the stove; it sends typed tickets (`PlanResourceChange`, `ApplyResourceChange`) over a narrow service window (the gRPC protocol) and expects dishes to come back with the exact plated state it recorded.

## 1. The provider process boundary and Protocol v5 versus v6

Terraform Core discovers provider binaries through the registry or a filesystem mirror, launches each one via HashiCorp's `go-plugin` library, and completes a handshake in which the binary prints a magic cookie and a listening address on stdout. Every subsequent interaction is a protobuf-encoded gRPC call multiplexed over a single HTTP/2 connection, which RFC 9113 specifies as frames carrying concurrent streams on one TCP connection [4]. The wire protocol is versioned independently of engine releases, and the engine negotiates the highest protocol both sides implement.

Protocol v5 (`tfprotov5`) is the SDKv2-era contract and remains supported because hundreds of community providers still depend on it. Protocol v6 (`tfprotov6`) is the native target of the Plugin Framework and adds ephemeral resources and provider-defined functions to the same service surface. The shared RPC names are `GetProviderSchema`, `ValidateResourceConfig`, `PlanResourceChange`, `ApplyResourceChange`, `ReadResource`, `ImportResourceState`, `UpgradeResourceState`, `OpenEphemeralResource`, `RenewEphemeralResource`, `CloseEphemeralResource`, and `CallFunction`.

*Table 1: Plugin Protocol v5 versus Protocol v6 capability comparison.*

| Capability | Protocol v5 (`tfprotov5`) | Protocol v6 (`tfprotov6`) |
|---|---|---|
| Primary Go library | `terraform-plugin-sdk/v2` (legacy) | `terraform-plugin-framework` (current) |
| Plan modifiers and typed unknowns | Limited, map-based | First-class `tfsdk` + `types` |
| Write-only attributes | Not supported natively | Supported (`WriteOnly: true`) |
| Ephemeral resources | Not available | `Open`/`Renew`/`Close` RPCs |
| Provider-defined functions | Not available | `CallFunction` RPC |
| Recommended for new code | No | Yes |

Figure 1 traces the request sequence of a single resource reconciliation across the gRPC boundary.

```mermaid
sequenceDiagram
    participant Core as "Terraform Core (plan and apply)"
    participant RPC as "gRPC over HTTP/2 (Protocol v6)"
    participant Prov as "Provider binary (Plugin Framework)"
    participant API as "Target platform API"
    Core->>RPC: GetProviderSchema
    RPC->>Prov: Schema and type definitions
    Prov-->>Core: Provider, resource, data source, function schemas
    Core->>RPC: ValidateResourceConfig
    RPC->>Prov: Attribute validators
    Core->>RPC: PlanResourceChange
    RPC->>Prov: ModifyPlan (modifiers resolve unknowns)
    Prov-->>Core: Planned new state and RequiresReplace
    Core->>RPC: ApplyResourceChange
    RPC->>Prov: Create / Update (SDK calls API)
    Prov->>API: HTTP request with idempotency token
    API-->>Prov: Created resource JSON
    Prov-->>Core: New state and diagnostics
    Core->>RPC: ReadResource (refresh)
    RPC->>Prov: Read (drift detection)
    Prov-->>Core: Refreshed state or null if deleted
```

*Figure 1: Protocol v6 resource reconciliation sequence showing schema fetch, validation, planning with plan modifiers, apply, and refresh.*

The cost of the process boundary is negligible compared to cloud API latency: a local gRPC round trip takes single-digit milliseconds, whereas a cloud control-plane call takes hundreds of milliseconds to seconds. Provider performance is therefore dominated by API call count and pagination, not protocol serialization.

## 2. Scaffolding a Plugin Framework provider in Go

The Plugin Framework is the supported way to author new providers [6]. A provider module has a `main.go` that serves the implementation, a `provider.go` implementing `provider.Provider`, and one file per resource. The framework wraps CRUD methods in request/response envelopes while keeping user code strongly typed, and the interface requires `Metadata`, `Schema`, `Configure`, `Resources`, `DataSources`, `Functions`, plus optional `EphemeralResources`.

```go
// main.go
package main

import (
	"context"
	"log"

	"github.com/hashicorp/terraform-plugin-framework/providerserver"
)

func main() {
	opts := providerserver.ServeOpts{Address: "registry.opentofu.org/acme/widgetcx"}
	if err := providerserver.Serve(context.Background(), NewWidgetProvider, opts); err != nil {
		log.Fatal(err)
	}
}
```

The `Address` string must match the registry namespace and provider type declared in `required_providers`. During local development, `~/.terraformrc` maps `"acme/widgetcx"` to a prebuilt binary directory through `dev_overrides` with `direct {}` fallback; with overrides active you run `terraform plan` directly instead of `terraform init`.

## 3. Provider schema, configuration, and typed framework resources

The provider schema declares only configuration inputs such as endpoints and credentials; it should not encode resource state. `Configure` receives those values as `tfsdk.Config`, converts them into a typed Go struct, builds an HTTP client, and stores it in `resp.ResourceData` or on a shared client field so every resource can retrieve it.

```go
package provider

import (
	"context"

	"github.com/hashicorp/terraform-plugin-framework/provider"
	"github.com/hashicorp/terraform-plugin-framework/provider/schema"
	"github.com/hashicorp/terraform-plugin-framework/resource"
	"github.com/hashicorp/terraform-plugin-framework/types"
)

type WidgetProvider struct{ version string }
type providerModel struct {
	Endpoint types.String `tfsdk:"endpoint"`
	Token    types.String `tfsdk:"token"`
}

func NewWidgetProvider() provider.Provider { return &WidgetProvider{version: "dev"} }

func (p *WidgetProvider) Metadata(_ context.Context, _ provider.MetadataRequest, resp *provider.MetadataResponse) {
	resp.TypeName, resp.Version = "widgetcx", p.version
}

func (p *WidgetProvider) Schema(_ context.Context, _ provider.SchemaRequest, resp *provider.SchemaResponse) {
	resp.Schema = schema.Schema{Attributes: map[string]schema.Attribute{
		"endpoint": schema.StringAttribute{Required: true},
		"token":    schema.StringAttribute{Optional: true, Sensitive: true},
	}}
}

func (p *WidgetProvider) Configure(ctx context.Context, req provider.ConfigureRequest, resp *provider.ConfigureResponse) {
	var cfg providerModel
	resp.Diagnostics.Append(req.Config.Get(ctx, &cfg)...)
	if resp.Diagnostics.HasError() { return }
	client := NewAPIClient(cfg.Endpoint.ValueString(), cfg.Token.ValueString())
	resp.ResourceData, resp.DataSourceData = client, client
}

func (p *WidgetProvider) Resources(_ context.Context) []func() resource.Resource {
	return []func() resource.Resource{NewWidgetResource}
}
// DataSources, Functions, and EphemeralResources return their own factories.
```

Every attribute in the resource schema maps to a concrete `types` value. `types.String` is not a `string`: it carries a state flag inside it. The three states are **value** (`ValueString()` returns the bytes), **null** (`IsNull()` true, meaning absent or unset), and **unknown** (`IsUnknown()` true, meaning not yet computed, expected from the API during apply). Treating `ValueString()` on an unknown value as an empty string silently corrupts plans.

```go
type widgetModel struct {
	ID     types.String `tfsdk:"id"`
	Name   types.String `tfsdk:"name"`
	Size   types.Int64  `tfsdk:"size"`
	Region types.String `tfsdk:"region"`
	Tags   types.List   `tfsdk:"tags"`
	ETag   types.String `tfsdk:"etag"`
}
```

*Table 2: SDKv2 versus Plugin Framework authoring model.*

| Concern | SDKv2 (`helper/schema`) | Plugin Framework |
|---|---|---|
| Schema declaration | `Schema` maps with `Type: schema.TypeString`, `Computed`, `ForceNew` | Typed `schema.Schema` with attribute objects |
| Value model | `map[string]interface{}` and `d.Get`/`d.Set` | Generated struct with `types.*` |
| Plan-time decisions | `CustomizeDiff` | `PlanModifier` per attribute or resource |
| Unknown handling | Inferred and often stringified | Explicit `IsUnknown()` guard |

> [!question]- Think first: a provider computes `etag` server-side, but after the first apply every `plan` shows `etag = (known after apply)` and the resource is never updated. What went wrong?
> **Solution:** The `etag` attribute is `Computed` with no plan modifier, so the framework marks it unknown at plan time even though the provider could preserve the prior value. Adding `stringplanmodifier.UseStateForUnknown()` copies the prior state value into the plan, eliminating the perpetual diff. This is safe only when the attribute truly cannot change without another attribute changing.

## 4. Full CRUD lifecycle, plan modifiers, and idempotence

The resource interface requires `Metadata`, `Schema`, `Create`, `Read`, `Update`, and `Delete`, plus optional interfaces for import, downgrade/upgrade, and configuration validation. Idempotence is defined as applying the same configuration twice produces no additional plan changes; Hummer et al. formalize this as a fixed point of the reconciliation function [3]:

$$\text{Plan}(S', C) = \varnothing \quad \text{where } S' = \text{Read}(\text{Apply}(P, C))$$

Here $C$ is configuration, $P$ is the planned state, $S'$ is the refreshed post-apply state, and $\varnothing$ denotes an empty change set. The provider achieves that fixed point by reading remote state back into the response model in `Create` and `Update` and by preserving computed values during planning.

```go
func (r *widgetResource) Schema(_ context.Context, _ resource.SchemaRequest, resp *resource.SchemaResponse) {
	resp.Schema = schema.Schema{
		Attributes: map[string]schema.Attribute{
			"id": schema.StringAttribute{
				Computed:      true,
				PlanModifiers: []planmodifier.String{stringplanmodifier.UseStateForUnknown()},
			},
			"name":   schema.StringAttribute{Required: true},
			"size":   schema.Int64Attribute{Optional: true, Computed: true, Default: int64default.StaticInt64(1)},
			"region": schema.StringAttribute{Required: true, PlanModifiers: []planmodifier.String{stringplanmodifier.RequiresReplace()}},
			"etag":   schema.StringAttribute{Computed: true, PlanModifiers: []planmodifier.String{stringplanmodifier.UseStateForUnknown()}},
		},
	}
}
```

`Create` reads the plan, calls the API, and writes returned attributes into `resp.State` with `resp.State.Set(ctx, &model)`. `Read` is the drift detector: it fetches the remote object, and if the API returns 404 it calls `resp.State.RemoveResource(ctx)` so the engine schedules recreation. `Update` computes the diff or simply sends the desired representation and reads back the server response. `Delete` is best-effort idempotent; treating 404 as success prevents failures when an object was deleted out of band.

```go
func (r *widgetResource) Create(ctx context.Context, req resource.CreateRequest, resp *resource.CreateResponse) {
	var plan widgetModel
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	client := req.ProviderData.(*APIClient)
	w, err := client.CreateWidget(ctx, CreateWidgetInput{
		Name: plan.Name.ValueString(), Size: plan.Size.ValueInt64(), Region: plan.Region.ValueString(),
	})
	if err != nil {
		resp.Diagnostics.AddError("widget creation failed", err.Error())
		return
	}
	plan.ID, plan.ETag = types.StringValue(w.ID), types.StringValue(w.ETag)
	resp.Diagnostics.Append(resp.State.Set(ctx, &plan)...)
}

func (r *widgetResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
	var state widgetModel
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	w, err := req.ProviderData.(*APIClient).GetWidget(ctx, state.ID.ValueString())
	if IsNotFound(err) {
		resp.State.RemoveResource(ctx)
		return
	}
	if err != nil {
		resp.Diagnostics.AddError("widget read failed", err.Error())
		return
	}
	state.ETag, state.Size = types.StringValue(w.ETag), types.Int64Value(w.Size)
	resp.Diagnostics.Append(resp.State.Set(ctx, &state)...)
}

func (r *widgetResource) Update(ctx context.Context, req resource.UpdateRequest, resp *resource.UpdateResponse) {
	var plan widgetModel
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	w, err := req.ProviderData.(*APIClient).UpdateWidget(ctx, plan.ID.ValueString(), CreateWidgetInput{
		Name: plan.Name.ValueString(), Size: plan.Size.ValueInt64(), Region: plan.Region.ValueString(),
	})
	if err != nil {
		resp.Diagnostics.AddError("widget update failed", err.Error())
		return
	}
	plan.ETag = types.StringValue(w.ETag)
	resp.Diagnostics.Append(resp.State.Set(ctx, &plan)...)
}

func (r *widgetResource) Delete(ctx context.Context, req resource.DeleteRequest, resp *resource.DeleteResponse) {
	var state widgetModel
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	if err := req.ProviderData.(*APIClient).DeleteWidget(ctx, state.ID.ValueString()); err != nil && !IsNotFound(err) {
		resp.Diagnostics.AddError("widget delete failed", err.Error())
	}
}

func (r *widgetResource) ImportState(ctx context.Context, req resource.ImportStateRequest, resp *resource.ImportStateResponse) {
	resource.ImportStatePassthroughID(ctx, path.Root("id"), req, resp)
}
```

For complex decisions the provider implements a custom `ModifyPlan` on the resource itself. The method can mark attributes unknown conditionally, reject incompatible combinations with diagnostics, or emit warnings before any API call occurs.

```go
func (r *widgetResource) ModifyPlan(ctx context.Context, req resource.ModifyPlanRequest, resp *resource.ModifyPlanResponse) {
	if req.Plan.Raw.IsNull() || req.State.Raw.IsNull() {
		return // destroy or create plan: nothing to adjust from prior state
	}
	var plan, state widgetModel
	resp.Diagnostics.Append(req.Plan.Get(ctx, &plan)...)
	resp.Diagnostics.Append(req.State.Get(ctx, &state)...)
	if !plan.Size.Equal(state.Size) && !plan.Size.IsUnknown() {
		plan.ETag = types.StringUnknown()
		resp.Diagnostics.Append(resp.Plan.Set(ctx, &plan)...)
	}
}
```

*Table 3: Plan modifier catalog for the Plugin Framework.*

| Modifier | Behavior | When to use |
|---|---|---|
| `stringplanmodifier.UseStateForUnknown()` | Copy prior value instead of unknown | Server-generated computed IDs and ETags |
| `stringplanmodifier.RequiresReplace()` | Force destroy and recreate on change | Immutable identity or region fields |
| `stringplanmodifier.RequiresReplaceIf(...)` | Conditional replacement | Field mutable in some states only |
| `int64planmodifier.UseStateForUnknown()` | Preserve numeric computed value | Counters or normalized sizes |
| Custom `planmodifier.String` | Arbitrary plan inspection | Normalize case or compute derived fields |

> [!question]- Think first: why is `RequiresReplace` on a mutable attribute an availability bug, and how do you verify the right attribute is the one marked?
> **Solution:** Marking a mutable field as `RequiresReplace` deletes a live resource every time the field changes, causing downtime. Verify by planning a single-field change in acceptance tests or review and confirming `must be replaced` appears only on immutable identity fields, and prefer `RequiresReplaceIf` when mutability depends on state.

The most dangerous plan modifier is one that looks conservative but forces replacement on a field users change frequently, such as a tag or display name. Always confirm replacement behavior in a plan-only test before shipping.

> [!warning] Production / exam trap
> Never return `types.StringValue("")` for a computed attribute when the API omitted it. The engine records the empty string as a stable known value, so after the next refresh a `null` remote value produces a diff loop. Use `types.StringNull()` for absent values and `types.StringUnknown()` only while the value is genuinely pending.

## 5. Validators, write-only attributes, state upgraders, and import

Validators run during `ValidateResourceConfig`, before any credentials are used or plan is finalized, so malformed input fails fast and cheap. Framework validators implement `ValidateString`, `ValidateInt64`, or `ValidateList` and return `validator.StringResponse` diagnostics. Cross-attribute constraints are expressed either with `stringvalidator.ConflictsWith(path.MatchRoot("other"))` or by implementing `resource.ConfigValidators` on the resource.

```go
"region": schema.StringAttribute{
	Required:   true,
	Validators: []validator.String{stringvalidator.OneOf("eastus", "westeurope", "southeastasia")},
},
"name": schema.StringAttribute{
	Required:   true,
	Validators: []validator.String{stringvalidator.AlsoRequires(path.MatchRoot("region"))},
},
"admin_password": schema.StringAttribute{Optional: true, WriteOnly: true, Sensitive: true},
// Write-only values are never persisted; the provider can read them from plan or config during Create/Update.
```

Write-only attributes, declared with `WriteOnly: true` in the schema, accept configuration such as passwords or short-lived API tokens and are deliberately never persisted in state or plan artifacts. Terraform 1.11 and OpenTofu 1.11 introduced them for the framework; the provider reads the value from the plan during `Create` or `Update`, sends it to the API, and the engine drops it afterward. Write-only values cannot be computed, cannot be used in `Outputs`, and are not available in `Read`.

Schema evolution is handled by `ResourceWithUpgradeState`. Each time the schema breaks compatibility—renaming an attribute, changing its type, splitting a composite ID—the provider increments `Schema.Version` and registers an upgrade function from the previous version. The upgrade function receives raw prior state JSON and returns the migrated state, so users never have to `terraform state rm` and re-import.

```go
func (r *widgetResource) UpgradeState(_ context.Context) map[int64]resource.StateUpgrader {
	return map[int64]resource.StateUpgrader{
		0: {
			PriorSchema: &v0WidgetSchema,
			StateUpgrader: func(ctx context.Context, req resource.UpgradeStateRequest, resp *resource.UpgradeStateResponse) {
				var old v0WidgetModel
				resp.Diagnostics.Append(req.State.Get(ctx, &old)...)
				next := widgetModel{
					ID: old.ID, Name: old.Name, Size: types.Int64Value(1),
					Region: types.StringValue("eastus"), ETag: types.StringNull(),
				}
				resp.Diagnostics.Append(resp.State.Set(ctx, &next)...)
			},
		},
	}
}
```

Import relies on the provider's `ImportState` method. `resource.ImportStatePassthroughID` copies the user-supplied identifier into a chosen attribute path and is sufficient when the API identifier maps directly to one state field; composite identifiers either split on a delimiter or trigger a `Read` that populates the remaining fields. After import, the engine immediately calls `Read`, so a minimal state containing only `id` is enough.

> [!question]- Think first: a provider renames attribute `disk_size` to `size` in schema version 2. What happens to existing state if `UpgradeResourceState` is omitted?
> **Solution:** The old state stores `disk_size`, which is no longer in the schema; the framework emits an invalid-state error or silently drops the field, causing an unintended replacement. An explicit upgrader copying `disk_size` into `size` guarantees a no-op plan after upgrade.

## 6. Zero-downtime migration with terraform-plugin-mux

Large providers such as AzureRM and AWS cannot be rewritten in the framework overnight. `terraform-plugin-mux` serves two or more provider servers behind one Protocol v6 mux server, routing each resource type by type name to whichever implementation owns it. Legacy SDKv2 resources are adapted to Protocol v6 with `tf5to6server`, which wraps a `*schema.Provider` into a `tfprotov6.ProviderServer`; the framework provider already speaks v6.

```mermaid
flowchart TB
    CORE["Terraform or OpenTofu Core"] -->|"Protocol v6 gRPC"| MUX["tf6muxserver.NewMuxServer"]
    MUX --> R1["SDKv2 provider (legacy)"]
    MUX --> R2["Plugin Framework provider (new)"]
    R1 -->|"tf5to6server adapter"| A1["acme_widget_legacy"]
    R1 --> A2["acme_bucket"]
    R2 --> B1["acme_widget"]
    R2 --> B2["acme_network"]
    R2 --> B3["acme_ephemeral_token"]
```

*Figure 2: `tf6muxserver` architecture routing Protocol v6 requests to SDKv2 and Plugin Framework providers behind a single provider address.*

```go
// main.go - muxed provider
package main

import (
	"context"
	"log"

	"github.com/hashicorp/terraform-plugin-framework/providerserver"
	"github.com/hashicorp/terraform-plugin-go/tfprotov6"
	"github.com/hashicorp/terraform-plugin-go/tfprotov6/tf6server"
	"github.com/hashicorp/terraform-plugin-mux/tf5to6server"
	"github.com/hashicorp/terraform-plugin-mux/tf6muxserver"
	"github.com/acme/tf-provider-widgetcx/internal/frameworkprovider"
	"github.com/acme/tf-provider-widgetcx/internal/sdkprovider"
)


func main() {
	ctx := context.Background()
	upgraded, err := tf5to6server.UpgradeServer(ctx, sdkprovider.New("dev").GRPCProvider)
	if err != nil { log.Fatal(err) }
	fw, err := providerserver.NewProtocol6WithError(frameworkprovider.New("dev"))()
	if err != nil { log.Fatal(err) }
	s5 := func() tfprotov6.ProviderServer { return upgraded }
	s6 := func() tfprotov6.ProviderServer { return fw }
	mux, err := tf6muxserver.NewMuxServer(ctx, s5, s6)
	if err != nil { log.Fatal(err) }
	log.Fatal(tf6server.Serve("registry.opentofu.org/acme/widgetcx", mux.ProviderServer))
}
```

Migration rules keep the cutover safe. Only one server may register a given type name, so an SDKv2 resource must leave the legacy `ResourcesMap` in the same release its framework replacement appears. The replacement must reproduce the SDKv2 schema version, state representation, and import format exactly or existing state fails to decode. Run acceptance tests against both implementations before deleting legacy code; Parnas's information-hiding principle holds because the mux preserves one stable external interface while internals change incrementally [2].

```hcl
# Bad: acme_widget registered in both servers -> duplicate type error at startup
# Good: remove it from the SDKv2 map in the same release that adds NewWidgetResource
```

## 7. Acceptance testing, documentation generation, and dual-registry publishing

Acceptance tests exercise real API calls and are the only credible proof that a provider is idempotent and importable [7]. `terraform-plugin-testing` drives the CLI against a temporary working directory and skips tests unless `TF_ACC=1`, keeping `go test ./...` offline-safe. Each `resource.Test` declares `TestStep` blocks, with `ConfigStateChecks` replacing legacy `Check` functions with typed state assertions.

```go
func TestAccWidget_Basic(t *testing.T) {
	resource.Test(t, resource.TestCase{
		PreCheck:                 func() { testAccPreCheck(t) },
		ProtoV6ProviderFactories: testAccProtoV6ProviderFactories,
		Steps: []resource.TestStep{
			{
				Config: testAccWidgetConfig("alpha", 2, "eastus"),
				ConfigStateChecks: []statecheck.StateCheck{
					statecheck.ExpectKnownValue("acme_widget.this", tfjsonpath.New("name"), knownvalue.StringExact("alpha")),
					statecheck.ExpectKnownValue("acme_widget.this", tfjsonpath.New("etag"), knownvalue.NotNull()),
				},
			},
			{ResourceName: "acme_widget.this", ImportState: true, ImportStateVerify: true},
			{Config: testAccWidgetConfig("beta", 4, "eastus"), PlanOnly: true, ExpectNonEmptyPlan: true},
		},
	})
}

func testAccWidgetConfig(name string, size int, region string) string {
	return fmt.Sprintf(`provider "widgetcx" { endpoint = "https://api.example.test" }
resource "widgetcx" "this" { name = %q, size = %d, region = %q }`, name, size, region)
}
```

Sweepers clean up resources leaked by failed or interrupted test runs. A sweeper registered with `resource.AddTestSweepers` lists remote objects by a test prefix and deletes them, and runs with `go test -sweep=region ./...` in CI cleanup jobs.

Documentation is generated from schema descriptions with `tfplugindocs generate`, which emits `docs/resources/*.md` and `docs/index.md`. GoReleaser builds linux, darwin, and windows binaries on amd64 and arm64, zips them per platform, and signs `SHA256SUMS` with a GPG key for registry verification. The same GitHub release serves both registries: Terraform Registry consumes the `terraform-provider-<name>` convention, while OpenTofu Registry ingests the repository manifest and mirrors it under `registry.opentofu.org/<namespace>/<type>`.

A minimal `.goreleaser.yml` sets `goos: [linux, darwin, windows]`, `goarch: [amd64, arm64]`, zip archives, a SHA256 checksum named `{{ .ProjectName }}_{{ .Version }}_SHA256SUMS`, a `signs` entry running `gpg --detach-sign` with the maintainer fingerprint, and `release: {draft: true}`. Release automation must run `tfplugindocs`, `golangci-lint`, unit tests, and the acceptance suite against an ephemeral cloud account before tagging; documentation drift is otherwise common and users file schema bugs against stale docs.

> [!tip] Expert corner
> Set `TF_ACC_TERRAFORM_PATH` or `TF_ACC_TOFU_PATH` to pin the CLI used by acceptance tests, and run the suite against both binaries in CI. A provider can pass under Terraform while failing under OpenTofu if it relies on Terraform-only protocol extensions or CLI flags, so dual-engine acceptance is the cheapest compatibility gate for registry publication.

Registry neutrality is enforced by the protocol design, not by provider code [8]. Because the binary never imports either engine's CLI packages, publication differences are metadata only.

> [!important] Registry neutrality
> `providerserver.Serve` and `tf6server.Serve` require only a registry address string; the provider binary has no dependency on either engine. Publishing the same GoReleaser artifacts to both registries is therefore a metadata exercise, not a code fork.

A provider violates the idempotence invariant when `Read` omits computed attributes, forces an unknown without cause, or ignores API normalization such as lowercasing a name. The framework cannot enforce this for the author; final acceptance steps with `ExpectNonEmptyPlan` false are the practical check.

> [!question]- Think first: a read function fills `tags` with `types.ListValueMust(types.StringType, nil)` when the API returns no tags. Is that null or empty?
> **Solution:** It is an empty list, not null. If configuration omitted `tags`, the plan holds null and refresh writes empty, producing a diff. Compare `IsNull()` on the config and return null when the API omits the field.

## Key takeaways

- Providers are separate Go binaries speaking gRPC over HTTP/2; Protocol v6 is the current contract and adds ephemeral resources, write-only attributes, and functions over v5.
- The Plugin Framework replaces map-based SDKv2 state with typed `types.*` values whose null, unknown, and known states must be handled explicitly.
- Plan modifiers decide how unknown values resolve at plan time; `UseStateForUnknown` and `RequiresReplace` cover most cases, and `ModifyPlan` handles conditional logic.
- Validators fail fast during `ValidateResourceConfig`; write-only attributes keep secrets out of state and plans; state upgraders migrate existing state without re-import.
- `terraform-plugin-mux` with `tf5to6server` migrates an SDKv2 provider resource by resource behind one Protocol v6 address, provided type names are never duplicated.
- `tfplugindocs`, GPG-signed GoReleaser artifacts, and `terraform-plugin-testing` (state checks, import verification, sweepers) prove quality and let one release serve both registries.

## Chapter exam

**Question 1 (debugging).** After changing a user-supplied `name` from lowercase to mixed case, every `terraform plan` shows a diff that reapplies the same value. What framework mechanism is missing?

> [!success]- Show solution
> **Answer:** A plan-time normalization in `ModifyPlan` or semantic equality on the attribute.
>
> **Why:** The API lowercases the value while configuration keeps mixed case; without predicting the normalization in `ModifyPlan`, the planned value never equals the refreshed state.

**Question 2 (code).** Which plan modifier should a computed `etag` attribute use, and what is the safety condition?

> [!success]- Show solution
> **Answer:** `stringplanmodifier.UseStateForUnknown()`.
>
> **Why:** It copies prior state into the plan for computed values and is only safe when the value cannot change unless another attribute also changes; otherwise it hides a real update until refresh.

**Question 3 (architecture).** A team wants to add a framework resource to an existing SDKv2 provider without breaking users. What are the three non-negotiable migration constraints?

> [!success]- Show solution
> **Answer:** One server per type name, schema and state compatibility for migrated resources, and both served through `tf6muxserver` with `tf5to6server`.
>
> **Why:** Duplicate type registrations fail at startup; state decoding and import format must match the legacy schema; the mux keeps one provider address so lockfiles and modules do not change.

**Question 4 (security).** Why are write-only attributes preferable to `Sensitive: true` for a database admin password used only at creation time?

> [!success]- Show solution
> **Answer:** Write-only values are excluded from state and plan artifacts entirely, while sensitive values are merely redacted in CLI output and still stored in state.
>
> **Why:** State is persisted in backends and shared with teammates; redaction only affects display. The secret must still be supplied on every apply that needs it.

**Question 5 (testing).** An acceptance test passes `plan` but `ImportStateVerify: true` fails with a diff on `etag`. What is the root cause?

> [!success]- Show solution
> **Answer:** The subsequent `Read` does not populate `etag` after import, or the attribute is computed and never written in `Read`.
>
> **Why:** `ImportStateVerify` compares refreshed imported state against pre-import state; every computed attribute must be populated by `Read` for the two states to match.

**Question 6 (protocol).** Why can the same provider binary be published to both registries without code changes?

> [!success]- Show solution
> **Answer:** The binary speaks the engine-neutral gRPC protocol and receives only a registry address string; neither engine is imported into the provider.
>
> **Why:** Terraform and OpenTofu negotiate Protocol v6 independently of the registry; publication differs only in repository metadata and naming conventions.

**Question 7 (design).** A provider's `Read` returns an error when the remote resource is missing. Explain the production impact and the fix.

> [!success]- Show solution
> **Answer:** The plan fails instead of planning recreation; detect the not-found condition and call `resp.State.RemoveResource(ctx)`.
>
> **Why:** Drift detection relies on `Read` reporting absence as state removal; returning an error blocks every plan and forces manual state surgery.

**Pass bar:** score at least 6 of 7. If you missed more than one question on plan modifiers or the mux migration, revisit sections 4 and 6 and log your result in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

1. HashiCorp. *Terraform Plugin Framework Documentation*. https://developer.hashicorp.com/terraform/plugin/framework
2. D. L. Parnas (1972). *On the Criteria to Be Used in Decomposing Systems into Modules.* Communications of the ACM 15(12), 1053–1058. https://doi.org/10.1145/361598.361623
3. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX Middleware 2013. https://doi.org/10.1007/978-3-642-45065-5_19
4. M. Thomson and C. Benfield (2022). *HTTP/2.* RFC 9113. https://doi.org/10.17487/RFC9113
5. HashiCorp. *Terraform Plugin Framework Migration Guide*. https://developer.hashicorp.com/terraform/plugin/framework/migrating
6. Robert Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications, Ch. 12.
7. HashiCorp. *Terraform Plugin Testing Documentation*. https://developer.hashicorp.com/terraform/plugin/testing
8. OpenTofu. *OpenTofu Documentation*. https://opentofu.org/docs/

**Next chapter:** continue to [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/04_OpenTofu_Deep_Dive_State_Encryption_Provider_For_Each_And_Migration|04 — OpenTofu deep dive: client-side state encryption, provider for_each, OCI registries, and migration]] to see how the open-source engine extends the same protocol with state encryption, early evaluation, and dynamic provider iteration.
