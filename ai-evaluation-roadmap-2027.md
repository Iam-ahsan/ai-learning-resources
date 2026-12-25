# AI Evaluation Learning Roadmap 2027

*Your free 30-day portfolio challenge | @usgradsolutions*

For students, engineers, product managers and career switchers. Start with a spreadsheet and a mock agent (no paid API needed); if you already code, implement a small test runner as you progress. The goal is evidence-backed judgment, not a job guarantee.

## Week 1 — Measure the right thing (days 1–7)

Learn the difference between model benchmarks, application-level outcomes and evaluation of agent actions. Choose one simple workflow: a synthetic invoice-status agent that can look up records, draft an email and (with exact approval) call a mock send tool. Write down the task contract, valid outputs, tool rules and critical failure conditions. Define the release gate before any experiments (for example, ≥90% end-to-end passes out of all attempted runs, zero critical failures, no unexplained regression, and human review for ambiguity). Build 10–12 fictional cases, manually score two hypothetical system versions and record disagreements.

Read: [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices), [Agent evaluation checklist and fixtures](agent-evaluation-checklist.md).

Deliverable: one-page system contract, test-case sheet, and labeled baseline with explicit denominator.

## Week 2 — Observe and debug (days 8–14)

Create a trace for each test: observable tool calls, parameters, results and confirmation events. Practice evaluating record IDs, arguments, missing data, errors, permissions and the output. Create five failed traces deliberately; include a correct answer with an unauthorized mock send. Write a cause hypothesis and one targeted fix for each. Use a mocked tool rather than sending real messages or modifying real data.

Read: [OpenAI agent workflow evaluations](https://developers.openai.com/api/docs/guides/agent-evals), [trace evaluation overview](https://developers.openai.com/api/docs/guides/trace-grading).

Deliverable: baseline traces, a report of five failures and reproduction steps, with secrets and personal data excluded.

## Week 3 — Test changes and regressions (days 15–21)

Make one change to a prompt, decision rule or mocked tool. Keep the fixed dataset, fixture values and rules unchanged; add a separate held-out set of at least five cases. Run the comparison twice or more for variable behavior; save versions and total attempts. Score correctness, end-to-end completion, critical errors, latency and cost when measured. Explain any disagreement between deterministic checks and human judgment. A model judge may help score open-ended outputs, but compare it to human labels before trusting it.

Deliverable: before/after results with sample sizes, one regression discovered, and the fix or explicit decision to hold. Synthetic experiments do not demonstrate live production performance.

## Week 4 — Communicate a release decision (days 22–30)

Review results against the release gate defined in Week 1, and write “ship to next controlled test,” “revise,” or “hold” with the evidence that supports the choice. Include what the tests missed, rollback and monitoring. Avoid claiming that zero failures in a small test set means the system is safe. Publish a sanitized repository with a README, synthetic fixtures, reproducible manual or automated instructions, evaluation scorecard and a two-minute walkthrough. Do not include customer data, proprietary employer work or credentials.

Deliverable: an interview-ready project, including a clear baseline, tested change, critical-failure checks and honest limitations.

## Portfolio rubric

- [ ] Clear objective and non-AI or simpler baseline where possible

- [ ] Representative, synthetic evaluation fixtures with edge cases

- [ ] Both final outcome and observable intermediate behavior checked

- [ ] Reproducible test procedure and versioned results

- [ ] Human judgment on ambiguous checks, release decision and limitations

Optional next steps: build the same evaluation around a document QA or retrieval workflow, add error recovery and privacy tests, and track regressions when changing models. Explain the tradeoffs in terms of a real user's goal.

These are educational exercises and free reading links, not a certification, guarantee of employment, or production safety claim. Links checked December 25, 2026. See [AI Product Manager Roadmap](ai-product-manager-2027.md) for a complementary product-focused challenge.
