# Source register and research notes

Reviewed for this brief on **2026-11-26**. The shared conversation supplies product intent; external sources supply supporting engineering patterns, not additional user requirements. The local schemas and system design are a synthesis for SRE Gate, not a claim that another company implements this exact workflow.

## Primary product source

The owner's design discussion supplied the requirements, including corrections about the existing runbook, Python, three reports, retaining infrastructure while excluding Jira, terminal feedback, and architecture/dependency/failure-mode presentation. Its URL is intentionally omitted. See [decision history](00-context-and-decisions.md) for interpretation and superseded ideas.

The raw conversation/export is intentionally not committed. This repo contains an English implementation synthesis, not copies of blog articles or inaccessible attachments. Dates and implementation claims in the conversation were not accepted solely on the basis of the previous assistant's wording.

## References read and used

### Cloudflare: standards governance

[How Cloudflare enforces engineering standards using AI](https://blog.cloudflare.com/engineering-standards-enforcement/), August 4, 2026. Cloudflare describes governed engineering guidance, stable requirement identifiers, metadata-driven retrieval, and separate approval/enforcement stages. Mechanically checkable requirements can be surfaced through linters.

**SRE Gate application:** keep standards in the existing runbook; give them stable IDs and independent enforcement status; let deterministic tools handle suitable checks. Our proposed Markdown/profile schema is a local design, not Cloudflare's exact format. Their published adoption statistics are not SRE Gate performance targets.

### Uber: review quality and false positives

[uReview: Scalable, Trustworthy GenAI for Code Review at Uber](https://www.uber.com/au/en/blog/ureview/), August 12, 2025. Uber describes specialized reviewers and a multistage pipeline with filtering, validation, deduplication, and feedback. The article emphasizes avoiding both incorrect and low-value comments.

**SRE Gate application:** separate finding generation from verification and deduplication; use human correction data in regression evaluation. This supports a review pattern, not evidence that Uber runs the same onboarding/report workflow.

### Anthropic: scoped parallel review

[How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), June 13, 2025. Independent subagent contexts can explore separable tasks, but coordination and token cost grow. Clear objectives, boundaries, tools, and output formats matter.

**SRE Gate application:** select domain reviewers by profile, give each bounded scope, and return structured findings. The article's research benchmark improvements do not predict this product's accuracy or cost.

### Anthropic: retrieving context on demand

[Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), September 29, 2025. Lightweight references and runtime retrieval can keep large corpora out of the initial context; compact persistent notes help longer tasks.

**SRE Gate application:** provide a small standard/profile index, retrieve full documents as needed, and reconstruct review sessions from durable assessment state. A vector database is not required for the initial Git-backed knowledge base.

### Anthropic: evaluating the evaluator

[Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), January 9, 2026. The article distinguishes code-based, model-based, and human graders, and discusses stable test environments, regression sets, outcome-based grading, and calibration.

**SRE Gate application:** combine deterministic schema/evidence/gate/report checks with labeled semantic cases and expert review. Track measured quality instead of copying numerical goals from the original discussion.

### Google SRE: service handover

[The Evolving SRE Engagement Model](https://sre.google/sre-book/evolving-sre-engagement-model/), SRE book chapter. Production Readiness Reviews establish whether services meet operational expectations and identify improvements needed before SRE assumes responsibility; checklists depend on the service.

**SRE Gate application:** evaluate service-specific profiles and produce an operational handover view. A generated report is an input to organizational handover, not the handover itself.

### Grafana: existing code-based dashboards

[Deploy, configure and provision Grafana with as code workflows](https://grafana.com/docs/grafana/latest/as-code/), living documentation. Grafana supports representing and provisioning observability resources through code and existing development workflows.

**SRE Gate application:** consume the organization's current dashboard artifacts and validate compatibility with instrumentation. Do not mandate a new generator merely for onboarding. Verify format/version details when the actual repository is supplied.

### Anthropic: Python runtime

[Claude Agent SDK for Python](https://github.com/anthropics/claude-agent-sdk-python), repository documentation. The SDK exposes agent execution, interactive clients, and custom tools/hooks. Its documentation explicitly distinguishes tool preauthorization through `allowed_tools` from complete control of tool availability.

**SRE Gate application:** keep an SDK adapter, validate its output, and enforce read-only capabilities through runtime controls plus isolation. Pin a tested SDK/CLI combination when implementing. No snippet from the chat has been executed as part of this documentation task.

### Anthropic: dynamic workflows

[Orchestrate subagents at scale with dynamic workflows](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows), July 22, 2026. The cookbook demonstrates generated orchestration for parallel claim verification and skeptical review, with version prerequisites and explicit cost tradeoffs.

**SRE Gate application:** selective verifier/skeptic stages are useful; dynamic generated orchestration remains optional. Fixed product stages, budgets, and qualification must remain under application control. Recheck prerequisites before adopting this capability.

### Anthropic: hosting

[Hosting your agent](https://platform.claude.com/cookbook/claude-agent-sdk-07-hosting-the-agent), May 22, 2026. The cookbook separates agent processes, persisted sessions, containers, authentication, and lifecycle management across hosting options.

**SRE Gate application:** persist state outside ephemeral evaluation execution and keep authentication in the service boundary. Containerization is part of deployment, while the application's own filesystem/network policies establish its isolation boundary.

### Celery: workflow composition

[Canvas: Designing Work-flows](https://docs.celeryq.dev/en/stable/userguide/canvas.html), living documentation. Canvas provides task composition primitives such as chains, groups, and chords.

**SRE Gate application:** use background composition where useful, but implement durable application state, idempotency, and tested recovery. Select and test a supported result backend before relying on chord behavior.

### Temporal: optional durable execution

[Claude Agent SDK integration](https://docs.temporal.io/develop/python/integrations/claude-agent-sdk), living documentation. The reviewed page describes integration through Temporal-aware transport and activities and labels the APIs **pre-release**.

**SRE Gate application:** preserve this as an optional architectural direction, not a stable dependency assumed from the conversation. Evaluate replay, session recovery, credentials handling, and version compatibility before a migration.

## Other links preserved from the conversation

These references appeared in the source chat but were **not independently reviewed for this brief**. They are optional further reading and do not establish implementation requirements or verified claims here. Check availability and current contents before relying on them.

| Reference | Possible follow-up topic |
| --- | --- |
| [Cloudflare AI code review](https://blog.cloudflare.com/ai-code-review/) | Broader review pipeline |
| [Cloudflare internal AI engineering stack](https://blog.cloudflare.com/internal-ai-engineering-stack/) | Internal knowledge/tool integration |
| [Cloudflare inference optimization](https://blog.cloudflare.com/obsessive-inference-optimization/) | Cost optimization after measurement |
| [Wealthfront AI code review experiments](https://eng.wealthfront.com/2026/08/03/experiments-with-ai-code-review/) | Review usefulness evaluation |
| [Spotify: The cost of acquisitions](https://portal.spotify.com/blog/the-cost-of-acquisitions) | Context from the original research; verify relevance before use |
| [Google: AI engineering reliable operations](https://sre.google/resources/practices-and-processes/ai-engineering-reliable-operations/) | AI/SRE operational patterns |
| [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents) | Workflow/agent design |
| [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | Long-lived task state |
| [Anthropic: Equipping agents with skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) | Reusable context and progressive disclosure |
| [Anthropic: Writing tools for agents](https://www.anthropic.com/research/writing-tools-for-agents) | Tool contracts and usability |
| [Anthropic: Managed agents](https://www.anthropic.com/research/managed-agents) | Alternative hosting approach |
| [Scheduled repository reviewer cookbook](https://platform.claude.com/cookbook/claude-agent-sdk-scheduled-repository-reviewer-scheduled-repository-reviewer) | Future recurring reviews |
| [Flux agent skills](https://github.com/fluxcd/agent-skills) | Infrastructure-review references |
| [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) | Repository context and agent implementation practices |

## Research limits

No internal runbook, dashboard repository, application source, production environment, or actual evaluator code was inspected. No agent-quality benchmark, load test, runtime validation, or HTML browser test has been performed on SRE Gate. The documentation establishes what to build and how to validate it; it does not claim those validations have passed.
