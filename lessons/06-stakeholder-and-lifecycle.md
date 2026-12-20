# Lesson 6: Stakeholder Communication and Lifecycle Management

**Exam domain:** D6 (7%, ≈ 4 scored items) · **Time in session:** Segment 4, about 12 minutes

## What the exam asks

Skills quoted from the Exam Guide v1.1, Section 5:

- **Unsupportable Commitments in Requirements and SLAs.** Identifying a commitment in discovery notes or a draft SLA that the proposed Claude architecture cannot meet, and specifying the requirement clarification or architectural change that resolves it.
- **Architecture Decision Records.** Evaluating a draft architecture decision record against a stakeholder constraint it fails to address, and selecting the revision that makes the trade-off and its residual risk explicit without overstating certainty about model behavior.
- **Operational Handoff Completeness.** Identifying the missing assumption, dependency, or runbook element in a handoff package that would block the team receiving a Claude system entering operation, and specifying the documentation that closes the gap.

The official prep course frames D6 as three meetings: **discovery** (where the real requirements are set), **approval** (where a trade-off is won or lost), and **handoff** (where the design survives your absence or quietly degrades). The exam puts a draft from one of those meetings in front of you (discovery notes, an SLA, an ADR, a handoff package) and asks what is wrong with it.

## Key ideas

### Discovery: requirements before architecture

A design must trace back to the business case, not to the architect's technical preference. Structured discovery captures:

| Ask about | Why it shapes the architecture |
|---|---|
| The decision or task, and who does it today | Sets the **baseline** you must beat and the human role that remains |
| Volume and peaks | Drives cost model, rate limits, batch vs. real time |
| Latency the user will tolerate | Live call (seconds) vs. back office (hours) decides sync vs. async and model tier |
| Cost of a wrong answer, and whether it can be undone | Decides review routing and guardrails (Lesson 5) |
| Data: where it lives, how sensitive, how fresh | Decides RAG vs. live tool lookup, residency, and redaction |
| Regulatory and procurement constraints | Can rule out entry points before any other trade-off (e.g., must run in the customer's cloud). Surface choice is in Lesson 1, Decision 4 |
| What "success" means, in a number | Becomes the eval suite and the SLA |

Write down every **assumption** you make. An undocumented assumption becomes a requirement nobody agreed to.

**Non-technical stakeholders** describe outcomes ("faster claims"), not systems. Ask for the current process, a recent example, and the metric they report upward. Do not open with model or framework choices.

### Present trade-offs a stakeholder can act on

Each option in a decision review pairs three things:

| Element | Example |
|---|---|
| **Cost** | "$0.04 per ticket, about $9k per month at current volume" |
| **Risk** | "Opus answers 3 points more accurately on our eval, but p95 latency rises from 4 s to 11 s" |
| **Reversal** | "Switching back is a config change" vs. "re-indexing 2M documents" |

Business terms beat technical terms. "Prompt caching" means nothing to a CFO. "Cuts input cost on repeated context by up to 90%" does. Present a **recommendation**, the credible alternatives, and what would make you change your mind. A review that ends without a decision usually lacked the reversal cost.

Record each decision in an **Architecture Decision Record (ADR)**: context, options considered, decision, consequences, and the trigger that would reopen it. State the residual risk, and do not overstate certainty about model behavior.

**Reviewing a draft ADR.** The exam hands you a draft and a stakeholder constraint. Look for four flaws:

| Flaw in the draft | Example | Revision |
|---|---|---|
| The constraint is missing | Legal requires EU processing; the ADR compares only cost and latency | Add the constraint to the context and show which options it rules out |
| The trade-off is implicit | "We chose Sonnet 5.5" with no rejected option | Name the alternatives and what the choice gives up |
| No residual risk | Nothing about what can still go wrong | State the remaining risk, its control, and its owner |
| Overstated certainty | "The model will never reveal account numbers" | "Measured 0 leaks in 2,000 adversarial cases; output PII filter as a backstop; re-tested on every model change" |

### Feedback loops and SLAs

LLM systems are probabilistic. Set expectations in measured terms: "92% on the golden set, reviewed weekly." Never promise "always correct."

Three commitments an architecture cannot meet, and the repair for each:

| Commitment in the draft | Why it fails | Repair |
|---|---|---|
| "100% accurate" | Outputs are probabilistic | A measured quality floor plus human review |
| "Every new feature on day one", on a marketplace surface | Features reach that surface later | Accept the lag, or change the boundary |
| "Zero retention", with batch processing | ZDR does not cover the Message Batches API | Drop batch processing |

Then define the feedback loop:

| Loop element | What to define up front |
|---|---|
| **SLA / SLO** | Latency (p50/p95), availability, quality floor on the eval suite, cost ceiling |
| **Review triggers** | Eval score drop, SLA breach, user complaint spike, model deprecation notice, new regulation |
| **Breach response** | Who is paged, the fallback (smaller model, cached answer, human queue), the deadline for a fix |
| **Iterate vs. re-architect** | Iterate when the failure is local (a prompt, a retrieval setting). Re-architect when the failure is structural (wrong pattern, data no longer fits the store, volume outgrew the design) |
| **Governance checkpoints** | Built into the same loop: compliance review at each major change |

### Documentation and handoff

A design that only the architect understands is a liability. The handoff package:

- Architecture diagram and data-flow diagram (where data goes, what is logged, what is retained)
- ADRs for the major decisions
- Prompt and config registry with versions
- The eval suite, its thresholds, and how to run it
- Runbooks: known failure modes → symptom → first action → owner
- Named owners for each component, control, and compliance obligation
- **Assumptions** the design depends on: traffic volume and peaks, data freshness, the share of cases a human reviews
- **Dependencies** with their limits and dates: the exact model ID and its retirement date, rate limits and spend caps, the surface's feature set, upstream APIs and data sources, which credentials exist and who rotates them, what ZDR or the BAA covers

**Finding the gap.** Read the package as the receiving team on their first bad day. If a step in a runbook needs something the package doesn't name (a credential, an owner, a limit, a date), that is the missing element. The fix is the specific document, not "more documentation".

The test of a good handoff: the team can ship a prompt change, run the evals, and roll back without calling the architect.

### Pilot to production

Anthropic's enterprise guidance: pick a first use case that is business-critical but low security risk, with a measurable metric; resist starting with the biggest opportunity; and agree **graduation criteria** up front (performance thresholds, operational readiness, risk infrastructure) so the pilot doesn't stall in limbo.

## Exam traps

- **Leading discovery with technology.** "Which vector database do you prefer?" is the wrong first question. Ask about the process, the metric, and the cost of errors.
- **Promising determinism.** An SLA of "100% accurate" is a wrong answer. Measured thresholds with a breach response are right.
- **Re-architecting on a local failure.** One bad prompt does not justify a new pattern. Fix locally, re-run evals.
- **Handoff = a slide deck.** Without runbooks, evals, and owners, the design degrades after you leave.
- **Ignoring the procurement constraint.** If the stem says "must stay in the customer's AWS account", the direct API is out before latency or cost matter.

## Exercise

`exercises/06-discovery-and-adr.md`: run a discovery on a vague request, then write a one-page ADR with cost, risk, and reversal for each option, and find the promise the design can't keep.

## Check yourself

1. A VP asks for "an AI that handles claims." What do you ask first?
2. Name the three elements to pair with each option in a trade-off presentation.
3. The eval score drops 6 points after the vendor announces a model deprecation and you switch to the successor. Iterate or re-architect?
4. A draft SLA promises "answers grounded in the latest policy within 5 minutes of publication". The knowledge base is re-indexed nightly. What do you do?
5. A handoff package has diagrams, ADRs, the eval suite, and runbooks. Its runbook for "model retired" says "switch to the successor". What is missing?

<details>
<summary>Answers</summary>

1. How claims are handled today, the volume, the metric the VP reports, and the cost of a wrong decision. Not the model or the stack.
2. Cost, risk, and what a reversal would take.
3. Iterate first. The failure follows a model change, so tune prompts against the eval suite on the successor. Re-architect only if the structure no longer fits.
4. Flag the commitment as unsupportable as written. Either clarify the requirement (is next-day acceptable?) or change the architecture (re-index on publish, or look up policy changes through a live tool).
5. The dependency details: the current model ID, its retirement date, the named successor, and who owns the migration and its eval run.

</details>

## Official resources

- Define success criteria: https://platform.claude.com/docs/en/test-and-evaluate/develop-tests
- Deploying AI from pilot to production: https://claude.com/blog/deploying-ai-from-pilot-to-production
- API and data retention (what ZDR covers): https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- Models overview: https://platform.claude.com/docs/en/models/overview
- Official prep course 4, Stakeholder Engagement, Lifecycle & GTM: https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional
