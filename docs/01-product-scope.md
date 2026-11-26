# Product scope and acceptance criteria

## Purpose

Give an SRE engineer enough verified information to understand a service and decide what must happen before operational handover. The output should explain how the application works, how it can fail, how to detect those failures, and how to remediate readiness gaps.

The system helps review and document readiness. Actual transfer of on-call responsibility is an organizational action beyond generating or approving an assessment.

## Phase 1 scope

Include repository submission, immutable source snapshots, temporary workspaces, service discovery, runbook resolution, Dashboard-as-Code analysis, policy evaluation, selected AI reviewers, verification, deterministic qualification, versioned assessment storage, SRE HTML rendering, terminal refinement, explicit approval, and all three reports.

Retain FastAPI, background workers, PostgreSQL, artifact storage, Kubernetes deployment, authentication/authorization boundaries, operational telemetry, retry/recovery, and evaluator regression tests. Implement incrementally; an early local milestone does not redefine the final scope.

Exclude Jira, a separate review frontend, automated source-code remediation, autonomous onboarding approval, automatic production changes, vector databases, and continuous compliance scheduling. Temporal and model-generated dynamic orchestration are optional later choices. A controlled runtime verification adapter may ingest supplied test evidence; running arbitrary target applications is not required for the initial static-review milestone.

## Personas and report responsibilities

| Audience | Questions the report must answer |
| --- | --- |
| SRE | What runs, what depends on what, where can it fail, what can we observe, what is unknown, and what prevents handover? |
| Developer / code owner | Which findings require action, where is the evidence, how should I fix them, and how will the fix be validated? |
| Manager | Is the service ready, what is the operational/business exposure, which teams must act, and which decisions remain? |

## Acceptance criteria

1. A request resolves application and runbook refs to immutable commits and records dashboard provenance when applicable.
2. Both evaluators use the same effective profile and pinned inputs. No agent invents applicable standards.
3. Mandatory deterministic checks retain their actual outcomes. AI findings include evidence and verification state.
4. An unavailable required reviewer yields incomplete coverage, not a clean pass.
5. The SRE HTML report contains all eight sections in [Report design](07-report-design.md), including an architecture graph, dependency inventory, and failure propagation.
6. Unknown facts and static-only conclusions are clearly distinguishable from verified runtime behavior.
7. Free-text terminal feedback changes only relevant assessment content, persists a new revision, shows a useful diff, and regenerates the SRE view.
8. Closing the terminal preserves the latest committed draft. Reopening resumes from persisted state without repeating successful evaluation work.
9. `/approve` freezes the exact current revision and records reviewer identity/time. The two downstream reports cannot be generated as final outputs before that approval.
10. All final reports identify the same assessment revision and qualification, and preserve all active blockers.
11. A report-generation retry does not rerun technical evaluation or approve another revision.
12. Source modification, injected repository instructions, and fabricated evidence cannot bypass the evaluation boundary.
13. The deployed backend releases workers while waiting for humans and recovers from duplicate delivery and process restart.

## Success measurement

Measure finding precision, critical-issue recall, evidence correctness, reviewer corrections, completion rate, review duration, and model cost against representative fixtures and real feedback. The chat's suggested numerical targets were aspirations, not observed baselines or agreed SLOs. Define release thresholds after a labeled evaluation set exists.
