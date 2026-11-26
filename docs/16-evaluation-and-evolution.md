# Evaluator quality, runtime context, and future evolution

This document preserves the original research roadmap and numerical proposals that were condensed in the first brief. It does not expand Phase 1 automatically. The [implementation plan](09-implementation-plan.md) still controls delivery order, and [product scope](01-product-scope.md) separates current requirements from deferred capabilities.

## Evaluate the evaluator

Build a labeled corpus of small service repositories with intentional defects and legitimate counterexamples. Include missing timeouts, retryable side effects without idempotency, unbounded labels, incorrect dashboard contracts, unsuitable probes, valid internal-library instrumentation, and safe request-scoped database sessions. Associate expected findings with criteria and supporting evidence, not exact narrative wording.

Evaluate deterministic policy checks, individual agents, verification stages, the gate, refinement, and reports separately, then end to end. Keep fixtures/labels unavailable to the reviewing agent except for the target source it is meant to inspect. Separate training/tuning cases from held-out regression cases. Run multiple trials where model variance matters and record provider/model/prompt/runtime versions.

## Numerical targets proposed in the source

| Measure | Original proposed starting target | Measurement clarification |
| --- | --- | --- |
| Finding precision | At least 90% | Correct actionable findings / adjudicated reported findings |
| Critical-issue recall | At least 95% | Detected labeled critical defects / labeled critical defects |
| Evidence accuracy | At least 95% | Claims with correct, supporting citations / evaluated cited claims |
| False-positive rate on negative cases | At most 5% | Clean test cases incorrectly flagged / evaluated clean cases; also report finding-level precision |
| Structured-output success | At least 99% | Valid accepted outputs / attempted outputs; report initial and post-retry rates separately |
| Review duration p95 | At most 15 minutes | Automated evaluation wall time, excluding human wait; state whether queue time is included |
| Evaluation completion | At least 99% | Runs completing required evaluation stages / submitted eligible runs |
| Cost per evaluation | Depends on repository size | Measure total model usage plus retries/verification; segment by workload/size |

These are historical hypotheses, **not achieved results, agreed production SLOs, or release guarantees**. The denominator clarifications are added implementation guidance. Set actual release thresholds from representative labeled data and operating constraints. Do not conceal excluded, timed-out, or unevaluated cases to improve a metric.

Assess the model before enabling AI-derived blocking findings in real onboarding. Use shadow/advisory operation until the SRE owner has reviewed quality and false positives. No specific automatic activation threshold was approved in the conversation.

## Feedback-to-evaluation loop

Capture corrected findings, false-positive dismissals, missed issues, missing context, and user explanations as attributed review events. Curate these into labeled regression cases with appropriate redaction and review; do not treat every dismissal as ground truth automatically. A dismissed false positive, an accepted risk, and an authorized exception mean different things.

Compare new prompts/models against the same frozen corpus and input versions. Use deterministic graders for schema, source locations, gate consistency, and report metadata. Use expert labels and calibrated model/human review for the meaning of claims. A model judging its own prose is not sufficient validation.

## Static versus runtime evidence

| Question | What static review can support | Additional runtime evidence |
| --- | --- | --- |
| Are metrics instrumented? | Declarations, startup wiring, library references | Observations under representative traffic |
| Does Prometheus collect successfully? | Intended scrape configuration | Scrape health, endpoint response, matching labels |
| Do request metrics change? | Expected instrumentation paths | Before/after samples for controlled requests |
| Are logs valid structured records? | Formatter/wrapper setup | Actual normal/error/task log samples |
| Does dashboard PromQL return useful data? | Syntax and contract compatibility | Executed query results in a known time window |
| Are readiness/shutdown semantics correct? | Probe/termination configuration and code paths | Lifecycle tests and observed responses |
| Does dependency failure remain bounded? | Timeout/retry/protection settings | Controlled outage/latency/saturation tests |

A failed runtime harness and an application failing its test are distinct outcomes. Record environment, harness version, source inputs, traffic, timestamps, and test artifacts before an agent interprets them.

## Optional read-only context adapters

The research proposed going beyond source cloning through operational context. Preserve the extension points without granting agents production mutation or requiring every integration in the first milestone.

| Context source | Useful evidence | Necessary bounds |
| --- | --- | --- |
| Prometheus | Available series, scrape status, sample/range queries | Service/environment scope, time range, query cost/result limits |
| Grafana / dashboard artifacts | Dashboard definitions, data-source mappings, template versions | Read-only access, pinned definitions and explicit live snapshot time |
| Loki | Representative structured logs and correlated failures | Service/time filters, redaction, sample limits |
| Kubernetes | Workload/probe/scaling configuration and observed status | Read-only scoped identities; no Secret values or control actions |
| Service catalog | Ownership, tier, dependency declarations, runbook links | Source identity/freshness; reconcile with source evidence |
| Incident history and SLO documents | Known failure modes, objectives, prior recovery lessons | Approved access, attribution, stale-context labels |

If an adapter is absent or cannot access the required evidence, describe the limitation. Do not invent live state from repository defaults. Missing optional context is not automatically a blocker; the effective profile determines required evidence.

## Original staged roadmap

| Source priority | Capability | Relationship to current plan |
| --- | --- | --- |
| P0 | Standard schemas, service profiles, finding schema, policy evaluator, gate | Foundation and deterministic milestones |
| P0 | Routing, isolated domain reviews, verification, deduplication | Health-agent milestone |
| P0 before AI enforcement | Golden dataset, prompt/model regression, feedback and telemetry | Quality work across milestones |
| P1 | Controlled runtime verification, traffic, observability and failure tests | Separate harness/adapter capability |
| P2 | Continuous readiness, drift, incremental review, remediation follow-up | Deferred beyond initial onboarding |

## Continuous compliance is a future mode

Initial qualification reviews the complete relevant service snapshot before handover. Continuous compliance revisits the service after code/configuration/standard changes or on a configured schedule. A service that passed once may later remove metrics, change dashboard labels, or add an unbounded dependency call.

If added later, compare previous approved findings with new input snapshots: new, still present, resolved, or no longer applicable. Revalidate evidence and rule applicability; never reuse an old qualification just because an agent session resumed. Changed standards can require new review even when application code did not change. Runtime evidence needs freshness rules.

Potential later outputs include service-health views, architecture reviews, incident-readiness reviews, and a broader SRE governance platform using the same runbook and runtime. Backstage/Soundcheck integration, Jira adapters, automated task publication, and recurring execution require separate implementation scope. This documentation task does not schedule any jobs or connect those services.

## Cost and latency discipline

Preserve the source's optimization priorities: route relevant agents, load context on demand, reuse refinement sessions when useful, cache only compatible inputs, selectively re-evaluate, and avoid re-reviewing unchanged trusted templates. Track tokens, tool calls, cost, retries, and useful findings by domain.

Use measured outcomes to decide model/effort changes. Keep stable instructions separate from run-specific context where the provider supports caching, but do not sacrifice isolation or essential evidence for cache hits. Cancel abandoned work and distinguish an overloaded provider from an exhausted review budget. Every optimization must retain coverage and quality; fewer findings alone is not proof of improvement. See [additional research notes](10-sources.md).
