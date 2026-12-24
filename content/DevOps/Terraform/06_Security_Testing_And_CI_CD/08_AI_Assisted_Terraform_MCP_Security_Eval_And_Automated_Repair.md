---
tags: [terraform, opentofu, ai, llm, mcp, model-context-protocol, static-analysis, kics, snyk, semgrep, checkov, trivy, tflint, validation, custom-conditions, devops, learning, theme-6]
created: 2026-12-24
updated: 2026-12-24
source:
  - "F. L. S. Vargas, R. B. Mansilha, and D. Kreutz (2026). Security-First Evaluation of Text-to-Terraform: Benchmarking LLMs and SLMs for Secure IaC Generation. arXiv:2608.02672. https://arxiv.org/abs/2608.02672"
  - "P. Jana, S. Davidson, B. Bhasker, A. Kan, A. Deoras, and L. Callot (2026). TerraFormer: Automated Infrastructure-as-Code with LLMs Fine-Tuned via Policy-Guided Verifier Feedback. ICSE 2026 / arXiv:2601.08734. https://doi.org/10.1145/3786583.3786898"
  - "M. M. Mengistu, J. Di Rocco, P. T. Nguyen, and D. Di Ruscio (2026). TerraRepair: A Tool-Grounded LLM Agent for Infrastructure-as-Code Repair. ESEM 2026 / arXiv:2607.11390. https://arxiv.org/abs/2607.11390"
  - "A. Rahman, C. Parnin, and L. Williams (2019). The Seven Sins: Security Smells in Infrastructure as Code Scripts. IEEE/ACM ICSE 2019. https://doi.org/10.1109/ICSE.2019.00033"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts. IEEE/ACM ICSE 2020. https://doi.org/10.1145/3377811.3380409"
  - "N. Bessghaier, M. Begoug, C. Mebarki, et al. (2024). On the Prevalence, Co-occurrence, and Impact of Infrastructure-as-Code Smells. IEEE SANER 2024. https://doi.org/10.1109/SANER60148.2024.00009"
  - "M. Chiari, M. De Pascalis, and M. Pradella (2022). Static Analysis of Infrastructure as Code: A Survey. IEEE ICSA-C 2022. https://doi.org/10.1109/ICSA-C54293.2022.00049"
  - "N. Saavedra and J. F. Ferreira (2022). GLITCH: Automated Polyglot Security Smell Detection in Infrastructure as Code. IEEE/ACM ASE 2022. https://doi.org/10.1145/3551349.3556945"
  - "P. R. R. Konala, V. Kumar, and D. Bainbridge (2023). SoK: Static Configuration Analysis in Infrastructure as Code Scripts. IEEE CSR 2023. https://doi.org/10.1109/CSR57506.2023.10224925"
  - "R. Opdebeeck, A. Zerouali, and C. De Roover (2023). Control and Data Flow in Security Smell Detection for Infrastructure as Code: Is It Worth the Effort? IEEE/ACM MSR 2023. https://doi.org/10.1109/MSR59073.2023.00079"
  - "M. Begoug, M. Chouchen, and A. Ouni (2024). TerraMetrics: An Open Source Tool for Infrastructure-as-Code (IaC) Quality Metrics in Terraform. IEEE/ACM ICPC 2024. https://doi.org/10.1145/3643916.3644439"
  - "R. Opdebeeck et al. (2026). An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance. ACM 2026. https://doi.org/10.1145/3793302.3793355"
  - "Kief Morris. Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age, 2nd ed. O'Reilly Media."
  - "Yevgeniy Brikman (2022). Terraform: Up and Running, 3rd ed. O'Reilly Media."
  - "Robert Hafner (2025). Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu. Manning Publications."
  - "Robert Glenn (2026). Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform. O'Reilly Media."
  - "HashiCorp Terraform Documentation and Terraform MCP Server Reference: https://developer.hashicorp.com/terraform/docs and https://developer.hashicorp.com/terraform/mcp-server/reference"
  - "OpenTofu Documentation: https://opentofu.org/docs/"
---

# 08. AI-assisted Terraform engineering: Terraform MCP, tool-grounded repair, cross-variable validation, and static analysis ecosystems

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 6 — Security, Testing and CI/CD|Theme 6 — Security, Testing and CI/CD]] · Prev: [[DevOps/Terraform/06_Security_Testing_And_CI_CD/07_Air_Gapped_Supply_Chain_Security_Mirrors_And_Plugin_Caching|07 — Air-gapped supply-chain security, mirrors, and plugin caching]] · Next: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering|01 — Enterprise Azure landing zones and layering]]

> [!abstract] Abstract
> Large language models can draft Terraform that passes syntax checks yet fails security review: 2026 empirical evaluations show that syntactic validity and security compliance are largely decoupled [1], while ungrounded generators still reproduce the canonical "Seven Sins" security smells at high rates [4]. These failures are not random noise but a structural consequence of static training snapshots attempting to approximate a moving provider schema and a policy-defined security envelope. The emerging remedy is architectural rather than purely model-centric: grounding generation in live registry schemas through the Model Context Protocol (MCP), closing the authoring loop with policy-guided verifier feedback during fine-tuning [2] and tool-grounded repair agents [3], and enforcing cross-variable invariants declaratively inside module `validation` blocks. This chapter synthesizes the peer-reviewed evidence, specifies a least-privilege read-only MCP boundary, compares eight static-analysis engines across AST, graph, and control/data-flow analysis paradigms [7]–[11], and presents production-ready HCL2, MCP, and CI configurations. The central claim is that AI-assisted Terraform is safe only when the model is treated as an untrusted code generator wrapped in deterministic, verifiable, human-gated execution.

**In one sentence:** AI coding agents improve Terraform authoring velocity only when every proposed change is grounded in live provider schemas, continuously falsified by deterministic static and dynamic verifiers, and gated behind human-approved read-only inspection planes.

If you remember only one thing: never let a language model be the authority on schema validity or security — let the Terraform Registry, the compiler, the scanners, and the policy engine decide, and restrict the model to proposing diffs that those oracles must accept.

> [!info] New to AI-assisted Terraform?
> Think of an LLM as a brilliant junior engineer who has read the entire internet up to its training cutoff and remembers the shape of every cloud API, but has never seen today's provider changelog, cannot run a compiler, and cannot see your organization's compliance rules. You would not let that engineer merge directly to production: you would give them the live API reference (MCP), a local build server (verifiers), and a senior reviewer (pull-request approval). The rest of this chapter shows how to wire exactly those three controls.

## 1. The empirical reality of AI-generated Terraform

The 2026 literature converged on a sobering finding: model fluency and infrastructure security are weakly correlated. Vargas, Mansilha, and Kreutz benchmarked three closed LLMs and four open SLMs on AWS Terraform generation across 17 scenarios, integrating Checkov and Trivy scanners into a GitLab CI/CD pipeline, and found syntactic validity and security compliance largely decoupled—WizardCoder-33B reached a 77.8% validate rate yet zero Checkov compliance, while Claude Opus 4 reached 23.1% Checkov and 92.5% Trivy pass rates under detailed security prompting—concluding that prompt engineering alone is insufficient without automated multi-tool scanning [1]. Jana, Davidson, Bhasker, Kan, Deoras, and Callot combined supervised fine-tuning with verifier-guided reinforcement learning over syntax, deployability, and policy compliance, improving correctness over the base model and demonstrating the value of an executable oracle [2].

The failure taxonomy is well established by earlier large-scale studies. Rahman, Parnin, and Williams catalogued the "Seven Sins" of IaC scripts: hard-coded secrets, insecure dependencies, missing encryption, permissive ingress, and related smells that recur across tools and providers [4]. The Gang of Eight defect taxonomy extended this with configuration defects such as missing attributes, incorrect values, and misplaced conditional logic [5], while Bessghaier et al. demonstrated that these smells are prevalent, co-occur, and measurably impact operational reliability [6]. LLMs trained on public corpora inherit the smell distribution of those corpora, so prompting alone cannot remove smells that were statistically common in the training data.

A second failure axis is schema staleness. Provider schemas are versioned artifacts: `hashicorp/azurerm` 3.x and 4.x differ in required arguments, deprecated blocks, and default semantics, as do `hashicorp/aws` 4.x and 5.x/6.x. A model whose knowledge ends before a breaking major release will confidently emit a resource block that fails `terraform validate` or, worse, silently changes behavior because an argument moved from optional to required or its default flipped. This is the same dependency-lag hazard that empirical studies of provider dependency updates documented in human-authored code [19], [20], amplified because the generator has no local context unless explicitly supplied.

*Table 1: Failure modes of ungrounded AI-generated Terraform and their deterministic oracles*

| Failure class | Typical symptom | Root cause | Deterministic oracle |
|---|---|---|---|
| Deprecated schema | Unknown argument or removed attribute in `azurerm` 3.x-style block | Training cutoff precedes provider 4.x | Live registry schema via MCP, `terraform validate` |
| Graph/syntax error | Cycle in `depends_on`, invalid reference, typo in interpolation | No compiler in generation loop | `terraform fmt`, `terraform validate`, `terraform graph` |
| Security smell [4] | `0.0.0.0/0` ingress, public blob access, unencrypted disk | Learned from permissive public examples | Checkov, Trivy, KICS, Snyk IaC, Semgrep |
| Policy violation | SKU prohibited in regulated environment | No organizational context | OPA/Conftest gate on `terraform plan` JSON |
| Unmaintainable code | Monolithic root module, hard-coded names | Pattern mimicry without module design | TFLint, TerraMetrics metrics [11] |
| Hallucinated resource | Non-existent provider resource or data source | Parametric recall error | Provider schema lookup, `terraform validate` |

> [!question]- Think first: Why does retry "temperature zero" sampling not fix schema staleness?
> **Solution:** Temperature controls sampling variance over the model's learned distribution, not the distribution itself. If a deprecated argument is highly probable under the training snapshot, greedy decoding deterministically selects the wrong argument every time. Only external grounding — injecting the live schema or feeding back the compiler error — changes the conditional distribution, which is why verifier feedback [2] and tool grounding [3] outperform prompt tuning.

The practical conclusion, consistent with the disciplined testing and change-management guidance in Morris and Brikman, is that AI assistance must be decomposed into three distinct responsibilities: retrieval of current ground truth, generation of candidate diffs, and verification by deterministic tools [15], [16]. Conflating generation and verification in the same stochastic model is the architectural mistake that produces plausible-but-wrong infrastructure.

## 2. Schema-grounded authoring with the Terraform MCP Server

The Model Context Protocol (MCP) is an open client-server protocol that exposes tools and resources to an AI coding agent through a structured JSON-RPC interface. The Terraform MCP server bridges the agent to authoritative, live sources: Terraform Registry provider schemas, module documentation, provider argument references, and — when explicitly configured — read-only inspection of HCP Terraform workspaces, runs, plans, and state versions [13]. Instead of recalling `azurerm_linux_virtual_machine` arguments from memory, the agent calls a schema tool and receives the exact argument names, types, and deprecation flags for the pinned provider version.

The security design of this boundary is the decisive production concern. The server should be configured with the narrowest credential scope that satisfies documentation and inspection needs: a read-only registry token if private modules are referenced, a read-only HCP Terraform API token scoped to specific workspaces, and no cloud provider credentials at all. Crucially, no MCP tool exposed to an autonomous agent should permit `terraform apply`, `terraform destroy`, state mutation, or workspace variable writes. Every executed mutation must traverse the standard path of a reviewed pull request and CI pipeline, preserving the audit trail and human accountability required by GitOps and policy-as-code practice [12], [17].

*Figure 1: Terraform MCP read-only boundary architecture*

```mermaid
flowchart TB
    subgraph Agent["AI Coding Agent (untrusted proposer)"]
        LLM["LLM reasoning loop"]
    end
    subgraph MCP["Terraform MCP Server (read-only boundary)"]
        REG["Registry schema tool<br/>(providers and modules)"]
        DOC["Module docs tool"]
        HCP["HCP Terraform read-only<br/>(workspace state and plan inspection)"]
    end
    subgraph Truth["Authoritative sources"]
        TFREG["Terraform Registry<br/>(versioned provider schemas)"]
        WS["Workspace state<br/>(read-only API token)"]
    end
    subgraph Human["Human-gated write path"]
        PR["Pull request review"]
        CI["CI verifier pipeline"]
        APPLY["Approved apply<br/>(human or pipeline identity)"]
    end
    LLM -->|"tool call: schema lookup"| REG
    LLM -->|"tool call: module docs"| DOC
    LLM -->|"tool call: plan inspection"| HCP
    REG --> TFREG
    HCP --> WS
    LLM -->|"proposed diff only"| PR
    PR --> CI
    CI --> APPLY
    APPLY -.->|"state refresh (read)"| WS
```

A minimal MCP client configuration for an AI coding tool pins the official server image, disables destructive operations, and restricts the exposed tools instead of enabling every toolset. The first example exposes only public registry and module documentation, while the `Good:` example adds read-only HCP Terraform workspace and plan inspection; client-specific placeholders such as `${env:...}` keep secret values out of the configuration file.

```json
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "hashicorp/terraform-mcp-server:1.5.0",
        "--toolsets=registry"
      ],
      "env": {
        "ENABLE_TF_OPERATIONS": "false"
      },
      "disabled": false
    }
  }
}
```

The corresponding `Bad:` versus `Good:` contrast is about credential placement and capability scope. Passing a broad user token into an agent with all toolsets enabled turns a prompt-injection vulnerability in any fetched module README into a state-mutating supply-chain risk.

```json
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e", "TFE_ADDRESS",
        "-e", "TFE_TOKEN",
        "hashicorp/terraform-mcp-server:1.5.0",
        "--toolsets=all"
      ],
      "env": {
        "TFE_ADDRESS": "https://app.terraform.io",
        "TFE_TOKEN": "${env:ADMIN_USER_TOKEN}",
        "ENABLE_TF_OPERATIONS": "true",
        "AWS_ACCESS_KEY_ID": "${env:AWS_ADMIN_KEY}",
        "AWS_SECRET_ACCESS_KEY": "${env:AWS_ADMIN_SECRET}"
      }
    }
  }
}
```

```json
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e", "TFE_ADDRESS",
        "-e", "TFE_TOKEN",
        "hashicorp/terraform-mcp-server:1.5.0",
        "--tools=search_providers,get_provider_details,get_provider_capabilities,get_latest_provider_version,search_modules,get_module_details,get_latest_module_version,list_workspaces,get_workspace_details,list_runs,get_run_details,get_plan_details,get_plan_logs,get_plan_json_output,list_state_versions,get_state_version"
      ],
      "env": {
        "TFE_ADDRESS": "https://app.terraform.io",
        "TFE_TOKEN": "${env:TFE_WORKSPACE_READ_ONLY_TOKEN}",
        "ENABLE_TF_OPERATIONS": "false"
      }
    }
  }
}
```

> [!warning] Production / Exam trap
> An MCP server is a tool interface, not a trust boundary by itself. If the agent process shares a filesystem or environment with privileged credentials, a malicious instruction embedded in a fetched module README (indirect prompt injection) can invoke any available tool. Enforce the boundary with OS-level isolation: run the agent and MCP server in a container without cloud credentials, mount the repository read-only where possible, and route all writes through a PR that a human reviews.

Isolation should be verified by an explicit negative test: attempt a state-mutating tool call from inside the agent container and confirm it fails. The next corner covers a subtler operational pitfall of grounding itself.

> [!tip] Expert corner
> Grounding is version-sensitive. Pin the provider version in `.terraform.lock.hcl` and instruct the MCP server to query schemas for that exact version rather than `latest`. A schema lookup for `latest` can reintroduce drift between the agent's proposal and the version CI will actually install, producing green local validation and red CI.

## 3. Tool-grounded verification and automated repair loops

TerraRepair demonstrates that pairing an LLM with real Terraform tooling—retrieving dependency context from references, consulting the installed provider schema, and re-running scanners—raises scanner-verified repair rates from 26.6% to 78.4% on Checkov and from 44.8% to 72.4% on Trivy on its combined AWS benchmark, while escalating when deployment-specific context is absent to avoid fabricating plausible fixes [3]. TerraFormer establishes the complementary result that policy-guided verifier feedback over syntax, deployability, and policy compliance improves generation during training [2]. Together they justify a production architecture in which generation is cheap, verification is deterministic, and repair is a bounded, observable loop.

The loop proceeds in strict order of increasing cost and decreasing false-positive tolerance: format and syntax, schema validation, linting, security scanning, unit tests with mocks, plan generation, and policy evaluation. Cheap checks fail fast and provide structured diagnostics to the repair agent; expensive checks run only on candidates that survive earlier gates. The loop terminates either when all gates pass or when a hard retry bound is exceeded, at which point the agent escalates to a human with the complete diagnostic transcript.

*Figure 2: Tool-grounded verifier and repair loop with bounded convergence*

```mermaid
flowchart LR
    A["HCL draft"] --> B["terraform fmt"]
    B --> C["terraform validate"]
    C --> D["tflint"]
    D --> E["Security scanners<br/>(Checkov, Trivy, KICS, Snyk, Semgrep)"]
    E --> F["terraform test<br/>(mock providers)"]
    F --> G["terraform plan -out"]
    G --> H["OPA or Conftest<br/>policy gate"]
    H --> I{"All gates pass?"}
    I -->|"yes"| J["Open pull request<br/>for human review"]
    I -->|"no, retries below Kmax"| K["Collect diagnostics<br/>and feed to LLM"]
    K --> A
    I -->|"no, retries at Kmax"| L["Escalate to human<br/>with diagnostic bundle"]
```

Formally, let $C_k$ denote the candidate configuration at iteration $k$ and $V(C_k)$ the vector of verifier outcomes. The repair operator $R$ maps the candidate and diagnostic set $D(C_k)$ to the next candidate:

$$C_{k+1} = R\bigl(C_k, D(C_k)\bigr)$$

where the iteration is halted at the first $k$ such that $V(C_k) = \text{pass}$, or otherwise at $k = K_{\max}$, with a typical production bound of $K_{\max} \in [3, 5]$ for automated loops. The symbols are: $C_k$ the candidate HCL tree, $D(C_k)$ structured diagnostics from failed verifiers, $R$ the model-driven repair operator, and $K_{\max}$ the maximum autonomous retries before human escalation.

In practice, two guardrails keep the loop honest. First, diagnostics must be machine-readable and truncated to the most actionable failures; dumping an entire scan report into the context window wastes tokens and encourages the model to "fix" unrelated findings. Second, every retry must be recorded so reviewers can see the diff history; a repair loop that silently oscillates between two candidates is a signal that the module contract itself is under-specified and should be fixed in the module's variable validation rather than patched per call.

```yaml
name: terraform-verifier-pipeline
on:
  pull_request:
    paths: ["**/*.tf", "**/*.tfvars", "policies/**"]
env:
  TF_IN_AUTOMATION: "true"
jobs:
  verify:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.10.0"
      - uses: terraform-linters/setup-tflint@v4
        with:
          tflint_version: latest
      - name: Format check
        run: terraform fmt -check -recursive
      - name: Init without cloud credentials
        run: terraform init -backend=false -lockfile=readonly
      - name: Validate
        run: terraform validate -json
      - name: Lint
        run: tflint --recursive --format compact
      - name: Security scan (KICS)
        run: docker run --rm -v "$PWD:/path" checkmarx/kics:latest scan -p /path --fail-on high
      - name: Security scan (Trivy config)
        run: docker run --rm -v "$PWD:/path" aquasec/trivy:latest config --exit-code 1 --severity HIGH,CRITICAL /path
      - name: Unit tests with mocks
        run: terraform test
      - name: Plan and policy gate
        run: |
          terraform plan -out=tfplan -input=false
          terraform show -json tfplan > plan.json
          docker run --rm -v "$PWD:/project" -w /project openpolicyagent/conftest:latest test plan.json --policy policies/
```

> [!question]- Think first: Why should `terraform validate` run before scanners in the repair loop, even though scanners can also parse broken HCL?
> **Solution:** `terraform validate` reasons over the full provider schema and type-checked expression graph, so it catches unknown arguments, type mismatches, and invalid references that pattern-based scanners may skip or report as parse noise. Running the compiler-grade check first gives the repair agent a clean, high-signal error class and avoids burning retries on syntax errors that mask deeper security findings.

Critically, the plan artifact used for policy evaluation must be generated in an isolated context with least-privilege credentials and read-only state access. Executing `terraform plan` is not side-effect free in all cases: data sources and provider configuration can make read API calls, and some providers invoke external programs during plan. Treat the plan job as a privileged step with pinned provider versions, immutable module sources, and no write-capable cloud role.

## 4. The static analysis scanner ecosystem

Chiari, De Pascalis, and Pradella surveyed static analysis for IaC and distinguished syntactic pattern matchers from semantic analyzers that build provider-aware models [7]. Konala, Kumar, and Bainbridge's systematization reached the same taxonomy: most production scanners are AST rules, while only a minority perform inter-resource graph or data-flow reasoning [9]. Opdebeeck, Zerouali, and De Roover evaluated whether control- and data-flow analysis is worth the effort for security smell detection in Terraform and found measurable precision gains on cases involving variables, locals, and interpolations, at higher analysis cost [10]. GLITCH demonstrated that polyglot AST-based detection can generalize across IaC languages [8], while TerraMetrics supplies objective code-quality metrics such as complexity and coupling that complement security findings [11].

The practical implication is that no single scanner is sufficient. Each engine has a distinct detection model, a distinct rule maintenance community, and a distinct false-positive profile. Mature organizations layer them by failure class rather than running five redundant general-purpose scanners and drowning reviewers in duplicates.

*Table 2: Static analysis ecosystem comparison for Terraform and OpenTofu*

| Tool | Analysis paradigm | Provider awareness | Strengths | Typical false-positive source | Best role in pipeline |
|---|---|---|---|---|---|
| Checkov | AST + graph checks, Python rules | Broad cloud provider coverage | Large rule library, graph checks for network exposure | Over-broad community rules on intentionally public resources | Broad baseline scan |
| Trivy | Config scanner plus vulnerability and secret scanning | Cloud config + container/K8s | Fast, unified SCA and IaC findings, CI friendly | Severity inflation on dev-only resources | CI default gate and SBOM |
| KICS | Query engine on parsed HCL/AST (Rego-like queries) | Multi-cloud, multi-IaC | Query-level tuning, fail-on severity, good JSON output | Duplicate findings across related resources | Policy-tunable security gate |
| Snyk IaC | AST + graph policy engine | Curated commercial rules | Low-noise curated rules, fix advice, reachability context | License-scoped coverage limits | Developer IDE feedback |
| Semgrep | Pattern and taint-style matching, custom rules | Via custom HCL/Rego-like rules | Team-authored organization-specific rules | Custom rule drift; needs ownership | Organization-specific invariants |
| TFLint | AST plus provider plugin rules | Provider plugins, version-aware | Catches invalid instance types, deprecated args, naming | Plugin rule granularity | Lint gate before scanners |
| GLITCH [8] | Polyglot AST security smell detection | Smell patterns across languages | Research-validated smell catalogue, cross-tool consistency | Academic rule coverage gaps | Smell baseline for audits |
| TerraMetrics [11] | Metrics parser over Terraform AST | Language-level metrics | Objective maintainability metrics, not binary pass/fail | Not a security scanner | Trend and quality reporting |

*Figure 3: Static analysis defense-in-depth funnel*

```mermaid
flowchart TB
    A["All proposed HCL changes"] --> B["Layer 1: parse, fmt, validate<br/>(syntax and schema correctness)"]
    B --> C["Layer 2: TFLint provider rules<br/>(deprecated arguments and invalid values)"]
    C --> D["Layer 3: AST and graph scanners<br/>(Checkov, Trivy, KICS, Snyk)"]
    D --> E["Layer 4: organization-specific Semgrep<br/>and OPA or Conftest policy"]
    E --> F["Layer 5: terraform test and plan diff review"]
    F --> G["Human-approved merge"]
    B -.->|"syntax or schema error"| X["Return structured diagnostic to repair loop"]
    C -.->|"lint finding"| X
    D -.->|"high or critical finding"| X
    E -.->|"policy denial"| X
```

Custom rules are where teams escape the built-in rule treadmill. Semgrep can express organization-specific forbidden patterns over HCL, while KICS queries operate on parsed structures. For example, forbidding public IP allocation on a storage or compute module is often better enforced as an organization rule tied to an exception process than by muting a generic check across the entire repository.

```yaml
rules:
  - id: terraform-azure-storage-no-public-network
    languages: [hcl]
    message: "Storage accounts must disable public network access unless explicitly exempted."
    severity: ERROR
    patterns:
      - pattern: resource "azurerm_storage_account" $NAME { ... }
      - pattern-not-inside: |
          resource "azurerm_storage_account" $NAME {
            ...
            public_network_access_enabled = false
            ...
          }
```

> [!warning] Production / Exam trap
> Scanner alert fatigue is a security failure, not a cosmetic problem. When reviewers learn to dismiss hundreds of repetitive findings, a genuine critical finding travels through the same muted channel. Standardize suppression with inline annotations carrying an owner, a ticket reference, and an expiry date, and fail CI on expired suppressions rather than allowing indefinite ignores.

Encoding suppressions as expiring metadata rather than free-text comments makes the review burden visible. A common pattern is a repository policy that scans for suppression comments lacking an expiry tag and fails the lint stage.

> [!important] Balancing precision and recall
> Opdebeeck et al. show that flow-sensitive analysis improves detection on configurations that route values through variables and locals, but at increased computational and rule-authoring cost [10]. Adopt a tiered posture: run cheap AST scanners on every pull request, and schedule deeper graph or data-flow analysis on module releases and weekly baselines where latency is acceptable.

## 5. Modern custom conditions and cross-variable validation

Terraform 1.9 and OpenTofu 1.9 extended input variable `validation` blocks with cross-object references—other input variables, locals, data sources, and resources in the same module, subject to acyclic dependency ordering—enabling cross-variable validation directly inside the variable declaration rather than deferring all relational checks to `precondition` blocks at resource level [13], [14]. A validation rule must still relate to the variable it validates, so the check lives on the variable that owns the compatibility contract. This matters enormously for AI-assisted authoring: when a module contract is explicit and machine-checkable, a model's candidate diffs are checked against the module's own invariants before any plan is produced, and human reviewers spend attention on intent rather than on catching impossible parameter combinations.

Consider an Azure module that selects a VM SKU and optionally enables zone redundancy. The SKU families differ in zone support and in minimum node count, and the environment tier constrains which SKUs are allowed. A cross-variable `validation` block on `sku` can reference `var.environment` and `var.enable_zone_redundancy` directly.

```hcl
variable "environment" {
  description = "Deployment environment tier."
  type        = string
  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be one of dev, test, or prod."
  }
}
variable "enable_zone_redundancy" {
  description = "Whether the workload spans availability zones."
  type        = bool
  default     = false
}

variable "sku" {
  description = "Compute SKU for the workload."
  type        = string
  validation {
    condition = (
      contains(["Standard_D2s_v5", "Standard_D4s_v5", "Standard_E4s_v5"], var.sku) &&
      (var.environment != "prod" || var.sku != "Standard_D2s_v5") &&
      (!var.enable_zone_redundancy || can(regex("s_v5$", var.sku)))
    )
    error_message = "Prod requires a v5 SKU larger than D2s; zone redundancy requires an s_v5 family SKU."
  }
}
```

The `Bad:` alternate places the same logic in a resource `precondition`. A `precondition` still works at plan time, but it fires only when the resource is evaluated, couples the check to a specific resource address, and cannot protect module callers through documentation or tooling that inspects variable contracts. For input-contract invariants, cross-variable validation is earlier, caller-visible, and more reusable.

```hcl
variable "sku" {
  type = string
}

resource "azurerm_linux_virtual_machine" "app" {
  # ...
  lifecycle {
    precondition {
      condition     = var.environment != "prod" || var.sku != "Standard_D2s_v5"
      error_message = "Prod requires a larger SKU."
    }
  }
}
```

Use `precondition` for invariants that depend on computed resource attributes or provider data that cannot be evaluated at variable declaration time, and `postcondition` for guarantees about the resulting resource state. A `check` block is for continuous validation of state and data sources across the lifecycle, and its failures produce warnings rather than halting plan by default. The following table contrasts all four mechanisms.

*Table 3: Custom conditions comparison across Terraform 1.9+ and OpenTofu 1.9+*

| Mechanism | Evaluation time | Can reference | Failure behavior | Ideal use |
|---|---|---|---|---|
| Cross-variable `validation` | Input evaluation during plan; deferred if a referenced value is unknown | Other input variables, locals, data sources, resources, functions | Hard error, halts plan | Module input contract and parameter compatibility |
| `precondition` | During plan/replace of the enclosing resource or output | Locals, data sources, other resource attributes | Hard error, halts plan | Runtime feasibility, e.g. subnet capacity, computed IDs |
| `postcondition` | After the resource is planned or applied | Enclosing resource attributes and inputs | Hard error, halts plan/apply | Guarantees about resulting attributes (encryption, tags) |
| `check` block | Plan and continuous refresh (e.g. every `terraform plan -refresh-only`) | Data sources and resources | Warning by default, reports status | Ongoing drift and compliance monitoring |

The `removed` block matters in the same lifecycle conversation because safe resource retirement is a frequent AI-generated diff and a common source of accidental destruction. Terraform 1.7 introduced `removed` with a `lifecycle` block whose `destroy` argument defaults to `true`; setting `destroy = false` removes the resource from state without destroying the remote object, while the default destroys it [13]. OpenTofu 1.7 introduced `removed` blocks for state detachment, and OpenTofu 1.10 added `lifecycle` rules and provisioners inside them: `lifecycle.destroy = true` behaves like deletion and `destroy = false` forgets the resource from state [14]. Both engines allow destroy-time provisioners inside `removed` blocks (and Terraform also allows `connection` blocks), but a provisioner requires `when = destroy` and runs only when the block actually destroys the resource; pairing `destroy = false` with a destroy-time provisioner is contradictory and, in OpenTofu, the provisioner is skipped because destruction is disabled. Reviewers must treat any AI-proposed `removed` block as an infrastructure-owner decision because Terraform defaults to destruction while OpenTofu defaults to detachment, and the two behaviors differ by one lifecycle attribute.

```hcl
removed {
  from = azurerm_linux_virtual_machine.legacy

  lifecycle {
    destroy = false
  }
}
```

> [!question]- Think first: An AI agent moves a cross-variable check from a `precondition` into a `validation` block on the primary input variable. What changes for a module caller passing a bad combination?
> **Solution:** With `validation`, the caller receives the failure during input evaluation before any provider calls or plan graph work, regardless of whether the dependent resource is conditionally created with `count = 0` or `for_each = {}`. With `precondition`, the check is attached to the resource and can be skipped when the resource has zero instances, or absent entirely if the resource is refactored. Earlier, caller-visible validation is more reliable.

## 6. Integrating AI guardrails into governance and review

The guardrails described here compose into a governance model grounded in existing policy-as-code practice and enterprise-scale operating patterns [12], [18]. Opdebeeck et al. studied policy-as-code adoption and maintenance and found that policies succeed when they are owned, versioned like code, and evaluated in CI rather than applied ad hoc in review comments [12]. An AI agent should be one more producer of pull requests feeding that pipeline, indistinguishable in process from a human contributor except for the metadata indicating model identity and the diagnostic transcript attached to the change.

For high-risk modules, add a human approval gate triggered by path ownership and a plan-diff classifier that flags destruction, replacement, or privilege expansion. The classifier can be a deterministic policy rule operating on `terraform show -json` output rather than a model judgment, keeping the final authority with auditable logic.

```hcl
locals {
  ai_guardrails = {
    require_plan_approval = true
    forbidden_actions      = ["delete", "replace"]
    allowed_regions        = ["westeurope", "northeurope"]
    max_public_ingress     = false
  }
}
```

Operationally, treat AI-generated changes as untrusted input with three properties: provenance (which model, which prompt, which schema version), verification (which verifiers ran and their outputs), and accountability (which human approved the merge). Provenance is not cosmetic: when a provider schema changes next quarter, teams need to know which configurations were generated against the old schema and might silently rely on deprecated behavior.

> [!tip] Expert corner
> Build a golden-corpus regression suite of 50–100 known-bad Terraform snippets covering your organization's top security smells and schema pitfalls. Whenever you upgrade a scanner, a provider version, or the agent's model, replay the corpus and measure detection rate and false-positive count. This turns scanner tuning from opinion into an empirical gate.

## Key takeaways

- Ungrounded text-to-Terraform reproduces deprecated provider schemas, graph errors, and the Seven Sins security smells; model fluency is not schema validity [1], [2], [4].
- The Terraform MCP Server grounds agents in live Terraform Registry schemas and read-only HCP Terraform workspace, run, plan, and state views, eliminating training-cutoff hallucinations [13].
- MCP must be a least-privilege read-only boundary: no autonomous `apply`, `destroy`, state mutation, or cloud credentials inside the agent's capability set.
- Tool-grounded repair loops converge by feeding structured verifier diagnostics back to the model, bounded by a hard retry limit before human escalation [2], [3].
- No single scanner suffices; layer AST, graph, flow-sensitive, lint, and custom organizational rules by failure class, and enforce expiring suppressions to prevent alert fatigue [7], [9], [10].
- Terraform 1.9+ and OpenTofu 1.9+ cross-variable `validation` blocks make module input contracts machine-checkable before any provider call; reserve `precondition` and `postcondition` for computed or state-dependent invariants.
- `removed` blocks and destroy-time lifecycle settings require explicit owner review because detachment and destruction differ by a single attribute.
- Governance succeeds when AI output enters the same policy-gated pull-request pipeline as human code, with provenance, verification evidence, and named human approval [12].

## Chapter exam

Pass bar: answer at least 6 of 7 correctly, citing the mechanism rather than restating the question; track your score in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

**Question 1 — Why does a flagship LLM emit an `azurerm` 3.x argument?**
A coding agent produces `enable_automatic_updates = true` on a virtual machine resource, which fails validation against the pinned provider. Explain the root cause and the architectural fix.

> [!success]- Show solution
> **Answer:** The model's training snapshot predates the provider major version that removed or renamed the argument, and temperature tuning cannot change the learned distribution. The fix is schema grounding: query the live Registry schema for the pinned provider version through the MCP server before drafting, then pass the `terraform validate` diagnostic back into the bounded repair loop.
>
> **Why:** Generation and ground truth must come from different sources; the compiler and registry are deterministic oracles, while the model is a stochastic proposer.

**Question 2 — Designing the MCP capability set.**
A team wants an AI agent to help investigate failing HCP Terraform plans and propose fixes. List the exact tools and credentials you expose to the MCP server.

> [!success]- Show solution
> **Answer:** Read-only registry schema and module documentation tools, plus read-only HCP Terraform workspace and run inspection scoped to specific workspaces via a read-only API token. No `apply`, `destroy`, state-mutating, or workspace-variable write tools, and no cloud provider credentials in the agent process. Proposals leave the agent as diffs opened as pull requests.
>
> **Why:** The agent needs ground truth to propose; it must never hold authority to execute. Human review and CI remain the write path.

**Question 3 — Repair loop termination.**
An automated repair agent oscillates between two configurations, each failing a different scanner. What do you do?

> [!success]- Show solution
> **Answer:** In the short term the loop hits $K_{\max}$ and escalates to a human with the full diagnostic transcript. Root cause analysis usually reveals an under-specified module contract or a rule conflict between scanners. Fix the invariant in the module's cross-variable `validation` block or reconcile the scanner rules, then re-run so the repair loop receives unambiguous diagnostics.
>
> **Why:** Oscillation is evidence that the acceptance criteria are inconsistent, not that the model needs more retries.

**Question 4 — Scanner selection for an organization-specific invariant.**
You must forbid public network access on all storage accounts except two approved exceptions. Which tools do you combine and how do you encode exceptions?

> [!success]- Show solution
> **Answer:** A broad baseline scanner such as Checkov, Trivy, or KICS catches the generic exposure, while a custom Semgrep rule or KICS query encodes the organization-specific invariant. Exceptions are inline annotations with an owner, ticket reference, and expiry date, and CI fails on expired suppressions.
>
> **Why:** Generic scanners cannot know organizational exceptions; custom rules encode policy, and expiring suppressions prevent permanent silent bypass.

**Question 5 — Cross-variable validation versus precondition.**
A module has `enable_zone_redundancy` and `sku`. A caller passes zone redundancy with a SKU family that does not support zones, but the resource is created with `count = 0`. Does a `precondition` catch it? Does a cross-variable `validation`?

> [!success]- Show solution
> **Answer:** A `precondition` on the resource is skipped when `count = 0` because no instances exist to evaluate the condition. A cross-variable `validation` on `sku` referencing `var.enable_zone_redundancy` is evaluated during input processing and fails regardless of resource count.
>
> **Why:** Validation blocks guard the module's input contract before any configuration graph evaluation; preconditions guard specific resource instances at plan time.

**Question 6 — Safe retirement diff review.**
An AI agent proposes deleting a resource block and adding a `removed` block with `lifecycle { destroy = false }`. What should the reviewer verify before approval?

> [!success]- Show solution
> **Answer:** Confirm the `removed` block address matches the exact prior resource address, that `destroy = false` prevents remote deletion, and that an owner has confirmed manual decommission obligations. If any destroy-time provisioner is present, verify `when = destroy` and remember it runs only when destruction occurs; Terraform's `removed` block defaults `destroy = true`, whereas OpenTofu's `removed` block without lifecycle detaches state by default.
>
> **Why:** In Terraform and OpenTofu, state detachment and remote destruction differ by one attribute and have opposite defaults; automated proposals must not silently convert one into the other.

**Question 7 — Plan-time policy evaluation.**
Why must policy gates evaluate `terraform show -json tfplan` rather than parsing HCL source files?

> [!success]- Show solution
> **Answer:** The source files do not contain resolved variable values, module expansions, provider defaults, or computed differences such as destroy and replace actions. The plan JSON is the authoritative post-evaluation graph, so policies can check concrete attribute values, replacement semantics, and resource actions that only exist after planning.
>
> **Why:** Static analysis can miss values resolved across modules and variables; the plan is the closest artifact to what will actually be applied and should be produced in an isolated, least-privilege context.

## References

1. F. L. S. Vargas, R. B. Mansilha, and D. Kreutz (2026). *Security-First Evaluation of Text-to-Terraform: Benchmarking LLMs and SLMs for Secure IaC Generation.* arXiv:2608.02672. https://arxiv.org/abs/2608.02672
2. P. Jana, S. Davidson, B. Bhasker, A. Kan, A. Deoras, and L. Callot (2026). *TerraFormer: Automated Infrastructure-as-Code with LLMs Fine-Tuned via Policy-Guided Verifier Feedback.* ICSE 2026 / arXiv:2601.08734. https://doi.org/10.1145/3786583.3786898
3. M. M. Mengistu, J. Di Rocco, P. T. Nguyen, and D. Di Ruscio (2026). *TerraRepair: A Tool-Grounded LLM Agent for Infrastructure-as-Code Repair.* ESEM 2026 / arXiv:2607.11390. https://arxiv.org/abs/2607.11390
4. A. Rahman, C. Parnin, and L. Williams (2019). *The Seven Sins: Security Smells in Infrastructure as Code Scripts.* IEEE/ACM ICSE 2019. https://doi.org/10.1109/ICSE.2019.00033
5. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM ICSE 2020. https://doi.org/10.1145/3377811.3380409
6. N. Bessghaier, M. Begoug, C. Mebarki, et al. (2024). *On the Prevalence, Co-occurrence, and Impact of Infrastructure-as-Code Smells.* IEEE SANER 2024. https://doi.org/10.1109/SANER60148.2024.00009
7. M. Chiari, M. De Pascalis, and M. Pradella (2022). *Static Analysis of Infrastructure as Code: A Survey.* IEEE ICSA-C 2022. https://doi.org/10.1109/ICSA-C54293.2022.00049
8. N. Saavedra and J. F. Ferreira (2022). *GLITCH: Automated Polyglot Security Smell Detection in Infrastructure as Code.* IEEE/ACM ASE 2022. https://doi.org/10.1145/3551349.3556945
9. P. R. R. Konala, V. Kumar, and D. Bainbridge (2023). *SoK: Static Configuration Analysis in Infrastructure as Code Scripts.* IEEE CSR 2023. https://doi.org/10.1109/CSR57506.2023.10224925
10. R. Opdebeeck, A. Zerouali, and C. De Roover (2023). *Control and Data Flow in Security Smell Detection for Infrastructure as Code: Is It Worth the Effort?* IEEE/ACM MSR 2023. https://doi.org/10.1109/MSR59073.2023.00079
11. M. Begoug, M. Chouchen, and A. Ouni (2024). *TerraMetrics: An Open Source Tool for Infrastructure-as-Code (IaC) Quality Metrics in Terraform.* IEEE/ACM ICPC 2024. https://doi.org/10.1145/3643916.3644439
12. R. Opdebeeck et al. (2026). *An Empirical Study of Policy as Code: Adoption, Purpose, and Maintenance.* ACM 2026. https://doi.org/10.1145/3793302.3793355
13. HashiCorp Terraform Documentation and Terraform MCP Server Reference. https://developer.hashicorp.com/terraform/docs and https://developer.hashicorp.com/terraform/mcp-server/reference
14. OpenTofu Documentation, including removed blocks and cross-variable validation. https://opentofu.org/docs/
15. Kief Morris. *Infrastructure as Code: Designing and Delivering Dynamic Systems for the Cloud Age*, 2nd ed. O'Reilly Media.
16. Yevgeniy Brikman (2022). *Terraform: Up and Running*, 3rd ed. O'Reilly Media.
17. Robert Hafner (2025). *Terraform in Depth: Infrastructure as Code with Terraform and OpenTofu.* Manning Publications.
18. Robert Glenn (2026). *Terraform at Scale: Patterns, Practices, and Pitfalls of Enterprise Terraform.* O'Reilly Media.
19. M. Begoug, A. Ouni, and M. Chouchen (2025). *How Do Infrastructure-as-Code Practitioners Update Their Dependencies? An Empirical Study on Terraform Module Updates.* IEEE/ACM MSR 2025. https://doi.org/10.1109/MSR66628.2025.00100
20. M. Begoug, A. Ouni, and J. Khelifi (2025). *Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study.* IEEE Transactions on Services Computing. https://doi.org/10.1109/TSC.2025.3601051

**Next chapter:** Continue with [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/01_Enterprise_Azure_Landing_Zones_And_Layering|01 — Enterprise Azure landing zones and layering]] to apply these verifier-grounded authoring and validation patterns at enterprise landing-zone scale.