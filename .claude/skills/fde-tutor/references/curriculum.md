# Curriculum

The outside reference is https://roadmap.sh/forward-deployed-engineer. It covers what
the role can touch. This file decides what this learner does about it, and how deep to
go. The grouping, priorities and checks are ours, not roadmap.sh's. Its content is
copyrighted: link to it, do not copy its text or images into this repo.

Priorities are a starting guess. The assessment overrides them.

## Go deep (target 4)

| Skill | Covers | Proof of level 4 |
| --- | --- | --- |
| 1. Discovery and scoping | Finding the real workflow, requirements, what is out of scope, riskiest part first, time to first value | A written scope from a vague brief that survives a hostile customer |
| 2. Customer communication | Laying out options with a recommendation, status for executives, handling sceptics, ROI in plain numbers | A one-page update and a role-play, both without jargon |
| 3. Python services, SQL and data modelling | API design, Postgres, schema choices, queries on data they did not design | A service in this repo, plus schema decisions they can defend |
| 4. Integration and reliable async work | Third-party and legacy systems, auth, the authoritative source for each piece of data, queues, retries, idempotency, outbox | Kill it midway and show it recovers with nothing lost or duplicated |
| 6. LLM applications and agents | Structured output, prompt and context design, tool calling, MCP, state, choosing a model | A working feature with failure handling and a human approval step |
| 7. Retrieval | Keyword, vector, hybrid, reranking, when not to use RAG | A recall@k table on labelled data |
| 8. Evals and debugging | Golden datasets, error analysis, step-level grading, traces, regression checks | A hand-tagged failure table, and one change it led to |
| 10. AI system design | Whole-system trade-offs: cost, latency, failure, scale | Two written designs defended under questioning |

## Working knowledge (target 3)

| Skill | Covers | Proof of level 3 |
| --- | --- | --- |
| 5. Data audit and pipelines | Untangling an unfamiliar schema, data quality, batch pipelines, what a warehouse is for | An audit note on a messy public dataset |
| 9. Production operations and security | Docker, one cloud, basic infrastructure as code, observability, privacy, prompt injection, life after launch | One project deployed with logs, cost per request and a short runbook |

## Verify quickly, do not teach

TypeScript, React, Node.js, HTML/CSS, Git, REST basics, everyday use of AI coding
tools. One question each at most during the assessment. If one fails, add it to the plan.

## Skip unless a real job or project needs it

Java/Scala, Go, Rust, C++, GraphQL, Spark, Airflow, Kubernetes, Terraform beyond the
basics, a second cloud, multi-agent frameworks, inference optimisation, full MLOps, and
collecting more AI coding tools.

If the learner wants one of these, ask which project needs it and what it replaces.

## Handled elsewhere

DSA. It is an elimination round, so it stays protected, but it has its own tracker.

## Suggested order

Learn topics when a project needs them, not in roadmap order.

1. **Document extraction service with evals:** skills 3, 4, 6, 7, 8.
2. **Integrate it with a messy "customer" system** (a mock legacy database or ERP), with
   an agent step behind human approval: skills 4, 5, 6, 9. Extend project 1 if possible.
3. **Run it as an engagement:** brief, scope, options, acceptance test, executive
   update, handover: skills 1, 2, 9. Use the same system again.

Skills 1, 2 and 10 are also practised in every milestone.
