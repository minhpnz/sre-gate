# Runtime choices and reference control flow

The source discussion separated three layers that should remain distinct: agent execution, workflow lifecycle, and deployment. This document restores the tradeoffs and implementation sketches without promising that untested SDK snippets are runnable.

## Four application subsystems

1. **Evaluation engine:** policy checks and health reviewers produce evidence-backed results.
2. **Assessment engine:** verification, deduplication, canonical data, and deterministic qualification.
3. **Human review engine:** terminal feedback, correction/rechecks, revisions, and explicit approval.
4. **Report generation engine:** SRE technical content and approved Developer/Manager projections.

Keep these as modules in one Python application initially. Domain agents do not each need a microservice or repository. The API, worker, isolated job, and terminal are execution surfaces around the same domain contracts.

## Framework decisions preserved from the discussion

| Choice | Original reasoning | Current baseline |
| --- | --- | --- |
| Claude Agent SDK | Already used in the described health evaluator; fits repository exploration and refinement | Keep behind a runtime adapter |
| LangGraph | Considered as an alternative orchestration/agent framework | No migration requirement; add only for a concrete unmet need |
| OpenAI Agents SDK | Considered as another agent framework | No migration requirement; framework/provider capability comparisons need fresh verification if revisited |
| Plain Anthropic Python SDK | Report writing often needs one constrained model call, not autonomous source exploration | Optional reporting adapter alongside deterministic rendering |
| Celery + PostgreSQL | Reuse familiar infrastructure and implement persisted stage state | Proposed first workflow backend |
| Temporal | Stronger fit was discussed after long-lived human review was added | Alternative if recovery/wait complexity justifies it; integration maturity must be checked |
| Kubernetes + Flux/GitOps | Runtime deployment and reconciliation | Deployment layer, not the model's orchestration loop |

The conversation's initial SDK feature matrix was a time-specific recommendation, not a benchmark or a permanent feature guarantee. Avoid copying it into package requirements. Actual onboarding volume, duration distribution, and infrastructure access were not supplied.

## Celery and Temporal decision boundary

The original short-job example was roughly 5–15 minutes; it was illustrative. Celery can schedule parallel work and retries while PostgreSQL tracks review waits, revisions, and recovery. The application must implement the durable-state semantics described in [operations](08-operations-and-security.md).

Temporal was revisited when the workflow gained potentially multi-day human waits, selective re-evaluation, and continuation after approval. Its workflow history and input mechanisms can reduce custom orchestration work, at the cost of another runtime to operate. Choosing Celery does not justify keeping a worker alive during a review wait; choosing Temporal does not remove application validation, artifact persistence, or report approval rules.

Do not stack Celery, Temporal, and LangGraph by default. Keep `schedule_stage`, `record_result`, `request_refinement`, and `approve_revision` as application operations independent of the scheduler implementation. The Temporal integration reference and its pre-release caveat are in [Sources](10-sources.md).

## Evaluation interface sketch

The following is application pseudocode, not a claim about a provider SDK signature:

```text
evaluate(request):
    manifest = resolve_immutable_inputs(request)
    discovery = inspect_sources(manifest)
    context = resolve_profile_and_standards(manifest, discovery)
    policy = run_and_persist_policy_checks(context)
    health = run_bounded_relevant_reviewers(context, policy)
    candidates = validate_and_collect(policy, health)
    verified = verify_and_deduplicate(candidates, context)
    assessment = assemble_assessment(context, policy, health, verified)
    assessment.qualification = deterministic_gate(assessment)
    revision = persist_validated_draft(assessment)
    render_sre_report(revision)
    return draft_ready(revision)
```

Independent work can overlap, but reviewers needing policy artifacts wait for those artifacts. Each result records its execution status. An exception from one reviewer must not silently become an empty successful review. Persist partial results and retry the failing stage within configured limits.

## Review loop sketch

```text
review(evaluation_id):
    current = load_latest_persisted_revision(evaluation_id)
    show_summary_and_report_location(current)
    repeat:
        input = read_terminal_prompt()
        if input is /exit or EOF:
            return without_approval
        if input is /show, /diff, /help:
            display_requested_information()
        elif input is /undo:
            current = create_restore_revision(expected=current.revision)
        elif input is /approve:
            approval = approve_exact_revision(expected=current.revision)
            enqueue_audience_reports(approval)
            return approval
        else:
            operation = submit_feedback(input, expected=current.revision)
            result = await_operation_in_client(operation)
            current = load_latest_persisted_revision(evaluation_id)
            show_change_summary_and_report_location(result, current)
```

Only the terminal waits on a prompt. API calls enqueue bounded operations and return IDs; clients can disconnect and resume. Each prompt does not need a new agent session, but a missing session cannot lose the assessment. Reload on conflicts instead of overwriting another reviewer's revision.

## Reporting flow sketch

```text
generate_final_reports(approval_id):
    snapshot = load_immutable_approved_snapshot(approval_id)
    preserve_final_sre_artifact(snapshot)
    developer = project_approved_content(snapshot, audience=developer)
    manager = project_approved_content(snapshot, audience=manager)
    validate_projection_bindings_and_blockers(snapshot, developer, manager)
    render_and_publish_successful_artifacts(snapshot, developer, manager)
```

Developer and Manager projections can run independently after approval. Keep per-audience generation status so a failed Manager projection can retry without rerunning Developer work or changing approval. Validate each successful artifact before publication; `COMPLETED` requires the required final artifacts.

## Libraries and extension points from the source

The discussion named `rich` for terminal rendering, `prompt_toolkit` for prompts/completion/multiline input, `difflib` for textual differences, `pathlib` for artifact paths, `asyncio` for bounded asynchronous work, Pydantic for contracts, and Jinja2 for HTML. These are implementation candidates, not already-installed dependencies.

Use an agent runtime registry rather than hardcoded reviewer launches. Keep source/runbook tools scoped and schema-validated. For production, isolate an evaluation attempt in a Kubernetes Job with its own workspace; retrieve repositories separately, give reviewers read-only snapshots, persist outputs externally, and clean up after completion. Prompt permission text never replaces those boundaries.
