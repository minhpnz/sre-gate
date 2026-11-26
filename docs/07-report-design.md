# Report design and audience contracts

## Presentation goal

The SRE report is an operational handbook for someone unfamiliar with the service. Optimize for three reading depths: a 30-second readiness summary, a five-minute architecture/risk overview, and a 15–30-minute evidence/remediation review. Use clear hierarchy, plain language, and progressive disclosure.

The primary artifact is standalone HTML with embedded CSS, vanilla JavaScript, and generated SVG. It must open locally without a server or network connection. Python/Jinja2 renders validated assessment data; models produce structured content rather than executable HTML. No separate React/Next.js application is needed.

## Layout

```text
+------------------------------------------------------------------+
| SRE Gate | Service | source revision | assessment vN | review state |
+------------------+-----------------------------------------------+
| Section links    | Readiness: qualification, blockers, unknowns   |
|                  | Summary and next actions                      |
| Overview         +-----------------------------------------------+
| Architecture     | Architecture graph + selected component       |
| Dependencies     | Dependency inventory                          |
| Health           | Domain assessment and coverage                |
| Failure modes    | Failure propagation explorer                  |
| Findings         | Search/filter findings; expand evidence       |
| Handover         | Operational handover checklist                |
| Provenance       | Revisions, approvals, inputs, evidence index   |
+------------------+-----------------------------------------------+
```

Use a readable main column, persistent navigation on desktop, stacked navigation on narrow screens, sufficient contrast, keyboard-accessible controls, text labels alongside color, and printable styles. Avoid decorative scores or charts without a meaningful evidence-backed interpretation.

## Eight required sections

| Section | Required content |
| --- | --- |
| 1. Readiness Overview | Purpose, owner/tier when known, input revisions, qualification, review state, blockers, unknowns, coverage limitations, next actions |
| 2. Architecture & Data Flow | Core components, responsibilities, boundaries, directed interactions, protocols, critical workflows, inference/evidence labels |
| 3. Dependency Inventory | Roles, consumers, criticality, owners/versions, configuration, timeout/retry/HA information, failure impact, evidence |
| 4. Health Assessment | Metrics, logs, dashboards, alerting, reliability, application/data, infrastructure, operational readiness; rule outcomes and execution coverage |
| 5. Failure Modes | Trigger, propagation, impact, detection, existing protections, mitigation, related findings and evidence |
| 6. Findings & Evidence | Stable IDs, rule references, severity/enforcement, verification, impact, location, remediation, acceptance criteria, human disposition |
| 7. Operational Handover | SLOs, escalation, deployment/rollback, capacity, scaling, recovery, runbooks, owners and outstanding prerequisites |
| 8. Review & Provenance | Revision/approval history, feedback summary, application/runbook/dashboard commits, evaluation/model/prompt versions, evidence index |

Every section is present even if its content is unknown. Explain missing evidence rather than leaving a misleading blank or a green status. Deployment details belong in architecture/health/handover; the eight-section organization preserves the content of the earlier twelve-section proposal.

## Architecture and dependencies

Render graph data from the canonical assessment. Clicking a component reveals its responsibility, evidence, dependency relationships, relevant findings, and failure modes. Distinguish application components, business dependencies, and observability services through both labels and visual styling. Show an equivalent accessible table/list so the diagram is not the only way to understand the system.

Edges have direction and purpose. For example, a Celery worker consuming from RabbitMQ is different from writing results to Redis. A dependency appearing in a lockfile does not prove an active runtime edge. Known, inferred, human-provided, and unknown facts must look distinct.

Do not force every service into the synthetic FastAPI/Celery/PostgreSQL example from the conversation. Include only discovered components and explicitly identified uncertainty. Unknown connection limits, service versions, and owners should say `UNKNOWN`.

## Failure-mode explorer

Allow filtering by component/dependency and show the failure chain as ordered steps. Each entry must answer:

1. What triggers the failure?
2. How does it propagate?
3. What happens to users, data, and business workflows?
4. Which current signals detect it?
5. Which protections are already verified or merely claimed?
6. What mitigations or tests are still needed?

Distinguish existing detection from recommended signals. Do not imply an alert exists because it is suggested. A scenario is a potential risk unless actual incident evidence is provided.

## Findings and health summary

Provide search, domain/severity/enforcement/verification filters, expand/collapse details, and stable anchors. Show active findings separately from refuted/dismissed historical entries. Keep aggregate counts computed from the same data and definitions as the gate. An empty filtered result is not the same as no findings.

Display `PASS`, `FAIL`, `UNKNOWN`, or `NOT_APPLICABLE` where rule outcomes are aggregated, with separate coverage and advisory indicators. Never average away a blocker. Explain why a domain has incomplete review even when some of its checks passed.

Evidence should reveal a concise redacted excerpt, pinned file location or runtime artifact, evaluator, and limitation. Use local anchors and text references offline; external source links are optional conveniences and may require authorization.

## Developer report

Generate only from an approved snapshot. Include qualification, source/revision identity, all active blockers, grouped actionable findings, source locations, rule references, impact, recommended changes, validation/acceptance criteria, dependency ordering, and unknowns requiring input. Preserve approved IDs and severity. Suggested fixes are guidance; no source files are automatically edited.

Owner and effort estimates are included only when provided and attributed. Do not fabricate runnable patches against unseen files or invent deadlines. A report generator cannot introduce an unapproved finding; flag a suspected new issue for a new assessment revision instead.

## Manager report

Use a concise executive overview: qualification, primary risks and their business/operational impact, remediation priorities, responsible teams when known, decision requests, explicit exceptions, unresolved dependencies, and handover conditions. Preserve every blocker through an ID-linked summary even if technical evidence is collapsed or omitted from the narrative.

Do not invent monetary loss, delivery dates, staffing estimates, or commitments. Keep the exact qualification and assessment identity prominent. Approval of a blocked report means the review was finalized, not that onboarding succeeded.

## Rendering and validation

- Build Pydantic/schema validation and cross-reference checks before rendering.
- Use autoescaping for text; sanitize any supported Markdown/HTML subset and URL schemes. Repository/model content must never become script, raw SVG, template code, or unsafe DOM insertion.
- Generate graph SVG from validated node/edge data. Escape labels and identifiers; do not execute arbitrary graph directives from model text.
- Embed trusted static assets only. Avoid CDN dependencies, remote fonts, analytics, or network fetches.
- Render required findings/sections into HTML so the content remains readable without JavaScript; JavaScript enhances navigation and filtering.
- On feedback, render the new revision and update the CLI's current report reference only after successful persistence. Keep prior artifacts immutable.
- Final audience artifacts carry assessment revision/hash, approval ID, qualification, and generator version. Validate blocker coverage and metadata deterministically before publishing.
- Report-generation failure leaves the approved assessment intact and visible; retry only the failed projection/rendering stage.

The source chat referenced a standalone prototype attachment. That attachment is not available in this repository, and these requirements do not claim it was integrated or browser-tested.
