# Architecture and component boundaries

## System flow

```text
SRE terminal client -> FastAPI -> persisted request + background work
                                   |
                         isolated workspace/discovery
                                   |
              application + runbook + dashboards (pinned inputs)
                                   |
                       profile/context resolution
                                   |
                   policy evaluator + health evaluator
                                   |
                     evidence verification + deduplication
                                   |
                   canonical assessment + deterministic gate
                                   |
                        SRE HTML report / draft
                                   |
                terminal feedback -> refinement -> new revision
                                   |
                        explicit /approve
                                   |
                     immutable approved snapshot
                                   |
                     Developer + Manager reports
```

## Repository boundaries

| Repository | Owns |
| --- | --- |
| `sre-gate` | Application code, agent behavior prompts, retrieval adapters, validation, orchestration, gate mechanics, persistence, reports, deployment |
| Existing `sre-runbook` | Normative standards, applicability profiles, policies, failure-mode knowledge, internal-library guidance, approved exceptions, observability contracts |
| Existing Dashboard-as-Code repository | Dashboard templates, generated definitions, operational queries, template versions |
| Evaluated application repository | Source, manifests, dependency declarations, application documentation |

The application owns schemas for the interface it supports; runbook metadata declares a compatible schema version. Avoid independent, conflicting copies of the schema. Test fixtures may contain synthetic runbook documents clearly marked as examples.

## Component contracts

| Component | Input → output |
| --- | --- |
| Submission service | Repository refs/configuration → evaluation ID and immutable request |
| Workspace manager | Authorized repository locations/refs → isolated snapshots and manifest |
| Discovery | Snapshots → components, workload types, dependencies, candidate profiles, evidence |
| Standard resolver | Validated metadata + discovery → effective profile, applicable rules, coverage requirements |
| Policy evaluator | Evaluation context → rule results, execution outcomes, evidence |
| Health evaluator | Scoped context + completed policy artifacts → structured domain reviews |
| Verification service | Candidate findings + pinned evidence → accepted, refuted, or unresolved findings |
| Assessment service | Validated results → canonical revision and gate reasons |
| Refinement service | Current revision + SRE prompt → validated targeted changes and next revision |
| Report service | Draft or approved revision → deterministic HTML and validated audience text |
| Workflow service | Persisted stage state → idempotent bounded stage execution |

`BaseEvaluator.evaluate(EvaluationContext) -> EvaluationResult` is the common conceptual interface. Keep SDK/provider response types inside adapters.

## Stack baseline

Python, FastAPI, Pydantic, Celery, PostgreSQL, S3-compatible storage/MinIO, Claude Agent SDK, OPA/Conftest where policies need it, Jinja2, Rich, and prompt_toolkit. Use vanilla JavaScript/CSS plus generated SVG for reports. Prefer a supported Python version verified against the selected dependencies; no version lock is established by this documentation.

Celery schedules application work; Python domain services enforce state transitions. Kubernetes isolates evaluation attempts and hosts the platform. Flux, if used, deploys Kubernetes configuration; it is not an agent runtime. Temporal is an alternative orchestration implementation, not an additional mandatory layer.

For Kubernetes execution, a control-plane worker may create/monitor a Job while short resumable tasks reconcile job status. Do not give the agent container control-plane Kubernetes credentials. Persist each stage's result externally; a task ID or Pod filesystem is not authoritative workflow state.

## Proposed package layout

```text
src/sre_gate/
  api/                 # request validation, auth, endpoints
  cli/                 # submit/status/review client, prompt loop
  workflows/           # transitions, scheduling, retry/recovery
  workspace/           # Git snapshots and isolated workspace lifecycle
  context/             # discovery, metadata parsing, profile resolution
  evaluators/
    policy/            # deterministic checks and OPA/Conftest adapter
    health/            # agent routing, execution, aggregation
  agents/              # SDK runtime, registry, verification, refinement
  prompts/             # reasoning/output instructions, not company policy
  assessment/          # typed contracts, revision service, validation
  quality_gate/        # deterministic decisions and exception evaluation
  reporting/           # audience projection, templates, CSS/JS/SVG
  persistence/         # database and object storage adapters
  tools/               # scoped read/search/context/evidence tools
  telemetry/           # metrics, logs, tracing
tests/
  unit/
  integration/
  fixtures/
  agent_evals/
  report_evals/
deploy/
  helm/
```

This is a proposed layout, not a directory tree that already exists. Prefer a modular application over one service/repository per agent.

## Workflow states

Baseline lifecycle: `SUBMITTED -> PREPARING -> EVALUATING -> VERIFYING -> DRAFT_READY -> IN_REVIEW -> APPROVED -> GENERATING_REPORTS -> COMPLETED`.

Feedback briefly moves `IN_REVIEW -> REFINING -> IN_REVIEW`. Errors in evaluation can still produce a draft with `INCOMPLETE` qualification and explicit missing coverage. Failure before a usable assessment exists is an execution error with a retryable stage, not a report declaring the service noncompliant. Track cancellation and terminal execution failure separately.

Human waiting is stored state. No Celery task, Kubernetes Job, database transaction, or worker thread should remain occupied waiting for terminal input. Model sessions may be reused when available, but can always be reconstructed from persisted revisions and feedback.
