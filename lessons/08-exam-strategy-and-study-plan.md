# Lesson 8: Exam Strategy and Study Plan

**Exam domain:** all · **Time in session:** Segment 5, about 10 minutes

## 1. Time budget

70 items in 120 minutes is about **1 min 43 s per item**. Ten items are unscored, but they are not marked, so treat every item as scored.

| Checkpoint | Target |
|---|---|
| Item 23 | 40 min elapsed |
| Item 47 | 80 min elapsed |
| Item 70 | 110 min elapsed, 10 min for flagged items |

Flag anything that takes more than 2.5 minutes, pick your best answer, and move on. Never leave an item blank.

## 2. How to read an item

1. **Read the last sentence first.** "The trade-off the firm must accept", "most directly resolves the failure", "removing unnecessary delay" each want a different kind of answer.
2. **Find the trigger.** What changed? What does the role actually need? What constraint is non-negotiable (latency SLA, FedRAMP, budget)?
3. **Predict the answer** before reading the options.
4. **Label each option** with a distractor pattern. The survivor is usually right.
5. **Check the count.** Each item states how many responses to select; pick exactly that number.

## 3. The six distractor patterns

| Pattern | Tell |
|---|---|
| **Bigger model** | "Switch to a more capable model" for a problem that is not about capability |
| **Watch, don't remove** | Logging, alerts, or confirmations where removing the capability is possible |
| **Prompt as policy** | "Add to the system prompt that..." for a rule that must always hold |
| **Lossy shortcut** | Truncate, drop, shrink, or "regardless of task fit" |
| **Wrong trigger** | A cause the event in the stem would not produce |
| **Over-engineering** | Multi-agent, fine-tuning, new infrastructure for a simple problem |

## 4. Cue words in the stem

| Cue | Points toward |
|---|---|
| "only ever need", "least privilege" | Remove tools or permissions |
| "must always", "never", "guarantee" | Deterministic enforcement (code, hooks, permissions, schema) |
| "same prompt on every request" | Prompt caching, static content first |
| "overnight", "not user-facing", "thousands of" | Message Batches API |
| "after a document refresh", "after re-indexing" | Retrieval / indexing |
| "after switching models" | Model mismatch or prompt tuned to the old model; re-run evals |
| "steps are known", "same every time" | Workflow, not agent |
| "can't reproduce", "only final answers logged" | Tracing |
| "live", "current status", "balance" | Tool call to the system of record |
| "part number", "error code", "ID" | Keyword/BM25 hybrid retrieval |
| "data warehouse", "totals by region" | Query tool |
| "across organizations", "another vendor's agent" | Agent-to-agent |
| "many clients", "Claude Desktop and Claude Code" | MCP server |
| "must run in our AWS account", "FedRAMP" | Cloud route decided by constraint first |
| "inside our cloud boundary" | Marketplace surface; accept feature lag and own the runtime |
| "timed out after it executed", "charged twice" | Idempotency key |
| "approval before every step" | Gate only the irreversible step |
| "executive", "CFO", "approve" | Cost, risk, reversal, recommendation |
| "the architect is leaving" | Runbooks, eval suite, owners |
| "every developer", "no opt-out" | Managed settings |

## 5. Logistics

- Bring a valid, unexpired government photo ID that matches your registration exactly.
- Online proctoring: clear desk, single monitor, webcam on, no phone or watch.
- Reschedule or cancel up to **1 hour** before an online (OnVUE) exam, or up to **48 hours** before a test center exam. Later changes forfeit the fee.
- Retake waits: 14 days, then 30, then 90. Maximum 4 attempts in 12 months. Each attempt costs the full fee.
- Result appears at the end. Score report shows percent correct by domain.

## 6. Three-week study plan

Time follows the blueprint weights.

| Week | Focus | Do |
|---|---|---|
| 1 | D1 Solution Design (18%), D2 Models and Context (13%), D3 Integration (21%) | Lessons 01–03, exercises 00–03, run `prompt_caching.py`. Flashcards daily |
| 2 | D4 Evaluation (17%), D5 Governance (16%) | Lessons 04–05, exercises 04–05, run `eval_harness.py`. Q1–Q32 timed |
| 3 | D6 Stakeholders (7%), D7 Enablement (8%), full review | Lessons 06–08, exercises 06–07. Q33–Q60 timed, then all 60 again. Cheatsheet the night before |

Throughout: build and operate at least one small end-to-end Claude system with retrieval or tools, an eval suite, logging, and guardrails. The exam guide recommends one in production, and nothing teaches the trade-offs faster.

## 7. Self-assessment

Rate yourself 1–3 on each statement. Anything at 1 goes to the top of your study list.

| Domain | I can... |
|---|---|
| D1 | Split work between Claude, systems, and humans; choose workflow vs. agent vs. multi-agent and state the cost; find what fails first in a design; pick a surface and runtime from the hard constraint |
| D2 | Pick a model tier by eval and cost per task; repair an underspecified system prompt; match the technique to the failure; place cache breakpoints; keep a long session on track |
| D3 | Find tools to remove and auth gaps; name the binding constraint; choose a retrieval architecture; choose API vs. MCP vs. A2A; choose progressive vs. monolithic context; find what monitoring missed; make retries safe |
| D4 | Find the metric a suite lacks; derive an eval from a business outcome; correct a biased judge; compare two configurations fairly; isolate a root cause from traces; cut cost above the quality floor; choose a migration response |
| D5 | Place a guardrail that closes the misuse path; map the injection surface; rank risks by exposure; gate only irreversible steps; map obligations to controls and evidence; trace bias to its source |
| D6 | Spot a commitment the design can't meet; fix an ADR that hides its trade-off; find what's missing in a handoff |
| D7 | Package a workflow as a plugin; put each Claude Code setting at the right scope; choose the permission mode for CI; give AI-written code a human owner |

## 8. Official resources

- Exam Guide v1.1, December 7, 2026 (PDF): https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf
- Certifications FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Pearson VUE for Anthropic: https://www.pearsonvue.com/us/en/anthropic.html
