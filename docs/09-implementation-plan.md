# Implementation plan and verification

## Status

As of this documentation baseline, all application milestones below are **not implemented**. The repository contains implementation context only. Update this status as working features land, linking to actual modules and checks. Example API routes and commands in the docs are not runnable yet.

Build vertically through a small synthetic service before connecting internal infrastructure. Each milestone must preserve the final Phase 1 scope; local development is an implementation sequence, not a CLI-only product redesign.

## Milestone 1: domain foundation and fixtures

Create Python packaging, typed settings, canonical models, schema validation, and pure gate logic. Add a synthetic application/runbook/dashboard fixture with known compliant, noncompliant, and unknown cases. Choose supported dependency versions and record the lockfile. Suggested tools are pytest for tests, Ruff for linting, and a type checker; select concrete commands when the project exists.

Exit criteria:

- Rule verdict, execution outcome, verification, approval, and qualification cannot be confused.
- Gate precedence covers blockers plus incomplete execution, missing evidence, advisory actions, and exceptions.
- Invalid references, profile cycles, unsupported schema versions, and expired/mismatched exceptions are rejected or surfaced explicitly.
- No real organization standard is invented; fixtures use `EXAMPLE-` identifiers.

## Milestone 2: input resolution and deterministic assessment

Implement local/pinned Git input adapters, manifest generation, safe source readers, discovery, metadata/profile resolution, policy evaluator interfaces, contract validation, and evidence checking. Start with fixture-friendly deterministic validators and add OPA/Conftest where needed.

Exit criteria:

- Both evaluator contexts resolve to the same immutable inputs.
- Shared-library instrumentation is discoverable; lack of a literal `/metrics` route does not automatically fail a service.
- An invalid rule pack cannot silently produce a qualified report.
- Static absence, runtime unknowns, and check-execution errors remain distinct.
- Path traversal, symlink escape, injected instruction text, and unauthorized repository protocols are covered.

## Milestone 3: first complete SRE HTML report

Implement templates, graph rendering, dependency inventory, failure-mode data, health summary, finding filters, and provenance using synthetic assessment data. Render HTML deterministically before adding live model calls.

Exit criteria:

- All eight sections are present, including explicit unknowns.
- The file works offline and is readable with JavaScript disabled.
- Keyboard navigation, narrow layout, search/filtering, expansion, component selection, and print output receive browser checks.
- Script-like source snippets, unsafe URLs, and hostile labels render inertly.
- Counts, graph references, finding anchors, qualification, and source/revision identity match the assessment.

## Milestone 4: bounded health-agent evaluation

Implement the Claude Agent SDK adapter, registry, relevant-domain routing, scoped context tools, structured outputs, verification, and deduplication. Begin with a fake runtime for deterministic integration tests, then an explicitly configured live smoke evaluation.

Exit criteria:

- Timeouts, malformed output, budget exhaustion, tool denials, and provider errors produce recorded execution outcomes.
- Verified AI blockers require applicable standards and supporting evidence.
- Missing internal-library or runtime evidence remains unknown.
- Repeated runs against labeled fixtures expose precision, recall, evidence accuracy, cost, and variance; no unmeasured quality claims.
- Model and prompt updates can be regression-tested independently.

## Milestone 5: durable backend and stage execution

Implement FastAPI, authentication/authorization adapters, PostgreSQL migrations/repositories, object storage, Celery scheduling, idempotency, and resumable stage state. Provide local development configuration and documented setup once these are real.

Exit criteria:

- Duplicate submission/delivery does not duplicate committed work.
- Restart between stage result and scheduling the next stage recovers correctly.
- Upload/database failure does not expose partial revisions.
- A failed reviewer does not erase completed reviewer results.
- An integration test uses actual selected database/broker/storage implementations; in-memory mocks alone do not prove recovery.

## Milestone 6: terminal review and approval

Implement the prompt loop, feedback service, targeted rechecks, diff, undo, exit/resume, revision concurrency, and explicit approval. Keep the SRE interaction simple while validating changes internally.

Exit criteria:

- An editorial request does not rerun evaluation.
- A technical correction reruns only affected checks and invalidates dependent views.
- Disconnect/reconnect and lost model session recover from durable state.
- Two concurrent writers cannot overwrite each other.
- A natural-language request cannot bypass a mandatory policy failure or impersonate an approver.
- Approving a blocked assessment preserves `BLOCKED`.

## Milestone 7: Developer and Manager outputs

Implement approved-snapshot projections, optional constrained model summarization, deterministic templates, and report consistency validation. Reuse the approved SRE artifact with final approval metadata.

Exit criteria:

- No final downstream report exists before approval.
- All three reports use one revision/hash and identical qualification/blocker semantics.
- Every blocker appears in both downstream reports, with appropriate audience detail.
- Invented owners, deadlines, effort, business loss, and new findings are rejected or left unknown.
- Failure of one report job retries that job without changing approval or rerunning evaluators.

## Milestone 8: deployment and operational readiness

Add container images, Helm/configuration, isolated evaluation Jobs, least-privilege execution, credentials boundaries, telemetry, recovery/cleanup, retention, backup/restore, and operator documentation. Select CI/CD appropriate to this GitHub repository; do not copy the old GitLab example without a reason.

Exit criteria:

- No worker/Pod waits for human terminal input.
- Evaluators cannot modify source, read unrelated workspaces, or reach production credentials.
- Cancellation, worker/Pod loss, queue redelivery, and provider outage are exercised.
- State and report artifacts survive restarts and a documented restore exercise.
- Operator dashboards and alerts cover backlog, failures, missing artifacts, and runaway usage.

## Regression scenario matrix

| Scenario | Expected result |
| --- | --- |
| Mandatory deterministic failure | Blocked; approval does not change it |
| Real defect claimed with nonexistent source lines | Reject evidence; never count as a verified blocker |
| Shared wrapper provides instrumentation | Inspect wrapper; do not fail solely on missing literal endpoint |
| Required runtime sample absent | Unknown evidence and manual-review reason |
| Required reviewer crashes | Incomplete coverage; persist other results |
| Known blocker plus required reviewer timeout | Blocked primary result with incomplete coverage visible |
| Expired exception | Underlying failure remains effective |
| New source/runbook commit | New input snapshot/evaluation; old report stays immutable |
| SRE corrects Redis role | Graph, inventory, risks, and affected coverage change together |
| Refinement fails halfway | Previous committed draft remains current |
| Stale approval races with feedback | Conflict; no approval of unintended revision |
| `/undo` after a change | New draft revision; history preserved |
| Manager generator changes qualification | Validation fails; no final artifact published |
| HTML contains hostile repository text | Escaped, inert content |

Use deterministic graders for contracts, evidence references, state transitions, and report invariants; use expert-labeled cases and calibrated model/human review for semantic finding quality. Measure outcomes rather than demanding an arbitrary exact tool-call sequence. See [the evaluation reference](10-sources.md).

## First implementation prompt

> Implement Milestone 1 in this repository. Read AGENTS.md and docs/00–05 first. Add packaging, typed models, synthetic fixtures, and deterministic gate tests. Do not add Jira or invent company policies. Explain the decisions made, run the relevant checks, and update this plan with the actual status. Preserve interfaces for the later API, workers, terminal review, and reports.
