---
tags: [terraform, azure, iac, devops, learning, hcl, utility-providers, state-only, random, time, tls, terraform-data]
created: 2026-12-16
updated: 2026-12-24
source:
  - "Mastering Terraform (Tinderholt), Ch. 3 — Leveraging HashiCorp Utility Providers (random, time, external, http, local, archive, tls, cloudinit)"
  - "Terraform in Depth (Hafner), Ch. 6 — state-only resources, random, time, null, terraform_data; Ch. 10 — external and local providers"
  - "Terraform: Up and Running (Brikman), Ch. 2–5 — impure functions and perpetual diffs"
  - "https://developer.hashicorp.com/terraform/language/resources/terraform-data"
  - "Registry docs: hashicorp/random, hashicorp/time, hashicorp/tls, hashicorp/local"
  - "Registry docs: hashicorp/archive, hashicorp/http, hashicorp/cloudinit, hashicorp/external"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, ACM/IFIP/USENIX Middleware 2013: https://doi.org/10.1007/978-3-642-45065-5_19"
  - "A. Rahman, C. Parnin, and L. Williams (2019), The Seven Sins: Security Smells in Infrastructure as Code Scripts, ICSE 2019: https://doi.org/10.1109/ICSE.2019.00033"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, ICSME 2019: https://doi.org/10.1109/ICSME.2019.00092"
---

# 2.5 — Utility providers and state-only resources

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 2 — HCL Language|HCL Language]] · Prev: [[DevOps/Terraform/02_HCL_Language/04_Iteration_For_Each_Count_And_Dynamic_Blocks|Iteration: for_each, count, for expressions, and dynamic blocks]] · Next: [[DevOps/Terraform/02_HCL_Language/06_Ephemeral_Resources_Write_Only_Arguments_And_Modern_HCL|06 — Ephemeral resources, write-only arguments, and modern HCL]]

> [!abstract] Abstract
> Terraform's expression language is deliberately pure, yet real infrastructure frequently requires values that change on every evaluation: randomness, timestamps, cryptographic keys, and packaged artifacts. This chapter formalizes how state-only resources restore convergence by persisting an impure side effect once, regenerating it only when an explicit `keepers` or `triggers` input changes. The idempotency formulation of Hummer et al. [1] frames the difference between recomputed functions and remembered resources, while security-smell evidence [2] shows that materialized secrets remain plaintext in state even when marked sensitive. Survey findings on industrial IaC practice [3] contextualize utility providers as pragmatic bridges whose runner dependencies must be documented and kept narrow.

**In one sentence:** Utility providers exist to persist impure side effects — a random string, a timestamp, a private key, a trigger — in state exactly once, so later plans stay stable instead of proposing a brand-new value on every run.

**If you remember only one thing:** **Functions compute; resources remember.** A pure function returns the same answer for the same input, so Terraform can call it on every plan harmlessly, whereas randomness, time, and keys change on every call and therefore belong in state-only resources with `keepers` or `triggers` that decide when to regenerate.

You finished the last note knowing how to repeat blocks and transform collections. The remaining gaps are not about repetition at all: Azure Storage names must be globally unique, Entra ID role assignments take time to propagate, Linux VMs need SSH keys and boot scripts, and force-replacement logic needs a trigger object. None of those needs a cloud API call, yet all of them need Terraform's memory, and that combination is exactly what the utility providers provide.

> [!info] New to pure and impure functions?
> A pure function is deterministic: the same arguments always yield the same result. An impure function draws fresh entropy or reads the clock, so each evaluation can differ; writing an impure value directly into a resource argument produces a plan diff on every run even when nothing in Azure changed.

Figure 1 summarizes the decision between pure evaluation and state-only memory, including the keeper-driven regeneration path.

```mermaid
flowchart TD
  need["Need an auxiliary value (time, random, key, file)"] --> pure{"Same result on every evaluation?"}
  pure -->|"yes"| fn["Pure function in locals (cidrsubnet, uuidv5)"]
  pure -->|"no"| state["State-only resource with keepers or triggers"]
  state --> stored["Value persisted in state once"]
  stored --> plan["Later plans compare equal"]
  stored --> change{"Keeper or trigger changed?"}
  change -->|"yes"| regen["Regenerate and update state"]
  change -->|"no"| plan
```

*Figure 1: Decision flow between pure functions and state-only resources — impure values are generated once, persisted in state, and regenerated only when declared inputs change.*

Declare every utility provider once, with an explicit version, in a single `terraform` block; *Mastering Terraform* warns against implicitly taking the latest release and against burdening reusable modules with a dozen provider requirements. Pin the set your root module uses, then refer back to this block from each section:

```hcl
terraform {
  required_version = ">= 1.10"

  required_providers {
    azurerm   = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random    = {
      source  = "hashicorp/random"
      version = "~> 3.7"
    }
    time      = {
      source  = "hashicorp/time"
      version = "~> 0.13"
    }
    tls       = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
    local     = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
    archive   = {
      source  = "hashicorp/archive"
      version = "~> 2.4"
    }
    http      = {
      source  = "hashicorp/http"
      version = "~> 3.4"
    }
    cloudinit = {
      source  = "hashicorp/cloudinit"
      version = "~> 2.3"
    }
    external  = {
      source  = "hashicorp/external"
      version = "~> 2.3"
    }
  }
}
```

## 1. Why state-only resources exist: bridging pure functions and stateful side effects

Terraform functions must be pure, because the plan phase may evaluate them many times and must get consistent answers. Hafner stresses the consequence: impure helpers such as `timestamp()` and `uuid()` return a different value on every evaluation, so embedding them in a tag, a name, or a trigger makes every subsequent plan dirty. You cannot fix that by calling the function less often in HCL, because you do not control when core evaluates expressions.

State-only resources solve the problem by moving the side effect behind a resource lifecycle. On first apply, the provider generates the value and Terraform stores it in state; on later plans, Terraform reads the stored value instead of regenerating it. The value changes only when you deliberately change a regeneration input such as `keepers` (random resources), `triggers` (time resources), or `triggers_replace` (`terraform_data`). Table 1 frames the choice you make for every non-cloud value in your configuration.

Formally, idempotence requires that a second reconciliation leave state unchanged, the fixed-point condition that Hummer et al. test across IaC frameworks [1]. A state-only resource restores this fixed point by generating a value only when its declared regeneration key changes:

$$h(h(S)) = h(S), \qquad V_{t+1} = \begin{cases} V_t & K_{t+1} = K_t \\ \mathrm{Gen}() & K_{t+1} \neq K_t \end{cases}$$

Symbol $h$ is one Terraform reconciliation pass, $S$ is state, $V_t$ is the value persisted at apply $t$, $K_t$ is the `keepers` or `triggers` map observed at apply $t$, and $\mathrm{Gen}()$ is the provider's generation function; when $K$ is unchanged, $V$ remains constant, so $h(h(S)) = h(S)$ holds where an inline `uuid()` call would break it.

*Table 1: Choosing between a pure function (recomputed) and a state-only resource (remembered) for auxiliary values.*

| Need | Pure function (recomputed) | State-only resource (remembered) |
|---|---|---|
| Current time for a "last applied" tag | `timestamp()` — changes every plan | Usually avoid; tag churn is rarely worth it |
| Creation time for rotation logic | Not available purely | `time_static`, `time_offset`, `time_rotating` |
| Unique suffix in a storage name | `uuid()` — perpetual diff | `random_string` with `keepers` |
| Password or database credential | No safe function exists | `random_password` (stored in state) |
| Force replacement on a local value | Not expressible directly | `terraform_data` plus `replace_triggered_by` |
| SSH keypair for a VM | No function exists | `tls_private_key` (private key stored in state) |

Figure 2 contrasts the perpetual-diff path of an impure function call with the stable-plan path of a state-only resource.

```mermaid
flowchart LR
    A["Impure function call"] --> B["New value every plan"]
    B --> C["Perpetual diff"]
    D["State-only resource"] --> E["Stored in state once"]
    E --> F["Stable plans"]
```

*Figure 2: Impure function calls yield a fresh value on every plan and a perpetual diff, whereas state-only resources persist one value in state for stable plans.*

Use the table as your checklist: if a second evaluation changes the value, store the value in a state-only resource instead of calling a function in an argument.

> [!question]- Think first: Why does putting `uuid()` into a resource name argument create a perpetual diff, and what should replace it?
> **Solution:** `uuid()` is impure and returns a new value on every evaluation, so every plan sees a change. Replace it with a state-only resource such as `random_string` or `random_id` with `keepers`, so the value is generated once and stored in state until a keeper changes.

## 2. The random provider: unique names and generated passwords

The `random` provider generates values once and persists them in state, regenerating only when an input changes or when you replace the resource. Most of its resources expose the result as `result` (the pet generator uses `id`), and most accept a `keepers` map: if any keeper value changes, Terraform recreates the resource and generates a fresh result. Keepers are your deliberate regeneration switch, for example when a resource group is recreated and the old suffix must not be reused.

Azure makes the first use unavoidable. Storage accounts, container registries, and function apps need globally unique names, often alphanumeric only, so you append a short `random_string` suffix to a readable prefix. Six lowercase alphanumeric characters give you enough entropy for lab and production names while keeping the total inside Azure's length limits, and `special = false` keeps the suffix legal in storage and registry names.

The suffix's collision resistance follows from alphabet size and length. For a uniformly drawn string of length $L$ over an alphabet of size $|\Sigma|$, the entropy is:

$$H = L \cdot \log_2 |\Sigma|$$

Here $H$ is the entropy in bits, $L$ is the `length` argument (6), and $|\Sigma|$ is the enabled character-class alphabet (36 for lowercase letters plus digits); the value $H = 6 \log_2 36 \approx 31$ bits describes the search space of the suffix, which is ample for naming uniqueness once combined with a fixed readable prefix.

```hcl
resource "random_string" "suffix" {
  length  = 6
  lower   = true
  numeric = true
  special = false
  upper   = false
  keepers = {
    environment = var.environment
  }
}

resource "azurerm_storage_account" "main" {
  name                     = "stappprod${random_string.suffix.result}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
}
```

Passwords are the second use, and here precision matters. Hafner is explicit that `random_password` is the only resource in the provider guaranteed to use a cryptographic random number generator, which makes it the only member suitable for real credentials. Set `length`, character classes, per-class minimums, and an `override_special` set of punctuation your target system accepts, then treat the output as a secret everywhere it flows.

```hcl
resource "random_password" "database" {
  length  = 24
  lower   = true
  numeric = true
  special = true
  upper   = true

  min_lower        = 2
  min_numeric      = 2
  min_special      = 2
  min_upper        = 2
  override_special = "!#$%&*()-_=+[]{}<>:?"
  keepers          = {
    environment = var.environment
  }
}
```

> [!warning] Production and exam trap
> `random_password` and `tls_private_key` values are sensitive, but sensitive still means plaintext in state. Marking outputs sensitive only masks console output; anyone who can read the state blob can read the password. Encrypt the backend, restrict who can read state, and plan rotation through `keepers` rather than deleting and recreating by hand. Rahman et al. classify hard-coded credentials and plaintext secret handling among the recurring security smells of IaC scripts [2], and a state-resident password extends that exposure to every reader of the backend.

The provider also offers `random_id` (bytes rendered as hex, decimal, or base64), `random_uuid`, `random_pet` for readable lab names, `random_integer`, and `random_shuffle` for picking list subsets. Reach for them sparingly on Azure: `random_shuffle` results are unknown until the shuffle resource exists, which can break downstream `for_each` collections, so prefer deterministic modules and zone lists unless unpredictability is the actual requirement.

## 3. The time provider: recorded timestamps, rotation windows, and deliberate waits

The `time` provider imports clock behavior into state. `time_static` records the creation moment and keeps it until its `triggers` change; `time_offset` records an initial time plus an offset in years, months, days, hours, minutes, or seconds; and `time_rotating` records a time and forces replacement once `rotation_days` has elapsed. All three expose `rfc3339` and `id`, and the `id` is the handle you connect to `replace_triggered_by` when expiry must recreate a dependent resource.

Rotation is the production pattern. A certificate, client secret, or generated password that must turn over every 90 days becomes a `time_rotating` resource with `rotation_days = 90`, and the credential resource replaces itself when the rotating resource is replaced. Terraform is not a scheduler, though: nothing happens until someone runs `plan`, so you coordinate rotation windows with your pipeline schedule and you never let a silent quarter pass without an apply.

```hcl
resource "time_rotating" "credential" {
  rotation_days = 90
}

resource "time_static" "deployment" {}

resource "time_offset" "certificate_expiry" {
  offset_days = 365
}

resource "time_sleep" "wait_for_rbac" {
  create_duration = "60s"
  depends_on      = [azurerm_role_assignment.key_vault_secrets_user]
}

resource "azurerm_key_vault_secret" "database_password" {
  name         = "database-password"
  value        = random_password.database.result
  key_vault_id = azurerm_key_vault.main.id
  depends_on   = [time_sleep.wait_for_rbac]
}
```

**Bad:** You write a Key Vault secret immediately after its role assignment and then debug intermittent `403` failures.

**Good:** You gate the secret on a `time_sleep` that depends on the assignment, so the graph itself encodes the propagation wait. Use the smallest delay that your measurements justify, and remove the sleep when you move secrets into a later apply layer where propagation has already completed.

> [!question]- Think first: A Key Vault secret write fails intermittently with `403` right after its role assignment is created. What graph pattern fixes the race?
> **Solution:** Insert a `time_sleep` that depends on the role assignment and gate the secret on the `time_sleep`, so the dependency graph encodes the Entra ID propagation wait. Keep the delay as small as your measurements justify and remove it once secrets move to a later apply layer.

## 4. The tls provider: SSH keys and certificates that live in state

The `tls` provider performs cryptography locally, without any network call, which is why Hafner uses it to build a miniature certificate authority: generate a key, create a certificate signing request, then sign certificates with `tls_self_signed_cert` or `tls_locally_signed_cert`. On Azure the everyday uses are narrower: an RSA or ED25519 keypair whose public key becomes a Linux VM `admin_ssh_key`, and lab-grade self-signed certificates for internal endpoints. Prefer a real certificate authority for production workloads, and use `tls` where *Mastering Terraform* recommends it most comfortably, in short-lived dev and lab environments.

```hcl
resource "tls_private_key" "ssh" {
  algorithm = "ED25519"
}

resource "azurerm_linux_virtual_machine" "app" {
  name                  = "vm-app-prod-euwe-0"
  resource_group_name   = azurerm_resource_group.main.name
  location              = azurerm_resource_group.main.location
  size                  = "Standard_D2s_v5"
  admin_username        = "azureuser"
  network_interface_ids = [azurerm_network_interface.app.id]

  admin_ssh_key {
    username   = "azureuser"
    public_key = tls_private_key.ssh.public_key_openssh
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
}
```

RSA remains the most compatible algorithm, and *Mastering Terraform* recommends at least 4096 bits when you choose it (`algorithm = "RSA"`, `rsa_bits = 4096`); ED25519 keys are shorter and stronger, so verify that your SSH clients and bastion tooling accept them before standardizing. Either way, only the public key belongs on the VM, and the private key belongs in a secret store such as Key Vault, never on a developer laptop disk.

> [!tip] Expert corner
> The private half of every `tls_private_key` lands in state in plaintext, even when you immediately copy it into Key Vault. Treat `tls_private_key` as a short-lived lab convenience or a tightly secured pipeline step: secure the backend first, mark outputs sensitive, and prefer generating keys outside Terraform with `ssh-keygen` when compliance requires that private keys never touch state.

## 5. The local provider: files that participate in the graph

The `local` provider reads and writes files on the machine running Terraform: `local_file` and the `local_sensitive_file` variant exist as both resources and data sources. *Mastering Terraform* draws the line that matters most: built-in functions such as `file()` and `templatefile()` do not participate in the dependency graph, so they cannot consume a file that Terraform itself generated earlier in the same apply. If Terraform creates the file and something later in the graph consumes it, you need a `local_file` resource; if the file simply exists on disk, either form can work.

That graph membership is the whole trade. A `local_file` resource joins the dependency graph (DAG), so ordering, replacement, and destroy semantics apply, and generated configuration such as an Ansible inventory or a kubeconfig lands reliably for the next pipeline step. The cost is portability: runs from different machines or containers cannot see each other's local files, Hafner warns that drift appears whenever the working location changes, and file I/O failures become apply failures. Use `local_file` for generated handoff artifacts in CI, not as a database.

```hcl
locals {
  dir_exists = provider::local::direxists("${path.module}/scripts")
}

data "local_file" "app_config" {
  filename = "${path.module}/config/app.json"
}

resource "local_file" "ansible_inventory" {
  filename = "${path.module}/inventory/hosts.ini"
  content  = "[app]\n${azurerm_network_interface.app.private_ip_address}\n"
}
```

Two details repay attention. First, the data sources expose precomputed encodings and hashes (`content_base64`, `content_sha256`, `content_md5`, and related attributes), and `local_sensitive_file` marks content sensitive for key material. Second, since Terraform 1.8, providers can ship their own functions, and the `local` provider ships `provider::local::direxists()` as the directory counterpart to the long-standing `fileexists()` function, so you can guard a generated-file workflow with it when a directory may not exist on a fresh runner.

> [!question]- Think first: A generated inventory file must be consumed later in the same apply. Why does `file()` fail the job while a `local_file` resource succeeds?
> **Solution:** Functions such as `file()` do not participate in the dependency graph, so they cannot rely on a file created earlier in the run. The `local_file` resource creates a graph node with explicit ordering, so the consuming step waits until the file exists.

## 6. The archive, http, and cloudinit providers: packaging, asking, and booting

Three more providers cover the handoff points around Azure resources. The `archive` provider's `data "archive_file"` zips a directory or inline `source` blocks into an `output_path`, exposing `output_sha256` so a Function App can detect package changes. The `http` provider's single GET data source fetches a URL and exposes `status_code`, `response_headers`, and `response_body`, which suits allowlist lookups and simple health checks. The `cloudinit` provider renders multipart cloud-init configuration for Linux VMs, which Azure accepts and executes at first boot through the VM's `custom_data` argument.

For serverless deploys, build the zip first and let the hash drive redeployment. Point `source_dir` at the publish output, write the zip beside the module, and pass the archive path and hash into the function app resource so a code change produces a visible plan diff instead of a silent stale package.

```hcl
data "archive_file" "function_app" {
  type        = "zip"
  source_dir  = "${path.module}/publish"
  output_path = "${path.module}/publish.zip"
}
```

For HTTP, decode the JSON body in a `local` and derive an Azure-safe allowlist entry, such as appending `/32` to a bare IPv4 address for an NSG source prefix. Remember that `data "http"` runs during refresh and plan, requires network access from the runner, and supports only GET; anything that needs POST, authentication setup, or retries belongs in a real provider or a later pipeline step.

```hcl
data "http" "operator_ip" {
  url = "https://api.ipify.org?format=json"
}

locals {
  operator_ip_cidr = "${jsondecode(data.http.operator_ip.response_body).ip}/32"
}
```

For Linux boot configuration, `data "cloudinit_config"` assembles MIME parts whose `content_type` decides interpretation: `text/cloud-config` for YAML user, group, package, and file directives, and `text/x-shellscript-per-instance` for a script that runs once at first boot. Set `gzip` and `base64_encode` according to what the Azure resource expects, then pass `rendered` as `custom_data`; prefer cloud-init over provisioners whenever the goal is first-boot configuration, because it runs as part of provisioning instead of bolting an SSH session onto it.

```hcl
data "cloudinit_config" "app" {
  gzip          = false
  base64_encode = true

  part {
    content_type = "text/cloud-config"
    content      = file("${path.module}/cloud-config.yaml")
  }

  part {
    content_type = "text/x-shellscript-per-instance"
    content      = file("${path.module}/init.sh")
  }
}

resource "azurerm_linux_virtual_machine" "app" {
  # Remaining VM arguments follow the Section 4 shape; only this line is new:
  custom_data = data.cloudinit_config.app.rendered
}
```

## 7. The external provider: a JSON contract with a local program

The `external` provider has one data source and no resources, because its job is querying, not creating: it runs a local program, sends it a JSON query on stdin, and reads a JSON object from stdout as `result`. The program must exit with code zero and must keep stdout pure JSON, with any logging sent to stderr. Hafner and *Mastering Terraform* agree on the escape-hatch framing: this is a last resort for data no provider exposes, and every module that uses it inherits the runner's toolchain as a hidden dependency.

```hcl
data "external" "tenant_tags" {
  program = ["bash", "${path.module}/scripts/tenant_tags.sh"]
  query   = {
    tenant_hint = var.environment
  }
}
```

The wrapper language decides how painful the contract becomes. A tiny Bash script using `jq` to parse stdin and emit JSON is maximally portable, because every Unix runner has Bash, although complex logic quickly outgrows it. A Python script using only the standard library (`json.load(sys.stdin)`, compute, `json.dump(..., sys.stdout)`) stays readable for loops and math, at the price of requiring Python on every runner. If the computation grows beyond a script, the honest escalation is a custom provider written in Go, not a bigger shell program.

```bash
#!/usr/bin/env bash
set -euo pipefail
tenant_hint="$(jq -r '.tenant_hint')"
printf '{"cost_center":"cc-%s-001"}\n' "$tenant_hint"
```

```python
import json
import sys

query = json.load(sys.stdin)
result = {"cost_center": f"cc-{query.get('tenant_hint', 'dev')}-001"}
json.dump(result, sys.stdout)
```

**Bad:** You reach for `external` to call a REST API, transform a list that HCL could transform, or hide logic that reviewers cannot see in the plan. **Good:** You write a narrow, tested wrapper around a legacy CLI with no provider coverage, and you document it in the module README with its exact toolchain requirements. Before you write the wrapper, check whether the `http` provider, a provider-defined function, or an existing data source already answers the question. Guerriero et al. observe that real IaC practice already spans multiple tools and that maintainability and toolchain coupling are principal practitioner pain points [3]; a wrapper that embeds an undocumented runtime into the plan phase compounds exactly those costs, so its contract and required executables must be explicit.

## 8. Built-in terraform_data: the trigger resource that replaced null_resource

Terraform 1.4 added `terraform_data` to core, and it has largely replaced the `null_resource` from the `null` provider. Like its predecessor, it creates nothing in any cloud; instead it carries an `input` value, exposes an `output` that mirrors that input, and replaces itself when any listed value in `triggers_replace` changes (each listed value can be any HCL value). *Mastering Terraform*'s `null_resource` examples translate one-for-one, with `triggers_replace` in place of the old `triggers` map.

The bridge pattern is the reason `terraform_data` earns a permanent place in your toolkit. Hafner's example is canonical: `replace_triggered_by` accepts only resource references and attributes, never variables or locals, so a computed local such as "is the instance size even" cannot trigger replacement directly. You wrap the local in a `terraform_data` resource whose `triggers_replace` watches the local, then point the real resource's `replace_triggered_by` at the wrapper. The local gains a resource identity, and the replacement logic becomes expressible.

```hcl
variable "instance_size" {
  type = string
}

locals {
  size_family = startswith(var.instance_size, "Standard_D") ? "balanced" : "other"
}

resource "terraform_data" "size_family" {
  input = local.size_family

  triggers_replace = [
    local.size_family
  ]
}

resource "azurerm_linux_virtual_machine" "app" {
  name                = "vm-app-prod-euwe-0"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  size                = var.instance_size
  admin_username      = "azureuser"

  # network_interface_ids, admin_ssh_key, os_disk, and source_image_reference follow the Section 4 shape.
  lifecycle {
    replace_triggered_by = [
      terraform_data.size_family.output
    ]
  }
}
```

> [!question]- Think first: Why can't `replace_triggered_by` point at `local.size_family` directly, and what is the bridge?
> **Solution:** The lifecycle argument accepts only resource references and attributes, never variables or locals, so wrap the local in a `terraform_data` resource with `triggers_replace` and point `replace_triggered_by` at `terraform_data.size_family.output`. That gives the computed local a resource identity the lifecycle rule can observe.

Treat `terraform_data` with provisioners as a last resort, exactly as both books treat `null_resource`. A `terraform_data` with a `local-exec` or `remote-exec` provisioner is legitimate for a one-off registration step, but the durable alternatives are first-boot cloud-init, immutable images, and cloud APIs. If you find three provisioners in one module, stop and redesign the handoff instead of adding a fourth trigger.

*Table 2: Utility providers and the registration triggers that govern regeneration in state.*

| Provider | Representative resource | Purpose | Regeneration control |
|---|---|---|---|
| `random` | `random_string`, `random_password` | unique names and generated secrets | `keepers` map |
| `time` | `time_static`, `time_rotating`, `time_offset` | recorded timestamps and rotation windows | `triggers` or `rotation_days` |
| `tls` | `tls_private_key`, `tls_self_signed_cert` | local keys and certificates | replacement of the key resource |
| `local` | `local_file`, `local_sensitive_file` | generated files that join the graph | content or filename change |
| `archive` | `data.archive_file` | package zip and `output_sha256` | source file content |
| `http` | `data.http` | one GET request during plan | URL or request change |
| `cloudinit` | `data.cloudinit_config` | multipart first-boot data | part content |
| `external` | `data.external` | JSON stdin/stdout wrapper | `query` map |
| built-in | `terraform_data` | trigger bridge and replacement anchor | `triggers_replace` list |

> [!warning] Production and exam trap
> `replace_triggered_by` cannot reference `var.` or `local.` values directly, and `terraform_data` triggers must live in `triggers_replace`, not the legacy `triggers` attribute of `null_resource`. The exam-grade pattern is always the bridge: compute in `locals`, watch with `terraform_data`, replace through the lifecycle rule.

## Key takeaways

- Pure functions recompute harmlessly on every plan; impure values such as randomness and time must live in state-only resources or every plan shows a perpetual diff.
- `random_string` suffixes solve Azure's globally unique naming for storage accounts and registries, and `keepers` decide when a suffix regenerates.
- `random_password` is the provider's only cryptographic RNG, and its result still lands in state in plaintext.
- `time_rotating` plus `replace_triggered_by` implements 90-day style rotation, but Terraform runs on your schedule, not the clock's.
- `time_sleep` with `depends_on` on both sides absorbs Entra ID role-assignment propagation lag before Key Vault data-plane writes.
- `tls_private_key` public keys belong on VMs; private keys land in state and in your chosen secret store, so secure the backend first.
- `local_file` joins the dependency graph while `file()` does not, and `provider::local::direxists()` (Terraform 1.8+) checks directories the way `fileexists()` checks files.
- Package Function Apps with `data "archive_file"`, query simple endpoints with `data "http"`, and configure first boot with `data "cloudinit_config"`.
- Reserve `data "external"` for JSON stdin/stdout wrappers around tools with no provider, and prefer `terraform_data` with `triggers_replace` over legacy `null_resource`.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/8** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A tag set to `timestamp()` shows a diff on every plan. Why, and what is the fix if the tag must record creation time?

> [!success]- Show solution
> **Answer:** Because `timestamp()` is impure and returns a new value on every evaluation.
>
> **Why:** Record the moment once with `time_static` (or `time_offset`) and reference its stored `rfc3339` value, so later plans read the persisted value and compare equal.

### Question 2

Your storage account name collides across subscriptions. Which resource and arguments fix it, and when does the suffix change?

> [!success]- Show solution
> **Answer:** Use `random_string` with `lower` and `numeric` enabled, `special = false`, and a `keepers` map.
>
> **Why:** The suffix is generated once and stored in state, and it regenerates only when a keeper value changes or the resource is replaced. Singular alphanumeric suffixes also satisfy Azure's naming rules.

### Question 3

A Key Vault secret write fails intermittently with `403` right after its role assignment is created. What graph pattern fixes the race?

> [!success]- Show solution
> **Answer:** Insert `time_sleep` with `depends_on = [azurerm_role_assignment...]` and gate the secret with `depends_on = [time_sleep...]`.
>
> **Why:** That absorbs the Entra ID propagation delay inside the dependency graph, so the secret write waits for the assignment to take effect instead of racing it.

### Question 4

Why is `tls_private_key` acceptable in a lab but sensitive in production?

> [!success]- Show solution
> **Answer:** The private key is stored in state in plaintext even after you copy it to Key Vault.
>
> **Why:** Production needs a secured backend and ideally keys generated outside Terraform, because anyone who can read state can read the private key.

### Question 5

A generated inventory file must be consumed later in the same apply. Why does `file()` fail the job when `local_file` succeeds?

> [!success]- Show solution
> **Answer:** Functions do not participate in the dependency graph, so `file()` cannot rely on a file created earlier in the run.
>
> **Why:** The `local_file` resource creates a graph node with explicit ordering, so the consuming step waits until the file has been written.

### Question 6

You need to replace a VM whenever a computed local changes size family. Why can't `replace_triggered_by` point at the local, and what is the bridge?

> [!success]- Show solution
> **Answer:** The lifecycle argument accepts only resource references or attributes; wrap the local in `terraform_data` with `triggers_replace` and point `replace_triggered_by` at `terraform_data.<name>.output`.
>
> **Why:** The wrapper gives the computed local a resource identity the lifecycle rule can observe, so the replacement logic becomes expressible without moving logic into the VM resource.

### Question 7

You need a database password rotated every 90 days. Which resources and lifecycle link accomplish the rotation, and what limitation must the pipeline account for?

> [!success]- Show solution
> **Answer:** Use a `time_rotating` resource with `rotation_days = 90`, then tie the `random_password` to it through `keepers` or `replace_triggered_by` referencing the rotating resource's `id`.
>
> **Why:** When the rotating resource is replaced after 90 days, the dependent credential resource is recreated too. Terraform is not a scheduler, though, so nothing rotates until someone runs a plan and apply, which the pipeline schedule must guarantee.

### Question 8

What contract must an `external` data source's program satisfy on stdin and stdout, and what is the right escalation when shell logic outgrows a wrapper script?

> [!success]- Show solution
> **Answer:** The program receives a JSON query on stdin and must exit with code zero while printing one pure JSON object on stdout, sending any logging to stderr.
>
> **Why:** The `external` provider parses that stdout object into `result`, so stray output breaks the contract. When the computation grows beyond a script, the honest escalation is a custom provider written in Go, not a larger shell program.

## References

1. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). https://doi.org/10.1007/978-3-642-45065-5_19
2. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2019). https://doi.org/10.1109/ICSE.2019.00033
3. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092

**Next chapter:** You can now iterate, transform, and persist side effects, but you have not yet seen how Terraform turns references into an execution order or how lifecycle rules override defaults. Continue to [[DevOps/Terraform/02_HCL_Language/06_Ephemeral_Resources_Write_Only_Arguments_And_Modern_HCL|06 — Ephemeral resources, write-only arguments, and modern HCL]] to learn the engine these language features feed into.
