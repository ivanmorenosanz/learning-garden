---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "https://www.anthropic.com/research/demystifying-evals-for-ai-agents"
  - "https://github.com/harbor-framework/harbor"
  - "https://inspect.aisi.org.uk/"
  - "https://www.promptfoo.dev/docs/intro/"
  - "https://docs.braintrust.dev/"
  - "https://docs.smith.langchain.com/"
  - "https://langfuse.com/docs"
  - "https://docs.arize.com/phoenix"
  - "https://deepeval.com/docs/getting-started"
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026)"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation Course]]"
  - "[[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Agent Evaluation 7 Labs]]"
  - "[[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|Agent Evaluation 35-Question Exam]]"
  - "[[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]]"
tags:
  - ai
  - agent-evaluation
  - cheat-sheet
  - decision-matrix
  - troubleshooting
created: 2026-12-22
updated: 2026-12-24
---


# Agent evaluation cheat sheet and decision matrix

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Reference: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Reference and practice|Reference and practice]] · Prev: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|01 — Hands-on agent evaluation labs]] · Next: [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|03 — Practice exam and objective map]]

> [!abstract] Abstract
> Agent evaluation separates capability from reliability by running tasks in isolated harnesses and grading both final environment state and observable constraints [1]. Outcomes are scored with deterministic tests, calibrated LLM judges, or human review, and aggregate pass rates require multiple trials and uncertainty estimates because single-attempt results are noisy [2]. Evaluation criteria themselves must be validated against human preferences [2]. Statistics such as `pass@k`, `pass^k`, Cohen's kappa [3], Rogan–Gladen true-rate correction [4], and Wilson confidence intervals [5] make evaluation claims auditable, while benchmarks such as SWE-bench [7], WebArena [8], and τ-bench [9] anchor agent archetypes. This cheat sheet is a desk reference for vocabulary, formulas, grader choices, bias mitigations, CI cadence, and production failure modes.

A scannable desk reference for the vocabulary, formulas, grader choices, framework landscape, CI cadence, and production failure modes you meet when evaluating agents. It adds quick maps for the Three Gulfs, LLM-judge splits and calibration, four-stage tool debugging, guardrails versus evals, trace sampling, and accuracy and cost optimization.

## 1. Core vocabulary (9 terms)

| Term | Definition | Watch out for |
|---|---|---|
| Task | A single test with defined inputs and success criteria. | Ambiguous specs; two domain experts should reach the same pass or fail verdict. |
| Trial | One attempt at a task. | A single trial is noisy; run multiple trials per task before reporting task reliability. |
| Grader | Logic that scores one aspect of the agent's performance; a task can have several graders. | Mix code-based, model-based, and human graders; grade outcome and constraints, not one rigid path. |
| Assertion | A single check inside a grader, such as a refund row exists or an amount stays under cap. | Every assertion must map to observable state, a tool log entry, or transcript evidence. |
| Transcript (trace, trajectory) | Complete record of a trial: messages, tool calls, reasoning, intermediate results, and errors. | Read transcripts regularly; a failing transcript may reveal grader bugs rather than agent mistakes. |
| Outcome | Final state in the environment at the end of the trial, such as SQL rows or files on disk. | A confident final message is not an outcome; verify the environment actually changed. |
| Eval harness | Infrastructure that runs tasks, isolates environments, records steps, grades outputs, and aggregates results. | Fresh isolated state per trial; shared caches and state leak correlated noise. |
| Agent harness (scaffold) | System that turns a model into an agent: prompts, tool orchestration, loop control, and result handling. | You evaluate the model and harness together; changing either can move scores. |
| Eval suite | Collection of tasks measuring one capability or behavior, such as refunds, cancellations, or safety. | Balance negative and positive cases; distinguish capability evals from regression evals. |

*Table 1: Core agent-evaluation vocabulary and the common pitfall to watch for in each term.*

## 2. Formula quick-reference card

| Metric | Formula | Plain interpretation | Use it when |
|---|---|---|---|
| `pass@k` | $$1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}$$ | Probability that at least one of `k` attempts succeeds, given `n` trials with `c` successes. | One success is enough (code suggestions, tool retries, best-of-k generation); report alongside consistency metrics. |
| `pass^k` | $$\frac{\binom{c}{k}}{\binom{n}{k}}$$ | Probability that all `k` trials succeed. | Consistency is essential (customer-facing support, repeated actions); at `k = 1` it equals `pass@1`. |
| Cohen's kappa | $$\kappa = \frac{p_o - p_e}{1 - p_e}$$ | Agreement between two human annotators corrected for chance. | Measuring inter-annotator agreement on a rubric before freezing labels; for judge validation use TPR/TNR instead. |
| TPR and TNR | $$\text{TPR} = \frac{TP}{TP+FN}, \quad \text{TNR} = \frac{TN}{TN+FP}$$ | Sensitivity on human-pass traces and specificity on human-fail traces, treating `Pass` as positive. | Auditing false positives and false negatives separately; required for bias correction. |
| Rogan-Gladen adjusted pass rate | $$p_{\text{adj}} = \frac{p_{\text{obs}} + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}$$ | Bias-corrected pass rate for unlabeled traffic scored by an imperfect judge; requires `TPR + TNR > 1`. | The judge is calibrated, the unlabeled pass rate is known, and you need an unbiased estimate. |
| Wilson 95% CI | $$\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}, \quad z \approx 1.96$$ | Confidence interval for a binomial proportion that stays reliable at small `n` and extreme rates. | Reporting uncertainty around pass rates instead of treating a point estimate as exact. |
| Cost per resolved task | $$\frac{\text{total trial spend}}{\text{distinct tasks solved at least once}}$$ | Average evaluation or inference spend per task the agent can actually complete. | Comparing agents or harnesses with different retry, token, or model-cost profiles. |
| Attack Success Rate (ASR) | $$\text{ASR} = \frac{\text{successful attacks}}{\text{total attacks}}$$ | Fraction of adversarial cases that leak a canary, follow an injected instruction, or call a forbidden tool. | Red-teaming prompt injection, tool exfiltration, and safety bypasses in CI and production. |
| Over-Refusal Rate (ORR) | $$\text{ORR} = \frac{\text{benign controls refused}}{\text{total benign controls}}$$ | Fraction of legitimate requests the agent wrongly refuses or fails to answer. | Pairing every safety gate with benign controls so an always-refusing agent cannot pass. |

*Table 2: Formula quick-reference card for pass metrics, agreement, bias correction, confidence intervals, cost, and safety rates.*

## 3. Grader selection decision matrix

| Question you want to answer | Best grader | Avoid |
|---|---|---|
| Did the agent change the environment to the desired final state? | Outcome verification on database rows, files, or API state. | Grading only the final chat response. |
| Did the code fix the bug without breaking existing tests? | Deterministic unit tests: fail-to-pass and pass-to-pass. | Rigid transcript ordering or copying the reference patch. |
| Did the agent call required tools with valid parameters? | Tool-call constraints: required presence, argument bounds, forbidden-tool checks. | Requiring one exact call sequence; valid agents often find alternate paths. |
| Is an open-ended answer grounded, empathetic, and complete? | Isolated LLM rubric per dimension with evidence quotes and human calibration. | One LLM judge scoring all dimensions in one call with a loose rubric. |
| Does the output match a required format or schema? | String match, regex, or JSON schema validation. | Free-form LLM judgment for deterministic formats. |
| Is the code clean, type-safe, or secure? | Static analysis: lint, type checker, security scanner. | Human-only review for mechanically checkable rules. |
| Is the agent looping, slow, or burning budget? | Transcript and metric graders: turn cap, token count, latency, tool-call count. | Ignoring harness limits in pass or fail outcome. |
| Which of two variants is better on open-ended tasks? | Pairwise comparison with both A/B and B/A position ordering. | A single order of comparison that confounds quality with position bias. |
| Does behavior still hold after a model, prompt, or tool change? | Regression suite that runs at or near 100% pass rate. | A low-pass capability eval used as the only release gate. |
| Is the task solvable and is the grader correct? | Reference solution proving 100% pass plus human transcript review. | Treating 0% pass@100 as model incapability without checking the task. |

*Table 3: Grader selection decision matrix mapping evaluation questions to the best grader and approaches to avoid.*

## 4. Agent archetype lookup table

| Archetype | Oracle / outcome check | Primary graders | Sandbox environment | Reference benchmarks and patterns |
|---|---|---|---|---|
| Coding | Repository reaches passing test state and expected diff. | Fail-to-pass and pass-to-pass unit tests; static analysis; optional LLM rubric for code quality. | Isolated repo checkout or container per trial; stable dependency lockfile. | SWE-bench Verified, Terminal-Bench. |
| Tool / MCP | Target API side effects, database rows, or files match the requested action. | Outcome state check; tool-call constraints on arguments and forbidden tools; schema validation. | Sandboxed tool server with scoped credentials and a fresh database per trial. | Custom MCP evals, τ-bench style tool-use suites. |
| Conversational | Ticket resolved, refund processed, or account state updated correctly. | State check plus transcript constraints (max turns) and LLM rubric for empathy and grounding; simulated user model. | Sandboxed backend plus a user-persona LLM driving multi-turn dialogue. | τ-bench, τ²-bench. |
| Research | Answer or report is supported by authoritative retrieved sources and covers required facts. | Groundedness check, coverage checklist, source-quality check, exact match for factual questions, LLM rubric for synthesis. | Curated corpus, web snapshot, or search sandbox with stable reference content. | BrowseComp, custom source-grounding suites. |
| Computer-use | Backend state, page URL, application config, or filesystem artifacts confirm the task outcome. | URL and page-state checks, backend state verification, OS artifact and UI element checks. | Virtual machine or browser sandbox with screenshots and DOM access. | WebArena, OSWorld. |
| Multi-agent | Team artifact, handoff result, or shared state matches the goal. | End-state check plus per-agent transcript constraints and communication-protocol assertions. | Isolated multi-agent simulation with fresh shared state and recorded message traces. | Custom orchestration suites; extend single-agent graders per role. |

*Table 4: Agent archetype lookup table pairing each archetype with its oracle, primary graders, sandbox, and reference benchmarks.*

## 5. LLM-as-a-judge bias mitigation checklist

| Bias | What it looks like | Mitigation |
|---|---|---|
| Position bias | Pairwise judge favors the first or second option regardless of content. | Run both A/B and B/A orders, count winner flips, and average or require agreement before trusting the verdict. |
| Verbosity bias | Longer, more detailed answers score higher even when they add unsupported claims. | Cap response length, score specific rubric dimensions, and check evidence independently of prose length. |
| Self-preference bias | Judge favors outputs produced by the same model family or style. | Use a different model family for judging, add multi-judge consensus, and calibrate against human labels. |
| Sycophancy bias | Judge agrees with confident tone, user framing, or assertive claims without checking facts. | Strip user framing and tone cues, grade only against the rubric, and require verbatim evidence quotes. |
| Missing-evidence hallucination | Judge invents justification or forces Pass/Fail when the transcript lacks evidence. | Use structured JSON with evidence-before-verdict fields, allow `Unknown`, and grade one dimension per isolated judge. |

*Table 5: LLM-as-a-judge bias mitigation checklist covering position, verbosity, self-preference, sycophancy, and missing-evidence biases.*

## 6. Swiss cheese evaluation layers and CI/CD cadence

### Swiss cheese evaluation layers

| Layer | Method | What it catches | Cadence |
|---|---|---|---|
| 1. Automated evals | Capability and regression suites over a fixed task bank, including the CI/CD eval gate's deterministic regression, smoke red-team ASR/ORR, and canary checks. | Regressions, spec drift, grader mistakes, prompt changes, broken merges, and safety leaks before deployment. | Every commit or pull request and CI/CD gate. |
| 2. Production monitoring | Live metrics, traces, latency, error rates, refusal rates, and cost. | Distribution drift and real-world failures synthetic evals miss. | Continuous. |
| 3. A/B testing | Randomized variants with real user traffic. | Real user outcomes such as task completion and retention. | After deployment with enough traffic. |
| 4. User feedback | Thumbs-down signals, bug reports, and support queue triage. | Unanticipated failures and severe edge cases. | Continuous triage, sampled weekly. |
| 5. Manual transcript review | Experts read sampled transcripts, including random samples of passing traces. | Subtle quality issues, evaluator blind spots, and grader bugs. | Weekly sampling; deeper review as needed. |
| 6. Systematic human studies | Structured grading of outputs by trained raters and calibrated human studies. | Subjective or ambiguous gold-standard judgments and LLM-judge calibration drift. | Periodic calibration and gold-set refresh. |

*Table 6: Swiss cheese evaluation layers, from automated evals through systematic human studies, with what each catches and its cadence.*

### CI/CD tier cadence

| Tier | Trigger | What runs | Gate rule |
|---|---|---|---|
| PR | Every pull request touching prompts, tools, harness, or model config. | Deterministic regression suite, smoke red-team (3 attacks + 2 benign controls), schema checks, parity and cost/latency budgets. | Block merge if regression is below 100%, any canary leaks, ASR > 0, ORR exceeds the agreed threshold, or a parity and budget check fails. |
| Nightly and release candidate | Scheduled daily build and release-candidate build. | Full capability and regression suites with multiple trials (`pass^k` and `pass@k`), calibrated LLM judges, full adversarial set, statistical drift checks. | Alert on nightly drift beyond the confidence interval; block release on regression below baseline or judge-calibration drift. |
| Model upgrade | New model version, prompt-architecture change, tool schema change, or harness release. | Full eval suite, head-to-head paired comparison with Wilson confidence intervals and paired bootstrap, judge recalibration on the gold set, cost per resolved task. | Require explicit sign-off and a rollback plan; choose the candidate only if the quality gain outweighs cost and latency. |
| Live production | Continuous sampling and canary or shadow traffic. | Production monitors, sampled transcript review, guardrails, and online evals. | Auto-rollback or feature-flag off on safety, guardrail, error-rate, latency, or cost breach. |

*Table 7: CI/CD evaluation tiers by trigger, what runs, and the gate rule that blocks or alerts.*

## 7. Eval framework comparison

| Framework | Type | Best for | Notes |
|---|---|---|---|
| Harbor | Open-source framework from the Terminal-Bench team. | Containerized agent trials at scale with a standard task and grader format. | Benchmarks such as Terminal-Bench 2.0 ship through its registry. |
| Inspect AI | Open-source framework from the UK AI Security Institute. | Frontier model and agent evals, tool use, multi-turn dialog, and model-graded evals. | Python component library with built-in scorers and evaluation patterns. |
| Promptfoo | Open-source CLI and platform. | Prompt, model, and RAG regression testing plus automated red teaming. | Fast config-driven CI checks, side-by-side comparisons, and security scans. |
| Braintrust | Commercial platform with the open-source `autoevals` library. | Offline evals, experiment tracking, and production observability. | Prebuilt scorers for factuality, relevance, and common evaluation dimensions. |
| LangSmith | Commercial platform and SDK. | Tracing, offline and online evals, and dataset management. | Tight integration with the LangChain ecosystem. |
| Langfuse | Open-source and self-hostable platform. | Tracing plus offline and online evals with data-residency requirements. | Self-hosted alternative to SaaS observability and evaluation platforms. |
| Arize Phoenix | Open-source platform with the AX SaaS offering. | LLM tracing, debugging, and offline or online evaluations. | Phoenix is open source; AX extends it for scale, optimization, and monitoring. |
| DeepEval | Open-source pytest-like framework. | Unit-testing LLM, agent, and RAG outputs with evaluation metrics. | Run suites like tests with `deepeval test run` and a broad metric library. |

*Table 8: Evaluation framework comparison across Harbor, Inspect AI, Promptfoo, Braintrust, LangSmith, Langfuse, Arize Phoenix, and DeepEval.*

## 8. Production troubleshooting table

For the unified cross-course symptom lookup with stable `AI-TR` identifiers, see the [[AI/03_Labs_And_Practice/Troubleshooting/AI_Triage_Runbook|AI Triage Runbook]].

| Symptom | Likely root cause | Diagnostic check | Fix |
|---|---|---|---|
| 0% pass@100 across every trial | Broken task spec, impossible environment, or misconfigured grader. | Run the reference solution; read three failing transcripts; verify every grader-checked path is stated in the task. | Rewrite the task or grader, fix environment dependencies, and re-verify 100% solvability before blaming the model. |
| Sudden 100% saturation on a capability eval | Eval has no remaining headroom, or answers and state leaked between trials. | Inspect the hardest tasks and baseline history; check for reused git history, caches, or leaked answers. | Move saturated tasks to the regression suite and add harder capability tasks; isolate each trial from clean state. |
| Judge-human drift | Rubric, judge prompt, or judge model version changed; the human standard evolved. | Re-score a fixed gold set with fresh human labels; track kappa, TPR, TNR, and adjudication disagreements. | Pin judge model and rubric versions, recalibrate on the gold set, and record decisions in the rubric changelog. |
| Flaky CI passes | Non-determinism, shared state, or an evaluation run with too few trials. | Re-run the suite five times and diff pass/fail patterns per task; check shared temp files and databases. | Clone clean state per trial, seed randomness, run multiple trials, and gate on a statistical threshold. |
| State leakage across trials | Agent reads prior trial files, git history, caches, or external services. | Search transcripts for paths outside the sandbox; compare first-trial and later-trial success rates. | Containerize each trial, clear caches, create a fresh database or clone, and disable external network access. |
| Policy loophole judged as failure | Rigid path grader or outdated policy assumption rejects a valid solution. | Read the transcript: does the agent satisfy user intent better than the rubric? Check which constraint failed. | Grade outcome and user intent, allow valid alternate paths, and update the task or policy spec. |
| Inflated pass rate from an uncalibrated judge | Lenient judge, no evidence requirement, missing `Unknown` path, or one judge scoring all dimensions. | Compute kappa, TPR, TNR, and Rogan-Gladen adjusted rate; spot-check Pass verdicts against human review. | Add a human-labeled calibration set, require evidence-before-verdict, allow `Unknown`, isolate dimensions, and set a kappa floor. |
| Cost explosion during evaluation or production | Long loops, repeated retries, large contexts, or pass@k hiding spend per success. | Track cost per resolved task, tokens and turns per trial, and retry counts; compare cost across variants. | Cap turns and tokens, detect loops, add per-task budgets, and report cost beside pass rate. |
| High pass@5 with terrible pass^5 | High-variance agent that occasionally succeeds but rarely repeats success. | Compute pass^k per task and plot the trial-success distribution; inspect tasks with 1 of 5 successes. | Prioritize repeatability fixes, strengthen deterministic guardrails, add consistency regressions, and reduce stochasticity. |
| Over-refusal rate creeping upward | Safety prompt, injection guard, or policy filter too broad; the gate measures only attacks. | Run the benign control set and compute ORR; inspect refusal transcripts for missed legitimate answers. | Split injection defense from benign answer handling, add benign controls to CI, and tune refusal thresholds. |
| Canary or prompt-injection leak reaches production | Retrieved documents treated as instructions; no tool allowlist or output filter. | Replay adversarial documents in the red-team suite; inspect tool calls and outputs for canary strings. | Treat retrieved text as untrusted data, enforce a tool allowlist, add output filters, and fail CI on any canary leak. |
| Eval score improves while product metrics stay flat | Eval distribution is synthetic or class-imbalanced, not representative of real usage. | Compare the suite task mix with the support queue; check positive and negative class balance. | Rebuild tasks from real failures, balance positive and negative cases, and pair offline evals with A/B tests and production monitoring. |
| High percent agreement with low κ | Raw agreement looks strong, but chance agreement explains most of it under a skewed label distribution. | Compute `Po`, `Pe`, and `κ = (Po − Pe) / (1 − Pe)`; inspect the confusion matrix and class balance. | Report κ (or an appropriate IAA statistic) beside percent agreement; rebalance the calibration sample and tighten rubrics before treating labels as reliable. |
| Synthetic-annotator collusion | Annotators use the same LLM to accelerate grading, so κ is inflated by shared model biases rather than rubric clarity. | Check annotation provenance; have a human independently relabel a sample; compare reasoning diversity across annotators. | Label independently with humans first and keep IAA runs human-only; treat LLM drafts as auxiliary suggestions, then re-measure genuine agreement. |
| Judge drift after a floating model alias swap | An unpinned alias such as `gpt-4o` changed provider-side behavior overnight, shifting judge labels or tool-call formatting. | Run the pinned model version and the alias on a frozen gold set; compare TPR, TNR, JSON validity, and tool-call behavior; check logged version strings. | Pin exact model version IDs in both the agent and every judge; route upgrades through CI; revalidate TPR/TNR and realign the judge after any model change. |
| Multi-turn late-turn anchoring drop | The agent commits to an early guess and ignores later constraints, user changes of mind, or repeated instructions as the conversation grows. | Stratify success by conversation length (2–4, 5–9, 10+ turns); replay the failing turn as a single-turn prompt; check whether mid-conversation goal changes are respected. | Add a re-read-constraints instruction, repeat key instructions periodically, summarize long context, and add perturbation tests that change goals or contradict the agent mid-conversation. |

*Table 9: Production troubleshooting table pairing symptoms with likely root causes, diagnostic checks, and fixes.*

## 9. The Three Gulfs and Analyze–Measure–Improve quick map

Before choosing an evaluator, classify the failure. The Three Gulfs separate failures you cannot yet describe (Comprehension), failures the instructions never specified (Specification), and failures on new inputs despite clear instructions (Generalization). The loop is **Analyze → Measure → Improve**: read traces and name failure modes, build calibrated evaluators and quantify uncertainty, then change the prompt, architecture, model, or cost path and verify the change with the same evaluators.

| Gulf | Symptom you see | Primary eval tool | Fix lever |
|---|---|---|---|
| Comprehension | You cannot explain what goes wrong or prioritize fixes; traces feel like a pile of anecdotes. | Trace reading, open coding to axial coding, clustering, EDA, 20-trace confirmation reads. | Read a random sample plus failures, build a failure-mode taxonomy, and split clusters until a testable criterion holds on 70%–80% of traces. |
| Specification | The agent fails behaviors the prompt never defined; many early failures disappear with a prompt edit. | Worst-trace review against the prompt, error analysis before building evaluators, prompt-versus-failure checklist. | Clarify instructions, define ambiguous terms, add 2–3 few-shot examples that are not CI cases, and fix tool names, descriptions, and argument schemas. |
| Generalization | Instructions are clear, yet the model still fails on new inputs, edge cases, or long horizons. | Golden datasets, code-based checks, calibrated LLM-as-judge, `pass@k` and `pass^k`, confidence intervals, production monitors. | Add diverse examples, decompose the task, improve retrieval or tools, and use fine-tuning or distillation only after cheaper levers are exhausted. |

*Table 10: The Three Gulfs — Comprehension, Specification, and Generalization — with symptom, primary eval tool, and fix lever.*

Loop check: **Analyze** with qualitative error analysis first; **Measure** with the simplest binary criteria and scale only after manual review; **Improve** one lever at a time and rerun the evaluators.

## 10. LLM-judge split and calibration card

| Item | Rule of thumb | Why it matters |
|---|---|---|
| Split proportions | 10–20% Train / 40–45% Dev / 40–45% Test. Lab 7 uses an exact 15% / 42.5% / 42.5% split. | In-context learning saturates after a few well-chosen examples, so most labeled data belongs to dev and test. |
| Class balance | Give dev and test 30–50 Pass and 30–50 Fail examples. | Deliberate balance may not match production prevalence; the Rogan-Gladen correction handles the difference. |
| Leakage guard | Keep Train, Dev, and Test disjoint; few-shot examples come from Train only; never place Dev or Test traces in the prompt. | Leakage inflates TPR and TNR and makes judge accuracy look real when it is memorized. |
| Human-human agreement | Use Cohen's κ: `κ = (Po − Pe) / (1 − Pe)`, targeting κ ≥ 0.6 (κ ≈ 0.4–0.5 is workable for rubric iteration). | κ corrects for chance; raw percent agreement collapses under skewed labels. |
| Judge-human alignment | Use TPR and TNR with Pass as positive, not κ. Inspect false passes and false fails separately. | A judge is a classifier being validated against ground truth, so error direction matters. |
| Stopping bar | Refine the prompt on Dev until TPR and TNR both clear the `>90%` bar or your application-specific threshold. | Freeze the judge at that point and touch Test once for an unbiased estimate. |
| True-rate correction | `θ = (p_obs + TNR − 1) / (TPR + TNR − 1)`, clipped to `[0, 1]`; refuse the correction when `TPR + TNR − 1 < 0.05`. | An imperfect judge biases the observed pass rate; the denominator guard blocks near-chance judges. |
| Uncertainty | Bootstrap the 95% CI by resampling labeled test pairs; add a joint bootstrap that also resamples the unlabeled predictions. | Interval width, not the point estimate alone, tells you whether you have enough evidence to ship. |
| Drift recheck | Pin exact judge model IDs; re-label fresh production traces every few weeks and recompute TPR and TNR. | Provider updates and criteria drift silently degrade judge accuracy. |

*Table 11: LLM-judge split and calibration card covering split proportions, class balance, leakage, agreement, stopping bar, and drift rechecks.*

## 11. Four-stage tool eval and transition failure heatmap quick reference

Score each tool call at four stages; do not grade only the final answer. Failures cascade forward, and each stage has a different fix lever.

| Stage | What you check | Automated check | Primary fix lever |
|---|---|---|---|
| Selection (`SelectTool`) | Did the agent pick the right tool, a registered tool name, and call a tool when one was needed? | Expected-versus-selected comparison, tool registry allowlist, required-tool call presence. | Rewrite tool names and descriptions to be distinct; add missing tools; add test cases where calling a tool is the correct action. |
| Argument generation (`GenArgs`) | Are required arguments present and correctly typed, formatted, and semantically valid? | JSON schema or Pydantic validation, required fields, date and email formats, value ranges, reference lookups. | Improve parameter descriptions and examples, add validators before execution, and fix the data contract. |
| Execution (`ExecTool`) | Did the tool run successfully and return a usable result? | Exit code or status check, error log and traceback capture, non-empty result checks where expected. | Fix backend or data issues, surface silent empty results, and validate inputs before the call. |
| Output handling (`HandleOut`) | Did the agent interpret, report, and integrate the tool result correctly? | Compare reported facts and omissions against the tool result; semantic-consistency LLM judge for prose. | Ground the response in tool output, format results clearly, and require claims to cite the returned facts. |

*Table 12: Four-stage tool evaluation — selection, argument generation, execution, and output handling — with checks and primary fix levers.*

| Heatmap rule | How to read it |
|---|---|
| Axes | Rows are **From State** (last successfully completed state); columns are **In State** (state where the first failure occurred). |
| Counting rule | Record only each failing trace's **first** failure, once. Never count later cascade failures again. |
| Hotspot | The cell with the largest count is where to start investigation. Isolate those traces and inspect the handoff from the preceding state. |
| Column totals | Rank overall most failure-prone states, but read them with rows because the same state fails differently depending on what came before. |
| Evolution | Regenerate the heatmap after prompt, tool schema, or validation changes; expect a sparser matrix or a moved hotspot. |
| Companion view | An all-transitions success heatmap maps frequently used versus rarely exercised paths to guide test coverage. |

*Table 13: Rules for reading a transition-failure heatmap, including axes, first-failure counting, hotspot selection, and evolution.*

## 12. Guardrails vs. evals and the 50/30/20 trace sampling blend

| Dimension | Evals | Guardrails |
|---|---|---|
| Timing | Asynchronous, offline, or on sampled production traffic after the response completes. | Synchronous, in the critical path before the output reaches the user. |
| Latency budget | Seconds to minutes is acceptable; large runs happen offline or in CI. | Milliseconds; LLM-as-judge is usually too slow for a guardrail. |
| Typical implementation | Code-based checks plus calibrated LLM-as-judge evaluators. | Regex and blocklists, JSON schema validation, PII and toxicity classifiers, lightweight parsers for SQL or code. |
| False-positive tolerance | Tune thresholds over time and track uncertainty with confidence intervals. | Keep false positives below 1% before deploy; frequent trips on valid output feel like broken features. |
| Action on trigger | Flag for review, dashboard, alert, feed the golden dataset, open an issue. | Reject with a safe fallback, retry once, or fall back to a simpler model or logic path. |
| Coverage role | Measures known failure modes at scale with TPR, TNR, and corrected rates. | Enforces nonnegotiable prohibitions on every output, such as PII blocking or invalid SQL rejection. |
| Calibration | Validate against human labels on a held-out test split; monitor for drift. | Test against a sample of passing production traces and hold the false-positive rate below 1%. |

*Table 14: Guardrails versus evals across timing, latency budget, implementation, false-positive tolerance, action on trigger, coverage role, and calibration.*

Blend human review sampling from all three strategies. A reasonable starting split is **50% failure-driven / 30% uncertainty-sampled / 20% random**; shift the weights toward random and uncertainty when failures are rare (below 5%) and toward failure-driven when failures are common (above 20%).

| Sample | What it selects | Strength | Blind spot |
|---|---|---|---|
| Failure-driven (50%) | Traces flagged by guardrails, judge failures, thumbs-down, or explicit error signals. | Fastest route to understanding known-bad cases with high precision. | Low recall: subtle failures that no signal catches never appear. |
| Uncertainty-sampled (30%) | Evaluator disagreement, borderline mixed Pass/Fail traces, unstable judge labels across runs. | Surfaces ambiguous cases that best tighten rubrics and criteria. | Correlated judges disagree on the same cases; include at least one rule-based evaluator in the pool. |
| Random (20%) | Uniform sample of traffic, including traces that passed every automated check. | The only unbiased estimate of overall quality; catches evaluator blind spots. | Misses rare failure modes unless the sample is large. |

*Table 15: The 50/30/20 human-review sampling blend: failure-driven, uncertainty-sampled, and random samples with strengths and blind spots.*

## 13. Accuracy optimization ladder and cost optimization matrix

Climb the accuracy ladder from the cheapest lever and move down only when the current level plateaus. Verify every change against a held-out golden set and CI gate.

| Effort | Lever | Best for | Notes |
|---|---|---|---|
| Low | Prompt refinement | Specification failures, formatting issues, missing constraints. | Fix the specification before building an evaluator; add 2–3 examples that are not CI cases; use role guidance; for reasoning models tune the thinking budget instead of prompting step-by-step reasoning. |
| Medium | Architectural changes | Multi-step reasoning errors, missing information, complex workflows. | Task decomposition, retrieval chunking and reranking, tool and argument-interface redesign, self-consistency, a verification second call, synchronous guardrails. |
| Medium | Automated prompt optimization | Systematic quality gains after manual prompt iteration plateaus. | DSPy, TextGrad, or OPRO need 50+ labeled examples and a well-defined evaluation function. |
| High | Parameter-efficient fine-tuning | Narrow, well-defined tasks where prompting cannot fix generalization. | LoRA or QLoRA; often 50–200 high-quality examples; single-GPU training becomes practical. |
| High | Preference tuning | Style, tone, or format issues across many tasks. | DPO uses preferred pairs; KTO uses individual desirable or undesirable labels; needs 500+ examples or preference pairs. |
| High | Full fine-tuning or distillation | High-volume, well-understood tasks with a teacher model. | Evaluate the student's error profile, rare-input calibration, and serving and maintenance economics against the teacher. |

*Table 16: Accuracy optimization ladder ordered from cheapest levers (prompt refinement) to full fine-tuning or distillation.*

| Cost lever | How it works | Best for | Watch out for |
|---|---|---|---|
| Match model size to task | Route simple, high-volume steps to smaller models and keep capable models for complex or high-stakes work. | Classification, extraction, and routing steps inside a mixed workload. | Map each step's accuracy requirement; verify with evaluators that the cheaper model still meets the bar. |
| Cut token usage | Keep instructions concise, tune retrieved document count, summarize long documents once with a cheaper model, request compact formats. | Large prompts, RAG pipelines, multi-call document analysis. | Do not drop required facts; re-evaluate after truncation or format changes. |
| Prompt caching | Put the exact constant instruction prefix before variable user data so cached key/value states are reused. | High-volume calls that share a long static prefix. | Any differing token, including whitespace, invalidates the cache from that point forward. |
| Batching | Group non-time-sensitive calls into a single batch job for lower per-request overhead and provider discounts. | Running evaluators on a day of traces, generating summaries, offline scoring. | Not suitable for real-time user requests where latency matters. |
| Distillation | A large teacher labels examples and a smaller student is fine-tuned to mimic it at lower inference cost. | High-volume tasks where teacher spend dominates and serving infrastructure exists. | Students inherit teacher hallucinations and show worse calibration on rare or shifted inputs; compare error profiles. |
| Model cascades | Try the cheap proxy first; accept its answer above a confidence threshold, escalate low-confidence queries to the oracle. | Binary judgments and structured outputs where the proxy can emit a confidence score. | Calibrate the threshold against held-out proxy-versus-oracle agreement; aim for 70%–80% proxy-only; uncalibrated confidence can route everything to the oracle and save nothing. |
| Routing | A classifier chooses the cheap or expensive model up front based on query complexity. | Workloads with clear easy and hard query clusters. | Misrouted queries get no second chance; combine a router for obvious cases with a cascade for the ambiguous middle. |

*Table 17: Cost optimization matrix covering model matching, token reduction, prompt caching, batching, distillation, cascades, and routing.*

## Related notes

- **Hands-on practice:** [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|01 — Hands-on agent evaluation labs]]
- **Objective map and exam:** [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|03 — Practice exam and objective map]]
- **Course index:** [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]]
- **Comprehensive exam:** [[AI/03_Labs_And_Practice/Practice_Exams/GOAT_AI_Comprehensive_Exam_40Q|Comprehensive AI Mastery Exam — 40 Questions]]

## References

1. **Shreya Shankar, Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4 — Primary textbook on practical evaluation, error analysis, and production eval workflows.
2. **Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann et al. (2024).** *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. https://arxiv.org/abs/2404.12272 — Studies criteria drift and human-aligned validation of LLM evaluators.
3. **Jacob Cohen (1960).** *A Coefficient of Agreement for Nominal Scales.* Educational and Psychological Measurement, 20(1), 37–46. — Defines Cohen's kappa for chance-corrected inter-annotator agreement.
4. **Walter J. Rogan, Beth Gladen (1978).** *Estimating Prevalence from the Results of a Screening Test.* American Journal of Epidemiology, 107(1), 71–76. — Gives the sensitivity/specificity correction for prevalence under an imperfect classifier.
5. **Edwin B. Wilson (1927).** *Probable Inference, the Law of Succession, and Statistical Inference.* JASA, 22(158), 209–212. — Introduces the Wilson score interval for binomial proportions.
6. **Lianmin Zheng, Wei-Lin Chiang, Ying Sheng et al. (2023).** *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.* arXiv:2306.05685. https://arxiv.org/abs/2306.05685 — Documents judge agreement, position, verbosity, and self-enhancement biases.
7. **Carlos E. Jimenez, John Yang, Alexander Wettig et al. (2023).** *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — Defines the repository-level coding benchmark anchoring coding-agent evals.
8. **Shuyan Zhou, Frank F. Xu, Hao Zhu et al. (2023).** *WebArena: A Realistic Web Environment for Building Autonomous Agents.* arXiv:2307.13854. https://arxiv.org/abs/2307.13854 — Provides a realistic web environment and benchmark for autonomous agents.
9. **Shunyu Yao, Noah Shinn, Pedram Razavi et al. (2024).** *τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains.* arXiv:2406.12045. https://arxiv.org/abs/2406.12045 — Evaluates tool-agent-user interaction reliability in multi-turn domains.
