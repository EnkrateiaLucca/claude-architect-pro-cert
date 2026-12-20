# Practice Questions: CCAR-P

Sixty original, scenario-based questions in the style of the Claude Certified Architect – Professional exam. They are written for this course and are not drawn from the live exam, whose content is confidential.

**How to use this bank**

- **Timed run:** 60 questions in 103 minutes (1 min 43 s each, the real exam's pace). Open an answer only after you commit.
- **Interactive:** open `quiz.html` in a browser for click-to-check practice with a score tracker and domain filter.
- **Some items ask for two answers** and say so. Score them all-or-nothing.
- **Review every miss.** Write down which distractor pattern caught you (Lesson 00).

| Domain | Weight | Questions |
|---|---|---|
| D1 Solution Design and Architecture | 18% | 11 (Q1–Q11) |
| D2 Claude Models, Prompting, and Context Engineering | 13% | 8 (Q12–Q19) |
| D3 Integration | 21% | 13 (Q20–Q32) |
| D4 Evaluation, Testing, and Optimization | 17% | 10 (Q33–Q42) |
| D5 Governance, Safety, and Risk Management | 16% | 9 (Q43–Q51) |
| D6 Stakeholder Communication and Lifecycle Management | 7% | 4 (Q52–Q55) |
| D7 Developer Productivity and Operational Enablement | 8% | 5 (Q56–Q60) |

**Distractor patterns** named in the explanations: *bigger model*, *watch, don't remove*, *prompt as policy*, *lossy shortcut*, *wrong trigger*, *over-engineering*.

**Readiness bands** (rough guide, not calibrated to the scaled score): 52–60 strong, 45–51 close, 36–44 keep studying your weakest domains, below 36 restart with the lessons.

---

## D1: Solution Design and Architecture

### Q1

A logistics company must process 25,000 bills of lading every night. Each document needs the same 14 fields extracted, checked against a carrier master table, and any mismatch sent to a clerk. The team proposes an autonomous agent with tools. Which architecture best fits?

- A. An autonomous agent that decides, per document, which extraction and validation steps to run and when to stop.
- B. A workflow: extraction with structured output, deterministic validation against the master table, mismatches routed to the clerk queue, run through the Message Batches API.
- C. A multi-agent system with one specialized subagent per field and an orchestrator that merges the 14 results.
- D. One call to the most capable model with the night's documents concatenated into a single long-context request.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** The steps are known in advance and identical for every document, so a workflow with predefined code paths fits. Deterministic validation belongs in code, and the Batch API suits non-urgent volume at 50% of the cost.

- **A fails:** Over-engineering. An agent adds latency, tokens, and unpredictability to a fixed sequence.
- **C fails:** Over-engineering. Fourteen subagents multiply tokens and coordination for a single extraction step.
- **D fails:** Lossy shortcut. 25,000 documents will not fit one context, and attention degrades long before the limit.

*Objective:* Architectural Pattern Selection

</details>

### Q2

A research orchestrator spawns six subagents, one per market segment. The user told the orchestrator early on to exclude companies under $10M revenue and to report in a fixed table format. Subagent reports ignore both instructions. What is the most likely cause and fix?

- A. The subagents run on a smaller model. Upgrade every subagent to the orchestrator's model.
- B. The subagents hit their output limit. Raise max_tokens for each subagent call.
- C. Subagents do not inherit the orchestrator's conversation. Pass the exclusion rule and the output format explicitly in each subagent's task.
- D. Add a seventh subagent that filters out small companies and reformats the other reports afterward.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Each subagent starts with only the context it is given. Constraints the user stated to the orchestrator must be written into every delegated task.

- **A fails:** Bigger model. No model can follow an instruction it never received.
- **B fails:** Wrong trigger. Truncation would cut reports short; it would not drop specific rules.
- **D fails:** Watch, don't remove. A cleanup agent compensates for the missing context at extra cost instead of fixing it.

*Objective:* Orchestrator and Subagent Decomposition

</details>

### Q3

For which task is an orchestrator-workers multi-agent design LEAST appropriate?

- A. Refactoring a module where every change depends on shared type definitions that other changes also edit.
- B. Surveying the public documentation of 30 independent vendors against the same criteria.
- C. Due diligence across eight unrelated data rooms, each summarized against a checklist.
- D. A breadth-first literature search across many sources whose total text exceeds one context window.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Tightly coupled work where every worker needs the same evolving context loses more to coordination than it gains from parallelism. A single agent fits better.

- **B fails:** Good fit: independent, parallel, breadth-first work.
- **C fails:** Good fit: independent partitions with a shared checklist.
- **D fails:** Good fit: the information exceeds one context window and splits cleanly.

*Objective:* Orchestrator and Subagent Decomposition

</details>

### Q4

A wealth-management firm wants advisors to ask: 'What is client X's current allocation, and how does it compare with their stated risk profile?' Which division of work is best?

- A. Upload monthly statements to a long chat and let Claude compute current allocations from what it remembers.
- B. Fine-tune a model on all historical client statements so it knows each client's holdings.
- C. Load every client's portfolio into the system prompt each morning so Claude always has it.
- D. The portfolio system computes the current allocation through a tool call. Claude retrieves the risk profile and explains the comparison. The advisor owns any recommendation.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** Exact, live figures belong to the system of record. Claude owns the language-shaped comparison. Humans own the consequential recommendation.

- **A fails:** Lossy shortcut. Statements go stale, and Claude should not own arithmetic on exact figures.
- **B fails:** Over-engineering. Fine-tuning does not keep live holdings current and is the wrong tool for facts.
- **C fails:** Lossy shortcut. A daily snapshot is stale for live state and wastes context on every client.

*Objective:* Task Delegation Between Claude and Humans

</details>

### Q5

An architect reviews this design for an internal HR assistant: employees ask questions in chat, a retrieval service searches one shared index built from every HR document (including salary bands and disciplinary files), Claude answers with citations, and answers are logged for review. Requirements: 15,000 employees, and each employee may see only the documents their role permits. Which component fails the requirements first?

- A. The chat front end, which will not handle 15,000 users.
- B. The shared retrieval index, which returns chunks without checking the asker's permissions, so salary and disciplinary content can reach any employee's answer.
- C. Claude, which may cite the wrong passage when many employees ask at once.
- D. The answer log, which will grow too large for anyone to review.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** The binding requirement is access control, and the index ignores it. Permissions must be applied at retrieval, per user, before any content enters the context; once a chunk is in the prompt, no instruction can reliably keep it out of the answer.

- **A fails:** Wrong trigger. Nothing in the design suggests the front end is the bottleneck; the stated binding requirement is who may see what.
- **C fails:** Wrong trigger. Citation quality is a grounding concern, not a breach of the access-control requirement.
- **D fails:** Wrong trigger. Log volume is an operations detail, and it does not fail the stated trust condition.

*Objective:* End-to-End Architecture Evaluation

</details>

### Q6

A claims team has a $15,000 monthly model budget and a 5-business-day decision SLA that 30% of claims miss. Discovery shows handlers spend 40% of their time summarizing medical records, the main cause of the delays. Three proposals compete for the budget: a record-summary assistant for handlers ($9,000 a month), a chatbot that answers claimants' status questions ($6,000 a month), and an agent that drafts denial letters ($12,000 a month). What should the architect recommend?

- A. The denial-letter agent, because it automates the most visible step in the process.
- B. All three at reduced scale, splitting the budget evenly so every team gets something.
- C. The record-summary assistant, measured by handler time per claim and the share of claims decided within 5 days, because it attacks the cause of the missed SLA within the budget.
- D. The status chatbot, because it is the cheapest proposal and the quickest to ship.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Pick the option that moves the measurable outcome the business already tracks, under the stated ceiling. Summarization time is the cause of the missed SLA, so the summary assistant has the clearest value, and its metrics are the ones the director reports.

- **A fails:** Visibility is not the outcome. Denials are high-stakes, and drafting letters does not shorten the decision that misses the SLA.
- **B fails:** Spreading the budget leaves no proposal at the scale needed to move the SLA, and it never weighs the proposals against the outcome.
- **D fails:** Cheapest is not the criterion. Answering status questions does not make claims decided any faster.

*Objective:* Value-Based Architectural Decisions

</details>

### Q7

A single prompt reviews a 120-file pull request. Feedback on each file is shallow, and cross-file interface bugs are missed. Which decomposition is best?

- A. Per-file local analysis passes, then a separate cross-file integration pass focused on interfaces and data flow.
- B. A model with a larger context window so all 120 files and their history fit in one review call.
- C. Add 'be thorough and check cross-file issues' to the prompt and run the same review twice.
- D. Review only the 20 largest files, since most bugs concentrate in big changes.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Splitting into focused local passes plus an integration pass avoids diluting attention across 120 files and targets cross-file issues directly.

- **B fails:** Bigger model. More room does not fix attention spread across one giant prompt.
- **C fails:** Prompt emphasis does not change how attention is spent.
- **D fails:** Lossy shortcut. Small files can carry the breaking change.

*Objective:* Orchestrator and Subagent Decomposition

</details>

### Q8

Which TWO signals justify an agent instead of a workflow? **(Choose TWO.)**

- A. The steps are identical for every input.
- B. The response must arrive in under one second.
- C. The number and order of steps depend on what is discovered along the way.
- D. The environment returns ground truth at each step (tool results, test runs) the model can use to course-correct.
- E. Auditors require a fixed, documented sequence of steps.

<details><summary>Answer</summary>

**Answer: C, D**

**Why C, D wins:** Agents fit open-ended problems where the path can't be predicted and the environment provides feedback at each step.

- **A fails:** Identical steps describe a workflow.
- **B fails:** Agent loops add latency, so a tight latency budget argues against them.
- **E fails:** A fixed audited sequence is a predefined code path, which is a workflow.

*Objective:* Architectural Pattern Selection

</details>

### Q9

Campaign copy must be translated into nine languages to a detailed brand style guide with a scoring rubric. Quality matters more than speed. Which pattern fits best?

- A. Routing, sending each language to a different model tier based on how common the language is.
- B. Evaluator-optimizer, with languages processed in parallel: one call translates, another scores against the rubric and requests revisions.
- C. An autonomous agent that researches each market and decides how to translate the copy.
- D. One zero-shot call per language to the most capable model, shipped without review.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** Clear evaluation criteria plus measurable gains from iteration is the textbook case for evaluator-optimizer. Independent languages parallelize.

- **A fails:** Routing addresses varied input types, not quality refinement against a rubric.
- **C fails:** Over-engineering. The steps are known.
- **D fails:** Bigger model. It skips the rubric check that quality depends on.

*Objective:* Architectural Pattern Selection

</details>

### Q10

Contact-center agents want suggested answers during live calls, built from a product knowledge base and the caller's current order status, within 2 seconds. Which design fits?

- A. One augmented-LLM call: retrieval over the knowledge base plus an order-status tool, a fast model, a cached system prompt, and streaming.
- B. A multi-agent research system that investigates each question across all internal sources before answering.
- C. A nightly batch job that pre-generates answers to the most likely questions for every open order.
- D. Retrieval over a nightly export of order data combined with the knowledge base in one index.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Augmenting a live interaction calls for the simplest pattern: one call with retrieval and a live tool, tuned for latency.

- **B fails:** Over-engineering. Multi-agent latency and cost break a 2-second budget.
- **C fails:** Pre-generated answers can't reflect the live call or current status.
- **D fails:** Retrieval is doing a job live state should own. Order status changes during the day.

*Objective:* Architectural Pattern Selection

</details>

### Q11

An enterprise prospect requires every workload to run inside its AWS account, under its existing AWS commitment, with data-residency controls. Its team asks about the direct Claude API. What do you recommend?

- A. The direct Claude API, because new features usually arrive there first.
- B. Wait until all access routes reach full feature parity before choosing.
- C. Claude through Amazon Bedrock, because the procurement and residency constraints rule out other routes before latency or cost; flag any feature-availability differences.
- D. Let each team pick its own route so they can compare later.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Governance and procurement constraints eliminate options before any other trade-off applies.

- **A fails:** Ignores the hard constraint.
- **B fails:** Stalls the project indefinitely.
- **D fails:** Fragmented governance and duplicated security review.

*Objective:* Deployment Surface and Agent Runtime Selection

</details>

---

## D2: Claude Models, Prompting, and Context Engineering

### Q12

A triage system classifies 2 million tickets a month into 12 categories. The policy floor is 95% accuracy. On the eval set, the current large model scores 96.0%; a smaller model scores 95.6% at one-fifth the cost and three times the speed. What should the architect do?

- A. Keep the large model, since it is the most accurate option tested.
- B. Switch to the smaller model and retire the eval suite to save on evaluation costs.
- C. Switch to the smaller model and keep the eval suite as a CI gate that re-runs before any prompt or model change.
- D. Keep the large model and enable extended thinking to push accuracy higher.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** The smaller model meets every binding constraint: it clears the 95% floor at one-fifth the cost and three times the speed. The large model fails on cost for 0.4 points nobody requires. The eval suite stays as the gate that catches a later regression.

- **A fails:** Over-engineering. It pays five times the cost for 0.4 points nobody requires.
- **B fails:** Lossy shortcut. Removing the gate means the next regression ships unseen.
- **D fails:** Over-engineering. It adds cost and latency to an already compliant task.

*Objective:* Model Tier Selection

</details>

### Q13

A legal drafting assistant sends a 40,000-token firm style guide and 30 examples before each user question, several times a minute. Time to first token is 6 seconds. Which change most reduces both latency and cost without losing quality?

- A. Move the user question to the start of the prompt so Claude reads it first.
- B. Keep the style guide and examples as an identical prefix on every request and place a cache breakpoint after them.
- C. Summarize the style guide down to 2,000 tokens and keep only five examples.
- D. Route all requests through the Message Batches API to get its 50% discount.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** A stable prefix plus prompt caching lets repeated content be read from cache, cutting time to first token and input cost while keeping all context.

- **A fails:** Putting dynamic content first breaks the cacheable prefix.
- **C fails:** Lossy shortcut. The guide and examples are what make the drafts right.
- **D fails:** Batch processing is asynchronous. It would make an interactive assistant slower.

*Objective:* Cache Breakpoints and Reusable Packaging

</details>

### Q14

An invoice extractor formats dates inconsistently and confuses 'ship date' with 'invoice date' on unusual layouts. Which first change is most effective?

- A. Add 'BE EXTREMELY CAREFUL WITH DATES' in capital letters to the instructions.
- B. Raise the temperature so the model explores alternative readings of each field.
- C. Switch to the most capable model and keep the prompt unchanged.
- D. Add three to five diverse examples covering unusual layouts with correct field mapping, and enforce the output format with a JSON schema.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** Few-shot examples teach the mapping on hard layouts, and a schema fixes the format. Both target the observed failure.

- **A fails:** Emphasis is not information. The model still lacks examples of the confusing layouts.
- **B fails:** Wrong trigger. More randomness increases inconsistency.
- **C fails:** Bigger model. Try the cheap, targeted fix first and let evals decide.

*Objective:* Prompting Technique Selection

</details>

### Q15

A financial-analysis feature answers multi-step questions. Final answers are often wrong, yet when the model shows its steps the logic is usually right and the arithmetic sometimes slips. What is the best fix?

- A. Raise the effort level or ask for step-by-step reasoning before the final answer, and send calculations to a code or calculator tool.
- B. Provide few-shot examples that show only final numeric answers for similar questions.
- C. Lower max_tokens so the model answers concisely without working through steps.
- D. Ask the model to state its confidence and suppress answers below 80%.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Reasoning before answering improves multi-step logic, and exact arithmetic belongs to a deterministic tool.

- **B fails:** Answer-only examples remove the reasoning that helps.
- **C fails:** Lossy shortcut. It suppresses the reasoning the task needs.
- **D fails:** Self-reported confidence is not calibrated, so it is a weak filter.

*Objective:* Prompting Technique Selection

</details>

### Q16

A support agent handles cases that run 200+ turns with many large tool results. Late in a case it forgets constraints the customer stated early, and cost per case keeps rising. What is the best approach?

- A. Move to a model with a larger context window and keep the full transcript in every request.
- B. Delete the oldest half of the conversation whenever usage passes a threshold.
- C. Keep the case's constraints, decisions, and IDs in a memory file the agent reads back, clear stale tool results with context editing, and compact older turns into a summary.
- D. Restart the session every 20 turns with no carry-over to keep requests small.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Facts that must survive the whole case live outside the rolling history (memory), bulky tool output that is no longer needed is cleared (context editing), and old turns are summarized (compaction). Attention stays on what matters and cost stops climbing.

- **A fails:** Bigger model. A longer window still buries early facts and raises cost.
- **B fails:** Lossy shortcut. It deletes exactly the early constraints that matter.
- **D fails:** Lossy shortcut. Restarting loses the case state.

*Objective:* Reasoning Effort and Context Lifecycle

</details>

### Q17

A retailer's support assistant has this system prompt: 'You are a helpful assistant for Acme. Answer customer questions.' Output is inconsistent: some replies run 600 words, some compare competitors' products, and some give legal advice about warranty claims. Which TWO revisions fix the underspecification without over-constraining legitimate variation? **(Choose TWO.)**

- A. State the scope: Acme orders, products, and returns. For warranty legal questions, explain the published policy and offer a human agent.
- B. Add 200 approved answers and instruct the model to reply only with one of them.
- C. Specify the format: a direct answer in under 120 words, with a numbered list when the customer must take steps.
- D. Add 'BE CONCISE AND STAY ON TOPIC' in capital letters at the top.
- E. Move to a more capable model and keep the prompt as it is.

<details><summary>Answer</summary>

**Answer: A, C**

**Why A, C wins:** The prompt defines no scope, no escalation route, and no format, so behavior drifts. A concrete scope with a hand-off for legal questions and a concrete format constrain exactly the observed failures while leaving the wording of each answer free.

- **B fails:** Over-engineering. Canned answers remove the legitimate variation customers need.
- **D fails:** Still underspecified. It names no scope or length the model can apply; capitals add emphasis, not meaning.
- **E fails:** Bigger model. No model can infer a scope and format the prompt never states.

*Objective:* System Prompt Diagnosis and Revision

</details>

### Q18

Thirty teams each have procedural knowledge (brand rules, report templates, analysis scripts) that Claude should use across Claude apps and Claude Code. Loading all of it into every prompt wastes context. What is the best mechanism?

- A. Package each team's knowledge as an Agent Skill, so only its name and description load until the skill is needed.
- B. Concatenate all teams' material into one shared system prompt and cache it.
- C. Fine-tune a model per team on its templates and scripts.
- D. Ask users to paste the relevant documents into each conversation.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Skills use progressive disclosure: metadata sits in context, and instructions, scripts, and references load only when relevant. They are reusable across surfaces.

- **B fails:** Monolithic context. Caching lowers cost but every request still carries thirty teams' material.
- **C fails:** Over-engineering. Fine-tuning is costly and can't carry executable scripts or templates.
- **D fails:** Manual and inconsistent. It does not scale.

*Objective:* Cache Breakpoints and Reusable Packaging

</details>

### Q19

A policy assistant handles 30,000 calls a day. Each request carries a 3,000-token system prompt and 20,000 tokens of worked examples, both cached with a hit rate above 95%, then the top 20 retrieved chunks (about 12,000 tokens) and a 200-token question. On the eval set, answers are just as accurate when only the top 5 chunks after reranking are sent. Finance asks for lower input spend. Where is the biggest reduction without loss of quality?

- A. Remove the worked examples, because they are the largest block in every request.
- B. Rewrite the system prompt to half its length.
- C. Put the question before the retrieved chunks so the model reads less.
- D. Send only the top 5 reranked chunks instead of 20.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** Cache reads bill at about a tenth of the base input price, so the 20,000 cached tokens cost roughly what 2,000 uncached tokens do. The uncached retrieval block is the largest cost, and the eval shows three quarters of it carries nothing the task needs.

- **A fails:** Lossy shortcut. The biggest block is not the biggest cost once it is cached, and removing the examples risks quality.
- **B fails:** A small, cached block: little saving, and the shorter prompt may change behavior.
- **C fails:** Order does not change how many tokens are sent, and moving the question up breaks long-context guidance.

*Objective:* Context Composition and Token Economics

</details>

---

## D3: Integration

### Q20

An internal agent connects to seven MCP servers exposing 52 tools. It picks the wrong tool 18% of the time, and tool definitions use about 30,000 tokens per request. What is the best change?

- A. Move to a more capable model that handles large tool catalogs better.
- B. Add 'choose tools carefully and read every description' to the system prompt.
- C. Scope each agent's tools to its task (route to sub-agents with small tool sets) and load rarely used tools on demand through tool search.
- D. Log every wrong tool selection and review the logs weekly with the team.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Capability bloat hurts selection accuracy and burns context. Fewer, task-scoped tools plus on-demand discovery fix both.

- **A fails:** Bigger model. The catalog itself is the problem.
- **B fails:** Prompt emphasis does not shrink the catalog or the token cost.
- **D fails:** Watch, don't remove. It measures the problem without fixing it.

*Objective:* Least-Privilege Tool Configuration

</details>

### Q21

A CRM MCP server authenticates with one service account. The agent passes a user_email argument, taken from what the user typed in chat, to decide whose records to return. What is the core gap and fix?

- A. Authorization rests on model-supplied identity. Authenticate users through SSO, call the CRM with a per-user delegated token bound to the session, and authorize server-side.
- B. Add to the system prompt that the agent must only access records belonging to the current user.
- C. Encrypt the user_email argument in transit between the agent and the MCP server.
- D. Log every CRM call with the user_email value for a monthly access review.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Identity must come from authentication, not from text the model can be talked into changing. The downstream system enforces access per user.

- **B fails:** Prompt as policy. A prompt injection or a lie in chat bypasses it.
- **C fails:** Transport encryption is irrelevant. The value itself is untrusted.
- **D fails:** Watch, don't remove. The breach still happens.

*Objective:* Authentication and Authorization Posture

</details>

### Q22

Reviewing a remote MCP server design, which TWO findings are security gaps? **(Choose TWO.)**

- A. The server forwards whatever token the client sends straight to the downstream API (token passthrough).
- B. The server checks that each token was issued for it before using it.
- C. The server holds read-write admin credentials although it only exposes read-only tools.
- D. The server uses OAuth with PKCE to authorize users.
- E. Tool responses include only the fields each task needs.

<details><summary>Answer</summary>

**Answer: A, C**

**Why A, C wins:** Token passthrough breaks audience validation and enables confused-deputy attacks. Over-privileged credentials violate least privilege.

- **B fails:** Audience validation is a required control.
- **D fails:** OAuth with PKCE is the recommended authorization flow.
- **E fails:** Data minimization is good practice.

*Objective:* Authentication and Authorization Posture

</details>

### Q23

A customer chat has a full-response p95 latency of 9 s against a 4 s SLA. Accuracy is 94% against a 90% target. It uses a large model at high effort and sends the top 20 retrieved chunks. Which approach best resolves this?

- A. Move the chat to the Message Batches API to cut cost and free capacity.
- B. Evaluate a faster model or lower effort, and reranked top-5 chunks, on the eval set. Adopt the configuration that meets 4 s with at least 90% accuracy.
- C. Remove retrieval so the model answers from its own knowledge more quickly.
- D. Turn on streaming and report the SLA as met based on time to first token.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** There is accuracy headroom to trade for latency. Candidate configurations are compared on the eval set and the decision is justified with numbers.

- **A fails:** Batch is asynchronous. It makes chat slower.
- **C fails:** Lossy shortcut. Accuracy would collapse below target.
- **D fails:** Streaming improves perceived latency only. The SLA is on the full response.

*Objective:* Relieving the Binding Performance Constraint

</details>

### Q24

A multi-agent system in production gives occasional wrong answers that the team cannot reproduce. Logs capture only the final answer. Which monitoring strategy fits?

- A. Keep final-answer logs for two years instead of 30 days so more examples accumulate.
- B. Upgrade every agent to a more capable model to reduce the error rate.
- C. Add a feedback button and investigate only conversations users report.
- D. Distributed tracing with one request ID across orchestrator and subagents, capturing prompt versions, retrieved context, tool calls and results, tokens, and latency, with PII redacted and sampled traces scored by an LLM judge.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** Agent failures happen in intermediate steps. End-to-end traces make them reproducible and measurable at scale.

- **A fails:** More of the same logs still hide the steps that failed.
- **B fails:** Bigger model without a diagnosis.
- **C fails:** Users report a fraction of failures, and the traces still won't exist.

*Objective:* Instrumentation and Monitoring Gaps

</details>

### Q25

A company wants Claude to answer staff questions about its travel and expense policy: 60 pages, about 45,000 tokens, revised twice a year, asked a few thousand times a day. The team plans a vector database with chunking, embeddings, and a reranker. What do you recommend?

- A. Build the planned RAG pipeline, because retrieval always scales better than context.
- B. Give Claude a file-search tool and let it explore the policy with agentic search on every question.
- C. Put the whole policy in the prompt and cache it, and revisit retrieval only if the corpus grows past what fits comfortably in context.
- D. Fine-tune a model on the policy so it no longer needs the document at request time.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** A small, stable corpus fits in context. Anthropic's guidance is that a knowledge base under about 200,000 tokens can go straight into the prompt with prompt caching, which avoids chunking failures and keeps cost low at high call volume.

- **A fails:** Over-engineering. A pipeline adds chunking failure modes and upkeep for a corpus that fits in one prompt.
- **B fails:** Over-engineering. Agentic search adds turns and latency to every question about a corpus that fits in context.
- **D fails:** Fine-tuning does not reliably teach facts, cannot cite the policy, and must be redone at every revision.

*Objective:* Retrieval Architecture Selection

</details>

### Q26

Technicians search with part numbers such as 'XR-7741-B' and error codes. Embedding-only retrieval returns similar but wrong parts. Which change fits the query pattern?

- A. Add keyword (BM25) retrieval in a hybrid setup with exact-match filters on identifiers, then rerank.
- B. Switch to a larger embedding model so identifiers are encoded more precisely.
- C. Increase chunk size so each chunk covers more part numbers.
- D. Instruct the model to double-check that part numbers match before answering.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Exact identifiers are a lexical match problem. Hybrid retrieval with keyword search and filters finds them; embeddings capture meaning, not exact strings.

- **B fails:** Bigger model. Semantic similarity still blurs near-identical codes.
- **C fails:** Larger chunks dilute relevance.
- **D fails:** Prompt as policy. The model can't verify what retrieval never returned.

*Objective:* Retrieval Architecture Selection

</details>

### Q27

Managers ask questions like 'What were Q3 sales by region for product line X?' The data lives in a sales data warehouse. Which retrieval strategy fits?

- A. Embed every warehouse row in a vector database and retrieve the top-k most similar rows.
- B. Give Claude a read-only, parameterized query tool (or validated text-to-SQL) against the warehouse.
- C. Export the full warehouse into the context window on each request.
- D. Summarize the warehouse nightly into narrative documents and retrieve those with RAG.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** Structured, aggregatable data calls for a query engine. Similarity search can't sum or group rows correctly.

- **A fails:** Vector similarity can't compute aggregates.
- **C fails:** Lossy and impossible at warehouse scale.
- **D fails:** Pre-summaries go stale and can't answer arbitrary slices.

*Objective:* Retrieval Architecture Selection

</details>

### Q28

A fixed back-end pipeline calls one internal pricing service at a known step. No other client needs it. The team wants to wrap the service as an MCP server first. What do you recommend?

- A. Build the MCP server now so other teams can reuse it later.
- B. Use an agent-to-agent protocol so the pricing service can negotiate with the pipeline.
- C. Call the pricing API directly from the pipeline code.
- D. Package the pricing logic as an Agent Skill that Claude loads when needed.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** A deterministic call at a known step in code is a plain API integration. MCP pays off when many clients or models need to discover the capability.

- **A fails:** Over-engineering for a speculative future need.
- **B fails:** A2A is for independent agents, not a deterministic service call.
- **D fails:** Moves a deterministic step into model judgment for no benefit.

*Objective:* Connection Mechanism Selection

</details>

### Q29

A company wants its data platform usable from Claude Desktop, Claude Code, and three custom agents built by different teams. Which integration fits?

- A. Each team writes its own tool definitions and API wrapper inside its own app.
- B. An agent-to-agent protocol between every client and a new data-platform agent.
- C. Nightly CSV exports that each team uploads to its tool of choice.
- D. One remote MCP server with OAuth that exposes the platform's tools and resources to every MCP client.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** MCP standardizes one integration for many clients. Build it once and every MCP-capable host reuses it with consistent auth.

- **A fails:** Duplicated integrations drift and multiply security review.
- **B fails:** Over-engineering. No independent agent needs to negotiate here.
- **C fails:** Stale data and no access control.

*Objective:* Connection Mechanism Selection

</details>

### Q30

A supplier's inventory agent and a retailer's procurement agent, built by different companies on different stacks, must negotiate stock reservations. Each owns its tools, state, and policies. Which mechanism fits?

- A. An agent-to-agent protocol with a defined task contract between the two agents.
- B. Expose the supplier's inventory database to the retailer's agent through an MCP server.
- C. Merge both agents into one multi-agent system run by the retailer.
- D. Exchange emails between the companies and have Claude parse them on each side.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Independent agents across organizational boundaries need a peer protocol that keeps each side's tools and policies private.

- **B fails:** Hands another company direct data access and bypasses the supplier's own policies.
- **C fails:** Neither company will hand over its agent, data, and policies.
- **D fails:** Unstructured and unreliable for transactional commitments.

*Objective:* Connection Mechanism Selection

</details>

### Q31

An agent can call any of 400 internal API endpoints. Loading every schema costs about 150,000 tokens per request, and most tasks touch three or four endpoints. Which strategy fits?

- A. Load all 400 schemas on every request and rely on prompt caching to absorb the cost.
- B. Progressive discovery: let the agent search or list endpoints and load only the schemas a task needs.
- C. Permanently cut the catalog to the 20 most-used endpoints.
- D. Switch to the model with the largest context window so all schemas fit comfortably.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** A large catalog with sparse use per task favors progressive discovery. Context stays small and selection stays accurate.

- **A fails:** Monolithic context. Caching helps cost, but attention and selection still suffer.
- **C fails:** Lossy shortcut. Real tasks need the long tail.
- **D fails:** Bigger model. It does not fix selection across 400 tools.

*Objective:* Progressive Discovery vs. Monolithic Context Loading

</details>

### Q32

A support-triage agent runs on several hundred workers. When the API returns a 429, all the workers retry at the same moment and trigger another wave of 429s. Traces also show that some retried requests had already created a ticket, so customers receive duplicates. Which change fixes both problems?

- A. Honor retry-after, back off with jitter, and attach an idempotency key to each ticket-creation call.
- B. Retry at a fixed one-second interval, and tell the model to look for an existing ticket before creating one.
- C. Add more workers to drain the backlog faster, and merge duplicate tickets in a nightly cleanup job.
- D. Move to a more capable model that needs fewer calls per ticket, and raise the maximum retry count.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** The server's wait time plus jitter spreads the retries out, and the key lets the ticket tool recognize a repeated call and return the first ticket. Each failure gets its own control.

- **B fails:** Prompt as policy. The repeat comes from the retry code, where an instruction has no effect, and a fixed interval keeps the workers in step.
- **C fails:** Watch, don't remove. Customers still receive the duplicates, and more workers push harder on a limit already reached.
- **D fails:** Bigger model. Neither the synchronized retries nor the repeated ticket comes from the model, and more retries worsen both.

*Objective:* Production Reliability Controls

</details>

---

## D4: Evaluation, Testing, and Optimization

### Q33

An insurer plans to swap the model behind its claims-summary step. Adjusters read each summary and then decide to pay, deny, or request more documents; 6% of last year's decisions were reversed on appeal. Which evaluation should gate the model change?

- A. The new model's score on a public summarization benchmark.
- B. An adjuster satisfaction survey after one week on the new model.
- C. Replay past claims with known final outcomes, on a case mix that matches production: check that each summary carries the facts the decision depended on and makes no unsupported claims, with human review of the hard cases.
- D. The share of summaries that stay under the 300-word limit.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** The summary exists to support an adjuster's decision, so the criterion comes from that outcome: does the summary faithfully carry the deciding facts, on cases like production? Automated checks plus human review of hard cases cover what each misses alone.

- **A fails:** A public benchmark measures someone else's task and distribution, not this decision.
- **B fails:** Subjective, and measured after the change ships, so it cannot gate the change.
- **D fails:** It checks a format constraint, not whether the summary supports the decision.

*Objective:* Deriving Evaluations from Business Processes

</details>

### Q34

A pairwise LLM judge compares two prompt versions, always showing the current version first. It prefers the current version in 71% of 400 cases. Human reviewers of the same cases split evenly, and the two versions write answers of similar length. What is the best correction?

- A. Use a more capable model as the judge, keep the display order, and rerun the same 400 cases.
- B. Tell the judge to ignore the order in which answers appear, then accept its new verdicts.
- C. Grow the comparison from 400 to 4,000 cases so that any preference in the judge averages out.
- D. Judge each pair in both orders, count only consistent wins, and re-check against human labels.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** The judge favors whichever answer it sees first, which is position bias. Scoring both orders cancels the effect, and the human labels show whether the corrected judge can be trusted.

- **A fails:** Bigger model. The current version still gets the favored position in every case.
- **B fails:** Prompt as policy. An instruction may soften the bias, and nobody checks whether it did.
- **C fails:** Wrong trigger. The error is systematic, not noise, so more cases repeat it with more confidence.

*Objective:* LLM-as-Judge Design and Bias

</details>

### Q35

A new prompt variant scores 2.1 points higher on an LLM-judge metric across 60 conversations. Cost and latency are unchanged. The PM wants a global rollout today. What is best?

- A. Treat the result as inconclusive: run each conversation several times per variant to measure run-to-run variance, size the test to separate a 2-point effect from that variance, watch guardrail metrics, then decide.
- B. Roll out now; any measured improvement is worth shipping.
- C. Roll back; a 2-point difference is always noise for LLM outputs.
- D. Change three more prompt elements in the next test to find a bigger effect faster.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** One run of 60 conversations cannot tell a real 2-point effect from run-to-run variance. Repeated trials per case measure that variance, the sample is sized against it, and guardrails catch side effects. Don't overclaim either way.

- **B fails:** Overclaims a result that may be noise.
- **C fails:** Overclaims in the other direction. The effect may be real.
- **D fails:** Several simultaneous changes make the result unattributable.

*Objective:* Experimental Design for Configuration Comparison

</details>

### Q36

After moving to a newer model version, a JSON extraction pipeline still returns valid JSON, but string fields now include extra commentary. Prompts and retrieval are unchanged. What is the most likely cause and first fix?

- A. The retrieval index went stale. Rebuild it and re-embed the corpus.
- B. Temperature is too low. Raise it to restore the old behavior.
- C. The context window shrank. Trim the input documents.
- D. The prompt was tuned to the old model's behavior. Re-run evals and re-tune the output instructions and examples for the new model.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** The only change is the model. Newer models follow instructions differently, so re-evaluate and adapt the prompt and output constraints.

- **A fails:** Wrong trigger. Retrieval didn't change.
- **B fails:** Wrong trigger. Temperature doesn't add commentary.
- **C fails:** Wrong trigger. Context windows don't shrink.

*Objective:* Model Version Migration

</details>

### Q37

A policy Q&A bot sometimes invents clauses when the knowledge base lacks an answer. For those questions, retrieval returns only low-relevance chunks. What combination works best?

- A. Move to a more capable model that knows more policy language.
- B. Permit 'I don't know' when sources lack the answer, require citations to retrieved passages, and reject answers with claims the retrieved text doesn't support.
- C. Set temperature to 0 and ship.
- D. Add few-shot examples of confident, complete answers so the model stops hedging.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** Grounding plus an explicit way out plus a support check targets fabrication when retrieval comes up empty.

- **A fails:** Bigger model. It invents more fluent clauses.
- **C fails:** Deterministic sampling still fabricates, just consistently.
- **D fails:** Teaches confidence, which worsens fabrication.

*Objective:* Root-Cause Isolation from Logs and Traces

</details>

### Q38

After switching to a smaller model for cost, overall accuracy drops 2 points. All of the drop comes from multi-clause legal questions, 8% of traffic. Other categories are unchanged. What is best?

- A. Revert all traffic to the large model.
- B. Keep the small model for everything and accept the 2-point loss.
- C. Route the multi-clause category to the larger model and keep the small model for the rest, verified on the eval set.
- D. Add 'think harder on legal questions' to the prompt for all traffic.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** This is a model mismatch on one category. Routing keeps most of the savings and restores accuracy where it matters.

- **A fails:** Gives up the savings on the 92% that works.
- **B fails:** Accepts a known, fixable failure.
- **D fails:** Unmeasured prompt tweak instead of a targeted, testable fix.

*Objective:* Root-Cause Isolation from Logs and Traces

</details>

### Q39

Every night, 50,000 product descriptions are generated with the same 6,000-token instructions. Nothing is user-facing until morning. What is the best cost optimization?

- A. Submit the jobs through the Message Batches API and cache the shared instructions.
- B. Use the real-time API with streaming so each description returns faster.
- C. Use the most capable model at high effort to avoid regeneration.
- D. Cut the instructions to 1,000 tokens to reduce input cost.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Non-urgent volume suits the Batch API's 50% discount, and caching cuts the repeated instruction cost further.

- **B fails:** Streaming helps perceived latency, which nobody needs overnight.
- **C fails:** Raises cost with no stated quality problem.
- **D fails:** Lossy shortcut. The instructions drive quality.

*Objective:* Cost and Latency Optimization

</details>

### Q40

A benefits assistant passed its release gates: 94% accuracy on 300 curated questions and p95 latency under 4 s. In its first week, reviewers find many answers that cite plan documents which do not support what the answer says. Which addition to the evaluation suite would have caught this before release?

- A. A higher accuracy gate, 98% on the same 300 questions, met by moving to a more capable model.
- B. A groundedness metric that checks claims against their cited passages, on production-like questions.
- C. A weekly report on how often users open the cited documents, with an alert when the rate drops.
- D. A format check that every answer carries a citation, backed by a system-prompt rule requiring one.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** The suite measured accuracy and latency but never whether the sources support the answer. Groundedness is the missing dimension, and the test cases must resemble what users really ask.

- **A fails:** Bigger model. It raises the bar on a dimension that already passed and still never checks the sources.
- **C fails:** Watch, don't remove. It reports on live users after release, and opening a document says nothing about support.
- **D fails:** Prompt as policy. The failing answers already carry citations. Presence is not support.

*Objective:* Evaluation Coverage Gaps

</details>

### Q41

Input costs doubled week over week with flat traffic. Usage logs show cache_read_input_tokens fell to near zero right after a deploy that added the current timestamp at the start of the system prompt. What is the fix?

- A. Switch to a cheaper model to offset the higher input cost.
- B. Move the workload to the Message Batches API.
- C. Move the timestamp after the static content so the cached prefix is identical across requests.
- D. Raise the organization's rate limits.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Caching matches exact prefixes. A changing value at the top invalidates the cache on every request.

- **A fails:** Treats the symptom and may cost quality.
- **B fails:** Asynchronous. Changes the product, not the cause.
- **D fails:** Unrelated to cost.

*Objective:* Cost and Latency Optimization

</details>

### Q42

Anthropic announces that the model snapshot your extraction system uses retires in 60 days. On your eval suite the successor matches the current model on every field except dates, which it now writes as 'March 3' instead of the ISO format your parser requires. What is the best response?

- A. Pin the current snapshot and plan the migration after the retirement date.
- B. Re-tune the date instructions for the successor, re-run the full suite, and migrate before retirement.
- C. Defer the migration and wait for a later model that formats dates correctly.
- D. Switch to the successor now and fix the parser if date errors appear in production.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** The regression is narrow and fixable with a prompt change, and the 60-day window leaves time to re-tune and re-run the whole suite. The migration must finish before retirement, because requests to a retired model fail.

- **A fails:** A pin lasts only until the retirement date. After it, requests fail.
- **C fails:** Deferral has no end date here, and the fix is already within reach.
- **D fails:** Skips the eval gate and ships a known regression to production.

*Objective:* Model Version Migration

</details>

---

## D5: Governance, Safety, and Risk Management

### Q43

A procurement agent approves purchase orders. Policy says orders over $10,000 need a director's approval. The rule is in the system prompt, yet logs show three violations last month. What is the best fix?

- A. Restate the rule in capital letters at the top and bottom of the system prompt.
- B. Enforce the threshold in the approval tool or a pre-tool check: calls over $10,000 are blocked and routed to a director's queue.
- C. Log every approval over $10,000 for the monthly audit.
- D. Switch to a more capable model that follows instructions more reliably.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** A rule that must always hold is enforced deterministically in code, outside the model.

- **A fails:** Prompt as policy, louder.
- **C fails:** Watch, don't remove. It records violations after they happen.
- **D fails:** Bigger model. Still best effort.

*Objective:* Guardrail Placement

</details>

### Q44

A public chatbot that can create support tickets screens inputs with a moderation classifier. The classifier times out on 1% of requests. What should happen to those requests?

- A. Process them normally to protect the user experience.
- B. Retry the classifier until it responds, however long that takes.
- C. Ask the main model, in the same call, whether the input is safe and proceed if it says yes.
- D. Fail closed: respond without tool access, offer a retry or a human, and log the event.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** When a control fails, the system should fail closed for consequential capabilities and degrade gracefully for the user.

- **A fails:** Fails open. Unscreened input reaches tools.
- **B fails:** Unbounded latency. Users abandon.
- **C fails:** The screened input is grading itself, which defeats the control.

*Objective:* Guardrail Placement

</details>

### Q45

An agent reads inbound customer emails and has tools to search the CRM and send emails. What is the biggest risk class, and what is the primary mitigation?

- A. Indirect prompt injection through email content. Limit capabilities (no arbitrary recipients, no bulk exports), require approval for messages to new recipients, and treat email text as data.
- B. Hallucination. Set temperature to 0 for every call.
- C. Latency. Stream responses to users.
- D. Bias. Remove sender names before processing.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Untrusted content plus tools that can send data out is the classic injection-to-exfiltration path. Capability limits hold even when detection misses.

- **B fails:** Real but secondary, and temperature 0 doesn't prevent it.
- **C fails:** Not a safety risk.
- **D fails:** Not the dominant risk for this design.

*Objective:* Prompt Injection Surface and Controls

</details>

### Q46

A clinical-information assistant refuses 12% of legitimate clinician questions about drug dosing. What should the architect do first?

- A. Remove all safety guidance from the system prompt.
- B. Move to a different model provider.
- C. Build an eval set of legitimate clinician queries, measure the false-refusal rate, adjust the context (verified clinician audience, scope) and classifier thresholds, and re-measure harmful-output rate.
- D. Tell clinicians to rephrase questions that get refused.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Over-refusal is a failure mode to measure and tune against, while watching the safety metric on the other side.

- **A fails:** Over-correction. It trades one failure for another.
- **B fails:** Unmeasured switch.
- **D fails:** Shifts the burden to users and hides the problem.

*Objective:* Guardrail Placement

</details>

### Q47

Which human-in-the-loop routing is best for an insurance claims assistant?

- A. An adjuster reviews every claim before any action, regardless of value or confidence.
- B. Auto-approve low-value claims with high calibrated confidence. Route low-confidence, high-value, or irreversible decisions (denials) to adjusters. Sample auto-approvals for QA.
- C. Route by the confidence score Claude reports for each claim.
- D. Process all claims automatically and review those that later get complaints.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** Route review effort by confidence, reversibility, and cost of a wrong answer, using calibrated thresholds.

- **A fails:** Over-engineering. Reviewer fatigue leads to rubber-stamping.
- **C fails:** Self-reported confidence is not calibrated.
- **D fails:** Watch, don't remove. Errors reach customers first.

*Objective:* Human-in-the-Loop Checkpoints

</details>

### Q48

A US hospital wants Claude to summarize patient records containing PHI. What must be in place before any PHI is sent?

- A. A system-prompt instruction telling Claude not to store or repeat PHI.
- B. Client-side encryption of prompts, with keys held by the hospital.
- C. Removal of patient names, with all other record content sent as-is.
- D. A Business Associate Agreement covering the service and the specific features in use, plus minimum-necessary data and access controls.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** HIPAA requires a BAA with any vendor handling PHI, and coverage depends on the features used.

- **A fails:** Prompt as policy. Not a legal or technical control.
- **B fails:** The model can't process ciphertext.
- **C fails:** Names are one of many identifiers. The rest is still PHI.

*Objective:* Architectural Controls for Compliance Obligations

</details>

### Q49

An EU retailer's support assistant processes customer personal data. Which TWO controls address GDPR obligations? **(Choose TWO.)**

- A. Redact personal data the task does not need before it reaches the model (data minimization).
- B. Rely on the model's privacy training to avoid retaining personal data.
- C. Process data in-region or under a valid transfer mechanism, with a data processing agreement with the vendor.
- D. Add a privacy notice to the system prompt.
- E. Keep full conversation logs indefinitely for audit purposes.

<details><summary>Answer</summary>

**Answer: A, C**

**Why A, C wins:** Minimization and lawful processing location with a DPA are architectural controls that map to GDPR obligations.

- **B fails:** Model behavior is not a compliance control.
- **D fails:** The model reading a notice doesn't inform users or limit processing.
- **E fails:** Violates storage limitation.

*Objective:* Architectural Controls for Compliance Obligations

</details>

### Q50

A resume-screening assistant removed name and gender fields, and the team says it is now fair. What is the best next step?

- A. Ship it. Protected attributes are no longer visible to the model.
- B. Add 'evaluate all candidates without bias' to the system prompt.
- C. Evaluate outcomes on a test set with demographic variation and monitor selection rates by group, since proxies remain. Keep humans making the decision and disclose AI use.
- D. Use a larger model, which shows less bias.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** Proxies such as schools, locations, and gaps carry protected information. Fairness is shown by measuring outcomes, not by deleting columns.

- **A fails:** Fairness by deletion is unproven.
- **B fails:** Prompt as policy.
- **D fails:** Bigger model. No measurement.

*Objective:* Bias Source Identification and Mitigation

</details>

### Q51

A pre-launch review of a finance agent lists four findings: a third-party Skill that nobody has reviewed and that holds write credentials to the ledger, answers longer than users want, a usage dashboard that loads slowly, and an occasional typo in summaries. How should the architect rank them?

- A. The typos first, since users see them every day. Log the Skill's ledger writes for a quarterly review.
- B. All four as equal launch blockers. Hold the release until each one is fixed and signed off.
- C. The long answers first, since they raise token cost. Tell the Skill in the prompt not to alter records.
- D. The Skill first, by impact and reach. Review it, pin it, and cut its credentials before the rest.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** Rank by exposure: how much damage a finding can do and how far it spreads. Unreviewed third-party code that can write to the ledger is a supply-chain risk; the other three are quality issues.

- **A fails:** Watch, don't remove. A quarterly log review finds a bad ledger write months after it happened.
- **B fails:** Over-engineering. A typo and a path to the ledger get the same effort, so nothing has been ranked.
- **C fails:** Prompt as policy. The Skill keeps its write credentials whatever the prompt says.

*Objective:* Risk Assessment and Ranking

</details>

---

## D6: Stakeholder Communication and Lifecycle Management

### Q52

A draft architecture decision record picks a smaller model for a claims summarizer, citing 70% lower cost and 'equivalent quality'. The compliance lead requires that any summary feeding a denial be checkable against its source documents. Which revision should the architect make?

- A. Add the vendor's public benchmark scores to support the 'equivalent quality' claim.
- B. Drop the compliance requirement from the record, since another team owns compliance.
- C. State the compliance constraint and how the design meets it (citations to source passages, human review before any denial), replace 'equivalent quality' with the measured eval difference, and record the residual risk and its owner.
- D. Replace 'equivalent quality' with 'the model will not make errors on denials'.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** An ADR records the trade-off and what it leaves open. This draft ignores a stakeholder constraint and overstates certainty, so the revision addresses the constraint, quantifies quality from the eval set, and names the residual risk and who owns it.

- **A fails:** Public benchmarks say nothing certain about this workload, and the compliance constraint is still unaddressed.
- **B fails:** Removing a stakeholder's constraint hides the very trade-off the record exists to capture.
- **D fails:** Overstates certainty about model behavior; no evaluation can support a zero-error claim.

*Objective:* Architecture Decision Records

</details>

### Q53

A draft SLA for an AI contract-drafting tool lists four commitments. The design uses one Claude model with retrieval over the firm's clause library. Which commitment can the architecture not meet, so it must be renegotiated?

- A. p95 latency of 8 seconds or less for a first draft.
- B. Every draft is legally accurate and needs no lawyer review.
- C. Fallback to the human drafting queue when the service is degraded.
- D. At least 90% of drafts accepted with minor edits, measured by monthly sampled review.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** A probabilistic system cannot guarantee zero errors. Replace the commitment with a measured acceptance threshold plus lawyer review before a draft is used, which is the form commitment D already takes.

- **A fails:** Measurable and achievable with model choice and streaming.
- **C fails:** A standard degradation path the design can provide.
- **D fails:** A measured threshold with sampling is the supportable form of a quality commitment.

*Objective:* Unsupportable Commitments in Requirements and SLAs

</details>

### Q54

The architect leaves the project in three weeks. Which TWO items must the handoff include so the system survives their absence? **(Choose TWO.)**

- A. Runbooks that map known failure symptoms to first actions and owners.
- B. The architect's personal API keys so services keep running.
- C. A slide deck summarizing the original vision.
- D. The eval suite with thresholds and instructions to run it before any prompt or model change.
- E. A recorded verbal walkthrough instead of written documentation.

<details><summary>Answer</summary>

**Answer: A, D**

**Why A, D wins:** The team must diagnose issues and ship changes safely without the architect. Runbooks and the eval gate make that possible.

- **B fails:** Security failure. Credentials belong to service identities, not people.
- **C fails:** Vision without operational detail.
- **E fails:** Not searchable or maintainable.

*Objective:* Operational Handoff Completeness

</details>

### Q55

An operations team takes over a Claude-based invoice system next week. The handoff package contains architecture diagrams, the eval suite with thresholds, and runbooks for common failures. Which missing item would block the team once the system is in operation?

- A. The slides from the original vendor selection.
- B. Notes from the design workshops.
- C. The list of alternative models the architect considered.
- D. The pinned model snapshot and its announced deprecation date, who owns the API keys and rate-limit tier, and the steps to migrate.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** The receiving team must keep the system running and change it safely. Without the model's lifecycle dates, the owner of credentials and limits, and a migration path, the first deprecation notice or key rotation stops them.

- **A fails:** History, not something the team needs to run or change the system.
- **B fails:** History, not something the team needs to run or change the system.
- **C fails:** Useful context for the next migration, but not a dependency the system needs to operate.

*Objective:* Operational Handoff Completeness

</details>

---

## D7: Developer Productivity and Operational Enablement

### Q56

Security requires that no developer can run Claude Code in bypass-permissions mode or connect unapproved MCP servers. Where should this be configured?

- A. In each repository's CLAUDE.md file.
- B. In managed (enterprise) settings deployed to every machine.
- C. In each developer's ~/.claude/settings.json.
- D. In the team wiki's onboarding checklist.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** Managed settings take precedence and can't be overridden by users or projects.

- **A fails:** Guidance, not enforcement.
- **C fails:** Developers can change their own files.
- **D fails:** Documentation is not enforcement.

*Objective:* Agent SDK and Claude Code Configuration

</details>

### Q57

New hires' Claude Code sessions ignore the repo's testing conventions, while veterans' sessions follow them. Veterans keep the conventions in ~/.claude/CLAUDE.md. What is the fix?

- A. Ask each new hire to copy a veteran's personal CLAUDE.md file.
- B. Move new hires to a more capable model.
- C. Add the conventions to each developer's local settings file.
- D. Move the conventions into the project CLAUDE.md committed to the repository.

<details><summary>Answer</summary>

**Answer: D**

**Why D wins:** Team conventions belong at the shared project scope so every session in the repo gets them.

- **A fails:** Manual and drifts over time.
- **B fails:** Bigger model. It can't follow conventions it never sees.
- **C fails:** Personal scope again.

*Objective:* Agent SDK and Claude Code Configuration

</details>

### Q58

A team wants Claude to review every pull request automatically, with structured output that a bot posts as comments. What is the best setup?

- A. Run Claude Code in headless mode in CI (for example through the GitHub Action) with JSON output and a scoped tool allowlist. Humans still approve merges.
- B. Ask developers to paste each diff into a chat session and copy the review back.
- C. Let the session that wrote the code review and merge its own pull request.
- D. Run an interactive Claude Code session on a shared server that the team takes turns using.

<details><summary>Answer</summary>

**Answer: A**

**Why A wins:** Headless mode is built for CI. Structured output feeds the bot, and human approval keeps review discipline.

- **B fails:** Manual and inconsistent.
- **C fails:** The author shares its own blind spots. Use an independent reviewer.
- **D fails:** Not automated.

*Objective:* Agent SDK and Claude Code Configuration

</details>

### Q59

One team's Claude Code setup works well: a release skill, a hook that blocks edits to migration files, and an MCP connection to the issue tracker. Thirty other teams want it, and security requires that no team can switch the hook off. How should the setup be distributed?

- A. Ask each team to copy the .claude directory into its repositories and adapt the files as needed.
- B. Describe the workflow and the protected files in a CLAUDE.md template that all repositories include.
- C. Publish the workflow as a plugin in an internal marketplace, and enforce the hook in managed settings.
- D. Build a central service that runs the workflow for all teams and replaces their local Claude Code.

<details><summary>Answer</summary>

**Answer: C**

**Why C wins:** A plugin bundles the skill and the MCP connection into one versioned install, and managed settings apply the security rule where no team can override it.

- **A fails:** Thirty copies drift apart, and any team can delete the hook.
- **B fails:** Prompt as policy. CLAUDE.md is guidance, and it can't carry the hook or the MCP connection.
- **D fails:** Over-engineering. It builds and operates a platform to share a few configuration files.

*Objective:* Packaging and Distributing Claude Code Workflows

</details>

### Q60

A team merges about 40 AI-written pull requests a week. After an outage, nobody can explain why a merged change rewrote the retry logic. The author says Claude wrote it, and the approver says the tests passed. Which control addresses the cause?

- A. A second Claude session reviews each pull request and approves it when it finds no problems.
- B. A named human owner for every merge, who reviews the change, can explain it, and approves it.
- C. A label on every AI-written pull request, with defect rates reviewed on a dashboard each quarter.
- D. A more capable model that writes a detailed rationale into the description of each pull request.

<details><summary>Answer</summary>

**Answer: B**

**Why B wins:** The gap is ownership, not code generation. One accountable person must understand and approve each change, whoever or whatever wrote it.

- **A fails:** An independent AI review can find bugs, but still no person answers for the change.
- **C fails:** Watch, don't remove. It counts unowned changes after they have shipped.
- **D fails:** Bigger model. A generated rationale doesn't mean that anyone on the team read or understood it.

*Objective:* Accountability for AI-Generated Code

</details>
