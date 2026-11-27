# SRE Gate

SRE Gate is a Python production-readiness assessment platform for services being handed over to an SRE team. It combines deterministic policy checks with evidence-based AI reviews, then produces three consistent reports: SRE, Developer, and Manager.

**Current status: design and implementation context only.** This repository does not yet contain a runnable application. The documents describe the intended system; example commands, APIs, schemas, and layouts are implementation specifications.

The project was called **One SRE Onboarding** in the original discussion. Its repository name is now **sre-gate**. The separate **sre-runbook** repository remains the source of organizational standards and operational knowledge.

## Start here

AI coding assistants should read [AGENTS.md](AGENTS.md), then the context documents in this order:

| Document | Purpose |
| --- | --- |
| [Decision history](docs/00-context-and-decisions.md) | User requirements, superseded ideas, assumptions, unresolved inputs |
| [Product scope](docs/01-product-scope.md) | Phase 1 behavior and acceptance criteria |
| [Architecture](docs/02-architecture.md) | Components, boundaries, stack, workflow, proposed package layout |
| [Runbook integration](docs/03-runbook-contract.md) | Standards, profiles, failure modes, metrics/dashboard contracts |
| [Data contracts](docs/04-data-contracts.md) | Canonical assessment, evidence, findings, revisions, artifacts |
| [Evaluation and gate](docs/05-evaluation-and-quality-gate.md) | Agent responsibilities, verification, deterministic qualification |
| [Terminal review and API](docs/06-review-and-api.md) | Natural-language refinement, approval, resume, endpoints |
| [Report design](docs/07-report-design.md) | Standalone HTML, architecture, dependencies, failure modes, audiences |
| [Operations and security](docs/08-operations-and-security.md) | Isolation, persistence, recovery, deployment, telemetry |
| [Implementation plan](docs/09-implementation-plan.md) | Incremental milestones and meaningful verification |
| [Sources](docs/10-sources.md) | External references, verified lessons, limits of evidence |
| [Worked scenarios](docs/11-worked-scenarios.md) | Synthetic examples and expected behavior |
| [Conversation coverage](docs/12-conversation-coverage.md) | Turn-by-turn audit of source requirements and their dispositions |
| [Runbook catalog and templates](docs/13-runbook-catalog-and-templates.md) | Illustrative standards catalog, profile, metrics, and dashboard templates |
| [Agent roles and prompts](docs/14-agent-roles-and-prompts.md) | Prompt contracts for each agent role, including refinement |
| [HTML design specification](docs/15-html-design-specification.md) | Detailed report layout, components, and interactions |
| [Evaluation and evolution](docs/16-evaluation-and-evolution.md) | Evaluation targets, regression testing, future roadmap |
| [Runtime and orchestration](docs/17-runtime-and-orchestration.md) | Runtime choices and reference control flow |
| [Conversation diagrams](docs/18-conversation-diagrams.md) | Every diagram and visual mockup from the source discussion, as Mermaid and text, with current/superseded status |

## Intended user journey

1. Submit an application repository and resolve its source revision.
2. Load a pinned SRE Runbook revision and applicable dashboard references.
3. Run policy checks and selected health reviewers; verify findings.
4. Generate the first SRE HTML report from a structured assessment.
5. Refine the assessment through natural-language prompts in the terminal.
6. Enter `/approve` to freeze a reviewed revision.
7. Generate Developer and Manager reports from that same approved revision.

Approval finalizes the assessment; it does **not** change a blocked service into a qualified service.

Phase 1 includes the Python backend, background execution, persistence, Kubernetes deployment, and terminal interaction. **Jira integration is excluded.**

## Using this context to implement

A suitable starting request for a coding assistant is:

> Read AGENTS.md and the context index in README.md. Implement the next incomplete milestone in docs/09-implementation-plan.md. Preserve the Phase 1 scope and the distinction between human approval and service qualification. Use synthetic fixtures for unavailable internal repositories. Update the implementation status and document any decisions you make.

The source discussion and research provenance are recorded in [the decision history](docs/00-context-and-decisions.md) and [source register](docs/10-sources.md). Internal repository URLs, credentials, production metrics, and real evaluation findings have not been supplied.
