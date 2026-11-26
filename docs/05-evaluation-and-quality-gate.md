# Evaluation, verification, and qualification

## Deterministic outer workflow

1. Resolve/pin all inputs and validate runbook metadata.
2. Discover workloads and dependencies; resolve effective standards and mandatory coverage.
3. Run fast deterministic checks. Independent agent work may overlap, but dependent reviewers consume persisted policy results.
4. Route only relevant domain reviewers with bounded concurrency and scoped context.
5. Validate output schemas, evidence references, and rule applicability.
6. Verify significant findings, seek counterevidence where needed, and deduplicate without losing provenance.
7. Consolidate a canonical assessment and calculate qualification in Python.
8. Render the draft SRE report and release execution resources while waiting for review.

Policy checks should cover mechanically testable requirements such as configuration presence, schema compatibility, required fields, and observability contracts. Use OPA/Conftest when appropriate, but do not delegate straightforward parsing or all checks to an LLM.

## Health reviewers

| Domain | Review responsibilities |
| --- | --- |
| Metrics | Workload signals, instrumentation/wrappers, types/units, bounded labels, histograms, missing runtime evidence |
| Logging | Structured records, correlation, exception context, sensitive data, levels, operational usefulness |
| Dashboard | Contract compatibility, query semantics, variables, troubleshooting coverage |
| Alerting | Actionability, routing, service objectives, noisy/missing signals |
| Reliability | Timeouts, retries/backoff, idempotency, dependency failure handling, shutdown |
| Application/data | Concurrency, blocking I/O, pool/session lifecycle, transactions, migrations |
| Infrastructure | Resources, probes, scaling, disruptions, deployment/rollback configuration |
| Dependencies | External services, storage, messaging roles, cascading failures, ownership/recovery |

These are logical responsibilities, not a requirement to start eight agents for every service. A profile may combine domains or select specialized workers. Keep coverage explicit when skipping a reviewer or reusing a validated template.

## Agent runtime contract

Each registry entry specifies domain, versioned prompt, model ID, supported output schema, scoped tools, max turns, wall-clock timeout, retry limit, and budget. The runtime captures structured output, execution outcome, usage, and provenance. SDK errors or missing/malformed output do not become empty successful findings.

Prefer isolated domain context and targeted read/search tools. Load trusted instructions explicitly. The official [Python SDK](https://github.com/anthropics/claude-agent-sdk-python) documents interactive sessions and custom tools; notably, `allowed_tools` preauthorizes tools rather than defining complete tool availability. Enforce permitted operations through runtime configuration/hooks and OS/container boundaries, with regression tests for denied actions.

Session reuse can reduce repeated context work during refinement. The persisted assessment remains authoritative. Rebuild a session from that revision, input manifest, and feedback history after loss or compaction.

Dynamic workflows are optional. The [official cookbook](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows) demonstrates parallel verification and skepticism, but SRE Gate's required stages, budgets, and gate rules remain application-controlled. Do not introduce generated orchestration scripts just to reproduce a simple fixed workflow.

## Verification and deduplication

Use parallel review followed by selective challenge rather than unlimited discussion. For a blocking candidate, check the exact standard, actual source location, effective configuration, approved wrappers, and plausible counterexamples. Require independent evidence review before an AI finding can block.

Keep verification bounded. Unresolved disputes become `INSUFFICIENT_EVIDENCE`, with the missing evidence identified; agent agreement alone does not prove correctness. Deterministic results already have an execution proof but still require valid inputs and rule mapping.

Deduplicate using rule, component, cause, and evidence location, not title similarity alone. Merge repeated reports of the same issue while preserving contributors/evidence. Distinct affected components may require separate remediation even under one standard.

## Gate decision contract

The following precedence is a **proposed deterministic baseline** that resolves overlapping conditions from the conversation. Keep all reason flags even when only one primary qualification is displayed.

| Priority | Condition | Primary qualification |
| --- | --- | --- |
| 1 | At least one valid, unwaived failure of an applicable enforced rule, including a verified AI violation | `BLOCKED` |
| 2 | A required stage/reviewer/check failed to execute, produced invalid output, or required configuration could not be resolved | `INCOMPLETE` |
| 3 | Execution completed but required evidence is missing, applicability is unresolved, or a potentially significant finding remains disputed | `MANUAL_REVIEW` |
| 4 | No blocker or required uncertainty remains; valid exceptions or outstanding advisory actions have explicit disposition/plans | `CONDITIONAL_PASS` |
| 5 | Required checks/reviews completed, enforced requirements satisfied, and no unresolved action requiring conditional acceptance | `QUALIFIED` |

Known blockers remain visible even if another reviewer failed; the report must also show incomplete coverage. Severity prioritizes work; it does not silently deactivate a low-severity rule configured as blocking. The actual organization's enforced rules come from the runbook, not this table.

Unplanned outstanding advisory actions require human disposition before conditional acceptance under this baseline. A non-applicable rule requires a recorded applicability reason. A refuted candidate cannot block. A verified advisory finding cannot block solely because a model calls it important.

Only an authorized valid exception can waive enforcement. A free-text request to remove a deterministic failure must cause a recheck or explicit exception handling; do not rewrite the original policy result. A factual SRE correction can dismiss an AI false positive with an auditable reason, while remaining runtime unknowns stay visible.

## Review approval versus qualification

`/approve` means “this assessment accurately records our reviewed conclusions.” A blocked report can be approved and distributed so developers know what to fix. The Manager report must still say `BLOCKED`. No model, report renderer, or approval command is permitted to change gate qualification merely to complete the workflow.

## Caching and selective re-evaluation

Cache only with a key covering application/runbook/dashboard commits, effective profile, policies/contracts, engine/prompt/model versions, and relevant configuration. Runtime evidence also requires environment and freshness information. Feedback invalidates the affected findings and dependent views/checks. Recompute the gate from the complete merged revision; never compute it from only the most recently rerun domain.

If source or runbook commits change, create a new evaluation/input snapshot rather than silently changing the evidence behind an existing approved revision.
