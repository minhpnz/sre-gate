# Context, decisions, and provenance

## Origin and interpretation

This English implementation brief was distilled on 2026-11-26 from the owner's design discussion about AI agent onboarding, including its later corrections. The conversation URL is intentionally omitted. Selected linked primary sources were read separately and are recorded in [Sources](10-sources.md).

The repository was empty, with no application files or commits, when this documentation work began. The conversation describes an existing workflow elsewhere; its code has not been provided. Do not assume that code exists here or that this is a migration of an inspected implementation.

Use three evidence levels:

- **Confirmed requirement:** explicitly stated or corrected by the owner in the conversation/current request.
- **Design baseline:** an assistant recommendation consistent with the latest requirements, adopted here as a concrete starting specification. It can be revised with a documented rationale.
- **Illustration or open input:** example values and missing organization-specific facts. Never present these as discovered production facts.

Detailed schemas, endpoint contracts, state names, and edge-case behavior in this documentation are design baselines unless identified otherwise. They make the conversation implementable; they are not verbatim user decisions.

## Confirmed requirements

| ID | Requirement | Conversation context |
| --- | --- | --- |
| R1 | Assess services before SRE accepts operational responsibility. | Initial description of a production-readiness quality gate |
| R2 | Preserve policy-as-code and health-agent evaluators. | Initial description of the two evaluator classes |
| R3 | Use the existing SRE Runbook for Markdown policies, standards, knowledge, and failure modes. | Owner's clarification after initial research |
| R4 | Reuse existing Grafana Dashboard-as-Code. | Same clarification |
| R5 | Implement the onboarding application in Python. | Request for three audience-specific reports |
| R6 | Generate an SRE report, allow SRE refinements, then generate Developer and Manager reports once finalized. | Three-report requirement |
| R7 | Phase 1 excludes Jira integration only; the rest of the architecture remains. | Explicit correction of an overly narrow CLI-only proposal |
| R8 | Human review should be a simple terminal prompt loop, not a rigid review process. | Request to type natural-language updates after report generation |
| R9 | The SRE report must be easy to understand and include core components, architecture, dependencies, and failure modes; HTML is acceptable. | Final report-design request |
| R10 | Put English Markdown implementation context in `sre-gate` and push it to GitHub. | Current task |

## Final design baseline

| Decision | Baseline and rationale |
| --- | --- |
| Repository identity | `sre-gate` implements the application previously called `one-sre-onboarding`; no extra onboarding repository is needed. |
| Knowledge ownership | Keep organizational content in the existing `sre-runbook`; load it at pinned commits. |
| Agent runtime | Claude Agent SDK for repository review and refinement; ordinary Python controls the outer workflow. |
| Background execution | Start with Celery and PostgreSQL; evaluate Temporal only if durable workflow needs justify it. Broker selection remains open. |
| State/artifacts | PostgreSQL for state and revisions; S3-compatible storage/MinIO for reports and evidence. |
| Entry points | FastAPI plus a terminal client; no dedicated review web application required. |
| Human loop | Free text plus `/show`, `/diff`, `/undo`, `/approve`, `/exit`, `/help`. |
| Source of truth | Validated structured assessment, frozen by revision on approval. |
| SRE presentation | Standalone interactive HTML, generated with Jinja2 and embedded CSS/JavaScript/SVG. |
| Audience reports | Developer remediation and Manager decision summaries derived from the approved snapshot. |
| Infrastructure | Kubernetes deployment and isolated evaluation execution remain Phase 1 goals. |

## Superseded proposals

- A new “Engineering Codex” repository: reuse `sre-runbook` instead.
- Jira webhook, Jira report publication, Jira approval, and Jira-based idempotency: outside Phase 1.
- A CLI-only Phase 1 without API/workers/storage: explicitly rejected by the owner.
- A mandatory per-finding web review UI: replaced by the simpler terminal refinement loop.
- Markdown as the primary SRE report: the final proposal uses standalone HTML; Markdown can be an optional export.
- Three independent technical assessments: use one assessment and audience-specific projections.
- A model-generated numeric readiness score: use actual verdicts, blockers, coverage, and unknowns.
- Temporal as an automatic requirement after adding human review: keep the Celery baseline and persist waits outside workers.

The earlier twelve report sections are consolidated into the final eight-section HTML design without dropping their technical coverage. The chat's payment service, line numbers, sample metrics, findings, and dashboard values are fictional. Its `sandbox:` HTML attachment was not retrieved as an artifact and is not included here; no prototype has been copied or claimed as working code.

## Missing inputs and working defaults

| Input | Current position |
| --- | --- |
| Runbook URL and actual layout | Not supplied. Build a configurable adapter and synthetic fixtures. |
| Dashboard repository, generator, contracts | Not supplied. Preserve its existing format when connected. |
| Internal instrumentation/database libraries | Not supplied. Account for wrappers; mark unverifiable behavior unknown. |
| Service tiers and enforced standards | Organization-owned; no invented blocking policy. |
| Celery broker/result backend | Open. Do not confuse RabbitMQ/Redis in application examples with platform requirements. |
| Model IDs and budgets | Configurable and pinned per run; measure before setting production defaults. |
| Authentication/authorization | Interface required; actual identity provider and role mapping remain open. |
| Deployment access, storage endpoints, retention | Configuration inputs; do not invent infrastructure credentials. |
| CI provider | GitHub hosts this repo. GitLab CI was an earlier example, not a confirmed requirement. |
| Runtime test environment | Optional controlled evidence source initially; absent tests must remain visible as unknowns. |

These inputs do not block implementing the domain model, fixtures, renderer, gate, and adapters. Request actual organization configuration when connecting those adapters.
