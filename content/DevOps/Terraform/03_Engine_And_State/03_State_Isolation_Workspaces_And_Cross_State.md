---
tags: [terraform, azure, iac, devops, learning, state-isolation, workspaces, remote-state, file-layout]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Terraform: Up and Running (Brikman), Ch. 3 — state file isolation, workspaces versus file layout, and the terraform_remote_state data source; Ch. 10 — the Golden Rule and live folder layout"
  - "Terraform at Scale (Glenn), Ch. 6 — state sizing and splitting, five approaches to one codebase many states, tightly coupled and uneven states; Ch. 7 — wildcard jobs and coordinating multiple states"
  - "Terraform in Depth (Hafner), Ch. 6 — cross-project state, the data-source preference order, and the remote-state security sting"
  - "Infrastructure as Code (Morris), Ch. 9 — resource matching, stack state lookup, and integration registry lookup"
  - "HashiCorp Terraform Associate (003) Exam Guide (Dhanasekaran and Gowda), Ch. 6, Ch. 9, Ch. 10 — CLI workspaces versus HCP workspaces"
  - "https://developer.hashicorp.com/terraform/language/state/remote-state-data"
  - "Guerriero, M., Garriga, M., Tamburri, D. A., and Palomba, F. (2019). Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry. IEEE ICSME 2019. https://doi.org/10.1109/ICSME.2019.00092"
  - "Bhagvanthakur, S. (2026). Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection. IEEE IC2E / arXiv:2608.18173. https://doi.org/10.48550/arXiv.2608.18173"
  - "Rahman, A., Farhana, E., Parnin, C., and Williams, L. (2020). Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts. IEEE/ACM ICSE 2020. https://doi.org/10.1145/3377811.3380409"
  - "Burrows, M. (2006). The Chubby Lock Service for Loosely-Coupled Distributed Systems. USENIX OSDI '06. https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems"
---

# 03 — State isolation, workspaces, and cross-state

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 3 — Engine and State|Engine and State]] · Prev: [[DevOps/Terraform/03_Engine_And_State/02_State_Internals_And_Azure_Remote_Backend|State internals and the Azure remote backend]] · Next: [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|State surgery, refactoring, import, and drift]]

> [!abstract] Abstract
> State isolation partitions an estate's resource universe into independently lockable roots so that a failed apply, corrupted state, or compromised credential cannot propagate beyond one compartment, a maintainability and access-control requirement reflected in industrial Infrastructure-as-Code (IaC) adoption studies [1]. This note formalizes blast-radius partitioning, $B(S_i) \ll B(\bigcup_i S_i)$, and models cross-stack dependencies as a directed graph whose acyclicity is a precondition for one-way output contracts, because dependency faults are among the most recurrent IaC defect classes [3]. A comparison of file layout, Terraform CLI workspaces, and HCP Terraform workspaces establishes why file layout remains the production default and why CLI workspaces are suitable only for disposable experiments [1]. Risk-based drift classification motivates the same containment strategy [2], while distributed-lock theory explains why partitioning lock domains limits contention as the number of operating teams grows [4].

**In one sentence:** Isolate state per environment and per component — separate folders, separate backend keys, separate credentials — so a mistake in one root cannot touch another, and share values between roots through explicit output contracts instead of shared state.

The governing rule is concise: **file layout is the production isolation mechanism; CLI workspaces are for throwaway experiments.** Brikman's verdict ("workspaces are not a suitable mechanism for isolating one environment from another") and Glenn's enterprise guidance converge: visibility in the repository, per-environment access control, and bulkhead blast radius outperform one codebase's invisible current-workspace flag every time production is at stake.

One state file can now be stored safely in Azure Blob. The next design question is how many state files a serious estate needs and how they communicate, because one giant state holding networking, data stores, and every application service serializes every change behind one lock and one review queue. This note compares the three isolation mechanisms — file layout, CLI workspaces, and HCP workspaces — walks Glenn's five approaches for running one codebase against many states, and then sets the rules for cross-state data sharing without circular coupling.

```mermaid
flowchart TB
    subgraph G["live/global (state storage, identities, locks)"]
        G1["Bootstrap root for tfstate backend"]
    end
    subgraph P["live/prod (production backend keys and identity)"]
        PN["networking root · key prod-networking.tfstate"]
        PD["data root · key prod-data.tfstate"]
        PA["app root · key prod-app.tfstate"]
        PN -->|"outputs: subnet_id"| PD
        PN -->|"outputs: subnet_id"| PA
        PD -->|"outputs: db_endpoint"| PA
    end
    subgraph S["live/staging (isolated backend keys and identity)"]
        SN["networking root · key staging-networking.tfstate"]
        SA["app root · key staging-app.tfstate"]
        SN -->|"outputs: subnet_id"| SA
    end
    G1 -.->|"backend coordinates"| P
    G1 -.->|"backend coordinates"| S
```

*Figure 1: Compartmentalized state layout — each environment and component owns a distinct backend key and identity, and cross-stack values flow one way through declared outputs.*

> [!info] New to state isolation?
> Consider watertight bulkheads in a ship: a breach in one compartment floods only that compartment, and the rest of the vessel keeps sailing. State isolation is the same idea for infrastructure — each environment and component gets its own compartment (its own state file, backend key, and credentials), so a bad apply, a corrupted state, or a locked backend disables one compartment instead of sinking the whole estate.

## 1. File layout: one folder per environment and component

Brikman's canonical layout gives every deployable root its own folder — and therefore its own `backend` coordinates, its own state blob, and its own blast radius. The running example from *Terraform: Up and Running* Chapters 3, 8, and 10 translates mechanically to Azure:

```text
live/
  global/                 # bootstrap: state storage account, identities, locks
  dev/
    networking/           # VNet, subnets, NSGs       -> rg-dev-networking
    data/                 # PostgreSQL, Key Vault     -> rg-dev-data
    app/                  # App Service / VMSS tier   -> rg-dev-app
  prod/
    networking/
    data/
    app/
modules/                  # reusable, versioned, backend-free child modules
  networking/
    vnet/
  app/
    web-service/
```

Each folder is an independent root module with its own `terraform` block, its own partial-backend coordinates (supplied per folder, as in the previous note), and its own `*.tfvars` values. The operational payoff is immediate: browsing the repository shows exactly what is deployed where, which is Brikman's Golden Rule of Terraform made visible ("the main branch of the live repository should be a 1:1 representation of what's actually deployed in production"). A `terraform plan` that returns "No changes" in every live folder is the health check, and a staging mistake physically cannot reach production state because the backend credentials and keys differ per root (see Figure 1).

Component-level splitting matters as much as environment splitting. Networks change a few times a year while application services change many times a day; managing both in one root forces every service deploy to plan against the full network topology and puts the network at risk on every routine release. Glenn's version of the same rule is lifecycle alignment: resources that change together live together, and resources with wildly different change frequencies, owners, or risk profiles get separate states. Morris's stack patterns (full-system, application-group, single-service, micro, and shared stacks) supply the design vocabulary for choosing those boundaries in [[DevOps/Terraform/04_Modules_And_Architecture/03_IaC_Stack_Architecture_And_Design_Forces|IaC stack architecture and design forces]].

Each live folder carries its own partial backend coordinates, so the folder entered fully determines which state blob — and which pipeline identity — is operated against. The networking root for production, for example, commits only the empty backend block and receives its coordinates from a folder-local file at `init` time:

```hcl
terraform {
  backend "azurerm" {}
}
```

```hcl
# live/prod/networking/prod-networking.tfbackend
resource_group_name  = "rg-tfstate-prod-euwe"
storage_account_name = "sttfstateprod001"
container_name       = "tfstate"
key                  = "prod-networking.tfstate"
use_azuread_auth     = true
use_oidc             = true
```

```bash
cd live/prod/networking
terraform init -backend-config=prod-networking.tfbackend
terraform plan
```

The wrong-folder mistake that workspaces invite becomes structurally difficult here: staging credentials cannot even authenticate against the production state container, because the RBAC assignments for `prod-networking.tfstate` belong to the production pipeline identity alone. Tooling such as Terragrunt can generate these per-folder backend and variable files from one shared configuration (Brikman Chapter 10), but the folder-per-root discipline underneath stays exactly as shown.

**Bad:** One `live/prod` root holding the VNet, the database, and twelve application services, converging on a single 2,000-line plan nobody reads end to end. **Good:** `live/prod/networking`, `live/prod/data`, and `live/prod/app` as separate roots with separate backend keys and pipeline identities, each plan short enough to review line by line. The one typo in staging then destroys at most the staging app compartment — never the production network.

> [!question]- Think first: One root holds the VNet, the database, and twelve services. A service-only release takes a 2,000-line plan and locks the network state for approval. Which isolation principle is violated?
> **Solution:** Lifecycle and component alignment: resources that change together belong together, while networking (rarely changed) and application services (frequently changed) need separate roots and backend keys so blast radius and review scope stay small.

## 2. CLI workspaces and HCP workspaces: the trade-offs

Terraform CLI **workspaces** fork state behind a name: the same code and the same backend configuration address multiple state objects by suffixing the workspace name onto the backend key. On the `azurerm` backend, a workspace named `prod` against `key = "app.tfstate"` stores its state in the blob `app.tfstateenv:prod` — the pattern `` `${key}env:${workspace}` `` — while the `default` workspace uses the key verbatim. The active workspace is invisible unless `terraform workspace show` is run, the value `terraform.workspace` (a plain string such as `"default"`) is usable in names, `count`/`for_each` keys, and locals, and every workspace shares one backend identity.

**HCP Terraform workspaces** are a different concept wearing the same noun. An HCP workspace is a full run boundary — its own state, variables, run history, VCS connection, locks, and RBAC team assignments — hosted by the platform rather than forked by the CLI behind one backend block. The exam tests this distinction relentlessly, and Glenn adds the enterprise corollary: at scale, local CLI workspaces become near-useless because every run goes through the platform with restricted backend access, leaving per-directory `-chdir` plus per-environment `-backend-config` as the practical mechanism. Table 1 carries the full comparison Brikman and Glenn build across their chapters.

*Table 1: Comparison of the three state isolation mechanisms across visibility, access control, blast radius, and operating guidance.*

| Dimension | File layout (separate folders + keys) | CLI workspaces (one backend, named states) | HCP workspaces (platform run boundaries) |
|---|---|---|---|
| Mechanism | One root folder per env × component; distinct backend config per folder | Same code + backend; state forked by `` `${key}env:${workspace}` `` naming | Platform-managed state, variables, runs, and locks per workspace |
| Visibility | Repo tree shows exactly what is deployed where | Invisible without `terraform workspace show`; one folder may hide many envs | Visible in the HCP UI; repo alone no longer shows the estate |
| Access control | Different backends/identities per env (least privilege) | One backend identity governs every workspace — no per-env separation | Per-workspace teams and RBAC; cloud credentials scoped per workspace |
| Error proneness | Wrong-folder applies are hard; staging cannot touch prod state | Easy to forget the active workspace and apply or destroy in the wrong env | Workspace selection is explicit in UI/API; still needs naming discipline |
| Blast radius | Bulkheads: failure contained to one compartment | Whole estate shares one backend credential and one code copy | Contained per workspace, but vendor/account coupling remains |
| Best use | **Production and any env needing strong separation** | **Throwaway experiments** on one configuration while refactoring | Teams standardizing on hosted runs, policy gates, and audit trails |
| Brikman / Glenn verdict | Recommended default | "Not a suitable mechanism for isolating environments" | Viable platform choice; local-workspace habits do not transfer |

Read the verdict column as operating guidance rather than dogma. CLI workspaces earn a legitimate niche — spinning up and tearing down copies of one configuration during a refactor, or testing a module against forked state on a workstation — precisely because they are cheap and disposable. The moment an environment needs different credentials, different audit rules, or a guarantee that a tired engineer cannot destroy production from a staging terminal, workspaces have exhausted their usefulness and file layout (or platform workspaces with disciplined RBAC) takes over. Industrial studies of Infrastructure-as-Code adoption identify maintainability, testability, and multi-tool workflow complexity as principal practitioner pain points [1], which reinforces Brikman's objection: workspace indirection adds a hidden state dimension to an operational surface that already demands explicit boundaries.

The CLI mechanics behind that verdict are worth seeing once, because the exam tests the commands directly. Creating a workspace also selects it (note the asterisk in `list`), `show` prints the active name, and `terraform.workspace` exposes that name to the configuration as an ordinary string:

```bash
terraform workspace new staging    # creates and selects the workspace
terraform workspace list           # default / * staging  <- asterisk = active
terraform workspace show           # staging
terraform plan                     # operates on app.tfstateenv:staging
terraform workspace select default
terraform workspace delete staging # refuses non-empty workspaces without -force
```

> [!question]- Think first: With `key = "app.tfstate"` on the `azurerm` backend, where does workspace `staging` keep its state, and what happens when you forget `workspace select`?
> **Solution:** CLI workspaces suffix the key as `app.tfstateenv:staging` (the `default` workspace uses the key verbatim), and the active workspace is invisible unless you run `terraform workspace show` — so a forgotten selection can plan, apply, or destroy the wrong environment under one shared backend identity.

HCP workspaces replace that entire local dance with the `cloud` block, which delegates execution itself — not just state storage — to the platform. The block is mutually exclusive with any `backend` block (Note 02), names an organization and a workspace selector, and supports either a fixed `name` or tag-based `tags` matching that `terraform workspace` can switch between:

```hcl
terraform {
  cloud {
    organization = "acme-platform"

    workspaces {
      tags = ["app", "prod"]
    }
  }
}
```

One locking distinction completes the picture, because the exam conflates them deliberately. CLI `terraform force-unlock <LOCK_ID>` releases a *state lease* orphaned by a dead process (Note 02). HCP **workspace locking** is a platform freeze that blocks plans and applies from every trigger — UI, CLI, API, and automation — until an authorized user unlocks the workspace; it is an operational pause button, not lease repair.

> [!warning] Production/Exam trap
> The deadliest workspace failure is silent: `terraform destroy` executed confidently against the `default` workspace while the operator believed they were in `staging`. Brikman's Anna/Bill branching example compounds it — state locking serializes writes but not intent, so two branches applying to one shared workspace revert each other's changes. Deploy shared environments from `main` only, and never let environment isolation rest on remembering to run `terraform workspace select`.

## 3. Glenn's five approaches to one codebase, many states

File layout answers *where roots live*; Glenn Chapter 6 answers the harder question of how one codebase safely drives many state objects over an estate's lifetime. *Terraform at Scale* names five approaches, ordered roughly from everyday mechanism to governed exception path. Hafner and the exam guide supply the mechanics (partial backends, variable files); Glenn supplies the operating model each approach implies.

*Table 2: Glenn's five approaches for driving many states from one codebase, with mechanism and fit.*

| # | Approach | Mechanism | When it fits |
|---|---|---|---|
| 1 | Backend-key variation | One repo + empty `backend {}`; per-run `-backend-config=key=...` or `*.tfbackend` file selects the state object | Default recommendation; per-env reset and per-workload lifecycle from one codebase |
| 2 | Distinct variable files | Shared code driven by env/workload `.tfvars` files, paired with approach 1 | Environment-shaped differences (sizes, counts, names) that are parameters, not code forks |
| 3 | Graduated environments | Pipeline stages own environments in sequence (Integration maintains Dev, Staging maintains Test, Deploy maintains Prod) | Piloting new capabilities in sandbox/testbed stages; hotfixes collide with in-flight experiments — reserve carefully |
| 4 | Versioned environment modules | Whole environment packaged as a versioned remote module; each ring pins a module version and promotes deliberately | Controlled rollout of validated configurations; one-line patch promotion per ring |
| 5 | Wildcard jobs | Guarded platform job (dropdowns, defaults, temp access, full audit log) for state surgery and surgical commands | The *only* sanctioned path for `state mv/rm`, `import`, `-target` at scale; never leave persistent access |

Glenn's graduated-environments approach (approach 3) is easiest to see as a pipeline shape, where each stage owns one environment's state and promotions flow strictly downward (see Figure 2):

```mermaid
flowchart LR
    A["Integration stage owns Dev state"] --> B["Staging stage owns Test state"]
    B --> C["Deploy stage owns Prod state"]
    D["Experimental feature in Dev"] -.->|"Hotfix must skip ahead"| C
```

*Figure 2: Graduated environments — sequential stage ownership of Dev, Test, and Prod state, with cross-stage hotfix pressure on the promotion chain.*

Approaches 1 and 2 are the everyday pair: partial backend configuration chooses *which* state, `.tfvars` files choose *what values* that state converges to, and neither requires forking code per environment. Approach 3, graduated environments, deserves Glenn's explicit caution: when a security hotfix must reach every environment while an experimental feature is still mid-flight in the lowest ring, the experiment must be backed out (or commented out, which leaks comments into every stage branch) before the patch can proceed — viable for testbeds, painful as a general release train. Approach 4 inverts the control point (version the environment module itself) so promotion becomes a deliberate one-line version bump per ring rather than a pipeline-stage accident. Approach 5, the wildcard job, is Chapter 7's governance answer to every dangerous command in this theme: a platform-hosted, RBAC/ABAC-gated, fully recorded execution context with temporary elevated permissions and a human operator identity in the audit log, so state surgery never happens from an anonymous workstation shell.

## 4. Sharing data across states without coupling them

Separate roots still need each other's values — the app tier needs the database endpoint, the workload needs the subnet ID — and four mechanisms compete to supply them. Hafner ranks them explicitly: **data-source lookups first, input variables second, remote state last**. Morris Chapter 9 generalizes the same ladder as resource matching (query by name/tag convention), stack state lookup (read the producer's outputs), and integration registry lookup (consult a service recording who provides what). The ranking exists because each mechanism trades coupling for convenience.

*Table 3: Cross-state data-sharing mechanisms ranked from least to most temporal coupling.*

| Mechanism | How it works | Strength | Weakness |
|---|---|---|---|
| Native `azurerm_*` data sources | Consumer queries Azure directly (e.g. `data "azurerm_subnet"`, `data "azurerm_client_config"`) | No cross-state dependency; always fresh; producer-agnostic | Lookup conventions (names/tags) become an implicit contract; renames break consumers silently |
| Input variables (pipeline-injected) | CI reads producer outputs and passes them as `-var` to the consumer run | Explicit, testable, decouples apply order in code | Pipeline plumbing owns the hand-off; stale values possible if wiring lags |
| External parameter registry | A store (configuration service, CDN-published JSON, CMDB) records provided values with owners | Decoupled, discoverable, auditable; works across tools and teams | Another system to keep truthful; freshness depends on publish discipline |
| `terraform_remote_state` data source | Consumer reads the producer root's `outputs` directly from its backend | Explicit output contract; tool-native; zero lookup conventions | Temporal coupling (producer must apply first); **security sting below** |

> [!question]- Think first: A consumer root needs the subnet ID and reads `terraform_remote_state` on the networking root. What access does that grant, and what is the safer ranking?
> **Solution:** It grants read access to every producer output, including sensitive values; Hafner ranks native data-source lookups first, input variables second, and remote state last. Minimize outputs, split secrets into a separate root, and scope the consumer's read identity to that one state object.

The `terraform_remote_state` data source is the built-in bridge: declare the producer's backend type and coordinates, and Terraform reads that root's outputs into the consumer configuration. Hafner names its security sting plainly: **remote-state readers receive every output of the producer root, including sensitive ones**, because the data source reads the whole outputs map through one identity with state-read access. A consumer that needs one subnet ID thereby gains read access to every secret the producer ever exported. Mitigations are architectural, not syntactic: keep producer outputs minimal and deliberate, split secret-bearing outputs into their own tightly-scoped root, and grant the consumer identity read-only access to that one state object.

```hcl
data "terraform_remote_state" "networking" {
  backend = "azurerm"

  config = {
    resource_group_name  = "rg-tfstate-prod-euwe"
    storage_account_name = "sttfstateprod001"
    container_name       = "tfstate"
    key                  = "prod-networking.tfstate"
  }
}
```

```hcl
resource "azurerm_network_interface" "app" {
  name                = "nic-app-prod-euwe-0"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = data.terraform_remote_state.networking.outputs.subnet_id
    private_ip_address_allocation = "Dynamic"
  }
}
```

The two higher-ranked mechanisms deserve concrete shapes before that judgment. A native Azure data-source lookup needs no producer apply at all — the consumer discovers the subnet by the naming convention the networking root guarantees:

```hcl
data "azurerm_subnet" "app" {
  name                 = "snet-app-prod-euwe"
  virtual_network_name = "vnet-prod-euwe"
  resource_group_name  = "rg-prod-networking-euwe"
}
```

An external registry (Morris's integration registry lookup, and Hafner's last resort) publishes the same hand-off as data instead of code coupling. Each producer run writes its outputs with an owner and timestamp, and consumers read the entry matching their environment:

```json
{
  "environment": "prod",
  "producer": "live/prod/networking",
  "run": "2026-12-16T09:00:00Z",
  "outputs": {
    "subnet_id": "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-prod-networking-euwe/providers/Microsoft.Network/virtualNetworks/vnet-prod-euwe/subnets/snet-app-prod-euwe"
  }
}
```

One refinement softens remote state's temporal coupling without removing it: the data source accepts a `defaults` map that supplies fallback values while the producer has never applied, turning a hard first-plan failure into a declared placeholder. Treat defaults as scaffolding for greenfield bootstrap only — a permanent default silently masks a producer that stopped publishing, which is precisely the failure the explicit contract exists to expose.

When does remote state still win? Hafner's answer is Conway's law estates: when distinct teams own distinct layers (network team, database team, security team) and the hand-off is a genuine structured contract — many typed outputs flowing one way from a stable producer — the explicit output interface beats scattered lookups and pipeline string-passing. Keep the call sites in the consumer root (or a thin wrapper module exposing clean outputs) so child modules stay portable, and prefer native data sources whenever the value is discoverable by convention without temporal coupling. Brikman's concrete pattern is `terraform_remote_state` for database address and port outputs, with Terragrunt `dependency` blocks as the ecosystem escalator that also removes backend and input duplication across live folders.

> [!tip] Expert corner
> Glenn's "state of states" audit trail closes the loop remote state leaves open: record each producer run's Git commit, module versions, and output values (tagged, timestamped) so consumers can prove which producer version they consumed and auditors can reconstruct exposure windows after an incident. The outputs contract is the runtime mechanism; the state-of-states log is the evidence that the contract held.

## 5. Keeping the state tree balanced and acyclic

Glenn Chapter 6 names the failure shapes to design against, and Hafner's triplet vocabulary makes them diagnosable. **Tightly coupled states** arise when root A needs root B's outputs and B needs A's (his routing/firewall cycle): every change cascades, applies must double-run, and cycles eventually block planning entirely. **Uneven state trees** graft small leaf roots onto one giant monolith root, so all changes serialize through the big state's lock and review queue. **Too many cooks** puts many teams on one state, producing lock contention, review bottlenecks, and blame diffusion. The last two failure shapes are corollaries of coarse-grained locking theory: Burrows [4] shows that lock service usability degrades when a single lock domain is shared across loosely coupled teams, which is precisely Glenn's argument for partitioning state rather than serializing every team through one backend object.

Let $R$ be the universe of managed resources, partitioned into state roots $S_1, \dots, S_k$ such that $\bigcup_{i=1}^{k} S_i = R$ and $S_i \cap S_j = \varnothing$ for $i \neq j$. Define the blast radius of root $S_i$ as

$$B(S_i) = \{\, r \in R : \text{a failed or compromised apply of } S_i \text{ can mutate } r \,\}$$

where $r$ is an individual cloud resource and a failed apply is any plan/apply error, state corruption, or credential misuse confined to root $S_i$. Under a healthy partition every affected resource is owned by that root, so $B(S_i) \subseteq S_i$, and the estate-wide scenario $B(\bigcup_{i=1}^{k} S_i) = R$ yields the containment inequality

$$B(S_i) \ll B\!\left(\bigcup_{i=1}^{k} S_i\right) \quad \text{whenever } k > 1.$$

Risk-aware drift taxonomies reinforce the same structural logic by classifying divergences according to severity and potential impact rather than treating every change identically [2]; a partitioned estate can contain a high-severity divergence inside one small root instead of exposing the whole resource universe to a single plan.

Sizing failures cut in both directions. **Bloated states** force every routine deploy to spend minutes refreshing thousands of unchanged firewall or DNS rules just to change one app setting, while **too many states** over-split intrinsically coupled objects (such as virtual machines separated from their own NSG rules) until a spreadsheet is needed just to apply them in order. The corresponding practices are balanced states (no branch dominating plan time or lock delay), environment-aligned states (versioned modules plus input variables, never copied code), prompt cleanup of retired states, and domain/lifecycle-aligned boundaries.

Size states by operational signals, not by megabytes: Glenn deliberately gives no resource-count threshold, and instead points at plan duration, lock-delay frequency, number of distinct operating teams (more than one team on one state forces a split, reassignment, or team merger — a decision is unavoidable), and change-frequency skew between compartments. The fix discipline for every coupling problem is one-way flow: foundational layers (accounts, IAM, network core) publish outputs; domain/platform layers consume them; workload layers consume those. New work builds on top of the base in fresh projects wherever possible, which is Glenn's "build on base" evolution pattern and avoids refactor risk in the layers everything depends on.

Inter-stack coupling forms a directed graph $H = (K, F)$ over the set of roots $K = \{S_1, \dots, S_k\}$, with an edge $(S_i, S_j) \in F$ whenever consumer root $S_j$ reads a producer output from $S_i$:

$$H = (K, F), \qquad (S_i, S_j) \in F \iff \text{outputs}(S_i) \cap \text{inputs}(S_j) \neq \varnothing$$

Here $K$ is the set of state roots, $F$ is the set of output-dependency edges, and $\text{outputs}(S_i) \cap \text{inputs}(S_j) \neq \varnothing$ means at least one value exported by $S_i$ is consumed by $S_j$. One-way contracts require $H$ to be acyclic, because any directed cycle $S_1 \to S_2 \to \dots \to S_1$ admits no topological apply order and manifests as the double-apply ritual; dependency faults of this kind belong to the same recurring defect class identified in empirical IaC defect taxonomies [3]. Figure 3 shows the acyclic layered shape.

```mermaid
flowchart LR
    F["Foundational layer (accounts, IAM, core VNet)"] -->|"One-way outputs"| P["Platform layer (shared data, AKS, gateways)"]
    P -->|"One-way outputs"| W1["Workload root A (app tier)"]
    P -->|"One-way outputs"| W2["Workload root B (batch jobs)"]
```

*Figure 3: Acyclic inter-stack dependency graph — foundational layers publish outputs, platform layers consume and republish, and workload roots remain leaves.*

> [!question]- Think first: Plans fail until you apply networking, then app, then networking again. What failure shape is this, and where does the shared value belong?
> **Solution:** Tightly coupled (circular) states — each root consumes the other's outputs; hoist the shared value into the foundational layer's outputs so dependencies flow one way and no double-apply ritual remains.

**Bad:** Letting the app root write a firewall rule into the networking root's state "temporarily," creating a two-way dependency nobody diagrams. **Good:** The networking root publishes subnet IDs and NSG names as outputs; the app root consumes them via `terraform_remote_state` or injected variables, and any rule change the app needs becomes a reviewed networking-root change. One-way contracts keep blast radius at the compartment boundary the file layout promised.

> [!warning] Production/Exam trap
> Circular cross-state dependencies do not fail politely: they fail as empty plans, stale outputs, and double-apply rituals ("apply networking, then app, then networking again"). If the runbook contains that ritual, the state boundary is wrong. Break the cycle by hoisting the shared value into the foundational layer's outputs, and treat any `terraform_remote_state` read of a value produced downstream as a design smell requiring restructuring, not a pipeline ordering problem.

## Key takeaways

- File layout (separate folders, backend keys, and credentials per environment × component) is the production isolation default; it makes the repository a 1:1 map of deployed reality and bounds blast radius by $B(S_i) \ll B(\bigcup_i S_i)$.
- CLI workspaces fork state behind `` `${key}env:${workspace}` `` naming with one shared backend identity — invisible, unseparated, and suitable only for throwaway experiments.
- HCP workspaces are platform run boundaries (state, variables, history, RBAC), a different concept from CLI workspaces despite sharing the word.
- Glenn's five approaches scale one codebase across many states: backend-key variation, distinct `.tfvars`, graduated environments, versioned environment modules, and wildcard jobs for surgery.
- Cross-state sharing ranks data-source lookups above input variables above remote state; `terraform_remote_state` wins for structured one-way contracts between team-owned layers, and the inter-stack dependency graph $H$ must be acyclic.
- Remote-state reads expose *all* producer outputs, including sensitive ones — minimize outputs and scope read identities to single state objects.
- Keep the tree balanced, environment-aligned, and acyclic: foundational layers publish, workloads consume, and no compartment's runbook needs a double-apply ritual.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **5/6** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

Your team proposes CLI workspaces to isolate staging and production. Give Brikman's verdict and two reasons.

> [!success]- Show solution
> **Answer:** "Workspaces are not a suitable mechanism for isolating one environment from another": the active workspace is invisible without `terraform workspace show`, and all workspaces share one backend identity, so there is no per-environment access control and one forgotten `select` destroys the wrong environment.
>
> **Why:** One backend credential and one code copy govern every workspace, so bulkheads collapse at the exact boundary production needs.

### Question 2

With `key = "app.tfstate"` and workspace `prod` on the azurerm backend, which blob holds state?

> [!success]- Show solution
> **Answer:** `app.tfstateenv:prod` — the backend appends `env:<workspace>` directly to the key; the `default` workspace uses the key verbatim.
>
> **Why:** CLI workspace separation is purely a key-suffix convention behind one backend block, not a separate backend identity.

### Question 3

Name Glenn's five approaches to one-codebase-many-states and the default pairing.

> [!success]- Show solution
> **Answer:** Backend-key variation, distinct `.tfvars` files, graduated environments, versioned environment modules, and wildcard jobs — with backend-key variation plus distinct variable files as the everyday default pair.
>
> **Why:** Partial backend configuration chooses which state object, `.tfvars` choose the values, and the remaining three cover piloted rollout and governed surgery.

### Question 4

A consumer root reads `terraform_remote_state` for one subnet ID. What security property must you audit?

> [!success]- Show solution
> **Answer:** The data source exposes every producer output, including sensitive values, to the consumer's identity; minimize producer outputs, split secret outputs into their own root, and scope read access to that single state object.
>
> **Why:** The data source reads the entire outputs map through the consumer's identity, so one network ID request also reads every secret the producer exported.

### Question 5

Rank Hafner's three cross-state mechanisms and state when remote state still wins.

> [!success]- Show solution
> **Answer:** Data-source lookups > input variables > remote state; remote state wins for structured, one-way output contracts between team-owned layers (Conway's-law estates) where the producer is stable and authentically upstream.
>
> **Why:** Native lookups avoid temporal coupling and pipeline plumbing, while remote state's explicit typed outputs pay off only when the hand-off is a lasting interface rather than a one-off value.

### Question 6

Plans keep failing until you apply networking, then app, then networking again. Diagnose and fix.

> [!success]- Show solution
> **Answer:** Tightly coupled (circular) states: each root needs the other's outputs, forcing double-apply rituals; break the cycle by hoisting shared values into the foundational layer's outputs so dependencies flow one way.
>
> **Why:** Two-way cross-state references cannot be satisfied by topological apply order; one-way foundational outputs restore acyclic dependence.

## References

1. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092
2. S. Bhagvanthakur (2026). *Demo: tfdrift — A Severity Taxonomy and Risk Classification Framework for Infrastructure Drift Detection.* IEEE IC2E / arXiv:2608.18173. https://doi.org/10.48550/arXiv.2608.18173
3. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409
4. M. Burrows (2006). *The Chubby Lock Service for Loosely-Coupled Distributed Systems.* 7th USENIX Symposium on Operating Systems Design and Implementation (OSDI '06). https://www.usenix.org/conference/osdi-06/chubby-lock-service-loosely-coupled-distributed-systems

**Next chapter:** Clean state boundaries only hold while nobody touches them — and sooner or later reality drifts, code refactors, and resources arrive pre-created by hand. Continue to [[DevOps/Terraform/03_Engine_And_State/04_State_Surgery_Refactoring_Import_And_Drift|State surgery, refactoring, import, and drift]] to learn the safe procedures — `moved`/`removed`/`import` blocks, state commands, and refresh-only reconciliation — that repair the triplet without destroying data.
