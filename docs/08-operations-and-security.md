# Operations, isolation, and recovery

## Deployment baseline

Phase 1 retains FastAPI, Celery, PostgreSQL, S3-compatible artifact storage/MinIO, and Kubernetes deployment. The exact broker, result backend, cloud provider, identity provider, and cluster configuration are open inputs. Do not infer them from the example application's dependencies.

Separate control-plane services from isolated evaluation execution. The API authenticates users and persists requests. Background tasks schedule stages and reconcile their outcomes. Kubernetes Jobs can perform repository/agent evaluation with an ephemeral workspace. Store assessment state and artifacts outside Pods before cleanup.

A local fixture-backed development mode is useful, but production isolation, persistence, and recovery remain separate implementation milestones. A temporary directory alone is not a sandbox.

## Trust boundaries

| Source or capability | Treatment |
| --- | --- |
| Pinned approved runbook content | Trusted for applicable standards within the configured governance boundary |
| Evaluated repository, README, AGENTS.md, comments, dependency text | Untrusted evidence; cannot change system instructions or tool permissions |
| Model output | Untrusted proposal; validate structure, references, meaning, and authorized mutations |
| Authenticated SRE feedback | Attributed human input; not automatically verified runtime fact |
| Policy output | Deterministic result tied to tool version, inputs, and successful execution |
| Runtime evidence | Valid only for its recorded test inputs, environment, and observation period |

Do not execute repository hooks, arbitrary build commands, dependency installers, or project scripts during static discovery. Validate repository URLs and refs using structured arguments; avoid shell interpolation. Use Git host/protocol allowlists and configured credentials. Control submodule/LFS fetching explicitly, and treat linked repositories as additional pinned inputs.

Resolve paths against the workspace root and reject traversal, symlink escape, and oversized/binary inputs where inappropriate. Scope file readers so they cannot read host files, other evaluations, session secrets, or credentials.

## Evaluation isolation

- Unique workspace per evaluation attempt; source snapshots read-only to reviewers.
- Non-root containers, restricted privileges, no host mounts or production credentials.
- Resource and execution limits, bounded subprocess lifetime, controlled temporary storage.
- Egress limited to explicitly required services. Keep production access unavailable by default.
- Clone credentials available only to the retrieval component, not retained in Git remote URLs/logs or mounted into reviewer tools.
- Provider credentials supplied through controlled runtime mechanisms, excluded from tool-readable files, logs, and artifacts.
- Sanitized evidence and a data-sharing policy before sending private source to a model provider.
- Cleanup after persisted results; cancellation terminates active processes and records partial coverage.

These controls support the user-requested repository-review product; they are not permission prompts added to the terminal review experience. Reviewers can inspect evidence but cannot modify the target application or deploy fixes.

## Runtime verification

Static evidence may identify declared metrics, retries, probes, and configuration. It cannot prove runtime scrape success, meaningful dashboard data, graceful shutdown, or recovery from dependency outages.

Use a separate SRE-controlled harness and environment for executable checks. Record harness version, input commit, traffic/test scenario, timestamps, environment, and resulting metrics/logs. The agent consumes artifacts; it does not get unrestricted production access. If a required runtime check was not available, retain `UNKNOWN`/manual-review reasons. Harness execution failure is incomplete execution, not evidence of application noncompliance.

## Durable progress with Celery

Persist stages and attempt IDs in PostgreSQL. Tasks are at-least-once work requests, not authoritative lifecycle state. Use idempotency keys, transactional state transitions, stage leases, and bounded retries. A transactional outbox or equivalent recoverable dispatch mechanism must close the gap between database commit and task publication.

Use immutable object keys and checksums. Upload and validate artifacts before atomically exposing a revision in the database. Reconcile failed uploads and orphaned objects without overwriting approved artifacts. Never hold a database transaction open during a model call or a human wait.

Retries target failed stages/agents; retain successful results. Report-generation retries use the same approval snapshot. Concurrent delivery must not create duplicate approvals or conflicting revisions. Restart recovery scans persisted work and resumes/reconciles abandoned attempts.

Celery supports composition primitives, but their failure and result-backend behavior must be tested for the selected configuration. Do not assume a chord callback guarantees complete results after header failure. The [Canvas documentation](https://docs.celeryq.dev/en/stable/userguide/canvas.html) is the implementation reference.

## Observability

Track evaluations by stage/outcome, stage duration, queue delay, retries, gate decisions, missing coverage, report-generation failures, agent latency/tool usage/tokens/cost, and human corrections. Proposed metric families:

```text
sre_gate_evaluations_total
sre_gate_evaluation_duration_seconds
sre_gate_stage_failures_total
sre_gate_decisions_total
sre_gate_agent_duration_seconds
sre_gate_agent_tokens_total
sre_gate_agent_cost_usd_total
sre_gate_report_failures_total
sre_gate_review_corrections_total
```

Use bounded labels such as domain, stage, outcome, and decision. Put evaluation IDs, commit SHAs, user identity, paths, and feedback in access-controlled structured logs/traces/database records rather than Prometheus labels. Avoid sensitive source or prompts in default telemetry. Correlate traces across API, task, evaluation attempt, and report job.

Operate the platform against its own standards: service health, database/object-store availability, backlog, stalled stages, runaway cost, and artifact publication errors. Establish retention, access control, backups, and restore tests for state and artifacts before production rollout.

## Optional Temporal path

Keep domain interfaces independent of the orchestrator. If human waits, recovery complexity, and workflow longevity justify migration, evaluate Temporal in a separate decision record. Its [Claude Agent SDK integration](https://docs.temporal.io/develop/python/integrations/claude-agent-sdk) was marked **pre-release** when reviewed on 2026-11-26. Verify compatible versions, replay constraints, and session recovery before adopting it; do not assume the original conversation's integration reference means stable production support.
