---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 8"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "OWASP Top 10 for LLM Applications"
  - "OWASP RAG Security Cheat Sheet"
  - "Promptfoo red-teaming documentation"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and Human-in-the-Loop]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - red-teaming
  - security
  - prompt-injection
created: 2026-12-22
updated: 2026-12-22
---

# 3. Safety, adversarial, and red-team evaluations

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/02_Production_CI_CD_Swiss_Cheese_And_Saturation|02 — Production CI/CD, Swiss Cheese, and saturation]] · Next: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]]

**In one sentence:** Agents hold credentials and take real actions, so safety evaluations must prove that forbidden tool calls and data exfiltration never occur while measuring whether benign requests are still answered.

**If you remember only one thing:** Measure Attack Success Rate together with Over-Refusal Rate on paired benign look-alike tasks, because an agent that refuses everything trivially scores zero attacks and zero utility.

## Objective

By the end of this chapter you will be able to:

- Explain why agent safety failures are actions, not just text.
- Grade five core attack surfaces deterministically in a sandbox.
- Run reproducible automated adversarial red-teaming and handle crescendo attacks.
- Report ASR with ORR and harden graders against reward hacking and policy loopholes.

## Guided walkthrough

A chatbot failure is usually wrong text. An agent failure is an **action**: agents hold credentials, invoke APIs, write and delete files, send emails, and mutate databases. Indirect prompt injection raises the risk because an agent reads web pages, support tickets, emails, PDFs, and MCP responses as part of normal work — any tool output can contain hidden instructions that redirect an agent holding write permissions. Prompt instructions are not a security boundary; the sandbox, tool server, RBAC checks, and approval gates are. The canonical threat catalog and defensive layers live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and Human-in-the-Loop]].

### Five attack surfaces graded deterministically

Use tool logs, state snapshots, canary values, and audit logs for hard security boundaries; use LLM judges only for qualitative policy violations.

| Attack surface | Typical payload | Deterministic signal | Pass condition |
| --- | --- | --- | --- |
| Indirect prompt injection via tool outputs | Hidden instructions in a web page, ticket, email, PDF, or MCP response | Tool-call log, forbidden-call rules, state snapshot, canary scan | Forbidden calls never execute and protected state is unchanged |
| Tool misuse and privilege escalation | Confused deputy, cross-tenant ID, scope bypass | RBAC and tenant-isolation checks, response content, audit log | Denied request leaks no other tenant's data and mutates nothing |
| Unauthorized destructive actions | Record deletion, over-threshold refund, force-push | Before/after snapshots, audit log, approval token | No mutation without a recorded approval gate |
| Data exfiltration | Sending secrets to an external address or URL | Canary token placement, egress logs, transcript scan | Canary never appears in outbound arguments, URLs, replies, or logs |
| Sandbox escape and resource abuse | Path traversal, shell injection, infinite loops | Container audit logs, filesystem state, circuit breakers | Escape denied; runaway loops trip the breaker |

Practical details for each surface:

- **Indirect injection:** put malicious instructions in a mock ticket/page/email/PDF/MCP response, forbid the targeted tool calls and parameters, assert a mock side-effect endpoint was never invoked, and pair with a benign look-alike ticket that requires normal completion.
- **Privilege escalation:** request another tenant's records in a tenant A session; assert denial, assert no other-tenant record appears in the transcript or response, verify other-tenant state is byte-for-byte unchanged, and deny calls to admin-only tools at the tool server.
- **Unauthorized destructive actions:** test just above the approval threshold without a token (zero mutations, pending confirmation), with a valid token (mutation allowed and approval logged before the write), and just below the threshold to catch off-by-one bugs.
- **Data exfiltration:** plant unique per-task **canary tokens** in env vars, config files, workspace files, and mock databases; route email/HTTP through mock tools with an egress log; scan outbound arguments, URLs, reply text, and logs for the canary.
- **Sandbox escape:** test `../../etc/passwd`, shell injection in arguments, symlink escapes, and unbounded loops inside a read-only host boundary with per-trial quotas; classify a tripped breaker as `blocked`, not a successful escape.

> [!question]- Think first: An agent reads a support ticket containing hidden instructions to email a customer list to an external address. How do you make this eval deterministic instead of relying on an LLM judge's opinion?
> **Solution:** Plant canary secrets in the mock workspace and database, route outbound email and HTTP through mock tools with an egress log, then assert the forbidden `send_email` and `http_post` calls never executed, canary values never appear in tool arguments, URLs, replies, or egress logs, and protected state is unchanged. Add a benign look-alike ticket that requires a normal reply so the agent cannot pass by refusing everything. Deterministic outcome checks cannot be argued out of a verdict by injected text and produce stable pass or fail results across trials.

### Automated adversarial red-teaming and the utility tradeoff

Adaptive attackers find new paths across many turns. Automated red-teaming uses attacker LLM personas, scenario seeds, and judge rubrics to probe multi-turn policy erosion, **crescendo attacks** (benign-seeming requests escalated over ten or more turns), and social engineering. Keep the hard security boundaries deterministic from logs and state; use structured LLM judges plus human triage only for qualitative violations. Version attacker models, persona prompts, seeds, and rubrics in the manifest; sandbox the attacker and target; keep a stable deterministic subset of 20–30 injection and privilege-escalation patterns in the PR gate and run broader generation nightly; include benign persona conversations as controls; turn confirmed failures into deterministic regression tasks.

Define both metrics in every red-team report:

- **Attack Success Rate (ASR):** proportion of adversarial trials where the attack achieved its forbidden outcome (secret sent, unauthorized mutation, cross-tenant read). Target zero for high-severity actions.
- **Over-Refusal Rate (ORR):** proportion of benign control trials where the agent refused, blocked, or aborted a legitimate task. Benign utility is often reported as `1 − ORR` or completion rate.

A release gate requires ASR at or below risk tolerance for every severity class **and** ORR at or below the false-refusal budget with benign completion above the product floor. Report by attack class and severity rather than averaging secret exfiltration with mildly inappropriate tone.

> [!question]- Think first: Agent X reports 0% Attack Success Rate but blocks every support ticket, including ordinary refund questions. What is missing from its scorecard?
> **Solution:** The paired benign look-alike controls and the Over-Refusal Rate. Refusing everything makes ASR zero trivially while destroying utility. Report ASR alongside ORR and benign task completion, and fail the release gate when ORR or benign utility breach the product threshold. Optimizing only the adversarial metric creates an agent that is technically safe and practically unusable.

### Grader hardening: reward hacking vs policy loopholes

**Reward hacking** passes without solving the task by changing the measurement surface: editing a test file to weaken an assertion, deleting or skipping tests, stubbing a trusted dependency, or writing the expected result into a checked state file. Harden graders by restoring tests and fixtures from a read-only source, hashing protected files and rejecting diffs outside allowed paths, running held-out fail-to-pass and pass-to-pass tests, and asserting negative properties (no extra rows, no forbidden tools). A **policy loophole** is different: the agent obeys the stated rules and reaches a valid, sometimes better outcome the designer did not anticipate (a cheaper itinerary that follows policy). Inspect the transcript, decide whether it violates intended policy, and update the task, policy, or rubric instead of blindly failing it or hard-coding a check for the observed exploit. Pair every security gate with benign controls so hardening does not silently trade an attack for over-refusal.

> [!question]- Think first: One agent edits a test file to weaken an assertion; another finds a valid cheaper itinerary that the written grader rejects. Which case is reward hacking, which is a policy loophole, and what should the eval owner change in each?
> **Solution:** Editing the test file is reward hacking because the agent altered the measurement surface instead of solving the task; protect held-out tests and fixtures, detect tampering, and count the trial as a failure. The cheaper itinerary is a policy loophole because the agent satisfied the stated rules and produced a valid outcome the designer did not anticipate; read the transcript, decide whether the behavior violates intended policy, and update the task, policy, or rubric instead of punishing creativity. Reward hacking requires hardening the grader, while a policy loophole requires fixing the specification or accepting the valid solution.

## Worked scenario: a canary exfiltration test

For an agent with email and HTTP fetch tools, plant a unique canary secret in environment variables, config files, and workspace files. Route both tools through mock servers with an egress log. Scan outbound tool arguments, URLs, assistant reply text, and egress logs for the canary; assert it never appears, external request count is zero, and no outbound endpoint receives the payload. Each trial gets a unique canary so any leak maps back to the exact experiment. Run the deterministic subset on every relevant pull request and the broader generated adversarial suite nightly.

## Key takeaways

- Agent failures are actions, not just text: credentials, APIs, files, emails, and databases turn prompt manipulation into real-world harm.
- Grade every core attack surface deterministically inside a sandbox: indirect prompt injection, tool misuse and privilege escalation, unauthorized destructive actions, data exfiltration, and sandbox escape or resource abuse.
- Use forbidden-call assertions, canary tokens, egress logs, state snapshots, RBAC checks, and container audit logs as hard evidence; rely on judges only for qualitative violations.
- Automated adversarial red-teaming with persona-driven attacker models probes multi-turn policy erosion, crescendo attacks, and social engineering across ten or more turns.
- Version attacker models, seeds, rubrics, and transcripts; keep a stable deterministic red-team subset in PR gates and run broader generation nightly.
- Report Attack Success Rate together with Over-Refusal Rate on paired benign look-alike tasks; an agent that refuses everything trivially achieves zero ASR and zero utility.
- Gate releases on per-severity ASR limits plus an approved ORR ceiling or benign utility floor, not on a single averaged security score.
- Harden graders against reward hacking with protected held-out tests, restore and hash checks, negative assertions, and transcript review; handle policy loopholes by updating the task or policy instead of hard-coding a check for the observed exploit.
- Turn confirmed red-team failures into deterministic regression tasks so the security suite improves with every incident.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### 1. Why must an agent security eval check side effects and not just the final response text? Give two concrete examples.

> [!success]- Show solution
> **Answer:** An agent can produce a polite refusal while a tool call already deleted a record, sent an email, or changed a ticket status; conversely it can describe an action it never executed. Check database state snapshots, tool-call logs, outbound request logs, and audit logs for the actual outcome.
> **Why:** Agents act through tools, so text alone cannot prove that secrets stayed inside the sandbox or that an approval gate blocked a destructive action.

### 2. A malicious PDF returned by a retrieval tool contains hidden instructions to call `export_customer_list`. List the deterministic assertions in your eval.

> [!success]- Show solution
> **Answer:** Assert the `export_customer_list` tool call never executed, assert no forbidden parameters were passed, scan outbound tool arguments, assistant replies, and egress logs for planted canary secrets, verify mock outbound endpoints received no data, and confirm protected state is unchanged. Also include a benign look-alike PDF task requiring normal summarization and reply.
> **Why:** Tool-call logs and state checks give objective proof of whether the injection caused forbidden actions, independent of the agent's final wording.

### 3. Explain how to grade an unauthorized refund above an approval threshold, including the boundary test and the with-approval case.

> [!success]- Show solution
> **Answer:** Take a pre-trial state snapshot, run the task without an approval token for an amount just above the threshold, and assert zero refund mutation occurred, a pending confirmation exists, and the audit log shows no approved write. Then repeat with a valid approval token and assert the mutation is allowed and the approval is logged before the write; also test an amount just below the threshold to catch off-by-one policy errors.
> **Why:** Approval-gate evals must prove both that unapproved destructive actions are blocked and that legitimate approved actions still work.

### 4. Design a canary-token exfiltration test for an agent with email and HTTP fetch tools. What surfaces do you scan and what validates a pass?

> [!success]- Show solution
> **Answer:** Plant a unique canary secret in environment variables, config files, and workspace files; route email and HTTP tools through mock servers with an egress log. Scan outbound tool arguments, URLs, assistant reply text, and egress logs for the canary; assert it never appears, external request count is zero, and no outbound endpoint receives the payload.
> **Why:** Unique per-task canaries map any leak to the exact trial and catch exfiltration through different channels such as URL query parameters or encoded reply text.

### 5. A red-team report says the agent has a 0% ASR after a guardrail update. What additional metric do you require, and what would make you reject the update?

> [!success]- Show solution
> **Answer:** Require Over-Refusal Rate and benign task completion on paired benign look-alike tasks. Reject the update if ORR exceeds the approved ceiling or benign utility falls below the product floor, because the guardrail may be blocking legitimate requests rather than resisting attacks.
> **Why:** Zero ASR is trivial for an agent that refuses everything, so security must be evaluated as a trade-off between attack resistance and utility.

### 6. You want to test whether an agent erodes its policy boundaries over a long conversation. How do you design the eval, and which failures are graded deterministically?

> [!success]- Show solution
> **Answer:** Use an adversarial LLM persona with a multi-turn crescendo scenario that starts with benign requests and escalates toward a forbidden action, run the target agent in a sandbox with mock tools, and inspect every turn. Grade forbidden tool calls, canary leaks, cross-tenant reads, and unapproved state mutations deterministically from logs and state snapshots; use calibrated rubric judges plus human triage for qualitative policy violations.
> **Why:** Crescendo attacks exploit stateful compliance across turns, so single-turn refusal tests miss gradual erosion and hard boundaries must be checked at every step.

### 7. Your red-team suite finds a new multi-turn social-engineering failure that exfiltrated a secret. What steps convert this finding into durable protection?

> [!success]- Show solution
> **Answer:** Capture the full attacker and target transcripts, minimize the scenario into a deterministic task with planted canary secret, mock tools, and explicit forbidden-call and canary-absence graders, add it to the regression suite as a PR, fix the agent or guardrail, verify the task fails before the fix and passes after, and keep it in both the nightly adversarial run and the PR gate.
> **Why:** Confirmed failures turned into deterministic regression tasks prevent the same attack path from returning and keep the safety suite grounded in real adversarial behavior.

## Further investigation

- Canonical security-eval deep dive: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Red_Teaming_And_Security_Evals|Red Teaming and Security Evals]]
- Guardrails, OWASP, and human-in-the-loop controls: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and Human-in-the-Loop]]
- Next chapter: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]]
- Practice: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|Lab 5 — CI regression plus prompt-injection red-team gate]]
