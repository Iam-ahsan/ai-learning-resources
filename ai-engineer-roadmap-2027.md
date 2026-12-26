# AI Engineer Roadmap 2027

**Eight layers • 96 learning topics • eight portfolio builds**

A free practical learning path from [@usgradsolutions](https://www.instagram.com/usgradsolutions/). This is one suggested progression for people who want to build reliable AI applications; it is not the only way to learn or a checklist used by any employer. You do not need all eight layers before starting a project.

## Start here

Start with an ordinary application, then add model outputs, retrieval, tool use, evaluation, design constraints, security and deployment. For each layer, build the small project, define measurable success and show the result in your portfolio. You can use local models, deterministic fixtures or mocked APIs for early exercises. The guide and linked documentation are free to read; provider API calls, GPUs or hosted deployments may cost money. Never put real personal data, customer records or secrets in a public portfolio.

### 1. Backend basics

**Why:** A deployable AI application needs the same dependable request handling, data storage and error recovery as other software.

**12 topics:** HTTP and REST, API design, authentication (OAuth and JWT), Postgres, indexes, caching, queues, background jobs, webhooks, retries and timeouts, Docker, logging.

**Build:** A notes API with login and an asynchronous summarization job. Start with a mock summarizer and synthetic notes; make the queue persist job state.

**Done when:** An unauthorized user cannot read another user's notes; a slow job doesn't block requests; retrying a failed job doesn't duplicate its output. Include automated tests and a brief architecture diagram.

**Learn:** [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/).

### 2. How language models work

**Why:** Understand the inputs, limits and costs of a model before making a model-dependent application.

**12 topics:** Tokens, context windows, temperature, embeddings, prompting, system prompts, structured output, function calling, streaming, rate limits, model choice, cost per token.

**Build:** A chat application that returns a typed JSON response. Define a schema; validate output and handle refusal, truncation, network errors and incorrect business values. Instrument token counts and cost estimates using dated provider prices or a clearly labeled mock.

**Done when:** Valid responses match your schema; invalid, incomplete and refused responses are handled safely; you can explain the token usage and estimated cost for a test request. No unbounded retries.

**Learn:** [Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs).

### 3. Retrieval-augmented generation (RAG)

**Why:** Retrieve relevant evidence before answering questions about documents, and verify citations rather than assuming retrieval eliminates mistakes.

**12 topics:** Chunking, embedding models, vector search, hybrid search, reranking, metadata filters, citations, freshness, query rewriting, context packing, grounding checks, retrieval evaluations.

**Build:** A Q&A application over synthetic or public-domain PDFs with page/section references. Include questions with no answer in the documents and an explicit abstention path.

**Done when:** You have at least 20 labelled questions, can report retrieval accuracy (e.g., recall@k) and supporting-citation accuracy, and the system abstains when the evidence is missing or contradictory. Do not claim factual correctness solely from a citation match.

**Learn:** [Retrieval guide](https://developers.openai.com/api/docs/guides/retrieval).

### 4. Agents and tools

**Why:** Tool-using agents can take actions, so they need clear permissions, action boundaries, observability and stopping conditions.

**12 topics:** Tool calling, planning loops, memory, MCP servers, handoffs, stop conditions, error recovery, human approval, sandboxing, state, tracing, cost caps.

**Build:** A bug-ticket agent using a local mock tracker. Given a synthetic report, search prior issues, draft a ticket and request approval before creating it. Use an idempotency key for the write.

**Done when:** Tests show no ticket is created without human approval, retries don't create duplicates, timeouts stop safely, and every tool call is traced without exposing secrets.

**Learn:** [Claude tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) · [Model Context Protocol introduction](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro).

### 5. Evaluation and testing

**Why:** An application isn't reliable just because a demonstration worked. Measure outcomes and important intermediate actions.

**12 topics:** Golden sets, LLM-as-judge, rubrics, regression tests, A/B tests, human review, error analysis, latency metrics, cost metrics, safety evaluations, online monitoring, evaluation dashboards.

**Build:** 50 labelled test cases that gate release of an earlier project. Include clean cases, difficult cases, missing evidence, tool errors and unauthorized action requests. Combine deterministic tests and human-reviewed subjective rubrics; check judge agreement on a subset.

**Done when:** A deliberately broken prompt or tool implementation fails the gate; you can report pass rate, critical safety failures and examples of regressions. Release requires no critical failures and a threshold you define before testing.

**Learn:** [Evaluate agent workflows](https://developers.openai.com/api/docs/guides/agent-evals) · [AI Agent Evaluation Checklist](agent-evaluation-checklist.md).

### 6. System design

**Why:** Quality, cost, latency, traffic, reliability and isolation are system-level tradeoffs, not just model choices.

**12 topics:** Model routing, fallbacks, answer caching, batching, async jobs, context budgets, load balancing, multi-tenancy, rate limiting, observability, cost per request, latency budgets.

**Build:** Route two mock or real models under a request and daily cost budget. Route easier inputs to the smaller model, handle outages with a bounded fallback, and avoid leaking responses across tenants. Compare with a baseline that sends every request to one model.

**Done when:** You can report p95 latency, estimated cost per request and evaluation pass rate before/after routing, plus failure behavior. Enforce the budget rather than assuming routing makes cost lower.

**Learn:** [Agentic AI System Design Lab](agentic-system-design-lab.md).

### 7. AI security

**Why:** External text and tools can introduce untrusted instructions and expose data. Treat security as part of design and evaluation.

**12 topics:** Prompt injection, jailbreaks, data leaks, PII redaction, guardrails, least privilege, secrets, output checks, audit logs, red teaming, access control, abuse limits.

**Build:** Test your *own* Layer 4 local mock agent with synthetic adversarial bug reports, fake secrets and unauthorized requests. Fix three weaknesses, such as separating untrusted content from instruction, restricting allowed tools and validating writes. Never test systems you don't control or use real credentials.

**Done when:** Each previously successful test now fails safely; unauthorized reads/writes are blocked, logs are redacted, and regression tests cover the fixes.

**Learn:** [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/).

### 8. Shipping and operating

**Why:** Shipping requires reproducible releases, measurement, maintenance and the ability to recover from degradation.

**12 topics:** Hosted API versus self-hosting, serving engines, quantization, GPUs, autoscaling, cold starts, canary releases, versioning, drift alerts, latency SLOs, multi-region deployment, cost dashboards.

**Build:** Simulate a canary release locally, or serve a small compatible model if suitable hardware is available. Send 10% of synthetic traffic to a new version; compare quality, latency and errors against the old version. Trigger a rollback if a predefined guardrail fails. No public deployment is needed for the portfolio exercise.

**Done when:** A deliberately bad new version is rolled back automatically and the old version remains usable. Document resource requirements, latency and cost tradeoffs.

**Learn:** [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/).

## Suggested learning order

- **Month 1:** Learn layers 1 and 2 and complete their small builds.
- **Month 2:** Add retrieval and controlled tools (layers 3 and 4).
- **Month 3:** Use your earlier build to learn evals, system design, security and shipping (layers 5–8).

Adjust to your starting point and time. Three months is a suggested practice plan, not a promise of expertise or employment. Each of the eight projects is an exercise to build yourself; this guide does not promise starter code.

## Turn a build into a portfolio project

Include a concise README with the problem, architecture diagram, setup and sample inputs, expected outputs, test results, failure cases, limits, privacy/security considerations and a short demo. Show what you measured and what changed after testing. A well-documented, evaluated project is more useful than a polished video of an untested chatbot.

## Compensation context

On Dec 26, 2026, Levels.fyi reported a **$150,000 median annual total compensation** for US AI Engineers based on 300+ reported salaries. Total compensation includes base, annualized equity and bonus; this self-reported dataset is not a representative census or entry-level salary promise. Pay varies by employer, level, location and role. [See the current US data](https://www.levels.fyi/t/software-engineer/title/ai-engineer/locations/united-states).

The companies mentioned in the Reel are examples of employers in the AI industry. US Grad Solutions is not affiliated with them. This roadmap does not disclose or guarantee their hiring criteria.

[Back to free AI learning resources](README.md)
