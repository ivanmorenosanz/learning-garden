---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "https://github.com/rohitg00/ai-engineering-from-scratch"
  - "scripts/project_test.py"
  - "projects/README.md"
  - "projects/AUTHORING.md"
  - "projects/roadmap.json"
  - "projects/retrieval-evaluation-lab/"
  - "projects/agent-trace-debugger/"
  - "projects/tool-call-firewall/"
  - "phases/19-capstone-projects/README.md"
  - "phases/19-capstone-projects/"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|AI From Scratch Reference]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/AI_From_Scratch_Chapter_Exams_Index|AI From Scratch Chapter Exams Index]]"
  - "[[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]"
tags:
  - ai
  - ai-engineering
  - ai-from-scratch
  - labs
  - projects
  - capstones
created: 2026-12-22
updated: 2026-12-22
---


# 01 — Flagship projects and capstones walkthrough

> Up: [[AI/01_Courses/AI_From_Scratch/INDEX|AI Engineering from Scratch MOC]] · Theme: [[AI/01_Courses/AI_From_Scratch/INDEX#Theme 7 — Flagship projects, capstones, and reference|Theme 7 — Flagship projects, capstones, and reference]] · Prev: [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance|02 — AI safety, alignment, and governance]] · Next: [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|02 — Cheat sheet, decision matrix, and glossary]]

**In one sentence:** The repository turns theory into shipped evidence through a standard-library project grader, three flagship multi-stage tools (retrieval evaluation, agent trace debugging, and tool-call policy enforcement), and 85 Phase 19 capstone lessons: 17 standalone capstones plus nine buildable tracks.

**If you remember only one thing:** The grader grades behavior, not vibes: every stage is a cumulative contract with real tests, `--strict` turns skips and missing runtimes into failures, and a completion certificate is only eligible when every declared stage passes with nonzero tests and zero skips in a learner workspace.

## Prerequisites

- Complete Theme 6 production and safety foundations first, especially [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance|02 — AI safety, alignment, and governance]] and [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure|01 — Inference serving and production infrastructure]].
- You need retrieval evaluation concepts from [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] and the parallel track [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|RAG 05 — Evaluation and security]].
- You need agent-loop and workbench concepts from [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches|02 — Agent engineering, memory, and workbenches]] plus tool-contract concepts from [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/01_Tools_Protocols_MCP_A2A_And_Skills|01 — Tools, protocols, MCP, A2A, and skills]].
- You need math and evaluation basics from [[AI/01_Courses/AI_From_Scratch/01_Foundations/02_Math_Foundations_From_Scratch|02 — Math foundations from scratch]] and [[AI/01_Courses/AI_From_Scratch/01_Foundations/03_Classical_ML_And_Evaluation|03 — Classical ML and evaluation]].
- Helpful cross-references: [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/03_Autonomous_Systems_And_Multi_Agent_Swarms|03 — Autonomous systems and multi-agent swarms]] and [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent evaluation]].

## 1. How the staged project harness works

A ready project in `projects/<id>/` is a self-contained, offline course artifact. Its manifest is `project.json`; its explanatory entry point is `README.md`; each stage lives under `stages/<stage-id>/` with `docs/en.md`, `starter/`, and `tests/`; the cumulative reference lives under `solution/`; sample inputs live under `examples/` or `solution/samples/`. `projects/AUTHORING.md` states the contract: four to eight incremental stages, each stage adds one distinct behavior, tests use only behavior already taught, and every core test runs offline with standard libraries.

The grader `scripts/project_test.py` validates project structure before executing anything. `load_project` checks the project id against the slug regex `^[a-z0-9]+(?:-[a-z0-9]+)*$`, verifies that `project.json` `id` matches the directory and `stages` is nonempty, rejects duplicate stage ids, and uses `contained(root, candidate)` to reject any path that escapes the project directory. `runner_specs` derives the stage language, validates that runners are nonempty, enforces `0 < timeout <= 600`, validates `requires` as executable names, and rejects invalid argv arrays. Supported languages in `LANGUAGES` are `python`, `typescript`, `rust`, and `go`.

Initialization is non-destructive. `init_workspace` copies every regular file from every stage's `starter/` into your learner workspace, skips files that already exist unless `--force` is given, and prints the next command. It refuses to initialize inside the project source, the repository root, or the `projects/` folder.

```mermaid
flowchart TD
    A["project.json + stages"] --> B["load_project validates ids, paths, runners (timeouts, requires)"]
    B --> C["--init copies stage starters into learner workspace"]
    C --> D["--stage N selects stages 1..N or --only selects stage N"]
    D --> E["runner_result sets PROJECT_WORKSPACE, PROJECT_ROOT, PROJECT_STAGE, PYTHONPATH"]
    E --> F{"Required tools and packages present?"}
    F -->|No| G["status = skip; --strict turns skip into failure"]
    F -->|Yes| H["Execute language runner inside timeout"]
    H --> I["Parse test counts; empty suite is not a pass"]
    I --> J{"Skipped tests or failures?"}
    J -->|Yes| K["stage fail or skip"]
    J -->|No| L["stage pass with tests > 0"]
    K --> M["Aggregate report JSON; certificateEligible stays false"]
    L --> M
```

Each stage is executed by `run_stage`, which delegates to `runner_result` for every runner declared by `runner_specs`. The environment always sets `PROJECT_WORKSPACE`, `PROJECT_ROOT`, and `PROJECT_STAGE`; it sets `PYTHONPATH` to the workspace first and removes `NODE_TEST_CONTEXT`. Runner argv supports substitutions `{workspace}`, `{project}`, `{stage}`, `{tests}`, and `{python}`. Language defaults are: Python runs `python3 -m unittest discover -s {tests} -p test_*.py -t {tests}`; TypeScript runs `node --experimental-strip-types --test-reporter=tap --test` over every `tests/*.test.ts` or `*.test.mjs`; Rust compiles each `tests/*.rs` file with `rustc --edition 2021 --test` into a temporary binary and runs it; Go copies the workspace and tests into a temporary directory and runs `go test -json ./...`.

The grader also enforces runtime and dependency gates. TypeScript stages require Node `22.18.0` or newer; missing executables or missing `python:`/`node:` packages produce a `skip` with an install hint (for example `python3 -m pip install …` or `npm install …`), and `--strict` makes any skip fail the run. `test_counts` parses the native summary of each test runner. A process exit of zero with zero tests is treated as failure ("no tests ran; an empty suite is not a pass"), and any skipped or todo test marks the runner as `skip`. Timeouts kill the process group on POSIX and report `timeout after N seconds`.

`run_stage` aggregates multiple runners with simple precedence: any `fail` makes the stage fail, otherwise any `skip` makes it skip, otherwise it passes. In `main`, `--stage N` selects stages `1..N` cumulatively, `--only` selects only stage `N`, `--solution` swaps the workspace to `projects/<id>/solution`, and `--path` selects the learner workspace. The report records `schemaVersion: 1`, `generatedAt`, per-project `mode` (`learner` or `solution`), `manifestHash` (SHA-256 of `project.json`), `selectedStages`, each stage's `status`, `tests`, `skippedTests`, `durationMs`, `reason`, and `runners`, plus `allStagesPassed` and `certificateEligible`. A project is certificate-eligible only when every declared stage was selected, every stage has status `pass`, tests are greater than zero, skipped tests are zero, and `mode` is `learner`. Reference solution runs never earn a certificate.

> [!important] Strict mode is the contract boundary
> `--strict` is what makes local evidence trustworthy. Missing runtimes and test-level skips become failures, partial stage selections cannot produce `allStagesPassed`, and `--solution` is explicitly marked as instructor mode so it can never qualify as learner evidence.

```bash
python3 scripts/project_test.py retrieval-evaluation-lab --list
python3 scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab
python3 scripts/project_test.py retrieval-evaluation-lab --stage 1 --path learning-artifacts/retrieval-evaluation-lab
python3 scripts/project_test.py retrieval-evaluation-lab --all --path learning-artifacts/retrieval-evaluation-lab --strict --report completion.json
python3 scripts/project_test.py retrieval-evaluation-lab --all --solution --strict
```

> [!question]- Think first: Why does `--stage 2` also run stage 1 tests instead of only stage 2?
> **Solution:** The stages are cumulative and the final grader runs every stage against the same workspace. Selecting stages `1..N` proves that adding stage 2 behavior did not break the stage 1 contract, which is why the stage 1 tests import the same learner `main.py` or `main.rs` and run before stage 2.

## 2. Retrieval evaluation lab (Python)

`projects/retrieval-evaluation-lab/` is a Level 2, eight-hour Python project whose tagline is "Measure ranking quality with precision, recall, reciprocal rank, and discounted gain while exposing duplicates and missing judgments." The README frames it as "a retrieval regression detective revealing which evidence moved and why the aggregate changed." Its dependency is the Python standard library; `project.json` lists prerequisites `phases/11-llm-engineering/06-rag` and `phases/02-ml-fundamentals/09-model-evaluation`.

The reference solution is split across three files. `projects/retrieval-evaluation-lab/solution/main.py` implements `validate`, `precision_recall`, `rank_metrics`, and `compare_systems`. `solution/cli.py` implements `run` and `main`, which load JSON files, compute per-query deltas, print JSON, optionally write `--out`, and turn `--fail-on-regression` into exit code 1. `solution/demo.py` loads the three example files and prints the reference `run` result.

The four stages are `01-validate-rankings`, `02-precision-and-recall`, `03-rank-sensitive-metrics`, and `04-compare-systems`. The starter `stages/01-validate-rankings/starter/main.py` declares the four functions as `NotImplementedError` stubs, and the starter `cli.py` is already complete so the driver imports your functions unchanged.

Stage 1 defines the data contract in `validate(ranking, judgments, k)`. It rejects a cutoff `k` that is not a positive integer or that is a boolean, rejects rankings containing non-string/empty ids or duplicate ids, and rejects judgment values that are not integers in `0..3` or that are booleans. Violations raise `ValueError` with explicit messages such as `"positive integer cutoff required"`, `"unique document ids required"`, and `"integer relevance grades 0..3 required"`. The stage tests `test_stage_01.py` check the happy path, duplicate ids, cutoff `0`, grade `4`, and boolean grades (`True` is an `int` in Python, so the explicit bool check matters).

Stage 2 implements `precision_recall(ranking, judgments, k)`. Positive grades define the relevant set: `relevant = {key for key, value in judgments.items() if value > 0}`. Hits are the unique ranking ids inside the top `k`: `len(set(ranking[:k]) & relevant)`. Precision divides by `k`, not by the number of returned results, so an underfilled ranking is penalized: `precision = hits / k`.

Recall divides by the number of positive-grade judgments and returns `0.0` when there are no relevant labels: `recall = hits / len(relevant) if relevant else 0.0`. A grade of `0` is not relevant even if the document appears in the judgment map. Tests cover half precision/recall, empty judgments, underfilled lists, zero grade, and a relevant document beyond `k`.

Stage 3 implements `rank_metrics(ranking, judgments, k)`. Reciprocal rank picks the first relevant document within the cutoff: `rr = 1 / (i + 1)` for the first index with `judgments.get(key, 0) > 0`, else `0.0`. Discounted cumulative gain uses graded gains `2**grade - 1` discounted by `math.log2(i + 2)` for zero-based position `i`: `dcg = sum((2 ** judgments.get(key, 0) - 1) / math.log2(i + 2) for i, key in enumerate(ranking[:k]))`.

The ideal DCG sorts all judgment values descending and truncates to `k`, using the same gain/discount formula. NDCG is `dcg / ideal if ideal else 0.0`, so an all-zero judgment set returns `0.0` instead of dividing by zero. The stage 3 worked example in the docs is concrete: with `release=1` and `restore=3`, ranking `[release, restore]` gives `DCG = 1 + 7/log2(3) = 5.4165`; the ideal order `[restore, release]` gives `IDCG = 7 + 1/log2(3) = 7.6309`; `NDCG = 0.7098`.

Stage 4 implements `compare_systems(systems, judgments, k)`. Every named system must cover the identical judged query ids: if `set(queries) != set(judgments)`, it raises `ValueError("systems must cover identical judged queries")`. For each query it merges `precision`, `recall`, `rr`, and `ndcg` with an `unjudged` count: `sum(doc not in judgments[q] for doc in queries[q][:k])`. It then computes macro means over queries for the four metrics, using each query equally regardless of how many judgments it has and returning `0` for an empty query set. `cli.py` builds a `baseline` and `candidate` system, computes `delta_ndcg` per query, sorts deltas by `(delta_ndcg, query)` so regressions appear first, counts negative deltas as `regressions`, and emits a JSON object with `schema_version: 1`, `cutoff`, `systems`, `deltas` (including `before` and `after` ranked ids), `regressions`, and `evaluation_scope`.

The example fixtures make the regression visible. `examples/judgments.json` has three queries: `release` with grades `new=3, check=2, old=0`; `restore` with `runbook=3, old=0`; and `cafe` with `network=2, tablet=3`. `examples/baseline.json` ranks `release` as `["old", "check", "new"]` and `restore` as `["runbook", "old"]`. `examples/candidate.json` improves `release` to `["new", "check", "old"]` and `cafe` to `["tablet", "network"]`, but flips `restore` to `["old", "runbook"]`, moving the strong `runbook` evidence to rank 2. That lost recovery evidence is why the delta list surfaces `restore` first and `--fail-on-regression` returns exit code `1`.

```bash
python3 learning-artifacts/retrieval-evaluation-lab/cli.py projects/retrieval-evaluation-lab/examples/baseline.json projects/retrieval-evaluation-lab/examples/candidate.json projects/retrieval-evaluation-lab/examples/judgments.json --out retrieval-diff.json
python3 projects/retrieval-evaluation-lab/solution/cli.py projects/retrieval-evaluation-lab/examples/baseline.json projects/retrieval-evaluation-lab/examples/candidate.json projects/retrieval-evaluation-lab/examples/judgments.json --fail-on-regression
```

> [!warning] Production trap: unjudged documents are not irrelevant
> The implementation gives unjudged documents zero gain, which is a scoring rule, not a claim that they are irrelevant. It also counts them in each query's `unjudged` field and states in `evaluation_scope` that unjudged documents receive zero gain. Dropping unjudged results or silently treating them as negative labels hides labeling gaps and makes a partially judged benchmark look cleaner than it is.

The report keeps that scope visible at both the query level and the CLI exit code.

> [!question]- Think first: A candidate improves average NDCG but lowers one query's NDCG. Why should the report still count a regression?
> **Solution:** Per-query metrics stay alongside the macro average and deltas are sorted ascending by `delta_ndcg`, so a single lost query remains visible even when other queries improve the mean. `run` counts every negative `delta_ndcg` in `regressions`, and `--fail-on-regression` exits 1, preventing an aggregate win from concealing a local retrieval failure.

## 3. Agent trace debugger (TypeScript)

`projects/agent-trace-debugger/` is a Level 3, eight-hour TypeScript project: "A before-and-after regression report that explains overlap, own time and failed-token spending." It runs offline with Node's standard libraries and requires Node 22.18+ plus Python 3 for the grader. The public API contract in `projects/agent-trace-debugger/API.md` exports five functions from `main.ts`: `parseTrace(raw: string): Span[]`, `validateTree(spans: Span[]): Map<string, Span>`, `unionDuration(intervals: [number, number][]): number`, `analyze(spans: Span[])`, and `render(spans: Span[]): string`. The `Span` type is `{ id, parent?, name, start, end, status: "ok" | "error", tokens }`.

Stage 1 implements `parseTrace`. The implementation enumerates physical lines with `raw.split(/\r?\n/)`, skips lines whose trimmed content is empty, and parses each remaining line with `JSON.parse`. A JSON parse failure throws `Error("invalid JSON line " + (index + 1))`, using the physical line number, so blank lines are still counted.

After parsing, it validates: `id` is a nonempty string, `name` is a string, `parent` is undefined or a string, `start`, `end`, and `tokens` are all finite numbers, `end >= start`, `tokens >= 0`, and `status` is exactly `"ok"` or `"error"`. Invalid spans throw `Error("invalid span line " + (index + 1))`. Zero-duration spans are retained because they are valid observations. Stage tests cover valid spans, blank-line skipping, malformed JSON citing line 1, negative duration, negative tokens, and unknown status; the integration test verifies that `"\n\nnope"` cites line 3.

Stage 2 implements `validateTree`. It builds a `Map` from span id to span and rejects duplicate ids with `"duplicate span id"`. For each span it walks the ancestor chain from `span.parent`, keeping a fresh `visited` set per span so a cycle is detected without confusing a shared valid ancestor. Each step checks the parent exists (`"missing parent"`) and checks for a repeated id (`"span cycle"`).

After the ancestor walk, if the span has a parent, containment is enforced: `s.start < p.start || s.end > p.end` throws `"child outside parent"`. Multiple roots are allowed because independent runs can coexist in one trace; the test suite checks one root, a nested span, missing parent, duplicate id, cycle, and child outside parent.

Stage 3 implements interval arithmetic and aggregation. `unionDuration(intervals)` sorts intervals by start, then merges overlapping intervals: when `a <= end` it extends `end = Math.max(end, b)`; otherwise it closes the current interval and starts a new one. Negative intervals (`b < a`) throw `"negative interval"`, and an empty interval list returns `0`.

`analyze(spans)` first calls `validateTree(spans)`. For each span it computes `inclusive = s.end - s.start` and `exclusive = s.end - s.start - unionDuration(immediateChildren.map(c => [c.start, c.end]))`. It returns `rows`, `totalTokens` (sum of per-span tokens, counted once), `errors` (ids where `status === "error"`), `wallTime` (union duration of root intervals only), and `slowest` (row with greatest `exclusive`, breaking ties lexicographically by `id`, or `null` for empty input). The stage 3 worked example explains why union matters: children running `10..60` and `40..90` sum to `100`, overlap by `20`, and have union `80`, so a `0..100` parent owns `20 ms`, not zero.

The supplied sample exposes the core regression story. `solution/samples/before.jsonl` has root `0..100`, child `search` `10..70` (`40` tokens), and child `draft` `50..80` (`100` tokens, `ok`). `solution/samples/trace.jsonl` keeps the same root and search spans but changes `draft` to `50..95`, `status: "error"`, `300` tokens. Both traces therefore have `100 ms` wall time, while tokens rise by `200` and the error count rises by `1`. If you looked only at wall time, you would miss the regression.

Stage 4 implements `render(spans)`. It calls `analyze`, computes the timeline bounds `start = Math.min(0, ...starts)` and `end = Math.max(1, ...ends)`, and returns a standalone HTML document with `<title>Agent trace</title>`, inline CSS, and no third-party scripts. It shows a summary of `${wallTime} ms wall time | ${totalTokens} tokens | ${errors.length} errors`, then one `<article>` row per span with its escaped name, `${exclusive} ms own / ${inclusive} ms total`, and a bar positioned by `(100 * (s.start - start)) / (end - start)` with width `(100 * s.inclusive) / (end - start)`.

Error spans receive `class="bar error"`. Names pass through `escape`, which replaces `&`, `<`, `>`, `"`, and `'` with HTML entities, preventing script injection. Empty traces still render `0 tokens`.

The CLI in `solution/cli.ts` uses `node:util`'s `parseArgs` with `--input`, `--format` (`jsonl` default or `otlp`), `--baseline`, `--output` (`trace.html` default), and `--json`. It parses the input traces, analyzes the current trace, and, when `--baseline` is supplied, analyzes the baseline and attaches `report.comparison` with `wall_time_delta_ms`, `token_delta`, and `error_delta`. It writes the HTML timeline and optional JSON receipt and prints the report with `artifact`.

The OTLP adapter in `solution/otlp.ts` accepts the `resourceSpans[].scopeSpans[].spans` JSON subset, flattens spans, finds the minimum `startTimeUnixNano` as a `BigInt` epoch, and converts relative times to milliseconds with `Number(BigInt(start) - epoch) / 1e6` so nanosecond precision is not lost before subtraction. Span ids are prefixed with `traceId + ":"`, parent ids use `parentSpanId`, status code `2` maps to `"error"`, and tokens sum the `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` attributes. The supplied `samples/otlp.json` has one 15 ms error span and 60 tokens.

```bash
python3 scripts/project_test.py agent-trace-debugger --init learning-artifacts/agent-trace-debugger
python3 scripts/project_test.py agent-trace-debugger --stage 1 --path learning-artifacts/agent-trace-debugger --strict
python3 scripts/project_test.py agent-trace-debugger --all --path learning-artifacts/agent-trace-debugger --strict
cd learning-artifacts/agent-trace-debugger
node cli.ts --input samples/trace.jsonl --baseline samples/before.jsonl --output trace.html --json trace.json
node cli.ts --format otlp --input samples/otlp.json --output otlp-trace.html --json otlp-trace.json
```

> [!tip] Expert corner
> Token accounting must be exclusive per span. If you sum tokens on both a parent and its children you double count, so `analyze` sums each span's `tokens` field exactly once and relies on instrumentation to report local usage. Cross-machine clocks must also be normalized before import, otherwise `child outside parent` will fire or timing comparisons will drift.

The same interval arithmetic protects the parent's own time: naive subtraction double-counts overlap instead of measuring waiting once.

> [!question]- Think first: Why is `exclusive` computed with the union of immediate children instead of subtracting the sum of all descendant durations?
> **Solution:** Parallel children overlap, so summing their intervals overcounts waiting time and can make a parent's own time negative. The union of immediate child intervals gives the actual time the parent spent waiting on children, and using immediate children avoids double subtraction through grandchildren. `unionDuration` merges overlaps by sorting and extending the active interval end.

## 4. Tool call firewall (Rust)

`projects/tool-call-firewall/` is a Level 4, eight-hour Rust project: "An approval receipt proving exactly which operation was authorized and executed." The README states the boundary clearly: the caller application supplies identity; the model supplies only a proposed operation; the compact Rust envelope carries a stable request id, role, tool, and relative argument without ambiguous delimiters or control characters. The implementation uses the Rust standard library and `rustc --edition 2021`, with Python 3.10+ adapters compiling into private temporary directories.

The shared types in `solution/types.rs` define `Error` (`Invalid(String)`, `Limit`, `Conflict`, `Io(String)`), `Call { id, role, tool, argument }`, `Decision` (`Allow`, `ApprovalRequired`, `Deny`), and `Approval { request: Call, used: bool }`. `solution/main.rs` re-exports the stage modules so both the tests and the CLI can use the cumulative API.

Stage 1 is `solution/stage1.rs`, `pub fn call(line: &str, max_bytes: usize) -> Result<Call, Error>`. It rejects input longer than `max_bytes` with `Error::Limit`, rejects any character where `c.is_control()` with `Error::Invalid("control character")`, splits on `|`, and requires exactly four nonempty fields; otherwise it returns `Error::Invalid("id|role|tool|argument required")`. The resulting fields are `id`, `role`, `tool`, and `argument`. The stage docs warn that this pipe-delimited grammar is intentionally narrow for the local exercise and must not be reused as a general wire protocol. Tests check a valid call, empty id, an extra field, a control character (newline inside the argument), and a byte limit.

Stage 2 is `solution/stage2.rs`, `pub fn decide(c: &Call) -> Decision`. It is deny-by-default: only `reader` and `editor` roles are recognized; anything else returns `Deny`. The path check is lexical: an argument starting with `.`, containing `\\`, or containing any path component that is not `std::path::Component::Normal(_)` returns `Deny`. That rejects absolute paths, parent components (`..`), backslashes, and hidden top-level paths.

The permission matrix is `(_, "read") => Allow`, `("editor", "write") => ApprovalRequired`, and everything else `Deny`. So a reader cannot write, an editor writing needs approval, and an unknown tool such as `shell` is denied. The stage docs explicitly note that this is lexical policy; the actual file adapter must enforce symlink-safe containment.

Stage 3 is `solution/stage3.rs` and contains both `authorize` and `dispatch`. `authorize(c: &Call, approval: Option<&mut Approval>) -> Result<(), Error>` calls `decide(c)`: `Deny` becomes `Err(Error::Invalid("policy denied"))`; `Allow` returns `Ok(())`; `ApprovalRequired` requires an approval (`"approval required"`), rejects a used approval or a mismatched request with `Error::Conflict`, otherwise sets `a.used = true` and succeeds. A mismatched or already-used approval leaves `used` unchanged. The request match compares the full typed `Call`, including id, role, tool, and argument, so swapping arguments while keeping the same displayed id is a conflict.

`dispatch` adds the real filesystem adapter and an `ExecutionApproval { request, content, used }` that binds both the typed request and the exact write payload. It canonicalizes the workspace root, rejects any request whose `decide` is `Deny`, joins the argument and canonicalizes the target, and requires `target.starts_with(&base)` and `target.is_file()`; failure returns `"existing contained file required"`.

For a write, it requires content, caps it at `16384` bytes (`Error::Limit`), requires the receipt, rejects a used receipt, mismatched request, or mismatched content with `Error::Conflict`, runs `authorize` through a temporary `Approval` gate, marks the receipt used, writes the file, and returns `"wrote N bytes"`.

A read calls `authorize(request, None)`, rejects supplied content with `"read has no content"`, reads at most `16385` bytes from the file, returns `Error::Limit` if more than `16384` bytes were read, and otherwise returns the text. The `dispatch.rs` tests prove that changing the content leaves the file unchanged, the exact payload writes, a second dispatch is rejected, and a reader cannot write even with content supplied.

Stage 4 is `solution/stage4.rs`, `pub fn audit(log: &mut Vec<String>, c: &Call, d: &Decision, max_entries: usize) -> Result<(), Error>`. It rejects a full log with `Error::Limit` before appending, rejects a duplicate call id by scanning rows for the prefix `"{id}\t"` with `Error::Conflict`, and appends a tab-separated row formatted with `c.id`, `c.role`, `c.tool`, and `{:?}` of the decision (`Allow`, `ApprovalRequired`, or `Deny`). The argument is intentionally omitted so secret file names or contents do not leak into audit logs. Tests check the exact row format, argument omission, duplicate rejection, capacity limit, and that a denied call is still logged with `Deny`.

The native CLI `solution/cli.rs` requires `root trusted-role request-id read|write relative-path [content-file] [--approve]`. It builds the call via `call(&format!("{}|{}|{}|{}", args[2], args[1], args[3], args[4]), 4096)` and then constructs the typed `Call` with the trusted role from the application invocation, never from model text. For writes it reads the content file with a 16384-byte limit; it creates an `ExecutionApproval` only when `--approve` is present.

It logs the policy decision with `audit(&mut log, &request, &decision, 10)`, runs `dispatch`, then runs `dispatch` a second time to verify replay denial. The printed JSON has `schema_version: 1`, `request_id`, `argument`, `decision`, `output`, `approval_consumed`, and `replay_denied`. Errors print the `Debug` form to stderr and exit 1. `solution/demo.py` compiles `cli.rs` with `rustc --edition=2021`, copies `examples/workspace` into a temporary directory, and runs three commands: reader `r1` reading `notes.md` (allowed, returns "Orchard release remains pending."), reader `r2` writing `notes.md` (denied), and editor `r3` writing `notes.md` with the approved note and `--approve` (approval required, consumed, replay denied).

```bash
rustc --edition=2021 learning-artifacts/tool-call-firewall/cli.rs -o learning-artifacts/tool-call-firewall/firewall
learning-artifacts/tool-call-firewall/firewall projects/tool-call-firewall/examples/workspace reader r1 read notes.md
python3 scripts/project_test.py tool-call-firewall --all --solution --strict
python3 scripts/project_test.py tool-call-firewall --all --path learning-artifacts/tool-call-firewall --strict
```

> [!tip] Expert corner
> `decide` answers a policy question about a proposed operation; `dispatch` answers an enforcement question about the actual filesystem. Canonicalizing both the base directory and the joined target, then requiring `target.starts_with(&base)`, is what prevents a symlink from escaping the workspace even when the relative name contains no `..` component.

Approvals sit between those two layers, so their binding must be exact.

> [!question]- Think first: Why does `Approval` store the full `Call` and why does `ExecutionApproval` also store `content`?
> **Solution:** Storing only an id or a tool name would allow a caller to reuse an approval for a different role, tool, or argument. Storing the full `Call` binds identity, permission, operation, and target; storing the exact write content also ensures the approved payload is the payload actually written, so a changed body fails with `Error::Conflict` before any write occurs.

## 5. Phase 19 capstone map (85 lessons)

`phases/19-capstone-projects/` contains 85 numbered directories from `01-terminal-native-coding-agent` through `87-end-to-end-safety-gate`. Its README states that projects are choices, not a required numeric sequence: select the capstone that matches your goal, write acceptance evidence before building, and use the cross-phase roadmap to close prerequisite gaps. The starter example `01-terminal-native-coding-agent` expects Phases 11, 13, 14, 15, and 17, and the README's first command is:

```bash
python3 phases/19-capstone-projects/01-terminal-native-coding-agent/code/main.py
```

Lessons `01-17` are standalone portfolio capstones that combine earlier phases into a single product. Lessons `20-87` form nine coherent build tracks of six to twelve lessons each. Each lesson directory contains `docs/en.md` and a language implementation under `code/` (Python and/or TypeScript, with Rust/Go in some early capstones and test files in the structured tracks).

| Track | Lessons | Count | What the track proves |
|---|---|---|---|
| Standalone capstones | `01-17` | 17 | End-to-end systems: terminal coding agent, codebase RAG, realtime voice assistant, multimodal document QA, autonomous research agent, DevOps troubleshooting agent, fine-tuning pipeline, production RAG chatbot, code migration agent, multi-agent software team, observability dashboard, video understanding, MCP server with registry, speculative decoding server, constitutional safety harness, GitHub issue-to-PR agent, personal AI tutor. |
| Agent Harness | `20-29` | 10 | Loop contract, tool registry and schema validation, JSON-RPC stdio transport, function-call dispatcher, plan-execute control flow, verification gates and observation budget, sandbox runner denylist, eval harness with fixture tasks, OpenTelemetry traces, end-to-end coding-task demo. |
| Mini-GPT from scratch | `30-41` | 12 | BPE tokenizer, tokenized dataset sliding window, token and positional embeddings, multi-head self-attention, transformer block, GPT model assembly, training loop and eval, loading pretrained weights, classifier fine-tuning, instruction tuning SFT, DPO from scratch, eval pipeline. |
| Pretraining at Scale | `42-49` | 8 | Large corpus downloader, HDF5 tokenized corpus, cosine LR warmup, gradient clipping and AMP, gradient accumulation, checkpoint save/resume, distributed FSDP/DDP, LM eval harness. |
| Research Agent | `50-57` | 8 | Hypothesis generator, literature retrieval, experiment runner, result evaluator, paper writer, critic loop, iteration scheduler, end-to-end research demo. |
| Vision-Language Model | `58-63` | 6 | Vision encoder patches, ViT transformer, projection layer modality alignment, cross-attention fusion, vision-language pretraining, multimodal eval. |
| Production RAG | `64-69` | 6 | Advanced chunking strategies, hybrid BM25+dense retrieval, cross-encoder reranker, query rewriting with HyDE, RAG eval precision/recall, end-to-end RAG system. |
| Eval Runner | `70-75` | 6 | Task spec format, classical metrics, code-exec metric, perplexity and calibration, leaderboard aggregation, end-to-end eval runner. |
| Distributed Training | `76-81` | 6 | Collective ops from scratch, data-parallel DDP, ZeRO parameter sharding, pipeline parallelism, sharded checkpoint resume, end-to-end distributed train. |
| Safety Gate | `82-87` | 6 | Jailbreak taxonomy, prompt-injection detector, refusal evaluation, content-classifier integration, constitutional rules engine, end-to-end safety gate. |

The capstone tracks align with the chapter themes:

- `20-29` extends [[AI/01_Courses/AI_From_Scratch/05_Tools_Agents_And_Swarms/02_Agent_Engineering_Memory_And_Workbenches|02 — Agent engineering, memory, and workbenches]] and the firewall project.
- `30-41` and `42-49` extend [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]].
- `58-63` extends [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/03_Multimodal_AI_VLMs_And_Embodied_Models|03 — Multimodal AI, VLMs, and embodied models]].
- `64-69` and `70-75` extend [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/02_LLM_Engineering_RAG_And_LoRA|02 — LLM engineering, RAG, and LoRA]] and [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance|02 — AI safety, alignment, and governance]].
- `76-81` extends distributed training in [[AI/01_Courses/AI_From_Scratch/04_LLMs_And_Multimodal/01_Building_And_Training_LLMs_From_Scratch|01 — Building and training LLMs from scratch]] and infrastructure in [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/01_Inference_Serving_And_Production_Infrastructure|01 — Inference serving and production infrastructure]].
- `82-87` implements the safety gate stack described in [[AI/01_Courses/AI_From_Scratch/06_Production_And_Safety/02_AI_Safety_Alignment_And_Governance|02 — AI safety, alignment, and governance]].

The separate `projects/` catalog is distinct from Phase 19. `projects/README.md` describes 104 projects across Python, Rust, TypeScript, and Go: 79 ready to build and 25 on the roadmap. Ready projects are graded by `scripts/project_test.py` using `project.json`. Planned projects live in `projects/roadmap.json` and `projects/ROADMAP.md`; they have proposed deliverables, prerequisites, milestones, and `distinctFrom` boundaries, but no runnable stages, completion tests, or certificates.

The levels are 1 Starter through 5 Frontier. Ready catalog entries include `retrieval-evaluation-lab`, `agent-trace-debugger`, and `tool-call-firewall`, while the roadmap includes planned systems such as an A2A task handoff workbench, a semantic cache correctness lab, an artifact provenance gate, and an OAuth resource boundary lab. Optional framework comparisons are explicit: Document QA uses LangChain splitters and model interfaces, support routing uses Google ADK, cloud inspection uses AWS Strands, and typed workflows compare a hand-built executor with Mastra; all four are graded with `--optional --strict` and use fake models to verify integration, not live provider behavior.

> [!example] How the tracks connect
> The Safety Gate track `82-87` is deliberately layered: taxonomy, detector, refusal evaluation, classifier integration, rules engine, then end-to-end gate. Each lesson is a standalone executable plus tests, so you can inspect one stage, run it, and swap the fixture without rebuilding the whole stack. The same stage-by-stage philosophy appears in the flagship projects, where stage tests accumulate and every stage must keep earlier behavior intact.

## 6. Verifying and extending the artifacts

The repository's verification flow has four levels: stage unit tests, cumulative stage grading, reference-solution grading, and learner completion evidence. Stage tests are ordinary `unittest`, Node `node:test`, Rust `rustc --test`, or Go tests. `--stage N` proves cumulative compatibility; `--only --stage N` isolates a single stage during debugging. `--solution` grades the reference implementation and sets `mode: "solution"`; `--path` grades your workspace and sets `mode: "learner"`. `--report` writes the JSON evidence file, and `--strict` makes missing runtimes or skips fail the command.

| Command | Purpose |
|---|---|
| `python3 scripts/project_test.py <project> --list` | Show title, level, estimated hours, and stage difficulty. |
| `python3 scripts/project_test.py <project> --init <dir>` | Non-destructively copy all stage starters into a learner workspace. |
| `python3 scripts/project_test.py <project> --stage 2 --path <dir>` | Grade stages 1 and 2 against the workspace. |
| `python3 scripts/project_test.py <project> --stage 2 --only --path <dir>` | Grade only stage 2 for fast debugging. |
| `python3 scripts/project_test.py <project> --all --path <dir> --strict --report completion.json` | Produce strict cumulative learner evidence. |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Grade the instructor reference solution. |
| `python3 scripts/project_test.py --all --solution --strict --report project-results.json` | Grade every ready project's reference solution. |
| `python3 scripts/project_test.py <project> --optional --strict --path <dir>` | Include optional framework comparison runners; missing dependencies fail in strict mode. |
| `python3 scripts/project_test.py <project> --init <dir> --force` | Overwrite existing starter files in the workspace. |
| `python3 scripts/project_test.py <project> --verbose` | Show runner output for debugging failures. |

Three integration boundaries matter when you present or extend these artifacts. First, metrics apply to supplied labels and fixtures: the retrieval README states that published examples and tests are regression evidence, not a production certification or an unseen benchmark. Second, the trace debugger accepts documented JSONL or the bounded OTLP JSON subset; it is a JSON adapter, not a collector or protobuf decoder, and tokens must be exclusive per span with clocks normalized before import. Third, the firewall is a file-tool enforcement example and a deny-by-default library gate, not a persistent cross-process authority or OS sandbox; its single-use approvals live in memory within one invocation, and applications must place the gate before every real tool execution.

To add a new project under the authoring contract, create `projects/<id>/project.json` with required metadata (`title`, `tagline`, `summary`, `level` 1-5, `hours`, `languages`, `status` `draft` or `ready`, `source`, `stages`), a `README.md`, a cumulative `solution/`, and `stages/<stage-id>/docs/en.md`, `starter/`, and `tests/`. Each stage should add a distinct behavior, include at least five meaningful tests (ordinary inputs, boundaries, malformed inputs, and an adversarial case), describe a worked example with intermediate values, and keep tests dependent only on behavior already taught. If you add an optional framework comparison, place it under the stage's `tests-framework/` and declare `optional: true` with `requires` so missing dependencies produce a skip in normal runs and a failure under `--strict`.

> [!important] Evidence over claims
> A generated certificate is local, self-attested community course evidence, not a vendor credential or a proctored exam. Its value comes from the reproducibility of the workspace, the frozen manifest hash, the nonzero test counts, the strict zero-skip rule, and the retained JSON report that another engineer can re-run.

## Key takeaways

- `scripts/project_test.py` is the backbone of the repository's project system: it validates manifests, copies starter files non-destructively, runs language-native test runners with timeouts, parses test counts, and emits a JSON evidence report with `certificateEligible` rules.
- `--strict` turns missing tools and skipped tests into failures; zero tests is never a pass; `--stage N` is cumulative, so every stage must preserve earlier contracts.
- `retrieval-evaluation-lab` turns ranking evaluation into contracts: unique ids and graded relevance validation, precision with cutoff denominator `k`, recall over positive judgments, reciprocal rank, graded DCG/NDCG with a zero-ideal guard, macro averages, unjudged counts, and query-level deltas with `--fail-on-regression`.
- `agent-trace-debugger` teaches interval arithmetic and regression observability: physical-line JSONL parsing, tree validation with cycle and containment checks, exclusive time from the union of child intervals, single-counted tokens, failed-span error ids, escaped standalone HTML timelines, and OTLP nanosecond normalization with `BigInt`.
- `tool-call-firewall` teaches authorization boundaries: deny-by-default role and lexical path policy, canonical containment in `dispatch`, request- and payload-bound single-use approvals, and bounded audit rows that record decisions without arguments.
- Phase 19's 85 lessons divide cleanly into standalone capstones `01-17` plus nine tracks: Agent Harness `20-29`, Mini-GPT `30-41`, Pretraining at Scale `42-49`, Research Agent `50-57`, VLM `58-63`, Production RAG `64-69`, Eval Runner `70-75`, Distributed Training `76-81`, and Safety Gate `82-87`.
- The `projects/` catalog is separate from Phase 19: 104 projects total (79 ready, 25 planned), graded through manifests and stages; planned briefs live in `roadmap.json` and never count toward completion.
- Every flagship project has an explicit integration boundary that separates its offline fixture evidence from production claims; preserving that boundary is part of passing the engineering contract, not an afterthought.

## Chapter exam

**Pass bar:** answer at least 7 of 8 correctly without opening a solution. If you miss more, revisit [[AI/01_Courses/AI_From_Scratch/00_Study_Plan|00_Study_Plan]] and the relevant chapter before continuing.

1. A learner workspace implements stage 2 only and runs `python3 scripts/project_test.py retrieval-evaluation-lab --stage 2 --path learning-artifacts/retrieval-evaluation-lab`. Why does stage 1 fail?

> [!success]- Show solution
> **Answer:** `--stage 2` selects stages 1 and 2, and the stage tests import the same workspace `main.py`. Because `validate` is still a `NotImplementedError` stub (or missing), stage 1 fails before stage 2 can count.
> **Why:** Cumulative grading protects earlier contracts from regressions and matches the final `--all` certificate run.

2. In `retrieval-evaluation-lab`, `precision_recall(["a"], {"a": 1}, 2)` returns what precision and why?

> [!success]- Show solution
> **Answer:** Precision is `0.5`. `hits = 1` and the denominator is the requested cutoff `k = 2`, not the returned list length `1`. Recall is `1.0` because the only positive judgment was retrieved.
> **Why:** Underfilled result lists should be penalized consistently; dividing by the actual list length would reward returning fewer documents.

3. Why does `rank_metrics([], {}, 3)["ndcg"]` return `0.0` instead of raising a division error?

> [!success]- Show solution
> **Answer:** The ideal DCG over an empty judgment map is `0`, so the implementation guards with `dcg / ideal if ideal else 0.0`. The same guard applies when every labeled grade is zero.
> **Why:** An all-zero judgment set carries no ranking signal; defining NDCG as zero avoids a crash and avoids inventing a perfect score from zero gain.

4. In `agent-trace-debugger`, a parent runs `0..100` with two immediate children running `10..60` and `40..90`. What is the parent's exclusive time, and why not compute it by summing child durations?

> [!success]- Show solution
> **Answer:** The exclusive time is `20 ms`. The children's union is `80 ms` (sum `100`, overlap `20`), so `100 - 80 = 20`. Summing immediate child durations would subtract `100` and report `0 ms`.
> **Why:** Parallel children overlap; `unionDuration` sorts and merges intervals so waiting time is measured once.

5. The sample baseline and changed trace both have 100 ms wall time. Why does the CLI still report a regression, and which fields prove it?

> [!success]- Show solution
> **Answer:** The changed `draft` span becomes an error and its tokens rise from `100` to `300`, so `report.comparison` reports `error_delta: 1` and `token_delta: 200` while `wall_time_delta_ms` is `0`.
> **Why:** Latency alone is a lossy proxy for agent behavior; failed-span tokens and error counts reveal spending and failure changes that wall time hides.

6. Why does the OTLP adapter subtract the minimum `startTimeUnixNano` as a `BigInt` before converting to milliseconds, rather than converting each timestamp independently with `Number()`?

> [!success]- Show solution
> **Answer:** Unix nanosecond timestamps around `1.78e18` exceed the exact integer range of JavaScript `Number`. Subtracting a `BigInt` epoch first keeps the difference small, then `Number(diff) / 1e6` produces accurate relative milliseconds.
> **Why:** Cross-machine normalization and precision preservation are required, otherwise relative timing loses resolution and containment checks can misclassify spans.

7. In `tool-call-firewall`, `decide` allows `reader` to read a relative path such as `notes.md`. Why is that lexical decision insufficient as the only safety check?

> [!success]- Show solution
> **Answer:** `decide` performs lexical policy only. `dispatch` canonicalizes the root and the joined target, then requires `target.starts_with(&base)` and `target.is_file()`, which rejects a symlink inside the workspace that resolves outside the root.
> **Why:** Lexical path checks cannot resolve symlinks or equivalent filesystem paths; containment must be enforced against canonical paths at execution time.

8. Why does `Approval` compare the full `Call` and why does `ExecutionApproval` also compare write `content` instead of trusting a request id alone?

> [!success]- Show solution
> **Answer:** An approval must be bound to the exact typed request (id, role, tool, argument) and, for writes, the exact content. A changed argument or payload returns `Error::Conflict` without setting `used` or writing the file; an already-used approval returns `Error::Conflict` on replay.
> **Why:** Request ids are labels, not a proof of the authorized operation; binding the full request and payload prevents argument-swapping and replay attacks.

## Build and experiment task

**Goal:** Force a retrieval regression in the published Orchard fixture, confirm that query-level evidence catches it, and prove the grader's strict learner path behaves as documented.

1. Initialize a learner workspace from the repository root:

```bash
python3 scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab
```

2. Copy the four reference functions from `projects/retrieval-evaluation-lab/solution/main.py` into `learning-artifacts/retrieval-evaluation-lab/main.py` (or implement them stage by stage). Run the cumulative strict grader and confirm all four stages pass with nonzero tests and zero skips:

```bash
python3 scripts/project_test.py retrieval-evaluation-lab --all --path learning-artifacts/retrieval-evaluation-lab --strict
```

3. Copy `projects/retrieval-evaluation-lab/examples/candidate.json` to `modified-candidate.json`; it already reorders `restore` to `["old", "runbook"]` against the baseline's `["runbook", "old"]`. Run the learner CLI with `--out` and `--fail-on-regression`, and record the exit code:

```bash
python3 learning-artifacts/retrieval-evaluation-lab/cli.py projects/retrieval-evaluation-lab/examples/baseline.json modified-candidate.json projects/retrieval-evaluation-lab/examples/judgments.json --out retrieval-diff.json --fail-on-regression
echo $?
```

4. Inspect `retrieval-diff.json`. Verify that `regressions` is at least `1`, the first delta has `"query": "restore"` and a negative `delta_ndcg`, `before` is `["runbook", "old"]`, `after` is `["old", "runbook"]`, and `evaluation_scope` states that unjudged documents receive zero gain. Confirm the CLI exited with status `1`.

5. As a second check on the same workspace, run the strict grader with `--report completion.json` and verify that `projects[0].mode` is `"learner"`, `allStagesPassed` is `true`, and `certificateEligible` is `true` only after the stages pass. Then run the reference check `python3 scripts/project_test.py retrieval-evaluation-lab --all --solution --strict` and verify it reports solution mode without granting learner eligibility.

**Verification criteria:** the workspace passes all four stages under `--strict`; the modified candidate produces a visible `restore` regression and exit code `1` under `--fail-on-regression`; the report JSON matches the roles and eligibility rules in `scripts/project_test.py`; and you can explain which query regressed, why `restore`'s NDCG dropped, and how the `unjudged` count keeps labeling gaps visible.

**Next chapter:** Continue to [[AI/03_Labs_And_Practice/Cheat_Sheets/AI_From_Scratch_Reference|02 — Cheat sheet, decision matrix, and glossary]] to condense the formulas, commands, serving choices, and failure modes from Phases 00–19 into a reference you can reuse.
