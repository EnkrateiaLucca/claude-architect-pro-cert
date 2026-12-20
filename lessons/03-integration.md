# Lesson 3: Integration

**Exam domain:** D3 (21%, ≈ 13 scored items, the largest domain) · **Time in session:** Segment 2, about 20 minutes

## What the exam asks

Skills quoted from the Exam Guide v1.1, Section 5:

- **Least-Privilege Tool Configuration.** Evaluating an agent or subagent tool configuration against least-privilege and minimal-footprint principles, and determining which tool connections to remove, scope down, or replace with a context-efficient access pattern.
- **Authentication and Authorization Posture.** Analyzing the authentication and authorization posture of an integration design to identify credential exposure and privilege escalation risks, and specifying the mitigation for each.
- **Relieving the Binding Performance Constraint.** Evaluating candidate configuration changes (retrieval depth, model tier, caching, call pattern) for a system whose dominant constraint is accuracy or latency, and selecting the change that relieves the binding constraint at least cost to the other.
- **Instrumentation and Monitoring Gaps.** Analyzing the instrumentation gap in a scaled agentic architecture where a described failure went undetected, and selecting the monitoring strategy that would have surfaced it.
- **Retrieval Architecture Selection.** Selecting among retrieval architectures (pre-built RAG pipeline, agentic search with tools, full-corpus context) based on corpus characteristics, query pattern, and latency and cost limits, and, when indexing is chosen, specifying the contextual-retrieval and fallback configuration that maximizes retrieval quality within those limits.
- **Connection Mechanism Selection.** Evaluating MCP, direct API/CLI, and agent-to-agent handoff against scenario constraints on latency, security, and statefulness, and selecting the connection mechanism the constraints favor.
- **Progressive Discovery vs. Monolithic Context Loading.** Evaluating progressive discovery against loading everything into context up front for a task with stated context demands and latency tolerance, and selecting the strategy whose context economics fit the workload.
- **Production Reliability Controls.** Analyzing the failure pattern in error traces or throughput data from a production integration, and specifying the reliability control (rate-limit handling, retry and backoff, idempotency for side-effecting tools, or fallback routing) that addresses it without introducing duplicate effects.

A sample from the retired v1.0 guide sets the tone: when a support agent can issue refunds and delete accounts but staff only read tickets and draft replies, **remove the tools**. Logging, confirmations, and bigger models are the wrong answers.

## Key ideas

### Capability bloat

Every tool costs context, adds a selection decision, and widens the attack surface.

| Symptom | Fix |
|---|---|
| Agent picks the wrong tool | Fewer, clearer tools; consolidate overlapping ones; sharpen names and descriptions |
| Tool definitions eat context | **Tool search** with `defer_loading`: load rarely used tools on demand (it also preserves the prompt cache) |
| One agent serves many roles | Route to **scoped sub-agents**, each with only its tools |
| Tools the role never uses | **Remove them** (least privilege) |

### Authentication and authorization gaps

| Gap | Why it fails | Fix |
|---|---|---|
| Shared admin service account for all users | Every user acts as admin; no per-user audit | Per-user delegated tokens (OAuth) bound to the authenticated session |
| Identity taken from model text ("user_email" argument) | Injection or a lie changes who you are | Identity from SSO/session, authorization enforced server-side |
| MCP **token passthrough** | Breaks audience validation; confused-deputy risk | Server validates tokens issued **for it**; gets its own downstream credentials |
| Over-privileged credentials behind read-only tools | A compromised tool can do more than it exposes | Credentials scoped to exactly the exposed operations |
| API key in the browser or in a prompt | Key theft; prompt leakage | Backend proxy; secrets stay server-side |
| End users pass `file_id` values | Cross-tenant access | Never accept file IDs from users; one workspace per tenant for hard isolation |
| JIT provisioning only | Users are added at first login and **never removed** | SCIM, so removal in the IdP deprovisions |

### Accuracy-latency trade-offs

Levers, roughly in order of cost to try: prompt caching (cuts time to first token), fewer and better retrieved chunks with reranking, lower effort, a faster model for easy routes, parallel tool calls, streaming (perceived latency only), and for non-urgent volume the Batch API (slower, 50% cheaper). **Justify every choice with eval numbers** against the SLA and the accuracy floor.

### Observability and reliability at scale

Log per request: request ID, model, prompt version, tokens (including cache reads and writes), latency, `stop_reason`, tool calls with arguments and results, retrieved chunk IDs. Trace across agent steps with one correlation ID (OpenTelemetry). Redact PII before logging. Sample production traffic for LLM-judge scoring.

| Watch for | Why it's easy to miss |
|---|---|
| `stop_reason: "refusal"` | Arrives as **HTTP 200**. Error-rate dashboards never see it. Instrument refusals separately and configure fallback per request |
| 429 rate limit | Honor `retry-after`; add jitter so clients don't all retry at once; ramp traffic gradually |
| 429 from a spend cap | No `retry-after`; retries keep failing. Alert, don't retry |
| 529 overloaded | Retry with backoff; fallback model or queue |
| Duplicate effects after a timeout | The action ran, but the client never saw the result, so the retry repeated it |
| Cache hit rate falling | Silent cost spike (Lesson 2) |

Reliability patterns the prep course names: **retries** with backoff (SDKs retry twice by default), **fallbacks** (another model, a cached answer, a human queue), and **circuit breakers** (stop calling a failing dependency). When a tool has side effects, attach an **idempotency key** to each call, so a retry returns the first result instead of acting twice.

Admin tooling: workspaces (per environment or tenant, with their own limits), the Usage & Cost Admin API, the Compliance API activity feed, and Claude Code's OpenTelemetry export.

### RAG pipeline design

Before building RAG: if the knowledge base is under about **200,000 tokens (~500 pages)**, put it all in the prompt with caching.

| Stage | Decision |
|---|---|
| **Chunking** | Structure-aware (by section and heading, keep tables and procedures whole) over fixed windows; some overlap |
| **Contextual retrieval** | Prepend 50–100 tokens of chunk-specific context before embedding and BM25 indexing. Anthropic measured retrieval failures down **35%** (contextual embeddings), **49%** (+ contextual BM25), **67%** (+ reranking) |
| **Indexing** | **Hybrid**: embeddings for meaning + BM25 for exact terms; metadata (source, date, region, permissions) for filters |
| **Retrieval** | Retrieve wide (top-20 beat top-5/10 in Anthropic's tests), **rerank**, pass the best to the model |
| **Generation** | Cite sources; allow "I don't know" |
| **Refresh** | Re-index on content change with the **same embedding model**; re-run retrieval evals (recall@k) after every refresh |
| **Fallback** | When the best chunks score below a relevance threshold: widen the search (more chunks, BM25-only for exact terms), try an agentic search or a live tool, and if nothing passes, answer "I don't know" or route to a human. Never let the model answer from no context as if it had found some |

A sample from the retired v1.0 guide: confident wrong answers right after a document refresh, with the model unchanged, point to the **retrieval/indexing step**.

### Retrieval matched to data shape and query pattern

| Data / query | Strategy |
|---|---|
| Unstructured docs, conceptual questions | Embeddings (hybrid) + rerank |
| IDs, part numbers, error codes, names | Keyword/BM25 + exact-match filters |
| Structured, aggregatable data ("Q3 sales by region") | Query tool (read-only SQL / API), not vectors |
| **Live state** (order status, balance, inventory) | Tool call to the system of record |
| Time- or permission-scoped content | Metadata filters (date, region, ACL) at retrieval time |
| Multi-hop questions | Agentic search: iterative queries |

### Connection protocols

| Mechanism | Choose when | Not when |
|---|---|---|
| **Direct API / CLI** | One consumer, deterministic call at a known step in code; CLIs coding agents already know | Many clients need to discover the capability |
| **MCP** (tools, resources, prompts) | One integration reused by many Claude clients (Desktop, Claude Code, custom agents); local via stdio, remote via Streamable HTTP with OAuth | A single fixed pipeline call |
| **Agent-to-agent (A2A)** | Independent agents, often across organizations, each owning tools, state, and policy, negotiating tasks | Something one agent can do with a tool |

How the three compare on the constraints the skill names:

| Constraint | Direct API / CLI | MCP | Agent-to-agent |
|---|---|---|---|
| **Latency** | Lowest: one call, no extra hop | One hop to the server; remote adds network time | Highest: the other agent runs its own model loop |
| **Security** | Your code holds the credential and the exact call | Each server is a trust boundary: scope its OAuth token, and treat its responses as untrusted input | You hand a task across a trust boundary; authenticate the peer and limit what it can ask of you |
| **Statefulness** | Stateless; your code keeps any state | Mostly stateless tool calls; a session lasts one connection | Built for stateful, long-running tasks that the other agent owns |

The API's **MCP connector** supports tool calls only, needs a public remote server, and is not covered by Zero Data Retention. Use client-side SDK helpers for local servers.

Which surface to deploy on (Claude API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry) is a D1 skill: see Lesson 1, Decision 4.

### Progressive discovery vs. monolithic context

| | Monolithic | Progressive discovery |
|---|---|---|
| What | Load all tools/knowledge up front | Load an index; fetch details on demand (tool search, Skills, retrieval, file exploration) |
| Wins when | Small, static, always-needed context (cache it) | Large catalogs with sparse use per task |
| Costs | Context bloat, selection errors, attention dilution | Extra round trips; discovery can miss |

## Exam traps

- **Watch, don't remove:** logging or confirmations instead of removing unneeded tools.
- **Prompt as policy:** "only access the current user's records" in the system prompt.
- **Vectors for everything:** live state, exact IDs, and aggregates each need a different retrieval strategy.
- **MCP for everything:** a single deterministic call is a plain API integration.
- **Final-answer logs only:** agent failures live in the intermediate steps.
- **Retrying a spend-cap 429** forever.

## Exercise

`exercises/03-integration-review.md`: review a 7-point integration design for an IT/HR assistant and fix every gap.

## Check yourself

1. Which retrieval strategy fits "what's the status of order 88123?"
2. A knowledge base is 120 pages and changes monthly. RAG or long context?
3. Name two reasons a remote MCP server should never forward the client's token to downstream APIs.

<details>
<summary>Answers</summary>

1. A tool call to the order system. It is live state, not a document.
2. Long context with prompt caching. 120 pages is well under ~200k tokens.
3. The downstream API can't verify the token was meant for it (audience), and the server becomes a confused deputy that bypasses its own controls and audit.

</details>

## Official resources

- Writing effective tools for agents: https://www.anthropic.com/engineering/writing-tools-for-agents
- Tool search tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
- Contextual Retrieval: https://www.anthropic.com/news/contextual-retrieval
- MCP security best practices: https://modelcontextprotocol.io/specification/draft/basic/security_best_practices
- MCP connector: https://platform.claude.com/docs/en/agents-and-tools/mcp-connector
- Rate limits: https://platform.claude.com/docs/en/api/rate-limits · Errors: https://platform.claude.com/docs/en/api/errors
- Refusals and fallback: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- Idempotent requests (Stripe's API as a worked example): https://docs.stripe.com/api/idempotent_requests
- Official prep course 2, Enterprise Integration & Production: https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional
