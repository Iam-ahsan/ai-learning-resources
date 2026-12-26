# Agentic AI System Design Lab

Five fictional architecture cases | US Grad Solutions | Free practice resource

## Learn systems, not question banks

These original exercises are inspired by publicly documented engineering patterns, not actual interview questions or customer architectures. Confirm the role and interview format with your recruiter, study the sources, and design with public or synthetic data.

## Answer framework

1. Clarify users, actions, data sensitivity, latency, cost, availability and success metrics.
2. Draw the minimal deterministic baseline; use an agent only where dynamic choices have measurable value.
3. Add interfaces, state, permissions and budgets. Separate reads from writes.
4. Walk a realistic request through the diagram, covering timeouts, retries, partial failure and uncertain state.
5. Evaluate outcomes and traces, compare against the baseline, test failures, monitor and plan rollback.
6. Explain alternatives and the tradeoff you chose.

## Case 1: Shipping assistant

[Public reference: AWS DIVA logistics agent](https://aws.amazon.com/blogs/machine-learning/the-diva-logistics-agent-powered-by-amazon-bedrock/).

**Practice constraints:** 50,000 requests/day; p95 <3s for tracking. Never change a delivery address or buy a shipping label without authenticated approval.

**Whiteboard:** chat/API → auth + intent router → tracking or rate/serviceability tool + policy retrieval → grounded answer. Mutations → validated proposal → human approval → idempotent write → verify carrier result. State holds order ID, execution and pending approvals, not raw secrets.

**Failure tests:** carrier timeout: mark timestamped last-known status as stale or say unavailable; never invent ETA. For an uncertain write, read current status before retrying. Test wrong order IDs, unauthorized writes, stale data and untrusted retrieved instructions. Measure verified status, tool success, unauthorized write rate, p95 and cost.

**Tradeoff:** deterministic tracking may not need an LLM; compare it with an agent for ambiguous multi-step requests.

## Case 2: Document processing — an invoice that doesn't add up

Public sources: [AWS intelligent document processing](https://aws.amazon.com/blogs/machine-learning/accelerate-intelligent-document-processing-with-generative-ai-on-aws/) and [evaluation framework](https://aws.amazon.com/blogs/machine-learning/building-a-scalable-evaluation-framework-for-intelligent-document-processing-with-amazon-bedrock-agentcore/).

**Practice constraints:** 10,000 mixed-format PDFs/day. Extract supplier, invoice number, currency, subtotal, tax and total, including evidence per field. Only validated records reach the downstream queue.

**Whiteboard:** encrypted upload → queue → classify/split → OCR or multimodal extraction → schema + arithmetic/business rules → confidence calibrated on labeled fields → human review for ambiguity → validated output with page evidence and audit log. Version schema/model/prompt, isolate tenants, use an idempotent document ID and dead-letter queue.

**Failure test A:** a fictional invoice has $97 subtotal + $8 tax = $105. Model extracts $115 total. Flag conflict for review; don't automatically pay or guess which field is wrong.

**Failure test B:** model instead extracts $107 subtotal + $8 tax = $115. Arithmetic passes, but the invoice says $97 + $8 = $105. Compare extracted fields and cited page regions with the source evidence; verify supplier, currency, duplicate and business rules. Route discrepancies to review. Arithmetic is necessary, not sufficient.

Other tests: duplicates, degraded scans, multi-page split errors, missing currency, embedded untrusted instructions. Measure field precision/recall, critical-field exact match, false acceptance, review volume, latency and cost/page.

**Tradeoff:** deterministic extraction and validation baseline versus a model or an agent only for exceptions. Self-reported confidence is not calibrated accuracy.

## Case 3: Recommendation system

[Google recommendation architecture](https://developers.google.com/machine-learning/recommendation/overview/types) and [product recommendations](https://docs.cloud.google.com/architecture/genai-product-recommendations).

**Practice constraints:** 1M learners, 100K courses, recommend 10, p95 200ms, profile updates within an hour, no inaccessible courses.

**Whiteboard:** consented events → batch/stream feature store → candidate retrieval → ranking → re-ranking for diversity, freshness and eligibility → serving/cache → aggregate feedback. Optional conversational agent collects constraints and calls the recommender; it cannot bypass eligibility or invent items.

**Failure tests:** cold start, stale availability, feature-store timeout. Use eligible popular courses, explicit preferences and safe fallback; monitor freshness. Measure Recall@K/NDCG, controlled-experiment completions/enrollments, coverage, diversity, latency and segment fairness. Avoid target leakage and feedback-loop bias.

**Tradeoff:** compare agent-collected preferences with a simple ranking baseline at matched cost/latency.

## Case 4: Coding agent

Sources: [Anthropic long-running agent harnesses](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), [effective agents](https://www.anthropic.com/research/building-effective-agents), [Google Cloud agent compute](https://cloud.google.com/blog/topics/ai-infrastructure/agent-compute-engine-deep-dive).

**Practice constraints:** one bug, limited token/time budget, scoped repository access, no direct merge.

**Whiteboard:** task/acceptance criteria → orchestrator → isolated repo sandbox → search/read and propose small patch → deterministic tests/static checks → inspect diff → save durable checkpoint/test results → draft PR for human review. Restrict secrets, writes and network; isolate concurrent branches.

**Failure tests:** agent edits the tests to hide the bug; context resets. Keep independent acceptance tests immutable, inspect allowed paths, rerun tests and resume from the checkpoint. Evaluate held-out task success, regressions, unsafe edits, attempts, time and cost.

**Tradeoff:** single-agent loop vs planner/executor/evaluator; choose extra coordination only if it improves measured outcomes.

## Case 5: Agent evaluation framework

Sources: [OpenAI agent evals](https://developers.openai.com/api/docs/guides/agent-evals), [Anthropic agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

**Practice constraints:** reproducible held-out tasks comparing prompt/model versions with approvals and tools.

**Whiteboard:** versioned synthetic tasks + expected outcomes + saved tool fixtures → isolated runner + trace → deterministic checks (tool, arguments, permissions, approval-before-write invariant, actual state and final schema) + human-calibrated rubric graders → aggregate by case type → release gate → monitor drift. Accept different valid read-only tool paths; do not enforce a brittle exact trace order. Record model/prompt/tool versions and splits. Do not conflate traces with private internal reasoning.

**Failure test:** correct text about late shipping, unauthorized address change. Text pass, action hard fail. Test duplicate writes, missing approval, untrusted tool output, ambiguity, timeout and grader disagreement. Measure task success, verified state, critical violation rate, false acceptance, coverage, p95 and cost. Report judge disagreement; a small test set is not a safety guarantee.

**Repeated trials:** pass@k is the probability that at least one of k attempts succeeds; pass^k is the probability all k succeed. Estimate on repeated independent runs using the same fixtures. Compare reliability, not just best attempts.

## Practice checklist

- 5 minutes: draw the architecture and constraints.
- 5 minutes: explain a happy-path request.
- 10 minutes: failure handling, security, state and permissions.
- 10 minutes: metrics, alternatives and tradeoffs.

Record assumptions and what you would change after the first test. For more hands-on practice, see the [AI Agent Evaluation Checklist](agent-evaluation-checklist.md).

Independent educational resource, not actual company interview questions or an employment guarantee. Public sources checked Dec 25–26, 2026 Eastern.
