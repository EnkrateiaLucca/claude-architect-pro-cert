# Lesson 1: Solution Design and Architecture

**Exam domain:** D1 (18%, ≈ 11 scored items) · **Time in session:** Segment 1, about 15 minutes

## What the exam asks

Skills quoted from the Exam Guide v1.1, Section 5:

- **Task Delegation Between Claude and Humans.** Determining which components of a described business process should be delegated to Claude, retained by humans, or handled collaboratively, and justifying each assignment against reversibility, stakes, and accountability.
- **End-to-End Architecture Evaluation.** Evaluating whether a proposed end-to-end architecture (input, processing, output, feedback) satisfies stated scalability, maintainability, and access-control requirements, and identifying the component that fails first under a specified load or trust condition.
- **Architectural Pattern Selection.** Selecting among workflow, agentic, augmented-LLM, and Skills-based architectural patterns for a use case with stated reuse, governance, and risk-profile constraints, and justifying the delegation boundary the selected pattern establishes.
- **Orchestrator and Subagent Decomposition.** Evaluating a proposed orchestrator/subagent decomposition for a multi-step workload against stated observability and error-recovery requirements, and identifying where task boundaries, control flow, or result synthesis will fail.
- **Value-Based Architectural Decisions.** Selecting the architectural option that maximizes measurable business outcome under a stated cost or SLA ceiling, weighing competing feature proposals against stated business value pillars such as efficiency, transformation, productivity, solution cost, and performance SLAs.
- **Deployment Surface and Agent Runtime Selection.** Selecting a deployment surface (Anthropic API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry) and an agent runtime (Messages API loop, self-hosted Agent SDK or headless Claude Code, Claude Managed Agents) under data residency, compliance, model-availability, and operational-ownership constraints, and justifying the trade-offs the selection imposes on latency, feature availability, hosting, session state, sandboxing, and data custody.

The official prep course says four decisions come before you build, **in this order**. Getting them out of order is "the most reliable path to an expensive pivot."

1. **Ownership:** what work does Claude own, what stays with existing systems, and what stays with a human?
2. **Shape:** augment a live interaction, automate a workflow, or deploy an agent?
3. **Reference architecture:** which named pattern are you committing to?
4. **Entry point:** where does the work meet Claude (model, context strategy, surface, runtime)? Lesson 2 covers model and context.

## Key ideas

### Decision 1: split the work three ways

Use the four properties of generative AI from Anthropic's *AI Capabilities and Limitations* course as the lens. Each property tells you what Claude should **not** own.

| Property | Limitation | So this belongs to... |
|---|---|---|
| **Next-token prediction** | Fabrication concentrates in specifics: numbers, IDs, citations | **Systems** own calculations, lookups, and exact figures |
| **Knowledge** | Stale after the training cutoff, uneven on niche or private data | **Retrieval or live tools** own facts that change |
| **Working memory** | Attention is finite; buried details get missed | **Systems** own state, records, and long histories |
| **Steerability** | Long chains drift; instructions are best effort | **Code** owns control flow and hard rules |

Claude owns language-shaped judgment: reading, classifying, summarizing, drafting, reasoning over supplied context. **Humans** own accountability for consequential, irreversible, or regulated decisions.

### Decision 2: the shape of the work

| Shape | Looks like | Latency budget | Default pattern |
|---|---|---|---|
| **Augment** | Copilot inside a live call or editor; human accepts or edits | Seconds | Single augmented-LLM call, streaming |
| **Automate** | Back-office pipeline with known steps | Minutes to hours | Workflow (often batch) |
| **Agent** | Open-ended goal; steps unknown in advance; acts on tools | Minutes | Agent loop with guardrails |

### Decision 3: pick the simplest pattern that works

Anthropic's *Building effective agents* defines the ladder. Climb a rung only when evals show the simpler rung fails.

| Rung | Definition | What it costs you |
|---|---|---|
| **Augmented LLM** | One call with retrieval, tools, and memory | Least flexible |
| **Workflow** | LLM calls orchestrated through **predefined code paths** | Can't adapt to surprises |
| **Agent** | LLM **dynamically directs** its own process and tool use in a loop | Latency, tokens, compounding errors, harder to test |
| **Multi-agent** | Orchestrator delegates to subagents with separate context windows | About **15× the tokens** of a chat in Anthropic's research system |

The five workflow patterns and their exam cues:

| Pattern | Use when | Example |
|---|---|---|
| **Prompt chaining** | The task splits into fixed sequential steps; add programmatic **gates** between them | Outline → check outline → write |
| **Routing** | Inputs fall into distinct categories that need different handling | Easy questions to a small model, hard ones to a large one |
| **Parallelization** | *Sectioning:* independent subtasks run at once. *Voting:* same task several times for confidence | Guardrail screen in parallel with the answer; 3 reviewers vote on a vulnerability |
| **Orchestrator-workers** | Subtasks can't be predicted until the input is seen | Multi-file code change, multi-source search |
| **Evaluator-optimizer** | Clear criteria exist and iteration measurably improves output | Translation refinement, policy-compliant drafting |

**Agent vs. workflow:** if you can draw the flowchart in advance, it is a workflow. Agents fit when the number of steps is unpredictable and the environment gives ground truth at each step (tool results, test runs). Give every agent a stopping condition (max turns, budget) and a sandbox.

**Skills-based pattern.** A repeated procedure (a review checklist, a report format, a company workflow) is packaged once as an **Agent Skill**: instructions plus scripts and reference files that an agent loads only when the task needs them. Choose it when the stated constraint is **reuse across teams or agents** and **central governance**: the skill is written, reviewed, and versioned once, then shared. The delegation boundary: the skill fixes *how* the procedure runs; the agent decides *when* to apply it. The risk profile: a skill can run code, so a third-party skill is untrusted until reviewed. Don't pick a Skill when the task is a one-off, or when the steps are a fixed pipeline that code should run (a workflow).

### Multi-agent systems

From Anthropic's multi-agent research system write-up:

- Multi-agent beat a single agent by **90.2%** on Anthropic's internal research eval. Token usage alone explained most of the performance variance.
- Agents use about **4×** the tokens of chat. Multi-agent systems use about **15×**. The task value must pay for that.
- **Good fit:** breadth-first, parallelizable work whose information exceeds one context window (research, many independent sources).
- **Poor fit:** tightly coupled work where every agent needs the same context, such as most coding.

Orchestration rules the exam rewards:

- **Subagents do not inherit the orchestrator's context.** Pass the task, constraints, and output format explicitly.
- Give each subagent a **clear boundary** so two agents don't duplicate work.
- **Scope tools per subagent.** A summarizer needs no write tools.
- The orchestrator **synthesizes** and checks coverage. It does not just concatenate.
- Scale effort to the query: one agent for a fact lookup, many for a broad survey.
- **Observability:** trace every subagent call (task sent, tools used, result, tokens) under one request ID, so a bad final answer can be traced to the subagent that caused it.
- **Error recovery:** decide per subagent what a failure does: retry, continue without it, or stop. The synthesis must say which parts are missing instead of presenting a partial result as complete.

Where a proposed decomposition fails: **task boundaries** that overlap or leave gaps, **control flow** with no stop condition or no handling for a failed subagent, and **synthesis** that concatenates without checking coverage or conflicts.

### Decomposition techniques

| Technique | Split by | Use when |
|---|---|---|
| **Pipeline** | Stage (extract → validate → transform → write) | Steps are known and each output can be checked |
| **Map-reduce** | Data partition (per document, per file), then combine | Volume exceeds one context; items are independent |
| **Local + integration pass** | Per-file analysis, then one cross-file pass | Large reviews where one giant prompt dilutes attention |
| **Specialist** | Capability (retrieval agent, analysis agent, writer) | Different tools or prompts per step |
| **Plan-then-execute** | A planning call produces steps; execution follows | Goal is clear but the path depends on the input |

### Reference architectures

| Problem shape | Reference architecture |
|---|---|
| Q&A over a large, slow-changing document set | **RAG**: chunk → embed + BM25 → rerank → generate with citations |
| Questions about **live state** (order status, balance, inventory) | **Tool call to the system of record.** Retrieval over a stale index is the wrong owner for live data |
| High-volume extraction from documents | **Batch pipeline** with structured outputs and schema validation |
| Customer-facing support with actions | **Tool-using agent** with least-privilege tools and human approval for irreversible actions |
| Code changes across a repo | **Coding agent** (Claude Code / Agent SDK) |
| Broad research across many sources | **Orchestrator-workers** multi-agent |

### Decision 4: deployment surface and agent runtime

Constraints (procurement, residency, FedRAMP) rule routes out **before** latency and cost are compared.

| Route | Fit | Watch |
|---|---|---|
| **Claude API** (Anthropic) | Full, newest feature set; `inference_geo: "us"` for US-only processing | Procurement may require a cloud route |
| **Claude Platform on AWS** | AWS billing with Anthropic operating inference | Check feature and ZDR terms |
| **Amazon Bedrock** | AWS-resident workloads, AWS commit, GovCloud (FedRAMP High) | Several features missing or delayed (e.g., Files API, Skills, MCP connector, Batches endpoint) |
| **Google Vertex AI** ("Claude Models on Google Cloud" in the docs) | GCP-resident workloads (FedRAMP High authorized) | Feature gaps similar to Bedrock; own deprecation dates |
| **Microsoft Foundry** | Azure customers | Some features need "Hosted on Anthropic" |

The **runtime** is who runs the agent loop. The surface you choose limits it.

| Runtime | Who runs the loop and keeps session state | Where |
|---|---|---|
| **Messages API loop** | You | Every surface |
| **Agent SDK or headless Claude Code** | You, with Claude Code's loop, tools, and permissions built in | A process you operate |
| **Claude Managed Agents** (beta) | Hosted for you; tools can run in a sandbox you host | Claude API, Claude Platform on AWS, Amazon Bedrock, Claude Models on Google Cloud (Anthropic managed). Not Microsoft Foundry |

- **The hard constraint decides first.** Residency or compliance outranks a hosting preference or early access to features.
- **Name the trade-off you accept:** feature lag, or owning the loop and its session state.
- **Zero data retention is about how long data is kept, not where it is processed.** It does not satisfy a residency obligation.

**Official Sample 1 and today's platform.** The sample's answer assumes that a marketplace surface means you own the runtime. The table above shows that Managed Agents now runs on some cloud routes too (on Amazon Bedrock in beta since December 1, 2026). For the exam, reason from the guide's rationale: a cloud marketplace surface means feature lag and owning the runtime, and an answer that claims no trade-off is wrong. For a real project, check current availability.

### End-to-end: close the loop

Every design names four stages: **input** (sources, validation, screening) → **processing** (pattern, model, context) → **output** (format, validation, delivery) → **feedback loop** (user corrections, escalations, and eval failures flow back into the eval set and the next prompt version). A design with no feedback loop cannot improve and cannot detect drift.

**Which component fails first?** Walk the stated load or trust condition through the four stages and find the first one without headroom. Under **load**: a rate limit or token quota, a single synchronous call in a hot path, a context window that fills as history grows, a shared index that one writer locks. Under a **trust** condition (a new user group, untrusted input): the first component that acts on that input with more access than the user has, such as a retrieval index with no per-user filter, or a tool with write access.

### Business value pillars

Name the pillar and its metric before you design.

| Pillar | Metric example |
|---|---|
| **Efficiency** | Handle time per ticket, documents processed per hour |
| **Productivity** | Output per employee, cycle time |
| **Transformation** | New capability (24/7 multilingual support) |
| **Cost** | Cost per task vs. the human baseline |
| **Performance SLAs** | p95 latency, availability, accuracy floor |

## Exam traps

- **Agent by default.** If the steps are known, an agent adds cost and risk. Choose a workflow.
- **Multi-agent for coupled work.** Shared-context tasks lose more to coordination than they gain from parallelism.
- **Assuming subagents share memory.** They start with only what you pass them.
- **RAG for live data.** An index refreshed nightly cannot answer "where is my order right now."
- **No feedback loop.** The *End-to-End Architecture Evaluation* skill covers input, processing, output, and feedback. A design that stops at output is incomplete.

## Exercise

`exercises/01-pattern-selection.md`: five business problems. For each, split ownership, name the shape, pick the pattern, and say what it costs.

## Check yourself

1. Monthly invoice extraction: same five steps every time, 40,000 invoices. Pattern?
2. A team proposes four subagents for a refactor where every change depends on shared types. Your concern?
3. A support bot answers "where is my package?" from a nightly index. What is wrong?

<details>
<summary>Answers</summary>

1. A workflow (prompt chain with validation gates) run through the Message Batches API. Known steps and no urgency rule out an agent.
2. The work is tightly coupled. Subagents with separate contexts will conflict. Use a single agent, or decompose by independent modules first.
3. Retrieval is doing a job that live state should own. Call the shipping system's API as a tool.

</details>

## Official resources

- Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- How we built our multi-agent research system: https://www.anthropic.com/engineering/multi-agent-research-system
- Claude in Amazon Bedrock: https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock
- Claude in Microsoft Foundry: https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry
- Claude Managed Agents: https://platform.claude.com/docs/en/managed-agents/overview
- Agent SDK: https://code.claude.com/docs/en/agent-sdk/overview
- AI Capabilities and Limitations (four properties): https://academy.claude.com/courses/ai-capabilities-and-limitations
- Official prep course 1, Claude Platform & Solution Design: https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional
