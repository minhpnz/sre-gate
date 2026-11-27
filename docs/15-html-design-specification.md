# Detailed standalone HTML design specification

Read [Report design](07-report-design.md) for the required content and rendering invariants. This companion restores detail from the source's inline mockup and turns it into an implementable visual/interaction specification. The downloadable prototype was not recovered. No claim is made that this document reproduces or tests that attachment. The inline layout preview, architecture graph, failure-mode explorer, scorecard, and findings explorer are reconstructed as D31–D36 in [conversation diagrams](18-conversation-diagrams.md).

## Recovered visual direction

The final inline mockup uses a dark navy left navigation, a pale gray main canvas, white bordered panels, a blue section eyebrow, a large service title, and a muted framework/deployment/revision subtitle. Readiness summaries sit above a prominent architecture panel, followed by domain health and failure/findings summaries. The source labels the style as an internal engineering portal focused on reading and finding information.

| Visual role | Color present in source mockup |
| --- | --- |
| Main canvas | `#f4f7fa` |
| Sidebar | `#142339` |
| Main heading/text | `#182638` |
| Muted metadata | `#64748b` |
| Navigation text | `#cbd5e1` |
| Primary accent | `#2563eb` |
| Card border | `#dce4ed` |
| Failure text | `#b91c1c` |
| Positive text | `#16734b` |

These are recovered visual cues, not a validated accessibility palette. Check actual foreground/background pairs in the implemented page. Do not reuse the miniature SVG's small font sizes as production CSS sizes.

## Proposed implementation dimensions

The following dimensions are new defaults to make the design buildable; the source did not establish exact responsive CSS:

- Use local/system sans-serif fonts and a monospace stack for evidence. Start body text at 16 px with approximately 1.5 line height.
- Desktop sidebar around 240 px; main content with 24–32 px padding and a readable maximum width around 1280 px.
- Use 8/12/16/24/32 px spacing increments, 8 px card radii, and thin borders. Favor whitespace over heavy shadows.
- At narrow widths, move navigation above content, stack summary cards, and replace the graph/detail split with vertically ordered content. Make the graph/table region scroll independently when necessary.
- Use a two-column architecture/detail area only when labels remain readable. Do not shrink an entire complex graph to fit the viewport.
- Provide visible focus, semantic headings, labeled controls, and text badges. Print all essential content without sidebar/navigation controls.

## Overview and navigation

The top should answer: which service and revision is this, what is its qualification, what prevents handover, what remains unknown, and is the assessment draft or approved? Counts are derived from canonical data, never typed by the model.

Summary cards show qualification, active blockers, advisory actions, and unresolved evidence/coverage. Keep review approval separate from qualification. A `BLOCKED` approved report must not gain a green “ready” headline. Link each summary count to the relevant section/filter.

Use the eight section names from document 07 with stable anchors and a current-section indicator. Keep source/assessment metadata visible in the header or provenance link; long commit hashes can be abbreviated visually with their full values available for copy/inspection.

## Architecture canvas and selected-node panel

Show the application boundary, core processes/modules, external dependencies, and observability services. Explain the legend. Application-boundary placement comes from deployment evidence, not whether a technology is a database or broker.

The source's example includes API Consumer → FastAPI, RabbitMQ → Celery Worker, PostgreSQL, an External API, instrumentation, Prometheus, Loki, and Grafana. Redis is added later through human feedback as a result backend. These are synthetic example nodes; render only what the evaluated service supports.

| Selected-node field | Expected display |
| --- | --- |
| Identity | Name, stable ID, component/dependency type |
| Responsibility | Short application-specific explanation |
| Runtime | Framework/version, replicas/concurrency, owner when known |
| Connections | Incoming/outgoing relationships with purpose/protocol and evidence |
| Protection | Timeout/retry/pooling/HA facts with provenance |
| Operational context | Signals, dashboards, recovery references |
| Assessment links | Related findings and failure modes |
| Evidence state | Verified, inferred, SRE-provided, or unknown |

Clicking or keyboard-activating a node selects it and updates the panel; clicking a related finding navigates to its stable anchor. Highlight relevant edges without hiding all other context. An empty/partial topology displays known nodes and explains missing relationships.

Define edge direction consistently as the initiator-to-target interaction. Thus Prometheus → metrics endpoint represents a scrape, while application → Loki represents log delivery if supported by the actual pipeline. Grafana queries configured data sources. Do not copy ambiguous arrows from the miniature illustrative diagram as technical evidence.

Graphviz may compute layout, or Python may emit an SVG from a simpler layout algorithm. Both are source-discussion options. Generated SVG must contain only validated labels/geometry; the model does not supply executable SVG markup.

## Dependency inventory

Use a compact default table with dependency, role, criticality, consumers, protocol, and failure impact. Expand details for owner, version, timeout/retry, connection configuration, HA/recovery, related findings, and evidence. Sensitive connection strings must be redacted.

Treat a dependency as operationally critical only with a rationale. Loss of a business data store and loss of monitoring visibility have different impacts even when both deserve attention. Unknown HA or owner fields remain visible rather than being omitted to make the table look complete.

## Failure-mode explorer

Provide component/dependency filters and a selected scenario with an ordered propagation chain. The original examples were:

| Example scenario | Propagation | Signals to verify or recommend | Potential mitigation |
| --- | --- | --- | --- |
| Unresponsive external API | Hung calls → occupied capacity → saturation → latency/errors | In-flight work, latency distribution, dependency timeouts | Effective timeouts, bounded retries, controlled upstream-failure test |
| Pool exhaustion | Slow queries or scale-out → exhausted pool → acquisition waits → request/task failures | Pool utilization, wait duration, database connections | Bounded pool, acquisition timeout, aggregate connection budget |
| Broker unavailable | Publish/delivery disruption → delayed work → growing business backlog | Publish errors, queue depth, oldest task age | Bounded publishing retry, recovery test, processing idempotency |
| Observability incompatibility | Contract mismatch → empty/misleading queries → missed regression → delayed detection | Missing series, scrape status, synthetic traffic | Align contracts and validate queries under traffic |

These chains are hypotheses to ground in application evidence. Split current protections/signals from proposed ones. A mitigation card should state the relevant owner if supplied, validation needed, and linked findings. Do not label a scenario “incident history” without actual incident evidence.

## Findings explorer and UI states

Default to actionable findings with blockers first, then important unknowns and advisory items. Provide search plus domain, severity, enforcement, and verification filters. Preserve clear active-filter indicators and a reset control. Expanding an item shows evidence, rule, evaluator, impact, recommendation, acceptance criteria, and review rationale.

| State | Behavior |
| --- | --- |
| No active findings | Show coverage and qualification; do not infer that all required checks ran |
| Search has no matches | Explain that filters match nothing and offer reset |
| Reviewer failed | Show missing domain coverage and retry/action information |
| Evidence unavailable | Show reason and required follow-up instead of a fabricated source link |
| Refuted/dismissed finding | Available in history, excluded from active blocker counts |
| Older revision | Clearly show revision/time; never pretend an offline copy auto-refreshes |
| JavaScript unavailable | Required sections and evidence remain readable as ordinary HTML |

Terminal feedback creates a new assessment and immutable artifact. A local preview may maintain a separate current-report copy/pointer for convenient browser refresh; it must not overwrite historical artifacts. The CLI prints the new revision and location after persistence succeeds.

## Preserve the original twelve content areas

| Earlier content area | Final section(s) |
| --- | --- |
| Application overview | 1. Readiness Overview |
| Architecture | 2. Architecture & Data Flow; 3. Dependency Inventory |
| Deployment and infrastructure | 2. Architecture; 4. Health; 7. Handover |
| Metrics assessment | 4. Health, with detailed evidence in 6 |
| Logging assessment | 4. Health, with detailed evidence in 6 |
| Dashboard assessment | 4. Health, contract/dependency links in 3 and 6 |
| Application health | 4. Health; 5. Failure Modes |
| Reliability assessment | 4. Health; 5. Failure Modes |
| Failure-mode analysis | 5. Failure Modes |
| Operational readiness | 7. Operational Handover |
| Findings and evidence | 6. Findings & Evidence |
| SRE decision | 1. Qualification; 7. actions/exceptions; 8. approval/provenance |

## Developer and Manager presentation examples

The Developer view turns a verified timeout finding into a remediation item: source reference, why it matters, suggested effective connect/read timeouts, and tests proving bounded behavior under upstream failure. The source's `timeout=(3, 10)` is illustrative only; real values must fit the service budget and client semantics. A dashboard item names the incompatible contract/signal and how to validate the fix. The next step is a re-evaluation request through the CLI/API, not the earlier Jira example.

The Manager view says whether handover is ready, summarizes resource-exhaustion/visibility risks in plain language, lists required actions, and identifies remediation/validation/commitment owners only when known. Preserve unknown effort and dates. No independent code review happens during either projection.

## Template decomposition and checks

Suggested template fragments: `overview`, `architecture`, `dependencies`, `health`, `failure_modes`, `findings`, `handover`, and `provenance`, composed by `sre-report.html.j2`. Separate developer/manager templates reuse badges, evidence-link rendering, and metadata helpers. Embed trusted CSS/JavaScript/SVG into the final standalone files.

Validate required sections, unique anchors, graph references, counts, blocker coverage, and revision/hash binding. Browser-check component selection, filters, keyboard operation, narrow layout, print, and offline loading. These are acceptance checks for a future implementation, not checks already run against a recovered prototype.
