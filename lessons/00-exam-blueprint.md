# Lesson 0: The Exam Blueprint

**Exam domain:** all seven (how the exam is built) · **Time in session:** Segment 1, about 10 minutes

## What the exam asks

The official Exam Guide (v1.1, effective December 7, 2026, exam code **CCAR-P**) describes the credential this way:

> "The Claude Certified Architect – Professional certification validates that an individual can design, build, and deliver production-grade AI solutions using Claude in an architect role."

The guide lists seven areas of knowledge a credential holder can apply:

- Designing end-to-end enterprise Claude architectures, including reference architectures, integration patterns, and feasibility scoping under regulatory, security, and cost constraints, and leading design decisions through to deployment
- Selecting appropriate models, architectures, deployment surfaces, and API patterns for specific use cases
- Implementing prompt engineering and context strategies to guide model behavior
- Integrating Claude into production systems using APIs, orchestration tools, and data pipelines
- Applying evaluation, monitoring, and observability practices to ensure solution quality
- Incorporating security, compliance, and governance considerations into system design
- Collaborating with cross-functional stakeholders and communicating architectural decisions effectively

Exam items are written against **39 skills** across seven domains. Lessons 1 to 7 quote each domain's skills verbatim.

## Key ideas

### Logistics at a glance

| Item | Fact |
|---|---|
| Exam code | CCAR-P |
| Items | **70**: 60 scored and 10 unscored. The unscored items are not identified and do not affect your score, so answer all 70. |
| Format | Scenario-based multiple choice. Each item states how many responses to select. |
| Time | 120 minutes, about **1 min 43 s per item** |
| Passing score | Scaled **720** on a 100–1,000 scale. 720 is not 72% raw. |
| Score report | Pass/fail, scaled score, percent-correct by domain (domain scores do not decide pass/fail) |
| Fee | **$175** USD per attempt (partner-tier discounts apply at checkout) |
| Delivery | Pearson VUE, online proctored or test center |
| Prerequisites | **None.** Architect – Foundations is recommended, not required. Its scope "is assumed knowledge for this exam." |
| Typical candidate | 3+ years in systems architecture or platform engineering, 6+ months hands-on with Claude in production |
| Validity | 12 months. On-time renewal is a free, non-proctored assessment. A lapsed credential means retaking the full exam. |
| Retakes | Wait 14 days after the 1st fail, 30 after the 2nd, 90 after the 3rd. Max 4 attempts per rolling 12 months. |
| Reschedule or cancel | Online (OnVUE): up to **1 hour** before. Test center: up to **48 hours** before. Later changes forfeit the fee. |
| Rules | Closed book, NDA before you start, no notes, no second monitor |

**Eligibility.** Registration goes through the Anthropic Partner Academy and currently requires a Claude Partner Network company email.

**Registration.** On the Academy, click Register, confirm your exam profile, and select Continue to Pearson. You choose the date and pay at Pearson's checkout. Check your name before you confirm the profile: you can correct it yourself once, then it locks.

### Who the exam is written for

> "Professional candidates own, or significantly contribute to, the full lifecycle of Claude-powered systems, from initial discovery through deployment and operationalization."

That means the whole system: prompts and context, retrieval, integration, orchestration, evaluation, and governance. This course reads every item through five trade-offs: **cost, latency, performance, safety, and maintainability**. The five words are study advice, not wording from the guide.

### The seven domains and their weights

| # | Domain | Weight | Scored items | Lesson |
|---|---|---|---|---|
| D1 | Solution Design and Architecture | 18% | ≈ 11 | 01 |
| D2 | Claude Models, Prompting, and Context Engineering | 13% | ≈ 8 | 02 |
| **D3** | **Integration** | **21%** | **≈ 13** | 03 |
| D4 | Evaluation, Testing, and Optimization | 17% | ≈ 10 | 04 |
| D5 | Governance, Safety, and Risk Management | 16% | ≈ 10 | 05 |
| D6 | Stakeholder Communication and Lifecycle Management | 7% | ≈ 4 | 06 |
| D7 | Developer Productivity and Operational Enablement | 8% | ≈ 5 | 07 |

Item counts are weight × 60 scored items, rounded, so they add up to 61. The guide publishes weights only. Three facts set your study priorities:

- **D3 Integration is the largest domain.** Least privilege, auth gaps, retrieval, MCP vs. API vs. A2A, monitoring, and reliability controls.
- **D1 + D3 + D4 = 56%.** Design, integrate, and measure. That is the core of the exam.
- **D6 is the smallest domain, at 7%.** Older study notes may give it 14%, its weight in the retired v1.0 guide. Between the two versions D6 halved, and D3 and D5 grew most.

### How items are written

The three official samples share one shape:

1. A production scenario with a concrete system (a contract-analysis assistant, a reimbursement agent, an account-change agent).
2. A binding constraint or a **trigger** in the stem ("remain inside the firm's existing cloud provider boundary", "timed out on the client side after the payments tool had already executed", "a human approval gate before every tool call").
3. A question that asks for a decision and its limits: which option names "the trade-off the firm must accept", which change works "without reintroducing it elsewhere", which revision keeps risk acceptable "while removing unnecessary delay".
4. Four options. One acts on the deciding fact. Three fail in predictable ways.

The correct answer is usually **the structural fix that matches the constraint or trigger and admits what it costs.**

Scenarios also present artifacts: architecture diagrams, configuration files, logs and traces, evaluation results, and code. The guide says they "expect you to reason from them" (Section 6), so practice reading them.

### The six distractor patterns

| Pattern | What it looks like | From the official samples |
|---|---|---|
| **Bigger model** | Upgrade or swap the model for a problem that is not about capability | None. Retired v1.0 sample: "Replace the agent with a larger model that follows instructions more reliably." |
| **Watch, don't remove** | A detective or compensating control where a preventive one is available | Sample 3: "Remove all gates and rely on post-execution review of the audit log" |
| **Prompt as policy** | Enforce a hard rule with instructions to the model instead of code, permissions, or config | Sample 2: "Add a system prompt instruction directing the model to check for an existing payment before calling the payments tool again." |
| **Lossy shortcut** | Cut cost or latency by discarding something the task needs | None. Retired v1.0 sample: "Truncate the policy document to the first 1,000 tokens." |
| **Wrong trigger** | A diagnosis that the event in the stem would not cause | None. Retired v1.0 sample: "The model weights have silently changed." |
| **Over-engineering** | Multi-agent, fine-tuning, or custom infrastructure where a workflow or one call suffices | None. Course example: "Split it into five specialized agents." |

The official samples show only *watch, don't remove* and *prompt as policy*. Learn the other four anyway. *Over-engineering* appears in neither version's samples, yet it is one of the most common wrong answers in architect-level material (see `research/03-community-resources.md`).

Two more tells fall outside the six: an option that claims "no trade-off is required" (Sample 1), and a gate that relies on the model's own reported confidence (Sample 3).

### The core exam logic

Lessons 1 to 7 repeat these rules. They decide most items.

1. **Start with the simplest pattern that works.** Single call → workflow → agent → multi-agent, and only on evidence.
2. **Remove capability before you guard it.** Least privilege beats logging and confirmations.
3. **Enforce in code, not in the prompt.** Permissions, hooks, schemas, and validators hold. Instructions are best effort.
4. **Stable content first, then cache.** Order prompts static → dynamic and enable prompt caching.
5. **Diagnose from what changed.** Match the symptom to the trigger before touching the model.
6. **Measure before and after.** Every change ships with an eval, a metric, and a rollback.
7. **Let the hard constraint decide.** Residency and compliance rule options out first. Name the trade-off you accept.

## Exam traps

- **Reading "best" as "most thorough."** The most elaborate option usually over-engineers.
- **Ignoring the trigger.** "Inside our cloud boundary", "after the tool had already executed", "after a document refresh" decide the answer before you read the options.
- **Skipping D6 and D7.** 15% of the exam is commitments, decision records, handoffs, and team enablement.

## Exercise

Walk the three official samples in `exercises/00-official-samples.md`. Label each wrong option with one of the six patterns, or with your own words when none fits, before you check the key.

## Check yourself

1. How many items does CCAR-P have, and how long do you have per item?
2. Which domain carries the most weight?
3. "Add a human confirmation step before the agent deletes accounts" when support staff never need deletion. Which pattern?

<details>
<summary>Answers</summary>

1. 70 items (60 scored, 10 unscored) in 120 minutes, about 1 min 43 s each.
2. D3 Integration at 21%.
3. Watch, don't remove. The role never needs deletion, so remove the tool.

</details>

## Official resources

- Exam Guide v1.1, December 7, 2026 (PDF): https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf
- Certifications overview: https://anthropic-partners.skilljar.com/page/partner-certifications
- Certifications FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Official prep path (5 courses): https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional
- Pearson VUE for Anthropic: https://www.pearsonvue.com/us/en/anthropic.html
