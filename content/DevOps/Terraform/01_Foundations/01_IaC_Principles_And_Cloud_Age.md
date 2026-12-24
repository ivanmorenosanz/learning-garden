---
tags: [terraform, azure, iac, devops, learning, foundations]
created: 2026-12-16
updated: 2026-12-23
source:
  - "Kief Morris, Infrastructure as Code, Ch. 1-4"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., Ch. 1"
  - "Robert Glenn, Terraform at Scale, Ch. 1"
  - "Robert Hafner, Terraform in Depth, Ch. 1"
  - "A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019), A Systematic Mapping Study of Infrastructure as Code Research, arXiv:1807.04872"
  - "M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019), Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry, ICSME 2019"
  - "W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013), Testing Idempotence for Infrastructure as Code, Middleware 2013"
  - "A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020), Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts, ICSE 2020"
---

# 1. IaC principles and the Cloud Age

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 1 — Foundations|Foundations]] · Prev: [[DevOps/Terraform/Terraform|Terraform index]] · Next: [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture|2. Terraform workflow and architecture]]

> [!abstract] Abstract
> Infrastructure as code (IaC) treats infrastructure as software: versioned, reviewed, tested definitions that a convergence engine applies toward a declared desired state. A systematic mapping of the field organizes IaC research into frameworks and tools, adoption, empirical analysis, and testing, and identifies security and defect analysis as critical gaps [1], while industry studies report that practitioners value repeatability yet struggle with testability and maintainability across multi-tool workflows [2]. Formal work models repeated IaC executions as state transitions and tests the idempotence property $f(f(S)) = f(S)$ [3], and a taxonomy of real IaC defects classifies recurring failures into eight categories including configuration data, dependency, idempotency, and security [4]. This chapter establishes the principles behind those mechanisms: why hand-built systems fail at scale, what configuration drift is, and how idempotent, disposable, code-defined infrastructure enables safe continuous change.

**In one sentence:** Infrastructure as Code (IaC) treats infrastructure as software you version, test, and deliver continuously, so you can rebuild and change production safely instead of protecting hand-built servers.

**If you remember only one thing:** design for change, not for first delivery, because production infrastructure will change continually and every design choice either makes that change small and safe or large and frightening.

> [!info] New to infrastructure as code?
> Think of a building blueprint plus a construction crew that follows it exactly the same way every time. The blueprint is your code in Git, the crew is Terraform and your pipeline, and the building is your Azure resources. If the crew must improvise on site, you do not get a building — you get one snowflake after another.

```mermaid
flowchart LR
    A["Desired state in Git (.tf files)"] --> B["terraform plan (refresh and diff)"]
    C["Terraform state (last snapshot)"] --> B
    D["Azure reality (live APIs)"] --> B
    B --> E["Reviewed plan (+ ~ -)"]
    E --> F["terraform apply"]
    F --> D
    F --> C
```

*Figure 1: Infrastructure as code as a closed convergence loop between versioned desired state, recorded state, and live cloud reality.*

## 1. What IaC actually means

IaC defines infrastructure in machine-readable code, stores that code in version control, and creates or changes real resources by processing that code. Production changes never flow only through a portal, only through an ad-hoc laptop script, or only through tribal knowledge in one person's head.

**Bad:** An operator clicks in the Azure portal, tunes a network security group rule, and tells the team in chat.

**Good:** The same rule change arrives as a pull request, passes checks, produces a reviewed plan, and applies through your pipeline from the `main` branch.

That contrast captures the whole subject in miniature. A portal click may be faster for one person today, yet it leaves no reviewable history, no repeatable procedure, and no guarantee that staging and production still match.

IaC therefore spans more than writing `.tf` files, as Figure 1 shows. It includes the code, the version history, the plan you review before applying, the identity that applies it, and the tests that prove the result works. Industry surveys of IaC practitioners confirm that teams adopt these practices for repeatability and auditability, while reporting testability and maintainability as recurring pain points [2].

> [!question]- Think first: A teammate calls a portal-created resource group "fine because the click history is in the Azure activity log." What does IaC require that the activity log does not provide?
> **Solution:** IaC requires the definition to live in versioned, reviewable, testable code and to be applied through a repeatable process. An activity log records what happened after the fact, but it gives you no peer review, no pre-change plan, and no way to rebuild the environment from the repository.

## 2. Iron Age versus Cloud Age

Kief Morris opens *Infrastructure as Code* by contrasting two eras, and the contrast in Table 1 explains why old habits fail in the cloud.

*Table 1: Iron Age versus Cloud Age design assumptions.*

| Dimension | Iron Age (on premises, hand-built) | Cloud Age (API-driven, disposable) |
|---|---|---|
| Scarcity | Hardware is expensive and slow to order | Capacity is an API call that returns in minutes |
| Server lifetime | Years, carefully preserved | Hours to months, routinely replaced |
| Change trigger | Rare capital projects and maintenance windows | Daily continuous delivery and automated scaling |
| Failure assumption | A well-built server should rarely fail | Any component can fail, so you design for replacement |
| Success measure | The first build went live on schedule | The team delivers safe change quickly and repeatedly |
| Knowledge location | In the heads of the operators who built it | In versioned code that anyone on the team can read |

In the Iron Age, a server represented a large capital purchase. You installed an operating system by hand, added roles one by one, documented what you remembered, and then protected that machine because replacing it was painful and expensive.

In the Cloud Age, you create servers, networks, databases, and load balancers through APIs in minutes. The scarce resource is no longer hardware but the team's ability to understand and safely change a growing estate, which Morris calls the shift from a scarcity mindset to a change mindset.

> [!warning] Exam trap
> Do not describe IaC as "using scripts to provision servers faster." Speed of first delivery is the Iron Age goal. The Cloud Age goal is repeatable, reviewable, low-risk change over the whole life of the system.

## 3. Optimize for change, not first delivery

Morris's central claim in Ch. 1 is straightforward: infrastructure changes continually, so design for change. A design that is perfect for the first launch yet terrifying to modify in month three is a failed design.

Optimizing for change means preferring small, separate, independently changeable pieces over one large interlocked project. It means building a new server image and replacing instances instead of patching a running server in place, and it means keeping every environment reproducible from the same code so changes tested in staging behave the same way in production.

It also means measuring delivery the way the DORA research program measures software delivery. Rather than asking only whether the team launched on time, you ask how fast and how reliably the team delivers change. Research on IaC confirms that delivery speed and reliability are engineering outcomes shaped by how teams test and maintain their automation [1].

### The DORA four key metrics

*Table 2: The DORA four key metrics and what each reveals in IaC work.*

| Metric                         | What you measure                                                                              | Healthy direction                 | What it reveals in IaC work                  |
| ------------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------- | -------------------------------------------- |
| Lead time for changes          | Time from code commit to successfully running in production                                   | Shorter                           | Review, plan, and pipeline friction          |
| Deployment frequency           | How often you release infrastructure and application changes                                  | More frequent, in smaller batches | Whether teams fear deploying                 |
| Change fail rate               | Share of deployments that cause a failure needing immediate intervention, rollback, or hotfix | Lower                             | Whether testing and review actually work     |
| Time to restore service (MTTR) | Time to restore service after a failed change                                                 | Shorter                           | Whether rollback and replacement are routine |

Read the four metrics together rather than separately, because a team can deploy daily and still fail constantly, or deploy rarely and recover quickly by luck. Healthy Cloud Age teams improve speed and reliability at the same time, because small batches are easier to test, review, and reverse. DORA now also tracks deployment rework rate as a fifth metric, but these four remain the classic throughput-and-stability pairing from the source books.

**Bad:** A quarterly "infrastructure release train" applies six months of accumulated network, database, and service changes in one weekend window.

**Good:** The same work lands as many small pull requests, each with a short plan, each applied independently, each reversible without a weekend war room.

> [!tip] Expert corner
> When you review a design, ask one question before any technology question: "How will we change this safely next month?" If the honest answer involves a long maintenance window, a hero operator, and crossed fingers, redesign the boundary now while redesign is cheap.

## 4. Morris's three myths

Morris names three myths that keep Iron Age assumptions alive in Cloud Age teams, summarized in Table 3. Each myth sounds reasonable, and each one quietly blocks continuous delivery.

*Table 3: Morris's three myths and their Cloud Age replacements.*

| Myth | What people believe | Why it fails | Cloud Age replacement |
|---|---|---|---|
| Myth 1: Infrastructure rarely changes | You build it once, then leave it alone | Cloud economics, security patches, scaling, and product change force constant change | Design every component for frequent, small, safe change |
| Myth 2: Build first, automate later | Deliver manually now and codify it when you have time | Manual steps become undocumented snowflakes that nobody dares to touch | Define as code from the start, even if the first version is simple |
| Myth 3: Speed trades off against quality | You must choose fast delivery or reliable delivery | DORA research shows small batches improve both speed and reliability | Shrink batch size and automate testing so both improve together |

Myth 1 is the root assumption. If you believe infrastructure rarely changes, you invest in a perfect one-time build and treat later change as an exception; in reality, the exception arrives every week and exposes how fragile the one-time build was.

Myth 2 is the procrastination trap. The manual firewall rule, the hand-tuned virtual machine, and the console-created storage account all work today, yet next quarter nobody can reproduce them, so nobody can change them, and the team routes around them by creating more manual work.

Myth 3 is the false dilemma. Large batches feel efficient because they amortize process overhead, but they hide defects until integration, when defects are most expensive. Small batches cost more process per change and less total pain per release.

> [!question]- Think first: A team delivers one large quarterly infrastructure release reliably after heavy testing. Which Morris myth are they still falling for, and which two DORA metrics stay weak?
> **Solution:** Myth 3, speed trades off against quality, because the team accepts slow batches to feel safe. Lead time for changes stays long and time to restore service (MTTR) worsens, because big releases are harder to reverse and diagnose.

## 5. Morris's three core practices

Against those myths, Morris Ch. 1 sets three core practices that serve as acceptance criteria for any IaC effort you design or review.

1. **Define everything as code.** Every resource, setting, and dependency that production needs must exist in versioned code, including networking, identity, secrets wiring, and monitoring. If a human must remember a manual step, the definition is incomplete.
2. **Continually test and deliver all work in progress.** You build, test, and deliver small increments through a pipeline instead of finishing a huge change in isolation. Work sitting unintegrated on a long-lived branch is risk accumulating in the dark.
3. **Build small, simple pieces that can change independently.** Each component should have one clear purpose, a small interface, and its own deployment lifecycle. Small pieces deploy fast, test fast, fail in isolation, and roll back cleanly.

The third practice drives architecture directly. A single root module that owns networking, databases, clusters, and every application forces every change to risk everything, whereas separate roots with separate state, identities, and explicit outputs let each piece move at its own speed.

> [!info] New to state?
> You will meet the word **state** constantly in Terraform notes. For now, hold this beginner model: state is Terraform's notebook that maps each block of code to the real Azure resource it manages. Theme 1, note 2 explains the mapping in detail.

## 6. Snowflakes and configuration drift

Two failure modes explain most IaC pain, and Morris Ch. 2 names them precisely, as Table 4 summarizes. A **snowflake** is any system that is difficult or impossible to rebuild because its uniqueness is not fully understood; the classic example is a server built by hand over months, patched during incidents, and now too important to touch.

**Configuration drift** is unintended variation that accumulates over time. You create drift when you fix one instance by hand and not its siblings, when you copy code per environment and let the copies diverge, or when you patch a running server in place so its history differs from every other server.

*Table 4: Snowflakes, drift, and their remedies.*

| Failure mode          | How it starts                                          | How it hurts you                                | Antidote                                                           |
| --------------------- | ------------------------------------------------------ | ----------------------------------------------- | ------------------------------------------------------------------ |
| Snowflake server      | Hand-built or hero-fixed under pressure                | Nobody dares upgrade or rebuild it              | Rebuild from improved code now, while the team still remembers why |
| Snowflake environment | Staging patched differently from production            | Tests in staging prove nothing about production | Same code, parameters only — see Section 5                         |
| Configuration drift   | Manual change applied to one instance only             | Next plan proposes a mysterious revert          | Encode the change in code or revert it deliberately                |
| Snowflakes as code    | Folder copied per environment, then edited divergently | Fixes land in some copies and miss others       | One reusable module or stack, many parameterized instances         |

Morris's FoodSpin example makes drift concrete. A staging workaround applied to unblock a deployment never gets reverted, so staging quietly becomes a different system from production; automation that assumes identical environments then struggles everywhere, and the team stops trusting its own test environment.

Robert Glenn's *Terraform at Scale* describes the same failure from the operations side. A hand edit in the portal becomes technical debt with interest, because the next `plan` proposes reverting it — classically discovered on a Friday afternoon during an unrelated emergency change. Empirical defect analysis reinforces the mechanism: a taxonomy of real IaC scripts classifies recurring failures into conditional, configuration data, dependency, documentation, idempotency, security, service, and syntax categories [4], and hand edits outside code surface precisely as configuration-data or idempotency defects on the next run.

**Bad:** You hand-edit one Azure network security group in production to unblock an incident, and you plan to "document it later."

**Good:** You make the incident fix as a pull request, apply it through the pipeline, and let the resulting plan prove that production and code agree again.

> [!warning] Production trap
> Drift is not only a security problem, it is a trust problem. Once plans routinely propose unexplained reverts, reviewers stop reading plans carefully, and the one destructive line in a thousand-line plan sails through unnoticed.

## 7. Cloud Age principles

Morris Ch. 2 distills the Cloud Age into principles you can apply to any cloud and any IaC tool. Glenn reinforces the same list with the operational slogan "livestock, not pets."

### Make everything reproducible

If you cannot rebuild a component from code, you do not fully control it. Reproducibility means a fresh run of the same commit, with the same pinned versions and parameters, produces the same infrastructure. Anything outside that definition — a console click, a forgotten manual step — is a snowflake in waiting.

> [!question]- Think first: Your pipeline rebuilds an environment from the same commit, but the provider version was unpinned and a fresh run produces new resource behavior. Is that reproducible?
> **Solution:** No. Reproducibility includes pinned versions and parameters, not just the same code commit. Unpinned providers mean the same commit can resolve different plugin versions, so the rebuild is not predictable.

### Create disposable things

Treat components as replaceable by design. When replacement is cheap and safe, nobody hugs a snowflake, and upgrades become routine. Disposability is what turns "we can never touch that server" into "we replace it every week."

### Livestock, not pets

Glenn's version of disposability is memorable: servers are **livestock**, not pets. You do not name a server, nurse its unique history, or grieve when it is replaced. You keep the herd healthy by replacing weak animals with identical new ones, and you measure success by time-to-replace.

### Minimize variation

Every unjustified variant multiplies your test surface. Each extra operating system image, database engine, region-specific code copy, or hand-tuned setting demands its own skills, tooling, and verification. Justified variation exists — a specialist analytics database is a deliberate choice — but you should pay for variation consciously and rarely.

Brikman's tool contrast makes the same point mechanically. Mutable configuration tools that patch running servers in place create unique histories per server, while immutable images plus provisioning create identical servers that you replace wholesale. Frequent replacement bounds the drift window to the life of one instance.

### Ensure any procedure is idempotent

An **idempotent** procedure produces the same final result whether you run it once or ten times. Formally, let $f$ map the system state $S$ to the result of one execution of the procedure:

$$f(f(S)) = f(S)$$

Here $S$ is the complete state of the managed resources and their recorded state, $f(S)$ is the state after one run, and $f(f(S))$ is the state after an immediately repeated run. Hummer et al. formalize IaC execution as state-transition functions of this kind and automatically test idempotence across repeated executions [3]. Idempotency is what makes pipelines safe to retry after transient cloud API failures: if an interrupted `terraform apply` leaves a half-built system, you re-run the same command and converge instead of improvising recovery steps.

### Apply software design principles to infrastructure code

Infrastructure code is code. You review it in pull requests, test it before production, refactor it when it tangles, and keep it small enough to understand. Reviewers who would never merge untested application code should never merge an untested thousand-line infrastructure change either.

> [!tip] Expert corner
> Brikman's Golden Rule is the daily operational test of every principle in this section: "`main` should be a 1:1 representation of what is actually deployed in production." Run `terraform plan` in each live root; a clean "No changes" result means code, state, and reality agree.

## 8. The IaC tool taxonomy

Brikman Ch. 1 and Morris Ch. 4 both warn against asking one tool to do every job, and Hafner Ch. 1 repeats the warning for Terraform specifically: Terraform is a provisioning tool, not a universal automation hammer. Table 5 separates the categories by lifecycle stage.

*Table 5: IaC tool categories by lifecycle stage.*

| Tool category | Job in one sentence | Typical tools | What it does not do |
|---|---|---|---|
| Provisioning | Create and change cloud resources through APIs | Terraform, OpenTofu, Pulumi, CloudFormation, Bicep/ARM | Configure guest operating systems deeply or roll out application versions |
| Configuration management | Converge the inside of existing servers to a desired setup | Ansible, Chef, Puppet | Provision cloud resources through provider APIs |
| Server templating | Bake a bootable machine image with everything installed | Packer, Azure Image Builder, Docker image builds | Keep running servers up to date after boot |
| Orchestration | Run, scale, heal, and roll out workloads continuously | Kubernetes/AKS, VMSS upgrade policies, Container Apps revisions | Model one-off cloud resource graphs declaratively |
| Cloud-provider-native IaC | Provision with the provider's own language and APIs | Azure Bicep and ARM templates, AWS CloudFormation | Stay portable across clouds or reuse one workflow everywhere |

Read the table by lifecycle stage rather than by brand loyalty. Provisioning answers "what cloud resources exist?", configuration management answers "what is installed and configured inside the machine?", templating answers "what exact bytes boot?", and orchestration answers "how do running workloads release safely?"

### A concrete Azure composition

A realistic Azure estate composes all four categories, as Figure 2 shows, and no single tool pretends to be the others.

1. **Packer** builds a hardened Azure managed image from a Marketplace base image, with the runtime and application baked in.
2. **Terraform** provisions the virtual network, load balancer, Key Vault, managed identity, and virtual machine scale set that launches instances from that image.
3. **Ansible** (or cloud-init) handles the small amount of in-guest convergence that baking cannot express, such as joining monitoring agents on first boot.
4. **AKS or VMSS rolling upgrade policies** roll the workload forward, health-check new instances, and remove old ones without downtime.

```mermaid
flowchart LR
    A["Packer builds image"] --> B["Terraform provisions Azure resources"]
    B --> C["Ansible or cloud-init converges the guest"]
    C --> D["VMSS or AKS rolls out instances"]
    D --> E["Health checks gate rollout"]
    E --> F["Old instances terminate"]
```

*Figure 2: A composed Azure delivery pipeline from image baking through provisioning, guest convergence, and orchestrated rollout.*

**Bad:** You stretch Terraform with SSH provisioners and shell scripts until provisioning, configuration, and deployment tangle into one brittle `apply`.

**Good:** Packer owns the image, Terraform owns the cloud resources, the orchestrator owns rollout, and each tool stays inside the job it does best.

> [!warning] Exam trap
> The exam loves the sentence "Terraform is a configuration management tool." It is false. Terraform provisions infrastructure through provider APIs; configuration management tools such as Ansible converge existing machines. Terraform can bootstrap configuration, but that is not its category.

Cloud-provider-native tools deserve one extra caution. Bicep and ARM templates are excellent inside Azure, and CloudFormation is excellent inside AWS, but the language and workflow change with every provider. HashiCorp's multi-cloud argument for Terraform is one consistent workflow and state model across providers, at the cost of learning provider-specific resources for each cloud — Glenn's sixth misconception in Section 9.

## 9. Glenn's six Terraform misconceptions

Robert Glenn lists six misconceptions that cause real damage in estate reviews, and each one deserves explicit correction in a design meeting.

1. **"Terraform continuously monitors and corrects deviations."** The Terraform CLI does not monitor anything between runs. Drift appears only when you next run `plan` or apply, unless a hosted platform such as HCP Terraform schedules drift detection for you.
2. **"Terraform knows my whole estate and avoids name collisions."** Terraform manages exactly what you encode. It cannot see unmanaged resources, and two configs that choose the same globally unique Azure name will collide at apply time.
3. **"Terraform fills security gaps."** Terraform faithfully applies insecure configuration. Scanners suggest safer HCL, policy checks block bad plans, but Terraform itself is not a security scanner.
4. **"Terraform rotates keys and credentials when they expire."** Terraform has no clock-driven credential lifecycle. You rotate secrets with Key Vault, a secrets manager, workload identity, or a pipeline — never by hoping `apply` notices an expiration date.
5. **"Terraform stops me doing something foolish."** Terraform will destroy a production database if your reviewed plan says so. Guardrails come from review, policy, least-privilege identities, and `prevent_destroy` used sparingly — not from the tool's judgment.
6. **"Terraform abstracts away cloud differences."** Providers are cloud-specific. An Azure virtual network, subnet layout, and load balancer are not copy-paste portable to AWS, even though the HCL workflow feels familiar.

> [!info] New to drift detection?
> Teams often say "Terraform detected drift" as if the tool watched production all night. In CLI terms, drift *detection* means your next `plan` refreshes state from Azure and shows differences. If nobody runs `plan`, nobody detects anything.

Glenn pairs these misconceptions with a blunt definition of technical IaC debt: anything done outside Terraform to Terraform-managed resources must be addressed in code before the project can move forward. Empirical defect taxonomies explain why this debt is dangerous: valid syntax does not prevent security or configuration-data faults, which recur as distinct IaC defect categories [4], and systematic mapping identifies security and defect analysis as gaps that tooling alone does not close [1]. The debt always collects interest at the worst possible moment.

> [!question]- Think first: A security team asks whether Terraform can enforce that every storage account uses HTTPS-only transport. Which misconception are they making, and what should you offer instead?
> **Solution:** Misconception 3: Terraform fills security gaps. Terraform applies whatever HCL says, so the fix is a static scanner, policy-as-code on the plan, and validation rules that block insecure configuration — not Terraform itself.

## 10. Terraform versus OpenTofu

You cannot study modern Terraform honestly without the fork, and Hafner Ch. 1 plus Glenn Ch. 1 both treat Terraform and OpenTofu as first-class citizens. The history explains today's tooling split, and Table 6 compares the two engines.

### History in four steps

HashiCorp released Terraform under the Mozilla Public License 2.0 (MPL-2.0), and the community built an enormous provider ecosystem around it. From roughly 2021, contributors felt that pull-request responsiveness declined despite Terraform's growth. In August 2023 HashiCorp moved Terraform 1.6 and later versions to the Business Source License (BSL).

Within weeks, more than 150 companies and hundreds of maintainers signed a manifesto and forked the last MPL-2.0 codebase, Terraform 1.5.x. That fork became OpenTofu 1.6.0, now stewarded by the Linux Foundation, while HashiCorp continued Terraform under BSL.

### License, compatibility, and file flavors

*Table 6: Terraform versus OpenTofu across license, compatibility, and file handling.*

| Dimension | Terraform | OpenTofu |
|---|---|---|
| License | BSL from 1.6: source-visible, free for internal use, no competing hosted or embedded offering without a HashiCorp license | MPL-2.0: open source, permissive for hosted offerings |
| Providers and libraries | Largely still MPL-2.0, including most providers | MPL-2.0, same provider ecosystem |
| Compatibility | The reference implementation for HCL, CLI, and state formats | Drop-in superset: same language and CLI, plus its own features |
| Switching cost | Moving Terraform code to OpenTofu is easy | Moving back gets hard once you use OpenTofu-only features |
| Hosted platforms | HCP Terraform managed runs execute the Terraform binary only | Most third-party automation platforms offer an OpenTofu engine for 1.6 and later |
| File extension | Reads `.tf` files and ignores `.tofu` files | Reads `.tf` files, and a `.tofu` file shadows a same-base `.tf` file |

The shadowing rule deserves care. If you keep `network.tf` and `network.tofu` side by side, OpenTofu loads `network.tofu` and ignores `network.tf`, while Terraform loads `network.tf` and ignores `network.tofu`. That behavior is a deliberate portability escape hatch — and a beginner trap when you edit the file your engine is not reading.

> [!tip] Expert corner
> Hafner's practical advice is to validate with both engines in CI so switching stays cheap. Run `terraform fmt -check` and `tofu fmt -check` to compare engines, then run `validate` with whichever engine you ship — and decide deliberately which single engine applies production changes.

## Key takeaways

- IaC is versioned, reviewed, tested code that creates infrastructure through automation, never portal clicks remembered by one operator.
- Optimize for change, not first delivery, and prove it with the DORA four key metrics: lead time for changes, deployment frequency, change fail rate, and time to restore service (MTTR).
- Reject Morris's three myths: infrastructure does change constantly, automation cannot wait, and speed plus quality improve together in small batches.
- Practice Morris's three disciplines: define everything as code, continually test and deliver, and build small independently changeable pieces.
- Snowflakes and configuration drift are the core failure modes, and livestock-not-pets replacement is the core remedy.
- Terraform provisions, Packer templates servers, Ansible configures guests, and orchestrators roll out workloads — compose tools instead of stretching one.
- Glenn's six misconceptions warn you that Terraform neither monitors, secures, rotates, nor understands your whole estate by itself.
- Terraform uses BSL and OpenTofu uses MPL-2.0, they are largely compatible today, and a `.tofu` file shadows its same-base `.tf` file under OpenTofu.

## Chapter exam

Close your notes and AI chat before answering. Aim for at least **6/7** cleanly before ticking this skill in [[DevOps/Terraform/00_Study_Plan|the study plan]].

### Question 1

A designer proposes one giant root module for networking, databases, and all applications because "one apply is simpler." Which core practice and which DORA metrics warn against this?

> [!success]- Show solution
> **Answer:** The small, independently changeable pieces practice warns against it, and lead time for changes plus change fail rate expose the cost.
>
> **Why:** One giant root makes every change slow, risky, and hard to review, because a single plan and apply touches everything at once. Smaller roots with separate state let each piece change and roll back on its own.

### Question 2

An operator hand-fixes one production server during an incident. Name the failure mode and the correct follow-up.

> [!success]- Show solution
> **Answer:** That is configuration drift creating a snowflake. Encode the fix in code through a reviewed change, or revert the server, so code and reality agree again.
>
> **Why:** The manual fix is invisible to version control, so the next plan proposes a mysterious revert or the server becomes a unique system nobody dares rebuild.

### Question 3

A teammate says "We will automate later; first let us click through the portal launch." Which Morris myth is this, and why does it fail?

> [!success]- Show solution
> **Answer:** Myth 2, build first and automate later. Manual steps become undocumented snowflakes that resist later automation, so you define as code from the start.
>
> **Why:** The first manual launch sets the shape of the environment and the habits around it; codifying it afterward is slower and risks silently reproducing only what someone remembers.

### Question 4

Your pipeline deploys daily but every third release causes an incident. Against the DORA metrics, what do you conclude?

> [!success]- Show solution
> **Answer:** Deployment frequency looks healthy while change fail rate and time to restore service do not. Frequency alone proves nothing, so you shrink batch size and improve testing and rollback.
>
> **Why:** Throughput metrics only mean something paired with stability metrics; frequent risky releases still cost the business in outages and slow recovery.

### Question 5

In an Azure design, which tool bakes the virtual machine image, which provisions the scale set, and which rolls instances forward?

> [!success]- Show solution
> **Answer:** Packer bakes the image, Terraform provisions the Azure resources including the VMSS, and the VMSS rolling upgrade policy rolls instances forward behind health checks.
>
> **Why:** Each tool one owns one lifecycle stage: templating produces bootable bytes, provisioning creates cloud resources, and orchestration replaces instances safely.

### Question 6

You rename `network.tf` to `network.tofu` with different content and run Terraform. What happens, and what changes under OpenTofu?

> [!success]- Show solution
> **Answer:** Terraform ignores the `.tofu` file and applies the old `.tf` behavior if it still exists, or nothing from that pair. OpenTofu loads the `.tofu` file and shadows the same-base `.tf` file.
>
> **Why:** Each engine only reads its own extension, so editing the file your engine is not reading is a silent no-op trap; keep one deliberate engine per root.

### Question 7

An Azure reviewer asks whether Terraform will notice that someone changed a network security group rule in the portal overnight while nobody ran Terraform. Which misconception applies, and what command actually detects the drift?

> [!success]- Show solution
> **Answer:** Misconception 1: Terraform continuously monitors and corrects deviations. Run `terraform plan` to refresh state from Azure and show the difference.
>
> **Why:** The CLI has no background watcher; drift becomes visible only when a plan or apply reads Azure again, or when a hosted platform schedules drift detection for you.

## References

1. A. Rahman, R. Mahdavi-Hezaveh, and L. Williams (2019). *A Systematic Mapping Study of Infrastructure as Code Research.* Information and Software Technology (preprint: arXiv:1807.04872). https://arxiv.org/abs/1807.04872
2. M. Guerriero, M. Garriga, D. A. Tamburri, and F. Palomba (2019). *Adoption, Support, and Challenges of Infrastructure-as-Code: Insights from Industry.* IEEE International Conference on Software Maintenance and Evolution (ICSME 2019). https://doi.org/10.1109/ICSME.2019.00092
3. W. Hummer, F. Rosenberg, F. Oliveira, and T. Eilam (2013). *Testing Idempotence for Infrastructure as Code.* ACM/IFIP/USENIX International Middleware Conference (Middleware 2013). https://doi.org/10.1007/978-3-642-45065-5_19
4. A. Rahman, E. Farhana, C. Parnin, and L. Williams (2020). *Gang of Eight: A Defect Taxonomy for Infrastructure as Code Scripts.* IEEE/ACM International Conference on Software Engineering (ICSE 2020). https://doi.org/10.1145/3377811.3380409

**Next chapter:** [[DevOps/Terraform/01_Foundations/02_Terraform_Workflow_And_Architecture|2. Terraform workflow and architecture]] takes these principles into the engine itself — declarative desired state, the code–state–reality triplet, provider plugins, and the `init` to `destroy` workflow you will run in every later note.
