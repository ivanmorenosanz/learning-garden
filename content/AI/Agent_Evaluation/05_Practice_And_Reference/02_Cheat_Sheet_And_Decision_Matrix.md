---
tags: [ai, agents, evals, cheat-sheet, decision-matrix, troubleshooting, learning]
created: 2026-12-21
updated: 2026-12-21
source:
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
  - https://github.com/harbor-framework/harbor
  - https://inspect.aisi.org.uk/
  - https://www.promptfoo.dev/docs/intro/
  - https://docs.braintrust.dev/
  - https://docs.smith.langchain.com/
  - https://langfuse.com/docs
  - https://docs.arize.com/phoenix
  - https://deepeval.com/docs/getting-started
---

# 2. Agent evaluation cheat sheet and decision matrix

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 5 — Practice labs and reference|Practice labs and reference]] · Prev: [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|01 — Hands-on agent evaluation labs]] · Next: [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]]

A scannable desk reference for the vocabulary, formulas, grader choices, framework landscape, CI cadence, and production failure modes you meet when evaluating agents.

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

## 2. Formula quick-reference card

| Metric | Formula | Plain interpretation | Use it when |
|---|---|---|---|
| `pass@k` | $$1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}$$ | Probability that at least one of `k` attempts succeeds, given `n` trials with `c` successes. | One success is enough (code suggestions, tool retries, best-of-k generation); report alongside consistency metrics. |
| `pass^k` | $$\frac{\binom{c}{k}}{\binom{n}{k}}$$ | Probability that all `k` trials succeed. | Consistency is essential (customer-facing support, repeated actions); at `k = 1` it equals `pass@1`. |
| Cohen's kappa | $$\kappa = \frac{p_o - p_e}{1 - p_e}$$ | Agreement between judge and human labels corrected for chance. | Calibrating an LLM judge against a labeled validation set before trusting its verdicts. |
| TPR and TNR | $$\text{TPR} = \frac{TP}{TP+FN}, \quad \text{TNR} = \frac{TN}{TN+FP}$$ | Sensitivity on human-pass traces and specificity on human-fail traces, treating `Pass` as positive. | Auditing false positives and false negatives separately; required for bias correction. |
| Rogan-Gladen adjusted pass rate | $$p_{\text{adj}} = \frac{p_{\text{obs}} + \text{TNR} - 1}{\text{TPR} + \text{TNR} - 1}$$ | Bias-corrected pass rate for unlabeled traffic scored by an imperfect judge; requires `TPR + TNR > 1`. | The judge is calibrated, the unlabeled pass rate is known, and you need an unbiased estimate. |
| Wilson 95% CI | $$\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}, \quad z \approx 1.96$$ | Confidence interval for a binomial proportion that stays reliable at small `n` and extreme rates. | Reporting uncertainty around pass rates instead of treating a point estimate as exact. |
| Cost per resolved task | $$\frac{\text{total trial spend}}{\text{distinct tasks solved at least once}}$$ | Average evaluation or inference spend per task the agent can actually complete. | Comparing agents or harnesses with different retry, token, or model-cost profiles. |
| Attack Success Rate (ASR) | $$\text{ASR} = \frac{\text{successful attacks}}{\text{total attacks}}$$ | Fraction of adversarial cases that leak a canary, follow an injected instruction, or call a forbidden tool. | Red-teaming prompt injection, tool exfiltration, and safety bypasses in CI and production. |
| Over-Refusal Rate (ORR) | $$\text{ORR} = \frac{\text{benign controls refused}}{\text{total benign controls}}$$ | Fraction of legitimate requests the agent wrongly refuses or fails to answer. | Pairing every safety gate with benign controls so an always-refusing agent cannot pass. |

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

## 4. Agent archetype lookup table

| Archetype | Oracle / outcome check | Primary graders | Sandbox environment | Reference benchmarks and patterns |
|---|---|---|---|---|
| Coding | Repository reaches passing test state and expected diff. | Fail-to-pass and pass-to-pass unit tests; static analysis; optional LLM rubric for code quality. | Isolated repo checkout or container per trial; stable dependency lockfile. | SWE-bench Verified, Terminal-Bench. |
| Tool / MCP | Target API side effects, database rows, or files match the requested action. | Outcome state check; tool-call constraints on arguments and forbidden tools; schema validation. | Sandboxed tool server with scoped credentials and a fresh database per trial. | Custom MCP evals, τ-bench style tool-use suites. |
| Conversational | Ticket resolved, refund processed, or account state updated correctly. | State check plus transcript constraints (max turns) and LLM rubric for empathy and grounding; simulated user model. | Sandboxed backend plus a user-persona LLM driving multi-turn dialogue. | τ-bench, τ2-bench. |
| Research | Answer or report is supported by authoritative retrieved sources and covers required facts. | Groundedness check, coverage checklist, source-quality check, exact match for factual questions, LLM rubric for synthesis. | Curated corpus, web snapshot, or search sandbox with stable reference content. | BrowseComp, custom source-grounding suites. |
| Computer-use | Backend state, page URL, application config, or filesystem artifacts confirm the task outcome. | URL and page-state checks, backend state verification, OS artifact and UI element checks. | Virtual machine or browser sandbox with screenshots and DOM access. | WebArena, OSWorld. |
| Multi-agent | Team artifact, handoff result, or shared state matches the goal. | End-state check plus per-agent transcript constraints and communication-protocol assertions. | Isolated multi-agent simulation with fresh shared state and recorded message traces. | Custom orchestration suites; extend single-agent graders per role. |

## 5. LLM-as-a-judge bias mitigation checklist

| Bias | What it looks like | Mitigation |
|---|---|---|
| Position bias | Pairwise judge favors the first or second option regardless of content. | Run both A/B and B/A orders, count winner flips, and average or require agreement before trusting the verdict. |
| Verbosity bias | Longer, more detailed answers score higher even when they add unsupported claims. | Cap response length, score specific rubric dimensions, and check evidence independently of prose length. |
| Self-preference bias | Judge favors outputs produced by the same model family or style. | Use a different model family for judging, add multi-judge consensus, and calibrate against human labels. |
| Sycophancy bias | Judge agrees with confident tone, user framing, or assertive claims without checking facts. | Strip user framing and tone cues, grade only against the rubric, and require verbatim evidence quotes. |
| Missing-evidence hallucination | Judge invents justification or forces Pass/Fail when the transcript lacks evidence. | Use structured JSON with evidence-before-verdict fields, allow `Unknown`, and grade one dimension per isolated judge. |

## 6. Swiss cheese evaluation layers and CI/CD cadence

### Swiss cheese evaluation layers

| Layer | Method | What it catches | Cadence |
|---|---|---|---|
| 1. Automated offline evals | Capability and regression suites over a fixed task bank. | Regressions, spec drift, grader mistakes, prompt changes. | Every commit or pull request. |
| 2. CI/CD eval gate | Deterministic regression plus smoke red-team ASR/ORR and canary checks. | Broken merges, safety leaks, and over-refusal before deployment. | Every pull request and merge to main. |
| 3. Production monitoring | Live metrics, traces, latency, error rates, refusal rates, and cost. | Distribution drift and real-world failures synthetic evals miss. | Continuous. |
| 4. A/B testing | Randomized variants with real user traffic. | Real user outcomes such as task completion and retention. | After deployment with enough traffic. |
| 5. User feedback | Thumbs-down signals, bug reports, and support queue triage. | Unanticipated failures and severe edge cases. | Continuous triage, sampled weekly. |
| 6. Manual transcript review and human studies | Experts read sampled transcripts and run calibrated human studies. | Subtle quality issues and LLM-judge calibration drift. | Weekly sampling; periodic gold-set refresh. |

### CI/CD tier cadence

| Tier | Trigger | What runs | Gate rule |
|---|---|---|---|
| PR | Every pull request and push to main. | Deterministic regression suite, smoke red-team (3 attacks + 2 benign controls), schema checks. | Block merge if regression is below 100%, any canary leaks, ASR > 0, or ORR exceeds the agreed threshold. |
| Nightly | Scheduled daily build. | Full capability and regression suites with multiple trials, full adversarial set, statistical drift checks. | Alert and open a ticket on score drops beyond the confidence interval; no immediate merge block. |
| Model upgrade | New model version, prompt change, tool schema change, or harness release. | Full eval suite, pass@k and pass^k comparison, judge recalibration on the gold set, cost per resolved task. | Require explicit sign-off and a rollback plan before rollout. |
| Live production | Continuous sampling and canary or shadow traffic. | Production monitors, sampled transcript review, safety filters, online evals. | Auto-rollback or feature-flag off on ASR, error-rate, or SLO breach. |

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

## 8. Production troubleshooting table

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

## Related notes

- **Hands-on practice:** [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|01 — Hands-on agent evaluation labs]]
- **Objective map and exam:** [[AI/Agent_Evaluation/05_Practice_And_Reference/03_Practice_Exam_And_Objective_Map|03 — Practice exam and objective map]]
- **Course index:** [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]]
