# Canonical data contracts

These are implementation requirements for typed models and JSON schemas, not existing Python classes. Use explicit schema versions, timezone-aware UTC timestamps, stable identifiers, validated enums, and immutable source references. Prefer a documented migration over silently reinterpreting historical assessments.

## Independent status dimensions

| Dimension | Values / meaning |
| --- | --- |
| Rule verdict | `PASS`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE` |
| Execution outcome | `SUCCEEDED`, `FAILED`, `TIMED_OUT`, `CANCELLED`, `SKIPPED` |
| Finding verification | `PENDING`, `VERIFIED`, `REFUTED`, `INSUFFICIENT_EVIDENCE` |
| Assessment review | `DRAFT`, `IN_REVIEW`, `APPROVED` |
| Finding human disposition | `UNREVIEWED`, `CONFIRMED`, `DISMISSED`, `EXCEPTION_REQUESTED` |
| Qualification | `BLOCKED`, `INCOMPLETE`, `MANUAL_REVIEW`, `CONDITIONAL_PASS`, `QUALIFIED` |

`ADVISORY` is an enforcement/presentation label, not another rule verdict. Domain coverage and execution completion are separate from rule outcomes. A recommendation is not automatically a failed rule. A requested exception is not an approved exception.

## Core entities

| Entity | Required information |
| --- | --- |
| Evaluation request | ID, requester identity, service identifier, repository URLs/refs, runbook ref, optional dashboard ref, profile hints, configuration, idempotency key |
| Input manifest | Resolved commits/digests, schema version, engine version, prompt versions, model IDs, policy/contract versions, configuration fingerprint, timestamps |
| Evaluation context | Manifest, scoped workspace references, discovery, effective profile, applicable standards, required checks/reviewers, available runtime evidence |
| Evaluator result | Evaluator/domain, attempt ID, execution outcome, timestamps, checks/findings/evidence, missing coverage, structured errors, usage |
| Rule result | Rule ID/version, applicability and rationale, verdict, evidence IDs, evaluation method, execution reference |
| Finding | Stable ID, category, optional standard ID/version, domain, title, severity, verdict if applicable, verification, evidence IDs, impact, remediation, validation criteria, related components/failure modes, provenance, human disposition |
| Assessment | ID, evaluation ID, revision, parent revision, manifest, application overview, architecture, dependencies, domain coverage, rule results, findings, evidence index, failure modes, operational handover, qualification and reasons, review state |
| Review event | ID, actor identity, timestamp, base/new revisions, prompt, affected IDs/sections, rationale, change summary, evidence additions |
| Approval | ID, assessment ID/revision/content hash, actor identity, timestamp, qualification at approval |
| Artifact record | ID, assessment revision/hash, audience, media type, storage key, checksum, renderer/prompt version, generation status, timestamp |

For findings, distinguish `STANDARD_VIOLATION`, `RECOMMENDATION`, and `INFORMATION_GAP`. A violation requires a valid applicable standard reference. Recommendations may lack a rule but cannot create blocking policy. The gate derives effective blocking status; never trust a model's `blocking: true` as authorization.

## Evidence and provenance

Evidence has an ID, kind, source identity, captured timestamp, digest, and a claim it supports. Supported kinds include source excerpt, configuration, policy result, runtime artifact, documentation, and SRE statement.

Repository evidence includes repository role (`application`, `runbook`, `dashboard`, or an explicitly pinned dependency), commit SHA, relative path, optional line interval, and a redacted excerpt/hash. Runtime evidence includes harness/version, environment, input digest, observed period, test outcome, and artifact reference. SRE statements include authenticated actor and statement; label them human-provided rather than independently verified.

Validate that paths resolve inside the intended snapshot, line intervals exist, excerpts match that commit, referenced IDs exist, and runtime artifacts identify the evaluated input/environment. A real line reference can still fail to support the claim; semantic verification is separate. Do not fabricate a line number for a missing file. Represent absence using search scope, expected artifact, and the executed check.

Dependency manifests alone prove declared usage, not a deployed connection or runtime behavior. Retain confidence/source classification for extracted facts: `VERIFIED`, `INFERRED`, `SRE_PROVIDED`, `UNKNOWN`. Confidence never substitutes for evidence or gate policy.

## Architecture and operational models

Components need stable IDs, names, responsibilities, type, workload, source evidence, and known deployment characteristics. Dependencies need ID, role, protocol, criticality, owner/version if known, timeout/retry configuration, HA/recovery information, consumers, failure impacts, and evidence.

An edge contains source/target node IDs, direction, interaction/protocol, purpose, synchronous/asynchronous mode where known, evidence, and confidence. Graph references must resolve. Distinguish a broker from a result backend and a business dependency from a telemetry dependency.

Each failure mode contains ID, title, component/dependency IDs, trigger, propagation steps, user/data/business impact, detection signals, existing protections, proposed mitigation, related standards/findings, evidence, and uncertainty. A predicted failure is not an observed incident.

Operational handover records ownership/escalation, SLI/SLO definitions, alerting, deployment/rollback, scaling/capacity, backup/restore, runbooks, and unresolved prerequisites. Unknown values are explicit; use null plus a reason in structured data and `UNKNOWN` in reports.

## Exceptions and remediation plans

An exception requires ID, covered standard/finding, service/environment scope, owner, reason, authorized approver, approval time, expiry, and compensating controls. Preserve the underlying `FAIL`; the gate records the valid waiver separately. Expired, mismatched, or merely requested exceptions do not waive a rule.

A remediation plan references finding IDs and has actions, validation criteria, owner and target date when supplied. Unknown estimates and dates remain null. Do not invent commitments to make a report look complete.

## Revision and consistency rules

- Commit a new immutable assessment revision after each successful refinement; never mutate an approved revision.
- Use optimistic concurrency through `expected_revision`. Reject stale changes and approvals.
- `/undo` creates a new revision containing the prior content, with an audit event; it does not delete history or restore an old approval.
- Preserve finding IDs across wording changes and rechecks. Retain dismissed/refuted/superseded findings for audit without counting them as active blockers.
- Recompute gate reasons whenever effective findings, coverage, applicability, evidence, or exceptions change.
- Approval binds a content hash and exact revision. Later edits create a draft requiring a new approval; existing reports remain tied to their older snapshot.
- Final report generation must validate revision/hash, qualification, blocker IDs/severities, and evidence references against the approved assessment.
- Approval does not expire old records; if an exception expires later, a new gate evaluation must use the current time and create a new revision. Historical reports state their assessment time.

## Artifact layout

Example storage keys, not files currently present:

```text
evaluations/<evaluation-id>/
  manifest.json
  discovery.json
  attempts/<attempt-id>/<stage-result>.json
  evidence/<evidence-id>.json
  revisions/<revision>/assessment.json
  revisions/<revision>/sre-report.html
  revisions/<revision>/feedback.json
  final/<approval-id>/assessment.json
  final/<approval-id>/sre-report.html
  final/<approval-id>/developer-report.html
  final/<approval-id>/manager-report.html
```

PostgreSQL indexes state, revisions, approvals, and artifact manifests. Object storage holds larger payloads. Upload immutable artifacts and verify checksums before publishing their database references. Do not expose a partially written revision as current.
