# Exercise 0: Walk the Three Official Samples

**Lesson:** 00 · **Time:** 10 minutes · **Format:** read, label, check

The three items below are the official samples from Section 7 of the CCAR-P Exam Guide v1.1 (December 7, 2026). Anthropic says they show "the style and cognitive level of the exam."

## Steps

For each sample:

1. Underline the **trigger** in the stem (the fact or constraint that decides the answer).
2. Label every option with one of the six distractor patterns from Lesson 00, or mark it as the fix: *bigger model*, *watch, don't remove*, *prompt as policy*, *lossy shortcut*, *wrong trigger*, *over-engineering*. When none of the six fits, write your own short label. The key puts its own labels in quotation marks.
3. Pick the answer, then open the key.

## Sample 1 · D1 Solution Design and Architecture

> A financial services firm is designing a Claude-based contract-analysis assistant. Its legal team requires that customer documents and all model inputs remain inside the firm's existing cloud provider boundary, where the firm already holds its data-residency attestations. The product team wants the assistant to adopt newly released Claude features as soon as they are available, and the platform team would prefer that Anthropic host and scale the agent loop so they do not have to own session state. Which option correctly identifies the constraint that decides the architecture and the trade-off the firm must accept?
>
> A. Deploy through the firm's cloud marketplace surface; the residency constraint is binding, and the firm accepts feature lag and ownership of the agent runtime and its session state.
> B. Deploy on the Anthropic API with a hosted agent runtime; the hosting preference is binding, and residency is addressed by a zero-data-retention arrangement.
> C. Deploy on the Anthropic API for feature availability and mirror customer documents into the firm's cloud provider; the feature-availability requirement is binding.
> D. Deploy through the firm's cloud marketplace surface with a hosted agent runtime; all three requirements are satisfied and no trade-off is required.

<details><summary>Key</summary>

**Trigger:** "remain inside the firm's existing cloud provider boundary."

**Answer: A.** Residency is a hard constraint, so it rules out every design that sends model inputs outside the boundary. The marketplace surface satisfies it. The price is feature lag and owning the agent loop and its session state.

- B: "wrong control." Zero data retention governs how long data is held, not where it is processed.
- C: "wrong constraint." Feature availability is a preference. Mirroring the documents still sends model inputs outside the boundary.
- D: "no trade-off claimed." The three requirements conflict, and the surface limits both the runtime and the features. An answer that costs nothing should make you suspicious.

</details>

## Sample 2 · D3 Integration

> A Claude agent files expense reimbursements by calling a payments tool. During a traffic surge the integration layer receives a burst of rate-limit errors, and the team's client wrapper retries every failed request with exponential backoff. The next morning, finance reports that several employees were reimbursed twice. Traces show that each duplicated payment corresponds to a request that timed out on the client side after the payments tool had already executed. Which change most directly resolves the failure without reintroducing it elsewhere?
>
> A. Lengthen the client timeout and reduce the maximum retry count so that fewer requests are retried during a surge.
> B. Attach an idempotency key to each payment call so that the payments tool returns the original result when a retried request repeats an action it has already completed.
> C. Route payment requests through batch processing during surges, since batch workloads are not subject to the same rate limits as real-time requests.
> D. Add a system prompt instruction directing the model to check for an existing payment before calling the payments tool again.

<details><summary>Key</summary>

**Trigger:** "timed out on the client side after the payments tool had already executed."

**Answer: B.** Every retry repeats an action that already happened. With an idempotency key, the tool recognizes the repeat and returns the first result, so retrying is safe.

- A: "treats the rate limit, not the duplicate." Fewer retries make the double payment rarer. The mechanism stays.
- C: "treats the rate limit, not the duplicate." Batch processing does not fit a synchronous payment, and a repeated request would still pay twice.
- D: *prompt as policy*. The retry happens in the client wrapper, where the model never sees the earlier result.

</details>

## Sample 3 · D5 Governance, Safety, and Risk Management

> An operations agent processes customer account-change requests through six steps: read the request, look up the account, draft an update plan, update contact details, change the billing plan (which triggers an immediate pro-rated charge), and send a confirmation email. To be safe, the team placed a human approval gate before every tool call. Approvals now accumulate, and requests wait several hours on average. Which revision keeps risk at an acceptable level while removing unnecessary delay?
>
> A. Remove all gates and rely on post-execution review of the audit log, since every action the agent takes is logged.
> B. Keep a pre-execution gate on the billing plan change only; let the remaining steps run without approval, constrain the confirmation email to the address already on file for the account, and rely on the audit log to reverse an incorrect contact-detail update.
> C. Keep the gate on the update plan only, since a human who reviews the plan can catch problems before any action is taken.
> D. Replace the gates with a confidence threshold so that the agent requests approval only when it reports low confidence in its plan.

<details><summary>Key</summary>

**Trigger:** changing the billing plan "triggers an immediate pro-rated charge." It is the only one of the six steps with a financial effect the agent cannot undo.

**Answer: B.** Reversibility and stakes decide where a gate sits. Reading and looking up change nothing, a wrong contact detail can be reversed from the audit log, and the email can only go to the address on file. Only the charge needs approval first.

- A: *watch, don't remove*. The audit log shows an irreversible charge after it has happened.
- C: "gates the plan, not the action." Every request still waits, and execution may differ from the plan the human reviewed.
- D: "self-reported confidence." The model decides when to ask. A gate on an irreversible step must be deterministic.

</details>

## Debrief

In all three samples, one fact in the stem decides the answer: a residency boundary, a payment that had already executed, a charge that cannot be undone. The right option acts on that fact with a **structural** control: a surface, a key, a gate. Sample 1 adds a second test: the right option also admits what it costs.

The wrong options treat a different problem, hand the rule to the model, check after the damage, or claim there is no trade-off. Only two of the six patterns appear here, *prompt as policy* and *watch, don't remove*. The practice bank covers all six.
