# Conversation diagrams and visual mockups

This is a complete inventory of the visuals in the owner's source design discussion, reconstructed as text so an implementer does not need the original conversation. Its URL is intentionally omitted. Turn labels U1–U8 match [conversation coverage](12-conversation-coverage.md).

## What counts as a visual

The discussion contains no uploaded images or screenshots. Its visuals are inline SVG diagrams and rich-layout cards drawn inside assistant answers. Some answers were regenerated, so several diagrams appear twice with identical content; each diagram is listed once here.

Not diagrams and intentionally omitted: company-logo thumbnails beside cited blogs, and voice-dictation recordings attached to user turns (their transcribed text is already covered by the coverage audit). The standalone `sre-report.html` prototype offered in U8 was a sandbox download that was not recovered; only its inline layout preview below is known.

Each entry gives a Mermaid reconstruction, an English description, and a **status**:

- **Current**: matches the design baseline.
- **Superseded**: a later user correction changed it, usually removal of Jira in Phase 1. The owning document records the current decision.
- **Illustrative**: synthetic sample data or a UI concept. Names, numbers, rule IDs, and verdicts are examples, not real policy or evaluation results.

Rule IDs inside the visuals are not consistent with each other. The same missing-timeout finding is labeled `SRE-REL-001` in one mockup and `SRE-REL-012` in another, for example. Do not copy them into fixtures as if they were a catalog; use the `EXAMPLE-` convention in [runbook catalog and templates](13-runbook-catalog-and-templates.md).

## U1 — Research and proposed platform

### D1. Domain-agent code review (Cloudflare pattern)

```mermaid
flowchart TD
  MR[Merge Request] --> RA[Risk Assessment] --> CO[Coordinator Agent]
  CO --> CQ[Code Quality] & SEC[Security] & PERF[Performance]
  CQ & SEC & PERF --> CR[Consolidated Review]
```

A risk assessment step decides how much review a change needs; a coordinator fans out to domain-specific reviewers, each with its own context and permissions, then consolidates. **Status: current as a pattern.** SRE Gate's equivalent is profile-based routing to domain reviewers ([evaluation](05-evaluation-and-quality-gate.md)).

### D2. Adversarial review (Wealthfront pattern)

```mermaid
flowchart TD
  PF[Potential Finding] --> PA[Prosecution Agent<br/>find supporting evidence]
  PF --> DA[Defense Agent<br/>find counter evidence]
  PA & DA --> JA[Judge Agent]
  JA --> C[Confirmed] & U[Uncertain] & D[Dismissed]
```

Two agents argue opposite sides of one finding, and a judge assigns one of three outcomes. **Status: current as a pattern.** SRE Gate uses it selectively (D4), and `Uncertain` maps to an unverified/`UNKNOWN` outcome, never to pass or fail.

### D3. Proposed SRE onboarding platform

```mermaid
flowchart TD
  J[Jira Onboarding Request] -->|Webhook| OC[Onboarding Controller]
  subgraph WS[Ephemeral Evaluation Workspace]
    GC[Git Clone<br/>pinned commit SHA]
    PD[Project Discovery<br/>manifest and service profile]
  end
  OC --> WS
  subgraph PE[Policy Evaluator]
    P1[OPA / Conftest] --- P2[Manifest validation] --- P3[Security checks] --- P4[Mandatory standards] --- P5[PASS / FAIL]
  end
  subgraph HE[AI Health Evaluator]
    R[Coordinator / Router] --> A1[Metrics] & A2[Logging] & A3[Dashboard] & A4[Reliability] & A5[Application] & A6[Security]
    A1 & A2 & A3 & A4 & A5 & A6 --> EV[Evidence Verification] --> SJ[Skeptic / Judge<br/>deduplicated findings]
  end
  WS --> PE & HE
  KB[SRE Knowledge Base<br/>Engineering Codex · policies / runbooks · known failure patterns] -.-> PE & HE
  PE & HE --> QG[Quality Gate Engine<br/>deterministic decision rules]
  QG --> Q[Qualified] & M[Manual Review] & B[Blocked]
  Q & M & B --> JR[Jira Report and Scorecard<br/>findings · evidence · remediation · audit trail and SRE approval]
```

Legend in the original: blue = deterministic, orange = agentic, purple = decision. **Status: superseded in part.** Jira is out of Phase 1, the separate "Engineering Codex" became the existing `sre-runbook` (U2), and a temporary folder is not a sandbox. The evaluator split, pinned commits, discovery, verification, and deterministic gate survive in [architecture](02-architecture.md). The three outcomes are a subset of the qualification values in [data contracts](04-data-contracts.md), which add `INCOMPLETE`.

### D4. Parallel review with selective adversarial verification

```mermaid
flowchart TD
  MA[Metrics Agent] & LA[Logging Agent] & RA[Reliability Agent] --> FA[Finding Aggregator]
  FA --> Q{High risk or<br/>uncertain finding?}
  Q -- No --> FR[Final Finding Report]
  Q -- Yes --> VA[Verifier Agent] & SA[Skeptic Agent]
  VA & SA --> JA[Judge Agent] --> FR
```

Only high-risk or uncertain findings get the verifier/skeptic/judge round; everything else goes straight to the report. **Status: current** ([evaluation](05-evaluation-and-quality-gate.md), [agent prompts](14-agent-roles-and-prompts.md)).

### D5. Dynamic agent router (interactive mockup)

Project Discovery classifies the application, the Agent Router selects a set of agents that run in parallel, and results go to the Finding Aggregator. A selector switched between three illustrative profiles:

| Profile | Discovery label | Agents started |
|---|---|---|
| `api` | HTTP API + PostgreSQL | Metrics, Logging, Dashboard, API Reliability, Database, Kubernetes |
| `worker` | Background Worker + Redis | Metrics, Logging, Dashboard, Celery Worker, Queue Reliability, Kubernetes |
| `stream` | Event-driven Consumer | Metrics, Logging, Dashboard, Kafka Consumer, Data Reliability, Kubernetes |

**Status: current concept, illustrative lists.** Mandatory agents come from profiles in application code, not model choice ([runbook contract](03-runbook-contract.md)).

### D6. Runtime verification environment

```mermaid
flowchart TD
  subgraph ENV[Isolated Test Environment]
    TR[Test Runner / k6] -->|HTTP requests| AUT[Application Under Test]
    AUT --> PR[Prometheus] & LK[Loki] & MS[Mock Services]
  end
  PR & LK & MS --> RE[Runtime Evidence → Evaluator]
```

An accompanying table contrasted static review with runtime verification: declared metrics are visible to both, but scrape success, metrics increasing under traffic, JSON log format, PromQL returning data, readiness probes, graceful shutdown, and tolerance of dependency failure are only partially or not at all provable statically. **Status: future, separately staged capability.** Phase 1 never executes application code outside a controlled runtime harness ([operations](08-operations-and-security.md), [roadmap](16-evaluation-and-evolution.md)).

### D7. Sample onboarding scorecard (mockup)

A report card for a synthetic `payment-api` (FastAPI / Celery, Tier 1): status **Blocked**, readiness 82/100, policy checks 23/24, 2 blockers. Domain bars: Metrics 100%, Logging 90%, Dashboard 75%, Reliability 60%, Application 90%, Infrastructure 75%, colored green ≥ 90, amber ≥ 70, red below. Two blocking findings: an external HTTP request without timeout (`app/services/payment.py:42–45`, evidence verified) and a missing memory limit (`helm/templates/deployment.yaml:32`, policy-as-code). Footer: "Next action: application team remediates blockers and requests re-evaluation."

**Status: illustrative, partly superseded.** It was explicitly a simulated report. Do not implement a single blended readiness score as the gate decision; qualification comes from rule outcomes ([evaluation](05-evaluation-and-quality-gate.md)). The Jira ticket framing is out of Phase 1.

### D8. Agent evaluation framework

```mermaid
flowchart TD
  GD[Golden Dataset<br/>known production defects] & EF[Expected Findings<br/>SRE-reviewed ground truth] --> RUN[Run Agent Evaluation]
  RUN --> CMP[Compare and Grade Results] --> MET[Precision / Recall / Cost / Latency]
```

**Status: current** ([evaluation and evolution](16-evaluation-and-evolution.md)).

## U2 — Using the existing SRE Runbook

### D9. Standard architecture

```mermaid
flowchart TD
  subgraph RB[SRE Runbook Repository]
    S1[Standards] --- S2[Failure Modes] --- S3[Knowledge Base]
    S4[Policy-as-Code] --- S5[Service Profiles] --- S6[Reference Templates]
  end
  RB --> PE[Policy Evaluator<br/>deterministic rules] & HE[AI Health Evaluator<br/>context-aware review]
  AR[Application Repository] -.-> PE & HE
  GD[Grafana Dashboard as Code] -.-> PE & HE
  PE & HE --> QG[Quality Gate → Jira Report]
```

Dashed lines in the original mean the application and dashboard repositories are inputs (evidence) to both evaluators. **Status: current, except the Jira target** ([runbook contract](03-runbook-contract.md)).

### D10. Standard inheritance

```mermaid
flowchart TD
  BASE[Base SRE Profile<br/>ownership · logging · deployment · runbook]
  BASE --> FA[FastAPI<br/>HTTP RED · latency · HTTP errors]
  BASE --> CE[Celery<br/>queue depth · task failure · task duration]
  BASE --> KA[Kafka<br/>consumer lag · throughput · rebalance]
  FA & CE & KA --> COND[Conditional Dependency Profiles<br/>PostgreSQL · Redis · Kafka · External APIs]
```

Every service inherits the base profile; a workload profile adds its own signals; dependency profiles apply when discovery finds that dependency. **Status: current** ([runbook contract](03-runbook-contract.md), [catalog and templates](13-runbook-catalog-and-templates.md)).

### D11. Observability contract flow

```mermaid
flowchart TD
  OC[Observability Contract<br/>SRE Runbook · HTTP-RED-V1] --> AC[Application Code<br/>instrumentation] & DC[Dashboard-as-Code<br/>panels / PromQL]
  AC --> MI[Metric Inventory]
  DC --> QI[Query Inventory]
  MI & QI --> CC[Contract Compatibility Check] --> OUT[Coverage / Missing Signals]
```

Metrics and dashboards are not reviewed independently: both are extracted into inventories and checked against one contract. **Status: current** (`HTTP-RED-V1` is an example contract ID).

### D12. Standard FastAPI dashboard (mockup)

Four illustrative panels the application must be compatible with: request rate (240 req/s), error rate (0.24%), p95 latency (125 ms), p99 latency (320 ms), each with a synthetic sparkline. **Status: illustrative.** The values are fake; only the panel set reflects the RED-style contract idea.

### D13. Progressive disclosure of context

```mermaid
flowchart TD
  L0[Level 0 — Global Instructions<br/>AGENTS.md · rules of evaluation]
  L0 --> L1[Level 1 — Service Profile<br/>e.g. FastAPI + PostgreSQL]
  L1 --> L2[Level 2 — Applicable Standards<br/>required rules and acceptance criteria]
  L2 --> L3[Level 3 — On-demand Knowledge<br/>failure modes · internal libraries]
  L3 --> L4[Level 4 — Application Evidence<br/>source code · config · runtime artifacts]
  L4 --> F[Evidence-based Finding]
```

Each layer is narrower and loaded later; level 4 is highlighted as the evidence the finding must cite. Here `AGENTS.md` means the evaluator's instruction file, not this repository's file. **Status: current** ([agent prompts](14-agent-roles-and-prompts.md)).

### D14. Agent context explorer (interactive mockup)

Every agent receives `AGENTS.md` (global) and the resolved profile such as `profiles/fastapi.yaml`, plus agent-specific files. Anything else is loaded on demand through read-only tools.

| Agent | Example runbook files |
|---|---|
| Metrics | `standards/observability/metrics.md`, `contracts/metrics/http-red-v1.yaml`, `failure-modes/observability/high-cardinality.md`, `knowledge-base/internal-libraries/metrics.md` |
| Logging | `standards/observability/logging.md`, `failure-modes/observability/log-volume.md`, `knowledge-base/internal-libraries/logging.md` |
| Reliability | `standards/reliability/timeout.md`, `standards/reliability/retry.md`, `failure-modes/application/retry-storm.md`, `failure-modes/application/connection-pool-exhaustion.md` |
| Dashboard | `standards/observability/dashboard.md`, `contracts/dashboards/fastapi-overview-v1.yaml`, `contracts/metrics/http-red-v1.yaml` |

**Status: current concept, illustrative paths.** The real `sre-runbook` layout has not been audited.

### D15. Revised evaluator flow

```mermaid
flowchart TD
  JR[Jira Request] --> PW[Prepare Evaluation Workspace<br/>application @ commit SHA<br/>SRE Runbook @ commit SHA<br/>dashboard source @ version]
  PW --> PD[Project Discovery] --> RS[Resolve Effective Standards]
  subgraph PE[Policy Evaluator]
    P1[Policy checks] --- P2[Schema validation] --- P3[Contract checks] --- P4[Structured findings]
  end
  subgraph HE[Health Agent Evaluator]
    H1[Resolve agent context] --- H2[Parallel domain agents] --- H3[Evidence collection] --- H4[Cross-agent verification] --- H5[Structured findings]
  end
  RS --> PE & HE
  PE -. policy evidence .-> HE
  PE & HE --> FC[Finding Consolidation] --> QG[Deterministic Quality Gate] --> OUT[Jira Report and Approval]
```

The Policy Evaluator runs first or in parallel, and the Health evaluator reuses its results as evidence instead of repeating the same checks. **Status: current, except the Jira start and end** ([evaluation](05-evaluation-and-quality-gate.md)).

## U3 — Execution repository and runtime

### D16. Repository architecture

```mermaid
flowchart TD
  RB[sre-runbook — Knowledge Layer<br/>standards · policies · failure modes · knowledge base · service profiles · observability contracts]
  RB -->|versioned context and requirements| EX
  EX[one-sre-onboarding — Execution Layer<br/>Jira integration · workflow engine · policy evaluator · health agent SDK · context resolver · quality gate engine · evidence validation · report generator]
  EX -->|evaluation results| JI[Jira — Onboarding Report and Approval]
```

**Status: current split, renamed.** The execution layer is now `sre-gate`; Jira integration and the Jira output are excluded from Phase 1 ([architecture](02-architecture.md)).

### D17. Deterministic outer workflow, agentic inner workflow

```mermaid
flowchart TD
  subgraph DW[Deterministic Workflow — Python]
    C1[Clone repositories] --> C2[Discover project and resolve standards] --> C3[Run Policy Evaluator]
  end
  subgraph AW[Agentic Workflow — Claude Agent SDK]
    RT[Context-aware Agent Router] --> M[Metrics Agent] & L[Logging Agent] & R[Reliability Agent]
    M & L & R --> VD[Verification and Discussion]
  end
  C3 --> AW
  VD --> QG[Deterministic Quality Gate] --> GR[Generate Report → Jira]
```

Python owns mandatory agent selection, applicable standards, verification-round limits, and final pass/fail; the model owns evidence search and analysis. **Status: current, except the Jira output** ([runtime and orchestration](17-runtime-and-orchestration.md)).

### D18. Orchestration options A and B

```mermaid
flowchart TD
  subgraph A[Option A — existing infrastructure]
    A1[Jira Webhook → FastAPI] --> A2[Celery + existing message broker] --> A3[Policy Evaluator · Claude Agent SDK] --> A4[PostgreSQL → Quality Gate → Jira]
  end
  subgraph B[Option B — durable agentic workflow]
    B1[Jira Webhook → FastAPI] --> B2[Temporal Workflow<br/>state · retry · recovery · approval] --> B3[Policy activities · Claude Agent SDK integration] --> B4[Quality Gate → Human Approval → Jira]
  end
```

Option A was preferred for 5–15 minute background jobs; Option B for workflows that wait days for remediation or approval. **Status: superseded framing.** Later turns reopened Temporal because of human review (D22), and Jira entry points are out of Phase 1. The current choice and its trade-offs are in [runtime and orchestration](17-runtime-and-orchestration.md).

### D19. Kubernetes deployment

```mermaid
flowchart TD
  subgraph K[Kubernetes Cluster]
    API[FastAPI Deployment] --> W[Workflow / Celery Worker]
    subgraph J1[Evaluation Job 1]
      a1[Init: Git checkout] --- a2[Read-only workspace] --- a3[Policy Evaluator] --- a4[Claude Agent Runtime] --- a5[Result upload]
    end
    subgraph J2[Evaluation Job 2]
      b1[Init: Git checkout] --- b2[Read-only workspace] --- b3[Policy Evaluator] --- b4[Claude Agent Runtime] --- b5[Result upload]
    end
    W --> J1 & J2
  end
  J1 & J2 --> PG[PostgreSQL<br/>state / findings] & S3[S3 / MinIO<br/>evidence / artifacts]
  J[Jira] --> K
```

One ephemeral Job per evaluation attempt, because a temporary folder is storage, not a security sandbox. **Status: current, except the Jira trigger** ([operations and security](08-operations-and-security.md)).

## U4 — Three reports and human review

### D20. End-to-end architecture with human review

```mermaid
flowchart TD
  JR[Jira Onboarding Request] --> CP[Context Preparation<br/>application · SRE Runbook · dashboard code]
  CP --> PE[Policy Evaluator<br/>deterministic checks → policy findings]
  CP --> HE[Health Agent Evaluator<br/>multi-agent review → verified findings]
  PE & HE --> AA[Assessment Aggregator] --> SR[SRE Report Agent<br/>Report 1 — technical draft]
  SR --> HL[Human-in-the-loop<br/>SRE review · edit · add context<br/>re-evaluate selected findings]
  HL -- Revise --> SR
  HL --> AP[Approved Canonical Assessment<br/>immutable · versioned · audited]
  AP --> DR[Developer Report Agent<br/>Report 2 — actionable remediation]
  AP --> MR[Manager Report Agent<br/>Report 3 — risk and readiness summary]
  DR & MR --> PUB[Validate and Publish to Jira]
```

Legend: blue = deterministic, orange = AI agent, purple = human review, green = approved data. Only one canonical assessment exists, so the three audiences cannot receive different conclusions. **Status: current, except the Jira start and publish** ([data contracts](04-data-contracts.md), [review](06-review-and-api.md)).

### D21. Three report types (tabbed mockup)

All three tabs use the synthetic assessment `SRE-ONB-0128 · payment-service · v1`.

- **SRE**: "Production Readiness Assessment", status *Not qualified*, 2 blockers and 3 advisory findings. It shows an application overview (FastAPI, Celery; PostgreSQL, Redis; Kubernetes; Tier 1) and a domain list (Metrics PASS, Logging PASS, Dashboard compatibility FAIL, Application reliability FAIL, Infrastructure PASS, Operational readiness PASS). Finding REL-001 is a missing HTTP timeout, with evidence, failure mode, and recommendation. Finding OBS-002 is a dashboard incompatibility from a missing histogram. A notes area lets the SRE add context, dispute findings, adjust risk, or request re-evaluation.
- **Developer**: "Application Remediation Report", based on the approved SRE assessment. Task 1 shows a timeout fix with current and suggested code, and states that the timeout values are illustrative and must match the latency budget. It lists acceptance criteria. Task 2 is to expose the request-duration histogram required by the metrics contract. The next step is to submit a fix and request re-evaluation.
- **Manager**: "Executive Readiness Summary", status *Not ready for SRE handover*, 2 blocking and 3 advisory issues. It lists key operational risks, required actions, and ownership (remediation: application team; validation: SRE team; delivery commitment: engineering manager). Management decision: prioritize remediation. Effort and delivery date are explicitly pending confirmation from the application team.

**Status: illustrative content, current structure.** The Manager tab shows the rule that writers must not invent dates or effort ([report design](07-report-design.md)). "Request re-evaluation through Jira" is superseded.

### D22. SRE review workspace (interactive mockup)

Each of three sample findings (REL-001 missing external HTTP timeout, High; OBS-002 dashboard metric incompatibility, High; APP-003 potential database connection leak, Medium) shows a decision selector: *Pending review*, *Confirm finding*, *Dismiss false positive*, *Accept risk / request exception*, *Request re-evaluation*. A free-text "Additional SRE context" box sits below. Counters show reviewed, confirmed, and re-evaluate. The page says the assessment is ready for approval only when every finding is confirmed or dismissed. A button copies the decisions and notes as JSON.

**Status: superseded by U7.** Phase 1 replaced per-finding forms with free-text terminal feedback (D27–D30). The decision vocabulary still informs what a refinement may propose, and "accept risk" must become an explicit, authorized exception, never a silent override ([review](06-review-and-api.md)).

### D23. Assessment revision lineage

```mermaid
flowchart TD
  ER[Evaluator Results<br/>policy + health agent findings] --> V1[assessment-v1.json<br/>AI-generated draft]
  V1 --> RV[SRE Report + Human Review<br/>review decisions and additional context]
  RV --> V2[assessment-v2.json<br/>approved revision]
  V2 --> DEV[developer-report-v2.md] & MAN[manager-report-v2.md]
```

Every audience report carries the revision number it was generated from. **Status: current principle.** File names are illustrative; reports are HTML rendered from validated data ([data contracts](04-data-contracts.md)).

### D24. Evaluation and reporting layers

| Layer | Runtime | Responsibility |
|---|---|---|
| Evaluation | Claude Agent SDK | Tool calling, repository exploration, autonomous reasoning, multi-agent verification |
| Reporting | Anthropic Python SDK + Jinja2 | Context transformation, summarization, audience-specific reports |

**Status: current** ([architecture](02-architecture.md)).

### D25. Workflow state machine

```mermaid
stateDiagram-v2
  [*] --> REQUESTED
  REQUESTED --> PREPARING_CONTEXT
  PREPARING_CONTEXT --> EVALUATING
  EVALUATING --> SRE_DRAFT_READY
  SRE_DRAFT_READY --> WAITING_SRE_REVIEW
  WAITING_SRE_REVIEW --> RE_EVALUATING: feedback
  RE_EVALUATING --> SRE_DRAFT_READY
  WAITING_SRE_REVIEW --> ASSESSMENT_APPROVED: Approve
  ASSESSMENT_APPROVED --> GENERATING_REPORTS
  GENERATING_REPORTS --> VALIDATING_REPORTS
  VALIDATING_REPORTS --> REPORTS_PUBLISHED
```

The original states that `ASSESSMENT_APPROVED` does not mean `QUALIFIED`. **Status: current semantics, renamed states.** The baseline in [architecture](02-architecture.md) uses `SUBMITTED → PREPARING → EVALUATING → VERIFYING → DRAFT_READY → IN_REVIEW → APPROVED → GENERATING_REPORTS → COMPLETED`. The mapping is REQUESTED→SUBMITTED, PREPARING_CONTEXT→PREPARING, SRE_DRAFT_READY→DRAFT_READY, WAITING_SRE_REVIEW→IN_REVIEW, ASSESSMENT_APPROVED→APPROVED, and VALIDATING_REPORTS plus REPORTS_PUBLISHED→COMPLETED (report validation is a step inside generation). The baseline adds an explicit `VERIFYING`. Re-evaluation becomes a new revision cycle back to `DRAFT_READY`, not a separate stored state.

## U6 — Phase 1 without Jira

### D26. Phase 1 architecture

```mermaid
flowchart TD
  SRE[SRE Engineer] --> API[FastAPI / Onboarding API]
  subgraph APP[One SRE Onboarding — Python]
    WO[Workflow Orchestrator] --> AR[Application Repo] & RB[SRE Runbook] & DC[Dashboard Code]
    AR & RB & DC --> WC[Workspace and Context Resolver]
    WC --> PE[Policy Evaluator<br/>policy-as-code · contract validation · deterministic findings]
    WC --> HE[Health Agent Evaluator<br/>Claude Agent SDK · specialized review agents · multi-agent verification]
    PE & HE --> AQ[Assessment and Quality Gate] --> R1[Report 01 — SRE Report]
    R1 --> HR[SRE Human Review<br/>edit · add context · approve] --> AA[Approved Assessment]
    AA --> R2[Report 02 — Code Owner] & R3[Report 03 — Manager]
  end
  API --> APP
```

This is the correction that only Jira is removed. API, orchestration, both evaluators, human review, three reports, and infrastructure all remain. **Status: current** ([product scope](01-product-scope.md)).

## U7 — Terminal human loop

### D27. Human-in-the-loop refinement flow

```mermaid
flowchart TD
  EV[Policy + Health Evaluator] --> V1[Generate SRE Report v1]
  V1 --> T[Interactive Terminal<br/>display report and wait for SRE input<br/>natural-language feedback]
  T --> Q{SRE input?}
  Q -- Feedback --> RA[Refinement Agent<br/>update affected sections] --> SD[Show Diff and Save v2] --> T
  Q -- /approve --> AP[Approved SRE Report<br/>final assessment snapshot]
  AP --> DR[Developer Report Agent → Report 02] & MR[Manager Report Agent → Report 03]
  DR & MR --> SAVE[Save all three reports]
```

**Status: current** ([review](06-review-and-api.md)). Implementation detail from the baseline: the refinement agent proposes structured changes, and application code validates them, recomputes the gate, and commits a new revision before rendering.

### D28. Terminal session mockup

```text
$ one-sre evaluate payment-service
✓ Repository cloned
✓ SRE Runbook loaded
✓ Policy evaluation completed
✓ Metrics Agent completed
✓ Logging Agent completed
✓ Dashboard Agent completed
✓ Reliability Agent completed
✓ Findings verified
SRE Report v1 generated
Output: reports/sre-report-v1.md
2 blocking findings · 3 recommendations

SRE Review Mode
Enter feedback to refine the report, or /approve to finalize.

SRE > The database connection pooling finding is incorrect. We use the internal shared DB library which manages sessions automatically. Please review again.
Agent > Reviewed the shared DB library reference. Updated finding APP-003 and the application health section. Runtime pool limits remain unverified.
Saved: sre-report-v2.md

SRE > Add a recommendation to monitor Celery oldest task age.
Agent > Added recommendation to the metrics and operational readiness sections.
Saved: sre-report-v3.md

SRE > /approve
✓ SRE assessment approved
✓ Developer report generated
✓ Manager report generated
✓ All reports saved successfully
```

Note the first reply: the correction is accepted, but the unverified runtime pool limit stays visible as an unknown instead of becoming a pass. **Status: current behavior, renamed command.** The CLI is `sre-gate`, and reports are HTML ([review](06-review-and-api.md), [worked scenarios](11-worked-scenarios.md)).

### D29. Refinement session reuse

```mermaid
flowchart TD
  S0[Initial SRE Report<br/>evaluation results + current assessment]
  S0 --> F1[Feedback 01<br/>update database connection finding]
  F1 --> F2[Feedback 02<br/>add Celery metrics recommendation]
  F2 --> F3[Feedback 03<br/>improve architecture explanation]
  F3 --> AP[Approved SRE Report]
```

One model session persists across feedback rounds so earlier context is not re-sent. **Status: current as an optimization only.** Persisted revisions and feedback must be enough to rebuild the session ([architecture](02-architecture.md)).

### D30. Final Phase 1 pattern

```mermaid
flowchart TD
  E[Evaluators] --> SRA[SRE Report Agent]
  SRA --> LOOP[Interactive Refinement Loop<br/>Claude Agent SDK + SRE terminal<br/>SRE feedback ⇄ Refinement Agent<br/>repeat until /approve]
  LOOP --> AA[Approved SRE Assessment] --> DR[Developer Report] & MR[Manager Report]
```

The original states three mandatory rules: keep every revision, never silently change mandatory policy results, and generate the downstream reports only from the approved revision. It also names selective re-evaluation. **Status: current.**

## U8 — HTML SRE report

### D31. HTML report layout preview

A left navigation rail branded "ONE / SRE — READINESS REPORT" with eight numbered sections: 01 Overview, 02 Architecture, 03 Dependencies, 04 Health Assessment, 05 Failure Modes, 06 Findings, 07 Operational Handover, 08 Review History. The main area has a header ("Production Readiness Assessment", *Payment Service*, "FastAPI · Celery · Kubernetes · Revision 3") and four KPI tiles (Blockers 2 in red, Advisory 2, Unknown 1, Coverage 7/8). Below are an "Architecture & Data Flow" canvas with the D32 nodes and the hint "Click a component to inspect its dependencies", a "Domain Health" list (Metrics, Logging, Reliability, Kubernetes with sample PASS/FAIL), and a "Failure Modes & Findings" list (external dependency timeout, database pool exhaustion, dashboard metric mismatch).

The answer also defined three reading depths: 30 seconds (qualified or not, and the blockers), 5 minutes (architecture, dependencies, risks), and 15–30 minutes (evidence, failure modes, remediation). **Status: current direction, illustrative data.** The internal-portal style is a recovered cue, not a pixel spec ([HTML design specification](15-html-design-specification.md)).

### D32. Architecture and dependency diagram

```mermaid
flowchart LR
  C[API Consumer] -->|HTTPS| FA
  subgraph BOUND[Application boundary]
    FA[FastAPI<br/>core API] -->|AMQP| MQ[RabbitMQ] --> CW[Celery Worker]
  end
  FA -->|SQL| PG[(PostgreSQL)]
  CW --> PG
  FA -->|HTTPS| EXT[External API<br/>timeout risk]
  FA & CW --> ML[Metrics and Logging]
  ML --> PR[Prometheus] & LK[Loki]
  PR & LK --> GF[Grafana]
```

Legend: blue = core component, grey = dependency, red = identified risk (External API). Clicking a component in the real report opens its dependencies, protocols, risks, and related findings. **Status: current design, synthetic application** ([report design](07-report-design.md), [HTML specification](15-html-design-specification.md)).

### D33. Failure-mode explorer (interactive mockup)

Choose a dependency to see a four-step propagation chain, detection signals, mitigation, and the linked evidence:

| Dependency | Failure mode | Propagation chain | Detection signals | Mitigation | Evidence |
|---|---|---|---|---|---|
| External API | External API becomes unresponsive | API hangs → requests remain occupied → concurrency saturation → latency/errors increase | In-flight requests, p95 latency, dependency timeout rate | Explicit timeouts, bounded retries, upstream failure test | F-01 · `app/services/provider.py:42` |
| PostgreSQL | Connection pool exhausted | Slow queries / scale-out → pool exhausted → requests wait for connections → request/task failures | Pool utilization, acquisition wait, PostgreSQL connections | Bounded pool, acquisition timeout, connection budget | F-05 · capacity information required |
| RabbitMQ | Message broker unavailable | Broker unavailable → publishing fails or stalls → processing delayed → settlement backlog grows | Publish failures, queue depth, oldest task age | Bounded publish retry, recovery test, idempotent processing | FM-02 · broker recovery unverified |
| Observability | Dashboard loses visibility | Metric contract mismatch → PromQL returns no data → latency regression unnoticed → incident detection delayed | Missing time series, scrape status, synthetic requests | Validate instrumentation contract and dashboard under traffic | F-02 · `dashboards/payment.json:120` |

**Status: current structure, illustrative data.** Note that two rows cite unknowns ("capacity information required", "unverified") rather than violations.

### D34. Health assessment scorecard (mockup)

| Domain | Status | Note |
|---|---|---|
| Metrics | FAIL | Missing HTTP latency histogram |
| Logging | PASS | Structured logging configured |
| Dashboard | FAIL | Metric contract mismatch |
| Alerting | ADVISORY | Missing oldest task age alert |
| Reliability | FAIL | Missing external dependency timeout |
| Application & Data | UNKNOWN | Connection budget not verified |
| Kubernetes | PASS | Resources and probes configured |
| Operational Readiness | ADVISORY | Recovery runbook incomplete |

**Status: illustrative.** In the data contracts, `ADVISORY` is an enforcement label, not a verdict, and `UNKNOWN` must remain distinct from both pass and fail ([data contracts](04-data-contracts.md)).

### D35. Findings explorer (interactive mockup)

A filter (all / Blocking / Advisory / Unknown) with expandable rows. Expanded rows show evidence, the evaluator that produced the finding, operational impact, and recommended remediation.

| ID | Rule | Title | Level | Source | Evidence |
|---|---|---|---|---|---|
| F-01 | SRE-REL-001 | Missing external HTTP timeout | Blocking | Reliability Agent | `app/services/provider.py:42` |
| F-02 | SRE-OBS-007 | Dashboard metric incompatibility | Blocking | Contract Validator | `dashboards/payment.json:120` |
| F-03 | SRE-OBS-009 | Missing oldest task age monitoring | Advisory | Metrics Agent | `alerts/worker.yaml` |
| F-05 | SRE-DB-001 | Database connection budget unverified | Unknown | Application Agent | `app/database.py` |

**Status: current interaction, illustrative data** ([HTML specification](15-html-design-specification.md)).

### D36. HTML rendering pipeline

```mermaid
flowchart TD
  PE[Policy Evaluator] & HA[Health Agents] --> SRA[SRE Report Agent<br/>consolidation and reasoning]
  SRA --> AJ[assessment.json<br/>canonical structured data]
  AJ --> PR[Python HTML Renderer<br/>Jinja2 + CSS + JavaScript + SVG]
  PR --> HTML[sre-report.html<br/>standalone interactive report]
```

The model never writes HTML directly; it produces structured data that Python validates and renders. **Status: current** ([report design](07-report-design.md)). In the baseline, the assessment is application-validated rather than authored solely by the report agent.

## Implementation checklist derived from the visuals

- Implement D27, D30, and D25 semantics for the terminal loop and lifecycle; use the baseline state names.
- Render D32-style architecture graphs and D33-style failure chains from structured assessment data. Do not use hand-drawn or model-generated SVG.
- Keep `UNKNOWN` and unverified states visible in every visual (D2, D28, D33, D34, D35).
- Strip Jira entry and exit points from Phase 1 implementations of D3, D9, D15, D16, D17, D19, and D20.
- Use the synthetic samples in D7, D21, and D31–D35 as fixture inspiration only, with `EXAMPLE-` rule IDs.
