---
type: course
domain: AI
level: fundamentals
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "README.md"
  - "ROADMAP.md"
  - "AGENTS.md"
  - "LESSON_TEMPLATE.md"
  - "requirements.txt"
  - "package.json"
  - "scripts/project_test.py"
  - "phases/00-setup-and-tooling/01-dev-environment/code/verify.py"
  - "phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.py"
  - "phases/00-setup-and-tooling/12-debugging-and-profiling/code/debug_tools.py"
  - "phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py"
  - "Huyen (2025), AI Engineering: Building Applications with Foundation Models, O'Reilly"
  - "Goodfellow, Bengio & Courville (2016), Deep Learning, MIT Press"
  - "Williams, Waterman & Patterson (2009), Roofline: An Insightful Visual Performance Model for Multicore Architectures"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/INDEX|AI From Scratch MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]]"
  - "[[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]]"
  - "[[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack|AI Engineering: intro to the stack]]"
  - "[[AI/03_Labs_And_Practice/AI_From_Scratch/01_Flagship_Projects_And_Capstones|Flagship projects]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - course
  - setup
  - tooling
  - repo-architecture
created: 2026-12-22
updated: 2026-12-24
---

# 01 — Repo architecture, setup, and tooling

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 1 — Foundations: setup, math, and classical ML|Theme 1 — Foundations]] · Prev: [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]] · Next: [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]]

> [!abstract] Abstract
> A build-from-scratch AI curriculum is itself an engineering system: it needs a stable lesson contract, route-aware environment probes, secret-safe API demonstrations, numeric debugging tools, and an offline staged grader so that 542+ lessons stay coherent and reproducible [1]. This chapter maps the repository layout of `rohitg00/ai-engineering-from-scratch`, traces its stdlib-first validation pipeline from `verify.py` through `audit_lessons.py` and `project_test.py`, and explains how generated surfaces such as `site/data.js` and `catalog.json` must be left to automation. It also establishes the engineering discipline reused in every later chapter: keep credentials in environment variables, make numeric failures visible with shape, NaN, gradient, timing, and memory probes, and demand executable evidence before trusting a framework [1][2]. The chapter closes with a runnable verification drill that modifies the stdlib toolkit and proves the change without third-party dependencies.

**In one sentence:** AI Engineering from Scratch is a 20-phase, 542-lesson curriculum where every algorithm is built from raw math in runnable code before you compare it with a production library, and every lesson ships a reusable artifact.

**If you remember only one thing:** Treat the repository as a few consistent contracts (phase/lesson folders, `docs/en.md` explainer, runnable `code/`, 6-question `quiz.json`, `outputs/` artifact) connected by a stdlib-first validation pipeline, not as a loose pile of files.

> [!info] New to the repository layout?
> Think of the curriculum as a large library with one catalog rule: every book sits on the same shelf in the same order, has a title page (`docs/en.md`), a working exhibit (`code/`), a short quiz (`quiz.json`), and a take-home item (`outputs/`). A librarian script walks the shelves and rejects any book missing a piece, so no single lesson can quietly drift out of shape.

```mermaid
flowchart LR
  REPO["Repository root"] --> PH["phases/: 20 phases of lessons"]
  REPO --> PROJ["projects/: 80+ workbooks and 3 staged graders"]
  REPO --> SCR["scripts/: stdlib validation and grading"]
  REPO --> MAN["manuals/ and learning-paths/"]
  REPO --> SK["skills/ and outputs/"]
  PH --> LESSON["One lesson: docs/en.md + code/ + quiz.json + outputs/"]
  LESSON --> RUN["Run locally and keep evidence"]
  RUN --> GRADE["scripts/project_test.py stages"]
```

*Figure 1: Top-level repository architecture showing the five content surfaces, the fixed lesson contract inside every phase folder, and the offline grader that turns learner code into stage evidence [1].*

## Prerequisites

- Comfort reading small, dependency-free Python files and running commands from the repository root.
- Basic terminal fluency: changing directories, reading exit codes, and setting environment variables.
- Basic Git knowledge, because the curriculum workflow is structured around commits and per-PR validation.
- Orientation from [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00 — Study plan]] and [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]].
- Optional background on AI concepts from [[AI/00_MOCs/MOC_AI|AI]] and [[AI/01_Courses/AI_Engineering_Huyen/01_Foundations_And_Models/01_Intro_To_AI_Engineering_And_The_Stack|the AI engineering stack]].

## 1. What the repository is and how it is organized

The repository is a curriculum, not an application: `AGENTS.md` states that the lessons are the product and every structural rule exists to keep 542 lessons coherent over time. The core promise is the "Build It / Use It" split. You implement the algorithm from scratch first, then run the same operation through a production library so the framework stops feeling like a black box. Each lesson also ships an artifact under `outputs/` (a prompt, skill, agent, or MCP server) that you can keep and reuse.

The top-level layout separates content, automation, and generated surfaces. `phases/` contains the 20 phases with lesson folders; `README.md` is the public face whose counts auto-sync; `ROADMAP.md` tracks per-lesson status; `glossary/terms.md` holds canonical terms; `site/` builds the website data; `scripts/` holds stdlib-first automation; `learning-paths/` holds JSON route manifests; `manuals/` holds pinned-version manuals; `projects/` holds graded projects; `certifications/` holds certification curricula; and `skills/` holds AI tutor skills.

| Surface | Path | Role |
|---|---|---|
| Phase and lesson content | `phases/NN-phase-slug/NN-lesson-slug/` | `docs/en.md`, runnable `code/`, `quiz.json`, and `outputs/` |
| Public overview | `README.md` | Learning routes, phase tables, setup commands, lesson counts |
| Status tracker | `ROADMAP.md` | Per-phase and per-lesson status glyphs parsed by the site build |
| Contribution contract | `AGENTS.md` | Repo layout, hard rules, dependency allowlist, validation gates |
| Lesson template | `LESSON_TEMPLATE.md` | Folder structure, documentation beats, code and output conventions |
| Python dependencies | `requirements.txt` | Course-wide packages such as `numpy`, `torch`, and provider SDKs |
| Website tooling | `package.json` | Node 20+ build dependencies for the static site |
| Learning routes | `learning-paths/*.json` | Ordered manifests such as `learning-paths/model-context-protocol.json` |
| Manuals | `manuals/AUTHORING.md` | Contract for pinned-version manuals and capture kits |
| Tutor skills | `skills/<name>/SKILL.md` | `start-learning`, `learn`, `course-guide`, and related tutors |
| Project grader | `scripts/project_test.py` | Offline stage-based grading for `projects/` |
| Validation scripts | `scripts/audit_lessons.py`, `scripts/lesson_run.py`, `scripts/build_catalog.py` | Invariant checks, Python smoke checks, and filesystem catalog |

*Table 1: The repository's content, automation, and tooling surfaces, with the path and responsibility of each.*

A lesson follows one tight learning loop. The loop is deliberately repetitive: whether the topic is linear algebra or retrieval evaluation, the order is the same and the evidence requirement is the same.

```mermaid
flowchart LR
  A["Problem: a concrete pain where a framework hides the failure"] --> B["Concept: diagrams and plain-language intuition"]
  B --> C["Build It: implement with raw math and stdlib-first code"]
  C --> D["Use It: run the same operation through a production library"]
  D --> E["Ship It: produce a reusable prompt, skill, agent, or MCP server"]
  E --> F["Keep evidence: command, working directory, exit code, output, changed artifact"]
```

*Figure 2: The six-step lesson loop enforced by every phase folder, from concrete problem statement to retained runnable evidence [1][2].*

The repository rules in `AGENTS.md` explain why the layout is strict. Lesson folders must contain `docs/en.md` with an H1 and lesson frontmatter, a non-empty `code/` directory, a valid `quiz.json`, and an `outputs/` folder. Fenced code blocks need a language tag. Diagrams use Mermaid or SVG only, never ASCII box drawing. The dependency allowlist is intentionally small: Python uses `numpy`, `torch`, `h5py`, `zstandard`, `safetensors`, and the standard library; TypeScript uses `hono`, `zod`, `ws`, `@hono/node-server`, and Node 20+ stdlib; Rust is stdlib only; Julia uses stdlib modules.

Generated surfaces are a classic trap. `site/data.js` is rebuilt by CI on the main branch, `catalog.json` is gitignored, and `README.md` lesson counts are auto-fixed on merge. Editing generated outputs by hand creates drift and will be overwritten.

**Bad:**

```text
Edit site/data.js and catalog.json directly, then commit them with a new lesson.
```

**Good:**

```text
Update phases/NN-phase/NN-lesson/, add the lesson link row in README.md,
update ROADMAP.md, and let CI rebuild site/data.js and catalog.json.
```

The lesson contract in `AGENTS.md` also fixes the quiz shape: exactly 6 questions, one `pre`, three `check`, and two `post`, with a zero-indexed `correct` field. The `scripts/check_quiz_bias.py --check` gate flags questions where the correct option is strictly the longest and beats the next-longest by at least max(10 characters, 20%). `LESSON_TEMPLATE.md` describes the documentation beats (`The Problem`, `The Concept`, `Build It`, `Use It`, `Ship It`, `Exercises`, `Key Terms`, `Further Reading`) and the `outputs/` frontmatter shapes for prompts and skills.

> [!warning] Technical rigor note — generated surfaces and the stdlib-first dependency boundary
> The repository is a snapshot of a moving curriculum: counts such as 542 lessons, 523 complete in `ROADMAP.md`, and the exact allowlist in `AGENTS.md` are verified against that snapshot and can change upstream. Always re-read `README.md`, `ROADMAP.md`, and `AGENTS.md` before opening a pull request rather than trusting a cached number, and never treat a local `catalog.json` or `site/data.js` edit as a source change because CI overwrites both.

## 2. Setup, preflight checks, and dependency boundaries

Setup is route-aware instead of "install everything". `phases/00-setup-and-tooling/01-dev-environment/code/verify.py` defines three frozen dataclasses: `Result(ok, detail)`, `Probe(label, run, fix)`, and `Route(label, required, optional, next_command, manual)`. A `Route` lists only the required checks for a chosen path, the optional checks needed later, a printed `next_command`, and optional manual checks.

The probe system works like this. `command_result(command, minimum_major)` finds a binary with `shutil.which`, runs `<command> --version` with a 5-second timeout, and optionally parses the first integer as a major version.

`python_result()` checks `sys.version_info < (3, 11)` and reports the active executable. `module_result(module)` calls `importlib.util.find_spec`. `gpu_result()` checks whether `torch` is installed, then reports CUDA, Apple MPS, or CPU-only. The `PROBES` dictionary maps stable keys such as `python`, `git`, `node`, `npx`, `cargo`, `julia`, `numpy`, `matplotlib`, `jupyter`, `torch`, and `gpu` to `Probe` objects with corrective `fix` commands.

The `ROUTES` dictionary maps route names to requirements. The `beginner` route requires `python` and `git`; `ml-foundations` requires `python`, `git`, and `numpy`; `llm-engineering`, `agents`, and `mcp` each pull in Node only as optional or later; `agent-skills` requires `python`, `git`, `node`, and `npx` plus manual host and scope checks; `certification` points at `certifications/claude/GETTING_STARTED.md`. The `main()` function prints `PASS`, `FAIL`, or `LATER` per probe, returns exit code 0 only when every required check passes, and prints the route's `next_command` on success.

Run the preflight from the repository root before the first lesson:

```bash
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner --show-later
```

The `--show-later` flag inspects the optional or later tools without turning them into failures. That separation is the point: a missing GPU or Rust toolchain should not block the beginner route. When a required check fails, the output includes both the detected reason and a corrective command such as `uv python install 3.12` for Python or the platform-specific Git install command.

> [!question]- Think first: Why does `verify.py` treat `torch` and `gpu` as optional for the `beginner` route instead of failing the preflight when they are missing?
> **Solution:** The route is defined around what the starting lessons actually execute. `beginner` only needs `python` and `git`, and the starting lesson `vectors.py` is dependency-free. Marking heavy packages as optional keeps the entry barrier low while still letting you inspect later needs with `--show-later`. It also mirrors the repository's stdlib-first philosophy: install a dependency when the lesson needs it, not before.

The broader dependency story spans two files. `requirements.txt` lists the course-wide Python packages such as `numpy>=1.24`, `matplotlib>=3.7`, `torch>=2.0`, `transformers>=4.30`, `scikit-learn>=1.3`, `anthropic>=0.25`, and `openai>=1.0`. `package.json` describes the site build only: Node `>=20` and devDependencies such as `esbuild`, `pagefind`, `pyodide`, and `shiki`. The TypeScript project runner in `scripts/project_test.py` separately checks that Node.js 22.18 or later is available for TypeScript stages.

## 3. Calling an API safely and honestly

`phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.py` shows the two ways to talk to a provider API: through an SDK and through raw HTTP. The module reads `MODEL = os.environ.get("LLM_MODEL", "claude-sonnet-5")` so you can override the model without editing code. `call_with_sdk()` imports `anthropic`, creates a client with `anthropic.Anthropic()`, calls `client.messages.create(model=MODEL, max_tokens=256, messages=[...])`, and prints `response.content[0].text` plus token usage from `response.usage.input_tokens` and `response.usage.output_tokens`.

`call_raw_http()` makes the same request with only the standard library. It reads `ANTHROPIC_API_KEY` from the environment, sets headers `Content-Type: application/json`, `x-api-key`, and `anthropic-version: 2023-06-01`, encodes a JSON body with `json.dumps(...).encode()`, and sends it to `https://api.anthropic.com/v1/messages` using `urllib.request.Request` and `urllib.request.urlopen`. The response is parsed with `json.loads` and the text is read from `result["content"][0]["text"]` with usage under `result["usage"]`. Comparing the two paths teaches what the SDK wraps: authentication header, version header, JSON serialization, and response parsing.

Credentials belong in environment variables, never in source files. The file degrades gracefully when a key or package is missing: `call_with_sdk` prints an install hint on `ImportError`, and `call_raw_http` prints a message when `ANTHROPIC_API_KEY` is unset. That self-terminating behavior matches the lesson contract in `AGENTS.md`, which requires demos to exit cleanly without hanging on missing API keys or interactive input.

**Bad:**

```python
API_KEY = "sk-ant-..."
client = anthropic.Anthropic(api_key=API_KEY)
```

**Good:**

```python
client = anthropic.Anthropic()
api_key = os.environ.get("ANTHROPIC_API_KEY")
if not api_key:
    print("Set ANTHROPIC_API_KEY environment variable first")
    return
```

When you run the file, expect the SDK path to fail politely if `anthropic` is not installed and the raw HTTP path to fail politely if the key is not set. That is intentional: the lesson is about the request shape and secret handling, not about hiding missing prerequisites. Run it from the repository root with:

```bash
python3 phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.py
```

## 4. Debugging, profiling, and the standard-library toolkit

AI debugging differs from ordinary debugging because failures are numeric and silent. Shapes do not match, gradients explode or vanish, losses turn into `nan`, tensors land on the wrong device, and memory grows without an obvious leak. `phases/00-setup-and-tooling/12-debugging-and-profiling/code/debug_tools.py` collects the small tools that make those failures visible. The module sets up structured logging with `logging.basicConfig` and guards PyTorch imports with a `try/except ImportError` that sets `HAS_TORCH`.

The toolkit's functions cover the common failure classes. `debug_print(name, tensor)` prints shape, dtype, device, min, max, mean, and whether any value is `nan`. `Timer` is a context manager using `time.perf_counter()` that prints elapsed time on exit. `check_shapes(model, sample_input)` registers forward hooks on every named module and prints the input and output shapes for each layer, then removes the hooks.

`detect_nan(model, loss, step)` scans gradients for `nan` and `inf`. `check_devices(model, *tensors)` compares each tensor's device against the first model parameter. `check_gradient_health(model)` accumulates the total gradient norm and warns on gradients larger than 100 or exactly zero.

The demos in `debug_tools.py` are runnable drills. They include tensor print debugging, timing 1000x1000 and 5000x5000 matrix multiplies, `tracemalloc` memory tracking, forward-hook shape checking on a `nn.Sequential`, NaN detection on a real and simulated loss, device mismatches, gradient health, GPU memory reporting, structured logging, and the conditional `breakpoint()` pattern. When PyTorch is absent, `main()` runs only the `tracemalloc` and logging demos and returns exit code 1 after printing the install hint. That guard keeps the file runnable in a minimal environment.

The standard-library engineering patterns that later lessons reuse live in `phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py`. It defines `LABEL_FIELD = "label"` and a frozen dataclass `Record(features: tuple[float, ...], label: int)`. `make_dataset` generates two Gaussian clusters; `record_to_row` and `row_to_record` convert between records and dict rows; `save_records` and `load_records` round-trip CSV and JSON and reject unsupported suffixes; `train_test_split` shuffles with a seed and guarantees at least one test and one train item; and `batches` yields mini-batches via `itertools.islice` with an optional `drop_last`.

The numerical helpers are deliberately tiny. `dot(a, b)` uses `zip(a, b, strict=True)` so mismatched lengths raise instead of silently truncating. `mean`, `std`, and `column_stats` operate on plain sequences.

`make_standardizer` returns a closure that centers and scales each column and substitutes 1.0 when a standard deviation is zero. `fit_centroids`, `squared_distance`, `predict`, and `accuracy` implement a nearest-centroid classifier that makes the effect of scaling concrete. `best_time(fn, *args, repeat=5)` keeps the minimum of repeated timings, and `peak_bytes(fn)` uses `tracemalloc.get_traced_memory()[1]`.

The file also makes performance differences measurable rather than assumed. It compares `dot_index_loop`, the generator-based `dot`, and `dot_map` using `sum(map(operator.mul, a, b))` on 200,000 floats. It compares `sum_squares_list` with `sum_squares_generator` using `peak_bytes`. `run_demo` returns a summary covering round-trip equality, split overlap, batch sizes, standardized means, raw versus standardized nearest-centroid accuracy, timings, and peak memory, and `format_report` renders it. Run it with:

```bash
python3 phases/00-setup-and-tooling/12-debugging-and-profiling/code/debug_tools.py
python3 phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py
```

> [!question]- Think first: Why does `dot` use `zip(a, b, strict=True)` instead of a plain loop over `range(len(a))`, and what failure mode does it eliminate?
> **Solution:** `strict=True` raises when the two sequences have different lengths. A plain index loop over `len(a)` would either raise an `IndexError` late on `b[i]` or, in zip-without-strict, silently drop the tail. In ML code, silently truncating a feature vector is far worse than a loud error because it can produce plausible-looking wrong numbers. The explicit length check makes dimension mismatches fail fast.

Fast failures are especially important in the timing and memory demonstrations that follow.

> [!warning] Technical rigor note — profiling scope and the roofline mental model
> Timing 1000×1000 versus 5000×5000 matrix multiplies in pure Python teaches overhead separation but does not measure accelerator throughput; production kernel analysis uses the roofline model, which bounds achievable performance by the minimum of peak compute and memory-bandwidth limits [3]. Treat `Timer` and `tracemalloc` as first-pass localization tools, then confirm hot spots with a profiler and, for GPU work, with device-level timing and memory counters.

## 5. Projects, shipped artifacts, and the validation pipeline

Projects turn lessons into staged, graded builds. `scripts/project_test.py` loads a manifest from `projects/<project_id>/project.json`, validates the project ID with the slug regex `^[a-z0-9]+(?:-[a-z0-9]+)*$`, and checks that every path stays inside its root using `contained(root, candidate)`. `load_project` verifies that the manifest `id` matches the directory and that `stages` is non-empty with unique slug IDs. `runner_specs` resolves each stage's language, runner `argv`, timeout, and required executables, where `LANGUAGES` is `{"python", "typescript", "rust", "go"}`.

Grading is offline and standard-library first. `runner_result` builds a command per language: Python runs `unittest discover`, TypeScript runs `node --experimental-strip-types --test-reporter=tap --test` after a Node 22.18+ version check, Rust compiles each `*.rs` test with `rustc --edition 2021 --test`, and Go copies the workspace and runs `go test -json ./...`. It injects `PROJECT_WORKSPACE`, `PROJECT_ROOT`, `PROJECT_STAGE`, and `PYTHONPATH`, probes optional dependencies such as `python:` and `node:` packages, and parses test counts with `test_counts`. `summarize_failure` extracts `NotImplementedError`, import failures, and assertion lines into a short reason.

```mermaid
flowchart TD
  A["Learner workspace passed with --path"] --> B["load_project() validates projects/{id}/project.json"]
  B --> C["runner_specs() resolves language, argv, timeout, and requires"]
  C --> D["runner_result() prepares env and runs stage tests"]
  D --> E["test_counts() parses tests and skips"]
  E --> F["run_stage() aggregates runner status"]
  F --> G["report JSON with schemaVersion 1"]
  G --> H["certificateEligible true only when all stages pass in learner mode"]
```

*Figure 3: The offline staged grading pipeline in `scripts/project_test.py`, from manifest validation and runner resolution to the certificate-eligibility decision [1].*

`init_workspace` copies starter files from each stage's `starter/` directory into a learner workspace and refuses to write inside the project's own source directory. That is why the README commands create a separate `learning-artifacts/` directory. `main()` supports `--init`, `--stage`, `--only`, `--all`, `--path`, `--solution`, `--strict`, `--optional`, `--report`, `--force`, `--list`, and `--verbose`. A stage passes only when tests actually ran, none failed, and none were skipped; `certificateEligible` is true only when all stages pass and the workspace is not the reference solution.

```bash
python3 scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab
python3 scripts/project_test.py retrieval-evaluation-lab --stage 1 --path learning-artifacts/retrieval-evaluation-lab --strict
python3 scripts/project_test.py retrieval-evaluation-lab --all --path learning-artifacts/retrieval-evaluation-lab --strict
```

The curriculum ships other validation utilities that enforce the same contracts. `scripts/audit_lessons.py` checks rules L001 through L010 across lesson shapes, documentation, code presence, quiz schema, and relative links. `scripts/lesson_run.py` byte-compiles every `.py` file under lessons and can execute lesson entry points with `--execute` and a per-lesson timeout. `scripts/build_catalog.py` walks the phases and writes a filesystem-derived `catalog.json`.

`scripts/check_quiz_bias.py` runs the distractor-length gate, `scripts/check_readme_counts.py` compares README counts with disk, and site checks use `node site/build.js` plus `node --test site/test_*.js`. The new-lesson onboarding flow in `AGENTS.md` updates the lesson folder, the `README.md` link row, and the `ROADMAP.md` status row, then validates locally before committing.

Shipped artifacts are split across three surfaces. Lesson outputs live under `phases/**/outputs/` and are installable with `scripts/install_skills.py <target>` using layouts `skills`, `by-phase`, or `flat`. The Phase 14 capstone ships an agent workbench pack that `scripts/scaffold_workbench.py path/to/your-repo` scaffolds into another repository. The tutor skills in `skills/` include `start-learning/SKILL.md`, `learn/SKILL.md`, `course-guide/SKILL.md`, `learn-mcp/SKILL.md`, `learn-agent-skills/SKILL.md`, `check-understanding/SKILL.md`, and certification tutors.

Learning routes under `learning-paths/` are JSON manifests such as `learning-paths/model-context-protocol.json`, `learning-paths/agent-skills.json`, `learning-paths/using-coding-agents.json`, `learning-paths/shaping-the-build.json`, and `learning-paths/reverse-engineering.json`. Manuals under `manuals/` follow `manuals/AUTHORING.md` and are validated by `scripts/audit_manuals.js`.

> [!question]- Think first: A stage returns status `pass` with `tests: 4` and `skippedTests: 1`. Does the stage count as a pass, and is the report certificate-eligible?
> **Solution:** No. `runner_result` marks any stage with skipped or pending tests as `skip`, not `pass`, and `run_stage` propagates `skip`. In `main()`, `certificateEligible` requires `allStagesPassed`, which requires every stage to be `pass` with `tests > 0` and `skippedTests == 0` in learner mode. This prevents a "pass" that silently skipped the hard assertions.

## Build and experiment task

Run the setup preflight and make one small, verifiable change to the stdlib toolkit.

1. From the repository root, run the beginner preflight and record the exit code and `Next:` line:

   ```bash
   python3 phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
   ```

2. Run the standard-library toolkit and save its output:

   ```bash
   python3 phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py
   ```

3. Modify `dot` in `phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py` to reject mismatched lengths with a clearer custom `ValueError` message. Keep `zip(..., strict=True)` or check lengths explicitly before the comprehension.

4. Add a check in `run_demo` or a small snippet that compares `dot([1, 2], [3])` behavior, and prove your change raises instead of returning a truncated result.

5. Rerun the module and confirm `roundtrip_equal` is still `True`, the reported timings still print, and `dot` rejects mismatched vectors with your message.

**Verification criteria:** `verify.py --route beginner` exits 0 on a correctly configured machine, `main.py` still exits 0, `roundtrip_equal` remains `True`, and a mismatched `dot` call raises an explicit error rather than silently truncating.

## Key takeaways

- The repo is a 20-phase, 542-lesson curriculum built on the loop: Problem, Concept, Build It, Use It, Ship It, Keep evidence.
- Every lesson folder has a fixed contract: `docs/en.md`, non-empty `code/`, a 6-question `quiz.json` (1 pre, 3 check, 2 post), and `outputs/`.
- `AGENTS.md` owns the dependency allowlist and structural rules; Python stays stdlib-first with a small set of allowed packages.
- `verify.py` is route-aware: `Result`, `Probe`, and `Route` dataclasses drive `--route` preflight checks and print a `next_command` on success.
- Secrets belong in environment variables; `first_api_call.py` demonstrates both the SDK path and the raw HTTP path with `x-api-key` and `anthropic-version` headers.
- Debugging tools should make numeric failures visible: shapes, devices, NaNs, gradient norms, timing, and traced memory.
- `scripts/project_test.py` grades stages offline per language and only marks a report certificate-eligible when every stage passes with zero skipped tests in learner mode.
- Generated surfaces such as `site/data.js` and `catalog.json` are rebuilt by CI; edit lesson sources and README/ROADMAP rows instead.

## Chapter exam

Pass bar: answer at least 6 of 8 correctly before moving on. Revisit [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] if you miss more than two.

### Question 1

In `verify.py`, what is the difference between a probe's `required` checks and its `optional` checks, and how does the exit code reflect that difference?

> [!success]- Show solution
> **Answer:** Required probes are those in `Route.required`; a failure prints `FAIL` and prevents the run from returning 0. Optional probes are only checked with `--show-later` and print `LATER` when missing without affecting the exit code.
>
> **Why:** The route model lets a learner start with only the tools the early lessons need, while still exposing what will be needed later without blocking progress.

### Question 2

A learner edits `site/data.js` and commits it alongside a new lesson. What happens on the next push to main, and what should they have changed instead?

> [!success]- Show solution
> **Answer:** CI's `site-rebuild` job re-runs `node site/build.js` and commits a regenerated `site/data.js`, overwriting the manual edit. They should have changed the lesson sources and the `README.md` link row and `ROADMAP.md` status row.
>
> **Why:** `AGENTS.md` marks `site/data.js`, `catalog.json`, and README counts as automation-owned surfaces. Hand edits create drift and conflict with the generated data.

### Question 3

Why does `first_api_call.py` check `ANTHROPIC_API_KEY` and print a message instead of raising an unhandled exception when the key is missing?

> [!success]- Show solution
> **Answer:** The lesson contract requires demos to be self-terminating and to exit cleanly without hanging on missing API keys. Printing a corrective message keeps the file runnable as a teaching demo.
>
> **Why:** A curriculum demo that crashes on absent credentials or blocks on `input()` is not reproducible in a clean environment.

### Question 4

In `debug_tools.py`, how does `check_shapes` observe intermediate activations without modifying the model's forward method?

> [!success]- Show solution
> **Answer:** It iterates `model.named_modules()`, registers a forward hook on each named module with `register_forward_hook`, runs the model under `torch.no_grad()`, and then removes the hooks.
>
> **Why:** Hooks are a non-invasive PyTorch mechanism for inspecting inputs and outputs at each layer, which makes shape bugs visible without rewriting model code.

### Question 5

In `phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py`, why does `run_demo` compare `accuracy_raw` with `accuracy_scaled` for the nearest-centroid classifier?

> [!success]- Show solution
> **Answer:** The two features have very different spreads (a smaller-scale feature and a larger-scale feature), so unscaled Euclidean distance is dominated by the larger-spread feature. Standardizing each column with `make_standardizer` makes the distance fairer and usually improves test accuracy.
>
> **Why:** It demonstrates that feature scaling is a modeling decision, not cosmetic preprocessing, using a stdlib-only example.

### Question 6

What must be true for `scripts/project_test.py` to set `certificateEligible` to `true`?

> [!success]- Show solution
> **Answer:** All stages must have `status` equal to `pass`, `tests` greater than zero, and `skippedTests` equal to zero, and the workspace mode must be `learner` rather than `solution`.
>
> **Why:** The grader refuses to reward a suite that ran no tests or skipped tests, and it never issues a learner certificate for the reference solution.

### Question 7

A contributor adds a new lesson and runs only `python3 phases/.../code/main.py`. What else should they run before opening a pull request?

> [!success]- Show solution
> **Answer:** They should run the per-PR validation from `AGENTS.md`, including `python3 scripts/audit_lessons.py`, and the lesson's code entry point plus `python3 -m unittest discover tests -v` from the lesson's `code/` directory. They should also update the `README.md` lesson link row and `ROADMAP.md` status row.
>
> **Why:** `audit_lessons.py` enforces the repository invariants and the README rows feed `site/build.js`.

### Question 8

Why is `scripts/project_test.py` described as "offline, standard-library runners" rather than using pytest or Jest?

> [!success]- Show solution
> **Answer:** It drives each language's built-in runner (`unittest`, `node --test`, `rustc --test`, `go test`) and validates required executables and optional dependencies itself, so grading needs no third-party test framework.
>
> **Why:** A stdlib-only grader stays reproducible across machines and matches the curriculum's dependency allowlist.

## References

[1] Huyen, C. (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media, ISBN 978-1-098-16630-4. — Primary engineering framing for route-aware setup, API integration, evaluation, and the production stack the curriculum builds toward.

[2] Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning.* MIT Press. — Foundational reference for the Build It / Use It loop, standard-library numerical hygiene, and the math/autodiff layers linked from this chapter.

[3] Williams, S., Waterman, A., & Patterson, D. (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. DOI: 10.1145/1498765.1498785. — Bounds performance by compute and memory bandwidth; the model behind the profiling rigor note.

[4] Repository `rohitg00/ai-engineering-from-scratch` (MIT). https://github.com/rohitg00/ai-engineering-from-scratch — Primary source for the lesson contract, `verify.py`, `debug_tools.py`, `scripts/project_test.py`, and all commands in this chapter.

---

**Next chapter:** Continue to [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]], where the vectors, gradients, and probabilities behind this toolchain are built from scratch.
